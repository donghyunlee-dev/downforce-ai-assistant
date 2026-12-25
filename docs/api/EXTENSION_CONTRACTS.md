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
