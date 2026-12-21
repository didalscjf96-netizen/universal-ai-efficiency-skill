# Universal AI Efficiency

A reusable agent skill for improving prompts, context use, tool calls, delegation, and execution efficiency while preserving correctness, safety, and authorization boundaries. It loads only relevant guidance and keeps efficiency claims tied to quality and evidence.

**Release: v13** · [한국어 README](README.md)

![Cinematic dark-indigo key visual with three floating translucent 3D workflow panes linked by a luminous cobalt trail and cyan light nodes](assets/promo-image.png)

[Evidence scorecard](SCORECARD.md) · [Release notes](RELEASE_NOTES.md) · [29-second product promo video (MP4)](assets/promo-video.mp4) · [Korean subtitles (SRT)](assets/promo-video.ko.srt) · [Korean narration script](PROMO_VIDEO_SCRIPT.ko.md) · [Promotional copy](PROMO_COPY.md)
[Five-page Korean guide (PDF)](assets/uaie-v13-guide.ko.pdf) · [Cover](assets/cover.ko.png) · [Skill overview](assets/skill-explainer.ko.png) · [Module map](assets/module-map.ko.png) · [Operating principles](assets/operating-principles.ko.png) · [Scorecard](assets/scorecard-infographic.ko.png)

## What changed in v13

The measurement module now separates no-skill, previous-version, and component-ablation questions; requires paired experimental identity, filesystem isolation, `tune`/`holdout`/`holdback` discipline, and leakage checks; treats cases as the inference unit; separates autonomous trigger/load tests from answer quality; and records provenance for provider usage, cost, and latency, including missing-data rules. [Skill Eval Harness](https://github.com/adewale/skill-eval-harness) is cited as an optional evaluation tool, not as a skill optimizer.

## Round 8 results: scope and limits

On five Round 8 tasks, v12 scored 30/30 criteria, while v11 and the task-matched public specialist-skill comparison each scored 29/30. Static `cl100k_base` instruction-bundle totals were 3,600 for v12, 5,147 for v11, and 6,432 for the public comparison. But the paired case-level score difference occurred in **only one of five cases**, at one criterion out of six. A retrospective two-sided exact sign-flip check is `p=1.0` against both v11 and the task-matched public set; this is not evidence of statistical or general superiority.

Round 8 had no `without_skill` arm, generation repetitions, autonomous-load test, or provider-reported token/cost/latency telemetry. Blind separation was procedural in a shared workspace, not filesystem-isolated. See the [Round 8 re-audit](docs/benchmark-round8.md) and [evaluation-harness integration note](docs/eval-harness-integration.md).

Round 9 plans 12 cases and 108 runs, but zero model runs have been completed. There are no v13 model-performance, actual cost/latency, or autonomous-loading measurements yet. See the [offline case audit](docs/round9-offline-audit.md) and [public scorecard](SCORECARD.md).

## Use

If your agent runtime supports `.skill` imports, use the [v13 archive](releases/v13/universal-ai-efficiency-v13.skill). Otherwise, place `SKILL.md` and `references/` together in the location required by that runtime; supported formats vary.

Verify the archive:

```bash
(cd releases/v13 && sha256sum --check SHA256SUMS)
```

## Contents

- `SKILL.md`: entry point and conditional module routing
- `references/`: prompt, context retrieval, request sharing, delegation, execution, and measurement guidance
- `docs/benchmark-round8.md`: retrospective statistical and methodological audit
- `docs/eval-harness-integration.md`: adopted ideas and integration boundaries
- `docs/round9-protocol.md`: pre-run design for a fresh holdback study; not a result
- `docs/round9-offline-audit.md`: Round 9 offline case/calculation audit; not a performance result
- `SCORECARD.md`: bilingual scorecard with evidence scope and claim boundaries
- `RELEASE_NOTES.md`, `PROMO_COPY.md`, `assets/`: release notes and promotional materials
- `PROMO_VIDEO_SCRIPT.ko.md`, `assets/promo-video.ko.srt`: narration script and Korean subtitles
- `releases/v13/`: installable archive, checksum, and package manifest

## License

Licensed under the MIT License. Copyright (c) 2026 꼬마봇. See [LICENSE](LICENSE) for the full terms.
