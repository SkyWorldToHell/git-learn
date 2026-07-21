# git init / git clone — 仓库初始化

## 命令说明

- `git init`：将当前目录初始化为 Git 仓库，生成 `.git` 隐藏文件夹
- `git clone`：从远程地址下载完整仓库到本地

## 语法格式

```
git init [目录名]
  不加目录名 → 在当前目录初始化
  加目录名   → 新建该目录并初始化

git clone <远程地址> [本地目录名]
  --depth 1   → 只克隆最新一次提交（浅克隆，节省时间）
  --branch <分支名> → 克隆指定分支
```

## 示例演示

```bash
# 在当前项目目录初始化（本项目已执行过）
git init

# 查看生成的 .git 目录（Windows PowerShell）
Get-ChildItem -Hidden

# 克隆 GitHub 上的仓库到本地
git clone https://github.com/SkyWorldToHell/git-learn.git

# 克隆并指定本地目录名
git clone https://github.com/SkyWorldToHell/git-learn.git my-project

# 只克隆最新提交（大型项目提速）
git clone --depth 1 https://github.com/SkyWorldToHell/git-learn.git
```

## .git 目录结构

```
.git/
├── HEAD         ← 指向当前所在分支
├── config       ← 仓库级别配置
├── objects/     ← 所有文件内容的存储（以 SHA-1 命名）
├── refs/        ← 分支和标签的引用
└── hooks/       ← Git 钩子脚本（自动化触发）
```

## 常见错误

- **`fatal: not a git repository`**：当前目录没有执行 `git init`，或不在仓库目录内
  → 解决：`cd` 到正确目录后重新执行命令

- **克隆速度慢**：网络连接 GitHub 不稳定
  → 解决：使用 `--depth 1` 浅克隆，或配置代理
