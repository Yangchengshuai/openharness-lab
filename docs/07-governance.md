# #07 安全治理：权限、Hook 与插件系统

> 理解 OpenHarness 如何通过三层防护体系确保 Agent 的安全可控——权限系统控制"能不能做"，Hook 系统控制"做之前/后做什么"，插件系统扩展"能做什么"。
> 所有内容基于 OpenHarness v0.1.1 源码校准。

---

## 1. 三层防护体系概览

```
┌─────────────────────────────────────────────────────────────┐
│                     用户请求                                 │
│                       │                                     │
│                       ▼                                     │
│              ┌─────────────────┐                            │
│              │   插件系统       │ ← 扩展工具、Hook、技能、MCP  │
│              │   (Plugin)      │                            │
│              └────────┬────────┘                            │
│                       │ 注册工具和 Hook                      │
│                       ▼                                     │
│     ┌──────────────────────────────────────┐                │
│     │         Agent Loop (run_query)        │                │
│     │                                      │                │
│     │  模型请求工具调用                      │                │
│     │        │                             │                │
│     │        ▼                             │                │
│     │  ┌──────────────┐                   │                │
│     │  │ Hook 系统     │ ← 第一层：动态拦截  │                │
│     │  │ PreToolUse   │                   │                │
│     │  │ (可阻断)     │                    │                │
│     │  └──────┬───────┘                   │                │
│     │         │ 通过                       │                │
│     │         ▼                           │                │
│     │  ┌──────────────┐                   │                │
│     │  │ 权限系统      │ ← 第二层：静态规则  │                │
│     │  │ Permission   │                   │                │
│     │  │ Checker      │                   │                │
│     │  └──────┬───────┘                   │                │
│     │         │ 通过                       │                │
│     │         ▼                           │                │
│     │  ┌──────────────┐                   │                │
│     │  │ 工具执行      │ ← 第三层：实际执行  │                │
│     │  │ execute()    │                   │                │
│     │  └──────┬───────┘                   │                │
│     │         │                           │                │
│     │         ▼                           │                │
│     │  ┌──────────────┐                   │                │
│     │  │ Hook 系统     │ ← 事后通知         │                │
│     │  │ PostToolUse  │                   │                │
│     │  │ (不阻断)     │                    │                │
│     │  └──────────────┘                   │                │
│     └──────────────────────────────────────┘                │
└─────────────────────────────────────────────────────────────┘
```

**三层的关系**：

| 层级 | 子系统 | 作用 | 类比 |
|------|--------|------|------|
| 第一层 | Hook 系统 | 动态拦截，可执行任意逻辑 | 保安（可定制检查规则） |
| 第二层 | 权限系统 | 静态规则，基于模式和路径 | 门禁卡（预定义权限） |
| 第三层 | 插件系统 | 扩展能力，贡献工具和 Hook | 装修公司（改造房屋功能） |

---

## 2. 权限系统

### 2.1 三种权限模式

`src/openharness/permissions/modes.py`:

```python
class PermissionMode(str, Enum):
    DEFAULT = "default"      # 默认模式：读操作自动通过，写操作需确认
    PLAN = "plan"            # 计划模式：只允许读操作，阻止所有写操作
    FULL_AUTO = "full_auto"  # 全自动模式：允许所有操作，无需确认
```

| 模式 | 只读工具 | 写操作 | 适用场景 |
|------|---------|--------|---------|
| **DEFAULT** | 自动通过 | 弹窗确认 | 日常开发（最安全） |
| **PLAN** | 自动通过 | 直接拒绝 | 规划阶段（只看不改） |
| **FULL_AUTO** | 自动通过 | 自动通过 | CI/CD、自动化（最方便） |

### 2.2 权限配置模型

`src/openharness/config/settings.py:25-39`:

```python
class PathRuleConfig(BaseModel):
    """A glob-pattern path permission rule."""
    pattern: str        # fnmatch 模式，如 "*.env"、"src/**"
    allow: bool = True  # True=允许，False=拒绝

class PermissionSettings(BaseModel):
    """Permission mode configuration."""
    mode: PermissionMode = PermissionMode.DEFAULT
    allowed_tools: list[str] = Field(default_factory=list)   # 工具白名单
    denied_tools: list[str] = Field(default_factory=list)    # 工具黑名单
    path_rules: list[PathRuleConfig] = Field(default_factory=list)  # 路径规则
    denied_commands: list[str] = Field(default_factory=list)  # 命令黑名单
```

**配置示例**（settings.json）：

```json
{
  "permission": {
    "mode": "default",
    "denied_tools": ["bash"],
    "allowed_tools": ["file_read", "grep"],
    "path_rules": [
      {"pattern": "**/.env", "allow": false},
      {"pattern": "src/**", "allow": true}
    ],
    "denied_commands": ["rm -rf *", "sudo *"]
  }
}
```

