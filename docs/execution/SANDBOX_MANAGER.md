# Agent Sandbox Manager — 독립 실행 환경

> D-046 PROPOSED · 2026-12-28 · 단일 물리 서버 기반 가능성 설계. 기술 채택, 구현, 설치 및 실장비 검증은 별도 승인. 모든 검증 NOT_RUN.

## 목표와 범위
사용자가 접속할 때마다 독립 VM 또는 LLM을 기동하지 않는다. 사용자·대화·Task별 논리적 작업 공간을 관리하고 실제 코드/도구 실행이 필요한 Task에만 독립 실행 환경을 할당한다. 단순 대화는 기존 추론 경로를 적용한다. 공유 모델을 사용하면서 AI가 필요한 스크립트를 작성·실행하고 결과를 검증한 뒤 사용자에게 실제 Artifact 및 작업 이벤트를 반환한다. 브라우저 종료와 작업 종료는 분리한다. 화면의 Virtual Desktop은 표현 계층이며 보안 Sandbox 자체가 아니다.

[편집 가능한 구성도](../architecture/SANDBOX_MANAGER.drawio)

## 물리 배치 후보
기존 GCP BFF → SSH reverse tunnel → 로컬 Knowledge Service 경로를 유지한다. Windows Server 호스트에는 Ollama 및 Core/DB를 최소 권한으로 운영하고, 지속 실행 중인 전용 Hyper-V Linux VM 안에 Docker Engine과 제한된 실행 Worker를 배치하는 방안을 우선 비교한다. 로그인/Task마다 VM을 부팅하지 않는다. 모델은 호스트에서 단일 공유하고 VM의 GPU passthrough 및 Agent별 모델 적재를 초기 필수 조건으로 하지 않는다. VM↔Model Gateway 연결은 제한된 내부 경로로만 허용하며 Ollama/DB/Docker socket을 실행 환경에 직접 공개하지 않는다.

| 형태 | 장점 | 한계 |
|---|---|---|
| 독립 작업 디렉터리 | 단순 | 보안 격리 아님; 비신뢰 코드에 부적합 |
| 작업별 Linux Container | 시작 오버헤드 및 관리 비용 절감 | 공유 Linux 커널; 강화 및 부정 테스트 필수 |
| 작업별 Hyper-V VM | 독립 커널 경계 | 부팅·메모리·관리 비용 큼 |
| 전용 Linux VM + 작업별 Container | Core/Host와 실행 계층 분리, Container의 자원 효율 | VM 내 Container 간 독립 커널 경계는 아님; 탈출 위험·네트워크 격리 검증 필요 |

Windows Server 버전/Edition, CPU 가상화, Hyper-V 역할 및 GPU 드라이버/Ollama 공존, Linux VM 메모리·디스크·네트워크, Hermes 설치 버전 지원을 실제 장비에서 확인한다. WSL2 기반 Linux Worker도 비교 가능하나 WSL 자체를 충분한 보안 경계로 취급하지 않는다. 위험도가 높은 작업 또는 검증 실패 시 독립 VM이나 실행 차단을 검토한다. Kubernetes/분산 broker는 초기 필수 조건이 아니다.

## 책임 및 계약
| 구성 요소 | 책임 |
|---|---|
| Task Scheduler | Task/Inference/Execution Queue, 우선순위·공정성·자원 admission, 실행/대기/승인/재개 상태·lease |
| Sandbox Manager | 이미지 준비, 용량 확인, allocate/start/health, 작업 소유권 매핑, stop/destroy, 만료 및 장애 자원 회수 |
| Agent Runtime (Hermes 우선 비교) | 할당된 Task context에서 계획·도구 호출·실행·검증·재계획; Core 권한/승인 우회 금지 |
| Model Gateway / Ollama | 모델 호출 admission, 공유 GPU 슬롯 및 사용량; runtime loop에도 동일한 제한 강제 |
| Policy/Approval Gateway | 사용자·Task·리소스 ACL, 실행/외부 변경 승인, 네트워크 및 tool broker, 감사 |
| Artifact Manager | 입력 할당 및 인가, 결과 검사/버전/hash·보관·인가된 결과 전달 |

Core 애플리케이션의 sandbox/execution feature 또는 adapter 후보로 두며 별도 Microservice를 초기 강제하지 않는다. Sandbox Manager는 스케줄러를 대체하거나 자체 우선순위 정책을 결정하지 않는다. 내부 Port 계약 후보: acquire(taskId, attemptId, runtimeProfile, budget), health(leaseId), execute(leaseId, allowedAction), release(leaseId), reconcile(). 실행 ID는 외부 사용자 권한 증표가 아니다. 사용자/Task/attempt/lease/container/runtime session/이미지 digest 및 정책 버전을 Core 상태와 연결한다. 멱등 할당과 fencing/heartbeat로 중복 Worker를 방지한다. Docker 제어 권한은 최소 범위의 신뢰된 Worker에만 부여하고 Agent 및 작업 Container에서 접근 불가.

