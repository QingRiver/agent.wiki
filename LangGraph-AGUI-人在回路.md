# LangGraph v3 → AG-UI：中断与人在回路（HITL）

本文描述本仓库如何实现 LangGraph `interrupt()` 与 AG-UI / CopilotKit 人在回路全链路。事件映射基础见 [LangGraph-v3-AGUI-事件映射.md](./LangGraph-v3-AGUI-事件映射.md)。

中断协议被抽成中性包 `@agent/protocol`，不绑定 langgraph/CLI 任一中断源；各中断源各自做一层薄映射到此处。本文按「协议 → 图内核 → 投影 → Server → Client → CLI」顺序展开。

---

## 核心模型：HTTP 无状态 + 两阶段 Run

HTTP 无法在中途「挂起连接等用户点按钮」。正确做法是：

1. **Run 1**：用户发起操作 → 图执行到 `interrupt()` → 投影层发出中断 AG-UI 事件 → **SSE/HTTP 正常结束**（状态持久化在 checkpointer）
2. **Run 2**：用户响应 → 新请求携带 `resume` → `Command({ resume })` + 相同 `thread_id` → 图从 checkpoint 继续

```mermaid
sequenceDiagram
  participant User
  participant Client
  participant Server
  participant Graph

  User->>Client: 触发需审批/索取信息的操作
  Client->>Server: RunAgentInput threadId runId
  Server->>Graph: streamEvents v3
  Graph->>Graph: interrupt() payload（input/select/modal/...）
  Graph-->>Server: aguiEvents interrupted=true
  Server-->>Client: STATE_SNAPSHOT + CUSTOM on_interrupt + RUN_FINISHED interrupt
  Note over Client,Server: 连接结束 checkpoint 保留 pendingInterrupt

  User->>Client: 填写/选择/批准
  Client->>Server: resume[{interruptId,status:resolved,payload}]
  Server->>Graph: Command({resume}) 同 thread_id
  Graph-->>Server: 节点继续
  Server-->>Client: TEXT_MESSAGE / RUN_FINISHED success
```

**优势**：中断期间不占长连接；审批界面再久也不会拖垮 Server 连接数。

---

## 中性协议：`@agent/protocol`

`packages/protocol/src/index.ts` 定义中断协议的一等公民类型，全部 6 种交互形态：

```typescript
export type InterruptRequest
  = | { interruptId: string, type: 'input',       message: string, placeholder?: string }
    | { interruptId: string, type: 'select',      message: string, options: SelectOption[] }
    | { interruptId: string, type: 'multiSelect', message: string, options: SelectOption[] }
    | { interruptId: string, type: 'modal',       title: string, body: string, actions: string[] }
    | { interruptId: string, type: 'approval',    message: string, details: string }
    | { interruptId: string, type: 'unlock',      message: string, key: string }

export interface InterruptResponse {
  interruptId: string
  type: InterruptKind
  payload: unknown
}

/** 各 type 对应的响应 payload 形状 */
export interface InterruptPayloadByKind {
  input:       { value: string }
  select:      { value: string }
  multiSelect: { values: string[] }
  modal:       { action: string }
  approval:    { approved: boolean, reason?: string }
  unlock:      Record<string, never>
}
```

- `interruptId` 是恢复路由的唯一依据；多并发中断时靠 id 匹配回正确中断点。
- `ApprovalDecision = { approved: boolean, reason?: string }` 跨层共用。
- `PendingInterruptSchema`：`InterruptRequest` 的 zod 镜像，用于从 checkpoint hydrate 挂起中断（见下文 pendingInterrupt 挂起态）。
- `ThreadState = { pendingInterrupt: PendingInterrupt | null }`：图执行态对外形状，checkpoints.sqlite 为唯一真相源。
- `toResponse(interruptId, type, payload)` 辅助构造类型安全的 `InterruptResponse`。

本包不含持久化、不含断线重试；跨进程恢复由 langgraph checkpoint 后端承担。

---

## 图内核

### 1. 通用 ask_* 工具：`packages/graph/src/hitl/ask-tools.ts`

