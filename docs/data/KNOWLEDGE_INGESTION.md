# 지식 수집·정제·색인 Pipeline

> D-048 설계 후보. 원문/source 권한 및 승인 보존. GitHub first, 공통 Connector 계약을 통해 후속 시스템 추가. NOT_RUN.

## Pipeline 상태와 계약
REGISTERED → DISCOVERED → SNAPSHOTTED → PARSED → CLASSIFIED → VALIDATED → CHUNKED → EMBEDDED/LEXICAL_READY → REVIEW/PUBLISH_READY → ACTIVE. 실패는 FAILED/QUARANTINED/RETRY_WAIT, 삭제/철회는 REVOKED/TOMBSTONED. 실제 상태 전이는 구현 승인 후 확정. 기존 활성 revision은 새 revision의 검증/게시 성공 전까지 유효한 경우만 유지한다. 권한 철회 및 원천 삭제는 즉시 정본 검색에서 제외한다. 단계마다 task/revision/profile version, hash, elapsed, attempts, error code, reviewer, artifact, checkpoint 기록. 비신뢰 파일은 제한 실행 환경으로 처리하여 예외 파일이 서비스 전체를 멈추지 않도록 한다.

| 단계 | 검증 및 처리 |
|---|---|
| Source 등록 | steward 승인, owner space, source connector/remote ACL/sensitivity/retention, parser/classification profile 선택 |
| Discovery | GitHub repo/path/commit/Issue ID/PR 등 canonical key, API pagination, 변경 및 삭제, source ACL, completeness/watermark |
| Snapshot | 원천 revision, immutable raw snapshot hash, source locator, MIME/size/encoding, observed time, source access verification |
| Parsing | Markdown AST/heading, PDF page/text/OCR 필요 시 후보, DOCX section/table, XLSX sheet/range, HTML sanitized, Source code AST 또는 symbol boundary; 미지원은 명시 보류 |
| Secret/PII | 비밀 파일 제외, 로그/원문 마스킹, 악성 압축/매크로/외부 링크/prompt injection 방어; 마스킹 provenance |
| Classification | path/source 규칙 우선, document type schema 및 entity resolver, model 추천/점수, 다중 category, reviewer 승인; 확신 부족·미등록 타입 및 민감 자료 보류 |
| Fact extraction | type schema, key/value/unit/time, entity aliases, 원문 locator·confidence; 정확 값 원문 대조, 추정과 관측 분리; 자동 공식 사실 승격 금지 |
| Chunking | 문서 유형별 구조 보존, parent/child context 및 locator, deterministic ordinal/hash, token budget, profile version |
| Embedding/lexical | 로컬 embedding 우선, model/digest/dimension/profile, 한국어/영문/코드 식별자, batch quota, retry, generation manifest |
| Publish | 원천 ACL/review/sensitivity/revision 및 projection readiness 검증 후 active pointer; 승인 경험/공식 지식 정책 유지 |
| Reconcile | source ACL/삭제/rename/변경, cursor 성공 commit, outbox·consumer 멱등, stale generation/cache 회수, orphan/delete/restore/rebuild |

원본 문서와 분할 텍스트는 분리. 임베딩 대상에는 title/heading/type/entity context를 선택적으로 결합하되 본문과 metadata provenance를 구분하고 실제 인용은 원문 locator로 연결한다. 분류·추출 모델이 만든 설명은 원문 사실인 것처럼 기록하지 않는다.

## 유형별 Parsing 및 Chunking 프로필 후보
다음 token 수는 실험 범위이며 문장/절차/표/코드 경계를 먼저 보존한다. 긴 블록은 child chunk로 분할하고 parent summary는 생성물로 표기하며 원문 대체 금지. 메타데이터·entity 참조는 schema에 따라 필수.

