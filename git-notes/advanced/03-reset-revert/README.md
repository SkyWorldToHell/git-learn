# git reset / git revert / git restore — 版本回退与撤销

## 命令说明

- `git reset`：移动 HEAD 指针，改写提交历史（**不要用于已推送的公共分支**）
- `git revert`：创建一个新提交来"反做"某次提交，历史不变（**安全，可用于公共分支**）
- `git restore`：恢复工作区或暂存区的文件内容（不影响提交历史）

## 语法格式

```
git reset <模式> <commit>
  --soft   → 只移动 HEAD，改动保留在暂存区
  --mixed  → （默认）移动 HEAD，改动退回工作区
  --hard   → 移动 HEAD，改动直接丢弃（危险）

git revert <commit>
  --no-commit / -n  → 不自动生成提交，先暂存

git restore <文件>
  --staged    → 从暂存区移除（不影响工作区）
  （无 --staged） → 丢弃工作区改动（不可恢复）
```

## 示例演示

```bash
# ── git restore（最安全，只影响文件） ──
# 丢弃工作区对某文件的修改（还没 add）
git restore src/main/resources/application.properties

# 把已 add 的文件移出暂存区
git restore --staged src/main/resources/application.properties

# ── git reset（影响提交历史，慎用于公共分支） ──
# 撤销最近一次提交，改动退回暂存区（soft）
git reset --soft HEAD~1

# 撤销最近一次提交，改动退回工作区（mixed，默认）
git reset HEAD~1

# 完全丢弃最近两次提交及所有改动（hard，危险）
git reset --hard HEAD~2

# ── git revert（公共分支的安全撤销方式） ──
# 反做某次提交（生成一个新的"撤销提交"）
git revert abc1234

# 反做最近一次提交
git revert HEAD
```

## 三种命令对比

| 命令 | 历史是否改变 | 改动是否保留 | 适合场景 |
|------|------------|------------|---------|
| `restore` | 否 | 否（丢弃工作区） | 撤销还没 add 的文件修改 |
| `reset --soft` | 是 | 是（在暂存区） | 本地撤销提交，改动继续修改 |
| `reset --hard` | 是 | 否 | 彻底丢弃本地错误提交 |
| `revert` | 否（新增提交） | — | 撤销已推送到远程的提交 |

## 常见错误

- **`--hard reset` 后想找回丢失的提交**：
  ```bash
  git reflog          # 查看所有操作记录，找到丢失的 commit hash
  git reset --hard <hash>   # 恢复
  ```
  > `git reflog` 是后悔药，只要未超过 90 天都能找回。
