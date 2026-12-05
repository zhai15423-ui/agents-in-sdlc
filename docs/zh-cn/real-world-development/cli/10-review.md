---
title: "第 10 课 - 回顾和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

您已在 Tailspin Toys 的连续工作流中使用 GitHub Copilot CLI。本次研讨会中，您：

- 准备了 Codespace、安装 Copilot CLI、探索项目，并找到了已创建的筛选问题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选问题开始，使用 Plan 模式明确实现方案、使用 Autopilot 模式构建功能，并在 Interactive 模式下审查结果。
- 使用自定义指令引导智能体，定制现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并使用它在真实浏览器中体验筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于管理上下文、模型、共享和可选云端委派的斜杠命令。

## 已交付的功能

本研讨会包括两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选和质量工作流：** 实现筛选功能、更新说明并将其应用到功能代码、定制 `quality-checks` 报告、创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，您一直使用同一个对话和分支。为简化本研讨会，这些工作合并到了一个 PR 中。

## 不同类型的验证

您使用多种方式检查代码，包括自动化测试、亲自在浏览器中检查，以及通过 MCP 让 Copilot 在浏览器中探索。`quality-checks` 技能运行单元测试、lint 和类型检查，并按您设置的新格式报告结果。QA 将这些结果与需求和测试覆盖率审查结合起来，供 PR 审查时参考。

只有发现实际测试缺口时才需要添加测试。如果 QA 确认不需要新测试，也可能是正确结果。授权合并前，请审查代码和证据；如果代码更改会影响证据，请重新验证。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，您更新了说明、自定义技能、创建 QA 配置并设置 MCP 服务器。可以在不同对话中复用这些自定义项，并根据团队需求进行调整。说明定义标准，技能描述可重复执行的任务，自定义智能体定义专用角色，MCP 服务器则连接外部工具。请检查实际更改和工具结果，而不只是依赖智能体摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 在实现前考虑方案，使用 **Interactive** 对专注的小型更改保持参与，使用 **Autopilot** 处理范围明确的任务。常规编辑可以选择速度更快的模型，复杂任务则可以选择能力更强的模型。

上下文仍然和基础设施一样重要。清楚说明要构建什么、为什么要构建，以及应该如何实现，会显著影响输出。

## 继续探索

您已完成核心工作流。还可以继续了解一些 CLI 功能：

- 使用 `/review` 让代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获得另一种观点。
- 使用 `/fleet` 并行协调独立子任务。
- 使用 `/worktree` 隔离单独的任务。
- 使用 `/delegate` 将任务发送给 Copilot 云智能体。

## 后续步骤

熟练使用任何工具的最佳方式都是持续实践。可以用它处理生产代码、个人项目，或多年来一直想构建的小应用。与团队分享经验，也向团队成员学习。最后，继续探索文档。

如果想继续在终端中扩展 Tailspin Toys，可以学习可选的 [Foundry Backer Concierge 系列课程][foundry]。若想比较其他工作环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
