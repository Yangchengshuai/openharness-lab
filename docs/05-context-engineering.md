# #05 上下文工程：系统提示的组装艺术

> 理解 OpenHarness 如何将分散的信息组装成一条完整的系统提示——这是 Agent 的"灵魂"。
> 所有内容基于 OpenHarness v0.1.1 源码校准。

---

## 1. 什么是"上下文工程"？

你可能听说过"提示工程"（Prompt Engineering）——研究如何写好一句提示词。但 **上下文工程** 是更高层次的概念：

**提示工程**：怎么写一句话让模型回答得更好
**上下文工程**：怎么组装一整段系统级上下文，让 Agent 知道自己是谁、能做什么、应该怎么做

OpenHarness 的系统提示不是一句静态文字，而是**动态组装的多层结构**，每次用户发消息时都会重新构建。这保证了 Agent 始终拥有最新的项目信息和记忆。

---

## 2. 系统提示的 8 层组装

`src/openharness/prompts/context.py:34-101` 中的 `build_runtime_system_prompt()` 是组装入口：

```python
def build_runtime_system_prompt(
    settings: Settings,
    *,
    cwd: str | Path,
    latest_user_prompt: str | None = None,
) -> str:
    sections = [build_system_prompt(custom_prompt=settings.system_prompt, cwd=str(cwd))]
    # ... 逐层追加 sections
    return "\n\n".join(section for section in sections if section.strip())
```

### 8 层组装顺序图

```
┌─────────────────────────────────────────────────────┐
│ Layer 1: Base System Prompt                         │
│ "You are OpenHarness, an AI coding assistant..."    │
│ 文件: prompts/system_prompt.py:_BASE_SYSTEM_PROMPT  │
├─────────────────────────────────────────────────────┤
│ Layer 2: Environment Info                           │
│ "OS: Darwin 25.2.0, Shell: zsh, CWD: /home/..."    │
│ 文件: prompts/system_prompt.py:_format_environment  │
├─────────────────────────────────────────────────────┤
│ Layer 3: Session Mode (仅 Fast Mode)                │
│ "Fast mode is enabled. Prefer concise replies..."   │
│ 触发: settings.fast_mode == True                    │
├─────────────────────────────────────────────────────┤
│ Layer 4: Reasoning Settings                         │
│ "Effort: medium, Passes: 1"                         │
│ 来源: settings.effort, settings.passes              │
├─────────────────────────────────────────────────────┤
│ Layer 5: Available Skills                           │
│ "- commit: Create clean git commits..."              │
│ 文件: prompts/context.py:_build_skills_section()    │
├─────────────────────────────────────────────────────┤
│ Layer 6: CLAUDE.md Project Instructions             │
│ 项目编码规范、约定、架构说明...                       │
│ 文件: prompts/claudemd.py:load_claude_md_prompt()   │
├─────────────────────────────────────────────────────┤
│ Layer 7: Issue / PR Context                         │
│ ".openharness/issue.md" 和 ".openharness/pr_..."    │
│ 截断: max 12000 字符                                │
├─────────────────────────────────────────────────────┤
│ Layer 8: Memory + Relevant Memories                 │
│ MEMORY.md 索引 + 按用户提示检索的相关记忆             │
│ 文件: memory/memdir.py, memory/search.py            │
└─────────────────────────────────────────────────────┘
```

---

## 3. Layer 1-2：基础身份 + 环境信息

### 3.1 基础系统提示

`src/openharness/prompts/system_prompt.py:11-55`

这是 OpenHarness 的"人格"定义，包含 6 个关键指令区块：

| 区块 | 内容 | 设计目的 |
|------|------|---------|
| **System** | 工具需要用户确认、注意 prompt 注入 | 安全意识 |
| **Doing tasks** | 先读再改、不要过度工程、不要加无用功能 | 代码质量 |
| **Executing with care** | 不可逆操作要确认、不随意删东西 | 操作安全 |
| **Using tools** | 优先用专用工具而非 Bash | 工具选择 |
| **Tone and style** | 简洁、直接、不废话 | 用户体验 |

**关键设计决策**：这个提示词是**可替换的**。如果 `settings.system_prompt` 不为 None，整个基础提示会被替换：

```python
base = custom_prompt if custom_prompt is not None else _BASE_SYSTEM_PROMPT
```

### 3.2 环境信息

```python
def _format_environment_section(env: EnvironmentInfo) -> str:
    lines = [
        "# Environment",
        f"- OS: {env.os_name} {env.os_version}",
        f"- Architecture: {env.platform_machine}",
        f"- Shell: {env.shell}",
        f"- Working directory: {env.cwd}",
        f"- Date: {env.date}",
        f"- Python: {env.python_version}",
    ]
    if env.is_git_repo:
        git_line = "- Git: yes"
        if env.git_branch:
            git_line += f" (branch: {env.git_branch})"
        lines.append(git_line)
```

**为什么告诉模型这些信息？**
- **OS + Shell**：让模型生成正确的命令（Linux 用 `ls`，Windows 用 `dir`）
- **CWD**：让模型知道当前在哪个目录
- **Git branch**：让模型在提交时使用正确的分支名
- **Date**：让模型知道当前日期

