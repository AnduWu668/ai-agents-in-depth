# 第 1 章：AI Agent 入门

## Core Idea
Agent = LLM + 上下文 + 工具（大脑 + 眼睛 + 手脚）；模型固定时，提升任务表现最主要的工程杠杆是重新定义观察空间与动作空间——即扩展上下文和工具，而生产可靠性来自模型之外的 Harness（约束、验证、纠正）。

## Frameworks Introduced
- **Agent = LLM + 上下文 + 工具**: 现代 Agent 的最小工程公式，加号表示工程组件的组合；Environment 不在公式内，Agent 与 Environment 是闭环交互的两方
  - When to use: 分析任何 Agent 系统时的第一性拆解——能力问题先归因到大脑（决策）、眼睛（观察）还是手脚（行动）
  - How: LLM 是决策内核（预训练知识 + 后训练策略）；上下文是环境在 Agent 内部的信息表示（≠环境本身）；工具是感知/改变世界的接口（工具背后的文件系统、数据库仍属环境）
- **Model-Harness 结构**: Agent 边界内，Model 负责策略决策，Harness 是环绕模型的运行与治理层
  - When to use: 从"能跑的 Demo"走向"可靠产品"时，定位工程投入该放在哪一层
  - How: Agent = Model + Harness；Harness = 上下文管理 + 工具接口 + 约束 + 验证 + 纠正；Harness 中介 Model 与 Environment 但不包含环境本身（即使仿真环境与 Agent 同进程部署，它仍是 Environment）
- **ReAct 循环（Reasoning + Acting）**: 思考 → 行动 → 观察 的迭代循环（名字只有两词，实际含三个环节）
  - When to use: 需要动态决策、步骤数不可预测的开放式任务
  - How: 每次调用 LLM 时上下文 = 静态前缀（系统提示词 + 工具定义）+ 轨迹（用户消息 + 模型回复 + 工具结果）；模型返回无工具调用的响应时输出最终答案
- **上下文五组件模型**: 系统提示词、工具定义、用户消息、模型回复（reasoning + content + tool_calls）、工具执行结果
  - When to use: 调试 Agent 行为异常时逐组件消融定位
  - How: 前两项是静态前缀，后三项是随交互增长的动态消息历史；用消融实验验证每个组件的必要性
- **五类工具分类**: 感知工具、执行工具、协作工具、事件触发工具、用户沟通工具
  - When to use: 规划 Agent 能力边界时检查工具覆盖面
  - How: 按 Agent 与外界互动的方向划分；事件触发工具不是 Agent 主动调用，而是环境驱动 Agent 开始执行任务的观察通道
- **工作流 vs 自主 Agent**: 预定义代码路径的确定性编排 vs 根据环境反馈实时决定执行路径
  - When to use: 工作流用于可清晰分解为固定子任务、有严格合规要求的场景；自主 Agent 用于开放式问题
  - How: 升级顺序——先优化单次调用的提示词与上下文，固定子任务用工作流，必须动态决策才用自主 Agent；实践中混合使用（关键流程工作流、灵活部分自主）
- **分层护栏（Guardrails）**: 输入侧、执行侧、输出侧三层防线
  - When to use: 任何生产 Agent，从第一行代码起而非上线前补丁
  - How: 输入侧（相关性分类器、安全分类器、内容审核、基于规则的保护）→ 执行侧（工具风险评级：按可逆性/权限等级/财务影响标低/中/高）→ 输出侧（PII 过滤器、输出验证）；单个护栏不够，组合使用

