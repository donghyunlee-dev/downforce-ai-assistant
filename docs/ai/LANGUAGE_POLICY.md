# 언어 및 기계 최적화 정책

## 확정 요구

사람에게 전달되는 대화, 음성, 업무 문서, Slack, Email, Help Desk, 작업 진행·결과 보고, 승인 요청은 한국어가 기본이다. 기술 용어/코드/라이브러리/고유명사는 원문을 유지한다. AI의 성장을 위해 저장하는 내부 기억은 사람의 가독성을 강제하지 않으며 영문, 원문, 구조화 데이터 등 모델 효율에 적합한 형식을 허용한다. 사람에게 다시 보여줄 때 한국어로 표현하고 근거를 제공한다.

## 영역별 표현 후보
| 영역 | 표현 |
|---|---|
| 사용자 대화 및 공식 업무 문서 | 한국어 Text/Markdown |
| 보고 및 승인 UI | 한국어; 기계 처리 필드는 JSON/Enum |
| Persona/System Prompt | 영어 또는 한국어 비교 후 결정 |
| Semantic/Episodic | 영어 또는 원문, JSONB/텍스트/Vector |
| Procedural | 구조화 JSON, 영문 Skill 또는 Runbook 참조 |
| Organizational | 원문 및 관계형 ID/Enum |
| Reflection | 영어 또는 구조화 데이터 |
| Embedding | 수치 벡터 + 모델/차원/원문 revision |
| 로그/이벤트 | 구조화 JSON 및 영문 code; 비밀 제외 |

모든 내용을 영어로 번역하는 것이 항상 더 빠르거나 정확하지 않다. 모델 Tokenizer와 한국어 이해, 변환 손실, 검색 정확도에 따라 결정한다. 고유 업무 용어·숫자·조건·코드 식별자와 원문 출처를 보존하고, 다국어 Embedding 및 원문/정규화 검색을 평가한다. 벡터만 저장해 의미·근거·정정 능력을 잃지 않는다.

## 설정 스키마 후보

```yaml
language:
  human_interface:
    default: ko-KR
    conversation: ko-KR
    documentation: ko-KR
    reporting: ko-KR
    approval: ko-KR
    slack: ko-KR
    email: ko-KR
  machine_interface:
    system_prompt: auto
    persona: auto
    memory: auto
    reflection: auto
    skill: auto
    logging: en
  memory:
    format: structured_json
    preserve_original_source: true
    preserve_domain_terms: true
    multilingual_embedding: true
    deduplication: true
    version_control: true
  governance:
    policy_change_requires_approval: true
    memory_audit_enabled: true
```

`auto`는 테스트로 선택할 내부 언어(영문 또는 원문)를 뜻하며 구현·운영 설정 파일은 아직 작성하지 않는다. `identity/LANGUAGE_POLICY.md`는 실행 Persona를 구성할 후보이며 이 설계와 일치시킨다. 승인 및 접근권한은 언어 또는 기억에 의해 결정하지 않는다. 원문 열람, 수정·폐기·복구는 접근 및 승인 정책에 따라 감사한다.

## 검증
동일한 한국어·영어 혼합 사내 모의 지식으로 원문/영문/구조화 후보를 비교하여 Recall@K, 근거 정확성, 토큰 수, 검색/생성 지연 및 번역 손실을 기록한다. 언어 변경과 모델 교체 후에도 기존 지식의 의미, 출처, 권한을 보존한다. 내부 영문 데이터가 사용자 응답·승인·공식 문서의 한국어 기본 방침을 변경하지 않는지 확인한다.
