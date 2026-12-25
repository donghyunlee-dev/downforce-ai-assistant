# 단계별 개발 로드맵

기존 P1~P6 순서와 Gate는 확정 요구. 새로운 요구의 구체적 배치는 후보이며 개발팀장 승인 후 진행한다. P1부터 Gate 증거가 쌓인 후 다음 단계 승인. 모든 Gate NOT_RUN.

| 단계 | 업무 범위 | 선행/검증 |
|---|---|---|
| P1 | 공개 template 기반 독립 frontend/BFF, 인증, 최소 자체 Command Bar, 실제 로컬 Ollama, SSH reverse tunnel, SSE, 취소, Queue | G1 |
| P2 | 사내 Knowledge Service, GitHub read-only, 정형 Project/Issue/문서 조회, 출처·세션·권한 | G2 |
| P3 | snapshot/revision, RAG/Lucene 평가, sync/삭제/ACL/복구 | G3 |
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

## 기억 및 성장 세부 단계 후보
기존 P1~P6 순서를 변경하거나 후속 기능의 구현을 선행하지 않는다. P1에서 팀원/권한 기본 원칙과 한국어 응답을 확인하되 장기 지식은 초기부터 존재한다고 가정하지 않는다. P2에서 승인된 문서·조직 정보의 정본 및 사내 영속 기반을 마련한다. P3에서 문서 BM25 기준선과 장기 기억 벡터/다국어 embedding을 비교·검증한다. P4에서 Persona 버전, Memory Manager/Recall, 대화 기반 지식 추출, 문서 증분 학습, 검토·Reflection·Consolidation, Inspector/정정/철회, 성장 보고를 검증한다. P5에서 기억/승인 관리를 독립 Tool 창으로 제공한다. P6에서 승인 기반 업무 실행·Slack/Email 협업과 경험/업무 결과 feedback loop를 검증한다. Hermes의 Skill 승격은 별도 확장 Gate 후 실시한다. Graph RAG·LoRA·continual learning은 초기 범위 밖의 검토 후보다.
