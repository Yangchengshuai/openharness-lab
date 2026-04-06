# #06 记忆与技能系统：持久化知识和按需加载

> 理解 OpenHarness 如何让 Agent "记住"过去的经验（记忆系统）和"学会"新技能（技能系统）。
> 所有内容基于 OpenHarness v0.1.1 源码校准。

---

## 1. 两个系统的设计哲学

| 维度 | 记忆系统 (Memory) | 技能系统 (Skills) |
|------|-------------------|-------------------|
| **类比** | 笔记本 — 记录做过的事 | 教科书 — 学习怎么做 |
| **内容** | 项目经验、决策记录、上下文 | 步骤指令、最佳实践、领域知识 |
| **创建者** | Agent 自己写入 | 用户或社区编写 |
| **加载时机** | 系统提示注入 + 按需检索 | 系统提示列出标题 + 工具按需加载 |
| **格式** | Markdown + YAML frontmatter | Markdown + YAML frontmatter |
| **存储位置** | `~/.openharness/data/memory/{project-hash}/` | `~/.openharness/skills/` + `bundled/` |

---

## 2. 记忆系统

### 2.1 目录结构

每个项目有独立的记忆目录（通过路径哈希区分）：

```
~/.openharness/data/memory/
├── project-a-hash1/          # 项目 A 的记忆
│   ├── MEMORY.md             # 索引文件（目录）
│   ├── api_design_decisions.md  # 具体记忆条目
│   └── debug_database_conn.md
└── project-b-hash2/          # 项目 B 的记忆
    ├── MEMORY.md
    └── architecture_notes.md
```

### 2.2 记忆条目格式

每个记忆文件是一个带 YAML frontmatter 的 Markdown 文件：

```markdown
---
name: API Design Decisions
description: Key decisions made for REST API architecture
type: decision
---

## Decisions
- Use FastAPI for async support
- API versioning via URL path (/api/v1/)
- JWT tokens with 24h expiry
```

**MemoryHeader 数据模型**（`src/openharness/memory/types.py`）：

```python
@dataclass(frozen=True)
class MemoryHeader:
    path: Path              # 文件路径
    title: str              # 标题（来自 frontmatter 或文件名）
    description: str        # 描述（来自 frontmatter 或首行）
    modified_at: float      # 修改时间戳
    memory_type: str = ""   # 类型标记（如 "decision"）
    body_preview: str = ""  # 正文前 300 字符（用于搜索）
```

### 2.3 写入记忆

`src/openharness/memory/manager.py:17-29`

```python
def add_memory_entry(cwd: str | Path, title: str, content: str) -> Path:
    """创建一个记忆文件并追加到 MEMORY.md 索引。"""

    # 1. 生成文件名：标题 → slug（小写+下划线）
    #    "API Design Decisions" → "api_design_decisions.md"
    memory_dir = get_project_memory_dir(cwd)
    slug = sub(r"[^a-zA-Z0-9]+", "_", title.strip().lower()).strip("_") or "memory"
    path = memory_dir / f"{slug}.md"

    # 2. 写入文件内容
    path.write_text(content.strip() + "\n", encoding="utf-8")

    # 3. 更新 MEMORY.md 索引（追加一行链接）
    entrypoint = get_memory_entrypoint(cwd)
    existing = entrypoint.read_text(encoding="utf-8") if entrypoint.exists() else "# Memory Index\n"
    if path.name not in existing:
        existing = existing.rstrip() + f"\n- [{title}]({path.name})\n"
        entrypoint.write_text(existing, encoding="utf-8")

    return path
```

**写入流程图：**

```
Agent 决定记住 "API Design Decisions"
  │
  ▼ 生成 slug: "api_design_decisions"
  │
  ▼ 创建文件: memory/project-hash/api_design_decisions.md
  │
  ▼ 更新索引: MEMORY.md 追加 "- [API Design Decisions](api_design_decisions.md)"
```

### 2.4 记忆搜索算法

`src/openharness/memory/search.py:12-49`

这是一个**启发式 Token 重叠搜索**，不是向量搜索，也不是关键词搜索：

