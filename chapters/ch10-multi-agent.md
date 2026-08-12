# 第 10 章：多 Agent 协作

## Core Idea
多 Agent 协作值得采用的唯一根本理由是**引入单个 Agent 在生成时无法获得的新信息**（执行反馈、视觉反馈、工具验证）；没有信息增量的协作（自我审查、同文本辩论）在等计算量下不优于单 Agent，只是更贵。

## Frameworks Introduced
- **上下文共享/独立 × 对等/管理者/去中心化 分类框架**: 两个核心设计维度决定多 Agent 系统架构——维度一"上下文是否共享"决定信息传递方式；维度二"协作拓扑"（对等协作 Peer Collaboration / 管理者 Orchestration / 去中心化 Decentralized）决定控制权与信息流的结构。
  - When to use: 设计任何多 Agent 系统时先定位自己在这 2×3 矩阵的哪一格。
  - How: 共享上下文=后任 Agent 继承前任完整 trajectory，切换 system prompt 和工具集即成新角色，信息零损耗但上下文易膨胀；独立上下文=模块化、可并发、故障隔离，但必须显式通信。
- **新信息判据（信息增量框架）**: 判断多 Agent 是否优于单 Agent 的核心判据只有一条——协作过程是否引入了单 Agent 生成时无法获得的新信息。
  - When to use: 评估任何"多加一个 Agent"的提案之前。
  - How: 审查者若只重读同一段文本→无新信息，无效甚至有害；若引入执行结果/渲染截图/外部工具验证→有信息增量，显著提升（RLEF、WebGen-Agent 把 Claude 3.5 Sonnet 网页生成从 26.4% 提到 51.9%）。
- **三种 Agent 间通信机制（对应 IPC 两大范式）**: 工具调用参数（下游 Agent 封装成工具，同步消息传递）、共享文件系统（Agent 世界的"共享内存"）、消息总线 Message Bus（异步消息传递，经中转站投递）。
  - When to use: 工具参数适合类型确定的结构化场景；共享文件系统适合产物大或需持久化；消息总线适合 Agent 多、需异步并行。
- **Loop 工程（Loop Engineering）**: 把"发现下一件事→执行→验证→记录进度"的循环从提示词中抽离出来，由验证器而非模型自己判定"是否可以停"；人的角色从写提示词变成设计循环。核心共识：**循环的瓶颈在验证器，不在模型**。
  - When to use: 解决过早终止（偷懒式假完成、过早放弃、假成功三形态）。
  - How: 具体框架 LoopX——LoopX 决策→Agent 执行→独立验证器证明→LoopX 提交；只有通过独立验证的结果才写入持久进度并消耗配额。不变量：**模型可以提出"完成"，但不能批准自己的"完成"**。
- **提议者-审核者范式（Proposer-Reviewer）**: Proposer 生成候选，审核者读取独立证据（测试执行、渲染截图、外部工具输出）给出可定位的修复条件，迭代至通过或耗尽预算。
  - When to use: 代码生成、PPT/前端生成、安全审查、内容审核。
  - How: 审核者必须接触 Proposer 生成时没有的证据；审核者不能修改测试、证据采集器或发布门槛，否则独立验证退化为自我批准。
- **移交包（handoff package）三段式**: 任务描述（做什么+验收标准）、已确认的事实与约束（用户偏好、前序决策）、结构化产物的引用（文件路径而非内容）。
  - When to use: 一切不共享上下文的 Agent 间交接。
- **A2A 协议三要素**: Agent Card（能力元数据"名片"，解决跨组织能力发现）、任务生命周期状态机（已提交/进行中/需要输入/已完成/失败）、不透明协作（只交换任务与 Artifact，不暴露提示词与轨迹）。
  - When to use: 跨组织、互不信任边界的协作；同一团队内部用消息总线即可。MCP 解决 Agent↔工具互操作，A2A 解决 Agent↔Agent 互操作。

