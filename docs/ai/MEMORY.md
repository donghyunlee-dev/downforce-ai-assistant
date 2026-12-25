# 성장형 AI 팀원의 장기 기억

## 목적과 확정 요구

신입 팀원처럼 초기에는 회사 고유 지식이 없어도 된다. 기본 LLM의 일반 지능과 고정된 팀원 정체성을 바탕으로 팀원의 교육, 문서, 수행 업무 및 피드백에서 사내 지식을 지속적으로 축적한다. 성장의 목적은 문서량 증가가 아니라 새로운 업무 상황에서 이전 지식과 경험을 빠르고 정확하게 활용하는 역량 향상이다.
- GitHub 업무 문서의 관리(읽기, 부족한 문서 초안 작성, 팀원 공유)는 AI가 수행하는 업무다. GitHub는 사람의 공식 업무 지식 정본이며 AI의 뇌 전체가 아니다.
- AI 자체의 기억 공간은 업무 GitHub와 분리된 사내 영속 DB다. LLM을 바꾸거나 서비스를 재시작해도 정체성, 검증된 지식, 경험, 절차를 유지한다.
- 의미 기반 벡터 검색과 RAG를 활용하여 필요한 기억만 모델의 제한된 Context에 주입한다. 벡터 그 자체는 사실이나 모델 가중치가 아니며 근거가 있는 텍스트/구조화된 기억과 함께 사용한다.
- 모델 가중치 재학습은 초기 범위가 아니다. 내부 기억은 모델 독립적으로 저장한다. 개인 기억과 팀 공유 기억은 ACL로 분리하며 검토 승인된 경험만 팀 검색에 반영한다.
- 한국어 업무 소통 및 문서, 영문 또는 기계 최적화 기억 정책은 [언어 정책](LANGUAGE_POLICY.md)을 따른다.

## 기억 분류 및 저장 후보

| 기억 종류 | 내용 | 저장·사용 후보 |
|---|---|---|
| Semantic | 검증된 사내 용어·서비스·기술 사실, 규칙 | PostgreSQL 구조화 내용 + pgvector |
| Episodic | 해결 사례, 시도와 실패 조건, 업무 결과, 피드백 | PostgreSQL + pgvector |
| Procedural | 재현 가능한 업무 절차, 테스트된 Runbook 및 Agent Skill | PostgreSQL + 버전 관리 Skill 저장소, 의미 검색 |
| Organizational | 조직·담당·역할·협업 규칙·의사결정 구조 | PostgreSQL 관계형 데이터; 실제 인가는 별도 정책 |
| Working | 현재 Context, 선택 대상, 작업 상태 | PostgreSQL 영속 Job/Session, 메모리 또는 Redis 캐시/TTL 후보 |

기존 공식 지식/AI 경험/원본 이력 세 영역을 폐기하지 않는다. 기억 유형은 이와 독립적인 논리 분류다. 문서 원본/Revision 및 이력은 근거이며 원본을 무조건 장기 기억으로 복사하지 않는다. 업무 결과 및 대화 원문은 기본 팀 검색에서 제외한다. 민감 정보/권한은 파생 기억에도 상속된다.

## 학습 파이프라인 (설계 후보)
입력(명시적 교육, 문서 변경, 완료된 업무·실수·실패·피드백) → 출처 식별 및 접근/민감도 검사 → Knowledge Extraction(사실·규칙·경험·절차 후보 추출, 원문과 분리) → Classification/Validation(정규화, 중복, 상충 및 정확성 확인) → 검토 요청 → 승인된 revision 확정 → Embedding/Index 활성 → Recall → 근거 검증 후 사용 → 피드백/Reflection/Consolidation.
팀장 교육도 인증된 작성자와 출처를 확인한다. 예: 가상의 팀장이 “서비스 배포는 사전 승인 필수”라고 교육하는 경우, 기억 후보는 `{"type":"SEMANTIC","subject":"deployment","facts":{"approval_required":true},"sourceType":"TEAM_LEADER","status":"CANDIDATE"}`처럼 추출할 수 있다. 실제 실행 규칙은 별도 정책 엔진에서 승인·관리한다. 출처가 불충분하면 AI는 질문하거나 모른다고 답한다.

## 기억 우선 검색과 근거 검증

