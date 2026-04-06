# #02 数据流完整旅程：从用户输入到模型响应

> 追踪一条用户消息在 OpenHarness 内部的完整生命周期——它如何变成 API 请求、如何触发工具调用、如何返回最终答案。
> 所有内容基于 OpenHarness v0.1.1 源码校准。

---

## 1. 旅程概览

当你在 OpenHarness 中输入"帮我重构 main.py"后，数据经历以下旅程：

```
用户输入 "帮我重构 main.py"
  │
  ▼ ① 封装为 ConversationMessage
  │     engine/messages.py: ConversationMessage.from_user_text()
  │
  ▼ ② 追加到对话历史
  │     engine/query_engine.py: self._messages.append()
  │
  ▼ ③ 创建查询上下文 QueryContext
  │     engine/query_engine.py: QueryContext(...)
  │
  ▼ ④ 进入 Agent Loop 循环
  │     engine/query.py: run_query()
  │     │
  │     ├── ④a 调用 LLM API（流式）
  │     │     api_client.stream_message(request)
  │     │
  │     ├── ④b 收集完整响应
  │     │     ApiTextDeltaEvent → yield AssistantTextDelta
  │     │     ApiMessageCompleteEvent → 得到 final_message
  │     │
  │     ├── ④c 判断是否有工具调用
  │     │     没有 → return（结束循环）
  │     │     有 → 继续 ④d
  │     │
  │     ├── ④d 执行工具调用
  │     │     单工具：顺序执行
  │     │     多工具：asyncio.gather() 并行执行
  │     │     每个工具经过：Hook → 查找 → 校验 → 权限 → 执行 → Hook
  │     │
  │     └── ④e 工具结果追加到消息列表，回到 ④a
  │
  ▼ ⑤ 流式事件传递给 UI
  │     AssistantTextDelta → 实时显示文字
  │     ToolExecutionStarted → 显示"正在执行..."
  │     ToolExecutionCompleted → 显示工具结果
  │
  ▼ ⑥ 会话快照保存
       services/session_storage.py: save_session_snapshot()
```

---

## 2. 消息模型：Agent 的"语言"

### 2.1 三种内容块

OpenHarness 用 Pydantic 模型定义了三种内容块（`src/openharness/engine/messages.py`）：

```python
class TextBlock(BaseModel):
    """纯文本内容——模型的文字回复"""
    type: Literal["text"] = "text"
    text: str

class ToolUseBlock(BaseModel):
    """工具调用请求——模型说"我想调用某个工具" """
    type: Literal["tool_use"] = "tool_use"
    id: str = Field(default_factory=lambda: f"toolu_{uuid4().hex}")
    name: str        # 工具名称，如 "file_read"
    input: dict      # 工具参数，如 {"file_path": "/path/to/file"}

class ToolResultBlock(BaseModel):
    """工具执行结果——"工具执行完了，这是结果" """
    type: Literal["tool_result"] = "tool_result"
    tool_use_id: str  # 对应 ToolUseBlock 的 id
    content: str      # 工具返回的内容
    is_error: bool    # 是否出错
```

**为什么是这三种？** 因为 Anthropic Messages API 的消息格式就是这样设计的——一条消息可以同时包含文本和工具调用，它们都是 content 数组中的不同类型块。

### 2.2 消息模型

一条消息就是一个角色（user/assistant）+ 一组内容块：

```python
class ConversationMessage(BaseModel):
    role: Literal["user", "assistant"]
    content: list[ContentBlock] = []  # TextBlock | ToolUseBlock | ToolResultBlock
```

**关键方法：**

| 方法 | 作用 | 返回 |
|------|------|------|
| `from_user_text(text)` | 创建纯文本用户消息 | `ConversationMessage(role="user", content=[TextBlock(text=...)])` |
| `text` 属性 | 提取所有文本块 | `"hello world"` |
| `tool_uses` 属性 | 提取所有工具调用 | `[ToolUseBlock(...), ...]` |
| `to_api_param()` | 序列化为 API 格式 | `{"role": "...", "content": [...]}` |

