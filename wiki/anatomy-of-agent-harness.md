# Agent Harness 解剖

对生产级 Agent Harness 的系统性拆解：从定义、三层工程层次、12 个核心组件，到编排循环运作机制、五大框架对比、七大架构决策，以及 Harness 应随模型能力增强而"变薄"的协同进化原则。本文是 [[harness-engineering]] 的组件级深化参考。

**来源：** @akshay_pachaar - *The Anatomy of an Agent Harness* (X.com, 2026-04-06)

---

## 定义与范围

Harness 是围绕 LLM 的**完整软件基础设施**，包含编排循环、工具、记忆、上下文管理、状态持久化、错误处理、护栏等所有"非模型"部分。

经典公式（LangChain Vivek Trivedy）：

> **"If you're not the model, you're the harness."**

冯诺依曼类比（Beren Millidge）：

| 计算机组件 | Agent 对应 |
|---|---|
| CPU | LLM |
| RAM | 上下文窗口 |
| 磁盘 | 外部数据库 |
| 设备驱动 | 工具集成 |
| 操作系统 | Harness |

> "我们重新发明了冯诺依曼架构。"

---

## 三层工程层次

```
提示工程（Prompt Engineering）
    ↑ 包含于
上下文工程（Context Engineering）      ← 见 [[context-engineering]]
    ↑ 包含于
Harness 工程（Harness Engineering）    ← 见 [[harness-engineering]]
```

Harness 是最外层，前两者是其子集。

---

## 12 个生产级 Harness 组件

### 1. 编排循环（Orchestration Loop）

Thought-Action-Observation / ReAct 循环。核心特征："愚蠢的循环"——循环本身不含逻辑，**所有智能在模型中**。Harness 只负责驱动循环、执行工具、传递观察。

### 2. 工具（Tools）

工具以 **schema** 形式注入上下文（名称、描述、参数类型），不是代码，是描述。Claude Code 六类工具：文件操作 / 搜索 / 执行 / Web / 代码智能 / 子 Agent 生成。详见 [[tool-design]]。

### 3. 记忆（Memory）

见 [[memory-system]]。两层类型：
- **短期**：单会话对话历史
- **长期**：`Claude.md` / `MEMORY.md`，三层层次结构：
  - ~150 字索引（始终在上下文中）
  - 详细主题文件（按需加载）
  - raw 转录（通过搜索访问）

关键原则：**Agent 把记忆当"提示"而非权威**，行动前应验证实际状态，而非盲信记忆内容。

### 4. 上下文管理（Context Management）

核心问题：**Context Rot**——中间窗口位置性能下降 30%+（"Lost in the Middle"效应）。见 [[context-engineering]]。

五种生产策略：
- **Compaction（压缩）**：保留架构决策和未解决 bug，压缩旧工具输出
- **观察遮蔽**：JetBrains Junie 隐藏旧工具输出，避免污染注意力
- **JIT 检索**：用 grep/glob/head/tail 按需取片段，而非加载完整文件
- **子 Agent 委托**：探索后返回 1000-2000 token 摘要，见 [[multi-agent-patterns]]
- **结构化记笔记**：将关键信息外化为文件，减少上下文负担

目标：**最小可能的高信号 token 集合**。

ACON 研究：通过优先考虑推理轨迹而非原始工具输出，实现 26-54% token 减少，同时保留 95%+ 准确率。

### 5. 提示构建（Prompt Construction）

层次化提示结构：

```
系统提示
  + 工具定义
  + 记忆文件
  + 对话历史
  + 当前用户消息
```

OpenAI Codex 优先级栈（高→低）：
1. 服务器控制消息
2. 工具定义
3. 开发者指令
4. 用户指令（级联 `AGENTS.md`，32KiB 限制）
5. 对话历史

### 6. 输出解析（Output Parsing）

现代 Harness 依赖原生工具调用（结构化 `tool_calls` 对象），不再需要正则解析。

分支逻辑：
- 有工具调用 → 继续执行循环
- 无工具调用 → 最终答案，终止循环

