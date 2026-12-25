# GitHub 업무 연동

Public 개발 저장소와 사내 비공개 업무 GitHub를 구분한다. 최초는 승인된 범위의 GitHub read-only. README/Markdown/docs/code 참고, ProjectsV2 상태/일정/담당자, Issue/댓글, 필요한 PR 및 변경 이력. 정형 필드·pagination·ID(Repo/Project/Item/Issue/field/option) 실제 GraphQL/REST 데이터로 조회. 확인 실패·누락을 명시하고 캐시를 최신 정보처럼 표시 금지. 문서 검색은 snapshot/revision/locator/ACL 인덱스.
GitHub App 최소 권한(Contents/Issues/Projects read, PR 필요 시 추가), 사용자 ACL 교집합, credential 발급/갱신은 local 서비스. 전부 색인하지 않는다. 최초 snapshot, incremental polling, 성공 cursor commit, 주기 reconcile, 삭제·권한 철회, webhook 서명/중복은 검증 후. 
업무 문서 부족 → 초안 → 검토 → 승인된 비공개 PR → 공식 지식 승격, 경험과 출처 연계. Help Desk의 접수·답변·해결 확인·개발팀 통보·Issue/Project 이력은 비공개 업무 repository에 저장하며 중복/개인정보/권한 검사. 자동 변경/PR merge/운영 반영은 승인 정책에 따른다. 개발 저장소의 상세 설계 업데이트 규칙은 [AGENTS](../../AGENTS.md)로 별개 관리.

## Help Desk 상세 기록 — 후보
개발팀 이관 건뿐 아니라 자체 해결 건도 요청·답변·검증·결과를 승인된 비공개 업무 GitHub에 남긴다. Issue/Projects로 요청과 진행 상태·담당자·우선순위를 연결하고 PR은 코드 수정 이력, 승인된 Repository/Knowledge 문서는 공식 지식·검증된 해결 사례를 구분한다. 요청자는 AI 인터페이스에서 권한 있는 실제 상태와 결과를 조회한다. 동일 Issue에 여러 신고를 연결할 때 요청별 ID/접수 이력/권한을 보존한다. 동기화 실패 또는 결과 불명 시 원격 조회 후 재시도하고 기록·알림 완료로 가장하지 않는다. 사전 승인 가능한 저위험 기록 범위와 알림 정책은 미결이며 [승인 정책](../security/APPROVAL.md)을 적용한다.