| 유형 | 분할 단위 | token/overlap 초기 후보 / 구조 |
|---|---|---|
| INFRA INVENTORY / CONFIG | resource/environment/service/config group, diagram와 caption | 200~500 / 0~50; 정확 값은 facts |
| INCIDENT / POSTMORTEM | incident+symptom/cause/action/verification | 300~700 / 50~100; incident parent 유지, 시간·원인 status 보존 |
| RUNBOOK | prerequisites·ordered step group·expected/rollback | 300~700 / 50~100; 순서와 안전 조건 연계, 명령 블록 보존 |
| API_SPEC | endpoint method/path/version, request/response/errors | 300~800 / semantic overlap; OpenAPI 구조 및 schema 참조 |
| CODE_REFERENCE | class/method/symbol/module, commit/path/line | AST 기반 200~900; 상위 context 보존, 초과 시 child |
| ARCHITECTURE / ADR | heading/decision/context/options/reason | 300~700 / 50~100; 대체 decision 연결 |
| POLICY/STANDARD | 조항·규칙·예외·적용 대상 | 250~600 / 25~75; section rule ID/effective date |
| CHANGE / RELEASE | change affected system, before/after, verification | 250~600 / 25~75; deployment data/fact 연결 |
| DATA_DICTIONARY / DDL | table/column/schema·definition | 200~600 / 구조 기반; FK/constraint 및 entity 연결 |
| FAQ / EXPERIENCE | question/problem/context/solution/limitations | 200~600 / 0~50; 검토·증거 링크 |
| XLSX / TABULAR | sheet/table/header+row group | 구조 기준; cell/range locator, 수치 집계는 원본/정형 조회 |
| 기타 부서 문서 | 승인된 type schema별 generic heading/semantic parser | 초기 300~600/50~100; 비인가 정보 제외 |

문서의 페이지/섹션/코드 줄/셀 위치가 유지되어야 한다. 표는 헤더 반복을 표시하고 수치/단위·행의 관계를 유지한다. 중복 chunk 제거는 content hash 및 source identity가 같은 경우에만; 유사한 서로 다른 문서의 출처/권한을 합치지 않는다. 같은 text embedding 캐시 공유는 동일한 모델·프로필 및 보안 검토 범위에서만, provenance와 ACL은 원본별 독립.

## 증분 처리 및 Index lifecycle
GitHub 최초 snapshot, incremental polling 및 optional webhook(서명/멱등), cursor는 scope별 성공 transactional checkpoint. 변경 파일만 새 revision 처리, unchanged hash/프로필은 재처리 최소화. 파일 rename은 가능한 stable source ID 또는 검증된 source lineage로 연결. 삭제, 권한 변경, scope 폐기는 우선 권한/활성 projection 차단, 이후 비동기 purge. 실패/partial batch은 원천별 격리하고 stale 상태를 사용자/관리자에게 표시한다. 변경량에 대한 throttling, retry/backoff, poison document dead-letter, operator requeue/approve, 재처리 중 중복 row·인용 방지.

Embedding 모델/차원/정규화 또는 Parser/Chunk/Profile 변경 시 staging generation을 백그라운드 구축, 동일 evaluation dataset 비교, active alias/pointer 전환 및 rollback. 모델별 dimension 혼용 금지. 재처리 중 사용자 질문 지연을 우선 방어하고 기존 inference/embedding 작업 queue를 분리한다. Source-Revision→Chunk→Embedding→Evidence 계보 및 deletion report를 확보한다.

## 부서 온보딩 및 품질 운영
Source profile, taxonomy/type/schema, 권한 scope, retention/classification, 관리자/검토자, 평가 질의/샘플을 설정한다. 신규 taxonomy나 문서 타입은 승인된 구성 데이터로 운영. Parser adapter 추가가 필요하면 별도 개발 승인. 관리자 화면/Tool 후보는 source별 최신 동기화, 전체/활성/실패 문서 수, 누락/미분류, review backlog, embedding/index completion, stale/ACL 상태, 최근 에러 및 안전한 재실행·회수 요청을 제공한다. 신규 문서만 늘어나는 것을 성과로 간주하지 않고 질문 coverage/error feedback으로 실제 품질을 평가한다.
