# #10 构建你自己的 Agent Harness

> 从零构建一个 200 行的最小 Agent，然后逐步增强到生产级水平——这是你从学习者变成实践者的终极练习。
> 所有内容基于 OpenHarness v0.1.1 架构理念校准。

---

## 1. 最小 Agent：200 行代码

以下是一个功能完整的 Agent Harness，包含 LLM 调用、工具执行、对话循环和简单权限检查。它只有约 200 行，但涵盖了 Agent 的核心概念。

### 1.1 完整代码

```python
"""
mini_harness.py — 一个 200 行的最小 Agent Harness
基于 OpenHarness 架构理念，用最少的代码演示 Agent 的核心机制。
运行: ANTHROPIC_API_KEY=xxx python mini_harness.py
"""

import asyncio
import json
from typing import Any

import anthropic
from pydantic import BaseModel, Field


# ═══════════════════════════════════════════════════
# 1. 消息模型 (对应 openharness/engine/messages.py)
# ═══════════════════════════════════════════════════

class ContentBlock:
    """内容块的基类。"""
    pass

class TextBlock(ContentBlock):
    def __init__(self, text: str):
        self.text = text
    def to_api(self) -> dict:
        return {"type": "text", "text": self.text}

class ToolUseBlock(ContentBlock):
    def __init__(self, id: str, name: str, input: dict):
        self.id = id
        self.name = name
        self.input = input
    def to_api(self) -> dict:
        return {"type": "tool_use", "id": self.id, "name": self.name, "input": self.input}

class ToolResultBlock(ContentBlock):
    def __init__(self, tool_use_id: str, content: str, is_error: bool = False):
        self.tool_use_id = tool_use_id
        self.content = content
        self.is_error = is_error
    def to_api(self) -> dict:
        return {"type": "tool_result", "tool_use_id": self.tool_use_id,
                "content": self.content, "is_error": self.is_error}

class Message:
    """一条对话消息。"""
    def __init__(self, role: str, content: list[ContentBlock]):
        self.role = role
        self.content = content

    def to_api(self) -> dict:
        return {"role": self.role, "content": [b.to_api() for b in self.content]}

    @property
    def tool_uses(self) -> list[ToolUseBlock]:
        return [b for b in self.content if isinstance(b, ToolUseBlock)]

    @property
    def text(self) -> str:
        return "".join(b.text for b in self.content if isinstance(b, TextBlock))


# ═══════════════════════════════════════════════════
# 2. 工具系统 (对应 openharness/tools/base.py)
# ═══════════════════════════════════════════════════

class ToolResult:
    def __init__(self, output: str, is_error: bool = False):
        self.output = output
        self.is_error = is_error

class BaseTool:
    """所有工具的基类。"""
    name: str
    description: str

    def schema(self) -> dict:
        """返回 Anthropic API 格式的工具定义。"""
        raise NotImplementedError

    async def execute(self, arguments: dict) -> ToolResult:
        """执行工具。"""
        raise NotImplementedError

    def is_read_only(self) -> bool:
        return False


class ReadFileTool(BaseTool):
    name = "read_file"
    description = "读取指定路径的文件内容"

    class Input(BaseModel):
        file_path: str = Field(description="要读取的文件路径")

    def schema(self) -> dict:
        return {
            "name": self.name,
            "description": self.description,
            "input_schema": self.Input.model_json_schema(),
        }

    async def execute(self, arguments: dict) -> ToolResult:
        try:
            parsed = self.Input.model_validate(arguments)
            with open(parsed.file_path, "r") as f:
                return ToolResult(output=f.read()[:10000])
        except Exception as e:
            return ToolResult(output=str(e), is_error=True)

    def is_read_only(self) -> bool:
        return True


class BashTool(BaseTool):
    name = "bash"
    description = "执行 shell 命令"

    class Input(BaseModel):
        command: str = Field(description="要执行的 shell 命令")

    def schema(self) -> dict:
        return {
            "name": self.name,
            "description": self.description,
            "input_schema": self.Input.model_json_schema(),
        }

    async def execute(self, arguments: dict) -> ToolResult:
        try:
            parsed = self.Input.model_validate(arguments)
            proc = await asyncio.create_subprocess_shell(
                parsed.command,
                stdout=asyncio.subprocess.PIPE,
                stderr=asyncio.subprocess.PIPE,
            )
            stdout, stderr = await asyncio.wait_for(proc.communicate(), timeout=30)
            output = stdout.decode() + stderr.decode()
            return ToolResult(output=output[:10000])
        except Exception as e:
            return ToolResult(output=str(e), is_error=True)


class ToolRegistry:
    """工具注册表。"""
    def __init__(self):
        self._tools: dict[str, BaseTool] = {}

    def register(self, tool: BaseTool):
        self._tools[tool.name] = tool

    def get(self, name: str) -> BaseTool | None:
        return self._tools.get(name)

    def schemas(self) -> list[dict]:
        return [t.schema() for t in self._tools.values()]


# ═══════════════════════════════════════════════════
# 3. 权限检查 (对应 openharness/permissions/checker.py)
# ═══════════════════════════════════════════════════

def check_permission(tool: BaseTool, auto_approve_readonly: bool = True) -> bool:
    """简单的权限检查：只读工具自动通过，写操作需要确认。"""
    if auto_approve_readonly and tool.is_read_only():
        return True
    response = input(f"  允许执行 {tool.name}? (y/n): ").strip().lower()
    return response in ("y", "yes")


# ═══════════════════════════════════════════════════
# 4. Agent Loop (对应 openharness/engine/query.py)
# ═══════════════════════════════════════════════════

SYSTEM_PROMPT = """你是一个 AI 编程助手。你可以使用工具来帮助用户。
先理解需求，再选择合适的工具执行操作。"""

async def run_agent(
    client: anthropic.AsyncAnthropic,
    registry: ToolRegistry,
    messages: list[Message],
    model: str = "claude-sonnet-4-6",
    max_turns: int = 10,
):
    """核心 Agent Loop——不断循环直到模型停止请求工具。"""
    for turn in range(max_turns):
        print(f"\n--- Turn {turn + 1} ---")

        # ① 调用 LLM API
        response = await client.messages.create(
            model=model,
            max_tokens=4096,
            system=SYSTEM_PROMPT,
            tools=registry.schemas(),
            messages=[m.to_api() for m in messages],
        )

        # ② 将 API 响应转换为本地消息
        assistant_content: list[ContentBlock] = []
        for block in response.content:
            if block.type == "text":
                print(f"  模型: {block.text}")
                assistant_content.append(TextBlock(text=block.text))
            elif block.type == "tool_use":
                print(f"  工具调用: {block.name}({json.dumps(block.input, ensure_ascii=False)})")
                assistant_content.append(ToolUseBlock(id=block.id, name=block.name, input=block.input))

        messages.append(Message(role="assistant", content=assistant_content))

        # ③ 检查是否需要工具调用
        if response.stop_reason != "tool_use":
            print("\n[Agent 完成]")
            return  # 模型不再请求工具 → 循环结束

        # ④ 执行每个工具调用
        results: list[ToolResultBlock] = []
        for tool_use in messages[-1].tool_uses:
            tool = registry.get(tool_use.name)

            if tool is None:
                results.append(ToolResultBlock(
                    tool_use_id=tool_use.id, content=f"Unknown tool: {tool_use.name}", is_error=True
                ))
                continue

            # 权限检查
            if not check_permission(tool):
                results.append(ToolResultBlock(
                    tool_use_id=tool_use.id, content="Permission denied", is_error=True
                ))
                continue

            # 执行工具
            result = await tool.execute(tool_use.input)
            print(f"  结果: {result.output[:200]}...")
            results.append(ToolResultBlock(
                tool_use_id=tool_use.id, content=result.output, is_error=result.is_error
            ))

        # ⑤ 将工具结果追加到消息历史
        messages.append(Message(role="user", content=results))
        # → 回到 ① 继续循环

    print(f"\n[达到最大轮次限制: {max_turns}]")


# ═══════════════════════════════════════════════════
# 5. 主函数
# ═══════════════════════════════════════════════════

async def main():
    # 组装工具注册表
    registry = ToolRegistry()
    registry.register(ReadFileTool())
    registry.register(BashTool())

    # 创建 API 客户端
    client = anthropic.AsyncAnthropic()

    # 对话历史
    messages: list[Message] = []

    print("Mini Harness — 输入 'quit' 退出")
    print("=" * 40)

    while True:
        user_input = input("\n你: ").strip()
        if user_input.lower() in ("quit", "exit", "q"):
            break
        if not user_input:
            continue

        # 添加用户消息
        messages.append(Message(role="user", content=[TextBlock(text=user_input)]))

        # 运行 Agent Loop
        await run_agent(client, registry, messages)

        # 保留最近 20 条消息（避免 Token 溢出）
        if len(messages) > 20:
            messages = messages[-20:]

if __name__ == "__main__":
    asyncio.run(main())
```

