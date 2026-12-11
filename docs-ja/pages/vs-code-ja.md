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

# VS Code で Claude Code を使用する

> VS Code または Cursor 用の Claude Code 拡張機能をインストールしてサインインし、ファイルの横にあるチャットパネルで Claude との最初の会話を始めます。

Claude Code 拡張機能は、作業中のファイルの横にチャットパネルを追加します。コード、ドキュメント、メモのいずれを書いている場合でも、Claude はプロジェクト内のファイルを読み取り、作成、編集し、コマンドを実行できます。Claude のプランや編集内容はエディターで確認できます。

この拡張機能は VS Code で Claude Code を使用する推奨方法であり、Cursor など VS Code をベースにしたほかのエディターにもインストールできます。

VS Code 拡張機能のほかのページでは、次のトピックを扱っています。

* [VS Code 拡張機能を使用する](https://code.claude.com/docs/ja/vs-code-guide.md)
  * [VS Code 拡張機能の各部](https://code.claude.com/docs/ja/vs-code-guide.md#other-ways-to-open-claude-code)
  * [Claude とチャットする](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-chat-panel)
  * [ファイルの添付、モデルの切り替え、コマンドの実行](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-prompt-box)
  * [プロンプトにコンテキストを追加する](https://code.claude.com/docs/ja/vs-code-guide.md#add-context-to-a-prompt)
  * [選択範囲と開いているファイルをメッセージに含めない](https://code.claude.com/docs/ja/vs-code-guide.md#keep-your-selection-and-open-file-out-of-your-messages)
  * [ターミナルコマンドと開いているタブを Claude に読み取らせる](https://code.claude.com/docs/ja/vs-code-guide.md#let-claude-read-your-terminal-commands-and-open-tabs)
  * [Claude に事前に確認させる、またはターミナルとタブへのアクセスをオフにする](https://code.claude.com/docs/ja/vs-code-guide.md#control-access-to-your-terminal-and-tabs)
  * [Claude の作業中にメッセージをキューに入れる](https://code.claude.com/docs/ja/vs-code-guide.md#queue-a-message-while-claude-works)
  * [モデルと effort レベルを変更する](https://code.claude.com/docs/ja/vs-code-guide.md#change-the-model-and-effort-level)
  * [Claude の応答を扱う](https://code.claude.com/docs/ja/vs-code-guide.md#work-with-responses)
  * [応答内の図を表示する](https://code.claude.com/docs/ja/vs-code-guide.md#mermaid-diagrams-in-responses)
  * [コンテキスト使用量とプロンプトキャッシュを確認する](https://code.claude.com/docs/ja/vs-code-guide.md#prompt-box-indicators)
  * [編集を制御して確認する](https://code.claude.com/docs/ja/vs-code-guide.md#review-and-undo-edits)
  * [権限モードを切り替える](https://code.claude.com/docs/ja/vs-code-guide.md#switch-permission-modes)
  * [Claude が開始する前にプランを確認する](https://code.claude.com/docs/ja/vs-code-guide.md#review-a-plan)
  * [提案された編集を確認する](https://code.claude.com/docs/ja/vs-code-guide.md#review-a-proposed-edit)
  * [Claude の編集後に変更を確認する](https://code.claude.com/docs/ja/vs-code-guide.md#review-a-sessions-changes)
  * [チェックポイントで巻き戻す](https://code.claude.com/docs/ja/vs-code-guide.md#rewind-with-checkpoints)
  * [変更をコミットしてプルリクエストを作成する](https://code.claude.com/docs/ja/vs-code-guide.md#commit-changes-and-open-a-pull-request)
  * [Jupyter ノートブックを編集する](https://code.claude.com/docs/ja/vs-code-guide.md#work-with-jupyter-notebooks)
  * [セッションとバックグラウンドタスクを管理する](https://code.claude.com/docs/ja/vs-code-guide.md#manage-sessions)
  * [過去の会話を再開する](https://code.claude.com/docs/ja/vs-code-guide.md#resume-past-conversations)
  * [見つからないセッションを探す](https://code.claude.com/docs/ja/vs-code-guide.md#find-a-missing-session)
  * [claude.ai からクラウドセッションを再開する](https://code.claude.com/docs/ja/vs-code-guide.md#resume-cloud-sessions-from-claude-ai)
  * [複数の会話を実行する](https://code.claude.com/docs/ja/vs-code-guide.md#run-multiple-conversations)
  * [サブエージェントとバックグラウンドタスクの状況を確認する](https://code.claude.com/docs/ja/vs-code-guide.md#monitor-background-processes)
  * [実行中のコマンドまたはサブエージェントをバックグラウンドに移動する](https://code.claude.com/docs/ja/vs-code-guide.md#move-a-running-command-or-subagent-to-the-background)
  * [セッションの名前変更、アーカイブ、削除](https://code.claude.com/docs/ja/vs-code-guide.md#archive-or-restore-a-session)
  * [セッションをグループに整理する](https://code.claude.com/docs/ja/vs-code-guide.md#organize-sessions-into-groups)
  * [セッション一覧をフィルタリングする](https://code.claude.com/docs/ja/vs-code-guide.md#filter-the-sessions-list)
  * [再読み込み後に会話を続ける](https://code.claude.com/docs/ja/vs-code-guide.md#continue-conversations-after-a-reload)
  * [MCP サーバー、プラグイン、Chrome を接続する](https://code.claude.com/docs/ja/vs-code-guide.md#connect-mcp-servers-plugins-and-chrome)
  * [MCP で外部ツールに接続する](https://code.claude.com/docs/ja/vs-code-guide.md#connect-to-external-tools-with-mcp)
  * [プラグインを管理する](https://code.claude.com/docs/ja/vs-code-guide.md#manage-plugins)
  * [Chrome でブラウザタスクを自動化する](https://code.claude.com/docs/ja/vs-code-guide.md#automate-browser-tasks-with-chrome)
* [VS Code 拡張機能の設定とショートカット](https://code.claude.com/docs/ja/vs-code-settings.md)
  * [よく使う設定を変更する](https://code.claude.com/docs/ja/vs-code-settings.md#change-common-settings)
  * [New Look 設定をオンまたはオフにする](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)
  * [New Look 設定に依存するコントロール](https://code.claude.com/docs/ja/vs-code-settings.md#differences-with-new-look-off)
  * [チャットパネルを開く場所を選ぶ](https://code.claude.com/docs/ja/vs-code-settings.md#choose-where-claude-lives)
  * [チャットパネルのフォントを変更する](https://code.claude.com/docs/ja/vs-code-settings.md#change-the-font)
  * [除外ファイルや gitignore 対象ファイル内の選択範囲をメッセージに含めない](https://code.claude.com/docs/ja/vs-code-settings.md#selected-text-from-excluded-or-ignored-files)
  * [提案されたプロンプトを使用する、またはオフにする](https://code.claude.com/docs/ja/vs-code-settings.md#use-or-turn-off-suggested-prompts)
  * [VS Code 拡張機能の設定](https://code.claude.com/docs/ja/vs-code-settings.md#extension-settings)
  * [権限とコンテキストの設定](https://code.claude.com/docs/ja/vs-code-settings.md#permission-and-context-settings)
  * [外観の設定](https://code.claude.com/docs/ja/vs-code-settings.md#appearance-settings)
  * [キーボードとセッションの設定](https://code.claude.com/docs/ja/vs-code-settings.md#keyboard-and-session-settings)
  * [起動時の設定](https://code.claude.com/docs/ja/vs-code-settings.md#startup-settings)
  * [プロンプトボックスのコマンドメニューを使用する](https://code.claude.com/docs/ja/vs-code-settings.md#command-menu)
  * [VS Code のコマンドとショートカット](https://code.claude.com/docs/ja/vs-code-settings.md#vs-code-commands-and-shortcuts)
  * [Claude Code を開いて移動するためのコマンド](https://code.claude.com/docs/ja/vs-code-settings.md#commands-to-open-and-navigate-claude-code)
  * [プロンプトと編集のためのコマンド](https://code.claude.com/docs/ja/vs-code-settings.md#commands-for-prompts-and-edits)
  * [セッション、ログ、サインアウトのためのコマンド](https://code.claude.com/docs/ja/vs-code-settings.md#commands-for-sessions-logs-and-sign-out)
  * [スクリーンリーダーを使用する](https://code.claude.com/docs/ja/vs-code-settings.md#use-a-screen-reader)
  * [スクリーンリーダーで会話内を移動する](https://code.claude.com/docs/ja/vs-code-settings.md#move-through-a-conversation-with-a-screen-reader)
  * [キーボードで承認の保存先を変更する](https://code.claude.com/docs/ja/vs-code-settings.md#change-where-a-permission-approval-is-saved)
  * [Claude Code CLI、スクリプト、リンクを VS Code に接続する](https://code.claude.com/docs/ja/vs-code-settings.md#use-the-cli-and-launch-links)
  * [VS Code 拡張機能と Claude Code CLI の比較](https://code.claude.com/docs/ja/vs-code-settings.md#vs-code-extension-vs-claude-code-cli)
  * [VS Code で Claude Code CLI を実行する](https://code.claude.com/docs/ja/vs-code-settings.md#run-cli-in-vs-code)
  * [チャットパネルの会話を CLI で続ける](https://code.claude.com/docs/ja/vs-code-settings.md#continue-a-conversation-in-the-cli)
  * [ターミナルモードに切り替える](https://code.claude.com/docs/ja/vs-code-settings.md#switch-to-terminal-mode)
  * [Claude Code CLI が VS Code に接続する仕組み](https://code.claude.com/docs/ja/vs-code-settings.md#the-built-in-ide-mcp-server)
  * [CLI が送信するエディターのコンテキスト](https://code.claude.com/docs/ja/vs-code-settings.md#editor-context-the-cli-sends)
  * [IDE MCP サーバーの接続セキュリティ](https://code.claude.com/docs/ja/vs-code-settings.md#ide-server-connection-security)
  * [IDE MCP サーバー上のツール](https://code.claude.com/docs/ja/vs-code-settings.md#ide-server-tools)
  * [フックと権限ルールで VS Code の診断ツールにマッチさせる](https://code.claude.com/docs/ja/vs-code-settings.md#cover-diagnostics-in-hooks-and-permission-rules)
  * [Jupyter ノートブックのセル実行を確認する](https://code.claude.com/docs/ja/vs-code-settings.md#confirm-notebook-cell-runs)
  * [ほかのツールから Claude Code タブを開く](https://code.claude.com/docs/ja/vs-code-settings.md#launch-a-vs-code-tab-from-other-tools)
  * [プラグインのインストールリンクを共有する](https://code.claude.com/docs/ja/vs-code-settings.md#share-a-plugin-install-link)
  * [VS Code 拡張機能を無効化またはアンインストールする](https://code.claude.com/docs/ja/vs-code-settings.md#uninstall-the-extension)
* [VS Code 拡張機能のトラブルシューティング](https://code.claude.com/docs/ja/vs-code-troubleshooting.md)
  * [エラーメッセージを調べる](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#fix-common-issues)
  * [ボタンやコマンドが見つからない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#a-button-or-command-is-missing)
  * [インストール、起動、サインインの問題を解決する](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#fix-startup-and-sign-in-problems)
  * [VS Code 拡張機能をインストールできない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#extension-wont-install)
  * [Claude アイコンが表示されない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#spark-icon-not-visible)
  * [チャットパネルが空白になる、または読み込めない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#the-chat-panel-is-blank-or-couldn%E2%80%99t-load)
  * [チャットパネルでサインインを求められる](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#the-panel-asks-you-to-sign-in)
  * [Claude が応答しない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#claude-code-never-responds)
  * [セッションの問題を解決する](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#fix-session-problems)
  * [会話がまだ別の場所で開かれている](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#the-conversation-is-still-open-somewhere-else)
  * [再開した会話が最初は空白になる](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#a-resumed-conversation-is-blank-at-first)
  * [会話がフリーズする、または再度開かれなかった](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#a-conversation-was-not-reopened)
  * [再開後に plan モードがオフになっている](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#plan-mode-is-off-after-you-resume)
  * [サブエージェントの下に Run in background がない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#the-run-in-background-action-is-missing-under-a-subagent)
  * [Claude がターミナルコマンドや開いているタブを認識できない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#troubleshoot-access-to-your-terminal-and-tabs)
  * [キーボードショートカットの問題を解決する](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#fix-keyboard-shortcuts)
  * [macOS で Cmd+Esc が機能しない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#cmd-esc-does-nothing-on-macos)
  * [プロンプトボックスで Ctrl+J を押すと改行が追加される](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#ctrl-j-adds-a-new-line-in-the-prompt-box)
  * [TLS 検査プロキシの背後で音声入力または Cloud タブが失敗する](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy)
  * [応答内の数式が数式ではなくコードとして表示される](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#a-formula-shows-as-raw-latex)
  * [アンインストール後に VS Code 拡張機能が復活する](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#an-uninstalled-extension-comes-back)
  * [VS Code 拡張機能のアンインストール後にデータを削除する](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#remove-leftover-data)
  * [問題を報告する](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#report-a-problem)
  * [フィードバックがオフになっている](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#feedback-is-turned-off)

## VS Code 拡張機能をインストールする

VS Code 用の Claude Code 拡張機能をインストールするには、使用しているエディターを選択し、開いたページで **Install** をクリックします。

> [card] [VS Code 用にインストール](vscode:extension/anthropic.claude-code)

> [card] [Cursor 用にインストール](cursor:extension/anthropic.claude-code)

エディターの拡張機能ビューで「Claude Code」を検索することもできます。VS Code をベースにしたその他のエディターの場合は、[Open VSX](https://open-vsx.org/extension/Anthropic/claude-code) から入手してください。

> [!NOTE]
>
> 拡張機能のマーケットプレイスはサードパーティのソフトウェアであり、Anthropic はこれを推奨、保守、監査していません。Anthropic は、Visual Studio Marketplace と Open VSX Registry に拡張機能を公開申請しています。

拡張機能をインストールしたら、[Claude Code を開いてサインインします](#get-started)。

### 前提条件

VS Code 拡張機能を使用するには、以下が必要です。

* VS Code 1.94.0 以上
* [有料の Claude プラン](https://claude.com/pricing)（Pro、Max、Ultra、Team、または Enterprise）、または API 使用量を支払う場合は [Claude Console](https://platform.claude.com/) アカウント

組織が Amazon Bedrock、Google Cloud、Microsoft Foundry、または独自のゲートウェイを通じて Claude を提供している場合は、[サインインして使用量を確認する](#sign-in-and-check-usage)を参照してください。

## 最初の会話を始める

VS Code 拡張機能にはチャットパネル用の Claude Code の独自コピーが含まれているため、あとはサインインするだけです。

> [!TIP]
>
> VS Code 内でガイド付きツアーを利用するには、`Cmd+Shift+P`（Mac）または `Ctrl+Shift+P`（Windows/Linux）でコマンドパレットを開き、**Claude Code: Open Walkthrough** を実行します。

VS Code でプロジェクトを開いた状態で、次の手順に従って Claude に質問し、編集を行わせます。

**1. チャットパネルを開く**

任意のファイルを開き、エディターの右上にある Claude アイコン（オレンジ色のスターバースト）をクリックします。表示されない場合は、[Claude アイコンが表示されない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#spark-icon-not-visible)を参照してください。

![ファイルが開かれ、右上の Claude アイコンが強調表示されている VS Code エディターの上部](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-editor-icon.png?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=d06871283abe8fab813f7a5774b25be6)

**2. サインインする**

チャットパネルにサインイン画面が表示された場合、有料の Claude プランでは **Claude.ai subscription** を、API 使用量を支払う場合は [**Anthropic Console**](#sign-in-with-an-anthropic-account) をクリックします。ブラウザーでサインインを完了してください。

**3. 質問する**

チャットパネル下部の[プロンプトボックス](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-prompt-box)に質問を入力し、`Enter` を押します。デフォルトでは、Claude は開いているファイルと選択したテキストを認識し、回答のためにプロジェクトの残りの部分を検索して読み取ることができます。

**4. 編集を依頼する**

開いているファイル内の誤字を修正するよう Claude に依頼します。v2.1.283 以降ではデフォルトで会話が [auto モード](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in)で開始されるため、Claude は確認せずに編集を行います。各編集を事前に承認するには、[Manual モードに切り替えます](https://code.claude.com/docs/ja/vs-code-guide.md#switch-permission-modes)。

このスクリーンショットは、開いているファイルの横にあるチャットパネルでの会話を示しています。

![VS Code エディターの右側にチャットパネルが開いており、Claude との会話が表示されている](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-extension-interface.jpg?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=2177da3ae90f8b9c30b54771df93968f)

> [!NOTE]
>
> スクリーンショットは、v2.1.339 時点でデスクトップ版 VS Code に初めてインストールした場合のデフォルトのデザインを示しています。チャットパネルの外観が異なる場合は、[**New Look** 設定](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)をオンにしてください。

## VS Code 拡張機能の機能

最初の会話の後、VS Code 拡張機能で主に次のことができます。

* **[Claude とチャットする](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-chat-panel)**：Claude にファイルを指定したり、モデルを切り替えたり、応答を活用したりします。
* **[編集を制御して確認する](https://code.claude.com/docs/ja/vs-code-guide.md#review-and-undo-edits)**：各編集を承認したり、先にプランを確認したり、変更を元に戻したりします。
* **[セッションとバックグラウンドタスクを管理する](https://code.claude.com/docs/ja/vs-code-guide.md#manage-sessions)**：会話を並行して実行したり、過去の会話を再開したりします。
* **[他のツールに接続する](https://code.claude.com/docs/ja/vs-code-guide.md#connect-mcp-servers-plugins-and-chrome)**：[MCP サーバー](https://code.claude.com/docs/ja/mcp.md)や[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)を追加したり、Claude に Chrome を使わせたりします。
* **[サインインして使用量を確認する](#sign-in-and-check-usage)**：アカウントを切り替えたり、プロバイダーを使用したり、使用量を確認したりします。

## サインインして使用量を確認する

VS Code 拡張機能は、claude.ai サブスクリプション、Claude Console アカウント、[サードパーティプロバイダー](#use-third-party-providers)、または組織の [Claude apps ゲートウェイ](#sign-in-to-a-claude-apps-gateway)で使用できます。

### Anthropic アカウントでサインインする

サインインするには、チャットパネルのサインイン画面で自分のアカウントに対応するボタンをクリックし、ブラウザーで完了します。

* **Claude.ai subscription**：Pro、Max、Ultra、Team、または Enterprise プランを使用します
* **Anthropic Console**：Claude Console アカウントを使用し、API 使用量を支払います。サインインすると、Claude Code は Console の組織に API キーを作成します。
* **Anthropic Console (no API key)**：このボタンが表示されている場合は、[API キーを作成せずに](https://code.claude.com/docs/ja/authentication.md#sign-in-without-an-api-key) API 使用量を支払うことができます

サインイン中にブラウザーが開かない場合は、チャットパネルに表示された URL でサインインします。VS Code に戻り、受け取った認可コードを貼り付けて **Continue** をクリックします。

### アカウントを切り替える、またはサインアウトする

VS Code 拡張機能と [Claude Code CLI](https://code.claude.com/docs/ja/vs-code-settings.md#vs-code-extension-vs-claude-code-cli) は、1 つの[保存されたログイン](https://code.claude.com/docs/ja/authentication.md#credential-management)を共有します。使用しているアカウントを確認または変更するには、[プロンプトボックス](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-prompt-box)に `/` と入力し、次のいずれかの項目を選択します。

* **Status**：サインインしているアカウントを確認します
* **Switch account**：サインイン画面を開き、別のアカウントでサインインします
* **Sign out**：Anthropic アカウントからサインアウトします。[保存されている MCP サーバーのログインとプラグインのシークレットも失われます](https://code.claude.com/docs/ja/troubleshoot-install.md#not-logged-in-or-token-expired)。

[サードパーティプロバイダー](#use-third-party-providers)を使用している場合、**Sign out** 項目は表示されません。ほとんどの場合、**Switch account** 項目も表示されません。

### サードパーティプロバイダーを使用する

デフォルトでは、Claude Code は Anthropic の API に直接接続します。Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry を通じて Claude を使用している場合は、次の手順に従って VS Code 拡張機能をそのプロバイダーに接続します。

**1. サインイン画面をオフにする**

[**Disable Login Prompt** 設定](vscode://settings/claudeCode.disableLoginPrompt)を開くか、VS Code の設定で `claudeCode.disableLoginPrompt` を検索し、チェックボックスをオンにします。

**2. プロバイダーを設定する**

[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、または [Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) のガイドに従ってください。

**3. プロバイダーの環境変数を保存する**

プロバイダーのガイドにある環境変数を `~/.claude/settings.json` の [`env`](https://code.claude.com/docs/ja/settings-reference#env) ブロックに記述し、拡張機能と [Claude Code CLI](https://code.claude.com/docs/ja/vs-code-settings.md#vs-code-extension-vs-claude-code-cli) の両方がそれらを取得できるようにします。`CLAUDE_CODE_USE_FOUNDRY` はその一例です。

サードパーティプロバイダーでは、[プランの使用量バー](#check-account-and-usage)、[音声入力](https://code.claude.com/docs/ja/voice-dictation.md)、[クラウドセッションの再開](https://code.claude.com/docs/ja/vs-code-guide.md#resume-cloud-sessions-from-claude-ai)など、claude.ai アカウントを必要とする機能は利用できません。

### Claude apps ゲートウェイにサインインする

組織が [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)を運用している場合、コンピューターで[ゲートウェイ URL が設定](https://code.claude.com/docs/ja/claude-apps-gateway#set-the-gateway-url)されていれば、チャットパネルからサインインできます。Claude Code v2.1.316 以降が必要です。

**1. サインイン画面を開く**

サインイン画面の代わりに会話が表示される場合は、プロンプトボックスに `/` と入力し、**Sign in to Cloud gateway** を選択します。この項目が表示されない場合は、**Switch account** を選択します。

**2. ゲートウェイを選択する**

サインイン画面で、**Cloud gateway** と表示されたボタンをクリックします。

**3. ゲートウェイの身元を確認する**

表示されたゲートウェイ URL と証明書フィンガープリント（表示された場合）を、管理者が公開しているものと照合します。いずれかが異なる場合は、**Cancel sign-in** をクリックして管理者に連絡してください。一致している場合は、URL については **Sign in** を、フィンガープリントについては **Yes, trust this gateway** をクリックします。

**4. ブラウザーでコードを確認する**

ブラウザーで開いたページで、コードがチャットパネルに表示されているものと一致することを確認します。一致している場合は、そのまま進んで職場のアカウントでサインインします。一致していない場合は、ページを閉じて管理者に連絡してください。

サインイン画面に `managed by your organization and must be completed in the terminal.` で終わるメッセージが表示された場合は、VS Code 拡張機能を更新してください。メッセージが消えない場合、または更新したくない場合は、[Claude Code CLI をインストール](https://code.claude.com/docs/ja/setup.md)し、**Run `claude` in terminal** をクリックして、そこで `/login` を実行します。

### アカウントと使用量を確認する

プランの使用量やセッションのコストを確認するには、[プロンプトボックス](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-prompt-box)に `/usage` と入力します。開いたダイアログに表示される数値は、サインイン方法によって異なります。

* **claude.ai サブスクリプション**：プランの制限ごとのバーと、[制限にカウントされる内容の内訳](https://code.claude.com/docs/ja/costs.md#plan-usage-breakdown)が表示されます
* **API キーやサードパーティプロバイダーなど、プランの制限がないサインイン**：このセッションのコストとトークン使用量が表示されます

## 次のステップ

以下のページでは、VS Code 拡張機能の日常的なタスク、問題の解決、設定、ポリシーについて説明しています。

* [VS Code 拡張機能を使用する](https://code.claude.com/docs/ja/vs-code-guide.md)：Claude とチャットし、編集を確認し、セッションを管理し、ツールを接続します
* [VS Code 拡張機能のトラブルシューティング](https://code.claude.com/docs/ja/vs-code-troubleshooting.md)：エラーを調べたり、開かないチャットパネルを修正したりします
* [設定とショートカット](https://code.claude.com/docs/ja/vs-code-settings.md)：チャットパネルを移動したり、ショートカットを探したり、[スクリーンリーダーを使用したり](https://code.claude.com/docs/ja/vs-code-settings.md#use-a-screen-reader)します
* [VS Code 拡張機能と Claude Code CLI の比較](https://code.claude.com/docs/ja/vs-code-settings.md#vs-code-extension-vs-claude-code-cli)：共有される内容と CLI 専用の機能を確認します
* [VS Code 拡張機能を無効化またはアンインストールする](https://code.claude.com/docs/ja/vs-code-settings.md#uninstall-the-extension)：拡張機能をオフにするか削除します
* [セキュリティ](https://code.claude.com/docs/ja/security.md)と[データの使用](https://code.claude.com/docs/ja/data-usage.md)：Claude Code の保護機能とデータポリシー
