# 전사 지식 DB 상세 설계

> D-048 설계 후보 · DB 엔진/버전/DDL/Index 수치 확정 전 · NOT_RUN. 논리명은 기존 DATA_KNOWLEDGE와 연속된다. 아래는 구현 담당자용 논리·물리 설계 기준이며 실행 가능한 migration 승인/검증 결과가 아니다.

## 설계 방법과 저장 영역
개념 모델 → 논리 ERD(3NF 기본) → 물리 PostgreSQL/Vector Index 후보 → Migration/실제 쿼리 검증으로 진행한다. 엔티티 단일 사실의 정본, 복수 관계 연결 테이블, referential integrity, immutable revision, 정형 필드와 확장 속성 분리, 검색용 의도적 비정규화는 파생 projection으로 관리한다. 각 row에 tenant scope를 강제하고 교차 tenant FK를 불가능하게 한다. Department/Tenant/Space를 category와 분리한다. 부서별 DDL/schema/table 복제 금지. 물리 DB 분리는 데이터 민감도·법적 요구·규모 격리 필요에 따른 별도 승인 선택이며 taxonomy 및 권한 계약은 동일하다.

| 영역 | 저장 대상 | 정본/파생 |
|---|---|---|
| Catalog / ACL | 조직, 부서, 공간, 사용자·그룹 권한, taxonomy, document type/schema/profile | 관리 정본 |
| Source / Content | 원천 ID, raw snapshot 및 hash, 문서 revision, parsed sections, structured attributes | 원천 정본 참조 및 immutable snapshot |
| Facts / Relations | canonical entity, typed fact, 관계·근거·시점 | 검증된 사실/파생 주장 구분 |
| Search Projection | Chunk, embedding, lexical index, active generation | 파생·재구축 |
| Lifecycle / Feedback | 수집 Job, outbox, review, 경험 revision, 검색 trace, 평가 | 업무 및 감사 정본 |

[편집 가능한 물리 후보 ERD](../architecture/KNOWLEDGE_ERD.drawio). 초기 PostgreSQL 단일 DB 기반, DB schema는 기능 경계(예: catalog/knowledge/retrieval/audit) 후보이며 DB schema가 권한 자체를 대체하지 않는다.

## 논리 엔티티 명세
아래 모든 tenant-bound 엔티티는 organization_id NOT NULL; FK는 (organization_id, id) 참조; PK는 해당 복합 키 또는 전역 UUID PK + 별도 UNIQUE(organization_id,id) 후보. 신규 ID는 안정 UUID, UTC timestamptz, version 및 created_by/at, 필요한 modified_by/at. business key는 tenant/space 내 유일; 삭제는 참조·감사/보유 정책과 연계한다. FK/NOT NULL/UNIQUE/CHECK 및 transaction으로 검증하고 JSONB만으로 참조 무결성을 포기하지 않는다.

