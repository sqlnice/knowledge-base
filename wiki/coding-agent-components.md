# 编码 Agent 的六大组件

编码 Agent（Coding Agent）是围绕 LLM 构建的软件框架，让模型能够高效完成代码仓库导航、搜索、编辑、测试执行等任务。Sebastian Raschka 将编码 Agent 拆解为六个核心组件，揭示了为何同样的模型在 Agent 框架中比在聊天界面中表现强大得多。

---

## 核心概念：LLM vs 推理模型 vs Agent

- **LLM**：原始的下一个 token 预测模型
- **推理模型**：经过优化、输出中间推理轨迹的 LLM
- **Agent**：围绕模型构建的控制回路，负责决定下一步检查什么、调用哪些工具、如何更新状态、何时停止
- **编码框架（Harness）**：围绕 Agent 的软件脚手架，管理提示组装、工具暴露、文件状态追踪、权限控制、缓存

> **注：层次定义差异**  
> 本文中 Harness 是"包裹 Agent 的外层脚手架"（Model → Agent loop → Harness）。这与 [[harness-engineering]] 的核心公式「Agent = Model + Harness」在包含关系上相反——后者将 Harness 视为 Agent 的组成部分，而非外层包裹。两种定义来自不同来源（Raschka vs Anthropic 工程博客），命名惯例不同，但指代的工程实体相同。

> "很多表面上的'模型质量'实际上只是上下文质量。" — Sebastian Raschka

---

## 六个核心组件

### 组件 1：实时仓库上下文

Agent 在执行任何操作之前，先收集"稳定事实"——当前 Git 状态、分支、项目文档结构、AGENTS.md 等——形成工作区摘要。这决定了模型后续所有行动的基准信息质量。

**关键点**：没有仓库上下文，"修复测试"这样的指令是歧义的；有了上下文，Agent 能直接定位到正确的测试命令和文件位置。

---

### 组件 2：提示形状与缓存重用

Agent 将提示分为两层：
- **稳定前缀**：系统指令 + 工具描述 + 工作区摘要（每轮请求基本不变，适合缓存）
- **动态部分**：短期记忆 + 最近记录 + 当前用户请求（每轮更新）

不将所有内容每轮重新处理，而是通过前缀缓存大幅降低推理成本和延迟。

---

### 组件 3：结构化工具与验证

模型从预定义工具列表中选择操作（列出文件、读取文件、搜索、运行 Shell 命令、写入文件等），框架在执行前运行程序化检查：
- 是否是合法工具？
- 参数格式是否有效？
- 是否需要用户批准？
- 路径是否在工作区范围内？

通过结构化工具调用而非自由格式输出，Agent 的可靠性显著提升，"安全带限制了自由度，但提高了可用性"。

---

### 组件 4：上下文压缩与输出管理

编码 Agent 比普通 LLM 更容易发生上下文膨胀（文件读取、工具输出、日志反复出现）。优秀的 Harness 采用：

| 策略 | 说明 |
|------|------|
| **Clip（截断）** | 缩短过长文档片段、大型工具输出 |
| **记录摘要** | 将完整会话历史转换为更小的可提示摘要 |
| **去重** | 较早的文件读取去重，避免重复出现 |
| **时效性保留** | 近期事件保留更多，较早事件更积极压缩 |

---

### 组件 5：结构化会话记忆

Agent 将状态分为至少两层：
- **工作记忆（Working Memory）**：精简状态，Agent 显式保存的关键信息，可修改和压缩
- **完整记录（Full Transcript）**：涵盖所有用户请求、工具输出和 LLM 响应，持久化为 JSON 文件，支持会话恢复

两者功能不同：完整记录支持会话恢复；工作记忆维护任务连续性（当前任务、重要文件、近期笔记）。

---

### 组件 6：子 Agent 委托

主 Agent 可将部分工作委托给**有界子 Agent（Bounded Subagents）**：
- 子 Agent 继承足够的上下文以发挥作用
- 同时受到约束：通常只读、递归深度受限
- 适合并行化辅助信息收集，不污染主 Agent 上下文

**权限边界设计**是子 Agent 的核心工程挑战：既要给予足够上下文，又要防止无限递归和状态污染。

**心智模型**（来自 Thariq / Anthropic）：判断是否该用 Subagent 的标准是 **"我还需要这个工具输出本身，还是只需要结论？"** 如果只需要结论，探索噪音（大量文件读取、搜索、死路）应留在子上下文中，退出时被垃圾回收，父上下文只接收精炼的最终报告。详见 [[context-engineering]] 的 Subagent 上下文管理一节。

---

## 与 Harness 工程的关系

Raschka 的六组件框架与 [[harness-engineering]] 高度互补：

| Raschka 组件 | Harness 对应概念 |
|-------------|----------------|
| 实时仓库上下文 | Sensors（感知层）|
| 结构化工具 | ACI（Agent-Computer Interface）|
| 上下文压缩 | Context Compaction / Loop 检测 |
| 结构化记忆 | 跨会话状态管理 |
| 子 Agent 委托 | Orchestrator-Workers 模式 |

---

## 实现示例

Raschka 的开源 [mini-coding-agent](https://github.com/rasbt/mini-coding-agent) 是一个纯 Python 实现，代码注释中明确标注了六个组件的对应关系，适合作为学习基准。

---

## 关联主题

- [[harness-engineering]] — Harness 工程综合，与本文高度互补
- [[tool-design]] — 工具设计原则，对应组件 3
- [[agent-architecture]] — Agent 控制模式，对应组件 6 的编排模式
- [[effective-harnesses-long-running-agents]] — 长运行 Agent 的会话记忆实践
- [[context-engineering]] — 上下文工程，对应组件 2、4
- [[claude-code-architecture]] — Claude Code 六层系统是本文六组件的互补视角（内部治理视角 vs 外部分解视角）
- [[agent-evaluation]] — 组件设计（特别是子 Agent 边界和结构化工具验证）直接影响评估指标设计

---

## 来源

- Sebastian Raschka, PhD: *Components of A Coding Agent* (2026-04-04)
  - `raw/Components of A Coding Agent.md`
  - https://magazine.sebastianraschka.com/p/components-of-a-coding-agent
- Thariq Shihipar / Anthropic: *Using Claude Code: Session Management & 1M Context* (2026-04-16)
  - 贡献：Subagent 作为上下文管理工具的心智模型
