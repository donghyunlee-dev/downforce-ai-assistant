# Frontend 개발 구조

실제 공개 React template의 feature 구조를 적용할 계획이며 Windsoft UI는 완전히 제외한다. 코드 scaffold/의존성 설치는 P1 승인 후 수행한다.
```text
frontend/
  package.json                  # React/Vite/Router/Query/Zustand/Tailwind
  vite.config.js
  eslint.config.js
  src/
    main.jsx
    app/
      App.jsx
      providers/AppProviders.jsx
      router/AppRouter.jsx
      router/ProtectedRoute.jsx
      layouts/DesktopShell.jsx
      styles/
    modules/
      auth/{api,hooks,pages}/
      conversation/{api,hooks,components}/
      desktop/{components,stores,hooks}/
      command/{components,hooks}/
      windows/{components,stores,registry}/
      workspace/{api,hooks,stores}/
      context/{hooks,components}/
      voice/{api,hooks,components}/
      tools/{document,code,project,terminal,browser,excel}/
      knowledge/{api,hooks,components}/
      tasks/{api,hooks,components}/
      approvals/{api,hooks,components}/
      helpdesk/{api,hooks,components}/
      plugins/{api,hooks,components}/
      collaboration/{api,hooks,components}/
    shared/
      api/{apiClient.js,apiError.js}
      components/
      config/
      constants/
      hooks/
      utils/
    tests/
  public/
```
P1에는 auth/conversation/최소 DesktopShell 및 shared만 구현 후보. 이후 승인된 단계에만 기능 모듈 추가. Router는 인증 경계와 페이지 전환, workspace/window는 별도 state. Window Manager와 Registry는 독립, 하나의 Store에서 z-order/layout 관리. TanStack Query 서버 데이터, Zustand UI/selection local 상태; 사용자/팀 전환·로그아웃 시 캐시 제거/연결 해제. SSE run/Task 스트림 정리, PTY/Browser 실시간 채널 별도. 사용자 행동을 가리는 고정 메뉴/Dashboard 없음. UI Command 검증 및 승인 API 중심, 프런트에서 권한을 결정하지 않는다.
참고 [템플릿](../docs/development/TEMPLATES.md), [UI 요구사항](../docs/ui/DESKTOP_SHELL.md).

## 생성형 Plugin UI 경계 (설계 후보)

modules/plugins는 Plugin Registry 조회·상태·승인 연계·버전 고정 runtime 로더와 host message 검증을 담당한다. modules/tools/excel 경로는 향후 기능 후보의 표현이며 Excel Viewer를 Core의 정적 import나 P1 선행 구현으로 강제하지 않는다. 신규 독립 artifact는 격리 iframe 후보에서 로딩하고 기존 Window Manager·UI Command 계약을 재사용한다. [자가개발 설계](../docs/execution/PLUGINS.md) 참조.


확정 UI의 논리 구조는 DesktopShell → CommandBar Overlay 및 WorkspaceManager → Canvas/WindowManager/ToolRegistry → 개별 Tool instance. Conversation은 일반 Tool이고, 기본 화면에 고정 채팅/LNB/Dashboard를 두지 않는다. Canvas의 world 좌표와 viewport(pan/zoom)를 처음 설계부터 분리한다. 추가 후보 디렉터리 canvas/layout/dispatcher/registry/tools의 책임은 기능 경계에 따라 결정하며 실제 Scaffold는 승인 전 작성하지 않는다. UI Command를 사용자 직접 조작과 같은 Window API에 연결하고, UI 상태와 서버 Task 상태는 분리한다. [UI](../docs/ui/DESKTOP_SHELL.md), [계약](../docs/api/EXTENSION_CONTRACTS.md), [Tool 후보](../docs/ui/TOOLS.md).

## 범용 업무 결과 표현
tasks/approvals/workspace/tools를 재사용하고 authorized artifact 참조를 통해 결과·검증 상태·다운로드를 제공한다. 각 업무마다 전용 UI/Plugin을 생성하도록 강제하지 않는다. Viewer는 선택적 결과 표현이며 UI-012의 지속 기능 확장 요구는 유지한다. Hermes 내부 API에 브라우저가 직접 접근하지 않는다.

## 지속 대화 UI — D-050 후보
Command Bar의 기본 Channel 접수, Conversation Tool의 전체 timeline·topic 검색/선택/정정 및 reply-to, SSE ordered event/reconnect와 late task 결과 origin 표시. 화면 focus/Workspace 상태는 thread routing과 독립. TanStack Query 서버 상태와 Zustand UI 상태 경계 유지. [대화 설계](../docs/ai/CONTINUOUS_CONVERSATION.md).

## Free-floating Desktop 및 Tool SDK — D-052/D-053
DesktopShell은 full available viewport, fixed aspect/card/max-width/grid/dock 금지. Window Manager는 absolute world geometry + world↔viewport transform/zoom, 공통 z-layer 및 portal Command Bar, user lock/optional layout/restore. Tool Host는 manifest/versioned renderer/instance lifecycle, authorized task/session/artifact binding, UI ACK 및 실제 Tool status, independent remote viewport/input mapping. [Free-floating](../docs/ui/FREE_FLOATING_DESKTOP.md), [SDK](../docs/ui/MULTI_WINDOW_TOOLS.md). React/react-rnd 후보 등 라이브러리 확정 전 실제 DPI/zoom/화면·performance/E2E 검증.
