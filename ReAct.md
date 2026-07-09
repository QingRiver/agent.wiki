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
2. 大模型本身并不执行工具，而是交还控制权进行等待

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

---

## LangGraph 实现

本仓库在 `packages/graph/src/` 下用 LangGraph 实现了两个同构的 ReAct 图：**`weatherGraph.ts`**（天气查询，最简形态）与 **`tushareGraph.ts`**（A 股个股分析，引入 MCP 工具适配 + `interrupt()` 人在回路）。两者共享同一种 `agent ↔ tools` 环形结构，区别仅在工具来源与是否需要中断。

![toolCallGraph](./images/toolCallGraph.png)

上图与代码中的节点、边一一对应：

| 图节点      | 代码                                  | ReAct 角色                                                     |
| ----------- | ------------------------------------- | -------------------------------------------------------------- |
| `__start__` | `addEdge('__start__', 'agent')`       | 用户问题进入图                                                 |
| `agent`     | `chatbot`/`agent` + `llm.bindTools`   | **Thought**：读历史消息，决定是否调用工具                      |
| `tools`     | `new ToolNode(tools)`                 | **Action**：执行 tool call；返回值写入消息流即 **Observation** |
| `__end__`   | `shouldContinue` 返回 `'__end__'`     | 模型给出最终自然语言答复，结束                                 |

### 一、weatherGraph：最简 ReAct 环

对应 `packages/graph/src/weatherGraph.ts`。Agent 推理 → 按需调工具 → 再回 Agent，直到模型不再发起 tool call。

#### 1. 状态：只用 `messages` 一条通道

```typescript
const WeatherState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (x, y) => x.concat(y),
    default: () => [],
  }),
})
```

LangGraph 不单独存「思考 / 观察」字段，而是把 **HumanMessage、AIMessage（含 `tool_calls`）、ToolMessage** 都追加进 `messages`。Agent 每次 `invoke(state.messages)` 时看到的上下文，就是上文「Tool Call 四步」里那套对话历史的结构化版本。

#### 2. 注册工具

```typescript
const getWeatherTool = tool(
  async ({ location }) => {
    try {
      return await openMeteo.fetchWeatherByCity(location)
    }
    catch (err) {
      const message = err instanceof Error ? err.message : String(err)
      return `查询「${location}」天气失败：${message}`
    }
  },
  {
    name: 'get_weather',
    description: '根据城市名称查询当前真实天气（Open-Meteo 地理编码 + 预报）。',
    schema: z.object({ location: z.string().describe('城市名称，如：北京、上海、Tokyo') }),
  },
)
const tools = [getWeatherTool, ...ASK_TOOLS]
const llmWithTools = llm.bindTools(tools)
```

`bindTools` 把工具名、描述、参数 schema 交给模型；模型通过 **description** 判断何时调用 `get_weather`。真实请求在 `@agent/tools` 的 `openMeteo` 中完成（地理编码 + 实况），与 LLM 无关。

> **注意：** `tools` 不仅包含 `getWeatherTool`，还展开了一份 `ASK_TOOLS`（`./hitl/ask-tools` 导出的 `ask_input` / `ask_choice` / `ask_multi_choice` / `ask_confirm` 四个中断工具）。这样模型在缺城市名等情况下可主动调 `ask_*` 向用户索取信息，而不是臆测——与 CLI 侧 `interact-tools.ts` 同名同 schema、同语义，只是 graph 侧用 `interrupt()` 暂停图，CLI 侧用 `Effect.async` 挂起。

#### 3. Agent 节点（Thought + 可能的 Action 指令）

```typescript
async function chatbot(state: typeof WeatherState.State) {
  // 首轮注入 system prompt：引导 AI 缺信息时调 ask_* 而非臆测
  const messages = state.messages[0]?.type === 'system'
    ? state.messages
    : [new SystemMessage(ASK_SYSTEM_PROMPT), ...state.messages]
  const response = await llmWithTools.invoke(messages)
  return { messages: [response] }
}
```

- 首轮自动注入 `ASK_SYSTEM_PROMPT`（引导使用 `ask_*`）；若首条已是 system 消息则跳过（避免 resume 时重复注入）。
- 若用户问的是闲聊、或模型认为不需要查天气：返回普通 `AIMessage`，无 `tool_calls` → 走向结束。
- 若需要查天气：返回带 `tool_calls` 的 `AIMessage`（例如 `get_weather({ location: '北京' })`）→ 交给 `tools` 节点执行。

