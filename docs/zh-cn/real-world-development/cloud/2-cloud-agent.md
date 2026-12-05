---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云智能体可以自主执行更新代码和添加功能等任务。任务完成后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给智能体，加快开发流程，让开发人员专注于更重要的工作。

本练习将介绍如何使用 Copilot 云智能体：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围明确的问题。
- 将问题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商没有留下完善的文档，事实上，项目中完全没有文档。团队希望先为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队准备改进游戏发现体验。他们希望游戏详情页显示相关游戏，也就是同一类别中的其他游戏。团队暂时不需要完善的实现，只需要能用于验收测试用户体验的版本。目前这项工作受其他高优先级问题阻塞。

这两项任务都可能被不断降低优先级，非常适合分配给 Copilot 云智能体。它可以异步处理任务，让开发人员继续做其他工作，之后再回来审查 Copilot 的成果。

## 认识 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发人员一样在后台执行任务。您可以通过多种方式启动任务，例如[将 GitHub 问题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建一个草稿拉取请求来跟踪进度、设置工作环境并开始处理任务。您可以在任务进行中或完成后查看 Copilot 会话。解决方案准备好供您审查时，Copilot 会在拉取请求中通知您。

## 说明范围明确的重要性

GitHub Copilot 并非魔法，您仍然需要思考。即使看似简单的操作，深入分析后也可能涉及复杂问题，因此[为 Copilot 云智能体设定任务范围时要谨慎][cloud-agent-best-practices]。将它视为 AI 结对程序员：分阶段工作、学习、试验并不断调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令以及它们如何引导 Copilot。如果您已经完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的实际效果；如果还没有，可以现在快速查看。在将工作分配给 Copilot 云智能体前，先只读查看存储库中已有的指令文件，以便稍后观察它们的影响。

在存储库的 GitHub 网页界面中打开以下文件；如果已启动 codespace，也可以在那里查看：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它会将这些说明限定在 `**/*.test.ts` 文件。

在下一节中，将 `Code lacks documentation` 问题分配给云智能体时，可以留意生成的拉取请求是否包含 TSDoc 文档注释、TypeScript 约定和文件注释头。这些要求来自上述指令文件。后续练习会再次检查这些内容。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要特定环境和一些设置脚本，以确保开发工具和依赖项已就绪。将任务分配给以类似软件工程师方式工作的 Copilot 时也是如此。

云智能体使用 [GitHub Actions][github-actions] 执行任务。您可以通过在 `.github/workflows/copilot-setup-steps.yml` 文件中创建[专用设置工作流][setup-workflow]来定制环境，让智能体在开始工作前使用所需的开发工具和依赖项。此练习已预先配置好工作流，以便顺利完成课程并了解相关机制。它会为单体 Astro 应用提供 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及已迁移和填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许您从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为这些步骤设置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果您希望在设置步骤中克隆存储库（例如安装依赖项），需要设置 `contents: read` 权限。如果未在设置步骤中克隆存储库，步骤完成后 Copilot 会自动为您克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流相似，但有几个关键点：

- 它包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意其中的 `workflow_dispatch` 触发器。它允许您从存储库的 **Actions** 选项卡手动运行工作流，以便先确认工作流可以成功运行，而不必等待 Copilot 启动它。

## 添加文档

每个人都知道文档很重要，但多数项目的文档不是过时，就是完全缺失。这类技术债务经常被忽略，会降低工作效率，也让维护代码库或引入新开发人员变得更加困难。幸运的是，Copilot 擅长创建文档，因此很适合处理这类问题。它会在后台生成所需文档，您可以在后续练习中审查成果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 创建空白问题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将问题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新创建的拉取请求 (PR)，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中暂时没有新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，Copilot 应会在 PR 中创建待办列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办列表。在此期间，它正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看 Copilot 列出的任务和计划。
14. 向下滚动拉取请求时间线，查看 Copilot 已开始处理问题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码、理解当前状态、暂停思考并选择合适的计划，以及编写代码。

这可能需要几分钟。Copilot 云智能体的主要优势之一是可以异步执行任务，让我们继续处理其他工作。接下来会利用这一点：先分配第二项任务，然后编写代码为应用添加功能。

## 在游戏详情页中添加相关游戏

如前所述，GitHub Copilot 云智能体的一大优势是可以拆分工作：您专注于一组任务，而它处理另一组。即使为设计团队添加相关游戏部分不一定要花很长时间，您仍然可以将这段时间用于其他工作。现在就把任务分配给 Copilot 云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新问题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为：`Show related games on the game details page`
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将问题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，您会在问题中的第一条评论旁看到一组 👀，表示 Copilot 已开始处理任务。

![Copilot 使用眼睛表情符号表示正在处理问题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在后台处理第二项请求。它的工作方式类似于软件工程师，因此您不需要主动监控，而是在完成后审查结果。现在继续了解如何创建和使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。您可以将问题分配给云智能体，让它异步处理任务。Copilot 可以帮助处理技术债务、创建新功能，或协助将代码迁移到其他框架。

您了解了以下概念：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围明确的问题。
- 将问题分配给 Copilot。

云智能体正在后台处理任务，现在可以继续了解自定义智能体。云智能体[还可以使用 MCP 服务器][cloud-agent-mcp]，并可使用前面模块中介绍过的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
