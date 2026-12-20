---
type: GitHub 开源教程双教材导航
author: Datawhale 社区
url: https://github.com/datawhalechina/happy-llm
tags:
  - library/reference
  - ai/llm
created: 2026-12-10
---

# 原始资料：LLM 零基础双教材导航（llm-universe + happy-llm）

> 本地路径：`03_Library/llm-universe/` ｜ `03_Library/happy-llm/`
> **黄金组合用法**：
> - 先看 **`llm-universe`（C1–C3）** 建立“大模型怎么用”的整体应用直觉（2 天）；
> - 再看 **`happy-llm`（第 1–4 章 + Token 生成番外）** 建立“大模型内部怎么工作”的底层去黑箱认知（4–5 天）；
> - **切忌陷入算法深坑**：`happy-llm` 的第 5、6、8 章属于模型预训练/多卡微调/强化学习算法线，初级 Java 开发现阶段**只了解概念，不配显卡跑训练**，学完第 4 章直接切回 [[资料_AgentGuide仓库解读与学习导航|AgentGuide]] 搞 Agent 实战！

---

## 一、`llm-universe`（《动手学大模型应用开发》）精读清单

> 特点：对零基础最友好，不讲复杂数学，用“个人知识库助手”讲清 LLM、API、Embedding 和 RAG 是怎么串起来的。
> ⚠️ 注意：其 C4/C5 的 LangChain 代码写法偏早期版本，**重点学概念和流程**，写代码以 `AgentGuide` 和新版 SDK / Spring AI 为准。

| 章节      | 本地直达（Obsidian 点击阅读）                  | 核心收获                                               | 建议策略                              |                    |                |
| :------ | :----------------------------------- | :------------------------------------------------- | :-------------------------------- | ------------------ | -------------- |
| 第 1 章   | [[03_Library/llm-universe/docs/C1/C1 | C1：大型语言模型 LLM 介绍]]                                 | 什么是 LLM、什么是 RAG、大模型应用整体流程         | ⭐⭐⭐ **Day 1 必读**   |                |
| 第 2 章   | [[03_Library/llm-universe/docs/C2/C2 | C2：使用 LLM API 开发应用]]                               | 基本概念、API 参数、Prompt Engineering 入门 | ⭐⭐⭐ **Day 1–2 必读** |                |
| 第 3 章   | [[03_Library/llm-universe/docs/C3/C3 | C3：搭建知识库（词向量与向量库）]]                                | 词向量（Embedding）、文档切片、向量相似度搜索直觉     | ⭐⭐⭐ **Day 2 必读**   |                |
| 第 4–5 章 | [[03_Library/llm-universe/docs/C4/C4 | C4：构建 RAG]] ｜ [[03_Library/llm-universe/docs/C5/C5 | C5：评估与优化]]                        | 了解端到端问答与评估思路       | ⭐ 快速浏览即可（代码略旧） |

---

## 二、`happy-llm`（《从零开始构建大模型》）精读与取舍清单

> 特点：非常系统的中文 LLM 原理教程，彻底打破“大模型黑箱”。

| 章节 | 本地直达（Obsidian 点击阅读） | 核心收获 | 对开发岗的建议 |
| :--- | :--- | :--- | :--- |
| 第 1 章 | [[03_Library/happy-llm/docs/chapter1/第一章 NLP基础概念|第一章：NLP 基础概念]] | NLP 是什么、文本如何数字化表示（词向量演进） | ⭐⭐⭐ **必读**（扫盲基础） |
| 第 2 章 | [[03_Library/happy-llm/docs/chapter2/第二章 Transformer架构|第二章：Transformer 架构]] | Self-Attention 注意力机制、多头注意力、位置编码 | ⭐⭐ **读懂直觉与流程图即可**，不必死磕数学公式与 PyTorch 手写 |
| 第 3 章 | [[03_Library/happy-llm/docs/chapter3/第三章 预训练语言模型|第三章：预训练语言模型]] | Encoder-Only（BERT）vs Encoder-Decoder vs Decoder-Only（GPT/Qwen/DeepSeek） | ⭐⭐⭐ **必读**（面试常问架构区别） |
| 第 4 章 | [[03_Library/happy-llm/docs/chapter4/第四章 大语言模型|第四章：大语言模型]] | **Pretrain 预训练 → SFT 指令微调 → RLHF 对齐**、涌现能力与 Scaling Law | ⭐⭐⭐ **全书最核心必读！** |
| 番外篇 | [[03_Library/happy-llm/Extra-Chapter/generation-method/readme|大模型生成 Token 的方式有哪些？]] | Greedy / Beam Search / **Temperature / Top-p / Top-k** 解码采样原理 | ⭐⭐⭐ **调 API 必读！** |
| 第 7 章 | [[03_Library/happy-llm/docs/chapter7/第七章 大模型应用|第七章：大模型应用]] | 模型评测、RAG、Agent 基础（可与 AgentGuide 交叉印证） | ⭐⭐ 阶段 1–2 参考阅读 |
| 第 5、6、8 章 | 第五章（手写 LLaMA2）、第六章（训练实践）、第八章（Agentic-RL） | 模型预训练、LoRA/QLoRA 微调、GRPO 强化学习 | ⏭️ **现阶段跳过**（算法岗方向，日后有微调需求再翻第六章） |

---

## 已提炼出的原子笔记
- [[LLM 工作原理与三阶段训练]]
