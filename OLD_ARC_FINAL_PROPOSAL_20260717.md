# Research Proposal: Mapping Scaffolding Response Reversal in University-Level LLM Learners

## Problem Anchor

- **Bottom-line problem**: 当 LLM 学生在大学学科题上答错后，确定什么强度的 LLM 教学支架能够带来对独立同概念问题的即时迁移，而不是只帮助改同一道题。
- **Must-solve bottleneck**: 原 EduCrew 的聚合零效应可能把“低能力学生受益”和“较高能力学生受损”抵消；旧实验又因能力事后分组、题对质量、Monitor 时序和 Student history 错误而无法识别该机制。
- **Non-goals**: 不宣称人类长期学习；不宣称首次多智能体教育；不做通用 context fidelity；不以 FaithEval/ConFiQA 改写项目；不靠增加 Agent 或 benchmark 数量制造 novelty。
- **Constraints**: 保留原 EduCrew 的高校 MMLU/MMLU-Pro、source→target、Explainer/Questioner/Monitor/Distiller；先做有限 Stage 1 screening；所有 GPU 脚本先独立书面 review。
- **Success condition**: 在 target-blind、独立 calibration、无复用题对和正确闭环下，预注册检验能够区分平均无效与 competence-conditioned 正负效应；只有在新数据复现后，才检验一个冻结的最小支架策略是否减少伤害。

## Technical Gap

现有工作已经覆盖 LLM teacher 的 intervention timing、belief-adaptive teaching、knowledge-state routing 和 adaptive fading。因此缺口不是“会不会自适应”，而是一个更窄、来自原 EduCrew 异常的因果问题：

> 在 LLM learner 的高校 source-error → target-blind independent-transfer 设定中，固定支架剂量的因果效应是否随 pre-treatment competence 改变符号？

原 EduCrew 已有 No Tutor、Single 和 Full 的剂量雏形，也已观察到低基线受益、高基线受损；但旧 Full 同时改变剂量与决策逻辑，能力又主要在 subject 间变化。因此需要先测静态支架响应面，再谈 policy。

## Method Thesis

- **One-sentence thesis**: 用 target-blind、item-paired 的静态支架剂量实验，识别 LLM 教学近迁移效应是否随预先能力从帮助转为伤害；仅在独立复现后测试冻结的最小帮助策略。
- **Smallest adequate intervention**: No、Single、Fixed High 三个现有 fixed-path packages 的严格化；零个新训练模块。
- **Timeliness**: adaptive tutoring 已拥挤，但当前系统通常默认更多或更个性化支架不会在高能力 LLM learner 上系统性反噬。

## Contribution Focus

- **Dominant contribution**: 一个针对初始 source errors 的 target-blind、pre-treatment competence-calibrated、静态 scaffolding-response 设计，以及其是否出现 sign reversal 的确认性证据。
- **Supporting contribution**: 在 fresh data 上，一个由 Stage 1B 冻结的 capability-based assistance policy 是否比 best fixed-path package 少伤害/少成本。
- **Explicit non-contributions**: expertise reversal 理论本身；adaptive fading；agent roles；dataset；pairing 本身；人类学习。

## Proposed Method

### Complexity Budget

- **Frozen/reused**: 原 EduCrew 角色、source→target 任务、MMLU/MMLU-Pro、teacher/student revisions、forced-choice scoring。
- **New trainable components**: 0。
- **New deterministic pieces**: disjoint calibration、pair manifest、三剂量 state machine、paired analysis、power simulator。
- **Excluded**: learned router、SMART、RL、长期 memory、额外 agents、通用 tutoring benchmarks。

### Primary Estimands

对 learner \(l\)、其初始答错的 source \(i\)、near target outcome \(Y_{lia}\) 和 fixed-path package \(a\)，Stage 1A 的 estimand 是：

\[
\tau^{\mathrm{own}}_a(c)=E[Y_{lia}-Y_{li0}\mid S_{li}=\mathrm{wrong}, C_{ls}=c].
\]

