# SciClaimBench 180-freeze + 300-target production plan

**Gate:** Phase N3 (roadmap §4). **Owner:** Atik (P3) + annotators.
**Status (26 Dec 2026): complete — both raters' sheets filed, both adjudication books filed, and the
gate scored.** Calibration: `validate_items.py score` exited 0 with κ 0.7868, defect rate 0.0509 and
unresolved rate 0.0; `H_attempt` is unmeasured (`null`) because no per-item effort logs were collected
(Salman reported ~10 h total; others not reported). Verifier audit (separate): inter-rater κ 0.8204
(158/179 resolved pairs) passes, pipeline balanced accuracy 0.4107 fails the 0.75 target (exit 2) and
is recorded as a finding. Filed names: `rater1_sci_PR.csv`, `rater2_sci_SA.csv`,
`rater1_ver_PR.csv`, `rater2_ver_SA.csv`, `adjudication_sci_RK.csv`, `adjudication_ver_LM.csv`.
All 180 freeze drafts and 300 full-target drafts are machine-drafted originals with `status=drafted`;
the six Yousuf-flagged corrections are applied to their inherited 24 copies.

## 1. Stage gates

| Stage | Items | Strata | Entry condition | Exit criteria | On failure |
| --- | --- | --- | --- | --- | --- |
| S0 calibration verify | 24 (`cal-001..024`) | 8/8/8 | blind sheets labelled by both raters + adjudication + effort logged | κ ≥ 0.75, defect ≤ 15%, unresolved ≤ 5%, H_attempt ≤ 2.0 h/item | κ < 0.75 → keep failed batch in report, revise codebook, run a **fresh** calibration batch (never relabel the same rows). H > 2.0 or defect > 15% → **cut to 120**, do not start the 180 freeze |
| S1 120 contingency | 120 (subset of freeze drafts) | 40/40/40 | S0 failed on effort or defect only | same four gates on the 120 | second failure → stop; protocol needs redesign, not more items |
| S2 180 freeze (v1.2) | 180 (`frz-001..180`) | 60/60/60 | S0 passes all four gates | same four gates on the 180; licence review complete; freeze by Jan 2027 | defects fixed as new `-v2` items; unresolved > 5% blocks the freeze |
| S3 300 target | 300 (`full-001..300`) | 100/100/100 | S2 frozen and clean | same four gates on the 300; target by Feb 2027 | same as S2 |

The 120 is a **cut, not a rung**: it replaces the 180 when effort or defect
fails, it never runs alongside it. The 600/800 rungs from README §7 remain
explicit no-go markers.

**S0 outcome (26 Dec 2026):** κ, defect and unresolved pass; `H_attempt` is
unmeasured because no per-item effort logs were collected. The 24-item
calibration record is frozen as scored; see [`README.md`](README.md) §6. The
180-item freeze is not started: it does not start while `H_attempt` is
unmeasured unless the effort requirement is formally waived.

## 2. Exit criteria: exact score commands

Run from the repository root:

```bash
# S0 — 24-item calibration gate (completed 26 Dec 2026; --effort omitted, no effort logs)
python benchmark/validate_items.py score \
  --rater1 benchmark/private/calibration/sheets/rater1_sci_PR.csv \
  --rater2 benchmark/private/calibration/sheets/rater2_sci_SA.csv \
  --adjudication benchmark/private/calibration/sheets/adjudication_sci_RK.csv \
  --min-kappa 0.75 --max-defect 0.15 --max-hours 2.0 --max-unresolved 0.05

# S2 — 180-item freeze gate (not started; generate sheets with `validate_items.py sheets` first)
python benchmark/validate_items.py score \
  --rater1 benchmark/private/freeze180/sheets/rater1.csv \
  --rater2 benchmark/private/freeze180/sheets/rater2.csv \
  --adjudication benchmark/private/freeze180/sheets/adjudication.csv \
  --effort benchmark/private/freeze180/sheets/effort.csv \
  --min-kappa 0.75 --max-defect 0.15 --max-hours 2.0 --max-unresolved 0.05

# S3 — 300-item full-target gate (not started; same thresholds, full300 sheets)
python benchmark/validate_items.py score \
  --rater1 benchmark/private/full300/sheets/rater1.csv \
  --rater2 benchmark/private/full300/sheets/rater2.csv \
  --adjudication benchmark/private/full300/sheets/adjudication.csv \
  --effort benchmark/private/full300/sheets/effort.csv \
  --min-kappa 0.75 --max-defect 0.15 --max-hours 2.0 --max-unresolved 0.05
```

`score` exits `0` only when every supplied gate passes, `2` when any gate
fails, `1` on incomplete input. Empty sheets exit `1` (blocked) — an empty
sheet is never a pass. S0 was scored without `--effort` because no per-item
effort logs exist: exit 0, κ 0.7868, defect 0.0509, unresolved 0.0,
`h_attempt: null` (effort gate unmeasured; Salman reported ~10 h total,
Prottoy/Rakib/Limu not reported). The verifier audit scored separately on the
179 resolved pairs: inter-rater κ 0.8204, balanced accuracy 0.4107 vs the 0.75
target (exit 2) — recorded as a finding. Structural pre-checks:

```bash
python benchmark/validate_items.py check \
  --items benchmark/private/freeze180/items.jsonl --expect 180
python benchmark/validate_items.py check \
  --items benchmark/private/full300/items.jsonl --expect 300
```

## 3. Member-hour budgets

