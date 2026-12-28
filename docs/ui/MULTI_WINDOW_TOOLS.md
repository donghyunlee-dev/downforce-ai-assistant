# 멀티 윈도우 Tool SDK 및 작업 데이터 바인딩

> D-052 UX 요구를 만족하기 위한 D-053 상세 후보. D-054 미결. 기존 D-012 실제 Terminal/복수 Browser·D-013 동적 확장, D-042 범용 Agent, D-046 Sandbox, D-050 지속 대화 후보 유지. NOT_RUN.

## 객체/책임 및 경계
| 구성 | 책임 |
|---|---|
| Window Manager | windowId, geometry, focus/z-order, normal/maximized/minimized state/restore, user gesture, layout version |
| UI Tool Registry | toolId·version·manifest·renderer lookup/호환 상태, 승인된 Plugin runtime |
| Tool Instance Host / SDK | instance lifecycle, mounted data/session binding, cleanup, context selection, control adapter, visibility/suspend, error boundary |
| UI Command Dispatcher | schema/registry/인가·sequence·expected revision·origin 확인 및 Window API 실행/ACK |
| Task View Coordinator (후보) | Task/Run 이벤트·artifact MIME/semantic type·실행 capability에 따라 적절한 기존 Tool instance 선택, view binding 및 result/update 명령 제안 |
| Core Task Scheduler / Agent Runtime | 실제 업무 실행/계획·Tool calls·Task/Run/승인 상태·분리 Sandbox; Window가 정본 아님 |
| Artifact Manager / Data API | 실제 결과/정형 데이터 refs/revision/hash·검증 및 ACL, Viewer 및 후속 처리용 |
| Remote Session Gateway | 실제 PTY stdin/output·remote frames/control input, session owner/task/environment 및 lease/expiry |

UI Tool과 실행 Tool을 구분한다. 예: Spreadsheet Viewer는 생성된 XLSX/CSV를 실제 표시하고, Python 작업으로 XLSX를 만드는 capability는 Agent runtime이다. 화면 생성이 작업 실행을 승인하지 않는다. Tool의 표시 용도에 따라 instance가 Task 없이 정적 reference를 보거나, 한 Task의 여러 실행 단계(복수 Terminal/Browser) 및 결과 창이 연결될 수 있다. 업무마다 새로운 UI/API/Plugin 개발 금지; 승인된 범용 Viewer와 실제 파일을 우선 활용한다.

## Tool manifest 및 SDK 후보
Manifest: toolId, version, title/type, rendererRef/entrypoint (승인·immutable digest), supported binding types/artifact media & semantic types, schemaVersion, capability declarations, minSize/preferredSize, resize/selection support, visible/suspend policy, permission requirements, host API compatibility, plugin origin 및 approval reference. Core/서버 Registry가 활성/호환 version·scope를 검증. 임의 JS/HTML/inline renderer·URL·credential을 모델이 보내 실행하는 것 금지. 안전한 markdown/table/chart schema 및 Viewer 검증 후 표시. 동적 Plugin은 검토·테스트·승인된 immutable artifact/격리 origin/host message allowlist로만 활성화.

표준 host API 후보: initialize(instanceId, validated binding, SDK version), mount, updateBinding(nextRef/revision), onResize(content size/scale), onVisibility, onFocus, selectContext, snapshotState, restore(migrated state + validated refs), suspend/resume, dispose, emitStatus/selection/ACK. 구현 언어/SDK 타입 확정은 PoC 후. lifecycle 중 동시 callbacks/취소 및 stale version 가드; dispose idempotent, unsubscribe/abort/resource release. 창 위치 move는 renderer 데이터를 재로드하지 않는다. 각 instance에 오류 boundary 및 transient state 독립. lazy load/code splitting과 기본 renderer priority를 검토한다.

