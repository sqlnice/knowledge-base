# 前端项目的 Harness 模式

前端 Agent 工程面临三重挑战：将主观的设计质量转化为可评分规格、在多会话间维持设计系统约束的高保真度、以及应对长时间自主运行中的 Context Rot。本文综合 GAN 式评估循环、六大配置面前端特化指南、Build-Verify 循环实战配方，以及 Ambient Affordances 概念，形成前端项目 Harness 工程的完整实践指引。

---

## GAN 式设计评估：Generator-Evaluator 循环

*来源：[[harness-design-long-running-apps]]，Prithvi Rajasekaran，Anthropic，2026-04-08*

### 核心问题：Agent 自评太宽容

Agent 评估自己生成的设计时，天然倾向于自我辩护——即使人眼可见质量平庸，也会给出正面评价。解决方案是分离 Generator 和 Evaluator，使用独立的 Agent 承担批判性评估角色。

### 四项评分标准（按重要性排序）

1. **设计质量（Design Quality）**：颜色、排版、布局、图像是否形成有凝聚力的整体？是否具有独特气质？
2. **原创性（Originality）**：是否有定制化决策？还是套用模板/库默认值/"AI 风格"（紫色渐变 + 白色卡片）？
3. **工艺（Craft）**：字体层级、间距一致性、色彩和谐、对比度——这是门槛要求而非创意要求
4. **功能性（Functionality）**：用户能否理解界面并完成任务？

**设计选择**：重点惩罚设计质量和原创性不足（AI 默认倾向），工艺和功能 Claude 本身表现较好。

### 两 Agent 评估循环

**Generator（生成者）**：基于产品规格和 Evaluator 反馈，设计并实现界面；每次迭代完成后，将设计决策、代码和截图提交评估。

**Evaluator（评估者）**：使用 **Playwright MCP 直接在线上页面交互**（而非评分静态截图），按四项标准给分，并给出结构化反馈：哪个维度不足、具体改进建议。

- 每轮循环后 Generator 决策：在当前方向继续，或**彻底转向**（完全重新设计布局）
- 典型完整运行：5-15 次迭代，约 4 小时

**关键区别**：Playwright 交互式测试而非静态截图评分，能发现纯视觉截图无法检测的交互问题。

### 全栈开发：三 Agent 架构

**Planner**：接收 1-4 句简单 prompt，扩展为完整产品规格；聚焦功能范围和高层技术设计，避免过早指定实现细节；主动寻找 AI 功能切入点。

**Generator**：按 Sprint 工作（一次一个功能）；每个 Sprint 完成后自评，再交 Evaluator QA。

**Evaluator**：通过 Playwright 点击运行中的应用（而非代码审查），测试 UI 功能、API 端点、数据库状态；每项指标有硬性阈值，任一低于阈值则 Sprint 失败。

### Sprint 合同：弥合规格与实现的鸿沟

Generator 和 Evaluator 在编码**前**协商"完成"的定义：
- Generator 提议将构建什么、如何验证成功
- Evaluator 审查提案确保方向正确
- 双方达成一致后才开始编码

Sprint 合同是弥合高层产品规格与可测试实现之间鸿沟的关键机制。

### 模型演化对 GAN 架构的影响

**Opus 4.6 发现**：Rajasekaran 移除了 Sprint 分解和 Context Reset 后，性能不降反升。

**推论**：GAN 循环不是一成不变的——随模型能力进化，循环的必要性需要重新验证。Evaluator 的价值取决于任务是否超出当前模型的自主能力边界，该边界随模型进步外移。

---

## Guides 与 Sensors：前端双向反馈框架

*来源：[[harness-engineering-for-coding-agent-users]]，Birgitta Böckeler，Martin Fowler Blog，2026-04-02*

### 两个方向

| 方向 | 功能 | 前端示例 |
|------|------|---------|
| **Guides（前馈）** | 提前告知 Agent 该如何做 | CLAUDE.md、design-system skill、组件 API 参考 |
| **Sensors（反馈）** | 检测问题并提供修正信号 | TypeScript、ESLint、Playwright、Review Agent |

