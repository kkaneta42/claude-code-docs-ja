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

# VS Code 拡張機能のトラブルシューティング

> Claude Code の VS Code 拡張機能をインストール、起動、サインインできない場合や、ボタン、ショートカット、会話が見つからない場合の対処方法を説明します。

[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)が動作しない場合は、まず VS Code の拡張機能ビューで拡張機能を更新してください。次に、`Cmd+Shift+P`（Mac）または `Ctrl+Shift+P`（Windows/Linux）でコマンドパレットを開き、**Developer: Reload Window** を実行します。

## エラーメッセージを調べる

次の表は、メッセージや症状とその対処方法を対応付けたものです。

| 表示される内容 | 参照先 |
| - | - |
| サインイン後に `API Error: 403 Request not allowed` が表示される | [ログイン後の 403 Forbidden](https://code.claude.com/docs/ja/troubleshoot-install.md#403-forbidden-after-login) |
| `Not logged in · Please run /login` | [チャットパネルでサインインを求められる](#the-panel-asks-you-to-sign-in) |
| サインイン済みなのに再度サインインを求められる | [ログインしていない、またはトークンの有効期限が切れている](https://code.claude.com/docs/ja/troubleshoot-install.md#not-logged-in-or-token-expired) |
| `managed by your organization and must be completed in the terminal.` で終わるメッセージ | [Claude apps ゲートウェイにサインインする](https://code.claude.com/docs/ja/vs-code.md#sign-in-to-a-claude-apps-gateway) |
| クラウドプロバイダーの認証情報がターミナルでは機能するが、VS Code 拡張機能では機能しない | [Bedrock、Agent Platform、または Foundry の認証情報が読み込まれない](https://code.claude.com/docs/ja/troubleshoot-install.md#bedrock-agent-platform-or-foundry-credentials-not-loading) |
| `SSL certificate verification failed` または `Self-signed certificate detected` | [SSL 証明書エラー](https://code.claude.com/docs/ja/errors.md#ssl-certificate-errors) |
| `Claude Code process exited with code 1`、またはその他のコード | [Claude Code process exited with code N](https://code.claude.com/docs/ja/errors.md#claude-code-process-exited-with-code-n) |
| `Claude Code didn’t finish starting in time` / `Claude Code did not finish starting` / `Subprocess initialization did not complete within 60000ms` | [Subprocess initialization did not complete within 60000ms](https://code.claude.com/docs/ja/errors.md#subprocess-initialization-did-not-complete-within-60000ms) |
| `Could not locate the Claude CLI on PATH` | [Could not locate the Claude CLI on PATH](https://code.claude.com/docs/ja/errors.md#could-not-locate-the-claude-cli-on-path) |
| `The connection to Claude Code ended. Your message may not have been processed` / `The connection to Claude Code ended before this message completed` | [The connection to Claude Code ended](https://code.claude.com/docs/ja/errors.md#the-connection-to-claude-code-ended-before-this-message-completed) |
| `The Claude Code program for this computer, the <build> build, could not be found` / `Claude Code couldn’t start. The program for this computer, the <build> build, couldn’t be found` | [The Claude Code program for this computer could not be found](https://code.claude.com/docs/ja/errors.md#the-claude-code-program-for-this-computer-could-not-be-found) |
| `Couldn’t set the model: Settings file is not valid JSON` / `Failed to set model: Settings file is not valid JSON` | [壊れた設定ファイルを修正する](https://code.claude.com/docs/ja/settings.md#fix-a-broken-settings-file) |
| メッセージ送信時に、不可視文字が削除されたという通知が表示される | 何も送信されていません。クリーンアップされたテキストがプロンプトボックスに戻されています。[プロンプト内の不可視文字](https://code.claude.com/docs/ja/interactive-mode.md#invisible-characters-in-prompts)を参照してください |
| `Removed 3 invisible characters from the pasted text`、またはその他の件数 | テキストはそれらの文字を除いて入力されました。[プロンプト内の不可視文字](https://code.claude.com/docs/ja/interactive-mode.md#invisible-characters-in-prompts)を参照してください |
| Remote Control の接続後に `The usage fix wasn’t fully sent. Open usage and try again.` が表示される | [Remote Control を切断](https://code.claude.com/docs/ja/remote-control.md#check-connection-status)してから、もう一度試してください |
| `Claude Code couldn’t load` | [チャットパネルが空白になる、または読み込めない](#the-chat-panel-is-blank-or-couldn’t-load) |
| `This session is still open somewhere else` | [会話が別の場所でまだ開かれている](#the-conversation-is-still-open-somewhere-else) |
| `was not reopened` / `Something went wrong` | [会話がフリーズする、または再度開かれなかった](#a-conversation-was-not-reopened) |
| プロキシ環境下で `Dictation error:` / `Couldn’t load cloud sessions` / `Cloud sessions could not be loaded` が表示される | [TLS インスペクションを行うプロキシ環境下で音声入力または Cloud タブが失敗する](#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy) |
| `Feedback is turned off by your organization's policy or this environment's settings.` | [フィードバックがオフになっている](#feedback-is-turned-off) |
| VS Code の統合ターミナルで `claude` が見つからない | [VS Code で Claude Code CLI を実行する](https://code.claude.com/docs/ja/vs-code-settings.md#run-cli-in-vs-code) |

## ボタンやコマンドが見つからない

ボタンやコマンドが見つからない場合は、それが [**New Look** 設定](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)を必要とするものか、または[その設定によって変わるもの](https://code.claude.com/docs/ja/vs-code-settings.md#differences-with-new-look-off)かを確認してください。また、機能や[コマンド](https://code.claude.com/docs/ja/vs-code-settings.md#vs-code-commands-and-shortcuts)には最低バージョンがあるため、拡張機能ビューで VS Code 拡張機能を更新してください。拡張機能のバージョン番号は、同梱されている Claude Code のバージョンと一致します。

## インストール、起動、サインインの問題を解決する

これらの問題により、VS Code 拡張機能のインストール、[チャットパネル](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-chat-panel)の表示、会話の開始ができなくなることがあります。

### VS Code 拡張機能をインストールできない

[インストールリンク](https://code.claude.com/docs/ja/vs-code.md#install-the-extension)でエディターが開かない場合は、確認を求められた際にブラウザーがリンクを開くことを許可してください。エディターで `Cmd+Shift+X`（Mac）または `Ctrl+Shift+X`（Windows/Linux）を押し、「Claude Code」を検索することもできます。

Claude Code 拡張機能が一覧に表示されない場合は、[Open VSX](https://open-vsx.org/extension/Anthropic/claude-code) からお使いのプラットフォーム用の `.vsix` ファイルをダウンロードしてください。次に、コマンドパレットから **Extensions: Install from VSIX** を実行します。

### Claude アイコンが表示されない

エディターの右上や左側のアクティビティバーに [Claude アイコン](https://code.claude.com/docs/ja/vs-code.md#get-started)が表示されない場合は、次の点を確認してください。

* **ファイルを開く**: エディターのアイコンは、ファイルを開いている間に表示されます
* **ワークスペースの信頼を確認する**: VS Code 拡張機能は[制限モード](https://code.visualstudio.com/docs/editor/workspace-trust)では動作しません。フォルダーを信頼する場合は、コマンドパレットから **Workspaces: Manage Workspace Trust** を実行してください。
* **VS Code のバージョンを確認する**: VS Code の **About** ダイアログを開き、バージョンが 1.94.0 以降であることを確認します
* **競合を確認する**: 他の AI 拡張機能を一時的にオフにします

[ステータスバーまたはコマンドパレットからチャットパネルを開く](https://code.claude.com/docs/ja/vs-code-guide.md#other-ways-to-open-claude-code)こともできます。

### チャットパネルが空白になる、または読み込めない

チャットパネルが空の状態で開く場合は、VS Code 拡張機能を v2.1.309 以降に更新し、コマンドパレットから **Developer: Reload Window** を実行してください。その後 `Claude Code couldn’t load` という通知が表示された場合は、通知に記載された手順を試してください。

それでもチャットパネルが読み込まれない場合は、コマンドパレットから **Claude Code: Show Logs** を実行してログをコピーします。ログから非公開の情報を削除してから、公開トラッカーで[問題を報告](https://github.com/anthropics/claude-code/issues)してください。

### チャットパネルでサインインを求められる

予期しないサインインの要求は、次のケースごとに対処方法が異なります。

* **`Not logged in · Please run /login` が表示される場合**: 自動的に開く画面でサインインします。画面が開かない場合は、コマンドパレットから **Developer: Reload Window** を実行してください。
* **シェルで `ANTHROPIC_API_KEY` を設定している場合**: Claude アカウントでサインインしてください。代わりにキーを使用するには、次の手順に従います。
  1. [スタンドアロン CLI](https://code.claude.com/docs/ja/setup.md) をインストールします。
  2. そのシェルで `claude` を実行し、[キーを承認](https://code.claude.com/docs/ja/authentication.md#authentication-precedence)します。
  3. VS Code を終了し、そのシェルから `code .` で起動して変数を引き継がせます。

### Claude が応答しない

Claude がプロンプトに応答しない場合は、[スタンドアロン CLI](https://code.claude.com/docs/ja/setup.md) をインストールし、ターミナルで `claude` を実行して、より詳細なエラーを確認してください。その後、[問題を報告](#report-a-problem)してください。

## セッションの問題を解決する

これらの問題は、会話を再開したとき、ウィンドウを再読み込みしたとき、または[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)を実行したときに発生します。見つからない会話については、[見つからないセッションを探す](https://code.claude.com/docs/ja/vs-code-guide.md#find-a-missing-session)を参照してください。

### 会話が別の場所でまだ開かれている

プロンプトボックスの代わりに `This session is still open somewhere else` が表示される場合は、別の Claude Code プロセスがその会話を開いています。1 つの会話を 2 か所で使用するとメッセージが混在する可能性があるため、**Open here anyway** をクリックする前に、他のプロセスが終了していることを確認してください。

* **別の場所で開いている場合**: 実行中のターミナルで `claude` を終了するか、別の VS Code ウィンドウで会話を閉じます。
* **他に何も開いていない場合**: 約 10 分待ちます。VS Code 拡張機能の再起動前から残っていたプロセスは、通常その時間内に終了します。

### 再開した会話が最初は空白になる

[過去の会話を再開](https://code.claude.com/docs/ja/vs-code-guide.md#resume-past-conversations)したとき、または会話が[再読み込み後に復元](https://code.claude.com/docs/ja/vs-code-guide.md#continue-conversations-after-a-reload)されたとき、その会話の Claude Code プロセスが起動するまでメッセージが空白のままになることがあります。約 1 秒後、空白部分に `Waiting for your plugins…` または `Starting Claude Code…` が表示されます。

メッセージが表示されるまで待ってください。メッセージはプロセスの準備ができた時点で表示されます。起動に時間がかかる場合は 20 秒後に表示されます。

### 会話がフリーズする、または再度開かれなかった

再読み込み後の通知に `was not reopened` が表示される場合は、会話を開く処理が 2 回連続で完了しなかったため、新しいチャットが開かれています。会話自体は変更されていません。再試行するには、**Open it anyway** をクリックします。

会話の読み込み中にチャットパネルがフリーズしたり `Something went wrong` が表示されたりする場合は、コマンドパレットから **Developer: Reload Window** を実行してください。VS Code 拡張機能のバージョン 2.1.301 以降では、会話の読み込みに 2 回失敗すると新しいチャットが開きます。

### 再開後に plan モードがオフになっている

会話の再開後に [plan モード](https://code.claude.com/docs/ja/vs-code-guide.md#review-a-plan)がオフになっていて、計画を続けたい場合は、次のメッセージを送信する前に[権限モードを](https://code.claude.com/docs/ja/vs-code-guide.md#switch-permission-modes) **Plan** に切り替えてください。

再開する会話が plan モードで終了していた場合、Claude Code は plan モードを復元します。Claude Code v2.1.246 以降が必要です。次のケースでは、VS Code 拡張機能のバージョン 2.1.335 以降で plan モードに切り替えた場合にのみ、Claude Code は plan モードを復元します。

* 拡張機能が、`claudeCode.initialPermissionMode` 設定、または以前の会話で選択した権限モードから[開始時の権限モードを選択](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)する場合
* `claudeCode.claudeProcessWrapper` 設定を構成している場合
* [拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)によって [`ExitPlanMode`](https://code.claude.com/docs/ja/tools-reference) ツールが削除されている場合
* [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) 設定がオンになっている場合

### サブエージェントの下に Run in background が表示されない

メインの会話から起動した[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)を Claude が待ち始めると、すぐに **Run in background** アクションが表示されます。コマンドの下では、このアクションは約 2 秒後に表示されます。

VS Code のデフォルトでは、ほとんどのサブエージェントにこのアクションは表示されません。特定のサブエージェントについて理由を確認するには、[エージェントマップ](https://code.claude.com/docs/ja/vs-code-guide.md#monitor-background-processes)で、どのエージェントから分岐しているかを確認してください。

* **メインエージェントの場合**: そのサブエージェントはバックグラウンドで起動されているため、Claude はそれを待っておらず、そのまま作業を続けられます。代わりに Claude にサブエージェントを待たせたい場合は、[Claude にサブエージェントを待たせる](https://code.claude.com/docs/ja/sub-agents.md#let-claude-wait-for-a-subagent)を参照してください。
* **別のサブエージェントの場合**: このアクションは、メインエージェントが起動したサブエージェントにのみ表示されます。[ネストされたサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#let-subagents-spawn-their-own-subagents)を早期に終了するには、マップでその行をクリックし、カード上の **Stop agent** をクリックします。その後、そのサブエージェントを待っていたサブエージェントが処理を続行します。

## Claude がターミナルのコマンドや開いているタブを参照できない

チャットパネルから Claude が[ターミナルのコマンドや開いているタブを参照](https://code.claude.com/docs/ja/vs-code-guide.md#let-claude-read-your-terminal-commands-and-open-tabs)できない場合は、次のよくある原因を確認してください。

* **シェル統合がない**: Claude は VS Code の[シェル統合](https://code.visualstudio.com/docs/terminal/shell-integration)を通じてコマンドを参照しますが、これはコマンドプロンプトや、デフォルトの実行ポリシー下の Windows PowerShell では利用できません。シェル統合のないターミナルでは、[`@terminal` で出力を含めてください](https://code.claude.com/docs/ja/vs-code-guide#add-context-to-a-prompt)。
* **Attach Open File がオフになっている**: [Attach Open File 設定](https://code.claude.com/docs/ja/vs-code-guide.md#keep-your-selection-and-open-file-out-of-your-messages)がオフの間、Claude はタブを一覧表示できません
* **サードパーティプロバイダーを使用している、またはテレメトリをオフにしている**: Amazon Bedrock や、[フィーチャーフラグの取得をスキップするその他のセッション](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)では、ターミナルとタブへのアクセスは利用できません
* **プロセスラッパーが設定されている**: [`claudeProcessWrapper` 拡張機能設定](https://code.claude.com/docs/ja/vs-code-settings#startup-settings)を設定している場合、ターミナルとタブへのアクセスは利用できません

## キーボードショートカットの問題を解決する

オペレーティングシステムや Claude Code がすでにそのキーを使用している場合、ショートカットが機能しないことがあります。

### macOS で Cmd+Esc が機能しない

macOS Tahoe 以降では、システムのゲームオーバーレイがデフォルトで `Cmd+Esc` を使用するため、VS Code にこのキーが届きません。ショートカットを解放するには、**System Settings > Keyboard > Keyboard Shortcuts > Game Controllers** に移動し、**Game Overlay** のチェックを外してください。

または、VS Code 拡張機能を別のキーに割り当て直すこともできます。VS Code の[キーボードショートカットエディター](https://code.visualstudio.com/docs/configure/keybindings)（`Cmd+K Cmd+S`）を開き、`Claude Code: Focus Input` を検索して、新しいキーボードショートカットを割り当てます。結果にコマンドが複数回表示される場合は、各行に同じキーボードショートカットを割り当ててください。

### プロンプトボックスで Ctrl+J を押すと改行が追加される

`Ctrl+J` で改行が追加されないようにするには、`~/.claude/keybindings.json` で[キーの割り当てを解除](https://code.claude.com/docs/ja/keybindings.md#unbind-default-shortcuts)し、コマンドパレットから **Developer: Reload Window** を実行します。VS Code 拡張機能のバージョン 2.1.309 以降が必要です。[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) 変数を設定している場合、`keybindings.json` はそのディレクトリにあります。

すでにファイルがある場合は、`context` フィールドが `Chat` であるエントリの `bindings` オブジェクトに `"ctrl+j": null` の行を追加します。ファイルに `Chat` エントリがない場合は、追加してください。

次の例は、`Ctrl+J` の割り当てを解除する `keybindings.json` ファイル全体です。

```json theme={null}
{
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+j": null
      }
    }
  ]
}
```

それでも `Ctrl+J` で改行が追加される場合は、**Claude Code: Show Logs** を実行してください。ログに `Ctrl+J in the chat input still inserts a newline` が含まれている場合は、そのメッセージが示す問題を修正してください。

## TLS インスペクションを行うプロキシ環境下で音声入力または Cloud タブが失敗する

ネットワークのプロキシが TLS トラフィックを検査している場合、Claude Code がプロキシの証明書を信頼するまで、[音声入力](https://code.claude.com/docs/ja/voice-dictation.md)と [**Cloud** タブ](https://code.claude.com/docs/ja/vs-code-guide.md#resume-cloud-sessions-from-claude-ai)が失敗することがあります。次のようなメッセージが表示されます。

* **音声入力**: `Dictation error: Couldn’t connect to the speech service`、または以前のバージョンでは `Dictation error: WebSocket error:`。原因を確認するには、コマンドパレットから **Claude Code: Show Logs** を実行します。最新の `WebSocket error` 行に、`unable to get local issuer certificate` などの証明書エラーがないか確認してください。
* **Cloud タブ**: `Couldn’t load cloud sessions`、`Cloud sessions could not be loaded`、または `Cloud sessions could not be read right now`。`Your organization's policy could not be checked` が表示されることもあります。以前のバージョンでは `Remote server is not connected` が表示されます。
* **拡張機能のログ**（**Claude Code: Show Logs** で開きます）: `an authority that Claude Code does not trust`

証明書を信頼させるには、VS Code 拡張機能のバージョン 2.1.307 以降で次の手順に従ってください。

**1. 証明書を入手する**

IT チームに、プロキシのルート CA 証明書を PEM ファイルで提供してもらいます。

**2. Claude Code に証明書を指定する**

`~/.claude/settings.json` の `env` ブロックで、[`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/ja/network-config#custom-ca-certificates) 変数にファイルのフルパスを `~` なしで設定します。Windows では、`C:\\certs\\example-ca.pem` のように各バックスラッシュを 2 つ重ねてください。

ウィンドウが WSL、SSH ホスト、または dev container に接続されている場合は、証明書ファイルと設定をそのシステム上に配置してください。

```json ~/.claude/settings.json theme={null}
{
  "env": {
    "NODE_EXTRA_CA_CERTS": "/etc/ssl/certs/example-ca.pem"
  }
}
```

**3. 再試行する**

**Developer: Reload Window** を実行してから、録音を開始するか [**Cloud** タブ](https://code.claude.com/docs/ja/vs-code-guide.md#resume-cloud-sessions-from-claude-ai)を開きます。**Reconnect** が表示された場合はクリックしてください。

エラーが再発する場合は、**Claude Code: Show Logs** を実行して `NODE_EXTRA_CA_CERTS` を検索してください。Claude Code が証明書ファイルを使用できない場合は、該当する行に理由が示されています。

## 応答内の数式が数式ではなくコードとして表示される

応答に数式ではなく `\frac{a}{b}` のような LaTeX コードが表示される場合は、VS Code 拡張機能のバージョンが 2.1.301 以降であることを確認してください。その後、数式だけを `$$` ブロックとして再送するよう Claude に依頼してください。

## アンインストール後に VS Code 拡張機能が戻ってくる

VS Code の実行中に外部ターミナルから `/ide` を実行すると、[Claude Code CLI](https://code.claude.com/docs/ja/vs-code-settings.md#run-cli-in-vs-code) が VS Code 拡張機能を再インストールします。v2.1.318 より前のバージョンでは、統合ターミナルで `claude` を起動した場合にも再インストールされていました。

CLI による拡張機能の再インストールを止めるには、`~/.claude.json` で [`autoInstallIdeExtension`](https://code.claude.com/docs/ja/settings-reference#autoinstallideextension) キーを `false` に設定してから、もう一度[拡張機能をアンインストール](https://code.claude.com/docs/ja/vs-code-settings.md#uninstall-the-extension)してください。

## VS Code 拡張機能のアンインストール後にデータを削除する

拡張機能をアンインストールしても、Claude Code のデータはコンピューター上に残ります。これには次のものが含まれます。

* `~/.claude/projects` 内のセッション。これは CLI も読み取ります。1 つのプロジェクトのセッションと関連するローカルデータを削除するには、[`claude purge`](https://code.claude.com/docs/ja/claude-directory#clear-local-data) を実行します。これには[スタンドアロン CLI](https://code.claude.com/docs/ja/setup.md) が必要です。
* `~/.claude/settings.json` 内の設定。これは CLI も読み取ります。設定を削除するには、そのファイルから該当するキーを削除します。
* VS Code のユーザー設定内の `claudeCode.*` 設定。削除するには、コマンドパレットから **Preferences: Open User Settings (JSON)** を実行し、`claudeCode.*` の行を削除します。
* 保存された[ログイン情報](https://code.claude.com/docs/ja/authentication.md#credential-management)。これは CLI も使用します。削除するには、アンインストール前にプロンプトボックスで `/logout` と入力するか、スタンドアロン CLI からいつでも `claude auth logout` を実行します。ログアウトすると、保存された MCP サーバーのログイン情報とプラグインのシークレットも失われます。

[ブックマーク](https://code.claude.com/docs/ja/vs-code-guide.md#work-with-responses)と各セッションに保存された権限モードを削除するには、お使いのプラットフォームにおける拡張機能のストレージディレクトリを削除してください。

次のコマンドは、ローカルの VS Code ウィンドウ用のディレクトリを削除します。

> [tab] macOS
>
> ```bash theme={null}
> rm -rf ~/Library/"Application Support"/Code/User/globalStorage/anthropic.claude-code
> ```

> [tab] Linux
>
> ```bash theme={null}
> rm -rf ~/.config/Code/User/globalStorage/anthropic.claude-code
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> Remove-Item -Recurse -Force "$env:APPDATA\Code\User\globalStorage\anthropic.claude-code"
> ```

## 問題を報告する

バグを報告するには、プロンプトボックスで `/` をクリックし、[コマンドメニュー](https://code.claude.com/docs/ja/vs-code-settings.md#command-menu)の **Report a problem** をクリックします。`/bug` または `/feedback` を入力し、必要に応じて説明を添えてレポートに事前入力することもできます。ファーストパーティ接続で Anthropic にサインインしている状態でレポートを送信すると、Claude Code はそれを Anthropic に送信します。Claude Code v2.1.229 以降が必要です。

サードパーティプロバイダーを使用している場合、または Anthropic の認証情報がない場合は、何も送信されません。レポートダイアログには、記入を始める前にその旨が表示されます。送信すると、既知の API キーとトークンのパターンが秘匿化された状態で、レポートが [`~/.claude/feedback-bundles/` 配下のローカルアーカイブ](https://code.claude.com/docs/ja/data-usage#telemetry-services)として保存されます。レポートをコンピューターに保存するには、Claude Code v2.1.284 以降が必要です。アーカイブは Anthropic のアカウント担当者に送付するか、サポートリクエストに添付してください。

### フィードバックがオフになっている

組織のポリシーで製品フィードバックがオフになっている場合、[コマンドメニュー](https://code.claude.com/docs/ja/vs-code-settings.md#command-menu)に **Report a problem** は表示されません。`/bug` コマンドと `/feedback` コマンドは、レポートを開く代わりに `Feedback is turned off by your organization's policy or this environment's settings.` という通知を表示します。Claude Code v2.1.284 以降では、`DISABLE_FEEDBACK_COMMAND` または `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 環境変数を設定した場合もフィードバックがオフになり、レポートを開こうとすると代わりにその通知が表示されます。

## 関連リソース

* [インストールとログインのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md): インストールとサインインのエラー
* [エラーリファレンス](https://code.claude.com/docs/ja/errors.md): その他のエラーメッセージ
* [GitHub issues](https://github.com/anthropics/claude-code/issues): バグの検索または報告
