# Loop Engineering（循环工程）

Loop Engineering 是 2026 年 6 月爆发的概念层：**把"你自己"从 prompt agent 的位置上替换下来，转而设计那个替你 prompt agent 的系统**。一个 loop 可理解为"递归目标"——你定义一次目的，AI 迭代直到完成。导火索是 Claude Code 负责人 Boris Cherny 的言论（"I don't prompt Claude anymore. I have loops running that prompt Claude... My job is to write loops"）和 Peter Steinberger 的呼应（"You should be designing loops that prompt your agents"），随后 Addy Osmani、LangChain、Andrew Ng、swyx（loopcraft）等人在两周内各自给出框架。手动会话里人做两件事：决定 agent 下一步跑什么、在下一步之前检查输出——这两件事都是 agent 能走多远的天花板；loop engineering 把这两步都移入系统。

## 与 Harness 的关系：楼上一层

Osmani 的定位最清晰：[[harness-engineering]] 是给**单个 agent** 造运行环境；loop engineering 坐在 harness 之上一层——**"还是那个 harness，但它跑在定时器上、会派生小助手、会自我喂养"**。一年前想要 loop 得自己写一堆 bash 并永远维护它；现在这些件全部内建于产品（Codex app 与 Claude Code），loop 设计从"工具专属脚本"变成了"跨工具可移植的架构"。

swyx 称同一件事为 **loopcraft**（the art of stacking loops）：agent 的潜力不在模型，而在你围绕模型堆叠的循环。Akshay（@akshay_pachaar，44 万阅读帖）用 Karpathy 的话给出目的函数："Remove yourself as the bottleneck. Maximize your leverage."——并断言"模型正在变成大宗商品，真正的工程都在模型外面的 loop 里"。

## 三个互补框架

三个来源从不同高度切同一件事，可叠放使用：

### Osmani：五大件 + 磁盘记忆（组件视角）

| 组件 | 在 loop 中的职责 | Codex app | Claude Code |
|------|----------------|-----------|-------------|
| **Automations** | 心跳：按计划自主发现与分诊 | Automations tab + Triage inbox | 定时任务/cron、`/loop`、`/goal`、hooks、GitHub Actions |
| **Worktrees** | 并行隔离，agent 互不踩踏 | 每线程内建 worktree | `git worktree`、`--worktree`、subagent `isolation: worktree` |
| **Skills** | 固化项目知识，否则 agent 每轮重新猜 | `SKILL.md`，`$name` 调用 | `SKILL.md`（同格式） |
| **Plugins/Connectors** | 接入真实工具链（MCP） | Connectors + plugins | MCP servers + plugins |
| **Sub-agents** | 一个出主意、另一个检查 | `.codex/agents/` TOML | `.claude/agents/`、agent teams |
| **State（第六件）** | 盘上记忆：记录已完成/待办 | Markdown 或 Linear | Markdown（`AGENTS.md`、进度文件）或 Linear via MCP |

两个产品五大件一一对应——**能力收敛意味着 loop 设计跨工具可移植**，不必再争论用哪个工具。

### LangChain：四层 loop 栈（层级视角）

1. **Agent loop** — 模型调工具直到任务完成（最基础的循环）
2. **Verification loop** — grader 按 rubric 打分，不合格带反馈重试（确定性检查或 LLM-as-judge）
3. **Event-driven loop** — 事件触发运行：cron、webhook、Slack channel；agent 从"你手动调用的东西"变成"系统里持续运转的组件"
4. **Hill-climbing loop** — 分析 agent 跑过的 trace，回写 harness 配置（prompt/工具/grader 调整）；**回路箭头不是回到顶端，而是伸进去直接改进内层 loop**——自动化的对象从"工作"变成"改进"

LangChain 判断：L1/L2 已被充分研究，**价值正在向 L3/L4 转移**——把 agent 嵌入生态并让它按你的标准持续自我改进。

### Andrew Ng：三个时间尺度（产品视角）

1. **Agentic coding loop**（分钟级）— agent 写码、测试、迭代到符合 spec
2. **Developer feedback loop**（小时级）— 开发者审视产品、修订 spec 与 vision
3. **External feedback loop**（天/周级）— 朋友反馈、alpha 测试、A/B 实验回灌 vision

Ng 的关键论断：中间那层不可自动化，因为**人对用户和产品语境有 context advantage**——他刻意不用"taste"这个词，因为"语境优势"给出了帮 AI 变好的清晰路径：只要人知道 AI 不知道的事，human-in-the-loop 就必须存在。

## 跨来源的共同骨架

五个来源视角不同，但骨架惊人一致：