### 7. 状态管理（State Management）

见 [[long-running-agent-state]]。不同框架策略：
- **LangGraph**：类型字典通过图节点流动 + 检查点（支持恢复和时间旅行调试）
- **Claude Code**：git commits 作检查点 + 进度文件作结构化便条本
- **OpenAI**：四种互斥策略（依使用场景选择）

### 8. 错误处理（Error Handling）

可靠性的数学现实：10 步流程单步成功率 99% → 端到端成功率仅 ~90.4%。

LangGraph 四类错误处理策略：
1. **瞬时错误**：自动重试
2. **LLM 可恢复错误**：将错误作为观察返回模型
3. **用户可修复错误**：中断并请求用户介入
4. **意外错误**：冒泡，供开发者调试

Stripe 最佳实践：最多重试 2 次，避免无限循环。

### 9. 护栏与安全（Guardrails and Safety）

见 [[agent-security]]。OpenAI SDK 三级护栏：
- **输入护栏**：第一个 Agent 处理输入时触发
- **输出护栏**：最终输出发出前检查
- **工具护栏**：每次工具调用时触发

"tripwire" 机制：触发条件满足时立即暂停整个 Agent。

Claude Code 权限模型：模型决定"尝试什么"，工具系统决定"允许什么" → 独立 ~40 个工具能力，三阶段：信任建立 → 权限检查 → 高风险操作用户确认。

### 10. 验证循环（Verification Loops）

见 [[agent-evaluation]]。三类验证机制：
- **规则验证**：测试 / linter / 类型检查，提供确定性基准
- **视觉反馈**：Playwright 截图，用于 UI 任务
- **LLM-as-judge**：独立子 Agent 评估，捕获语义问题

Boris Cherny 原则：给模型提供验证工作的方式 → 质量提升 2-3x。

Martin Fowler 框架：**guides**（前馈，指导行动前）vs **sensors**（反馈，行动后检测）。

### 11. 子 Agent 编排（Subagent Orchestration）

见 [[multi-agent-patterns]]。Claude Code 三种子 Agent 执行模型：
- **Fork**：字节相同副本，适合探索性并行任务
- **Teammate**：独立终端 + 文件信箱通信，适合协作任务
- **Worktree**：独立 git worktree + 隔离分支，适合并行开发（见 [[claude-code-worktree]]）

### 12. 上下文预算管理（Context Budget Management）

（隐含组件）主动控制每一步消耗的 token 预算，防止上下文过早耗尽。与上下文管理（第 4 条）配合，通过 [[progressive-disclosure]] 按需展示信息。

---

## 编排循环运作：Step 1-7

1. **提示组装**：系统提示 + 工具定义 + 记忆 + 历史 + 当前输入
2. **LLM 推理**：模型生成 Thought + 工具调用意图
3. **输出分类**：有工具调用 → 继续；无工具调用 → 返回答案
4. **工具执行**：按 schema 调用对应函数，捕获结果
5. **结果打包**：将工具输出格式化为 Observation
6. **上下文更新**：追加 Observation 到对话历史
7. **循环**：回到 Step 1，直到模型停止调用工具

---

## Ralph Loop（长运行任务模式）

用于跨多个上下文窗口的超长任务。详见 [[long-running-agent-state]]；一手原始文献（Geoffrey Huntley 2025-07 的 bash 循环原型、backpressure 工程学与完整 prompt 栈）已入库，见 [[ralph-loop]]。

两阶段设计：
- **初始化 Agent**：设置环境（init script + progress file + feature list + 初始 git commit）
- **编码 Agent**：每个新会话读取 `git log` 和进度文件定向自己 → 选最高优先级未完成 feature → 完成后 commit 并写摘要 → 下一个会话继续

---

## 五大框架对比

