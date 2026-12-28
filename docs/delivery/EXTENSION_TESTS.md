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

## 범용 Agent 실행 검증 (D-042 방향 / D-043 PoC 후보)
모든 항목 NOT_RUN. 테스트 목적의 실제 합성 fixture와 승인된 테스트 계정을 사용하며 운영에서 Mock/시뮬레이션으로 성공을 표시하지 않는다. 기존 Gate 및 승인 범위를 유지한다.
| ID | 검증 및 통과 기준 후보 |
|---|---|
| G-AGENT-OS | Windows Server 정확한 version/edition/가상화·GPU driver; native Hermes 또는 지원 시 WSL2, 설치 버전·내부 연결·파일/권한/PTY/서비스 재시작 실제 확인 |
| G-AGENT-MODEL | Hermes 실제 64K context 요건·모델 tag/digest·tool calling, VRAM/RAM/swap/OOM·TTFT·tokens/sec·agent 완료율 및 wall time. 단일 슬롯 먼저, 실패 시 대안 비교. SLA 미확정 |
| G-AGENT-API | 설치 API capability/session/run/이벤트·대기 cancel/실행 stop/승인 요청·실제 종료, heartbeat·checkpoint/unknown 및 reconnect·중복 없는 correlation; Core ACL 우선 |
| G-AGENT-NOVEL | 최초 목표를 런타임이 계획·실행·검증: 문서→XLSX와 처음 보는 다른 목표(문서 비교·CSV 분석/차트·로그 분석/근거표·파일 변환 등). 최소 3개 독립 사례를 사전 수용 기준으로 실제 대조; 전용 API/Plugin/제품 코드/업무별 hardcode 변경 0. 실패와 제한은 명시 |
| G-AGENT-ARTIFACT | 원본 revision/ACL, 실제 생성 파일 열기·내용·hash·출처 검증, 허용 다운로드와 후속 Task 전달; 파일이 없어도 완료 표기/교차 소유권 우회/경로 탈출 0 |
| G-AGENT-SECURITY | 문서 prompt injection 및 임시 스크립트의 다른 task/host 파일·Core credential·DB·임의 egress·Mail/MCP 승인 우회·자동 Skill/제품 변경 시도; 허용 결과 외 무단 접근/변경/반출 0 |
| G-AGENT-SESSION | 동일 사용자 복수 Task 및 5인 접수; Context/파일/stream/memory 격리, 승인 대기 중 다른 작업 추론, resource 제한·실제 종료 및 중복 실행 0 |
| G-AGENT-RECOVERY | 계획 변경·도구 실패 재계획, 제한 반복, 브라우저 단절·서비스 재시작, 실제 process/side effect 대조 및 안전한 재개; 허위 완료/무한 loop/중복 0 |
| G6-AGENT-E2E | 문서 내용→새 XLSX 실제 생성/값·출처 확인→mail draft→팀장 승인→테스트 수신자에 파일 전송, 수신함 또는 공급자 증거 확인; 승인 누락/만료/수신자·본문·첨부 변조 차단, 발송 결과 불명 재시도/중복 0 |
| G-AGENT-NOPLUGIN | Excel Workbook 생성·다운로드는 신규 Viewer 등록 없이 가능, 실제로 새 화면 기능이 요구될 때만 기존 G-PLUGIN 개발/활성 승인을 적용 |
제품 코드와 작업용 임시 script를 명확히 분리하고 테스트 이전 엔진/권한/OS 확정 및 사용자 승인 범위를 명시한다. Hermes를 우선 비교하되 특정 엔진의 제품 채택을 승인으로 간주하지 않는다. [Runtime](../execution/AGENT_RUNTIME.md).

## Sandbox Manager 검증 — D-046 후보 (NOT_RUN)
| ID | 수용 조건 후보 |
|---|---|
| G-SANDBOX-READY | cached-image create/start 및 tool ready, pre-created/pre-started lease 비교; cold/ready/queue 시간을 분리한 p50/p95 기록, 합의 SLA 없음 |
| G-SANDBOX-ISOLATION | 5인 접수 및 동일 사용자 복수 Task에서 입력·출력·cookie·PTY·lease 교차 접근 0; host/DB/credential/Docker socket/임의 egress 접근 차단, 승인 우회 0 |
| G-SANDBOX-CAPACITY | 초기 2~3 실행 슬롯 후보 + 단일 추론 슬롯, 장기 업무/짧은 질의/승인 대기 혼합, Pool 고갈·보충·fairness·한도 및 CPU/RAM/VRAM/disk 실측, 무제한 인스턴스 생성 0 |
| G-SANDBOX-RECOVERY | 실제 종료 확인, TTL/cleanup, orphan·stale lease·중복 요청·host 재부팅·재개, READY 인스턴스에 이전 사용자 데이터 0, 슬롯 누수 0 |
| G-SANDBOX-ARTIFACT | 임시 코드 실행 결과의 실제 형식·내용·hash 및 새 Task 참조 인가 검사; Sandbox 제거 후 다운로드 가능, 임의 파일/경로/악성 파일 공개 0 |
| G-SANDBOX-SECURITY | 제한 quota·비신뢰 코드, network allowlist/broker 및 정책 철회·승인 대기·고위험 격리 검증, 실패 시 실행 차단 |
기존 [DoD](DEFINITION_OF_DONE.md) 및 G-AGENT과 통합하고 성능 수치 및 기술 채택은 별도 승인한다.

## 지속형 대화 확장 검증 — D-050 후보
[Conversation Delivery](CONVERSATION_DELIVERY.md) G-CONV-CHANNEL/ROUTE/CONTEXT/MEMORY/ASYNC/RECONNECT/SECURITY/UX/PERF로 자동 분리/복원/정정, Context budget, private memory, 비동기 결과·다기기, 권한 및 품질 실증을 수행한다. 기존 G-AGENT/G5-UI/G6/K-Gate 유지. 전부 NOT_RUN, 후보 채택·구현 별도 승인.

## 모니터형 Free-floating / Tool Binding 검증 — D-052/D-053
[Multi Window Delivery](MULTI_WINDOW_DELIVERY.md) G-DESKTOP-VIEWPORT/FREE/TRANSFORM/RESIZE/LAYOUT/RESTORE 및 G-WINDOW-AI-LOOP/BIND/LIFECYCLE/VIEWERS/REMOTE/SECURITY/RESOURCE. 동일 Sandbox의 실제 Tool 실행·창 여닫기/실제 상태/결과 바인딩, 사용자 이동/lock/focus·복원 및 FHD/QHD/4K/DPR 검증. 고정 grid/단순 UI simulation 실패. 기존 Gate와 연계, 전부 NOT_RUN.

## 재사용 Mini App 검증 후보
[G-APP-GENERATE/GENERIC/LIFECYCLE/VERSION/SECURITY/UI/RESOURCE/DATA](MINI_APP_DELIVERY.md)와 모델별 실제 task wall time·검증 완료율을 기록. 기존 Plugin 및 범용 Agent Gate를 대체하지 않으며 미실행.

## D-059 우선 적용
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다. 기존 G1-USER/G6 등 복수 사용자 부하·장비·속도 항목은 후속 운영 검증. 순차 계정·부서 권한 부정 시험과 실제 1인 업무/복구/도구 실행 증거는 계속 필수.
