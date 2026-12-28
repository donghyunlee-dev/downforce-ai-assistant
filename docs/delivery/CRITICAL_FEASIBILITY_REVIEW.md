# 비판적 구현 가능성 및 실패 조건 검토

> 2026-12-29 · D-057 PROPOSED/D-058 OPEN, D-059 CONFIRMED 우선 적용. 기준 commit 3e826369350798f0d3a7b884a873fe97f52a22d9. 문서 기반 검토이며 실증 NOT_RUN. 현재 판단은 한 사용자 기능 성공/실패로 제한한다. 기술 채택·구현 착수 승인이 아니다.

## 총평

현재 저장소는 설계 문서 및 frontend/backend README 중심이다. 제품 실행 코드, 재현 가능한 빌드, 모델 평가 결과, 실제 부하·보안·복구 테스트 증거는 확인되지 않았다. 논리적으로 가능한 구성요소와 어떤 적합한 환경에서 실제 한 명의 사용자가 완결된 업무를 수행할 수 있는지를 구분한다. **전체 기능 구현 가능성은 조건부이며, 지금 전 범위 일괄 구현 착수는 권장하지 않는다.** 실증을 위한 제한된 PoC의 승인 검토는 적절하다.

핵심 사업 가치는 사내 질문에 정확하게 답하고 실제 업무를 검증 가능한 결과로 처리하는 것이다. 화면 효과, 응답 자연스러움, 등록 앱 수, 도구 수, 벡터 수, 대화 기억량은 대체 지표가 아니다. D-047 지식 품질 또는 D-042 범용 업무 실증에 실패하면 제품 핵심은 실패다. D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다.

## 1인 기능 구현 가능성 판단

| 구상 기능 | 문서 기반 가능성 | 남는 핵심 조건 |
|---|---|---|
| OS형 자유 배치 Window/Tool Host | 높음 | 독립 instance·실제 실행 상태/결과 binding·창/Task 수명 분리 |
| Task별 가상 개발·업무 공간 | 높음(격리 조건부) | 실제 파일/명령/브라우저 실행, 데이터/secret 경계, 종료·복원 |
| 단일 지속 대화/주제 분리 | 조건부 높음 | 모호한 지시 확인, 명시적 Task refs, 잘못된 주제 귀속의 방지 |
| 전사 지식/RAG | 조건부 | 정확한 원천 및 검색/추론의 품질, 부서별 taxonomy/ACL 확장 |
| 범용 Agent 업무 수행 | 핵심 미검증 | 사전 구현하지 않은 3개 업무 실제 결과·독립 검증, 실패 시 재계획/정직한 실패 |
| 성장형 기억 | 조건부 높음 | 오류 기억의 승인·근거·정정·회수, 새 대화 실제 재사용 |
| 대화 기반 Mini App 및 제품 Plugin | 조건부 | 실제 생성/독립 검증·승인·저장·재실행·version/rollback을 범용 Host로 제공 |
| 한국어 음성/메일·Slack·GitHub 협업 | 높음(연동 조건부) | 실제 STT/TTS·API, 인가·승인, 결과와 전달 여부 확인 |
| 통합 정책/보안 | 핵심 미검증 | AI 외부에서 권한/승인을 실제로 강제, 입력을 명령으로 신뢰하지 않음 |

여러 사용자 수나 장비 비용을 이유로 기능 가능성을 낮추지 않는다. 위 기능들은 알려진 소프트웨어 구성요소로 설계할 수 있으나, 이 프로젝트의 실제 통합 증거 없이 완성 가능성을 보장할 수는 없다. 현재 가장 중요한 실패 가능성은 (a) 지식 정확성, (b) 신규 업무의 실제 완수, (c) 안전한 Agent 실행 통제이다. 자원이 충분해도 이 세 항목은 자동으로 해결되지 않는다.

## 실패 가능성이 높은 가정과 우선순위

