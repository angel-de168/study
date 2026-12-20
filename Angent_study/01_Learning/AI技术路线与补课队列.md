---
updated: 2026-12-10
tags:
  - learning/backlog
---

# 🔥 AI 技术路线与补课队列（LLM 启蒙 → AgentGuide 开发路线）

> **完整主路线**：**阶段 0（`llm-universe` + `happy-llm` 去黑箱扫盲，5–7 天）** → **阶段 1–3（[[资料_AgentGuide仓库解读与学习导航|AgentGuide]] `First 7 Days` + `2026 求职通关路线 Stage 0–8` + Java 工程落地）**。
> **防焦虑原则**：
> 1. **只走开发工程线**：`happy-llm` 只看第 1–4 章 + Token 生成番外，`AgentGuide` 只看开发工程线，果断跳过 SFT/GRPO/VLA/算法论文线；
> 2. **每周 WIP ≤ 2**，先花 5–7 天把 LLM 基础扫盲打牢，再无缝切入 Agent 实战；
> 3. **检验标准**：每个阶段必须产出 **可运行代码（`04_Labs/`）+ 原子笔记（`02_Knowledge/Notes/`）**。

---

## 🗺️ 全景补课队列（阶段 0 – 阶段 3）

| 阶段 | 教材依据 | 核心知识点与工程交付物 | 所属领域（MOC） | 优先级 | 状态 | 关联专题 / 笔记 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **阶段 0（5–7 天）** | **`llm-universe` C1–C3 + `happy-llm` Ch1–Ch4** | 零基础破冰：Token、API 参数（Temperature/Top-p）、Embedding 词向量、Transformer 直觉、Decoder-Only、Pretrain/SFT/对齐与幻觉成因 | [[LLM 基础原理 MOC]] | **P0 当前最优先** | **进行中** | [[专题_阶段0_LLM零基础启蒙]]、[[LLM 工作原理与三阶段训练]] |
| **阶段 1（第 2 周）** | **AgentGuide First 7 Days + Stage 0–1** | 区分 5 大概念、手写最小 Agent Loop（最大步数/工具白名单/可读错误/JSONL Trace）、分层 Context Builder、20 条最小 Eval | [[AI Agent MOC]] | P0 核心基石 | 待衔接 | [[专题_阶段1_手写原生Agent]]、[[Tool Calling（工具调用）]]、[[ReAct 与 Agent Loop]] |
| **阶段 2A** | **AgentGuide Stage 2：Tool / RAG / Memory** | Advanced RAG（文档解析、Chunking、BM25+向量混合检索、Rerank、引用溯源）+ 短期/长期 Memory + 工具注册表 | [[AI Agent MOC]] | P0 企业刚需 | 待开始 | [[专题_阶段2_Java生态与RAG落地]] |
| **阶段 2B** | **AgentGuide Stage 3：Agent Harness** | 研读 Agent Harness 七层模型（L1–L7）与 12-Factor Agent：状态持久化、权限门控（HITL）、上下文压缩、Trace 回放 | [[AI Agent MOC]] | P0 核心差异化 | 待开始 | [[专题_阶段2_Java生态与RAG落地]] |
| **阶段 2C** | **AgentGuide Stage 4–5 + Java 生态** | Multi-Agent 协调边界、**Skills 封装、MCP 协议**；用 **Spring AI / LangChain4j + MCP Java SDK** 落地后端服务 | [[Java AI 工程化 MOC]] | P0 Java 主场 | 待开始 | [[专题_阶段2_Java生态与RAG落地]] |
| **阶段 3A** | **AgentGuide Stage 6（选修）** | Playwright / Browser-Use 网页自动化、DOM/截图 Trace、安全边界 | [[AI Agent MOC]] | P2 拓展选修 | 待开始 | - |
| **阶段 3B** | **AgentGuide Stage 7：Eval / Observability / Safety** | 三层评测（Component / Trajectory / E2E）、Promptfoo/DeepEval/RAGAs、OpenTelemetry + Langfuse + Prometheus 监控、Redis 缓存与安全护栏 | [[Java AI 工程化 MOC]] | P0 生产护城河 | 待开始 | [[专题_阶段3_评测可观测与项目交付]] |
| **阶段 3C** | **AgentGuide Stage 8：Ship 简历级项目 & 面试** | 交付 1–2 个可 Clone 运行、带 20+ Eval 报告、Docker 部署的真实项目，用“架构/业务/结果”三维写简历 + 刷开发岗面试题 | [[Java AI 工程化 MOC]] | P0 拿结果 | 待开始 | [[专题_阶段3_评测可观测与项目交付]] |

---

## 🎯 本周聚焦（WIP ≤ 2：先把 LLM 零基础打透！）
- [ ] **完成 [[专题_阶段0_LLM零基础启蒙]] Day 1–Day 3**：读完 `llm-universe` C1–C3 + `happy-llm` 第 1–2 章（看懂概念直觉，跳过数学推导），产出 `Token 与 API 参数` 和 `Embedding 词向量` 2 篇原子笔记
- [ ] **完成 Day 5–Day 6**：读完 `happy-llm` 第 3–4 章 + Token 解码番外，调通你的第一个大模型 API 请求并实测不同 `temperature` 效果