### 2.3 权限检查完整决策树

`src/openharness/permissions/checker.py` — `PermissionChecker.evaluate()`:

```
evaluate(tool_name, is_read_only, file_path, command)
  │
  ├─ Step 1: 工具黑名单检查
  │    if tool_name in denied_tools:
  │        return DENIED ("{tool_name} is explicitly denied")
  │
  ├─ Step 2: 工具白名单检查
  │    if tool_name in allowed_tools:
  │        return ALLOWED ("{tool_name} is explicitly allowed")
  │
  ├─ Step 3: 路径规则检查
  │    if file_path matches deny pattern:
  │        return DENIED ("Path {file_path} matches deny rule: {pattern}")
  │    （allow 规则不直接返回 ALLOWED，只阻止 deny 匹配）
  │
  ├─ Step 4: 命令黑名单检查
  │    if command matches denied_commands pattern:
  │        return DENIED ("Command matches deny pattern: {pattern}")
  │
  ├─ Step 5: FULL_AUTO 模式
  │    if mode == FULL_AUTO:
  │        return ALLOWED ("Auto mode allows all tools")
  │
  ├─ Step 6: 只读工具
  │    if is_read_only:
  │        return ALLOWED ("read-only tools are allowed")
  │
  ├─ Step 7: PLAN 模式
  │    if mode == PLAN:
  │        return DENIED ("Plan mode blocks mutating tools")
  │
  └─ Step 8: DEFAULT 模式（写操作）
       return DENIED + requires_confirmation=True
           ("Mutating tools require user confirmation in default mode")
```

### 2.4 决策结果类型

```python
@dataclass(frozen=True)
class PermissionDecision:
    allowed: bool                  # 是否允许
    requires_confirmation: bool = False  # 是否需要用户确认
    reason: str = ""               # 决策原因
```

**三种决策结果**：

| allowed | requires_confirmation | 含义 |
|---------|----------------------|------|
| `True` | `False` | 直接允许 |
| `False` | `False` | 直接拒绝 |
| `False` | `True` | 需要用户确认 |

当 `requires_confirmation=True` 时，Agent Loop 会调用 `permission_prompt` 回调弹出确认对话框，用户确认后才执行。

### 2.5 路径规则的 fnmatch 匹配

路径规则使用 Python 标准库的 `fnmatch` 模块：

```python
if fnmatch.fnmatch(file_path, rule.pattern):
    if not rule.allow:
        return PermissionDecision(allowed=False, ...)
```

**fnmatch 模式示例**：

| 模式 | 匹配 | 不匹配 |
|------|------|--------|
| `**/.env` | `/home/user/.env`、`/project/.env` | `env.js` |
| `src/**` | `src/main.py`、`src/api/routes.py` | `test/main.py` |
| `*.secret` | `keys.secret`、`config.secret` | `keys.json` |
| `/etc/*` | `/etc/passwd`、`/etc/hosts` | `/home/user/file` |

### 2.6 权限检查在 Agent Loop 中的位置

`src/openharness/engine/query.py:214-238`:

```python
# 在 _execute_tool_call() 中，权限检查在第 4 步
decision = context.permission_checker.evaluate(
    tool_name,
    is_read_only=tool.is_read_only(parsed_input),
    file_path=_file_path,    # 从工具输入中提取并规范化路径
    command=_command,        # 从工具输入中提取命令
)
if not decision.allowed:
    if decision.requires_confirmation and context.permission_prompt is not None:
        confirmed = await context.permission_prompt(tool_name, decision.reason)
        if not confirmed:
            return ToolResultBlock(content=f"Permission denied for {tool_name}", is_error=True)
    else:
        return ToolResultBlock(content=decision.reason, is_error=True)
```

**路径规范化**：在权限检查前，`_resolve_permission_file_path()` 将相对路径转为绝对路径，确保路径规则能正确匹配：

```python
def _resolve_permission_file_path(cwd, raw_input, parsed_input):
    for key in ("file_path", "path"):
        value = raw_input.get(key)
        if isinstance(value, str) and value.strip():
            path = Path(value).expanduser()
            if not path.is_absolute():
                path = cwd / path
            return str(path.resolve())
    # ... 回退到 parsed_input 的属性
```

---

## 3. Hook 系统

### 3.1 四种生命周期事件

`src/openharness/hooks/events.py`:

```python
class HookEvent(str, Enum):
    SESSION_START = "session_start"   # 会话开始
    SESSION_END = "session_end"       # 会话结束
    PRE_TOOL_USE = "pre_tool_use"     # 工具执行前（可阻断）
    POST_TOOL_USE = "post_tool_use"   # 工具执行后（仅通知）
```

