# 快模型需要慢开发者（Fast Models Need Slow Developers）

Cerebras 开发者体验负责人 Sarah Chieng 在 AI Engineer（伦敦）的演讲。背景：Cerebras 与 OpenAI 合作的 Codex Spark 达到 **1,200 tokens/s**，约为 Sonnet/Opus 家族（40-60 tok/s）的 20 倍，且只是快模型时代的第一个。核心论点：过去两年模型变大变聪明，但生成速度基本恒定（50-150 tok/s），开发者在慢速下养成的坏习惯——巨型 prompt 求一把梭、无人监督的多 agent swarm、生成完才 review——**在 20x 速度下会以 1,200 tok/s 的速率生成坏代码和技术债**。快模型反而要求开发者更慢、更有纪律：实时监督、持续验证、用持久上下文文件约束生成。

## 速度从何而来（推理栈全层优化）

- **硬件 / memory wall**：权重与 KV cache 在存储与芯片间的搬运占推理延迟的 50-80%；Cerebras/Groq 路线是把内存以 SRAM 形式铺到晶圆上，每个核直连所需数据
- **Disaggregated inference**（近几个月商业化）：prefill（并行、compute-bound）与 decode（逐 token、memory-bound）拆到各自优化的硬件上分别执行
- **模型架构**：MoE 每 token 只激活子集专家；REAP（Router-weighted Expert Activation Pruning）按实际用例把从不激活的专家直接剪掉
- **推理层**：KV cache 复用，避免每步重算整段注意力

## 实时工程 Playbook

### 1. 快慢模型分层编排

模型选型从"智能、成本"二维变成三维：**智能、成本、速度**。心智模型：**大模型做规划，快模型做执行**——用 GPT-5.4 级别的模型生成计划/长程工作流，再 spawn Codex Spark 级别的快 agent 逐条执行。进阶技巧：让强模型先做一次困难任务，**把成功轨迹捕获为 skill**，变成可验证可重复的工作流，之后由快模型在后台反复执行（轨迹固化，与 [[skills-classification]] 的"intent 外化"同机制）。

### 2. 验证基本免费 → 嵌入每一步

**1,200 tok/s 之下，验证的时间税被完全消除，"没有任何借口不做"**：测试套件、linting、pre-commit hooks、diff review、浏览器 QA 自动化——全部嵌入工作流的每一步，而不是攒到 push 前。同理**重构也基本免费**：每完成 checklist 一项就自动清理（删无用 import、统一函数结构），技术债变成每步小额偿还（呼应 [[agent-first-engineering]] 的清理层与 [[stateless-loop-mechanics]] 的"廉价检查常开"）。

### 3. Cherry-picking：用数量人工诱导品味

模型没有 taste，以前的笨办法是自己做示例或把 prompt 写到不如自己动手。现在：同样的时间让快模型生成 15 个版本、或 5 个 sub-agent 各生成 15 个（75 个版本），人来挑最好的。适合重数量/多样性的场景：UI 方向、架构方案、平面设计、研究方向。

### 4. 实时协作，不是 spawn 后走人

旧模式：spawn 一个会话 → 去买汉堡刷推特 → 回来收结果。新模式：**pair programmer**——你坐在前排做决策，AI 帮你做决策而不是替你做决策。防 slop 的具体做法：同时开 2-3 个会话贴身盯（而非 10 个无人监督）、精确 steering（"只改这个，先别动类型"、"那个实现不对，重来"）、显式护栏（禁删文件、max diff size、只读模式）。

### 5. 上下文管理更迫切，不是更宽松

以前 10 分钟填满上下文触发 compaction，现在 **30 秒**。快速推理下无法再容忍粗放实践：永远把大任务拆成小的有界目标，避开 80-100% 上下文区间。

**四文件持久状态系统**（每次新会话的外部记忆）：

| 文件 | 职责 |
|------|------|
| `agents.md` | 定义各 agent/sub-agent 的角色、边界与验证规则 |
| `plan.md` | 开局生成的整体计划与分步 checklist |
| `progress.md` | 已完成/进行中记录——新 agent 零上下文进来，读它就知道从哪接手 |
| `verify.md` | 每步执行后的验证规则：断言、依赖、格式检查 |

这是"状态在盘上"的又一独立印证，可与 Anthropic 的 feature_list.json（[[long-running-agent-state]]）和 @h100envy 的 STATUS.md + .loop_state.json 双层协议（[[stateless-loop-mechanics]]）对读：三套方案都把"计划/进度/验证"从上下文窗口挪到文件系统。

## 与 Loop Engineering 的关系

速度改变了 [[loop-engineering]] 的成本结构：checker 一侧（确定性验证、重构、多版本生成）的边际成本趋近于零，使"每步验证"从奢侈品变成默认项；但 maker 一侧的产出速度同时超过了人的阅读速度，**人的监督带宽成为更硬的瓶颈**——这正是"快模型需要慢开发者"的含义，与 Osmani"你的 review 带宽决定你能跑多少 agent，而不是工具"（orchestration tax）同一结论。

## 关联主题

- [[loop-engineering]] — 速度对 loop 成本结构的重塑：验证免费化 + 人的带宽瓶颈化
- [[stateless-loop-mechanics]] — "廉价检查常开"原则的极端化；四文件系统 vs 双层状态协议
- [[long-running-agent-state]] — 四文件系统是跨会话状态管理的又一实例
- [[context-engineering]] — compaction 提速 20 倍后，上下文纪律从最佳实践变成生存必需
- [[multi-agent-patterns]] — 快慢分层编排是 Orchestrator-Subagent 的速度维度特化
- [[skills-classification]] — 成功轨迹捕获为 skill：强模型探路、快模型复用
- [[agent-first-engineering]] — 持续小额清理 vs 周五大扫除；纪律先于吞吐
- [[reward-hacking-defense]] — 验证免费化降低了"确定性 gate 常开"的成本门槛

---

## 来源

- Sarah Chieng / Cerebras: *Fast Models Need Slow Developers*（AI Engineer 伦敦演讲, 2026-05-23）  
  https://www.youtube.com/watch?v=TeGsFFNqRLA  
  原始抓取：`raw/快模型需要慢开发者：超高速 AI coding 时代的工程纪律.md`（bestblogs.dev 字幕+摘要版）
