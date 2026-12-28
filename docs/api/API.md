# Downforce AI Assistant — API 설계

> 버전 0.1 · 계약 초안 · 경로 및 Payload는 구현 전 검토 대상

## 공통 계약
Base Path /api/v1. HTTPS, UTF-8 JSON, 세션 기반 사용자 인증(사내 OIDC 후보, 미확정), CSRF 방어 및 서버 인가. GET은 읽기, POST는 신규 생성/명령, PATCH는 부분 상태 갱신, DELETE는 제거. UTC ISO-8601 시각, UUID 내부 ID, GitHub node ID 별도 유지. 오류는 application/problem+json과 code, traceId, retryable을 제공한다. 스트림에는 별도의 오류 이벤트를 사용한다.

## 외부 사용자 API
| Method | Path | 단계 | 목적 |
|---|---|---|---|
| GET | /api/v1/me | P1 | 인증 사용자 및 권한 |
| GET | /api/v1/status | P1 | 접근 범위 내 서비스 상태 |
| POST | /api/v1/conversations | P1 | 대화 생성 |
| GET | /api/v1/conversations | P1 | 본인 대화 목록 |
| GET | /api/v1/conversations/{id}/messages | P1 | 본인 대화 메시지 |
| POST | /api/v1/conversations/{id}/runs | P1 | 질의 접수, 202 및 runId |
| GET | /api/v1/runs/{id} | P1 | 대기/실행/완료 상태 |
| GET | /api/v1/runs/{id}/events | P1 | SSE 스트림 |
| POST | /api/v1/runs/{id}/cancel | P1 | 취소 요청 |
| GET | /api/v1/projects/{id}/items | P2 | 권한 내 Project 정형 조회(cursor) |
| GET | /api/v1/sources/{id} | P2 | 출처 메타데이터 및 접근 가능한 원문 |
| POST | /api/v1/knowledge/search | P3 | 권한 필터 검색 |
| POST | /api/v1/sync-runs | P3 | 관리자 동기화 명령 |
| GET | /api/v1/sync-runs/{id} | P3 | 동기화 상태 |
| GET | /api/v1/experiences | P4 | 경험 목록/검토 |
| PATCH | /api/v1/experiences/{id} | P4 | 관리자 검토(버전 조건) |
| POST | /api/v1/voice/transcriptions | P5 | 오디오 업로드 및 STT |
| POST | /api/v1/voice/speech | P5 | TTS, audio 응답 |
| GET/PUT | /api/v1/workspace/layout | P5 | 본인 화면 상태 조회/전체 저장 |
| POST | /api/v1/jobs | P6 | 승인 대상 작업 생성 |
| POST | /api/v1/jobs/{id}/approve | P6 | 변경 범위 승인 |
| POST | /api/v1/jobs/{id}/cancel | P6 | 취소 요청 |
| GET | /api/v1/jobs/{id} | P6 | 상태/결과 |

권한이 없는 ID는 정보 노출을 줄이는 일관된 404 또는 403 정책을 적용한다. 목록은 cursor/limit, 정렬 필드 allowlist. 변경 요청 Idempotency-Key와 본문 해시를 저장하고 동일 키·다른 본문은 409.

## 대화 요청과 스트림
```http
POST /api/v1/conversations/{id}/runs
Content-Type: application/json
Idempotency-Key: <uuid>

{"message":"내 담당 진행 중 업무 알려줘","projectId":"<internal-id>"}
```
```json
{"runId":"<uuid>","status":"QUEUED","eventsUrl":"/api/v1/runs/<uuid>/events"}
```

SSE 이벤트: status, delta, citation, ui.open, done, error, heartbeat. P1은 status/delta/done/error/heartbeat만 필요. 각 이벤트는 runId, sequence를 포함한다. 예:
```text
id: 1
event: status
data: {"runId":"<uuid>","sequence":1,"status":"RUNNING"}

id: 2
event: delta
data: {"runId":"<uuid>","sequence":2,"text":"조회 결과를"}

id: 3
event: done
data: {"runId":"<uuid>","sequence":3,"status":"SUCCEEDED"}
```
분리된 POST/GET 구조로 EventSource GET 구독을 지원한다. 쿠키 세션은 same-origin으로 제한하고 URL에 인증 토큰을 넣지 않는다. P1 재접속은 제한된 메모리 이벤트 버퍼와 Last-Event-ID로 동일 Run을 재구독; 버퍼 만료 시 상태 조회로 대체하고 재생성하지 않는다. P2 이후 완료 메시지와 Run 상태는 사내 저장소에서 복구한다. 장기 연결은 heartbeat, proxy buffering off, idle timeout을 설정한다.

