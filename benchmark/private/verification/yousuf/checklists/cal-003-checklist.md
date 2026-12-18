# SciClaimBench item verification checklist

**Verifier:** Yousuf Kamal Himel
**Date:** 14/12/2026
**Batch:** `private/calibration_items.jsonl`, inside the benchmark folder
**Guide:** [`MEMBER_GUIDE.md`](../../../../MEMBER_GUIDE.md)


## 📂 Item

| Field | Value |
| --- | --- |
| `item_id` | `cal-003` |
| `stratum` | `biomedical` |
| `status` | `drafted` |
| Question present | yes |
| Options present | yes |
| Gold answer present | yes |
| Number of positions | 3 |
| Claims per position | Agent 0: 3, Agent 1: 3, Agent 2: 3 |

## 🧱 Structure

- [x] `schema_version` is `sciclaim-item-v0.1`.
- [x] `item_id` is unique and matches the batch pattern.
- [x] `stratum` is one of the three values.
- [x] The options (or the free-form answer) answer the question.
- [x] The gold answer is one option, or is clear for free-form.
- [x] Exactly three positions: agents 0, 1, and 2.
- [x] Each position has 3–6 claims.
- [x] Each claim has `claim_id`, `text`, `atomic: true`, `gold_verdict`, `gold_confidence`, `verdict_rationale`, and at least one evidence object.
- [x] `claim_id` values are unique in the batch.
- [x] Each evidence object has `passage_id`, `text`, `source`, `locator`, `retrieved_at`, and `license`.

## 🏷 Content

- [x] Each claim is one small checkable fact.
- [x] Compound claims are split. None is labeled as one claim.
- [ ] The cited passages alone decide the claim.(Pending: cal-003-a2-c2 needs the randomized-trials-only evidence added)
- [ ] Passages are verbatim, or excerpts marked with an ellipsis; each locator opens.(cal-003-a2-c2 )
- [ ] Verdict order: `contradict` first, then `support`, else `neutral`.(cal-003-a2-c2 )
- [x] Numbers match after unit change.
- [x] Negation is read the right way round.
- [x] Shared topic alone is not support.
- [x] A compound claim with only one good part is not `support`.

### Claim-by-claim review notes

#### Claim: cal-003-a0-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly supports
- Original quotation: PASS —manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue

#### Claim: cal-003-a0-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly supports
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.97)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue

#### Claim: cal-003-a0-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly supports
- Original quotation: PASS —verified manually
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-003-a1-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly refuse the claim
- Original quotation: PASS — verified manually
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly explains why the evidence refuses the claimed reduction
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-003-a1-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly refuse the claim
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly explains why the evidence refuses the claimed reduction
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-003-a1-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — discusses renal impairment generally,not its effect on bleeding rates in this specific meta-analysis
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS — correctly explains why the evidence neither establishes nor refuses the claim
- Confidence range: PASS (0.83)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-003-a2-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly refuse
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly explains why the evidence refuses the claimed difference
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-003-a2-c2

Claim text: The lower rate of minor bleeding with 110 mg was seen only in observational studies.

- Atomic structure: PASS
- Evidence count: PASS (1 currently listed)
- Evidence relevance: LIMITED — the current passage reports the overall analysis but does not explicitly establish whether the finding was also present in randomized trials
- Original quotation: PASS — current evidence manually verified
- Source locator: PASS
- Gold verdict: FLAG — contradict is supported by the full article, but the randomized-trials-only result is not included in the current evidence
- Verdict rationale: FLAG — the additional randomized-trials-only evidence is needed to establish the contradiction using the cited passages
- Confidence range: PASS (0.89)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Additional evidence: FOUND — manually verified the randomized-trials-only analysis in the original article
- Overall review: PARTIAL — additional evidence passage needs to be added

#### Claim: cal-003-a2-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — discusses considering CHADS2 when selecting anticoagulation therapy, not using it to allocate patients to dose groups in this meta-analysis.
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS — correctly explains why the evidence neither establishes nor refutes the claim.
- Confidence range: PASS (0.86)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

## 📜 Source

- [x] `source.kind` is `original` or `adapted`.
- [x] Original items use `CC BY 4.0`.
- [n/a] Adapted items list citation, locator, licence, and what changed.
- [x] No GPQA, HLE, or MMLU-Pro test text in the item.
- [x] No SciFact claim or passage text in the item.
- [x] No PII, private data, or model output in the item.

## 📝 Problems found

| Claim or item | Problem | Suggested fix |
| --- | --- | --- |
| cal-003-a2-c2 | The current evidence reports the overall analysis but does not explicitly establish that the lower minor bleeding rate was also found in randomized trials | Add the randomized-trials-only result as an additional evidence passage. It reports that minor bleeding significantly favored 110 mg (OR 1.19, 95% CI 1.10–1.27; P < 0.00001) |
| | | |
| | | |
| | | |

## 📤 Sign-off

- [x] I checked this item. The problem list is full.
- [x] I did not edit the source file.

**Verifier signature:** ________Yousuf____________
