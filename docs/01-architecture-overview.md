# #01 Agent Harness 架构全景图

> 从宏观视角理解 OpenHarness：什么是 Agent Harness，为什么需要它，以及 10 大子系统如何协作。
> 所有内容基于 OpenHarness v0.1.1 源码校准。

---

## 1. 一个关键问题：为什么纯 LLM 不够？

你用过 Claude Code——在终端里输入指令，它就能读文件、写代码、跑测试。但你有没有想过：

**LLM 本身只是一个文本生成器。** 你给它一段文字，它返回一段文字。它不能读文件、不能执行命令、不能搜索代码。

要让 LLM 变成真正的"助手"，你需要一层**基础设施**包裹住它，赋予它：

| 能力 | 类比 | OpenHarness 实现 |
|------|------|-----------------|
| **手** — 执行操作 | 给大脑装上双手 | 工具系统（43+ Tools） |
| **眼** — 观察环境 | 让大脑看到代码库 | 文件读取、搜索工具 |
| **记忆** — 记住过去 | 给大脑装上海马体 | 记忆系统（MEMORY.md） |
| **知识** — 领域专长 | 给大脑装上教科书 | 技能系统（Skills） |
| **规矩** — 安全边界 | 给大脑装上刹车 | 权限系统（Permissions） |
| **协调** — 多人协作 | 给大脑装上通讯器 | 多 Agent 协调（Coordinator） |

这就是 **Agent Harness（智能体驾驭层）** 的全部含义。

```
┌─────────────────────────────────────────────────────┐
│                    Agent Harness                     │
│                                                     │
│  ┌─────────┐  ┌─────────┐  ┌──────────┐           │
│  │ 工具系统 │  │ 上下文  │  │  记忆系统 │           │
│  │ (Tools) │  │(Context)│  │ (Memory) │           │
│  └────┬────┘  └────┬────┘  └─────┬────┘           │
│       │            │              │                 │
│  ┌────┴────────────┴──────────────┴────┐           │
│  │                                     │           │
│  │          Agent Loop (循环)          │           │
│  │                                     │           │
│  │   ① 调用 LLM → 获取响应            │           │
│  │   ② 解析工具调用                    │           │
│  │   ③ 权限检查 → 执行工具             │           │
│  │   ④ 结果回传 → 回到 ①              │           │
│  │                                     │           │
│  └─────────────┬───────────────────────┘           │
│                │                                    │
│  ┌─────────────┴───────────────────────────┐       │
│  │              LLM (大语言模型)            │       │
│  │         Claude / GPT / Kimi / ...       │       │
│  └─────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────┘
```

**核心公式：Agent = LLM（大脑）+ Harness（手、眼、记忆、规矩）**

模型决定**做什么**，Harness 决定**怎么做**——安全地、高效地、可观测地。

---

## 2. OpenHarness 项目概况

OpenHarness 是这个 Agent Harness 模式的**开源 Python 实现**，由香港大学数据科学实验室（HKUDS）开发。

### 2.1 核心数据

| 指标 | 数值 |
|------|------|
| 代码行数 | ~11,733 行 |
| 文件数 | ~163 个 |
| 语言 | Python 3.11+ |
| 子系统 | 28 个目录（核心 10+） |
| 内置工具 | 43+ 个 |
| 测试 | 114 个单元 + 6 个 E2E |
| 协议 | MIT 开源 |

### 2.2 技术栈

关键依赖（来自 `pyproject.toml`）：

| 依赖 | 版本 | 用途 |
|------|------|------|
| `anthropic` | >=0.40.0 | LLM API 调用（也支持 OpenAI 兼容格式） |
| `pydantic` | >=2.0.0 | 数据校验和序列化（输入/输出模型） |
| `httpx` | >=0.27.0 | 异步 HTTP 客户端 |
| `typer` | >=0.12.0 | CLI 框架 |
| `rich` | >=13.0.0 | 终端富文本输出 |
| `textual` | >=0.80.0 | TUI 框架（终端界面） |
| `mcp` | >=1.0.0 | Model Context Protocol 客户端 |
| `websockets` | >=12.0 | WebSocket 通信（TUI 前后端） |
| `watchfiles` | >=0.20.0 | 文件监听（Hook 热重载） |

