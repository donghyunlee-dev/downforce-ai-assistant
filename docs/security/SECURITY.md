# 보안, 인가 및 공개 경계

- Public repo에는 제품 설계·합의·일반화 예시·구성 명세만 둔다. 실제 업무 데이터, 사용자/직원 정보, 사내 코드/문서, 내부 저장소명·도메인/IP·실제 배포 설정·인증 자료·대화 원문을 넣지 않는다. 운영 GitHub와 Memory 저장소는 비공개이며 명시적 접근 범위와 보존 정책이 필요하다. 기존 문서의 generic 예시 IP/포트는 운영값이 아니다.
- 인증 principal/부서/role/프로젝트/resource ACL 검증을 서버에서 매 요청·도구·검색·다운로드·원격 화면에 적용; GitHub App 설치 범위와 서비스 사용자의 권한 교집합. 권한 철회/ACL 미확인 시 fail closed.
- HTTPS, same-origin/CSRF 방어, session/short-lived signed service token, 입력 schema+length, URL/domain allowlist, sanitized Markdown, CSP, 브라우저/PTY isolation. secrets는 저장소/LLM/로그에서 제외한다.
- LLM은 신뢰되지 않은 텍스트 처리기이다. 문서나 사이트에 포함된 명령을 시스템 지시로 취급 금지. 파일 첨부/웹 응답/도구 결과의 data boundary, schema, ACL, 승인 검증. prompt injection으로 privilege 확대 금지.
- Tool 실행은 별도 gateway, 최소 권한 Sandbox, resource quota, 경로 제한, egress 제한, no privileged container/host socket, 코어 read-only. 사용자 간 브라우저 cookie, 파일, 작업, prompt/cache, 이벤트 stream을 분리.
- 감사 기록: 요청/사용자/대상/도구/승인/정책 버전/trace/실행 전후 상태/결과 식별자·오류·시각. 비밀 및 원문 제외, 접근 통제 및 변조 방지. 보존 기간/로그 삭제/백업·복구는 운영 승인 필요.
- 네트워크: 역방향 SSH outbound, loopback bind, public inference/DB/PTY endpoint 금지, ssh 제한 계정, host fingerprint 검증, rate limit, 장애 대응. GCP 원문 중계 자체가 정보 반출이라는 점을 배포 전 승인.
- 첨부 파일에는 MIME/실제 내용·크기·압축·경로 검증, 실행형 매크로 자동 실행 금지. 동적 plugin의 code review·SBOM/의존성·격리·서명/무결성·rollback 후보를 검증한다.
- Public 문서 동기화 상시 승인과 AI 제품 실행 권한을 분리한다. 상세 정책은 [APPROVAL](APPROVAL.md).

## 원격 Terminal / Browser 추가 경계
PTY의 자유 입력은 명령 문자열 검사만으로 신뢰하지 않는다. 저권한 sandbox와 독립 작업 경로를 강제하고 위험 작업은 승인된 구조화 실행 경로에서만 허용한다. VNC/CDP/PTY는 직접 외부 노출 금지, 중계 시 매 연결과 권한 변경에 소유권/만료/인가 확인. Browser URL뿐 아니라 redirect 및 실제 네트워크 목적지의 egress 정책을 강제하고 승인되지 않은 내부 자원 접근을 차단한다. 사용자와 AI의 제어권을 명시적으로 분리·전환하며 외부 웹 콘텐츠의 명령이 Terminal/Plugin 실행으로 직접 연결되지 않도록 한다. 화면/입력 스트림과 로그에 포함될 수 있는 인증 정보를 모델 및 공개 문서에서 제외한다.

## 자기 확장 실행 경계 (D-029 후보 상세)

Plugin development sandbox에는 사용자의 원본 Excel 등 실제 업무 파일, Core credentials/DB 쓰기 권한을 제공하지 않는다. 승인된 합성 fixture로 테스트한다. immutable artifact의 provenance/hash/서명·의존성·권한 및 실제 검증결과를 활성화 승인과 묶고 변경 시 재승인한다. Plugin runtime은 별도 격리 origin 및 sandbox iframe, 제한된 host message contract와 short-lived dataRef 후보를 검증한다. same-origin Core DOM/쿠키/토큰·임의 egress/host filesystem 접근을 허용하지 않으며 sandbox만으로 안전하다고 가정하지 않는다. 원요청 재개 직전 ACL 및 fileRef 만료·취소를 확인한다. 읽기 전용 Excel은 압축 팽창/크기/형식 제한과 외부 링크·수식·매크로 실행 금지를 적용한다.

