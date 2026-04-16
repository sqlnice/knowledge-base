---
title: "Components of A Coding Agent"
source: "https://magazine.sebastianraschka.com/p/components-of-a-coding-agent"
author:
  - "[[Sebastian Raschka]]"
  - "[[PhD]]"
published: 2026-04-04
created: 2026-04-09
description: "How coding agents use tools, memory, and repo context to make LLMs work better in practice"
tags:
  - "clippings"
---
### 编码代理如何利用工具、内存和存储库上下文来使 LLM 在实践中更好地工作

本文旨在介绍编码代理和代理框架的整体设计：它们是什么，如何工作，以及各个组件在实践中如何协同工作。我的《 *从零开始构建大型语言模型》* 和 *《从零开始构建大型推理模型》* 两本书的读者经常询问有关代理的问题，因此我认为撰写一篇参考资料会很有帮助。

更广泛地说，智能体之所以成为一个重要的研究课题，是因为近年来实用逻辑学习模型（LLM）系统取得的诸多进展不仅在于模型本身的改进，更在于模型的使用方式。在许多实际应用中，诸如工具使用、上下文管理和记忆等外部系统与模型本身同样重要。这也解释了为什么像 Claude Code 或 Codex 这样的系统会比在普通聊天界面中使用的相同模型强大得多。

在本文中，我列出了编码代理的六个主要组成部分。

## Claude Code、Codex CLI 和其他编码代理

您可能熟悉 Claude Code 或 Codex CLI，但为了便于理解，它们本质上是代理编码工具，将 LLM 封装在应用程序层（即所谓的代理框架）中，以便更方便、更高效地执行编码任务。

