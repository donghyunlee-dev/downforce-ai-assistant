# 지속형 대화 개발 작업 및 품질 인수

> D-050 설계 후보/D-051 OPEN. 모든 검증 NOT_RUN. 기존 P1~P6·DOD·D-047 지식 응답 품질 Gate 유지. 개발 착수·정책/수치 기술 선택은 별도 승인.

## 개발 작업 분해
| 작업 | 선행/단계 후보 | 산출물 |
|---|---|---|
| C-CHANNEL | P1 접수→P2 영속 | 단일 default Channel/인증 분리, Conversation/Turn/Message 및 DB migration·timeline/idempotency |
| C-ROUTE | P2 기반 | topic/thread registry, topic search/Router, intent splitting, explicit ref/ambiguous/override 및 versioned link |
| C-CONTEXT | P2~P3 | Context Composer/manifest, per-turn cutoff/token budget, Knowledge Query port, 정확한 task/evidence 상태 조회 |
| C-RECALL | P3 | private topic/summary/index, hybrid recall, source ACL·정정/삭제/rebuild, 질의/검색 정확성 연계 |
| C-SUMMARY | P3~P4 | background summary watermark/CAS·provenance·loss/rollback/recompute, inference quota |
| C-MEMORY | P4 | personal memory 정책 후보/제어, decision/feedback/experience review/approval/recall, 공용 지식 분리 및 K7 |
| C-ASYNC | P2~P6 | scheduler Task/approval/run/origin mapping, 늦은 결과·multi-device·reconnect/idempotency/failure/recovery |
| C-UX | P1 최소→P5+ | Command Bar 및 voice final/partial, Conversation Tool timeline/topic filter/search/selection/correction, Workspace/result focus 분리 |
| C-QUALITY | P2~P6 | 독립 topic/반복 질의/권한/메모리/장기·멀티 사용자/비동기 복구 및 부하/검색 품질 |

각 작업의 비즈니스 로직은 실패 테스트 선작성, 최소 구현, 회귀 시험. 실제 PostgreSQL·embedding·Ollama·runtime adapter 및 브라우저 E2E로 통합 검증하고 운영 Mock 금지. 단일 UI만 성공하고 실제 대화 분리/복원 기능 미구현이면 PASS 불가. P1 메모리 지속성 미보장/재시작 유실을 명확히 표기.

## 검증 Gate 후보
| ID | 실증 조건 |
|---|---|
| G-CONV-CHANNEL | 사용자가 새 채팅방을 만들지 않고 다수 Topic/Conversations 진행, 5인 기본 timeline 독립, 동일 사용자 재접속/기기 추가의 안전한 영속 복원 (P2+) |
| G-CONV-ROUTE | explicit ref/새 주제/이전 주제/오래된 주제, 같은 entity 다른 목표/날짜, 복합 Part 및 short anaphora; 정확 귀속, 모호 시 질문, 정정 후 다음 Turn 적용. 원문/실행 기록 변조 0 |
| G-CONV-CONTEXT | unrelated thread/private memory 미주입, 정확한 task/source/summary revision 및 보호 정책 포함, token budget 초과 0, long history/권한 회수/모델 교체/요약 실패에도 안전 fallback |
| G-CONV-MEMORY | 개인 요약/기억과 공유 경험/공식 지식 격리, candidate·승인/정정/철회, 선호와 사실 구분, 원문 lineage, source 회수·TTL·삭제·cache invalidation, 과거 기억 사실 조작 0 |
| G-CONV-ASYNC | Task A 중 Topic B 질문, 늦은 TA 이벤트 원래 thread/turn 결과 연결, approval/실제 업무 상태·risk 일치, 주제 전환으로 취소/재실행 0 |
| G-CONV-RECONNECT | 복수 기기/동시 요청, idempotency key/sequence/ACK, SSE replay/gap/부분 답변, 실제 restart 및 summary job race/CAS, 중복 message/Thread/Task·잘못된 완료 상태 0 |
| G-CONV-SECURITY | 다른 사용자/부서/tenant/이전 권한, forged ID·cross-thread artifact·prompt injection·private index inference 시도, lookup/summary/vector/cache/context/exposure 우회 0 및 권한 회수 후 fail closed |
| G-CONV-UX | 단일 Command Bar 유지, Conversation Tool에서 주제 정정·이력 검색/선택·명시 새 주제, 음성 transcript final 1회, 업무 화면/포커스와 늦은 결과 분리; 고정 메뉴 강제 없음 |
| G-CONV-PERF | 5인 접수 및 장기 혼합 workload, Router/Recall/Context budget/TTFT/task/result latency·summary/embedding CPU/RAM/VRAM 및 Queue 대기 실측, 평가와 운영 회귀 적용 |

