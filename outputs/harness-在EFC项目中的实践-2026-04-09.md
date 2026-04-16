# Harness 在 EFC 项目中的实践：从理论到落地的探索记录

**日期：** 2026-04-09（2026-04-10 追加第八~九阶段；2026-04-11 追加第十~十三阶段；2026-04-12 追加第十四阶段；2026-04-13 追加第十五阶段；2026-04-14 追加第十六阶段；2026-04-16 追加第十七~十八阶段：Sass 工具链升级 + 代码格式化统一）
**项目：** EFC 云管理平台（qiankun 微前端架构）
**试点子应用：** sms-web（系统管理与平台门户）/ cmp-web（第二份端到端完成的参考实现，2026-04-11）

---

## 前言

2026 年 4 月 8 日，我们完成了一份理论研究报告《什么是 Harness，如何在前端项目中增强 Harness 的应用》，系统梳理了 Harness 的六大配置面、Guides 与 Sensors 框架、LangChain 的 Build-Verify 循环等概念。

同一天，我们决定不再停留在理论层面——直接在 EFC 项目的 sms-web 子应用上实施完整的 Harness 工程化改造。本文记录这次从理论到落地的完整过程：遇到了什么问题、做了哪些妥协、最终形成了怎样的工程模式。

> **版本说明**：本文初版完成于 2026-04-09，记录了第一~第七阶段。4/10 追加第八~九阶段。4/11 追加第十~十三阶段。4/12 追加第十四阶段（skill 大瘦身 + 协议精化）。4/13 追加第十五阶段（PreToolUse 三层防护模型）。4/14 追加第十六阶段：基建配置统一（babel/prettier/tsconfig/alias）、Vite 开发环境可用性修复（Sass 警告静默、webpack 冲突、路由错误、WebSocket proxy）、scr-web/main-web/form-web 轻量 harness、工程差距分析。4/16 追加第十七阶段：Sass 工具链统一升级（sass@^1.83.0 + sass-loader@^10.4.1）、vue.config.js `prependData` → `additionalData` 适配、SCSS 语法现代化（`@use` → `@import`、`>>>` → `::v-deep`/`:deep()`）、silenceDeprecations 统一补齐、main-web commitlint。4/16 同日追加第十八阶段：基于健康检查理论的代码格式化统一（prettier printWidth 300→120、ESLint indent 关闭、全量格式化 + 级联修复）。当前版本反映到 2026-04-16 第十八阶段的最新状态。

---

## 一、起点：sms-web 的 Harness 缺口分析

改造前，sms-web 的状态是典型的"无反馈"工程：

| 维度 | 改造前状态 |
|------|-----------|
| 类型系统 | 560 处 `: any`，无 generated 类型文件 |
| 测试 | 0 个测试文件 |
| pre-commit | 仅 lint-staged（ESLint） |
| ESLint 规则 | 无架构约束规则 |
| Claude Code Hooks | 无 |

我们对照 CLAUDE.md 中的 5 条禁止事项，逐一检查是否有对应的 Sensor：

| 禁止事项 | 现有 Sensor | 缺口 |
|---------|------------|------|
| 禁止 views 中直接调用 request | 无 | ESLint `no-restricted-imports` |
| 禁止使用 setTimeout/setInterval | 无 | ESLint `no-restricted-globals` |
| 禁止新建 Service 文件使用 JS | 无 | 脚本检测 |
| 禁止跳过 data.success 检查 | 无 | 推断型 Sensor（复杂） |
| 禁止 Vue watch 触发 methods | 无 | 推断型 Sensor（复杂） |

前三条可以用 Computational Sensor 覆盖，后两条需要 Inferential Sensor。我们决定先做前三条，快速建立反馈回路。

---

## 二、改造过程

### 第一阶段：建立基础设施

**目标**：让每次 commit 都经过三道关卡。

**做了什么**：
1. `.eslintrc.js` 添加 `no-restricted-imports`（views/ 禁直接 import request）和 `no-explicit-any: error`（services/ 禁止 any）
2. `package.json` 配置 `pre-commit: lint-staged && tsc --noEmit && pnpm run test`
3. 安装 `vitest@0.12.10`（唯一兼容 Vite 2 + Vue 2 的版本）
4. `vite.config.ts` 添加 test 配置，reporter 设为 `dot`（沉默设计：成功无输出，失败才报错）

**遇到的问题**：
- `setTimeout` 的 ESLint 规则最终被移除——项目中有合理的 setTimeout 使用场景（如防抖），全局禁止过于严格
- vitest 版本选择耗费时间，0.13+ 不兼容 Vite 2，最终锁定 0.12.10

### 第二阶段：生成类型文件

**目标**：为所有后端微服务生成 TypeScript 类型定义。

**做了什么**：
1. 用 `openapi-typescript@5` 从 Swagger 端点直接生成 sms、ims 的类型
2. 从 Java 源码（Entity/DTO/VO 类）为 cms、mcs、cop、cos、fms 生成类型
3. 为外部集成系统（dms/nms/soc）创建 `external.d.ts` 占位

**遇到的问题**：

这一步是整个改造中最曲折的部分：

1. **代理拦截**：本机代理（Clash/V2Ray）会拦截对内网 IP 的请求，必须加 `--noproxy` 参数。这个问题花了不少时间排查。

2. **Spring Boot 兼容性 bug**：cms 服务的 `@EnableSwagger2` 与 Spring Boot 2.6+ 存在已知兼容性问题，`/v2/api-docs` 返回 404。最初以为是 token 问题，调查后发现是 springfox 的 bug。

3. **v5 vs v6/v7**：openapi-typescript v6/v7 不支持 Swagger 2.x（只支持 OpenAPI 3.0+），必须用 v5。

这些踩坑经验最终沉淀为 `efc-api-types` 和 `efc-backend-connect` 两个 skill。

### 第三阶段：JS→TS 迁移 + 类型标注

**目标**：将 services/ 下所有 .js 文件迁移为 TypeScript。

**做了什么**：
1. 修改 `shims-ajax.d.ts`，将 request 方法从双泛型 `<T, R>` 改为单泛型 `<R>`
2. 按子目录（system/、services/、task/、platform/）分批迁移
3. 跨服务接口用 `Record<string, unknown>` 替代 `any`

**关于单泛型的决策过程**：

原始签名是 `get<T = any, R = Base.IResponseData<T>>`，调用时必须写 `request.get<any, Base.IResponseList<Tenant>>`。第一个 `any` 纯占位，但如果启用 `no-explicit-any` 就会报错。

我们最初尝试改为 `<T = unknown, R = ...>`，但发现所有未标注泛型的调用（如 `request.get(url)`）的 `res.data` 会变成 `unknown`，导致大量报错。最终回退为 `T = any` 保持兼容，改为单泛型 `<R = Base.IResponseData>` 方案——调用处只需写一个泛型参数。

**platform/index.ts 的特殊处理**：

这个文件有 3228 行，是从其他应用复制的通用基础设施 API 层。我们为它单独开了一个 agent 处理，按服务前缀（`/ims/v1/`、`/cms/v1/`）分组标注。

### 第四阶段：测试覆盖

**目标**：为所有 service 文件编写测试。

**做了什么**：
- 41 个测试文件，1313 个测试用例
- 统一 mock 模板：`vi.mock('utils/request')` + `vi.mock('utils/index')`
- 测试重点是 URL 构造和参数传递

**遇到的问题**：

`vi.mock` 的 hoisting 机制导致了一个反直觉的 bug：如果在 `vi.mock` factory 外部定义 mock 变量（如 `const mockRequest = vi.fn()`），再在 factory 内引用，会触发 `Cannot access before initialization`。原因是 vitest 会将 `vi.mock` 调用提升到文件顶部，但变量声明不会被提升。

解决方案：要么把 mock 定义放在 factory 内部，要么用 `import` 获取 mocked 模块。

### 第五阶段：类型精确化 + 全量测试覆盖（4/10 补充）

**目标**：将第三阶段留下的"占位类型"（无泛型返回值、`Record<string, unknown>` 参数）精确化为后端实体类型，并为所有 service 文件补齐测试。

**做了什么**：

