# Agent Team 实战案例：三万行 Go 项目移植到 Rust

将 mihomo（Clash Meta，约 3 万行 Go 代理内核）移植为 Rust 的完整工程实践，作者使用 Claude Code 四角色 Agent Team（PM/Architect/Engineer/QA）、40 份 spec 文档、619 个测试函数，历时约 4 周完成 M0+M1 里程碑，最终产出 31,178 行 Rust 代码分布于 11 个 workspace crate。本文记录该项目在 Agent 协作机制、Harness 设计和效率优化方面的具体实践。

---

## 项目背景

- **源语言：** Go（mihomo/Clash Meta 代理内核）
- **目标语言：** Rust（mihomo-rust）
- **代码规模：** 31,178 行，117 个源文件，11 个 workspace crate
- **开发跨度：** ~4 周（2026-02-21 至 2026-04-12）
- **完成里程碑：** M0（正确性修复）+ M1（用户可用）

---

## Agent Team：四角色分工

项目使用四个差异化角色，对应不同模型，形成明确分工。

| 角色 | 模型 | 职责 |
|------|------|------|
| PM（项目经理） | Sonnet | 拥有路线图、排优先级、撰写里程碑退出标准、维护 roadmap.md |
| Architect（架构师） | Opus | 编写差距分析报告、ADR、做架构决策、审查技术方案 |
| Engineer（工程师） | Sonnet | 实现代码、编写测试、处理 CI 修复 |
| QA | Haiku | 编写测试计划、审查测试覆盖率、维护 CI 状态报告 |

**模型选择逻辑：** Opus 用于需要最强推理能力的架构决策；Sonnet 用于结构化执行任务（PM 和 Engineer）；Haiku 用于高度模板化的测试计划任务（成本低且充分）。

这与 [[multi-agent-patterns]] 中的"专家分工"模式完全吻合——不同认知复杂度的任务匹配不同能力与成本的模型。

---

## 信息流：文件系统作为共享状态

所有 Agent 通过文件系统传递状态，而非上下文传递。

```
docs/vision.md              ← PM 拥有，定义目标和非目标
docs/gap-analysis.md        ← Architect 产出，PM 消费
docs/roadmap.md             ← PM 拥有，引用 Architect 的分析
docs/adr/*.md               ← Architect 拥有，不可协商的架构决策
docs/specs/*.md             ← PM 拥有格式，Architect 审查技术内容
docs/specs/*-test-plan.md   ← QA 产出
docs/ci-status.md           ← QA 拥有
```

**关键原则：** ADR 决定架构（不可协商），spec 填充细节（可讨论），测试计划验证 spec。这个分层约束避免了 Agent 之间的决策循环——Engineer 遇到边界情况时有明确的上游文档可依据，无需每次暂停等待 Architect 裁决。

---

## 里程碑驱动开发

```
M0（正确性修复）    10 个小项：修复安全漏洞、接线遗漏、CI 缺口
M1（用户可用）      协议、传输层、规则、DNS、API 全面补齐
M2（性能优化）      基准测试、分配器审计（待完成）
M3（运维成熟）      热重载、OpenTelemetry、配置校验（待完成）
```

M0 和 M1 并行推进——M0 是小范围修复，Engineer 穿插完成，不阻塞 M1 主线。

---

## 案例：Transport Layer 开发流程（M1.A）

端到端展示四角色如何协作完成一个功能模块：

1. **Architect** 编写 ADR-0001：确定 `mihomo-transport` crate，定义 `Transport` trait 接口，做出 `Box<dyn Stream>` 决策
2. **PM** 将 ADR 翻译为路线图的四个有序任务（A-1 到 A-4），标注依赖关系
3. **Engineer** 按序实现：TLS 层 → WebSocket 层 → 手写 gRPC gun 帧 → HTTP/2 + HTTPUpgrade
4. **QA** 每步验证集成测试通过

一份 200 行的 `transport-layer.md` spec 驱动了整个 `mihomo-transport` crate 的代码实现。

---

## Spec 驱动开发（40 份文档）

每份 spec 遵循固定结构，使其成为 Agent 之间的接口协议：

1. **YAML schema** — 配置字段定义
2. **Struct shapes** — Rust 结构体字段和类型
3. **Error types** — 所有错误情况枚举
4. **Divergences table** — 与上游的分歧，引用对应 ADR
5. **Test plan** — 测试矩阵（独立文件）

这种格式的价值在于：Architect 定义类型签名，Engineer 实现，QA 根据 error types 生成测试用例——三个 Agent 对同一问题不会产生三种不同理解。最大的 spec 文档达 695 行。

---

## ADR-0002：上游分歧策略（二分类法）

Engineer 实现时频繁遇到 spec 未预见的边界情况。ADR-0002 提供了一套默认决策规则，无需每次请求 Architect 介入：

- **Class A（安全/隐私/路由意图相关）：** 硬错误，拒绝加载
- **Class B（性能/兼容性相关）：** 警告一次，继续运行

| 场景 | 上游行为 | mihomo-rust | 分类 |
|------|----------|-------------|------|
| VMess `cipher: zero` | 接受，明文传输 | 解析时报错 | A |
| `alterId > 0` | 废弃 MD5 密钥推导 | 警告，强制为 0 | B |
| sniffer peek IO 错误 | 静默跳过 | 记日志保留 metadata | A |
| `default-nameserver` 含 `tls://` | 接受，运行时 bootstrap 死循环 | 加载时报错 | A |

**工程价值：** 将"不确定选 Class A，在 PR 中标注"设为默认规则，大幅减少 Agent 阻塞等待裁决的情况。

---

## CLAUDE.md 设计原则（101 行）

