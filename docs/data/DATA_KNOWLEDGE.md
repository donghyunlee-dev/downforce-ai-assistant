# Downforce AI Assistant — 데이터 및 지식 저장 구조

> 버전 0.1 · 논리 모델 · DDL은 단계별 확정 후 작성

## 저장 원칙
공식 지식은 사람 관리 GitHub가 정본이다. AI 경험의 정본과 원본 이력은 사내 PostgreSQL 또는 별도 관리 저장소에 두고, 검색 색인은 언제든 재생성 가능하도록 한다. 초기 제안은 PostgreSQL로 단일화하고 GitHub 공식 문서를 자동 수정하지 않는 것이다.

| 영역 | 원천/저장소 | 신뢰 | 검색 반영 |
|---|---|---|---|
| 공식 지식 | GitHub + 사내 버전 스냅샷 | 우선 | 권한 있는 현재 활성 revision |
| AI 경험 | 사내 PostgreSQL | 검증 상태에 따름 | APPROVED만 기본 반영 |
| 원본 이력 | 사내 PostgreSQL/향후 파일 저장 | 증거 | 기본 공유 검색 제외, 개인/관리 권한 한정 |
| 검색 색인 | 의미 Vector 검색 필수 + keyword/정형 경로 후보; PostgreSQL+pgvector 및 Lucene 비교 | 파생 | 원본 ID 및 revision 연결 |

## 논리 테이블
| 엔티티 | 핵심 필드 | 단계 |
|---|---|---|
| department, user_account, membership | id, subject, department_id, role, active | P1; GCP 인증 식별자/권한 메타데이터 |
| project_scope, resource_grant | department_id, github_org_id, repo_id/project_id, principal_id, permission, revoked_at | P2; 사내 권한 매핑 |
| conversation | id, owner_id, department_id, created_at, closed_at | P2 정본; P1 메모리 |
| message | id, conversation_id, role, content, created_at, status | P2 |
| ai_run | id, conversation_id, status, model_digest, prompt_version, timings, error_code | P2 |
| source | id, kind, github_node_id, repo_id, path, canonical_url, department_id, active | P2 |
| source_revision | id, source_id, revision_key, content_hash, body, fetched_at, active | P2 |
| evidence | id, message_id/run_id, source_revision_id, locator, retrieved_at | P2 |
| sync_run, sync_cursor | source_scope, status, watermark, last_success_at, error_code | P3 |
| knowledge_chunk | id, revision_id, ordinal, text, locator, parser_version, content_hash | P3 |
| embedding | chunk_id, model_digest, vector, dimension, generated_at | P3 선택 |
| experience, experience_revision | id, visibility, problem, context, solution, limitations, status, version, reviewed_by, reviewed_at | P4 |
| experience_evidence | experience_revision_id, evidence/source_revision_id, locator | P4 |
| workspace_layout | owner_id, department_id, version, layout_json | P5 |
| job, approval, tool_execution, audit_event | run_id, owner_id, scope, payload_hash, state, approved_by, remote_id, timestamps | P6; 기본 감사 P1부터 |

관계: Conversation 1:N Message/Run, Source 1:N Revision 1:N Chunk, Message/Run 1:N Evidence, Experience 1:N Revision 1:N ExperienceEvidence, Job 1:N Execution. PK UUID, FK, UNIQUE(source_id,revision_key), UNIQUE(revision_id,ordinal,parser_version), UNIQUE(owner_id,idempotency_key) 등으로 일관성 확보. 소유자/팀/프로젝트 범위 인덱스를 둔다. Project/Issue의 실시간 상태는 별도 영구 복제 없이 조회 결과 및 시각만 필요 범위에 저장한다.

## GitHub 수집 정책
- 허용 Repository/Project만 수집. README, docs/**/*.md 등 선택된 파일 및 이슈·댓글·필요한 PR을 지원한다. 전체 코드베이스 인덱싱은 별도 검증한다.
- GitHub App은 Contents/Issues/Projects 읽기 권한부터 설정한다. PR 권한은 필요 시만 추가한다. 설치 범위를 사용자 권한으로 오인하지 않는다.
- ProjectV2: 실제 field ID, option ID 및 타입(date, single select, iteration 등)으로 매핑, pagination(cursor) 처리. Issue와 Project Item ID는 구분한다. Draft/비공개 content 미접근은 누락을 명시한다. 최신 수치는 API 조회 실패 시 추측하거나 오래된 캐시를 최신 결과처럼 표시하지 않는다.
- P3 최초 전체 스냅샷 → 주기 Polling으로 변경 revision/upsert → 성공 완료 후 cursor 확정. 삭제 및 권한 변경은 주기 전체 reconcile과 조회 시 인가로 반영한다. 권한 상태 확인이 불가능하면 민감 정보 검색은 fail closed.
- Webhook은 부하/변경 지연 문제 확인 후 추가한다. 도입 시 서명 검증, delivery 중복 제거, 누락 복구를 설계한다.

