# 결정 등록부

기준일 2026-12-25. CONFIRMED=사용자가 채택한 요구, PROPOSED=설계 후보, OPEN=미결, SUPERSEDED=교체, VERIFIED=검증 완료. 현재 기능 구현 및 실제 장비 검증 없음. 설계 후보를 승인된 구현 결정으로 오해하지 않는다.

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
| D-017 | PROPOSED | P2 Knowledge Service 별도 배치, PostgreSQL, 문서 검색 Lucene BM25/Nori 기준선 및 필요 시 문서 pgvector/embedding. 장기 기억 검색의 벡터 요구는 D-032로 별도 관리 | 기존 v0.1 / D-032~D-033 범위 명확화 |
| D-018 | PROPOSED | 단일 추론 슬롯 및 제한된 Queue; Task/Inference/Execution Queue, priority/fairness/aging/checkpoint; 실측 후 확대 | 12-23·25 |
| D-019 | PROPOSED | xterm.js·node-pty·WebSocket, Local Agent/Node.js, Playwright·Chromium·virtual display·noVNC(WebRTC 비교), 제한 iframe, AI/사용자 제어권 분리, sandbox, tool schema; react-rnd/Dockview 평가 | 12-25 기술 검토 / [Tool 설계](../ui/TOOLS.md) |
| D-020 | PROPOSED | SOUL/BRAIN/MEMORY/ACTION, identity 파일, 분류 기억, Memory Manager, Redis·Graph RAG 후보. AUTHORITY/TEAMWORK/REFLECTION과 세부 생명주기는 D-033~D-037 | 12-25 |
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

D-012 세부 목표(실제 작업과 복수 검색 창의 실시간 표시 및 결과 문서화)는 [Tool 설계](../ui/TOOLS.md)에 보완하였다. D-019 상세 후보 및 자원 추정은 실측 미완료이며 D-025/D-026의 기술·성능 결정은 OPEN을 유지한다. 기존 SSH 역방향 터널을 변경하는 결정은 없으며 Outbound WSS는 확장 후보이다.

| ID | 상태 | 결정 및 범위 | 근거 / 상세 |
|---|---|---|---|
| D-032 | CONFIRMED | 신입 팀원에서 시작, 교육·대화·문서·업무 경험으로 사내 지식 축적; 업무 GitHub와 내부 기억 분리, 벡터/RAG 활용, 모든 문서 재독 없이 필요한 기억 검색, LLM 교체와 별개로 기억 유지 | 12-25 성장형 대화 / [Memory](../ai/MEMORY.md), B15/F20~22 |
| D-033 | PROPOSED | Semantic/Episodic/Procedural/Organizational/Working Memory, Document vs Memory Embedding, Memory Manager/Reflection/Consolidation, 출처·버전·검색·정정·회수·성장 지표 | 12-25 설계 검토 / [Memory](../ai/MEMORY.md), [Data](../data/DATA_KNOWLEDGE.md) |
| D-034 | CONFIRMED | 팀장 승인 없이 위험·결정 업무 불가, AI가 책임을 대신하지 못함·실수 가능성·권한 자가 확대 차단, 팀워크 기본 Persona 적용 | 사용자 명시 / D-007·009 상세, [Persona](../ai/PERSONA.md), [Approval](../security/APPROVAL.md) |
| D-035 | PROPOSED | 일곱 책임 요소, identity version, Approval Gateway/상세 승인 계획 및 팀장 보고, Slack Bot/Socket Mode 및 전용 메일 계정 후보, 조직 담당자·위임·협업 기억, 성장 보고 | 12-25 설계 검토 / [Collaboration](../integrations/COLLABORATION.md), [Persona](../ai/PERSONA.md) |
| D-036 | CONFIRMED | 사람과의 대화·공식 업무 문서는 한국어 기본, AI 내부 성장 데이터는 영문 또는 모델 최적 표현 허용; 기술 용어 원문 유지 | 사용자 명시 / D-008 상세, [Language](../ai/LANGUAGE_POLICY.md) |
| D-037 | PROPOSED | PostgreSQL+pgvector 장기 기억 실험, 문서 BM25와 hybrid 비교, BGE-M3/Qwen3-Embedding 후보·reranker, Redis 선택, 로컬 Compose/Memory Worker, 언어 정책 schema와 Inspector 및 성장 관리 API, 기존 P1~P6 내 단계 배치 | 12-25 설계 검토 / [Infra](../operations/INFRA.md), [Roadmap](../delivery/ROADMAP.md) |
| D-038 | OPEN | embedding/reranker/model tag와 실제 한국어/영문 품질·토큰·검색 지연, RAM/VRAM 및 Docker 경로, review 권한·보존, 세부 승인 위험도/Slack·메일 scope/공급자·발신 정책, 실제 성장 평가 목표 및 고급 학습 | G3/G4/G6 검증 및 팀장 결정 필요; 모든 Gate NOT_RUN |

D-032는 벡터 기억의 목적을 확정한 요구이며 특정 DB/모델 선택은 D-037의 후보로 구분한다. D-034/D-036은 기존 D-007/008/009와 일관된 상세화로 기존 결정은 폐기하지 않는다.
