# git status / git log — 状态查看与历史

## 命令说明

- `git status`：显示工作区和暂存区当前的文件状态
- `git log`：查看提交历史记录

## 语法格式

```
git status
  -s          → 简洁模式（两列字符显示状态）

git log
  --oneline   → 每条提交压缩为一行
  --graph     → 用 ASCII 图形显示分支结构
  --all       → 显示所有分支的历史
  -n <数量>   → 只显示最近 n 条
  -p          → 同时显示每次提交的具体改动
```

## 示例演示

```bash
# 查看当前状态（最常用）
git status

# 简洁模式
git status -s
# 输出含义：
#   ?? → 未追踪的新文件
#   A  → 已暂存的新文件
#   M  → 已修改
#   D  → 已删除

# 查看完整提交历史
git log

# 一行简洁显示
git log --oneline

# 带分支图的历史（多分支时非常直观）
git log --oneline --graph --all

# 只看最近 3 条
git log -3 --oneline

# 查看某个文件的修改历史
git log --oneline -- src/main/resources/application.properties
```

## status 状态说明

```
Changes to be committed:      ← 暂存区（绿色）已准备提交
Changes not staged for commit: ← 工作区（红色）有改动未暂存
Untracked files:              ← 从未被 Git 追踪的新文件
```

## 常见错误

- **`git log` 进入 less 分页器卡住**：按 `q` 退出

- **看不到其他分支的提交**：加上 `--all` 参数
  ```bash
  git log --oneline --all --graph
  ```