项目的 CLAUDE.md 仅 101 行，但信息密度极高。三条核心原则：

**1. 只写不能从代码推断的信息**
不列文件路径（Agent 可用 Glob 找到）；写哪些 trait 是架构骨架、哪些测试需要外部依赖、构建命令的特殊参数。

**2. 写清楚扩展点**
"如何添加新协议"和"如何添加新规则类型"各三行，明确告知 Agent 需要修改哪三个文件。

**3. 不写过时的信息**
CLAUDE.md 不是变更日志；已落实到代码的决策不需要重复解释。

示例片段：
```markdown
## Build Commands
cargo build --release
cargo test --lib
cargo test --test trojan_integration   # embedded mock server
cargo test --test shadowsocks_integration  # requires ssserver

## Architecture
Listeners → Tunnel (routing) ←→ DNS Resolver → Rule Matching → Proxy Adapters

## Key Patterns
- ProxyAdapter trait — all protocols implement this
- Rule trait — all rule types implement this
```

这与 [[context-engineering]] 中"只放高价值信息"的原则高度一致。详见 [[harness-engineering-principles]] 中关于 CLAUDE.md 设计的讨论。

---

## Memory 系统：跨会话经验积累

项目保存了 7 条 memory，全部为 `feedback` 类型（对 Agent 行为的纠正），而非规范说明。

| Memory | 背景 | 效果 |
|--------|------|------|
| 不要在 router 上加 `CatchPanic` | Engineer 试图加 `tower::catch_panic`，但 QA 测试计划要求 panic 导致进程终止（soak test 可检测到） | 后续 Agent 不再重复此错误 |
| `tokio::time::pause()` 不虚拟化系统调用 | 仅影响 tokio 定时器，不影响实际 socket IO | 规避了后续 boring-tls 测试的同类陷阱 |
| 里程碑完成时必须重启所有 teammate | 经历整个里程碑讨论后上下文充满过时中间状态 | 在里程碑边界"重启"让 Agent 从干净文件系统重新开始 |

**不保存的内容：** 代码模式/约定（从代码推断更权威）、git 历史（`git log` 更准确）、调试方案（修复已在代码里）、临时任务状态（用 task 系统管理）。

"里程碑边界重启"是一个关键洞察：上下文污染是长期运行 Agent 团队的主要失效模式之一，见 [[long-running-agent-state]]。

---

## 效率优化：五条经验

### 1. 上下文窗口是最稀缺资源
CLAUDE.md 写清关键信息减少重复探索 + 里程碑边界重启清理过时状态 + 用文件系统传递状态而非上下文。参见 [[effective-harnesses-long-running-agents]]。

### 2. 文档是给 Agent 写的，不只是给人看的
- 用**表格**代替散文（Agent 解析表格效率更高）
- 引用**精确**（"参见 ADR-0001"比"参见之前的讨论"好）
- 状态**明确**（`completed` / `in-progress` / `blocked`）

### 3. Memory 要精简且可操作
只保存 7 条 feedback 类型的 memory。不保存可从代码推断的内容——代码本身是最准确的文档。参见 [[memory-system]]。

### 4. 测试是验证 Agent 工作质量的唯一可靠手段
619 个测试函数（408 同步 + 211 异步）+ 24 个集成测试套件 + Docker 化 TProxy 端到端测试 + MSRV 校验。没有测试基础设施，Agent 团队无法可靠运作。

### 5. 让 Agent 管理自己的状态文档
PM 维护 `ech-utls-status.md`（16 个 task 状态、owner、commit hash、关键决策）——既是 Agent 团队协作界面，也是人类审查速查表。

---

## 数字统计

| 指标 | 数值 |
|------|------|
| 总 Rust 代码量 | 31,178 行（117 个源文件） |
| Workspace crate | 11 个 |
| Git commits | 106 |
| Claude 直接 commit | 10（主要是 CI 修复和插件） |
| Spec 文档 | 40 份（最大 695 行） |
| 测试函数 | 619 个 |
| CI jobs | 5（lint / test / tproxy / msrv / macos） |
| 开发跨度 | ~4 周 |

---

## Agent Team 的适用场景

**适合：**
- 项目规模大到一个上下文窗口装不下
- 需要不同层次的决策（架构/项目管理/实现）
- 有明确的文档驱动流程
- 需要在里程碑之间保持一致性

**不适合：**
- 小型项目（< 5K 行），单 Agent 足够
- 探索性原型开发（结构化流程是负担）
- 没有测试基础设施的项目

---

## 来源

**来源：** maxlv（maxlv.net）— *用 Claude Code 将三万行 Go 项目移植到 Rust：Agent Team 实践与 Harness 效率优化* (2026-04-12)
URL：https://maxlv.net/blog/porting-mihomo-to-rust-with-claude/
原始文件：`raw/用 Claude Code 将三万行 Go 项目移植到 Rust：Agent Team 实践与 Harness 效率优化.md`

---

## 关联主题

- [[multi-agent-patterns]] — Agent 团队协作的通用架构模式
- [[harness-engineering]] — Harness 工程的整体框架
- [[harness-engineering-principles]] — CLAUDE.md 设计原则的更深入讨论
- [[effective-harnesses-long-running-agents]] — 长期运行 Agent 的上下文管理策略
- [[memory-system]] — Memory 设计：保存什么、不保存什么
- [[context-engineering]] — 上下文窗口作为稀缺资源的管理方法
- [[long-running-agent-state]] — 跨会话状态持久化与污染问题
- [[agent-first-engineering]] — 智能体优先的软件工程实践
- [[claude-code-worktree]] — Claude Code 的工作区隔离机制
