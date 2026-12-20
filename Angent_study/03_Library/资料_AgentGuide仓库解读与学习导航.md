---
type: GitHub 开源仓库深度拆解
author: adongwanai
url: https://github.com/adongwanai/AgentGuide
tags:
  - library/reference
  - ai/agent
  - ai/roadmap
created: 2026-12-10
---

# 原始资料：AgentGuide 仓库解读与学习导航

> 本地仓库路径：`03_Library/AgentGuide/`
> 核心思想：**`Agent = Harness + Model`**，**`Agent 开发的本质 = 上下文工程（Context Engineering）`**。
> 定位：对标 `JavaGuide` 的 AI Agent 开源全栈指南，围绕 **“做得出、跑得稳、测得准、讲得清”** 组织。

---

## 一、仓库结构速览（哪些必读，哪些直接跳过）

| 仓库目录 | 核心内容 | 对“初级 Java 开发转 AI 工程”的建议 |
| :--- | :--- | :--- |
| `docs/00-getting-started/` | Agent 地图 + **First 7 Days 执行清单** | ⭐⭐⭐ **立刻精读**（第 1 周照着做完） |
| `docs/05-roadmaps/` | 开发岗 8 周路线 + **2026 求职通关路线（Stage 0–8）** | ⭐⭐⭐ **作为主路线图**（跳过算法岗/VLA 路线） |
| `docs/02-tech-stack/` | 上下文工程、Harness 七层、12-Factor Agent、Memory、RAG、MCP、Sandbox、Eval | ⭐⭐⭐ **全仓最硬核精华，按阶段精读**（跳过 SFT/RL/后训练） |
| `docs/03-practice/` | 高可用 RAG、安全防护、项目落地与生产挑战 | ⭐⭐⭐ **阶段 2–3 必读**（极贴合后端工程化） |
| `examples/` & `projects/` | 最小 Agent Loop 模板 + Paper/Travel/Web 三个项目蓝图 | ⭐⭐⭐ **照着在 `04_Labs/` 手敲** |
| `docs/01-theory/` | ReAct、CoT、评测指标、主流模型系列 | ⭐⭐ **按需查阅**（重点读 ReAct、CoT、评测指标） |
| `docs/04-interview/` | 开发岗专项题库、Interview Playbooks、简历与 STAR 表达 | ⭐⭐ **项目做完后冲刺复习用** |
| `docs/06-research-frontiers/` & `apps/` & `resources/` | 前沿科研、论文汇总、内置 Web 题库应用 | ⏭️ **现阶段直接跳过**，防分心 |

---

## 二、高价值必读文档直达（Obsidian 内点击即读）

### 起步必读（Day 1 – Day 7）
- [[03_Library/AgentGuide/docs/00-getting-started/01-agent-map|01-agent-map：Agent 学习地图（5 概念 + 7 模块）]]
- [[03_Library/AgentGuide/docs/00-getting-started/02-first-7-days|02-first-7-days：前 7 天最小 Agent 执行清单]]
- [[03_Library/AgentGuide/examples/minimal-agent-loop|minimal-agent-loop：最小 Agent Loop 与 4 个工程边界]]

### 核心路线图
- [[03_Library/AgentGuide/docs/05-roadmaps/agent-job-ready-roadmap-2026|2026 Agent 求职通关路线（Stage 0 – Stage 8 主干）]]
- [[03_Library/AgentGuide/docs/05-roadmaps/learning-roadmap-development|AI Agent 开发工程师 8 周工程落地版（配套部署/监控/RAG）]]

### 核心技术栈（按阶段精读）
- **上下文工程**：[[03_Library/AgentGuide/docs/02-tech-stack/11-context-engineering-practices|11-上下文工程实践]] ｜ [[03_Library/AgentGuide/docs/02-tech-stack/18-context-engineering-guide|18-上下文工程完全指南]]
- **Agent Harness 与架构**：[[03_Library/AgentGuide/docs/02-tech-stack/12-factor-agent-architecture|12-Factor Agent 架构]] ｜ [[03_Library/AgentGuide/docs/02-tech-stack/27-agent-harness-engineering|27-Agent Harness 七层工程模型]]
- **Memory & MCP & RAG**：[[03_Library/AgentGuide/docs/02-tech-stack/15-agent-memory|15-Agent Memory 系统]] ｜ [[03_Library/AgentGuide/docs/02-tech-stack/10-mcp-protocol|10-MCP 协议详解]] ｜ [[03_Library/AgentGuide/docs/02-tech-stack/20-rag-full-pipeline|20-RAG 全链路指南]]
- **安全、沙箱与评测**：[[03_Library/AgentGuide/docs/02-tech-stack/24-agent-sandbox-guide|24-Agent Sandbox 指南]] ｜ [[03_Library/AgentGuide/docs/02-tech-stack/26-agent-evaluation-harness-guide|26-Evaluation Harness 完全指南]] ｜ [[03_Library/AgentGuide/docs/03-practice/03-agent-security|03-Agent 安全防护]]
- **项目落地与简历**：[[03_Library/AgentGuide/docs/03-practice/05-ship-agent-project|05-如何落地可写进简历的 Agent 项目]] ｜ [[03_Library/AgentGuide/docs/04-interview/06-development-specialized|06-开发岗专项面试]]

---

## 三、结合你“初级 Java 开发”背景的适配策略
1. **`AgentGuide` 代码示例以 Python 为主，但理念 100% 语言无关**：用 Python 快速理解原型和跑通 `First 7 Days`（或直接用 Java 复刻），到企业级工程落地时，把它的 **Harness 七层 / Context / RAG / MCP / Trace** 思路直接映射到 **Spring AI / LangChain4j / Spring Boot + Redis + Docker**。
2. **用“三维产出”验证每一阶段**：AgentGuide 强调“做不出可评测系统 = 没学会”，每个阶段结束都要产出：**可运行代码（`04_Labs/`）+ 20 条 Eval 评测用例 + 原子笔记（`02_Knowledge/Notes/`）**。

---

## 已提炼出的原子笔记
- [[Tool Calling（工具调用）]]
- [[ReAct 与 Agent Loop]]
