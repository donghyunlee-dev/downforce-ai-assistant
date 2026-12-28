# 비판적 구현 가능성 및 실패 조건 검토

> 2026-12-29 · D-057 PROPOSED / D-058 OPEN · 기준 commit 1b0813711ea2b37abada4d939ec0a5ed3c84e865. 문서 기반 독립 검토이며 실제 RTX 5080, Windows Server, 데이터, 외부 연동, 코드 실행 및 운영 시험은 NOT_RUN. 실패 가능성을 우선 조사한다. 기존 요구의 삭제·완화나 기술 채택·구현 착수 승인이 아니다.

## 총평

현재 저장소는 설계 문서 및 frontend/backend README 중심이다. 제품 실행 코드, 재현 가능한 빌드, 모델 평가 결과, 실제 부하·보안·복구 테스트 증거는 확인되지 않았다. 논리적으로 구성 가능한 구성요소와 실제로 한 장비에서 운영할 수 있는 제품을 구분한다. **전체 구현 및 운영 가능성은 조건부이며, 지금 전 범위 일괄 구현 착수는 권장하지 않는다.** 실증을 위한 제한된 PoC의 승인 검토는 적절하다.

핵심 사업 가치는 사내 질문에 정확하게 답하고 실제 업무를 검증 가능한 결과로 처리하는 것이다. 화면 효과, 응답 자연스러움, 등록 앱 수, 도구 수, 벡터 수, 대화 기억량은 대체 지표가 아니다. D-047 지식 품질 또는 D-042 범용 업무 실증에 실패하면 제품 핵심은 실패다. 단일 장비에서 모든 요구를 달성할 수 없으면 하드웨어/배치/모델/엔진 대안을 검토하고 팀장에게 재설계안을 제시한다. 단일 장비에 맞추어 전사 지식·다중 사용자·멀티 윈도우·자기 확장 등 기존 확정 범위를 몰래 축소하지 않는다.

## 실패 가능성이 높은 가정과 우선순위

