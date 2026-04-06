# #03 Agent Loop 深度剖析

> 逐行解读 OpenHarness 的核心循环——这是整个系统的心脏，理解了它就理解了 Agent 的本质。
> 所有内容基于 OpenHarness v0.1.1 源码校准。

---

## 1. 循环的本质：一句话概括

**Agent Loop 就是：调用模型 → 解析工具调用 → 执行工具 → 把结果喂回模型 → 重复。**

模型决定"做什么"，循环决定"怎么做"。这个简单模式重复执行，直到模型认为任务完成。

---

## 2. run_query() 逐行解读

文件：`src/openharness/engine/query.py`

### 2.1 函数签名

```python
async def run_query(
    context: QueryContext,          # 所有依赖打包在这里
    messages: list[ConversationMessage],  # 对话历史（可变，循环中追加）
) -> AsyncIterator[tuple[StreamEvent, UsageSnapshot | None]]:
    """运行对话循环，直到模型停止请求工具。"""
```

**关键设计**：
- `messages` 是**可变列表**——循环中直接追加，不需要返回新列表
- 返回 `AsyncIterator`——流式输出，调用者可以实时处理事件
- 返回 `(StreamEvent, UsageSnapshot | None)` 元组——事件伴随可选的计费信息

### 2.2 QueryContext 数据包

```python
@dataclass
class QueryContext:
    api_client: SupportsStreamingMessages      # LLM API 客户端
    tool_registry: ToolRegistry               # 工具注册表
    permission_checker: PermissionChecker     # 权限检查器
    cwd: Path                                  # 当前工作目录
    model: str                                 # 模型名称
    system_prompt: str                         # 系统提示
    max_tokens: int                            # 最大 Token 数
    permission_prompt: PermissionPrompt | None  # 权限确认回调
    ask_user_prompt: AskUserPrompt | None       # 用户询问回调
    max_turns: int = 8                         # 最大循环轮次（默认 8）
    hook_executor: HookExecutor | None          # Hook 执行器
    tool_metadata: dict[str, object] | None     # 额外工具元数据
```

**设计洞察：** 所有依赖通过一个数据包传递，而不是散落在函数参数中。这使得添加新依赖时只需修改 `QueryContext`，不影响函数签名。

### 2.3 外层循环：Turn（轮次）

```python
for _ in range(context.max_turns):  # 最多循环 8 次
```

每一轮循环就是一个 **Turn**：模型调用 → 工具执行 → 结果回传。

```
Turn 1: 用户说"读取 main.py"
  → 模型调用 file_read 工具 → 得到文件内容 → 回传给模型
Turn 2: 模型看到文件内容，总结代码
  → 模型直接输出文本 → 无工具调用 → 循环结束
```

### 2.4 调用 LLM API（流式）

```python
final_message: ConversationMessage | None = None
usage = UsageSnapshot()

async for event in context.api_client.stream_message(
    ApiMessageRequest(
        model=context.model,
        messages=messages,                           # 完整对话历史
        system_prompt=context.system_prompt,          # 系统提示
        max_tokens=context.max_tokens,                # 最大 Token
        tools=context.tool_registry.to_api_schema(),  # 所有工具的 JSON Schema
    )
):
```

**每次 API 调用都发送：**
1. 完整对话历史（包括之前所有 Turn 的消息）
2. 系统提示（不变的"人格"定义 + 动态注入的上下文）
3. 所有工具定义（告诉模型"你可以调用这些工具"）

### 2.5 流式事件处理

```python
    if isinstance(event, ApiTextDeltaEvent):
        yield AssistantTextDelta(text=event.text), None
        continue

    if isinstance(event, ApiMessageCompleteEvent):
        final_message = event.message
        usage = event.usage
```

API 流式返回两种事件：
- `ApiTextDeltaEvent` — 模型正在生成文字，逐字输出
- `ApiMessageCompleteEvent` — 模型完成生成，得到完整消息和 Token 用量

### 2.6 安全检查

```python
if final_message is None:
    raise RuntimeError("Model stream finished without a final message")
```

如果流式结束但没有完整消息，说明出了问题（API 错误等）。

### 2.7 追加消息到历史

```python
messages.append(final_message)
yield AssistantTurnComplete(message=final_message, usage=usage), usage
```

