# SciClaimBench item verification checklist

**Verifier:** Yousuf Kamal Himel
**Date:** 18/12/2026
**Batch:** `private/calibration_items.jsonl`, inside the benchmark folder
**Guide:** [`MEMBER_GUIDE.md`](../../../../MEMBER_GUIDE.md)


## 📂 Item

| Field | Value |
| --- | --- |
| `item_id` | `cal-023` |
| `stratum` | `math_cs` |
| `status` | `drafted` |
| Question present | yes |
| Options present | yes (4 options) |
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

#### Claim: cal-023-a0-c1

- Atomic structure: PASS
- Evidence count: PASS (2)
- Evidence relevance: PASS — the first passage supports the claim
- Original quotation: PASS — both manually verified.
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS
- Confidence range: PASS (0.95)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-023-a0-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — the passage directly support
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-023-a0-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — the passage support directly
- Original quotation: PASS — manually verified.
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-023-a1-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — the passage directly states that satisfying the pumping lemma conditions does not guarantee regularity
- Original quotation: PASS — manually verified.
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-023-a1-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — the passage directly states that the pumping lemma is necessary but not sufficient for regularity
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS
- Confidence range: PASS (0.97)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-023-a1-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — the passage mentions separate pumping lemmas for regular and context-free languages but does not directly establish whether the regular-language lemma applies unchanged to context-free languages
- Original quotation: PASS — manually verified.
- Source locator: PASS
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS
- Confidence range: PASS (0.78)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-023-a2-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — the passage directly explains that the pumping lemma is used to prove non-regularity, not regularity
- Original quotation: PASS — manually verified.
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS
- Confidence range: PASS (0.94)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-023-a2-c2

- Atomic structure: PASS
- Evidence count: PASS (2)
- Evidence relevance: PASS
- Original quotation: PASS — both manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — both passages state that the language is non-regular which contradicting the claim that it is regular.
- Confidence range: PASS (0.94)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-023-a2-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — the passage directly states that the pumped substring y must have a length of at least one
- Original quotation: PASS — manually verified.
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS
- Confidence range: PASS (0.95)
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

**Verifier signature:** _____Yousuf_______________
