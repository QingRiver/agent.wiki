# CLI 交互实现

本文描述 `packages/cli` 中终端交互的技术实现，涵盖 **Markdown 流式渲染**、**思考过程（reasoning）流式**、**历史消息布局**、**中断与人在回路（HITL）**。业务循环（ReAct）见 [ReAct.md](./ReAct.md)；Web 端 HITL 见 [LangGraph-AGUI-人在回路.md](./LangGraph-AGUI-人在回路.md)。

---

## 架构总览

CLI 基于 **Ink**（终端 React 运行时）+ **Effect**（业务副作用编排，Context.Tag + Layer 注入）。入口为 `packages/cli/src/cli.ts` → `boot.tsx` 渲染 `<App />`。

```mermaid
flowchart TB
  subgraph entry [入口]
    cli["cli.ts"]
    boot["boot.tsx"]
  end

  subgraph ui [Ink UI]
    App["App.tsx — 三区编排"]
    Conv["Conversation — 历史 + 流式 + reasoning"]
    Inter["InteractionRenderer — HITL"]
    Input["InputPrompt — 输入"]
    hook["useConversation"]
    buf["useStreamingBuffer ×2（text / reasoning）"]
  end

  subgraph core [Effect 核心]
    loop["agentLoop"]
    effects["agent-effect"]
    gate["confirmGate"]
    driver["OpenAIDriver"]
  end

  cli --> boot --> App
  App --> Conv & Inter & Input
  App --> hook --> buf
  hook --> loop --> effects --> driver
  effects -. interact .-> gate
```

入口 `cli.ts` 当前装配的是 **Tushare 个股分析 agent + interact 工具集**：

```typescript
mcp = await createTushareMcp()
const { tools, systemPrompt } = createTushareAgent(mcp)
boot(
  new OpenAIDriver(),
  [...tools, ...interactTools],
  [systemPrompt, INTERACT_SYSTEM_PROMPT].join('\n\n'),
)
```

`boot(driver, tools, systemPrompt)` 在树顶用 `ConversationConfigProvider` 通过 React Context 注入配置，`App` 与 `useConversation` 从 Context 读，无 prop 透传。`boot` 还注册 `SIGINT`/`SIGTERM` 优雅关闭 MCP 连接。

### 三区布局（Zone1 / 2 / 3）

`App.tsx` 将屏幕垂直分为三个功能区：

| 区域 | 组件 | 路径 | 职责 |
|------|------|------|------|
| **Zone1** | `Conversation` | `ui/components/conversation/index.tsx` | 已完成历史（Ink `<Static>`）+ reasoning 流式 + text 流式 + Spinner |
| **Zone2** | `InteractionRenderer` | `ui/components/insteractions/index.tsx` | 工具/HITL 确认；激活时**焦点劫持** |
| **Zone3** | `InputPrompt` | `ui/components/line/index.tsx` | 用户输入；HITL 时 `disabled` |

Effect 业务逻辑（`agentLoop`）与 Ink UI 通过 `I_UI` 接口解耦：`useConversation` 用 `Layer.succeed(UI, impl)` 把 React setter 注入 Effect 程序，`Layer.succeed(Driver, driver)` 注入 LLM 后端。

---

## Markdown 流式渲染

### 数据流

```
OpenAIDriver.chat()
  → onEvent({ type: 'reasoning_delta', content })   // DeepSeek thinking，先于 text
    → UI.reasoning.append(chunk)                     // 第二个 useStreamingBuffer
      → Conversation.reasoning 流式块（灰色 ▌）
  → onEvent({ type: 'text_delta', content })
    → 首个 text delta 到来时：reasoning.commit() → pushHistory({kind:'reasoning'})
    → UI.streaming.append(chunk)                     // 主 buffer
      → Conversation.streaming → StreamingMarkdown
```

`chat()` 在 `agent-effect.ts` 中封装（同时处理 reasoning 与 text 两个 buffer）：

