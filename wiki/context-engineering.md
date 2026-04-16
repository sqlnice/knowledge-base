# 上下文工程（Context Engineering）

上下文工程是指精心设计和管理输入给 LLM 的上下文信息，以最大化模型的输出质量和系统稳定性。与"提示工程"不同，上下文工程关注的是整个信息架构——什么时候加载什么、如何分层、如何压缩、如何维护稳定性——而不只是单条提示的措辞。

> "问题通常不是上下文窗口不够长，而是信息密度不对：偶尔用的东西每次都加载进来，稳定的规则和动态的状态混在一起，模型能看到的内容越来越多，但真正有用的部分越来越难被注意到。" — @HiTw93

---

## 核心问题：Context Rot

**Context Rot**（上下文腐败）是 Agent 系统最常见的隐性失效模式：

- Transformer 注意力复杂度为 O(n²)，上下文越长，关键信号越容易被噪声稀释
- 无关内容一旦占到上下文的大头，Agent 的决策质量明显下滑
- 很多看起来像"模型能力不足"的问题，可以追溯到上下文组织不当

---

## 上下文实际成本构成

以 Claude Code（200K 上下文）为例，并非所有空间都可用：

```text
200K 总上下文
├── 固定开销 (~15-20K)
│   ├── 系统指令: ~2K
│   ├── 所有启用的 Skill 描述符: ~1-5K
│   ├── MCP Server 工具定义: ~10-20K  ← 最大隐形杀手
│   └── LSP 状态: ~2-5K
│
├── 半固定 (~5-10K)
│   ├── CLAUDE.md / AGENTS.md: ~2-5K
│   └── Memory: ~1-2K
│
└── 动态可用 (~160-180K)
    ├── 对话历史
    ├── 文件内容
    └── 工具调用结果
```

**MCP 工具定义的隐形成本**：一个典型 MCP Server 包含 20-30 个工具定义，每个约 200 tokens，合计 4,000-6,000 tokens；接 5 个 Server，固定开销就达 25,000 tokens（12.5%）。（注：工具 schema 大小差异极大——GitHub MCP 有 93 个工具，schema 本身实测约 55,000 token；200 tokens 是小型 Server 的均值估算。详见 [[tool-design]]）

---

## 五层上下文分层架构

按信息的使用频率和稳定性分层管理：

| 层级 | 内容 | 特点 |
|------|------|------|
| **常驻层** | 身份定义、项目约定、绝对禁止项（CLAUDE.md 核心）| 短、硬、可执行 |
| **路径加载** | 语言/目录/文件类型特定规则（.claude/rules/） | 按文件匹配触发 |
| **按需加载** | Skills 和领域知识 | 描述符常驻，完整内容触发时才注入 |
| **隔离加载** | Subagents：大量探索、并行研究 | 不污染主线程上下文 |
| **不进上下文** | Hooks：确定性逻辑、审计、阻断 | 完全在框架层处理 |

**核心原则**：凡是可以通过 Hooks、代码规则或工具约束表达的内容，都应交给外部系统处理，不让模型反复读取。

---

## Skills 按需加载的技术实现

Skills 的核心是"描述符常驻，完整内容按需"：

```typescript
const systemPrompt = `
可用 Skills：
- deploy: 部署到生产环境的完整流程
- code-review: 代码审查检查清单
- git-workflow: 分支策略和 PR 规范
`;

async function executeLoadSkill(name: string): Promise<string> {
  return fs.readFile(`./skills/${name}.md`, "utf-8");
}
```

Claude Code 内部通过 `defer_loading: true` 标记和 `ToolSearch` 工具实现工具的延迟加载，保持缓存前缀稳定的同时支持大量工具。

---

## Prompt Caching：稳定前缀的价值

Prompt Caching 按**精确前缀匹配**工作——任何一个 token 不同都会破坏匹配。Claude Code 的 Prompt 顺序设计：

```
1. System Prompt → 静态，锁定
2. Tool Definitions → 静态，锁定
3. Chat History → 动态，在后面
4. 当前用户输入 → 最后
```

**破坏缓存的陷阱**：
- 在静态系统提示中放带时间戳的内容
- 非确定性地打乱工具定义顺序
- 会话中途增删工具
- 会话中途切换模型（缓存是模型唯一的，切换后需重建缓存）

**反直觉发现**：稳定的大系统提示比频繁变动的小提示实际成本更低——写入成本只付一次，后续读取折扣可达 90%。

---

## 三种压缩策略

