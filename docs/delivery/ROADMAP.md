# 단계별 개발 로드맵

[프로젝트 완료 및 인수 기준](DEFINITION_OF_DONE.md)(D-045)을 전체 개발 범위에 적용한다. 단계별 완료와 프로젝트 최종 인수를 구분한다. 기존 P1~P6 순서와 Gate는 확정 요구. 새로운 요구의 구체적 배치는 후보이며 개발팀장 승인 후 진행한다. P1부터 Gate 증거가 쌓인 후 다음 단계 승인. 모든 Gate NOT_RUN.

| 단계 | 업무 범위 | 선행/검증 |
|---|---|---|
| P1 | 공개 template 기반 독립 frontend/BFF, 인증, 최소 자체 Command Bar, 실제 로컬 Ollama, SSH reverse tunnel, SSE, 취소, Queue | G1 |
| P2 | 사내 Knowledge Service, GitHub read-only, 정형 Project/Issue/문서 조회, 출처·세션·권한 | G2 |
| P3 | 전사 taxonomy/DB, snapshot/revision, Vector RAG/lexical/정형 검색, sync/삭제/ACL/복구 및 답변 평가 | G3 |
| P4 | persona, 경험/Memory Manager 후보, 검토 및 문서 초안, 허용된 경험 재사용 | G4 |
| P5 | STT/TTS, UI-001~011, Desktop Foundation, AI Context/Cursor, Virtual Desktop·restore·Canvas·Auto Layout | G5 및 G5-UI |
| P6 | Job/Approval/Policy Gateway, 승인된 GitHub 변경, 5명 다중 사용자 검증, Slack/메일, Help Desk | G6, G6-COLLAB/HELP |
| 확장 A | 독립 Terminal, 복수 원격 Browser, 작업 과정 가시화, Local Agent/隔離 | G-TOOLS |
| 확장 B | Hermes 자가개발, Dynamic Plugin UI-012, Excel Viewer 검증 예시 | G-PLUGIN |
| 확장 C | CPU/GPU 최적화, 필요 시 Redis/Graph RAG/추가 Skill/다부서 확장 | 검증 및 별도 승인 |

P1 구현 승인 전: 실제 장비/OS/JDK/Boot/Node/모델 tag와 네트워크, 인증 및 데이터 반출 정책 확인; source template dependency 검증. P2 전 업무 GitHub 비공개 접근 범위. P4 전 지식 검토자와 보존; P5 전 UI library 선정, P6 전 승인 위험도 및 채널/대상 정책. Approval 및 ACL 기본 정책은 P1부터 적용, P6에서 실제 위험 작업 자동화. 다중 사용자 격리는 처음부터 구현 범위에 반영; 처리량은 G1/G6 검증. P1 초기에 전체 기능 scaffold/가짜 동작 구현 금지.

## 확장 A 검증 순서 후보
기존 P1~P6 Gate 유지. Desktop Foundation → 실제 Terminal PTY PoC → 복수 Remote Browser PoC → AI Tool/Window 연동 및 결과 문서 → 음성/Help Desk 연동 검증 순서로 세분화한다. 특히 실제 Terminal 및 Browser를 동시에 실행하는 G-TOOLS PoC에서 기능, 격리, 제어권, 화면 품질, 로컬 장비 부하를 측정한 후 기술 조합과 확장 순서를 팀장이 승인한다. 신규 단계의 구현 시작은 별도 승인 사항이다.

## 확장 B 세부 PoC (D-029~D-031, 순서 후보)

기존 P1~P6 및 확장 A Gate를 변경하지 않는다. 확장 B 도입 전 승인 및 선행 기반을 확보하고 아래 작은 실험을 순서대로 검증한다.

| PoC | 검증 및 결과 |
|---|---|
| B-P1 | 5080 로컬 Hermes 실제 호출: 독립 작업 접수, job correlation, 로그/중단/완료 결과 수신 |
| B-P2 | 독립 React Window/Terminal 상태 표시: 확장 A 및 UI 기반 재사용 |
| B-P3 | 최소 Registry/Manifest·승인·격리 runtime: version 고정 artifact 동적 등록/로딩, Core 재배포 없음 |
| B-P4 | Excel Viewer 부재 → Hermes 설계·실패 테스트→격리 개발·실제 build/검증 |
| B-P5 | 팀장 승인 및 artifact 활성화 → 요청 재개 → 같은 Workspace에 실제 파일 표시, 실패 및 rollback |
| B-P6 | 승인된 GitHub 저장소 코드/테스트/문서 이력, 경험·capability 축적 및 동일 요청 재사용 |

