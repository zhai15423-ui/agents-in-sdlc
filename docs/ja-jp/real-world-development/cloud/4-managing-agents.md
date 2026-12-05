---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、ユーザー体験の改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期に自律して動作しますが、タスクを監視することも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理するためのツールがいくつかあります。この Mission control では、オープンなプルリクエスト (PR) があるエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに追加のガイダンスを与えたりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに指示を追加し、機能を依頼します。

## シナリオ

ハイコントラスト モードを作成するようエージェントに依頼した後、チームはライト モードも追加するとよいと気づきました。サイトのスタイルとモード切り替えを更新しているため、同時に追加するのが自然です。エージェントの作業に指示を追加し、ハイコントラストに加えてライト モードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左側のペインに表示されるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードベースのドキュメントの更新。
   - ゲームを変更する API の生成。
   - Web サイトへのハイコントラスト モードの追加。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。次のような手順が含まれます。
   - リポジトリからコードをチェックアウトする。
   - Copilot の作業環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するために複数の作業を行う。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを確認し、進行状況をさらに監視できます。

## Cloud agent に作業の方向を伝える

実行中のタスクを確認できたので、cloud agent がハイコントラスト モードに取り組んでいる間に、ライト モードも追加するよう依頼します。

1. ハイコントラスト モードを追加するセッションを選択します。正確なタイトルは、Copilot が付けた名前や現在の作業状況によって異なります。

   ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分間セッションを確認します。次のようなメッセージが表示されたら、作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページの Copilot タスクと「Steer active session while Copilot is working」ダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に組み込むことを確認します。

## Copilot に作業を任せる

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信したときに進行中だった作業が終わると、追加の依頼を進めます。

これにも数分かかります。ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である Copilot agents ページを確認しました。Mission control で、進行中と完了済みのタスクを追跡し、実行中の作業を確認し、進行中のタスクに指示を追加できます。

次の内容を確認しました。

- Mission control とエージェント ページを使って cloud agent のタスクを監視しました。
- 進行中のセッションに指示を追加し、機能を依頼しました。

Copilot がアクセシビリティ機能を完成させている間に、次は Copilot が作成したプルリクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
