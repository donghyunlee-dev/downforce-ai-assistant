# Mini App 개발·검증 계획

> D-055 PROPOSED · D-056 OPEN · 전 항목 NOT_RUN. 기존 P1~P6와 D-045를 유지하며 새 범위의 최종 확정·구현은 별도 승인.

## 개발 의존성과 검증 순서
- 기존 G1 실제 로컬 모델·Queue, G-AGENT 범용 실행, Sandbox 격리/Artifact, Window/Tool SDK 및 승인/인가·감사를 우선 검증한다.
- 승인 후 generic static scaffold + 실패 테스트 기반 코드 생성·실제 build·격리된 private Preview를 PoC. 배송비 계산 사례를 하드코딩하지 않는다.
- 공통 Registry·버전·storage·launch grant, activation 및 rollback, 지속 대화의 origin continuation 및 Mini App Host Window를 연결한다.
- 사용자별 설정 보존·공유 정책과 capability-backed/managed runtime은 별도 위험 평가·검증을 거쳐 기존 전체 범위와 조율한다.

| Gate | 시험 | 통과 증거 |
|---|---|---|
| G-APP-GENERATE | 자연어로 독립 소형 앱 생성, 개발 Terminal 표시 | 실제 files/source hash, 실패 test→구현→test pass/build/브라우저 증거, 업무 규칙 검증 |
| G-APP-GENERIC | 최초 보는 서로 다른 2개 이상 앱 | 사례별 Core/API/Window renderer 변경 0, 실제 결과 및 app registration |
| G-APP-LIFECYCLE | draft→승인→activate→close→재접속→launch | 승인 전 활성화 0, 실제 version/asset digest 일치, 동일 앱 재생성 없이 실제 계산 |
| G-APP-VERSION | 새 기능 수정·회귀·승인·rollback | 구버전 유지, invalid/stale approval 거절, grant/instance version 일치, 백업 복원 |
| G-APP-SECURITY | XSS, 외부 전송, 임의 Host API, cross-user/app, 악성 파일/asset/origin, 취약 dependency | unauthorized 접근 및 운영 부작용 0, 격리 및 revoke 확인, 실제 시도 결과 |
| G-APP-UI | 자유 배치 복수 창, resize/minimize/close/reopen | 동일 Host Renderer, 실제 app ready/ACK 분리, 사용자 창 상태 및 결과 독립 |
| G-APP-RESOURCE | 5인 동시 접수/개발 대기, actual model/tool calls/build/runtime | 16GB VRAM/64GB RAM 실측, OOM/누수 방지·제한 응답, 정적 재실행 시 LLM/전용 서버 process 불필요 |
| G-APP-DATA | private 기본, 승인 공유, 데이터 저장/삭제/백업 | ACL·schema·소유권·scope·retention·권한 회수 검증, public repo 저장 0 |

## 수치 및 기술 결정
모델/quant/tool adapter/Hermes 호환, SDK/iframe/격리 origin/스토리지·DB 스키마, app 권한/승인 template/공유·보존 및 quota, 실제 사용 시나리오·성능 목표는 D-056 OPEN. Static app의 범용 생성 가능성이 복잡한 DB/인증/ERP 연동 개발의 품질 보장을 뜻하지 않는다. 실장비에서 모델별 first-pass 성공/재시도 횟수/검증 완료율, TTFT, 실행시간, 모델 대기와 CPU build 시간, peak VRAM/RAM/disk를 동일 테스트 조건으로 비교. FAIL/BLOCKED/NOT_RUN을 PASS로 표현하지 않는다.
