# Downforce AI Assistant — 데이터 및 지식 저장 구조

> 버전 0.1 · 논리 모델 · DDL은 단계별 확정 후 작성

## 저장 원칙
공식 지식은 사람 관리 GitHub가 정본이다. AI 경험의 정본과 원본 이력은 사내 PostgreSQL 또는 별도 관리 저장소에 두고, 검색 색인은 언제든 재생성 가능하도록 한다. 초기 제안은 PostgreSQL로 단일화하고 GitHub 공식 문서를 자동 수정하지 않는 것이다.

| 영역 | 원천/저장소 | 신뢰 | 검색 반영 |
|---|---|---|---|
| 공식 지식 | GitHub + 사내 버전 스냅샷 | 우선 | 권한 있는 현재 활성 revision |
| AI 경험 | 사내 PostgreSQL | 검증 상태에 따름 | APPROVED만 기본 반영 |
| 원본 이력 | 사내 PostgreSQL/향후 파일 저장 | 증거 | 기본 공유 검색 제외, 개인/관리 권한 한정 |
| 검색 색인 | Lucene 또는 PostgreSQL+pgvector | 파생 | 원본 ID 및 revision 연결 |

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
기본 실험: Markdown 구조 기반 섹션 분할, 경로·제목·코드 식별자·한국어 질의 검색. Lucene BM25 및 Korean Analyzer(Nori 후보)를 평가한다. 관련 문서의 실제 조각을 모델에 전달하므로 키워드 검색도 retrieval-augmented generation의 한 형태다. 문서 의미 검색은 Qwen3-Embedding 0.6B 또는 BGE-M3와 pgvector 후보의 비교 평가 후 도입 여부를 결정한다. 장기 기억의 벡터 검색은 별도 필수 검증 대상이다.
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

## 성장형 기억 확장 논리 모델

P3에서 문서 index와 기억 벡터 검색 기반을 실험하고 P4에서 검토된 기억을 활성화한다. 기존 `experience/experience_revision` 및 `source/source_revision/knowledge_chunk`를 재사용·확장하고 중복 정본을 만들지 않는다. 다음은 실제 DDL이 아닌 논리 모델이며 초기 PostgreSQL 단일 DB에서 schema 또는 테이블로 분리한다.

| 영역 | 엔티티 후보 | 최소 필드/용도 |
|---|---|---|
| identity | persona, persona_version | agent_id, role, principles, language_policy_ref, version, approved_by, effective_at |
| knowledge | source, source_revision, knowledge_chunk, embedding | 기존 원문/문서 chunk 유지; document embedding은 chunk와 연결 |
| memory | memory_item, memory_revision | agent_id, type(SEMANTIC/EPISODIC/PROCEDURAL/ORGANIZATIONAL), subject, structured_content(JSONB), normalized_text, original_language, scope/ACL, confidence, importance, status, version, created_at, last_verified_at, last_accessed_at, access_count |
| memory | memory_evidence, memory_embedding, memory_relation | 출처 revision/evidence/locator와 최소 권한, memory_revision_id/model_digest/dimension/vector/index_status, supersedes/conflicts/related 관계 |
| experience | task, task_execution, task_feedback, reflection | 환경, 시도/실패/성공, 실제 검증 및 제한, 피드백, 원인, 개선 후보, evidence; 기존 experience와 매핑하여 중복 저장 방지 |
| organization | department, member(기존 user_account/membership 활용), responsibility | 소속, 담당 서비스, 대체 담당자, 역할 유효기간; 인가 원천은 resource_grant/policy |
| working | conversation, message, ai_run, task | 사용자/작업 Context, 만료, Queue 상태. Redis는 캐시 후보로만 사용 |
| management | memory_job, memory_review, audit_event | 추출/embedding/통합 작업, review version/actor/decision, 실패/재시도, audit trace |
| governance | action_policy, execution_plan, approval_decision | 정책 버전, 정규화 계획 hash, 승인자/범위/대상/만료와 기존 approval/job 연계 |
| collaboration | communication_channel, collaboration_message, task_assignment | 공급자/remote ID/스레드, 수신·발송 상태, 대상/담당자, 정책 및 감사 참조 |

원본 문서 index와 memory index의 차이는 [Memory](../ai/MEMORY.md) 참조. 승인 및 출처 검증이 완료되고 index 준비된 revision만 검색 가능하게 한다. 모델 변경 시 새 model_digest/dimension으로 재색인하고 검증 후 활성 전환한다. 벡터/캐시를 정본과 혼동하지 않는다. source 변경·철회 시 관련 기억을 stale/review/revoked로 전환하고 조회 시 즉시 차단하며 파생 index도 무효화한다. 메모리 수정/롤백은 revision 단위, 승인 상태 및 최신 원천/ACL 재검증 후 수행한다. 개인정보/비밀, 원문 및 backup은 비공개 사내 영역에만 존재해야 한다.

## 검색 선택 기준 보완
문서 RAG는 기존 Lucene 키워드 검색 기준선을 유지한다. 장기 기억의 의미 검색(벡터 기반)은 확정 목적이므로 P3~P4에서 pgvector 등 후보를 반드시 검증한다. 문서용 pgvector의 전면 도입을 강제하지 않는다. 기존 chunk 평가와 별도로 memory-level 평가를 수행한다. BGE-M3, Qwen3-Embedding 0.6B 및 reranker는 후보이며 언어·메모리·속도·정확도 실측에 따라 선택한다.
