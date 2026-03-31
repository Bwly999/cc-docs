# Claude Code 源码文档解析

> 一个面向研究者与工程读者的 `claude-code` 文档化源码解析仓库。目标不是复刻官方开发仓库，而是把当前可见源码快照整理成可阅读、可导航、可研究的中文说明体系。

## 这个仓库的目的

这个仓库当前定位为对 Claude Code 的文档类源码解析，重点服务于以下几类阅读需求：

- 快速理解 Claude Code 的源码结构和系统边界。
- 以文档方式梳理启动链路、命令系统、工具系统、权限系统和远程能力。
- 从源码中提炼 Anthropic 在 Agent 设计上的工作法与特殊理念。
- 为后续的技术研究、分享写作、课程展示和静态分析提供高质量索引。
- 让读者在入口文档中就能直接跳转到关键章节和核心源码入口，而不是先在 `src/` 中盲目搜索。

## 边界说明

这个仓库基于 Claude Code 的公开可见源码快照整理而成，当前重点是“文档化解析”，不是“恢复官方开发环境”。

需要注意：

- 它不是官方 Anthropic 仓库。
- 代码主体是 `src/` 快照，不包含完整的工程化构建元数据。
- 文档中的强结论以当前可见源码为准。
- 涉及真实账号、远程服务、OAuth、IDE 集成、MCP 外部系统的行为，仍应视为“需真实环境验证”。

## 项目架构图

```mermaid
flowchart LR
    A[main.tsx\n启动与装配] --> B[commands.ts\nSlash Commands]
    A --> C[tools.ts\nTool Registry]
    A --> D[App / REPL / AppState\n终端交互层]
    A --> E[plugins / skills / MCP / LSP\n扩展层]
    A --> F[bridge / remote\n远程与桥接]
    B --> D
    C --> G[QueryEngine\n会话执行核心]
    D --> G
    E --> B
    E --> C
    C --> H[permissions\n权限与安全控制]
    G --> H
    C --> I[agents / tasks\n子代理与任务系统]
    I --> D
    F --> D
    F --> G
```

## 快速入口

### 我想先知道 Claude Code 是什么

- [项目总览](./docs/01-project-overview.md)
- [启动与主循环](./docs/03-startup-and-main-loop.md)
- [Agent 设计理念研究](./docs/15-agent-philosophy-and-anthropic-design.md)

### 我想直接从源码入口开始看

- [`src/main.tsx`](./src/main.tsx)
- [`src/commands.ts`](./src/commands.ts)
- [`src/tools.ts`](./src/tools.ts)
- [`src/Tool.ts`](./src/Tool.ts)
- [`src/QueryEngine.ts`](./src/QueryEngine.ts)
- [`src/context.ts`](./src/context.ts)
- [`src/state/AppStateStore.ts`](./src/state/AppStateStore.ts)
- [`src/utils/permissions/permissionSetup.ts`](./src/utils/permissions/permissionSetup.ts)
- [`src/services/mcp/client.ts`](./src/services/mcp/client.ts)
- [`src/tools/AgentTool/AgentTool.tsx`](./src/tools/AgentTool/AgentTool.tsx)

### 我想研究 Anthropic 的 Agent 设计理念

- [Agent 设计理念研究](./docs/15-agent-philosophy-and-anthropic-design.md)
- [权限与安全控制](./docs/08-permissions-and-safety.md)
- [子代理与任务系统](./docs/11-agents-and-tasks.md)
- [QueryEngine 与上下文](./docs/07-query-engine-and-context.md)
- [系统提示词与模型决策](./docs/17-system-prompt-and-model-resolution.md)
- [上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md)

### 我想研究运行时核心机制

- [会话持久化与恢复机制](./docs/16-session-persistence-and-recovery.md)
- [系统提示词与模型决策](./docs/17-system-prompt-and-model-resolution.md)
- [Settings、Policy 与托管配置](./docs/18-settings-policy-and-managed-config.md)
- [上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md)

### 我想研究多代理协作机制

- [子代理与任务系统](./docs/11-agents-and-tasks.md)
- [Coordinator、Swarm 与 Teammate 协作](./docs/20-coordinator-swarm-and-teammate-collaboration.md)
- [Agent 设计理念研究](./docs/15-agent-philosophy-and-anthropic-design.md)

### 我想知道 CLI 实际能做什么

- [CLI 操作手册](./docs/12-cli-operations.md)
- [命令系统](./docs/04-command-system.md)
- [扩展体系：Plugins、Skills、MCP、LSP](./docs/09-extensions-plugins-skills-mcp-lsp.md)

## 主题导航：从问题到源码

