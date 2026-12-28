# 변경 이력

## 2026-12-25 — 기획 기준선
- 최초 기획 BRD/PRD/Architecture/API/Data/Infra/Validation 및 draw.io의 상세 계약, 논리 모델, 검증 계획을 보존하고 후속 요구를 연결.
- 추가 요구: 5명 멀티 사용자, 팀장 승인 및 협업, 성장 기억, Help Desk, UI-001~012, 원격 Terminal/Browser, Hermes 자기 확장.
- Public 개발 저장소와 비공개 운영 지식을 분리. 공개 템플릿 기준 개발 구조, Windsoft UI 제외.
- AGENTS/CLAUDE 및 향후 문서 동기화 규칙 추가. 구현 없음.
- 결정 D-001~D-027. 기준선은 기획 검토 상태이며 모든 기능 Gate NOT_RUN.
## 2026-12-25 — Jarvis Workspace 기술 검토 보완
- D-012(확정 목표)/D-019(설계 후보)의 누락 상세를 보완: 실제 PTY·복수 Remote Chromium, iframe 한계와 화면 스트림, Window/Tool/Session 제어 및 AI/사용자 이관, 실행 보안, 참조 장비 자원 추정, PoC 수용 기준.
- 영향 문서: ui/TOOLS, architecture/ARCHITECTURE 및 WORKSPACE_TOOLS.drawio, api/EXTENSION_CONTRACTS, operations/INFRA, security/SECURITY, delivery/ROADMAP·EXTENSION_TESTS, 문서 인덱스.
- 사용자 요청: 본 대화의 GitHub 문서 비교 및 누락 보완. 기술 상세는 설계 제안, D-025/D-026 미결 유지. 기존 확정 요구·P1~P6·SSH 연결 유지. 구현 및 실제 측정 없음.


## 2026-12-25 — 최초 설계 대화 대조 보완
- 기존 BRD/PRD/Architecture/API/Data/Infra/Validation 및 draw.io 반영 여부 확인. 상세 원설계 유지.
- D-006 확정 5명 사용자 요구와 초기 BRD/검증 계획의 미결 표현 정합화; GPU 슬롯/SLA만 검증 대상임을 명확히 함. 팀장 승인 역할 정합화(D-007).
- D-002 및 D-017에 따라 SSH listener/목적지 방향, 사내 IP 비의존, P2 직접 추론 경로 제거 및 검증 기준 명시. 실제 운영 설정 변경 없음.
- 초기 공개 기술 사례와 참고 링크를 BENCHMARKS.md로 등록(D-028, PROPOSED); 실제 검증 완료로 간주하지 않음.
- 문서 수정만 수행. 모델 성능·네트워크·GitHub 연동 등 기능 Gate는 계속 NOT_RUN.

## 2026-12-25 — 자기 확장형 기능 개발 상세 보완

- 기존 D-013/D-021 및 UI-012와 이번 자기 확장 검토를 대조하고 누락된 Level 1~4, capability 축적·재사용, 5080 개발 Queue, Hermes 비동기 개발/실제 Terminal 상태, 원요청 재개, 동적 Plugin runtime/Manifest, Excel Viewer 초기 범위, 격리·rollback, 세부 PoC와 수용 검증을 보완.
- D-029~D-030는 설계 후보, D-031은 미결. 기존 팀장 승인 필수, 공개/비공개 경계 및 P1~P6 단계 유지. 실제 개발/환경 검증 없음.
- 영향: 실행/PLUGINS와 draw.io, Architecture, PRD, Desktop Shell, API 계약, Memory, Data, Security, INFRA, ROADMAP, EXTENSION_TESTS, frontend/backend 개발 구조 및 문서 인덱스.


## 2026-12-25 — 대화-문서 누락 점검 및 설계 상세 보완
- D-011의 UI-001~012와 D-006의 5인 독립 세션은 기존 기준선에 이미 존재함을 확인. 채택된 UI의 별도 Conversation Tool, 업무별 시각화 Tool, 다중 창/Canvas/AI 화면 제어·Context·복원 및 계약을 상세화.
- Task/Inference/Execution Queue의 step 단위 업무 처리, 긴급 전환·공정성·checkpoint 재개, 중복/충돌 방지, 독립 이벤트·관제, GPU 및 Context 병렬 검증 후보 보완.
- 기존 미채택 아이디어인 Core/Runtime 분리, Model Router, Feedback/Decision Memory, 성장 평가·Regression Test, AI Onboarding·Skill 인증, 능동형·야간 업무, 위임 승인, 역할별 Agent 협업을 별도 PROPOSED로 기록.
- 관련 상세 문서/PRD·BRD/API/Data/개발 구조·인덱스·로드맵·수용 테스트 및 draw.io 논리 구조도에 연결. D-032~D-041 등록. 기존 D-001~D-031 및 단계별 Gate는 유지.
- 공개 제품 설계만 반영, 실제 회사 업무 및 민감 자료 없음. 제품 코드 및 실환경 테스트/배포 미진행; 모든 추가 Gate NOT_RUN.