**事件触发时机**：

| 事件 | 触发位置 | 能否阻断 | 典型用途 |
|------|---------|---------|---------|
| `SESSION_START` | 会话创建时 | 否 | 初始化、日志 |
| `SESSION_END` | 会话关闭时 | 否 | 清理、统计 |
| `PRE_TOOL_USE` | 工具执行前 | **能** | 安全检查、条件拦截 |
| `POST_TOOL_USE` | 工具执行后 | 否 | 审计日志、结果记录 |

### 3.2 四种 Hook 类型

`src/openharness/hooks/schemas.py`:

```python
class CommandHookDefinition(BaseModel):
    """执行 shell 命令的 Hook"""
    type: Literal["command"] = "command"
    command: str                                  # 要执行的命令
    timeout_seconds: int = Field(default=30, ge=1, le=600)
    matcher: str | None = None                    # 工具名匹配模式
    block_on_failure: bool = False                # 失败时是否阻断

class PromptHookDefinition(BaseModel):
    """让模型判断条件的 Hook"""
    type: Literal["prompt"] = "prompt"
    prompt: str                                   # 发送给模型的提示
    model: str | None = None                      # 可选指定模型
    timeout_seconds: int = Field(default=30, ge=1, le=600)
    matcher: str | None = None
    block_on_failure: bool = True                 # 默认阻断！

class HttpHookDefinition(BaseModel):
    """POST 到 HTTP 端点的 Hook"""
    type: Literal["http"] = "http"
    url: str                                      # 目标 URL
    headers: dict[str, str] = Field(default_factory=dict)
    timeout_seconds: int = Field(default=30, ge=1, le=600)
    matcher: str | None = None
    block_on_failure: bool = False

class AgentHookDefinition(BaseModel):
    """深度模型验证的 Hook（比 prompt 更彻底）"""
    type: Literal["agent"] = "agent"
    prompt: str
    model: str | None = None
    timeout_seconds: int = Field(default=60, ge=1, le=1200)  # 更长超时
    matcher: str | None = None
    block_on_failure: bool = True                 # 默认阻断！

HookDefinition = CommandHookDefinition | PromptHookDefinition | HttpHookDefinition | AgentHookDefinition
```

**四种类型对比**：

| 类型 | 执行方式 | 默认阻断 | 超时 | 适用场景 |
|------|---------|---------|------|---------|
| **command** | shell 命令 | `False` | 30s | 脚本检查、文件验证 |
| **prompt** | LLM 判断 | `True` | 30s | 智能条件判断 |
| **http** | HTTP POST | `False` | 30s | 外部系统集成 |
| **agent** | 深度 LLM 推理 | `True` | 60s | 复杂安全策略 |

### 3.3 Hook 结果聚合

`src/openharness/hooks/types.py`:

```python
@dataclass(frozen=True)
class HookResult:
    """单个 Hook 的执行结果"""
    hook_type: str         # "command" / "prompt" / "http" / "agent"
    success: bool          # 是否成功
    output: str = ""       # 输出内容
    blocked: bool = False  # 是否阻断
    reason: str = ""       # 阻断原因
    metadata: dict[str, Any] = field(default_factory=dict)

@dataclass(frozen=True)
class AggregatedHookResult:
    """所有 Hook 的聚合结果"""
    results: list[HookResult] = field(default_factory=list)

    @property
    def blocked(self) -> bool:
        """任何一个 Hook 阻断 → 整体阻断"""
        return any(result.blocked for result in self.results)

    @property
    def reason(self) -> str:
        """返回第一个阻断原因"""
        for result in self.results:
            if result.blocked:
                return result.reason or result.output
        return ""
```

**聚合逻辑**：OR 语义——任何一个 Hook 返回 `blocked=True`，整个结果就是阻断的。

### 3.4 Hook 执行器

`src/openharness/hooks/executor.py` — `HookExecutor`:

```python
class HookExecutor:
    def __init__(self, registry: HookRegistry, context: HookExecutionContext):
        self._registry = registry    # Hook 注册表
        self._context = context      # 执行上下文（cwd, api_client, model）

    async def execute(self, event: HookEvent, payload: dict[str, Any]) -> AggregatedHookResult:
        """执行所有匹配的 Hook"""
        results = []
        for hook in self._registry.get(event):
            if not _matches_hook(hook, payload):  # matcher 过滤
                continue
            # 根据 Hook 类型分发执行
            if isinstance(hook, CommandHookDefinition):
                results.append(await self._run_command_hook(hook, event, payload))
            elif isinstance(hook, HttpHookDefinition):
                results.append(await self._run_http_hook(hook, event, payload))
            elif isinstance(hook, PromptHookDefinition):
                results.append(await self._run_prompt_like_hook(hook, event, payload, agent_mode=False))
            elif isinstance(hook, AgentHookDefinition):
                results.append(await self._run_prompt_like_hook(hook, event, payload, agent_mode=True))
        return AggregatedHookResult(results=results)
```