其中 \(C_{ls}\) 来自与正式 source/target 不重叠的 learner×benchmark×subject calibration。Stage 1A 只对该 learner 的“初始错误人群”作结论，不泛化为所有问题或人类学生。

Stage 1B/2 另行定义 common-error intersection：

\[
\mathcal I_{\mathrm{common}}
=
\{i:S_{li}=\mathrm{wrong}\ \text{for every compared capability level }l\},
\]

\[
\tau^{\mathrm{common}}_a(c)
=E[Y_{lia}-Y_{li0}\mid i\in\mathcal I_{\mathrm{common}}, C_{ls}=c].
\]

learner-capability reversal 的主张严格限制在 \(\mathcal I_{\mathrm{common}}\)。该集合偏向更难或更模糊的 source，因此不外推到每个模型各自全部错误题。

单一 learner 的 \(c\) 主要在 subject 间变化，因此它只用于 feasibility screening。只有当共同题对上的至少三个同家族 capability levels 在相同 subjects 内呈现有序 dose-response，才升级为 learner-competence claim。

### Counterbalanced Fixed-Path Packages

同一 learner–source–target pair 在完全隔离的新 sessions 中遍历以下三种 potential-outcome packages；每个 learner×source 只生成一次初始 source response 并跨 packages 复用：

1. **No Assistance**: target 直接作答；
2. **Strong Single**: 冻结 teacher first explanation → fixed-budget distillation card → target；
3. **Fixed High EduCrew**: 与 Strong Single 字节相同的 first explanation → diagnostic probe → Student full-history response → Monitor structured diagnosis → 必定执行一次 response-conditioned re-explanation → second probe/response → fixed-budget distillation card → target。

Fixed High 的 turn count 和 action path 对所有样本相同。Monitor 只生成结构化诊断供后续解释使用，不决定是否升级。因此它是 **fixed-path, adaptive-content high-support package**：对比识别整个增量交互 package 的效果，不把差异归因于 turn count 单独作用。

执行与随机性规范：

- 三种 package 的六种执行顺序在 learner×subject 内尽量等量，period/order 写入 receipt 并进入诊断模型；
- 每次 package 使用新 session/conversation ID，无 transcript、KV cache、mutable memory 或 online update 跨 session；
- target 永不进入 tutor-side prompts；
- 默认所有评估 deterministic decoding；若任一组件采用 stochastic decoding，则预注册 replicated seeds，并把 seed 作为 block 内重复而不是独立样本；
- model revision、prompt hash、sampling config、source-response hash、shared-explanation hash 全部写入 manifest。

### Competence Calibration

- calibration items 与 source/targets 全局不重叠；冻结范围为 39 subjects × exactly 10 items，任何少/多/重复/错 subject 均 fail closed；
- 计算 subject accuracy 和 gold-vs-best-alternative margin；
- continuous score、shrinkage 和任何切点在 treatment outcome 解盲前冻结；
- 主要模型使用 continuous competence；low/high 只用于边际效应可视化；
- source/target difficulty 由不属于 evaluated students 的冻结 reference scorer 在 treatment 前估计。

### Pair Manifest

- 先于任何 treatment outcome 冻结；
- source/target 不复用，target 不进入 tutor prompt；
- 每个 source 配 near target；far target 为 secondary robustness，而非 Stage 1 主三阶交互；
- pair audit 只检查概念相关性、答案正确性、泄漏和 near/far 定义，不标模型输出、不生成训练数据；
- 记录 wrong-source filter 对 subject、difficulty 和 option distribution 的改变。

### Stage 1A — Single-Learner Feasibility Screen