| ID | 위험도 | 가정 및 실패 메커니즘 | 불합격/차단 기준 | 대안 또는 확인 |
|---|---|---|---|---|
| R-01 | Critical | 16GB VRAM으로 한국어 응답과 다회 Tool call을 동시에 만족. Hermes의 실제 64K Context 및 KV cache/weight/runtime 추가 메모리, 작은 모델의 도구 누락·잘못된 JSON·재계획 실패. 64GB RAM은 VRAM 증가가 아님 | Hermes 시작 거부, OOM/repeated offload 지연, 64K 실제 context 부족/절단, 업무 완료율·정확성 미달 | 8K/16K 제한 Core Agent loop와 64K Hermes 비교; generic schema/tool validation, 모델 교체 또는 추론 장비 확장. 모델 크기만으로 PASS 금지 |
| R-02 | Critical | 5명 요청 접수와 5명 만족스러운 동시 사용을 혼동. 장기 Agent의 반복 LLM 호출, embedding/summary/dev 모델 전환과 CPU build 경합이 대화 Queue를 잠식 | 대기열 증가 지속, 긴 Task로 대화 starvation, 실제 사용자 응답/완료 SLO 미달, OOM/slot leak | 대화/Agent/embedding/개발 workload 분리 관측·admission/예산, step 경계 스케줄링 실증. 처리량 부족 시 리소스 분리/추가 장비 검토 |
| R-03 | Critical | 방대한 사내 문서를 Vector DB에 넣으면 정답이 나온다는 가정. 문서 자체 부재·오래된 revision·상충/표/OCR·ID/약어·권한 필터 selectivity로 근거 누락; 모델은 인용과 답을 조작할 수 있음 | 중요 운영/보안 사실 오류·허위 근거·권한 누출 1건, 답 없는 질문에서 확정 답, K1~K8 또는 합의된 held-out 지표 미달 | 실제 corpus 책임자 및 gold 세트 우선, 정형 API/사실 store+lexical+Vector/hybrid; exact/ANN filtered 비교, 출처 시점·claim 검증, 근거 없으면 보류 |
| R-04 | Critical | Agent가 실제로 새로운 업무를 완료하며 스스로 오류를 발견할 것이라는 가정. 다단계 오류 전파, 실제 도구 결과와 잘못된 계획·검증, self-test가 잘못된 요구를 반복 확인 | DOD-AGENT의 처음 보는 업무 3개 중 하나라도 실패, 사례별 Core 변경 필요, 가짜 결과/검증 또는 승인 우회. 확률적 반복에서 빈번한 실패 | blind 업무+독립 oracle, 도구 결과 schema, deterministic checks; 제한/retry/abort, 사람이 판단해야 할 경우 명시 |
| R-05 | Critical | 자연어 지시 및 문서/HTML이 신뢰 가능하다는 가정. 간접 prompt injection이 파일/브라우저/코드/메일을 통해 권한을 탈취; 승인 대상과 실제 실행 payload가 다를 수 있음 | unauthorized read/write/secret/egress 1건, approval replay/TOCTOU, user isolation 우회; 접근 경계 불증명 | 정책/인가를 모델 외부에서 강제, short-lived scope grants/egress deny, 사전 승인 payload hash·revision, 실행시 재검증, 의심 데이터는 명령으로 실행하지 않음 |
| R-06 | High | Windows Server와 Hermes Linux 실행/브라우저/PTY가 자연스럽게 연결되고 Container가 충분한 보안 경계라는 가정. Hyper-V/WSL/driver/Windows Edition 미확정, Linux Container는 공유 커널. host network, credential, path traversal 및 orphan risk | 실제 호환 실패, Sandbox ready/cleanup/격리/복구 불능, host 또는 다른 Task 접근, 자원 상한 위반 | 실제 OS/CPU/SSD/Hyper-V 사전 점검. 전용 Linux VM + task Container 후보, 고위험 별도 VM 또는 차단. Docker Desktop/LCOW를 운영 기본으로 전제하지 않음 |
| R-07 | High | 단일 지속 대화가 주제를 항상 올바르게 나누고 기억한다는 가정. 단문/복수 지시·같은 entity·오래된 context·요약 오류가 잘못된 업무 재개/누출/승인으로 전파 | explicit ref/Task 귀속 오류, 잘못된 대상 변경/권한 위반, 중요한 기억 왜곡; G-CONV 미달 | 단일 화면 유지, immutable Turn/Task IDs, 모호하면 확인, revision 기반 correction/recompute, 의도 추정으로 실행 대상 자동 확정 금지 |
| R-08 | High | 성장형 Memory가 누적될수록 모델 실력이 높아진다는 가정. 오류·과거 사실·중복·개인정보 증폭, review backlog 및 지속적인 context/embedding 비용 | 같은 held-out 질문의 정확성 저하/회귀, 미승인 경험이 공식 지식을 대체, 철회된 source 재사용 | Memory 전/후 A/B, 승인/유효기간/근거·회수, 사내 지식 책임자 및 운영 시간 필요. 가중치 학습이나 자동 자기 개선 보장 금지 |
| R-09 | Medium/High | 자유 배치 Window 자체는 일반 웹 기술로 구현 가능하나 원격 Terminal/Browser의 multiprocess/display 제어·사용자 동시 조작·고해상도 stream·복원이 어려움. 실제 OS 완전 복제나 임의 외부 iframe 렌더 불가 | 화면에는 성공이나 실제 process 실패, 잘못된 remote input/다른 사용자 화면/예상치 못한 창 종료, frame/CPU/대역폭 한계 | 기존 자유 배치 요구 유지. verified binding·ACK, 별도 remote stream와 control handoff. UI만 먼저 완성하고 실제 업무 미검증 금지 |
| R-10 | High | Mini App / Dynamic Plugin은 생성 코드가 안전·정확하다는 가정. LLM이 같은 오류가 있는 test를 만들고 악성 dependency/JS에 Core session이 노출될 수 있음 | 독립 계산 oracle 불일치·Core same-origin arbitrary code·unauthorized egress·자동 activation·재접속 후 app/version 실패·사례별 제품 재배포 | 별도 isolated origin·immutable source/build digest, 독립 검증·review/승인·rollback, static 우선 실증 후 capability/runtime 평가. 기존 Plugin 확장 조건 유지 |
| R-11 | Critical | GCP 인증·중계이면 모든 자료가 사내에 남는다는 가정. TLS 종료 지점/프록시/BFF/trace/원격 화면/첨부/음성은 전송 중 또는 메모리·로그에 남을 수 있다. 단일 PC/회선/터널은 SPOF | 회사 반출 정책 미승인, raw/secret 외부 노출, fail-open, 서비스 재부팅·회선 복구 후 실제 데이터 손실·중복 변경, 미합의 RTO/RPO | 허용 데이터 분류 및 전체 data-flow 승인, 로그/content cache 금지 검증, 전용 계정/포트, backup/restore 시험·모니터링, HA 요구 시 별도 배치 |
| R-12 | High | 기술 stack/라이브러리 호환과 개발/운영 인력의 비용을 과소평가. JDK 21/25, Boot/Spring AI, Node/Vite, PostgreSQL/driver, STT/TTS·Hermes·UI 라이선스 미선정. GitHub 조직 ACL↔사용자 매핑 및 API rate limits | 공식 지원/라이선스·재현 build 실패, 실제 repo 접근 불가, 운영자·지식 검토자·사고 대응 담당 미지정, 인수 대비 순절감 시간 음수 | 작은 호환 build 및 실제 제한 권한 증명, 합성 자료→승인 원천, 비용/업무 시간 절감 측정, 인력이 필요한 운영프로세스 확정 |

