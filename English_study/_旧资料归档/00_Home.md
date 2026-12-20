---
title: 英语学习总控台
tags:
  - dashboard/learning
---

# 🗣️ 英语学习总控台（English Learning Home）

> [!tip] 快速入口
> - ❓ **忘了放哪/怎么用？**：[[README_使用指南|🎓 英语学习库新手速查手册]]
> - 🔥 **学习路线与训练队列**：[[英语学习路线与训练队列]]
> - 📚 **当前主攻（阶段 0：基线诊断与认知协议）**：[[专题_阶段0_基线诊断与认知协议]] → 下一站：[[专题_阶段1_词汇与语法地基]]
> - 🗺️ **核心主题地图**：[[英语学习方法论 MOC]] ｜ [[英语基础与输入 MOC]] ｜ [[英语输出与实战 MOC]]
> - 📦 **本地开源教材总导航**：[[资料_English-level-up-tips仓库解读与学习导航]]
> - 🔊 **不会读马上查**：[剑桥词典（单词标准英美音）](https://dictionary.cambridge.org/) ｜ [YouGlish（词块/真实语境连读）](https://youglish.com/) ｜ [有道词典（免梯直连+整句朗读）](https://dict.youdao.com/) ｜ [Forvo（冷门技术词真人发音）](https://forvo.com/)

---

## 📥 1. 收集箱待整理（00_Inbox）

```query
path:"00_Inbox"
```

---

## 🌱 2. 待复习与巩固笔记（零插件原生实时视图）

> 复习时点开笔记，先看底部的 **📝 复习自测** 闭眼回想，再展开核对答案；彻底掌握并能稳定迁移到真实听读写说场景后，把标签改为 `status/🌳已内化`。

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
