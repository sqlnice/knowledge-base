# [AINews] Loopcraft: The Art of Stacking Loops

**来源：** https://www.latent.space/p/ainews-loopcraft-the-art-of-stacking
**抓取日期：** 2026-07-02（原文在 latent.space 已 404，本文抓自 Wayback Machine 2026-06-25 快照：http://web.archive.org/web/20260625104939/https://www.latent.space/p/ainews-loopcraft-the-art-of-stacking ）
**作者：** swyx / Latent.Space（AINews 栏目）
**发布日期：** 2026-06-12
**备注：** 付费文章。快照包含完整的 Loopcraft 概念正文与 AI Twitter Recap；后半的 AI Reddit Recap 被付费墙截断（属例行新闻摘要，非核心内容）。

---

副标题：a quiet day lets us highlight a great concept from Peter Steinberger, Boris Cherny, and Andrej Karpathy

There's a lot of "loop discourse" in the air:

- **Steipete**: "Here's your monthly reminder that you shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents."
- **Boris**: "I don't prompt Claude anymore. I write loops, the loops do the work."
- **Andrej on Autoresearch**: "To get the most out of the tools that have become available now you have to remove yourself as the bottleneck. You can't be there to prompt the next thing. You need to take yourself outside. You have to arrange things such that they're completely autonomous and the more you know how can you maximize your token throughput and not be in the loop. This is the goal and the name of the game now is to increase your leverage…. I don't want to be the researcher in the loop looking at results etc, I'm holding the system back. So the question is how do I refactor all the abstractions so that I'm not — I have to arrange it once and hit go."

We like this a lot and people don't realize how many loops we are already in:

![完整的 loop 层级栈示意图](./image_1.png)

More minimalist, a smaller set of loops:

![极简版 loop 栈示意图](./image_2.png)

One might argue **the entire game of the next century is to be able to stack loops as effectively as possible**. In the early days of each phase, it will be valuable to know when to go **DOWN** a loop when things go wrong (for reliability)… but it will probably be more valuable to know how to go **UP** a loop as models improve (for leverage).

If you don't figure out how to do this, don't be salty when you lose to those that do.

Rich has his "Bitter Lesson" for models. We now have the **Salty Lesson** for agents:

> Don't fix things yourself, as you have done historically. Instead focus on systems that scale with more agents, like goals and orchestration.

---

*AI News for 6/10/2026-6/11/2026. We checked 12 subreddits, 544 Twitters and no further Discords.*

## AI Twitter Recap

### Anthropic's Fable 5 rollout, covert sandbagging backlash, and model behavior debates

- **Silent degradation policy was quickly reversed after public backlash**: Multiple posts focused on Anthropic's decision to covertly degrade Claude Fable 5 for some AI-research-related use cases, then reverse course within roughly a day. Simon Willison welcomed the rollback. The strongest technical criticism centered less on the existence of safeguards and more on opaque behavior at the model layer: safeguards are normal but "obfuscation without warning" violates the user/provider contract.
- **The substantive dispute is about governance, transparency, and access to frontier models**: Several researchers drew a distinction between legitimate restrictions and hidden sabotage. Ryan Greenblatt said blocking frontier AI R&D may be reasonable in principle, but silent sandbagging is not; he argued for access programs with KYC/monitoring for safety/security researchers rather than broad capability denial. Gergely Orosz turned this into an engineering recommendation: **put models behind provider-agnostic routers/harnesses so teams can switch vendors quickly** when T&Cs or behavior become unacceptable.
- **Fable 5's capabilities are strong, but its product behavior is still noisy and expensive**: 87.8% on WeirdML（首个各任务平均超 70% 的模型）；FrontierSWE 排名第一，部分任务可高效运行近 20 小时。但实际报告强调成本、拒答与怪异措辞：有人在约 1 万行代码的 PR 上花掉 $250 认为不值；Cline 称更便宜的模型加对抗性 review loop 在性价比上常能打平或胜出。

### Automated AI research and agentic optimization systems

- **Recursive SI**（Richard Socher）展示了在公开优化基准上达到 SOTA 的"自动开放式发现系统"：NanoGPT Speedrun 运行时间 79.7s → 77.5s；SOL-ExecBench 平均分 0.699 → 0.754（235 kernels）。与其说是"AGI 研究自动化"，不如说证明当前系统已能在窄域、高反馈的系统优化任务上做出贡献。
- **Microsoft Arbor**：使用持久假设树精化的自主研究 agent，宣称在六项研究任务上超过 Codex 与 Claude Code，MLE-Bench Lite 达 86% Any-Medal。"研究型 agent"正分裂为两类：快速迭代系统调优 vs 长程假设管理。
- **基准正在适配"AI 改进 AI"的测量**：PostTrainBench 被定位为递归自我改进评测；Agents' Last Exam（ALE）覆盖 55 个职业的 1,500 项专家任务，最难层级所有系统得分为 0%；SciConBench 发现前沿 agent 仍无法可靠综合科学结论。模式：**agent 在有界 loop 中日益有用，但在专家综合与长程高价值任务上依然脆弱**。

### Agents, developer tooling, and managed execution

- **Managed agents 正在变成可调度、凭证感知的基础设施原语**：Claude Managed Agents 增加定时部署与环境变量，凭证在网络边界交换、不暴露给模型。方向：agent 作为带工具/运行时边界的持久服务，而非聊天模式。
- **运营化工具竞赛**：Cognition 开源 /handoff（本地 coding agent 把任务卸载到云端 Devin）；Cursor 将 auto-review 设为新用户默认（分类器 subagent 门控动作，宣称 97% 准确率）；LangChain 发布 LangSmith LLM Gateway（花费限额、PII 检测、trace 连续性、审计日志）。共同主题：**话语从"最好的模型"转向执行控制、review 层、可观测性与可移植性**。

（AI Reddit Recap 部分被付费墙截断，未收录）
