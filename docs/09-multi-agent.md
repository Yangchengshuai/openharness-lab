# #09 多 Agent 协调：从单兵作战到团队协作

> 理解 OpenHarness 如何让多个 AI Agent 协同工作——子 Agent 生成、任务调度、团队管理、进程隔离的全景解析。
> 所有内容基于 OpenHarness v0.1.1 源码校准。

---

## 1. 多 Agent 范式概览

你用 Claude Code 时，通常是一个 Agent 在干活：你说话，它执行。但随着任务变复杂——比如同时调研三个方向、边写代码边跑测试——单 Agent 就捉襟见肘了。

多 Agent 协作有三种基本范式：

| 范式 | 拓扑 | 特点 | 典型场景 |
|------|------|------|----------|
| **主从模式（Leader-Worker）** | 一对多 | 主 Agent 派发任务，子 Agent 执行后回报结果 | 并行调研、分工实现 |
| **对等模式（Peer-to-Peer）** | 网状 | Agent 之间直接通信，无中心节点 | 去中心化协商（少见） |
| **团队模式（Team/Swarm）** | 层级+消息 | Agent 加入团队，通过邮箱（Mailbox）异步通信 | 长时间协作、角色分工 |

OpenHarness **同时支持这三种范式**，但核心设计是主从模式，团队模式作为高级扩展。让我们深入代码看它是如何实现的。

```
主从模式（OpenHarness 的核心模式）:

  用户 ──→ 主 Agent（Coordinator）
               │
               ├──→ Worker A（子进程/进程内）
               ├──→ Worker B（子进程/进程内）
               └──→ Worker C（子进程/进程内）

团队模式（Swarm 扩展）:

  用户 ──→ 主 Agent（Leader）
               │  ← Mailbox（文件邮箱）→
               ├──→ Agent A@team1
               ├──→ Agent B@team1
               └──→ Agent C@team1
```

---

## 2. 子 Agent 生成：AgentTool 的全链路

子 Agent 的生成入口是 `AgentTool`——一个被注册为 `"agent"` 的工具。当主 Agent 决定需要子 Agent 帮忙时，它调用这个工具。

### 2.1 AgentTool 的参数定义

`src/openharness/tools/agent_tool.py:18-33`

```python
class AgentToolInput(BaseModel):
    description: str          # 任务简述
    prompt: str               # 完整的任务提示词
    subagent_type: str | None # Agent 类型（如 "general-purpose", "Explore", "worker"）
    model: str | None         # 模型覆盖
    command: str | None       # 自定义启动命令
    team: str | None          # 关联的团队名称
    mode: str = "local_agent" # 执行模式：local_agent / remote_agent / in_process_teammate
```

`mode` 参数是关键——它决定了子 Agent 以何种方式运行：

- `local_agent`：作为独立子进程运行，通过 stdin/stdout 通信
- `remote_agent`：远程 Agent（连接远程 API 端点）
- `in_process_teammate`：在当前进程内以 asyncio Task 运行

### 2.2 执行链路：从工具调用到子 Agent 启动

`src/openharness/tools/agent_tool.py:43-97` 的 `execute()` 方法展示了完整的决策链路：

```python
async def execute(self, arguments, context):
    # 1. 验证模式参数
    if arguments.mode not in {"local_agent", "remote_agent", "in_process_teammate"}:
        return ToolResult(output="Invalid mode...", is_error=True)

    # 2. 查找 Agent 定义（如果有 subagent_type）
    agent_def = None
    if arguments.subagent_type:
        agent_def = get_agent_definition(arguments.subagent_type)

    # 3. 通过 BackendRegistry 选择执行后端
    registry = get_backend_registry()
    executor = registry.get_executor("in_process")      # 优先 in_process
    # 或回退到 subprocess

    # 4. 构造 SpawnConfig 并启动
    config = TeammateSpawnConfig(name=..., prompt=..., ...)
    result = await executor.spawn(config)

    # 5. 如果指定了团队，注册到 TeamRegistry
    if arguments.team:
        get_team_registry().add_agent(arguments.team, result.task_id)
```

**核心洞察**：AgentTool 并不直接创建子进程。它通过 `BackendRegistry` 选择一个执行后端（`InProcessBackend` 或 `SubprocessBackend`），由后端负责具体的 spawn 操作。这种抽象使得切换执行策略不需要修改上层代码。

### 2.3 Agent 定义系统：子 Agent 的"人格档案"

每个子 Agent 都有一个 `AgentDefinition`，定义了它的能力边界和行为规范。

`src/openharness/coordinator/agent_definitions.py:60-135`

