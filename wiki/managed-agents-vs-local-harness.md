# 本地 Harness vs 托管 Agent：决策框架

本地 Harness 和 Claude Managed Agents 代表了两种截然不同的 Agent 基础设施哲学：一种是"自建控制权"，一种是"托管最优解"。随着 Anthropic 于 2026 年 4 月推出 Managed Agents，团队需要在两者之间做出明智选择——或者设计混合架构。

> "本地的 Harness 是徒劳的，因为随着模型迭代把问题本身解决，针对旧模型局限而精心设计的 harness 便失去了存在的意义。" — 马东锡 (@dongxi_nlp)

---

## 核心对比

| 维度 | 本地 Harness | Claude Managed Agents |
|------|------------|----------------------|
| 运行位置 | 用户本地 / 自有云 | Anthropic 云端 |
| 基础设施 | 自行搭建和维护 | 开箱即用 |
| Harness 维护 | 团队负责，随模型升级手动迭代 | Anthropic 负责，随模型自动优化 |
| 可定制程度 | 完全可控 | 受限于 Managed Agents 接口 |
| 合规与数据主权 | 数据不离本地 | 数据流经 Anthropic 云端 |
| 启动成本 | 较高（需设计、实现、调试）| 极低（按需启用）|
| 上线速度 | 取决于团队 Harness 工程能力 | 一周内可上线（如 Rakuten 案例）|
| 模型升级后的 Harness 迭代 | 必须人工重新评估和更新 | Anthropic 自动完成 |
| 定价模型 | 自有基础设施成本 | $0.08/会话小时 + 标准 Token + $10/千次网页搜索 |

---

## 本地 Harness 的价值与局限

### 价值所在

**完全的定制控制权：**
- 可以针对特定业务场景深度优化（Build-Verify 循环、Loop 检测、推理三明治等）
- 可以集成私有工具、内网系统、专有数据
- 工作流设计完全自主，不受任何平台限制

**数据安全与合规：**
- 数据全程不离本地环境
- 满足金融、医疗、政府等强合规场景
- 可自行选择基础设施和地域

**OpenAI Harness Engineering 极端案例：** 3 名工程师、5 个月、近百万行代码、约 1,500 个 PR，传统开发速度的 10 倍。本地 Harness 在高度定制场景下可产生极高效率——前提是团队有完备的 Harness 工程能力。

### 核心局限：Harness 的"技术债务半衰期"

**马东锡洞见的深层含义：**

每个 Harness 组件都编码了一个假设："模型自己无法可靠地做到这件事"。随着模型迭代，这些假设会相继失效：

| Harness 组件 | 当时解决的问题 | 模型升级后的命运 |
|-------------|-------------|---------------|
| Context Reset（上下文重置）| Claude Sonnet 4.5 接近极限时"焦虑" | Opus 4.6 发布后焦虑消失，补丁反成累赘 |
| Sprint 分解合同 | 旧模型无法持续长任务 | Opus 4.6 天然支持，Sprint 合同被彻底移除 |
| 复杂 Loop 检测 | 旧模型频繁陷入单点循环 | 新模型自主跳出能力提升 |

**结论：** 本地 Harness 存在自然的技术债务半衰期——每次主力模型升级都需要重新评估和精简。Böckeler 的"Harness 生命周期原则"明确要求：每个 Harness 组件都应记录"这个组件解决了模型的哪个局限"，当该局限不再存在时，主动废弃该组件。

### 模型过拟合训练 Harness 的风险

HumanLayer 发现的反直觉现象：

- Codex 模型与 `apply_patch` 工具深度耦合，在不同 Harness 中反而降分
- Claude Opus 4.6 在 Claude Code 原生 Harness 中排第 33，在自定义 Harness 中排第 5

模型可能**过拟合其训练 Harness**——这意味着本地 Harness 与模型的适配程度，会显著影响实际效果。

---

## Claude Managed Agents 架构优势

### 大脑/手/记忆分离

Anthropic 将 Agent 系统拆分为三个独立组件，使各部分可独立演进：

```
大脑（Brain）             手（Hands）            记忆（Memory）
Claude + 调度框架   ←→   沙盒 + 工具        ←→   会话日志（独立存储）
                                             
各组件独立部署：任一挂掉不影响其他；一个大脑可把手交给另一个大脑（多 Agent 基础）
```

**快：** 按需启动沙盒，首次响应中位延迟降 60%（极端情况降 >90%）

**安全：** 凭证存在沙盒外的安全保险箱，AI 全程不经手凭证
- Git 仓库：代码初始化时克隆好，Token 对 AI 不可见
- Slack/Jira 等：通过 MCP 协议接入，代理层取凭证，AI 不接触

**灵活：** 大脑不关心手是什么；多个大脑可共享同一组手；支持多 Agent 协作

### Anthropic 最了解模型

Managed Agents 的核心价值主张：

1. Anthropic 知道模型的所有局限（包括不公开的）
2. 可以在模型升级的同时同步优化 Harness——用户无感知
3. 将"Harness 工程"本身作为服务出售（如同 AWS 将运维能力商品化）

这正是马东锡洞见的正面推论：**如果本地 Harness 会因模型升级而过时，那么让最了解模型的团队来维护 Harness 才是最优解。**

### 典型上线案例