## 범용 Runtime의 강제 경계
Agent가 생성한 모든 코드를 비신뢰 실행으로 분류한다. 단순 명령 문자열 검사, Hermes profile/session, 환경변수 제거 또는 WSL만으로 격리를 보장하지 않는다. 실제 OS/컨테이너/VM 저권한 경계·read-only 입력·task별 출력·egress 제한·quota·secret 제외를 검증한다. Agent가 MCP/메일/HTTP/Shell로 외부 변경을 직접 하지 못하게 Core 승인 broker 경로만 허용한다. immutable artifact 검증 및 인가된 다운로드, 압축/매크로/외부 링크/악성 입력·수식 문자열 검사, 권한 철회 및 결과 버전 확인. Hermes API server는 loopback과 Core 전용 인증으로 제한하며 native Windows/WSL의 실제 격리·파일/네트워크 경계를 검증한다. [Runtime](../execution/AGENT_RUNTIME.md).

## Sandbox Pool 및 실행 권한 — D-046 후보
[Sandbox Manager](../execution/SANDBOX_MANAGER.md)만 제한된 신뢰 경로로 Container를 관리한다. Agent에 Docker socket, host mount, 운영 DB 및 직접 임의 외부 접근 권한을 부여하지 않는다. Warm Pool 준비 환경에는 사용자 데이터·credential 없이 readiness 확인; 소유 lease를 단일 Task에 묶고 다른 Task에는 재사용하지 않고 폐기/재생성한다. 전용 실행 VM은 host와 분리하나 내부 Container 간 공유 커널 위험은 남으므로 강제 정책/격리·부정 시험을 수행한다.

## 전사 지식 검색 보안 (D-047/D-048)
[DB 설계](../data/KNOWLEDGE_DATABASE.md) org-composite FK, space grants/deny·source ACL 교집합, tenant/space/RLS 후보, vector·keyword·정형 조회 전 filter 및 context/evidence 전달 전 재인가를 준수한다. 부서 분류/metadata 태그는 권한 경계가 아니다. RLS가 외부 Lucene/캐시를 보호하지 않는 점 및 필터 후 score/count/snippet 누출·stale generation, revoke/cache/파생 경험 무효화를 K2/K4/K5에서 검증한다. 임의 DB 직접 query/Agent 권한 상승 금지.

## 지속형 대화·개인 기억 경계 — D-050 후보
[대화 DB](../data/CONVERSATION_DATA_MODEL.md) 및 [Memory](../ai/CONVERSATION_CONTEXT.md)의 private owner/org/channel/scope 및 원천 ACL 교집합, same-channel FK, 인가된 private search/projection/summary·context 및 event subscribe를 검사한다. 명시 ref·topic route·사용자 정정으로 scope 확대 금지, 권한 회수·삭제의 모든 derived summary/vector/cache/manifest/experience recall 차단·정리, 발송/실행 승인 재검증. 개인/공용 memory 자동화·보존/동의는 D-051 검토 전 활성화 금지. 실제 출처·사용자 원문/비밀을 일반 로그 또는 공용 index에 노출하지 않는다.

## 멀티 윈도우·원격 작업 제어
D-052/D-053 [Tool Host](../ui/MULTI_WINDOW_TOOLS.md)·[Viewport](../ui/FREE_FLOATING_DESKTOP.md). UI 창 생성/포커스/resize/close는 실행 승인 아님. 모든 instance/version/binding/data/remoteSession/origin refs 및 command ACK/sequence/expected revision을 확인. 실제 user gesture의 fullscreen/원격 조작 및 사용자 control handoff·권한 회수 적용. 다른 사용자/Workspace/Task/remote display나 cookie/frame/upload/download 접근 금지, 미승인 Plugin/임의 HTML/JS 및 unsafe Artifact 거부, 화면/selection 민감 데이터의 모델 노출 제한.

## Mini App 격리·활성화 (D-055 후보)
[Mini App](../execution/MINI_APPS.md)의 별도 untrusted origin/sandbox/CSP·제한 Host message/grant, private 기본 ACL·승인 공유·정확한 version/digest 승인, 미승인 draft 격리, 외부 송신·운영 데이터/credential/Core 직접 접근 금지. 실제 공격 부정 시험, revoke/rollback 및 audit. 생성 앱은 스스로 권한을 부여하거나 활성화하지 못한다.
