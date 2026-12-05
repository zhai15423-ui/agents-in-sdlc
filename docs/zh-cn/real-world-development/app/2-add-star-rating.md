---
title: "第 2 课 - 添加星级评分：快速改进"
description: "在 GitHub Copilot app 中启动第一个智能体会话，小幅修改游戏卡片，并将更改作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

熟悉工作区并尝试快速聊天后，现在可以开始第一个**智能体会话**，对项目进行第一次更改。先从小处着手：游戏数据中已经包含星级评分，但主页的游戏卡片尚未显示评分。您将让智能体显示评分、审查更改，并创建第一个拉取请求。

本课将介绍如何：

- 启动智能体会话并了解会话结构。
- 让智能体对项目进行小而明确的更改。
- 在工作区差异视图中审查更改。
- 在本地运行应用，并在浏览器中确认结果。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，并且该评分已显示在游戏详情页上。不过，主页的游戏卡片目前只显示标题、类别、发行商和描述。作为热身练习，您将让智能体在每张游戏卡片上显示现有评分。这是一个小而独立的更改，非常适合首次使用智能体会话。

## 会话的组成

**会话**是一个在独立工作区中运行的智能体对话。每个会话都有专用的 **Git 工作树和分支**，因此可以同时运行多个会话，例如一个添加功能，另一个修复 bug，而更改不会互相冲突。会话按存储库分组显示在侧边栏中。选择任意会话即可切换到该会话。

会话中有三项内容：与智能体的**对话**；智能体探索和编辑文件时执行的**工具操作**；以及包含差异的**已更改文件**列表。

## 启动会话并请求更改

现在启动新会话，开始探索项目并实现功能。在[设置 app][prior-lesson]时，您已从 GitHub 存储库添加项目。接下来为该存储库创建新会话并提出更改请求。

1. 返回或打开 GitHub Copilot app。
2. 选择侧边栏顶部的 **+**，启动新会话。
3. 为存储库选择 `tailspin-toys`。
4. 在提示框下方选择**新工作树**和 **Interactive** 模式，然后发送以下提示：

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. 按 <kbd>Enter</kbd> 将提示发送给 Copilot。

Copilot app 会先创建一个新的工作树，也就是项目的独立副本，然后探索项目并找到需要更新的文件，最后生成所需代码。您已使用 Copilot app 添加了新功能。

## 审查差异

合并前应审查所有 AI 生成的更改，即使是很小的更改也不例外。现在在 Copilot app 中检查更改。

1. 在 app 右上角选择 **Toggle review panel**。打开的面板中选择 **Changes**，查看已更改的文件和差异。

    ![GitHub Copilot app 顶部工具栏，箭头指向 Create PR 右侧的 Toggle review panel 按钮](../../../_images/app-2-review-panel.png)

2. 应该能看到 `GameCard.astro` 中添加的代码。此文件用于显示游戏卡片详情。代码应类似于以下片段：存在评分时显示评分，`starRating` 为 `null` 时显示“尚无评分”：

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性，因此实际代码可能与示例不同，但整体实现应当相似。

## 检查更改

打开浏览器前，先审查智能体自动运行的检查结果。确认测试覆盖了数字 `starRating` 和 `null` 回退。缺少先决条件或跳过的检查不算通过；批准任何安装请求前，请先进行审查。

当然，不能只阅读代码并假设它可以正常工作。让 Copilot 启动网站，以便在浏览器画布中查看更新后的 UI。

> [!TIP]
> 画布是 Copilot app 中的交互式小组件。稍后会探索自定义画布并创建自己的画布；现在先使用内置的浏览器画布。

1. 使用以下提示，让 Copilot 启动应用并在浏览器画布中打开页面：

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 片刻后，应用会启动，Copilot app 中也会打开浏览器窗口。
3. 确认带评分的游戏卡片显示了满分为五分的评分。
4. 测试完成后，使用以下提示让 Copilot 停止它为本会话启动的开发服务器：

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 创建并合并第一个拉取请求

您已完成新功能，现在可以创建拉取请求 (PR)，将代码合并到现有代码库。

1. 选择右上角的 **Create PR**。
2. 如果系统提示，请选择 **Sign in with your browser**，并按照说明完成身份验证。
3. 如果 Copilot 说明存储库策略要求创建 PR 前关联一个问题，请确认它应遵循该流程。
4. Copilot 会开始创建 PR。
5. 选择聊天上方的 **PR** 气泡，在审查面板中打开 PR。您可以按需审查拉取请求。
6. 准备就绪后，选择 **Ready to merge**。
7. 在新对话框中选择 **Merge pull request**，合并拉取请求。

## 总结和后续步骤

恭喜，您使用 GitHub Copilot app 完成交付了第一个更改。本课中，您：

- 启动智能体会话并了解会话结构。
- 指示智能体对游戏卡片进行小而明确的更改。
- 在工作区差异视图中审查更改。
- 在本地运行应用并在浏览器中确认星级评分。
- 创建 PR 1、审查检查结果并明确合并该 PR。

接下来，您将[从筛选问题开始，使用 Plan 和 Autopilot 模式][next-lesson]实现更大的功能。

## 资源

- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]
- [关于 GitHub Copilot app][about-copilot-app]
- [使用 GitHub Copilot app 管理问题和拉取请求][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
