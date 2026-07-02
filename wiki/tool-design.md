# 为 Agent 设计工具

工具是 Agent 能力的边界。高质量工具不是简单包装 API，而是专为非确定性 Agent 设计的新型软件契约。Anthropic 总结了一套系统化的工具设计与优化方法：从原型构建、评估驱动改进，到与 Agent 协作自动优化，最终提炼出工具设计的核心原则。

**来源：**
- Anthropic - *Writing Effective Tools for Agents* (Ken Aizawa et al., 2025-09-11)
- Anthropic - *Building Effective AI Agents* (Erik Schluntz, Barry Zhang, 2024-12-19) — Appendix 2
- Vercel - *We removed 80% of our agent's tools* (2026)

---

## 工具的本质

传统软件函数是**确定性系统间的契约**（相同输入 → 相同输出）。工具是**确定性系统与非确定性 Agent 之间的契约**——Agent 可能选择调用、不调用，或以意外方式调用工具。

这要求我们像"为 Agent 设计"而非"为其他系统设计"来思考工具。

---

## 工具开发流程

### 第一步：构建原型

- 快速搭建工具原型，在 Claude Code 或 Claude Desktop 中本地测试
- 将工具包装为本地 MCP Server，使用 `claude mcp add <name> <command>` 连接
- 提供 `llms.txt` 等 LLM 友好文档辅助 Claude Code 生成工具代码（`llms.txt` 是类似 `robots.txt` 的约定，将网站/文档的核心内容以 LLM 易于解析的 Markdown 格式呈现，置于根路径）
- 收集用户反馈，建立对真实使用场景的直觉

### 第二步：构建评估

生成大量接地气的评估任务（基于真实使用场景）：

**强评估任务示例（需多步工具调用）：**
> "下周安排与 Jane 的会议，附上上次项目会议记录，并预定会议室。"

**弱评估任务示例（过于简单）：**
> "与 jane@acme.corp 安排下周会议。"

评估指标：总体准确率、工具调用次数、token 消耗、工具错误率、任务运行时间。

**分析要点：** Agent 的**省略**往往比其输出更重要——通过 CoT/思考链找到困惑根源，审查原始工具调用记录发现未被显式描述的行为。

### 第三步：与 Agent 协作优化

将评估转录直接粘贴到 Claude Code，让其分析并重构工具。Claude 擅长保持多个工具的描述一致性、发现冗余模式。

---

## 工具减法哲学：少即是多

> 来源：Vercel - *We removed 80% of our agent's tools* (2026)

Vercel 的数据分析 Agent **d0** 提供了一个强力的反直觉案例：将工具从 15 个砍到 1 个（沙箱 bash 执行），性能不降反升。

| 指标 | 全量工具 | 精简工具 | 变化 |
|------|---------|---------|------|
| 成功率 | 80% | **100%** | +20% |
| 平均执行时间 | 274.8s | **77.4s** | 快 3.5x |
| Token 消耗 | ~102k | **~61k** | 减少 37% |
| 执行步骤数 | — | — | 减少 42% |

**根本原因：** Context window 是稀缺资源。每个工具的 schema 都会注入 system prompt（一个 GitHub MCP Server 有 93 个工具，schema 本身就消耗约 55,000 token）。工具越多，模型选错工具的概率越高，可用于实际推理的 token 越少。

### Code-as-Action vs Tool Calling

| 维度 | Tool Calling | Code-as-Action |
|------|-------------|----------------|
| 调用方式 | 从预定义列表选工具并填参数 | 直接输出可执行代码（bash/python） |
| Action space | 有限（工具数量） | 理论上无限 |
| Context 消耗 | 工具 schema 预先占用 | 仅实际调用时消耗 |
| 适合场景 | 需要强约束的高风险操作 | 灵活探索、数据处理、文件操作 |

Vercel 的实践证明：**给 Agent 更少但更强的工具（甚至只给 bash），比精心设计的专用工具集效果更好**——前提是底层数据和文档足够清晰。

**反直觉建议：**
1. 从最小化开始，而非最大化——不要一开始就堆砌工具
2. 只在必要时添加工具：先证明需要，再添加
3. 强文档 > 复杂工具链：结构化清晰的数据比精密工具检索层更重要
4. 信任模型："停止替模型做决策，让它自己做"

---

## 工具设计核心原则

### 1. 选择正确的工具（而非更多工具）

避免盲目包装 API 端点。LLM 上下文有限，工具应减少而非增加无关信息的消耗。

| 替代方案 | 更好的工具 |
|----------|-----------|
| `list_users` + `list_events` + `create_event` | `schedule_event`（查找可用时间并创建） |
| `read_logs` | `search_logs`（只返回相关日志行及上下文） |
| `get_customer_by_id` + `list_transactions` + `list_notes` | `get_customer_context`（一次返回所有相关信息） |

