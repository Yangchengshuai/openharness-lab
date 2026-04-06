# 08 - MCP 协议与外部集成

> 基于 OpenHarness v0.1.1 源码校准

## 1. MCP 协议概念

### 1.1 为什么需要 MCP？

一个 AI Agent 再聪明，如果只能"说话"不能"动手"，终究是个摆设。OpenHarness 内置了 `bash`、`file_read`、`file_edit` 等工具，覆盖了基础的开发操作。但真实世界远不止于此——你可能需要查询数据库、调用 Slack API、操作 GitHub Issue，或者读取某个内部系统的资源。

为每个外部服务都写一个内置工具显然不现实。MCP（Model Context Protocol）解决的就是这个问题：**它定义了一个标准协议，让任何外部服务都能通过统一的接口把自己暴露给 Agent。**

打个比方：如果 OpenHarness 的 `ToolRegistry` 是一个电源排插，那 MCP 就是那个万能转换器——不管你的电器是两脚插头还是三脚插头，插上去就能用。

### 1.2 客户端-服务器模型

MCP 采用经典的客户端-服务器架构：

```
OpenHarness (MCP Client)  <---协议通信--->  MCP Server (外部服务)
      |                                          |
  McpClientManager                        你自己写的服务
  ToolRegistry                            或第三方 MCP 服务
  QueryEngine
```

- **MCP Server**：一个独立进程或远程服务，通过 MCP 协议暴露"工具"（tools）和"资源"（resources）。工具是可调用的函数，资源是可读取的数据。
- **MCP Client**：OpenHarness 内部的 `McpClientManager`，负责连接 MCP Server、发现工具和资源、转发调用请求。
- **协议通信**：客户端和服务器之间通过 JSON-RPC 2.0 消息交互，传输层可以是标准输入输出（stdio）、HTTP 或 WebSocket。

关键洞察：OpenHarness 本身不需要知道 MCP Server 提供了什么工具。它在连接后通过 `list_tools()` 动态发现，然后把这些工具注册到 `ToolRegistry` 里。Agent 就像使用内置工具一样使用 MCP 工具——完全透明的。

### 1.3 两个核心概念：工具与资源

MCP 协议定义了 Server 可以暴露的两类能力：

- **Tools（工具）**：可调用的函数。例如一个数据库 MCP Server 可能暴露 `query(sql: str)` 工具。每个工具有名称、描述和 JSON Schema 定义输入参数。
- **Resources（资源）**：可读取的数据。例如一个文件系统 MCP Server 可能暴露 `file:///path/to/config.json` 资源。资源用 URI 标识，有名称和描述。

在 OpenHarness 的代码中，这两类能力分别用 `McpToolInfo` 和 `McpResourceInfo` 描述（`src/openharness/mcp/types.py` 第 47-63 行）。

---

## 2. 三种传输层

MCP 支持三种传输方式，对应三种配置类型。它们都定义在 `src/openharness/mcp/types.py` 中。

### 2.1 McpStdioServerConfig — 标准输入输出（子进程模式）

这是最常用的模式。OpenHarness 启动一个子进程，通过 stdin/stdout 与之通信。

```python
# src/openharness/mcp/types.py 第 11-18 行
class McpStdioServerConfig(BaseModel):
    type: Literal["stdio"] = "stdio"
    command: str                              # 要启动的命令，如 "npx" 或 "python"
    args: list[str] = Field(default_factory=list)  # 命令参数，如 ["-y", "@modelcontextprotocol/server-filesystem"]
    env: dict[str, str] | None = None         # 环境变量（常用于传 API Key）
    cwd: str | None = None                    # 子进程工作目录
```

实际配置示例（写入 `~/.openharness/settings.json` 的 `mcp_servers` 字段）：

```json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
      "env": null,
      "cwd": null
    }
  }
}
```

**适用场景**：本地安装的命令行工具、Node.js/Python 编写的 MCP Server。这是当前 OpenHarness **唯一完全支持连接**的传输层。

### 2.2 McpHttpServerConfig — HTTP 通信

