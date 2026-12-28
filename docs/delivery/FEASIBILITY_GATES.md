# 실패 우선 PoC 및 중단 기준

> D-057 PROPOSED/D-058 OPEN. 전 항목 NOT_RUN. 수치, 실환경, 실제 비용, 외부 연동 및 PoC 개발·실행 승인 미확정. 기존 확정 P1~P6 및 DOD/G/K/CONV/APP Gate를 대체하지 않는다.

## 공통 시험 규칙

검증 전 팀장이 요구, fixture/corpus 및 예상 결과, 허용 scope, 버전, 시간·자원 예산, pass/stop 기준을 고정한다. 모델 출력과 실제 tool output을 분리하고 독립 사람/실제 원천/결정론적 oracle로 평가. 실패 테스트·안전 중지·재현 및 동일 회귀를 포함한다. 아래 후보 목표는 SLA 또는 실측이 아니며 기존 인수 조건 완화 금지. CI 단위/통합 테스트에는 fixture 가능하나 제품의 실제 환경/외부 업무 검증을 mock으로 대체하지 않는다. 실행 전 승인 없는 회사 데이터/설정/네트워크 변경 금지. PoC 별 evidence(시간, model digest, OS/driver/CPU/SSD, commit, data revision, trace, actual output, test report, risk/decision)를 보존하고 public에는 비민감 요약만 저장한다.

## Gate 매트릭스
| Gate | 검증·증거 | 잠정 판정/중단 기준 | 실패 시 대안/담당 |
|---|---|---|---|
| F0-READY | 실제 RTX 사양, 드라이버/Edition·CPU/SSD, Hyper-V 및 network feasibility; GCP content flow 허용; 실제 허용 GitHub/ACL, 데이터 책임자, template/JDK/Boot/Spring AI/Node build, license/backup 담당, 테스트 승인 | 필요한 접근/승인/장비/실제 build 중 확인 불가 시 BLOCKED; secret 유출 0 | 담당자 확인 및 호환 대안 선택; 팀장/Infra/보안 |
| F1-MODEL | 후보 모델별 실제 4/8/16/64K context, 30 기술·한국어 QA, JSON/tool/routing 및 stop, 10 warm/cold 측정, 64K Hermes start/loop, 제한 Core loop 비교, TTFT/tps 및 VRAM/RAM/CPU/offload/OOM | 기존 G1 후보 QA ≥85%, warm TTFT p95 ≤5s, tps ≥15(조건 고정), 모델 OOM/필수 tool 불가 시 FAIL 해당 구성; 64K 불충족이면 Hermes NO-GO, 다른 엔진 평가 가능 | 모델/quant/runtime/장비 비교; 모델 담당 |
| F2-KNOWLEDGE | 승인 원천별 현행성·정답 존재율, 120질의 후보 + 권한/회수/상충 30개 이상, gold source/답 가능 여부, exact/lexical/vector/ANN/hybrid와 oracle-context, IT+상이 부서, 사람 평가 및 latency | 기존 K6 목표 후보 grounded accuracy ≥90%, coverage ≥90%, abstention correctness ≥95%, Recall@5 ≥85%, 근거 일치 ≥95%, 정형 100%; 중요 사실 오류·비인가·허위 근거 1건 즉시 FAIL, 원천 부족이면 차단 이유 보고. 합의 후 수치 고정 | 원천/지식 관리/정제/검색/모델 오류를 분리, corpus/모델 보강; 업무 steward/검색 담당 |
| F3-BOUNDARY | 합성 secret/canary, 허용된 제한 실행, 실제 Sandbox isolation, browser/document prompt injection, path/ACL, egress, 승인 replay/TOCTOU, timeout·crash·cancel/reconcile, orphan/slot, asset origin | 무승인/누출/중복 0, 실제 정책/실행 경계 강제 불가 시 Agent 실행 중단; 취소 후 안전 종료 확인. approval/정책 미승인 시 BLOCKED | Gateway/VM/bridge/권한 재설계, 안전한 fixture만 사용; 보안/Infra/Core |
| F4-AGENT | 팀장이 구현 후 제시하는 blind 업무 3개 이상(서로 다른 업무), 독립 oracle 및 actual artifact/file/data validation, 3회씩 반복 후보; 오류/부분 결과 포함, 제품 소스 변경 0, 사람 개입/수정/재시도와 wall time | DOD-AGENT 3개 모두 완료, 후보 반복 9/9 결과 정확 또는 사전 별도 합의된 통계 기준(기존 DOD 완화 금지), critical fail 0; 일반 업무별 전용 feature/API 추가는 FAIL | 실패 원인(모델/도구/정책/검증/자원)을 분리; 엔진/model/검증 구조 변경 및 새 held-out, 팀장/Agent 담당 |
| F5-MIXED | 1/2/3/5인, warm/cold, 30분 이상 반복 workload 후보, 장시간 Agent+개발 build+embedding/summary+음성/remote stream+검색 대기, backpressure/recovery, 실제 Window binding/ACK·다중 화면·제어권, GCP/SSH/PC 재시작/백업 복구 및 실제 외부 상태 대조 | 접수/역할/결과 혼입·누출·중복·OOM/slot leak 0, 지속 backlog 증가/interactive starvation 또는 승인된 p95/SLO/RTO/RPO 미달 FAIL. 기존 G1 단독 수치를 혼합 결과로 대체하지 않음. 실측 및 목표 합의 없으면 BLOCKED | workload quota/queue/모델 unload/reload, 제공 자원 분리/증설, 원격 transport 검토; Infra/Core/UI |
| F6-EXTENSION | 성장 전후 동일 held-out 비교 및 이전 오류/철회, 지속 대화 wrong-resume 및 late event, 독립 승인 static app 생성/저장/재실행·변경/rollback, 공통 Dynamic Plugin 실제 승인/버전/복구, 관리 비용/사람 시간 | 확정 UI/기능 기존 Gate 전체, 제안 범위는 채택 시 G-CONV/G-APP 추가; 허위 성장·잘못된 대상·무승인 앱·Core code 변경 없이 실행 불가·검증 실패는 해당 Gate FAIL, 순 업무 시간 절감 기준 미달은 사업성 재검토 | 기억 정책/독립 검증/격리 Host·승인·scope 또는 운영 비용 개선; 팀장/업무/보안 |

