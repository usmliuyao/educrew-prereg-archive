# Round-1 Refinement: Does Fixing the Tutored Question Mean Learning? A Causal Criterion-Validity Audit of Same-Item Improvement for Target-Blind Transfer in Resettable LLM Learners

Date: 2026-08-05 · 回应 round-1 评审(6.6 REVISE)的全部 12 条 · Target: ARR/NeurIPS D&B

## Problem Anchor(不变)

被审计对象:LLM-tutoring 评测的默认结局——"学生模型在被辅导的题上答对 = 学到了"。审计问题:该结局对 target-blind 同概念近迁移是否是有效代理。范围措辞收窄(fix 12):结论 scoped 到"被审计的 tutor 构型 × Qwen2.5 家族三个规模档 × 本配对构造",不宣称"整个评测带"或普适"learning"。

## 主张结构(fix 11:一主一辅,C7 降为诊断)

- **Dominant Claim(唯一)**: 在冻结的 {tutor 构型, 学习者, 配对} 系统上,同题因果处理效应作为迁移因果效应代理的效度可以被逐题联合分布完整刻画,并给出决策后果(误标率及其区间)。
- **Secondary(显式探索性、comparator-specific)**: 联合分布与误标率随模型规模档(1.5B/3B/7B)的异质性。措辞固定为 "model-size-rung heterogeneity";禁用 capability curve / 因果能力 / dose / over-teaching / 确认性反转(fix 3, 4)。
- **C7 = 三臂对齐诊断,非主张**(fix 5):τ_correct、τ_perm 分别报告 + 联合模式解读表(四种模式各配 pre-written 解释);"concept-specific" 断言删除;permuted≈control 需预注册等效边际;附 target-信息审计。
- 移除:tutor-ranking flips(单家族不识别);C10/C14/C16 仅记录变量,不进入主张结构。

## Estimands(fix 1, 2, 3)

对每个 learner rung l、pair i:τ_same, τ_trans ∈ {−1,0,+1}(二元结局差)。

- **主对象:3×3 联合分布** π_jk^(l) = P(τ_same=j, τ_trans=k),j,k∈{−1,0,+1},每 rung 一张完整表。所有派生量从表读出,防止选择性关注单一失效形态。
- **主决策量 P2(误标率)**: P(τ_trans≤0 | τ_same=+1),显式报告分母 m_l=Σ1[τ_same=+1];**分母门**:m_l≥100 才解读 rung 间调节,50≤m_l<100 仅描述,m_l<50 判"不确定"(pre-written);同报互补漏报率 P(τ_same≤0 | τ_trans=+1) 与全部无条件率。
- **保留量 P1 改名**:"条件方向复制率"(conditional directional replication among same-item responders),附覆盖率分母;不再称 concordance。
- **P3**:ATE 校准差,标注"逐题误差可抵消",仅辅助。
- **P4 替换为**:逐 rung 表 + 两个命名对比(7B−1.5B;有序趋势检验可选),全部预注册。

## 冻结比较臂(fix 4,维持并明示局限)

{no-tutoring control, ONE frozen strong tutoring artifact}。明文:Secondary claim 只关于"这个冻结包 vs 无辅导",不能支持 dose/over-teaching/high-support-vs-one-shot 结论(那些属于独立的 C3 研究)。

## Fork 契约(fix 6,冻结)

每分支从不可变序列化前缀独立实例化;**全前缀哈希覆盖到干预结束**(不止干预前);分支间零共享 KV/RNG/会话对象;tutoring artifact 生成 target-blind(target 题面/答案/pair 标识不可见);同题支输出不回写任何共享态;端点由 arm-blind 冻结 scorer 评分(评分 prompt 不含臂/源信息);近重复措辞泄漏由现有金丝雀 + 配对盲审覆盖。

## 推断计划(fix 7, 8)

- 统一 **subject-cluster bootstrap**(逐题配对结构保留)为唯一推断口径;iid Wilson/精确二项只作描述性附注,明确标注非聚类有效。
- 多重比较:主决策量族 Holm。
- **确定性与重测子集(fix 8 修正后保留)**:temp=0 下 vLLM 连续批处理仍存在浮点归约序非确定性;重测子集(20 对 × 2 重放)测的就是这个**执行级非确定性**,统计量 = 逐题二元一致率(不是 ICC);若冒烟证实逐字节确定则删除该子集并记录。不确定性总口径:对冻结系统的有限总体对比 + 对题目/学科总体的泛化,两层分开陈述。

## 精度预算表(fix 9)

P2 的有效样本 = m_l = 200·q_l。预算表(95% Wilson 半宽,P2=0.5 最坏):m=200→±6.9pp;100→±9.6pp;50→±13.4pp;20→±20.1pp;rung 差(m=100 each)最坏半宽≈14pp。**与已终止弧 2,800 对目标的关系(prospective 声明)**:旧目标服务"三臂×能力交互的确认性功效";本研究是"冻结系统的描述性效标审计",主量是单系统内比例及其区间,不做交互确认——200 对回答的是不同的、更窄的问题,不是降低旧标准。分母不足 → 按 pre-written 规则报"不确定",禁止事后扩样(除非预先定义 internal-pilot 程序)。

## 已终止弧义务(fix 10,可审计化)

