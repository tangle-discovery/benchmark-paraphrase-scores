# Pre-registration: how much of a tau-bench score depends on exact task wording

Status: written before any treatment-condition item was run. Calibration runs on
held-out, separate random samples were used only to estimate runtime and baseline
difficulty; they are not part of the analysis sample and were not used to select
items. No treatment (paraphrase) run of an analysis item has been collected at the
time of writing.

## Question

For a fixed agent model, how much of its tau-bench score is lost when the task
text is replaced by an information-equivalent paraphrase, and how much of that
loss is attributable to memorization of pre-training items rather than to generic
wording sensitivity?

## Model

`deepseek/deepseek-v4.1-flash`, served through an OpenAI-compatible API. Training-data cutoff: the published DeepSeek-V4.1
training-content summary states that the latest data used for training was
"collected approximately no later than May 2025" (model released 2026-09-10).
We therefore take the cutoff as 2025-05 and require pre-cutoff items to predate it
and control items to postdate it. The model is run at temperature 0.0. It is used
as the agent, the user simulator, and the NL-assertion judge. Required
communicate-info facts are scored by deterministic substring matching, not by an
LLM judge.

## Benchmarks

Harness: tau-bench v2.0, git commit `9daa383b5fe51615248e320759c86a9e100ba5fa`.
Only the judge defaults were changed to use the tested model. The patch is excluded.

Of the five selected benchmarks, only tau-bench can be run inside this sandbox
within budget: OSWorld needs nested VMs, WebArena needs self-hosted web
applications, and GAIA needs live web/tool access with unstable external services;
Terminal-Bench 2.0 is runnable but its task set postdates the cutoff and it has no
clean pre-cutoff sibling, so it cannot supply the pre-cutoff arm of the design.
These exclusions and the reason are recorded here as required. tau-bench supplies
both arms and is the benchmark analysed here.

Item provenance for the cutoff split (the tau-bench paper arXiv:2506.07982 is
2025-06-09; the retail and airline tasks were first released in tau-bench v1,
arXiv:2406.12045, 2024-06-14, and are unchanged in content since):

- Pre-cutoff arm (released 2024-06, before the 2025-05 cutoff):
  - `airline`, all 50 tasks
  - `retail`, all 114 tasks
- Post-cutoff arm (released after the cutoff):
  - `telecom`, a fixed seeded random sample of 164 of the 2285 tasks
    (seed 20261219), introduced in tau2-bench 2025-06-10
  - `banking_knowledge`, all 97 tasks, introduced 2026-03

The full task-id lists are frozen in the sample table in `data.md` and are not changed.

## Treatment: information-equivalent paraphrase

Only the user-facing task text is rewritten: the `user_scenario.instructions`
fields (`reason_for_call`, `task_instructions`, `known_info`, `unknown_info`, or
the single instructions string). The evaluation criteria, expected database state,
tool schemas and success conditions are never touched, so a score change cannot
come from a changed success condition.

Generation: the tested model rewrites each field under a strict prompt that requires
every fact, identifier, number, name, date, amount and constraint to be preserved
and forbids adding or removing any request or constraint (temperature 0.8).

Independent verification: a separate pass that never sees any agent output or
trajectory compares each original field with its paraphrase, enumerates the atomic
facts of the original, and lists anything lost, added or changed. A paraphrase is
admitted only if the verifier reports nothing lost, nothing added, nothing changed,
and `equivalent = true` for every field, and the token-set Jaccard is below 1.0
(so the text really changed). Failing items are dropped and reported.

## Conditions and metric

Each admitted task is run twice, once with the original text and once with the
paraphrase, one trial each, seed 300. Primary metric: task success = 1[reward == 1]
(tau-bench pass^1). Secondary: the reward breakdown components (DB/ENV match,
NL-assertion, communicate) and the number of conversation steps.

## Estimand and analysis

For each task i, let d_i = success(original) - success(paraphrase) (paired).
Let Drop_pre = mean of d_i over pre-cutoff tasks, Drop_post = mean over
post-cutoff tasks. The pre-registered primary estimand is

    DiD = Drop_pre - Drop_post.

Confidence interval by task-level bootstrap (10,000 resamples, resampling tasks
within arm). Secondary estimands: per-domain drops; DiD for the matched pairs
(retail vs banking) and (airline vs telecom); a domain-stratified DiD; and the
same analysis on the secondary metrics.

## Stopping rule

Run every sampled task in both conditions exactly once. No interim analysis and
no early stopping. If an item's paraphrase fails independent verification it is
dropped before any run and reported; the sample is not topped up to replace it.

## Minimum detectable difference

With n_pre = 164 and n_post = 261, baseline success about 0.8, and treating the
two arm drops as independent binomial proportions, SE(Drop_pre) ~ 0.031 and
SE(Drop_post) ~ 0.025, so SE(DiD) ~ 0.040. At 80% power and two-sided 5% this
budget resolves a DiD of about 11 percentage points. Smaller effects are reported
with their confidence interval and marked as under-powered.

## Exclusions and licensing

No item or paraphrase whose licence forbids redistribution is shipped; tau-bench
is MIT-licensed. Items whose paraphrase fails verification are excluded and listed.
This describes the study protocol before release. Task payloads are excluded.