```typescript
ui.streaming.reset()
ui.reasoning.reset()
let textStarted = false
const result = yield* Effect.promise(() =>
  driver.chat(messages, tools, (event) => {
    if (event.type === 'reasoning_delta') {
      ui.reasoning.append(event.content)            // 思考先流出
    } else if (event.type === 'text_delta') {
      // 首个 text delta：把已累积的思考冻结进 scrollback，再开始正文流式
      if (!textStarted) {
        textStarted = true
        const r = ui.reasoning.commit()
        if (r) ui.pushHistory({ kind: 'reasoning', content: r })
      }
      ui.streaming.append(event.content)
    }
  }),
)
// 全程只有 reasoning 没 text（如纯工具调用）：也把思考冻结进 scrollback
if (!textStarted) {
  const r = ui.reasoning.commit()
  if (r) ui.pushHistory({ kind: 'reasoning', content: r })
}
ui.streaming.commit()  // 清空 buffer；冻结历史用 result.content
```

**单一真相原则**：流式阶段用 buffer 驱动渲染；流结束后 `commit()` 清空 buffer，`agentLoop` 调用 `pushAssistant(content)` 把 LLM 返回的完整文本写入 `messages`，由 `<Static>` 冻结进 scrollback。reasoning 同理：流式期间在 reasoning 区实时显示，正文开始（或流结束仍无正文）时冻结为 `kind:'reasoning'` 历史条目。

### 流式缓冲：`useStreamingBuffer`

高频 token 若每次 `setState` 会拖垮终端刷新。缓冲层采用 **ref 为真相、state 为渲染投影** 的模式，text 与 reasoning 各持有一个实例：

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
    {stablePrefix && <Markdown highlight={highlight}>{stablePrefix}</Markdown>}
    {unstableSuffix && <Markdown highlight={highlight}>{unstableSuffix}</Markdown>}
  </Box>
)
```

`stablePrefixRef` 单调递增，StrictMode 双渲染安全；文本被整体替换时（`!stripped.startsWith(stablePrefixRef.current)`）防御性重置。

### 稳定渲染：`Markdown`

历史消息与 stable 前缀均走 `Markdown` 组件（`memo` + `useMemo`）：

| 优化 | 实现 |
|------|------|
| 快路径 | 无 `#*` 等语法时跳过 `marked.lexer`，直接单段落渲染 |
| LRU 缓存 | 模块级 token 缓存（500 条，FNV 哈希 key），历史消息同内容不重复解析 |
| 删除线禁用 | 自定义 tokenizer 忽略 `~`，避免「约 100」误解析 |
| 代码高亮 | Shiki（`useHighlight`，`github-dark` 主题，预加载 21 种语言），失败降级纯色 |
| 超链接 | OSC8 终端链接（`MarkdownLink` + `supports-hyperlinks`） |
| 表格 | `string-width` 测列宽 + Ink `<Box>` flexbox 列布局 + 边框字符 |

流式区末尾有光标提示：text 流为青色 `▌`，reasoning 流为灰色 `▌`。

### 演示入口

不依赖 LLM 的流式 Markdown 演示：

```bash
pnpm --filter @agent/cli exec tsx src/ui/conversation-demo.tsx
```

---

## 历史布局

### 垂直分区

`Conversation` 组件自上而下四块：

```tsx
<Box flexDirection="column">
  {/* 1. 已完成历史 — Ink Static 冻结，不再参与 React 重绘 */}
  <Static items={messages}>
    {msg => <HistoryMessageItem key={msg.id} msg={msg} highlight={highlight} />}
  </Static>

  {/* 2. reasoning 流式区 — 仅 reasoning !== '' 时显示（思考过程中） */}
  {reasoning !== '' && reasoning !== undefined && (
    <Box flexDirection="column">
      <ReasoningItem content={reasoning} />
      <Text color="gray">▌</Text>
    </Box>
  )}

  {/* 3. text 流式区 — 仅 streaming !== '' 时显示 */}
  {streaming !== '' && (
    <Box flexDirection="column">
      <StreamingMarkdown highlight={highlight}>{streaming}</StreamingMarkdown>
      <Text color="cyan">▌</Text>
    </Box>
  )}

  {/* 4. pending — Spinner（思考中 / 工具执行中） */}
  {pending}
</Box>
```

**Ink `<Static>` 是关键性能决策**：已完成消息写入终端 scrollback 后不再重绘，避免长对话下全量 Markdown 重渲染导致闪烁与卡顿。

