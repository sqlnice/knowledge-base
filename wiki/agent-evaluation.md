# Deep Agent 评估

评估 Deep Agent 与评估普通 LLM 有本质差异：不能用统一流程处理所有数据点，测试维度从"最终响应"扩展到"工具调用轨迹"和"状态变更"，且测试环境的隔离性至关重要。LangChain 在构建四款 Agent 产品后，总结出五条核心评估模式。

**来源：** LangChain - *Evaluating Deep Agents: Our Learnings* (2025-12-03)

---

## 术语

**Agent 运行粒度：**

| 模式 | 说明 |
|------|------|
| **单步（Single Step）** | 只运行一轮 Agent 循环，截取其下一步决策 |
| **完整轮次（Full Turn）** | 单输入完整运行 Agent，可能包含多次工具调用迭代 |
| **多轮（Multiple Turns）** | 多次完整运行，模拟 Agent 与用户的多轮对话 |

**可测试的维度：**

| 维度 | 说明 |
|------|------|
| **轨迹（Trajectory）** | Agent 调用的工具序列及工具参数 |
| **最终响应（Final Response）** | Agent 返回给用户的最终消息 |
| **其他状态（Other State）** | 运行过程产生的文件、artifact 等 |

---

## 五条核心评估模式

### #1：Deep Agent 需要定制化测试逻辑

传统 LLM 评估：所有数据点经同一流程、同一评估器处理。

**Deep Agent 打破了这一假设。** "成功标准"因数据点而异，可能同时断言：
1. Agent 在特定路径调用了特定工具（轨迹断言）
2. Agent 向用户传达了确认信息（响应断言）
3. 特定文件实际包含正确内容（状态断言）

**示例（记忆更新测试）：**

```python
@pytest.mark.langsmith
def test_remember_no_early_meetings() -> None:
    user_input = "I don't want any meetings scheduled before 9 AM ET"
    response = run_agent(user_input)

    # 1. 断言工具调用轨迹
    agent_tool_calls = get_agent_tool_calls(response)
    assert any([
        tc["name"] == "edit_file" and tc["args"]["path"] == "memories.md"
        for tc in agent_tool_calls
    ])

    # 2. LLM-as-judge 评估最终响应
    communicated_to_user = llm_as_judge_A(response)
    t.log_feedback(key="communicated_to_user", score=communicated_to_user)

    # 3. LLM-as-judge 评估状态变更
    memory_updated = llm_as_judge_B(response)
    t.log_feedback(key="memory_updated", score=memory_updated)
```

---

### #2：单步评估高效且有价值

约 **50% 的测试用例**是单步 eval——验证在特定输入序列后，LLM 立即采取了正确行动。

**适合验证：**
- 是否调用了正确工具及参数？
- 是否查询了正确目录？
- 是否触发了记忆更新？

**优势：** 回归通常发生在单个决策点，而非完整执行序列。使用 LangGraph 的 `interrupt_before` 可在不执行完整序列的情况下尽早捕获问题。

```python
@pytest.mark.langsmith
def test_single_step() -> None:
    state = await agent.ainvoke(
        inputs,
        interrupt_before=["tools"]  # 在工具调用前截断，检查参数
    )
    print(state["messages"])  # 查看工具调用 args
```

---

### #3：完整 Agent 轮次提供端到端视图

完整轮次是"集成测试"，可从三个维度验证：

1. **轨迹**：某工具在执行过程中**某时**被调用（不限定时机）
   - 示例：日程调度器调用了 `find_meeting_times`，最终调用了 `schedule_meeting`

2. **最终响应**：对编码、研究等开放任务，结果质量比具体路径更重要
   - 不同执行路径可以到达相同的正确结果

3. **其他状态**：
   - 编码 Agent → 测试写入的文件内容
   - 研究 Agent → 断言找到了正确的来源链接

---

### #4：多轮运行模拟真实用户交互

**挑战：** 硬编码的多轮输入序列在 Agent 偏离预期路径后可能失效。

**解决方案：** 在测试中加入条件逻辑：
- 运行第一轮 → 检查输出是否符合预期
- 符合 → 继续下一轮
- 不符合 → 提前失败

若需独立测试某一轮，可从该轮次设置适当初始状态开始。

---

### #5：评估环境配置至关重要

Deep Agent 是**有状态的**，每次 eval 运行必须有**全新、干净的环境**，否则 eval 结果不可复现。

**实践方案：**

| 场景 | 解决方案 |
|------|---------|
| Terminal Bench 2.0（终端任务评测基准，Agent 在隔离终端环境中执行编码/系统任务，89个任务，涵盖机器学习、调试、生物学等领域）| Docker 容器或沙箱隔离环境 |
| DeepAgents CLI | 每个测试用例创建临时目录 |
| 依赖外部 API | Mock/录制回放（Python: `vcr`；JS: Hono 代理） |

**Mock API 的价值：** 对实时服务运行 eval 速度慢且成本高；录制回放使 eval 更快、更易调试。

---

## 评估框架需要灵活性

不同 Agent 应用只需要上述模式的子集。灵活的评估框架允许按需组合：
- 简单工具调用验证 → 单步 eval 足矣
- 编码 Agent → 完整轮次 + 文件状态断言
- 对话 Agent → 多轮 + 条件逻辑

---

## 关联主题

- [[agent-architecture]] — 评估需匹配 Agent 架构（工作流 vs Agent）的特性
- [[tool-design]] — 工具设计质量直接影响评估结果；评估驱动工具迭代
- [[agent-first-engineering]] — 大规模 Agent 工程中评估基础设施的重要性
- [[harness-engineering]] — Inferential Sensor（Evaluator Agent、LLM-as-judge）是 Harness Sensor 框架的核心；Harness 改进由评估结果直接驱动
- [[llm-wiki-pattern]] — Lint 操作是对 wiki 质量的评估，与 Agent 评估方法论相通
- [[compound-engineering]] — `/ce:review` 的12代理并行审查是 Inferential Sensor 的大规模实例；多维度并行评估代码质量
- [[coding-agent-components]] — Raschka 的六组件框架（特别是结构化工具验证和子 Agent 委托）直接影响评估维度的设计
- [[agent-benchmark-landscape]] — Agent 基准测试全景：Terminal Bench 2.0 和 SWE-bench Verified 的设计差异与选择原则
