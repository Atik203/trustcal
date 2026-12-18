# SciClaimBench item verification checklist

**Verifier:** Yousuf Kamal Himel
**Date:** 16/12/2026
**Batch:** `private/calibration_items.jsonl`, inside the benchmark folder
**Guide:** [`MEMBER_GUIDE.md`](../../../../MEMBER_GUIDE.md)



## 📂 Item

| Field | Value |
| --- | --- |
| `item_id` | `cal-010` |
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

#### Claim: cal-010-a0-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — Evidence directly supports the claim
- Confidence range: PASS (0.95)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

 #### Claim: cal-010-a0-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — Evidence says ionization energy increases across a period, but the claim says it decreases
- Confidence range: PASS (0.95)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-010-a0-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — Evidence states that radius increases down a group
- Confidence range: PASS (0.94)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue

#### Claim: cal-010-a1-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS — verified manually
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — Evidence directly support
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue

#### Claim: cal-010-a1-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — Evidence says first ionization energy increases across a period
- Confidence range: PASS (0.95)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue

#### Claim: cal-010-a1-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — Evidence states that effective nuclear charge increases across a period
- Confidence range: PASS (0.94)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS -no issue

#### Claim: cal-010-a2-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — Evidence says covalent radius decreases across a period, but the claim says it increases
- Confidence range: PASS (0.95)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-010-a2-c2

- Atomic structure: FLAG — Claim combines similar chemical behavior with the reason.same number and distribution of valence electrons
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — Evidence directly supports both the similar chemical behavior and the shared valence-electron configuration
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PARTIAL — Atomicity issue needs review.

#### Claim: cal-010-a2-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — Evidence discusses similar chemical behavior and valence electrons, not covalent radii
- Original quotation: PASS — manually verified
- Source locator: PASS — same verified passage
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS — The evidence neither supports nor contradicts the claim about identical covalent radii
- Confidence range: PASS (0.88)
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
| cal-010-a2-c2 | Claim is compound/non-atomic,It combine similar chemical behavior with the explanation about the number and distribution of valence electrons | review and split it into separate atomic claims if needed |
| | | |
| | | |
| | | |

## 📤 Sign-off

- [x] I checked this item. The problem list is full.
- [x] I did not edit the source file.

**Verifier signature:** _________Yousuf___________
