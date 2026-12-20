---
type: GitHub 开源仓库精选清单
author: 微软 / Anthropic / OpenAI / Spring / Datawhale 等官方社区
url: https://github.com/
tags:
  - library/reference
  - ai/agent
  - ai/java
created: 2026-12-09
---

# 原始资料：GitHub 精选 AI 与 Agent 开源教程清单

> 本文件夹（`03_Library`）只存**外部链接、官方仓库与原文摘录**，不混写个人原子笔记。
> **使用铁律**：一次只选 **1 个主线仓库** Clone 下来跑通并魔改，其余当作字典按需查阅，拒绝“Star 收藏焦虑”。

---

## 一、系统入门：打通 Agent 底层原理（二选一为主线）
- **Datawhale《从零开始构建智能体》（中文首选）**：https://github.com/datawhalechina/hello-agents
  - 特点：绕过拖拉拽可视化平台，从零手写 AI-Native Agent，覆盖 ReAct、工具调用、记忆与多智能体。
- **Microsoft AI Agents for Beginners（英文官方课）**：https://github.com/microsoft/ai-agents-for-beginners
  - 特点：分章节系统讲解 Agent 设计模式、Tool Use、Agentic RAG、规划、多智能体与生产化。

## 二、大厂官方最佳实践（当核心范式字典精读）
- **Anthropic Cookbook**：https://github.com/anthropics/anthropic-cookbook
  - 重点看：`patterns/agents`、Tool Use、RAG 与 Evals 范例，几乎不依赖厚重框架，直击本质。
- **OpenAI Cookbook**：https://github.com/openai/openai-cookbook
  - 重点看：Structured Outputs、Function Calling、检索优化与评测实践。

## 三、Java 生态实战与企业落地（Java 后端主场）
- **Microsoft Spring AI for Beginners**：https://github.com/microsoft/Spring-AI-for-Beginners
- **Spring AI 官方示例库**：https://github.com/spring-projects/spring-ai-examples
- **Spring AI Alibaba 主库 & 示例**：
  - 主库：https://github.com/alibaba/spring-ai-alibaba
  - 示例：https://github.com/spring-ai-alibaba/examples
- **LangChain4j 官方示例库**：https://github.com/langchain4j/langchain4j-examples
  - 特点：示例非常精简独立，覆盖对话记忆、RAG、工具调用与 MCP，极适合对照魔改。

## 四、标准协议与生产可观测性（阶段 2~3 查阅）
- **MCP 官方 Java SDK**：https://github.com/modelcontextprotocol/java-sdk
- **MCP 官方 Reference Servers**：https://github.com/modelcontextprotocol/servers
- **Langfuse 官方示例（含 Spring AI + OpenTelemetry 追踪 Demo）**：https://github.com/langfuse/langfuse-examples

---

## 已提炼出的原子笔记
- [[Tool Calling（工具调用）]]
- [[ReAct 与 Agent Loop]]