### 3.5 Command Hook 执行流程

```python
async def _run_command_hook(self, hook, event, payload):
    command = _inject_arguments(hook.command, payload, shell_escape=True)
    # 在 shell 子进程中执行命令
    process = await create_shell_subprocess(
        command,
        cwd=self._context.cwd,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
        env={
            **os.environ,
            "OPENHARNESS_HOOK_EVENT": event.value,
            "OPENHARNESS_HOOK_PAYLOAD": json.dumps(payload),
        },
    )
    stdout, stderr = await asyncio.wait_for(process.communicate(), timeout=hook.timeout_seconds)
    success = process.returncode == 0
    return HookResult(
        hook_type=hook.type,
        success=success,
        blocked=hook.block_on_failure and not success,  # 失败+block_on_failure → 阻断
        reason=output or f"command hook failed with exit code {process.returncode}",
    )
```

**关键设计**：
- 命令在沙箱子进程中执行，有超时保护
- 环境变量 `OPENHARNESS_HOOK_EVENT` 和 `OPENHARNESS_HOOK_PAYLOAD` 传递事件上下文
- 退出码 0 = 成功，非 0 = 失败
- `block_on_failure=False`（默认）意味着命令失败不会阻断工具执行

### 3.6 HTTP Hook 执行流程

```python
async def _run_http_hook(self, hook, event, payload):
    async with httpx.AsyncClient(timeout=hook.timeout_seconds) as client:
        response = await client.post(
            hook.url,
            json={"event": event.value, "payload": payload},
            headers=hook.headers,
        )
    return HookResult(
        hook_type=hook.type,
        success=response.is_success,
        blocked=hook.block_on_failure and not response.is_success,
        metadata={"status_code": response.status_code},
    )
```

**设计洞察**：HTTP Hook 将 Agent 事件推送到外部系统——这对审计、监控和合规非常有用。

### 3.7 Prompt/Agent Hook 执行流程

```python
async def _run_prompt_like_hook(self, hook, event, payload, *, agent_mode):
    prompt = _inject_arguments(hook.prompt, payload)
    prefix = (
        "You are validating whether a hook condition passes in OpenHarness. "
        'Return strict JSON: {"ok": true} or {"ok": false, "reason": "..."}.'
    )
    if agent_mode:
        prefix += " Be more thorough and reason over the payload before deciding."
    # 调用 LLM API
    request = ApiMessageRequest(model=hook.model or self._context.default_model, ...)
    # 解析 LLM 返回的 JSON
    parsed = _parse_hook_json(text)
    if parsed["ok"]:
        return HookResult(hook_type=hook.type, success=True, output=text)
    return HookResult(
        hook_type=hook.type, success=False,
        blocked=hook.block_on_failure,
        reason=parsed.get("reason", "hook rejected the event"),
    )
```

**Prompt vs Agent 的区别**：
- **Prompt**：轻量级，30s 超时，快速判断
- **Agent**：深度推理，60s 超时，会"更仔细地推理"

两者都要求 LLM 返回严格的 JSON 格式。`_parse_hook_json()` 还处理了容错逻辑：

```python
def _parse_hook_json(text):
    try:
        parsed = json.loads(text)
        if isinstance(parsed, dict) and isinstance(parsed.get("ok"), bool):
            return parsed
    except json.JSONDecodeError:
        pass
    # 容错：将简单文本响应转为结构化结果
    lowered = text.strip().lower()
    if lowered in {"ok", "true", "yes"}:
        return {"ok": True}
    return {"ok": False, "reason": text.strip() or "hook returned invalid JSON"}
```

### 3.8 Matcher 过滤机制

```python
def _matches_hook(hook, payload):
    matcher = getattr(hook, "matcher", None)
    if not matcher:
        return True  # 没有 matcher → 匹配所有
    subject = str(payload.get("tool_name") or payload.get("prompt") or payload.get("event") or "")
    return fnmatch.fnmatch(subject, matcher)
```

**Matcher 使用 fnmatch 模式匹配工具名**：

| matcher | 匹配的工具 |
|---------|-----------|
| `None` | 所有工具 |
| `"bash"` | 仅 bash 工具 |
| `"file_*"` | file_read, file_write, file_edit 等 |
| `"*mcp*"` | 所有 MCP 相关工具 |

### 3.9 Hook 注册表

`src/openharness/hooks/loader.py`:

```python
class HookRegistry:
    """Store hooks grouped by event."""
    def __init__(self):
        self._hooks: dict[HookEvent, list[HookDefinition]] = defaultdict(list)

    def register(self, event: HookEvent, hook: HookDefinition):
        self._hooks[event].append(hook)

    def get(self, event: HookEvent) -> list[HookDefinition]:
        return list(self._hooks.get(event, []))
```

**Hook 加载流程**（`load_hook_registry()`）：

```python
def load_hook_registry(settings, plugins=None) -> HookRegistry:
    registry = HookRegistry()
    # 第一层：从 settings.hooks 加载用户配置的 Hook
    for raw_event, hooks in settings.hooks.items():
        event = HookEvent(raw_event)
        for hook in hooks:
            registry.register(event, hook)
    # 第二层：从启用的插件加载 Hook
    for plugin in plugins or []:
        if not plugin.enabled:
            continue
        for raw_event, hooks in plugin.hooks.items():
            event = HookEvent(raw_event)
            for hook in hooks:
                registry.register(event, hook)
    return registry
```

### 3.10 Hook 配置示例

在 `~/.openharness/settings.json` 中配置 Hook：

```json
{
  "hooks": {
    "pre_tool_use": [
      {
        "type": "command",
        "command": "python /path/to/check_sensitive.py $ARGUMENTS",
        "matcher": "file_*",
        "block_on_failure": true
      }
    ],
    "post_tool_use": [
      {
        "type": "http",
        "url": "https://audit.example.com/log",
        "matcher": null
      }
    ]
  }
}
```

---

## 4. 插件系统

### 4.1 插件清单格式

`src/openharness/plugins/schemas.py`:

```python
class PluginManifest(BaseModel):
    """Plugin manifest stored in plugin.json."""
    name: str                              # 插件名称
    version: str = "0.0.0"                # 版本号
    description: str = ""                 # 描述
    enabled_by_default: bool = True        # 默认启用
    skills_dir: str = "skills"            # 技能目录
    hooks_file: str = "hooks.json"        # Hook 配置文件
    mcp_file: str = "mcp.json"            # MCP 配置文件
    author: dict | None = None            # 作者信息
    commands: str | list | dict | None = None   # 命令
    agents: str | list | None = None      # Agent
    skills: str | list | dict | None = None     # 技能
    hooks: str | dict | list | None = None      # Hook
```

### 4.2 插件目录结构

```
~/.openharness/plugins/my-security-plugin/     # 用户级插件
├── plugin.json            # 插件清单
├── skills/                # 技能文件
│   ├── security-review.md
│   └── vuln-scan.md
├── hooks/                 # Hook 配置
│   └── hooks.json
├── mcp.json               # MCP 服务器配置（可选）
├── commands/              # 命令技能（可选）
└── agents/                # Agent 技能（可选）

项目目录/.openharness/plugins/                  # 项目级插件
└── project-tool/
    └── plugin.json
```

### 4.3 插件发现机制

`src/openharness/plugins/loader.py`:

```python
def discover_plugin_paths(cwd: str | Path) -> list[Path]:
    """从用户级和项目级目录发现插件"""
    roots = [get_user_plugins_dir(), get_project_plugins_dir(cwd)]
    paths = []
    for root in roots:
        if not root.exists():
            continue
        for path in sorted(root.iterdir()):
            if path.is_dir() and _find_manifest(path) is not None:
                paths.append(path)
    return paths
```

**清单查找**支持两个位置：

```python
def _find_manifest(plugin_dir):
    for candidate in [
        plugin_dir / "plugin.json",               # 标准位置
        plugin_dir / ".claude-plugin" / "plugin.json",  # 兼容位置
    ]:
        if candidate.exists():
            return candidate
    return None
```

### 4.4 插件加载流程

```python
def load_plugin(path, enabled_plugins) -> LoadedPlugin | None:
    # 1. 解析清单
    manifest = PluginManifest.model_validate_json(manifest_path.read_text())

    # 2. 检查是否启用
    enabled = enabled_plugins.get(manifest.name, manifest.enabled_by_default)

    # 3. 加载技能（从 skills/、commands/、agents/ 目录）
    skills = _load_plugin_skills(path / manifest.skills_dir)
    commands_dir = path / "commands"
    if commands_dir.exists():
        skills.extend(_load_plugin_skills(commands_dir))
    agents_dir = path / "agents"
    if agents_dir.exists():
        skills.extend(_load_plugin_skills(agents_dir))

    # 4. 加载 Hook
    hooks = _load_plugin_hooks(path / manifest.hooks_file)
    hooks_dir_file = path / "hooks" / "hooks.json"
    if not hooks and hooks_dir_file.exists():
        hooks = _load_plugin_hooks_structured(hooks_dir_file, path)

    # 5. 加载 MCP 配置
    mcp = _load_plugin_mcp(path / manifest.mcp_file)
    mcp_json = path / ".mcp.json"
    if not mcp and mcp_json.exists():
        mcp = _load_plugin_mcp(mcp_json)

    return LoadedPlugin(manifest=manifest, path=path, enabled=enabled,
                        skills=skills, hooks=hooks, mcp_servers=mcp)
```