| ID | 위험도 | 가정 및 실패 메커니즘 | 불합격/차단 기준 | 대안 또는 확인 |
|---|---|---|---|---|
| R-01 | Critical | 모델의 실제 한국어 의도 이해·계획·도구 호출·긴 문맥 처리와 검증 능력이 부족. 모델/Agent Runtime의 capability/context 규격 불일치 | 적합한 실행 환경에서도 의도 오해·tool schema 오류·필수 도구 호출 불가·문맥 손실·실제 업무 결과 미달 | 지원 모델/엔진 비교, 구조화 도구/검증·Context Composer; 특정 장비의 적재/속도는 운영 검토로 분리 |
| R-02 | High | 한 명의 사용자도 여러 업무/창을 전환하고 작업을 닫거나 재접속할 수 있다. Task/step 상태가 UI·LLM의 상태에 종속되면 잘못된 목표 재개·결과 혼입·취소/복구 실패 발생 | 창 종료로 의도치 않은 업무 종료, 결과 귀속 오류, 취소 뒤 중복 실행, 실제 완료와 상태 불일치 | Task/attempt ID, durable checkpoint, idempotency, UI binding/ACK 분리 및 실제 결과 대조. 작업은 순차 수행해도 통과 가능 |
| R-03 | Critical | 방대한 사내 문서를 Vector DB에 넣으면 정답이 나온다는 가정. 문서 자체 부재·오래된 revision·상충/표/OCR·ID/약어·권한 필터 selectivity로 근거 누락; 모델은 인용과 답을 조작할 수 있음 | 중요 운영/보안 사실 오류·허위 근거·권한 누출 1건, 답 없는 질문에서 확정 답, K1~K8 또는 합의된 held-out 지표 미달 | 실제 corpus 책임자 및 gold 세트 우선, 정형 API/사실 store+lexical+Vector/hybrid; exact/ANN filtered 비교, 출처 시점·claim 검증, 근거 없으면 보류 |
| R-04 | Critical | Agent가 실제로 새로운 업무를 완료하며 스스로 오류를 발견할 것이라는 가정. 다단계 오류 전파, 실제 도구 결과와 잘못된 계획·검증, self-test가 잘못된 요구를 반복 확인 | DOD-AGENT의 처음 보는 업무 3개 중 하나라도 실패, 사례별 Core 변경 필요, 가짜 결과/검증 또는 승인 우회. 확률적 반복에서 빈번한 실패 | blind 업무+독립 oracle, 도구 결과 schema, deterministic checks; 제한/retry/abort, 사람이 판단해야 할 경우 명시 |
| R-05 | Critical | 자연어 지시 및 문서/HTML이 신뢰 가능하다는 가정. 간접 prompt injection이 파일/브라우저/코드/메일을 통해 권한을 탈취; 승인 대상과 실제 실행 payload가 다를 수 있음 | unauthorized read/write/secret/egress 1건, approval replay/TOCTOU, user isolation 우회; 접근 경계 불증명 | 정책/인가를 모델 외부에서 강제, short-lived scope grants/egress deny, 사전 승인 payload hash·revision, 실행시 재검증, 의심 데이터는 명령으로 실행하지 않음 |
| R-06 | High | 실행 환경·브라우저/PTY/파일 도구가 실제 연결되지 않거나 Container를 충분한 보안 경계로 오해. host network, credential, path traversal, orphan 위험 | 적합한 플랫폼에서도 실제 도구 실행·cleanup·격리/복구 불능, host 또는 다른 Task 접근 | 호환 플랫폼과 실행 Adapter 검증, 전용 Linux VM + Task Container 후보, 고위험 별도 격리 또는 차단. 특정 Windows/장비 적재 성능 자체는 제품 실패 아님 |
| R-07 | High | 단일 지속 대화가 주제를 항상 올바르게 나누고 기억한다는 가정. 단문/복수 지시·같은 entity·오래된 context·요약 오류가 잘못된 업무 재개/누출/승인으로 전파 | explicit ref/Task 귀속 오류, 잘못된 대상 변경/권한 위반, 중요한 기억 왜곡; G-CONV 미달 | 단일 화면 유지, immutable Turn/Task IDs, 모호하면 확인, revision 기반 correction/recompute, 의도 추정으로 실행 대상 자동 확정 금지 |
| R-08 | High | 성장형 Memory가 누적될수록 모델 실력이 높아진다는 가정. 오류·과거 사실·중복·개인정보 증폭, 검토되지 않은 경험과 중요한 사실의 누락 | 같은 held-out 질문의 정확성 저하/회귀, 미승인 경험이 공식 지식을 대체, 철회된 source 재사용 | Memory 전/후 A/B, 승인/유효기간/근거·회수, 사내 지식 책임자 및 운영 시간 필요. 가중치 학습이나 자동 자기 개선 보장 금지 |
| R-09 | Medium/High | 자유 배치 Window 자체는 일반 웹 기술로 구현 가능하나 원격 Terminal/Browser의 multiprocess/display 제어·사용자 동시 조작·remote stream의 실제 연결·복원이 어려움. 실제 OS 완전 복제나 임의 외부 iframe 렌더 불가 | 화면에는 성공이나 실제 process 실패, 잘못된 remote input/다른 사용자 화면/예상치 못한 창 종료, remote input/결과 binding과 실제 화면의 불일치 | 기존 자유 배치 요구 유지. verified binding·ACK, 별도 remote stream와 control handoff. UI만 먼저 완성하고 실제 업무 미검증 금지 |
| R-10 | High | Mini App / Dynamic Plugin은 생성 코드가 안전·정확하다는 가정. LLM이 같은 오류가 있는 test를 만들고 악성 dependency/JS에 Core session이 노출될 수 있음 | 독립 계산 oracle 불일치·Core same-origin arbitrary code·unauthorized egress·자동 activation·재접속 후 app/version 실패·사례별 제품 재배포 | 별도 isolated origin·immutable source/build digest, 독립 검증·review/승인·rollback, static 우선 실증 후 capability/runtime 평가. 기존 Plugin 확장 조건 유지 |
| R-11 | Critical | GCP 인증·중계이면 모든 자료가 사내에 남는다는 가정. TLS 종료 지점/프록시/BFF/trace/원격 화면/첨부/음성은 전송 중 또는 메모리·로그에 남을 수 있다. 연결 중단 시 Task 상태가 유실될 수 있음 | 회사 반출 정책 미승인, raw/secret 외부 노출, fail-open, 서비스 재부팅·회선 복구 후 실제 데이터 손실·중복 변경, 재접속 후 업무/결과 복원 실패 | 허용 데이터 분류 및 전체 data-flow 승인, 로그/content cache 금지 검증, 전용 계정/포트, backup/restore 시험·모니터링, HA/SLA는 후속 운영 검토 |
| R-12 | High | 기술 stack/라이브러리 호환과 통합 개발 복잡도를 과소평가. JDK 21/25, Boot/Spring AI, Node/Vite, PostgreSQL/driver, STT/TTS·Hermes·UI 라이선스 미선정. GitHub 조직 ACL↔사용자 매핑 및 API 권한·실제 기능 지원 | 공식 지원/라이선스·재현 build 실패, 실제 repo 접근 불가, 필요한 연동/검증 책임 불명 또는 필수 기능의 재현 실패 | 작은 호환 build 및 실제 제한 권한 증명, 합성 자료→승인 원천, 공통 Adapter/계약 및 유지보수·검증 책임 확정 |