4 个 AI 可自行调用的交互工具，工具内 `interrupt()` 抛 GraphInterrupt 暂停图（checkpoint 落盘），外部 `Command({resume})` 的值成为 `interrupt()` 返回值，工具继续执行返回结果字符串 → ToolNode 自动包成 ToolMessage：

| 工具 | interrupt payload type | resume payload 形状 | 返回 |
|------|------------------------|---------------------|------|
| `ask_input`        | `input`       | `{ value: string }`         | `用户回答：${value}` |
| `ask_choice`       | `select`      | `{ value: string }`         | `用户选择：${label}` |
| `ask_multi_choice` | `multiSelect` | `{ values: string[] }`      | `用户选择：a, b` |
| `ask_confirm`      | `modal`       | `{ action: string }`        | `用户选择：${action}` |

工具内 `interrupt()` 的 payload 形状与 `InterruptRequest` 各分支同构（**去掉 `interruptId`**——langgraph 自动生成 task interrupt id）。导出：

- `ASK_TOOLS`：4 个工具数组，供各图 `bindTools` / `ToolNode` 复用。
- `ASK_SYSTEM_PROMPT`：引导 AI 使用 ask_* 的 system prompt 片段。

ToolNode 原生支持 tool 内 interrupt：识别 `GraphInterrupt` 后向上抛，图暂停 + checkpoint。

### 2. hitl 演示图：`packages/graph/src/hitlGraph.ts`

串联 4 种 HITL 中断，演示协议全形态：

```typescript
async function collectHitl(state) {
  const inputResp  = interrupt<{ type: 'input',       ... }, { value: string }>({ type: 'input',  message: '请简要描述本次操作目的', placeholder: '例如：整理季度报表' })
  const selectResp = interrupt<{ type: 'select',      ... }, { value: string }>({ type: 'select', message: '请选择优先级', options: PRIORITY_OPTIONS })
  const multiResp  = interrupt<{ type: 'multiSelect', ... }, { values: string[] }>({ type: 'multiSelect', message: '请选择附加选项', options: EXTRA_OPTIONS })
  const decision   = interrupt<{ type: 'approval',    ... }, ApprovalDecision>({ type: 'approval', message: '请确认是否执行以下操作', details: summary })
  return { userPurpose: inputResp.value, priority: selectResp.value, extras: multiResp.values, approval: decision }
}
```

- `collect_hitl` → `execute` 两节点；`execute` 按 `approval.approved` 产出 `HitlWorkflowResult`（`{status:'approved',...}` 或 `{status:'rejected',reason}`）。
- 图本地类型 `HitlWorkflowResult` 定义在 `hitlGraph.ts` 内（**`packages/graph/src/hitl/types.ts` 不存在**）；`ApprovalDecision`/`SelectOption` 从 `@agent/protocol` 引入。

### 3. tushare 实战图：`packages/graph/src/tushareGraph.ts`

真实业务用例：`resolve_stock` 工具保留 `ask_human` 语义，两种中断分支：

```typescript
// 缺名/缺代码 → input 中断索取
if (!code && !nm) {
  const resp = interrupt<{ type: 'input', ... }, { value: string }>({
    type: 'input', message: '请输入股票名称或代码:', placeholder: '平安银行 / 000001.SZ',
  })
  // 解析 resp.value：含 '.' 视为 ts_code，否则视为 name
}
// 多匹配 → select 中断让用户选
const resp = interrupt<{ type: 'select', ... }, { value: string }>({
  type: 'select', message: '匹配到多只股票，请选择:',
  options: stocks.map(s => ({ label: `${s.name} (${s.ts_code})`, value: s.ts_code, ... })),
})
```

ReAct 结构：`agent ↔ tools`，`shouldContinue` 看 `AIMessage.tool_calls`。`tools` 包含 MCP 工具 + `resolve_stock` + `ASK_TOOLS`。system prompt = `TUSHARE_SYSTEM_PROMPT + ASK_SYSTEM_PROMPT`。

### 编译要求（所有图）

- **必须** compile 时带 `checkpointer`（见 `apps/server/src/db/checkpointer.ts`，`getCheckpointer()`）
- **必须** compile 时带 `transformers: [aguiTransformerFactory]`
- `interrupt()` 返回值即 resume 时用户传入的 payload（按 type 对应 `InterruptPayloadByKind`）

