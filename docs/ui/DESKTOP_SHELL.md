# OS형 Desktop Shell — 확정 요구사항

자체 React Web UI를 운영체제형 업무 공간으로 제공한다. 기존 관리자형 메뉴, 고정 LNB 및 Dashboard를 사용하지 않는다. 독립 Tool 창이 사용자와 AI의 상호작용 단위다. Windsoft UI 의존성·브랜드·레이아웃 모두 제외한다.

| ID | 확정 요구 | 상세 동작 및 수용 기준 |
|---|---|---|
| UI-001 | OS Desktop Shell | 로그인 후 모니터형 전체 가용 Viewport Desktop. 고정 메뉴/Dashboard 및 격자/고정 docking 없음. Free-floating Tool 창이 독립적으로 생성, 빈 업무 공간에서 시작 가능 |
| UI-002 | Floating Command Bar | 최상위 입력창, 자연어 대화·명령, 음성 전환·취소·실행 상태. 창 이동/최대화 중에도 접근 가능, 가려지지 않음 |
| UI-003 | Window Manager | Drag 자유 이동·겹침, Resize, Maximize/Restore, Minimize, Close, 포커스/Z-order. 키보드 제어, 화면 밖 창 복구, 고정 격자 강제 금지 |
| UI-004 | Tool Registry | 종류별 manifest 및 독립 컴포넌트, 같은 Tool 다중 Instance(예: 브라우저 3개). 창마다 독립 상태/데이터/권한 |
| UI-005 | AI Driven UI | AI가 schema 기반 UI Command로 창 열기/닫기/이동/크기/배치/데이터 표시. 임의 JS·DOM·HTML 실행 금지, 사용자 작업 보존 |
| UI-006 | Virtual Desktop | 업무별 독립 Workspace 생성/전환/복구. 다른 Desktop의 창/상태 섞임 금지 |
| UI-007 | Context Awareness | 현재 Desktop/활성 창/선택 데이터/사용자 허용 화면 맥락만 AI에 제공. 권한·목적 제한, 선택 범위 표시 |
| UI-008 | AI Cursor | 실제 AI 작업 대상 창/영역을 별도 Cursor/Highlight로 표시. 작업 중/완료/오류 상태와 사용자 포인터 구분 |
| UI-009 | Workspace Restore | 사용자·Desktop별 창 크기/위치/상태/안전한 데이터 참조 저장, 재로그인 복원. 만료된 출처/권한/플러그인 검증, 실행 재현 금지 |
| UI-010 | Infinite Canvas | Zoom/Pan으로 업무 영역 확장, 좌표 변환·포커스·창 이동 일관성, reset view |
| UI-011 | Auto Layout | 요청 시 선택적 여러 창 자동 배열·정렬·크기 조절. 자유 배치를 기본으로 유지하고 사용자 잠금 창 보호, 미리보기·되돌리기 후보 |
| UI-012 | Dynamic Plugin | 부족한 Tool 개발·테스트·등록·버전 관리 후 팀장 승인 시 활성. 코어 수정/권한 승격 금지, 롤백 |
모든 12개 채택 완료, 구현은 미승인. 개발 순서 후보: Desktop Foundation(001~004) → AI Interaction(005/007/008) → Workspace Management(006/009) → Advanced Workspace(010/011) → Self-Evolution(012). 이 순서는 기존 P1~P6 단계 Gate와 조율한다.

## 창, 상태, 명령
제안 Tool: Conversation, Document, Code Editor(read-only 기본), Project, Activity/Task Monitor, Knowledge/Experience Review, Approval, Terminal, Browser, File Viewer/Excel, Help Desk. 고정 Dashboard는 포함하지 않는다. 상태: workspaceId/windowId/toolId/instanceId, title, x/y/width/height/zIndex, minimized/maximized, focus, lifecycle, dataRef, schemaVersion. Workspace state는 사용자별 저장, 서버 인가와 version 검증. 화면에 토큰·비밀·원격 shell 인증 정보를 저장하지 않는다.
명령은 OPEN_WINDOW, CLOSE_WINDOW, FOCUS_WINDOW, MOVE_WINDOW, RESIZE_WINDOW, MINIMIZE, MAXIMIZE, SET_CONTENT, SWITCH_DESKTOP, HIGHLIGHT, ARRANGE, RESTORE 등 allowlist 후보. 실행 privilege는 UI Command가 아닌 Execution Gateway에서 검사한다. AI가 창 내 내용을 보더라도 해당 Tool이 인가하지 않은 정보는 검색하지 못한다.
Zustand UI local store, TanStack Query 서버 상태, React Router 인증 경계. react-rnd/Dockview 등은 기능 비교 후보이며 고정 docking이나 admin shell을 요구로 삼지 않는다. 원격 화면·PTY는 별도 Tool. 에러/대기/승인/연결 끊김/재연결/접근 거절 상태를 명시한다.

