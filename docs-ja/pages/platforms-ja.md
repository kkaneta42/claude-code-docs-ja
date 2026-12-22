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

# プラットフォームと統合

> Claude Code を実行する場所を選択し、何に接続するかを決定します。CLI、Desktop、VS Code、JetBrains、Web、モバイル、および Chrome、Slack、CI/CD などの統合を比較します。

Claude Code は、どこでも同じ基盤となるエンジンを実行しますが、各サーフェスは異なる作業方法に合わせて調整されています。このページは、ワークフローに適したプラットフォームを選択し、既に使用しているツールを接続するのに役立ちます。

## Claude Code を実行する場所

どのように作業したいか、プロジェクトがどこにあるかに基づいてプラットフォームを選択します。コードがリモートマシン上にある場合は、そのマシンで CLI を実行するか、Desktop から [SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)を開始してください。

| プラットフォーム | 最適な用途 | 提供される機能 |
| :- | :- | :- |
| [CLI](https://code.claude.com/docs/ja/quickstart.md) | ターミナルワークフロー、スクリプティング、リモートサーバー | 完全な機能セット、[Agent SDK](https://code.claude.com/docs/ja/headless.md)、[対応プラン](https://code.claude.com/docs/ja/feature-availability.md#availability-by-subscription-plan)を利用している macOS での[コンピューター使用](https://code.claude.com/docs/ja/computer-use.md)、サードパーティプロバイダー |
| [Desktop](https://code.claude.com/docs/ja/desktop.md) | ビジュアルレビュー、並列セッション、管理されたセットアップ | Diff ビューアー、アプリプレビュー、対応プランでの[コンピューター使用](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer) |
| [VS Code](https://code.claude.com/docs/ja/vs-code.md) | ターミナルに切り替えずに VS Code 内で作業 | インラインの Diff、統合ターミナル、ファイルコンテキスト |
| [JetBrains](https://code.claude.com/docs/ja/jetbrains.md) | IntelliJ、PyCharm、WebStorm、またはその他の JetBrains IDE 内で作業 | Diff ビューアー、選択共有、ターミナルセッション |
| [Web](https://code.claude.com/docs/ja/claude-code-on-the-web.md) | あまり操作が必要ない長時間実行タスク、またはオフラインの場合も続行すべき作業 | クラウド、Anthropic 管理（デフォルト）、切断後も続行 |
| [モバイル](https://code.claude.com/docs/ja/mobile.md) | コンピューターから離れている間にタスクを開始および監視 | iOS および Android 用 Claude アプリからのクラウドセッション、ローカルセッション用の[Remote Control](https://code.claude.com/docs/ja/remote-control.md) |

CLI はターミナルネイティブな作業に最も完全なサーフェスです。スクリプティングと Agent SDK は CLI のみです。Desktop と IDE 拡張機能は、CLI のみの機能の一部をビジュアルレビューとより緊密なエディター統合と引き換えにします。同じプロジェクトで複数のサーフェスを混在させることができます。CLI、Desktop、IDE 拡張機能のローカルセッションは、同じ設定、`CLAUDE.md`、`.mcp.json` ファイルを読み込みます。

サードパーティプロバイダーは CLI、[VS Code](https://code.claude.com/docs/ja/vs-code.md#use-third-party-providers)、[JetBrains](https://code.claude.com/docs/ja/feature-availability.md#features-available-on-every-provider) で機能します。JetBrains は IDE のターミナルで CLI を実行します。[Desktop](https://code.claude.com/docs/ja/desktop.md) は [LLM ゲートウェイ経由で接続](https://code.claude.com/docs/ja/llm-gateway-connect.md#desktop-app)できます。[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md) や [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) などの対応クラウドプロバイダーで Desktop の Code タブを実行するには、[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview) を使用してください。

## ツールを接続する

統合により、Claude はコードベース外のサービスと連携できます。

| 統合 | 機能 | 用途 |
| :- | :- | :- |
| [Chrome](https://code.claude.com/docs/ja/chrome.md) | ログインしたセッションでブラウザを制御 | Web アプリのテスト、フォーム入力、API なしでサイトを自動化 |
| [GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) | CI パイプラインで Claude を実行 | 自動 PR レビュー、Issue トリアージ、スケジュール済みメンテナンス |
| [GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md) | GitLab の GitHub Actions と同じ | GitLab での CI 駆動自動化 |
| [Code Review](https://code.claude.com/docs/ja/code-review.md) | すべての PR を自動的にレビュー | 人間によるレビュー前にバグをキャッチ |
| [Claude Tag](https://claude.com/docs/claude-tag) | 管理者が設定したアクセス権限を持つ組織の共有 ID として `@Claude` を実行 | Team および Enterprise プランでの共有チームアクセス |

ここにリストされていない統合については、[MCP サーバー](https://code.claude.com/docs/ja/mcp.md)と[コネクター](https://code.claude.com/docs/ja/desktop.md#connect-external-tools)により、ほぼすべてのものを接続できます。Linear、Notion、Google Drive、または独自の内部 API など。

## ターミナルから離れているときに作業する

Claude Code は、ターミナルにいない時に作業するための複数の方法を提供しています。これらは、何が作業をトリガーするか、Claude がどこで実行されるか、そしてセットアップにどの程度の手間が必要かが異なります。

| | トリガー | Claude が実行される場所 | セットアップ | 最適な用途 |
| :- | :- | :- | :- | :- |
| [Remote Control](https://code.claude.com/docs/ja/remote-control.md) | [claude.ai/code](https://claude.ai/code) または Claude モバイルアプリからセッションを開始または操作 | 自分のマシン（CLI、Desktop、または VS Code） | [`claude remote-control` または `/remote-control`](https://code.claude.com/docs/ja/remote-control#start-a-remote-control-session) を実行 | 別のデバイスから進行中の作業を操舵 |
| [Channels](https://code.claude.com/docs/ja/channels.md) | Telegram や Discord などのチャットアプリ、またはあなた自身のサーバーからイベントをプッシュ | あなたのマシン（CLI） | [チャネルプラグインをインストール](https://code.claude.com/docs/ja/channels.md#quickstart)するか、[独自に構築](https://code.claude.com/docs/ja/channels-reference.md) | CI 失敗やチャットメッセージなどの外部イベントに対応 |
| [Self-hosted environments](https://code.claude.com/docs/ja/self-hosted-environments) | [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を開始し、組織の環境を選択 | あなたの組織のインフラストラクチャ | [ランナーをデプロイ](https://code.claude.com/docs/ja/self-hosted-environments-quickstart.md)、Team および Enterprise プラン | ネットワーク内で実行する必要があるクラウドセッション |
| [SSH sessions](https://code.claude.com/docs/ja/desktop-ssh.md) | [Claude Desktop](https://code.claude.com/docs/ja/desktop.md) の **Code** タブからセッションを開始し、リモートマシンを選択 | 開発用マシンやクラウド VM など、`ssh` でログインできるマシン | [SSH 接続を追加](https://code.claude.com/docs/ja/desktop-ssh.md#connect-to-a-remote-machine-and-start-a-session) | リモートマシン上でのコーディング、またはノートパソコンを閉じた後も[実行を継続できる](https://code.claude.com/docs/ja/desktop-ssh.md#leave-a-task-running)タスク |
| [Scheduled tasks](https://code.claude.com/docs/ja/scheduled-tasks.md) | スケジュールを設定 | [CLI](https://code.claude.com/docs/ja/scheduled-tasks.md)、[Desktop](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md)、または[クラウド](https://code.claude.com/docs/ja/routines.md) | 頻度を選択 | 日次レビューなどの定期的な自動化 |

どこから始めるべきか不確かな場合は、[CLI をインストール](https://code.claude.com/docs/ja/quickstart.md)してプロジェクトディレクトリで実行します。ターミナルを使用したくない場合は、[Desktop](https://code.claude.com/docs/ja/desktop-quickstart.md) がグラフィカルインターフェースで同じエンジンを提供します。

## 関連リソース

### プラットフォーム

* [CLI クイックスタート](https://code.claude.com/docs/ja/quickstart.md)：ターミナルでインストールして最初のコマンドを実行
* [Desktop](https://code.claude.com/docs/ja/desktop.md)：ビジュアルな差分レビュー、並列セッション、コンピューター使用
* [VS Code](https://code.claude.com/docs/ja/vs-code.md)：エディター内の Claude Code 拡張機能
* [JetBrains](https://code.claude.com/docs/ja/jetbrains.md)：IntelliJ、PyCharm、およびその他の JetBrains IDE の拡張機能
* [Web](https://code.claude.com/docs/ja/claude-code-on-the-web.md)：切断後も実行し続ける claude.ai/code のクラウドセッション
* [Projects](https://code.claude.com/docs/ja/claude-projects.md)：Claude が多くのクラウドセッションを調整し、作業内容について報告する 1 つの会話
* [モバイル](https://code.claude.com/docs/ja/mobile.md)：コンピューターから離れている間にタスクを開始および監視するための [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) および [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude) 用 Claude アプリ

### 統合

* [Chrome](https://code.claude.com/docs/ja/chrome.md)：ログインしたセッションでブラウザタスクを自動化
* [コンピューター使用](https://code.claude.com/docs/ja/computer-use.md)：Claude が macOS でアプリを開いてスクリーンを制御できるようにする
* [GitHub Actions](https://code.claude.com/docs/ja/github-actions.md)：CI パイプラインで Claude を実行
* [GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md)：GitLab の場合も同じ
* [Code Review](https://code.claude.com/docs/ja/code-review.md)：すべてのプルリクエストで自動レビュー
* [Claude Tag](https://claude.com/docs/claude-tag)：Team および Enterprise プランで組織の共有 ID として `@Claude` を実行

### リモートアクセス

* [Remote Control](https://code.claude.com/docs/ja/remote-control.md)：携帯電話またはブラウザから実行中のセッションを操作
* [SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)：デスクトップアプリからリモートマシン上で Claude Code を実行
* [チャネル](https://code.claude.com/docs/ja/channels.md)：チャットアプリまたは独自のサーバーからセッションにイベントをプッシュ
* [スケジュールオプション](https://code.claude.com/docs/ja/scheduled-tasks.md#compare-scheduling-options)：定期的なスケジュールでプロンプトを実行
