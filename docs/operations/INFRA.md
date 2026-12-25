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
아래는 대화에서 제시한 16GB VRAM/32GB RAM 참조 장비의 초기 설계용 추정 범위이며 측정 결과나 보장 수치가 아니다. 실제 운영 설정 공개 금지.
| 구성 | 추정 사용량 |
|---|---|
| OS 및 기본 서비스 | RAM 4~6GB |
| Local LLM | VRAM 10~15GB 목표 (host RAM/모델 적재 및 KV cache 별도 측정) |
| Local Agent | RAM 0.2~0.5GB |
| Terminal 5개 (Shell 자체 위주) | RAM 0.1~0.5GB |
| Chromium 3개 | RAM 1.5~4.5GB |
| Docker 및 기타 서비스 | RAM 1~3GB |
Gradle/CLI Agent, 가상 Display/VNC 인코딩, 브라우저 탭 및 미디어 콘텐츠, WSL VM, 모델 저장/캐시의 추가 자원은 위 추정만으로 판단할 수 없다. 32GB RAM에서 먼저 동시 PoC를 진행하고 RSS/전체 RAM·swap·CPU/GPU·VRAM·추론 tokens/sec·응답 지연·브라우저 FPS/입력 지연·대역폭을 측정한다. 세션/worker quota와 Queue를 적용해 명령/빌드/브라우저 동시성을 제어한다. 다중 사용자 확장 시 64GB RAM 증설은 후보이며 실측과 승인 전 확정하지 않는다. Remote Browser 연결은 기존 outbound 연결 정책을 준수하고 PTY/VNC/CDP를 직접 외부에 노출하지 않는다.

## 자기 확장 개발 부하 및 운용 후보 (D-030)

RTX 5080급 16GB VRAM/32GB system RAM 단일 PC에서 Ollama/Qwen 추론과 Hermes 개발 loop, Git/Docker sandbox, Node test/build, Playwright가 공유하는 VRAM·RAM·CPU·디스크·네트워크를 측정한다. 초기 development worker 동시성 1과 제한된 Queue를 제안하며 대화 접수와 개발 작업은 별개이다. 빌드와 브라우저 테스트는 CPU/RAM quota·timeout·격리, LLM 추론은 슬롯·우선순위/취소 규칙을 사용한다. 장기 작업 상태/결과는 영속 Job ID로 보존하고 서비스 재시작 이후 실제 상태를 대조한다. 승인을 우회하는 자동 Package 설치/네트워크 접근/host mount 금지. 실제 Hermes 호출·completion event·취소·복구 방식과 로컬 성능은 검증 전이다.

## 성장형 기억의 로컬 배치 후보 (P2~P4)

기존 P1 GCP 호스트/BFF 및 역방향 SSH 경로는 유지한다. P2 이후 사내 참조 PC에 Knowledge Service(기존 AI Core 역할)를 배치한다. 별도 플랫폼/DB 서비스를 과도하게 늘리지 않는다.
- Ollama: 호스트 또는 검증된 GPU Runtime에서 LLM 추론, Embedding은 CPU 또는 GPU 작업 스케줄을 우선 비교한다.
- Hermes Agent: 승인된 업무 실행과 개발 작업을 위한 별도 제한 Sandbox/서비스 계정. DB·정책·Core 파일 및 전체 host socket에 직접 접근 금지.
- Docker Compose 후보: Knowledge Service(Java/Spring Boot), PostgreSQL + pgvector, 필요 시 Redis(Working Memory/cache). Memory Worker/Knowledge Sync는 초기 Knowledge Service 내부 모듈 및 DB Job Queue, 이후 필요 시 비동기 Worker로 분리한다.
- PostgreSQL에 정체성/지식/기억/경험/조직/평가/승인 데이터 영속화. DB volume, 승인된 원본 자료·Skill artifact, 암호화된 백업을 별도 보호. Redis 장애나 모델 교체로 장기 기억이 유실되어서는 안 된다. DB를 외부 또는 GCP로 직접 공개하지 않는다.
- Docker 네트워크와 host Ollama/SSH loopback의 인증된 접속 방식은 기존 컨테이너 전환 원칙에 따라 검증한다. image digest, volume 권한/복구, secret 주입, 사용자별 격리, restart/healthcheck를 검증하기 전 운영 적용 금지.

참조 32GB RAM 예산(실측/예약 배분 아님): OS 5GB, Ollama/CPU 10GB, Knowledge Service/Worker 3GB, PostgreSQL 3GB, Redis 1GB(채택 시), Hermes 2GB, 여유 8GB. 참조 16GB VRAM은 LLM·Context/KV cache·embedding·reranker가 동시에 필요하므로 상시 GPU 적재를 가정하지 않는다. CPU embedding, 저우선순위 비동기 Job, GPU 순차 처리, Queue backpressure를 비교하고 사용자 대화 우선순위/Peak RAM·VRAM·지연을 측정한다. 수치는 초기 가설이며 실제 container limit과 GPU slot은 별도 승인한다.
