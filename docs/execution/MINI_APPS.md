# 대화 기반 Mini App 생성 및 운영 설계

> D-055 PROPOSED / D-056 OPEN · 2026-12-29 · 설계 후보이며 모든 검증 NOT_RUN. 실제 구현, 운영 배포 및 기술 채택은 별도 승인 대상이다.

## 목표와 범위

사용자가 대화로 업무용 도구를 요청하면 AI가 요구사항을 구체화하고 독립 Sandbox에서 실행 가능한 앱을 개발·테스트·검증하여 Window Manager의 실제 작업 창에 표시한다. 승인된 앱은 사내 영속 저장소에 저장하고 차후 대화에서 찾아 실행한다. 사용자별 임시 도구와 재사용 가능한 앱을 제품 Core 변경 없이 생성할 수 있어야 한다. 배송비 계산, 단위 환산, CSV 검증·변환 등은 기능을 미리 하드코딩할 대상이 아닌 범용 개발/실행 체계의 검증 사례이다.

[구성도](../architecture/MINI_APPS.drawio)

| 구분 | 사용 목적 | 수명 |
|---|---|---|
| Task Artifact | 일회성 보고서/계산 결과/스크립트 | Task 정책 및 보존 기간 |
| Mini App | 요청자가 생성·반복 실행하는 독립 업무 앱, 개인/승인된 공유 범위 | 앱/버전/권한/보존 정책 |
| Dynamic Plugin | 제품 공통의 Viewer/Tool/Capability 확장 | 별도 제품 개발·활성화 승인 및 호환성 |
| Core 변경 | 인증, 정책, Scheduler, 데이터 구조 등 제품 변경 | 사람 주도 제품 SDLC |

Mini App은 Dynamic Plugin의 공통 SDK·artifact·검증·activation 인프라를 재사용하되 별도 Scope와 카탈로그 종류를 둔다. Mini App이 새로운 Core API·React component 또는 제품 배포를 매번 필요로 하지 않는다. 일회성 단순 계산은 기존 범용 Agent로 해결하고, 반복 사용이 명시된 경우 앱 후보로 전환한다. 제품 전역 Tool로의 승격은 별도 Plugin 심사이다. 사용자 요청의 앱 생성은 임의 운영 배포 허가가 아니다.

## 앱 유형과 실행 경계

| 유형 | 구조 | 제약 |
|---|---|---|
| Static | HTML/CSS/JavaScript 또는 승인된 template으로 build한 정적 bundle | 브라우저에서 계산·검증 수행. 앱마다 상시 Container/모델/서버 process를 생성하지 않는다. 기본 외부 네트워크·Core credential·파일/DB 접근 금지 |
| Capability-backed | 정적 UI + 허용된 Host SDK 호출 (예: 사용자 선택 CSV, 승인된 계산 Worker) | 입력/출력 schema, 서버 측 ACL·quota·승인, 사용자 중재 파일 선택, 권한 제한. 임의 URL/API proxy 금지 |
| Managed runtime | 실제 서버측 실행이 필요한 앱의 제한된 on-demand Worker와 영속 데이터 | 별도 위험 평가·승인, tenant 격리, 실행/메모리/timeout/DB·네트워크 제한. 사용자 임의 서버 daemon 배포 및 운영 DB 직접 연결 금지. 구현 필요성 검증 후 채택 |

Static은 배송비 계산과 같은 순수 업무 로직의 우선 후보이다. 앱 로딩/입력/계산은 AI 호출 없이 작동하며 LLM은 생성·수정·자연어 실행 요청 시에만 필요하다. 16GB VRAM 모델 메모리와 앱 저장·실행 자원은 다르다. Static 앱에서도 무한 loop/과다 렌더링/큰 파일 등 브라우저 자원 제한 및 강제 창 종료 방안을 검증한다. UI와 Worker를 구분해 모든 앱을 상시 컨테이너로 유지하지 않는다.

## 생성·검증·저장 흐름