#### 4. 条件边：是否进入 Tools

```typescript
function shouldContinue(state: typeof WeatherState.State): 'tools' | '__end__' {
  const lastMessage = state.messages.at(-1)
  if (lastMessage && AIMessage.isInstance(lastMessage) && lastMessage.tool_calls?.length)
    return 'tools'
  return '__end__'
}
```

这是 ReAct 循环的「刹车」：**有 tool call 就去 `tools`，否则 `__end__`**。多轮工具时，每轮都是 `agent → tools → agent → …`，直到某次 Agent 不再发起调用。

#### 5. Tools 节点（Action → Observation）

```typescript
.addNode('tools', new ToolNode(tools))
.addEdge('tools', 'agent')
```

`ToolNode` 解析上一条 `AIMessage.tool_calls`，执行 `get_weather`（或 `ask_*`——后者会在工具内 `interrupt()` 暂停整图，等外部 `Command({resume})` 喂回用户输入后继续），把结果写成 **ToolMessage** 追加进 `messages`，然后 **固定回到 `agent`**。Agent 下一轮读取工具结果，组织面向用户的最终回答（对应上文「步骤 4：结果回传与总结」）。

#### 6. 一次完整请求的消息流（示例）

| 顺序 | 节点    | `messages` 中新增内容                                                             | 含义                 |
| ---- | ------- | --------------------------------------------------------------------------------- | -------------------- |
| 1    | `agent` | `HumanMessage`（用户问题）                                                        | 输入                 |
| 2    | `agent` | `AIMessage` + `tool_calls: [{ name: 'get_weather', args: { location: '北京' } }]` | Thought：决定查天气  |
| 3    | `tools` | `ToolMessage`（Open-Meteo 返回的实况文本）                                        | Action + Observation |
| 4    | `agent` | `AIMessage`（自然语言总结，无 `tool_calls`）                                      | Final Answer         |
| 5    | —       | `shouldContinue` → `__end__`                                                      | 结束                 |

若工具执行失败，`getWeatherTool` 的 `catch` 会把错误信息作为 **Observation** 字符串返回，Agent 仍可在下一轮向用户说明失败原因，而不是直接抛垮整图。

### 二、tushareGraph：MCP 工具 + interrupt 人在回路

对应 `packages/graph/src/tushareGraph.ts`。结构与 weather 图完全一致（`agent` + `tools` + `shouldContinue`），但工具来源和 HITL 方式更复杂：

1. **工具来源是远程 MCP**：Tushare 的股票数据工具由 `https://api.tushare.pro/mcp` 提供，需要异步建连、`listTools` 拉取，无法像 `getWeatherTool` 那样在模块顶层 `new` 出来。
2. **懒加载单例**：`getTushareToolset()` 维护模块级 `toolsetPromise`，首次调用才 `createTushareMcp().then(buildTushareToolset)`；建连失败则重置 promise 允许重试。
3. **`resolve_stock` 用 `interrupt()` 实现人在回路**：缺名称/代码时弹 `input` 中断，多匹配时弹 `select` 中断，复用 `ASK_TOOLS` 的中断协议形状。

#### 1. MCP 工具适配：`mcpToLangchain.ts`

`packages/graph/src/mcp/mcpToLangchain.ts` 把远程 MCP 工具适配成 LangChain `DynamicStructuredTool`，供 `ToolNode` 调度：

```typescript
export function mcpToolToLangchainTool(
  tool: McpTool,
  callTool: TushareMcp['callTool'],
): DynamicStructuredTool {
  return new DynamicStructuredTool({
    name: tool.name,
    description: tool.description ?? `Tushare MCP 工具: ${tool.name}`,
    schema: tool.inputSchema,            // MCP inputSchema 本身就是 JSON Schema，直接透传
    func: async (input) => {
      try {
        return await callTool(tool.name, input as Record<string, unknown>)
      }
      catch (err) {
        return toolErrorMessage(err)     // 错误消化为字符串，避免 ToolNode 抛出中断流
      }
    },
  })
}
```

MCP `inputSchema` 本身就是 JSON Schema，langchain 1.2+ 的 `DynamicStructuredTool.schema` 接受 `JsonSchema7Type`，`bindTools` 时原样转成 OpenAI function。与 CLI 侧 `mcpToolsToToolDefs`（产出 Effect `ToolDef`）对应，但这里产出 langchain 工具供 `ToolNode` 调度。`callTool` 由 `tushareClient.ts` 提供，内部统一打请求日志（发起时间/参数/超时/耗时）。

