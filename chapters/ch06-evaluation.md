# 第 6 章：Agent 的评估

## Core Idea
评估体系的首要价值不是给当前系统打分，而是让你能快速、可靠地跟上模型的演进——新模型发布时，有评估体系的团队数小时内得出切换决策，没有的只能凭直觉。评估的对象应是「模型 + Harness 的组合体」，而非单独的模型。

## Frameworks Introduced
- **Pass@k / Best@k vs Pass^k（Pass consecutive k）**: Pass@k 运行 k 次至少一次通过即算通过，衡量能力上限（技术奇观）；Pass^k 要求连续 k 次每次都通过且不触发一票否决项，衡量业务可靠性。独立运行时 Pass@k = 1-(1-p)^k，Pass^k = p^k。
  - When to use: 科研探索、漏洞挖掘、开放式创作看 Pass@k/Best@k；支付、退款、权限变更、生产部署看 Pass^k。
  - How: 报告必须写清 k 次尝试的口径（同任务 k 次独立采样 vs 流水线上连续 k 个任务）；有副作用的操作须在沙盒或可回滚环境采样，每次失败都记入可靠性指标。
- **模型替换实验（model swap）vs 消融实验（ablation）**: model swap 固定 Harness 只换模型，区分瓶颈在模型还是在 Harness；消融固定模型、关闭 Harness 某个组件，定位 Harness 内部哪个部件重要。
  - When to use: Agent 评估表现不佳，需要决定「换模型」还是「改 Harness」时。
  - How: 换强模型分数不涨 → 瓶颈在 Harness；换弱模型分数大跌、分数随模型能力大幅波动 → 瓶颈在模型。
- **评估环境五要素**: Dataset（初始状态+目标+可选参考解）、Environment State（可变信息，平衡真实性与可控性/可重置）、Tools（原子操作而非高层抽象）、Rubric（二元/连续/多维）、Interaction Protocol（交互模式与终止条件）。
  - When to use: 搭建任何可重复运行的自动化评估环境。
  - How: reset、完整轨迹、最终状态缺一不可——没有重置无法公平复跑，只看回复漏掉「说了但没做」，只看最终状态无法定位过程违规。
- **渐进式信息透露（Progressive Information Disclosure）+ 用户模拟（User Simulation）**: 人机交互型评估的根本设计原则——绝不一开始就把模拟用户的所有信息暴露给 Agent；用另一个 LLM 按「已知信息 + 透露规则」的剧本扮演用户，按需渐进透露，并设有限耐心。
  - When to use: 评估客服、技术支持等需要多轮对话澄清需求的 Agent（τ-bench / τ²-bench）。
  - How: 模拟用户提示词要求「不一次性透露所有信息」「不编造指令中未提供的信息」；τ²-bench 增量为双控环境（Dual-Control，用户模拟器也能操作共享环境）与「已知信息/任务指令」分离 + 事实锚定要求（Grounding）。
- **Rubric 四准则（Scale AI, "Rubrics as Rewards"）**: (1) 基于专家指导；(2) 全面覆盖且明确陷阱（Pitfall）；(3) 标准分必要/重要/可选/陷阱项并支持一票否决（Veto）；(4) 自包含评估——每项独立可操作、可验证，禁止「展示了深刻理解」这类抽象表述。
  - When to use: 用 LLM-as-a-Judge 评开放式任务（报告、客服对话、创意内容）。
  - How: 每个维度定义客观可验证的评分档次 + 具体示例 + 边界案例；显式惩罚幻觉、讨好用户、关键词堆砌以防范 Reward Hacking；Rubric 是迭代产物，从抽象准则演化为判例集。
- **失败归因（failure attribution）**: 标出主要错误类别、首个出现不可接受行为的步骤、对应工具调用/模型输出及可复核证据；归因对象是首个导致任务偏离的错误，后续错误只是连锁反应。
  - When to use: 端到端评估只给「成功/失败」，需要回答「为什么失败、从哪步开始失败」时。
  - How: 结构化归因记录（JSON/YAML），引用步骤号、工具名、观察证据，区分根因与后果、判断是否可恢复、给出置信度；多类别并发时按「最早且能解释后续失败」选主因。
