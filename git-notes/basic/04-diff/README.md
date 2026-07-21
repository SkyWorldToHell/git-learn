# git diff — 差异对比

## 命令说明

`git diff` 用于对比文件在不同状态之间的具体改动内容，帮助你在提交前确认修改了什么。

## 语法格式

```
git diff
  （无参数）          → 工作区 vs 暂存区（未 add 的改动）
  --staged / --cached → 暂存区 vs 上次提交（已 add 未 commit 的改动）
  HEAD               → 工作区 vs 上次提交（所有未提交改动）
  <commit1> <commit2> → 对比两次提交
  -- <文件名>         → 只看指定文件的改动
```

## 示例演示

```bash
# 查看还没有 add 的改动
git diff

# 查看已 add 但还没 commit 的改动
git diff --staged

# 查看所有未提交的改动（工作区 + 暂存区）
git diff HEAD

# 只看 application.properties 的改动
git diff -- src/main/resources/application.properties

# 对比两次提交之间的差异（commit hash 用 git log --oneline 获取）
git diff abc1234 def5678

# 对比当前与上上次提交
git diff HEAD~1 HEAD
```

## 输出格式解读

```diff
--- a/src/main/resources/application.properties   ← 改动前
+++ b/src/main/resources/application.properties   ← 改动后
@@ -1,3 +1,4 @@                                  ← 行号信息
 spring.application.name=git                      ← 不变的行（空格开头）
-server.port=8080                                 ← 删除的内容（减号）
+server.port=9090                                 ← 新增的内容（加号）
+spring.datasource.url=jdbc:mysql://localhost/db  ← 新增的内容
```

## 常见错误

- **`git diff` 没有输出**：改动已经 `git add` 进暂存区了
  → 改用 `git diff --staged` 查看

- **想看修改了哪些文件（不看具体内容）**：
  ```bash
  git diff --name-only
  ```
