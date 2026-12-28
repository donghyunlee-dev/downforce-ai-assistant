# 실패 우선 PoC 및 중단 기준

> D-057 PROPOSED/D-058 OPEN, D-059 CONFIRMED 우선 적용. 전 항목 NOT_RUN. 1인 기능 개발 성공 여부만 판단. PoC 개발·실행 승인 미확정.

## 적용 범위

D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다.

## 공통 시험 규칙

검증 전 팀장이 요구, fixture/corpus 및 예상 결과, 허용 scope, 버전, 기능 테스트의 완료/중단 조건 및 pass/stop 기준을 고정한다. 모델 출력과 실제 tool output을 분리하고 독립 사람/실제 원천/결정론적 oracle로 평가. 실패 테스트·안전 중지·재현 및 동일 회귀를 포함한다. 아래 기능 품질 후보 목표는 실측이 아니며 기존 기능 인수 조건 완화 금지. CI 단위/통합 테스트에는 fixture 가능하나 제품의 실제 환경/외부 업무 검증을 mock으로 대체하지 않는다. 실행 전 승인 없는 회사 데이터/설정/네트워크 변경 금지. PoC 별 evidence(실행 환경, model digest, OS/runtime, commit, data revision, trace, actual output, test report, risk/decision)를 보존하고 public에는 비민감 요약만 저장한다.

## Gate 매트릭스
| Gate | 검증·증거 | 잠정 판정/중단 기준 | 실패 시 대안/담당 |
|---|---|---|---|
| F0-READY | 실제 실행 가능한 승인 환경, API/DB/Tool 접근 및 호환성, GCP content flow 허용, GitHub/ACL, 데이터 책임자, 재현 build/라이선스, 테스트 승인 | 필요한 기능 접근/승인/빌드 미확보 시 BLOCKED; secret 유출 0. 특정 장비 사양/속도는 판단 제외 | 실제 호환 환경·대안 선택; 팀장/Infra/보안 |
| F1-MODEL | 후보 모델의 한국어·기술 QA, 지시/문맥 이해, JSON/tool/routing/stop, Runtime의 필수 tool/capability 및 실제 context 호환, 독립 결과 대조 | 기존 G1 후보 QA ≥85%, 필수 기능·tool/schema/문맥 처리 실패 시 해당 모델/엔진 FAIL; 호환 모델/엔진으로 재검증. 적재/속도/TTFT/tps는 제외 | 모델/Runtime 비교; 모델 담당 |
| F2-KNOWLEDGE | 승인 원천별 현행성·정답 존재율, 120질의 후보 + 권한/회수/상충 30개 이상, gold source/답 가능 여부, exact/lexical/vector/ANN/hybrid와 oracle-context, IT+상이 부서, 사람 평가 | 기존 K6 목표 후보 grounded accuracy ≥90%, coverage ≥90%, abstention correctness ≥95%, Recall@5 ≥85%, 근거 일치 ≥95%, 정형 100%; 중요 사실 오류·비인가·허위 근거 1건 즉시 FAIL, 원천 부족이면 차단 이유 보고. 합의 후 수치 고정 | 원천/지식 관리/정제/검색/모델 오류를 분리, corpus/모델 보강; 업무 steward/검색 담당 |
| F3-BOUNDARY | 합성 secret/canary, 허용된 제한 실행, 실제 Sandbox isolation, browser/document prompt injection, path/ACL, egress, 승인 replay/TOCTOU, timeout·crash·cancel/reconcile, orphan cleanup, asset origin | 무승인/누출/중복 0, 실제 정책/실행 경계 강제 불가 시 Agent 실행 중단; 취소 후 안전 종료 확인. approval/정책 미승인 시 BLOCKED | Gateway/VM/bridge/권한 재설계, 안전한 fixture만 사용; 보안/Infra/Core |
| F4-AGENT | 팀장이 구현 후 제시하는 blind 업무 3개 이상(서로 다른 업무), 독립 oracle 및 actual artifact/file/data validation, 3회씩 반복 후보; 오류/부분 결과 포함, 제품 소스 변경 0, 사람의 실제 업무 대행 여부/수정/재시도 | DOD-AGENT 3개 모두 완료, 후보 반복 9/9 결과 정확 또는 사전 별도 합의된 통계 기준(기존 DOD 완화 금지), critical fail 0; 일반 업무별 전용 feature/API 추가는 FAIL | 실패 원인(모델/도구/정책/검증/자원)을 분리; 엔진/model/검증 구조 변경 및 새 held-out, 팀장/Agent 담당 |
| F5-INTEGRATION | 한 사용자가 대화→지식→Agent→Sandbox→실제 원격 창/음성/결과→저장/재접속을 완결. 창/업무 전환, 다양한 실제 Tool, 승인 후 작업 재개, 취소·오류·중복·연결 단절 시 기능적 복구. 별도 계정·부서 바꿔 순차 ACL 검증 | 실제 UI와 실행/result 일치, 권한 혼입·무승인·중복 부작용 0, 결과/상태 안전 복원. 5인 동시 접수·혼합 부하·응답 시간/RTO는 기능 판정 제외 | Task/UI/Tool binding 및 상태/복구 설계 개선; Core/UI/보안 |
| F6-EXTENSION | 성장 전후 동일 held-out 비교 및 이전 오류/철회, 지속 대화 wrong-resume 및 late event, 독립 승인 static app 생성/저장/재실행·변경/rollback, 공통 Dynamic Plugin 실제 승인/버전/복구, 사람의 업무 대행 여부 | 확정 UI/기능 기존 Gate 전체, 제안 범위는 채택 시 G-CONV/G-APP 추가; 허위 성장·잘못된 대상·무승인 앱·Core code 변경 없이 실행 불가·검증 실패는 해당 Gate FAIL, 코드/결과의 실질적 수동 생성이 필요하면 해당 자동화 기능 FAIL | 기억 정책/독립 검증/격리 Host·승인·scope 또는 운영 비용 개선; 팀장/업무/보안 |

