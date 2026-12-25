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

## Help Desk 계약 보완 — 후보
기존 tickets 경로에서 직원의 본인 요청 접수·목록·상세/진행 상태 조회를 지원한다. 답변·근거·이관 및 알림 결과·GitHub 동기화 상태·해결 확인/재개는 상태별 권한을 검증하고 감사 이벤트로 남긴다. 예를 들어 answer/confirm/reopen 같은 전이 명령은 별도 Use Case로 모델링하며 임의 PATCH로 팀장 승인이나 상태 검증을 우회하지 않는다. 장기 처리·동기화는 202 + ticket/task ID와 조회 또는 SSE를 검토한다. API 경로/필드 확정은 별도 승인 후 진행한다.
