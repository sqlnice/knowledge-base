# Claude Code Worktree 并行开发

Git worktree 是 Claude Code 多实例并行开发的基础技术，允许同一仓库同时运行多个独立分支（"分身"），各自拥有独立的文件系统目录、dev server、Claude 配置和权限设置。配合自动化脚本、per-worktree 配置和 hook 拦截，可将开发效率提升 3-4 倍。

**来源：** Vastt.AI - *Claude Code 必学技巧：worktree！* (小红书, 2026-04-13)

---

## 核心概念

**Git worktree** = 同一仓库的多个并行工作区，每个挂载独立分支，物理上是独立文件夹，底层共享 git 对象（不占双倍硬盘）。

每个 worktree 可以：
- 运行独立的 Claude Code 实例（独立上下文，互不干扰）
- 拥有独立的 `.claude/settings.json`（不同权限 / hooks）
- 启动独立的 dev server（不同端口）
- 被 PreToolUse hook 单独保护或限制

---

## wt 脚本：一条命令建立分身

原生 `git worktree add` 只给一个空目录——没有 `.env`、没有 `node_modules`、没有 Claude 配置。实用做法是封装一个 `wt` shell 函数（加入 `~/.zshrc`），一条命令完成：建分身 + 复制 env + 分配端口 + 链接依赖 + 跳转。

```bash
wt() {
  local name=$1
  local branch=${2:-feature/$name}
  local base_dir=$(git rev-parse --show-toplevel)
  local target="${base_dir}-${name}"

  git worktree add "$target" -b "$branch" || return 1
  cp "$base_dir/.env" "$target/.env" 2>/dev/null
  cp "$base_dir/.env.local" "$target/.env.local" 2>/dev/null
  mkdir -p "$target/.claude"
  cp "$base_dir/.claude/settings.local.json" "$target/.claude/" 2>/dev/null
  local port=$(find_free_port 3000)
  echo "PORT=$port" >> "$target/.env"
  ln -s "$base_dir/node_modules" "$target/node_modules" 2>/dev/null
  cd "$target"
  echo "✓ Worktree $name 就绪，端口 $port"
}
```

用法：`wt login` — 一条命令完成全部准备，跳转至新分身目录。

**关键洞察：** 建分身的摩擦成本必须降到 3 秒以内，否则人会偷懒不用——降到 3 秒，才会真的开 5 个、6 个。

---

## Per-worktree 配置：不同分身，不同性格

每个 worktree 是独立文件夹，可以拥有独立的 `.claude/settings.json`，给不同分身配置不同权限和 hooks：

| 分身类型 | 权限策略 |
|---------|---------|
| **重构分身** | 禁止创建新文件，禁止改测试，只允许在指定文件内修改 |
| **探索分身** | 完全放开，允许跑脚本、装包、改任何东西、调 API 实验 |
| **修 bug 分身** | 只允许改 `src/`，必须跑测试才能收工 |
| **文档分身** | 只允许动 `.md` 和 `docs/`，代码文件只读 |

```json
{
  "permissions": {
    "allow": ["Read", "Bash(npm test:*)", "Edit(src/**)"],
    "deny": ["Edit(package.json)", "Bash(rm:*)", "Edit(tests/**)"]
  },
  "hooks": { "PreToolUse": [...] }
}
```

**效果：** 不需要在 prompt 里反复叮嘱"不要动 package.json"——约束由配置文件强制执行。

---

## PreToolUse Hook：锁住主仓库

