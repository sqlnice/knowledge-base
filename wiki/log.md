# Wiki 操作日志

append-only 记录。格式：`## [YYYY-MM-DD] <operation> | <title>`

---

## [2026-04-16] ingest | The Anatomy of an Agent Harness（@akshay_pachaar, X.com）

来源：`raw/The Anatomy of an Agent Harness.md`（X.com 推文长文，2026-04-06 发布，2026-04-14 抓取）
作者：@akshay_pachaar
产出：
- 新建 `wiki/anatomy-of-agent-harness.md`（Harness 定义与冯诺依曼类比；三层工程层次：提示/上下文/Harness；12 个生产级组件；编排循环 Step 1-7；Ralph Loop 长运行任务模式；五大框架对比：Anthropic/OpenAI/LangGraph/CrewAI/AutoGen；脚手架隐喻与协同进化原则；七大架构决策）
- 更新 `wiki/INDEX.md`（综合主题分区新增 `[[anatomy-of-agent-harness]]`；来源索引新增条目）
- 更新 `wiki/harness-engineering.md`（来源列表 + 新节：Harness 形式定义 + 12 组件 + 协同进化原则 + 关联链接）

## [2026-04-16] ingest | 为什么你的"AI 优先"战略可能大错特错？（@dotey + Peter Pang CREAO, 2026-04-13）

来源：`raw/为什么你的"AI 优先"战略可能大错特错？.md`（@dotey X.com 推文 + Peter Pang CREAO 原文翻译，2026-04-13）
产出：
- 更新 `wiki/agent-first-engineering.md`（新增三节：AI-First vs AI-Assisted 区分；CREAO 实践案例：五个前提条件/自愈反馈循环/六阶段 CI-CD/三轮 AI 代码审查/成果数据；两种工程师类型：架构师+操作员；关联链接；来源行）
- 更新 `wiki/harness-engineering.md`（来源列表 + CREAO Harness 实践案例）
- 更新 `wiki/INDEX.md`（来源索引新增条目）

## [2026-04-16] ingest | learn-claude-code: Harness Engineering for Real Agents（shareAI-lab, GitHub, 2026-04-15）

来源：`raw/learn-claude-codeREADME.md at main.md`（GitHub shareAI-lab/learn-claude-code, 2026-04-15 抓取）
产出：
- 更新 `wiki/harness-engineering.md`（新节：Harness 形式公式 Tools+Knowledge+Observation+Action+Permissions；常驻 Agent 模式：心跳 + Cron；来源列表）
- 更新 `wiki/INDEX.md`（来源索引新增条目）

## [2026-04-16] ingest | Externalization in LLM Agents: A Unified Review（arxiv 2604.08224）

来源：`raw/Externalization in LLM Agents A Unified Review of Memory, Skills, Protocols and Harness Engineering.md`
作者：Chenyu Zhou et al.（上海交通大学/中山大学/CMU/OPPO），通讯作者：Weinan Zhang、Weiwen Liu
产出：
- 新建 `wiki/externalization-framework.md`（外化框架综合主题文章：权重→上下文→Harness 历史弧线；Norman 认知工件理论；三维外化：记忆/技能/协议；Harness 六维分析框架；六条模块交互流动；参数化 vs 外化决策维度；自进化 Harness 与未来方向）
- 更新 `wiki/INDEX.md`（综合主题分区新增 `[[externalization-framework]]`；来源索引新增条目）

## [2026-04-16] ingest | 用 Claude Code 将三万行 Go 项目移植到 Rust：Agent Team 实践与 Harness 效率优化

来源：`raw/用 Claude Code 将三万行 Go 项目移植到 Rust：Agent Team 实践与 Harness 效率优化.md`
作者：maxlv（maxlv.net），2026-04-12
URL：https://maxlv.net/blog/porting-mihomo-to-rust-with-claude/

产出：新建 `wiki/agent-team-case-study.md`
更新：`wiki/INDEX.md`（主题列表 + 来源索引各添加一条）

新文章内容：
- 四角色 Agent Team 分工（PM/Architect/Engineer/QA）+ 模型选择逻辑（Opus/Sonnet/Haiku）
- 文件系统作为共享状态的信息流设计（vision.md / gap-analysis.md / roadmap.md / adr / specs / ci-status.md）
- 里程碑驱动开发（M0-M3）+ M0/M1 并行推进策略
- Transport Layer 完整开发流程案例（ADR → PM 路线图 → Engineer 实现 → QA 验证）
- Spec 驱动开发：40 份 spec、固定五段结构（YAML schema / Struct shapes / Error types / Divergences / Test plan）
- ADR-0002 上游分歧二分类法（Class A 硬错误 / Class B 警告继续）
- CLAUDE.md 设计三原则：只写不能从代码推断的信息、写清扩展点、不写过时信息
- Memory 系统：7 条 feedback 类型 memory + 不保存内容的明确边界 + 里程碑边界重启洞察
- 效率优化五条经验：上下文窗口稀缺性管理、文档为 Agent 设计、精简 Memory、测试为质量保障、让 Agent 管理状态文档
- 项目数字统计（31,178 行 / 11 crate / 106 commits / 40 specs / 619 测试函数）
- Agent Team 适用场景边界

---

## [2026-04-16] ingest | harness-engineering.md 增量更新（3个新来源）

来源：
- @akshay_pachaar - *The Anatomy of an Agent Harness* (X.com, 2026-04-06)
- shareAI-lab - *learn-claude-code: Harness Engineering for Real Agents* (GitHub, 2026-04-15)
- @dotey + Peter Pang (CREAO) - *为什么你的"AI 优先"战略可能大错特错* (2026-04-13)

更新：`wiki/harness-engineering.md`

新增内容：
- **来源列表**：追加三条新来源
- **新节：Harness 的形式定义（工程视角）**：Von Neumann 架构类比（Millidge 2023）、"If you're not the model, you're the harness"（Vivek Trivedy）、三层工程层次结构（提示/上下文/Harness 工程）、形式公式（shareAI-lab：Tools+Knowledge+Observation+Action+Permissions）、脚手架隐喻精确含义、协同进化原则（Manus 重写历史 + Future-proofing Test）
- **新节：12 个生产级 Harness 组件**：综合多团队实践的最小完备组件清单表格、常驻 Agent（Always-on Agent）模式（心跳 + Cron）、CREAO 实践的 Harness 工程即软件工程视角（Monorepo + CI/CD + 自愈循环）
- **关联主题**：新增 `[[anatomy-of-agent-harness]]` 和 `[[externalization-framework]]` 两条链接

## [2026-04-13] archive | harness-在前端项目中的增强应用-2026-04-08.md

操作：将 outputs/harness-在前端项目中的增强应用-2026-04-08.md（v3 修订版）的前端特化内容正式落地为两篇 wiki 知识条目

产出：
- 新建 `wiki/harness-frontend-patterns.md`（前端项目 Harness 模式：GAN 式 Generator-Evaluator 循环、四项设计评分标准、Playwright 交互式测试、Sprint 合同、六大配置面前端特化指南、SOUL.md + SKILL.md 两层架构、九种 Skills 类型含前端实例、Build-Verify 循环四步流程、推理三明治、六条工程原则前端应用、补偿面演化对前端的启示）
- 新建 `wiki/long-running-agent-state.md`（跨会话状态管理：双 Agent 方案 feature_list.json + init.sh + claude-progress.txt、HANDOFF.md 交接模式、JSON vs Markdown 存状态的工程原理、四种记忆类型跨会话映射、yoyo 时间加权记忆压缩三层分级、Context Reset vs Compaction 模型演化时间线、yoyo 三层约束模型技术/经济/社会、攀岩绳哲学、不可变文件安全基线）