- Document Embedding: 문서 chunk 단위, 자료 검색 및 인용용. Memory Embedding: 검토된 사실/경험/절차 단위, 개념 및 업무 지식 검색용. 둘은 별도 index/metadata와 수명주기를 유지한다.
- 요청 유형 및 사용자/팀/프로젝트 범위를 결정 → 필요한 정체성 및 작업 Context 구성 → 정형 사실은 실제 DB/API, 사내 지식은 ACL 내 활성 기억의 의미 검색 및 키워드 검색 → 적합한 소수 기억 선택 → 공식 원문/출처 revision 확인 또는 부족·충돌 시 문서 RAG → 토큰 예산 내 근거 제공 → 한국어 응답. 공식 지식이 상충하면 공식 정본 우선; 근거 확인 실패 시 단정하지 않는다.
- 기억 recall이 빨라져도 최신 정책·업무 상태·접근권한 검증을 생략하지 않는다. Top-K·chunk·필터·의미/키워드 점수 및 recency는 평가 대상이다.
- 일치 항목이 없을 경우 누락된 지식으로 취급하고 팀원에게 질문하거나 원문을 탐색한다. 승인된 기억은 사용 빈도가 아니라 근거·검토로 신뢰도를 평가한다.

## Memory Manager (설계 후보)

| 기능 | 계약 |
|---|---|
| Remember | 후보 저장, 출처/대상/ACL/해시 검사, 멱등 |
| Recall | 접근 가능한 활성 기억만 검색, 근거 포함 |
| Reinforce | 검증 근거/피드백 추가; 사용 빈도 ≠ 정확성 |
| Revise | 기존 원본 보존, 새 revision과 상충 관계 기록 |
| Forget | 보존 정책에 따라 철회/비활성/tombstone, index/캐시 무효화 |
| Reflect | 업무 종료 후 성공, 실패, 원인, 검증, 제한, 재발 방지 추출 |
| Consolidate | 중복·상충 후보 비교·압축, 정보 손실 검사 및 검토 |
| Promote | 검증된 경험을 절차/Skill 후보 또는 공식 문서 PR로 승격; 별도 승인 |
| Verify | 원천 revision·근거·상태·접근 범위 재검증 |

상태 후보: CANDIDATE → IN_REVIEW → APPROVED 또는 REJECTED → SUPERSEDED/REVOKED. 승인되지 않은 후보는 팀 검색에 자동 노출하지 않는다. 기억의 중요도, confidence, 최근 확인, 접근 통계는 ranking 보조 수단이며 권위는 출처와 승인 기준이다. 모델은 승인·삭제·권한을 임의 변경하지 못한다. 논리 데이터는 [데이터 설계](../data/DATA_KNOWLEDGE.md) 참조.

## Reflection, 성장 및 업무 능력 관리

업무 완료/실패 시 증상, 환경, 원인, 실패한 시도, 성공한 해결 방법, 검증·제약, 재발 방지, 팀원 피드백을 저장한다. 원시 로그 전체가 아니라 검토 가능한 요약과 원문 참조를 남긴다. 반복 검증된 경험을 절차/Skill 후보로 만들고 테스트·팀장 승인 후 Registry에 버전 고정한다. Hermes 기능 개발 결과도 같은 절차를 적용한다. 권한은 성장 점수로 자동 확대하지 않는다.

| 성장 단계(개념) | 확인 증거 |
|---|---|
| 입사 | 고정 Persona와 기본 정책, 사내 사실을 모름 |
| 교육 | 팀원 교육 및 근거 문서에서 승인된 기억 생성 |
| 실무 | 업무를 수행하고 이전 경험을 재사용 |
| 숙련 | 동일 문제가 반복될 때 근거/절차 활용, 팀 개입 감소 |
| 확장 | 부족한 기능을 제안하고 승인된 Skill/Plugin 획득 |
| 개선 | 성찰을 통해 오래된 기억·업무 개선점 발견 및 보고 |

업무 성공률, 사내 지식 정답률/근거 일치율, 이전 실수 재발률, 경험 재사용률, 팀원 개입 횟수, recall 지연/토큰 비용, 기억 정정 및 검토 대기량을 측정한다. 측정 분모·실패·미확인도 기록하며 수치 목표는 Gate 검토 후 확정한다. 주간 보고에 처리/이관/승인 업무, 성공·실패, 새 지식 및 출처, 재사용 사례, 충돌/검토 대기, 개선 제안을 한국어로 제공한다. 가짜 점수나 기억 수만으로 성장했다고 평가하지 않는다. 구체적인 평가/Regression Test 및 Skill 인증은 기존 [성장 평가](GROWTH_EVALUATION.md)의 후보를 재사용한다.

## 기술 후보 및 검증 우선순위