通过 HTTP 请求与 MCP Server 通信。

```python
# src/openharness/mcp/types.py 第 21-26 行
class McpHttpServerConfig(BaseModel):
    type: Literal["http"] = "http"
    url: str                                  # 服务器 URL
    headers: dict[str, str] = Field(default_factory=dict)  # HTTP 请求头（用于认证等）
```

配置示例：

```json
{
  "my-api": {
    "type": "http",
    "url": "http://localhost:8080/mcp",
    "headers": {
      "Authorization": "Bearer sk-xxx"
    }
  }
}
```

### 2.3 McpWebSocketServerConfig — WebSocket 通信

通过持久化的 WebSocket 连接通信。

```python
# src/openharness/mcp/types.py 第 29-34 行
class McpWebSocketServerConfig(BaseModel):
    type: Literal["ws"] = "ws"
    url: str                                  # WebSocket URL
    headers: dict[str, str] = Field(default_factory=dict)  # 连接时的请求头
```

配置示例：

```json
{
  "realtime-service": {
    "type": "ws",
    "url": "ws://localhost:9090/mcp",
    "headers": {}
  }
}
```

### 2.4 类型联合与配置文件格式

三种配置通过类型联合绑定在一起：

```python
# src/openharness/mcp/types.py 第 37 行
McpServerConfig = McpStdioServerConfig | McpHttpServerConfig | McpWebSocketServerConfig
```

配置文件使用 `McpJsonConfig` 格式，和 Claude Code 的 `.mcp.json` 格式保持一致：

```python
# src/openharness/mcp/types.py 第 40-43 行
class McpJsonConfig(BaseModel):
    mcpServers: dict[str, McpServerConfig] = Field(default_factory=dict)
```

**重要注意**：虽然三种配置类型都有定义，但 `McpClientManager.connect_all()` 目前只处理 `McpStdioServerConfig`。对于 HTTP 和 WebSocket 类型，会标记为 "failed" 并提示 "Unsupported MCP transport in current build"（`src/openharness/mcp/client.py` 第 41-48 行）。这意味着在 v0.1.1 中，你只能使用 stdio 传输层。

---

## 3. McpClientManager 连接生命周期

`McpClientManager` 是整个 MCP 子系统的核心。它管理所有 MCP Server 的连接、工具发现、缓存和调用。完整生命周期如下：

```
配置加载 → 逐一连接 → 工具/资源发现 → 缓存状态 → 调用 → 断连处理
```

### 3.1 初始化：接收配置，创建待连接状态

```python
# src/openharness/mcp/client.py 第 20-34 行
class McpClientManager:
    def __init__(self, server_configs: dict[str, object]) -> None:
        self._server_configs = server_configs
        self._statuses: dict[str, McpConnectionStatus] = {
            name: McpConnectionStatus(
                name=name,
                state="pending",         # 所有服务器初始状态为 pending
                transport=getattr(config, "type", "unknown"),
            )
            for name, config in server_configs.items()
        }
        self._sessions: dict[str, ClientSession] = {}   # 连接后的会话
        self._stacks: dict[str, AsyncExitStack] = {}     # 生命周期管理
```

注意三个核心数据结构：
- `_server_configs`：配置字典，key 是服务器名称，value 是配置对象。
- `_sessions`：连接成功后持有的 `ClientSession` 对象，用于后续的工具调用和资源读取。
- `_stacks`：`AsyncExitStack` 用于管理子进程等异步资源的生命周期——当 `close()` 时会自动清理。

### 3.2 connect_all() — 逐一连接并发现工具

这是启动时最关键的步骤。完整代码如下：

```python
# src/openharness/mcp/client.py 第 36-48 行
async def connect_all(self) -> None:
    """Connect all configured stdio MCP servers."""
    for name, config in self._server_configs.items():
        if isinstance(config, McpStdioServerConfig):
            await self._connect_stdio(name, config)    # 只处理 stdio 类型
        else:
            # 非stdio类型标记为failed
            self._statuses[name] = McpConnectionStatus(
                name=name,
                state="failed",
                transport=config.type,
                auth_configured=bool(getattr(config, "headers", None)),
                detail=f"Unsupported MCP transport in current build: {config.type}",
            )
```

