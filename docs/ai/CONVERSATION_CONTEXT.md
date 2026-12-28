# 지속 대화 Context · Memory 관리

> D-050 상세 후보. D-004 공식 지식/경험/원본 이력 구분 및 D-047 전사 지식/Vector 품질, ACL/승인 정책 유지. NOT_RUN.

## 저장층
| 종류 | 저장·접근 | 활용 |
|---|---|---|
| Raw Transcript / Tool Evidence | 사용자·조직 소유, 원문 보존/회수; append-only version/tombstone, 전사 검색 제외 | timeline 및 증거 |
| Working Context | 선택 Turn의 최근 메시지·열린 질문·Task checkpoint·허용 refs | 현재 model call |
| Episodic Summary | Thread별 segment/rolling summary, watermark·근거·private ACL | 과거 대화 복원 |
| Personal Memory | 선호·안정된 업무 설정·명시 기억, scope/유효기간·근거 | 관련 사용자 후속 대화 |
| Decision / Feedback | 제안/확정/철회된 결정, 정정, 검토자 및 근거 | 적용 scope·승인 상태 재확인 |
| Experience / Procedural | 검증된 문제/조건/해결/검증/제약, candidate→review→approved/revoked | 기존 K7 기반 공유/성장 |
| Official Knowledge | D-047 Knowledge Service/승인 원천 revisions | 공식 업무 사실·근거 |

Task 상태/운영 수치/최신 정책은 Memory의 요약을 정본으로 삼지 않고 실제 API/DB/Knowledge Service의 현재 혹은 as-of 정보로 재조회한다. 개인 선호와 회사 사실을 혼동하지 않는다. Persona/승인 규칙은 관리형 설정이며 학습된 사용자 문장으로 자동 변경되지 않는다.

## Context Composer
요청의 allowed principal/org·scope/ACL/policy version 및 accepted cutoff, route된 Thread/Task와 선택 화면·artifact를 검증한다. 각 input 항목의 provenance, validity, priority/token count를 manifest에 기록.

| 우선순위 | 구성 |
|---|---|
| 보호 고정 | 시스템 정책·Persona·권한/안전 최소 계약(손실 압축 금지) |
| 최상 | 현재 요청·명시 ref/reply-to·열린 질문·최근 관련 Turn·Task 최신 checkpoint/승인 scope |
| 근거 | Knowledge Retrieval 실제 source evidence/typed facts·필요 Tool 및 사용자 선택 결과 |
| 복원 | 해당 Conversation summary/segment 및 relevant original spans |
| 기억 | 관련 personal/decision/approved experience 및 근거 참조 |
| 출력 | 답변·도구 사용 token reserve 및 safety margin |

모델 tokenizer/effective context를 기준으로 budget = context limit − output reserve − system/tool overhead − safety margin. 보호 필수 데이터가 너무 크면 사용자 범위 좁히기/필요 근거 재검색/한계 보고. 16K 예시 가설: system/policy/tool 2K, output 3K, margin 1K, request/recent 3K, evidence 4K, summary/memory 3K. 모델별 actual token 실측 후 조정. Hermes 64K 제약 및 5080 16GB VRAM 검증 유지. 무한 history/장기 GPU 세션으로 해결하지 않는다.

Manifest에는 source refs/revisions/model digest/tokenizer/context policy version/cutoff/ACL/policy version·selection reason 및 token count. 프롬프트 원문 전문은 보존 정책 및 민감도 승인된 경우 제한 저장, 일반 logs에는 secret/개인 원문 제외. 모델 호출 직전과 tool 실행/답변 공개 직전 재인가. 복합 입력은 Part별 Context와 결과/근거를 분리하고 명시적 인가된 참조는 연결한다.