**原则：** 工具应让 Agent 像人一样自然地分解任务，同时减少中间输出消耗的上下文。

---

### 2. 命名空间（Namespacing）

当 Agent 可访问数十个 MCP Server、数百个工具时，命名空间帮助区分边界：

- 按服务前缀：`asana_search` vs `jira_search`
- 按资源后缀：`asana_projects_search` vs `asana_users_search`

**注意：** 前缀式与后缀式命名空间对评估性能有非平凡影响，应根据自己的评估结果选择。

---

### 3. 返回有意义的上下文

工具响应应：
- 优先返回高信号信息，剔除低级技术标识符（`uuid`、`256px_image_url`、`mime_type`）
- 使用语义化字段名（`name`、`image_url`、`file_type`）
- 将随机字母数字 UUID 解析为有意义的语言或 0 索引 ID，显著减少幻觉

若需要同时支持自然语言和技术标识符，可暴露 `response_format` 枚举参数（`concise` / `detailed`）。使用 concise 模式可将 token 消耗降至约 1/3。

---

### 4. 优化 Token 效率

对可能返回大量内容的工具，实现：分页（pagination）、范围选择、过滤、截断（含合理默认值）。

**错误响应设计：** 避免不透明错误码，提供具体可操作的修复建议：

```
# 不好
Error: 400 Bad Request

# 好
Error: Invalid date format. Expected ISO 8601 (e.g., "2025-09-11"), got "September 11".
Try: search_logs(date="2025-09-11", query="payment_error")
```

---

### 5. Prompt 工程化工具描述

工具描述会注入 Agent 上下文，直接影响行为。把工具描述当作**给新员工的说明文档**：

- 明确隐含的专业知识（特殊查询格式、术语定义、资源关系）
- 参数命名无歧义：用 `user_id` 而非 `user`
- 包含示例用法、边界情况、输入格式要求
- 明确该工具与相似工具的边界

**实证：** 对 Claude Sonnet 3.5 在 SWE-bench Verified（真实 GitHub Issue 修复基准，衡量编码 Agent 在实际代码仓库中的任务完成率）上精准优化工具描述后，任务完成率大幅提升。

---

## Agent-Computer Interface（ACI）设计

> 参见：[[agent-architecture]] — 三条核心原则之一

- 站在模型角度：工具是否足够直观？
- 测试模型使用工具的方式（大量示例输入）
- 防错设计（Poka-yoke）：通过参数设计让错误更难犯，例如强制使用绝对路径而非相对路径

---

## 循环内工具设计（Loop 场景的附加要求）

工具被放进自主循环后，出现两条单次调用场景没有的硬要求（Daily Dose of DS, 2026-06）：

1. **写操作必须幂等（safe to repeat）**——循环会重试失败步骤；重试一次 "create customer" 就是重复记录 + 双重扣费。所有 mutation 类工具要能安全重放
2. **错误消息是下一轮的输入**——上文"错误响应设计"在循环里被放大：模糊的错误浪费一整轮，精确可行动的错误当轮修好 bug

配套实证与反方观点：

- **Anthropic tool-testing agent**（2025-06）：给 agent 一个有缺陷的 MCP 工具，让它反复试用并重写工具描述——后续 agent 任务完成时间**下降 40%**。"Claude 4 是出色的 prompt 工程师"应用于工具人体工学
- **Anthropic 工具选择启发式**：先检视所有可用工具、匹配用户意图、宽泛探索用 web、优先专用工具——"如果人类工程师说不准哪个工具合适，agent 也说不准"
- **Willison 的反方**（[[designing-agentic-loops]]）：循环场景下 **shell 命令常优于 MCP**——agent 极擅长跑 shell，AGENTS.md 放一行用法示例即可举一反三；循环的自纠错能力降低了对精致工具接口的依赖。工具减法哲学的另一种实现路径

---

## 关联主题

- [[agent-architecture]] — 工具是 Agent 系统的基础构建块
- [[agent-evaluation]] — 评估驱动工具迭代优化
- [[agent-first-engineering]] — 大规模 Agent 工程中对工具和抽象的取舍
- [[harness-engineering]] — MCP Server 工具设计是 Harness 六大配置面之一；工具描述优化与 Harness 系统提示配置高度重叠
- [[llm-wiki-pattern]] — qmd 等 CLI 工具使 LLM 在 wiki 上的操作更高效，体现工具设计原则
- [[mcp]] — MCP Server 是工具设计原则的主要承载形式
- [[loop-engineering]] — 循环内工具的幂等与错误消息要求；工具是 loop 五大件的接入层
- [[designing-agentic-loops]] — shell 优先于 MCP 的反方论证与 AGENTS.md 示例法
