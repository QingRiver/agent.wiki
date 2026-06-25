# CLI 交互实现

本文描述 `packages/cli` 中终端交互的技术实现，涵盖 **Markdown 流式渲染**、**历史消息布局**、**中断与人在回路（HITL）**。业务循环（ReAct）见 [ReAct.md](./ReAct.md)；Web 端 HITL 见 [LangGraph-AGUI-人在回路.md](./LangGraph-AGUI-人在回路.md)。

---

## 架构总览

CLI 基于 **Ink**（终端 React 运行时）+ **Effect**（业务副作用编排）。入口为 `packages/cli/src/cli.ts` → `boot.tsx` 渲染 `<App />`。

```mermaid
flowchart TB
  subgraph entry [入口]
    cli["cli.ts"]
    boot["boot.tsx"]
  end

  subgraph ui [Ink UI]
    App["App.tsx — 三区编排"]
    Conv["Conversation — 历史 + 流式"]
    Inter["InteractionRenderer — HITL"]
    Input["InputPrompt — 输入"]
    hook["useConversation"]
    buf["useStreamingBuffer"]
  end

  subgraph core [Effect 核心]
    loop["agentLoop"]
    effects["agent-effect"]
    driver["OpenAIDriver"]
  end

  cli --> boot --> App
  App --> Conv & Inter & Input
  App --> hook --> buf
  hook --> loop --> effects --> driver
```

### 三区布局（Zone1 / 2 / 3）

`App.tsx` 将屏幕垂直分为三个功能区：

| 区域 | 组件 | 职责 |
|------|------|------|
| **Zone1** | `Conversation` | 已完成历史（Ink `<Static>`）+ 流式输出 + Spinner |
| **Zone2** | `InteractionRenderer` | 工具/HITL 确认；激活时**焦点劫持** |
| **Zone3** | `InputPrompt` | 用户输入；HITL 时 `disabled` |

Effect 业务逻辑（`agentLoop`）与 Ink UI 通过 `I_UI` 接口解耦：`useConversation` 用 `Layer.succeed(UI, impl)` 把 React setter 注入 Effect 程序。

---

## Markdown 流式渲染

### 数据流

```
OpenAIDriver.chat()
  → onEvent({ type: 'text_delta', content })
    → UI.streaming.append(chunk)          // useStreamingBuffer
      → ref 即时累加 + queueMicrotask 合批
      → useDeferredValue(buffer) → React 渲染
        → Conversation.streaming
          → StreamingMarkdown
```

`chat()` 在 `agent-effect.ts` 中封装：

```typescript
ui.streaming.reset()
const result = yield* Effect.promise(() =>
  driver.chat(messages, tools, (event) => {
    if (event.type === 'text_delta')
      ui.streaming.append(event.content)
  }),
)
ui.streaming.commit()  // 清空 buffer；冻结历史用 result.content
```

**单一真相原则**：流式阶段用 buffer 驱动渲染；流结束后 `commit()` 清空 buffer，`agentLoop` 调用 `pushAssistant(content)` 把 LLM 返回的完整文本写入 `messages`，由 `<Static>` 冻结进 scrollback。

### 流式缓冲：`useStreamingBuffer`

高频 token 若每次 `setState` 会拖垮终端刷新。缓冲层采用 **ref 为真相、state 为渲染投影** 的模式：

```typescript
const append = useCallback((chunk: string) => {
  ref.current += chunk
  if (!scheduledRef.current) {
    scheduledRef.current = true
    queueMicrotask(flush)  // 微任务合批：每帧最多一次 setState
  }
}, [flush])

const deferred = useDeferredValue(buffer)  // 渲染用延迟快照，不阻塞输入
```

| 方法 | 作用 |
|------|------|
| `append` | 追加 token，微任务合批后落 state |
| `commit` | 取出完整内容并清空，供流结束冻结 |
| `reset` | 新一轮 `chat()` 前清空 |
| `isStale` | `buffer !== deferred`，表示渲染略滞后于真相 |

### 稳定前缀边界：`StreamingMarkdown`

流式 Markdown 的难点是：每来一个字符就全量 `marked.lexer` 会导致已完成段落反复重解析、终端闪烁。

`StreamingMarkdown` 的核心策略：**已完成 block 永不重解析**，只重解析最后一个 growing block。

```typescript
// 只从当前 boundary 起 lex —— O(unstable 长度) 而非 O(全文)
const boundary = stablePrefixRef.current.length
const tokens = marked.lexer(stripped.substring(boundary))

// 最后一个非 space token 是增长中的 block；其前全部 final
let lastContentIdx = tokens.length - 1
while (lastContentIdx >= 0 && tokens[lastContentIdx]!.type === 'space')
  lastContentIdx--
// ... advance stablePrefixRef

return (
  <Box flexDirection="column">
    {stablePrefix && <Markdown>{stablePrefix}</Markdown>}
    {unstableSuffix && <Markdown>{unstableSuffix}</Markdown>}
  </Box>
)
```