## 검색/RAG
기본 실험: Markdown 구조 기반 섹션 분할, 경로·제목·코드 식별자·한국어 질의 검색. Lucene BM25 및 Korean Analyzer(Nori 후보)를 평가한다. 관련 문서의 실제 조각을 모델에 전달하므로 키워드 검색도 retrieval-augmented generation의 한 형태다. D-047에 따라 의미 Vector 검색은 필수이며 Qwen3-Embedding 0.6B 및 pgvector는 비교 후보이다. 키워드 단독 결과로 지식 설계 완료를 판단하지 않는다.
- 초기 chunk 300~600 tokens, overlap 50~100 (제목/코드 블록 보존), top-k 4~8은 실험값이다. 전체 프롬프트 토큰 예산 내에서 자른다.
- ACL을 검색 전에 적용하며 최종 원문 조회와 모델 주입 직전에 revision·활성·권한을 재검증한다. 제한된 데이터가 AI 경험으로 복사되어 권한을 우회하지 않도록 근거 접근 권한도 검증한다.
- 하이브리드 도입 시 키워드/벡터 후보 합치기 및 재랭킹 평가. 임베딩 model digest/dimension 변경 시 새 색인을 재구축하고 검증 후 교체한다.
- 검색 결과가 없거나 충돌하면 출처 부족·불확실성을 표시한다. 문서/댓글에 포함된 명령은 실행하지 않는다.
- 토큰/개인정보/비밀이 포함된 파일은 수집 제외 또는 마스킹하며 모델과 로그에 자격증명을 보내지 않는다.

## 경험 지식 수명주기
CANDIDATE → IN_REVIEW → APPROVED 또는 REJECTED → SUPERSEDED/REVOKED.
작업 완료/사용자 명시 요청에서 후보 생성; 질문·해결·제약·근거·작성일·검증일·검토자 기록. 내용 해시로 완전 중복 탐지, 문제 키워드/검색 유사도로 중복 후보 비교(자동 병합 금지). 공식 지식 충돌 시 우선순위는 공식 → 승인 경험 → 미확인 추론. 미검증 후보는 사용자 일반 검색에 노출하지 않는다.
승인된 경험도 원본 근거가 폐기되거나 접근 철회되면 검색 제외/재검토. 공개 범위는 근거의 최소 접근 범위를 상속하며 확대 승인 시 별도 검토한다. 공식 문서 승격은 사람 검토 후 별도 PR로 수행한다.

## 보존과 복구
GCP는 기본적으로 콘텐츠 영구 저장 금지. 로그에는 요청 ID, 사용자 ID, 상태 및 지연만 기록한다. 사내 원본 대화·이력 보존 기간/삭제 정책은 회사 승인 필요. 인덱스 삭제와 DB tombstone/원문 삭제의 차이를 구분하며 백업 보존도 포함한다. 암호화된 백업과 실제 복구 테스트를 P3 Gate에 포함한다.
- GitHub 원천 접근권한을 철회했을 때 스냅샷, 색인, 인용, 파생 경험을 함께 무효화한다.

## 참고
- Projects API: https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-api-to-manage-projects
- Spring AI RAG: https://docs.spring.io/spring-ai/reference/rag/index.html
- pgvector: https://github.com/pgvector/pgvector
- Lucene: https://lucene.apache.org/

## 성장 데이터 및 업무 문서
공식 문서가 부족하면 AI가 검토 가능한 문서 초안을 작성하고 비공개 업무 저장소의 PR 및 검토 흐름을 이용한다. 공식 지식 자동 승격은 금지한다. 성장 데이터는 한국어일 필요 없이 영어/JSON/Markdown/임베딩 등 효율적인 기계 형식을 사용할 수 있으나 메타데이터와 근거, 접근 범위, 버전, 검토 상태는 필수이다. [기억](../ai/MEMORY.md) 참고.
추가 논리 엔티티 후보: task, task_dependency, execution_checkpoint, virtual_desktop, window_instance, tool_definition, plugin_version, plugin_review, helpdesk_ticket, helpdesk_event, collaboration_message. 실제 DDL은 검증 후 확정한다. 개인 기억 및 업무 원본은 Public 개발 저장소에 전송하지 않는다.

## 기능 확장 논리 데이터 후보 (D-029)

plugin_request: original_task_id, owner_id, workspace_id, requested_capability, plan_version, state, continuation_ref(만료/취소 가능). plugin_version: plugin_id, version, manifest, source_commit, artifact_digest, approval_ref, review/test_report_ref, status. capability_registry: capability, tool_id, active_version, permission_schema, supported_input, visibility. tool/window instance에 승인된 version과 인가된 dataRef를 연계하고 개발 Job/검증/승인/등록/rollback 이벤트를 감사 ID로 연결한다. source commit·artifact·승인 digest 불일치 시 활성 금지. 이 모델은 DDL이 아니며 기존 논리 엔티티 후보를 구체화한다. 원본 첨부와 개발용 합성 fixture를 분리한다.