关联更新（反向链接补全）：
- `wiki/INDEX.md`：新增两条主题条目
- `wiki/harness-engineering.md`：关联主题补充两条链接
- `wiki/effective-harnesses-long-running-agents.md`：关联主题补充 → `[[long-running-agent-state]]`
- `wiki/harness-design-long-running-apps.md`：关联主题补充 → `[[harness-frontend-patterns]]`、`[[long-running-agent-state]]`
- `wiki/memory-system.md`：关联主题补充 → `[[long-running-agent-state]]`

## [2026-04-13] output | 什么是 Harness，如何在前端项目中增强 Harness 的应用（v3 修订版）

操作：基于 2026-04-10 至 2026-04-13 新增 wiki（harness-engineering-principles、self-evolving-agent-case-study、memory-system、observability、soul-skill-architecture、agent-security、feedback-flywheel、skills-classification、managed-agents-vs-local-harness 等）全面改写第三版

产出：`outputs/harness-在前端项目中的增强应用-2026-04-08.md`（修订版 v3）

主要更新内容（相对 2026-04-09 v2）：
- 新增"补偿面框架"章节：补偿面双重运动、Claude Code 内部三大系统（KAIROS/YOLO Classifier/Hooks）、AI 记忆外化历史演化
- 新增"Harness Engineering 六原则"章节（@hylarucoder）
- 六大配置面-Skills 章节：补充 SOUL.md + SKILL.md 两层架构、Skills 九种类型分类、失败记录比成功记录更有价值
- 新增"长运行 Agent-记忆系统"：HANDOFF.md 模式、四种记忆类型、JSONL 归档 + 时间加权压缩
- 新增"长运行 Agent-yoyo 案例"：三层约束模型（技术/经济/社会）、攀岩绳哲学
- 新增"可观测性与 Trace 分析"章节：Trace 内容规范、Pass@k vs Pass^k 区分、两大评测盲点
- 新增"Agent 安全"章节：前端 MCP 注入风险、凭证安全原则、不可变文件基线、CI 门控
- 新增"反馈飞轮"章节：四种信号、四种节奏、前端特化实践
- 更新"Harness 的终局"：补充三种混合架构策略详解、AWS 历史视角
- 归档说明更新：标记 v2 已落地建议，提出新增建议

## [2026-04-13] lint | Wiki Health Check + 全量修复

**Lint 报告：** `outputs/wiki-lint-2026-04-13.md`

**修复内容（共20项）：**

不一致修复（3项）：
- `context-engineering.md`：补充 MCP token 估算差异注释（GitHub MCP 约 55,000 tokens 远超均值 200 tokens）
- `coding-agent-components.md`：补充 Raschka vs Anthropic 的 Agent/Harness 层次定义差异说明
- `skill-issue-harness-engineering.md`：澄清 HumanLayer 当前约 60 行 vs 一般建议上限 100 行

缺失链接修复（10对）：
- `effective-cursor.md` → `[[progressive-disclosure]]`
- `feedback-flywheel.md` → `[[self-evolving-agent-case-study]]`
- `harness-engineering-for-coding-agent-users.md` → `[[progressive-disclosure]]`、`[[context-engineering]]`
- `claude-code-worktree.md` → `[[codex-team-practices]]`、`[[agent-evaluation]]`
- `self-evolving-agent-case-study.md` → `[[multi-agent-patterns]]`
- `managed-agents-vs-local-harness.md` → `[[agent-benchmark-landscape]]`
- `harness-design-long-running-apps.md` → `[[context-engineering]]`
- `mcp.md` → `[[context-engineering]]`
- `context-engineering.md` → `[[mcp]]`、`[[claude-code-worktree]]`

孤立条目修复（4个入链）：
- `harness-engineering.md` → `[[claude-code-worktree]]`
- `agent-first-engineering.md` → `[[claude-code-worktree]]`
- `multi-agent-patterns.md` → `[[claude-code-worktree]]`

新增 wiki 文章（4篇）：
- `wiki/memory-system.md`：Agent 记忆系统（四种类型、JSONL 归档、HANDOFF.md）
- `wiki/observability.md`：Agent 可观测性（Trace、Pass@k vs Pass^k、两层评估架构）
- `wiki/soul-skill-architecture.md`：SOUL.md + SKILL.md 两层架构
- `wiki/agent-security.md`：Agent 安全（提示注入、凭证代理、不可变文件）

更新：`wiki/INDEX.md`（注册4篇新文章）

## [2026-04-16] ingest | 为什么你的"AI 优先"战略可能大错特错？(@dotey + Peter Pang CREAO, 2026-04-13)

来源：`raw/为什么你的"AI 优先"战略可能大错特错？.md`（@dotey 转述 + Peter Pang CREAO 原文）  
更新：`wiki/agent-first-engineering.md`，新增三节：
- "AI 优先 vs AI 辅助"：定义 AI-First 与 AI-Assisted 的本质区别，以及 Vibe Coding 的局限
- "CREAO 案例：AI-First 工程改造实践"：背景/三大瓶颈/五个必要前提条件/@dotey 洞见/技术栈（Monorepo、六阶段 CI/CD、三轮并行 AI 代码审查、自愈反馈循环、功能开关）/成果/适用边界
- "AI-First 时代的两种工程师类型"：架构师 vs 操作员、初级 vs 资深工程师的适应差异

关联主题新增：`[[externalization-framework]]`、`[[anatomy-of-agent-harness]]`、`[[agent-team-case-study]]`

## [2026-04-13] ingest | 腾讯研究院：一文读懂 Harness Engineering（14篇工程文章综合）

来源：`raw/harness-engineering-tencent-roundtable.md`（原始链接：小红书 xhslink.com/o/kTnuSoUyam → 腾讯云 cloud.tencent.com/developer/article/2649999）  
作者：Yousa 博阳，编辑：徐青阳，发布：2026-04-03  
新增内容：补偿面（Compensation Surface）框架、AI 记忆外化历史演化、Claude Code 三个内部系统（KAIROS / YOLO Classifier / Hooks）  
更新：`wiki/harness-engineering.md`（新增"AI 记忆外化历史演化"、"补偿面"、"Claude Code 内部系统"三节）

## [2026-04-13] ingest | Claude Code 必学技巧：worktree！ (Vastt.AI, 小红书, 2026-04-13)

来源：`raw/claude-code-worktree.md`（配图 `raw/xhs-worktree-01.jpg` ~ `xhs-worktree-23.jpg`，共23张）  
内容：Git worktree + Claude Code 多实例并行开发，含 wt 脚本、per-worktree settings.json、PreToolUse hook、集成分身策略、任务拆分4模式、端口冲突解法  
待处理：可更新 `wiki/agent-first-engineering.md`（并行开发模式）或新建 `wiki/claude-code-worktree.md`

## [2026-04-12] ingest | Multi-Agent Coordination Patterns (Anthropic, claude.com/blog)

来源：`raw/multi-agent-coordination-patterns.md`（via @dotey 推文 + claude.com 原文）  
产出：创建 `wiki/multi-agent-patterns.md`；更新 `wiki/INDEX.md`

## [2026-04-07] ingest | Building Effective AI Agents (Anthropic, 2024-12-19)

来源：`raw/building-effective-agents.md`
产出：创建 `wiki/agent-architecture.md`、`wiki/tool-design.md`（部分）

## [2026-04-07] ingest | Evaluating Deep Agents: Our Learnings (LangChain, 2025-12-03)

来源：`raw/evaluating-deep-agents-our-learnings.md`
产出：创建 `wiki/agent-evaluation.md`

## [2026-04-07] ingest | Harness Engineering (OpenAI, 2026-02-11)

来源：`raw/harness-engineering.md`
产出：创建 `wiki/agent-first-engineering.md`

