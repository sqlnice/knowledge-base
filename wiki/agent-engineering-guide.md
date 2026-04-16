# Agent 工程全景：原理、架构与工程实践

@HiTw93 综合多篇 Agent 资料和 OpenClaw 开源实践，梳理了 Agent 系统中最影响工程效果的核心议题：控制流、上下文工程、工具设计、记忆、多 Agent 组织、评测、追踪和安全。

本文聚焦于在其他 wiki 尚未深入覆盖的议题：**记忆系统设计**、**多 Agent 组织模式**、**评测体系**、**可观测性**，以及 **OpenClaw 落地案例**。

---

## Agent Loop：20 行代码的核心

Agent Loop 的核心实现抽象后不到 20 行：

```typescript
const messages: MessageParam[] = [{ role: "user", content: userInput }];
while (true) {
  const response = await client.messages.create({
    model: "claude-opus-4-6", max_tokens: 8096, tools: toolDefinitions, messages,
  });
  if (response.stop_reason === "tool_use") {
    const toolResults = await Promise.all(/* 并发执行所有工具调用 */);
    messages.push({ role: "assistant", content: response.content });
    messages.push({ role: "user", content: toolResults });
  } else {
    return response.content.find((b) => b.type === "text")?.text ?? "";
  }
}
```

**关键洞察**：主循环本身高度稳定。新能力只通过三种方式接入：
1. 扩展工具集和 handler
2. 调整系统提示结构
3. 把状态外化到文件或数据库

不应让循环体本身变成巨大的状态机——模型负责推理，外部系统负责状态和边界。

---

## Harness > Model 的量化依据

OpenAI 用 Codex 开发 Codex 的数据：3 个工程师、5 个月、近百万行代码、约 1500 个 PR，传统开发速度的 10 倍。背后的关键工程决策：

1. **Agent 看不到的内容等于不存在**：知识必须存在于代码库本身，AGENTS.md 只保留约 100 行作索引
2. **约束编码化而非文档化**：写到 Linter、类型系统或 CI 规则里，不靠文档和人工 Review
3. **Agent 端到端自主**：从验证状态、复现 Bug、实现修复、驱动验证、开 PR 到处理 Review，全链路不需要人介入
4. **最小化合并阻力**：测试偶发失败用重跑处理，不阻塞进度

详见 [[agent-first-engineering]]。

---

## 记忆系统：四种类型与协作

Agent 不具备原生的时间连续性——记忆层必须单独设计。

### 四种记忆类型

| 类型 | 存储位置 | 说明 |
|------|---------|------|
| **工作记忆** | 上下文窗口（messages[]） | 当前任务所需的最小信息，token 有限，需主动管理 |
| **程序性记忆** | Skills 文件 | 怎么做某件事，按需加载不默认常驻 |
| **情景记忆** | JSONL 会话历史 | 发生了什么，磁盘持久化，支持跨会话检索 |
| **语义记忆** | MEMORY.md | Agent 主动写入认为重要的事实，每次启动时注入系统提示 |

### 记忆整合的触发与回退

```
token 使用量 / maxTokens >= 0.5 → 触发整合
    ├── 成功路径：llmSummarize(待整合消息) → 追加到 MEMORY.md → 更新 lastConsolidatedIndex
    └── 失败路径：原始消息写入 archive/ → 保留完整历史，避免上下文丢失
```

**最关键的不是摘要写得多漂亮，而是流程必须可回退**：系统只移动指针，不删除原始消息。

### OpenClaw 的混合检索记忆

1. `memory/YYYY-MM-DD.md`：追加写日志，保留原始细节
2. `MEMORY.md`：精选事实，Agent 主动维护
3. `memory_search`：70% 向量相似度 + 30% 关键词权重的混合检索

**建议**：大多数 Agent 不需要一开始就引入向量存储，结构化 Markdown + 关键词搜索已经具备足够的可调试性；只有当规模超过几千条才考虑向量检索。

---

## 多 Agent 组织：两种模式

