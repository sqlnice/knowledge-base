# Harness 工程改进 Deep Agent（LangChain）

LangChain 通过纯 Harness 改进（不换模型），将编码 Agent 在 Terminal Bench 2.0 上的得分从 52.8% 提升到 66.5%（+13.7分），从 Top 30 跃升至 Top 5。核心改进配方：Build-Verify 循环、环境上下文注入、Loop 检测、推理三明治。改进过程由 Trace 分析驱动，形成"聚焦上一轮错误的 Boosting 式"迭代机制。

**来源：** LangChain - *Improving Deep Agents with Harness Engineering* (2026-02-18)
**链接：** https://blog.langchain.com/improving-deep-agents-with-harness-engineering/

---

## 基准与实验设置

- **模型：** GPT-5.2-Codex（固定不变）
- **基准：** Terminal Bench 2.0（89个任务，涵盖机器学习、调试、生物学等领域）
- **基线：** 52.8%（Top 30 外）
- **改进后：** 66.5%（Top 5）
- **可调节旋钮：** 系统提示、工具、Middleware（Hook）

---

## 核心工具：Trace 分析 Skill

改进循环的驱动力是系统化的 Trace 分析，而非凭感觉调整：

```
LangSmith 拉取 Traces
         ↓
并行错误分析子 Agent（多实例）
         ↓
主 Agent 综合发现 + 建议
         ↓
人工验证并针对性修改 Harness
         ↓
新一轮实验
```

类似于 Boosting（集成学习）：聚焦上一轮的错误进行改进。**关键警告：** 过拟合特定任务的改动会导致其他任务回归，人工审查必不可少。

---

## 改进一：Build-Verify 循环

**问题：** Agent 写完代码，重读自己的代码，确认"看起来没问题"，就停下来了——没有真正运行测试。

**解法：** 在系统提示中明确四步工作流：

1. **Planning & Discovery**：读取任务、扫描代码库、制定计划（含验证思路）
2. **Build**：按计划实现，内置测试（正向路径 + 边缘案例）
3. **Verify**：运行测试，逐字对比**原始规格**（不是对比自己的代码）
4. **Fix**：分析错误，回到规格，修复

**`PreCompletionChecklistMiddleware`：** 拦截 Agent 退出信号，强制执行一次验证 pass 后才允许退出——类似 Ralph Wiggum Loop（通过 hook 阻止 Agent 过早结束）。

---

## 改进二：环境上下文注入

**问题：** Agent 在陌生环境（Terminal Bench 容器）中浪费大量 token 探索目录结构、发现工具。

**解法：`LocalContextMiddleware`**

- **目录和工具发现：** 启动时自动映射 `cwd` 及相关目录结构、发现 Python 安装等可用工具
- **测试标准注入：** 告知 Agent "你的工作将被自动化测试评分"，类似代码提交标准，促进规范化输出和边缘案例覆盖
- **时间预警：** 注入剩余时间提醒，引导 Agent 适时转向验证阶段

> "Harness 工程师的目的：准备并传递上下文，使 Agent 能自主完成工作。"

---

## 改进三：Loop 检测

**问题：** Agent 确定计划后可能变得短视，对同一个 broken 方案微调 10+ 次（"末日循环"）。

**解法：`LoopDetectionMiddleware`**

- 通过 Tool Call hook 追踪每个文件的编辑次数
- 超过阈值 N 次后，在 Agent 上下文中注入提示："考虑重新评估你的方案"
- Agent 可以选择继续（如果它认为自己是对的），但提供了反思触发点

**注意：** 这是针对当前模型短视问题的启发式设计，随模型改进可能不再必要。

---

## 改进四：推理三明治（Reasoning Sandwich）

**问题：** 推理模型可以自主运行数小时，但不同阶段的任务对推理深度需求不同。全程 `xhigh` 因超时反而得分更低（53.9% vs 63.6%）。

**解法：** 按阶段分配推理算力

```
规划（Planning）: xhigh   ← 深度理解问题，制定好计划
   ↓
执行（Build）:    high     ← 稳定执行，不浪费在逐行推理上
   ↓
验证（Verify）:   xhigh   ← 捕捉错误，确保方案真正正确
```

**结果：** 推理三明治将得分推至 66.5%（全程 xhigh 只有 53.9%）。

**自适应推理：** Claude 和 Gemini 已支持模型自主决定推理算力，未来方向是让模型自己做这个决定。

---

## 综合结论

| 改进 | 核心原理 |
|------|---------|
| Build-Verify 循环 | 对抗模型"确认偏误"，强制外部验证 |
| 环境上下文注入 | 减少环境探索的 token 浪费，明确评分标准 |
| Loop 检测 | 打破单点方案的固执循环 |
| 推理三明治 | 在关键阶段集中算力，避免超时 |

**模型适配：** Claude Opus 4.6 在较早版本的 Harness 下达到 59.6%——竞争力强但低于 Codex，因为没有针对 Claude 运行同样的改进循环。原则通用，但针对具体模型迭代能最大化效果。

---

## 关联主题

- [[harness-engineering]] — 本文的四大改进配方在综合页中有详细整合
- [[agent-evaluation]] — Trace 分析 Skill 是评估驱动 Harness 改进的标准范式
- [[harness-engineering-for-coding-agent-users]] — Böckeler 的 Build-Verify 概念（Sensors）与本文改进循环高度一致
- [[skill-issue-harness-engineering]] — HumanLayer 的 Back-pressure 机制与本文的 PreCompletionChecklist 思路相同
- [[agent-architecture]] — Trace 分析中的并行子 Agent 是并行化模式的典型应用
- [[agent-benchmark-landscape]] — Terminal Bench 2.0 评测数据的归档；四大 Harness 改进量化结果；基准测试选择原则
