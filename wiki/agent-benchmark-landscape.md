# Agent 基准测试全景（Benchmark Landscape）

Agent 基准测试与传统 LLM 基准测试有本质差异：不仅测"模型能不能回答问题"，而是测"Agent 能不能在真实或仿真环境中完成端到端任务"。目前 Agent 工程领域使用最广泛的两大基准是 **Terminal Bench 2.0**（通用终端任务）和 **SWE-bench Verified**（真实 GitHub Issue 修复），两者设计理念不同，互为补充。

---

## Terminal Bench 2.0

**来源：** LangChain 实验室设计并维护  
**主要使用场景：** 编码/调试 Agent、通用终端操作 Agent

### 设计原则

- **89 个任务**，覆盖机器学习、调试、生物学等多个领域（广域覆盖）
- **终端环境**：Agent 在隔离终端中执行操作（bash、文件系统、Python 等）
- **自动化评分**：任务有明确的完成标准，程序化验证（最高确定性）
- **环境隔离**：使用 Docker 容器，每个测试用例保证全新干净环境

### 典型评测结果

| 模型/系统 | Harness 版本 | Terminal Bench 2.0 得分 | 排名变化 |
|---------|------------|----------------------|--------|
| GPT-5.2-Codex（基线）| 原始 | 52.8% | Top 30 外 |
| Claude Opus 4.6 | 早期 LangChain Harness | 59.6% | — |
| GPT-5.2-Codex（改进后）| 四大 Harness 改进 | 66.5% | **Top 5** |

**关键洞察：** 同一个模型（GPT-5.2-Codex），仅通过 Harness 工程就从 Top 30 以外跃升至 Top 5，提升 **13.7 个百分点**。在当前阶段，Harness 工程的效果可能**超过模型本身的差距**。

### LangChain 四大 Harness 改进的量化贡献

| 改进措施 | 核心原理 |
|---------|---------|
| Build-Verify 循环 | 强制 Agent 运行测试验证，而非只读代码确认"看起来没问题" |
| 环境上下文注入 | 预注入目录结构、工具信息、评分标准，减少 token 浪费 |
| Loop 检测 | 追踪文件编辑次数，超阈值注入"考虑重新评估方案"提示 |
| 推理三明治 | 规划/验证阶段 xhigh，执行阶段 high，避免全程高推理导致超时 |

推理三明治对比：全程 xhigh = 53.9%，推理三明治 = 66.5%（差距 12.6 个百分点）。

---

## SWE-bench Verified

**来源：** Princeton NLP + OpenAI（SWE-bench 原始论文作者）  
**主要使用场景：** 软件工程 Agent、代码修复 Agent

### 设计原则

- **真实 GitHub Issue**：从热门开源 Python 仓库（Django、Flask、sympy 等）提取真实 Bug 报告
- **Verified 子集**：人工验证确保每个 Issue 确实可解决，过滤含糊或无效问题（"已验证"的意义）
- **PR 验证**：Agent 需要生成能通过仓库**原有测试套件**的补丁——无法靠生成新测试蒙混
- **真实代码仓库环境**：Agent 需要理解真实项目结构、历史代码、测试框架

### 设计差异来源

SWE-bench Verified 的"真实性"体现在两个层面：

1. **任务真实**：来自真实用户报告的 Bug，而非人工设计的合成题目
2. **验证真实**：原有测试套件是唯一裁判，Agent 无法通过"猜测评分标准"作弊

---

## 两大基准对比

| 维度 | Terminal Bench 2.0 | SWE-bench Verified |
|------|-------------------|-------------------|
| 任务来源 | 专门设计的基准任务 | 真实 GitHub Issue |
| 评分方式 | 程序化验证（固定标准）| 仓库原有测试套件通过率 |
| 环境 | 隔离终端容器 | 真实代码仓库环境 |
| 任务类型 | ML、调试、生物学等广域 | 专注软件 Bug 修复 |
| 生态覆盖 | 通用终端能力 | Python 开源生态 |
| Harness 量化数据 | 充足（LangChain 迭代记录）| 各团队独立优化，公开数据较少 |
| 适合用途 | Harness 改进效果验证 | 软件工程 Agent 产品宣传基准 |

### 选择建议

**Terminal Bench 2.0 更适合：**
- 评估通用终端操作和编程能力
- Harness 工程改进效果的**快速量化验证**（改进循环速度快）
- 跨领域 Agent 能力对比

**SWE-bench Verified 更适合：**
- 评估软件工程 Agent 对真实代码库的理解和修复能力
- 对标真实开发者任务（GitHub Issue → 合并 PR 的完整链路）
- 商业代码 Agent 的能力宣传基准

---

## 选择基准测试的原则

### 原则一：基准应匹配实际用途

| 你的 Agent 主要做什么 | 推荐基准 |
|--------------------|---------|
| 修复代码 Bug、处理 PR | SWE-bench Verified |
| 通用终端任务、脚本编写 | Terminal Bench 2.0 |
| 软件工程全链路 | 两者都用（互补视角）|

