# EduCrew Higher-Ed Recovery Arc — Terminal DIAGNOSIS(2026-08-05)

**标签:DIAGNOSIS(非 METHOD)。** 按 doctrine §4,"未找到方法——这是经验证的原因"是有效终局输出。
**终止依据:预注册止损线触发 + 用户明确签署**(二者兼备;非单方 novelty 退缩)。

## 1. 被终止的研究主张

> Among resettable LLM learners sharing the same university-level source error, the causal contrast between a fixed-path high-support tutoring package and a shared one-shot explanation changes sign across independently calibrated capability levels when success is measured on a target-blind independent near-transfer item.

该主张本身在 idea 层面**未被杀死**:2026-08-05 的 §2 查新(`idea-stage/PREEMPTION_CHECK_20260805.md`)判定格子 OPEN。杀死这条弧的不是 novelty,而是**可行性的预注册数字**。

## 2. 经验证的终止原因(kill 链条,全部可复核)

1. **冻结止损线**:`refine-logs/EXPERIMENT_PLAN.md`(计划冻结于 2026-07-17)明文规定:"If the answer-blind pair-quality pipeline cannot yield **2,800** accepted pairs, **stop or redesign before a full run**."
2. **实际产量**:冻结的 answer-blind 配对流程(bge-m3、cosine ≥0.65、同学科、端点不复用、种子 20260717)在 8,373 题冻结范围上产出 **1,923 对**(`artifacts/pre_gpu/pairs/near_pair_candidates_summary.json`;n_candidate_edges=14,934)。
3. **算法上限也不够**:Codex 复现全图后用最大基数/最大权匹配证明同一标准下的算法上限为 **2,259 对(+17.5%)**——仍低于 2,800。对应功效内插:program success ≈0.767、Wilson 下界 ≈0.739、expected max CI width 0.117,均未达 `specs/power_config.json` 的多重判据(Wilson ≥0.80、CI ≤0.12)。
4. **1,000 次功效重放**(`artifacts/pre_gpu/power_summary_replay_20260805.json`,实测档位表):1,923 对内插 program success ≈0.709 / Wilson ≈0.680;2,800 档才首次达标(0.834/0.810)。
5. **无合法绕行**:
   - 放宽 cosine 门槛 / 扩学科范围 = 质量/定位洗数,违反 doctrine §6,拒绝;
   - target/source 复用 = 复犯旧 v0 的伪重复错误,拒绝;
   - "推迟到 Stage 1A 后用实测量重算功效"经 Codex 对战(ruling C)判定为**偷看**:重算量中 package discordance 依赖 treatment outcomes(`simulate_paired_power.py` 中 `np.ptp(valid_outcomes)`),且 `specs/stage1b_gate.json` 的 `require_power_pass: true` 使功效不达标时 Stage 2 无法被授权——Opus 复核代码与门禁文本,属实,接受;
   - 一源多靶重设计 = 改变 estimand 与功效模型,等于另立新研究,不属于本弧。
6. **即使强行走完,天花板更低**:审查判定若 Stage 1B inconclusive、仅 Stage 2 阳性,不构成"干净复现",conditional novelty 7.0–7.3 档不可主张。剩余成本(重设计审查 + 全部 GPU + 120 对双人盲审)对应的期望产出低于放弃成本。

## 3. 本弧已验证的正面产出(可复用资产)

- **管线诚信体系跑通**:45-session GPU 完整性冒烟全绿(`artifacts/pre_gpu/smoke_run_20260805/`:465 次泄漏金丝雀 0 违规、fixed-path 0 违规、新会话率 1.0);Round-3→5 exact-SHA 审查链 + fail-closed 门禁在真实 GPU 上端到端工作,包括 Round-4 FAIL 正确拦截排程-端点绑定不一致。
- **§2 查新(2026-08-05)**:能力条件化"独立迁移"符号反转的格子在 retrieval/context-utility 带与教育带均未被占;相邻带占据的是"同题辅助路由"lesson(Mallen 2023、Maekawa 2024、Saha 2023 Fig.2)。此结论对后继 idea 仍有效。
- **1,923 对 answer-blind 高校题对 + 120 对盲审包**(冻结、可追溯、无泄漏),可服务于任何后继高校迁移研究。
- **可复现的负结果**:在 39 个高校学科、8,373 题、cosine 0.65 质量线下,一源一靶不复用的题对上限 ≈2,259——这是对"MMLU 能支撑多大规模配对迁移实验"的可引用量化。
- **方法学教训(经对战验证)**:discordance 类指标是 treatment-outcome 的函数,不得进入"盲态"功效重算;greedy 匹配相对最优匹配在此类图上损失 ~17.5%。

## 4. 资产处置

- 本地 `/Users/timmy/Downloads/EduCrew/educrew_higher_ed_recovery/` 为唯一正本,全部凭证已归档(smoke、pairs、power replay、gate receipts、endpoint receipts、日志:`artifacts/pre_gpu/` 与 `artifacts/pre_gpu/server_final_evidence/`)。
- Server D 上的执行副本与模型权重(Qwen 7B/3B/1.5B、bge-m3,均为公开可重下模型)于 2026-08-05 删除,腾还磁盘给并行项目。
- 人工盲审义务随弧终止一并解除(盲审包保留,供后继研究复用)。

## 5. 后继方向(不在本文档内决策)

按 2026-08-05 会话前段结论:拓宽 idea 漏斗(修订 RESEARCH_BRIEF 锚点规则、多源检索、idea 阶段即引入 Codex 对战),组合式押注(一条稳弧 + 一条高上限弧)。resettable-learner complete-block 因果评测协议本身(round-3 review 认定的 frontier leverage)是候选高上限种子之一。
