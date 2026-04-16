# Agent 记忆系统

Agent 不具备原生的时间连续性——每次会话从全新上下文窗口开始，上一次运行的所有中间结果默认消失。记忆系统是弥补这一缺陷的外部层，负责在 session 之间持久化和检索知识。设计良好的记忆系统决定了 Agent 能否在长任务中保持决策一致性、从历史错误中学习，以及在多 session 协作中无缝交接。

---

## 四种记忆类型

Agent 的记忆按存储位置和访问方式分为四种：

| 类型 | 存储位置 | 说明 | 示例 |
|------|---------|------|------|
| **工作记忆** | 上下文窗口（messages[]）| 当前任务所需的最小信息，token 有限，需主动管理 | 当前任务、关键文件路径 |
| **程序性记忆** | Skills 文件 | 怎么做某件事，按需加载不默认常驻 | 部署流程、代码审查清单 |
| **情景记忆** | JSONL 会话历史 | 发生了什么，磁盘持久化，支持跨会话检索 | `memory/YYYY-MM-DD.jsonl` |
| **语义记忆** | MEMORY.md | Agent 主动写入认为重要的事实，每次启动时注入系统提示 | 架构决策、已知禁区 |

**核心原则**：程序性记忆（怎么做）和语义记忆（知道什么）应尽量外化到文件，而非依赖模型权重或单次上下文。

---

## 记忆整合：触发与回退

记忆整合解决"长对话上下文耗尽"问题——OpenClaw 的实现：

```
token 使用量 / maxTokens >= 0.5 → 触发整合
    ├── 成功路径：llmSummarize(待整合消息) → 追加到 MEMORY.md → 更新 lastConsolidatedIndex
    └── 失败路径：原始消息写入 archive/ → 保留完整历史，避免上下文丢失
```

**关键设计原则**：最重要的不是摘要写得多漂亮，而是**流程必须可回退**——系统只移动指针，不删除原始消息。

---

## 两种持久化架构

### 1. JSONL 归档 + 每日生成活跃上下文（yoyo 案例）

yoyo 自进化 Agent 采用两层架构解决跨 session 记忆问题：

**第 1 层：归档（只追加 JSONL）**
- `memory/learnings.jsonl`：自我认知（技术踩坑、正确做法）
- `memory/social_learnings.jsonl`：从人类处学到的内容（用户偏好、业务规则）
- 每行：`{ day, timestamp, source, context, takeaway }`
- **只追加**，永远不编辑或删除过去条目
- **准入门槛**：只在洞察确实新颖且会改变未来行为时才写（防止被重复陈词填满）

**第 2 层：活跃上下文（每日重新生成）**

合成工作流每天中午运行，读取 JSONL 归档，生成压缩 Markdown，**时间加权分层**：

| 时间段 | 处理方式 |
|--------|---------|
| 近期（≤2周）| 完整渲染 |
| 中期（2-8周）| 压缩为每条 1-2 句 |
| 远期（>8周）| 按主题分组为智慧聚合 |

总量约 200 行——小到足以放进每个 prompt 而不喧宾夺主。

**时间加权压缩**是解决 Context Rot 的工程手段：近期信息完整保留，远期信息按重要性聚合。

### 2. 完整记录 + 工作记忆（Raschka 编码 Agent 组件）

| 层次 | 内容 | 用途 |
|------|------|------|
| **完整记录（Full Transcript）**| 所有用户请求、工具输出、LLM 响应，持久化为 JSON | 会话恢复 |
| **工作记忆（Working Memory）**| 当前任务、重要文件、近期笔记，可修改和压缩 | 任务连续性 |

两者功能不同：完整记录保证"能恢复"，工作记忆保证"能继续"。

---

## OpenClaw 的混合检索记忆

OpenClaw 在以上两层之上加入了检索层：

1. `memory/YYYY-MM-DD.md`：追加写日志，保留原始细节
2. `MEMORY.md`：精选事实，Agent 主动维护
3. `memory_search`：70% 向量相似度 + 30% 关键词权重的混合检索