`stablePrefixRef` 单调递增，StrictMode 双渲染安全；文本被整体替换时（`!stripped.startsWith(stablePrefixRef.current)`）防御性重置。

### 稳定渲染：`Markdown`

历史消息与 stable 前缀均走 `Markdown` 组件（`memo` + `useMemo`）：

| 优化 | 实现 |
|------|------|
| 快路径 | 无 `#*` 等语法时跳过 `marked.lexer`，直接单段落渲染 |
| LRU 缓存 | 模块级 token 缓存（500 条），历史消息同内容不重复解析 |
| 删除线禁用 | 自定义 tokenizer 忽略 `~`，避免「约 100」误解析 |
| 代码高亮 | Shiki（`useHighlight`），失败降级纯色 |
| 超链接 | OSC8 终端链接（`MarkdownLink` + `supports-hyperlinks`） |
| 表格 | `string-width` 测列宽 + Ink `<Box>` 布局 |

流式区末尾有青色块光标 `▌`，提示仍在输出。

### 演示入口

不依赖 LLM 的流式 Markdown 演示：

```bash
pnpm --filter @agent/cli exec tsx src/ui/conversation-demo.tsx
```

---

## 历史布局

### 垂直分区

`Conversation` 组件自上而下三块：

```tsx
<Box flexDirection="column">
  {/* 1. 已完成历史 — Ink Static 冻结，不再参与 React 重绘 */}
  <Static items={messages}>
    {msg => <HistoryMessageItem key={msg.id} msg={msg} />}
  </Static>

  {/* 2. 流式区 — 仅 streaming !== '' 时显示 */}
  {streaming !== '' && (
    <Box flexDirection="column">
      <StreamingMarkdown>{streaming}</StreamingMarkdown>
      <Text color="cyan">▌</Text>
    </Box>
  )}

  {/* 3. pending — Spinner（思考中 / 工具执行中） */}
  {pending}
</Box>
```

**Ink `<Static>` 是关键性能决策**：已完成消息写入终端 scrollback 后不再重绘，避免长对话下全量 Markdown 重渲染导致闪烁与卡顿。

### 消息类型

`UIMessage` 有三种 `kind`，`HistoryMessage = UIMessage & { id: number }`：

| kind | 组件 | 展示 |
|------|------|------|
| `user` | `UserMessage` | 绿色 `›` 前缀 + 纯文本 |
| `assistant` | `Markdown` | 完整 Markdown 渲染 |
| `toolResult` | `ToolResultLine` | `@inkjs/ui` `StatusMessage`，`🔧 {name}`（不展示完整 result 文本） |

### 历史写入时机

`useConversation` 通过 `pushHistory` 注入 UI：

| 时机 | 调用方 | 内容 |
|------|--------|------|
| 用户发送 | `pushUser` | 用户输入文本 |
| `chat()` 完成 | `pushAssistant` | 助手 Markdown 全文 |
| 工具执行后 | `pushToolResult` | 工具名（result 仅进 LLM 历史） |

LLM 真实对话历史（含 `system`、tool 消息）由 `llmMessagesRef` 维护，与 UI 投影分离。

### Pending / Spinner 逻辑

`App.tsx` 根据状态决定 Zone1 底部 Spinner：

```tsx
const pending = conv.interaction !== null
  ? null                                    // HITL 激活：不显示 Spinner
  : conv.spinnerLabel !== null
    ? <Spinner label={conv.spinnerLabel} /> // 工具执行中
    : conv.isStreaming && conv.streaming === ''
      ? <Spinner label="🤖 AI 思考中..." /> // 流已开始但 buffer 仍空
      : null
```

---

## 中断与交互

CLI 的「中断」语义与 Web 端 LangGraph `interrupt()` 不同：**当前没有 AbortController / SIGINT 自定义处理**，流式 LLM 请求不可中途取消。现有交互分为以下几类。

### 1. Esc 退出 / 清空输入

```tsx
useInput((_input, key) => {
  if (key.escape && conv.interaction === null) {
    if (input) clearInput()
    else exit()
  }
})
```

- HITL 激活时 **Esc 不响应**（焦点在 Zone2）
- 有输入内容 → 清空；无输入 → `useApp().exit()` 退出 Ink
- **Ctrl+C** 无自定义处理，由 Node/Ink 默认 SIGINT 直接终止进程

### 2. 流式期间不打断，消息入队

流式进行中用户仍可编辑输入框，但提交不会打断当前流：

```typescript
const send = (text: string) => {
  if (streamingRef.current) {
    pendingQueueRef.current.push(trimmed)  // 入队
    return
  }
  void runChat(trimmed)
}
```

`runChat` 用 `while` 循环排空队列：当前 `agentLoop` 完成后 `shift()` 下一条继续跑。输入框 placeholder 变为 `排队中…回车入队下一条`。

这是 **single-flight + 队列** 模型，而非 cancel-and-replace。