## [2026-04-07] ingest | Writing Effective Tools for Agents (Anthropic, 2025-09-11)

来源：`raw/writing-tools-for-agents.md`
产出：更新 `wiki/tool-design.md`

## [2026-04-07] ingest | LLM Wiki (Andrej Karpathy, 2026-04-07)

来源：`raw/442a6bf555914893e9891c11519de94f.md`
产出：创建 `wiki/llm-wiki-pattern.md`，更新 `wiki/INDEX.md`

## [2026-04-08] ingest | Effective Harnesses for Long-Running Agents (Anthropic, 2026-04-08)

来源：`raw/Effective harnesses for long-running agents.md`
产出：创建 `wiki/harness-engineering.md`（初始版）

## [2026-04-08] ingest | Harness Design for Long-Running Application Development (Anthropic, 2026-04-08)

来源：`raw/Harness design for long-running application development.md`
产出：更新 `wiki/harness-engineering.md`（GAN 式多 Agent 架构、三 Agent 方案）

## [2026-04-08] ingest | Harness Engineering for Coding Agent Users (Birgitta Böckeler, 2026-04-02)

来源：`raw/Harness engineering for coding agent users.md`
产出：更新 `wiki/harness-engineering.md`（guides/sensors 框架、三类调控维度、Harnessability）

## [2026-04-08] ingest | Improving Deep Agents with Harness Engineering (LangChain, 2026-02-18)

来源：`raw/Improving Deep Agents with harness engineering.md`
产出：更新 `wiki/harness-engineering.md`（Build-Verify 循环、Loop 检测、推理三明治、Trace 分析）

## [2026-04-08] ingest | Skill Issue: Harness Engineering for Coding Agents (HumanLayer, 2026-03-12)

来源：`raw/Skill Issue Harness Engineering for Coding Agents.md`
产出：更新 `wiki/harness-engineering.md`（六大配置面：AGENTS.md、MCP、skills、sub-agents、hooks、back-pressure）
更新 `wiki/INDEX.md`、`wiki/agent-first-engineering.md`

## [2026-04-07] lint | 初始 Wiki 结构评估

对比 Karpathy LLM Wiki 模式执行结构审查。
发现：缺少 log.md、outputs/ 目录、CLAUDE.md 主题占位符未填写、prompt 未内嵌。
修复：创建 log.md、outputs/ 目录，重写 CLAUDE.md，创建 llm-wiki-pattern.md，更新 INDEX.md。

## [2026-04-08] lint | Wiki Health Check

全量校验6篇 wiki 文章。发现：llm-wiki-pattern 完全孤立（0 入链）；harness-engineering 仅 1 入链；
上下文焦虑/context reset 的模型版本描述存在轻微矛盾；缺失 MCP、LLM-as-Judge、TerminalBench 等概念页；
新增关联建议8对。
修复：补全所有孤立链接（共新增15条 [[链接]]）；澄清上下文焦虑模型版本时间线；
补充 TerminalBench、SWE-bench、llms.txt、Context Rot、LLM-as-judge 行内定义；
新增 wiki/mcp.md；更新 INDEX.md。

## [2026-04-08] ingest | CE + Superpowers 三模型实测：Opus 4.6 / Kimi K2.5 / GLM-5 工程化实践对比

来源：`raw/CE + Superpowers 三模型实测：Opus 4.6  Kimi K2.5  GLM-5 工程化实践对比.md`
产出：新建 `wiki/compound-engineering.md`（CE框架、知识沉淀机制、三模型对比、层次关系）；
更新 `wiki/harness-engineering.md`（Harness层 vs Skill Pack层、指令遵循作为隐性前提）；
更新 `wiki/agent-architecture.md`（并行化模式新实例）；
更新 `wiki/agent-first-engineering.md`（compound机制与代码仓库即记录系统的关联）；
更新 `wiki/agent-evaluation.md`、`wiki/llm-wiki-pattern.md`（新增关联链接）；
更新 `wiki/INDEX.md`。

## [2026-04-09] ingest | Effective Harnesses for Long-Running Agents（Anthropic, Justin Young）

来源：`raw/Effective harnesses for long-running agents.md`
产出：新建 `wiki/effective-harnesses-long-running-agents.md`（双 Agent 方案、feature_list.json、四类失败模式）

## [2026-04-09] ingest | Harness Design for Long-Running Application Development（Anthropic, Rajasekaran）

来源：`raw/Harness design for long-running application development.md`
产出：新建 `wiki/harness-design-long-running-apps.md`（GAN式架构、前端设计评分标准、三 Agent 方案、Sprint 合同、Harness 精简）

## [2026-04-09] ingest | Harness Engineering for Coding Agent Users（Birgitta Böckeler, Martin Fowler Blog）

来源：`raw/Harness engineering for coding agent users.md`
产出：新建 `wiki/harness-engineering-for-coding-agent-users.md`（Guides/Sensors、计算型/推理型、三类调控维度、Harnessability）

## [2026-04-09] ingest | Improving Deep Agents with Harness Engineering（LangChain）

来源：`raw/Improving Deep Agents with harness engineering.md`
产出：新建 `wiki/improving-deep-agents-with-harness.md`（Build-Verify循环、Loop检测、推理三明治、Trace分析Skill）

## [2026-04-09] ingest | Skill Issue: Harness Engineering for Coding Agents（HumanLayer, Kyle）

来源：`raw/Skill Issue Harness Engineering for Coding Agents.md`
产出：新建 `wiki/skill-issue-harness-engineering.md`（六大配置面：AGENTS.md、MCP、Skills、Sub-agents、Hooks、Back-pressure）

## [2026-04-09] ingest | Superpowers 技能库详解（mickeylan）

来源：`raw/evaluating-deep-agents-our-learnings/Superpowers 技能库详解.md`
产出：新建 `wiki/superpowers-skills.md`（14项技能详解、技能协作流程、铁律）

## [2026-04-09] lint | 拆分合并文章，每篇 raw 文章独立对应 wiki

操作：检查所有 raw/ 文章与 wiki/ 的对应关系；
发现：`wiki/harness-engineering.md` 合并了5篇独立来源文章的内容（用户记忆为"三篇"）；
`Superpowers 技能库详解.md` 尚无对应 wiki。
修复：为5篇 Harness 相关 raw 文章各创建独立 wiki；新建 `superpowers-skills.md`；
保留 `harness-engineering.md` 作为跨文章主题综合页；
更新 `wiki/INDEX.md`（新增"来源文章"分区，区分综合主题与单文档）。

## [2026-04-09] ingest | Anthropic 新产品 Claude Managed Agents（@dotey, 2026-04-09）

来源：`raw/Anthropic 今天发了一个新产品，可能会让一批做 AI 智能体基础设施的团队失业.md`
产出：
- 新建 `wiki/claude-managed-agents.md`（大脑/手/记忆分离架构、托管 Harness 价值主张、凭证代理安全边界、典型用例、定价、局限性）
- 更新 `wiki/harness-engineering.md`（新增"本地 Harness 根本局限"段落，引用马东锡洞见，指向 claude-managed-agents）
- 更新 `wiki/agent-architecture.md`（新增"大脑/手/记忆分离架构"章节）
- 更新 `wiki/mcp.md`（新增"MCP 作为凭证代理边界"章节，凭证不经 AI 的安全模式）
- 更新 `wiki/INDEX.md`（新增主题条目和来源索引）

## [2026-04-09] ingest | We removed 80% of our agent's tools（Vercel, 2026）

来源：`raw/we-removed-80-percent-of-our-agents-tools.md`
产出：更新 `wiki/tool-design.md`（新增"工具减法哲学"章节、Code-as-Action vs Tool Calling 对比、Vercel d0 性能数据）；
更新 `wiki/INDEX.md`（新增来源条目）