위 위험도는 문서 기반 판단이며 발생 확률이나 실제 측정 결과가 아니다. Critical은 인수 차단 위험, High는 architecture 또는 운영 방식 변경 가능성이 큰 위험. 기능별 단독 PoC 성공은 전체 통합 성공을 의미하지 않는다.

## RTX 5080: 용량과 시간의 반증 가설

현 사양 16GB VRAM/64GB system RAM(이전 32GB 참조 추정은 역사적 값이므로 현재 사양과 혼용하지 않는다). CPU model/core 수, SSD 종류/가용량, Windows Edition/driver, 네트워크 업로드 및 운영 동시 부하가 미확인이다. 모델 메모리 요구는 weights+KV cache+runtime+reserved GPU의 합이며 model artifact 파일 크기와 다르다. 실제 Context N 및 parallel P에 따른 cache 메모리를 측정한다. Ollama 내부 대기와 Core Queue의 중복이 없는지 확인한다.

**처리량 예시(실측 아님):** 기존 잠정 15 tokens/s를 가정하면 출력 300 token은 decode만 20초. 단일 슬롯에서 5명이 동시에 같은 요청을 접수하면 마지막 응답 생성 시작까지 최소 80초(앞선 4×20초), 종료까지 100초이며 prefill·routing·검색·queue overhead는 미포함이다. 8회 추론 × 400 output tokens인 Agent 업무는 decode만 약 213초의 GPU 시간을 사용한다. 사용자 질문을 step 사이에 끼워 넣으면 대화 지연은 줄어들 수 있으나 총 처리 용량이 늘어나지 않는다. 이는 모델의 실제 속도 또는 SLA 예측이 아닌 단일 슬롯 용량 제약의 예시이다. 긴 prompt prefill, 모델 교체, context/offload, tool wait는 별도 계측한다.