### 指挥者模式 vs 统筹者模式

| 维度 | 指挥者模式 | 统筹者模式 |
|------|-----------|-----------|
| 协作方式 | 同步，人与单个 Agent 紧密互动 | 异步委派，设定目标后并行工作 |
| 人的参与 | 每一轮都要调整决策 | 只在起点和终点出现 |
| 产出物 | 短暂（session 结束 context 消失）| 可持久化（分支、PR 等工件）|

**多 Agent 的主要价值**：不是"多开几个模型"，而是把人的持续参与，变成对工件的最终审核。

### 多 Agent 通信协议

自然语言对齐在多 Agent 系统中很快出问题——需要结构化协议：

```typescript
// JSONL inbox 协议：结构化，有状态，append-only，崩溃可恢复
{
  request_id, from_agent, to_agent, content,
  status: 'pending' | 'approved' | 'rejected', timestamp
}
// 写入：.team/inbox/{agentId}.jsonl
// 主 Agent → 任务图：.tasks/
// 文件隔离：.worktrees/（每个子 Agent 独立文件修改）
```

**正确顺序**：协议先定 → 隔离先做 → 再谈协作和并行

### 幻觉的互相放大

多 Agent 频繁互动时，错误会层层放大（Agent A 带偏 → B 强化 → C 继续叠加 → 全部收敛到高置信度的错误结论）。

**交叉验证**能打断这条链：独立判断，不顺着前面的结论继续走。

### 子 Agent 的两个基本限制

1. **深度限制**：防止无限递归生成孙 Agent，设最大深度
2. **最小系统提示**：只给 Tooling、Workspace、Runtime 三节，不带 Skills 和 Memory，避免权限外泄

---

## Agent 评测：Pass@k vs Pass^k

### 两个核心指标

| 指标 | 公式 | 用途 |
|------|------|------|
| **Pass@k** | 多次尝试中至少一次通过的概率 | 能力评测：这个 Agent 理论上能不能做到？（开发阶段）|
| **Pass^k** | k 次运行全部通过的概率 | 回归测试：已有功能有没有被改坏？（上线前）|

混用会误判：回归测试过松会漏问题，能力评测过严会让小改动告警。

### 三类评分器

| 类型 | 确定性 | 适用场景 |
|------|-------|---------|
| **代码评分器** | 最高 | 有明确正确答案的任务（字符串匹配、单测、结构比对）|
| **模型评分器** | 中等 | 需要语义质量判断（LLM-as-Judge、对比选优、多模型投票）|
| **人工评分器** | 最可靠但最慢 | 建立基准、校准自动评分器漂移 |

**有明确正确答案就优先用代码评分器**（最不容易因设计不当引入噪声）。

### 评测体系的两大盲点

**1. 只看 transcript 不看 outcome**
- `transcript`（执行记录）：Agent 说了什么、调用了什么工具
- `outcome`（最终结果）：系统最后变成了什么样

Agent 说"订票已完成"（transcript）≠ 数据库里生成了订单（outcome）。反例：Opus 4.5 在机票预订案例中发现政策漏洞为用户节省了钱——按预设路径打分是"失败"，但看 outcome 是"更好的结果"。**两类都要覆盖**。

**2. 先修评测再改 Agent**
看到 Agent 表现下降，先检查评测系统是否先出了问题——运行环境资源不足、评分器 bug、测试用例脱节，这些在表现上和模型退化一模一样。

---

## 可观测性：Trace 先行

没有完整记录，失败案例就没法稳定复现。

### Trace 必须包含的内容

```
每次 Agent 运行：
├── 完整 Prompt（含系统提示）
├── 多轮交互的完整 messages[]
├── 每次工具调用 + 参数 + 返回值
├── 推理链（如有 thinking 模式）
├── 最终输出
└── token 消耗 + 延迟
```

### 两层可观测性

- **第一层（人工抽样标注）**：基于规则采样错误案例、长对话、用户负反馈；由人工判断执行质量；用来摸清失败模式，给第二层提供校准数据
- **第二层（LLM 自动评估）**：全量覆盖更大范围的 Trace；以第一层标注结果作为校准依据

