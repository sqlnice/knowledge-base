# Harness 工程：用户视角的框架（Böckeler，Martin Fowler Blog）

Birgitta Böckeler 从编码 Agent 用户的视角，为 Harness 工程提供了一套系统性框架。核心模型：Harness = **Guides（引导）** + **Sensors（传感器）**，按方向（前馈/反馈）和执行类型（计算型/推理型）组织，目标是提高 Agent 首次做对的概率，并在问题触达人工审查前完成自我修正。

**来源：** Martin Fowler Blog - *Harness Engineering for Coding Agent Users* (Birgitta Böckeler, 2026-04-02)  
**链接：** https://martinfowler.com/articles/harness-engineering.html  
**注：** 本文为 2026-04-02 发布的**完整版文章**，取代 2026-02-17 的早期 memo。`raw/harness-engineering.md` 包含全文及图片。

---

## Harness 的边界定义

```
┌──────────────────────────────────────┐
│  用户 Harness（User Harness）         │  ← 用户配置的外层（本文聚焦）
│  ┌────────────────────────────────┐  │
│  │  构建者 Harness（Builder）      │  │  ← Claude Code 内置的编排系统
│  │  ┌──────────────────────────┐  │  │
│  │  │      Model（模型）        │  │  │
│  │  └──────────────────────────┘  │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
```

用户 Harness 的两个目标：
1. **提高 Agent 首次做对的概率**
2. **在问题触达人工审查前自我修正**

---

## Guides（前馈）与 Sensors（反馈）

| 方向 | 功能 | 代表示例 |
|------|------|---------|
| **Guides（前馈）** | 事前告知 Agent 该如何做 | CLAUDE.md、Skills、参考文档、代码规范 |
| **Sensors（反馈）** | 检测问题并提供修正信号 | 静态分析、测试套件、Review Agent、类型检查 |

---

## 计算型 vs 推理型

两种执行类型，各有适用场景：

| 类型 | 执行者 | 特点 | 示例 |
|------|--------|------|------|
| **Computational（计算型）** | CPU | 确定性、毫秒级、可在每次变更运行 | Linters、类型检查、测试、ArchUnit |
| **Inferential（推理型）** | GPU/NPU | 语义化、非确定性、更昂贵 | AI Code Review、LLM-as-Judge |

**原则：** 计算型 Sensors 先行（便宜且可靠），推理型 Sensors 用于覆盖语义层面的问题。

---

## 质量左移（Keep Quality Left）

参考持续集成/持续交付的思维：越早发现问题，修复成本越低。Sensors 需要按成本、速度和关键性分布在变更生命周期中：

```
提交前          集成前         集成后（pipeline）      持续监控
  │               │                 │                   │
LSP、AGENTS.md  /code-review     /architecture-review  死代码检测
Skills         eslint、semgrep  mutation testing       SLO 监控
               npm run coverage  完整重跑前阶段          依赖扫描
```

---

## 三类调控维度

### 1. 可维护性 Harness（最易构建）
调控内部代码质量：重复代码、圈复杂度、测试覆盖率、架构漂移、风格违规。
- 计算型 Sensor：可靠检测结构性问题
- 推理型 Sensor：处理语义性问题（语义重复代码、过度工程化），但非确定性

**当前盲区：** 问题误诊、需求误解、过度设计——这些 Sensor 无法可靠检测。

### 2. 架构适应性 Harness（Fitness Functions）
调控架构特性：性能要求、模块边界、可观测性规范。
- 前馈：描述性能要求的 Skills
- 反馈：性能测试、模块边界检查（ArchUnit）

### 3. 行为 Harness（最难，仍待解决）
调控功能正确性。当前主流做法：
- 前馈：功能规格说明
- 反馈：AI 生成测试套件（覆盖率检查）+ 人工测试

问题：过度依赖 AI 生成的测试，这些测试可能与代码一样有缺陷。`approved fixtures` 模式在部分场景有效但不通用。

---

## 转向循环（Steering Loop）

人类的角色是**持续迭代 Harness**：每当问题重复出现，就改进前馈和反馈控制，减少未来出现此问题的概率。

人可以借助 AI 来改进 Harness 本身：用 Agent 生成结构测试草稿、从观察到的模式中提炼规则、创建自定义 linter、从代码考古中生成操作指南。

---

## Harnessability（可 Harness 性）

不同代码库对 Harness 的接受度不同：