### 2.3 一个完整的消息序列示例

假设用户输入"读取 main.py 并解释"：

```python
messages = [
    # ① 用户输入
    ConversationMessage(
        role="user",
        content=[TextBlock(text="读取 main.py 并解释")]
    ),
    # ② 模型回复（包含工具调用）
    ConversationMessage(
        role="assistant",
        content=[
            TextBlock(text="我来读取这个文件。"),
            ToolUseBlock(id="toolu_abc123", name="file_read",
                        input={"file_path": "main.py"})
        ]
    ),
    # ③ 工具结果（以 user 角色发送）
    ConversationMessage(
        role="user",
        content=[
            ToolResultBlock(tool_use_id="toolu_abc123",
                          content="def main():\n    print('hello')",
                          is_error=False)
        ]
    ),
    # ④ 模型最终回复
    ConversationMessage(
        role="assistant",
        content=[TextBlock(text="这个文件定义了一个 main 函数...")]
    ),
]
```

**注意第 ③ 步**：工具结果以 `user` 角色发送——这是 Anthropic API 的约定，不是 OpenHarness 的设计选择。

---

## 3. 流式事件体系：Agent 的"心跳"

### 3.1 四种流式事件

定义在 `src/openharness/engine/stream_events.py`：

```python
@dataclass(frozen=True)
class AssistantTextDelta:
    """模型正在生成文字（逐字输出）"""
    text: str

@dataclass(frozen=True)
class AssistantTurnComplete:
    """模型完成了一轮回复"""
    message: ConversationMessage
    usage: UsageSnapshot

@dataclass(frozen=True)
class ToolExecutionStarted:
    """引擎即将执行一个工具"""
    tool_name: str
    tool_input: dict[str, Any]

@dataclass(frozen=True)
class ToolExecutionCompleted:
    """工具执行完毕"""
    tool_name: str
    output: str
    is_error: bool = False

# 联合类型
StreamEvent = AssistantTextDelta | AssistantTurnComplete | ToolExecutionStarted | ToolExecutionCompleted
```

### 3.2 事件触发时机

以一个"读取文件并总结"的请求为例：

```
时间线 →                                                         
────────────────────────────────────────────────────────────────
事件:    [TextDelta] [TextDelta] ... [TurnComplete]                
         "我来读取..."                         （模型决定调用工具）
                                             [ToolStarted(file_read)]
                                             [ToolCompleted(file_read)]
         [TextDelta] [TextDelta] ... [TurnComplete]
         "这个文件..."                         （最终回答）
```

### 3.3 事件如何被消费

在 `src/openharness/ui/app.py` 的 `run_print_mode()` 中：

```python
async def _render_event(event: StreamEvent):
    if isinstance(event, AssistantTextDelta):
        sys.stdout.write(event.text)      # 实时打印文字
        sys.stdout.flush()

    elif isinstance(event, AssistantTurnComplete):
        sys.stdout.write("\n")            # 完成后换行

    elif isinstance(event, ToolExecutionStarted):
        # stream-json 模式输出工具开始事件
        print(json.dumps({"type": "tool_started", ...}))

    elif isinstance(event, ToolExecutionCompleted):
        # stream-json 模式输出工具完成事件
        print(json.dumps({"type": "tool_completed", ...}))
```

在交互式 TUI 中，React 前端通过 WebSocket 接收这些事件并渲染到终端。

---

## 4. QueryEngine：引擎的状态管理

### 4.1 核心结构

`src/openharness/engine/query_engine.py` 中的 `QueryEngine` 是对 Agent Loop 的有状态封装：