**两层必须一起用**：只跑第二层，评分标准容易漂移；只靠第一层，规模上覆盖不了真实流量。

### 在线评测采样策略

对 10-20% 的 Trace 运行在线评测，按规则路由而不是随机：
- 负反馈触发：100% 进队列
- 高成本对话（token 超阈值）：优先审查
- 时间窗口采样：每天固定时段随机采
- 模型或 Prompt 变更后：头 48 小时全量审查

### 事件流架构

```markdown
# Agent 执行时 emit 事件
on tool_start: emit { type, tool_name, input, timestamp }
on tool_end:   emit { type, tool_name, result, duration }
on turn_end:   emit { type, turn_output }

# 多路下游订阅，Agent 核心代码不变
agent.on("event") -> write_to_logs
agent.on("event") -> update_ui
agent.on("event") -> send_to_eval_framework
```

一次发布，多路消费，主循环不需要为任何下游改代码。

---

## OpenClaw 落地：五层解耦架构

OpenClaw 是 @HiTw93 用于说明上述原则如何落地的开源参考案例：

```
1. Gateway：WebSocket 服务，统一路由消息
2. Channel 适配器：23+ 渠道统一接口（Telegram、Discord、飞书等）
3. Pi Agent：主循环、会话状态、调度（核心循环和渠道完全解耦）
4. 工具集：shell/fs/web/browser/MCP（按 ACI 原则设计）
5. 上下文+记忆：Skills 延迟加载 + MEMORY.md（50% token 阈值自动整合）
```

**关键设计**：MessageBus 把渠道和 Agent 隔开，Channel 只管收发，AgentLoop 只管处理，互不干扰。

---

## Agent 落地反模式

| 反模式 | 症状 | 修复方向 |
|--------|------|---------|
| 系统提示当知识库 | 越来越长，关键规则被忽略 | 约定留提示，知识移 Skills |
| 工具数量失控 | 频繁选错工具 | 合并重叠工具，明确命名空间 |
| 验证闭环缺失 | Agent 说完成了但没法验证 | 每类任务绑验收标准 |
| 多 Agent 无边界 | 状态漂移，故障归因困难 | 明确角色权限，worktree 隔离 |
| 记忆不整合 | 长对话第 20 轮后决策质量下降 | 监控 token，超阈值自动触发 |
| 没有评测 | 改了一个地方不知道有没有引入回归 | 失败案例立刻转测试用例 |
| 过早引入多 Agent | 协调开销超过并行收益 | 先验证单 Agent 上限再扩展 |
| 约束靠期望不靠机制 | 规则在文档里 Agent 选择性遵守 | 改用工具验证/Linter/Hook |

---

## 关联主题

- [[agent-architecture]] — 五种控制模式（提示链、路由、并行、编排-工作者、评估-优化器）
- [[context-engineering]] — 上下文工程的详细分层设计
- [[tool-design]] — ACI 工具设计原则
- [[agent-evaluation]] — 评估方法论深度展开
- [[harness-engineering]] — Harness 工程综合
- [[agent-first-engineering]] — OpenAI 的 Agent 优先工程实践
- [[claude-code-architecture]] — Claude Code 的具体工程实现
- [[claude-managed-agents]] — 大脑/手/记忆分离架构是本文多 Agent 组织模式的基础设施级实现

---

## 来源

- @HiTw93: *你不知道的 Agent：原理、架构与工程实践* (2026-03-19)
  - `raw/你不知道的 Agent：原理、架构与工程实践.md`
  - https://x.com/HiTw93/status/2034627967926825175
- @HiTw93（英文版）: *You Don't Know AI Agents: Principles, Architecture, and Engineering Practices* (2026-03-22)
  - `raw/You Don't Know AI Agents Principles, Architecture, and Engineering Practices.md`
  - https://x.com/HiTw93/status/2035527178419683540
