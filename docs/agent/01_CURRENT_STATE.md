# 01 — Current State

**Snapshot:** 26 December 2026. **Branches:** `main` = `dev` at the benchmark completion merge; earlier releases `p0-gate` = `055a244`, `p0-release` = `7f2c11f`, `v0.2.1`. **P0 is released; N1a smoke PASS; N1b FP8 smoke PASS (serving); core3 first Core row COMPLETE 21 Nov 2026 (399+399 debates, B8 0.6241 vs control 0.5865, McNemar p=0.086); post-400 speed A/Bs COMPLETE 24 Nov 2026 (172.7 debates/h at $1.50/GPU-h all-in); SciClaimBench 24-item calibration annotation + adjudication COMPLETE 26 Dec 2026 (κ 0.7868, defect 0.0509, unresolved 0.0, `H_attempt` unmeasured; scorer exit 0 on supplied gates); separate verifier audit annotation COMPLETE 26 Dec 2026 (κ 0.8204, balanced accuracy 0.4107 < 0.75, scorer exit 2 — finding); 180 freeze not started (`H_attempt` unmeasured); v1.5 + sciclaim_180 loader, then Full; remaining budget $209.25 of the $300 cap, needs $230 new credit.**

This file is the status source of truth. If code and this file disagree, **code wins**; update this file and report the discrepancy. The order of work is `roadmap.md`.

---

## 1. Status at a glance

Legend: ✅ real / tested / released; 🟡 implemented but partially wired, unvalidated, or pending a human step; 🔴 not implemented; 🚫 deprecated.