```python
class QueryEngine:
    """持有对话历史和工具感知的模型循环。"""

    def __init__(self, *, api_client, tool_registry, permission_checker,
                 cwd, model, system_prompt, max_tokens=4096,
                 permission_prompt=None, ask_user_prompt=None,
                 hook_executor=None, tool_metadata=None):
        self._api_client = api_client           # LLM API 客户端
        self._tool_registry = tool_registry     # 工具注册表
        self._permission_checker = permission_checker  # 权限检查器
        self._model = model                     # 模型名称
        self._system_prompt = system_prompt     # 系统提示
        self._messages: list[ConversationMessage] = []  # 对话历史
        self._cost_tracker = CostTracker()      # 计费追踪
```

### 4.2 核心方法：submit_message()

```python
async def submit_message(self, prompt: str) -> AsyncIterator[StreamEvent]:
    """追加用户消息，执行查询循环，流式返回事件。"""

    # 1. 创建用户消息并追加到历史
    self._messages.append(ConversationMessage.from_user_text(prompt))

    # 2. 打包查询上下文
    context = QueryContext(
        api_client=self._api_client,
        tool_registry=self._tool_registry,
        permission_checker=self._permission_checker,
        model=self._model,
        system_prompt=self._system_prompt,
        # ... 所有依赖
    )

    # 3. 运行循环，流式返回事件
    async for event, usage in run_query(context, self._messages):
        if usage is not None:
            self._cost_tracker.add(usage)  # 累计计费
        yield event
```

### 4.3 QueryEngine 的管理方法

| 方法 | 作用 |
|------|------|
| `submit_message(prompt)` | 提交用户消息，执行循环 |
| `clear()` | 清空对话历史和计费 |
| `set_system_prompt(prompt)` | 更新系统提示 |
| `set_model(model)` | 切换模型 |
| `load_messages(messages)` | 恢复对话历史（用于 /resume） |
| `messages` 属性 | 获取当前对话历史 |
| `total_usage` 属性 | 获取累计 Token 用量 |

---

## 5. run_query()：循环的真正实现

`src/openharness/engine/query.py` 中的 `run_query()` 是整个 OpenHarness 的心脏。

### 5.1 完整代码解读（带注释）

```python
async def run_query(
    context: QueryContext,
    messages: list[ConversationMessage],
) -> AsyncIterator[tuple[StreamEvent, UsageSnapshot | None]]:
    """运行对话循环，直到模型停止请求工具。"""

    # ====== 外层循环：一个 Turn（轮次） ======
    for _ in range(context.max_turns):  # 最多循环 max_turns 次（默认 8）

        final_message = None
        usage = UsageSnapshot()

        # ------ 5a: 调用 LLM API（流式） ------
        async for event in context.api_client.stream_message(
            ApiMessageRequest(
                model=context.model,
                messages=messages,              # 完整对话历史
                system_prompt=context.system_prompt,
                max_tokens=context.max_tokens,
                tools=context.tool_registry.to_api_schema(),  # 所有工具的 JSON Schema
            )
        ):
            if isinstance(event, ApiTextDeltaEvent):
                # 模型正在生成文字 → 流式传递给 UI
                yield AssistantTextDelta(text=event.text), None
                continue

            if isinstance(event, ApiMessageCompleteEvent):
                # 模型完成生成 → 得到完整消息
                final_message = event.message
                usage = event.usage

        # 安全检查
        if final_message is None:
            raise RuntimeError("Model stream finished without a final message")

        # ------ 5b: 将模型回复追加到历史 ------
        messages.append(final_message)
        yield AssistantTurnComplete(message=final_message, usage=usage), usage

        # ------ 5c: 检查是否需要调用工具 ------
        if not final_message.tool_uses:
            return  # 模型没有请求工具 → 循环结束，任务完成！

        # ------ 5d: 执行工具调用 ------
        tool_calls = final_message.tool_uses

        if len(tool_calls) == 1:
            # 单工具：顺序执行，立即返回事件
            tc = tool_calls[0]
            yield ToolExecutionStarted(tool_name=tc.name, tool_input=tc.input), None
            result = await _execute_tool_call(context, tc.name, tc.id, tc.input)
            yield ToolExecutionCompleted(tool_name=tc.name, output=result.content, is_error=result.is_error), None
            tool_results = [result]

        else:
            # 多工具：并行执行，全部完成后统一返回事件
            for tc in tool_calls:
                yield ToolExecutionStarted(tool_name=tc.name, tool_input=tc.input), None

            results = await asyncio.gather(*[_run(tc) for tc in tool_calls])

            for tc, result in zip(tool_calls, results):
                yield ToolExecutionCompleted(tool_name=tc.name, output=result.content, is_error=result.is_error), None
            tool_results = list(results)

        # ------ 5e: 工具结果追加到历史，回到 5a ------
        messages.append(ConversationMessage(role="user", content=tool_results))
        # → 继续下一次 for 循环

    # 超过最大轮次限制
    raise RuntimeError(f"Exceeded maximum turn limit ({context.max_turns})")
```