### 1.2 架构对照

这个最小实现与 OpenHarness 的对应关系：

| 最小版组件 | OpenHarness 对应 | 文件 |
|-----------|-----------------|------|
| `ContentBlock` 类族 | `engine/messages.py` | TextBlock/ToolUseBlock/ToolResultBlock |
| `BaseTool` | `tools/base.py:BaseTool` | 工具抽象基类 |
| `ToolRegistry` | `tools/base.py:ToolRegistry` | 工具注册表 |
| `check_permission()` | `permissions/checker.py:PermissionChecker` | 权限检查 |
| `run_agent()` | `engine/query.py:run_query()` | Agent Loop 循环 |
| `SYSTEM_PROMPT` | `prompts/system_prompt.py` | 系统提示 |

---

## 2. 逐步增强路线图

从 200 行最小版到生产级，需要 5 个增强步骤：

### Step 1: +流式输出（约 50 行增量）

**OpenHarness 对应：** `engine/query.py` + `engine/stream_events.py`

```python
# 增强：使用流式 API，实时显示模型输出
async def run_agent_streaming(client, registry, messages, ...):
    async with client.messages.stream(...) as stream:
        async for event in stream:
            if event.type == "text":
                print(event.text, end="", flush=True)  # 实时输出
            elif event.type == "tool_use":
                # 收集工具调用
                ...
    # 流式结束后处理工具调用
```