## Key Concepts
- **Harness**: Agent 边界内、模型之外的运行与治理层——上下文管理、工具接口、约束、验证、纠正；原义马具，把模型的力量引导到正确方向
- **轨迹（trajectory）**: Agent 执行任务时不断积累的消息历史（用户消息、模型回复、工具执行结果）；上下文 = 静态前缀 + 轨迹
- **观察空间与动作空间**: 模型与世界的接口边界；没进入上下文的信息对模型如同不存在，未被动作接口允许的操作只能停留在文字建议
- **工具调用（Tool Calling / Function Calling）**: 模型以结构化方式调用外部工具的能力；四步：声明工具 → 模型决策（要不要调、调哪个、传什么参数）→ 执行并回传结果 → 模型决定下一步
- **模型即 Agent（Model as Agent）**: 模型通过后训练将"何时调用、调哪个、传什么参数"的决策策略内化为原生能力；工具的真实执行仍在模型之外的基础设施
- **内部思考**: Agent 在实际行动前的规划与推演，不改变外部环境但显著提升行动质量；基于预训练沉淀的逻辑规则，而非随机探索
- **三条学习路径**: 上下文适应（任务内、快、不持久）、外部产物（artifact）更新（跨任务、可审计可修订）、参数更新（内化高维能力、部署成本高）——不同时间尺度上的协同机制
- **ACI（Agent-Computer Interface）**: 从 Agent 视角而非程序员视角设计工具接口
- **防呆（Poka-yoke）**: 用设计让错误无法发生（SIM 卡缺角、微波炉门未关不加热），源自丰田生产体系
- **熔断器（Circuit Breaker）**: 错误连续发生时自动"断电"停止重试，防止整个系统崩溃
- **静态前缀**: 系统提示词 + 工具定义，对话中保持不变、每次 LLM 调用自动拼接在轨迹前

## Mental Models
- 把 LLM 当大脑、上下文当眼睛、工具当手脚——缺任何一个，Agent 能力就严重退化
- 把 Harness 当马具：不是限制马的奔跑能力，而是把强大但不可预测的模型力量引导成可靠的任务执行
- 把上下文当 Agent 的视野：Agent 只能基于它看到的信息做决策——看不到工具定义就没有行动能力，看不到工具结果就陷入无限循环
- 把护栏当分层防御：单个护栏总会漏，多个专门护栏组合才能构建有韧性的系统

## Anti-patterns
- **一上来就引入复杂框架或自主 Agent**: 每多一层抽象都是以后调试时新的盲区；Agent 系统用延迟和成本换任务性能，单次 LLM 调用能解决的不要上 Agent
- **通用工具包办高风险操作**: 支付、删除数据、发邮件、生产部署等用通用代码执行实现，出错和攻击面失控——应封装为参数明确、权限受限、全程可审计的专用工具，必要时加预览和人工确认
- **安全检查依赖模型自由文本**: 攻击者可通过提示注入操纵模型输出；验证只看结构化数据（如工具返回的 JSON 字段）
- **护栏只测拦截率**: 忽略误拒绝会让合法但形式敏感的任务（如授权安全测试）被一并拒绝；评估必须同时测"明确允许的请求能否正常完成"
- **自主 Agent 不设停止条件**: 缺少任务完成、最大迭代次数、不可恢复错误等退出条件，Agent 易陷入死循环或过度执行

## Code Examples
最小 ReAct 运行骨架（Python 风格伪代码，说明机制如何运行，不对应具体 SDK）：

```python
trajectory = [user_request]
repeat:
    context = stable_prefix + trajectory
    decision = Model(context)
    trajectory.append(decision)
    if decision has no tool call:
        return decision.answer
    for call in decision.tool_calls:  # independent calls may run in parallel
        validated_call = Harness.validate(call)
        observation = Environment.execute(validated_call)
        trajectory.append(observation)
```

生产形态控制骨架（加入约束、验证、纠正）：

```python
decision = Model(Harness.build_context(state, trajectory))
allowed_action = Harness.constrain(decision)
observation = Environment.apply(allowed_action)
evidence = Harness.verify(allowed_action, observation)
if evidence passes:
    trajectory.append(observation)
else:
    trajectory.append(Harness.correct(evidence))
```

- **What it demonstrates**: Model 只负责决定下一步；Harness 负责组装上下文、校验并执行工具、验证与纠正；Environment 负责真实状态变化——两段骨架标出生产 Agent 中控制权与状态的归属。

## Reference Tables
Harness 五功能与核心设计原则：

| 功能 | 一句话职责 | 核心原则 | 实际例子 |
|------|-----------|---------|---------|
| Context（上下文） | 为模型提供感知信息 | 信息充分性：每个决策点都基于足够信息判断 | 系统提示词、知识库、Agent 状态栏、Sidecar 旁路查询 |
| Tools（工具接口） | 为模型提供观察与行动手段 | 接口清晰：命名直观、参数有例子、边界有说明 | MCP 工具、代码解释器、搜索工具 |
| Constrain（约束） | 设定行为边界 | 故障安全默认值：所有能力默认关闭、必须显式开放 | Claude Code 每个工具默认需用户授权 |
| Verify（验证） | 自动判断操作结果的对错 | 输入隔离：安全检查只看结构化数据，不看模型自由文本 | Linter、类型系统、工具调用结果校验 |
| Correct（纠正） | 发现问题时自动修正或回退 | 确认无法恢复之前不暴露中间态 | 静默重试、接续生成、熔断回退人工 |

