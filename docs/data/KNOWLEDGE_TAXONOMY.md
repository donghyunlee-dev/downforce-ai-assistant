# 전사 지식 카탈로그 및 분류 체계

> D-048 설계 후보. IT팀은 예시의 첫 적용 대상이며 범용화 검증을 포함한다. 아래 코드/카테고리/데이터는 일반화된 합성 설계이며 실제 조직 정보가 아니다.

## 다축 분류 모델
단순 폴더 경로, documentType, department를 하나의 분류로 혼합하지 않는다.
| 축 | 예시 / 목적 |
|---|---|
| 조직·지식 공간 | organization, department, space; 귀속, 공유, 접근권한 |
| 업무 taxonomy | domain → category → subcategory → 그 이하; 계층 깊이는 설정, 하나 이상 노드 참조 가능 |
| 문서 유형 | RUNBOOK, INCIDENT_REPORT, API_SPEC, POLICY 등; metadata schema/Chunking profile |
| 지식 유형 | OFFICIAL, APPROVED_EXPERIENCE, RAW_HISTORY(공유 검색 제외); Memory Class 별도 |
| 관리 대상 | system, service, application, repository, environment, project, resource, data entity, business process 등; canonical ID |
| 시점·수명주기 | 현재/과거, published/reviewed/valid period, recorded at, approved/superseded/revoked |
| 보안·접근 | owner space, classification, ACL grants, source policy, retention; 분류 태그를 접근 허용으로 간주하지 않음 |
| 검색·학습 프로필 | language, parsing/chunking/embedding/search policy version |

공통 taxonomy는 전사 수준 표준 domain 및 glossary를 제공한다. 부서 전용 taxonomy는 공통 node와 mapping(동일/상위/관련)을 설정할 수 있지만 트리의 각 노드는 안정 ID를 갖고 소유 namespace 내에서 code 유일, parent cycle 금지, 이름 변경/상하위 이동/통합/폐기는 버전·alias·mapping 이력으로 관리한다. 트리 depth 고정 없음. primary category 하나와 secondary category N개; 부서 간 분류는 명시 mapping, 이름 동일만으로 자동 merge 금지. 분류는 검색 recall과 관리 목적이지 단독 보안 경계가 아니다. 새 조직/팀은 아래 IT seed와 같은 방식으로 설정 데이터를 생성하며 코드 또는 테이블 생성 없이 온보딩한다.

## 전사 공통 상위 카테고리 후보
| Domain code | 부서 공통 의미 및 하위 유형 예시 |
|---|---|
| GOVERNANCE | 회사 규정·의사결정·권한·컴플라이언스 |
| ORGANIZATION | 역할·책임·연락 절차·온보딩 |
| PRODUCT_SERVICE | 제품/서비스 정의·업무 요구·사용 가이드 |
| PROCESS_PROCEDURE | 표준 업무 흐름·승인 절차·매뉴얼 |
| PROJECT_DELIVERY | 프로젝트 기획·일정·결정·성과 |
| OPERATIONS | 일상 운영·품질·점검·모니터링 |
| INCIDENT_CHANGE | 문제·사고·변경 이력·재발 방지 |
| ASSET_RESOURCE | 관리 자산·시설·시스템·데이터 |
| EXTERNAL_INTEGRATION | 협력사·외부 서비스·채널·계약 참조 |
| KNOWLEDGE_EXPERIENCE | 검증된 FAQ·문제 해결·Skill·회고 |

## IT팀 상세 taxonomy seed 후보
IT 공간/분류 namespace에 아래 세부 분류를 구성한다. 표의 Document Type은 예시이며 하나의 문서가 여러 범주와 관련될 수 있다.

