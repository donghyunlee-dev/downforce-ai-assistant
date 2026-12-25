# 변경 이력

## 2026-12-25 — 기획 기준선
- 최초 기획 BRD/PRD/Architecture/API/Data/Infra/Validation 및 draw.io의 상세 계약, 논리 모델, 검증 계획을 보존하고 후속 요구를 연결.
- 추가 요구: 5명 멀티 사용자, 팀장 승인 및 협업, 성장 기억, Help Desk, UI-001~012, 원격 Terminal/Browser, Hermes 자기 확장.
- Public 개발 저장소와 비공개 운영 지식을 분리. 공개 템플릿 기준 개발 구조, Windsoft UI 제외.
- AGENTS/CLAUDE 및 향후 문서 동기화 규칙 추가. 구현 없음.
- 결정 D-001~D-027. 기준선은 기획 검토 상태이며 모든 기능 Gate NOT_RUN.
## 2026-12-25 — Jarvis Workspace 기술 검토 보완
- D-012(확정 목표)/D-019(설계 후보)의 누락 상세를 보완: 실제 PTY·복수 Remote Chromium, iframe 한계와 화면 스트림, Window/Tool/Session 제어 및 AI/사용자 이관, 실행 보안, 참조 장비 자원 추정, PoC 수용 기준.
- 영향 문서: ui/TOOLS, architecture/ARCHITECTURE 및 WORKSPACE_TOOLS.drawio, api/EXTENSION_CONTRACTS, operations/INFRA, security/SECURITY, delivery/ROADMAP·EXTENSION_TESTS, 문서 인덱스.
- 사용자 요청: 본 대화의 GitHub 문서 비교 및 누락 보완. 기술 상세는 설계 제안, D-025/D-026 미결 유지. 기존 확정 요구·P1~P6·SSH 연결 유지. 구현 및 실제 측정 없음.


## 2026-12-25 — 최초 설계 대화 대조 보완
- 기존 BRD/PRD/Architecture/API/Data/Infra/Validation 및 draw.io 반영 여부 확인. 상세 원설계 유지.
- D-006 확정 5명 사용자 요구와 초기 BRD/검증 계획의 미결 표현 정합화; GPU 슬롯/SLA만 검증 대상임을 명확히 함. 팀장 승인 역할 정합화(D-007).
- D-002 및 D-017에 따라 SSH listener/목적지 방향, 사내 IP 비의존, P2 직접 추론 경로 제거 및 검증 기준 명시. 실제 운영 설정 변경 없음.
- 초기 공개 기술 사례와 참고 링크를 BENCHMARKS.md로 등록(D-028, PROPOSED); 실제 검증 완료로 간주하지 않음.
- 문서 수정만 수행. 모델 성능·네트워크·GitHub 연동 등 기능 Gate는 계속 NOT_RUN.

## 2026-12-25 — 자기 확장형 기능 개발 상세 보완

- 기존 D-013/D-021 및 UI-012와 이번 자기 확장 검토를 대조하고 누락된 Level 1~4, capability 축적·재사용, 5080 개발 Queue, Hermes 비동기 개발/실제 Terminal 상태, 원요청 재개, 동적 Plugin runtime/Manifest, Excel Viewer 초기 범위, 격리·rollback, 세부 PoC와 수용 검증을 보완.
- D-029~D-030는 설계 후보, D-031은 미결. 기존 팀장 승인 필수, 공개/비공개 경계 및 P1~P6 단계 유지. 실제 개발/환경 검증 없음.
- 영향: 실행/PLUGINS와 draw.io, Architecture, PRD, Desktop Shell, API 계약, Memory, Data, Security, INFRA, ROADMAP, EXTENSION_TESTS, frontend/backend 개발 구조 및 문서 인덱스.
