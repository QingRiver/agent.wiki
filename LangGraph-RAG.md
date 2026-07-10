# 知识库（KB）技术文档

> 本文档描述 **当前已实现** 的知识库 RAG 能力，并标注与初版计划的差异及待办项。  
> 初版计划见 git 历史；下文以仓库代码为准。

---

## 一、目标与范围

在 Node monorepo（`@agent/*` + LangGraph.js + AG-UI / CopilotKit）上实现企业知识库问答：**文档导入 → 向量入库 → 混合召回 → Rerank → 带引文生成**。

### 实现状态总览

| 阶段 | 内容 | 状态 |
|------|------|------|
| P1 | Qdrant + markitdown infra、`@agent/kb` 骨架、env | ✅ |
| P2 | markitdown / cleaner / chunker | ✅ |
| P3 | enricher + Qdrant collection schema | ✅（支持 `skipEnrich`） |
| P4 | hash-rebuild 增量管线 | ✅ |
| P5 | dense + BM25 混合召回 + RRF | ✅ |
| P6 | rerank + LLM 兜底 + 引文校验 | ✅（后端） |
| P7 | kbGraph + AG-UI + `/kb/*` + Copilot `kb` agent | ⚠️ 基本完成；前端无引文 UI |
| P8 | 导出 / meta CRUD / rerank 调试端点 | ❌ 未做 |

### 技术选型（已落地）

| 维度 | 选型 | 说明 |
|------|------|------|
| 向量库 | **Qdrant** | dense 1024 + sparse `text-sparse`（BM25） |
| Embedding | **硅基流动** `BAAI/bge-m3` | `POST /v1/embeddings`，1024 维 dense |
| Rerank | **硅基流动** `BAAI/bge-reranker-v2-m3` + DeepSeek LLM 兜底 | top1 < `KB_RERANK_MIN_SCORE` 时 `llmFallback` |
| Sparse | **Qdrant 内置 BM25**（`QdrantBm25Provider`） | `BgeM3SparseProvider` 预留空壳 |
| 文档转换 | **markitdown 容器** | `POST /convert`，端口 8200 |
| 增量 | **hash-rebuild** | `content_hash` 未变则跳过 |
| 编排 | **LangGraph.js** `kbGraph` | AG-UI 流式 + checkpointer |

### 部署环境

- **开发机**：Qdrant + markitdown 两个 Docker 容器；模型走硅基流动 / DeepSeek API。
- **集合命名**：运行时 `configurable.kbId`（默认 `env.KB_COLLECTION`，即 `kb_default`）。`QDRANT_COLLECTION_PREFIX` 仅在 infra `.env.example` 中，**代码未使用前缀**。

---

## 二、目录结构（实际）

### 2.1 infra

```
agent/infra/
├── qdrant/
│   ├── docker-compose.yml      # qdrant:latest，6333/6334
│   ├── .env.example
│   ├── qdrant_data/            # 持久化（gitignore）
│   ├── snapshots/              # 快照挂载点
│   └── README.md
└── markitdown/
    ├── docker-compose.yml      # 端口 8200
    ├── Dockerfile + server.py  # GET /health，POST /convert
    ├── .env.example
    └── README.md
```

统一启停：`pnpm devops infra up kb`（见 `.cursor/skills/devops/SKILL.md`）。

### 2.2 packages/kb

```
packages/kb/
├── src/
│   ├── qdrant/           # client.ts, collection.ts
│   ├── embedding/        # 硅基流动 /v1/embeddings
│   ├── rerank/           # client.ts, llmFallback.ts
│   ├── sparse/           # SparseProvider, QdrantBm25Provider, BgeM3SparseProvider（stub）
│   ├── ingest/           # markitdown, cleaner, chunker, enricher, pipeline
│   ├── retrieve/         # queryRewrite, router*, hybridRetriever, reranker, citation
│   ├── utils/            # chatCompletion.ts, llmJson.ts（图内辅助 LLM，原生 fetch）
│   ├── types.ts
│   └── index.ts
├── fixtures/e2e-policy.md    # E2E 种子文档（电子发票 FAQ 等）
├── e2e.test.ts               # E2E=1 集成测试
└── seed.test.ts              # KB_SEED=1 幂等导入
```

