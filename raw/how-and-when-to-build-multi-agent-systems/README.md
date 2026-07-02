# How and when to build multi-agent systems

**来源：** https://blog.langchain.com/how-and-when-to-build-multi-agent-systems/
**抓取日期：** 2026-07-02
**作者：** Harrison Chase（LangChain CEO，"Harrison's In the Loop"专栏）
**发布日期：** 2025-06-16

---

Late last week two great blog posts were released with seemingly opposite titles: **"Don't Build Multi-Agents"**（Cognition）and **"How we built our multi-agent research system"**（Anthropic）. Despite their opposing titles, they actually have a lot in common:

1. Context engineering is crucial
2. Multi-agent systems that primarily "read" are easier than those that "write"

## Context engineering is critical

One of the hardest parts of building multi-agent (or even single-agent) applications is effectively communicating to the models the context of what they're being asked to do. The Cognition post introduces the term "context engineering"; the Anthropic post doesn't use the term but addresses the same issue at multiple points:

- **长程对话管理**：生产 agent 的对话常达数百轮，标准上下文窗口不够用。Anthropic 的模式：agent 总结已完成的工作阶段、把关键信息存入**外部记忆**再进入新任务；接近上下文上限时 spawn 上下文干净的新 subagent，通过 careful handoffs 保持连续性；从记忆中取回 research plan 而不是丢失既有工作。
- **任务描述精细度**：lead agent 把 query 分解成子任务描述给 subagent。**每个 subagent 需要：目标、输出格式、工具与来源指引、清晰的任务边界。**否则 agent 会重复工作、留空白、或找不到必要信息。

Anthropic 的教训："research the semiconductor shortage" 这类简短指令太模糊——一个 subagent 去研究 2021 年汽车芯片危机，另外两个重复调查 2025 年供应链，没有有效分工。

（LangGraph 的设计立场由此而来：low-level 编排框架、无隐藏 prompt、无强加的"认知架构"，让你完全控制传给 LLM 的内容与步骤顺序。）

## Multi-agent systems that primarily "read" are easier than those that "write"

![supervisor 架构示意](./image_1.png)

Both coding and research involve reading and writing, but they emphasize different aspects. **Read actions are inherently more parallelizable than write actions.** When you parallelize writing, you face the dual challenge of communicating context between agents AND merging their outputs coherently. As Cognition notes: "Actions carry implicit decisions, and conflicting decisions carry bad results" — **conflicting write actions typically produce far worse outcomes than conflicting read actions**.

Anthropic's Claude Research illustrates this: the multi-agent architecture primarily handles the research (**reading**) component; the actual **writing** — synthesizing findings into a coherent report — is deliberately handled by **a single main agent in one unified call**.

However, even read-heavy multi-agent systems require sophisticated context engineering（见上文半导体案例）.

## Production reliability and engineering challenges

- **Durable execution and error handling**：agent 有状态且错误会复合；长时运行中不能一出错就从头重跑（昂贵且挫败）——需要能从出错点恢复的持久化执行。
- **Agent debugging and observability**：agent 决策动态且运行间非确定，"用户报告 agent 找不到明显的信息"——是搜索词差？来源差？工具失败？**全量生产 tracing** 才能系统性诊断修复。
- **Evaluation**：从小做起（~20 个数据点就够）；LLM-as-a-judge 自动打分；**人工测试仍然必不可少**。

## Conclusion（何时该用多 agent）

Anthropic 博文中的判断标准：

- 多 agent 研究系统尤其擅长 **breadth-first queries**（同时追多个独立方向）
- **Multi-agent systems work mainly because they help spend enough tokens to solve the problem** —— 多 agent 架构本质是为超出单 agent 极限的任务扩展 token 用量
- 经济可行性：任务价值必须高到足以支付增加的性能成本
- **不适合**的领域：所有 agent 必须共享同一上下文、或 agent 间依赖很多的任务。**大多数编码任务的真并行子任务比研究少**，且 LLM agent 还不擅长实时协调与委托
- 多 agent 擅长：重并行、信息量超单窗口、需要接入大量复杂工具的高价值任务

![](./image_2.png)

There is not a "one-size-fits-all" solution — any agent framework should allow you to **slide anywhere on this spectrum**.

![](./image_3.png)