| 我想研究什么 | 先读哪篇文档 | 直接看哪些源码 |
| --- | --- | --- |
| Claude Code 的整体结构 | [01-project-overview.md](./docs/01-project-overview.md) | [`src/main.tsx`](./src/main.tsx), [`src/QueryEngine.ts`](./src/QueryEngine.ts) |
| 程序是如何启动的 | [03-startup-and-main-loop.md](./docs/03-startup-and-main-loop.md) | [`src/main.tsx`](./src/main.tsx), [`src/replLauncher.tsx`](./src/replLauncher.tsx) |
| Slash command 从哪来 | [04-command-system.md](./docs/04-command-system.md) | [`src/commands.ts`](./src/commands.ts), [`src/types/command.ts`](./src/types/command.ts) |
| Tool 是如何装配的 | [05-tool-system.md](./docs/05-tool-system.md) | [`src/tools.ts`](./src/tools.ts), [`src/Tool.ts`](./src/Tool.ts) |
| REPL 和状态层怎么组织 | [06-ui-state-and-repl.md](./docs/06-ui-state-and-repl.md) | [`src/screens/REPL.tsx`](./src/screens/REPL.tsx), [`src/state/AppStateStore.ts`](./src/state/AppStateStore.ts) |
| QueryEngine 怎么跑一轮会话 | [07-query-engine-and-context.md](./docs/07-query-engine-and-context.md) | [`src/QueryEngine.ts`](./src/QueryEngine.ts), [`src/context.ts`](./src/context.ts) |
| 权限系统怎么决策 | [08-permissions-and-safety.md](./docs/08-permissions-and-safety.md) | [`src/types/permissions.ts`](./src/types/permissions.ts), [`src/utils/permissions/permissionSetup.ts`](./src/utils/permissions/permissionSetup.ts) |
| 技能、插件、MCP、LSP 如何汇合 | [09-extensions-plugins-skills-mcp-lsp.md](./docs/09-extensions-plugins-skills-mcp-lsp.md) | [`src/skills/loadSkillsDir.ts`](./src/skills/loadSkillsDir.ts), [`src/services/mcp/client.ts`](./src/services/mcp/client.ts), [`src/services/lsp/manager.ts`](./src/services/lsp/manager.ts) |
| Bridge / Remote 是什么 | [10-bridge-remote-and-ide.md](./docs/10-bridge-remote-and-ide.md) | [`src/bridge/bridgeMain.ts`](./src/bridge/bridgeMain.ts), [`src/remote/RemoteSessionManager.ts`](./src/remote/RemoteSessionManager.ts) |
| Subagent 和 Task 怎么工作 | [11-agents-and-tasks.md](./docs/11-agents-and-tasks.md) | [`src/tools/AgentTool/AgentTool.tsx`](./src/tools/AgentTool/AgentTool.tsx), [`src/tasks/`](./src/tasks) |
| session 是怎么恢复的 | [16-session-persistence-and-recovery.md](./docs/16-session-persistence-and-recovery.md) | [`src/utils/sessionStorage.ts`](./src/utils/sessionStorage.ts), [`src/utils/sessionRestore.ts`](./src/utils/sessionRestore.ts), [`src/utils/conversationRecovery.ts`](./src/utils/conversationRecovery.ts) |
| 最终 prompt / model 是怎么决定的 | [17-system-prompt-and-model-resolution.md](./docs/17-system-prompt-and-model-resolution.md) | [`src/utils/systemPrompt.ts`](./src/utils/systemPrompt.ts), [`src/constants/prompts.ts`](./src/constants/prompts.ts), [`src/utils/model/model.ts`](./src/utils/model/model.ts) |
| settings 和 policy 怎么叠加 | [18-settings-policy-and-managed-config.md](./docs/18-settings-policy-and-managed-config.md) | [`src/utils/settings/settings.ts`](./src/utils/settings/settings.ts), [`src/services/remoteManagedSettings/index.ts`](./src/services/remoteManagedSettings/index.ts) |
| 长会话上下文怎么压缩 | [19-context-compression-and-history-management.md](./docs/19-context-compression-and-history-management.md) | [`src/services/compact/autoCompact.ts`](./src/services/compact/autoCompact.ts), [`src/services/compact/compact.ts`](./src/services/compact/compact.ts), [`src/services/compact/microCompact.ts`](./src/services/compact/microCompact.ts) |
| coordinator / swarm 如何协作 | [20-coordinator-swarm-and-teammate-collaboration.md](./docs/20-coordinator-swarm-and-teammate-collaboration.md) | [`src/coordinator/coordinatorMode.ts`](./src/coordinator/coordinatorMode.ts), [`src/utils/swarm/`](./src/utils/swarm), [`src/tasks/InProcessTeammateTask/`](./src/tasks/InProcessTeammateTask) |
| 如何从源码中提炼 Anthropic 的设计理念 | [15-agent-philosophy-and-anthropic-design.md](./docs/15-agent-philosophy-and-anthropic-design.md) | [`src/constants/prompts.ts`](./src/constants/prompts.ts), [`src/utils/systemPrompt.ts`](./src/utils/systemPrompt.ts), [`src/tools/AgentTool/built-in/`](./src/tools/AgentTool/built-in) |