---

## 3. 10 大核心子系统架构图

```
openharness/
│
├── engine/            🧠 Agent Loop — 核心循环引擎
│   ├── query.py           → run_query(): 循环的真正实现
│   ├── query_engine.py    → QueryEngine: 封装循环 + 状态管理
│   ├── messages.py        → 消息模型: TextBlock, ToolUseBlock, ToolResultBlock
│   ├── stream_events.py   → 流式事件: AssistantTextDelta, ToolExecutionStarted, ...
│   └── cost_tracker.py    → Token 计费追踪
│
├── tools/             🔧 工具系统 — 43+ 工具的统一抽象
│   ├── base.py            → BaseTool, ToolRegistry, ToolResult
│   ├── bash_tool.py       → Shell 命令执行
│   ├── file_read_tool.py  → 文件读取
│   ├── file_edit_tool.py  → 文件编辑
│   ├── file_write_tool.py → 文件写入
│   ├── glob_tool.py       → 文件搜索
│   ├── grep_tool.py       → 内容搜索
│   ├── agent_tool.py      → 子 Agent 生成
│   ├── skill_tool.py      → 技能加载
│   ├── web_search_tool.py → 网络搜索
│   ├── mcp_tool.py        → MCP 工具调用
│   └── ... (共 40+ 工具文件)
│
├── prompts/           📝 上下文工程 — 系统提示的分层组装
│   ├── context.py         → build_runtime_system_prompt(): 8 层组装
│   ├── system_prompt.py   → 基础系统提示
│   ├── claudemd.py        → CLAUDE.md 文件发现
│   └── environment.py     → 环境检测
│
├── skills/            📚 技能系统 — 按需加载的领域知识
│   ├── loader.py          → 技能发现和加载（bundled + user + plugin）
│   ├── types.py           → SkillDefinition 数据模型
│   └── bundled/           → 内置技能（commit, review, debug 等）
│
├── memory/            🧠 记忆系统 — 跨会话持久化知识
│   ├── memdir.py          → MEMORY.md 索引和文件管理
│   ├── manager.py         → add_memory_entry(): 写入记忆
│   └── search.py          → find_relevant_memories(): 搜索记忆
│
├── permissions/       🛡️ 权限系统 — 安全管控
│   ├── modes.py           → PermissionMode 枚举: DEFAULT, PLAN, FULL_AUTO
│   └── checker.py         → PermissionChecker.evaluate(): 8 步检查
│
├── hooks/             ⚡ Hook 系统 — 生命周期事件
│   ├── events.py          → HookEvent: PRE_TOOL_USE, POST_TOOL_USE, SESSION_START/END
│   ├── executor.py        → HookExecutor: 执行匹配的 Hook 链
│   ├── schemas.py         → Hook 定义 Schema（Command/Prompt/Agent/HTTP）
│   └── loader.py          → Hook 注册表加载
│
├── plugins/           🔌 插件系统 — 扩展机制
│   ├── loader.py          → 插件发现（用户级 + 项目级）
│   ├── schemas.py         → PluginManifest: plugin.json 的数据模型
│   └── installer.py       → 安装/卸装
│
├── mcp/               🌐 MCP 协议 — 外部工具集成
│   ├── client.py          → McpClientManager: 连接、发现、调用
│   ├── config.py          → MCP 服务器配置加载
│   └── types.py           → 传输层配置类型（stdio/HTTP/WebSocket）
│
├── coordinator/       🤝 多 Agent — 团队协调
│   └── registry.py        → TeamRegistry: 团队创建、消息传递
│
├── tasks/             📋 任务管理 — 后台任务
│   └── manager.py         → BackgroundTaskManager: 异步任务生命周期
│
├── bridge/            🌉 会话桥接 — 隔离执行
│   ├── manager.py         → BridgeSessionManager: 子进程会话管理
│   └── session_runner.py  → spawn_session(): 创建隔离进程
│
├── commands/          💬 命令系统 — 斜杠命令
│   └── registry.py        → CommandRegistry: /help, /commit, /plan 等
│
├── config/            ⚙️ 配置系统 — 多层设置
│   ├── settings.py        → Settings 模型 + ProviderProfile
│   └── paths.py           → 路径解析
│
├── ui/                🖥️ 用户界面 — TUI + Headless
│   ├── app.py             → run_repl() / run_print_mode(): 入口
│   ├── runtime.py         → build_runtime(): 组装所有组件
│   ├── backend_host.py    → WebSocket 后端
│   └── react_launcher.py  → React TUI 启动
│
├── auth/              🔑 认证系统 — 多 Provider 支持
│   ├── manager.py         → AuthManager: 认证状态管理
│   ├── flows.py           → ApiKeyFlow / DeviceCodeFlow
│   └── storage.py         → 凭证存储
│
└── api/               📡 API 客户端 — LLM 调用层
    ├── client.py          → AnthropicApiClient (流式)
    ├── openai_client.py   → OpenAI 兼容客户端
    ├── copilot_client.py  → GitHub Copilot 客户端
    └── usage.py           → UsageSnapshot: Token 使用统计
```

