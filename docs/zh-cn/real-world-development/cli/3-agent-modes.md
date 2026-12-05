---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确认实现方案，使用 Autopilot 根据问题构建筛选功能，并在 Interactive 模式下审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们刚刚为项目添加了一项小功能，但更大的更改需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的工作流，帮助我们以正确的方式构建正确的功能。本课是多个课程中的第一课，您将按照常见的智能体开发流程，通过问题生成新功能、确认代码有效、验证功能行为，最后成功合并更改。

> [!NOTE]
> 后续课程会继续使用同一对话和分支。通常会为不同类型的文件创建不同分支或 PR，但为帮助大家专注于核心概念，本研讨会会简化这一流程。

本课将介绍如何：

- 从 GitHub 问题开始新的 Copilot 对话。
- 使用 Plan 模式明确需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

后续课程会继续开发此功能，包括更新存储库指令、自定义现有 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体和创建功能 PR。

## 场景

Tailspin Toys 的游戏目录不断扩展，访客需要按类别和发行商筛选游戏。待办列表中的问题说明了功能需求，但诸如如何组合类别等细节需要在编写代码前达成一致。您将使用 Plan 模式确定这些细节，然后授权 Autopilot 在明确范围内实现功能。

## 背景

将 AI 编码智能体引入开发流程，并不会改变基本原则。事实上，这些原则变得更加重要。大多数开发人员都会遵循类似以下的流程：

1. 从已提交的问题开始，明确需要完成的工作。
2. 制定实现计划。
3. 编写并审查代码。
4. 运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 代码通过审查且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数流程都与上述步骤类似。

遵循此标准流程，可以确保 AI 生成的代码满足需求，并像手动编写的代码一样经过审核。

## 对话模式

**对话模式**决定智能体可以自主执行多少工作。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在各模式间切换：

- **Interactive**：您与智能体协作。智能体提出更改建议并等待您的输入后再继续。
- **Plan**：智能体先制定计划，但不能编辑项目文件。
- **Autopilot**：智能体自主工作，编写代码、运行测试并不断迭代，直到认为任务已完成。

先使用 Plan 模式，审查计划，然后使用 Autopilot 实现计划。

## 从问题开始

开始筛选功能前，返回 Codespace 并确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有问题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的问题。
9. 按 <kbd>C</kbd> 将问题添加到提示中，然后返回 **Session** 选项卡。

请注意，提示现在以 `#7`（或类似编号）开头。使用 `#` 可将 GitHub 问题或拉取请求 (PR) 添加到上下文中。

## 规划筛选功能

规划可以让您在开始实现前确定功能的实现方式。在处理复杂任务时，花一些时间制定计划通常很有帮助。现在切换到 Plan 模式并要求 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式，确认提示框下方的模式指示器显示 **Plan**。
2. 在上一步添加的问题引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会探索项目并确定合适的实现方式，从而制定计划。

3. Copilot 可能会询问筛选功能应如何工作。根据您的偏好回答，没有唯一正确的答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 滚动查看计划内容。
6. 如果计划与您的决定不一致，请让 Copilot 修改相应部分。

## 批准 Autopilot

计划已经制定并审查完毕，现在开始实现。让 Copilot 使用 Autopilot 模式处理任务。

Autopilot 会让 Copilot 不断迭代，直到认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或您所用版本中类似的选项。
2. 确认提示框下方的模式指示器显示 **Autopilot**。
3. 查看 Copilot 如何按照计划生成代码并运行测试。

> [!NOTE]
> 批准后，Copilot 可能会立即开始实现。请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 审查并验证实现

生成代码后，和其他代码一样，必须在合并前进行审查。现在检查代码并运行网站，确认功能正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff` 并检查筛选功能实现和测试。
3. 根据问题和规划时的决定审查结果。
4. 审查代码后，按 <kbd>Esc</kbd> 退出差异视图。
5. 查看项目检查的输出，并要求 Copilot 解决任何失败项。

## 体验新功能

代码看起来没问题，但是否真的能运行？像之前一样启动应用，并通过 Codespaces 转发端口打开网站。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及按计划确认的条件组合筛选。
4. 确认重置筛选和无结果时的行为符合问题要求和您的决定。
5. 返回 Codespace 并让 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

您使用不同的对话模式构建并审查了功能。本课中，您：

- 从 GitHub 问题开始新的 Copilot 对话。
- 使用 Plan 模式明确需求。
- 使用 Autopilot 模式实现新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来将深入了解代码生成，确认它遵循已记录的实践：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
