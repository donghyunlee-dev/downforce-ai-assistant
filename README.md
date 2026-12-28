# Downforce AI Assistant

IT팀의 업무를 이해하고 팀원처럼 협업하며, 사람의 승인 아래 실행하고 경험으로 성장하는 자체 AI 업무 비서 프로젝트입니다.

**핵심 방향:** 업무별 기능을 미리 개발하는 챗봇이 아닌, 세션별 범용 Agent Runtime에서 새로운 목표를 계획·실행·검증하는 업무 비서. [실행 기준선 및 Hermes 검토](docs/execution/AGENT_RUNTIME.md).

현재 상태: **기획·설계 기준선 작성 완료 / 구현 및 실제 환경 검증 전**. Public 저장소에는 일반화된 제품 설계만 보관합니다. 실제 기업의 지식, 대화, 작업 이력, 운영 설정·주소·자격증명은 별도 승인된 비공개 저장소를 사용합니다.

## 개발 담당자 시작점
- [CLAUDE.md](CLAUDE.md) — Claude Code 시작 절차
- [AGENTS.md](AGENTS.md) — 모든 에이전트 공통 개발·승인·문서 관리 규칙
- [문서 인덱스](docs/README.md) — 분야별 설계
- [결정 등록부](docs/governance/DECISIONS.md) — 확정/제안/미결
- **[프로젝트 완료 및 인수 기준 (DoD)](docs/delivery/DEFINITION_OF_DONE.md)** — 모든 개발팀 필수 읽기
- [실행 계획](docs/delivery/ROADMAP.md) · [검증 기준](docs/delivery/VALIDATION.md)
- [프런트엔드 구조](frontend/README.md) · [백엔드 구조](backend/README.md)

이 저장소는 제품 개발 문서이며 사내 운영 AI의 실제 지식 저장소가 아닙니다. 코드 구현은 별도 승인 및 단계별 Gate 검증 후 진행합니다.

## 전사 지식 플랫폼
질문에 대한 근거 있는 정확한 답변은 필수 성공 조건이다. IT팀에서 시작하더라도 전사·다부서 지식 공간/분류/벡터 확장을 초기 논리 설계에 반영한다. [Knowledge Architecture](docs/data/KNOWLEDGE_ARCHITECTURE.md) · [개발/품질 인수](docs/delivery/KNOWLEDGE_DELIVERY.md).

## 지속형 대화 설계 후보
한 명의 AI 비서와 계속 대화하는 경험을 위해 내부 Topic/Conversation/Task 분리와 Context·Memory를 검토한다. [Continuous Conversation](docs/ai/CONTINUOUS_CONVERSATION.md).

## 모니터형 멀티 윈도우
브라우저 전체 가용 Viewport의 자유 배치형 Desktop, 독립 Tool Window와 실제 Agent Sandbox 실행을 연결한다. [Free-floating Desktop](docs/ui/FREE_FLOATING_DESKTOP.md) · [Tool SDK·Binding](docs/ui/MULTI_WINDOW_TOOLS.md).

**추가 검토:** [대화 기반 Mini App 생성 및 재사용](docs/execution/MINI_APPS.md) — 기존 범용 Agent/Plugin/Window Host 활용 후보(D-055/D-056).

**구현 전 위험 검토:** [비판적 구현 가능성](docs/delivery/CRITICAL_FEASIBILITY_REVIEW.md) · [Go/No-Go Gate](docs/delivery/FEASIBILITY_GATES.md). 전 항목 NOT_RUN이며 전체 구현 성공을 가정하지 않는다.

## 현재 검토 기준
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다.