**这一步至关重要**：模型回复被追加到 `messages` 中，成为对话历史的一部分。下次循环时，模型会看到这条回复。

### 2.8 终止条件判断

```python
if not final_message.tool_uses:
    return  # 模型没有请求工具 → 任务完成，循环结束！
```

**这是循环的核心终止条件**：
- 模型回复中**包含** `ToolUseBlock` → 继续循环
- 模型回复中**没有** `ToolUseBlock` → 任务完成，退出

### 2.9 单工具 vs 多工具执行

```python
tool_calls = final_message.tool_uses

if len(tool_calls) == 1:
    # 单工具：顺序执行，立即返回事件
    tc = tool_calls[0]
    yield ToolExecutionStarted(tool_name=tc.name, tool_input=tc.input), None
    result = await _execute_tool_call(context, tc.name, tc.id, tc.input)
    yield ToolExecutionCompleted(tool_name=tc.name, output=result.content, is_error=result.is_error), None
    tool_results = [result]

else:
    # 多工具：并行执行
    for tc in tool_calls:
        yield ToolExecutionStarted(tool_name=tc.name, tool_input=tc.input), None

    async def _run(tc):
        return await _execute_tool_call(context, tc.name, tc.id, tc.input)

    results = await asyncio.gather(*[_run(tc) for tc in tool_calls])
    tool_results = list(results)

    for tc, result in zip(tool_calls, tool_results):
        yield ToolExecutionCompleted(tool_name=tc.name, output=result.content, is_error=result.is_error), None
```

**为什么设计成两种模式？**

| 模式 | 事件时机 | 适用场景 |
|------|---------|---------|
| 单工具顺序 | 每个工具完成立即 yield | UI 实时反馈"正在执行..." |
| 多工具并行 | 全部完成后统一 yield | `asyncio.gather()` 并行，节省时间 |

### 2.10 工具结果回传

```python
messages.append(ConversationMessage(role="user", content=tool_results))
# → 继续下一次 for 循环
```

工具结果以 `user` 角色的消息追加——这是 Anthropic API 的约定。

### 2.11 超出最大轮次

```python
raise RuntimeError(f"Exceeded maximum turn limit ({context.max_turns})")
```

如果循环了 `max_turns` 次仍未结束，抛出异常防止无限循环。

---

## 3. _execute_tool_call()：7 步管线详解

文件：`src/openharness/engine/query.py:_execute_tool_call()`

这是单个工具从"模型请求"到"返回结果"的完整管线：

### 步骤 1: PreToolUse Hook

```python
if context.hook_executor is not None:
    pre_hooks = await context.hook_executor.execute(
        HookEvent.PRE_TOOL_USE,
        {"tool_name": tool_name, "tool_input": tool_input, "event": HookEvent.PRE_TOOL_USE.value},
    )
    if pre_hooks.blocked:
        return ToolResultBlock(
            tool_use_id=tool_use_id,
            content=pre_hooks.reason or f"pre_tool_use hook blocked {tool_name}",
            is_error=True,
        )
```

**作用**：在工具执行前，运行所有注册的 PreToolUse Hook。如果任一 Hook 返回"阻断"，直接返回错误结果，工具不会执行。

**实际应用**：安全检查、审计日志、条件拦截。

### 步骤 2: 查找工具

```python
tool = context.tool_registry.get(tool_name)
if tool is None:
    return ToolResultBlock(
        tool_use_id=tool_use_id,
        content=f"Unknown tool: {tool_name}",
        is_error=True,
    )
```

**作用**：从 ToolRegistry 中按名称查找工具实例。如果模型调用了一个不存在的工具，返回错误。

### 步骤 3: 输入校验（Pydantic）

```python
try:
    parsed_input = tool.input_model.model_validate(tool_input)
except Exception as exc:
    return ToolResultBlock(
        tool_use_id=tool_use_id,
        content=f"Invalid input for {tool_name}: {exc}",
        is_error=True,
    )
```

**作用**：用 Pydantic 校验模型生成的参数。LLM 可能生成不合法的参数（类型错误、缺少必填字段），这里捕获并返回友好的错误信息。

### 步骤 4: 权限检查

