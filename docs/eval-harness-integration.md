# 평가 하네스 통합 원칙

[Skill Eval Harness](https://github.com/adewale/skill-eval-harness)는 동일 사례에서 무스킬·유스킬·이전 버전을 짝지어 비교하고, 실행 트레이스와 실제 사용량을 보고하는 Python 평가 도구다. 생성·채점의 답변 품질을 자동 최적화하는 스킬은 아니다. 이 프로젝트는 그 구현 코드를 복사하지 않고, 보편적으로 적용 가능한 평가 계약을 v13 측정 모듈에 반영했다.

## 채택한 설계

| 공개 하네스의 교훈 | v13에 반영한 원칙 |
|---|---|
| 명시적인 paired arms | 무스킬 효과, 버전 효과, 구성요소 제거, 자동 호출을 별도 질문으로 분리하고 고정된 사례·모델·반복 ID로 짝짓기 |
| tune / holdout / holdback | 개발에 사용한 세트와 선택용 홀드아웃, 끝까지 숨겨 둔 확인용 세트를 구분 |
| 누수와 잘못된 baseline | 정답·루브릭을 생성기에서 분리하고 `without_skill` 파일 접근까지 격리 |
| 사례 단위 통계 | 반복은 사례 안에서 요약하고, 사례별 짝차이·불확실성·최소 실용 개선폭을 함께 보고 |
| 독립된 trigger 평가 | 강제 로드 없이 실제 질의로 should-fire·should-not-fire·근접 사례를 시험하고 런타임 경로 증거 사용 |
| 실제 telemetry와 출처 | provider usage·가격 근거·지연·실행 종료·도구 활동을 기록하고 결측은 0이 아닌 미측정으로 표시 |

## Round 8에서 확인한 차이

Round 8은 정답과 루브릭을 별도 보관하고 생성 전에 입력을 잠갔지만, 격리 실행이 불가능해 일부 생성은 공유 작업 공간에서 재실행됐다. 스킬 조건 사이에는 과업당 한 출력뿐이었고 무스킬 팔·자동 트리거·provider 계측이 없었다. 다섯 사례 중 점수가 달라진 것은 하나뿐이며 사후 양측 정확 부호 뒤집기 p=1.0이다. 따라서 30/30 대 29/30은 이 다섯 과업에서 관측한 기술통계 차이이지 일반 승리의 증명은 아니다. [공개 Round 8 재감사](benchmark-round8.md)를 함께 본다.

## 도구 적용 경계

외부 CLI를 쓸 때는 정확한 버전과 runner adapter를 고정하고, 매니페스트 검사 → answer-safe task 준비 → 격리 실행 → 로컬 결정론 채점 → 짝비교·계측 감사 순서를 지킨다. 트리거 측정은 별도의 실제 발견 런타임이 있을 때만 수행한다. `skill-eval-harness`가 지원하는 runner 목록이 현재 에이전트 환경의 provider 사용량·모델 ID·트레이스를 보장한다고 가정하지 않는다. 매트릭스 실행 전 비용을 추정하고 한도를 정한다.

이 릴리스에는 공개 하네스의 코드나 private eval 자료를 포함하지 않았다. 다음 비교를 위한 사전 설계는 [`round9-protocol.md`](round9-protocol.md)에 있으며, 이는 실행 결과가 아니다.

## 출처

- [README](https://github.com/adewale/skill-eval-harness) — paired variants, split discipline, trace, token/cost, trigger surfaces.
- [Lessons Learned](https://github.com/adewale/skill-eval-harness/blob/main/LESSONS_LEARNED.md) — hidden splits, filesystem isolation, real trigger evidence, telemetry provenance.
- [Commands](https://github.com/adewale/skill-eval-harness/blob/main/docs/commands.md) — paired lift, uncertainty and noise checks, cost/token summaries.
- [Vocabulary](https://github.com/adewale/skill-eval-harness/blob/main/docs/vocabulary.md) — case inference units, split, trigger/load evidence.
