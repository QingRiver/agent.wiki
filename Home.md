# Agent Wiki

本仓库技术文档索引。草稿见 `draft/`（未纳入版本管理）。

## AG-UI

| 文档 | 内容 |
|------|------|
| [LangGraph-AGUI-事件映射.md](./LangGraph-AGUI-事件映射.md) | v3 `ProtocolEvent` 映射、`AguiTransformer`、扩展通道、Server 消费 |
| [LangGraph-AGUI-人在回路.md](./LangGraph-AGUI-人在回路.md) | `interrupt()`、审批 UI、resume 全链路 |

## CLI

| 文档 | 内容 |
|------|------|
| [CLI-交互实现.md](./CLI-交互实现.md) | 终端三区布局、Markdown 流式渲染、历史冻结、HITL 与消息队列 |

## Client

| 文档 | 内容 |
|------|------|
| [文本编辑器.md](./文本编辑器.md) | AI 修订编辑器：Yjs 正文、流式 MR、润色时序、接受/拒绝 |

## Agent 架构

| 文档 | 内容 |
|------|------|
| [ReAct.md](./ReAct.md) | Tool Call 与 ReAct 原理；LangGraph weather 图实现；CLI `agentLoop` Effect 循环 |

## 参考指南

| 文档 | 内容 |
|------|------|
| [LangGraph-RAG.md](./LangGraph-RAG.md) | LangGraph.js 召回 + 重排 + 生成（RAG）完整示例 |
| [Langgraph-FileReader.md](./Langgraph-FileReader.md) | MCP 文件系统 + `createReactAgent` 集成示例 |