## 수명주기 분리
Window state: OPENING→NORMAL→MAXIMIZED/MINIMIZED→RESTORE→CLOSING→CLOSED; pinned/locked/focus 별도 속성. Tool instance state: CREATED→LOADING→READY; hidden SUSPENDED(선택)→READY, FAILED, DISPOSING→DISPOSED. Remote session state: REQUESTED→STARTING→READY/CONNECTED→DISCONNECTED→TERMINATING→TERMINATED/FAILED. Task state는 Scheduler 정본. 상태 전이는 각 책임에서 독립 검증. Window close는 화면과 stream 구독 해제, Task cancel/PTY process 종료는 별도 명시 action 및 TTL/policy. orphan remote interactive session 회수는 lease/heartbeat 및 실제 종료 확인 후 처리. viewport 복원은 task/PTY 명령 재실행을 의미하지 않음. 활성 Task의 동작과 UI renderer suspension을 혼동 금지. 오류/권한 회수 시 relevant view/stream 즉시 제한, 결과가 이미 내려받아졌다면 물리 회수 보장 금지.

## 공통 binding 계약 및 데이터 갱신
windowId → toolInstanceId (version 고정), owner/org/workspace refs; bindingId → authorized task/attempt/run/step refs 및 optional origin conversation/topic/turn, dataKind, dataRef/sessionRef/artifactId, revision/hash, source evidence, streamRef/sequence/cursor, viewMode read-only / interactive / pending, lifecycle/owner/scope/expiry. 모든 refs는 서버 canonical mapping·ACL 및 현재 revision을 검증한다. 자유 텍스트 path/URL을 인가 근거로 사용하지 않는다. client ID는 표시 상태일 뿐 권한 증표가 아니다. 한 Task가 1:N view bindings 가질 수 있고 같은 자료 여러 보기 창도 허용하되 수정은 별도 concurrency/version. UI renderer는 dataRef를 통해 인가된 API로 실제 자료 조회. 이전 binding·stale result event를 새 instance로 전달 금지.

| DataKind | Renderer/실행 채널 |
|---|---|
| PROGRESS / STATUS / APPROVAL | Task Monitor/해당 Tool 상태; SSE 구조화 step/status/실제 오류 및 승인 |
| TERMINAL_SESSION | xterm.js 후보, authorized WSS / 실제 PTY stdout/combined output·stdin·resize·exit |
| REMOTE_BROWSER / DESKTOP | remote Chromium/virtual display, noVNC/WebRTC 후보, 실제 frame/input 및 verified viewport |
| DOCUMENT / PDF / MARKDOWN | 검증 artifact/dataRef, 안전 renderer, citation/locator 및 source revision |
| SPREADSHEET / TABLE | 실제 XLSX/CSV/typed rows 및 sheet/cell range; version/hash, pagination/virtualization, macro/수식/외부 링크 정책 |
| CHART / ANALYTICS | typed chart spec schema + 실제 dataset/수치·단위/기간/근거, ECharts 후보; 임의 code 실행 금지 |
| IMAGE / MEDIA | 검증 image/media artifact MIME·metadata/size/권한, 안전 preview |
| CODE / DIFF | 인가된 repository/commit/path/range, 실제 diff/line numbers, write 승인 |
| UNKNOWN / UNSUPPORTED | generic artifact info + 인가된 다운로드/설명, 필요할 때만 사용자 요청·승인된 Dynamic Plugin 검토 |

Task View Coordinator는 명시 사용자 요구/실행 타입/MediaType+semantic metadata/tool capability 및 기존 창의 lock·focus·origin workspace를 고려하여 OPEN 또는 UPDATE binding 제안. 여러 결과는 자유 배치 창에 독립 표시. same tool/같은 task에 다중 창이 정당하면 instance ID를 분리; 재전송과 중복 결과 event는 동일 view request id로 멱등 방지. 사용자 지정 Tool 우선, 지원하지 않는 파일을 가짜 table/차트로 표시 금지. 자동 화면 열기 policy/사용자 preference 및 focus 관리 후보; 자동 결과가 현재 workspace를 탈취하지 않도록 badge/완료 알림으로 원래 창을 복원할 수 있게 한다.

