# Git 命令学习笔记

本目录是结合本项目（Spring Boot）进行 Git 命令系统学习的笔记集合。

## 学习路线图

```
新手入门
  └── basic/01-init          仓库初始化
  └── basic/02-add-commit    暂存与提交
  └── basic/03-status-log    查看状态与历史
  └── basic/04-diff          差异对比
  └── basic/05-branch        分支管理基础
  └── basic/06-remote        远程仓库操作
        ↓
深入进阶
  └── advanced/01-merge-rebase   合并策略对比
  └── advanced/02-stash          暂存工作现场
  └── advanced/03-reset-revert   版本回退与撤销
  └── advanced/04-tag            标签管理
  └── advanced/05-cherry-pick    挑选提交
  └── advanced/06-workflow       Git Flow 工作流
```

## 基础命令目录

| 序号 | 目录 | 核心命令 | 说明 |
|------|------|----------|------|
| 01 | [basic/01-init](./basic/01-init/README.md) | `git init` `git clone` | 创建本地仓库或克隆远程仓库 |
| 02 | [basic/02-add-commit](./basic/02-add-commit/README.md) | `git add` `git commit` | 将修改记录为版本快照 |
| 03 | [basic/03-status-log](./basic/03-status-log/README.md) | `git status` `git log` | 查看当前状态与提交历史 |
| 04 | [basic/04-diff](./basic/04-diff/README.md) | `git diff` | 对比文件改动内容 |
| 05 | [basic/05-branch](./basic/05-branch/README.md) | `git branch` `git switch` | 创建与切换分支 |
| 06 | [basic/06-remote](./basic/06-remote/README.md) | `git remote` `git push` `git pull` | 与远程仓库交互 |

## 进阶命令目录

| 序号 | 目录 | 核心命令 | 说明 |
|------|------|----------|------|
| 01 | [advanced/01-merge-rebase](./advanced/01-merge-rebase/README.md) | `git merge` `git rebase` | 两种合并策略的选择 |
| 02 | [advanced/02-stash](./advanced/02-stash/README.md) | `git stash` | 临时保存未完成的工作 |
| 03 | [advanced/03-reset-revert](./advanced/03-reset-revert/README.md) | `git reset` `git revert` | 撤销与回退的正确姿势 |
| 04 | [advanced/04-tag](./advanced/04-tag/README.md) | `git tag` | 为重要提交打标记 |
| 05 | [advanced/05-cherry-pick](./advanced/05-cherry-pick/README.md) | `git cherry-pick` | 从其他分支摘取指定提交 |
| 06 | [advanced/06-workflow](./advanced/06-workflow/README.md) | — | Git Flow 团队协作规范 |

## Git 工作区三要素

```
工作区（Working Directory）
    ↓ git add
暂存区（Staging Area / Index）
    ↓ git commit
本地仓库（Local Repository）
    ↓ git push
远程仓库（Remote Repository）
```

## 本项目信息

- 项目路径：`D:\1_project\lean\git`
- 技术栈：Spring Boot + Gradle
- 用途：专门用于演示和练习 Git 操作
