# GitHub 업무 연동

Public 개발 저장소와 사내 비공개 업무 GitHub를 구분한다. 최초는 승인된 범위의 GitHub read-only. README/Markdown/docs/code 참고, ProjectsV2 상태/일정/담당자, Issue/댓글, 필요한 PR 및 변경 이력. 정형 필드·pagination·ID(Repo/Project/Item/Issue/field/option) 실제 GraphQL/REST 데이터로 조회. 확인 실패·누락을 명시하고 캐시를 최신 정보처럼 표시 금지. 문서 검색은 snapshot/revision/locator/ACL 인덱스.
GitHub App 최소 권한(Contents/Issues/Projects read, PR 필요 시 추가), 사용자 ACL 교집합, credential 발급/갱신은 local 서비스. 전부 색인하지 않는다. 최초 snapshot, incremental polling, 성공 cursor commit, 주기 reconcile, 삭제·권한 철회, webhook 서명/중복은 검증 후. 
업무 문서 부족 → 초안 → 검토 → 승인된 비공개 PR → 공식 지식 승격, 경험과 출처 연계. Help Desk의 접수·답변·해결 확인·개발팀 통보·Issue/Project 이력은 비공개 업무 repository에 저장하며 중복/개인정보/권한 검사. 자동 변경/PR merge/운영 반영은 승인 정책에 따른다. 개발 저장소의 상세 설계 업데이트 규칙은 [AGENTS](../../AGENTS.md)로 별개 관리.

## 전사 Source Registry 연계
[Knowledge Ingestion](../data/KNOWLEDGE_INGESTION.md)의 connector/source scope, owner Space, taxonomy/type/profile 및 revision·ACL 계약으로 GitHub를 첫 adapter로 구현하는 후보. 다른 부서·원천 온보딩은 공통 계약을 사용한다. 실제 새 Connector 개발 및 데이터 연결은 별도 승인.
