# Hermes 기반 자기 확장 및 Dynamic Plugin

## 목표
AI 비서가 미구현 기능을 발견하면 RTX 5080 참조 환경의 Hermes Agent를 통해 설계·개발하고 승인된 기능을 현재 사용자 업무창으로 제공하도록 한다. 기능이 없을 때 단순 불가 답변으로 끝내지 않되 자율 개발과 배포를 구분한다. 팀장 승인, 검증, 격리가 없으면 활성화하지 않는다. 코어 승인/인증/정책/감사는 자가 수정 대상이 아니다.

## Excel Viewer 사례
사용자 Excel 파일 첨부 → 파일 검증/권한과 작업 Context 확인 → Registry에서 Excel Viewer 검색 → 미구현이면 요구사항, 보안·파일 크기·기능 범위·테스트 계획 작성 → 승인된 독립 작업 공간에서 Hermes 개발 작업 접수 → branch/worktree/sandbox 생성 → 실패 테스트 우선 → 구현·unit/integration/UI tests·lint/build·보안 검토 → 사용자/팀장에게 결과, 변경 diff, 실제 검증 근거 및 rollback 보고 → 팀장 명시 승인 → 버전 고정 artifact 등록 및 활성 → 기존 Workspace에 Excel viewer Window instance 열고 사용자 파일 표시. Viewer 읽기 전용부터; 수식·매크로 실행 금지, 파일 내용은 인가된 사용자·작업에만 제공. 지원하지 않는 형식 또는 구현/검증/승인 실패 시 이유와 대안 표시. 완료 전 기능을 동작했다고 표현하지 않는다.
## 제안 구조
Plugin Registry: toolId, name, version, apiVersion, input/output schema, UI entry, permissions/capabilities, resource limits, artifact hash, source commit, dependencies, origin, signature/approvalRef, status. 독립 frontend Window component 또는 격리 iframe, local API/tool adapter. Core와의 단방향 검증된 계약만 사용; 동적 arbitrary eval/import 원칙적으로 금지. 로딩 전략과 배포 위치는 검증 전 후보.
Lifecycle REQUESTED → DESIGN → AWAITING_DEV_APPROVAL → BUILDING → TESTING → REVIEW → AWAITING_ACTIVATION_APPROVAL → REGISTERED/ACTIVE → DEPRECATED/REVOKED (FAILED 및 CANCELLED 가능). build/test는 제한 Sandbox, 네트워크/파일/credentials scope와 자원 quota. Quality Gate: unit, integration, API contract, security checks, UI test(Vitest/Playwright 후보), reproducible build, provenance/hash, error handling, rollback, 독립 운영. 검토 승인된 immutable artifact만 allowlist registry에 등록. 승인되지 않은 코드를 UI 또는 서버에 실행하지 않는다.
Queue가 장기 작업을 비동기로 처리, progress/cancel/timeout/failed, retry 전에 상태 대조. 업무에 필요한 코드, 테스트, 사용자 사용법, 실행/실패·한계를 승인된 저장소에 기록하고 Memory 후보로 재사용한다. 새 모델 가중치 학습이나 임의 self-modifying core가 아니다.
