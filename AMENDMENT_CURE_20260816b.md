# Amendment (b) — Cure Module: generation-budget defect, filed before regeneration

**Date**: 2026-08-16 (later the same day as `AMENDMENT_CURE_20260816.md`) · **Scope**: the cure
module's artifact generation · **Status**: filed BEFORE any regeneration and before anything is
scored. No transfer outcome has been observed for any cure arm.

## 1. What happened

The first artifact-generation pass under the frozen design ran T1 and T2 to completion:

| arm | max_tokens | declared length | clean | truncated | lint | canary |
|---|---|---|---|---|---|---|
| T1 | 384 | 150–250 words | 129 (64.5%) | **27 (13.5%)** | 41 | 3 |
| T2 | 640 | 250–400 words, two parts | **24 (12%)** | **166 (83%)** | 6 | 4 |

A length-terminated generation is quarantined as non-usable — a rule added at external review's
insistence, precisely because a T2 cut off before its worked examples is not a T2. That rule
worked: without it, 166 truncated artifacts would have been scored as though they implemented
the declared manipulation.

With 24 usable pairs, T2 fails the pre-registered N ≥ 60 gate, and T3 — which is built from T2's
usable artifacts — fails with it. **Two of the three treatment arms cannot be tested at all under
the frozen budgets.**

## 2. Diagnosis: a specification defect, not an unfavourable result

The token budgets were set too low to contain the word counts the prompts themselves demand.
400 words of technical prose with step-numbered worked examples and headings does not fit in 640
tokens. The frozen design therefore *cannot produce the arm it declares*, in the same class as a
pipeline that crashes: it is not a low clean rate, it is a missing manipulation.

We distinguish this from post-hoc tuning on three grounds, and invite the reader to check each:

1. **No outcome was observed.** Not one transfer score, for any cure arm, has been computed.
   What was observed is a property of the *inputs* — whether the teacher's own text fit in its
   budget.
2. **The fix is derivable a priori.** The new budgets come from the declared word counts by a
   fixed rule — `max_tokens = 2.5 × max_declared_words`, rounded up — not from searching for a
   value that produces a desired retention. Applying that rule *before* running would have given
   the same numbers.
3. **The changed quantity is orthogonal to the outcome.** Whether a teacher's explanation runs
   long depends on the topic's verbosity, not on whether the learner will later transfer.

## 3. What changes, and what does not

**Changes** (token budgets only):

| arm | old | new | basis |
|---|---|---|---|
| T1 | 384 | **640** | 250 declared words × 2.5 |
| T2 | 640 | **1024** | 400 declared words × 2.5 |
| ceiling_concept | 384 | **640** | uses the T1 prompt |
| ceiling_direct | 384 | **384, unchanged** | defined as T0's treatment applied to the target; its budget must match T0's or the comparison is not the one claimed |
| T3 restatement | 128 | **128, unchanged** | two sentences fit comfortably; no truncation observed |

**Explicitly unchanged**: every prompt's wording, the anchor-lint thresholds, the target canary,
the retry policy, the frame (`pair_sample_200.jsonl`, sha `b90b1fbb…`), the sample size, the
population rule, the two gates (N ≥ 60 pairs and ≥ 12 clusters), and the cure criterion.

**Regenerated**: T1, T2, ceiling_concept. The artifacts produced under the old budgets are
discarded, and their manipulation-check tallies are reported above so the discarded pass is on
the record rather than erased.

## 4. A disclosure about the already-published audit half

Checking T0's frozen artifacts for the same failure — `finish_reason` was not recorded in the
original generator, so the only available proxy is whether the text ends mid-sentence —
**about 8% (15/200) of the published T0 artifacts appear to be truncated**, and this went
undetected in the audit run.

This does not change the audit's conclusion, and if anything sharpens it: even with roughly one
in twelve tutoring artifacts cut short, T0 still lifted same-item accuracy by 33–48 points while
producing no transfer gain at all. It is nevertheless a limitation of the published half and is
recorded here rather than left for a reader to find. The audit's receipts, gates and conclusion
stand unamended; only this limitation is added.

## 5. Consequences accepted

The regenerated arms will have higher retention than the discarded pass, and therefore more
power. That direction is disclosed here in advance so it cannot later be presented as a happy
accident. The realized N, cluster count and arm-specific detection floor will still be computed
and reported per arm, and the UNDERPOWERED verdict remains available to any arm that misses
either gate.

T2 and T3 artifacts will be longer than T1's and than T0's. That length difference is inherent
to the manipulation — worked examples take words — and is what the concept-permuted arms
(T1p/T2p/T3p) exist to control: they carry the same length and format with the wrong concept.
Token counts per arm are reported.
