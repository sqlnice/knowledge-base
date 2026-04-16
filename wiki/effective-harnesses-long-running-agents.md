# 长运行 Agent 的 Harness 设计（Anthropic，Justin Young）

跨多个上下文窗口运行的 AI Agent 面临"无记忆接班"问题：每个新会话都不记得前一会话的工作。Anthropic 的解决方案是双 Agent 架构——**初始化 Agent** 在第一次运行时建立完整环境基础，**编码 Agent** 在每个会话中按标准流程推进进度，并留下结构化交接物。

**来源：** Anthropic - *Effective Harnesses for Long-Running Agents* (Justin Young, 2026-04-08)
**链接：** https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

---

## 核心问题：跨会话记忆缺失

AI Agent 必须在离散会话中工作，每个新会话面对空白记忆。即便有 Context Compaction 机制，前沿模型（如 Opus 4.5）在仅给出高层提示的情况下，跨多个上下文窗口依然无法完成生产质量的应用——两种主要失败模式：

1. **过度 one-shot**：试图一次性实现所有功能 → 上下文耗尽，下个会话接手半成品
2. **过早宣告完成**：看到已有进度就认为项目做完了

---

## 双 Agent 解决方案

### 初始化 Agent（只运行一次）

初始化 Agent 接收用户的原始 prompt，建立后续所有编码 Agent 需要的环境基础：

- **`init.sh`**：一键启动开发服务器的脚本，确保每个会话能快速恢复工作状态
- **`feature_list.json`**：基于 prompt 展开的完整功能清单，所有功能初始标记为 `"passes": false`
- **`claude-progress.txt`**：进度日志文件
- **初始 git commit**：建立版本历史起点

**选用 JSON 而非 Markdown 存储功能状态**：模型不太可能意外覆盖或修改 JSON 格式文件，但 Markdown 文件容易被无意编辑。

### 编码 Agent（每个会话执行）

每个新会话的标准启动流程：

1. `pwd` — 确认工作目录
2. 读取 `claude-progress.txt` + `git log` — 了解最近进度
3. 读取 `feature_list.json` — 确认功能状态
4. 运行 `init.sh` — 启动开发服务器
5. 用浏览器自动化测试基础功能 — 确认应用未被破坏
6. 选择最高优先级的**一个**未完成功能
7. 实现并端到端测试
8. 提交 git + 更新进度文件

---

## 四类失败模式及对应解法

| 失败模式 | 初始化 Agent 行为 | 编码 Agent 行为 |
|---------|-----------------|----------------|
| 过早宣告整体完成 | 创建功能清单文件（JSON） | 每次会话读取清单，选一个功能 |
| 留下 bug 或无文档进度 | 初始化 git repo 和进度文件 | 读取进度/git log，运行基础测试，结束时提交+更新 |
| 过早标记功能为完成 | 设置 `passes: false` 字段 | 自我验证后才标记为 passing |
| 不知道如何运行应用 | 编写 `init.sh` | 会话开始时读取并执行 `init.sh` |

---

## 测试：端到端验证的重要性

Claude 的天然倾向是用单元测试或 `curl` 命令验证，但不会验证端到端功能是否真正工作。

**解决方案：显式提示使用浏览器自动化工具**（如 Puppeteer MCP），模拟真实用户操作验证功能。提供正确工具后，Agent 能发现纯代码审查难以发现的 bug。

当前局限：Claude 的视觉能力和浏览器自动化工具的限制使得某些类型的 bug（如 browser-native alert modal）仍难以检测。

---

## 关键设计原则

> 核心洞察：让 Agent 快速了解工作状态的关键是结构化交接文件（`claude-progress.txt` + git history），灵感来自优秀软件工程师的日常实践。

- 一次只实现一个功能（增量方法对防止过度 one-shot 至关重要）
- 保持代码库"干净状态"：无重大 bug、代码整洁、可文档化
- git 既是进度记录也是回退机制

---

## 关联主题

- [[harness-engineering]] — 本文是 Harness 工程的长运行 Agent 专题；与 Rajasekaran 的 GAN 式架构形成对比
- [[harness-design-long-running-apps]] — Rajasekaran 在本文基础上引入 GAN 式三 Agent 架构，并探讨如何随模型改进精简 Harness
- [[agent-first-engineering]] — OpenAI 的大规模实践中，"代码仓库即记录系统"与本文的交接文件模式高度同构
- [[agent-architecture]] — 初始化 Agent + 编码 Agent 是编排-工作者模式的具体实现
- [[long-running-agent-state]] — 综合 wiki：本文的双 Agent 方案 + HANDOFF.md + 时间加权记忆 + yoyo 三层约束的完整跨会话状态管理指南
