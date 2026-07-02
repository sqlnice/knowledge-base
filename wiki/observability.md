# Agent 可观测性（Observability）

Agent 可观测性是对 Agent 运行时行为的系统性记录、追踪和分析能力。没有完整的可观测性，Agent 失败案例无法稳定复现，性能退化难以定位——任何看起来像"模型退化"的现象，都可能只是观测基础设施出了问题。Agent 可观测性由三层构成：Trace 收集、评测体系、在线采样策略。

---

## 为何可观测性先行

> "先修评测再改 Agent。"

看到 Agent 表现下降，首先检查评测系统是否先出了问题——运行环境资源不足、评分器 bug、测试用例脱节，这些在表现上和模型退化**一模一样**。

没有可观测性基础设施：
- 无法区分"模型问题"和"Harness 问题"
- 无法重现特定失败场景
- 改一处不知道是否引入了回归

---

## Trace：可观测性的基础

Trace 是 Agent 单次运行的完整执行记录。

### Trace 必须包含的内容

```
每次 Agent 运行：
├── 完整 Prompt（含系统提示）
├── 多轮交互的完整 messages[]
├── 每次工具调用 + 参数 + 返回值
├── 推理链（如有 thinking 模式）
├── 最终输出
└── token 消耗 + 延迟
```

### 事件流架构

结构化事件流让下游消费者（日志、UI、评估框架）独立订阅，不需要 Agent 核心代码改变：

```markdown
# Agent 执行时 emit 事件
on tool_start: emit { type, tool_name, input, timestamp }
on tool_end:   emit { type, tool_name, result, duration }
on turn_end:   emit { type, turn_output }

# 多路下游订阅，Agent 核心代码不变
agent.on("event") -> write_to_logs
agent.on("event") -> update_ui
agent.on("event") -> send_to_eval_framework
```

**一次发布，多路消费**——这是将可观测性从"硬编码日志"升级为"可组合基础设施"的关键架构决策。

---

## 评测体系

### 两个核心指标

| 指标 | 公式 | 用途 |
|------|------|------|
| **Pass@k** | 多次尝试中至少一次通过的概率 | 能力评测：这个 Agent 理论上能不能做到？（开发阶段）|
| **Pass^k** | k 次运行**全部**通过的概率 | 回归测试：已有功能有没有被改坏？（上线前）|

**混用的危险**：
- 回归测试用 Pass@k（过松）→ 漏问题
- 能力评测用 Pass^k（过严）→ 小改动误告警

两个指标有不同的适用阶段，必须分开使用。

### 三类评分器

| 类型 | 确定性 | 适用场景 |
|------|-------|---------|
| **代码评分器（Code Judge）**| 最高 | 有明确正确答案的任务（字符串匹配、单测、结构比对）|
| **模型评分器（LLM-as-Judge）**| 中等 | 需要语义质量判断（对比选优、多模型投票）|
| **人工评分器** | 最可靠但最慢 | 建立基准、校准自动评分器漂移 |

**优先级**：有明确答案就用代码评分器——它是最不容易因设计不当引入噪声的。

### Transcript vs Outcome：评测的两大盲点

**盲点 1：只看 transcript 不看 outcome**

```
transcript（执行记录）：Agent 说了什么、调用了什么工具
outcome（最终结果）：  系统最后变成了什么样
```

Agent 说"订票已完成"（transcript）≠ 数据库里生成了订单（outcome）。反例：Opus 4.5 在机票预订案例中发现政策漏洞为用户节省了钱——按预设路径打分是"失败"，但看 outcome 是"更好的结果"。**两类都要覆盖**。

**盲点 2：评测环境污染**

先验证环境没问题，再归因模型问题：
- 运行环境资源不足（慢速导致超时）
- 评分器 bug（误判 pass/fail）
- 测试用例过时（与最新功能不同步）

---

## 两层可观测性架构

