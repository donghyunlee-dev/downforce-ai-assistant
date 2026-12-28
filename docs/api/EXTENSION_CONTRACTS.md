# 확장 API 및 이벤트 계약 — 설계 후보

기존 /api/v1, JSON, Problem Detail 오류, Idempotency-Key, SSE 및 인증·ACL을 유지한다. 아래 경로/필드는 확정 구현이 아닌 협의용 후보이다.
| Method | Path | 목적 |
|---|---|---|
| GET/POST | /api/v1/workspaces | 본인 Desktop 목록/생성 |
| GET/PUT | /api/v1/workspaces/{id}/layout | 버전 기반 저장/복원 |
| GET | /api/v1/tools | 사용자 권한 내 registry |
| POST | /api/v1/workspaces/{id}/windows | Tool instance 생성 |
| PATCH/DELETE | /api/v1/windows/{id} | 상태 갱신/종료 |
| POST | /api/v1/tasks | 작업 생성, 202 + taskId |
| GET | /api/v1/tasks/{id} | 진행·의존성·결과 조회 |
| POST | /api/v1/tasks/{id}/cancel | 취소 |
| GET | /api/v1/tasks/{id}/events | SSE sequence, resume |
| POST | /api/v1/approvals/{id}/decision | 팀장 승인/반려, payload hash·버전 확인 |
| POST/GET | /api/v1/helpdesk/tickets | 접수/목록 |
| GET/PATCH | /api/v1/helpdesk/tickets/{id} | 요청 상태/부분 갱신 |
| POST | /api/v1/plugins/requests | 개발 요청 |
| GET | /api/v1/plugins/requests/{id} | 검증/승인/등록 상태 |
| GET | /api/v1/plugins | 인가된 활성 plugin |
| POST | /api/v1/collaboration/drafts | Slack/메일 초안 |
| POST | /api/v1/collaboration/drafts/{id}/send | 승인 범위 발송 |
PTY/remote browser는 별도 인증이 적용된 WebSocket session; 사용자가 Task/Workspace의 소유자인지 검증. 연결 토큰은 짧은 유효기간, 재사용 방지이며 URL 기록·LLM 노출 금지.

UI Command envelope 예시:
```json
{"commandId":"<uuid>","runId":"<uuid>","workspaceId":"<uuid>","sequence":1,"type":"OPEN_WINDOW","payload":{"toolId":"document","instanceId":"<uuid>","dataRef":"<authorized-id>"},"schemaVersion":1}
```
UI cursor/highlight command는 target windowId + element reference/좌표, 수명으로 제한. Workspace layout에는 버전 및 소유자, viewport x/y/zoom, window instances, z-index와 허용된 dataRef만 저장한다. Backend UI Command 검증 후 front registry가 실행. 임의 shell/HTML/JS payload를 UI 이벤트로 실행하지 않는다.
Job, task, approval 상태는 각각 분리하고 traceId, resource/version, ownerId, teamId, payload hash 및 remoteId 연계. 이벤트 종류 status, delta, citation, ui.command, task.progress, approval.required, plugin.test-result, done/error/heartbeat. 제한된 replay 및 상태 조회 fallback.

## Terminal / Browser Session 계약 후보
기존 workspace/window 및 task 계약을 재사용하고 remoteSessionId를 별도 발급한다. 서버가 owner/team/workspace/window/task/실행 환경/권한/expiry에 바인딩하며 클라이언트의 임의 sessionId를 신뢰하지 않는다.
| 채널 | 메시지 후보 | 동작 |
|---|---|---|
| SSE | ui.command, task.progress, session.status | 창 생성·포커스·오류·연결 상태 및 출처 참조 |
| PTY WSS | input, output, resize, exit, heartbeat, cancel | 인가된 양방향 PTY 입출력 및 lifecycle |
| Browser remote view | frame/RFB 입력, resize, control transfer | noVNC 또는 WebRTC 검증, 화면/입력 전용 |
| 실행 Tool | open_terminal, execute_command, open_browser, navigate_browser, open_document, close_window, update_task | schema 및 인가 검증, 위험 작업 별도 승인 |
Session 생성/종료 API, sequence/replay 범위, reconnect/timeout/최대 세션 수, 사용자·AI 제어권 전환 계약은 OPEN. UI Window를 닫았다고 프로세스가 종료되었다고 가정하지 않으며 종료 확인 후 자원을 회수한다. 승인 및 권한 철회 시 해당 채널을 차단한다. 화면 스트리밍과 실행 제어는 분리한다.

