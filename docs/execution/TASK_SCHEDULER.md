# 다중 업무 스케줄러 및 실행 제어

> 설계 검토안 · D-006 확정 요구를 만족하기 위한 D-018 상세 후보. 구현/정책 수치 미확정.

## 사고와 행동의 분리

업무를 하나의 장기 LLM 호출로 처리하지 않는다. 여러 사용자 및 Slack/메일/자동 업무로부터 들어온 요청을 동시에 접수하고 각각 상태 및 결과를 독립 관리한다. 시스템이 업무 순서와 권한을 통제하고 LLM은 제한된 판단/계획/분석 step을 제공한다. LLM 호출을 끝내면 반환하고 다음 작업에 GPU를 사용할 수 있게 한다. Tool I/O, build, 외부 승인 대기 등은 추론 단계가 아니다.

| 계층 | 책임 |
|---|---|
| Request Intake | 사용자/채널 인증, 지시 및 개별 Task 접수, idempotency, 상태 반환 |
| Executive Controller | 업무 분류, 필요 Tool/단계/의존 관계 제안, 위험 판정 후보, 검증된 일정 계획 |
| Task Scheduler | 정책에 따른 우선순위·공정성·자원 배분, runnable step 선택, checkpoint 관리 |
| Inference Worker | 현재 step별 모델 Context/토큰/timeout, 생성 완료 또는 취소 확인 후 자원 반환 |
| Tool Worker | 조회 API, 파일 작업, 브라우저/terminal, 비동기 Tool 결과 |
| Agent Worker | 일반 목표를 동적 계획·실행·재계획하는 Runtime(Hermes 등), 별도 승인된 개발; 독립 실행 세션, artifact 및 heartbeat |
| Policy / Approval / Audit | 실행 전 인가 및 승인, 결과 확인, 실패/누락 기록; Agent가 제어할 수 없는 권한 경계 |

[Workspace 및 실행 구조도](../architecture/WORKSPACE_EXECUTION.drawio) 참조.

## 독립적인 Queue와 상태

| Queue | 단위 | 정책 후보 |
|---|---|---|
| Task Queue | 사용자 업무 및 다음 실행 가능한 step | priority, dependency, fairness, aging, pause/resume |
| Inference Queue | 모델 호출 한 건 | 초기 공유 모델 단일 슬롯, bounded queue, token/output/time 제한, short interactive 응답과 긴 분석의 공정한 경쟁 |
| Execution Queue | 실제 Tool/Agent 호출 | CPU/RAM/GPU 유형별 제한, lock, quota, timeout, 독립 process/session |

우선순위는 역할만으로 자동 결정하지 않는다. 서비스 영향·긴급도·명시적 정책·대기 시간·작업 소요·자원 요구·의존 관계를 고려한다. 긴급/일반/장시간/백그라운드 업무 분류와 가중치, 사용자별 동시/대기 제한, aging으로 starvation 방지 정책을 확정한다. AI의 분류 결과는 정책의 입력이며 AI가 스스로 권한 또는 우선순위 제한을 우회할 수 없다. 기존 P1 제한 FIFO와 단일 슬롯은 초기 접수/추론 검증에 유지하고, 자원별 Queue와 정책은 후속 Gate에서 검증한다.

업무를 단계별로 계획하고, 외부 실행 결과와 artifact, 완료 step, 다음 step, 입력/정책 버전 등을 checkpoint에 저장한다. 중단/업무 전환은 안전한 step 경계에서만 한다. 일반 모델 API의 생성 중 내부 상태/KV cache 복구를 보장하지 않으며 취소 후 재개할 때에는 확정된 Context/checkpoint로 새 요청을 구성한다. 외부 쓰기가 진행 중이면 강제 선점하지 않으며 결과를 대조한다. LLM/Tool/Agent가 실제로 종료되었는지 확인한 후 자원 슬롯 및 lease를 반환한다.

## 지속 실행 및 복구 후보

- Task는 RECEIVED → QUEUED/WAITING_DEPENDENCY → RUNNING → AWAITING_APPROVAL/PAUSED/WAITING_TOOL → QUEUED/RUNNING → SUCCEEDED/FAILED/CANCELLED/UNKNOWN. Step, Run, Job, Approval의 상태를 별도 유지한다. 실제 상태 정의와 전이는 구현 승인 전 확정한다.
- P2+ 영속화 후보는 기존 PostgreSQL 정본과 Worker lease/heartbeat, 실행 시도 및 sequence event 기록을 활용한다. 중복 worker 처리 방지, crash 후 안전한 reclaim, bounded retry/backoff, idempotency key + payload hash, 상태 전이 transaction을 시험한다. P1의 메모리 제한과 재시작 유실을 숨기지 않는다.
- 진행 상태/승인/결과를 인증된 Task 스트림으로 반환한다. 각 브라우저 접속이 끊기거나 사용자가 다른 업무를 열어도 서버 업무와 결과 조회 권한은 유지된다. 취소/재개/재시도는 사용자/팀장 권한을 적용하고 이미 수행한 변경을 중복 실행하지 않는다.
- 동일 질문 문장의 유사성만으로 deduplication하지 않는다. 사용자 권한·서비스/리소스·장애 유형/시간 구간/오류 코드 및 입력 버전의 일치 여부 확인 후 공통 분석을 연결할 수 있다. 개인 정보, 구독과 반환 내용은 개별 관리한다.
- 공용 모델에 모든 Task 대화 이력을 넣지 않는다. 각 step마다 current Task context와 최신 인가 및 지식을 조립한다. Hermes 등 외부 런타임이 자체 추론을 호출하는 경우에도 GPU 예약/모델 gateway 정책의 적용 가능성을 PoC에서 검증한다.