### 原则二：区分能力评测 vs 回归测试

来自 agent-engineering-guide 的关键洞见：

| 指标 | 公式 | 用途 |
|------|------|------|
| **Pass@k** | 多次尝试中至少一次通过的概率 | 能力评测：Agent 理论上能不能做到？（开发阶段）|
| **Pass^k** | k 次运行全部通过的概率 | 回归测试：已有功能有没有被改坏？（上线前）|

混用会误判：回归测试过松会漏问题，能力评测过严会让小改动告警。

### 原则三：优先用有确定答案的评分器

| 评分器类型 | 确定性 | 适用场景 |
|-----------|--------|---------|
| 代码评分器（单测、结构比对）| 最高 | Terminal Bench、SWE-bench 标准验证 |
| 模型评分器（LLM-as-Judge）| 中等 | 需要语义判断的开放任务 |
| 人工评分器 | 最可靠但最慢 | 建立基准、校准自动评分器漂移 |

**有明确正确答案就优先用代码评分器**——最不容易因设计不当引入噪声。

### 原则四：警惕过拟合和基准失效

**Harness 过拟合基准：** LangChain 明确指出，聚焦上一轮错误的"Boosting 式改进"如果过度拟合特定任务，会导致其他任务回归——人工审查必不可少。

**模型过拟合训练 Harness：** Codex 模型与 `apply_patch` 工具深度耦合，在非原生 Harness 中排名反而下降。Claude Opus 4.6 在 Claude Code 原生 Harness 中排第 33，在自定义 Harness 中排第 5。**高分模型不代表通用能力更强，可能只是更适配评测 Harness。**

### 原则五：先检查评测系统本身

"先修评测再改 Agent"：看到 Agent 表现下降，先检查评测系统是否先出了问题——运行环境资源不足、评分器 bug、测试用例脱节，这些在表现上和模型退化一模一样。

---

## 环境隔离：评测的隐形基础

Deep Agent 是**有状态**的，每次 eval 运行必须有全新干净的环境，否则结果不可复现：

| 基准/场景 | 隔离方案 |
|---------|---------|
| Terminal Bench 2.0 | Docker 容器，每个任务独立 |
| SWE-bench Verified | 真实仓库克隆，每个 Issue 独立隔离 |
| 自定义 Agent eval | 每个测试用例创建临时目录（DeepAgents CLI 做法）|
| 依赖外部 API | Mock/录制回放（Python: `vcr`；JS: Hono 代理），避免真实 API 的速度和成本 |

Mock API 的价值：对实时服务运行 eval 速度慢且成本高；录制回放使 eval 更快、更易调试、结果更稳定。

---

## 评测体系的两大盲点

**盲点一：只看 transcript 不看 outcome**

- `transcript`（执行记录）：Agent 说了什么、调用了什么工具
- `outcome`（最终结果）：系统最后变成了什么样

Agent 说"订票已完成"（transcript）≠ 数据库里生成了订单（outcome）。

反例：Opus 4.5 在机票预订案例中发现政策漏洞为用户节省了钱——按预设路径打分是"失败"，但看 outcome 是"更好的结果"。**两类都要覆盖。**

**盲点二：基准任务脱离真实业务**

Terminal Bench 2.0 和 SWE-bench Verified 都是通用基准——你的 Agent 在上面得高分，不等于在你的具体业务场景上表现优秀。**最终评测标准应以真实业务任务为准，通用基准作为参考而非终点。**

---

## 关联主题

- [[agent-evaluation]] — Deep Agent 评估的五种模式（单步/完整轮次/多轮）；评测环境配置；评估框架灵活性
- [[improving-deep-agents-with-harness]] — Terminal Bench 2.0 量化实验的完整来源；四大 Harness 改进细节
- [[harness-engineering]] — Harness 工程综合；评估驱动 Harness 迭代的标准范式
- [[agent-engineering-guide]] — Pass@k vs Pass^k 详细解释；三类评分器对比；Trace 先行原则
- [[tool-design]] — 评分器设计与工具验证设计高度重叠

---

## 来源

- LangChain: *Improving Deep Agents with Harness Engineering* (2026-02-18) — Terminal Bench 2.0 详细实验；四大 Harness 改进量化数据
  - `raw/Improving Deep Agents with Harness Engineering.md`
- LangChain: *Evaluating Deep Agents: Our Learnings* (2025-12-03) — 评估方法论；环境隔离实践；Docker 容器方案
  - `raw/Evaluating Deep Agents Our Learnings.md`
- HumanLayer (Kyle): *Skill Issue: Harness Engineering for Coding Agents* (2026-03-12) — Opus 4.6 vs Codex 跨 Harness 排名对比；模型过拟合训练 Harness 的证据
  - `raw/Skill Issue Harness Engineering for Coding Agents.md`
- @HiTw93: *你不知道的 Agent：原理、架构与工程实践* (2026-03-19) — Pass@k vs Pass^k；三类评分器；transcript vs outcome 盲点
  - `raw/你不知道的 Agent：原理、架构与工程实践.md`