**设计洞察：** 流式不是"更快"，而是"更早"——用户在模型生成时就看到输出，而不是等全部生成完才看到。

### Step 2: +持久记忆（约 80 行增量）

**OpenHarness 对应：** `memory/` 模块

```python
# 增强：添加记忆系统
import os

MEMORY_DIR = os.path.expanduser("~/.mini_harness/memory/")

def save_memory(title: str, content: str):
    os.makedirs(MEMORY_DIR, exist_ok=True)
    slug = title.lower().replace(" ", "_")
    with open(f"{MEMORY_DIR}{slug}.md", "w") as f:
        f.write(content)

def search_memory(query: str, max_results: int = 3) -> list[str]:
    tokens = set(query.lower().split())
    results = []
    for f in os.listdir(MEMORY_DIR):
        if not f.endswith(".md"):
            continue
        with open(f"{MEMORY_DIR}{f}") as fh:
            text = fh.read().lower()
            score = sum(1 for t in tokens if t in text)
            if score > 0:
                results.append((score, text))
    results.sort(reverse=True)
    return [text for _, text in results[:max_results]]
```

**设计洞察：** 文件系统即数据库——简单、透明、可编辑。

### Step 3: +技能系统（约 60 行增量）

**OpenHarness 对应：** `skills/` 模块

```python
# 增强：按需加载技能
SKILLS_DIR = os.path.expanduser("~/.mini_harness/skills/")

def list_skills() -> list[dict]:
    skills = []
    for f in sorted(Path(SKILLS_DIR).glob("*.md")):
        content = f.read_text()
        # 解析 YAML frontmatter
        name = f.stem
        desc = content.split("\n")[0] if content else ""
        skills.append({"name": name, "description": desc})
    return skills

def load_skill(name: str) -> str | None:
    path = Path(SKILLS_DIR) / f"{name}.md"
    if path.exists():
        return path.read_text()
    return None

# 在系统提示中注入技能列表
def build_system_prompt() -> str:
    skills = list_skills()
    skill_lines = "\n".join(f"- {s['name']}: {s['description']}" for s in skills)
    return f"{BASE_PROMPT}\n\nAvailable skills:\n{skill_lines}"
```

