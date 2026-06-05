
下面是使用现代 **LangGraph.js**（基于最新 `Annotation` 语法）编写的“召回 + 重排 + 生成”完整通关指南。

---

## 🛠️ 环境准备

首先，安装 Node.js 生态的核心依赖：

```bash
npm install @langchain/langgraph @langchain/core @langchain/openai

```

> **注意**：如果重排打算用 Cohere 的 API，可以加装 `npm install @langchain/cohere`。这里为了通用性，我会在代码中展示如何通过一个标准的 `fetch` 或 SDK 来处理重排节点。

---

## 💻 完整代码实现 (TypeScript/ESM 规范)

```typescript
import { Annotation, StateGraph, START, END } from "@langchain/langgraph";
import { Document } from "@langchain/core/documents";
import { ChatOpenAI, OpenAIEmbeddings } from "@langchain/openai";
import { ChatPromptTemplate } from "@langchain/core/prompts";

// ===================================================
// 1. 定义图的状态 (State)
// 使用 LangGraph.js 最新的 Annotation 语法
// ===================================================
const GraphState = Annotation.Root({
  query: Annotation<string>,
  documents: Annotation<Document[]>,
  generation: Annotation<string>,
});

// ===================================================
// 2. 模拟初始化知识库检索器 (Retriever)
// ===================================================
// 实际项目中这里可以换成你的 Pinecone, Milvus, Chroma 或 Elasticsearch 客户端
// 核心策略：【宁滥勿缺】，粗选召回阶段把数量放大（例如 k: 20）
const mockRetriever = {
  invoke: async (query: string): Promise<Document[]> => {
    console.log(`--- [向量库] 正在检索关键词: "${query}" ---`);
    return [
      new Document({ pageContent: "Node.js 是一个基于 Chrome V8 引擎的 JavaScript 运行时。", metadata: { id: 1 } }),
      new Document({ pageContent: "LangGraph.js 是构建状态化、多 Agent 应用的利器。", metadata: { id: 2 } }),
      new Document({ pageContent: "今天的天气非常好，适合出去公园散步运动。", metadata: { id: 3 } }), // 噪声文档
      new Document({ pageContent: "在 RAG 架构中，重排（Rerank）能显著提升大模型回答的准确率。", metadata: { id: 4 } }),
    ];
  }
};

// ===================================================
// 3. 定义图的节点逻辑 (Nodes)
// ===================================================

/**
 * 节点一：粗选召回 (Retrieve)
 */
async function retrieveNode(state: typeof GraphState.State) {
  console.log("--- [节点] 正在执行：向量库粗选召回 ---");
  const { query } = state;
  
  const retrievedDocs = await mockRetriever.invoke(query);
  console.log(`成功召回候选文档: ${retrievedDocs.length} 条`);
  
  // 返回更新后的状态
  return { documents: retrievedDocs };
}

/**
 * 节点二：精选重排 (Rerank)
 * Node.js 生产环境推荐两种做法：
 * 1. 调用 Cohere Rerank API
 * 2. 用 fetch 请求内部的 Python/Triton 算法微服务 (如 BGE-Reranker)
 */
async function rerankNode(state: typeof GraphState.State) {
  console.log("--- [节点] 正在执行：精选重排过滤 ---");
  const { query, documents } = state;
  
  if (!documents || documents.length === 0) {
    return { documents: [] };
  }

  // --- 方案 A：如果你使用 Cohere Rerank 官方 API ---
  /*
  import { CohereRerank } from "@langchain/cohere";
  const reranker = new CohereRerank({ apiKey: process.env.COHERE_API_KEY, topN: 2 });
  const rerankedDocs = await reranker.compressDocuments(documents, query);
  */

  // --- 方案 B：自建本地/微服务重排逻辑 (此处做模拟演示) ---
  // 生产环境中，你会在这里把 documents 和 query post 给你的 Python 检索服务
  console.log("模拟调用 Cross-Encoder 模型计算相关性得分...");
  
  const rerankedDocs = documents
    .map(doc => {
      // 模拟打分：包含 RAG 或 LangGraph 的分数高
      let score = 0.1;
      if (doc.pageContent.includes("LangGraph")) score = 0.95;
      if (doc.pageContent.includes("Rerank")) score = 0.90;
      if (doc.pageContent.includes("Node.js")) score = 0.80;
      return { doc, score };
    })
    // 按得分从高到低排序
    .sort((a, b) => b.score - a.score)
    // 【核心：重排只取 Top N】只要前 2 条最高质的
    .slice(0, 2)
    .map(item => item.doc);

  console.log(`重排过滤完成，精选保留文档: ${rerankedDocs.length} 条`);
  return { documents: rerankedDocs };
}

/**
 * 节点三：大模型生成 (Generate)
 */
async function generateNode(state: typeof GraphState.State) {
  console.log("--- [节点] 正在执行：LLM 答案生成 ---");
  const { query, documents } = state;

  // 将重排精选后的高分文档拼接
  const context = documents.map(d => d.pageContent).join("\n\n");

  const prompt = ChatPromptTemplate.fromTemplate(
    "你是一个 Node.js 专家助手。请严格基于以下精选的上下文回答用户的问题。\n\n" +
    "【上下文】:\n{context}\n\n" +
    "【问题】: {query}"
  );

  const llm = new ChatOpenAI({ modelName: "gpt-4o", temperature: 0 });
  const chain = prompt.pipe(llm);

  const response = await chain.invoke({ context, query });
  
  return { generation: response.content as string };
}

// ===================================================
// 4. 编排 LangGraph 工作流
// ===================================================
const workflow = new StateGraph(GraphState)
  // 注册节点
  .addNode("retrieve", retrieveNode)
  .addNode("rerank", rerankNode)
  .addNode("generate", generateNode)
  
  // 构建边连接
  .addEdge(START, "retrieve")    // 起始 -> 召回
  .addEdge("retrieve", "rerank")  // 召回 -> 重排
  .addEdge("rerank", "generate")  // 重排 -> 生成
  .addEdge("generate", END);      // 生成 -> 结束

// 编译图应用
const app = workflow.compile();

// ===================================================
// 5. 运行测试
// ===================================================
async function main() {
  const input = {
    query: "什么是 LangGraph，它在 RAG 中怎么配合重排使用？"
  };
  
  const result = await app.invoke(input);
  console.log("\n================ 最终生成答案 ================");
  console.log(result.generation);
}

main().catch(console.error);

```

