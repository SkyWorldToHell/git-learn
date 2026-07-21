# git add / git commit — 暂存与提交

## 命令说明

- `git add`：将工作区的修改放入暂存区，告诉 Git "这些改动我要提交"
- `git commit`：将暂存区的内容打包成一个版本快照，永久保存到本地仓库

## 语法格式

```
git add <文件>
  .           → 暂存当前目录所有修改（最常用）
  -p          → 交互式选择要暂存的代码块

git commit
  -m "说明"   → 直接写提交信息（最常用）
  -a          → 跳过 add，直接提交已追踪文件的修改
  --amend     → 修改上一次提交（信息或内容）
```

## 示例演示

```bash
# 修改文件后，查看哪些文件有变动
git status

# 暂存单个文件
git add src/main/resources/application.properties

# 暂存所有修改
git add .

# 提交，附上说明
git commit -m "feat: 添加数据库连接配置"

# 修改刚才提交的说明（未 push 前才能用）
git commit --amend -m "feat: 添加 MySQL 数据库连接配置"

# 跳过 add 直接提交（只对已追踪的文件有效，新文件不行）
git commit -a -m "fix: 修正端口号配置"
```

## 提交信息规范（推荐）

```
<类型>: <简短说明>

类型参考：
  feat     新功能
  fix      修复 bug
  docs     文档变更
  refactor 代码重构
  test     测试相关
  chore    构建/工具变更
```

## 常见错误

- **`nothing to commit, working tree clean`**：没有任何修改
  → 先修改文件再执行 `git add` 和 `git commit`

- **`On branch master, No commits yet`** + 提交失败：初次提交需要先配置用户信息
  ```bash
  git config --global user.name "你的名字"
  git config --global user.email "你的邮箱"
  ```

- **误把不想提交的文件 add 进去了**：
  ```bash
  git restore --staged <文件名>   # 从暂存区移除，不影响工作区
  ```