Claude 有时会追 import 路径追进主仓库并修改文件（它不知道那里是"主仓库"，只看到一个它想要的文件夹）。用 PreToolUse hook 拦截所有对主目录的写操作：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "sh -c 'case \"$CLAUDE_TOOL_INPUT_FILE_PATH\" in /path/to/main-repo/*) echo \"拒绝：禁止修改主仓库\"; exit 2;; esac'"
      }]
    }]
  }
}
```

Claude 收到 `exit 2` 会立刻收手。**原则：事前黑名单 > 事后清理** — 多个 Claude 并行时，根本顾不过来逐一实时审查。

---

## 集成分身：单向合并模型

多个 feature 分身不互相 merge，只往一个专用 `integration` 分身合并：

```
main-repo/          ← 主仓库，只读，hook 锁死
├── integration/    ← 集成分身，所有 feature 往这合
├── feat-login/
├── feat-payment/
└── feat-bugfix/
```

**优点：**
1. 合并冲突只在一处解决，不会被解决两遍
2. 状态清晰——谁合进来了、谁没有，只有一份记录
3. 集成分身是 staging 区，可跑完整测试后再推远端
4. 某个 feature 搞砸时，直接 `git reset` 集成分身，其他分身不受影响

**铁律：feature 分身之间不互相 merge，只往 integration 合。**

---

## 任务拆分四种模式

| 模式 | 适用场景 | 分工方式 |
|------|---------|---------|
| **A. 按技术层拆** | 新功能，前后端接口已约定 | 后端 / 前端 / 测试 / 文档各一个分身 |
| **B. 规划 + 执行拆** | 需要认真规划的大改动 | Opus 出 plan.md → Sonnet 执行 → Opus review |
| **C. 探索 + 彻底拆** | 选型决策 | 保守方案分身 vs 激进方案分身，最终选一个合入 |
| **D. 并行 review** | 大功能完成后 | 安全 / 性能 / 可维护性三个独立 review 分身同时跑 |

**上限：** 大多数人能有效管理 3-5 个分身，超过这个数每个分身的质量开始下降。

---

## 端口冲突三种解法

| 方案 | 做法 | 适用场景 |
|------|------|---------|
| **自动选端口** | CLAUDE.md 写指令，让 Claude 查 3000-3100 的空闲端口 | 简单项目 |
| **docker-compose 覆盖** | 端口用 `${WEB_PORT:-3000}` 环境变量，每个分身的 `.env` 写不同值 | 多服务项目 |
| **loopback IP 隔离** | 每个分身绑不同的 `127.x.x.x` 地址，所有服务在该 IP 上起 | 6-8 个分身的大项目 |

---

## 何时不用 worktree

**不适合并行的场景：**
- **强依赖任务**：B 要等 A 的 API 定好才能动，并行无意义，只会让 B 空等
- **不熟悉项目**：连哪个文件干什么都没搞清，并行只会让你 4 倍迷茫
- **改动同一批文件**：两个分身都要改 `auth.ts`，制造 merge 冲突而非加速
- **工作时间只剩 2 小时**：分身切换本身有开销，短时工作单线更快
- **任务需要深度思考**：分 4 个脑力只会让每一个都浅薄

**适合并行的场景：**
- 4 个以上互不相干的小任务堆在一起
- 大任务能被清晰切成"架构 + 后端 + 前端 + 测试"四层
- 想并行比较两个方案（探索 + 彻底模式）
- 需要并行 review（主改动 + 3 个独立视角）

**判断标准：** "这两件事能不能一个人在脑子里轮流干"？能的话就并行；必须坐下来连着想的，别拆。

---

## 参考配置：6 分身布局

性价比最高的标准布局，适合大多数 web 项目：

```
myapp/                ← 主仓库，只读，hook 锁死
myapp-integration/    ← 集成分身，所有 feature 往这合
myapp-feature/        ← 当前正在做的功能
myapp-bugfix/         ← 当前正在修的 bug
myapp-explore/        ← 实验田，不怕搞砸
myapp-review/         ← 专门 review 用，干净 context
```

**日常节奏：**
1. 新任务进来，判断是 feature / bug / explore，选对应分身
2. Claude 写完，push 到该分身的分支
3. 切到 integration 分身，merge 进来，跑完整测试
4. 切到 review 分身，让干净 context 的 Claude 做独立 review
5. review 过了，从 integration 推到 main

跑熟这个循环，产出约为单线的 3-4 倍（非 10 倍——10 倍是吹牛，3-4 倍是可达的真实数字）。

---

## 多 Agent 并行的桌面工具链（李是希方案）

并行开发的瓶颈不只在 git 层——多需求/多项目同时开发、多个 AI 工具并用之后，传统"三块屏幕跑 IDE/浏览器/命令行/IM"的桌面配置开始捉襟见肘。腾讯云开发者李是希的 macOS 工具链：

| 工具 | 性质 | 在多 Agent 工作流中的角色 |
|------|------|--------------------------|
| AeroSpace | 开源 | 窗口自动分屏、工作区管理、应用自动归位（最推荐之一） |
| Raycast | 闭源免费 | 应用快捷键启动、剪贴板历史（最推荐之一） |
| Ghostty | 开源 | 终端客户端（多位 AI 技术大咖推荐） |
| tmux | 开源 | 远程终端复用、会话持久化、断线恢复——远程机器上的长跑 Agent 靠它存活 |
| Yazi / lazygit / btop / fzf | 开源 | TUI 文件浏览 / git 操作 / 资源监控 / 模糊搜索，命令行高频工作的配套 |
| **Cockpit** | 自研 | **跨机器任务状态仪表盘**：Agent 任务分布在 Windows 远程机/Linux 远程机/本地/虚拟机时，Hooks 驱动生命周期自动同步，即时发现"等待审核"、"异常报错"导致的 Agent 长时间闲置 |

Cockpit 值得单独注意：它补的是 [[observability]] 的人侧空档——trace/评测观测的是 Agent 做得对不对，Cockpit 观测的是 **Agent 是不是卡住没人管**（并行规模上去之后，闲置比出错更常见也更隐蔽）。局限：偶现不稳定，且暂只支持 Claude Code。

---

## 关联主题

- [[agent-first-engineering]] — 并行开发是智能体优先工程的具体落地；worktree 脚本就是"让 repo 对 Agent 可读"的工具化
- [[harness-engineering]] — Per-worktree `.claude/settings.json` 和 PreToolUse hook 是 Harness 六大配置面（Hooks、Sub-agents）的具体实例
- [[context-engineering]] — 每个分身拥有独立、干净的上下文，是上下文工程"隔离"原则的物理实现
- [[multi-agent-patterns]] — Worktree 并行对应 Agent Teams 模式的人工编排版；规划 + 执行拆分对应 Orchestrator-Subagent 模式
- [[codex-team-practices]] — Codex 团队的任务规格文件与本文"规划 + 执行拆"模式（Opus 出 plan → Sonnet 执行）高度对应
- [[agent-evaluation]] — 并行 review 分身（安全/性能/可维护性各一）是 Multi-turn 评估思路在开发工作流中的直接应用
