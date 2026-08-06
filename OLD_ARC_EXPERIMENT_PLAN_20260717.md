# Experiment Plan

**Problem**: fixed-path LLM tutoring package 的 near-transfer 效应是否随 learner capability 改变符号。  
**Method thesis**: 在 resettable LLM 上用 common-pair complete blocks 估计 capability×package response surface，并只在 fresh data 上测试冻结 policy。  
**Date**: 2026-07-17  
**GPU status**: user infrastructure authorization granted; scientific execution remains NO-GO until the new exact pre-GPU inventory receives independent PASS

## Claim Map

| Claim | Why it matters | Minimum convincing evidence | Blocks |
|---|---|---|---|
| C1: package effect changes sign with capability | 核心 novelty；解释旧 aggregate null | same-family ordered capability levels、common pairs/errors、fresh MMLU-Pro replication、conditional effects cross zero | B1–B3 |
| C2: frozen policy reduces avoidable harm | 证明发现有部署价值 | fresh policy vs frozen best package；harm lower；near transfer non-inferior/superior | B3 |
| Anti-claim: 结果不是 headroom/subject/order/seed artifact | 防止旧错误重演 | placebo、period、target difficulty、selection map、LOSO、seed-aware sensitivity | B0, B4 |

## Paper Storyline

- **Main paper must prove**: C1；C2 只作 supporting claim。
- **Appendix**: far transfer、full period/seed diagnostics、union-error sensitivity、cost detail。
- **Cut**: FaithEval、ConFiQA、agent 全排列、learned CUE router、57 subjects、SMART、RL。

## Experiment Blocks

### B0 — CPU identification and integrity gate

- **Claim tested**: planned design can identify C1 without leakage or pseudo-replication。
- **Data**: recovered old fix/harm rates + candidate manifest metadata；不调用 GPU。
- **Artifacts**:
  - capability/calibration spec；
  - source-target manifest builder；
  - own-error/common-error estimand builder；
  - joint paired-outcome power simulator；
  - block/order scheduler；
  - machine-readable gate evaluator；
  - paired analysis fixtures。
- **Success**: all tests PASS；independent reviewer approves exact SHA；simulation yields feasible N and minimum common-error count。
- **Failure**: narrow claim to subject heterogeneity or stop route。
- **Priority**: MUST-RUN。

### B1 — Stage 1A single-learner MMLU feasibility

- **Claim tested**: pipeline produces valid complete blocks and sufficient discordance。
- **Learner**: one primary capability level passing floor/ceiling。
- **Packages**: No；Strong Single；Fixed-Path High。
- **Setup**: frozen source response；shared first explanation；isolated sessions；six order sequences balanced；deterministic or replicated-seed plan。
- **Metrics**: valid block rate、discordance、package×subject-calibration slope（subject-cluster robust interval；subject→pair bootstrap sensitivity）、LOSO dominance、period effect、tokens/latency。
- **Success**: machine gate passes pre-specified integrity/precision thresholds。
- **Failure**: repair or stop；不得称 competence。
- **Priority**: MUST-RUN。

### B2 — Stage 1B MMLU common-pair capability discovery

- **Claim tested**: C1 discovery。
- **Learners**: at least three same-family capability levels that are actually ordered by disjoint calibration。
- **Population**: \(\mathcal I_{\mathrm{common}}\), source wrong for every compared level。
- **Design**: every learner×pair traverses all three packages。
- **Primary**: package×continuous capability on near transfer。
- **Secondary**: marginal effects、fix/harm、far transfer、cost。
- **Success**: sign direction and precision enter frozen promising region；not single-subject driven；common support adequate。
- **Failure**: no Stage 2 policy claim；either credible null/subject result or stop。
- **Priority**: MUST-RUN conditional on B1。

### B3 — Stage 2 fresh MMLU-Pro confirmation and policy

- **Claim tested**: confirm C1；test C2。
- **Learners/packages**: same capability levels and three packages as B2；plus frozen capability policy。
- **Population**: fresh \(\mathcal I_{\mathrm{common}}\)。
- **Primary**: multiplicity-controlled replication of capability×package near-transfer sign change。
- **C2 criterion**: policy harm lower and near transfer within frozen non-inferiority margin or superior to Stage 1B best package。
- **N**: independently powered before MMLU-Pro outcomes。
- **Success**: C1 replication; C2 optional。
- **Failure**: delete general reversal/policy claims。
- **Priority**: MUST-RUN conditional on B2。

### B4 — Artifact and failure analysis

