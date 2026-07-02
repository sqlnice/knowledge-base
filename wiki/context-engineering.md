# 上下文工程（Context Engineering）

上下文工程是指精心设计和管理输入给 LLM 的上下文信息，以最大化模型的输出质量和系统稳定性。与"提示工程"不同，上下文工程关注的是整个信息架构——什么时候加载什么、如何分层、如何压缩、如何维护稳定性——而不只是单条提示的措辞。

> "问题通常不是上下文窗口不够长，而是信息密度不对：偶尔用的东西每次都加载进来，稳定的规则和动态的状态混在一起，模型能看到的内容越来越多，但真正有用的部分越来越难被注意到。" — @HiTw93

---

## 核心问题：Context Rot

**Context Rot**（上下文腐败）是 Agent 系统最常见的隐性失效模式：

- Transformer 注意力复杂度为 O(n²)，上下文越长，关键信号越容易被噪声稀释
- 无关内容一旦占到上下文的大头，Agent 的决策质量明显下滑
- 很多看起来像"模型能力不足"的问题，可以追溯到上下文组织不当

**经验阈值**：Claude Code 的 1M 上下文模型在 **~300-400k tokens** 处开始出现可感知的性能退化，但高度依赖任务类型——不是硬性规则。（来源：Thariq / Anthropic, 2026-04-16）

**Doom Loop**（循环场景的恶化形态）：loop 里的 context rot 会自我强化——腐烂的上下文产出更差的决策，更差的决策添加更多噪音，噪音进一步腐蚀上下文，agent 越跑越笨。LangChain 为此在 harness 中专门加了 doom loop 检测中间件。对策是"把上下文当预算而非水桶"：compaction / offloading / sub-agents（详见 [[loop-engineering]] 与 [[stateless-loop-mechanics]]）。

**术语出处**："Context Engineering"一词由 Cognition 的 Walden Yan 在《Don't Build Multi-Agents》(2025-06-12) 提出——"prompt engineering 的下一层：在动态系统中自动完成任务语境构建，是 agent 工程师的第一要务"；随后 Shopify CEO Tobi Lütke 与 Karpathy 的转发讨论使其出圈（2025 年中）。

---

## 上下文实际成本构成

以 Claude Code 为例（早期为 200K，2026 Q1 起升级为 **1M 上下文**），并非所有空间都可用：

```text
200K 总上下文（注：以下数字基于早期 200K 窗口估算，1M 窗口下固定开销占比更低，但绝对值相近）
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

### /compact vs /clear：两种减重方式的本质区别

| 方式 | 机制 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|---------|
| **/compact [hint]** | 模型自动总结会话历史，用摘要替换原文 | 低成本、可用 hint 引导方向 | 有损——模型决定什么重要 | 任务中段、细节可模糊、保持动量 |
| **/clear + 手写 brief** | 丢弃全部历史，你手写下一步需要的上下文 | 零 context rot、精准控制 | 需人工投入 | 高风险下一步、从 100K 探索中提炼出一个事实 |

**核心权衡**：/compact 是"模型说了算"，/clear 是"你说了算"。

### Bad Compact 的根因

Bad compact 发生在**模型无法预测你的下一步方向**时：

- 例：长时间 debug 后 autocompact 触发，摘要聚焦于调试过程；你的下一条消息是"顺便修一下之前看到的 bar.ts 里的 warning"——但这条 warning 已被摘要丢弃
- **雪上加霜**：compact 发生在 context rot 最严重的时刻（上下文最满时），模型智力处于最低点
- **解法**：主动在合适时机 `/compact` + 带描述（如 `/compact focus on the auth refactor, drop the test debugging`），不要等自动触发

---

## 会话管理：五种分支操作

当 Claude 完成一轮操作后，你面临一个**决策点**——下一步如何处理上下文：

| 场景 | 应选操作 | 原因 |
|------|---------|------|
| 同一任务，上下文仍相关 | **Continue** | 一切仍在负载中，不值得重建 |
| Claude 走了错误路径 | **Rewind**（double-Esc） | 保留有用的文件读取，丢弃失败尝试，用新知识重新提问 |
| 任务中段但会话被过时的调试/探索撑大 | **/compact \<hint\>** | 低成本；模型决定什么重要，可用 hint 引导 |
| 开始一个全新任务 | **/clear** | 零 rot；你完全控制携带什么上下文 |
| 下一步会产生大量输出但你只需要结论 | **Subagent** | 中间工具噪音留在子上下文；只有最终报告返回 |

**上下文携带量谱系**（从少到多）：/clear（仅你的 brief）→ /compact（有损摘要）→ Subagent（全部 + 结果）→ Rewind（前缀保留、尾部裁切）→ Continue（全部保留）

### Rewind 优于纠正

**Rewind**（`/rewind` 或 double-Esc）是最被低估的上下文管理习惯：

- **纠正模式**：Claude 读文件 → 尝试 A（失败）→ "不行，试 B" → 尝试 B（失败）→ "不行，试 C" → 尝试 C（成功）。上下文 = 读取 + 2 次失败 + 2 次修正 + 修复
- **Rewind 模式**：Claude 读文件 → 尝试 A（失败）→ **Rewind 到文件读取后** → "别用 A，foo 模块没暴露那个接口，直接用 C" → 尝试 C（成功）。上下文 = 读取 + 1 条精准提示 + 修复

**进阶技巧**："Summarize from here" 让 Claude 把它尝试过的路径和学到的教训总结为交接消息——相当于**未来的 Claude 给过去的 Claude 写信**，然后 rewind 回去用这个总结重新开始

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

## Subagent 作为上下文管理工具

子 Agent 的核心价值不只是并行——更是**上下文隔离**。判断标准：

> **"我还需要这个工具输出本身，还是只需要结论？"**

如果答案是"只需要结论"，就应该用 Subagent：探索噪音（20 次文件读取、12 次搜索、3 条死路）全部留在子上下文中，退出时被回收，父上下文只接收精炼的最终报告。

**典型使用场景**：
- "Spin up a subagent to verify the result of this work based on the following spec file"
- "Spin off a subagent to read through this other codebase and summarize how it implemented the auth flow, then implement it yourself in the same way"
- "Spin off a subagent to write the docs on this feature based on my git changes"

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
- [[stateless-loop-mechanics]] — Context Rot 在自主 loop 场景的根治法：每轮全新上下文 + 带 token 预算的窄文件切片（stack trace + last diff 机械拼装）
- [[loop-engineering]] — "状态在盘上、不在上下文里"是 loop 共同骨架的第 3 条；上下文工程原则在无人值守循环中的延伸

---

## 来源

综合自：
- @HiTw93: *你不知道的 Agent：原理、架构与工程实践* (2026-03-19) + 英文版 (2026-03-22)
  - `raw/你不知道的 Agent：原理、架构与工程实践.md`
- @HiTw93: *你不知道的 Claude Code：架构、治理与工程实践* (2026-03-12)
  - `raw/你不知道的 Claude Code：架构、治理与工程实践.md`
- Andrej Karpathy（"Context Engineering"概念的流行推动者，2025）
- Cursor 团队（Dynamic Context Discovery 实践）
- Thariq Shihipar / Anthropic: *Using Claude Code: Session Management & 1M Context* (2026-04-16)
  - `raw/claude-code-session-management-1m-context/README.md`
  - https://x.com/trq212/status/2044548257058328723
  - 贡献：Context Rot 经验阈值（~300-400k）、五种分支操作决策框架、Rewind vs 纠正模式、Bad Compact 根因分析、Subagent 上下文隔离心智模型