## 2026-12-25 — 범용 Agent 실행 기준선 정정
- 사용자의 신규 업무마다 기능 개발하는 구조에 대한 지적과 설계 방향 수정 요청을 반영하여 D-042 확정 방향, D-043 설계 후보, D-044 미결 등록. Windows Server 환경은 명시하되 실제 Edition/버전은 미확인.
- 기존 Core/세션/스케줄러를 유지하고 일반 업무 동적 실행, 임시 작업 코드/제품 개발 분리, Task별 Sandbox·artifact 및 결과 전달, 미등록 Viewer와 파일 생성 분리를 명시. Hermes를 일반 업무 실행 엔진 우선 검증 후보로 격상하고 자체 Runtime 대안, 공식 API/코드 실행/Windows 지원 범위와 최소 64K context·5080 실측 제약 검토.
- 상세 [Runtime](../execution/AGENT_RUNTIME.md), [draw.io](../architecture/AGENT_RUNTIME.drawio), 사업·제품·아키텍처·세션·실행/Plugin·AI·권한·API·데이터·협업·UI·인프라·개발 구조·수용 기준과 문서 인덱스 갱신. 일반 업무 사례를 위한 신규 전용 Tool/Plugin 구현 금지, 지속 Plugin 개발 및 기존 12개 UI 목표는 유지.
- P1~P6 순서 유지. G-AGENT PoC 및 P6 승인 메일 E2E 제안; 전부 NOT_RUN. 제품 코드·실제 파일/메일·환경 변경·배포 없음. 문서만 수정.

## 2026-12-25 — 프로젝트 완료 및 인수 기준 확정
- D-045 등록: [Definition of Done](../delivery/DEFINITION_OF_DONE.md)에 7개 필수 인수 영역, 처음 보는 업무의 범용성 검증, 실환경 증거/판정, 단계·구현·프로젝트 완료 구분 및 팀장 최종 승인 명시.
- CLAUDE/AGENTS 시작 지침, README/문서 인덱스, Project Instructions, PRD, ROADMAP, VALIDATION에 연결. 기존 설계, 승인 범위, Gate 및 미결 기술 선택 유지. 문서 갱신만 수행; 모든 실환경 검증 NOT_RUN.

## 2026-12-28 — 독립 Agent Sandbox 실행 환경 검토
- D-046 PROPOSED 등록. [Sandbox Manager](../execution/SANDBOX_MANAGER.md), [draw.io](../architecture/SANDBOX_MANAGER.drawio) 및 Task Scheduler/Runtime/Architecture/Infra/Security/Roadmap/Tests/문서 인덱스 연결.
- 단일 서버 공유 모델, 지속 Linux VM + Container, 작업별 lease/cached image/Warm Pool·cleanup/Artifact, 64GB RAM 참조 자원 예산 및 시작 시간 가설, 실제 격리·동시성 검증 계획. 기존 32GB 수치는 과거 설계 추정이며 확장 예산안이 실측 또는 운영값을 의미하지 않는다.
- 기존 D-006/D-042/D-045 및 P1~P6, 승인 정책 유지. 구현·설치·기술 채택 및 실제 테스트 미승인/NOT_RUN.

## 2026-12-28 — 전사 지식 플랫폼 및 답변 품질 핵심 기준
- D-047 확정 요구, D-048 설계 후보, D-049 미결 등록. D-017의 벡터 검색 선택 사항을 대체하고 기존 Knowledge Service/정형 API·공식 지식/경험/원본 분리·P1~P6 승인 경계를 유지한다.
- [아키텍처](../data/KNOWLEDGE_ARCHITECTURE.md), [카탈로그](../data/KNOWLEDGE_TAXONOMY.md), [DB](../data/KNOWLEDGE_DATABASE.md), [수집](../data/KNOWLEDGE_INGESTION.md), [검색](../data/KNOWLEDGE_RETRIEVAL.md), [개발·품질](../delivery/KNOWLEDGE_DELIVERY.md) 및 2개 draw.io. IT 상세 도메인과 추가 부서 설정 예시, 조직/Space/ACL/버전/분류·typed facts/relations·Chunk/Embedding 및 인덱스, 실제 답변 평가/성장/확장 인수 기준을 보강.
- 기존 BRD/PRD/DoD/검증·로드맵/데이터·Memory/Architecture/보안·API/Backend/Infra·GitHub 계약과 문서 인덱스 정합성 갱신. 구현/설치/실데이터 변경 없음. 모든 K-Gate NOT_RUN.

