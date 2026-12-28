# 모니터형 멀티 윈도우 개발 및 검증 기준

> D-052 확정 화면 조건을 구체화하는 D-053 설계/시험 후보 · 2026-12-29 · 모든 시험 NOT_RUN. 기술·수치 채택, 구현/설치 및 실제 장비 사용 별도 승인. 기존 P1~P6/G5-UI/G-TOOLS/G-PLUGIN/G-AGENT 및 DOD-UX 유지.

## 작업 분해
| 작업 | 단계 조율 | 산출물 및 의존성 |
|---|---|---|
| W-SHELL | P1 최소 UI / P5 완성 | viewport full-bleed 빈 Desktop, command overlay, fullscreen opt-in, free-floating shell 및 화면 해상도 대응; 특정 OS UI 복제 금지 |
| W-WINDOW | P1 foundation / P5 | 좌표계/geometry, free positioning, z-order/focus, drag/resize/minimize/maximize/restore/close, keyboard, window state/revision |
| W-CANVAS | P5 | world↔viewport transform, Pan/Zoom·DPI/browser zoom 구분, recover window, optional arrangement/undo/lock, user priority |
| W-REGISTRY | P5 | 공통 WindowFrame/Tool Host/manifest·versioned Tool SDK, renderer lifecycle/suspend/cleanup 및 error boundary |
| W-BINDING | P2~P5 이후 단계 조율 | Window/Tool instance 및 Task/Run/remoteSession/artifact/data binding 정본/ACL, async origin refs, UI command ACK/sequence/reconnect/restore |
| W-VIEWER | P5~P6 | 기존 Document/Image/Spreadsheet/Chart/Code/Task Monitor 후보의 실제 dataRef 및 데이터 선택·출처/오류 표시; 참조 artifact 검증 |
| W-REMOTE | G-TOOLS PoC 이후 단계 조율 | 실제 PTY 2개+/복수 Chromium 2개+ 독립 display/frame/input, resize·control/stop, WSS/remote channel 및 Sandbox 정책 |
| W-AGENT-UI | P5~P6 | AI-driven UI command/적절 Tool 선택, 실제 Task 단계 및 결과 표시·사용자 충돌 처리, 기존 D-050 origin topic 연계 |
| W-PLUGIN | UI-012 기존 Gate 후 | 승인된 dynamic Tool 등록/버전 runtime 및 host SDK·rollback, 새 업무 때마다 plugin 개발 금지 |
| W-QUALITY | P1~P6 | 실제 화면/작업/권한/latency/부하 및 multi-user, regression/acceptance 증거, 환경별 UI 검증 |

기존 P1 최소 구현 범위를 확대 완료로 주장하지 않고 P5의 모든 UI 확정 범위를 보존한다. 계획·의존성·위험·PoC 설치에 별도 승인 필요. 비즈니스 로직 선행 테스트, frontend 좌표/WindowState reducer 단위 테스트와 실제 React/Mock-free production, 실제 OS/원격 프로그램 통합 및 Playwright 브라우저 E2E. 테스트 fixture만 대체 데이터 사용. 단순 화면만 만들어 실제 원격 작업이 진행되는 것처럼 표시하지 않는다.