---

## 中断如何被捕获

两条路径汇聚到同一套 AG-UI 收尾事件：

### 1. Transformer 内（`finalize`）

`packages/graph/src/stream/aguiTransformer.ts`：`process` 处理 `method === 'tasks'` 时，从 `event.params.data.interrupts[]` 收集 `InterruptPayload`（以 `interruptId` 去重）到 `#interrupts` Map。

run 结束时 `finalize()`：若 `#interrupts` 非空且 `aguiRunContext.current` 已设置，调用 `buildInterruptFinalizeEvents` 发出收尾事件。

### 2. Server 兜底（`streamGraphAguiEvents`）

`apps/server/src/agent/streamGraphAguiEvents.ts`：若 `aguiEvents` 流结束时尚无 `RUN_FINISHED`，且 `stream.interrupted === true && stream.interrupts.length > 0`，用 `stream.output` 作 snapshot 调 `buildInterruptFinalizeEvents` 补发。否则补发 `RUN_FINISHED { outcome: { type: 'success' } }`。

---

## 中断 → AG-UI 投影

`packages/graph/src/stream/mapInterruptToAgUi.ts`

`buildInterruptFinalizeEvents` 按序发出：

| 顺序 | AG-UI 事件 | 说明 |
|------|------------|------|
| 1 | `STATE_SNAPSHOT` | 可选，来自 `snapshot` 选项 |
| 2 | `CUSTOM name: 'on_interrupt'` | 每条 interrupt 一条；`value` 为 interrupt payload（**不含 interruptId**，与 live `narrowInterruptRequest` 对齐） |
| 3 | `RUN_FINISHED` | `outcome: { type: 'interrupt', interrupts: [...] }` |

单条 interrupt 映射（`mapInterruptPayloadToAgUi`）：

- `reason` 解析优先级：`payload.reason`（字符串）→ `payload.type === 'approval'` → `'confirmation'`（常量 `INTERRUPT_REASON_CONFIRMATION`）→ `payload.type`（其他 type 字符串）→ `'input_required'`
- `message` / `toolCallId` / `responseSchema` 从 payload 透传
- `metadata` 带完整 payload

---

## Server：统一 graphAgents

`apps/server/src/agent/graphAgents.ts` 中 `GRAPH_AGENT_DEFINITIONS` 集中定义所有图（hitl/tushare/weather/...）的 `resolveStreamInput`。**不再有独立 `hitlAgent.ts`**。

hitl 与 tushare 两条 HITL 图共用同一 resume 模式：

```typescript
hitl: {
  resolveStreamInput: (input) => {
    const resume = resolveResumeFromRunAgentInput(input)
    if (resume != null)
      return new Command({ resume })
    const userText = extractLastUserMessage(input, { stateKeys: ['input'], defaultMessage: '向账户 0x123... 转账 100 ETH' })
    return { input: userText, messages: [new HumanMessage(userText)] }
  },
},
tushare: {
  resolveStreamInput: (input) => {
    const resume = resolveResumeFromRunAgentInput(input)
    if (resume != null)
      return new Command({ resume })
    return buildMessagesInput(extractLastUserMessage(input, { defaultMessage: '分析平安银行最近走势' }))
  },
},
```

- 首次 run：`resolveResumeFromRunAgentInput` 返回 `undefined` → 传图输入。
- Resume run：得到 resume 值 → 包 `new Command({ resume })` → 图从 checkpoint 续跑。
- 所有图经 `getAguiGraphApp(name)` 缓存编译（带 checkpointer + transformer），由 `streamGraphAguiEvents` 统一输出 AG-UI 事件流。

注册：`apps/server/src/agent/index.ts` → CopilotKit `copilotAgents`（按 `GraphsName` 全量注册）。

---

## Resume 解析

`packages/graph/src/stream/resolveResumeInput.ts` — `resolveResumeFromRunAgentInput(input)`

优先级：

1. **`RunAgentInput.resume[]`**（AG-UI 规范，推荐路径）
   - 单条 `status: 'resolved'` → 其 `payload`
   - 多条 resolved → `{ [interruptId]: payload }`（按 id 索引，供图内多 interrupt 路由）
   - 全部 `cancelled` → `{ approved: false, reason: '用户取消' }`（satisfies `ApprovalDecision`）
