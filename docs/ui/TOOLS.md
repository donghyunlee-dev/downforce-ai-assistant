# 내부 Terminal 및 원격 Browser

> D-012 확정 요구 / D-019 기술 제안 / D-025·D-026 미결. 기능 구현이나 실장비 검증은 수행하지 않았다.

## 요구 및 사용자 흐름
- 비서 웹 UI 내부에 독립적인 Terminal Window와 복수 Browser Window를 생성하여 실제 작업 과정과 결과를 실시간 표시한다. 외부 브라우저의 `window.open`이 아닌 Desktop Shell/Tool Registry의 독립 instance이다.
- 음성 또는 텍스트로 업무를 지시하면 AI가 Window를 열어 저장소를 분석하거나 빌드·테스트하고, 여러 사이트를 탐색한 뒤 Document Window에 근거와 결과를 보고한다. 사용자도 허용 범위 내에서 직접 조작할 수 있다.
- 창마다 이동, Resize, Minimize, Maximize/Restore, Close, Focus, AI Cursor 및 별도 세션 상태를 제공한다. 고정 메뉴·Dashboard는 금지하며 Activity/Task Monitor 등은 필요한 경우에만 독립 Tool로 생성한다.
- 동일 Tool 다중 instance, 사용자/Workspace별 session·process·파일·계정·권한 격리, 승인·감사 및 복구를 적용한다. 기능 구현 순서와 기술 선택은 별도 승인한다.

## Terminal Engine — 설계 후보
React xterm.js → 인증된 WebSocket → Spring Boot Gateway → Local Execution Agent → node-pty(OS별 PTY 대안 포함) → Linux/WSL/Docker의 제한된 Shell. 실제 PTY 입력·출력을 연결하며, 단순 명령 결과를 표시하는 UI나 시뮬레이션을 실제 실행으로 간주하지 않는다. Java ProcessBuilder는 비대화형 명령에 활용할 수 있으나 대화형 CLI/ANSI/resize에는 PTY를 우선 평가한다.
- Terminal마다 독립 PTY와 작업 디렉터리, 실행 주체, taskId, sessionId를 부여한다. stdin, PTY 출력(일반 PTY에서는 stdout/stderr가 합쳐질 수 있음), exit status, ANSI escape, cols/rows resize, heartbeat, cancel/close 및 reconnect를 다룬다.
- 예시 작업: 저장소 Clone/소스 분석, Git status/log, Gradle build/test, Docker 상태, 로그 조회, 승인된 SSH 관리, Claude Code/Codex CLI 등 대화형 도구. 실제 설치 여부/라이선스 및 실행 권한은 별도 확인한다.
- AI의 명령 실행은 구조화된 Tool과 Policy Gateway를 통한다. 사용자 타이핑을 허용하는 PTY에도 동일한 실행 경계를 적용한다. 무제한 Shell 문자열 필터에 의존하지 않고 격리 계정/컨테이너, 경로·네트워크·권한 제한 및 승인된 별도 실행 경로를 사용한다. 운영 Shell 무제한 접근, sudo/privileged/host socket, 비밀 노출 금지.
- 명령 범위·승인·실행자·종료 결과를 감사하며 민감 로그를 마스킹한다. 연결 단절 시 정책에 따라 제한 시간 동안 재접속 또는 종료하며 종료/취소 후 실제 프로세스 종료·자원 회수를 확인한다.

## Browser Engine — 설계 후보
| 방식 | 활용 및 제약 |
|---|---|
| iframe | 허용된 사내/관리 대상 콘텐츠에 한정. X-Frame-Options, CSP frame-ancestors, 쿠키 정책 및 Same-Origin Policy 때문에 임의 외부 사이트 표시·DOM 제어 불가 |
| Remote Chromium | 외부 사이트를 실제 브라우저에서 열고 원격 화면을 Workspace에 전달. Playwright를 AI 제어에 사용. 우선 검토 방식이며 확정 아님 |

