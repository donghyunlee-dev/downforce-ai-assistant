# Claude Code 프로젝트 지침

먼저 [AGENTS.md](AGENTS.md)를 읽고 준수한다. 이 파일은 Claude Code의 진입점이며 상세 설계는 [docs/README.md](docs/README.md)에 있다.

## 시작 순서
- git status, 최신 HEAD, 작업 범위 확인.
- [결정 등록부](docs/governance/DECISIONS.md), **[프로젝트 완료 및 인수 기준](docs/delivery/DEFINITION_OF_DONE.md)**, [로드맵](docs/delivery/ROADMAP.md), 해당 단계 [수용 기준](docs/delivery/VALIDATION.md)과 [확장 검증](docs/delivery/EXTENSION_TESTS.md) 확인. 완료 기준은 모든 세션 및 개발팀 작업에 적용한다.
- 구현 승인 전에는 설계·계획만 작성한다. P1부터 시작하며 이전 Gate 통과 증거 없이는 후속 단계 전체 구현을 금지한다.
- frontend와 backend는 각 README의 공개 템플릿 기반 구조와 제외 정책을 적용한다.
- 변경 계획, 테스트 목록, 위험도, 예상 산출물을 개발팀장에게 제시한 후 승인 범위 안에서 작업한다.
- 업무 설명·보고·사용자 UI는 기본 한국어. 내부 memory schema는 영어 허용.
- AGENTS.md와 문서 간 불일치 또는 미결 기술 선택을 발견하면 승인 전에 명확히 한다.

## 범용 실행 기준
[Agent Runtime](docs/execution/AGENT_RUNTIME.md) 및 G-AGENT 수용 기준을 우선 읽는다. 일반화되지 않은 사례별 기능 개발로 범용 Agent 요구를 충족했다고 표시하지 않는다. Hermes 일반 실행 PoC/대안 비교, 별도의 제품 개발 승인 및 P1~P6 Gate 유지.

## 완료 보고 및 인수
작업 시작 시 해당 DOD/요구/테스트 ID와 필요한 증거를 명시한다. 범용 Agent PoC를 본격 UI 개발보다 우선 검증하도록 계획하고 기존 Gate 승인 절차를 지킨다. 구현 후 팀장이 선정하는 신규 목표 최소 3개를 제품 기능 추가 없이 실제 수행하고 증거를 제출한다. FAIL/BLOCKED/NOT_RUN, Mock·하드코딩·정적 화면은 완료가 아니다. 팀장 최종 인수 승인 전 프로젝트 완료를 선언하지 않는다.