```python
decision = context.permission_checker.evaluate(
    tool_name,
    is_read_only=tool.is_read_only(parsed_input),
    file_path=_file_path,
    command=_command,
)
if not decision.allowed:
    if decision.requires_confirmation and context.permission_prompt is not None:
        confirmed = await context.permission_prompt(tool_name, decision.reason)
        if not confirmed:
            return ToolResultBlock(content=f"Permission denied for {tool_name}", is_error=True)
    else:
        return ToolResultBlock(content=decision.reason, is_error=True)
```

**作用**：根据权限模式（Default/Plan/Auto）决定是否允许执行。需要确认的工具会调用 `permission_prompt` 回调，弹出交互式确认对话框。

### 步骤 5: 执行工具

```python
result = await tool.execute(
    parsed_input,
    ToolExecutionContext(
        cwd=context.cwd,
        metadata={
            "tool_registry": context.tool_registry,
            "ask_user_prompt": context.ask_user_prompt,
            **(context.tool_metadata or {}),
        },
    ),
)
```

**作用**：调用工具的 `execute()` 方法，传入校验后的参数和执行上下文。上下文中包含 `tool_registry`（工具间互相调用）和 `ask_user_prompt`（工具可以询问用户）。

### 步骤 6: PostToolUse Hook

```python
if context.hook_executor is not None:
    await context.hook_executor.execute(
        HookEvent.POST_TOOL_USE,
        {
            "tool_name": tool_name,
            "tool_input": tool_input,
            "tool_output": tool_result.content,
            "tool_is_error": tool_result.is_error,
            "event": HookEvent.POST_TOOL_USE.value,
        },
    )
```

**作用**：工具执行后触发 PostToolUse Hook。注意：Post Hook 不能阻断（只是通知），用于审计日志、结果记录等。

### 步骤 7: 返回结果

```python
return ToolResultBlock(
    tool_use_id=tool_use_id,
    content=result.output,
    is_error=result.is_error,
)
```

### 7 步管线流程图

```
ToolUseBlock(name="bash", input={"command": "ls"})
  │
  ▼ Step 1: PreToolUse Hook
  │  → Hook 检查：是否阻断？
  │     阻断 → return 错误结果
  │
  ▼ Step 2: 查找工具
  │  → registry.get("bash") → BashTool 实例
  │     None → return "Unknown tool"
  │
  ▼ Step 3: 输入校验
  │  → BashToolInput.model_validate({"command": "ls"})
  │     失败 → return "Invalid input"
  │
  ▼ Step 4: 权限检查
  │  → PermissionChecker.evaluate("bash", is_read_only=False)
  │     → DEFAULT 模式 → requires_confirmation=True
  │     → 弹窗询问用户 → 用户拒绝 → return "Permission denied"
  │
  ▼ Step 5: 执行工具
  │  → BashTool.execute(BashToolInput(command="ls"), context)
  │  → 返回 ToolResult(output="file1.py\nfile2.py\n...")
  │
  ▼ Step 6: PostToolUse Hook
  │  → 通知所有注册的 Post Hook
  │
  ▼ Step 7: 返回 ToolResultBlock
     → content="file1.py\nfile2.py\n..."
     → is_error=False
```

---

## 4. QueryEngine：有状态的循环封装

文件：`src/openharness/engine/query_engine.py`

`QueryEngine` 在 `run_query()` 之上添加了**状态管理**：

```python
class QueryEngine:
    def __init__(self, *, api_client, tool_registry, permission_checker,
                 cwd, model, system_prompt, max_tokens=4096, ...):
        self._api_client = api_client
        self._tool_registry = tool_registry
        self._permission_checker = permission_checker
        self._model = model
        self._system_prompt = system_prompt
        self._messages: list[ConversationMessage] = []  # 对话历史
        self._cost_tracker = CostTracker()               # 计费追踪
```

### 4.1 核心方法 submit_message()

```python
async def submit_message(self, prompt: str) -> AsyncIterator[StreamEvent]:
    # 1. 创建用户消息并追加到历史
    self._messages.append(ConversationMessage.from_user_text(prompt))

    # 2. 打包所有依赖到 QueryContext
    context = QueryContext(
        api_client=self._api_client,
        tool_registry=self._tool_registry,
        permission_checker=self._permission_checker,
        ...
    )

    # 3. 运行循环
    async for event, usage in run_query(context, self._messages):
        if usage is not None:
            self._cost_tracker.add(usage)  # 每个 Turn 完成后累加计费
        yield event
```

