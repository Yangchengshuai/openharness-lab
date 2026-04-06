# OpenHarness 深度学习研究文档

> 基于 [OpenHarness](https://github.com/HKUDS/OpenHarness) v0.1.1 源码校准的 10 篇深度研究文档，带你从 AI Agent 小白成长为中级 AI Agent 开发工程师。

## 学习路径

```
Phase 1: 宏观认知            Phase 2: 核心引擎           Phase 3: 上下文知识
┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│ #01 架构全景图        │     │ #03 Agent Loop       │     │ #05 上下文工程       │
│ → 10大子系统          │     │ → 循环核心            │     │ → 8层组装           │
│ → 入口追踪            │     │ → 7步管线             │     │ → CLAUDE.md         │
│                      │     │                      │     │                     │
│ #02 数据流旅程        │     │ #04 工具系统          │     │ #06 记忆与技能       │
│ → 消息模型            │     │ → BaseTool            │     │ → 持久化记忆         │
│ → 流式事件            │     │ → 43+工具分类          │     │ → 按需加载           │
└─────────────────────┘     └─────────────────────┘     └─────────────────────┘

Phase 4: 治理与扩展          Phase 5: 高级主题
┌─────────────────────┐     ┌─────────────────────┐
│ #07 安全治理          │     │ #09 多Agent协调      │
│ → 权限8步检查         │     │ → 子Agent生成        │
│ → Hook生命周期        │     │ → 团队协调           │
│                      │     │                     │
│ #08 MCP协议           │     │ #10 构建你的Agent    │
│ → 外部集成            │     │ → 200行最小版        │
│ → 动态工具注册         │     │ → 逐步增强           │
└─────────────────────┘     └─────────────────────┘
```

## 文档列表

| # | 文档 | 行数 | 核心内容 |
|---|------|------|---------|
| 01 | [架构全景图](01-architecture-overview.md) | 570 | 10大子系统、入口追踪、与 Claude Code 对照 |
| 02 | [数据流旅程](02-data-flow-journey.md) | 663 | 消息模型、流式事件体系、完整请求-响应追踪 |
| 03 | [Agent Loop 深度剖析](03-agent-loop-deep-dive.md) | 577 | run_query() 逐行解读、7步工具执行管线 |
| 04 | [工具系统全解析](04-tool-system.md) | 963 | BaseTool 抽象、Pydantic 校验、43+ 工具分类 |
| 05 | [上下文工程](05-context-engineering.md) | 427 | 系统提示 8 层组装、CLAUDE.md 发现机制 |
| 06 | [记忆与技能](06-memory-and-skills.md) | 507 | 文件系统存储、Token 重叠搜索、按需加载 |
| 07 | [安全治理](07-governance.md) | 1070 | 权限 8 步决策树、Hook 4 类型、插件系统 |
| 08 | [MCP 协议](08-mcp-protocol.md) | 748 | 三种传输层、动态工具注册、外部集成 |
| 09 | [多 Agent 协调](09-multi-agent.md) | 872 | 子 Agent 生成、Bridge Session、团队协调 |
| 10 | [构建你的 Agent](10-build-your-own.md) | 669 | 200 行最小 Agent、逐步增强到生产级 |

## 核心概念速查

| 概念 | 代码位置 | 一句话解释 |
|------|---------|-----------|
| Agent Loop | `engine/query.py:run_query()` | 调用模型→执行工具→回传结果→循环 |
| 消息模型 | `engine/messages.py` | TextBlock / ToolUseBlock / ToolResultBlock |
| 工具抽象 | `tools/base.py:BaseTool` | name + description + input_model + execute() |
| 系统提示 | `prompts/context.py` | 8 层动态组装，每次消息时重建 |
| 权限检查 | `permissions/checker.py` | 三种模式 × 8 步决策树 |
| Hook 系统 | `hooks/executor.py` | 4 种事件 × 4 种 Hook 类型 |
| 插件系统 | `plugins/loader.py` | 发现→加载→贡献到各注册表 |
| MCP 协议 | `mcp/` | 让 Agent 连接外部工具和资源 |

## 代码库

本研究基于 [OpenHarness](https://github.com/HKUDS/OpenHarness) v0.1.1 源码，所有文档内容均已与实际代码校准，每篇末尾附有代码引用校验清单。
