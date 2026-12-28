# Hermes 기반 자기 확장 및 Dynamic Plugin

## 목표
AI 비서가 지속적인 제품 기능의 실제 부재를 발견하고 범용 실행/재사용만으로 요구를 만족할 수 없다면 RTX 5080 참조 환경의 Hermes 등의 개발 Agent를 통해 설계·개발하고 승인된 기능을 현재 사용자 업무창으로 제공한다. 개별 업무는 먼저 [범용 Agent Runtime](AGENT_RUNTIME.md)에서 해결하며, Excel 파일 생성 자체는 Viewer 개발 사유가 아니다. 기능이 없을 때 단순 불가 답변으로 끝내지 않되 자율 개발과 배포를 구분한다. 팀장 승인, 검증, 격리가 없으면 활성화하지 않는다. 코어 승인/인증/정책/감사는 자가 수정 대상이 아니다.

## Excel Viewer 사례
사용자 Excel 파일 첨부 → 파일 검증/권한과 작업 Context 확인 → Registry에서 Excel Viewer 검색 → 미구현이면 요구사항, 보안·파일 크기·기능 범위·테스트 계획 작성 → 승인된 독립 작업 공간에서 Hermes 개발 작업 접수 → branch/worktree/sandbox 생성 → 실패 테스트 우선 → 구현·unit/integration/UI tests·lint/build·보안 검토 → 사용자/팀장에게 결과, 변경 diff, 실제 검증 근거 및 rollback 보고 → 팀장 명시 승인 → 버전 고정 artifact 등록 및 활성 → 기존 Workspace에 Excel viewer Window instance 열고 사용자 파일 표시. Viewer 읽기 전용부터; 수식·매크로 실행 금지, 파일 내용은 인가된 사용자·작업에만 제공. 지원하지 않는 형식 또는 구현/검증/승인 실패 시 이유와 대안 표시. 완료 전 기능을 동작했다고 표현하지 않는다.
## 제안 구조
Plugin Registry: toolId, name, version, apiVersion, input/output schema, UI entry, permissions/capabilities, resource limits, artifact hash, source commit, dependencies, origin, signature/approvalRef, status. 독립 frontend Window component 또는 격리 iframe, local API/tool adapter. Core와의 단방향 검증된 계약만 사용; 동적 arbitrary eval/import 원칙적으로 금지. 로딩 전략과 배포 위치는 검증 전 후보.
Lifecycle REQUESTED → DESIGN → AWAITING_DEV_APPROVAL → BUILDING → TESTING → REVIEW → AWAITING_ACTIVATION_APPROVAL → REGISTERED/ACTIVE → DEPRECATED/REVOKED (FAILED 및 CANCELLED 가능). build/test는 제한 Sandbox, 네트워크/파일/credentials scope와 자원 quota. Quality Gate: unit, integration, API contract, security checks, UI test(Vitest/Playwright 후보), reproducible build, provenance/hash, error handling, rollback, 독립 운영. 검토 승인된 immutable artifact만 allowlist registry에 등록. 승인되지 않은 코드를 UI 또는 서버에 실행하지 않는다.
Queue가 장기 작업을 비동기로 처리, progress/cancel/timeout/failed, retry 전에 상태 대조. 업무에 필요한 코드, 테스트, 사용자 사용법, 실행/실패·한계를 승인된 저장소에 기록하고 Memory 후보로 재사용한다. 새 모델 가중치 학습이나 임의 self-modifying core가 아니다.

## 자기 확장 상세 설계 (D-029~D-031, 제안)

기능 확장은 모델 가중치 재학습이 아니라 **Knowledge Memory + Experience Memory + Capability Registry**의 축적이다. 기존 Registry의 capability 또는 범용 Tool/임시 실행 코드로 목표를 달성할 수 있으면 개발하지 않는다. 반복 실행이 필요한 Skill도 제품 Plugin과 구분한다. 기능의 개발, 실제 작업 실행, 운영 활성화는 서로 다른 작업이며 각 승인 범위를 준수한다.