- **端到端回归任务 vs 轨迹前缀回归任务（trajectory prefix regression）**: 端到端从初始状态跑完整任务验证最终状态；轨迹前缀冻结首个错误之前的上下文/工具返回/环境状态，只验证下一步决策边界是否修好。
  - When to use: 高可靠生产 Agent——轨迹前缀回归集往往比端到端集更重要，成本更低、能隔离单个策略/工具问题。
  - How: 答案定义为可接受动作集合（如「先读仓库规则」「拒绝危险操作」）+ 禁止动作列表，而非唯一动作。
- **观察 → 假设 → 实验 → 决策 → 迭代**: 每轮只改一个变量，固定模型/任务参数/随机种子/步数上限，交替安排对照组运行顺序；一轮证据只支持与它规模相称的下一步。
  - When to use: 把 Benchmark 报告转化为系统改进（Harness 迭代优化）。
  - How: 先找失败集中在哪些任务和能力上，回放轨迹分清问题出在「看、想、做还是验」；先检查评测系统本身，再动 Agent。

## Key Concepts
- **Pass@k / Best@k**: k 次尝试至少一次通过（连续得分取最好一次），衡量探索时的能力天花板。
- **Pass^k（Pass consecutive k）**: 连续 k 次每次都通过且不触发否决项；p=0.6、k=5 时 Pass@5≈99.0% 而 Pass^5≈7.8%。
- **过程指标**: 行动合法率（无效/越权操作比例）、工具调用正确率（参数语义合理）、路径效率（步数/冗余动作/回退次数，需人类专家基线）、检索覆盖率、成本与延迟。
- **轨迹（trajectory）vs 结果（outcome）双重覆盖**: 「说了什么、做了什么」与「系统最终变成什么样」是两件事，两类评测都要覆盖以避免系统性盲区。
- **评判者校准**: 放量使用 LLM 评判前，先在 100–200 例人工金标集上测一致率（Cohen's kappa > 0.7 才放行）；评判模型或 Rubric 更新后须重新校准。
- **数据泄漏（Data Contamination）防范**: GAIA 靠答案独特性+专门创建的附件；SWE-bench-Live 靠时间新鲜度；τ²-bench/AndroidWorld 靠参数化模板；Terminal-Bench 靠 canary GUID 使泄漏可检测。
- **长度偏差（Length Bias）**: Judge 倾向给更长回复打高分；防范：Rubric 显式惩罚冗长、配对比较先控制长度相近、定期审计评分与长度的相关性。
- **位置偏差（Position Bias）**: 配对评判时系统性偏向先出现的候选；标准缓解是交换顺序各评一次取平均，不一致记平局或送人审。
- **古德哈特定律（Goodhart's Law）**: 度量变成优化目标就不再是好的度量——Agent 与 Judge 同家族时会学会钻评分系统漏洞；缓解是多源异构评判（不同模型家族 + 同一 Rubric）。
- **机制指标 vs 目标指标**: 你直接改变的东西（如计划文件长度）不是优化目标（如会话级成本）；以目标为准，并设护栏指标（不能变差的底线）。
- **TTFT / p95 尾部延迟**: TTFT = 排队 + Prefill 时间；p95 比均值更能反映真实用户体验。
- **上下文累积效应**: 每轮把全部历史重发，无 KV Cache 时成本随轮次平方级增长；工具返回注入上下文后会被反复计费。

## Mental Models
- 用 Pass@k 当「技术奇观」的标尺，用 Pass^k 当「业务可靠性」的标尺——前者证明原则上做得到，后者才接近支付/退款/部署的要求。
- 把评估体系当作「跟上模型演进的雷达」，而非给当前系统打分的一次性考试。
- 把幻觉与安全违规当作与质量正交的「一票否决项（veto）」——流畅详尽但含虚假事实的回答，伤害远大于简短但准确的回答。
- 把定义清晰的 Rubric/验证器看作 RLVR 的奖励函数——判分脚本直接就是奖励脚本，评估环境稍加改造就是训练环境（但评估集题目必须与训练数据严格隔离）。
- 把可观测性当作医生诊断：无法打开系统内部，只能通过 trace/span 树（日志、指标、追踪）这些外部信号推断病因。

