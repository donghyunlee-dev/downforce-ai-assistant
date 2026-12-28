# Downforce AI Assistant — 인프라 및 연결 설계

> 버전 0.1 · 설정 예시 · 실제 환경 적용하지 않음 · 모든 주소·포트·계정은 설명용 예시

## 배치
GCP Compute Engine(Linux)에서 Nginx/React/Spring Boot를 직접 실행한다. 참조 Windows 또는 Linux RTX 5080 PC에서 Ollama와 SSH Client 실행. 운영 OS 및 VM 사양은 검증 후 확정한다. GCP 고정 외부 IP와 HTTPS 도메인, 사내 PC의 외부 TCP 22 outbound 허용이 필요하다. 사내 공유기 외부 인바운드 및 Port Forwarding은 불필요하다.

| 위치 | 포트 | 바인딩/정책 |
|---|---|---|
| GCP Nginx | 443 | 외부 HTTPS, 인증된 API; 80은 필요 시 HTTPS redirect |
| GCP SSH | 22 | 사내 공인 IP /32로 제한한 ingress; 관리자 접근은 별도 정책(IAP 등) |
| GCP Spring Boot | 8080 예시 | 127.0.0.1 |
| GCP SSH Forward | 11435 | 127.0.0.1, P1 |
| GCP SSH Forward | 11436 | 127.0.0.1, P2+ |
| 사내 Ollama | 11434 | 127.0.0.1 |
| 사내 Knowledge Service | 8080 | 127.0.0.1, P2+ |
| 사내 PostgreSQL | 5432 | 127.0.0.1, P2+ |

사내 공인 IP가 유동이면 SSH 방화벽 유지 방법을 검증한다. SSH를 전체 인터넷 범위에 개방하지 않고 대체 접속 구조를 재검토한다. GCP VPC firewall과 VM host firewall, Nginx 경로를 모두 검사한다. Loopback 포트에는 VM의 다른 로컬 프로세스도 접근할 수 있으므로 전용 VM·계정·권한 및 P2 서비스 인증이 필요하다.

## SSH 역방향 터널
사내 PC에서 GCP VM의 공인 IP로 SSH 연결을 시작한다. -R의 첫 주소·포트는 GCP VM의 listener, 두 번째 주소·포트는 SSH Client가 실행되는 사내 PC의 목적지이다. Spring Boot는 GCP의 127.0.0.1:11435만 호출하며 사내 공인 IP나 192.168.x.x 등 내부 IP를 알 필요가 없다. SSH 채널이 트래픽을 사내 loopback으로 전달하므로 공유기에 inbound Port Forwarding이 필요하지 않다. 예시 명령(키 경로, 호스트 확인 및 계정은 현장에 맞춤):
```bash
ssh -NT -o BatchMode=yes -o ExitOnForwardFailure=yes -o ServerAliveInterval=15 -o ServerAliveCountMax=3 -o StrictHostKeyChecking=yes -i <KEY_PATH> -R 127.0.0.1:11435:127.0.0.1:11434 tunnel-user@GCP_PUBLIC_IP
```
호스트 공개키 fingerprint를 신뢰 가능한 경로로 확인 후 known_hosts에 등록한다. P2 별도 Forward를 추가한다(전환 검증 기간에는 P1과 병행할 수 있으나 운영 전환 완료 후 11435 직접 추론 경로를 제거한다).
```bash
-R 127.0.0.1:11436:127.0.0.1:8080
```
GCP SSH 전용 계정에 비밀번호 인증, Shell/PTY, agent/X11 forwarding, sudo를 허용하지 않는다. OpenSSH Match User 예시(P1):
```text
Match User tunnel-user
    AuthenticationMethods publickey
    PasswordAuthentication no
    KbdInteractiveAuthentication no
    AllowTcpForwarding remote
    GatewayPorts no
    PermitListen 127.0.0.1:11435
    PermitTTY no
    X11Forwarding no
    AllowAgentForwarding no
    AllowStreamLocalForwarding no
    PermitTunnel no
    MaxSessions 0
```
P2 전환 검증 시 PermitListen에 127.0.0.1:11436을 추가하고, 운영 전환 완료 후 127.0.0.1:11435를 제거한다. 배포 전 설치 OpenSSH 버전/OS Login과의 호환성 및 제한 적용 여부를 검증하고 관리자 접속을 유지한 채 sshd -t 및 sshd -T의 Match 결과 확인 후 reload한다. 기존 공유 SSH 설정을 무단 변경하지 않는다. 전용 키는 최소 권한과 주기적 교체·폐기 절차를 갖춘다.

## 검증 명령(각 장비에서 실행)
사내: ollama ps, nvidia-smi, curl http://127.0.0.1:11434/api/tags (PowerShell에서는 curl.exe 사용).
GCP(터널 연결 이후):
```bash
ss -lntp | grep 11435
curl --fail --max-time 5 http://127.0.0.1:11435/api/tags
```
GCP loopback listener만 존재하는지, 외부에서 11435/11434/11436 접근 불가인지 확인. GCP Spring Boot 설정은 spring.ai.ollama.base-url=http://127.0.0.1:11435 (선택 Spring AI 버전 확인). Ollama API를 Nginx 외부 경로와 연결하지 않는다. P2에서는 BFF의 Knowledge URL만 127.0.0.1:11436으로 변경한다.

