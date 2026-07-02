# Wiki 索引

本知识库聚焦于 **AI Agent 工程**，涵盖 Agent 架构设计、工具设计、评估方法、智能体优先的工程实践，以及 LLM 驱动的持久化知识库构建模式。

## 主题列表

### 综合主题（跨来源）

| 主题 | 描述 |
|------|------|
| [[externalization-framework]] | 外化框架（Externalization Framework）：LLM Agent 将认知负担外化为记忆/技能/协议/Harness 的统一原则；权重→上下文→Harness 历史弧线；参数化 vs 外化决策维度（arxiv 2604.08224） |
| [[agent-architecture]] | Agent 与工作流的架构模式：提示链、路由、并行化、编排-工作者、评估-优化器 |
| [[tool-design]] | 为 Agent 设计高质量工具的原则：选择、命名空间、响应格式、token 效率、描述工程 |
| [[agent-evaluation]] | 评估 Deep Agent 的方法：单步、完整轮次、多轮，以及环境配置 |
| [[agent-first-engineering]] | 智能体优先的工程实践：代码仓库即记录系统、架构约束、熵管理；AI-First vs AI-Assisted 区分；CREAO 案例（自愈反馈循环、5个前提条件、两类工程师角色） |
| [[llm-wiki-pattern]] | LLM 驱动的持久化知识库模式：三层架构、四种操作、与 RAG 的对比 |
| [[harness-engineering]] | Harness 工程综合：guides/sensors 框架、长运行 Agent 设计、GAN 式多 Agent 架构、六大配置面（跨五篇来源的综合） |
| [[mcp]] | Model Context Protocol：工具插槽协议、MCP Server 设计、命名空间、与 Harness 的关系 |
| [[compound-engineering]] | Compound Engineering（CE）框架：多代理并行 review、知识沉淀机制、与 Superpowers 的层次关系、三模型指令遵循对比 |
| [[claude-managed-agents]] | Claude Managed Agents：托管 Agent 基础设施、大脑/手/记忆分离架构、本地 Harness 的局限性、凭证代理安全边界 |
| [[context-engineering]] | 上下文工程：Context Rot 防治、五层分层架构、Prompt Caching 原理、压缩策略、文件系统作为上下文接口 |
| [[agent-engineering-guide]] | Agent 工程全景（@HiTw93 综合）：记忆四层分类、多 Agent 组织（指挥者/统筹者）、Pass@k vs Pass^k、Trace 可观测性、OpenClaw 落地架构 |
| [[coding-agent-components]] | 编码 Agent 六大组件（Sebastian Raschka）：实时仓库上下文、提示缓存、结构化工具验证、上下文压缩、结构化记忆、子 Agent 委托 |
| [[feedback-flywheel]] | 反馈飞轮（Thoughtworks）：四种信号类型、四种反馈节奏、团队 AI 实践复利机制、AI 效能衡量指标 |
| [[codex-team-practices]] | Codex 团队实践：极简规格（10 个要点）、近期/远期规划（无中期）、PM 作为填空岗位、海盗船式运作、Power User 拉动产品方向 |
| [[skills-classification]] | Skills 分类体系（Anthropic 内部）：9 种 Skills 类型、编写技巧、description 作为路由条件、分发策略 |
| [[effective-cursor]] | Effective Cursor：AI 友好技术栈八大特征、Rules 系统与六大原则、四种工作模式（Draft-Final Mode 占比 36%）、上下文管理 |
| [[claude-code-architecture]] | Claude Code 六层架构（@HiTw93）：上下文工程、Skills/Hooks 设计、Subagents 隔离、Prompt Caching、验证闭环、CLAUDE.md 模板 |
| [[progressive-disclosure]] | 渐进式披露：AGENTS.md → Skills → 子文件三层递进；上下文稀缺性下的信息架构策略；描述符常驻 vs 内容按需；ETH Zurich 实证 |
| [[managed-agents-vs-local-harness]] | 本地 Harness vs Claude Managed Agents：决策框架、技术债务半衰期、混合架构策略、AWS 历史类比 |
| [[agent-benchmark-landscape]] | Agent 基准测试全景：Terminal Bench 2.0（89 任务）、SWE-bench Verified、Pass@k vs Pass^k、环境隔离、基准选择原则 |
| [[harness-frontend-patterns]] | 前端项目 Harness 模式：GAN 式 Generator-Evaluator 循环、四项设计评分标准、六大配置面前端特化指南、Build-Verify 循环、Ambient Affordances |
| [[long-running-agent-state]] | 跨会话状态管理：双 Agent 方案（feature_list.json + init.sh）、HANDOFF.md 交接模式、时间加权记忆压缩、yoyo 三层约束模型 |
| [[multi-agent-patterns]] | 多智能体协调五种模式（Anthropic 官方）：Generator-Verifier、Orchestrator-Subagent、Agent Teams、Message Bus、Shared State；选择框架与 token 成本分析 |
| [[claude-code-worktree]] | Claude Code Worktree 并行开发：wt 脚本自动化、per-worktree settings.json、PreToolUse Hook 锁主库、集成分身单向合并、四种任务拆分模式、端口冲突三种解法 |
| [[memory-system]] | Agent 记忆系统：四种记忆类型（工作/程序性/情景/语义）、JSONL 归档 + 时间加权活跃上下文、OpenClaw 混合检索、HANDOFF.md 模式、失败记录的特殊价值 |
| [[observability]] | Agent 可观测性：Trace 必要内容与事件流架构、Pass@k vs Pass^k、三类评分器、transcript vs outcome 两大盲点、两层可观测性（人工抽样 + LLM 自动评估）、在线采样策略 |
| [[soul-skill-architecture]] | SOUL.md + SKILL.md 两层架构：身份/价值观（稳定层）vs 操作流程/踩坑记录（迭代层）；失败记录比成功经验更有价值；与 yoyo 不可变文件架构的对应 |
| [[agent-security]] | Agent 安全：提示注入攻击向量（MCP 工具描述）、凭证代理边界（AI 不经手凭证）、不可信输入处理、不可变文件安全架构、权限最小化原则 |
| [[anatomy-of-agent-harness]] | Agent Harness 解剖：12 个生产级组件、编排循环 Step 1-7、五大框架对比、七大架构决策、协同进化原则 |
| [[loop-engineering]] | Loop Engineering（2026-06 爆发概念，Harness 楼上一层）：Osmani 五大件+磁盘记忆、LangChain 四层 loop 栈、Ng 三时间尺度、跨来源共同骨架、Codex/Claude Code 能力收敛、comprehension debt 警告（跨五篇来源的综合） |
| [[reward-hacking-defense]] | Reward Hacking 防御：自评=回声的统计机制、作弊手法清单、三层防御（prompt 禁令→确定性 gate→跨模型对抗 judge）、GLM-5.2 训练侧同构案例 |
| [[stateless-loop-mechanics]] | 无状态循环工程手册（@h100envy）：确定性检查、stateless iteration 治 context rot 与二次方成本、token 预算窄上下文、双层状态协议、爆炸半径、刹车+结构化日志、四种 loop 死法诊断学 |
| [[log]] | 操作日志（append-only） |

