# LangGraph v3 → AG-UI 事件映射

本文描述本仓库如何将 LangGraph **Event Streaming v3** 的 `ProtocolEvent` 投影为 [AG-UI](https://docs.agui.com/) `BaseEvent`，供 CopilotKit 与 SSE 消费。

HITL（人在回路）中断与恢复见 [LangGraph-v3-AGUI-HITL.md](./LangGraph-v3-AGUI-HITL.md)。


## 目标与前提

- LangGraph `@langchain/langgraph`，`streamEvents(input, { version: 'v3' })`
- AG-UI `@ag-ui/core` 事件类型（`EventType.*`）


## 架构分层

```mermaid
flowchart TB
  subgraph graph_pkg [packages/graph]
    Graph["*Graph.ts 图定义"]
    AT[AguiTransformer]
    Mappers["mapTools / mapMessages / mapInterrupt"]
    Graph --> AT
    AT --> Mappers
  end

  subgraph server [apps/server/agent]
    SGE[streamGraphAguiEvents.ts]
    GA[graphAgents.ts]
    GTA[GraphTransformerAguiAgent]
    GA --> SGE
    GA --> GTA
  end

  subgraph client [apps/client]
    CK[CopilotKit /copilotkit]
  end

  AT -->|extensions.aguiEvents| SGE
  GTA --> CK
```

| 层级 | 路径 | 职责 |
|------|------|------|
| 图定义 | `packages/graph/src/*Graph.ts` | Node、Edge、`interrupt()`；不含 HTTP/协议 |
| 投影层 | `packages/graph/src/stream/` | `AguiTransformer` 将 v3 协议事件转为 AG-UI |
| Server 编排 | `apps/server/src/agent/streamGraphAguiEvents.ts` | `RUN_STARTED`、drain 主协议流、读 `aguiEvents`、成功/失败收尾 |
| Agent 注册 | `apps/server/src/agent/graphAgents.ts` | `Graphs[name].compile` + `resolveStreamInput` + 导出 CopilotKit agent |
| CopilotKit 胶水 | `apps/server/src/agent/graphTransformerAguiAgent.ts` | `AsyncGenerator<BaseEvent>` → RxJS `Observable`（CopilotKit 要求） |


## 注册 Transformer

compile 时注入 factory；带 checkpointer 的图需传 `thread_id`：

```typescript
import { aguiTransformerFactory } from '@agent/graph'

const app = Graphs[name].compile({
  checkpointer: getCheckpointer(),
  transformers: [aguiTransformerFactory],
})
```

`aguiTransformerFactory()` 每次返回新的 `AguiTransformer` 实例。Server 侧按图名缓存编译产物（`graphAgents.ts` 的 `aguiCache`）。

单次 run 也可追加 transformers（与 compile 级 factory 类型合并）：

```typescript
await app.streamEvents(input, { version: 'v3', transformers: [aguiTransformerFactory] })
```


## v3 协议 → AG-UI 总览

`AguiTransformer.process(event: ProtocolEvent)` 按 **`event.method`** 分支（载荷在 `event.params.data`），默认 **`return true`**（原始 `tools` / `messages` / `custom` 仍出现在主协议流，便于调试；CopilotKit 应消费 `extensions.aguiEvents`，不必再解析 v2 风格事件名）：

| `ProtocolEvent.method` | v3 载荷类型 | AG-UI 输出 | 实现 |
|------------------------|-------------|------------|------|
| `tools` | `ToolsEventData` | `TOOL_CALL_*` | `mapToolsEventDataToAgUi` |
| `messages` | `MessagesEventData` | `TEXT_MESSAGE_*` + `REASONING_MESSAGE_*` | `mapMessagesEventDataToAgUi` |
| `custom` | 节点 `config.writer({ name, payload })` | `CUSTOM { name, value }`；或 `name==='agui'` 时解包为原生 AG-UI 事件 | `pushCustomEvent` |
| `tasks` | `data.interrupts[]` | （暂存，run 结束在 `finalize` 发出） | `collectTaskInterrupts` |
| `values` | 图状态快照 | （暂存 `#lastValues`，供中断收尾 `STATE_SNAPSHOT`） | `process` 内赋值 |

`AguiMappedEvent` 联合类型：`AguiToolEvent | AguiTextMessageEvent | AguiReasoningEvent | CustomEvent | StateSnapshotEvent | RunFinishedEvent`。


## 工具事件映射

来源：`packages/graph/src/stream/mapToolsToAgUi.ts`

v3 将 LangChain `on_tool_*` 转为 `ToolsEventData`（`import type { ToolsEventData } from '@langchain/langgraph'`）：

| `data.event` | 主要字段 | AG-UI 序列 |
|--------------|----------|------------|
| `tool-started` | `tool_name`, `tool_call_id`, `input` | `TOOL_CALL_START` + `TOOL_CALL_ARGS` |
| `tool-finished` | `tool_call_id`, `output` | `TOOL_CALL_END` + `TOOL_CALL_RESULT` |
| `tool-output-delta` | `tool_call_id`, `delta` | `TOOL_CALL_CHUNK` |
| `tool-error` | `tool_call_id`, `message` | `TOOL_CALL_END` + `TOOL_CALL_RESULT`（带 `error`） |

`AguiToolEvent` = `ToolCallStartEvent | ToolCallArgsEvent | ToolCallEndEvent | ToolCallResultEvent | ToolCallChunkEvent`。


## 文本与推理消息映射

来源：`packages/graph/src/stream/mapMessagesToAgUi.ts`

映射器同时处理两类内容块，维护一个 `TextMessageMapState`（`activeMessageId` + `activeReasoningMessageId`）：

### 文本流（`TEXT_MESSAGE_*`）

| `data.event` | AG-UI |
|--------------|-------|
| `message-start` | `TEXT_MESSAGE_START`（`role: 'assistant'`），记录 `activeMessageId` |
| `content-block-delta`（`delta.type === 'text-delta'`） | `TEXT_MESSAGE_CONTENT`（`delta: text`）；空 text 不发 |
| `message-finish` | `TEXT_MESSAGE_END`（若 reasoning 块未 END，先补发 `REASONING_MESSAGE_END`） |

### 推理流（`REASONING_MESSAGE_*`，DeepSeek reasoning_content）

把 DeepSeek 等模型的 `reasoning_content` 暴露为独立思考流，供 CopilotChat 原生渲染、供 writer 编辑器等自定义消费。所有 agent 共用此映射器，一处生效。

| `data.event` | AG-UI |
|--------------|-------|
| `content-block-start`（`content.type === 'reasoning'`） | `REASONING_MESSAGE_START`，`messageId = ${activeMessageId}:reasoning:${index}`，`role: 'reasoning'` |
| `content-block-delta`（`delta.type === 'reasoning-delta'`） | `REASONING_MESSAGE_CONTENT`（`delta: reasoning`）；缺 `content-block-start` 时按 `index` 隐式开一个思考消息 |
| `content-block-finish`（`content.type === 'reasoning'`） | `REASONING_MESSAGE_END`，清空 `activeReasoningMessageId` |
| `message-finish` | 若 `activeReasoningMessageId` 仍非空，兜底补发 `REASONING_MESSAGE_END` |

`text` 类型的 `content-block-start` 不产生事件（text 块由 `message-start` + `text-delta` 隐式承载）。`AguiReasoningEvent` = `ReasoningMessageStartEvent | ReasoningMessageContentEvent | ReasoningMessageEndEvent`。

> 通道分流：reasoning 事件**只进 `aguiEvents` 主通道**；`TEXT_MESSAGE_*` 额外进 `messageEvents`（保持其文本类型约束）。文本优先走 `extensions.messageEvents` / `aguiEvents`，不必再单独消费 `stream.messages` 原始通道。


## 自定义事件

在图节点内调用 `config.writer`（v3 流式挂在 `config.writer`，非 `configurable.writer`）：

```typescript
async function agent(state, config: LangGraphRunnableConfig) {
  config.writer?.({
    name: 'order_tool_progress',
    payload: { orderId: '10086', step: 'dispatch' },
  })
  // ...
}
```

`ToolNode` 内 tool 回调通常拿不到 graph `writer`；自定义进度事件应放在节点函数里。示例：`simpleToolCallGraph` 首轮 `agent` 发出 `order_tool_progress`。

### 投影规则（`pushCustomEvent`）

1. 从 `event.params.data` 解出 `name`（缺省 `'custom'`）与 `value`（`payload` 字段，缺省整个 record）。
2. **`name === 'agui'` 解包**（常量 `AGUI_WRITER_EVENT = 'agui'`，与 `@agent/claude-agent` 一致）：若 `value` 是对象且含 `type` 字段，视为原生 AG-UI 事件，直接推入 `aguiEvents`；并按 `type` 路由到 `toolEvents`（`TOOL_CALL_*`）或 `messageEvents`（`TEXT_MESSAGE_*`）。`claudeAgentGraph` 把 `config.writer` 透传给 `runQueryInGraphNode`，后者以 `{ name: 'agui', payload: <AG-UI event> }` 形式回传，借此复用 AG-UI 事件流。
3. 其余 `name` 投影为 `{ type: EventType.CUSTOM, name, value, timestamp }`，同时进 `customEvents` 与 `aguiEvents`。

### writer 润色修改摘要（`writer_change_summaries`）

`writerGraph` 的 `writer` 节点在润色完成后：

1. `computeHunks(original, polished)`（diff-match-patch 行级 diff，相邻增删行合并 block）得到 `Hunk[]`；
2. `summaryLlm`（`WriterHunkSummariesSchema` 结构化输出）按 hunk 索引顺序生成 ≤20 字说明；
3. 组装成 `WriterChangeSummary[]`（含 `hintFrom`、`originalText`、`newText`、`summary`），经 `config.writer({ name: WRITER_CHANGE_SUMMARIES_EVENT, payload: { changes } })` 发出。

`WRITER_CHANGE_SUMMARIES_EVENT = 'writer_change_summaries'`，schema 与共享逻辑定义在 `packages/protocol/src/writer.ts`，server/client 共用同一份 `computeHunks`/`hunkKey` 以保证 hunk 划分一致。


## 扩展通道

`AguiTransformer.init()` 创建四个 `StreamChannel`：

| 通道 | 元素类型 | 用途 |
|------|----------|------|
| `extensions.toolEvents` | `AguiToolEvent` | 仅工具 AG-UI 事件；单测/调试 |
| `extensions.messageEvents` | `AguiTextMessageEvent` | 仅 `TEXT_MESSAGE_*`（不含 reasoning） |
| `extensions.customEvents` | `CustomEvent` | 仅 CUSTOM 事件（不含 `agui` 解包出的原生事件） |
| `extensions.aguiEvents` | `AguiMappedEvent` | **主通道**：上述合并 + `finalize()` 中断收尾 |

`aguiEvents` 内事件顺序与图执行中 `process` 调用顺序一致（tool / message / custom 交错时按到达顺序合并）。


## AguiTransformer 生命周期

1. **`init()`** — 创建四个 channel，重置 `#textMessageState`（`activeMessageId`/`activeReasoningMessageId`）、`#lastValues`、`#interrupts`、`#emittedRunFinished`。
2. **`process(event)`** — 按 method 映射并 `push` 到对应 channel；`tasks` 只收集 interrupt，不立即 yield；`values` 缓存快照。
3. **`finalize()`** — 若 `#interrupts` 非空且 `aguiRunContext.current` 有 `threadId`/`runId`，调用 `buildInterruptFinalizeEvents`（`emitLegacyCustom: true`，附带 `#lastValues` 作 `snapshot`）写入 `aguiEvents`，遇 `RUN_FINISHED` 置 `#emittedRunFinished = true`，最后清空 `#interrupts`。

`aguiRunContext`（`packages/graph/src/stream/aguiRunContext.ts`，仅 `{ current? }` 模块级单例）由 Server 在每次 run 开始时设置，供 `finalize` 填充 `RUN_FINISHED.threadId/runId`。


## 中断 finalize 事件

来源：`packages/graph/src/stream/mapInterruptToAgUi.ts`

`buildInterruptFinalizeEvents(options)` 按顺序产出：

1. **`STATE_SNAPSHOT`**（仅当传入 `snapshot`）— 携带图状态快照。
2. **`CUSTOM { name: 'on_interrupt', value: payload }`**（仅当 `emitLegacyCustom`，默认 `true`）— CopilotKit `useInterrupt` 仍订阅此 legacy 事件，每条 interrupt 一条。
3. **`RUN_FINISHED`** — `outcome: { type: 'interrupt', interrupts: Interrupt[] }`。

`mapInterruptPayloadToAgUi(lg)` 把 `InterruptPayload` 映射为 AG-UI `Interrupt`：

- `id` ← `lg.interruptId`
- `reason` ← `payload.reason`（字符串）→ 否则 `payload.type === 'approval'` 时 `INTERRUPT_REASON_CONFIRMATION = 'confirmation'` → 否则 `payload.type` → 否则 `'input_required'`
- `message`、`toolCallId`、`responseSchema`（可选，按字段存在性透传）
- `metadata` ← `{ ...record, payload }`

## Resume 解析

来源：`packages/graph/src/stream/resolveResumeInput.ts`

`resolveResumeFromRunAgentInput(input)` 从 AG-UI `RunAgentInput` 解析 LangGraph `Command({ resume })` 的 resume 值，优先级：

1. `input.resume[]`（AG-UI 规范）：单条 `resolved` → 取其 `payload`；多条 `resolved` → `Object.fromEntries([interruptId, payload])`；全部 `cancelled` → `{ approved: false, reason: '用户取消' }`。
2. `input.forwardedProps.command.resume`（CopilotKit legacy）：字符串则 `JSON.parse` 为 `ApprovalDecision`（失败兜底 `{ approved: true }`），对象且含 `approved` 则直用，否则原样返回。

`hitl`、`tushare` agent 的 `resolveStreamInput` 在检测到 resume 时返回 `new Command({ resume })` 回灌中断点。


## Server 消费模式

`apps/server/src/agent/streamGraphAguiEvents.ts` 是 CopilotKit 路径的统一编排：

```typescript
yield { type: EventType.RUN_STARTED, threadId, runId, input }

aguiRunContext.current = { threadId, runId }

const stream = await graph.streamEvents(streamInput, {
  version: 'v3',
  configurable: { thread_id: threadId },
})

// 必须并行：drain 主协议流驱动 transformer，同时读 aguiEvents
let streamError: unknown
const protocolDone = (async () => {
  try { for await (const _ of stream) { /* drain */ } }
  catch (err) { streamError = err }
})()

for await (const event of stream.extensions.aguiEvents) {
  yield event as BaseEvent
}

await protocolDone
if (streamError != null) throw streamError
```

收尾逻辑（在 `try` 内，drain 完成后）：

- 若已收到的 `aguiEvents` 中**尚无** `RUN_FINISHED` 且 `stream.interrupted`：用 `stream.interrupts` + `await stream.output`（作 `snapshot`）再调 `buildInterruptFinalizeEvents`（与 transformer `finalize()` 双路径兜底）。
- 若尚无 `RUN_FINISHED` 且未中断：发 `RUN_FINISHED`，`outcome: { type: 'success' }`。
- 若已有 `RUN_FINISHED`（中断 finalize 已发）：不再重复发。

异常处理（`catch`）：

- 打印 `[streamGraphAguiEvents]` 错误日志（stream 内部错误不会被 honoBridge 捕获，否则终端无线索）。
- 若尚无 `RUN_FINISHED`，发 `RUN_ERROR { message }`。**不再发 `RUN_FINISHED`**——`RUN_ERROR` 已是 ag-ui 终态，再发 `RUN_FINISHED` 会让 ag-ui client 抛 `AGUIError`。

`finally`：`ConversationService.touch(userId, threadId)` 刷新会话，`delete aguiRunContext.current`。

各 agent 定义在 `apps/server/src/agent/graphAgents.ts` 的 `GRAPH_AGENT_DEFINITIONS`，只需提供 `description` 与 `resolveStreamInput`。当前注册：`claudeAgent`、`simple`、`simpleToolCall`、`weather`、`obsidian`、`hitl`、`tushare`、`writer`。


## 测试

| 测试文件 | 断言内容 |
|----------|----------|
| `packages/graph/src/stream/mapMessagesToAgUi.test.ts` | 文本/reasoning 映射、空 text-delta、缺 content-block-start 隐式开思考消息、message-finish 兜底 END（9 例） |
| `packages/graph/src/stream/aguiTransformer.test.ts` | `name=agui` custom 解包为原生 `TEXT_MESSAGE_*`/`TOOL_CALL_*` 并路由到对应子通道 |
| `packages/graph/src/stream/mapInterruptToAgUi.test.ts` | approval → `Interrupt` 映射；`buildInterruptFinalizeEvents` 产出 STATE_SNAPSHOT + legacy CUSTOM + RUN_FINISHED(interrupt) |
| `packages/graph/src/simpleToolCallGraph.test.ts` | `toolEvents` / `customEvents` / `messageEvents` 顺序 + `aguiEvents` 按 protocol 顺序合并 tool/custom/message |
| `packages/graph/src/hitlGraph.test.ts` | interrupt 后 `aguiEvents` 含 `RUN_FINISHED.outcome.interrupt` |

单测消费扩展通道示例：

```typescript
const stream = await app.streamEvents(input, { version: 'v3', configurable: { thread_id } })

await Promise.all([
  Array.fromAsync(stream.extensions.toolEvents),
  Array.fromAsync(stream.extensions.messageEvents),
  Array.fromAsync(stream.extensions.customEvents),
])
```



## 代码索引

| 模块 | 路径 |
|------|------|
| Transformer | `packages/graph/src/stream/aguiTransformer.ts` |
| 工具映射 | `packages/graph/src/stream/mapToolsToAgUi.ts` |
| 文本/推理映射 | `packages/graph/src/stream/mapMessagesToAgUi.ts` |
| 中断映射 | `packages/graph/src/stream/mapInterruptToAgUi.ts` |
| Resume 解析 | `packages/graph/src/stream/resolveResumeInput.ts` |
| Run 上下文 | `packages/graph/src/stream/aguiRunContext.ts` |
| 中性中断协议 + writer 域 | `packages/protocol/src/index.ts`、`packages/protocol/src/writer.ts` |
| Server 编排 | `apps/server/src/agent/streamGraphAguiEvents.ts` |
| Agent 注册 | `apps/server/src/agent/graphAgents.ts` |
| CopilotKit 胶水 | `apps/server/src/agent/graphTransformerAguiAgent.ts` |
| 示例图 | `simpleToolCallGraph.ts`、`hitlGraph.ts`、`weatherGraph.ts`、`tushareGraph.ts`、`writerGraph.ts`、`claudeAgentGraph.ts`、`obsidianGraph.ts`、`simpleGraph.ts` |
