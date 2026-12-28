# Downforce AI Assistant — 단계별 구현·검증 계획

> 버전 0.1 · 모든 Gate 미실행 · 수치 목표는 제안이며 합의 후 고정

전체 프로젝트 인수 및 완료 판정은 [Definition of Done](DEFINITION_OF_DONE.md)(D-045)을 함께 적용한다. 본 문서의 Gate와 확장 검증은 필수 범위에 대한 실제 증거로 연결하며 FAIL/BLOCKED/NOT_RUN 또는 팀장 최종 미승인 상태에서 완료 선언을 금지한다.

## 개발 순서
각 단계 Acceptance Test를 우선 작성한 후 업무 로직을 구현한다. 정책/권한/상태 전이/멱등은 단위 테스트, HTTP/DB/검색은 통합 테스트, 실제 장비·GitHub·외부 접속은 별도의 E2E 테스트로 검증한다. 테스트 환경의 fixture/mock은 운영 코드로 사용하지 않는다. 이전 Gate를 통과하기 전 다음 단계의 전체 기능을 먼저 구현하지 않는다.

| 단계 | 구현 범위 | Gate |
|---|---|---|
| P1 | 실제 Ollama ↔ SSH ↔ GCP ↔ 브라우저, Auth, SSE, 취소, Queue | G1 |
| P2 | 사내 Knowledge Service, GitHub read-only, 정형 조회, 근거/세션 | G2 |
| P3 | 검색, 증분 동기화, 삭제/권한 반영, 복구 | G3 |
| P4 | 경험 후보·승인·중복·충돌·무효화 | G4 |
| P5 | STT/TTS, 멀티윈도우, UI 명령 | G5 |
| P6 | Job/Approval, GitHub 변경, 다중 사용자·감사 | G6 |

## P1 — 모델 및 인프라 PoC
| 검증 | 방법 | 통과 기준(초안) |
|---|---|---|
| Qwen 실행 | Qwen3.5 9B, Qwen3 8B/14B 후보, 실제 tag/digest 기록 | OOM/반복 종료 없이 대표 질의 완료 |
| Context | 4K → 8K → 16K 조건별 동일 질의 및 출력 제한 | 답변 잘림/VRAM/속도 확인 후 가능한 값 고정 |
| 모델 품질 | 한국어·기술 문답 30건(정답 및 근거 사전 준비) | 답변 기준 충족 85% 이상 제안 |
| 추론 지연 | warm/cold 각각 10회 이상, 입력/출력 토큰 동일 수준 | warm TTFT p95 5초 이하, tokens/sec 15 이상 제안; 실제 기준 재협의 |
| 외부 접속 | 사외 네트워크 브라우저, HTTPS 로그인/스트리밍 | 로그인 및 실시간 응답, 비인증 차단 |
| 터널 | 끊기/복원, Ollama 종료/시작, PC 재부팅 | 누출 포트 0, 오류 구분, 60초 내 재연결 목표* |
| 대기열 | 1/2/3/5 사용자 요청 접수, 취소·timeout·queue full | 세션 혼입 0, Queue 상태 및 실패 확인, 슬롯 누수 0 |
| 네트워크 | GCP 공인 IP의 11435/11436/11434 접근 시도 | 외부 접근 0; VM loopback만 정상 |

*인터넷 및 장비가 복구된 시점부터 측정. 복구되지 않는 외부 장애를 시간 보장하지 않는다.
GPU driver, Ollama version, 모델 tag/digest, Context, 양자화, GPU offload, 입력/출력 길이, TTFT, 전체 시간, tokens/sec, Peak VRAM/RAM, 전력/온도 관측 가능 여부를 기록한다. 16GB VRAM에 모델 파일 크기만 맞아도 실제 KV Cache와 runtime 메모리가 추가된다. 무리한 27B/35B CPU Offload를 실시간 기본안으로 정하지 않는다.

**G1 조건:** 외부 HTTPS 응답과 장애 처리, 인증/격리, 포트 비노출을 실제 환경에서 확인. 모델 성능이 목표 미달이면 모델/Context/응답 정책 변경 후 재측정한다.