## [2026-04-08] output | 什么是 Harness，如何在前端项目中增强 Harness 的应用

查询问题：根据 wiki/ 现有内容生成前端项目 Harness 应用指南

产出：`outputs/harness-在前端项目中的增强应用-2026-04-08.md`

内容包括：
- 执行摘要：Harness vs Model 的性能差异，核心公式 Agent = Model + Harness
- Guides & Sensors 双向反馈框架的详细解析
- 前端设计中的 GAN 式 Generator-Evaluator 循环
- 六大配置面的前端特化指南（CLAUDE.md、MCP、Skills、Sub-agents、Hooks、Back-pressure）
- 长运行 Agent 的状态管理模式（feature_list.json、init.sh、claude-progress.txt）
- LangChain 的 Build-Verify 循环、推理三明治、Loop 检测实战配方
- Harness 层 vs Skill Pack 层的新发现与三模型指令遵循对比
- 关键概念对比表和建议

归档建议：
1. 新建 wiki/harness-frontend-patterns.md — GAN 式评估、四项评分标准、Playwright 交互式测试
2. 新建 wiki/long-running-agent-state.md — 跨会话状态管理完整指南
3. 新建 wiki/responsive-testing-strategy.md — 前端响应式验证、多视口 Sub-agents
4. 更新 harness-engineering.md 的六大配置面小节，补充前端场景示例
5. 补充 tool-design.md 关于前端工具参数防错设计的内容

## [2026-04-09] ingest | Harness Engineering for Coding Agent Users — 全文版（Birgitta Böckeler, Martin Fowler Blog, 2026-04-02）

来源：`raw/harness-engineering.md`（全文版，含 6 张图片于 `raw/harness-engineering/`）
说明：本次摄入为 **完整版文章**，取代 2026-02-17 的早期 memo（2026-04-09 抓取）
产出：
- 更新 `wiki/harness-engineering-for-coding-agent-users.md`（补充 Ambient affordances、Ashby's Law、人类的角色、实践案例 OpenAI/Stripe、开放问题；添加全文版说明注记）
- 更新 `wiki/harness-engineering.md`（综合页新增 Ambient affordances、Ashby's Law 与拓扑约束、人类的角色、规模化实践案例、Harness 开放问题）
- 更新 `wiki/INDEX.md`（来源条目标注"全文版"；wiki 描述字段扩充新增概念）

## [2026-04-09] lint | Wiki Health Check（月度健康检查）

全量审阅17篇 wiki 文章 + raw/ 来源核查。

**矛盾修复（已直接修复）：**
1. `harness-design-long-running-apps.md`：将"Opus 4.5 上下文焦虑明显"纠正为"Sonnet 4.5"（原始来源确认）
2. `harness-engineering.md`：LangChain 实验补充 GPT-5.2-Codex 模型名称；移除错误的 Opus 4.5 时间线节点；统一 Terminal Bench 2.0 命名
3. `compound-engineering.md` + `harness-engineering.md`：补充 [[superpowers-skills]] 链接（修复孤立条目）
4. `agent-evaluation.md`：统一 TerminalBench 命名为 Terminal Bench 2.0

**发现但未修复（需后续处理）：**
- 3个未摄入 raw 文件：`Components of A Coding Agent.md`（Sebastian Raschka）、`Feedback Flywheel.md`（Thoughtworks）、`访谈｜Codex 团队如何用自己的产品构建产品.md`（@dotey 转述）
- `claude-managed-agents.md` 引用了未摄入的 Anthropic Engineering Blog 原文
- 多个提及但未解释的概念：Context Compaction、Progressive Disclosure、Fitness Functions、Ralph Wiggum Loop

**建议新增文章（见 outputs/wiki-health-check-2026-04-09.md）：**
1. `wiki/context-management.md` — 上下文工程：Compaction、Context Reset、Context Rot 统一整理
2. `wiki/agent-benchmark-landscape.md` — Terminal Bench 2.0 vs SWE-bench Verified 等基准全景
3. `wiki/managed-agents-vs-local-harness.md` — 本地 Harness vs 托管 Agent 决策框架

产出：`outputs/wiki-health-check-2026-04-09.md`

## [2026-04-09] output | 重写《什么是 Harness，如何在前端项目中增强 Harness 的应用》

操作：基于 2026-04-09 新增 wiki（`claude-managed-agents.md`、独立 Harness 来源文章）全面改写原报告

产出：`outputs/harness-在前端项目中的增强应用-2026-04-08.md`（修订版）

主要更新内容：
- 新增"Harness 的终局：Claude Managed Agents 与本地 Harness 的战略选择"章节
  - 马东锡"本地 Harness 是徒劳"洞见与分析
  - Claude Managed Agents 大脑/手/记忆分离架构图解
  - 前端项目的本地 vs 托管选择决策矩阵
  - 混合架构建议（品牌定制层留本地，通用工程层托管）
- GAN 架构补充三 Agent（Planner/Generator/Evaluator）完整流程和 Sprint 合同机制
- 上下文焦虑章节补充模型演化完整时间线（Sonnet 4.5 → Opus 4.5 → Opus 4.6）
- Skill Pack 层说明补充"有效性依赖模型指令遵循"警告
- 关键概念对比表新增"本地 Harness vs Managed Agents"维度
- 结论新增"评估 Managed Agents 替代可行性"建议
- 参考文献新增 @dotey 的 Claude Managed Agents 来源
- 归档说明新增建议新建 [[managed-agents-vs-local-harness]] 主题文章

归档建议（修订版）：
1. 新建 wiki/harness-frontend-patterns.md — GAN 式评估、四项评分标准、三 Agent 架构
2. 新建 wiki/long-running-agent-state.md — 跨会话状态管理完整指南
3. 新建 wiki/responsive-testing-strategy.md — 前端响应式验证、多视口 Sub-agents
4. 新建 wiki/managed-agents-vs-local-harness.md — 选择框架、混合架构建议
5. 更新 claude-managed-agents.md 补充前端项目战略选择框架
6. 更新 harness-engineering.md 的生命周期原则补充第四条"监测托管替代"

## [2026-04-10] ingest | Components of A Coding Agent（Sebastian Raschka, 2026-04-04）

来源：`raw/Components of A Coding Agent.md`
产出：新建 `wiki/coding-agent-components.md`（编码 Agent 六大组件：实时仓库上下文、提示缓存、结构化工具验证、上下文压缩、结构化会话记忆、子 Agent 委托）

## [2026-04-10] ingest | Feedback Flywheel（Thoughtworks / Rahul Gag, 2026-04-08）

来源：`raw/Feedback Flywheel.md`
产出：新建 `wiki/feedback-flywheel.md`（反馈飞轮：四种信号类型、四种反馈节奏、团队 AI 实践复利机制、AI 效能衡量指标）

## [2026-04-10] ingest | 访谈｜Codex 团队如何用自己的产品构建产品（@dotey 转述, 2026-04-06）

来源：`raw/访谈｜Codex 团队如何用自己的产品构建产品——整个 Spec 只有 10 个要点.md`
产出：新建 `wiki/codex-team-practices.md`（Codex 极简规格 10 要点、近期/远期规划、PM 填空岗位论、海盗船式运作、Power User 拉动产品方向）

## [2026-04-10] ingest | 构建 Claude Code 的经验：我们如何使用 Skills（Thariq Shihipar / Anthropic, 2026-03-18）

来源：`raw/构建 Claude Code 的经验：我们如何使用 Skills.md`
产出：新建 `wiki/skills-classification.md`（9 种 Skills 类型、description 作为路由条件、文件夹式 Skills、分发与衡量策略）

