---
title: "快模型需要慢开发者：超高速 AI coding 时代的工程纪律"
source: "https://www.bestblogs.dev/video/fe5bc07?entry=brief_card&from=%2Fexplore%2Fbrief"
author:
  - "[[AI Engineer]]"
published: 2026-05-23
created: 2026-05-24
description: "Sarah Chieng 认为，超高速代码模型要求开发者更慢、更有纪律地工作，实时监督、持续验证，并用持久上下文文件约束生成过程。"
tags:
  - "clippings"
---
## Fast Models Need Slow Developers — Sarah Chieng， Cerebras

Sarah Chieng 认为，超高速代码模型要求开发者更慢、更有纪律地工作，实时监督、持续验证，并用持久上下文文件约束生成过程。

[AI Engineer](https://www.bestblogs.dev/videos?sourceid=db1f86 "查看该来源的更多文章")

昨天6 个章节

[查看原文 →](https://www.youtube.com/watch?v=TeGsFFNqRLA)

![](https://www.youtube.com/watch?v=vi)

### 快模型需要慢开发者：超高速 AI coding 时代的工程纪律

### 章节导览

6 个章节

CH.1Codex Spark Announcement & Speed Paradigm Shift00:16

CH.2The Inference Stack and Disaggregated Inference02:54

CH.3Model Architecture and Stack Optimizations04:12

CH.4Model Orchestration Playbook04:55

CH.5Real-Time Collaboration and Automated Verification06:37

CH.6Context Management and Persistent Memory Systems08:30

### 📝 实时字幕

00:161

hi everyone so we'll just get right into it so over the past few years we as developers have developed a series of bad habits when it comes to developing as a result of slow AI code generation and so

00:241

we we're all familiar with it we do things like write massive prompts and try to oneshot we'll make huge commits or we'll have our 10 agents all on the screen at the same time combobulating coitating thinking and so

00:311

about a month ago we at Cerebrus and OpenAI released a new model state-of-the-art model called Codex Spark codex Spark

00:371

can generate code at 1,200 tokens per second and to put that into perspective if you look at the Sonnet family or the Opus family those can generate code at about 40 to 60 tokens per second so in this

00:461

new era as we're starting to see much faster coding models this is 20 times faster not only does it unlock new capabilities and use cases but it also requires us to rethink how we as developers interact with the

00:541

coding model and a lot of these bad habits that we had before that were generating maybe 50 tokens per second of bad code unless we fix them they're going to start generating 1,200 tokens per second of bad code

01:551

and so that is the topic of today's uh talk so to get started my name is Sarah Chang i'm the head of developer experience at Cerebrris where we are building the world's largest and fastest AI processor a large

02:021

part of my job is that I get to introduce fast inference and fast coding models to developers for the very first time and for most people it's a very exciting moment there's no thinking and waiting and starting up

02:101

that you might be really annoyed about but at the same time as I said unless we change our habits we are not going to have good code in the future and so this talk really is a practical playbook

02:161

for how we as developers can think about how we interact with the models in this new regime especially in a future where the models are generating code faster than we the human can keep up so I want to

02:231

look back at history a little bit we've had a very exciting past two years the models have gotten bigger they're getting smarter we have bigger context windows but the thing that has remained relatively constant over the past two

02:301

years is coding speeds is model speed so if we look at a lot of the popular families we have Gemini Claude GPT Sonnet over the past two years they've always been within you know 50 to 150 tokens per

02:351

second and this is Codex Spark again codec Spark is just the first of many models that we as developers can expect to be much faster than what we're previously used to and we even had to change the y-axis

02:431

because it's so much faster and so before we get into the actual playbook and tips I want to talk about why this is happening why are we suddenly seeing such faster models and it's actually a very exciting development

02:541

it's it's what many of you probably work on on a day-to-day but it's there's so many companies that are working on this problem all at the same time and as a result the entire AI inference stack is getting

03:011

optimized all at once and so breaking it down let's go through really quickly we have hardware this is a physical device that inference training all of our compute is happening on one of the biggest things that we have

03:071

to think about with hardware is the memory wall and this is exactly why hardware and memory movement takes up 50 to 80% of that latency time for inference this is where a lot of the frustration comes from and

03:131

so when we are running inference we have to constantly move our weights and KV cache values between memory and our actual chip on the NVIDIA GPU this is the most traditional type of hardware all of this memory is

03:211

stored off chip on offchip HBM and we're now have a memory bandwidth bottleneck what a lot of newer companies are doing are thinking about companies like Cerebrus or Gro they're thinking about how do we move this memory to

03:271

be as close to the chip as possible and so here's an example of the cerebrus wafer where all of the chip is um all the memory is distributed across the chip in SRAMM so every core has direct access

03:341

to the values it needs even more exciting we have disagregated inference and this is an in um disagregated inference really has become commercialized in the last few months this is why Nvidia bought Grock for $20 billion a few

03:391

months ago and this is also why Cerebrus and AWS are now partnering to serve the wafer and AWS trainium together so in traditional inference there's two steps there's prefill and there's decode traditionally both of these steps have always

03:441

been run on the same piece of hardware prefill is where we're taking every token that the user inputs and processing it embedding it and adding it to our KV cache this is a sequent this is a step that

03:531

can happen in parallel and so it's computebound decode on the other hand is where we're actually generating the output token by token and this is sequential and is as we mentioned memory bound again it goes to the same

03:581

problems that we mentioned before and so what we're doing and seeing now commercially is that we're splitting up these two steps so that prefill is done on one type of hardware that is compute optimized and decode is done

04:121

on another piece of hardware that is memory optimized going up the stack there's the diagram going up the stack we look at model architecture there's so many ways that we are training our models and shaping our models to

04:191

cater to our hardware we have specific layer dimensions and memory and model size that we're always thinking about a great example is a very standard model architecture mixture of experts here instead of activating the entire model all at

04:261

once for every single token we're only activating a subset of experts for every time and what this does is it allows us to have the intelligence of a much small larger model for the compute cost of a much

04:311

smaller model and again we're always thinking about memory and the size of our models and a lot of people have been building on top of this in recent years an example is reap router weighted expert activation pruning i

04:371

had to read that one um and here we're looking at the specific use case we're seeing which experts aren't being activated all at all and we're pruning them all together we're getting rid of them again we're always thinking

04:431

about model size and then at the very top layer of the stack we have inference optimizations and this is where many of you might be working in and a lot of companies that you're probably familiar are also working

04:481

at these are companies like together base 10 modal who's also here fireworks and one of the biggest things that we're thinking about at this level is KV cache reuse and so by storing and reusing previously computed token representations

04:551

we don't have to recalculate attention over the sequence at every step and now I want to get to the very top and most exciting part the developer this is the current state of what the internet looks like or

05:061

what Twitter LinkedIn looks like we have someone running six cloud code terminals at once a 500 plus agent coding swarm um someone running eight agents across five screens and I get how tempting doing something like this can be

05:131

i feel like if you're on Twitter at all these days unless you are doing something like that the internet is basically convincing you that you are living in the stone age and that you need to catch up but

05:201

the reality what is the reality of what is happening in all these setups is that we're generating massive amounts of code that nobody is verifying and in the new future with much faster inference this becomes increasingly dangerous and

05:271

so especially with fast inference we're now going to be generating technical debt at a level that we've never seen before and we're not going to know what to do with it and so I'm going to pivot now to

05:391

spend the rest of the talk on the practical playbook and tips and workflows and how we can reimagine how we as a developer should operate in this new regime of faster inference and as I mentioned Codex Spark operates

05:441

at 1,200 tokens per second but it really is just the first model in what we should as developers expect and prepare for to be a new regime of faster models across the board and so starting with the first

05:501

one the first category is just choosing the right models and how do we orchestrate our agents so that we're leveraging different model strengths i think historically we always think about intelligence there's no is no secret that we as

05:571

developers are not particularly loyal and that we will switch to whatever model whatever family is most intelligent at a given time and maybe we also think about cost unless our company pays for whatever we want and so here

06:061

now the inference speed is a 20x difference now we also have another vertical to think about speed and so a good mental model is to use a larger model like GBT 5.4 for 5.3 for your planning or your

06:131

long horizon workflows and then using a faster model like Codex Spark as your actual executor and so here's an example you might ask your 5 GBT 5.4 to generate your plan you would generate a um you would spawn

06:191

all of your sub agents with codecs spark and have it actually operate uh have it actually execute on all of those steps um one by one another really helpful trick is to actually make skills out of successful sessions

06:261

and capture trajectories that are working really well a thing that you can do here is use a model like GPT 5.4 to actually have it do the initial harder larger task capture that as a skill and therefore making

06:321

it a verifiable repeatable workflow and then having a small um faster agent like codec spark just do it again and again in the background the next category I think is even more exciting because this is a category of

06:371

things that just were not possible and were not practical these are things we wouldn't do because we're tired of the cogitating justiculating

06:411

germinating that you might be really annoyed about and so here I really want us to think about this and internalize this but at 1200 tokens per second a model like codec spark makes validation basically free there is no excuse and

06:511

no reason why you should not be doing things like this test suites linting pre-commit hooks diff reviews browserbased QA automations there's all these things that you can add to every step of your workflow because it is instant it's

06:541

not slowing you down and it's not you do this all of this at the very end or right before you're about to push your code another tip that I really like is exploring cherrypicking so let's say that I

07:011

want to code a navbar and I want it to be midnight blue i want four different icons i give it to the model and the result's fine instead what I can do with Codeex Spark or much faster model

07:071

is I can have it tell it to generate 15 versions in the same time that it would have taken the a previous model to generate one version and I can cherrypick the version that I like the best even

07:121

better I can generate five sub aents that are each generating 15 versions and now I have 75 versions and I pick the one that's best and this is great for things where we really value quantity or variety so

07:171

things like research direction different types of architecture d um directions or even just graphic design and the reason why I really like this one is because it almost allows us to artificially induce taste into our model output so

07:231

traditionally it's no secret it's very easy to sniff out any UI or text that a model writes the models themselves do not have taste and the ways that we've kind of brute force worked around this is that we

07:251

either create an example ourselves or we find examples for the model which is timeconuming or we give the prompt so much detail that we might as well have completed the task ourselves this is a great way of saving

07:311

our time and also getting much better results the next tip is kind of more more so a a mental model where now that the models are so fast it should not be you spawn a session you go get

07:371

a hamburger you scroll Twitter and then you come back now you can actually sit down and it's a real time collaboration that you're able to have with this model you should view it much more as a pure programmer

07:431

and this is the only way that you are going to avoid having bad codeso you can sit down and ask questions like h having it collect all the context across your repo and actually asking it how does

07:471

it work being the one in the front seat making decisions and implementations the AI should always be helping you make decisions not the other way around the next one I hate this slide because it's everyone's trigger word and

07:541

overused word but h how do we avoid slob so as I was mentioning before it really shouldn't be you know you spawn 10 agents you never verify the code you don't know what's happening under the scene someone asks

07:561

you to explain you have to read the code for the first time now you can actually have two to three sessions and actually sit down next to your code and I know this is something we're not really used

08:021

to but sit down with it and actually steer it understand what's happening because again we are now experiencing real-time collaboration as we code with this agent you can be super specific you can think do things like ban the

08:051

model from deleting files give it a max diff size the model have the model only read and write and even give it steering directions things like only change this don't touch types yet wait that implementation wasn't quite right let's redo that the graph on the left is a is a helpful mental model as an example of how

08:121

the developer the AI agent and the codebase can all work together and what that should look like this next step refactoring is very similar to what I was talking about with valid with verification just like with verification something

08:151

like constantly refactoring and cleaning up your code automatically is basically free at 1,200 tokens per second so you can do things instead of doing it at the very end right before you're about to commit your code you can

08:221

just re you can just bake this into your automatic workflow so that after every single task on that checklist is complete you're just asking the model to automatically you know delete unused imports clean up unnecessary lines of code make it so that all of my functions are structured the same way the last category that I want to

08:301

talk about and I'm sure that so many of you guys have already heard these two words a countless amount of time over the past few days and across so many talks is context management but the reason I'm going

08:321

to talk to you about it again is because let's say that historically it took you 10 minutes to fill up your context before you saw you know the god-feared word compaction now if you take 10 minutes divide it

08:381

by 20 you are now getting compaction in 30 seconds and so context management especially with fast inference is more important to think about than ever and you can't get away with sloppy practices anymore and so all of these

08:441

these really are just good practices no matter what coding model you are using or what speeds but a general very high level framework is just always always break up large tasks into smaller bounded goals and this graph on

08:471

the right is a good mental model for how how full your context is will then affect your behavior the model behavior so you always want to avoid the 80 to 100% because you're going to get compaction and right now we all know some things might get lost and so a good way that you can think about how

08:511

do I externalize this memory so that I can have these small bounded goals like what does that look like so an example of how you can do this and set up an external memory system that is persistent every

08:561

time you set up a new session is with this four file system we have agents MD which is where we're actually defining all our agents our sub agents we have plan MD which is what we're creating at the

09:021

very beginning and this is where we're just generating the entire plan and step by step ch stepby-step checklist that we're going to go through we have progress MD which is where we're keeping track of what's do we need

09:041

to do and what has been done before so every time you spawn a new agent or session is no context it comes in it looks at progress MD it sees what's been done before and it's like okay here's

09:111

where I pick up here's where the next task needs to be done and then the last is verify MD and this is what we're using at every single step to just make sure everything looks good it's clean code

09:161

and we can move on to the next step and so an example of this is again leveraging different models using a GPT 5.3 or 5.4 codeex having it create your plan and then having your GPT 5.3 codec spark

09:211

actually execute the checklist one by one much faster than before and as a final slide I want to do these um a few helpful commands for how you can get the best out of codecs things like permissions experimental skills review and rename but the biggest thing that I really want to emphasize here is that honestly it's not

09:291

really about just having faster coding models what it really means is that the developer experience is actually going to become so much better and when it's becoming so much better there's so much more we can do and there's

09:351

so many ways that we can now avoid creating bad clo bad code in a way that isn't miserable or us staring at a screen for 30 minutes so thank you guys so much for welcoming today me today my name is Sarah Chang um I'm visiting from SF it's an honor to be here in London um if you have any questions or need any credits my handle is milks and matcha across every platform thank you guys

点击任意行跳转 · 悬停可向 AI 提问

### 内容简介

## Fast Models Need Slow Developers — Sarah Chieng, Cerebras

Over the past two years, artificial intelligence models have seen explosive growth in raw reasoning capacity, architectural parameters, and token contexts. Yet, throughout this timeline, typical production inference speeds have remained anchored between 50 and 150 tokens per second. This speed baseline has led software developers to establish a series of unoptimized operational patterns: constructing massive, over-engineered prompts to maximize single-turn outputs, orchestrating wide swarms of completely unmonitored agents, and reviewing multi-file codebase changes long after generation loops conclude.

With the release of **Codex Spark** —a model developed collaboratively by Cerebras and OpenAI capable of generating raw source code at an astonishing **1,200 tokens per second** —this latency framework has completely shifted. Moving into an ecosystem where AI updates code twenty times faster than conventional platforms forces software developers to fundamentally rewrite their development playbooks. Unless engineers adopt disciplined, structured integration habits, high-speed execution engines risk introducing extensive volumes of technical debt in seconds.

---

## Unlocking the Hardware Stack: Why Inference Velocity is Accelerating

To safely capitalize on high-throughput platforms, developers must first understand the structural optimizations across modern computing infrastructure that make these speeds possible. Accelerated processing environments require optimizing the entire inference pipeline concurrently, spanning physical hardware architecture through mid-level model construction up to top-tier algorithmic compilation.

### Overcoming the Memory Wall Boundary

In traditional deep learning hardware configurations, such as standard off-chip High Bandwidth Memory (HBM) setups, the continuous transport of network weights and Key-Value (KV) cache collections creates an acute performance ceiling. Moving records between storage arrays and internal processing logic consumes roughly 50% to 80% of total inference latency.

Modern hardware manufacturers have systematically broken through this constraint by restructuring physical wafer topography. Architectures pioneered by Cerebras and Groq move memory pools directly onto the silicon wafer surface, distributing uniform memory arrays across independent compute cores via integrated Static Random-Access Memory (SRAM). This structure grants processing units local access to matrix weights without relying on exterior system busses.

### Disaggregated Inference Engineering

Historically, modern deep learning queries follow a dual-stage execution model handled on a singular hardware module:

- **Prefill:** The model reads incoming input strings, maps their relational vector embeddings, and populates the underlying KV cache concurrently. This stage is heavily compute-bound.
- **Decode:** The model systematically constructs output records on a sequential, token-by-token trajectory. This phase is heavily memory-bound.
```
Traditional Inference Stack:
[ User Input ] ──> [ Prefill Stage (Compute-Bound) ] ──┐
                                                       ├──> Hosted on Same Silicon Wafer
[ Token Output ] <── [ Decode Stage (Memory-Bound) ] ──┘

Disaggregated Inference Stack:
[ User Input ] ──> [ Compute-Optimized Hardware (Prefill) ] 
                                 │
                                 ▼  (Isolated KV Cache Pipeline Transfer)
[ Token Output ] <── [ Memory-Optimized Hardware (Decode Core) ]
```

To scale performance, commercial networks deploy **disaggregated inference execution**. This paradigm separates processing components across hardware boundary tiers, running parallel prefill queries on compute-optimized accelerators while offloading continuous token generation streams to memory-optimized execution architectures.

### Model Construction Optimizations

At the architectural tier, models leverage focused structural styles to trim computational weight. Standard **Mixture of Experts (MoE)** methods activate small subsets of specialized network modules for given tokens, retaining the intelligence profile of a giant system at the operational costs of miniature architectures. This is further refined by techniques like Router Weighted Expert Activation Pruning (REAP), which identifies dormant network blocks during production workloads and prunes them completely to trim overall memory profiles.

---

## The Real-Time Engineering Playbook

Operating in a landscape where generation outpaces immediate human tracking requires developers to switch from disconnected, asynchronous prompt loops to deliberate, immediate co-piloting systems.

### Multi-Tier Model Orchestration

Software teams should move away from relying entirely on a single monolithic model family for comprehensive tasks. Optimal developer performance balances high-intelligence reasoning foundations against high-velocity execution engines:

1. **Strategic Planning Core:** Deploy highly capable models like GPT-5.4 to map global product requirements, architecture specs, and complex tracking files.
2. **Agile Execution Core:** Route granular sub-agent loops, localized feature scripts, and implementation requirements directly to rapid executors like Codex Spark.
3. **Trajectory Capture Integration:** Save successful high-intelligence reasoning patterns into dedicated tool repositories. This turns complex, multi-turn code generations into repeatable programmatic skills that fast networks can invoke instantly in the background.

### Cost-Free Local Testing and Structural Cherry-Picking

When code generation runs at 1,200 tokens per second, the time tax associated with engineering validation loops is completely mitigated. Continuous unit testing, syntax linting, pre-commit structural validation, and browser-driven QA frameworks can run instantly at every step of development without breaking a programmer's flow.

```
Traditional Generation Flow:
[ Prompt ] ──> [ Wait for Slow Output ] ──> [ Single Result Produced ] ──> [ Deploy Code Directly ]

Accelerated Cherry-Picking Flow:
               ┌──> [ Engine Variant 01 ] ──┐
               ├──> [ Engine Variant 02 ] ──┼──> [ Quick Developer Selection ]
[ Prompt ] ───┼──> [ Engine Variant 03 ] ──┤                   │
               │            ...             │                   ▼
               └──> [ Engine Variant 75 ] ──┘       [ Continuous Automated Tests ]
```

This velocity unlocks advanced exploration methods like **automated cherry-picking**. Rather than generating a single code block, developers can command rapid engines to draft dozens of unique code implementations simultaneously. By spawning concurrent sub-agents to generate up to 75 distinct iterations of a user interface component or mathematical function, developers can pick the most polished design pattern. This technique effectively infuses human taste into the code structure without manually writing exhaustive CSS styles or explicit functional parameters.

---

## Guardrails and Persistent Memory Architectures

Leaving high-speed coding tools entirely unmanaged can lead to unverified structural changes. Developers must maintain full control over code generation by implementing explicit system limits, restricting unauthorized deletion permissions, and establishing maximum allowable line diff sizes for code branches.

### Managing Context Compaction Limits

Because fast inference processes tokens twenty times quicker than prior generation paradigms, context limits fill up dramatically faster. A comprehensive token payload that previously required ten minutes to construct can hit context limits and trigger memory compaction routines in just 30 seconds. To counter data loss during context compaction, engineers must divide massive code requests into narrow, isolated targets.

### The Four-File State Tracking Framework

To maintain structured state historical tracking across brief, isolated code generation runs without experiencing data dropouts, engineers can implement a persistent four-file local markdown architecture:

| Tracked Control File | Core System Scope & Functional Objective | |:--- |:--- | | `agents.md` | Maps systemic sub-agent roles, behavioral boundaries, and active validation rules. | | `plan.md` | Establishes the macro technical specifications, architectural dependencies, and multi-step feature roadmap. | | `progress.md` | Records completed development tasks alongside active code status, allowing fresh stateless nodes to instantly pick up the exact context of previous sessions. | | `verify.md` | Runs automated assertion validations, dependency checks, and formatting verification rules after each checklist item. |

By formalizing these structural safeguards, software engineers ensure that rapid AI acceleration serves to enhance overall code quality rather than generating technical debt. This paradigm shift fundamentally optimizes the developer experience, moving software engineering into a highly collaborative, real-time partnership with artificial intelligence.

让每天的阅读，从真正适合你的内容开始

基于你关注的来源生成专属早报，越读越懂你

[免费体验](https://www.bestblogs.dev/signup?redirect=%2Fvideo%2Ffe5bc07)