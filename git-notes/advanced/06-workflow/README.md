# Git Flow — 团队协作工作流

## 什么是 Git Flow

Git Flow 是一套被广泛采用的分支管理规范，定义了各类分支的职责和生命周期，让团队多人协作有据可循。

## 核心分支

```
main（或 master）
  └── 只存放已发布到生产环境的稳定代码
  └── 每个节点对应一个版本标签（如 v1.0.0）

develop
  └── 日常集成分支，包含下一个版本的最新开发代码
  └── 功能开发完成后合并到此分支
```

## 辅助分支

```
feature/xxx   功能分支：从 develop 切出，完成后合并回 develop
release/x.x   发布分支：从 develop 切出，做最终测试，完成后合并到 main 和 develop
hotfix/xxx    热修复分支：从 main 切出，修复后合并回 main 和 develop
```

## 完整工作流示例

```bash
# ── 开发新功能 ──
git switch develop
git switch -c feature/user-login       # 从 develop 创建功能分支

# ... 开发过程中多次 commit ...

git switch develop
git merge --no-ff feature/user-login   # 合并回 develop
git branch -d feature/user-login       # 删除功能分支

# ── 准备发布 ──
git switch -c release/1.0 develop      # 从 develop 创建发布分支
# ... 做最终测试、修改版本号 ...
git switch main
git merge --no-ff release/1.0
git tag -a v1.0.0 -m "版本 1.0.0 发布"
git switch develop
git merge --no-ff release/1.0          # 同步到 develop
git branch -d release/1.0

# ── 线上紧急修复 ──
git switch -c hotfix/fix-login main    # 从 main 创建热修复分支
# ... 修复 bug ...
git switch main
git merge --no-ff hotfix/fix-login
git tag -a v1.0.1 -m "修复登录 bug"
git switch develop
git merge --no-ff hotfix/fix-login     # 同步到 develop
git branch -d hotfix/fix-login
```

## 分支流转图

```
main     ─────────────────────── v1.0 ────── v1.0.1 ──
                                   ↑              ↑
release                    release/1.0       hotfix/fix-login
                               ↑                  ↑
develop  ── A ── B ── C ──────/──────────────────/──
               ↑         ↑
feature   feature/A  feature/B
```

## 简化版工作流（小团队推荐）

对于小团队或个人项目，可以用更简单的 **GitHub Flow**：

```
main 始终可部署
  └── 需求来了：从 main 切出 feature 分支
  └── 开发完成：提 Pull Request 到 main
  └── Code Review 通过后：合并到 main，自动部署
```

## 选择建议

| 场景 | 推荐工作流 |
|------|----------|
| 需要维护多个版本 | Git Flow |
| 持续交付、小团队 | GitHub Flow（main + feature） |
| 个人学习项目 | 随意，养成 feature 分支习惯即可 |
