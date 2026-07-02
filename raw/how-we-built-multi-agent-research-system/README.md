# How we built our multi-agent research system

**来源：** https://www.anthropic.com/engineering/built-multi-agent-research-system
**抓取日期：** 2026-07-02
**作者：** Jeremy Hadfield, Barry Zhang, Kenneth Lien, Florian Scholz, Jeremy Fox, Daniel Ford（Anthropic）
**发布日期：** 2025-06-13（multi-agent 论战中的"正方"，与 Cognition《Don't Build Multi-Agents》同周发布）

---

Claude 的 Research 功能用多个 Claude agent 协同探索复杂主题。本文分享从原型到生产的工程挑战与经验。

## Benefits of a multi-agent system

Research work involves **open-ended problems where it's very difficult to predict the required steps in advance**. You can't hardcode a fixed path; the process is inherently dynamic and path-dependent. A linear, one-shot pipeline cannot handle these tasks.

**The essence of search is compression**: distilling insights from a vast corpus. Subagents facilitate compression by operating in parallel with their own context windows, exploring different aspects simultaneously before condensing the most important tokens for the lead agent. Each subagent also provides **separation of concerns** — distinct tools, prompts, exploration trajectories — reducing path dependency.

类比：过去十万年个体人类智能提升有限，但信息时代人类社会通过集体智能与协调获得指数级能力提升。个体智能到达阈值后，**multi-agent 成为扩展性能的关键方式**。

核心数据：

- 内部评测：**Opus 4 lead + Sonnet 4 subagents 比单 Opus 4 高 90.2%**（breadth-first 查询，如"找出 IT 类 S&P 500 全部公司的董事会成员"）
- BrowseComp 分析：**三因素解释 95% 的性能方差——token 用量单独解释 80%**，其余为工具调用次数与模型选择
- **Multi-agent systems work mainly because they help spend enough tokens to solve the problem**——把工作分布到有独立上下文窗口的 agent 上，为并行推理增加容量
- 模型升级是 token 的效率乘数：升级到 Sonnet 4 的收益大于把 Sonnet 3.7 的 token 预算翻倍
- 代价：agent 用 token 约为 chat 的 **4×**，multi-agent 系统约为 chat 的 **15×**——任务价值必须撑得起这个成本
- 不适合：需要所有 agent 共享同一上下文、或 agent 间依赖多的领域——**大多数编码任务的真并行子任务比研究少**

## Architecture overview

**Orchestrator-worker 模式**：lead agent 分析 query、制定策略、并行 spawn subagents 探索不同侧面。subagents 充当**智能过滤器**：迭代用搜索工具收集信息，返回精炼结果。与静态检索的 RAG 不同，这是动态多步搜索。

![多 agent 架构：用户查询流经 lead agent，创建专门 subagent 并行搜索](./image_1.png)

完整流程：LeadResearcher 先思考并**把计划存入 Memory 持久化**（上下文超 200k token 会被截断，计划必须保住）→ 创建带具体任务的 Subagents → 各自独立搜索、用 interleaved thinking 评估工具结果 → 返回发现 → LeadResearcher 综合并决定是否继续（可再 spawn 或调整策略）→ 信息足够后退出循环，全部发现交给 **CitationAgent** 标注引用位置 → 带引用的结果返回用户。

![完整工作流程图](./image_2.png)

## Prompt engineering principles for research agents

早期 agent 的错误：为简单查询 spawn 50 个 subagent、无止境搜索不存在的来源、互相用过多更新干扰。八条原则：

