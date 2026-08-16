# Amendment — Cure Module, filed BEFORE any artifact generation or scoring

**Date**: 2026-08-16 · **Scope**: the cure module (T1/T2/T3 + two calibration arms) of the
flagship criterion-validity audit · **Parent**: preregistration archived at
github.com/usmliuyao/educrew-prereg-archive @ `0dc8b882` + amendment `be3529e`

Nothing in the cure module has been scored. This amendment is filed so that everything the
executor has already *seen* is on the public record before any artifact is generated under the
final design.

## 1. A discarded pilot exists, and the executor saw its manipulation-check rate

On 2026-08-16 an initial T1 generation run reached roughly 95 of 200 pairs before it was stopped
and its outputs destroyed. Its anchor-lint clean rate was approximately **66%** (the exact figure
cannot be recomputed: the artifacts no longer exist, so this must be treated as approximate pilot
evidence, not as data). For comparison, the same lint applied to the 200 already-frozen T0
artifacts flags **163/200 = 81.5%** (first-hit breakdown 110 option / 48 stem / 5 number;
marginal 110 / 102 / 32) — that figure *is* exactly reproducible.

The pilot was destroyed because of §2, not because of its rate.

## 2. What changed after that pilot, and why

External adversarial review (two independent cross-model rounds) found that the original retry
policy retried on **target-canary** failures as well as source-lint failures. Retrying on a
target-canary hit lets the hidden target item decide which draft is kept — a one-bit oracle that
makes a nominally target-blind artifact target-conditioned. The policy is therefore now:

- **retry only on source-side anchor-lint failure**; a target-canary hit is quarantined immediately;
- exactly one deterministic retry, whose result is final either way (never best-of-two);
- both attempts' status, reason and hashes are recorded;
- a length-terminated generation is non-usable (a T2 cut off before its worked examples is not a T2).

This is a mandatory leakage repair, not a response to the observed rate. Its expected side effect
is that the clean rate will fall **below** the pilot's ~66%, reducing retention and power.

## 3. What did NOT change after seeing the rate

Explicitly unchanged, and this is the load-bearing commitment of this amendment: the **prompts**
(T1/T2/T3 wording), the **anchor-lint thresholds**, the **frame** (the same frozen 200-pair
sample, sha `b90b1fbb…`), the **sample size**, the **population rule**, and the **cure criterion**.
Altering any of those in response to the observed rate, while keeping a confirmatory label, would
be post-hoc tuning; both review rounds ruled so and the executor concurs.

## 4. Consequences accepted in advance

- The realized analysis population will be smaller than planned. Reported per arm: realized N,
  realized number of contributing subject clusters, and realized precision.
- **Gates**: an arm with N < 60 pairs **or** < 12 contributing clusters is reported
  **UNDERPOWERED**, never as a null result.
- The planning MDE of ≈9.5pp (80% power on the 187-pair audit population, vs-control leg only) is
  a **planning approximation**. At ~66% retention the pairwise common support is bounded by
  119–132 pairs, implying ≈11.7pp; T3, which loses pairs at two stages, could be ≈14pp. Every
  null statement must cite the **realized, arm-specific** floor actually computed, not 9.5pp.
- Pairs lost to lint or canary are reported by reason, with full-frame worst/best bounds on
  **both** criterion legs and a joint-criterion sensitivity verdict.
- Rejected artifacts are **not** scored as a secondary population; bounded sensitivity is the
  frozen treatment.

## 5. Measured size of the frozen test

The cure criterion is an intersection-union test (an arm must beat control by ≥5pp with the CI
excluding 0, **and** beat T0 with the CI excluding 0), with Holm over a fixed three-arm family
applied to the arm-level p-values. Review raised that a percentile cluster bootstrap under
unequal clusters may be mildly anti-conservative. Rather than swap estimators, the realized size
was **measured** on the actual 36-cluster / 187-pair profile (largest cluster 52):

**false-CURE rate 5.2%, Monte-Carlo 95% CI [4.1%, 6.3%]**, against a nominal 5%
(`size_study.py`, 1,500 null trials). The ceiling for leaving α unchanged was fixed at 6% before
the study ran; the measured rate is below it, so α stays at 0.05 and the realized size is
reported in the paper.

## 6. Integrity mechanics added since the parent preregistration

`approval_cure.json` binds, by SHA-256: the claim card, the frozen analyzer, both generators,
the runner, the T0 artifact generator, the three frame inputs, and the frozen T0 artifacts. The
runner refuses to score any arm using cure artifact kinds unless that approval is present, its
verdict field is exactly `CLEAR`, and every bound hash matches. Artifact files must carry a
generation header whose recorded code, prompt, model, payload and frame hashes match what the
approved code implies — self-declared provenance is not accepted. Receipt files must be complete
against their own committed row count; truncated or filtered receipts are refused.

Honest limit, stated rather than papered over: no in-process gate can stop an executor who edits
the code. These mechanisms stop drift and accident. What stands against fabrication is this
public record plus external review.
