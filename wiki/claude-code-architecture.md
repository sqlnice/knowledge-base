# Claude Code 架构：六层系统与治理实践

Claude Code 不是一个聊天机器人——它是一个以**反复循环的代理过程**为核心的工程系统。@HiTw93 基于半年深度使用（两个账号、每月 40 刀的开销）总结出的六层架构框架，是目前最系统的 Claude Code 工程治理视角。

---

## 核心运行模型

```text
收集上下文 → 采取行动 → 验证结果 → [完成 or 回到收集]
     ↑                    ↓
  CLAUDE.md          Hooks / 权限 / 沙箱
  Skills             Tools / MCP
  Memory
```

卡住的地方几乎从来不是"模型不够聪明"，更多时候是：
1. 给了错误的上下文
2. 写出来了但根本没法判断对不对
3. 没法撤回

---

## 六层系统框架

Claude Code 可以拆成六层理解：

| 层级 | 内容 | 常见失衡症状 |
|------|------|------------|
| **上下文层** | CLAUDE.md、Skills、Memory | 写太长 → 上下文先污染自己 |
| **工具层** | Tools、MCP | 堆太多 → 模型选不清楚 |
| **控制层** | Hooks、权限、沙箱 | 没设计 → 自动化失控 |
| **执行层** | Subagents 并行 | 到处开 → 状态漂移 |
| **验证层** | Verifier 闭环 | 跳过 → 出问题不知道在哪里 |
| **缓存层** | Prompt Caching 架构 | 破坏前缀 → 成本暴增 |

---

## 核心概念边界

| 概念 | 作用 | 何时使用 |
|------|------|---------|
| **Tool/MCP** | 给 Claude 新的动作能力 | 需要与外部系统交互 |
| **Skill** | 给 Claude 一套工作方法 | 封装工作流和领域知识 |
| **Subagent** | 隔离执行环境 | 大量探索、并行研究 |
| **Hook** | 强制约束和审计 | 确定性逻辑、阻断 |
| **Plugin** | 跨项目分发 | 团队分发 Skills/Tools |

---

## 上下文工程：最重要的系统约束

详见 [[context-engineering]]。Claude Code 特有的关键实践：

### 上下文分层

```text
始终常驻    → CLAUDE.md：项目契约 / 构建命令 / 禁止事项
按路径加载  → rules：语言 / 目录 / 文件类型特定规则  
按需加载    → Skills：工作流 / 领域知识
隔离加载    → Subagents：大量探索 / 并行研究
不进上下文  → Hooks：确定性脚本 / 审计 / 阻断
```

### 1M 上下文与会话管理

Claude Code 的上下文窗口已从 200K 升级至 **1M tokens**。更大的窗口允许更长的自主运行，但也带来 context rot 风险（~300-400k tokens 处开始退化）。每轮操作结束后，用户面临五种分支操作选择：Continue / Rewind / /clear / /compact / Subagent。详见 [[context-engineering]] 的"会话管理：五种分支操作"一节。

**核心规则**：新任务 → 新会话（/clear）；错误路径 → Rewind 而非纠正；主动 `/compact` + 描述优于被动 autocompact。

### Plan Mode 的工程价值

Plan Mode 把探索和执行拆开：
- 探索阶段以只读操作为主
- 确认方案后再执行，避免在错误假设上越跑越偏
- **进阶玩法**：开一个 Claude 写计划，再开一个 Codex 以"高级工程师"身份审计划，让 AI 审 AI

---

## Skills 设计原则

### 好 Skill 的标准
- description 描述"**何时该用我**"（路由条件），不是"我是干什么的"（功能说明）
- 有完整步骤、输入、输出和停止条件
- 正文只放导航和核心约束，大资料拆到 supporting files
- 有副作用的 Skill 需要显式设置 `disable-model-invocation: true`

### 三种 Skill 类型（实战案例来自 Kaku 项目）

**检查清单型（质量门禁）**
```yaml
name: release-check
description: Use before cutting a release to verify build, version, and smoke test.
```

**工作流型（标准化操作，含回滚步骤）**
```yaml
name: config-migration
description: Migrate config schema. Run only when explicitly requested.
disable-model-invocation: true
```

**领域专家型（封装决策框架）**
```yaml
name: runtime-diagnosis
description: Use when kaku crashes, hangs, or behaves unexpectedly at runtime.
```

### Auto-invoke 频率策略

- 高频（>1次/会话）→ 保持 auto-invoke，优化描述符
- 低频（<1次/会话）→ disable-auto-invoke，手动触发
- 极低频（<1次/月）→ 移除 Skill，改为 AGENTS.md 文档

---

## Hooks：把确定性逻辑收回来

Hooks 的本质是把不能交给 Claude 临场发挥的事情，重新收回到确定性流程里。

**适合放到 Hooks 的**：
- 阻断修改受保护文件
- Edit 后自动格式化/lint/轻量校验
- SessionStart 后注入动态上下文（Git 分支、环境变量）
- 任务完成后推送通知

