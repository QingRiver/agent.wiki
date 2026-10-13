# HITL

LangGraph `interrupt(value)` 把图挂在 Postgres checkpoint 上。`value` 是卡片载荷，不含 id。id 由 LangGraph 写在中断对象上。

聊天窗口用 assistant-ui 消费 `POST /graphs/:name/stream`。挂起时 `updates` 里带 `__interrupt__: [{ id, value }]`。刷新后 `GET /graphs/:name/state` 从 checkpoint `tasks[].interrupts` 读出同一形状。

卡片在 `DevInterruptUi`：`narrowLangGraphInterrupt` 把 `{ id, value }` 收成 `@agent/proto` 的 `InterruptRequest`，`InterruptCard` 只负责展示。用户提交后，客户端把卡片 payload 作为 `command.resume` 再打进同一条 stream，服务端用 `Command({ resume })` 续跑。

| 环节 | 位置 |
|------|------|
| 图内 `interrupt()` | `packages/graph`（`dev`、`ask_*`、`tushare`、`ha`） |
| 流与 checkpoint 投影 | `apps/server/gateway/src/agent/langgraphWire.ts` |
| SSE / state | `POST /graphs/:name/stream`、`GET /graphs/:name/state` |
| 卡片 | `apps/client/web/src/components/assistant/DevInterruptUi.tsx`、`packages/ui` `InterruptCard` |