## UI Command 및 이벤트
기존 Backend schema 검증 + SSE ui.command -> frontend dispatch -> Window Manager/Tool API -> ACK/REJECT/CONFLICT/FAILED의 공통 계약을 유지한다. commandId, origin task/run/turn, target workspaceId/windowId/instanceId, sequence, expected layout version, schema version, bindingRef/revision, approved tool/version 및 reason/TTL 후보. UI command가 실행 tool의 권한을 부여하지 않는다. MOVE/RESIZE는 world geometry, MAXIMIZE는 available viewport mode, ARRANGE는 optional preview/lock/undo plan, HIGHLIGHT는 실제 target ref 또는 변환된 좌표·TTL, SET_CONTENT/BIND_VIEW는 허용 dataRef revision으로만 적용. 사용자 drag/resize version과 AI 동시 수정은 사용자 우선/명시 충돌, 늦은 명령을 조용히 덮어쓰지 않는다.

SSE는 status/task.progress/ui.command/artifact.publish/approval.required/error events와 replay cursor /snapshot fallback. 대량 바이너리 frame/PTY stdin 및 interactive resize는 별도 WSS/remote view transport. ordered progress delta와 실제 terminal frame·tool data를 task/attempt IDs로 연계, 화면 위치나 현재 활성 topic만으로 귀속 금지. Chat에는 업무 지시·중요 상태/요약만 표시하고 내부 비공개 추론을 실시간 화면이라고 주장하거나 노출하지 않는다. 이벤트가 없다면 임의 로그 animation을 실제 작업으로 보이지 않는다. Stream 중단/재연결/cleanup 및 ACK는 actual runtime/renderer 상태와 구분한다.

## 원격 화면 제약과 동시성
iframe은 사이트가 허용한 콘텐츠에만 사용. frame-ancestors/CSP/X-Frame-Options/cookie/동일 출처 제약 우회 금지. arbitrary 사이트는 remote browser screen/Playwright 분석 후보; noVNC 단일 display를 여러 창에 복사해서 독립 Browser라고 표현하지 않는다. 복수 Browser 창별 Context·cookie·download·frame source·input target 및 필요 process/display 격리. Sandbox lease 및 Task scope→remote session→concrete display/PTY→binding hold. AI/사용자 동시 입력은 exclusive control mode(AI/USER/READ_ONLY) 및 handoff·긴급 중지/timeout을 정책으로 검증. iframe/remote client token은 short-lived·purpose/session bound·secret/log 제외. remote input CSS scaling/DPR/framebuffer/letterbox reverse mapping, animation frame cadence/resize ACK로 커서 및 클릭 일치 실제 시험. 웹의 접근 권한/로그인/MFA/CAPTCHA 및 사이트 정책을 준수한다.

5인 동시 접수/독립 상태는 5× 모든 remote viewers 동시 실행 성능 보장이 아니다. 64GB RAM/16GB VRAM 참조 환경에서 D-046 initial 2~3 무거운 실행 후보 슬롯과 별도로 visible remote stream·브라우저·PTY·viewer build/JS renderer 및 network/encoding 자원 한도를 설정·실측. 최소화/비활성 hidden view는 frame subscription pause/reduced FPS, terminal bounded buffer·replay, table virtualized pages, chart throttle, lazy renderer를 검토. Task/approval queue 진행과 파일 결과는 계속 유지; 화면/프로세스 TTL 회수와 실제 task의 취소를 분리. 원격 실행 resource/stream quota 부족은 queue·대기/제한 상태 표시; 임의 모의 작업 수행 금지. [검증](../delivery/MULTI_WINDOW_DELIVERY.md).

## AI의 Window 사용 및 Sandbox 연계 (핵심 실행 루프)
AI가 화면을 열고 닫는 것은 단순 화면 효과가 아니라 실제 Task와 Tool capability의 관찰 가능한 결과여야 한다. 같은 업무 Task의 Sandbox 내부에서 Terminal/Browser/Python 등의 실행을 수행하고, Window는 해당 Sandbox의 실제 remote session 또는 artifact/data revision을 연결한다. 동일 Task 하나의 Sandbox에서 여러 tool process/remote session 및 독립 우편함/파일 viewer를 필요 시 사용하되 접근 경계·자원·위험도의 요구에 따라 별도의 Sandbox도 가능하다. 창 개수=Sandbox 개수 또는 LLM 개수라는 모델은 금지. 일반 화면 Viewer/대화에 Sandbox를 무조건 생성하지 않는다. 화면에 존재하지 않는 실행 작업도 계속 가능하되 실제 진행 상태는 Task event로 추적한다.

