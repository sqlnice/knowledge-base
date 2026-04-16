# Compound Engineering（CE）

Compound Engineering 是一个面向 Agent 工程的框架，核心理念是"每次开发都让下一次更容易"。它通过**多代理并行 code review** 和**知识沉淀机制**补足 Harness 层框架（如 Superpowers）的能力盲区——后者管纪律，CE 管能力。

**来源：** Lex 陆徐洲 - *CE + Superpowers 三模型实测：Opus 4.6 / Kimi K2.5 / GLM-5 工程化实践对比* (2026-04-02)

---

## CE 与 Superpowers 的层次关系

两者常被对比，但定位不同，不构成替代（Superpowers 技能库详情见 [[superpowers-skills]]）：

| 层次 | 代表框架 | 约束方式 | 核心能力 |
|------|---------|---------|---------|
| **Harness 层** | [[superpowers-skills\|Superpowers]] | hooks 强制执行，模型无法绕过 | 工程纪律（TDD、brainstorming、流程约束） |
| **Skill Pack 层** | CE | prompt 级别建议，模型理论上可不听 | 多代理 review、知识沉淀 |

**组合策略（实测有效）：**

| 阶段 | 工具 |
|------|------|
| 需求探索 | Superpowers brainstorming |
| 技术计划 | CE plan |
| 代码实现 | Superpowers TDD |
| 代码审查 | CE review |
| 知识沉淀 | CE compound |
| 流程约束 | `claude.md` |

---

## 核心机制一：多代理并行 Review

`/ce:review` 启动 **12 个子代理**，从安全、性能、架构、可维护性等多维度并行审查代码。

- 与 [[agent-architecture]] 中的并行化（Parallelization）模式一致：同一任务多实例并行 + 投票/聚合
- 弥补了 TDD 只覆盖功能正确性、无法捕捉安全漏洞和架构问题的盲区

**成本注意：** 12 代理并行消耗大量 token，单次 review 费用显著。不适合小任务和 bug 修复场景。

---

## 核心机制二：知识沉淀（Compound）

`/ce:compound` 启动 **5 个子代理**，自动提取本轮开发中的：
- 踩过的坑（anti-patterns）
- 使用的模式（patterns）
- review 关键发现

结构化存入 `docs/solutions/` 目录下，格式为 Markdown（如 `fastapi-chromadb-production-patterns.md`）。

### 知识复用：learnings-researcher

进入下一轮 plan 阶段时，CE 的 **learnings-researcher 子代理**自动搜索 `docs/solutions/`，将历史经验注入当前计划文档：

- 直接引用已知问题："ChromaDB 非单例、filename 未做 path traversal 清理"
- 新模块主动采用已验证的修复模式（如单例模式）
- 在"不在范围内"部分明确标注历史技术债

> "不是 AI 变聪明了，是知识沉淀机制在工作。"

这一机制与 [[llm-wiki-pattern]] 高度同构：二者都在将一次性的探索成果持久化为可复用的结构化知识，区别在于作用域（代码仓库 vs 知识库）。

---

## 模型适配性实测

在相同 CE + Superpowers 工作流下，三个模型表现差异显著：

### Opus 4.6
- **brainstorming**：从全局到局部，收窄至可执行边界条件
- **plan**：有明确风险分析、分阶段实施路径和回退策略
- **CE review/compound**：完整执行，指令遵循稳定
- **问题**：token 消耗高，尤其 12 代理并行阶段

### Kimi K2.5
- **brainstorming**：思路接近 Opus，能问全局性问题
- **架构设计**：质量不错
- **CE 技能执行**：**自行跳过** plan review 和 code review，需手动显式触发（`/ce:review`）
- **结论**：推理模式近 Opus，但指令遵循是瓶颈

### GLM-5
- **brainstorming**：从局部到整体（先技术选型，再业务逻辑）——与 Opus/Kimi 方向相反
- **CE 技能执行**：指令遵循明显优于 Kimi，plan review 和 code review 都按要求执行
- **设计深度**：弱于 Opus，风险分析和架构层次感不足
- **结论**：纪律性强但规划深度有限

### 对 Harness 的关键启示

**指令遵循能力是 Skill Pack 层的隐性前提。** CE 作为 prompt 级约束框架，依赖模型自愿遵守 skill 指令。当模型（如 Kimi）跳过 skill 时，Skill Pack 层的工程约束完全失效——这正是 Harness 层（Superpowers，通过 hooks 强制执行）存在的原因。

---

## 成本与模型分工策略

CE 光安装不使用就消耗约 **36k token**。多代理并行阶段费用显著。实用策略：

| 场景 | 推荐模型 |
|------|---------|
| brainstorming、TDD 等单代理阶段 | Kimi K2.5 / GLM-5（便宜、延迟低、国内直连） |
| CE 多代理 review、知识沉淀 | Opus 4.6（深度和指令遵循均衡） |
| 小任务、bug 修复 | 无需走 CE 全流程 |

---

## 关联主题

- [[harness-engineering]] — CE（Skill Pack 层）与 Superpowers（Harness 层）的互补关系；指令遵循是 Skill Pack 层的前提
- [[agent-architecture]] — `/ce:review` 的12代理并行是并行化（Parallelization）模式的典型实现
- [[agent-evaluation]] — 多代理并行 review 是 Inferential Sensor 的大规模实例
- [[llm-wiki-pattern]] — `/ce:compound` 的知识沉淀机制与 LLM Wiki 的 Ingest 操作同构
- [[agent-first-engineering]] — `docs/solutions/` 目录是"代码仓库即记录系统"原则的具体实现
- [[harness-design-long-running-apps]] — GAN 式 Generator-Evaluator 与 `/ce:review` 多代理并行审查思路同源；都将评估独立出来提升质量
