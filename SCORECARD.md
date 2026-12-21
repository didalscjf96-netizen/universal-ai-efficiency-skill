# Evidence Scorecard — Universal AI Efficiency v13

## 한국어

### 핵심 결론

**v13의 라이브 모델 성능은 아직 평가되지 않았습니다.** 현재 공개 가능한 성능 비교는 이전 버전 v12의 Round 8 결과뿐이며, 작은 사례 집합의 탐색적 신호이지 v13의 성능이나 일반적 우월성을 입증하지 않습니다.

### 이전 버전 v12: Round 8 홀드아웃

| 평가 조건 | 점수 | 과업별 최소 기준 통과 | 정적 지침 번들 토큰 합계 |
|---|---:|---:|---:|
| v11 | 29/30 | 4/5 | 5,147 |
| **v12** | **30/30** | **5/5** | **3,600** |
| 과업별 공개 전문 스킬 대조군 | 29/30 | 4/5 | 6,432 |

- 다섯 과업 가운데 실제 점수 차이는 위임 과업 하나의 한 기준(1/6점)이었습니다. 나머지 네 과업은 모든 조건이 6/6이었습니다.
- 사후 양측 정확 부호 뒤집기 검정은 v11 및 공개 대조군 비교 모두 **p=1.0**이었습니다. 통계적으로 확립된 승리로 해석할 수 없습니다.
- 정적 지침 번들 토큰은 `cl100k_base`로 센 문서 크기입니다. v12 합계는 v11보다 30.1%, 공개 비교 번들 합계보다 44.0% 작았지만, 이는 실제 실행 토큰·비용·시간 절감 측정이 아닙니다.
- Round 8은 다섯 과업에 조건별 응답 하나씩을 사용했습니다. 반복 신뢰도, 무스킬 대조군, 자동 로드/트리거는 평가하지 않았습니다. 블라인드 분리는 공유 작업 공간에서 절차적으로만 이뤄졌으며 파일시스템 격리는 없었습니다.

### v13: Round 9 상태

12개 사례, 3개 비교 팔, 팔·사례별 3회 반복(총 108회)을 계획하고 사전 잠갔습니다. **모델 실행은 0회**이므로 모델 응답 품질, 실제 토큰 사용량, 비용, 지연시간, 도구 trace, 자동 로딩 결과는 없습니다. 오프라인 감사 통과는 사례·파일 구조 및 결정론적 계산 검산 결과이며 성능 점수가 아닙니다. 네 사례는 별도 사람 검토가 남아 있습니다.

### 공개 가능한 주장 범위

정확한 표현은 “Round 8에서 v12가 5개 과업 중 30/30을 기록했으며, 비교 점수 차이는 한 과업의 한 기준뿐이고 사후 검정 p=1.0이었다”입니다. 이 결과를 v13의 점수, 전반적 우월성, 실제 사용 비용·시간 절감으로 표현하지 마세요.

### 근거 자료

- [Round 8 결과 및 방법론 재감사](docs/benchmark-round8.md)
- [Round 9 오프라인 사례 감사](docs/round9-offline-audit.md)
- [Round 9 사전 실행 프로토콜](docs/round9-protocol.md)
- [v13 아카이브 매니페스트 및 SHA-256](releases/v13/manifest.json)

---

## English

### Bottom line

**Live-model performance has not yet been evaluated for v13.** The only public comparative scores are from Round 8, which tested the previous v12 release. They are an exploratory signal from a small case set—not evidence of v13 performance or general superiority.

### Previous release v12: Round 8 holdout

| Evaluation condition | Score | Task-level minimums passed | Static instruction-bundle tokens |
|---|---:|---:|---:|
| v11 | 29/30 | 4/5 | 5,147 |
| **v12** | **30/30** | **5/5** | **3,600** |
| Task-matched public specialist-skill comparison | 29/30 | 4/5 | 6,432 |

- The only score difference across five tasks was one criterion (1/6 point) on the delegation task. All conditions scored 6/6 on the other four tasks.
- The retrospective two-sided exact sign-flip check returned **p=1.0** for both the v11 and public-comparison contrasts. This is not a statistically established win.
- Static instruction-bundle token totals were counted with `cl100k_base`. v12's total was 30.1% below v11 and 44.0% below the public comparison bundles, but these are document-size counts—not measured runtime tokens, cost, or time savings.
- Round 8 used one response per condition on each of five tasks. It did not measure repeatability, include a no-skill arm, or test autonomous loading/triggers. Blinding was procedural in a shared workspace; filesystem isolation was not enforced.

### v13: Round 9 status

The pre-registered plan contains 12 cases, three comparison arms, and three repetitions per case and arm (108 planned runs). **Zero model runs have been completed.** There are no model-quality scores, provider token usage, actual cost, latency, tool traces, or autonomous-loading results. Passing the offline audit means that case/file structure and deterministic calculations were checked; it is not a performance result. Four cases still require separate human review.

### Claim boundary

Accurate wording: “In Round 8, v12 scored 30/30 across five tasks; the score difference was one criterion on one task, and the retrospective test returned p=1.0.” Do not present this as a v13 score, a general superiority claim, or measured runtime cost/time savings.

### Evidence

- [Round 8 results and methodological re-audit](docs/benchmark-round8.md)
- [Round 9 offline case audit](docs/round9-offline-audit.md)
- [Round 9 pre-run protocol](docs/round9-protocol.md)
- [v13 archive manifest and SHA-256](releases/v13/manifest.json)