### 5.2 循环的生命周期图

```
┌─────────────────────────────────────────────────────────┐
│                    run_query() 循环                      │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Turn 1                                         │   │
│  │  ┌──────────┐  ┌──────────────┐  ┌───────────┐ │   │
│  │  │ 调用 API │→│ 收到响应     │→│ 有工具？  │ │   │
│  │  │ (流式)   │  │ (final_msg)  │  │           │ │   │
│  │  └──────────┘  └──────────────┘  └─────┬─────┘ │   │
│  │                                        │ Yes    │   │
│  │  ┌─────────────────────────────────────▼─────┐ │   │
│  │  │ 执行工具 (Hook → 查找 → 校验 → 权限 → 执行) │ │   │
│  │  └───────────────────────────────────────┬───┘ │   │
│  │                                          │      │   │
│  └──────────────────────────────────────────┘      │   │
│       ↑                                    │        │   │
│       └────────── 回到 Turn 2 ─────────────┘        │   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Turn 2 (模型看到工具结果后继续)                  │   │
│  │  ... 同上 ...                                    │   │
│  │  有工具？→ No → return（循环结束）                │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### 5.3 为什么单工具和多工具处理方式不同？

- **单工具顺序执行**：可以立即 yield 事件，UI 实时反馈更快
- **多工具并行执行**：用 `asyncio.gather()` 同时执行所有工具，总耗时约等于最慢的那个，而非所有工具耗时之和

这是性能和实时性的权衡。

---

## 6. _execute_tool_call()：工具执行的 7 步管线

这是单个工具从"模型请求"到"返回结果"的完整路径：

```
步骤 1: PreToolUse Hook 检查
    │  被阻断 → 返回错误结果
    ▼
步骤 2: 查找工具
    │  未找到 → 返回 "Unknown tool"
    ▼
步骤 3: 输入校验 (Pydantic)
    │  校验失败 → 返回 "Invalid input"
    ▼
步骤 4: 权限检查
    │  被拒绝 → 返回 "Permission denied"
    │  需要确认 → 弹窗询问用户
    ▼
步骤 5: 执行工具
    │  tool.execute(parsed_input, context)
    ▼
步骤 6: PostToolUse Hook
    │  （仅通知，不阻断）
    ▼
