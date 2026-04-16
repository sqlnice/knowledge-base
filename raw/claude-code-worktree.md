# Claude Code 必学技巧：worktree！

**来源：** https://www.xiaohongshu.com/explore/69d63b5a000000002003a0d7  
**抓取日期：** 2026-04-13  
**作者：** Vastt.AI  
**互动数据：** 285 赞 · 611 收藏 · 11 评论 · 93 转发  
**标签：** #vibecoding大赏 #AI人工智能 #开发者选项 #vibecoding #AI工具  
**配图：** 见 `xhs-worktree-01.jpg` 至 `xhs-worktree-23.jpg`

---

> 全文4283字 | 阅读需9分钟

先问大家一个问题：你现在每天在 Claude Code 上花的时间里，有百分之几是真的在干活，有百分之几是在"等它说话"？

刚开始用 Claude Code 必学的技巧，效率直接翻几倍，而且十分简单。

看完这篇文章你就学会了这样的操作的：同时开 4 到 8 个 Claude 在干活。前端一个、后端一个、测试一个、文档一个、review 一个、探索性改动一个。他们在几个窗口之间来回切，手没停过，Claude 也没停过。那 40% 的等待时间，被他们变成了"同时推进的 40% 进度"。

这事的门槛不是什么玄学，就是一个叫 **git worktree** 的功能。基础用法一篇文章能讲完。但光会基础，你顶多开 2 个 Claude 就乱套了。今天这篇讲的是让 worktree 真正跑起来的那些高级招——脚本自动化、per-worktree 配置、合并策略、hook 拦截、任务拆分法。看完你能从"2 个不互相打架"升级到"6 个有条不紊"。

看完这篇文章之后立马做两件事：

1. 把那个 `wt` 函数（可直接复制）抄进你的 shell 配置里，跑一次试试手感
2. 选一个你熟悉的项目，给它写一个 `.claude/settings.json`，把 hook 和权限配上

这两件事加起来 30 分钟。直接从单核开发换到"多核开发模式"，直接提升 3-4 倍开发效率，怎么都值。

---

## 一、先把基础 30 秒讲完（熟的跳过）

**Git worktree** = 让同一个仓库同时拥有多个"平行分身"，每个分身挂一个独立分支，物理上是独立文件夹，可以各自跑 Claude、各自开 dev server、各自改代码。底层共享 git 对象，不占双倍硬盘。

三条命令：

```bash
# 造分身
git worktree add ../myapp-feat-login -b feature/login

# 列出分身
git worktree list

# 卸分身
git worktree remove ../myapp-feat-login
```

会了这三条，你就入门了。下面才是真正值钱的东西。

---

## 二、高级技巧 1：写一个 wt 脚本，把"开分身"变成一条命令

单纯的 `git worktree add` 只会给你一个干净的目录——没有 `.env`、没有 `node_modules`、没有数据库连接、没有 Claude 配置。每次手动复制这些文件，你会疯。

正确做法是写一个叫 `wt` 的 shell 函数（塞进 `~/.zshrc` 或 `~/.bashrc`），把建立分身的所有准备工作打包成一条命令：

```bash
wt() {
  local name=$1
  local branch=${2:-feature/$name}
  local base_dir=$(git rev-parse --show-toplevel)
  local target="${base_dir}-${name}"

  # 1. 创建 worktree
  git worktree add "$target" -b "$branch" || return 1

  # 2. 复制环境配置（这些文件 git 忽略，worktree 不会自动带）
  cp "$base_dir/.env" "$target/.env" 2>/dev/null
  cp "$base_dir/.env.local" "$target/.env.local" 2>/dev/null

  # 3. 复制 Claude 本地设置（如果你有 .claude/settings.local.json）
  mkdir -p "$target/.claude"
  cp "$base_dir/.claude/settings.local.json" "$target/.claude/" 2>/dev/null

  # 4. 分配一个不冲突的端口，写到 .env
  local port=$(find_free_port 3000)
  echo "PORT=$port" >> "$target/.env"

  # 5. 软链 node_modules（省去 npm install 的时间）
  ln -s "$base_dir/node_modules" "$target/node_modules" 2>/dev/null

  # 6. 直接 cd 过去
  cd "$target"

  echo "✓ Worktree $name 就绪，端口 $port"
}
```

> `find_free_port` 就是一个简单的循环：从 3000 开始试，直到找到一个没被占用的。

