# Wiki 健康检查报告

**日期：** 2026-04-09  
**范围：** wiki/ 全量校验（17篇文章）+ raw/ 来源核查  
**操作类型：** lint

---

## 执行摘要

整体质量良好：交叉引用网络密集、来源覆盖完整、核心概念表述清晰。发现 **4 处文章间矛盾**（1 处严重，基于 raw 文件原始文本确认），**3 个未摄入的 raw 文件**，以及若干提及但未解释的技术概念。建议新增 3 篇文章填补结构性空白。

---

## 一、文章间矛盾

### ⚠️ 矛盾①（严重）：上下文焦虑的主角是 Sonnet 4.5，不是 Opus 4.5

**涉及文章：**
- `wiki/harness-design-long-running-apps.md`
- `wiki/harness-engineering.md`（综合页）
- `wiki/claude-managed-agents.md`

**具体冲突：**

| 文章 | 对 Opus 4.5 的描述 |
|------|------------------|
| `harness-design-long-running-apps.md` | "**Opus 4.5**：上下文焦虑明显，Context Reset 是必要 Harness 组件" |
| `harness-engineering.md`（综合页） | "**Opus 4.5**：上下文焦虑行为有所缓解，但 Sprint 分解和 Context Reset 策略仍被使用" |
| `claude-managed-agents.md` | "Claude **Opus 4.5** 发布后，焦虑行为消失" |

**原始来源核查（raw 文件原文，Rajasekaran）：**

> "In our earlier testing, we found **Claude Sonnet 4.5** exhibited context anxiety strongly enough that compaction alone wasn't sufficient to enable strong long task performance, so context resets became essential to the harness design."

原始来源明确指出是 **Sonnet 4.5** 存在严重上下文焦虑，不是 Opus 4.5。`harness-design-long-running-apps.md` 将这一失败模式错误地归因于 Opus 4.5。

**正确时间线应为：**
- **Sonnet 4.5**：上下文焦虑明显，Context Reset 是必要 Harness 组件
- **Opus 4.5**：焦虑行为改善/消失（三篇文章在程度上仍有分歧，但主角应是 Sonnet 4.5）
- **Opus 4.6**：Sprint 分解和 Context Reset 彻底移除，性能不降反升

**建议修复：**
1. 修改 `harness-design-long-running-apps.md` 第 20-27 行的模型版本描述，将"Opus 4.5：上下文焦虑明显"改为"Sonnet 4.5：上下文焦虑明显"
2. 统一综合页的描述与各来源文章保持一致

---

### ⚠️ 矛盾②（中等）：综合页未点明 LangChain 实验使用的是 GPT-5.2-Codex

**涉及文章：**
- `wiki/harness-engineering.md`（综合页）
- `wiki/improving-deep-agents-with-harness.md`

**具体冲突：**

`harness-engineering.md` 开篇写道：
> "LangChain 只改 Harness、不换模型，编码 Agent 从 Terminal Bench Top 30 跃升至 Top 5（+13.7分）"

但紧接下一条：
> "Opus 4.6 在 Claude Code 原生 Harness 中排第 33，在自定义 Harness 中排第 5"

两条数据紧排，均提及 Top 5，容易被误读为 Opus 4.6 实现了 +13.7 分的提升。实际上：
- LangChain 实验模型是 **GPT-5.2-Codex**（来源文章明确注明）
- "Opus 4.6 排第 5" 是 HumanLayer 文章中关于自定义 Harness 的不同描述

综合页缺少模型名称，导致语义混淆。

**建议修复：** 在综合页补充 "（GPT-5.2-Codex）" 标注。

---

### ⚠️ 矛盾③（轻微）：TerminalBench 命名不一致

三篇文章对同一基准的命名不同：
- `agent-evaluation.md`：`TerminalBench`（无空格）
- `harness-engineering.md`：`Terminal Bench`（有空格）
- `improving-deep-agents-with-harness.md`：`Terminal Bench 2.0`

**建议修复：** 统一使用 `Terminal Bench 2.0`（与 LangChain 原始来源一致）。

---

### ⚠️ 矛盾④（轻微）：Codex 访谈来源与 agent-first-engineering.md 的归属

`wiki/agent-first-engineering.md` 的来源是 "OpenAI - *Harness Engineering: Leveraging Codex in an Agent-First World*（Ryan Lopopolo, 2026-02-11）"，这是 OpenAI 的工程博客。

而 `raw/` 目录中另有 `访谈｜Codex 团队如何用自己的产品构建产品.md`（@dotey 转述，2026-04-06），内容来自 Codex 产品负责人 Alexander Embiricos 的播客访谈，与上述来源**不同**，但有大量互补内容（精简 spec 哲学、设计师写代码、PM角色转变）尚未摄入 wiki。

---

## 二、提及但未解释的概念

以下概念在 wiki 中多次使用，但无专属页面，行内定义也不完整：

### 优先级高（影响理解的核心概念）

