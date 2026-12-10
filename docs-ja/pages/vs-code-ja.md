> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# VS Code で Claude Code を使用する

> VS Code または Cursor 用の Claude Code 拡張機能をインストールしてサインインし、ファイルの横にあるチャットパネルで Claude との最初の会話を始めます。

Claude Code 拡張機能は、作業中のファイルの横にチャットパネルを追加します。コード、ドキュメント、メモのいずれを書いている場合でも、Claude はプロジェクト内のファイルを読み取り、作成、編集し、コマンドを実行できます。Claude のプランや編集内容はエディターで確認できます。

この拡張機能は VS Code で Claude Code を使用する推奨方法であり、Cursor など VS Code をベースにしたほかのエディターにもインストールできます。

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