- 사용자 명령 → 기존 카탈로그 및 권한 검색 → 저위험 재사용 앱 필요성 확인 → 요구사항·계산 규칙·예외·실제 데이터를 사용자에게 확인 → 개발 계획 및 승인 정책 확인. 요금 정책의 근거를 확보하거나 사용자가 직접 입력하도록 하며 AI가 실제 배송 요율을 추정해 확정하지 않는다.
- Scheduler가 Dev Task/attempt를 발급하고 Sandbox를 할당한다. Agent Runtime이 승인된 scaffold, 파일 작성/명령 실행, 테스트 도구를 사용한다. 모델은 Core DB·Docker socket·배포 key를 보유하지 않는다. 개발 진행은 Terminal/Code/Diff/Preview 창과 실제 로그/테스트 결과에 연결한다.
- 실패하는 business rule test를 먼저 작성한다. 최소 구현 → unit/property·boundary·invalid input·UI browser·security 검증, 실제 build, dependency/라이선스/취약점 및 artifact 무결성 점검. 모델의 성공 선언이 아닌 exit code, test report, 실제 브라우저 결과를 증거로 사용한다. 실패 원인에 따라 제한된 수정 loop, timeout/횟수 초과 시 보고한다.
- 검증된 draft bundle은 별도 격리된 origin에서 요청자만 미리보기. 미검증 JS를 Core origin에 표시하지 않는다. 앱 사용 범위/입력 데이터/권한/테스트 증거/미검증 조건 공개, 팀장 activation 승인 요청. 승인 전 draft는 private·short-lived이며 운영 Catalog에서 검색하거나 다른 사용자가 실행할 수 없다. 위험 기능은 draft 실행도 별도 승인한다.
- 승인 서비스가 정확한 source revision·compiled bundle hash·manifest·scope·test report를 확인하고 immutable version을 등록하며 활성 포인터를 원자적으로 전환한다. 현 요청 Task의 continuation 및 origin turn/workspace를 복원하고 OPEN_WINDOW를 발행한다. UI ACK와 실제 앱 ready/health를 별도 확인한다.
- 이후 “배송비 계산기 열어줘” → 사용자 권한 내 App Registry 검색 → 활성 version 조회·launch grant 발급 → 기존 Mini App Host Tool을 새 Window instance로 실행. 개발 재수행 및 LLM 재생성 불필요. 복수 앱/instance, 사용자별 값 격리, 닫기·재열기 및 접속 복원을 지원한다.
- “조건을 추가해줘” → 기존 approved version은 고정, 새 branch/revision에서 수정·회귀 테스트·재승인·활성화, 이전 approved version rollback. 영향을 받는 기존 창은 version pin 유지 또는 정책에 따른 재실행 안내. revoke/보안 오류는 기존 grant 무효화 및 실행 중지.

Lifecycle 후보: REQUESTED → AWAITING_DEV_APPROVAL → BUILDING → TESTING → DRAFT_READY → AWAITING_ACTIVATION_APPROVAL → ACTIVE. FAILED/CANCELLED/REJECTED/REVOKED/ARCHIVED 별도. 개발 Task와 App/version/instance 상태를 분리한다. 개발 Task의 완료 또는 Sandbox 회수·창 닫기는 앱 삭제가 아니다. 승인되지 않은 앱이 ACTIVE가 되지 않으며 publish/재시도는 idempotent.

## 서비스 및 저장 모델

기존 Spring Boot Core feature의 MiniAppService/Application Catalog와 Plugin Manager/Artifact Manager 연계로 시작한다. 별도 서버/마이크로서비스를 앱 수만큼 만드는 구조 금지. 구현 후보 Port: createDraft, saveRevision, recordValidation, requestActivation, activate, findAuthorizedApps, launch, grant/revoke, rollback, archive. Core가 인가와 상태 전이를 담당한다.

| 객체 | 핵심 속성 / 제약 |
|---|---|
| app | orgId, appId, ownerId, title, purpose, appKind, currentActiveVersionId, lifecycle, createdAt; org 복합 FK 및 owner ACL |
| app_version | appId, versionId, revision, sourceRef/sourceHash, buildArtifactRef/digest, manifest, SDK version, validationRef, policyVersion, status; immutable approved version, unique app+version |
| app_permission | org/app/subjectType/subjectId, VIEW/RUN/EDIT/MANAGE/SHARE, validity; 기본 private, 팀/전사 공유 별도 승인 |
| app_activation | app/version, scopeHash, approver, approvalRef, evidenceRef, activatedAt/revokedAt; 정확한 version 및 policy 연결 |
| app_instance | user/workspace/window/version, launch grant reference, state/schema revision, openedAt/closedAt; Window Manager와 binding |
| app_data | org/app/user 또는 명시 shared dataset, schemaVersion, revision, retention, size; 별도 opt-in, 저장 필요성/암호화/ACL 확인 |

App 및 version metadata는 PostgreSQL 후보, source·manifest·build/test assets는 비공개 사내 Git/object/file artifact 저장소 후보. source와 배포 bundle을 분리하며 hash로 연계한다. Sandbox 임시 디스크나 public repo가 정본이 아니다. GCP BFF는 인가된 전송만 중계하고 생성된 소스/업무 데이터를 영구 보관하지 않는 기존 경계를 유지한다. 허용 origin artifact 전달 경로 및 cache/만료·회수·backup/restore를 검증한다. TTL/draft 청소, 승인된 앱 및 백업 보존/삭제, 버전별 data schema migration과 rollback 정책을 정의한다. DB/검색은 권한 범위 안의 이름/설명/태그로 검색 가능하며 앱 원본·입력·사용 이력을 자동 벡터 학습하거나 타 부서에 공유하지 않는다.

## Window Host 및 보안

