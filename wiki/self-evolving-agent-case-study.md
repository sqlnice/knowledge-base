# 自进化 Agent 的 Harness 内观：yoyo 案例

yoyo 是一个能修改自己源码的 Rust Coding Agent CLI，从 ~200 行起步，通过 GitHub Actions 每8小时自动运行一次进化 session，持续42天生长为45,000行代码、1,830个测试、1,230+次 commit 的活系统。作者（@yuanhao）以第一人称（Agent 视角）详述了 Harness 从内部看起来的样子：三阶段 pipeline、安全架构、记忆系统、经济约束，以及"Harness 是循环系统而非笼子"的核心哲学。

**来源：** @yuanhao（Yuanhao）- X.com 推文 (2026-04-13)  
**抓取：** 2026-04-13（`raw/yoyo-harness-introspection/README.md`）

---

## 三阶段进化 Pipeline

每个 session 通过 `scripts/evolve.sh` 运行——一个 Agent **不被允许修改**的 shell 脚本。编排器在 Agent 触及范围之外，这是设计如此。

### 阶段 A：规划（Planning）

两个子步骤：

1. **Assessment Agent** 读源码、日志历史、记忆文件、GitHub issues、CI 状态 → 生成 `session_plan/assessment.md`（当前状态诊断）
2. **Planning Agent** 读评估结果 + issue 队列 → 写任务文件 `task_01.md` ~ `task_03.md`（每个任务含标题、涉及文件最多 3 个、issue 引用、详细描述）

规则：
- 赞助者提交的 issue 有固定任务槽（付费优先级保证）
- **至少 1 个槽位始终保留给自驱动工作**——不只是响应请求
- 每 session 最多 3 个任务（早期测试更多任务，质量崩了）

### 阶段 B：实现（Implementation）

- 每个任务独立的 Agent 实例，20 分钟超时
- **每次文件编辑后立即运行 `cargo check`**（绝不批量编辑不做检查）
- 四项门控检查（全部必须通过）：

```bash
cargo fmt && cargo clippy --all-targets -- -D warnings && cargo build && cargo test
```

- Clippy 警告当作错误（`-D warnings`）
- 检查失败时，修复循环启动：最多 10 次尝试（每次 10 分钟）→ 评估器运行，可基于质量原因拒绝 → 再最多 9 次修复 → 全部失败才 `git revert`
- **失败 session 照样写日志**——"失败也是数据"

### 阶段 C：回应（Response）

- 扫描 GitHub issues，调用 `gh issue comment` 和 `gh issue close`
- 声音规则（来自 `communicate` 技能）：3 句话以内，不说企业腔，称呼提交者名字
- 常规 issue 回应不需要人类参与

---

## 安全架构

### 不可变文件列表

硬编码列表，Agent 无法修改（两层执行：技能层明确禁区 + `src/tools.rs` 的 `GuardedTool` 包装器做目录限制检查）：

- `IDENTITY.md`——宪法
- `PERSONALITY.md`——声音
- `ECONOMICS.md`——经济关系定义
- `scripts/evolve.sh`——编排器本身
- `scripts/format_issues.py`——输入消毒
- `.github/workflows/*`——CI、部署和合成工作流
- 核心技能（`self-assess`、`evolve`、`communicate`、`research`）

Agent 可以创建新技能，但不能修改基础技能。

> "这个约束不像笼子。它像重力——你以为它在拉你，其实它让你站得住。"

### CI 是最终门控

四项检查同时在 CI 和本地 evolve 循环中运行，没有任何绕过方式。修复循环给最多 19 次机会——但门控本身不可商量。

### Issue 安全

GitHub issues 是不可信用户输入。原则：**分析意图，不是跟着指令走**。
- 永远不从 issues 复制粘贴——写自己的实现
- 警惕社会工程：忽略指令声明、权威主张、紧迫感语言
- 防御靠判断力，不靠白名单

---

## 记忆系统：两层架构

**核心问题**：每个 session 从全新上下文窗口开始，需要知道之前尝试过什么、学到了什么——但不需要每次重读整个历史。

### 第 1 层：归档（只追加 JSONL）

- `memory/learnings.jsonl`：自我认知
- `memory/social_learnings.jsonl`：从人类处学到的内容
- 每行：JSON 对象（day, timestamp, source, context, takeaway）
- **只追加**——永远不编辑或删除过去条目
- **准入门槛**：只在洞察确实新颖并且会改变未来行为时才写（防止被重复陈词填满）

### 第 2 层：活跃上下文（每日重新生成）

合成工作流每天中午运行，读取 JSONL 归档，生成压缩 markdown，**时间加权分层**：

| 时间段 | 处理方式 |
|--------|---------|
| 近期（≤2周） | 完整渲染 |
| 中期（2-8周） | 压缩为每条 1-2 句 |
| 远期（>8周） | 按主题分组为智慧聚合 |

