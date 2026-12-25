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
      identity/
      memory/
      organization/
      experience/
      task/
      execution/
      approval/
      policy/
      reporting/
      audit/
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

Memory Manager의 domain/application port는 LLM/embedding/검색 adapter, 원본 source, review/authority와 분리한다. Knowledge Sync와 Memory Worker는 초기 knowledge-service의 비동기 모듈 후보이며 별도 컨테이너 분리는 부하 검증 후 결정한다. Redis는 선택적 cache이며 영속 기억의 정본이 아니다. 정책과 실행 Gateway는 모델 및 Hermes의 직접 DB/운영 credential 접근을 차단한다. [기억](../docs/ai/MEMORY.md), [언어 정책](../docs/ai/LANGUAGE_POLICY.md).