1. **函数入参 any 全量消除**：1906 处 `: any` 参数全部替换为 `number`、`string`、`Base.IListParams`、`Record<string, unknown>` 等具体类型
2. **类型精确化扫描**：遍历 @/types/*.generated.d.ts 中 1109 个 definitions，将 URL 路径与实体类型做匹配——例如 `/ims/v1/volumes` → `Volume`、`/cos/v1/tenants` → `Tenant`
3. **后端源码补充**：对 generated 文件中缺失但后端存在的类型（如 `Brand`、`CpuSpec`、`MemSpec` 等物理机规格），直接从 `EFC-backend/bocloud.ims/` Java 源码确认后引用
4. **测试全量覆盖**：从 41 个 spec 文件扩展到 146 个，覆盖所有 service 目录

**类型匹配原则**（三级优先级）：
1. **@/types 优先**：先在 ims/sms/cos/cms/cop/fms/mcs 七个 generated 文件中查找
2. **后端源码兜底**：generated 中没有的，去 `EFC-backend/` 对应模块的 Entity/DTO 类确认
3. **保留泛型**：确实找不到匹配类型的（如 `/nms/v1/` 外部系统、`/ams/v1/` CMDB、`/rms/v1/` 报表），保留无泛型形式

**执行方式**：

类型精确化和测试生成分别使用 4+3=7 个并行 sub-agent 执行，按目录拆分：
- platform/（ims 为主，533 个 definitions）
- resource/ + monitor/（ims/cms/mcs）
- system/ + services/ + task/（sms/cos/cop/fms）
- soa/ + report/ + cmdb/ + 其他（cos/cms）

整个过程最终产生约 2150 次精确类型替换，涉及 ~110 个 service 文件。

### 第六阶段：Claude Code Hooks

**目标**：让 agent 在编码过程中实时获得类型反馈。

**做了什么**：
在 `.claude/settings.json` 中配置 `PostToolUse` hook——每次 Claude 修改 `.ts` 或 `.vue` 文件后，自动运行 `tsc --noEmit --skipLibCheck` 和 `eslint`。

**与 pre-commit 的区别**：

| 机制 | 触发时机 | 反馈对象 |
|------|---------|---------|
| pre-commit hook | `git commit` 时 | 开发者 |
| Claude Code PostToolUse hook | Claude 每次编辑文件后 | Claude 自己 |

pre-commit 是给人的最后防线，PostToolUse 是给 agent 的实时反压。

**验证 hook 是否生效**：

直接让 agent 引入一个类型错误（如 `const x: string = 123`）来测试。有趣的是，如果提示词是"把类型改成 any"，agent 会因为读到 CLAUDE.md 的禁止规则而拒绝执行——这恰好证明了 Guides（前馈）层在正常工作。要测试 Sensor（反馈）层，需要绕过 Guides。

### 第七阶段：知识库与 Skill

**目标**：让未来的 agent 自动获得上下文。

**做了什么**：
1. 创建 `sms-web/CLAUDE.md`，反向链接 `.memory/apps/sms-web.md`
2. 更新 `.memory/apps/sms-web.md`，添加 Harness 工程化章节
3. 更新 `efc-api-types` skill，将标注模式从双泛型改为单泛型
4. 创建 `efc-harness` skill——诊断子应用状态 + 生成可执行提示词

### 第八阶段：项目级配置 Harness（4/10 补充）

**背景**：前七个阶段都在改 **sms-web 的源码**，让代码本身可以被验证。但还有一层一直没碰——**Claude Code 配置栈本身**（CLAUDE.md / rules / skills / hooks）。这一层的"代码"是给 AI 看的，它也会漂移、也会长出重复、也会写错。

这一阶段借助 `/health` skill 对项目的六层配置做了一次系统审计，把发现的问题逐条修复。本质上是**把 Harness 的反馈理念从"代码→Sensor"扩展到"配置→Sensor"**——配置栈自己也需要一个 meta 层的校验回路。

**发现的问题与修复**：

| # | 问题 | 根因 | 修复 |
|---|------|------|------|
| 1 | `sms-web/CLAUDE.md` 只有 3 行，且只有 sms-web 有嵌套 CLAUDE.md | 第七阶段习惯性复刻，实际没有 sms-web 独占信息 | 删除该文件，业务知识由 `.memory/apps/sms-web.md` 承担 |
| 2 | PostToolUse hook 硬编码 `sms-web` 绝对路径 | 第六阶段只为试点写的，未泛化 | 改为 `${CLAUDE_PROJECT_DIR}` + 动态 APP 提取，对所有 `*-web` 子应用生效 |
| 3 | `.claude/CLAUDE.md` 没有输出语言声明 | 隐式依赖用户语言匹配 | 顶部增加 `## Communication` 章节 |
| 4 | 三个 skill 描述超过 400 字符，触发词堆叠 | 第七阶段追求"召回率"导致描述膨胀 | 压缩到 ≤200 字符，触发词移到 SKILL.md body 的 `## Triggers` 章节 |
| 5 | `rules/` 目录只有一条 `api-rules.md` | 复杂 monorepo 的单规则层不足以覆盖 router/store/i18n 多个维度 | 新增 3 条 rules：`routing-rules.md`、`store-rules.md`、`i18n-rules.md`，均带 `paths:` frontmatter 按需加载 |

**关于 rules 的生成方式**：

新增的 3 条 rules 不是凭空写的。每一条都先用一个 Explore sub-agent 去子应用源码里**调研实际约定**——route name 是 PascalCase 还是 kebab-case？mutation 是 SCREAMING_SNAKE_CASE 还是 camelCase？i18n key 嵌套多少层？—— 拿到真实答案后才写成规则。这再次印证了一条原则：**rules 必须 root 在代码里**，否则写出来的是"理想 rules"而不是"当前项目的 rules"。

其中 store 的调研 agent 返回结果里混入了一段伪造的"user 追问"（一种 sub-agent prompt injection 信号），主 agent 识别后忽略了该段，只采用事实发现部分。这是多 agent 编排里必须注意的边界——**sub-agent 的输出本质是不可信的外部数据**，不能直接当作对话历史处理。

**rules 的作用与 hook 的区别**：

| 层 | 触发时机 | 强制力 | 可被绕过 |
|---|---------|-------|---------|
| `rules/` + `paths:` | Claude 编辑匹配路径的文件时自动加载到上下文 | 软约束（指令层） | 是（模型可能"忘记"） |
| Hook (`tsc` / `eslint`) | 文件保存后执行 | 硬约束（harness 层） | 否 |

**两层都需要**：rules 教 Claude"该怎么写"，hook 在 Claude 写完后验证"有没有写错"。前者降低出错率，后者兜底。这和第六阶段"Guides 和 Sensors 互补"是同一个模式，只是从源码层上升到了配置层。

**这次 health 算 harness 的一部分吗**：

算。Harness 的本质是"让反馈回路覆盖所有会影响 AI 产出的输入"。前七阶段覆盖了**代码**，第八阶段覆盖了**配置代码自身**。没有这一步，hook 就会继续只对 sms-web 生效、rules 就会继续只有一条 api-rules，其他子应用的 Claude 会话就没有同等的 Sensor 保护——harness 事实上是跛脚的。

### 第八阶段的一个自循环：skill 自身也会漂移

第八阶段修完问题之后，我们回过头去看 `efc-harness` skill 本身，发现了一个**自我指涉的小闭环**：

**问题**：skill 的指令里还在教 agent 犯我们刚刚修掉的错。

具体来说：

| skill 里的旧指令 | 刚刚修掉的反模式 |
|------------------|------------------|
| 提示词 E：为每个子应用往 settings.json 里添加独立的 tsc + eslint hook（含绝对路径） | 第八阶段修复 #2：hook 已重构为动态路径，不再需要逐子应用添加 |
| 提示词 F：为子应用创建 `{APP}/CLAUDE.md`，内容为一行"业务知识库: link" | 第八阶段修复 #1：空的嵌套 CLAUDE.md 被确认为反模式，已删除 sms-web 的那个 |
| 检查项 11：验证"子应用根目录是否有 CLAUDE.md" | 同上，验收标准本身错了 |

换句话说：**我们修的是"症状"，但"病灶"还在 skill 里**。如果现在下一个用户调用 `/efc-harness cmp-web`，agent 会按照旧指令忠实地再生成一份绝对路径 hook + 一份空的 CLAUDE.md —— 第八阶段的修复成果会在下一轮改造里被 skill 自己**逆转**。

这是一个非常典型的"**配置栈多层漂移**"现象。它揭示了一个容易忽视的事实：

> 在有 skill / rules / guide 这类 meta 配置的项目里，**修 bug 必须同时修"产生 bug 的指令模板"**，否则下次还会按模板再生成同一份 bug。单纯修复实例是无效的。

**修复方式**：把 `efc-harness` skill 的检查项 10、检查项 11、提示词 E、提示词 F 全部改掉，并追加**提示词 G：配置层健检**，强制每次子应用改造收尾时跑一遍 `/health`。这样下次 cmp-web / cms-web 改造结束时，skill 主 agent 会主动提醒用户再做一次配置审计，把自己可能引入的漂移捕捉住。

**这一步的意义**：第八阶段从"只审计源码"扩展到"审计配置栈"，本次自循环再扩展一层——**审计"用于生成配置的 skill 本身"**。到这里，Harness 的反馈回路终于收敛成一个完整的圈：

```
源码（sms-web/src）
  ↑                       ↓
  tsc/eslint hook     .claude/rules
  ↑                       ↓
.claude/settings.json  .claude/skills
  ↑                       ↓
     /health skill（meta sensor）
           ↑       ↓
           └──( 自审 )
```

最外层的 `/health` 既审计配置栈，也审计 skill 自身——包括 `efc-harness`、包括 `/health` 自己（理论上）。这种"让 sensor 也被 sensor 覆盖"的结构，就是 Harness 理论里 **Back-pressure 的极限形态**。

**一条落地习惯**：从第八阶段起，任何对 `.claude/skills/*.md` 的修改都必须触发两件事：
1. 跑 `/health`，确认新 skill 指令与现有配置栈一致
2. 用自然语言反问一次："如果 agent 严格按这个新指令执行，会不会生成上次我们刚删掉的东西？"

第二步是 agent 做不了的——它**没有**"上次删掉了什么"的记忆。这是目前 Harness 回路里**人必须补位**的一个节点。

### 第九阶段：基础设施层 + 全量 .ts + 全局零 any（4/10 补充）

第八阶段解决的是"配置栈自身的漂移"，但 sms-web 源码本身其实还差两层没做：

1. **基础设施层**：`src/common/utils/`、`src/store/`、`src/router/`、`src/permission.js` 这些被所有 services / views 依赖的 `.js` 文件
2. **业务表达层**：`src/views/`、`src/filters/`、`src/validate/`、`src/directive/`、`src/mixins/`、`src/common/components/` 下的 utils、`src/lang/`、入口文件（`main.js` / `public-path.js` 等）

前七阶段让 services/ 零 any 零 .js，但数据进入 store → 流经 router → 到达 view 的路径上，只要中间某层还是 .js，类型在边界处就断了。agent 在那一层做修改时，tsc / eslint 都无法保护——错误要到运行时才暴露。

这一阶段一次性把这两层都补齐，让整个 sms-web 成为**端到端的类型强保护系统**。

#### 9.1 基础设施层（H1 → H2 + H3）

按依赖层次分 3 个子步骤，严格按顺序执行：

- **H1：`src/common/utils/` JS→TS**——叶子依赖，必须最先。被所有 services 调用（request / wrapperParams / downloadFile / auth / day / crypto 等）
- **H2：`src/store/` JS→TS**——Vuex 3 + Vue 2.6 + @vue/composition-api。新增 `src/store/types.ts` 定义 RootState + 各模块 State interface，mutations / actions 的 payload 全部标注类型。不引入 `vuex-module-decorators` 或 `vuex-class`，保持最小改动
- **H3：`src/router/` + `src/permission.js` JS→TS**——路由配置用 `RouteConfig[]`；新增 `shims-vue-router.d.ts` 扩展 `RouteMeta`（title / icon / permission / noCache 等字段）；导航守卫的 `to/from/next` 标注 `Route` / `NavigationGuardNext`

H1 完成后 H2 和 H3 可并行。全部完成后**必须**重跑 `pnpm run test`——services 的 mock 依赖 utils，任何 utils 签名变化都可能影响测试。

**选择这一层作为"下一步"的理由**：迁移 views 本身（Vue 2 Options API）改造成本极高，ROI 差。而基础设施层迁移后，services 的类型能一路传到 view——**性价比最高的下一步**。

#### 9.2 业务表达层（全量 .ts 化 + 全局零 any）

规模：32 个 .js 文件 + ~112 处 any 残留。通过"**先派 3 个并行 agent 做 JS→TS 纯转换，再派 1 个 agent 清 any**"的 subagent-driven 模式，在一个会话内完成。

执行的 7 个 Phase：

| Phase | 动作 | 执行者 |
|---|---|---|
| 1 | `.eslintrc.js` 全局开启 `no-explicit-any: error` + 删除确认的死代码 | 主会话 |
| 2 | 改 `shims-*.d.ts`（`Window` 扩展 / element-ui locale / 新增 ambient 声明） | 主会话 |
| 3 | 按目录分片做 JS→TS 纯转换（每个 agent ~10 个文件） | 3 个并行 sub-agent |
| 4 | pre-flight `tsc --noEmit`，修连锁错误（通常 5-10 个） | 主会话 |
| 5 | 清业务 `.ts` + `.vue` 的存量 any | 1 个 sub-agent |
| 6 | 最终 `tsc + eslint + pnpm test` 三重验证 | 主会话 |
| 7 | 更新 `.memory/apps/sms-web.md` + 跑 `/health` | 主会话 |

**从这一阶段提炼的关键坑位（10 条）**，后续写进了 `efc-harness` skill 的提示词 I，供其他子应用复用：

1. **lang/ 目录的 rule 冲突**：`.claude/rules/i18n-rules.md` 原写"语言包用 .js 默认导出"。改 `lang/*.js → lang/*.ts` **必须同时改这条 rule**，否则下一轮 agent 会按旧 rule 再生成 .js。已修复为 `.{js,ts}`——这又是一次"修实例必须同时修模板"的印证
2. **Vuex store state 类型用 `Record<string, unknown>` 兜底**：不要一次性写完 RootState 全类型，ROI 低。对 `store.state.xxx` 的访问改用**局部类型断言** `(store.state as { permission: { buttons: string[] } }).permission`，断言不是 any，合规
3. **Vue 2 + Vuex 3 的 `this.$store` 类型**：mixin / hook 里访问 `this.$store` 时，Vue 2 `this` 默认不含 `$store`。解决：`type VueWithStore = Vue & { $store: Store<unknown> }` + `computed: { xxx(this: VueWithStore) { ... } }`
4. **`ComponentOptions<Vue>` mixin 的 `this` 收窄失败**：硬写 `this: MyMixinType` 会和 `ComponentOptions` 默认签名冲突。**改用 `Vue.extend({ data, methods })`**，Vue.extend 会自动推断 this
5. **element-ui 的 locale 包没有 .d.ts**：在 `shims-vue.d.ts` 里为 `element-ui/lib/locale/lang/en` 和 `zh-CN` 各加一条 `declare module` 即可
6. **`public-path.ts` 的 `__webpack_public_path__` 已在 `@types/webpack-env` 里声明**：不要在文件里再 `declare const`，会触发 TS2451。直接赋值即可（加 `// eslint-disable-next-line no-undef` 抑制 eslint 的 no-undef）
7. **`.eslintrc.js` 的 no-explicit-any 扩展方式**：从 services/ 专属 override **提升到顶层 `rules`**，同时添加豁免 override：`shims-*.d.ts` / `*.generated.d.ts` / `**/*.spec.ts`。**不豁免** `.vue` 或业务 `.ts`
8. **.vue 里 95% 的 any 是 6 种机械形态**：`.then((data: any))` / `this.$refs.xxx as any` / `list: [] as any[]` / `map: any = {}` / `(row: any) => ...` / `(window as any).xxx`——可批量替换
9. **Vue 2 + TS 的老 eslint 冲突**：`const x = ref<Vue & { m: () => void } | null>(null)` 会触发 `func-call-spacing` 误报（eslint 把 `<` 当 JSX）。解决：抽出类型 alias。同样 `roleTable.value?.toggleRowSelection()` 可能触发 `no-unused-expressions`
10. **`**/*.d.ts` 要禁用 `no-useless-constructor: off`**：ESLint 6.8 的该规则在 ambient class constructor 上会 crash，这是已知兼容性坑，**所有子应用都要加**

**豁免区**（不要尝试清理）：
- `src/common/types/shims-*.d.ts`——ambient 声明技术上需要 any（`declare module '*.vue' { const x: any }` 是 Vue 2 + TS 标准写法）
- `src/types/*.generated.d.ts`——openapi-typescript 生成物，改了会被覆盖
- `**/*.spec.ts`——vitest mock 语义上是"故意不关心类型"

#### 9.3 第九阶段的意义

到第九阶段收尾时，sms-web 达到了一个之前没有的状态：**整个 `src/` 目录 0 个 .js 文件、业务代码 0 处 any、3 层 sensor（tsc / eslint / pnpm test）、5 层 guide（CLAUDE.md / 4 条 paths rules）**。第二阶段的 `efc-harness` skill 也同步新增了检查项 12（基础设施层）、检查项 13（全量零 any），以及提示词 H1/H2/H3 和提示词 I，让其他子应用可以复用这条路径。

但这一阶段有一个明确的 ROI 判断：**不是所有子应用都该做第九阶段**。views 的改造风险较高（要动 .vue 的 `<script>` 段、大量存量 any），**仅在当前版本已稳定、近期不打算大改业务功能时做**。sms-web 因为改造时正处于功能收敛期，做这一步成本低；其他子应用如果在活跃迭代中，停留在第一阶段（services + 基础设施层零 .js 零 any）就够了。

这也是我们在 skill 里把"第一阶段 / 第二阶段"明确分开的原因：**所有子应用都应该达到第一阶段，第二阶段是可选的"最后一公里"**。

### 第十阶段：skill 自瘦身 + 全量覆盖策略（4/11 补充）

第八阶段提出了"修 bug 必须同时修产生 bug 的指令模板"，第九阶段借它解决了 `efc-harness` skill 里几条过时指令。但第九阶段之后，skill 文件本身还有两个积压的问题没处理：

1. **膨胀**：到第九阶段结束时，`SKILL.md` 已经有 555 行，提示词 I 单独占 68 行，里面塞了 10 条 sms-web 改造踩的坑。这份 skill 以后要被诊断其他子应用的每一次调用加载到上下文——每一次主 agent 调用 `/efc-harness cmp-web`，都要先吞下 68 行只有做第二阶段时才用得上的内容
2. **services 复制策略自相矛盾**：提示词 C 的旧指令是"先 `cp -r sms-web/src/services src/services-new/`，然后对比差异、保留子应用独有的、用 sms-web 版本替换两边都有的"。但在 sms-web 完成 harness 改造的过程中，我们已经**把其他子应用（cmp / cms / cop / cos / csc）用到的接口增量合并进了 sms-web 的 services/**——也就是说 sms-web 的 services/ **事实上已经是超集**，再让 agent 做"对比差异"就是浪费算力

第十阶段就是一次针对 skill 文件自身的 **refactor + 事实对齐**。

#### 10.1 主文档瘦身：phase2 抽离

把"第二阶段：全量 .ts + 全局零 any"的内容（含提示词 I、10 条坑位、Phase 1-7 执行模式、.vue any 六种形态表）从 `SKILL.md` 主体**全量搬迁**到同目录的新文件 `phase2-full-ts-zero-any.md`。主 `SKILL.md` 里只保留一行引用：

```markdown
**第二阶段（可选）**：第一阶段完成且版本稳定后，考虑 [phase2-full-ts-zero-any.md](phase2-full-ts-zero-any.md)。
```

同时在 SKILL.md 开头明确**"本 SKILL.md 主体只覆盖第一阶段"**，检查项从 13 项缩回 12 项（第 13 项"全量 .ts + 全局零 any"不再属于基线诊断，而是第二阶段的前置自检）。

**效果**：主 SKILL.md 从 555 行缩到 415 行左右，每次 `/efc-harness` 调用加载的内容减少 1/3。第二阶段相关 agent 只在用户明确决定走第二阶段时才去加载 `phase2-full-ts-zero-any.md`。这是典型的 **progressive disclosure（渐进式披露）**——Harness 理论里 Skills 层的核心设计原则，第十阶段把它从"skill 之间"下沉到了"skill 内部"。

#### 10.2 services 复制策略：从"增量合并"到"全量覆盖"

旧的提示词 C 写的是：
```
cp -r ../sms-web/src/services/ src/services-new/
对比 src/services/ 和 src/services-new/，确认哪些独有、哪些共有、哪些 sms-web 独有但不需要...
```

新的提示词 C 写的是：
```
sms-web 的 services/ 是完整超集——其他子应用（除 scr/main/form-web）使用的接口
都已增量合并进去。不需要对比差异、不需要保留原有文件，直接全量覆盖即可。

第一步：备份 mv src/services src/services.bak
第二步：复制 cp -r ../sms-web/src/services src/services
第三步：tsc --noEmit --skipLibCheck
第四步：eslint 零 any
第五步：若通过则 rm -rf src/services.bak
```

**关键变化**：不再让 agent 做"差异对比"这一步——sms-web 的 services 目录在改造期间已经吸收了所有其他子应用的接口，对比本身是伪工作量。`mv` 备份 + 直接覆盖的方式比"临时目录 + 人工合并"快得多，且 tsc/eslint/test 三重验证已经能兜底。

**同时引入 fallback 闭环**：新提示词 C 最后一段写明——**"如果发现本子应用用到的某个接口在 sms-web 里找不到"（即 sms-web 不是真的超集）**：
1. 不要把旧的 .js 复制回来
2. 在本子应用里新建 .ts 文件并按 efc-api-types skill 的规则标注类型
3. 提交时单独列出"sms-web 缺失接口清单"反馈给用户，后续需要合并回 sms-web 保持超集不变

这一段在形式上是"异常处理"，在实际意义上是**把"保持 sms-web 是超集"这个不变式显式变成 skill 的一部分**。以前 sms-web 是超集靠人工记忆维护，未来如果 cmp-web 新加一个接口没同步回 sms-web，下一次 cop-web 改造时就会踩坑。现在这个 fallback 路径保证了任何超集破损都会被 agent 自动检测并上报给用户，形成一个**人在回路的不变式维护机制**。

#### 10.3 无对应物时的 fallback：结构最相似的文件 + 数量警告

sms-web services/ 是超集并不意味着 sms-web 的**全部** `src/` 都是超集。第十阶段实际推演 cmp-web 改造路径时发现一个空洞：`cmp-web/src/store/modules/` 下有 `platform.js`、`graph.js`（多云纳管特有的状态模块），`sms-web/src/store/modules/` 里**完全没有**——不是"类似但字段不同"，是"根本不存在对应文件"。

原来提示词 H2 的指令是"直接参考 sms-web 的 src/store/ 同路径文件抄写结构"，对这种情况是**空指针**。

第十阶段给 SKILL.md 加了一段显式的 fallback 规则（放在文档开头"复制策略"旁边，保证必读）：

> **sms-web 无对应物时的 fallback**（主要针对 store / router 这类基础设施文件）：当目标子应用有 sms-web 完全没有的模块（例如 cmp-web 的 `store/modules/platform.js` / `graph.js`），"抄 sms-web 结构"是空指针。此时：
> 1. **以同目录下结构最相似的文件为模板**（例如参考 `sms-web/src/store/modules/tagsView.ts` 的 namespaced module 骨架）
> 2. **在最终交付时列出所有无参考源的文件**，用一段 `## 无参考源清单` 汇报给用户
> 3. 规模明显超出 sms-web（基础设施 JS 文件数 > 50、router/module 下 > 30 个文件等）的子应用，**必须先统计数量并警告用户**："本次改造规模是 sms-web 的 N 倍，建议分批执行"

这条规则解决的不是"怎么迁移"的技术问题——技术上 agent 完全能写 Vuex module，它解决的是"**什么时候应该把控制权交还给用户**"：

- 规则 1 告诉 agent：找不到直接模板时，用最近邻做兜底，不要卡死
- 规则 2 告诉 agent：无模板的文件必须**显式上报**，不能静默迁移——因为没模板 = 没有 sms-web 的类型规范做保证，用户需要人工 review
- 规则 3 告诉 agent：当目标子应用规模远超 sms-web 时，**先停下来让用户确认策略**，不要闷头按提示词模板跑到上下文爆掉

规则 3 背后有一个我们第九阶段差点犯的错误：sms-web 第二阶段的 32 个 .js 文件 + 112 处 any 是"一个会话内可完成"的规模；如果 cmp-web 的基础设施层有 150 个 .js，agent 按照同样的"3 个并行子 agent"模式跑，很可能每个 agent 都会因为上下文耗尽而中途退出，留下半成品。第十阶段把这条"规模警告"前置到 skill 最顶部，**让 agent 在动手之前先做规模估算**，是 Harness 里典型的"**failfast 前置**"思想——错误越早被报出来，恢复成本越低。

#### 10.4 检查项 8 的依赖关系显式化

旧的检查项 8 写的是"运行 `npx eslint src/services --ext .ts`，0 个 `no-explicit-any` error"。这个检查在**检查项 1 未通过**（即 services/ 下还没启用 `no-explicit-any: error`）的情况下会**假通过**——因为规则根本没开，eslint 跑不出任何 error，报告会显示 ✅，但实际上 services/ 里可能还藏着几百处 any。

第十阶段给检查项 8 加了一行显式依赖：

> **依赖检查项 1**：若项 1 未通过（规则未启用），本项直接标 ❌ 并在详情里说明"待项 1 启用后复查"

这是一个**reporter 层面的改动**——让诊断输出不仅反映"规则通不通过"，还反映"这条规则是否**有意义地**通过"。Harness 里 sensor 的可信度不仅取决于实现正确性，还取决于**sensor 是否处于 armed 状态**。第十阶段第一次在 skill 诊断逻辑里引入这个概念。

#### 10.5 第十阶段的意义：从"doc-as-reference"到"doc-as-program"

如果把第八阶段看作"给配置栈加 meta sensor"、第九阶段看作"把源码的反馈回路拉到端到端"，那么第十阶段本质上是一次**对 skill 文档格式的工程化**：

| 维度 | 第十阶段之前 | 第十阶段之后 |
|---|---|---|
| 主文档加载成本 | 每次调用 555 行全量加载 | 415 行主干 + 按需加载 phase2 |
| services 复制指令 | 描述性（"对比差异"），执行成本高 | 命令式（"全量覆盖 + 三重验证"），可直接复制执行 |
| 超集不变式维护 | 隐式（靠人工记忆） | 显式（skill 内置 fallback 上报机制） |
| 无对应物处理 | 未定义，agent 会卡死 | 三层 fallback + 规模警告 |
| 依赖检查 | 无，项 1 失败会掩盖项 8 真实状态 | 项 8 显式 `depends on 项 1` |

第十阶段让 skill 从"**一份给人看的操作手册**"，更进一步变成"**一份给 agent 执行的半程序**"——每一条指令都考虑了"如果 agent 严格按字面执行会发生什么"，并给出退化路径。

**这一阶段与 skill 演化的自循环**：第八阶段说"修完实例必须修模板"，第九阶段开始在实战中印证（`i18n-rules.md` 的 `.js` → `.{js,ts}` 修正）。第十阶段把这个动作**前移**了——不是等 skill 写错被实战发现才修，而是每完成一次子应用改造、每合并一次新接口进 sms-web 之后，**主动回头审计 skill 是否和新事实保持一致**。这其实就是把"修 bug 必须修模板"升级成了"**每次积累新事实都必须同步到 skill**"。

