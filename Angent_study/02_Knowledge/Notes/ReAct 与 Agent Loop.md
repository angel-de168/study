---
aliases:
  - ReAct
  - Agent Loop
  - 智能体循环
  - Reasoning and Acting
tags:
  - ai/agent
  - status/🌿待巩固
moc: "[[AI Agent MOC]]"
source: "[[资料_GitHub精选AI与Agent开源教程清单]]"
created: 2026-12-09
---

# ReAct 与 Agent Loop

## ⚡ 一句话速查（TL;DR）
> Agent 并没有神秘魔法，它的本质就是一个由大模型驱动的 `while` 循环（Agent Loop）：不断重复 **思考（Reason）→ 行动/调用工具（Act）→ 观察工具结果（Observe）**，直到模型认为信息足够并输出最终答案，或触发最大步数保护跳出循环。

## 🧠 核心理解
- **用 Java 后端概念做类比**：
  - 传统代码是**写死的 `if-else` / 状态机**：每一步流转路径由程序员提前编排好；
  - Agent Loop 是**动态状态机**：把 `messages`（完整上下文历史）不断喂给大模型，让大模型在每一轮动态决定下一步是“继续调某个工具（分支跳转）”还是“结束并返回结果（`break`）”。
- **极简核心伪代码（所有 Agent 框架的本质）**：
  ```java
  for (int step = 0; step < MAX_STEPS; step++) {
      Response resp = llm.chat(messages, tools);
      messages.add(resp.toAssistantMessage());

      if (!resp.hasToolCalls()) {
          return resp.getContent(); // 模型决定结束，输出最终答案
      }
      for (ToolCall call : resp.getToolCalls()) {
          String result = executeToolSafely(call); // 执行本地代码，注意捕获异常
          messages.add(Message.toolResult(call.getId(), result));
      }
  }
  throw new RuntimeException("超过最大推理步数，触发兜底保护");
  ```
- **工程落地 3 条保命铁律**：
  1. **必须设置 `MAX_STEPS`（最大迭代次数）**：防止模型陷入死循环反复调同一个失败的工具，瞬间烧光 Token；
  2. **工具报错不要直接抛异常崩掉进程**：把错误信息（如“参数日期格式错误，应为 YYYY-MM-DD”）作为 `toolResult` 返回给模型，模型往往能根据报错自动纠错重试；
  3. **能用确定性 Workflow 解决的，别硬上自主 Agent**：步骤固定、要求 100% 可控的场景用普通代码或工作流，开放探索型任务才交给 Agent Loop。

## 🔗 关联知识
- 所属地图：[[AI Agent MOC]]
- 前置基石：[[Tool Calling（工具调用）]]（Agent Loop 每次“行动”依赖的底层协议）

## 📝 复习自测（主动回忆）

> [!question]- Q1：如何用 30 秒向没接触过 AI 的 Java 同事解释什么是 Agent？
> 普通对话是“一问一答”；Agent 是在外层套了一个 `while` 循环并挂载了一组工具接口——大模型自己分析任务，决定先查哪个接口、拿到结果再分析下一步，循环往复直到把问题解决，相当于把状态机的下一步路由决策交给了大模型。

> [!question]- Q2：在写 Agent Loop 时，工具执行抛出异常应该直接中断程序还是返回给模型？为什么？
> 除系统级致命故障外，业务参数类或可恢复的异常（如查无此记录、格式校验不通过）应捕获后转成清晰的文本结果回传给模型，这样模型能“观察”到失败原因并自我修正参数重试；同时靠 `MAX_STEPS` 兜底防止无限重试。