| 策略 | 优点 | 缺点 | 适用场景 |
|------|------|------|---------|
| **滑动窗口** | 实现最简单，成本极低 | 会丢早期上下文和决策背景 | 简短对话 |
| **LLM 摘要** | 保留决策，丢细节 | 成本中等 | 长任务 |
| **工具结果替换** | 成本极低 | 需要框架支持 | 工具调用密集型 |

**压缩的关键陷阱**：默认压缩算法会优先删除"可重新读取"的内容（早期工具输出、文件内容），同时把**架构决策和约束理由**也一并丢失。

**解决方案**：在 CLAUDE.md 中显式定义 Compact Instructions：

```markdown
## Compact Instructions
Preserve in priority order:
1. Architecture decisions (NEVER summarize)
2. Modified files and key changes
3. Current verification status (pass/fail)
4. Open TODOs and rollback notes
5. Tool outputs (can delete, keep pass/fail only)
```

---

## 文件系统作为上下文接口

文件系统天然适合做上下文管理接口（Cursor 称之为"Dynamic Context Discovery"）：
- 工具调用经常返回大量 JSON，几次搜索就能堆出数千 token
- 不如直接写入文件，让 Agent 通过 grep/rg 按需读取
- **工具写文件，Agent 读文件**，开发者也可直接查看

**Cursor 的 MCP 工具优化案例**：把工具描述同步到文件夹，Agent 默认只看工具名，需要时再查询完整定义 → A/B 测试中调用 MCP 工具的任务总 token 消耗**减少 46.9%**。

---

## Tool Output 噪声控制

Tool Output 是动态上下文的另一大杀手：
- `cargo test` 完整输出可达几千行
- `git log`、`find`、`grep` 在大型仓库也能轻松塞满屏幕

**实践建议**：
- 命令输出加 `| head -30` 截断
- 使用 RTK（Rust Token Killer）等工具自动过滤，只留决策需要的核心信息
- Claude 真正需要的通常只是"过了还是挂了，挂在哪里"

---

## 跨会话状态管理：HANDOFF.md 模式

在开新会话前，让 Claude 写一份 HANDOFF.md：
- 当前进度
- 尝试了什么，什么有效、什么是死路
- 下一步该做什么

下一个 Claude 实例只读这个文件就能接着做，不依赖压缩算法的摘要质量。

---

## 与现有概念的关系

| 概念 | 关系 |
|------|------|
| [[harness-engineering]] | 上下文工程是 Harness 的核心组成部分 |
| [[tool-design]] | 工具定义本身是上下文成本的重要来源 |
| [[claude-code-architecture]] | Claude Code 的 6 层架构以上下文工程为核心约束 |
| [[agent-evaluation]] | 评测环境隔离防止上下文污染 |
| [[llm-wiki-pattern]] | Wiki 三层架构（raw/wiki/outputs）体现了信息密度管理 |

---

## 关联主题

- [[claude-code-architecture]] — Claude Code 实现层面的上下文工程实践
- [[harness-engineering]] — Harness 架构中上下文管理的工程实现
- [[tool-design]] — 工具设计对上下文成本的影响
- [[coding-agent-components]] — Raschka 的上下文压缩与缓存组件视角
- [[agent-architecture]] — Prompt Caching 与稳定前缀在 Agent 架构中的作用
- [[agent-engineering-guide]] — OpenClaw 的 Skills 延迟加载 + MEMORY.md 是本文五层架构的具体落地实现
- [[agent-first-engineering]] — "代码仓库即记录系统"与上下文工程高度同构：知识必须存在于可访问位置
- [[feedback-flywheel]] — 飞轮 per-session 更新节奏与 HANDOFF.md 跨会话状态模式相辅相成
- [[effective-cursor]] — Cursor Rules/Memory 系统是上下文分层架构的 IDE 级实践案例
- [[mcp]] — MCP 工具定义是上下文成本最大的隐形来源（GitHub MCP 约 55,000 tokens）；工具槽设计直接影响可用动态上下文量
- [[claude-code-worktree]] — 每个 worktree 独立干净的上下文是"隔离加载"层的物理实现；集成分身模式防止功能开发污染主线上下文

---

## 来源

综合自：
- @HiTw93: *你不知道的 Agent：原理、架构与工程实践* (2026-03-19) + 英文版 (2026-03-22)
  - `raw/你不知道的 Agent：原理、架构与工程实践.md`
- @HiTw93: *你不知道的 Claude Code：架构、治理与工程实践* (2026-03-12)
  - `raw/你不知道的 Claude Code：架构、治理与工程实践.md`
- Andrej Karpathy（"Context Engineering"概念的流行推动者，2025）
- Cursor 团队（Dynamic Context Discovery 实践）
