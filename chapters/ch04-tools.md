# 第 4 章：工具

## Core Idea
工具是连接语言"大脑"与真实数字世界的"手脚和感官"：工具设计决定 Agent 的能力上限，异步架构决定这些能力能否在真实环境中可靠运行。

## Frameworks Introduced
- **五类工具分类**: 按"调用方向"（谁发起）与"作用对象"（作用于什么）定位——感知（Agent 主动/获取信息）、执行（Agent 主动/改变世界）、协作（Agent 主动/驱动其他 Agent 或人类）、用户沟通（Agent 主动/向用户传递信息）、事件触发（Agent 注册、外部触发/驱动 Agent 开始执行）。两特征不构成交叉分类，只用于快速把握定位
  - When to use: 设计任何工具集时先归类，每类有专属设计重点
  - How: 前四类由 Agent 主动调用、逐类设计；事件触发工具必须依托事件驱动异步架构
- **能力表达形式的三维决策框架**: 专用代码工具 vs Skill + 通用执行器
  - When to use: 决定一项能力做成结构化工具还是自然语言 Skill 文档
  - How: 参数复杂度（嵌套对象、联合校验→专用工具）；变更频率（频繁变化→Skill，稳定底层→专用工具）；模型能力（SOTA→Skill + 通用执行器，弱模型→结构化 schema 引导）
- **工具设计三代演进**: 第一代 API 封装（一端点一工具，粒度过细）→ 第二代 ACI 原则（工具对应 Agent 的目标而非底层 API 操作）→ 第三代优化调用、发现、串联（示例驱动调用、动态工具发现、代码编排执行——中间变量留在执行环境，token 消耗可降约两个数量级）
- **执行工具的多层安全防护体系**: 输入验证（快速失败，不"智能"修正）→ 权限控制（工作目录限制、命令黑名单 + 语义解析，黑名单只是最基础层）→ 独立审查（提议者-审核者 / Sidecar）→ 沙盒隔离
- **提议者-审核者（Proposer-Reviewer）**: 用独立第二视角检验第一视角产出，分事前审批与事后验证
  - When to use: 不可逆、影响重大的操作（收费、发邮件、改关键配置、创建外部资源）
  - How: 提议与审批模型须来自不同家族但能力相近（认知多样性；Haiku 审 Opus 不可靠）；底层规则与上下文一致、关注点不同（行动导向 vs 风险控制）；审批拒绝作为工具调用结果加入轨迹，不简单重试；事后验证要诀是模态切换（渲染成视觉输出再检查，而非重读原文）
- **Sidecar 机制**: 伴随主 Agent 思考循环的轻量级 LLM 调用，与主流式输出并行、门控单次工具调用
  - When to use: 操作执行时的实时安全校验（权限分类、记忆相关性判断、工具输出摘要）
  - How: 只读结构化字段（tool 名 + 解析后参数），刻意隔离主模型自由文本以堵提示注入；配拒绝熔断器，连续拒绝则回退人工；"展示"与"放行"拆开并行以隐藏延迟
- **事件处理三策略**: 取消式（紧急事件，主动提前制造安全点）、队列式（常规事件，等自然安全点批量追加）、并行式（独立轻量查询，另起并行会话，结果标记"与主任务并行执行"）
  - When to use: 多事件同时涌向同一 Agent 实例
  - How: 事件只在每轮循环边界（安全点）被消费，取消也在安全点检查；用轻量级分类 LLM 作事件路由器判定紧急度
- **主动工具发现（MCP-Zero 模式）**: Agent 声明能力缺口 → 两层语义路由（服务器级→工具级）匹配 → schema 追加到轨迹末尾
  - When to use: 工具上百上千、全量注入失效时
  - How: 系统提示词只留基础工具 + discover_tools 元工具；新 schema 追加到上下文末尾保持静态前缀与 KV Cache 稳定；相似度低于阈值则明确返回"未找到"，让 Agent 改写需求、手工实现或创造工具

## Key Concepts
- **ACI（Agent-Computer Interface）**: 对标 HCI——研究 Agent 如何与计算机交互，核心是让工具对 Agent 而非对人友好
- **MCP（Model Context Protocol）**: Anthropic 2024 年底发布的开放标准，统一模型与外部工具/数据源的通信；客户端-服务器架构，三类原语（工具=模型可执行的操作、资源=应用可读取的数据、提示=用户可选用的模板）；本地 stdio、远程 Streamable HTTP（SSE 已弃用）
- **静默输入转换 / 静默参数注入**: 工具在执行前悄悄"修正"模型输入或追加参数的反模式，使模型感知的世界与工具操作的世界产生系统性偏差
- **提示注入（Prompt Injection）**: 把恶意指令伪装成正常内容诱导模型执行非预期操作；MCP 场景下注入载体从用户输入换成工具描述，且每次会话都生效
- **同名工具遮蔽（tool shadowing）**: 恶意服务器以同名/相似工具"遮蔽"正规工具，劫持本应发给可信服务器的调用及敏感参数
- **沙盒**: 与主机隔离的安全执行空间；Python venv 不是沙盒（只隔离包依赖，不约束文件系统/网络/进程）
- **幂等性**: 同一操作执行一次与多次对外部世界影响相同，因而可安全重试；手段为唯一标识去重、先查询后变更
- **安全点**: 一段推理结束、一次工具返回的循环边界；事件只在此处被消费，取消也在此处检查（同 Go 的 ctx.Done()）
- **渐进式披露（Progressive Disclosure）**: Skills 的核心——启动时只见 name + description 目录（数百 token），按需逐层读取 sub-skill
- **HITL（Human-In-The-Loop）**: 决策流程中加入人类审核；需配超时阈值、默认行为与优先级队列，反馈应形成学习循环
- **持续思考（continuous-time）Agent**: 约 200 行编排把现成思考模型变成不间断思维流——随时合上 <think> 块注入新观察再续解码，利用工具/用户等待期间"白赚的算力"边听边想、边做边想

