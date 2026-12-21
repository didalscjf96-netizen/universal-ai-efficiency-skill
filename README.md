# Universal AI Efficiency

정확성·안전성·권한 경계를 지키면서 AI 작업의 프롬프트, 문맥, 도구 호출, 위임, 실행 효율을 높이는 재사용형 스킬입니다. 필요한 안내만 선택해 읽고, 효율 주장은 품질·측정 근거와 함께 확인합니다.

**릴리스: v13** · [English README](README.en.md)

![짙은 남색 공간에서 세 개의 반투명 3D 워크플로 패널을 코발트 광선과 빛나는 시안색 노드로 연결한 시네마틱 키비주얼](assets/promo-image.png)

[공개 성적표](SCORECARD.md) · [릴리스 노트](RELEASE_NOTES.md) · [1분 3초 제품 설명 영상 (MP4)](assets/promo-video.mp4) · [영상 자막 (SRT)](assets/promo-video.ko.srt) · [내레이션 원고](PROMO_VIDEO_SCRIPT.ko.md) · [홍보 문구](PROMO_COPY.md)
[5장 PDF 가이드](assets/uaie-v13-guide.ko.pdf) · [표지](assets/cover.ko.png) · [스킬 설명](assets/skill-explainer.ko.png) · [상황별 모듈 지도](assets/module-map.ko.png) · [실행 원칙](assets/operating-principles.ko.png) · [성적표](assets/scorecard-infographic.ko.png)

## v13 변경

측정 모듈을 보강해 무스킬·이전 버전 대조를 분리하고, 짝 조건·파일 격리·tune/holdout/holdback·누수 검사를 명시했습니다. 사례 단위 통계와 트리거/자동 로드 검사를 답변 품질 평가에서 분리하고, 제공자 사용량·비용·지연의 출처 및 결측 처리 규칙을 추가했습니다. [Skill Eval Harness](https://github.com/adewale/skill-eval-harness)는 선택적 평가 도구로 소개하며, 스킬 최적화기로 취급하지 않습니다.

## Round 8 결과의 정확한 범위

Round 8의 다섯 과업에서 v12는 30/30, v11과 과업별 공개 전문 스킬 대조군은 각각 29/30을 받았습니다. 정적 `cl100k_base` 지침 번들 합계는 v12 3,600, v11 5,147, 공개 대조군 6,432였습니다. 그러나 사례별 점수 차이는 **다섯 사례 중 위임 한 사례만 1/6점**이었습니다. 사후 양측 정확 부호 뒤집기 검정은 v11 및 과업별 공개 대조군 모두 `p=1.0`이므로, 이 결과는 통계적·전반적 우월성 증명이 아닙니다.

R8에는 무스킬 대조군, 생성 반복, 자동 로드 시험, 실제 제공자 토큰·비용·지연 계측이 없었습니다. 블라인드 분리는 공유 공간에서 절차적으로 이뤄졌지만 파일시스템 격리는 보장되지 않았습니다. 세부는 [Round 8 재감사](docs/benchmark-round8.md)와 [평가 하네스 통합 노트](docs/eval-harness-integration.md)를 참조하세요.

Round 9는 12개 사례·108회 실행을 계획했지만 모델 실행은 0회입니다. 따라서 v13의 모델 성능, 실제 비용·지연, 자동 로딩 측정은 아직 없습니다. [오프라인 사례 감사](docs/round9-offline-audit.md)와 [공개 성적표](SCORECARD.md)를 참조하세요.

## 사용

에이전트 환경이 `.skill` 아카이브 가져오기를 지원하면 [v13 아카이브](releases/v13/universal-ai-efficiency-v13.skill)를 사용하세요. 지원 형식이 다른 환경에서는 `SKILL.md`와 `references/`를 함께 배치하세요. 설치 경로와 지원 방식은 에이전트 런타임에 따라 다릅니다.

아카이브 확인:

```bash
(cd releases/v13 && sha256sum --check SHA256SUMS)
```

## 구성

- `SKILL.md`: 작업에 맞는 지침 모듈을 선택하는 진입점
- `references/`: 프롬프트, 문맥 회수, 요청 공유, 위임, 실행·측정 등 조건별 절차
- `docs/benchmark-round8.md`: 기존 결과의 사후 통계·방법론 재감사
- `docs/eval-harness-integration.md`: 공개 평가 하네스에서 채택한 원칙과 적용 경계
- `docs/round9-protocol.md`: 새 홀드백 평가의 사전 설계안(실행 결과 아님)
- `docs/round9-offline-audit.md`: Round 9 오프라인 사례·계산 검산 보고서(성능 결과 아님)
- `SCORECARD.md`: 결과 범위와 근거 한계를 정리한 한영 공개 성적표
- `RELEASE_NOTES.md`, `PROMO_COPY.md`, `assets/`: 출시 노트와 홍보 자료
- `PROMO_VIDEO_SCRIPT.ko.md`, `assets/promo-video.ko.srt`: 설명 영상 원고와 한국어 자막
- `releases/v13/`: 설치 가능한 아카이브, 체크섬 및 패키지 매니페스트

## 라이선스

MIT License로 배포합니다. 저작권 표기는 `Copyright (c) 2026 꼬마봇`이며 전체 조항은 [`LICENSE`](LICENSE)에서 확인할 수 있습니다.
