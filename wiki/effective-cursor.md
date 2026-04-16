# Effective Cursor：AI 辅助开发工程化实践

Effective Cursor 是 Cyronlee 团队基于 6 个月真实工程实践总结的 Cursor AI 辅助开发指南，通过六大模块帮助团队从入门到系统化。核心主题："任务拆分、设计在先、精确编码"，"AI 辅助开发，人类专注创新"。

> 注：虽然以 Cursor 为载体，本指南的核心原则（Rules 系统、上下文管理、工作流分层）对 Claude Code 等其他 Agent 工具同样适用。

---

## AI 友好的技术栈：八大特征

选择技术栈时考虑"对 AI 是否友好"，直接影响模型生成质量：

| 特征 | 理由 |
|------|------|
| 强类型/静态 Schema | 类型系统提供即时反馈，AI 代码可被立即验证而非运行时报错 |
| 声明式/语义化语法 | 声明式代码直接表达意图，比命令式更易理解和生成 |
| 简洁语法、高信息密度 | 更短的代码在 Token 限制内容纳更多逻辑 |
| 原子化/可组合设计 | 小型可复用组件更易组装，改善迭代 |
| 约定优于配置 | 隐式规则减少样板代码，让 AI 专注业务逻辑 |
| 快速反馈循环 | HMR <100ms、TypeScript <1s 支持 AI 快速迭代 |
| 人机双重可读性 | 自文档化代码帮助 AI 准确理解上下文 |
| 活跃社区 + 丰富训练数据 | 主流技术有大量训练样本，提高生成准确率 |

**推荐组合**：TypeScript + React + Tailwind + shadcn/ui

---

## Rules 系统：你与 AI 的契约

Rules 是 Cursor 中为 AI Agent 提供系统级指令的机制，对应 Claude Code 中的 CLAUDE.md + `.claude/rules/`。

### Rules 工作原理

Rules 内容会**前置到模型的上下文窗口**，在不同 AI 补全间提供持久一致的上下文。

**四种 Rules 类型**：

| 类型 | 存放位置 | 特点 |
|------|----------|------|
| Project Rules | `.cursor/rules` | 版本控制，项目专属，最佳实践 |
| User Rules | 个人设置 | 跨所有 Cursor 项目的个人偏好 |
| Team Rules | 企业级 | 团队标准 |
| AGENTS.md | 项目根目录 | 轻量级 Agent 指令 |

### Rules 六大最佳实践

1. **极度具体**：只写项目特有的强制规范（"用 AWS S3，桶名 xxx-avatars"），避免"使用 TypeScript"这类模糊描述
2. **保持简洁**：每条规则 1-3 行，文件总计不超过 200 行
3. **按文件拆分，精确匹配**：用 glob 限制范围，不让根 CLAUDE.md 承担所有差异
4. **提供具体示例**：包含 import 语句和代码示例，消除 AI 猜测
5. **增量迭代**：从 3-5 条关键规则开始，根据观察到的问题扩展
6. **启用工具链验证**：要求 `npm run lint` 和 `npm run build` 通过

**关键警告**："避免写'组件应该职责单一'……这类大模型已知的常识。"

### Rules 迭代节奏（三阶段）

- **阶段一**（脚手架完成后）：建立技术栈和目录结构后，立即编写全局规则
- **阶段二**（架构扩展时）：添加新架构层时，创建专用 Rules 文件
- **阶段三**（迭代开发中）：发现 AI 行为的重复模式时，补充规则

**推荐数量**：每个会话最多 3 条规则（1 全局 + 1-2 文件匹配），以"优化模型注意力"。

### Rules vs Skills 的关系（2026 年后）

| 维度 | Rules | Skills |
|------|-------|--------|
| 触发时机 | 对话开始时加载，始终存在 | 按需触发 |
| 适用内容 | 项目命令、代码风格、文件结构引用 | 详细的多步骤工作流 |
| 长度 | 简洁（<30 行） | 可以较长 |

**结论**：精简的 Rules + 全面的 Skills = 优化上下文窗口效率。两者是互补关系，不是替代关系。

---

## 四种工作模式

