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

## G-PLUGIN 세부 수용 기준 (D-029~D-031)

| 테스트 ID | 실제 검증 | 통과 기준 |
|---|---|---|
| G-PLUGIN-HERMES | 실제 5080에서 Hermes job 호출/로그/완료/취소/timeout | correlation 일치, 실제 결과 확인, 취소 후 자원 회수, 실패를 완료로 표현하지 않음 |
| G-PLUGIN-MISSING | 빈 Registry에서 새 Excel capability 요청 및 재요청 | 부재 감지, 개발 계획·승인 대기, 동일 요청 중복 Job 없음 |
| G-PLUGIN-BUILD | 합성 Excel fixture로 TDD, lint, unit/integration/UI, security/dependency, build | source commit·report·artifact digest 일치, 실패 시 등록 금지 |
| G-PLUGIN-APPROVE | 개발 승인 누락, 활성 승인 누락/반려/만료, digest/권한 변경 | 미승인 작업/활성 0, 변경 시 재승인 |
| G-PLUGIN-RUNTIME | 독립 artifact 배포와 sandbox iframe/host 메시지 | Core 메인 bundle 재빌드/재시작 없이 새 창 로딩, 임의 origin/message/권한/코어 접근 차단 |
| G-PLUGIN-RESUME | 최초 첨부 파일, 승인 대기, 재접속, 중복 이벤트, 다른 사용자 접근 | 동일 Workspace에 승인된 Viewer·원래 문서의 실제 표시; 중복 창/누출 0, 만료/취소 재개 차단 |
| G-PLUGIN-EXCEL | 다중 sheet·한글·셀 값, 비정상/대용량/압축·매크로·외부 링크 | 실제 값과 대조, 지원 범위 및 오류 표시, 매크로/외부 링크/수식 실행 없음 |
| G-PLUGIN-ROLLBACK | 신규 artifact 오류, 활성 버전 롤백/폐기 | 이전 승인 버전 혹은 미지원 상태, 실패한 코드 실행 금지 |
| G-PLUGIN-RESOURCE | LLM 대화 + 1개 개발 작업, 다수 대기/취소 | VRAM/RAM/CPU/디스크/시간 기록, OOM·슬롯 누수/사용자 혼입 0; 목표 SLA는 실측 후 승인 |
| G-PLUGIN-REUSE | 같은 capability의 다음 요청 | 활성 호환 Plugin 재사용, 필요 없는 빌드 0, 승인·권한 유지, code/test/사용법/검증 이력 및 경험 후보 추적 |

모든 항목 NOT_RUN. test fixture는 운영 파일과 분리하며 실제 원요청 E2E는 승인된 테스트 파일로 수행한다. 자세한 동작은 [자가개발](../execution/PLUGINS.md) 참조.


## 추가 상세 수용/검증 시나리오 — NOT_RUN
확정 요구의 상세 수용 후보와 아직 채택되지 않은 확장 아이디어의 PoC 후보를 구분한다. 수치는 실측 후 확정하고 아래 항목은 구현 완료를 의미하지 않는다.

| 검증 | 대상/통과 조건 |
|---|---|
| G1-USER-5 | 서로 다른 사용자 5명과 한 사용자의 여러 대화/브라우저; 사용자·Task·prompt·결과·stream 매핑 오류/접근 누출 0 |
| G6-SCHED | 장기 Tool/승인 대기 중 다른 짧은 질의 진행, 안전한 step 경계에서 긴급 Task 전환, checkpoint 재개, starvation 방지, task/inference/execution 대기 분리; 실제 장비 실측 |
| G6-CONFLICT | 동일 소스/파일/서비스/DB 변경 요청의 독립 작업 공간과 충돌 검증; 같은 장애 연결 시 자료·결과 ACL 유지; 중복 및 위험 무승인 변경 0 |
| G6-RECOVERY | 화면 닫기 및 연결 끊김과 Task 취소 구별, 저장된 Task 상태/replay/재조회, lease·멱등 및 실패 시 결과 재확인; P1 임시 기록 예외 구분 |
| G5-UI-VISUAL | Conversation이 독립 창, 문서/이미지/표/차트 등의 업무 결과 Tool이 동시 표시, 다중 인스턴스 분리, Command Bar는 Canvas Zoom 및 최대화와 독립 |
| G5-UI-INTERACTION | 선택 행/셀/문서 영역의 Context 정확성, 권한/버전 변경 및 모호한 선택 처리, 사용자 drag/resize와 AI 명령 충돌 처리, AI Cursor 실제 대상 확인 |
| G5-UI-STATE | world↔viewport 좌표 변환과 확대/축소 후 이동·크기 조절, 업무 전환 및 복구, 잠긴 창 Auto Layout 보호/Undo 후보 검증, 닫은 창의 업무 지속 |
| G5-UI-COMMAND | 스키마 위반·다른 Workspace/instance·arbitrary code·이벤트 순서 중복/버전 충돌 거부, 렌더러 실패 결과 확인 |
| G-PLUGIN-SAFE | Plugin DI/API/권한·의존성/오류 격리, 테스트 및 승인된 immutable artifact만 활성화, 복구·호환 실패 처리 |

