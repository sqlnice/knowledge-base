# Harness 工程

Harness 工程（Harness Engineering）是围绕 AI 模型构建和优化外部系统的工程实践：通过调整系统提示、工具配置、上下文管理、反馈回路等"非模型"部分，提升 Agent 的任务完成率、一致性与可靠性。其核心公式：**Agent = Model + Harness**。

**来源：**
- Anthropic - *Effective Harnesses for Long-Running Agents* (Justin Young, 2026-04-08)
- Anthropic - *Harness Design for Long-Running Application Development* (Prithvi Rajasekaran, 2026-04-08)
- Martin Fowler Blog - *Harness Engineering for Coding Agent Users* (Birgitta Böckeler, 2026-04-02)
- LangChain - *Improving Deep Agents with Harness Engineering* (2026-02-18)
- HumanLayer - *Skill Issue: Harness Engineering for Coding Agents* (Kyle, 2026-03-12)
- 腾讯研究院 - *一文读懂 Harness Engineering：从14篇工程文章中，寻找那个让AI不再离经叛道的壳* (Yousa 博阳, 2026-04-03)
- @akshay_pachaar - *The Anatomy of an Agent Harness* (X.com, 2026-04-06)
- shareAI-lab - *learn-claude-code: Harness Engineering for Real Agents* (GitHub, 2026-04-15)
- @dotey + Peter Pang (CREAO) - *为什么你的"AI 优先"战略可能大错特错* (2026-04-13)

---

## 为什么 Harness 比模型更重要

面对 Agent 失败，工程师的第一反应通常是"等更好的模型"。但多个团队的实践表明：相同模型配不同 Harness，性能差距显著。

- LangChain 只改 Harness、不换模型（GPT-5.2-Codex），编码 Agent 从 Terminal Bench 2.0 Top 30 外跃升至 Top 5（+13.7分）
- Opus 4.6 在 Claude Code 原生 Harness 中排第 33，在自定义 Harness 中排第 5（HumanLayer 来源，不同实验背景）
- 模型会过拟合其训练 Harness（如 Codex 紧绑 `apply_patch` 工具），迁移到不同 Harness 反而降分

> 模型决定天花板，Harness 决定你能到达多少。

---

## Harness 的形式定义（工程视角）

### 权威表述与类比

LangChain Vivek Trivedy 的经典公式：**"If you're not the model, you're the harness."**

Beren Millidge（2023，*Scaffolded LLMs as Natural Language Computers*）提出的计算机架构类比：

| LLM 系统 | 传统计算机 |
|---------|----------|
| 原始 LLM | 没有 RAM、磁盘和 I/O 的 CPU |
| 上下文窗口 | RAM（快但有限） |
| 外部数据库 | 磁盘（大但慢） |
| 工具集成 | 设备驱动 |
| Harness | 操作系统 |

> **"We have reinvented the Von Neumann architecture."**

### 工程层次结构

三个层次的工程，从内到外依次扩展：

- **提示工程（Prompt Engineering）**：工艺模型接收的指令
- **上下文工程（Context Engineering）**：管理模型何时看到什么
- **Harness 工程（Harness Engineering）**：包含前两者，plus 完整应用基础设施（工具编排 / 状态持久化 / 错误恢复 / 验证循环 / 安全执行 / 生命周期管理）

2026 年 6 月起，这个层次结构再向外扩展一层：**[[loop-engineering]]（循环工程）**——Harness 是给单个 agent 造运行环境，loop 坐在 harness 之上，"还是那个 harness，但它跑在定时器上、会派生小助手、会自我喂养"（Addy Osmani）。人从 prompt agent 的位置上退出，转而设计替你 prompt agent 的系统。

### 形式公式（shareAI-lab）

```
Harness = Tools + Knowledge + Observation + Action Interfaces + Permissions
    Tools:       file I/O, shell, network, database, browser
    Knowledge:   product docs, domain references, API specs, style guides
    Observation: git diff, error logs, browser state, sensor data
    Action:      CLI commands, API calls, UI interactions
    Permissions: sandboxing, approval workflows, trust boundaries
```

**核心类比**：模型是司机（driver），Harness 是车辆（vehicle）。Agency 来自模型训练，Harness 让 Agency 在特定领域可运行。

### 脚手架隐喻的精确含义