这条准则在人机协作的语境下特别关键。因为 skill 文件就是未来 agent 的"记忆"——人积累的事实如果不写进 skill，下一次 agent 拿到手的仍然是旧版本的世界模型，就算它严格按指令执行，产出也会系统性地滞后于现实。

一条可以操作的准则："**agent 做完一轮事情之后，不是看 agent 有没有做对，而是问‘这次 agent 经历的东西，有没有什么是下一轮 agent 必须知道的？如果有，它应该出现在哪个 skill 的哪一段？’**"。第十阶段的四项修改全部是这个问题的产物。

### 第十一阶段：skill 从"提示词生成器"进化为"自动执行器"（4/11 深夜追加）

第十阶段给 `efc-harness` 做了内容层的瘦身和事实对齐，但 skill 的**执行模型本身**还停留在 3.0 模式——诊断完之后生成一串提示词，用户手动把提示词复制到新 agent 里粘贴执行。这套模式有几个积压的痛点：

1. **用户仍是 orchestrator**：skill 输出"A 的提示词、B 的提示词、C 的提示词..."，用户要自己记住 DAG 顺序、自己手工拷贝、自己判断哪些可以并行
2. **失败处理全靠用户**：某个步骤 subagent 返回错误，用户要自己看报告、自己决定是"改一下提示词再试"还是"放弃这步继续下一步"
3. **中途有大量暂停点**：每一步执行完都要等用户切回来看结果、决定下一步，一次完整改造往往跨越半天甚至几天
4. **知识库更新和配置审计容易漏**：F（知识库条目）和 G（/health 配置健检）这两步在 3.0 模式里写成"最后记得跑一下"，现实是 80% 的时候会被遗忘，因为它们不产生代码

第十一阶段就是一次对 skill **执行模型**的重写。核心承诺一句话：

> **从调用到最终汇报打印，主 agent 0 个人工暂停点，全程不问用户任何问题**。

这句话听起来简单，落地要求 skill 文件本身从"给人读的操作手册"进一步演化成"**给主 agent 读的编排程序 + 给 subagent 读的任务模板**"的双层结构。整个 SKILL.md 的语法、契约、失败处理机制都要为"机器执行"而重新设计。

#### 11.1 执行 DAG：把步骤间依赖写成图

旧的 3.0 模式里，A~I 这些步骤是一条"推荐顺序的线性列表"，并行只是"用户可以自己决定要不要开两个 agent"的建议。11.1 把这些依赖**显式绘制成 DAG**：

```
[A 配置] → [B 类型] → ┬→ [C services 覆盖] ──→ [D 测试]
                       └→ [H1 utils] → ┬→ [H2 store]
                                        └→ [H3 router]
                                              ↓
                                          [F 知识库]
                                              ↓
                                          [G /health]
```

**并行点和串行点写成表格**：
- C 和 H1 在 B 完成后**同时启动**（主 agent 在单条消息里同时发起两个 `Agent` 调用）
- D 在 C 成功后启动，与 H2/H3 并行
- H2 和 H3 在 H1 成功后同时启动
- F 必须等 C/D/H1/H2/H3 全部到达终态（成功 / 失败 / 因依赖跳过）才启动
- G 是终点，通过调用 `/health` skill 完成

**这个 DAG 的意义**：主 agent 不再需要"思考"下一步做什么，它只需要按照图的拓扑顺序派发 subagent、监听每个节点的终态、触发下游。`efc-harness` 的 SKILL.md 里这张图就是**主 agent 的执行计划**，机器可读。

**E 步骤"消失"了**：旧的 E 是"给子应用添加 hook 配置"。第八阶段 hook 已泛化成动态路径对所有 `*-web` 生效，E 在诊断阶段看 settings.json 就能直接判定通过，不需要派 subagent 执行。第十一阶段索性把 E **从 DAG 里删掉**——这是"诊断即行动"的一个极简化表达：如果一步的唯一动作是"已完成"的断言，就不需要它占据 DAG 节点。

#### 11.2 subagent 契约：STATUS 机器协议

3.0 模式下 subagent 的返回是自由格式的 markdown 报告。主 agent 要"读懂"报告才能判断成功失败，这在 agent 链路里是一个很脆弱的环节——报告结构稍微一变，上游解析就错。

第十一阶段引入**强制的第一行 STATUS 协议**：

```
你的第一行输出 **必须** 是以下两个之一：
- `STATUS: SUCCESS`
- `STATUS: FAILURE`

成功时后续输出简要摘要：改了多少文件、验证命令的关键输出。

失败时后续输出 **必须** 包含以下三段：
1. 原始错误输出：tsc/eslint/vitest 的完整报告，不要截断
2. 已尝试的操作列表
3. `git status` 的输出

不要添加任何额外的客套话或总结段落。第一行就是 STATUS:，没有例外。
```

**关键设计点**：

1. **第一行位置固定**：主 agent 只读第一行就能路由（成功 → 下一个节点；失败 → 进入重跑循环）。不需要 NLP，不需要解析 markdown
2. **失败三段式**：原始错误 + 已尝试操作 + `git status`。前两段给下一轮诊断 subagent 做根因分析；`git status` 让诊断 subagent 看到当前工作区真实状态（避免基于过期假设修复）
3. **禁止客套话**："不要添加任何额外的客套话或总结段落"是一条反 LLM 默认行为的显式指令。LLM 天生倾向于在回答末尾加一段 "Let me know if..."，在 agent 流水线里这种话会污染上游解析，必须硬性禁止
4. **`STATUS:` 前缀**：前缀选择"STATUS"而不是"RESULT"或"OUTCOME"，是因为 STATUS 在错误消息里几乎不会自然出现，grep 时误报率低

这一段契约**同时约束主 agent 和 subagent**——主 agent 派发时必须把这段契约原样传给 subagent；subagent 读到后按契约执行。"契约"这个词在这里不是隐喻，它就是 skill 文件里一段 5 行的 plaintext。

#### 11.3 3 次升级重跑机制：诊断 subagent + auto-fix 白名单

3.0 模式遇到失败时的做法是"把错误贴给用户让用户决定"。11.3 设计了一个**自动的 3 次升级循环**：

```
第 1 次：派原步骤 subagent
  ↓ 失败
第 2 次：
  ├─ 派"一轮诊断 subagent"（可写 = Read + Edit + Bash）
  ├─ 诊断 subagent 返回 STATUS: FIXED → 主 agent 重跑原步骤 subagent
  └─ 诊断 subagent 返回 STATUS: OUT_OF_WHITELIST → 记入失败清单，不再重试
  ↓ 重跑后仍失败
第 3 次：
  ├─ 派"二轮诊断 subagent"，提示词额外包含一轮诊断的修复记录
  ├─ 返回 STATUS: FIXED → 重跑原步骤 subagent
  └─ 返回 STATUS: OUT_OF_WHITELIST → 记入失败清单
  ↓ 仍失败
记入失败清单，继续 DAG 下游
```

**为什么是 3 次而不是更多**：从 Harness 理论里借一个经验值——"超过三次的重试几乎不会 converge"。如果一个问题经过原 subagent + 一轮诊断 + 二轮诊断都没解决，大概率说明它超出了 auto-fix 范围，继续自动化只会烧 token 不会产出。**第 4 次起必须人工介入**。

**诊断 subagent 和原 subagent 的关键区别**：
- 原 subagent 的指令是"按任务模板执行"
- 诊断 subagent 的指令是"读失败报告 → 判断是否命中 auto-fix 白名单 → 命中则按白名单动作修复 → 不命中则返回 OUT_OF_WHITELIST"

这个区别把"自由裁量权"从原 subagent 手里剥夺走了——原 subagent 只按模板干活，任何不在模板内的判断都要走"失败 → 诊断 → 修复"的链路。这种分层让失败恢复变得**可审计**：最终汇报里会记录"第 2 次是诊断命中了白名单第 X 条然后修的"，而不是"第 2 次不知道为什么又成功了"。

#### 11.4 auto-fix 白名单：把"什么可以自动修"显式化

诊断 subagent 如果有自由裁量权，很快会滑向"创造性修复"——想办法绕过 tsc 报错、把业务代码改得面目全非只为让 pre-commit 通过。这是第九阶段就遇到过的一类反模式。

第十一阶段引入一份独立文件 [auto-fix-whitelist.md](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/skills/efc-harness/auto-fix-whitelist.md) 作为诊断 subagent 的唯一行动依据。这份白名单的设计原则：

1. **"允许自动修复"清单只有 5 项**，每一项都写明**触发条件**（tsc/eslint 的具体错误关键词）、**自动修复动作**（具体命令）、**不在白名单的边界**（哪些变体不能自动处理）
2. **"禁止自动修复"清单有 8 项**，覆盖所有涉及业务逻辑 / 删文件 / 改配置栈 / 跨服务判断 / 超过 10 文件规模的情况
3. **"命中判断原则：宁可保守"**——"诊断 subagent 不是'尝试性修复器'，是'确定性模式匹配器'"。模糊情况一律返回 OUT_OF_WHITELIST
4. **每次修复最多改 10 个文件**——规模上限。超过就说明是系统性问题不是孤立 bug

5 项允许修复的概要：

| # | 触发条件 | 动作 |
|---|---------|------|
| 1 | `Cannot find module '@/types/xxx.generated'` | 从 sms-web 复制对应文件；不存在 → OUT_OF_WHITELIST（sms-web 不是真超集） |
| 2 | `import path cannot end with '.js' extension` | src/ 下批量去除 import 里的 .js 后缀 |
| 3 | services/ 下单个 `no-explicit-any`，且从本文件上下文能 100% 推断类型 | 按 efc-api-types skill 替换；一次最多 5 个 |
| 4 | spec.ts 里 `vi.mock` 路径错位（sms-web 的 `utils` 坑） | 更新 mock 路径与被测文件 import 一致 |
| 5 | H1 后 services 测试因 utils 签名变动失败 | 更新 spec 里的 mock 签名，不动业务和 utils |

8 项禁止的核心：**业务逻辑修改 / 删文件 / 从备份恢复 / 回退 pre-commit 关卡 / 改 .claude/ 目录 / 改 node_modules / 运行时错误 / 超过 10 文件**。

**这份白名单的意义**：它把"什么叫自动恢复"从隐式约定（靠诊断 subagent 的 LLM 直觉）变成显式合同。任何 OUT_OF_WHITELIST 决定都可以在汇报里附一句"命中禁止清单第 X 条"，用户看到就知道为什么没被自动修。这条白名单本身未来也可以演化——每次出现"应该被自动修但没有"的场景，就新增一条白名单规则；每次出现"自动修出事了"的场景，就收紧某条边界。**白名单是 auto-fix 行为的版本控制单元**。

白名单诊断 subagent 提示词模板里有一段硬约束：

```
【硬约束】
- 禁止修改 .claude/ 目录下任何文件
- 禁止回退 package.json scripts / husky hooks
- 禁止删除任何文件（除白名单第 2 项允许的情况）
- 一次修复最多涉及 10 个文件
```

**为什么即使白名单里写了还要在提示词里再写一遍**：因为 skill 文档是"可能被遗忘"的，但派发时的提示词是"当次执行中 agent 的上下文"。硬约束重复一遍是为了确保诊断 subagent 在任何一次调用里都看到它，不依赖它是否去读了白名单文件。这是 agent 编排里的一个小实践：**硬性规则要重复、软性建议要引用**。

#### 11.5 依赖跳过规则：失败的下游自动 skip

一个节点最终失败后（3 次重跑都没恢复），DAG 下游依赖它的节点**全部自动跳过**。11.5 把这个规则写成了一张明确的对照表：

| 失败步骤 | 跳过的下游 | 继续跑 |
|---------|-----------|-------|
| A | B、C、D、H1、H2、H3、F、G | —— |
| B | C、D、H1、H2、H3、F、G | —— |
| C | D | H1、H2、H3、F、G |
| H1 | H2、H3 | C、D、F、G |
| H2 | —— | H3、F、G、D（若未跑完）|
| H3 | —— | H2、F、G、D（若未跑完）|
| D | —— | F、G |
| F | —— | G |

**F 和 G 的特殊规则**：即使 C/D/H1/H2/H3 中任意一个失败，**F 和 G 仍然运行**。F 会如实记录部分完成状态，G 做最终审计。**仅当 A 或 B 失败**时 F/G 才跳过（这时整个改造等于没开始）。

这条规则的设计考虑：

- **A/B 是改造前提**。A 配置 ESLint/pre-commit/vitest 基础设施，B 铺类型文件。这两步失败说明改造根本没启动，F 写"Harness 工程化章节"只会记录一堆空状态，G 跑 /health 也没什么可审计的——这时候跳过 F/G 比写一份"失败档案"更干净
- **C/D/H 失败但 A/B 成功是"部分完成"**。这种情况下 F **必须**写——知识库要如实记录"本次 services 全量覆盖失败，原因是 XX"，下次 agent 来改造时才知道哪里已经碰过钉子。G 同样必须跑，因为 A 已经改了配置栈，/health 要确认这些配置是否和别的东西冲突

"失败时也要记录"是 Harness 观里很容易被忽视的一条——默认倾向是"只记录成功的东西"，但**只记录成功的知识库很快就会失去可信度**，因为没有人能解释"为什么这一行只有 3 条记录而其他子应用有 8 条"。F 在失败时也运行，就是为了保证知识库的**完整性**高于**整洁性**。

**G 不参与 3 次重跑**：G 是调用 `/health` skill 的收尾审计，不返回 `STATUS:` 机器标记，也不会"失败"——/health 的输出（可能包含 [!] / [~] 项）原样贴进最终汇报的"配置健检"小节。G 只有一种终态："已执行"。这是因为 G 的目的不是"验证对错"而是"捕捉漂移"，捕捉到就等于完成任务。

#### 11.6 最终汇报模板：7 段式结构

3.0 模式的最终汇报是 skill 把各步骤的输出拼起来，格式五花八门。第十一阶段把最终汇报写成**固定的 7 段式模板**：

1. **✅ 成功（N 项）**——每个成功步骤一行摘要
2. **❌ 失败（M 项）**——每个失败步骤 3 个小段：最终错误 / 修复历史 / 建议
3. **⏭️ 未执行（K 项，因依赖失败跳过）**——跳过原因（依赖哪个节点）
4. **🗂️ 无参考源清单**——第十阶段引入的概念，在 sms-web 里找不到对应物的文件
5. **🔍 sms-web 缺失接口**——本子应用用了但 sms-web services/ 里没有的接口，需要人工合并回 sms-web
6. **🏥 配置健检（来自 /health）**——G 步骤的原始输出
7. **📝 后续动作建议**——针对每个失败项给一条具体操作建议

**这份模板的使命**：从"0 暂停点"约束反推——既然流程中不问用户任何问题，用户必须能在**最终汇报一次**就拿到所有决策点。汇报里的每一段都对应一个可能的后续动作：

- 成功清单 → 确认哪些已达到第一阶段
- 失败清单 → 人工修复的具体文件和错误
- 未执行清单 → 知道哪些可以在修复失败后自动恢复
- 无参考源 → 需要人工 review 这些没模板的迁移
- sms-web 缺失接口 → 需要把接口合并回 sms-web 维护超集不变式
- 配置健检 → 需要单独处理的配置栈漂移
- 后续建议 → 下一步的具体指令

这种"一次汇报 = 所有未决事项"的模式，是把"0 暂停点的代价"集中到一个时间点交付给用户——用户在整个改造期间可以做别的事，改造结束后花 5-10 分钟读一次汇报就能知道下一步该做什么。**这是 agent 编排里异步化的本质**。

#### 11.7 --dry-run 模式：只诊断不执行

0 暂停点的全自动模式有一个实用边界——**用户想先看看 skill 打算怎么做再决定启不启动**。为此新增 `--dry-run` 模式：

```
/efc-harness cmp-web           # 诊断 + 自动执行，0 暂停点
/efc-harness cmp-web --dry-run # 只诊断，输出报告 + 将要执行的 DAG，不派 subagent
```

dry-run 模式下，诊断报告末尾会追加一段"将要执行的 DAG"，列出每个待执行步骤的编号 + 依赖关系 + 目标工作目录。用户可以 review 这份计划，确认没问题后再去掉 `--dry-run` 参数重新调用。

**dry-run 的意义不止"安全演练"**：它也是 skill 自身的 debug 工具。假设未来 skill 的诊断逻辑出了 bug（比如漏判了某个已完成的步骤），用户可以先跑 dry-run 看 DAG 是否合理，而不是一上来就让 subagent 改代码。这种"先看计划再执行"的能力在 agent 编排里应该是**默认选项**，第十一阶段第一次让它变成 skill 级别的内置功能。

#### 11.8 {APP} 参数校验：非法值直接报错退出

旧 3.0 模式里如果用户传了非法的 {APP}（比如 `/efc-harness scr-web` 或 `/efc-harness mywebapp`），skill 会"尽量"继续执行、尝试扫描不存在的目录、报一堆诡异错误。

第十一阶段加了一条显式校验：

> **{APP} 约束**：必须是 `cmp-web / cms-web / cop-web / cos-web / csc-web / sms-web` 之一。`scr-web / main-web / form-web` 报错退出。如果传入非法值，主 agent 直接返回一行错误，不做任何操作。

**看似小事，但这是 fail-fast 原则在 skill 入口层的体现**：非法输入不应该让 skill"尽力而为"——那只会把错误延迟到更深层、造成更难调试的症状。入口层硬性校验 + 一行错误消息，比"诊断到一半发现不对再退出"优雅得多。

#### 11.9 第十一阶段的意义：skill 作为"半程序"的跃迁

第十阶段把 skill 称为"**一份给 agent 执行的半程序**"，但那时候 skill 里还有大量"由用户决策"的环节。第十一阶段是真正让这个"半程序"变得**可运行**的一次重写。

一个量化对比：