```python
class AgentDefinition(BaseModel):
    name: str                     # Agent 类型名
    description: str              # 何时使用此 Agent
    system_prompt: str | None     # 系统提示词（"灵魂"）
    tools: list[str] | None       # 允许使用的工具列表
    disallowed_tools: list[str]   # 禁止使用的工具
    model: str | None             # 模型覆盖
    effort: str | int | None      # 投入级别
    permission_mode: str | None   # 权限模式
    max_turns: int | None         # 最大对话轮数
    skills: list[str]             # 可用技能
    color: str | None             # UI 颜色
    background: bool              # 是否后台运行
    omit_claude_md: bool          # 是否跳过 CLAUDE.md 注入
    subagent_type: str            # 路由键
    source: Literal["builtin", "user", "plugin"]  # 来源
```

OpenHarness 内置了 7 个 Agent 定义（`src/openharness/coordinator/agent_definitions.py:510-619`）：

| Agent | 用途 | 模型 | 工具权限 | 特殊能力 |
|-------|------|------|----------|----------|
| `general-purpose` | 通用任务 | 默认 | 全部 | 无限制 |
| `Explore` | 代码搜索 | haiku | 只读 | 快速搜索，禁止写入 |
| `Plan` | 架构规划 | 继承 | 只读 | 输出实施计划 |
| `worker` | 编码实现 | 默认 | 全部 | 实现并提交代码 |
| `verification` | 验证测试 | 继承 | 只读（项目外可写） | PASS/FAIL 裁决 |
| `statusline-setup` | 状态栏配置 | sonnet | Read/Edit | 专用 |
| `claude-code-guide` | 使用指南 | haiku | 读+搜索+网络 | 文档问答 |

**加载优先级**（`src/openharness/coordinator/agent_definitions.py:905-945`）：

```
内置 Agent（最低优先级）
    ↓ 被覆盖
用户自定义 Agent（~/.openharness/agents/*.md）
    ↓ 被覆盖
插件 Agent（最高优先级）
```

这意味着你可以通过在 `~/.openharness/agents/` 目录放置 Markdown 文件来覆盖内置 Agent 的行为。文件格式是 YAML frontmatter + Markdown body（作为 system_prompt）。

---

## 3. 任务类型详解：四种执行模式

`src/openharness/tasks/types.py:10-11` 定义了四种任务类型和五种状态：

```python
TaskType = Literal["local_bash", "local_agent", "remote_agent", "in_process_teammate"]
TaskStatus = Literal["pending", "running", "completed", "failed", "killed"]
```

### 3.1 四种任务类型对比

| 维度 | `local_bash` | `local_agent` | `remote_agent` | `in_process_teammate` |
|------|-------------|---------------|----------------|----------------------|
| **本质** | Shell 命令 | 本地 AI Agent | 远程 AI Agent | 进程内协程 |
| **执行环境** | 独立子进程 | 独立子进程 | 远程服务器 | 当前进程 |
| **输入方式** | 无（纯执行） | stdin 写入 | API 调用 | Mailbox / Queue |
| **输出方式** | stdout 捕获 | stdout 捕获 | API 响应 | 回调 / Mailbox |
| **隔离级别** | 进程级 | 进程级 | 网络级 | ContextVar 级 |
| **ID 前缀** | `b` | `a` | `r` | `t` |
| **可重启** | 否 | 是 | 是 | 是 |
| **典型用途** | 跑测试、编译 | 并行 Agent | 远程协作 | Swarm 模式 |

ID 前缀的分配逻辑在 `src/openharness/tasks/manager.py:271-278`：

```python
def _task_id(task_type: TaskType) -> str:
    prefixes = {
        "local_bash": "b",
        "local_agent": "a",
        "remote_agent": "r",
        "in_process_teammate": "t",
    }
    return f"{prefixes[task_type]}{uuid4().hex[:8]}"
```

所以当你看到任务 ID `b3a7f1c2`，就知道这是一个 bash 命令任务；`t5e9d4a1` 则是进程内队友任务。

### 3.2 TaskRecord：任务的完整档案

`src/openharness/tasks/types.py:14-31`

```python
@dataclass
class TaskRecord:
    id: str                      # 唯一 ID
    type: TaskType               # 任务类型
    status: TaskStatus           # 当前状态
    description: str             # 描述
    cwd: str                     # 工作目录
    output_file: Path            # 输出日志文件路径
    command: str | None          # 执行的命令
    prompt: str | None           # Agent 的提示词
    created_at: float            # 创建时间
    started_at: float | None     # 启动时间
    ended_at: float | None       # 结束时间
    return_code: int | None      # 退出码
    metadata: dict[str, str]     # 扩展元数据（progress, status_note, restart_count...）
```