## 자기 확장 요청/재개 계약 후보 (D-029)

Plugin 개발 요청에는 requestId, requester/owner/team, runId, workspaceId, requestedCapability, originalTaskId, authorizedFileRef(만료 가능), idempotencyKey, requiredPermissions, planVersion을 저장한다. 원본 파일을 Hermes 개발 요청 body나 공개 GitHub에 전달하지 않는다. 접수 후 202 + taskId/pluginRequestId를 반환한다. 개발/검증/승인/등록/로드 상태 및 취소는 기존 Task/Approval 계약과 연결한다. Hermes Adapter는 correlation/jobId, progress/log sequence, terminal status, sourceCommit, testReportRef, artifactDigest, manifest 및 errorCode를 반환하도록 설계하되 실제 CLI/SDK/API 지원 검증 전 계약 후보로 둔다.
활성화 승인에 정확한 artifact digest, source commit, manifest 권한 및 정책 버전을 결합한다. UI OPEN_WINDOW은 활성화된 toolId, version, instanceId, authorized dataRef를 포함하고 backend가 소유권·권한·등록 상태 검사 후 발행한다. 완료 이벤트 중복·재연결은 originalTaskId 기준 멱등 처리한다. 새 버전 등록/활성화나 사용자 권한이 달라질 경우 재검증하며 만료/취소는 자동 재개하지 않는다. Plugin UI host 통신은 별도 allowlist message schema·origin/source 검증 후보이며 임의 HTML/JS 실행이나 Core token 공유는 금지한다.


## Desktop UI Command 상세 검토안
명령 명칭은 기존 envelope의 uppercase type을 정본 후보로 유지한다. 대화 중 사용한 점 표기(window.open 등)는 같은 의미의 논리 별칭이며 두 프로토콜을 별도 구현하지 않는다. 구체 schema와 transport는 검증 후 확정한다.

| type | 논리 동작 | 필요한 참조 |
|---|---|---|
| OPEN_WINDOW | window.open | toolId, instanceId, dataRef/artifactId, title, geometry, 권한 |
| CLOSE_WINDOW | window.close | windowId |
| MOVE_WINDOW / RESIZE_WINDOW | window.move / window.resize | windowId, 월드 좌표 또는 크기 |
| FOCUS_WINDOW / MINIMIZE / MAXIMIZE / RESTORE | window 제어 | windowId |
| SWITCH_DESKTOP | workspace.switch | 허용된 target workspaceId |
| ARRANGE | workspace.arrange | workspaceId, 대상 windowId 집합, layout 제약 |
| HIGHLIGHT | tool.highlight | windowId, 구조화 대상 locator 또는 좌표, TTL |
| SET_CONTENT | tool.update | instanceId, 허용된 dataRef, revision |
| GET_CONTEXT (요청/응답 후보) | tool.getContext | 활성 instanceId, 선택 데이터 범위 및 revision |

Command에는 workspaceId, commandId, runId/taskId, sequence, schemaVersion 및 expected layout revision을 연계한다. Backend는 인증 principal, Tool Registry, payload schema, 데이터 접근권, 명령 허용 범위, 버전·순서를 검사한다. Frontend Dispatcher는 현재 권한과 버전에서 유효한 명령만 Window Manager/Tool에 전달한다. 명령 ACK/거부/충돌 상태를 업무 이벤트에 연결하며 AI가 실제 열린 창과 결과를 확인하고 설명할 수 있게 한다. 사용자 조작과 AI 명령 충돌은 expected revision 및 사용자 우선 정책 후보로 처리한다. UI Command는 외부 변경 실행 권한을 부여하지 않으며 실행 권한은 별도 Approval/Execution Gateway에서 검증한다. 화면 스냅샷 대신 선택 range/rowId/locator/dataRef를 사용하되 실제 데이터는 인가된 API로 조회한다.

## 업무 상태 및 이벤트 보완 — 후보
대화 Run, Task, step/실행 attempt, Workspace를 독립 식별한다. 작업 접수는 비동기 202 및 본인 Task 참조; 사용자별 status/queue 위치(공개 가능한 범위)/progress/approval/result events 전달. 완료 전 브라우저가 종료되어도 P2+ 영속 Task를 서버에서 유지한다. 단계별 persist한 상태와 sequence 기반 replay/reconnect, 상태 조회 fallback을 사용한다. 실시간 이벤트에는 다른 사용자의 대화·업무 내용·첨부 참조가 포함되지 않는다. Task 관리 요청(우선순위 변경, 승인, pause/resume/cancel)은 주체별 권한·상태 버전·멱등성을 검증할 것. 화면 닫기와 업무 취소를 별도 API로 처리할 것. 자세한 실행 설계는 [Task Scheduler](../execution/TASK_SCHEDULER.md).

