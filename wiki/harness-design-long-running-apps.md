# Harness 设计：GAN 式多 Agent 架构（Anthropic，Rajasekaran）

在长运行 Harness 的基础上，Prithvi Rajasekaran 将 GAN（生成对抗网络）的思想引入 Agent 工程：将主观质量判断问题转化为 Generator-Evaluator 迭代优化问题。核心发现是，独立的 Evaluator Agent 比让 Generator 自我评估要有效得多；三 Agent 架构（Planner + Generator + Evaluator）加上 Sprint 合同机制，能在多小时自主编码中产出完整的全栈应用。

**来源：** Anthropic - *Harness Design for Long-Running Application Development* (Prithvi Rajasekaran, 2026-04-08)
**链接：** https://www.anthropic.com/engineering/harness-design-long-running-apps

---

## 上下文焦虑与 Context Reset

### 问题：Compaction 不够用

Claude Sonnet 4.5 在接近上下文限制时会过早结束工作（"上下文焦虑"）。Compaction（就地压缩上下文历史）虽然让 Agent 继续运行，但不能解决焦虑本身——Agent 仍然"知道"历史被压缩过。

### 解法：Context Reset

完全清空上下文，启动新 Agent，通过结构化交接文件传递状态：

| 方式 | 机制 | 效果 |
|------|------|------|
| **Compaction** | 就地摘要旧对话，Agent 继续 | 保持连续性，上下文焦虑可能持续 |
| **Context Reset** | 清空上下文，新 Agent 读取交接文件 | 提供"干净石板"，代价是编排复杂度↑ |

**模型演化对 Harness 的影响：**
- **Sonnet 4.5**：上下文焦虑明显，Context Reset 是必要 Harness 组件（原文引用："Claude Sonnet 4.5 exhibited context anxiety strongly enough that compaction alone wasn't sufficient"）
- **Opus 4.6**："计划更谨慎、长任务更持久、大代码库更可靠"——Sprint 分解和 Context Reset 被彻底移除，性能不降反升

> 每个 Harness 组件都编码了一个"模型做不到这件事"的假设，模型升级后应重新验证这些假设。

---

## Frontend 设计：将主观质量变为可评分标准

### 问题：模型自我评估太宽容

Agent 评估自己生成的设计时，会自信地给出好评——即使人眼可见质量平庸。解决方法：分离 Generator 和 Evaluator，专门调校 Evaluator 使其批判性更强。

### 四项评分标准（按重要性排序）

1. **设计质量（Design Quality）**：颜色、排版、布局、图像是否形成一个有凝聚力的整体，具有独特气质？
2. **原创性（Originality）**：是否有定制化决策？还是套用模板/库默认值/"AI 风格"（紫色渐变+白色卡片）？
3. **工艺（Craft）**：字体层级、间距一致性、色彩和谐、对比度——这是门槛要求而非创意要求
4. **功能性（Functionality）**：用户能否理解界面并完成任务？

**设计选择：** 重点惩罚设计质量和原创性不足（AI 默认倾向），工艺和功能 Claude 本身表现较好。

### Generator-Evaluator 循环

- Generator 生成 HTML/CSS/JS
- Evaluator 使用 **Playwright MCP 直接在线上页面交互**（而非评分静态截图），然后按四标准打分并给出详细批评
- 每轮循环后 Generator 决策：在当前方向迭代，还是彻底转向
- 运行 5-15 次迭代，典型完整运行 4 小时

---

## 全栈开发的三 Agent 架构

### Planner

- 接收 1-4 句简单 prompt，扩展为完整产品规格
- 聚焦功能范围和高层技术设计，避免过早指定实现细节
- 主动寻找在产品中融入 AI 功能的机会

### Generator

- 按 Sprint 工作（一次一个功能）
- 使用 React + Vite + FastAPI + SQLite/PostgreSQL 技术栈
- 每个 Sprint 完成后自评，再交 Evaluator QA

### Evaluator

- 通过 **Playwright 点击运行中的应用**（而非代码审查），测试 UI 功能、API 端点、数据库状态
- 每项指标有硬性阈值，任一低于阈值则 Sprint 失败，反馈给 Generator
- 调校要点：默认情况下 Claude 是糟糕的 QA Agent——会发现问题，但说服自己问题不严重

### Sprint 合同

Generator 和 Evaluator 在编码**前**协商"完成"的定义：
- Generator 提议将构建什么、如何验证成功
- Evaluator 审查提案确保方向正确
- 双方达成一致后才开始编码

---

## Harness 迭代：精简 vs 升级模型

### 移除 Sprint 构造（用 Opus 4.6）

Opus 4.6 的能力改进使 Sprint 分解成为冗余。去掉 Sprint 后：
- Planner 和 Evaluator 依然保留（各自仍有独立价值）
- Evaluator 从每 Sprint 后评分改为整体运行结束后一次评分
- Builder 连续工作超过 2 小时，无需 Sprint 切割

**关键推论：** Evaluator 的价值取决于任务是否超出当前模型的自主能力边界。随模型进步，该边界外移，Evaluator 的必要性动态变化。

### 成本示意（更新版 Harness，Opus 4.6，DAW 任务）

| 阶段 | 时长 | 费用 |
|------|------|------|
| Planner | 4.7 分钟 | $0.46 |
| Builder（第1轮） | 2小时7分钟 | $71.08 |
| QA（第1轮） | 8.8 分钟 | $3.24 |
| Builder（第2轮） | 1小时2分钟 | $36.89 |
| QA（第2轮） | 6.8 分钟 | $3.09 |
| **合计** | **约4小时** | **$124.70** |

---

## 关联主题

- [[effective-harnesses-long-running-agents]] — 本文所扩展的前序工作（Justin Young 的双 Agent 方案）
- [[harness-engineering]] — GAN 式架构是 Harness 工程中评估-优化器模式的具体实现
- [[agent-architecture]] — Planner-Generator-Evaluator 是编排-工作者 + 评估-优化器的组合
- [[agent-evaluation]] — Evaluator Agent 的调校过程本身是 Harness 工程的核心工作
- [[compound-engineering]] — CE 的多代理并行 review 与本文的 Evaluator Agent 机制在思路上同源
- [[context-engineering]] — Context Reset vs Compaction 的取舍直接体现了上下文工程的核心权衡；Sprint 合同是跨上下文状态传递的具体实现
- [[harness-frontend-patterns]] — 综合 wiki：本文的 GAN 式架构 + Sprint 合同 + 六大配置面的完整前端 Harness 实践指南
- [[long-running-agent-state]] — 综合 wiki：本文的 Context Reset 策略 + 跨会话状态管理的完整指南
