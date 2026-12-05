---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys で継続する開発ワークフローに、GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、用意されていたフィルタリング issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリング issue から作業を始め、Plan モードで方針を定め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム命令でエージェントを案内し、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 要件、テスト カバレッジ、スキルの結果、ブラウザーでの根拠を評価する品質保証 (QA) カスタム エージェントを作成して選択しました。
- フィルタリングの変更全体をレビューし、フィルタリングの PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使うスラッシュ コマンドを確認しました。

## 作成したもの

このワークショップでは、更新した `main` からそれぞれ別のブランチを作成し、2 つの PR を作りました。

1. **星評価**: 既存の `starRating` と、評価がない場合の状態をゲーム カードに表示します。
2. **フィルタリングと品質確認のワークフロー**: フィルタリングを実装し、命令を更新して機能に適用します。`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルタリングを計画してから PR を作成するまで、同じ会話とブランチを使いました。ワークショップの流れを簡略化するため、作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を介した Copilot によるブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルはユニット テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA はこれらの結果に要件とテスト カバレッジのレビューを加え、PR を作成する前の確認を支援しました。

追加するテストは、実際に不足している部分を補うものであるべきです。QA の実行で新しいテストが不要と判断される場合もあります。マージを許可する前にコードと根拠を確認し、変更後は関係するチェックの結果を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが作業の結果に影響します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP サーバーを設定しました。チームのニーズに合わせてこれらのカスタマイズを会話間で再利用し、調整してください。命令は標準を設定し、スキルは繰り返し実行するタスクを説明し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認します。

タスクに合った**モードとモデル**を選びます。**Plan** は実装前に方針を考えるとき、**Interactive** は範囲を絞った変更を確認しながら進めるとき、**Autopilot** は範囲が明確なタスクを任せるときに使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

開発環境と同様に、コンテキストも重要です。何を作りたいか、なぜ必要か、どのように進めるかを明確に伝えると、結果が変わります。

## さらに試す

主要なワークフローを体験できました。ほかにも、次のような CLI 機能があります。

- `/review` で、コード レビュー エージェントに変更を分析してもらいます。
- `/rubber-duck` で、問題について会話し、別の視点を得ます。
- `/fleet` で、独立したサブタスクを並行して進めます。
- `/worktree` で、別のタスクを分離して作業します。
- `/delegate` で、タスクを Copilot cloud agent に送信します。

## 次のステップ

どのツールも、使い続けることで上達します。本番コード、趣味のコード、いつか作りたいと思っていた小さなアプリなどで活用してください。チームと学びを共有し、チームの経験からも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進んでください。別の作業環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI のコマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