모든 실험 NOT_RUN. 최초 목표는 Level 2이며 Level 3 개선 및 Level 4 Core 변경 제안은 별도 범위/승인. 모델 성능 및 Hermes 연동, 브라우저 runtime 위치·프로토콜 등의 선결 사항은 실제 검증 후 고정한다.


## 후속 상세 검토의 단계 정합성
확정 UI 12개와 다중 사용자 지원을 최종 범위에서 누락하지 않는다. Desktop Foundation → AI Interaction → Virtual Desktop/Restore → Infinite Canvas/Auto Layout → Dynamic Plugin 순서는 UI 내부 구현 의존성 후보이며 기존 P1~P6 및 확장 Gate를 대체하지 않는다. P1에는 최소 독립 입력/대화와 인증/세션/단일 슬롯만 제공하고, Canvas 좌표 및 Window/Tool ID의 확장성을 설계한다. 장기 업무는 저장 계층이 준비된 이후에만 복구 보장 범위를 검증한다. P5에서 UI-001~011, 확장 B에서 UI-012를 검증한다. P6의 Task Scheduler는 Task/Inference/Execution 분리, 승인 대기/Resource lock/Checkpoint/Result routing을 단계적으로 검증하고 처음부터 세션/자료/실행 격리를 고려한다.

다음은 별도 승인 대상인 **추가 후보 Backlog**이며 기존 계획 및 구현 승인에 포함되지 않는다.
- Core/Model Gateway 및 교체 가능한 Agent Runtime, Model Router, 주제별 Agent 역할 분리 (아키텍처·실행 PoC).
- Feedback/Decision Memory, 성장 지표·Regression Test, AI Onboarding/Skill 인증 (P4 이후 평가 후보).
- 위임 승인, Morning Briefing·Watcher·정기 보고·야간 배경 작업 (정책 및 운영 검증 이후).
- 추가 시각화 Tool, 실시간 공유 원격 브라우저 방식, Window 조작/배치 정책 상세 (P5/확장 A/B 검증).
각 후보의 도입/순서/기술·수치와 운영 정책은 [결정 등록부](../governance/DECISIONS.md) 및 [추가 검증](EXTENSION_TESTS.md)을 근거로 팀장 결정 후 승인한다. 코드 구현은 여전히 미진행이다.

## 범용 Agent 실행 검증 우선순위 (D-042/D-043)
기존 P1~P6 순서·Gate와 UI/자기 확장 목표는 유지한다. 일반 업무의 성공을 확장 B Plugin 개발 이후로 미루지 않도록 P2에서 읽기/영속 기반이 확보된 후, 승인된 범용 실행 최소 PoC(G-AGENT)를 우선 수행하는 후보를 추가한다. 단순 대화 G1은 agent 전체 검증이 되지 않는다. P6 이전에는 부작용 없는 합성 fixture와 인가된 읽기/isolated output만 실행; 회사 데이터, 제품 코드 변경, 메일 실제 발송 등은 해당 Gate와 팀장 승인 필요. P6 E2E에서 승인된 테스트 메일 발송 및 다중 사용자·복구를 검증한다. UI 및 신규 Plugin은 제품의 독립 목표로 유지하되 일반 업무에 강제 선행하지 않는다.
| 후보 PoC | 목적 |
|---|---|
| AR-P1 | 실제 Windows Server 버전/Edition과 Ollama/Qwen, Hermes native 또는 가능 시 WSL2 지원, 64K effective context 메모리·속도, API capability 확인 |
| AR-P2 | 독립 일반 Agent run, Workspace 파일·코드·회수, Policy 강제·도구 결과/실패·SSE/취소 |
| AR-P3 | 등록되지 않은 목표 여러 개를 같은 Runtime에서 수행, 실제 파일 검증·artifact 저장/다운로드, 제품 코드·전용 Tool/Plugin 변경 0 |
| AR-P4 | 복수 세션, agent loop 추론 슬롯·tool/승인 대기, 중단/reconnect/재개 및 실패·권한·공정성 |
| AR-P5 (P6) | 통합 문서→XLSX→승인→테스트 메일 및 변조/중복/UNKNOWN 부정 테스트 |
전부 NOT_RUN. Hermes가 주요 요건을 충족하면 우선 활용하고 실패/제약 시 자체 Spring AI/격리 Worker를 비교한다. 기술 채택·구현 착수·운영 정책은 별도 승인. [Runtime](../execution/AGENT_RUNTIME.md), [수용 기준](EXTENSION_TESTS.md).