**不适合**：复杂语义判断、长时间运行的业务流程、需要多步推理的决策（这些放到 Skill 或 Subagent）

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit", "pattern": "*.rs",
      "hooks": [{"type": "command", "command": "cargo check 2>&1 | head -30"}]
    }],
    "Notification": [{"type": "command", "command": "osascript -e 'display notification \"Task completed\"'"}]
  }
}
```

**重要**：务必限制 Hook 输出长度（`| head -30`），避免 Hook 输出本身污染上下文。

### CLAUDE.md + Skill + Hook 三层叠加

- **CLAUDE.md**：声明"提交前必须通过测试和 lint"
- **Skill**：告诉 Claude 在什么顺序下运行测试、如何看失败、如何修复
- **Hook**：对关键路径执行硬性校验，必要时阻断

三层少任何一层都有漏洞。

---

## Subagents：隔离比并行更重要

Subagent 最大的价值**不是并行**，而是**隔离**：扫代码库、跑测试、做审查这类会产生大量输出的事，交给 Subagent 做，主线程只拿摘要。

Claude Code 内置三种：
- **Explore**：只读扫库，默认跑 Haiku 省成本
- **Plan**：规划调研
- **General-purpose**：通用

**配置约束**（必须显式设置）：
- `tools / disallowedTools`：限定能用什么工具
- `model`：探索用 Haiku/Sonnet，重要审查用 Opus
- `maxTurns`：防止跑飞
- `isolation: worktree`：需要动文件时隔离文件系统

**反模式**：子 Agent 权限和主线程一样宽（隔离失去意义）；输出格式不固定（主线程拿到没法用）；子任务之间强依赖（改用 Orchestrator-Workers）

---

## Prompt Caching：整个架构的核心

> "Claude Code 的整个架构都是围绕 Prompt 缓存构建的，高命中率不光省钱，速率限制也会松很多。"

**Prompt 顺序设计**（利于缓存）：
1. System Prompt → 静态，锁定
2. Tool Definitions → 静态，锁定
3. Chat History → 动态，在后面
4. 当前用户输入 → 最后

**会话中途不要切换模型**：缓存是模型唯一的。如果已和 Opus 对话 100K tokens，切换到 Haiku 实际比继续用 Opus 更贵（需要为 Haiku 重建缓存）。

**Compaction 实现**：触发时开一个 fork 调用，把完整对话历史喂给模型加上"Summarize this conversation"，这一步命中缓存所以只需 1/10 的价格，原来几十轮对话替换为 ~20k tokens 摘要。

---

## 验证闭环：没有 Verifier 就没有工程上的 Agent

"Claude 说完成了"没有意义，需要能知道做没做对、出了问题能退回来、过程能查。

**验证层级**：
- **最低层**：命令退出码、lint、typecheck、unit test
- **中间层**：集成测试、截图对比、contract test、smoke test
- **更高层**：生产日志验证、监控指标、人工审查清单

判断标准：假如一个任务你说不清楚"Claude 怎么才算做对了"，它大概率不适合直接让 Claude 自动完成。

---

## 如何写好 CLAUDE.md

CLAUDE.md 是**你和 Claude 之间的协作契约**，不是团队文档，不是知识库。

**应该放**：
- 怎么 build、test、运行（最核心）
- 关键目录结构与模块边界
- 代码风格和命名约束
- 不明显的环境坑
- 绝对不能干的事（NEVER 列表）
- 压缩时必须保留的信息（Compact Instructions）

**不该放**：大段背景介绍、完整 API 文档、空泛原则、Claude 读仓库即可推断的信息、大量低频知识（这些放 Skills）

**使用技巧**：每次纠正 Claude 的错误后，让它自己更新 CLAUDE.md：
> "Update your CLAUDE.md so you don't make that mistake again."

---

## 工程布局参考

```plaintext
Project/
├── CLAUDE.md
├── .claude/
│   ├── rules/
│   │   ├── core.md        # 全局规则
│   │   ├── config.md      # 配置文件规则
│   │   └── release.md     # 发布规则
│   ├── skills/
│   │   ├── runtime-diagnosis/
│   │   ├── config-migration/
│   │   ├── release-check/
│   │   └── incident-triage/
│   ├── agents/
│   │   ├── reviewer.md
│   │   └── explorer.md
│   └── settings.json
└── docs/
    └── ai/
        ├── architecture.md
        └── release-runbook.md
```

---

## Claude Code 使用三阶段

1. **阶段一（新手）**："这个功能怎么用"，把它当 ChatBot 用
2. **阶段二（进阶）**：发现卡住不是模型问题，开始配置 CLAUDE.md 和 Skills
3. **阶段三（工程化）**：关注点变成"怎么让 Agent 在约束下自己跑起来"

---

## 常见反模式

- 系统提示当知识库（越来越长，关键规则被忽略）
- 工具数量失控（频繁选错工具）
- 验证闭环缺失（Agent 说完成但没法验证）
- Subagent 权限过宽（状态漂移）
- 约束靠期望不靠机制（CLAUDE.md 规则被当没看见）

---

## 关联主题

- [[context-engineering]] — 上下文工程详解（分层、压缩、Prompt Caching）
- [[harness-engineering]] — Harness 工程综合，与本文主题互补
- [[skills-classification]] — Anthropic 内部 Skills 的 9 种分类与编写技巧
- [[tool-design]] — 工具设计原则，对应本文工具层
- [[agent-architecture]] — 编排模式，对应 Subagents 使用
- [[superpowers-skills]] — Superpowers 技能库的设计原则
- [[coding-agent-components]] — Raschka 六组件框架是本文六层系统的互补视角（外部视角 vs 内部治理视角）

---

## 来源

- @HiTw93: *你不知道的 Claude Code：架构、治理与工程实践* (2026-03-12)
  - `raw/你不知道的 Claude Code：架构、治理与工程实践.md`
  - https://x.com/HiTw93/status/2032091246588518683
  - 配套工具：[tw93/claude-health](https://github.com/tw93/claude-health)（配置健康检查 Skill）
- Thariq Shihipar / Anthropic: *Using Claude Code: Session Management & 1M Context* (2026-04-16)
  - `raw/claude-code-session-management-1m-context/README.md`
  - 贡献：1M 上下文升级、五种分支操作决策框架