## 추가 논리 참조 모델 — 설계 후보
Task(소유자/대화/워크스페이스/분류/priority/상태 및 결과), task_step(순번/의존성/유형/상태/입출력 참조), execution_attempt(lease/heartbeat/시도/결과), checkpoint(완료된 step, 다음 step, artifact/revision, 인가·정책 버전), task_event(sequence, actor, scope, trace), resource_lock(resourceKey/owner/lease/version), dedup_link(인가된 공통 분석 작업 연결 및 개별 요청자 권한) 등으로 업무와 실행/모델 호출을 분리한다. P1 임시 세션과 이후 영속화의 차이를 유지한다. 실제 DDL·transaction과 lease 전략은 후속 PoC에서 확정한다.
Workspace/Window 모델에 viewport(pan/zoom), world 좌표, z-order, lifecycle/focus, toolInstanceId, artifactId/revision, saved layout revision을 관리한다. 인증 세션과 Conversation, Task 및 Window는 동일 객체가 아니다. 복원 데이터에는 secret/키 입력/쿠키/PTY 인증을 저장하지 않는다.
Feedback/Decision Memory, SkillVersion/Certification, EvaluationRun/Result, DelegatedPolicy, scheduled_task_definition은 아직 검토안이며 현재 테이블 추가를 요구하지 않는다. 저장소·스키마·보존은 승인 전 미확정. [성장 평가](../ai/GROWTH_EVALUATION.md), [능동 업무](../operations/PROACTIVE_OPERATIONS.md).

## 범용 Agent 실행 및 Artifact 논리 모델 — 후보
기존 Task/step/attempt/checkpoint 정본에 agent_run(task_id, runtime_type, runtime_version, opaque_session_ref, remote_run_ref, context_ref, budget, state, trace), artifact(id, owner/team/task, storage_ref, revision, media_type, bytes, sha256, source_refs, validation_ref, sensitivity, retention, state), artifact_access/transfer 또는 기존 ACL·Audit의 연계 후보를 정의한다. 물리 테이블 추가는 구현 전 검토; 모델의 결과 텍스트를 실제 파일/원격 성공으로 취급하지 않는다. 제품 Plugin artifact의 승인·활성화 계약과 일반 결과 파일을 구분한다. 생성 경로는 task별 격리하고 실제 파일·hash·해당 권한을 검증 후 publish, 후속 작업 및 다운로드/전송은 인가된 참조만 사용한다. 사내 정본, GCP 영구 저장 금지 및 기존 정책 유지.

## 전사 지식 DB 기준선 (D-047/D-048)
[전사 지식 아키텍처](KNOWLEDGE_ARCHITECTURE.md), [분류 체계](KNOWLEDGE_TAXONOMY.md), [상세 관계형/벡터 DB](KNOWLEDGE_DATABASE.md), [Ingestion](KNOWLEDGE_INGESTION.md), [Retrieval](KNOWLEDGE_RETRIEVAL.md)가 위 초기 논리 모델을 확장한다. 조직/부서/Space/권한과 taxonomy/문서 type/profile을 분리하고 정형 entity/fact/관계/temporal 및 source→revision→chunk→embedding lineage를 보존한다. IT 도메인은 최초 seed에 불과하며 부서 추가 시 Core schema 복제 금지. 구현 상세·실측은 미확정.

## 지속 대화 DB — D-050 후보
[Conversation Data Model](CONVERSATION_DATA_MODEL.md)의 Channel/Topic/Conversation/Turn/Part·assignment/ordered event, context manifest·private summary/memory/source lineage 및 task origin refs가 기존 conversation/message/ai_run/task/evidence 논리 모델을 확장한다. D-048 tenant/Space/ACL 및 source 권한을 준수하며 개인 대화/요약을 전사 vector corpus에 자동 편입하지 않는다.

## 창/Tool/실행 바인딩 데이터 — D-053 후보
기존 workspace_layout/window_instance/tool_definition/task/artifact/agent_run 모델에 window mode/normal world bounds/viewport version/z-rank/locked, tool_instance(toolId/version/owner/workspace/state), window_binding(bindingId,instanceId,dataKind,authorizedRef/revision,origin turn/topic/task/run/attempt,remoteSession ref,sequence,expiry,visibility,state), ui_command_event(command id,expected layout version,target,origin,ACK) 연결을 검토한다. 권한·기하 상태·runtime 수명 분리, 사용자/팀/조직 경계의 FK 및 CAS 검증. secret/remote cookie/raw credentials 및 실행 명령을 layout에 저장하지 않는다. [계약](../ui/MULTI_WINDOW_TOOLS.md), [Viewport](../ui/FREE_FLOATING_DESKTOP.md).

## Mini App 영속 저장 (D-055 후보)
[논리 모델](../execution/MINI_APPS.md): app/app_version/app_permission/app_activation/app_instance/app_data, 조직 복합 FK 및 private 기본 ACL, source/build/test artifact digest, immutable version과 활성 pointer, 선택적 데이터 및 schema revision. 비공개 사내 정본, 앱 내용·입력 자동 RAG 학습 또는 공유 금지. Backup/restore·retention·version rollback 별도 검증.
