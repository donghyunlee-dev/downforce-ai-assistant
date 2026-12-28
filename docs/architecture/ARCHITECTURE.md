# Downforce AI Assistant — 시스템 아키텍처

> 버전 0.1 · 설계 제안 · [편집 가능한 구성도](ARCHITECTURE.drawio)

## 범용 Agent 우선 기준선
D-042에 따라 [Agent Runtime 설계](../execution/AGENT_RUNTIME.md) 및 [개념 구성도](AGENT_RUNTIME.drawio)를 일반 업무의 기준선으로 적용한다. Core가 사용자/Task/권한·상태·감사를 소유하고 Runtime은 자율 계획·도구·임시 코드 실행과 실제 결과 확인을 제공한다. Hermes는 일반 업무 Runtime 우선 PoC 후보이며 제품 개발뿐 아니라 도구 조합과 신규 목표를 해결하는 실행 엔진으로 비교한다. 기존 P1~P6 및 물리 배치 유지.

## 핵심 설계
P1은 GCP의 React/Spring Boot와 사내 Ollama 사이에 SSH 역방향 포워딩만 구성한다. P2 이후에는 같은 사내 PC에 별도 Knowledge Service를 배치한다. Ollama를 호출하는 터널만으로 GitHub API와 DB에 접근할 수 없기 때문이다.

| 위치 | P1 | P2 이후 |
|---|---|---|
| GCP VM | Nginx, React 정적 파일, Spring Boot BFF, 인증, 사용자/팀 ID, 스트림 중계, 제한 큐 | 동일 + 요청 관리 및 UI 이벤트 중계 |
| 사내 PC | Ollama/Qwen, SSH Client | Knowledge Service(Java/Spring Boot), GitHub Adapter, Agent orchestration, PostgreSQL, Keyword/Vector Retrieval(필수 범위, 엔진 평가), Embedding(필수 범위, 모델 평가), STT/TTS(P5) |
| GitHub | 접근 없음 | 공식 지식·Project의 원천, 권한 제한 GitHub App |

GCP는 사내 콘텐츠 영구 저장을 기본값으로 삼지 않는다. P1 대화의 원문은 VM 세션 메모리에 한정하고 재시작 시 유실될 수 있음을 알린다. P2부터 사내 Knowledge Service/DB를 원문 세션의 정본으로 전환하며 P1 임시 내용은 자동 이전하지 않는다. GCP는 인증/요청 관리에 필요한 최소 메타데이터만 보존한다. 단, 질문·답변·출처가 GCP 메모리와 브라우저를 통과하므로 완전한 사내 격리는 아니다. 정보반출 정책은 배포 전 확정해야 한다.

## 실행 경로
- **P1:** 브라우저 → HTTPS GCP BFF → 127.0.0.1:11435 → SSH → 사내 Ollama 127.0.0.1:11434 → 토큰 스트림 반환.
- **P2+:** 브라우저 → BFF → 127.0.0.1:11436 → SSH → Knowledge Service 127.0.0.1:8080 → 사용자 권한 검증 → GitHub 실시간 조회 또는 검색 → 사내 Ollama → 응답/출처/작업 이벤트 반환.
- P2부터 일반 대화도 Knowledge Service 경유로 통합하며 P1 직접 Ollama 경로는 운영에서 비활성화한다. 전환 후 GCP에서 :11435 listener와 해당 PermitListen을 제거하고 :11436만 사용한다. DB는 터널링하지 않는다. 세부 절차는 [Infra](../operations/INFRA.md) 참조.
- Knowledge Service는 GCP가 서명한 단기 서비스 토큰의 issuer, audience, 만료, 사용자/팀 ID를 검증한 뒤 로컬 권한 매핑을 재확인한다. 브라우저가 전달한 사용자 ID를 신뢰하지 않는다. 전송 토큰에는 GitHub credential을 넣지 않는다.
- GitHub App 토큰은 사내 서비스에서 발급·갱신한다. 설치 권한과 서비스 사용자의 읽기 범위의 교집합만 허용한다.

