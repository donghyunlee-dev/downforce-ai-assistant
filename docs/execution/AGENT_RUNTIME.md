# 범용 Agent Runtime — 실행 중심 기준선

> D-042 확정 제품 방향 / D-043 설계 후보 / D-044 미결. 실장비 및 E2E 검증 NOT_RUN. 이 문서는 업무별 전용 기능 개발을 전제로 해석하던 기존 표현보다 우선하며 기존 승인, 5인 독립 세션, UI-001~012, 자기 확장 목표와 P1~P6 Gate를 유지한다.

## 제품 목표와 경계
AI 비서는 새로운 목표를 이해하여 권한 내에서 자료를 수집하고 계획을 세우고, 범용 실행 도구로 작업하고, 실제 결과를 검증하고, 실패 시 재계획하여 완료하거나 이유를 보고한다. 이미 등록된 전용 기능의 목록만 조합하는 방식이 제품의 한계가 되어서는 안 된다. 예시마다 Core 코드, API, 화면 또는 Plugin을 새로 개발하는 것은 실패한 설계이다. 미리 구현되지 않은 업무도 범용 실행 환경에서 해결할 수 있어야 하지만 모든 업무 성공, 모든 파일 포맷, 미연동 시스템 접근을 보장하는 것은 아니다.

- **일반 업무 실행:** 승인된 데이터·도구·격리 Workspace에서 검색, 파일 읽기/쓰기, Python 등으로 임시 작업 코드 생성·실행, 결과 검증 및 artifact 생성. 제품 소스·Core·운영 상태를 변경하지 않는다.
- **반복 업무 재사용:** 검증된 절차·스크립트·Skill 후보를 경험으로 기록한다. 재실행은 버전·권한·입력·정책을 확인; 승인 없이 전역 설치하거나 공용 기억에 승격하지 않는다.
- **지속 제품 기능 개발:** UI Viewer, 새로운 외부 연동, Plugin 등 사용자 공통 기능을 요청하거나 범용 실행으로 해결하지 못하는 실제 capability 부재가 확인될 때 별도 개발 요청을 제안한다. 개발 승인, TDD, 격리 검증, 활성화 승인 등 [자기 확장](PLUGINS.md)의 절차를 유지한다.
- **접근 불가능한 자원:** 공급자 API/계정 권한, 네트워크, 포맷/라이브러리, 사용자 선택 등 선행 조건이 없으면 불확실성을 보고하고 요청한다. 승인 및 도구의 부재를 임의 Shell/Browser/외부 모델로 우회하지 않는다.

## Control Plane과 Agent Runtime
[편집 가능한 구성도](../architecture/AGENT_RUNTIME.drawio)

| 책임 | 담당 |
|---|---|
| 인증, 사용자/대화/Workspace, Persona, 공식 기억·ACL | 제품 Core (Java/Spring Boot) |
| Task와 Run 접수·지속 상태·우선순위·예산·취소·감사 | Core Task Scheduler / Orchestrator |
| 목표의 동적 계획, 관찰 → 행동 → 검증 → 재계획 | 교체 가능한 Agent Runtime; Hermes 우선 비교 후보 |
| 모델 추론 | 공유 Ollama/Qwen; Model Gateway에서 슬롯/사용량 통제 |
| 범용 작업 | 제한된 filesystem, code/shell, 문서/브라우저, 인가된 MCP/API 도구; 필요한 데이터만 작업에 할당 |
| 외부 변경·전송 | Core Policy/Approval/Execution Gateway의 제한된 Adapter; Agent에 원본 credential 제공 금지 |
| 결과 | Artifact Manager, 검증 증거 및 Task 이벤트; UI는 인가된 표시/다운로드/사용자 조작 |

GCP BFF → 기존 SSH 역방향 터널 → 사내 Knowledge Service → Runtime Adapter를 유지한다. GCP/브라우저는 Hermes, Ollama, DB, PTY에 직접 접근하지 않는다. 초기 단순 Modular Monolith와 로컬 runtime adapter를 유지하고 별도 workflow 엔진, 분산 broker, Agent별 모델 인스턴스는 기능·부하 검증 전 필수가 아니다. Agent Runtime 자체가 계획/Tool loop를 소유하는 경우 Spring AI가 동일 루프를 중복 실행하지 않는다. 단순 대화/정형 조회는 기존 모델/서비스 경로를 사용할 수 있다.

