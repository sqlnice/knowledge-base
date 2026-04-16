# Evaluating Deep Agents: Our Learnings

**来源：** https://blog.langchain.com/evaluating-deep-agents-our-learnings/
**抓取日期：** 2026-04-07
**作者：** LangChain
**发布日期：** 2025-12-03

---

过去一个月，LangChain 在 Deep Agents harness 上构建并发布了四个应用：

- **DeepAgents CLI**：编码 Agent
- **LangSmith Assist**：LangSmith 内置 Agent，协助处理各类任务
- **Personal Email Assistant**：从与用户的交互中学习的邮件助手
- **Agent Builder**：由 meta deep agents 驱动的无代码 Agent 构建平台

在构建和发布过程中，团队为每个应用都添加了 evals，积累了大量经验。本文深入介绍以下评估模式：

1. Deep Agents 的每个数据点需要定制化的测试逻辑
2. 单步运行（Single-step）非常适合验证特定场景下的决策
3. 完整 Agent 轮次（Full turn）适合测试 Agent 的"最终状态"
4. 多轮交互（Multiple turns）模拟真实用户交互，但需要保持在轨
5. 环境配置至关重要——Deep Agents 需要干净、可复现的测试环境

---

## 术语说明

**Agent 的运行方式：**

- **单步（Single step）**：将核心 Agent 循环限制为只运行一轮，决定 Agent 的下一步行动。
- **完整轮次（Full turn）**：在单个输入上完整运行 Agent，可能包含多次工具调用迭代。
- **多轮（Multiple turns）**：多次完整运行 Agent，通常用于模拟 Agent 与用户之间的多轮对话。

**可测试的内容：**

- **轨迹（Trajectory）**：Agent 调用的工具序列及生成的工具参数。
- **最终响应（Final response）**：Agent 返回给用户的最终响应。
- **其他状态（Other state）**：Agent 运行过程中生成的其他值（如文件、工件等）。

![三种运行方式对比：Single Step / Full Turn / Multiple Turns](evaluating-deep-agents-our-learnings/image-1.png)
*图：以日程调度 Agent 为例，展示 Single Step（第一次工具调用后截断）、Full Turn（完整一轮）、Multiple Turns（多轮用户交互）三种运行粒度。*

---

## #1：Deep Agents 需要更定制化的测试逻辑

传统 LLM 评估流程简单直接：

1. 构建示例数据集
2. 编写评估器
3. 在数据集上运行应用，生成输出，并用评估器打分

每个数据点都被同等对待——通过相同的应用逻辑，由相同的评估器打分。

![传统 LLM 评估流程](evaluating-deep-agents-our-learnings/image-3.png)
*图：传统评估流程——Dataset → Agent → Evaluator → Score，所有数据点走相同路径。*

**Deep Agents 打破了这一假设。** 你不仅要测试最终消息，"成功标准"可能因数据点而异，还可能涉及对 Agent 轨迹和状态的特定断言。

**示例：** 一个具有记忆用户偏好能力的日程安排 Agent，用户要求"记住永远不要安排早上 9 点前的会议"。我们需要断言：

![记忆更新示例](evaluating-deep-agents-our-learnings/image-4.png)
*图：用户要求不排早会 → AI 响应 → Tool 调用 edit_file(memories.md) → AI 确认记忆已更新。*

1. Agent 在 `memories.md` 文件路径上调用了 `edit_file`
2. Agent 在最终消息中告知用户已更新记忆
3. `memories.md` 文件实际包含了不安排早会的信息（可用正则或 LLM-as-judge 验证）

![三种测试维度](evaluating-deep-agents-our-learnings/image-2.png)
*图：Deep Agent 的三种测试维度——1. Test Trajectory（工具调用序列）；2. Test Final Response（最终 AI 回复）；3. Test Other State（文件、artifact 等其他状态）。*

LangSmith 的 Pytest 和 Vitest 集成支持这种定制化测试：

```python
# Mark as a LangSmith test case
@pytest.mark.langsmith
def test_remember_no_early_meetings() -> None:
    user_input = "I don't want any meetings scheduled before 9 AM ET"
    # We can log the input to the agent to LangSmith
    t.log_inputs({"question": user_input})

    response = run_agent(user_input)
    # We can log the output of the agent to LangSmith
    t.log_outputs({"outputs": response})

    agent_tool_calls = get_agent_tool_calls(response)

    # We assert that the agent called the edit_file tool to update its memories
    assert any([tc["name"] == "edit_file" and tc["args"]["path"] == "memories.md" for tc in agent_tool_calls])

    # We log feedback from an llm-as-judge that the final message confirmed the memory update
    communicated_to_user = llm_as_judge_A(response)
    t.log_feedback(key="communicated_to_user", score=communicated_to_user)

    # We log feedback from an llm-as-judge that the memories file now contains the right info
    memory_updated = llm_as_judge_B(response)
    t.log_feedback(key="memory_updated", score=memory_updated)
```

---

## #2：单步评估高效且有价值

约一半的测试用例是单步 eval——即在特定输入序列之后，LLM 立即决定做什么。