## Key Concepts
- **共享上下文（继承式协作）**: 每个阶段是独立 Agent（自有 system prompt 与工具集），但继承前序 Agent 的完整轨迹；优势信息零损耗，挑战是上下文膨胀与角色惯性。
- **协作拓扑**: Agent 之间控制权和信息流动的结构，分对等、管理者、去中心化三种形态。
- **对等协作模式**: 2–3 个平等 Agent 多轮迭代互相反馈，核心价值是认知多样性；实现复杂度最低。
- **管理者模式**: 中心化 Manager Agent 负责规划、调度、跟踪、整合；把每个专门 Agent 建模为 Manager 可调用的工具，天然支持异构与扩展。
- **去中心化模式**: 无运行时中心控制者，Agent 自主决定与谁沟通（移交/请求反馈/报告问题）；微服务称 orchestration（编排）vs choreography（编舞）。
- **消息总线（Message Bus）**: "公共公告板"，Agent 发布/订阅消息，异步通信互不阻塞；并行协调的基础设施。
- **信封（envelope）**: 结构化消息格式——id、trace_id、sender、recipient、type（task_assigned/status_update/result/terminate）、payload、deadline、schema_version；保证路由、解析与协作链路可追溯。
- **轨迹持久化（trajectory persistence）**: 子 Agent 把轨迹实时序列化为 JSONL 写入文件系统，主 Agent 直接读取其全部执行过程——"相当于读另一个进程的内存"；因 token 成本高，多数场景应改用约定进度文件（progress.md）。
- **级联终止**: 取消沿创建关系向下传递（对应 Go context），杜绝孤儿 Agent；优雅终止（SIGTERM，安全点清理资源后 ack）为首选，强制终止（SIGKILL）为兜底。
- **乐观锁（Optimistic Locking）**: 文件版本号/时间戳，写入时校验读取时的版本，冲突则重读重做；防同一文件写入冲突，防不了跨文件语义冲突。
- **语义冲突**: 文件层面无冲突但逻辑上矛盾（A 重编图片编号、B 引用旧编号）；需更高层语义校验或工作副本隔离（Git worktree）。
- **拜占庭故障**: Agent 很少径直崩溃，而是继续给出看似可信的错误结论且不自声明；交叉验证、多数表决是经典对策。
- **涌现行为（Emergent Behavior）**: 系统整体表现出的、无法从个体规则直接预测的集体行为模式（AI 小镇情人节派对）。
- **理解债 / 认知投降**: Agent 交付越快，工程师对系统理解落后越远（理解债）；习惯代劳后放弃独立审查（认知投降）。Karpathy："你可以外包你的思考，但不能外包你的理解。"

## Mental Models
- 把多 Agent 系统看作操作系统：静态前缀=程序，轨迹=进程内存，LLM=CPU 内核，工具调用=系统调用，spawn_subagent=fork，cancel_subagent=kill，list_agents=ps，子 Agent 返回的结构化摘要=退出码与 wait()，共享文件系统/消息=共享内存/消息传递。私有状态+异步消息+可创建新成员，正是 1970 年代 Actor 模型的 LLM 版本。
- 用 IPC 两大范式当通信分类法：共享文件系统是"共享内存"，工具参数与消息总线是"消息传递"的同步/异步两形态；记住 Go 的告诫——"不要通过共享内存来通信，而要通过通信来共享内存"。
- 把虚拟文件系统目录树看作 Agent 的地址空间：四类区域就是权限各异的内存段（私有可写、多方共享、只读），相当一部分并发冲突与信息泄露源于把本应隔离的区域混置。
- 把"完成"当作待证明的命题而非模型的宣称：验证之前，"完成"只是一句宣称；循环里由验证器盖章。
- 把并行 Manager 当作赛马场主：启动多个子 Agent 并行探索，按进展动态加注或终止误入歧途者；结算点是"第一个**已验证**成功"，不是"第一个声称成功"。

## Anti-patterns
- **无新信息的自我审查/辩论**: GPT-4 无外部反馈自我纠正反而把对的改错（ICLR 2024）；辩论中多 Agent 处理完全相同的文本，串行传递只丢信息不造信息（数据处理不等式），等 token 预算下与单 Agent 持平——学术收益多来自多耗计算量。
- **让模型自己判定完成**: 过早终止三形态（偷懒式假完成、过早放弃、假成功）的共同根源；验证不可靠时，循环转得越快，劣质产出越快地标记为完成。
- **资源平均分配给所有 Agent**: Plan-and-Act 实证表明弱规划者是系统最关键瓶颈——Planner 分解错了，Executor 再强也建立在错误前提上；应把最强模型和最精提示词给 Manager。
- **单纯加步骤预算**: 标准 Agent 缺乏预算意识，300 步预算也倾向浅层搜索很快"饱和"；需要显式预算感知机制（前期广探索、后期深挖掘，如 BAVT 按剩余预算比例调探索/利用权重）。
- **用确定性规则代替模型决策**: 实验 10-3 明确反对用"字段数量超过阈值"的 Python 规则决定何时启动 Phone Agent——编排决策应交给模型。
- **无保护的 handoff 网络**: 对等移交可能成环（A→B→A 空转），必须有移交次数上限、visited_agents 循环检测，且预算/访问链由运行时保留，Agent 不能自行删除。

