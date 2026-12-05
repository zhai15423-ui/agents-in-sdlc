---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "查看存储库指令、添加文档标准，并将其应用到筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，就应确保 Copilot 能获取相应指导。[指令文件][instruction-files]不仅描述需要编写什么代码，也说明代码应如何组织。筛选功能已经完成，现在将查看 Copilot 使用的指令、添加文档标准，并将其应用到代码中。

本课将介绍如何：

- 了解存储库指令和按路径应用的指令文件如何提供给智能体。
- 更新指令文件，确保遵循编码标准。
- 观察指令文件对代码的影响。

## 场景

Tailspin Toys 和其他优秀的软件开发团队一样，制定了一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值（如适用，也包括可注入的 `db` 参数）。
- 可复用 Astro 组件应说明其 `Props` 接口；代码更改时应同步更新注释。
- 应保留现有格式和 lint 指南。

通过使用指令文件，可以确保 Copilot 获取正确的信息，并按照这些实践执行任务。

## 指令文件

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解您的编码风格和要求。它可以引导 Copilot 提供更符合需求的建议和代码片段。您可以指定首选的编码约定、库，甚至希望添加的注释类型。您可以为整个存储库创建指令，也可以为特定文件类型创建指令，以提供任务级上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md`：每次针对该存储库向 Copilot 发送请求时都会包含的单个指令文件。它适合放置适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：可为特定语言、文件类型或任务提供指导的指令文件。

> [!NOTE]
> 其他自定义指令格式及其支持情况会因环境而异。依赖特定格式前，请查看[自定义指令支持参考][custom-instructions-support]。

## 浏览本项目中的自定义指令文件

起始项目中已包含一组指令文件。在进行更改之前，先查看现有内容。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件内容，注意项目简介和编码指南。Copilot 在此存储库中的每次交互都会应用这些指令。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中有 Astro、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段；它会设置一个 glob，用来确定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它链接到的其他指令文件和项目现有文件。通过这种方式，可以拆分并复用指令，还可以为 Copilot 提供参考示例。

## 更新指令文件以符合团队指南

现有文件已经很有帮助，但还缺少一项要求。现在修改核心 `copilot-instructions.md`，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，通常在第 35 行附近。
2. 在该部分末尾添加以下项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时加载新指令。

1. 如果筛选对话仍处于打开状态，请输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录中，恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认它们准确描述代码。

## 总结和后续步骤

您了解了 Copilot CLI 如何读取指令文件中的上下文，并为功能添加了新的项目标准。本课中，您：

- 了解了存储库指令和按路径应用的指令文件如何提供给智能体。
- 更新了指令文件，确保遵循编码标准。
- 观察了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保以一致的方式运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot：指令文件和其他资源合集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