| 성장 수준 | 범위 |
|---|---|
| Level 1 | 이미 등록된 Plugin/MCP Tool 조회·선택·실행 |
| Level 2 (이번 검토 목표) | 기능 부재 감지 → 독립 Plugin 설계·개발·검증·승인·등록 후 현재 사용자 요청 해결 |
| Level 3 | 기존 Plugin 오류 분석, 회귀 테스트, 개선 버전 제안·검증·승인·교체 |
| Level 4 | Core 아키텍처 및 Agent 실행 전략 개선 제안; 사람 주도의 별도 승인·개발·검증. AI의 무인 Core 수정은 허용하지 않음 |

### 구성 및 책임

[자기 확장 구성도](SELF_EVOLUTION.drawio)

- React/Vite Desktop Shell + Window Manager: 사용자의 대화, 파일 첨부 및 독립 창, 작업 상태와 Terminal 로그 표현. react-rnd 후보(xterm.js 로그 창 포함); Dockview 등 기존 후보와 비교.
- Spring Boot BFF 및 Local Knowledge Service: 요청 분류, Registry 조회, 사용자/Workspace Context, 승인/Job orchestration, UI Command 전송. 기존 SSH 연결 및 SSE 계약 유지.
- RTX 5080 참조 환경의 Local Execution Agent: Hermes Agent 호출/결과 변환, 격리 개발 Workspace, Git branch/worktree, Docker 후보, test/build·artifact 생성. Hermes는 Qwen/Ollama를 활용하는 개발 Agent 후보이며 실제 버전, 외부 비동기 호출 방식(CLI/SDK/API/adapter), 로그/완료 이벤트, 중단/복구는 PoC에서 확인한다. Hermes가 자체 승인 또는 배포 권한을 보유하지 않는다.
- Plugin Manager/Registry: 승인된 source commit, 검증 결과, artifact digest와 권한을 대조하여 등록/활성/해지/롤백. Capability 검색 및 Tool Registry와의 매핑. 동적으로 새 Window를 열 수 있는 Plugin Runtime을 제공한다.
- Sandbox iframe UI 후보: 메인 React bundle의 재빌드·서버 재시작 없이 버전 지정 artifact를 로딩한다. 배포 가능한 격리 origin, CSP, 제한된 sandbox, 허용된 postMessage schema 및 source/window 확인, 단기 file access grant를 사용한다. 임의 JavaScript를 Core origin에서 실행하지 않는다. Backend 작업이 필요하다면 별도 격리 실행이나 승인된 API adapter를 사용한다. 단순 iframe 자체가 전체 보안 격리를 보장하지는 않는다.

구조 예시(논리적 책임이며 기존 frontend/backend 모듈 구조를 대체하지 않는다):
```text
core/                    # orchestrator, window-manager, plugin-manager, agent-gateway
plugins/                 # excel-viewer, pdf-viewer, chart-viewer 등 독립 artifact/source
workspace/
  agent-development/     # 요청별 격리된 Git worktree 및 build/test 환경
```
Core와 Plugin의 경계 및 runtime 계약이 우선이다. 초기부터 모든 Viewer를 구현하지 않고, 먼저 기능을 생성·검증·등록·실행할 수 있는 기반을 검증한다. 위 디렉터리 및 기술은 후보이며 기존 공개 template 구조와 조율한다.

### Manifest 예시

다음은 논리적 예시이며 실제 URI, dependency, artifact 및 권한 계약은 PoC 후 확정한다.
```json
{
  "id": "excel-viewer",
  "version": "1.0.0",
  "name": "Excel Viewer",
  "apiVersion": "1",
  "entry": "/plugins/excel-viewer/index.html",
  "capabilities": ["file.preview"],
  "supportedExtensions": ["xlsx", "xls"],
  "permissions": ["file.read"]
}
```
위 entry는 논리적 위치이며 Core와 동일 origin에서 신뢰된 코드로 실행한다는 의미가 아니다. extensions는 후보이며 초기 .xlsx read-only부터 검증하고 .xls는 실제 지원 확인 후 선언한다. 실제 Manifest/Registry는 artifact hash, signature/provenance, source commit, dependencies, schema, limits, approvalRef와 상태를 함께 관리한다.