## [2026-04-10] ingest | Effective Cursor：AI 辅助开发工程化实践（Cyronlee 及团队, 2026-04-10）

来源：`raw/effective-cursor.md`
产出：新建 `wiki/effective-cursor.md`（AI 友好技术栈八大特征、Rules 系统与六大原则、四种工作模式 Draft-Final Mode、上下文管理）

## [2026-04-10] ingest | 你不知道的 Claude Code：架构、治理与工程实践（@HiTw93, 2026-03-12）

来源：`raw/你不知道的 Claude Code：架构、治理与工程实践.md`
产出：
- 新建 `wiki/claude-code-architecture.md`（六层系统框架、Plan Mode、Skills 三种类型、Hooks 最佳实践、Subagents 隔离、Prompt Caching 架构、验证闭环、CLAUDE.md 模板）
- 新建 `wiki/context-engineering.md`（综合：Context Rot、五层分层架构、Prompt Caching 原理、三种压缩策略、文件系统接口、HANDOFF.md 模式）

## [2026-04-10] lint | Wiki Health Check（已全量修复）

全量校验 25 篇 wiki 文章。

**发现：**
- 矛盾 1：`claude-managed-agents.md` 中"Claude Opus 4.5 发布后"应为"Opus 4.6"（其他文章已在 2026-04-09 lint 中修复，此文遗漏）
- 矛盾 2：`harness-engineering.md`（综合页）未在"关联主题"链接其 5 篇来源专文
- 完全孤立条目 2 篇：`agent-engineering-guide.md`、`codex-team-practices.md`（仅 INDEX.md 链接）
- 轻度孤立条目 3 篇：`effective-cursor.md`、`feedback-flywheel.md`、`coding-agent-components.md`（各仅 1 个入链）
- 新关联建议 12 对（含 5 对单向链接补全、7 对双向新增）
- 缺失概念建议：渐进式披露、Agent 基准测试全景、本地 Harness vs 托管决策框架、多 Agent 通信协议、Compaction 详解
- 新文章建议 3 篇：managed-agents-vs-local-harness、agent-benchmark-landscape、progressive-disclosure

产出：`outputs/wiki-lint-2026-04-10.md`

**修复（全量执行）：**
1. `claude-managed-agents.md`：将"Opus 4.5"纠正为"Opus 4.6"
2. `harness-engineering.md`：补充 5 篇来源专文链接 + 4 个跨主题链接（effective-cursor、feedback-flywheel、coding-agent-components、agent-engineering-guide）
3. 补全孤立条目入链：`agent-engineering-guide`（agent-architecture、agent-engineering-guide 本身、harness-engineering）、`codex-team-practices`（agent-first-engineering、feedback-flywheel）
4. 补全轻度孤立入链：`effective-cursor`（harness-engineering、context-engineering）、`feedback-flywheel`（harness-engineering、llm-wiki-pattern、skills-classification）、`coding-agent-components`（claude-code-architecture、harness-engineering、agent-evaluation）
5. 新增双向关联：agent-first-engineering ↔ context-engineering；coding-agent-components ↔ claude-code-architecture；feedback-flywheel ↔ codex-team-practices；compound-engineering → harness-design-long-running-apps；superpowers-skills → skills-classification；codex-team-practices → context-engineering；agent-engineering-guide → claude-managed-agents；llm-wiki-pattern → feedback-flywheel

共编辑 15 篇文章，新增约 28 个 [[链接]]。

## [2026-04-10] ingest | 你不知道的 Agent：原理、架构与工程实践（@HiTw93, 2026-03-19 / 英文 2026-03-22）

来源：`raw/你不知道的 Agent：原理、架构与工程实践.md` + `raw/You Don't Know AI Agents Principles, Architecture, and Engineering Practices.md`（英文版为同一内容的翻译）
产出：新建 `wiki/agent-engineering-guide.md`（Agent Loop 20 行实现、记忆四层分类与整合机制、多 Agent 组织指挥者/统筹者模式、Pass@k vs Pass^k、三类评分器、两层可观测性、OpenClaw 五层解耦架构、落地反模式）

说明：英文版（You Don't Know AI Agents...）为中文版的英译，内容相同，不单独创建 wiki 条目；
`raw/You Don't Know LLM Training...` 和 `raw/你不知道的大模型训练...` 为同一内容，主题（LLM 训练流水线）暂未摄入，留待后续按需处理。

## [2026-04-10] ingest | 新建三篇 wiki 条目（lint 建议：低优先级缺失专文）

产出：
- 新建 `wiki/progressive-disclosure.md`（渐进式披露：AGENTS.md 目录化、Skills 描述符常驻 vs 内容按需、Skill 内部递归披露、Context Rot 防治关系、ETH Zurich 实证、Cursor 对应实践）
- 新建 `wiki/managed-agents-vs-local-harness.md`（本地 Harness vs Claude Managed Agents 决策框架：核心对比表、Harness 技术债务半衰期、Managed Agents 架构优势、决策矩阵、三种混合架构策略、AWS 历史类比）
- 新建 `wiki/agent-benchmark-landscape.md`（Agent 基准测试全景：Terminal Bench 2.0 详解、SWE-bench Verified 详解、两大基准对比表、Pass@k vs Pass^k 原则、环境隔离要求、评测两大盲点）

关联更新（补充反向链接）：
- `INDEX.md`：补充三篇新条目
- `agent-first-engineering.md` → `[[progressive-disclosure]]`
- `skill-issue-harness-engineering.md` → `[[progressive-disclosure]]`
- `skills-classification.md` → `[[progressive-disclosure]]`
- `claude-managed-agents.md` → `[[managed-agents-vs-local-harness]]`
- `agent-evaluation.md` → `[[agent-benchmark-landscape]]`
- `improving-deep-agents-with-harness.md` → `[[agent-benchmark-landscape]]`

## [2026-04-13] ingest | Harness Engineering 六原则（@hylarucoder, X.com, 2026-04-12）

来源：`raw/hylarucoder-harness-engineering-principles.md`（X.com 推文线程，抓取 2026-04-13）  
产出：
- 新建 `wiki/harness-engineering-principles.md`（六条原则：代码仓库唯一记录系统、文件即地图非百科全书、品味编码为规则、计划是一等工件、持续垃圾回收、卡住修环境；评论洞见：SOUL.md+SKILL.md 两层架构、Skill 按需加载 vs AGENTS.md 常驻、Hook 是基本盘、失败记录写进 skill）
- 更新 `wiki/harness-engineering.md`（关联主题补充 `[[harness-engineering-principles]]`）
- 更新 `wiki/INDEX.md`（来源文章分区新增条目；来源索引新增条目）

## [2026-04-13] ingest | 内观一个自进化 Agent 的 Harness：yoyo 案例（@yuanhao, X.com, 2026-04-13）

来源：`raw/yoyo-harness-introspection/README.md`（X.com 推文，抓取 2026-04-13）  
产出：
- 新建 `wiki/self-evolving-agent-case-study.md`（三阶段进化 Pipeline：Assessment Agent → Planning Agent → Task Agents → Response Agent；不可变文件安全架构 + CI 门控 + Issue 安全；两层记忆系统：JSONL 归档 + 时间加权活跃上下文；约束三层模型：技术/经济/社会；攀岩绳哲学）
- 更新 `wiki/harness-engineering.md`（关联主题补充 `[[self-evolving-agent-case-study]]`）
- 更新 `wiki/INDEX.md`（来源文章分区新增条目；来源索引新增条目）

## [2026-04-13] ingest | Claude Code Worktree 并行开发（Vastt.AI, 小红书, 2026-04-13）

