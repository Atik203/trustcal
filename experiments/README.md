# Experiments

Index of every experimental run for the trustcal pipeline. One folder per experiment; each contains a detailed report (`README.md`) and the raw artifacts under `artifacts/`. Planning records for future work packages live in [`next/`](next/).

| ID | Date (UTC) | Phase | Experiment | Status | GPU cost | Report |
| --- | --- | --- | --- | --- | --- | --- |
| `gate0` | 2026-09-16 | Ph 0 | Vanilla MAD reproduction (Du et al. 2023) — Gate 0 | ✅ PASS | see report | [gate0/README.md](gate0/README.md) |
| `p0` | 2026-11-09 | Ph 0 | P0 engineering hardening and release | ✅ RELEASED — gate 13/13, 514 tests | 0 (local/offline) | [p0/README.md](p0/README.md) |
| `n1_smoke` | 2026-11-18 | N1.0 | 18 GB test-only smoke: 8–9B vLLM trio + Qwen3.8/Gemma/Mistral Q4_K_M + two mocks | ✅ PASS — 6 debates, schema valid | **$0** (university slice) | [n1_smoke/README.md](n1_smoke/README.md) |
| `concurrency_test` | 2026-11-24 | N1.0 | Serving/concurrency tuning on a 96 GB RTX PRO 6000: CUDA graphs, 4- vs 8-way, retrieval cache A/B, S2 pacing gate | ✅ 8-way = 172.7 debates/h (3.3× the eager baseline) | **$2.30** | [concurrency_test/README.md](concurrency_test/README.md) |

**P0 is an engineering record, not an efficacy result.** No Core or Full matrix has run; no accuracy, CCR, CMR, or sign-reversal claim exists. The `p0/` folder records the gate, the integration history, and the release tags only.

**WP naming note.** The landed P0 [`p0/WP-13.md`](p0/WP-13.md) is the B8-no-trust prompt split. The placebo/oracle slice is **WP-18** (implemented; v1.3 sign-off pending). The 18 GB test-only validation plan (retired WP-19, now in git history); its run report is [`n1_smoke/`](n1_smoke/README.md).

## Annotation gates in progress

| Gate | Folder | State |
| --- | --- | --- |
| SciClaimBench 24-item calibration | [`../benchmark/`](../benchmark/README.md) | **COMPLETE** — scored 26 Dec 2026: κ 0.7868, defect 0.0509, unresolved 0.0, exit 0; `h_attempt` unmeasured (no effort logs) |
| Verifier audit (N4) | [`verifier_audit/README.md`](verifier_audit/README.md) | **SCORED** — 180 rows, 179 resolved; inter-rater κ 0.8204 (pass), balanced accuracy 0.4107 vs 0.75 target (**not met, finding**, exit 2) |
| B8 pipeline-pair audit | [`verifier_audit/README.md`](verifier_audit/README.md) | **BLOCKED** — needs a B8 retrieval run; the B7 smoke has no verdicts |

The calibration and verifier-audit human annotation is complete; the verifier-audit accuracy target
is a recorded finding, not a pass. No gold-evidence efficacy result exists yet. SciFact and gated
benchmark text stay under `experiments/verifier_audit/private/` and are gitignored; filed member sheets
live under [`../benchmark/private/`](../benchmark/README.md).

## Conventions

- New reports: copy [`TEMPLATE.md`](TEMPLATE.md) to `<experiment-id>/README.md` and fill every section.
- One experiment = one folder named after the gate/experiment id (`gate0`, `injection-v1`, `pilot-month1`, ...).
- Every report starts with an index and states, in order: objective, result, environment, models, config, process, measurements, issues+fixes, cost, artifacts, next steps.
- Raw artifacts (transcripts, metric files) live in `<experiment>/artifacts/` and are committed for future team use.
- Costs are billed from the provider invoice, not estimated.
- `next/WP-<id>.md` records are plans and acceptance criteria, not runs. They contain no results and are not experiment folders.
