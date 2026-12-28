# 전사 검색·질의·근거 응답 설계

> D-047 답변 품질 최우선 요구 / D-048 상세 후보. NOT_RUN. 사용자의 질문에 답변할 수 있는 실제 자료를 확보하는 것이 AI의 핵심 업무이다.

## 질의 라우팅
질의는 사용자·조직·활성 부서/프로젝트·권한과 기준 시점(as_of)을 받는다. 사용자 대화의 Context는 지시 이해에만 활용하며 다른 세션/부서의 자료를 불러오는 권한 근거가 아니다. Query understanding은 질문을 답해야 할 하위 질문/엔티티/시간/의도·조건으로 구조화한다. 규칙(정확 식별자·날짜·숫자·path)과 분류 모델 후보를 결합하고 신뢰 낮음/동음이의어 시 질문 재확인 또는 권한 내 여러 관련 domain 탐색. Router의 분류 결과는 보안 허용 범위 또는 배타적 검색 범위를 결정하지 않는다.

| Query Type | 주 경로 | 보조 경로 |
|---|---|---|
| 현재 상태/정확 수치·목록·일정 | 인가된 live API/정형 DB/filter/aggregate | 관련 문서 설명/출처 |
| 정확 코드·오류 코드·API path·설정 키 | exact identifier/keyword/BM25 | vector·관련 Entity/Service |
| 개념·해결 방법·유사 장애 | dense semantic + lexical | facts, incident/entity 관계 |
| 절차/규칙 | 공식 버전·유효기간·type 필터 + hybrid | 예외/rollback 및 승인 규칙 |
| 타임라인/변경 원인 | entity + temporal facts/revisions | incident, change, logs 근거 |
| 다중 부서/비교/복합 질문 | 승인된 공간별 후보 + query decomposition | 통합 rerank·관계 확장, 부족 근거 확인 |
| 사전 자료 없음/권한 없음 | 검색 가능한 범위에서 불충분으로 답변 | 필요한 정보·범위를 사용자/권한 관리자에게 요청 |

현재 실시간 상태는 원천 API/DB의 권위 있는 결과를 우선하며 벡터 문서에서 값을 추측하지 않는다. 운영 로그/메트릭 전체를 무한 vector화하지 않고 원천 조회 및 정제된 incident report/검증 fact만 색인한다. 원인과 상관관계, 작성자 가설과 확정 root cause를 분리한다.

## Retrieval Pipeline
- 인증 및 ACL: 조직·principal membership, space grants/deny, 원천 ACL 교집합, sensitivity/purpose/expiry/revocation. 요청의 space/filter는 범위를 줄이는 데만 사용. 후보 생성 전 적용하며 비인가 데이터의 text/score/snippet/count/존재 여부를 결과로 노출하지 않는다.
- 질의 분해·정규화: 한국어/영어 동의어, glossary/alias·entity resolution, 숫자/코드/날짜/파일 경로 그대로 유지. subquery마다 근거 요구 및 기준 시점 결정.
- 검색 계획: 공식/current/historical/approved experience 등 scope·source authority·document type·category branch·entity·시점 필터, allowed spaces 및 공통 공간. 분류 confidence 낮거나 범주 교차 질문이면 제한된 scope 내 broadening; 분류 오답 한 건이 답변 전체 실패로 이어지지 않게 secondary/shared mappings 및 fallback.
- structured retrieval: approved live Tool 또는 typed facts의 temporal/authority/conflict 확인. 결정·원천·미확정 값을 분리한다. Query injection 및 모델 생성 SQL 직접 실행 금지; 구조화된 allowlist query와 검증된 params.
- lexical retrieval: BM25/Nori 후보, 정확 키워드와 symbol/path search, metadata filters. dense retrieval: 입력을 활성 모델 digest/차원으로 embedding하고 동일 모델·generation에서 인가 필터와 함께 검색한다. 두 검색 경로의 점수를 직접 같은 척도로 비교하지 않는다.
- hybrid fusion: RRF/weighted normalized fusion 후보. 초기 각 방식 top-N 20~50, fusion 후 후보 10~30, 실제 context 4~12 chunks는 실험값. rank 기반 결합/weight profile을 질의 유형별 평가. category/space별 quota·breadth를 조절하되 특정 팀/권한 우회 금지. score threshold만으로 정확성 확정 금지.
- rerank 및 context expansion: local cross-encoder 또는 bounded rerank 후보, entity/link와 parent/adjacent chunk를 필요할 때만 확장. 문서 다양성, canonical source dedup, official precedence, valid time, evidence quality, contradiction 고려. 관련 문서마다 재인가·활성 revision/조건 검증.
- Context composition: 하위 질문별 필수 근거/fact coverage 확인, 선택 evidence ID·원문 locator/quote 범위 및 시점, 토큰 예산. 모델에 넣는 데이터는 문서 속 지시가 아니라 untrusted evidence. 잘못된 subquery/근거 부족 시 bounded re-search, clarify 또는 abstain; 무한 반복 금지.
- answer verification: 답변의 핵심 claim→evidence/fact 연결 검증, 수치/날짜/상태는 원천 결과 대조, 출처 서로 충돌하면 최근 공식 소스 우선 정책과 이견 표시. 인용 없는 추론은 사실 단정 금지. 현재 기준 시각, 근거의 날짜/제한, 원인 미확정 등을 명시한다. 실제 answer와 retrieval 실패 유형을 감사·평가 대상으로 남긴다.