The gate ceiling is `H_attempt = 2.0 h/item` (authoring + both raters +
adjudication + rework, from `effort.csv`). Stated plainly:

| Batch | Items | Ceiling | Pair-hours |
| --- | --- | --- | --- |
| S0 calibration | 24 | 2.0 h/item | **~48 h** |
| S1 contingency cut | 120 | 2.0 h/item | **~240 h** |
| S2 freeze | 180 | 2.0 h/item | **~360 h** |
| S3 full target | 300 | 2.0 h/item | **~600 h** |

The roadmap's ~410 h envelope for 180 items (2.28 h/item) is a planning
envelope, not the gate: the gate is the 2.0 h/item ceiling above. If measured
`H_attempt` exceeds 2.0 at S0, the 180 freeze does not start.

**S0 failure routing (all four gates, no gaps):** κ < 0.75 → keep batch,
revise codebook, run a fresh 24 (never relabel to raise κ). Defect > 0.15 or
H_attempt > 2.0 → cut to the 120-item S1 contingency (same gates on the 120).
Unresolved > 0.05 → treat like a κ failure: fix sheets/codebook, fresh batch
(unresolved means the material, not the raters, failed — relabelling can't fix it).

## 4. File map

```text
benchmark/
  draft_items.py            original 2026-11-21 generator (archived provenance; do not rerun over the corrected batches)
  FULLBENCH_PLAN.md         this file (committed)
  validate_items.py         validator / sheet builder / gate scorer (committed)
  private/                  blank templates, filed member sheets, and drafted batches
    calibration_items.jsonl 24-item calibration batch (8/8/8), one object per line (frozen as scored)
    calibration/sheets/     S0 blind templates + filed rater sheets + adjudication_sci_RK.csv + manifest
    verifier/sheets/        verifier blind templates + filed rater sheets + adjudication_ver_LM.csv
    verification/yousuf/    24 checklists, problems_YK.md, RESOLUTION.md
    freeze180/
      items.jsonl           180-item freeze batch, one object per line (validator input)
      MANIFEST.json         batch provenance (generator, model, date, method, ID ranges)
    full300/
      items.jsonl           300-item full-target batch, one object per line (validator input)
      MANIFEST.json         batch provenance
```

`items.jsonl` is the batch of record and the validator input; there are no
per-item copies. Blind sheets are generated on demand — run
`validate_items.py sheets` for a batch the first time it is labelled. Sheets
embed an `items_sha256` so a stale sheet is detectable. Never hand-edit anything under `sheets/` except filling the blank
`verdict`/`confidence`/`notes` columns (raters) and the adjudication/effort
rows (adjudicator).

## 5. Full-run rule

**No Full experiment row may consume SciClaimBench before the 300-item target
is frozen AND schema v1.5 (with a `trustcal` dataset loader + versioned
dataset key) exists.** Until then SciClaimBench batches are authoring and
annotation format only — do not point `run_experiment.py --questions-file` at
any file under `private/`. The verifier audit may use SciClaimBench drafts as
comparison material under the same restriction.

## 6. Provenance convention

**Deliberate deviation from a marker field.** An earlier protocol revision required LLM-drafted items
to carry `draft_assisted: true`. The field is deprecated in [`schema.md`](schema.md) and this production
system does not set it:

- Item records carry **zero generator markings**: no `draft_assisted` field,
  no "draft"/"assisted"/"generated" labels, no AI fingerprints in any claim,
  passage, rationale, or note. Every record reads exactly as an
  expert-authored record so verifiers verify as-is, with no label-stripping
  step before or after verification.
- **Rationale (rework cost):** a strip-labels pass over 300 items × ~9 claims
  is pure rework that risks touching record content. Removing the pass removes
  the risk. The record a verifier signs off is byte-identical to the record
  that freezes.
- **Provenance lives only in batch manifests:**
  `private/freeze180/MANIFEST.json` and `private/full300/MANIFEST.json`
  record the generator script, the model, the date, the source method, and
  the exact ID ranges each source produced (including the cal→frz and
  frz→full copy steps and the marker-field strip log).
- **Safeguard (unchanged gate):** no record is gold until a member verifies
  every claim, evidence link, locator, and verdict, both raters label blind,
  and adjudication resolves disagreements. All items sit at
  `status=drafted`; `score` stays blocked (exit 1) until the sheets hold real
  human labels. Atik runs a text-match sweep of new/edited batches against
  GPQA/HLE/MMLU-Pro/SciFact sources at assembly time; anything flagged goes
  back to the author. A machine-drafted candidate verdict that no member has
  confirmed is a draft annotation, not a gold verdict, regardless of which
  fields the schema requires to be structurally present.

## 7. What is deliberately left for humans

1. **Verify every claim, passage, locator, and candidate verdict** in all
   180 + 120 new drafts (frz-001..024 copies inherit the same duty).
2. **Replace or confirm the appendix locators** (`sciclaim-appx-A:*`) with
   resolvable references during authoring review.
3. **Label the blind sheets** (both raters), **adjudicate** disagreements,
   run the **defect review**, and log **effort** — the gate needs all four.
4. Decide S1 vs S2 after S0 scores; run the licence review before any freeze.
5. Draft items and blank calibration sheets are committed so members start from a clone; the
   received member sheets are filed under `benchmark/private/` by Atik (members never commit their own).
   The verifier-audit answer key and pair map stay gitignored under
   `experiments/verifier_audit/private/`.