---

## 4. 子系统依赖关系图

箭头表示"A 依赖 B"（A 导入 B 的模块）：

```
                          cli.py (命令行入口)
                             │
                             ▼
                        ui/app.py
                             │
                             ▼
                     ui/runtime.py ← 这是"组装车间"
                    ┌──────┼──────┬──────────┬──────────┐
                    ▼      ▼      ▼          ▼          ▼
               engine   tools   prompts   hooks      config
                  │      ▲                  ▲
                  │      │                  │
                  ├──────┘                  │
                  ├─────────────────────────┘
                  │
           ┌──────┼──────┐
           ▼      ▼      ▼
        bridge  mcp    coordinator
           │      │
           ▼      ▼
        tasks   plugins ←── skills
```

**关键依赖链路：**

1. **engine** → **tools**：循环中执行工具
2. **engine** → **permissions**：执行前检查权限
3. **engine** → **hooks**：执行前后触发 Hook
4. **tools** → **mcp**：MCP 工具调用外部服务
5. **tools** → **bridge**：Agent 工具生成子进程
6. **prompts** → **skills**：组装系统提示时列出技能
7. **prompts** → **memory**：注入相关记忆到上下文
8. **plugins** → **hooks/skills/mcp**：插件贡献所有三种扩展

---

## 5. 入口追踪：从 `oh` 命令到 Agent Loop

这是你输入 `oh` 后发生的事情，追踪完整的启动链路：

### 5.1 入口定义

**文件：** `pyproject.toml:43-44`
```toml
[project.scripts]
openharness = "openharness.cli:app"
oh = "openharness.cli:app"
```

当你在终端输入 `oh`，Python 的 entry point 机制调用 `openharness.cli:app`，这是一个 Typer 应用。

### 5.2 CLI 解析

**文件：** `src/openharness/cli.py:649-936`

Typer 框架解析命令行参数（`--model`、`-p`、`--permission-mode` 等），最终调用 `main()` 回调函数。

```
oh [OPTIONS] → cli.py:main()
    │
    ├── 有 -p 参数？
    │   └── 是 → run_print_mode()     # 非交互模式
    │
    ├── 有 -c/-r 参数？
    │   └── 是 → run_repl(restore_messages=...)  # 恢复会话
    │
    └── 默认 → run_repl()             # 交互模式
```

### 5.3 交互模式启动

**文件：** `src/openharness/ui/app.py:15-56`

`run_repl()` 的核心逻辑：

```python
async def run_repl(...):
    # 启动 React TUI（终端界面）
    exit_code = await launch_react_tui(...)
    # React TUI 内部会调用 runtime.py 的 build_runtime()
```

### 5.4 运行时组装

**文件：** `src/openharness/ui/runtime.py:142-248`

`build_runtime()` 是**整个系统的组装车间**——它创建并连接所有组件：

