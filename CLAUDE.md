# Knowledge Base Schema

## What This Is
A personal knowledge base about **AI Agent 工程**，聚焦于 Agent 架构设计、工具设计、评估方法、智能体优先的工程实践，以及 LLM 驱动的知识库构建模式。

## How It's Organized
- `raw/` 存放未处理的原始素材（文章、论文、报告）。**永远不要修改这些文件。**
- `wiki/` 是 AI 维护的 wiki，包含主题文章、概念综合、交叉索引。AI 拥有这一层的全部写权限。
- `outputs/` 存放生成的报告、问答结果、分析文章。好的输出可归档回 wiki。

## My Interests
1. AI Agent 架构模式（工作流 vs Agent、编排模式）
2. 工具设计与 Agent-Computer Interface（ACI）
3. Deep Agent 评估方法论
4. 智能体优先的软件工程实践（代码仓库即记录系统、熵管理）
5. LLM 驱动的持久化知识库构建（LLM Wiki 模式）

## Wiki Rules
- 每个主题在 `wiki/` 下有独立的 `.md` 文件
- 每篇 wiki 文章以**一段摘要**开头
- 使用 `[[topic-name]]` 格式链接相关主题
- 维护 `wiki/INDEX.md`，按类别分区列出所有页面：**entities**（人物/组织/系统）、**concepts**（概念/方法论）、**sources**（来源摘要），每条附一行描述和来源索引
- 每次摄入新原始来源后，更新相关 wiki 文章和 INDEX.md
- 更新 `wiki/log.md`，追加操作记录（格式见下）

## Log Format
每条日志条目以固定前缀开头，便于 unix 工具解析：
```
## [YYYY-MM-DD] <operation> | <title>
```
operation 可为：`ingest`、`query`、`lint`、`output`、`archive`

---

## Operations

### 初始化
```text
阅读 raw/ 目录下的所有内容。然后按照 CLAUDE.md 中的规则，在 wiki/ 目录下创建 wiki 文件。首先创建 INDEX.md，然后为每个主要主题创建 .md 文件。链接相关主题。总结每个来源。最后在 wiki/log.md 追加初始化记录。
```

### 摄入新来源（Ingest）
```text
流程：
1. 阅读 raw/ 中的新文件
2. 向我列出 3-5 条关键发现，并确认重点方向（等待我回复再继续）
3. 在 wiki/ 中创建或更新相关主题文章（一个来源可能涉及 10-15 个页面）
4. 更新 wiki/INDEX.md 的主题列表和来源索引
5. 在 wiki/log.md 追加：## [今日日期] ingest | [来源标题]
```

### LLM 问答（Query）
```text
我的问题是：[在此填写你的问题]

请先阅读 wiki/INDEX.md，根据问题判断需要读取哪些 wiki 文章，再读取相关文章的摘要和内容，最后给出完整、有来源引用的回答。如果现有知识库不足以回答，请明确指出缺失的内容。

回答归档规则：
- 有新洞察或新综合的回答 → 直接在 wiki/ 下创建新页面，并在 INDEX.md 注册
- 完整的分析报告 → 归档为 outputs/ 下的文件
- 探索性问答 → 可不归档
```

### 生成输出（Output）
```text
请根据 wiki/ 目录中的内容，生成一份关于「[主题]」的报告，保存到 outputs/ 目录。

要求：
- 格式为 Markdown（.md）
- 文件名为 outputs/[主题]-[日期].md
- 包含：执行摘要、核心发现、关键概念对比、结论与建议
- 每个论点注明来源（引用 wiki 文章或 raw 来源）
- 最后附上"归档说明"：本次输出对 wiki 有哪些补充或修正建议
- 在 wiki/log.md 追加：## [今日日期] output | [报告标题]
```

### 校验 Wiki（Lint）
```text
请对 wiki/ 目录执行完整校验，输出一份结构化报告，包含：

1. **不一致检查**：找出不同文章之间互相矛盾的说法
2. **缺失补充**：找出文章中提及但未解释的概念，建议新增的条目
3. **新关联发现**：找出尚未通过 [[链接]] 关联但主题相关的文章对
4. **孤立条目**：找出没有被任何其他文章链接的 wiki 文件

校验完成后，在 wiki/log.md 追加：## [今日日期] lint | Wiki Health Check
询问我是否需要直接修复发现的问题。
```

### 归档输出回 wiki（Archive）
```text
请阅读 outputs/ 目录下的文件：[文件名]

将其中新产生的洞察、结论或修正建议归档回 wiki：
- 如果是对已有文章的补充，直接编辑对应的 wiki/[topic].md
- 如果是全新主题，在 wiki/ 下创建新文章，并在 INDEX.md 中注册
- 在文章末尾的"来源"部分注明出处
- 在 wiki/log.md 追加：## [今日日期] archive | [文件名]
```

### 扩展工具（wiki 规模增大后）

当 wiki 超过 ~100 个来源、数百个页面后，INDEX.md 检索效率下降，考虑：
- **[qmd](https://github.com/tobi/qmd)**：本地 Markdown 混合搜索引擎（BM25 + 向量 + LLM 重排），支持 CLI（AI 可 shell out）和 MCP server（AI 可作为原生工具调用）

---

## Tips

- **Obsidian Web Clipper**：浏览器扩展，一键将网页转为 Markdown 存入 `raw/`
- **图片本地化**：在 Obsidian 设置 → Files and links 中将附件路径设为 `raw/assets/`，绑定快捷键"Download attachments for current file"，文章剪藏后一键下载所有图片到本地
- **图片阅读限制**：LLM 无法一次性阅读带内联图片的 Markdown，需先读文本，再单独读取图片文件获取补充上下文
- **Graph View**：检查 wiki 健康状态的最佳方式——直观看出哪些页面是枢纽、哪些是孤立节点
- **Marp**：Markdown 幻灯片格式，Obsidian 有对应插件，可直接从 wiki 内容生成演示文稿
- **Dataview**：如果 wiki 页面包含 YAML frontmatter（tags、date、source_count 等），Dataview 插件可生成动态表格和列表
- **版本控制**：wiki 本质上是一个 git 仓库，可免费获得版本历史、分支和协作能力

### 健康检查（每月一次）
```text
请审阅整个 wiki/ 目录。标记文章之间的任何矛盾之处。找出提及但从未解释过的主题。列出 raw/ 目录中所有没有来源支持的说法。建议撰写 3 篇新文章以填补空白。
```
