---
title: "Superpowers 技能库详解"
source: "https://mp.weixin.qq.com/s/GoQsIkhPRRdbrxSEa7vDlg?scene=1"
author:
  - "[[mickeylan]]"
published:
created: 2026-04-08
description: "本文档详解 superpowers 技能库 14 项技能，涵盖调用原则、头脑风暴、调试、开发、审查等全流程，附协作关系与速查表。"
tags:
  - "clippings"
---
原创 mickeylan *2026年3月2日 08:31*

> 字数 3562，阅读大约需 18 分钟

## 目录

1. 1\. using-superpowers - 技能调用总则
2. 2\. brainstorming - 头脑风暴
3. 3\. systematic-debugging - 系统化调试
4. 4\. test-driven-development - 测试驱动开发
5. 5\. writing-plans - 编写实现计划
6. 6\. executing-plans - 执行实现计划
7. 7\. subagent-driven-development - 子代理驱动开发
8. 8\. verification-before-completion - 完成前验证
9. 9\. requesting-code-review - 请求代码审查
10. 10\. receiving-code-review - 接收代码审查
11. 11\. finishing-a-development-branch - 完成开发分支
12. 12\. using-git-worktrees - 使用 Git Worktree
13. 13\. dispatching-parallel-agents - 并行调度代理
14. 14\. writing-skills - 编写技能
	![图片](https://mmbiz.qpic.cn/mmbiz_png/Gl1Lw6HnBMwDIBHFeriaCs4DD3anDrvsDZCWpFnyydK6Ts1ZfGnHl8LgtcSLYsPld3UlpJhD4qYFeKeiaNeOhibo9PaGzVCRTfc9CFODj2hA4U/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

---

## 1\. using-superpowers - 技能调用总则

### 作用

**所有技能的元技能** - 定义何时、如何调用其他技能。

### 触发条件

- • 对话开始时
- • 任何任务开始前

### 核心原则

- • **即使只有 1% 的可能性认为某个技能适用，也必须调用它**
- • 技能检查优先于任何澄清问题
- • 技能会告诉你 **如何** 探索，而不是 **是否** 探索

### 技能优先级

1. 1\. **流程技能优先** (brainstorming, debugging) - 决定如何处理任务
2. 2\. **实现技能其次** (frontend-design, mcp-builder) - 指导执行

### 技能类型

- • **严格型** (TDD, debugging): 必须严格遵守
- • **灵活型** (patterns): 根据上下文调整

### 红线警示

以下想法意味着你在合理化，必须停止并检查技能：

- • "这只是个简单的问题"
- • "我需要先了解更多上下文"
- • "让我先探索代码库"
- • "这个技能太overkill了"

---

## 2\. brainstorming - 头脑风暴

### 作用

将想法转化为完整的设计规范，通过协作对话完成。

### 触发条件

- • 创建新功能
- • 构建组件
- • 添加功能
- • 修改行为

### 铁律

**在没有展示设计并获得用户批准之前，禁止任何实现行为**

### 流程

1. 1\. **探索项目上下文** - 检查文件、文档、最近提交
2. 2\. **提问澄清** - 逐一提问，理解目的/约束/成功标准
3. 3\. **提出方案** - 2-3 个方案及权衡，推荐其一
4. 4\. **展示设计** - 分阶段展示，获得用户批准
5. 5\. **写入设计文档** - 保存到 `docs/plans/YYYY-MM-DD-<主题>-design.md`
6. 6\. **过渡到实现** - 调用 writing-plans 技能

### 关键原则

- • 一次只问一个问题
- • 优先使用选择题
- • YAGNI 原则 (不需要就不加)
- • 增量验证

---

## 3\. systematic-debugging - 系统化调试

### 作用

遇到任何 bug、测试失败或意外行为时使用，在提出修复之前进行系统化分析。

### 核心原则

**在尝试任何修复之前，必须找到根本原因**

### 四个阶段

#### Phase 1: 根本原因调查

1. 1\. 仔细阅读错误信息
2. 2\. 稳定复现问题
3. 3\. 检查最近变更
4. 4\. 收集多组件系统证据
5. 5\. 追踪数据流

#### Phase 2: 模式分析

1. 1\. 找到工作示例
2. 2\. 对比参考实现
3. 3\. 识别差异
4. 4\. 理解依赖

#### Phase 3: 假设和测试

1. 1\. 形成单一假设
2. 2\. 最小化测试
3. 3\. 验证后再继续

#### Phase 4: 实现

1. 1\. 创建失败测试用例
2. 2\. 实现单一修复
3. 3\. 验证修复

### 红线警示

- • "先快速修复，以后调查"
- • "试试改 X 看看是否有效"
- • "添加多个修改，运行测试"
- • **连续 3 次修复失败后：停止并质疑架构**

---

## 4\. test-driven-development - 测试驱动开发

### 作用

实现任何功能或 bugfix 时，在写实现代码之前使用。

### 铁律

**没有失败测试就不能写生产代码**

### 红-绿-重构循环

```
RED → 写失败测试 → GREEN → 写最小代码通过测试 → REFACTOR → 重构
```

### RED - 写失败测试

- • 一个行为
- • 清晰命名
- • 使用真实代码（避免 mock，除非不可避免）

### GREEN - 最小代码

- • 只写让测试通过的最简单代码
- • 不添加功能
- • 不重构其他代码

### REFACTOR - 重构

- • 只在绿色之后
- • 移除重复
- • 改善命名
- • 提取辅助函数

### 验证清单

- •每个新函数/方法都有测试
- •实现前看到每个测试失败
- •每个测试失败原因符合预期
- •所有测试通过
- •输出干净（无错误、警告）

---

## 5\. writing-plans - 编写实现计划

### 作用

当有需求规格或多项任务时，在接触代码之前编写详细的实现计划。

### 触发条件

- • brainstorming 阶段完成后
- • 需要将设计转化为可执行计划

### 计划文档结构

```
# [功能名] 实现计划

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**目标:** [一句话描述构建内容]

**架构:** [2-3 句方法说明]

**技术栈:** [关键技术和库]

---

### Task N: [组件名]

**文件:**
- 创建: \`exact/path/to/file.py\`
- 修改: \`exact/path/to/existing.py:123-145\`
- 测试: \`tests/exact/path/to/test.py\`

**Step 1: 写失败测试**
\`\`\`python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

**Step 2: 运行测试验证失败**  
运行: `pytest tests/path/test.py::test_name -v`  
预期: FAIL with "function not defined"

**Step 3: 写最小实现**

```
def function(input):
    return expected
```

**Step 4: 运行测试验证通过**  
...

**Step 5: 提交**

```
### 任务粒度
每个步骤应该是 2-5 分钟的操作：
- "写失败测试" - 一步
- "运行确保失败" - 一步
- "实现最小代码让测试通过" - 一步

### 执行交接
完成后提供两种执行选择：
1. **子驱动开发 (本会话)** - 每个任务派遣新子代理
2. **并行会话** - 新会话使用 executing-plans

---

## 6. executing-plans - 执行实现计划

### 作用
在单独会话中执行已编写的实现计划，带有审查检查点。

### 流程
1. **加载和审查计划** - 阅读计划，识别问题
2. **执行批次** - 默认前 3 个任务
3. **报告** - 展示实现内容和验证输出
4. **继续** - 根据反馈应用更改或执行下一批
5. **完成开发** - 使用 finishing-a-development-branch 技能

### 关键原则
- 批次执行，默认 3 个任务
- 每步后报告，等待反馈
- 遇到阻碍立即停止询问

### 所需技能
- **using-git-worktrees** - 必须：设置隔离工作区
- **writing-plans** - 创建本技能执行的计划
- **finishing-a-development-branch** - 完成所有任务后清理

---

## 7. subagent-driven-development - 子代理驱动开发

### 作用
在当前会话中执行具有独立任务的实现计划。

### 特点
- 同一会话（无上下文切换）
- 每个任务一个新子代理（无上下文污染）
- 两阶段审查：规格合规性 → 代码质量
- 快速迭代

### 流程（每个任务）
1. 派遣实现子代理
2. 实现子代理实现、测试、提交、自审
3. 派遣规格审查子代理
4. 规格审查确认合规？
5. 派遣代码质量审查子代理
6. 代码质量审查通过？
7. 标记任务完成

### 所需技能
- **using-git-worktrees** - 必须：设置隔离工作区
- **writing-plans** - 创建计划
- **requesting-code-review** - 代码审查模板
- **finishing-a-development-branch** - 完成后清理

---

## 8. verification-before-completion - 完成前验证

### 作用
在声称工作完成、修复或通过之前，在提交或创建 PR 之前使用。

### 铁律
**没有新鲜验证证据就不能声称完成**

### 验证门函数
```

在声称任何状态或表达满意之前：

1. 1\. 识别：什么命令证明这个说法？
2. 2\. 运行：执行完整命令（新鲜、完整）
3. 3\. 读取：完整输出，检查退出码，统计失败数
4. 4\. 验证：输出是否证实说法？
- • 如果否：提供实际状态和证据
	- • 如果是：提供说法和证据
6. 5\. 只有那时：做出说法
```
### 常见失败

| 说法 | 需要 | 不充分 |
|-----|------|--------|
| 测试通过 | 测试命令输出：0 failures | 上次运行 |
| Linter 干净 | Linter 输出：0 errors | 部分检查 |
| 构建成功 | 构建命令：exit 0 | Linter 通过 |
| Bug 修复 | 原始症状测试：pass | 代码改变 |

### 红线
- 使用 "should"、"probably"、"seems to"
- 验证前表达满意
- 信任代理成功报告

---

## 9. requesting-code-review - 请求代码审查

### 作用
完成任务、实现主要功能或合并前验证工作是否符合要求。

### 触发时机
**必须：**
- 子驱动开发中每个任务后
- 主要功能完成后
- 合并到 main 前

**可选但有价值：**
- 遇到困难时（新视角）
- 重构前（基线检查）
- 复杂 bug 修复后

### 流程
1. 获取 git SHA
2. 派遣 code-reviewer 子代理
3. 处理反馈：
   - 立即修复 Critical 问题
   - 继续前修复 Important 问题
   - 记录 Minor 问题供后续

### 反馈处理
- 修复正确的问题
- 如果审查者错了，推回去（带技术理由）

---

## 10. receiving-code-review - 接收代码审查

### 作用
接收代码审查反馈时，在实现建议之前使用，特别是反馈不清晰或技术上存疑时。

### 核心原则
**验证后再实现。提问而不是假设。技术正确性优先于社交舒适。**

### 响应模式
```

收到代码审查反馈时：

1. 1\. 阅读：完整反馈，不要反应
2. 2\. 理解：用自己话重述要求（或提问）
3. 3\. 验证：对照代码库现实检查
4. 4\. 评估：技术上对这个代码库正确吗？
5. 5\. 响应：技术确认或合理反驳
6. 6\. 实现：一次一个，测试每个
```
### 禁止的响应
- "你说得对极了！"
- "好观点！"
- "我现在就实现"

### 正确的响应
- 重述技术要求
- 提问澄清
- 用技术理由反驳

### YAGNI 检查
如果审查者建议"正确实现"：
- grep 代码库实际使用情况
- 如果未使用："这个端点没人调用。移除它（YAGNI）？"

---

## 11. finishing-a-development-branch - 完成开发分支

### 作用
实现完成、所有测试通过后，决定如何集成工作。

### 流程

#### Step 1: 验证测试
运行项目测试套件，确认通过。

#### Step 2: 确定基础分支
查找分支起点。

#### Step 3: 展示选项
提供 4 个精确选项：
1. 本地合并回基础分支
2. 推送并创建 Pull Request
3. 保持分支（稍后处理）
4. 丢弃工作

#### Step 4: 执行选择
根据选择执行相应操作。

#### Step 5: 清理 Worktree
- 选项 1、4: 清理 worktree
- 选项 2: 保持 worktree
- 选项 3: 保持一切

### 所需技能
- **using-git-worktrees** - 清理该技能创建的工作区

---

## 12. using-git-worktrees - 使用 Git Worktree

### 作用
开始需要与当前工作区隔离的功能工作或执行实现计划之前，创建隔离的 git worktree。

### 目录选择优先级
1. 检查现有目录 (\`.worktrees\` 或 \`worktrees\`)
2. 检查 CLAUDE.md 偏好
3. 询问用户

### 安全验证
对于项目本地目录，**必须验证目录被忽略**：
\`\`\`bash
git check-ignore -q .worktrees
```

如果未忽略：添加到.gitignore 并提交。

### 创建步骤

1. 1\. 检测项目名
2. 2\. 创建 worktree
3. 3\. 运行项目设置（npm install 等）
4. 4\. 验证干净的基线（运行测试）
5. 5\. 报告位置

### 所需技能

- • **finishing-a-development-branch** - 完成后清理

---

## 13\. dispatching-parallel-agents - 并行调度代理

### 作用

面对 2 个或更多可以并行工作且无共享状态或顺序依赖的独立任务时使用。

### 使用场景

- • 3+ 个测试文件失败，根因不同
- • 多个子系统独立损坏
- • 每个问题可以独立理解

### 不使用场景

- • 失败相关（修复一个可能修复其他）
- • 需要了解完整系统状态
- • 代理会互相干扰

### 流程

1. 1\. **识别独立域** - 按损坏内容分组
2. 2\. **创建聚焦代理任务** - 每个代理一个清晰范围
3. 3\. **并行派遣** - 同时运行
4. 4\. **审查和集成** - 检查冲突，运行完整测试

### 关键优势

- • 并行化 - 同时解决多个问题
- • 聚焦 - 每个代理范围窄
- • 独立性 - 代理不互相干扰
- • 速度 - 3 个问题用 1 个时间解决

---

## 14\. writing-skills - 编写技能

### 作用

创建新技能、编辑现有技能或在部署前验证技能是否工作。

### 核心概念

**编写技能就是将测试驱动开发应用于流程文档**

### TDD 映射

| TDD 概念 | 技能创建 |
| --- | --- |
| 测试用例 | 带子代理的压力场景 |
| 生产代码 | 技能文档 (SKILL.md) |
| 测试失败 | 无技能时 agent 违规（基线） |
| 测试通过 | 有技能时 agent 遵守 |
| 重构 | 堵住漏洞同时保持合规 |
| 先写测试 | 写技能前运行基线场景 |
| 看到失败 | 记录 agent 使用的准确理由化 |

### 技能类型

1. 1\. **技术** - 具体方法（条件等待、根因追踪）
2. 2\. **模式** - 思考问题的方式（标志展平、测试不变量）
3. 3\. **参考** - API 文档、语法指南

### 目录结构

```
skills/
  skill-name/
    SKILL.md              # 主参考（必需）
    supporting-file.*     # 仅在需要时
```

### SKILL.md 结构

**前置matter (YAML):**

- • name: 使用字母、数字和连字符
- • description: 第三人称，描述何时使用（不是做什么）

**内容：**

- • 概述：这是什么？核心原则
- • 何时使用：使用案例列表
- • 核心模式：前后代码对比
- • 快速参考：表或要点
- • 常见错误：什么出错及修复
- • 真实影响：（可选）具体结果

### 红线

- • 编写技能前不测试
- • 部署未测试的技能

---

## 技能协作关系图

```
brainstorming
    ↓ (批准后)
writing-plans
    ↓
using-git-worktrees (设置隔离环境)
    ↓
subagent-driven-development 或 executing-plans
    ↓ (每任务/每批)
requesting-code-review
    ↓ (通过后)
verification-before-completion
    ↓ (完成)
finishing-a-development-branch (清理)
```

---

## 快速参考表

| 技能 | 何时使用 | 产出 |
| --- | --- | --- |
| using-superpowers | 对话开始 | 加载正确技能 |
| brainstorming | 创建功能/修改行为 | 设计文档 |
| systematic-debugging | Bug/测试失败 | 根因分析 + 修复 |
| test-driven-development | 实现功能/bugfix | 测试 + 实现 |
| writing-plans | 多步骤任务 | 实现计划 |
| executing-plans | 执行计划（独立会话） | 完成的实现 |
| subagent-driven-development | 执行计划（同会话） | 完成的实现 |
| verification-before-completion | 声称完成前 | 验证证据 |
| requesting-code-review | 任务/功能完成 | 审查反馈 |
| receiving-code-review | 收到审查反馈 | 技术评估 |
| finishing-a-development-branch | 所有任务完成 | 合并/PR/清理 |
| using-git-worktrees | 需要隔离环境 | worktree |
| dispatching-parallel-agents | 多个独立问题 | 并行解决 |
| writing-skills | 创建/编辑技能 | SKILL.md |

相关阅读：

[别再让OpenCode当打字员了！Superpowers插件封神，AI变身专业架构师](https://mp.weixin.qq.com/s?__biz=MzYyMzk5ODAwMQ==&mid=2247484307&idx=1&sn=312305fbdc2dbd68d0613ba2a72a169a&scene=21#wechat_redirect)

**微信扫一扫赞赏作者**

内容含AI生成图片

继续滑动看下一个

mickeylan

向上滑动看下一个