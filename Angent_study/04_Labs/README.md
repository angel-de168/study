# 🧪 04_Labs — 实战代码实验室

本目录专门用于存放**亲手敲出来并跑通的 AI / Agent 代码 Demo**，与 Obsidian 笔记分离，贯彻**以项目倒推学习**的原则。

## 推荐子目录规划

- `stage1-minimal-agent/` — 阶段 1：不依赖重型框架，200 行以内手写带 Tool Calling 的 ReAct Agent（Java 或 Python）
- `stage2-spring-ai-rag/` — 阶段 2：基于 Spring AI / LangChain4j 的企业级 RAG + 业务工具调用（可结合本地 MySQL / PGVector）
- `stage2-mcp-server-java/` — 阶段 2：用 MCP Java SDK 把自定义业务接口封装为标准 MCP Server
- `stage3-eval-and-trace/` — 阶段 3：接入 OpenTelemetry + Langfuse 可观测性追踪与自动化 Evals 测试集

> 💡 每次跑通一个实验后，记得回到 `02_Knowledge/Notes/` 沉淀 1~2 篇原子笔记记录核心原理与踩坑点！
