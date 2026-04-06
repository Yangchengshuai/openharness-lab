# 04 - 工具系统全解析

> 基于 OpenHarness v0.1.1 源码校准

如果你用过 Claude Code，你一定注意到它能读文件、跑命令、搜索代码。这些"超能力"不是模型天生就有的 -- 它们来自一套精心设计的**工具系统（Tool System）**。

本文将带你从零理解 OpenHarness 的工具系统架构：模型如何"看到"工具、参数如何被校验、权限如何被控制、以及如何编写你自己的工具。

---

## 目录

1. [全局视角：工具系统在架构中的位置](#1-全局视角工具系统在架构中的位置)
2. [BaseTool 抽象 -- 一切工具的基类](#2-basetool-抽象--一切工具的基类)
3. [Pydantic 输入校验机制](#3-pydantic-输入校验机制)
4. [ToolResult -- 统一的返回格式](#4-toolresult--统一的返回格式)
5. [ToolExecutionContext -- 执行上下文](#5-toolexecutioncontext--执行上下文)
6. [ToolRegistry -- 工具注册表](#6-toolregistry--工具注册表)
7. [典型工具实现解剖：BashTool](#7-典型工具实现解剖bashtool)
8. [工具分类体系：全 37 个工具一览](#8-工具分类体系全-37-个工具一览)
9. [is_read_only 的设计意义 -- 与权限系统的协作](#9-is_read_only-的设计意义--与权限系统的协作)
10. [MCP 工具适配器：动态扩展外部工具](#10-mcp-工具适配器动态扩展外部工具)
11. [实战练习：编写自定义工具](#11-实战练习编写自定义工具)

---

## 1. 全局视角：工具系统在架构中的位置

在 OpenHarness 的数据流中，工具系统处于"执行引擎"这一层：

```
用户输入
  -> Engine（引擎层）
    -> 构建 Messages（消息构建）
      -> 调用 LLM API
        -> LLM 返回 tool_use 块
          -> Engine 查找 ToolRegistry 中的工具
            -> Pydantic 校验参数
              -> 权限检查（is_read_only 参与）
                -> 工具 execute() 执行
                  -> 返回 ToolResult -> 送回 LLM
```

核心调用链路位于 `src/openharness/engine/query.py`（第 190-255 行）。引擎拿到 LLM 返回的 `tool_use` 块后：

1. 从 `ToolRegistry` 中按名称查找工具
2. 用 `tool.input_model.model_validate(tool_input)` 校验参数
3. 用 `tool.is_read_only(parsed_input)` 判断是否只读，结合权限系统决定是否放行
4. 调用 `tool.execute(parsed_input, context)` 执行
5. 将 `ToolResult` 包装为 `ToolResultBlock` 返回给 LLM

---

## 2. BaseTool 抽象 -- 一切工具的基类

> 源文件：`src/openharness/tools/base.py`

`BaseTool` 是一个抽象基类（ABC），定义了每个工具必须具备的四个要素：

```python
class BaseTool(ABC):
    """Base class for all OpenHarness tools."""

    name: str                              # 工具的唯一标识名
    description: str                       # 工具的自然语言描述
    input_model: type[BaseModel]           # Pydantic 输入模型

    @abstractmethod
    async def execute(
        self, arguments: BaseModel, context: ToolExecutionContext
    ) -> ToolResult:
        """执行工具的核心逻辑"""

    def is_read_only(self, arguments: BaseModel) -> bool:
        """判断本次调用是否为只读操作"""
        del arguments
        return False                        # 默认为非只读（写操作）

    def to_api_schema(self) -> dict[str, Any]:
        """生成 Anthropic API 格式的工具定义"""
        return {
            "name": self.name,
            "description": self.description,
            "input_schema": self.input_model.model_json_schema(),
        }
```

### 2.1 name -- 工具的唯一标识

`name` 是一个普通的类属性字符串。它在注册表（`ToolRegistry`）中充当 key，也是 LLM 在 `tool_use` 块中用来指定调用哪个工具的标识符。

命名惯例：
- 使用小写 + 下划线：`bash`、`read_file`、`edit_file`、`web_search`
- 动作 + 对象：`task_create`、`team_delete`、`cron_list`
- 简短且无歧义，让模型容易选对

### 2.2 description -- 模型的"选工具说明书"

`description` 是 LLM 唯一能"看到"的工具说明文本。当模型面对用户请求时，它根据 `description` 来决定是否调用这个工具。

例如 `BashTool` 的 description 是：

```python
description = "Run a shell command in the local repository."
```

而 `FileReadTool` 的是：

```python
description = "Read a text file from the local repository."
```

**关键洞察**：description 写得好不好，直接影响模型的工具选择准确率。太模糊，模型可能错选；太冗长，浪费 token 且分散注意力。最佳实践是一句话说明工具干什么、作用于什么范围。

### 2.3 input_model -- Pydantic 输入模型

`input_model` 是一个 Pydantic `BaseModel` 的子类。它承担双重职责：

1. **校验**：当 LLM 返回的 JSON 参数被传入时，`model_validate()` 会检查类型、默认值、约束条件
2. **文档**：`model_json_schema()` 生成的 JSON Schema 被发送给模型，让模型知道每个字段的名称、类型、描述和约束

### 2.4 execute() -- 核心执行方法

这是一个异步抽象方法，接收两个参数：
- `arguments`：经过 Pydantic 校验后的输入参数对象
- `context`：`ToolExecutionContext` 实例，提供 `cwd`（工作目录）和 `metadata`（共享元数据字典）

返回一个 `ToolResult`，包含执行输出和错误状态。

### 2.5 is_read_only() -- 只读判断

默认返回 `False`（写操作）。子类可以覆写此方法返回 `True`，表示该工具不会修改任何文件或系统状态。

注意这个方法接收 `arguments` 参数，意味着**同一个工具的不同调用可以有不同的只读判断**。不过在当前代码中，所有覆写都忽略 arguments 直接返回 True/False。

### 2.6 to_api_schema() -- 生成 API 工具定义

这个方法把工具转换为 Anthropic Messages API 要求的格式：

```python
def to_api_schema(self) -> dict[str, Any]:
    return {
        "name": self.name,
        "description": self.description,
        "input_schema": self.input_model.model_json_schema(),
    }
```

这三个字段恰好对应 Anthropic API 的 `tools` 数组中每个元素的结构。`to_api_schema()` 的输出可以直接塞进 API 请求的 `tools` 参数中。

---

## 3. Pydantic 输入校验机制

工具系统与 Pydantic 的结合是 OpenHarness 设计中最精妙的部分之一。让我们追踪完整流程。

### 3.1 定义输入模型

每个工具用一个 Pydantic `BaseModel` 子类定义输入参数。以 `BashTool` 为例：

> 源文件：`src/openharness/tools/bash_tool.py`

```python
from pydantic import BaseModel, Field

class BashToolInput(BaseModel):
    """Arguments for the bash tool."""

    command: str = Field(description="Shell command to execute")
    cwd: str | None = Field(default=None, description="Working directory override")
    timeout_seconds: int = Field(default=120, ge=1, le=600)
```

要点：
- `Field(description=...)` 的 description 会被包含在 JSON Schema 中，帮助模型理解每个参数的含义
- `default=None` 表示参数可选
- `ge=1, le=600` 表示值必须在 1 到 600 之间（`ge` = greater or equal，`le` = less or equal）
- Pydantic 的类型注解（`str`、`str | None`、`int`）自动校验 LLM 传来的 JSON 类型

### 3.2 model_validate() -- 校验 LLM 生成的参数

当 LLM 返回一个 `tool_use` 块时，引擎会提取其中的 JSON 参数，然后调用：

```python
parsed_input = tool.input_model.model_validate(tool_input)
```

> 源文件：`src/openharness/engine/query.py`，第 206 行

`model_validate()` 做了什么：
1. **类型校验**：如果 LLM 传了一个字符串给 `timeout_seconds`（应该是 int），会抛出 `ValidationError`
2. **约束检查**：如果 `timeout_seconds` 传了 0，违反了 `ge=1`，会抛出异常
3. **默认值填充**：如果 LLM 没传 `cwd`，它会自动被设为 `None`
4. **模型级校验**：更复杂的校验可以用 `@model_validator` 实现

一个使用 `@model_validator` 的真实案例是 `LspTool`：

> 源文件：`src/openharness/tools/lsp_tool.py`

```python
class LspToolInput(BaseModel):
    operation: Literal["document_symbol", "workspace_symbol", "go_to_definition",
                       "find_references", "hover"] = Field(...)
    file_path: str | None = Field(default=None)
    symbol: str | None = Field(default=None)
    line: int | None = Field(default=None, ge=1)
    character: int | None = Field(default=None, ge=1)
    query: str | None = Field(default=None)

    @model_validator(mode="after")
    def validate_arguments(self) -> "LspToolInput":
        if self.operation == "workspace_symbol":
            if not self.query:
                raise ValueError("workspace_symbol requires query")
            return self
        if not self.file_path:
            raise ValueError(f"{self.operation} requires file_path")
        if self.operation == "document_symbol":
            return self
        if not self.symbol and self.line is None:
            raise ValueError(f"{self.operation} requires symbol or line")
        return self
```

这种设计意味着：**不同的 `operation` 值要求不同的参数组合**。如果模型传了 `operation="workspace_symbol"` 却没给 `query`，校验就会失败，引擎会把错误信息返回给模型让它修正。

### 3.3 model_json_schema() -- 生成模型能理解的工具描述

`to_api_schema()` 内部调用了 `input_model.model_json_schema()`。对于 `BashToolInput`，它生成的 JSON Schema 大致如下：

```json
{
  "properties": {
    "command": {
      "description": "Shell command to execute",
      "title": "Command",
      "type": "string"
    },
    "cwd": {
      "anyOf": [{"type": "string"}, {"type": "null"}],
      "default": null,
      "description": "Working directory override",
      "title": "Cwd"
    },
    "timeout_seconds": {
      "default": 120,
      "description": "",
      "maximum": 600,
      "minimum": 1,
      "title": "Timeout Seconds",
      "type": "integer"
    }
  },
  "required": ["command"],
  "title": "BashToolInput",
  "type": "object"
}
```

这个 JSON Schema 被 Anthropic API 用来告诉模型：
- 必须传哪些参数（`"required": ["command"]`）
- 每个参数的类型和描述
- 数值范围约束（`minimum`/`maximum`）
- 可选参数的默认值

**这就是 Pydantic 输入模型的双重价值**：同一份模型定义既服务校验（运行时），也服务文档（发给 LLM 时）。

---

## 4. ToolResult -- 统一的返回格式

> 源文件：`src/openharness/tools/base.py`

```python
@dataclass(frozen=True)
class ToolResult:
    """Normalized tool execution result."""

    output: str
    is_error: bool = False
    metadata: dict[str, Any] = field(default_factory=dict)
```

三个字段：
- `output`：工具的文本输出。无论工具做了什么，最终都要变成一个字符串返回给 LLM
- `is_error`：标记是否为错误结果。引擎会将其转化为 `is_error=True` 的 `ToolResultBlock`
- `metadata`：可选的结构化元数据。例如 `BashTool` 会在这里存进程的 `returncode`

`frozen=True` 表示 ToolResult 是不可变的 -- 创建后不能修改，这是一种防止意外变更的安全措施。

---

## 5. ToolExecutionContext -- 执行上下文

> 源文件：`src/openharness/tools/base.py`

```python
@dataclass
class ToolExecutionContext:
    """Shared execution context for tool invocations."""

    cwd: Path
    metadata: dict[str, Any] = field(default_factory=dict)
```

两个字段：
- `cwd`：当前工作目录，一个 `Path` 对象。工具用它来解析相对路径
- `metadata`：共享的元数据字典。引擎在创建上下文时会注入一些关键对象

从引擎代码（`src/openharness/engine/query.py` 第 240-249 行）可以看到 metadata 中被注入了什么：

```python
ToolExecutionContext(
    cwd=context.cwd,
    metadata={
        "tool_registry": context.tool_registry,   # 工具注册表引用
        "ask_user_prompt": context.ask_user_prompt, # 用户交互回调
        **(context.tool_metadata or {}),            # 额外的工具元数据
    },
)
```

这允许工具在运行时访问注册表（如 `ToolSearchTool` 搜索其他工具）或与用户交互（如 `AskUserQuestionTool` 向用户提问）。

---

## 6. ToolRegistry -- 工具注册表

> 源文件：`src/openharness/tools/base.py`

```python
class ToolRegistry:
    """Map tool names to implementations."""

    def __init__(self) -> None:
        self._tools: dict[str, BaseTool] = {}

    def register(self, tool: BaseTool) -> None:
        """Register a tool instance."""
        self._tools[tool.name] = tool

    def get(self, name: str) -> BaseTool | None:
        """Return a registered tool by name."""
        return self._tools.get(name)

    def list_tools(self) -> list[BaseTool]:
        """Return all registered tools."""
        return list(self._tools.values())

    def to_api_schema(self) -> list[dict[str, Any]]:
        """Return all tool schemas in API format."""
        return [tool.to_api_schema() for tool in self._tools.values()]
```

`ToolRegistry` 本质上是一个 `dict[str, BaseTool]` 的包装器，提供四个操作：

| 方法 | 作用 | 调用场景 |
|------|------|----------|
| `register(tool)` | 注册一个工具实例 | 初始化时 |
| `get(name)` | 按名称查找工具 | 引擎处理 tool_use 时 |
| `list_tools()` | 返回所有工具列表 | 工具搜索、元操作 |
| `to_api_schema()` | 生成所有工具的 API Schema | 构建 API 请求时 |

### 注册过程

> 源文件：`src/openharness/tools/__init__.py`

```python
def create_default_tool_registry(mcp_manager=None) -> ToolRegistry:
    """Return the default built-in tool registry."""
    registry = ToolRegistry()
    for tool in (
        BashTool(),
        AskUserQuestionTool(),
        FileReadTool(),
        FileWriteTool(),
        FileEditTool(),
        NotebookEditTool(),
        LspTool(),
        McpAuthTool(),
        GlobTool(),
        GrepTool(),
        SkillTool(),
        ToolSearchTool(),
        WebFetchTool(),
        WebSearchTool(),
        ConfigTool(),
        BriefTool(),
        SleepTool(),
        EnterWorktreeTool(),
        ExitWorktreeTool(),
        TodoWriteTool(),
        EnterPlanModeTool(),
        ExitPlanModeTool(),
        CronCreateTool(),
        CronListTool(),
        CronDeleteTool(),
        CronToggleTool(),
        RemoteTriggerTool(),
        TaskCreateTool(),
        TaskGetTool(),
        TaskListTool(),
        TaskStopTool(),
        TaskOutputTool(),
        TaskUpdateTool(),
        AgentTool(),
        SendMessageTool(),
        TeamCreateTool(),
        TeamDeleteTool(),
    ):
        registry.register(tool)
    if mcp_manager is not None:
        registry.register(ListMcpResourcesTool(mcp_manager))
        registry.register(ReadMcpResourceTool(mcp_manager))
        for tool_info in mcp_manager.list_tools():
            registry.register(McpToolAdapter(mcp_manager, tool_info))
    return registry
```

注册分两阶段：
1. **内置工具**：37 个内置工具被实例化并逐个注册
2. **MCP 工具**：如果提供了 `mcp_manager`，所有 MCP 服务器提供的工具也被动态注册（包括资源列表和每个远程工具的适配器）

---

## 7. 典型工具实现解剖：BashTool

让我们以 `BashTool` 为例，完整追踪一个工具从定义到执行的全过程。

> 源文件：`src/openharness/tools/bash_tool.py`

### 7.1 定义输入模型

```python
class BashToolInput(BaseModel):
    """Arguments for the bash tool."""

    command: str = Field(description="Shell command to execute")
    cwd: str | None = Field(default=None, description="Working directory override")
    timeout_seconds: int = Field(default=120, ge=1, le=600)
```

三个字段：
- `command`（必填）：要执行的 shell 命令
- `cwd`（可选）：工作目录覆盖
- `timeout_seconds`（可选，默认 120 秒，范围 1-600）

### 7.2 定义工具类

```python
class BashTool(BaseTool):
    """Execute a shell command with stdout/stderr capture."""

    name = "bash"
    description = "Run a shell command in the local repository."
    input_model = BashToolInput
```

BashTool 没有覆写 `is_read_only()`，因此默认返回 `False` -- 执行 shell 命令被视为写操作（因为可能修改文件系统）。

### 7.3 execute() 实现

```python
async def execute(self, arguments: BashToolInput, context: ToolExecutionContext) -> ToolResult:
    # 1. 解析工作目录
    cwd = Path(arguments.cwd).expanduser() if arguments.cwd else context.cwd

    # 2. 创建子进程（通过沙箱抽象）
    try:
        process = await create_shell_subprocess(
            arguments.command,
            cwd=cwd,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE,
        )
    except SandboxUnavailableError as exc:
        return ToolResult(output=str(exc), is_error=True)

    # 3. 等待完成（带超时）
    try:
        stdout, stderr = await asyncio.wait_for(
            process.communicate(),
            timeout=arguments.timeout_seconds,
        )
    except asyncio.TimeoutError:
        process.kill()
        await process.wait()
        return ToolResult(
            output=f"Command timed out after {arguments.timeout_seconds} seconds",
            is_error=True,
        )

    # 4. 处理输出
    parts = []
    if stdout:
        parts.append(stdout.decode("utf-8", errors="replace").rstrip())
    if stderr:
        parts.append(stderr.decode("utf-8", errors="replace").rstrip())

    text = "\n".join(part for part in parts if part).strip()
    if not text:
        text = "(no output)"

    # 5. 截断保护（12000 字符上限）
    if len(text) > 12000:
        text = f"{text[:12000]}\n...[truncated]..."

    # 6. 返回结果
    return ToolResult(
        output=text,
        is_error=process.returncode != 0,
        metadata={"returncode": process.returncode},
    )
```

### 7.4 完整调用追踪

假设用户说"帮我看看当前目录有什么文件"。以下是完整流程：

```
1. 用户输入 -> Engine 构建 messages -> 发送 API 请求
   请求中包含 tools 参数（由 registry.to_api_schema() 生成）

2. LLM 返回 tool_use 块：
   {"type": "tool_use", "name": "bash", "input": {"command": "ls -la"}}

3. Engine 从 registry 获取 BashTool：
   tool = registry.get("bash")  # 返回 BashTool 实例

4. Pydantic 校验参数：
   parsed_input = BashToolInput.model_validate({"command": "ls -la"})
   -> BashToolInput(command="ls -la", cwd=None, timeout_seconds=120)

5. 权限检查：
   is_read_only = tool.is_read_only(parsed_input)  # False
   -> PermissionChecker.evaluate("bash", is_read_only=False, ...)
   -> 在 DEFAULT 模式下需要用户确认

6. 执行：
   result = await tool.execute(parsed_input, context)
   -> ToolResult(output="total 48\ndrwxr-xr-x  12 user  staff   384 ...", is_error=False)

7. 结果被包装为 ToolResultBlock 返回给 LLM
```

---

## 8. 工具分类体系：全 37 个工具一览

`src/openharness/tools/` 目录下共有 42 个 `.py` 文件（含 `__init__.py` 和 `base.py`），实现了 37 个内置工具。以下按功能分类：

### 8.1 文件操作（5 个）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `read_file` | `FileReadTool` | `file_read_tool.py` | Yes | 读取文本文件，支持偏移和行数限制，自动添加行号 |
| `write_file` | `FileWriteTool` | `file_write_tool.py` | No | 创建或覆写文件，可选自动创建目录 |
| `edit_file` | `FileEditTool` | `file_edit_tool.py` | No | 字符串替换式编辑，支持 replace_all |
| `glob` | `GlobTool` | `glob_tool.py` | Yes | 文件名模式匹配，优先用 ripgrep 加速 |
| `grep` | `GrepTool` | `grep_tool.py` | Yes | 正则内容搜索，优先用 ripgrep，Python 回退 |

### 8.2 Shell 执行（1 个）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `bash` | `BashTool` | `bash_tool.py` | No | 执行 shell 命令，带超时和输出截断 |

### 8.3 搜索（4 个）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `web_search` | `WebSearchTool` | `web_search_tool.py` | Yes | DuckDuckGo HTML 搜索，解析结果 |
| `web_fetch` | `WebFetchTool` | `web_fetch_tool.py` | Yes | 抓取网页内容，HTML 自动转文本 |
| `tool_search` | `ToolSearchTool` | `tool_search_tool.py` | Yes | 在工具注册表中按名称/描述搜索 |
| `lsp` | `LspTool` | `lsp_tool.py` | Yes | 代码智能：符号定义、引用、hover |

### 8.4 Agent 管理（3 个）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `agent` | `AgentTool` | `agent_tool.py` | No | 生成子 Agent（本地/远程/进程内） |
| `send_message` | `SendMessageTool` | `send_message_tool.py` | No | 向运行中的 Agent 任务发送消息 |
| `team_create` / `team_delete` | `TeamCreateTool` / `TeamDeleteTool` | `team_*_tool.py` | No | 创建/删除内存中的 Agent 团队 |

### 8.5 任务管理（6 个）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `task_create` | `TaskCreateTool` | `task_create_tool.py` | No | 创建后台任务（shell 或 agent） |
| `task_get` | `TaskGetTool` | `task_get_tool.py` | Yes | 查看任务详情 |
| `task_list` | `TaskListTool` | `task_list_tool.py` | Yes | 列出所有任务，支持状态过滤 |
| `task_stop` | `TaskStopTool` | `task_stop_tool.py` | No | 停止后台任务 |
| `task_output` | `TaskOutputTool` | `task_output_tool.py` | Yes | 读取任务的输出日志 |
| `task_update` | `TaskUpdateTool` | `task_update_tool.py` | No | 更新任务描述、进度、状态备注 |

### 8.6 MCP 相关（3 + 动态）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `mcp_auth` | `McpAuthTool` | `mcp_auth_tool.py` | No | 配置 MCP 服务器认证 |
| `list_mcp_resources` | `ListMcpResourcesTool` | `list_mcp_resources_tool.py` | Yes | 列出 MCP 资源 |
| `read_mcp_resource` | `ReadMcpResourceTool` | `read_mcp_resource_tool.py` | Yes | 读取 MCP 资源 |
| `mcp__*` | `McpToolAdapter` | `mcp_tool.py` | -- | 每个 MCP 远程工具的动态适配器 |

### 8.7 工作流控制（4 个）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `enter_plan_mode` | `EnterPlanModeTool` | `enter_plan_mode_tool.py` | No | 切换到 Plan 权限模式 |
| `exit_plan_mode` | `ExitPlanModeTool` | `exit_plan_mode_tool.py` | No | 切回 Default 权限模式 |
| `enter_worktree` | `EnterWorktreeTool` | `enter_worktree_tool.py` | No | 创建 Git worktree 隔离环境 |
| `exit_worktree` | `ExitWorktreeTool` | `exit_worktree_tool.py` | No | 移除 Git worktree |

### 8.8 调度（4 个）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `cron_create` | `CronCreateTool` | `cron_create_tool.py` | No | 创建定时任务 |
| `cron_list` | `CronListTool` | `cron_list_tool.py` | Yes | 列出定时任务 |
| `cron_delete` | `CronDeleteTool` | `cron_delete_tool.py` | No | 删除定时任务 |
| `cron_toggle` | `CronToggleTool` | `cron_toggle_tool.py` | No | 启用/禁用定时任务 |
| `remote_trigger` | `RemoteTriggerTool` | `remote_trigger_tool.py` | No | 立即触发一个定时任务 |

### 8.9 元数据与辅助（7 个）

| 工具名 | 类名 | 源文件 | 只读 | 说明 |
|--------|------|--------|------|------|
| `skill` | `SkillTool` | `skill_tool.py` | Yes | 读取技能（Skill）内容 |
| `config` | `ConfigTool` | `config_tool.py` | No | 读写配置 |
| `brief` | `BriefTool` | `brief_tool.py` | Yes | 文本截断/缩短 |
| `sleep` | `SleepTool` | `sleep_tool.py` | Yes | 暂停执行（0-30 秒） |
| `ask_user_question` | `AskUserQuestionTool` | `ask_user_question_tool.py` | Yes | 向用户提问并获取回答 |
| `todo_write` | `TodoWriteTool` | `todo_write_tool.py` | No | 写入 TODO 清单文件 |
| `notebook_edit` | `NotebookEditTool` | `notebook_edit_tool.py` | No | 编辑 Jupyter Notebook 单元格 |

---

## 9. is_read_only 的设计意义 -- 与权限系统的协作

`is_read_only()` 不是孤立的标记 -- 它是工具系统与权限系统之间的桥梁。

### 9.1 权限检查流程

> 源文件：`src/openharness/permissions/checker.py`

```python
class PermissionChecker:
    def evaluate(
        self,
        tool_name: str,
        *,
        is_read_only: bool,
        file_path: str | None = None,
        command: str | None = None,
    ) -> PermissionDecision:
        # 1. 显式拒绝列表
        if tool_name in self._settings.denied_tools:
            return PermissionDecision(allowed=False, reason="...")

        # 2. 显式允许列表
        if tool_name in self._settings.allowed_tools:
            return PermissionDecision(allowed=True)

        # 3. 路径规则（允许/拒绝特定路径模式）
        if file_path and self._path_rules:
            for rule in self._path_rules:
                if fnmatch.fnmatch(file_path, rule.pattern):
                    if not rule.allow:
                        return PermissionDecision(allowed=False, ...)

        # 4. 命令拒绝模式
        if command:
            for pattern in self._settings.denied_commands:
                if fnmatch.fnmatch(command, pattern):
                    return PermissionDecision(allowed=False, ...)

        # 5. FULL_AUTO 模式：全部放行
        if self._settings.mode == PermissionMode.FULL_AUTO:
            return PermissionDecision(allowed=True)

        # 6. 只读工具：在所有非 FULL_AUTO 模式下自动放行
        if is_read_only:
            return PermissionDecision(allowed=True, reason="read-only tools are allowed")

        # 7. PLAN 模式：阻止所有写操作
        if self._settings.mode == PermissionMode.PLAN:
            return PermissionDecision(allowed=False,
                reason="Plan mode blocks mutating tools until the user exits plan mode")

        # 8. DEFAULT 模式：写操作需要用户确认
        return PermissionDecision(allowed=False, requires_confirmation=True,
            reason="Mutating tools require user confirmation in default mode")
```

### 9.2 三种权限模式

> 源文件：`src/openharness/permissions/modes.py`

```python
class PermissionMode(str, Enum):
    DEFAULT = "default"       # 写操作需用户确认
    PLAN = "plan"             # 只允许读操作（规划模式）
    FULL_AUTO = "full_auto"   # 一切自动放行
```

### 9.3 具体例子

**场景 1：Agent 想读一个文件**

```
工具：read_file
is_read_only() -> True

权限检查结果：
  - 不在拒绝列表 -> 继续
  - 不在允许列表 -> 继续
  - 没有路径规则冲突 -> 继续
  - 不是 FULL_AUTO -> 继续
  - is_read_only=True -> 直接放行！

结果：无需用户确认，立即执行
```

**场景 2：Agent 想编辑一个文件（DEFAULT 模式）**

```
工具：edit_file
is_read_only() -> False

权限检查结果：
  - 不在拒绝列表 -> 继续
  - 不在允许列表 -> 继续
  - 没有路径规则冲突 -> 继续
  - 不是 FULL_AUTO -> 继续
  - is_read_only=False -> 继续检查
  - 不是 PLAN 模式 -> 继续
  - DEFAULT 模式 + 写操作 -> requires_confirmation=True

结果：弹出确认提示，用户批准后才执行
```

**场景 3：Agent 想跑 shell 命令（PLAN 模式）**

```
工具：bash
is_read_only() -> False

权限检查结果：
  - 不在拒绝/允许列表 -> 继续
  - PLAN 模式 + 写操作 -> 直接拒绝！

结果：被阻止，返回错误信息给模型
```

**设计洞察**：`is_read_only` 的核心价值在于**零摩擦**。读操作是安全的，不需要打断用户；写操作有风险，需要确认或阻止。这个二元分类使得权限系统既安全又不烦人。

---

## 10. MCP 工具适配器：动态扩展外部工具

> 源文件：`src/openharness/tools/mcp_tool.py`

MCP（Model Context Protocol）工具适配器是工具系统中最有设计感的部分之一。它允许 OpenHarness 动态集成外部工具，而无需为每个外部工具写专门的代码。

### 10.1 核心设计

```python
class McpToolAdapter(BaseTool):
    """Expose one MCP tool as a normal OpenHarness tool."""

    def __init__(self, manager: McpClientManager, tool_info: McpToolInfo) -> None:
        self._manager = manager
        self._tool_info = tool_info
        # 命名规则：mcp__服务器名__工具名
        server_segment = _sanitize_tool_segment(tool_info.server_name)
        tool_segment = _sanitize_tool_segment(tool_info.name)
        self.name = f"mcp__{server_segment}__{tool_segment}"
        self.description = tool_info.description or f"MCP tool {tool_info.name}"
        # 动态生成 Pydantic 输入模型
        self.input_model = _input_model_from_schema(self.name, tool_info.input_schema)
```

### 10.2 动态输入模型生成

```python
def _input_model_from_schema(tool_name: str, schema: dict[str, object]) -> type[BaseModel]:
    properties = schema.get("properties", {})
    if not isinstance(properties, dict):
        return create_model(f"{tool_name.title()}Input")

    fields = {}
    required = set(schema.get("required", []))
    for key in properties:
        default = ... if key in required else None
        fields[key] = (object | None, Field(default=default))
    return create_model(f"{tool_name.title().replace('-', '_')}Input", **fields)
```

这里使用了 Pydantic 的 `create_model()` 函数 -- **在运行时动态创建模型类**。它从 MCP 服务器提供的 JSON Schema 中提取字段定义，然后构造一个对应的 Pydantic 模型。

### 10.3 为什么这很重要

MCP 适配器展示了 OpenHarness 工具架构的**开放性**：

1. **统一接口**：外部工具和内置工具对引擎来说是完全一样的 `BaseTool` 实例
2. **动态注册**：MCP 工具在运行时被发现和注册，不需要修改代码
3. **命名隔离**：`mcp__服务器名__工具名` 的命名空间避免了冲突

这意味着，只要一个服务实现了 MCP 协议，它就能被 OpenHarness 透明地使用。

---

## 11. 实战练习：编写自定义工具

### 11.1 完整的"天气预报查询"工具

假设我们要为 OpenHarness 添加一个天气查询工具。以下是完整实现：

```python
"""
自定义工具示例：天气预报查询。

文件路径：src/openharness/tools/weather_tool.py
"""

from __future__ import annotations

from pydantic import BaseModel, Field
import httpx

from openharness.tools.base import BaseTool, ToolExecutionContext, ToolResult


# ---- 第一步：定义输入模型 ----

class WeatherToolInput(BaseModel):
    """查询天气所需的参数。"""

    city: str = Field(
        description="城市名称，例如 'Beijing' 或 'Shanghai'"
    )
    days: int = Field(
        default=1,
        ge=1,
        le=7,
        description="预报天数，1-7 天，默认 1 天",
    )


# ---- 第二步：继承 BaseTool 并实现 ----

class WeatherTool(BaseTool):
    """查询天气预报。"""

    # 2a. 工具名（唯一标识）
    name = "weather"

    # 2b. 工具描述（模型看到这个来决定是否调用）
    description = (
        "Query weather forecast for a given city. "
        "Returns temperature, humidity, and conditions."
    )

    # 2c. 关联输入模型
    input_model = WeatherToolInput

    # 2d. 标记为只读（不修改任何文件或状态）
    def is_read_only(self, arguments: WeatherToolInput) -> bool:
        del arguments
        return True

    # 2e. 实现核心执行逻辑
    async def execute(
        self,
        arguments: WeatherToolInput,
        context: ToolExecutionContext,
    ) -> ToolResult:
        del context  # 这个工具不需要工作目录

        # 调用 wttr.in 的简化 JSON API
        try:
            async with httpx.AsyncClient(timeout=10.0) as client:
                response = await client.get(
                    "https://wttr.in/" + arguments.city,
                    params={"format": "j1"},
                    headers={"User-Agent": "OpenHarness/0.1"},
                )
                response.raise_for_status()
        except httpx.HTTPError as exc:
            return ToolResult(output=f"Weather query failed: {exc}", is_error=True)

        data = response.json()
        current = data.get("current_condition", [{}])[0]

        lines = [
            f"Weather for {arguments.city}:",
            f"  Temperature: {current.get('temp_C', '?')}C / {current.get('temp_F', '?')}F",
            f"  Humidity: {current.get('humidity', '?')}%",
            f"  Conditions: {current.get('weatherDesc', [{}])[0].get('value', '?')}",
            f"  Wind: {current.get('windspeedKmph', '?')} km/h",
        ]
        return ToolResult(output="\n".join(lines))


# ---- 第三步：注册到 ToolRegistry ----
# 在 src/openharness/tools/__init__.py 中添加：
#
#   from openharness.tools.weather_tool import WeatherTool
#
# 然后在 create_default_tool_registry() 的 for 循环中加入：
#
#   WeatherTool(),
#
# 就这样！重启后模型就能使用 weather 工具了。
```

### 11.2 开发自定义工具的检查清单

| 步骤 | 做什么 | 为什么 |
|------|--------|--------|
| 1. 定义输入模型 | 创建 `BaseModel` 子类，用 `Field(description=...)` 描述每个字段 | 模型需要理解每个参数的含义才能正确传参 |
| 2. 添加约束 | 用 `ge`/`le`/`min_length` 等限制参数范围 | 防止模型传不合理值（如 timeout=0） |
| 3. 继承 BaseTool | 设置 name、description、input_model | 注册表和 API Schema 的基础 |
| 4. 实现 execute() | 异步方法，返回 ToolResult | 核心业务逻辑 |
| 5. 覆写 is_read_only() | 如果是只读操作就返回 True | 免权限确认，提升体验 |
| 6. 注册 | 在 `__init__.py` 中 import 并加入注册列表 | 让引擎能找到你的工具 |

### 11.3 几个设计建议

**1. description 要写给模型看**

模型看到的是 `description` 一句话加上 `input_schema` 里的字段描述。不要写人读的"长篇文档"，要写让模型能快速判断"这个工具适不适合当前任务"的短句。

**2. 输出要精炼**

`ToolResult.output` 的内容会被完整送回 LLM 的上下文窗口。输出越长，消耗的 token 越多。保持输出简洁、结构化。如果结果可能很长，加上截断保护（如 `BashTool` 的 12000 字符上限）。

**3. 错误要明确**

返回 `ToolResult(output="...", is_error=True)` 时，`output` 应该包含足够的上下文让模型理解问题并重试。例如 "File not found: /path/to/file" 比 "Error" 有用得多。

**4. 异步优先**

`execute()` 是 `async` 的。即使你的工具不需要异步操作（如纯计算），也应该用 `async def` 保持接口一致。如果有 I/O（网络、文件、子进程），一定要用异步版本（`httpx.AsyncClient`、`asyncio.create_subprocess_exec` 等）。

---

## 总结

OpenHarness 的工具系统围绕四个核心抽象展开：

1. **`BaseTool`**：定义了工具的契约 -- 名称、描述、输入模型、执行方法、只读判断、API Schema 生成
2. **`ToolResult`**：统一的返回格式 -- 输出文本 + 错误标记 + 元数据
3. **`ToolExecutionContext`**：执行上下文 -- 工作目录 + 共享元数据
4. **`ToolRegistry`**：注册表 -- 管理工具的查找、列举和 Schema 生成

Pydantic 在其中扮演了"胶水"的角色：同一份模型定义既服务校验（防御模型输出不合法参数），也服务文档（生成模型能理解的参数描述）。

`is_read_only()` 是工具系统与权限系统之间的桥梁。它让读操作零摩擦通过，同时确保写操作需要用户确认或被阻止。

MCP 适配器展示了系统的开放性：外部工具通过统一的 `BaseTool` 接口被透明集成，实现了真正的插件化扩展。

掌握了这些，你不仅能理解 OpenHarness 的每一个内置工具是怎么工作的，还能根据自己的需求编写全新的工具。
