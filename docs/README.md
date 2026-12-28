# 상세 문서 인덱스

| 영역 | 문서 | 목적 |
|---|---|---|
| 제품 | [BRD](product/BRD.md), [PRD](product/PRD.md) | 제품 목표·기능·수용 기준 |
| 아키텍처 | [시스템](architecture/ARCHITECTURE.md), [draw.io](architecture/ARCHITECTURE.drawio), [멀티 사용자](architecture/MULTI_USER.md), [Workspace·실행 구성도](architecture/WORKSPACE_EXECUTION.drawio), [Terminal·Browser 구성도](architecture/WORKSPACE_TOOLS.drawio) | 배치, 흐름, 동시성 |
| AI | [페르소나·협업](ai/PERSONA.md), [성장·기억](ai/MEMORY.md), [지속 대화](ai/CONTINUOUS_CONVERSATION.md), [Context·Memory](ai/CONVERSATION_CONTEXT.md), [추론](ai/INFERENCE.md), [성장 평가·Skill](ai/GROWTH_EVALUATION.md) | 역할, 경험, 실행 정책 |
| 데이터 | [전사 지식 아키텍처](data/KNOWLEDGE_ARCHITECTURE.md), [분류체계](data/KNOWLEDGE_TAXONOMY.md), [DB·ERD](data/KNOWLEDGE_DATABASE.md), [수집](data/KNOWLEDGE_INGESTION.md), [검색·답변](data/KNOWLEDGE_RETRIEVAL.md), [지식·데이터](data/DATA_KNOWLEDGE.md), [대화 DB](data/CONVERSATION_DATA_MODEL.md), [GitHub](integrations/GITHUB.md) | 데이터 모델·출처·동기화 |
| UI | [Desktop Shell](ui/DESKTOP_SHELL.md), [Free-floating Desktop](ui/FREE_FLOATING_DESKTOP.md), [Tool SDK·작업 바인딩](ui/MULTI_WINDOW_TOOLS.md), [Terminal·Browser](ui/TOOLS.md), [음성](ui/VOICE.md) | 독립 창·자비스 상호작용 |
| 실행 | [승인 정책](security/APPROVAL.md), [범용 Agent Runtime](execution/AGENT_RUNTIME.md) · [구성도](architecture/AGENT_RUNTIME.drawio), [Task Scheduler](execution/TASK_SCHEDULER.md), [Sandbox Manager](execution/SANDBOX_MANAGER.md) · [구성도](architecture/SANDBOX_MANAGER.drawio), [자가개발](execution/PLUGINS.md) · [자가개발 구성도](execution/SELF_EVOLUTION.drawio), [Help Desk](product/HELP_DESK.md), [Slack·메일](integrations/COLLABORATION.md) | 실제 업무·승인·실패 처리 |
| 계약 | [API](api/API.md), [추가 계약](api/EXTENSION_CONTRACTS.md) | 기존 API와 추가 API 제안 |
| 인프라 | [배치](operations/INFRA.md), [능동·야간 업무](operations/PROACTIVE_OPERATIONS.md), [보안](security/SECURITY.md) | 운영·접근·개인정보 |
| 개발 | [템플릿](development/TEMPLATES.md), [초기 벤치마킹](development/BENCHMARKS.md), [frontend](../frontend/README.md), [backend](../backend/README.md) | Claude Code 개발 구조 |
| 검증 | [완료 및 인수 기준](delivery/DEFINITION_OF_DONE.md), [로드맵](delivery/ROADMAP.md), [전 단계 검증](delivery/VALIDATION.md), [확장 검증](delivery/EXTENSION_TESTS.md), [지식 개발·품질 인수](delivery/KNOWLEDGE_DELIVERY.md), [대화 개발·품질 인수](delivery/CONVERSATION_DELIVERY.md), [멀티 윈도우 개발·검증](delivery/MULTI_WINDOW_DELIVERY.md) | 단계별 개발·테스트 |
| 관리 | [결정 등록부](governance/DECISIONS.md), [변경 이력](governance/CHANGELOG.md), [프로젝트 지침](governance/PROJECT_INSTRUCTIONS.md) | 이력·승인·동기화 |

확정 요구사항과 설계 후보는 [결정 등록부](governance/DECISIONS.md)를 기준으로 구분한다. 기존 v0.1 문서의 후보 설계 및 실험 기준은 유지하되 후속 확정 요구가 우선한다.

## 대화 기반 Mini App (후보)
- [Mini App 상세 설계](execution/MINI_APPS.md) · [구성도](architecture/MINI_APPS.drawio) · [개발·검증](delivery/MINI_APP_DELIVERY.md)

## 비판적 기술·운영 검증
- [실패 우선 위험 검토](delivery/CRITICAL_FEASIBILITY_REVIEW.md) · [Go/No-Go 실증 Gate](delivery/FEASIBILITY_GATES.md) · [검증 흐름](architecture/FEASIBILITY_GATES.drawio)

## 기능 개발 성공 기준 (D-059)
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다.
[현재 위험 검토](delivery/CRITICAL_FEASIBILITY_REVIEW.md) · [1인 기능 Gate](delivery/FEASIBILITY_GATES.md)