| Entity | 핵심 컬럼/제약 및 관계 |
|---|---|
| organization | id, code UNIQUE, display_name, state, policy_ref |
| department | organization_id, id, parent_id self FK, code UNIQUE per org, state; tree cycle 금지 |
| user_account, membership, group, group_member | 기존 principal/role 및 복수 부서/그룹, valid_from/to, state; membership 복합 키·유효 기간 중복 검증 |
| knowledge_space | id, owner_department_id nullable for company, code UNIQUE(org,code), scope_kind, sensitivity, steward group, state, retention_policy_id; 소유자와 공유 권한 분리 |
| space_grant / resource_grant | principal kind(ref user/group/role), space_id 또는 명시 resource_id, action, allow/deny, valid_from/to, revoked_at, policy_version, approval_ref; principal 무결성은 정규화된 principal registry 또는 typed FK 사용 |
| taxonomy | id, owner_space_id (공통 포함), code, language, status, active_version_id |
| taxonomy_version / taxonomy_node / taxonomy_node_revision | version, stable node ID, parent PK, code, name, description, sort, status; UNIQUE(taxonomy_id,code); 버전별 parent가 동일 taxonomy인지 검증, cycle 금지 |
| taxonomy_alias / taxonomy_mapping / taxonomy_closure | alias locale, canonical node, mapping relation (equivalent/broader/related), owner approval, active version; closure ancestor/descendant/depth, 자기 depth=0; 트리 변경 transaction에 재생성 |
| document_type / document_type_version | type code/namespace/parent type, schema JSON version, invariants, parser_profile_id, chunk_profile_id, search_profile_id, effective / status, 승인; 공통 schema 확장 및 버전 검증 |
| profile / profile_version | kind PARSER/CHUNK/EMBED/SEARCH, namespace, config schema/hash, version, approved state; actual model digest는 별도 embedding_model |
| source_connector / source_scope | connector kind/config_ref (secret 값 금지), endpoint 참조, approved source/container/project scope, ingestion profile, authority class, owner space, ACL sync status, last_verified_at; credential 별도 안전 저장 |
| source | id, scope_id, source_kind, stable_external_id, canonical_locator, repo_id/path, active, owner_space_id; UNIQUE(scope_id,external_id), rename 시 ID 유지 가능한 원천 ID 우선 |
| source_revision | id, source_id, source_revision_key, raw_storage_ref/body, hash, observed_at, effective timestamps if available, status; UNIQUE(source_id,revision_key), immutable payload |
| document | id, source_id 또는 provenance ref, stable_document_key, owner_space_id, kind(OFFICIAL/EXPERIENCE/RAW_HISTORY), sensitivity, lifecycle, active_revision_id; UNIQUE(source_id,stable_document_key), source와 space 일치 및 active revision 소속 검증 |
| document_revision | id, document_id, source_revision_id, type_version_id, title, language, normalized_storage_ref/body_hash, parsed_attributes JSONB, authority, review_state, valid_from/to, recorded_at, supersedes_id, created_at, publication_id; UNIQUE(document_id,revision_no); published revision immutable, supersession 이력 |
| document_category | document_revision_id, taxonomy_node_id 및 version, assignment_kind primary/secondary, confidence, assigned_by, classifier_profile, review_state; UNIQUE(revision,category); partial UNIQUE primary per revision |
| document_tag | revision_id, normalized_tag, display_tag; unique per revision; security filter 아님 |
| document_entity | revision_id, entity_id, relation role, evidence locator; N:M |
| entity_type / entity / entity_alias | namespace/type schema version, owner_space_id, type_id, canonical_key, label, state, source_ref; UNIQUE(space,type,canonical_key); alias/source scoped, ambiguous entities review |
| entity_relation | from_entity_id/to_entity_id, relation_type, validity, proof_ref, review_state, owner_space; 같은 tenant FK, endpoint와 근거 접근권한 교집합, domain/range 검증; DAG/순환 조건은 관계 type별 |
| fact_definition | entity_type_id, predicate code, datatype, unit family, multiplicity, source precedence, conflict rule, sensitivity, schema/version |
| knowledge_fact | entity_id, predicate_id, owner_space_id, typed value (text/decimal/bool/time/entity-ref 중 하나) 또는 validated structured value, unit code, valid_from/to, recorded_at, superseded_at, status, source_revision_id, locator, certainty; 값 하나 CHECK, 시간 CHECK, single-valued interval 충돌 검토; fresh authority 우선 |
| document_section / knowledge_chunk | revision_id, section hierarchical path/parent, ordinal, text, locator/page/line span, section heading path, token_count, parser/chunk_profile version, hash, chunk_kind, neighbor refs; UNIQUE(revision,profile,ordinal), 부모 revision 동일성 검증 |
| embedding_model | id, provider, immutable model digest, tokenizer version, dimension, normalization, metric, license status, enabled; vector space 모델별 분리 |
| embedding | chunk_id, model_id, profile_version_id, generation_id, vector, content_hash, created_at, state; UNIQUE(chunk,model,profile,generation); dimension/metric/model 일치; 동일 모델·공간만 거리 비교 |
| index_generation / index_projection | model/profile generation id, state BUILDING/READY/ACTIVE/RETIRED, watermark, manifests, expected/actual counts/hash, active_pointer; projection refs org, space, doc, rev, chunk, category, entity, ACL version, lifecycle, timestamps; 정본과 일치 검증 |
| index_outbox / ingestion_job / ingestion_event | scope, source/revision, job_type, dedup key, state, attempt, lease/fencing, cursor, retry, errors; transactional outbox & idempotent consumer |
| review / knowledge_issue / experience / experience_revision / experience_evidence | 검토 대상 typed ID, action, approver, scope, decision, effective, evidence refs, status, conflict/expiry; 기존 경험 schema 계약 및 접근 범위 유지 |
| retrieval_run / retrieval_hit / evidence | request/run ID, principal scope/policy version, search profile/model/generation, query kind, candidate/rank metadata, selected evidence source/revision/locator/hash; 민감 원문 로그 제한 |
| evaluation_case / evaluation_run / evaluation_result | versioned test dataset, scoped principal, gold evidence/fact, expected answer/abstention, measured metrics, model/index/prompt versions, reviewer, pass/fail |

