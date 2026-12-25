# OS형 Desktop Shell — 확정 요구사항

자체 React Web UI를 운영체제형 업무 공간으로 제공한다. 기존 관리자형 메뉴, 고정 LNB 및 Dashboard를 사용하지 않는다. 독립 Tool 창이 사용자와 AI의 상호작용 단위다. Windsoft UI 의존성·브랜드·레이아웃 모두 제외한다.

| ID | 확정 요구 | 상세 동작 및 수용 기준 |
|---|---|---|
| UI-001 | OS Desktop Shell | 로그인 후 업무 Desktop. 고정 메뉴/Dashboard 없음. Tool 및 창이 독립적으로 생성, 빈 업무 공간에서 시작 가능 |
| UI-002 | Floating Command Bar | 최상위 입력창, 자연어 대화·명령, 음성 전환·취소·실행 상태. 창 이동/최대화 중에도 접근 가능, 가려지지 않음 |
| UI-003 | Window Manager | Drag 이동, Resize, Maximize/Restore, Minimize, Close, 포커스/Z-order. 키보드 제어, 화면 밖 창 복구 |
| UI-004 | Tool Registry | 종류별 manifest 및 독립 컴포넌트, 같은 Tool 다중 Instance(예: 브라우저 3개). 창마다 독립 상태/데이터/권한 |
| UI-005 | AI Driven UI | AI가 schema 기반 UI Command로 창 열기/닫기/이동/크기/배치/데이터 표시. 임의 JS·DOM·HTML 실행 금지, 사용자 작업 보존 |
| UI-006 | Virtual Desktop | 업무별 독립 Workspace 생성/전환/복구. 다른 Desktop의 창/상태 섞임 금지 |
| UI-007 | Context Awareness | 현재 Desktop/활성 창/선택 데이터/사용자 허용 화면 맥락만 AI에 제공. 권한·목적 제한, 선택 범위 표시 |
| UI-008 | AI Cursor | 실제 AI 작업 대상 창/영역을 별도 Cursor/Highlight로 표시. 작업 중/완료/오류 상태와 사용자 포인터 구분 |
| UI-009 | Workspace Restore | 사용자·Desktop별 창 크기/위치/상태/안전한 데이터 참조 저장, 재로그인 복원. 만료된 출처/권한/플러그인 검증, 실행 재현 금지 |
| UI-010 | Infinite Canvas | Zoom/Pan으로 업무 영역 확장, 좌표 변환·포커스·창 이동 일관성, reset view |
| UI-011 | Auto Layout | 여러 창 자동 배열·정렬·크기 조절. 사용자 잠금 창 보호, 미리보기·되돌리기 후보 |
| UI-012 | Dynamic Plugin | 부족한 Tool 개발·테스트·등록·버전 관리 후 팀장 승인 시 활성. 코어 수정/권한 승격 금지, 롤백 |
모든 12개 채택 완료, 구현은 미승인. 개발 순서 후보: Desktop Foundation(001~004) → AI Interaction(005/007/008) → Workspace Management(006/009) → Advanced Workspace(010/011) → Self-Evolution(012). 이 순서는 기존 P1~P6 단계 Gate와 조율한다.

## 창, 상태, 명령
제안 Tool: Conversation, Document, Code Editor(read-only 기본), Project, Activity/Task Monitor, Knowledge/Experience Review, Approval, Terminal, Browser, File Viewer/Excel, Help Desk. 고정 Dashboard는 포함하지 않는다. 상태: workspaceId/windowId/toolId/instanceId, title, x/y/width/height/zIndex, minimized/maximized, focus, lifecycle, dataRef, schemaVersion. Workspace state는 사용자별 저장, 서버 인가와 version 검증. 화면에 토큰·비밀·원격 shell 인증 정보를 저장하지 않는다.
명령은 OPEN_WINDOW, CLOSE_WINDOW, FOCUS_WINDOW, MOVE_WINDOW, RESIZE_WINDOW, MINIMIZE, MAXIMIZE, SET_CONTENT, SWITCH_DESKTOP, HIGHLIGHT, ARRANGE, RESTORE 등 allowlist 후보. 실행 privilege는 UI Command가 아닌 Execution Gateway에서 검사한다. AI가 창 내 내용을 보더라도 해당 Tool이 인가하지 않은 정보는 검색하지 못한다.
Zustand UI local store, TanStack Query 서버 상태, React Router 인증 경계. react-rnd/Dockview 등은 기능 비교 후보이며 고정 docking이나 admin shell을 요구로 삼지 않는다. 원격 화면·PTY는 별도 Tool. 에러/대기/승인/연결 끊김/재연결/접근 거절 상태를 명시한다.

## Dynamic Plugin 원요청 완료 (UI-012, D-029 상세 후보)

Command Bar의 첨부 기능 요청으로 등록되지 않은 Tool이 발견되면 독립 개발 상태/Terminal Window에서 실제 단계·대기/실패를 표시한다. 사용자가 다른 업무를 수행해도 Task가 비동기로 보존된다. 격리 개발·검증·팀장 활성화 승인 이후 Registry가 Tool version을 제공하고 허용된 OPEN_WINDOW 명령으로 최초 Workspace에 새 기능 창을 실제 실행한다. 예: Excel Viewer가 없을 때 신규 개발 후 파일의 실제 sheet/셀 값을 조회하는 읽기 전용 Window. 가짜 결과/로그, 메인 서비스 재배포, 임의 UI script 실행은 목표에서 제외한다. 취소/권한 만료/반려/재연결, 창 중복 생성 및 실패 상태를 처리한다. [자가개발](../execution/PLUGINS.md) 참조.