#### 2. 共享 MCP 客户端：`tushareClient.ts`

`packages/tools/src/mcp/tushareClient.ts` 是 CLI 与 graph 共用的 Tushare MCP 客户端，导出 `createTushareMcp()` 与 `TOKEN_HINT`：

- **传输层回退**：先尝试 `StreamableHTTPClientTransport`，失败回退到 `SSEClientTransport`；两者都带 `Authorization: Bearer <token>` + `X-Tushare-Token` 头。
- **统一超时**：`MCP_OP_TIMEOUT_MS = 15_000`，`withTimeout` 包裹 `connect` / `listTools`，避免 tushare 服务偶发不响应时永久 hang；超时即 reject，上层 `toolsetPromise` 重置后可重试。
- **结果格式化**：`formatCallToolResult` 把 MCP `content` 数组（text / resource / image / audio）拼成纯字符串，`isError` 时前缀「错误:」。
- **日志**：`listTools` 与每次 `callTool` 都打印 `[tushare-mcp]` 发起/完成/失败日志（含 ts、elapsed、args 前 200 字符、isError、返回长度）。

#### 3. 股票解析纯逻辑：`stockResolve.ts`

`packages/tools/src/mcp/stockResolve.ts` 把「名称/代码 → 候选列表」的纯逻辑抽出来，CLI 与 graph 复用：

- `findStockBasicTool(tools)` / `findQueryTool(tools)`：在 MCP 工具列表里找 `stock_basic` 或通用查询工具（候选名 `sdk_call` / `tushare_query` / `get_api_query` / `query` / `call_api`，或 inputSchema 含 `api_name` 的工具）。
- `buildStockBasicArgs(tool, name, ts_code)`：按工具形态构造参数——`stock_basic` 工具给 `{list_status:'L', ts_code?, name?}`；通用查询工具给 `{api_name:'stock_basic', params: {...}}`（params schema 为 string 时序列化为 JSON 字符串）。
- `parseStockCandidates(text)`：先尝试 JSON.parse + `extractRows`（兼容 `data` / `items` / `rows` / `result` 数组及 `fields+items` 二维表），失败则正则兜底 `(\d{6}\.[A-Z]{2})\s+([^\n,|]+)`。
- `queryStockBasic(mcp, queryTool, {name, ts_code})`：组合以上三步，调一次 MCP 返回 `StockCandidate[]`。

#### 4. system prompt：`tusharePrompt.ts` + `prompts/tushare.md`

`packages/tools/src/mcp/tusharePrompt.ts` 读取同目录 `prompts/tushare.md` 模板（A 股个股分析框架：量价 + 月线分析、MCP 工具使用规则），用 `renderPrompt` 把 `${to_day}` 占位替换为当日 `YYYYMMDD`，进程级渲染一次导出为 `TUSHARE_SYSTEM_PROMPT`（单一来源，CLI 与 graph 复用）。

#### 5. `resolve_stock` 工具：interrupt 人在回路

`tushareGraph.ts` 内 `createResolveStockTool(mcp)` 构造一个特殊的 LangChain tool，内部用 `interrupt()` 暂停图：

```typescript
return tool(
  async ({ ts_code, name }) => {
    let code = ts_code
    let nm = name

    // 缺名称/代码 → interrupt(input) 让用户补全
    if (!code && !nm) {
      const resp = interrupt<{ type:'input', message:string, placeholder?:string }, { value:string }>({
        type: 'input',
        message: '请输入股票名称或代码:',
        placeholder: '平安银行 / 000001.SZ',
      })
      const input = resp.value.trim()
      if (input.includes('.')) code = input
      else nm = input
    }

    if (code) return JSON.stringify({ ts_code: code, name: nm ?? null }, null, 2)
    if (!nm) return TOKEN_HINT
    if (!stockBasicTool) return '未找到 Tushare MCP stock_basic 工具，无法解析股票名称'

    // 名称 → 候选列表 → 多匹配 interrupt(select)
    let stocks: StockCandidate[]
    try { stocks = await queryStockBasic(mcp, stockBasicTool, { name: nm }) }
    catch (err) { return toolErrorMessage(err) }

    const picked = await pickStock(stocks)   // 0 候选返回 null；1 候选直返；多候选 interrupt(select)
    if (!picked) return stocks.length === 0 ? `未找到名称「${nm}」对应的股票` : '未选择股票'
    return JSON.stringify({ ts_code: picked.ts_code, name: picked.name }, null, 2)
  },
  {
    name: 'resolve_stock',
    description: '解析股票名称或代码为 ts_code。用户只给简称/模糊名称时必须先调用此工具；多匹配时弹出选择列表。',
    schema: z.object({
      ts_code: z.string().optional().describe('TS 代码，如 000001.SZ'),
      name: z.string().optional().describe('股票名称，支持模糊匹配'),
    }),
  },
)
```