## Code Examples
提议者-审核者循环的最小不变量（审核者读独立证据，退回须给可定位修复条件）：

```python
candidate = proposer(task, constraints)
evidence = execute_or_render(candidate)      # tests, state, screenshot, facts
review = independent_reviewer(candidate, evidence)
while review.veto and budget_remaining:
    candidate = proposer.repair(candidate, review.findings)
    evidence = execute_or_render(candidate)
    review = independent_reviewer(candidate, evidence)
if review.pass:
    publish(candidate, evidence, review)
else:
    escalate_or_reject(review)
```

- **What it demonstrates**: 审查的价值在于引入生成时不存在的新信息（执行/渲染结果），且审核者与证据采集必须独立于提议者。

去中心化 handoff 最小协议：

```python
handoff = { task_id, sender, recipient, goal, constraints,
            accepted_facts, artifact_refs, remaining_budget, visited_agents }
if recipient in handoff.visited_agents: reject("cycle")
elif handoff.remaining_budget <= 0:     stop_and_escalate(handoff)
else:
    append(recipient, handoff.visited_agents)
    run_local_agent(handoff)
```

- **What it demonstrates**: 把"上下文隔离"变成可检查的接口——只传任务包与产物引用，循环检测与预算由运行时强制。

## Reference Tables

协作分类框架（2×3 矩阵，书中按维度展开；独立上下文一行是本书重点）：

| 上下文 \ 拓扑 | 对等协作 | 管理者模式 | 去中心化 |
|---|---|---|---|
| **共享**（继承轨迹） | 多阶段角色转换（transfer_to_agent 换 prompt/工具，或 Skill 按需加载） | 共享轨迹下的集中调度 | 书中未展开（共享上下文天然倾向集中） |
| **独立**（显式通信） | 提议者-审核者、辩论、头脑风暴、专家小组（2–3 个 Agent 迭代） | 顺序/并行协调：翻译 Agent、灵台、实验 10-3/10-4 | MetaGPT（消息池+订阅，控制流仍是固定流水线）、AutoGen 群聊（共享记录+中心调度混合）、OpenAI Swarm（handoff，真去中心化） |

表 10-2 信息增量对比（多 Agent 是否优于单 Agent 的判据）：

| 协作模式 | 引入新信息 | 效果 |
|---|---|---|
| 同一模型自我审查 | 否 | 通常无效甚至有害 |
| 不同 Agent 辩论同一段文本 | 否 | 等计算量下与单 Agent 持平 |
| 审核者用测试执行结果审代码 | 是（执行反馈） | 显著提升 |
| 审核者看渲染截图审前端/PPT | 是（视觉反馈） | 显著提升 |
| 审核者用外部工具验证事实 | 是（工具反馈） | 显著提升 |

表 10-4 Agent 虚拟文件系统四类区域：

| 区域 | 可见性 | 生命周期 | 读写 | 并发控制 |
|---|---|---|---|---|
| Agent 专属工作区 Scratchpad | 仅该 Agent | 随实例销毁 | 读写 | 不需要（私有） |
| 多 Agent 共享空间 | 所有协作 Agent + 用户 | 随任务持续，需持久化 | 读写 | 需要（乐观锁/worktree） |
| 外部挂载资源（/mnt/gdrive 等） | 视外部授权 | 由外部源决定 | 多为只读，写需谨慎 | 由外部源负责 |
| 系统内置资源（/skills 等） | 所有 Agent | 跨会话稳定 | 只读 | 不需要 |

角色转换载体对比：transfer_to_agent 替换 system prompt 与工具集，约束强（越界工具 schema 层不可见）但前缀缓存失效；Skill 保持静态前缀、按需把 SKILL.md 追加到轨迹，缓存可复用但约束弱（硬权限仍需 harness 把关）。角色差异主要是知识/流程/风格时用 Skill；涉及权限、工具隔离、合规边界时用独立 Agent 并在 harness 层强制。

