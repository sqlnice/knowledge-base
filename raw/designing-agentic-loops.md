# Designing agentic loops

**来源：** https://simonwillison.net/2025/Sep/30/designing-agentic-loops/
**抓取日期：** 2026-07-02
**作者：** Simon Willison
**发布日期：** 2025-09-30（"Designing agentic loops"概念的命名之作，早于 2026-06 的 loop engineering 热潮九个月）

---

Coding agents like Anthropic's Claude Code and OpenAI's Codex CLI represent a genuine step change in how useful LLMs can be for producing working code. These agents can now directly exercise the code they are writing, correct errors, dig through existing implementation details, and even run experiments to find effective code solutions to problems.

**A critical new skill to develop is designing agentic loops.**

One way to think about coding agents is that they are **brute force tools for finding solutions to coding problems**. If you can reduce your problem to a clear goal and a set of tools that can iterate towards that goal, a coding agent can often brute force its way to an effective solution.

My preferred definition of an LLM agent: **something that runs tools in a loop to achieve a goal**. The art of using them well is to carefully design the tools and loop for them to use.

## The joy of YOLO mode

Agents are inherently dangerous — they can make poor decisions or fall victim to malicious prompt injection attacks. Since the most powerful coding agent tool is "run this command in the shell", a rogue agent can do anything that you could do by running a command yourself. To quote Solomon Hykes:

> An AI agent is an LLM wrecking its environment in a loop.

Coding agents counter this by defaulting to asking approval for almost every command. This is tedious, but more importantly, **it dramatically reduces their effectiveness at solving problems through brute force**. Each tool provides its own version of "YOLO mode"（全部默认放行）— dangerous, but key to getting the most productive results.

Three key risks of unattended YOLO mode:

1. Bad shell commands deleting or mangling things you care about
2. **Exfiltration attacks** where something steals files or data visible to the agent — source code or secrets in environment variables are particularly vulnerable
3. Attacks that use your machine as a proxy to attack another target

If you want to run YOLO mode anyway:

1. **Run in a secure sandbox**（限制文件、secrets、网络）— Docker / Apple container tool，对多数人是可接受的风险
2. **Use someone else's computer** — 作者最爱：GitHub Codespaces（按需容器 + 免费额度）；最坏情况是烧 Azure 的 CPU 和泄露 checkout 的代码。Code Interpreter、Codex Cloud 同理
3. **Take a risk** — 避免暴露于恶意指令源并祈祷。"Most people choose option 3."

Anthropic 官方的 Safe YOLO mode 文档：`--dangerously-skip-permissions` 应在**无互联网访问的容器**中使用。**把出站网络锁到可信主机白名单是防代码外泄的关键手段。**

## Picking the right tools for the loop

You can bring MCP into the mix, but **it's usually more productive to think in terms of shell commands instead**. Coding agents are really good at running shell commands! 

Rather than leaning on MCP, I like to create an **AGENTS.md with details of packages I think they may need to use**. For a screenshot project I dropped in:

```
To take a screenshot, run:
shot-scraper http://www.example.com/ -w 800 -o example.jpg
```

Just that one example is enough for the agent to guess how to swap out URL and filename. Good LLMs already know how to use a bewildering array of existing tools — "use playwright python" or "use ffmpeg" works, and since they're running in a loop **they can usually recover from mistakes and figure out the right incantations without extra guidance**.

## Issuing tightly scoped credentials

Ideally no credentials at all. When needed, two recommendations:

1. **Provide credentials to test or staging environments** where damage is contained
2. **If a credential can spend money, set a tight budget limit**

案例：调查 Fly.io scale-to-zero 应用的冷启动。给 Claude Code 直接编辑 Dockerfile、部署、测量启动时长的能力——创建专用 organization、设 $5 预算、发放仅限该 org 的 API key，放手让它跑。"This was the project where I first realized that designing an agentic loop was an important skill to develop."

## When to design an agentic loop

Not every problem responds well. Look for **problems with clear success criteria where finding a good solution is likely to involve (potentially slightly tedious) trial and error**. Any time you find yourself thinking "ugh, I'm going to have to try a lot of variations here" is a strong signal.

Examples:

- **Debugging**: 失败的测试找根因——能跑测试的 agent 无需额外设置
- **Performance optimization**: SQL 查询慢，加索引有用吗？让 agent 在隔离开发环境里 benchmark + 加减索引测量
- **Upgrading dependencies**: 测试套件扎实的话，agentic loop 可以全部升级并处理 breaking changes（把 release notes 放在它能找到的地方）
- **Optimizing container sizes**: 让 agent 换基础镜像、迭代 Dockerfile 缩体积，同时保持测试通过

A common theme in all of these is **automated tests**. The value you can get from coding agents is massively amplified by a good, cleanly passing test suite. Thankfully LLMs are great for accelerating the process of putting one together.

## This is still a very fresh area

Designing agentic loops is a very new skill — Claude Code was first released in just February 2025! I'm hoping that giving it a clear name can help us have productive conversations about it.

（本文属于 Simon Willison 系列，后续相关篇目：Embracing the parallel coding agent lifestyle、Vibe engineering）