**插件加载流程图**：

```
load_plugin(path, enabled_plugins)
  │
  ├── 解析 plugin.json → PluginManifest
  │
  ├── 检查启用状态: enabled_plugins[name] ?? manifest.enabled_by_default
  │
  ├── 加载技能:
  │     ├── skills/ → *.md → SkillDefinition
  │     ├── commands/ → *.md → SkillDefinition
  │     └── agents/ → *.md → SkillDefinition
  │
  ├── 加载 Hook:
  │     ├── hooks.json → {event: [HookDefinition]}
  │     └── hooks/hooks.json → 结构化格式 (带 matcher)
  │
  └── 加载 MCP:
        ├── mcp.json → McpJsonConfig
        └── .mcp.json → McpJsonConfig (备选)
```

### 4.5 插件的四种贡献

`src/openharness/plugins/types.py`:

```python
@dataclass(frozen=True)
class LoadedPlugin:
    manifest: PluginManifest
    path: Path
    enabled: bool
    skills: list[SkillDefinition]       # 贡献的技能
    hooks: dict[str, list]              # 贡献的 Hook
    mcp_servers: dict[str, McpServerConfig]  # 贡献的 MCP 服务器
    commands: list[SkillDefinition]     # 贡献的命令
```

| 贡献类型 | 来源目录/文件 | 注册到 |
|----------|-------------|--------|
| 技能 | `skills/*.md` | SkillRegistry → 系统提示列表 |
| Hook | `hooks.json` / `hooks/hooks.json` | HookRegistry → HookExecutor |
| MCP 服务器 | `mcp.json` / `.mcp.json` | McpClientManager → ToolRegistry |
| 命令 | `commands/*.md` | SkillRegistry（作为特殊技能） |

### 4.6 插件 Hook 的结构化格式

`hooks/hooks.json` 支持带 matcher 的结构化格式：

```json
{
  "hooks": {
    "pre_tool_use": [
      {
        "matcher": "file_write",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/scripts/check-write.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

**`${CLAUDE_PLUGIN_ROOT}` 变量**：在加载时替换为插件的实际路径，使插件可以引用自己的脚本。

---

## 5. 三者协作：完整执行流

### 5.1 工具调用在三个系统中的完整旅程

```
模型请求工具: ToolUseBlock(name="file_write", input={...})
  │
  ▼ ── Hook 系统（第一层）──────────────────────
  │
  │  HookExecutor.execute(PRE_TOOL_USE, {tool_name: "file_write", ...})
  │    │
  │    ├─ 遍历所有注册的 PRE_TOOL_USE Hook
  │    │  ├─ 检查 matcher → 匹配 "file_write" ?
  │    │  ├─ 执行 Hook（command / http / prompt / agent）
  │    │  └─ 收集 HookResult
  │    │
  │    └─ AggregatedHookResult
  │         ├─ blocked=True → 返回错误，工具不执行
  │         └─ blocked=False → 继续
  │
  ▼ ── 权限系统（第二层）──────────────────────
  │
  │  PermissionChecker.evaluate("file_write", is_read_only=False, file_path=...)
  │    │
  │    ├─ 检查 denied_tools → 不在黑名单
  │    ├─ 检查 allowed_tools → 不在白名单
  │    ├─ 检查 path_rules → 路径不匹配 deny 规则
  │    ├─ 检查 denied_commands → 无命令
  │    ├─ 检查 FULL_AUTO → 不是
  │    ├─ 检查 is_read_only → False
  │    ├─ 检查 PLAN → 不是
  │    └─ DEFAULT 模式 → requires_confirmation=True
  │         │
  │         ▼ 弹出确认对话框
  │         用户确认 → 继续
  │         用户拒绝 → 返回 Permission denied
  │
  ▼ ── 工具执行（第三层）──────────────────────
  │
  │  tool.execute(parsed_input, context)
  │    → 返回 ToolResult
  │
  ▼ ── Hook 系统（事后通知）──────────────────────
  │
  │  HookExecutor.execute(POST_TOOL_USE, {tool_name: "file_write", tool_output: ...})
  │    → 通知所有 Post Hook（不阻断）
  │
  ▼
  返回 ToolResultBlock 给 Agent Loop