| Area | Status | Evidence | What it means |
|---|---|---|---|
| Gate 0 vanilla MAD | ✅ | `experiments/gate0/README.md` | 10/10 debates, 90/90 positions, 370.8 s/debate on Dev |
| vLLM serving (Dev) | 🚫 retired | Gate 0 | Three quantized models on one A6000 48 GB; `--phase dev` now raises (dev block removed) |
| 4-bit main stack offline check | ✅ | `trustcal/scripts/check_stack.py --phase fourbit` | Qwen3.8-27B-AWQ-INT4 / Gemma-4-26B-A4B-AWQ / Mistral-24B-AWQ = **53.26 GB** pinned |
| Final stack offline check | ✅ | `trustcal/scripts/check_stack.py --phase final` | Qwen3.8-27B-FP8 / Gemma-4-26B-A4B-FP8 / Mistral-24B-AWQ = **73.68 GB** pinned |
| 18 GB test environment | ✅ | `experiments/n1_smoke/` | 8–9B vLLM trio + Q4_K_M main templates PASS with two mocks. 19 Nov revalidation on vLLM 0.34.0: exact 4-bit configs pass architecture/quant/flag/template checks; B3/B8/injection/placebo/oracle pass with one real model + mocks; Qwen3.8-27B Q4_K_M B8 62.3 s / 15,786 MiB; 633 tests + P0 13/13 |
| 4-bit 80 GB smoke | ✅ | N1a PASS 20 Nov 2026 (`experiments/core_prefix/README.md`; mirror `trustcal/results/n1a/`) | B8/injection/placebo 5/5, oracle 4/4 valid (5th lost to a spot eviction) on 96 GB spot hosts, vLLM 0.34.0. |
| Measured serving throughput | ✅ | `experiments/concurrency_test/README.md` (24 Nov 2026) | **172.7 debates/h** at 8 concurrent rows with CUDA graphs on a 96 GB card (52.2/h for the 2-way eager baseline); **$1.50/GPU-h all-in**, so Core + Full 12,000 debates ≈ **69.5 GPU-h ≈ $104**. Supersedes the 80 GB A100 / $0.136-per-hour / 1,280 GPU-h planning arithmetic (the 1,280 GPU-h figure survives as the frozen gate cap). |
| Core prefix (`gpqa_main` seed 1, B8 vs B8-no-trust) | ✅ complete (feasibility/timing) | `experiments/core_prefix/README.md`; mirror `trustcal/results/n1a/` | 25+25 unique records, no duplicates or torn lines; B8 accuracy 0.64 vs control 0.56 (+0.08 at n=25 is noise, not efficacy); mean 245.5 / 185.5 s per debate. |
| 4-bit exact-checkpoint validation | ✅ | `validate_stack.py`, 19 Nov | Qwen3.8/Gemma 4/Mistral 3 architectures, quant methods, flags, parsers, context, and chat templates pass vLLM 0.34.0 before any weight download |
| Final-stack 96 GB smoke | ✅ | 73.68 GB stack served 3/3; B8 5/5 valid | **PASS 20 Nov 2026.** Gate **N1b** done; precision replication still ahead. |
| Debate loop | ✅ | `orchestrator/debate.py`; tests | Runs with options, evidence, injection, and trust; N1a smoke + 25+25 prefix ran 20 Nov 2026 (feasibility/timing only) |
| Trust math | ✅ | `trust/update.py`; 10k-input tests | Simplex projection with floor/ceiling; neutral no-op; claim-count normalization |
| Injection | ✅ | `orchestrator/injection.py`; tests | One-shot external consensus; neutral control; ties excluded |
| Retrieval clients | 🟡 | `retrieval/sources.py` | Real HTTP code; live B8 smoke on 19 Nov returned evidence and verdicts. Not all APIs/edge cases are exercised in CI. A 3-failure per-source circuit breaker bounds a dead API. |
| Verdicts | 🟡 | `retrieval/verifier.py`; `experiments/verifier_audit/`; `benchmark/status.json` | Verifier interface landed; default is lexical. Synthetic audit: **0.58 balanced accuracy**. Human audit **N4 annotation complete 26 Dec 2026** on 179 resolved pairs: κ **0.8204** passes, lexical balanced accuracy **0.4107** < 0.75 (exit 2) — recorded as a finding; swap to NLI/LLM judge and re-audit before a trust-arm claim |
| Accuracy / CMR / CCR-0 / CCR-E / MPR-weighted / ARR | ✅ | `eval/metrics.py`; tests | Endpoints computed with raw counts and CIs; MPR uses the actual weighted answer |
| Trust AUROC / Brier / vote calibration | ✅ | `eval/metrics.py` | Secondary endpoints; compare against a constant-1/3 predictor |
| ECR | 🚫 | `eval/metrics.py` | Deprecated; not a primary or secondary endpoint |
| B1–B10 runner | ✅ | `runner.py`, `strategies.py` | Core arms executable; approximate baselines carry a fidelity label |
| Datasets and routing | ✅ | `configs/datasets.yaml` | Revisions pinned; claim-domain routing; stratified sampling; eligible n reported |
| Core matrix | ✅ | `configs/experiments.yaml`; `run_matrix.py --dry-run` | 4 conditions × 3 datasets (`gpqa_main`, `mmlu_pro`, `hle`) × 2 seeds = **24 rows**; 1,280 GPU-h gate cap (measured throughput puts the remaining rows at ~41.7 GPU-h) |
| WP-18 placebo/oracle | ✅ | `configs/experiments_full.yaml`; tests | B8-placebo/B8-oracle implemented; v1.3 sign-off pending |
| SciClaimBench benchmark | 🟡 | `benchmark/status.json`; `benchmark/private/` | 24-item calibration annotated and adjudicated (216 claims; κ 0.7868, defect 0.0509, 0 unresolved); six Yousuf-flagged item problems resolved in `RESOLUTION.md` (future copies fixed, scored batch frozen); `H_attempt` unmeasured (no per-item effort logs) so the 180 freeze has not started |
| Human evaluation | 🟡 | `scripts/human_eval.py` | Tooling exists; no data; planned for March 2027 |
| Statistics | ✅ | `eval/stats.py` | Bootstrap/d/McNemar/Holm implemented; analysis waits for data |
| Docs | ✅ | `docs/agent/` | This set refreshed 9 Nov 2026; `02`, `04`, `06`, `09` are explicitly historical |
| Pre-registration | ✅ v1.0 + v1.1 erratum | `PRE_REGISTRATION.md` | Frozen. The v1.1 erratum records the released prompt hash `bc9c7b...`; `6cc9b0...` is pre-WP-13, not current |
| Manuscripts | ✅ engineering | `FYDP_Report/out/fydp.pdf`; `Journal_Paper/out/cas-sc-template.pdf` | 75 pp and 21 pp; 80 and 71 cited works; 0 errors/undefined refs; implementation and conclusion written; **no efficacy results** |

---

## 2. Branch and repository state

| Branch / ref | State | Action |
|---|---|---|
| `main` | Release trunk; `v0.2.1`; deploys the web frontend | Release only after a gate and a clean build |
| `dev` | Development/integration; `v0.2.1` | Work here through `next/<slice>` |
| `next/<slice>` | Short-lived; one worktree; deleted after merge | Create from `dev`; push after green checkpoints |
| `p0-gate` (tag) | `055a244` | Historical gate marker |
| `p0-release` (tag) | `7f2c11f` | P0 release marker |
| `phase-1-dev`, `phase-1-main-untested` (tags) | Retired snapshots | Do not recreate as branches |

