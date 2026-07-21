# git stash — 暂存工作现场

## 命令说明

`git stash` 将当前工作区和暂存区的未提交修改临时保存起来，让你切换分支或处理紧急任务，完成后再恢复。

## 语法格式

```
git stash
  push -m "说明"   → 保存并附加描述（推荐）
  list             → 查看所有保存的记录
  pop              → 恢复最近一次并删除记录
  apply stash@{n}  → 恢复指定记录但不删除
  drop stash@{n}   → 删除指定记录
  clear            → 清空所有记录
  show stash@{n}   → 查看某条记录改动了什么
  -u               → 同时保存未追踪的新文件
```

## 示例演示

```bash
# 正在修改 application.properties，突然需要切换去修复 bug

# 保存当前工作现场（带描述）
git stash push -m "feat: 正在配置数据库连接"

# 切换分支处理紧急任务
git switch hotfix/fix-port

# 处理完毕，回到原分支
git switch feature/database

# 查看保存的现场列表
git stash list
# 输出：
# stash@{0}: On feature/database: feat: 正在配置数据库连接

# 恢复并删除记录
git stash pop

# 恢复但保留记录（可重复应用到多个分支）
git stash apply stash@{0}

# 连新建文件一起保存
git stash push -u -m "包含新文件的修改"
```

## 常见错误

- **`No local changes to save`**：没有未提交的改动，stash 什么都没保存

- **恢复后出现冲突**：stash 保存时的代码与当前分支代码有冲突
  → 手动解决冲突后 `git add .` 即可，不需要 commit

- **忘记 stash 里存了什么**：
  ```bash
  git stash show -p stash@{0}   # -p 显示具体 diff
  ```