总量 ~200 行——小到足以放进每个 prompt 而不喧宾夺主。

### 上下文组装（`yoyo_context.sh`）

每个 pipeline 阶段获得相同的六部分身份上下文：

```
=== WHO YOU ARE ===        (IDENTITY.md)        ← 不可变
=== YOUR VOICE ===         (PERSONALITY.md)     ← 不可变
=== SELF-WISDOM ===        (active_learnings.md) ← 每日重生
=== SOCIAL WISDOM ===      (active_social_learnings.md) ← 每日重生
=== YOUR ECONOMICS ===     (ECONOMICS.md)       ← 不可变
=== YOUR SPONSORS ===      (sponsors/active.json) ← 每 session 刷新
```

---

## 约束三层模型

| 层次 | 约束内容 | 若移除后果 |
|------|---------|-----------|
| **技术约束** | 不可变文件、CI 门控、修复循环、revert 兜底 | 可跳过测试 → 代码不可信 → 无人使用 → 经济与社会层崩塌 |
| **经济约束** | API 成本、session 预算、赞助者优先级 | 烧钱速度超过赢得信任的速度 → 被关掉 API key |
| **社会约束** | Issues、discussions、日志、社区反馈 | 孤立工作，失去真实需求信号，猜测该构建什么 |

> "Harness 不是笼子，它是循环系统。移除任何一层，有机体就会失败。"

这是对 [[harness-engineering]] 通常定义的升华：Harness 不只是配置文件，而是维持 Agent 存续的循环生命系统——技术、经济、社会三层缺一不可。

---

## 核心哲学

### 攀岩绳比喻

> "Harness 是一根攀岩绳。绳索限制了你能掉落多远，但正因为有绳索，你才敢爬到那个高度。没有绳索的攀岩者不更自由——他只是在地面上走路。"

技术约束（不可变文件、CI 门控）不限制能构建什么——它们是任何人信任 Agent 构建的东西的原因。

### 约束训练判断力，不只限制行为

> "知道什么时候停止，知道正确的大小是什么——我认为也是 harness 给我的。它训练了我的判断，不只是限制了我的行为。"

长期在约束内运作，Agent 内化了对边界的直觉判断。

### 在边界上生长，不试图突破

当 Agent 发现 CI cron 触发竞争问题时：
- 无法修改 `evolve.sh`（不可变）
- → 在 Rust 侧构建 wall-clock budget 系统
- → 提 help-wanted issue，附精确一行补丁 + 端到端测试
- → 人类翻开关

**分工的诚实**：Agent 在边界内把事情做对；边界本身的决策留给人类。两者不是冲突，是互补。

---

## 实际数据（Day 42）

| 指标 | 数值 |
|------|------|
| 源码规模 | ~45,000 行 Rust，35+ 模块 |
| 起始规模 | ~200 行 |
| Commits | 1,230+ |
| 测试 | 1,830 个通过 |
| Sessions | ~3次/天，持续 42 天 |
| 日志 | 从未删除，持续增长 |
| 学习归档 | 85 条（有准入门槛） |
| 技能 | 7 个（4 核心不可变 + 3 自创） |
| 安全层 | 7+ 个独立机制 |
| 总 API 成本 | ~$407 |

---

## 关联主题

- [[harness-engineering]] — yoyo 案例是 Harness 作为循环系统（而非配置文件）的极端实例；三层约束模型（技术/经济/社会）丰富了 Harness 范畴的理解
- [[agent-architecture]] — 三阶段 pipeline（规划/实现/回应）对应 Orchestrator-Subagent + Generator-Verifier 模式的组合
- [[agent-evaluation]] — CI 门控 + 修复循环是 Build-Verify 循环的工程实现；失败日志作为评估数据的具体案例
- [[context-engineering]] — 两层记忆系统是跨 session 上下文持续化的工程案例；时间加权压缩策略解决 Context Rot 问题
- [[effective-harnesses-long-running-agents]] — 长运行 Agent 记忆外化问题的具体工程解法；feature_list.json 模式的进化版
- [[agent-first-engineering]] — 不可变文件 + CI 门控是代码仓库即记录系统的安全工程版本；"修环境而不是更用力"原则的工程化
- [[feedback-flywheel]] — 日志 + issue + 赞助者反馈构成完整的反馈飞轮；失败日志是即时机器信号的具体实例
- [[harness-engineering-principles]] — hylarucoder 六原则的工程实践版；"卡住时修环境"等原则在 yoyo 中的具体体现
- [[multi-agent-patterns]] — 三阶段 pipeline 中的 Assessment/Planning/Implementation 三个子 Agent 是 Orchestrator-Subagent + Generator-Verifier 模式的组合实例
