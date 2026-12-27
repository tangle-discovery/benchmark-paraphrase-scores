# Excluded items and benchmarks

## Benchmarks of the five not run

- OSWorld: needs nested virtual machines; not runnable in this sandbox.
- WebArena: needs several self-hosted web applications on specific ports.
- GAIA: needs live web and tool access with unstable external services, and its
  validation set is entirely pre-cutoff, so it cannot supply a post-cutoff arm.
- Terminal-Bench 2.0: runnable with Docker, but post-cutoff (2025-11) with no
  clean pre-cutoff sibling, so it cannot supply a pre-cutoff arm.

SWE-bench Verified and Pro are out of scope because information-equivalent
paraphrase robustness is already published there (arXiv:2608.27831, -6.4 pp).

## tau-bench items dropped

A paraphrase is dropped when the independent fact-by-fact check reports anything
lost, added or changed, after retries at lower temperature.

- airline: 0 of 50 dropped.
- retail: 0 of 114 dropped.
- telecom: 0 of 164 dropped.
- banking: 1 of 97 dropped during the equivalence check.

## Incomplete runs

- banking original: 57 of 97 tasks completed (40 errored, mostly router timeouts
  and an exhausted upstream budget).
- banking paraphrase: 49 of 96 completed.
- The primary arms (airline, retail, telecom) are complete in both conditions.