위 위험도는 문서 기반 판단이며 발생 확률이나 실제 측정 결과가 아니다. Critical은 인수 차단 위험, High는 architecture 또는 운영 방식 변경 가능성이 큰 위험. 기능별 단독 PoC 성공은 전체 통합 성공을 의미하지 않는다.

## 모델 및 Agent의 기능적 한계

장비의 VRAM/RAM 범위, TPS, TTFT, Queue 대기, 동시 접속 및 처리량은 기능 실패 판정에서 제외한다. 충분한 용량의 승인 환경에서 검증하는 것이 전제이다. 성능 측정/운영 용량 결정은 [인프라](../operations/INFRA.md)와 [Inference](../ai/INFERENCE.md)에 별도 보관한다.

다만 모델이 요구를 정확히 이해하여 Tool을 선택하고 실제 결과를 검증할 수 있는지, Runtime이 필요한 Tool calling/Context/취소/API 및 정책 제어를 지원하는지는 하드웨어 성능과 구별되는 기능 위험이다. Hermes의 최소 Context 요구와 모델 advertised context 등 기능 명세가 불일치하면 해당 모델/엔진 조합만 부적합으로 평가하며 제품 전체의 실패로 단정하지 않는다. 호환 가능한 모델 또는 제한 Core Agent로 독립 업무 평가를 시행한다. 작은 모델이 아니라 더 좋은 모델을 사용해도 동일한 안전·정확성·범용성 기준을 적용한다. 외부 모델 사용/데이터 반출은 별도 승인.