\* `retrieve/router.ts`（`routeIntent`）**已实现但未接入 `kbGraph`**；用户在前端选择 `kb` agent 即走 RAG，不做图内意图路由。

**尚未实现**：`meta/`、`export/pandoc.ts`。

### 2.3 graph / server / client

```
packages/graph/src/
├── kbGraph.ts              # rewrite → retrieve → generate
└── kbGraph.test.ts

packages/protocol/src/
└── kb.ts                   # KbCitation, KB_CITATIONS_EVENT

apps/server/src/
├── routes/kb.ts            # /kb/ingest, /ingest/path, /query, /manage
├── handlers/kb.ts
├── service/kb.ts
└── agent/graphAgents.ts    # kb agent + resolveConfigurable(kbId)

apps/client/src/components/copilot/
├── ConversationChat.tsx    # kb 时挂载 KbAgentState；禁用 Copilot 复制按钮
└── KbAgentState.tsx        # 注入 agent state.kbId（默认 kb_default）
```

---

## 三、分阶段实现说明

### P1–P4：导入与入库 ✅

- **ingest 链路**：`markitdown` → `cleaner` → `chunker` →（可选 `enricher`）→ `embedTexts` → `upsertChunks`
- **hash-rebuild**：`getStoredContentHash` 比对，变更则 `deleteByDocId` 后重建
- **API**：`POST /kb/ingest`（multipart）、`POST /kb/ingest/path`（JSON 本地路径，供 seed/devops）
- **enricher**：LangChain `ChatOpenAI`；E2E/seed 使用 `skipEnrich: true` 跳过

### P5–P6：检索与校验 ✅

- **hybridRetrieve**：dense（硅基流动）+ sparse（Qdrant BM25）并发，RRF（k=60），top `KB_RECALL_K`
- **retrieveAndRerank**：混合召回 → 硅基流动 rerank → top `KB_RERANK_TOPK`；低分走 `llmFallback`（`reject` / `clarify` / `retry_wider`）
- **validateCitations**：解析 `[n]`，校验 excerpt 是否出现在检索 context；失败附纠错 prompt 重生成（最多 2 次）

### P7：图编排与接入 ⚠️

**实际 `kbGraph` 节点**（无 `route`）：

```
START → rewrite → retrieve → (条件) → generate → (条件循环) → END
```

| 节点 | 职责 |
|------|------|
| `rewrite` | `rewriteQuery()`；每轮重置 `routeRejected` / `citationRetries` / `retrievedChunks` |
| `retrieve` | 对改写查询依次 `retrieveAndRerank`；`clarify` 或空结果 → `AIMessage` + `routeRejected`；`retry_wider` 放宽召回 |
| `generate` | `ChatOpenAI.invoke` 生成 → `validateCitations`；成功时 `config.writer({ name: 'kb_citations', payload })` |

**与初版计划的差异**：

1. **无 `route` 节点**：意图路由由 Copilot 选 agent 完成；`routeRejected` 现表示「检索阶段拒答/追问」，非闲聊回退。
2. **rerank 在 retrieve 节点内**：通过 `retrieveAndRerank` 封装，非独立图节点。
3. **辅助 LLM 用 fetch**：`queryRewrite`、`llmFallback` 走 `packages/kb/src/utils/chatCompletion.ts`，避免 LangChain `streamEvents` 把内部 JSON 泄漏到前端。
4. **生成用 LangChain 流式**：`generate` 复用 `invoke` 返回的 `AIMessage`（保留 messageId），避免重复 `TEXT_MESSAGE_START`。
5. **`writeAguiAssistantText`** 存在但 **kb 图未使用**；早退回复靠 `AIMessage` 经消息流输出。

**Server API**（均需登录）：

| 端点 | 说明 |
|------|------|
| `POST /kb/ingest` | 上传文件导入 |
| `POST /kb/ingest/path` | 服务端读本地路径导入 |
| `POST /kb/query` | 直接调 `retrieveAndRerank`（调试用） |
| `GET /kb/manage` | `listDocumentSummaries` |
| `POST /kb/debug/rerank` | ❌ 未实现 |

