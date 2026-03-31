# 03. 启动与主循环

> 所属层级：第二层「Claude Code 如何运行」
>
> 建议前读：[01. 项目总览](./01-project-overview.md)
>
> 建议后读：[05. 工具系统](./05-tool-system.md) 或 [07. QueryEngine 与上下文](./07-query-engine-and-context.md)

## 这篇讲什么

这一章解释 Claude Code 在当前快照中是怎么启动的：从 `main.tsx` 进入后，程序先做哪些准备，再如何把命令、工具、状态和 REPL 拼起来。

## 先给结论

[src/main.tsx](../src/main.tsx) 是整个项目最重要的单点入口。它不只是“解析命令行参数”，还承担了：

- 早期性能优化副作用。
- 配置、鉴权、策略、分析、插件、技能等系统初始化。
- 命令和工具的装配。
- REPL/remote/assistant/bridge 等模式分流。
- 启动前后的 feature flag 决策。

## 源码依据

- 主入口：[src/main.tsx](../src/main.tsx)
- REPL 启动包装：[src/replLauncher.tsx](../src/replLauncher.tsx)
- 顶层 UI 包装：[src/components/App.tsx](../src/components/App.tsx)
- 命令装配：[src/commands.ts](../src/commands.ts)
- 工具装配：[src/tools.ts](../src/tools.ts)

## Mermaid 图：启动流程图

```mermaid
flowchart TD
    A[main.tsx 进入] --> B[早期副作用\nprofile / MDM / keychain prefetch]
    B --> C[导入核心模块]
    C --> D[读取配置 / gate / policy / bootstrap]
    D --> E[初始化 plugins / skills / MCP / LSP]
    E --> F[装配 commands / tools / agents]
    F --> G[构造初始 AppState 与 REPL props]
    G --> H[launchRepl]
    H --> I[动态导入 App 与 REPL]
    I --> J[renderAndRun]
```

## 启动阶段拆解

### 1. 最早的顶层副作用

`main.tsx` 顶部的注释已经说明了它在 import 早期就会触发一些预取动作：

- `profileCheckpoint('main_tsx_entry')`
- `startMdmRawRead()`
- `startKeychainPrefetch()`

它们的目标很明确：在重模块加载之前就把昂贵的系统调用并行发出去，降低启动延迟。

### 2. 导入大量核心系统

`main.tsx` 随后会导入：

- 配置与状态相关模块
- API/bootstrap 服务
- MCP、插件、skills、LSP
- 权限、工作区、worktree、settings、session
- 远程与 Bridge 相关模块
- feature gate 相关模块

这一步本身已经足以说明：`main.tsx` 是真正的应用装配层，而不是薄薄一层 CLI 壳。

### 3. 特性开关驱动的条件导入

`main.tsx` 中大量逻辑由 `feature('...')` 控制，例如：

- `COORDINATOR_MODE`
- `KAIROS`
- `TRANSCRIPT_CLASSIFIER`
- `DIRECT_CONNECT`
- `SSH_REMOTE`
- `BRIDGE_MODE`
- `UDS_INBOX`

这意味着你在源码中看到某个功能时，需要同时问两个问题：

1. 这个模块是否存在。
2. 这个 feature gate 是否允许它在当前产物中生效。

## 启动期做的关键装配

从 `main.tsx` 可见，启动阶段至少会并行或串行完成以下几类工作：

- 读取配置和设置。
- 初始化分析与 feature gate。
- 预取 bootstrap 数据。
- 组装命令列表和工具列表。
- 初始化 bundled plugins 与 bundled skills。
- 拉起 MCP、LSP 等能力的可用状态。
- 设置会话状态、工作目录、模型和权限模式。

## REPL 是怎么起来的

REPL 启动链可以简化成：

```text
main.tsx
  -> 构造初始 AppState / REPL props
  -> launchRepl(...)
  -> 动态 import App 和 REPL
  -> renderAndRun(root, <App><REPL /></App>)
```

这条链的直接证据是 [src/replLauncher.tsx](../src/replLauncher.tsx)。这个文件说明：

- `App` 和 `REPL` 不是在最早阶段同步硬加载，而是启动到特定路径后再动态导入。
- `App` 作为顶层包装器，为 `REPL` 提供全局状态和统计/FPS 上下文。

## `App` 做了什么

[src/components/App.tsx](../src/components/App.tsx) 很薄，但很关键。它把三层上下文包装起来：

- `FpsMetricsProvider`
- `StatsProvider`
- `AppStateProvider`

这说明终端 UI 不是一组零散组件，而是明确依赖共享应用状态的单页式交互应用。

## 命令与工具何时进入主循环

`main.tsx` 中会调用 [src/commands.ts](../src/commands.ts) 的 `getCommands()` 和 [src/tools.ts](../src/tools.ts) 的 `getTools()` 相关逻辑，将可用命令和工具列表准备好，再交给后续的 REPL/QueryEngine 使用。

这也是为什么研究一个功能时，通常要先看这两个注册表：

- 它们决定“能不能被看见”。
- 它们也决定“是不是当前会话真的可用”。

## 阅读 `main.tsx` 的正确方式

不建议从头到尾逐行硬读。更高效的方法是按主题找锚点：

- 想看预取和性能优化，看文件顶部。
- 想看 feature gate，看 `feature(` 搜索结果。
- 想看命令和工具装配，看 `getCommands`、`getTools`。
- 想看 REPL 启动，看 `launchRepl`。
- 想看 remote/bridge/assistant 分支，看对应模式名搜索。

## 这一章的工作结论

对整个项目来说，`main.tsx` 更像“应用装配器 + 模式路由器 + 启动编排器”。如果不先理解这点，就会误以为命令、工具、插件、权限这些子系统是彼此分离的，实际上它们在启动期已经被集中拼装成一个整体。
