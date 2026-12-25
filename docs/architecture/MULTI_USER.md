# 다중 사용자·작업 실행

## 확정 요구
5명이 동시에 질문 및 작업 요청을 할 수 있어야 한다. 사용자별 브라우저 로그인, 대화 세션, 작업 상태, 파일, 실행 결과, Workspace를 독립 관리한다. 동일 모델을 공유하되 추론 상태나 KV cache가 다른 세션으로 혼입되어서는 안 된다. 팀 공유 공식 지식은 ACL 내에서 공유하며 개인 기억과 원본 대화는 분리한다.

## 제안 모델
userId → sessionId → conversationId/messageId → taskId → runId/executionId → workspaceId/windowId. 모든 서버 요청에서 인증 principal과 리소스 소유권을 검증하며 프런트 ID는 인가 근거가 아니다. 작업은 별도 Sandbox/Worktree/Branch, 제한된 credential, 저장 경로, 브라우저 Context/프로필로 격리한다. 팀장 관제는 승인된 업무 메타데이터만 보며 개인 원문은 권한 정책을 따른다.

| Queue | 목적 | 후보 정책 |
|---|---|---|
| Task Queue | 요청 수집, 우선순위·의존성·승인 대기 | 사용자별 fair scheduling, aging, deduplication |
| Inference Queue | GPU 추론·context 예산 | 초기 1 슬롯, bounded FIFO, 공정성·취소; 실측 후 확대 |
| Execution Queue | Shell/Browser/Hermes/외부 API 작업 | 작업별 자원 lock, 의존성, timeout, 순차/제한 병렬 |
사용자가 5명이라는 요구는 동시에 5개 모델 인스턴스 실행을 의미하지 않는다. 긴 작업을 비동기 접수하고 taskId를 반환; 대기/진행/승인/완료 이벤트, reconnect 후 상태 조회를 제공한다. Priority, Preemptive, Time Slicing은 가능한 지점과 안전한 checkpoint에서만 검토하며 외부 쓰기 실행 중 강제 선점을 하지 않는다. CPU/GPU/RAM 자원 예산·파일 lock·Git branch lock·작업별 최대시간을 적용한다.
상태: RECEIVED → QUEUED/WAITING_DEPENDENCY → RUNNING → AWAITING_APPROVAL → QUEUED → RUNNING → SUCCEEDED/FAILED/CANCELLED/UNKNOWN. 실제 작업이 중지된 이후 자원 반환, UNKNOWN은 대조 후 수동 확인. 멱등 키+payload hash, checkpoint·retry·resume, 오류 및 이벤트 sequence 기록. 실행 중 중단된 작업은 완료라고 표시하지 않는다.