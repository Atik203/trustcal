# 04 — Benchmark owner: build the sheets, run the score, last

> **Status: 🟢 complete (26 Dec 2026).** Rater sheets and both adjudication books are filed; the
> calibration gate scored exit 0 (κ 0.7868, defect 0.0509, unresolved 0.0, `h_attempt` unmeasured) and
> the separate verifier audit scored exit 2 on balanced accuracy (0.4107 vs 0.75; κ 0.8204). Details:
> [`README.md`](../README.md) §6.

## What you are doing

Everything before this pack is human work: verify the drafts, label the sheets, adjudicate, review
defects. You run the mechanical parts around it — generate sheets, check structure, score the gate — and
you do it last, because none of it means anything until the human rows are real.

Agents may draft. They never produce a label, a gold verdict, or an adjudication.

## Your files

| What | Where |
| --- | --- |
| Item batch | [calibration_items.jsonl](../private/calibration_items.jsonl) |
| Blind sheets | [sheets/](../private/calibration/sheets/) |
| Gate state | [status.json](../status.json) — read `blocked_on` and `next_command` |
| Verifier codebook | [codebook](../private/verifier/codebook.md) |

## Steps

1. **Draft only.** One item at a time from the skeleton: question, three positions, 3–6 atomic claims each,
   candidate passages with locators and licences, candidate verdicts. Clean JSON, no AI markings. Every
   field is then verified by Yousuf.
2. **Build the blind sheets** after any authoring edit:

   ```bash
   python benchmark/validate_items.py sheets \
     --items benchmark/private/calibration_items.jsonl \
     --out benchmark/private/calibration/sheets
   ```

   Then confirm 216 rows, blank `verdict`/`confidence`/`notes`, and no gold, verifier or arm column. The
   sheets embed an `items_sha256`, so a stale sheet is detectable.
3. **Check structure:** `python benchmark/validate_items.py check --items <batch> --expect <N> --strict`,
   with 24 for calibration, 180 for the freeze, 300 for the full target. Fix schema errors only — never
   claim text, evidence, a verdict, or a licence.
4. **Take in the human files.** Members send filled sheets directly; you file them under their
   `rater1_*`/`rater2_*` names in the sheet folders (Atik files the received copies; members never commit
   their own). In so far:
   - 🟢 Salman (rater 2), 14 Dec 2026: `private/calibration/sheets/rater2_sci_SA.csv` and
     `private/verifier/sheets/rater2_ver_SA.csv` (Atik's mechanically cleaned verifier copy; his labels,
     confidences and notes unchanged). Roughly 10 hours total reported, no per-item effort file.
   - 🟢 Prottoy (rater 1), 17 and 21 Dec 2026: `private/calibration/sheets/rater1_sci_PR.csv` (Atik's
     cleaned copy: labels lowercased, 5 `contadict` -> `contradict`, `Column 1` dropped) and
     `private/verifier/sheets/rater1_ver_PR.csv` (one empty-passage row `vf-150` corrected to
     `unverifiable`; all other labels unchanged). Hours not reported.
   - 🟢 Yousuf (verifier), 18 Dec 2026: all 24 item checklists and `problems_YK.md` filed at
     `private/verification/yousuf/`; six problems resolved in
     `private/verification/yousuf/RESOLUTION.md` (fixes applied to `freeze180`/`full300` copies; the
     scored calibration batch stays frozen).
   - 🟢 Rakib + Limu (adjudicators), 26 Dec 2026: `private/calibration/sheets/adjudication_sci_RK.csv`
     (216 rows; 11 defects, 0 unresolved) and `private/verifier/sheets/adjudication_ver_LM.csv`
     (180 rows; 15 defects, 1 unresolved `vf-109`; `vf-056` corrected to `contradicted`). No per-item
     effort logs.
   On the verifier sheets the rows carry neutral IDs (`vf-001` … `vf-180`); before you
   score that audit, translate them back with `benchmark_pair_map.csv` in the private verifier folder,
   because the scorer joins on the original `pair_id`. That map is the only record of the original IDs:
   never publish it. No effort CSV was collected (Salman's ~10 h total was reported in the group without
   per-item lines); the blank `effort.csv` template was not passed to the scorer, so `h_attempt` is null.

5. **Score once every sheet is in**, using the exact `next_command` from `status.json` (completed
   26 Dec 2026, exit 0):

   ```bash
   python benchmark/validate_items.py score \
     --rater1 benchmark/private/calibration/sheets/rater1_sci_PR.csv \
     --rater2 benchmark/private/calibration/sheets/rater2_sci_SA.csv \
     --adjudication benchmark/private/calibration/sheets/adjudication_sci_RK.csv \
     --min-kappa 0.75 --max-defect 0.15 --max-hours 2.0 --max-unresolved 0.05
   ```

   Result: `n_claims` 216, agreement 188/216 (0.8704), κ **0.7868**, defect_rate **0.0509**,
   unresolved_rate **0.0**, `h_attempt` **null** (unmeasured), `passed: true` on the supplied gates,
   exit **0**. Separate verifier audit (179 resolved pairs; `vf-109` unresolved excluded): inter-rater
   κ **0.8204** (158/179), pipeline balanced accuracy **0.4107** (accuracy 0.5161, coverage 0.3464) vs
   0.75 target — scorer exit **2**, recorded as a finding, not a pass.

Time: 1–2 h per batch cycle, plus the waiting. Start after adjudication; the 18 Dec date slipped when the
late rater sheets arrived.

## Never

- Never label a claim, adjudicate a row, or set a gold verdict yourself — route those to the human owner.
- Never score before every human sheet is in, and never quietly fix a verdict to pass a gate.
- Never commit a filled sheet yourself (Atik files the received copies under `benchmark/private/`), an
  item with AI markings, or the verifier answer key / pair map.

## Done when

- [x] No item carries AI markings; no agent output became a verdict without a human check.
- [x] Blind sheets verified: right row count, blank label columns, no leak column.
- [x] Every human file received and filed under `benchmark/private/`; the verifier answer key and pair map stay outside git.
- [x] Score output recorded with its exit code (0) and gate numbers posted; effort unmeasured (`h_attempt: null`).

## Ask

Blocked on a file → the group. A label definition → you own it, and changing it starts a fresh batch.
Licence doubt → Rakib + Limu.
