# 결정 등록부

기준일 2026-12-25. CONFIRMED=사용자가 채택한 요구, PROPOSED=설계 후보, OPEN=미결, SUPERSEDED=교체, VERIFIED=검증 완료. 현재 기능 구현 및 실제 장비 검증 없음. 설계 후보를 승인된 구현 결정으로 오해하지 않는다.

| ID | 상태 | 결정 및 범위 | 근거 / 상세 |
|---|---|---|---|
| D-001 | CONFIRMED | IT팀 전용 시작 후 부서별 확장; 개발팀원형 AI 비서 | 12-23 기획 / BRD |
| D-002 | CONFIRMED | React 자체 웹 UI, Java Spring Boot, GCP HTTPS 인증/중계, RTX 5080 참조 로컬 Ollama/Qwen, SSH reverse tunnel, Ollama 직접 공개 금지 | 12-23 기획 / Architecture |
| D-003 | CONFIRMED | GitHub 문서·코드·Projects·Issues·댓글·PR 지식원; 정형 업무 상태 GraphQL/REST, 문서는 RAG | 12-23 기획 / Data |
| D-004 | CONFIRMED | 공식 지식·경험·원본 이력 분리; 공식 우선; 검토 승인 경험만 공유 재사용; 모델 재학습이 목적 아님 | 12-23·25 성장형 설계 |
| D-005 | CONFIRMED | P1~P6 단계 구축/검증 후 확정; 실제 구현 시작 별도 승인 | 12-23·25 |
| D-006 | CONFIRMED | 5명 동시 사용자, 브라우저 별 독립 세션, 작업, 결과; 공유 모델과 데이터 경계 분리 | 12-25 개발 검토 |
| D-007 | CONFIRMED | 팀장 승인 없이 위험·의사결정 업무 실행 금지. AI는 책임을 지지 못하며 오류 가능성을 전제. 협업 및 감사 필수 | 12-25 성장형 설계 |
| D-008 | CONFIRMED | 한국어 대화/업무 문서 기본; AI 성장 데이터 영문 또는 모델 최적 형식 허용 | 12-25 |
| D-009 | CONFIRMED | Slack 및 메일 협업 방향 | 12-25 |
| D-010 | CONFIRMED | Help Desk 오류·기능 추가·문의 접수, 직접 답변, 미해결 개발팀 전달, 업무 GitHub 기록 | 12-25 |
| D-011 | CONFIRMED | UI-001~012 모든 요구 채택, 고정 메뉴 및 Dashboard 제외 | 12-25 UI 채택 |
| D-012 | CONFIRMED | 웹 내부 Terminal/복수 Browser 팝업에서 작업 진행/검색 결과 가시화 목표 | 12-25 기술 검토 요청 |
| D-013 | CONFIRMED | Hermes가 부족한 기능을 개발해 내부 Excel 창 등으로 제공하는 자기 확장 목표; 등록/활성의 검증 및 팀장 승인 필수 | 12-25 기술 검토/UI 채택 |
| D-014 | CONFIRMED | Public 제품 개발 repo, main/README, License 미설정; 회사 데이터 분리 | 12-25 |
| D-015 | CONFIRMED | 개인 공개 React/Spring Boot template 구조 참고, Windsoft UI 완전 제외; Claude Code 중심 문서 분할 | 12-25 최신 요청 |
| D-016 | CONFIRMED | 새 결정 발생 시 관련 상세 GitHub 문서/등록부 자동 동기화, 공개 범위 내 문서 변경 상시 승인; 구현 승인 아님 | 12-25 최신 요청 |
| D-017 | PROPOSED | P2 Knowledge Service 별도 배치, PostgreSQL, Lucene BM25/Nori 우선, 필요 시 pgvector/embedding | 기존 v0.1 |
| D-018 | PROPOSED | 단일 추론 슬롯 및 제한된 Queue; Task/Inference/Execution Queue, priority/fairness/aging/checkpoint; 실측 후 확대 | 12-23·25 |
| D-019 | PROPOSED | xterm.js·PTY·WebSocket, Chromium/Playwright/remote view, sandbox, tool schema; Dockview/react-rnd 평가 | 12-25 |
| D-020 | PROPOSED | SOUL/BRAIN/MEMORY/ACTION, identity 파일, 분류 기억, Memory Manager, Redis·Graph RAG 후보 | 12-25 |
| D-021 | PROPOSED | Plugin Manifest/Registry, Git worktree, CI test/build, immutable artifacts, approval/rollback | 12-25 |
| D-022 | PROPOSED | 지식/실행/Help Desk API와 논리 모델 확장; 버전 등 구현 세부 미확정 | 본 문서화 |
| D-023 | SUPERSEDED | 기존 단일 기본대화/일반 관리자형 Workspace UI 표현 → D-011 독립 Desktop Shell. 기능 및 수용 시험은 유지 | 12-25 |
| D-024 | OPEN | 모델 태그/digest·양자화·context·slot/SLA·VM/OS·인증 방식·사내 데이터 GCP 전송/보존·조직 접근 범위 | 검증/승인 필수 |
| D-025 | OPEN | 템플릿 실제 버전 호환성, base package, DB 마이그레이션, UI/원격 화면 기술, 플러그인 배포 계약, 메시지 발신 승인 정책, Slack/메일 공급자 | 구현 전 |
| D-026 | OPEN | 기존 설계의 목표 지표 및 P5/P6 이후 확장 단계 순서/범위, 다중 사용자 실제 부하 성능 | 검증 전 |
| D-027 | OPEN | Public이 아닌 운영 업무 저장소의 이름·ACL·보존·연동 자격증명 | 사용자 별도 승인 |

## Help Desk 세부 요구 추적 (2026-12-25)
| ID | 상태 | 결정 및 범위 | 근거 / 상세 |
|---|---|---|---|
| D-028 | CONFIRMED | D-010 명확화: 직원의 직접 접수, AI 직접 답변 및 해결 지원, 미해결 개발팀 전달, 자체 해결 건 포함 모든 요청·처리 결과의 승인된 비공개 업무 GitHub 기록 | 사용자 아이디어 / [Help Desk](../product/HELP_DESK.md) |
| D-029 | PROPOSED | 데이터 문의의 권한 내 읽기, 요청 진행 상태 조회·결과 안내, Help Desk/Developer/Knowledge 역할 분리 및 공용 모델의 Prompt/Tool/ACL 분리, P6 내부 기능별 개발 순서, 성과 지표 | 12-25 설계 제안 / Help Desk 및 관련 검증 |
| D-030 | OPEN | 직원 인증, 알림 채널, 비공개 업무 GitHub 구성, 자동 기록·알림 사전 승인 범위, 지표 정의/목표치, 단계별 일정 | 구현 승인 전 확정 |