```python
async def build_runtime(...) -> RuntimeBundle:
    # 1. 加载配置
    settings = load_settings().merge_cli_overrides(...)

    # 2. 加载插件
    plugins = load_plugins(settings, cwd)

    # 3. 创建 API 客户端（Anthropic/OpenAI/Copilot）
    api_client = _resolve_api_client_from_settings(settings)

    # 4. 连接 MCP 服务器
    mcp_manager = McpClientManager(load_mcp_server_configs(settings, plugins))
    await mcp_manager.connect_all()

    # 5. 创建工具注册表（内置工具 + MCP 工具）
    tool_registry = create_default_tool_registry(mcp_manager)

    # 6. 创建 Hook 执行器
    hook_executor = HookExecutor(...)

    # 7. 组装系统提示
    system_prompt = build_runtime_system_prompt(settings, cwd=cwd, ...)

    # 8. 创建核心引擎
    engine = QueryEngine(
        api_client=api_client,
        tool_registry=tool_registry,
        permission_checker=PermissionChecker(settings.permission),
        system_prompt=system_prompt,
        ...
    )

    return RuntimeBundle(engine=engine, ...)
```

**这个函数展示了 Agent Harness 的组装哲学**：所有组件松耦合，通过 `RuntimeBundle` 数据包传递。

### 5.5 用户输入处理

**文件：** `src/openharness/ui/runtime.py:375-469`

用户输入一行文字后，`handle_line()` 处理：

```
用户输入 → handle_line(bundle, line)
    │
    ├── 是斜杠命令？ (/help, /commit...)
    │   └── 是 → command.handler() → 执行命令 → 返回
    │
    └── 是普通文字？
        └── 刷新系统提示 → engine.submit_message(line)
            └── 进入 Agent Loop 循环
```

### 5.6 完整启动链路图

```
终端: oh
  │
  ▼
pyproject.toml entry point
  │
  ▼
cli.py:main() ─── 解析 CLI 参数
  │
  ▼
ui/app.py:run_repl() ─── 决定交互/非交互模式
  │
  ▼
ui/runtime.py:build_runtime() ─── 组装所有组件
  │  ├── config/settings.py → 加载配置
  │  ├── plugins/loader.py → 加载插件
  │  ├── api/client.py → 创建 API 客户端
  │  ├── mcp/client.py → 连接 MCP 服务器
  │  ├── tools/base.py → 注册所有工具
  │  ├── hooks/executor.py → 创建 Hook 执行器
  │  ├── prompts/context.py → 组装系统提示
  │  └── engine/query_engine.py → 创建查询引擎
  │
  ▼
React TUI 启动 ─── 显示界面，等待输入
  │
  ▼
用户输入 → runtime.py:handle_line() → engine.submit_message()
  │
  ▼
engine/query.py:run_query() ─── Agent Loop 开始循环
```

---

## 6. 与 Claude Code 的概念映射

如果你用过 Claude Code，以下概念对照会帮助你快速建立理解：

| Claude Code 概念 | OpenHarness 实现 | 文件位置 |
|-----------------|-----------------|---------|
| `/commit` 命令 | `commands/registry.py` 注册的斜杠命令 | `src/openharness/commands/` |
| `CLAUDE.md` 项目配置 | `prompts/claudemd.py` 发现并注入 | `src/openharness/prompts/claudemd.py` |
| 工具调用 (Read, Write, Bash...) | `tools/*.py` 中的 BaseTool 子类 | `src/openharness/tools/` |
| Skills (skill .md 文件) | `skills/loader.py` 加载 | `src/openharness/skills/` |
| Hooks (PreToolUse/PostToolUse) | `hooks/executor.py` 执行 | `src/openharness/hooks/` |
| MCP 服务器 | `mcp/client.py` 管理 | `src/openharness/mcp/` |
| Permissions (Allow/Deny) | `permissions/checker.py` 评估 | `src/openharness/permissions/` |
| Agent (子 Agent) | `tools/agent_tool.py` + `bridge/` | `src/openharness/bridge/` |
| MEMORY.md | `memory/memdir.py` 管理 | `src/openharness/memory/` |
| settings.json | `config/settings.py` 加载 | `src/openharness/config/` |
| 插件 (claude-code/plugins) | `plugins/loader.py` 发现 | `src/openharness/plugins/` |