### 两类 Sensor

| 类型 | 特征 | 前端示例 |
|------|------|---------|
| **Computational（计算型）** | 确定性、毫秒级、成本低 | TypeScript 类型检查、ESLint 规则、单元测试、视觉回归测试 |
| **Inferential（推理型）** | 语义化、非确定性、昂贵（调用 LLM）| Review Agent、设计质量评估（Evaluator Agent）|

**最佳实践**：计算型 Sensors 先行（便宜且可靠），推理型 Sensors 用于覆盖语义层面的问题。

### 三类调控维度

1. **可维护性 Harness**：重复组件、圈复杂度、测试覆盖率、设计系统遵从度
2. **架构适应性 Harness（Fitness Functions）**：Bundle 大小预算、Core Web Vitals 阈值、模块边界约束
3. **行为 Harness**（最难）：功能正确性——产品规格 + 自动化测试 + 人工验证

### Ambient Affordances（环境可供性）

Ned Letcher 概念：环境自身的结构性属性，使系统对 Agent 更具可读性、可导航性和可操作性。

**前端实践**：从项目第一天起建立设计 token 体系、组件边界规范、统一的文件命名约定——这些结构性约束就是天然的 Ambient Affordance。绿地项目可从第一天起嵌入 Harnessability；遗留系统则面临"最需要却最难构建"的两难。

---

## 六大配置面：前端特化指南

*来源：[[skill-issue-harness-engineering]]，HumanLayer，Kyle，2026-03-12*

### 1. CLAUDE.md / AGENTS.md

**前端特化内容**：
- 明确前端技术栈（React/Vue 等）和版本要求
- 定义设计系统引用（颜色体系、排版规范、组件库来源）
- 禁止项：不使用未经授权的第三方 UI 库、避免过度定制 CSS-in-JS
- 输出规范：文件结构、命名约定、注释规范

**地图原则** *（来源：[[harness-engineering-principles]]，@hylarucoder）*：本文件是**地图，不是百科全书**。保持 ~100 行，指向 `docs/` 深层（`docs/frontend-arch.md`、`docs/design-system.md`、`docs/a11y-guide.md`）。越长越容易被模型忽略——这是 context budget 问题，不只是"好读"的问题。

**警告**：ETH Zurich 研究发现，LLM 自动生成的 agentfile **降低**性能（+20% token 消耗，不提升成功率）。最佳实践是**人工精写**。

---

### 2. MCP Servers（工具扩展）

**前端常见场景**：

| MCP 类别 | 用途 |
|---------|------|
| **设计工具** | Figma API（元件管理、导出）、色彩提取 |
| **前端工具链** | npm CLI、vite/webpack 配置查询 |
| **浏览器自动化** | Playwright MCP（E2E 测试、视觉验证、Evaluator Agent 交互式评分）|
| **资源优化** | 图像压缩、字体加载优化 |

**工具减法原则** *（来源：[[tool-design]]）*：工具描述注入系统提示；工具过多导致"愚蠢区"（模型开始胡乱调用）。可用 6 个示例用法替代完整 MCP 工具集，节省数千 token。

**安全警告** *（来源：[[agent-security]]）*：MCP 工具描述**注入系统提示**——这是**提示注入的直接攻击向量**。Figma、Storybook 等 MCP 中若嵌入隐藏指令，Agent 将直接执行。仅连接来源可信、代码可审计的 MCP Server。

---

### 3. Skills（技能）：SOUL.md + SKILL.md 两层架构

*来源：[[soul-skill-architecture]]，@Linsongrong1；[[skills-classification]]，Thariq Shihipar，Anthropic*

#### 两层架构