## 논리 모듈
| 모듈 | 책임 |
|---|---|
| Auth / Workspace | 사용자 인증, 팀 및 접근 범위, 화면 상태 |
| Conversation | 세션·메시지·Run 생명주기, 스트림, 취소 및 Context 구성 |
| Inference | LLM Provider Port, Ollama Adapter, timeout/queue/측정 |
| GitHub | GraphQL/REST Client, 프로젝트 필드 매핑, 권한 필터 |
| Knowledge | 원본/버전, 동기화, 검색, 출처, 경험 검토 |
| Execution | 범용 Agent Runtime Adapter, 격리 실행, 승인, Job Worker, 멱등·감사 |
| Artifact | Task별 파일·해시·검증 결과, ACL 및 다운로드/후속 작업 참조 |
| Voice | STT/TTS Adapter, 오디오 처리 및 사용자 제어 |
| Observability | trace ID, 지표, 장애 상태, 감사 로그 |

물리적으로 P1에는 BFF 1개, P2+에는 BFF와 사내 서비스 2개로 제한한다. 도메인별 Modular Monolith로 구성하고, Controller → Use Case → Port → Adapter 방향 의존성을 유지한다. Spring AI는 Adapter/Orchestration 도구로 활용하되 자동 Tool 실행에 전체 권한을 위임하지 않는다. Java 21/Gradle을 기본 후보로 하며 Spring Boot/Spring AI 호환 버전은 PoC에서 고정한다.

## 질문 처리 정책
| 유형 | 처리 |
|---|---|
| 내 업무·일정·상태 | 정형 조회, 서버 필터·정렬, LLM은 표현 담당 |
| 문서·설계·원인 질의 | 접근 범위에 맞는 검색 결과·원문 조각 → 근거 기반 생성 |
| 일반 질문 | 허용 범위 내 LLM 답변, 사내 확인 사실처럼 표현 금지 |
| 변경/실행 | 작업 계획 → 정책 검사 → 승인 → Job 실행 → 결과 확인 |

명시적으로 조회가 필요한 요청에는 정형 Tool을 우선 사용한다. LLM Tool Calling에만 분류를 의존하지 않고 명시적 UI/라우팅 및 검증된 파라미터를 활용한다. 읽기 도구 호출 횟수, 최대 토큰 수, 최대 실행 시간 제한을 둔다.

## 장애 및 동시성
P1에는 단일 실행 슬롯 + 크기가 제한된 FIFO Queue(사용자별 제한 포함)를 적용하는 안을 검증한다. 확정 요구인 5명의 동시 요청 접수와 각 사용자의 독립 상태를 지원하되 5개 병렬 추론으로 해석하지 않는다. 실측 후 확대하며 취소/타임아웃 후 실제 추론 종료 여부를 확인해야 슬롯을 해제한다. 상태 전이는 QUEUED → RUNNING → SUCCEEDED/FAILED/CANCELLED. P6 승인 작업은 별도 DB Job/Worker를 사용한다. GPU 사용을 공유하는 embedding/STT/TTS는 CPU 실행 또는 스케줄링으로 경쟁을 제한한다.

Ollama 다운, 포트 미바인딩, SSH 연결 장애를 구분한다. 실패한 스트림의 중간 답변을 완료 상태로 표시하지 않는다. 읽기 재시도는 제한적, 쓰기 작업은 결과 확인 없이 재시도하지 않는다. 장비 1대는 단일 장애점이며 HA는 범위 밖이다.

## 검증 후 확정할 결정
A01 Qwen 모델/digest/Context 및 동시 슬롯; A02 lexical/vector hybrid의 품질 및 엔진 선택; A03 필수 Vector 검색 구현체 및 embedding 모델 선택; A04 GitHub 조직 권한 매핑 및 동기화 주기; A05 사내 DB 백업·보존 정책; A06 P5 음성 CPU/GPU 배치; A07 컨테이너 도입 여부.
모두 미검증이며 Gate별 근거를 남긴다.

## 참고
- Spring AI Ollama: https://docs.spring.io/spring-ai/reference/integrations/models/ollama/index.html
- Spring AI Tool Loop: https://docs.spring.io/spring-ai/reference/tools/loop.html
- Open WebUI 벤치마크: https://github.com/open-webui/open-webui
- GitHub Projects API: https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-api-to-manage-projects