| 概念 | 提及位置 | 问题 |
|------|---------|------|
| **Context Compaction** | `harness-design-long-running-apps.md`、`harness-engineering.md` | 仅有一句行内描述（"就地摘要历史"），无专属页；与 Context Reset 的对比缺乏系统整理 |
| **Progressive Disclosure（渐进式披露）** | `agent-first-engineering.md`、`skill-issue-harness-engineering.md` | 作为重要原则多次提及，无专属条目；两处描述角度不同（文档结构 vs 技能加载）未加整合 |
| **Fitness Functions** | `harness-engineering.md`、`harness-engineering-for-coding-agent-users.md` | 直接使用架构领域术语，无解释；进化架构（Evolutionary Architecture）的背景未提 |
| **SWE-bench vs TerminalBench 对比** | `tool-design.md`（SWE-bench）、`agent-evaluation.md`（TerminalBench） | 两个基准的适用场景、测试维度、业界地位未作对比说明 |

### 优先级中（有行内定义但不够）

| 概念 | 提及位置 | 问题 |
|------|---------|------|
| **Ralph Wiggum Loop** | `improving-deep-agents-with-harness.md` | 比喻性术语，无解释；raw 文件附有 ghuntley.com/ralph/ 链接未体现在 wiki |
| **Chroma Context Rot 研究** | `skill-issue-harness-engineering.md` | 引用"Chroma 研究测试 18 个模型"，无来源链接、无论文引用 |
| **Mutation testing** | `harness-engineering-for-coding-agent-users.md` | 提到"借助 Agent 构建成本降低而重获重视"，无概念解释 |
| **Ned Letcher** | `harness-engineering.md`、`harness-engineering-for-coding-agent-users.md` | 引用其"Ambient affordances"概念，但此人背景完全缺失 |
| **Harbor / Daytona** | `improving-deep-agents-with-harness.md` | 用于 Terminal Bench 实验编排，未加解释 |
| **xhigh / high（推理算力级别）** | `harness-engineering.md`、`improving-deep-agents-with-harness.md` | OpenAI 推理模型的算力档位，未解释含义与适用范围 |
| **Claude Agent SDK** | Rajasekaran 原始文章提及，用于构建 GAN 式架构 | wiki 中完全未体现，但这是 Anthropic 的产品 |

---

## 三、raw/ 中有内容但未摄入 wiki 的来源

发现 **3 个 raw 文件** 完全未出现在 log.md 或任何 wiki 文章中：

### 1. `raw/Components of A Coding Agent.md`
- **来源：** Sebastian Raschka (PhD), *Components of a Coding Agent* (2026-04-04)
- **URL：** https://magazine.sebastianraschka.com/p/components-of-a-coding-agent
- **内容简介：** 编码 Agent 的六大组成部分（工具、记忆、仓库上下文、提示缓存、长会话连续性等）；LLM / 推理模型 / Agent 三层关系的清晰类比
- **与现有 wiki 的关联：** 与 `agent-architecture.md` 高度互补，提供"组件视角"而非"模式视角"；可补充 Agent = 引擎 + 控制回路的框架级定义

### 2. `raw/Feedback Flywheel.md`
- **来源：** Rahul Garg (Thoughtworks 首席工程师), Martin Fowler Blog (2026-04-08)
- **URL：** https://martinfowler.com/articles/reduce-friction-ai/feedback-flywheel.html
- **内容简介：** 团队学习飞轮——将个人 AI 使用经验转化为团队共享基础设施的机制；四类信号（上下文信号、指令信号、...）；与 CE 的知识沉淀机制高度同构
- **与现有 wiki 的关联：** 是 `llm-wiki-pattern.md` 和 `compound-engineering.md` 的重要互补；从**团队协作**而非**个人知识库**的角度处理相同问题；`harness-engineering.md` 中 Thoughtworks 案例的原始完整来源之一

### 3. `raw/访谈｜Codex 团队如何用自己的产品构建产品——整个 Spec 只有 10 个要点.md`
- **来源：** @dotey 转述，Alexander Embiricos + Romain Huet 播客访谈 (2026-04-06)
- **URL：** https://x.com/dotey/status/2041056119183851930（原视频：youtube.com/watch?v=9qXc-THAvc0）
- **内容简介：** Codex 团队内部工程实践：spec 只有 10 个要点、不做中期路线图、设计师写代码量超工程师、50-100人团队只有 1 个 PM、PM 从"领导者"变为"填空人"
- **与现有 wiki 的关联：** 与 `agent-first-engineering.md` 形成直接对话（同样聚焦 OpenAI 工程实践，但角度从架构/技术转向团队/流程/文化）；GPT-5.2 Codex 2025年12月发布作为"可靠长时间独立工作"的模型能力门槛，可补充 `agent-architecture.md` 的时间背景

---

## 四、孤立条目（少/无入链）

| 文章 | 入链来源 | 问题 |
|------|---------|------|
| `superpowers-skills.md` | 仅 INDEX.md | `compound-engineering.md` 和 `harness-engineering.md` 多次提到 Superpowers，但均未使用 `[[superpowers-skills]]` 链接，只用了纯文本 "Superpowers" |

**建议修复：** 在 `compound-engineering.md` 的 "CE 与 Superpowers 的层次关系" 章节、`harness-engineering.md` 的 "Harness 层 vs Skill Pack 层" 章节，各补充一个 `[[superpowers-skills]]` 链接。