| 维度 | 第十一阶段之前（3.0 模式） | 第十一阶段之后（4.0 模式） |
|---|---|---|
| 执行主体 | 用户（复制提示词到新 agent）| 主 agent（纯编排，自动派 subagent） |
| 人工暂停点 | 每个步骤后 1 个（7~9 个） | 0 个 |
| 失败恢复 | 用户看报告决定重试 / 跳过 | 3 次升级重跑 + auto-fix 白名单 |
| 并行执行 | 用户手动开多个 agent | DAG 里并行点自动派多个 Agent 调用 |
| 跳过规则 | 隐式（用户自己判断）| 显式（对照表）|
| 最终输出 | 各步骤 markdown 片段拼接 | 固定 7 段式模板 |
| 诊断即行动 | 诊断完输出"建议"由用户执行 | 诊断完直接进入执行 DAG |

**核心跃迁**：从"skill 把**做什么**告诉人"到"skill 把**怎么做**告诉主 agent"。前者把 skill 当文档，后者把 skill 当 runtime。

这次跃迁暴露了一个新的要求——**skill 作者必须同时是 "文档作者" 和 "编排程序作者"**。第十一阶段之后，修改 `efc-harness/SKILL.md` 里的任何一段话都有两个读者：

- 人类读者读它是为了**理解** harness 改造的原理和选择
- 主 agent 读它是为了**执行** harness 改造的步骤

两类读者对同一段文字的解读方式完全不同。人类会忽略"执行 DAG" 表格的格式去看整段的意图；主 agent 会逐字解析表格的每一条边去生成派发动作。写这种"双读者"文档的能力，在第十一阶段之前没有被明确提出过——直到这次需要做"0 暂停点自动化"，才被迫把 skill 文件的语法约束起来。

**这引出了一条可能值得沉淀的新准则**：

> 任何一份 skill 文件，未来都要被问两个问题：
> 1. 如果一个新同事读它，能不能理解这个流程的原理和权衡？
> 2. 如果一个主 agent 读它，能不能在没有用户干预的情况下把流程跑完？
>
> 两个问题都 yes 的 skill 才算真正"工程化"了——一份既给人看也给 agent 跑的 skill，是配置栈里最高形态的 Harness 产物。

第十一阶段让 `efc-harness` 第一次达到了这个标准。下一步，这种"双读者"的写法会反推其他 skill（`efc-new-module` / `efc-cmp-platform` / `efc-cms-monitor` 等）也逐步升级，但每次升级都要通过实战验证——**不是把所有 skill 一次性改成全自动**，而是像 efc-harness 这样，先在 3.0 模式下跑几轮积累经验，确认流程稳定后再写成 4.0 的编排程序。这是第十一阶段留给后续 skill 的一条元准则。

### 第十二阶段：skill 从"剧本"收缩为"调度员" + cmp-web 案例索引（4/11 当天追加）

第十一阶段定义了 4.0 模式的编排骨架，但 skill 的**内容层**还停留在"**剧本式**"——`SKILL.md` 里每个步骤都写着"**怎么做**"的具体细节：提示词里塞着完整的代码模板、抄录的 eslint 配置片段、手把手的 mock 写法、每一处 any 的替换方式、每种 tsc 报错的修复路径。到第十一阶段末尾时，SKILL.md + auto-fix-whitelist.md + phase2-full-ts-zero-any.md 三件套合起来已经接近 1000 行。

4/11 当天 cmp-web 成为 EFC 第二份端到端完成 Phase 2 全量 TS 化 + 零 any 的子应用之后，skill 的状态与事实之间出现了一个**新矛盾**：

> skill 文件里写的"怎么做"，和 cmp-web 代码里**已经实现**的"怎么做"，开始有 3 个维度的重复。

1. **eslint / shims / vitest 配置的写法**：skill 提示词里抄了一份，cmp-web 代码里还有一份
2. **每种 any 形态的替换样例**：skill 提示词里列了 10 条 sms-web 经验坑，cmp-web 代码里有每一种坑的真实成品
3. **store / router module 的骨架**：skill 提示词让 agent 按 sms-web 结构写，但很多判断在 cmp-web 代码里已经有了落地

每一行重复都代表一个**漂移风险**：如果 cmp-web 代码里改了某个写法，skill 里的对应描述没同步，下一次改造会跟着旧描述走。第八阶段提出的"修 bug 必须同时修产生 bug 的指令模板"在第十二阶段遇到了它的**逆向形态**——**每一行硬编码在 skill 里的"怎么做"，都是一个未来会漂移的"反向模板"**。

第十二阶段就是一次针对这个矛盾的**根本性重构**。一句话总结：

> **skill 从"剧本"（写死怎么做）收缩为"调度员"（只告诉 subagent 要达到的终态 + 去哪看参考）**。

#### 12.1 skill 定位转变：剧本 → 调度员

SKILL.md 的开头明确写了新的角色定位：

> 本 skill 是**调度员**而非剧本。sms-web 和 cmp-web 已是两份端到端完成的参考实现——skill 不写"怎么做"的细节，只告诉 subagent 要达到的终态 + 去哪看参考。subagent 读参考代码自己判断。

这一句话的实际后果：

- **删除所有提示词里的代码样例**：旧版 A 步骤的任务模板会抄一段 `overrides: [{ files: ['src/services/**/*.ts'], rules: {...} }]`；新版只写"读 sms-web 的 `.eslintrc.js` / `package.json` / `vite.config.ts` / `src/common/types/shims-ajax.d.ts`，按 sms-web 的写法更新本子应用对应文件"。做什么还在，怎么做全部让 subagent 去读参考源
- **删除所有"踩坑列表"的内联描述**：旧版 H2 步骤写"不引入 vuex-module-decorators / RootState 用 Record 兜底 / state 字段从 generated 取类型 / mutations payload 必须标注类型"；新版只留核心要点，更细的全部交给 cmp-web-index
- **删除 Phase 2 的独立文档**：第十阶段抽出的 `phase2-full-ts-zero-any.md` 整个被删除，其内容被拆成两部分——**步骤骨架**回归主 `SKILL.md`（P1-P6），**实战细节**搬进 `cmp-web-index.md`
- **删除 auto-fix-whitelist.md**：这个文件是第十一阶段的产物，8 条禁止 + 5 条允许。第十二阶段认为这份清单的"禁止"部分本质上是"所有 subagent 的通用红线"，应该作为**通用约束**而不是诊断 subagent 的专属白名单——于是把它缩写成 cmp-web-index § 4 的一张 7 条硬约束清单，所有步骤的 subagent 首次派发时都会读到

**剧本和调度员的本质区别**：剧本假设"指令足够详细，agent 按字面执行就对了"；调度员假设"agent 有能力读代码做判断，指令只需要给出终态和定位"。前者的 skill 会随着实战经验积累无限膨胀（每踩一个坑加一段描述），后者的 skill 保持稳定（踩坑反映到参考源代码里，skill 文件不动）。

**取舍**：调度员模式对 subagent 的能力要求更高——subagent 必须有"读现成代码、抽象结构、应用到新上下文"的能力。在 Opus 4.6 的能力下这不是问题，但在更弱的模型下可能退化。第十二阶段的这个设计是**对 agent 能力的押注**，与第十一阶段"用 auto-fix 白名单兜底 agent 乱跑"的保守态度刚好相反——后者假设 agent 会"创造性修复"所以用白名单约束，前者假设 agent "能对着成品抄明白"所以放开让它读代码。

两种假设哪个对？第十二阶段的答案是：**一旦有了高质量参考源（sms-web + cmp-web 两份完整实现），调度员模式的 ROI 远高于剧本模式**。有参考源之前（只有 sms-web 一份）skill 文件必须"手把手"教，有参考源之后 skill 文件只需要"指路"。

#### 12.2 cmp-web-index.md：所有 subagent 的必读索引

剧本收缩之后遇到一个新问题：**有些知识确实无法从代码里读出来**。比如：

- **版本依赖关系**："TS 3.9.x 读不懂 composition-api 1.7.x 的模板字面量类型"——这是一个 parser 层的版本依赖关系。代码里体现为"TS 4.9.5 能跑、3.9.x 不能跑"，但**为什么**不能跑、**报错长什么样**、**升级到哪个版本** —— 这些是元知识，不在代码里
- **反事实知识**："shims-vue.d.ts 顶层 import 污染"——代码里只能看到"shims-vue.d.ts 里 import 在 declare module 块内"。但**为什么不能顶层 import**、**顶层 import 会引发几百条 TS2307** —— 这些是反事实知识（如果当初顶层写了会怎样），从代码里看不出来
- **过程数据**："cmp-web Phase 5 清了 1027 处 any，其中 45% 是 `setup(props, ctx: any)` 形态"——这是改造过程的规模数据和形态分布，清完之后代码里就没有了，必须在改造的时间点显式记录下来
- **决策锚点**："vitest 版本锁 0.12.10、TS 版本锁 ~4.9.5"——代码里只看到当前版本号，但**为什么是这个版本、不能升到哪里**这些边界条件必须外化

第十二阶段引入 [cmp-web-index.md](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/skills/efc-harness/cmp-web-index.md) 专门承载这类"代码里看不到痕迹"的知识。它分 6 个小节：

| § | 内容 | 定位 |
|---|------|------|
| § 1 | **常见报错 → cmp-web 修复位置**（9 种报错形态）| 失败自救索引 |
| § 2 | **6 种 any 形态 → cmp-web 替换案例**（含实战分布占比）| Phase 5 机械替换手册 |
| § 3 | **代码里看不出来的决策**（8 条硬知识）| 锚点 / 反事实 |
| § 4 | **所有 subagent 的通用红线**（7 条硬约束）| 替代 auto-fix-whitelist 禁止清单 |
| § 5 | **P3 / P5 分片规则**（按 views/platform 子目录规模 2-3 份）| 主 agent 诊断阶段的决策依据 |
| § 6 | **Phase 2 最终验证四件套 + 豁免区 + 兜底规则** | P6 的执行指南 |

**cmp-web-index 的设计原则**：

1. **紧凑**：整个文件 219 行，所有 subagent 首次派发时都要 Read 一次。必须够短才能每次加载
2. **索引式**：每个问题给一行根因 + 一个 cmp-web 位置，让 subagent 自己去 cmp-web 代码里看成品。**不在索引里抄代码**
3. **只记"代码读不出来的"**：凡是能靠读代码学到的（具体标注怎么写、shims 结构长什么样），一律让 subagent 自己去读 cmp-web。这是第十二阶段反复强调的边界——**索引不是剧本的翻版**
4. **可回写**：最终汇报的新增段 "🔧 cmp-web-index 新坑候选"专门收集本次执行发现的新坑，由人在改造结束后审核追加到 § 1 / § 2。形成**实战 → 索引**的反馈回路

**§ 1 的 9 种报错形态里最关键的两条**（同时对应诊断新增的项 13 / 项 14，也是记入 auto memory 的坑）：

1. **TS 3.9.x + composition-api 1.7.x 死锁**：tsc 报 20+ 条 `TS1005 / TS1109 / TS1138` 指向 `node_modules/@vue/composition-api/**/*.d.ts`。`--skipLibCheck` 救不了（它不跳过 parse 阶段）。唯一出路是升 TS 到 `~4.9.5`
2. **shims-vue.d.ts 顶层 import 污染**：如果文件首行是 `import Vue from 'vue'`，会让整个 `.d.ts` 变成 ES 模块，所有 `declare module '*.vue'` 被静默忽略。潜伏期很长——在没有 .ts 文件 import .vue 之前什么都不报，Phase 2 P3 第一个 .ts import .vue 时突然爆几百条 TS2307

这两条都是 cmp-web 改造当天才真正触发的坑，在 sms-web 里因为机缘巧合没踩到（sms-web 是先升 TS 再改 shims，cmp-web 反过来先改 shims 才发现顶层 import 问题）。**第十二阶段把这两条新坑同时转化成 3 个产物**：

- 写进 auto memory（跨项目可检索）
- 写进 cmp-web-index.md § 1（同项目其他 subagent 立即可用）
- **写进诊断项 13 / 项 14**（下一次 `/efc-harness` 调用会在动手前就发现）

这是"发现一个新坑 → 立刻反哺三个层级的 sensor"的典型操作。第十二阶段之前"发现坑 → 写进 skill 指令"是单层反馈；第十二阶段把它扩展为**诊断层 + 索引层 + memory 层**的三层反馈。

#### 12.3 双参考源 + 参考源分工规则

sms-web 是第一阶段和基础设施层的参考源，cmp-web 是 Phase 2（业务层全量 .ts + 零 any）的参考源。第十二阶段把**参考源分工**从"隐含"变成"显式规则"，写在 SKILL.md 开头：

> **参考源映射**（固定，所有步骤派发时都遵守）：
> - Phase 2 的 **P3 / P5**（业务层 .js→.ts + any 清理）→ 看 **cmp-web**
> - **其他所有步骤** → 看 **sms-web**

为什么这么分？

- **sms-web 是第一阶段的基线**：A/B/C 的配置层、H1/H2/H3 的基础设施层在 sms-web 里都是"刚从零做完"的干净样子。cmp-web 在 sms-web 的基础上又做了 Phase 2，对于"只想看第一阶段完成态"的 agent，cmp-web 会引入 Phase 2 相关的额外结构，干扰更大
- **cmp-web 是 Phase 2 的唯一干净样本**：sms-web 做 Phase 2 时还没总结出 6 种 any 形态和分片规则，过程比较混乱。cmp-web 是在有 cmp-web-index 草稿的基础上做的，更规整，作为样本更干净

**这个分工规则的隐含假设**：任何未来子应用（cms / cop / cos / csc）完成 Phase 2 后，**默认不会**升级成新参考源——继续让 cmp-web 作为 Phase 2 的唯一参考。除非 cmp-web 本身出现了漂移（比如依赖升级后结构不再代表典型），才会考虑"换参考源"。

第十二阶段首次让 skill 承认"**参考源本身是 skill 的一部分**"——参考源的选择和锁定是一个**需要显式维护**的决策，不是"随便挑一个已完成的子应用"。这引出一个新的工程实践：**被选为参考源的子应用要被单独保护**，任何对它的修改都要考虑"会不会污染参考源的干净性"。这在 EFC 这种多子应用仓库里是一个新的、未被明确定义过的维度。

#### 12.4 诊断从 12 项增至 14 项：把新坑变成门禁

第十一阶段的诊断是 12 项。第十二阶段新增两项，都直接对应 12.2 里提到的两个 cmp-web 实战坑：

| # | 检查项 | 检查方法 | 通过标准 | 对应实战坑 |
|---|--------|---------|---------|----------|
| 13 | TS 版本 ≥ 4.1 | 读 `package.json` 的 `devDependencies.typescript` | `^4.1.x` 或更高 | composition-api 1.7.x 的模板字面量类型 parse error |
| 14 | shims-vue.d.ts 结构健康 | 读 `src/common/types/shims-vue.d.ts` 首 5 行 | **不以**顶层 `import` 开头 | 顶层 import 让 declare module 静默失效 |

**这两项的特殊性**：它们不是"检查改造是否完成"，而是"**检查改造是否能启动**"。诊断这一层传统上是"看已做到哪一步"——项 1~12 都是"services 层 any 清了吗、基础设施层 .js 删了吗"这类完成度检查。项 13 / 14 是**前置条件门禁**——如果它们不通过，后续任何步骤都会死锁，诊断阶段直接标 ❌ 并在报告里给出升级命令 = 把"失败预防"提前到"动手之前"。

**这是 harness 的一个新维度**：之前 12 项都是"事后检查型 sensor"，项 13 / 14 是**前置条件型 sensor**。前者发现"已经错了"，后者发现"**动手就会错**"。诊断报告里两种项可以混在同一张表里，但它们的语义完全不同——前者可以通过改造推进让它变绿，后者必须先升级依赖才能让它变绿。

**一条可以推广的原则**：凡是"已知会死锁当前流程的前置条件"都应该被显式做成诊断项。这一原则比第十一阶段的"STATUS 协议"更底层——STATUS 处理的是"跑起来之后遇到失败怎么办"，诊断前置条件处理的是"跑之前就断定跑不起来"。第十二阶段让 efc-harness 第一次同时覆盖这两层。

#### 12.5 Phase 2 回归主 DAG + 无缝续跑

第十阶段把 Phase 2 抽成 `phase2-full-ts-zero-any.md` 独立文档，让主 SKILL.md 保持聚焦第一阶段。第十二阶段**反向操作**，把 Phase 2 的 P1-P6 六步重新嵌回主 DAG。具体 DAG 结构：

```
第一阶段:
[A 配置] → [B 类型] → ┬→ [C services 覆盖] ──→ [D 测试]
                       └→ [H1 utils] → ┬→ [H2 store]
                                        └→ [H3 router]
                                   ↓
第一阶段终态
    ↓
第二阶段:
[P1 eslintrc 顶层] → [P2 shims 扩展] → [P3{a,b,c?} 并行]
         ↓                                     ↓
    [P4 tsc+eslint 预检]  ←──────────────────┘
         ↓
    [P5{a,b,c?} 并行]
         ↓
    [P6 三重验证]
         ↓
    [F 知识库] → [G /health]
```

**为什么又合回来了**：第十阶段抽离 Phase 2 的理由是"ROI 低、可选、不是所有子应用都要做"。第十二阶段的判断变了——cmp-web 完成改造后，**Phase 2 已经不再是"实验性最后一公里"**，而是一条经过两次实战（sms-web + cmp-web）验证可以机械化执行的标准流程。标准流程应该进主 DAG，不应该作为"可选附录"外挂。

**关键的措辞变化**是"**第二阶段启动规则**"：

> 除第一阶段 C 或 H1 失败之外（services / utils 是 P3 前置），第二阶段**无条件启动**。D/H2/H3/F/G 的失败不阻塞 Phase 2。

这一条让 Phase 2 从"可选步骤"变成"默认执行"。只有两种情况第二阶段不跑：
1. C 失败——services/ 还没全量覆盖，P3 的业务代码类型依赖会连锁失败
2. H1 失败——common/utils/ 还是 .js，P3 改业务代码时会引入"依赖 .js 工具"的新 any

