---
topic: 阶段 1：First 7 Days 与最小 Agent Loop（Stage 0–1）
status: 进行中
start_date: 2026-12-10
moc: "[[AI Agent MOC]]"
tags:
  - learning/active
  - ai/agent
---

# 📚 专题：阶段 1 — First 7 Days 与最小 Agent Loop（Stage 0–1）

> 直接承接 AgentGuide 的 [[03_Library/AgentGuide/docs/00-getting-started/02-first-7-days|First 7 Days]] 与 [[03_Library/AgentGuide/docs/05-roadmaps/agent-job-ready-roadmap-2026|Stage 0–1]]。
> **核心目标**：拒绝空看文档，7 天内不依赖重型框架，手写出一套带 **工具边界、分层上下文、Trace 日志、20 条评测集** 的最小可运行 Agent 骨架。

## 📦 关联原始资料（均已拉取至本地）
- [[资料_AgentGuide仓库解读与学习导航]]
- [[03_Library/AgentGuide/docs/00-getting-started/01-agent-map|01-agent-map：5 个概念 + 7 个核心模块]]
- [[03_Library/AgentGuide/docs/00-getting-started/02-first-7-days|02-first-7-days：前 7 天每日执行清单]]
- [[03_Library/AgentGuide/examples/minimal-agent-loop|minimal-agent-loop：最小循环与 4 个工程边界]]
- [[03_Library/AgentGuide/docs/01-theory/04-react-framework|04-react-framework：手撕 ReAct 框架]]

## ✅ 7 天打卡进度与产出笔记
- [x] **预备知识**：理解 Tool Calling 协议与 ReAct 核心循环 → 已产出 [[Tool Calling（工具调用）]]、[[ReAct 与 Agent Loop]]
- [ ] **Day 1（建立边界）**：精读 `01-agent-map.md`，画清 Chatbot / Workflow / Agent / Multi-Agent 边界，写清“什么时候不该用 Agent” → 产出 `Workflow vs Agent 选型边界`（待建）
- [ ] **Day 2（手写最小 Loop）**：参照 `minimal-agent-loop.md`，在 `04_Labs/stage1-minimal-agent/` 手写 50–150 行 Agent Loop（接入 2 个本地工具、限制 `max_steps=5`、每步写 JSONL Trace）
- [ ] **Day 3（模型友好型工具设计）**：补齐工具名称、使用场景、JSON Schema、结构化错误返回（`ok/error/retryable/hint`）、超时重试与高危工具 `requires_confirmation` → 产出 `Structured Outputs 与工具 Schema 设计`（待建）
- [ ] **Day 4（上下文工程初体验）**：把输入拆成 5 层（`System / Task / Memory / Retrieved Evidence / Recent Trace`），实现 `ContextBuilder` 并对长工具输出做截断摘要 → 产出 `Context Engineering 基础分层`（待建）
- [ ] **Day 5（最小评测集）**：编写 20 条 Eval Case（10 正常 + 5 边界 + 5 安全/失败），统计通过率、平均步数与失败归因
- [ ] **Day 6（项目化包装）**：补全 `README.md`、`eval_report.md`、`demo_script.md`，确保别人 Clone 就能一键跑通
- [ ] **Day 7（复盘与三维表达）**：按 AgentGuide 的“架构 + 业务 + 结果”三维模板做一次阶段复盘

## 🧪 关联实战代码
- `04_Labs/stage1-minimal-agent/`（可选 Python 快速复刻或直接用 Java 原生 HttpClient/OpenAI SDK 实现）

## 💡 学习过程随记
- AgentGuide 一针见血的一句话：**“没有 eval 的 Agent 是 demo；没有权限边界的 Agent 是风险源；没有 trace 的 Agent 很难调试。”** 阶段 1 就要把这三个好习惯焊死在代码里。