기존 source/source_revision/knowledge_chunk/embedding 명칭을 유지하며 기존 단순 논리 테이블을 확장한다. project_scope/resource_grant와 통합하고 동일 권한 모델을 복제하지 않는다. 공식 경험의 검색 가능 여부는 승인 상태·근거 revision·유효성·ACL을 모두 검증한다.

## 핵심 관계 및 temporal model
Organization 1:N Department/Space; Dept 1:N optional owned Space; Space N:M Principal via grant; Taxonomy 1:N Node with versions/closure; Source 1:N SourceRevision, Source 1:N Document, Document 1:N DocumentRevision, Revision N:M Category/Entity, Revision 1:N Section/Chunk, Chunk 1:N Embedding(Model/Profile/Generation), Entity N:M Entity via Relation, Entity 1:N Fact, Fact/Relation → Evidence, Experience N:M Evidence. 문서 한 revision에 하나의 primary category, multi secondary. 문서 active_revision_id 및 출처 snapshot FK의 동일 source 소속을 강제한다.

시간 축: 원천 관측 recorded_at/observed_at, 업무 실제 유효 valid_from/to, 적용 revision publish 시각을 별도로 보관한다. 특정 기간 이력/현재 상태 검색을 혼동하지 않는다. 유효기간 unknown은 임의 유효기간 생성 금지. 동일 fact에 복수 source/시점/검증 상태를 보존하며 충돌 시 검토; 단일값 predicate는 승인된 선택값의 기간 중복 금지. 원천의 수정/권한 철회는 기존 evidence를 추적하고 현행 응답에서 무효화한다. 법령/보존 정책에 따른 물리 삭제는 snapshot/embedding/lexical/cache/backup 및 파생 경험의 회수 계획을 동반한다.

## 물리 설계 후보
- PostgreSQL relation은 B-tree(org,space,status,updated_at), 범위/조인 기준 (org,source_id), (org,document_id,revision), (org,revision_id,ordinal), (org,entity_id,predicate_id,valid_from), grants(principal,space,permission,expiry) 등 실제 Explain 기반 조정. category/alias/closure 양방향 인덱스. JSONB 확장 필드는 schema validation 후 자주 사용하는 필드 typed column 또는 expression/GiN index 후보. 불필요한 색인 제거.
- pgvector 우선 후보. embedding model별 dimension/metric을 고정하여 별도 물리 embedding table/partition 또는 선택된 model별 partial index로 운영한다. 모델 변경 시 혼합 거리 비교 금지. cosine/L2/IP는 embedding 모델 권장 및 normalize 검증 후 선택한다. 초기 정확 검색을 기준선으로 유지하고 HNSW/IVFFlat은 데이터 규모·recall/latency/build memory로 비교한다. HNSW 필터 조건이 선택적인 경우 적은 결과가 나올 수 있으므로 실제 설치 버전의 iterative scan/oversampling, partial index, partition, ACL 필터에 대한 exact fallback을 평가한다. 후처리 필터가 권한 경계를 대신하지 않는다.
- 조직/보안 경계는 명시 org/space 조건과 RLS 후보로 강제한다. 부서/카테고리 수가 늘어도 물리 partition을 자동 생성하지 않는다. 규모/tenant 분포/보관 주기 기반 후보(예: organization hash, 고립 대형 Space 전용 또는 ingestion event 시간 range)이며 PostgreSQL partition의 PK/UNIQUE에는 partition key 포함 요구를 반영한다. 서로 다른 보안 요건은 물리 분리+동일 검색 계약을 선택할 수 있다.
- Lexical index는 chunk_id/revision/generation/scope/ACL version을 포함하고 BM25/Nori 및 identifier exact match 평가. Lucene은 DB RLS를 직접 상속하지 않으므로 반드시 권한/활성 generation을 검색 서비스에서 후보 생성 시 제한하고 결과/모델 입력/출처 제공 전에 DB에서 다시 인가한다. 비인가 snippet/score/count/존재 여부 반환 금지.
- Spring AI VectorStore 기본 metadata 필터는 adapter 후보이며 관계형 ACL, composite FK, revision 또는 model dimension 분리를 보장하지 않는다. 필요 시 JdbcClient/SQL adapter로 제어하고 embedding API만 Spring AI 활용. ORM의 엔티티/DTO 분리. migration은 실제 선택 버전과 PostgreSQL 통합 테스트 후 적용한다.
- 모든 query와 transaction에서 authenticated principal 및 organization_id를 신뢰된 서버에서 전달하고 세션/connection pool context 누수 여부를 검증. RLS를 사용할 때 서비스 runtime role은 owner/superuser/BYPASSRLS 금지, 필요한 테이블 FORCE RLS 및 explicit policy; 정책 관리자/ingestion role 분리와 교차 권한 부정 테스트. RLS만으로 외부 인덱스/캐시/worker 또는 side channel을 해결하지 않는다.