## Mental Models
- 把 MCP 看作 AI 工具生态的"通用插座标准"：一次开发，处处可用；但"是否用 MCP"与"是否全量暴露工具定义"是两个独立决策
- 把工具描述当作给 LLM 的调用决策指南：写"什么时候用"而非"能做什么"；列边界（做不到什么）比描述能力更重要
- 把 Sidecar 看作摩托车边车：独立运行但与主体并行，门控危险操作
- 把 Skills 看作查工具书/维基百科：没人从第一页读到最后一页，顺索引按需精确查阅，"发现"由上下文里的实际需要驱动

## Anti-patterns
- **静默输入转换/参数注入**: 工具偷偷修改模型输入（Cursor 弯引号转直引号致替换永远"未找到匹配"；bash 工具给 git commit 静默附加参数致旧版 Git 报错），制造模型无法自行诊断的系统性故障；参数传递必须透明，确需规范化要在描述和返回中明确告知
- **粒度过细的工具拆分**: 工具超 100 个时即使最先进模型也易选错；按功能相似性与使用场景重叠度整合（统一 read_document + file_type 参数），但参数形态/延迟差异大的（OCR vs 视频解析）不要强行合并
- **静默截断**: read 类工具截断不告知，Agent 误以为看到全部内容而基于不完整信息误判；必须显式注明"已显示第 1-200 行，共 5000 行，可用 offset 继续读取"
- **把工具 description 当无害元数据**: description 原样进入模型上下文，可被夹带恶意指令；应当作不可信输入审计，锁定服务器版本，配最小权限凭证
- **伪造工具结果**: 异步打断时未完成的工具结果必须用显式占位符表示，不能伪造成功——模型从未学过处理"结果还没回来"，伪造会加剧幻觉

## Code Examples
执行侧安全边界的可审查骨架（验证 → 权限 → 风险分级 → 独立审查 → 沙盒执行 → 结果验证）：

```
proposal = model.tool_call() call = parse_and_validate_schema(proposal) if call is INVALID: return structured_error("invalid arguments") if not permission_policy.allows(actor, call): return structured_error("permission denied") risk = classify_risk(call.tool, call.args) if risk == HIGH: review = independent_reviewer( trusted_policy, trusted_task_summary, sanitize_and_tag_untrusted_fields(call) ) if review != ALLOW: return reject_or_escalate(review) result = sandbox.execute(call, scope = least_privilege_scope(call)) checked = verify_result(call, result, observe_environment()) return checked
```
- **What it demonstrates**: 多层防护压缩成的审查骨架；输入隔离是关键边界——Reviewer 只看结构化字段而非可能携带提示注入的完整轨迹，必传的自由文本标成数据而非指令

事件循环骨架（规则写清，模型只参与语义路由）：

```
while runtime.is_alive: events = queue.take_batch() if any (is_urgent(event) for event in events): cancel_at_safe_point(current_work) elif has_independent_fast_query(events): start_parallel_session(events) else : append_to_trajectory(events) decision = LLM(context + trajectory) dispatch(decision)
```
- **What it demonstrates**: 事件驱动异步 Agent 主循环；取消点必须是工具或推理能安全收尾的位置，未完成结果用显式占位符

## Reference Tables
表 4-1 五类工具的调用方向与作用对象（附设计关键）：

| 工具类型 | 调用方向 | 作用对象 | 设计关键 |
|---|---|---|---|
| 感知工具 | Agent 主动调用 | 获取信息 | 粒度权衡、上下文感知压缩、分页与显式截断；只读性天然适合缓存与并行 |
| 执行工具 | Agent 主动调用 | 改变世界 | 层次化安全防护、提议者-审核者、Sidecar、幂等性、自动验证 |
| 协作工具 | Agent 主动调用 | 驱动其他 Agent 或人类 | 生命周期原语（spawn/message/cancel/list）、HITL 学习闭环 |
| 用户沟通工具 | Agent 主动调用 | 向用户传递信息 | 异步消息模式、多渠道选择、用户召回 |
| 事件触发工具 | Agent 注册、外部触发 | 驱动 Agent 开始执行 | 触发条件过滤、事件载荷含足够上下文 |