1. 公开不可变归档:旧预注册 + 止损记录 + ARC_TERMINAL_DIAGNOSIS 推送至公开仓库(GitHub commit hash / OSF),论文引用其哈希;
2. 本提案冻结版做时间戳+SHA 预注册(运行任何语义实验前);
3. 老/新设计 crosswalk 表(确认性反转→效标审计;三臂→两臂;2,800→200 的问题变更);
4. 明文:"至今未观测任何语义 treatment 结局;45-session 冒烟为非语义完整性夹具";
5. Secondary claim 全程标注 exploratory。

## 地基运行(规格微调)

200 optimal 配对 × 3 rungs × 2 臂 × 双分支 = 1,200 核心 states;+80 对 C7 三臂子集(240);+20 对 × 2 重放(120,条件保留);≈1,560 states ≤2 GPU-h(先小批量实测吞吐,超时先砍重测再砍 C7);tutor 自我效应预测哈希预登记(仅记录);预处理日志仅记录。

## Validation

- 主:3×3 表 + P2(+分母门)逐 rung;
- 诊断:C7 三臂联合模式;
- 敏感性:难度分层、greedy-vs-optimal 配对(附录级);
- 完整性:全套 fail-closed 链(SHA/隔离/金丝雀)沿用已验证实现。

## 四分支结论表(pre-written)

代理有效(P2 低且区间窄)/ 代理无效(P2 高)/ rung-异质(门通过且对比显著)/ 不确定(分母或区间不达标)——四种皆有 scoped 可发表措辞,自封性风险由分母门与区间标准约束(fix g:"任何方向都算贡献"措辞删除,改为"四种预定义结论各有明确可报告条件")。

---

# FROZEN PREREGISTRATION ADDENDUM(round-2 四项 blocker 的决议,2026-08-05 冻结)

## A1. 完整决策规则(数值化)

- **主决策量 P2 的裁决按聚类 CI 边界**:代理有效 ⟺ 95% cluster-bootstrap CI 上界 < 0.20;代理无效 ⟺ CI 下界 > 0.30;其余 → "不确定"。"区间窄" ⟺ CI 全宽 ≤ 0.20(聚类有效口径,替代单独的 m_l 门;m_l≥100 降为描述性次门)。
- **Rung 对比(恰好两个,均预注册)**:(i) P2(7B)−P2(1.5B) 对比;(ii) 有序趋势检验(1.5B→3B→7B,cluster-bootstrap 趋势统计量)。"optional" 措辞删除。族 = {对比 i, 趋势 ii},Holm,α=0.05。逐 rung 的 3×3 表与 P2 点估计+CI 为描述性主报告,不设检验。
- **C7 等效主张删除**(评审给出的选项二):只报 τ_correct、τ_perm 各自的点估计+聚类 CI 与四模式解读表(解释性,不检验);概念特异性一词不出现在任何主张句中。

## A2. 推断总体与 bootstrap 算法

- **总体**:超总体推断,目标 = 本配对构造覆盖的高校 MMLU 概念域;**抽样框 = 已 SHA 冻结的 1,923 对贪心匹配集**(近对候选文件 + 120 对盲审包均源于它);200 对按 subject 比例分层、确定性种子 20260805 抽取(脚本与清单 SHA 入预注册)。optimal-matching 扩集(上限 2,259)不进入主抽样框,仅作 R006 替代总体稳健性检查(评审定位:alternative-population robustness,非 ablation)。
- **算法**:subject-cluster bootstrap,B=10,000,重抽 subject(有放回、保留该 subject 全部配对),**同一重抽索引串联三个 rung**(保留跨 rung 依赖);percentile CI。条件量分母为零的 bootstrap 样本记 NA 丢弃并报告丢弃频率;NA 频率 > 5% 时该量自动降为描述性。
- 精度门以聚类 CI 宽度为准(A1),iid Wilson 仅作附录描述。

## A3. 重放门(执行非确定性,fail-closed)

- 冒烟必须以**生产等价批处理配置**重放(相同 max_num_seqs=8、混批构成、调度器设置);单请求串行下的确定性不算数。
- 账目:重测子集 = 20 对全臂全分支的**总计两次执行**(原始 + 1 次重放),即该子集 states ×2,总 states 预算按此计。
- 门槛:逐题二元一致率 ≥ 0.98。未达 → fail-closed 二选一(预注册顺序):(1) 全主运行降级为单请求串行执行(慢但确定),重新冒烟;(2) 若串行仍 <0.98,停止并报告,不得改用"执行分布上定义 Y"的事后补救。
- 若冒烟证实生产配置逐题(二元评分层)确定:删除重测子集,预算回收给 C7 子集。文本级差异但冻结二元评分一致 → 视为通过(评审确认的充分-非必要放宽)。

## A4. 披露包(语义运行前硬门,含用户动作)

- 内容(已可本地打包):旧弧 FINAL_PROPOSAL + EXPERIMENT_PLAN + ARC_TERMINAL_DIAGNOSIS_20260805 + 本提案冻结版 + crosswalk。
- **Crosswalk(事实校正版)**:旧设计 = 三个 fixed-path packages {No Assistance, Strong Single, Fixed High},**主对比 = Fixed High − Strong Single**,确认性 capability×package 交互,N 目标 2,800 对;新设计 = 两臂 {control, frozen artifact},描述性效标效度审计,200 对,主量为比例+CI。以公开归档的旧预注册原文为准复现臂结构。
- **用户动作门**:推送至公开不可变仓库(GitHub commit hash 或 OSF),论文引用哈希;**未完成公开归档前,任何语义 GPU 运行不得启动**(写入 tracker 为 R000 前置项)。
- 新提案冻结版在归档同时做 SHA+时间戳预注册。
