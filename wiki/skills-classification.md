# Skills 分类体系：Anthropic 内部实践

Anthropic 内部活跃使用的 Skills 已有几百个。Thariq Shihipar（Claude Code 团队工程师）将这些 Skills 梳理为 9 种反复出现的类别，并总结了编写技巧和分发策略。这是目前最权威的 Skills 实战分类体系。

> "Skills 最有意思的地方在于它们不只是 markdown 文件——它们是文件夹，可以包含脚本、资源文件、数据等，Agent 可以发现、探索和使用这些内容。"

---

## 什么不是 Skills

常见误解："Skills 只不过是 markdown 文件"。Skills 的真正价值在于：
- 它们是**文件夹**，可以包含脚本、资源、数据、脚手架代码
- 支持丰富的配置选项，包括注册动态 Hooks
- 智能体可以递归发现和使用文件夹内的内容（渐进式披露）

---

## 九种 Skills 类型

### 1. 库与 API 参考
帮助正确使用某个库、CLI 工具或 SDK，包含参考代码片段和踩坑点（gotchas）列表。

**适用**：内部库、Claude 偶尔出错的常用库
**示例**：`billing-lib`（内部计费库边界情况）、`frontend-design`（设计系统约定）

---

### 2. 产品验证
描述如何测试或验证代码是否正常工作，通常搭配 Playwright、tmux 等工具。

**技巧**：让 Claude 录制输出过程视频、在每步强制执行程序化状态断言

**示例**：
- `signup-flow-driver` — 无头浏览器跑完注册→邮件验证→引导，每步可插入状态断言
- `checkout-verifier` — 用 Stripe 测试卡驱动结账 UI，验证最终发票状态

---

### 3. 数据获取与分析
连接数据和监控体系，包含数据获取库、仪表盘 ID、常用工作流说明。

**示例**：
- `funnel-query` — 注册→激活→付费转化的跨表关联方法
- `grafana` — 数据源 UID、集群名称、问题→仪表盘对照表

---

### 4. 业务流程与团队自动化
将重复性工作流自动化为一条命令，通常依赖其他 Skills 或 MCP。

**技巧**：把之前的执行结果保存在日志文件中，帮助模型保持一致性

**示例**：
- `standup-post` — 汇总任务追踪器 + GitHub 活动 → 格式化站会汇报（delta-only）
- `weekly-recap` — 已合并 PR + 已关闭工单 + 部署记录 → 格式化周报

---

### 5. 代码脚手架与模板
为代码库中的特定功能生成框架样板代码，适合有自然语言需求、无法纯靠代码覆盖的脚手架。

**示例**：
- `new-migration` — 数据库迁移文件模板加常见踩坑点
- `create-app` — 新建内部应用，预配好认证、日志、部署配置

---

### 6. 代码质量与审查
执行代码质量标准，可含确定性脚本。可作为 Hooks 自动运行或 GitHub Action 执行。

**示例**：
- `adversarial-review` — 生成全新视角的子 Agent 挑刺，实施修复，迭代直到问题退化为吹毛求疵
- `code-style` — 强制执行 Claude 默认做不好的代码风格

---

### 7. CI/CD 与部署
帮你拉取、推送和部署代码，可能引用其他 Skills 来收集数据。

**示例**：
- `babysit-pr` — 监控 PR → 重试不稳定 CI → 解决合并冲突 → 启用自动合并
- `deploy-<service>` — 构建→冒烟测试→渐进式流量切换→指标恶化时自动回滚

---

### 8. 运维手册
接收现象（Slack 消息、告警、错误特征），引导走完多工具排查流程，生成结构化报告。

**示例**：
- `<service>-debugging` — 把现象对应到工具→查询模式，覆盖流量最大的服务
- `log-correlator` — 给定请求 ID，从所有系统拉取匹配日志

---

### 9. 基础设施运维
执行日常维护和运维操作，通常涉及破坏性操作，需要安全护栏。

**示例**：
- `<resource>-orphans` — 找到孤立的 Pod/Volume → 发到 Slack → 等待观察 → 用户确认 → 级联清理
- `cost-investigation` — 分析存储/出口带宽费用突增原因

---

## 编写 Skills 的关键技巧

### description 字段是给模型看的路由条件
Claude Code 启动时构建所有可用 Skills 及其描述的清单，用于判断"这个请求有没有对应的 Skill？"

```yaml
# ❌ 功能说明（不是路由条件）
description: "This skill helps you review code changes in Rust projects."

# ✅ 触发条件
description: "Use for PR reviews with focus on correctness."
```

### 建一个踩坑点章节
任何 Skill 中信息量最大的部分就是踩坑点章节，应根据 Claude 遇到的常见失败点逐步积累更新。

### 利用文件系统与渐进式披露
SKILL.md 只放导航和核心约束，详细内容拆到子文件：
```
.claude/skills/
└── incident-triage/
    ├── SKILL.md        # 核心约束和骨架
    ├── runbook.md      # 详细运维手册
    ├── examples.md     # 历史案例
    └── scripts/
        └── collect-context.sh
```

### 考虑好初始设置
需要用户提供配置的 Skills，在 Skill 目录下的 `config.json` 存储设置，未配置时 Agent 会自动询问用户。

### 按需 Hooks（On Demand Hooks）
Skills 可以包含只在被调用时才激活、整个会话期间保持生效的 Hooks：
- `/careful` — 只在操作生产环境时启用，通过 PreToolUse 拦截危险命令
- `/freeze` — 阻止对特定目录外的 Edit/Write 操作

---

## 分发策略

| 方式 | 适用场景 |
|------|---------|
| 提交到代码仓库（`./.claude/skills`） | 小团队、较少仓库 |
| 插件市场（Plugin Marketplace） | 规模扩大后，让团队成员自行安装 |

**插件市场管理**：不建议中心化决策，让有用的 Skills 自然涌现；获得足够关注后提 PR 移入正式市场；发布前需要审核机制，防止质量差或重复的 Skills。

---

## 衡量 Skills 效果

通过 **PreToolUse 钩子**记录 Skills 的使用情况，发现哪些 Skills 受欢迎、哪些触发频率低于预期。

---

## 与 Superpowers Skills 的对比

| 维度 | Anthropic 内部 Skills | Superpowers Skills |
|------|-------------------|--------------------|
| 来源 | Anthropic 工程师内部实践 | mickeylan 的 Claude Code 工作流扩展 |
| 分类 | 9 种功能类别 | 按工作流程阶段分类（brainstorming, debugging 等）|
| 定位 | 通用工程 Skills 体系 | 专注于软件开发流程 |

---

## 关联主题

- [[superpowers-skills]] — Superpowers 技能库，14 项工程流程技能详解
- [[claude-code-architecture]] — Claude Code 的 Skills 按需加载架构
- [[harness-engineering]] — 六大配置面（Skills 是其中之一）
- [[skill-issue-harness-engineering]] — HumanLayer 对 Skills 配置面的详解
- [[tool-design]] — Skills vs Tools 的设计边界
- [[feedback-flywheel]] — 反馈飞轮驱动 Skills 持续演化：团队每次 AI 交互的学习信号沉淀为 Skill 更新
- [[progressive-disclosure]] — 渐进式披露的专属条目：Skills 文件系统递归和 description 路由的信息架构基础

---

## 来源

- Thariq Shihipar (Anthropic Claude Code 团队): *构建 Claude Code 的经验：我们如何使用 Skills* (2026-03-18，宝玉 xp 翻译)
  - `raw/构建 Claude Code 的经验：我们如何使用 Skills.md`
  - 原文：https://x.com/trq212/status/2033949937936085378
