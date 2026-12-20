# 🚑 Git 高频报错与踩坑

> 日常使用遇到坑直接往这里追加记录（复杂问题也可以单独建笔记后链接过来）。

## 1. `.gitignore` 加了规则但文件仍然被 Git 追踪
- **原因**：文件在写进 `.gitignore` 之前已经被提交追踪过。
- **解决**：
  ```bash
  git rm --cached <file>
  git commit -m "chore: stop tracking ignored file"
  ```

## 2. 处于 `detached HEAD`（游离 HEAD）状态并做了提交
- **原因**：直接切换到了某个 Commit Hash 或 Tag，而不是分支名。
- **解决**：在当前位置直接新建分支即可保住提交：
  ```bash
  git switch -c fix/save-work
  ```

## 3. 误执行 `reset --hard` 或误删分支导致提交“丢失”
- **原因**：提交还在本地对象库里，只是分支指针移走了。
- **解决**：
  ```bash
  git reflog                               # 找到丢失前的 commit hash
  git switch -c recover <commit-hash>      # 从该提交拉出新分支找回
  ```

## 4. `git push` 被拒绝（non-fast-forward）
- **原因**：远程分支有你本地还没拉取的新提交。
- **解决**：
  ```bash
  git pull --rebase
  # 如有冲突先解决冲突，再 git rebase --continue
  git push
  ```

## 5. Windows / macOS 换行符冲突（CRLF vs LF）
- **现象**：没改内容但 `git status` 显示整个文件被修改。
- **解决**：项目根目录用 `.gitattributes` 统一换行符，本地检查 `git config core.autocrlf`。

---

## 📝 个人新增踩坑记录
> 后续遇到新问题直接按以下格式往下追加：
> ### N. 问题简述
> - **现象/报错**：
> - **原因**：
> - **解决**：
