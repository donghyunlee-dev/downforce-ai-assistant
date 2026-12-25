# 로컬 추론과 모델 검증

확정: RTX 5080급(16GB VRAM, 32GB RAM) 참조 환경, Ollama/Qwen, 사용자 별 세션 분리, 외부 Ollama 노출 금지. 5명 사용자 요청 접수와 GPU 실행은 별개이며 초기 단일 추론 슬롯을 제안한다. Qwen3.5 9B 및 Qwen3 8B/14B 등 기존 설계 후보는 실제 설치 가능 tag/digest, 라이선스, 한국어/도구 요청 정확성, TTFT, tokens/sec, 최대 context/VRAM/RAM 실측 필수. 4K→8K→16K 비교, KV cache, GPU offload, warm/cold, 출력 길이, 품질을 기록한다. 27B/35B 무리한 CPU offload는 실시간 기본안이 아니다. 수치는 [Validation](../delivery/VALIDATION.md) 잠정 목표.
LLM Provider Port/Ollama Adapter, context composer, streaming, token budget, timeout, cancellation, error mapping, evidence 주입. 사용자 대화와 출처·도구 결과는 분리해 처리하고 모델 출력은 데이터로 취급한다. Keyword/정형 조회는 LLM 대신 실제 API/검색으로 계산. STT/TTS/embedding과 GPU 경합 시 CPU 후보 또는 큐로 조정한다. 대형 모델과 fallback 변경은 품질·성능·권한 검증 후 승인한다.

## 기억 검색 및 내부 언어 최적화
고정 Persona/승인 원칙은 매 요청 시 필요한 범위에서 주입하고 장기 지식 전체를 읽지 않는다. 정형 최신 조회, ACL 기반 기억 recall, 문서 RAG, 근거 재검증을 Context Composer에서 구분한다. Embedding/Reranking은 모델 추론과 분리된 adapter 및 비동기 queue 후보이고 CPU/GPU 경합을 실측한다. 영문을 강제하지 않고 원문/영문/JSON 구조와 다국어 embedding의 토큰 비용, 한국어 응답 품질, Recall@K, 지연을 동일 평가로 비교한다. [Memory](MEMORY.md), [언어](LANGUAGE_POLICY.md).
