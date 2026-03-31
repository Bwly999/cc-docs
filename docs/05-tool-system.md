# 05. 工具系统

## 这篇讲什么

这一章解释 Claude Code 的 tool 是什么、为什么它比 slash command 更底层，以及工具系统是怎样被统一注册和约束的。

## 先给结论

在这个项目里，tool 才是“模型真正能执行动作”的基础抽象。slash command 更偏用户入口；tool 更偏执行能力。两者会配合，但职责不同。

## 源码依据

- 工具类型与上下文：[src/Tool.ts](../src/Tool.ts)
- 工具注册表：[src/tools.ts](../src/tools.ts)
- 子代理工具：[src/tools/AgentTool/AgentTool.tsx](../src/tools/AgentTool/AgentTool.tsx)
- 权限上下文类型：[src/types/permissions.ts](../src/types/permissions.ts)

## Mermaid 图：工具装配与执行图

```mermaid
flowchart TD
    A[getAllBaseTools] --> B[feature gate / 平台判断 / 用户类型]
    B --> C[当前会话可用 tools]
    C --> D[ToolUseContext]
    D --> E[ToolPermissionContext]
    D --> F[AppState / MCP / commands / file cache]
    E --> G[allow / ask / deny]
    F --> H[具体 tool call]
    G --> H
    H --> I[结果 schema / progress / UI]
```

## Tool 层在系统中的位置

一条简单判断规则：

- 用户输入 `/review`、`/plugin`、`/tasks` 时，先进入命令层。
- 模型要执行 `bash`、读写文件、搜索、启动子代理、调用 MCP 时，进入工具层。

因此工具层比命令层更接近能力边界和安全边界。

## 工具注册表是怎么组织的

[src/tools.ts](../src/tools.ts) 的 `getAllBaseTools()` 是整个工具面的总入口。它集中列出了当前会话可能出现的工具，并在注册时就考虑：

- feature flag
- 平台能力
- 用户类型
- 是否启用 todo v2
- 是否启用内嵌搜索工具

这个文件本身就是研究 Claude Code 能力面的首选切入点。

## 你能直接看到的核心工具

从注册表可确认的核心工具包括：

- `AgentTool`
- `BashTool`
- `FileReadTool`
- `FileEditTool`
- `FileWriteTool`
- `NotebookEditTool`
- `GlobTool`
- `GrepTool`
- `WebFetchTool`
- `WebSearchTool`
- `TodoWriteTool`
- `AskUserQuestionTool`
- `SkillTool`
- `EnterPlanModeTool`
- `ExitPlanModeV2Tool`
- `MCPTool`
- `ListMcpResourcesTool`
- `ReadMcpResourceTool`
- `LSPTool`
- `TaskCreateTool`
- `TaskGetTool`
- `TaskUpdateTool`
- `TaskListTool`

## 工具上下文里有什么

[src/Tool.ts](../src/Tool.ts) 的 `ToolUseContext` 非常关键。它告诉你每个 tool 调用时能访问哪些系统资源，包括：

- 命令列表
- 工具列表
- 主模型设置
- 思考配置
- MCP 客户端和资源
- AppState 读写函数
- 文件读取缓存
- 通知函数
- 消息追加函数
- OS 通知
- 系统 prompt 相关信息

这说明工具不是孤立执行器，而是运行在一个非常“富上下文”的会话容器中。

## 工具与权限绑定得很紧

同一个 [src/Tool.ts](../src/Tool.ts) 中还定义了 `ToolPermissionContext`。它包含：

- 当前 `mode`
- `alwaysAllowRules`
- `alwaysDenyRules`
- `alwaysAskRules`
- 额外工作目录
- 是否可用 bypassPermissions
- plan mode 之前的权限模式快照

因此，工具系统不是“先执行再问责”，而是从抽象层就把权限环境带进来了。

## 工具系统的几个重要特点

### 1. 大量 feature-gated

`src/tools.ts` 中有很多条件注册，例如：

- `PROACTIVE`
- `AGENT_TRIGGERS`
- `MONITOR_TOOL`
- `WEB_BROWSER_TOOL`
- `WORKFLOW_SCRIPTS`
- `CONTEXT_COLLAPSE`
- `COORDINATOR_MODE`

这意味着“源码里有一个工具”不等于“用户当前一定能看到它”。

### 2. 支持环境差异

例如：

- `PowerShellTool` 只在特定条件下启用。
- 某些 ant-only 工具只在内部用户类型下存在。
- 当系统已经内嵌搜索能力时，`GlobTool`/`GrepTool` 甚至可以被省掉。

### 3. 工具输出也有统一 schema

从 `Tool.ts` 和各个工具实现可以看到，工具既有输入 schema，也会有输出 schema、进度事件和 UI 表现方式。这让它们既能被模型调用，也能被前端或 SDK 消费。

## `AgentTool` 为什么值得单独关注

[src/tools/AgentTool/AgentTool.tsx](../src/tools/AgentTool/AgentTool.tsx) 展示了工具系统的复杂度上限。它的输入不仅包括：

- `description`
- `prompt`
- `subagent_type`
- `model`
- `run_in_background`

还包括：

- `name`
- `team_name`
- `mode`
- `isolation`
- `cwd`

这说明工具层不仅能执行单个动作，还能进一步派生新的工作单元和隔离环境。

## 研究工具系统的推荐方法

1. 先看 [src/tools.ts](../src/tools.ts) 了解总工具面。
2. 再看 [src/Tool.ts](../src/Tool.ts) 理解统一抽象。
3. 最后挑一两个代表性工具深挖，例如 `BashTool`、`AgentTool`、`MCPTool`。

## 这一章的工作结论

对 Claude Code 来说，tool system 是“动作能力总线”。命令系统更像用户导航层，而工具系统才是执行层、权限层和可扩展层的交汇点。
