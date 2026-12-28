# 로컬 추론과 모델 검증

확정: RTX 5080급(16GB VRAM, 64GB system RAM) 참조 환경, Ollama/Qwen, 사용자 별 세션 분리, 외부 Ollama 노출 금지. 5명 사용자 요청 접수와 GPU 실행은 별개이며 초기 단일 추론 슬롯을 제안한다. Qwen3.5 9B 및 Qwen3 8B/14B 등 기존 설계 후보는 실제 설치 가능 tag/digest, 라이선스, 한국어/도구 요청 정확성, TTFT, tokens/sec, 최대 context/VRAM/RAM 실측 필수. 4K→8K→16K 비교, KV cache, GPU offload, warm/cold, 출력 길이, 품질을 기록한다. 27B/35B 무리한 CPU offload는 실시간 기본안이 아니다. 수치는 [Validation](../delivery/VALIDATION.md) 잠정 목표.
LLM Provider Port/Ollama Adapter, context composer, streaming, token budget, timeout, cancellation, error mapping, evidence 주입. 사용자 대화와 출처·도구 결과는 분리해 처리하고 모델 출력은 데이터로 취급한다. Keyword/정형 조회는 LLM 대신 실제 API/검색으로 계산. STT/TTS/embedding과 GPU 경합 시 CPU 후보 또는 큐로 조정한다. 대형 모델과 fallback 변경은 품질·성능·권한 검증 후 승인한다.

## Model Gateway / Router — 추가 제안
AI의 정체성·기억·업무 상태는 모델과 분리하여 교체 가능하게 유지한다. Model Gateway는 모델 공급자 차이를 감추되 권한/승인을 대체하지 않는다. Router는 업무 유형·난이도·데이터 민감도·도구 능력·자원·대기시간·비용 및 승인 정책에 따라 다음 후보 중 허용 경로를 선택한다.

| 분류 | 실행 후보 |
|---|---|
| 일상 대화·사내 질의·문서 분류 | Local LLM + ACL 검색 |
| 정형 수치 및 업무 상태 | 실제 DB/API 조회·계산 후 모델은 표현 |
| 복잡한 설계/추론 | 지원되는 경우 명시적으로 승인된 외부 고성능 모델 |
| 복잡한 코드 개발 | Hermes/Coding Agent와 검증된 모델 |
| STT/TTS/embedding | 경량/CPU 또는 자원 스케줄 정책 |
| Browser/Gradle/파일 처리 | 별도 CPU/RAM 작업; LLM 슬롯을 전체 업무 시간 점유하지 않음 |

외부 모델로 자동 fallback하지 않는다. 회사 데이터 반출 정책, 허용 요청·자료·공급자·비용 및 팀장 승인 조건이 확인되지 않은 경우 local 경로만 사용하거나 한계를 보고한다. Router는 아직 채택/구현되지 않았다.

## 병렬 처리 실험 후보
사용자 수와 병렬 inference slot 수는 다르다. 기준 참고값은 OLLAMA_NUM_PARALLEL=1, OLLAMA_MAX_LOADED_MODELS=1, OLLAMA_CONTEXT_LENGTH=8192이며 실제 설치 버전과 모델 지원, 메모리 실측 후에만 운영 적용한다. OLLAMA_MAX_QUEUE 등은 실제 엔진 버전의 지원 및 App Queue와의 이중 대기 동작을 확인한다. 슬롯 당 4K/8K/16K 등 Context, KV cache의 메모리 증가를 모델 구조·정밀도와 함께 측정한다. 2개 이상 병렬 슬롯 및 긴 Context는 1 슬롯을 통과한 후 평가한다. 5명 동시 접수에서 Queue 대기와 사용자별 추론/도구 실행 시간을 분리 측정한다. 5명이 동시 추론할 수 있다고 가정하지 않는다. 공식 참고: https://docs.ollama.com/faq