真正的连接逻辑在 `_connect_stdio` 中（`src/openharness/mcp/client.py` 第 121-174 行），它做了以下几件事：

**第一步：启动子进程并建立通信管道**

```python
# 第 122-133 行
stack = AsyncExitStack()
read_stream, write_stream = await stack.enter_async_context(
    stdio_client(
        StdioServerParameters(
            command=config.command,
            args=config.args,
            env=config.env,
            cwd=config.cwd,
        )
    )
)
```

`stdio_client` 来自官方 `mcp` Python SDK。它会用 `config.command` + `config.args` 启动一个子进程，把子进程的 stdin/stdout 包装成异步读写流。`AsyncExitStack` 确保连接断开时子进程会被正确终止。

**第二步：建立 MCP 会话并初始化**

```python
# 第 134-135 行
session = await stack.enter_async_context(ClientSession(read_stream, write_stream))
await session.initialize()
```

`ClientSession` 是 MCP SDK 提供的客户端会话。`initialize()` 执行 MCP 协议的握手过程——交换能力声明、协议版本等信息。

**第三步：发现工具和资源**

```python
# 第 136-155 行
tool_result = await session.list_tools()
resource_result = await session.list_resources()
tools = [
    McpToolInfo(
        server_name=name,
        name=tool.name,
        description=tool.description or "",
        input_schema=dict(tool.inputSchema or {"type": "object", "properties": {}}),
    )
    for tool in tool_result.tools
]
resources = [
    McpResourceInfo(
        server_name=name,
        name=resource.name or str(resource.uri),
        uri=str(resource.uri),
        description=resource.description or "",
    )
    for resource in resource_result.resources
]
```

连接建立后，立即调用 `list_tools()` 和 `list_resources()` 查询服务器暴露了什么能力。返回的元数据被转换为 OpenHarness 内部的 `McpToolInfo` 和 `McpResourceInfo` 数据类。

**第四步：缓存连接状态**

```python
# 第 156-165 行
self._sessions[name] = session
self._stacks[name] = stack
self._statuses[name] = McpConnectionStatus(
    name=name,
    state="connected",
    transport=config.type,
    auth_configured=bool(config.env),
    tools=tools,
    resources=resources,
)
```

session、stack 和 status 被分别存入字典。`McpConnectionStatus` 的 `tools` 和 `resources` 字段充当缓存——后续不需要再次查询服务器。

**第五步：异常处理**

```python
# 第 166-174 行
except Exception as exc:
    await stack.aclose()
    self._statuses[name] = McpConnectionStatus(
        name=name,
        state="failed",
        transport=config.type,
        auth_configured=bool(config.env),
        detail=str(exc),
    )
```

如果连接失败（进程不存在、启动超时、协议握手失败等），会清理资源并将状态标记为 "failed"，同时记录错误信息。不会影响其他服务器的连接——`connect_all()` 是逐一处理的。

### 3.3 调用工具

```python
# src/openharness/mcp/client.py 第 92-106 行
async def call_tool(self, server_name: str, tool_name: str, arguments: dict[str, Any]) -> str:
    session = self._sessions[server_name]
    result: CallToolResult = await session.call_tool(tool_name, arguments)
    parts: list[str] = []
    for item in result.content:
        if getattr(item, "type", None) == "text":
            parts.append(getattr(item, "text", ""))
        else:
            parts.append(item.model_dump_json())
    if result.structuredContent and not parts:
        parts.append(str(result.structuredContent))
    if not parts:
        parts.append("(no output)")
    return "\n".join(parts).strip()
```

调用逻辑很直接：通过 server_name 找到对应的 session，调用 `session.call_tool()`，然后把返回结果（可能是文本、结构化内容或空）拼接成字符串。

### 3.4 读取资源

