# 결정 등록부

기준일 2026-12-29. CONFIRMED=사용자가 채택한 요구, PROPOSED=설계 후보, OPEN=미결, SUPERSEDED=교체, VERIFIED=검증 완료. 현재 기능 구현 및 실제 장비 검증 없음. 설계 후보를 승인된 구현 결정으로 오해하지 않는다.

| ID | 상태 | 결정 및 범위 | 근거 / 상세 |
|---|---|---|---|
| D-001 | CONFIRMED | IT팀 전용 시작 후 부서별 확장; 개발팀원형 AI 비서 | 12-23 기획 / BRD |
| D-002 | CONFIRMED | React 자체 웹 UI, Java Spring Boot, GCP HTTPS 인증/중계, RTX 5080 참조 로컬 Ollama/Qwen, SSH reverse tunnel, Ollama 직접 공개 금지 | 12-23 기획 / Architecture |
| D-003 | CONFIRMED | GitHub 문서·코드·Projects·Issues·댓글·PR 지식원; 정형 업무 상태 GraphQL/REST, 문서는 RAG | 12-23 기획 / Data |
| D-004 | CONFIRMED | 공식 지식·경험·원본 이력 분리; 공식 우선; 검토 승인 경험만 공유 재사용; 모델 재학습이 목적 아님 | 12-23·25 성장형 설계 |
| D-005 | CONFIRMED | P1~P6 단계 구축/검증 후 확정; 실제 구현 시작 별도 승인 | 12-23·25 |
| D-006 | CONFIRMED | 5명 동시 사용자, 브라우저 별 독립 세션, 작업, 결과; 공유 모델과 데이터 경계 분리 | 12-25 개발 검토 |
| D-007 | CONFIRMED | 팀장 승인 없이 위험·의사결정 업무 실행 금지. AI는 책임을 지지 못하며 오류 가능성을 전제. 협업 및 감사 필수 | 12-25 성장형 설계 |
| D-008 | CONFIRMED | 한국어 대화/업무 문서 기본; AI 성장 데이터 영문 또는 모델 최적 형식 허용 | 12-25 |
| D-009 | CONFIRMED | Slack 및 메일 협업 방향 | 12-25 |
| D-010 | CONFIRMED | Help Desk 오류·기능 추가·문의 접수, 직접 답변, 미해결 개발팀 전달, 업무 GitHub 기록 | 12-25 |
| D-011 | CONFIRMED | UI-001~012 모든 요구 채택, 고정 메뉴 및 Dashboard 제외 | 12-25 UI 채택 |
| D-012 | CONFIRMED | 웹 내부 Terminal/복수 Browser 팝업에서 작업 진행/검색 결과 가시화 목표 | 12-25 기술 검토 요청 |
| D-013 | CONFIRMED | Hermes가 부족한 기능을 개발해 내부 Excel 창 등으로 제공하는 자기 확장 목표; 등록/활성의 검증 및 팀장 승인 필수 | 12-25 기술 검토/UI 채택 |
| D-014 | CONFIRMED | Public 제품 개발 repo, main/README, License 미설정; 회사 데이터 분리 | 12-25 |
| D-015 | CONFIRMED | 개인 공개 React/Spring Boot template 구조 참고, Windsoft UI 완전 제외; Claude Code 중심 문서 분할 | 12-25 최신 요청 |
| D-016 | CONFIRMED | 새 결정 발생 시 관련 상세 GitHub 문서/등록부 자동 동기화, 공개 범위 내 문서 변경 상시 승인; 구현 승인 아님 | 12-25 최신 요청 |
| D-017 | SUPERSEDED | P2 Knowledge Service 별도 배치·PostgreSQL 후보는 유지. 기존 키워드 우선/벡터 선택 사항 해석은 D-047/D-048로 대체 | 기존 v0.1 → 12-28 |
| D-018 | PROPOSED | 단일 추론 슬롯 및 제한된 Queue; Task/Inference/Execution Queue, priority/fairness/aging/checkpoint; 실측 후 확대 | 12-23·25 |
| D-019 | PROPOSED | xterm.js·node-pty·WebSocket, Local Agent/Node.js, Playwright·Chromium·virtual display·noVNC(WebRTC 비교), 제한 iframe, AI/사용자 제어권 분리, sandbox, tool schema; react-rnd/Dockview 평가 | 12-25 기술 검토 / [Tool 설계](../ui/TOOLS.md) |
| D-020 | PROPOSED | SOUL/BRAIN/MEMORY/ACTION, identity 파일, 분류 기억, Memory Manager, Redis·Graph RAG 후보 | 12-25 |
| D-021 | PROPOSED | Plugin Manifest/Registry, Git worktree, CI test/build, immutable artifacts, approval/rollback | 12-25 |
| D-022 | PROPOSED | 지식/실행/Help Desk API와 논리 모델 확장; 버전 등 구현 세부 미확정 | 본 문서화 |
| D-023 | SUPERSEDED | 기존 단일 기본대화/일반 관리자형 Workspace UI 표현 → D-011 독립 Desktop Shell. 기능 및 수용 시험은 유지 | 12-25 |
| D-024 | OPEN | 모델 태그/digest·양자화·context·slot/SLA·VM/OS·인증 방식·사내 데이터 GCP 전송/보존·조직 접근 범위 | 검증/승인 필수 |
| D-025 | OPEN | 템플릿 실제 버전 호환성, base package, DB 마이그레이션, UI/원격 화면 기술, 플러그인 배포 계약, 메시지 발신 승인 정책, Slack/메일 공급자 | 구현 전 |
| D-026 | OPEN | 기존 설계의 목표 지표 및 P5/P6 이후 확장 단계 순서/범위, 확정된 5명 요구(D-006)의 실제 부하 성능·GPU 슬롯·SLA | 검증 전 |
| D-027 | OPEN | Public이 아닌 운영 업무 저장소의 이름·ACL·보존·연동 자격증명 | 사용자 별도 승인 |
| D-028 | PROPOSED | 초기 공개 벤치마킹 자료를 PoC 후보 및 비교 근거로 관리; 제품 UI 자체 개발 유지; 실제 검증 전 기술 확정 금지 | 12-23 조사, [벤치마킹](../development/BENCHMARKS.md) |
| D-029 | PROPOSED | D-013/D-021 상세: Level 2 자기 확장, 요청 보존·비동기 Hermes 개발/실제 로그·승인·version 고정 artifact 동적 로딩 및 동일 Workspace 원요청 재개, capability 재사용; Level 1~4 성장 구분 | 12-25 자기 확장 검토 / PLUGINS, Architecture, PRD, API, UI, Memory, Data, Security, frontend/backend |
| D-030 | PROPOSED | 5080 단일 개발 작업 Queue 및 자원 quota, B-P1~B-P6 세부 PoC 및 G-PLUGIN 검증 항목. 기존 P1~P6 Gate 유지 | 12-25 자기 확장 검토 / INFRA, ROADMAP, EXTENSION_TESTS |
| D-031 | OPEN | Hermes 외부 호출/완료·취소 계약, 개발 모델 품질·실제 속도·RAM/VRAM, Plugin runtime origin/배포 위치·권한/manifest 계약·지원 Excel 범위, 활성 승인·재개·rollback 실제 검증 | 12-25 자기 확장 검토 / PLUGINS·EXTENSION_TESTS; 구현 승인 및 실측 전 미확정 |
| D-032 | PROPOSED | Control Plane과 Model Gateway 및 교체 가능한 Agent Runtime의 상세 구조; Core/권한·감사 보호; 기존 물리 배치 유지 | 12-25 추가 아키텍처 검토 / [Architecture](../architecture/ARCHITECTURE.md) |
| D-033 | PROPOSED | 세션·Task·step 단위 스케줄러: 사고/행동 분리, 우선도/공정성/aging/자원·의존성, 안전한 전환·checkpoint·중복/충돌 방지, 팀장 관제 | 12-25 다중 업무 검토 / D-006·018 상세 [Scheduler](../execution/TASK_SCHEDULER.md) |
| D-034 | PROPOSED | Model Router, 승인된 외부 추론/Coding Agent 선택 및 로컬 자원 최적화; 실제 모델/동시성 실측 후 확정 | 12-25 검토 / [Inference](../ai/INFERENCE.md) |
| D-035 | PROPOSED | Identity/Feedback/Decision Memory 분류, 출처 검증·회수, 순환 오류 방지 및 성장 지표/Regression Test | 12-25 검토 / [Memory](../ai/MEMORY.md), [평가](../ai/GROWTH_EVALUATION.md) |
| D-036 | PROPOSED | AI Onboarding 및 업무별 Skill 자격 인증, 승인·재검증 | 12-25 아이디어 / [성장 평가](../ai/GROWTH_EVALUATION.md) |
| D-037 | PROPOSED | Morning Briefing, Watcher, 업무 Reminders, 주간 보고, 야간 지식 검토·개선 제안 | 12-25 아이디어 / [능동 업무](../operations/PROACTIVE_OPERATIONS.md) |
| D-038 | PROPOSED | 범위·기한·철회가 명시된 팀장 위임 승인; 기존 위험 업무 개별 승인 유지 | 12-25 아이디어 / [Approval](../security/APPROVAL.md) |
| D-039 | PROPOSED | 역할별 Main/Developer/Reviewer/Knowledge Manager/Help Desk, 동일 모델 순차 공유 및 Context 격리 | 12-25 아이디어 / [Architecture](../architecture/ARCHITECTURE.md) |
| D-040 | PROPOSED | 확정 UI의 세부 운영·구현 후보: Tool 카탈로그, 사용자 조작 우선, 독립 상태/실행, Command 검증/ACK, 좌표·Mini Map·Undo, 화면/음성 동기화·리소스 관리, 브라우저 방식 비교 | 12-25 검토 / [Shell](../ui/DESKTOP_SHELL.md), [Tools](../ui/TOOLS.md), [API](../api/EXTENSION_CONTRACTS.md) |
| D-041 | OPEN | 실제 동시 추론 설정·우선순위 수치·중복 판별·pause/resume·worker 및 lease 방식, UI 라이브러리/라이선스, router/외부 반출·정기 일정·Skill 평가 정책 | 12-25 미검증; D-024~027 유지 |
| D-042 | CONFIRMED | 범용 Agent 중심 제품 방향: 세션별 동적 목표 계획·범용 도구/격리 코드 실행·검증·재판단. 예시/새 업무마다 Core/API/Plugin 개발하지 않음. 일반 실행과 지속 기능 개발 분리; 사내 호스트 Windows Server 환경 | 12-25 사용자의 방향 수정 지시 및 환경 명시 / [Runtime](../execution/AGENT_RUNTIME.md) |
| D-043 | PROPOSED | Hermes를 개발 전용이 아닌 일반 업무 Runtime 우선 PoC 후보로 비교, Core 상태·권한·승인·감사 보존, 자체 Spring AI/Worker 대안, Task별 Sandbox·Artifact 계약 및 G-AGENT/AR-P1~P5 검증 | 12-25 설계/공식 문서 검토 / [Runtime](../execution/AGENT_RUNTIME.md), Architecture, API, Roadmap, Tests |
| D-044 | OPEN | 실제 Windows Server Edition/버전·native/WSL2/격리, Hermes 설치 버전/API 지원·세션/권한·64K context와 5080 성능, 엔진 채택, 임시 코드 승인 범위·의존성·파일 보존·외부 연결 및 Gate 구체 배치/수치 | 12-25 검증 전; D-024~027/D-031/D-041 유지 |
| D-045 | CONFIRMED | 프로젝트 인수 조건: 실환경 인프라·범용 Agent(구현 후 선정된 독립 업무 최소 3개, 사례별 제품 변경 0)·지식과 성장·5인 격리·승인/협업·확정 UI 및 자기 확장·운영 복구. 증거 기반 Gate 및 팀장 최종 인수 승인 전 완료 선언 금지. 일반 Agent PoC를 본격 UI 구현보다 우선 검토; 기존 단계/승인/미결 사항 유지 | 12-25 완료 기준 제안 후 사용자 GitHub 지침 반영 요청 / [DoD](../delivery/DEFINITION_OF_DONE.md) |
| D-046 | PROPOSED | 단일 서버의 Task별 독립 Sandbox Manager, 지속 Hyper-V Linux VM + Docker 우선 비교, 공유 모델·Queue·Warm Pool 후보·Artifact 및 격리/수명주기, 64GB 시스템 RAM 참조 예산과 시작시간 실측 계획. 문서화 승인만 수행 | 12-28 사용자 기술 검토 및 문서 요청 / [Sandbox](../execution/SANDBOX_MANAGER.md) |
| D-047 | CONFIRMED | 지식 기반 정확한 답변을 제품 핵심 성공·실패 기준으로 설정. 벡터 검색 기반, 전사 확장형 공통 조직/부서/Space·부서별 분류 및 데이터 유형 확장, IT팀 우선 적용은 범위 축소 아님, 신규 부서 온보딩에 IT 하드코딩 금지. 전문 DB 설계 및 품질 인수 필수 | 12-28 사용자 요구 및 문서 보강 요청 / [Knowledge](../data/KNOWLEDGE_ARCHITECTURE.md) |
| D-048 | PROPOSED | 전사 taxonomy/type/schema/profile, 3NF 정본·tenant 복합 FK·revision/chunk/embedding·entity/fact/relation·ACL 및 hybrid retrieval, PostgreSQL+pgvector 우선 후보, pipeline/quality gates K1~K8·IT 및 후속 부서 실증 | 12-28 상세 설계 후보 / [DB](../data/KNOWLEDGE_DATABASE.md), [Delivery](../delivery/KNOWLEDGE_DELIVERY.md) |
| D-049 | OPEN | DB/Vector/Lexical 엔진 버전·Embedding 모델/dimension/metric·RLS/partition/ANN·검색 프로필 및 실측 SLA, 실제 분류/원천·개별 권한/보존·2차 적용 부서·평가 데이터, 관리 UI·기술 채택/구현 승인 | 12-28 검증 전 |
| D-050 | PROPOSED | 사용자별 단일 지속 AI 비서 Channel/Command Bar, 내부 Topic·Conversation·Turn/Part 자동 라우팅/복원/정정, 독립 Task 및 비동기 결과 귀속, Context budget·summary·private memory lineage 및 DB·API·품질 시험. 문서화만 승인, 기존 다중 대화·UI/업무/지식·승인 유지 | 12-28 사용자 기술 검토 및 설계 보강 요청 / [Conversation](../ai/CONTINUOUS_CONVERSATION.md) |
| D-051 | OPEN | 자동 분류 threshold/모델/profile, Context·summary 예산, 개인 기억 허용 scope/동의/보존·삭제, voice/multi-device 세부 UX 및 성능 수치, PostgreSQL 구현·실장비 평가 및 기술 채택 | 12-28 미검증; D-050 및 기존 후보와 연계 |
| D-052 | CONFIRMED | 운영체제형 자유 배치·겹침 가능한 팝업 Window, 격자/고정 docking/중앙 고정 폭 구조 금지, 모니터 실제 가용 Viewport를 전체 작업 공간으로 사용. AI가 가상 작업 공간의 실제 업무 Tool을 활용하고 필요 창을 열고 닫는 기존 목표의 연계 명확화 | 12-29 사용자 UI 조건 명시 및 문서 보강/계속 요청 / [Free-floating](../ui/FREE_FLOATING_DESKTOP.md) |
| D-053 | PROPOSED | 좌표/Viewport/zoom/DPI 및 z-order/stacking/lifecycle, Tool Host SDK·Task/Sandbox/remote session·Artifact binding, AI Tool 제어·ACK/실행 검증, user focus/restore/리소스·G-DESKTOP/G-WINDOW 검증 | 12-29 상세 기술 설계 / [Tool SDK](../ui/MULTI_WINDOW_TOOLS.md), [검증](../delivery/MULTI_WINDOW_DELIVERY.md) |
| D-054 | OPEN | 실제 브라우저/OS/지원 해상도·DPI·library/SDK/renderer 버전, 원격 채널/입력/가시성·FPS/latency/quota 및 AI 자동 개폐 범위·UX의 수치/정책/실장비 검증 | 12-29 미검증·구현 승인 별도 |
| D-055 | PROPOSED | 대화 기반 재사용 Mini App: 독립 Sandbox 개발·실제 테스트/preview·사내 immutable version 저장·개인 기본 ACL/승인 공유·범용 Host Tool로 재실행 및 rollback. Static/Capability-backed/Managed runtime 분리, 일반 업무·제품 Plugin·Core 변경 경계. RTX 5080 모델/Agent 후보 실측 | 12-29 사용자 가능성 질문 / [Mini App](../execution/MINI_APPS.md), [검증](../delivery/MINI_APP_DELIVERY.md) |
| D-056 | OPEN | 모델/quant/Hermes 또는 제한 Coding Worker·실장비 품질/시간, 앱 분류별 SDK/저장·origin/승인/공유·보존·quota, 구현·최종 범위 승인 및 실증 | 12-29 미검증 |