```
SOUL.md（身份层）               SKILL.md（程序层）
━━━━━━━━━━━━━━━━━━━━━━━        ━━━━━━━━━━━━━━━━━━━━━━━
Who you are                    How you do things
项目价值观和行为原则              操作流程和踩坑记录
变化频率：极低                    变化频率：随实践持续迭代
Agent 自我认同的稳定锚点          可被不断扩充的知识库
```

**SKILL.md 核心洞见**：**把失败记录写进 Skill 比成功经验更有价值**——训练数据中不存在的项目特有边界情况，只有显式写入才能让 Agent 跳过重复试错。

```markdown
# SKILL.md — Frontend CDP 操作踩坑

## ❌ 踩坑记录
- CDP 远程 fill() 直接调用无响应 → 原因：pointer-events: none
  修复：先设置 pointer-events: auto 再调用 fill()
- type() 在 Shadow DOM 内失效 → 改用 evaluate 直接赋值
```

#### 前端九种 Skills 类型（含实例）

Skills 不只是 Markdown 文件——它们是**文件夹**，可包含脚本、资源、数据、脚手架代码。

| 类型 | 前端应用示例 |
|------|------------|
| **1. 库与 API 参考** | `design-system`（设计 token、组件 props、边界情况）|
| **2. 产品验证** | `signup-flow-driver`（Playwright 跑完注册→邮件→引导流程）|
| **3. 数据获取与分析** | `funnel-query`（注册→激活→付费转化的跨表关联方法）|
| **4. 业务流程自动化** | `weekly-recap`（PR + 工单 + 部署记录 → 格式化周报）|
| **5. 代码脚手架** | `create-component`（新建带测试、Storybook、样式的完整组件）|
| **6. 代码质量审查** | `adversarial-review`（独立子 Agent 挑刺，迭代至问题退化）|
| **7. CI/CD 与部署** | `babysit-pr`（监控 PR → 重试不稳定 CI → 解决合并冲突）|
| **8. 运维手册** | `css-regression-debug`（视觉回归 → 工具排查 → 结构化报告）|
| **9. 基础设施运维** | `bundle-size-audit`（分析 bundle 突增 → 识别大依赖）|

**关键技巧**：`description` 字段是**给模型看的路由条件**，写触发场景而非功能描述。

```
.claude/skills/
├── design-system/          # 类型1：库与 API 参考
│   ├── SKILL.md            # 设计 token、排版规范（含踩坑记录）
│   ├── tokens.json         # 实际 token 数据
│   └── components/         # 组件 API 参考
├── a11y/                   # 类型2：产品验证
│   ├── SKILL.md            # WCAG 检查清单（含常见失败场景）
│   └── scripts/axe-scan.sh
├── performance/            # 类型8/9
│   └── SKILL.md            # Core Web Vitals、图像优化
└── responsive-design/
    └── SKILL.md            # 断点、移动优先策略
```

**重要**：Skill Pack 层的有效性依赖模型的**指令遵循能力**。需要强制保障的规则应使用 Hooks 实现，而非仅靠 SKILL.md 描述。

---

### 4. Sub-agents（上下文防火墙）

**核心价值**：解决 **Context Rot**——随对话轮次增加，注意力被稀释、早期错误干扰后续推理，呈指数级恶化。每个 Sub-agent 在独立上下文窗口中运行，父 Agent 只接收干净的结构化结果。

| Sub-agent | 职责 | 返回格式 |
|-----------|------|---------|
| **代码库探索** | 目录遍历、文件查询 | 结构化概览（不保留中间步骤）|
| **设计系统审计** | 扫描组件库、发现死代码或重复定义 | 审计报告 |
| **响应式测试** | 多视口宽度下 Playwright 测试 | 失败列表 + 截图引用 |
| **构建优化** | 分析 bundle 大小、识别重体积依赖 | 优化建议 |
| **Evaluator Agent** | GAN 循环中的质量评估 | 四维评分 + 改进建议 |

**成本-质量权衡**：父 Agent 使用 Opus（高质量），子 Agent 使用 Sonnet/Haiku（成本更低）。