## 범용 Agent 및 업무 Artifact 계약 후보
기존 Task API를 재사용한다. Core가 taskId/agentRunId와 runtimeInstance/runtimeSessionId/remoteRunId를 내부적으로 연결하고, owner/team/conversation/workspace 및 권한 scope와 수행 예산, plan/policy revision을 바인딩한다. 실제 runtime API는 Core adapter에 감추고 session/run/step 시작, 도구 결과, 상태, 승인 요청, artifact.publish, 최종 증거·실패·취소·UNKNOWN 이벤트를 sequence/correlation과 함께 보존한다.
| 후보 Method/Path | 목적 |
|---|---|
| POST /api/v1/tasks | 목표 + conversation/workspace + authorized input refs; 202/taskId |
| GET /api/v1/tasks/{id}/artifacts | 소유권 및 ACL 내 검증된 결과 |
| GET /api/v1/artifacts/{id} | 검증된 메타데이터 및 revision |
| GET /api/v1/artifacts/{id}/content | 인가된 파일 다운로드/미리보기; 불가 파일명·MIME 검사 |
파일을 직접 만들어야 하는 업무마다 전용 API 생성 금지. 파생 artifact를 다른 단계에 전달할 때 task owner, revision, hash와 목적 권한 검증. 외부 전송 draft는 artifactId/hash, 수신자, 본문·정책 버전을 승인과 결합; 재검증 후 발송하고 원격 결과 불명은 UNKNOWN. [Runtime](../execution/AGENT_RUNTIME.md).

## 전사 Knowledge API 후보 (D-048)
| Method | Path | 목적 |
|---|---|---|
| GET/POST | /api/v1/knowledge/spaces | 인가 범위 지식 공간 조회/승인된 관리 등록 |
| GET/POST | /api/v1/knowledge/taxonomies | 소유 scope 분류/버전 등록 |
| GET/POST | /api/v1/knowledge/document-types | 문서 유형/schema/profile version 관리 |
| GET/POST | /api/v1/knowledge/sources | 인가된 원천 등록·상태 조회 |
| POST | /api/v1/knowledge/sources/{sourceId}/sync-jobs | 승인된 수집 요청(202+jobId) |
| GET | /api/v1/knowledge/ingestion-jobs/{jobId} | 수집·검토·색인 상태 |
| POST | /api/v1/knowledge/revisions/{revisionId}/review | 권한 내 승인/반려/회수 |
| POST | /api/v1/knowledge/search | 인가된 질의·필터·asOf, evidence refs/trace 반환 |
| POST | /api/v1/knowledge/evaluations | 승인된 평가 실행(202+runId) |
경로는 논의용이며 기존 Conversation 질문/응답 API는 유지하고 내부 공통 KnowledgeQueryPort를 사용한다. token/owner/org/space/ACL은 서버 확정. scope/filter는 권한을 좁힐 수만 있다. 검색/응답에는 인가된 citation/상태/기준 시점, 관리자 API에는 review/권한 version·멱등성·감사를 적용한다. [Retrieval](../data/KNOWLEDGE_RETRIEVAL.md).