### 消息类型

`UIMessage` 有四种 `kind`，`HistoryMessage = UIMessage & { id: number }`：

| kind | 组件 | 展示 |
|------|------|------|
| `user` | `UserMessage` | 绿色 `›` 前缀 + 纯文本 |
| `reasoning` | `ReasoningItem` | 灰色 `🧠` 前缀 + 纯文本（思考过程冻结） |
| `assistant` | `Markdown` | 完整 Markdown 渲染 |
| `toolResult` | `ToolResultLine` | `@inkjs/ui` `StatusMessage`，`🔧 {name}`（仅展示工具名，不展示 result 文本） |

### 历史写入时机

`useConversation` 通过 `pushHistory` 注入 UI：

| 时机 | 调用方 | 内容 |
|------|--------|------|
| 用户发送 | `pushUser` | 用户输入文本 |
| reasoning 结束 | `pushHistory({kind:'reasoning'})` | 思考过程（正文开始或流结束仍无正文时冻结） |
| `chat()` 完成 | `pushAssistant` | 助手 Markdown 全文 |
| 工具执行后 | `pushToolResult` | 工具名（result 仅进 LLM 历史） |

LLM 真实对话历史（含 `system`、tool 消息、`reasoning_content`）由 `llmMessagesRef` 维护，与 UI 投影分离。

### Pending / Spinner 逻辑

`App.tsx` 根据状态决定 Zone1 底部 Spinner：

```tsx
const pending = conv.interaction !== null
  ? null                                              // HITL 激活：不显示 Spinner
  : conv.spinnerLabel !== null
    ? <Spinner label={conv.spinnerLabel} />           // 工具执行中
    : conv.isStreaming && conv.streaming === '' && conv.reasoning === ''
      ? <Spinner label="🤖 AI 思考中..." />           // 流已开始但 text/reasoning buffer 仍空
      : null
```

当 reasoning 或 text 已在流式区实时显示时，不再重复显示「思考中」Spinner。

---

## 中断与交互

CLI 的「中断」语义与 Web 端 LangGraph `interrupt()` 不同：**当前没有 AbortController / SIGINT 自定义处理**，流式 LLM 请求不可中途取消（`SIGINT` 仅用于退出前关闭 MCP 连接）。现有交互分为以下几类。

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
- **Ctrl+C** 由 `cli.ts` 的 `process.once('SIGINT')` 捕获，关闭 MCP 后 `process.exit(0)`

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

### 3. HITL 两条路径：权限闸门 与 interact 工具

CLI 的 HITL 统一走 `I_UI.interact`（`Effect.async` 挂起），但触发来源分两类：

**(a) 权限闸门（框架强制）** —— `confirm-gate.ts` 的 `defaultConfirmGate`。`ToolDef.risk` 为 `sensitive`/`destructive` 时，`agent-loop.ts` 在执行前自动触发标准 modal `⚠️ 权限确认`，AI 绕不过；用户取消则跳过执行。

```typescript
// agent-loop.ts handleToolCall
if (tool.risk && tool.risk !== 'safe') {
  const ok = yield* defaultConfirmGate(name, args)   // 内部 yield* interact({type:'modal'})
  if (!ok) {
    yield* pushToolResult(name, '用户拒绝执行')
    llmMessages.push({ role: 'tool', tool_call_id: tc.id, content: '用户拒绝执行' })
    return
  }
}
yield* setSpinner(`正在执行 ${name}...`)
const result = yield* tool.execute(args)
yield* setSpinner(null)
```

**(b) interact 工具（AI 主导）** —— `agent/interact-tools.ts` 导出 4 个 `risk:'safe'` 的 ToolDef，AI 可自行决定调用以向用户索取信息或请用户拍板：

| 工具 | 对应 InteractionRequest |
|------|--------------------------|
| `ask_input` | `{ type:'input', message, placeholder? }` |
| `ask_choice` | `{ type:'select', message, options }` |
| `ask_multi_choice` | `{ type:'multiSelect', message, options }` |
| `ask_confirm` | `{ type:'modal', title, body, actions }` |