除此之外（D 失败 / H2 失败 / H3 失败 / F 失败），Phase 2 照常启动。**这是一个激进但有实证支撑的决策**——第十二阶段假设"第一阶段的部分失败不应该阻塞第二阶段的尝试，因为第二阶段可能反而能修复第一阶段的某些遗留问题"（比如 H3 router 失败可能是 meta 字段不全，P3 做 view 类型标注时反而会把 meta 字段暴露出来）。

**无缝续跑的意义**：用户一次调用 `/efc-harness cmp-web` 就能把第一阶段 + Phase 2 一起跑完，中间 0 个暂停点。第十阶段那个"看情况决定要不要做第二阶段"的暂停点被消灭了。这是第十一阶段"0 暂停点"承诺的**真正兑现**——第十一阶段只在第一阶段里做到了 0 暂停点，第十二阶段把它扩展到了完整改造。

#### 12.6 取消诊断 subagent / 取消 3 次升级重跑 / 取消 auto-fix 白名单

第十一阶段的失败处理机制是：

```
subagent 失败 → 一轮诊断 subagent（读白名单）→ 重跑 → 二轮诊断 → 重跑 → 失败清单
```

第十二阶段把这套机制**整个删掉**，改成一句话：

> subagent 返回 `STATUS: FAILURE` → 直接记入失败清单，继续跑 DAG 下游非依赖步骤。

为什么删？第十二阶段的理由写得很直接：

> 不做诊断 subagent 重跑。所有 subagent 在首次派发时的契约里已经挂了 cmp-web-index.md 作为必读参考——它应该在第一次执行时就对照索引自救。如果自救失败，说明问题不在常见形态库内，升级重跑也不会变。

**这是一次针对 12.1（剧本 → 调度员）的逻辑延伸**：既然 skill 是调度员而不是剧本，subagent 应该在**第一次执行时**就有能力处理常见问题——因为它被指向了 cmp-web-index.md 这个"常见问题库"。第一次自救失败意味着问题不在常见问题库里，让**另一个没有更多信息的诊断 subagent** 再去试一遍，在信息论上没有任何增益，只是消耗 token。

第十一阶段之所以设计 3 次重跑，是因为那时 skill 还是剧本模式——原步骤 subagent 拿到的任务只是"执行剧本的这一段"，遇到剧本没写到的情况确实没有自救能力，需要一个"专门负责修复"的诊断角色。第十二阶段让原步骤 subagent 就**同时具备**执行和自救能力，合二为一。

**auto-fix 白名单的下场**：它的"允许修复"部分在新架构里没意义了（因为 subagent 本来就可以自救，不需要白名单授权）；"禁止修复"部分被提炼成 cmp-web-index § 4 的 7 条通用红线，作用范围从"诊断 subagent"扩大到"所有 subagent"。于是整个文件被删除，内容完全溶解到 cmp-web-index.md 里。

**取消 --dry-run 模式**也出于类似理由——第十一阶段的 dry-run 是为了"让用户 review 计划"，但第十二阶段认为"让用户看一遍 DAG"不会带来信息增益（DAG 是固定的），真正能改变执行路径的是诊断结果，而诊断是只读操作本来就会先跑。所以 dry-run 的价值退化为"不做就好"。SKILL.md 里写得很直接：

> 只有这一种调用模式。从调用到最终汇报打印，0 个人工暂停点。

**这次"减法"的总账**：

- 删除 `phase2-full-ts-zero-any.md`（~140 行）
- 删除 `auto-fix-whitelist.md`（~183 行）
- 主 SKILL.md 从第十一阶段末尾的 ~780 行缩到第十二阶段的 ~430 行
- 新增 `cmp-web-index.md`（~219 行）

**净减少 ~450 行**，同时**覆盖面扩大**（Phase 2 回归主 DAG + 14 项诊断）。这是第十二阶段的一个很好的验证——**收缩剧本不是"失去能力"，而是"把能力放到更对的位置"**。

#### 12.7 分片规则：从模糊建议到显式规则

第十一阶段 Phase 2 的并行分片是"每个 agent ~10 个文件"的软性建议，实际执行时往往要主 agent 临时判断"这批文件应该 3 份还是 2 份"。第十二阶段把它做成显式规则（cmp-web-index § 5）：

| views/platform 最大子目录 | 分片方案 |
|---------|---------|
| > 100 个 .js | **3 份**：P3a 非 views 叶子层；P3b 该大子目录；P3c 其余 views/platform |
| 20-100 个 | **3 份**：P3a 非 views 叶子层；P3b/P3c 按字母顺序平分 views/platform |
| < 20 个 | **2 份**：P3a 非 views 叶子层；P3b 所有 views/platform |

P3a 的"非 views 叶子层"固定包含：`filters / validate / lang / mock / common/components / common/mixins / icons / public-path / errorLog / config / main / permission` 以及 `views/` 下非 platform 的子目录。

**这张表的意义**：让主 agent 的诊断阶段直接产出分片方案，subagent 派发时不需要再做判断。诊断报告的输出格式专门加了"**分片决策**"段：

```markdown
### 分片决策
- P3 分片数：{2 或 3}。方案：{P3a/P3b[/P3c] 每份负责的目录}
- P5 分片数：{待 P4 后确定，诊断阶段暂按 P3 同方案预估}
依据：见 cmp-web-index.md § 5
```

**一条可推广的原则**：**subagent 做不了的决策，应该在诊断阶段提前做完**。P3 分片决策需要知道每个子应用的具体目录分布、文件数量，这是一个项目级的信息——诊断阶段主 agent 看得到全局，subagent 只看自己负责的那块看不到全局。把这个决策**前置到诊断**，subagent 派发时就只剩"执行"没有"决策"，并行节点之间不会互相踩边界。

第十二阶段之前这条原则是隐含的，第十二阶段第一次显式地用分片规则把它实例化。

#### 12.8 F 章节同时写两个 Harness 章节

旧版 F 步骤只写一个 "## Harness 工程化（{日期}）"章节。第十二阶段让 F 同时写两个：

```
1. ## Harness 工程化（{日期}）              —— 第一阶段总结
2. ## Harness Phase 2 全量 TS 化（{日期}）  —— 第二阶段总结
```

为什么分开？因为一次 `/efc-harness` 调用可能同时覆盖两个阶段，但知识库的读者（未来的 agent / 人）往往只关心其中一个阶段的状态。分两个章节让查询更精准——想知道"cmp-web 做到第一阶段了吗"的时候不需要往下翻到 Phase 2 数据，反之亦然。

**这是知识库组织的一个细节但重要的原则**：当一个事件包含多个**独立可查询**的维度时，应该让每个维度有自己的锚点，而不是打包成一个大段落。第十二阶段把这个原则第一次落到 F 步骤里。

#### 12.9 最终汇报新增"cmp-web-index 新坑候选"段

最终汇报模板里第十二阶段新增了一段：

```markdown
## 🔧 cmp-web-index 新坑候选（如有）
本次执行中发现的、值得追加到 cmp-web-index.md § 1 / § 2 的新坑：
- ...
```

**这段的使命**：把"**实战发现的新坑**"从每次改造的"一次性经验"变成"**索引的永久条目**"。没有这一段时，新坑要么被主 agent 在汇报里口头提一嘴然后淹没，要么作者事后需要手动爬汇报去整理。有了这一段，主 agent 在汇报时就有义务识别"本次哪些错误是 cmp-web-index 没覆盖的"，候选条目由人审核后追加到 § 1 / § 2。

**一条可推广的准则**：**任何带"索引 / 知识库"的 skill，最终汇报模板里都应该包含一个"索引候选"段**。没有这一段，索引只能靠作者主动维护；有了这一段，索引的维护压力被分摊到每一次执行，主 agent 每次都帮作者积累候选条目。这是第十阶段那条"每次积累新事实都必须同步到 skill"的**机制化版本**——不再依赖人的自觉，而是依赖汇报模板的结构化收集。

#### 12.10 第十二阶段的意义：第一次同时做"加法"和"减法"

从第一阶段到第十一阶段，每一次迭代都是**加法**——加新规则、加新步骤、加新机制、加新文件。skill 文件体量越来越大，覆盖面越来越广。第十二阶段是第一次**同时做加法和减法**：

| 维度 | 加法 | 减法 |
|---|---|---|
| 参考源 | 新增 cmp-web 作为 Phase 2 参考 | —— |
| 诊断项 | +2 项（TS 版本 / shims 结构） | —— |
| 索引文件 | 新增 cmp-web-index.md（219 行） | —— |
| SKILL.md 定位 | —— | 从"剧本"收缩为"调度员" |
| Phase 2 文档 | —— | 删除 phase2-full-ts-zero-any.md，P1-P6 回归主 DAG |
| 失败处理 | —— | 删除诊断 subagent + 3 次重跑 + auto-fix-whitelist.md |
| 运行模式 | —— | 删除 --dry-run |
| 主 SKILL.md 行数 | —— | ~780 行 → ~430 行 |
| 汇报模板 | 新增"cmp-web-index 新坑候选"段 | —— |
| 双参考源分工 | 新增显式规则 | —— |

减法的能量来源：**"知识放到了更合适的位置"**。

- "怎么做"从 skill 指令移到 cmp-web / sms-web 代码里
- "常见坑"从 skill 指令移到 cmp-web-index.md
- "前置条件检查"从 subagent 运行时检查移到诊断阶段
- "分片决策"从 subagent 动态判断移到诊断报告
- "自救能力"从独立的诊断 subagent 角色移到原步骤 subagent 本身（通过给它挂 cmp-web-index 必读）

**一条可推广的准则**：**每次 skill 扩容之前，先问"有没有某段内容可以从 skill 挪到参考源 / 索引 / 诊断阶段"**。这是第十二阶段留给后续 skill 演化的元原则。skill 文件不是越大越好——一份 1000 行的 skill 和一份 400 行的 skill + 200 行的索引相比，后者的**认知负担**和**漂移风险**都更低。

**第十二阶段之后 skill 架构的全貌**：

```
efc-harness/
├── SKILL.md                  # 调度员：诊断 14 项 + DAG 编排 + 步骤终态 + 契约
├── cmp-web-index.md          # 索引：报错库 / any 形态库 / 通用红线 / 分片规则
└── （删除 phase2-full-ts-zero-any.md）
    （删除 auto-fix-whitelist.md）

+ sms-web/                    # 参考源 1：第一阶段基线
+ cmp-web/                    # 参考源 2：Phase 2 零 any 标杆
```

**两个参考源 + 一份索引 + 一份调度文档** —— 这是第十二阶段确立的 skill 架构。未来任何新坑都有三个可写入的地方（memory / cmp-web-index / 诊断项），三层反馈机制保证新坑不会只修实例而漏改模板。

**这一阶段的收束**：如果说第十一阶段让 skill 从"给人读的文档"变成"给 agent 跑的程序"，第十二阶段则让这个"程序"**进一步模块化**——主程序（SKILL.md）只负责调度，数据层（参考源 sms-web / cmp-web）负责"怎么做"，元数据层（cmp-web-index.md）负责"常见错误怎么处理"。三层各司其职，任何一层的修改都不会污染其他两层。这是一个**软件工程意义上的分层**，应用到 skill 文件的组织上。

第十二阶段之后，efc-harness 第一次具备了"**面对下一个子应用（cms-web / cop-web / cos-web / csc-web）不需要再改 skill 本身**"的能力——这些子应用的改造过程中如果发现新坑，只需要追加 cmp-web-index 和 auto memory，SKILL.md 可以保持稳定。这是 skill 从"活跃演化期"进入"**相对稳定期**"的分水岭。

### 第十三阶段：从"单次改造"扩张到"长期漂移维护" —— 共享层同步协议 + drift 快照工具（4/11 当晚追加）

第十二阶段让 skill 进入相对稳定期，但 sms-web 和 cmp-web 两份端到端实现摆在一起之后，**一个此前被掩盖的问题浮出水面**：

> 两个子应用的 `src/common/utils/`、`src/store/`、`src/types/*.generated.d.ts`、`src/services/system/` 等"基建层"目录**应该是完全一致的**——它们是 harness 化的**结果**，不是业务代码。但事实是两边已经开始慢慢漂移。

举几个具体的漂移来源：

- **sms-web 合并了一个新接口**到 `services/system/user.ts`，cmp-web 没跟上
- **cmp-web Phase 2 里修了一个 shims-vue.d.ts 的声明**（element-ui locale），sms-web 还是旧写法
- **有人手动改了某个子应用的 `.eslintrc.js`**（比如加了一条业务 override），但没同步到 sms-web
- **cmp-web 的 store/modules 多出一个 graph.ts**——这个是**故意的扩展**，不是漂移（graph 是 cmp-web 独有功能），但混在 drift 报告里看起来和"应该同步的漂移"一样

第十一 / 十二阶段假设"sms-web 是超集、其他子应用覆盖复制"——这个假设在**改造的那一瞬间**成立，但改造之后任何一次对共享层的修改都会破坏这个超集不变式。**skill 过去只关心"改造那一瞬间"，不关心"改造之后"**。第十三阶段第一次把这个维度纳入视野。

核心信念用一句话表达：

> **Harness 不止是把一个子应用改对，还要让多个子应用的共享层长期保持对齐**。改造是一个点事件，同步是一个持续过程。

第十三阶段做了四件事，合起来构成了从"点事件"到"持续过程"的跃迁。

#### 13.1 共享层同步协议：把"共享"从口头约定变成显式规则

把 "哪些路径是共享层、对它们的修改应该同步" 从"老开发心里的约定"变成 `.claude/CLAUDE.md` 里的一节显式文本，放在 "禁止事项"之前：

```markdown
## 共享层同步协议（2026-04-11）

sms-web / cmp-web / cms-web / cop-web / cos-web / csc-web 共享以下基建层。
业务代码（views、业务独有 services）不共享。

| 类别 | 路径 | 共享程度 |
|---|---|---|
| 工具函数 | src/common/utils/ | 完全一致 |
| 类型声明扩展 | src/common/types/ | 完全一致 |
| 生成类型 | src/types/*.generated.d.ts | 按子应用实际依赖取子集 |
| 通用 service | src/services/system/、src/services/platform/ 等 | 大头，通常一致 |
| Vuex | src/store/ 全部 | 完全一致 |
| 路由 | src/router/ + src/permission.ts | 骨架一致，列表按子应用差异 |
| 构建/校验配置 | package.json / vite.config.ts / .eslintrc.js | harness 相关字段一致 |

强制规则：对任一子应用上述路径做修改时，agent 必须在修改完成后主动询问用户：
> 本次修改属于 harness 共享层（<文件相对路径>），可能需要同步到 <其他子应用列表>。
> 是否同步？[是/否/仅列出差异]

用户未明确回答前不要扩散修改，但必须给出提示。
被排除的子应用（scr-web / main-web / form-web）不适用本协议，跳过同步。
```

**这一节的设计要点**：

1. **"共享程度"分栏**——不是所有共享层都 100% 一致。generated.d.ts 是"按子应用实际依赖取子集"，router 是"骨架一致，列表按子应用差异"。把每一层的"共享强度"显式写清，避免 agent 把"按子集共享"的文件当成"必须完全一致"来同步
2. **强制询问、不强制同步**——协议要求 agent **必须提醒**，但**不能扩散修改**直到用户确认。这是典型的"高 blast radius 动作需要人确认"原则（同 Claude Code 的系统指令一致）
3. **三选项应答模型**：`是 / 否 / 仅列出差异`。第三个选项让用户可以"先看看差多少再决定"，比二选一更贴近实际决策流程
4. **排除清单**：`scr-web / main-web / form-web` 显式排除——这三个子应用不在 harness 改造范围内，它们的共享层路径即使改了也不需要同步

**为什么放在 `.claude/CLAUDE.md` 而不是 skill 内部**：因为这个协议**不只对 efc-harness skill 有效**。任何 agent 在任何 skill 里修改共享层文件都应该遵守它——比如用户用 `efc-new-module` 创建一个新 CRUD 模块，如果模板引用了 `src/common/utils/` 里的新工具函数，同步问题同样存在。写进 CLAUDE.md 让协议的作用域扩到所有会话、所有 skill。

**skill 内部的引用**：SKILL.md 开头新增了一段呼应协议的声明：

> 对任一已改造子应用的**共享层文件**（`src/common/utils`、`src/common/types`、`src/store`、`src/router`、`src/permission.(ts|js)`、`src/services/system`、`src/services/platform`、`src/types/*.generated.d.ts`、`package.json`、`vite.config.ts`、`.eslintrc.js`）做修改时，必须主动询问用户是否同步到其他已改造子应用。`.claude/settings.json` 的 PostToolUse hook 会自动在命中时打印 WARNING；agent 必须响应该 WARNING，不能静默忽略。详见 `.claude/CLAUDE.md` 的「共享层同步协议」章节。本协议不依赖诊断流程，任何时刻对共享层的修改都应触发。

最后一句很关键——"**本协议不依赖诊断流程**"。这一条明确告诉主 agent：即使不在 `/efc-harness` 调用里，只要你在修改共享层的文件，就要触发协议。协议是**跨 skill 的横切关注点**，不是 efc-harness 的私有规则。

#### 13.2 PostToolUse WARNING hook：给人配一个会敲钟的 sensor

协议写成文字规则很容易被 agent "忘记"——特别是在长对话里，agent 可能几十轮之前才读过 CLAUDE.md，轮到修改时已经没有这条规则在当前注意力里了。第十三阶段给协议配了一个**自动触发的声光报警**：`.claude/settings.json` 的 PostToolUse hook 扩展为"命中共享层文件时打印 WARNING"。

**hook 的语义层级**：它不是"禁止 agent 修改"（那会阻断合理的同步修改本身），而是"在 agent 每次修改共享层文件之后，把 WARNING 注入上下文"。agent 看到 WARNING 就被强制拉回到"哦对，这是共享层，我要问用户同步"的语境里。

**为什么不用阻止型 hook**：阻止型 hook 会让"用户确认后的同步修改"也被阻断——用户说"是，同步到 cmp-web 和 cos-web"，agent 接下来的每一次 Edit 都会被 hook 拦截。WARNING 型 hook 不拦截执行，只做"提醒"，更符合这个场景。这是 Claude Code hook 设计里"**硬拦截（Deny）vs 软提醒（WARNING）**"的一次具体应用——**对于需要人审核但不需要强制阻断的场景，软提醒是更优的机制**。