## 자유 배치 및 화면 인수 Gate
| Gate | 실제 검증 기준 |
|---|---|
| G-DESKTOP-VIEWPORT | FHD 1920×1080, QHD 2560×1440, 4K 3840×2160 등 실제 가용 Viewport 전체 사용. root에 고정 max-width/aspect-ratio/grid 없음, 초기 blank Desktop+Command Bar, landscape 16:9 기준. CSS viewport/OS 배율/브라우저 chrome 표시 기록; browser fullscreen은 사용자 조작/실패 fallback. |
| G-DESKTOP-FREE | 3개 이상 서로 다른 크기/위치의 독립 창을 실제로 자유롭게 이동·겹치게 배치, 같은 Tool 다중 instance, z-order 앞뒤 전환 및 keyboard focus/resize/min/max/restore/close. 고정 grid/dock/타일 강제/새 외부 tab으로 구현 불합격. 작업창과 Conversation 동시 유지. |
| G-DESKTOP-TRANSFORM | 0.5/1/1.5/2 canvas zoom 후보, Pan/drag/resize와 브라우저 zoom/OS DPI 100/125/150/200% 혼합, 좌표 delta 역변환, AI highlight/remote click 실제 target 일치. world→viewport 왕복 및 zoom anchor 오차 후보 <=2 CSS px(반올림/환경 고려, 승인 전 수치 미확정). Canvas transform에도 Command Bar/모달 고정. |
| G-DESKTOP-RESIZE | browser maximize/F11/Fullscreen API 출입, 16:10/21:9 및 분할 창 최소 viewport, 다른 DPI/해상도 모니터 이동 후 geometry/visible titlebar, maximized Tool이 실제 가용 화면을 채움. 고정 비율 여백이나 과도한 축소로 화면 이용 못하는 경우 실패. Recover/Find window 또는 reset 접근. |
| G-DESKTOP-LAYOUT | optional Arrange 요청 시 미리보기/잠금 보호/Undo 후보, 사용자 이동 우선, conflict ACK 및 stale command discard, 사용자 자유 배치 자동 덮어쓰기 0. Dialog/popup/iframe이 pointer capture/title bar/keyboard 동작 방해하지 않음. |
| G-DESKTOP-RESTORE | 사용자별/Workspace별 versioned geometry/zoom/normal bounds/z-order/renderer 버전, 다른 해상도·재접속/실제 재시작(영속 단계) 후 인가된 상태 복원, 창 닫기로 업무 취소/중복 실행 0, 만료 artifact·Plugin/권한은 제한/오류 표시. |
| G-WINDOW-AI-LOOP | 동일 Sandbox/Task에서 AI가 실제 Terminal·Browser 두 종류를 실행 및 각 화면을 OPEN/BIND/ACK·상태 관찰, 실제 결과 artifact Viewer 선택·열기, 사용 완료된 AI-owned 창을 안전하게 닫거나 최소화. 사용자 기존/잠금/미저장/수동 제어 창 무단 종료 0. UI 성공과 실제 실행 성공 분리, Task는 다른 창/Topic과 독립 진행; no-ACK·오류·권한 거부에 무한 재시도/허위 결과 0. |
| G-WINDOW-BIND | 여러 Topic/Task/Run 동시에 처리, 같은 Tool 다중 instance 및 복수 view binding, 실제 origin task/run/event cursor·source revision 일치, 잘못된 active window로 늦은 결과 귀속 0. Command ACK/거부/충돌/재전송 중복 widget 및 stale data update 0. |
| G-WINDOW-LIFECYCLE | Window/Tool instance/Task/remote session 독립 수명, lazy/suspend/resume/resize/error/dispose; 최소화·닫기 후 실제 Task 상태 및 결과 유지, stream/renderer resource leak 0, reconnect/expiry 상태를 정확히 표시. |
| G-WINDOW-VIEWERS | 허용 실제 Markdown/PDF/XLSX/CSV/typed chart/image/code/artifact 값·단위·셀/range·출처 일치, 대형 표 virtualization, 오류/unavailable 명시·다운로드 대체. 미지원 결과를 하드코딩/임의 생성한 그래프/가짜 로그로 표시 금지. |
| G-WINDOW-REMOTE | 기존 G-TOOLS-PTY/BROWSER: 실제 PTY 2개 이상, Remote Chromium 2개 이상·별도 display/input mapping, real process output/exit/navigation, user/AI handoff·중지, resize ACK/frame mapping, cookie·file·remote token/ACL 격리, 차단 iframe 사이트 안전 대안. |
| G-WINDOW-SECURITY | forged tool/window/binding/dataRef/task/session/revision ID, expired token/plugin, 다른 사용자의 stream, 임의 HTML/JS 실행·prompt injection·XSS·artifact macro, AI 실행 승인 우회, scene/approval focus 탈취 차단. unauthorized access 0. |
| G-WINDOW-RESOURCE | 실제 5인 접수·독립 상태와 혼합 2~3 무거운 실행 후보, 복수 Browser/PTY/Viewer/Background embedding+LLM, FPS/frame age/input lag/TTFT/queue wait/CPU/RAM/VRAM/swap/network/JS memory/stream buffer 및 suspend·backpressure·cleanup 실측. 장애/제한 시 기다림/실패를 명확히 표시하고 다른 Task와 결과 혼입 0. |

해상도, devicePixelRatio, browser zoom, CSS viewport, canvas zoom/transform 및 실제 원격 display pixel size를 분리하여 기록. Playwright viewport/DPR fixture만으로 실제 모니터/OS 배율·multi-monitor 이동을 대체하지 않는다. 최소 지원 브라우저/OS/장비, 정확한 FPS/latency/최대 창·stream 수는 실장비 결과 후 승인. 다섯 사용자 접수와 5× 모든 GPU/remote stream 동시 실행은 다른 요구이다.

## 필수 통합 시나리오 (합성)
- 초기 모니터 전체 Desktop에서 질문 → 독립 Terminal/Browser A/Browser B를 AI가 열고 실제 분석 실행 → 실제 보고서/차트/문서 또는 spreadsheet artifact를 별도 창으로 표시. 창 겹침/자유 이동과 크기 조절·최소화·최대화, 사용자의 별도 Conversation 조작을 동시에 시연.
- Task A 진행 중 다른 Topic B 요청, 늦은 A 결과는 origin workspace/task 결과 창에 표시하거나 알림. 현재 focus/편집을 몰래 바꾸지 않음. 창 닫기/재로그인은 Task 자동 취소/재실행하지 않음.
- 화면 16:9 FHD에서 두 창 자유 배치 후 QHD/4K 및 browser zoom/canvas zoom 0.5/2, maximize→restore, 다른 화면 크기에서 복구; 제목·Command Bar와 조작 대상 접근 가능. Remote Chromium 직렬 resize와 AI/USER 입력 좌표 대조.
- 결과 파일의 Viewer가 없으면 기존 artifact download/unsupported 표시; 별도 사용자 요청과 팀장 승인 아래 UI-012 plugin 과정을 실행 후 원래 Workspace에서 실제 파일 확인. 임의 HTML/JS/미승인 manifest 실행 금지.
- 실제 5인 서로 다른 Workspace/Task/remote session, 실패/권한 철회/연결 단절·복원 정확성, 데이터/결과/입력/화면/쿠키 노출 0. 원격 실행 종료·resource 회수 확인.

## 증거·완료 기준
각 Gate는 requirement→code/commit/version→검증 환경(실제 viewport/DPR/OS/browser/장비/Runtime)→test trace 및 정량 지표/결과 파일·실제 process/frame input/out/ACK/원래 binding 근거→판정→승인. 모니터 비율 스크린샷과 자유 겹침/resize 기록은 실제 동작 E2E와 함께 제출하며 정적 mock screenshot은 인수 증거 대체 불가. D-052 UX는 기존 DOD-UX의 명확한 조건이며 grid/고정 대화창/좁은 중앙 카드 구조로 대체하는 구현은 요구 불 충족. 성능과 구체 library 후보의 선택은 검증 후 승인하고 기존 필수 기능 및 지식 답변 품질 요구를 축소하지 않는다.
