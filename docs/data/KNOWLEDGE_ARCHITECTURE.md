# 전사 지식 플랫폼 아키텍처

> D-047 확정 요구 / D-048 상세 설계 후보 / D-049 미결. 2026-12-28. IT팀 첫 적용은 검증 순서일 뿐 범위 축소가 아니다. 설계·문서화 승인, 구현/제품·기술 채택/운영 변경 미승인, 검증 NOT_RUN.

## 핵심 목표와 원칙
업무 실행보다 질문에 대한 정확하고 검증 가능한 답변을 우선한다. 사용자 질문을 이해하고 인가된 근거를 조직 전체 지식에서 찾아 현재 사실·과거 사실·승인 규칙·경험을 구분하고 출처와 불확실성을 제공한다. RAG 및 Vector 검색 기반은 필수 제품 범위이며 특정 DB/Embedding 모델은 검증 후 선정한다. 모델 가중치 학습이 아니라 지식의 수집·정제·검색·검증·경험 재사용으로 성장한다. IT팀의 하드코딩된 카테고리/전용 테이블을 전체 서비스 구조로 채택하지 않는다. 부서 추가 시 Core 코드나 신규 DB schema 생성 없이 지식 공간과 분류 정의·데이터 원천·권한·검색 프로필을 설정할 수 있어야 한다. 규제/보안상 별도 물리 DB가 필요한 경우 같은 논리 계약을 사용한다.

## 구성과 데이터 흐름
[편집 가능한 구성도](../architecture/KNOWLEDGE_PLATFORM.drawio).

| 계층 | 책임 |
|---|---|
| Knowledge Catalog | 조직/부서/공통 지식 영역, taxonomy와 type/schema/profile registry, 소유자·검토자·권한 설정, 개정 이력 |
| Source Registry / Connector | 승인된 GitHub(최초) 및 확장 가능한 문서/업무 시스템 Port, 원천 ACL/ID/revision, 조회·증분/삭제 |
| Ingestion & Classification | 원문 수집, 안전성 검사, parse/분류·검토·구조화·Chunking·Embedding·검색 색인·게시 |
| Knowledge Repository | 관계형 정본, 원천 스냅샷·문서 revision·entity·fact·relation·경험·승인·출처 |
| Retrieval Index | vector + keyword 파생 인덱스, 모델·프로필·generation, ACL·버전과 동기화 |
| Query Orchestrator | 질의 분석, 범주/공간 후보, structured API/DB 조회, 키워드·의미 검색, 혼합·재정렬·근거 확장·검증 |
| Answer & Evidence | Context 조립, 출처/시간/근거·불확실성을 포함한 응답, 결과/근거 감사 및 평가; Agent와 사용자 직접 질의가 동일 검색 Port 사용 |
| Knowledge Operations | 누락·노후화·충돌·품질·권한·인덱싱 관제, 승인·재검증·회수·복구 |

GCP BFF 인증 후 기존 reverse tunnel로 로컬 Knowledge Service를 호출한다. DB/Embedding 및 검색 인덱스는 사내에서 운영한다. Sandbox/Agent는 내부 정책 적용 검색 API만 호출하며 DB 또는 교차 부서 Index에 직접 접근하지 않는다. 지식 검색의 source-of-truth는 GitHub 등 승인 원천이고 PostgreSQL 기반 Snapshot/메타데이터/검증된 경험은 관리 정본, 검색 인덱스는 언제든 재구축 가능한 파생물이다. GCP 콘텐츠 영구 저장 금지 유지.

## 멀티 부서 구조
조직(Organization/Tenant)은 보안 경계, Department는 조직 소속/업무 소유 단위, Knowledge Space는 실제 지식 공유 경계, Taxonomy node는 분류 탐색 기준, Document Type은 문서 구조/유효성 및 수집 프로필, Memory Class는 공식/경험/원본 이력 등 신뢰·생명주기 기준이다. 이들은 서로 다른 축이다. 하나의 문서는 하나의 owner space에 귀속되고 복수 category/entity를 연결할 수 있다. 부서 간 공유는 copy가 아닌 인가된 grant/ref를 원칙으로 하고 전체 회사 공통 지식은 별도 공통 Space를 둔다. 부서 소속만으로 모든 공간의 접근 권한을 부여하지 않는다.