| 框架 | 核心机制 | 特点 |
|---|---|---|
| **Anthropic Claude Agent SDK** | `query()` + async iterator；Gather-Act-Verify 循环 | "愚蠢循环"，薄 Harness |
| **OpenAI Agents SDK** | `Runner` 类（async/sync/streamed）；Codex 三层架构 | Code-first，原生 Python；App Server 双向 JSON-RPC |
| **LangGraph** | 显式状态图（llm_call + tool_node + 条件边）；内置工具 + `write_todos` | Deep Agents；文件系统上下文管理 |
| **CrewAI** | 角色化多 Agent（role/goal/backstory/tools）；`Flows` 层 | 确定性骨架 + 自主执行层 |
| **AutoGen / Microsoft Agent Framework** | 五种编排模式 | 顺序、并发（fan-out/fan-in）、群聊、交接、magentic（动态任务分类账） |

---

## 脚手架隐喻与协同进化原则

**脚手架隐喻**：建设脚手架是临时的，建完就移除。Agent Harness 也应随模型能力增强而变薄。

实证案例：
- Manus 6 个月内重写 5 次，每次移除复杂度
- Claude Code 定期删除规划步骤，因新模型已内化该能力

**协同进化原则（Co-evolution Principle）**：模型在训练时会将特定 Harness 纳入循环 → Claude Code 的模型学会了使用特定的 Harness → **改变工具实现可能降低性能**。

"未来防验证测试"：随着更强大模型上线，如果性能提升而不需要增加 Harness 复杂度，则设计是合理的。如果需要加复杂度才能保持性能，则设计有问题。

---

## 七大架构决策

### 1. 单 Agent vs 多 Agent

原则：**先最大化单 Agent**。仅当满足以下条件才分割：
- 工具重叠 > ~10 个工具
- 任务域明确可分离

见 [[multi-agent-patterns]]。

### 2. ReAct vs 计划-执行

| 模式 | 机制 | 特点 |
|---|---|---|
| **ReAct** | 每步交织推理和行动 | 灵活，可适应新信息；成本高 |
| **计划-执行** | 分离规划和执行阶段 | LLMCompiler 报告 3.6x 加速；适合结构化任务 |

### 3. 上下文窗口管理策略

五种生产方法（详见第 4 个组件）：基于时间清除 / 对话摘要 / 观察遮蔽 / 结构化记笔记 / 子 Agent 委托。

### 4. 验证循环设计

- **计算验证**（测试/linter）：确定性基准，无误报
- **推理验证**（LLM-as-judge）：语义检查，增加延迟

两者互补，不可替代。

### 5. 权限和安全架构

- **宽松模式**：快，但风险高；适合受控环境
- **限制模式**：安全，但慢；适合生产环境

### 6. 工具作用域策略

**最小工具集原则**：仅在当前步骤中公开所需工具。

实证：
- Vercel 移除 80% 工具后性能更好
- Claude Code 通过懒加载实现 95% 上下文减少

见 [[progressive-disclosure]]。

### 7. Harness 厚度

| 方向 | 代表 | 策略 |
|---|---|---|
| **薄 Harness** | Anthropic | 押注模型改进，保持 Harness 简洁 |
| **厚 Harness** | 图形化框架（LangGraph 等） | 押注显式控制，将更多逻辑放在 Harness |

---

## 来源

**来源：** @akshay_pachaar - *The Anatomy of an Agent Harness* (X.com, 2026-04-06)

---

## 关联主题

- [[harness-engineering]]：Harness 工程总论，本文是其组件级深化
- [[agent-architecture]]：Agent 整体架构设计模式
- [[tool-design]]：工具定义、schema 设计与 ACI 原则
- [[context-engineering]]：上下文窗口管理与 Context Rot
- [[memory-system]]：短期/长期记忆系统设计
- [[multi-agent-patterns]]：子 Agent 编排与多 Agent 协作
- [[agent-evaluation]]：验证循环与 LLM-as-judge
- [[progressive-disclosure]]：工具懒加载与按需暴露
- [[long-running-agent-state]]：跨会话状态管理与 Ralph Loop
- [[claude-code-worktree]]：Worktree 执行模型
- [[observability]]：Agent 运行时可观测性
