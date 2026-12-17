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

# デスクトップアプリを始める

> Claude デスクトップアプリをインストールして、Code タブを開き、コンピューター上のプロジェクトフォルダーで最初の Claude Code セッションを開始します。

デスクトップアプリでは、Claude Code をグラフィカルインターフェースで利用できます。ターミナルを使わずに、コンピューター上のフォルダ内のコードに対する作業を Claude に依頼し、その変更内容を自分で確認できます。

Claude Code は、アプリのサイドバー上部にある **Code** タブにあります。このページでは、アプリのインストールと、そこで最初のセッションを開始する方法について説明します。手順を進めるには [Pro、Max、Ultra、Team、または Enterprise サブスクリプション](https://claude.com/pricing?utm_source=claude_code\&utm_medium=docs\&utm_content=desktop_quickstart_pricing)が必要です。

> [card] [macOS 用にダウンロード](https://claude.ai/claude-code/desktop-download?platform=mac\&utm_source=claude_code\&utm_medium=docs)
>
> Intel と Apple Silicon 向けのユニバーサルビルド

> [card] [Windows 用にダウンロード](https://claude.ai/claude-code/desktop-download?platform=win\&utm_source=claude_code\&utm_medium=docs)
>
> x64 プロセッサ向け、および Windows 11 の ARM64 向け

> [card] [Linux 用 Claude を入手（ベータ版）](https://code.claude.com/docs/ja/desktop-linux.md)
>
> Ubuntu と Debian 向けの apt または .deb

ARM64 プロセッサ搭載の Windows 10 にインストールするには、[ARM64 インストーラー](https://claude.ai/claude-code/desktop-download?platform=win-arm64\&utm_source=claude_code\&utm_medium=docs)をダウンロードしてください。Linux では apt でインストールします。[Claude Desktop on Linux](https://code.claude.com/docs/ja/desktop-linux.md)を参照してください。

> [!NOTE]
>
> 以下のケースは他のページで説明されています。
>
> * **既にセットアップ済み**: [Claude Code Desktop を使用する](https://code.claude.com/docs/ja/desktop.md)で Code タブが実行できるすべての機能を参照してください
> * **ターミナルで `claude` を使用したい**: [CLI](https://code.claude.com/docs/ja/quickstart.md) を別途インストールしてください
> * **Anthropic Console の API キーまたはサードパーティプロバイダーを使用している**: Claude サブスクリプションが必要な機能の[デスクトップアプリに関する例外](https://code.claude.com/docs/ja/feature-availability.md#features-that-require-a-claude-subscription)を参照してください
> * **Chat または Cowork を使用している**: [Claude ヘルプセンター](https://support.claude.com/)を参照してください
> * **デスクトップアプリのインストールやデプロイについて詳しく知りたい**: [Claude Desktop サポート記事](https://support.claude.com/en/collections/16163169-claude-desktop)を参照してください

## インストール

**1. インストールしてサインインする**

macOS と Windows では、上記のリンクからインストーラーをダウンロードして実行します。Linux では、[Linux 上の Claude Desktop](https://code.claude.com/docs/ja/desktop-linux.md) のインストール手順に従ってください。macOS の Applications フォルダ、Windows の Start メニュー、または Linux のアプリケーションランチャーから Claude を起動し、Anthropic アカウントでサインインします。

**2. Code タブを開く**

サイドバー上部の **Code** タブをクリックします。タブにアイコンしか表示されていない場合は、アイコンにカーソルを合わせると名前が表示されます。**Code** をクリックした後にメッセージやエラーが表示された場合は、該当する対処法に従ってください。

* **アップグレードを促すメッセージ**：最初に[有料プランにサブスクライブ](https://claude.com/pricing?utm_source=claude_code\&utm_medium=docs\&utm_content=desktop_quickstart_upgrade)する必要があります
* **オンラインでサインインするよう促すメッセージ**：サインインを完了してアプリを再起動してください
* **403 エラー**：[認証のトラブルシューティング](https://code.claude.com/docs/ja/desktop.md#403-or-authentication-errors-in-the-code-tab)を参照してください

デスクトップアプリには Claude Code が含まれているため、Code タブを使用するために Node.js や CLI をインストールする必要はありません。

## 最初のセッションを開始する

Code タブを開いた状態で、プロジェクトを選択し、Claude にタスクを与えます。プロンプトボックスがウィンドウの中央にある場合は、[フォルダを選択する場所](https://code.claude.com/docs/ja/desktop.md#start-a-session-from-a-centered-prompt-box)を参照してください。

**1. 環境とフォルダを選択する**

[プロンプトボックスの下の行](https://code.claude.com/docs/ja/desktop.md#start-a-session)で、最初のコントロールである環境セレクタをクリックし、**Local** グループの一番上の項目を選択します。次に、環境セレクタの横にあるプロジェクトフォルダのコントロールをクリックし、**Open folder…** を選択して、プロジェクトのディレクトリを選択します。

新しいセッションで環境がプロンプトボックスの下ではなく上に表示される場合は、以前のレイアウトを使用しています。[使用しているレイアウトを確認する](https://code.claude.com/docs/ja/desktop.md#check-which-layout-you-have)を参照してください。

> [!TIP]
>
> よく知っている小さなプロジェクトから始めてください。Claude Code で何ができるかを確認する最も早い方法です。

次のオプションも選択できます。

* **Cloud**: アプリを閉じても続行されるセッションをクラウドで実行します。クラウドセッションの仕組みについては、[クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を参照してください。
* **SSH**: SSH 経由でリモートマシン（独自のサーバー、クラウド VM、dev コンテナなど）に接続します。最初に[接続を追加](https://code.claude.com/docs/ja/desktop-ssh.md)してください。Desktop は初回接続時にリモートマシンに Claude Code を自動的にインストールします。実行中のタスクは [Desktop が切断されている間も続行できます](https://code.claude.com/docs/ja/desktop-ssh.md#leave-a-task-running)が、Claude アカウントを使用している場合は、サインインの有効期限が切れると停止することがあります。
* **WSL**（Windows）: [WSL 2 ディストリビューション](https://code.claude.com/docs/ja/desktop-wsl.md)内でセッションを実行します。Claude Code、ツール、git は Linux 側でネイティブパスで実行されます。

**2. モデルを選択する**

プロンプトボックスの下の行の右端寄りにあるモデルピッカーからモデルを選択します。利用可能なモデルの比較については[モデル](https://code.claude.com/docs/ja/model-config.md#available-models)を参照してください。後でモデルピッカーからモデルを変更できます。

**3. Claude に何をするかを指示する**

Claude に何をさせたいかを入力します。

* `Find a TODO comment and fix it`
* `Add tests for the main function`
* `Create a CLAUDE.md with instructions for this codebase`

[セッション](https://code.claude.com/docs/ja/desktop.md#work-in-parallel-with-sessions)は、コードについての Claude との会話です。

**4. 変更を確認して受け入れる**

プロンプトボックスの下の行で[権限モード](https://code.claude.com/docs/ja/desktop.md#choose-a-permission-mode)を確認し、Claude が承認を待つかどうかを確認します。

* **Auto または Accept edits**: Claude はファイルの変更を適用し、`+12 -1` などのインジケータが表示されるため、[差分ビュー](https://code.claude.com/docs/ja/desktop.md#review-changes-with-diff-view)で確認できます
* **Manual**: Claude は各変更を提案し、適用する前に承認を待ちます

Manual モードでは、以下が表示されます。

1. 何が変更されるかを正確に示す差分
2. 各変更を承認または拒否するためのボタン
3. Claude がリクエストを処理する間のリアルタイムの更新

## 次は何をしますか？

最初の編集が完了しました。Desktop でできることの完全なリファレンスについては、[Claude Code Desktop を使用する](https://code.claude.com/docs/ja/desktop.md)を参照してください。次に試せることをいくつか紹介します。

**中断して方向を変える。** Claude をいつでもリダイレクトできます。停止ボタンをクリックして即座に中断するか、修正を入力して **Enter** キーを押して、実行中のアクションを停止せずに送信します。

**Claude により多くのコンテキストを提供する。** プロンプトボックスに `@filename` と入力すると、特定のファイルを会話に取り込めます。Claude が持つコンテキストが多いほど、結果は良くなります。[ファイルとコンテキストを追加する](https://code.claude.com/docs/ja/desktop.md#add-files-and-context-to-prompts)を参照してください。

**繰り返し行うタスクにはスキルを使用する。** `/` と入力するか、**+** → **Slash commands** をクリックすると、[組み込みコマンド](https://code.claude.com/docs/ja/commands.md)、[カスタムスキル](https://code.claude.com/docs/ja/skills.md)、プラグインのスキルを参照できます。スキルは、コードレビューのチェックリストやデプロイ手順など、必要なときにいつでも呼び出せる再利用可能なプロンプトです。

**コミット前に変更を確認する。** Claude がファイルを編集した後、`+12 -1` インジケーターが表示されます。それをクリックして[差分ビュー](https://code.claude.com/docs/ja/desktop.md#review-changes-with-diff-view)を開き、ファイルごとに変更を確認し、特定の行にコメントを付けます。Claude はコメントを読んで修正します。Claude 自身に変更をレビューさせるには、プロンプトボックスに [`/code-review`](https://code.claude.com/docs/ja/desktop#review-your-code) と入力します。

**制御の度合いを調整する。** [権限モード](https://code.claude.com/docs/ja/desktop.md#choose-a-permission-mode)によって、Claude が承認を求めずに実行できる範囲が決まります。

* **Auto**: 分類器がバックグラウンドでアクションを確認し、ユーザーに確認を求める代わりにリスクの高いアクションをブロックします。
* **Manual**: Claude はファイルの編集やコマンドの実行の前に確認を求めます。
* **Accept edits**: Claude はファイルの編集を自動的に受け入れ、反復作業を高速化します。
* **Plan**: Claude は作業を開始する前にアプローチを提案します。大規模なリファクタリングの前に役立ちます。

**より多くの機能のためにプラグインを追加する。** スキル、エージェント、MCP サーバーなどを追加する[プラグイン](https://code.claude.com/docs/ja/desktop.md#install-plugins)をインストールします。

**ワークスペースを整理する。** チャット、diff、ターミナル、ファイル、ブラウザーペインを任意のレイアウトにドラッグします。**Ctrl+\`** でターミナルを開いてセッションと並行してコマンドを実行するか、ファイルパスをクリックして開きます。[ワークスペースを整理する](https://code.claude.com/docs/ja/desktop.md#arrange-your-workspace)を参照してください。

**アプリをプレビューする。** Desktop で開発サーバーを実行すると、アプリはブラウザーペインで開きます。ブラウザーペインでは[外部サイトを開く](https://code.claude.com/docs/ja/desktop.md#browse-external-sites)こともできます。Claude は実行中のアプリを表示し、エンドポイントをテストし、ログを調べ、確認した内容に基づいて反復できます。[アプリをプレビューする](https://code.claude.com/docs/ja/desktop.md#preview-your-app)を参照してください。

**プルリクエストを追跡する。** PR を開いた後、Claude Code は CI チェック結果を監視し、失敗を自動的に修正できます。[プルリクエストステータスを監視する](https://code.claude.com/docs/ja/desktop.md#monitor-pull-request-status)を参照してください。

**Claude をスケジュール実行する。** [スケジュールタスク](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md)を設定して、Claude を定期的に自動実行します。毎朝のコードレビュー、週次の依存関係監査、接続したツールから情報を取得するブリーフィングなどに活用できます。

**準備ができたらスケールアップする。** サイドバーから [並列セッション](https://code.claude.com/docs/ja/desktop.md#work-in-parallel-with-sessions)を開いて複数のタスクを同時に実行します。各セッションは必要に応じて独自の Git worktree で実行でき、[タスクペイン](https://code.claude.com/docs/ja/desktop.md#watch-background-tasks)を開いてセッションが実行しているサブエージェントとバックグラウンドコマンドを監視します。[サイドチャット](https://code.claude.com/docs/ja/desktop.md#ask-a-side-question-without-derailing-the-session)を開いてメインスレッドを脱線させずに質問を尋ねます。[長時間実行される作業をクラウドに送信](https://code.claude.com/docs/ja/desktop.md#run-long-running-tasks-in-the-cloud)して、アプリを閉じても続行するか、タスクが予想より長くかかる場合は[すでに開始したセッションをクラウドに移動](https://code.claude.com/docs/ja/desktop.md#continue-in-another-surface)します。[GitHub、Slack、Linear などの外部ツールを接続](https://code.claude.com/docs/ja/desktop.md#extend-claude-code)して、ワークフローをまとめます。

## 次のステップ

* [Claude Code Desktop を使用する](https://code.claude.com/docs/ja/desktop.md)：権限モード、並列セッション、差分ビュー、コネクタ、エンタープライズ設定
* [CLI から移行する場合](https://code.claude.com/docs/ja/desktop.md#coming-from-the-cli)：同じプロジェクトで Desktop と CLI を実行する方法、機能の比較、フラグの対応関係、Desktop で利用できない機能
* [トラブルシューティング](https://code.claude.com/docs/ja/desktop.md#troubleshooting)：一般的なエラーやセットアップの問題の解決策
* [ベストプラクティス](https://code.claude.com/docs/ja/best-practices.md)：効果的なプロンプトを書き、Claude Code を最大限に活用するためのヒント
* [一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md)：デバッグ、リファクタリング、テストなどのチュートリアル