## 推荐阅读路径

### 路线 A：第一次接触 Claude Code

1. [快照与边界](./docs/00-snapshot-and-scope.md)
2. [项目总览](./docs/01-project-overview.md)
3. [目录导览与阅读顺序](./docs/02-repo-map-and-reading-order.md)
4. [启动与主循环](./docs/03-startup-and-main-loop.md)

### 路线 B：从交互和使用角度理解

1. [CLI 操作手册](./docs/12-cli-operations.md)
2. [命令系统](./docs/04-command-system.md)
3. [工具系统](./docs/05-tool-system.md)
4. [扩展体系：Plugins、Skills、MCP、LSP](./docs/09-extensions-plugins-skills-mcp-lsp.md)

### 路线 C：从源码执行链理解

1. [启动与主循环](./docs/03-startup-and-main-loop.md)
2. [UI、状态与 REPL](./docs/06-ui-state-and-repl.md)
3. [QueryEngine 与上下文](./docs/07-query-engine-and-context.md)
4. [权限与安全控制](./docs/08-permissions-and-safety.md)
5. [系统提示词与模型决策](./docs/17-system-prompt-and-model-resolution.md)
6. [上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md)

### 路线 D：从 Agent 设计理念切入

1. [Agent 设计理念研究](./docs/15-agent-philosophy-and-anthropic-design.md)
2. [子代理与任务系统](./docs/11-agents-and-tasks.md)
3. [权限与安全控制](./docs/08-permissions-and-safety.md)
4. [QueryEngine 与上下文](./docs/07-query-engine-and-context.md)

### 路线 E：运行时核心机制

1. [会话持久化与恢复机制](./docs/16-session-persistence-and-recovery.md)
2. [系统提示词与模型决策](./docs/17-system-prompt-and-model-resolution.md)
3. [Settings、Policy 与托管配置](./docs/18-settings-policy-and-managed-config.md)
4. [上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md)

### 路线 F：多代理协作机制

1. [子代理与任务系统](./docs/11-agents-and-tasks.md)
2. [Coordinator、Swarm 与 Teammate 协作](./docs/20-coordinator-swarm-and-teammate-collaboration.md)
3. [Agent 设计理念研究](./docs/15-agent-philosophy-and-anthropic-design.md)

## 文档总目录

### 基础认知

- [00. 快照与边界](./docs/00-snapshot-and-scope.md)
- [01. 项目总览](./docs/01-project-overview.md)
- [02. 目录导览与阅读顺序](./docs/02-repo-map-and-reading-order.md)

### 核心机制

- [03. 启动与主循环](./docs/03-startup-and-main-loop.md)
- [04. 命令系统](./docs/04-command-system.md)
- [05. 工具系统](./docs/05-tool-system.md)
- [06. UI、状态与 REPL](./docs/06-ui-state-and-repl.md)
- [07. QueryEngine 与上下文](./docs/07-query-engine-and-context.md)
- [08. 权限与安全控制](./docs/08-permissions-and-safety.md)
- [16. 会话持久化与恢复机制](./docs/16-session-persistence-and-recovery.md)
- [17. 系统提示词与模型决策](./docs/17-system-prompt-and-model-resolution.md)
- [18. Settings、Policy 与托管配置](./docs/18-settings-policy-and-managed-config.md)
- [19. 上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md)

### 扩展与远程能力

- [09. 扩展体系：Plugins、Skills、MCP、LSP](./docs/09-extensions-plugins-skills-mcp-lsp.md)
- [10. Bridge、Remote 与 IDE 集成](./docs/10-bridge-remote-and-ide.md)
- [11. 子代理与任务系统](./docs/11-agents-and-tasks.md)
- [12. CLI 操作手册](./docs/12-cli-operations.md)
- [20. Coordinator、Swarm 与 Teammate 协作](./docs/20-coordinator-swarm-and-teammate-collaboration.md)

### 研究与理念

- [13. 源码研究操作手册](./docs/13-source-research-playbook.md)
- [14. 术语表](./docs/14-glossary.md)
- [15. Agent 设计理念研究：从 Claude Code 看 Anthropic 的方法论](./docs/15-agent-philosophy-and-anthropic-design.md)
- [docs/README.md](./docs/README.md)

## 文档使用方式

如果你把这个仓库当作“源码文档站”来读，建议遵循下面的原则：

- 先用根 README 定位你要看的主题。
- 再进入对应章节，先看图，再读正文。
- 再从章节中的源码链接回到 `src/` 做验证。
- 如果你关注 Anthropic 的 Agent 设计理念，优先从 `15` 章进入，而不是直接读零散实现文件。

## 关于图表

本仓库文档默认使用 Mermaid 图表来表达：

- 启动链路
- 执行流程
- 权限决策
- 子系统汇合关系
- Agent 工作法与架构层次

这些图是为了帮助理解当前可见源码结构，不代表 Anthropic 官方发布的内部图纸。