**设计洞察：** 列出而非加载——只展示目录，按需加载全文。

### Step 4: +Hook 生命周期（约 100 行增量）

**OpenHarness 对应：** `hooks/` 模块

```python
# 增强：工具执行前后触发 Hook
from enum import Enum
from typing import Callable, Awaitable

class HookEvent(str, Enum):
    PRE_TOOL_USE = "pre_tool_use"
    POST_TOOL_USE = "post_tool_use"

Hook = Callable[[str, dict], Awaitable[str | None]]  # 返回 None=通过，str=阻断原因

class HookExecutor:
    def __init__(self):
        self._hooks: dict[HookEvent, list[Hook]] = {e: [] for e in HookEvent}

    def register(self, event: HookEvent, hook: Hook):
        self._hooks[event].append(hook)

    async def execute(self, event: HookEvent, payload: dict) -> str | None:
        for hook in self._hooks[event]:
            result = await hook(event.value, payload)
            if result is not None:
                return result  # 阻断
        return None  # 通过

# 注册一个安全 Hook
async def block_sensitive_files(event: str, payload: dict) -> str | None:
    tool_name = payload.get("tool_name", "")
    file_path = payload.get("tool_input", {}).get("file_path", "")
    sensitive = ["/etc/passwd", "/etc/shadow", ".env"]
    if any(s in file_path for s in sensitive):
        return f"Blocked: {file_path} is a sensitive file"
    return None
```

**设计洞察：** Hook 是"中间件"模式——在工具执行前后插入自定义逻辑，不修改工具本身。

### Step 5: +多 Agent 协调（约 120 行增量）

**OpenHarness 对应：** `coordinator/` + `bridge/` + `tasks/` 模块

```python
# 增强：生成子 Agent 处理独立任务
async def spawn_sub_agent(client, registry, prompt: str) -> str:
    """在独立的消息上下文中运行一个子 Agent。"""
    messages = [Message(role="user", content=[TextBlock(text=prompt)])]
    await run_agent(client, registry, messages, max_turns=5)
    # 返回最后一条助手消息的文本
    for msg in reversed(messages):
        if msg.role == "assistant" and msg.text:
            return msg.text
    return "(no output)"

# 并行执行多个子任务
async def parallel_tasks(client, registry, tasks: list[str]) -> list[str]:
    """并行运行多个子 Agent 任务。"""
    return await asyncio.gather(*[
        spawn_sub_agent(client, registry, task) for task in tasks
    ])
```

**设计洞察：** `asyncio.gather()` 是并行 Agent 的关键——多个独立任务同时执行，总耗时约等于最慢的那个。

---

## 3. 增强路线图总结

```
200 行最小版
  │ 包含: Agent Loop + 工具系统 + 权限检查
  │ 缺少: 流式、记忆、技能、Hook、多Agent
  │
  ▼ +Step 1: 流式输出 (~50 行)
  │ 效果: 用户实时看到模型输出
  │
  ▼ +Step 2: 持久记忆 (~80 行)
  │ 效果: Agent 能跨会话记住知识
  │
  ▼ +Step 3: 技能系统 (~60 行)
  │ 效果: 按需加载领域知识
  │
  ▼ +Step 4: Hook 生命周期 (~100 行)
  │ 效果: 工具执行前后触发自定义逻辑
  │
  ▼ +Step 5: 多 Agent 协调 (~120 行)
  │ 效果: 并行处理独立任务
  │
  ▼
~600 行增强版
  │ 已经具备 OpenHarness 80% 的核心能力
  │ 剩余 20%: MCP 协议、React TUI、认证系统、沙箱等
```

---

## 4. 设计决策回顾

OpenHarness 每个子系统都面临设计取舍。以下是关键决策及其替代方案：

