# 모니터형 Free-floating Desktop 상세 설계

> D-052 CONFIRMED 사용자 화면 요구 / D-053 PROPOSED 기술·계약 상세 / D-054 OPEN 실측 및 선택. 2026-12-29. 기존 UI-001~012, D-012, D-013, D-046, D-047 유지. 구현 승인/검증 NOT_RUN.

## 화면 목표 및 금지 조건
브라우저 내부에 운영체제의 자유 배치형 작업 공간과 독립 창 관리 동작을 제공한다. 대화는 일반 Tool 중 하나이며 화면 전체를 점유하거나 고정 Sidebar가 되지 않는다. 사용자와 AI 모두 필요에 따라 Terminal/Browser/Spreadsheet/Document/Chart 등의 독립 창을 열고, 이동·겹침·크기 변경·포커스·최대화·최소화·복원·닫기를 수행한다. 제품 고유의 시각 디자인을 사용하며 특정 OS의 보호된 디자인/아이콘을 그대로 복제하지 않는다.

- Free-floating Window가 기본값. Grid/card/dashboard/고정 열 분할/docking 레이아웃을 기본 화면 또는 강제 상태로 사용하지 않는다. 동일 Tool 여러 개는 각각 독립 window 위치·상태·데이터/작업 연계·실행 권한을 갖는다.
- Auto Layout/정렬/Snap은 UI-011의 선택 기능이다. 사용자 요청 또는 명시된 정책 범위에서만 실행하며 임의 격자 복귀·겹침 금지·반복 재배치 강제 금지. 사용자 잠금 창/직접 이동/편집·모달을 보호한다. 재배치 전 미리보기 및 Undo 후보 제공.
- 초기 Desktop은 빈 Canvas와 상단 Floating Command Bar, 필요한 상태/Launcher 후보만 제공한다. 전체 모니터 가용 화면을 작업 공간으로 사용한다. 웹 페이지 콘텐츠 폭 max-width/중앙 카드/고정 aspect-ratio 4:3/16:9 letterbox 등으로 화면을 제한하지 않는다. 16:9 FHD/QHD/4K가 기준 사용환경이며 16:10, 21:9, 4:3, 브라우저 창 분할·축소에서도 실제 viewport에 맞춰 동작. 16:9는 시안 제작 기준이지 변형 금지 비율이 아니다.
- 창이 여러 개일 때 동시에 볼 수 있지만 일부 겹침과 z-order 변경은 허용한다. 창을 임의로 작게 줄이거나 대화 내 카드/격자에 축소 표시하여 요구를 충족한 것으로 간주하지 않는다.

[편집 가능한 모니터형 예시](../architecture/FREE_FLOATING_DESKTOP.drawio). 예시는 구현 화면이 아니며 색상·폰트/시각 디자인은 확정하지 않는다.

## 브라우저 및 모니터 실현 가능 범위
React DesktopShell root는 브라우저의 실제 client content viewport를 점유한다. height/width와 overflow를 root에서 제어하고 Canvas와 Tool 내부 스크롤을 분리한다. 주소창/OS taskbar/다른 앱 영역은 웹에서 임의 점유할 수 없다. 앱 내부 maximize는 가용 Viewport 확대이며 브라우저/OS fullscreen과 별개이다. 전체 화면은 사용자가 직접 실행한 Fullscreen API(지원/권한 확인 및 실패 fallback) 또는 브라우저 F11을 사용하며 AI 비서의 비동기 명령으로 강제 fullscreen 진입을 약속하지 않는다. 실제 가용 화면과 viewport 변화(fullscreenchange, resize, browser zoom, DPI/모니터 이동)를 감지해 배치를 보정한다. Web Desktop 기준이며 native OS Window나 서로 다른 실제 모니터를 조작하는 제품 기능과 동일하지 않다. 별도 physical monitor 창 분리는 미래 브라우저/API·권한·제품 요구 검토로 남긴다.

| 해상도 기준(물리 예시) | UI 요구 |
|---|---|
| 1920×1080 FHD | 일반 모니터 16:9, 대화와 Tool 창 복수 동시 사용 |
| 2560×1440 QHD | 더 많은 작업 공간 사용, 디자인 자체를 전역 확대하지 않음 |
| 3840×2160 4K | OS 배율/Browser zoom/DPR 고려; CSS pixel viewport 기준 크기, 픽셀 선명도 보정 |
| 1920×1200/3440×1440 | 16:10/21:9 가용 공간 사용, 중앙 max-width 없음 |
| 분할/작은 Viewport | 제목/닫기·Command Bar 접근 유지, 창 복구 및 내부 scroll, 강제 grid 전환 금지 |