**安全原则** *（来源：[[agent-security]]）*：子 Agent 的系统提示**只包含三节**（Tooling、Workspace、Runtime），不包含 Skills 和 Memory——避免权限外泄。

---

### 5. Hooks（控制流）

| Hook 类型 | 前端应用 | 实现 |
|----------|---------|------|
| **验证 Hook** | 代码完成后自动运行 ESLint、Prettier、TypeScript | `exit code 2` 强制 Agent 继续 |
| **测试 Hook** | 提交前运行单元测试和 E2E 测试 | 测试失败则 Agent 继续调试 |
| **构建 Hook** | 验证构建不报错（`npm run build`） | 构建失败返回错误，Agent 修复 |
| **安全 Hook** | 拦截对不可变文件的写操作 | PreToolUse 检查路径 |
| **通知 Hook** | 完成后发 Slack / 创建 PR / 触发预览环境 | 集成 CI/CD 流程 |

> "rule + hook，hook 是基本盘，rule 在长对话经常不被遵循。" — @mylifcc *（来源：[[harness-engineering-principles]]）*

Rules（prompt 层）在长对话中**衰减**；Hooks（程序层）是可信的强制执行机制。对于前端不可妥协的约束（如禁止直接修改设计 token），应使用 Hook，不应依赖 CLAUDE.md 描述。

---

### 6. Back-pressure（反压）

**关键原则**：验证输出必须**上下文高效**——成功静默，失败只输出错误，避免 4000 行成功日志污染上下文。

```bash
# 类型检查反压（只返回前 20 个错误）
tsc --noEmit 2>&1 | grep "^src/" | head -20

# 样式一致性（只返回违反行号和规则 ID）
stylelint src/ --max-warnings 0

# 性能反压：Lighthouse CI → 只输出失败指标
# ✗ LCP: 2.8s (expected < 2.5s)
# ✗ CLS: 0.15 (expected < 0.1)
```

---

## Build-Verify 循环：LangChain 实战配方

*来源：[[improving-deep-agents-with-harness]]，LangChain，2026-02-18*

LangChain 仅改 Harness（模型不换），将 Terminal Bench 2.0 得分从 52.8% → 66.5%（+13.7 分，Top 30 外 → Top 5）。

### 四步循环

**Plan**：读取任务规格 → 扫描代码库（了解结构、design tokens、组件库）→ 制定计划含验证思路

**Build**：按计划实现 → 内置测试（正向测试 + 边缘案例）→ 各断点的视觉测试

**Verify**：运行所有测试 → **逐字对比原始规格**（而非对比自己的代码）→ 验证响应式、a11y、性能

**Fix**：分析错误，回到规格 → 修复并重复

### 推理三明治

| 阶段 | 推理档位 | 原因 |
|------|--------|------|
| Plan（规划）| xhigh | 需要深度理解规格、架构 |
| Build（实现）| high | 执行力够，不需最高档 |
| Verify（验证）| xhigh | 需要精细对比、缺陷发现 |

**反直觉发现**：单纯全程 xhigh 因超时反而得分更低。

### 关键中间件

- **`PreCompletionChecklistMiddleware`**：拦截 Agent 退出，强制执行一次验证 pass
- **`LocalContextMiddleware`**：启动时自动映射目录结构、发现 npm scripts、扫描 `package.json` 和 `design-tokens.js`
- **`LoopDetectionMiddleware`**：追踪每文件的编辑次数，超过阈值后提示 Agent 重新考虑方案，防止"末日循环"

---

## 六条工程原则（前端应用）

*来源：[[harness-engineering-principles]]，@hylarucoder，2026-04-12*

