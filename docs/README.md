# Claude Code 文档集

这套文档面向两类读者：

- 研究者：想快速理解该快照的来源、架构、关键模块、扩展体系与远程能力。
- 使用者：想知道 Claude Code 在源码层面提供了哪些操作入口，以及这些入口大致如何工作。

如果你刚进入仓库，建议先读根目录的 [README.md](../README.md)。根 README 是仓库主入口；这里更像文档站目录页。

文档全部基于当前仓库中可见的 `README.md` 和 `src/` 快照编写，不假设存在完整的官方构建链、发布链或可直接运行的开发环境。当前快照可直接确认的基础事实如下：

- `src/` 下共有 1902 个文件。
- `src/` 下的 `.ts`、`.tsx`、`.js` 文件总计约 512685 行。
- 顶层仅包含 `README.md` 和 `src/`，未看到 `package.json`、`bunfig.toml`、`tsconfig.json`、`Makefile` 或 `Dockerfile`。
- `README.md` 将该仓库描述为通过 source map 暴露获得的 Claude Code 源码快照镜像，而不是官方仓库。

## 建议阅读路径

```mermaid
flowchart TD
    A[根 README\n仓库主入口] --> B[基础认知]
    A --> C[核心机制]
    A --> D[扩展与远程]
    A --> E[研究与理念]
    B --> F[00 / 01 / 02]
    C --> G[03 / 04 / 05 / 06 / 07 / 08 / 16 / 17 / 18 / 19]
    D --> H[09 / 10 / 11 / 12 / 20]
    E --> I[13 / 14 / 15]
```

如果你想先理解整体结构，按下面顺序读：

1. [00-snapshot-and-scope.md](./00-snapshot-and-scope.md)
2. [01-project-overview.md](./01-project-overview.md)
3. [02-repo-map-and-reading-order.md](./02-repo-map-and-reading-order.md)
4. [03-startup-and-main-loop.md](./03-startup-and-main-loop.md)
5. [04-command-system.md](./04-command-system.md)
6. [05-tool-system.md](./05-tool-system.md)

如果你更关心使用和操作，优先读：

1. [12-cli-operations.md](./12-cli-operations.md)
2. [08-permissions-and-safety.md](./08-permissions-and-safety.md)
3. [09-extensions-plugins-skills-mcp-lsp.md](./09-extensions-plugins-skills-mcp-lsp.md)
4. [10-bridge-remote-and-ide.md](./10-bridge-remote-and-ide.md)

如果你是做源码研究，优先读：

1. [02-repo-map-and-reading-order.md](./02-repo-map-and-reading-order.md)
2. [03-startup-and-main-loop.md](./03-startup-and-main-loop.md)
3. [07-query-engine-and-context.md](./07-query-engine-and-context.md)
4. [17-system-prompt-and-model-resolution.md](./17-system-prompt-and-model-resolution.md)
5. [19-context-compression-and-history-management.md](./19-context-compression-and-history-management.md)
6. [13-source-research-playbook.md](./13-source-research-playbook.md)
7. [15-agent-philosophy-and-anthropic-design.md](./15-agent-philosophy-and-anthropic-design.md)

如果你更关心运行时核心机制，优先读：

1. [16-session-persistence-and-recovery.md](./16-session-persistence-and-recovery.md)
2. [17-system-prompt-and-model-resolution.md](./17-system-prompt-and-model-resolution.md)
3. [18-settings-policy-and-managed-config.md](./18-settings-policy-and-managed-config.md)
4. [19-context-compression-and-history-management.md](./19-context-compression-and-history-management.md)

如果你想研究多代理协作机制，优先读：

1. [11-agents-and-tasks.md](./11-agents-and-tasks.md)
2. [20-coordinator-swarm-and-teammate-collaboration.md](./20-coordinator-swarm-and-teammate-collaboration.md)
3. [15-agent-philosophy-and-anthropic-design.md](./15-agent-philosophy-and-anthropic-design.md)

## 文档目录

| 文档 | 重点 |
| --- | --- |
| [00-snapshot-and-scope.md](./00-snapshot-and-scope.md) | 快照性质、边界、适用场景 |
| [01-project-overview.md](./01-project-overview.md) | 项目能力、架构分层、整体数据流 |
| [02-repo-map-and-reading-order.md](./02-repo-map-and-reading-order.md) | 目录导览、阅读顺序、定位技巧 |
| [03-startup-and-main-loop.md](./03-startup-and-main-loop.md) | `main.tsx` 启动链路、预取、初始化、REPL 启动 |
| [04-command-system.md](./04-command-system.md) | Slash 命令的类型、注册、过滤与加载 |
| [05-tool-system.md](./05-tool-system.md) | Tool 注册表、上下文、常见工具类别 |
| [06-ui-state-and-repl.md](./06-ui-state-and-repl.md) | Ink/React UI、`AppState`、REPL 视图状态 |
| [07-query-engine-and-context.md](./07-query-engine-and-context.md) | QueryEngine、上下文组装、会话状态持久化 |
| [08-permissions-and-safety.md](./08-permissions-and-safety.md) | 权限模式、规则来源、危险规则拦截、计划模式 |
| [09-extensions-plugins-skills-mcp-lsp.md](./09-extensions-plugins-skills-mcp-lsp.md) | 技能、插件、MCP、LSP 扩展面 |
| [10-bridge-remote-and-ide.md](./10-bridge-remote-and-ide.md) | Bridge、Remote session、IDE/远程链路 |
| [11-agents-and-tasks.md](./11-agents-and-tasks.md) | 子代理、任务系统、worktree/remote 隔离 |
| [12-cli-operations.md](./12-cli-operations.md) | 面向使用者的 CLI 操作手册 |
| [13-source-research-playbook.md](./13-source-research-playbook.md) | 面向研究者的静态分析与定位手册 |
| [14-glossary.md](./14-glossary.md) | 术语表 |
| [15-agent-philosophy-and-anthropic-design.md](./15-agent-philosophy-and-anthropic-design.md) | Anthropic Agent 设计理念研究 |
| [16-session-persistence-and-recovery.md](./16-session-persistence-and-recovery.md) | transcript、resume、worktree 与会话恢复 |
| [17-system-prompt-and-model-resolution.md](./17-system-prompt-and-model-resolution.md) | system prompt 分层、agent prompt、模型决策 |
| [18-settings-policy-and-managed-config.md](./18-settings-policy-and-managed-config.md) | settings 来源、policy、remote managed settings |
| [19-context-compression-and-history-management.md](./19-context-compression-and-history-management.md) | auto compact、microcompact、session memory |
| [20-coordinator-swarm-and-teammate-collaboration.md](./20-coordinator-swarm-and-teammate-collaboration.md) | coordinator、team、teammate、leader approval |

## 写作约定

- 文档中的结论优先来自源码可见事实。
- 涉及远程服务、账号状态、官方发布物和真实联网交互的地方，会明确标注为“需真实环境验证”。
- 所有章节都尽量给出源码入口，方便你从文档回到代码。
- `15-agent-philosophy-and-anthropic-design.md` 含较强解释性分析，阅读时应区分“源码事实”和“设计归纳”。
- 本文档集默认使用 Mermaid 图表展示关键流程、结构关系和研究路径。
