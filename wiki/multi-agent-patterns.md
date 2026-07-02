# 多智能体协调模式

Anthropic 在官方博客发布的多智能体协调指南，针对需要多个 Agent 协同工作的系统，提供五种模式的选择框架。核心建议：**从最简单的可运行模型出发，识别瓶颈后再升级**，避免过度设计。

**来源：** Anthropic - *Multi-Agent Coordination Patterns: Five Approaches and When to Use Them* (2026-04-12)  
原文：https://claude.com/blog/multi-agent-coordination-patterns  
中文译文：@dotey，https://x.com/dotey/status/2043240706156728322

---

## 背景与成本

多智能体系统的 token 消耗约为普通对话的 **15 倍**，因此最适合：
- 可拆分为**并行研究链路**的任务
- 结果价值明显高于运行成本的任务

**不适合**高度相互依赖、无法并行化的任务。

> "Many teams choose flashy-sounding approaches while ignoring actual fit. Start with the simplest working model, identify bottlenecks, then upgrade gradually."

---

## 五种模式

### 1. Generator-Verifier（生成器-验证器）

**适用场景：** 有明确评估标准的质量关键型输出

**工作机制：**
1. Generator 产出初稿
2. Verifier 按标准评估——接受或附带反馈拒绝
3. 拒绝时反馈回传 Generator 修订
4. 循环至通过

**典型用途：** 代码生成、事实核查、合规检查

**关键陷阱：** 若 Generator 无法解决 Verifier 的反馈，循环可能永不收敛。必须设置：
- 最大迭代次数上限
- 超限后的回退策略

**弱点：** 评估标准模糊时效果差；与 [[agent-architecture|评估-优化器（Evaluator-Optimizer）]]模式概念相近，但更强调显式的接受/拒绝判断。

---

### 2. Orchestrator-Subagent（编排器-子智能体）

**适用场景：** 任务可清晰分解、子任务边界明确

**工作机制：**
- 主编排器制定分工，部分子任务自行处理，其余派发给子 Agent
- 子 Agent 有**独立上下文窗口**，完成后返回提炼结论
- 编排器综合输出

**典型用途：** Claude Code（搜索代码库、调查独立问题时派发子 Agent）、自动化代码审查系统

**关键优势：** 编排器上下文聚焦，子 Agent 的探索并行发生

**关键陷阱（信息瓶颈）：** 子 Agent A 发现的信息若对子 Agent B 有用，必须经由编排器中转——多次中转后细节易丢失或被过度摘要。

**推荐程度：** Anthropic 建议**大多数应用从此模式起步**，处理问题范围最广，协调开销最小。

---

### 3. Agent Teams（智能体团队）

**适用场景：** 并行、独立、长时运行的子任务

**与 Orchestrator-Subagent 的关键区别：Worker 的持久性**

| 维度 | Orchestrator-Subagent | Agent Teams |
|------|----------------------|-------------|
| Worker 生命周期 | 一次性：完成即终止 | 持续存活，跨任务积累 |
| 上下文 | 每次重置 | 累积领域专长 |
| 适用任务 | 有界子任务 | 长时运行、多阶段 |

**典型用途：** 大型框架迁移（各 Worker 负责不同模块，持续运行）

**核心约束：** 任务必须相互独立——若 Worker 之间需共享发现，此模式会崩溃。

---

### 4. Message Bus（消息总线）

**适用场景：** 事件驱动的流水线；Agent 生态持续扩展

**工作机制：**
- Agent 通过中央路由器发布（publish）和订阅（subscribe）事件
- 工作流由事件触发，而非预定义序列
- 新 Agent 类型可无缝接入，无需重新布线现有连接

**典型用途：** 内容处理流水线、需要持续扩展 Agent 能力的系统

**关键陷阱：**
- 调试难度高：跨多 Agent 追踪事件级联需要细致日志
- 路由错误可能导致**静默失败**

---

### 5. Shared State（共享状态）

**适用场景：** 协作型研究，Agent 需基于彼此发现继续深挖

**工作机制：**
- Agent 通过**持久化存储**协调，无需中央协调器
- 直接读写共享状态，实现实时发现共享