步骤 7: 返回 ToolResultBlock
```

### 6.1 代码详解

```python
async def _execute_tool_call(context, tool_name, tool_use_id, tool_input):
    # --- 步骤 1: PreToolUse Hook ---
    if context.hook_executor is not None:
        pre_hooks = await context.hook_executor.execute(
            HookEvent.PRE_TOOL_USE,
            {"tool_name": tool_name, "tool_input": tool_input}
        )
        if pre_hooks.blocked:
            return ToolResultBlock(content=pre_hooks.reason, is_error=True)

    # --- 步骤 2: 查找工具 ---
    tool = context.tool_registry.get(tool_name)
    if tool is None:
        return ToolResultBlock(content=f"Unknown tool: {tool_name}", is_error=True)

    # --- 步骤 3: 输入校验 ---
    try:
        parsed_input = tool.input_model.model_validate(tool_input)
    except Exception as exc:
        return ToolResultBlock(content=f"Invalid input: {exc}", is_error=True)

    # --- 步骤 4: 权限检查 ---
    decision = context.permission_checker.evaluate(
        tool_name,
        is_read_only=tool.is_read_only(parsed_input),
        file_path=tool_input.get("file_path"),
        command=tool_input.get("command"),
    )
    if not decision.allowed:
        if decision.requires_confirmation and context.permission_prompt:
            confirmed = await context.permission_prompt(tool_name, decision.reason)
            if not confirmed:
                return ToolResultBlock(content="Permission denied", is_error=True)
        else:
            return ToolResultBlock(content=decision.reason, is_error=True)

    # --- 步骤 5: 执行工具 ---
    result = await tool.execute(parsed_input, ToolExecutionContext(cwd=context.cwd, ...))

    # --- 步骤 6: PostToolUse Hook ---
    if context.hook_executor is not None:
        await context.hook_executor.execute(
            HookEvent.POST_TOOL_USE,
            {"tool_name": tool_name, "tool_output": result.output, ...}
        )

    # --- 步骤 7: 返回结果 ---
    return ToolResultBlock(content=result.output, is_error=result.is_error)
```

---

## 7. Token 计费追踪

### 7.1 UsageSnapshot

```python
class UsageSnapshot:
    input_tokens: int = 0   # 输入 Token 数
    output_tokens: int = 0  # 输出 Token 数
```

### 7.2 CostTracker

```python
class CostTracker:
    """在会话生命周期内累积用量。"""

    def add(self, usage: UsageSnapshot):
        self._usage = UsageSnapshot(
            input_tokens=self._usage.input_tokens + usage.input_tokens,
            output_tokens=self._usage.output_tokens + usage.output_tokens,
        )

    @property
    def total(self) -> UsageSnapshot:
        return self._usage
```

每次 `run_query()` yield `AssistantTurnComplete` 事件时，`QueryEngine.submit_message()` 累加用量：

```python
# query_engine.py
async for event, usage in run_query(context, self._messages):
    if usage is not None:
        self._cost_tracker.add(usage)  # 每个 Turn 完成后累加
    yield event
```

---

## 8. 一个完整的请求-响应追踪

用户输入："在当前目录搜索所有 TODO 注释"

### Turn 1：模型决定使用 grep 工具

```python
# 用户消息
messages = [
    ConversationMessage(role="user", content=[
        TextBlock(text="在当前目录搜索所有 TODO 注释")
    ])
]

# API 返回（流式）
# → yield AssistantTextDelta("让我搜索...")

# final_message:
ConversationMessage(role="assistant", content=[
    TextBlock(text="让我搜索当前目录中的 TODO 注释。"),
    ToolUseBlock(id="toolu_001", name="grep",
                input={"pattern": "TODO", "path": "."})
])
# → yield AssistantTurnComplete

# → yield ToolExecutionStarted("grep", {"pattern": "TODO", "path": "."})

# 工具执行：Hook → 查找 grep 工具 → 校验输入 → 权限检查(read-only,通过) → 执行
# grep 工具搜索文件系统
# → yield ToolExecutionCompleted("grep", "main.py:42: # TODO: fix this\napp.py:15: # TODO: refactor", False)

# 追加工具结果
messages.append(ConversationMessage(role="user", content=[
    ToolResultBlock(tool_use_id="toolu_001",
                   content="main.py:42: # TODO: fix this\napp.py:15: # TODO: refactor")
]))
```

### Turn 2：模型总结结果

```python
# API 返回
# → yield AssistantTextDelta("我找到了 2 个 TODO 注释：\n\n")
# → yield AssistantTextDelta("1. **main.py:42** - fix this\n")
# → yield AssistantTextDelta("2. **app.py:15** - refactor\n")

