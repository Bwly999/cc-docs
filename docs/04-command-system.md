# 04. 命令系统

## 这篇讲什么

这一章解释 Claude Code 的 slash command 是如何定义、装配、过滤并暴露给用户的。

## 先给结论

命令系统的核心不在 `src/commands/` 目录本身，而在 [src/commands.ts](../src/commands.ts) 和 [src/types/command.ts](../src/types/command.ts)。

你可以把它理解成两层：

- `src/commands/`：具体命令实现。
- `src/commands.ts`：命令总注册表、动态来源合并器、可见性过滤器。

## 源码依据

- 注册中心：[src/commands.ts](../src/commands.ts)
- 命令类型：[src/types/command.ts](../src/types/command.ts)
- 示例命令：
  - [src/commands/help/index.ts](../src/commands/help/index.ts)
  - [src/commands/login/index.ts](../src/commands/login/index.ts)
  - [src/commands/config/index.ts](../src/commands/config/index.ts)
  - [src/commands/doctor/index.ts](../src/commands/doctor/index.ts)
  - [src/commands/tasks/index.ts](../src/commands/tasks/index.ts)
  - [src/commands/plugin/index.tsx](../src/commands/plugin/index.tsx)
  - [src/commands/mcp/index.ts](../src/commands/mcp/index.ts)

## Mermaid 图：命令汇总流程图

```mermaid
flowchart TD
    A[bundledSkills] --> G[loadAllCommands]
    B[builtinPluginSkills] --> G
    C[skillDirCommands] --> G
    D[workflowCommands] --> G
    E[pluginCommands] --> G
    F[pluginSkills] --> G
    H[COMMANDS 内建命令] --> G
    G --> I[getCommands(cwd)]
    I --> J[availability 过滤]
    J --> K[isEnabled 过滤]
    K --> L[插入 dynamicSkills]
    L --> M[最终命令列表]
```

## 命令的三种主要类型

根据 [src/types/command.ts](../src/types/command.ts)，命令主要分成三类：

### 1. `prompt`

这类命令更接近“把一段 prompt/skill 内容注入系统”，会返回供模型处理的内容块。技能、部分动态命令、MCP skill 都会落在这一类。

### 2. `local`

这类命令是本地执行型命令，按 call/load 模式运行，不一定渲染 React 界面。

### 3. `local-jsx`

这类命令会懒加载本地模块，并返回 React 节点交给 Ink 渲染。像 `/help`、`/config`、`/doctor`、`/plugin`、`/tasks` 这类明显带界面的命令都属于这一类。

## 一个命令对象通常包含什么

命令的基础字段包括：

- `name`
- `description`
- `aliases`
- `argumentHint`
- `availability`
- `isEnabled`
- `isHidden`
- `disableModelInvocation`
- `userInvocable`
- `loadedFrom`

这些字段说明命令系统不只是一个静态名字列表，而是同时编码了：

- 是否显示给当前用户
- 是否允许模型调用
- 来自哪里
- 是否是插件/技能/MCP 动态注入

## 命令如何被汇总

[src/commands.ts](../src/commands.ts) 中的 `loadAllCommands()` 会并行汇总多个来源：

- `bundledSkills`
- `builtinPluginSkills`
- `skillDirCommands`
- `workflowCommands`
- `pluginCommands`
- `pluginSkills`
- `COMMANDS()` 返回的内建命令

随后 `getCommands(cwd)` 再做二次处理：

- 重新检查 `availability`
- 重新检查 `isEnabled()`
- 把运行时发现的 `dynamicSkills` 插入列表

这意味着“命令列表”是一个动态结果，而不是硬编码常量。

## 命令是否可见，取决于什么

### 1. `availability`

`availability` 用来处理鉴权/提供方层面的静态可见性。例如代码里明确区分：

- `claude-ai`
- `console`

它决定某些命令是否对当前认证类型开放。

### 2. `isEnabled()`

这是运行时可用性判断，可能受以下因素影响：

- feature flag
- 平台能力
- 环境变量
- 当前设置
- 登录状态

### 3. `loadedFrom`

这个字段帮助系统区分命令来源，例如：

- `bundled`
- `skills`
- `plugin`
- `mcp`
- `commands_DEPRECATED`

## 你能从索引中确认的典型命令

以下命令名和描述可直接从源码确认：

| 命令 | 描述 |
| --- | --- |
| `/help` | 显示帮助和可用命令 |
| `/login` | 登录入口 |
| `/config` | 配置管理界面 |
| `/doctor` | 环境诊断界面 |
| `/permissions` | 管理 allow/deny 权限规则 |
| `/model` | 模型设置入口 |
| `/usage` | 使用量信息 |
| `/session` | 会话相关入口 |
| `/mcp` | 管理 MCP server |
| `/skills` | 列出可用技能 |
| `/plugin` | 管理插件，别名 `plugins`、`marketplace` |
| `/tasks` | 管理后台任务，别名 `bashes` |
| `/plan` | 启用 plan mode 或查看当前计划 |
| `/review` | 代码审查类命令 |

## 命令实现与 UI 的关系

从示例实现可见：

- `/help` 最终渲染 `HelpV2`
- `/config` 最终渲染 `Settings`
- `/doctor` 最终渲染 `Doctor`
- `/login` 最终渲染 OAuth/login 相关对话框

这说明 slash command 在本项目里经常是“页面入口”而不是“单纯执行一段脚本”。

## 如何追一个命令

如果你想研究 `/plugin`：

1. 先看 [src/commands/plugin/index.tsx](../src/commands/plugin/index.tsx) 确认命令名、别名、类型和入口模块。
2. 再看其 `load()` 指向的实现文件。
3. 如果命令会影响全局状态，再追 `AppStateStore` 与相关 service/utils。

同样地，研究任何命令都建议先从 `index.ts` 或注册点开始，而不是直接在实现文件海里找。

## 这一章的工作结论

命令系统本质上是一个“多来源命令汇总器”。它不仅装配内建命令，也把技能、插件、workflow、MCP skill 等统一纳入同一套命令可见性与调用模型中。这是理解 Claude Code 可扩展性的第一步。
