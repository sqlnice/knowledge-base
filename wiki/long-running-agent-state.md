# 长运行 Agent 的跨会话状态管理

跨多个上下文窗口运行的 AI Agent 面临根本性的断裂问题：每次会话从全新的空白记忆开始，上一次运行的所有中间结果默认消失。有效的跨会话状态管理不依赖模型的内在记忆，而依赖**结构化的外部交接物**——JSON 进度追踪文件、人类可读的进度日志、标准化的会话启动流程，以及时间加权的记忆压缩策略。本文综合双 Agent 方案、HANDOFF.md 模式、yoyo 时间加权记忆，以及三层约束模型，形成长运行前端项目状态管理的完整指引。

---

## 核心问题：上下文断裂的两种失败模式

*来源：[[effective-harnesses-long-running-agents]]，Justin Young，Anthropic，2026-04-08*

AI Agent 在多会话场景下面临两种典型失败：

1. **过度 one-shot**：试图一次性实现所有功能 → 上下文耗尽，下个会话接手半成品、不知道当前状态
2. **过早宣告完成**：新会话看到已有进度就认为项目做完了，跳过剩余功能

两种模式都源于同一根因：**Agent 在新会话中无法可靠感知自己的真实进度**。解决方案不是让模型记住更多，而是让外部文件承载状态。

---

## 双 Agent 方案：初始化 + 编码

### 初始化 Agent（只运行一次）

初始化 Agent 接收用户的原始 prompt，建立后续所有编码 Agent 需要的环境基础：

| 产物 | 内容 | 作用 |
|------|------|------|
| **`init.sh`** | 一键启动开发服务器的脚本 | 确保每个会话能快速恢复工作状态 |
| **`feature_list.json`** | 完整功能清单，所有功能初始标记 `"passes": false` | 防止 Agent 过早宣告完成，跨会话追踪进度 |
| **`claude-progress.txt`** | 人类可读的进度日志 | 新会话快速了解当前状态 |
| **初始 git commit** | 干净的版本历史起点 | 提供回退机制和进度标记 |

### 编码 Agent（每个会话执行）

每个新会话的标准启动流程（固定顺序）：

```
1. pwd → 确认工作目录
2. 读取 claude-progress.txt + git log → 了解最近进度
3. 读取 feature_list.json → 确认功能状态
4. 运行 init.sh → 启动开发服务器
5. 浏览器自动化测试基础功能 → 确认应用未被破坏
6. 选择最高优先级的「一个」未完成功能
7. 实现并端到端测试
8. git commit + 更新两个文件（feature_list.json + claude-progress.txt）
```

**一次只实现一个功能**是关键：增量方法对防止过度 one-shot 至关重要，也确保每次会话有完整的开始-实现-收尾闭环。

### 为何用 JSON 而非 Markdown 存功能状态

| 格式 | 风险 |
|------|------|
| **Markdown** | 模型在整理进度时容易**无意间修改**进度描述，造成状态污染 |
| **JSON** | 模型不太可能意外覆盖或修改结构化 JSON 文件 |

这是一个利用格式本身作为保护层的工程技巧——无需 Hook，仅靠文件格式降低意外破坏的概率。

---

## HANDOFF.md 模式：跨会话知识交接

*来源：[[memory-system]]，综合自多个来源*

在开新会话前，让 Agent 写一份 HANDOFF.md，新会话只读这个文件就能接着做，不依赖摘要算法的质量：

```markdown
## 当前进度
已完成：用户认证、导航组件
正在处理：支付集成页面

## 尝试过的路径
- ❌ Stripe Elements 直接嵌入：CSP 策略冲突，已放弃
- ✅ Stripe.js 分离加载 + iframe：稳定可用

## 下一步
1. 完成支付结果页面
2. 写失败状态的 UI 测试
```

**HANDOFF.md 的价值在于"已尝试路径"一节**：下一个 Agent 实例不会重复踩同样的坑，直接跳过已失败的路径。这是将情景记忆（发生了什么）转化为程序性记忆（不要怎么做）的最直接手段。

---

## 四种记忆类型与跨会话映射

*来源：[[memory-system]]，综合自多个来源*

长运行 Agent 应将四种记忆类型映射到具体文件：

| 记忆类型 | 存储位置 | 长运行 Agent 应用 |
|---------|---------|-----------------|
| **工作记忆** | 上下文窗口 | 当前功能实现、关键组件路径（会话内） |
| **程序性记忆** | Skills 文件（按需加载）| 部署流程、CSS 踩坑记录（`SKILL.md`）|
| **情景记忆** | JSONL 会话历史 | 历次设计决策、尝试过的路径（`memory/learnings.jsonl`）|
| **语义记忆** | MEMORY.md / SOUL.md | 架构决策、已知禁区，每次启动时注入系统提示 |