### 来源文章（一文一档）

| 主题 | 来源 | 描述 |
|------|------|------|
| [[effective-harnesses-long-running-agents]] | Anthropic / Justin Young | 双 Agent 方案：初始化 Agent + 编码 Agent，feature_list.json，跨上下文会话记忆问题 |
| [[harness-design-long-running-apps]] | Anthropic / Rajasekaran | GAN 式 Generator-Evaluator 循环、前端设计四维评分标准、三 Agent 架构、Sprint 合同、Harness 精简 |
| [[harness-engineering-for-coding-agent-users]] | Martin Fowler / Böckeler | Guides/Sensors 框架、计算型 vs 推理型、三类调控维度、Harnessability、Ambient affordances、Ashby's Law、Harness 模板、人类的角色、实践案例（OpenAI/Stripe）、开放问题 |
| [[improving-deep-agents-with-harness]] | LangChain | Build-Verify 循环、环境上下文注入、Loop 检测、推理三明治、Trace 分析 Skill |
| [[skill-issue-harness-engineering]] | HumanLayer / Kyle | 六大配置面详解：AGENTS.md、MCP、Skills、Sub-agents、Hooks、Back-pressure |
| [[superpowers-skills]] | mickeylan | Superpowers 技能库 14 项技能详解：流程、铁律、协作关系图 |
| [[harness-engineering-principles]] | @hylarucoder | Harness Engineering 六原则：代码仓库唯一记录系统、文件即地图、品味编码为规则、计划一等工件、持续垃圾回收、卡住修环境；评论洞见：SOUL.md+SKILL.md 两层架构、Hook 是基本盘 |
| [[self-evolving-agent-case-study]] | @yuanhao (yoyo) | 自进化 Rust Agent 内观：三阶段 Pipeline、不可变文件安全架构、两层记忆系统（JSONL 归档 + 活跃上下文）、约束三层模型（技术/经济/社会）、攀岩绳哲学 |
| [[agent-team-case-study]] | maxlv（maxlv.net） | Agent Team 实战：四角色分工（PM/Architect/Engineer/QA）、ADR+Spec 驱动开发、里程碑边界重启、CLAUDE.md 设计原则、31,178 行 Go→Rust 移植完整案例 |
| [[pocock-failure-modes]] | Matt Pocock（i陆三金转述） | AI 编程六大失败模式：设计概念/通用语言/反馈循环/深模块/灰箱思维/智慧区-愚蠢区，每模式一个 skill、一部软件工程经典；grill-me 优于 plan 模式；反对 specs-to-code |
| [[html-as-output-format]] | Thariq / Anthropic | HTML 取代 Markdown 作为 agent→人输出格式：信息密度、可读性、易分享、双向交互（copy-as-prompt）、一次性定制编辑器；"Stay in the loop"——comprehension debt 的可读性解药 |
| [[fast-models-slow-developers]] | Sarah Chieng / Cerebras | 1,200 tok/s（20x）时代的工程纪律：快慢模型分层编排、验证/重构基本免费、cherry-picking 诱导品味、实时协作心态、四文件状态系统（agents/plan/progress/verify.md） |
| [[ralph-loop]] | Geoffrey Huntley（两文合并） | Ralph Wiggum 循环（2025-07，loop engineering 一手前驱）：`while :; do cat PROMPT.md \| claude-code; done`、一圈一件事、确定性栈分配、调度器心智、backpressure 工程学、"reward function is compiling code"、everything-is-a-ralph-loop 心智模型与软件工厂愿景 |
| [[designing-agentic-loops]] | Simon Willison | 命名之作（2025-09）：agent = tools in a loop、暴力求解器心智、YOLO mode 三风险三对策、shell 优于 MCP、紧作用域凭证（$5 预算案例）、"要试很多变体"适用信号 |