```python
def find_relevant_memories(
    query: str,
    cwd: str | Path,
    *,
    max_results: int = 5,
) -> list[MemoryHeader]:
    # 1. 对查询文本分词
    tokens = _tokenize(query)
    #    英文: 提取 3+ 字符的单词 → {"api", "design", "decisions"}
    #    中文: 提取每个汉字 → {"接", "口", "设", "计"}

    # 2. 对每个记忆文件评分
    scored: list[tuple[float, MemoryHeader]] = []
    for header in scan_memory_files(cwd, max_files=100):
        meta = f"{header.title} {header.description}".lower()
        body = header.body_preview.lower()

        # 元数据匹配权重 2x，正文匹配权重 1x
        meta_hits = sum(1 for t in tokens if t in meta)
        body_hits = sum(1 for t in tokens if t in body)
        score = meta_hits * 2.0 + body_hits

        if score > 0:
            scored.append((score, header))

    # 3. 按分数降序、时间降序排序
    scored.sort(key=lambda item: (-item[0], -item[1].modified_at))
    return [header for _, header in scored[:max_results]]
```

**分词函数**（支持中英文）：

```python
def _tokenize(text: str) -> set[str]:
    # ASCII 单词 token（3+ 字符）
    ascii_tokens = {t for t in re.findall(r"[A-Za-z0-9_]+", text.lower()) if len(t) >= 3}
    # 汉字（每个字独立承载意义）
    han_chars = set(re.findall(r"[\u4e00-\u9fff\u3400-\u4dbf]", text))
    return ascii_tokens | han_chars
```

### 2.5 搜索评分示例

假设有以下记忆文件：

| 文件 | title | description |
|------|-------|-------------|
| `api_design.md` | "API Design Decisions" | "REST API architecture choices" |
| `database.md` | "Database Configuration" | "PostgreSQL connection settings" |
| `deploy.md` | "Deploy Process" | "CI/CD pipeline configuration" |

用户查询："How to deploy the API?"

分词结果：`{"how", "deploy", "the", "api"}`（"the" < 3 字符被过滤）

| 文件 | 元数据命中 | 正文命中 | 得分 |
|------|-----------|---------|------|
| `api_design.md` | 1 (api) | ? | 2.0 + body |
| `deploy.md` | 1 (deploy) | ? | 2.0 + body |

两者分数相同则按修改时间降序排（最近的在前）。

### 2.6 记忆文件扫描

`src/openharness/memory/scan.py:11-83`

```python
def scan_memory_files(cwd: str | Path, *, max_files: int = 50) -> list[MemoryHeader]:
    memory_dir = get_project_memory_dir(cwd)
    headers: list[MemoryHeader] = []

    for path in memory_dir.glob("*.md"):
        if path.name == "MEMORY.md":
            continue  # 跳过索引文件本身

        text = path.read_text(encoding="utf-8")
        header = _parse_memory_file(path, text)
        headers.append(header)

    # 按修改时间降序（最新的在前）
    headers.sort(key=lambda item: item.modified_at, reverse=True)
    return headers[:max_files]
```

`_parse_memory_file()` 解析每个记忆文件，提取：
1. YAML frontmatter 中的 `name`、`description`、`type`
2. 正文内容的前 300 字符作为 `body_preview`

### 2.7 记忆注入到系统提示

记忆通过两种方式注入（参见文档 #05 的 Layer 8）：

1. **MEMORY.md 索引** — 始终注入（如果记忆系统开启），提供目录概览
2. **相关记忆全文** — 根据用户最新提示动态检索，注入最相关的 5 个记忆条目

---

## 3. 技能系统

### 3.1 设计哲学：按需加载

技能系统的核心思想是**延迟加载**：

```
┌─────────────────────────────────────────────────────────┐
│ 系统提示中的技能列表（始终存在，成本低）                   │
│                                                         │
│ - commit: Create clean, well-structured git commits     │
│ - review: Review code for bugs and security issues      │
│ - debug: Diagnose and fix bugs systematically           │
│ - plan: Design an implementation plan before coding     │
│ - pdf: PDF processing with pypdf                        │
│ ... 40+ more                                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ 模型决定需要 "commit" 技能时 →                           │
│                                                         │
│   调用 skill 工具: skill(name="commit")                  │
│     ↓                                                   │
│   加载 commit.md 的完整内容（200+ 行详细指令）             │
│     ↓                                                   │
│   注入到模型上下文中                                     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**为什么不全加载？** 假设有 40 个技能，每个 200 行，全部加载需要 8000 行系统提示，消耗大量 Token。按需加载只在需要时花费 Token。

### 3.2 技能定义模型

`src/openharness/skills/types.py`:

```python
@dataclass(frozen=True)
class SkillDefinition:
    name: str           # 技能名称（如 "commit"）
    description: str    # 一行描述
    content: str        # 完整 Markdown 内容
    source: str         # "bundled" | "user" | "plugin"
    path: str | None    # 文件路径