- Only `main` and `dev` branches exist. Feature branches and extra worktrees are deleted; only `E:\FYDP` exists.
- **No direct `main` pushes.** Merge slices into `dev`; release `dev` → `main` only after a gate and a clean frontend build.
- Future gate tags: `g2`, `g3`, `g4`, `results-freeze`, `thesis`, `paper`.

---

## 3. What "experiment-ready" means

Experiment-ready means:

1. The treatment arm (B8) runs **with** injection and retrieval. — **True.**
2. The primary metrics (accuracy, CMR) are defined and computed on the actual output. — **True.**
3. The verifier is validated against human labels. — **Measured (annotation complete 26 Dec 2026): κ 0.8204 passes; lexical balanced accuracy 0.4107 is below the 0.75 target (finding, re-audit after NLI/LLM-judge swap).**
4. The trust operator satisfies its stated bound. — **True.**
5. The baseline comparisons are matched (same retrieval, prompts, compute). — **True** for B8 vs B8-no-trust and B4-matched.
6. The matrix fits the time budget. — **True:** 24 Core rows; 1,280 GPU-h is the frozen gate cap. Measured budget: the remaining 23,798-debate programme (36-row Full, cap increase, three ablations, FP8 precision) is 137.80 GPU-h = **$209.26**, under a $220 cap with $10 headroom.
7. A pilot has passed a pre-registered behavioral gate. — **Pending.** The $15–20 N5/G2 run is replaced by the Core-prefix gate (first 25–50 Core B8/B8-no-trust questions, `--stop-after`); the 25-item Month-1 file is not authored. The 25+25 prefix ran clean 20 Nov 2026 as a feasibility/timing gate only — it is not a G2 pass.

**Status: 1/2/4/5/6 true; 3 measured and below target (finding); 7 pending.** P0 released the engineering; the 25+25 prefix proved feasibility/timing only, not the pilot gate; both human annotation exercises are complete, with the verifier accuracy finding recorded.

---

## 4. What P0 changed

The full fix record is `02_P0_FIXES.md` and `experiments/p0/WP-*.md`. Summary:

| Finding (8 Nov 2026) | Resolution at P0 release |
|---|---|
| GPQA/MMLU-Pro options never entered the prompt | Options rendered with a seeded permutation and stored in the record (P0-0) |
| First-number answer matcher | Answer-span parser + scorer, 50-case corpus, parser version (P0-1) |
| No final-answer accuracy | `final_answer`, `final_answer_correct`, accuracy + question-clustered CI (P0-2) |
| Injection arm had no retrieval/trust | B8 × injection × trust wired; 2×2 executable (P0-3/P0-9) |
| CCR undefined; MPR used majority; ECR invalid | Accuracy/CMR/CCR-0/CCR-E/MPR-weighted/ARR/AUROC/Brier; ECR deprecated (P0-4) |
| Trust floor violated; trust lagged positions; verbosity bias | Simplex projection, final-position update, claim-count normalization, telemetry (P0-5) |
| Verifier was a lexical fallback with no interface | Verifier protocol + lexical/cross-encoder/NLI/LLM-judge implementations + audit harness (P0-6). **Human audit annotation complete 26 Dec 2026: κ 0.8204 passes, balanced accuracy 0.4107 < 0.75 — finding; swap and re-audit** |
| B8 vs B4 confounded; trust line always present | B8-no-trust primary control; B4-matched; trust line removed when disabled (P0-7; landed as historical WP-13) |
| BrokenMath/ArXiv proof-only; source-by-agent confound | Excluded from primary matrix; claim-domain routing; pinned revisions (P0-8) |
| Injection protocol persisted / no neutral control | One-shot delivery, external consensus, ties excluded, neutral arm (P0-9) |
| 30,000 GPU-h matrix | Core 24 rows / 1,280 GPU-h cap; pre-registration v1.0 (P0-10) |
| No manifest / resume mismatch | `run_manifest.json`, `manifest_hash`, resume refusal, analyze guard (P0-11) |
| `main` behind; stale docs; paper claimed results | `main` = `dev`; docs reconciled; manuscripts rewritten as engineering reports (P0-12) |

### Still open after P0