Remote Browser 예시: Browser Window(noVNC client) ↔ 인증된 WSS Gateway ↔ websockify/VNC Server ↔ Xvfb 등 가상 Display에서 실행하는 headed Chromium. Playwright는 동일 브라우저의 navigation/DOM/interaction을 별도 제어 채널에서 수행한다. WebRTC는 지연·대역폭 비교 대안이다. 자세한 구성은 [draw.io](../architecture/WORKSPACE_TOOLS.drawio) 참조.
- 사용자는 주소 이동, 뒤로/앞으로, 새로고침, 클릭, 스크롤, 키보드 입력을 수행하고 AI 검색/페이지 탐색과 결과를 볼 수 있어야 한다. AI는 접근 허용 DOM과 출처를 분석해 별도 Document Window로 보고한다.
- 독립 Browser Context/Process, cookie/storage 및 download/artifact 경로를 사용자·업무별로 분리한다. Context만으로 OS 수준 격리가 보장되지는 않으므로 권한 경계별 process/container 분리를 평가한다. noVNC는 가상 Display 단위 화면을 전달하므로 복수 창별 독립 화면을 제공하려면 별도 Display/프로세스 또는 검증된 화면 캡처·입력 라우팅이 필요하다.
- AI와 사람의 동시 입력 충돌을 방지하기 위해 세션별 제어권(AI/USER/READ_ONLY 후보), 즉시 중지/개입, 인가된 전환, 실제 AI 작업 대상 표시를 설계한다. 팝업/새 탭 매핑, 로그인/MFA/CAPTCHA 수동 처리, 다운로드·업로드 승인, 사이트 자동화 정책을 검증한다. 차단 우회나 모든 사이트의 접근을 보장하지 않는다.
- 네트워크 요청 및 redirect에 URL/domain/egress 정책을 적용하고 외부 콘텐츠의 지시문을 비신뢰 데이터로 취급한다. 브라우저 로그인 정보·cookie·토큰은 LLM이나 로그로 전달하지 않는다.

## Window 및 AI 연동
- React 19/Vite/TypeScript/Tailwind, Zustand, react-rnd 우선 평가(Dockview 비교), xterm.js, Monaco Editor(별도 코드 Tool 후보), Spring Boot / Spring AI, Node.js 기반 Local Agent, node-pty, Playwright/Chromium, noVNC, WebSocket, WSL/Docker, Ollama 및 GitHub를 조합하는 제안이다. 기존 template과 버전 호환성을 검증하기 전 확정 금지.
- UI Window 상태는 [Desktop Shell](DESKTOP_SHELL.md) 규칙을 재사용한다. Tool type은 TERMINAL, BROWSER, EDITOR, DOCUMENT, TASK_MONITOR 등을 지원할 수 있으며 sessionId는 서버의 인가된 세션 참조이다. AI는 React DOM을 직접 조작하지 않고 Backend의 schema 기반 UI Command를 통해 창을 제어한다.
- Tool 이름 후보: open_terminal, execute_command, open_browser, navigate_browser, open_document, close_window, update_task. UI 생성·포커스와 실행·파일·네트워크·외부 상태 변경 권한을 분리한다. 구체 계약은 [확장 API](../api/EXTENSION_CONTRACTS.md)를 따른다.
- LLM은 판단/계획 및 Tool 호출을 담당하고 Local Worker가 실제 실행한다. UI Command/Task 상태는 기존 SSE를 유지하며, PTY 입출력 및 브라우저 화면은 별도 인증 WebSocket/원격 뷰 채널 후보를 검증한다. 사내 PC에서 GCP로 먼저 연결하는 Outbound WSS agent 채널은 확장 후보이며 D-002의 SSH reverse tunnel 기준선을 교체하지 않는다.

## 수용 및 PoC
실제 PTY와 복수 Remote Browser를 동시에 띄우는 PoC를 우선 검증하되 기존 단계 Gate를 대체하거나 구현을 승인하는 문서가 아니다. 각각 2개 이상 독립 세션, 실시간 출력/화면·입력·resize, 다중 창 제어, 취소/timeout/reconnect/자원 회수, 사용자 간 cookie·PTY·작업 파일 분리, 승인 우회 거부, iframe 차단 시 허용된 대안, 실패 보고 및 네트워크 장애 복구를 확인한다. UI 시뮬레이션만으로 통과 처리하지 않는다. 성능·자원 측정은 [인프라](../operations/INFRA.md), 검증 상세는 [확장 검증](../delivery/EXTENSION_TESTS.md) 참조.

## 기술 참고
- xterm.js: https://xtermjs.org/
- node-pty: https://github.com/microsoft/node-pty
- Playwright: https://playwright.dev/
- noVNC: https://novnc.com/
- react-rnd: https://github.com/bokuweb/react-rnd

위 기술은 대화의 제안이며 현행 버전, 라이선스, 호환성 및 실제 장비 동작은 구현 승인 전 검증한다.