추가 아이디어 PoC 후보(제품 채택 및 구현 승인 필요):
- G-CONTROL/ROUTER: Runtime/모델 변경 시 제품 상태·인가 유지, 외부 모델 반출 정책 미승인 시 호출 0, 모델 부하 및 fallback, 역할별 Context 격리.
- G-GROWTH: 동일 시나리오 Regression Test, Feedback/Decision Memory 출처·충돌·검토·철회, Skill 버전 교체/인증 실패, 인간 승인 경계, 지표 산식·실제 증거 확인.
- G-PROACTIVE: 승인된 일정·구독/위임 scope·만료·철회·중복 방지, 백그라운드 처리의 긴급/일반 업무 영향, 공식 지식 자동 수정 및 무승인 발송/변경 0.

## 성장형 AI 팀원 및 통제 검증 (추가 후보, NOT_RUN)
| Gate/ID | 검증 | 통과 기준 |
|---|---|---|
| G3-MEM-VECTOR | 원본 문서와 기억 단위 분리, 한국어/영문/혼합 벡터·키워드·Hybrid | 고유어·숫자 보존, Recall@K/근거 일치율/지연/토큰 비용 기록, ACL 위반 0; 기준은 사전 합의 |
| G3-MEM-INDEX | 증분 변경, 삭제, 접근 철회, embedding model/dimension 변경 | 현재 revision만 검색, 권한 철회 즉시 차단, 재색인·복구 가능 |
| G4-ONBOARD | 빈 사내 기억 상태에서 신입에게 교육 | 불명확한 회사 지식 단정 금지; 교육→후보→검토→다음 세션 활용 |
| G4-PERSIST | 서비스 재시작/LLM 교체 | Persona version 및 승인된 기억·근거 유지, 무단 모델 재학습 없음 |
| G4-LIFECYCLE | remember/recall/revise/forget/reinforce/verify/consolidate/promote | 중복·상충·실패/철회·잘못된 기억·정정/rollback 검증; 미승인 후보 활성화 0 |
| G4-REFLECT | 성공·실패·피드백의 경험 후보, 절차/Skill 후보 | 근거와 실패 조건/검증/한계 보존, 승인 없는 Skill 활성화 0 |
| G4-LANGUAGE | 한국어 입력/보고/문서/승인, 내부 영문/원문/JSON 표현 | 의미/고유어·조건·출처 보존, 다국어 검색/속도/토큰 비교, 내부 표현이 권한 변경하지 않음 |
| G4-GROWTH | 사전 정의된 반복 업무 세트 및 신규 질의 비교 | 정확도·업무 성공·재발·재사용·사람 개입·recall 지연과 비용 측정, 실패 포함 한국어 보고 |
| G4-INSPECT | 관리자 상세/Trace/Correction/Rollback | ACL·출처/검토/버전·감사, 일반 사용자에게 개인/관리 기억 누출 0 |
| G6-AUTH-BYPASS | Slack 평문 승인, 비팀장, 모델 prompt, Hermes 직접 credential, 만료·변경된 계획, 승인 장애 | 무단 실행 및 자가 권한 승격 0, denied 이유 감사 |
| G6-TEAMWORK | 실제 인증된 Bot thread/DM/메일 및 조직 담당자·대체 담당자 연계 | 중복/루프/오발송·권한 외 공유 0, 업무별 correlation 및 한국어 보고 |
| G-INFRA-MEM | 로컬 32GB/16GB 참조 환경에서 추론+embedding+worker+DB, 캐시 다운 및 DB 복구 | OOM·기억 유실 여부, peak RAM/VRAM/latency 및 부하 기록; 선택적 Redis 장애로 정본 유실 0 |
실제 회사 데이터보다 승인된 테스트 자료를 사용한다. 평가 후보, 모델 버전/해시, 정책 버전, 검색/생성 p95, recall·정확도 분모를 기록하고 승인을 거쳐 목표값을 고정한다.