| 模式 | 占比 | 适用场景 |
|------|------|----------|
| **Manual Mode** | 10% | 细节调整、配置修改，传统手工编码 + AI 辅助 |
| **Direct Mode** | 32% | 快速验证、简单需求、Bug 修复 |
| **Document Mode** | 22% | 需求明确、有技术规划的复杂任务 |
| **Draft-Final Mode** | 36% | 复杂功能、陌生领域，AI 参与方案设计+代码实现 |

### Document Mode：设计在先，实现在后

核心流程：编写 `solution.md`（概述技术设计）→ 引用文档请求 AI 实现代码

相比 Direct Mode 的优势：更好格式（Markdown vs 聊天窗口）、可复用（模板可适配类似功能）、上下文保留、团队知识共享

### Draft-Final Mode（最高价值，36% 使用占比）

**三阶段流程**：
1. **草稿**：开发者编写粗糙的需求描述（不需要完美）
2. **方案**：AI 基于项目上下文完善为详细技术方案
3. **代码**：AI 按方案生成实现代码

**核心数据**：平均 **3 次 request** 即可完成一个复杂任务，在方案阶段发现问题显著降低返工成本。

**与 Document Mode 的区别**：Document Mode 由开发者手写完整方案；Draft-Final 让 AI 参与方案设计，适合技术方案不确定的情况。

---

## 上下文管理最佳实践

### 信息组织原则

**临时任务文档（specs/ 目录）**：
- `draft.md` — 初始需求
- `final.md` — 精炼的实现方案
- `api-spec.md` — 接口规范

**长期知识（docs/ 目录）**：架构文档、编码规范、API 约定、实现示例

**Memory 系统（.memory/ 目录）**：
```
.memory/
  README.md           # 使用协议（何时读取 memory）
  index.md            # 导航中心
  business-domain.md  # 核心概念和业务规则
  troubleshooting.md  # 已知问题和解决方案
```

**Rules vs Memory 边界**：
- Rules：编码规范和技术栈约定
- Memory：业务领域知识和故障排查历史

### 精准优先于数量

"避免一次引用过多文件，容易超出上下文限制"；优先提供类型定义；引用类似现有实现作为模式。

---

## 反馈与迭代指标

### 效能指标

| 指标 | 优秀 | 良好 | 需改进 |
|------|------|------|-------|
| 代码采纳率 | >80% | 60-80% | <60% |
| 开发效率提升 | 因任务类型而异 | UI: 100-200% | CRUD: 50-100% |

### 避免陷阱

- 唯指标论（代码行数、首次输出时间）
- 指标游戏
- 忽视上下文差异
- 过度收集（初期关注三个核心指标即可）

---

## 与 Harness 工程的关系

Effective Cursor 的核心概念与 [[harness-engineering]] 高度对应：

| Effective Cursor | Harness 工程 |
|-----------------|-------------|
| Rules 系统 | Guides（引导）|
| 四种工作模式 | 控制流设计 |
| Memory 系统 | 跨会话记忆 |
| 指标体系 | 评估方法论 |
| Draft-Final Mode | Plan Mode 思想 |

---

## 关联主题

- [[claude-code-architecture]] — Claude Code 的对应工程实践（Rules ↔ CLAUDE.md + rules/）
- [[harness-engineering]] — Harness 工程综合视角
- [[context-engineering]] — 上下文工程原理，Rules 和 Memory 的底层逻辑
- [[feedback-flywheel]] — 团队 AI 实践的反馈复利机制
- [[agent-evaluation]] — AI 编码工具的评估方法
- [[progressive-disclosure]] — Rules 常驻 + Skills 按需的设计正是渐进式披露原则在 IDE 层的实践；Rules vs Skills 边界的信息架构理论基础

---

## 来源

- Cyronlee 及团队: *Effective Cursor：AI 辅助开发工程化实践 Wiki* (2026-04-10 抓取，基于 6 个月真实团队实践)
  - `raw/effective-cursor.md`
  - GitHub 仓库：https://github.com/Cyronlee/effective-cursor
  - 文档站：https://effective-cursor.vercel.app/zh
  - 许可证：CC BY-NC-SA 4.0
