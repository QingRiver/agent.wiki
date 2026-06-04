# LangGraph v3 → AG-UI 事件映射

本文描述本仓库如何将 LangGraph **Event Streaming v3** 的 `ProtocolEvent` 投影为 [AG-UI](https://docs.ag-ui.com/) `BaseEvent`，供 CopilotKit 与 SSE 消费。

HITL（人在回路）中断与恢复见 [LangGraph-v3-AGUI-HITL.md](./LangGraph-v3-AGUI-HITL.md)。


## 目标与前提

- LangGraph `@langchain/langgraph@1.3.x`，`streamEvents(input, { version: 'v3' })`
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
    Agent["*Agent.ts"]
    GTA[GraphTransformerAguiAgent]
    SGE --> Agent
    Agent --> GTA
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
| Agent 注册 | `apps/server/src/agent/*Agent.ts` | `compile` + `resolveStreamInput` + 导出 CopilotKit agent |
| CopilotKit 胶水 | `graphTransformerAguiAgent.ts` | `AsyncGenerator<BaseEvent>` → RxJS `Observable`（CopilotKit 要求） |


## 注册 Transformer

compile 时注入 factory；带 checkpointer 的图需传 `thread_id`：

```typescript
import { aguiTransformerFactory } from '@agent/graph'

const app = simpleToolCallGraph.compile({
  checkpointer: devMemoryCheckpointer,
  transformers: [aguiTransformerFactory],
})
```

Server 侧见 `apps/server/src/agent/simpleToolCallAgent.ts` 等文件。

单次 run 也可追加 transformers（与 compile 级 factory 类型合并）：

```typescript
await app.streamEvents(input, { version: 'v3', transformers: [aguiTransformerFactory] })
```


## v3 协议 → AG-UI 总览

`AguiTransformer.process(event: ProtocolEvent)` 按 **`event.method`** 分支（载荷在 `event.params.data`）：

| `ProtocolEvent.method` | v3 载荷类型 | AG-UI 输出 | 实现 |
|------------------------|-------------|------------|------|
| `tools` | `ToolsEventData` | `TOOL_CALL_*` | `mapToolsEventDataToAgUi` |
| `messages` | `MessagesEventData` | `TEXT_MESSAGE_*` | `mapMessagesEventDataToAgUi` |
| `custom` | 节点 `config.writer(...)` | `CUSTOM { name, value }` | `pushCustomEvent` |
| `tasks` | `data.interrupts[]` | （暂存，run 结束在 `finalize` 发出） | `collectTaskInterrupts` |
| `values` | 图状态快照 | （暂存 `#lastValues`，供中断收尾） | `process` 内赋值 |

`process()` 默认 **`return true`**：原始 `tools` / `messages` / `custom` 仍出现在主协议流，便于调试；**CopilotKit 应消费 `extensions.aguiEvents`**，不必再解析 v2 风格事件名。


## 工具事件映射

来源：`packages/graph/src/stream/mapToolsToAgUi.ts`

v3 将 LangChain `on_tool_*` 转为 `ToolsEventData`（`import type { ToolsEventData } from '@langchain/langgraph'`）：

| `data.event` | 主要字段 | AG-UI 序列 |
|--------------|----------|------------|
| `tool-started` | `tool_name`, `tool_call_id`, `input` | `TOOL_CALL_START` + `TOOL_CALL_ARGS` |
| `tool-finished` | `tool_call_id`, `output` | `TOOL_CALL_END` + `TOOL_CALL_RESULT` |
| `tool-output-delta` | `tool_call_id`, `delta` | `TOOL_CALL_CHUNK` |
| `tool-error` | `tool_call_id`, `message` | `TOOL_CALL_END` + `TOOL_CALL_RESULT`（带 `error`） |


## 文本消息映射

来源：`packages/graph/src/stream/mapMessagesToAgUi.ts`

需维护 `TextMessageMapState.activeMessageId`（同一 run 内多段 assistant 文本）：

| `data.event` | AG-UI |
|--------------|-------|
| `message-start` | `TEXT_MESSAGE_START`（`role: 'assistant'`） |
| `content-block-delta`（`delta.type === 'text-delta'`） | `TEXT_MESSAGE_CONTENT`（`delta: text`） |
| `message-finish` | `TEXT_MESSAGE_END` |

文本优先走 **`extensions.messageEvents`** / **`aguiEvents`**，不必再单独消费 `stream.messages` 原始通道。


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

投影：`{ type: EventType.CUSTOM, name, value }`，其中 `value` 为 writer 的 `payload`。


## 扩展通道

`AguiTransformer.init()` 创建四个 `StreamChannel`：

| 通道 | 用途 |
|------|------|
| `extensions.toolEvents` | 仅工具 AG-UI 事件；单测/调试 |
| `extensions.messageEvents` | 仅文本 AG-UI 事件 |
| `extensions.customEvents` | 仅 CUSTOM 事件 |
| `extensions.aguiEvents` | **主通道**：上述合并 + `finalize()` 中断收尾 |

`aguiEvents` 内事件顺序与图执行中 `process` 调用顺序一致（tool / message / custom 交错时按到达顺序合并）。


## AguiTransformer 生命周期

1. **`init()`** — 创建四个 channel，重置 interrupt 集合与 `#lastValues`
2. **`process(event)`** — 按 method 映射并 `push` 到对应 channel；`tasks` 只收集 interrupt，不立即 yield
3. **`finalize()`** — 若 `#interrupts` 非空且 `aguiRunContext.current` 有 `threadId`/`runId`，调用 `buildInterruptFinalizeEvents` 写入 `aguiEvents`（详见 HITL 文档）

`aguiRunContext`（`packages/graph/src/stream/aguiRunContext.ts`）由 Server 在每次 run 开始时设置，供 `finalize` 填充 `RUN_FINISHED.threadId/runId`。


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
const protocolDone = (async () => {
  for await (const _ of stream) { /* drain */ }
})()

for await (const event of stream.extensions.aguiEvents) {
  yield event as BaseEvent
}

await protocolDone
```

收尾逻辑：

- 若 `aguiEvents` 中**尚无** `RUN_FINISHED` 且 `stream.interrupted`：用 `stream.interrupts` + `stream.output` 再调 `buildInterruptFinalizeEvents`（与 `finalize()` 双路径兜底）
- 正常结束：可选 `formatSummary` 补一条 assistant 文本 + `RUN_FINISHED outcome: { type: 'success' }`
- 异常：`RUN_ERROR` + `RUN_FINISHED`

各 Agent（`hitlAgent.ts`、`weatherAgent.ts` 等）只需提供 `resolveStreamInput` 与可选 `formatSummary`。


## 测试

| 测试文件 | 断言内容 |
|----------|----------|
| `packages/graph/src/simpleToolCallGraph.test.ts` | `toolEvents` / `customEvents` / `messageEvents` / `aguiEvents` 顺序 |
| `packages/graph/src/hitlGraph.test.ts` | interrupt 后 `RUN_FINISHED.outcome.interrupt`，resume 后无二次 interrupt |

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
| 消息映射 | `packages/graph/src/stream/mapMessagesToAgUi.ts` |
| 中断映射 | `packages/graph/src/stream/mapInterruptToAgUi.ts` |
| Resume 解析 | `packages/graph/src/stream/resolveResumeInput.ts` |
| Server 编排 | `apps/server/src/agent/streamGraphAguiEvents.ts` |
| 示例图 | `simpleToolCallGraph.ts`、`hitlGraph.ts`、`weatherGraph.ts` |