建设脚手架（scaffolding）是临时基础设施，建完建筑后即拆除——工人离开后，脚手架消失。

这一隐喻的关键洞见：**随着模型能力提升，Harness 复杂度应该降低**。Harness 的每个组件都编码了一个"模型做不到这件事"的假设，当模型内化该能力后，对应的脚手架应当拆除，而非积累。

### 协同进化原则（Co-evolution Principle）

模型现在在训练时已将特定 Harness 纳入循环——改变工具实现可能降低性能：

- Claude Code 的模型学会了使用特定的 Harness，迁移到不同实现会造成性能回退
- Manus 6个月重写5次，每次移除复杂度（工具描述变成了通用 shell 执行，"管理 Agent"变成简单的结构化交接）
- Anthropic 定期从 Claude Code 的 Harness 中删除规划步骤，因为新模型已内化该能力

**"未来防验证测试"（Future-proofing Test）：** 如果性能随更强大的模型提升而不需要增加 Harness 复杂度，设计是合理的。

---

## Harness 的范围

不同语境下"Harness"含义有层次区别：

```
┌─────────────────────────────────┐
│   用户 Harness（User Harness）   │  ← CLAUDE.md、skills、hooks、MCP 等
│  ┌───────────────────────────┐  │
│  │ 构建者 Harness（Builder）  │  │  ← 系统提示、工具选择、编排机制
│  │  ┌─────────────────────┐  │  │
│  │  │     Model（模型）    │  │  │
│  │  └─────────────────────┘  │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

Böckeler 的定义：用户 Harness 有两个目标——**提高 Agent 首次做对的概率**，以及**在问题触达人工审查前自我修正**。

### Harness 层 vs Skill Pack 层

实践中出现了一种更细的分层（来自 CE + Superpowers 对比实测）：

| 层次 | 代表 | 约束方式 | 特点 |
|------|------|---------|------|
| **Harness 层** | [[superpowers-skills\|Superpowers]]（hooks） | 强制执行，模型无法绕过 | 管纪律 |
| **Skill Pack 层** | [[compound-engineering\|Compound Engineering（CE）]] | prompt 建议，模型理论上可忽略 | 管能力 |

**关键推论：指令遵循能力是 Skill Pack 层的隐性前提。** 实测中 Kimi K2.5 自行跳过 CE 的 plan review 和 code review，导致 Skill Pack 层约束完全失效——这正是 hooks 式 Harness 存在的理由。不同模型在指令遵循上的差异（GLM-5 > Kimi K2.5），直接决定了 Skill Pack 层的实际有效性。

详见 [[compound-engineering]]。

---

## Guides（引导）与 Sensors（传感器）

Böckeler 提出的核心框架，将 Harness 组件按方向分类：

| 方向 | 功能 | 示例 |
|------|------|------|
| **Guides（前馈）** | 提前告知 Agent 该如何做 | CLAUDE.md、skills、参考文档、代码规范 |
| **Sensors（反馈）** | 检测问题并提供修正信号 | 静态分析、测试、review Agent、类型检查 |

按执行方式进一步分类：

- **Computational（计算型）**：确定性、毫秒级、可在每次变更运行（linters、类型检查、测试）
- **Inferential（推理型）**：语义化、非确定性、更昂贵（review Agent、**LLM-as-judge**——用 LLM 评估另一个 LLM 的输出质量，输出结构化评分或通过/失败信号，详见 [[agent-evaluation]]）

**原则：** 计算型 Sensors 先行（便宜且可靠），推理型 Sensors 用于覆盖语义层面的问题。

---

## 三类调控维度

1. **可维护性 Harness**：代码质量约束——重复代码、圈复杂度、覆盖率、架构漂移
2. **架构适应性 Harness**：Fitness Functions——性能要求、模块边界、可观测性规范
3. **行为 Harness**（最难）：功能正确性——规格说明+自动化测试+人工验证，目前仍是最薄弱环节

---

## 六大配置面

### 1. CLAUDE.md / AGENTS.md
- 最先调整的配置点，注入 Agent 的系统提示
- ETH Zurich 研究：LLM 自动生成的 agentfile 会**降低**性能（+20% token 消耗，不提升成功率）
- 最佳实践：人工精写、保持简短（<100行）、仅包含**普遍适用**的规则、避免过多条件逻辑

### 2. MCP Servers（工具扩展）
- 用途：给 Agent 添加文件 I/O 和 bash 之外的能力
- 工具描述注入系统提示 → 工具过多导致"愚蠢区"（dumb zone）
- 原则：如果 CLI 在训练数据中已有良好覆盖（GitHub、Docker），优先使用 CLI
- 可自定义精简 MCP 工具，用 6 个示例用法替代完整 MCP 工具集，节省数千 token

### 3. Skills（技能，渐进式披露）
- 作用：让 Agent 只在需要时加载特定指令，避免系统提示臃肿
- 激活时，`SKILL.md` 作为用户消息注入上下文
- 可在 skill 目录中捆绑参考文档、模板、CLI 工具
- 适用：可复用知识、需要时才用的 how-to 指南、领域特定工具

### 4. Sub-agents（上下文防火墙）
- 核心价值：将 Agent 会话隔离在独立上下文窗口，父线程只看到最终结果
- 解决**上下文腐化（Context Rot）**：随着对话轮次增加，上下文窗口中积累大量中间输出、工具响应、失败尝试，模型性能随之下降——注意力被稀释、早期错误干扰后续推理，呈指数级恶化。Sub-agents 通过隔离上下文阻断这一退化过程。
- 适用场景：代码库探索、请求链路追踪、文档/网络研究等中间步骤多的任务
- 附加价值：可为子 Agent 使用更便宜的模型（Haiku/Sonnet），父 Agent 保持 Opus 质量
- 注意：要明确规定子 Agent 的角色边界和返回格式（`filepath:line` 格式引用源文件）

### 5. Hooks（控制流）
- 在 Agent 生命周期的特定事件自动执行脚本
- **通知**：Agent 完成或等待确认时播放声音
- **审批**：按规则自动允许/拒绝工具调用（如拒绝执行 migration 的 bash 命令）
- **集成**：完成后发 Slack 消息、创建 PR、建立预览环境
- **验证**：Agent 停止时运行 typecheck/lint，有错误则强制继续（exit code 2）

### 6. Back-pressure（反压）
- 让 Agent 能自我验证的关键机制：类型检查、单测、覆盖率、UI 自动化测试
- **关键**：验证输出必须上下文高效——成功静默，失败只输出错误，避免 4000 行成功日志污染上下文

---

## 12 个生产级 Harness 组件

来自综合多个团队实践（@akshay_pachaar，2026-04-06），这是一张最小完备的生产 Harness 组件清单：

| # | 组件 | 核心职责 | 典型实现 |
|---|------|---------|---------|
| 1 | **编排循环** | 驱动 Agent 的思考-行动-观察循环 | TAO / ReAct 循环 |
| 2 | **工具层** | 工具的定义、注册、验证与沙盒执行 | schema 定义 + 沙盒执行 |
| 3 | **记忆** | 短期（会话内）+ 长期（跨会话）存储 | 三层记忆层次（详见 [[agent-engineering-guide]]） |
| 4 | **上下文管理** | 控制模型在每一步看到什么 | Compaction / 观察遮蔽 / JIT 检索 / 子 Agent 委托 |
| 5 | **提示构建** | 分层组装系统提示 | 系统提示 + 工具定义 + 记忆文件 + 历史 + 当前消息 |
| 6 | **输出解析** | 将模型输出转为结构化对象 | 原生工具调用 → 结构化对象 |
| 7 | **状态管理** | 跨步骤的状态持久化与恢复 | LangGraph = 类型字典 + 检查点；Claude Code = git commits + 进度文件 |
| 8 | **错误处理** | 分类处理四类错误，维持高完成率 | 四类错误：瞬时 / LLM可恢复 / 用户可修复 / 意外；10步流程将完成率从 99%降至 ~90.4% |
| 9 | **护栏与安全** | 三级拦截：输入 / 输出 / 工具 | Claude Code 独立 40 个工具能力 |
| 10 | **验证循环** | 多轮反馈驱动质量收敛 | 规则验证 + 视觉反馈 + LLM-as-judge；2–3x 质量提升 |
| 11 | **子 Agent 编排** | 并行 / 分支 / 跨会话任务分发 | Fork / Teammate / Worktree 三种执行模型 |
| 12 | **上下文预算管理** | 跨模块协调 token 消耗 | 贯穿所有组件的横切关注点 |

**常驻 Agent（Always-on Agent）模式**（OpenClaw/claw0 案例，来自 shareAI-lab）：

在常规 session-based Harness 基础上，添加两种机制可将 Agent 从"按需执行"变为"常驻守护"：

- **心跳（Heartbeat）**：每30秒发送检查消息，有工作则立即行动，无工作则休眠
- **Cron**：Agent 可为自己调度未来任务，到时自动执行

```
session-based Agent：打开终端 → 给任务 → 关闭（下次会话从空白开始）
always-on Agent    = agent core + heartbeat + cron + IM chat + memory + soul
```

**Harness 工程即软件工程**（CREAO 实践，Peter Pang）：

@dotey 的观察："与其说 AI First，不如说**软件工程 First**。" CREAO 的 AI 优先改造本质上是系统化地构建 Harness：
- Monorepo 整合：让 AI 能纵览全局（碎片化代码库对 AI 是隐形的）
- 六阶段确定性 CI/CD 管线 = Harness 的验证循环组件
- 每 PR 触发三轮并行 AI 审查（代码质量 / 安全性 / 依赖扫描）= Harness 的 Sensors 组件
- 自愈反馈循环：每天自动健康检查 → 分诊引擎 → 工单生成 → 修复验证 → 工单关闭 = 完整 Harness 循环

---

## 长运行 Agent 的 Harness 设计

跨多个上下文窗口工作的 Agent 面临特殊挑战：每个新会话都没有前一会话的记忆。

### Anthropic 的双 Agent 方案

**初始化 Agent（Initializer Agent）**：只运行一次，建立环境基础
- `init.sh`：一键启动开发服务器
- `feature_list.json`：完整功能清单（状态字段 `passes: false`），防止 Agent 过早宣告完成
- `claude-progress.txt`：进度日志
- 初始 git 提交

**编码 Agent（Coding Agent）**：每个会话的标准流程
1. `pwd` 确认工作目录
2. 读取 progress 文件和 git log 了解当前状态
3. 运行 `init.sh` 启动服务器
4. 浏览器自动化测试基础功能
5. 读取 feature_list.json，选择**一个**最高优先级未完成功能
6. 实现并端到端测试
7. 提交 git + 更新 progress 文件

**四类失败模式及解法：**

| 失败模式 | 初始化 Agent 行为 | 编码 Agent 行为 |
|---------|-----------------|----------------|
| 过早宣告整体完成 | 创建功能清单文件 | 每次会话读取清单，选一个功能 |
| 留下 bug 或无文档进度 | 初始化 git 和进度文件 | 读取进度/git log，运行基础测试，结束时提交+更新 |
| 过早标记功能为完成 | 设置功能清单文件 | 自我验证后才标记为 passing |
| 不知道如何运行应用 | 编写 init.sh | 会话开始时读取 init.sh |

**关键洞察：** 使用 JSON 存储功能状态（而非 Markdown），因为模型不太可能意外覆盖或修改 JSON 格式文件。

### 上下文焦虑与 Context Reset

Claude Sonnet 4.5 会在接近上下文限制时过早结束工作（"上下文焦虑"）。解法对比：

- **Compaction（压缩）**：就地摘要历史，Agent 继续在压缩后的上下文中工作，仍可能焦虑
- **Context Reset（重置）**：清空上下文，新 Agent 通过结构化交接文件接手，提供"干净石板"

**模型演化时间线：**
- **Sonnet 4.5**：上下文焦虑明显（原文确认："exhibited context anxiety strongly enough that compaction alone wasn't sufficient"），推荐使用 Context Reset 方案
- **Opus 4.6**：Rajasekaran 实践中移除了 Sprint 分解和 Context Reset，性能不降反升——表明这些 Harness 组件已成冗余。每个 Harness 组件都编码了一个"模型做不到这件事"的假设，应随模型升级重新验证。

---

## GAN 式多 Agent 架构

受 Generative Adversarial Network（GAN）启发，Rajasekaran 将主观质量判断问题转化为可迭代优化的问题。

### 前端设计的 Generator-Evaluator 循环

**四项评分标准（按重要性排序）：**
1. **设计质量**：整体是否是一个有凝聚力的整体？颜色、排版、布局、图像是否形成独特的气质？
2. **原创性**：是否有定制化决策？还是套用模板/库默认值/"AI 风格"（如紫色渐变+白色卡片）？
3. **工艺**：字体层级、间距一致性、色彩和谐、对比度（有门槛即可）
4. **功能性**：用户能否理解界面并完成任务？

Evaluator 使用 Playwright MCP 直接在线上页面交互，而非评分静态截图。每轮循环后 Generator 决策：在当前方向迭代，还是彻底转向。

### 全栈开发的三 Agent 架构

**Planner**：将 1-4 句简单 prompt 扩展为完整产品规格，强调功能范围而非实现细节，自动寻找 AI 功能切入点。

**Generator**：按 Sprint 工作（一次一个功能），每个 Sprint 完成后自评后交 QA。

**Evaluator**：通过 Playwright 实际点击运行中的应用（而非代码审查），按合同标准打分，低于阈值则 Sprint 失败，反馈给 Generator。

**Sprint 合同**：Generator 和 Evaluator 在编码前协商清楚"完成"的定义，弥合高层产品规格与可测试实现之间的鸿沟。

---

## LangChain 的改进配方

核心四步，将 Terminal Bench 得分从 52.8% 提升至 66.5%：

### 1. Build-Verify 循环
在系统提示中明确四步流程：
- **Plan**：读取任务、扫描代码库、制定计划（含验证思路）
- **Build**：按计划实现，内置测试（正向+边缘案例）
- **Verify**：运行测试，逐字对比原始规格（不是对比自己的代码）
- **Fix**：分析错误，回到规格，修复

`PreCompletionChecklistMiddleware`：拦截 Agent 退出，强制执行一次验证 pass。

### 2. 环境上下文注入
- `LocalContextMiddleware`：启动时自动映射目录结构、发现可用工具
- 告知 Agent 其工作将被自动化测试评分，促进规范化输出
- 注入剩余时间预警，引导 Agent 转向验证阶段

### 3. Loop 检测
`LoopDetectionMiddleware`：追踪每文件的编辑次数，超过阈值后提示 Agent 重新考虑方案。防止"末日循环"（对同一个 broken 方案微调10次以上）。

### 4. 推理三明治（Reasoning Sandwich）
推理算力按阶段分配：规划用 xhigh，执行用 high，验证用 xhigh。单纯全程 xhigh 因超时反而得分更低。

---

## Trace 分析：Harness 改进的驱动力

LangChain 的"Trace 分析 Skill"工作流：
1. 从 LangSmith 拉取实验 Traces
2. 并行启动错误分析子 Agent → 主 Agent 综合发现和建议
3. 人工验证，针对性修改 Harness

类似 Boosting：聚焦上一轮的错误。**关键注意**：过拟合特定任务的改动会导致其他任务回归，人工审查必不可少。

---

## Harness 的生命周期原则

**从简单开始，按需增加复杂度（来自 Anthropic *Building Effective Agents*）：**
> 每个 Harness 组件都编码了一个假设——"模型自己做不到这件事"。这些假设值得定期检验，因为模型在不断进步。

**随模型迭代重新审视 Harness：**
- 新模型 → 逐个删除 Harness 组件，观察对性能的影响
- Opus 4.6 发布后，Rajasekaran 移除了 Sonnet 4.5 需要的 sprint 分解和 context reset，性能不降反升

**本地 Harness 的根本局限（来自 [[claude-managed-agents]]）：**

> "本地的 Harness 是徒劳的，因为随着模型迭代把问题本身解决，针对旧模型局限而精心设计的 harness 便失去了存在的意义。" — 马东锡 (@dongxi_nlp)

这一洞见指向了 Harness 工程的终极悖论：自建 Harness 追求的是针对当前模型局限的最优补丁，但 Anthropic 最了解自家模型，可以在调度框架层针对模型特性做最优设计，并随每次模型升级同步更新——这正是 Claude Managed Agents 的核心价值主张。**每个 Harness 组件都在隐式假设"模型不能自己解决这个问题"，而托管化 Harness 将这一假设的验证与更新转交给了模型原厂。**

**Harnessability（可 Harness 性）：**
- 强类型语言天然具备类型检查 Sensor
- 有清晰模块边界的代码库可添加架构约束规则
- 技术债严重的遗留系统最需要 Harness，但也最难构建

**Ambient affordances（环境可供性，Ned Letcher）：** 环境自身的结构性属性，使系统对 Agent 更具可读性、可导航性和可操作性。绿地项目可从第一天起嵌入 Harnessability；遗留系统则面临最需要但最难构建的两难。

**Ashby 必要多样性定律（Harness 模板的理论依据）：** 调节器必须至少与被调节系统具有同等多样性。编码 Agent 几乎可产出任何内容，但承诺特定服务拓扑后，输出空间收窄，全面 Harness 更可实现——定义拓扑是一种多样性压缩手段，也是标准化 Harness 模板的前提。

**实用建议（HumanLayer）：**
- 偏向出货（bias towards shipping），失败后再修，而不是预防性过度配置
- 团队通过仓库级配置共享经过验证的 Harness
- 优化迭代速度，而非"一次性 1-shot 成功率"

---

## 人类的角色

人类开发者携带着隐性 Harness：吸收的惯例与最佳实践、对复杂度的感知、社会问责（提交记录上的名字）、组织记忆（哪些技术债是业务容忍的）。Agent 没有这些：无本能厌恶、无直觉判断、无组织感知。

> Harness 是将人类开发者经验外化和显式化的尝试，但只能做到有限程度。**好的 Harness 不必消除人类输入，而是将其引导到最重要的地方。** —— Böckeler

---

## 规模化实践案例

| 团队 | 实践 | 对应 Harness 类型 |
|------|------|-----------------|
| OpenAI | 自定义 linter + 结构测试；定期 Agent"垃圾回收"扫描漂移并提议修复 | 计算型 Sensor + 推理型 Sensor |
| Stripe Minions | pre-push hooks 按启发式运行相关 linter；"蓝图"将 Sensor 嵌入工作流 | 计算型 Sensor，强调左移 |
| Thoughtworks | 混合型 Sensor 处理架构漂移，"看门人军队"提升代码质量 | 计算型 + 推理型混合 |

---

## AI 记忆外化的历史演化

（来源：腾讯研究院综合梳理）

| 阶段 | 代表系统 | 记忆形式 | 问题 |
|------|---------|---------|------|
| 第一代 | AutoGPT | 纯文本文件 | 无结构，难以导航 |
| 第二代 | Devin | 结构化面板 | 信息分类但仍被动 |
| 第三代 | Claude Code | `CLAUDE.md` + scratchpad | 外化+强制工作流 |

**关键认知跃升**：单纯"把记忆放到外面"不够，必须同时"强制执行访问和更新的工作流程"。Anthropic 的管理制度（JSON 物理锁、三步唤醒、Git 存档、Context Reset）正是这一跃升的体现。

---

## 补偿面（Compensation Surface）

（来源：腾讯研究院综合，Yousa 博阳）

**核心框架**：Harness 中每个组件存在的理由，不是"它能做什么"，而是"**模型做不到什么**"。Harness 是对当前模型局限的临时补偿，而非永久结构。

**补偿面的双重运动**：
- **迁移**：模型能力提升 → 旧补偿组件变冗余 → 拆除（如 Opus 4.6 发布后 Context Reset 被移除）
- **膨胀**：新能力边界出现 → 催生新约束 → Harness 向基础设施演化

**演化循环**：
```
模型变强 → 旧约束变冗余 → 拆除
       ↓
