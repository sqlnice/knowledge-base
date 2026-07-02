# Wiki Memory

**来源：** https://www.langchain.com/blog/wiki-memory （blog.langchain.com/wiki-memory 重定向至此）
**抓取日期：** 2026-07-02
**作者：** Harrison Chase（LangChain CEO，"Harrison's In the Loop"专栏）
**发布日期：** 2026-06-30

---

Memory for agents is still early, with little to no standards. "Memory" means something different to everyone. But one common pattern is emerging: **wiki memory**.

The idea is simple: **use an agent to turn raw source data into a compact, persistent, agent-readable knowledge layer.**

## Why wikis?

Raw data contains a lot of knowledge, but it is often inefficient to expose directly to an agent. Logs, notes, code, docs, experiments, Slack threads, and transcripts are too noisy and too large. So instead, we run a process over that data and transform it into a denser representation.

**This is different from basic RAG.** RAG usually retrieves raw chunks at query time. A wiki **precomputes and maintains a higher-level synthesis**, so the agent does not have to rediscover the structure every time.

This desire exists almost everywhere. A friend at a research company talked about all the knowledge in their researchers' heads — he wanted to "clone their brain" so that if they left, the knowledge still remained with the company, by looking at the experiments they ran, the notes they wrote, and the actions they took.

A wiki is one practical way to do that: **not by storing everything, but by compressing what matters into a reusable knowledge base.**

## What is a "wiki"?

A wiki is **an agent-maintained data structure that represents source knowledge in an agent-friendly way**. In practice: running an agent over source material and asking it to create a set of files that future agents can use to understand the domain faster.

The important bit is not that it literally looks like Wikipedia. The important bit is that it is **persistent, structured, inspectable, and updated over time**.

## Examples of wikis

- **DeepWiki**（Cognition）：probably the first example — AI-generated documentation for GitHub repositories，给人类和 coding agent 一张代码库的高层心智地图
- **Karpathy 的 "LLM Wiki" / "LLM knowledge base"**：同一模式的更一般形式——不限于代码，可作用于任意源文件；LLM 增量构建并维护一个持久 markdown wiki，坐在用户与原始来源之间
- **AutoWiki**（Factory）：类似 DeepWiki 的产品，分析代码库生成结构化可浏览文档并随 repo 变化保持更新
- 与 LangMem、Letta, Mem0、Zep 等记忆系统相邻：那些系统攻击更广的 agent-memory 问题，而 wiki memory 的显著特点是**使用最简单的基底：文件**

## A wiki for every domain

I would argue that **for every domain there exists a knowledge base you would be well served to create** — not just the raw data, but an intelligently compressed version of it.

Open questions and the emerging answers:

| 问题 | 正在收敛的答案 |
|------|--------------|
| What is the raw data? | anything an agent can read or access |
| What is the best format for the compressed data? | **files** |
| How do you compress that data? | **an agent** |
| How do you maintain it? | **an agent** |

Files are attractive because they are **inspectable, editable, versionable, and easy for agents to read and write**.

Wikis are not all of memory. They are best for **durable domain knowledge**, not necessarily short-term conversation state, user preferences, or high-frequency event logs. But for many domains, **wiki memory may be the simplest useful long-term memory pattern we have**.

（相关篇目：Your harness, your memory 2026-04-11；Continual learning for AI agents 2026-04-05；Agent observability needs feedback to power learning 2026-05-05——均未入库）