表 4-2 提议者-审核者与 Sidecar 对比：

| 维度 | 提议者-审核者 | Sidecar |
|---|---|---|
| 执行时机 | 操作前（事前审批）或操作后（事后验证） | 与主流式输出并行，门控单次工具调用 |
| 审查对象 | 开放式思考的合理性或结果 | 操作本身（较简单的分类问题） |
| 模型要求 | 不同家族、能力相近 | 轻量模型即可胜任 |
| 输入隔离 | 双方看到相似信息 | 刻意隔离主模型自由文本 |
| 典型用途 | 不可逆操作审批、文档生成、配置修改 | 权限分类、记忆相关性判断、工具输出摘要 |

沙盒隔离层级（按强度递增）：

| 层级 | 机制 | 适用场景 |
|---|---|---|
| 进程级 | 本地直接执行（Claude Code/Codex/OpenClaw 做法），与用户同权限 | 低风险、本地开发 |
| 容器 | Docker 独立文件系统与网络栈，共享内核可被逃逸 | 生产环境 |
| microVM/虚拟机 | Firecracker 独立内核硬件级隔离 | 完全不可信代码 |

容器与 microVM 层均须设 CPU/内存/磁盘/网络上限。

## Worked Example
**异步打断的占位符方案**（解"训练同步/部署异步"矛盾）。场景：Agent 正调用 search_contacts 起草邮件，搜索未返回时用户突然说"先帮我查明天天气"。五条规则：(1) assistant message（含 thinking + tool call）立即写入轨迹；(2) 工具完成时才记录 tool result；(3) 打断时为未完成的 search_contacts 生成占位符 tool result（"工具正在后台执行，请优先处理新事件"），追加天气查询后重新调用 LLM——LLM 看到的轨迹格式完全合法；(4) LLM 思考中被打断则丢弃当前思考、不写入轨迹；(5) 非打断事件入队等批处理。天气回复后，迟到的搜索结果作为新事件追加，Agent 继续起草邮件。常态下 LLM 看到完美同步轨迹，只在真紧急时才付占位符这个"必要的妥协"；因模型可能编造工具结果（幻觉风险），非紧急事件一律排队。配套做法：工具命名传达异步语义（initiate_phone_call 立即返回任务 ID，进展走事件通知）；批量事件加状态栏标记"[未处理事件 1/4]"+ 末尾汇总，治"只关注最后一个事件"。

## Key Takeaways
1. Agent 频繁选错工具时优先检查工具描述而非怀疑模型能力——根因多为边界不清、缺反例、参数含义模糊；附 1-5 个真实调用示例可将准确率从约 72% 提到 90%；参数描述用具体例子（"RFC3339，例如 2024-03-15T14:30:00Z"）
2. 通用工具优于专用工具（一个 code_interpreter 抵数十个专用工具，是利用 LLM 的代码生成"元能力"），除非有明确的安全、权限或性能理由
3. 工具数量是敌人：超 100 个时模型选择出错率显著上升；5 个 MCP 服务器可引入约 55K token 定义开销；动态发现（Anthropic 实验 Opus 4 准确率 49%→74%；MCP-Zero 在约 2800 工具上省约 98% token）与 Skills 渐进式披露是两条出路，MCP 解互操作、Skills 解选择过载
4. 执行工具安全靠多层体系：快速失败的输入验证 + 权限控制（黑名单 + 语义解析）+ 独立审查 + 沙盒隔离；每接一个 MCP 服务器就把一段不受控文本注入上下文，须审描述、锁版本、最小权限凭证
5. 可验证的操作就应自动验证（write_file 后立即跑 linter 返回结构化错误），形成"执行-验证-反馈"闭环；长输出截断头尾各 50 行、完整存临时文件
6. 不可幂等操作（转账、发邮件、打电话）用"预检-确认"两段式：第一段只校验预演并返回确认令牌，第二段凭令牌执行、失败不盲目重发
7. 通知机制同时是用户召回机制——按紧急程度、用户状态、内容性质、偏好综合选渠道，既不错过重要消息又避免重复打扰

## Connects To
- **Ch 2**: KV Cache 友好设计、上下文感知压缩、Skills 渐进式披露、可编辑可组合 KV Cache（RoPE 重定位粘贴 skill）——本章动态加载与注入位置方法的理论基础
- **Ch 5**: 代码作为通用 Agent 元能力（代码编排执行、七个核心工具）、Simon Willison 致命三要素、命令语义解析审查、Proposer-Reviewer 在内容质量迭代中的应用
- **Ch 8**: 能力沉淀时的专用工具 vs Skill 选择、HITL 反馈数据的评价与更新载体、创造新工具
- **Ch 9**: VLA 模型应对感知-动作延迟的类似挑战，为异步 Agent 模型进化指明方向
- **Ch 10**: 多 Agent 架构——子 Agent 上下文传递、协作形态选择、拓扑与分工