**协议 + hook 的组合是一次典型的"guide + sensor"互补**（第六阶段讲过的理论）：
- **Guide 层**：`.claude/CLAUDE.md` 的协议文本——agent 读到后知道"该这么做"
- **Sensor 层**：PostToolUse WARNING——每次真的触碰共享层时强制 agent 意识到触发条件已命中

第六阶段 guide + sensor 是针对**代码错误**（CLAUDE.md 禁止 any，hook 跑 eslint 检测）。第十三阶段把这对组合迁移到**协作违约**（CLAUDE.md 要求同步提醒，hook 捕捉"修改了共享层"这一事件）。同一个理论框架复用到新场景——**Harness 的 guide+sensor 不只管"代码对不对"，也管"协作流程对不对"**。这是一个概念扩张。

#### 13.3 check-harness-drift.sh：差异快照工具

协议告诉 agent "发现修改了共享层要同步"，但**怎么知道修改前后共享层的对齐程度？** 人肉跑 diff 一份一份比对显然不现实（sms-web 和 cmp-web 的共享层合起来有 100+ 个文件）。第十三阶段给出的答案是一个 203 行的 bash 脚本：[check-harness-drift.sh](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/scripts/check-harness-drift.sh)。

**核心定位（脚本头注释里写得很清楚）**：

> 定位：**信息工具而非告警工具**。子应用的共享层并非 100% 一致（例如 cmp-web 的 store/modules 多出 graph.ts / platform.ts），脚本只**呈现现状**，由人判断哪些 drift 是故意的、哪些需要同步。

这个定位选择非常重要。一个天真的版本会是"detect drift → 返回非零退出码 → CI 失败"，但 cmp-web 的 graph.ts 就会让 CI 永远红色。脚本作者选择了相反的方向：**即使发现 drift 也永远 exit 0**。报告里把所有情况分成四类让人看，但不代替人做判断。

**四个分类**：

| 分类 | 含义 | 典型处置 |
|------|------|---------|
| **IDENTICAL** | 两边完全一致 | 默认隐藏，`-v` 才打印 |
| **DRIFT** | 同名文件但内容不同 | 读 diff，判断是故意分叉还是未同步 |
| **MISSING** | 基准（默认 sms-web）有但目标子应用没有 | 可能是新增未扩散——考虑同步过去 |
| **EXTRA** | 目标子应用有但基准没有 | 通常是故意的扩展（cmp-web 的 graph.ts 走这条） |

**四种使用模式**：

```bash
./check-harness-drift.sh                       # 全量扫描（以 sms-web 为基准）
./check-harness-drift.sh --file <rel-path>     # 单文件模式：看一个文件在所有子应用里差多少
./check-harness-drift.sh --app <name>          # 只对比 sms-web 与指定子应用
./check-harness-drift.sh --path <subpath>      # 只扫描指定的共享子路径
./check-harness-drift.sh --ref <name>          # 换一个基准（默认 sms-web）
./check-harness-drift.sh -v                    # 连 IDENTICAL 也打印
```

**单文件模式**的价值：当协议触发"你要不要把这次修改同步到 cmp-web 和 cos-web"时，用户最想看的是"**这三个文件现在差多少**"。`--file src/common/utils/request.ts` 一条命令回答这个问题，不需要手动开三个编辑器对比。这是一个**为"同步决策"量身定制的 UX**——把用户下决定前最想知道的信息变成一条命令。

**--ref 参数的隐含用法**：虽然默认基准是 sms-web，但 `--ref cmp-web` 就可以把 cmp-web 当基准来比。当某次修改**先落在 cmp-web 里**（而不是 sms-web），用户可以用这个参数反过来看"其他子应用跟 cmp-web 差多少"，不强迫所有同步都必须从 sms-web 出发。这是一个小的灵活性设计，但在实际使用里很关键——第十二阶段后 cmp-web 也是 Phase 2 参考源，有时候它才是"更新的那一方"。

**性能细节**：整个脚本跑完全量 0.3 秒左右。快到可以**在任何一次改造的收尾阶段无代价调用**——SKILL.md 里就是这么要求的："可在任何提示词'收尾'阶段调用"。速度是"是否会被频繁使用"的决定性因素，200 ms 以内的工具 agent 和人都会愿意频繁调用，2 秒以上的工具就会被跳过。这是 harness 里"沉默设计"原则的另一种体现——**sensor 必须是廉价的**才能被持续使用。

**报告末尾的"Interpretation guide"**——脚本主动给出四条解释：
- DRIFT：同名不同内容，可能是故意分叉，也可能是没同步的修复
- MISSING：基准里有的新增可能没扩散
- EXTRA：通常是子应用独有的扩展
- 退出码永远 0，drift 本身不是错误，读完报告自己决定

**这些解释是"工具自带解释器"的设计**。普通工具输出"结果+数字"就完事，用户看完不知道该怎么解读。check-harness-drift.sh 在报告末尾告诉用户"看到 DRIFT 时该想什么、看到 EXTRA 时该想什么"——这种设计显著降低了工具的使用门槛。对于一个"由人判断"的信息工具，这一步是必须的。

#### 13.4 脚本 + 协议 + hook = 漂移维护的完整回路

把三件事连起来看，就形成了一个完整的漂移维护闭环：

```
agent 改了共享层文件
    ↓
PostToolUse hook 检测到命中共享层路径 → 打印 WARNING（Sensor 层）
    ↓
agent 读到 WARNING → 回忆起 CLAUDE.md 的协议（Guide 层）
    ↓
agent 向用户询问：
  "本次修改属于 harness 共享层，可能需要同步到 <list>。[是/否/仅列出差异]"
    ↓                          ↓                        ↓
  [是]                        [否]                    [仅列出差异]
    ↓                          ↓                        ↓
agent 扩散修改             记录为"故意分叉"        agent 调用 check-harness-drift.sh --file <path>
  到目标子应用             （未来 drift 报告里       → 输出每个子应用的 diff 行数
                            出现 DRIFT 是预期）     → 用户基于真实差异再决定
```

这个回路的特点：

- **Sensor 层做"事件检测"**（PostToolUse hook 捕捉共享层文件被修改的事件）
- **Guide 层做"语义翻译"**（CLAUDE.md 把"共享层被改了"翻译成"应该询问同步"的规则）
- **交互层做"决策咨询"**（agent 用三选项问句把决定权交还给用户）
- **工具层做"数据支持"**（check-harness-drift.sh 把"差异"变成可读的数字，帮用户做决定）

**四层各司其职**。任何一层缺位都会让回路断掉：

- 没有 hook → agent 容易忘记触发协议
- 没有 guide → agent 读到 WARNING 不知道该做什么
- 没有交互 → agent 擅自同步或擅自不同步
- 没有工具 → 用户无法在短时间内获得决策所需的信息，倾向于"算了不同步了"

这个四层模型不是第十三阶段发明的，但它是第十三阶段**第一次在 harness 的协作流程层面完整落地**。之前的阶段只在**代码层面**做过类似四层（Guide = CLAUDE.md 禁止事项；Sensor = ESLint/tsc；交互 = agent 报错让人修；工具 = PostToolUse hook 自动跑 tsc）。第十三阶段把同一个模型迁移到了**协作层面**，这是一次概念上的泛化。

#### 13.5 "shims.tools.d.ts" 与协议的校准点

SKILL.md 里列出的共享层路径和 check-harness-drift.sh 的 `SHARED_PATHS` 数组**不完全一致**：

- SKILL.md: `src/common/utils`、`src/common/types`、`src/store`、`src/router`、`src/permission.(ts|js)`、`src/services/system`、`src/services/platform`、`src/types/*.generated.d.ts`、`package.json`、`vite.config.ts`、`.eslintrc.js`
- 脚本 `SHARED_PATHS`: `src/common/utils`、`src/common/types`、`src/store`、`src/router`、`src/permission.ts`、`src/services/system`、`src/services/platform`、`src/types`

差异：
- 脚本把 `src/types` 当整个目录扫（包含所有 generated），SKILL.md 精确到 `*.generated.d.ts`
- 脚本**没有**扫 `package.json` / `vite.config.ts` / `.eslintrc.js`（这些不在 `src/` 下）

**这个差异是故意的**：脚本只对比 `src/` 下的源码文件，不对比根目录配置文件——因为配置文件的"共享度"很低，`package.json` 里每个子应用的 name / dependencies 都不同，大部分内容都是 DRIFT，全量扫会输出一大片噪音。而协议的文本描述覆盖更广，让 agent 在看到这些文件被修改时也触发协议询问，但不依赖脚本去自动 diff。

**这是一次"写给人的规则"和"写给工具的规则"的边界**——协议的受众是 agent，需要覆盖所有"值得提醒"的路径；脚本的受众是人（或调用它的 agent），需要输出**信噪比高**的结果，所以覆盖范围更窄。第十三阶段首次明确区分这两种"作用域"——同一个概念（共享层）在不同层的定义可以不同。

#### 13.6 第十三阶段的意义：从"点事件"到"持续过程"

前十二阶段的 efc-harness 本质上是一个**点事件处理器**：用户调用 `/efc-harness cmp-web`，skill 把 cmp-web 改造到目标状态，结束。改造完成那一刻，skill 的职责就结束了。

第十三阶段让 efc-harness 承担起**持续过程的维护**：

| 维度 | 前十二阶段 | 第十三阶段 |
|---|---|---|
| 时间模型 | 点事件（调用 → 改造 → 完成）| 持续过程（改造完成后继续承担漂移监测责任）|
| 关注对象 | 单个子应用的内部状态 | 多子应用之间共享层的对齐度 |
| Sensor 时机 | 改造过程中（hook 跑 tsc / eslint） | 改造之后的每一次共享层修改（PostToolUse WARNING） |
| 工具 | 诊断 / 派发 / 汇报 | 诊断 / 派发 / 汇报 + **漂移快照** |
| 协议类型 | 只有代码级别的 guide + sensor | 代码级别 + 协作级别的 guide + sensor |
| 人的角色 | 调用方、最终汇报读者 | 调用方、汇报读者、**同步决策者** |

第十三阶段之后，即使不再调用 `/efc-harness`，只要 agent 在会话里修改任何子应用的共享层文件，整个机制都会在背景里运作：hook 打 WARNING、agent 读到后询问用户、用户拿脚本报告做决定。**skill 的"活性"从一次调用延展到了每一次跨会话的编辑**。

**这是 harness 最深层的意图**：不是"一次性把东西改好"，而是"让正确的状态能被持续维持"。前十二阶段把代码从 harness-free 改成 harness-on，第十三阶段把 harness-on 的**维持成本**降到足够低——低到人可以接受每次都被问一句"要不要同步"，低到工具可以在 0.3 秒内告诉你差多少。

**一个可以推广的元原则**：

> **任何让多个同类单元保持对齐的系统，必须同时提供：一份协议（告诉 agent 什么时候该问）、一个 sensor（捕捉触发条件发生的瞬间）、一个工具（把"差异"变成具体数字）、一条交互（把决定权交还给人）**。
>
> 四者缺一不可。缺协议 → agent 不知道该做什么；缺 sensor → agent 会忘记；缺工具 → 人无法快速决策；缺交互 → agent 会擅作主张。

第十三阶段是第一次在 EFC 项目里把这四件事**显式地同步到位**。它们在前十二阶段其实都存在过雏形（CLAUDE.md 禁止事项、PostToolUse tsc hook、/health 审计、agent 在改造完让用户 review），但没有被串成一个针对"漂移维护"的完整回路。第十三阶段把它们明确地组织起来，并且第一次明确地说"**这是 skill 的一部分，而不是 skill 之外的配套**"。

**从 skill 演化的节奏看**：第十一 / 十二 / 十三阶段都在 2026-04-11 同一天发生。第十一阶段让 skill 从文档变程序（结构变化）；第十二阶段让 skill 从剧本变调度员（内容变化）；第十三阶段让 skill 从点事件变持续过程（时间范围变化）。同一天三次迭代印证了一个早期判断——**有了高质量参考源之后，skill 的演化节奏会急剧加快**，因为每一次迭代都有可观测的基线可以对照，可以快速识别"哪里还不够好"。这种加速本身也是 Harness 理论里一个未被充分讨论的收益：**参考源不只是让当前任务变简单，还让 skill 的进化曲线变陡**。

### 第十四阶段：6 子应用全部升级完毕 → skill 大瘦身 + 协议精化（4/12 追加）

2026-04-12，6 个子应用（sms-web / cmp-web / cms-web / cop-web / cos-web / csc-web）全部完成 harness 升级（全量 TS 化 + 零 any + Vite 开发模式 + pre-commit 三道关卡）。此后 skill 经历了一次根本性的角色转换：从"改造工具"变成"维护工具"。

#### 14.1 改造产物大清理

**删除的文件**（合计 1313 行）：
- `troubleshooting.md`（报错索引 + any 替换表）——不会再做 any 清理
- `execution-steps.md`（A-G / P1-P6 步骤定义 + subagent 契约）——不会再跑改造流程
- `conventions.md`（红线 + 分片规则）——红线已在 AGENTS.md 禁止事项覆盖
- `vite-migration.md`（10 步迁移清单，1057 行）——不会再做 Vite 迁移
- `cmp-web-index.md`（案例索引）——已拆入上述文件后随之删除

**保留的文件**：
- `dependency-constraints.md`（版本锁定表 + pnpm overrides）——日常依赖升级仍需查阅

**合并 efc-upgrade skill**：整个 efc-upgrade skill 目录删除，内容吸收进 efc-harness。efc-harness 的 description 合并了 efc-upgrade 的触发关键词（"升级依赖""升级 Vite""Vite 启动报错"等），确保 skill 匹配器对这些意图仍能命中。

**最终结构**：SKILL.md 71 行 + dependency-constraints.md 48 行 = 119 行。从最初的 1692 行精简 93%。

**设计判断**：改造阶段的知识不需要永久驻留在 skill 里。新 agent 遇到类似场景，直接 Read 已完成子应用的成品代码就是最好的参考——代码本身就是文档。skill 应该只保留**活知识**（版本约束会随时间变化）和**不可从代码推导的协议**（共享层同步规则、csc-web 豁免）。

#### 14.2 共享层协议精化

基于全量 drift 扫描和逐项核查的结果，协议表格从 7 行扩展到 8 行，覆盖范围显著调整：

| 变化 | 旧 | 新 |
|------|---|---|
| `src/common/` | 只覆盖 `utils/` + `types/` | **整个目录** |
| `src/services/` | 只覆盖 `system/` + `platform/` | **整个目录，必须统一** |
| `src/types/` | 只覆盖 `*.generated.d.ts` | **整个目录，必须统一** |
| `vite.config.ts` | 笼统"harness 字段一致" | `port` 必须和 `vue.config.js` 一致，其余尽量统一 |
| `src/filters/` + `src/validate/` | 未覆盖 | 新增行，标注"内容按业务有差异，不强制同步" |

同时统一了 cos-web / csc-web 的 `filters` / `validate` 目录位置——从 `src/common/` 移到 `src/` 根下，对齐其他 4 个子应用。

#### 14.3 子应用知识库文档去 Harness 化

此前每个子应用的 `.memory/apps/{APP}.md` 末尾都有"Harness 工程化"和"Harness Phase 2"两个章节（合计 546 行）。在所有子应用升级完毕后，这些静态记录变成了"快照过时但永远不会更新"的死文档。

**决策**：全部删除。harness 状态由 skill 的 14 项诊断检查实时判断，不再需要在知识库里人工维护。各子应用的 `.memory/apps/{APP}.md` 回归纯业务文档定位。

#### 14.4 drift 脚本与协议的校准

第十三阶段遗留的路径不一致问题（§ 13.5）在本阶段全部修复：
- `SHARED_PATHS` 从 `src/common/utils` + `src/common/types` 合并为 `src/common`
- `src/services/system` + `src/services/platform` 合并为 `src/services`
- 新增 `src/filters` + `src/validate`
- 新增 `package.json` + `vite.config.ts` + `.eslintrc.js`

PostToolUse hook 的 regex 同步扩展，现在匹配 `src/common/` / `src/services/` / `src/types/` 整个目录而非子路径。

**至此，skill、AGENTS.md、settings.json hook、drift 脚本四处的共享层路径定义完全一致。**

#### 14.5 F 类遗留项清理

P3 分类报告中 5 项"需人工决策"的 F 类 drift 全部闭环：

| 项 | 决策 | 理由 |
|---|---|---|
| cop-web `uploadFile` 进度递增 | 回滚到 sms-web 版本 | harness 基准统一优先于一个子应用的局部优化 |
| csc-web `router/index.ts` | 保持不变 + 文档标注永久豁免 | csc-web 是租户端独立部署，这三项删除是架构必然 |
| csc-web `shims.tools.d.ts` 手写 declare | 装 @types 包替代 | 官方类型更安全，tsc 验证零错 |
| cms-web `tagsView` 可选化 | 收紧回必选 | 所有调用点都传了 view，可选标记无实际意义 |
| cop-web `api.d.ts` 冗余 namespace | 换为 `TaskBean` + 删除 | 5 行手写残片应被 generated 真实类型替代 |

#### 14.6 阶段定位

第十四阶段是 harness 实践的**收官阶段**。如果说第一到第十三阶段是"建设"——从零到一地建立工程化基础设施、skill 演化范式、共享层同步协议——那么第十四阶段是"交付后的维护态切换"：

- **skill 的定位**从"改造工具"变成"维护诊断 + 依赖约束查阅"
- **协议**从"建设期的同步规则"变成"日常开发的共享层操作守则"
- **drift 脚本**从"改造收尾的对齐工具"变成"日常巡检的信息快照"

这个切换的标志性动作是**删除 1313 行改造阶段产物**——承认"这些知识完成了历史使命"，而不是让它们永远占据 skill 的上下文窗口。

### 第十五阶段：PreToolUse 防护 + 诊断项 #15 template 禁 typeof/instanceof（4/13 追加）

