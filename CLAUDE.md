# Claude Code 프로젝트 지침

먼저 [AGENTS.md](AGENTS.md)를 읽고 준수한다. 이 파일은 Claude Code의 진입점이며 상세 설계는 [docs/README.md](docs/README.md)에 있다.

## 시작 순서
- git status, 최신 HEAD, 작업 범위 확인.
- [결정 등록부](docs/governance/DECISIONS.md), [로드맵](docs/delivery/ROADMAP.md), 해당 단계 [수용 기준](docs/delivery/VALIDATION.md) 확인.
- 구현 승인 전에는 설계·계획만 작성한다. P1부터 시작하며 이전 Gate 통과 증거 없이는 후속 단계 전체 구현을 금지한다.
- frontend와 backend는 각 README의 공개 템플릿 기반 구조와 제외 정책을 적용한다.
- 변경 계획, 테스트 목록, 위험도, 예상 산출물을 개발팀장에게 제시한 후 승인 범위 안에서 작업한다.
- 업무 설명·보고·사용자 UI는 기본 한국어. 내부 memory schema는 영어 허용.
- AGENTS.md와 문서 간 불일치 또는 미결 기술 선택을 발견하면 승인 전에 명확히 한다.

성장형 기억·팀워크 개발 전 [Memory](docs/ai/MEMORY.md), [Persona](docs/ai/PERSONA.md), [언어 정책](docs/ai/LANGUAGE_POLICY.md), [승인 정책](docs/security/APPROVAL.md)을 읽고 요구 D-032~D-038와 수용 테스트를 대조한다. 실제 사내 데이터/기억을 공개 개발 repo에 작성하지 않는다.