## Hermes 일반 업무 호환성 검증
Hermes 공식 [Quickstart](https://hermesagent.com/docs/getting-started/quickstart) 및 [Provider](https://hermesagent.com/docs/integrations/providers) 문서는 Tool 사용 시 최소 64,000 context tokens를 요구한다. P1 일반 대화의 4K/8K/16K 실험과 다르며 Ollama의 실제 context를 검증한다. 5080 16GB에서 64K KV cache/weight/runtime 메모리 및 throughput을 기록해 실제 업무 완료률과 함께 엔진 채택 여부를 판단한다. 무리하게 context 제한을 우회하거나 외부 모델로 fallback하지 않는다. Hermes 불충족 시 동일 Core의 자체 Agent Runtime 후보를 비교. [Runtime](../execution/AGENT_RUNTIME.md).

## 주제별 Context 구성 — D-050 후보
[Context Composer](CONVERSATION_CONTEXT.md)의 per-turn context manifest/cutoff 및 관련 thread/summary/memory/evidence만 선택하고 output/system/tool token reserve를 보존한다. 단일 지속 화면을 무한 context/LLM 세션과 동일시하지 않는다. Topic routing과 background summary/embedding job도 자원 Queue/예산을 사용하고 사용자 응답 지연·성능·16GB VRAM 검증. 실제 effective context 및 64GB RAM 참조 환경은 D-046/기존 실측 기준 유지.

## 소형 앱 개발 모델 검증 — D-055 후보
RTX 5080의 현재 참조 사양은 16GB VRAM/64GB system RAM(D-046)이며 기존 32GB RAM 문구는 이전 사양이다. [Mini App](../execution/MINI_APPS.md) 세부 비교: Qwen3.5 9B 일반/Agent 후보, Qwen2.5-Coder 14B(공시 약 9GB/32K; Hermes 64K 요구와 불일치), Qwen3-Coder 30B(공시 약 19GB; VRAM 초과 및 offload 실측). 모델 파일 크기와 총 VRAM 요구는 다르다. 동일한 새 앱 요구/실제 검증을 통해 코드 생성·수정·tool-call·개발 완료율, 전체 시간 및 자원 측정. 자체 제한 Coding Worker는 Hermes 불충족 시 비교. 정적 앱 재실행 자체는 LLM 호출 불필요.

## 동시성 반증 기준
[비판적 용량 분석](../delivery/CRITICAL_FEASIBILITY_REVIEW.md) 및 [F1/F5](../delivery/FEASIBILITY_GATES.md)에서 실제 64K, tool call 및 대화/Agent/embedding/개발 혼합 workload를 분리·통합 실측한다. GPU service time과 대기·prefill·decode, 모델 unload/load, 컨텍스트, 실제 사용자 완료를 분리 보고한다. 단순 tokens/sec 또는 모델 적재 성공은 서비스 인수의 충분조건이 아니다.

## D-059 적용 — 모델 능력과 서버 성능의 분리
D-059(확정): 기능 구현 가능성은 한 명의 실제 사용자가 구상된 업무를 완수할 수 있는지로 판단한다. 동시 접속 인원, GPU/CPU/RAM/스토리지 용량, 처리량, 응답/작업 속도, SLO 및 서버 확장비는 별도 운영 용량 검토로 이관하며 기능 Go/No-Go·개발 성공/실패 판정에서 제외한다. 기존 5인 운영 목표(D-006) 및 구성·측정 계획의 이력은 보존하되 현 기능 Gate의 통과 조건으로 사용하지 않는다. 모델 및 Runtime의 기능적 판단·도구 실행·결과 정확성, 호환 가능한 환경에서의 실제 동작, 권한/부서별 격리(순차 테스트 계정으로도 검증), 오류/복구/승인, 전사 확장 가능한 데이터 구조와 전체 확정 UI 등은 유지한다. 적합한 환경에서 모델의 실제 질의·도구 호출·문맥/Agent 기능 호환을 확인한다. 특정 모델과 엔진의 불일치는 조합의 실패이며 대안 실증 전 제품 자체의 불가능을 뜻하지 않는다.