`pickStock` 封装多匹配中断：0 候选返回 `null`，1 候选直返，多候选 `interrupt({type:'select', options})`，外部 `Command({resume:{value}})` 喂回用户所选 `ts_code`。中断 payload 形状（`{type:'select', message, options}` / `{type:'input', message, placeholder}`）与 `ASK_TOOLS` 内联类型一致，由 stream 层 `mapInterruptPayloadToAgUi` 适配为 AG-UI Interrupt。

#### 6. 工具集装配与懒加载

```typescript
async function buildTushareToolset(mcp: TushareMcp): Promise<TushareToolset> {
  const tools = [
    ...mcpToolsToLangchainTools(mcp),   // 远程 MCP 工具 → DynamicStructuredTool
    createResolveStockTool(mcp),        // 本地 resolve_stock（含 interrupt）
    ...ASK_TOOLS,                       // ask_input/ask_choice/ask_multi_choice/ask_confirm
  ]
  const llm = new ChatOpenAI({ model: process.env.OPENAI_MODEL ?? '', temperature: 0 })
  const llmWithTools = llm.bindTools(tools)
  const toolNode = new ToolNode(tools)
  return { tools, llmWithTools, toolNode }
}

let toolsetPromise: Promise<TushareToolset> | null = null
async function getTushareToolset(): Promise<TushareToolset> {
  if (!toolsetPromise) {
    toolsetPromise = createTushareMcp().then(buildTushareToolset)
    toolsetPromise.catch(() => { toolsetPromise = null })   // 失败重置，允许重试
  }
  return toolsetPromise
}
```

懒加载是为了避免模块加载期强依赖 `TUSHARE_TOKEN`（MCP 需异步建连，与 weatherGraph 顶层构造不同）。

#### 7. Agent / Tools 节点

```typescript
async function agent(state: typeof TushareState.State) {
  const { llmWithTools } = await getTushareToolset()
  const messages = state.messages[0]?.getType() === 'system'
    ? state.messages
    : [new SystemMessage(`${TUSHARE_SYSTEM_PROMPT}\n\n${ASK_SYSTEM_PROMPT}`), ...state.messages]
  const response = await llmWithTools.invoke(messages)
  return { messages: [fixMisplacedToolCalls(response)] }
}

async function toolsNode(state: typeof TushareState.State) {
  const { toolNode } = await getTushareToolset()
  // ToolNode 透传工具内 interrupt(GraphInterrupt)，图暂停 + checkpoint
  return toolNode.invoke(state)
}
```

- 首轮注入 `TUSHARE_SYSTEM_PROMPT` + `ASK_SYSTEM_PROMPT`（拼接），resume 续跑时已含则跳过。
- `toolsNode` 用 `ToolNode`，它原生识别工具内抛出的 `GraphInterrupt` 并向上抛，图暂停 + checkpoint 落盘，等外部 `Command({resume})` 恢复。

#### 8. `fixMisplacedToolCalls`：stream 模式 workaround

`agent` 节点在 `invoke` 后会对响应跑一遍 `fixMisplacedToolCalls(response)`。背景：langchain 1.4.7 在 `streamEvents`（stream 模式）下聚合 deepseek-v4-flash 的 stream chunks 时，会把 `tool_call` 错误塞进 `content` 数组（元素含 `name`/`args`/`id` 但 `type` 标为 `text`），而 `tool_calls` 字段为空 → `shouldContinue` 误判不调工具。该函数从 `content` 数组提取误放的 tool_call 重建 `tool_calls`，并剥离 `name`/`args` 只留纯 text 块；v4-pro 等正常模型（`tool_calls` 已有值或 content 非数组）直接跳过。

#### 9. 图装配