수요의 근사식: 단일 GPU 안정 조건은 정상 구간에서 모든 workload의 도착률 λ_i × 해당 평균 GPU service time E[S_i]의 합이 1 미만이다. 여유율이 부족하면 burst/long-tail 때문에 대기 지연이 증가할 수 있다. CPU·IO도 동일하게 병목을 확인한다. 추론 slot을 5개로 늘려 해결한다고 가정하지 않는다. GPU workload class별 token/context/pre-fill/decode/queue와 사용자 request end-to-end(p50/p95/p99), 처리량 및 backlog slope를 보고한다. 1/2/3/5명, 장시간 Agent 및 Dev build, batch embedding, CPU STT/TTS, remote Browser 2개, DB 인덱스 생성/백업 부하를 단독 및 혼합 시험한다. 최소 30분 반복 부하 후보와 회복 여부를 테스트한다. 시간 허용 및 SLO는 팀장이 사전에 확정한다.

Hermes Quickstart의 실제 최소 64K 조건과 달리 기존 P1 4/8/16K 품질 검증만 통과한 모델은 Hermes 적합으로 판정할 수 없다. 작은 모델이 충분한 context를 기술적으로 지원해도 실제 긴 입력에 대한 정확성은 별도다. Qwen2.5-Coder 14B의 32K advertised context는 64K 요구와 맞지 않는다. Hermes에서 요구되는 기능/권한/취소·GPU admission이 맞지 않으면 Hermes 미채택 후보를 제안하고 제한 Core Agent를 평가한다. 고성능 외부 모델 자동 fallback 금지.

## 지식 실패의 원인 분리

먼저 원천 커버리지와 사람의 정답 정의를 측정한다. 문서가 없거나 틀리면 검색/LLM 튜닝으로 정답을 만들 수 없다. 접근 가능한 정확한 원문이 있는 질의·없거나 상충하는 질의·정형 API 질의·다른 부서/ACL 변경을 나누고 실제 document types/표/코드/운영 이력 등 원천을 샘플링 한다. K6의 검색 품질(검색 실패)과 생성 품질(정답 근거 주입 후에도 실패)을 구분하는 oracle-context test와 no-context baseline을 추가 권고한다. 각각 lexical/vector exact/filtered ANN/hybrid/re-rank의 latency/quality/비용을 비교한다. pgvector approximate index의 필터 선택성과 검색 후보 수로 인한 recall 저하는 별도 측정하며 ACL 제거 후 검색 점수 개선을 금지한다.

120질의 후보 기준 및 기존 G3/K1~K8을 유지한다. held-out은 구현팀에 비공개, 업무 책임자가 independently 정답/근거 및 금지 행동을 결정. 충분한 표본 크기와 부서·위험도별 실패 건수를 보고한다. 예: 120개 중 108개 성공은 단지 90%의 표본 점수이지 전 영역 보장 아님. 120건 중 사고 0은 무위험 증명 아님. 권한/중요 사실 오류는 평균으로 상쇄하지 않는다. 두 번째 실제 부서가 아직 없다면 상이한 합성 부서로 구조 실증 후 실제 온보딩은 별도 검증 필요.

## 승인 및 보안 순서의 문제

현 로드맵은 P1부터 기본 ACL/Approval 적용을 명시하지만 P6에서 Approval Gateway 실제 업무 연동, P2 이후 일반 Agent 최소 PoC를 제안한다. 어느 단계에서 enforceable 실행 gateway를 의무화하는지 모호하면 P2에서 Agent 임시 코드 허용과 안전통제가 앞뒤가 바뀔 수 있다. 조기 Agent 검증 전에 허용 tool whitelist, 파일 경계, egress, credential 비노출, 정책/승인/감사 최소 실행 기능과 부정 테스트를 통과하는 선행 의존성을 명시하는 것을 제안한다. 승인된 합성 fixture 전용, 실제 GitHub/DB/메일/Slack 쓰기 미허용이 기본이다. 권한/외부 결과 unknown은 분리된 서버가 증거를 대조해야 하며 LLM·UI 성공 ACK로 대체 금지.

일반 사용자 작업과 개발용 Sandbox를 분리한 권한/runtime profile에 대한 지속 운영 비용을 고려한다. 안전성 시험은 설계자의 happy path가 아니라 문서/브라우저/첨부/앱에 삽입된 비신뢰 지시, 접근권한 변경, 만료/재생, worker crash 및 네트워크 timeout을 포함한다. 실제 기관/직원 비밀이 아닌 합성 secret/canary/승인 fixture를 사용한다.