## Dynamic Plugin 원요청 완료 (UI-012, D-029 상세 후보)

Command Bar의 첨부 기능 요청으로 등록되지 않은 Tool이 발견되면 독립 개발 상태/Terminal Window에서 실제 단계·대기/실패를 표시한다. 사용자가 다른 업무를 수행해도 Task가 비동기로 보존된다. 격리 개발·검증·팀장 활성화 승인 이후 Registry가 Tool version을 제공하고 허용된 OPEN_WINDOW 명령으로 최초 Workspace에 새 기능 창을 실제 실행한다. 예: Excel Viewer가 없을 때 신규 개발 후 파일의 실제 sheet/셀 값을 조회하는 읽기 전용 Window. 가짜 결과/로그, 메인 서비스 재배포, 임의 UI script 실행은 목표에서 제외한다. 취소/권한 만료/반려/재연결, 창 중복 생성 및 실패 상태를 처리한다. [자가개발](../execution/PLUGINS.md) 참조.


## 상호작용 모델
UI-001~012의 채택은 구현 시작이나 구체 라이브러리 확정을 의미하지 않는다. 사용자는 빈 화이트보드 또는 OS 배경처럼 구성된 Desktop에서 대화 입력을 중심으로 작업한다. 대화 기록은 별도의 Conversation Tool에서 열고 닫을 수 있으며 고정된 채팅 패널이 작업 공간을 점유하지 않는다. Command Bar는 다른 창보다 위에 있는 독립 Overlay로 Canvas 확대/축소와 무관하게 접근한다. 초기 화면에는 필요한 입력과 상태 표시만 두며 Tool 실행·전환, 최소화된 창 복귀를 위한 간소한 Dock/Launcher는 설계 후보이다. 음성 모드의 축소 표시와 Command Bar 이동/숨김 후 재호출은 추가 검토안이다.

문서 요청에는 Document Tool, 이미지 요청에는 Image Viewer, 데이터 분석에는 Spreadsheet/Chart 등 적합한 Tool을 열어 시각적으로 보여준다. 예를 들어 월별 비교 분석은 Spreadsheet + Analytics + Document를 같은 Desktop에 동시에 열고 Conversation에는 업무 지시·핵심 답변만 기록한다. Tool을 사용자도 직접 실행할 수 있는 방향을 검토한다. 같은 종류의 창 여러 개로 문서/이미지/브라우저 내용을 비교한다. 창 위치·크기와 작업 내용은 별도 상태이며 창을 닫는 행위가 이미 실행 중인 Task를 자동 취소하는 것은 아니다.