```typescript
export const tushareGraph = new StateGraph(TushareState)
  .addNode('agent', agent)
  .addNode('tools', toolsNode)
  .addEdge('__start__', 'agent')
  .addConditionalEdges('agent', shouldContinue)
  .addEdge('tools', 'agent')
```

`shouldContinue` 与 weather 图完全相同：末条 `AIMessage` 有 `tool_calls` → `'tools'`，否则 `'__end__'`。中断（`resolve_stock` / `ask_*`）发生时图暂停，不进 `shouldContinue`；resume 后从中断点继续执行工具，ToolNode 把工具返回字符串包成 `ToolMessage`，再回 `agent`。

#### 10. 测试覆盖

`tushareGraph.test.ts` 两个用例：

1. **可编译**：`tushareGraph.compile({ checkpointer: new MemorySaver() })` 不抛（验证懒加载 MCP，不依赖 `TUSHARE_TOKEN`）。
2. **resolve_stock 多匹配 interrupt → resume round-trip**：mock MCP 的 `stock_basic` 返回两只候选（平安银行 / 中国平安），喂 `resolve_stock({name:'平安'})` 触发 `select` 中断；`app.getState` 断言 `snapshot.tasks[0].interrupts[0].value` 为 `{type:'select', options:长度2}`；再 `app.stream(new Command({resume:{value:'000001.SZ'}}))`，断言末条 ToolMessage 含 `000001.SZ` + `平安银行`，`snapshot.next` 为空（图结束）。

### 三、与纯 Tool Call 文档的对应关系

| 上文「Tool Call」步骤 | 在本图中的体现                            |
| --------------------- | ----------------------------------------- |
| 1. 注册工具           | `tool()` + `llm.bindTools`（weather）/ `mcpToolsToLangchainTools` + `createResolveStockTool` + `ASK_TOOLS`（tushare） |
| 2. 模型决策           | `agent` 节点输出的 `AIMessage.tool_calls` |
| 3. 代码执行           | `ToolNode` → `fetchWeatherByCity` / MCP `callTool` / `resolve_stock` |
| 4. 结果回传与总结     | `ToolMessage` 回写后，再次进入 `agent`    |

ReAct 在此基础上多了 **条件环**：Observation 之后不结束，而是回到 Agent 做下一轮 Thought，直到满足结束条件；tushare 图还多了 **中断**：工具内 `interrupt()` 暂停图等用户输入，resume 后继续。

---

## CLI Loop 实现

CLI 端的 ReAct 循环在 `packages/cli/src/core/agent-loop.ts`，用 **Effect** 编排，不依赖 LangGraph。语义与上文 weather/tushare 图一致：**`chat` = Agent 节点，`handleToolCall` = Tools 节点，`while` 条件 = `shouldContinue`**。终端渲染、流式 Markdown、HITL 焦点劫持见 [CLI-交互实现.md](./CLI-交互实现.md)。

### 与 LangGraph 的对应关系

| LangGraph（上文） | CLI `agent-loop.ts` | 说明 |
| ----------------- | ------------------- | ---- |
| `messages` 状态通道 | `llmMessages`（`ChatCompletionMessageParam[]`） | LLM 真相，由 `agentLoop` 直接 `push` |
| `chatbot`/`agent` 节点 | `yield* chat(llmMessages, schemas)` | 流式调用 Driver，delta 灌入 UI buffer |
| `shouldContinue` | `toolCalls.length === 0` → `return` | 无 tool call 则结束本轮用户输入 |
| `ToolNode` | `handleToolCall` | 解析参数 → 可选权限闸门 → `execute` |
| `ToolMessage` | `{ role: 'tool', tool_call_id, content }` | 写回 `llmMessages`，下一轮 `chat` 可见 |
| 工具内 `interrupt()` | `execute` 内 `yield* interact(...)` | 挂起 Effect 等用户，无需 checkpointer |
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

`useConversation`（`packages/cli/src/ui/hooks/use-conversation.ts`）维护两条并行历史：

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
        // 带 tool 结果再次 chat(react)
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

`agentLoop` 的 Effect requirement 为 `Driver | UI`（由 `chat`、`push*`、`setSpinner`、`defaultConfirmGate` 汇出），在 `useConversation` 里通过 `Layer.succeed` 注入具体实现后 `Effect.runPromise` 执行。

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

### 4. `handleToolCall`：Tools 节点 + 权限闸门