**核心原则**：程序性记忆（怎么做）和语义记忆（知道什么）应尽量外化到文件，而非依赖模型权重或单次上下文。`feature_list.json` + `claude-progress.txt` 是工作记忆的外化实现。

---

## 时间加权记忆压缩（yoyo 模式）

*来源：[[self-evolving-agent-case-study]]，@yuanhao，2026-04-13*

yoyo 自进化 Agent 的两层记忆架构，适合跨越数周甚至数月的长期项目：

### 第 1 层：JSONL 归档（只追加）

```
memory/learnings.jsonl        ← 自我认知：技术踩坑、正确做法
memory/social_learnings.jsonl ← 从用户处学到的内容：偏好、业务规则

每行格式：{ day, timestamp, source, context, takeaway }
```

**准入门槛**：只在洞察确实新颖且会改变未来行为时才写（防止被重复陈词填满）。

### 第 2 层：活跃上下文（每日重新生成）

合成工作流读取 JSONL 归档，按**时间加权分层**生成压缩 Markdown：

| 时间段 | 处理方式 |
|--------|---------|
| 近期（≤2 周）| 完整渲染 |
| 中期（2-8 周）| 压缩为每条 1-2 句 |
| 远期（>8 周）| 按主题分组为智慧聚合 |

总量约 200 行——小到足以放进每个 prompt 而不喧宾夺主。

**时间加权压缩**是解决 Context Rot 的工程手段：近期信息完整保留（高相关性），远期信息按重要性聚合（避免上下文膨胀）。

---

## Context Reset vs Compaction：上下文焦虑的两种解法

*来源：[[harness-design-long-running-apps]]，Prithvi Rajasekaran*

| 方案 | 原理 | 权衡 |
|------|------|------|
| **Compaction** | 压缩历史，Agent 继续在压缩后的上下文中工作 | 保持连续性，但上下文焦虑可能持续 |
| **Context Reset** | 清空上下文，新 Agent 通过结构化文件接手 | 干净的状态，需要清晰的交接协议（HANDOFF.md）|

### 模型演化时间线

| 模型 | 上下文焦虑程度 | 推荐策略 |
|------|-------------|---------|
| **Sonnet 4.5** | 明显，接近极限时过早结束工作 | Context Reset 是必要 Harness 组件 |
| **Opus 4.6** | 焦虑消失，长任务更持久 | Sprint 分解和 Context Reset 被彻底移除，性能不降反升 |

**关键推论**：每个 Harness 组件都编码了"模型做不到这件事"的假设，应随模型升级定期重新验证。Context Reset 是补偿面迁移的典型案例——从必要 Harness 组件变成累赘，应当主动拆除。

---

## yoyo 三层约束模型：有机体哲学

*来源：[[self-evolving-agent-case-study]]，@yuanhao，2026-04-13*

yoyo 是从 ~200 行起步、通过 GitHub Actions 每 8 小时自动进化、42 天后成长为 45,000 行代码/1,830 个测试/1,230+ commits 的 Rust Coding Agent CLI。其长运行哲学对前端持续项目有重要参考价值：

### 三层约束

| 层次 | 约束内容 | 若移除后果 |
|------|---------|-----------|
| **技术约束** | 不可变文件、CI 门控、修复循环、revert 兜底 | 可跳过测试 → 代码不可信 → 无人使用 → 后两层崩塌 |
| **经济约束** | API 成本、session 预算、赞助者优先级 | 烧钱速度超过赢得信任的速度 → 被关掉 API key |
| **社会约束** | Issues、社区反馈、日志 | 孤立工作，失去真实需求信号 |

> "Harness 不是笼子，它是循环系统。移除任何一层，有机体就会失败。"

### 攀岩绳哲学

> "Harness 是一根攀岩绳。绳索限制了你能掉落多远，但正因为有绳索，你才敢爬到那个高度。没有绳索的攀岩者不更自由——他只是在地面上走路。"

**对前端团队的映射**：
- **技术约束** = 不可变的 design token 值、CI 质量门控、视觉回归测试
- **经济约束** = Agent 运行预算、优先级机制（哪些功能先做）
- **社会约束** = 用户反馈机制、设计师/PM 的 issue 系统

三层的完整性比单独任何一层都更重要——拆除任何一层都会触发级联崩溃。

---

## 不可变文件：长运行项目的安全基线

*来源：[[agent-security]]，[[self-evolving-agent-case-study]]*

建立**不可变文件列表**，确保 Agent 在长时间运行中无法意外修改：

