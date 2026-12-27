# Independent recheck: retail tau-bench paraphrase study

Date: 2026-12-19. Verifier run, clean environment. Model `openai/deepseek/deepseek-v4.1-flash` at temperature 0, tau2-bench commit `9daa383b5fe51615248e320759c86a9e100ba5fa`.

## Sample

From the `results/retail.csv` table in `data.md` (114 retail tasks, all with both `orig_reward` and `para_reward`), a fixed seed-1 sample of 6 task ids, drawn according to the original sampling rule (sorted string ids, `random.Random(1).sample(ids, 6)`):

    ['113', '61', '94', '89', '84', '105']

## Comparison

The original condition was rerun with domain `retail`, `task_set_name retail`, agent and user simulator `openai/deepseek/deepseek-v4.1-flash`, temperature 0.0, `CommunicateScorer.SUBSTRING`, `max_steps 60`, seed 300. The NL-assertion judge default was patched to the tested model.

| task_id | shipped orig | my orig | shipped para | my para |
|---|---|---|---|---|
| 113 | 1.0 | 1.0 | 1.0 | not run |
| 61 | 1.0 | 1.0 | 1.0 | not run |
| 94 | 1.0 | 1.0 | 1.0 | not run |
| 89 | 1.0 | 1.0 | 1.0 | not run |
| 84 | 1.0 | 1.0 | 1.0 | not run |
| 105 | 0.0 | 0.0 | 0.0 | not run |

Original condition: 6/6 shipped `orig_reward` values reproduced exactly.

## The paraphrase condition could not be re-run

The recheck had no access to the exact rewritten text.

Because the exact shipped paraphrase text is the treatment input, the shipped `para_reward` values cannot be independently reproduced here. Note that for all 6 sampled tasks the shipped `para_reward` equals the shipped `orig_reward` (five 1.0, one 0.0), so the shipped drop is 0.0 on this sample.

## Verdict

The six original scores agree. No rewritten condition was reproduced.
