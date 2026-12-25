# 로컬 추론과 모델 검증

확정: RTX 5080급(16GB VRAM, 32GB RAM) 참조 환경, Ollama/Qwen, 사용자 별 세션 분리, 외부 Ollama 노출 금지. 5명 사용자 요청 접수와 GPU 실행은 별개이며 초기 단일 추론 슬롯을 제안한다. Qwen3.5 9B 및 Qwen3 8B/14B 등 기존 설계 후보는 실제 설치 가능 tag/digest, 라이선스, 한국어/도구 요청 정확성, TTFT, tokens/sec, 최대 context/VRAM/RAM 실측 필수. 4K→8K→16K 비교, KV cache, GPU offload, warm/cold, 출력 길이, 품질을 기록한다. 27B/35B 무리한 CPU offload는 실시간 기본안이 아니다. 수치는 [Validation](../delivery/VALIDATION.md) 잠정 목표.
LLM Provider Port/Ollama Adapter, context composer, streaming, token budget, timeout, cancellation, error mapping, evidence 주입. 사용자 대화와 출처·도구 결과는 분리해 처리하고 모델 출력은 데이터로 취급한다. Keyword/정형 조회는 LLM 대신 실제 API/검색으로 계산. STT/TTS/embedding과 GPU 경합 시 CPU 후보 또는 큐로 조정한다. 대형 모델과 fallback 변경은 품질·성능·권한 검증 후 승인한다.