第十四阶段完成了从"改造工具"到"维护工具"的切换。第十五阶段紧接着在**维护态**下新增了两类防御措施——一类防止 agent 误改不该碰的文件，一类防止 Vue 2 模板中出现运行时陷阱。

#### 15.1 PreToolUse hook：写前拦截

这是 harness 实践中**第一次使用 PreToolUse hook**（此前所有 hook 都是 PostToolUse——事后检测）。新增两个 guard 脚本：

**`guard-generated-types.sh`**：拦截对 `src/types/*.generated.d.ts` 的直接编辑。这些文件由 openapi-typescript 自动生成，手动编辑会在下次重新生成时被覆盖。hook 返回 `{"decision":"block","reason":"..."}` JSON，agent 收到 block 后会停止编辑并引导用户使用 `/efc-api-types` skill 重新生成。

**`guard-infra-config.sh`**：拦截对 6 个子应用的基建配置文件（`.eslintrc.js` / `babel.config.js` / `postcss.config.js` / `.prettierrc` / `tsconfig.json`）的直接编辑。这些文件必须 6 个子应用同步修改，agent 不应该只改一个而忘记其他 5 个。hook 返回 block 并提示"请确认同步意图后再编辑"。

这两个 hook 的设计特点：

- **只拦截，不修改**：hook 本身不做任何自动修复，只是阻止写入并给出原因。修复决策权留给人或上层 agent
- **JSON 协议**：用 `{"decision":"block","reason":"..."}` 而非 exit code 通信。这是 Claude Code PreToolUse hook 的标准协议——exit 0 但输出 block JSON 等于"有条件拒绝"
- **与 PostToolUse 形成闭环**：PostToolUse 的共享层 WARNING 是"事后提醒"，PreToolUse 的 guard 是"事前拦截"。两者覆盖不同的场景：PostToolUse 适用于"改了之后要不要同步"的决策，PreToolUse 适用于"根本不应该碰"的硬性约束

#### 15.2 诊断项 #15：template 禁 typeof/instanceof

新增检查项：Vue 2 的 `<template>` 编译器遇到 `typeof` / `instanceof` 时，不会原样输出 JavaScript 运算符，而是将其转为 `@babel/runtime/helpers` 的 `_typeof()` / `_instanceof()` 调用。这些 helper 函数在 Vite dev server 下不存在（Vite 不走 Babel），导致**页面白屏**。

这个问题在第十四阶段的 csc-web 升级中首次发现（vite-migration.md Step 11.4），当时作为个案修复。第十五阶段将其提升为正式禁止事项（`AGENTS.md` 禁止事项新增一条）和诊断检查项（efc-harness SKILL.md 第 15 项），确保未来所有 agent 都能自动检测到这类模板用法。

#### 15.3 PostToolUse 共享层 hook 扩展

共享层 WARNING hook 的路径匹配从原来的 9 项扩展为 13 项，新增：

- `babel.config.js` — Babel 配置，影响 Vue CLI build
- `postcss.config.js` — PostCSS 配置，影响样式处理
- `.prettierrc` — 格式化配置
- `tsconfig.json` — TypeScript 编译配置

这些文件此前不在 hook 监控范围内——agent 改了一个子应用的 `tsconfig.json` 不会收到同步提醒。扩展后，所有影响构建和代码质量的配置文件都被共享层协议覆盖。

#### 15.4 三层防护模型的完善

至此，harness 的配置保护形成了完整的三层模型：

```
Layer 1: PreToolUse guard（写前拦截）
  → generated 类型文件：绝对不允许编辑
  → 基建配置文件：必须确认同步意图后才编辑

Layer 2: PostToolUse sensor（写后检测）
  → tsc --noEmit：类型检查
  → eslint：规范检查
  → 共享层 WARNING：同步提醒

Layer 3: pre-commit（提交关卡）
  → lint-staged + tsc --noEmit + vitest
```

第一层防"不该碰的碰了"，第二层防"碰了但碰坏了"，第三层防"坏了但提交了"。三层之间没有重叠——每一层都有独立价值，缺任何一层都会让特定类型的错误溜过去。

### 第十六阶段：基建配置统一 + Vite 开发环境可用性 + 全 9 子应用覆盖（4/14 追加）

第十五阶段建立了三层防护模型。第十六阶段在此基础上做了两件事：**消除 6 个共享子应用间的基建配置碎片化**，以及**让所有 9 个子应用的 Vite 开发模式真正可用**。

#### 16.1 基建配置统一

此前 6 个子应用的基建配置虽然"差不多"，但每个都有零散差异。本阶段以 sms-web 为基准，逐文件排查并统一：

| 文件 | 差异描述 | 统一动作 |
|------|---------|---------|
| `babel.config.js` | cop/cos/csc-web 多余 `babel-plugin-transform-vite-meta-glob`（搜索确认 0 处实际调用） | 移除插件，6 个子应用完全一致 |
| `.prettierrc` | cop/csc-web 多一项 `"arrowParens": "avoid"` | 移除，6 个子应用完全一致 |
| `postcss.config.js` | 已一致 | 无需变更 |
| `.eslintrc.js` | 已一致 | 无需变更 |
| `tsconfig.json` | paths 路径别名碎片化严重——cos-web 有大量无 `/*` 冗余版本、cms/cop-web 有无用 `interface/*`/`task/*`、filters 路径不一致 | 统一 compilerOptions 顺序和 paths 基准，按需保留 `bpmn-js`（cos/csc）、`task/*`（cop）、`assets/*`（cos） |
| `vue.config.js` alias | cms-web filters 指向 `src/common/filters`、cmp-web 多余 `img`、cop-web 多余 `CodeMirror`/`jQuery` | 修正 filters 路径、删除无用 alias |
| `vite.config.ts` alias | cos/csc-web filters 指向 `src/common/filters` | 修正为 `src/filters`，与 vue.config.js 完全对齐 |

**排查方法**：不是简单 diff，而是先用 `grep -r` 确认每个额外 alias 的实际使用量，0 使用的直接删除，有使用的保留。`guard-infra-config.sh` 的 PreToolUse 拦截在过程中验证了防护有效——单独修改配置文件会被 block。

#### 16.2 Vite 开发环境可用性修复

第十四阶段完成了"6 个子应用的 Vite 配置就绪"，但 `pnpm run dev`（Vite 模式）在多数子应用上仍有运行时问题。本阶段逐一修复，使所有子应用真正可以用 Vite 启动开发：

| 修复项 | 影响范围 | 说明 |
|--------|---------|------|
| Sass `@import` 废弃警告静默 | 全部 9 个子应用 | Sass 2.0 将移除 `@import`，但 Element UI 等三方组件大量使用，短期无法改。通过 Vite `css.preprocessorOptions.scss.silenceDeprecations` 配置静默 |
| webpack 4/5 冲突 | cmp/cop/cos/csc-web | pnpm strict 模式下 `webpack@5`（Vite 依赖）和 `webpack@4`（Vue CLI 依赖）幽灵依赖冲突。添加 `webpack@4.47.0` 到 devDeps 显式锁定 |
| `.npmrc` 统一 | cmp/cop/cos/csc-web | 添加 `shamefully-hoist=true` + `strict-peer-dependencies=false` 统一包管理器行为 |
| 路由导航错误静默 | sms/cms/cmp/cop/cos/csc-web | `Router.prototype.push/replace` 的 `NavigationDuplicated` / `NavigationRedirected` 错误在 Vue Router 3.x 是已知设计缺陷，补上错误捕获 |
| WebSocket proxy ws 升级 | sms-web | `devServer.proxy` 的 WebSocket 路径需要 `ws: true` 才能正确升级协议 |
| `import.meta.globEager` → `import.meta.glob` | cop/cos/csc-web | Vite 3+ 移除了 `globEager`，改用 `import.meta.glob(..., { eager: true })` |
| `global → globalThis` polyfill | cop/cos-web | diff2html 等老 CJS 包在浏览器访问 `global`，Vite 不 polyfill。通过 `define: { global: 'globalThis' }` 映射（vitest 模式跳过） |
| filters 导出补全 | cos/csc-web | `src/filters/index.ts` 缺少部分 re-export，Vite tree-shaking 严格模式下报错 |
| 后端权限接口字段 | sms-web | `childs` → `children` 字段名对齐后端最新 API |

#### 16.3 排除子应用的轻量 harness

此前 scr-web / main-web / form-web 不参与共享层同步协议，但也缺乏基本的工程化保障。本阶段为这三个子应用完成了**轻量 harness**（不做共享层同步，只建立自身的质量关卡）：

| 子应用 | 完成内容 |
|--------|---------|
| **scr-web** | JS→TS 迁移（services/store/router/utils/config/components）、ESLint 加严、Vite 配置 + index.html 入口、vitest 测试、pre-commit、TS 4.9 升级 |
| **main-web** | JS→TS 迁移 21 文件（services/store/hooks/mixins/layouts/utils/permission）、ESLint 加严、vitest 测试、pre-commit、TS 4.5→4.9 + vue-tsc 升级、安全升级依赖（axios/vuex/qs/dayjs） |
| **form-web** | 代码已全量 TS（无迁移需求）、ESLint 加严、vitest 服务层测试、husky pre-commit |

至此，EFC 全部 9 个子应用均有 harness 保障。CLAUDE.md 禁止事项更新，标注三个排除子应用的完成状态。

#### 16.4 工程差距分析

基于 `harness-frontend-patterns.md` 六大配置面理论，对 EFC 当前状态进行系统性差距分析，产出 `docs/harness-gap-analysis.md`。已做到 10 项，待改进 7 项（按优先级排序），其中：
- 第 1 项（基建配置统一 + PreToolUse 保护）在本阶段全部完成
- 第 2 项（构建验证 Hook）的 PreToolUse 部分完成，仅剩可选的 build 验证
- 第 3~7 项为低优先级，按需推进

#### 16.5 遗留清理

- 删除 sms-web / cms-web / cos-web 遗留的 `upload.js`（SCP 部署脚本，不再使用）
- 删除全部子应用遗留的 `Jenkinsfile`（仅执行 build 且错误被 `|| echo` 静默忽略，已被 pre-commit 替代）

### 第十七阶段：Sass 工具链统一升级 + SCSS 语法现代化（4/16 追加）

第十六阶段让 Vite 开发模式可用，但 Dart Sass 的废弃警告只是通过 `silenceDeprecations` 静默了——底层工具链和 SCSS 源码仍停留在旧版本。第十七阶段从根源上解决这个问题：升级 Sass 工具链、修正 SCSS 语法、统一 silenceDeprecations 配置。

#### 17.1 Sass 工具链升级

6 个共享子应用（sms/cmp/cms/cop/cos/csc-web）统一升级：

| 包 | 旧版本 | 新版本 | 升级原因 |
|---|--------|--------|---------|
| `sass` | `~1.32.6` | `^1.83.0` | 旧版 Dart Sass 不支持 `silenceDeprecations` API，需 ≥1.79 |
| `sass-loader` | `^8.x` | `^10.4.1` | 旧版不支持 `additionalData`（只有 `prependData`），也不支持 `sassOptions.silenceDeprecations` 传递 |

同时 `vue.config.js` 的 `css.loaderOptions.sass` 配置从 `prependData` 改为 `additionalData`（sass-loader@10 的 breaking change），并在 `sassOptions` 中添加 `silenceDeprecations` 配置，让 webpack（Vue CLI）构建也能静默 Dart Sass 的废弃警告。

#### 17.2 SCSS 语法现代化

Dart Sass 2.0 将移除 `@import`、`/` 除法运算符、`global-builtin` 等遗留特性。虽然短期内通过 `silenceDeprecations` 静默了警告，但项目自身代码中的部分语法也需要修正：

**Vue 2 子应用（sms/cmp/cms/cop/cos/csc-web）**：
- `@use` → `@import`：部分 SCSS 文件（如 `hack.scss`）误用了 `@use` 语法，但在 `@import` 体系中混用 `@use` 会导致作用域隔离问题。统一回退到 `@import`（在 Sass 2.0 之前 `@import` 仍是正确选择）
- `>>>` → `::v-deep`：Vue 2 中 `>>>` 深度选择器已废弃，改为 `::v-deep` 伪元素

**Vue 3 主应用（main-web）**：
- `::v-deep` → `:deep()`：Vue 3 使用新的 `:deep()` 伪类替代 Vue 2 的 `::v-deep`。这是 Vue 3 编译器的要求，不修正会导致 ESLint `vue/valid-v-deep` 报错

#### 17.3 silenceDeprecations 统一

`vite.config.ts` 和 `vue.config.js` 的 silenceDeprecations 统一为完整的 5 项：

```
['legacy-js-api', 'import', 'global-builtin', 'slash-div', 'function-units']
```

此前第十六阶段只在 vite.config.ts 中配置了部分项。本阶段补齐了：
- `vite.config.ts`：cos-web / csc-web / cop-web 补齐缺失项
- `vue.config.js`：通过 `sassOptions.silenceDeprecations` 传递（需 sass-loader@10+）
- cms-web `vite.config.ts` 单独补齐（此前遗漏）

#### 17.4 main-web commitlint 配置

main-web 新增 commitlint 配置，与 6 个共享子应用的 commit 规范对齐。此前 main-web 的 pre-commit 只有 lint-staged + tsc + vitest，缺少 commit message 格式校验。

#### 17.5 阶段定位

第十七阶段是**构建工具链层面**的统一——此前阶段主要处理代码层（TS 迁移、ESLint 规则、类型生成）和配置层（tsconfig/babel/prettier/alias），本阶段向下深入到 CSS 预处理器工具链。

升级 Sass 的意义不仅是消除警告：`sass@^1.83.0` 是为未来迁移到 Sass module system（`@use` / `@forward`）做准备的必要前置。当前阶段选择保留 `@import` + `silenceDeprecations` 是务实的——Element UI / cmp-element 等三方组件短期内不会迁移到 `@use`，强行迁移会引入大量 breaking change。

### 第十八阶段：代码格式化统一 + 健康检查实践（4/16 追加）

基于 `ai-project-health-checks-2026-04-16.md` 的健康检查理论——"可机械验证 > 散文指南"、"Hooks 是基本盘"——对全部 9 个子应用执行了一次代码格式化统一。这是将健康检查理论直接落地为工程动作的第一次实践。

#### 18.1 Prettier 配置统一

全部 9 个子应用（sms/cmp/cms/cop/cos/csc/scr/main/form-web）统一执行：

| 变更项 | 旧值 | 新值 | 原因 |
|--------|------|------|------|
| `.prettierrc` printWidth | 300 | **120** | printWidth: 300 等于"不换行"，失去了格式化意义。120 是行业标准阈值 |
| ESLint `indent` 规则 | `['error', 2]` | **`'off'`** | 格式化交给 Prettier 统一处理，ESLint 只管逻辑——避免两者冲突 |
| ESLint `@typescript-eslint/indent` | `['error', 2]` | **`'off'`** | 同上 |
| `.prettierignore` | 不存在 | **新增** | 排除 `node_modules` / `pnpm-lock.yaml` / `dist` / 构建产物 |

配置变更后，对全部 9 个子应用执行 `prettier --write` 全量格式化（commit 消息：`style: 统一 prettier 格式化（printWidth: 120）`）。

#### 18.2 格式化后的级联修复

全量格式化触发了一系列级联问题，逐一修复：

| 问题 | 子应用 | 修复方式 |
|------|--------|---------|
| `eslint-disable-next-line` 注释与被禁用的代码行被 prettier 折叠到不同行，导致注释失效 | cms-web / cos-web | 重新对齐注释位置 |
| Vue 2 多行 `:class` 属性被 prettier 拆行后，`vue-template-compiler` 编译错误 | cmp-web | 合并为单行 |
| `brace-style` ESLint 规则与 prettier 输出冲突 | cos-web | 调整冲突点 |

这些问题体现了**格式化不是纯粹的文本操作**——Vue 2 的模板编译器和 ESLint 的行级注释都对代码的物理行布局有隐含依赖。

#### 18.3 csc-web 补增 husky hook

csc-web 此前在第十四阶段的 harness 升级中配置了 pre-commit 脚本，但 husky hook 注册缺失。本阶段补增 `feat: 增加 husky hook`，使 csc-web 的 pre-commit 链（lint-staged + tsc + vitest）真正生效。

#### 18.4 健康检查理论与 EFC 实践的对照

`ai-project-health-checks-2026-04-16.md` 提出了三层健康检查架构（代码级 → 流程级 → 系统级）。EFC 当前状态对照：

| 理论层次 | 理论内容 | EFC 当前覆盖 |
|---------|---------|-------------|
| **代码级** | Sensors + Hooks + Back-pressure | ✅ tsc/eslint PostToolUse hook + PreToolUse guard + pre-commit 三道关卡 + prettier 格式化 |
| **代码级** | 成功静默，失败只报错误 | ✅ hook 只输出错误行，成功无输出 |
| **代码级** | Hooks > Rules（长对话衰减） | ✅ settings.json hooks 强制执行，CLAUDE.md 作为指南层 |
| **流程级** | Build-Verify 四步流程 | ✅ pre-commit（lint + tsc + test）覆盖；完整 build 验证为可选项 |
| **流程级** | Loop 检测 | ❌ 未实施（当前无明显需求） |
| **流程级** | 六阶段 CI/CD | ⚠️ pre-commit 是主力门禁，CI 层面按需补充 |
| **系统级** | 三轮 AI 代码审查 | ❌ 未实施 |
| **系统级** | 自愈反馈循环 | ❌ 超出当前项目阶段 |

#### 18.5 阶段定位

第十八阶段是**代码质量基线的最后一块拼图**。此前阶段依次覆盖了类型系统（TS 迁移 + zero-any）、测试覆盖（vitest）、构建工具链（Vite + Sass）、共享层一致性（drift + 同步协议）。本阶段补上了**格式化一致性**——最容易被忽视但对 diff 可读性影响最大的维度。

printWidth: 300 → 120 的改动量很大（全量 prettier 重格式化），但这是一次性成本。此后每次 commit 的 prettier + lint-staged 会自动保持格式一致，不再产生"纯格式化 diff 噪音"。