Agent에게 제공할 공통 capability 후보: list_available_tools, list_windows (authorized workspace only), inspect_window_state (geometry/mode/binding/selection/status; secrets/unauthorized content 제외), find_or_open_tool, bind_view, focus/move/resize/minimize/restore/close_view, read_selection, observe_remote_session, request_control, wait_ui_ack, execute_capability (Core 정책 gateway), publish_artifact. 명칭·tool schema는 PoC에서 확정; 업무마다 새 전용 API를 만들지 않는다. Window와 runtime 정보는 ID/제한된 구조화 데이터로 제공하고 직접 임의 React DOM/JS나 화면 픽셀 추측으로 제어하지 않는다. AI가 실제 GUI를 조작할 필요가 있다면 인가된 Remote Browser/PTY capability를 사용하고 사용자 경쟁 입력은 제어권 handoff를 거친다.

운영 루프: 사용자 명령 → 목표/계획·허용 Tool 확인 → Task Scheduler가 실행 슬롯·Sandbox lease 할당 → AI가 실제 Browser/Terminal process 생성 또는 기존 허용 capability 실행 → view binding과 OPEN_WINDOW 요청 → Core가 workspace/window/version/권한을 검증하고 UI command 발행 → renderer ACK(실제 open/ready/unsupported/error) 및 runtime readiness 별도 관찰 → 실행 Tool을 통해 탐색·읽기·분석·스크립트 실행/검증 → Artifact 등록 및 적합한 Viewer 자동 선택/OPEN 또는 기존 Window UPDATE → 필요없는 AI가 연 창은 사용자 정책/잠금/선택/미저장 여부 확인 후 minimize/close → 실제 업무 결과와 작업 상태 확인. UI ACK는 작업 성공 근거가 아니며 실제 tool exit/검증 결과·artifact 확인으로 완료한다. 사용자의 기존 Window는 명시 요청/사전 정책 없이 닫지 않는다. 실제 진행 중 화면 백그라운드 작업의 closed view는 subscription 해제이지 실행 종료가 아니다. 창 닫기·Sandbox lease 회수·Task 종료를 별도 결정한다. 동적 UI Command는 횟수/자원/권한 한도, stale revision/미지원 renderer·no-ACK timeout·실패 관찰 후 안전한 재시도/대안 또는 제한 보고. UI Command 반복 발행 무한 loop 금지.

실제 복합 예시: "장애 원인을 분석하고 보고서로 정리" → sandbox S-A/Task A에서 실제 Terminal process로 로그 분석·Browser session 1/2로 승인된 자료 조회, 화면의 Terminal A/Browser A/B를 origin Task/실행 세션에 각각 바인딩. 분석 과정 중 계산/파일 생성·검증, report artifact를 Document/Chart Renderer에 표시. AI가 자신의 불필요한 Browser 창은 사용자 정책 확인 후 닫거나 최소화, 보고서 창과 대화 요약은 유지. 사용자 입력창은 독립적이므로 다른 주제로 계속 질문 가능. 브라우저 권한/차단·파일 부족 또는 사용자 control 상태에서는 억지 실행 대신 오류/승인/확인 요청. 최종 보고는 실제 데이터/출처 및 완료 결과가 있어야 함을 D-047과 함께 검증한다.

## Mini App Host — D-055 후보
[Mini App](../execution/MINI_APPS.md)에서 생성한 검증·승인 version을 공통 Mini App Host renderer의 appId/version/digest/launch grant에 bind한다. 개인/공유 ACL, actual app readiness와 UI ACK 분리. 사용자 지정 Window 크기/복수 instance/close/reopen/restore를 기존 SDK로 처리한다. 승인 버전 재실행 시 모델/개발 Sandbox 재생성 불필요. Core origin 임의 JavaScript 금지, draft와 active origin/권한 경계 및 revoke 처리.