초기 PostgreSQL을 정본, pgvector를 장기 기억 의미 검색 후보로 우선 실험한다. 문서 검색은 기존 Lucene BM25/Nori 기준선과 의미 검색/Hybrid Search를 비교한다. 다국어 Embedding 후보 BGE-M3 및 기존 Qwen3-Embedding 0.6B, reranker 후보 BGE Reranker v2 M3를 동일 평가 세트에서 비교하고 한국어·영문 혼합/고유명사/지연/메모리 실측 후 결정한다. 벡터 DB 자체가 모델 학습을 수행하는 것이 아니다.
초기 별도 Qdrant/Neo4j/Elasticsearch/Kafka는 도입하지 않는다. Redis는 임시 캐시·작업 상태 필요성 확인 후 도입. Graph RAG, 고급 Memory Consolidation, 자동 Skill 후보는 후속; Fine-tuning/LoRA 및 Continual Learning은 별도 품질 및 자원·보안 검토 대상이며 초기에는 시행하지 않는다.
참고 후보(도입 확정 아님): [Letta](https://github.com/letta-ai/letta), [Mem0](https://github.com/mem0ai/mem0), [Graphiti](https://github.com/getzep/graphiti), [A-MEM](https://github.com/agiresearch/A-mem), [GraphRAG](https://github.com/microsoft/graphrag), [Generative Agents](https://arxiv.org/abs/2304.03442), [pgvector](https://github.com/pgvector/pgvector). 최신 호환성/라이선스/성능은 구현 전 검증한다.

## 접근 및 관리

팀장은 모든 내부 기억을 매번 읽을 필요가 없으나 요청 시 Memory Inspector/Trace/Correction/Rollback 및 승인된 범위의 한국어 성장 보고를 확인할 수 있어야 한다. 원본 보존과 실제 삭제는 회사 보존 정책을 따른다. 중요한 정책 변경은 별도 승인. 관리 API 후보는 [확장 계약](../api/EXTENSION_CONTRACTS.md), 단계별 수용 조건은 [확장 검증](../delivery/EXTENSION_TESTS.md) 참조.

## 실행 가능한 기능의 축적 (D-029, 제안)

Knowledge Memory(공식 업무 지식), Experience Memory(검증·승인된 문제해결 경험), Capability Registry(실제로 실행 가능한 승인된 Tool/Plugin)를 서로 연결하되 같은 저장소 또는 동일 신뢰 상태로 취급하지 않는다. Plugin의 source commit, 테스트, artifact digest, 버전, 사용법, 제한 사항, 실패·rollback 경험을 승인된 저장소에 기록하고 경험 후보 및 capability 참조를 연결한다. 동일 기능은 활성 버전을 권한에 따라 재사용하며 기억의 경험 승인이 Plugin 실행 승인이나 배포 승인을 대체하지 않는다. 모델 가중치 학습, 임의 Core 변경, 업무 원본의 Public 게시를 의미하지 않는다.

## 기억 범주의 추가 검토
기존 공식 지식/경험/원본 이력 경계 및 분류를 유지하면서 아래 유형을 논리적으로 구분한다. 별도 DB/테이블 하나씩을 강제하지 않는다.

| 추가 후보 | 의미 | 사용 원칙 |
|---|---|---|
| Identity | 이름/역할/소속/Persona/행동 원칙 | 사람이 승인한 버전만 사용; 서버 권한 원천 아님 |
| Feedback Memory | 팀장의 지적/수정/검토 및 반복 실수 | 대화를 무조건 규칙화하지 않고 재사용 가능한 후보로 정제·검증 |
| Decision Memory | 승인된 의사결정, 근거, 범위, 적용일·철회 | 결정/검토안/폐기 여부 구분, 관련 source revision 및 승인 참조 |

Semantic/Episodic/Procedural/Organizational/Working Memory와 결합한다. AI가 생성한 문서를 다시 인용했다고 독립 검증된 사실이 되는 것이 아니다. 출처와 테스트 증거를 확인하고 그 지식이 오래되었거나 반박되면 재검토/회수한다. 회사 공통 및 팀 기억은 해당 ACL의 사용자만 사용하며 개인 Working Memory와 원문은 공유하지 않는다. Vector DB에 모든 내용을 무분별하게 적재하지 않고 데이터 유형, 검증 상태, 출처, 보존·삭제를 기준으로 분리한다. 성장 평가와 업무 인증의 상세 후보는 [성장 평가](GROWTH_EVALUATION.md).