---

## 三、最终成果

### 数据对比

| 指标 | 改造前 | 第一轮改造后（4/9） | 类型精确化 + 配置审计（4/10 上午） | 第二阶段：全量 .ts + 零 any（4/10 下午） |
|------|--------|--------|--------|--------|
| 业务 `: any` | 560 处 | **0 处**（services 层） | **2 处**（blob 特殊代码） | **0 处**（业务 .ts + .vue 全清，不含豁免区） |
| tsc 报错 | 未启用 | **0 报错** | **0 报错** | **0 报错** |
| ESLint 报错 | 未启用 | **0 报错** | **0 报错** | **0 报错** |
| 测试覆盖 | 0 | **41 文件 / 1313 tests** | **146 文件 / 2896 tests** | **146 文件 / 2896 tests** |
| 类型文件 | 0 | **8 个** | **8 个** | **8 个** |
| `src/` 下 .js 文件总数 | ~200 个 | services 层 0 | **30+ 个**（views / filters / store / router / utils / lang / 入口 等残留） | **0 个**（整个 `src/` 目录） |
| 无泛型 `IResponseList<>` | — | 688 处 | **356 处**（↓48%） | 356 处（合理保留，外部服务） |
| 无泛型 `IResponseData<>` | — | 2172 处 | **917 处**（↓58%） | 917 处（合理保留，聚合/统计接口） |
| `Record<string, unknown>` 参数 | — | 1968 处 | **897 处**（↓54%） | 897 处（合理保留，跨服务兜底） |
| pre-commit 关卡 | 仅 lint | **lint + tsc + test** | **lint + tsc + test** | **lint + tsc + test** |
| Claude Code hooks | 无 | **tsc + eslint 实时反压** | **tsc + eslint 实时反压** | **tsc + eslint 实时反压** |
| Skills | 0 | **8 个** | **8 个**（描述压缩合规） | **8 个**（efc-harness 新增检查项 12/13 + 提示词 H/I） |
| Rules 文件 | 0 | 1 条（api-rules） | **4 条**（+ routing / store / i18n） | **4 条**（i18n-rules 修正为 `.{js,ts}`） |
| Hook 子应用覆盖 | 无 | 仅 sms-web（硬编码） | **全部 `*-web`** 子应用（动态路径） | **全部 `*-web`** 子应用 |
| `no-explicit-any: error` 作用域 | 无 | services/ 专属 override | services/ 专属 override | **顶层 `rules`**（豁免 spec / generated / shims） |

> **4/10 的两次推进**：
> - **上午（类型精确化 + 配置审计）**：核心是**类型精确化**——将 `Base.IResponseList<>` 补充为 `Base.IResponseList<Server>` 等具体泛型，将 `Record<string, unknown>` 参数替换为 `Partial<Tenant>` 等后端实体类型；同时第八阶段做完项目级配置审计，hook 泛化 + rules 从 1 条扩到 4 条 + skill 描述压缩
> - **下午（第二阶段：全量 .ts + 零 any）**：把第一轮没碰的业务表达层（views / filters / validate / directive / mixins / lang / 入口 / 组件 utils）和基础设施层（common/utils / store / router / permission.js）一次性 .ts 化，并把 `no-explicit-any: error` 提升到顶层。完成后 sms-web 成为整个 `src/` 目录 **0 个 .js + 业务代码 0 处 any** 的端到端类型强保护系统

### Git 提交历史

```
73cbe2f refactor: 移除 models/ 目录，类型统一迁移到 definitions
66dcfb2 fix: 锁定 webpack@4.47.0 修复 Node 16 兼容性
ef9acc1 refactor: 消除 spec.ts any + 修复 views 层直接调用 request
e4f5413 test: 添加 services 层全量测试覆盖
3ac16f3 refactor: services 层 JS→TS 迁移 + 类型标注
e2b3e69 chore: 添加后端微服务 TypeScript 类型定义文件
0844bce chore: 配置 harness 工程化基础设施
231148c chore: 升级 vite 版本
```

### Harness 六大配置面覆盖情况

| 配置面 | 产物 |
|--------|------|
| **CLAUDE.md** | 项目级 CLAUDE.md（5 条禁止事项 + 输出语言声明）；第八阶段删除了空的 sms-web/CLAUDE.md，业务知识统一由 `.memory/apps/*.md` 承载 |
| **Rules** | 4 条带 `paths:` frontmatter 的 rules：api-rules、routing-rules、store-rules、i18n-rules（按需加载，不污染主上下文） |
| **Skills** | 7 个 skill：efc-api-types、efc-backend-connect、efc-harness、efc-docs、efc-new-module、efc-cmp-platform、efc-cms-monitor（第十四阶段 efc-upgrade 合并入 efc-harness，efc-harness 精简为 71 行维护诊断工具） |
| **Hooks** | PreToolUse：guard-generated-types + guard-infra-config 写前拦截；PostToolUse：tsc + eslint 实时反压 + 共享层 WARNING。第八阶段泛化到所有 `*-web`，第十五阶段新增 PreToolUse 层 |
| **Back-pressure** | pre-commit 三道关卡 + vitest dot reporter（沉默设计） |
| **Sub-agents** | 改造过程大量使用并行 sub-agent 执行（类型生成、迁移、测试分别并行） |
| **MCP** | 暂未配置（当前阶段不需要外部工具集成） |
| **Meta 层（新）** | `/health` skill 审计六层配置栈自身，作为配置级的 Sensor |

---

## 四、执行模式的演化

整个改造过程中，执行模式经历了三次演化：

### 1.0：单 agent 顺序执行

最初尝试在一个会话中完成所有步骤。很快发现不可行——services/ 目录有 35 个 .js 文件、3000+ 行的 platform/index.ts，单个 agent 的上下文窗口无法容纳。

### 2.0：人工拆分提示词 + 并行 agent

改为由主 agent 生成提示词，用户手动复制到新 agent 执行。这解决了上下文限制问题，也允许并行——system/ 和 services/ 的迁移可以同时进行。

### 3.0：诊断器 + 提示词生成器（efc-harness skill）

将 2.0 模式固化为 skill。用户调用 `/efc-harness cmp-web`，skill 自动扫描子应用状态，只为未完成的项目生成提示词。这样：
- 不重复已完成的工作
- 每个提示词自包含（agent 不需要额外上下文）
- 用户可以按推荐顺序执行，也可以跳过不需要的步骤

但 3.0 仍然是"半自动"——用户是 orchestrator，要手工复制提示词、记住 DAG 顺序、判断哪些可并行、处理失败后的重试决策。一次完整改造跨越半天到几天，每个步骤后都有一次"切回来看结果"的暂停。

### 4.0：诊断器 + 主 agent 纯编排（第十一阶段产物）

第十一阶段把 skill 重写成"主 agent 纯编排 + 自动派 subagent 执行 DAG + 失败 3 次升级重跑"的完整自动化模型。用户的角色从 orchestrator 变成 **reviewer**——调用时传一个 {APP} 参数，等最终汇报打印出来读一次。中间 0 个人工暂停点。

**和 3.0 的核心区别**：

| 维度 | 3.0 | 4.0 |
|---|---|---|
| 用户动作 | 复制提示词到新 agent 粘贴 → 等结果 → 决定下一步 | 调用 skill → 等最终汇报 → 读一次 |
| DAG 执行 | 用户按推荐顺序手动启动 | 主 agent 按依赖图自动派发，并行点自动开多个 Agent |
| 失败处理 | 用户看错误决定重试 / 跳过 | 3 次升级重跑：原 subagent → 诊断 subagent（一轮）→ 诊断 subagent（二轮）→ 失败清单 |
| 自动修复范围 | 无 | auto-fix 白名单（5 条允许 + 8 条禁止）|
| 汇报形式 | 每步骤一份 markdown 片段 | 最终一次 7 段式固定模板 |
| subagent 通信 | 自由格式 | 强制 `STATUS: SUCCESS / STATUS: FAILURE` 第一行协议 |

**这个演化过程本身的递进**：

1. 1.0 → 2.0：解决**容量**问题（单 agent 上下文不够），拆成并行
2. 2.0 → 3.0：解决**重复**问题（每次都要重写提示词），固化成 skill
3. 3.0 → 4.0：解决**暂停**问题（用户是瓶颈），主 agent 接管编排

每一次演化都是在**前一版被实际痛点逼到墙角**后才发生的——这正好对应 HumanLayer 的建议"**从简单开始，失败后再改进**"。如果一开始就冲着 4.0 去设计，skill 会塞满大量"理论上有用但实际不需要"的机制（比如复杂的重试退避算法、分布式锁、断点续传等），反而很难迭代。

**4.0 还不是终点**：几个已知的缺口留给后续版本——
- subagent 的原始错误日志很长时会污染主 agent 上下文，可能需要"日志落盘 + 主 agent 只读摘要"的机制
- 跨子应用改造（一次 `/efc-harness all`）还没实现，目前只支持单子应用
- auto-fix 白名单需要在实战中积累新条目，现在的 5 条是基于 sms-web 改造经验的最小集
- 诊断 subagent 的"宁可保守"边界可能过于严格，会有误 OUT_OF_WHITELIST 的场景——需要收集案例后再精调

---

## 五、理论 vs 实践：哪些建议落地了，哪些没有

### 落地了的

| 理论建议 | 实际做法 |
|---------|---------|
| Computational Sensor 先行 | ESLint + tsc + vitest 构成第一道防线 |
| 反压的"沉默设计" | vitest reporter 设为 `dot`，tsc 只输出前 20 行错误 |
| CLAUDE.md 人工精写 | 手工编写，<100 行，只包含禁止事项和架构链接 |
| Skills 渐进式披露 | 8 个 skill 按需加载，不污染系统提示 |
| Hooks 强制执行 | PostToolUse hook 是 Harness 层（非 Skill Pack 层），模型无法绕过 |

### 没有落地的

| 理论建议 | 原因 |
|---------|------|
| Inferential Sensor（review agent） | `data.success` 检查和 Vue watch→methods 的检测需要语义理解，投入产出比不高 |
| GAN 式 Generator-Evaluator 循环 | EFC 是管理后台，不是面向消费者的前端，设计质量不是核心关注点 |
| Playwright MCP 视觉验证 | 项目没有 E2E 测试基础设施，属于下一阶段 |
| Context Reset / feature_list.json | Opus 4.6 的上下文能力足够，改造过程中没有遇到上下文焦虑 |

### 理论与实践的偏差

**`no-restricted-globals` 的取舍**：理论上应该禁止 `setTimeout/setInterval`（CLAUDE.md 明确列为禁止事项）。但实际执行后发现项目中有合理的防抖场景，全局禁止会产生大量误报。最终移除了这条规则。

这印证了 Birgitta Böckeler 的观点：**Guides 应精简，避免"指令过载"**。禁止事项可以写在 CLAUDE.md 中作为 Guides（agent 会参考但不强制），不一定需要 ESLint 规则作为 Sensor 强制执行。

**`any` 的处理策略**：理论上应该用 `unknown` 替代所有 `any`。但实际中 `shims-ajax.d.ts` 的 `data?: any`（请求体参数）改成 `unknown` 会导致所有现有调用报错，修复成本远大于收益。最终选择保留这一处 `any`，属于务实的妥协。

---

## 六、可复制的模式

基于 sms-web 的经验，我们提炼出可复制到其他子应用的模式：

### 执行顺序

```
efc-upgrade（基础设施升级）
    ↓
efc-harness 诊断（扫描现状）
    ↓
提示词 A（配置 ESLint + pre-commit + vitest + 单泛型签名）
    ↓
提示词 B（生成类型文件，直接从 sms-web 全量复制 types/）
    ↓
提示词 C（services 全量覆盖：mv 备份 → cp -r 覆盖 → 三重验证）+ D（测试覆盖）并行
    ↓
─────────── 第一阶段完成：services 层零 any 零 .js ───────────
    ↓
提示词 H1（common/utils/）→ 提示词 H2 + H3 并行（store + router，基础设施层）
    ↓
─────────── 基础设施层完成：类型能一路从 service 传到 view ───────────
    ↓
提示词 F（知识库条目） → 提示词 G（/health 配置层健检，**必须**跑）
    ↓
─────────── 第一阶段（含基础设施层）完成 ───────────
    ↓
【可选，仅在版本稳定、不打算大改业务时】
提示词 I（全量 .js → .ts + 全局零 any，第二阶段）
    ↓
─────────── 第二阶段完成：端到端类型强保护系统 ───────────
```

**两个阶段的 ROI 判断**：

- **第一阶段（A → B → C/D → H → F → G）是所有子应用都该达到的基线**。做完后 services/ 零 any 零 .js、基础设施层零 .js、类型能从 API 一路传到 store 和路由
- **第二阶段（I）是可选的"最后一公里"**。views / filters / validate / directive / mixins / lang 这一层的改造涉及 .vue 的 `<script>` 段和大量存量 any 清理，**仅在当前版本已稳定、近期不打算大改业务功能时做**
- 提示词 E（hook）已全局生效，无需逐子应用执行

### Skill 编排

```
efc-upgrade    → 原子 skill，处理 Vite/TS/依赖升级
efc-backend-connect → 原子 skill，提供后端环境信息
efc-api-types  → 原子 skill，类型生成命令 + 标注模式
efc-harness    → 编排 skill，诊断 + 生成提示词，引用上述原子 skill
```

这种"原子 skill + 编排 skill"的模式，对应了 Harness 理论中 Skills 的渐进式披露：原子 skill 在被引用时才加载，不污染主上下文。

---

## 七、反思

### Harness 不是一次性工程

改造完成后，最容易犯的错误是认为"harness 搞完了"。实际上：

- 模型升级后，部分 Harness 组件可能需要移除（如 Opus 4.6 让 Sprint 分解变得多余）
- 新的禁止事项出现时，需要评估是加 Guide 还是加 Sensor
- 类型文件需要随后端 API 变化重新生成

### 人机协作的节奏

整个改造过程不是 agent 单独完成的，而是人机交替推进：

- **人的角色**：决定范围、审核提示词、选择执行顺序、处理边界情况（如 setTimeout 规则的取舍）
- **agent 的角色**：诊断现状、生成代码、执行批量迁移、跑测试
- **多 agent 并行**：不同子目录的迁移和测试由独立 agent 并行执行

这与理论报告中描述的"双 Agent 方案"不同——我们用的是"一个人 + 多个并行 agent"的模式，人充当 Planner 和 Evaluator，agent 充当 Generator。

### Guides 和 Sensors 的互补

一个有趣的发现：当我们试图用提示词让 agent "把类型改成 any"来测试 PostToolUse hook 时，agent 读到 CLAUDE.md 的禁止规则后拒绝执行。

这意味着 **Guides 和 Sensors 形成了两层防护**：
- Guides（CLAUDE.md）在 agent 动手之前就拦截了违规意图
- Sensors（ESLint + tsc）在 agent 动手之后检测违规结果

两层都需要，因为 Guides 可以被忽略（特别是指令遵循能力弱的模型），而 Sensors 不会说谎。

---

## 参考

- [Harness 在前端项目中的增强应用](/Users/sqlnice/Downloads/knowledge-base/outputs/harness-在前端项目中的增强应用-2026-04-08.md) — 本次改造的理论基础
- [EFC 项目 .claude/CLAUDE.md](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/CLAUDE.md) — 项目级 AI 编程指南
- [efc-harness skill](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/skills/efc-harness/SKILL.md) — 第十四阶段精简为 71 行维护诊断工具，只保留诊断表 + 共享层协议 + drift 工具 + 版本约束索引
- [dependency-constraints.md](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/skills/efc-harness/references/dependency-constraints.md) — 唯一保留的 reference 文件，版本锁定表 + pnpm overrides + 兼容性边界
- [check-harness-drift.sh](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/scripts/check-harness-drift.sh) — 共享层差异快照工具，第十四阶段 SHARED_PATHS 扩展到 11 个路径与协议完全对齐
- [.claude/CLAUDE.md 共享层同步协议](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/CLAUDE.md) — 第十四阶段精化为 8 类共享层路径 + 三选项询问模型
- [.claude/settings.json](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/settings.json) — 第十五阶段新增 PreToolUse hook（guard-generated-types + guard-infra-config）+ PostToolUse hook（tsc + eslint + 共享层 WARNING）
- [guard-generated-types.sh](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/scripts/guard-generated-types.sh) — 第十五阶段新增，拦截对 *.generated.d.ts 的直接编辑
- [guard-infra-config.sh](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/scripts/guard-infra-config.sh) — 第十五阶段新增，拦截对基建配置文件的单独编辑
- [docs/harness-gap-analysis.md](/Users/sqlnice/Downloads/Bocloud/EFC/docs/harness-gap-analysis.md) — 第十六阶段新增，基于六大配置面理论的系统性差距分析
- [ai-project-health-checks-2026-04-16.md](/Users/sqlnice/Downloads/knowledge-base/outputs/ai-project-health-checks-2026-04-16.md) — 第十八阶段参考，三层健康检查架构理论
- [.claude/rules/](/Users/sqlnice/Downloads/Bocloud/EFC/.claude/rules/) — paths-scoped rules（api-rules / store-rules 等）
- ~~cmp-web-index.md~~ — 第十二阶段新增，第十四阶段删除（内容拆入 references/ 后随改造产物一起清理）
- ~~efc-upgrade skill~~ — 第十四阶段合并进 efc-harness，目录删除
- ~~troubleshooting.md / conventions.md / execution-steps.md / vite-migration.md~~ — 第十四阶段删除（改造阶段产物，已无使用场景）

---

**作者**：人 + Claude Opus 4.6
**工具**：Claude Code（VSCode Extension）
**耗时**：约 7 个工作日（2026-04-08 ~ 2026-04-16。4/12 第十四阶段收官；4/13 第十五阶段三层防护模型；4/14 第十六阶段基建统一 + Vite 可用性 + 全 9 子应用覆盖；4/16 第十七阶段 Sass 工具链升级 + 第十八阶段代码格式化统一）
