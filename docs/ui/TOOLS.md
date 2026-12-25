# 내부 Terminal 및 원격 Browser

## 요구
비서 웹 UI 내부에서 Terminal popup이 작업 과정을 실시간 보여주고 여러 Browser popup에서 AI의 사이트 검색·결과 및 사용자 직접 조작을 지원한다. 사용자별 Tool instance/remote process/session 격리, AI 작업 위치 표시, 승인·감사와 복구가 필수이다.

## 기술 검토안
Terminal: xterm.js 렌더러 → 인증된 WebSocket → Local Execution Agent → PTY(node-pty 후보 또는 OS별 PTY 구현) → 제한된 작업 sandbox. 스트림 stdout/stderr, exit status, resize, cancel/close, heartbeat, reconnect. Shell 권한은 인증된 사용자/Task 권한의 교집합이다. 운영 Shell의 무제한 접근을 제공하지 않는다. 위험 명령, 파일 변경, 네트워크/권한 변경은 팀장 승인 필요. 명령 allowlist, 구조화 작업 요청, quota, timeout, 작업 경로 제한, 민감 로그 마스킹.
Browser: 사용자별 Chromium/Playwright context/process, 별도 cookie/session/artifact. 브라우저 UI에 원격 화면을 스트리밍(noVNC/WebRTC 후보)하고 사용자 입력/AI 명령을 충돌 없이 중재한다. 아래 단계에서 실제 사이트의 iframe/X-Frame-Options/CSP, 로그인, 다운로드, 팝업, 인증 정책을 검증한다. iframe은 허용된 콘텐츠에만 사용하며 외부 모든 사이트 표시를 보장하지 않는다. 계정 비밀번호/토큰은 모델·로그에 전달하지 않는다. 사이트 문서에서 명령을 읽어도 Tool을 호출하지 않는다.
Tool 후보: open_terminal, execute_command, open_browser, navigate_browser, open_document, update_task, close_window. UI를 열거나 포커스하는 행위와 파일/네트워크/외부 상태 변경 행위의 권한을 구분한다.
## 수용
독립 터미널/브라우저 각각 2개 이상, 사용자 간 쿠키/PTY/작업 파일 분리, 실시간 표시·resize·취소 및 세션 만료, 승인 우회 거부, 작업 실패 보고, 원격 채널 장애 후 복구, 접속 정책 및 브라우저 제약 확인. iframe/원격 브라우저 기술 선택은 검증 전 후보이다.
