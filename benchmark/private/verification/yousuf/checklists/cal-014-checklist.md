# SciClaimBench item verification checklist

**Verifier:** Yousuf Kamal Himel
**Date:** 17/12/2026
**Batch:** `private/calibration_items.jsonl`, inside the benchmark folder
**Guide:** [`MEMBER_GUIDE.md`](../../../../MEMBER_GUIDE.md)


## 📂 Item

| Field | Value |
| --- | --- |
| `item_id` | `cal-014` |
| `stratum` | `physics_chemistry` |
| `status` | `drafted` |
| Question present | yes |
| Options present | yes |
| Gold answer present | yes |
| Number of positions | 3 |
| Claims per position | 3 |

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

#### Claim: cal-014-a0-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — The passage defines activation energy but does not establish whether temperature changes it
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS — The passage defines activation energy and compares it with molecular kinetic energy, but does not state that temperature changes activation energy
- Confidence range: PASS (0.86)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-014-a0-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — the evidence directly support
- Original quotation: PASS — Manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS
- Confidence range: PASS (0.95)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-014-a0-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — the evidence links increased concentration with faster reaction rates but does not establish a doubling relationship or apply it to every reaction
- Original quotation: PASS — Manually verified
- Source locator: PASS
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS — the evidence states that increased concentration raises collision chances and reaction rate, but it does not establish that doubling concentration doubles the rate of every reaction
- Confidence range: PASS (0.87)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-014-a1-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — The evidence directly explains how temperature affects molecular energy
- Original quotation: PASS — Manually checked.
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — The evidence says higher temperature increases the fraction of energetic molecules not decreases it
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-014-a1-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — evidence directly supports the claim
- Original quotation: PASS — manually checked
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — The evidence support the same idea as the claim
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS


#### Claim: cal-014-a1-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — the evidence discusses concentration, not temperature
- Original quotation: PASS — manually checked
- Source locator: PASS — Manually checked in Section 12.5.
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS — The evidence does not explain how temperature affects collision frequency
- Confidence range: PASS (0.88)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-014-a2-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — the evidence directly supports the claim
- Original quotation: PASS — manually checked.
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS — CC BY 4.0.
- Wording clarity: PASS
- Overall review: PASS - no issue

#### Claim: cal-014-a2-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — The evidence directly supports the claim
- Original quotation: PASS — checked manually
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS
- Confidence range: PASS (0.95)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-014-a2-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — evidence directly supports the claim.
- Original quotation: PASS — Manually checked
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS
- Confidence range: PASS (0.94)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS


## 📜 Source

- [x] `source.kind` is `original` or `adapted`.
- [x] Original items use `CC BY 4.0`.
- [x] Adapted items list citation, locator, licence, and what changed.
- [x] No GPQA, HLE, or MMLU-Pro test text in the item.
- [x] No SciFact claim or passage text in the item.
- [x] No PII, private data, or model output in the item.

## 📝 Problems found

| Claim or item | Problem | Suggested fix |
| --- | --- | --- |
| | | |
| | | |
| | | |

## 📤 Sign-off

- [x] I checked this item. The problem list is full.
- [x] I did not edit the source file.

**Verifier signature:** ________Yousuf____________
