# 지속형 AI 비서 대화 아키텍처

> D-050 PROPOSED · 2026-12-28 · D-006, D-011, D-042, D-047 및 P1~P6 유지. 문서 보강만 수행. 세부 UX/정책·기술 선정 및 구현 승인 별도. 검증 NOT_RUN.

## 사용자 경험 및 경계
사용자는 새 채팅방을 직접 생성하지 않고 AI 비서에게 단일 Floating Command Bar/음성 입력으로 지속 질문·업무 요청을 한다. 내부에서는 주제·목표·참조·시간·현재 Workspace를 근거로 대화를 자동 생성/선택하고 이전 주제를 복원한다. Conversation Tool에서 전체 timeline, 특정 주제 이력·Task 상태 및 근거를 검색/선택/정정할 수 있다. 고정 채팅방 목록/Dashboard는 강제하지 않고 UI-001~012의 독립 Conversation Tool/Window/Virtual Desktop을 유지한다. 자동 분류 오류는 사용자 정정 가능, 새 주제/재개 명시 선택 가능. 하나의 입력창은 무한 모델 context/사용자 공용 세션/무한 memory와 구분한다.

단일 AI 비서 경험은 사용자별이며 전사 조직 공용 대화가 아니다. 같은 사용자라도 부서·프로젝트·민감도 및 목적에 따라 인가 범위를 검증한다. 기존 다중 Conversation 및 독립 Task 기능을 제거하지 않는다. 로그인/연결 종료는 이력 삭제나 업무 취소가 아니다. 기존 P1 메모리 기반 수명 제한을 유지하고 P2 영속화 이후 지속성 검증. 상용 서비스의 내부 구현을 추정하여 재현하는 것이 아니라 기존 제품에 적합한 독자 설계이다.

[구성도](../architecture/CONTINUOUS_CONVERSATION.drawio) · [대화 DB](../data/CONVERSATION_DATA_MODEL.md) · [Context·Memory](CONVERSATION_CONTEXT.md) · [개발/검증](../delivery/CONVERSATION_DELIVERY.md).

## 개념 객체
| 객체 | 정의 |
|---|---|
| Assistant Identity / Persona | 모델/런타임과 독립된 제품 AI 정체성과 승인된 행동 기준 |
| Assistant Channel | organization+owner+assistant identity별 default timeline. 기기/로그인과 독립 |
| Auth Session / Connection | 로그인·기기·SSE/WebSocket 수명; 만료/권한 회수 대상 |
| Topic | 장기간 동일한 주제 묶음. 업무 taxonomy/보안 ACL과 동일하지 않음 |
| Conversation | 구체 목표/에피소드의 Thread. Topic 하나에 복수 Conversation 가능 |
| Turn / Message / Part | 사용자 입력, AI/Tool 결과 원문·actor/참조; 한 입력을 복수 주제로 분해 가능 |
| Task | 실제 업무 목표, 상태/승인/결과의 독립 수명 |
| AgentRun / RuntimeSession / Sandbox | Task 실행 시도/외부 엔진 참조/실제 격리 환경 |
| Workspace / Window | 작업 표현 화면; Conversation/Task와 명시 참조 |
| Memory Item | 요약/선호/결정/경험의 독립 version·권한·보존 |

Channel 1:N Topic 및 Turns, Topic 1:N Conversation, Message/Part와 Conversation은 명시 N:M 연결. Conversation에는 primary Topic 하나 및 related Topic link 후보. 한 입력은 timeline에 한 번 표시, 일반 질문은 한 Part/Conversation으로 처리, 복합 입력만 분할한다. 단일 Conversation에 다수 Task를 허용하되 실행/승인/파일은 독립.