工具 `execute` 内部 `yield* interact(...)`，与主调度循环无缝组合（`execute` 本身是 Effect）。Tushare 的 `resolve_stock` 工具也用同一机制：缺名时 `interact({type:'input'})` 提问、多匹配时 `interact({type:'select'})` 让用户选。

### 4. Effect 挂起 / 恢复（interruptId 路由）

`UI.interact` 用 `Effect.async` 挂起 Effect 程序，直到用户响应：

```typescript
interact: (request: InteractionRequest) =>
  Effect.async<InteractionResponse>((resume) => {
    const interruptId = randomUUID()                 // 本次挂起的唯一 id
    pendingInterruptIdRef.current = interruptId
    resolveRef.current = resp => resume(Effect.succeed(resp))
    setInteraction(request)                          // 渲染 Zone2
  }),
```

用户操作后 `respond({ type, payload })` 被调用，hook 内部补全当前挂起中断的 `interruptId` 并校验一致才 `resume`，防止过期/错配响应误触发恢复：

```typescript
const respond = (response: Omit<InteractionResponse, 'interruptId'>) => {
  const interruptId = pendingInterruptIdRef.current
  if (interruptId == null) return                    // 无挂起中断：忽略过期响应
  resolveRef.current?.({ interruptId, ...response })
  resolveRef.current = null
  pendingInterruptIdRef.current = null
  setInteraction(null)
}
```

`InteractionResponse` 形如 `{ interruptId: string, type: string, payload: unknown }`。没有 `resume(Effect.fail(...))` 分支——**取消语义由业务定义**（如 modal 选「取消」→ `defaultConfirmGate` 返回 `false` → 跳过执行；`ask_confirm` 选「取消」→ 返回字符串给 LLM）。

### 5. HITL 交互类型

`InteractionRenderer` 按 `request.type` 分发：

| type | 交互方式 |
|------|----------|
| `modal` | 左右箭头选按钮，回车确认（如权限确认 / ask_confirm） |
| `select` / `multiSelect` | 上下箭头 + 空格多选（★/■ 前缀，回车确认） |
| `input` | `TextInput` 收集额外输入（如 ask_input / resolve_stock 缺名） |
| `unlock` | 按指定键确认（如权限解锁） |

激活期间：

- `InputPrompt` 设 `isDisabled: true`，placeholder 为 `确认中…`
- Zone2 组件各自 `useInput` 接管键盘
- Zone1 不显示 pending Spinner

### 6. 中性协议对齐

`core/interrupt-protocol.ts` 把 CLI 的 `InteractionRequest/Response` 与中性协议 `@agent/protocol` 的 `InterruptRequest/Response` 互转（差异仅在 CLI 请求不带 `interruptId`，由 hook 挂起时生成）。本期仅做过程对齐，不做持久化，使 CLI 中断可作为中性协议的一等公民被消费（未来 CLI 直连 server / 接入 hooks 事件中断时复用）。

### 7. 端到端一轮对话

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
  Driver-->>Hook: reasoning_delta → reasoning buffer
  Hook-->>App: ReasoningItem 实时渲染
  Driver-->>Hook: text_delta（首个时冻结 reasoning） → streaming buffer
  Hook-->>App: StreamingMarkdown 实时渲染
  Driver-->>Agent: 完整 assistant 消息（含 reasoning_content）
  Agent->>Hook: commit() + pushAssistant → Static 冻结

  alt 有 tool_calls
    alt risk≠safe
      Agent->>Hook: interact(modal) 权限闸门挂起
      Hook-->>App: Zone2 确认 UI
      User->>App: 确认/取消
      App->>Hook: respond()
      Hook->>Agent: Effect 恢复（ok/false）
    end
    Agent->>Agent: execute（可能 yield* interact 工具）
    Agent->>Driver: 带 tool 结果再次 chat()
  end

  Hook->>Hook: 排空 pendingQueue
