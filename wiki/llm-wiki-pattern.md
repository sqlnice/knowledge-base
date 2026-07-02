# LLM Wiki 模式

LLM Wiki 是 Andrej Karpathy 提出的一种个人知识库构建模式：不是在查询时从原始文档检索（RAG），而是由 LLM 持续维护一个结构化的 wiki 层，将知识"编译"成持久、交叉关联的 Markdown 文件。人负责选源和提问，LLM 负责所有簿记工作。

**来源：** Andrej Karpathy - *llm-wiki.md* (2026-04-07)
**Gist：** https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

---

## 核心洞察：知识应该被编译，而非每次重新检索

传统 RAG 的问题：LLM 在每次查询时从零重新推导知识。没有积累，没有综合，没有矛盾标注。

LLM Wiki 的不同：新来源摄入时，LLM 读取、提炼、整合进已有 wiki——更新实体页面、修订主题摘要、标注与旧观点的矛盾。**知识只需编译一次，之后持续更新。**

> "The wiki is a persistent, compounding artifact." — Karpathy

---

## 三层架构

| 层级 | 所有者 | 说明 |
|------|--------|------|
| **Raw Sources** | 人类 | 原始文章、论文、数据文件。不可修改，是唯一真实来源 |
| **Wiki** | LLM | 结构化 Markdown 文件：主题页、实体页、综合页、INDEX、log |
| **Schema** | 人类 + LLM 共同演化 | CLAUDE.md / AGENTS.md，定义结构约定和操作工作流 |

---

## 四种核心操作

### Ingest（摄入）
新来源加入 raw/，告知 LLM 处理。典型流程：
- LLM 阅读来源，与你讨论要点
- 创建摘要页、更新 INDEX
- 更新相关实体/概念页（一个来源可能触及 10-15 个 wiki 页）
- 追加 log 条目

### Query（查询）
向 wiki 提问。LLM 先读 INDEX 定位相关页，再读详情，综合回答并引用来源。
**关键点：** 好的回答本身可归档为新 wiki 页——探索成果不应消失在对话历史中。

### Lint（校验）
定期健康检查：
- 页面间的矛盾
- 新来源已过时的旧声明
- 孤立页面（无入链）
- 提及但缺乏专属页面的概念
- 可用网络搜索填补的数据空白

### Output（输出）
生成报告、对比表、幻灯片（Marp）、图表等。输出可归档回 wiki 形成新页面。

---

## 索引与日志

**INDEX.md**（内容导向）：wiki 目录，每页一行摘要 + 链接。LLM 每次摄入后更新。查询时首先读取。

**log.md**（时序导向）：append-only 操作记录。建议格式：
```
## [2026-04-07] ingest | Article Title
```
便于 unix 工具解析：`grep "^## \[" log.md | tail -5`

---

## 为什么有效

知识库维护的瓶颈不是阅读和思考，而是**簿记**：更新交叉引用、保持摘要新鲜、标注矛盾。人类会因维护负担放弃 wiki；LLM 不会感到无聊，不会遗漏交叉引用，可以一次性修改 15 个文件。

类比：Vannevar Bush 的 Memex（1945）——私人、主动策划、文档间关联同等重要。Bush 未解决的问题是"谁来做维护"。LLM 解决了这个问题。

---

## 与 RAG 的对比

| 维度 | RAG | LLM Wiki |
|------|-----|----------|
| 知识积累 | 无（每次从头检索） | 有（持续编译） |
| 综合能力 | 依赖实时推理 | 预先综合，查询时直接引用 |
| 矛盾处理 | 不标注 | 摄入时主动标注 |
| 基础设施复杂度 | 需要向量数据库、嵌入管道 | 纯 Markdown 文件 |
| 可读性 | 对人不透明 | 人可直接阅读和浏览（Obsidian） |
| 适用规模 | 大规模语料 | 中小规模（~100来源，~数百页） |

---

## 业界印证：Wiki Memory（Harrison Chase 命名，2026-06-30）

LangChain CEO Harrison Chase 在《Wiki Memory》中把本模式确立为 agent 记忆的新兴标准形态：**"use an agent to turn raw source data into a compact, persistent, agent-readable knowledge layer"**——用 agent 把原始数据变成紧凑、持久、agent 可读的知识层。

- **与 RAG 的本质区别**（与本页"核心洞察"一致）：RAG 在查询时检索原始 chunk；wiki **预计算并持续维护更高层的综合**，agent 不必每次重新发现结构
- **wiki 的定义**：agent 维护的数据结构，以 agent 友好的方式表示源知识。关键不在于长得像维基百科，而在于 **persistent, structured, inspectable, updated over time**
- **产品谱系**：DeepWiki（Cognition，代码库 AI 文档，最早案例）→ Karpathy 的 "LLM Wiki"（一般化到任意源文件，即本页主体模式）→ AutoWiki（Factory）；与 LangMem/Letta/Mem0/Zep 等记忆系统相邻，但 wiki memory 的独特之处是**用最简单的基底：文件**（inspectable、editable、versionable、agent 易读写）
- **四个开放问题的收敛答案**：raw data 是什么 → agent 能读到的任何东西；压缩格式 → **文件**；怎么压缩 → **agent**；怎么维护 → **agent**
- **适用边界**：最适合**持久领域知识**，不适合短期对话状态、用户偏好、高频事件日志——"for many domains, wiki memory may be the simplest useful long-term memory pattern we have"
- 动机案例："clone their brain"——研究员离职后，通过其实验、笔记、行为近似保留其头脑中的知识

