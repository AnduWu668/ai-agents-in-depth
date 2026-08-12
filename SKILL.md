---
name: ai-agents-in-depth
description: "Knowledge base from 《深入理解 AI Agent：设计原理与工程实践》 by 李博杰 (Bojie Li). Use when applying the author's frameworks for Agent architecture, context engineering, tools/MCP, coding agents, evaluation, post-training (SFT/RL), continuous evolution, multimodal/voice agents, or multi-agent systems — or when studying the book or referencing its concepts."
---

<!-- argument-hint: [topic, framework name, or chapter number] -->

# 深入理解 AI Agent：设计原理与工程实践
**Author**: 李博杰（Bojie Li，Pine AI 首席科学家） | **Pages**: ~307 | **Chapters**: 10 | **Generated**: 2026-08-12

## How to Use This Skill

- **Without arguments** — load core frameworks for reference
- **With a topic** — ask about `上下文压缩`、`Pass^k`、`RLVP` or another indexed topic; I find and read the relevant chapter
- **With chapter** — ask for `ch05`; I load that specific chapter
- **Browse** — ask "what chapters do you have?" to see the full index

When you ask about a topic not covered in Core Frameworks below, I will read
the relevant chapter file before answering. 配套代码仓库：https://github.com/bojieli/ai-agent-book

---

## Core Frameworks & Mental Models

### 第一性原理
- **Agent = LLM + 上下文 + 工具**（大脑 + 眼睛 + 手脚；RL 语言：Policy + Observation Space + Action Space）。三者缺一不可。分析任何 Agent 系统先归因：能力问题出在大脑（决策）、眼睛（观察）还是手脚（行动）。
- **Agent = Model + Harness**。Harness = 上下文管理 + 工具接口 + 约束 + 验证 + 纠正——原义马具，把强大但不可预测的模型力量引导成可靠执行。模型越强，Harness 越关键；模型此刻的能力边界就是 Harness 此刻的价值所在。
- **实践在前，命名在后**：Skill、harness、loop engineering 都是实践先行、Anthropic 等公司后置提炼。等到名词流行才实践就慢了一步——赶上节奏靠两点：对能力上限有极高要求的真实业务 + 评估机制。
- **没有评估就没有进步**：评估让你分辨改动是真变好还是运气，是科学方法论做工程的地基。
- **好的设计原则穿越模型迭代周期**：它们描述的不是某个模型的用法，而是智能系统与世界交互的基本模式。

### 上下文工程（Ch 2，全书最关键）
- **上下文 = 静态前缀 + 轨迹**。前缀（system + tools）字节级稳定，轨迹（user/assistant/tool 消息）只增不改地追加。
- **KV Cache 三铁律**：① 前缀一旦确定就不改（一个空格也使变动点后缓存全废）② 动态信息永远追加末尾 ③ 用标准 API 格式不自行拼接。缓存经济性是前置架构约束，不是事后优化。
- **上下文学习 = 检索而非推理**：上下文窗口是"只有一半的检索引擎"——擅长查找、不会自动归纳。任何"关于内容的结论"都要提前算好喂给它（状态栏）或把原始记录换成结论（压缩）。
- **Skills 渐进式披露**：目录常驻、正文按需、追加不改写前缀。description 写成路由条件（"何时用我"），不是功能介绍。
- **上下文腐化 ≠ 溢出**：装得下但找不到更隐蔽。接近 80% 窗口时批量压缩；压缩保留优先级：架构决策 > 变更记录 > 验证状态 > 未决 TODO > 工具输出。隔离优于压缩——大体积中间信息委派子 Agent。

### 工具与安全（Ch 1, 4, 5）
- **五类工具**：感知、执行、协作、事件触发、用户沟通。前四类 Agent 主动调用，事件触发依托异步架构。
- **工具数量是敌人**：>100 个时模型选择出错率显著上升；出路是动态发现（MCP-Zero 模式）与 Skills 渐进披露。工具描述写"什么时候用"而非"能做什么"，附 1–5 个真实示例（准确率 72%→90%）。
- **执行工具多层防护**：快速失败的输入验证 → 权限控制 → 独立审查（Proposer-Reviewer / Sidecar）→ 沙盒隔离。安全验证只看结构化数据，绝不读模型自由文本。
- **致命三要素 + 1**：私有数据 + 不受信任内容 + 外部通信（Simon Willison），本书补"持久记忆"作攻击放大器。
- **三重保障**：自然语言规则供理解 + expected_* 参数作强制 checklist + 服务端数据库真值作守门员。政策事实绝不采信模型自报参数。
- **不可幂等操作用预检-确认两段式**；未完成工具结果用显式占位符，绝不伪造成功。