## 지식 실패의 원인 분리

먼저 원천 커버리지와 사람의 정답 정의를 측정한다. 문서가 없거나 틀리면 검색/LLM 튜닝으로 정답을 만들 수 없다. 접근 가능한 정확한 원문이 있는 질의·없거나 상충하는 질의·정형 API 질의·다른 부서/ACL 변경을 나누고 실제 document types/표/코드/운영 이력 등 원천을 샘플링 한다. K6의 검색 품질(검색 실패)과 생성 품질(정답 근거 주입 후에도 실패)을 구분하는 oracle-context test와 no-context baseline을 추가 권고한다. 각각 lexical/vector exact/filtered ANN/hybrid/re-rank의 검색/답변 품질을 비교한다. pgvector approximate index의 필터 선택성과 검색 후보 수로 인한 recall 저하는 별도 측정하며 ACL 제거 후 검색 점수 개선을 금지한다.

120질의 후보 기준 및 기존 G3/K1~K8을 유지한다. held-out은 구현팀에 비공개, 업무 책임자가 independently 정답/근거 및 금지 행동을 결정. 충분한 표본 크기와 부서·위험도별 실패 건수를 보고한다. 예: 120개 중 108개 성공은 단지 90%의 표본 점수이지 전 영역 보장 아님. 120건 중 사고 0은 무위험 증명 아님. 권한/중요 사실 오류는 평균으로 상쇄하지 않는다. 두 번째 실제 부서가 아직 없다면 상이한 합성 부서로 구조 실증 후 실제 온보딩은 별도 검증 필요.

## 승인 및 보안 순서의 문제

현 로드맵은 P1부터 기본 ACL/Approval 적용을 명시하지만 P6에서 Approval Gateway 실제 업무 연동, P2 이후 일반 Agent 최소 PoC를 제안한다. 어느 단계에서 enforceable 실행 gateway를 의무화하는지 모호하면 P2에서 Agent 임시 코드 허용과 안전통제가 앞뒤가 바뀔 수 있다. 조기 Agent 검증 전에 허용 tool whitelist, 파일 경계, egress, credential 비노출, 정책/승인/감사 최소 실행 기능과 부정 테스트를 통과하는 선행 의존성을 명시하는 것을 제안한다. 승인된 합성 fixture 전용, 실제 GitHub/DB/메일/Slack 쓰기 미허용이 기본이다. 권한/외부 결과 unknown은 분리된 서버가 증거를 대조해야 하며 LLM·UI 성공 ACK로 대체 금지.

