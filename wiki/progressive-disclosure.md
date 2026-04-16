# 渐进式披露（Progressive Disclosure）

渐进式披露是一种信息架构设计原则：不在起点暴露全部信息，而是从小而稳定的入口开始，将用户（或 Agent）引导至下一层查找更深层信息。在 Agent 工程中，这一原则成为上下文管理的核心设计策略：AGENTS.md 只作目录，Skills 按需加载，详细内容分散在子文件中——以此对抗上下文窗口稀缺和 Context Rot。

---

## 起源：信息架构领域

渐进式披露（Progressive Disclosure）最早由认知心理学家 John M. Carroll 和 Mary Beth Rosson 于 1987 年提出，后被广泛应用于 UX/UI 设计：先展示核心功能，隐藏高级选项，降低用户认知负担。

在 Agent 工程中，这一原则以完全不同的形态复活——驱动力不是用户体验，而是**上下文窗口（Context Window）的稀缺性**和 Transformer 注意力机制的信噪比。

---

## 在 Agent 工程中的核心应用

### 三层递进结构

```
AGENTS.md / CLAUDE.md
    │   约 100 行，只作目录/地图，不放知识
    │   → "如需了解 X，请参见 docs/X.md"
    │   → "如需部署，激活 Skills/deploy"
    │
Skills 描述符清单（系统提示中常驻）
    │   每个 Skill 只有一行 description（路由条件）
    │   → 常驻于系统提示，不占主要 token
    │
Skill 内容 + 子文件（按需注入）
        完整的 SKILL.md + runbook、示例、脚本
        → 仅在 Agent 判断"需要该 Skill"时才注入上下文
```

### 为什么 Agent 工程需要渐进式披露

**上下文窗口是稀缺资源。** 以 Claude Code 的 200K 上下文为例，固定开销（系统指令、MCP 工具定义、Skills 描述符）就可能消耗 15-30K tokens。如果把所有知识都塞进系统提示，会：

1. 挤占任务本身的可用空间
2. 稀释重要规则的注意力权重（"当一切都重要时，一切都不重要"）
3. 导致系统提示腐烂——成为陈旧规则的坟场，Agent 无法判断哪些有效

**渐进式披露的解法**：只让当前任务所需的知识出现在上下文中。

---

## ETH Zurich 研究的实证支撑

138 个 agentfile 测试（来源：HumanLayer 整理）：

| agentfile 类型 | 效果 |
|--------------|------|
| LLM 自动生成 | **降低**性能，增加 20%+ token 消耗 |
| 人工撰写（包含过多条件规则、目录列表）| 仅提升约 4% |
| 人工撰写（精简 + 渐进式披露）| 效果最好 |

包含过多条件逻辑、无关上下文的 agentfile 没有帮助。渐进式披露——只在 AGENTS.md 放导航，详细内容放子文件——是少数真正起效的实践。

---

## 实现机制：三种技术形态

### 形态一：AGENTS.md 目录化

```
AGENTS.md           # ~100 行，只放目录
├── "如需了解认证系统，见 docs/design-docs/auth.md"
├── "如需了解部署流程，激活 Skills/deploy"
└── "如需了解数据库规范，见 docs/references/db-schema.md"
```

关键设计：AGENTS.md 不承载知识，只承载导航。专职 linter 和 CI 作业验证文档更新状态、是否交叉链接、结构是否正确。"doc-gardening" Agent 定期扫描过时文档并发起修复 PR。

### 形态二：Skills 描述符 vs 内容分离

```typescript
// 系统提示只包含描述符（路由条件）
const systemPrompt = `
可用 Skills：
- deploy: Use for production deployment workflows
- code-review: Use for PR reviews focusing on correctness
- incident-triage: Use when diagnosing production issues
`;

// 触发后才注入完整内容
async function loadSkill(name: string): Promise<string> {
  return fs.readFile(`./skills/${name}/SKILL.md`, "utf-8");
  // Skill 目录下还有 runbook.md、scripts/、examples/
}
```

Claude Code 通过 `defer_loading: true` 标记实现工具延迟加载，保持 Prompt Cache 前缀稳定的同时支持大量工具。

### 形态三：Skill 内部的递归披露

Skill 本身也可以分层，Agent 先读 SKILL.md，再按需决定是否深入子文件：

```
.claude/skills/incident-triage/
├── SKILL.md          # 核心约束和骨架（激活时加载）
├── runbook.md        # 详细运维步骤（Agent 按需读取）
├── examples.md       # 历史案例（Agent 按需读取）
└── scripts/
    └── collect-context.sh  # Agent 发现后按需执行
```

