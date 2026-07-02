# HTML 作为 Agent 输出格式

Anthropic 的 Thariq Shihipar（@trq212，Claude Code 团队）提出：随着 agent 产出的 spec、计划、报告越来越大，**Markdown 已成为限制性格式——超过 100 行的 markdown 文件没人真正读完**，而读不下去的产物正是理解债的起点。他和 Claude Code 团队内部越来越多人改用 HTML 作为 agent → 人的沟通格式。文章标题即结论：**Stay in the loop**——HTML 让他"比以往任何时候都更在 loop 里"，是 [[loop-engineering]] 所警告的 comprehension debt / cognitive surrender 的直接解药：人读得下去，才会去读。

## 为什么是 HTML

1. **信息密度**：表格、CSS 设计稿、SVG 插图、代码块、JS 交互、工作流图、空间数据（绝对定位/canvas）、图片——"几乎没有一类 Claude 能读的信息不能用 HTML 高效表达"。反面案例：markdown 里 Claude 只能用 ASCII 画图、用 unicode 字符估算颜色
2. **可读性**：Claude 可以把结构组织成 tabs、插图、链接、移动端响应式——为"被读完"而设计
3. **易分享**：markdown 在浏览器里渲染不佳，HTML 传到 S3 就是一个可打开的链接；"spec/报告/PR 说明真正被人读掉的概率高得多"
4. **双向交互**：加 slider/旋钮调参，配 **copy-as-prompt / copy-as-JSON 按钮**把 UI 里的操作导出回 Claude Code——人在图形界面里做的决策闭环回 prompt
5. **数据摄入**（为什么用 Claude Code 而非 claude.ai/Claude Design 生成）：Claude Code 能吃进文件系统、MCP（Slack/Linear）、浏览器、git history 的全部上下文
6. **It's Joyful**：更有参与感和投入感，这本身就够了

## 用例谱系

| 用例 | 形态 |
|------|------|
| Spec / 规划 / 探索 | 不是一个 markdown plan，而是一张 **HTML 文件网**：先 6 个方向并排对比（各标注 tradeoff）→ 深入一个做 mockup → 最终实现计划；新会话实现时把这批文件全部喂入，验证 agent 也读它们获得更宽上下文 |
| 代码评审 / 理解 | 渲染 diff + 行内边注 + 按严重度着色 + 流程图；作者**给每个 PR 都附一个 HTML code explainer**，常好于 GitHub 默认 diff 视图 |
| 设计与原型 | HTML 表达设计再翻译到 React/Swift 等目标语言；slider/旋钮调动画参数 + copy 按钮导出参数 |
| 报告 / 研究 / 学习 | 跨 Slack/代码库/git history/网络综合成可读报告、交互式 explainer 或 slides；"为一次性阅读优化" |
| **一次性定制编辑器** | 为手头这一份数据造一个用完即扔的编辑界面：30 张 Linear ticket 拖拽分桶、feature flag 表单编辑器（依赖告警）、prompt 并排实时预览调优、给颜色/缓动曲线/裁剪区/cron/正则这类"文本难表达"的值做拾取器——**诀窍是永远以 export 按钮收尾**，把 UI 操作变回可粘贴的 prompt |

## 取舍（FAQ 精华）

- **Token 效率**：HTML 更贵，但表达力 + 被读概率的提升值回票价；1M 上下文窗口下增量不显著
- **生成时间**：比 markdown 慢 2-4x，作者认为值得
- **版本控制**：最大缺点——HTML diff 噪声大难 review（markdown 在这点上仍占优）
- **入门**：不需要专门做 /html skill，直接说"make an HTML file"即可；关键是想清楚这个 artifact 要干什么、你怎么用它
- **品味**：用 frontend design plugin；或让 Claude 从你的代码库生成一份 design system HTML，作为后续文件的参照

## 定位与张力

- 与 [[llm-wiki-pattern]] 的张力：wiki 模式选 markdown 是为了 **agent 可读写 + git 可 diff**；Thariq 的 HTML 主张针对的是 **人类单向消费**的产物（spec/报告/评审）。两者不冲突——机器间与存档用 markdown，给人读的终端产物用 HTML
- "Playgrounds"双向交互把 [[feedback-flywheel]] 的反馈采集嵌进了产物本身：读者调完参数，反馈以 prompt 形式直接回流
- 每 PR 附 HTML explainer，是 [[stateless-loop-mechanics]] 第四种死法（understanding debt，"唯一的 flag 是你的纪律"）的低摩擦对策：把"人工必读"从纪律问题变成体验问题

## 关联主题

- [[loop-engineering]] — comprehension debt / cognitive surrender 的解药面；"stay in the loop"即其口号
- [[stateless-loop-mechanics]] — understanding debt 死法的可读性对策
- [[context-engineering]] — 文件系统作为上下文接口；HTML 文件网 = 面向人的上下文分层
- [[llm-wiki-pattern]] — 输出格式选型的对照面：markdown 为机器与存档，HTML 为人类消费
- [[harness-frontend-patterns]] — HTML/前端产物的评估循环与设计评分
- [[claude-code-architecture]] — Claude Code 的上下文摄入能力是该工作流的前提

---

## 来源

- Thariq Shihipar (@trq212) / Anthropic: *Using Claude Code: The Unreasonable Effectiveness of HTML* (X.com, 2026-05-09)  
  https://x.com/trq212/status/2052809885763747935  
  示例集：https://thariqs.github.io/html-effectiveness/  
  原始抓取：`raw/Using Claude Code The Unreasonable Effectiveness of HTML.md`