**典型用途：** 深度研究任务（多个 Agent 从不同角度调查同一问题）

**关键陷阱（响应式死循环）：** Agent 可能互相持续回应对方的更新而不收敛，无限消耗 token。  
**解决方案：** 一等公民式终止条件——时间预算或收敛阈值（convergence threshold）。

---

## 模式选择框架

| 情境特征 | 推荐模式 |
|----------|----------|
| 有明确评估标准，质量关键 | Generator-Verifier |
| 任务可清晰分解，子任务有界 | Orchestrator-Subagent（**默认首选**）|
| 并行、独立、长时运行任务 | Agent Teams |
| 事件驱动，生态不断扩展 | Message Bus |
| 协作研究，需实时共享发现 | Shared State |

**决策三维度：**
1. 工作流可预测性
2. Agent 相互依赖度
3. 容错要求

---

## 模式组合

生产系统常组合多种模式。典型示例：
- **Orchestrator-Subagent** 处理整体任务分发
- 协作密集的子任务内嵌 **Shared State**

---

## 与单 Agent 工作流模式的对比

本文五种模式专注于**多 Agent 协调**，区别于 [[agent-architecture|agent-architecture]] 中的五种单 Agent 工作流（提示链、路由、并行化、编排-工作者、评估-优化器）：

| 维度 | 单 Agent 工作流 | 多 Agent 协调模式 |
|------|----------------|-----------------|
| Agent 数量 | 通常 1-2 个 | 多个持续运行 |
| 关注点 | 任务分解与 LLM 调用结构 | Agent 间协调、状态共享、通信机制 |
| 复杂度 | 较低 | 较高，token 消耗 ×15 |
| 起步建议 | 提示链 / 评估-优化器 | Orchestrator-Subagent |

---

## 2025-06 论战：Don't Build Multi-Agents vs Multi-Agent Research System

同一周发布的两篇标题相反的文章，构成 multi-agent 领域最重要的一场论战——且结论出人意料地一致。

### 反方：Cognition《Don't Build Multi-Agents》（Walden Yan, 2025-06-12）

**"Context Engineering"一词的出处**："prompt engineering 是为 LLM 聊天写好任务格式，context engineering 是它的下一层——在动态系统中自动做这件事，是 agent 工程师的第一要务。"长时可靠性的核心是遏制**复合错误**。

两条原则，且"极少值得违反，默认排除不遵守它们的架构"：

1. **Share context, and share full agent traces, not just individual messages**——Flappy Bird 案例：只传子任务描述，subagent 把背景做成了超级马里奥；多轮对话 + 工具调用的全过程都影响任务解释
2. **Actions carry implicit decisions, and conflicting decisions carry bad results**——即使共享了上文，两个并行 subagent 仍会基于**未事先规定的冲突假设**行动（鸟和背景风格完全不同），因为它们看不到彼此正在做什么

推荐架构：**单线程线性 agent**（上下文连续）；超长任务再加一个**历史压缩模型**（把动作与对话压成关键细节、事件、决策——难做对，Cognition 为此微调过小模型）。对当时 Claude Code subagent 设计的解读：从不并行写码、只回答问题——刻意的简单。判词："running multiple agents in collaboration only results in fragile systems: decision-making too dispersed, context can't be shared thoroughly enough."

### 正方：Anthropic《How we built our multi-agent research system》（2025-06-13）

生产系统的实证数据：

