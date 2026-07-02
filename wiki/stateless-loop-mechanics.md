# 无状态循环工程手册（Stateless Loop Mechanics）

@h100envy 的《Loop Engineering: A Technical Roadmap》是 [[loop-engineering]] 五个来源中唯一可直接落地的工程手册：从零到"睡觉时不会爆炸的 loop"，每一步都给出机制层的 why 和可运行的 bash。核心命题：**loop 的天花板不是 prompt 写得多好，而是 loop 是否收敛于真相、而非变成昂贵的随机游走**。步骤顺序是严格的——跳过哪一步，loop 之后就在哪一步爆炸。

## 路线图总览

确定性检查 → 可靠的手动一遍（带测量）→ 最小无状态循环 → 带 token 预算的窄上下文构建 → 骗不过的检查（gate + judge）→ 盘上状态（md + json）→ 隔离（worktree/容器）→ 带日志的刹车 → 成本核算 → 上调度。

## Step 0：任务必须允许机器判定

loop 只在存在**独立于 agent 的判决**时才有意义：deterministic + idempotent 的外部 oracle（测试、类型检查、build、阈值数字）。flaky test 比没有测试更糟——它破坏停机条件。先对同一状态跑 10 次检查确认稳定；过不了这个过滤器，就不要建 loop（详见 [[reward-hacking-defense]]）。

## Step 1：先手动跑通一遍，并且测量

不要自动化还没手动跑通的东西。手动通过一次绿色检查，同时记录：模型调用次数、token 数、最常见的错误类型。这是 baseline——之后 loop 烧掉三倍资源时你才知道有东西坏了。**手动一遍不稳定，loop 会把不稳定乘上迭代次数。**

## Step 2：最小循环，以及为什么必须无状态

最小 loop 就是一个 while：检查不绿就再喂 agent 一次，`MAX_ITER` 封顶。关键性质：**每轮迭代从全新上下文启动 agent**。这不是偷懒，是工程决策，理由有二：

1. **质量（context rot）**：上下文窗口填满时模型可测量地退化——开头的指令被遗忘（lost-in-the-middle），历史越多模型越被自己的过往轮次分心。无状态迭代根治它：进度不靠 agent 的记忆，靠文件系统和 git 承载；每轮新启动读改动的文件和红色的测试，在短而新鲜的上下文里工作。**故意丢弃会话记忆，以免累积退化。**
2. **经济（二次方成本）**：有状态 loop 每轮要重读全部历史，第 k 轮为前 k 轮付费，成本二次方增长。无状态让每轮成本大致恒定：读盘上状态（小）+ 本轮工作，与历史长度无关。

上线前粗估上界：成本 ≈ 迭代数 ×（状态 token + 单轮工作 token）× 单价。吓到你就降 `MAX_ITER` 或拆阶段，**不要靠祈祷上线**。实践中的真实差距：同样的方法，有刹车的手里几百美元 API 结单，没刹车的烧掉数万——差别不在模型，在有没有真检查和限额。

## Step 2.5：迭代上下文的构建（多数 loop 死在这里）

"新鲜上下文"说来容易：喂整个 repo 树 = 杀死无状态的意义（窗口重新填满，context rot 回归）；喂太少 = agent 盲修。正确的迭代上下文只有三样：

1. **当前状态**（做完了什么、什么被阻塞）
2. **正在处理的那一个失败**（第一个失败的测试）
3. **只与该失败相关的文件切片**——不靠 agent 满树乱猜，用已有信号机械拼装：失败测试 stack trace 里的文件 + 上次 diff 改过的文件 + 测试 import 的文件。廉价、确定、可解释。

两条纪律：**显式 token 预算**（如 8000）——没有上限，二十轮后 loop 会重新淹死在自己的历史里，只是从对话走私成了文件；**先用笨启发式**——embeddings/依赖图更准但要单独调试，笨方法真的漏了再升级。

## Step 4：双层状态协议

一个 markdown 文件是底线，更稳的是**两层**：

- `STATUS.md`（人读）：Done / In progress / Next / Never（"不碰 infra/ 除非有人类"）——给你早晨扫一眼
- `.loop_state.json`（机读）：phase、iteration、last_green_commit、blocked_paths、open_failures、budget_spent——loop 逻辑解析它，**不依赖模型今天怎么复述计划**（自由文本每轮可能被重读出不同含义，逻辑关键字段必须结构化）