```typescript
function handleToolCall(tc, tools, llmMessages) {
  return Effect.gen(function* () {
    const name = tc.function.name
    const tool = tools.find(t => t.schema.function.name === name)

    if (!tool) {
      const msg = `工具 ${name} 未定义`
      yield* pushToolResult(name, msg)
      llmMessages.push({ role: 'tool', tool_call_id: tc.id, content: msg })
      return
    }

    let args: Record<string, unknown> = {}
    try { args = JSON.parse(tc.function.arguments) as Record<string, unknown> }
    catch { args = {} }

    // 权限闸门：risk≠safe 触发默认闸门；用户取消则跳过执行
    if (tool.risk && tool.risk !== 'safe') {
      const ok = yield* defaultConfirmGate(name, args)
      if (!ok) {
        const msg = '用户拒绝执行'
        yield* pushToolResult(name, msg)
        llmMessages.push({ role: 'tool', tool_call_id: tc.id, content: msg })
        return
      }
    }

    yield* setSpinner(`正在执行 ${name}...`)
    const result = yield* tool.execute(args)   // Effect，error channel 为 never，无需 catch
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
| `risk≠safe` | `yield* defaultConfirmGate(name, args)` | **人在回路**，框架强制 modal 确认 |
| 用户取消 | 跳过 `execute`，Observation =「用户拒绝执行」 | 用户否决 Action |
| `execute` | `yield* tool.execute(args)`（Effect，可内部 `yield* interact`） | **Action** 本体 |
| 成功/失败 | result 字符串写入 `tool` 消息 | **Observation** |

`defaultConfirmGate`（`packages/cli/src/core/confirm-gate.ts`）就是 `yield* interact({type:'modal', title:'⚠️ 权限确认', ...})`，与 `interact-tools.ts` 的 `ask_*` 工具共用同一套 UI 确认区机制，零新增组件。与 LangGraph 侧的区别：graph 用 `interrupt()` 暂停整图 + checkpointer 落盘；CLI 用 `Effect.async` 挂起 Effect 循环，无持久化，只在进程内挂起。两者都把挂起点放在 **工具执行前**。

### 5. `ToolDef`：工具契约

```typescript
type ToolRisk = 'safe' | 'sensitive' | 'destructive'