---

## 7. 关键词汇表

以下术语贯穿整个 OpenHarness 代码库，理解它们是后续学习的基础：

### 7.1 Agent 核心概念

| 术语 | 定义 | 代码体现 |
|------|------|---------|
| **Agent** | 能自主感知环境、做出决策、执行操作的 AI 系统 | 整个 OpenHarness 就是一个 Agent 运行时 |
| **Agent Loop** | Agent 的核心循环：调用模型 → 解析工具 → 执行 → 回传结果 → 循环 | `engine/query.py:run_query()` |
| **Tool (工具)** | Agent 可以调用的具体操作能力（读文件、执行命令等） | `tools/base.py:BaseTool` |
| **Tool Call** | 模型在响应中发出的"我想调用某个工具"的请求 | `engine/messages.py:ToolUseBlock` |
| **Tool Result** | 工具执行后返回给模型的结果 | `engine/messages.py:ToolResultBlock` |

### 7.2 上下文与知识

| 术语 | 定义 | 代码体现 |
|------|------|---------|
| **System Prompt** | 在每次模型调用前注入的"角色说明书"，定义 Agent 的行为方式 | `prompts/context.py:build_runtime_system_prompt()` |
| **Context (上下文)** | 发送给模型的全部信息，包括系统提示、对话历史、工具定义 | `engine/query.py:QueryContext` |
| **CLAUDE.md** | 项目级配置文件，定义特定项目的编码规范和约定 | `prompts/claudemd.py` 自动发现 |
| **Skill (技能)** | 按需加载的领域知识文档（Markdown 格式） | `skills/loader.py:load_skill_registry()` |
| **Memory (记忆)** | 跨会话持久化的知识，存储在 MEMORY.md 及关联文件中 | `memory/manager.py` |

### 7.3 安全与扩展

| 术语 | 定义 | 代码体现 |
|------|------|---------|
| **Permission (权限)** | 控制工具能否执行的规则，三级模式 + 路径规则 | `permissions/checker.py:PermissionChecker` |
| **Hook** | 在特定生命周期事件（如工具执行前后）触发的自定义逻辑 | `hooks/executor.py:HookExecutor` |
| **Plugin (插件)** | 扩展包，可贡献技能、Hook、命令和 MCP 服务器 | `plugins/loader.py:load_plugin()` |
| **MCP (Model Context Protocol)** | 让 Agent 连接外部工具和资源的标准协议 | `mcp/client.py:McpClientManager` |

### 7.4 消息与流式

| 术语 | 定义 | 代码体现 |
|------|------|---------|
| **Message (消息)** | 对话中的一条记录，包含文本块和/或工具调用块 | `engine/messages.py:ConversationMessage` |
| **Stream Event (流式事件)** | Agent Loop 循环中产生的实时事件（文本增量、工具开始/完成） | `engine/stream_events.py:StreamEvent` |
| **Turn (轮次)** | 一次完整的"模型调用 → 工具执行 → 结果回传"循环 | `engine/query.py` 的 `for` 循环 |
| **Token** | LLM 处理文本的基本单位，影响计费 | `engine/cost_tracker.py:CostTracker` |

---

## 8. 配置系统速览

### 8.1 配置优先级（从高到低）

```
CLI 参数 (--model sonnet --api-key xxx)
    ↓ 覆盖
环境变量 (ANTHROPIC_API_KEY, OPENHARNESS_MODEL)
    ↓ 覆盖
配置文件 (~/.openharness/settings.json)
    ↓ 覆盖
代码默认值 (Settings 类中的 field default)
```

**文件：** `src/openharness/config/settings.py:1-8`

### 8.2 目录结构

```
~/.openharness/                    # 用户级配置根目录
├── settings.json                  # 主配置文件
├── data/
│   ├── sessions/                  # 会话快照（用于 /resume）
│   ├── tasks/                     # 后台任务输出
│   ├── feedback/                  # 用户反馈
│   ├── memory/                    # 持久化记忆
│   └── cron_jobs.json             # 定时任务
├── logs/                          # 应用日志
├── plugins/                       # 用户级插件
└── skills/                        # 用户级技能

项目目录/.openharness/              # 项目级配置
├── plugins/                       # 项目级插件
├── issue.md                       # Issue 上下文
└── pr_comments.md                 # PR 评论上下文

项目目录/CLAUDE.md                  # 项目指令（被自动发现）
项目目录/.claude/CLAUDE.md          # 项目指令（备选位置）
项目目录/.claude/rules/*.md         # 项目规则
```