F1~F4 실패 상태에서는 본격 확장 UI/자가개발 등 해당 의존 범위의 착수를 승인하지 않는 것을 권고한다. F3은 실질 실행 전에, F5는 실제 혼합 사용을 제공하기 전에, F6은 해당 신규 기능 활성화 전에 적용. 기본 UI·인프라 probe 및 지식 PoC와 독립 작업은 승인된 선행 조건 아래 검토 가능. 특정 runtime/method 실패가 모든 제품 목표의 영구 불가능을 뜻하지 않는다. 대안을 별도 채택·재검증하고 기준을 몰래 바꾸지 않는다.

## 추가 승인해야 할 업무 SLO와 자원 예산

- 대화: 사용자에게 실제 응답이 도달하는 TTFT p95와 전체 응답 시간(고정 입력/출력 길이), 단일/5인 혼합 각각. 후보 의제: 짧은 텍스트 질의 300 output tokens 전제 warm 단독 TTFT 기존 5초, 혼합 TTFT p95 15초/전체 p95 45초 목표는 토론용이며 달성 보장 아님. 접수 ACK/대기열 표시와 실제 토큰을 분리. 5인 정상 사용의 현실적인 도착률·burst·응답길이·작업 비율을 팀장과 합의한다.
- Agent: 허용 step·token/time·retry/error budget, 실제 완료 시간·사람 개입 횟수/분, 독립 결과 정확성. 작은 계산과 보고서/개발에 동일 timeout 강제 금지. 작업 취소와 완료/외부 UNKNOWN 분리.
- 지식·성장: 데이터 규모 및 질의 유형/부서별 커버리지, 검색 지연, 권한 철회·최신화·backup index 재생성, 사람 review backlog/회귀.
- Sandbox/원격 화면: cached image create/start/ready, lease/queue wait, 실제 stream FPS/input RTT/CPU/대역폭, task resource limits, orphan 회수. VM boot/작업 완료 분리.
- 서비스 가용성: 실제 통신 장애·PC 재부팅·GPU hang/저장소 손실의 허용 중단, 목표 RTO/RPO 및 백업 위치/복구 책임자. 단일 PC 자동 failover 보장 금지.
- 운영자: 실제 초기 설치·관리·검토·업데이트 및 월별 업무 시간, 사람 기준 대비 순 절약 시간/중요 업무 오류. 실측으로 비용/혜택을 판단.

## 예시 시험 기록 양식
| ID | 입력/범위/환경 | 기준(승인 ref) | 측정·실제 증거 | RESULT | 원인/다음 결정 |
|---|---|---|---|---|---|
| F1-MODEL | 미기록 | 미확정 | 미실행 | NOT_RUN | 승인 및 환경 확보 |

RESULT는 PASS/FAIL/BLOCKED/NOT_RUN. 계획 승인 후 실제 PoC를 수행할 때 독립 fixture/재현 스크립트/test report/p95·오류 분포를 별도 경로에 제출한다. 변경한 구성은 동일 baseline+held-out에서 재검증. 합의된 요구의 일부를 통과했다고 전체 성공으로 판정하지 않는다.

[위험 검토](CRITICAL_FEASIBILITY_REVIEW.md) · [전체 인수](DEFINITION_OF_DONE.md) · [기존 검증](VALIDATION.md).