| Item | Owner phase | Acceptance |
|---|---|---|
| 18 GB test gate | **N1.0**, Nov 2026 | One real 8–9B AWQ or Q4_K_M model + two mocks; schema-valid record; no cloud spend. **8–9B trio and Q4_K_M main trio PASS.** |
| 4-bit 80 GB smoke | **N1a**, Nov–Dec 2026 | `check_stack.py --phase fourbit`; three `server OK`; `smoke_test.py --phase fourbit --limit 5` PASS. **PASS 20 Nov 2026** (ran on 96 GB spot hosts, same 4-bit stack; see `experiments/core_prefix/README.md`). |
| Core-prefix gate | **N1a/N5**, Nov 2026 | First 25 Core B8/B8-no-trust questions (`gpqa_main` seed 1). **COMPLETE 20 Nov 2026**: 25+25 unique records; feasibility/timing only, not a G2 pass. |
| FP8 96 GB smoke | **N1b**, Feb 2027 | `check_stack.py --phase final`; three `server OK`; 5-question smoke PASS. Follows the 4-bit prefix. **IN PROGRESS 20 Nov 2026; no result yet.** |
| WP-18 B8-placebo/B8-oracle + Full matrix | **N2**, Nov–Dec 2026 | Mock records validate; placebo ≠ B8; oracle ≥ B8; dry-run shows 24 Core rows and the conditional Full rows; **freezes 32-vs-36-run definition** |
| 24-item calibration → 180 → 300 | **N3**, Nov 2026–Feb 2027 | Calibration report; 180-item freeze with κ and defect rate; 300 only if clean |
| Human verifier audit | **N4**, Nov–Dec 2026 | 150–200 pairs, 2 annotators; balanced accuracy ≥0.75, κ ≥0.60. Current lexical verifier 0.58 on the synthetic audit |
| Pilot / G2 | **N5**, Dec 2026 | Baseline CCR ≥0.30; trust AUROC ≥0.65; ≥65% correct-direction changes; injection κ ≥0.75 |
| Core / G3 | Jan 2027 | Primary accuracy/CMR with CIs; B8 > B8-no-trust direction; pre-registration unchanged |
| Full / G4-G5 | Feb 2027 | Placebo ≠ B8; oracle separates; sign reversal at predicted q/ρ boundary; external validity |

### Historical code-level findings

The detailed pre-P0 findings (injection without retrieval, CCR=0 in B8, `evidence_introduced` unset, ECR anti-correlation, trust lag, verifier lexical overlap, B4 confound, baseline approximations, dataset/source mismatch, matrix size, pilot design, manuscript overclaims) are preserved in `02_P0_FIXES.md` §P0-0–P0-12 and the 8 Nov 2026 audit snapshot. They are **historical**; do not cite them as current defects.

---

## 5. Manuscript status

- **Report:** `FYDP_Report/out/fydp.pdf` - 75 pages, 80+ cited works, explicit pdfLaTeX, 0 errors/undefined refs. The implementation and conclusion are written. It is an **engineering report for the full project**, not an efficacy paper.
- **Journal:** `Journal_Paper/out/cas-sc-template.pdf` - 21 pages, 71 cited works, explicit pdfLaTeX, 0 errors/undefined refs. Same caveat.
- **Claim audits:** `Journal_Paper/CLAIMS_AUDIT.md` and `FYDP_Report/CLAIMS_AUDIT.md` are the authoritative record of the 9 Nov 2026 claim changes. `04_LITERATURE_AND_GAPS.md §7` is the historical source.
- **No results claim:** do not write accuracy, CCR, CMR, trust AUROC, or sign-reversal claims until the pilot/Core data exist. The abstract must not claim an effect.

---

## 6. Docs status

| File | Status | Action |
|---|---|---|
| `docs/FYDP1_defence_Q&A.md` | Status notes may be stale | Check against this file before the defence; do not assume it reflects P0 |
| `roadmap.md` | Current | Order-of-work source of truth |
| `docs/blueprint.md` | Historical design | Do not treat as evidence; its frozen invariants predate P0-5 |
| `Journal_Paper/cas-sc-template.tex` | Engineering report | Update only after real results; no efficacy claims yet |
| `FYDP_Report/4.implementation.tex`, `6.conclusion.tex` | Written for P0 | No longer empty placeholders; still no efficacy results |
| `literature_review/index.md` | Working index | Check for unread papers before related-work work |

---

## 7. What can be trusted today

