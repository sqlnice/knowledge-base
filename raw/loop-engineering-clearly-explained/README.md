# Loop Engineering, Clearly Explained!

**来源：** https://www.dailydoseofds.com/p/loop-engineering-clearly-explained/ （即 Akshay @akshay_pachaar 在 X 上 44 万阅读长文《Loop Engineering Clearly Explained》的博客版，Daily Dose of DS 出品）
**抓取日期：** 2026-07-02
**作者：** Avi Chawla（与 Akshay Pachaar 合著 Daily Dose of DS）
**发布日期：** 2026-06-27

---

Every agent, underneath whatever framework you're using, runs the same loop:

```python
while True:
    response = model(context)
    if response.has_tool_calls():
        context += run_tools(response.tool_calls)
    else:
        break
```

Send the context to the model → it responds with tool calls → run those tools → append results to context → send it back. It keeps going until the model replies without asking for a tool.

![agent 核心循环示意](./image_1.jpeg)

That loop is short, and it's nearly identical across LangGraph, the OpenAI Agents SDK, and Claude Code, so **nobody competes on the while statement**. This is exactly why the engineering effort moved somewhere else. **The model and the loop are the parts you don't write.** What you write is everything around it: when the loop stops, what stays in the context, which tools the model can reach, and how you check the result.

## Where the engineering actually moved

It moved outward, into the layers that wrap the model:

- **Prompt engineering** is the words you send
- **Context engineering** is everything the model sees on a turn, not just your instructions
- **Harness engineering** is the code around the model that runs tools, tracks state, and recovers from errors
- **Loop engineering** is the outer cycle that decides what the agent works on and when it's done

![四层包裹关系示意](./image_2.jpeg)

Each layer wraps the one before it, so your prompt is now one input to a much larger system. Here's how these systems break today.

## 1) Ending a turn is not finishing the job

The loop stops on exactly one condition: when the model replies without a tool call. So it ends the moment **the model decides it's finished — the model is judging its own completion**. That judgment is often wrong: a coding agent makes an edit, returns a confident summary with no further tool call, and the loop exits even though it never ran the tests, or ran them and they failed. **The turn ended, but the task wasn't done.**

Since you can't trust the model's own stop signal, you add conditions it doesn't control:

![刹车体系示意](./image_3.jpeg)

- **Max iterations** — a hard cap so a stuck agent can't run forever
- **Budget and time limits** — a ceiling on tokens, money, and wall-clock seconds
- **No-progress detection** — catches the agent repeating the same call with the same arguments
- **A real completion check** — an automated condition that proves the job is done

The completion check is super important, because **it's the only brake that replaces the model's self-assessment with an objective signal**. "Done" should mean the tests pass, not the model reporting that it's done. Claude Code's `/goal` command works this way: running the loop until a verifiable condition holds and **using a separate model to confirm it**.

## 2) Context rot and the doom loop

![context rot 螺旋示意](./image_4.png)

The longer a loop runs, the more its context fills with junk: old tool outputs, abandoned dead ends, stale reasoning. Model quality drops as that pile grows (**context rot**). The loop turns rot into a spiral: a rotted context produces a worse decision, which adds more noise, which rots the context further. The community calls this the **doom loop** — the agent gets less useful the longer it runs. LangChain added middleware specifically to detect doom loops in their harness.

You solve this by **treating context as a budget, not a bucket**:

![三种减重手段示意](./image_5.jpeg)

- **Compaction** — summarize the conversation once it gets long, continue from the summary
- **Offloading** — push large outputs to a file, keep only the slice you need
- **Sub-agents** — hand a messy subtask to a separate agent so only its clean result returns

The instinct is to keep everything in case it matters later. **The skill is knowing what to throw away.**

## 3) Tool design changes inside a loop

![工具设计示意](./image_6.jpeg)

Adding tools makes selection harder, not easier. Give the agent a hundred overlapping tools and it loses track of which one to call — a small set of focused, non-overlapping tools works better. Anthropic's rule of thumb: **if a human engineer can't say for certain which tool fits, neither can the agent.** Vercel found that cutting an agent's available tools raised its success rate.

Two more properties matter specifically because this is a loop, not a single call:

- **Writes have to be safe to repeat（幂等）** — the loop retries a failed step; a retried "create customer" that makes a second customer leaves you with duplicate records and double billing
- **Error messages have to tell the agent what to do next**, not just what went wrong — in a loop, that message becomes the input to the next turn; a vague error wastes a turn, a precise one fixes the bug

## 4) Put something in the loop that can say no

![maker/checker 分离示意](./image_7.jpeg)

The completion check is one case of a wider rule: **whatever decides if the work is good can't be the same model that produced it.** A model asked to grade its own output will usually pass it — a loop with no outside check is just an agent agreeing with itself.

So you separate the maker from the checker. One agent writes the code; a separate signal grades it — either something hard like a failing test or type error, or a second model running with different instructions. **That check is what lets you actually leave the loop alone**, because now something other than the author decides when it's right.

## What is user's job now?

Prompting steers the agent move by move. Loop engineering involves **building the system that steers it, and then stepping back**. The work becomes three artifacts:

1. **The goal**, written as a success criterion that the agent can check itself against
2. **The loop, with brakes**, so it stops for the right reasons
3. **The verifier**, so "done" is proven, not claimed

Karpathy: "Don't tell it what to do, give it success criteria and watch it go." His AutoResearch project runs exactly this — an agent that tweaks a training script, measures the result, keeps what works, and discards what doesn't, with no human editing the code between rounds. **He arranges it once and lets it run.**

## Build up to it（渐进路线）

![渐进构建清单](./image_8.png)

You don't need an overnight autonomous agent on day one:

1. Start with the basic loop and add a max-iteration cap, a timeout, and a cost ceiling **immediately**
2. Define "done" as an automated check **before you start**, not a vibe afterward
3. Protect the context: compact long runs, offload big outputs, isolate messy subtasks
4. Audit your tools: few and focused, writes safe to repeat, errors an agent can act on
5. Put a critic in the loop, and **only go fully hands-off once you trust the thing that says no**

## The takeaway

Loop engineering isn't a framework you install but rather **a shift in where you spend effort**. The model is becoming a commodity, and the loop around it is where the engineering now lives. The builders getting value this year stopped asking what to tell the agent and started asking **what system would do the work without them**.