```

---

## 关键文件索引

| 路径 | 职责 |
|------|------|
| `packages/cli/src/cli.ts` | 入口：装配 Tushare agent + interactTools，注册 SIGINT/SIGTERM |
| `packages/cli/src/boot.tsx` | `render(<ConversationConfigProvider><App/></...>, { incrementalRendering: true })` |
| `packages/cli/src/ui/App.tsx` | 三区编排、Esc、pending、输入态 |
| `packages/cli/src/ui/hooks/use-conversation.ts` | React state + Live Layer + 队列 + HITL 挂起（interruptId 路由） |
| `packages/cli/src/ui/hooks/use-streaming-buffer.ts` | 流式文本缓冲（text / reasoning 各一实例） |
| `packages/cli/src/ui/hooks/use-highlight.ts` | shiki 高亮懒加载（github-dark，21 种语言） |
| `packages/cli/src/ui/components/conversation/index.tsx` | Static 历史 + reasoning 流式 + text 流式 + pending |
| `packages/cli/src/ui/components/markdown/index.tsx` | `Markdown` / `StreamingMarkdown` / 表格 / 代码块 |
| `packages/cli/src/ui/components/insteractions/index.tsx` | HITL 交互组件（modal/select/input/unlock） |
| `packages/cli/src/ui/components/line/index.tsx` | `InputPrompt` / `UserMessage` / `ToolResultLine` / `IntroLine` |
| `packages/cli/src/ui/components/provider/` | `ConversationConfigProvider` + `useConversationConfig`（React 19 `use`） |
| `packages/cli/src/core/types.ts` | `UIMessage`、`ToolDef`（含 `risk`）、`I_UI`、`UI`/`Driver` Context.Tag |
| `packages/cli/src/core/agent-loop.ts` | `agentLoop` + `handleToolCall`（risk 闸门 + execute） |
| `packages/cli/src/core/agent-effect.ts` | `chat`（reasoning+text 双 buffer）/ `interact` / `push*` / `setSpinner` |
| `packages/cli/src/core/confirm-gate.ts` | `defaultConfirmGate`：risk≠safe 的标准 modal 闸门 |
| `packages/cli/src/core/driver/types.ts` | `LlmDriver` 接口 + `LlmDriverEvent`（`text_delta`/`reasoning_delta`） |
| `packages/cli/src/core/driver/openai.ts` | OpenAI 流式实现，累积 tool_calls，回传 `reasoning_content` |
| `packages/cli/src/core/interrupt-protocol.ts` | CLI Interaction ↔ 中性 Interrupt 协议互转 |
| `packages/cli/src/agent/interact-tools.ts` | `ask_input`/`ask_choice`/`ask_multi_choice`/`ask_confirm` ToolDef |
| `packages/cli/src/agent/weather.ts` | 天气 ToolDef 示例（`Effect.match` 消化错误，risk=safe） |
| `packages/cli/src/agent/tushare.ts` | Tushare agent：`resolve_stock`（含 interact 多匹配选择）+ MCP 工具 |

### 主要依赖

| 库 | 用途 |
|----|------|
| `ink` | 终端 React、`Static`、`useInput`、`useApp` |
| `@inkjs/ui` | `Spinner`、`TextInput`、`StatusMessage` |
| `effect` | `agentLoop`、Context.Tag（`UI`/`Driver`）、`Layer` 注入、`Effect.async` 挂起 |
| `marked` | Markdown → Token AST |
| `shiki` | 代码语法高亮 |
| `string-width` | 表格列宽测量 |
| `supports-hyperlinks` | OSC8 终端超链接检测 |
| `openai` | 流式 Chat Completions |
| `@agent/protocol` | 中性中断协议（InterruptRequest/Response） |
| `@agent/tools` | Tushare MCP 客户端 / openMeteo / 股票解析 |
| `@modelcontextprotocol/sdk` | MCP 客户端 |

---

## 扩展点：真正的流式中断

若需「用户按 Esc/Ctrl+C 取消当前 LLM 流」，需在以下位置扩展（**当前均未实现**）：

1. **`OpenAIDriver`** — 传入 `AbortSignal`，`stream` 可 abort
2. **`useConversation.runChat`** — 暴露 `cancel`，中断 `Effect.runPromise`
3. **进程信号** — `process.on('SIGINT')` 当前仅关闭 MCP，需扩展为同时 abort 进行中的请求

当前设计更偏向：**流式不可打断 + 新消息排队 + HITL 阶段式确认 + Esc 退出应用**。