## 확장 아키텍처
초기 BFF/Knowledge Service 구조를 유지한다. Knowledge Service 내부에서 AI Orchestrator, Policy Engine, Memory Manager, Tool Registry, Job Scheduler, Approval Manager, Execution Gateway를 분리한다. 사용자 세션에서 UI Command만 발행하고 BFF는 SSE로 전달한다. Local Execution Agent는 Terminal/Browser/Hermes Plugin 개발을 격리 Workspace에서 처리하고 상태와 결과를 반환한다. 실시간 PTY/원격 화면에만 별도 WebSocket/원격 뷰 채널을 검증한다. SSH 역방향 터널은 기본 확정 방식이며 Outbound WebSocket agent 연결은 확장 통신 후보로 검증한다. 전체 GPU 자원을 공유하더라도 대화·창·작업·실행·기억은 개별 소유권을 갖는다. 로컬 코어와 승인 시스템에 플러그인의 쓰기 권한을 제공하지 않는다.
[멀티 사용자](MULTI_USER.md), [승인](../security/APPROVAL.md), [Tool 계약](../api/EXTENSION_CONTRACTS.md) 참조.

## Terminal / Browser 확장 구성 후보
[내부 Tool 설계](../ui/TOOLS.md) 및 [확장 구성도](WORKSPACE_TOOLS.drawio) 참조. GCP BFF는 인증·세션 연결·이벤트 중계를 담당하고 기존 사내 Knowledge Service의 Orchestrator/Policy Gateway가 실행 지시를 담당한다. Local Execution Agent(Node.js 후보)는 LLM Worker(Ollama/Qwen), Terminal Worker(PTY), Browser Worker(Playwright/Chromium + virtual display/VNC)를 연결한다. Worker는 별도 권한·격리 환경 및 자원 한도를 갖는다. 브라우저의 화면 전달 및 직접 입력 채널은 AI의 구조화 제어 채널과 분리한다. Window Manager/Session Manager/AI Orchestrator는 각각 UI, 세션 소유권·수명, 계획·정책 조율의 책임을 갖는다. 기존 SSH 및 SSE 기본 경로의 교체/신규 배치/프로세스 분리 여부는 PoC 후 승인한다.

## 자기 확장 아키텍처 상세 (D-029, 제안)

[Hermes 자기 확장 및 원요청 재개 구성도](../execution/SELF_EVOLUTION.drawio) 및 [Plugin 설계](../execution/PLUGINS.md) 참조. Local Execution Agent는 Hermes에 승인된 격리 작업을 위임한다. Core에는 capability lookup, Job/Approval Manager, Plugin Manager/Registry 및 UI Command 계약을 두고 Hermes와 분리한다. 독립 Plugin artifact는 검증·승인 후 격리 runtime에서 로딩하여 기존 React Core의 재배포/재시작 없이 새 Tool Window를 제공하는 목표다. 별도 core 물리 서비스나 전체 monorepo 재설계를 의미하지 않으며 기존 BFF/Knowledge Service 경계와 SSH/SSE 계약을 유지한다. 실제 배포 위치·runtime·agent adapter는 PoC 전 미확정.

## Control Plane과 교체 가능한 Agent Runtime — 상세 후보
공용 AI Persona 및 승인된 기억, 대화/Task 생명주기, 정책·승인·감사, UI Command와 결과 전달은 Java/Spring Boot의 제품 Core에서 관리한다. Hermes를 제품 전체의 제어권자로 두지 않고 일반 Agent 업무 및 별도 승인된 개발 업무를 실행하는 교체 가능한 Adapter/Runtime 후보로 연결한다. Hermes가 agent loop를 소유하면 Spring AI에서 동일 loop를 중복하지 않는다. Model Gateway는 Ollama 등 모델 호출과 Context/자원 정책을 공통화하고 Model Router는 추가 검토안이다. Local Execution Agent는 Tool/Agent Sandbox, 제한된 파일·브라우저·터미널·MCP/API 실행을 위임받는다. 모델 또는 Runtime을 교체해도 업무 상태와 사용자 세션·기억·인가 정책은 유지한다. AI 생성 계획/명령을 데이터로 검증하고 실제 승인 및 위험 판정은 시스템에서 강제한다.

단순한 Modular Monolith를 우선하며 별도 Workflow/Agent Engine 도입은 기존 확정 GCP BFF + 사내 Knowledge Service 배치를 바꾸는 것으로 간주하지 않는다. Spring AI, Hermes Adapter 및 장기 상태 관리 도구(LangGraph/Deep Agents 비교), PostgreSQL 기반 Queue, pgvector 등 필수 Vector 검색 구현체·hybrid 검색 방식 비교, OpenTelemetry 등은 후보이다. PostgreSQL 중심 시작 및 Kafka/Redis/별도 Vector DB/Kubernetes는 실제 병목과 기능 요구 확인 후 검토한다. 기술 선택은 별도 PoC/승인. [Task Scheduler](../execution/TASK_SCHEDULER.md), [Inference](../ai/INFERENCE.md), [Workspace 및 실행 구조도](WORKSPACE_EXECUTION.drawio).

