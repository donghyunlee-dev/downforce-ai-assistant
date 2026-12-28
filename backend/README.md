# Backend 개발 구조

Public Spring Boot Java Template의 Gradle Groovy / feature / profile / migration / test를 계승한다. Clean Architecture로 feature 내부 의존성을 제어하며 P1 BFF 단일 애플리케이션부터 구현(승인 후), P2에서 Local Knowledge Service 분리 제안. 코드 scaffold와 실제 모듈 생성은 이번 문서 작업에 포함하지 않는다.
```text
backend/
  settings.gradle
  build.gradle
  gradle/wrapper/
  bff/
    build.gradle
    src/main/java/<base-package>/
      auth/
      conversation/
      workspace/
      gateway/
      inference/
      config/
      observability/
    src/main/resources/
      application.yml
      application-local.yml
      application-dev.yml
      application-prod.yml
      logback-spring.xml
    src/test/
  knowledge-service/
    build.gradle
    src/main/java/<base-package>/
      conversation/
      inference/
      github/
      knowledge/
      memory/
      task/
      execution/
      approval/
      workspace/
      helpdesk/
      plugin/
      collaboration/
      voice/
      config/
      observability/
    src/main/resources/db/migration/
    src/test/
```
각 feature는 필요에 따라 domain(model/policy), application(usecase/port), adapter(in/web & out/persistence/provider), config; 단순 feature는 불필요한 추상 계층 금지. HTTP Controller→Use Case→Domain/Port←Adapter 방향, 다른 feature persistence 직접 접근 금지. JPA entity와 domain/DTO 역할 분리, transaction boundary는 application use case. API naming 일관성, Bean Validation, Problem Detail, timeouts, trace/audit. Spring AI/Ollama Adapter는 정책 실행 권한 없음. BFF는 사용자 인증 및 API/stream 중계; Knowledge Service는 로컬 데이터와 GitHub, Agent/Execution. Hermes/PTY/Browser는 language-independent Local Execution Agent port 후보로 별도 계약. mTLS/서명 토큰·ACL·실행 게이트.
JDK·Boot/Spring AI 버전 및 base package는 PoC 호환성 확인 후 고정. DB PostgreSQL, migration 후보, P1 영속 데이터 없음. 테스트는 테스트 전용 fixture, 실제 통합·E2E 환경 사용. [템플릿](../docs/development/TEMPLATES.md), [아키텍처](../docs/architecture/ARCHITECTURE.md).

## Hermes 개발 Agent와 Plugin 경계 (설계 후보)

plugin/task/execution/approval feature의 Port로 Hermes Adapter, capability lookup, immutable artifact 검증 및 activation/rollback, 지속 가능한 원요청 continuation을 설계한다. Hermes가 직접 Core를 수정하거나 자체 승인·배포하지 않는다. 기존 Local Execution Agent 및 Job/Approval을 재사용하고 backend 서비스 모듈 확대는 별도 검토한다. [자가개발 설계](../docs/execution/PLUGINS.md) 참조.


## 업무 동시성 및 교체 가능한 실행 엔진 — 후보
기존 물리 배치는 유지하고 사내 서비스 내부 feature를 task, scheduler, inference, execution, approval, workspace, knowledge, observability로 분리한다. Task Scheduler의 독립 Task/Inference/Execution Queue, 정책·승인·이벤트, model/agent adapter, checkpoint와 결과 라우팅은 [Task Scheduler](../docs/execution/TASK_SCHEDULER.md)에 상세화한다. Control Plane이 상태와 인가를 소유하며 Hermes/Tool은 Runtime adapter로 한정한다. PostgreSQL 정본, 초기 단일 추론 슬롯, Spring AI/Workflow 도구 및 Model Router는 별도 검증/승인 후 확정한다. P1의 영속화 미포함 원칙 및 P1~P6 Gate를 보존한다.

## 범용 Agent Runtime 기준선
기존 task/execution/approval에 AgentRuntimePort 및 Hermes Adapter 우선 PoC, 필요 시 자체 Spring AI + 격리 Worker Adapter를 비교한다. 하나의 runtime이 agent loop를 수행할 때 Core가 같은 loop를 중복하지 않는다. Artifact feature 후보는 파일 저장/검증/hash/ref/다운로드·ACL을 관리; 작업 임시 코드와 제품 개발용 Plugin Job은 구분한다. Core가 인증·대화·Task/상태·승인·감사를 소유하고 runtime ID와 실제 결과를 매핑한다. P1 단순 모델 연결은 유지하며 범용 실행 PoC를 P2 기반 이후 우선 검증. [Runtime](../docs/execution/AGENT_RUNTIME.md).

## 전사 Knowledge 개발 경계 — D-048 후보
Knowledge Service 내부 catalog, source, ingestion, knowledge, retrieval, evaluation, memory, authorization feature로 논리 분리; 기존 feature 구조를 활용하며 Core를 부서별 복제하지 않는다. SourceConnectorPort/ParserPort/EmbeddingPort/VectorSearchPort/LexicalSearchPort/StructuredSourcePort/KnowledgeQueryPort 및 versioned schema/profile, PostgreSQL migration/RLS 및 outbox 후보. 상세 [전사 데이터 설계](../docs/data/KNOWLEDGE_DATABASE.md) 및 [작업 분해](../docs/delivery/KNOWLEDGE_DELIVERY.md). 실제 코드/DDL 구현은 승인·TDD 후.

## Continuous Conversation feature — D-050 후보
기존 conversation/task/knowledge/memory feature를 확장하고 Channel/Topic/Thread/Turn/Part·ordered events, TopicRoutingPort/ContextComposer/PrivateRecallPort/SummaryJob, task origin mapping과 ACL repository로 분리한다. PostgreSQL DDL/이벤트 idempotency/summary CAS 및 test-first 구현은 승인 후. [DB](../docs/data/CONVERSATION_DATA_MODEL.md) 및 [개발 작업](../docs/delivery/CONVERSATION_DELIVERY.md).

## 작업과 Window 바인딩 — D-053 후보
workspace/window/tool instance/binding 및 UI Command Dispatcher·View Coordinator, task/run/sandbox/remote session/Artifact refs를 Core의 기존 feature/Port로 연계. 창 제어 command ACK와 실행 Tool/Task 성공 상태 분리. Task/Conversation origin refs와 사용자/리소스 ACL, layout revision, idempotency/sequences/reconnect; [Tool 계약](../docs/ui/MULTI_WINDOW_TOOLS.md), [개발 검증](../docs/delivery/MULTI_WINDOW_DELIVERY.md). 실제 모듈/SDK 확정 및 구현은 승인 별도.
