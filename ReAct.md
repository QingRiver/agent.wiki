# ReAct

## ToolCall

> 传参参考[Deepseek的API文档](https://api-docs.deepseek.com/zh-cn/guides/tool_calls)

LLM（大语言模型）的 **Tool Call（工具调用/函数调用）** 并不是模型真的去执行了本地代码，而是通过一种“模型决策 $\rightarrow$ 外部执行 $\rightarrow$ 模型总结”的闭环机制来实现的。

我们可以把 LLM 想象成一个“智能大脑”**，而工具（Tool）则是它的**“机械臂”。大脑自己不能查天气、算高数，但它会写指令来指挥机械臂去干活。

整个生效过程可以分为以下 **4 个核心步骤**：

### 1. 注册工具（给模型看说明书）

在发起对话时，开发者需要先定义好可用的工具，并作为参数和用户的 Prompt 一起发送给 LLM。
这些定义通常是 JSON 格式的，包含：

- **工具名称（Name）**
- **工具功能描述（Description）**
- 参数列表（Parameters）及其类型和含义

> **💡 核心逻辑：** 这里的“描述”至关重要，LLM 是通过阅读这些文字描述来理解“这个工具是干嘛用的”以及“什么时候该用它”。

### 2. 模型决策（生成调用指令）

当用户提出请求时（例如：“帮我查一下明天北京的天气”），LLM 发现自己的训练数据里没有实时信息，但工具列表里有一个 `get_weather` 的函数。

此时，LLM **不会直接输出最终回答**，而是输出一个**结构化的文本（通常是 JSON）**，表示它想调用这个工具。

- **输入：** “帮我查一下明天北京的天气” + 工具列表
- **LLM 输出：** 

```json
  {
  "name": "get_weather",
  "arguments": {
  "location": "Beijing",
  "date": "tomorrow"
  }
  }

```


这时候，LLM 的输出流会触发一个状态切换告诉代码程序：“我话写完了，该你干活了”。

### 3. 代码执行（外部系统代劳）

**这一步完全是在 LLM 外部（你的代码服务器上）运行的。** 你的后端程序收到 LLM 返回的 JSON 数据后：

1. 解析出函数名 `get_weather` 和参数。
2. 在本地或者通过 API 真正去执行这个函数（比如请求天气预报网站的 API）。
3. 得到真实的返回结果（例如：`{"weather": "晴转多云", "temperature": "22°C"}`）。

### 4. 结果回传与最终总结

拿到工具执行的结果后，程序需要把这个结果**喂回给 LLM**。此时发送给 LLM 的对话历史会变成这样：

1. **User:** 帮我查一下明天北京的天气。
2. **Assistant (LLM):** _【发出工具调用请求：get_weather(location="Beijing")】_
3. **Tool:** `{"weather": "晴转多云", "temperature": "22°C"}` _(新加的角色和内容)_

LLM 看到这段完整的上下文后，明白工具已经执行完毕，于是结合工具返回的真实数据，组织语言输出最终人类能看懂的回答：

> **Assistant (LLM):** “明天的北京天气是晴转多云，气温大约在 22°C 左右，体感舒适，适合出行哦！”

### 总结

1. 大模型通过工具列表的名称和描述来决定是否调用工具
2. 大模型本身并不执行工具,而是交还控制权进行等待

## ReAct

**ReAct 架构**（Reasoning and Acting，推理与行动）是 LLM Agent（智能体）领域最具里程碑意义的架构之一。

简单来说，ReAct 的核心思想是：**让大语言模型在执行任务时，一边“思考”（Reasoning），一边“行动”（Acting）。**

### 1. 为什么需要 ReAct？（痛点）

在 ReAct 出现之前，大模型的应用主要有两种流派，但它们都有致命的短板：

- **纯推理派（Reasoning-only）**：例如“思维链（CoT, Chain of Thought）”。模型会在脑子里一步步推导，但它**无法获取外部实时信息**（比如查不到今天的温度或最新的股市），只能闭门造车，导致“一本正经地胡说八道”（幻觉）。
- **纯行动派（Acting-only）**：例如早期的文本动作生成。模型直接去调用 API 或搜索，但它**缺乏深思熟虑的逻辑指导**。一旦任务稍微复杂，它就会像无头苍蝇一样盲目乱撞，无法有效组合多个工具。

> **ReAct 的解决方案**：将两者结合。
> “思考”用来决定**下一步该做什么**以及**怎么分析拿到的数据**；“行动”用来**从外部世界获取真实数据**。两者交替进行，形成闭环。

### 2. ReAct 的核心运行机制：Thought-Action-Observation

ReAct 的工作流程是一个不断循环的动态过程，通常被称为 **Thought $\rightarrow$ Action $\rightarrow$ Observation** 循环：

1. **Thought（思考）**：模型分析当前用户提出的目标和当下的处境，思考：“为了解决这个问题，我下一步需要做什么？需要调用什么工具？”
2. **Action（行动）**：模型输出一个具体的指令，去调用外部工具（如搜索引擎、计算器、数据库等）。
3. **Observation（观察）**：外部工具执行完毕后，将结果（如搜索到的网页内容、计算结果）返回给模型。
4. **Next Thought（下一步思考）**：模型结合最新的“观察”结果，再次思考：“我已经拿到了这些数据，问题解决了吗？如果没有，下一步我该怎么做？”

这个循环会一直持续，直到模型认为“我已经找到了最终答案”，然后输出 **Final Answer** 结束。

### 3. ReAct 架构的优势

- **极高的可解释性**：ReAct 打印出的日志就像是人类的“思维白盒”。你可以清清楚楚地看到 AI 是怎么一步步思考的，在哪个环节调用了什么工具，又因为什么产生了偏差，非常便于调试。
- **动态纠错能力**：如果在“Observation（观察）”阶段发现工具报错或者查不到有用信息，模型会在下一个“Thought（思考）”中自动调整策略（例如更换搜索关键词）。
- **极大地拓宽了 LLM 的边界**：通过 Action 这一步，大模型不再只是一个“聊天软件”，而是变成了能操控外部世界（发邮件、控制智能家居、查询数据库）的**大脑控制器**。

### 4. 在 LangGraph 等框架中的落地

在现代 Agent 框架（如 LangGraph 或 LangChain）中，ReAct 是最基础的模板。

如果你用过 LangGraph，你会发现它的经典结构就是一个包含两个节点的环：

1. **Agent 节点**（负责 Thought，决定接下来调用哪个 Tool）。
2. **Tools 节点**（负责 Action 并返回 Observation）。
3. 通过 `add_conditional_edges`（条件边）在两者之间循环，直到 Agent 决定走向 `END`。

## 最简实现

本仓库用 LangGraph 实现了一个最小 ReAct 环：**Agent 推理 → 按需调工具 → 再回 Agent**，直到模型不再发起 tool call。对应代码为 `packages/graph/src/weatherGraph.ts`，运行时经 CopilotKit `weather` agent（`graphAgents.ts` 中 `resolveStreamInput` 从 `RunAgentInput` 注入首条 `HumanMessage`）。

![toolCallGraph](./images/toolCallGraph.png)

上图与代码中的节点、边一一对应：

| 图节点      | 代码                               | ReAct 角色                                                     |
| ----------- | ---------------------------------- | -------------------------------------------------------------- |
| `__start__` | `addEdge('__start__', 'agent')`    | 用户问题进入图                                                 |
| `agent`     | `chatbot` + `llm.bindTools(tools)` | **Thought**：读历史消息，决定是否调用工具                      |
| `tools`     | `new ToolNode(tools)`              | **Action**：执行 tool call；返回值写入消息流即 **Observation** |
| `__end__`   | `shouldContinue` 返回 `'__end__'`  | 模型给出最终自然语言答复，结束                                 |

### 1. 状态：只用 `messages` 一条通道

```typescript
const WeatherState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (x, y) => x.concat(y),
    default: () => [],
  }),
})
```

LangGraph 不单独存「思考 / 观察」字段，而是把 **HumanMessage、AIMessage（含 `tool_calls`）、ToolMessage** 都追加进 `messages`。Agent 每次 `invoke(state.messages)` 时看到的上下文，就是上文「Tool Call 四步」里那套对话历史的结构化版本。

### 2. 注册工具

```typescript
const getWeatherTool = tool(
  async ({ location }) => { /* 调用 Open-Meteo */ },
  {
    name: 'get_weather',
    description: '根据城市名称查询当前真实天气…',
    schema: z.object({ location: z.string().describe('城市名称…') }),
  },
)
const llmWithTools = llm.bindTools([getWeatherTool])
```

`bindTools` 把工具名、描述、参数 schema 交给模型；模型通过 **description** 判断何时调用 `get_weather`。真实请求在 `packages/tools/src/openMeteo.ts` 中完成（地理编码 + 实况），与 LLM 无关。

### 3. Agent 节点（Thought + 可能的 Action 指令）

```typescript
async function chatbot(state: typeof WeatherState.State) {
  const response = await llmWithTools.invoke(state.messages)
  return { messages: [response] }
}
```

- 若用户问的是闲聊、或模型认为不需要查天气：返回普通 `AIMessage`，无 `tool_calls` → 走向结束。
- 若需要查天气：返回带 `tool_calls` 的 `AIMessage`（例如 `get_weather({ location: '北京' })`）→ 交给 `tools` 节点执行。

### 4. 条件边：是否进入 Tools

```typescript
function shouldContinue(state: typeof WeatherState.State): 'tools' | '__end__' {
  const lastMessage = state.messages.at(-1)
  if (lastMessage && AIMessage.isInstance(lastMessage) && lastMessage.tool_calls?.length)
    return 'tools'
  return '__end__'
}
```

这是 ReAct 循环的「刹车」：**有 tool call 就去 `tools`，否则 `__end__`**。多轮工具时，每轮都是 `agent → tools → agent → …`，直到某次 Agent 不再发起调用。

### 5. Tools 节点（Action → Observation）

```typescript
.addNode('tools', new ToolNode(tools))
.addEdge('tools', 'agent')
```

`ToolNode` 解析上一条 `AIMessage.tool_calls`，执行 `get_weather`，把结果写成 **ToolMessage** 追加进 `messages`，然后 **固定回到 `agent`**。Agent 下一轮读取工具结果，组织面向用户的最终回答（对应上文「步骤 4：结果回传与总结」）。

### 6. 一次完整请求的消息流（示例）

用户在客户端选择 `weather` graph 并发送「北京今天天气怎么样」时，服务端 `buildMessagesInput` 注入首条 `HumanMessage`，图经 `streamEvents(v3)` + `AguiTransformer` 输出 AG-UI 事件：

| 顺序 | 节点    | `messages` 中新增内容                                                             | 含义                 |
| ---- | ------- | --------------------------------------------------------------------------------- | -------------------- |
| 1    | `agent` | `HumanMessage`（用户问题）                                                        | 输入                 |
| 2    | `agent` | `AIMessage` + `tool_calls: [{ name: 'get_weather', args: { location: '北京' } }]` | Thought：决定查天气  |
| 3    | `tools` | `ToolMessage`（Open-Meteo 返回的实况文本）                                        | Action + Observation |
| 4    | `agent` | `AIMessage`（自然语言总结，无 `tool_calls`）                                      | Final Answer         |
| 5    | —       | `shouldContinue` → `__end__`                                                      | 结束                 |

若工具执行失败，`getWeatherTool` 的 `catch` 会把错误信息作为 **Observation** 字符串返回，Agent 仍可在下一轮向用户说明失败原因，而不是直接抛垮整图。

### 7. 与纯 Tool Call 文档的对应关系

| 上文「Tool Call」步骤 | 在本图中的体现                            |
| --------------------- | ----------------------------------------- |
| 1. 注册工具           | `tool()` + `llm.bindTools`                |
| 2. 模型决策           | `agent` 节点输出的 `AIMessage.tool_calls` |
| 3. 代码执行           | `ToolNode` → `fetchWeatherByCity`         |
| 4. 结果回传与总结     | `ToolMessage` 回写后，再次进入 `agent`    |

ReAct 在此基础上多了 **条件环**：Observation 之后不结束，而是回到 Agent 做下一轮 Thought，直到满足结束条件。


## CLI Loop 实现

CLI 端的 ReAct 循环在 `packages/cli/src/core/agent-loop.ts`，用 **Effect** 编排，不依赖 LangGraph。语义与上文 weather 图一致：**`chat` = Agent 节点，`handleToolCall` = Tools 节点，`while` 条件 = `shouldContinue`**。终端渲染、流式 Markdown、HITL 焦点劫持见 [CLI-交互实现.md](./CLI-交互实现.md)。

### 与 LangGraph 的对应关系

| LangGraph（上文） | CLI `agent-loop.ts` | 说明 |
| ----------------- | ------------------- | ---- |
| `messages` 状态通道 | `llmMessages`（`ChatCompletionMessageParam[]`） | LLM 真相，由 `agentLoop` 直接 `push` |
| `chatbot` 节点 | `yield* chat(llmMessages, schemas)` | 流式调用 Driver，delta 灌入 UI buffer |
| `shouldContinue` | `toolCalls.length === 0` → `return` | 无 tool call 则结束本轮用户输入 |
| `ToolNode` | `handleToolCall` | 解析参数 → 可选 HITL → `execute` |
| `ToolMessage` | `{ role: 'tool', tool_call_id, content }` | 写回 `llmMessages`，下一轮 `chat` 可见 |
| UI / AG-UI 事件 | `pushUser` / `pushAssistant` / `pushToolResult` | 终端历史投影，与 LLM 历史分离 |

```mermaid
flowchart LR
  subgraph loop [agentLoop while true]
    chat["chat() — Agent"]
    check{"tool_calls?"}
    tools["handleToolCall() — Tools"]
    endNode["return"]
  end

  chat --> check
  check -->|否| endNode
  check -->|是| tools
  tools --> chat
```

### 1. 双轨消息：LLM 真相 vs UI 投影

`useConversation` 维护两条并行历史：

| 轨道 | 存储 | 内容 | 消费者 |
| ---- | ---- | ---- | ------ |
| **LLM 真相** | `llmMessagesRef` | `system` + `user` + `assistant`（含 `tool_calls`）+ `tool` | `OpenAIDriver.chat()` |
| **UI 投影** | React `messages` | `user` / `assistant`（Markdown）/ `toolResult`（仅工具名） | Ink `<Static>` 历史区 |

`agentLoop` 每次写入时同步两侧：例如 `llmMessages.push({ role: 'user', ... })` 与 `yield* pushUser(text)` 成对出现。工具执行的完整 result 字符串只进 LLM 轨道；终端只显示 `🔧 get_weather` 一行。

### 2. `agentLoop`：一轮用户输入的完整 ReAct

```typescript
export function agentLoop(userText: string, tools: ToolDef[], llmMessages: ChatCompletionMessageParam[]) {
  return Effect.gen(function* () {
    llmMessages.push({ role: 'user', content: userText })
    yield* pushUser(userText)

    const schemas = tools.map(t => t.schema)
    while (true) {
      const result = yield* chat(llmMessages, schemas.length > 0 ? schemas : undefined)
      llmMessages.push(result)
      const content = contentOf(result)
      if (content)
        yield* pushAssistant(content)

      const toolCalls = toolCallsOf(result)
      if (toolCalls.length === 0)
        return

      for (const tc of toolCalls)
        yield* handleToolCall(tc, tools, llmMessages)
    }
  })
}
```

**逐步语义：**

1. **入队用户消息** — 追加到 `llmMessages` 并 `pushUser` 到终端历史。
2. **`chat()`** — 带当前全量 `llmMessages` 和工具 schema 调 LLM；流式 delta 经 `UI.streaming.append` 实时渲染（`agent-effect.ts`）；结束后 `commit()` 清空 buffer，返回完整 `assistant` 消息。
3. **助手文本投影** — `contentOf(result)` 抽出文本/refusal（兼容 `content` 为 string 或 part 数组）；非空则 `pushAssistant`，冻结进 `<Static>`。
4. **刹车** — `toolCallsOf` 无调用则 `return`，本轮结束；否则进入工具链。
5. **工具链** — 对每个 `tool_call` 顺序执行 `handleToolCall`（OpenAI 常一次只发一个，但 API 允许多个）；全部完成后 `while` 顶部再次 `chat`，形成 **agent → tools → agent → …**。

`agentLoop` 的 Effect requirement 为 `Driver | UI`（由 `chat`、`push*`、`setSpinner`、`tool.confirm` 汇出），在 `useConversation` 里通过 `Layer.succeed` 注入具体实现后 `Effect.runPromise` 执行。

### 3. `chat()`：Agent 节点 + 流式副作用

```typescript
export function chat(messages, tools?) {
  return Effect.gen(function* () {
    const driver = yield* Driver
    const ui = yield* UI
    ui.streaming.reset()
    const result = yield* Effect.promise(() =>
      driver.chat(messages, tools, (event) => {
        if (event.type === 'text_delta')
          ui.streaming.append(event.content)
      }),
    )
    ui.streaming.commit()
    return result
  })
}
```

与 LangGraph `chatbot` 的差异：CLI 在模型吐字过程中就把 delta 推到终端（Observation 之前的 **Thought 流** 对用户可见）；冻结历史以 Driver 返回的 `result.content` 为准，而非 buffer 快照。

### 4. `handleToolCall`：Tools 节点 + HITL

```typescript
function handleToolCall(tc, tools, llmMessages) {
  return Effect.gen(function* () {
    const name = tc.function.name
    const tool = tools.find(t => t.schema.function.name === name)

    if (!tool) { /* pushToolResult + tool 消息「未定义」 */ return }

    let args = JSON.parse(tc.function.arguments) // 失败则 {}

    if (tool.confirm) {
      const confirmed = yield* tool.confirm(args)
      if (confirmed === null) {
        // 用户拒绝 → Observation 为「用户拒绝执行」，不 execute
        return
      }
      args = confirmed
    }

    yield* setSpinner(`正在执行 ${name}...`)
    result = yield* Effect.promise(() => tool.execute(args)) // catch → 错误字符串
    yield* setSpinner(null)

    yield* pushToolResult(name, result)
    llmMessages.push({ role: 'tool', tool_call_id: tc.id, content: result })
  })
}
```

| 阶段 | 行为 | ReAct 角色 |
| ---- | ---- | ---------- |
| 查找工具 | `tools.find` by `function.name` | 路由 Action |
| 未注册 | 写 tool 消息「工具 xxx 未定义」 | 失败 Observation，仍回 Agent |
| `confirm`（可选） | `yield* tool.confirm(args)`，可多次 `interact` | **人在回路**，挂起 Effect 等用户 |
| `confirm → null` | 跳过 `execute`，Observation =「用户拒绝执行」 | 用户否决 Action |
| `execute` | 纯 `Promise`，`setSpinner` 提示 | **Action** 本体 |
| 成功/失败 | result 字符串写入 `tool` 消息 | **Observation** |

`confirm` 是 `Effect.Effect<Record<string, unknown> | null, never, UI>`，内部通过 `yield* interact({ type: 'modal' | 'select' | ... })` 转出控制权；`UI.interact` 在 React 层用 `Effect.async` 挂起，用户点选后 `respond()` 恢复。与 LangGraph `interrupt()` 不同：CLI 的挂起发生在 **工具执行前**，且由 `ToolDef` 自行编排多步交互，无需 checkpointer。

### 5. `ToolDef`：工具契约

```typescript
export interface ToolDef {
  schema: ChatCompletionTool           // 注册给 LLM 的 function 定义
  execute: (args) => Promise<string>   // 纯异步，不转出控制权
  confirm?: (args) => Effect<Record<string, unknown> | null, never, UI>  // 可选 HITL
}
```

- **`schema`** — 对应上文「步骤 1：注册工具」；`agentLoop` 启动时 `tools.map(t => t.schema)` 传给 `chat()`。
- **`execute`** — 对应 `ToolNode` 内的真实请求；返回字符串即 Observation 正文。
- **`confirm`** — CLI 扩展点，LangGraph 侧用 `interrupt()` 实现类似能力（见 [LangGraph-AGUI-人在回路.md](./LangGraph-AGUI-人在回路.md)）。

### 6. 示例：`get_weather` 多步 HITL

`packages/cli/src/agent/weather.ts` 中 `confirm` 串联三步 `interact`：

1. **`input`** — LLM 未给 `city` 时补全城市名  
2. **`multiSelect`** — 选择附加展示项（天气代码 / 英文名 / 查询时间）  
3. **`modal`** — 「确认 / 取消」；选取消 → `return null` → `handleToolCall` 写「用户拒绝执行」

`execute` 调用 `@agent/tools` 的 `openMeteo`，与 LangGraph weather 图共用同一套 Open-Meteo 封装。

### 7. 调度入口：`useConversation`

用户回车 → `send(text)` →（若未在流式中）`runChat(text)`：

```typescript
await Effect.runPromise(
  agentLoop(text, toolsRef.current, llmMessagesRef.current).pipe(Effect.provide(liveLayer)),
)
```

- **`liveLayer`** — `Layer.mergeAll(Driver, UI)`；`UI` 实现闭包持有 `setMessages`、`append`、`setInteraction` 等 React setter。  
- **队列** — 流式进行中再次回车，消息入 `pendingQueue`，当前 `agentLoop` 跑完后 `shift` 继续，不打断进行中的 ReAct 环。  
- **单轮边界** — 一次 `agentLoop` 对应用户一条输入；内部 `while` 可含多轮 chat↔tools。

### 8. 一次完整请求的消息流（CLI 示例）

用户发送「北京今天天气怎么样」，工具带 `confirm` 且用户全部确认：

| 顺序 | 代码路径 | `llmMessages` 新增 | UI 投影新增 |
| ---- | -------- | ------------------ | ----------- |
| 1 | `pushUser` | `user: 北京今天…` | `user` 绿色行 |
| 2 | `chat()` 流式 | `assistant` + `tool_calls: get_weather` | 流式 Markdown → `assistant` |
| 3 | `confirm` ×3 | — | Zone2 交互（input / multiSelect / modal） |
| 4 | `execute` | — | Spinner「正在执行 get_weather…」 |
| 5 | `pushToolResult` | `tool: Open-Meteo 实况文本` | `toolResult: 🔧 get_weather` |
| 6 | `chat()` 再次 | `assistant` 自然语言总结，无 `tool_calls` | 流式 → `assistant` |
| 7 | `toolCalls.length === 0` | — | `agentLoop` return，`runChat` 可处理下一条队列 |

若用户在 modal 选「取消」，顺序 4–5 变为：无 `execute`，`tool` 内容为「用户拒绝执行」，仍进入顺序 6，由模型向用户解释未查询。

### 9. 辅助函数

- **`toolCallsOf`** — `ts-pattern` 匹配 `role: 'assistant'`，取 `tool_calls ?? []`。  
- **`contentOf`** — 从 assistant 消息抽出可展示文本（string / part 数组 / `refusal`），供 `pushAssistant`；纯 tool call、无正文时返回空字符串，终端不推空 assistant 气泡。

### 10. 与纯 Tool Call 四步的对照（CLI 版）

| Tool Call 步骤 | CLI 实现 |
| -------------- | -------- |
| 1. 注册工具 | `ToolDef.schema` → `chat(..., schemas)` |
| 2. 模型决策 | `chat()` 返回的 `assistant` + `tool_calls` |
| 3. 代码执行 | `tool.execute(args)`（前有可选 `confirm`） |
| 4. 结果回传与总结 | `llmMessages` 追加 `tool` 消息 → `while` 顶部再次 `chat()` |

ReAct 的 **条件环** 即 `while (true)`：`handleToolCall` 写完 Observation 后不 `return`，而是回到 `chat()` 做下一轮 Thought，直到 `toolCallsOf` 为空。
