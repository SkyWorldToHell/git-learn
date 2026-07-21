# git remote / push / pull / fetch — 远程仓库操作

## 命令说明

- `git remote`：管理远程仓库地址
- `git push`：将本地提交上传到远程仓库
- `git pull`：从远程拉取并自动合并到本地
- `git fetch`：从远程拉取但不自动合并（更安全）

## 语法格式

```
git remote
  -v                        → 查看所有远程地址
  add <别名> <URL>          → 添加远程仓库
  remove <别名>             → 删除远程仓库
  set-url <别名> <新URL>    → 修改远程地址

git push <远程> <分支>
  -u                        → 设置上游追踪，以后只需 git push
  --force / -f              → 强制推送（危险，会覆盖远程历史）

git pull <远程> <分支>
  --rebase                  → 用 rebase 代替 merge 方式合并

git fetch <远程>            → 拉取所有更新但不合并
```

## 示例演示

```bash
# 查看当前配置的远程仓库
git remote -v

# 关联 GitHub 远程仓库（项目初次配置）
git remote add origin https://github.com/SkyWorldToHell/git-learn.git

# 推送 main 分支，并设置追踪关系（首次推送）
git push -u origin main

# 之后直接用（因为已设置追踪）
git push

# 拉取远程最新内容并合并
git pull origin main

# 先 fetch 看看远程有什么更新，再决定是否合并
git fetch origin
git log HEAD..origin/main --oneline   # 查看远程比本地多了哪些提交
git merge origin/main                  # 确认后再合并

# 推送新分支到远程
git push -u origin feature/user-login
```

## push vs pull vs fetch 对比

| 命令 | 方向 | 是否自动合并 |
|------|------|------------|
| `git push` | 本地 → 远程 | — |
| `git fetch` | 远程 → 本地 | 否，需手动 merge |
| `git pull` | 远程 → 本地 | 是（= fetch + merge）|

## 常见错误

- **`rejected: non-fast-forward`**：远程有你本地没有的新提交
  → 先 `git pull` 合并再 `git push`

- **`Permission denied (publickey)`**：SSH 密钥未配置
  → 改用 HTTPS 地址，或配置 SSH Key

- **`fatal: 'origin' does not appear to be a git repository`**：远程地址未配置
  → `git remote add origin <URL>`
