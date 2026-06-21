# 源代码管理使用教程

本文档记录本项目在 VS Code 和 Git 中的基础使用流程，适合第一次提交、日常修改、连接远程仓库时参考。

## 当前项目状态

本项目已经是一个 Git 仓库：

- 当前分支：`main`
- 远程仓库：暂未配置
- 项目文件：尚未做第一次提交
- `.env`：已被 `.gitignore` 忽略，不会被提交
- `.mokioclaw/`：已被 `.gitignore` 忽略，不会被提交

`.env` 中包含 API Key 等敏感信息，不能提交到 Git 仓库。

## VS Code 源代码管理面板

VS Code 左侧的“源代码管理”面板就是 Git 的图形界面。

常见状态含义：

| 状态 | 含义 |
| --- | --- |
| `U` / `Untracked` | 新文件，Git 还没有管理 |
| `M` / `Modified` | 已管理文件被修改 |
| `A` / `Added` | 已暂存的新文件 |
| `D` / `Deleted` | 文件被删除 |

可以在源代码管理面板中：

1. 点击文件查看改动。
2. 点击文件旁边的 `+` 暂存文件。
3. 在提交信息框输入本次修改说明。
4. 点击“提交”完成一次版本保存。
5. 配置远程仓库后，可以点击“同步更改”或“推送”。

## 第一次提交项目

在 VS Code 终端进入项目根目录：

```powershell
cd "D:\zhuomian\大模型学习资料\B站_木乔_Mokio\MokioAgent-master"
```

查看当前状态：

```powershell
git status
```

确认 `.env` 没有出现在待提交文件列表中。

添加所有应该纳入版本管理的文件：

```powershell
git add .
```

再次检查状态：

```powershell
git status
```

提交第一个版本：

```powershell
git commit -m "Initial commit"
```

## 中文文件名显示乱码的处理

如果 `git status` 中中文文件名显示成转义字符，可以执行：

```powershell
git config --global core.quotepath false
```

执行后，Git 终端中的中文路径会更容易阅读。

## 日常开发流程

每次修改代码后，推荐按以下流程操作。

查看当前有哪些改动：

```powershell
git status
```

查看具体改动内容：

```powershell
git diff
```

暂存指定文件：

```powershell
git add src/mokioclaw/core/agent.py
```

或者暂存全部改动：

```powershell
git add .
```

提交本次修改：

```powershell
git commit -m "描述这次修改做了什么"
```

示例：

```powershell
git commit -m "Fix agent startup configuration"
```

## 连接 GitHub 或 Gitee 远程仓库

先在 GitHub 或 Gitee 创建一个空仓库，然后复制仓库地址，例如：

```text
https://github.com/你的用户名/MokioAgent.git
```

添加远程仓库：

```powershell
git remote add origin https://github.com/你的用户名/MokioAgent.git
```

第一次推送：

```powershell
git push -u origin main
```

以后推送只需要：

```powershell
git push
```

## 拉取远程更新

如果远程仓库有别人提交的新内容，使用：

```powershell
git pull
```

如果是在新电脑上第一次下载项目，使用：

```powershell
git clone 仓库地址
```

## 不应该提交的文件

本项目 `.gitignore` 中已经忽略了这些内容：

```text
.env
.mokioclaw/
.pytest_cache/
__pycache__/
*.pyc
.agent-sync/
.agent-sync-store/
```

重点注意：

- `.env` 包含真实 API Key，不能提交。
- `.env.example` 是配置模板，可以提交。
- `.mokioclaw/` 是 Agent 运行产生的工作目录、trace、checkpoint 等内容，一般不提交。

## 推荐的首次操作

如果你现在准备把项目纳入版本管理，可以执行：

```powershell
git config --global core.quotepath false
git status
git add .
git commit -m "Initial commit"
```

如果已经创建了远程仓库，再继续执行：

```powershell
git remote add origin 你的仓库地址
git push -u origin main
```