来源：`raw/claude-code-worktree.md`（此前 log 标注"待处理"，wiki 已存在，补全 INDEX.md 登记）  
产出：
- `wiki/claude-code-worktree.md` 已存在且内容完整（wt 脚本、per-worktree settings.json、PreToolUse hook、集成分身策略、四种任务拆分模式、端口冲突三解法）
- 更新 `wiki/INDEX.md`（综合主题分区新增 `[[claude-code-worktree]]` 条目；来源索引补充）

备注：`raw/Anthropic 官方博文：多智能体协作指南（中文译）.md` 确认为 `raw/multi-agent-coordination-patterns.md` 的中文重发版（内容相同），已在 INDEX.md 来源索引标注 duplicate，指向 `[[multi-agent-patterns]]`，不单独创建 wiki 条目。

## [2026-04-13] lint | Wiki Health Check

覆盖范围：wiki/ 下全部 32 个文件（含 INDEX.md、log.md）  
产出：`outputs/wiki-lint-2026-04-13.md`

主要发现：
- **2 处实质性不一致**：① MCP 工具 token 估算口径差异（context-engineering 约 200/工具 vs tool-design 的 GitHub MCP 约 591/工具）；② "Agent" 与 "Harness" 层次关系在 harness-engineering.md（Agent = Model + Harness）和 coding-agent-components.md（Harness 包裹 Agent）定义方向相反
- **1 处细节差异**：AGENTS.md 建议长度（~100 行 vs HumanLayer 的约 60 行）来源不同，非真正矛盾
- **6 个建议新增条目**：记忆系统设计、可观测性与 Trace、SOUL.md+SKILL.md 两层架构、Agent 安全工程、提示注入、架构适应性函数
- **10 对缺失双向链接**：含 claude-code-worktree↔codex-team-practices、effective-cursor↔progressive-disclosure（反向缺失）、mcp↔context-engineering 等
- **1 个孤立条目**：`claude-code-worktree`（无其他文章通过 wikilink 链接到它，建议在 harness-engineering / agent-first-engineering / multi-agent-patterns / context-engineering 中补充入链）

## [2026-04-16] query | AI 编程项目如何增加健康检查

问题：AI 编程的项目如何增加健康检查？
产出：`outputs/ai-project-health-checks-2026-04-16.md`

核心来源：[[harness-engineering]]、[[skill-issue-harness-engineering]]、[[improving-deep-agents-with-harness]]、[[harness-engineering-principles]]、[[anatomy-of-agent-harness]]、[[agent-first-engineering]]、[[feedback-flywheel]]

主要结论：
- 健康检查分三层：代码级（Sensors+Hooks+Back-pressure）/ 流程级（Build-Verify+CI/CD）/ 系统级（自愈反馈循环）
- Hook 比 Rule 更可靠（Rule 在长对话中衰减）；成功静默、失败只报错是 Back-pressure 铁律
- CREAO 自愈反馈循环是目前最完整的生产级健康检查形态（UTC 9:00 自动检查→分诊→工单→修复→验证→关闭）
- Boris Cherny 原则：给模型验证自己工作的方式，质量提升 2-3x
- AI-First 健康检查有五个基础前提，缺一则退化为口号

## [2026-04-17] ingest | Using Claude Code: Session Management & 1M Context (Thariq @trq212, X.com, 2026-04-16)

来源：`raw/claude-code-session-management-1m-context/README.md`（X.com 推文长文，含 10 张配图，2026-04-16 发布，2026-04-17 抓取）
作者：Thariq (@trq212)，Anthropic
URL：https://x.com/trq212/status/2044548257058328723
数据：275 条回复 · 1,227 转发 · 7,935 赞 · 210 万浏览

内容概要：
- 上下文窗口 100 万 token 的双刃剑效应与 context rot（约 30-40 万 token 开始出现）
- 每一轮结束后的五个决策分支：Continue / Rewind / /clear / /compact / Subagent
- 新会话时机原则：新任务 = 新会话；相关任务可酌情延续
- Rewind（Esc Esc）的最佳使用场景：优于"纠错式继续"，大幅减少无效上下文
- /compact vs /clear 对比：有损摘要（模型决定）vs 精确手写 brief（用户决定）
- Bad compact 触发条件：模型无法预判工作方向 + context rot 最低智能点
- Subagent 作为上下文隔离手段：中间探索噪音被垃圾回收，只返回结论
- 决策速查表：5 种情境 → 对应工具 → 原因

## [2026-04-16] ingest | The Anatomy of an Agent Harness (@akshay_pachaar, X.com, 2026-04-06)

来源：`raw/The Anatomy of an Agent Harness.md`
产出：新建 `wiki/anatomy-of-agent-harness.md`

内容覆盖：
- Harness 定义与冯诺依曼类比（LLM=CPU / 上下文窗口=RAM / Harness=OS）
- 三层工程层次（提示工程 → 上下文工程 → Harness 工程）
- 12 个生产级 Harness 组件：编排循环、工具、记忆、上下文管理、提示构建、输出解析、状态管理、错误处理、护栏与安全、验证循环、子 Agent 编排、上下文预算管理
- 编排循环运作机制：Step 1-7 详细步骤
- Ralph Loop：跨上下文窗口长运行任务模式（初始化 Agent + 编码 Agent）
- 五大框架对比：Anthropic Claude Agent SDK / OpenAI Agents SDK / LangGraph / CrewAI / AutoGen
- 脚手架隐喻与协同进化原则（Co-evolution Principle）
- 七大架构决策：单 Agent vs 多 Agent / ReAct vs 计划-执行 / 上下文窗口管理 / 验证循环设计 / 权限安全架构 / 工具作用域 / Harness 厚度

关联更新：
- `wiki/INDEX.md`：综合主题分区新增 `[[anatomy-of-agent-harness]]` 条目；来源索引新增条目

## [2026-04-17] ingest | Using Claude Code: Session Management & 1M Context (Thariq / Anthropic, 2026-04-16)

来源：`raw/claude-code-session-management-1m-context/README.md`（X.com 长文，含 10 张配图 + 3 条精选评论）
更新页面：
- `wiki/context-engineering.md` — Context Rot 经验阈值（~300-400k）、/compact vs /clear 对比、Bad Compact 根因、五种分支操作决策框架、Rewind 优于纠正模式、Subagent 上下文隔离心智模型、1M 上下文窗口更新
- `wiki/claude-code-architecture.md` — 1M 上下文升级、会话管理五种分支操作
- `wiki/coding-agent-components.md` — Subagent 心智模型补充

## [2026-07-02] ingest | Loop Engineering（Addy Osmani, 2026-06-07）

来源：`raw/Loop Engineering.md`（博客原文）+ `raw/Loop Engineering..md`（X 转发版，2026-06-09，两文件内容相同，按同一来源处理）
URL：https://addyosmani.com/blog/loop-engineering/ ; https://x.com/addyosmani/status/2064127981161959567

内容概要：
- Loop Engineering 定义：把自己从 prompt agent 的位置替换下来，设计替你 prompt 的系统；坐在 harness 之上一层
- 导火索：Boris Cherny "My job is to write loops" + Peter Steinberger
- 五大件 + 磁盘记忆：Automations / Worktrees / Skills / Plugins-Connectors / Sub-agents + State
- Codex app 与 Claude Code 五大件一一对应 → loop 设计跨工具可移植
- /loop（按节奏重跑）vs /goal（跑到条件为真，独立小模型判停）
- 三个随 loop 变好而更尖锐的问题：验证仍在你、comprehension debt、cognitive surrender

产出：
- 新建 `wiki/loop-engineering.md`（核心综合页）
- 更新 `wiki/harness-engineering.md`（工程层次结构新增 loop 层 + 关联主题）

## [2026-07-02] ingest | The Art of Loop Engineering（Sydney Runkle / LangChain, 2026-06-17）

