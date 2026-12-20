---
aliases:
  - Java AI地图
  - Spring AI MOC
  - Java Agent工程化MOC
tags:
  - moc
  - ai/java
---

# 🗺️ Java AI 工程化 MOC（主题地图）

> [!abstract] 导航说明
> 专为 Java 后端视角整理：聚焦如何将大模型与 Agent 能力稳定集成到 Spring Boot / 微服务生产环境中。

## 1. Java AI 主流开发框架
- Spring AI 核心抽象（`ChatClient`、`Advisor`、Tool Callback）（待补充）
- Spring AI Alibaba 与 Graph 工作流编排（待补充）
- LangChain4j 声明式 `AiServices` 与内存/RAG 集成（待补充）

## 2. 后端协议与系统集成
- LLM 流式响应（SSE / WebFlux）与长连接超时处理（待补充）
- MCP Java SDK（把现有业务接口封装成标准 MCP Server）（待补充）
- 向量存储选型（PGVector / Elasticsearch / Milvus）（待补充）

## 3. 生产级稳定性与可观测性
- OpenTelemetry + Langfuse 接入 Spring AI 全链路追踪（待补充）
- 大模型 API 容错设计（超时重试、限流、熔断与多模型降级路由）（待补充）
- 成本控制（语义缓存、Prompt Caching、大小模型分流）（待补充）

---

## 🔗 关联学习专题与原始资料
- 规划中：[[专题_阶段2_Java生态与RAG落地]] ｜ [[专题_阶段3_评测可观测与项目交付]]
- 跨领域总图：[[AI Agent MOC]]
- 原始资料：[[资料_AgentGuide仓库解读与学习导航]] ｜ [[资料_GitHub精选AI与Agent开源教程清单]]
