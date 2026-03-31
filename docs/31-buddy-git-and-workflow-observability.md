# 31. Buddy、Git 状态与 Workflow Observability

> 所属专题簇：交互输入与运行形态
>
> 建议前读：[01. 项目总览](./01-project-overview.md)
>
> 建议后读：[12. CLI 操作手册](./12-cli-operations.md)

## 研究问题

Buddy、git 状态读取、GitHub 辅助这些看起来零散的模块，为什么值得单独研究？

## 一句话结论

它们共同体现了 Claude Code 的一个隐藏层：不只是执行任务，还要感知工作流环境、维持可观察性，并把一些反馈做得更可感知、更少打断。

## 这篇讲什么

这一章把 buddy/companion、git 本地状态读取和 GitHub 相关辅助放在一起看，解释它们如何支撑 Claude Code 的工作流观察能力。

## 如果你不看源码，只看这一章，应该记住什么

- buddy 不是核心执行层，但体现了 Claude Code 的陪伴式反馈设计。
- git 状态读取不是简单调用 `git status`，而是直接读取 `.git` 结构以减少子进程依赖。
- 这些模块共同说明 Claude Code 关心“用户当前处在什么工作流状态”。

## 源码依据

- buddy 目录：[src/buddy/](../src/buddy)
- companion 逻辑：[src/buddy/companion.ts](../src/buddy/companion.ts)
- git filesystem 读取：[src/utils/git/gitFilesystem.ts](../src/utils/git/gitFilesystem.ts)
- GitHub auth 状态：[src/utils/github/ghAuthStatus.ts](../src/utils/github/ghAuthStatus.ts)

## Mermaid 图：工作流观察层

```mermaid
flowchart TD
    A["repo working state"] --> B["gitFilesystem"]
    C["GitHub auth / repo metadata"] --> D["workflow hints"]
    B --> D
    D --> E["commands / status / UI hints"]
    F["buddy / companion"] --> G["轻量反馈与提示"]
    E --> G
```

## gitFilesystem 是很有代表性的工程细节

[src/utils/git/gitFilesystem.ts](../src/utils/git/gitFilesystem.ts) 顶部注释已经说得很清楚：它刻意避免起 git 子进程，而是直接读取：

- `.git` 目录或 worktree 文件
- `HEAD`
- loose refs
- `packed-refs`

这说明 Claude Code 对启动性能、状态读取频率和子进程依赖非常敏感。

## buddy 体现了“少打断的反馈设计”

[src/buddy/companion.ts](../src/buddy/companion.ts) 主要在做 companion 生成和属性选择。它不是核心执行面，但说明 Claude Code 还有一层“非命令式反馈”思路：不是每件事都用弹窗和报错表达，也可以用轻量角色化的 UI 反馈来降低摩擦。

## 为什么把它们放在一起看

因为这两类模块都不直接产出 agent 能力，但都在改善一个更高层的问题：

- 系统要知道当前工程环境发生了什么
- 同时又要把反馈做得不那么生硬

这就是一种工作流可观察性设计，而不只是零碎功能拼接。

## 你真正应该记住的点

- Claude Code 不只在研究“模型怎么做事”，也在研究“用户怎么感知系统状态”。
- gitFilesystem 体现的是工程效率取向。
- buddy 体现的是陪伴式、低打断反馈取向。

## 延伸阅读

- [12. CLI 操作手册](./12-cli-operations.md)
- [26. Keybindings 与 Vim 输入状态机](./26-keybindings-and-vim-input-state-machine.md)
- [30. Assistant、Voice 与 Runtime Modes](./30-assistant-voice-and-runtime-modes.md)