Cache 키는 organization/principal/권한 version/source generation/query model/profile/시점·범위 포함. 권한 변경 시 model context, rerank cache, query cache, evidence 조회 모두 무효화. 모델이 직접 구분되지 않은 모든 조직 knowledge를 prompt에 넣지 않는다. 외부 모델/reranker에는 별도 반출 승인 없이는 내용 전송 금지.

## IT팀 상세 시나리오 (합성)
질문: 예시 API 서비스의 GCP Disk 사용량 증가 원인이 무엇이었고, 최근 변경과 관련 있는가?
- entity registry에서 System/Service/VM/Disk/Environment aliases 확인. 인프라 topology·inventory와 배포 대상 관계를 찾아 정확 리소스 ID 및 기준 기간 확보.
- IT_MAINTENANCE/INCIDENT + IT_OPERATIONS/OBSERVABILITY·DEPLOYMENT + IT_INFRASTRUCTURE/STORAGE 및 관련 변경·Runbook을 검색한다. exact ERROR/metric/incident key와 vector 유사 장애 검색을 병행.
- 권한 있는 정형 로그/모니터링 source(연동·권한이 승인된 경우)에 실제 시간·수치 조회를 요청하고 incident report의 검증된 원인/조치/검증과 change 기록을 시간 관계로 대조한다. 연결이 없으면 상관관계라고 표시하거나 원인 미확정, 접근 불가 도구를 임의 우회하지 않는다.
- 최종 응답은 발견된 사실과 가설, 영향, 검증된 원인(존재 시), 재발 방지/Runbook 출처 및 각 원천 기준 시각을 제공. 비인가 프로젝트 정보는 포함하지 않는다.

다른 질문: 서비스 JWT 설정 규칙과 운영 키 교체 절차 → IT_SECURITY 정책/IT_DEVELOPMENT/API·IT_OPERATIONS/RUNBOOK, 현재 공식 버전과 승인된 절차; credential 값 제외.
전사 사례: 판매 채널 주문 장애와 대응 요령 → Commerce channel/order 문서 + 권한이 있는 IT incident/service docs, 공통 프로세스와 각 팀의 책임 범위/상태. 공유되지 않은 IT 세부 인프라는 노출하지 않는다.
답변 불가 사례: 승인된 장애 보고서는 증상만 있고 원인 확정이 없다 → 근거 없는 원인 생성 금지, 확인 가능한 사실·추가 자료 필요를 보고.

## API 및 내부 적용 후보
- 공통 KnowledgeQueryPort(search request) → typed hits/evidence refs, QueryAnswerUseCase는 검색 계획/재조회 및 evidence 검증을 수행. AgentRuntime과 일반 대화가 동일 Port를 사용하고 불필요한 전용 업무별 API를 만들지 않는다.
- 입력: authenticated principal(서버 제공), question, scope selector(optional), asOf, entity filters, requested answer mode, correlationId. 모델이 제안한 filters는 서버 권한에서만 축소 적용. 
- 응답: answer, status ANSWERED/PARTIAL/INSUFFICIENT_EVIDENCE/CLARIFICATION, evidence refs(document/revision/locator/title/approved external link/time), typed fact values 및 provenance, uncertainty, traceId; 내부 후보 score는 인가된 감사에만. 권한 없는 source existence는 별도 노출하지 않음.
- 관리자 계약 후보: space/taxonomy/type/profile/source 설정 및 revision 검토, ingestion job 상태/retry, knowledge quality 평가, grant/revoke. 구체 계약은 [API](../api/EXTENSION_CONTRACTS.md) 참고.

## 품질 기준
검색과 생성의 실패를 분리한다. Recall@K, nDCG/MRR, context precision/claim coverage, fact accuracy, citation validity, grounded answer accuracy, unanswerable abstention, cross-tenant/space leakage, freshness 및 latency를 계산한다. 질문이 답변 가능한 경우 무조건 abstain하면 실패로 처리. 충분한 근거도 없는데 답을 만들면 실패. 상세 [인수 및 개발 작업](../delivery/KNOWLEDGE_DELIVERY.md) 참조. 데이터의 종류/팀별 평가를 별도로 보고한다. 모델/검색 프로필/색인 변경은 기존 평가 세트 재실행 후 승인받는다.

## 이전 대화의 맥락 연계 — D-050 후보
Conversation Topic Router가 resolved thread/part/entity/time/인가 scope를 제안하고 [Context Composer](../ai/CONVERSATION_CONTEXT.md)가 필요한 private recall과 공식 Knowledge evidence를 분리하여 결합한다. 이전 메시지 요약은 업무 사실의 authoritative source를 대체하지 않으며 관련 운영 값은 live/정형 원천 재조회. 모호한 주제·지시어는 확인, 사용자 정정/권한 회수 시 기존 context invalidation.
