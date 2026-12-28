# 지속 대화 데이터 모델 및 이벤트 계약

> D-050 설계 후보 · PostgreSQL 논리/물리 모델, DDL은 승인·실제 버전 검증 후 작성. 기존 DATA_KNOWLEDGE 및 D-048 전사 DB 모델의 conversation/message/ai_run/task/evidence를 확장하며 중복 정본 생성 금지. 모든 시험 NOT_RUN.

## 모델링 원칙
사용자에게 보여주는 timeline(Channel), 논리 Topic/Conversation, 원문 Turn/Message, 실행 Task/Run, memory를 정규화한다. 조직/사용자 소유권과 지식 접근 scope를 분리. 기본 Channel은 organization/user/assistant identity에 하나, 여러 device/session에서 공유하되 접근권한은 매번 검사한다. 사용자 의도·원문·실행·승인 이력을 분류 변경으로 수정하지 않으며 파생 projection/summary/index만 rebuild. D-048 tenant 복합 FK, scope 및 RLS 후보와 동일 규칙을 적용한다.

[편집 가능한 논리 ERD](../architecture/CONVERSATION_ERD.drawio)

## 엔티티 명세
공통 organization_id 및 owner principal, UUID, created/recorded timestamps UTC, revision/status/optimistic version 적용. 동일 소유 Channel의 연관 객체는 composite FK(organization_id, channel_id, id) 또는 동등한 DB constraint를 적용하고 user ownership을 검증한다. 외부 runtime opaque ID/브라우저 ID는 권한 증표가 아니다. API에서 노출 ID는 server-issued. 세부 컬럼의 nullable/type/DDL/인덱스는 migration 전 검증.

| Entity | 핵심 필드 및 제약 |
|---|---|
| assistant_identity | id, persona_version, state; persona/정책 정본 참조 |
| assistant_channel | id, org_id, owner_id, assistant_identity_id, kind, state, last_sequence, version; UNIQUE(org,owner,assistant,kind) for DEFAULT; login session FK로 귀속 금지 |
| client_session / connection_ref | 기존 auth session/device/stream subscription ref, principal, expiry/revocation; message 보존과 독립 |
| topic | id, channel_id, label, normalized_title, lifecycle, current_revision, first/last_active_at, scope_ref; active/dormant/archived/deleted; 같은 이름이어도 distinct goals 허용 |
| topic_revision / topic_link | topic title/description, profile/source, reason, related/parent type, effective/recorded, revision; 연관 topic 동일 channel 검증, hierarchy cycle 금지, 분류 개선 이력 |
| conversation | 기존 id, owner/channel_id, primary_topic_id, title, lifecycle, created_at, last_turn_at, version, parent_thread_ref, scope_ref; Topic 내 복수 Thread, channel 일치 |
| conversation_link | source/target_thread, relation type related/branch/resumed_from, linkage reason/actor, validity, same-channel FK; 실제 실행을 병합하지 않음 |
| turn | id, channel_id, client_request_id, request_hash, accepted_seq, accepted_at, state, input_mode(text/voice), accepted_acl_version; UNIQUE(channel,client_request_id), UNIQUE(channel,accepted_seq); payload mismatch conflict |
| message | id, channel_id, turn_id, role/actor, reply_to_message_id, origin_task_id nullable, message_kind, content or secure body_ref, content_hash, status, recorded_at, watermark; 불변 final 원문, 교정/회수 revision; 동일 Channel reply FK |
| message_part | id, message_id, ordinal, source span start/end 또는 attachment reference, intent_label, hash, type; UNIQUE(message,ordinal), span 유효성·message ownership 검증 |
| conversation_message_assignment | id, conversation_id, part_id 또는 whole-message part, assignment_revision, association kind primary/related, routing_ref, current_flag, effective/recorded, correction_by; 같은 channel only, 동일 활성 link 유일, primary는 Part별 하나(복합 의도는 Part 분할) |
| routing_decision / routing_candidate | turn_id/part_id, action, thread/topic candidate refs, signal/reason, confidence/margin, classifier/model/profile version, source evidence refs, expected version, state proposed/committed/overridden; 모델 설명 전문과 비인가 score 저장 금지 |
| thread_focus / user_correction | client/session 범위 선택·last_user_focus, actor/time/version, correction target, previous/new association ref, reason; 백그라운드 결과로 자동 사용자 focus 갱신 금지 |
| timeline_event / event_outbox | channel_id, monotonic event_seq, event_id, turn/message/thread/task/run refs, event_type, payload_ref, source_event_id, policy_version, delivered_at; UNIQUE(channel,event_seq), UNIQUE(source,source_event_id) 멱등 |
| ai_run / task / agent_run | 기존 정본 확장: origin turn/part/conversation_id, run attempt, correlation ID, context_manifest_ref, workspace ref, state, approval ref. per-part split 업무별 ID/복수 task lineage |
| task_conversation_ref | task_id, conversation_id, ref_kind origin/related/result, scope, FK. origin immutable; 사용자 정정은 미래 routing의 별도 관계, 승인/실행 기록 수정 금지 |
| context_manifest / context_item_ref | run_id, accepted cutoff, route version, auth scope/ACL/policy/model/tokenizer/profile version, budget, item kind/reference/revision/locator, token count, reason, order; payload 저장 대신 provenance refs 우선 |
| conversation_summary / summary_revision | thread_id, segment/rolling kind, version, seq range/cutoff, baseline version, generated_at, status, hash, model/prompt/profile, sensitivity/retention; published active ptr, CAS, 범위/lineage 검증 |
| summary_message_ref | summary_revision_id, message_part_id, source sequence/locator, assignment version, coverage/proof; same channel ref |
| personal_memory / personal_memory_revision | id, owner/org, kind preference/episodic/decision/feedback, typed value/text, scope, validity, status, source refs, confidence, hash, reviewed/approved_by if required, supersedes, privacy, ttl/retention; state and provenance |
| memory_source_ref | memory_revision, message part or official/experience evidence/Task result ref; typed FK/registry, source ACL 교집합 |
| private_recall_projection / private_embedding | owner+org+scope, source kind/topic/summary/memory revision, model/profile/generation/dimension, key terms/vector, valid state/ACL version; 다른 사용자나 공용 지식 projection과 격리 |
| conversation_job / memory_review / retention_event | summary/index/rebuild/extract/review/erase operation, source cutoff/generation/idempotency, lease/retry/change/approval/audit/tombstone; 기존 Job/Approval/Audit 재사용 |