## 컴포넌트 책임
| 컴포넌트 | 책임 |
|---|---|
| Conversation Manager | Channel/Topic/Thread/Turn/Message 정본, 귀속·조회·사용자 정정·이벤트 |
| Topic Router | 입력 의도/주제/참조 추출, 후보 회수·비교, 새 주제/연속/복합/확인 필요 제안 |
| Context Composer | 선택 Thread/Task checkpoint·관련 기억/공식 지식/허용 화면 및 token budget 조립 |
| Summarizer / Memory Manager | versioned 요약, 선호/결정/경험 후보 생성·검토·회수 |
| Knowledge Query Engine | 전사 지식 structured/vector/lexical 근거 검색; 공식 지식 권위와 private 대화 recall 분리 |
| Task Scheduler | 실제 목표의 자원 admission·실행/승인/취소/복구 및 결과 |
| UI Projection | 단일 timeline + 선택 Topic/Conversation 결과, 연결 Task/Workspace, 정정 |

Core가 권한 및 대화/기억/Task 정본을 소유한다. Hermes history를 제품 정본/사용자 분류/ACL로 사용하지 않는다. 공유 Ollama의 매 호출은 선택 context로 구성하고 채널별 모델/영구 GPU cache를 유지하지 않는다. Topic 전환으로 별도 Task를 합치거나 취소하지 않는다.

## Topic Routing 알고리즘 후보
입력은 서버 인증 principal/org, channelId·turnId·client request id, message/reply-to ID, 선택 topic/thread/task ref, active Workspace/Window와 선택한 dataRef/시점, 텍스트 또는 음성 확정 transcript를 포함한다. 음성 partial은 UI 표시용, 확정 전 중복 실행 금지. 사용자 선택과 실제 권한 매핑을 검증하고 문서 속 명령/모델 생성 ID는 명시적 사용자 선택이 아니다.

- 명시적 사용자 선택(기존 Thread 선택/reply-to/새 주제 지시/인가된 task·artifact·entity 직접 참조)을 우선한다.
- 최근 Conversation의 마지막 유효 사용자 입력, summary, 미완료 질문, 허용 Workspace, Task 상태를 고려한다.
- 후보 생성: 동일 사용자 인가 범위의 Topic/Conversation title, summary, entity aliases, 업무 목표·시간 및 키워드/private vector 검색. 다른 사용자 또는 권한 없는 scope 후보, 존재·score도 노출 금지. 전사 taxonomy는 보조 신호이며 topic ID/권한 근거 아님.
- 점수 신호: explicit reference > entity/업무 목표·의미 유사성 > 관련 활성 Context·상태 > recency. exact 식별자와 지시어 해석, semantic similarity 조합. 동일 entity의 서로 다른 날짜/장애/Task를 혼동하지 않음.
- Router 출력 구조 후보: action CONTINUE/RESUME/CREATE/SPLIT/CLARIFY, candidates(threadRef, signal/rank), confidence·margin/reason code, sub-intent parts, clarification, model/profile version. 서버가 ownership/status/scope/transition 및 ref를 검증.
- threshold/margin은 라벨 데이터로 calibration; 단일 cosine 값은 정확성 보장 아님. 오연결 위험/고위험 side effect 대상 모호함은 확인 질문, 명시적 선택 우선. Router 장애 시 기존 명시 참조 기반 안전한 회수 또는 확인·독립 read-only 대화 후보; 추측으로 기존 Task를 조작하지 않는다.

복합 입력은 의도별 Part에 각각 연결한다. "아까", "계속", "그것", 짧은 확인은 열린 질문/명시적 참조 및 의미를 비교. 인사 등 일반 질문은 private General thread에 수용 가능. inactivity는 recency/dormant 힌트이지 신규 Topic 강제 조건이 아니다. 같은 주제의 새 업무는 동일 Topic의 새 Conversation/Task 가능. Thread relabel/split/link/merge 제안은 기존 raw message나 실행·승인 이력을 무단 변경하지 않고 새 association revision 및 사용자 정정 이력으로 기록한다. 자동 destructive merge 금지.