用起来：

```bash
wt login
# ↑ 一条命令完成：造分身 + 复制 env + 分配端口 + 链接依赖 + 跳转
```

这一步是有没有"分身流畅度"的分水岭。分身建立的摩擦成本只要超过 30 秒，人就会偷懒不用。降到 3 秒，你才会真的开 5 个、6 个。

---

## 三、高级技巧 2：每个分身有自己的 `.claude/settings.json`

Claude Code 支持项目级配置文件。worktree 是独立的文件夹，所以每个分身可以挂不同的 Claude 配置。这个能力大多数人没意识到。

**场景举例：**

- **重构分身**：禁止 Claude 擅自创建新文件，禁止改测试，只允许在指定文件内修改。配置里把权限收得很紧。
- **探索分身**：完全放开，允许 Claude 随意跑脚本、装包、改任何东西，甚至允许直接调 API 实验。
- **修 bug 分身**：只允许改 `src` 目录，必须跑测试才能收工。
- **文档分身**：只允许动 `.md` 和 `docs/`，代码文件只读。

你可以给每个分身配一套 `.claude/settings.json`，包括：

```json
{
  "permissions": {
    "allow": ["Read", "Bash(npm test:*)", "Edit(src/**)"],
    "deny": ["Edit(package.json)", "Bash(rm:*)", "Edit(tests/**)"]
  },
  "hooks": {
    "PreToolUse": [...]
  }
}
```

这样不同分身里的 Claude 性格不一样，做的事也受到不同约束。你不用再每次都 prompt "不要动 package.json 啊" 反复叨叨。

---

## 四、高级技巧 3：PreToolUse 钩子，锁住主仓库不让 Claude 碰

这是一个很多人踩过坑的点：Claude 偶尔会溜回主 worktree 去改文件。比如它追到某个 import 路径，一路追过去，结果追进了主仓库的路径。它不知道那里是"主仓库"，它只看到一个文件夹有它想要的文件。

解法是一个 `PreToolUse` hook，拦住任何对主目录的写操作：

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

Claude 碰到这个 hook 返回的 `exit 2`，会立刻收手。这个护栏比事后审查可靠得多——**事前黑名单 > 事后清理**，尤其是你开了 6 个 Claude 同时在跑的时候，你根本顾不过来实时审查每一个。

---

## 五、高级技巧 4：永远保留一个"集成主分身"

开 4 个分身各自干活，然后呢？怎么合并？

有个看起来很自然、其实是坑的做法：在分身 A 里把 B、C、D 的分支都 merge 过来。几次下来你就会陷入"三角合并"地狱——A 以为自己是整合点，B 也以为自己是，结果冲突在不同分身里被解决了两遍，最后推到 main 的时候全乱套。

**正确做法**：单独开一个叫 `integration` 的分身（或就用你的主目录），所有 feature 分身只往这个方向合并，从来不互相合并。

```
main-repo/          ← 主仓库，只读，锁住
├── integration/    ← 集成分身，所有 feature 最终往这合并
├── feat-login/     ← feature 分身 1
├── feat-payment/   ← feature 分身 2
└── feat-bugfix/    ← bugfix 分身
```

**好处：**

1. 集成冲突只在一个地方解决
2. 你的"谁合进来过、谁没有"状态只有一份
3. 集成分身是你的"staging 区"，可以在这里跑完整测试，验证通过再推到远端
4. 如果发现某个 feature 搞砸了，直接 `git reset` 集成分身，其他分身不受影响

**铁律：feature 分身之间不互相 merge，只往 integration 合。**

---

## 六、高级技巧 5：真正有用的任务拆分法

开多个 Claude 不是越多越好。瓶颈不是硬件，是你的脑子能同时跟住几条线。大多数人的上限是 3-5 个。超过这个数你只是在"装作自己在并行"，实际上每个分身的质量都在下降。

真正让并行变得值钱的，是任务拆分的手艺。好的拆分让几个分身之间毫无依赖，互不等待。烂的拆分让你所有分身卡在 A 分身等结果的死循环里。

**几种实战拆分模式：**

### 模式 A：按技术层拆

- 分身 1：后端 API（`api/`）
- 分身 2：前端 UI（`web/`）
- 分身 3：测试（`tests/`）
- 分身 4：文档（`docs/`）