## 요약 전략
메시지 token threshold, idle/주제 전환, 업무 완료, 명시적 요청을 기준으로 요약 job 등록. 사용자 응답 경로에서 전체 history 동기 요약을 강제하지 않고 기존 유효 summary와 최근 원문을 활용. summary job은 낮은 우선순위 inference/embedding queue와 slot/time budget에 포함하고 일반 요청 지연을 실측한다.
- Segment summary에는 source message/Part ID·sequence range, goal/entity/time, confirmed facts/uncertain hypotheses, 결정/열린 질문·다음 행동 및 완료 상태, evidence/task/artifact refs, sensitive scope, version/profile/digest, coverage watermark.
- Rolling summary는 기존 summary+증분 원문으로 갱신하되 반복 요약의 정보 손실을 방지하기 위해 원문 span/anchor 보존 및 원문 기반 재요약/검증 주기 후보. 생성된 요약은 원문보다 높은 권위가 없다. 중요 숫자/경로/ID/승인 scope는 typed source 또는 원문 재확인.
- 요약 job은 cutoff/expected summary version 고정, source/assignment/ACL 변경 또는 newer revision 존재 시 CAS/재계산. gap을 건너뛴 watermark 금지, job 멱등/재시도. 실패 시 이전 유효 summary 또는 원문 fallback.
- 주제 정정/분기/삭제/권한 철회 시 영향 summary/index/cache invalidation 및 필요한 재구축. 요약 승인이 공용 knowledge 승인으로 이어지지 않는다.

## Memory 추출·검토·회수
명시 기억 요청, 반복되는 안정적 선호, 확정/철회된 의사결정, 검증된 Task 경험/팀장 피드백에서 후보 생성. 일회성 대화/개인 민감정보/자격증명은 무차별 기억 금지. 항목은 근거 span/source revision, owner/scope, type, status·confidence, supersedes/review·validity/expiry, delete lineage를 보유. 사용자 요청 personal memory는 별도 승인된 저위험 정책과 사용자 조회·수정·삭제·pause 제어 후보 범위에서만; AI가 공용/공식 지식 자가 승격 금지. 위험·권한 변화·제품 정책·공용 경험 승격은 기존 승인 규칙.

Recall: 인가된 private namespace 내 exact/topic/entity/keyword/vector 후보 + 별도 공식 Knowledge Query Port. relevance·시점·source authority/승인·Task 목표 및 다양성 재정렬, 원문·출처·scope 재검증. 현재 업무 사실은 official/live evidence 우선, 개인 선호는 최신 명시적 항목 우선, 충돌 시 버전/상태 표시 및 확인. 최소 항목만 context에 전달. 검색 실패 시 알려진 최신 근거와 부족한 범위 보고. 기억이 새 업무 실행 승인이나 권한 증표가 아님.

공용 경험 승격은 원본 대화 복사가 아니라 정제·마스킹된 검증 경험 및 evidence refs를 승인된 별도 Knowledge entity/revision으로 저장. 기존 D-047 Space/grant·source ACL 교집합. private 대화/vector/summary와 공용 index는 물리 또는 강제 namespace/ACL·generation 분리. 삭제/철회 시 원문와 derived summary/vector/cache/manifest/경험 회수 계획과 보존·backup 정책 적용. 이미 다운로드된 파일의 물리적 회수는 보장하지 않는다.

## 오류 대응 및 재현성
추출 결과의 schema/근거·secret 검사/dedup/검토. 유사 표현을 사실 하나로 자동 병합하지 않음. 과거 대화/업무 완료를 지어내지 않으며 불명확한 ref는 질문. Context 중 사용자 scope/Topic 정정·회수 시 후속 tool 및 공개 재인가, 위험 답변 차단/감사. 모델 교체/재부팅 후 DB+summary+memory에서 재구성, KV cache/Hermes 내부 세션 bitwise 복구 불필요. [품질 인수](../delivery/CONVERSATION_DELIVERY.md) 및 기존 K1~K8/G-AGENT/ACL·승인 시험 연계.
