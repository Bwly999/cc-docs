# 07. QueryEngine 与上下文

## 这篇讲什么

这一章聚焦“真正的执行循环”：QueryEngine 如何维护会话状态、组装上下文、触发模型调用和工具调用。

## 先给结论

[src/QueryEngine.ts](../src/QueryEngine.ts) 是 Claude Code 会话执行层的关键枢纽。它不是一个单次请求函数，而是一个持久化的会话对象，负责跨多轮交互保存消息、文件缓存、权限拒绝记录和 usage。

## 源码依据

- QueryEngine：[src/QueryEngine.ts](../src/QueryEngine.ts)
- 上下文收集：[src/context.ts](../src/context.ts)
- Tool 上下文类型：[src/Tool.ts](../src/Tool.ts)

## Mermaid 图：单轮 QueryEngine 执行流程图

```mermaid
flowchart TD
    A[用户输入] --> B[getSystemContext]
    A --> C[getUserContext]
    B --> D[构造 system prompt / messages]
    C --> D
    D --> E[query pipeline]
    E --> F{是否触发 tool call}
    F -- 否 --> G[产出 assistant / SDKMessage]
    F -- 是 --> H[执行 tool]
    H --> I[写回消息与状态]
    I --> E
    G --> J[累计 usage / cache / transcript]
```

## QueryEngine 持有什么状态

从构造函数和成员变量可以确认，QueryEngine 至少长期维护：

- `mutableMessages`
- `abortController`
- `permissionDenials`
- `totalUsage`
- `readFileState`
- `discoveredSkillNames`
- `loadedNestedMemoryPaths`

这说明一次会话不是“每轮都重新开始”，而是存在跨轮共享状态。

## QueryEngine 配置里有什么

`QueryEngineConfig` 里能看到非常多的注入项，包括：

- `cwd`
- `tools`
- `commands`
- `mcpClients`
- `agents`
- `getAppState` / `setAppState`
- `initialMessages`
- `readFileCache`
- `customSystemPrompt`
- `appendSystemPrompt`
- `userSpecifiedModel`
- `fallbackModel`
- `thinkingConfig`
- `maxTurns`
- `maxBudgetUsd`

这说明 QueryEngine 并不是只关心“发请求给模型”，它需要知道当前会话的完整执行环境。

## 上下文由谁提供

[src/context.ts](../src/context.ts) 把上下文拆成两类：

### 1. `getSystemContext()`

可包含：

- 启动时的 git 状态快照
- 某些 cache breaker / 注入信息

其中 git 状态并不是实时刷新，而是“对话开始时的快照”。

### 2. `getUserContext()`

可包含：

- `CLAUDE.md` / memory 文件内容
- 当前日期

`getUserContext()` 中还明确处理了：

- bare mode
- 显式额外目录
- `CLAUDE_CODE_DISABLE_CLAUDE_MDS`

这说明本项目非常重视从工作区自动提取补充上下文。

## 为什么 `CLAUDE.md` 值得关注

从 [src/context.ts](../src/context.ts) 和 QueryEngine 的相关字段看，`CLAUDE.md`/memory 文件在系统里不是装饰品，而是进入用户上下文、影响系统 prompt 和后续工具/对话行为的重要来源。

如果你研究的是“Claude Code 如何利用仓库内文档上下文”，这里是必须看的位置。

## QueryEngine 在会话中扮演什么角色

它可以简化理解为：

```text
接收一轮输入
  -> 读取系统上下文 / 用户上下文
  -> 组装消息和系统 prompt
  -> 调用 query pipeline
  -> 处理工具调用、副作用和结果消息
  -> 累积 usage / 缓存 / 会话记录
  -> 产出 SDKMessage 流
```

## 它为什么适合 SDK/REPL 复用

源码注释明确提到：

- 一个 QueryEngine 对应一个 conversation。
- `submitMessage()` 是在同一 conversation 内启动新 turn。
- 这套逻辑未来可以被 headless/SDK 和 REPL 路径复用。

这反映出 QueryEngine 的定位是“会话执行核心”，而不是只服务当前某一个 UI 页面。

## 与工具系统的接口

QueryEngine 会持有工具列表、权限上下文、文件缓存和 AppState 读写函数，因此 tool 调用可以：

- 访问统一的会话环境。
- 读取和更新全局状态。
- 共享读文件缓存。
- 与 UI/SDK 保持一致的消息流。

这也是为什么 QueryEngine、Tool.ts 和 permissions 系统常常需要一起读。

## 设计观察

如果把这一层放回 Anthropic 的 agent 设计框架里看，QueryEngine 体现出的不是“让模型不停说话”，而是“治理一个长期运行的工作会话”。`discoveredSkillNames`、`loadedNestedMemoryPaths`、读文件缓存和系统/用户上下文拆分，都说明上下文在这里被当作需要主动管理的资源，而不是无限可用的黑板。再结合 prompt 中对 fork、subagent 和避免重复劳动的强调，可以推断 Anthropic 很在意 agent 在长会话中的上下文卫生。

## 研究 QueryEngine 的正确切入点

建议按这个顺序：

1. 看 `QueryEngineConfig` 确认输入边界。
2. 看成员变量理解它长期维护什么状态。
3. 看 `submitMessage()` 理解一轮处理生命周期。
4. 回头对照 [src/context.ts](../src/context.ts) 看上下文来源。

## 这一章的工作结论

如果说 `main.tsx` 是应用装配器，那么 QueryEngine 就是会话执行器。它把上下文、工具、状态、usage 和消息流真正串成了一个可持续运行的交互循环。

## 延伸阅读

- [17-system-prompt-and-model-resolution.md](./17-system-prompt-and-model-resolution.md)
- [19-context-compression-and-history-management.md](./19-context-compression-and-history-management.md)