| 企业 | 场景 | 亮点 |
|------|------|------|
| Rakuten | 各部门专项 Agent，Slack/Teams 接任务 | 每个 Agent **一周内上线** |
| Sentry | Seer 找根因 → Claude 写补丁开 PR | 省掉自建基础设施运营开销 |
| Atlassian | Jira 内直接把任务分配给 Claude | 接进现有工作流 |
| General Legal | 临时动态生成查询工具 | 开发时间缩短 10 倍 |

---

## 决策框架

### 选择本地 Harness 的场景

- ✅ **强合规要求**：金融、医疗、政府——数据不可流出本地
- ✅ **深度定制需求**：需要接入私有系统、专有工具、内网服务
- ✅ **已有成熟 Harness 工程团队**：具备系统设计、调试、迭代能力
- ✅ **高度专业化任务**：通用托管 Harness 不足以覆盖特定业务流
- ✅ **成本可控需求**：大量高频任务，按时计费不可预测

### 选择 Managed Agents 的场景

- ✅ **快速上线**：一周内把 Agent 产品推给用户
- ✅ **通用工作流**：代码审查、Jira/Slack 集成、bug 修复等标准任务
- ✅ **无 Harness 工程能力**：团队规模小或缺乏相关经验
- ✅ **事件触发型 Agent**：Sentry 类场景——自动发现 bug → 开 PR
- ✅ **任务类型变化快**：不想跟着每次模型升级手动迭代 Harness

### 决策矩阵

| 因素 | 本地 Harness | Managed Agents |
|------|:-----------:|:--------------:|
| 数据主权要求（必须在本地）| ✅ 必须 | ❌ 不行 |
| 需要快速上线（<1 周）| ❌ 较慢 | ✅ 优先 |
| 有专业 Harness 工程团队 | ✅ 可行 | 可作备选 |
| 通用工作流（代码/Jira/Slack）| 可行 | ✅ 优先 |
| 任务需深度定制 | ✅ 优先 | ❌ 受限 |
| 成本完全可预测 | ✅ 优先 | 需评估 |
| 希望免于 Harness 维护负担 | ❌ 需自维护 | ✅ 优先 |

---

## 混合架构策略

实践中，两种模式不是非此即彼：

### 混合模式一：托管编排 + 本地执行

- Managed Agents 负责任务分发和调度（"大脑"）
- 本地工具/沙盒负责执行（"手"）
- 适合：合规要求数据不出本地，但希望减少 Harness 维护负担

### 混合模式二：分场景双轨制

- 核心业务流（强合规、高度定制）→ 本地 Harness
- 通用辅助任务（代码审查、文档生成、Slack/Jira 集成）→ Managed Agents
- 适合：有既有本地 Harness 投资，同时希望快速扩展新用例

### 混合模式三：托管原型 + 本地生产

- 先用 Managed Agents 快速验证 Agent 可行性（低成本探索）
- 验证后按需迁移到本地以获得更精细控制
- 适合：不确定 Agent 价值时的探索阶段

---

## 历史视角：AWS 的前车之鉴

Managed Agents 走的是 **AWS 商品化基础设施的老路**：

1. 早期公司自建数据中心（= 本地 Harness）
2. AWS 出现，提供标准化托管（= Managed Agents）
3. 大多数企业最终选择托管——**基础设施从来不是核心竞争力**

反例同样有效：Netflix 自建 CDN，因为流媒体分发是其核心竞争力。同理，如果 Harness 工程本身是你的差异化能力（如 LangChain 做评测、Cursor 做 AI IDE），自建仍然值得。

---

## 关联主题

- [[claude-managed-agents]] — Claude Managed Agents 详细架构、定价、典型用例、凭证安全边界
- [[harness-engineering]] — Harness 工程综合：本地 Harness 的设计原则、最佳实践和生命周期
- [[agent-first-engineering]] — OpenAI 本地 Harness 的极端实践（百万行代码案例）
- [[harness-design-long-running-apps]] — Rajasekaran 的 Sprint 合同和 Harness 精简（"模型越强，Harness 越薄"的量化案例）
- [[mcp]] — MCP 在 Managed Agents 凭证代理中的核心角色
- [[context-engineering]] — 上下文管理是两种模式共同面对的核心挑战
- [[agent-benchmark-landscape]] — SWE-bench 等评估基准数据揭示了模型在不同 Harness 中的性能差异，支持"模型过拟合训练 Harness"的观察

---

## 来源

- @dotey: *Anthropic 今天发了一个新产品，可能会让一批做 AI 智能体基础设施的团队失业* (2026-04-09)
  - `raw/Anthropic 今天发了一个新产品，可能会让一批做 AI 智能体基础设施的团队失业.md`
- Anthropic Engineering Blog: *Scaling Managed Agents: Decoupling the brain from the hands*
- Martin Fowler Blog (Birgitta Böckeler): *Harness Engineering for Coding Agent Users* (2026-04-02)
  - `raw/Harness Engineering for Coding Agent Users.md`
- OpenAI (Ryan Lopopolo): *Harness Engineering: Leveraging Codex in an Agent-First World* (2026-02-11)
  - `raw/Harness Engineering Leveraging Codex in an Agent-First World.md`
- Anthropic / Rajasekaran: *Harness Design for Long-Running Application Development* (2026-04-08)
  - `raw/Harness Design for Long-Running Application Development.md`
- HumanLayer (Kyle): *Skill Issue: Harness Engineering for Coding Agents* (2026-03-12)
  - `raw/Skill Issue Harness Engineering for Coding Agents.md`
