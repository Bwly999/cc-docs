# 26. Keybindings 与 Vim 输入状态机

> 所属专题簇：交互输入与运行形态
>
> 建议前读：[12. CLI 操作手册](./12-cli-operations.md)
>
> 建议后读：[30. Assistant、Voice 与 Runtime Modes](./30-assistant-voice-and-runtime-modes.md)

## 研究问题

Claude Code 的输入系统只是普通终端按键监听吗？

## 一句话结论

不是。Claude Code 把输入建成了正式的可配置系统：一层是上下文感知的 keybinding 解析器，另一层是完整的 Vim mode 状态机。

## 这篇讲什么

这一章解释快捷键、上下文绑定、用户覆盖和 Vim 输入模式在 Claude Code 中是如何被系统化建模的。

## 如果你不看源码，只看这一章，应该记住什么

- Claude Code 的输入不是裸终端事件，而是上下文感知动作解析。
- keybindings 支持用户覆盖、上下文切换和保留快捷键校验。
- Vim mode 不是“模拟几个快捷键”，而是显式状态机。

## 源码依据

- keybindings 主目录：[src/keybindings/](../src/keybindings)
- resolver：[src/keybindings/resolver.ts](../src/keybindings/resolver.ts)
- provider 设置：[src/keybindings/KeybindingProviderSetup.tsx](../src/keybindings/KeybindingProviderSetup.tsx)
- vim 状态机类型：[src/vim/types.ts](../src/vim/types.ts)

## Mermaid 图：输入解析流程

```mermaid
flowchart TD
    A["Ink input + Key"] --> B["active contexts"]
    B --> C["keybinding resolver"]
    C --> D["match / unbound / none"]
    D --> E["触发 action"]
    A --> F["Vim mode parser"]
    F --> G["NORMAL / INSERT state machine"]
    G --> E
```

## keybindings 是按上下文解析的

[src/keybindings/resolver.ts](../src/keybindings/resolver.ts) 可以直接确认：

- 会传入 `activeContexts`
- 绑定以 `context` 为过滤条件
- user override 采用“last one wins”
- 结果区分 `match`、`none`、`unbound`

这说明同一个按键在不同界面和运行态里可以被解释成不同动作。

## Vim mode 已经被写成状态机

[src/vim/types.ts](../src/vim/types.ts) 顶部注释非常直接，里面把状态图都画出来了，并且用类型系统定义：

- `INSERT`
- `NORMAL`
- `count`
- `operator`
- `find`
- `replace`
- `indent`

这说明 Vim 支持不是 UI 糖衣，而是正式的输入模式子系统。

## 这和普通终端程序有什么不同

普通终端程序通常：

- 绑定几个快捷键
- 遇到冲突就手工判断

Claude Code 则明显追求：

- 上下文可组合
- 用户配置可覆盖
- 保留快捷键冲突检查
- Vim 语义可扩展

这很符合“长期高频使用的工程工具”定位。

## 研究上的意义

输入系统往往暴露产品的使用假设。Claude Code 在这里假设：

- 用户会长期使用
- 用户需要个性化输入习惯
- 一部分高级用户希望以 Vim 方式操作

这说明它不是把自己当成一次性聊天框，而是在朝“重度工程工作台”发展。

## 你真正应该记住的点

- keybinding 和 Vim 支持是 Claude Code 的正式交互子系统。
- 这层体现了它对高频使用和专业用户的预期。
- 研究交互设计时，不要只看 UI 组件，也要看输入语义层。

## 延伸阅读

- [12. CLI 操作手册](./12-cli-operations.md)
- [06. UI、状态与 REPL](./06-ui-state-and-repl.md)
- [30. Assistant、Voice 与 Runtime Modes](./30-assistant-voice-and-runtime-modes.md)
