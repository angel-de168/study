# ⚡ Git 常用命令速查表

> 按使用场景分类，忘了命令直接 `Ctrl+F` 搜索关键词即可。

## 1. 初始化与配置
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list --show-origin          # 查看全部配置及所在文件

git init                                 # 当前目录初始化仓库
git clone <url>                          # 克隆远程仓库
```

## 2. 日常提交（工作区 → 暂存区 → 仓库）
```bash
git status -sb                           # 简洁查看状态
git add <file>                           # 暂存指定文件（git add . 暂存全部）
git add -p                               # 交互式按代码片段暂存
git diff                                 # 查看工作区未暂存的改动
git diff --staged                        # 查看已暂存但未提交的改动
git commit -m "feat: xxx"                # 提交
git commit --amend                       # 修改最近一次提交（改说明或漏掉的文件）
```

## 3. 查看历史与定位
```bash
git log --oneline --graph --all          # 图形化简洁查看全部分支提交
git log -n 5 --stat                      # 最近 5 次提交及改动文件
git show <commit>                        # 查看某次提交的具体改动
git blame <file>                         # 查看文件每行是谁改的
```

## 4. 分支与合并
```bash
git branch -a                            # 查看本地与远程分支
git switch <branch>                      # 切换分支
git switch -c <new-branch>               # 新建并切换分支
git branch -d <branch>                   # 删除已合并分支（-D 强制删除）

git merge <branch>                       # 将目标分支合并到当前分支
git merge --abort                        # 合并冲突时放弃合并
git rebase <branch>                      # 将当前分支变基到目标分支之上
git rebase -i HEAD~3                     # 交互式整理最近 3 次提交
git cherry-pick <commit>                 # 把某个提交复制到当前分支
```

## 5. 临时切分支救火（Stash）
```bash
git stash push -u -m "临时保存说明"      # 暂存当前改动（含新建未追踪文件）
git stash list                           # 查看暂存列表
git stash pop                            # 恢复最近一次暂存并删除记录
git stash apply stash@{0}                # 恢复指定暂存但保留记录
```

## 6. 远程仓库同步
```bash
git remote -v                            # 查看远程仓库地址
git fetch --prune                        # 拉取远程最新状态并清理已删远程分支
git pull --rebase                        # 拉取远程并变基（推荐，历史更干净）
git push -u origin <branch>              # 首次推送并绑定上游分支
git push --force-with-lease              # 更安全的强推（仅限个人分支，勿用于 main）
```

## 7. 撤销、回退与急救
```bash
git restore <file>                       # 丢弃工作区修改（不可恢复，慎用）
git restore --staged <file>              # 取消暂存，保留工作区修改

git reset --soft HEAD~1                  # 撤销最近提交，改动留在暂存区
git reset --mixed HEAD~1                 # 撤销最近提交，改动留在工作区（默认）
git reset --hard HEAD~1                  # 彻底回退提交与代码（慎用）
git revert <commit>                      # 生成一个反向提交来撤销（适合已推送分支）

git reflog                               # 查看 HEAD 操作历史（找回误删提交/分支）
```
