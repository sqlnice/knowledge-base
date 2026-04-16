# 六大 Harness 配置面（HumanLayer，Kyle）

HumanLayer 团队通过数十个项目和数百个 Agent 会话，总结出编码 Agent 失败的根源不是模型问题，而是**配置问题**。文章系统介绍了六大 Harness 配置面：AGENTS.md、MCP Servers、Skills、Sub-agents、Hooks、Back-pressure，并给出每个配置面的实战经验与反模式。

**来源：** HumanLayer - *Skill Issue: Harness Engineering for Coding Agents* (Kyle, 2026-03-12)
**链接：** https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents

---

## 核心观点

> "不是模型问题，是配置问题。"

模型会不断变强，但也会被赋予更大更难的任务——非确定性系统的意外失败是永恒问题。解法不是等 GPT-6，而是问："今天的模型，我们能从中获得多少？"

**过度微调后训练（Post-Training）的风险：** Codex 模型与 `apply_patch` 工具深度耦合，在不同 Harness 中反而降分。Opus 4.6 在 Claude Code 原生 Harness 中排第 33，在自定义 Harness 中排第 5。模型可能**过拟合**其训练 Harness。

---

## 配置面一：CLAUDE.md / AGENTS.md

首先调整的配置点，注入 Agent 的系统提示。

### ETH Zurich 研究发现

138 个 agentfile 测试结果：
- **LLM 自动生成的**：实际**降低**性能，同时增加 20%+ token 消耗
- **人工撰写的**：仅提升约 4%
- 包含过多条件规则、无关上下文、目录列表的文件没有帮助

### HumanLayer 的 CLAUDE.md 原则（与研究结论一致）

- **避免自动生成**：人工精心撰写
- **Less is more**：尽可能少的指令（HumanLayer 实践：当前约 60 行；一般建议上限 100 行）
- **渐进式披露（Progressive Disclosure）**：不是所有内容都放进系统提示
- **普遍适用**：只包含对所有任务都有效的规则，避免过多条件逻辑

---

## 配置面二：MCP Servers（工具扩展）

MCP Server 主要用于给 Agent 添加文件 I/O 和 bash 之外的能力。

### 工具过多 = 进入"愚蠢区"

工具描述注入系统提示 → 太多工具描述挤占 Agent 的"指令预算" → 相关工具被淹没在噪音中，决策质量下降（Dumb Zone）。

### 关键实践

- **优先使用 CLI**：如 GitHub、Docker、数据库等在训练数据中覆盖良好的工具，直接用 CLI 比 MCP 更有效
- **精简 MCP**：用少量精心设计的工具替代完整 MCP 工具集
- **始终进行上下文工程**：HumanLayer 将 Linear MCP 替换为自写 CLI，在 CLAUDE.md 中用 6 个示例用法描述，节省数千 token

**安全警告：** MCP 工具描述注入系统提示 → 不要连接不信任的 MCP Server（提示注入攻击向量）。

---

## 配置面三：Skills（渐进式知识披露）

Skills 是为 Agent 按需加载特定指令的机制，避免系统提示臃肿。

### 核心原理：渐进式披露

Agent 需要某类知识时才激活对应 Skill，否则这些指令不占用上下文。

### 激活机制

Skill 激活时，`SKILL.md` 文件作为用户消息注入 Agent 上下文，并告知 Agent 该 Skill 的目录位置（可访问其中的模板、文档、CLI 工具等）。

```
example-skill/
├── SKILL.md           # 主指令（激活时加载）
├── response_template.md
└── CLIs/
    ├── linear-cli
    └── tunnel-cli
```

**Skill 也可以分发工具**：将 CLI 工具或可执行文件捆绑进 Skill 目录。

**注意：** Skill 注册中心（如 ClawHub、skills.sh）已发现分发恶意 Skill 的案例，安装前应仔细审查。

---

## 配置面四：Sub-agents（上下文防火墙）

Sub-agents 的核心价值不是"给 Agent 不同角色"，而是**隔离上下文、防止积累噪音**。

### 上下文防火墙机制

父 Agent 只看到子 Agent 的最终输出，所有中间工具调用、文件读取、grep 结果都被隔离在子 Agent 的上下文窗口中。