- Gate 0 timings and transcript: `experiments/gate0/`.
- P0 gate results, test counts, and work-package records: `experiments/p0/`.
- The code paths for vanilla MAD, mock end-to-end, options/parser, trust projection, metrics, manifest, and verifier interface.
- The N1a 4-bit smoke: B8/injection/placebo 5/5 PASS, oracle 4/4 valid records (5th lost to a spot eviction), per-debate times recorded; local mirror `trustcal/results/n1a/` (gitignored).
- The 25+25 Core-prefix counts and timings (`experiments/core_prefix/README.md`): 25/25 unique records per arm, no duplicates or torn lines; B8 mean 245.5 s, control 185.5 s per debate.
- The core3 completed row (`experiments/core3/README.md`): 399+399 debates (q27 quarantined), both runners clean, summaries 2026-11-21T07:29Z/07:42Z; B8 acc 0.6241 (249/399, CI 0.576–0.672) vs control 0.5865 (234/399, CI 0.536–0.634); paired 208/41/26/124; exact McNemar p=0.086; MPR 0.78/0.75; ARR 0.657/0.702; CCR-e 0.102/0.150; AUROC 0.518, Brier 0.292; 15.3 GPU-h, mean pair 138 s; 2 of 24 Core rows ≈ 800/8,000 debates. Sample lock and provenance hashes unchanged.
- The 73.68 GB FP8 stack serving 3/3 on 96 GB (PASS 20 Nov 2026: B8 5/5 valid); the subset precision replication is still ahead.
- The compiled page counts and the absence of LaTeX errors/undefined references.
- The model-serving lessons from Gate 0 (quantization, vLLM nightly, sequential startup).

## 8. What cannot be trusted today

- Any efficacy claim (accuracy, CMR, CCR, trust AUROC, sign reversal). Paid runs so far are the N1a smoke, the 25+25 feasibility/timing prefix, and the completed core3 row (399+399, McNemar p=0.086 — one dataset-seed, not significant, not a G3 pass).
- Any claim that the injection arm alone tests the mechanism; the full B8+injection+trust path is wired and smoke-tested but not run at scale.
- Any claim that B8 beats B4/iMAD/ConsensAgent; the prefix is underpowered (n=25/arm) and the approximate baselines carry fidelity labels.
- Any claim of a formal bound or the R6 law; the theory is derived/not proved until an independent check.
- Any claim of "no prior work"; see `04_LITERATURE_AND_GAPS.md`.
- Any claim that the final stack's precision beats 4-bit; the FP8 smoke proves serving (5/5 valid), not superiority (4/5 vs 2/5 at n=5 is noise).
- Any claim based on 18 GB 8–9B or Q4_K_M outputs; they are test-only.
- Any claim that the 4-bit three-model stack serves on 80 GB; the 4-bit smoke **passed on 96 GB spot hosts** (same 4-bit stack) and the 80 GB A100 run is still ahead.

---

## 9. Definition of done for the next release (P0 → G2)

- [x] `pytest` green: **639 passed** (514 at `p0-release`).
- [x] B8 + injection runs end-to-end on mocks, with `consensus`, `targets`, `evidence_introduced`, `final_answer`.
- [x] Accuracy, CMR, CCR-0, CCR-E, MPR-weighted, ARR, trust AUROC/Brier computed and unit-tested.
- [x] Trust update satisfies `min >= floor`, `sum == 1` on 10k random inputs.
- [x] Verifier human audit: balanced accuracy ≥0.75 on ≥150 pairs, κ ≥0.60. **Scored 26 Dec 2026 on 179 resolved pairs: κ 0.8204 passes; balanced accuracy 0.4107 fails — finding, re-audit after verifier swap.**
- [x] B8 vs B8-no-trust differs only in the trust line (historical WP-13).
- [x] Dataset revisions pinned; eligible n reported per dataset.
- [x] Core matrix ≤1,500 GPU-h; pre-registration v1.0 + v1.1 erratum frozen.
- [x] WP-18 placebo/oracle + Full matrix config implemented; **v1.3 sign-off pending**.
- [x] N1.0 18 GB test gate: 8–9B vLLM trio and Q4_K_M main templates PASS with two mocks.
- [x] N1a 4-bit smoke. **PASS 20 Nov 2026** (96 GB spot hosts, same 4-bit stack, vLLM 0.34.0).
- [x] Core-prefix gate. **25+25 COMPLETE 20 Nov 2026** — feasibility/timing only, not a G2 pass.
- [x] First Core dataset-seed (`gpqa_main` seed 1, B8 + B8-no-trust). **COMPLETE 21 Nov 2026** — 399+399 debates, McNemar p=0.086; 2 of 24 Core rows ≈ 800/8,000. Supervisor milestones 100–400(final) merged (main PR #20 = `c55903b`); B8 definitions via PR #19.
- [x] N1b 96 GB FP8 smoke. **PASS 20 Nov 2026** (B8 5/5 valid; serving only, no precision claim).
- [ ] Pilot passes G2. **Pending Dec 2026–Jan 2027.**
- [x] Docs updated; `main` = `dev` with the full pipeline.