## P2 — GitHub 연동
- 테스트 조직/Repository 또는 승인된 실제 제한 범위. GitHub App read-only, 조직 Project 권한의 실제 작동 확인.
- README/문서, Issue/Comment, ProjectV2 custom field/iteration, 여러 페이지, draft 및 접근 불가 항목, 누락된 날짜를 확인한다.
- 30건 정형 질의: 현재 값, 담당자, 상태, 일정의 기대 결과를 API/관리자 화면과 대조하여 100% 일치 목표. 최신 조회 실패 시 상태 표시.
- 출처 링크 및 revision, 날짜/동기화 기준 표시. 승인 없는 저장소/다른 사용자 세션/권한 철회에 대한 음성·텍스트·검색 우회 포함 부정 테스트.
- P1 직접 추론 경로를 비활성화하고 P2 내부 서명 토큰과 ACL 검증. P2 전환 후 GCP의 직접 추론 listener 제거 및 접속 거절, Knowledge Service 경유 응답 성공을 검증한다.
**G2:** 접근 권한 위반 0, 정형 결과 및 출처 정확성 통과.

## P3 — 검색 및 RAG
동일 문서 스냅샷/질의로 BM25 기반 lexical, 필수 Vector 의미 검색 및 hybrid 검색 후보를 비교한다. 대표 검색 질의 50개, 각 정답 source/revision/구절을 사전 라벨링(코드 식별자, 한국어 의미, 오류 원인, 문서 없음, 상충). Recall@5 ≥ 0.85, 인용 근거 일치율 ≥ 0.95, 접근 위반 0, 검색 지연 p95 ≤ 1초 제안. 지식 반영 지연은 Poll 15분 주기 후보에서 변경 후 다음 성공 동기화 + 5분 이내 목표; 권한 철회는 온라인 재검증 또는 fail-closed.
최초/증분/삭제/권한 철회, 중복 재실행, 부분 실패 후 cursor 재개, stale revision 노출, 백업 복구 및 인덱스 재생성 확인. pgvector 성능/품질이 부족하면 다른 Vector 구현체 및 embedding/chunk/search profile을 비교·개선한다. D-047 벡터 검색 요구를 제외하지 않는다.
**G3:** 검색 품질과 최신성/권한/복구 목표 충족. 지표가 기준 미만이면 chunk, analyzer, 검색 방식 수정 후 동일 평가 세트 재검증.

## P4 — 경험 축적
동일 오류 해결 후보 2건, 공식 문서와 충돌 후보, 근거 없는 후보, 비밀 포함 후보, 철회된 출처 사례를 준비. 초기 후보 자동 공개 0, 검토 이력/중복 병합·충돌 표시, 승인 지식의 다른 대화 재검색, 근거 회수 시 무효화 확인.
**G4:** 검토 승인 경험만 안전하게 재활용되고 출처 및 revision 추적 가능.

## P5 — 음성·UI
한국어 명령 20건(영문 기술 명칭 포함), 소음 조건, 인식 수정, 입력 취소, 청취 중 표시, TTS 재생 중지. Whisper CPU INT8 및 MeloTTS CPU 후보, LLM 단독/동시 부하 비교. 음성 종료→최초 음성 출력 p95 목표 8초 제안; 컨텍스트/도구 호출 유형별 별도 기록. 텍스트 fallback 필수.
Free-floating 조건에 부합하는 Window Manager 후보로 창 열기·이동·리사이즈·사용자별 복원(Dockview는 비교 후보이며 고정 docking은 불합격), 창 데이터 ACL 및 임의 HTML/URL/명령 거부 확인.
**G5:** 권한 위반·자동 음성 녹음 0, UI/음성 기능 성공, 응답성 검증. 자연스러운 full-duplex/Wake Word는 이후 평가.

## P6 — 승인 업무 및 동시 사용자
테스트 Repository로 Issue 생성 등 최소 허용 작업부터 적용. 미승인/기한만료/파라미터 변경/권한 철회 거부, 승인 1회 실행, 중복 요청·timeout 후 결과 대조, 감사 로그. 1/2/3/5 동시 사용자로 p95 지연 및 오류·Queue 길이를 측정한다. 5명 동시 접수·독립 상태 관리 요구(D-006)는 유지하며 GPU 동시 추론 슬롯과 SLA를 실측 후 확정한다.
**G6:** 무승인 변경 0, 중복 변경 0, 사용자 간 데이터 누출 0, 감사 추적 가능. 서비스 응답 목표 미달이면 동시 실행 수 유지/하향 및 장비 확장 검토.

## 실행 결과 기록 양식
| 테스트 ID | 환경/버전 | 입력·조건 | 기대/기준 | 실제 측정 | 판정 | Evidence |
|---|---|---|---|---|---|---|
| G1-01 | 미기록 | Qwen 후보 | OOM 없음 | 미실행 | NOT_RUN | - |

