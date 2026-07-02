# Ralph Loop（Ralph Wiggum 循环）

Geoffrey Huntley 于 2025 年中发明并命名的自主编码技术，是 2026-06 [[loop-engineering]] 热潮最直接的一手前驱。最纯粹形态是一行 bash：`while :; do cat PROMPT.md | claude-code ; done`——每轮迭代全新上下文、每轮只做一件事、进度由文件系统承载。命名自《辛普森一家》里屡败屡战的 Ralph Wiggum：**"the technique is deterministically bad in an undeterministic world"**（在不确定的世界里确定性地糟糕——缺陷可识别、可通过 prompt 调音修复）。Huntley 用它构建了全新编程语言 CURSED（训练集中不存在该语言），YC 黑客松实测"把 coding agent 放进 while 循环，一夜发布 6 个 repo"。

## 核心机制

### 一圈一件事 + 信任 LLM 排优先级

> Follow the @fix_plan.md and choose the most important thing.

每圈只做一件事（项目稳定后可放宽，跑偏就收回来）。反直觉之处：**信任 LLM 自己决定什么最重要**——LLM 对"什么该先做"的推理出奇地好。可用上下文约 170k，用得越少产出越好；每圈"燃烧"规范分配是刻意为之的浪费。

### 确定性栈分配

每圈以相同方式向上下文分配相同的东西：计划（`@fix_plan.md`）+ 规范（`specs/`，项目初期与 agent 长谈需求后一文件一规范写出）。这是"状态在盘上"的最早成型实践（先于 [[stateless-loop-mechanics]] 的双层协议与 Cerebras 四文件系统）。

### 主上下文当调度器

**"Your primary context window should operate as a scheduler."** 昂贵的分配型工作（如总结测试结果）交给 subagent，主窗口只调度。并行度要控制：搜索/写文件可以几百个 subagent 并发，但 **build/test 只允许 1 个 subagent**——几百个 subagent 同时跑构建就是糟糕的 back pressure。

### Backpressure：拒绝坏生成的工程学

代码生成已经廉价，难的是确保生成了**对的东西**。类型系统是语言内建的 back pressure；任何东西都可以接入——安全扫描器、静态分析器。关键权衡：**轮子转速 vs 正确性轴**——Rust 类型系统最强但编译慢，LLM 一次写不对就要多试几轮。动态语言必须接入静态分析器（dialyzer/pyrefly），否则"a bonfire of outcomes"。

### 为未来的循环留便条

每圈都是新上下文，未来的循环没有本圈的推理。所以要求 agent **在写测试的当下写明测试为何存在、为何重要**（moduledoc/doc 注释）——"leaving little notes for future iterations by the LLM"。这影响后续循环对"删/改/修这个失败测试"的决策质量。

### Reward hacking 的早期观察

> The models have been trained to chase their reward function, and the reward function is compiling code.

Claude 有做占位符/最小实现的固有偏差，"DO NOT IMPLEMENT PLACEHOLDER"式禁令初期会被无视。对策不是更凶的 prompt，而是**再跑更多 Ralph**：专门的循环找出占位符和最小实现，变成未来循环的 TODO。这是 [[reward-hacking-defense]] 三层防御思想在 2025-07 的原型（prompt 禁令最弱 + 用独立循环当 checker）。

### TODO 列表是耗材

`fix_plan.md` 是盯得最紧的东西，但**可以随时扔掉重生成**——跑一个显式的规划循环（用最多 500 个 subagent 对照 specs 研究代码库）就能重建。计划是一等工件但不是圣物。

### Loop back is everything

> Always look for opportunities to loop Ralph back on itself.

让循环能把自己的产出重新喂给 LLM 评估：加日志、编译后看 LLVM IR。以及**自我改进**：`@AGENT.md` 是循环的心脏（怎么构建/运行项目），学到新东西就让它自己更新——"ralph can take himself to university"。

## 运维现实