这一递归结构使 Skills 不只是 Markdown 文件，而是完整的知识+工具包：Agent 从入口按需深入，从不一次全量加载。

---

## 与 Context Rot 防治的关系

**Context Rot**（上下文腐败）是 Agent 系统最常见的隐性失效模式：随着对话进行，不相关内容积累，导致决策质量下降。渐进式披露是防治 Context Rot 的**预防性机制**：

| Context Rot 来源 | 渐进式披露的应对 |
|----------------|--------------|
| 系统提示越来越长 | AGENTS.md 只放导航，知识放子文件 |
| 工具定义太多（MCP）| 按需加载 MCP 工具，精简常驻工具集 |
| Skill 内容全量加载 | 描述符常驻，完整内容触发后注入 |
| 子任务探索结果污染主线 | Sub-agent 隔离（上下文防火墙）|

---

## Cursor 中的对应实践

Effective Cursor 框架独立发展出了相同的设计结论：

- **Rules**：极简（<200 行），只放项目特有的强制规范
- **Memory 系统**（`.memory/` 目录）：按需读取的业务域知识
- **推荐数量**：每个会话最多 3 条规则（1 全局 + 1-2 文件匹配），"优化模型注意力"

Rules vs Skills 的边界正是渐进式披露的体现：Rules 常驻，Skills 按需。两者是互补关系，不是替代关系：**精简的 Rules + 全面的 Skills = 优化上下文窗口效率。**

---

## description 字段：渐进式披露的路由机制

Skills 描述符能够实现按需加载，关键在于 description 字段承担了路由条件的角色：

```yaml
# ❌ 功能说明（无法路由）
description: "This skill helps you review code changes in Rust projects."

# ✅ 触发条件（路由条件）
description: "Use for PR reviews with focus on correctness."
```

Claude Code 启动时构建所有可用 Skills 及其描述的清单，用于判断"这个请求有没有对应的 Skill？"—— description 是轻量化的常驻索引，Skill 内容是按需注入的知识体。

---

## 常见反模式

| 反模式 | 症状 | 修复方向 |
|--------|------|---------|
| 系统提示当知识库 | AGENTS.md 越来越长，重要规则被忽略 | 只留导航，知识移 Skills/docs |
| Skill 全量加载 | 所有 Skills 内容都出现在系统提示 | 改为描述符常驻 + 内容按需 |
| LLM 自动生成 agentfile | 臃肿、有条件逻辑、性能反降 | 人工精心撰写，Less is more |
| 没有子文件层 | SKILL.md 长达数百行 | 拆分为 SKILL.md + runbook + examples |
| 约束靠文档不靠机制 | 规则在 AGENTS.md 里，Agent 选择性遵守 | 改用工具验证/Linter/Hook |

---

## 关联主题

- [[context-engineering]] — Context Rot 防治的底层原理；五层上下文分层架构；Skills 按需加载技术实现
- [[skills-classification]] — Skills 的九种类型；description 字段作为路由条件；文件系统与渐进式披露
- [[skill-issue-harness-engineering]] — HumanLayer 的 AGENTS.md 原则和 Skills 渐进式披露实践；ETH Zurich 研究
- [[agent-first-engineering]] — OpenAI 的目录式 AGENTS.md 实践；doc-gardening Agent
- [[effective-cursor]] — Cursor 的 Rules vs Skills 设计；每会话 3 条规则上限
- [[harness-engineering]] — 六大配置面中 AGENTS.md 和 Skills 的整体视角

---

## 来源

- OpenAI (Ryan Lopopolo): *Harness Engineering: Leveraging Codex in an Agent-First World* (2026-02-11) — "渐进式披露（Progressive Disclosure）"定义
  - `raw/Harness Engineering Leveraging Codex in an Agent-First World.md`
- HumanLayer (Kyle): *Skill Issue: Harness Engineering for Coding Agents* (2026-03-12) — Skills 渐进式披露、AGENTS.md 原则、ETH Zurich 研究
  - `raw/Skill Issue Harness Engineering for Coding Agents.md`
- Thariq Shihipar (Anthropic): *构建 Claude Code 的经验：我们如何使用 Skills* (2026-03-18) — Skills 分类、description 路由、文件系统递归
  - `raw/构建 Claude Code 的经验：我们如何使用 Skills.md`
- Cyronlee 及团队: *Effective Cursor* (2026-04-10) — Rules vs Skills 边界、模型注意力优化
  - `raw/effective-cursor.md`
- @HiTw93: *你不知道的 Claude Code：架构、治理与工程实践* (2026-03-12) — Skills 按需加载技术实现；`defer_loading: true`
  - `raw/你不知道的 Claude Code：架构、治理与工程实践.md`