# final_message:
ConversationMessage(role="assistant", content=[
    TextBlock(text="我找到了 2 个 TODO 注释：\n\n1. **main.py:42** - fix this\n2. **app.py:15** - refactor\n")
])

# tool_uses 为空 → 循环结束
```

### 消息列表最终状态

```python
messages = [
    # [0] user: "在当前目录搜索所有 TODO 注释"
    # [1] assistant: "让我搜索..." + ToolUseBlock(grep)
    # [2] user: ToolResultBlock(grep 结果)
    # [3] assistant: "我找到了 2 个 TODO 注释..."
]
```

---

## 9. 非交互模式的数据流

当使用 `oh -p "..."` 时，流程简化：

```
oh -p "Explain this codebase"
  │
  ▼
cli.py:main() → print_mode is not None
  │
  ▼
app.py:run_print_mode()
  │
  ├── build_runtime() → 组装 RuntimeBundle
  │     permission_prompt = lambda: True  (自动允许)
  │     ask_user_prompt = lambda: ""      (不询问)
  │
  ├── start_runtime() → 触发 SESSION_START Hook
  │
  └── handle_line(bundle, prompt)
        │
        ├── engine.submit_message(prompt)
        │     │
        │     └── run_query() → yield StreamEvent
        │           │
        │           └── _render_event()
        │                 ├── text 模式: stdout.write(text)
        │                 ├── json 模式: 最终输出 {"type":"result","text":"..."}
        │                 └── stream-json 模式: 逐行输出 JSON 事件
        │
        └── close_runtime() → 关闭 MCP，触发 SESSION_END Hook
```

**关键区别**：非交互模式下权限自动通过（`_noop_permission` 返回 `True`），不会有弹窗确认。

---

## 10. 关键设计洞察

### 10.1 消息是不可变的历史记录

`ConversationMessage` 一旦创建并追加到 `messages` 列表，就不应该被修改。每一轮 Turn 都是在**追加**新消息，而非修改旧消息。这使得对话历史成为一个可靠的审计日志。

### 10.2 流式是全局设计哲学

从 API 调用到 UI 渲染，整个管道都是流式的（`AsyncIterator`）。这意味着：
- 用户可以在模型生成时就看到文字输出
- 工具执行状态可以实时反馈
- Token 用量可以逐 Turn 累计

### 10.3 工具执行是可观测的

通过 Hook 系统，每次工具执行前后都会触发事件。这意味着你可以：
- 在执行前拦截不安全的操作
- 在执行后记录审计日志
- 向外部系统发送通知

### 10.4 消息列表是引擎的唯一状态

`QueryEngine` 的核心状态就是 `_messages` 列表。所有上下文都编码在消息中——系统提示是参数、工具定义是参数、记忆通过系统提示注入。这就是为什么恢复会话只需要 `load_messages()` 即可。

---

## 附录：代码引用校验清单

- [x] `src/openharness/engine/messages.py` — TextBlock, ToolUseBlock, ToolResultBlock, ConversationMessage
- [x] `src/openharness/engine/stream_events.py` — 4 种 StreamEvent 类型
- [x] `src/openharness/engine/query.py` — run_query(), _execute_tool_call(), QueryContext
- [x] `src/openharness/engine/query_engine.py` — QueryEngine.submit_message()
- [x] `src/openharness/engine/cost_tracker.py` — CostTracker.add()
- [x] `src/openharness/ui/app.py` — run_print_mode(), _render_event()
- [x] `src/openharness/ui/runtime.py` — handle_line(), build_runtime()
- [x] `src/openharness/api/usage.py` — UsageSnapshot 结构