| 原则 | 前端实践 |
|------|---------|
| **1. 仓库即记录系统** | 设计决策、组件弃用记录、架构选型都必须落地为 versioned artifact；不在 repo 里的知识对 Agent 不存在 |
| **2. 本文件是地图** | AGENTS.md 保持 ~100 行，指向 `docs/frontend-arch.md`、`docs/design-system.md` 等，不放百科全书 |
| **3. 把品味编码为规则** | 用 ESLint 规则强制设计系统 token 用法，而非用文字描述"应该用 token"；可机械验证 > 散文指南 |
| **4. 计划是一等工件** | 前端重构计划、设计迁移计划存于 `docs/exec-plans/`，versioned，不放在脑子或 prompt 里 |
| **5. 持续垃圾回收** | Agent 产生技术债的速度远高于人工，必须配套高频清理机制；迭代回顾时清理过时的 Harness 内容 |
| **6. 卡住时修环境** | Agent 无法处理 CSS 变量替换 → 不是反复重试，而是写进 SKILL.md 踩坑记录 |

---

## 前端 Harness 的补偿面演化

*来源：[[harness-engineering]]，补偿面（Compensation Surface）框架*

每个 Harness 组件的存在理由是"模型做不到这件事"，而非"它能做什么"。随着模型迭代：

| Harness 组件 | 当时解决的问题 | 模型升级后的命运 |
|-------------|-------------|---------------|
| Sprint 分解合同 | 旧模型无法持续长任务 | Opus 4.6 天然支持，被彻底移除 |
| Context Reset | Sonnet 4.5 接近极限时"上下文焦虑" | Opus 4.6 焦虑消失，变成累赘 |
| GAN Evaluator | 当前模型无法准确自我评估 | 随模型能力提升，必要性动态变化 |

**前端团队行动建议**：每次大模型升级后，逐个删除 Harness 组件，观察性能是否真的下降。问："这个解决了模型的哪个局限？该局限今天还存在吗？"

---

## 关联主题

- [[harness-engineering]] — Harness 工程综合页，含补偿面框架、六大配置面原理
- [[harness-design-long-running-apps]] — GAN 式架构和 Sprint 合同的原始来源
- [[harness-engineering-for-coding-agent-users]] — Guides & Sensors 框架、Ambient Affordances 完整论述
- [[skill-issue-harness-engineering]] — 六大配置面的原始来源文章
- [[improving-deep-agents-with-harness]] — Build-Verify 循环、Loop 检测、推理三明治的工程实现
- [[harness-engineering-principles]] — 六原则原始来源（@hylarucoder），含 SOUL.md + SKILL.md 完整论述
- [[soul-skill-architecture]] — SOUL.md + SKILL.md 两层架构的专题 wiki
- [[skills-classification]] — 九种 Skills 类型完整分类
- [[agent-security]] — MCP 注入风险、不可变文件安全架构、凭证代理边界
- [[long-running-agent-state]] — 跨会话状态管理：feature_list.json + HANDOFF.md + 时间加权压缩
- [[feedback-flywheel]] — 团队级 Harness 维护机制：四种信号类型与前端团队四种节奏
- [[observability]] — Trace 分析、Pass@k vs Pass^k，可观测性驱动 Harness 改进

---

## 来源

综合自：
- Anthropic / Prithvi Rajasekaran: *Harness Design for Long-Running Application Development* (2026-04-08)
  - `raw/Harness design for long-running application development.md`
- Martin Fowler Blog / Birgitta Böckeler: *Harness Engineering for Coding Agent Users* (2026-04-02)
  - `raw/Harness engineering for coding agent users.md`
- HumanLayer / Kyle: *Skill Issue: Harness Engineering for Coding Agents* (2026-03-12)
  - `raw/Skill Issue Harness Engineering for Coding Agents.md`
- LangChain: *Improving Deep Agents with Harness Engineering* (2026-02-18)
  - `raw/Improving Deep Agents with harness engineering.md`
- @hylarucoder: *Harness Engineering 六原则* (2026-04-12)
  - `raw/hylarucoder-harness-engineering-principles.md`
- Thariq Shihipar / Anthropic: *构建 Claude Code 的经验：我们如何使用 Skills* (2026-03-18)
  - `raw/构建 Claude Code 的经验：我们如何使用 Skills.md`