**Client**：

- `KbAgentState` 向 CopilotKit agent 注入 `state.kbId`（默认 `kb_default`）；**暂无库选择器 UI**。
- 后端推送 `kb_citations` custom event（`packages/protocol`）；**前端未渲染引文面板**（已移除旧「引用来源」浮层）。
- `messageView` slot 禁用 CopilotKit 自带复制按钮。

### P8：待办 ❌

- `export/pandoc.ts`（markdown → docx/html）
- `meta/` 虚拟目录 / 标签 / 归属 CRUD
- `POST /kb/debug/rerank` 调试端点
- 前端 `kb_citations` 消费与可点击溯源 UI

---

## 四、流程图（当前实现）

### 4.1 ingest

```mermaid
flowchart TD
    A[上传 / ingest/path] --> B[markitdown: 转 markdown]
    B --> C[cleaner: 链接/去噪]
    C --> D{content_hash 比对}
    D -->|未变更| Z[跳过]
    D -->|变更| E[删旧 chunks]
    E --> F[chunker: 标题树+滑窗]
    F --> G{skipEnrich?}
    G -->|否| H[enricher: LLM 摘要/关键词/FAQ]
    G -->|是| I[embedding + upsert]
    H --> I
    I --> J[(Qdrant kbId 集合)]
```

### 4.2 retrieve（含 rerank，图内 retrieve 节点调用）

```mermaid
flowchart TD
    Q[rewritten queries] --> ED[embedding dense]
    Q --> BM[Qdrant BM25 sparse]
    ED --> SD[dense search]
    BM --> SB[sparse search]
    SD --> RRF[RRF k=60]
    SB --> RRF
    RRF --> CE[硅基流动 rerank]
    CE --> TOP[top KB_RERANK_TOPK]
    TOP --> CK{top1 >= MIN_SCORE?}
    CK -->|否| FB[llmFallback: reject/clarify/retry_wider]
    CK -->|是| OUT[RetrievedChunk[]]
```

### 4.3 citation

```mermaid
flowchart TD
    GEN[generate: LLM 带 n 引用] --> PARSE[validateCitations]
    PARSE --> CV{引用 ∈ context?}
    CV -->|否, 未超重试| FIX[HumanMessage 纠错 prompt]
    FIX --> GEN
    CV -->|否, 超限| FAIL[AIMessage 失败提示]
    CV -->|是| OK[AIMessage + kb_citations event]
```

### 4.4 kbGraph（实际节点）

```mermaid
flowchart TD
    S([START]) --> RW[rewrite: queryRewrite fetch]
    RW --> RET[retrieve: retrieveAndRerank × N 查询]
    RET -->|routeRejected| E1([END 拒答/未找到])
    RET -->|有 chunks| GEN[generate: ChatOpenAI 流式]
    GEN --> CV{引文校验}
    CV -->|重试| GEN
    CV -->|通过/失败| E2([END])
```

> 用户通过 Copilot 选择 `kb` agent 进入此图，无图内 `route` 分支。

---

## 五、端到端时序（Copilot kb agent）

```mermaid
sequenceDiagram
    autonumber
    participant U as Client(CopilotKit)
    participant S as Server(/copilotkit)
    participant G as kbGraph
    participant RW as queryRewrite(fetch)
    participant RR as retrieveAndRerank
    participant E as 硅基流动 Embedding/Rerank
    participant Q as Qdrant
    participant L as ChatOpenAI(generate)

    U->>S: agent kb run + state.kbId
    S->>G: streamEvents v3 + configurable.kbId
    G->>RW: rewrite
    RW-->>G: ≤2 条查询（含原问）
    loop 每条查询
        G->>RR: retrieveAndRerank(kbId, query)
        RR->>E: embed + rerank
        RR->>Q: dense + BM25
        RR-->>G: chunks / fallback
    end
    alt 无结果 / clarify
        G-->>S: AIMessage（拒答文案）
        S-->>U: 流式文本
    else 有 chunks
        G->>L: generate(stream)
        loop text-delta
            L-->>G: TEXT_MESSAGE_*
            G-->>S: aguiEvents
            S-->>U: CopilotChat 渲染
        end
        G->>G: validateCitations
        G-->>S: CUSTOM kb_citations
        Note over U: 前端暂未消费引文事件
    end
```

