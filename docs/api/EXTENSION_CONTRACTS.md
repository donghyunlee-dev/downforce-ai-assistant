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

## 장기 기억·승인 및 성장 보고 추가 계약 후보

기존 P4 experience API를 유지하면서 Memory Manager용 일반화 계약을 추가 검토한다. 기존 experience는 Episodic/Procedural 후보의 한 표현이며 단일 정본/검토 흐름을 공유한다.
| Method | Path | 목적 |
|---|---|---|
| POST | /api/v1/memory/candidates | 교육/문서/경험 후보 생성, 202 + memoryJobId |
| POST | /api/v1/memory/search | 권한 내 활성 기억 검색, evidence/revision 반환 |
| GET | /api/v1/memory/{id} | 기억 상세, 출처·상태·version(인가된 Inspector) |
| GET | /api/v1/memory/{id}/revisions | Trace/이력 |
| POST | /api/v1/memory/{id}/reviews | 인증된 검토자의 승인/반려, version 조건 |
| POST | /api/v1/memory/{id}/corrections | 정정/롤백 후보 요청; 승인·최신 출처/ACL 확인 |
| POST | /api/v1/memory/{id}/revoke | 정책에 따른 회수 요청·감사 및 색인 무효화 |
| GET | /api/v1/memory-jobs/{id} | 추출/embedding/검토 상태 |
| GET | /api/v1/reports/growth | 권한 내 한국어 성장/업무 보고, 기간 및 평가 근거 |
| GET | /api/v1/approvals/{id} | 계획·영향·근거·payload hash·대상/정책 버전 등 승인 상세 |

기억 생성 요청에 sourceRef, evidence, scope, idempotency key와 trace를 포함하고 AI 응답을 신뢰된 사실로 직접 활성화하지 않는다. Recall 응답은 type, active revision, evidence source/locator, 검증 시각, score(신뢰도와 구분) 등 정규화 필드를 포함한다. 보안상 원문 접근권한이 없는 요청에 기억 내용이나 존재 여부를 누출하지 않는다. 모든 관리 변경은 승인·검토 정책 및 optimistic lock, audit를 적용하고 실제 삭제는 보존 정책에 따른다. Slack/메일 payload의 평문 지시나 모델 산출물을 승인 API의 인증된 사용자 결정으로 변환하지 않는다. 응답·승인 업무 설명은 한국어 기본.