| IT Domain | Category / Subcategory | 대표 Document Type 및 주요 엔티티 |
|---|---|---|
| IT_INFRASTRUCTURE | CLOUD/AWS·GCP·REGION; COMPUTE/VM·GPU·OS; NETWORK/VPC·SUBNET·DNS·FIREWALL·VPN·LB; STORAGE/DISK·OBJECT·BACKUP; PLATFORM/CONTAINER·RUNTIME | INVENTORY, TOPOLOGY, CONFIG_REFERENCE, NETWORK_DIAGRAM; Resource, Environment, Service |
| IT_ARCHITECTURE | SYSTEM_CONTEXT; LOGICAL; PHYSICAL; INTEGRATION; ADR; NON_FUNCTIONAL/AVAILABILITY·SCALABILITY | ARCHITECTURE_SPEC, ADR, DIAGRAM; System, Service, Decision |
| IT_DEVELOPMENT | STANDARD/JAVA·SPRING·REACT·CLEAN_CODE; API/HTTP·DTO·AUTH; SOURCE/CLASS·METHOD·MODULE; BUILD/GRADLE·DEPENDENCY; REPOSITORY/GIT·REVIEW | CODING_STANDARD, API_SPEC, CODE_REFERENCE, BUILD_GUIDE; Repository, Module, Symbol, Endpoint |
| IT_DATA | DB_MODEL/SCHEMA·TABLE·COLUMN·KEY; SQL/QUERY·INDEX·PERFORMANCE; MIGRATION; DATA_FLOW/ETL·EAI; DATA_QUALITY; RETENTION | ERD, DDL_REFERENCE, DATA_DICTIONARY, MIGRATION_GUIDE; Database, Table, Column, Pipeline |
| IT_OPERATIONS | DEPLOYMENT/CI_CD·RELEASE·ROLLBACK; OBSERVABILITY/LOG·METRIC·TRACE·ALERT; SCHEDULER; CAPACITY; BACKUP_RECOVERY; SERVICE_RUNBOOK | RUNBOOK, DEPLOYMENT_RECORD, MONITORING_GUIDE, RECOVERY_PROCEDURE; Service, Environment, Release |
| IT_MAINTENANCE | INCIDENT/OUTAGE·ERROR·DEGRADATION; TROUBLESHOOTING/DIAGNOSIS·WORKAROUND; ROOT_CAUSE; CHANGE/PATCH·CONFIG·UPGRADE; PREVENTION/POSTMORTEM; REQUEST/SUPPORT | INCIDENT_REPORT, TROUBLESHOOTING_NOTE, CHANGE_RECORD, POSTMORTEM, FAQ; Incident, Resource, Change |
| IT_SECURITY | IDENTITY/AUTHENTICATION·AUTHORIZATION; SECRET_POLICY; NETWORK_SECURITY; VULNERABILITY; AUDIT; DATA_CLASSIFICATION; ACCESS_REVIEW | SECURITY_POLICY, ACCESS_PROCEDURE, RISK_ASSESSMENT; Policy, Scope, Control. 실제 credential 수집 제외 |
| IT_QUALITY | TEST/UNIT·INTEGRATION·E2E; ACCEPTANCE; PERFORMANCE; DEFECT; TEST_FIXTURE | TEST_PLAN, TEST_REPORT, DEFECT_RECORD; TestCase, Release, Defect |
| IT_PROJECT | REQUIREMENT/BUSINESS·FUNCTIONAL; DESIGN; TASK; DECISION; RELEASE_PLAN; RISK | REQUIREMENT, PROJECT_PLAN, DECISION_RECORD, ISSUE_REFERENCE; Project, Task, Decision |
| IT_BUSINESS_SYSTEM | SERVICE_CATALOG; DOMAIN_MODEL; BUSINESS_RULE; SHOPPING_CHANNEL/ORDER·MEMBER·PRODUCT; PARTNER_API | SERVICE_SPEC, DOMAIN_RULE, PARTNER_API_SPEC; Product, System, Process, Integration |
| IT_KNOWLEDGE | ONBOARDING; FAQ; APPROVED_EXPERIENCE; SKILL; TECH_RESEARCH | KNOWLEDGE_ARTICLE, EXPERIENCE, SKILL_RECORD, RESEARCH_NOTE; Evidence, Skill, Concept |

예시 mapping: IT_MAINTENANCE/INCIDENT → 공통 INCIDENT_CHANGE/INCIDENT; IT_DEVELOPMENT/STANDARD → 공통 PROCESS_PROCEDURE/STANDARD. 서비스 개별 문서, 프로젝트 및 개발 환경은 계층을 매번 복제하지 않고 Entity/Scope 필드로 참조한다. 장애 문서는 유지보수를 primary, 운영·인프라를 secondary로 지정하고 관련 Service/Resource/Change/Runbook을 연계한다.