Topic/Conversation을 Knowledge Space의 분류 ID와 혼용하지 않고 optional entity/category reference 및 권한 있는 association만 관리. Private memory는 D-048 공식 document/experience로 자동 upsert하지 않는다. 공용 승인 경험은 기존 experience_revision/evidence 및 knowledge index를 별도 생성·연계한다. 첨부 및 결과는 기존 artifactId/revision 및 ACL을 이용하고 원본 경로 공유 금지.

## 저장 예시 (합성 별칭)
| 데이터 | 저장값 예시 |
|---|---|
| assistant_channel | CH-1 (owner U-1) |
| topics | T-INFRA, T-AUTH |
| conversations | C-A1(T-INFRA), C-B1(T-AUTH) |
| turn 101/message M1 | "Disk 장애 원인 분석" → Part P1→C-A1→Task A |
| turn 102/message M2 | "신규 API 인증 구조는?" → Part P2→C-B1, 일반 질의 |
| turn 103/message M3 | "아까 Disk 문제는?" → Part P3→C-A1, Task A 현재 상태 확인 |
| event 104 | Task A result, origin M1/C-A1/Task A (다른 활성 Thread에 저장 금지) |
| turn 105/message M4 | "API 문서 정리와 Disk 기록 확인" → P4a→C-B1, P4b→C-A1, 사용자 원문 M4는 하나 |
| summaries | C-A1 revision S-A2 covers M1/P1, M3/P3, Task A refs; C-B1 별도 S-B1 |
| memory | 개인 선호 후보 MEM-1 및 승인 경험의 별도 reference; 전사 색인에 raw M1~M4 배치 금지 |

정정 "M3는 다른 Disk 장애였어" → 새 routing/correction revision, Part association을 명시적으로 수정/검토하고 원본 M3·기존 Task 상태·이전 승인·표시 이력 보존. 잘못된 summary와 stale projection은 recall에서 제외/재생성. 이미 실행한 결과를 다른 Task의 성과로 바꾸지 않는다.

