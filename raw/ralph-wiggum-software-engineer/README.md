# Ralph Wiggum as a "software engineer"

**来源：** https://ghuntley.com/ralph/
**抓取日期：** 2026-07-02
**作者：** Geoffrey Huntley
**发布日期：** 2025-07-14

---

> "How Ralph Wiggum went from 'The Simpsons' to the biggest name in AI right now" — Venture Beat

Here's a cool little field report from a Y Combinator hackathon event where they put Ralph Wiggum to the test: "We Put a Coding Agent in a While Loop and It Shipped 6 Repos Overnight"（https://github.com/repomirrorhq/repomirror/blob/main/repomirror.md ）

If you've seen my socials lately, you might have seen me talking about Ralph and wondering what Ralph is. **Ralph is a technique. In its purest form, Ralph is a Bash loop.**

```bash
while :; do cat PROMPT.md | claude-code ; done
```

Ralph can replace the majority of outsourcing at most companies for greenfield projects. It has defects, but these are identifiable and resolvable through various styles of prompts.

That's the beauty of Ralph — **the technique is deterministically bad in an undeterministic world.**

Ralph can be done with any tool that does not cap tool calls and usage.

Ralph is currently building a brand new programming language (CURSED). What's kind of wild to me is that Ralph has been able to build this language and is also able to program in this language without that language being in the LLM's training data set.

Building software with Ralph requires a great deal of faith and a belief in **eventual consistency**. Ralph will test you. Every time Ralph has taken a wrong direction in making CURSED, I haven't blamed the tools; instead, I've looked inside. Each time Ralph does something bad, **Ralph gets tuned — like a guitar**.

![](./image_1.png)

It begins with no playground, and Ralph is given instructions to construct one. Ralph is very good at making playgrounds, but he comes home bruised because he fell off the slide, so one then tunes Ralph by adding a sign next to the slide saying "SLIDE DOWN, DON'T JUMP, LOOK AROUND," and Ralph is more likely to look and see the sign. Eventually all Ralph thinks about is the signs so that's when you get a new Ralph that doesn't feel defective like Ralph, at all.

## what's in the prompt.md? can I have it?

There seems to be an obsession in the programming community with the perfect prompt. **There is no such thing as a perfect prompt.** Whilst it might be tempting to take the prompt from CURSED, it won't make sense unless you know how to wield it. You probably won't get the same outcomes by taking the prompt verbatim, because it has evolved through continual tuning based on observation of LLM behaviour. When CURSED is being built, I'm sitting there watching the stream, looking for patterns of bad behaviour — opportunities to tune Ralph.

## first some fundamentals

While I was in SFO, everyone seemed to be trying to crack on multi-agent, agent-to-agent communication and multiplexing. At this stage, it's not needed. Consider microservices and all the complexities that come with them. Now, consider what microservices would look like if the microservices (agents) themselves are non-deterministic — a red hot mess.

What's the opposite of microservices? A monolithic application. **Ralph is monolithic. Ralph works autonomously in a single repository as a single process that performs one task per loop.**

## the ralph wiggum technique as a diagram

![The Ralph Process 流程图](./image_2.png)

To get good outcomes with Ralph, you need to ask Ralph to do **one thing per loop**. Only one thing. Now, this might seem wild, but you also need to **trust Ralph to decide what's the most important thing to implement**. This is full hands-off vibe coding that will test the bounds of what you consider "responsible engineering". LLMs are surprisingly good at reasoning about what is important to implement and what the next steps are.

