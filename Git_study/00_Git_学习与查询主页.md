# 🧭 Git 学习与查询主页

> **使用方式**：前期按下方「系统学习清单」通学一遍，在 `02_系统知识/` 中记好笔记；日后工作中**忘了命令**或**遇到报错**，直接点下方速查入口秒查，遇到新问题再随时补充进来。

---

## ⚡ 高频速查（日常最常用）
- 🎯 [[Git_高频场景实战]] — **最常用！**按「我想做什么 / 遇到了什么情况」直接找命令（如改分支名同步远程、代码写错分支、撤销急救等）
- 📋 [[Git_常用命令速查表]] — 按命令分类速查语法和参数
- 🚑 [[Git_高频报错与踩坑]] — 遇到具体报错信息时查原因与解法

---

## 📚 系统学习清单（对应 `02_系统知识/`）

### 01_基础入门
- [ ] 安装与全局配置（`user.name` / `user.email` / 默认分支 / 换行符）
- [ ] 核心模型：工作区、暂存区、本地仓库
- [ ] 基础操作：`init` / `clone` / `status` / `add` / `commit` / `diff` / `log`
- [ ] `.gitignore` 忽略规则与注意事项

### 02_分支与协作
- [ ] 分支本质与 `HEAD` 指针
- [ ] 分支管理：`branch` / `switch` / `merge`
- [ ] 合并冲突的产生与解决
- [ ] `rebase` 变基原理与 `merge` 的区别
- [ ] `stash` 临时储藏、`tag` 标签、`cherry-pick`

### 03_远程与工作流
- [ ] 远程同步：`remote` / `fetch` / `pull` / `push`
- [ ] SSH 密钥与多账号配置
- [ ] PR / MR 协作流程与主流分支模型（GitHub Flow / Git Flow）
- [ ] Commit 提交信息规范（Conventional Commits）

### 04_撤销与急救
- [ ] 精准撤销：`restore`（工作区 / 暂存区）
- [ ] 版本回退：`reset`（soft / mixed / hard） vs `revert`
- [ ] 整理提交历史：`commit --amend`、`rebase -i`
- [ ] 终极后悔药：`reflog` 找回误删分支或丢失提交
- [ ] 定位问题：`blame` 与 `bisect` 二分查 Bug

### 05_底层原理与进阶
- [ ] `.git` 目录结构与对象模型（Blob / Tree / Commit）
- [ ] 实用进阶：`worktree`、`hooks`、`submodule` / `subtree`

---

## 🗂️ 已有知识笔记（自动索引）
```dataview
LIST
FROM "02_系统知识"
SORT file.folder ASC, file.name ASC
```

---

## 🔗 精选外部参考
- **Pro Git 官方中文书**（系统查漏补缺）：https://git-scm.com/book/zh/v2
- **Learn Git Branching**（可视化交互练分支/Rebase）：https://learngitbranching.js.org/?locale=zh_CN
- **Oh Shit, Git!?!**（翻车急救指南）：https://ohshitgit.com/zh
- **Git 官方命令文档**：https://git-scm.com/docs
