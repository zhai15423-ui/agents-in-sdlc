---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，结合问题要求、quality-checks 技能和 Playwright MCP 进行质量验证。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

您已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中检查筛选功能。现在将这两种能力整合到自定义智能体中，创建一套明确的 QA 流程。

本课将介绍如何：

- 了解自定义智能体如何与说明、技能和 MCP 工具协作。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，并让它根据筛选问题审查结果。

## 场景

Tailspin Toys 希望在创建拉取请求 (PR) 前，使用统一流程审查需求、代码质量、自动检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA 流程，并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是使用 Markdown 配置的 Copilot 专用角色。配置文件说明智能体的用途、指令和可用工具。在本研讨会中，您将在 `.github/agents/qa.agent.md` 中定义 QA 角色，然后在 Copilot CLI 中选择该角色。

之前使用的自定义项各有不同用途：存储库指令描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置则告诉 Copilot 如何使用这些能力来评估要求并报告发现。QA 配置不会取代其他功能，也不需要启动另一个对话。

## 创建 QA 配置

创建功能 PR 前，让 Copilot 创建一个可复用的 QA 配置。该配置会定义 QA 应执行的检查和必须遵循的限制。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 让默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，先检查配置，确认 Copilot 记录了预期的 QA 流程和边界。这样可以避免智能体在您只希望验证功能时进行不完整或范围过大的更改。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 查看 frontmatter。`description` 为必填项；`name` 是可选项，但添加它可以设置清晰的显示名称。
3. 阅读配置说明，确认 QA 会先查看需求、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据、修改实现代码前会先询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置缺少任何职责或边界，请先让默认智能体修订，再继续。

## 根据问题运行 QA

Copilot CLI 会在对话启动时加载项目智能体。创建配置后，恢复同一个筛选对话，再选择 QA，让它使用现有上下文中的问题和规划决策。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建的智能体可能不会立即出现在可用列表中，但仍可使用上述命令启用。

2. 使用以下提示让 QA 智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体将开始工作。
4. 完成后，阅读它生成的报告。

## 总结和后续步骤

您添加了可复用的专家角色，并审查了它的工作。本课中，您：

- 了解了自定义智能体如何与说明、技能和 MCP 工具协作。
- 创建并检查了 QA 配置。
- 选择 QA 智能体并审查了它根据筛选问题生成的结果。

实现、技能更新、QA 配置、测试和验证报告现已准备就绪，可以接受审查。接下来，您将[汇总这些内容并创建功能 PR，然后使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
