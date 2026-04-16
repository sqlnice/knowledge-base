# Multi-Agent Coordination Patterns: Five Approaches and When to Use Them

**来源：** https://claude.com/blog/multi-agent-coordination-patterns  
**推文：** https://x.com/dotey/status/2043240706156728322 （@dotey 中文译文）  
**抓取日期：** 2026-04-12  
**作者：** Anthropic  

---

## 概述

本文审视了多智能体系统的五种协调模式，建议团队从最简单的方式入手，再根据观察到的瓶颈逐步演进。核心原则：**从能跑通的最简模型出发，找到瓶颈后再逐步升级**。

> "Many teams choose flashy-sounding approaches while ignoring actual fit. Start with the simplest working model, identify bottlenecks, then upgrade gradually."

多智能体系统消耗的 token 约是普通对话的 **15 倍**，适合可拆分为并行研究链路的任务，不适合高度相互依赖的任务。

---

## 五种模式

### 1. Generator-Verifier（生成器-验证器）

**适用场景：** 有明确评估标准的高质量输出任务（代码生成、事实核查等）

**运作方式：**
- Generator 接收任务并产出初稿
- Verifier 按标准评估，接受或拒绝
- 若拒绝，反馈回传 Generator 修订
- 循环直到通过

**注意：** 如果 Generator 无法解决 Verifier 的反馈，循环可能无限停滞——必须设置最大迭代次数和回退策略。

**弱点：** 评估标准不明确时效果差。

---

### 2. Orchestrator-Subagent（编排器-子智能体）

**适用场景：** 任务可清晰分解、子任务边界明确（如自动代码审查系统）

**运作方式：**
- 主编排器接收任务，制定分工
- 部分子任务由编排器直接处理，其余派发给子智能体
- 子智能体完成后返回结果，编排器综合输出

**Claude Code 的用法：** 主 Agent 写代码、编辑文件、执行命令，后台派发子 Agent 搜索大型代码库或调查独立问题。每个子 Agent 有独立上下文窗口，返回提炼后的结论，保持主 Agent 上下文聚焦。

**弱点：** 编排器容易成为信息瓶颈——当子 Agent A 发现的信息对子 Agent B 有用时，必须经由编排器中转，多次中转后关键细节易丢失或被过度总结。

**对多数应用推荐此模式**，处理问题范围最广，协调开销最小。

---

### 3. Agent Teams（智能体团队）

**适用场景：** 并行、独立、长时运行的子任务（如框架迁移）

**与 Orchestrator-Subagent 的关键区别：** Worker 的持久性。
- Orchestrator-Subagent：编排器为一次性有界子任务派发子 Agent，完成即终止
- Agent Teams：团队成员跨多个任务**持续存活**，积累上下文和领域专长，随时间提升表现

协调器分配工作并收集结果，但不在任务间重置 Worker。

**核心要求：** 任务必须相互独立——若 Worker 之间需要共享发现，此模式会崩溃。

---

### 4. Message Bus（消息总线）

**适用场景：** 事件驱动的流水线，Agent 生态不断扩展

**运作方式：**
- Agent 通过中央路由器发布和订阅事件
- 工作流由事件触发，而非预定义序列
- 新 Agent 类型可无缝接入，无需重新布线

**弱点：** 调试难度高——跨多个 Agent 追踪事件级联需要细致的日志记录；路由失误可能导致静默失败。

---

### 5. Shared State（共享状态）

**适用场景：** 协作型研究，Agent 需要基于彼此的发现继续深挖

**运作方式：**
- Agent 通过持久化存储协调，无需中央协调器
- 直接读写发现内容，实现实时共享

**风险：** 可能出现响应式死循环——Agent 互相不断回应对方的更新而不收敛，无限消耗 token。  
**解决方案：** 一等公民式的终止条件，如时间预算或收敛阈值。

---

## 模式选择框架

| 情境 | 推荐模式 |
|------|----------|
| 有明确评估标准的质量关键输出 | Generator-Verifier |
| 可清晰分解的有界子任务 | Orchestrator-Subagent |
| 并行、独立、长时运行任务 | Agent Teams |
| 事件驱动、Agent 生态扩展中 | Message Bus |
| 需要实时共享发现的协作研究 | Shared State |

决策维度：**工作流可预测性**、**Agent 相互依赖度**、**容错要求**。

---

## 模式组合

生产系统常组合多种模式——例如用 Orchestrator-Subagent 处理整体工作流，在协作密集的子任务中嵌入 Shared State。

---

## 关键建议

1. 大多数应用从 **Orchestrator-Subagent** 起步
2. 设计之初先问：最简单的能跑通的模型是什么？
3. 识别瓶颈后再升级模式，不要过度设计
4. 多智能体系统 token 消耗约是普通对话的 15 倍，任务价值需匹配成本

---

*Anthropic 计划后续发布每种模式的生产实现案例研究*