## 2026-12-28 — 지속형 AI 비서 대화 상세 설계
- D-050 PROPOSED 및 D-051 OPEN 등록. [대화 아키텍처](../ai/CONTINUOUS_CONVERSATION.md), [Context·Memory](../ai/CONVERSATION_CONTEXT.md), [DB](../data/CONVERSATION_DATA_MODEL.md), [개발·품질](../delivery/CONVERSATION_DELIVERY.md), 2개 draw.io와 기존 UI/세션/Runtime/Scheduler/Knowledge/Memory/보안/API/개발·검증·DoD 연결.
- 단일 사용자 timeline과 내부 Topic/Thread/Turn/Part/Task/Run 수명 분리, 자동 분류/복합 의도/이전 주제·사용자 정정, 안전한 context budget/요약/watermark·private 기억과 공용 지식 경계, 비동기 결과 원래 업무 귀속 및 복수 기기 재접속.
- 기존 D-006/D-011/D-042/D-047 및 P1~P6 유지. 문서 보강 완료, 구현/기술 확정·실환경 시험 미진행/NOT_RUN.

## 2026-12-29 — 모니터형 자유 배치 Window 및 Agent Sandbox 연결
- D-052 확정 UX 조건, D-053 상세 후보 및 D-054 미결 등록. [Free-floating Desktop](../ui/FREE_FLOATING_DESKTOP.md), [멀티 윈도우 Tool SDK/AI 실행 바인딩](../ui/MULTI_WINDOW_TOOLS.md), [개발·검증](../delivery/MULTI_WINDOW_DELIVERY.md), 모니터 자유 배치/Task-Sandbox 연결 draw.io 2개와 기존 문서 연결.
- default free-floating, 겹침/Z-order, 실제 monitor viewport/fullscreen 사용자 제약, 좌표/Pan/Zoom/DPI, 상태/복원·사용자 우선, UI Tool과 Sandbox process/Task/Artifact 분리. AI가 실제 Tool을 실행하며 창 열기/바인딩/ACK/결과 표시/안전한 닫기를 수행하는 실행 루프 구체화.
- 기존 UI-001~012/D-012/D-013/D-042/D-046/D-047·P1~P6 유지. 격자/고정 docking 및 모의 작업 UI 대체 금지. 기술 채택/구현/설치·실환경 검증 전, NOT_RUN.

## 2026-12-29 — 대화 기반 업무 Mini App 검토
- D-055 PROPOSED/D-056 OPEN. 일반 일회성 업무, 개인/공유 재사용 앱, 제품 Dynamic Plugin 및 Core 변경의 수명주기 분리.
- Mini App Registry, source/build/version/ACL, 실제 Sandbox 개발·테스트·미리보기/승인·활성화·재실행/rollback 및 Window Host 공통 계약, 모델 후보와 G-APP 검증을 문서화. 구현・실장비 테스트 없음.

## 2026-12-29 — 실패 우선 구현 가능성 검토
- D-057 PROPOSED/D-058 OPEN: 설계 위험 12개(모델/64K·용량/5명·지식/Agent·안전·격리·대화/기억·UI/앱·SPOF/정보 중계·운영/호환)와 F0~F6 사전 검증/중단 조건, 모델 및 Queue 반증 계산, 검증 책임자/측정·비용·SLO 의제 추가.
- 64GB 참조 사양으로 BRD/Runtime/Infra의 현재 검증 기준 정합성을 보강하고 32GB 과거 추정은 역사적 값으로 명시. Dockview 고정 docking이 확정 Free-floating 조건을 대체하지 않음을 재확인.
- 기존 요구/Gate를 축소하거나 기술 채택/구현 승인하지 않음. 실제 PoC 및 성능/보안 결과 없음.

## 2026-12-29 — 1인 기능 성공 기준 재정의
- D-059 CONFIRMED. 5인 동시 접속, 서버/장비 처리 성능은 기능 개발 가능성 및 성공/실패 판단에서 제외. 기존 D-006의 목표와 과거 실측 계획은 운영 확장 검토로 분리.
- 비판적 위험 검토/F0~F6 및 DoD의 기능 검증 경계를 1인 실제 수행 중심으로 재구성. 모델 능력·정확성·범용성·실제 데이터/도구/화면 연동·보안/승인·복구는 그대로 유지. 모든 검증 NOT_RUN, 구현 승인 아님.
