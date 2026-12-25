# 단계별 개발 로드맵

기존 P1~P6 순서와 Gate는 확정 요구. 새로운 요구의 구체적 배치는 후보이며 개발팀장 승인 후 진행한다. P1부터 Gate 증거가 쌓인 후 다음 단계 승인. 모든 Gate NOT_RUN.

| 단계 | 업무 범위 | 선행/검증 |
|---|---|---|
| P1 | 공개 template 기반 독립 frontend/BFF, 인증, 최소 자체 Command Bar, 실제 로컬 Ollama, SSH reverse tunnel, SSE, 취소, Queue | G1 |
| P2 | 사내 Knowledge Service, GitHub read-only, 정형 Project/Issue/문서 조회, 출처·세션·권한 | G2 |
| P3 | snapshot/revision, RAG/Lucene 평가, sync/삭제/ACL/복구 | G3 |
| P4 | persona, 경험/Memory Manager 후보, 검토 및 문서 초안, 허용된 경험 재사용 | G4 |
| P5 | STT/TTS, UI-001~011, Desktop Foundation, AI Context/Cursor, Virtual Desktop·restore·Canvas·Auto Layout | G5 및 G5-UI |
| P6 | Job/Approval/Policy Gateway, 승인된 GitHub 변경, 5명 다중 사용자 검증, Slack/메일, Help Desk | G6, G6-COLLAB/HELP |
| 확장 A | 독립 Terminal, 복수 원격 Browser, 작업 과정 가시화, Local Agent/隔離 | G-TOOLS |
| 확장 B | Hermes 자가개발, Dynamic Plugin UI-012, Excel Viewer 검증 예시 | G-PLUGIN |
| 확장 C | CPU/GPU 최적화, 필요 시 Redis/Graph RAG/추가 Skill/다부서 확장 | 검증 및 별도 승인 |

P1 구현 승인 전: 실제 장비/OS/JDK/Boot/Node/모델 tag와 네트워크, 인증 및 데이터 반출 정책 확인; source template dependency 검증. P2 전 업무 GitHub 비공개 접근 범위. P4 전 지식 검토자와 보존; P5 전 UI library 선정, P6 전 승인 위험도 및 채널/대상 정책. Approval 및 ACL 기본 정책은 P1부터 적용, P6에서 실제 위험 작업 자동화. 다중 사용자 격리는 처음부터 구현 범위에 반영; 처리량은 G1/G6 검증. P1 초기에 전체 기능 scaffold/가짜 동작 구현 금지.

## Help Desk 세부 단계 — P6 내부 후보
접수·대화형 답변 → 승인된 GitHub 기록 및 이관 알림 → 처리 상태 조회·결과 안내 → 확인된 해결 경험의 정제 및 지식 축적 → 승인된 제한적 진단/업무 처리 순서로 검토한다. 앞선 P1~P5 및 G6 의존성은 유지하며 제한적 운영 작업은 별도 승인한다. [상세 요구 및 지표](../product/HELP_DESK.md).
