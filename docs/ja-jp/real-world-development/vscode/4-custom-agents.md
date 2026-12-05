---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に合わせた専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを作成し、エージェントを定義します。焦点を絞った命令、ベスト プラクティス、コーディング パターン、分野固有の知識を Copilot に与えることで、特定の種類の作業を効果的に進められます。チームの知識を再利用できるエージェントにまとめることもできます。たとえば、[WCAG][wcag] への準拠を徹底するアクセシビリティ エージェント、安全なコーディング プラクティスに従うセキュリティ エージェント、一貫したテスト パターンを守るテスト エージェントなどです。

カスタム エージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter が必要です。その後に、エージェントの動作、専門知識、命令を定義する Markdown プロンプトを記述します。

### カスタム エージェントと agent skill の比較

カスタム エージェントと [agent skill][agent-skills-concept] には、概念上の共通点があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。分かりやすい違いは、**カスタム エージェントは作業者、スキルはツール**ということです。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、作業の一部としてスキル (場合によってはほかのエージェント) を連携させます。このラボでは、アクセシビリティ カスタム エージェントがアクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業の一部として、プルリクエスト ワークフロー用のスキルや、テストを実行・管理するスキルなどを呼び出す場合があります。

> [!NOTE]
> カスタム エージェントを作る唯一の正しい方法はありません。AI のほかの使い方と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを使えるようにしたいと考えています。最近のユーザー フィードバックでは、現在のダーク テーマはテキストと背景色のコントラストが不十分で、読みにくいと指摘されています。この問題に対応するため、ユーザーが切り替えられるハイコントラスト モードをデザイン チームが求めています。

アクセシビリティは重要なため、できるだけ早く実装します。機能を生成するためにカスタム エージェントを使いましょう。

この演習では、次のことを行います。

- 既存のアクセシビリティ カスタム エージェントを確認します。
- Copilot Chat でアクセシビリティ エージェントを使い、ハイコントラスト モードを実装します。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ用のカスタム エージェントはすでに用意されています。Copilot をどのように導くか理解するため、内容を確認しましょう。

codespace に戻り、アクセシビリティ作業用に `main` から新しいブランチを作成して切り替えます (演習 3 のフィルタリング PR とは分けて作業します)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドがある YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには、`name` と `description` を含む frontmatter が必要です。

3. 続けて、次の内容を示すセクションを読みます。
   - アクセシブルな Web サイトのコードを生成する際の主な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## Copilot Chat でカスタム エージェントを使う

VS Code では、`.github/agents` にあるカスタム エージェントが Copilot Chat ビュー下部の agent dropdown に表示されます。カスタム エージェントを選ぶと、会話にそのエージェントの命令とツールが適用されます。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に、codespace に戻って Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所で手順を説明します。

1. Chat ビューの agent dropdown で **Agent** がまだ選択されていない場合は選択します。

   ![Chat ビューで agent を選択する画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部の agent dropdown を選択します。アクティブなエージェントが表示されます。既定の設定は **default** です。
3. 利用可能なエージェントから **Accessibility agent** を選択します。
4. アクセシビリティ エージェントに次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調査し、変更を提案してプロジェクト ファイルを編集します。編集内容は、パスと差分とともにチャットに表示されます。
6. 編集が追加されると、**Files changed** の表示が更新され、エージェントが変更したファイルを確認できます。

> [!NOTE]
> この作業には数分かかる場合があります。Copilot は実際にリポジトリを変更します。作業中、Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

次の演習では、進行中の作業をレビューし、Copilot に追加の指示を送ります。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせて調整する専門的な AI アシスタント、GitHub Copilot の[カスタム エージェント][custom-agents]を確認しました。カスタム エージェントにチームの知識と標準をまとめ、特定の種類の作業をより効果的に進めるよう Copilot を導けます。

次の内容を確認しました。

- カスタム エージェントの定義方法。
- Copilot Chat の agent mode でカスタム エージェントを使う方法。

次は、同じセッションにライト モードの切り替えも追加するよう依頼しながら、エージェントの作業を[監視して調整します][next-lesson]。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの設定][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
