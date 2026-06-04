# LangGraph v3 → AG-UI：中断与人在回路（HITL）

本文描述本仓库如何实现 LangGraph `interrupt()` 与 AG-UI / CopilotKit 人在回路全链路。事件映射基础见 [LangGraph-v3-AGUI-事件映射.md](./LangGraph-v3-AGUI-事件映射.md)。

---

## 核心模型：HTTP 无状态 + 两阶段 Run

HTTP 无法在中途「挂起连接等用户点按钮」。正确做法是：

1. **Run 1**：用户发起操作 → 图执行到 `interrupt()` → 投影层发出中断 AG-UI 事件 → **SSE/HTTP 正常结束**（状态持久化在 checkpointer）
2. **Run 2**：用户批准/拒绝 → 新请求携带 `resume` → `Command({ resume })` + 相同 `thread_id` → 图从 checkpoint 继续

```mermaid
sequenceDiagram
  participant User
  participant Client
  participant Server
  participant Graph

  User->>Client: 输入敏感操作
  Client->>Server: RunAgentInput threadId runId
  Server->>Graph: streamEvents v3
  Graph->>Graph: interrupt approval payload
  Graph-->>Server: aguiEvents interrupted true
  Server-->>Client: STATE_SNAPSHOT CUSTOM on_interrupt RUN_FINISHED interrupt
  Note over Client,Server: 连接结束 checkpoint 保留

  User->>Client: 点击批准
  Client->>Server: resume approved true
  Server->>Graph: Command resume 同 thread_id
  Graph-->>Server: execute 节点完成
  Server-->>Client: TEXT_MESSAGE summary RUN_FINISHED success
```

**优势**：中断期间不占长连接；审批界面再久也不会拖垮 Server 连接数。

---

## 图内核

`packages/graph/src/hitlGraph.ts`：

```typescript
const decision = interrupt<ApprovalInterruptPayload, ApprovalDecision>({
  type: 'approval',
  message: `请确认敏感操作：${state.input}`,
  details: state.input,
})
return { approval: decision }
```

- **必须** compile 时带 `checkpointer`（dev 用 `MemorySaver`，见 `apps/server/src/graphs/memoryCheckpointer.ts`）
- **必须** compile 时带 `transformers: [aguiTransformerFactory]`
- `interrupt()` 返回值即 resume 时用户传入的 `ApprovalDecision`

类型定义：`packages/graph/src/hitl/types.ts`

```typescript
export interface ApprovalInterruptPayload {
  type: 'approval'
  message: string
  details: string
}

export interface ApprovalDecision {
  approved: boolean
  reason?: string
}
```

---

## 中断如何被捕获

两条路径汇聚到同一套 AG-UI 收尾事件：

### 1. Transformer 内（`finalize`）

`AguiTransformer.process` 处理 `method === 'tasks'` 时，从 `event.params.data.interrupts` 收集 `InterruptPayload` 到 `#interrupts`。

run 结束时 `finalize()`：若 `#interrupts` 非空且 `aguiRunContext.current` 已设置，调用 `buildInterruptFinalizeEvents`。

### 2. Server 兜底（`streamGraphAguiEvents`）

若 `aguiEvents` 流结束时尚无 `RUN_FINISHED`，且 `stream.interrupted === true`：

```typescript
for (const ev of buildInterruptFinalizeEvents({
  threadId,
  runId,
  interrupts: stream.interrupts,
  snapshot: await stream.output,
}))
  yield ev
```

---

## 中断 → AG-UI 投影

`packages/graph/src/stream/mapInterruptToAgUi.ts`

`buildInterruptFinalizeEvents` 按序发出：

| 顺序 | AG-UI 事件 | 说明 |
|------|------------|------|
| 1 | `STATE_SNAPSHOT` | 可选，来自 `#lastValues` 或 `stream.output` |
| 2 | `CUSTOM name: 'on_interrupt'` | CopilotKit `useInterrupt` 订阅；`value` 为 interrupt payload |
| 3 | `RUN_FINISHED` | `outcome: { type: 'interrupt', interrupts: [...] }` |

单个 interrupt 映射规则（`mapInterruptPayloadToAgUi`）：

- `payload.type === 'approval'` → AG-UI `reason: 'confirmation'`（常量 `INTERRUPT_REASON_CONFIRMATION`）
- 其他 `payload.type` 字符串 → 用作 `reason`，默认 `'input_required'`
- `message` / `toolCallId` / `responseSchema` 从 payload 透传

测试断言见 `hitlGraph.test.ts`：`interrupts[0].reason === 'confirmation'`。

---

## Server：hitlAgent

`apps/server/src/agent/hitlAgent.ts`

```typescript
resolveStreamInput: (inp) => {
  const resume = resolveResumeFromRunAgentInput(inp)
  if (resume != null)
    return new Command({ resume })
  return {
    input: extractLastUserMessage(inp, {
      stateKeys: ['input'],
      defaultMessage: '向账户 0x123... 转账 100 ETH',
    }),
  }
},
formatSummary: values => formatHitlResult(values.result),
```