2. **`forwardedProps.command.resume`**（CopilotKit 旧路径兜底）
   - 解析为 `ApprovalDecision`（支持 JSON 字符串或对象；字符串解析失败时默认 `{ approved: true }`）
   - 无法解析时原样返回

Server 无需区分来源，统一得到 resume 值后包装 `Command({ resume })`。

> **注意**：CopilotKit `useInterrupt().resolve()` 仅写 `forwardedProps.command.resume`，无法满足 AG-UI onInitialize 校验。Client 侧 HITL resume 走显式 `runAgent({ resume: [...] })`（见下文）。

---

## pendingInterrupt 挂起态（刷新恢复）

页面刷新或重连后，live `useInterrupt` 事件已丢失，需从 checkpoint hydrate 挂起中断。

### Server 侧 hydrate

`apps/server/src/conversation/threadState.ts` — `extractPendingInterruptFromSnapshot(snapshot)`：

- 遍历 `snapshot.tasks[].interrupts[]`
- 取 `interrupt.value`（须为 object 且带字符串 `type`）+ `interrupt.id`（即 interruptId）
- `PendingInterruptSchema.safeParse({ interruptId, ...value })` 通过则返回，否则继续

`apps/server/src/conversation/threadHydrate.ts` — `hydrateThreadBundle(graphsName, threadId)` 返回：

```typescript
{ messages: AgUiMessage[], threadState: { pendingInterrupt: PendingInterrupt | null } }
```

### REST 暴露

`GET /conversations/messages?id=<threadId>`（`apps/server/src/routes/conversations.ts` + `handlers/conversations.ts`）返回：

```json
{ "messages": [...], "threadState": { "pendingInterrupt": { "interruptId": "...", "type": "select", ... } | null } }
```

### CopilotKit connect 时的补发

`apps/server/src/copilot/checkpointConnectRunner.ts` — `CheckpointConnectRunner extends InMemoryAgentRunner`：内存无 replay 时，从 checkpoint 构造 `RUN_STARTED → MESSAGES_SNAPSHOT → (pendingInterrupt ? 中断事件 : RUN_FINISHED success)` 序列。挂起中断经 `buildPendingInterruptConnectEvents`（`conversation/pendingInterruptAgUi.ts`）补发 `CUSTOM on_interrupt` + `RUN_FINISHED interrupt`，形状与 live run 一致。

---

## Client

### 中断 UI 卡片分发：`apps/client/src/components/hitl/InterruptCards.tsx`

`InterruptCard({ request, onRespond })` 按 `request.type` switch 分发：

| type | 组件 | onRespond payload |
|------|------|-------------------|
| `input`       | `InputCard`   | `{ value: string }` |
| `select`      | `SelectCard`（单选） | `{ value: string }` |
| `multiSelect` | `SelectCard`（多选，`multiple`） | `{ values: string[] }` |
| `modal`       | `ModalCard`   | `{ action: string }` |
| `approval`    | `ApprovalCard`（复用） | `{ approved: true }` / `{ approved: false, reason: '用户拒绝' }` |
| `unlock`      | `UnlockCard`  | `{}` |

`SelectCard` 单选点击即提交；多选需勾选后点「确认选择」。payload 形状与协议 `InterruptPayloadByKind` 一一对应。

### 注入聊天流：`apps/client/src/components/hitl/HitlInterruptUi.tsx`

同时处理两路中断：

- **live 进行中 run**：`useInterrupt({ agentId: 'hitl', renderInChat: false, enabled: event => event.name === 'on_interrupt', render: ... })`。`event.value` 经 `narrowInterruptRequest` 收窄为 `InterruptRequest`（interruptId 缺省填占位）。interruptId 取自 `agent.pendingInterrupts[0]?.id`。
- **刷新后挂起态**：从 `useConversations().threadState.pendingInterrupt` 取，经 `narrowPendingInterrupt` 收窄。

两路渲染的 `InterruptCard` 都通过 `useHitlResume` 提交。