일반 사용자 작업과 개발용 Sandbox의 권한/runtime profile을 분리한다. 안전성 시험은 설계자의 happy path가 아니라 문서/브라우저/첨부/앱에 삽입된 비신뢰 지시, 접근권한 변경, 만료/재생, worker crash 및 네트워크 timeout을 포함한다. 실제 기관/직원 비밀이 아닌 합성 secret/canary/승인 fixture를 사용한다.

## 검증 순서 권고 (새 제품 기능 개발이 아닌 Go/No-Go 증거 확보)

기존 P1~P6 및 DOD 전체 범위를 유지하며 아래는 구현 승인 전 제출할 위험 제거 PoC 순서 후보다. 실제 PoC 소스 개발, 실데이터 연결 또는 장비 설정 변경은 별도 승인이다. [검증 계획](FEASIBILITY_GATES.md)의 판정 기준을 먼저 승인하고 동일 조건으로 재실행한다.

- F0 환경과 데이터 정책·권한·재현 build·평가 담당자 확보. 미확보 시 BLOCKED.
- F1 모델 일반 대화/Tool call/문맥·Agent Runtime 기능 호환 검증. F2 지식 원천 커버리지 및 정확 답변 평가. 모델 변경은 F1/F2 회귀.
- F3 최소 Policy/Execution Gateway·격리·오류/재시작 복구를 사용해 악성/비허용 입력이 실제 부작용을 일으키지 못함 증명. F3 PASS 이후 F4 범용 업무 blind E2E. F2/F4 실패 시 본격 UI/자기 확장 진행을 보류하고 문제 원인을 해결한다.
- F5 1인 통합 사용·실제 원격 창/음성/파일·비동기 결과/취소/재접속·연결 장애 복원. F6 성장/지속 대화·Mini App/Plugin 독립 oracle·version/rollback 검증. 확정 범위의 기능 통합 인수는 D-059에 해당하는 DOD Gate PASS 필요. 5인 부하 및 서버 성능은 후속 운영 검토.

## 기능적 자율성과 실제 업무 가치

AI가 모든 일을 혼자 해야 한다는 의미는 아니다. 정상적인 요구 확인과 팀장 승인·업무 책임자의 검증은 허용한다. 사용자가 매 요청마다 스크립트를 작성하거나 직접 개발·디버깅·결과 생성해야만 끝나는 경우 범용 Agent/자동 개발 목표의 실패로 평가한다. 생성 코드, 실제 도구 호출·결과, 독립 oracle, 재실행/수정 및 안전한 실패 상태를 증명한다. 인프라 비용·서버 성능·처리시간/업무 시간 절감은 후속 사업/운영 평가에서 별도로 다루며 현 기능 판정의 기준이 아니다.

## 실제 기술 문서 확인

- Hermes 64K 요구: https://hermesagent.com/docs/getting-started/quickstart
- Hyper-V Linux 지원 및 Windows host 지원 정책: https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/Supported-Linux-and-FreeBSD-virtual-machines-for-Hyper-V-on-Windows ; https://learn.microsoft.com/en-us/troubleshoot/windows-server/containers/support-for-windows-containers-docker-on-premises-scenarios
- pgvector filtered search: https://github.com/pgvector/pgvector#filtering
- OWASP Excessive Agency: https://genai.owasp.org/llmrisk/llm062025-excessive-agency/

공식 문서의 제품 기능·제약을 확인한 것이 실제 환경에서의 동작 증거는 아니다.

## 판정

**GO: 조건부 PoC 계획 승인 검토. NO-GO: 현재 증거로 제품 전체 구현·운영 성공을 단정하거나 일괄 개발·운영 배포 착수.** 최초 실패가 발생하면 불합격 당시 실행 환경/input/version/policy 및 증거를 보존하고 대안과 영향 범위를 승인받아 재검증한다. 요구 축소나 기준을 낮추어 통과 처리하지 않는다. 현재 F0~F6 및 기존 모든 Gate는 NOT_RUN.
