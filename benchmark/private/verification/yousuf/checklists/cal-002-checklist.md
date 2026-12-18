# SciClaimBench item verification checklist

**Verifier:** Yousuf Kamal Himel
**Date:** 14/12/2026
**Batch:** `private/calibration_items.jsonl`, inside the benchmark folder
**Guide:** [`MEMBER_GUIDE.md`](../../../../MEMBER_GUIDE.md)

## 📂 Item

| Field | Value |
|---|---|
| `item_id` | `cal-002` |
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

- [ ] Each claim is one small checkable fact.(FLAG: cal-002-a0-c3 wording is unclear)
- [x] Compound claims are split. None is labeled as one claim.
- [x] The cited passages alone decide the claim.
- [x] Passages are verbatim, or excerpts marked with an ellipsis; each locator opens.
- [x] Verdict order: `contradict` first, then `support`, else `neutral`.
- [x] Numbers match after unit change.
- [x] Negation is read the right way round.
- [x] Shared topic alone is not support.
- [x] A compound claim with only one good part is not `support`.

### Claim-by-claim review notes

#### Claim: cal-002-a0-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS —verified manually
- Source locator: PASS —verified manually
- Gold verdict: PASS (support)
- Verdict rationale: PASS
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Source type: PASS
- Overall review: PASS — all listed claim-level checks completed

#### Claim: cal-002-a0-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS
- Original quotation: PASS —verified manually
- Source locator: PASS —verified manually
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Overall review: PASS — all listed claim-level checks completed.

#### Claim: cal-002-a0-c3

- Atomic structure: PASS — one main proposition, not a compound claim.
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — discusses WOMAN-2 prevention trial, not WOMAN trial mortality results by anaemia status.
- Original quotation: PASS — manually verified
- Source locator: PASS — manually verified
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS
- Confidence range: PASS (0.87)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: FLAG — the comparison group for "more" is not specified
- Overall review: PARTIAL — wording clarity issue recorded for review

#### Claim: cal-002-a1-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly supports
- Original quotation: PASS — manually verified
- Source locator: PASS — verified
- Gold verdict: PASS (support)
- Verdict rationale: PASS — correct
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS — clear
- Overall review: PASS

#### Claim: cal-002-a1-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly supports
- Original quotation: PASS — manually verified
- Source locator: PASS — manually opened
- Gold verdict: PASS (support)
- Verdict rationale: PASS — correctly reflects the evidence
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS — no issue

#### Claim: cal-002-a1-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly supports the claim
- Original quotation: PASS — matches passage
- Source locator: PASS
- Gold verdict: PASS (support)
- Verdict rationale: PASS — correctly reflects the evidence.
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-002-a2-c1

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly refutes the claim
- Original quotation: PASS — verified manually
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly identifies that the evidence refutes the claimed benefit
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-002-a2-c2

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: PASS — directly refutes the claim
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (contradict)
- Verdict rationale: PASS — correctly explains why the evidence refutes the claim
- Confidence range: PASS (0.96)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS

#### Claim: cal-002-a2-c3

- Atomic structure: PASS
- Evidence count: PASS (1)
- Evidence relevance: LIMITED — discusses intramuscular TXA pharmacokinetics in healthy volunteers, not mortality outcomes in the WOMAN trial.
- Original quotation: PASS — manually verified
- Source locator: PASS
- Gold verdict: PASS (neutral)
- Verdict rationale: PASS — correctly explain why the evidence neither establishe nor refutes the claim
- Confidence range: PASS (0.87)
- Retrieved date format: PASS (2026-11-19)
- Evidence licence: PASS
- Wording clarity: PASS
- Overall review: PASS


## 📜 Source

- [x] `source.kind` is `original` or `adapted`.
- [x] Original items use `CC BY 4.0`.
- [N/A] Adapted items list citation, locator, licence, and what changed.
- [x] No GPQA, HLE, or MMLU-Pro test text in the item.
- [x] No SciFact claim or passage text in the item.
- [x] No PII, private data, or model output in the item.

## 📝 Problems found

| Claim or item | Problem | Suggested fix |
| --- | --- | --- |
| cal-002-a0-c3 | The comparison group for "more" is not specified in the claim | Clarify whether women with moderate or severe anaemia are being compared with women without anaemia |


| | | |
| | | |
| | | |

## 📤 Sign-off

- [x] I checked this item. The problem list is full.
- [x] I did not edit the source file.

**Verifier signature:** ________Yousuf____________
