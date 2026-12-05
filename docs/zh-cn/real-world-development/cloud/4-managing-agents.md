---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前几个练习中，您让 Copilot 云智能体处理了三项改进用户体验和添加功能的任务。云智能体会异步自主工作，但监控这些任务仍然很重要。

有多种工具可以管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心中，您可以查看所有具有未关闭拉取请求 (PR) 的智能体任务，了解它执行的操作，还可以引导正在进行的会话。

本课将介绍如何：

- 使用智能体页面监控云智能体任务。
- 在会话进行中引导智能体添加新功能。

## 场景

将任务分配给智能体以实现高对比度模式后，团队意识到也可以顺便添加浅色模式。网站正在更新样式并添加切换功能，因此一并实现浅色模式也很合理。现在需要引导智能体，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

先查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。这里应会显示您分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的工作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 具体显示的步骤会因 Copilot 当前的工作状态和执行方式而异。

4. 同时留意右侧的拉取请求 (PR) 面板。您可以在这里查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

现在已经了解正在运行的任务，接下来请智能体在实现高对比度模式的同时，也添加浅色模式。

1. 选择与添加高对比度模式相关的会话。会话标题可能因 Copilot 使用的名称和当前工作状态而异。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成设置并开始工作。出现类似以下内容的消息时，就表示已开始处理。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示“Steer active session while Copilot is working”对话框的屏幕截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。它会先完成发送消息时正在执行的步骤，然后将新要求加入工作流程。

这同样需要几分钟，您可以利用这段时间回顾到目前为止学到和体验的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，也就是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这个控制中心中，您可以跟踪所有正在进行和已完成的任务、审查智能体正在执行的工作，还可以调整会话的范围或提供额外指导。

您了解了以下概念：

- 使用 mission control 和智能体页面监控云智能体任务。
- 引导正在进行的会话添加新功能。

Copilot 正在完成无障碍功能的工作。接下来，您将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