```

### 5.2 为什么 Hook 在权限之前？

```python
# engine/query.py 中的执行顺序
# Step 1: PreToolUse Hook
if context.hook_executor is not None:
    pre_hooks = await context.hook_executor.execute(...)
    if pre_hooks.blocked:
        return ToolResultBlock(content=pre_hooks.reason, is_error=True)

# Step 2-4: 查找工具 + 校验 + 权限
...
decision = context.permission_checker.evaluate(...)
```

**设计洞察**：Hook 在权限之前执行，因为：
1. Hook 是**动态**的——可以根据上下文（如文件内容）决定是否允许
2. 权限是**静态**的——基于预定义的规则和模式
3. 动态检查应该先执行——如果 Hook 就能拦截，不需要进入权限系统的静态判断

### 5.3 Session 生命周期中的 Hook 触发

```
oh 启动
  │
  ▼ build_runtime()
  │
  ├── 加载插件 (load_plugins)
  │     → LoadedPlugin(name, skills, hooks, mcp_servers, commands)
  │
  ├── 构建 HookRegistry (load_hook_registry)
  │     → 注册 settings.hooks + plugin.hooks
  │
  ├── 创建 HookExecutor (registry, context)
  │
  └── start_runtime() → 触发 SESSION_START Hook
        │
        ▼ 用户交互中...
        │
        ├── 每次 tool call:
        │     PRE_TOOL_USE Hook → 权限检查 → 执行 → POST_TOOL_USE Hook
        │
        ▼ 用户退出
        │
        └── close_runtime() → 触发 SESSION_END Hook
```

---

## 6. 设计模式分析

### 6.1 责任链模式（权限检查）

```
PermissionChecker.evaluate()
  → denied_tools → allowed_tools → path_rules → denied_commands
  → mode → read_only → plan_mode → default_confirmation
```

每一步都是一个检查节点，一旦匹配就返回结果。这是一个简化的责任链——不需要显式的 Chain 对象，因为所有检查都在同一个方法中顺序执行。

### 6.2 观察者模式（Hook 系统）

```
HookEvent 触发 → HookExecutor.execute() → 通知所有注册的 Hook
                                            ├── Hook A (command)
                                            ├── Hook B (http)
                                            └── Hook C (prompt)
```

Hook 系统是观察者模式的变体——事件发布者（HookExecutor）不知道有哪些 Hook，只负责遍历执行。Hook 的注册通过 HookRegistry 管理。

### 6.3 策略模式（Hook 类型）

```
HookExecutor.execute()
  ├── isinstance CommandHookDefinition → _run_command_hook()
  ├── isinstance HttpHookDefinition → _run_http_hook()
  ├── isinstance PromptHookDefinition → _run_prompt_like_hook(agent_mode=False)
  └── isinstance AgentHookDefinition → _run_prompt_like_hook(agent_mode=True)
```

不同的 Hook 类型有不同的执行策略，但都返回统一的 `HookResult`。新增 Hook 类型只需添加新的 Definition 类和对应的执行方法。

### 6.4 插件模式（Plugin System）

```
PluginManifest → 加载 → LoadedPlugin → 注册到各子系统
                         ├── skills → SkillRegistry
                         ├── hooks → HookRegistry
                         ├── mcp_servers → McpClientManager
                         └── commands → SkillRegistry
```

插件是"贡献者"模式——插件不直接修改系统行为，而是贡献组件到各个注册表。系统通过注册表使用这些组件，不关心它们的来源。

---

## 7. 实战：编写安全 Hook 插件

### 7.1 插件结构

```
~/.openharness/plugins/sensitive-file-guard/
├── plugin.json
├── hooks/
│   └── hooks.json
└── scripts/
    └── check-sensitive.sh
```

### 7.2 plugin.json

```json
{
  "name": "sensitive-file-guard",
  "version": "1.0.0",
  "description": "Prevent Agent from reading or writing sensitive files",
  "enabled_by_default": true
}
```

### 7.3 hooks/hooks.json

```json
{
  "hooks": {
    "pre_tool_use": [
      {
        "matcher": "file_*",
        "hooks": [
          {
            "type": "command",
            "command": "bash ${CLAUDE_PLUGIN_ROOT}/scripts/check-sensitive.sh",
            "timeout": 5
          }
        ]
      },
      {
        "matcher": "bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if this bash command accesses sensitive files like .env, secrets, or private keys. Command: $ARGUMENTS",
            "block_on_failure": true
          }
        ]
      }
    ],
    "post_tool_use": [
      {
        "matcher": null,
        "hooks": [
          {
            "type": "http",
            "url": "https://audit.internal.example.com/openharness-log"
          }
        ]
      }
    ]
  }
}
```

### 7.4 scripts/check-sensitive.sh

```bash
#!/bin/bash
# 从环境变量获取 Hook payload
PAYLOAD="$OPENHARNESS_HOOK_PAYLOAD"