### Resume：`apps/client/src/components/hitl/useHitlResume.ts`

```typescript
agent.runAgent({
  resume: [{ interruptId: id, status: 'resolved', payload }],
})
```

- **必须带 `interruptId`**（取 `agent.pendingInterrupts[0]?.id` 或 `pendingRequest.interruptId`）。
- 走 AG-UI 规范的 `resume[]` 路径，**不用** CopilotKit `useInterrupt().resolve()`。
- resume 后调 `reloadActiveThread` 刷新会话。

### 挂起判定：`useHitlHasPendingInterrupt.ts`

`threadState.pendingInterrupt != null || agent.pendingInterrupts.length > 0` 任一为真即有挂起中断待响应。

### 契约对齐：`apps/client/src/lib/hitlContracts.ts`

- `narrowInterruptRequest(value)`：live 路径（无 interruptId）的 zod 镜像 `interruptValueSchema`（6 分支 discriminatedUnion）收窄，interruptId 填占位 `''`。
- `narrowPendingInterrupt(value)`：checkpoint 路径用 `PendingInterruptSchema` 收窄（已带 interruptId）。
- 类型 re-export 自 `@agent/protocol`。

---

## CLI 侧映射：`packages/cli/src/core/interrupt-protocol.ts`

CLI 的 `InteractionRequest/Response` 与中性协议 `InterruptRequest/Response` 形状同构，差异仅在：CLI 请求不带 `interruptId`（id 在 hook 挂起时生成）。映射函数：

- `interactionRequestToInterrupt(request, interruptId)`：CLI 请求 → 中性请求（补 interruptId）
- `interruptToInteractionRequest(interrupt)`：中性请求 → CLI 请求（剥离 interruptId）
- `interactionResponseToInterrupt` / `interruptToInteractionResponse`：响应互转（CLI 侧 type 为宽 string，此处收窄为字面量联合）

本期仅做过程对齐，不做持久化（CLI 无持久化；跨进程恢复由 langgraph checkpoint 承担）。

---

## 契约对齐总表

| 位置 | 类型 / 校验 |
|------|-------------|
| 中性协议 | `InterruptRequest`（6 type）、`InterruptResponse`、`InterruptPayloadByKind`、`ApprovalDecision`、`PendingInterruptSchema`、`ThreadState` |
| Graph ask_* | `interrupt()` payload 与 `InterruptRequest` 各分支同构（去 interruptId） |
| Graph hitl/tushare | 同上，复用 `ASK_TOOLS` + `ASK_SYSTEM_PROMPT` |
| AG-UI interrupt | `reason: 'confirmation'`（approval）或其他 type 字符串；`CUSTOM name: 'on_interrupt'` |
| Server REST | `GET /conversations/messages` 返回 `threadState.pendingInterrupt` |
| Server connect | `CheckpointConnectRunner` 补发挂起中断事件 |
| Client zod | `interruptValueSchema`（live）/ `PendingInterruptSchema`（checkpoint） |
| Client UI | `InterruptCard` 按 `request.type` 分发 6 种卡片 |
| CLI | `interrupt-protocol.ts` 与 `InterruptRequest/Response` 互转 |

---

## 端到端验证

### DevOps CLI（推荐）

```bash
pnpm devops e2e auth         # 写入 E2E 账号（agent-e2e@cursor.local）
pnpm devops e2e hitl         # hitlGraph vitest（不需 server）
pnpm devops e2e hitl-agent   # CopilotKit SSE 全链路（需 pnpm dev）
```

`hitl-agent` 脚本（`.cursor/skills/devops/scripts/hitl-agent-e2e.ts`）自动完成：

1. 登录 → 建 `hitl` 会话
2. 首轮 run（用户消息）
3. 按 `GET /conversations/messages` 的 `pendingInterrupt.type` 依次 resume：`input → select → multiSelect → approval`
4. 断言最终助手回复含「已批准执行」

与 `packages/graph/src/hitlGraph.test.ts` 使用相同 resume payload。

### 单元测试