- 首次 run：传入 `{ input: string }`
- Resume run：传入 `Command({ resume: ApprovalDecision })`
- 成功后 `formatSummary` 根据 `HitlWorkflowResult` 生成收尾 assistant 文本

注册：`apps/server/src/agent/index.ts` → CopilotKit `hitl` agent。

---

## Resume 解析

`packages/graph/src/stream/resolveResumeInput.ts` — `resolveResumeFromRunAgentInput(input)`

优先级：

1. **`RunAgentInput.resume[]`**（AG-UI 规范）
   - 单条 `status: 'resolved'` → 其 `payload`
   - 多条 resolved → `{ [interruptId]: payload }`
   - 全部 `cancelled` → `{ approved: false, reason: '用户取消' }`
2. **`forwardedProps.command.resume`**（CopilotKit 路径）
   - 解析为 `ApprovalDecision`（支持 JSON 字符串或对象）

Server 无需区分来源，统一得到 resume 值后包装 `Command({ resume })`。

---

## Client

页面：`apps/client/src/routes/hitl.tsx`

### 传入图输入

`useAgentContext` 将敏感操作描述写入 CopilotKit state，Server 侧 `extractLastUserMessage` 读取 `state.input`：

```typescript
useAgentContext({
  description: '待审批的敏感操作描述，传入 LangGraph 的 input 字段',
  value: { input: sensitiveInput },
})
```

### 审批 UI

`apps/client/src/components/hitl/HitlInterruptUi.tsx`：

```typescript
useInterrupt({
  agentId: AGENT_IDS.hitl,
  enabled: event => event.name === 'on_interrupt',
  render: ({ event, resolve }) => {
    const payload = narrowApprovalInterruptValue(event.value)
    // ...
    onApprove={() => resolve({ approved: true })}
    onReject={() => resolve({ approved: false, reason: '用户拒绝' })}
  },
})
```

`narrowApprovalInterruptValue`（`apps/client/src/lib/hitlContracts.ts`）与 graph 侧 `ApprovalInterruptPayload` schema 对齐。

`CopilotRuntimeReady` 确保 CopilotKit runtime 连接完成后再渲染 Chat，避免 interrupt UI 错位。

---

## 契约对齐

| 位置 | 类型 / 校验 |
|------|-------------|
| Graph | `ApprovalInterruptPayload`、`ApprovalDecision` |
| AG-UI interrupt | `reason: 'confirmation'`（approval 类型） |
| Client zod | `approvalInterruptValueSchema` |
| CopilotKit CUSTOM | `name: 'on_interrupt'` |

---

## 端到端验证

### 单元测试

```bash
pnpm exec vitest run packages/graph/src/hitlGraph.test.ts
```

流程：首次 run → 断言 `RUN_FINISHED.outcome.type === 'interrupt'` → `Command({ resume: { approved: true } })` → 无二次 interrupt。

### 本地页面

1. `pnpm dev`
2. 打开 `https://localhost:5173/hitl`
3. 等待「正在连接 Agent 运行时…」消失
4. 发送消息 → 聊天流中出现审批卡 → 批准/拒绝 → 收到收尾文案

### curl 调试

```bash
# Run 1：触发 interrupt
curl -sk -N -X POST https://localhost:3000/api/agent/hitl/run \
  -H 'Content-Type: application/json' \
  -d '{"threadId":"t1","runId":"r1","messages":[{"id":"m1","role":"user","content":"开始"}],"state":{"input":"向 0x123 转账 100 ETH"}}'

# Run 2：resume（需 CopilotKit 或 AG-UI resume 字段；见 resolveResumeFromRunAgentInput）
```

SSE 帧：`event: agent_event`，`data` 为 AG-UI JSON。

---

## 设计要点

| 要点 | 实现 |
|------|------|
| 中断后释放连接 | `RUN_FINISHED` 发出后 HTTP/SSE 结束；状态在 checkpointer |
| 并发隔离 | `AgentController` 每次 `agent.clone().run(body)` |
| 扩展新 HITL 工作流 | 新图 + 新 `*Agent.ts` + `index.ts` 注册；不改 Transformer 核心 |
| 双路径中断收尾 | `AguiTransformer.finalize()` + `streamGraphAguiEvents` 读 `stream.interrupted` |

---

## 代码索引

| 模块 | 路径 |
|------|------|
| HITL 图 | `packages/graph/src/hitlGraph.ts` |
| 类型 | `packages/graph/src/hitl/types.ts` |
| 中断映射 | `packages/graph/src/stream/mapInterruptToAgUi.ts` |
| Resume | `packages/graph/src/stream/resolveResumeInput.ts` |
| Server Agent | `apps/server/src/agent/hitlAgent.ts` |
| Server 编排 | `apps/server/src/agent/streamGraphAguiEvents.ts` |
| Client 页面 | `apps/client/src/routes/hitl.tsx` |
| Client interrupt UI | `apps/client/src/components/hitl/HitlInterruptUi.tsx` |