---

## 六、关键设计点

1. **查询改写**（`queryRewrite.ts`）：`chatCompletionJson` + fetch；最多 2 条；**始终保留原问**；禁止臆造用户未提及的实体/场景。
2. **多路召回 RRF**：dense + Qdrant BM25；`SparseProvider` 可插拔，`BgeM3SparseProvider` 未实现。
3. **引文**：生成要求 `[n]`；`validateCitations` 工程校验；成功时 writer 发 `kb_citations`（协议见 `packages/protocol/src/kb.ts`）。
4. **动态多库**：`configurable.kbId` / agent `state.kbId` 选 Qdrant collection；前端目前固定 `kb_default`。
5. **增量 hash-rebuild**：`ingest/pipeline.ts`。
6. **LLM 分工**：retrieve 辅助（rewrite、fallback）→ **fetch**；enricher、generate → **LangChain ChatOpenAI**。

---

## 七、环境变量与依赖

`packages/env/src/schema.ts`：

| 变量 | 默认 |
|------|------|
| `QDRANT_URL` | `http://localhost:6333` |
| `SILICONFLOW_API_KEY` | optional |
| `SILICONFLOW_BASE_URL` | `https://api.siliconflow.cn` |
| `KB_EMBEDDING_MODEL` | `BAAI/bge-m3` |
| `KB_RERANK_MODEL` | `BAAI/bge-reranker-v2-m3` |
| `KB_MARKITDOWN_URL` | `http://localhost:8200` |
| `KB_COLLECTION` | `kb_default` |
| `KB_RECALL_K` | `20` |
| `KB_RERANK_TOPK` | `5` |
| `KB_RERANK_MIN_SCORE` | `0.3` |

另需 `OPENAI_*`（generate / enricher）。compose 端口：`QDRANT_API_PORT`、`KB_MARKITDOWN_PORT`（根 `.env.example`）。

**workspace**：`@agent/kb`、`@agent/protocol`（`KbCitation`）、`packages/graph` 依赖 `@agent/kb`。

---

## 八、DevOps 与验收

### 本地验证（推荐顺序）

```bash
pnpm devops infra up kb      # Qdrant + markitdown
pnpm devops e2e seed         # fixtures/e2e-policy.md → kb_default
pnpm devops e2e kb           # packages/kb 集成测试（E2E=1）
pnpm dev                       # 另开终端：server + client
pnpm devops e2e agent          # CopilotKit SSE 全链路
```

E2E 账号（`pnpm devops e2e auth`）：`agent-e2e@cursor.local` / `agent-e2e-pass`。

### 测试覆盖

| 文件 | 说明 |
|------|------|
| `packages/kb/src/ingest/chunker.test.ts` | cleaner + chunker 单元 |
| `packages/kb/src/retrieve/citation.test.ts` | 引文 + RRF |
| `packages/kb/src/e2e.test.ts` | infra 健康、ingest、hybrid、rerank |
| `packages/kb/src/seed.test.ts` | 幂等种子 |
| `packages/graph/src/kbGraph.test.ts` | 空检索有回复、第二轮命中、无重复 TEXT_MESSAGE_START |

### 代码门禁

完成改动后（见根目录 `AGENTS.md`）：

```bash
pnpm run lint    # 0 error
pnpm tc          # 0 error
```

### 已验收能力

- infra 两容器健康；硅基流动 embedding 1024 维、rerank 打分
- 文档导入 → hash 增量 → 混合召回 → rerank → 带引文生成（后端）
- 编造引用被 `validateCitations` 拦截或重试
- Copilot `kb` agent 流式返回答案；`e2e agent` 可问「怎么开电子发票」

### 待完成

- 前端引文 UI（消费 `kb_citations`）
- P8：导出、meta 管理、rerank 调试 API
- 多库选择 UI；可选：将 `routeIntent` 接入图或删除死代码