ExitOnForwardFailure는 포워딩 listener 생성 실패를 감지하지만 목적지 Ollama 장애를 보장해 감지하지 않는다. HTTP Health Probe가 별도로 필요하다. SSH 재연결은 Windows Task Scheduler/서비스 감독 또는 Linux systemd의 재시작 및 backoff 후보를 사용하며 단일 프로세스 실행, 재부팅 자동 시작, 로그 회전을 검증한다. keepalive는 채널 단절 탐지 역할이다.

## 컨테이너 전환
P1은 VM host 직접 실행으로 고정. Docker Container의 127.0.0.1은 해당 Container 자신이므로 host의 tunnel loopback에 도달하지 않는다. Linux host network, 별도 host-side 인증 Proxy 등에 대해 보안성과 연결을 검증 후 적용한다. 단순 host.docker.internal이나 GatewayPorts yes로 우회한다고 가정하지 않는다.

## 운영 및 장애
- Nginx SSE proxy buffering off, 읽기 timeout과 heartbeat 일치, HTTP 응답 압축/버퍼링 검증.
- 인증 데이터와 운영 Secrets는 코드 저장소에 기록하지 않는다. GitHub App 키는 사내 서버에서만 보관한다.
- 추론 슬롯 수/Queue 길이, 첫 토큰 지연, tokens/sec, VRAM/CPU/RAM, SSH 재접속, GitHub rate limit, 검색 지연 수집.
- PC 전원·절전·재부팅·GPU 장애·스토리지 부족·인터넷 장애를 테스트한다. 단일 PC는 서비스 중단점이므로 장애 안내 및 운영자 알림을 제공한다.
- P1 원문 영속 저장 없음. P2 이후 사내 DB 백업 및 복구는 별도 파일 보안·암호화·보존 결정 후 적용한다.

## 공식 참고
- SSH client: https://man.openbsd.org/ssh_config.5
- SSH server: https://man.openbsd.org/sshd_config.5
- GCP firewall: https://cloud.google.com/firewall/docs/firewalls
- Ollama: https://docs.ollama.com/faq
- Ollama context: https://docs.ollama.com/context-length

## 확장 실행 환경
RTX 5080 참조 환경에서 LLM, Hermes, Browser/Terminal, STT/TTS가 자원 경쟁하지 않도록 추론과 실행의 자원 스케줄을 분리한다. Local Execution Agent의 원격 제어 채널은 Outbound WebSocket 후보로 검증하며 기존 SSH 연결 구조를 무단 변경하지 않는다. 실제 IP, 도메인, 포트 매핑, 계정, 키, 설치 조직은 비공개 배포 변수에 둔다. Docker는 격리 후보이지만 실제 권한·네트워크·파일 마운트 제약을 시험한다.

## Terminal / Browser 동시 실행 자원 검토
아래는 이전 대화의 16GB VRAM/32GB RAM 장비에 대한 역사적 초기 설계용 추정 범위이며 측정 결과나 보장 수치가 아니다. 실제 운영 설정 공개 금지.
| 구성 | 추정 사용량 |
|---|---|
| OS 및 기본 서비스 | RAM 4~6GB |
| Local LLM | VRAM 10~15GB 목표 (host RAM/모델 적재 및 KV cache 별도 측정) |
| Local Agent | RAM 0.2~0.5GB |
| Terminal 5개 (Shell 자체 위주) | RAM 0.1~0.5GB |
| Chromium 3개 | RAM 1.5~4.5GB |
| Docker 및 기타 서비스 | RAM 1~3GB |
Gradle/CLI Agent, 가상 Display/VNC 인코딩, 브라우저 탭 및 미디어 콘텐츠, WSL VM, 모델 저장/캐시의 추가 자원은 위 추정만으로 판단할 수 없다. 현재 참조 사양 64GB RAM에서 동시 PoC를 검토하고 RSS/전체 RAM·swap·CPU/GPU·VRAM·추론 tokens/sec·응답 지연·브라우저 FPS/입력 지연·대역폭을 측정한다. 세션/worker quota와 Queue를 적용해 명령/빌드/브라우저 동시성을 제어한다. 64GB 시스템 RAM은 사용자가 갱신한 참조 사양이며 실제 장비 및 확장 필요성은 실측한다. Remote Browser 연결은 기존 outbound 연결 정책을 준수하고 PTY/VNC/CDP를 직접 외부에 노출하지 않는다.

## 자기 확장 개발 부하 및 운용 후보 (D-030)