## 예시 흐름

사용자 A(Excel)의 분석 계획 추론 → 파일 읽기 Tool 실행(추론 슬롯 반환) → 사용자 B의 간단한 문의 답변 → 팀장 장애 분석 추론/로그 조회 → 사용자 C 기능 개발 계획 및 승인 대기 → 사용자 D 문서 조회/답변 → A의 분석 결과 추론 및 Spreadsheet/Chart/Document 창 생성 → C 승인 결과에 따라 다음 step. 실제 순서는 정책 및 자원 가용성에 따라 달라진다. 도구가 CPU/RAM 또는 GPU를 동시에 사용하는 작업인지 확인하며 단일 추론 슬롯이어도 전체 업무를 겹쳐 진행할 수 있다. 본 예시는 성능 보장이나 실제 측정이 아니다.

## 관제 및 검증

팀장 전용 Task Manager Tool에서 권한 내 접속자 수, 업무별 상태(대기/추론/도구/승인/실패), 대기 시간, 오류, 자원 사용률, 실행 결과 및 감사 기록을 확인한다. 우선순위 조정, pause/resume/cancel/승인은 별도 권한 정책이다. 직원은 자신의 업무만 확인한다. LLM·GPU 작업에 대한 예상 대기시간을 실측하기 전 정확한 완료 시각을 표시하지 않는다.

초기 5명 접수, 세션·파일·stream·도구 격리, 안전한 긴급 업무 전환, 짧은 질의 대기, starvation/queue full/중복/동일 자원 충돌, 승인 대기 중 슬롯 반환, 취소 및 장애 재개, 잘못된 결과의 귀속 방지, CPU/GPU/RAM 자원 충돌 시 동작을 검증한다. 실측 지표는 queue wait, TTFT, 추론 tokens/sec, task completion time, p50/p95, 처리량, peak VRAM/RAM, 실패/재시도·취소·slot 누수. 합의된 SLA는 아직 없다. [검증](../delivery/EXTENSION_TESTS.md) 참조.

## 동적 Agent 실행 — D-042 기준선
업무별 static DAG 또는 Agent 역할을 미리 구현하지 않는다. Agent가 다음 행동을 정하고 결과에 따라 계획을 수정할 수 있으며 Core가 실행 범위·의존성·정책·예산을 검증하고 체크포인트를 보존한다. Runtime 내부 agent loop가 장시간 추론을 점유할 때 실제 inference admission 제어 가능성·취소·중복 방지를 검증한다. Hermes의 webhook/API run completion, SSE 및 승인/stop/cancel 지원을 설치 버전에서 확인하며 Core 작업 상태를 대체하지 않는다. [Runtime](AGENT_RUNTIME.md).

## Sandbox 실행 환경 할당 — D-046 후보
Task Scheduler가 Execution Queue/자원 admission을 소유하고 [Sandbox Manager](SANDBOX_MANAGER.md)는 lease 기반 환경 생성·준비·할당·회수만 담당한다. 사용자 로그인마다 생성하지 않고 실제 실행 Task에만 할당한다. cached image / pre-created / pre-started Warm Pool의 준비 지연과 자원비용을 비교한다. 5인 접수와 활성 Sandbox/추론 슬롯 수는 독립이며 Pool 고갈 시 bounded queue, 공정성/aging/timeout을 적용한다. 기존 Task 상태 및 실제 종료 확인 규칙 유지.

## 다중 주제 및 background memory workload — D-050 후보
[지속 대화](../ai/CONTINUOUS_CONVERSATION.md) Turn·Part/Thread origin을 Task/Run에 고정 연결한다. Topic 전환은 실행 취소/재시도 아님. 지연 결과는 원래 task/turn event로 반환한다. Topic routing·요약·private embedding/recall도 inference/CPU 자원 budget 또는 background queue에서 제한해 interactive 질문의 공정성/latency를 검증한다.

## 처리량과 응답성 반증 (D-057 후보)
[비판적 검토 R-02/F5](../delivery/CRITICAL_FEASIBILITY_REVIEW.md): 5명 접수는 5명 응답성 달성이 아니다. 지속 backlog 증가·starvation·장기 Agent와 interactive workload의 실제 GPU service demand/queue/대기, Core/Ollama 이중 queue, timeout 및 실제 lease/slot release 검증. 자원 부족 시 기존 수용 범위를 낮추지 않고 배치/장비 대안을 승인받는다.

## D-059 적용 — 1인 작업 제어 기능
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다. 사용자 한 명의 복수 업무·창과 Task 상태/안전한 취소·복귀·멱등 및 독립 결과를 우선 검증한다. 동시에 처리할 필요는 없으며 용량/스케줄 성능은 후속 운영 검토.