```

### 3.3 技能文件格式

技能文件是带 YAML frontmatter 的 Markdown：

```markdown
---
name: commit
description: Create clean, well-structured git commits
---

# Commit Skill

## When to use
When the user asks to commit changes or create a git commit.

## Workflow
1. Run `git status` to see all changes
2. Analyze the changes and write a clear commit message
3. Stage relevant files with `git add`
4. Create the commit with `git commit -m "..."`

## Commit message format
Use conventional commits:
- feat: new feature
- fix: bug fix
- refactor: code restructuring
```

### 3.4 技能加载的三层来源

`src/openharness/skills/loader.py:21-37`:

```python
def load_skill_registry(cwd: str | Path | None = None) -> SkillRegistry:
    registry = SkillRegistry()

    # 第一层：内置技能（bundled）
    for skill in get_bundled_skills():
        registry.register(skill)

    # 第二层：用户技能（~/.openharness/skills/）
    for skill in load_user_skills():
        registry.register(skill)

    # 第三层：插件技能（plugins 的 skills/ 目录）
    if cwd is not None:
        settings = load_settings()
        for plugin in load_plugins(settings, cwd):
            if not plugin.enabled:
                continue
            for skill in plugin.skills:
                registry.register(skill)

    return registry
```

**优先级**：用户技能 > 插件技能 > 内置技能（同名后者覆盖前者）。

### 3.5 技能发现流程图

```
load_skill_registry()
  │
  ├── get_bundled_skills()                    # Layer 1: 内置
  │     └── src/openharness/skills/bundled/content/*.md
  │         ├── commit.md
  │         ├── review.md
  │         ├── debug.md
  │         └── ...
  │
  ├── load_user_skills()                      # Layer 2: 用户
  │     └── ~/.openharness/skills/*.md
  │         ├── my-custom-skill.md
  │         └── domain-expertise.md
  │
  └── plugin.skills                           # Layer 3: 插件
        └── ~/.openharness/plugins/my-plugin/skills/*.md
            └── specialized-task.md
```

### 3.6 技能文件解析

`src/openharness/skills/loader.py:58-96`:

```python
def _parse_skill_markdown(default_name: str, content: str) -> tuple[str, str]:
    name = default_name
    description = ""

    lines = content.splitlines()

    # 优先解析 YAML frontmatter
    if lines and lines[0].strip() == "---":
        for i, line in enumerate(lines[1:], 1):
            if line.strip() == "---":
                for fm_line in lines[1:i]:
                    if fm_line.startswith("name:"):
                        name = fm_line[5:].strip().strip("'\"")
                    elif fm_line.startswith("description:"):
                        description = fm_line[12:].strip().strip("'\"")
                break

    # 回退：从标题和首段提取
    if not description:
        for line in lines:
            if line.strip().startswith("# "):
                name = line.strip()[2:] or default_name
            elif line.strip() and not line.startswith("---"):
                description = line.strip()[:200]
                break

    return name, description
```

**解析策略**：先尝试 YAML frontmatter → 失败则从 Markdown 标题和首段提取 → 最后用默认值。

---

## 4. 记忆 vs 技能 vs CLAUDE.md：三种知识注入的对比

| 维度 | CLAUDE.md | 记忆 (Memory) | 技能 (Skills) |
|------|-----------|---------------|---------------|
| **内容性质** | 项目规范和约定 | 经验和事实 | 操作流程和指南 |
| **谁写的** | 用户手写 | Agent 写入 | 用户/社区编写 |
| **加载方式** | 始终注入系统提示 | 索引始终注入 + 相关记忆按需检索 | 列表始终注入 + 内容按需加载 |
| **粒度** | 一个项目一份 | 多条独立记忆 | 多个独立技能 |
| **生命周期** | 项目存在就有效 | 可随时增删 | 可随时安装/卸载 |
| **典型内容** | "用 TypeScript strict mode" | "上次部署遇到端口冲突" | "如何创建 git commit" |
| **适用场景** | 项目级全局规则 | 需要跨会话记住的具体事实 | 特定任务的详细步骤 |

### 选择指南

```
需要注入什么样的知识？
  │
  ├── 项目级全局规则（编码规范、架构约定）
  │   → CLAUDE.md
  │
  ├── 需要跨会话记住的具体事实（调试经验、决策记录）
  │   → 记忆系统
  │
  └── 特定任务的详细操作指南（commit 流程、部署步骤）
      → 技能系统
```

---

## 5. 记忆系统的局限性

### 5.1 搜索是启发式的，非语义的

当前的 Token 重叠搜索是简单的字符串匹配，不是向量语义搜索。这意味着：

- "API 接口设计" 和 "REST API architecture" 可能匹配度不高
- 同义词无法匹配（"bug" 和 "defect"）
- 中文搜索依赖单字匹配，精度有限

**为什么不用向量搜索？** 保持简单——OpenHarness 的定位是教学和研究。向量搜索需要额外的嵌入模型和向量数据库，增加了复杂度。

### 5.2 记忆不会自动写入

记忆系统提供了 `add_memory_entry()` 的 API，但需要 Agent 主动调用。Agent 不会自动记住每次对话的内容——它需要判断什么值得记住。

### 5.3 正文预览只有 300 字符

`scan.py` 中 `body_preview = " ".join(body_lines)[:300]`，搜索只看前 300 字符。更长的记忆内容中后部分不会被搜索到。

---

## 6. 技能系统的扩展性

### 6.1 兼容 anthropics/skills

OpenHarness 的技能格式与 `anthropics/skills` 仓库兼容。你只需要：

```bash
# 从 anthropics/skills 复制 .md 文件到用户技能目录
cp pdf.md ~/.openharness/skills/
cp xlsx.md ~/.openharness/skills/

# 重启 OpenHarness，技能自动出现在列表中
```

### 6.2 创建自定义技能

创建 `~/.openharness/skills/my-domain.md`：

```markdown
---
name: my-domain
description: Expert guidance for financial data processing
---

# Financial Data Processing

## When to use
When the user asks about processing financial data, calculations,
or regulatory compliance.

## Conventions
- All monetary values stored as integers (cents, not dollars)
- Use decimal.Decimal for calculations, never float
- Date handling: use datetime.date, not string manipulation

## Common Patterns

### Calculating compound interest
1. Convert rate from percentage to decimal
2. Use Decimal for precision
3. Round to 2 decimal places only at display time

### Handling currency conversion
1. Always use the rate from the same timestamp
2. Store original currency alongside converted value
```

---

## 7. 关键设计洞察

### 7.1 文件系统即数据库

记忆和技能都使用**文件系统**作为存储，没有使用数据库。这带来：
- **透明性**：用户可以直接编辑记忆和技能文件
- **可移植性**：复制目录即可迁移
- **版本控制友好**：可以纳入 git 管理

### 7.2 索引 + 文件的分层设计

MEMORY.md 是一个**手工维护的索引**，类似于书本的目录。这种设计意味着：
- 索引是模型在系统提示中看到的"概览"
- 具体内容只在需要时才加载
- 索引损坏不影响文件存在（只是找不到）

### 7.3 简单优于完美

搜索算法用 Token 重叠而非向量搜索，技能用 Markdown 而非结构化数据。这种"够用就好"的设计使得整个系统可以在不依赖外部服务的情况下运行。

---

## 附录：代码引用校验清单

- [x] `src/openharness/memory/types.py` — MemoryHeader 数据模型
- [x] `src/openharness/memory/manager.py` — add_memory_entry(), remove_memory_entry()
- [x] `src/openharness/memory/search.py` — find_relevant_memories(), _tokenize()
- [x] `src/openharness/memory/scan.py` — scan_memory_files(), _parse_memory_file()
- [x] `src/openharness/memory/memdir.py` — load_memory_prompt()
- [x] `src/openharness/skills/loader.py` — load_skill_registry(), load_user_skills(), _parse_skill_markdown()
- [x] `src/openharness/skills/types.py` — SkillDefinition 数据模型
- [x] body_preview 截断 300 字符与代码一致
- [x] max_files 默认 50/100 与代码一致
- [x] max_results 默认 5 与代码一致