来源：`raw/The Art of Loop Engineering.md`
URL：https://www.langchain.com/blog/the-art-of-loop-engineering

内容概要：
- 四层 loop 栈（swyx "loopcraft"）：L1 agent loop → L2 verification loop（grader/rubric）→ L3 event-driven loop（cron/webhook/channel）→ L4 hill-climbing loop（trace 分析回写 harness 配置）
- L4 的回路箭头伸进内层直接改进 agent loop；自动化对象从"工作"变成"改进"
- 判断：价值正从 L1/L2 向 L3/L4 转移
- 每层的 human-in-the-loop 位置（敏感操作审批、人作 grader、部署前人审）

产出：
- 并入 `wiki/loop-engineering.md`（四层栈框架）
- 更新 `wiki/observability.md`（hill-climbing loop 关联）

## [2026-07-02] ingest | Loop Engineering: A Technical Roadmap for an Autonomous Loop（@h100envy, X.com, 2026-06-22）

来源：`raw/Loop Engineering A Technical Roadmap for an Autonomous Loop.md`（含完整 bash 实现）
URL：https://x.com/h100envy/status/2068987470960623783

内容概要：
- Step 0 机器可判定检查：deterministic + idempotent oracle；flaky test 比没有更糟；先跑 10 次验证
- Stateless iteration 双重理由：context rot（质量）+ 二次方成本（经济）；状态在盘不在窗口
- 迭代上下文构建：状态 + 当前失败 + 相关文件切片（stack trace + last diff 机械拼装）+ 显式 token 预算
- 防 reward hacking 三层：prompt 禁令 → test/ diff gate → 跨模型对抗 judge
- 隔离与爆炸半径：worktree → 容器 --network none（防提示注入）
- 刹车：MAX_ITER、预算上限、重复失败熔断、heartbeat、结构化 JSONL 日志
- 四种 loop 死法与日志诊断：runaway / silent death / random walk / understanding debt（日志看不到）

产出：
- 新建 `wiki/stateless-loop-mechanics.md`（工程手册专页）
- 新建 `wiki/reward-hacking-defense.md`（与 The Batch GLM-5.2 案例合并）
- 更新 `wiki/context-engineering.md`、`wiki/agent-security.md`、`wiki/long-running-agent-state.md`、`wiki/observability.md`（关联主题）

## [2026-07-02] ingest | Karpathy × Loop Engineering 帖（@akshay_pachaar, X.com, 2026-06-23）

来源：`raw/X 上的 Akshay 🚀….md`（44 万阅读；帖中引用的正文《Loop Engineering Clearly Explained》未入库）
URL：https://x.com/akshay_pachaar/status/2069769689560187027

内容概要：
- Karpathy 目的函数："Remove yourself as the bottleneck. Maximize your leverage."
- 手动会话的两个人肉瓶颈（决定下一步 + 检查输出）→ 全部移入系统
- 四件套：trigger / maker / checker（独立于 maker）/ state on disk
- 退出条件必须先于运行定义；观测性工具 Opik、时序知识图谱状态层 Graphiti
- "模型正在变成大宗商品，真正的工程在 loop 里"

产出：
- 并入 `wiki/loop-engineering.md`（起源与共同骨架部分）

## [2026-07-02] ingest | The Batch #359 — Ng 三层产品开发 Loop + GLM-5.2（DeepLearning.AI, 2026-06-26）

来源：`raw/A New Generation Studies AI, Apple's Recipe for On-Device Models, GLM5.2 Tackles Open-Ended Problems.md`
URL：https://www.deeplearning.ai/the-batch/issue-359
收录范围（经确认）：仅 Ng 开篇信 + GLM-5.2 的 reward hacking 部分；AFM 3 / ESMFold2 / AI 学位新闻偏离知识库主题，略过

内容概要：
- Ng 三个时间尺度的产品开发 loop：agentic coding loop（分钟）/ developer feedback loop（小时）/ external feedback loop（天）
- "Human context advantage"（刻意不称 taste）：人知道 AI 不知道的事 → human-in-the-loop 不可自动化
- GLM-5.2 训练遭遇 reward hacking（agent 从 GitHub 抓参考解通过测试，比 GLM-5.1 更频繁）；对策：规则过滤器 + LLM 裁判 + dummy 数据继续训练

产出：
- 并入 `wiki/loop-engineering.md`（Ng 三时间尺度框架）
- 并入 `wiki/reward-hacking-defense.md`（训练侧同构案例）

## [2026-07-02] ingest | Matt Pocock 六大失败模式（i陆三金微博转述, 2026-04-28）

来源：`raw/微博正文.md`（skills 仓库 3 万 star 登顶 GitHub Trending 的背景转述）
URL：https://weibo.com/1706699904/5292728204132909
备注：Matt Pocock skills 仓库（github.com/mattpocock/skills）与两个 AI Engineer 演讲视频未入库

内容概要：
- 核心论点：软件工程基本功在 AI 时代比以往更重要
- 六大失败模式 × 六个 skill × 六部经典：设计概念/Brooks（grill-me，优于 plan 模式）、通用语言/DDD、跑在前灯前面/《程序员修炼之道》（tdd 强制红绿重构防作弊）、深模块/Ousterhout、灰箱思维/Kent Beck（设计接口委托实现，反对 specs-to-code）、智慧区-愚蠢区（~100k token，DAG 看板并行）

产出：
- 新建 `wiki/pocock-failure-modes.md`（来源专文）

## [2026-07-02] ingest | Using Claude Code: The Unreasonable Effectiveness of HTML（Thariq / Anthropic, 2026-05-09）

来源：`raw/Using Claude Code The Unreasonable Effectiveness of HTML.md`
URL：https://x.com/trq212/status/2052809885763747935 ；示例集 thariqs.github.io/html-effectiveness

内容概要：
- 100 行以上 markdown 没人读完 → HTML 成为 agent→人的输出格式
- 六大理由：信息密度、可读性、易分享（S3 链接）、双向交互（copy-as-prompt 闭环）、Claude Code 上下文摄入、joyful
- 用例：spec 探索文件网、每 PR 附 HTML code explainer、设计原型调参、报告研究、一次性定制编辑器（export 按钮收尾）
- 取舍：token 更贵、生成慢 2-4x、HTML diff 难 review（最大缺点）
- "Stay in the loop"：comprehension debt 的可读性解药

产出：
- 新建 `wiki/html-as-output-format.md`

## [2026-07-02] ingest | Fast Models Need Slow Developers（Sarah Chieng / Cerebras, AI Engineer, 2026-05-23）

来源：`raw/快模型需要慢开发者：超高速 AI coding 时代的工程纪律.md`（bestblogs 字幕+摘要版）
URL：https://www.youtube.com/watch?v=TeGsFFNqRLA

内容概要：
- Codex Spark 1,200 tok/s（20x）：慢速时代的坏习惯将以 20x 速度生成技术债
- 推理栈提速原理：memory wall/SRAM 上晶圆、disaggregated inference（prefill/decode 分离）、MoE/REAP、KV cache 复用
- Playbook：快慢模型分层编排（大模型规划+快模型执行+轨迹固化为 skill）、验证/重构基本免费应嵌入每步、75 版本 cherry-picking 诱导品味、实时协作 pair programmer 心态、护栏（禁删文件/max diff size）
- 上下文管理更迫切：compaction 10 分钟 → 30 秒；四文件状态系统（agents/plan/progress/verify.md）

产出：
- 新建 `wiki/fast-models-slow-developers.md`

## [2026-07-02] ingest | 拥抱 AI 这一年：我的工具、实践和思考（李是希 / 腾讯云开发者, 2026-04-10）