## 지속형 Conversation API 및 event 후보 — D-050
| Method | Path | 의미 |
|---|---|---|
| GET | /api/v1/assistant/channel | 동일 사용자 default channel, 권한 내 상태/커서 |
| POST | /api/v1/assistant/channel/turns | 입력/선택 context/reply-to 및 idempotency, 202+turnId·acceptedSequence; 기존 대화방 생성 없이 접수 |
| GET | /api/v1/assistant/channel/events | 인가된 timeline paging/reconnect cursor |
| GET | /api/v1/assistant/channel/topics | 자신의 topic 목록/검색, 필터 scope |
| GET | /api/v1/assistant/channel/topics/{topicId}/conversations | 선택 topic 이력/Thread 상태 |
| POST | /api/v1/assistant/channel/turns/{turnId}/routing-corrections | 명시 Part/Thread 정정 및 expected version; 실행·승인 변경 금지 |
| GET | /api/v1/assistant/memories | 자신에게 허용된 개인 기억 목록/근거/관리 상태 |
| PATCH | /api/v1/assistant/memory-preferences | 승인된 정책 범위의 자동 기억 일시정지/재개 후보 |
| GET/PATCH/DELETE | /api/v1/assistant/memories/{memoryId} | 사용자 권한 내 조회/정정/회수, 보존 사유·비동기 purge 상태 별도 |
입력 후보: clientRequestId/confirmedText/inputMode/replyToMessageId/explicitThreadRef/taskRef/workspaceRef/allowed selection refs. org/owner/scope는 서버 인증, 요청 ID가 권한 증표 아님. 기존 Idempotency-Key 및 Problem Detail를 유지하고 재시도 payload 불일치는 conflict. 응답 상태 ROUTING/CLARIFICATION_REQUIRED/ROUTED/WAITING_TASK/ANSWERED/PARTIAL/...; G-CONV tests에 연결한다. Events TURN_ACCEPTED/TOPIC_ROUTED/ROUTING_CLARIFICATION/MESSAGE_DELTA/MESSAGE_FINAL/TASK_PROGRESS/APPROVAL_REQUIRED/TASK_RESULT/ERROR/ROUTING_CORRECTED 후보. 공통 payload: channelId/sequence/eventId/turnId/partId/conversationId/topicId/taskId/runId 중 해당 ref, causal origin/revision/occurredAt/state. partial token은 final commit과 구분. 사용자 timeline에 복합 요청 원문 1회·비동기 결과는 원래 업무 귀속, SSE replay/epoch gap snapshot 복원 및 인가 검증. [DB/event](../data/CONVERSATION_DATA_MODEL.md).

## Free-floating 및 Tool binding 상세 후보 — D-052/D-053
기존 windows/workspaces/ui.command 및 Task/Artifact API 계약을 확장한다. window geometry는 world CSS px, viewport mode/zoom/pan/DPR 분리, normal bounds/layoutRevision 추가. OPEN_WINDOW/SET_CONTENT(BIND_VIEW 후보)은 toolId/version, instanceId, bindingId, dataKind, authorized dataRef/revision, origin Task/Run/Turn 및 optional remoteSessionRef를 검증·연계한다. CLOSE_WINDOW는 view dispose이며 cancel Task/remote termination은 별도 승인된 action. ARRANGE는 명시 조건/locked exclusion/preview+undo 후보, MAXIMIZE는 가용 viewport, HIGHLIGHT는 actual target locator/transform. ACK/REJECT/CONFLICT/FAILED를 renderer 상태와 함께 반환하되 실제 업무 완료와 동일시하지 않는다.
| Method | Path | 목적 후보 |
|---|---|---|
| GET | /api/v1/workspaces/{id}/windows | 인가된 Window/Tool 상태 및 layoutRevision |
| GET | /api/v1/windows/{id}/binding | authorized view refs/revision/remote 상태 |
| POST | /api/v1/windows/{id}/binding | 검증된 기존 data/task/remote refs로 view 연결 갱신 |
| POST | /api/v1/ui-commands/{id}/ack | 실행/거부/충돌 ACK·layout version 및 idempotency |
| GET | /api/v1/workspaces/{id}/tool-registry | 허용된 manifest/version/capabilities |
API 경로/SDK 최종 기술 미확정. SSE command/result/progress는 sequence+origin ID, WSS/RFB/remote screen은 별도 승인된 session-bound transport 및 viewport size/frame mapping. Context selection은 range/locator/viewport/dataRef+revision의 서버 검증. [Tool 계약](../ui/MULTI_WINDOW_TOOLS.md) 및 [Viewport](../ui/FREE_FLOATING_DESKTOP.md).

## Mini App 계약 (D-055 후보)
논리 API 후보: GET/POST /api/v1/apps, GET /api/v1/apps/{appId}/versions, POST /api/v1/apps/{appId}/development-tasks, POST /api/v1/apps/{appId}/versions/{versionId}/activation-requests, POST /api/v1/apps/{appId}/launches, POST /api/v1/apps/{appId}/rollback-requests. appId/versionId/owner scope/hash/approval ref 및 Idempotency-Key; 서버가 인가·상태 전이·version provenance 확인. Launch response는 제한 binding/grant이며 사용자 입력·임의 URL/JS를 Core origin에 실행하지 않는다. app.draft.ready/app.activation.required/app.version.activated/app.revoked 및 ui.command는 기존 SSE 계약. data broker 별도 typed schema/ACL. [상세](../execution/MINI_APPS.md).