注意 `metadata` 字段——它是一个 `dict[str, str]`，用于存储扩展信息。`BackgroundTaskManager.update_task()` 方法（`manager.py:105-125`）可以向其中写入 `progress`（进度百分比）和 `status_note`（状态备注），供协调和 UI 展示使用。

---

## 4. BackgroundTaskManager：异步任务的生命周期管理

`src/openharness/tasks/manager.py:18-279` 是任务管理的核心。

### 4.1 内部数据结构

```python
class BackgroundTaskManager:
    _tasks: dict[str, TaskRecord]                          # 任务 ID → 任务记录
    _processes: dict[str, asyncio.subprocess.Process]      # 任务 ID → 子进程
    _waiters: dict[str, asyncio.Task[None]]                # 任务 ID → 监控协程
    _output_locks: dict[str, asyncio.Lock]                 # 任务 ID → 输出文件锁
    _input_locks: dict[str, asyncio.Lock]                  # 任务 ID → 输入管道锁
    _generations: dict[str, int]                           # 任务 ID → 重启代数
```

`_generations` 是一个精巧的设计——当 Agent 任务因为 stdin 写入失败而自动重启时，代数递增。`_watch_process` 方法检查代数是否匹配，防止旧进程的退出事件覆盖新进程的状态。

### 4.2 任务状态转换图

```
                    create_shell_task()
                    create_agent_task()
                           │
                           ▼
                      ┌──────────┐
                      │ running  │ ← _restart_agent_task()
                      └──┬───┬───┘
                         │   │
            正常退出      │   │  被终止
         return_code=0   │   │  stop_task()
                         │   │
                    ┌────▼┐ ┌▼───────┐
                    │completed│ │killed │
                    └─────────┘ └────────┘

            正常退出
         return_code≠0
                │
           ┌────▼────┐
           │ failed  │
           └─────────┘
```

**关键状态转换逻辑**在 `_watch_process()` 中（`manager.py:170-190`）：

```python
async def _watch_process(self, task_id, process, generation):
    reader = asyncio.create_task(self._copy_output(task_id, process))
    return_code = await process.wait()
    await reader

    # 防止旧进程的退出覆盖新进程的状态
    if self._generations.get(task_id) != generation:
        return

    task = self._tasks[task_id]
    task.return_code = return_code
    if task.status != "killed":
        task.status = "completed" if return_code == 0 else "failed"
    task.ended_at = time.time()
```

### 4.3 Agent 任务的自动重启机制

这是一个非常有趣的设计（`manager.py:147-160`）：

当主 Agent 尝试向子 Agent 发送消息（`write_to_task()`），但子 Agent 的进程已经退出时：

1. 对于 `local_agent` / `remote_agent` / `in_process_teammate` 类型的任务，**不会报错**
2. 而是自动调用 `_restart_agent_task()` 重启子进程
3. 重启后递增 `restart_count`，重置状态为 `running`
4. 然后将消息写入新进程的 stdin

```python
async def write_to_task(self, task_id, data):
    process = await self._ensure_writable_process(task)
    process.stdin.write((data.rstrip("\n") + "\n").encode("utf-8"))
    try:
        await process.stdin.drain()
    except (BrokenPipeError, ConnectionResetError):
        # 进程已死，自动重启并重试
        if task.type in {"local_agent", "remote_agent", "in_process_teammate"}:
            process = await self._restart_agent_task(task)
            process.stdin.write((data.rstrip("\n") + "\n").encode("utf-8"))
            await process.stdin.drain()
```

这意味着子 Agent 进程崩溃后，主 Agent 可以"无感"地继续与之交互。

### 4.4 输出捕获

所有子进程的 stdout/stderr 被合并写入一个日志文件（`manager.py:192-201`）：

```python
async def _copy_output(self, task_id, process):
    if process.stdout is None:
        return
    while True:
        chunk = await process.stdout.read(4096)
        if not chunk:
            return
        async with self._output_locks[task_id]:
            with self._tasks[task_id].output_file.open("ab") as handle:
                handle.write(chunk)
```

日志文件路径由 `get_tasks_dir()` 决定，通常位于 `~/.openharness/tasks/` 目录下，文件名为 `{task_id}.log`。

---

## 5. TeamRegistry：团队的注册与消息传递

`src/openharness/coordinator/coordinator_mode.py:17-70`

### 5.1 TeamRecord 数据结构

```python
@dataclass
class TeamRecord:
    name: str                     # 团队名称
    description: str = ""         # 团队描述
    agents: list[str] = field(default_factory=list)  # 成员 task_id 列表
    messages: list[str] = field(default_factory=list) # 消息历史（简单字符串列表）
```