- **Opus 4 lead + Sonnet 4 subagents 比单 Opus 4 好 90.2%**（内部研究评测，breadth-first 查询）
- BrowseComp 三因素解释 95% 方差，**token 用量单独解释 80%**——"multi-agent systems work mainly because they help spend enough tokens to solve the problem"，本质是**为超出单 agent 极限的任务扩展 token 容量**（"搜索的本质是压缩"：subagent 各带独立窗口并行探索再凝练返回）
- 成本现实：agent ≈ 4× chat token，multi-agent ≈ **15× chat**——任务价值必须撑得起
- 工程配方：orchestrator-worker + 计划存 Memory（超 200k 截断也不丢）+ CitationAgent 收尾；八条 prompt 原则（教 orchestrator 委托：每个 subagent 要目标/输出格式/工具指引/任务边界；effort 随复杂度分级：简单 1 agent 3-10 次调用、复杂 10+ agents；先宽后窄；并行两层化——研究时间降 90%）
- 运维：rainbow deployment 不打断跑着的 agent；从出错点恢复；**subagent 产出直接写文件系统、只回传轻量引用**（防"传话游戏"信息损耗）
- **同步执行仍是瓶颈**：lead 等每批 subagent 完成——不能中途 steer、subagent 间不能协调

### 调和：LangChain《How and when to build multi-agent systems》（Harrison Chase, 2025-06-16）

两篇"其实高度一致"，可操作判据有两条：

1. **Context engineering 是共同前提**——Anthropic 没用这个词但整篇都在做这件事（半导体案例：模糊指令 → 一个 subagent 查 2021 汽车芯片危机、两个重复查 2025 供应链）
2. **读并行易、写并行难**——读操作天然可并行；写并行要同时解决"传上下文"和"合并输出"两难；"conflicting write actions 的后果远比 conflicting reads 糟"。Anthropic 系统的印证：多 agent 只做研究（读），**报告写作刻意由单 agent 一次完成**

### 论战对五种模式的修正意义

- Anthropic 官方五模式指南（本页主体，2026-04）实为论战结论的产品化：Generator-Verifier 与 Orchestrator-Subagent 都规避了"多 agent 并行写"
- 选型三问：任务是读密集还是写密集？子任务间有多少隐式决策依赖？任务价值付得起 15× token 吗？
- [[ralph-loop]] 的单体立场（"非确定性微服务是一团红热的烂泥"）与 Cognition 同一阵营；[[loop-engineering]] 的 maker/checker 分离不受此论战影响——checker 是读者不是并行写者

---

## 关联主题

- [[agent-architecture]] — 单 Agent 工作流五种模式（提示链、路由、并行化、编排-工作者、评估-优化器）
- [[agent-engineering-guide]] — 多 Agent 组织形式（指挥者/统筹者）、Pass@k vs Pass^k
- [[claude-managed-agents]] — 托管 Agent 基础设施，大脑/手/记忆分离架构
- [[coding-agent-components]] — 子 Agent 委托在编码 Agent 中的具体实现
- [[harness-engineering]] — 多 Agent 系统的 Harness 配置层设计
- [[context-engineering]] — 多 Agent 下的上下文隔离与压缩策略
- [[claude-code-worktree]] — Worktree 并行开发是 Agent Teams 模式的人工编排版；集成分身对应 Orchestrator-Subagent 的汇聚节点
- [[loop-engineering]] — Maker/Checker 分离是 loop 共同骨架的核心；`/goal` 即把 Generator-Verifier 应用于停机判定本身
- [[reward-hacking-defense]] — Generator-Verifier 的加固方案：Verifier 也会被骗，judge 必须跨模型且立场对抗式

---

## 来源

- Anthropic: *Multi-Agent Coordination Patterns: Five Approaches and When to Use Them* (2026-04-12)  
  https://claude.com/blog/multi-agent-coordination-patterns
- 原始抓取：`raw/multi-agent-coordination-patterns.md`
- Walden Yan / Cognition: *Don't Build Multi-Agents* (2025-06-12)  
  https://cognition.com/blog/dont-build-multi-agents  
  原始抓取：`raw/dont-build-multi-agents/README.md`（含 5 张架构图）
- Anthropic: *How we built our multi-agent research system* (2025-06-13)  
  https://www.anthropic.com/engineering/built-multi-agent-research-system  
  原始抓取：`raw/how-we-built-multi-agent-research-system/README.md`（含 3 张架构图）
- Harrison Chase / LangChain: *How and when to build multi-agent systems* (2025-06-16)  
  https://blog.langchain.com/how-and-when-to-build-multi-agent-systems/  
  原始抓取：`raw/how-and-when-to-build-multi-agent-systems/README.md`