## 시각화 Tool 카탈로그 — 기능 범위 후보
Tool은 독립적인 application lifecycle을 가진다. 하나의 Tool 타입으로 여러 인스턴스를 열 수 있으며 데이터와 사용자 권한은 인스턴스마다 관리한다. 아래 목록은 채택된 Tool Registry 요구에 대한 세부 후보이며 모든 개별 Tool의 구현 단계/라이선스/제품 채택은 미확정이다.

| Tool | 제공 기능 | 기술 후보 |
|---|---|---|
| Conversation | 별도 대화 기록/답변/출처 | React |
| Document | Markdown, PDF, 텍스트 문서 읽기 및 승인된 작성 | Tiptap, PDF.js |
| Spreadsheet | XLSX/CSV 읽기, 비교, 셀 선택·표 분석 | Univer, SheetJS |
| Image Viewer | 이미지 확대·비교·선택 영역 | 브라우저 이미지 렌더러 |
| Analytics | 실제 데이터 기반 표·차트·통계 | Apache ECharts |
| Terminal | 제한된 PTY와 실제 실행 로그 | xterm.js |
| Browser | 웹 검색·열람/조작과 결과 표시 | Playwright/Chromium |
| Code Editor | 코드 뷰/Diff, 승인된 편집 | Monaco Editor |
| Presentation | 슬라이드 열람·출력 | 포맷별 Viewer 검토 |
| Whiteboard | 구조도·업무 흐름 및 다이어그램 | tldraw, React Flow |
| Database Explorer | 인가된 조회 및 결과 표시; 변경 승인 | SQL adapter 및 Grid 후보 |
| Task Manager | 업무 큐/상태/승인/결과, 권한 내 관제 | 자체 Tool |
| Project, Help Desk, Knowledge, Approval | 업무 전용 조회 및 권한 내 동작 | 기존 도메인 API |

표·차트·문서의 시각화 데이터는 실제 계산/조회 결과와 일치하고 선택 범위 및 출처를 유지한다. 사용자가 이미 열어 둔 창과 AI 요청이 충돌하면 사용자 조작 우선, 필요 시 새 독립 창을 권장한다. Lazy Loading, 비활성 Tool Suspend 및 메모리/CPU quota를 검토한다. 에러 경계로 UI 오류를 격리하고 비인가 plugin은 렌더러와 서버 모두 실행 거부한다.

## Browser 방식 비교 — 후보
- iframe: 해당 사이트가 허용한 콘텐츠만 표시. CSP/X-Frame-Options 또는 인증 제약 사이트에는 적용하지 않는다.
- Playwright + screenshot/구조화 결과: 초기 웹 검색과 관찰 작업 후보이며 모든 사이트의 실시간 대화형 화면을 약속하지 않는다.
- Chromium + noVNC/WebRTC: 실제 원격 화면 및 사용자 입력 공유 확장 후보. 여러 브라우저를 띄워도 session/cookie, 다운로드, 권한이 격리되어야 한다.
- Electron: 별도 데스크톱 제품 대안이며 현재 확정된 Web Desktop을 대체하지 않는다.
브라우저 실행은 GPU/CPU/RAM 상태와 동시 인스턴스 수를 측정해 제한한다. 자동 로그인/권한 우회는 범위 밖이다.

## Tool의 역할 구분
UI Tool은 결과 표현 및 조작, 실행 Tool은 Agent Runtime에서 인가된 데이터를 읽거나 작업을 수행하는 capability로 구분한다. Excel Viewer가 없더라도 범용 실행 환경이 실제 파일을 생성·검증하고 Artifact로 반환할 수 있어야 한다. 새 UI Plugin이 꼭 필요한 경우만 별도 승인 후 개발. [Runtime](../execution/AGENT_RUNTIME.md).

## 멀티 윈도우 SDK 및 AI 실제 실행
[Tool Instance/Binding](MULTI_WINDOW_TOOLS.md), [자유 배치 Desktop](FREE_FLOATING_DESKTOP.md) 적용. 각 Terminal/browser/Viewer는 독립 window/instance·인가된 binding 및 origin Task/Session/Artifact를 연결. AI가 Sandbox에서 실제 작업→OPEN/BIND/ACK→실행 관찰→검증 artifact 표시→필요 없는 AI-owned view를 안전하게 닫는 runtime 루프를 구체화한다. 창 닫기와 Task 종료를 분리. 무단 사용자 창 종료·격자 강제·가짜 로그 및 결과 표시 금지.