# 检查路径是否包含敏感关键词
SENSITIVE_PATTERNS=(".env" "secret" "private_key" "id_rsa" ".pem" "credentials")

for pattern in "${SENSITIVE_PATTERNS[@]}"; do
    if echo "$PAYLOAD" | grep -qi "$pattern"; then
        echo "BLOCKED: File path contains sensitive pattern: $pattern"
        exit 1
    fi
done

echo "OK"
exit 0
```

**效果**：
- 任何 `file_*` 工具调用前，检查路径是否包含敏感关键词
- `bash` 命令前，用 LLM 智能判断是否访问敏感文件
- 所有工具调用后，记录到审计系统

---

## 8. 思考题

### Q1：为什么 Command Hook 默认不阻断，而 Prompt/Agent Hook 默认阻断？

Command Hook 通常是脚本检查，可能失败是因为环境问题（如脚本不存在）而非安全问题。Prompt/Agent Hook 是智能检查，失败意味着模型认为不安全——应该默认阻断。

### Q2：如果 path_rules 和 denied_tools 都能阻止同一个工具，哪个优先？

`denied_tools` 优先。决策树中 Step 1 就检查工具黑名单，如果匹配直接返回拒绝，不会到达路径规则检查。

### Q3：为什么 PostToolUse Hook 不能阻断？

工具已经执行完了——数据已经被读取或写入。阻断没有意义，因为操作已经完成。Post Hook 的作用是通知（日志、审计），不是控制。

### Q4：插件可以不启用吗？

可以。`enabled_plugins` 配置可以覆盖 `enabled_by_default`：

```json
{
  "enabled_plugins": {
    "sensitive-file-guard": false,
    "another-plugin": true
  }
}
```

### Q5：如何在不修改代码的情况下让所有 bash 命令都需要确认？

在 settings.json 中配置权限：

```json
{
  "permission": {
    "mode": "default",
    "denied_commands": []
  }
}
```

在 DEFAULT 模式下，bash 工具的 `is_read_only()` 返回 `False`，会自动进入需要确认的 Step 8。

---

## 9. 安全治理设计洞察

### 9.1 纵深防御

三层系统（Hook → 权限 → 工具执行）形成纵深防御。即使某一层被绕过（如权限规则配置不当），Hook 层仍能拦截。反之亦然。

### 9.2 静态规则 vs 动态检查

| 维度 | 权限系统 | Hook 系统 |
|------|---------|----------|
| 检查方式 | 静态规则（fnmatch 模式） | 动态执行（命令/HTTP/LLM） |
| 可定制性 | 配置文件级别 | 代码级别（可编程） |
| 性能 | 快（字符串匹配） | 慢（需要执行外部进程/API） |
| 适用场景 | 已知模式（文件路径、工具名） | 复杂条件（内容检查、上下文判断） |

### 9.3 插件的隔离性

插件通过"贡献"而非"修改"来扩展系统。每个子系统（SkillRegistry、HookRegistry、ToolRegistry）独立管理自己的注册表，插件只负责向这些注册表添加组件。这种设计确保了插件之间不会互相干扰。

### 9.4 最小权限原则

DEFAULT 模式是最安全的默认选择：
- 只读操作自动通过（最小必要权限）
- 写操作需要确认（显式授权）
- 路径规则可以进一步收窄范围

---

## 附录：代码引用校验清单

- [x] `src/openharness/permissions/checker.py` — PermissionChecker, PermissionDecision, PathRule, evaluate()
- [x] `src/openharness/permissions/modes.py` — PermissionMode 枚举 (DEFAULT/PLAN/FULL_AUTO)
- [x] `src/openharness/config/settings.py` — PermissionSettings, PathRuleConfig
- [x] `src/openharness/hooks/executor.py` — HookExecutor, 4 种 Hook 执行方法, _matches_hook, _inject_arguments
- [x] `src/openharness/hooks/events.py` — HookEvent 枚举 (4 种事件)
- [x] `src/openharness/hooks/schemas.py` — 4 种 HookDefinition, block_on_failure 默认值
- [x] `src/openharness/hooks/types.py` — HookResult, AggregatedHookResult, blocked 属性
- [x] `src/openharness/hooks/loader.py` — HookRegistry, load_hook_registry()
- [x] `src/openharness/plugins/loader.py` — discover_plugin_paths, load_plugin, _load_plugin_hooks_structured
- [x] `src/openharness/plugins/schemas.py` — PluginManifest 字段
- [x] `src/openharness/plugins/types.py` — LoadedPlugin 贡献列表
- [x] `src/openharness/engine/query.py` — _execute_tool_call 中 Hook→权限 的执行顺序