```python
# src/openharness/mcp/client.py 第 108-119 行
async def read_resource(self, server_name: str, uri: str) -> str:
    session = self._sessions[server_name]
    result: ReadResourceResult = await session.read_resource(uri)
    parts: list[str] = []
    for item in result.contents:
        text = getattr(item, "text", None)
        if text is not None:
            parts.append(text)
        else:
            parts.append(str(getattr(item, "blob", "")))
    return "\n".join(parts).strip()
```

与工具调用类似，通过 URI 读取资源内容。资源内容可能是文本或二进制（blob）。

### 3.5 断连与重连

```python
# src/openharness/mcp/client.py 第 67-72 行
async def close(self) -> None:
    """Close all active MCP sessions."""
    for stack in list(self._stacks.values()):
        await stack.aclose()       # 终止所有子进程
    self._stacks.clear()
    self._sessions.clear()

# src/openharness/mcp/client.py 第 50-57 行
async def reconnect_all(self) -> None:
    """Reconnect all configured servers."""
    await self.close()            # 先关闭所有连接
    self._statuses = {            # 重置所有状态为 pending
        name: McpConnectionStatus(name=name, state="pending", transport=getattr(config, "type", "unknown"))
        for name, config in self._server_configs.items()
    }
    await self.connect_all()      # 重新连接
```

关闭时，`AsyncExitStack.aclose()` 会触发子进程的清理。重连则是一个"先关后开"的过程。

### 3.6 状态机总结

每个 MCP Server 在生命周期中经历以下状态：

```
pending → connected   （连接成功，工具和资源已发现）
pending → failed      （连接失败，detail 字段包含错误信息）
```

状态存储在 `McpConnectionStatus` 中（`src/openharness/mcp/types.py` 第 66-76 行）：

```python
@dataclass
class McpConnectionStatus:
    name: str
    state: Literal["connected", "failed", "pending", "disabled"]
    detail: str = ""                   # 错误信息（仅 failed 状态）
    transport: str = "unknown"         # "stdio" / "http" / "ws"
    auth_configured: bool = False      # 是否配置了认证
    tools: list[McpToolInfo] = field(default_factory=list)       # 发现的工具
    resources: list[McpResourceInfo] = field(default_factory=list) # 发现的资源
```

---

## 4. 工具动态注册

MCP 的精髓在于"动态"——服务器暴露了什么工具，运行时才知道。OpenHarness 通过 `McpToolAdapter` 把动态发现的 MCP 工具适配成与内置工具完全相同的接口。

### 4.1 McpToolAdapter — 把 MCP 工具包装成内置工具

```python
# src/openharness/tools/mcp_tool.py 第 14-33 行
class McpToolAdapter(BaseTool):
    """Expose one MCP tool as a normal OpenHarness tool."""

    def __init__(self, manager: McpClientManager, tool_info: McpToolInfo) -> None:
        self._manager = manager
        self._tool_info = tool_info
        server_segment = _sanitize_tool_segment(tool_info.server_name)
        tool_segment = _sanitize_tool_segment(tool_info.name)
        self.name = f"mcp__{server_segment}__{tool_segment}"    # 命名规则：mcp__服务器名__工具名
        self.description = tool_info.description or f"MCP tool {tool_info.name}"
        self.input_model = _input_model_from_schema(self.name, tool_info.input_schema)

    async def execute(self, arguments: BaseModel, context: ToolExecutionContext) -> ToolResult:
        del context
        output = await self._manager.call_tool(
            self._tool_info.server_name,
            self._tool_info.name,
            arguments.model_dump(mode="json"),    # 参数序列化为 JSON
        )
        return ToolResult(output=output)
```

关键设计决策：

1. **命名隔离**：工具名格式为 `mcp__{server_name}__{tool_name}`。例如服务器 `filesystem` 暴露的工具 `read_file` 会变成 `mcp__filesystem__read_file`。`_sanitize_tool_segment` 函数（第 49-55 行）确保名称只包含安全字符。