100% OS scale/Browser zoom과 물리 해상도가 같아도 브라우저 chrome이 있어 실제 CSS viewport가 더 작다. 물리 해상도와 논리 CSS px, devicePixelRatio(DPR), browser zoom, canvas zoom을 서로 분리한다. 기본 zoom=1 후보, 고해상도 대응을 위해 앱 전체를 1920px 고정 기준으로 scale하지 않는다. DPR은 캔버스/원격 렌더 해상도에 필요 시 반영하되 CSS geometry에 중복 적용 금지.

## 렌더링/Window Manager 구조
| Layer (아래→위) | 역할 |
|---|---|
| Shell background / world Canvas | 사용자 viewport 내 Pan/Zoom 및 작업 영역 |
| Window Layer | 동일 stacking context 안의 자유 이동/겹침 가능한 WindowFrames, 안정 z-order |
| Window body | 각 Tool renderer/remote view, 자체 scroll 및 error boundary, 격리 iframe 후보 |
| Desktop overlays (portal) | 메뉴/tooltip/drag preview/AI highlight(좌표 변환) 및 status; world transform과 필요 시 분리 |
| Floating Command Bar | viewport-fixed 독립 overlay, zoom/maximize와 무관, 사용자 접근 유지 |
| Modal/Approval/urgent UI | 필요한 확인 모달과 승인, focus trap/escape/keyboard 접근성, Command Bar 사용 및 사용자 보호와 충돌 없게 정책화 |

CSS transform은 stacking context를 만들 수 있으므로 WindowFrame의 z-order를 공통 부모에서 통제하고 Command Bar/모달을 Canvas 내부에 가두지 않는다. Popup 메뉴/tooltip/iframe 위 drag handle 및 resize overlay를 portal과 pointer capture 후보로 처리. Plain React DOM/React portal + absolute positioning(WindowFrame/Store)과 react-rnd 후보의 drag/resize/scale 지원을 우선 PoC. 라이브러리는 window model/정본/권한을 대체하지 않는다. Dockview는 비교 후보이며 docking/격자 고정으로 요구를 바꾸지 않는다. UI 레이아웃을 위해 native browser window.open이나 Electron을 기본으로 도입하지 않는다.

## 좌표 및 크기 계약
Viewport 원점 O는 Canvas root client rect의 x/y, pan P는 viewport CSS px 단위 translation, zoom Z는 양의 scale(초기 범위 0.5~2 비교). 세계 좌표 W는 논리 CSS px, world window rect는 (x,y,w,h)이고 viewport 좌표 S = O + P + Z×W. 역변환 W = (S−O−P)/Z. Pan/Zoom과 브라우저 DPI를 두 번 적용하지 않는다. Zoom anchor 아래의 world point를 유지하는 P' = S_anchor−O−Z'×W_anchor. 이동/resize delta는 화면 delta/Z. 예: zoom=0.5에서 화면 40px 이동은 world 80px, zoom=2면 world 20px. react-rnd의 scale prop이 실제 transform/adapter와 맞는지 drag/resize E2E로 확인. Resize는 world size를 변경하며 사용자 편집 중 Auto Layout이나 늦은 server command는 layout revision 비교/거부.

- zRank/focus는 Window Manager의 단일 상태로 관리. z-index 무한 증가 방지(안전 시 normal/pinned/modal 등 layer 범위 내 재순위), 포커스/Task/Topic 상태 분리. 최소화 창은 visible layer 제외, 복원은 이전 normal bounds 및 z-order를 복원. pinned/user locked 창 정책.
- Maximize는 현재 가용 viewport에 맞춰서 표시. app-level 최대화와 browser fullscreen의 차이 유지; normal world rect/previous mode 복원 참조 저장. 구현 후보는 viewport layer로 portal 또는 역변환된 rect, 모델/Tool 상태는 언마운트에 의한 소실 방지. Command Bar 가시성과 접근성 보장. 브라우저 크기가 바뀔 때 maximized bounds 재계산.
- 새 창 위치/크기는 monitor viewport와 Tool의 MinSize/선호 비율 및 기존 가시 영역을 고려해 자유 offset/cascade 후보. size 기본 후보: Terminal 55~75% 폭, Browser 55~80%, Document 45~70% 폭 등 실제 콘텐츠와 사용자 선택; 과도한 자동 축소/forced tile 금지. 이미 열린 창의 사용자 고정 상태를 보호하고 필요시 새로운 instance. 사용자 drag 중 body scroll/text selection/iframe 입력과 충돌 방지; capture 종료 보장.
- 화면 밖 이동은 Infinite Canvas에서 가능하나 찾을 방법 필수. 새 창/복원 정책에서는 title bar 일부·닫기 조작 가능 영역 또는 Recover/Find Window/Reset View 기능을 유지한다. viewport 재설정·해상도 변경 시 원본 world layout을 가능한 보존하고, clamp/bring-into-view는 사용자 요청 또는 명시된 복구 규칙으로 한다. 창 겹침은 정상 사용; 데이터 미표시는 오류와 구분.
- Window의 content viewport는 frame의 titlebar/borders를 뺀 실제 면적. Terminal cols/rows/Browser remote viewport 등의 resize는 측정된 body 크기 및 DPR/remote policy를 사용; throttle/debounce 및 resize ACK/last wins 검증. 원격 frame 종횡비/letterbox 좌표를 역변환해 실제 클릭 위치와 AI Cursor가 일치시킨다.