### 5.2 TeamRegistry API

```python
class TeamRegistry:
    def create_team(name, description="") -> TeamRecord   # 创建团队
    def delete_team(name) -> None                          # 删除团队
    def add_agent(team_name, task_id) -> None              # 添加成员
    def send_message(team_name, message) -> None           # 广播消息
    def list_teams() -> list[TeamRecord]                   # 列出所有团队
```

`TeamRegistry` 是一个**纯内存的单例**（`get_team_registry()` 返回全局唯一实例）。它的消息传递是简单的追加到列表——真正的跨 Agent 通信由 Swarm 的 `TeammateMailbox`（基于文件系统）实现。

这意味着 `TeamRegistry` 的角色更像是"花名册"——记录谁属于哪个团队，而不是消息总线。

### 5.3 创建团队的工具

`src/openharness/tools/team_create_tool.py:18-31`

```python
class TeamCreateTool(BaseTool):
    name = "team_create"
    description = "Create a lightweight in-memory team for agent tasks."

    async def execute(self, arguments, context):
        team = get_team_registry().create_team(arguments.name, arguments.description)
        return ToolResult(output=f"Created team {team.name}")
```

创建团队后，AgentTool 在 spawn 子 Agent 时通过 `arguments.team` 参数将子 Agent 注册到团队中。

---

## 6. Bridge Session：子进程隔离与日志捕获

Bridge 是 OpenHarness 为"远程会话"设计的子系统，但它也提供了一套更结构化的子进程管理方案。

### 6.1 BridgeSessionManager 核心方法

`src/openharness/bridge/manager.py:27-106`

```python
class BridgeSessionManager:
    async def spawn(session_id, command, cwd) -> SessionHandle  # 启动会话
    def list_sessions() -> list[BridgeSessionRecord]             # 列出所有会话
    def read_output(session_id, max_bytes) -> str                # 读取输出
    async def stop(session_id) -> None                           # 停止会话
```

### 6.2 会话启动与日志路径

`spawn()` 方法的关键步骤（`manager.py:35-45`）：

```python
async def spawn(self, *, session_id, command, cwd):
    # 1. 调用 session_runner.spawn_session() 创建子进程
    handle = await spawn_session(session_id=session_id, command=command, cwd=cwd)

    # 2. 注册到内部字典
    self._sessions[session_id] = handle
    self._commands[session_id] = command

    # 3. 创建日志文件：$DATA_DIR/bridge/{session_id}.log
    output_dir = get_data_dir() / "bridge"
    output_dir.mkdir(parents=True, exist_ok=True)
    output_path = output_dir / f"{session_id}.log"
    output_path.write_text("", encoding="utf-8")
    self._output_paths[session_id] = output_path

    # 4. 启动异步日志拷贝协程
    self._copy_tasks[session_id] = asyncio.create_task(
        self._copy_output(session_id, handle)
    )
    return handle
```

日志文件位于 `$DATA_DIR/bridge/{session_id}.log`（通常 `~/.openharness/bridge/`）。每个 Bridge Session 的输出都被实时写入对应的日志文件。

### 6.3 spawn_session()：真正的进程创建

`src/openharness/bridge/session_runner.py:32-46`

```python
async def spawn_session(*, session_id, command, cwd) -> SessionHandle:
    resolved_cwd = Path(cwd).resolve()
    process = await create_shell_subprocess(
        command,
        cwd=resolved_cwd,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
    )
    return SessionHandle(session_id=session_id, process=process, cwd=resolved_cwd)
```

`SessionHandle` 是一个简单的数据类，持有子进程引用和工作目录。它还提供了 `kill()` 方法，先尝试 `terminate()`，3 秒后强制 `kill()`。

### 6.4 BridgeSessionRecord：会话快照

`src/openharness/bridge/manager.py:14-23`

```python
@dataclass(frozen=True)
class BridgeSessionRecord:
    session_id: str
    command: str
    cwd: str
    pid: int
    status: str         # "running" | "completed" | "failed"
    started_at: float
    output_path: str    # 日志文件路径
```

`list_sessions()` 方法通过检查 `process.returncode` 判断状态：`None` 表示运行中，`0` 表示完成，非零表示失败。

---

## 7. 执行后端：InProcess vs Subprocess

OpenHarness 的子 Agent 执行由 `BackendRegistry` 统一管理，它支持两种核心后端。

### 7.1 BackendRegistry 的检测优先级

`src/openharness/swarm/registry.py:128-183`

