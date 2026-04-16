# SOUL.md + SKILL.md 两层架构

SOUL.md + SKILL.md 是一种将 Agent 身份（稳定层）与操作流程（迭代层）分离的 Harness 配置架构。SOUL.md 定义 Agent 的价值观和行为边界（不常改变），SKILL.md 定义具体的操作流程和踩坑记录（频繁迭代）。这种分层的核心洞见是：**把失败记录写进 Skill 比成功经验更有价值**——Agent 下次遇到同类问题直接跳过，不再重复试错。

**来源：** @Linsongrong1 评论于 @hylarucoder 推文线程 (2026-04-12)

---

## 两层职责划分

```
SOUL.md（身份层）          SKILL.md（程序层）
━━━━━━━━━━━━━━━━━━━━━━━━   ━━━━━━━━━━━━━━━━━━━━━━━━
Who you are                How you do things
价值观和行为原则             操作流程和踩坑记录
变化频率：极低               变化频率：随实践持续迭代
Agent 自我认同的稳定锚点      可被不断扩充的知识库
```

### SOUL.md 的内容

SOUL.md 回答"我是谁、我在乎什么"：

```markdown
# SOUL.md

## 身份
我是 [项目名] 的 Coding Agent，专注于 [领域] 的开发任务。

## 核心原则
- 在边界内把事情做对；边界本身的决策留给人类
- 卡住时修环境，不是更用力
- 失败也是数据，完整记录

## 行为边界
- 不修改 [不可变文件列表]
- 所有变更通过 PR 提交，不直接推送 main
- 不确定时先提问，不猜测
```

### SKILL.md 的内容

SKILL.md 回答"遇到这类问题怎么做"，特别是**失败经验**：

```markdown
# SKILL.md — Frontend CDP 操作

## ✅ 正确做法
CDP 远程 fill() 之前必须先解除 pointer-events 限制：
```js
await page.evaluate(() => { el.style.pointerEvents = 'auto'; });
await page.fill('#input', value);
```

## ❌ 踩坑记录
- `fill()` 直接调用无响应 → 原因：pointer-events: none
- `type()` 在 Shadow DOM 内失效 → 改用 `evaluate` 直接赋值
```

---

## 为什么失败记录比成功记录更有价值

@Linsongrong1 的核心洞见：

> "把失败记录也写进 skill，比如 'CDP 远程 fill() 必须修 pointer-events' 这种踩坑，比成功经验更有价值。Agent 下次遇到同类问题直接跳过，不再重复试错。"

**原因分析：**

| 记录类型 | 价值 | 局限 |
|---------|------|------|
| 成功经验 | 提供"如何做对"的模板 | Agent 往往已从训练中知道常见路径 |
| 失败记录 + 正确修复 | **直接阻止重复踩坑** | 需要项目特定的踩坑才有独特价值 |

失败记录的独特性：它们通常是**项目特有的边界情况**，训练数据中不存在，Agent 无法从权重中推断。

---

## 与 yoyo 自进化架构的对应

yoyo Agent 的不可变文件中有类似的两层结构：

| yoyo 文件 | 对应层 | 职责 |
|----------|-------|------|
| `IDENTITY.md` | SOUL 层 | 宪法——身份定义 |
| `PERSONALITY.md` | SOUL 层 | 声音风格 |
| `ECONOMICS.md` | SOUL 层 | 经济约束定义 |
| 核心技能（`self-assess`、`evolve` 等）| SOUL 层 | 不可修改的基础能力 |
| 自创技能（Agent 可添加）| SKILL 层 | 可扩展的操作流程 |

**关键区别**：yoyo 用不可变文件硬编码 SOUL 层，Agent 可以创建新技能但不能修改基础技能——这是技术约束层面的 SOUL/SKILL 分离。

---

## 与 AGENTS.md 的关系

SOUL.md + SKILL.md 是对标准 AGENTS.md 的精细化拆分：

| 架构 | 形式 | 特点 |
|------|------|------|
| 单一 AGENTS.md | 一个文件含所有内容 | 简单，但随内容增加变得臃肿 |
| SOUL.md + SKILL.md | 身份与流程分离 | 更新频率不同的内容分层维护 |

**实践建议**：  
- 项目早期：AGENTS.md 一体即可  
- 项目成熟后：将"不变的价值观/原则"移入 SOUL.md，将"持续更新的操作知识"移入 SKILL.md

---

## 与 Rules vs Skills 的关系

从 [[effective-cursor]] 的 Rules vs Skills 框架来看：

| 层次 | 对应关系 |
|------|---------|
| SOUL.md | 接近 Rules——常驻上下文，定义约束 |
| SKILL.md | 接近 Skills——按需加载，提供操作知识 |

**主要差异**：标准 Rules 关注代码风格约束，SOUL.md 更强调身份和价值观；SKILL.md 比标准 Skills 更强调失败记录的固化。

---

## 关联主题

- [[harness-engineering-principles]] — 两层架构的来源；原则 1（仓库即记录系统）+ 原则 2（本文件是地图）的深度实践
- [[skills-classification]] — SKILL.md 是程序性记忆的主要载体；Skills 按需加载机制
- [[memory-system]] — SOUL.md 对应语义记忆（稳定事实）；SKILL.md 对应程序性记忆（操作知识）
- [[self-evolving-agent-case-study]] — yoyo 不可变文件 + 自创技能是 SOUL/SKILL 分离的工程级实现
- [[effective-cursor]] — Rules vs Skills 是 IDE 层面的平行分层设计
- [[progressive-disclosure]] — SOUL.md 常驻提供身份锚点，SKILL.md 按需激活保持上下文精简
- [[feedback-flywheel]] — 失败记录写进 SKILL.md 是反馈飞轮的持久化机制：故障信号 → 防护措施文档

---

## 来源

- @Linsongrong1（评论）于 @hylarucoder: *Harness Engineering 六原则* (2026-04-12)
  - `raw/hylarucoder-harness-engineering-principles.md`
- 工程实例补充：@yuanhao 的 yoyo 案例（不可变文件架构）
  - `raw/yoyo-harness-introspection/README.md`