这对于验证 Agent 在特定场景中是否调用了正确的工具及参数特别有用。常见测试场景：

- 是否调用了正确的工具来查询会议时间？
- 是否检查了正确的目录内容？
- 是否更新了记忆？

回归通常发生在单个决策点，而非整个执行序列。使用 LangGraph 时，其流式能力允许在单次工具调用后中断 Agent 检查输出——可以在不执行完整序列的情况下尽早发现问题。

![单步评估示例](evaluating-deep-agents-our-learnings/image-5.png)
*图：用户发出日程请求，Agent 调用 find_meeting_times(tomorrow) 后在 Single Step 断点处截断，不继续执行后续步骤。*

```python
@pytest.mark.langsmith
def test_single_step() -> None:
    state_before_tool_execution = await agent.ainvoke(
        inputs,
        # interrupt_before specifies nodes to stop before
        # interrupting before the tool node allows us to inspect the tool call args
        interrupt_before=["tools"]
    )
    # We can see the message history of the agent, including the latest tool call
    print(state_before_tool_execution["messages"])
```

---

## #3：完整 Agent 轮次提供全貌

单步 eval 是"单元测试"，确保 Agent 在特定场景采取预期行动。而完整 Agent 轮次则提供端到端行为的完整视图。

完整轮次可以从多个维度测试 Agent 行为：

1. **轨迹（Trajectory）**：确保特定工具在执行过程中某时被调用，但不限定具体时机。例如日程调度器可能需要多次工具调用才能找到合适时间。

![Full Turn 轨迹示例](evaluating-deep-agents-our-learnings/image-6.png)
*图：完整轮次中 Agent 依次调用 find_meeting_times → schedule_meeting，最终返回结果，测试轨迹中工具是否被调用。*

2. **最终响应（Final Response）**：对于编码、研究等开放性任务，最终输出质量比具体路径更重要。

![轨迹对比：不同路径，相同结果](evaluating-deep-agents-our-learnings/image-7.png)
*图：两条不同轨迹（左：明天 9-10 AM；右：找不到时间，改找两天后 10-11 AM），最终都完成了调度——对 Final Response 的测试不关心具体路径。*

3. **其他状态（Other State）**：
   - 编码 Agent → 读取并测试 Agent 写入的文件
   - 研究 Agent → 断言 Agent 找到了正确的链接或来源

![研究 Agent 最终响应测试](evaluating-deep-agents-our-learnings/image-8.png)
*图：对"解释量子物理双缝实验"的研究任务，测试 Agent 最终生成的综合报告及来源引用（Other State）。*

LangSmith 的 Trace 视图可查看完整 Agent 执行过程，包括延迟、Token 用量等高层指标，以及每次模型调用或工具调用的详细步骤。

---

## #4：多轮运行模拟完整用户交互

某些场景需要跨多轮对话测试 Agent。挑战在于：如果直接硬编码输入序列，一旦 Agent 偏离预期路径，后续硬编码的用户输入可能不合逻辑。

**解决方案**：在 Pytest/Vitest 测试中添加条件逻辑：

- 运行第一轮，检查 Agent 输出
- 若输出符合预期，运行下一轮
- 若不符合预期，提前失败测试

![多轮交互测试示例](evaluating-deep-agents-our-learnings/image-9.png)
*图：第一轮用户请求安排会议，Agent 完成后；第二轮用户追加"也邀请 Nick"，Agent 继续执行 forward_invite(Nick)——模拟真实多轮对话。*

这种方法无需建模每个可能的 Agent 分支即可运行多轮 eval。若要单独测试第二或第三轮，只需从该轮次开始设置适当的初始状态。

---

## #5：评估环境配置至关重要

Deep Agents 是有状态的，设计用于处理复杂的长期任务，因此需要更复杂的评估环境。

与简单 LLM eval（工具通常无状态）不同，**Deep Agents 需要为每次 eval 运行提供全新、干净的环境**，以确保可复现的结果。

**示例**：
- Harbor 为 TerminalBench 提供运行在专用 Docker 容器或沙箱中的评估环境
- DeepAgents CLI 使用更轻量的方式：为每个测试用例创建临时目录并在其中运行 Agent

**核心原则**：Deep Agent eval 需要每次测试都重置环境，否则 eval 会变得不稳定且难以复现。

### 技巧：Mock API 请求

LangSmith Assist 需要连接真实的 LangSmith API。对实时服务运行 eval 速度慢且成本高。

**解决方案**：将 HTTP 请求录制到文件系统，在测试执行时回放：
- Python：使用 `vcr`
- JS：通过 Hono app 代理 fetch 请求

Mock 或回放 API 请求能让 Deep Agent eval 更快、更易调试，尤其是 Agent 重度依赖外部系统状态时。

---

## 总结

上述技术是 LangChain 在为 deep agents 驱动的应用编写测试套件时发现的通用模式。具体应用可能只需要其中一部分——因此评估框架的灵活性至关重要。

如需开始为 deep agent 添加 eval，可参考 [LangSmith 的测试集成](https://www.langchain.com/langsmith)。