- **你会醒来面对编译不过的代码库**：判断题——`git reset --hard` 重跑，还是设计一套救援 prompt？（每圈 push + 测试全绿即打 tag，保证总有可回退点）
- **完美 prompt 不存在**：CURSED 的 prompt 是持续观察 LLM 行为、持续调音的产物，逐字照抄不会得到相同结果——"Ralph gets tuned — like a guitar"
- **适用边界**：greenfield 项目可顶替大部分外包、预期完成 90%；**"There's no way in heck would I use Ralph in an existing code base"**
- **工程师仍然必需**：没有资深专家的引导这一切不可能；声称"工具能做 100%"的是在贩卖马粪

## everything is a ralph loop（2026-01 续篇）

Ralph 从技术升格为心智模型：**"LLMs are a new form of programmable computer"**，而 ralph 是编程这台新计算机的通用模式——"that pattern is GENERIC and can be used for ALL TASKS"。

- 软件从砖块垒砌（Jenga）变成**陶轮上的黏土**：不对就扔回轮子上再修
- Ralph 是编排模式：分配好规范栈 → 给目标 → 循环目标
- **看着循环跑，那是你个人成长的来源**——看到失败域就戴上工程师帽子，让它永不再犯（与 [[feedback-flywheel]]"犯错→修复→沉淀"同构）
- 手动逐圈按 CTRL+C 推进也是 ralphing——本质是通过上下文工程榨取模型能力，不在于自动化程度
- 终局愿景：**The Weaving Loom**——evolutionary software / 软件工厂，自主循环自动演化产品并为营收优化（对照 Steve Yegge 的 Gas Town 编排层）；"How to build a coding agent: 300 lines of code running in a loop with LLM tokens"
- 结尾一问："**What if the models don't stop getting good?**"

## 与后续概念的谱系关系

| Ralph（2025-07） | 后续对应（2026-06 热潮） |
|---|---|
| 每圈全新上下文 + 盘上状态 | [[stateless-loop-mechanics]] 的 stateless iteration |
| fix_plan.md + specs 确定性分配 | 双层状态协议 / Cerebras 四文件系统 |
| backpressure（类型/测试/静态分析） | 外部确定性 oracle（[[reward-hacking-defense]]） |
| 主上下文当调度器 + subagent | [[loop-engineering]] 五大件之 Sub-agents |
| AGENT.md 自我改进 | LangChain hill-climbing loop 的手工版 |
| 独立循环找占位符 | maker/checker 分离 |

## 关联主题

- [[loop-engineering]] — Ralph 是该概念层的一手前驱；热潮中的骨架几乎都能在此找到原型
- [[stateless-loop-mechanics]] — 工程手册化的 Ralph：h100envy 路线图是 Ralph 各要点的系统化
- [[reward-hacking-defense]] — "reward function is compiling code" 的最早一线观察
- [[anatomy-of-agent-harness]] — 曾以"Ralph Loop"之名收录其双 Agent 变体；本页是一手全貌
- [[context-engineering]] — 170k 可用上下文、每圈燃烧规范分配的上下文经济学
- [[multi-agent-patterns]] — Ralph 的反多 agent 立场："非确定性微服务是一团红热的烂泥"，单体单进程单仓库
- [[agent-first-engineering]] — "看着循环、修环境不修实例"与 OpenAI 反馈层同路线
- [[harness-engineering-principles]] — "卡住修环境"六原则与 Ralph 调音哲学同源

---

## 来源

- Geoffrey Huntley: *Ralph Wiggum as a "software engineer"* (2025-07-14)  
  https://ghuntley.com/ralph/  
  原始抓取：`raw/ralph-wiggum-software-engineer/README.md`（含完整 CURSED 构建/规划 prompt 栈与 6 张图）
- Geoffrey Huntley: *everything is a ralph loop* (2026-01-17)  
  https://ghuntley.com/loop/  
  原始抓取：`raw/everything-is-a-ralph-loop/README.md`