## 세션과 실행 계약 후보
로그인 sessionId는 인증 수명, conversationId는 대화 및 의도, taskId는 하나의 사용자 목표, agentRunId는 해당 실행 및 재시도 식별자, runtimeSessionId는 교체 가능한 외부 런타임의 내부 참조이다. Workspace는 결과/창의 표현이며 작업이 종료되지 않아도 전환할 수 있다. Core가 user/team/conversation/task/권한/agentRun/runtimeSession/작업 경로 매핑을 발급·검증한다. 같은 대화에 복수 Task가 있으면 독립 작업 경로와 실행 context, 명시적으로 공유 승인된 참조만 사용한다. 외부 Runtime ID는 브라우저에 권한 증표로 제공하지 않는다. 역할별 Agent는 선택적 위임이며 업무마다 역할이나 엔진을 등록할 필요 없다.

접수 202 + taskId → 권한·입력 검증 → 계획/단계 제안 → 제한된 실행 → 도구 실제 종료와 결과 검사 → checkpoint 및 재판단 → 다음 행동/사용자 확인/승인 대기 → 검증 완료/실패/취소/UNKNOWN. Agent가 동적으로 계획을 변경하면 범위와 예산을 다시 평가한다. 한 번의 장시간 HTTP 요청이나 모델 호출에 업무 전체를 묶지 않는다. step/attempt와 runtime job ID, event sequence, lease/heartbeat, input revision, artifact refs, plan/policy version, idempotency key, 시간/반복·토큰·CPU/RAM/디스크 한도를 보존한다. reconnect 시 상태를 조회하고 중복 실행하지 않는다. pause 또는 cancel 이후 실제 process 종료 및 원격 변경 상태를 확인하기 전 슬롯을 반환하지 않는다. 외부 쓰기 결과 불명은 자동 재시도하지 않는다. 사용자에게 작업 내역, 도구 결과·출처·실패를 제공하되 내부 비공개 추론·secret을 표시하지 않는다.

## Hermes 역할 및 필요성 — 비교 검토 (2026-12-25)
Hermes는 LLM이 아니다. Ollama에서 제공하는 모델을 사용하여 여러 Tool 호출, 실행 코드, 세션, Skill 등을 처리할 수 있는 Agent Runtime이다. 공식 문서는 API server의 session 및 run, 상태·SSE·중단/승인(버전 capability에 따라), code execution, local endpoint를 설명한다. 기존 설계에서 장시간 개발 전용으로만 보는 것은 범용 업무 요구에 충분하지 않다. 일반 업무 엔진의 우선 검증 후보로 격상하되 특정 제품 의존을 확정하지 않는다.

| 방식 | 장점 | 주요 한계 |
|---|---|---|
| Hermes Adapter 중심 (우선 PoC) | 기존 agent loop·tool·session·code/Skill 기능 활용; 자체 개발량 절감 기대 | 실제 Windows Server 지원, 64K context 자원, 사용자·작업 격리, 강제 정책, 추론 스케줄 연동, 복구/API 버전 검증 필요 |
| 자체 Spring AI + 제한된 실행 Worker | Core 중심 상태·권한 제어, 작은 Context와 제한 Tool 활용 가능 | 반복 loop, 도구 실행, 복구 및 업무 계획 기능을 직접 구현/평가해야 함 |
| Hermes 개발 전용 | 일반 업무 엔진이 별도로 충분할 때 영구 Plugin/개발에 집중 | 범용 실행 엔진을 확보하지 않으면 모든 신규 업무에 기능 구현이 필요한 문제 재발 |

Hermes 채택은 필수가 아니다. 우선 최소 PoC로 실제 일반 업무, 격리, 정책, 비동기 API 및 자원 요건을 비교한다. 채택 시 제품의 승인/감사/인증/Artifact 정본을 Hermes의 내부 memory, gateway, history로 대체하지 않는다. Hermes의 자체 승인/프로필/세션 구분을 기업의 ACL 또는 OS 보안 경계로 신뢰하지 않는다. 내장 Mail, Slack, Shell, MCP, 네트워크 등은 승인 정책을 우회할 수 없도록 비활성화 또는 범위 제한한다. local code execution이 모든 host 파일 접근을 막는다고 가정하지 않으며 runtime 전체를 별도 저권한 격리 환경 및 broker 경계에 둔다. 전역 학습/공용 Skill 변경·외부 전송, cron, provider fallback 등은 제품 정책으로 제한한다. Hermes와 자체 엔진의 동시 전체 agent loop를 중복 운영하지 않는다.

공식 API 후보: capability discovery GET /v1/capabilities, run 생성/조회 및 events, 실행 중 stop과 queued cancel, 지원 버전에서 승인 이벤트/재개. 실제 설치 버전이 이를 제공한다는 보장은 없다; 버전·capability·session ID 매핑·상태/오류/approval correlation을 현장에서 확인하고 미지원 시 격리 CLI adapter 또는 자체 실행 경로와 비교한다. 로컬 endpoint에만 바인딩하고 인증된 Core adapter만 접근하도록 한다. 범용 API key는 사용자에게 노출하지 않는다.

