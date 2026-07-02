# Matt Pocock 六大失败模式

TypeScript 课程作者 Matt Pocock 把 AI 编程的常见问题归纳为六个失败模式，每个模式配一个 skill 作为对策、引一部软件工程经典作为理论根据（仓库 github.com/mattpocock/skills，2026-04 底登顶 GitHub Trending，总 star 破 3 万）。核心论点：**软件工程基本功在 AI 时代比以往任何时候都更重要**——他的 skills 不是新发明，而是把 Brooks、DDD、Ousterhout、Kent Beck 的经典概念翻译成 agent 可执行的流程。

## 六个失败模式与对策

### 1. AI 没做我想要的 → grill-me

诊断词来自 Frederick Brooks《设计的设计》：**设计概念（Design Concept）**——多人协同设计时漂浮在他们之间的无形共同理解。你和 AI 之间缺的就是这个。

grill-me skill 全文只有几行："以无情审问的方式采访我，直到我们达成共识。逐一追究设计树的每个分支，一个一个地解决依赖关系。对每个问题提供你的推荐答案。每次只问一个问题。"实际会产生 40-60 个问题，把 AI 变成不断抛出想法试图达成共识的对手。

Pocock 认为这**优于 Claude Code 默认的 plan 模式**：plan 模式急于创建一个资产（计划）然后开始干活，grill-me 先明确设计概念。

### 2. AI 太啰嗦、鸡同鸭讲 → ubiquitous-language

诊断词来自领域驱动设计（DDD）：**通用语言（Ubiquitous Language）**——开发者对话、代码命名、领域专家交流共用同一个领域模型。

skill 扫描代码库提取所有术语生成 Markdown 表格，每次规划时带入。观察思维链的效果：AI 用和你完全一致的词汇思考，规划质量和实现贴合度都提升。

### 3. 做了正确的事但代码不工作 → tdd

诊断词来自《程序员修炼之道》："**跑在前灯前面**"——开车太快，灯光照不到的路你看不见。**反馈速度是你的速度上限**。没有类型检查、测试、静态分析，AI 就是在黑暗中编程；而 AI 的默认行为是先写完所有实现再想起测试，总是一次做太多。

tdd skill 强制红-绿-重构循环：先写失败的测试，再让实现通过，然后重构。**AI 很难在这个模式下作弊，因为测试必须在代码存在之前写好**（这是 [[reward-hacking-defense]] 的时序版防御：把 oracle 的定义权在时间上前置，使"改测试凑绿"失去空间）。

### 4. 代码库太混乱、AI 越改越烂 → improve-codebase-architecture

诊断词来自 John Ousterhout《软件设计哲学》：**深模块 vs 浅模块**。浅模块（接口复杂、功能少、大量小文件互相依赖）逼 AI 手动追踪整个依赖图，很快迷失；深模块（接口简单、内部封装大量功能）让 AI 只需理解接口。深模块代码库也更易测试：在模块外部建测试边界，从接口层验证行为。

skill 扫描代码库找出可合并为深模块的代码群并提重构建议。他自己的例子：把浏览器端视频编辑器前后端完整流程包进一个大模块统一从外部测试，AI 表现"翻天覆地"。**好的代码库就是容易测试的代码库**——代码库架构本身是 Harness 的一部分。

### 5. 大脑跟不上 → 灰箱思维

交付比以前多，但更累、对代码库理解越来越模糊（即 [[loop-engineering]] 语境下的 comprehension debt）。

解法是把深模块当**灰箱**：你设计接口、你验证行为，内部实现委托给 AI，不需要审查每一行。口诀：**设计接口，委托实现**（Design the interface, delegate the implementation），出处是 Kent Beck"每天投资于系统的设计"。

这也是他反对 specs-to-code 的最本质理由：**specs to code 是在撤资系统设计，而你应该持续投资**。

### 6. 大任务让 AI 进入愚蠢区 → DAG 看板

他的 LLM 基本认知模型：**智慧区和愚蠢区**。上下文约 100k token 之前 LLM 工作良好，超过后注意力机制压力平方级增长、开始变笨（与 [[context-engineering]] 的 context rot 阈值观察相互印证）。

大任务不能在一个上下文里完成，但顺序多阶段计划又只能被单 agent 线性执行。解法：把大任务变成**有向无环图（DAG）的看板**，任务间有阻塞关系，无阻塞的任务可被多个 agent 并行领取（比线性 plan 更细粒度的 [[multi-agent-patterns]] 任务分发结构）。

## 整体观察

- 六个 skill 不是孤立工具，可以构成一套完整工作流：grill-me 对齐意图 → ubiquitous-language 对齐词汇 → DAG 拆解 → tdd 小步实现 → 深模块架构持续重构 → 灰箱委托控制认知负担
- 与 [[harness-engineering-principles]]"品味编码为规则"同路线：把资深工程师的判断外化为 agent 可执行的流程
- 失败模式一/二解决"意图对齐"（对应 Osmani 的 intent debt），三/四解决"验证与架构"，五/六解决"人与上下文的认知边界"——正好覆盖 agent 协作的三大断裂面

## 关联主题

- [[skills-classification]] — skill 设计哲学：一个失败模式一个 skill，description 即触发条件
- [[superpowers-skills]] — 同类"流程外化"技能库；grill-me 与 brainstorming 技能的定位相似
- [[reward-hacking-defense]] — tdd 强制"测试先于代码"是防作弊的时序版防御
- [[context-engineering]] — 智慧区/愚蠢区即 context rot 的通俗表述（~100k 阈值）
- [[multi-agent-patterns]] — DAG 看板是任务级并行分发结构
- [[loop-engineering]] — 灰箱思维给 comprehension debt 画出可持续的边界：审接口不审每行
- [[agent-first-engineering]] — "基本功更重要"与"代码仓库即记录系统"同一立场
- [[codex-team-practices]] — 对照：Codex 团队的极简 spec vs Pocock 反对 specs-to-code，两者都反对重文档、主张持续设计

---

## 来源

- i陆三金（微博转述）: Matt Pocock 六大失败模式 (2026-04-28)  
  https://weibo.com/1706699904/5292728204132909  
  原始抓取：`raw/微博正文.md`
- Matt Pocock skills 仓库：github.com/mattpocock/skills（未入库）
- AI Engineer 演讲：youtube.com/watch?v=v4F1gFy-hqg 、youtube.com/watch?v=-QFHIoCo-Ko（未入库）