| 공간 예시(합성) | 소유·공유 |
|---|---|
| COMPANY_GENERAL | 전사 공통 규정·용어·서비스 목록; 승인된 구성원에게 개방 |
| IT_ENGINEERING | IT팀 소유; 개발·인프라·운영 권한 분리 |
| COMMERCE_OPERATIONS | 커머스팀 소유; 공개 정책 일부만 다른 팀 grant |
| CONTENT_PRODUCTION | 제작팀 소유; 제작 표준/콘텐츠 자산의 별도 접근 |
| PROJECT_SHARED | 참여자/프로젝트 범위; 소유 부서 및 공유 목적·기한 별도 |
| HR_RESTRICTED | 고감도 제한 공간; 일반 전사 검색에 미노출 |

전사 검색은 모든 RBAC/ABAC/원천 ACL 조건을 충족하는 Space에 대해 후보를 결합하는 federated logical search이며 전사 원문 공개가 아니다. 여러 팀 유사 질문의 근거가 부족하면 접근 가능한 부분만 답변하고 제한 공간의 존재 및 내용까지 노출하지 않는다. 사업부/팀 조직개편·이동·권한 철회 시 기존 안정 ID와 이력 보존, 승인된 권한 재계산, 검색 캐시/색인 무효화. 외부 조직 SaaS 도입은 별도 범위이나 tenant key/ownership 및 DB 제약은 처음부터 포함한다.

## 기술 선택 및 확장
PostgreSQL 관계 모델 + pgvector 우선 후보, Lucene BM25/Nori와 PostgreSQL 기본 정확/텍스트 검색 비교, dense vector + lexical + structured lookup의 혼합 경로 권장. 특정 vector DB나 Spring AI의 기본 vector_store 테이블이 도메인 모델·ACL·revision을 대체하지 않는다. VectorStorePort, LexicalSearchPort, EmbeddingPort, StructuredSourcePort로 분리한다. 초기 검색 엔진 선택과 물리 분리 여부는 품질/부하 실측으로 결정하되 벡터 의미 검색 필수 요구는 제외하지 않는다. Graph DB는 첫 단계 필수가 아니나 entity/fact/relation 및 출처 모델을 관계형으로 설계하여 Graph RAG/다단계 검색을 확장할 수 있게 한다. 규정/부서/프로젝트의 특성에 따라 별도 search profile과 retention, sensitivity을 설정한다.

## 설계 문서 및 책임
- [전사 지식 카탈로그 및 IT 분류 사례](KNOWLEDGE_TAXONOMY.md)
- [지식 DB 상세 논리·물리 설계](KNOWLEDGE_DATABASE.md) · [ERD](../architecture/KNOWLEDGE_ERD.drawio)
- [수집·정제·색인 파이프라인](KNOWLEDGE_INGESTION.md)
- [질의·검색·응답 설계](KNOWLEDGE_RETRIEVAL.md)
- [지식 품질 인수/개발 작업 분해](../delivery/KNOWLEDGE_DELIVERY.md)
- [기존 Data 모델](DATA_KNOWLEDGE.md), [Memory](../ai/MEMORY.md), [승인](../security/APPROVAL.md)

공통 schema 및 정책 계약이 여러 팀에서 재사용되는지 두 번째 합성 부서 온보딩 시험으로 입증할 때까지 완료 처리 금지. 부서별 운영 데이터·접근권한·분류 정책은 해당 책임자의 승인을 받아 비공개 환경에 등록한다. 분류·검색이 실패해도 임의 접근, 정확한 숫자의 추측, 출처 없는 답변, 근거 없는 경험 승격을 하지 않는다.

## 대화 Recall과 전사 Knowledge 경계
D-050 후보인 [지속 대화](../ai/CONTINUOUS_CONVERSATION.md)는 동일 Knowledge Query Port를 사용한다. 개인 대화/요약/기억과 공식 문서·검증 경험 corpus를 별도 ACL/lineage/검색 경계에서 재구성한다. Topic은 전사 taxonomy 및 Space와 동일하지 않으며 질의 routing의 보조 신호이다. 공식/실시간 근거 우선 및 D-047/K1~K8 유지.