## Window, Tool, Task의 분리 및 실제 화면
Desktop은 OS처럼 보이되 windowId/instanceId/taskId/runtimeSessionId/sandboxLease/Artifact는 다른 객체다. Task가 완료되면 검증된 result artifact를 인가된 Viewer에서 열고, 실행 중에는 실제 PTY/remote display/구조화 Tool/Task 이벤트 데이터로 표시한다. 창을 닫거나 최소화하여도 Task 자동 취소/재실행 하지 않는다(단, 사용자 명시 cancel 및 정책에 따른 session TTL 별도). 완료 뒤 Sandbox 회수하더라도 Artifact 및 인가된 상태 참조는 조회 가능. [Tool Instance/Binding](MULTI_WINDOW_TOOLS.md) 상세. 기존 단일 Assistant Channel의 background result는 origin Topic/Task/Workspace에 귀속. 현재 사용자의 화면 및 포커스를 몰래 전환하지 않고 결과 알림/선택 복귀를 허용.

## 상태 보존 및 접근성
사용자/Workspace별 versioned layout: world geometry(normal bounds), zoom/pan, zRank, locked/pinned, window mode, toolId/version/instanceId 및 허용 dataRef, saved viewport dimensions/scale metadata, focus 참고. UI transient state(pointer move/drag hover)는 local store. 저장은 drag/resize 완료 및 throttle checkpoint, 서버 version/CAS, 사용자 우선 및 명시 충돌 피드백. 다른 기기/해상도에서는 ratio 기반 초기 위치나 범위 보정 후보만 사용, 원본 geometry 임의 overwrite 금지. 권한/Plugin 버전/Artifact 무효면 복원 거부/제한 표시. PTY/Browser credential/session cookie, raw remote screen/secret 및 실행 명령을 layout에 저장하지 않는다. 비활성 Tool lazy load/suspend 정책, focus restoration, keyboard tab/order/shortcuts/ESC, titlebar/controls accessible name, 터치/확대 대응. 스크린 리더 및 업무 입력 방해 여부 확인.
- 전체 페이지나 remote iframe이 자체 fullscreen/키보드 캡처하는 권한을 기본 허용하지 않고 사용자 제어 및 승인 모달과 충돌 방지. Tool content는 여전히 scroll/pan/zoom 가능한 독립 화면이며 browser 자체 확대·원격 화면 확대와 Canvas zoom을 분리.
- 실패 시 blank/가짜 작업 상태가 아니라 unsupported renderer/expired session/권한 부족/실제 장애를 구분 표시하고 결과 다운로드·다시 연결 옵션 제공. 안전한 window restore는 실행 재현 아님.

## 구현 근거 및 제약
react-rnd 문서는 drag/resize와 transformed canvas의 scale 지정 기능을 제공한다. CSS stacking context 및 viewport API는 브라우저에서 동작하지만 자체 Window Manager, 좌표/이벤트/보안/복원 구현이 필요하다. Fullscreen API는 사용자 활성화와 브라우저/permission 정책을 요구한다. 이들은 기술 가능성 근거이지 현재 제품 구현/실환경 동작을 증명하지 않는다. 공식 참고:
- https://github.com/bokuweb/react-rnd/blob/master/README.md
- https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API
- https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Positioned_layout/Stacking_context
- https://developer.mozilla.org/en-US/docs/Web/API/Window/innerWidth
- https://developer.mozilla.org/en-US/docs/Web/API/Window/innerHeight

[개발 작업 및 검증](../delivery/MULTI_WINDOW_DELIVERY.md)에서 자유 배치·16:9 이상 모니터 Viewport·실제 작업과 결과·원격 입력·복원·자원·보안의 필수 실증 범위를 확인한다.