### 4.2 运行时更新方法

| 方法 | 作用 | 使用场景 |
|------|------|---------|
| `set_system_prompt(prompt)` | 更新系统提示 | 每次用户输入时刷新上下文 |
| `set_model(model)` | 切换模型 | `/model opus` 命令 |
| `set_permission_checker(checker)` | 更新权限检查器 | `/permissions` 命令 |
| `load_messages(messages)` | 恢复对话历史 | `/resume` 恢复会话 |
| `clear()` | 清空历史和计费 | `/clear` 命令 |

---

## 5. 循环终止条件总结

```
┌─────────────────────────────────────────┐
│           run_query() 循环              │
│                                         │
│  终止条件 1: 模型不调用工具              │
│    if not final_message.tool_uses:      │
│        return  ← 正常完成              │
│                                         │
│  终止条件 2: 达到最大轮次               │
│    for _ in range(max_turns):           │
│    ...                                  │
│    raise RuntimeError() ← 异常终止      │
│                                         │
│  终止条件 3: API 返回无完整消息          │
│    if final_message is None:            │
│        raise RuntimeError() ← 异常终止  │
└─────────────────────────────────────────┘
```

| 条件 | 类型 | 默认值 | 含义 |
|------|------|--------|------|
| `tool_uses` 为空 | 正常 | — | 模型认为任务完成 |
| `max_turns` 达到 | 异常 | 8（print模式）/ 200（交互模式） | 防止无限循环 |
| `final_message` 为 None | 异常 | — | API 流式异常 |

---

## 6. 设计模式分析

### 6.1 观察者模式（StreamEvent）

```
run_query() yield 事件 → UI 订阅事件 → 渲染到终端
```

`run_query()` 不关心谁消费事件——它只负责 yield。UI 层（TUI、print mode、headless）各自以不同方式处理相同的事件流。

### 6.2 策略模式（PermissionChecker）

```python
decision = context.permission_checker.evaluate(tool_name, ...)
```

`PermissionChecker` 是一个可替换的策略。不同的权限模式（Default/Plan/Auto）通过同一个接口 `evaluate()` 提供不同的行为。`QueryEngine` 不需要知道具体是哪种模式。

### 6.3 中介者模式（ToolRegistry）

```
Agent Loop → ToolRegistry.get(name) → 返回工具实例
```

循环不需要知道有哪些工具——它通过 `ToolRegistry` 这个中介者查找。新增或删除工具只需修改 Registry，不影响循环逻辑。

### 6.4 模板方法模式（BaseTool）

```python
class BaseTool(ABC):
    name: str
    description: str
    input_model: type[BaseModel]

    @abstractmethod
    async def execute(self, arguments: BaseModel, context: ToolExecutionContext) -> ToolResult:
        ...

    def is_read_only(self, arguments: BaseModel) -> bool:
        return False

    def to_api_schema(self) -> dict[str, Any]:
        return {"name": self.name, "description": self.description,
                "input_schema": self.input_model.model_json_schema()}
```

`BaseTool` 定义了工具的骨架（name/description/schema/execute），具体实现只需填充 `execute()` 方法。`to_api_schema()` 是模板方法——所有工具共享同一个序列化逻辑。

---

## 7. 一个完整 Turn 的时序图

