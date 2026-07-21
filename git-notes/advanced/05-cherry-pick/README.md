# git cherry-pick — 挑选提交

## 命令说明

`git cherry-pick` 将指定分支上的某个（或某几个）提交复制到当前分支，而不需要合并整个分支。适合把 hotfix 同步到多个版本，或从功能分支摘取部分已完成的提交。

## 语法格式

```
git cherry-pick <commit>
  <commitA> <commitB>   → 挑选多个不连续提交
  <commitA>..<commitB>  → 挑选一个范围（不含 A，含 B）
  -n / --no-commit      → 只应用改动不自动提交
  --continue            → 解决冲突后继续
  --abort               → 放弃 cherry-pick
```

## 示例演示

```bash
# 场景：在 feature 分支修复了一个 bug，需要同步到 main

# 1. 先查找要摘取的 commit hash
git log feature/user-login --oneline

# 2. 切到目标分支
git switch main

# 3. 摘取指定提交
git cherry-pick abc1234

# 摘取多个不连续提交
git cherry-pick abc1234 def5678

# 摘取连续范围（A 不含，B 含）
git cherry-pick abc1234..def5678

# 只应用改动，暂不提交（方便修改后再提交）
git cherry-pick -n abc1234
```

## 使用场景

```
场景 1：hotfix 同步到多个维护分支
  main ─── fix(abc) ─── ...
  v1.x             ← cherry-pick abc，同步修复

场景 2：从未完成的功能分支摘取已稳定的提交
  feature ─ A ─ B ─ C（B 已完成，C 未完成）
  main    ← cherry-pick B，只取稳定部分
```

## 与 merge 的区别

| 维度 | merge | cherry-pick |
|------|-------|-------------|
| 合并粒度 | 整个分支所有提交 | 指定的单个或多个提交 |
| 历史关联 | 有分支合并关系 | 复制为新提交，无关联 |
| 适合场景 | 功能完整合并 | 跨分支同步特定修复 |

## 常见错误

- **cherry-pick 出现冲突**：
  ```bash
  # 手动解决冲突文件
  git add <冲突文件>
  git cherry-pick --continue
  ```

- **误 cherry-pick 了错误的提交**：
  ```bash
  git reset --hard HEAD~1   # 撤销刚才的 cherry-pick（未推送时）
  ```