하나의 승인된 범용 Mini App Host Tool이 모든 종류의 approved App 버전을 render한다. manifest에는 appId/version, entrypoint/asset digest, app kind, SDK compatibility, declared capabilities, input/output schema, preferred/min bounds, resource limits 등을 포함한다. 현재 Free-floating Window Manager에서 동일한 OPEN/FOCUS/RESIZE/MINIMIZE/CLOSE와 ACK/binding contract를 사용한다. Window geometry는 Core 소유, 앱은 임의 UI 명령이나 다른 창 접근 불가.
- Core와 분리된 untrusted-content origin 및 sandbox iframe 정책, restrictive CSP, 외부 요청/폼/탐색/popups/download 등 default deny. allow-scripts와 allow-same-origin의 무분별한 결합 금지. OAuth/session cookie/secret 전달 금지. postMessage는 expected source/instance/grant/schema/허용 action 검증, opaque origin 특성을 고려하고 정보 누출 방지. iframe만으로 모든 공격 격리를 보장하지 않는다. 실제 브라우저에서 권한 변경 및 앱 복사/악성 bundle을 시험한다.
- app version 및 hash 검증·short-lived authorized launch/asset grants·권한 철회·active version lookup. UI token은 운영 API 범용 인증권이 아님. 정적 asset 공개 URL, 캐시 무단 재접근, path traversal, XSS, credential 접근 및 cross-app/user data leakage를 부정 시험한다.
- 앱 내부 숫자/입력값의 저장은 사용자가 의도한 경우 검증된 per-user data broker를 통해 수행한다. 기본 ephemeral 입력; persistent data는 schema/retention/ACL을 명시한다. localStorage를 사용자별 권한 경계로 의존하지 않는다. 타 사용자 공유 및 외부 송신·파일 쓰기·DB 변경은 별도 정책/승인.
- 미검증 개발 code는 허용 Sandbox 밖에서 실행하지 않는다. 의존성은 고정된 allowlist/base image 우선, 외부 package/network 추가 승인. 앱의 직접 Core 수정, 계정/권한 생성, secret 조회, self-activation 금지.

## RTX 5080 모델 후보 및 실측

RTX 5080 16GB VRAM + 64GB system RAM 기준. System RAM은 CPU offload와 개발 환경에 여유를 주지만 VRAM을 늘리지 않는다. Ollama 하나의 공유 inference queue를 유지하며 대화/개발모델의 동시 상주를 기본으로 강제하지 않는다. 기존 Qwen 일반 모델과 코드 전문 모델을 실제 업무 완료율로 비교한다.

| 후보 | 역할 | 검증 주의점 |
|---|---|---|
| Qwen3.5 9B | 일반 대화 + 소형 앱의 tool-calling/code loop 우선 비교 | 모델 태그·tool-call schema·실제 context·양자화·품질 확인 |
| Qwen2.5-Coder 14B | 코드 작성/수정 특화 비교; Ollama 기본 tag 약 9 GB | 32K 공시 context는 기존 Hermes 64K 후보 요구를 충족하지 않음. Core의 제한 Coding Worker 또는 코드 생성 adapter로 시험, 직접 Hermes 채택 금지 |
| Qwen3-Coder 30B | 어려운 개발의 선택적 비교 | Ollama 기본 tag 약 19 GB로 VRAM 초과. CPU offload/다른 quant 및 실제 latency·품질 시험 후에만 사용 |

공시 파일 크기는 KV cache, runtime 및 실제 총 VRAM/RAM 사용량이 아니다. 더 큰 모델이 단일 서버의 항상 활성 기본 모델이라는 가정 금지. [Inference](../ai/INFERENCE.md)의 64K Hermes 호환 조건과 기존 4K/8K/16K comparison, 한 슬롯부터 검증, runtime context 제한 준수. 필요 시 Core가 작은 단위의 파일/테스트 결과만 전달하고 수정을 반복하는 제한 Agent loop를 대안으로 평가한다. 외부 모델/전송 자동 fallback 금지. 모델·설치 버전·quant·actual tokens/s·TTFT·VRAM/RAM·offload·빌드/유효한 test 결과와 총 완료 시간·이용자 대기 시간을 기록하며 실측 전 시간·품질 보장 금지.

공식 참고: https://ollama.com/library/qwen3.5 , https://ollama.com/library/qwen2.5-coder , https://ollama.com/library/qwen3-coder .

## 배송비 계산 앱 예시 및 인수

사용자가 확정하거나 인가된 정책에서 가져온 지역/중량·수량·무료배송 기준·추가요금·반올림/통화·적용일 및 예외를 구조화한다. 실제 사내 요율 없는 합성 fixture를 테스트한다. 금액 계산은 결정론적 코드로 수행하고 비정상 입력(음수, 빈 값, overflow, 경계값), 할인 규칙 및 합계의 정확성을 검증한다. 사용자 요구가 변경되면 version을 새로 만들고 이전 버전은 승인 전까지 유지한다. 실제 요율 적용을 검증하지 않은 앱은 업무 정책에 맞는 계산기로 선언하지 않는다.

동일 generic workflow에서 CSV 필드 검증/단위 변환 등 별도 사례를 최초 요청으로 개발·등록·재실행하여 사례별 Core 변경 0을 확인한다. 기존 Dynamic Plugin E2E와 별도 비교, 범용 Agent 인수 조건을 축소하지 않는다. [Mini App 검증](../delivery/MINI_APP_DELIVERY.md).