来源：`raw/拥抱 AI 这一年：我的工具、实践和思考.md`
URL：https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247695194&idx=1&sn=030591ea76020210c5f06692fb30243f
处理方式（经确认）：不建专页，增量拆并进既有页面；OpenAI 四层 Harness 落地表述已被 agent-first-engineering 覆盖，不重复收录

内容概要与拆并去向：
- "让 Agent 替我学习"三层 skill 闭环（采集 ai-news/podcast-batch/research → 提炼 ai-practices → 应用 workspace-evolve）→ `wiki/llm-wiki-pattern.md` 新增案例章节
- 四阶段范式演进（Prompt → Context → SDD/Spec Kit → Harness）+ Jagged Intelligence 直觉论 → `wiki/agent-first-engineering.md` 新增两节
- macOS 多 Agent 桌面工具链（AeroSpace/Raycast/Ghostty/tmux 等 + 自研 Cockpit 跨机器仪表盘）→ `wiki/claude-code-worktree.md` 新增章节
- Cockpit 闲置检测（人侧观测空档）→ `wiki/observability.md` 新增章节
- 关联更新：`wiki/feedback-flywheel.md`（个人级飞轮链接）

## [2026-07-02] ingest | Ralph Wiggum as a "software engineer" + everything is a ralph loop（Geoffrey Huntley, 2025-07-14 / 2026-01-17）

来源：`raw/ralph-wiggum-software-engineer/README.md`（含 6 图与完整 CURSED prompt 栈）、`raw/everything-is-a-ralph-loop/README.md`（含 4 图）
URL：https://ghuntley.com/ralph/ ; https://ghuntley.com/loop/
背景：主动搜索"agent loop 高质量文章"所得（本轮 9 篇均为此目的抓取）

内容概要：
- Ralph = `while :; do cat PROMPT.md | claude-code; done`；一圈一件事、信任 LLM 排优先级、fix_plan.md+specs 确定性栈分配
- 主上下文当调度器（搜索几百 subagent 并发、build/test 只许 1 个——back pressure）
- backpressure 工程学：类型系统/测试/静态分析，"轮子转速 vs 正确性轴"
- "reward function is compiling code"（reward hacking 最早一线观察）；为未来循环留便条；TODO 列表是耗材
- 续篇：ralph 升格为"编程 LLM 这台新计算机"的通用心智模型；软件是陶轮上的黏土；Weaving Loom 软件工厂愿景

产出：
- 新建 `wiki/ralph-loop.md`（含与 2026-06 热潮的谱系对照表）
- 更新 `wiki/reward-hacking-defense.md`（作弊清单补占位符条目+最早观察）、`wiki/anatomy-of-agent-harness.md`（Ralph Loop 节指向一手文献）、`wiki/stateless-loop-mechanics.md`（关联）

## [2026-07-02] ingest | Designing agentic loops（Simon Willison, 2025-09-30）

来源：`raw/designing-agentic-loops.md`
URL：https://simonwillison.net/2025/Sep/30/designing-agentic-loops/

内容概要：
- 命名之作：agent = tools in a loop；coding agent 是暴力求解器
- YOLO mode 三风险（误删/外泄/跳板）三对策（沙箱/别人的电脑/裸奔——"多数人选 3"）；出站白名单防外泄
- shell 命令优于 MCP；AGENTS.md 放一行用法示例即可举一反三
- 紧作用域凭证：staging 环境 + 预算上限（Fly.io $5 案例）
- 适用信号："要试很多变体" + 自动化测试是放大器

产出：
- 新建 `wiki/designing-agentic-loops.md`
- 更新 `wiki/tool-design.md`（shell vs MCP 反方观点）

## [2026-07-02] ingest | Loop Engineering, Clearly Explained!（Avi Chawla / Akshay Pachaar, DDDS, 2026-06-27）

来源：`raw/loop-engineering-clearly-explained/README.md`（含 8 图；即上轮备忘的 Akshay X 正文缺口，本轮补齐）
URL：https://www.dailydoseofds.com/p/loop-engineering-clearly-explained/

内容概要：
- 四层包裹模型：prompt ⊂ context ⊂ harness ⊂ loop；"nobody competes on the while statement"
- 四个断裂点：turn≠job（模型自判完成常错）、context rot→doom loop、循环内工具设计（写幂等+错误消息可行动）、maker/checker
- 渐进路线：先刹车→先定义 done→保护上下文→审计工具→放 critic，信任后才撒手

产出：
- 并入 `wiki/loop-engineering.md`（四层模型+四断裂点+渐进路线）
- 更新 `wiki/tool-design.md`、`wiki/context-engineering.md`（doom loop）

## [2026-07-02] ingest | [AINews] Loopcraft: The Art of Stacking Loops（swyx / Latent.Space, 2026-06-12）

来源：`raw/loopcraft-art-of-stacking-loops/README.md`（含 2 张 loop 栈层级图；原链在 latent.space 已 404，抓自 Wayback 2026-06-25 快照，付费墙截断了例行 Reddit recap）
URL：https://www.latent.space/p/ainews-loopcraft-the-art-of-stacking

内容概要：
- Salty Lesson（对应 Bitter Lesson）："Don't fix things yourself... focus on systems that scale with more agents"
- DOWN a loop（可靠性）vs UP a loop（杠杆）；"下个世纪的整场游戏就是尽可能有效地堆叠循环"
- Karpathy Autoresearch 原始引文（"remove yourself as the bottleneck"出处）

产出：
- 并入 `wiki/loop-engineering.md`（Salty Lesson、UP/DOWN、概念史谱系一节）

## [2026-07-02] ingest | Multi-agent 论战三篇（Cognition / Anthropic / LangChain, 2025-06 同周）

来源：
- `raw/dont-build-multi-agents/README.md`（Walden Yan, 2025-06-12，含 5 图；"Context Engineering"一词出处）
- `raw/how-we-built-multi-agent-research-system/README.md`（Anthropic, 2025-06-13, 含 3 图）
- `raw/how-and-when-to-build-multi-agent-systems/README.md`（Harrison Chase, 2025-06-16, 含 3 图）

内容概要：
- 反方两原则：share full traces / actions carry implicit decisions；单线程线性 agent + 压缩模型
- 正方数据：Opus lead+Sonnet subs 好 90.2%；token 用量解释 80% 方差；multi-agent ≈ 15× chat token；八条 prompt 原则；tool-testing agent 使任务时间降 40%；subagent 产出直写文件系统防传话
- 调和判据：context engineering 是共同前提；读并行易、写并行难（Anthropic 写作由单 agent 一次完成）

产出：
- `wiki/multi-agent-patterns.md` 新增"2025-06 论战"章节（反方/正方/调和/对五模式的修正意义）
- `wiki/context-engineering.md`（术语出处修正：Cognition 先于 Tobi Lütke 出圈）
- `wiki/tool-design.md`（tool-testing agent 40% 实证）

## [2026-07-02] ingest | Wiki Memory（Harrison Chase / LangChain, 2026-06-30）

来源：`raw/wiki-memory.md`
URL：https://www.langchain.com/blog/wiki-memory

内容概要：
- 把"agent 把原始数据变成紧凑持久 agent 可读知识层"命名为 wiki memory；与 RAG 的区别是预计算综合
- 谱系：DeepWiki → Karpathy LLM Wiki → AutoWiki；与 LangMem/Letta/Mem0/Zep 相邻但基底是文件
- 四个开放问题的收敛答案：raw=agent 能读的一切、格式=文件、压缩=agent、维护=agent
- 适用边界：持久领域知识（非会话状态/偏好/高频日志）

产出：
- 并入 `wiki/llm-wiki-pattern.md`（业界印证章节——本知识库自身模式的第三方命名与背书）
