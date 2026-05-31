# test_git

这是一个用于学习 Git 和 GitHub 基础操作的练习仓库。

当前仓库里包含一个简单的文本文件，可以用来练习修改文件、提交版本、查看历史记录、创建分支以及推送到 GitHub。

## 学习目标

- 理解 Git 仓库是什么
- 学会查找文件状态
- 学会添加文件到暂存区
- 学会提交code
- 学会查看提交历史记录
- 学会连接 GitHub 远程仓库
- 学会推送本地代码到 GitHub
- 学会使用分支进行练习

## 常用命令

查看当前仓库状态：

```bash
git status
```

查看提交历史：

```bash
git log --oneline
```

添加单个文件到暂存区：

```bash
git add test_file_01.txt
```

添加所有修改到暂存区：

```bash
git add .
```

提交修改：

```bash
git commit -m "写清楚这次修改做了什么"
```

查看远程仓库地址：

```bash
git remote -v
```

推送当前分支到 GitHub：

```bash
git push
```

第一次推送新分支时，可以使用：

```bash
git push --set-upstream origin 分支名
```

## 推荐练习流程

1. 修改 `test_file_01.txt`
2. 使用 `git status` 查看变化
3. 使用 `git add .` 添加修改
4. 使用 `git commit -m "本次练习说明"` 提交修改
5. 使用 `git log --oneline` 查看提交记录
6. 使用 `git push` 推送到 GitHub

## 分支练习

创建并切换到新分支：

```bash
git switch -c feature/demo
```

查看所有分支：

```bash
git branch
```

切换回主分支：

```bash
git switch master
```

合并练习分支：

```bash
git merge feature/demo
```

## SSH 连接 GitHub

测试当前电脑是否可以通过 SSH 连接 GitHub：

```bash
ssh -T git@github.com
```

如果看到类似下面的提示，说明 SSH 配置成功：

```text
Hi 用户名! You've successfully authenticated, but GitHub does not provide shell access.
```

## 备注

这个仓库主要用于练习，不追求代码功能完整。建议每次练习只做一个小修改，并写清楚 commit message，这样以后查看历史记录时会更容易理解每一步做了什么。