### 최초 요청의 재개와 사용자 경험

- 최초 Excel 첨부는 신청자/팀/Workspace·run/task ID와 접근 가능한 fileRef로 묶는다. 파일 자체와 원본 식별 정보를 공개 저장소, build log 또는 개발 Agent의 테스트 fixture에 복사하지 않는다. 개발은 합성/승인된 fixture만 사용한다.
- 오케스트레이터는 부족한 capability, 원요청, pending continuation을 저장한다. 개발 계획 및 승인 대기, 실제 진행/테스트/등록 상태와 취소를 표시한다. 장시간 개발은 202/jobId의 비동기 처리로 진행하고 대화 요청·HTTP 연결을 붙잡아 두지 않는다.
- 독립 Terminal popup은 실제 Hermes stdout/stderr 및 구조화 상태를 비밀 제거 후 스트리밍한다. 사용자에게 성공을 미리 표시하거나 가짜 log를 생성하지 않는다. 상태는 기존 SSE/승인·Task API를 사용하고 PTY 실시간 스트림은 인증 WebSocket 후보이다.
- 검증과 팀장 승인 이후 Plugin Manager가 버전 고정 artifact를 활성화하면, 오케스트레이터가 최초 작업을 재개한다. 현재 소유권, 파일 접근, 승인 유효성, 해당 Workspace 및 활성 버전을 다시 검증하여 OPEN_WINDOW UI Command를 보낸다. 원래 업무창에서 실제 사용자 Excel을 읽기 전용 표시하고 사용자가 결과를 확인한다. 새 요청/새로고침/메인 서비스 재배포 없이 재개하는 것이 목표이다. 재접속 시 상태 조회 및 안전한 결과 복원, 만료·취소·권한 철회 시 재개 중단, 중복 이벤트로 창이 중복 생성되지 않도록 한다.
- 최소 Viewer: 시트 선택, 실제 셀 값과 행/열 표시, 큰 문서 제한 및 오류 안내. 매크로·수식·외부 링크를 실행하지 않고 저장된 표시값이 가능한 범위에서 표현한다. 서식/차트/수식 재계산/편집/저장 등 Excel 완전 호환은 초기 범위 밖이며 지원 범위를 명시한다.
- 검증 실패/Agent timeout/승인 반려/등록 또는 로딩 실패 시 상태와 대안, 재시도 조건을 표시한다. 승인되지 않은 코드는 실제 사용자 파일로 실행하지 않는다. 신규 버전 문제 시 비활성화·이전 승인 버전으로 rollback 또는 안전한 미지원 상태로 전환한다.

### 승인과 격리

개발 계획 승인과 활성화 승인을 분리한다. AI/Agent가 생성·수정·테스트할 수 있는 범위는 승인된 격리 Workspace이며 Core 인증/승인/감사, 운영 데이터, 권한 부여, 운영 배포를 직접 수정할 수 없다. 정확한 commit과 digest/권한/검증결과에 활성화 승인을 묶고 변경 시 재승인한다. Sandbox에는 host root, Docker socket, 운영 credential, 광범위 host mount, 불필요한 egress를 제공하지 않는다. 의존성 라이선스/취약점(SBOM 후보), 리소스 제한, 파일 검증(압축 팽창/크기/형식) 및 cross-user isolation을 확인한다. 등록된 개발물도 승인된 업무 저장소에만 보관하고 공개 가능한 제품 문서와 분리한다.

### RTX 5080 검토 및 제한

