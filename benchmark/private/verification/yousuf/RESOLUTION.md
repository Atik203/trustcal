# Resolution of the six problems Yousuf flagged

Date: 26 Dec 2026. Owner: Atik (benchmark owner).
Source: [`problems_YK.md`](problems_YK.md) and the 24 checklists in `checklists/`.

The 24-item calibration batch (`private/calibration_items.jsonl`, 216 claims) is the record Prottoy
and Salman labelled and Rakib/Limu adjudicated. It stays frozen as scored: no claim, passage,
verdict, rater sheet or adjudication row was edited after the score. The six flagged items were
resolved as recorded below. Fixes that preserve claim IDs, verdicts and labels were applied to the
unlabelled `freeze180`/`full300` copies (`frz-*`/`full-*` 001–024) so those batches do not inherit
the defects; `MANIFEST.json` in each folder records the edits.

| Flagged row | Problem | Scored calibration batch (frozen) | Future copies (`freeze180`, `full300`) |
| --- | --- | --- | --- |
| `cal-002-a0-c3` | Comparison group for "more" unclear | Unchanged; gold `neutral` | Claim now ends "…more in women with moderate or severe anaemia than in women without anaemia." Gold `neutral` and rationale unchanged (the passage reports no WOMAN result by anaemia status). |
| `cal-003-a2-c2` | Evidence did not show the randomized-trials-only result | Unchanged; item gold `contradict`; filed adjudication final was `neutral` (rater 1 `contradict`, rater 2 `neutral`; candidate passage reports the overall analysis only). Not rewritten after scoring. | Added passage `e2`, quoted verbatim from the paper's randomized-trials-only Results (`PMC5353890`: minor bleeding significantly favoured 110 mg, OR 1.19, 95% CI 1.10–1.27, P < 0.00001); rationale updated. Passage retrieved 26 Dec 2026. |
| `cal-008-a1-c2` | Three outcomes in one claim | Retained; already counted as a `non-atomic` defect in `adjudication_sci_RK.csv` (1 of 11 defects) | Split into three atomic `support` claims: fasting glucose (p = 0.79), LDL cholesterol (p = 0.41), triglycerides (p = 0.51), each with its own passage. |
| `cal-010-a2-c2` | Compound claim | Retained; verifier flag recorded here; not flagged by the adjudicator's defect review | Split into two atomic `support` claims: similar chemical behavior; same number and distribution of valence-shell electrons. |
| `cal-011-a0-c3` | Two relations in one claim | Retained; already counted as a `non-atomic` defect in `adjudication_sci_RK.csv` (1 of 11 defects) | Split into two atomic `support` claims: field lines radiate outward from a positive point charge; field lines terminate on negative charges. |
| `cal-022` agent-2 answer | Answer gave `2^(l−1)` while claim `cal-022-a2-c1` and its evidence give `2^(l/2)` | Unchanged (options/answers are not in the blind sheets) | Option D and agent-2's answer now read `2^(l/2)`; claim `…-a2-c1` and evidence were already `2^(l/2)`. Option D remains a distractor because the question asks about the 365-day birthday problem. |

## Record notes

- The scored gate was computed on the unedited calibration sheets and adjudication book.
  `private/calibration/sheets/manifest.json` still hashes `calibration_items.jsonl`
  (`a48b8e65b063d6b5465d90c9730f110a88c8245bc749e301c4872feb96d4cab1`).
- `cal-008-a1-c2` and `cal-011-a0-c3` are two of the 11 flagged defects in the SciClaimBench
  adjudication book (defect rate 11/216 = 0.0509, gate ≤ 0.15). They stay disclosed defects in the
  scored batch rather than being relabelled or dropped.
- `cal-003-a2-c2` was adjudicated `neutral` (rater 1 `contradict`, rater 2 `neutral`) while the item's
  gold verdict is `contradict`. The adjudication row was not rewritten after scoring; the added
  randomized-trials-only passage in the future copies makes the refutation explicit.
- The edited `freeze180`/`full300` batches pass `validate_items.py check` (180/300 items,
  1624/2704 claims, 60/60/60 and 100/100/100 strata).