- **Benchmark**: MMLU university subjects；
- **Learner**: 一个通过预注册 floor/ceiling gate 的主 student；
- **Arms**: No、Single、Fixed High；
- **Primary**: near-transfer package × continuous subject-calibration score；
- **Secondary**: fixes、harms、far transfer、token/call cost；
- **Inference**: Stage 1A 估计每 1 个 observed subject-calibration SD 的 package contrast slope；subject-cluster robust interval 是冻结精度门，保留 subject→pair 层级的 bootstrap 是敏感性分析，并用 leave-one-subject-out slope change 排除单一 subject 支配。Stage 1B 的主门禁为小簇修正的 subject-cluster robust joint Wald \(F(2,G-1)\)，并报告预设 low/high capability 边际效应的保守 subject-cluster intervals。尊重 period/order 的 restricted permutation、period accuracy 与 leave-one-subject-out 全部在解盲前锁定。
- **Role**: 只确认管线、discordance、subject-calibrated heterogeneity 和样本精度，不能单独证明 learner competence reversal。

样本量由 GPU 前 simulation 冻结。补入实际 Stage 1A precision/LOSO gate 后，原 `N≈200` 不足；当前冻结规划是在一个主 learner 上先筛最多 800 个候选题对（模拟中位约 453 own-error pairs），不是增加数据集或模型。

### Stage 1B — Common-Pair Capability × Dose Discovery

只有 Stage 1A 的数据质量与 discordance gate 通过后，才在同一冻结 MMLU manifest 上加入同家族的较低和较高 capability levels，形成至少三个实际 calibration 分数有序且通过 floor/ceiling gate 的 student levels。

- 所有 capability levels 共享 source/target pair manifest；
- 每个 capability level 遍历 No、Single、Fixed High 三个静态剂量；
- competence 主变量来自 disjoint calibration，不用参数量替代；
- primary population 明确定义为 \(\mathcal I_{\mathrm{common}}\)，要求同一 source 在所有比较 capability levels 均为初始错误；
- 若 common-error pair 数、subject 覆盖或 competence separation 不足，learner-competence 路线停止，只保留 subject heterogeneity；
- 主要 response surface 为 ordered package budget × measured capability，pair 与 subject 被固定/分层；
- Stage 1B 用于发现并冻结 policy，不作为独立确认。

### Stage 2 — Independent Confirmation and Policy Test

只在 Stage 1B gate 通过后执行：

1. 用 Stage 1B 结果冻结 competence policy 和所有 thresholds；
2. 在 fresh MMLU-Pro pairs 上运行相同的至少三个同家族有序 capability levels；
3. 重复三种 fixed-path packages，在 \(\mathcal I_{\mathrm{common}}\) 上确认 capability×package response surface；
4. 另加一个 frozen policy arm，它只在 No/Single/Fixed High 三个已定义 packages 中选择；
5. policy 与 Stage 1B 选出的 best fixed-path comparator 比较，使用预注册 multiplicity control；
6. Stage 2 在查看 MMLU-Pro outcome 前冻结独立样本量和 non-inferiority margin；policy 成功要求 harm 更低且 near transfer 相对 comparator 非劣或更优。

不声称逐 turn action optimal，因此不需要 SMART；若未来要证明 Monitor 的每个动作最优，那是下一篇研究。

### Non-Peeking Gate

1. **Blinded integrity**: no leak/reuse；pair audit pass；competence spread；floor/ceiling；完整 outputs；common-error attrition；
2. **Locked primary**: Stage 1A 为 package×subject-calibration；Stage 1B/2 为 \(\tau^{\mathrm{common}}\) 的 package×capability；
3. **Futility**: CPU simulation 冻结 minimum scientifically relevant interaction；若 one-sided upper bound 低于该阈值，停止；
4. **Ambiguous**: 区间宽则报告 inconclusive，不包装为支持；
5. **Fresh confirmation**: policy/threshold 一旦看过 Stage 1B treatment effects，只能在 Stage 2 主张确认。