| D-057 | PROPOSED | 비판적 실패 우선 기술·운영 검토: 위험 R-01~12, 사전 F0~F6 증거 기반 Go/No-Go, 최소 정책/격리 실행 경계를 일반 Agent PoC보다 선행하도록 의존성 검토, 지식과 범용 실행 실패 시 본격 확장 보류. 기존 확정 범위 유지, 64GB RAM 기준 정리 | 12-29 사용자 비판적 분석 요청 / [위험 검토](../delivery/CRITICAL_FEASIBILITY_REVIEW.md), [Gate](../delivery/FEASIBILITY_GATES.md) |
| D-058 | OPEN | PoC 개발·실행 승인, 실제 환경/데이터/사람 benchmark·허용 위험·SLO/RTO/RPO·업무 시간/운영 비용 기준, 모델/엔진 및 자원 증설·배치 판단, 실패 대안과 도입 결정 | 12-29 모든 실증 NOT_RUN |

| D-059 | CONFIRMED | 기능 개발 성공/실패 및 비판적 가능성 검토는 1인 실제 업무의 완수 기준으로 판단. 5명 동시 접속 및 장비 용량·속도·처리량·SLO는 현재 기능 판정에서 제외하고 후속 운영 용량 검토로 분리. D-006의 운영 목표/이력 및 권한·부서·Task 격리, 모든 구상 기능, 결과 품질·안전·실행 가능성 유지. D-045/D-057/D-058의 기능 판정 범위에 우선 적용 | 12-29 사용자 명시 결정 / [위험 검토](../delivery/CRITICAL_FEASIBILITY_REVIEW.md), [Gate](../delivery/FEASIBILITY_GATES.md) |