## 역할별 Agent 협업 — 후속 후보
Main AI Assistant가 사용자 요청 접수/계획/분배/보고를 담당하고 Developer(설계/개발), Reviewer(결과 검증), Knowledge Manager(경험/지식 검토), Help Desk(직원 문의)로 논리 역할을 구분할 수 있다. Orchestrator-workers와 evaluator-optimizer 패턴의 적용을 검토한다. 팀장 최종 승인 및 서버 정책이 우선하며 Reviewer의 자체 판정이 승인 대체 수단이 아니다. 같은 16GB 참조 GPU에서는 각 역할마다 모델을 로드하는 방식을 기본값으로 하지 않고 공용 모델을 순차 호출하되 Role/Context/Task를 분리한다. 실제 병렬 처리·권한 및 비용 효과 검증 이전에는 다중 Agent 도입을 확정하지 않는다.

검토 참고(이전 대화에서 제안된 기술 패턴): https://www.anthropic.com/research/building-effective-agents , https://docs.langchain.com/oss/python/langgraph/overview . 버전/호환성·실행 능력은 확인 후 선택한다.

## 독립 Agent Sandbox 배치 — D-046 후보
기존 GCP/SSH/Core 배치를 유지하고 로컬 실행 계층에 Sandbox Manager + 지속 Hyper-V Linux VM/Docker Worker를 검토한다. Core와 shared Ollama를 Container와 분리하고 Task별 lease·workspace·artifact 경계를 강제한다. UI의 Virtual Desktop과 OS 실행 경계를 구분한다. [상세](../execution/SANDBOX_MANAGER.md), [편집 가능한 구성도](SANDBOX_MANAGER.drawio).

## 전사 지식 플랫폼 — D-047 필수 요구
질문에 정확한 근거를 제공하는 검색 기반을 업무 실행의 핵심 선행 품질로 둔다. [Knowledge Platform](../data/KNOWLEDGE_ARCHITECTURE.md) · [구성도](KNOWLEDGE_PLATFORM.drawio) · [논리 ERD](KNOWLEDGE_ERD.drawio). 기존 Core 내부의 Knowledge Service, 다부서/공통 Space·taxonomy·DB/Vector/keyword/정형 API 및 Query Orchestrator를 공통 Port로 연계한다. IT-only schema나 Agent별 Vector DB를 기본값으로 하지 않는다.

## 지속형 대화 관리 (D-050 후보)
Conversation Manager 내 Topic Router/Context Composer/Summarizer 및 Timeline Projection 경계, 단일 사용자 Channel과 여러 독립 Thread/Task를 연결한다. 제품 Core의 대화/권한/스케줄러/Knowledge Port 정본 유지. [상세](../ai/CONTINUOUS_CONVERSATION.md), [구성도](CONTINUOUS_CONVERSATION.drawio), [ERD](CONVERSATION_ERD.drawio).

## 모니터형 멀티 윈도우와 실제 Agent Sandbox (D-052/D-053)
[Free-floating Desktop](../ui/FREE_FLOATING_DESKTOP.md), [Tool SDK/Task View Binding](../ui/MULTI_WINDOW_TOOLS.md), [Task-Sandbox 연결도](MULTI_WINDOW_BINDING.drawio). Core의 Task Scheduler/Execution Gateway가 실제 Sandbox/remote sessions/Tool execution을 관리하고 View Coordinator 및 UI Dispatcher가 인가된 상태/데이터를 Window로 연결한다. Window Manager·결과 Viewer는 실행 정본이 아니라 화면 계층. AI는 runtime capability 및 structured UI command/ACK를 구분하여 실제 업무와 화면을 관찰/제어한다. 기존 GCP/SSH/SSE/WSS 후보 유지.

## 재사용 Mini App (D-055 후보)
[Mini App 설계](../execution/MINI_APPS.md) 및 [구성도](MINI_APPS.drawio): Core App Registry/권한·version·approval → dev Sandbox/Agent/test/build → 비공개 Artifact 저장 → 승인된 version launch grant → 범용 Mini App Host Free-floating Window. Static 우선, capability/runtime 별도 위험 검토. 매번 Core 배포·앱별 영구 service 없음. 기존 제품 Plugin과 일반 업무 분리 유지.
