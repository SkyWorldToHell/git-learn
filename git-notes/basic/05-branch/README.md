# git branch / switch / checkout — 分支管理

## 命令说明

分支是 Git 最强大的功能之一，让多个功能可以并行开发互不干扰。
- `git branch`：创建、查看、删除分支
- `git switch`：切换分支（Git 2.23+ 推荐用法）
- `git checkout`：切换分支的老命令（也可用于恢复文件）

## 语法格式

```
git branch
  （无参数）      → 列出本地所有分支
  -a             → 列出本地和远程所有分支
  <分支名>       → 创建新分支
  -d <分支名>    → 删除分支（已合并才能删）
  -D <分支名>    → 强制删除（未合并也删）
  -m <新名>      → 重命名当前分支

git switch <分支名>       → 切换到已有分支
git switch -c <分支名>   → 创建并切换（相当于 branch + switch）

git checkout <分支名>    → 切换分支（老命令）
git checkout -b <分支名> → 创建并切换（老命令）
```

## 示例演示

```bash
# 查看所有本地分支（* 表示当前分支）
git branch

# 从当前位置创建新分支，用于开发新功能
git branch feature/user-login

# 切换到新分支
git switch feature/user-login

# 一步完成：创建并切换
git switch -c feature/user-login

# 查看本地 + 远程所有分支
git branch -a

# 功能开发完成后，删除分支
git switch main
git branch -d feature/user-login

# 重命名当前分支
git branch -m master main
```

## 分支命名建议

```
main / master   主分支
develop         开发集成分支
feature/xxx     新功能开发
fix/xxx         Bug 修复
hotfix/xxx      线上紧急修复
release/1.0     发布准备
```

## 常见错误

- **`error: pathspec 'xxx' did not match any file(s)`**：分支名拼写错误
  → `git branch` 查看正确名称

- **`error: Cannot delete branch 'xxx' checked out`**：不能删除当前所在分支
  → 先切换到其他分支再删除

- **`Your local changes would be overwritten`**：切换分支时有未提交的修改
  → 先 `git stash` 保存，或 `git commit` 提交