```
时间 →  →  →  →  →  →  →  →  →  →  →  →  →  →  →  →
│
│  QueryEngine.submit_message("读取 main.py")
│    │
│    ├─ messages.append(user_message)
│    │
│    ├─ ─ ─ Turn 1 ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
│    │  │
│    │  ├─ api_client.stream_message(...)
│    │  │   ├─ yield TextDelta("让我")        → UI 显示
│    │  │   ├─ yield TextDelta("读取")        → UI 显示
│    │  │   └─ yield MessageComplete(
│    │  │        text="让我读取 main.py",
│    │  │        tool_uses=[{name:"file_read", input:{file_path:"main.py"}}])
│    │  │
│    │  ├─ yield TurnComplete(usage={in:500, out:50})
│    │  │
│    │  ├─ tool_uses 不为空 → 继续执行工具
│    │  │
│    │  ├─ yield ToolStarted("file_read", {file_path:"main.py"})
│    │  │
│    │  ├─ _execute_tool_call():
│    │  │   ├─ Step 1: PreHook → 通过
│    │  │   ├─ Step 2: registry.get("file_read") → FileReadTool
│    │  │   ├─ Step 3: model_validate({file_path:"main.py"}) → 通过
│    │  │   ├─ Step 4: permission → is_read_only=True → 通过
│    │  │   ├─ Step 5: execute() → "def main(): ..."
│    │  │   ├─ Step 6: PostHook → 通知
│    │  │   └─ Step 7: return ToolResultBlock(content="def main(): ...")
│    │  │
│    │  ├─ yield ToolCompleted("file_read", "def main(): ...", False)
│    │  │
│    │  └─ messages.append(user: [ToolResultBlock(...)])
│    │
│    ├─ ─ ─ Turn 2 ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
│    │  │
│    │  ├─ api_client.stream_message(...)
│    │  │   ├─ yield TextDelta("这个")       → UI 显示
│    │  │   ├─ yield TextDelta("文件...")     → UI 显示
│    │  │   └─ yield MessageComplete(
│    │  │        text="这个文件定义了main函数...",
│    │  │        tool_uses=[])  ← 没有工具调用！
│    │  │
│    │  ├─ yield TurnComplete(usage={in:1000, out:200})
│    │  │
│    │  └─ tool_uses 为空 → return（循环结束）
│    │
│    └─ 循环结束，submit_message() 返回
```

---

## 8. 思考题

### Q1：为什么 max_turns 在 print 模式和交互模式下默认值不同？

print 模式（`-p`）默认 max_turns 较小（如 8），因为它是"一次性"使用——用户输入一个提示，期望一个快速答案。

交互模式的 max_turns 可以很大（如 200），因为用户可能在多轮对话中持续工作，Agent 需要足够的轮次完成复杂任务。

### Q2：如果模型在一次回复中同时输出了文字和工具调用，会发生什么？

文字和工具调用都在同一个 `ConversationMessage` 中。文字部分通过 `AssistantTextDelta` 事件实时输出给用户，工具调用部分在 Turn 完成后执行。两者互不干扰。

### Q3：为什么 Pre Hook 可以阻断而 Post Hook 不行？

Pre Hook 在工具执行**前**运行，可以阻止不安全的操作发生。Post Hook 在工具执行**后**运行——操作已经完成了，阻断没有意义。Post Hook 的作用是通知（日志、分析），不是控制。

### Q4：如果把 `messages` 改为不可变（每次返回新列表），会有什么影响？

每次 Turn 都会创建新的消息列表副本，内存消耗翻倍。对于长对话（100+ 条消息），这会显著增加内存压力。OpenHarness 选择可变列表是为了性能——但也意味着调用者需要小心不要意外修改历史。

### Q5：如果所有工具都是 read-only，权限系统还有意义吗？

有意义。即使所有工具都是 read-only，仍然可能存在：
- 访问敏感文件（如密钥文件）的风险
- 执行耗时操作（如大范围搜索）的资源消耗
- 发送网络请求的隐私风险

`is_read_only` 只是权限决策的一个输入，不是唯一标准。

---

## 附录：代码引用校验清单

- [x] `src/openharness/engine/query.py` — run_query(), _execute_tool_call(), QueryContext, max_turns=8
- [x] `src/openharness/engine/query_engine.py` — QueryEngine, submit_message(), CostTracker
- [x] `src/openharness/engine/messages.py` — ConversationMessage, ToolUseBlock, ToolResultBlock
- [x] `src/openharness/engine/stream_events.py` — 4 种 StreamEvent 类型
- [x] `src/openharness/engine/cost_tracker.py` — CostTracker.add()
- [x] `src/openharness/tools/base.py` — BaseTool, ToolRegistry, ToolResult
- [x] `src/openharness/permissions/checker.py` — PermissionChecker.evaluate()
- [x] `src/openharness/hooks/executor.py` — HookExecutor.execute()
- [x] `src/openharness/hooks/events.py` — HookEvent 枚举
