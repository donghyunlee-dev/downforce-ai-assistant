# 추가 요구사항 검증 매트릭스

현재 전부 NOT_RUN. 개발 전에 아래 수용 테스트를 명시하고 실패 테스트를 작성한다. API/DB는 통합, 실제 GPU/네트워크/Slack/GitHub/Hermes는 승인된 환경 E2E, 브라우저 UI는 Playwright 후보.

| Gate/ID | 검증 항목 | 통과 기준 |
|---|---|---|
| G1-USER | 5 사용자 동시 질문/작업 접수 및 상태 | 모든 인증·세션·Queue/결과 완전 격리, 실제 latency/throughput 기록; SLA 미확정 |
| G1-FAIL | 취소/timeout/재접속/동시 요청 | 중복 실행 0, 슬롯 누수 0, 실제 종료 확인 |
| G4-MEM | 공식·개인·팀·경험·원문 분리와 충돌 | 검증 승인만 공유, 철회 시 무효화, 문서 초안 검토 |
| G5-UI-001 | Shell | 고정 menu/Dashboard/Windsoft UI 없음 |
| G5-UI-002 | Floating Command Bar | 입력/음성/취소 접근, 창 위에서 가시 |
| G5-UI-003 | Window Manager | 이동·크기·포커스·최대/최소/복원·종료 |
| G5-UI-004 | Registry | 같은 Tool 여러 독립 instance |
| G5-UI-005 | AI UI Command | allowlist/schema·ACL, arbitrary JS/HTML 차단 |
| G5-UI-006 | Virtual Desktop | 업무별 독립 전환 |
| G5-UI-007 | Context | 활성/선택/허용 화면만 모델 제공; 금지 데이터 제외 |
| G5-UI-008 | Cursor | 실제 작업 대상 Highlight, 사람 포인터 분리 |
| G5-UI-009 | Restore | 사용자별 복구, 권한 소멸/버전 충돌 처리 |
| G5-UI-010 | Canvas | Zoom/Pan, 좌표 정확성 및 reset |
| G5-UI-011 | Auto Layout | 자동 배치, 잠금/복원 |
| G6-APPROVAL | 위험 작업 승인·재승인·만료·변조/역할·중복 | 우회/미승인 변경 0, 전체 로그 |
| G6-COLLAB | Slack/메일 초안·전송·권한·스레드·실패 | 승인 없는 발송 0, 수신/대상/결과 정확 |
| G6-HELP | 오류/기능/문의, 해결 및 이관 | 해결 확인, 비공개 GitHub 기록/중복 방지, 팀장 판단 |
| G-TOOLS | Terminal/복수 browser, user isolation | 스트림/취소/격리, 위험 명령 차단, 임의 사이트 제약 처리 |
| G-PLUGIN-012 | 미구현 Excel 기능의 개발-테스트-승인-등록-표시 | 실제 artifact/테스트 증거, 승인 전 로딩 0, rollback/실패 상태 |
| G-PUBLIC | 비밀/업무 원문/public docs 범위 | private 정보 0, Windsoft UI 0, 문서 링크/decision trace |
성공/실패/차단/미실행, commit, 모델 digest, 환경, 입력, 기대, 결과 증거, 측정 및 위험을 기록한다. 실패 시 원인 및 대안 보고 후 승인받아 개선한다.

## Help Desk 상세 검증 — 전부 NOT_RUN
| ID | 사례 | 기대 결과 |
|---|---|---|
| G6-HELP-01 | 오류, 기능, 사용 문의, 권한 내 데이터 문의 | 유형별 분류·근거 답변 또는 개발팀 이관 |
| G6-HELP-02 | 자체 해결/반복 문의 | 사용자 해결 확인 및 비공개 GitHub 기록, 기존 Issue 연결·요청별 이력 유지 |
| G6-HELP-03 | 정보 부족/실패/기능 결정 | 추가 질문 또는 구조화된 이관, 승인 정책 준수, 실제 알림 결과 기록 |
| G6-HELP-04 | 요청자 진행 상태 조회/완료 통보/재개 | 권한 있는 실제 상태·결과 안내, 미확인 상태 구분, 미해결 시 재개 |
| G6-HELP-05 | 권한 밖 데이터 및 타 직원 요청, 운영 변경 | 접근 거부 및 미승인 변경 0 |
| G6-HELP-06 | 중복 요청, GitHub/알림 실패·결과 불명 | 중복 생성/발송 방지, 실패·재시도·대조 이력, 완료 오표시 0 |
| G6-HELP-07 | 해결 사례 정제·공식 지식 승격 | 후보 분리, 승인 전 공유 재사용 0, 출처·검증·민감정보 검사 |
| G6-HELP-08 | 성과 지표 집계 | 확인된 자체 해결률, 반복 문의 감소, 개발팀 업무 중단 횟수 및 평균 처리 시간 측정; 목표치 미확정 |
