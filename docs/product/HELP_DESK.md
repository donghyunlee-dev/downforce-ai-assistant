# AI Help Desk

## 확정 요구
사내 직원이 오류·기능 추가·문의 요청을 AI 비서에게 전달한다. AI가 직접 근거 기반으로 답변/해결을 지원하며 해결하지 못하면 개발팀에 전달한다. 모든 요청과 처리 결과를 승인된 사내 업무 GitHub에 정리한다. 운영 변경/보안/위험한 문제 해결은 팀장 승인 없이 실행하지 않는다.

## 흐름 및 후보 설계
1. Intake: 요청자, 팀, 대상 서비스, 요청 유형, 설명, 발생 시점/재현 조건, 첨부(개인정보·비밀 마스킹) 접수. 접수 ID/상태 제공.
2. Classify: INCIDENT/FEATURE/QUESTION, 우선순위·영향·긴급성·중복/기존 Issue 확인. 누락 정보는 추가 질문.
3. Retrieve: 접근 가능한 GitHub docs/Issue/경험/표준에서 근거 조회. 확실한 정보와 가설 구분.
4. Respond: 가능한 경우 출처·해결책·검증 방법 안내, 사용자 확인. 승인 없는 실제 서버 수정 금지.
5. Escalate: 근거 부족, 재현 불가, 위험 변경, 해결 실패, 기능 결정 필요한 경우 구조화된 Issue 초안/업무 GitHub 기록 및 개발팀 Slack/메일 통보. 팀장이 변경이나 기능 채택 결정.
6. Resolve: 개발팀의 처리 상태·답변·증거를 반영하여 요청자에게 안내, 실제 해결 확인 후 종료. 해결되지 않았으면 재개. 경험 후보 생성 및 기존 공식 문서 부족하면 초안.
상태 후보 RECEIVED, TRIAGED, NEED_INFORMATION, INVESTIGATING, AWAITING_APPROVAL, ANSWERED, ESCALATED, IN_PROGRESS, RESOLVED, CLOSED, REOPENED. ticket ID/requester scope/type/severity/serviceRef/issueRef/assignee/status/evidence/reproduction/answer/handoff/resolution/timestamps. GitHub Issue/Project 업무 식별자와 동기화 상태 보존. 반복 신고 중복 연결하되 요청자 접근 범위 우회 금지. 공개 프로젝트에 실제 요청 원문을 쓰지 않는다.
수용: 세 가지 종류, 답변 성공/정보 부족/미해결, 개발팀 전달 및 기록, 위험 작업 차단, 사용자 확인/재개, 기록 중복 방지, 팀별 ACL, 민감정보 제거, 전송 실패 상태 시험.
