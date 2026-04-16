# Harness Engineering 六原则

六条在 AGENTS.md/CLAUDE.md 中加入的 Harness Engineering 原则，核心主张：让 Coding Agent 在项目代码库本身的结构约束下"更有灵性"——而非靠更长的 prompt。作者 @hylarucoder 强调：追求只加几行就能有不少提升的方案，对超大篇幅 AGENTS.md 的有效性存疑。

**来源：** @hylarucoder（海拉鲁编程客）- X.com 推文线程 (2026-04-12)  
**抓取：** 2026-04-13（`raw/hylarucoder-harness-engineering-principles.md`）

---

## 六条原则

### 1. 代码仓库是唯一的记录系统

不在 repo 里的知识对智能体不存在。讨论、脑中决策、外部文档——如果影响开发，必须落地为 repo 内的 versioned artifact。

这与 [[agent-first-engineering]] 的核心主张一致：仓库即记录系统（Repo as Record System），但更明确：不是"建议落地"，而是"不落地就不存在"。

### 2. 本文件是地图，不是百科全书

保持 AGENTS.md / CLAUDE.md ~100 行，指向 `docs/` 深层。每层只暴露本层信息 + 下一步导航。

这是 [[progressive-disclosure]] 原则的实践版：根目录配置文件只做导航，实质内容按需放在 `docs/` 子目录。作者配套使用"深入阅读（按需查看）"章节，按主题分类列出 docs/ 索引表（含后端架构、前端架构、认证、安全、测试、交付标准、权限、部署、执行计划等分类）。

### 3. 把品味编码为规则

优先用 linter、结构测试、CI 检查来强制约束，而非自然语言指令。**可机械验证 > 散文指南**。

与 [[harness-engineering]] 的 Sensors（传感器）层一致：将期望行为转化为可自动检查的信号，不依赖模型理解。

### 4. 计划是一等工件

执行计划带进度日志，versioned 并集中存放于 `docs/exec-plans/`。与随意放在 prompt 或脑子里的"计划"相比，落地到 repo 的计划可被 Agent 跨 session 访问、可被人类 review、可被 CI 追踪。

### 5. 持续垃圾回收

技术债以小额持续偿还，不攒到大规模清理。差距追踪见 `docs/exec-plans/tech-debt-tracker.md`。

Agent 时代的熵管理必须更频繁：Agent 产生技术债的速度远高于人工，必须配套高频清理机制。与 [[agent-first-engineering]] 的"熵管理"章节呼应。

### 6. 卡住时修环境，不是更用力

智能体遇到困难时，问"缺什么上下文、工具或约束"，然后补进 repo。

本质上是把 Debug Agent 行为转化为改善 Harness 的机会。与 [[harness-engineering]] 的核心洞察"Harness 工程是发现和修复系统漏洞"一致。

---

## 精选评论洞察

评论区补充了几个关键实践变体，直接扩展了原则内容：

### SOUL.md + SKILL.md 两层架构

> "SOUL.md 定义身份和价值观（不常变），SKILL.md 定义操作流程（频繁迭代）。关键发现是——把失败记录也写进 skill……比成功经验更有价值。Agent 下次遇到同类问题直接跳过，不再重复试错。"
> — @Linsongrong1

这是将原则 1（仓库即记录系统）与 [[skills-classification]] 结合的实践：**失败经验作为 skill 条目固化，比成功经验更有价值**，因为它直接阻止 Agent 重复踩坑。

### Skill 按需加载 vs AGENTS.md 常驻的对立

> "关键：skill 按需加载不占 context，而 AGENTS.md 每轮都在上下文里，越长越容易被忽略。"
> — @Linsongrong1

对原则 2 的补充：AGENTS.md 作为地图而不是百科全书，不仅是"好读"的问题，更是 **context budget** 的问题。这直接支持 [[progressive-disclosure]] 的描述符常驻 vs 内容按需模型。

### Hook 是基本盘，Rule 在长对话中衰减

> "rule + hook，hook 是基本盘，rule 在长对话经常不被遵循。"
> — @mylifcc

对应 [[harness-engineering]] 的 Harness 层 vs Skill Pack 层分析：Rules（prompt 层）在长对话中衰减；Hooks（程序层）是可信的强制执行机制。对应原则 3 的"可机械验证 > 散文指南"。

### 失败记录的具体价值

> "把失败记录也写进 skill，比如 'CDP 远程 fill() 必须修 pointer-events' 这种踩坑，比成功经验更有价值。"
> — @Linsongrong1

提供了具体模式：具名的失败场景 + 正确处理方式 → 以 skill 形式固化 → Agent 下次遇到直接跳过重试。这是将[[feedback-flywheel]] 的反馈信号转化为持久知识的实践。

---

## 关联主题

- [[progressive-disclosure]] — 地图原则（原则 2）的理论基础；描述符常驻 vs 内容按需；AGENTS.md 越长越被忽略的实证
- [[agent-first-engineering]] — 代码仓库即记录系统（原则 1）的工程哲学；持续垃圾回收（原则 5）的熵管理原则
- [[harness-engineering]] — 六条原则是 Harness 设计的简洁提炼；原则 3 对应 Sensors 层；原则 6 对应 Harness 迭代方法论
- [[skills-classification]] — SOUL.md + SKILL.md 两层架构与 Skills 分类的关系；失败记录固化为 skill 条目
- [[context-engineering]] — Skill 按需加载是 Context Budget 管理的具体策略；AGENTS.md 常驻 vs 按需加载的 context 成本分析
- [[feedback-flywheel]] — 失败记录写进 skill 是反馈飞轮的持久化机制
- [[claude-code-architecture]] — Hooks 与 Rules 分层的实践架构；Hook 作为基本盘的工程理由