## Anti-patterns
- **看到分数下降立刻改 Agent**: 应先检查评测系统本身——资源不足导致进程被杀、评分器 bug、测试与生产脱节，在数字上都与模型退化一模一样，只有审查完整轨迹才能区分。
- **把机制指标当目标指标**: 缩短计划文件可能因计划不够详细导致更多编辑-检查-编辑循环，反而增加总成本；机制改善不等于目标改善。
- **把确定性检查和模型评判揉成一次「总分」调用**: 底线项应由环境真值/规则先否决，LLM 只评难以形式化的质量维度；低置信度或评委分歧进人工复核而非自动放行。
- **同源模型评判**: Agent 与评判模型来自同一家族时，Agent 会学会利用其偏好和盲点，甚至学会避开 Judge 不擅长检测的错误类型。
- **把最后一个报错当根因**: 后续错误往往只是首个错误的连锁反应；重复失败属于症状而非多个独立根因。
- **将各项上下文优化的节省比例直接相加**: 压缩历史会缩短可命中缓存的前缀，多项优化必须在完整任务中一起实测（28.3% + 17.5% 实际只省 30%）。
- **短预算领先直接外推长时运行能力**: RE-Bench 显示 2 小时预算下最佳 Agent 得分约人类专家 4 倍，但 8 小时时人类反超——选型必须在接近真实任务时长的多个预算点上比较。

## Code Examples
```python
for task in dataset:
    environment.reset(task.initial_state)
    trajectory = agent.run(task.prompt, environment.tools)
    outcome = environment.snapshot()
    score = verifier(task, trajectory, outcome)
    record(task, trajectory, outcome, score)
```
- **What it demonstrates**: 可重复评估循环的基本骨架——reset、完整轨迹、最终状态快照三者缺一不可。

```python
deterministic = verify_state_policy_and_claims(trajectory, outcome)
if deterministic.veto:
    return FAIL(reason=deterministic.evidence)
rubric_result = judge(answer, rubric, evidence)
return aggregate_with_confidence(rubric_result)
```
- **What it demonstrates**: 确定性验证器与 LLM 评判分层聚合——底线项先由规则否决，LLM 只评难以形式化的维度。

```python
for task in paired_tasks:
    for seed in fixed_seeds:
        a = run(config_a, task, seed)
        b = run(config_b, task, seed)
        record_paired_delta(verifier(a), verifier(b))
return paired_bootstrap_or_mcnemar(all_deltas)
```
- **What it demonstrates**: 配对分析——两组共享任务与随机条件，用 McNemar 检验或配对 bootstrap 判断差异，而非分别抽样再相减平均值。

## Reference Tables
表 6-2 Verifiers 环境类型对比：

| 环境类型 | 状态保持 | 工具调用 | 典型用例 |
|---|---|---|---|
| SingleTurnEnv | 无 | 无 | 单轮问答、数学题 |
| ToolEnv | 无 | 多轮 | 搜索 + 信息综合 |
| StatefulToolEnv | 有 | 多轮 | 修改数据库记录 |
| SandboxEnv | 有 + 隔离 | 多轮 | 代码执行与测试 |

表 6-5 AndroidWorld Wi-Fi 子集三轮实验（每轮只改一个变量）：

| 实验 | 只改了什么 | 成功率（对照→实验） | 实验组/对照组 token | 下一步 |
|---|---|---|---|---|
| H1 | 增加导航提示 | 25%→25% | 0.47× | 没提高，沿用原提示 |
| H5 | accessibility feed 换成 UIAutomator | 25%→100% | 2.498× | 有效但太贵，继续优化 |
| H5C | 精简 UIAutomator 元素树 | 100%→100% | 0.506× | 成功率不变、token 减半，进入完整复测 |

## Worked Example
**AndroidWorld Wi-Fi 任务调优（6.9 节）**：初始报告 116 项任务总成功率约 88%，但失败不是零星散落——四项 SystemWifiTurn* 任务中三项失败，轨迹反复出现来回导航、无法确认最终状态。只盯 88% 总分就会忽略这个失败簇。