- **强类型语言**：天然具备类型检查 Sensor
- **清晰模块边界**：可添加架构约束规则
- **框架抽象（如 Spring）**：隐式减少 Agent 需要关心的细节

**绿地 vs 遗留系统：**
- 绿地团队：从第一天起就可以将 Harnessability 构建进技术决策
- 遗留系统：Harness 最需要但最难构建

### Ambient affordances（环境可供性）

Ned Letcher 提出的概念：Agent 环境自身的结构性属性，使其对 Agent 更具可读性、可导航性和可操作性。  
绿地项目可从第一天起将 Harnessability 嵌入技术决策；遗留系统则面临最难但最需要 Harness 的两难困境。

---

## Harness 模板（未来方向）

企业通常有几种常见的服务拓扑（业务 API 服务、事件处理服务、数据仪表盘），这些拓扑将演化为 **Harness 模板**：为特定技术栈和架构捆绑 Guides + Sensors 的标准包。

挑战：与服务模板相同的版本控制和贡献问题，且非确定性组件更难测试。

### Ashby's Law 与拓扑约束

[Ashby 必要多样性定律](https://en.wikipedia.org/wiki/Variety_(cybernetics)#Law_of_requisite_variety)：调节器必须至少与被调节系统具有同等的多样性，且只能调节其有模型的事物。  
编码 Agent 几乎可以生成任何东西，但承诺特定拓扑后，输出空间收窄，全面的 Harness 更可实现。  
**定义拓扑是一种多样性压缩手段**，也是 Harness 模板得以标准化的前提。

---

## 人类的角色

人类开发者携带着隐性 Harness：吸收的惯例与最佳实践、对复杂度的感知、提交记录上的名字（社会问责）、对团队目标和技术债取舍的组织记忆。  
Agent 没有这些：无社会问责、无对 300 行函数的本能厌恶、无"我们这里不这么做"的直觉。

> Harness 是将人类开发者经验外化和显式化的尝试，但只能做到有限程度。  
> **好的 Harness 不必消除人类输入，而是将其引导到最重要的地方。**

---

## 实践案例

- **OpenAI 团队**：自定义 linter + 结构测试分层执行；定期"垃圾回收"扫描漂移并让 Agent 提议修复。结论："我们最难的挑战现在集中在设计环境、反馈循环和控制系统上。"
- **Stripe Minions**：pre-push 钩子按启发式规则运行相关 linter；"蓝图"将反馈 Sensor 嵌入 Agent 工作流；强调"反馈左移"的重要性。
- **Thoughtworks 团队**：混合计算型+推理型 Sensor 处理架构漂移，如自定义 linter 提升 API 质量、"看门人军队"提升代码质量。
- **计算型 Sensor 复兴**：Mutation testing、结构测试过去使用率偏低，现在借助 Agent 构建成本降低而重获重视。

---

## 开放问题

文章识别的待解难题：

1. 随 Harness 增长，如何保持 Guides 与 Sensors 不自相矛盾？
2. 当前馈指令和反馈信号指向不同方向时，Agent 能做出合理权衡吗？
3. Sensors 从不触发——是代码质量高，还是检测机制不足？
4. 需要类似代码覆盖率的 **Harness 覆盖率**评估方法
5. 跨交付步骤散布的控制需要工具来统一配置、同步和推理
6. **行为 Harness** 的可靠性仍是最大未解之题

---

## 关联主题

- [[harness-engineering]] — 本文的 Guides/Sensors 框架是 Harness 工程综合页的核心分类体系
- [[effective-harnesses-long-running-agents]] — Anthropic 的长运行 Agent 设计（Builder Harness 视角）
- [[harness-design-long-running-apps]] — Rajasekaran 的 GAN 式架构（Evaluator 是推理型 Sensor 的典型形式）
- [[agent-evaluation]] — LLM-as-judge 是推理型 Sensor 的标准形式；评估方法论与本文 Sensor 框架高度一致
- [[agent-first-engineering]] — OpenAI 大规模实践中的"janitor army"和 CI linter 是本文计算型 Sensor 的规模化版本
- [[mcp]] — MCP Server 是实现计算型和推理型 Sensors 的主要接入方式之一
- [[progressive-disclosure]] — AGENTS.md（<100 行）作为 Guides 层的入口，Skills 按需激活，是渐进式披露在 Harness 中的直接应用
- [[context-engineering]] — 五层上下文分层架构与本文 Guides（前馈）+ Sensors（反馈）框架从不同维度描述同一设计约束
