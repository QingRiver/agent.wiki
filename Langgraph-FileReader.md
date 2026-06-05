

### 1. 安装依赖

在你的 Node.js 项目中，安装 LangGraph.js、OpenAI 模块以及 MCP SDK：

```bash
npm install @langchain/langgraph @langchain/core @langchain/openai @modelcontextprotocol/sdk zod

```

---

### 2. 完整集成代码 (TypeScript / ESM)

以下是完整的集成示例。它会启动 Node.js 的文件系统 MCP 服务器，将其工具转换为 LangChain 工具，并绑定到 LangGraph 的 `createReactAgent` 中。

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";
import { createReactAgent } from "@langchain/langgraph/prebuilt";
import { ChatOpenAI } from "@langchain/openai";
import { tool } from "@langchain/core/tools";
import { z } from "zod";

async function main() {
  // 1. 初始化 MCP 客户端，通过 stdio 启动官方的 Node.js 文件系统服务器
  // 请将下面的路径替换为你允许 AI 访问的本地统计数据目录
  const transport = new StdioClientTransport({
    command: "npx",
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/Users/yourname/data_dir"],
  });

  const mcpClient = new Client(
    { name: "langgraph-js-client", version: "1.0.0" },
    { capabilities: {} }
  );

  // 建立连接
  await mcpClient.connect(transport);
  console.log("🚀 MCP 文件系统服务器连接成功！");

  // 2. 从 MCP 服务器获取所有可用工具 (list_directory, read_file, write_file 等)
  const { tools: mcpTools } = await mcpClient.listTools();

  // 3. 将 MCP 工具桥接/转换为 LangGraph.js 识别的 Tool 格式
  const langchainTools = mcpTools.map((mcpTool) => {
    return tool(
      async (input) => {
        // 调用底层的 MCP 服务
        const response = await mcpClient.callTool({
          name: mcpTool.name,
          arguments: input,
        });
        
        // 提取返回的文本内容
        const textContent = response.content
          .filter((c) => c.type === "text")
          .map((c) => (c as { text: string }).text)
          .join("\n");
          
        return textContent;
      },
      {
        name: mcpTool.name,
        description: mcpTool.description,
        // 由于 MCP 返回的是 JSON Schema，这里用 z.record(z.any()) 进行宽泛封装，
        // 允许 LLM 根据 MCP 定义的参数自由传参
        schema: z.record(z.any()), 
      }
    );
  });

  // 4. 初始化大模型 (以 GPT-4o 为例，你也可以换成 ChatAnthropic)
  const model = new ChatOpenAI({
    model: "gpt-4o",
    temperature: 0,
  });

  // 5. 创建 LangGraph 智能体，并将转换后的工具注入进去
  const agent = createReactAgent({
    llm: model,
    tools: langchainTools,
  });

  // 6. 执行流式对话，测试让它去读本地的统计数据
  const input = {
    messages: [
      {
        role: "user",
        content: "帮我列出授权目录下的文件，并读取那个最新的 CSV 统计表格的内容。",
      },
    ],
  };

  console.log("🤖 智能体开始思考...\n");
  const stream = await agent.stream(input, { streamMode: "values" });

  for await (const event of stream) {
    const lastMessage = event.messages[event.messages.length - 1];
    if (lastMessage.content) {
      console.log(`[${lastMessage._getType()}]: ${lastMessage.content}\n`);
    }
  }

  // 7. 优雅关闭 MCP 连接
  await mcpClient.close();
}

main().catch(console.error);

```

---

### 💡 核心设计解析

1. **`StdioClientTransport` 进程管理**：
在 Node.js 环境下，`npx @modelcontextprotocol/server-filesystem` 会作为当前主进程的一个子进程（Child Process）被拉起。它们通过标准输入输出（`stdin/stdout`）极速交换 JSON-RPC 数据，没有任何网络层开销。
2. **工具动态包装**：
通过 `mcpTools.map(...)`，我们动态地把 MCP 服务器暴露的原始工具，封装成了 LangChain 的 `tool()` 对象。不论未来这个 MCP 升级增加了什么新文件操作函数，这段桥接代码都无需修改，做到了完全解耦。
3. **安全隔离**：
通过在 `args` 数组末尾传入指定的绝对路径（如 `/Users/yourname/data_dir`），该 Node.js 服务会严格限制 LangGraph.js 的沙箱范围。Agent 绝对无法越权访问你电脑上的其他敏感系统文件。