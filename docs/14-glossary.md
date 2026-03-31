# 14. 术语表

## Mermaid 图：核心术语关系图

```mermaid
graph LR
    A[Command] --> B[用户入口]
    C[Tool] --> D[执行能力]
    E[Agent] --> C
    F[Task] --> E
    G[QueryEngine] --> C
    G --> A
    H[AppState] --> A
    H --> C
    I[PermissionMode] --> C
    J[MCP] --> C
    K[Plugin] --> A
    K --> C
    L[Skill] --> A
    L --> C
```

## Agent

在当前快照里，Agent 指可被启动的执行单元。最直接的入口是 [src/tools/AgentTool/AgentTool.tsx](../src/tools/AgentTool/AgentTool.tsx)。它既可以前台运行，也可以后台运行，并支持 worktree 或 remote 隔离。

## AppState

Claude Code 终端应用的全局状态对象，定义于 [src/state/AppStateStore.ts](../src/state/AppStateStore.ts)。其中包含权限、任务、插件、MCP、Bridge、远程会话、通知等大量状态。

## Bridge

一套连接外部控制端、IDE 或远程会话系统的桥接机制。主循环入口见 [src/bridge/bridgeMain.ts](../src/bridge/bridgeMain.ts)。

## Command

用户直接在 REPL 中输入的 slash command。统一注册和过滤逻辑见 [src/commands.ts](../src/commands.ts)，类型定义见 [src/types/command.ts](../src/types/command.ts)。

## `local` / `local-jsx` / `prompt`

Command 的三种主要形态：

- `prompt`：提供 prompt 内容供模型执行。
- `local`：本地执行型命令。
- `local-jsx`：渲染 React/Ink UI 的本地命令。

## Feature Flag

由 `bun:bundle` 的 `feature('...')` 控制的能力开关。决定某段代码是否进入当前产物。常见位置是 [src/main.tsx](../src/main.tsx)、[src/commands.ts](../src/commands.ts)、[src/tools.ts](../src/tools.ts)。

## LSP

Language Server Protocol 相关能力。当前快照中的管理入口在 [src/services/lsp/manager.ts](../src/services/lsp/manager.ts)。

## MCP

Model Context Protocol。用于接入外部 server、工具、资源和 prompts。客户端入口在 [src/services/mcp/client.ts](../src/services/mcp/client.ts)，配置入口在 [src/services/mcp/config.ts](../src/services/mcp/config.ts)。

## Permission Mode

工具执行时的权限模式，例如 `default`、`plan`、`acceptEdits`、`bypassPermissions`。常量定义见 [src/types/permissions.ts](../src/types/permissions.ts)。

## Plan Mode

一种权限模式和工作流阶段，要求先进行只读探索与方案设计，再请求批准进入编码。入口工具见 [src/tools/EnterPlanModeTool/EnterPlanModeTool.ts](../src/tools/EnterPlanModeTool/EnterPlanModeTool.ts)。

## Plugin

比 skill 更完整的扩展单元。可包含 commands、agents、skills、hooks、MCP servers、LSP servers 等。类型定义见 [src/types/plugin.ts](../src/types/plugin.ts)。

## QueryEngine

会话执行核心。负责多轮消息、上下文、工具调用、usage 累积与消息流处理。入口见 [src/QueryEngine.ts](../src/QueryEngine.ts)。

## REPL

Claude Code 在终端中的主交互屏。主文件为 [src/screens/REPL.tsx](../src/screens/REPL.tsx)。

## Remote Session

远程会话能力，由 [src/remote/RemoteSessionManager.ts](../src/remote/RemoteSessionManager.ts) 管理。

## Skill

基于 markdown/frontmatter 的轻量能力注入单元，可来自用户目录、项目目录、bundled 内容、plugin 或 MCP。主要加载逻辑见 [src/skills/loadSkillsDir.ts](../src/skills/loadSkillsDir.ts)。

## Tool

模型可调用的执行能力单元，例如 `BashTool`、`FileReadTool`、`AgentTool`、`MCPTool`。统一注册见 [src/tools.ts](../src/tools.ts)，统一类型见 [src/Tool.ts](../src/Tool.ts)。