**工程建议**：大多数 Agent 不需要一开始就引入向量存储。结构化 Markdown + 关键词搜索已足够；只有当规模超过几千条才考虑向量检索。

---

## 失败记录的特殊价值

@Linsongrong1 的实践洞见：**把失败记录写进 Skill 比成功经验更有价值。**

> "比如 'CDP 远程 fill() 必须修 pointer-events' 这种踩坑，比成功经验更有价值。Agent 下次遇到同类问题直接跳过，不再重复试错。"

失败场景固化为 Skill 条目的模式：

```
# skill: frontend-cdp-gotchas

## CDP 远程 fill() 陷阱
问题：CDP 远程调用 fill() 时表单无响应
原因：pointer-events: none 阻止了事件
修复：先设置 pointer-events: auto 再调用 fill()
```

这是将[[feedback-flywheel]] 的故障信号转化为持久程序性记忆的最直接工程实现。

---

## 跨会话状态管理：HANDOFF.md 模式

在开新会话前，让 Agent 写一份 HANDOFF.md：

```markdown
## 当前进度
已完成：用户认证 API，正在处理：支付集成

## 尝试过的路径
- ❌ Stripe webhooks 签名验证：时钟同步问题，已放弃
- ✅ 轮询 + 幂等性 key：稳定可用

## 下一步
1. 完成 payment_intent 状态机
2. 写 webhook 重试逻辑
```

下一个 Agent 实例只读这个文件就能接着做，不依赖摘要算法的质量。

---

## 记忆系统的反模式

| 反模式 | 症状 | 修复方向 |
|--------|------|---------|
| 记忆不整合 | 长对话第 20 轮后决策质量下降 | 监控 token 占用，超阈值自动触发整合 |
| 准入门槛过低 | MEMORY.md 被重复陈词填满，信噪比下降 | 只记录"会改变未来行为"的洞察 |
| 摘要不可回退 | 关键上下文在摘要中丢失且无法恢复 | 摘要前归档原始消息 |
| 程序性记忆放入系统提示 | AGENTS.md 越来越长，关键规则被忽略 | 约定留提示，详细知识移入 Skills（按需加载）|

---

## 关联主题

- [[long-running-agent-state]] — 综合应用 wiki：本文的四种记忆类型 + HANDOFF.md + 时间加权压缩在长运行项目中的完整整合方案
- [[context-engineering]] — 上下文工程是记忆系统的理论基础；HANDOFF.md 是跨会话状态管理的具体模式
- [[agent-engineering-guide]] — 四种记忆类型框架和 OpenClaw 混合检索实现来源
- [[self-evolving-agent-case-study]] — yoyo 两层记忆架构（JSONL 归档 + 时间加权活跃上下文）的完整工程案例
- [[coding-agent-components]] — Raschka 的工作记忆 vs 完整记录双层设计
- [[effective-harnesses-long-running-agents]] — 长运行 Agent 的 feature_list.json 记忆外化模式
- [[skills-classification]] — 程序性记忆（Skills）的分类与按需加载机制
- [[harness-engineering-principles]] — SOUL.md + SKILL.md 两层架构：身份记忆（稳定）+ 程序性记忆（频繁迭代）
- [[feedback-flywheel]] — 失败信号转化为持久记忆条目（Skill）的团队级实践

---

## 来源

综合自：
- @HiTw93: *你不知道的 Agent：原理、架构与工程实践* (2026-03-19)
  - `raw/你不知道的 Agent：原理、架构与工程实践.md`
- @yuanhao: *yoyo Harness Introspection* (2026-04-13)
  - `raw/yoyo-harness-introspection/README.md`
- Sebastian Raschka: *Components of A Coding Agent* (2026-04-04)
  - `raw/Components of A Coding Agent.md`
- @Linsongrong1: 评论于 @hylarucoder 推文线程 (2026-04-12)
  - `raw/hylarucoder-harness-engineering-principles.md`
