# Harness Engineering 原则：让 Coding Agent 更有灵性

**来源：** https://x.com/hylarucoder/status/2043202352447189368?s=12
**抓取日期：** 2026-04-13
**作者：** 海拉鲁编程客 @hylarucoder
**发布日期：** 2026-04-12

---

最近实践了一些 harness engineering，在 `AGENTS/CLAUDE.md` 加了一个原则章节用于指挥 coding agent。个人觉得蛮好用的，推荐给大家试试。

## 原则

1. **代码仓库是唯一的记录系统**：不在 repo 里的知识对智能体不存在。讨论、脑中决策、外部文档——如果影响开发，必须落地为 repo 内的 versioned artifact

2. **本文件是地图，不是百科全书**：保持 ~100 行，指向 docs/ 深层。每层只暴露本层信息 + 下一步导航

3. **把品味编码为规则**：优先用 linter、结构测试、CI 检查来强制约束，而非自然语言指令。可机械验证 > 散文指南

4. **计划是一等工件**：执行计划带进度日志，versioned 并集中存放于 `docs/exec-plans/`

5. **持续垃圾回收**：技术债以小额持续偿还，不攒到大规模清理。差距追踪见 `docs/exec-plans/tech-debt-tracker.md`

6. **卡住时修环境，不是更用力**：智能体遇到困难时，问"缺什么上下文、工具或约束"，然后补进 repo

---

在实际编码中，这段提示词在大部分情况下的表现都比不加这段提示词好上不少。包括 opus 4.6、gpt 5.4 以及 MiniMax AI，感觉整体干活多了点灵性。

需要补充说明的是，作者对超大篇幅的 AGENTS.md 的有效性存疑。追求只加几行就能有不少提升的方案。AGENTS.md 成为地图后，还需要增加一节「深入阅读」做配合。

作者分享了自己项目中「深入阅读（按需查看）」章节的示例截图，展示了按主题组织的 docs/ 文档索引表：

![[harness-engineering/hylarucoder-deep-reading-table.jpg]]

表格包含的主题分类：后端架构、前端架构、认证与会话、安全规则、测试与可靠性、交付标准、权限模型、部署、执行计划、产品需求、业务规则、协作原则、外部参考、文档总入口（docs/README.md）。

---

## 精选评论

> 跑 Hermes Agent 几个月，用 SOUL.md+Skills 两层架构，思路和你很像。核心发现：扁平规则列表在长对话里衰减很快。改成「触发条件→步骤→已知坑」的结构化 Skill 文件，遵循率显著提升。关键：skill 按需加载不占 context，而 AGENTS.md 每轮都在上下文里，越长越容易被忽略。
> — @Linsongrong1 · 👍 4

> 深入阅读claude会不读，在你指出他没读的时候再和你道歉
> — @NeverMoreNg · 👍 4

> rule + hook，hook是基本盘，rule在长对话经常不被遵循
> — @mylifcc · 👍 2

> 深有同感。我的做法是把原则拆成两层：SOUL.md 定义身份和价值观（不常变），SKILL.md 定义操作流程（频繁迭代）。关键发现是——把失败记录也写进 skill，比如'CDP远程fill()必须修pointer-events'这种踩坑，比成功经验更有价值。Agent 下次遇到同类问题直接跳过，不再重复试错。
> — @Linsongrong1 · 👍 1

> 一样的思路，把项目的需求、案例、坑、部署放在doc/下面，每次新的session开头指示ai学习现状然后开工。也是因此发现claude假读的问题，gpt5.4反而读得很细致…
> — @relusvous · 👍 0
