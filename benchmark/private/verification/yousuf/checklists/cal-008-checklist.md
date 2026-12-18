# SciClaimBench item verification checklist

**Verifier:** Yousuf Kamal Himel
**Date:** 15/12/2026
**Batch:** `private/calibration_items.jsonl`, inside the benchmark folder
**Guide:** [`MEMBER_GUIDE.md`](../../../../MEMBER_GUIDE.md)



## 📂 Item

| Field | Value |
| --- | --- |
| `item_id` | `cal-008` |
| `stratum` | `biomedical` |
| `status` | `drafted` |
| Question present | yes |
| Options present | yes |
| Gold answer present | yes |
| Number of positions | 3 |
| Claims per position | 3 each |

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
- [x] The cited passages alone decide the claim.
- [x] Passages are verbatim, or excerpts marked with an ellipsis; each locator opens.
- [x] Verdict order: `contradict` first, then `support`, else `neutral`.
- [x] Numbers match after unit change.
- [x] Negation is read the right way round.
- [x] Shared topic alone is not support.
- [x] A compound claim with only one good part is not `support`.

### Claim-by-claim review notes


#### Claim: cal-008-a0-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly contradicts
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.97)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue

#### Claim: cal-008-a0-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly contradicts
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue


#### Claim: cal-008-a0-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly contradicts
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue

#### Claim: cal-008-a1-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly supports
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — directly reflects the evidence
- Confidence range: PASS (0.97)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-008-a1-c2

- Atomic structure: FLAG — combines three separate outcomes (fasting glucose, LDL, and triglycerides)
- Evidence count: PASS (2)
- Evidence relevance: PASS — both passages support the reported outcomes
- Original quotation: PASS - verified manually
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — no significant differences were reported in the three outcomes
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PARTIAL — atomicity issue needs review


#### Claim: cal-008-a1-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly supports
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.94)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-008-a2-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly refuses
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-008-a2-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly contradicts
- Original quotation: PASS — verified manually
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS


#### Claim: cal-008-a2-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — reports total participants but does not establish the claimed per-group threshold
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS — correctly reflects why the evidence neither establishes nor refutes the claim
- Confidence range: PASS (0.84)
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
| `cal-008-a1-c2` | Combines three separate outcomes: fasting glucose, LDL cholesterol, and triglycerides. This may violate the atomicity requirement. | Need review and consider splitting it into three atomic claims. |
| | | |
| | | |

## 📤 Sign-off

- [x] I checked this item. The problem list is full.
- [x] I did not edit the source file.

**Verifier signature:** ____________________