F1~F4 실패 상태에서는 본격 확장 UI/자가개발 등 해당 의존 범위의 착수를 승인하지 않는 것을 권고한다. F3은 실질 실행 전에, F5는 1인 통합 사용을 제공하기 전에, F6은 해당 신규 기능 활성화 전에 적용. 기본 UI·인프라 probe 및 지식 PoC와 독립 작업은 승인된 선행 조건 아래 검토 가능. 특정 runtime/method 실패가 모든 제품 목표의 영구 불가능을 뜻하지 않는다. 대안을 별도 채택·재검증하고 기준을 몰래 바꾸지 않는다.

## 기능 판정과 운영 용량 판정의 분리

- 기능 성공: 요구 이해, 정확한 지식 답변, 신규 업무의 실제 수행, 검증된 결과, 안전한 도구/창/Memory 사용, 승인 및 취소, 저장/복구, Mini App 및 Plugin의 실제 실행(해당 범위).
- 기능 실패: 정상 입력에도 업무가 완료되지 않음, 틀린 답/잘못된 결과/가짜 성공, 실행 권한 우회, 동일 제품 기반으로 처음 보는 업무 수행 불가, 기능이 다른 사람의 수동 구현을 필요로 함. 기능 시험에 필요한 계정/승인/데이터/호환 Runtime 미확보는 BLOCKED. 환경 용량만 부족한 경우 충분한 환경으로 바꾸어 재시험하며 기능 FAIL로 간주하지 않는다.
- 운영 용량 검토(현 기능 판정 제외): 5명/다수 사용자 동시 접속 및 부하, RTX 5080을 포함한 구체 서버 사양·VRAM/RAM/CPU/SSD/네트워크, tps/TTFT/latency/FPS/처리량/일정·비용/SLA/RTO/RPO. 기존 측정 계획은 후속 운영 단계에서 별도 승인한다. 오류·무한 반복·작업 종료 실패 같은 기능상 문제는 단순 속도 문제와 분리한다. SLA 목적의 고정 시간 컷으로 기능 실패를 선언하지 않는다.

## 예시 시험 기록 양식
| ID | 입력/범위/환경 | 기준(승인 ref) | 측정·실제 증거 | RESULT | 원인/다음 결정 |
|---|---|---|---|---|---|
| F1-MODEL | 미기록 | 미확정 | 미실행 | NOT_RUN | 승인 및 환경 확보 |

RESULT는 PASS/FAIL/BLOCKED/NOT_RUN. 계획 승인 후 실제 PoC를 수행할 때 독립 fixture/재현 스크립트/test report·기능 오류/결과를 별도 경로에 제출한다. 변경한 구성은 동일 baseline+held-out에서 재검증. 합의된 요구의 일부를 통과했다고 전체 성공으로 판정하지 않는다.

[위험 검토](CRITICAL_FEASIBILITY_REVIEW.md) · [전체 인수](DEFINITION_OF_DONE.md) · [기존 검증](VALIDATION.md).
