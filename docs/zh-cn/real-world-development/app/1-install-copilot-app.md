---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，连接根据模板创建的存储库，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款面向智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道开箱即用。它适用于由您并行指导多个智能体的工作流，每个智能体都在独立的工作区中运行；您也可以使用它自动处理重复任务。Node.js 已安装，项目副本也已准备好，接下来安装 app 并连接该存储库。

本课将介绍如何：

- 安装 GitHub Copilot app 并登录。
- 从 GitHub 存储库将项目添加到 app。
- 熟悉工作区，包括模板自动创建的待办事项。
- 尝试快速聊天，了解 app 本身。

## 场景

团队正开始使用 AI 智能体处理不断增长的待办事项。Copilot app 为这类工作提供统一的操作位置：您可以接手问题、运行智能体、审查更改并合并拉取请求。本课会安装并连接 app，帮助您熟悉如何围绕项目开始对话。

> [!NOTE]
> 需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须启用 **GitHub Copilot app** 策略。

## 安装和配置 GitHub Copilot app

要使用 GitHub Copilot app，第一步是安装它。Windows、macOS 和 Linux 都提供相应版本。现在安装 app、完成身份验证并将 Tailspin Toys 存储库添加到 app。

1. 在浏览器中打开 [GitHub Copilot app 下载页面][download-app]。
2. 下载适用于您平台的 app，并按照下载页面上的说明安装。
3. 安装完成后打开 app。
4. 选择 **Sign in to GitHub**，并按照提示使用 GitHub.com 或 GHE.com 账户登录。如果使用具有数据驻留功能的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云账户完成初始设置。然后打开 **Settings**，选择 **Accounts**，再选择 **Add account** 和 **GitHub Enterprise Server**。按照[Enterprise Server 登录指南][ghes-sign-in]中的说明，在浏览器中授权 app。

5. 如果初始设置提供存储库选择，请选择根据模板创建的 Tailspin Toys 存储库。也可以跳过存储库选择，在初始设置完成后再添加项目。
6. 按照提示选择主题，然后完成初始设置。
7. 在侧边栏的 **Sessions** 下查找存储库。如果已经列出，无需重复添加。
8. 如果尚未连接存储库，请选择 **Sessions** 旁边的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认侧边栏中显示了存储库。在此处使用的界面布局中，`tailspin-toys` 等存储库文件夹会归类到 **Sessions** 下，每个存储库下方会显示单独的会话。

## 熟悉工作区

连接项目后，花点时间熟悉界面。侧边栏中有几个主要区域：

- **New**：用于开始新的 Copilot 聊天会话。
- **Pull requests**：通过 app 的 GitHub 原生集成查看拉取请求。您可以浏览和筛选 PR、检查 CI 状态并审查 PR，无需离开 app。
- **Issues**：以相同方式查看问题。您可以浏览和筛选问题，并从问题启动会话。
- **Automations**：保存的智能体任务，可以按计划运行或随时手动运行。它们适用于管理待办列表、定期维护项目或委派其他繁琐工作。总结课程会将自动化作为后续学习内容，而不是另一项研讨会练习。
- **Customize**：向 Copilot app 添加功能和工具，例如 MCP 服务器、插件、技能及其他组件。稍后会使用它配置 Playwright MCP。
- **Chats**：用于提问和头脑风暴的轻量对话，无需创建分支或工作区。开始首次聊天后，此部分才会出现。如果尚未显示，请选择 **Sessions** 旁边的 **+** 开始第一次聊天。
- **Sessions**：用于管理存储库文件夹及其智能体会话。选择存储库名称（例如 `tailspin-toys`）可打开存储库视图；选择存储库下方的会话可返回该对话。每个会话都在独立的工作区中运行，因此可以同时运行多个会话而不会互相影响。添加星级评分时会开始第一个会话。

继续研讨会时，您会逐步了解这些工作区功能。

> [!TIP]
> 不确定某项功能如何使用，或某件事是否可行时，可以直接询问 Copilot，它会帮助您了解操作方法。

### 查找模板创建的待办问题

大多数项目都会有待办事项，Tailspin Toys 也不例外。现在查看创建模板时自动生成的待办问题。

1. 在侧边栏的 **Sessions** 下，选择 Tailspin Toys 存储库文件夹，不要选择其下方的单个会话。然后在存储库顶部导航中选择 **Issues**。
2. 根据标题查找以下问题，不要假设它们的编号固定：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择一个问题查看详情。每个问题都可以作为启动智能体会话的入口。完成第一个快速更改后，将从筛选问题开始工作。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示添加到 Copilot app 的存储库中的项目。若要查看其他存储库的工作项，请将它们添加到 app。

## 尝试快速聊天

熟悉 app 的一种好方法是向它询问 app 自身的功能。**快速聊天**正适合此类问题。快速聊天可以提问或头脑风暴，无需创建分支或工作树，非常适合快速、一次性的问题，无需启动会话。

1. 在侧边栏中选择 **Chats** 旁边的 **+**，开始新的聊天。如果尚未显示 **Chats**，请先选择 **Sessions** 旁边的 **+** 开始第一次聊天；之后 **Chats** 就会出现。
2. 询问 app 会话的工作方式：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 在对话视图中阅读回复。您会了解到每个会话都在独立的 Git 工作树中运行，因此可以并行运行多个智能体而不让更改互相冲突。您可以继续对话，也可以随时开始新的聊天。

## 总结和后续步骤

恭喜，您已安装 GitHub Copilot app、连接项目并熟悉工作区。本课中，您了解了如何：

- 安装 app 并登录 GitHub。
- 从 GitHub 存储库添加项目。
- 熟悉工作区，并在 **Issues** 中查找模板创建的待办问题。
- 使用快速聊天询问一次性问题。

接下来，您将[启动第一个智能体会话][next-lesson]，并在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
