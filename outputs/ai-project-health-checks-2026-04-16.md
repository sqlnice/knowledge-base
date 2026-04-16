# AI 编程项目如何增加健康检查

**生成日期：** 2026-04-16  
**问题来源：** 用户 Query  
**知识来源：** [[harness-engineering]]、[[skill-issue-harness-engineering]]、[[improving-deep-agents-with-harness]]、[[harness-engineering-principles]]、[[anatomy-of-agent-harness]]、[[agent-first-engineering]]、[[feedback-flywheel]]

---

## 执行摘要

"健康检查"在 AI 编程项目中不是单一机制，而是 Harness 工程三个层次的组合：**代码级**（Sensors + Hooks + Back-pressure）、**流程级**（Build-Verify 循环 + CI/CD 管线）、**系统级**（自愈反馈循环）。CREAO 的生产案例表明，完整的健康检查闭环可将部署频率从"两周一次"提升到"每天 3-8 次"。

---

## 健康检查的三层架构

```
┌─────────────────────────────────────────┐
│  第三层：系统级               自愈反馈循环  │ ← CREAO 案例
│  ┌───────────────────────────────────┐  │
│  │  第二层：流程级  CI/CD + AI 审查   │  │ ← 六阶段管线
│  │  ┌─────────────────────────────┐  │  │
│  │  │  第一层：代码级  Hooks+验证  │  │  │ ← Sensors + Back-pressure
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

---

## 一、代码级：Sensors + Hooks + Back-pressure

### 1.1 计算型传感器（Computational Sensors）

**原则：可机械验证 > 散文指南**（来源：[[harness-engineering-principles]]）

将约束编码为规则，而非在 AGENTS.md 里写自然语言。

| 检查项 | 工具示例 | 触发时机 |
|--------|---------|---------|
| 类型检查 | `tsc --noEmit`, `mypy` | 每次文件写入后 |
| 代码风格 | `eslint`, `ruff`, `biome` | 每次文件写入后 |
| 单元测试 | `pytest`, `jest` | 实现完成后 |
| 集成测试 | `playwright`, e2e | Sprint 结束前 |
| 覆盖率检查 | `coverage.py` | 合并前 |
| 自定义架构约束 | 项目专属 linter | CI 每次提交 |

### 1.2 Hook 设计铁律

**成功静默，失败只报错误**（来源：[[skill-issue-harness-engineering]]）：

```bash
# .claude/hooks/check.sh
OUTPUT=$(npm run typecheck 2>&1)
if [ $? -ne 0 ]; then
  echo "$OUTPUT" >&2
  exit 2  # exit code 2 = 强制唤醒 Agent 修复
fi
# 成功 → 什么都不输出，不污染上下文
```

让 Agent 运行完整测试套件输出 4000 行成功日志是典型反模式——上下文被淹没，Agent 失去焦点。

### 1.3 Hooks 绑定到 Agent 生命周期

Hooks 比 Rules 更可靠——Rules 在长对话中会衰减，Hooks 是程序层的强制执行。（来源：[[harness-engineering-principles]] 评论 @mylifcc）

```json
// .claude/settings.json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{ "type": "command", "command": "bash .claude/hooks/lint-check.sh" }]
    }],
    "Stop": [{
      "hooks": [{ "type": "command", "command": "bash .claude/hooks/pre-complete.sh" }]
    }]
  }
}
```

### 1.4 验证循环三类机制

来源：[[anatomy-of-agent-harness]] 组件 10（Boris Cherny 原则：**给模型验证自己工作的方式 → 质量提升 2-3x**）

| 验证类型 | 机制 | 特点 |
|---------|------|------|
| **规则验证** | 测试/linter/类型检查 | 确定性基准，无误报 |
| **视觉反馈** | Playwright 截图 | 用于 UI 任务 |
| **LLM-as-judge** | 独立子 Agent 评估 | 捕获语义/设计问题 |

两者互补，不可替代——计算型先行（便宜），推理型覆盖语义层（昂贵但必要）。（来源：[[harness-engineering]]）

---

## 二、流程级：Build-Verify 循环 + CI/CD 管线

### 2.1 在 AGENTS.md 中明确四步流程

来源：[[improving-deep-agents-with-harness]]（LangChain 实测：+13.7 分，Top 30 → Top 5）

```markdown
## 完成标准（所有任务必须遵循）

1. **Plan**：读取任务、扫描代码库、制定计划（含验证思路）
2. **Build**：按计划实现，内置测试（正向路径 + 边缘案例）
3. **Verify**：运行测试，对照**原始规格**逐条验证（不是对比自己的代码）
4. **Fix**：分析错误，回到规格，修复

在标记任何任务为完成前，你必须运行 `npm test` 并确认通过。
```

`PreCompletionChecklistMiddleware`：拦截 Agent 退出信号，强制执行验证 pass 后才允许退出。

### 2.2 Loop 检测：防止"末日循环"

来源：[[improving-deep-agents-with-harness]]

```python
# LoopDetectionMiddleware 逻辑
edit_count[file] += 1
if edit_count[file] > THRESHOLD:
    inject("你已对这个文件修改 N 次，考虑重新评估方案而不是继续微调")
