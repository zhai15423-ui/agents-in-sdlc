---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

多くの組織は、技術的負債に悩んでいます。未解決のセキュリティ問題、更新が必要なレガシ コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加といったタスクを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかるタスクを任せることで、開発プロセスを速め、開発者がより大きな課題に集中できるようになります。

Copilot cloud agent では、次のことを確認します。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- issue の範囲を明確にする重要性。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを作成した委託チームが、ドキュメントを十分に整備しませんでした。実際、ドキュメントはほとんどありません。まず、アプリケーションのエクスポート関数すべてに TSDoc の doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリのほかのゲームを表示すれば、ユーザーが閲覧を続けられます。まずは、UX の受け入れテストに使える簡単な実装を希望しています。この作業は現在ブロックされていますが、ほかに優先度の高い issue もあります。

どちらも、優先順位が下がりやすいタスクの例です。Copilot cloud agent に割り当てると、非同期に作業を進めてもらえます。その間、開発者は別のタスクに取り組み、あとで結果をレビューできます。

## GitHub Copilot cloud agent とは

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法などがあります。割り当てると Copilot は進捗を追跡するドラフト プルリクエストを作成し、環境をセットアップしてタスクを始めます。作業中や完了後に Copilot のセッションを確認できます。提案された解決方法のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした命令の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見単純な操作にも複雑さが隠れています。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整します。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習では、カスタム命令と、その働きを確認しました。カスタム命令の演習をすでに完了した場合は `.github/copilot-instructions.md` を使ったことがあります。まだの場合は、cloud agent に作業を割り当てる前に、このリポジトリに含まれる命令ファイルを読み、後でその影響を確認しましょう。

GitHub の Web UI または起動済みの codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc の doc comment に関する要件に注目してください。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter を確認します。この命令は `**/*.test.ts` ファイルに適用されます。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てると、作成されたプルリクエストに TSDoc の doc comment、TypeScript の規約、コメント ヘッダーがあるかを確認できます。これらの命令ファイルが影響しています。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境をセットアップする

誰が作業する場合でも、コードの作成には、環境の準備とセットアップ スクリプトの実行が必要です。Copilot もソフトウェア エンジニアのように作業するため、タスクを割り当てる際に同じ準備が必要です。

Cloud agent は、作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップ ワークフロー][setup-workflow]を作成すると、作業前に実行される環境をカスタマイズできます。必要な開発ツールと依存関係を使用できるようになります。このラボの流れをスムーズにして学習の機会を提供するため、あらかじめ設定されています。単一の Astro アプリで、Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー、マイグレーションとシードが済んだ SQLite データベースを使えるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に対して最低限の権限を設定します。Copilot は操作用の独自トークンを受け取ります
    permissions:
      # セットアップ手順の一部としてリポジトリをクローンする場合 (依存関係のインストールなど) は `contents: read` が必要です。クローンしない場合は、手順の完了後に Copilot が自動でクローンします
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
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

      # ローカルの SQLite データベースをマイグレーションし、シードを追加してビルドとテスト用データを準備します
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフロー ファイルと似ていますが、いくつか重要な点があります。

- `copilot-setup-steps` という 1 つのジョブがあります。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot の実行を待たずに、正常に実行されるかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、多くのプロジェクトでは情報が古かったり不足していたりします。この種の技術的負債が放置されると、生産性が低下し、コードベースの保守や新しい開発者の受け入れが難しくなります。Copilot はドキュメントの作成を得意とするため、この作業は Copilot cloud agent に適しています。バックグラウンドでドキュメントを作成してもらい、後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に PR がない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が TODO リストを作成したことを確認します。

> [!NOTE]
> Copilot の TODO リストが PR に表示されるまで、数分かかることがあります。Copilot が環境を準備し (先ほどのワークフローを実行し)、プロジェクトを分析して、問題への最適な取り組み方を判断しています。

13. TODO リストを読み、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が見つからない場合は、ウィンドウを更新してください。

16. ライブ セッションをスクロールして、Copilot が問題に取り組む様子を確認します。コードを調査して状態を把握し、計画を決めるために検討してからコードを作成します。

作業には数分かかる場合があります。Copilot cloud agent の主な目的の 1 つは、非同期に作業して、開発者が別のタスクに集中できるようにすることです。その機能を使って、もう 1 つのタスクを cloud agent に割り当ててから、こちらではアプリに機能を追加するコードに取り組みます。

## ゲームの詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の大きな利点は、作業を分けられることです。デザイン チーム向けの関連ゲームの表示に時間がかからないとしても、その時間をほかのタスクに使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. 空のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、最初のコメントに 👀 が表示され、Copilot が作業を始めたことを確認できます。

![issue で Copilot が目の絵文字を使って作業中を示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目のリクエストに取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するため、常時監視する必要はありません。完了後にレビューします。次は、カスタム エージェントの作成と使用を確認しましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に issue を割り当てて非同期に作業させることができます。技術的負債への対応、新機能の作成、別のフレームワークからのコード移行などを任せられます。

次の内容を確認しました。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- issue の範囲を明確にする重要性。
- issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業している間に、次はカスタム エージェントの作成と使用を確認します。[Copilot cloud agent では MCP サーバー][cloud-agent-mcp]と、先ほどの演習で扱ったカスタム命令も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
