---
topic: 阶段 2：RAG、上下文工程、Harness 与 Java 落地（Stage 2–5）
status: 待开始
start_date: 2026-12-10
moc: "[[Java AI 工程化 MOC]]"
tags:
  - learning/planned
  - ai/java
  - ai/rag
  - ai/agent
---

# 📚 专题：阶段 2 — RAG、Harness、协议与 Java 落地（Stage 2–5）

> 对标 AgentGuide 的 **Stage 2（Tool/RAG/Memory）→ Stage 3（Agent Harness）→ Stage 4（Multi-Agent 协调）→ Stage 5（Skills/MCP）**，并用你的 **Java（Spring AI / LangChain4j）** 技术栈做企业级工程化实现。

## 🎯 学习目标
- 吃透 **Advanced RAG 全链路**（复杂文档解析、Chunking、BM25+向量混合检索、Rerank、引用溯源与 Milvus/PGVector）
- 吃透 **Agent Harness 七层模型** 与 **12-Factor Agent**，理解状态持久化、权限门控、上下文压缩与 Memory 分层
- 掌握 **MCP（Model Context Protocol）** 与 **Skills** 封装，能用 **Spring AI / Spring AI Alibaba / LangChain4j** 把公司内部业务接口接入 Agent

## 📦 关联原始资料（均已拉取至本地）
- [[03_Library/AgentGuide/docs/02-tech-stack/20-rag-full-pipeline|20-rag-full-pipeline：RAG 全链路指南]]
- [[03_Library/AgentGuide/docs/02-tech-stack/11-context-engineering-practices|11-context-engineering-practices]] ｜ [[03_Library/AgentGuide/docs/02-tech-stack/18-context-engineering-guide|18-context-engineering-guide]]
- [[03_Library/AgentGuide/docs/02-tech-stack/15-agent-memory|15-agent-memory：Agent Memory 系统完整指南]]
- [[03_Library/AgentGuide/docs/02-tech-stack/12-factor-agent-architecture|12-factor-agent-architecture]] ｜ [[03_Library/AgentGuide/docs/02-tech-stack/27-agent-harness-engineering|27-Agent Harness 七层工程模型]]
- [[03_Library/AgentGuide/docs/02-tech-stack/10-mcp-protocol|10-mcp-protocol：MCP 协议详解]]
- [[资料_GitHub精选AI与Agent开源教程清单]]（Spring AI / Spring AI Alibaba / LangChain4j / MCP Java SDK）

## ✅ 模块进度与产出笔记
- [ ] **模块 2.1（Advanced RAG）**：实现文档加载 → 切分 → 混合检索（BM25 + 向量）→ Rerank → 带引用溯源回答 → 产出 `Advanced RAG 混合检索与重排`（待建）
- [ ] **模块 2.2（Memory 与上下文压缩）**：实现会话 `thread_id` 隔离、短期摘要压缩与长期记忆存储 → 产出 `Agent Memory 分层设计`（待建）
- [ ] **模块 2.3（Agent Harness 与 12-Factor）**：对照七层模型，设计权限确认（HITL）、会话恢复与上下文防污染机制 → 产出 `Agent Harness 七层架构`（待建）
- [ ] **模块 2.4（Multi-Agent 协调边界）**：掌握 Supervisor / Graph 状态流，明确“何时单 Agent 优于多 Agent” → 产出 `Multi-Agent 协调模式与边界`（待建）
- [ ] **模块 2.5（Skills + MCP + Java 落地）**：用 **Spring AI / LangChain4j** + **MCP Java SDK** 封装业务工具，并写 1 个可复用 Skill → 产出 `MCP 协议与 Java 落地实践`（待建）

## 🧪 关联实战代码
- `04_Labs/stage2-spring-ai-rag/`
- `04_Labs/stage2-mcp-server-java/`

## 💡 学习过程随记
- 判断多 Agent 的黄金准则（摘自 AgentGuide）：**子任务间需要频繁交换中间状态，优先单 Agent；子任务可独立完成、最后只汇总结果，才考虑 Multi-Agent。**