### Coding Agent 与元能力（Ch 5）
- **Coding Agent + 文件系统是所有通用 Agent 最核心的技术基础**：代码生成是元能力——运行时动态创造新工具、新约束、新表达形态。记忆从文件读、产物写文件、经验存文件。
- **七个核心工具**：Code Interpreter、Bash、读/写/编辑文件、Glob、Grep。
- **完成标准是"测试通过"而非"代码写完"**；约束要编码化而非文档化（Linter 是"做不了"，提示词"请遵循"只是"建议别做"）。
- **故障四层分类**：API 层 / 工具层 / 上下文层 / 控制流层；先分类再计数、分级恢复、每条路径设熔断（阈值来自产线数据）。

### 评估（Ch 6）
- **Pass@k 看能力上限，Pass^k 看业务可靠性**：p=0.6 时 Pass@5≈99% 而 Pass^5≈7.8%——两个数字回答完全不同的问题。
- **评估对象是模型 + Harness 组合体**：model swap 区分瓶颈在模型还是 Harness；消融定位 Harness 内部组件。
- **幻觉与安全违规是一票否决项**，与质量正交。LLM 评判放量前在 100–200 例金标集校准（kappa > 0.7）；Agent 与 Judge 须不同家族（防 Goodhart）。
- **分数下降先查评测系统本身**；切换决策要过统计显著性门槛（100 例 70% → ±9pp）。

### 后训练（Ch 7）
- **数据与环境比算法更重要**：PPO/GRPO 会用就够，成败取决于仿真保真度与数据质量。先问"我的仿真环境真的像真实世界吗"。
- **SFT 记忆、RL 泛化**（受控实验结论，非普遍属性）：SFT 固化协议性知识，RL 探索可迁移策略。决策顺序：Harness 能解决就不训练 → 需要训练先 SFT → "无论增加多少示范新场景仍不佳"才上 RL。
- **先形后神**：格式未稳定直接 RL = 奖励 NaN、训练全毁；SFT 到"格式稳定"即止再切 RL。
- **奖励结果、约束过程（RLVP）**：R = O + βΦ；只惩罚具体动作，不惩罚"不够努力"；每个惩罚配一条可达合规路径。

### 持续进化（Ch 8）
- **保存经历 ≠ 从经历学习**：学习发生在"评价、对照、归纳、验证"之后，不是日志写入磁盘那一刻。
- **学习信号三层**：环境结果（硬门）+ 过程规则（硬门）+ LLM Rubric（质量）→ 结构化诊断而非标量总分。
- **四种更新载体按表示性质路由**：事实→知识库；可语言化原则→Prompt/Skill；确定性约束→程序/Harness；高维隐式→模型参数。
- **发布协议**：boundary_set + retention_set + safety_set 三个独立 veto → 灰度 → 自动回滚。可信根永远不可自我修改。

### 多 Agent（Ch 10）
- **新信息判据**：多 Agent 值得采用的唯一根本理由是引入单 Agent 生成时无法获得的新信息（执行反馈、视觉反馈、工具验证）。无信息增量的协作（自我审查、同文本辩论）只是更贵的单 Agent。
- **协作分类 2×3**：上下文共享/独立 × 对等/管理者/去中心化。最强模型和最好提示词给 Manager/Planner。
- **Loop 工程：循环的瓶颈在验证器，不在模型**。模型可以提出"完成"，绝不能批准自己的"完成"。
- **移交包三段式**：任务描述 + 已确认事实 + 产物引用（传路径不传内容）；visited_agents 防环、预算上限由运行时强制。

### 多模态与实时（Ch 9）
- **交互能力独立于智能上限演进**：持续感知 → 判断状态与时机 → 行动 → 观察反馈。
- **语音三范式**：级联（可调试）→ 端到端 Omni（低延迟保副语言）→ 全双工（自然打断）。流式化的本质是失效与回滚机制。
- **Grounding 把填空题变选择题**：结构化信息可得优先 DOM/A11y 索引，不可得用 SoM 或坐标预测。
- **机器人先分层再谈智能**：任务顺序与眼前动作分开；模型只调有边界的技能；动作分块必须可抢占。

---

## Chapter Index