## 세부 설계 후보 — 채택 UI의 구현 계약
- Shell: 인증 화면 제외 고정 LNB/상시 Dashboard 없음. Task Manager, 승인, 관제 등 관리 기능도 일반 Tool 창으로 제공한다. Window Manager 및 Tool Registry는 공통 Core로 관리한다.
- Window: pointer drag/resize, Z-order, minimize/restore, maximize/restore, close, focus. Snap, pin/Always on Top, 키보드 접근성, viewport 밖 창 찾아오기, 수동 레이아웃 잠금, 복제/독립 인스턴스는 세부 후보이다. 더블 클릭/터치/작은 화면 UX는 검증한다.
- Virtual Desktop: 사용자별 workspaces를 업무 단위로 구분하고 여러 업무의 화면과 결과를 유지한다. 작업 전환이 다른 사용자의 현재 화면을 바꾸지 않는다. 현재 사용자가 조작하는 화면을 AI가 자동으로 바꾸는 정책은 미확정이다.
- Infinite Canvas: 월드 좌표(window x/y/width/height)와 Viewport 좌표(panX/panY/zoom 및 화면 크기)를 분리한다. Window 최대화는 현재 viewport 기준이다. Zoom In/Out, Pan, Reset/Fit, Mini Map 후보. 좌표 변환·Drag/Resize·AI Highlight가 일치하도록 기본 Window Manager 설계 때부터 고려한다.
- Auto Layout: 업무에 따라 여러 창의 배치·비율·가시성을 제안하거나 조절한다. 좌우 비교/정렬/확대/최소화, 잠금/수동 배치 존중, 사용자 조작 우선, 실행 중 편집 보호, 미리보기/Undo를 검토한다.
- Context Awareness: active Workspace/Window, artifact/revision, 선택 범위(셀·행·문단/코드 범위·이미지 영역), 현재 도구 상태를 구조화된 데이터로 전달한다. 전체 화면 캡처나 모든 키 입력의 상시 전달을 기본값으로 하지 않는다. AI가 "이 데이터"의 대상이 불명확하면 확인하며 소유권·권한·선택 시점의 버전을 재검증한다.
- AI Cursor: 실제로 작업 중인 Window와 선택자/데이터 위치에 사용자 커서와 구분된 마커를 표시한다. 여러 창의 focus/highlight, 음성 설명과 강조의 순서 동기화는 후보이다. AI가 완료하지 않은 작업을 완료로 표현하지 않는다.
- Restore: 창 상태·Tool 내부 상태·Viewport·데이터 참조·버전을 저장하고 재접속 시 권한과 자료 유효성을 검증한다. SSH/PTY/브라우저 실행을 재현하거나 외부 쓰기를 다시 실행하지 않는다. Tool/Plugin의 버전 불일치, 복원 불가 자료는 사용자에게 명시한다.
- Dynamic Plugin: 안전한 Tool 등록 및 로딩만 허용한다. Core와 승인/권한 계층 변경은 자기 확장의 범위가 아니다. [Plugin 설계](../execution/PLUGINS.md)와 연결한다.

UI Command의 의미·전달·결과 계약은 [UI Command 계약](../api/EXTENSION_CONTRACTS.md), 전체 Tool 후보는 [Tools](TOOLS.md), 편집 가능한 논리 구조도는 [Workspace와 실행 아키텍처](../architecture/WORKSPACE_EXECUTION.drawio)를 참조한다.

## 범용 업무 결과 창
UI Tool Registry는 화면 표시와 상호작용용이며 범용 Agent가 파일을 생성할 수 있는지와 독립적이다. 승인된 실제 artifact가 있으면 기존 파일/Document/Spreadsheet 등 Viewer를 사용하고 미지원 Viewer는 인가된 다운로드와 제한 안내를 제공한다. 사용자 요구가 새로운 지속 UI 기능이면 UI-012를 적용. 임시 script 실행 자체를 브라우저 JS/HTML 또는 Plugin 활성화로 처리하지 않는다.

## 지속형 대화 UX — D-050 후보
[Continuous Conversation](../ai/CONTINUOUS_CONVERSATION.md)에 따라 기본 Command Bar/음성으로 사용자가 새 대화방을 직접 만들지 않고 질문을 계속하는 경험을 검토한다. 내부 Conversation Manager가 Topic/Thread를 자동 선택·생성한다. Conversation Tool은 전체 timeline/주제 검색·선택·정정·명시 신규/재개, 출처 및 origin Task의 상태 표시를 지원하는 후보. 독립 Window/Virtual Desktop과 기존 12개 UI 요구 그대로 유지. 늦은 백그라운드 결과는 원래 Topic/Task에 표시하고 사용자의 화면 포커스를 탈취하지 않는다.

## 모니터형 Free-floating 기본 UX — D-052 확정
[상세](FREE_FLOATING_DESKTOP.md) · [16:9 자유 배치 구성도](../architecture/FREE_FLOATING_DESKTOP.drawio). 브라우저 전체 가용 viewport, FHD/QHD/4K 및 다양한 종횡비·DPI를 고려하되 고정 aspect/좁은 카드·grid/dock 레이아웃 금지. Free-floating, 창 겹침·Z-order/사용자 이동 우선, Auto Layout 선택 기능. AI가 Sandbox의 실제 업무 Tool을 활용하고 창 열기/닫기/변경 등을 구조화 명령과 ACK로 수행하는 [Tool SDK·Task 바인딩](MULTI_WINDOW_TOOLS.md)을 연계한다. 구체 디자인/SDK/성능 수치는 PoC 후보.
