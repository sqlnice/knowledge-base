# Superpowers 技能库详解

Superpowers 是面向 Claude Code 的 Harness 层框架，通过 14 项技能（Skills）强制执行工程纪律。其核心原则：**即使只有 1% 的可能性认为某个技能适用，也必须调用它**。技能分为严格型（TDD、调试，必须逐字遵循）和灵活型（模式类，根据上下文调整），覆盖从需求探索到代码合并的完整开发生命周期。

**来源：** mickeylan - *Superpowers 技能库详解* (2026-03-02)
**链接：** https://mp.weixin.qq.com/s/GoQsIkhPRRdbrxSEa7vDlg

---

## 元技能：using-superpowers

**所有技能的总则**。定义何时、如何调用其他技能。

**触发条件：** 对话开始时，任何任务开始前。

**核心原则：**
- 技能检查优先于任何澄清问题
- 技能告诉你**如何**探索，而不是**是否**探索

**调用优先级：**
1. 流程技能优先（brainstorming、debugging）——决定如何处理任务
2. 实现技能其次（frontend-design、mcp-builder）——指导执行

**红线警示（这些想法意味着你在合理化，必须停止）：**
- "这只是个简单的问题"
- "我需要先了解更多上下文"
- "让我先探索代码库"
- "这个技能太 overkill 了"

---

## 14 项技能速查

| 技能 | 何时使用 | 产出 |
|------|---------|------|
| **using-superpowers** | 对话开始 | 加载正确技能 |
| **brainstorming** | 创建功能/修改行为 | 设计文档 |
| **systematic-debugging** | Bug/测试失败 | 根因分析 + 修复 |
| **test-driven-development** | 实现功能/bugfix | 测试 + 实现 |
| **writing-plans** | 多步骤任务 | 实现计划 |
| **executing-plans** | 执行计划（独立会话） | 完成的实现 |
| **subagent-driven-development** | 执行计划（同会话） | 完成的实现 |
| **verification-before-completion** | 声称完成前 | 验证证据 |
| **requesting-code-review** | 任务/功能完成 | 审查反馈 |
| **receiving-code-review** | 收到审查反馈 | 技术评估 |
| **finishing-a-development-branch** | 所有任务完成 | 合并/PR/清理 |
| **using-git-worktrees** | 需要隔离环境 | worktree |
| **dispatching-parallel-agents** | 多个独立问题 | 并行解决 |
| **writing-skills** | 创建/编辑技能 | SKILL.md |

---

## 关键技能详解

### brainstorming — 头脑风暴
**铁律：在没有展示设计并获得用户批准之前，禁止任何实现行为**

流程：
1. 探索项目上下文（文件、文档、最近提交）
2. 逐一提问澄清（目的/约束/成功标准）
3. 提出 2-3 个方案及权衡，推荐其一
4. 展示设计，获得用户批准
5. 写入设计文档（`docs/plans/YYYY-MM-DD-<主题>-design.md`）
6. 过渡到 writing-plans

---

### systematic-debugging — 系统化调试
**铁律：在尝试任何修复之前，必须找到根本原因**

四阶段：
1. **根本原因调查**：读错误信息 → 稳定复现 → 检查最近变更 → 收集证据 → 追踪数据流
2. **模式分析**：找到工作示例 → 对比参考实现 → 识别差异
3. **假设和测试**：单一假设 → 最小化测试 → 验证后才继续
4. **实现**：创建失败测试 → 单一修复 → 验证

**红线：** 连续 3 次修复失败后，停止并质疑架构。

---

### test-driven-development — TDD
**铁律：没有失败测试就不能写生产代码**

红-绿-重构循环：
```
RED（写失败测试）→ GREEN（写最小代码通过）→ REFACTOR（重构）
```

---

### verification-before-completion — 完成前验证
**铁律：没有新鲜验证证据就不能声称完成**

验证门函数：
1. 识别：什么命令能证明这个说法？
2. 运行：执行完整命令（新鲜、完整）
3. 读取：完整输出，检查退出码
4. 验证：输出是否证实说法？
5. 只有那时，才做出说法

**常见失败对比：**

| 说法 | 需要 | 不充分 |
|------|------|--------|
| 测试通过 | 测试命令输出：0 failures | 上次运行 |
| Linter 干净 | Linter 输出：0 errors | 部分检查 |
| Bug 修复 | 原始症状测试：pass | 代码改变 |

---

### writing-skills — 编写技能
**核心概念：编写技能就是将 TDD 应用于流程文档**

TDD 映射关系：
- 测试用例 → 带子代理的压力场景
- 生产代码 → 技能文档（SKILL.md）
- 测试失败 → 无技能时 Agent 违规（基线）
- 测试通过 → 有技能时 Agent 遵守

---

## 技能协作流程图

```
brainstorming（需求探索）
    ↓ 批准后
writing-plans（制定计划）
    ↓
using-git-worktrees（设置隔离环境）
    ↓
subagent-driven-development 或 executing-plans（实现）
    ↓ 每任务/每批
requesting-code-review（代码审查）
    ↓ 通过后
verification-before-completion（完成前验证）
    ↓ 完成
finishing-a-development-branch（清理）
```

---

## 与 Harness 框架的定位关系

Superpowers 属于 **Harness 层**（通过 hooks 强制执行，模型无法绕过），而非 Skill Pack 层（prompt 建议，模型可以忽略）：

- **brainstorming、TDD、debugging**：严格型，必须按流程执行
- **writing-plans、executing-plans**：提供结构和模板的流程骨架
- **verification-before-completion**：通过拦截 Agent 的完成声明进行强制验证

与 CE（Compound Engineering）的层次关系：Superpowers 管纪律，CE 管能力，两者互补。详见 [[compound-engineering]]。

---

## 关联主题

- [[compound-engineering]] — CE（Skill Pack 层）与 Superpowers（Harness 层）的定位对比；指令遵循是 Skill Pack 层的前提
- [[harness-engineering]] — Superpowers 的 hooks 机制是 Harness 工程中强制性控制流（配置面五：Hooks）的典型实现
- [[skill-issue-harness-engineering]] — HumanLayer 对 Skills 机制（渐进式披露）的系统介绍与本文 Superpowers 技能库形成实践对应
- [[agent-evaluation]] — verification-before-completion 和 requesting-code-review 是 Agent 自我评估框架的工程化实现
- [[agent-architecture]] — dispatching-parallel-agents 是并行化模式的标准实现；subagent-driven-development 是编排-工作者模式
- [[skills-classification]] — Anthropic 内部 9 种 Skills 类型分类，与本文 Superpowers 14 项技能形成互补（功能分类 vs 流程阶段分类）
