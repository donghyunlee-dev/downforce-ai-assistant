# 다중 사용자·작업 실행

## 확정 요구
5명이 동시에 질문 및 작업 요청을 할 수 있어야 한다. 사용자별 브라우저 로그인, 대화 세션, 작업 상태, 파일, 실행 결과, Workspace를 독립 관리한다. 동일 모델을 공유하되 추론 상태나 KV cache가 다른 세션으로 혼입되어서는 안 된다. 팀 공유 공식 지식은 ACL 내에서 공유하며 개인 기억과 원본 대화는 분리한다.

## 제안 모델
userId → sessionId → conversationId/messageId → taskId → runId/executionId → workspaceId/windowId. 모든 서버 요청에서 인증 principal과 리소스 소유권을 검증하며 프런트 ID는 인가 근거가 아니다. 작업은 별도 Sandbox/Worktree/Branch, 제한된 credential, 저장 경로, 브라우저 Context/프로필로 격리한다. 팀장 관제는 승인된 업무 메타데이터만 보며 개인 원문은 권한 정책을 따른다.

| Queue | 목적 | 후보 정책 |
|---|---|---|
| Task Queue | 요청 수집, 우선순위·의존성·승인 대기 | 사용자별 fair scheduling, aging, deduplication |
| Inference Queue | GPU 추론·context 예산 | 초기 1 슬롯, bounded FIFO, 공정성·취소; 실측 후 확대 |
| Execution Queue | Shell/Browser/Hermes/외부 API 작업 | 작업별 자원 lock, 의존성, timeout, 순차/제한 병렬 |
사용자가 5명이라는 요구는 동시에 5개 모델 인스턴스 실행을 의미하지 않는다. 긴 작업을 비동기 접수하고 taskId를 반환; 대기/진행/승인/완료 이벤트, reconnect 후 상태 조회를 제공한다. Priority, Preemptive, Time Slicing은 가능한 지점과 안전한 checkpoint에서만 검토하며 외부 쓰기 실행 중 강제 선점을 하지 않는다. CPU/GPU/RAM 자원 예산·파일 lock·Git branch lock·작업별 최대시간을 적용한다.
상태: RECEIVED → QUEUED/WAITING_DEPENDENCY → RUNNING → AWAITING_APPROVAL → QUEUED → RUNNING → SUCCEEDED/FAILED/CANCELLED/UNKNOWN. 실제 작업이 중지된 이후 자원 반환, UNKNOWN은 대조 후 수동 확인. 멱등 키+payload hash, checkpoint·retry·resume, 오류 및 이벤트 sequence 기록. 실행 중 중단된 작업은 완료라고 표시하지 않는다.

## 5인 동시 사용의 실제 시나리오
- 로그인 인증 세션과 대화방 ID를 구분한다. 한 사용자도 여러 Conversation/Task/Workspace를 보유하며 다른 브라우저 연결에도 자신의 권한 아래 이어서 확인할 수 있어야 한다.
- A의 Excel 분석, B의 일반 문의, 팀장의 장애 분석, C의 기능 개발, D의 문서 검색 요청은 각각 고유 대화/Task를 생성한다. LLM 한 슬롯에서 먼저 A의 계획 추론을 끝내고 A의 파일 I/O를 별도 실행한다. 그동안 B 응답을 추론하고 팀장의 긴급 업무 추론을 다음 안전 지점에 배치한다. 다른 작업의 승인 대기/빌드/네트워크 I/O는 추론 슬롯을 점유하지 않는다.
- 동일 모델 가중치를 공유하되 요청 별 Context는 Persona + 인가된 세션 이력 + 현재 Task checkpoint + 권한 내 지식/도구 결과로 조립한다. 개인 대화, 내부 작업 파일, 선택 영역, 응답 스트림과 결과가 다른 사용자에게 전달되지 않는다. 5명의 브라우저 접수/응답 처리와 5개 동시 GPU 추론을 혼동하지 않는다.
- P1의 임시 세션은 프로세스 재시작으로 유실될 수 있음이 전제이다. 지속 업무 및 화면 복원은 영속 계층 도입 이후의 수용 요구이며 P1에 이미 제공된다고 표현하지 않는다.