```
检测优先级：
1. in_process（如果之前激活过 fallback）  ← 最高
2. tmux（如果在 tmux 会话内且 tmux 可用）
3. subprocess（始终可用）               ← 兜底
```

```python
class BackendRegistry:
    def detect_backend(self) -> BackendType:
        if self._in_process_fallback_active:
            return "in_process"       # 优先级 1：之前降级过
        if _detect_tmux():
            return "tmux"             # 优先级 2：tmux 环境
        return "subprocess"           # 优先级 3：兜底方案
```

### 7.2 SubprocessBackend：进程级隔离

`src/openharness/swarm/subprocess_backend.py:28-151`

每个子 Agent 作为独立进程运行，通过 `BackgroundTaskManager` 管理：

```python
class SubprocessBackend:
    async def spawn(self, config: TeammateSpawnConfig) -> SpawnResult:
        agent_id = f"{config.name}@{config.team}"

        # 构建命令行参数
        flags = build_inherited_cli_flags(model=config.model, ...)
        extra_env = build_inherited_env_vars()
        teammate_cmd = get_teammate_command()
        command = f"{env_prefix} {' '.join([teammate_cmd, '-m', 'openharness'] + flags)}"

        # 通过 TaskManager 创建 Agent 任务
        record = await manager.create_agent_task(
            prompt=config.prompt,
            description=f"Teammate: {agent_id}",
            cwd=config.cwd,
            task_type="in_process_teammate",
            command=command,
        )
        self._agent_tasks[agent_id] = record.id
```

**进程间通信**通过 stdin 写入 JSON 消息实现（`subprocess_backend.py:96-118`）：

```python
async def send_message(self, agent_id, message):
    payload = {
        "text": message.text,
        "from": message.from_agent,
        "timestamp": message.timestamp,
    }
    await manager.write_to_task(task_id, json.dumps(payload))
```

### 7.3 InProcessBackend：协程级隔离

`src/openharness/swarm/in_process.py:413-694`

进程内后端将子 Agent 作为 `asyncio.Task` 运行，通过 `contextvars` 实现上下文隔离：

```python
class InProcessBackend:
    async def spawn(self, config: TeammateSpawnConfig) -> SpawnResult:
        agent_id = f"{config.name}@{config.team}"
        abort_controller = TeammateAbortController()

        # asyncio.create_task() 自动复制当前 Context
        # 每个 Task 看到自己的 ContextVar 副本
        task = asyncio.create_task(
            start_in_process_teammate(
                config=config,
                agent_id=agent_id,
                abort_controller=abort_controller,
            ),
            name=f"teammate-{agent_id}",
        )
        self._active[agent_id] = _TeammateEntry(task=task, ...)
```

**上下文隔离机制**（`in_process.py:173-188`）：

```python
_teammate_context_var: ContextVar[TeammateContext | None] = ContextVar(
    "_teammate_context_var", default=None
)

def get_teammate_context() -> TeammateContext | None:
    """返回当前协程所属的 TeammateContext"""
    return _teammate_context_var.get()
```

每个 asyncio Task 在创建时自动复制父 Task 的 ContextVar。子 Agent 在 `start_in_process_teammate()` 中调用 `set_teammate_context()` 设置自己的上下文，之后任何通过 `get_teammate_context()` 的调用都会返回当前 Agent 的上下文——即使多个 Agent 并发运行在同一个 Python 进程中。

### 7.4 两种后端的隔离对比

| 维度 | SubprocessBackend | InProcessBackend |
|------|-------------------|------------------|
| **隔离粒度** | 操作系统进程 | Python ContextVar |
| **故障隔离** | 子进程崩溃不影响主进程 | Agent 异常需显式捕获 |
| **通信开销** | stdin/stdout 管道 | asyncio.Queue + 文件 Mailbox |
| **资源消耗** | 每个子进程独立内存 | 共享进程内存 |
| **启动速度** | 较慢（fork+exec） | 极快（create_task） |
| **调试难度** | 需查看子进程日志 | 直接在进程内调试 |
| **适用场景** | 需要强隔离的生产环境 | 开发调试、轻量级任务 |

---

## 8. Mailbox 系统：基于文件的异步消息队列

`src/openharness/swarm/mailbox.py` 实现了 Swarm 模式下的 Agent 间通信。

### 8.1 目录结构

```
~/.openharness/teams/
  └── {team_name}/
      └── agents/
          └── {agent_id}/
              └── inbox/
                  ├── 1712345678.123456_abc-def.json   ← 消息文件
                  ├── 1712345679.654321_xyz-uvw.json
                  └── .write_lock                        ← 写锁
```