工程范式演进（层层包含，非替代关系）：提示工程 ⊂ 上下文工程 ⊂ Harness 工程 ⊂ Loop 工程；Graph 工程（2026 年 7 月提出）是更高层的显式执行图编排视角。

## Worked Example
**多币种收入汇总任务（ReAct 轨迹实战）**：用户要求"根据季度收入 Q1 2.5M 美元、Q2 2.1M 欧元、Q3 1.8M 英镑、Q4 380M 日元，计算年度总收入和季度平均收入"。

- 第 1 轮：模型 reasoning"需要将所有货币转换为 USD"，并行发起 3 个 `convert_currency` 调用（EUR/GBP/JPY → USD）；框架执行后把 3 条结果追加进轨迹
- 第 2 轮：模型看到含转换结果的完整轨迹，调用 `code_interpreter` 执行汇总代码；结果（Total: $9,602,895.73, Average: $2,400,723.93）再次追加
- 第 3 轮：模型确认计算完成，生成无工具调用的最终回复，循环退出

全程仅 3 次迭代、4 次工具调用。关键机制：每次 LLM 调用都看到静态前缀 + 完整轨迹，因此始终知道自己处于任务哪个阶段、之前尝试过什么——轨迹既是执行记录，也是可解释、可调试、可沉淀进知识库或用于强化学习的核心资产。

**消融实验（实验 1-1）的对照读法**：同一任务下，去掉工具定义 → Agent 完全丧失行动能力；缺少工具执行结果 → 反复调用同一工具、陷入无限循环；剥离 reasoning → 前后决策互相矛盾；去掉历史消息 → 失忆并重复已完成步骤。结论：缺失任何一个上下文组件，决策能力都会严重退化。

## Key Takeaways
1. 模型固定时先改接口再换模型：把任务所需数据纳入上下文、把所需操作封装成工具——许多看似"需要更聪明模型"的问题其实只是接口问题
2. 上下文 = 静态前缀 + 轨迹；Agent 只能基于它看到的信息决策，调试行为异常时按五组件逐一消融
3. 工具设计核心原则：通用基础能力用于组合与探索，专用工具用于约束高风险和强业务规则操作；代码执行必须沙盒隔离（默认断网、限定路径、限制 CPU/内存/输出上限）
4. 模型越强大，Harness 越关键——RL 内化的是工具调用的决策策略，不是工具执行机制；模型此刻的能力边界，就是 Harness 此刻的价值所在
5. 编排升级顺序：单次 LLM 调用 → 工作流 → 自主 Agent；自主 Agent 必须设停止条件，在沙盒中充分测试，关键决策点加人工检查
6. 模型选型不看排行榜、在自己的任务上评估；多步决策必须选支持 reasoning 的模型；输出 token 速度直接决定端到端延迟（20 轮推理每轮慢 2 秒 = 多等 40 秒）
7. 安全是架构问题而非上线补丁：能力默认关闭、验证只看结构化数据、纠正先静默重试；护栏分层部署并同时评估误拒绝

## Connects To
- **Ch 2（上下文工程）**: 本章五组件与静态前缀/轨迹结构的完整展开；工具定义动态加载、上下文压缩
- **Ch 4（工具设计）**: 五类工具分类体系、MCP 标准、权限控制与异步架构
- **Ch 5（代码生成）**: Harness 工程在 Coding Agent 中的完整实践（测试驱动、代码化规则）
- **Ch 6（评估）**: "在自己的任务上评估模型"的方法论与系统级验证
- **Ch 7（后训练）**: SFT/RL 如何把 Harness 积累的反馈信号写入模型参数；Agent 的 RL 学术渊源
- **Ch 10（多 Agent 协作）**: Loop 工程与多 Agent 间的约束与纠正
- **The Bitter Lesson（Rich Sutton）**: 本书立场"方向认同、节奏务实"——模型会持续内化 Harness，但节奏远比直觉慢
- **Anthropic《Building Effective Agents》**: 保持简单、保持透明、设计好 ACI 三原则的出处
- **MCP（Model Context Protocol）**: 工具接入标准化的外部协议
