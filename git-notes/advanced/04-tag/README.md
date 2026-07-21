# git tag — 标签管理

## 命令说明

`git tag` 为某个重要提交打上永久标记，常用于标识版本发布节点（如 `v1.0.0`）。标签不会随分支移动，始终指向固定的提交。

## 标签类型

- **轻量标签（lightweight）**：只是一个指向提交的引用，没有额外信息
- **附注标签（annotated）**：推荐使用，包含打标签人、时间、说明信息，可签名

## 语法格式

```
git tag
  （无参数）           → 列出所有标签
  <标签名>            → 创建轻量标签（指向当前提交）
  -a <标签名> -m "说明" → 创建附注标签（推荐）
  -a <标签名> <commit>  → 为历史某次提交打标签
  -d <标签名>          → 删除本地标签
  -l "v1.*"           → 按模式过滤标签列表

git push origin <标签名>       → 推送单个标签
git push origin --tags         → 推送所有标签
git push origin --delete <标签名> → 删除远程标签
```

## 示例演示

```bash
# 查看所有标签
git tag

# 创建附注标签（推荐）
git tag -a v1.0.0 -m "第一个正式版本发布"

# 为历史某次提交打标签（先用 git log --oneline 获取 hash）
git tag -a v0.9.0 abc1234 -m "Beta 版本"

# 查看标签详情
git show v1.0.0

# 推送标签到 GitHub
git push origin v1.0.0

# 一次推送所有本地标签
git push origin --tags

# 删除本地标签
git tag -d v0.9.0

# 删除远程标签
git push origin --delete v0.9.0
```

## 语义化版本号规范（SemVer）

```
v主版本.次版本.修订号
  主版本：不兼容的重大变更（breaking change）
  次版本：向下兼容的新功能
  修订号：向下兼容的 bug 修复

示例：
  v1.0.0  → 首个正式版
  v1.1.0  → 新增功能
  v1.1.1  → 修复 bug
  v2.0.0  → 重大重构或不兼容变更
```

## 常见错误

- **标签推送后发现打错了提交**：
  ```bash
  git tag -d v1.0.0                          # 删除本地
  git push origin --delete v1.0.0            # 删除远程
  git tag -a v1.0.0 <正确的commit> -m "..."  # 重新打
  git push origin v1.0.0
  ```

- **`git push` 后标签没有同步到远程**：`git push` 默认不推送标签，需显式指定