## 상이한 부서의 구성 예시
| Space/namespace 예시 | 부서 전용 Domain 및 Category 예시 | 문서/엔티티 유형 |
|---|---|---|
| COMMERCE | CATALOG/상품·가격·재고, ORDER/주문·반품·배송, CHANNEL/판매채널·정책, CRM/고객응대·FAQ, CAMPAIGN/프로모션, PERFORMANCE/매출·KPI | PRODUCT_POLICY, CHANNEL_GUIDE, ORDER_PROCEDURE; Product, OrderReference, Channel |
| CONTENT | PLANNING/교육목표·주제, PRODUCTION/교안·이미지·영상, REVIEW/교정·품질, PUBLISH/릴리즈·버전, RIGHTS/사용권·출처, MATERIAL/자료·자산 | CONTENT_BRIEF, EDITORIAL_GUIDE, ASSET_SPEC; Content, Asset, Edition |
| HR (제한 공간) | POLICY/근태·휴가, ONBOARDING/입사·교육, PEOPLE_PROCESS/업무 절차, BENEFITS/제도 | POLICY, EMPLOYEE_GUIDE; 민감 인사 기록은 별도 최소권한·수집 승인 |
| FINANCE (제한 공간) | ACCOUNTING/정산·전표, PROCUREMENT/구매·계약, BUDGET/예산 기준, REPORTING/결산·증빙 | ACCOUNTING_POLICY, PURCHASE_PROCEDURE; 실제 거래 수치/원장은 정형 원천 조회 |

동일 Document Type(예: INCIDENT_REPORT, RUNBOOK, POLICY)은 전사 기본 schema를 상속하여 각 부서의 필수 필드/검증/분할 profile을 버전화할 수 있다. 새 유형은 관리자 설정과 schema 검증으로 추가한다. 데이터가 특수 포맷인 경우 신규 Connector/Parser adapter가 필요할 수 있지만 taxonomy 및 일반 문서 유형 추가에 Core 변경을 요구하지 않는다.

## 문서 유형별 필수 schema 후보
| Type | 핵심 필드(공통 메타데이터 외) |
|---|---|
| INCIDENT_REPORT | incident key, affected entity, symptoms, started/resolved time, impact, cause status, cause evidence, corrective action, verification, related change |
| RUNBOOK | target entity, conditions, prerequisites, ordered steps, safety/approval, expected output, rollback, last tested |
| CONFIG_REFERENCE / INVENTORY | entity, environment, config key, typed value/unit, authority, valid period; secret 값 제외 |
| API_SPEC | service, version, method, route, auth policy, request/response schema, error codes, source locator |
| CODE_REFERENCE | repository, commit, file path, language, symbol, start/end line, module |
| ADR / DECISION_RECORD | decision key, status, context, alternatives, rationale, effective/replaced by, approver |
| POLICY / CODING_STANDARD | issuing scope, version, rule identifier, effective period, exception, approver |
| PROJECT_PLAN / REQUIREMENT | project, requirement key, status/source, dependencies, acceptance, current API 참조 |
| CHANGE_RECORD / DEPLOYMENT_RECORD | change key, service/environment, before/after refs, executed at, approved by, verification, rollback |
| FAQ / EXPERIENCE | question/problem, context, answer/solution, limits, evidence, review status |
| PRODUCT_POLICY / CONTENT_BRIEF | entity, version, scope, effective period, structured domain attributes, approving source |

공통 필드: canonical source, owner space, source revision/hash, type version, category assignment, language, confidentiality, access policy, publisher/reviewer, observed/valid/system time, retention, lineage. 정확한 시각, 수치, 상태는 typed facts/정형 원천에 연결한다. 대규모 JSONB 자유 속성만으로 필수 검증/검색/관계 모델을 대체하지 않는다.

## 카탈로그 변경 운영
관리 권한은 전사 schema steward, space steward, reviewer, source operator, reader, audit 역할로 분리한다. 중앙 taxonomy/공통 schema는 승인 후 게시, 부서 steward는 소유 scope 내 하위 taxonomy/type extension와 mapping을 제안한다. 분류 자동 추천은 confidence와 규칙/모델/버전 및 후보를 남기고 낮은 점수·민감도·분류 충돌·새 유형은 REVIEW 상태로 보류한다. UNCLASSIFIED 분류로 무조건 공개하지 않는다. 태그/분류 변경으로 권한이 넓어지지 않도록 grant 별도 승인. 변경 전 영향(문서 수·검색 프로필·리인덱싱·권한), 승인, 버전 활성화, 필요한 색인 재생성, 이전 ID alias 및 rollback. 삭제 중에는 orphan category나 접근 위반 방지. 온보딩 체크리스트: 조직 및 Space → source ACL → taxonomy/type schema/profile → reviewer/retention → 합성 데이터 → 검색/권한 부정 테스트 → 실제 데이터 승인 → 운영 지표 확인.