2. **Schema 转换**：`_input_model_from_schema`（第 36-46 行）把 MCP 工具的 JSON Schema 动态转换为 Pydantic Model。这意味着 Agent 发送给 MCP 工具的参数会被自动验证。

3. **委托调用**：`execute()` 方法不直接与 MCP Server 通信，而是委托给 `McpClientManager.call_tool()`。这样管理器可以处理连接复用和错误。

### 4.2 create_default_tool_registry() — 合并内置与 MCP 工具

这是启动时组装工具注册表的核心函数：

```python
# src/openharness/tools/__init__.py 第 46-94 行
def create_default_tool_registry(mcp_manager=None) -> ToolRegistry:
    """Return the default built-in tool registry."""
    registry = ToolRegistry()
    for tool in (
        BashTool(),
        AskUserQuestionTool(),
        FileReadTool(),
        FileWriteTool(),
        FileEditTool(),
        # ... 30+ 内置工具 ...
    ):
        registry.register(tool)              # 注册所有内置工具

    if mcp_manager is not None:
        registry.register(ListMcpResourcesTool(mcp_manager))   # MCP 资源列表工具
        registry.register(ReadMcpResourceTool(mcp_manager))    # MCP 资源读取工具
        for tool_info in mcp_manager.list_tools():             # 遍历所有 MCP 工具
            registry.register(McpToolAdapter(mcp_manager, tool_info))  # 逐一注册

    return registry
```

注册分两层：

1. **内置层**：约 30 个内置工具（bash、file_read、grep、glob 等），无论是否配置 MCP 都会注册。
2. **MCP 层**：
   - `ListMcpResourcesTool`：让 Agent 能列出所有 MCP 服务器提供的资源。
   - `ReadMcpResourceTool`：让 Agent 能读取特定 MCP 资源。
   - 每个 MCP 工具通过 `McpToolAdapter` 包装后注册。

最终效果：Agent 调用 `mcp__filesystem__read_file` 和调用内置的 `file_read` 使用完全相同的 `ToolRegistry.get(name)` 查找机制。对 QueryEngine 来说，它们没有区别。

### 4.3 调用流程全链路

当 Agent 决定调用一个 MCP 工具时，完整的调用链如下：

```
Agent 发出 tool_use 请求（name="mcp__filesystem__read_file", input={path: "/tmp/a.txt"})
    |
    v
QueryEngine 从 ToolRegistry 查找工具 → 得到 McpToolAdapter 实例
    |
    v
McpToolAdapter.execute() 被调用
    |
    v
McpClientManager.call_tool("filesystem", "read_file", {path: "/tmp/a.txt"})
    |
    v
ClientSession.call_tool("read_file", {path: "/tmp/a.txt"})  [MCP SDK]
    |
    v
通过 stdin/stdout 发送 JSON-RPC 请求给子进程
    |
    v
MCP Server (子进程) 处理请求并返回结果
    |
    v
结果逐层返回，最终作为 ToolResult 交给 Agent
```

---

## 5. 与插件系统的集成

MCP 服务器配置有两个来源：用户设置和插件。它们的合并逻辑在 `load_mcp_server_configs()` 中。

### 5.1 两个配置来源

**来源一：用户设置**

在 `~/.openharness/settings.json` 中直接配置 `mcp_servers` 字段：

```python
# src/openharness/config/settings.py 第 362 行
class Settings(BaseModel):
    # ...
    mcp_servers: dict[str, McpServerConfig] = Field(default_factory=dict)
```

这是最直接的配置方式，通过 `oh mcp add` 命令添加。

**来源二：插件声明**

插件可以在自己的目录下放一个 `mcp.json`（或 `.mcp.json`）文件，声明自己需要的 MCP 服务器。`LoadedPlugin` 的 `mcp_servers` 字段承载这些配置：

```python
# src/openharness/plugins/types.py 第 14-23 行
@dataclass(frozen=True)
class LoadedPlugin:
    manifest: PluginManifest
    path: Path
    enabled: bool
    skills: list[SkillDefinition] = field(default_factory=list)
    hooks: dict[str, list] = field(default_factory=dict)
    mcp_servers: dict[str, McpServerConfig] = field(default_factory=dict)  # 插件声明的 MCP 服务器
    commands: list[SkillDefinition] = field(default_factory=list)
```