## Worked Example
**书籍翻译 Agent（实验 10-2，管理者模式顺序协调）**。单 Agent 翻译技术书会因术语表+已译章节+当前段落累积而撑爆上下文，且在超长上下文中"迷失"——第八章用了与第二章不一致的译法。解法是按职责拆分，全部经共享文件系统交接：

1. **Glossary Agent**：读全书，识别重复术语，查专业词典，生成结构化术语对照表（JSON/CSV：英文术语、中文译法、词性、语境），写入共享文件系统后即销毁释放资源。
2. **Translation Agent**（可多实例并行）：每个实例只接收当前章节+术语表+翻译指南，在独立上下文中工作；对照表内术语严格用规定译法，新术语推断翻译并标记待审查；译文写入 `chapterN_zh.md`。
3. **Proofreading Agent**：读全部译文+术语表，只做一致性检查（术语统一、前后一致、流畅性），审校报告写回文件系统。
4. **Manager Agent**：上下文只保存任务描述、执行计划、各 Agent 调用记录与进度状态、文件索引——**不装任何完整译文**；根据审校报告把特定章节发回 Translation Agent 修订。

关键收益是上下文隔离：每个 Agent 在精简专注的上下文中工作，Manager 上下文始终可管理，出错率与 token 消耗同时下降。

**电话+电脑双 Agent（实验 10-3，自主编排的对等协作）**：用户只给一个网站 URL，Computer Agent 操作浏览器并兼任编排者，Phone Agent（ASR+LLM+TTS）负责向用户电话收集缺失字段。自主模式下由 Computer Agent 自主决定是否调用 `initiate_phone_call_agent(purpose, required_info)`；两者经 WebSocket 点对点交换结构化消息（`info_collected`/`fill_error`/`format_invalid`/`task_completed`），两个独立 ReAct 循环真正并行——Phone 不等网页填完就问下一项，Computer 边收边填；异常时取消对端、关闭浏览器与音频轨道，提交表单须用户显式授权。

## Key Takeaways
1. 上多 Agent 前先问新信息判据：没有信息增量的协作只是更贵的单 Agent；收益还必须覆盖数倍乃至一个数量级的额外 token 成本，否则调校得当的单 Agent 更划算。
2. 把最强模型和最好的提示词给 Manager/Planner——规划质量是系统能力上限，Executor 可以简单。
3. 验证器是循环的瓶颈：模型可以提出"完成"，绝不能批准自己的"完成"；审核者必须读独立证据且无权修改测试与发布门槛。
4. 协作接口设计三件套：移交包=任务描述+已确认事实+产物引用（传路径不传内容）；消息带统一信封（trace_id、deadline、类型）；状态机词汇统一（执行中/需要输入/已完成/失败）。
5. 容错闭环：共享空间用乐观锁/worktree 防并发与语义冲突；交叉验证（不看前序思考过程、只对原始证据与结论）打断错误级联；预算上限+级联取消防循环失控，自主性强的 Agent 用独立 API key。
6. 状态获取优先用轻量进度文件（progress.md）而非轨迹持久化；progress.md 最后修改时间超 N 分钟无变化即可判卡住、触发超时兜底。
7. 警惕人的失败模式：理解债与认知投降——管理 Agent 像管理技术员工，不能越俎代庖也不能放手不管。

## Connects To
- **Ch 1**: trajectory 的定义是共享上下文"继承"的对象；工作流到自主 Agent 的编排光谱是协作拓扑的前身。
- **Ch 4**: spawn_subagent/cancel_subagent/list_agents 工具原语、"子 Agent 返回结构化摘要而非全量轨迹"、/workspace/shared 卷挂载、事件驱动与中断机制，均是本章数据平面/控制平面的直接来源；MCP（Agent↔工具）与 A2A（Agent↔Agent）对照。
- **Ch 5**: 提议者-审核者范式在 PPT 生成、视频编辑、日志可视化三个实验中的实战原型。
- **Ch 6**: 过早终止问题的提出；评估提供"验证器"的信号来源。
- **Ch 8**: 持续进化——Agentopia 把模拟社会经验变成可再生的训练信号（拒绝采样微调），正是经验学习思路的延伸。
- **Ch 9**: Computer Use 与语音 Agent 技术是实验 10-3（电话+电脑）的前置。