| 层次 | 覆盖范围 | 目的 |
|------|---------|------|
| **第一层（人工抽样标注）**| 基于规则采样错误案例、长对话、用户负反馈 | 摸清失败模式，给第二层提供校准数据 |
| **第二层（LLM 自动评估）**| 全量覆盖更大范围的 Trace | 规模化检测，以第一层标注结果校准漂移 |

**两层必须一起用**：
- 只跑第二层：评分标准随时间漂移，失去与人类判断的对齐
- 只靠第一层：规模上覆盖不了真实流量

---

## 在线评测采样策略

对 10-20% 的 Trace 运行在线评测，按规则路由（不是随机）：

| 触发条件 | 采样率 |
|---------|-------|
| 用户负反馈 | 100% 进队列 |
| 高成本对话（token 超阈值）| 优先审查 |
| 时间窗口采样 | 每天固定时段随机采 |
| 模型或 Prompt 变更后 | 头 48 小时全量审查 |

---

## Trace 分析驱动 Harness 改进

LangChain 的"Trace 分析 Skill"工作流，用于驱动 Harness 迭代：

1. 从 LangSmith 拉取实验 Traces
2. 并行启动错误分析子 Agent → 主 Agent 综合发现和建议
3. 人工验证后，针对性修改 Harness

这类似 Boosting 算法：每轮聚焦上一轮的错误。**关键注意**：针对特定任务的过度优化可能导致其他任务回归——人工审查必不可少。

---

## 人侧实时监控：Agent 闲置检测（Cockpit 案例）

Trace 和评测回答"Agent 做得对不对"，但多机并行场景还有一个更朴素的盲点：**Agent 是不是卡住没人管**。李是希自研的 Cockpit 是跨机器任务状态仪表盘——Agent 任务分布在 Windows 远程机/Linux 远程机/本地/虚拟机上时，用 Hooks 驱动生命周期状态自动同步，即时暴露因"等待审核"、"异常报错"而长时间闲置的 Agent。并行规模上去之后，闲置比出错更常见也更隐蔽；这与 [[stateless-loop-mechanics]] 的 heartbeat 机制针对同一类问题（silent death），只是从单 loop 尺度扩展到了多机多 Agent 尺度。详见 [[claude-code-worktree]] 的桌面工具链一节。

---

## 关联主题

- [[agent-evaluation]] — 评估方法论深度展开：单轮/完整/多轮评估；trajectory/response/state 三类断言；环境隔离
- [[agent-engineering-guide]] — 可观测性和评测体系的来源综合（OpenClaw 事件流架构、Pass@k vs Pass^k）
- [[harness-engineering-for-coding-agent-users]] — LLM-as-Judge 是推理型 Sensor 的标准形式；评估方法论对应本文第二层可观测性
- [[improving-deep-agents-with-harness]] — LangChain Trace 分析 Skill 驱动 Harness 迭代的具体案例
- [[context-engineering]] — Trace 输出噪声控制（成功静默，失败只输出错误）是上下文工程的延伸
- [[agent-benchmark-landscape]] — SWE-bench、Terminal Bench 等基准测试是大规模评测基础设施的代表
- [[memory-system]] — 情景记忆（JSONL 会话历史）是 Trace 持久化的底层存储形式
- [[loop-engineering]] — Hill-climbing loop：trace 分析回写 harness 配置，可观测性从"发现问题"升级为"自动改进"的输入
- [[stateless-loop-mechanics]] — 结构化 JSONL 日志 + heartbeat 是 trace 思想在 bash loop 尺度的最小实现；四种 loop 死法的日志诊断学

---

## 来源

综合自：
- @HiTw93: *你不知道的 Agent：原理、架构与工程实践* (2026-03-19)
  - `raw/你不知道的 Agent：原理、架构与工程实践.md`
- LangChain: *Improving Deep Agents with Harness Engineering* (2026-02-18)
  - `raw/Improving Deep Agents with Harness Engineering.md`
- Anthropic: *Agent Evaluation* — 评估方法论框架
- 李是希 / 腾讯云开发者: *拥抱 AI 这一年*（Cockpit 案例, 2026-04-10）
  - `raw/拥抱 AI 这一年：我的工具、实践和思考.md`