每条消息是一个独立的 JSON 文件，文件名格式为 `{timestamp}_{id}.json`。

### 8.2 原子写入机制

`mailbox.py:126-151`

```python
async def write(self, msg: MailboxMessage) -> None:
    filename = f"{msg.timestamp:.6f}_{msg.id}.json"
    final_path = inbox / filename
    tmp_path = inbox / f"{filename}.tmp"

    def _write_atomic():
        with exclusive_file_lock(lock_path):
            tmp_path.write_text(payload, encoding="utf-8")
            os.replace(tmp_path, final_path)   # 原子操作

    # 将阻塞 I/O 卸载到线程池
    await loop.run_in_executor(None, _write_atomic)
```

写入分三步：先写 `.tmp` 文件，再通过 `os.replace()`（原子 rename）移动到最终位置，确保读者永远不会看到部分写入的消息。

### 8.3 消息类型

`mailbox.py:27-35`

```python
MessageType = Literal[
    "user_message",                    # 用户消息
    "permission_request",              # 权限请求（Worker → Leader）
    "permission_response",             # 权限响应（Leader → Worker）
    "sandbox_permission_request",      # 沙箱权限请求
    "sandbox_permission_response",     # 沙箱权限响应
    "shutdown",                        # 关闭通知
    "idle_notification",               # 空闲通知
]
```

这些消息类型覆盖了 Swarm 协作的全部通信需求——不仅仅是传递文本，还包括权限管理、生命周期控制和状态通知。

---

## 9. Coordinator Mode：主 Agent 的"总指挥"角色

`src/openharness/coordinator/coordinator_mode.py` 中有一个大型的系统提示词（252-519 行），定义了 Coordinator 模式下主 Agent 的行为规范。

### 9.1 Coordinator 的工具集

```python
_AGENT_TOOL_NAME = "agent"            # 生成子 Agent
_SEND_MESSAGE_TOOL_NAME = "send_message"  # 向子 Agent 发送消息
_TASK_STOP_TOOL_NAME = "task_stop"    # 停止子 Agent
```

Coordinator 本身**不直接编辑代码**。它只做三件事：
1. **派发任务**——通过 `agent` 工具生成 Worker
2. **综合结果**——理解 Worker 的返回结果，制定下一步计划
3. **协调冲突**——确保并行 Worker 不会修改相同的文件

### 9.2 Worker 的工具集

```python
_WORKER_TOOLS = [
    "bash", "file_read", "file_edit", "file_write",
    "glob", "grep", "web_fetch", "web_search",
    "task_create", "task_get", "task_list", "task_output",
    "skill",
]

_SIMPLE_WORKER_TOOLS = ["bash", "file_read", "file_edit"]  # 简化模式
```

Worker 拥有实际编码能力，但没有 `agent` 工具——它不能再生成子 Agent。这避免了无限嵌套。

### 9.3 Coordinator 的核心原则

系统提示词中反复强调的几个关键原则：

**1. 综合而非转发**

> "Never write 'based on your findings' or 'based on the research.' These phrases delegate understanding to the worker instead of doing it yourself."

Coordinator 必须自己理解 Worker 的返回结果，然后写出包含具体文件路径和行号的精确指令。

**2. 并行是超能力**

> "Parallelism is your superpower. Workers are async. Launch independent workers concurrently whenever possible."

独立的任务应该并行发起，而不是串行等待。

**3. 自包含提示词**

> "Workers can't see your conversation. Every prompt must be self-contained with everything the worker needs."

Worker 看不到 Coordinator 与用户的对话历史，所以每次任务提示词必须包含全部必要信息。

### 9.4 任务通知的 XML 格式

Worker 完成任务后，结果以 XML 格式回传：

```xml
<task-notification>
<task-id>agent-a1b</task-id>
<status>completed</status>
<summary>Agent "Investigate auth bug" completed</summary>
<result>Found null pointer in src/auth/validate.ts:42...</result>
<usage>
  <total_tokens>15234</total_tokens>
  <tool_uses>8</tool_uses>
  <duration_ms>12340</duration_ms>
</usage>
</task-notification>
```

`src/openharness/coordinator/coordinator_mode.py:108-155` 提供了 `format_task_notification()` 和 `parse_task_notification()` 函数来处理这种 XML 格式。

---

## 10. 协调流程全景图

将上述所有组件串联起来，一个完整的多 Agent 协作流程如下：