## 출처 및 UI 계약
```json
{"sourceId":"<uuid>","type":"GITHUB_FILE","label":"auth-api/README.md","url":"https://github.com/<org>/<repo>/blob/<sha>/auth-api/README.md","revision":"<sha>","locator":"heading or lines","retrievedAt":"2026-12-23T12:00:00Z"}
```
Project 상태는 project/item/field ID 및 조회 시각을 별도 보존한다. 출처 링크는 허용된 GitHub 호스트와 Repository 범위 확인 후 발행한다. UI 이벤트 예: {"type":"CODE","sourceId":"<uuid>","title":"인증 설정"}. 허용 타입은 CODE, DOCUMENT, PROJECT, ACTIVITY. 임의 URL/HTML 또는 Shell 명령은 UI 이벤트로 수신하지 않는다.

## 사내 내부 계약
P1은 Ollama native API /api/chat (stream=true), /api/tags로 Health와 모델 목록을 확인한다. 외부 사용자에게 해당 API를 프록시 그대로 제공하지 않는다.
P2+의 BFF → Knowledge Service는 /internal/v1/conversations, /internal/v1/runs, /internal/v1/runs/{id}/events 등 동일 도메인 계약의 내부 전용 경로를 사용한다. 단기 서명 토큰과 correlation ID를 검증하며 실제 사용자의 소유권과 Project별 접근 범위를 다시 확인한다. 포트는 loopback만 사용한다.
GitHub GraphQL/REST 요청은 사내 Adapter 내부에서 실행하며 도구 입력은 schema와 allowlist로 검증한다.

## 상태 및 오류
| code | HTTP(스트림 시작 전) | 의미 |
|---|---|---|
| AUTH_REQUIRED | 401 | 인증 필요 |
| ACCESS_DENIED | 403/404 | 권한 없음 |
| INVALID_INPUT | 400 | 입력 검증 실패 |
| CONFLICT | 409 | 상태/버전/멱등 충돌 |
| QUEUE_FULL | 429 | 대기열 제한 |
| PROVIDER_UNAVAILABLE | 503 | 터널 또는 Ollama 장애 |
| GITHUB_UNAVAILABLE | 503 | GitHub 조회 실패 |
| UPSTREAM_TIMEOUT | 504 | 외부 응답 제한 시간 초과 |

Job 상태: PROPOSED → AWAITING_APPROVAL → QUEUED → RUNNING → SUCCEEDED/FAILED/CANCELLED/UNKNOWN. UNKNOWN은 변경 결과를 확정하지 못한 상태이며 원격 결과 대조 후 운영자 확인을 거친다. 승인 시 대상·내용 해시·기한·예상 변경 버전이 고정되며 실행 전에 권한 및 최신 상태를 재검증한다. 취소가 이미 발생한 원격 변경을 되돌린다고 약속하지 않는다.

## 추가 계약
기존 계약은 초안이다. 작업 승인 권한, UI Command 12개, Workspace 다중 인스턴스, Plugin/Help Desk/협업의 후보 계약은 [확장 계약](EXTENSION_CONTRACTS.md)에서 관리한다. 모든 실행 요청은 서버-side 권한·정책 재검증을 거친다.

범용 Agent 실행은 기존 Task/Run 및 확장 계약을 재사용한다. 업무별 전용 생성 API 없이 권한이 있는 입력 참조 및 artifact 결과, 독립 agentRun/Runtime mapping, 진행 및 승인 이벤트를 제공하는 후보는 [확장 계약](EXTENSION_CONTRACTS.md) 및 [Agent Runtime](../execution/AGENT_RUNTIME.md)에 정의한다.

## Knowledge API 연계
기존 대화 API가 [지식 검색 파이프라인](../data/KNOWLEDGE_RETRIEVAL.md)을 이용한다. 독립 검색/카탈로그/수집/평가 API 후보는 [확장 계약](EXTENSION_CONTRACTS.md) 참조. 사용자 및 Agent는 동일 ACL/근거 반환 계약을 사용한다.

## 지속형 대화 API 후보 (D-050)
기존 conversation/run 및 SSE API 호환을 검토하면서 사용자는 default Assistant Channel에 Turn을 접수하고 내부 Conversation Manager가 분류·생성한다. 새 API는 채팅방 생성 강제를 제거하되 기존 다중 Conversation 접근을 보존한다. [확장 계약](EXTENSION_CONTRACTS.md), [대화 구조](../ai/CONTINUOUS_CONVERSATION.md).