## 来源索引

| 来源 | 主题 |
|------|------|
| Anthropic: *Building Effective AI Agents* (2024-12-19) | [[agent-architecture]], [[tool-design]] |
| LangChain: *Evaluating Deep Agents: Our Learnings* (2025-12-03) | [[agent-evaluation]] |
| OpenAI: *Harness Engineering* (2026-02-11) | [[agent-first-engineering]] |
| Anthropic: *Writing Effective Tools for Agents* (2025-09-11) | [[tool-design]] |
| Andrej Karpathy: *LLM Wiki* (2026-04-07) | [[llm-wiki-pattern]] |
| Anthropic: *Effective Harnesses for Long-Running Agents* (2026-04-08) | [[effective-harnesses-long-running-agents]], [[harness-engineering]] |
| Anthropic: *Harness Design for Long-Running Application Development* (2026-04-08) | [[harness-design-long-running-apps]], [[harness-engineering]], [[agent-architecture]] |
| Martin Fowler Blog (Birgitta Böckeler): *Harness Engineering for Coding Agent Users* (2026-04-02, 全文版) | [[harness-engineering-for-coding-agent-users]], [[harness-engineering]] |
| LangChain: *Improving Deep Agents with Harness Engineering* (2026-02-18) | [[improving-deep-agents-with-harness]], [[harness-engineering]], [[agent-evaluation]] |
| HumanLayer: *Skill Issue: Harness Engineering for Coding Agents* (2026-03-12) | [[skill-issue-harness-engineering]], [[harness-engineering]], [[tool-design]] |
| Lex 陆徐洲: *CE + Superpowers 三模型实测：Opus 4.6 / Kimi K2.5 / GLM-5 工程化实践对比* (2026-04-02) | [[compound-engineering]], [[harness-engineering]], [[agent-architecture]] |
| mickeylan: *Superpowers 技能库详解* (2026-03-02) | [[superpowers-skills]], [[compound-engineering]], [[harness-engineering]] |
| @dotey: *Anthropic 今天发了一个新产品，可能会让一批做 AI 智能体基础设施的团队失业* (2026-04-09) | [[claude-managed-agents]], [[harness-engineering]], [[agent-architecture]], [[mcp]] |
| Vercel: *We removed 80% of our agent's tools* (2026-04-09) | [[tool-design]] |
| Sebastian Raschka: *Components of A Coding Agent* (2026-04-04) | [[coding-agent-components]], [[harness-engineering]], [[tool-design]] |
| Rahul Gag / Thoughtworks: *Feedback Flywheel* (2026-04-08) | [[feedback-flywheel]], [[harness-engineering]], [[llm-wiki-pattern]] |
| @dotey 转述: *访谈｜Codex 团队如何用自己的产品构建产品* (2026-04-06) | [[codex-team-practices]], [[agent-first-engineering]], [[harness-engineering]] |
| Thariq Shihipar / Anthropic: *构建 Claude Code 的经验：我们如何使用 Skills* (2026-03-18) | [[skills-classification]], [[superpowers-skills]], [[harness-engineering]] |
| Cyronlee 及团队: *Effective Cursor：AI 辅助开发工程化实践* (2026-04-10 抓取) | [[effective-cursor]], [[harness-engineering]], [[context-engineering]] |
| @HiTw93: *你不知道的 Claude Code：架构、治理与工程实践* (2026-03-12) | [[claude-code-architecture]], [[context-engineering]], [[harness-engineering]], [[skills-classification]] |
| @HiTw93: *你不知道的 Agent：原理、架构与工程实践*（中文 2026-03-19 / 英文 2026-03-22） | [[agent-engineering-guide]], [[context-engineering]], [[tool-design]], [[agent-evaluation]], [[agent-architecture]] |
| Anthropic: *Multi-Agent Coordination Patterns: Five Approaches and When to Use Them* (2026-04-12) | [[multi-agent-patterns]], [[agent-architecture]], [[agent-engineering-guide]] |
| 腾讯研究院 (Yousa 博阳): *一文读懂 Harness Engineering：从14篇工程文章中，寻找那个让AI不再离经叛道的壳* (2026-04-03) | [[harness-engineering]] |
| Vastt.AI: *Claude Code 必学技巧：worktree！* (小红书, 2026-04-13) | [[claude-code-worktree]], [[agent-first-engineering]], [[harness-engineering]] |
| @hylarucoder: *Harness Engineering 原则：让 Coding Agent 更有灵性* (X.com, 2026-04-12) | [[harness-engineering-principles]], [[progressive-disclosure]], [[agent-first-engineering]] |
| @yuanhao: *我是怎么运作的：内观一个自进化 Agent 的 Harness* (X.com, 2026-04-13) | [[self-evolving-agent-case-study]], [[harness-engineering]], [[context-engineering]], [[feedback-flywheel]] |
| @dotey: *Anthropic 官方博文：多智能体协作指南（中文译）* (X.com, 2026-04-12) | [[multi-agent-patterns]]（内容与 `raw/multi-agent-coordination-patterns.md` 相同，已摄入） |
| @akshay_pachaar: *The Anatomy of an Agent Harness* (X.com, 2026-04-06) | [[anatomy-of-agent-harness]], [[harness-engineering]], [[context-engineering]], [[tool-design]], [[multi-agent-patterns]] |
| @dotey + Peter Pang (CREAO): *为什么你的"AI 优先"战略可能大错特错？* (X.com + 原文, 2026-04-13) | [[agent-first-engineering]], [[harness-engineering]], [[feedback-flywheel]] |
| shareAI-lab: *learn-claude-code: Harness Engineering for Real Agents* (GitHub, 2026-04-15) | [[harness-engineering]], [[memory-system]], [[progressive-disclosure]] |
| maxlv: *用 Claude Code 将三万行 Go 项目移植到 Rust：Agent Team 实践与 Harness 效率优化* (2026-04-12) | [[agent-team-case-study]], [[multi-agent-patterns]], [[harness-engineering]], [[memory-system]], [[context-engineering]] |
| Chenyu Zhou et al. (SJTU/SYSU/CMU/OPPO): *Externalization in LLM Agents: A Unified Review of Memory, Skills, Protocols and Harness Engineering* (arxiv 2604.08224, 2026-04-09) | [[externalization-framework]], [[memory-system]], [[skills-classification]], [[mcp]], [[harness-engineering]], [[agent-architecture]] |
| Thariq Shihipar / Anthropic: *Using Claude Code: Session Management & 1M Context* (X.com, 2026-04-16) | [[context-engineering]], [[claude-code-architecture]], [[coding-agent-components]] |
| Addy Osmani: *Loop Engineering* (2026-06-07；X 转发版 2026-06-09，`raw/Loop Engineering.md` 与 `raw/Loop Engineering..md` 同文) | [[loop-engineering]], [[harness-engineering]], [[long-running-agent-state]], [[multi-agent-patterns]], [[skills-classification]] |
| Sydney Runkle / LangChain: *The Art of Loop Engineering* (2026-06-17) | [[loop-engineering]], [[observability]], [[agent-evaluation]], [[harness-engineering]] |
| @h100envy: *Loop Engineering: A Technical Roadmap for an Autonomous Loop* (X.com, 2026-06-22) | [[stateless-loop-mechanics]], [[reward-hacking-defense]], [[loop-engineering]], [[context-engineering]], [[agent-security]], [[observability]], [[long-running-agent-state]] |
| @akshay_pachaar: Karpathy × Loop Engineering 帖 (X.com, 2026-06-23；其引用正文《Loop Engineering Clearly Explained》未入库) | [[loop-engineering]] |
| Andrew Ng / The Batch #359 (2026-06-26；仅收录 Ng 开篇信 + GLM-5.2 reward hacking 部分) | [[loop-engineering]], [[reward-hacking-defense]], [[feedback-flywheel]], [[agent-first-engineering]] |
| i陆三金（微博转述 Matt Pocock）: *Matt Pocock 六大失败模式与 skills 仓库* (2026-04-28) | [[pocock-failure-modes]], [[skills-classification]], [[context-engineering]], [[reward-hacking-defense]] |
| Thariq Shihipar / Anthropic: *Using Claude Code: The Unreasonable Effectiveness of HTML* (X.com, 2026-05-09) | [[html-as-output-format]], [[loop-engineering]], [[llm-wiki-pattern]] |
| Sarah Chieng / Cerebras: *Fast Models Need Slow Developers* (AI Engineer 演讲, 2026-05-23) | [[fast-models-slow-developers]], [[loop-engineering]], [[long-running-agent-state]], [[context-engineering]], [[multi-agent-patterns]] |
| 李是希 / 腾讯云开发者: *自掏腰包一万元，拥抱 AI 这一年，我的工具、实践和思考* (2026-04-10) | [[llm-wiki-pattern]], [[agent-first-engineering]], [[claude-code-worktree]], [[observability]], [[feedback-flywheel]], [[harness-engineering]] |
| Geoffrey Huntley: *Ralph Wiggum as a "software engineer"* (2025-07-14) | [[ralph-loop]], [[loop-engineering]], [[stateless-loop-mechanics]], [[reward-hacking-defense]], [[anatomy-of-agent-harness]] |
| Geoffrey Huntley: *everything is a ralph loop* (2026-01-17) | [[ralph-loop]], [[loop-engineering]], [[feedback-flywheel]] |
| Simon Willison: *Designing agentic loops* (2025-09-30) | [[designing-agentic-loops]], [[loop-engineering]], [[agent-security]], [[tool-design]], [[stateless-loop-mechanics]] |
| Avi Chawla / Akshay Pachaar (Daily Dose of DS): *Loop Engineering, Clearly Explained!* (2026-06-27) | [[loop-engineering]], [[tool-design]], [[context-engineering]] |
| swyx / Latent.Space: *[AINews] Loopcraft: The Art of Stacking Loops* (2026-06-12，原链已 404，Wayback 抢救) | [[loop-engineering]] |
| Walden Yan / Cognition: *Don't Build Multi-Agents* (2025-06-12，"Context Engineering"一词出处) | [[multi-agent-patterns]], [[context-engineering]], [[loop-engineering]] |
| Anthropic: *How we built our multi-agent research system* (2025-06-13) | [[multi-agent-patterns]], [[tool-design]], [[observability]], [[agent-evaluation]], [[context-engineering]] |
| Harrison Chase / LangChain: *How and when to build multi-agent systems* (2025-06-16) | [[multi-agent-patterns]], [[context-engineering]], [[observability]] |
| Harrison Chase / LangChain: *Wiki Memory* (2026-06-30) | [[llm-wiki-pattern]], [[memory-system]] |