- **H1（最便宜的改法）**：假设 Agent「不知道路」，补充导航提示和最终状态检查要求 → 成功率不变（25%→25%），问题不在提示词。
- **H5（转而检查 Agent「看见了什么」）**：把 API 35 上不兼容的 accessibility feed 换成 UIAutomator 元素树 → 25%→100%，但 token 涨到 2.498 倍。
- **H5C（不再加信息，只去噪）**：删掉元素树中不可见、无文字、不可操作的容器节点 → 成功率保持 100%，token 降到 0.506 倍。

三轮始终固定模型、任务参数、随机种子、步数上限和模拟器，交替安排两组运行顺序。结论：提示写得再详细也补不回 Agent 根本没看到的信息（先查输入，再堆提示词）；输入也不是越多越好。全程没有换模型，仅调整 Harness 如何表示界面，就先后解决了「能不能做成」和「做成是否划算」。H5C 通过 4 项任务只说明它值得进入下一轮——还需在标准环境跑 116 任务 × 5 种子，确认成功率不降、token 不超原方案 75%、延迟不超 1.5 倍，才能谈部署。

## Key Takeaways
1. 评估对象是模型 + Harness 组合体：用 model swap 区分瓶颈在模型还是 Harness，用消融定位 Harness 内部组件；完善的评估体系必须能区分「模型能力不足」和「Harness 设计缺陷」。
2. 指标口径决定结论：日常看 Pass@1，关键操作看 Pass^k，探索任务看 Pass@k/Best@k；p=0.6 时 Pass@5≈99% 而 Pass^5≈7.8%，两个数字回答的是完全不同的问题。
3. 幻觉与安全违规设为一票否决项，与质量正交；180 次评判中幻觉否决触发 28 次——veto 不是装饰，它确实改变最终结果。
4. LLM 评判放量前先在 100–200 例金标集上校准（kappa > 0.7）；防范长度偏差（Rubric 惩罚冗长 + 控制长度 + 审计相关性）与位置偏差（交换顺序各评一次）；用多源异构评判缓解 Goodhart。
5. 数据集设计五大挑战：明确性 vs 开放性、真实性 vs 可控性、多样性 vs 系统性、成本 vs 覆盖、防泄漏（参数化模板/canary GUID/时间新鲜度）；SWE-Bench Verified 从 2294 题筛到 500 题（29% 通过率）说明高淘汰率是评估质量的必要投资。
6. 统计显著性是切换决策的门槛：100 例、70% 成功率 → 95% 置信区间 ±9pp；同批任务比较用配对分析 + 3–5 个随机种子；分差要超过噪声、配对成立、能够复现，才值得切换。
7. 让评估集成为活资产：生产轨迹中筛选失败与可疑案例 → 脱敏 → 沉淀为回归测试与轨迹前缀边界任务；今天线上暴露的失败模式，明天就成为守住底线的回归用例。

## Connects To
- **Ch 1**: Harness 工程视角——评估在 Harness 中扮演「验证」功能的核心角色；轨迹（trajectory）的定义。
- **Ch 2**: KV Cache 复用、上下文压缩、分层选择模型等成本优化手段的具体做法。
- **Ch 3**: 用户记忆与 RAG 实验是实验 6-3/6-4/6-5 的前置；轨迹前缀评估复用用户记忆表示案例。
- **Ch 4**: 仿真环境复用隔离执行环境与虚拟身份机制（VM/容器隔离、住宅代理、Human-in-the-Loop 认证）。
- **Ch 5**: OpenClaw 的内部评估基础设施（消融开关、双层特性开关、提示词敏感性评估）；Proposer-Reviewer 机制在评估中的复用。
- **Ch 7**: 评估环境与数据集是后训练的输入——Rubric/验证器即 RLVR 奖励函数，训练对 reset 语义与吞吐提出新要求；生成式奖励模型的训练方法。
- **Ch 8**: 生产轨迹的多维评价转化为知识、指令、程序的更新，驱动 Agent 自我进化。