## Windows Server, Ollama, RTX 5080
사내 실행 장비 OS는 Windows Server 환경으로 전제한다. 정확한 Windows Server 버전·Edition·GPU driver, WSL2/가상화/컨테이너 지원·서비스 계정은 확인 전이다. 공식 Hermes native 가이드는 Windows 10/11을 명시하며 Windows Server 호환성을 확인한 것이 아니다. Windows native 우선 호환 시험, WSL2 가능 시 별도 격리/PTY 대안 비교. Windows host의 Ollama에 WSL에서 접근하는 경우 localhost 동일성을 가정하지 말고 실제 NAT/mirrored 지원 및 최소 바인딩 경계 시험; 임의 전체 인터페이스 공개 금지. Ollama는 기존처럼 공유 모델 제공자이다.

Hermes 공식 quickstart/provider 문서는 tool agent에 최소 64,000 context tokens를 요구한다. 기존 P1 4K/8K/16K 대화 추론 실험은 유지하되 Hermes 검증의 성공 요건과 구분한다. 16GB VRAM/64GB system RAM 참조 환경에서 모델 가중치뿐 아니라 실제 64K KV cache 및 runtime 메모리를 측정해야 한다. 모델 태그·양자화· effective context ·KV cache·GPU offload·TTFT·tokens/sec·agent task wall time·RAM/VRAM/swap·OOM·완료율을 기록. 단일 슬롯/하나의 활성 모델부터 시험하고 5개 병렬 GPU 인스턴스를 기본으로 하지 않는다. Hermes가 64K에서 불안정하거나 필요한 정책 경계를 강제할 수 없다면 Hermes를 일반 업무 기본 엔진으로 확정하지 않고 제한된 자체 Agent Runtime을 평가한다. 외부 모델 사용은 별도 승인 없이는 금지.

## 범용 실행과 Artifact 후보 계약
기본 실행 도구 범위는 제한된 파일 읽기·쓰기, 파일 목록/메타데이터, Python/script 실행, 승인된 라이브러리, 실제 결과 검증, artifact publish/read; 승인된 MCP/API 및 제한 브라우저를 필요시 활용한다. 도구 명칭·구현 언어·라이브러리 및 설치/버전은 PoC 후보이며 신규 업무마다 신규 API/전용 Tool을 요구하지 않는다. 작업용 코드와 입력/출력은 task별 분리, read-only input + writable temp/output. CPU/RAM/disk/time/process quota, egress deny-by-default, OS 계정/container/VM isolation, path traversal/symlink 검사, secret 제외, host/Core/운영 DB/다른 Task 접근 금지. Windows/WSL 경계와 임시 파일 청소도 시험한다. 새 dependency 및 범위 확대는 승인 요청. 사용자가 지시한 저위험 임시 코드 실행 범위는 팀장이 사전 정책으로 승인하기 전 실행하지 않으며 제품 변경 승인 규칙과 분리한다.

Artifact는 파일 그 자체이고 Plugin artifact는 별도 배포 대상이다. task/user owner·source refs/revisions·media type·size·digest·status·validation evidence·retention·storage reference를 기록한다. 실제 존재·형식·내용·quota·민감도·악성 파일 검사 후 immutable 결과 버전으로 publish한다. Core의 인가된 download/preview 및 다음 단계 전달은 파일 경로가 아닌 artifactId/revision을 사용한다. 생성 파일 및 임시 데이터는 사내 저장소 정본, GCP는 허용된 전송만 중계하고 영구 저장하지 않는다. 원본 및 생성물 자동 공개/공유/학습 금지. UI Viewer 미등록 시에도 생성·검사 및 인가된 다운로드 가능; 미리보기 요구가 별도로 있으면 승인된 Viewer를 재사용하거나 자기 확장 경로를 제안한다.

## 시나리오 및 업무 다양성 검증
문서 정리 → Excel → 메일은 하나의 목표 예시이다. 허용된 원문·revision/첨부를 수집, Agent가 실제 입력을 분석하여 필요한 스크립트와 결과 구조를 동적으로 생성, 실제 XLSX 재열기 및 값/행/출처 검증(예: Python openpyxl 후보), immutable artifact 저장, 수신자·본문·첨부 hash를 포함한 메일 초안, 팀장 승인 후 제한 Mail Adapter 전송 및 provider 증거 확인. 발송 결과 불명은 UNKNOWN. 신규 Excel Viewer/제품 소스/Plugin 변경 불필요. 메일 연동·대상 권한은 선행 조건이며 별도 승인 필수. 동일 기반에서 여러 문서 비교/보고서, CSV 집계/차트, 로그 분석·근거표, 이미지/파일 변환 등 처음 보는 목표에 대한 동적 계획 및 실제 결과 검증을 수행한다. 사례별 hardcoded 흐름이나 가짜 결과를 통과로 인정하지 않는다.