---

## 4. Layer 3-4：会话模式与推理设置

### 4.1 Fast Mode

```python
if settings.fast_mode:
    sections.append(
        "# Session Mode\n"
        "Fast mode is enabled. Prefer concise replies, "
        "minimal tool use, and quicker progress over exhaustive exploration."
    )
```

Fast Mode 不是一个技术开关——它是一段**注入到系统提示中的指令**。模型看到这段话后，会倾向于更简短的回复和更少的工具调用。

### 4.2 Reasoning Settings

```python
sections.append(
    "# Reasoning Settings\n"
    f"- Effort: {settings.effort}\n"
    f"- Passes: {settings.passes}\n"
    "Adjust depth and iteration count to match these settings..."
)
```

| 设置 | 可选值 | 含义 |
|------|--------|------|
| Effort | low/medium/high/max | 模型应该花多少"力气" |
| Passes | 1/2/3... | 模型可以反复修改几次 |

---

## 5. Layer 5：技能列表

```python
def _build_skills_section(cwd: str | Path) -> str | None:
    registry = load_skill_registry(cwd)
    skills = registry.list_skills()
    if not skills:
        return None
    lines = [
        "# Available Skills",
        "",
        "The following skills are available via the `skill` tool...",
    ]
    for skill in skills:
        lines.append(f"- **{skill.name}**: {skill.description}")
    return "\n".join(lines)
```

**关键设计哲学：列出而非加载。**

系统提示只列出技能名称和简短描述（一行），不加载完整内容。当模型判断需要某个技能时，通过 `skill` 工具**按需加载**完整指令。这样节省了系统提示的 Token 消耗。

```
系统提示中看到的：               按需加载后的：
──────────────────────────────────────────────────
- commit: Create git commits  →  200+ 行详细指令
- review: Review code         →  300+ 行审查清单
- debug: Diagnose bugs        →  150+ 行调试流程
```

---

## 6. Layer 6：CLAUDE.md 项目指令

### 6.1 发现机制

`src/openharness/prompts/claudemd.py:8-33`

CLAUDE.md 文件的发现算法是一个**从当前目录向上遍历目录树**的搜索：

```python
def discover_claude_md_files(cwd: str | Path) -> list[Path]:
    current = Path(cwd).resolve()
    results: list[Path] = []
    seen: set[Path] = set()

    for directory in [current, *current.parents]:
        # 检查两个位置
        for candidate in (
            directory / "CLAUDE.md",           # 项目根目录
            directory / ".claude" / "CLAUDE.md", # .claude 子目录
        ):
            if candidate.exists() and candidate not in seen:
                results.append(candidate)
                seen.add(candidate)

        # 检查 .claude/rules/ 目录下的所有 .md 文件
        rules_dir = directory / ".claude" / "rules"
        if rules_dir.is_dir():
            for rule in sorted(rules_dir.glob("*.md")):
                if rule not in seen:
                    results.append(rule)
                    seen.add(rule)

        # 到达文件系统根目录时停止
        if directory.parent == directory:
            break

    return results
```

### 6.2 搜索路径可视化

假设你在 `/home/user/projects/myapp/src/` 目录下运行 `oh`：

```
/home/user/projects/myapp/src/     ← 从这里开始
  ├── CLAUDE.md?                   → 检查
  ├── .claude/CLAUDE.md?           → 检查
  └── .claude/rules/*.md?          → 检查

/home/user/projects/myapp/         ← 向上一级
  ├── CLAUDE.md?                   → 检查 ✓ (假设存在)
  ├── .claude/CLAUDE.md?           → 检查
  └── .claude/rules/*.md?          → 检查 ✓ (假设有 rules)

/home/user/projects/               ← 继续向上
  ├── CLAUDE.md?                   → 检查

/home/user/                        → 继续向上
  ...

/                                  → 文件系统根，停止
```

### 6.3 加载与截断

```python
def load_claude_md_prompt(cwd: str | Path, *, max_chars_per_file: int = 12000) -> str | None:
    files = discover_claude_md_files(cwd)
    if not files:
        return None

    lines = ["# Project Instructions"]
    for path in files:
        content = path.read_text(encoding="utf-8", errors="replace")
        if len(content) > max_chars_per_file:  # 每个文件最多 12000 字符
            content = content[:max_chars_per_file] + "\n...[truncated]..."
        lines.extend(["", f"## {path}", "```md", content.strip(), "```"])
    return "\n".join(lines)
```

**截断设计**：每个文件最多 12000 字符，超出部分截断。这是为了防止单个 CLAUDE.md 文件消耗过多 Token。

### 6.4 实际效果

如果项目根目录有一个 `CLAUDE.md` 和 `.claude/rules/typescript.md`，系统提示中会出现：

```markdown
# Project Instructions

## /home/user/projects/myapp/CLAUDE.md
```md
# My Project
Use TypeScript strict mode. All functions must have return types.
```

## /home/user/projects/myapp/.claude/rules/typescript.md
```md
Always use `interface` instead of `type` for object definitions.
```
```

