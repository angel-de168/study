---
title: AI & Agent 学习总控台
tags:
  - dashboard/learning
---

# 🤖 AI & Agent 学习总控台（Learning Home）

> [!tip] 快速入口
> - ❓ **忘了放哪/怎么用？**：[[README_使用指南|🎓 AI 学习库新手速查手册]]
> - 🔥 **学习路线与每周队列**：[[AI技术路线与补课队列]]
> - 📚 **当前主攻（阶段 0：LLM 零基础启蒙）**：[[专题_阶段0_LLM零基础启蒙]] → 下一站：[[专题_阶段1_手写原生Agent]]
> - 🗺️ **核心主题地图**：[[LLM 基础原理 MOC]] ｜ [[AI Agent MOC]] ｜ [[Java AI 工程化 MOC]]
> - 📦 **本地开源教材总导航**：[[资料_LLM基础双教材导航（llm-universe与happy-llm）]] ｜ [[资料_AgentGuide仓库解读与学习导航]]

---

## 📥 1. 收集箱待整理（00_Inbox）

```query
path:"00_Inbox"
```

---

## 🌱 2. 待复习与巩固笔记（零插件原生实时视图）

> 复习时点开笔记，先看底部的 **📝 复习自测** 闭眼回想，再展开核对答案；彻底掌握后把标签改为 `status/🌳已内化`。

### 新学（高频回顾）
```query
tag:#status/🌱新学 -path:"99_Templates"
```

### 待巩固（强化复述）
```query
tag:#status/🌿待巩固 -path:"99_Templates"
```

---

## 🗺️ 3. 主题地图总览（MOCs）

```query
path:"02_Knowledge/MOCs"
```

---

## 📊 4. 进阶表格视图（安装 Dataview 插件后自动生效）

> [!note]- 展开查看 Dataview 视图（未装 Dataview 时折叠即可）
> ```dataview
> TABLE
>   moc AS "所属 MOC",
>   aliases AS "别名",
>   tags AS "状态与领域",
>   file.mtime AS "上次更新"
> FROM ""
> WHERE contains(file.folder, "02_Knowledge/Notes")
>   AND (contains(tags, "status/🌱新学") OR contains(tags, "status/🌿待巩固"))
> SORT file.mtime ASC
> ```