## 구체 SQL 계약 후보 (설명용 subset)
다음은 logical key 및 dimension 분리의 예시로 최종 실행 스키마가 아니다. existing organization/knowledge_space/embedding_model 등의 사전 migration, 보안 정책, FK/역참조/review 상태 및 타입 제약은 위 표에 따라 완성한 뒤 테스트한다.
```sql
-- Document revision and chunk use tenant-composite keys, not folder paths.
CREATE TABLE knowledge.document (
  organization_id uuid NOT NULL,
  id uuid NOT NULL,
  owner_space_id uuid NOT NULL,
  source_id uuid NOT NULL,
  stable_key text NOT NULL,
  active_revision_id uuid,
  PRIMARY KEY (organization_id, id),
  UNIQUE (organization_id, source_id, stable_key),
  FOREIGN KEY (organization_id, owner_space_id)
    REFERENCES catalog.knowledge_space (organization_id, id),
  FOREIGN KEY (organization_id, source_id)
    REFERENCES knowledge.source (organization_id, id)
);
CREATE TABLE knowledge.document_revision (
  organization_id uuid NOT NULL,
  id uuid NOT NULL,
  document_id uuid NOT NULL,
  revision_no bigint NOT NULL,
  source_revision_id uuid NOT NULL,
  content_hash text NOT NULL,
  review_state text NOT NULL,
  recorded_at timestamptz NOT NULL,
  valid_from timestamptz,
  valid_to timestamptz,
  PRIMARY KEY (organization_id, id),
  UNIQUE (organization_id, document_id, revision_no),
  UNIQUE (organization_id, document_id, id),
  FOREIGN KEY (organization_id, document_id)
    REFERENCES knowledge.document (organization_id, id),
  FOREIGN KEY (organization_id, source_revision_id)
    REFERENCES knowledge.source_revision (organization_id, id),
  CHECK (valid_to IS NULL OR valid_from IS NULL OR valid_to > valid_from)
);
ALTER TABLE knowledge.document ADD CONSTRAINT fk_active_document_revision
  FOREIGN KEY (organization_id, id, active_revision_id)
  REFERENCES knowledge.document_revision (organization_id, document_id, id);
-- model-specific vector dimension is provisioned AFTER model selection.
-- vector(<validated_dimension>); index and comparator must match model metric.
```
DDL 설계 완료 시 logical→physical mapping, PK/FK/type/nullability/default/constraint/index, migration order/rollback, RLS grants and query plans, schema verification 및 테스트용 fixture 포함. 실제 조직의 IP/credential/원본 문서는 Public SQL/seed 금지.

## 저장 사례 및 검색 조인 계약
아래 ID는 설명용 별칭이며 실제 값 및 UUID가 아니다. 동일 Document Type과 table을 사용하는 서로 다른 Space를 비교한다.