### 3. HITL：Effect 挂起 / 恢复

工具可选 `confirm` 回调，执行前转出控制权：

```typescript
// agent-loop.ts
if (tool.confirm) {
  const confirmed = yield* tool.confirm(args)
  if (confirmed === null) {
    // 用户拒绝 → 写入 tool 消息，跳过 execute
    yield* pushToolResult(name, '用户拒绝执行')
    return
  }
  args = confirmed
}
```

`UI.interact` 用 `Effect.async` 挂起 Effect 程序，直到用户响应：

```typescript
interact: (request) =>
  Effect.async<InteractionResponse>((resume) => {
    resolveRef.current = resp => resume(Effect.succeed(resp))
    setInteraction(request)  // 渲染 Zone2
  }),
```

用户操作后 `respond()` 调用 `resolveRef`，Effect 恢复执行。没有 `resume(Effect.fail(...))` 分支——**取消语义由业务定义**（如 modal 选「取消」→ `confirm` 返回 `null`）。

### 4. HITL 交互类型

`InteractionRenderer` 按 `request.type` 分发：

| type | 交互方式 |
|------|----------|
| `modal` | 左右箭头选按钮，回车确认（如天气查询确认/取消） |
| `select` / `multiSelect` | 上下箭头 + 空格多选 |
| `input` | `TextInput` 收集额外输入 |
| `unlock` | 按指定键确认（如权限解锁） |

激活期间：

- `InputPrompt` 设 `isDisabled: true`，placeholder 为 `确认中…`
- Zone2 组件各自 `useInput` 接管键盘
- Zone1 不显示 pending Spinner

### 5. 端到端一轮对话

```mermaid
sequenceDiagram
  participant User
  participant App
  participant Hook as useConversation
  participant Agent as agentLoop
  participant Driver as OpenAIDriver

  User->>App: 回车发送
  App->>Hook: send(text)
  Hook->>Hook: pushUser → Static 历史
  Hook->>Agent: Effect.runPromise(agentLoop)
  Agent->>Driver: chat() 流式
  Driver-->>Hook: text_delta → append
  Hook-->>App: StreamingMarkdown 实时渲染
  Driver-->>Agent: 完整 assistant 消息
  Agent->>Hook: commit() + pushAssistant → Static 冻结

  alt 有 tool_calls
    Agent->>Hook: interact(modal) 挂起
    Hook-->>App: Zone2 确认 UI
    User->>App: 确认/取消
    App->>Hook: respond()
    Hook->>Agent: Effect 恢复
    Agent->>Agent: execute / pushToolResult
    Agent->>Driver: 再次 chat()
  end

  Hook->>Hook: 排空 pendingQueue
```

---

## 关键文件索引

| 路径 | 职责 |
|------|------|
| `packages/cli/src/boot.tsx` | Ink `render()`，`incrementalRendering: true` |
| `packages/cli/src/ui/App.tsx` | 三区编排、Esc、pending、输入态 |
| `packages/cli/src/ui/hooks/use-conversation.ts` | React state + Live Layer + 队列 + HITL 挂起 |
| `packages/cli/src/ui/hooks/use-streaming-buffer.ts` | 流式文本缓冲 |
| `packages/cli/src/ui/components/conversation/index.tsx` | Static 历史 + 流式区 |
| `packages/cli/src/ui/components/markdown/index.tsx` | `Markdown` / `StreamingMarkdown` |
| `packages/cli/src/ui/components/insteractions/index.tsx` | HITL 交互组件 |
| `packages/cli/src/core/agent-loop.ts` | ReAct 循环 |
| `packages/cli/src/core/agent-effect.ts` | `chat` / `pushHistory` / `interact` |
| `packages/cli/src/core/driver/openai.ts` | OpenAI 流式 API |
| `packages/cli/src/core/types.ts` | `UIMessage`、`I_UI`、`ToolDef` |

### 主要依赖

| 库 | 用途 |
|----|------|
| `ink` | 终端 React、`Static`、`useInput`、`useApp` |
| `@inkjs/ui` | `Spinner`、`TextInput`、`StatusMessage` |
| `effect` | `agentLoop`、Context Tag、`Layer` 注入 |
| `marked` | Markdown → Token AST |
| `shiki` | 代码语法高亮 |
| `openai` | 流式 Chat Completions |

---

## 扩展点：真正的流式中断

若需「用户按 Esc/Ctrl+C 取消当前 LLM 流」，需在以下位置扩展（**当前均未实现**）：

1. **`OpenAIDriver`** — 传入 `AbortSignal`，`stream` 可 abort
2. **`useConversation.runChat`** — 暴露 `cancel`，中断 `Effect.runPromise`
3. **进程信号** — `process.on('SIGINT')` 或 Ink 层优雅退出并 abort 进行中的请求

当前设计更偏向：**流式不可打断 + 新消息排队 + HITL 阶段式确认 + Esc 退出应用**。