插件的 MCP 配置在加载时从 `mcp.json` 文件解析（`src/openharness/plugins/loader.py` 第 97-100 行）：

```python
mcp = _load_plugin_mcp(path / manifest.mcp_file)
mcp_json = path / ".mcp.json"
if not mcp and mcp_json.exists():
    mcp = _load_plugin_mcp(mcp_json)
```

`_load_plugin_mcp` 函数（第 207-222 行）读取 JSON 文件，用 `McpJsonConfig` 解析，返回 `mcpServers` 字典。

### 5.2 配置合并逻辑

```python
# src/openharness/mcp/config.py 第 8-16 行
def load_mcp_server_configs(settings, plugins: list[LoadedPlugin]) -> dict[str, object]:
    """Merge settings and plugin MCP server configs."""
    servers = dict(settings.mcp_servers)           # 复制用户设置中的配置
    for plugin in plugins:
        if not plugin.enabled:
            continue                               # 跳过禁用的插件
        for name, config in plugin.mcp_servers.items():
            servers.setdefault(f"{plugin.manifest.name}:{name}", config)  # 插件名:服务器名
    return servers
```

合并规则：

1. 用户设置中的配置优先（因为 `dict()` 是拷贝，先放入字典）。
2. 插件声明的服务器名称会被加上前缀 `{plugin_name}:{server_name}`，避免命名冲突。
3. 使用 `setdefault`，意味着如果用户已经手动配置了同名服务器，用户配置不会被插件覆盖。
4. 禁用的插件（`plugin.enabled == False`）的 MCP 服务器不会加载。

### 5.3 在 Runtime 中的组装

`build_runtime()` 函数（`src/openharness/ui/runtime.py` 第 142-248 行）把所有拼图片段拼在一起：

```python
# src/openharness/ui/runtime.py 第 168-175 行（简化）
settings = load_settings()
plugins = load_plugins(settings, cwd)
# ...
mcp_manager = McpClientManager(load_mcp_server_configs(settings, plugins))  # 合并配置
await mcp_manager.connect_all()                                             # 连接所有服务器
tool_registry = create_default_tool_registry(mcp_manager)                   # 注册所有工具
```

执行顺序至关重要：先加载插件，再合并 MCP 配置，然后连接，最后注册工具。每一步依赖上一步的结果。

---

## 6. 实战：接入一个 MCP 服务器

### 6.1 使用 oh mcp add 命令

OpenHarness 提供了 CLI 子命令来管理 MCP 服务器配置（`src/openharness/cli.py` 第 70-88 行）：

```bash
# 添加一个 stdio 类型的 MCP 服务器
oh mcp add filesystem '{"type":"stdio","command":"npx","args":["-y","@modelcontextprotocol/server-filesystem","/tmp"]}'
```

命令做了什么：
1. 解析 `name`（`filesystem`）和 `config_json`（JSON 字符串）。
2. 反序列化 JSON 并存入 `settings.mcp_servers["filesystem"]`。
3. 调用 `save_settings()` 持久化到 `~/.openharness/settings.json`。

```bash
# 列出所有已配置的 MCP 服务器
oh mcp list

# 移除一个 MCP 服务器
oh mcp remove filesystem
```

### 6.2 完整的配置示例

假设你要接入一个本地的文件系统 MCP Server 和一个 GitHub MCP Server。编辑 `~/.openharness/settings.json`：

```json
{
  "mcp_servers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"],
      "env": null,
      "cwd": null
    },
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxxxxxxxxxx"
      },
      "cwd": null
    }
  }
}
```

注意 GitHub 服务器的 `env` 字段——它把 API Token 通过环境变量传递给子进程，避免在命令行参数中暴露密钥。

### 6.3 通过插件声明 MCP 服务器

如果你在开发一个插件，可以在插件目录下创建 `mcp.json`：

