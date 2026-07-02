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