RTX 5080급 16GB VRAM/64GB system RAM 단일 참조 PC에서 Ollama/Qwen 추론과 Hermes 개발 loop, Git/Docker sandbox, Node test/build, Playwright가 공유하는 VRAM·RAM·CPU·디스크·네트워크를 측정한다. 초기 development worker 동시성 1과 제한된 Queue를 제안하며 대화 접수와 개발 작업은 별개이다. 빌드와 브라우저 테스트는 CPU/RAM quota·timeout·격리, LLM 추론은 슬롯·우선순위/취소 규칙을 사용한다. 장기 작업 상태/결과는 영속 Job ID로 보존하고 서비스 재시작 이후 실제 상태를 대조한다. 승인을 우회하는 자동 Package 설치/네트워크 접근/host mount 금지. 실제 Hermes 호출·completion event·취소·복구 방식과 로컬 성능은 검증 전이다.

## Windows Server 기반 범용 Agent 운영
사내 호스트는 Windows Server 환경이며 정확한 버전/Edition·드라이버와 WSL2/격리 기능 지원은 OPEN이다. Hermes native 가이드는 Windows 10/11을 명시하므로 현장 호환성을 별도 확인하고 WSL2 가능 시 대안 비교(PTY 등). host Ollama와 cross-boundary 네트워크/권한을 검증하며 외부 포트 공개 금지. 로컬 Hermes API 및 Core adapter만 내부 인증 접근, CPU/RAM/disk quota·task별 권한/파일·프로세스 종료 검증. 공식 문서의 Hermes 64K context 요건은 P1 일반 추론과 별도 실측해야 한다; 5080 16GB VRAM/64GB system RAM에서 안정성·성능 미충족 시 엔진 대안 비교. [Runtime 및 공식 출처](../execution/AGENT_RUNTIME.md).

## 64GB RAM 참조 환경의 Task Sandbox — D-046 후보
위 32GB RAM 산정은 기존 참조 추정이다. 64GB RAM/16GB VRAM 참조 환경의 12GB Host/Core, 12GB 모델 host 여유, 24GB Linux VM 전체, 16GB 예비 RAM 예산 및 초기 2~3개 활성 실행 슬롯 가설은 [Sandbox Manager](../execution/SANDBOX_MANAGER.md)에서 별도로 검증한다. 운영 설정·성능 보장이 아니다. VM은 장기 실행, Container는 Task 단위. 기존 SSH 경로, GPU 단일 공유, 5명 접수와 추론/실행 동시성 분리 유지. Windows Server/Hyper-V 호환, CPU/SSD/메모리/네트워크 격리 및 재부팅 복구 확인 후 채택.

## 전사 검색 부하 및 저장소
[DB 물리 설계](../data/KNOWLEDGE_DATABASE.md)의 model-specific vector index, 원본/dual generation/backup 용량 산정 및 로컬 embedding batch와 LLM query의 CPU/GPU/RAM/IO 경쟁을 실측한다. 64GB RAM 참조 예산을 활용하되 품질/용량은 실측 후 필요 자원 분리/확장; 지식 플랫폼 필수 범위를 단일 서버 한계로 축소하지 않는다.

## 멀티 윈도우 실행 부하
D-053 [Tool SDK](../ui/MULTI_WINDOW_TOOLS.md) 및 [실측 Gate](../delivery/MULTI_WINDOW_DELIVERY.md): 64GB RAM 참조 Sandbox 예산의 활성 실행 슬롯과 별도로 visible remote browser/display/PTY/stream/FPS/network/encoding·renderer CPU/RAM 및 local LLM/embedding 부하를 측정. viewer suspend/reduced frame rate/queue·TTL cleanup을 실제 종료/Task 취소와 분리. 표시 창 수를 GPU 모델 수 또는 Sandbox 수로 해석하지 않는다. 모니터/OS 배율/viewport 측정 및 병목 시 확장 검토; 임의 SLA/실행 검증 아님.

## Mini App 보관·실행 (D-055 후보)
사내 private source/artifact storage 및 PostgreSQL metadata, 해당 앱의 version/hash/인가된 asset grant. GCP BFF의 인증 중계 및 기존 데이터 경계를 유지하면서 별도 untrusted-content origin/캐시/asset 회수 설계는 PoC. Static runtime은 브라우저에 위치하고 앱별 상시 Container/LLM 불필요. on-demand extension은 추가 승인/리소스 검증. [Mini App](../execution/MINI_APPS.md).

## 단일 서버 및 외부 중계 Go/No-Go
[위험 검토 R-06/R-11](../delivery/CRITICAL_FEASIBILITY_REVIEW.md), F0/F3/F5의 실제 Windows Server/Hyper-V 환경과 GCP BFF/TLS 종료/로그·trace·cache/remote frame·첨부/음성 데이터 이동 승인 및 부정 시험, 장애/restart·backup/restore와 RTO/RPO 합의가 필요하다. 단일 PC/회선은 SPOF이며 자동 failover를 보장하지 않는다.

## D-059 적용 — 운영 용량 검토 분리
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다. 본 문서의 GPU/서버/VM 및 다중 접속 성능 가설·측정은 후속 운영 환경 결정용이며 능력 평가의 실패 근거로 사용하지 않는다.
