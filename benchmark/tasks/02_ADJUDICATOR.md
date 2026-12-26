# 02 — Adjudicator: settle the disagreements, run the defect review

## What you are doing

> **Status: 🟢 complete.** Rakib's SciClaimBench book is filed at
> `private/calibration/sheets/adjudication_sci_RK.csv` (216 rows; agreement 188/216, 11 defects,
> 0 unresolved) and Limu's verifier book at `private/verifier/sheets/adjudication_ver_LM.csv`
> (180 rows; agreement 158/180, 15 defects, 1 unresolved `vf-109`; `vf-056` corrected to
> `contradicted`). The six Yousuf-flagged item problems are resolved in
> [`RESOLUTION.md`](../private/verification/yousuf/RESOLUTION.md); the calibration batch stays frozen
> as adjudicated. Gate result: [`README.md`](../README.md) §6.

Two raters labelled the same rows, alone. Where they agree, the label stands. Where they disagree, you
decide from the passages and write a one-line reason. Later you review every adjudicated row that you did
not label yourself and flag the wrong ones. You never see the gold answer, so the reference set stays
honest.

**Who does which book:** Rakib owns the SciClaimBench book (`calibration/sheets/adjudication.csv`, 216 rows);
Limu owns the verifier book (`verifier/adjudication.csv`, 180 rows). Each of you defect-reviews the other's
book, so no one reviews only their own adjudication.

New to the task? [`MEMBER_GUIDE.md`](../MEMBER_GUIDE.md) §3 shows how one label is decided. The label
definitions in the [verifier codebook](../private/verifier/codebook.md) apply to your rows too, but that
codebook names the rater column `label`; on your file the same value goes in `human_label`.

## Your files, and the columns each one has

| What | Where | Rows |
| --- | --- | --- |
| SciClaimBench adjudication | [adjudication.csv](../private/calibration/sheets/adjudication.csv) | 216 |
| Verifier adjudication | [adjudication.csv](../private/verifier/adjudication.csv) | 180 |
| Effort log | [effort.template.csv](../annotation/effort.template.csv) — copy it | one line per row you decide |
| Label rules | [SciClaimBench](../README.md) §5 · [verifier codebook](../private/verifier/codebook.md) | — |

The two files use different column names for the same job:

| What you record | SciClaimBench sheet | Verifier sheet |
| --- | --- | --- |
| rater 1's label | `rater1_verdict` | `rater1_label` |
| rater 2's label | `rater2_verdict` | `rater2_label` |
| did they agree | `agreement` | `agreement` |
| your final label | `adjudicated_verdict` | `human_label` |
| your one-line reason | `adjudication_notes` | `adjudication_notes` |
| defect flag | `defect_flag` | `defect_flag` |
| defect type | `defect_type` | `defect_type` |

Allowed values: `agreement` = `yes` or `no`. `defect_flag` = `true` or `false`. `defect_type` = one of
`wrong-verdict`, `unsupported`, `non-atomic`, `bad-evidence`, `leak`, or blank when the flag is `false`.
`unresolved` goes in the final-label column (`adjudicated_verdict` or `human_label`) — it is a legal value
there and nowhere else. Leave the sheet's own `verdict`, `confidence` and `notes` columns **blank**: they
belong to the rater round and were exported empty on purpose.

## Steps

> **Rater status.** 🟢 Both raters are complete. Salman (rater 2):
> [`rater2_sci_SA.csv`](../private/calibration/sheets/rater2_sci_SA.csv) and
> [`rater2_ver_SA.csv`](../private/verifier/sheets/rater2_ver_SA.csv). Prottoy (rater 1):
> [`rater1_sci_PR.csv`](../private/calibration/sheets/rater1_sci_PR.csv) and
> [`rater1_ver_PR.csv`](../private/verifier/sheets/rater1_ver_PR.csv) (one empty-passage row corrected
> to `unverifiable`). Both books are filed and were scored on 26 Dec 2026.

1. **Both rater sheets are in.** Salman's and Prottoy's four sheets are filed here; work from the copies
   Atik gives you. Do not ask the raters about individual rows.
2. **Copy the two labels** into the columns above. Where they match, write `yes` in `agreement` and copy
   the agreed label into the final-label column unchanged. Agreement rows are not yours to improve.
3. **Decide each disagreement** from the claim and its passages only, in this order: contradiction first
   (any refuting passage → `contradict`), then support (at least one passage states it and none refutes →
   `support`), else `neutral`. A reported null result — "no significant difference" — contradicts a claim
   that asserts the effect. Verifier wording: `supported` · `contradicted` · `unverifiable`. Write one line
   in `adjudication_notes` naming the deciding passage.
4. **Mark hopeless rows `unresolved`** — passages cut off or missing, a claim nobody could judge, two
   passages that cannot both be right. List them in your report and count them: unresolved ÷ adjudicated
   must stay at or below 0.05 or the freeze blocks. Never delete the row.
5. **Log your time** in the effort file, one line per row you decide, phases `adjudication` and `defect`:
   `cal-001,adjudication,6,RK,"tie-break"`. Your hours are part of the 2.0 h/item gate.
6. **Defect review, after adjudication and before anything is frozen.** Review **all 216** calibration
   rows — the ones you did not label as a rater — and set `defect_flag` and `defect_type` on each. The
   published defect rate is flagged rows ÷ 216, which is exactly what the scorer computes, so review
   everything rather than a sample. Do the same on the 180 verifier rows and report that defect count
   separately; the scored 0.15 gate uses the 216. Fixes made before the freeze are rework, not defects.
7. **Send both files, your effort log and the counts** (agreements, disagreements, unresolved, defects) to
   Atik. He runs the score last; you never score your own adjudication.

Time: Rakib about 8–11 h (216 book plus verifier defect cross-check); Limu about 5–7 h (180 book plus
calibration defect cross-check). Both rater sheets arrived by 21 Dec 2026 and both adjudication books
were filed 26 Dec 2026: SciClaimBench 188/216 agreement, 11 defects, 0 unresolved; verifier 158/180
agreement, 15 defects, 1 unresolved (`vf-109`; `vf-056` corrected to `contradicted`). No per-item
effort logs were collected. The six item problems are resolved in
[`RESOLUTION.md`](../private/verification/yousuf/RESOLUTION.md); the calibration batch stays frozen as
adjudicated. Scored result: [`README.md`](../README.md) §6.

## Never

- Never open the drafted items (`private/calibration_items.jsonl`, `private/calibration_*.jsonl`,
  `private/freeze180/`, `private/full300/`, `private/pilot/`) or the verifier's own label. You read the two
  rater sheets; you never read the answer key.
- Never relabel an agreement row, delete an unresolved row, or adjust a label to raise κ.
- Never change a label definition alone. That call belongs to Atik, and it starts a fresh batch.
- Never commit a filled sheet or write into the blank one.

## Done when

- [x] Both rater labels copied verbatim into every row, `agreement` set on every row.
- [x] Every disagreement has a final label and a one-line reason naming the passage.
- [x] Unresolved rows listed and counted (0/216 = 0%; verifier 1/180 = 0.56%, `vf-109`).
- [x] `defect_flag` and `defect_type` set on all 216 rows; counts posted (11/216 = 5.09%).
- [ ] Both files plus the effort log sent to Atik — files sent; no effort log was collected (`h_attempt` unmeasured).

## Ask

A row you cannot settle, a suspected leak, personal data in a passage → Atik privately, never a public
issue. Verifier-audit rules → its [codebook](../private/verifier/codebook.md), then Atik.
