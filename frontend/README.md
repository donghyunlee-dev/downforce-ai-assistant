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
