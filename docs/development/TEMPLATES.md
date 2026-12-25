# 공개 템플릿 적용 기준

실제 개인 계정 Public Repository 내용을 확인했다. 소스 복제/비즈니스 기능 구현은 이번 기획 범위가 아니므로 경로·의존성·설계 기준을 지정한다.

## Frontend
[react-javascript-template](https://github.com/donghyunlee-dev/react-javascript-template), 조회 ref master (Git tree/branch 조회 SHA 2591301a09405ed1ad248ee9faf255a754ad4542).
확인한 package.json: React 19.3.1, React DOM 19.3.1, Vite 8.3.4, React Router 8.5.0, TanStack Query 5.105.0, Zustand 5.0.16, axios 1.20.0, TailwindCSS 4.3.3, ESLint 10.13.0 (범위 버전이며 실제 설치/빌드 미검증). ES Modules/JSX, dev/build/lint/preview.
원본 src/app/{components,layouts,navigation,providers,router,stores,styles}, src/modules/{auth,home}, src/shared/{api,components,config,constants,hooks}, src/pages 구조를 참고. 원본 MainLayout은 @windsoft/ui AdminShell 의존, 고정 LNB, header/footer. **재사용 금지**: @windsoft/ui 패키지/import, Windsoft logo/design system/asset, AdminShell/LNB/Dashboard 및 원본 UI 컴포넌트 의존. lockfile은 dependency 제거 후 새로 생성; 검사 시 @windsoft/ui 참조/번들 없음. 자체 Tailwind DesktopShell/CommandBar/Window components로 대체. 중복 UI store는 단일 관리 경로로 정리. 실제 의존성·Node LTS 호환성은 P1 검증.
## Backend
[spring-boot-java-template](https://github.com/donghyunlee-dev/spring-boot-java-template), master (조회 SHA 48708631a696ae72bc1b34c894b5bd8f432ac9d6).
확인한 build.gradle: Gradle Groovy, Java toolchain 25, Spring Boot 4.1.2, io.spring.dependency-management 1.1.7, WebMVC, HttpClient5/RestClient, Validation, Spring Data JPA, QueryDSL 5.0.0 jakarta, Flyway, MySQL driver, Actuator, MapStruct 1.6.3, Lombok, p6spy, JUnit Platform. config, feature/controller/service/impl/dto/data/entity, resources/application-local/dev/prod.yml, Flyway migration, logback, tests.
적용: Gradle Wrapper, profile/설정 분리, feature별 모듈 경계, 테스트·HTTP adapter·validation·Actuator. 원본 com.windsoft와 sample auth/task1은 신규 프로젝트에 이식하지 않는다. PostgreSQL 제안과 호환하도록 MySQL/Flyway 의존 변경 후보; p6spy는 개발용 제한 및 민감정보 검토. 기존 설계 Java 21 후보와 template Java 25의 차이는 OPEN, Spring Boot/Spring AI/JDK 호환 실제 build로 확정. QueryDSL 등은 필요할 때만 사용한다. 패키지명·포트·DB는 승인 전 미결.