export interface ToolDef {
  schema: ChatCompletionFunctionTool           // 注册给 LLM 的 function 定义
  execute: (args) => Effect.Effect<string, never, UI>   // 可 yield* interact，error channel 为 never
  risk?: ToolRisk                              // 默认 'safe'；risk≠safe 触发 defaultConfirmGate
}
```

- **`schema`** — 对应上文「步骤 1：注册工具」；`agentLoop` 启动时 `tools.map(t => t.schema)` 传给 `chat()`。
- **`execute`** — 对应 `ToolNode` 内的真实请求；是一个 Effect，可 `yield* interact(...)` 转出控制权（`interact-tools.ts` 的 `ask_*` 即靠此机制），返回字符串即 Observation 正文。error channel 为 `never`，工具内部须自行消化异常（如 `Effect.match`）。
- **`risk`** — CLI 扩展点。`risk='safe'`（默认）直接执行；`risk≠safe` 执行前自动触发 `defaultConfirmGate`。工具若需更友好的自定义确认，由 AI 在调用前主动调 `ask_confirm` 工具完成。

### 6. interact 工具：AI 主导的人机交互

`packages/cli/src/agent/interact-tools.ts` 导出四个 `risk='safe'` 的 `ToolDef`：`ask_input` / `ask_choice` / `ask_multi_choice` / `ask_confirm`，与 graph 侧 `ASK_TOOLS` 同名同 schema、同语义。`execute` 内部 `yield* interact({type: 'input'|'select'|'multiSelect'|'modal', ...})` 挂起 Effect 等用户响应，返回 `用户回答/选择:...` 字符串作为 Observation。

与 `defaultConfirmGate` 的区别：

- **interact 工具**：AI 主导的开放交互（提问/选择/请用户拍板），`risk='safe'`，不走闸门，AI 自行决定何时调用。
- **confirmGate**：框架强制的安全确认（`risk≠safe` 触发），AI 绕不过。
- 两者底层共用 `I_UI.interact` + 确认区组件，零新增 UI 机制。

### 7. 示例：`get_weather`（无 confirm，参数索取交 AI）

`packages/cli/src/agent/weather.ts` 的 `weatherTool`：

- `schema`：`get_weather(city, extras?)`，`extras` 枚举 `code` / `english` / `time`；description 明确「若用户未提供城市或附加展示项，先用 ask_input / ask_multi_choice 询问，不要臆测」。
- `execute`：Effect 内依次 `openMeteo.getCoordinates(city)` → `openMeteo.getCurrentWeather(lat, lon)`，每步用 `Effect.match` 消化异步错误为返回字符串（找不到城市 / 查询失败）；按 `extras` 拼装气温、天气代码、英文名、查询时间。
- 无 `confirm` 字段，无 `risk`（默认 `safe`）。参数索取（补城市、选附加项）完全交由 AI 调用 `ask_input` / `ask_multi_choice` 完成，而非工具内部多步交互。

`execute` 调用 `@agent/tools` 的 `openMeteo`，与 LangGraph weather 图共用同一套 Open-Meteo 封装。

### 8. 调度入口：`useConversation`

用户回车 → `send(text)` →（若未在流式中）`runTurn(text)`：

```typescript
await Effect.runPromise(
  agentLoop(text, toolsRef.current, llmMessagesRef.current).pipe(Effect.provide(liveLayer)),
)
```

- **`liveLayer`** — `Layer.mergeAll(Layer.succeed(Driver, driver), Layer.succeed(UI, {...}))`；`UI` 实现闭包持有 `pushHistory`、`streaming`、`interact`（`Effect.async` 挂起）、`setSpinner` 等。
- **队列** — 流式进行中再次回车，消息入 `pendingQueueRef`，当前 `agentLoop` 跑完后 `shift` 继续，不打断进行中的 ReAct 环。
- **单轮边界** — 一次 `agentLoop` 对应用户一条输入；内部 `while` 可含多轮 chat↔tools。

### 9. 一次完整请求的消息流（CLI 示例）

用户发送「北京今天天气怎么样」，`weatherTools` + `interactTools` 均注册：

| 顺序 | 代码路径 | `llmMessages` 新增 | UI 投影新增 |
| ---- | -------- | ------------------ | ----------- |
| 1 | `pushUser` | `user: 北京今天…` | `user` 绿色行 |
| 2 | `chat()` 流式 | `assistant` + `tool_calls: ask_input`（若缺城市） | 流式 Markdown → `assistant` |
| 3 | `ask_input` execute | — | Zone2 交互（input） |
| 4 | `pushToolResult` | `tool: 用户回答:北京` | `toolResult: 🔧 ask_input` |
| 5 | `chat()` 再次 | `assistant` + `tool_calls: get_weather` | 流式 → `assistant` |
| 6 | `execute` | — | Spinner「正在执行 get_weather…」 |
| 7 | `pushToolResult` | `tool: Open-Meteo 实况文本` | `toolResult: 🔧 get_weather` |
| 8 | `chat()` 再次 | `assistant` 自然语言总结，无 `tool_calls` | 流式 → `assistant` |
| 9 | `toolCalls.length === 0` | — | `agentLoop` return，`runTurn` 可处理下一条队列 |

若用户在 `ask_confirm`（`risk≠safe` 工具的闸门）选「取消」，则无 `execute`，`tool` 内容为「用户拒绝执行」，仍进入下一轮 `chat()`，由模型向用户解释未执行。

### 10. 辅助函数

- **`toolCallsOf`** — `ts-pattern` 匹配 `role: 'assistant'`，取 `tool_calls ?? []` 并过滤 `type === 'function'`。
- **`contentOf`** — 从 assistant 消息抽出可展示文本（string / part 数组 / `refusal`），供 `pushAssistant`；纯 tool call、无正文时返回空字符串，终端不推空 assistant 气泡。

### 11. 与纯 Tool Call 四步的对照（CLI 版）

| Tool Call 步骤 | CLI 实现 |
| -------------- | -------- |
| 1. 注册工具 | `ToolDef.schema` → `chat(..., schemas)` |
| 2. 模型决策 | `chat()` 返回的 `assistant` + `tool_calls` |
| 3. 代码执行 | `tool.execute(args)`（前有可选 `defaultConfirmGate`；execute 内可 `interact`） |
| 4. 结果回传与总结 | `llmMessages` 追加 `tool` 消息 → `while` 顶部再次 `chat()` |

ReAct 的 **条件环** 即 `while (true)`：`handleToolCall` 写完 Observation 后不 `return`，而是回到 `chat()` 做下一轮 Thought，直到 `toolCallsOf` 为空。