## 실행 수명주기 및 Warm Pool
- 이미지: 승인·검증된 digest 고정 Base Image를 미리 빌드/캐시한다. Python·Shell·Git·필요한 문서 처리 라이브러리, 선택적인 Node/JDK/Chromium/LibreOffice/가상 Display 등은 runtime profile별로 최소 설치한다. 실행 중 임의 패키지 설치 및 임의 네트워크 접근 금지; 필요한 의존성은 승인된 이미지 갱신으로 관리한다.
- 단순 응답은 Sandbox 없이 처리한다. 실제 업무 요청은 Task Scheduler가 정책/예산을 검증하고 실행 슬롯을 확보한 후 깨끗한 Sandbox를 할당한다.
- 초기에는 cached-image cold create/start와 pre-created Container start를 비교한다. 필요 시 READY 상태의 소수 pre-started Warm Pool을 유지한다. 모든 준비 인스턴스는 자원 예산에 포함하고, 사용자 데이터·자격증명·쿠키가 없는 상태여야 한다. READY 검증 후 단일 Task에 원자적으로 lease를 바인딩한다.
- 연속 작업은 동일 Task의 lease·기한·경계 이내에서만 유지한다. 다른 Task 또는 사용자로 재할당할 경우 기존 Container 및 쓰기 레이어/임시 볼륨을 재사용하지 않고 제거 후 깨끗한 이미지에서 새 인스턴스를 생성한다.
- Task 상태와 Sandbox 상태를 분리한다. Sandbox 후보 상태는 CREATED → STARTING → READY → LEASED → RUNNING → STOPPING → DESTROYED; 오류 시 FAILED/QUARANTINED. Warm Pool 부족은 Execution Queue에서 backpressure 처리한다. 준비 인스턴스 수는 동적으로 보충하되 자원 한도를 초과하지 않는다.
- 승인·재접속 대기 등 장기 유휴 시 안전한 checkpoint와 검증된 artifact를 저장하고 TTL/정책에 따라 회수한다. 재개는 새 sandbox에 인가된 입력 및 checkpoint를 주입하는 방식이며 프로세스 RAM, OS 상태, LLM KV cache의 완전한 복구를 보장하지 않는다.
- 작업을 취소하거나 실패하면 실제 프로세스 종료와 외부 변경 상태를 확인하고 슬롯을 반환한다. Artifact 검증/등록 후 cleanup하며 cleanup 실패는 격리·감사 및 관리자 경보. 장애 후 lease/Container 목록 대조와 orphan 회수, UNKNOWN 외부 변경의 자동 재시도 금지를 기존 정책과 함께 적용한다.

## 보안 및 파일·화면 경계
표준 Sandbox는 non-root, privileged 금지, capability 최소화, no-new-privileges, seccomp/AppArmor 등 적용 가능성 검증, 제한된 read-only root filesystem, task별 read-only input 및 writable temp/output, CPU/RAM/PID/disk/time quota, egress deny-by-default를 기본 후보로 한다. Host mount, Docker socket, 운영 저장소/DB, 다른 Task 작업 경로, 원본 credential 및 직접 외부 쓰기 권한을 노출하지 않는다. 승인된 Tool/Model broker만 내부 인증·단기 task scope 권한으로 접근하게 한다. input/output에 path traversal, symlink, 압축·크기·MIME·악성 파일 검사 및 민감도 정책을 적용한다. 브라우저 cookie/PTY/원격 화면은 Task별 분리하고 사용자–AI 제어권 전환 및 인증 중계를 기존 UI 설계와 연결한다. 고정 API/명령 이름만 허용한다고 임의 코드가 안전하다고 간주하지 않는다. 외부 발송·제품 개발·새 패키지 설치의 기존 승인 규칙 및 승인되지 않은 일반 작업 코드 실행 금지를 유지한다.

Artifact는 사내 관리 저장소로 검증·등록한 후 인가된 artifactId/revision으로 반환한다. Sandbox 삭제가 사용자 결과 삭제를 뜻하지 않는다. 백업·보존·만료, 실패 파일 및 로그의 민감 정보 제거는 운영 승인 후 확정한다. Sandbox의 영속 루트 전체를 공용 기억에 승격하지 않는다.

## 초기 자원 및 시작 성능 가설
공개 설계용 참조 사양: 단일 RTX 5080급 GPU(VRAM 16GB), 시스템 RAM 64GB 구성 후보. 이전 문서의 32GB 계산은 과거 참조 추정이며 아래는 확장 참조 예산안이지 운영값이나 실측이 아니다.