---

## 💡 Node.js 架构下的独有工程建议

1. **混合检索 (Hybrid Search) 的实现**：
在 Node.js 中，如果是纯向量检索，可以用 `@langchain/weaviate` 或 `Milvus`。如果要配合传统关键词检索（BM25），推荐直接使用 **Elasticsearch** 或 **Opensearch** 作为统一底层，它们原生支持将 `Dense Vector`（向量）和 `Sparse Vector/BM25`（文本）在一条查询语句中聚合，然后把结果统统扔给 LangGraph 的 `retrieve` 节点。
2. **跨语言微服务桥接（Python Reranker）**：
因为绝大多数优秀的重排模型（如 `BAAI/bge-reranker-large`）都是基于 Python (PyTorch/HuggingFace) 生态运行的。在 Node.js 生产架构中，不建议强行用 ONNX 在 Node 进程里硬跑重排模型（会导致 Event Loop 严重阻塞）。
* **最佳实践**：用 Python FastAPI 把 BGE-Reranker 封装一个 `/v1/rerank` 的 HTTP 接口。
* 在 Node.js 的 `rerankNode` 节点里，直接用内置的 `globalThis.fetch()` 发送一个 Post 请求即可。这样既利用了 Node.js 高并发 I/O 的图编排优势，又利用了 Python 的 AI 生态。