### 4.1 为什么用 Pydantic 而非原生 dict？

| 选择 | 优点 | 缺点 |
|------|------|------|
| **Pydantic（选定）** | 自动校验、JSON Schema 生成、类型安全 | 额外依赖 |
| 原生 dict | 无依赖 | 需要手动校验，无法自动生成 Schema |

**为什么选 Pydantic：** LLM 生成的工具参数不可信，必须校验。Pydantic 的 `model_validate()` 和 `model_json_schema()` 一举两得——既校验输入，又生成模型能理解的工具描述。

### 4.2 为什么记忆用文件系统而非数据库？

| 选择 | 优点 | 缺点 |
|------|------|------|
| **文件系统（选定）** | 透明、可编辑、可 git 管理 | 搜索性能有限 |
| SQLite | 查询快 | 不透明，需要专门工具查看 |
| 向量数据库 | 语义搜索 | 额外服务、复杂度高 |

**为什么选文件系统：** OpenHarness 的定位是教学和研究。文件系统最直观——用户可以直接打开 `.md` 文件查看和编辑记忆。

### 4.3 为什么搜索用 Token 重叠而非向量搜索？

| 选择 | 优点 | 缺点 |
|------|------|------|
| **Token 重叠（选定）** | 零依赖、可预测 | 无语义理解 |
| TF-IDF | 无需嵌入模型 | 无语义理解 |
| 向量搜索 | 语义匹配 | 需要嵌入模型 |

**为什么选 Token 重叠：** 对小规模记忆（<100 个文件）足够用。如果未来需要更好的搜索，可以替换为向量搜索而不影响其他模块。

### 4.4 为什么 Hook 可以阻断而不仅仅是通知？

```python
# PreToolUse Hook 返回结果
if pre_hooks.blocked:
    return ToolResultBlock(content=pre_hooks.reason, is_error=True)
```

**设计洞察：** 如果 Hook 只能通知不能阻断，安全性就完全依赖权限系统——而权限系统是静态规则。Hook 的阻断能力让你可以编写动态的安全策略（如"检查文件内容是否包含密钥"）。

---

## 5. 中级 AI Agent 工程师能力清单

完成本系列 10 篇文档的学习后，你应该能够自检以下能力：

### 5.1 核心理解

- [ ] 理解 Agent Loop 的本质是"循环 + 工具调用 + 条件终止"
- [ ] 能画出从用户输入到模型响应的完整数据流图
- [ ] 理解消息模型（TextBlock/ToolUseBlock/ToolResultBlock）的作用
- [ ] 能解释流式事件体系的设计意义

### 5.2 工具设计

- [ ] 能设计工具抽象（BaseTool 模式：name + description + input_model + execute）
- [ ] 理解 Pydantic 在工具系统中的双重角色（校验 + Schema 生成）
- [ ] 能解释 `is_read_only()` 如何与权限系统协作
- [ ] 能编写自定义工具并注册到工具注册表

### 5.3 上下文工程

- [ ] 理解系统提示的分层组装（始终注入 vs 条件注入 vs 按需加载）
- [ ] 能设计项目 CLAUDE.md 的最佳实践
- [ ] 理解记忆搜索的启发式算法和局限性
- [ ] 能解释技能"列出而非加载"的设计哲学

### 5.4 安全治理

- [ ] 能画出权限检查的 8 步决策树
- [ ] 理解 Hook 的 4 种类型和执行生命周期
- [ ] 能编写自定义 Hook 和插件
- [ ] 理解权限、Hook、插件三者的协作关系

### 5.5 架构能力

- [ ] 理解 MCP 协议的客户端-服务器模型
- [ ] 能解释多 Agent 协调的并行执行机制（asyncio.gather）
- [ ] 理解 Bridge Session 的隔离设计
- [ ] **能从零构建一个功能完整的 Agent Harness**

---

## 6. 推荐进阶学习路径

完成本系列后，以下方向可以继续深入：

### 6.1 Agent 框架对比研究