판정 PASS/FAIL/BLOCKED/NOT_RUN. 실패 시 원인·재현 및 수정 계획을 승인 후 구현하고 재테스트한다. 실제 장비/외부 접속/GitHub의 접근이나 실행은 본 설계 작성 단계에서 수행하지 않았다.

## 다음 의사결정
G1 시작 전: GCP VM 및 사내 PC OS/드라이버, 회사 외부 접속 도메인·인증 방식, 사내 공인 IP 고정 여부, SSH 정책 및 테스트 데이터 범위 확인. G2 시작 전 GitHub 조직/Project·사용자 매핑과 사내 콘텐츠 GCP 중계 허용 확정.

## 추가 요구의 검증
기존 G1~G6은 그대로 유지한다. 5명 독립 사용자, OS UI 12개, 팀장 승인/협업, Help Desk, 원격 Tool, Hermes Plugin의 추가 Gate와 음성 상세는 [확장 검증](EXTENSION_TESTS.md), [로드맵](ROADMAP.md) 참조. 5명 사용 요구는 확정이나 GPU 병렬 처리량과 SLA는 실측 전 미확정이다.

## 범용 Agent 기준선 보완
P1은 단순 추론·접수만 검증하며 기존 Gate 순서를 유지한다. P2 읽기/영속화 기반 확보 이후 범용 Agent Runtime을 실제 Windows Server/Ollama에서 비교하는 G-AGENT 후보, P6에서 범용 실행·파일→승인된 메일을 통합 검증하는 수용 조건은 [확장 검증](EXTENSION_TESTS.md)에 정의한다. 사례별 API/Plugin/Workflow 구현으로 범용성을 통과할 수 없다. 실장비/업무/승인 PoC는 NOT_RUN.

## 전사 지식 품질 확장
[Knowledge Delivery](KNOWLEDGE_DELIVERY.md)의 K1~K8 (NOT_RUN)은 G2/G3/G4 및 DOD-KNOWLEDGE를 구체화한다. 기존 G3 표본/지표는 축소하지 않으며 IT 및 상이 부서·공통/교차 권한 질의, 검색/답변 품질, 실제 벡터 index와 데이터 lifecycle을 실증한다. 근거 없는 확정 응답/권한 누출 등 치명적 실패는 전체 평균으로 상쇄하지 않는다.

## 지속형 대화 성능/품질
D-050 [Conversation Delivery](CONVERSATION_DELIVERY.md)의 multi-turn route/Context/summary/memory fidelity, 5인·다기기·late event 및 token/queue 비용 검증을 기존 G1~G6/K 검증과 연결한다. threshold/SLA는 별도 승인 대상, NOT_RUN.

## Free-floating 모니터 및 작업 Tool 검증
D-052 [멀티 윈도우 필수 인수 조건](MULTI_WINDOW_DELIVERY.md)을 기존 UI-001~012/G5-UI/G-TOOLS/G-PLUGIN/G-AGENT에 연결. 브라우저 가용 viewport/physical resolution/DPR/canvas zoom, 자유 배치·실제 원격 입력·Sandbox 실행 여부/Tool binding·result 검증 및 자원/접근권한에 대한 E2E 증거 요구. 실제 모니터 시험과 수치 승인 전 모두 NOT_RUN.

## Mini App 검증 후보
[Mini App Delivery](MINI_APP_DELIVERY.md)의 G-APP를 별도 실증한다. 실제 모델/Sandbox/브라우저/저장소에서 승인 후 재부팅/재접속에도 기존 앱 version이 실행되고 사례별 Core 변경과 모델 재생성이 없는지 확인. 후보 상태이며 모든 Gate NOT_RUN.

## 반증 시험 및 기준 사전합의
[위험 검토](CRITICAL_FEASIBILITY_REVIEW.md)와 [Gate](FEASIBILITY_GATES.md)의 구체 반증 시나리오, 독립 oracle, Queue 혼합 부하와 비용/SLO·보안 부정 시험을 제안한다. 실제 장비 및 허용 데이터·PoC 구현/실행 승인 미확보. 모든 실증 NOT_RUN.

## D-059 적용 규칙 (우선)
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다. G1~G6의 정확성/기능/보안 및 연동은 유지하고 5인 및 latency/throughput/서버 사양·RTO 등 수치는 운영 준비용으로 분리, 기능 Gate PASS/FAIL에 포함하지 않는다. 실제 1인 기능 검증은 [F0~F6](FEASIBILITY_GATES.md).