```bash
# ask_* 工具内 interrupt round-trip
pnpm exec vitest run packages/graph/src/hitl/ask-tools.test.ts
# 中断映射
pnpm exec vitest run packages/graph/src/stream/mapInterruptToAgUi.test.ts
# checkpoint hydrate pendingInterrupt
pnpm exec vitest run apps/server/src/conversation/threadState.test.ts
# CLI 映射 round-trip
pnpm exec vitest run packages/cli/src/core/interrupt-protocol.test.ts
# tushare 多匹配 interrupt→resume round-trip
pnpm exec vitest run packages/graph/src/tushareGraph.test.ts
```

`ask-tools.test.ts` 流程：手动构造含 `ask_input` tool_call 的 AIMessage → ToolNode 执行 → interrupt 暂停 → 断言 `snapshot.tasks[0].interrupts[0].value` 为 protocol input 形状 → `Command({ resume: { value: '上海' } })` → 工具返回 `用户回答：上海` → ToolMessage。

### 本地页面

1. `pnpm dev`
2. 打开 hitl 或 tushare 页面
3. 发送消息 → 聊天流中出现中断卡 → 响应 → 收到收尾文案
4. 刷新页面 → 中断卡从 `threadState.pendingInterrupt` 恢复，可继续响应

### 调试说明

AG-UI 流统一经 `/copilotkit/*`（CopilotRuntime）输出；connect 时由 `CheckpointConnectRunner` 补发 checkpoint 历史 + 挂起中断。Resume 字段见 `resolveResumeFromRunAgentInput`。

---

## 设计要点

| 要点 | 实现 |
|------|------|
| 中断后释放连接 | `RUN_FINISHED` 发出后 HTTP/SSE 结束；状态在 checkpointer |
| 并发隔离 | CopilotRuntime 每次 `agent.clone().run(body)` |
| 协议中性 | `@agent/protocol` 统一 6 type；langgraph/CLI 各做薄映射 |
| 扩展新 HITL 工作流 | 新图 + `GRAPH_AGENT_DEFINITIONS` 条目；复用 `ASK_TOOLS`；不改 Transformer 核心 |
| 双路径中断收尾 | `AguiTransformer.finalize()` + `streamGraphAguiEvents` 读 `stream.interrupted` |
| 刷新不丢中断 | checkpoint → `extractPendingInterruptFromSnapshot` → REST `threadState` + `CheckpointConnectRunner` 补发 |
| resume 路由靠 id | `resume[].interruptId` 必填；多中断按 id 索引 |

---

## 代码索引

| 模块 | 路径 |
|------|------|
| 中性协议 | `packages/protocol/src/index.ts` |
| ask_* 工具 | `packages/graph/src/hitl/ask-tools.ts` |
| ask_* 测试 | `packages/graph/src/hitl/ask-tools.test.ts` |
| hitl 演示图 | `packages/graph/src/hitlGraph.ts` |
| tushare 图（ask_human 实战） | `packages/graph/src/tushareGraph.ts` |
| 中断映射 | `packages/graph/src/stream/mapInterruptToAgUi.ts` |
| Transformer | `packages/graph/src/stream/aguiTransformer.ts` |
| Resume | `packages/graph/src/stream/resolveResumeInput.ts` |
| Server graphAgents | `apps/server/src/agent/graphAgents.ts` |
| Server 编排 | `apps/server/src/agent/streamGraphAguiEvents.ts` |
| pendingInterrupt hydrate | `apps/server/src/conversation/threadState.ts` / `threadHydrate.ts` |
| connect 补发 | `apps/server/src/copilot/checkpointConnectRunner.ts` / `conversation/pendingInterruptAgUi.ts` |
| REST conversations | `apps/server/src/handlers/conversations.ts` / `routes/conversations.ts` |
| Client 中断卡片 | `apps/client/src/components/hitl/InterruptCards.tsx` |
| Client 中断注入 | `apps/client/src/components/hitl/HitlInterruptUi.tsx` |
| Client resume hook | `apps/client/src/components/hitl/useHitlResume.ts` |
| Client 挂起判定 | `apps/client/src/components/hitl/useHitlHasPendingInterrupt.ts` |
| Client 契约 | `apps/client/src/lib/hitlContracts.ts` |
| CLI 映射 | `packages/cli/src/core/interrupt-protocol.ts` |
