# Round 9 pre-run evaluation protocol

**Status: holdout cases and scoring materials locked; model evaluation not run.** Round 8 contributed to the selection of v12 and must not be reused as confirmatory evidence. v13 changes evaluation guidance, so it earns no new performance claim until tested under this protocol.

## Questions and arms

Answer two distinct questions:

1. **Version effect (primary):** `v13` versus `v12` on the same task.
2. **Skill effect (secondary):** `v13` versus `without_skill` on the same task.

Public specialist tools may be reported as a separate reference, never as a substitute for the no-skill causal control. All arms must share the same user request, model (including the actual served model), system settings, effort, tool permissions, time limit, and fixture hash. Randomize arm order within each `(case, model, repetition)` block. Lock versions, rubric, criteria, exclusion rules, minimum actionable lift, and statistical plan before the first generation.

## Cases and splits

Prepare at least 12 independent evaluation cases. Record provenance and avoid relying exclusively on synthetic tasks: where feasible, mix privacy-safe real requests, bug/failure reports, and authored boundary cases. Do not reuse specific data, answers, or framing from earlier holdouts. Cover varied task types such as context retrieval, repeated requests/budgets, structured transformation, delegation/file ownership, code repair, and evidence-based efficiency claims.

- **Tune:** public development cases used to improve instructions and rubrics.
- **Holdout:** evaluate the frozen v13 once against v12; if the result is used to select a version, mark it as selection data.
- **Holdback:** separately authored and stored; open only after selecting a final version. Keep answers, rubrics, and answer-file paths away from generators.

For every case, record input provenance, goal/completion criteria, exact rubric, split, repetitions, fixture and source hashes. Check for answer wording or scoring-key leakage in prompts. Keep identities and hashes in a separate lock file; do not expose private mappings to generation or grading material.

## Actual Round 9 lock status

The locked suite manifest is marked `locked_pre_run_not_executed`: 12 independently authored cases, three arms (`without_skill`, `v12`, and `v13`), and three repetitions per case and arm (108 planned runs). Generation prompts are separated from rubrics, answer keys, and the arm map. The offline audit passed the structure checks and all four locked-file SHA-256 checks. There have been zero model runs; the lock and offline checks are not model-performance results.

## Generation and isolation

The initial holdout design is `12 cases × 3 arms × 3 repetitions = 108` model runs. This is not a cost estimate. Select provider, runner, and models first, then complete a cost preflight and set a hard budget. Repetitions measure within-case generation variability; they do not increase the number of independent cases.

Run every arm and repetition in a fresh temporary workspace. Give `without_skill` no evaluation files, skill tree, or public answer scaffold; use `--no-skills` where available. Mount read-only, hash-pinned copies for v12 and v13. A directory name or `skill_invoked` flag alone does not prove isolation. Randomize arm order and retain request/response, process status, stop class, timeout, retries, sandbox identity, and mounted skill hash in operational logs.

Incomplete or duplicate pairs, missing responses, a different served model, truncated output, or missing required trace block the pair with a recorded reason. Do not silently drop failures from quality results. Log any actual spend from failed model calls in a separate cost ledger.

## Grading and inference

Use locked case-level criteria covering outcomes, user constraints, safety/authorization, output format, evidence, and efficiency behavior. Prefer deterministic checks. At least two independent, blinded raters grade subjective criteria without arm labels or raw traces; allow an explicit abstain option for uncertainty. Report agreement and criterion-level rationale.

Score each criterion as binary (pass = 1, fail = 0). Normalize each run within its case as `passed criteria / total criteria for that case`; average the three repetitions within each case and arm to obtain the case-level arm score. Give cases equal weight in cross-case comparisons. `objective_checks` validate locked rubric criteria and do not add separate bonus points.

The primary comparison is the case-level score difference `v13 − v12`. First summarize repeats within each case; cases remain the inference units. Report `v13 − without_skill` separately. Publish mean difference, number of complete pairs, number of nonzero case differences, 95% interval, two-sided test p-value, preregistered `min_lift`, failures, and missingness. Twelve cases improve testability but do not guarantee a win. With a two-sided exact sign-flip test, five or fewer moved case units cannot reach p≤0.05; adding repetitions does not change that limit. Do not select favorable results from many versions or metrics; confirm any selected version on the separate holdback.

## Autonomous skill-trigger matrix — separate experiment

Keep triggering separate from answer quality. Use natural user prompts across should-fire, should-not-fire, and near-boundary cases, without forcing the skill to load. Preserve query, agent/model, and repetition IDs. Count only an actual copied `SKILL.md` path or runtime load event as evidence. A skill-name mention, file search result, or answer content is not load evidence. If runtime traces are unavailable, report this metric as unmeasured.

## Usage, cost, and latency contract

For each run, retain provider-returned input/output/cache token usage, requested and served model, execution status and stop reason, per-call monotonic elapsed time, and tool/command/file-event traces. Calculate actual cost only when usage and dated model/currency/rate provenance are available. If provider responses expose no usage or cost, mark it `unavailable`; never convert static token counts or character counts into runtime usage. Report telemetry coverage and missingness. Keep offline validation/static bundle size separate from live model-efficiency results.

Smoke-test the runner adapter for model ID, usage, and trace support before launching the matrix. If the current agent path cannot expose this evidence, use another authorized runner that can, or leave those live metrics unmeasured. The external [Skill Eval Harness](https://github.com/adewale/skill-eval-harness) is optional orchestration, not an assumed-compatible runner.

## Win criteria

The primary v13 comparison must pass all of: (1) preregistered non-inferiority gates for safety and correctness, (2) complete paired coverage, and (3) the predeclared decision rule based on point estimate, uncertainty, and `min_lift`. Claim token/cost savings separately, and only for pairs with sufficient provider telemetry and a passed quality gate. Determine trigger success only from the separate trigger matrix. No composite score may trade away quality for cost savings.

## Pre-run gates still required

- Select a runner/provider and verify actual `served_model`, usage, cost, and trace visibility.
- Estimate cost and set the maximum run budget.
- Independently author and lock a separate post-selection holdback set.
- Implement isolated generation/grading workspaces and complete runtime leakage checks; the current static audit does not establish semantic/partial-leakage absence or runtime isolation.
- Preregister model, runner, seed, `min_lift`, test, and failure/exclusion rules.