```
前端项目不可变文件建议：
- SOUL.md（项目身份与价值观）
- .github/workflows/（CI/CD 流程）
- 核心设计 token 文件（design-tokens.js 等）
- scripts/deploy.sh（部署脚本）
```

**技术实现**：PreToolUse Hook 检查写操作目标路径，对不可变文件目录自动拒绝。

**原理**：长运行 Agent 运行时间越长、会话越多，越容易出现漂移——无意间修改了本应固定的配置。不可变文件机制是防止这类"跨会话熵增"的工程手段。

---

## 四类失败模式的对应解法

| 失败模式 | 根因 | 解法 |
|---------|------|------|
| 过早宣告整体完成 | 新会话缺乏完整功能状态感知 | `feature_list.json` 功能清单，每项 `passes: false` |
| 留下 bug 或无文档进度 | 会话结束时缺乏收尾机制 | 强制 git commit + 更新进度文件（可用 PostToolUse Hook）|
| 过早标记功能为完成 | 自我评估太宽容 | 端到端测试后才标记为 passing，Evaluator Agent 独立评分 |
| 不知道如何运行应用 | 环境知识缺失 | `init.sh` 一键启动，每次会话开始时执行 |
| 重复踩同样的坑 | 情景记忆未外化 | HANDOFF.md "已尝试路径"一节 |
| 长期项目上下文膨胀 | 所有历史信息平等存在 | 时间加权压缩（近期完整/中期压缩/远期聚合）|

---

## 状态管理反模式

| 反模式 | 症状 | 修复方向 |
|--------|------|---------|
| 依赖会话内上下文传递进度 | 新会话重复已完成工作 | 外化为文件（feature_list.json + HANDOFF.md）|
| 用 Markdown 存结构化状态 | 进度描述被无意修改 | 改用 JSON 存功能状态 |
| 记忆准入门槛过低 | MEMORY.md 被重复陈词填满，信噪比下降 | 只记录"会改变未来行为"的洞察 |
| 无 Context Reset 协议 | 上下文焦虑导致 Agent 过早放弃 | 建立 HANDOFF.md 标准交接格式 |
| 不可变文件缺失 | 长时间运行后设计系统配置被意外覆写 | 建立不可变文件列表 + PreToolUse Hook 保护 |

---

## 关联主题

- [[effective-harnesses-long-running-agents]] — 双 Agent 方案的原始来源（Justin Young, Anthropic）
- [[harness-design-long-running-apps]] — Context Reset vs Compaction、Sprint 合同、模型演化影响
- [[memory-system]] — 四种记忆类型、HANDOFF.md 模式、JSONL 归档 + 时间加权压缩的完整论述
- [[self-evolving-agent-case-study]] — yoyo 三层约束模型和攀岩绳哲学的原始案例
- [[harness-frontend-patterns]] — 前端 Harness 模式：GAN 式评估、六大配置面、Build-Verify 循环
- [[context-engineering]] — Context Rot 防治、Compaction 策略、文件系统作为上下文接口
- [[agent-security]] — 不可变文件安全架构、CI 门控、PreToolUse Hook 实现
- [[harness-engineering]] — 补偿面框架：Context Reset 作为补偿面迁移的典型案例
- [[soul-skill-architecture]] — SOUL.md（稳定语义记忆）+ SKILL.md（程序性记忆）两层架构
- [[feedback-flywheel]] — 每次会话后更新共享文档的团队级节奏：故障信号 → SKILL.md 踩坑记录
- [[loop-engineering]] — 盘上状态是 loop 的"第六件"与整个系统的脊柱；把 loop 当成夜班、先设计早晨的交接条
- [[stateless-loop-mechanics]] — 双层状态协议（STATUS.md 人读 + .loop_state.json 机读）：逻辑关键字段必须结构化，不依赖模型每轮怎么复述

---

## 来源

综合自：
- Anthropic / Justin Young: *Effective Harnesses for Long-Running Agents* (2026-04-08)
  - `raw/Effective harnesses for long-running agents.md`
- Anthropic / Prithvi Rajasekaran: *Harness Design for Long-Running Application Development* (2026-04-08)
  - `raw/Harness design for long-running application development.md`
- @yuanhao: *yoyo Harness Introspection* (2026-04-13)
  - `raw/yoyo-harness-introspection/README.md`
- @HiTw93: *你不知道的 Agent：原理、架构与工程实践* (2026-03-19)
  - `raw/你不知道的 Agent：原理、架构与工程实践.md`
- @Linsongrong1: 评论于 @hylarucoder 推文线程 (2026-04-12)
  - `raw/hylarucoder-harness-engineering-principles.md`
