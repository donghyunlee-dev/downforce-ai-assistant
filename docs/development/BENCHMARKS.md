# 초기 기술 벤치마킹 및 PoC 후보

기준: 2026-12-23 기획 대화의 공개 자료 조사. 개별 프로젝트의 설명과 시연을 참고한 사례이며 설치·실행·성능·라이선스 적합성은 아직 검증하지 않았다. D-002 자체 UI 개발, D-011 OS 기반 Shell, D-017~019 설계 후보를 우선한다. 영화/제품 화면을 그대로 복제하지 않으며 기능과 기술 검증에만 활용한다.

| 공개 사례 | 참고 범위 | 적용 판단 |
|---|---|---|
| [Open WebUI](https://github.com/open-webui/open-webui) | Ollama 연동, 자체 호스팅, 지식 베이스, 대화 및 권한/Agent 관리 | 벤치마킹·비교 PoC 전용, 제품 UI는 자체 개발 |
| [Local-first Jarvis](https://github.com/RetroVentures-Hayden/Jarvis) | Ollama, Whisper, Piper, HUD, 독립 대화 창 | 음성 파이프라인과 시각화 참고; 한국어 및 운영 보안 실측 필요 |
| [LiveKit](https://github.com/livekit/livekit) | WebRTC 실시간 음성, STT/LLM/TTS, 발화 감지 | 연속 대화·끼어들기 확장 후보; 초기에는 Push-to-Talk |
| [Dockview](https://dockview.dev/docs/overview/introduction/) | 창 분리/이동/크기 조절/레이아웃 보존 | OS Shell의 자유 배치, Canvas 등 UI-001~012에 맞는지 별도 검증 |

## 공개 시연 영상
- [I Built Jarvis That Runs Entirely on My Computer](https://www.youtube.com/watch?v=BgpRjk4Yoqk)
- [Install JARVIS From Scratch](https://www.youtube.com/watch?v=dCQqW8x5eUA)
- [My Jarvis AI Assistant](https://www.youtube.com/watch?v=FiOTrxq9ckM)

시연은 로컬 음성·자동화·업무 지식 활용 개념의 참고이며 운영 안정성, 동시 사용자 수 또는 한국어 정확성의 증거가 아니다.

## 구현 검증 자료
- [Ollama Qwen 모델 후보](https://ollama.com/library/qwen3.5), [Embedding](https://ollama.com/library/qwen3-embedding), [Context](https://docs.ollama.com/context-length), [Streaming](https://docs.ollama.com/capabilities/streaming)
- [Spring AI Ollama](https://docs.spring.io/spring-ai/reference/integrations/models/ollama/chat.html), [MCP Client](https://docs.spring.io/spring-ai/reference/mcp/client/index.html), [GitHub MCP 설정](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md)
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [MeloTTS](https://github.com/myshell-ai/MeloTTS), [브라우저 마이크 권한](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)

모델 및 라이브러리의 버전/다운로드 크기/라이선스/실행 시 메모리를 PoC 시점에 재확인한다. Tailscale/WireGuard와 인증 Gateway 경유 연결도 초기 비교안이었으나 D-002의 기본 연결은 SSH 역방향 터널이다. Port Forwarding을 통한 Ollama 직접 노출은 제외한다. [검증 계획](../delivery/VALIDATION.md)과 [확장 검증](../delivery/EXTENSION_TESTS.md)을 따른다.