![](https://substackcdn.com/image/fetch/$s_!zcE_!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc90147bc-4574-4b52-914f-8bda96620063_3467x2270.png)

图 1：Claude Code CLI、Codex CLI 和我的迷你编码代理.

编码代理是为软件工作而设计的，其中值得注意的部分不仅是模型选择，还有周围的系统，包括存储库上下文、工具设计、提示缓存稳定性、内存和长时间会话连续性。

这种区别很重要，因为当我们讨论逻辑逻辑模型（LLM）的编码能力时，人们常常将模型、推理行为和智能体产品混为一谈。但在深入探讨智能体编码的具体细节之前，让我先简要地解释一下逻辑逻辑模型、推理模型和智能体这几个更广泛的概念之间的区别。

## 论 LLM、推理模型和智能体之间的关系

LLM 是核心的下一个标记模型。推理模型仍然是 LLM，但通常经过训练和/或引导，使其在推理过程中花费更多时间进行中间推理、验证或搜索候选答案。

代理是位于模型顶层的一个层，可以理解为围绕模型的控制回路。通常，给定一个目标，代理层（或框架）会决定接下来要检查什么、调用哪些工具、如何更新自身状态以及何时停止等等。

粗略地说，我们可以这样理解它们之间的关系：LLM 是引擎，推理模型是增强版的引擎（功能更强大，但使用成本更高），而代理框架则辅助我们运行模型。这个比喻并不完全准确，因为我们也可以将传统的 LLM 和推理 LLM 作为独立模型使用（例如在聊天界面或 Python 会话中），但我希望它能传达出主要观点。

![](https://substackcdn.com/image/fetch/$s_!if1o!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F09a4d839-d572-4eab-a2ee-47f644a746e5_3501x885.png)

图 2：传统 LLM、推理 LLM（或推理模型）以及封装在代理框架中的 LLM 之间的关系。

换句话说，代理是反复调用环境中模型的系统。

简而言之，我们可以这样总结：

- *LLM：* 原始模型
- *推理模型* ：一种经过优化的逻辑推理模型，能够输出中间推理轨迹并进行自我验证。
- *代理：* 一个利用模型、工具、内存和环境反馈的循环
- *代理框架：* 围绕代理构建的软件框架，用于管理上下文、工具使用、提示、状态和控制流。
- *编码框架：* 代理框架的一种特殊情况；即，一种用于软件工程的特定任务框架，用于管理代码上下文、工具、执行和迭代反馈。

如上所述，在智能体和编码工具的语境下，我们还有两个常用术语： *智能体框架 （agent* harvest）和（智能体） *编码框架（coding harvest* ）。编码框架是指围绕模型构建的软件脚手架，它可以帮助模型高效地编写和编辑代码。而智能体框架的范围更广，并非专门用于编码（例如，OpenClaw）。Codex 和 Claude Code 可以被视为编码框架。

总之，更好的 LLM 为推理模型（需要额外的训练）提供了更好的基础，而一个框架可以从这个推理模型中获得更多收益。

当然，LLM 和推理模型也能够独立完成编码任务（无需辅助工具），但编码工作并非仅仅与生成下一个标记有关。它还包括代码库导航、搜索、函数查找、差异比较、测试执行、错误检查以及将所有相关信息置于上下文中。（程序员们都知道这是非常耗费脑力的工作，所以我们不喜欢在编码过程中被打断。）

![](https://substackcdn.com/image/fetch/$s_!l4hd!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F76f2c37e-1996-4f30-96cd-e2e555169873_2227x992.png)

图 3. 编码框架由三层组成：模型族、代理循环和运行时支持。模型提供“引擎”，代理循环驱动迭代问题求解，运行时支持提供底层架构。在循环中，“观察”从环境中收集信息，“检查”分析这些信息，“选择”选择下一步，“执行”执行下一步。

由此可见，一个好的编码框架可以让推理模型和非推理模型比在普通的聊天框中表现得更加强大，因为它有助于上下文管理等等。

## 编码框架

如前文所述，当我们说 *“harness” 时* ，我们通常指的是围绕模型的软件层，它负责组装提示、公开工具、跟踪文件状态、应用编辑、运行命令、管理权限、缓存稳定前缀、存储内存等等。

如今，在使用 LLM 时，与直接提示模型或使用 Web 聊天 UI（更接近于“上传文件进行聊天”）相比，这一层塑造了大部分用户体验。

在我看来，如今的 LLM 的原始版本功能非常相似（例如 GPT-5.4、Opus 4.6 和 GLM-5 等的原始版本），因此，硬件往往是区分一个 LLM 比另一个 LLM 更优的关键因素。

这只是推测，但我认为，如果我们把最新、功能最强大的开源低权重语言学习模型（例如 GLM-5）移植到类似的框架中，它的性能很可能与 Codex 中的 GPT-5.4 或 Claude Code 中的 Claude Opus 4.6 相当。话虽如此，针对特定框架进行一些训练后的优化通常是有益的。例如，OpenAI 历来维护着独立的 GPT-5.3 和 GPT-5.3-Codex 版本。

在下一节中，我想更深入地探讨细节，并使用我的 *迷你编码代理讨论编码框架的核心组件 ： [https://github.com/rasbt/mini-coding-agent](https://github.com/rasbt/mini-coding-agent) 。*

![](https://substackcdn.com/image/fetch/$s_!iPcp!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F82c0f343-afec-4a9f-b8fe-b60f7ad5db5f_3396x971.png)

图 4：编码代理/编码框架的主要功能，将在以下章节中讨论。

顺便一提，为了行文简洁，本文中我交替使用“编码代理”和“编码框架”这两个术语。（严格来说，代理是模型驱动的决策循环，而框架是提供上下文、工具和执行支持的外部软件框架。）

![](https://substackcdn.com/image/fetch/$s_!0mGQ!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F89ec8895-15ba-4f84-b600-190a40b58d62_2069x1285.png)

图 5：极简但功能齐全的从零开始编写 的迷你编码代理 （纯 Python 实现）

总之，以下是编码代理的六个主要组成部分。您可以查看我从零开始编写的、功能齐全的 [迷你编码代理](https://github.com/rasbt/mini-coding-agent/blob/main/mini_coding_agent.py) （纯 Python 实现）的源代码，以获取更具体的代码示例。代码中通过注释对下面讨论的六个组成部分进行了说明：

```markup
##############################
#### Six Agent Components ####
##############################
# 1) Live Repo Context -> WorkspaceContext
# 2) Prompt Shape And Cache Reuse -> build_prefix, memory_text, prompt
# 3) Structured Tools, Validation, And Permissions -> build_tools, run_tool, validate_tool, approve, parse, path, tool_*
# 4) Context Reduction And Output Management -> clip, history_text
# 5) Transcripts, Memory, And Resumption -> SessionStore, record, note_tool, ask, reset
# 6) Delegation And Bounded Subagents -> tool_delegate
```

## 1\. 实时仓库上下文

这或许是最显而易见的组成部分，但同时也是最重要的组成部分之一。

当用户说“修复测试”或“实现 xyz”时，模型应该知道它是否在 Git 仓库中，它在哪个分支上，哪些项目文档可能包含说明等等。

这是因为这些细节往往会改变或影响正确的操作。例如，“修复测试”并不是一个完整的指令。如果代理程序能够访问 AGENTS.md 文件或项目 README 文件，它就能了解到应该运行哪个测试命令等等。如果它知道代码库的根目录和布局，就能直接在正确的位置查找，而无需猜测。

此外，git 分支、状态和提交可以帮助提供更多关于当前正在进行的更改以及应该关注哪些方面的上下文信息。

![](https://substackcdn.com/image/fetch/$s_!mPz4!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2e3a1e6a-4eb5-4b60-b52f-0a4ee880dbca_2085x1428.png)

图 6：代理框架首先构建一个小的工作区摘要，该摘要与用户请求的其他项目上下文相结合。

关键在于，编码代理会在执行任何工作之前预先收集信息（“稳定事实”作为工作区摘要），这样它就不会在每次提示时都从零开始，没有上下文。

## 2\. 提示形状和缓存重用

代理获取存储库视图后，下一个问题是如何将这些信息传递给模型。前面的图示展示了一个简化的视图（“组合提示：前缀 + 请求”），但在实践中，对每个用户查询都合并并重新处理工作区摘要会造成相当大的浪费。

也就是说，编码过程是重复的，代理规则通常保持不变。工具描述通常也保持不变。甚至工作区摘要通常也（基本）保持不变。主要的变化通常是最新的用户请求、最近的记录，以及可能存在的短期记忆。

“智能”运行时不会像下图所示那样，在每一回合都将所有内容重建为一个巨大的、无差别的提示。

![](https://substackcdn.com/image/fetch/$s_!keF3!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F92d9467c-1333-40f3-8d5d-c8bc0ffebb11_2698x1001.png)

图 7：代理框架构建一个稳定的提示前缀，添加变化的会话状态，然后将组合后的提示提供给模型。

与第一部分的主要区别在于，第一部分侧重于收集仓库信息。而本部分，我们则关注如何高效地打包和缓存这些信息，以便重复调用模型。

“稳定”提示前缀意味着其中包含的信息变化不大。它通常包含一般说明、工具描述和工作区摘要。如果没有重要信息发生变化，我们不希望在每次交互时都浪费计算资源从头开始重建它。

其他组件的更新频率更高（通常每回合都会更新）。这包括短期记忆、最近的记录以及最新的用户请求。

简而言之，“稳定提示前缀”的缓存机制就是智能运行时尝试重用该部分。

## 3\. 工具获取和使用

工具的访问和使用，让聊天感觉不像聊天，而更像是与客服人员互动。

普通的模型可以以散文形式建议命令，但编码框架中的 LLM 应该执行更具体、更有用的操作，并且能够实际执行命令并检索结果（而不是我们手动调用命令并将结果粘贴回聊天中）。

但是，该框架通常不会让模型随意生成语法，而是提供一个预定义的、包含明确输入和边界的可用工具列表。（当然，像 Python 的 `subprocess.call` 这样的工具也可以包含在内，这样代理也可以执行任意范围的 shell 命令。）

工具使用流程如下图所示。

![](https://substackcdn.com/image/fetch/$s_!yL-u!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7aff251f-0ce2-44f1-9792-5449c24d5600_2172x927.png)

图 8：模型发出结构化操作，框架验证该操作，（可选）请求批准，执行该操作，并将有界结果反馈回循环。

为了说明这一点，下面是一个示例，展示了用户使用我的迷你编码代理时通常看到的内容。（它不如 Claude Code 或 Codex 那样美观，因为它非常简洁，并且使用纯 Python，没有任何外部依赖。）

![](https://substackcdn.com/image/fetch/$s_!nD22!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6ff4770e-c3a5-442f-a657-ef9bec6b9862_2493x2031.png)

图 9：迷你编码代理中的工具调用批准请求示例。

在这里，模型必须选择框架能够识别的操作，例如列出文件、读取文件、搜索、运行 shell 命令、写入文件等。它还必须以框架可以检查的形式提供参数。

因此，当模型请求执行某些操作时，运行时可以停止并运行程序化检查，例如

- “这是个常用的工具吗？”
- 这些论点有效吗？
- “这需要用户批准吗？”
- “请求的路径是否在工作区内？”

只有通过这些检查后，程序才会真正运行。

当然，运行编码代理程序会带来一些风险，但框架检查也能提高可靠性，因为模型不会执行完全任意的命令。

此外，除了拒绝格式错误的操作和审批门禁之外，还可以通过检查文件路径将文件访问权限限制在存储库内部。

从某种意义上说，安全带限制了模型的自由度，但同时也提高了可用性。

## 4\. 减少上下文冗余

上下文膨胀并非编码代理独有的问题，而是低层逻辑模型普遍面临的问题。诚然，如今的低层逻辑模型支持越来越长的上下文（我最近也撰文探讨了使上下文在计算上更可行的 [注意力机制变体](https://magazine.sebastianraschka.com/p/visual-attention-variants) ），但长上下文仍然耗费大量资源，并且如果包含大量无关信息，还会引入额外的噪声。

![A Visual Guide to Attention Variants in Modern LLMs](https://substackcdn.com/image/fetch/$s_!8IKa!,w_140,h_140,c_fill,f_webp,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F51d52b9a-e820-45d6-8135-f94496ec1745_1600x900.png)

#### [现代语言学习模型中注意力变体的可视化指南](https://magazine.sebastianraschka.com/p/visual-attention-variants)

[塞巴斯蒂安·拉什卡，博士](https://substack.com/profile/27393275-sebastian-raschka-phd)

·

3月22日[阅读完整报道](https://magazine.sebastianraschka.com/p/visual-attention-variants)

在多轮对话中，编码代理比常规 LLM 更容易出现上下文膨胀，因为编码代理会重复读取文件、输出冗长的工具信息、生成日志等等。

如果运行时始终保持所有信息的完整性，很快就会耗尽可用的上下文令牌。因此，一个优秀的编码框架通常会非常巧妙地处理上下文信息膨胀，而不仅仅是像常规聊天界面那样进行信息精简或汇总。

从概念上讲，编码代理中的上下文压缩可能如下图所示。具体来说，我们将进一步放大上一节图 8 中的片段（步骤 6）部分。

![](https://substackcdn.com/image/fetch/$s_!ksfT!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1d61d701-1f2b-4010-9a1f-2cefc7265bde_2495x1213.png)

图 10：较大的输出会被裁剪，较旧的读取会被去重，转录本会被压缩，然后才会返回到提示符中。

最小安全带至少采用两种压缩策略来解决这个问题。

第一种功能是剪辑，它可以缩短过长的文档片段、大型工具输出、记忆笔记和转录条目。换句话说，它可以防止任何一段文字仅仅因为篇幅过长而占用过多提示空间。

第二种策略是转录简化或摘要，它将完整的会话历史记录（下一节将详细介绍）转换为更小的可提示摘要。

这里的一个关键技巧是，要保留近期发生的事件，因为它们对当前步骤的影响更大。同时，我们要更积极地压缩较早发生的事件，因为它们的相关性可能较低。

此外，我们还对较早的文件读取进行去重，这样模型就不会因为某个文件内容在会话早期已被多次读取而一遍又一遍地看到它。

总的来说，我认为这是优秀编码代理设计中一个被低估且枯燥的部分。很多表面上的“模型质量”实际上只是上下文质量。

## 5\. 结构化会话记忆

实际上，这里涵盖的六个核心概念都紧密交织在一起，不同的章节和图表会从不同的侧重点或不同的视角来阐述它们。在前一节中，我们讨论了如何利用历史信息构建简洁的文本记录。这里的问题是：在下一轮对话中，应该将多少历史信息重新纳入模型？因此，重点在于压缩、删减、去重和时效性。

现在，本节“结构化会话内存”讨论的是历史记录的存储时间结构。这里的问题是：代理会长期保留哪些永久记录？重点在于运行时会保留一份更完整的会话记录作为持久状态，同时还会保留一个更轻量级的内存层，该内存层体积更小，可以进行修改和压缩，而不是简单地追加数据。

总而言之，编码代理将状态分为（至少）两层：

- 工作记忆：智能体显式保存的精简状态。
- 完整记录：涵盖所有用户请求、工具输出和 LLM 响应。

![](https://substackcdn.com/image/fetch/$s_!xWhc!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe58efdfb-9c19-42e8-a016-90b41b51ef15_2438x1346.png)

图 11：新事件会被追加到完整记录中，并在工作内存中进行汇总。磁盘上的会话文件通常以 JSON 文件格式存储。

上图展示了两个主要的会话文件：完整会话记录和工作内存，它们通常以 JSON 文件的形式存储在磁盘上。如前所述，完整会话记录存储了完整的会话历史记录，即使关闭代理程序，会话也可以恢复。工作内存则是会话记录的精简版本，仅包含当前最重要的信息，这与精简后的会话记录有些类似。

但精简文本和工作记忆的功能略有不同。精简文本用于快速重构对话。它的作用是为模型提供近期历史的精简视图，使其无需每次都查看完整文本即可继续对话。工作记忆则更侧重于任务的连续性。它的作用是维护一个简短的、明确记录的摘要，概括各个回合中重要的信息，例如当前任务、重要文件和最近的笔记。

按照上图中的步骤 4，最新的用户请求，连同 LLM 响应和工具输出，将在下一轮中作为“新事件”记录在完整记录和工作记忆中，为了减少上图中的混乱，此处未显示。

## 6\. 具有（有界）子代理的委托

一旦代理拥有了工具和状态，接下来有用的功能之一就是委托。

原因在于，它允许我们通过子代理将某些工作并行化为子任务，从而加速主任务的执行。例如，主代理可能正在执行某个任务，但仍然需要一些辅助信息，例如哪个文件定义了某个符号、某个配置的含义是什么，或者某个测试失败的原因。将这些信息拆分成一个限时子任务，而不是强制一个循环同时处理所有线程的工作，会更加有效。

（在我的迷你编程代理中，实现方式更简单，子程序仍然是同步运行的，但基本思想是一样的。）

子代理只有在继承足够的上下文信息来执行实际工作时才有用。但如果我们不加以限制，就会出现多个代理重复工作、访问相同文件或生成更多子代理等情况。

所以，棘手的设计问题不仅在于如何生成子代理，还在于如何绑定子代理。

![](https://substackcdn.com/image/fetch/$s_!Ygjt!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F81b2ae42-ea42-40bf-b2ba-fdfcf9b87912_2438x990.png)

图 12：子代理继承了足够的上下文以发挥作用，但它的运行范围比主代理更窄。

这里的诀窍在于，子代理继承了足够的上下文信息以使其发挥作用，但同时也对其有所限制（例如，只读且递归深度受限）。

Claude Code 长期以来一直支持子代理，而 Codex 最近也添加了这项功能。Codex 通常不会强制子代理进入只读模式。相反，它们通常会继承主代理的大部分沙箱和审批设置。因此，权限边界更多地取决于任务范围、上下文和深度。

## 组件概述

以上部分尝试涵盖编码代理的主要组成部分。如前所述，它们在实现过程中或多或少地紧密交织在一起。然而，我希望逐一介绍这些组成部分有助于构建编码工具的整体思维模型，并解释为什么与简单的多轮对话相比，它们能使学习生命周期模型（LLM）更加实用。

![](https://substackcdn.com/image/fetch/$s_!ml47!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4fe9e9f0-b04f-4c3e-be1f-fbd74b41c4aa_3396x971.png)

图 13：前几节中讨论的编码框架的六个主要特点。

如果您有兴趣查看这些功能在简洁的 Python 代码中的实现方式，您可能会喜欢我的 [迷你编码代理](https://github.com/rasbt/mini-coding-agent) 。

## 它与 OpenClaw 相比如何？

OpenClaw 或许是一个有趣的比较对象，但它并不是完全相同的系统。

OpenClaw 更像是一个本地的、通用的代理平台，它也可以进行编码，而不是一个专门的（终端）编码助手。

它与编码框架仍有几处重叠之处：

- 它使用工作区中的提示和说明文件，例如 AGENTS.md、SOUL.md 和 TOOLS.md。
- 它保存 JSONL 会话文件，并包含转录压缩和会话管理功能。
- 它可以生成辅助会话和子代理。
- ETC。

然而，正如上文所述，两者侧重点有所不同。编码助手针对的是代码仓库用户，他们需要编码助手来高效地检查文件、编辑代码和运行本地工具。而 OpenClaw 则更适合在聊天室、频道和工作区中运行多个长期运行的本地助手，编码只是众多重要工作负载之一。

我很高兴地告诉大家， *《从零开始构建推理模型》一书已经完成写作* ，所有章节目前都已开放抢先阅读。出版社正在进行排版，预计今年夏天就能正式出版。

这大概是我迄今为止最具雄心的一本书。我花了大约一年半的时间写作，期间进行了大量的实验。就时间、精力和润色而言，它也可能是我投入最多心血的一本书，希望你们会喜欢。

![](https://substackcdn.com/image/fetch/$s_!2GF3!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F68d954ed-83f7-40f8-9399-3323ecffd6e2_2128x1308.jpeg)

在 Manning 和 Amazon 上从零开始构建推理模型.

主要议题有

关于 LLM 中的“推理”有很多讨论，我认为理解它在 LLM 中的真正含义的最佳方法是从头开始实现一个！

- [亚马逊](https://amzn.to/4aAKiFY) （预购）
- [曼宁](https://mng.bz/Nwr7) （完整版 [抢先体验](https://mng.bz/Nwr7) ，预最终版式，528 页）

---

#### 订阅“领先人工智能”

· Thousands of paid subscribers

《Ahead of AI》专注于机器学习和人工智能研究，拥有超过 15 万名希望在快速发展的领域保持领先的研究人员和从业人员读者。