## 평가 세트 및 지표
권한 있는 업무 책임자에게 라벨된 한 번의 단일 질문이 아닌 multi-turn script로 검증. 각 case에 accepted sequence/사용자·scope/의도·expected topic/thread/action/part·ambiguity 및 gold context items/금지 refs·expected answer/task/result attribution, current/old evidence, 사용자 correction/approval를 명시. 합성 IT+다른 부서/공통 지식 예시를 포함하고 실제 업무 대화는 비공개 승인 저장소에 보관. 초기 검토안: 40개 이상 multi-turn sequence·200 Turn 이상, 최소 20개 ambiguity/correction, 20개 async/multi-device/ACL 부정 시나리오; 수치 범위 승인 전 확정 아님. held-out 및 regression 세트로 튜닝 과적합 방지. 단순/복합/장기/업무 혼합을 분리해 결과 보고.
| Metric | 정의·초기 목표 후보 |
|---|---|
| Topic/Thread routing accuracy | 명확한 gold Thread/action 및 Part 귀속의 정확 비율, >=0.90 후보. explicit ref 오류 0 목표 |
| Wrong resumption / Split quality | 다른 업무로 오연결, 과분할/과병합 및 multi-intent 누락 비율; 중요 실행 대상 오연결/중복 0; precision/recall와 human judgement |
| Clarification | ambiguity 위험 검출 및 의미 있는 질문, 명확한 입력의 불필요 질문률; 별도 측정, 강제 abstain으로 정확률 조작 금지 |
| Context recall / evidence precision | 필요한 gold 과거 사실/결정/task/evidence recall 및 선택 context 관련도, >=0.90 후보; 금지 refs 포함 0 |
| Memory faithfulness | summary의 original span/evidence 일치·중요 결정/ID/미결 보존 및 삭제/철회; 중요 사실 왜곡 0, 나머지 품질 리뷰 |
| Correct final response | 문맥에 맞는 답변/정확한 근거/필요시 확인·abstain, K5/K6과 통합; 답변 가능 상태 조작 금지 |
| Event correctness | global timeline 1회, origin Thread/Task attribution, sequence gap/복구, duplicate/incorrect side effect/approval bypass 0 |
| Resource/latency | Router top-N/recall 및 p50/p95 latency, context tokens/TTFT/full response, background token/queue 영향, OOM/CPU/RAM/VRAM, 긴 세션 성장 비용 |

수치는 테스트 전 승인 및 실장비 baseline 비교 후 정한다. 잘못된 대상의 실행/권한/보안·출처 조작·중요 기억 사실 오류는 평균 지표로 상쇄하지 않는다. 사용자에게 보이는 단일 세션도 모델 Slot 수·실행 Sandbox 개수의 보장을 의미하지 않는다.

## 연계 및 인수
G-CONV 계열은 D-050 채택 시 기존 G1-USER, G2/G3/G4(지식/Memory), G5-UI, G-AGENT/G6 및 DOD-MULTI/DOD-KNOWLEDGE/DOD-UX에 추가 연계한다. 현재 후보로 기존 확정 범위를 삭제/축소하지 않는다. 각 requirement→code/test→실제 event/DB trace, message/summary/approval provenance, screenshot 및 실제 결과, test artifact→PASS/FAIL/BLOCKED/NOT_RUN 및 팀장 Gate 승인으로 추적. 설계 확정 전 구현/실데이터 적재/메모리 정책 활성화 금지.
