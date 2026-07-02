# Don't Build Multi-Agents

**来源：** https://cognition.com/blog/dont-build-multi-agents
**抓取日期：** 2026-07-02
**作者：** Walden Yan（Cognition / Devin 团队）
**发布日期：** 2025-06-12（"Context Engineering"一词的提出之作）

---

## Principles of Context Engineering

We'll work our way up to the following principles:

1. **Share context**
2. **Actions carry implicit decisions**

### Why think about principles?

HTML was introduced in 1993. In 2013, Facebook released React. React is not just a scaffold for writing code — it is a philosophy. In the age of LLMs and building AI Agents, it feels like we're still playing with raw HTML & CSS. No single approach to building agents has become the standard yet.

In some cases, libraries such as OpenAI's Swarm and Microsoft's AutoGen **actively push concepts which I believe to be the wrong way of building agents — namely, using multi-agent architectures**.

## A Theory of Building Long-running Agents

When agents have to actually be reliable while running for long periods of time and maintain coherent conversations, there are certain things you must do to contain the potential for **compounding errors**. At the core of reliability is Context Engineering.

### Context Engineering

In 2025, the models out there are extremely intelligent. But even the smartest human won't be able to do their job effectively without the context of what they're being asked to do. "Prompt engineering" was coined for writing your task in the ideal format for a LLM chatbot. **"Context engineering" is the next level of this. It is about doing this automatically in a dynamic system. It takes more nuance and is effectively the #1 job of engineers building AI agents.**

![常见多 agent 架构示意](./image_1.png)

Take a common type of agent: (1) breaks work into parts, (2) starts subagents for those parts, (3) combines results. This is tempting, especially for domains with parallel components. However, **it is very fragile**.

案例：Task = "build a Flappy Bird clone" → Subtask 1 "背景+管道+碰撞盒"、Subtask 2 "可上下移动的小鸟"。Subagent 1 误解任务做出了超级马里奥风格的背景；Subagent 2 的鸟既不像游戏素材、动得也不像 Flappy Bird。最终 agent 只好去合并两个误解。

Most real-world tasks have many layers of nuance. You might think copying the original task to subagents solves it — but in a real production system the conversation is multi-turn, the agent made tool calls to decide how to break down the task, and any number of details could affect interpretation.

![Principle 1 示意](./image_2.png)

> **Principle 1: Share context, and share full agent traces, not just individual messages**

This time each agent has the context of previous agents. Unfortunately, we aren't out of the woods: you might end up with a bird and background **with completely different visual styles**. Subagent 1 and 2 cannot see what the other was doing, so their work ends up inconsistent — their actions were based on **conflicting assumptions not prescribed upfront**.

![Principle 2 示意](./image_3.png)

> **Principle 2: Actions carry implicit decisions, and conflicting decisions carry bad results**

I would argue that Principles 1 & 2 are so critical, and so rarely worth violating, that **you should by default rule out any agent architectures that don't abide by them**.

### 单线程线性 agent（最简单的合规架构）

![单线程线性 agent 示意](./image_4.png)

The simplest way to follow the principles: a **single-threaded linear agent**. Context is continuous. However, you might run into issues for very large tasks where context windows start to overflow.

### 带历史压缩的进阶架构

![压缩模型架构示意](./image_5.png)

Introduce a new LLM model whose key purpose is to **compress a history of actions & conversation into key details, events, and decisions**. This is hard to get right — it takes investment into figuring out what the key information is; depending on the domain, you might even fine-tune a smaller model (something we've done at Cognition). Benefit: an agent effective at longer contexts. You will still eventually hit a limit.

## Applying the Principles

Ensure your agent's **every action is informed by the context of all relevant decisions made by other parts of the system**. Ideally every action sees everything else; where impossible, decide what complexity you take on for the reliability you aim for.

**Claude Code Subagents（2025-06 时点）**：Claude Code spawns subtasks，但从不与 subtask agent 并行工作，且 subtask agent 通常只被要求回答问题、不写代码——因为 subagent 缺乏主 agent 的上下文。好处是 subagent 的调查工作不必留在主 agent 的历史里，**换取更长的 trace**。设计者刻意选择了简单。

**Edit Apply Models**：2024 年的常见实践——大模型输出修改说明的 markdown，小模型据此重写整个文件。这些系统依然很脆弱：小模型常因说明里最轻微的歧义而做出错误编辑。如今编辑的决策与执行更多由**单个模型在单个动作中**完成。

**Multi-Agents 对话协商**：让决策者互相"讨论"解决分歧（人类遇到合并冲突就是这么做的）——但 2025 年的 agent 还不能进行这种长上下文主动协商。**Running multiple agents in collaboration only results in fragile systems: the decision-making ends up being too dispersed and context isn't able to be shared thoroughly enough.** 我个人认为跨 agent 上下文传递问题会随着单线程 agent 与人类沟通能力的提升"免费"解决；那一天到来时将解锁大得多的并行度。

## Toward a More General Theory

These observations on context engineering are just the start to what we might someday consider the standard principles of building agents. At Cognition, we build our internal tools and frameworks around these principles we repeatedly find ourselves relearning. But our theories are likely not perfect — some flexibility and humility is required.