- **Claim tested**: rule out alternative explanations。
- **Checks**: headroom placebo preserving observed structure；target difficulty；period/order；seed variance；LOSO；common vs union-error sensitivity；pair audit。
- **Priority**: MUST for core robustness；far-transfer extras NICE-TO-HAVE。

## Run Order and Milestones

| Milestone | Goal | Runs/actions | Decision gate | Cost | Risk |
|---|---|---|---|---|---|
| M0 | Freeze specs | CPU manifest/power/analysis/gate | exact-SHA independent PASS | CPU only | wrong estimand |
| M1 | Dry validation | synthetic fixtures + recovered-data simulations | all adversarial tests PASS | CPU only | irrelevant simulation |
| M2 | GPU integrity smoke | 5 frozen non-semantic fixture pairs, 45 complete-path sessions; effect estimation forbidden | session/hash/order/validity PASS | measured, small | serving drift |
| M3 | Stage 1A | one learner、最多先筛 800 个已审计候选题对 | feasibility/precision gate | computed from smoke | sparse discordance |
| M4 | Stage 1B | ordered capability × package MMLU | common support + promising/futility rule | simulation-selected | intersection collapse |
| M5 | Freeze Stage 2 | policy, comparator, margin, N, analysis SHA | independent PASS | CPU only | outcome leakage |
| M6 | Stage 2 | fresh MMLU-Pro confirm + policy | final locked analysis | conditional | non-replication |
| M7 | Paper | result-to-claim rewrite | claim audit + PDF QA | no training | overclaim |

## Compute and Data Budget

- **Training**: none。
- **Frozen MMLU scope**: 39 named university/professional subjects (`specs/dataset_scope.json`), 8,373 unique items after removing 93 exact question+choices+answer duplicates by lowest global source index；10 disjoint calibration items per subject；respecting within-subject pairing, at most 3,983 one-source/one-near-target pairs before pair-quality filtering。
- **Current power implication**: after also powering the executable Stage 1A subject-calibration precision/LOSO gate, the 1,000-run staged simulation first puts the 95% Wilson lower bound for program success above 0.80 at 2,800 accepted candidate pairs (point estimate 0.837；Wilson lower 0.8128；median 648 common-error pairs；Stage 1A screens at most 800 candidates and has median 453 own-error pairs；robust Stage 1B two-sided CI crossing remains a separate, harder criterion)。If the answer-blind pair-quality pipeline cannot yield 2,800 accepted pairs, stop or redesign before a full run。
- **Inference cost formula**: eligible pairs × capability levels × packages × target count × replicated seeds, plus tutor generation；shared artifacts cached by content hash。
- **GPU-hours**: only after M2 measured throughput；no fabricated estimate。
- **Human work**: small blind pair-quality audit only；no training labels or model-answer annotation。
- **Biggest bottleneck**: common-error intersection and paired discordance, not model training。

## Frozen Statistical Requirements

- raw paired binary target correctness primary；
- fixes/harms always reported；
- small-cluster subject-robust joint Wald \(F(2,G-1)\) primary gate with conservative subject-cluster marginal-effect intervals；
- two-stage subject-cluster bootstrap that keeps learner×pair blocks intact as a locked sensitivity；
- restricted randomization permutation reassigns whole observed package sequences among blocks within learner×subject strata, preserving period outcomes、exact sequence counts、以及 registered seeds 共享的同一 sequence assignment；
- period handling locked before outcome inspection；
- replicated seeds do not increase independent N；
- Stage 2 margin/N independent of Stage 2 outcomes；
- multiplicity for C1/C2 contrasts；
- PASS/FAIL/INCONCLUSIVE gates emitted as JSON receipts。
- every calibration has exactly 39×10 disjoint items；invalid/blank/multi-label/out-of-range forced choices fail and never enter source-error support；
- blind audit packets are reconstructed from the candidate file before evaluation；
- pairing/model directories are bound by complete file receipts and frozen runtime versions；
- the independently issued fixed-path Round-3 approval record is the external trust root for gate evaluation、endpoint launch and GPU runners；the run command cannot substitute its own inventory SHA。

## Final Checklist

- [x] Main claim and anti-claim defined
- [x] Novelty isolated from adaptive/fading prior art
- [x] Static discovery separated from policy confirmation
- [x] CPU specs/scripts implemented and synthetic/adversarial tests pass
- [ ] Every pre-GPU script independently reviewed
- [ ] GPU smoke gate passed
- [ ] Stage 1A/1B passed
- [ ] Stage 2 confirmation completed
