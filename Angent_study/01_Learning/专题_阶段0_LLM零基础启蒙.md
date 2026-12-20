---
topic: 阶段 0：LLM 零基础启蒙（去黑箱扫盲）
status: 进行中
start_date: 2026-12-10
moc: "[[LLM 基础原理 MOC]]"
tags:
  - learning/active
  - ai/llm
---

# 📚 专题：阶段 0 — LLM 零基础启蒙（5–7 天破冰计划）

> **前置目标**：在动手写 Agent 之前，花 **5–7 天**把“大语言模型到底是什么、怎么吐字的、为什么会有上下文窗口和幻觉、Embedding 和向量库干嘛的”彻底搞明白。
> **防走偏铁律**：你的目标是 **AI 应用 / Agent 开发工程师**，本阶段要求 **“看懂直觉和工程影响，不死磕线性代数与反向传播推导”**！

## 🎯 验收标准（读完你能用自己的话回答这 5 个问题）
1. 为什么说大模型的本质是 **Next Token Prediction（预测下一个 Token）**？这如何导致了“幻觉”和“上下文窗口限制”？
2. 什么是 **Token**？中文和英文的 Token 消耗为什么不同？`Temperature`、`Top-p` 调高调低有什么实际效果？
3. **Pretrain（预训练）、SFT（有监督微调）、RLHF/DPO（对齐）** 三个阶段分别赋予了模型什么能力？
4. **Embedding（向量化）** 是什么？为什么两段字面不同的话算出来的向量距离很近？
5. **Encoder-Only（如 BERT / Embedding 模型）** 和 **Decoder-Only（如 DeepSeek / GPT / Qwen）** 各自最适合干什么？

## 📦 关联本地原始资料
- [[资料_LLM基础双教材导航（llm-universe与happy-llm）]]

## ✅ 5–7 天精读与笔记产出清单
- [x] **启蒙总览**：先读完这张入库速查卡片，建立三阶段训练与 Next Token 直觉 → 已产出 [[LLM 工作原理与三阶段训练]]
- [ ] **Day 1（建立应用全景）**：读 [[03_Library/llm-universe/docs/C1/C1|llm-universe C1]] + [[03_Library/llm-universe/docs/C2/C2|C2（API 与 Prompt 基础）]] → 产出 `Token 与 LLM API 核心参数`（待建）
- [ ] **Day 2（理解语义向量）**：读 [[03_Library/llm-universe/docs/C3/C3|llm-universe C3（词向量与向量库）]] + [[03_Library/happy-llm/docs/chapter1/第一章 NLP基础概念|happy-llm 第 1 章]] → 产出 `Embedding 词向量与语义相似度`（待建）
- [ ] **Day 3–4（看懂 Transformer 直觉）**：读 [[03_Library/happy-llm/docs/chapter2/第二章 Transformer架构|happy-llm 第 2 章（跳过复杂公式，重点看 Self-Attention 原理图）]] + [[03_Library/happy-llm/docs/chapter3/第三章 预训练语言模型|第 3 章（三大架构对比）]] → 产出 `Transformer 与 Decoder-Only 架构直觉`（待建）
- [ ] **Day 5（大模型炼成与吐字机制）**：读 [[03_Library/happy-llm/docs/chapter4/第四章 大语言模型|happy-llm 第 4 章]] + [[03_Library/happy-llm/Extra-Chapter/generation-method/readme|Token 生成解码方式番外]] → 补充完善 [[LLM 工作原理与三阶段训练]]
- [ ] **Day 6（实战破冰）**：注册一个大模型 API Key（如 DeepSeek / 通义千问），用最简单的代码发一次请求，亲自调不同的 `temperature`（0.0 vs 1.2）观察输出差异
- [ ] **Day 7（无缝衔接 Agent）**：完成 5 个验收问题自测 → 正式切入 [[专题_阶段1_手写原生Agent]]！

## 💡 学习过程随记
- 遇到 `happy-llm` 第 2 章里的矩阵公式、PyTorch `nn.Module` 实现卡住时，**直接跳过代码和推导，只看文字直觉和配图**；等以后真需要微调或转算法时再回头深挖。