```json
{
  "mcpServers": {
    "my-database": {
      "type": "stdio",
      "command": "python",
      "args": ["-m", "my_plugin.mcp_server"],
      "env": {
        "DB_URL": "sqlite:///data.db"
      }
    }
  }
}
```

插件的 `plugin.json` 中 `mcp_file` 字段默认值是 `"mcp.json"`（`src/openharness/plugins/schemas.py` 第 17 行）。加载后，这个服务器会被命名为 `my-plugin:my-database`。

也可以使用 `.mcp.json` 作为替代文件名，这是 Claude Code 生态的通用格式。

### 6.4 配置认证

对于需要认证的 MCP 服务器，OpenHarness 提供了 `McpAuthTool`（`src/openharness/tools/mcp_tool.py`）和 `/mcp auth` 命令（`src/openharness/commands/registry.py` 第 916-964 行）：

```bash
# 为 stdio 服务器设置环境变量认证
/mcp auth github env GITHUB_PERSONAL_ACCESS_TOKEN ghp_xxxxxxxxxxxx

# 为 stdio 服务器设置 Bearer token
/mcp auth my-api bearer sk-xxx

# 为 http/ws 服务器设置 Header 认证
/mcp auth remote-service header X-API-Key my-secret-key
```

`McpAuthTool`（`src/openharness/tools/mcp_auth_tool.py` 第 28-71 行）做了三件事：
1. 更新配置中的 `env` 或 `headers` 字段。
2. 将更新后的配置持久化到 settings 文件。
3. 调用 `mcp_manager.update_server_config()` 和 `mcp_manager.reconnect_all()` 尝试热重连。

### 6.5 查看连接状态

启动 OpenHarness 后，使用 `/mcp` 命令查看连接状态：

```
/mcp
```

这会调用 `RuntimeBundle.mcp_summary()`（`src/openharness/ui/runtime.py` 第 89-102 行），显示每个服务器的状态、发现的工具和资源：

```
MCP servers:
- filesystem: connected
  tools: read_file, write_file, list_directory, search_files
  resources: file:///home/user/projects
- github: connected
  tools: create_issue, list_issues, create_pull_request
- my-api: failed - Connection refused
```

### 6.6 在对话中使用 MCP 工具

配置好 MCP 服务器并重启 OpenHarness 后，Agent 就能自动使用这些工具了。在对话中你不需要做任何特殊操作——只需像往常一样提出请求：

```
你: 帮我列出 /home/user/projects 下的所有文件
Agent: [自动调用 mcp__filesystem__list_directory 工具]
```

Agent 能看到所有注册工具的名称和描述（包括 MCP 工具），所以它会根据你的请求选择合适的工具。

### 6.7 启动时的 --mcp-config 选项

除了在 settings 文件中持久化配置，还可以通过 CLI 参数临时加载 MCP 配置：

```bash
oh --mcp-config /path/to/mcp-servers.json
```

这允许你为不同项目使用不同的 MCP 服务器配置，而不修改全局设置。

---

## 总结：MCP 在 OpenHarness 中的位置

```
                      OpenHarness 启动
                           |
                    load_settings()
                           |
                    load_plugins()
                           |
              load_mcp_server_configs()  ← 合并用户设置 + 插件声明
                           |
              McpClientManager(configs)
                           |
              mcp_manager.connect_all()  ← 启动子进程、握手、发现工具
                           |
         create_default_tool_registry(mcp_manager)
                  |                |
          内置工具(30+)      MCP 工具(N个适配器)
                  |                |
                  +--------+-------+
                           |
                      ToolRegistry
                           |
                      QueryEngine  ← Agent 通过引擎调用所有工具
```

MCP 的设计让 OpenHarness 从"功能固定的 Agent 框架"进化为"可无限扩展的 Agent 平台"。任何人都可以编写一个 MCP Server（只需遵循协议规范），就能让 OpenHarness 获得新的能力——无需修改 OpenHarness 本身的一行代码。这就是协议标准化的力量。