| Table | IT 예시 | 다른 부서 예시 |
|---|---|---|
| knowledge_space | S-IT, owner IT | S-COMMERCE, owner Commerce |
| taxonomy_node | T-INCIDENT, IT_MAINTENANCE/INCIDENT | T-ORDER-ISSUE, ORDER/ISSUE |
| document_type_version | INCIDENT_REPORT v1 | INCIDENT_REPORT v1 + 부서별 승인 extension |
| source / source_revision | SRC-A / R1 | SRC-B / R4 |
| document / document_revision | DOC-A / REV-A (APPROVED) | DOC-B / REV-B (APPROVED) |
| document_category | REV-A primary T-INCIDENT + secondary IT_INFRASTRUCTURE/STORAGE | REV-B primary T-ORDER-ISSUE |
| entity / knowledge_fact | SERVICE-A / root_cause_status=CONFIRMED (근거 locator 필요) | CHANNEL-B / resolution_status=VERIFIED |
| knowledge_chunk | C-A1, heading Symptoms, locator section 1; C-A2, heading Cause, locator section 2 | C-B1, heading Problem and resolution |
| embedding | C-A1, C-A2 → MODEL-X, GEN-1, vector payload | C-B1 → 동일 compatible MODEL-X, GEN-1, vector payload |
| space_grant | group IT_READ에 READ | group COMMERCE_READ에 READ, cross-share는 별도 승인된 범위 |

한 사람의 권한이 S-IT에만 있으면 C-B1이 유사도상 더 높아도 후보 포함 금지. 공통 Space가 승인되어 있으면 그것을 추가 검색한다. REV-A가 변경되면 새로운 REV-A2 및 새 chunk, embedding을 생성하고 활성 pointer를 검증 후 전환한다. 과거 질문은 권한과 유효기간을 만족하는 과거 revision을 별도 검색한다. 같은 표를 사용하더라도 접근 경계 및 문서 source lineage는 독립이다.

Vector retrieval adapter의 SQL 논리 순서(실행 SQL 확정 아님): 서버가 인가된 org/space/source/resource 조건 및 active/approved revision·기준 시점·generation 조건을 결정 → 동일 model dimension projection과 knowledge_chunk/document_revision/document join → 권한 조건을 동시에 적용한 거리 ASC top-k → 실제 DB revision/권한 최종 재검증. 후보 부족 시 인가 범위 정확 거리 검색으로 보완; 범위 확대나 권한 조건 제거 금지. 모든 값은 bind parameter, 허용된 filter/operator에서만 SQL 생성. Structured fact는 org/entity/predicate/valid period/authority를 조건으로 지정하고 원천 live query가 필요한 경우 Tool로 전달한다.

## 검색 projection 병렬화와 정합성
수집 트랜잭션에서 immutable revision 및 outbox 기록, embedding/lexical 비동기 처리, content hash/profile version으로 멱등 dedup, generation 활성화 전 품질/ACL/manifest 검증. DB active pointer 전환과 search projection version 일치가 query 조건. 분산 색인의 동시 atomic commit을 가정하지 않고 generation ID/readiness barrier 및 fallback/재시도로 불일치 시 fail closed. 권한 철회·삭제·실패 revision은 먼저 정본에서 비활성화/권한 version 갱신 후 outbox로 파생물 회수. 캐시는 org/principal/ACL/policy/generation/request context keyed; stale cache 사용 금지. Snapshot 및 vector rebuild 동안 이전 활성 revision의 유효성과 권한은 유지하며 실패가 원문을 폐기하지 않도록 한다.

## 용량·운영 설계 방식
vector float32 기준 raw payload N_chunks × dimensions × 4 bytes, 실제 PostgreSQL row/TOAST·HNSW·lexical·snapshot·backup·증분 WAL·dual generation은 별도 측정. 예시 1M chunks × 1024 × 4 ≈ 4.1GB raw vector만, HNSW 및 원본/복제는 미포함이며 모델 dimension 미확정. ingest throughput, index build time/size, vacuum/write amplification, search Recall/latency by tenant/ACL selectivity, CPU/RAM/disk/VRAM 및 동시 질의·indexing, restore/rebuild RPO/RTO를 측정한다. 64GB RAM 단일 서버에서 초기 GPU 추론과 Embedding 배치를 별도 queue/CPU 옵션·idle window로 조절하되 배치가 사용자 질문 SLA를 침해하지 않게 한다. 확장 시 index reader/embedding worker/DB 분리 또는 더 큰 장비를 검토; 용량에 맞추어 제품의 필수 지식 범위를 줄이지 않는다.

## 참고
- https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- https://www.postgresql.org/docs/current/ddl-partitioning.html
- https://github.com/pgvector/pgvector
- https://docs.spring.io/spring-ai/reference/integrations/vector-stores/pgvector.html