```
用户请求: "调研 auth 模块的 bug，然后修复它"
    │
    ▼
┌──────────────────────────────────────────────────────────────────┐
│ 主 Agent（Coordinator Mode）                                     │
│                                                                  │
│  1. 理解用户意图，决定拆分为两个并行调研任务                      │
│                                                                  │
│  2. 调用 AgentTool 两次（并行）:                                 │
│     ┌────────────────────────┐  ┌─────────────────────────┐      │
│     │ agent tool call #1     │  │ agent tool call #2      │      │
│     │ subagent_type="Explore"│  │ subagent_type="Explore" │      │
│     │ prompt="调研auth bug"  │  │ prompt="调研auth测试"   │      │
│     │ mode="in_process"      │  │ mode="in_process"       │      │
│     └───────────┬────────────┘  └───────────┬─────────────┘      │
│                 │                           │                    │
│     ┌───────────▼────────────┐  ┌───────────▼─────────────┐      │
│     │ InProcessBackend       │  │ InProcessBackend        │      │
│     │ .spawn(config)         │  │ .spawn(config)          │      │
│     │ → asyncio.Task         │  │ → asyncio.Task          │      │
│     │ → agent_id=            │  │ → agent_id=             │      │
│     │   "Explore@default"    │  │   "Explore@default"     │      │
│     └───────────┬────────────┘  └───────────┬─────────────┘      │
│                 │                           │                    │
│                 │   3. 子 Agent 各自执行      │                    │
│                 │   （Grep、Read、Bash...）   │                    │
│                 │                           │                    │
│                 ▼                           ▼                    │
│     ┌──────────────────────────────────────────────────────┐     │
│     │ <task-notification> XML 回传结果                      │     │
│     └──────────────────────────────────────────────────────┘     │
│                                                                  │
│  4. Coordinator 综合两个结果，制定修复计划                        │
│                                                                  │
│  5. 调用 SendMessageTool 或 AgentTool:                           │
│     ┌──────────────────────────────────────────────┐             │
│     │ agent tool call #3                            │             │
│     │ subagent_type="worker"                        │             │
│     │ prompt="修复 validate.ts:42 的空指针...       │             │
│     │        具体位置: src/auth/validate.ts:42      │             │
│     │        修复方式: 添加 null check..."           │             │
│     └──────────────────────────────────────────────┘             │
│                                                                  │
│  6. Worker 执行修复，运行测试，提交代码                           │
│                                                                  │
│  7. Coordinator 收到结果，向用户汇报                              │
└──────────────────────────────────────────────────────────────────┘
```

### 10.1 关键组件调用链

```
AgentTool.execute()
  │
  ├─ get_agent_definition(subagent_type)     # 查找 Agent 定义
  │    └─ get_all_agent_definitions()         # 加载内置+用户+插件 Agent
  │
  ├─ get_backend_registry().get_executor()    # 选择执行后端
  │    ├─ InProcessBackend.spawn()            # 进程内：asyncio.Task
  │    │    └─ start_in_process_teammate()     # 运行 Agent 循环
  │    │         └─ TeammateMailbox.read_all() # 检查邮箱
  │    │
  │    └─ SubprocessBackend.spawn()           # 子进程：BackgroundTaskManager
  │         └─ create_agent_task()             # 创建子进程
  │              └─ _start_process()           # fork+exec
  │
  └─ get_team_registry().add_agent()          # 注册到团队
```

---

## 11. 与其他框架的对比分析

### 11.1 架构模式对比

| 维度 | OpenHarness | AutoGen | CrewAI |
|------|-------------|---------|--------|
| **协调模式** | 主从 + 团队 | 对话式多 Agent | 角色流程 |
| **进程模型** | 子进程 / asyncio Task | 同进程 | 同进程 |
| **通信机制** | stdin/Queue + 文件 Mailbox | 直接函数调用 | 内存队列 |
| **隔离级别** | 进程级或 ContextVar 级 | 无隔离（同进程） | 无隔离（同进程） |
| **消息持久化** | 文件系统（原子写入） | 无（内存） | 无（内存） |
| **故障恢复** | 自动重启子进程 | 无内置机制 | 无内置机制 |
| **Agent 定义** | Pydantic Model + Markdown | 代码配置类 | 装饰器+角色字符串 |
| **工具系统** | 43+ 内置工具，统一 BaseTool | 函数注册 | 工具类 |

### 11.2 核心设计差异

**AutoGen** 的多 Agent 是"对话接力"——Agent A 说完 Agent B 接着说，像一群人围坐聊天。实现简单但缺乏结构化分工。

**CrewAI** 引入了"角色-目标- backstory"模型，Agent 按预定义流程（Sequential/Hierarchical）执行。更像一个有流程图的公司。

**OpenHarness** 的设计哲学是"主编-记者"模型——Coordinator 像主编一样理解全局、综合信息、精确派活；Worker 像记者一样在独立沙箱中执行任务并回报。关键区别：

