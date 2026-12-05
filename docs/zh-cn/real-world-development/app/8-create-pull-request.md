---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、指令更新、技能更新、质量保证 (QA) 配置和测试都已保存在同一分支。现在一起审查这些更改并创建拉取请求。之前您亲自合并了星级评分拉取请求 (PR)，这次将让 **Agent Merge** 管理合并流程。

> [!NOTE]
> 通常会将功能、指令更新、技能更新和 QA 智能体拆分到几个独立的 PR 中。为简化本研讨会，您已在同一个会话和分支中完成筛选功能及质量工作流，并会将这些更改放进同一个 PR。

本课将介绍如何：

- 了解 Agent Merge 以及它如何自动管理合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，您使用 Copilot 规划、实现并验证了一项功能。Tailspin Toys 希望自动处理 PR 的剩余工作，同时让开发人员掌握合并授权权。

## 认识 Agent Merge

**Agent Merge** 会在 GitHub Copilot app 中自动处理合并拉取请求所需的剩余工作。启用后，app 中的会话会读取 PR 并处理阻塞项，例如修复失败的持续集成 (CI) 检查、回应审查意见，以及必要时进行 rebase。只要 GitHub 允许，它就会合并 PR。整个过程在后台运行，即使 app 重启也会继续，并会在 PR 合并后自动停止。

到目前为止，都是由您亲自选择 **Merge pull request**。Agent Merge 可以代为处理这部分工作，但要允许它编辑代码或合并 PR，仍需您明确授权。授予合并权限前，请审查允许它执行的操作和当前工作。

## 使用 Agent Merge 管理 PR

代码已经全部创建并审查完毕，现在允许 Agent Merge 管理 PR 流程。

1. 使用智能体选择器选择 **Default agent**。
2. 选择 **Create PR** 旁边的下拉列表。
3. 选择 **Agent Merge**。按钮会变为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮开始流程。仅选择下拉列表中的选项并不会启动该流程。

Agent Merge 会开始处理以下工作：

- 使用标题和说明创建拉取请求。
- 如果会话从一个问题启动，则在 PR 正文中引用该问题。
- 根据需要 rebase，或处理与目标分支之间的合并冲突。
- 监控 CI 流程并确认所有检查都通过。
- 监控其他开发人员或 Copilot 代码审查的反馈，并进行相应更新。
- 在所有检查通过后，按需自动合并 PR。

让 Agent Merge 在所有检查通过后继续合并 PR。

5. 授予合并权限前，先审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁边的下拉列表。
7. 确认 **Merge pull request** 旁边已选中复选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟进进度并处理报告的阻塞项。继续下一课前，确认 PR 状态为 **Merged**；仅启用合并权限或智能体仍在运行，并不代表 PR 已合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护规则或权限要求。继续之前，请先解决这些阻塞项。

## 总结和后续步骤

您已自动处理开发流程中的多个部分，包括生成代码、测试和验证代码，以及管理拉取请求。本课中，您：

- 了解了 Agent Merge 以及它如何自动管理合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，您将[使用现有画布并创建分类画布][next-lesson]，探索更丰富的方式来检查、规划和可视化智能体工作。

## 资源

- [使用 GitHub Copilot app 管理问题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