| 框架 | 特点 | 学习重点 |
|------|------|---------|
| **OpenHarness** | 轻量、Python、教学向 | Agent Harness 核心模式 |
| **Claude Code** | 生产级、TypeScript | 企业级工程实践 |
| **LangChain/LangGraph** | 链式编排、图结构 | 复杂工作流编排 |
| **AutoGen** | 多 Agent 对话 | Agent 间通信模式 |
| **CrewAI** | 角色扮演、团队协作 | 团队协调模式 |

### 6.2 深入方向

1. **Prompt Engineering 2.0** — 学习如何设计更有效的系统提示（Chain-of-Thought、ReAct、Reflexion）
2. **RAG (检索增强生成)** — 用向量数据库替代 Token 重叠搜索
3. **Agent 评估** — 如何量化评估 Agent 的表现（准确率、效率、安全性）
4. **Multi-Agent 编排** — 学习更复杂的协调模式（层次化、去中心化）
5. **Agent 安全** — Prompt 注入防御、权限最小化原则、审计日志

### 6.3 实战项目建议

1. **个人编码助手** — 基于最小 Agent，添加你常用的工具和技能
2. **文档问答系统** — 结合 RAG，让 Agent 回答项目文档相关的问题
3. **自动化测试 Agent** — 专门用于编写和运行测试的 Agent
4. **代码审查 Agent** — 自动审查 PR，输出结构化审查报告

---

## 7. 本系列回顾

```
Phase 1: 宏观认知           Phase 2: 核心引擎          Phase 3: 上下文
┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
│ #01 架构全景图    │      │ #03 Agent Loop   │      │ #05 上下文工程   │
│ → 10大子系统     │      │ → 循环核心       │      │ → 8层组装        │
│ → 入口追踪       │      │ → 7步管线        │      │ → CLAUDE.md      │
│                  │      │                  │      │                  │
│ #02 数据流旅程   │      │ #04 工具系统     │      │ #06 记忆与技能   │
│ → 消息模型       │      │ → BaseTool       │      │ → 持久化记忆     │
│ → 流式事件       │      │ → 43+工具分类    │      │ → 按需加载       │
└──────────────────┘      └──────────────────┘      └──────────────────┘

Phase 4: 治理与扩展         Phase 5: 高级主题
┌──────────────────┐      ┌──────────────────┐
│ #07 安全治理      │      │ #09 多Agent协调  │
│ → 权限8步检查    │      │ → 子Agent生成    │
│ → Hook生命周期   │      │ → 团队协调       │
│                  │      │                  │
│ #08 MCP协议      │      │ #10 构建你的Agent│
│ → 外部集成       │      │ → 200行最小版    │
│ → 动态工具注册   │      │ → 逐步增强       │
└──────────────────┘      └──────────────────┘
```

**恭喜你完成了完整的学习旅程！**

从一个只知道用 Claude Code 的用户，到理解 Agent 内部原理、能设计工具系统、能编写安全 Hook、能从零构建 Agent Harness 的中级工程师——这 10 篇文档覆盖了你需要的所有核心知识。

记住：**模型是 Agent 的大脑，但 Harness 才是让大脑变成帮手的全部基础设施。**

---

## 附录：代码引用校验清单

本篇代码示例与 OpenHarness 架构理念对照：

- [x] Agent Loop 循环结构与 `engine/query.py:run_query()` 一致
- [x] BaseTool 模式与 `tools/base.py:BaseTool` 一致
- [x] ToolRegistry 模式与 `tools/base.py:ToolRegistry` 一致
- [x] 权限检查逻辑与 `permissions/checker.py:PermissionChecker.evaluate()` 一致
- [x] 消息模型与 `engine/messages.py` 一致（TextBlock/ToolUseBlock/ToolResultBlock）
- [x] 记忆文件存储与 `memory/manager.py:add_memory_entry()` 模式一致
- [x] 技能加载与 `skills/loader.py:load_skill_registry()` 模式一致
- [x] Hook 模式与 `hooks/executor.py:HookExecutor` 一致
- [x] 并行执行与 `engine/query.py:asyncio.gather()` 一致
- [x] 设计决策分析基于各模块的实际代码
