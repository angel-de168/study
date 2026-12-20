---
aliases:
  - Agent知识地图
  - AI Agent MOC
  - 智能体架构MOC
tags:
  - moc
  - ai/agent
---

# 🗺️ AI Agent MOC（主题地图）

> [!abstract] 导航说明
> 融合 AgentGuide **“Agent = Harness + Model”** 与 **7 大核心模块（Goal / State / Context / Tools / Loop / Guardrails / Eval）** 脉络。忘了概念具体叫什么时，直接按本页定位。

## 1. 核心原语与 Agent Loop（阶段 1 / First 7 Days）
- [[Tool Calling（工具调用）]] — 让大模型输出标准化“方法调用指令”，打通外部系统与代码执行
- [[ReAct 与 Agent Loop]] — Agent 自主推理的核心循环：`思考 → 调工具 → 观察结果 → 再决策`（含 4 大工程边界）
- Workflow vs Agent 选型边界（待补充）
- Structured Outputs 与工具 Schema 设计（待补充）

## 2. 上下文工程、RAG 与 Agent Harness（阶段 2）
- Context Engineering 基础分层（System / Task / Memory / Evidence / Trace）（待补充）
- Advanced RAG 混合检索与重排（文档解析、Chunking、BM25+向量、Rerank、引用溯源）（待补充）
- Agent Memory 分层设计（短期滑动窗口/摘要 + 长期持久化）（待补充）
- Agent Harness 七层架构与 12-Factor Agent（待补充）
- Multi-Agent 协调模式与边界（单 Agent vs Supervisor/Graph）（待补充）

## 3. 协议标准、评测与安全（阶段 2–3）
- MCP（Model Context Protocol）与 Skills 能力封装（待补充）
- Agent 三层评测体系（Component / Trajectory / End-to-end Eval）（待补充）
- Agent 安全护栏与权限设计（Prompt 注入防护、Sandbox、HITL 人工确认）（待补充）

---

## 🔗 关联学习专题与原始资料
- 正在学：[[专题_阶段1_手写原生Agent]]
- 后续专题：[[专题_阶段2_Java生态与RAG落地]] ｜ [[专题_阶段3_评测可观测与项目交付]]
- 核心本地教材：[[资料_AgentGuide仓库解读与学习导航]]
- 外部仓库索引：[[资料_GitHub精选AI与Agent开源教程清单]]
