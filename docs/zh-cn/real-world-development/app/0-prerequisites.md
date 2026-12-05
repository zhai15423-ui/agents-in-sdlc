---
title: "第 0 课 - 先决条件"
description: "为 GitHub Copilot app 课程做好准备：安装 Tailspin Toys 项目所需的 Node.js，并根据模板创建自己的存储库副本。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app 是一款桌面应用，是管理 Copilot 和 GitHub 工作的中心位置。它可以快速访问问题和拉取请求，当然也可以用来构建项目。本研讨会中，您将在本地使用 GitHub Copilot app 更新基于 Astro 构建的 Tailspin Toys 应用。开始前，先确认本机已安装 Node.js，然后再安装 Copilot app。

本课将介绍如何：

- 安装 Node.js，以便在本机运行项目测试。
- 根据模板创建自己的 Tailspin Toys 项目副本。

## 安装 Node.js

有几节课会要求智能体在本地构建功能并运行 Tailspin Toys 测试套件，这需要安装 **[Node.js][nodejs]**，它是项目唯一需要的运行时。请安装当前的 **LTS** 版本。

所有平台上最简单的方式都是使用官方安装程序：

1. 在操作系统中打开终端，例如 Windows Terminal、macOS 终端或平时使用的终端。
2. 运行以下命令，检查已安装的 Node.js 版本：

    ```shell
    node --version
    npm --version
    ```

3. 如果两个命令都能成功运行，并且 Node.js 满足项目 README 和 `package.json` 中的要求，可以跳到下一节。

> [!TIP]
> 只有在尚未安装 Node.js 或需要更新时，才需要执行这些步骤。

4. 打开 [Node.js 下载页面][node-download]。
5. 下载适用于操作系统的 **LTS** 版本。
6. 运行安装程序并接受默认设置。在 Windows 上，保持选中 **Add to PATH** 选项。
7. 安装完成后，打开一个新的终端窗口。
8. 在新终端中运行以下命令，确认安装成功：

    ```bash
    node --version
    npm --version
    ```

9. 终端应会显示已安装的 Node.js 和 npm 版本。

> [!IMPORTANT]
> Copilot app 中的智能体也必须能够运行 `node --version` 和 `npm --version`。在常用终端中运行成功，并不表示 app 一定能访问这些命令。安装 Node.js 或更改 PATH 后，请完全退出并重新打开 app。如果会话中仍无法运行其中任一命令，请先按照[会话环境故障排除步骤][session-environment]操作。

> [!IMPORTANT]
> 每个工作树都需要安装项目依赖项和 Playwright Chromium，才能运行端到端 (E2E) 检查。准备工作树时请遵循 Tailspin Toys 存储库 README，并在批准安装请求前进行审查。

## 设置练习存储库

您将在 Tailspin Toys 项目副本中进行操作。现在根据[模板存储库][template-repository]创建项目。新存储库会包含练习所需的全部文件，安装 app 时会连接此存储库。

1. 在新的浏览器窗口中，打开本练习的 GitHub 存储库：`https://github.com/github-samples/tailspin-toys`。
2. 在练习存储库页面上选择 **Use this template**，然后选择 **Create a new repository**，创建自己的存储库副本。

    ![下拉菜单中选中了 Create a new repository 的 Use this template 按钮](../../../_images/app-0-use-template.png)

3. 如果您正在参加由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可以在您有权使用 GitHub Copilot 的组织中创建新存储库。

    ![使用 github-samples/tailspin-toys 模板并已填好存储库名称的 Create a new repository 表单](../../../_images/app-0-create-repository.png)

4. 记下新存储库的路径（**organization-or-user-name/repository-name**），稍后会在练习中用到。

> [!NOTE]
> 从模板创建存储库时，系统会自动添加一组 GitHub 问题作为待办事项。整个研讨会都会使用这些问题，无需自行创建。

请使用工作坊模板创建全新的存储库副本，其中包含存储库指令、应用代码、测试、quality-checks 技能和现有画布扩展。研讨会中将自定义技能并创建 QA 智能体。如果使用旧副本，请向活动导师确认是否包含所需文件。

## 总结和后续步骤

环境已准备就绪。本课中，您：

- 安装了 Node.js，以便在本机构建和测试项目。
- 根据模板创建了自己的 Tailspin Toys 存储库副本。

接下来，[安装 GitHub Copilot app][next-lesson]、连接刚创建的存储库并熟悉工作区。

## 资源

- [下载 Node.js][node-download]
- [从模板创建存储库][template-repository]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#从问题启动会话