心法：**把 loop 当成你永远见不到的夜班。你评判它靠的是早晨的交接条，不是它凌晨三点做了什么。先设计交接条。**（与 [[long-running-agent-state]] 的 HANDOFF.md 模式同源）

## Step 5：隔离与爆炸半径

限额可以被一步超过，**访问是二元的**：loop 要么能毁掉 prod 要么不能。所以先物理隔离、后限额：

1. `git worktree` 单独工作副本 + 独立分支——loop 看不到你的工作分支
2. 真隔离用容器：工作目录可写、其余只读、**出站网络关闭**（`--network none`）。这不是偏执：loop 读取不可信输入（issue 文本、他人代码、commit message），任何一处都可能藏提示注入；没有出站网络 + 只读文件系统，最大伤害被锁死在沙箱里（参见 [[agent-security]]）

规则：**用"它能毁掉什么"定义 loop，而不是"你想让它做什么"。半径优先，任务其次。**

## Step 6：刹车 + 结构化日志

无人值守 loop 的最低刹车配置：

| 刹车 | 防什么 |
|------|--------|
| `MAX_ITER` | 转到没钱为止 |
| 单轮预算上限 | 单轮失控 |
| 重复失败熔断（同一失败 3 次 → 叫人） | 卡死空转 |
| heartbeat 文件（每轮更新时间戳） | 无声死亡 |
| reward-hacking gate（test/ diff 检查） | 作弊变绿 |
| 隔离（Step 5） | 爆炸半径 |

每个事件写一行 JSON（时间、轮次、类型、细节）进 `.loop_log.jsonl`。**没有日志，你凌晨三点面对烧完的 loop 只能猜；有日志，grep 一下就是诊断。**

## 四种死法与日志诊断学

| 死法 | 日志特征 | 病因 | 解药 |
|------|---------|------|------|
| **Runaway** | 连续 agent_call，无 green | 无步数/预算限额 | 迭代与预算上限 |
| **Silent death** | heartbeat 停更，无新事件 | 上下文填满 | 每阶段新鲜上下文；heartbeat 抓症状 |
| **Random walk** | 每轮 current_failure 换新，不向 green 收敛 | 无硬停机条件 | 确定性 fixpoint 检查 |
| **Understanding debt** | **日志里完全看不到** | loop 交付代码快过你阅读，你盲盖 diff | 不可跳过的人工阅读；唯一的 flag 是你的纪律 |

前三种是工程 bug——日志抓得住、刹车治得好。**第四种不是 loop 的 bug，是你作为工程师的退化，没有代码能修它**（与 Osmani 的 comprehension debt / cognitive surrender 同一诊断，见 [[loop-engineering]]）。

## 收尾原则

没有谁一上来就月发两百个 PR 跑一百个 agent。**都是从一个自己信得过的 loop 开始的：有真检查、有刹车、小到每个 diff 都读得完。**拿最无聊的任务包进这样一个 loop，先建那一个。

## 关联主题

- [[loop-engineering]] — 概念层总纲；本页是其"共同骨架"的逐条工程实现
- [[reward-hacking-defense]] — Step 0 与 Step 3 的展开：oracle 要求与三层防御
- [[long-running-agent-state]] — 双层状态协议与 HANDOFF.md/feature_list.json 的既有实践互补
- [[context-engineering]] — context rot 机制与文件系统作为上下文接口；本页给出 loop 场景下的窄切片构建法
- [[claude-code-worktree]] — Step 5 worktree 隔离的实操细节
- [[agent-security]] — `--network none` 与提示注入威胁模型
- [[observability]] — 结构化日志/heartbeat 是 trace 思想在 bash loop 尺度的最小实现
- [[anatomy-of-agent-harness]] — Ralph Loop（初始化 + 编码 Agent）是同一无状态思想的多会话版本
- [[ralph-loop]] — 2025-07 的一手前驱：本手册几乎每个要点（无状态迭代、盘上状态、backpressure、调度器心智）都能在 Ralph 找到原型
- [[designing-agentic-loops]] — YOLO 沙箱三对策与 Step 5 隔离同题；"清晰成功判据 + 试错"的问题选型前置于本手册 Step 0

---

## 来源

- @h100envy: *Loop Engineering: A Technical Roadmap for an Autonomous Loop* (X.com, 2026-06-22)  
  https://x.com/h100envy/status/2068987470960623783  
  原始抓取：`raw/Loop Engineering A Technical Roadmap for an Autonomous Loop.md`（含全部 bash 源码）
