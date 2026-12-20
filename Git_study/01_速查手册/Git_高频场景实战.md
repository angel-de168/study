# 🎯 Git 高频场景实战（遇事直接搜场景）

> **使用方式**：不用记命令名，直接用 `Ctrl+F` 或右侧大纲（Outline）找「**我想做什么 / 遇到了什么情况**」，直接复制命令使用。后续工作中遇到新场景，直接按分类往下追加即可。

---

## 🌿 一、分支操作场景

### 1. 修改了本地分支名，怎么把远程分支名也同步改了？

- **常见坑**：本地 `git branch -m` 改名后直接 `git push`，因为上游追踪关系（upstream）还指着旧远程分支，所以推上去的还是原分支名。
- **正确做法**：
  ```bash
  # 1. 重命名本地分支（当前就在该分支上）
  git branch -m <新分支名>
  # 若当前不在该分支：git branch -m <旧分支名> <新分支名>

  # 2. 推送新分支到远程，并重新绑定上游追踪关系
  git push -u origin <新分支名>

  # 3. 删除远程上的旧分支
  git push origin --delete <旧分支名>
  ```
- **补充**：如果其他人本地还有旧远程分支的残留显示，执行 `git fetch --prune` 即可清理。

### 2. 代码不小心写在了错误的分支上（比如直接写在了 `main` 上）

- **情况 A：还没 `commit`（改动还在工作区/暂存区）**
  ```bash
  git switch -c feat/correct-branch   # 直接切出新分支，未提交的改动会自动带过去
  ```
- **情况 B：已经 `commit` 了（但还没 `push`）**
  ```bash
  git branch feat/correct-branch      # 1. 先在当前提交处新建正确分支（保留提交）
  git reset --hard HEAD~1             # 2. 把当前错误分支回退 1 次提交（若是多次就改数字）
  git switch feat/correct-branch      # 3. 切到新分支继续开发
  ```

### 3. 开发到一半，突然要切去别的分支紧急修 Bug，但不想把半成品提交
```bash
git stash push -u -m "开发到一半的功能"   # 1. 把当前改动（含新建文件）临时存起来
git switch main                           # 2. 切分支去修 Bug ...
# --- 修完切回原分支后 ---
git switch <原分支>
git stash pop                             # 3. 恢复刚才存起来的改动
```

### 4. 只想把另一个分支的某 1 个（或几个）提交拿过来，不想合并整个分支
```bash
git switch <目标分支>
git cherry-pick <commit-hash>             # 把指定提交“摘”到当前分支
```

### 5. 本地分支太多太乱，怎么安全清理已合并的分支和失效的远程分支？
```bash
git fetch --prune                         # 清理远程已删除、本地还残留的远程分支引用
git branch --merged                       # 查看哪些本地分支已经合并到当前分支
git branch -d <分支名>                    # 安全删除已合并分支（未合并会阻止，防止误删）
```

---

## 📝 二、提交修改与历史整理场景

### 6. 刚 `commit` 完，发现漏改了一个文件 / 写错了提交信息（还没 `push`）
```bash
git add <漏掉的文件>                       # 若只是改提交说明，跳过这步
git commit --amend                        # 修改最近一次提交（加上 --no-edit 可不改说明）
```

### 7. 想把本地最近几次零碎的提交（如 `fix typo`、`wip`）合并成 1 个干净的提交再提 PR
```bash
git rebase -i HEAD~3                      # 整理最近 3 次提交
# 在弹出的编辑器里：
# 第 1 条保持 pick，把下面要合并的几条前面的 pick 改成 squash (或 s) / fixup (或 f)
# 保存退出即可
```
> [!warning] 注意
> 只整理**尚未推送**或**仅自己使用的个人分支**；不要对多人协作的公共分支（如 `main`）改写历史。

---

## ↩️ 三、撤销与急救场景

### 8. 改乱了本地代码，想直接放弃改动
- **放弃某个文件的修改（回到上次 commit 状态）**：
  ```bash
  git restore <文件名>
  ```
- **已经 `git add` 了，想撤出暂存区（但保留代码改动）**：
  ```bash
  git restore --staged <文件名>
  ```
- **彻底放弃本地所有修改和未提交内容，完全和远程分支保持一致**：
  ```bash
  git fetch origin
  git reset --hard origin/<当前分支名>
  git clean -fd                           # （可选）顺便删掉本地新建的未追踪文件/目录
  ```

### 9. 已经 `commit` 但还没 `push`，想撤回提交
- **撤回提交，但保留代码改动（最常用）**：
  ```bash
  git reset --soft HEAD~1                 # 改动留在暂存区
  # 或 git reset --mixed HEAD~1           # 改动留在工作区
  ```
- **撤回提交，并且代码也不要了**：
  ```bash
  git reset --hard HEAD~1
  ```

### 10. 已经 `push` 到远程公共分支的提交发现有 Bug，怎么安全撤回？
```bash
git revert <要撤销的commit-hash>          # 生成一个新的反向提交抵消错误，不破坏历史
git push
```

### 11. 灾难急救：误删了分支，或者误操作了 `git reset --hard`，代码怎么找回？
```bash
git reflog                                # 1. 查看 HEAD 历史操作，找到出事前的 commit hash
git switch -c recover <出事前的hash>      # 2. 基于那个提交新建分支，代码原样找回
```

---

## 🔄 四、远程同步与合并冲突场景

### 12. 准备提 PR 前，怎么把主分支 `main` 的最新代码同步到我的开发分支？
- **方式 A（推荐，提交线更干净）**：
  ```bash
  git fetch origin
  git rebase origin/main
  # 推送个人开发分支（因改写了基点，需用安全的强推）：
  git push --force-with-lease
  ```
- **方式 B（稳妥，不改写历史）**：
  ```bash
  git fetch origin
  git merge origin/main
  git push
  ```

### 13. `merge` 或 `rebase` 遇到冲突，弄晕了想先恢复原状？
```bash
git merge --abort                         # 放弃当前合并，回到合并前
# 或
git rebase --abort                        # 放弃当前变基，回到变基前
```

### 14. 拉代码时本地有未提交的改动，导致 `git pull` 报错冲突
```bash
git pull --rebase --autostash             # 自动先暂存本地改动 → 拉取变基 → 再自动恢复改动
```

---

## ➕ 个人场景补充区
> 以后工作中遇到任何「我想做 X，该用什么命令」，直接按以下格式加到对应分类下：
>
> ### N. 场景描述（我想…… / 遇到了……）
> - **做法**：
>   ```bash
>   
>   ```
> - **注意点**：