### 上下文腐化（Context Rot）的研究支撑

Chroma 研究测试 18 个模型：上下文越长，性能越差。低语义相关性时衰退更陡峭——每个无关的中间结果都是潜在干扰，且干扰效应随上下文增长而**复合**。

**对"更大上下文窗口"的质疑：** 更大窗口不让模型更擅长找到重要信息，只是让"干草堆"更大。

### 适用场景

- 代码库中定位特定定义或实现（大量中间工具调用，结果简单）
- 跨服务边界追踪请求链路
- 代码/文档/网络研究任务

**子 Agent 返回格式：** 高度压缩的答案 + 来源引用（`filepath:line` 格式），让父 Agent 必要时能深挖，但默认不暴露所有中间过程。

**成本优化：** 父 Agent 用昂贵模型（Opus）做规划和编排，子 Agent 用便宜模型（Sonnet/Haiku）做具体查询。

---

## 配置面五：Hooks（控制流）

Hooks 在 Agent 生命周期的特定事件自动执行脚本，类似 git hooks 但更灵活。

### 四类典型用途

- **通知**：Agent 完成或等待确认时播放声音
- **审批**：按规则自动允许/拒绝工具调用（如自动拒绝执行 migration 的 bash 命令）
- **集成**：完成后发 Slack 消息、创建 GitHub PR、建立预览环境
- **验证**：Agent 停止时运行 typecheck/lint，有错误则以 exit code 2 强制继续

### 关键设计原则（来自 HumanLayer 实战 Hook）

```bash
# 成功时完全静默 → 不污染上下文
# 失败时只输出错误 → 精确定位问题
if [ $? -ne 0 ]; then
  echo "$OUTPUT" >&2
  exit 2  # exit code 2 = 让 Harness 重新唤醒 Agent 修复
fi
```

**HumanLayer 经验：** 扔掉的 Hook 比实际使用的多得多，不要预防性地过度配置。

---

## 配置面六：Back-pressure（反压）

Back-pressure = 让 Agent 能自我验证其工作的所有机制。

### 验证机制清单

- 类型检查和构建步骤（强类型语言效果尤佳）
- 单元测试/集成测试
- 代码覆盖率报告（`Stop` hook：覆盖率下降时提示 Agent 补充）
- UI 自动化测试（Playwright、agent-browser）

### 关键：上下文高效的验证输出

**反面教材：** 让 Agent 运行完整测试套件，4000 行通过日志洪水淹没上下文 → Agent 失去焦点。

**正确做法：** 成功时静默，失败时只输出错误信息。构建也一样——成功无输出，失败给具体错误。

---

## HumanLayer 的实用建议

**不起作用的：**
- 在真正失败前就预防性地设计"理想 Harness"
- 安装数十个 Skills 和 MCP Server"以防万一"
- 每个会话结束后运行完整测试套件（5+ 分钟）
- 过度精细地控制哪个子 Agent 能访问哪些工具（导致工具抖动）

**起作用的：**
- 从简单开始，只在 Agent 真正失败后才添加配置
- 设计→测试→迭代→丢弃不起效的东西
- 通过仓库级配置在团队间共享经过验证的 Harness
- 优化迭代速度，而非"一次性 1-shot 成功率"

---

## 关联主题

- [[harness-engineering]] — 本文的六大配置面构成 Harness 工程综合页的核心结构
- [[harness-engineering-for-coding-agent-users]] — Böckeler 的 Guides/Sensors 框架与本文的 6 配置面形成互补分类视角
- [[improving-deep-agents-with-harness]] — LangChain 的 Back-pressure（PreCompletionChecklist）与本文 Back-pressure 思路相同
- [[mcp]] — MCP 是本文工具扩展配置面的核心实现形式；"愚蠢区"问题的详细机制
- [[tool-design]] — 工具描述设计、命名空间与 MCP 精简原则高度重叠
- [[agent-first-engineering]] — OpenAI 的代码仓库级 Harness（AGENTS.md、linter、垃圾回收）是本文配置面的大规模实现
- [[progressive-disclosure]] — 渐进式披露的专属条目：本文 Skills 配置面和 AGENTS.md 设计的信息架构基础
