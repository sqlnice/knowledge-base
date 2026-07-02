# Designing Agentic Loops（Simon Willison）

Simon Willison 2025-09-30 的命名之作——比 2026-06 的 loop engineering 热潮早九个月给这门手艺起了名字："**A critical new skill to develop is designing agentic loops.**" 他的定义系是热潮话语的源头之一：**agent = something that runs tools in a loop to achieve a goal**，用好它的艺术在于精心设计工具和循环。核心心智模型：**coding agent 是暴力求解器**——凡能归约为"清晰目标 + 一组可向目标迭代的工具"的问题，agent 往往能暴力磨出有效解。

## YOLO mode：收益与风险的权衡

Agent 天生危险——会做坏决策、会中提示注入。引 Solomon Hykes：**"An AI agent is an LLM wrecking its environment in a loop."**

默认逐条审批安全但乏味，且**大幅削弱暴力求解的效力**——所以各工具都有"YOLO mode"（全部默认放行）：危险，但也是拿到最高生产力的关键。无人值守 YOLO 的三大风险：

1. 坏 shell 命令误删/损坏你在乎的东西
2. **外泄攻击**——偷走 agent 可见的文件与数据（源码、环境变量里的 secrets 最脆弱）
3. 你的机器被当跳板攻击第三方（DDoS / 掩护攻击源）

三种对策：

1. **安全沙箱**（限制文件、secrets、网络）——Docker / Apple container，对多数人是可接受的风险
2. **用别人的电脑**（作者最爱）——GitHub Codespaces：按需容器 + 浏览器访问 + 免费额度；最坏情况是烧 Azure 的 CPU、泄露 checkout 的代码。Code Interpreter、Codex Cloud 同理
3. **承担风险裸奔**——避免暴露于恶意指令源并祈祷。"**Most people choose option 3.**"

Anthropic 官方 Safe YOLO mode 文档的立场与 1 一致：`--dangerously-skip-permissions` 应在**无互联网访问的容器**里用；**把出站网络锁到可信主机白名单是防外泄的关键**（与 [[stateless-loop-mechanics]] 的 `--network none`、[[agent-security]] 的威胁模型一致，且早于两者）。

## 为循环选工具：shell 命令优于 MCP

**"It's usually more productive to think in terms of shell commands instead [of MCP]. Coding agents are really good at running shell commands!"**

- 不堆 MCP，而是写一份 **AGENTS.md 放一个用法示例**——一行 `shot-scraper http://... -w 800 -o example.jpg` 就足够 agent 举一反三
- 好的 LLM 本来就认识海量现成工具："use playwright python" / "use ffmpeg" 直接说就行——**因为它在循环里跑，起初用错了也能自己恢复、自己摸出正确的咒语**
- 环境要允许它装包（NPM/PyPI），同时确保乱装包不会弄坏你的主机

这是对 [[mcp]] / [[tool-design]] 的一个重要反方观点：循环的自纠错能力降低了对精致工具接口的依赖。

## 紧作用域凭证

理想是零凭证；必须给时两条纪律：

1. **只给测试/staging 环境的凭证**，让损害有边界
2. **能花钱的凭证必须配紧预算**

范例（也是作者意识到"这是一门手艺"的起点）：调查 Fly.io 冷启动——专为此建一个 organization、设 **$5 预算**、发放仅限该 org 的 API key，然后放手让 Claude Code 改 Dockerfile、部署、测量启动时长。

## 何时值得设计一个 agentic loop

信号：**有清晰成功判据 + 解法需要（可能略乏味的）试错**。一旦你想"呃，这得试很多变体"——就是强信号。

| 场景 | 循环形态 |
|------|---------|
| Debugging | 能跑测试的 agent 找根因，无需额外设置 |
| 性能优化 | 隔离环境里 benchmark SQL + 反复加减索引测量 |
| 依赖升级 | 测试套件扎实 → 全量升级 + 处理 breaking changes（release notes 放在它找得到的地方） |
| 容器瘦身 | 换基础镜像、迭代 Dockerfile，测试保持通过 |

**贯穿一切的公共主题是自动化测试**：干净通过的测试套件是 coding agent 价值的放大器（呼应 [[reward-hacking-defense]] 的 oracle 前提与 [[pocock-failure-modes]] 的"反馈速度是速度上限"）。没有测试套件？LLM 正好擅长帮你快速搭一个。

## 概念史定位

Claude Code 2025-02 发布，本文 2025-09 命名这门技能——"I'm hoping that giving it a clear name can help us have productive conversations about it."（[[ralph-loop]] 2025-07 已在实践同一件事；2026-06 Cherny/Steipete 引爆后，[[loop-engineering]] 成为通行名。）作者同系列后续：*Embracing the parallel coding agent lifestyle*、*Vibe engineering*（未入库）。

## 关联主题

- [[loop-engineering]] — 本文是概念谱系的命名节点：Willison 2025-09 → 热潮 2026-06
- [[ralph-loop]] — 同期实践派：Willison 给出问题选型与安全框架，Huntley 给出运行时机制
- [[stateless-loop-mechanics]] — YOLO 沙箱三对策对应其 Step 5 隔离；预算凭证对应刹车
- [[agent-security]] — 三大风险即其威胁模型的循环特化；出站白名单防外泄
- [[reward-hacking-defense]] — "清晰成功判据"即外部 oracle 的适用前提
- [[tool-design]] — 反方观点：循环内 shell 命令 + AGENTS.md 示例优于 MCP 工具堆砌
- [[claude-code-worktree]] — 并行 agent 生活方式的物理隔离面

---

## 来源

- Simon Willison: *Designing agentic loops* (2025-09-30)  
  https://simonwillison.net/2025/Sep/30/designing-agentic-loops/  
  原始抓取：`raw/designing-agentic-loops.md`