## 트랜잭션 / 상태 및 순서
접수 trans: 서버 인증/권한 scope 확인, (channel,request_id) 조회 및 hash 대조, channel sequence 배정(lock 또는 atomic UPDATE 반환 후보), user Turn, Message, event/outbox commit 후 ACK. 네트워크 재시도는 동일 idempotency key로 기존 ack 반환. 다른 payload에 동일 key는 conflict; 다른 사용자 scope 공유/ref reuse 금지. Routing은 accepted turn/cutoff 및 expected route version으로 비동기 확정, outbox race 시 중복 Thread/Task 생성을 방지하기 위해 고유 key (turn,part,operation type,route version) 및 transaction/lease 사용. 복합 Part마다 고유 key와 source span.

Turn state 후보 ACCEPTED→ROUTING→CLARIFICATION_REQUIRED/ROUTED→RESPONDING/WAITING_TASK→ANSWERED/PARTIAL/FAILED/CANCELLED. Task state 및 Topic/Thread lifecycle은 별도(Topic dormant/archived, Thread open/dormant/closed/archive); topic switch/close는 자동 Task cancel 아님. 진행 이벤트는 Task Scheduler의 sequence 및 origin refs를 변환한 idempotent projection. Background 결과 event는 channel receive sequence와 실제 발생 시각/causal origin 둘 다 기록, 최신 active focus 결정에 포함하지 않는다. Stream deltas는 provisional, 최종 성공/부분/취소/오류와 실제 message commit 구분. 동일 message revision·chunk offset으로 재접속/중복 방지. Topic 전체 projection은 각 message의 original order 및 related link를 사용, global timeline에 복합 입력은 1회 표시. Channel seq gap 발생 시 확정 snapshot+cursor 조회로 복구; event replay retention 만료 처리.

요약/Memory job은 cutoff와 expected revision/assignment/ACL을 기록. 유효 범위를 넘어선 요약 금지. 새로운 message 및 정정 도착 시 CAS 기반 교체 또는 재계산. 승인/외부 전송은 기존 idempotency 및 UNKNOWN 처리 유지. DB 트랜잭션과 외부 runtime/색인의 atomic commit을 가정하지 않으며 outbox consumer·reconcile·generation 활성화·fail closed 사용.

## 물리 설계 후보
- 기존 PostgreSQL 기반 관계형 정본을 확장. B-tree (org,owner,assistant,kind), (org,channel,event_seq), unique request key, (channel,topic,state,last_active), (conversation,active,assignment seq), (message,part.ordinal), (conversation,summary_kind,current_version), (owner,scope,memory_type,state,valid_until) 및 origin_task/turn source 참조. 실제 workload explain으로 확정. FK 인덱스/unique/CHECK/nullable 통제와 cascade 정책 설계.
- 대화 검색은 user/organization/space filter 및 RLS 후보, private sparse/dense projection (model-specific dimensions)으로 구성하고 요약/title/entity를 우선 색인, 모든 원문을 전사 vector에 적재하지 않는다. 원문 search는 승인된 개인 목적/retention 범위 및 source ACL. 동일 pgvector 엔진을 사용해도 public/team knowledge corpus와 namespace/schema/projection 역할/권한을 분리. model/profile/version 변경 시 새 generation rebuild & rollback.
- client/device 다중 접속과 timeline paging은 sequence cursor, snapshot/replay, read-after-write 일관성. 마지막 읽음/선택 상태는 사용자 또는 device별로 구분, Task 관련 event를 현재 탭 index만으로 주소 지정 금지. 캐시는 org/owner/scope/policy/ACL/generation 및 context cutoff 기반. connection pool principal 컨텍스트 누수·bypass role 부정 시험 필요.
- Partition은 실제 증가량/retention/쿼리 pattern 측정 후 결정. room/topic/부서마다 table 자동 생성 금지. time-based event partition 후보는 unique/PK에 partition key 포함과 global idempotency 정본 제약 고려. raw message 삭제/출처 회수 시 derived summary/memory/embedding/cache/evidence projection의 recall 차단 먼저, purge/보존·backup/감사 정책대로 회수. 권한 철회 후 과거 인가 snapshot을 새로운 요청에 사용 금지.
- 서비스 restart 시 channel/thread/message/task state, summary/manifest 기준으로 재구성하고 runtime ID 만료 대응. 실패한 token stream/Task log가 final 성공인 것처럼 기록 금지. 백업/복구는 기존 PostgreSQL·Knowledge K8와 통합.
