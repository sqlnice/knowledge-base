# Model Context Protocol（MCP）

MCP 是 Anthropic 提出的开放协议，用于标准化 AI 模型与外部工具、数据源之间的连接方式。其核心思想是：与其为每个工具单独集成，不如提供一套统一的"工具插槽"——任何符合 MCP 规范的 Server 都可以即插即用地接入支持 MCP 的 Agent。

**来源（间接引用）：**
- Anthropic - *Building Effective AI Agents* (2024-12-19) — 推荐通过 MCP 集成第三方工具生态
- Anthropic - *Writing Effective Tools for Agents* (2025-09-11) — MCP Server 的构建与接入实践
- HumanLayer - *Skill Issue: Harness Engineering for Coding Agents* (2026-03-12) — MCP 作为 Harness 配置面

---

## 核心概念

### MCP Server
实现 MCP 协议的服务进程，向 Agent 暴露一组工具（tools）。可以是本地进程（stdio 通信）或远程服务（HTTP/SSE）。

**接入方式（Claude Code）：**
```bash
claude mcp add <name> <command>
# 示例：添加本地文件系统工具
claude mcp add filesystem npx @modelcontextprotocol/server-filesystem ~/project
```

### 工具注册
MCP Server 启动时向 Agent 声明其提供的工具列表，包括：
- 工具名称和描述（注入 Agent 系统提示，直接影响调用行为）
- 参数 schema（JSON Schema 格式）
- 返回值结构

### 与直接 API 调用的区别

| 维度 | 直接 API 调用 | MCP |
|------|-------------|-----|
| 集成方式 | 每个工具单独实现 | 统一协议，即插即用 |
| 工具发现 | 硬编码 | 运行时动态声明 |
| 跨客户端复用 | 需要重写 | 同一 Server 可接入多个 Agent |
| 适用场景 | 单一紧密集成 | 工具生态、多 Agent 共享 |

---

## 设计注意事项

### 工具数量与"愚蠢区"
工具描述会注入系统提示消耗上下文。当 Agent 可访问数十个 MCP Server、数百个工具时，相关工具被淹没在噪音中，模型进入"愚蠢区"（dumb zone），决策质量下降。

**缓解策略：**
- 精简工具集：优先使用 CLI 替代 MCP（CLI 在训练数据中覆盖更好）
- 自定义工具描述：用 6 个示例用法替代完整工具文档，节省数千 token
- 按需加载：通过 [[harness-engineering]] 中的 Skills 机制实现渐进式披露

### 命名空间
多个 MCP Server 共存时，按服务前缀或资源后缀命名避免歧义：
```
asana_projects_search  vs  jira_projects_search
```
命名方式对评估性能有非平凡影响，应根据实际评估结果选择。

---

## 生态位置

MCP 处于 Harness 的工具层：

```
用户 Harness
  └── CLAUDE.md / Skills / Hooks
        └── MCP Servers（工具扩展层）
              └── Model
```

MCP Server 的质量直接决定 Agent 可调用能力的上限；工具描述的质量决定 Agent 实际调用的准确性。二者都是 Harness 工程的核心优化对象。

---

## MCP 作为凭证代理边界（来自 Claude Managed Agents）

[[claude-managed-agents]] 展示了 MCP 在生产环境中的一个重要安全模式：**凭证代理（Credential Proxy）**。

```
┌─────────────────────────────────────────┐
│          Managed Agent 安全边界          │
│                                         │
│  AI（大脑）                             │
│     │  发出工具调用请求                  │
│     ▼                                   │
│  MCP 代理层                             │
│     │  从安全保险箱取凭证               │
│     ▼                                   │
│  外部服务（Slack、Jira、Git…）          │
│                                         │
│  ⚠️ AI 全程不经手凭证                   │
└─────────────────────────────────────────┘
```

**具体实现：**
- Git 仓库：系统初始化时把代码克隆好，Token 本身对 AI 不可见
- Slack/Jira 等 SaaS：通过 MCP 协议接入，请求经代理层，代理层从保险箱取凭证调服务
- 沙盒（执行环境）与凭证存储**物理隔离**

这一模式说明 MCP 不仅是工具发现和调用协议，也是在**生产级 Agent 系统中划定安全边界**的关键机制。

---

## 关联主题

- [[tool-design]] — MCP Server 中的工具设计原则：命名空间、响应格式、描述工程
- [[harness-engineering]] — MCP 是 Harness 六大配置面之一；工具过多导致"愚蠢区"
- [[agent-architecture]] — MCP 是 Agent 系统集成第三方工具生态的推荐方式
- [[claude-managed-agents]] — MCP 凭证代理边界的产品级实现；安全隔离架构
- [[context-engineering]] — MCP 工具定义是上下文成本的最大隐形来源；"愚蠢区"问题的底层机制