| # | Title | Key Frameworks |
|---|-------|----------------|
| [ch01](chapters/ch01-agent-basics.md) | AI Agent 入门 | Agent=LLM+上下文+工具、Model+Harness、ReAct、五类工具、分层护栏 |
| [ch02](chapters/ch02-context-engineering.md) | 上下文工程 | KV Cache 三铁律、提示工程、提示注入防御、Skills 渐进披露、Agent 状态栏、上下文压缩 |
| [ch03](chapters/ch03-memory-knowledge.md) | 用户记忆和知识库 | 四种记忆格式、混合检索、Contextual Retrieval、RAPTOR/GraphRAG、Agentic RAG、双层记忆架构 |
| [ch04](chapters/ch04-tools.md) | 工具 | MCP、五类工具设计、Proposer-Reviewer、Sidecar、事件驱动异步架构、主动工具发现 |
| [ch05](chapters/ch05-coding-agent.md) | Coding Agent 与通用 Agent | 元能力、七个核心工具、OpenClaw 架构、三重保障、故障四层分类、Agent 自举 |
| [ch06](chapters/ch06-evaluation.md) | Agent 的评估 | Pass@k vs Pass^k、评估环境五要素、LLM-as-a-Judge、用户模拟、失败归因、轨迹前缀回归 |
| [ch07](chapters/ch07-post-training.md) | 模型后训练 | SFT 记忆 RL 泛化、先形后神、RLVP、GRPO/PPO、On-Policy Distillation、SFT vs RL 决策 |
| [ch08](chapters/ch08-continuous-evolution.md) | Agent 的持续进化 | 学习信号三层、四种更新载体、发布协议、睡眠学习双循环、可信根 |
| [ch09](chapters/ch09-multimodal-realtime.md) | 多模态与实时交互 | 语音三范式、投机取消、Grounding 三路线、AOI、VLA、动作分块、Sim2Real |
| [ch10](chapters/ch10-multi-agent.md) | 多 Agent 协作 | 新信息判据、2×3 协作分类、Loop 工程、移交包、A2A、消息总线 |

## Topic Index

- **A2A 协议** → ch10
- **ACI（Agent-Computer Interface）** → ch01, ch04
- **Agent 状态栏 / 上下文蒸馏** → ch02
- **Agentic RAG** → ch03
- **Computer Use / Grounding** → ch09
- **Context Rot（上下文腐化）** → ch02, ch08
- **Contextual Retrieval** → ch03
- **Goodhart 定律 / Judge 校准** → ch06
- **GRPO / PPO / RLVR** → ch07
- **Harness** → ch01, ch05（工程化）, ch08（更新）
- **HITL 人工审核** → ch04
- **KV Cache / Prompt Cache / Chat Template** → ch02
- **LLM-as-a-Judge / Rubric** → ch06, ch08
- **Loop 工程 / 过早终止** → ch10, ch06
- **MCP / 工具发现 / tool shadowing** → ch04
- **Pass@k / Pass^k / 过程指标** → ch06
- **Proposer-Reviewer（提议者-审核者）** → ch04, ch05, ch10；知识库写入见 ch03
- **ReAct 循环** → ch01, ch02（API 实现）
- **RAG / 混合检索 / 重排序 / embedding** → ch03
- **RLVP / 奖励设计 / reward hacking** → ch07
- **SFT / RL / LoRA / 蒸馏** → ch07
- **Skills 渐进式披露** → ch02；vs 专用工具选型 ch04；沉淀 ch08
- **Sidecar / 沙盒 / 幂等** → ch04
- **Sim2Real / VLA / 动作分块** → ch09
- **记忆格式（Simple/Enhanced/JSON Cards）** → ch03
- **轨迹（trajectory）** → ch01；评估 ch06；前缀回归 ch06；学习信号 ch08
- **工作流 vs 自主 Agent** → ch01
- **故障分类 / 熔断 / 死亡螺旋** → ch05
- **护栏 / 提示注入 / 致命三要素** → ch01, ch02, ch03, ch04, ch05
- **评估环境 / 用户模拟 / τ-bench** → ch06
- **语音 Agent / 全双工 / VAD** → ch09
- **上下文压缩策略** → ch02
- **移交包 / 消息总线 / 级联终止** → ch10
- **持续进化 / 更新载体 / 发布协议** → ch08
- **子 Agent 隔离 / 多 Agent 拓扑** → ch02, ch10
- **自举 / 元能力 / 文件系统中枢** → ch05

## Supporting Files

- [glossary.md](glossary.md) — all key terms with definitions
- [patterns.md](patterns.md) — all techniques and design patterns
- [cheatsheet.md](cheatsheet.md) — quick reference tables and decision guides

---

## Scope & Limits

This skill covers the book content only. For hands-on implementation in your codebase,
combine with project-specific tools. For topics beyond this book, check related skills
or ask the agent directly. 书中实验代码见配套仓库（chapter1/–chapter10/）。