1. **外部确定性检查**——maker 不能自评（详见 [[reward-hacking-defense]]：自评在统计层面是回声不是检查）
2. **Maker / Checker 分离**——写代码的 agent 给自己打分太宽容；`/goal` 的本质就是让一个新模型判定停机条件，maker-checker 分离应用于停机判定本身
3. **状态在盘上，不在上下文里**——模型跑完就忘，markdown/JSON/Linear/知识图谱（如 Zep Graphiti）承载"做完了什么、还剩什么"（详见 [[long-running-agent-state]] 与 [[stateless-loop-mechanics]]）
4. **退出条件先于运行定义**——"all tests pass and lint is clean, stop after two passes"；没有停机条件的 loop 只是烧 token 的随机游走
5. **刹车 + 观测性**——迭代上限、预算上限、结构化日志；harness 会随模型演化在生产中漂移，需要每次运行都有 trace（Comet Opik 一类工具），而非一个绿勾

## 一个 loop 的样子（Osmani 的晨间样板）

Automation 每晨运行 → 触发 triage skill 读昨日 CI 失败/开放 issue/近期 commit → 发现写入 markdown 或 Linear → 值得做的项各开一个隔离 worktree，sub-agent 起草修复 → 第二个 sub-agent 对照项目 skills 与既有测试评审 → connectors 开 PR、更新 ticket → loop 处理不了的落入 triage inbox 等人。**状态文件是整个系统的脊柱**：记住试过什么、什么通过了、什么还开着，明早的运行从今天停下的地方继续。你只设计了一次，没有 prompt 其中任何一步。

## Loop 不删除人：三个反而更尖锐的问题

Osmani 的警告：loop 改变工作，不消灭你的责任——且三个问题随 loop 变好而**更尖锐**：

- **验证仍在你**：无人值守运行的 loop 也在无人值守地犯错；"done"是主张不是证明
- **Comprehension debt**：loop 交付你没写过的代码越快，"存在的东西"与"你理解的东西"之间的沟越宽
- **Cognitive surrender**：loop 自己会跑时，最舒服的姿势是不再有观点、照单全收。设计 loop 这同一个动作，带判断做是解药，为逃避思考做是加速器

两个人可以搭建完全相同的 loop 得到相反的结果：一个用它在深刻理解的工作上提速，另一个用它彻底回避理解。**loop 分辨不出差别，你可以。**这也是 loop 设计比 prompt 工程更难而非更容易的原因——Cherny 的意思不是工作变轻松了，而是**杠杆点移动了**。

## 关联主题

- [[harness-engineering]] — loop 的楼下一层：单 agent 的运行环境；六大配置面即 Osmani 五大件的 Claude Code 侧展开
- [[stateless-loop-mechanics]] — loop 的工程实现手册：无状态迭代、上下文构建、隔离、刹车、四种死法
- [[reward-hacking-defense]] — 共同骨架第 1、2 条的深化：为何检查必须外部化、如何防 agent 骗过检查
- [[long-running-agent-state]] — 第六件"磁盘记忆"的既有实践：HANDOFF.md、feature_list.json、双层状态
- [[multi-agent-patterns]] — Generator-Verifier 即 maker/checker 分离的模式化表述
- [[claude-code-worktree]] — Worktrees 组件的实操细节
- [[skills-classification]] — Skills 组件：loop 里的"intent 外化"，没有它 loop 每轮从零重推项目
- [[observability]] — 刹车与 trace：hill-climbing loop 的输入就是 trace 分析
- [[feedback-flywheel]] — Ng 三层 loop 与反馈飞轮的四种节奏高度同构
- [[agent-first-engineering]] — "human context advantage" 呼应人类在 AI-First 工程中的不可替代角色

---

## 来源

- Addy Osmani: *Loop Engineering* (2026-06-07)  
  https://addyosmani.com/blog/loop-engineering/ （X 转发版 2026-06-09：https://x.com/addyosmani/status/2064127981161959567 ，内容相同）  
  原始抓取：`raw/Loop Engineering.md`、`raw/Loop Engineering..md`（两文件同文）
- Sydney Runkle / LangChain: *The Art of Loop Engineering* (2026-06-17)  
  https://www.langchain.com/blog/the-art-of-loop-engineering  
  原始抓取：`raw/The Art of Loop Engineering.md`
- @akshay_pachaar: Karpathy × Loop Engineering 帖 (X.com, 2026-06-23)  
  https://x.com/akshay_pachaar/status/2069769689560187027  
  原始抓取：`raw/X 上的 Akshay 🚀….md`（注：帖中引用的正文《Loop Engineering Clearly Explained》未入库）
- Andrew Ng: *The Batch #359* 开篇信——3 Key Product Development Loops (2026-06-26)  
  https://www.deeplearning.ai/the-batch/issue-359  
  原始抓取：`raw/A New Generation Studies AI, Apple's Recipe for On-Device Models, GLM5.2 Tackles Open-Ended Problems.md`
- @h100envy: *Loop Engineering: A Technical Roadmap for an Autonomous Loop* (X.com, 2026-06-22)  
  https://x.com/h100envy/status/2068987470960623783  
  原始抓取：`raw/Loop Engineering A Technical Roadmap for an Autonomous Loop.md`