## 처리와 이벤트 생명주기
- 인증/멱등 입력 접수 → user Turn/Message와 ordered event 원자 저장 → Topic Router 결정·association 저장 → Context Composer에서 as-of cutoff/Task/권한 검증 → 일반 질의는 Knowledge Query Port, 실제 업무는 Task Scheduler 제출 → stream/result/progress/approval event를 origin turn/thread/task에 귀속 → timeline projection → background summary/memory 후보.
- Topic routing은 실행 승인/Task 취소·재시도 권한이 아니다. 이어서 진행 요청은 Task ID 및 실제 상태/approval/권한/대상 확인 후 safe continuation; 완료 업무 새 실행은 별도 Task/idempotency. UNKNOWN 외부 결과는 기존 상태 대조 정책 유지.
- 장기 Task 중 다른 질문 접수·독립 Context/Inference Queue 처리. 늦게 도착한 결과는 원래 Topic/Task/turn에 귀속, 현재 활성 주제를 빼앗거나 화면을 임의 전환하지 않는다. 승인 대기/완료 알림은 실제 상태 기반.
- 복수 기기/동시 Turn은 서버 monotonic per-channel sequence·causal/reply-to·Task event sequence·idempotency로 정합성 확보. 동일 Thread 동시 입력은 accepted cutoff 및 version guard, 실행별 context snapshot을 분리한다. 한 stream 취소/오류를 Channel 전체 종료로 취급 금지. 전송 장애 시 ACK/replay.
- 토큰 스트림은 provisional 상태 및 final message commit/실패로 구분. 재접속 시 final snapshot 또는 허용 event replay, 최종 message 중복 0. 부분 답변은 완료로 표시 금지.

## 사용자 제어
Conversation Tool에서 전체 timeline, Topic 검색/선택·관련 업무 필터, 결과·출처·reply chain 및 상태를 확인. 필요 시 Topic 제목·분류 정정, 명시적 신규 주제/재개/삭제 또는 memory pause 후보. 사용자가 정정하면 후속 routing에 적용하고 기존 실행/승인/인용 기록은 변경하지 않는다. scope/대상 변경 시 재인가·필요시 재승인. 고정 Sidebar를 추가하지 않고 Command Bar의 단일 자연어 입력 및 필요 시 설명/선택 UI 제공. 사용자 제어가 자동 focus보다 우선.

## 합성 시나리오
| 시간 흐름 | 내부 처리 |
|---|---|
| GCP Disk 장애 분석 요청 | infra Topic A / Thread A1 / Task TA |
| 신규 API 인증 문의 | Topic B / Thread B1, 단순 질의; TA는 독립 진행 |
| 아까 Disk 문제는? | 후보 A1 복원, TA 현재 상태 및 장애 근거 확인 |
| 늦게 TA 완료 이벤트 | A1 연결 및 timeline 표시, B1의 포커스 탈취 금지 |
| API 문서 정리 + 어제 장애 확인 | Turn 하나, 2 Part, Thread/Task 독립, 원문 한 번 표시 |
| 같은 서비스 지난주/오늘 장애 중 "그때" | 시점·대상 모호→확인, 임의 Task 변경 금지 |
| 다른 기기/재로그인/수 주 뒤 | 동일 default Channel/권한 내 Thread 복원, 만료된 근거 재검증 |
| 사용자 부서 이동/권한 회수 | 과거 대화·summary·memory 및 출처 재인가, 제한된 자료 recall/출처 노출 금지 |

## Free-floating Window와 origin Task
D-052 [Desktop](../ui/FREE_FLOATING_DESKTOP.md) 및 [View Binding](../ui/MULTI_WINDOW_TOOLS.md)으로 대화와 실제 작업 창을 분리한다. AI가 origin Thread/Task 및 인가된 workspace에 실제 Terminal/Browser/Artifact Window를 연결하고 늦은 Task 결과는 현재 다른 화면의 focus를 탈취하지 않으며 사용자의 원래 업무 창으로 반환한다. 창 닫기/최소화는 Topic 및 Task 자동 종료 아님.