---

## 五、建议新写 3 篇文章

### 文章一：`wiki/context-management.md`（上下文工程）

**理由：** 上下文相关概念（Context Window、Context Compaction、Context Reset、Context Rot、上下文焦虑）散布于至少 5 篇文章，矛盾（矛盾①）的根源正是这些概念缺乏统一的"锚定页面"。同时，Rajasekaran 原文注脚提到了 Anthropic 的 *Effective Context Engineering for AI Agents* 博客（尚未摄入），这是一个明显的知识缺口。

**核心内容：**
- Context Window 的有限性与工程含义
- Compaction vs Context Reset：机制对比与选择准则
- Context Rot（上下文腐化）：Chroma 研究数据、Sub-agents 作为解法
- 上下文焦虑：历史案例与模型演化时间线（修复矛盾①的规范版本）
- 未来方向：自适应上下文管理

**关联：** `harness-engineering`、`harness-design-long-running-apps`、`effective-harnesses-long-running-agents`、`skill-issue-harness-engineering`

---

### 文章二：`wiki/agent-benchmark-landscape.md`（Agent 评估基准全景）

**理由：** `agent-evaluation.md` 聚焦评估*方法论*（单步/完整轮次/多轮），但对具体基准（Terminal Bench 2.0、SWE-bench Verified）的定义、区别、适用范围始终缺乏整合。多篇文章的数据（LangChain +13.7分、Opus 4.6 排名第5/33/59.6%）因缺少统一的基准背景而难以横向对比。

**核心内容：**
- Terminal Bench 2.0：89任务构成、Harbor/Daytona 运行基础设施、当前排行榜背景
- SWE-bench Verified：真实 GitHub Issue 修复、与 Terminal Bench 的场景差异
- 基准比较：代码生成 vs 终端任务 vs 系统任务
- 数据解读注意事项（时间点、Harness 配置、不同模型的横向可比性限制）

**关联：** `agent-evaluation`、`harness-engineering`、`improving-deep-agents-with-harness`、`tool-design`

---

### 文章三：`wiki/managed-agents-vs-local-harness.md`（本地 Harness vs 托管 Agent 决策框架）

**理由：** 这是 outputs/ 目录中两份报告（2026-04-08 和 2026-04-09 修订版）**连续推荐归档**的主题。`claude-managed-agents.md` 已建立"为什么本地 Harness 有局限"的论证，但缺乏实践者视角的**选择框架**：什么情况下继续投入本地 Harness、什么情况下迁移托管、如何设计混合架构。

**核心内容：**
- 核心张力：本地 Harness 的精细控制 vs 托管 Harness 的维护免除
- 马东锡洞见："本地 Harness 是徒劳的"的语境与限定条件
- 决策矩阵：任务类型、隐私要求、团队规模、迭代速度
- 混合架构模式：品牌/合规层（本地）+ 通用执行层（托管）
- 过渡策略：渐进式托管迁移路径

**关联：** `claude-managed-agents`、`harness-engineering`、`compound-engineering`、`agent-first-engineering`

---

## 六、其他小问题

1. **`claude-managed-agents.md` 引用了未摄入的来源：** 文章来源列表中包含"Anthropic Engineering Blog: *Scaling Managed Agents: Decoupling the brain from the hands*"，但该博文不在 raw/ 目录，也无对应 log 记录。实际内容来自 @dotey 的二手转述。建议在来源注中标注"原始博文未摄入，内容来自 @dotey 转述"。

2. **`tool-design.md` 的 Vercel 数据标注年份不精确：** 来源标注为"Vercel (2026)"，但 INDEX.md 中注明是"2026-04-09"，可统一为精确日期。

3. **`agent-evaluation.md` 中的 `vcr` 库标注：** 注释"Python: vcr；JS: Hono 代理"，Hono 通常被理解为 Web 框架而非录制回放工具，可能需要确认原始来源的描述是否准确。

---

## 归档说明

本次健康检查对 wiki 产生以下修正建议（按优先级）：

**立即修复：**
1. `harness-design-long-running-apps.md`：Opus 4.5 → Sonnet 4.5（矛盾①）
2. `harness-engineering.md`：LangChain 实验补充 GPT-5.2-Codex 标注（矛盾②）
3. `compound-engineering.md` + `harness-engineering.md`：补充 `[[superpowers-skills]]` 链接（孤立条目）
4. 统一 TerminalBench 命名

**计划摄入（3个未处理 raw 文件）：**
- `raw/Feedback Flywheel.md` → 建议映射到 `wiki/llm-wiki-pattern.md` + 新建 `wiki/feedback-flywheel.md`
- `raw/Components of A Coding Agent.md` → 更新 `wiki/agent-architecture.md`
- `raw/访谈｜Codex 团队如何用自己的产品构建产品.md` → 更新 `wiki/agent-first-engineering.md`

**建议新增文章：**
- `wiki/context-management.md`
- `wiki/agent-benchmark-landscape.md`
- `wiki/managed-agents-vs-local-harness.md`