所有 gate 输出为 machine-readable JSON，包含输入 SHA、阈值、观测值、PASS/FAIL/INCONCLUSIVE、时间戳和允许的下一阶段；执行 runner 必须 fail closed 地验证并重新计算该 receipt。Round-3 exact inventory SHA 只从审查完成后写入服务器固定路径的 approval record 读取；gate、端点启动器和 GPU runner 不接受调用方临时选择的 inventory SHA，不能由待审 inventory 自己声明信任根。

### Failure Modes

- **Headroom**: raw binary outcome 为主；fix/harm 分解、source/target baseline margin 和 placebo simulation 为 robustness，不使用 headroom-normalized gain 作为主结果。
- **Regression to mean**: competence 与 source/target disjoint。
- **Subject confounding**: Stage 1A 降级为 screening；Stage 1B/2 要求 common-pair、within-subject、ordered-capability replication。
- **Wrong-source selection/collider**: estimand明确条件化；报告 selection map；不泛化。
- **Pair difficulty**: target-blind construction、reference difficulty、small blinded audit。
- **Insufficient discordance**: power simulator 使用三 package 的 joint paired binary outcomes、旧 fix/harm dependence、common-error attrition、capability separation uncertainty、subject/pair clustering、multiplicity 和 Stage 1A→1B stopping；replicated seeds 只估计 decoding variance，不膨胀独立 N。
- **Policy collision**: policy 不计 novelty，只测试 reversal 的部署意义。

## Novelty and Elegance Argument

AAAI 2026 adaptive scaffolding、Saha/AToM/ARPG+ 已堵住通用 competence-aware intervention 与 fading。本文只守以下差异：

> 对 LLM-as-learner，在大学级 source error 之后，以独立 near target 为 outcome，逐 item 比较 fixed-path tutoring packages，并检验其 causal effect 是否随 independently calibrated capability 改变符号；随后仅在 fresh data 上测试减少 harmful assistance 的冻结 policy。

这不是一个大系统，而是把原 EduCrew 未识别的核心现象变成可反驳实验。当前 novelty 约 `5.8–6.0/10`；只有在共同题对/共同 source-error support 上干净复现 sign reversal，并在 held-out data 得到 policy gain，才可能达到 `7.0–7.3/10`。

## Claim-Driven Validation

### Claim 1 — Static scaffolding response declines with competence

- **Minimal experiment**: Stage 1 three static arms on MMLU near transfer。
- **Metric/test**: paired raw accuracy；package×continuous capability 的 subject-cluster robust joint Wald \(F(2,G-1)\)；预设 capability 点的边际效应与 sign crossing；fix/harm；block/period-respecting permutation sensitivity。
- **Convincing evidence**: 方向、预设能力点边际效应、LOSO 稳健；非 floor/ceiling/difficulty 所致。
- **Failure**: effect 为零、只在一个 subject、或被 headroom/placebo 复现。

### Claim 2 — Replicated reversal supports a lower-assistance policy

- **Minimal experiment**: Stage 2 fresh MMLU-Pro × at least three ordered same-family capability levels；common-pair static confirmation + frozen policy vs best static。
- **Metric/test**: near-transfer paired accuracy、harm、cost；multiplicity-adjusted CI。
- **Convincing evidence**: 同 subject 内跨 learner 的负 moderation；policy 降 harm 且总体 transfer 非劣/更优。
- **Failure**: 不复现则删除 learner-reversal 和 policy claims。

## Experiment Handoff

- **Must prove**: C1 Stage 2 replication；C2 仅 supporting。
- **Must run before GPU**: manifest tests、state-machine tests、forced-choice tests、power simulation、blind audit sampler、analysis fixtures。
- **Highest risk**: effective competence variation and discordant outcomes, not model training。

## Compute & Timeline

- **Training**: none。
- **GPU budget**: 由 frozen N × measured smoke-test throughput 计算；Stage 2 conditional。
- **Human work**: small blind pair-quality audit only。
- **Order**: CPU specs/tests/reviews → integrity smoke without treatment inspection → Stage 1 → gate → conditional Stage 2。