D-012 세부 목표(실제 작업과 복수 검색 창의 실시간 표시 및 결과 문서화)는 [Tool 설계](../ui/TOOLS.md)에 보완하였다. D-019 상세 후보 및 자원 추정은 실측 미완료이며 D-025/D-026의 기술·성능 결정은 OPEN을 유지한다. 기존 SSH 역방향 터널을 변경하는 결정은 없으며 Outbound WSS는 확장 후보이다.


## 범위 재확인 — 사용자 요구 근거
- D-011은 UI-001~012 전부에 대한 명시적 채택이다. 초기 Desktop은 화이트보드/OS 배경처럼 비어 있고 입력은 최상위, Conversation은 별도 Tool이며 업무마다 문서·이미지·표/차트 등 시각화 Tool을 동시에 띄워 조작할 수 있다. Infinite Canvas 및 Auto Layout도 최종 범위에서 제외하지 않는다. UI 설계 순서·라이브러리 및 세부 운영 정책은 제안이다.
- D-006의 5인 독립 사용자 요구 및 D-018의 3개 Queue 설계 후보를 혼동하지 않는다. 실제 RTX 5080 처리량 및 Hermes 다중 세션은 검증 전이다.
- 앞선 추가 기획 검토안의 기본 선택값은 실제 사용자 승인으로 간주하지 않는다. UI 12개 외 추가 성장·운영·모델·스케줄 세부·Agent 아이디어는 PROPOSED/OPEN이며 구현 시작 승인도 없다.

## D-042의 기존 설계 정정
업무별 사전 기능 목록 및 미구현 업무마다 Plugin을 개발해야 한다는 해석을 폐기한다. D-013/UI-012와 D-029의 지속적인 제품 기능 자기 확장 목표 및 별도 개발·활성화 승인은 유지하되 일반 업무 수행의 선행 조건이 아니다. D-032/D-033의 Core/Runtime 분리를 활용하며 Hermes 역할의 개발 전용 해석을 D-043으로 확장 검토한다. 기술 선택과 구현 시작·권한 변경 및 실제 장비 검증은 승인되지 않았다.

## D-059 적용 범위
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다. 기술/모델 채택 및 구현 시작 승인은 별도.