适用：做一个新功能，前后端接口约定好，各自往两头推。

### 模式 B：规划 + 执行拆

- 分身 1（plan mode，Opus）：读需求文档，产出详细 `plan.md`
- 分身 2（plan mode，Opus）：读现有架构，产出影响面分析
- 分身 3（write mode，Sonnet）：等上面两个产出完，按 `plan.md` 执行
- 分身 4（独立 context，Opus）：等 3 完成，对 diff 做 review

适用：需要认真想清楚再动手的大改动。Opus 用来想，Sonnet 用来敲。

### 模式 C：探索 + 彻底拆

- 分身 1：老老实实按保守方案改
- 分身 2：试一个激进的方案（比如换个库、换个架构）

两个分身最后你选一个合进 integration。这是把"选型"这种本来要线性的事给并行化了。

### 模式 D：并行 review

主分身改完一个大功能，同时起三个 review 分身（独立干净 context），分别从安全、性能、可维护性三个角度挑毛病。三个 review 结果汇总，你一眼看完，不用等 Claude 自己逐点 review 完再看下一个。

---

## 七、高级技巧 6：端口冲突的三种解法，挑一种

你的 web 项目在每个分身启动 dev server，会抢同一个 3000 端口。有三种解决方案：

### 方案 1：启动时自动选端口（最省心）

在 `CLAUDE.md` 里写死一条：

```
# 启动 dev server 前，必须先找一个 3000-3100 之间的空闲端口，
# 把 PORT 环境变量设好再启动。不要假设 3000 可用。
```

让 Claude 自己查。适合简单项目。

### 方案 2：docker-compose 端口覆盖

主 `docker-compose.yml` 里不写死端口，用环境变量：

```yaml
services:
  web:
    ports:
      - "${WEB_PORT:-3000}:3000"
```

每个分身的 `.env` 里写自己的 `WEB_PORT`，互不冲突。适合多服务项目。

### 方案 3：loopback IP 隔离

给每个分身绑一个不同的本地 IP（macOS/Linux 都支持多个 `127.x.x.x` 地址），所有服务都在那个 IP 上起。这个做法在多服务 + 多数据库的大项目里最干净，但前期搭起来费劲。适合真的有 6-8 个分身的人。

---

## 八、高级技巧 7：什么时候该用 worktree，什么时候不该用

最后这条比前面全部都重要，因为用错了工具会让你更慢而不是更快。

### 什么时候你应该关掉 worktree，回到单分身：

- 任务之间有强依赖：B 要等 A 的 API 定好才能动，这种并行没意义，只会让 B 空等
- 你对项目还不熟：连哪个文件干嘛都没搞清，并行只会让你 4 倍迷茫
- 改动会动同一堆文件：分身 A 改 `auth.ts`，分身 B 也要改 `auth.ts`。你不是在并行，你是在制造 merge 冲突

### 什么时候 worktree 的收益最大：

- 4 个以上互不相干的小任务堆在一起
- 一个大任务能被清晰切成"架构 + 后端 + 前端 + 测试"四层
- 你想并行比较两个方案（探索 + 彻底）
- 需要并行 review（主改动 + 3 个独立 review）

**判断标准非常朴素**："这两件事能不能一个人在脑子里轮流干"？能的话就并行；必须坐下来连着想的，别拆。

---

## 九、一个普通人能直接抄的 6 分身配置

最后给你一个"性价比最高"的布局，适合大多数 web 项目：

```
myapp/                ← 主仓库，只读，hook 锁死
myapp-integration/    ← 集成分身，所有东西往这合
myapp-feature/        ← 当前正在做的功能
myapp-bugfix/         ← 当前正在修的 bug
myapp-explore/        ← 乱改的实验田，不怕搞砸
myapp-review/         ← 专门给 review 用的干净 context
```

**日常节奏：**

1. 新任务进来，判断是 feature / bug / explore，选对应分身
2. Claude 写完，push 到该分身的分支
3. 切到 integration 分身，merge 进来，跑完整测试
4. 切到 review 分身，让一个干净 context 的 Claude review 这次的 diff
5. review 过了，从 integration 推到 main

这个循环跑熟了，你会真的感受到"产出是单线的 3-4 倍"。不是 10 倍，10 倍是吹牛。3-4 倍是真实可达的，这已经很恐怖。

---

*祝君 vibe coding 快乐！*