1. **强制隔离**：Worker 运行在独立进程或独立 ContextVar 中，一个 Worker 崩溃不影响其他
2. **文件级消息**：Mailbox 基于文件系统，支持跨进程、跨重启的持久化通信
3. **自动恢复**：子进程崩溃后自动重启，主 Agent 无感继续
4. **类型安全**：从 AgentDefinition 到 TaskRecord 到 MailboxMessage，全程类型化

### 11.3 适用场景分析

| 场景 | 推荐框架 | 原因 |
|------|----------|------|
| 快速原型、简单多轮对话 | AutoGen | 代码最少，上手最快 |
| 固定流程的流水线任务 | CrewAI | 流程定义清晰 |
| 大型代码库的并行工程 | OpenHarness | 进程隔离+文件持久化+故障恢复 |
| 需要严格权限控制的场景 | OpenHarness | 每个工具调用都有权限检查 |
| Agent 需要长时间运行 | OpenHarness | 自动重启+日志持久化 |

---

## 12. 关键源码索引

| 组件 | 文件路径 | 关键行号 |
|------|----------|----------|
| AgentDefinition | `src/openharness/coordinator/agent_definitions.py` | 60-135 |
| 内置 Agent 列表 | `src/openharness/coordinator/agent_definitions.py` | 510-619 |
| Agent 定义加载 | `src/openharness/coordinator/agent_definitions.py` | 695-976 |
| TeamRecord / TeamRegistry | `src/openharness/coordinator/coordinator_mode.py` | 17-70 |
| Coordinator 系统提示词 | `src/openharness/coordinator/coordinator_mode.py` | 251-519 |
| XML 通知格式 | `src/openharness/coordinator/coordinator_mode.py` | 108-155 |
| AgentTool | `src/openharness/tools/agent_tool.py` | 36-97 |
| TeamCreateTool | `src/openharness/tools/team_create_tool.py` | 18-31 |
| TaskCreateTool | `src/openharness/tools/task_create_tool.py` | 23-56 |
| SendMessageTool | `src/openharness/tools/send_message_tool.py` | 24-62 |
| TaskType / TaskStatus | `src/openharness/tasks/types.py` | 10-11 |
| TaskRecord | `src/openharness/tasks/types.py` | 14-31 |
| BackgroundTaskManager | `src/openharness/tasks/manager.py` | 18-279 |
| 任务状态转换 | `src/openharness/tasks/manager.py` | 170-190 |
| Agent 自动重启 | `src/openharness/tasks/manager.py` | 147-160 |
| BridgeSessionManager | `src/openharness/bridge/manager.py` | 27-106 |
| spawn_session() | `src/openharness/bridge/session_runner.py` | 32-46 |
| BridgeSessionRecord | `src/openharness/bridge/manager.py` | 14-23 |
| BackendRegistry | `src/openharness/swarm/registry.py` | 97-411 |
| InProcessBackend | `src/openharness/swarm/in_process.py` | 413-694 |
| SubprocessBackend | `src/openharness/swarm/subprocess_backend.py` | 28-151 |
| TeammateMailbox | `src/openharness/swarm/mailbox.py` | 102-229 |
| MailboxMessage 类型 | `src/openharness/swarm/mailbox.py` | 27-35 |
| spawn_utils | `src/openharness/swarm/spawn_utils.py` | 1-197 |
| TeammateSpawnConfig | `src/openharness/swarm/types.py` | 257-308 |
| SpawnResult | `src/openharness/swarm/types.py` | 315-331 |
| TeammateExecutor 协议 | `src/openharness/swarm/types.py` | 351-383 |

---

## 总结

OpenHarness 的多 Agent 协调系统是一个**分层架构**：

1. **最上层**是 `AgentTool`，提供给 LLM 的工具接口
2. **中间层**是 `BackendRegistry` + `TeamRegistry`，负责路由和管理
3. **底层**是 `BackgroundTaskManager`（子进程）和 `InProcessBackend`（协程），负责实际执行
4. **通信层**是 `TeammateMailbox`（文件邮箱）和 `write_to_task()`（管道），负责消息传递

这种分层的核心好处是：上层的 Coordinator 代码不需要关心底层是用子进程还是协程执行。它只管调用 `AgentTool`，后端的选择是透明的。

对于初学者来说，理解多 Agent 协调的关键概念只有三个：
- **子 Agent 是隔离的**——它看不到主 Agent 的对话
- **通信是结构化的**——不是随便聊天，而是精确的任务指派和结果回报
- **故障是可以恢复的**——子进程崩溃了会自动重启