新能力边界出现 → 新 Harness 机制 → 继续演化
```

> "护城河不在 Harness 的厚度，在**迁移的速度**。"

竞争力的本质：感知到模型能力边界移动后，以多快速度重构 Harness。

---

## Claude Code 内部系统（源码发现）

通过 51.2 万行泄露 TypeScript 源码分析，发现三个超出公开工程文章范围的内部系统：

| 系统名 | 类型 | 功能 |
|--------|------|------|
| **KAIROS** | 后台守护程序 | 自主判断执行时机，不依赖用户触发 |
| **YOLO Classifier** | 自适应权限系统 | 学习用户历史拒绝模式，动态调整操作权限阈值 |
| **Hooks** | 开放平台架构 | 允许企业和社区在生命周期节点挂载自定义检查逻辑 |

**意义**：这三个系统揭示了 Harness 的演化方向——从"静态配置"到"自适应基础设施"。YOLO Classifier 尤其值得关注：Harness 本身开始学习用户行为，而不只是执行预设规则。

---

## Harness 的开放问题

当前工程实践尚未解决的挑战（Böckeler 2026-04-02）：

1. **Harness 一致性**：如何确保 Guides 与 Sensors 随系统增长不互相矛盾？
2. **冲突权衡**：当前馈与反馈信号指向不同方向时，Agent 能做出合理决策吗？
3. **Harness 覆盖率**：Sensors 不触发是质量好还是检测盲区？需要类似代码覆盖率的评估方法
4. **控制系统工具**：跨生命周期步骤散布的控制需要统一配置和推理的工具
5. **行为 Harness**：功能正确性的可靠检测仍是最大未解之题

---

## 关联主题

- [[agent-architecture]] — 多 Agent 编排模式（编排者-工作者、评估-优化器）在 Harness 中的具体实现
- [[agent-evaluation]] — Evaluator Agent、LLM-as-judge 是 Inferential Sensor 的核心形式
- [[tool-design]] — MCP Server 设计、工具描述优化是 Harness 的关键组成部分
- [[agent-first-engineering]] — 大规模 Agent 工程中的代码仓库级 Harness（AGENTS.md、linter、垃圾回收）
- [[llm-wiki-pattern]] — wiki 的 Schema 层（CLAUDE.md）与 Lint 操作分别对应 Guide 和 Computational Sensor
- [[mcp]] — MCP Server 是 Harness 工具扩展配置面的核心实现形式
- [[claude-managed-agents]] — 托管化 Harness 的终点：Anthropic 将最优 Harness 作为服务出售，本地 Harness 的局限性分析
- [[effective-harnesses-long-running-agents]] — 来源专文：Justin Young 双 Agent 方案、feature_list.json、四类失败模式
- [[harness-design-long-running-apps]] — 来源专文：Rajasekaran GAN 式三 Agent 架构、Sprint 合同、前端设计评分标准
- [[harness-engineering-for-coding-agent-users]] — 来源专文：Böckeler Guides/Sensors 框架、三类调控维度、Harnessability
- [[improving-deep-agents-with-harness]] — 来源专文：LangChain Build-Verify 循环、Loop 检测、推理三明治
- [[skill-issue-harness-engineering]] — 来源专文：HumanLayer 六大配置面实战
- [[effective-cursor]] — Cursor Rules 系统是 Guides 框架的实践案例；四种工作模式体现控制流设计
- [[feedback-flywheel]] — 反馈飞轮是 Harness Guides 层的团队级持续维护机制
- [[coding-agent-components]] — Raschka 六组件框架与 Harness 各配置面形成互补映射
- [[agent-engineering-guide]] — Agent 工程全景综合（OpenClaw 架构、记忆系统、多 Agent 组织、可观测性）
- [[harness-engineering-principles]] — @hylarucoder 六原则的简洁提炼：地图原则、可机械验证、计划一等工件、卡住修环境
- [[self-evolving-agent-case-study]] — yoyo 自进化 Agent：Harness 作为循环系统（技术/经济/社会三层约束）的极端案例
- [[claude-code-worktree]] — Per-worktree `.claude/settings.json` 和 PreToolUse hook 是 Hooks + Sub-agents 配置面的具体实例；集成分身是上下文防火墙的人工编排版
- [[harness-frontend-patterns]] — 前端特化综合指南：GAN 式评估循环、六大配置面前端实践、Build-Verify 循环、Ambient Affordances
- [[long-running-agent-state]] — 跨会话状态管理综合指南：feature_list.json + HANDOFF.md + 时间加权记忆 + 三层约束模型
- [[anatomy-of-agent-harness]] — 12个生产级 Harness 组件、7大架构决策、五框架对比（Claude/OpenAI/LangGraph/CrewAI/AutoGen）、脚手架隐喻、协同进化原则
- [[externalization-framework]] — 从认知科学视角统一的 Memory/Skills/Protocols/Harness 外化框架（SJTU/CMU arxiv 论文）
- [[loop-engineering]] — Harness 的楼上一层：定时触发、自我喂养、自动派生 helper 的循环系统（Osmani 五大件 / LangChain 四层栈 / Ng 三时间尺度）
- [[stateless-loop-mechanics]] — 无状态循环的工程手册：确定性检查、窄上下文构建、隔离、刹车、四种死法
- [[reward-hacking-defense]] — 验证循环的加固：checker 自身被骗时的三层防御（gate + 跨模型对抗 judge）
