# git merge / git rebase — 合并策略对比

## 命令说明

- `git merge`：将另一个分支的历史合并进来，**保留完整分支结构**，产生一个合并提交
- `git rebase`：将当前分支的提交"移植"到目标分支末尾，**历史更线性**，无合并节点

## 语法格式

```
git merge <分支名>
  --no-ff     → 强制生成合并提交（即使可以 fast-forward）
  --squash    → 将对方所有提交压缩为一个再合并
  --abort     → 放弃正在进行的合并

git rebase <目标分支>
  -i HEAD~n   → 交互式 rebase，整理最近 n 条提交
  --continue  → 解决冲突后继续
  --abort     → 放弃 rebase 回到原状态
```

## 示例演示

```bash
# ── merge 示例 ──
git switch main
git merge feature/user-login          # 合并功能分支
git merge --no-ff feature/user-login  # 强制产生合并节点（推荐，保留分支痕迹）

# ── rebase 示例 ──
git switch feature/user-login
git rebase main     # 把本分支的提交接到 main 最新提交之后

# 整理最近 3 条提交（合并/改写提交信息）
git rebase -i HEAD~3
```

## 两种策略对比

```
── merge 后的历史 ──
A - B - C - F  (main)
     \       /
      D - E    (feature，分支结构清晰)

── rebase 后的历史 ──
A - B - C - D' - E'  (feature 提交被移到 main 末尾，历史是直线)
```

| 维度 | merge | rebase |
|------|-------|--------|
| 历史图形 | 有分叉，保留真实过程 | 线性，干净整洁 |
| 合并提交 | 会产生一个 merge commit | 不产生额外节点 |
| 冲突处理 | 一次解决 | 逐提交解决 |
| 适合场景 | 合并功能分支到主干 | 同步主干更新到功能分支 |

## 黄金法则

> **已推送到远程的公共分支，禁止对其使用 `rebase`**，会导致其他人历史错乱。
> `rebase` 只用于还未推送的本地提交，或个人私有分支。

## 常见错误

- **合并冲突（CONFLICT）**：
  ```bash
  # 1. 打开冲突文件，手动选择保留哪部分
  # 2. 解决后
  git add <冲突文件>
  git merge --continue    # 或 git rebase --continue
  # 3. 想放弃
  git merge --abort       # 或 git rebase --abort
  ```