P1~P6 기존 순서를 유지하며 P1 추론 G1 통과 및 승인 후, P2의 읽기/영속 상태 기반에서 일반 Agent Runtime 및 합성 fixture로 최소 PoC를 추천한다. 외부 메일 등 실제 부작용은 P6 Gate와 팀장 승인 이후 검증한다. 이후 UI 및 Plugin 개발은 일반 업무 엔진의 존재를 전제하되 기존 UI 목표는 유지한다. [검증](../delivery/EXTENSION_TESTS.md), [로드맵](../delivery/ROADMAP.md).

## 공식 참고 및 확인 범위
아래 공식 문서는 기능의 문서상 존재를 확인한 근거이며 실제 설치 및 사내 실행 결과가 아니다.
- https://hermesagent.com/docs/user-guide/features/api-server
- https://hermesagent.com/docs/user-guide/features/code-execution
- https://hermesagent.com/docs/user-guide/security
- https://hermesagent.com/docs/user-guide/windows-native
- https://hermesagent.com/docs/user-guide/windows-wsl-quickstart
- https://hermesagent.com/docs/getting-started/quickstart
- https://hermesagent.com/docs/integrations/providers
- https://docs.spring.io/spring-ai/reference/tools/loop.html

## 독립 실행 환경 — D-046 후보
[Sandbox Manager](SANDBOX_MANAGER.md)의 전용 Linux VM + Task별 Container, 공유 모델 및 Warm Pool 방안을 검토한다. Core/Task Scheduler의 책임과 Hermes 비교 방식은 유지한다. Runtime 전체 또는 코드 실행 Worker의 실제 격리와 모델 gateway 통제 가능성을 검증한다. 32GB RAM 기술 검토는 이전 참조 사양이며 D-046의 64GB RAM 참조 자원 예산안을 별도 실측한다. GPU VRAM 제약 및 64K context 검증은 변하지 않는다.

## 지속 대화에서 실행 분리 — D-050 후보
default Assistant Channel과 Topic/Conversation/Turn·Part는 제품 Core 정본이다. Task origin refs/독립 agentRun/runtimeSession/sandbox와 separate Workspace를 유지하고 [대화 Router](../ai/CONTINUOUS_CONVERSATION.md) 제안을 실행 승인으로 취급하지 않는다. 늦은 Task result/approval event는 origin Thread/Task/Turn에 귀속. Hermes 내부 history는 사용자 정본·지식/기억 ACL을 대체하지 않는다.

## AI의 화면 Tool 활용과 실제 실행 — D-052/D-053
[멀티 윈도우 Tool SDK](../ui/MULTI_WINDOW_TOOLS.md)의 실제 Sandbox·task/process/remote session/Artifact → Tool instance/view binding, OPEN/UPDATE/FOCUS/CLOSE 및 ACK 확인을 적용하는 후보. AI는 실제 업무에 필요한 capability를 골라 화면에 연결하고 검증된 결과를 적합한 Viewer에 표시할 수 있어야 한다. UI control과 실행 승인/실제 결과 확인은 별도이며 화면을 닫아도 업무가 종료되지 않는다. UI Tool이 없는 일반 업무도 artifact 반환 가능, 신규 Plugin마다 별도 승인.

## 대화 기반 Mini App (D-055 후보)
단순 일회성 계산과 영속 업무 앱 요청을 구분한다. [Mini App](MINI_APPS.md)의 범용 source/test/build/preview/version workflow를 Dev Task로 실행, 모델의 임의 배포 금지. 검증된 Static 앱은 이후 LLM 없이 동작하고, 활성 및 재실행은 Core가 권한·version을 정본으로 처리한다. Hermes와 제한 Coding Worker의 실제 결과 비교.

## 실패 우선 엔진 검증 (D-057 후보)
[F1/F3/F4](../delivery/FEASIBILITY_GATES.md)에 따라 Hermes 64K 실제 effective context·tool admission·취소/격리·독립 oracle 및 blind 업무의 반복성/사람 개입을 검증한다. F3 최소 강제 정책·승인 및 Sandbox 부정 시험은 실제 Agent 코드 실행 선행 후보. 불충족 시 제한 Core Agent 또는 장비 재설계안을 제출하며 기존 D-042 범용성은 유지한다.