## 독립 Sandbox PoC — D-046 후보
기존 P1~P6 Gate 유지. P2 기반 AR-P2~4/G-AGENT와 연계하여 (1) Linux VM 및 단일 Container/Model Gateway 호환·격리, (2) cached image/pre-created/pre-started ready 및 혼합 실행 부하 비교, (3) lease·artifact·cleanup·복구/부정 테스트 순으로 검증한다. G-SANDBOX 후보는 [확장 검증](EXTENSION_TESTS.md)에 연결하며 승인 전 설치/구현하지 않는다. 전부 NOT_RUN.

## 지식 플랫폼 우선 작업 — D-047
[지식 작업 분해 및 K1~K8 Gate](KNOWLEDGE_DELIVERY.md)를 기존 P2~P4/G2~G4에 연결한다. P1 인프라 뒤 P2 Catalog/DB/Source, P3 Pipeline/Index/Retrieval/품질 검증, P4 승인 경험/성장, 운영 및 통합을 순차 진행한다. 전체 제품의 확정 요구를 축소하지 않고 정확한 지식 응답 품질을 본격 업무 실행/최종 인수의 필수 근거로 삼는다.

## 지속 대화 개발 작업 — D-050 후보
[Conversation Delivery](CONVERSATION_DELIVERY.md)의 C-CHANNEL/ROUTE/CONTEXT/RECALL/SUMMARY/MEMORY/ASYNC/UX/QUALITY 및 G-CONV 계열을 P1 최소 접수, P2 지속 저장/라우팅, P3 인가 검색/복원, P4 메모리, P5 UI/음성, P6 업무·승인 연동에 조율한다. 기존 P1~P6 및 K1~K8·G-AGENT 유지, 전부 NOT_RUN.

## 멀티 윈도우 구현 후보 작업
[멀티 윈도우 Delivery](MULTI_WINDOW_DELIVERY.md)의 W-SHELL/W-WINDOW/W-CANVAS/REGISTRY/BINDING/VIEWER/REMOTE/AGENT-UI/PLUGIN/QUALITY를 P1 최소 Desktop+P5 완성 및 P2~P6 실제 Task/Tool 연결에 조율. D-052 기본 free-floating/monitor viewport 요구 및 기존 G5-UI/G-TOOLS/G-PLUGIN/G-AGENT, P1~P6 순서 보존. NOT_RUN / 승인 별도.

## Mini App 개발 후보 (D-055/D-056)
기존 G1/G-AGENT/Sandbox와 Window Tool/승인 기반 검증 이후 Static App 경로의 실제 생성→test/build→private preview→승인→영속 version→재접속 실행 PoC 검토. Dedicated renderer 및 업무별 Core 구현 없이 generic Host 검증. 단계 내 확정 위치/추가 runtime/권한 정책은 별도 승인. [G-APP](MINI_APP_DELIVERY.md).

## 실패 우선 검증 의존성 (D-057 제안)
[비판적 검토](CRITICAL_FEASIBILITY_REVIEW.md)와 [F0~F6](FEASIBILITY_GATES.md) 후보를 기존 P1~P6 선행/연계 위험 제거 Gate로 비교한다. 정확한 지식 품질 및 blind 범용 업무 검증을 본격 UI/자기 확장보다 먼저 검토하고 F3 최소 정책·실행 gateway/격리 부정 시험을 실제 Agent 수행보다 앞에 둔다. P6 외부 side effect의 전체 승인/협업 인수는 유지. 하드웨어/엔진 대안·새 의존성/수치·PoC 실행은 팀장 승인 전 OPEN.

## D-059 기능 검증 및 운영 용량 분리
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다. F5-INTEGRATION은 1인 실제 업무/창/저장/재접속까지 통합 실증. 기존 5인 부하·GPU/서버 용량 및 응답 속도 시험은 후속 운영 readiness 항목이며 현 기능 Gate의 선행 의존성이 아니다.
