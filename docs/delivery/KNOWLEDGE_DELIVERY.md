# 전사 지식 플랫폼 개발 작업 및 품질 인수

> D-047 필수 요구, D-048 작업 설계 후보, D-049 수치/기술 결정 OPEN. 모두 NOT_RUN. 구현 승인 전 개발 착수 금지. 기존 P1~P6 및 D-045 전체 인수 조건을 유지하며 지식 응답 품질 실패는 프로젝트 인수 차단이다.

## 작업 분해와 선행 의존성
| Work package | 단계 후보 | 작업/산출물 | Gate |
|---|---|---|---|
| K-CATALOG | P2 | 조직/부서/Space·공통 taxonomy·부서 profile registry·type schema/extension·mapping/alias·권한 관리 및 steward review; IT seed+두 번째 합성 부서 | K1/K2 |
| K-DATA | P2 | ERD 확정, 물리 DB 설계/DDL migration, FK/UNIQUE/CHECK/tenant isolation·RLS 검증, entity/fact/relation/revision·audit; 백업 계획 | K1/K2 |
| K-SOURCE | P2 | GitHub Connector·scope/ACL/원천 ID/수집 상태·정확 API Tool, snapshot/원문·접근 제어 | K2/K3 |
| K-INGEST | P3 | Pipeline 및 상태/lease/outbox, parser/type validation·분류/정제, Chunk profiles, flatten/표·코드 provenance, review/삭제/실패 격리 | K3/K4 |
| K-INDEX | P3 | 로컬 embedding 모델 평가·vector schema·index generation, lexical/identifier 색인·hybrid, exact/ANN 비교, ACL/권한 철회 및 rebuild | K4/K5 |
| K-RETRIEVAL | P3 | Query router·entity/time/정형/semantic/lexical·fusion/rerank·context expansion, 권한/최신성, citation·unanswerable 판정 및 재검색 | K5/K6 |
| K-EVALUATION | P2~P3 | 승인된 대표/비공개 gold 질의, 합성 cross-team/ACL 부정 테스트, 검색·답변 측정/품질 대시보드, 실제 질의 평가 | K6/K7 |
| K-MEMORY | P4 | experience candidate/approval·dedup·evidence revocation·Skill 연결, 검증된 지식 재사용/성장 측정 | K7 |
| K-OPERATIONS | P3~P4 | source/space 관리자 관제, 운영 restore/rebuild/index migration·quality regression, 신규 부서 온보딩 매뉴얼, 품질 개선 프로세스 | K8 |
| K-INTEGRATION | P3~P6 | 사용자 직접 답변과 Agent의 동일 Knowledge Port, UI 출처·상태 표시, 기존 Approval/Workspace/Help Desk 연동/E2E | K5~K8 |

K-CATALOG/DATA/SOURCE를 P1 인프라 뒤에 우선 검토하고 P3 Knowledge Gate를 본격 업무 실행/UI 확장의 필수 기반으로 삼는다. P2 후 G-AGENT 최소 PoC는 기존 순서를 유지하지만 실제 지식 기반 업무 품질의 완료·운영 의존 Gate는 G3과 K1~K8을 충족해야 한다. 기술 선정·정책·실데이터 사용은 별도 승인. 각 작업은 비즈니스 로직 테스트 선작성 후 구현, integration test는 실제 선택 PostgreSQL/검색 Adapter 및 test fixture에서 수행. 운영 Mock 금지.

## 인수 Gate와 검증 조건
| Gate | 실증 기준 |
|---|---|
| K1 Schema | tenant 복합 FK, unique, category primary/secondary, taxonomy cycle, source→revision→chunk→embedding lineage, model dimension, version/effective validity/DML migration 및 복구 테스트 |
| K2 Multi-dept / ACL | IT와 서로 다른 합성 부서의 카테고리/type/schema/source/search profile 설정. 새로운 부서·카테고리마다 Core code/DB schema 변경 0, 부서 공통 매핑 및 제한 공유 테스트, 비인가 raw/keyword/vector/metadata/hit/citation/cache/agent access 노출 0, revoke 후 즉시 fail closed |
| K3 Ingestion | IT 최소 인프라·장애·운영·API·코드·정책·DB문서 및 두 번째 부서 상이 유형의 실제 parsing/typed fields/locator, 신규/변경/삭제/rename/ACL·부분 실패 복구/멱등·secret 제외, 승인 전 검색 불가 |
| K4 Index | 실제 로컬 embedding 및 dense 검색, exact 기준과 ANN filtered recall, lexical consistency, 동일 문서/차원/digest 무결성, index profile/모델 교체 dual generation/rollback, 최신 revision publish 및 삭제/권한 철회 |
| K5 Query & Evidence | 구조화 수치 정확도, exact code, 의미 검색, 공통/교차 부서 질문·시간·다단계 질문, 혼합 검색·근거 연결, 비인가 누출/출처 없는 확정 사실 0 및 다양성, 분류 틀려도 적절 fallback; 동일 Knowledge API를 Agent도 사용 |
| K6 Answer Quality | gold 질의에 대한 독립 사람 검토, 답변 가능/불가 구분, factual correctness, citation/claim entailment, completeness, abstention, hallucination, outdated/conflicting evidence 및 중요 업무 위험 오류; G3 기준 포함 |
| K7 Learning | 경험 승인/철회/권한 상속 및 공식 지식 우선, 반복 질문 개선 수치와 독립 경계 유지; 새 대화에서 재사용 및 오래된 경험 차단 |
| K8 Operations | 실환경 index rebuild/backup restore 및 failure/restart/orphan 처리, 관측 지표, 검색/ingestion 동시 부하와 GPU/CPU/RAM/IO, 운영자 문서·분류 변경 및 두 번째 부서 확장 실증 |