对本知识库的直接意义：这是对本页模式（也即本仓库自身架构）的第三方命名与背书，且把它接入了 agent memory 的更大谱系（参见 [[memory-system]]）。

## 推荐工具链

- **Obsidian**：浏览 wiki 的 IDE（图谱视图、Dataview、Marp 插件）
- **Obsidian Web Clipper**：浏览器扩展，将网页转为 Markdown 摄入 raw/
- **qmd**：本地 Markdown 搜索引擎（BM25/向量混合 + LLM 重排），wiki 规模扩大后替代 INDEX 的纯文本导航
- **Git**：wiki 即代码仓库，免费获得版本历史、分支和协作

## 案例：让 Agent 替我学习（本模式的 agent 主动化版本）

腾讯云开发者李是希把本模式向前推了一步：**不等人喂 raw，agent 自己采集、提炼、应用**。动机是"古法学习"失效——技术迭代过快导致信息量倍增，且范式不稳定、分享良莠不齐，人力无法完成收集与验证。他的态度："既然我学习不过来了，那 Agent 帮我学习；既然我应用得慢，Agent 帮我应用。"

基于 Claude Code + Skills + multi sub-agent 的三层闭环：

| 层 | Skill 示例 | 机制要点 |
|----|-----------|---------|
| **采集层** | ai-news（11+ 并行源，跨源共振 +3 分、突破 +2 分，≥4 分入选，seen.json 去重）、podcast-batch（批量转录+分析）、web-collect、research（多源交叉验证） | 人从信息采集第一线撤出，只看提炼后的精华版并反馈 |
| **提炼层** | ai-practices（严格准入：需 URL、≥50 字、可复用非一次性新闻；子 agent 生成避免同质化，自动去重+索引） | 从资讯流中蒸馏出可复用最佳实践 |
| **应用层** | workspace-evolve（审计 CLAUDE.md/rules/skills/settings，对比官方+社区最佳实践后实施优化）、doc-writer、podcast-script、tool-builder 等 | **采集的知识反哺 agent 自身工作体系**——下次被调用时它已武装了最新方案 |

与本模式的关系：raw/ 的填充和 wiki 的演化都变成 agent 的日常作业，人的角色从"摄入者"上移为"方向确认者"。核心态度："在知识和范式高速变化的时代，与其追求深入理解每一个东西，不如追求**快速沉淀和验证**每一个有价值的东西。"应用层的 workspace-evolve 使闭环自指——知识库不仅存知识，还定期用知识改造自己的配置（与 [[loop-engineering]] 的 hill-climbing loop 同构：外部知识作为 trace 之外的第二种改进信号）。

---

## 关联主题

- [[agent-first-engineering]] — "代码仓库即记录系统"与本模式高度同构：AI 维护的 wiki ↔ AI 维护的代码仓库文档
- [[agent-architecture]] — 摄入/查询/校验操作本身可建模为 Agent 工作流
- [[tool-design]] — qmd 等 CLI 工具使 LLM 在 wiki 上的操作更高效，符合工具设计原则
- [[agent-evaluation]] — Lint 操作是对 wiki 质量的评估，与 Agent 评估方法论相通
- [[harness-engineering]] — CLAUDE.md/AGENTS.md 作为 Guide 的管理模式与 wiki Schema 层演化同构；Lint ≈ Computational Sensor
- [[compound-engineering]] — `/ce:compound` 的知识沉淀机制与 Ingest 操作同构：都将一次性开发经验持久化为可复用的结构化知识
- [[feedback-flywheel]] — 飞轮的"每次 AI 交互转化为共享知识"是 LLM Wiki Ingest 操作的团队级实现
- [[loop-engineering]] — "让 Agent 替我学习"闭环是 hill-climbing loop 的知识版：采集信号回写工作空间配置
- [[skills-classification]] — 三层闭环的每个环节都以 skill 为载体：采集/提炼/应用各司其职

---

## 来源（案例与印证部分）

- 李是希 / 腾讯云开发者: *自掏腰包一万元，拥抱 AI 这一年，我的工具、实践和思考* (2026-04-10)  
  https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247695194&idx=1&sn=030591ea76020210c5f06692fb30243f  
  原始抓取：`raw/拥抱 AI 这一年：我的工具、实践和思考.md`
- Harrison Chase / LangChain: *Wiki Memory* (2026-06-30)  
  https://www.langchain.com/blog/wiki-memory  
  原始抓取：`raw/wiki-memory.md`