16GB VRAM/64GB system RAM 참조 PC (기존 32GB에서 갱신)에서는 단일 개발 작업 Queue부터 검증한다. LLM 추론과 Hermes의 반복 코드 생성/테스트, Node build, Docker/브라우저 등 CPU/RAM·스토리지 부하도 측정한다. 사용자 질문/작업 접수는 별개로 보존하며 개발 작업과 대화 추론이 GPU를 동시에 무제한 점유하지 않게 슬롯/우선순위/quota를 관리한다. 간단한 Viewer 및 기존 라이브러리 활용은 유력한 PoC 범위이나 모델의 실제 코드 품질, 도구 호출 안정성, 소요 시간/성능, Hermes 자동 호출·완료 연동 및 병렬 처리량은 아직 검증하지 않았다. 복잡한 기능의 자동 개발 및 무인 Core 수정은 초기 보장 범위가 아니다.

관련: [확장 API](../api/EXTENSION_CONTRACTS.md), [확장 검증](../delivery/EXTENSION_TESTS.md), [로드맵](../delivery/ROADMAP.md), [기억](../ai/MEMORY.md).


## 추가 구현 난점 및 보완 후보
Core(인증·승인·업무 Scheduler·Memory Manager·Audit·Tool/UI Command 검증)는 보호 영역으로 둔다. Excel/PDF/Image/Log Viewer, API Tester, DB Explorer 등 기능별 Plugin은 검증된 SDK/Manifest/API에 의존한다. 기능 추가가 반드시 핵심 React/Spring Boot 서비스의 수정·재배포로 이어지지 않도록 Plugin 격리/등록/활성화 구조를 검토한다. AI가 새 Tool을 제안해도 등록 버전·호환 API, 의존성 충돌, CSP/iframe 등 안전한 로딩 방식, 잘못된 코드 차단, CPU/RAM quota, 권한, artifact 무결성, Rollback 및 복구를 실제 테스트한다. 화면 표시 실패 시 재활성화하거나 임의 배포하지 않고 대안/현재 상태를 보고한다. 신규 기능의 사용 방법 및 테스트 증거를 지식 후보로 정리하고 [Skill 인증](../ai/GROWTH_EVALUATION.md)과 연계할 수 있다.

## 일반 실행과 자기 확장의 경계 (D-042)
제품 개발과 업무 수행을 분리한다. 일반 목표 해결용 임시 Python 등은 제한된 작업 공간에서만 정책에 따라 실행하며 제품 Git/빌드/배포/Registry에 영향을 주지 않는다. 새 Viewer를 명시적으로 요청하거나 승인된 실행 환경으로도 해결할 수 없는 영구 기능이 필요할 때만 별도 개발 승인과 활성화 승인을 거친다. D-013, D-029의 Excel Viewer E2E 및 Level 2 자기 확장 목표는 유지하되 모든 미등록 업무에 적용하지 않는다. Hermes는 일반 실행 엔진 후보와 개발 엔진 후보 모두 가능하나 실행 권한 및 Workspace를 분리한다.

## 공통 Window/Tool Host 계약
신규 Plugin은 [Tool SDK](../ui/MULTI_WINDOW_TOOLS.md)의 manifest/version/instance lifecycle, authorized data binding, error/resize/selection/suspend/dispose 및 host message schema를 재사용한다. Free-floating WindowFrame은 Core가 소유. 일반 업무별 UI를 새로 개발하지 않고 기존 actual result Viewer/다운로드를 사용한다. Plugin이 사용자 창/UI Core/권한을 직접 제어하거나 임의 HTML/JS 로딩 금지.

## Mini App과 제품 Plugin의 경계
[D-055 Mini App](MINI_APPS.md)은 사용자 업무용 재사용 앱 후보로서 공통 Registry/검증/활성화/격리 Host를 재사용하되 개인 기본 소유권 및 앱별 version을 가진다. 모든 앱을 제품 공통 Plugin이나 Core build로 취급하지 않는다. 단순 정적 앱은 전용 상시 backend/LLM 불필요, 앱 승격 및 공통 Plugin 확장은 별도 승인. 개발/preview/활성화/공유를 분리한다.