---

## 7. Layer 7：Issue / PR 上下文

```python
for title, path in (
    ("Issue Context", get_project_issue_file(cwd)),
    ("Pull Request Comments", get_project_pr_comments_file(cwd)),
):
    if path.exists():
        content = path.read_text(encoding="utf-8", errors="replace").strip()
        if content:
            sections.append(f"# {title}\n\n```md\n{content[:12000]}\n```")
```

这两个文件位于 `.openharness/` 项目目录下：

| 文件 | 用途 |
|------|------|
| `.openharness/issue.md` | 当前项目 Issue 的内容（让 Agent 知道你在解决什么问题） |
| `.openharness/pr_comments.md` | PR 评审评论（让 Agent 知道评审者要求改什么） |

**同样截断到 12000 字符**。

---

## 8. Layer 8：记忆系统

### 8.1 MEMORY.md 索引

```python
if settings.memory.enabled:
    memory_section = load_memory_prompt(
        cwd,
        max_entrypoint_lines=settings.memory.max_entrypoint_lines,  # 默认 200 行
    )
    if memory_section:
        sections.append(memory_section)
```

`load_memory_prompt()` 加载项目对应的 `MEMORY.md` 索引文件。这个索引文件列出了所有记忆条目的标题和链接，为模型提供记忆的"目录"。

### 8.2 相关记忆检索

```python
if latest_user_prompt:
    relevant = find_relevant_memories(
        latest_user_prompt,
        cwd,
        max_results=settings.memory.max_files,  # 默认 5 个
    )
    if relevant:
        lines = ["# Relevant Memories"]
        for header in relevant:
            content = header.path.read_text(encoding="utf-8", errors="replace").strip()
            lines.extend([
                "", f"## {header.path.name}",
                "```md", content[:8000], "```",  # 每个记忆最多 8000 字符
            ])
        sections.append("\n".join(lines))
```

**这是唯一一个根据用户输入动态变化的层。** 不同的用户提示会检索到不同的相关记忆。

---

## 9. 上下文注入策略总结

| 信息类型 | 注入方式 | 何时加载 | Token 成本 |
|----------|----------|---------|-----------|
| 基础提示 | 始终注入 | 会话开始 | 固定 |
| 环境信息 | 始终注入 | 每次消息 | 低 |
| 会话模式 | 条件注入 | Fast Mode 开启时 | 低 |
| 推理设置 | 始终注入 | 每次消息 | 低 |
| 技能列表 | 始终注入 | 每次消息（只列标题） | 中 |
| CLAUDE.md | 条件注入 | 发现到文件时 | 中-高 |
| Issue/PR | 条件注入 | 文件存在时 | 中 |
| MEMORY.md | 条件注入 | 记忆开启时 | 低（只有索引） |
| 相关记忆 | 动态注入 | 每次消息（基于检索） | 可变 |
| 技能内容 | **按需加载** | 模型调用 skill 工具时 | 按需 |

**核心设计原则**：
- **始终注入**：Agent 必须知道的信息（身份、环境）
- **条件注入**：存在就注入，不存在就跳过（CLAUDE.md、记忆）
- **动态注入**：根据用户输入动态选择（相关记忆）
- **按需加载**：只在需要时加载（技能详细内容）

---

## 10. 实践：设计你的项目 CLAUDE.md

一个好的 CLAUDE.md 应该包含：

```markdown
# Project: My Application

## Tech Stack
- Backend: Python 3.12 + FastAPI
- Frontend: React 19 + TypeScript
- Database: PostgreSQL 16

## Conventions
- Use Python type hints on all function signatures
- API endpoints follow RESTful naming: /api/v1/resource
- React components use functional style with hooks
- Tests use pytest with async support

## Architecture
- src/api/ - API routes
- src/models/ - SQLAlchemy models
- src/services/ - Business logic
- frontend/src/components/ - React components

## Known Issues
- User authentication flow has a race condition in concurrent login
- Database migrations must be run manually before deployment
```

### 注意事项

1. **不要写太长** — 超过 12000 字符会被截断
2. **写具体规则** — "用 Python"不如"用 Python 3.12+，所有函数必须有类型注解"
3. **包含架构信息** — 帮助 Agent 理解项目结构
4. **记录已知问题** — 避免重复排查已知 bug

---

## 附录：代码引用校验清单

- [x] `src/openharness/prompts/context.py` — build_runtime_system_prompt() 8 层组装
- [x] `src/openharness/prompts/system_prompt.py` — _BASE_SYSTEM_PROMPT, build_system_prompt(), _format_environment_section()
- [x] `src/openharness/prompts/claudemd.py` — discover_claude_md_files(), load_claude_md_prompt()
- [x] `src/openharness/prompts/environment.py` — EnvironmentInfo 结构
- [x] `src/openharness/config/settings.py` — Settings.memory, Settings.fast_mode, Settings.effort
- [x] 截断值 12000 字符与代码一致
- [x] 截断值 8000 字符（记忆）与代码一致
- [x] max_entrypoint_lines 默认 200 行与代码一致
