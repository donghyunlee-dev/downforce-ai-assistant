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
