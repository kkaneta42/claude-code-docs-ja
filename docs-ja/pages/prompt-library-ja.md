---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# プロンプトライブラリ

> Claude Code 用のコピー＆ペーストプロンプト。タスクと役割でタグ付けされています。

これは Claude Code にコピーして使用するプロンプトのライブラリです。試したことのない作業方法を探索したり、どこから始めたらよいかわからない場合に使用してください。

プロンプトは、[一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md)、[ベストプラクティス](https://code.claude.com/docs/ja/best-practices.md)、[Anthropic チームが Claude Code をどのように使用しているか](https://claude.com/blog/how-anthropic-teams-use-claude-code)など、様々な Anthropic ガイドから収集されています。これらはスクリプトではなく、出発点です。プロンプトのタイトルを選択して **このプロンプトが機能する理由** を読むと、その背後にあるパターンを確認できるため、独自のプロンプトを作成できます。

これらのプロンプト例を Claude Code に送信する前に、ファイル名や数値などの詳細を自分のものに置き換えてください。

* **新しいリポジトリで方向性を確認する**: `このコードベースの概要を教えてください。アーキテクチャ、主要なディレクトリ、各部分がどのようにつながっているかを含めてください`
* **なじみのないコードを説明する**: `src/scheduler/queue.ts が何をしているか、データがどのように流れるかを説明してください。図入りの HTML ページにまとめて、ブラウザで開いてください`
* **何かが起こる場所を見つける**: `アップロードされたファイルの種類の検証はどこで行っていますか？`
* **削除する前に何が壊れるかを確認する**: `retryWithBackoff ヘルパーを削除したら何が壊れますか？`
* **コードがどのように進化したかを追跡する**: `internal/auth/session.go のコミット履歴を調べて、どのように、そしてなぜ変化してきたかをまとめてください`
* **開始する前に変更の範囲を決定する**: `設定画面にダークモードの切り替えを追加するには、どのファイルに手を入れる必要がありますか？`
* **コードベースにプロダクト質問をする**: `私は PM です。ユーザーがExport to PDF をクリックしたときに何が起こるのか、UI から結果まで順を追って説明してください`
* **コードに触れる前に複数ファイルの変更を計画する**: `複数通貨に対応できるように決済モジュールをリファクタリングする計画を立ててください。変更するファイルを列挙してください。ただし、まだ何も編集しないでください`
* **インタビューでスペックを作成する**: `ワークスペースごとのレート制限を作りたいです。実装、UX、エッジケース、トレードオフについて、すべてを網羅するまで私にインタビューしてから、スペックを SPEC.md に書き出してください`
* **ミーティングをチケットに変換する**
  * 必要なもの: [claude.ai コネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)または [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)として追加されたイシュートラッカー。
  * `@meeting-notes.md を読んでアクション項目をまとめ、それぞれについて受け入れ基準付きのチケットを自社のイシュートラッカーに作成してください`
* **構築する前にエッジケースをマップする**: `ファイルアップロードのフローについて、デザインでカバーすべきエラー状態、空の状態、エッジケースを列挙してください`
* **モックアップを動作するプロトタイプに変換する**
  * モックアップ画像をペースト、ドラッグ、または @-mention してから、以下を送信してください:
  * `これはモックアップです。表示されているレイアウトと状態に合わせて、クリックして操作できる動作するプロトタイプを作成してください`
* **スクリーンショットから実装して自己チェックする**
  * 必要なもの: Claude が結果をレンダリングしてスクリーンショットを撮る方法。[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md#preview-your-app)にはこれが組み込まれています。ターミナルでは、[Chrome 拡張機能](https://code.claude.com/docs/ja/chrome.md)または Playwright [MCP](https://code.claude.com/docs/ja/mcp.md) サーバーをインストールしてください。
  * デザイン画像をペースト、ドラッグ、または @-mention してから、以下を送信してください:
  * `このデザインを実装し、結果のスクリーンショットを撮って元のデザインと比較し、違いがあれば修正してください`
* **既存のパターンに従う**: `既存の webhook ハンドラーの実装を見てパターンを理解し、同じ方法で決済用の webhook ハンドラーを作成してください`
* **ドキュメント化されていないコードのドキュメントを生成する**: `JSDoc コメントのない src/auth/ 内の公開関数を見つけて、ファイル内で既に使われているスタイルに合わせて追加してください`
* **小さく、明確に定義された機能を追加する**: `/health エンドポイントを追加して、アプリのバージョンと稼働時間を返すようにしてください`
* **小さな内部ツールをゼロから構築する**: `HTML、CSS、素の JavaScript で 3 列のドラッグ＆ドロップ式カンバンボードを作成し、ブラウザで開いてください`
* **イシューをエンドツーエンドで処理する**
  * 必要なもの: [gh CLI](https://cli.github.com) が認証されているか、GitHub が [claude.ai コネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)として追加されていること。
  * `イシュー #312 を読んで修正を実装し、テストを実行してください`
* **コードベース全体でコピーを見つけて更新する**: `「無料で登録」またはそれに近い表現を使っている箇所をすべて見つけ、それぞれを文脈とともに示してから、すべて「無料トライアルを開始」に更新してください。テストとチェンジログはそのままにしてください`
* **過去の例からドキュメントを作成する**: `legal/pia/ にあるプライバシー影響評価を読んで構成と文体を学び、新しいアナリティクス連携について新しいものを作成してください`
* **テストを書き、実行し、失敗を修正する**: `app/parsers/feed.py のテストを書いて実行し、失敗があれば修正してください`
* **テストから実装を駆動する**: `まずパスワードリセットのフローのテストを書き、テストが通るまで実装してください`
* **カバレッジレポートからギャップを埋める**: `coverage/coverage-summary.json を読み、カバレッジが最も低いファイルにテストを追加して、各ファイルが 80% を超えるようにしてください`
* **コードベース全体でパターンを移行する**: `古いロギング API から構造化ロガーへすべて移行してください。変更が必要な箇所をすべて特定してから、変更を加えてください`
* **コードを別の言語に移植する**: `この Python モジュールを Rust に移植してください。公開 API とテストの挙動は変えないでください`
* **測定可能なターゲットに対して最適化する**: `検索クエリを最適化して、p95 レイテンシを 2s から 500ms 未満に下げてください`
* **正確なビジュアルバグを修正する**: `モバイルで、ログインボタンがカードの枠線から 20px はみ出しています。修正してください。`
* **コミットする前に変更をレビューする**: `コミットしていない変更をレビューして、コミット前に危険そうな箇所があれば指摘してください`
* **プルリクエストをレビューする**
  * 必要なもの: [gh CLI](https://cli.github.com) が認証されているか、GitHub が [claude.ai コネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)として追加されていること。
  * `PR #247 をレビューして変更内容をまとめ、懸念点があれば列挙してください`
* **適用する前にインフラストラクチャの変更をレビューする**
  * プラン出力をプロンプトに最初にペーストしてから、以下を送信してください:
  * `これは私の Terraform plan の出力です。これは何を実行しますか？問題を引き起こしそうなものはありますか？`
* **サブエージェントでセキュリティレビューを実行する**: `サブエージェントを使って src/api/ のセキュリティ上の問題をレビューし、見つかったことを報告してください`
* **正式なレビューの前に問題をキャッチする**: `launch-post.md を根拠のない主張、出典の欠落、ブランドガイドラインの問題の観点でレビューし、法務に回す前に修正すべき点を列挙してください`
* **間違ったアプローチを修正する**: `それは違います。関数のシグネチャは後方互換性を保つ必要があります。別のアプローチを試してください`
* **変更の範囲を絞る**: `やりすぎです。src/forms/ のバリデーションロジックへの変更だけを残して、それ以外の編集は元に戻してください`
* **修正をルールに変える**: `このプロジェクトは名前付きエクスポートを使っているのに、デフォルトエクスポートを使うことが繰り返されています。同じことが起きないように CLAUDE.md にルールを追加してください`
* **マージコンフリクトを解決する**: `このブランチのマージコンフリクトを解決し、それぞれの側から何を残したかを説明してください`
* **生成されたメッセージでコミットする**: `私が行った内容を要約したメッセージで、これらの変更をコミットしてください`
* **チケットからプルリクエストを開く**
  * 必要なもの: [claude.ai コネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)または [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)として追加されたイシュートラッカー。
  * `自社のイシュートラッカーでログインのタイムアウトに関するチケットを見つけて、それを実装する PR を作成してください`
* **git 履歴からリリースノートを作成する**: `v2.3.0 と v2.4.0 を比較して、機能追加、修正、破壊的変更ごとにまとめたリリースノートの草案を作成してください`
* **CI ワークフローを書く**: `main へのプッシュごとにテストを実行してステージングにデプロイする GitHub Actions ワークフローを書いてください`
* **失敗したテストを見つけて修正する**: `UserAuth のテストが失敗しています。原因を調べて修正してください`
* **報告されたエラーを調査する**: `/api/settings でユーザーに 500 エラーが発生しています。調査して何が起きているか教えてください`
* **ビルドエラーを根本から修正する**
  * エラー出力をプロンプトに最初にペーストしてから、以下を送信してください:
  * `これはビルドエラーです。根本原因を修正し、ビルドが成功することを確認してください`
* **本番インシデントを調査する**: `1 時間前からチェックアウトのエンドポイントが 500 を返すようになりました。ログ、最近のデプロイ、設定の変更を確認して、最も可能性の高い原因を教えてください`
* **コンソールスクリーンショットから診断する**
  * スクリーンショットをペースト、ドラッグ、または @-mention してから、以下を送信してください:
  * `これは自社の Kubernetes ダッシュボードのスクリーンショットです。この Podが失敗している理由を順を追って説明し、修正するための正確なコマンドを教えてください`
* **平易な言葉でログをクエリする**
  * 必要なもの: [claude.ai コネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)または [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)として追加されたデータウェアハウスまたはログストア。
  * `過去 24 時間の認証サービスのログイン失敗をすべて表示してください。クエリを書いて実行し、目立つ点を教えてください`
* **データファイルを分析する**
  * ファイルをプロンプトにドラッグするか、以下のパスを独自の @-mention に置き換えてください:
  * `@reports/q1-signups.csv を読んで主なパターンを要約し、結果をグラフ入りの HTML ページに書き出して、ブラウザで開いてください`
* **パフォーマンスデータからバリエーションを生成する**
  * ファイルをプロンプトにドラッグするか、以下のパスを独自の @-mention に置き換えてください:
  * `@ads-performance.csv を読んで成果の低い見出しを見つけ、90 文字未満に収まる新しいバリエーションを 20 個生成してください`
* **繰り返しタスクをスキルに変える**: `このプロジェクト用に、リンターとテストを実行してからコミットメッセージの草案を作成する /precommit スキルを作成してください`
* **繰り返し動作のためのフックを追加する**: `.ts または .tsx ファイルを編集するたびに prettier を実行するフックを書いてください`
* **MCP でツールを接続する**: `自社のエラートラッカーを MCP 経由で接続して、そのスタックトレースを直接読めるようにしてください`
* **次回のために覚えておくべきことをキャプチャする**: `このセッションで行ったことを要約し、CLAUDE.md に追加すべき内容を提案してください`

## これらのプロンプトを機能させるもの

上記のプロンプトはいくつかのパターンを共有しています。それらを認識することは、ここで任意のプロンプトを独自のタスクに適応させるのに役立ちます。

**ステップではなく結果を説明してください。** 何をしたいかを言い、Claude にファイルを見つけさせてください。以下のプロンプトは、単一のファイルパスを名前付けなくても機能します。

```text wrap theme={null}
add rate limiting to the public API and make sure existing tests still pass
```

**自分の作業をチェックする方法を与えてください。** 同じプロンプトで実行、テスト、比較、または検証を依頼して、Claude が 1 回の試行後に停止する代わりに反復するようにしてください。完成した変更を実行中のアプリに対してチェックするには、[`/verify`](https://code.claude.com/docs/ja/skills#run-and-verify-your-app)を実行してください。

```text wrap theme={null}
write the migration, run it against the dev database, and confirm the schema matches
```

**参照を指してください。** 既存のファイル、テスト、またはパターンに名前を付けて、新しいコードが既に持っているものと一致するようにしてください。

```text wrap theme={null}
add a settings page that follows the same layout as the profile page
```

**測定可能なターゲットを述べてください。** 目標がパフォーマンスまたはカバレッジの場合、メトリックとしきい値を指定して、完了が明確になるようにしてください。

```text wrap theme={null}
get the bundle size under 200KB and show me what you removed
```

**アーティファクトを与えてください。** エラー、ログ、スクリーンショット、プラン出力をプロンプトに直接ペーストするか、`@` を入力してファイルを参照してください。Claude はあなたの説明ではなくソースを読みます。

```text wrap theme={null}
why is the build failing? @build.log
```

**答えてほしい方法を言ってください。** 形式、長さ、または対象者に名前を付けて、説明がどのように使用するかに適合するようにしてください。すべての応答のデフォルトとして形式を作成するには、[出力スタイル](https://code.claude.com/docs/ja/output-styles.md)を設定してください。

```text wrap theme={null}
explain how the payment retry logic works as an HTML page with a diagram, then open it in my browser
```

各パターンの詳細については、[ベストプラクティス](https://code.claude.com/docs/ja/best-practices.md)を参照してください。

## これらはどこから来ているのか

これらのプロンプトは、公開されている Anthropic リソースのパターンに基づいています。

* [一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md): コアタスクのステップバイステップガイド
* [ベストプラクティス](https://code.claude.com/docs/ja/best-practices.md): プロンプティングパターンとプロジェクトセットアップ
* [Anthropic チームが Claude Code をどのように使用しているか](https://claude.com/blog/how-anthropic-teams-use-claude-code): エンジニアリング、プロダクト、デザイン、データチームからの実際のワークフロー。[法務](https://claude.com/blog/how-anthropic-uses-claude-legal)、[マーケティング](https://claude.com/blog/how-anthropic-uses-claude-marketing)、[サイバーセキュリティ](https://claude.com/blog/how-anthropic-uses-claude-cybersecurity)の詳細なダイブ
* [agentic coding スケーリングガイド](https://resources.anthropic.com/hubfs/Scaling%20agentic%20coding%20across%20your%20organization.pdf): エンタープライズ採用ガイド

これらのパターンのビデオウォークスルーについては、[Claude Academy](https://academy.claude.com/) の無料 [Claude Code in Action](https://academy.claude.com/courses/claude-code-in-action) コースを参照してください。

## 関連リソース

このページのプロンプトは出発点です。1 つがプロジェクトで機能したら、次のステップはそれを繰り返し可能にすることです。[スキル](https://code.claude.com/docs/ja/skills.md)として保存して、チーム内の誰でも `/command` として実行でき、Claude が学習したコンベンションを [CLAUDE.md](https://code.claude.com/docs/ja/memory.md)に記録して、すべてのセッションがその文脈で開始されるようにしてください。より大きなまたはより危険な変更については、[プランモード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)は編集が発生する前にファイルリストを表示します。

チーム全体に Claude Code を導入している場合は、管理設定とポリシーについては [管理](https://code.claude.com/docs/ja/admin-setup.md)を、このワークがプランでどのように請求されるかについては [コストと使用状況](https://code.claude.com/docs/ja/costs.md)を参照してください。