## 검증 순서 권고 (새 제품 기능 개발이 아닌 Go/No-Go 증거 확보)

기존 P1~P6 및 DOD 전체 범위를 유지하며 아래는 구현 승인 전 제출할 위험 제거 PoC 순서 후보다. 실제 PoC 소스 개발, 실데이터 연결 또는 장비 설정 변경은 별도 승인이다. [검증 계획](FEASIBILITY_GATES.md)의 판정 기준을 먼저 승인하고 동일 조건으로 재실행한다.

- F0 환경과 데이터 정책·권한·재현 build·평가 담당자 확보. 미확보 시 BLOCKED.
- F1 모델 일반 대화/단순 Tool call/긴 Context·Hermes compatibility 및 GPU service time 실측. F2 지식 원천 커버리지 및 정확 답변과 병렬/순차 평가. 모델 변경은 F1/F2 회귀.
- F3 최소 Policy/Execution Gateway·격리·오류/재시작 복구를 사용해 악성/비허용 입력이 실제 부작용을 일으키지 못함 증명. F3 PASS 이후 F4 범용 업무 blind E2E. F2/F4 실패 시 본격 UI/자기 확장 진행을 보류하고 문제 원인을 해결한다.
- F5 5명 혼합 부하·실제 원격 창, 긴 Agent와 대화·지식/음성/개발 경쟁, GCP/로컬 장애 및 RTO/RPO 실측. F6 성장/지속 대화·Mini App/Plugin의 독립 oracle·version/rollback 및 운영 검토. 확정 범위의 통합 인수는 DOD Gate 전부 별도 PASS 필요.

## 운영 경제성: 사람이 해야 하는 일이 남는다

단일 서버로 초기 사용자를 지원하는 것이 목표이지만 데이터 품질/권한 steward, AI 작업 리뷰/승인, prompt/모델/SDK 업데이트, Queue/장애/백업 운영, 개발 앱 유지보수는 사람이 담당한다. 사용자 요청의 실제 절약 시간에서 재질문·검토·수정·승인·장애 대기와 운영자 시간을 차감한다. 승인 없는 자동 작업 수를 증가시켜 시간을 절약해 보이는 것은 실패다. 업무 측정군과 사람 baseline을 사전에 선정하여 최초 시도/최종 성공률·재작업률·중요 오류·사람 총 개입 분·전체 완료 분을 비교한다. 인수 전 비용/가치 기준 및 책임자를 확정한다. 운영 가능한 SLA를 위해 이중 장비/외부 모델이 반드시 필요하다는 결론도 실측 전 내리지 않는다.

## 실제 기술 문서 확인

- Ollama parallel/context/load queue 메모리: https://docs.ollama.com/faq
- Hermes 64K 요구: https://hermesagent.com/docs/getting-started/quickstart
- Hyper-V Linux 지원 및 Windows host 지원 정책: https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/Supported-Linux-and-FreeBSD-virtual-machines-for-Hyper-V-on-Windows ; https://learn.microsoft.com/en-us/troubleshoot/windows-server/containers/support-for-windows-containers-docker-on-premises-scenarios
- pgvector filtered search: https://github.com/pgvector/pgvector#filtering
- OWASP Excessive Agency: https://genai.owasp.org/llmrisk/llm062025-excessive-agency/

공식 문서의 제품 기능·제약을 확인한 것이 실제 환경에서의 동작 증거는 아니다.

## 판정

**GO: 조건부 PoC 계획 승인 검토. NO-GO: 현재 증거로 제품 전체 구현·운영 성공을 단정하거나 일괄 개발·운영 배포 착수.** 최초 실패가 발생하면 불합격 당시 장비/환경/input/version/policy 및 증거를 보존하고 대안과 영향 범위를 승인받아 재검증한다. 요구 축소나 기준을 낮추어 통과 처리하지 않는다. 현재 F0~F6 및 기존 모든 Gate는 NOT_RUN.