| 항목 | 초기 RAM 예산 후보 |
|---|---:|
| Windows Server / Core / DB | 12GB |
| Ollama 모델의 시스템 메모리·offload 여유 | 12GB |
| Linux VM (Guest OS/Engine/Worker/Sandbox 전체 포함) | 24GB |
| 예비·캐시·추가 부하 여유 | 16GB |

5명 사용자 접수/독립 상태 요구는 유지하되 2~3개의 무거운 동시 실행 슬롯부터 제한해 검증한다. 혼합 2~3개 및 단일 개발 build/브라우저 등의 CPU·RAM 경합을 검증하여 조정한다. VM의 RAM 예약/상한 및 각 작업 quota와 Warm Pool 예산은 측정 후 확정한다. GPU 16GB 제약은 시스템 RAM 증설로 해소되지 않는다. 초기 단일 추론 슬롯과 context/KV cache/Ollama offload 제약을 유지하고 Tool 실행 중 모델 호출이 끝난 슬롯을 재할당한다.

| 항목 | 검토 초기 가설 (SLA 아님) |
|---|---|
| VM boot | 수십 초 이상 가능; 요청당 부팅하지 않음 |
| 사전 캐시된 이미지 Container create/start | 1~3초 수준 가설 |
| Chromium 및 작업 환경 ready | 3~10초 수준 가설 |
| pre-started READY Warm Pool lease | 1초 이내 목표 가설 |

Image pull/unpack, dependency 설치, Guest boot, process/application readiness, file staging, queue 대기, GPU 추론 시간은 별도로 측정한다. create 성공은 tool readiness가 아니다. Warm Pool이 더 빠르거나 유리하다고 가정하지 않고 cold/pre-created/pre-started 비교 후 채택한다. 실제 host CPU·SSD·VM·image 크기·보안 설정뿐 아니라 Hermes agent loop 자원에 따라 달라질 수 있으며 수치는 약속이 아니다.

## PoC 및 인수 연계
P1 기존 모델/접속 Gate 이후 P2 기반 G-AGENT/AR-P2~4와 함께 합성 fixture 기반 단일 Sandbox → 혼합 작업 동시성 → 복구/보안 시험을 제안한다. 별도 외부 부작용이나 구현 승인 확장이 아니다. [검증](../delivery/EXTENSION_TESTS.md)에서 G-SANDBOX 계열 후보 기준 확인. 실측 p50/p95 create/start/ready/lease/queue wait/task completion, CPU/RAM/VRAM/swap, disk/IO, model TTFT/tokens/sec, 실패·cleanup 누수 및 대기 공정성을 기록한다. 5명 독립 접수, 동일 사용자 복수 Task, 단순 질문과 장기 업무 혼합, 브라우저 종료 후 진행, 승인 대기 중 추론 회수, 동일 Task 재개, stale lease 및 재시작, 교차 Task/host access 거부, Pool 고갈/재보충, 실제 Artifact 검증과 삭제 후 결과 조회를 시험한다. 기존 DoD/Gate는 유지하고 수용 성능 수치는 팀장 승인 후 확정한다.

## 공식 참고
- https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-hyper-v
- https://learn.microsoft.com/en-us/windows/wsl/install-on-server
- https://docs.docker.com/reference/cli/docker/container/create/
- https://docs.docker.com/reference/cli/docker/container/run/
- https://docs.docker.com/engine/containers/resource_constraints/

## 실행 Sandbox와 가시화 Window 연결
[멀티 윈도우 Binding 및 AI 루프](../ui/MULTI_WINDOW_TOOLS.md)의 실제 Task Sandbox lease에 필요한 Terminal/Browser process/remote session 및 output artifact가 연결된다. 1 Sandbox가 여러 독립 작업 창에 실제 상태를 제공할 수 있고 단순 Viewer/Conversation은 Sandbox 미할당. window close/suspend/hidden→view stream 정책, Task cancel/process exit/lease reclaim은 별도 상태. Artifact는 검증/등록 후 Sandbox 정리 이후에도 인가된 조회 유지.

## Mini App 개발 및 실행 자원 (D-055 후보)
앱 개발은 Dev Task Sandbox의 승인 image/toolchain, test/build 및 immutable bundle 출판을 사용한다. Sandbox 회수 후에도 승인된 source/bundle을 비공개 저장소에 보존한다. Static 앱은 사용자 브라우저 내 격리 Host에서 실행되어 앱별 지속 Container를 생성하지 않는다. Capability-backed/Managed runtime은 별도 on-demand 격리·quota 및 승인. [상세](MINI_APPS.md).