1. **Think like your agents** — 用 Console 以完全相同的 prompt/工具做仿真，逐步观察，立即暴露失败模式；有效 prompt 依赖对 agent 的准确心智模型
2. **Teach the orchestrator how to delegate** — 每个 subagent 需要：目标、输出格式、工具与来源指引、清晰任务边界。"research the semiconductor shortage"式短指令 → 一个去查 2021 汽车芯片危机、两个重复查 2025 供应链
3. **Scale effort to query complexity** — 显式规则嵌入 prompt：简单事实 1 agent/3-10 次工具调用；直接对比 2-4 subagents/各 10-15 次；复杂研究 10+ subagents 明确分工。防止对简单查询过度投资
4. **Tool design and selection are critical** — agent-工具接口和人机接口同等重要；在只存在于 Slack 的上下文里搜网页注定失败；显式启发式：先检视所有可用工具、匹配用户意图、宽泛探索用 web、优先专用工具；坏的工具描述把 agent 引上完全错误的路
5. **Let agents improve themselves** — Claude 4 是出色的 prompt 工程师：给它失败模式让它诊断并建议改进。**tool-testing agent**：给它有缺陷的 MCP 工具，反复试用并重写工具描述——后续 agent 任务完成时间**下降 40%**
6. **Start wide, then narrow down** — agent 默认发过长过细的查询；模仿人类专家：先短而宽，评估可得信息，再逐步收窄
7. **Guide the thinking process** — extended thinking 作为可控草稿纸：lead 用它规划（工具选择、复杂度评估、subagent 数量与角色）；subagent 用 interleaved thinking 评估工具结果质量、找缺口、精化下一查询
8. **Parallel tool calling** — 两层并行：lead 并行 spawn 3-5 个 subagent；subagent 并行调 3+ 工具。复杂查询的研究时间**减少最多 90%**

策略核心：**灌输好的启发式而非僵硬规则**——研究熟练人类怎么做研究，把策略编码进 prompt；加显式护栏防失控；快速迭代 + 可观测性 + 测试用例。

## Effective evaluation of agents

- **传统评测假设固定路径（X→Y→Z），multi-agent 不适用**：相同起点可走完全不同的合法路径。要评"是否达成正确结果 + 过程是否合理"
- **立即用小样本开始评测**：早期改动效果巨大（30%→80%），~20 个代表真实用法的查询就能看清变化。"等大评测集"是常见错误
- **LLM-as-judge**：rubric 打分（事实准确性、引用准确性、完整性、来源质量、工具效率）。试过多 judge，**最终单次 LLM 调用输出 0.0-1.0 分 + pass/fail 最一致、最贴近人类判断**
- **人工测试抓自动化漏掉的**：早期 agent 一贯选择 SEO 优化的内容农场而非权威但排名低的学术 PDF/个人博客——prompt 加来源质量启发式解决。**Even in a world of automated evaluations, manual testing remains essential**
- **涌现行为**：对 lead agent 的小改动会不可预测地改变 subagent 行为。最好的 prompt 不是严格指令，而是**协作框架**——定义分工、解题方法、努力预算

## Production reliability and engineering challenges

- **Agents are stateful and errors compound** — 不能一出错就重跑（昂贵且挫败用户）；构建从出错点恢复的系统；结合模型智能优雅处理（告知 agent 工具在失败、让它适应，效果出奇地好）+ 确定性保障（重试逻辑、定期 checkpoint）
- **Debugging needs new approaches** — agent 非确定性使调试困难；全量生产 tracing 诊断失败根因；在不监控对话内容的前提下监控**决策模式与交互结构**（隐私）
- **Deployment needs careful coordination** — agent 几乎持续运行，部署更新时 agent 可能处于流程任意位置；**rainbow deployments** 新旧版本并行渐进切流，避免打断运行中的 agent
- **Synchronous execution creates bottlenecks** — 当前 lead 同步等待每批 subagent 完成：简化协调但造成信息流瓶颈（lead 不能中途 steer、subagent 间不能协调、单个慢 subagent 阻塞全局）。异步执行会带来结果协调、状态一致性、错误传播的新挑战——随着模型能处理更长任务，收益终将证明复杂度合理

## Conclusion

**When building AI agents, the last mile often becomes most of the journey.** 传统软件里的小问题在 agentic 系统里会让 agent 走上完全不同的轨迹。原型与生产之间的鸿沟比预期宽。

![Clio 嵌入图：Research 功能最常见用途分布](./image_3.png)

## Appendix（三条补充）

1. **End-state evaluation** — 评测会改变持久状态的 agent：评最终状态而非逐轮过程；复杂工作流拆成离散 checkpoint 验证关键状态变化
2. **Long-horizon conversation management** — 总结已完成阶段 + 存外部记忆；接近上限时 spawn 干净上下文的新 subagent 并 careful handoff；从记忆取回 research plan
3. **Subagent output to a filesystem（防"传话游戏"）** — subagent 把成果直接写入外部系统，只回传轻量引用给协调者：防多级处理的信息损耗、省复制大输出的 token。特别适合代码、报告、数据可视化等结构化产出
