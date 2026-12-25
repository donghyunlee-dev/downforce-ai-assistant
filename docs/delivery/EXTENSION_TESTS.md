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

## G-TOOLS 상세 PoC (NOT_RUN)
| ID | 검증 | 통과 기준 |
|---|---|---|
| G-TOOLS-PTY | 실제 PTY 2개 이상, 대화형 CLI, ANSI, resize, exit/cancel | 입력·출력·종료 상태가 실제 프로세스와 일치하며 실패를 정상 완료로 표시하지 않음 |
| G-TOOLS-BROWSER | Remote Chromium 2개 이상, iframe 제한 사이트, navigation/DOM, 입력/display 매핑 | 독립 화면과 session, Playwright와 사용자 조작이 지정 창에서만 작동. 차단·인증 정책 준수 |
| G-TOOLS-CONTROL | AI/사용자 제어 전환, Cursor 및 긴급 중지 | 입력 충돌·다른 창 조작·승인 전 위험 작업 0; 정지 및 제어권 전환 확인 |
| G-TOOLS-ISOLATION | PTY 작업 파일/Browser cookie·download/사용자별 token 경계, 악성 웹 지시, redirect/egress | 권한 우회·세션 탈취·교차 접근·secret 노출 0 |
| G-TOOLS-RECOVERY | 연결 단절, 만료, 취소/닫기, 재접속 | 실제 상태 복구 또는 명확한 종료; process/stream/slot 누수·중복 실행 0 |
| G-TOOLS-LOAD | LLM+Terminal+복수 Browser 동시 실행, 단계적 Gradle/CLI 부하 | RAM/VRAM/swap/CPU·추론·FPS/지연·대역폭 기록, quota/queue 동작 확인; 수치 SLA는 실측 후 결정 |
| G-TOOLS-REPORT | 작업 → 복수 검색 → 결과 Document | 실제 작업 상태·오류·URL·근거 및 결과를 인가된 별도 창에 표시 |
PoC는 실제 서비스/격리 환경에서 검증한다. 테스트 외 Mock, 정적 화면 또는 UI 시뮬레이션으로 통과를 증명하지 않는다.
