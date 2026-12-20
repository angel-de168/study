---
aliases:
  - LLM知识地图
  - 大语言模型原理MOC
  - 大模型基础MOC
tags:
  - moc
  - ai/llm
---

# 🗺️ LLM 基础原理 MOC（主题地图）

> [!abstract] 导航说明
> 面向“零 LLM 基础的 Java 开发者”：只沉淀对**调用 API、写 Prompt、做 RAG、设计 Agent** 有直接指导意义的底层大模型概念，帮你彻底告别“黑箱感”。

## 1. 大模型核心本质与训练范式
- [[LLM 工作原理与三阶段训练]] — Next Token Prediction、Pretrain/SFT/RLHF 三阶段、幻觉与上下文窗口的底层原因
- Token 与 LLM API 核心参数（Tokenizer、Context Window、`Temperature` / `Top-p` 解码采样）（待补充）

## 2. 架构直觉与语义表示
- Embedding 词向量与语义相似度（文本如何变成高维向量、余弦相似度，RAG 的数学地基）（待补充）
- Transformer 与 Decoder-Only 架构直觉（Self-Attention 为什么导致长上下文算力呈平方增长与注意力衰减）（待补充）
- 普通对话模型 vs 推理模型（Reasoning Model / Long CoT）的选型差异（待补充）

## 3. 工程视角延伸（按需了解）
- 开源模型部署与推理加速基础概念（KV Cache、vLLM、量化 Quantization）（待补充）
- 何时需要微调（SFT / LoRA）vs 何时优先用 Prompt / RAG / Agent（待补充）

---

## 🔗 关联学习专题与原始资料
- 正在学：[[专题_阶段0_LLM零基础启蒙]]
- 下一站：[[AI Agent MOC]] ｜ [[专题_阶段1_手写原生Agent]]
- 本地双教材导航：[[资料_LLM基础双教材导航（llm-universe与happy-llm）]]