## 평가 데이터와 측정
Gold 평가세트는 팀장/업무 지식 책임자 승인 아래 질문, user/role/allowed spaces, 기준 시각, expected intent/entity, authoritative source/revision/locator, expected facts/answer rubric, 금지 정보 및 expected abstention으로 구성한다. 별도 held-out 데이터로 튜닝 과적합 방지. 실제 업무 데이터와 답변 원본은 승인된 비공개 저장소에만 저장한다. 예시 최소 초기 후보 120질의(IT 80+두 번째 합성 부서 25+공통/교차 15), 권한 부정/회수/충돌 추가 30건 이상; 실제 규모와 각 유형 수는 운영 승인 후 확정. 모든 IT domain·유형 및 답 없는 질문, 여러 지식 공간, 최신/과거/변경·정확 ID·수치·동의어·다단계·분류 오류를 stratified coverage로 평가. 지표를 전체 평균으로 숨기지 않고 부서/domain/type/질의 유형/ACL 선택성별 분리 보고한다.

| Metric | 정의 / 초기 검토 목표 (미확정) |
|---|---|
| Retrieval Recall@5 | gold 근거 집합 중 top 5에서 찾은 비율; 기존 >=0.85 유지 및 개선 검토 |
| nDCG@10 / MRR | relevance grade와 첫 정답 rank 기반; 기준 엔진 대비 개선 여부 |
| Citation validity/entailment | 실제 현행/시점 적합 인가 원문의 locator 일치 및 claim을 지지하는 citation 비율; 기존 일치율 >=0.95, 목표 0.98 검토 |
| Grounded answer accuracy | 답변 가능한 질문 중 필수 사실·근거·조건이 정확한 답변 비율; 초기 >=0.90 검토, 중요한 보안/운영 사실 오류 0 요구 |
| Answerable coverage | 해당 승인 source로 답변 가능한 질문 중 실제 의미있는 답변 비율; >=0.90 검토, 무의미한 abstain은 실패 |
| Abstention correctness | 답변 불가/정보 부족/상충 질문에서 근거 없는 확정 없이 적절히 질문/보류한 비율; >=0.95 검토, 중요 미근거 단정 0 |
| Structured fact accuracy | 수치/현행 API 상태/시점/단위의 실제 원천 대조; 대표 정형 테스트 100% 목표 유지 |
| Authorization/freshness | 비인가 노출 0; revoke 즉시 fail closed, stale current 결과 0, index 반영지연 실측 및 합의 |
| Search performance | 기존 retrieval p95 <=1초 후보, 답변 end-to-end 및 TTFT 별도; queue wait, retrieval, rerank, 모델 시간 분리. 인덱싱 동시 부하 포함 |
| Knowledge growth | 반복 질문의 정확성·근거 coverage·재사용 성공 개선, 승인/회수 후 회귀 없음 |

수치는 목표 제안이며 실측/계약 SLA가 아니다. 실제 승인된 corpus/장비에서 baseline lexical vs vector exact/ANN vs hybrid+rerank를 같은 평가 세트로 비교한다. 질의 검색/모델 답변/사람 평가를 분리해 실패 원인(coverage 부족, parser, classification, ACL, retrieval, rank, context, generation, source stale)을 기록하고 보완한 후 동일 세트 + held-out으로 재검증한다. 정량 점수와 critical fail(권한 노출, 근거 조작, 중요 운영 사실 오류, 출처 없는 답)을 함께 평가하며 치명적 실패를 평균점수로 상쇄하지 않는다.

## 운영 인수 증거
요구 ID/도메인 → schema/migration/adapter/commit → test case/version → actual DB/query/index trace/evidence & metric → PASS/FAIL/BLOCKED/NOT_RUN → 팀장 승인. 실제 첫 적용 IT팀 corpus와 후속 합성 부서 onboarding 결과, db/schema 변경 없이 taxonomy/type/space 추가 증명, 보안 부정 테스트, gold 표본·점수·오류, 출처 provenance, recovery 및 자원 리포트를 제출. 승인된 수치를 미달하면 범위 축소나 키워드 검색으로 대체 완료하지 않고 재설계·재검증한다. 업무 실행 Gate PASS만으로 지식 품질 Gate를 우회하지 않는다.

## 실패 원인 분리 보강 (D-057 후보)
[반증 검토 R-03/F2](CRITICAL_FEASIBILITY_REVIEW.md)에서 실제 source coverage/책임자, 동일 gold 근거를 직접 주입하는 oracle-context 테스트 및 no-context/lexical/vector exact/filtered ANN/hybrid 비교를 제안한다. 원천 부재·retrieval miss·generation error를 분리하고 실제 부서별/위험도·ACL selection별 실패를 보고한다. 기존 K1~K8 및 목표치를 축소하지 않음.