> Your task is to implement missing stdlib (see @specs/stdlib/*) and compiler functionality and produce a compiled application in the cursed language via LLVM for that functionality using parallel subagents. Follow the @fix_plan.md and choose the most important thing.

The other key thing: **deterministically allocate the stack the same way every loop.** The items that you want to allocate to the stack every loop are your plan ("@fix_plan.md") and your specifications.

Specs are formed through a conversation with the agent at the beginning phase of a project. Instead of asking the agent to implement the project, have a long conversation with the LLM about your requirements. Once your agent has a decent understanding of the task to be done, it's at that point that you issue a prompt to write the specifications out, **one per file**, in the specifications folder.

## one item per loop

One item per loop. I need to repeat myself here — one item per loop. You may relax this restriction as the project progresses, but if it starts going off the rails, then you need to narrow it down to just one item.

The name of the game is that you only have approximately **170k of context window** to work with. So it's essential to use as little of it as possible. The more you use the context window, the worse the outcomes you'll get. Yes, this is wasteful because you're effectively burning the allocation of the specifications every loop and not reusing the allocation.

## extend the context window

![](./image_3.png)

The way that agentic loops work is by executing a tool and then evaluating the result of that tool. The evaluation results in an allocation being added to your context window.

Ralph requires a mindset of **not allocating to the primary context window**. Instead, spawn subagents. **Your primary context window should operate as a scheduler**, scheduling other subagents to perform expensive allocation-type work, such as summarising whether your test suite worked.

> You may use up to parallel subagents for all operations but only 1 subagent for build/tests of rust.

Another thing to realise is that you can control the amount of parallelism for subagents. If you were to fan out to a couple of hundred subagents and then tell those subagents to run the build and test of an application, what you'll get is bad form **back pressure**. Thus: only a single subagent for validation, but as many subagents as he likes for searching the file system and writing files.

## don't assume it's not implemented

The way that all these coding agents work is via ripgrep, and **code-based search can be non-deterministic**. A common failure scenario for Ralph is when the LLM runs ripgrep and comes to the incorrect conclusion that the code has not been implemented. Easily resolved by erecting a sign:

> Before making changes search codebase (don't assume an item is not implemented) using parallel subagents. Think hard.

If you wake up to find that Ralph is doing multiple implementations, then you need to tune this step. **This nondeterminism is the Achilles' heel of Ralph.**

## phase one: generate

![](./image_4.png)

Generating code is now cheap, and the code that Ralph generates is within your complete control through your technical standard library and your specifications.

- 如果 Ralph 生成错误的代码或用错技术模式 → 更新你的 standard library 引导它
- 如果 Ralph 完全在构建错误的东西 → 你的 specifications 可能有错。教训：CURSED 的 lexer 规范里同一关键字被定义了两次（两个相反场景），浪费大量时间。"Ralph was doing stupid shit, and I guess it's easy to blame the tools instead of the operator."

## phase two: backpressure

![](./image_5.png)

This is where you need to have your engineering hat on. As code generation is easy now, **what is hard is ensuring that Ralph has generated the right thing**. Specific programming languages have inbuilt back pressure through their type system.

Now you might be thinking, "Rust! It's got the best type system." However, Rust compilation speed is slow. **It's the speed of the wheel turning that matters, balanced against the axis of correctness.** Which language to use requires experimentation.

Anything can be wired in as back pressure to reject invalid code generation: security scanners, static analysers, anything. But the key collective sum is that **the wheel has got to turn fast**.

> After implementing functionality or resolving problems, run the tests for that unit of code that was improved.

If you're using a dynamically typed language, wire in a static analyser/type checker (dialyzer, pyrefly) — if you do not, you will run into a bonfire of outcomes.

## capture the importance of tests in the moment

Because each loop has a new context window, it's crucial **in that moment** to ask Ralph to write out the meaning and the importance of the test:

> Important: When authoring documentation (ie. rust doc or cursed stdlib documentation) capture the why tests and the backing implementation is important.

To me, it's like **leaving little notes for future iterations by the LLM**, explaining why a test exists and its importance, because future loops will not have the reasoning in their context window. I've found that it helps the LLMs decide if a test is no longer relevant or important, and it affects the decision-making whether to delete, modify or resolve a test failure.

（原文附 Elixir 测试模块示例：每个测试带 @moduledoc/@doc 说明测试目的与重要性）

## no cheating

Claude has the inherent bias to do minimal and placeholder implementations. So I've brought in a variation of this prompt:

> If functionality is missing then it's your job to add it as per the application specifications. Think hard.
> If tests unrelated to your work fail then it's your job to resolve these tests as part of the increment of change.
> DO NOT IMPLEMENT PLACEHOLDER OR SIMPLE IMPLEMENTATIONS. WE WANT FULL IMPLEMENTATIONS. DO IT OR I WILL YELL AT YOU

Do not be dismayed if, in the early days, Ralph ignores this sign. **The models have been trained to chase their reward function, and the reward function is compiling code.** You can always run more Ralphs to identify placeholders and minimal implementations and transform that into a to-do list for future Ralph loops.

## the todo list

![](./image_6.png)

（原文给出完整的 plan 生成 prompt：study specs/* 与 fix_plan.md → 用最多 500 个 subagent 对照规范研究 src/ 与 examples/ → 生成/更新按优先级排序的 @fix_plan.md → 搜索 TODO/minimal implementations/placeholders → ULTIMATE GOAL 为自举编译器 + 完整 stdlib）

Eventually, Ralph will run out of things to do in the TODO list. Or, it goes completely off track. It's Ralph Wiggum, after all. It's at this stage where it's a matter of taste. Through building of CURSED, **I have deleted the TODO list multiple times. The TODO list is what I'm watching like a hawk. And I throw it out often.** If I throw the TODO list out — how does it know what the next step is? Simple: you run a Ralph loop with explicit instructions to generate a new TODO list, then kick Ralph back off in building mode.

## loop back is everything

You want to program in ways where **Ralph can loop himself back into the LLM for evaluation**. This is incredibly important. Always look for opportunities to loop Ralph back on itself: instructing it to add additional logging, or asking Ralph to compile the application and then looking at the LLVM IR representation.

## ralph can take himself to university

The @AGENT.md is the heart of the loop. It instructs how Ralph should compile and run the project. If Ralph discovers a learning, permit him to **self-improve**:

> When you learn something new about how to run the compiler or examples make sure you update @AGENT.md using a subagent but keep it brief.

During a loop, Ralph might determine that something needs to be fixed. It's crucial to capture that reasoning:

> For any bugs you notice, it's important to resolve them or document them in @fix_plan.md to be resolved using a subagent even if it is unrelated to the current piece of work.

## you will wake up to a broken code base

Yep, it's true, you'll wake up to a broken codebase that doesn't compile from time to time, and you'll have situations where Ralph can't fix it himself. This is where you need to put your brain on. **Is it easier to do a `git reset --hard` and kick Ralph back off again? Or do you need to come up with another series of prompts to rescue Ralph?**

> When the tests pass update the @fix_plan.md, then "git add -A" / "git commit" / "git push". As soon as there are no build or test errors create a git tag (start at 0.0.0, increment patch).

I recall when the number of compilation errors was so large that it filled Claude's context window — I took the file of compilation errors and threw it into Gemini, asking Gemini to create a plan for Ralph.

## but maintainability?

When I hear that argument, I question "by whom"? By humans? Why are humans the frame for maintainability? Aren't we in the post-AI phase where you can just run loops to resolve/adapt when needed? 😎

**Any problem created by AI can be resolved through a different series of prompts.**

Ralph has three states: **under baked, baked, or baked with unspecified latent behaviours** (which are sometimes quite nice!).

Having said all of that, **engineers are still needed**. There is no way this is possible without senior expertise guiding Ralph. Anyone claiming that engineers are no longer required and a tool can do 100% of the work without an engineer is peddling horseshit. However, the Ralph technique is surprisingly effective enough to displace a large majority of SWEs as they are currently **for Greenfield projects**.

As a final closing remark: "There's no way in heck would I use Ralph in an existing code base." This works best as a technique for bootstrapping Greenfield, with the expectation you'll get 90% done with it.

## current prompt used to build cursed（完整版）

```text
0a. study specs/* to learn about the compiler specifications
0b. The source code of the compiler is in src/
0c. study fix_plan.md.

1. Your task is to implement missing stdlib (see @specs/stdlib/*) and compiler functionality and produce
   an compiled application in the cursed language via LLVM for that functionality using parrallel subagents.
   Follow the fix_plan.md and choose the most important 10 things. Before making changes search codebase
   (don't assume not implemented) using subagents. You may use up to 500 parrallel subagents for all
   operations but only 1 subagent for build/tests of rust.

2. After implementing functionality or resolving problems, run the tests for that unit of code that was
   improved. If functionality is missing then it's your job to add it as per the application specifications.
   Think hard.

2. When you discover a parser, lexer, control flow or LLVM issue. Immediately update @fix_plan.md with your
   findings using a subagent. When the issue is resolved, update @fix_plan.md and remove the item using a subagent.

3. When the tests pass update the @fix_plan.md, then add changed code and @fix_plan.md with "git add -A" via
   bash then do a "git commit" with a message that describes the changes. After the commit do a "git push".

999. Important: When authoring documentation capture the why tests and the backing implementation is important.
9999. Important: We want single sources of truth, no migrations/adapters. If tests unrelated to your work fail
      then it's your job to resolve these tests as part of the increment of change.
999999. As soon as there are no build or test errors create a git tag (start 0.0.0, increment patch).
999999999. You may add extra logging if required to be able to debug the issues.
9999999999. ALWAYS KEEP @fix_plan.md up to date with your learnings using a subagent.
99999999999. When you learn something new about how to run the compiler or examples update @AGENT.md
             using a subagent but keep it brief.
999999999999. IMPORTANT: The standard library should be authored in cursed itself and tests authored.
              If you find rust implementation then delete it/migrate.
99999999999999. IMPORTANT when you discover a bug resolve it using subagents even if unrelated to the current
                piece of work after documenting it in @fix_plan.md
9999999999999999. When you start implementing the stdlib, start with the testing primitives so that future
                  stdlib can be tested.
99999999999999999. The tests for the stdlib should be located in the folder of the stdlib library next to the
                   source code. Document each stdlib library with a README.md.
9999999999999999999. Keep AGENT.md up to date with build info and learnings to optimise the build/test loop.
999999999999999999999. For any bugs you notice, resolve them or document them in @fix_plan.md.
99999999999999999999999. When authoring the stdlib you may author multiple libraries at once using up to
                         1000 parrallel subagents.
99999999999999999999999999. When @fix_plan.md becomes large periodically clean out completed items.
99999999999999999999999999. If you find inconsistencies in the specs/* then use the oracle and update the specs.
9999999999999999999999999999. DO NOT IMPLEMENT PLACEHOLDER OR SIMPLE IMPLEMENTATIONS. WE WANT FULL
                              IMPLEMENTATIONS. DO IT OR I WILL YELL AT YOU
9999999999999999999999999999999. SUPER IMPORTANT DO NOT IGNORE. DO NOT PLACE STATUS REPORT UPDATES INTO @AGENT.md
```

## 社交链接

- X: https://x.com/GeoffreyHuntley/status/1944614322107564194
- LinkedIn / Bsky 同步发布