```

### 2.3 六阶段确定性 CI/CD（CREAO 实践）

来源：[[agent-first-engineering]]

```
验证 CI
  → 构建并部署到开发环境
  → 测试开发环境
  → 部署到生产环境
  → 测试生产环境
  → 正式发布
```

**关键设计**：没有阶段可以跳过，不允许人工强行绿灯。**整个流水线确定性，Agent 可预测结果并推理失败原因。**

### 2.4 三轮并行 AI 代码审查

来源：[[agent-first-engineering]]（CREAO，Claude Opus 4.6）

每次 PR 并行触发三个审查 Agent：

- 代码质量（逻辑错误/性能/可维护性）
- 安全性（漏洞扫描/认证边界/注入攻击）
- 依赖项扫描（供应链风险/版本冲突）

> 这些是**拦截关卡**，不只是建议。

---

## 三、系统级：自愈反馈循环（最完整形态）

来源：[[agent-first-engineering]]（CREAO，"整个体系的灵魂"）

```
UTC 9:00  →  自动健康检查
             ↓
         Claude Sonnet 4.6 查询 CloudWatch
             ↓
         生成系统健康摘要
             ↓ 一小时后
         分诊引擎聚类错误（9维度评估严重程度）
             ↓
         自动创建工单（含日志样本/受影响用户/排查方向）
             ↓
         Agent 修复
             ↓
         同一六阶段流水线 → Claude 三轮审查 → CI验证
             ↓
         分诊引擎重新验证
             ↓
         自动关闭工单
```

**成果**：过去14天平均每天 3-8 次生产环境部署（旧模式下两周连一次都做不到）。

### 功能开关（Feature Flags）

配合健康检查使用：每个新功能藏在开关后，先内部 → 灰度 → 全面开放或砍掉。健康检查发现问题后一键关闭，不需重新部署。

---

## 四、Always-on Agent：持续守护

来源：[[harness-engineering]]（shareAI-lab）

将 Agent 从"按需执行"变为"常驻守护"的两种机制：

```
session-based Agent：打开 → 给任务 → 关闭（下次从空白开始）

always-on Agent    = agent core
                   + 心跳（每30秒检查，有工作立即行动，无工作则休眠）
                   + Cron（Agent 为自己调度未来任务，到时自动执行）
                   + 记忆
```

---

## 五、AI-First 健康检查的五个基础条件

来源：[[agent-first-engineering]]（@dotey 核心洞见）

> "这几条里如果有做不到的，就得靠人去补。补不上，健康检查就只是一句口号。"

| 前提条件 | 说明 |
|---------|------|
| **自动化测试** | AI 改完代码，必须有办法确认没搞崩其他功能 |
| **CI/CD 流程** | 从提交到部署全自动跑通（测试/审查/发布/回滚） |
| **A/B 测试 + 线上监控** | 新功能上线后效果好不好，有数据说话，效果不好能随时关掉 |
| **任务管理** | 任务拆到合适粒度，生命周期跟踪得住 |
| **系统架构** | 架构太乱的代码，AI 维护起来跟人一样头疼 |

---

## 实施路线图（按投入产出比排序）

```
Week 1：基础 Sensors
  → AGENTS.md 写入 Build-Verify 四步流程（0 成本，立即见效）
  → Stop Hook + typecheck/lint（半天，覆盖 80% 低级错误）

Week 2：流程管线
  → 配置测试驱动的 Back-pressure（1天，根本性改善）
  → Loop 检测 Middleware（针对特定失败模式）
  → 六阶段 CI/CD 管线（1周，完整流程保障）

Month 1：系统级
  → 三轮并行 AI 代码审查（每 PR 自动触发）
  → 线上监控 + 分诊引擎（告警 → 自动工单）
  → 功能开关（Feature Flags）

Month 2+：自愈闭环
  → 定时健康检查 Agent（Cron 驱动）
  → 自动修复 → 验证 → 关闭工单 的完整闭环
  → Always-on Agent 持续守护
```

---

## 核心设计原则汇总

| 原则 | 来源 |
|------|------|
| 可机械验证 > 散文指南 | [[harness-engineering-principles]] |
| 成功静默，失败只报错误 | [[skill-issue-harness-engineering]] |
| Hooks 是基本盘，Rules 在长对话中衰减 | [[harness-engineering-principles]] |
| 给模型验证自己工作的方式 → 质量 2-3x | [[anatomy-of-agent-harness]] |
| 健康检查流水线必须确定性（不可跳过） | [[agent-first-engineering]] |
| Harness 随模型能力提升应变薄（脚手架隐喻） | [[anatomy-of-agent-harness]] |

---

## 归档说明

本次输出对 wiki 的补充建议：

1. **可直接从此文生成新 wiki 条目**：`wiki/health-check-patterns.md`，专门整合三层健康检查架构，与 [[harness-engineering]] 互补——后者侧重配置面，前者侧重健康保障视角
2. **CREAO 自愈反馈循环**已在 [[agent-first-engineering]] 中记录，无需新建
3. **Always-on Agent 模式**已在 [[harness-engineering]] 中记录（来自 shareAI-lab），可考虑扩充为独立条目
