# 성장 데이터 및 기억 관리

## 저장 영역과 신뢰
공식 업무 지식은 승인된 업무 GitHub 문서·코드가 정본이다. AI 경험은 재사용 가능한 문제, 상황, 해결책, 검증, 한계 및 근거를 저장한다. 원본 대화/작업 및 실행 이력은 감사 증거이며 기본 공유 검색 대상이 아니다. 세 영역의 ACL과 수명주기를 각각 관리한다. 모델 가중치 재학습 없이 retrieval 및 기억 관리로 성장한다.

| 기억 분류(후보) | 내용 | 보존·활용 |
|---|---|---|
| Semantic | 검증된 개념/기술 사실 | source revision, ACL, 공식 우선 |
| Episodic | 작업 경험·실패·결과 | 후보 검토, 원본 이력 링크 |
| Procedural | 업무 절차, 재현 가능한 Skill/Runbook | 테스트·승인·버전 |
| Organizational | 조직 역할, 업무 흐름, 규정 | 비공개 정본, 접근권한 상속 |
| Working | 현재 대화/작업 Context | user/session 격리, 만료 |
사용자에게 보여주는 대화/업무 문서는 한국어. 내부 성장 데이터는 영문 Markdown, JSON, 구조화 DB, 임베딩 등 모델 최적 표현을 허용하지만 근거, 상태, 검토자, 생성/검증 시각, 스키마 버전, ACL, 개인정보 제거를 유지한다.

## Memory Manager 후보
remember(후보 생성), recall(ACL 검색), revise(새 revision), forget(회수·삭제·tombstone), reflect(실패/성공 분석), consolidate(중복 후보 제시), promote(승인/공식 PR), verify(근거·권한 재확인). 원본을 무단 변경하거나 승격하지 않는다.
후보 → 검토 → 승인/반려 → 대체/회수. 공식 지식 충돌 시 근거 비교 후 검토자에게 전달한다. 작업 완료, 명시적 학습 요청, 반복 오류, 문서 부재에서 후보 생성; 아무 대화나 무조건 지식화하지 않는다. Hermes 작업 로그를 정제하여 경험/절차 후보로 저장하고 재현과 테스트를 첨부한다.
PostgreSQL 정본, D-047 의미 Vector 검색 필수 / Lucene 및 pgvector 우선 비교 후보, Redis는 임시 Working/Queue 후보이며 초기 필수 아님. Graph RAG/자동 Skill 생성은 품질 검증 후 후속 후보. 상세 스키마는 [데이터](../data/DATA_KNOWLEDGE.md).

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

## 범용 실행의 경험과 Skill
세션별 임시 스크립트, 도구와 실제 결과·실패를 검증 근거로 연결하며 그대로 공용 Skill/Memory에 자동 등록하지 않는다. 반복 가능하고 검증된 절차는 ACL·버전·테스트·승인에 따라 재사용 후보화한다. Hermes 내부 session history와 자동 학습/Skill은 제품 정본과 분리하고 cross-user recall 및 전역 쓰기를 금지/검증한다. [Runtime](../execution/AGENT_RUNTIME.md).

## 부서별 성장 지식
[전사 분류/Space](../data/KNOWLEDGE_TAXONOMY.md)와 [DB](../data/KNOWLEDGE_DATABASE.md)의 동일 권한·type·revision·evidence 모델에 공식 지식 및 승인된 경험을 연계한다. 원본 대화/실행 history를 그대로 조직 벡터 색인에 적재하지 않는다. 경험 승격의 scope/근거·검증 리뷰와 검색 품질 평가 [K7](../delivery/KNOWLEDGE_DELIVERY.md) 적용.

## 지속 대화 기억 — D-050 후보
[Conversation Context](CONVERSATION_CONTEXT.md)의 raw/segment/rolling summary·working context·personal/decision memory·검증 경험 구분 및 watermark/원문 provenance·retention/회수·token 예산을 적용한다. 사용자 개인 원문·요약 및 private recall index를 공용 지식 색인으로 자동 승격 금지. 개인 기억 자동화 정책·동의/제어는 미결, 기존 승인·K7 유지.