### 8.3 Settings 模型核心字段

来自 `src/openharness/config/settings.py:341-373`：

```python
class Settings(BaseModel):
    # API 配置
    api_key: str = ""
    model: str = "claude-sonnet-4-6"
    max_tokens: int = 16384
    base_url: str | None = None
    api_format: str = "anthropic"  # anthropic / openai / copilot
    max_turns: int = 200

    # 行为配置
    system_prompt: str | None = None
    permission: PermissionSettings     # 权限模式
    hooks: dict[str, list[HookDefinition]]  # Hook 定义
    memory: MemorySettings             # 记忆系统
    enabled_plugins: dict[str, bool]   # 插件开关
    mcp_servers: dict[str, McpServerConfig]  # MCP 服务器

    # UI 配置
    theme: str = "default"
    vim_mode: bool = False
    fast_mode: bool = False
    effort: str = "medium"
```

---

## 9. RuntimeBundle：组件容器

`RuntimeBundle`（`src/openharness/ui/runtime.py:43-57`）是整个运行时的核心数据包，它持有所有组件的引用：

```python
@dataclass
class RuntimeBundle:
    api_client: SupportsStreamingMessages   # LLM API 客户端
    cwd: str                                # 当前工作目录
    mcp_manager: McpClientManager           # MCP 连接管理
    tool_registry: ToolRegistry             # 工具注册表
    app_state: AppStateStore                # UI 状态
    hook_executor: HookExecutor             # Hook 执行器
    engine: QueryEngine                     # 核心引擎
    commands: object                        # 命令注册表
    session_id: str                         # 会话 ID
```

**理解 RuntimeBundle 就是理解 OpenHarness 的运行时架构**——所有组件都是在这个数据包中传递和共享的。

---

## 10. 下一步学习路线

本篇建立了对 OpenHarness 的宏观认知。接下来的学习路径：

| 顺序 | 文档 | 重点 |
|------|------|------|
| 02 | 数据流完整旅程 | 从用户输入到模型响应，每一步发生了什么 |
| 03 | Agent Loop 深度剖析 | 核心循环的逐行代码解读 |
| 04 | 工具系统全解析 | BaseTool 抽象和 43+ 工具的实现 |
| 05 | 上下文工程 | 系统提示的 8 层组装 |
| 06 | 记忆与技能 | 持久化知识和按需加载 |
| 07 | 安全治理 | 权限、Hook、插件 |
| 08 | MCP 协议 | 外部工具集成 |
| 09 | 多 Agent 协调 | 子 Agent、团队、任务 |
| 10 | 构建你自己的 | 从零实现一个 Agent Harness |

---

## 附录：代码引用校验清单

本篇引用的所有文件路径和代码结构已与以下源文件校验：

- [x] `pyproject.toml` — entry points、依赖版本
- [x] `src/openharness/cli.py` — CLI 参数定义、main() 回调
- [x] `src/openharness/ui/app.py` — run_repl()、run_print_mode()
- [x] `src/openharness/ui/runtime.py` — build_runtime()、RuntimeBundle、handle_line()
- [x] `src/openharness/config/settings.py` — Settings 模型、配置优先级
- [x] `src/openharness/engine/query.py` — run_query() 存在
- [x] `src/openharness/engine/query_engine.py` — QueryEngine 存在
- [x] `src/openharness/engine/messages.py` — 消息模型
- [x] `src/openharness/engine/stream_events.py` — 流式事件
- [x] `src/openharness/tools/base.py` — BaseTool、ToolRegistry
- [x] `src/openharness/prompts/context.py` — build_runtime_system_prompt()
- [x] `src/openharness/__main__.py` — python -m 入口
- [x] 目录结构 — 28 个子系统目录