## 실행 충돌 및 공유 범위 — 후보
| 대상 | 제어 |
|---|---|
| 동일 Git Repository/파일 | Task별 독립 worktree/branch; 병합 시 버전·변경 충돌 검증 및 승인 |
| 서비스/외부 자원 | resource key lock, 제한된 권한 및 실행 전 최신 상태 확인 |
| DB·공식 지식 문서 | Transaction, optimistic lock, revision/precondition, 승인 |
| Terminal/Browser/파일 | task별 Sandbox/PTY/Browser Context, 데이터 경계 및 quota |
| 동일 장애·중복 작업 | 인증 범위/대상/발생 구간/오류 증거가 일치할 때만 연결. 개인 정보·결과 반환 범위를 독립 관리 |
| UI stream | principal 및 workspace별 구독; sequence/reconnect/만료 확인 |

Persona/행동 원칙·승인 정책은 공통이며 공식 지식과 검증 경험은 ACL 범위에서만 공유한다. Working Memory/현재 개인 대화·업로드 파일·업무 상태를 전역 Context로 넣지 않는다. 팀장 관제는 허용된 업무·자원 메타데이터/승인·결과만 표시한다. 업무 순서의 상세 후보는 [Task Scheduler](../execution/TASK_SCHEDULER.md), 모델 및 부하 검증은 [Inference](../ai/INFERENCE.md) 참조.

## 독립 Agent 실행 (D-042)
인증 세션과 대화, Task, Agent Run 및 외부 runtimeSessionId는 별도 객체다. 동일 사용자 복수 Task도 격리하고 사용자의 별도 목표를 동일 runtime working directory/history에 자동 합치지 않는다. 공유 Ollama를 사용하되 매 실행에 허용 Context/파일/권한/예산을 매핑하고 Workspace 창과 실제 실행 수명을 분리한다. 실제 Hermes 세션 기능은 제품 ACL을 보장하지 않으므로 Core의 소유권 및 OS 격리를 적용. [Runtime](../execution/AGENT_RUNTIME.md).

## 멀티 부서 지식 격리
[전사 Knowledge Space](../data/KNOWLEDGE_ARCHITECTURE.md)의 org/department/space/grant/source ACL을 사용자 접근과 분리하고 검색 시 함께 검증한다. 부서 단위 카테고리 및 공유 공통 공간, project grant를 설정으로 확장하되 다른 팀의 지식 또는 존재 정보가 노출되지 않도록 K2/G3 부정 테스트를 실시한다.

## 기본 Assistant Channel과 독립 Thread — D-050 후보
기존 user/session/conversation 관계를 [대화 데이터 모델](../data/CONVERSATION_DATA_MODEL.md)의 organization+owner+assistant Channel과 로그인 Session의 독립 수명으로 구체화한다. 하나의 Channel에 Topic/Conversation/Turn/Part 및 복수 Task를 연결하며 same-channel FK/ACL·기기별 선택과 ordered event/idempotency를 검증한다. 다기기 또는 로그아웃 후 P2+ 복원, 타 사용자 완전 분리, 주제 전환·결과의 원래 Task 귀속을 유지한다.

## 창/실행 독립 경계
D-052/D-053 [멀티 윈도우 Binding](../ui/MULTI_WINDOW_TOOLS.md)으로 사용자·Workspace·tool instance와 origin Task/Run/Sandbox/remote session/artifact refs를 검증한다. 1 Task에 여러 Window 가능, 단순 Viewer는 실행 환경 미할당. 5명 접수 및 독립 창/작업을 유지하되 활성 실행/stream 자원은 실측 제한. 타 사용자 원격 frame/input/파일·event/restore 접근 차단.

## D-059 평가 범위
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다. 본 문서의 5인 동시 운영 용량/슬롯 설계는 운영 확장 참고이며 현재 기능 성공 판정의 선행 조건이 아니다.
