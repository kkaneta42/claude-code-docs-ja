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

# デスクトップアプリ

> Claude Desktop の Code タブのリファレンス：並列セッション、差分レビュー、アプリプレビュー、コンピュータ使用、コネクタ、エンタープライズ設定。

Claude Desktop アプリでは、Claude Code は **Code** タブです。アプリにはチャットと [Cowork](https://claude.com/product/cowork) もあり、Cowork はより長いエージェント型の作業を担います。このページは Code タブのリファレンスです。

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

インストール後、Claude を起動してサインインし、**Code** タブをクリックします。最初のセッションのウォークスルーについては、[はじめにガイド](https://code.claude.com/docs/ja/desktop-quickstart.md)を参照してください。

Code タブでは、各会話は独自のチャット履歴を持つ **セッション** です。サイドバーにはセッションが一覧表示され、複数のセッションを並列で実行できます。セッション内では以下のことができます：

* [diff ビューで変更をレビューしてコメント](#review-changes-with-diff-view)してから、[CI を通じて結果の PR を監視](#monitor-pull-request-status)
* [埋め込みブラウザで実行中のアプリをプレビュー](#preview-your-app)し、Claude が独自の変更を検証し、[外部サイトを並べて開く](#browse-external-sites)
* [iOS Simulator ペインで iOS アプリを実行してテスト](https://code.claude.com/docs/ja/desktop-ios-simulator.md)する Claude を監視
* [ペインを配置](#arrange-your-workspace)して、チャット、diff、ブラウザ、ターミナル、ファイルエディタを並べて表示
* セッションのコンテキストを使用する[サイド質問](#ask-a-side-question-without-derailing-the-session)を尋ねて、セッションを脱線させない
* Claude に[他のセッションを確認、メッセージ送信、またはアーカイブ](#work-across-sessions)させる
* [外部ツールを接続](#connect-external-tools)（GitHub、Slack、Linear など）
* Claude に[アプリを開いてスクリーンを制御](#let-claude-use-your-computer)させる
* マシン上、[クラウド](#run-long-running-tasks-in-the-cloud)上、または [SSH](#ssh-sessions) 上で実行

[スケジュール済みの定期的な作業](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md)、[キーボードショートカット](#keyboard-shortcuts)、または[電話からタスクを送信](https://code.claude.com/docs/ja/mobile.md)については、リンクされたページとセクションを参照してください。既にターミナルベースの CLI を使用している場合は、[CLI 比較](#coming-from-the-cli)を参照して、何が引き継がれるかを確認してください。

## セッションを開始する

最初のメッセージを送信する前に、プロンプトボックスの下の行で環境、プロジェクトフォルダ、モデルを選択し、権限モードを選択してください：

* **環境**：環境セレクタを使用して、Claude が実行される場所を選択します。[環境設定](#environment-configuration)を参照してください。
  * 新しいセッションで環境がプロンプトボックスの下ではなく上に表示される場合は、[以前のレイアウトの手順](#check-which-layout-you-have)に従ってください。
  * プロンプトボックスがウィンドウの中央にある場合は、[中央のプロンプトボックスの手順](#start-a-session-from-a-centered-prompt-box)に従ってください。
* **プロジェクトフォルダ**：環境セレクタの隣にあるプロジェクトフォルダコントロールをクリックして、Claude が作業するフォルダを選択します。
  * **クラウドセッション**：フォルダの代わりに[リポジトリ](#run-long-running-tasks-in-the-cloud)を選択します
  * **[保存済みのローカルまたは SSH 環境](#create-a-saved-environment)**：環境にはすでにフォルダが設定されています。フォルダを変更するには、[環境を編集](#use-edit-or-remove-a-saved-environment)します。
* **権限モード**：行にある[モードセレクタ](#choose-a-permission-mode)、またはプロンプトボックスの **+** メニューにある **Permission mode** オプションを使用して、Claude がどの程度の自律性を持つかを選択します。セッション中に権限モードを変更できます。
* **モデル**：行の右端寄りにあるモデルピッカーから[モデル](https://code.claude.com/docs/ja/model-config.md#available-models)を選択します。セッション中にモデルを変更できます。

タスクを入力して**Enter**キーを押して開始します。

### 中央のプロンプトボックスからセッションを開始する

新しいセッションでプロンプトボックスがウィンドウの中央に表示される場合は、プロンプトボックスの下にあるメニューでフォルダと Claude の実行場所を選択します：

* **プロジェクトフォルダ**：最初のコントロールであるフォルダメニューを開き、最近使用したフォルダまたは **Open a folder** オプションを選択します。クラウドセッション用のリポジトリは **Repositories** サブメニューに、保存済みの環境は **Environments** サブメニューにあります。
* **Claude の実行場所**：2 番目のコントロールである **Runs on** メニューを開き、**Local** または **Cloud** を選択します。
  * SSH 接続と WSL ディストリビューションは **Other machines** サブメニューにあります。
  * フォルダを 1 つ選択し、それがローカルの Git リポジトリである場合は、**Runs on** メニューの下部に **Branch** オプションと **Worktree** スイッチがあります。
* **Runs on メニューが表示されない場合**：再表示するには、フォルダメニューを開き、選択した環境から別の環境に切り替えます：
  * **自分のコンピュータ上またはクラウド上の場合**：**Open a folder** を選択してフォルダを選びます
  * **SSH マシンまたは WSL ディストリビューション上の場合**：**Environments > Other machines** の下でその名前を選択します

## コードの操作

Claude に適切なコンテキストを提供し、それが独立して実行する量を制御し、変更内容を確認します。

### プロンプトボックスを使用する

Claude に実行させたいことを入力して**Enter**キーを押して送信します。Claude はプロジェクトファイルを読み取り、[権限モード](#choose-a-permission-mode)に基づいて変更を加えてコマンドを実行します。いつでも Claude を中断できます：停止ボタンをクリックして即座に中断するか、修正を入力して**Enter**キーを押して実行中のアクションを停止せずに送信します。Claude は現在のアクションが完了した後に修正を読み取り、次のステップの前に調整します。

プロンプトボックスの横の**+**ボタンをクリックすると、ファイル添付、[スキル](#use-skills)、[コネクタ](#connect-external-tools)、および[プラグイン](#install-plugins)にアクセスできます。

### 音声通話で Claude と話す

音声通話を開始するには、プロンプトボックスに **Talk to Claude** ボタンが表示されている場合はそれをクリックします。Claude は音声で応答し、リクエストをセッションに渡します。権限プロンプトとプランの承認には画面上で回答します。通話を終了するには、**End call** をクリックします。

**Talk to Claude** ボタンには次のアイコンが表示されています：

![Talk to Claude アイコン：中央が最も高い 5 本の縦棒](https://mintcdn.com/claude-code/4KnY2PXVwLx7T7zv/images/voice-call-icon.svg?fit=max\&auto=format\&n=4KnY2PXVwLx7T7zv\&q=85\&s=43f4ee93a8165ece34f8b98e1d32860c)

音声通話は Pro、Max、Ultra、および Team プランでパブリックベータとして提供されています。[claude.ai/code](https://claude.ai/code) のクラウドセッションで同じボタンが表示される場合は、そこでも通話を開始できます。

### 提案されたプロンプトを受け入れる

Claude が返信した後、Code タブでは、空のプロンプトボックスに次のプロンプトの提案がグレーのテキストで表示されることがあります。Claude Code は、会話をもとに短いバックグラウンドリクエストで[各提案を生成](https://code.claude.com/docs/ja/interactive-mode.md#prompt-suggestions)します。このリクエストはプランの使用制限または API コストにカウントされます。

* **提案を使用する**：**Tab** キーまたは **Right arrow** キーを押すと提案がプロンプトボックスに配置されます。必要に応じて編集してから、**Enter** キーを押して送信します。提案を受け入れる前に **Enter** キーを押しても、提案は送信されません。
* **独自のプロンプトを書く**：入力を開始します。提案は、プロンプトボックスが空で、添付ファイルがない場合にのみ表示されます。

提案を停止するには、**Settings > Code** または **Settings > Claude Code** で **Prompt suggestions** をオフにします。各セッションでは、次回の開始または再開時から提案が表示されなくなります。

### ファイルとコンテキストをプロンプトに追加する

Claude にファイルを渡すには、プロンプトボックスでファイルを @mention するか添付します：

* **@mention ファイル**：`@` の後にファイル名を入力して、ファイルを会話コンテキストに追加します。
  * **クラウドセッションの場合**：`@` でファイルを一覧表示できるのは、最初のメッセージを送信した後のみです。`@` で何も表示されない場合は、ファイルなしで最初のメッセージを送信し、次のメッセージでそのファイルを @mention します。
* **ファイルを添付**：プロンプトボックスの横の **+** ボタンから画像、PDF、およびその他のファイルをプロンプトに添付するか、ファイルをプロンプトに直接ドラッグアンドドロップします。これはバグのスクリーンショット、デザインモックアップ、または参照ドキュメントを共有するのに便利です。
  * **[WSL セッション](https://code.claude.com/docs/ja/desktop-wsl.md)の場合**：**+** メニューに **Add files or photos** ではなく **Add image** が表示される場合、添付できるのは画像のみです。セッションのフォルダにあるその他のファイルを Claude に渡すには、そのファイルを @mention します。

### 権限モードを選択する

権限モードは、ファイルの編集、コマンドの実行、またはその両方の前に Claude が確認するかどうかを制御します。変更を自分で承認するには、Manual に切り替えます。

権限モードは、次のうち表示されているコントロールから切り替えることができます：

* プロンプトボックスの下の行にあるモードセレクタ
* プロンプトボックスの **+** メニューにある **Permission mode** オプション

新しいローカルセッションのデフォルトの権限モードを設定するには、[設定ファイル](https://code.claude.com/docs/ja/settings.md#where-settings-live)に `permissions.defaultMode` を追加します。

ローカルセッションで選択したモードはフォルダごとに記憶され、プロジェクトの `.claude/` 設定にある `defaultMode` より優先されます。ただし、新しいローカルセッションが `~/.claude/settings.json` または管理設定の `defaultMode` で開始される場合もあるため、最初のメッセージを送信する前に権限モードを確認してください。Plan を選択した場合は、このセッションにのみ適用されます。

| モード | 設定キー | 動作 |
| - | - | - |
| **Manual** | `default` | Claude はファイルの編集またはコマンドの実行の前に確認を求めます。差分を確認し、各変更を受け入れるか拒否できます。 |
| **Accept edits** | `acceptEdits` | Claude はファイル編集と`mkdir`、`touch`、`mv`などの一般的なファイルシステムコマンドを自動的に受け入れますが、クラウドセッション以外では、読み取り専用ではないその他のターミナルコマンドの実行前には引き続き確認を求めます。ファイル変更を信頼し、より高速な反復を望む場合に使用します。 |
| **Plan** | `plan` | Claude はファイルを読み取り、コマンドを実行して探索してから、作業を開始する前にプランを提案します。アプローチを最初に確認したい複雑なタスクに適しています。 |
| **Auto** | `auto` | Claude は日常的な権限プロンプトなしで実行されます。ほとんどのシェルコマンドやネットワークリクエストなどのアクションが実行される前に、バックグラウンドの分類器がそれらがユーザーのリクエストに沿っているかを確認します。モードセレクターで **Auto** オプションがグレーアウトしているか表示されない場合は、[auto モードの利用可否](#auto-mode-availability)を参照してください。 |
| **Bypass permissions** | `bypassPermissions` | Claude はほとんどの権限プロンプトをスキップします。ただし、[どのモードも自動承認しないアクション](https://code.claude.com/docs/ja/permission-modes.md#actions-no-mode-auto-approves)や、セッションの削除などのデスクトップアクションは、引き続きチェックによって停止されることがあります（[セッションのアーカイブ](#work-across-sessions)は実行されます）。`--dangerously-skip-permissions`と同等です。Pro、Max、および Ultra プランでは、**Settings > Code** または **Settings > Claude Code** の「Allow bypass permissions mode」で有効にします。Team および Enterprise プランでは、組織ポリシーで制御されます。サンドボックス化されたコンテナまたは VM でのみ使用してください。 |

次のいずれかの場所で `permissions.defaultMode` キーを `dontAsk` に設定すると、モードセレクタには新しいローカル、SSH、または WSL セッション向けに [`dontAsk` モード](https://code.claude.com/docs/ja/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)が表示されます：

* [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)
* [コンピューターの管理設定](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)。Windows では、管理設定ファイルを追加する前に [WSL セッションをオンのままにしてください](https://code.claude.com/docs/ja/admin-setup.md#wsl-sessions-in-claude-code-desktop)
* `~/.claude/settings.json`（ローカルセッションの場合）

`dontAsk` には、WSL セッションでは Claude Desktop v18.57950.0 以降、[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用する場合は v5.11492.0 以降が必要です。

> [!TIP]
>
> 複雑なタスクを Plan で開始して、Claude が変更を加える前にアプローチをマップアウトするようにします。プランを承認したら、Accept edits または Manual に切り替えて実行します。このワークフローの詳細については、[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)を参照してください。

クラウドセッションは Accept edits、Plan、および Auto をサポートしています。Accept edits モードでは、ほとんどのクラウドセッションで、Claude は確認を求めずにほとんどのシェルコマンドを実行し、ほとんどのファイル編集を行うことができます。Bypass permissions はクラウドセッションでは利用できません。[自己ホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)のセッションを含みます。

エンタープライズ管理者は利用可能な権限モードを制限できます。詳細については、[エンタープライズ設定](#enterprise-configuration)を参照してください。

#### auto モードの利用可否

auto モードは Anthropic API のすべてのユーザーが利用でき、Claude Opus 4.6 以降、Sonnet 4.6 以降、Haiku 5.5、または[Fable モデル](https://code.claude.com/docs/ja/model-config.md#work-with-fable)が必要です。組織管理者は[管理設定](#managed-settings)の`disableAutoMode`キーで auto モードをオフにできます。

Amazon Bedrock、Microsoft Foundry、または Google Cloud の Agent Platform（旧 Vertex AI）などの[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)でも、同じモデルで auto モードを利用できます。これらのプロバイダーでは、Opus 4.6 と Sonnet 4.6 には Claude Desktop v6.28899.2 以降も必要です。Opus 4.6 または Sonnet 4.6 を選択しているときに **Auto** オプションが `Not available for the selected model` と表示されてグレー表示になっている場合は、[バージョンを確認](#check-your-version)して Desktop を更新してください。

### アプリをプレビューする

Claude は dev サーバーを起動し、Browser ペインで開いて変更を確認できます。これはフロントエンド Web アプリとバックエンドサーバーの両方で機能します：Claude は API エンドポイントをテストし、サーバーログを表示し、見つけた問題を反復処理できます。いつでも Claude にプレビューを要求できます。

ローカルセッションでは、Claude の返信内にある HTML、PDF、またはビデオファイルへのリンクをクリックすると、Browser ペインで開きます。SSH または WSL セッションでは、[HTML ファイルをプレビュー](#preview-html-files-in-ssh-and-wsl-sessions)できます。

> [!NOTE]
>
> [SSH セッション](#ssh-sessions)では、Claude は Browser ペインのツールを利用できないため、ペインでアプリを開いたり、変更を[自動検証](#auto-verify-changes)したりすることができません。ペインの **Dev servers** メニューと[設定済みのプレビューサーバー](#configure-preview-servers)も利用できません。アプリを自分で確認するには、リモートマシンでサーバーを起動してから、[そのポートをコンピューターに転送](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#reach-a-port-on-the-remote-machine)します。

ローカルセッションで Claude がサーバーを起動した後に Browser ペインが開いていない場合は、チャット内のサーバーのカードにある **Open** をクリックします。

Browser ペインから、以下を実行できます：

* Browser ペインで実行中のアプリと直接対話する
* Claude が自身の変更を検証する様子を確認できます。スクリーンショットを撮影し、DOM を検査し、要素をクリックし、フォームに入力し、見つけた問題を修正します
* Browser ペインのヘッダーにある **Dev servers** メニューから、サーバーを開始または停止する、またはすべてのサーバーを一度に停止する
* Browser ペインの **⋯** メニューにある **Keep cookies** で、Desktop を終了した後も Browser がクッキーを保持するかどうかを選択する。SSH セッションでは、どちらのオプションを選択してもクッキーは失われます。

Claude はプロジェクトに基づいて初期サーバー設定を作成します。アプリがカスタム dev コマンドを使用する場合、`.claude/launch.json`を編集してセットアップに合わせます。完全なリファレンスについては、[プレビューサーバーを設定する](#configure-preview-servers)を参照してください。

Browser の保存データをクリアするには、Browser ペインの **⋯** メニューで **Clear browsing data** を選択します。**Let Claude use the built-in browser** をオンまたはオフにするには、**Settings > Code** または **Settings > Claude Code** に移動します。

#### SSH および WSL セッションで HTML ファイルをプレビューする

[SSH](#ssh-sessions) または [WSL](https://code.claude.com/docs/ja/desktop-wsl.md) セッションでは、Claude の返信内にある HTML ファイルへのリンクをクリックすると、Browser ペインでそのファイルをプレビューできます。プレビュー内のグラフや表が空のままの場合は、その上に表示される通知で理由を確認できます：

* **通知にスクリプトが実行されないと書かれている場合**：Claude Desktop v4.23118.0 より前のバージョンでは、これらのプレビューでスクリプトが実行されなかったため、Desktop を更新してファイルを再度開きます。Desktop が最新であっても通知が表示されたままの場合は、Desktop を再起動します。それでも表示される場合は、[組織でスクリプトがオフになっている](#turn-off-scripts-in-ssh-and-wsl-previews-for-your-organization)可能性があるため、管理者に問い合わせてください。
* **通知にスクリプトについて何も書かれていない場合**：たとえば `Parts may be missing here` です。ファイルに記述されたスクリプトは実行されますが、ライブラリを Web から読み込むグラフは空のままです。通知に **Export** ボタンがある場合は、それを選択し、保存したファイルをブラウザで開きます。ブラウザでは Web からのコンテンツが読み込まれます。

通知を閉じた場合は、ファイルを再度開くと通知が再び表示されます。

#### 組織の SSH および WSL プレビューでスクリプトをオフにする

Browser ペインと [**Files** ペイン](#open-and-edit-files)で [SSH および WSL セッションでの HTML プレビュー](#preview-html-files-in-ssh-and-wsl-sessions)がスクリプトを実行しないようにするには、[`disableRemotePreviewScripts` 管理設定](#managed-settings)を `true` に設定します。ユーザーは引き続き外部サイトを閲覧できます。Browser ペインには Claude Desktop v5.1231.0 以降、ファイルペインには v7.37095.0 以降が必要です。

> [!NOTE]
>
> v5.1231.0 より前のバージョンで Browser ペインの HTML プレビューのスクリプトを停止するには、Desktop を更新するか、`disableBrowserExternalNavigation` も `true` に設定します。その場合、`disableBrowserExternalNavigation` を受け取るすべてのコンピューターで、ユーザーは[外部サイトを閲覧できなくなります](#restrict-external-browsing-for-your-organization)。`disableBrowserExternalNavigation` を設定する前に、[Cowork とチャットへの影響](#external-browsing-settings-also-apply-to-cowork-and-chat)を確認してください。ファイルペインについては、どちらのキーも v7.37095.0 以降が必要なため、Desktop を更新してください。

各キーは、[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)で設定するか、Desktop を実行するコンピューター上の [Claude Code MDM ポリシーまたは管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)で設定します。Desktop は、リモートマシン、WSL ディストリビューション、[`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper)、または [Desktop 独自のポリシー](#device-management-policies)からこれらのキーを読み取りません。[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用する場合は、MDM ポリシーまたはファイルを使用します。

> [!WARNING]
>
> Desktop を実行するコンピューターがまだ Claude Code の管理設定を受け取っていない場合は、作成する管理設定で [`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior) も `"merge"` に設定してください。Desktop は独自のポリシーを Claude Code に渡しますが、`"merge"` がない場合、コンピューターに管理設定が存在すると Claude Code は[そのポリシーを無視します](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)。Windows では、管理設定ファイルを作成すると、[許可する](https://code.claude.com/docs/ja/admin-setup.md#wsl-sessions-in-claude-code-desktop)までユーザーは WSL セッションも利用できなくなります。
>
> コンピューターがすでに Claude Code の管理設定を受け取っている場合は、その管理設定にこの設定項目を追加し、`parentSettingsBehavior` はそのままにしておきます。複数の MDM ポリシーまたは管理設定ファイルがあるコンピューターでは、[最も優先順位の高いもの](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)を使用します。

その後、設定が確実に適用されるようにユーザーに Desktop を再起動してもらい、次の動作について伝えます：

* **ユーザーが Browser ペインで開く SSH および WSL ファイル**：プレビューでスクリプトが実行されないため、スクリプトで描画されるグラフや表は空のままになります
* **スクリプトを実行中の Browser ペインのプレビュー**：再起動前に Desktop が設定を取得した場合、プレビューは閉じます。ユーザーには `This preview closed because scripts are turned off for previews.` で始まるメッセージが表示されます
* **ユーザーがファイルペインで開く SSH および WSL ファイル**：HTML ファイルはプレビューの代わりにコードとして表示されます。ユーザーには `HTML preview isn’t available here, so this file is shown as code.` と表示されます
* **ユーザーがエクスポートするファイル**：ユーザーが[ファイルをエクスポート](#preview-html-files-in-ssh-and-wsl-sessions)してブラウザで開いた場合、この設定の有無にかかわらず、そのファイルのスクリプトはブラウザで実行されます

##### スクリプトがまだ実行されるコンピューターを確認する

再起動後、そのコンピューターの SSH または WSL セッションから、[任意の HTML ファイルを Browser ペインで開きます](#preview-html-files-in-ssh-and-wsl-sessions)。プレビューの上の通知にスクリプトについて何も書かれていない場合、そのコンピューターではまだスクリプトが実行されています。[Desktop のバージョン](#check-your-version)、キーを配置した場所、およびその値が JSON のブール値 `true` であることを確認してください。

次に、[**Files** を選択](#arrange-your-workspace)し、ファイルツリーから同じファイルを開きます。スクリプトがオフの場合、数秒後もペインにはそのファイルの **Preview**（目のアイコン）が表示されません。ペインにページが表示される場合、または **Preview** が引き続き表示される場合は、そのコンピューターではまだスクリプトが実行されています。同じ確認を行ってください。ファイルペインの場合、[Desktop のバージョン](#check-your-version)は v7.37095.0 以降である必要があります。

### 外部サイトを閲覧する

Browser ペインはタブ付きブラウザなので、ドキュメント、issue トラッカー、または実行中のアプリの横に他のサイトを開くことができます。Browser を開くには、macOS で**Cmd+Shift+B**、Windows で**Ctrl+Shift+B**を押すか、[**Browser** を選択](#arrange-your-workspace)します。Google OAuth などのポップアップサインインフローを含め、ペイン内でサイトにサインインできます。

チャットで外部リンクを初めてクリックすると、リンクを Browser ペインで開くかデフォルトのブラウザで開くかを尋ねるダイアログが表示されます。後で選択を変更するには、Browser ペインの **⋯** メニューにある **Open links in built-in browser** を使用します。見当たらない場合は、そのメニューで **More settings** を開きます。macOS で **Cmd** キーを押しながらクリックするか、Windows で **Ctrl** キーを押しながらクリックすると、デフォルトのブラウザでリンクが直接開きます。

Claude は[アプリを検証](#preview-your-app)するために使用するのと同じツールを使用して外部ページを読み取り、対話できます。2 つの追加の安全チェックがあります：

* セッションで [auto モードが利用可能](#auto-mode-availability)な場合、その安全分類器が、タイピングなど外部ページでの Claude の書き込みアクションを確認します。この確認はすべての権限モードで適用されますが、Claude Code v2.1.345 以降では [Bypass permissions モードでスキップできます](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)。警告されたアクションはブロックされるか、[ブロックが繰り返された](https://code.claude.com/docs/ja/permission-modes.md#when-auto-mode-falls-back)後にユーザーの承認が必要になります。
* Claude が新しいサイトを使用する前に、権限カードでそのサイトの承認を求められることがあります。

#### サイトで Claude のアクションを承認する

Auto および Bypass permissions モード以外では、まだ承認していない外部サイトを Claude が使用する前に、権限カードが表示されます。**Deny** オプションまたは許可オプションのいずれかを選択します。カードには、次のうち最大 2 つが表示されます：

* **Allow once**：Claude が表示中のページ、または Browser ペインのタブで開こうとしているページを、そのタブが再読み込みされるか別のページを読み込むまで承認します
* **Allow for this session**：このセッションでそのサイトを最大 24 時間承認します。アプリを終了するかセッションをアーカイブした場合は、それより早く終了します
* **Always allow**：そのサイトの承認をデバイスに保存します。Settings で取り消すことができます

各サイトには個別の承認が必要です。ローカル dev サーバーとプロジェクトファイルには承認は不要です。

金融サイト、高リスクのサイト、および社内サイトでは、Auto および Bypass permissions モードであっても Claude がユーザーの承認を求める場合があり、アクションごとに求めることもあります。

承認されたサイトでも、Claude はユーザーの入力なしに商品を購入したり、アカウントを作成したり、CAPTCHA をバイパスしたりしません。Browser ペインでの閲覧は、[Claude in Chrome 拡張機能](https://code.claude.com/docs/ja/chrome.md)と同じ安全モデルを使用します。Claude が機密サイトとリスクのあるアクションをどのように処理するかについては、[Claude in Chrome を安全に使用する](https://support.claude.com/en/articles/12902428-using-claude-in-chrome-safely)を参照してください。

#### Browser と Chrome 拡張機能を選択する

Browser ペインは、個人用ブラウザとは別のブラウザプロファイルを使用します。アプリの構築とテスト、および ID が不要なサイトに使用します。Claude がログイン済みセッションでユーザー本人として機能するようにしたい場合は、代わりにブラウザのログイン状態を共有する[Claude in Chrome 拡張機能](https://code.claude.com/docs/ja/chrome.md)を使用します。

#### 組織の外部閲覧を制限する

Browser は、Claude in Chrome 拡張機能と同じ[サイト許可リストとブロックリストコントロール](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls)に従います。組織が既に拡張機能用にこれらのリストを設定している場合、Browser は自動的にそれらを尊重します。管理者は、[`browserExternalPageTools`管理設定](#managed-settings)で外部ページの Claude のツールをオフにすることもできます。ツールが無効になっている場合、ユーザーは外部サイトに移動できます。Claude のツールはそれらを読み取ったり、アクションを実行したりできません。

外部閲覧を完全に無効にするには、[`disableBrowserExternalNavigation`管理設定](#managed-settings)を`true`に設定します。これは Browser 内のすべての外部ナビゲーションをブロックします。組織の許可リストのサイトを含みます。localhost dev サーバーとファイルプレビューは機能し続けますが、[SSH および WSL セッションでの HTML プレビュー](#turn-off-scripts-in-ssh-and-wsl-previews-for-your-organization)ではスクリプトが実行されません。`browserExternalPageTools`を使用して、ユーザーが Claude のツールなしで外部サイトの閲覧を続けられるようにし、`disableBrowserExternalNavigation`を使用して、ユーザーと Claude の両方に対して外部サイトをブロックします。

#### 外部閲覧の設定は Cowork とチャットにも適用される

`browserExternalPageTools` または `disableBrowserExternalNavigation` を設定すると、Desktop アプリの [Cowork](https://claude.com/docs/cowork/overview) とチャットの組み込みブラウザも制限されます。これは、Code タブの Browser ペインと同じブラウザであるためです。

各設定は、Code タブよりも Cowork とチャットでより多くのものを制限します：

* **`browserExternalPageTools` を `"disabled"` に設定した場合**：Claude のツールは、localhost ページを含め、組み込みブラウザ内のページを開いたり、読み取ったり、操作したりできません。ユーザーは引き続き自分で組み込みブラウザを使って閲覧できます。
* **`disableBrowserExternalNavigation` を `true` に設定した場合**：localhost ページを含め、組み込みブラウザはユーザーと Claude の両方に対してオフになります

どちらのキーを設定しても、[Claude in Chrome 拡張機能](https://code.claude.com/docs/ja/chrome.md)はオンのままです。拡張機能を制限するには、[Claude in Chrome 管理コントロール](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls)を使用します。

### 差分ビューで変更を確認する

Claude がコードに変更を加えた後、差分ビューを使用して、プルリクエストを作成する前にファイルごとに変更を確認できます。差分ビューを開くには、[セッション詳細パネル](#see-session-details)の **Changes** カードにある `+12 -1` などの行数をクリックするか、[**Changes** を選択](#arrange-your-workspace)します。クラウドセッションのベースブランチに対する差分には、[まだプッシュされていない変更が含まれない場合があります](https://code.claude.com/docs/ja/claude-code-on-the-web.md#troubleshoot-a-missing-file-in-the-diff-view)。

特定の行にコメントするには、行にカーソルを合わせ、行番号の横に表示される **+** をクリックしてコメントボックスを開きます。フィードバックを入力して**Enter**キーを押してコメントを追加します。複数の行にコメントを追加した後、すべてのコメントを一度に送信します：

* **macOS**：**Cmd+Enter**を押す
* **Windows**：**Ctrl+Enter**を押す

Claude はコメントを読み取り、要求された変更を加えます。これは確認できる新しい差分として表示されます。

### コードを確認する

コミット前に Claude に変更をレビューさせるには、[プロンプトボックス](#use-the-prompt-box)に `/code-review` と入力します。レビューが完了すると、結果が会話に表示されます。

ローカル、[SSH](#ssh-sessions)、および [WSL](https://code.claude.com/docs/ja/desktop-wsl.md) セッションでは、結果はファイルごとにグループ化された **Code review** カードとして表示されます。カードを使用して結果に対応します：

* **Walk through in changes** をクリックすると、差分ビューが開き、結果を 1 つずつ確認できます。現在の差分内の結果は該当する行に表示され、そこで **Fix this one** をクリックするか、結果を却下できます。
* **Apply fixes** をクリックすると、まだ未対応の結果を修正するよう Claude に依頼します。

どのセッションでも、プロンプトボックスで Claude にレビュー結果の修正を依頼することもできます。`/code-review` が確認する内容と受け付ける引数については、[`/code-review` でローカルにレビューする](https://code.claude.com/docs/ja/code-review-local)を参照してください。

### プルリクエストステータスを監視する

Claude に失敗したチェックを修正させる、または GitHub にプルリクエストをマージさせるには、**Auto-fix** または **Merge when ready** をオンにします。プルリクエストを開くと、そのプルリクエストが CI チェックのステータスとともに[セッション詳細パネル](#see-session-details)の **Changes** カードに表示されます。タイトルの横にある **⋯** メニューを開きます：

* **Auto-fix**：ローカル、SSH、または WSL セッションでは、ユーザー以外の人が残した新しいレビューコメントにも Claude が対応します。コメントの作成者は、リポジトリへのプッシュアクセス権を持っているか、GitHub App である必要があります。
* **Merge when ready**：PR に対して GitHub の auto-merge をオンにします。ローカル、SSH、または WSL セッションでは、リポジトリがスカッシュマージを許可していない場合、またはベースブランチがマージキューを使用している場合を除き、Desktop はスカッシュマージを要求します。
  * **SSH および WSL セッションの場合**：自分のアカウントが作成者として記載されている github.com 上のプルリクエストでは、**Merge when ready** をオンにできます。その他のプルリクエストでは、GitHub で auto-merge をオンにします。
  * **リポジトリが auto-merge を許可していない場合**：**Merge when ready** はオンにならないため、先に [GitHub リポジトリ設定](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository)で auto-merge を有効にします
* **[以前のレイアウト](#check-which-layout-you-have)**：セッションにプルリクエストができたら、ステータスバーの **CI** をクリックします。

PR がマージまたはクローズされた後にセッションを自動的にアーカイブするには、**Settings > Code** または **Settings > Claude Code** で[自動アーカイブ](#archive-a-session)をオンにします。

> [!NOTE]
>
> PR 監視には、[GitHub CLI（`gh`）](https://cli.github.com/)がマシンにインストールされ、認証されている必要があります。
>
> [SSH セッション](#ssh-sessions)では、Claude はリモートマシン上でブランチをプッシュし、`gh pr create` を実行するため、**Create PR** をクリックする前にリモートマシンで `git` と `gh` をセットアップしてください。その後、リモートマシンで `git push` が機能すること、および `gh auth status` がログイン済みであると報告することを確認してください。

## ワークスペースを配置する

Code タブはペインを任意のレイアウトで配置できるように構築されています：チャット、diff、ブラウザ、ターミナル、ファイル、プラン、タスク、およびサブエージェント。macOS では [iOS Simulator](https://code.claude.com/docs/ja/desktop-ios-simulator.md) も含まれます。ペインのタブまたは上部のハンドルをドラッグして位置を変更するか、ペインエッジをドラッグしてサイズを変更します。macOS では**Cmd+\\**を、Windows では**Ctrl+\\**を押してフォーカスされたペインを閉じます。

別のペインを開くには、セッション上部のアイコンにホバーして、**Terminal**や**Show side panel**など、各ボタンの名前を確認します。次に、表示されているボタンに応じて以下の手順に従います：

* **Show side panel**または**Hide side panel**：パネルが非表示の場合は表示し、パネルの一覧または**+**メニューからペインを選択します。
* **Terminal**、diff ビューの**Changes**、**Browser**、**Files**：ペインのボタンをクリックします。ボタンが表示されない場合は、セッションタイトルの後にある**⋯**メニューの**View options**または**More > View options**からペインを選択します。

**Background tasks**または**Plan**を開くには、それらに表示する内容がセッションに生じた後、サイドパネル、または**View options**もしくは**More > View options**から選択します。

複数の画面で作業するには、diff やターミナルなどのペインをポップアウトして独立したウィンドウにし、完了したらドックバックします。Claude はメインウィンドウで作業を続けます。

> [!NOTE]
>
> このセクションのペインレイアウト、ターミナル、ファイルエディタ、およびビューモードには Claude Desktop v1.2581.0 以降が必要です。macOS では\*\*Claude > Check for Updates…**を、Windows では**Help > Check for Updates…\*\*を開いて更新してください。Microsoft Store からインストールした場合は、Store で更新してください。

### セッションの詳細を確認する

セッション詳細パネルは、チャットの横に表示されるカードのセットで、セッションの実行場所、変更内容、および実行中の内容を表示します。このパネルはセッションを開始した後、チャットの幅が十分にある場合に表示されます。

#### 指示とメモリを表示または編集する

ローカルセッションで、パネルの**Environment**カードに**Instructions**と**Memory**が表示されている場合は、フォルダの [`CLAUDE.md`](https://code.claude.com/docs/ja/memory#claude-md-files) と、コンピューターに保存されている[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)を表示および編集できます：

* **要件**：Pro、Max、Ultra、Team、または Enterprise プランと、Claude Desktop [v18.19841.0 以降](#check-your-version)
* **開き方**：**Instructions**または**Memory**をクリックするか、保存済みのローカル環境の場合は[**Edit environment**](#use-edit-or-remove-a-saved-environment)を開きます
* **下書きから始める**：**Instructions**が空の場合は、**Draft for me**をクリックすると、Claude がフォルダ内のファイルから指示を提案します

SSH または WSL セッションで、**Environment**カードに**Instructions**と**Memory**が表示されている場合は、両方を表示できます。いずれかが表示専用の場合は、Claude に変更を依頼してください。

#### セッション詳細パネルを表示または非表示にする

パネルを表示または非表示にするには、セッションのタイトルバーで、またはバーの**⋯**メニューの**View options**で、**Hide session rail**または**Show session rail**をクリックします。タイトルバーに代わりに**Activity panel**ボタンが表示されている場合は、それをクリックします。それでもパネルが表示されない場合は、[使用している Code タブのレイアウトを確認してください](#check-which-layout-you-have)。

mod の[バックドロップ](https://code.claude.com/docs/ja/plugins/mods/interface.md#put-a-backdrop-behind-the-conversation)が表示されたときにパネルが消えた場合は、**Show session rail**または**Activity panel**をクリックして元に戻します。

### ペインを最小化する

Terminal、Browser、[iOS Simulator](https://code.claude.com/docs/ja/desktop-ios-simulator.md)、または[サイドチャット](#ask-a-side-question-without-derailing-the-session)を小さいサイズで表示したままにするには、ペインのヘッダーにある**Minimize**をクリックします。このボタンを使用するには Claude Desktop v4.0.0 以降が必要です。[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用する場合は v5.11492.0 以降が必要なため、[バージョンを確認してください](#check-your-version)。クラウドセッションでは、Browser ペインにこのボタンはありません。

最小化されたペインは、[セッション詳細パネル](#see-session-details)内に配置されるか、チャットの隅にフローティング表示されます：

* **パネル内**：最小化されたペインはパネルのカードの下に配置され、移動やサイズ変更はできません。代わりにチャットの上にフローティング表示するには、[パネルを非表示にします](#hide-or-show-the-session-details-panel)。
* **チャットの隅**：最小化されたペインにホバーするとヘッダーが表示されます。ヘッダーをドラッグすると別の隅に移動できます。サイズを変更するには、最小化されたペインのうちチャットの中央に最も近い角をドラッグします。

元のペインに戻すには、最小化されたペインのヘッダーにある**Expand**をクリックします。最小化されたペインを閉じる場合は、**Expand**の横にある閉じるボタンをクリックします。

### ターミナルでコマンドを実行する

統合ターミナルを使用すると、別のアプリに切り替えることなく、セッションと並行してコマンドを実行できます。ターミナルを開くには、[**Terminal**を選択する](#arrange-your-workspace)か、macOS または Windows で**Ctrl+\`**を押します。ターミナルはセッションの作業ディレクトリで開くため、`npm test`や`git status`などのコマンドは Claude が編集しているのと同じファイルを見ます。

2 番目のターミナルタブを開くには、ターミナルの上にある**+**をクリックし、メニューが開いた場合は**Terminal**を選択します。

ターミナルはローカルおよび [SSH](#ssh-sessions) セッションで利用できますが、次の場合には利用できないことがあります：

* **一部の WSL セッション**：[ターミナルまたはコネクタが利用できない場合](https://code.claude.com/docs/ja/desktop-wsl.md#check-for-the-terminal-and-connectors)を参照してください
* **Windows リモートマシン上の一部の SSH セッション**：Claude にコマンドの実行を依頼するか、自分のターミナルで `ssh` を使用してください

### ファイルを開いて編集する

Claude が言及したファイルを開くには、チャット内のそのパスをクリックします。

ファイルを自分で編集するには、[ファイルペイン](#arrange-your-workspace)を使用します：

* **ローカルセッション**：セッションの作業ディレクトリ内のファイルを編集できます。ただし、`.mcp.json`や`.claude/settings.json`など、一部の表示専用ファイルは除きます。これらを変更するには、[別のアプリで開いてください](#open-files-in-other-apps)。
* **Linux マシン上の SSH セッション、および WSL セッション**：ほとんどのテキストファイルも編集できます。Claude Desktop v19.28495.1 以降が必要です。
* **ファイルペインが表示専用の場合**：Claude にファイルの編集を依頼してください。表示専用になるケースには、クラウドセッション、macOS または Windows マシン上の SSH セッション、[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用する SSH または WSL セッションが含まれます。

#### ファイルペインで編集内容を保存する

デフォルトでは、ファイルペインでの編集は自動的に保存されるため、ペインに**Save**ボタンは表示されません。編集内容を自分で保存するには、ペインの**⋯**メニューで**Auto save**のチェックを外します。**Auto save**がオフの場合は、ファイルを変更した後に**Save**をクリックして編集内容を書き込むか、**Cancel**をクリックして元に戻します。

ファイルがディスク上で変更されたことをペインが警告した場合は、その警告の中で、ディスク上のバージョンを編集内容で上書き保存するか、編集内容を破棄するかを選択します。

### ファイルを他のアプリで開く

チャット、diff ビューア、またはファイルペイン内のファイルパスを右クリックしてコンテキストメニューを開きます：

* **Attach as context**：ファイルを次のプロンプトに追加
* **Open in**：VS Code、Cursor、Zed などのインストール済みエディタでファイルを開く
* **Show in Finder**（macOS）、**Show in Explorer**（Windows）：含まれるフォルダを開く
* **Copy**：ファイルの**Absolute path**、**Relative path**、または**Filename**をコピーするサブメニュー

### ビューモードを切り替える

ビューモードは、チャットトランスクリプトに表示される詳細の量を制御します。ビューモードを切り替えるには、セッションタイトルの後にある**⋯**メニューを開き、**Transcript view**を選択してモードを選びます。メニューに代わりに**View options**が表示されている場合は、それを選択し、**Transcript view**の下でモードを選びます。

モードをサイクルするには、macOS または Windows で**Ctrl+O**を押します。Thinking モードは、表示しているセッションで Claude が思考を生成した後にのみメニューに表示されます。

| モード | 表示内容 |
| - | - |
| **Normal** | ツール呼び出しは要約に折りたたまれ、完全なテキスト応答 |
| **Thinking** | ツール呼び出しは要約に折りたたまれ、Claude の思考を含む |
| **Verbose** | すべてのツール呼び出し、ファイル読み取り、Claude が実行した中間ステップ、および Claude の思考 |

ツール呼び出しがまだ折りたたまれた状態で Claude の推論を追跡するには Thinking を使用します。Claude が特定のアクションを実行した理由をデバッグするときは Verbose を使用します。Claude Desktop v1.46388.1 より前のバージョンは Summary モードもリストしており、Summary に設定されたセッションは更新後に Normal で開きます。

### キーボードショートカット

macOS で**Cmd+/**を、Windows で**Ctrl+/**を押して、Code タブで利用可能なすべてのショートカットを表示します。このセクションの表は macOS のキーを示しています。Windows および Linux では、以下のキーを置き換えてください：

* **Cmd+Option**：**Alt**を押す
* **Cmd+Ctrl**：**Ctrl+Alt**を押す
* **Cmd**：**Ctrl**を押す

`Ctrl`で始まるショートカットは、すべてのプラットフォームで同じです。

| ショートカット | アクション |
| - | - |
| `Cmd` `/` | キーボードショートカットを表示 |
| `Cmd` `N` | 新しいセッション |
| `Cmd` `Option` `1`–`9` | [現在のレイアウト](#check-which-layout-you-have)の新しいセッション画面で、環境を選択 |
| `Cmd` `Option` `0` | 現在のレイアウトの新しいセッション画面で、[**New environment** ダイアログ](#create-a-saved-environment)を開く |
| `Cmd` `W` | セッションを閉じる |
| `Ctrl` `Tab` / `Ctrl` `Shift` `Tab` | セッションを切り替え |
| `Cmd` `Shift` `]` / `Cmd` `Shift` `[` | 次または前のセッション |
| `Esc` | Claude の応答を停止 |
| `Tab` / `Right arrow` | 空のプロンプトボックスで[提案されたプロンプトを受け入れる](#accept-a-suggested-prompt) |
| `Cmd` `Shift` `D` | diff ペインを切り替え |
| `Cmd` `Shift` `B` | ブラウザペインを切り替え |
| `Cmd` `Shift` `S` | ブラウザで要素を選択 |
| `Ctrl` `` ` `` | ターミナルペインを切り替え |
| `Cmd` `\` | フォーカスされたペインを閉じる |
| `Cmd` `Ctrl` `W` | フォーカスされたセッションを[分割ビュー](#work-in-parallel-with-sessions)から外す |
| `Cmd` `;` | サイドチャットを開く |
| `Ctrl` `O` | ビューモードをサイクル |
| `Cmd` `Shift` `M` | 権限モードメニューを開く |
| `Cmd` `Shift` `I` | モデルメニューを開く |
| `Cmd` `Shift` `E` | 努力メニューを開く |
| `1`–`9` | 開いているメニューの項目を選択 |

これらのショートカットは Code タブに適用されます。Desktop では、ターミナルの[インタラクティブモード](https://code.claude.com/docs/ja/interactive-mode.md#keyboard-shortcuts)とは異なり、`Shift+Tab`で権限モードをサイクルすることはできません。

### 使用状況を確認する

このセッションのコンテキストウィンドウがどの程度埋まっているかは、どちらの Code タブのレイアウトでも確認できます：

* **現在のレイアウト**：プロンプトボックスの下にあるコンテキストメーターをクリックすると、ウィンドウを使用している内容をカテゴリ別に確認できます。[セッション詳細パネル](#see-session-details)に**Context**カードがある場合は、代わりにそのカードを開きます。
* **[以前のレイアウト](#check-which-layout-you-have)**：モデルピッカーの横の使用状況リングをクリックします。そのポップオーバーにコンテキストウィンドウの使用状況が表示されます。

どちらのレイアウトでも、プロンプトボックスに`/context`と入力すると、このセッションのコンテキストウィンドウのカテゴリ別の内訳がチャットに出力されます。

使用状況リングをクリックするとプランの使用状況が表示されます。プランの使用状況はすべての Claude Code サーフェス全体で共有されます。このリングは、プロンプトボックスの下、またはサイドバー下部の自分の名前の横にあります。

## Claude にコンピューターを使わせる

コンピューター操作（computer use）を使うと、Claude がユーザーと同じようにアプリを開き、画面を操作し、マシン上で直接作業できます。CLI のないデスクトップツールの操作を Claude に依頼したり、GUI でしか行えない作業を自動化したりできます。iOS アプリの実行とテストについては、Desktop は画面を操作する代わりに専用の [iOS Simulator ペイン](https://code.claude.com/docs/ja/desktop-ios-simulator.md)を開きます。このペインはコンピューター操作を有効にしなくても動作します。

> [!NOTE]
>
> Code タブのコンピューター操作は macOS と Windows で利用でき、Pro、Max、Ultra プランで使用できます。Team プランおよび Enterprise プランでは、コンピューター操作はパブリックベータとして提供されています。Claude Desktop アプリが起動している必要があります。macOS では、コンピューター操作には macOS 14 以降が必要です。
>
> Team および Enterprise では、Claude Desktop [v18.33141.0 以降](#check-your-version)が必要です。また、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities) でコンピューター操作をオンにする必要があります。[一部の組織ではコンピューター操作をオンにできません](https://support.claude.com/en/articles/18483812-set-up-computer-use-for-team-and-enterprise-plans#h_4a9b58b109)。

Claude に画面の操作を依頼する前に、コンピューター操作が[設定でオンになっている](#enable-computer-use)ことを確認してください。macOS では、アクセシビリティと画面収録の権限も付与する必要があります。

macOS 15 以降、および Pro、Max、Ultra プランの Windows では、コンピューター操作をバックグラウンドで実行することもできます。ユーザーが作業を続けている間に、Claude は承認済みのアプリで作業します。

> [!WARNING]
>
> [サンドボックス化された Bash ツール](https://code.claude.com/docs/ja/sandboxing.md)とは異なり、コンピューター操作はユーザーが承認したものすべてにアクセスできる実際のデスクトップ上で実行されます。Claude は各アクションをチェックし、画面上のコンテンツに起因するプロンプトインジェクションの可能性を警告しますが、信頼境界は異なります。ベストプラクティスについては、[コンピューター操作の安全ガイド](https://support.claude.com/en/articles/14128542)を参照してください。

### コンピューター操作が使われる場面

Claude がアプリやサービスとやり取りする方法はいくつかあり、コンピューター操作はその中で最も対象範囲が広く、最も低速な方法です。Claude は最も精密なツールから順に試します。

* サービス用の[コネクタ](#connect-external-tools)がある場合、Claude はコネクタを使います。
* タスクがシェルコマンドの場合、Claude は Bash を使います。
* タスクがブラウザでの作業で、[Browser ペイン](#browse-external-sites)または [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) が利用可能な場合、Claude はそのいずれかのブラウザを使います。
* タスクが iOS アプリの実行やテストの場合、Claude は画面操作を使わない [iOS Simulator ペイン](https://code.claude.com/docs/ja/desktop-ios-simulator.md)を使います。
* いずれにも該当しない場合、Claude はコンピューター操作を使います。

[アプリごとのアクセスレベル](#app-permissions)もこれを補強します。ブラウザは表示のみ、ターミナルと IDE はクリックのみに制限されており、コンピューター操作が有効な場合でも Claude が専用ツールを使うよう誘導します。画面操作は、ネイティブアプリ、ハードウェアのコントロールパネル、API のない独自ツールなど、他の手段では到達できないもののために取っておかれます。

### コンピューター操作を有効にする

**1. デスクトップアプリを更新する**

Claude Desktop が最新バージョンであることを確認してください。macOS と Windows では [claude.com/download](https://claude.com/download) からダウンロードまたは更新します。Linux ではパッケージマネージャーを使って更新します（[手順](https://code.claude.com/docs/ja/desktop-linux.md)）。その後、アプリを再起動します。

Team または Enterprise で、[使用中のバージョン](#check-your-version)がまだ v18.33141.0 未満の場合は、後でもう一度アップデートを確認してください。[デバイスポリシー](#device-management-policies)によって自動更新がオフになっている場合は、管理者に v18.33141.0 以降を依頼してください。

**2. コンピューター操作をオンにする**

デスクトップアプリで **Settings > Capabilities** を開きます。**Computer use** の下にある **Enable computer use** トグルがオフになっている場合は、オンにします。

* **Windows**: セットアップは完了です
* **macOS**: 次のステップに進みます

**3. macOS の権限を付与する**

macOS では、トグルが有効になる前に 2 つのシステム権限を付与します。

* **アクセシビリティ**: Claude がクリック、入力、スクロールできるようにします
* **画面収録**: Claude が画面の内容を見られるようにします

まだ付与していない各権限の横にある **Open System Settings** ボタンをクリックし、その権限を許可します。

**Enable computer use** トグルが表示されない、またはグレーアウトしている場合は、[プランとプラットフォームの要件](#let-claude-use-your-computer)を満たしていることを確認してから、アプリを更新して再起動してください。Enterprise でカスタムロールが割り当てられている場合は、そのロールにコンピューター操作へのアクセスを付与するよう Owner に依頼してください。

### アプリの権限

Claude が初めてアプリを使う必要があるとき、セッション内にプロンプトが表示されます。**Allow for this session** または **Deny** をクリックします。

プロンプトには、そのアプリに対して Claude が得る操作のレベルも表示されます。これらのレベルはアプリのカテゴリによって固定されており、変更できません。

| レベル | Claude ができること | 対象 |
| :- | :- | :- |
| 表示のみ | スクリーンショットでアプリを見る | ブラウザ、取引プラットフォーム |
| クリックのみ | クリックとスクロールはできるが、入力やキーボードショートカットは使えない | ターミナル、IDE |
| フルアクセス | クリック、入力、ドラッグ、キーボードショートカットの使用 | その他のほとんどのアプリ |

ターミナル、Finder や File Explorer、System Settings や Settings など、影響範囲の広いアプリでは、承認すると何が許可されるかがわかるよう、プロンプトに追加の警告が表示されます。

設定の **Computer use** セクションでは、[コンピューター使用をオンにする](#enable-computer-use)ことができ、次のオプションが含まれています:

* **Denied apps**: ここに追加したアプリは、プロンプトを表示せずに拒否されます。Claude が許可されたアプリでのアクションを通じて、拒否されたアプリに間接的に影響を与える可能性はありますが、拒否されたアプリを直接操作することはできません。
* **Unhide apps when Claude finishes**: コンピューター操作がバックグラウンドで実行されていない場合、Claude は作業中に他のウィンドウを非表示にし、承認されたアプリのみを操作します。Claude の作業が終わると、この設定をオフにしない限り、非表示にしたウィンドウは元に戻ります。

## セッションを管理する

各セッションは独立した会話であり、独自のコンテキストを持ちます。複数のセッションを並列で実行するか、[サイドチャット](#ask-a-side-question-without-derailing-the-session)を分岐させるか、Claude に他のセッションをチェックしてメッセージを送信させるか、作業をクラウドに送信することができます。

### セッションで並列に作業する

サイドバーの **+ New** または **New session** をクリックするか、macOS で **Cmd+N** を、Windows で **Ctrl+N** を押して、複数のタスクを並列で作業します。**Ctrl+Tab** と **Ctrl+Shift+Tab** を押してセッションを切り替えます。

2 つ目のセッションを、現在のセッションの横または独自のウィンドウで開くこともできます：

* **横に並べて表示**：macOS で **Option** を、Windows で **Alt** を押しながらサイドバーのセッションをクリックするか、セッションを右クリックして **Open in**、**Split view** の順に選択します
* **独自のウィンドウで表示**：macOS で **Cmd** を、Windows で **Ctrl** を押しながらセッションをクリックするか、セッションを右クリックして **Open in**、**New window** の順に選択します

分割表示では、最後に開いたペインまたは最後にクリックしたペインにフォーカスがあり、もう一方のペインは暗く表示されます。ペインに表示するセッションを変更するには、そのペイン内をクリックしてフォーカスを移してから、サイドバーのセッションをクリックします。フォーカスされたセッションを分割表示から外すには、macOS で **Cmd+Ctrl+W** を、Windows で **Ctrl+Alt+W** を押します。

#### Claude に別のセッションを開くよう依頼する

ローカルセッションから、別のローカルセッションまたは SSH セッションを分割表示で表示するよう Claude に依頼します。たとえば、「auth-fix を分割表示で開いて」と入力します。Claude Desktop v8.23656.0 以降が必要です。

まず承認カードが表示されます。ただし、このセッションから開始されたセッションの場合、またはこのセッションが特定の[権限モード](#choose-a-permission-mode)にある場合は除きます：

* **このセッションから開始されたセッション**（[提案されたタスク](#start-a-task-that-claude-suggests)など）：このセッションが Plan の場合を除き、通常カードは表示されません。
* **その他のセッション**：このセッションが Auto または Bypass permissions の場合、Claude は通常カードなしでセッションを開きます。一部のケースでは引き続きカードが表示されます（たとえば、Auto で、もう一方のセッションが Bypass permissions の場合など）。

自分でセッションを開いたときに再開される作業は、Claude がセッションを開いたときにも、そのセッションの権限モードで再開されます。その一例は、Desktop の終了によって中断されたターンです。

ローカルセッションの Claude が画面上にセッションを開かないようにするには、この[拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)を `~/.claude/settings.json` または組織の[管理設定](#managed-settings)に追加します：

```json theme={null}
{
  "permissions": {
    "deny": ["mcp__ccd_window__open_session_in"]
  }
}
```

組織で [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedpermissionrulesonly) が設定されている場合は、管理者にこのルールを管理設定に追加するよう依頼してください。

#### セッションを独自の worktree で実行する

Git リポジトリであるプロジェクトでは、セッションを開始する前に **Worktree** をオンにすると、プロジェクトの分離されたコピーである独自の [Git worktree](https://code.claude.com/docs/ja/worktrees.md) でセッションを実行できます。デフォルトでは **Worktree** はオフで、Claude はプロジェクトフォルダ自体で作業します。

[現在のレイアウト](#check-which-layout-you-have)では、[プロンプトボックスの下の行](#start-a-session)で **Worktree** を探します。次の場合は、別の場所で設定します：

* **[プロンプトボックスがウィンドウの中央にある](#start-a-session-from-a-centered-prompt-box)場合**：**Runs on** メニューを開き、下部にある **Worktree** をオンにします。保存済みのローカル環境または SSH 環境によってメニューが非表示になっている場合は、**Worktree** を[その環境のデフォルト](#use-edit-or-remove-a-saved-environment)として設定します。
  * **複数のフォルダがある場合**：**Runs on** メニューで **Branch** を選択し、分離するフォルダを選択して、そのブランチリストの下部にある **Worktree** をオンにします
* **[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用していて、プロンプトボックスが中央にない場合**：行にプロジェクトフォルダのコントロールが表示されていて **Worktree** がない場合は、プロジェクトフォルダのコントロールをクリックして **Worktree** をオンにします
* **[保存済みのローカル環境または SSH 環境](#create-a-saved-environment)のデフォルトとして設定する場合**：環境を作成または編集するときに **Worktree** を設定します
* **[以前のレイアウト](#check-which-layout-you-have)**：プロンプトボックスの上にあるブランチ名の横の **worktree** チェックボックスを選択します

worktree はデフォルトで `<project-root>/.claude/worktrees/` に保存されます。代わりにカスタムディレクトリに保存するには、セッションの種類に応じた設定を変更します：

* **ローカルセッション**：**Settings > Code** または **Settings > Claude Code** で **Worktree location** を設定します
* **SSH セッション**：[SSH 接続](https://code.claude.com/docs/ja/desktop-ssh.md#set-the-worktree-folder-on-an-existing-connection)で **Worktree folder** を設定します

**Settings > Code** または **Settings > Claude Code** で **Branch prefix** を設定することもできます。Desktop はすべての worktree ブランチ名の前にこれを付加するため、Claude が作成したブランチを整理するのに便利です。

gitignored ファイル（`.env`など）を新しい worktrees に含めるには、プロジェクトルートに[`.worktreeinclude`ファイル](https://code.claude.com/docs/ja/worktrees#copy-gitignored-files-into-worktrees)を作成します。worktree セッションがプロジェクト設定、フック、スキルをどこから読み取るかについては、[worktree がメインのチェックアウトと共有するもの](https://code.claude.com/docs/ja/worktrees.md#what-worktrees-share-with-the-main-checkout)を参照してください。

> [!NOTE]
>
> セッション分離には[Git](https://git-scm.com/downloads)が必要です。ほとんどの Mac には Git がデフォルトで含まれています。Terminal で`git --version`を実行して確認してください。バージョン番号が表示されれば、Git がインストールされています。Git エラーが発生した場合は、[Cowork](https://claude.com/product/cowork) で Claude に助けを求めてセットアップのトラブルシューティングを行ってください。

#### worktree セッションで MCP サーバーが起動する場所

**Worktree** をオンにすると、`.mcp.json`、`~/.claude.json`、およびプラグインからの stdio [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)はメインのチェックアウトで起動します。これらのセッションの一部では、代わりに worktree で起動します（リポジトリのサブフォルダで開いた SSH セッションなど）。各サーバーの `CLAUDE_PROJECT_DIR` 変数は、そのサーバーが起動するフォルダを指します。

サーバーを worktree で実行するには、[`claude --worktree`](https://code.claude.com/docs/ja/worktrees#start-claude-in-a-worktree) を使用してターミナルからセッションを開始します。

### セッションでフォルダを追加または削除する

フォルダはセッションの開始前または実行中に追加できます：

* **ローカルセッションまたは SSH セッションの開始前**：[保存済み環境を作成](#create-a-saved-environment)または編集するときに **Folders** の下にフォルダを追加し、[その保存済み環境からセッションを開始](#use-edit-or-remove-a-saved-environment)します。
* **ローカルまたは [SSH](#ssh-sessions) セッションの実行中**：プロンプトボックスの横の **+** をクリックし、**Add folder** を選択します。Claude は [worktree](#run-a-session-in-its-own-worktree) を使わず、そのフォルダ自体で作業します。

Claude Desktop [v18.57950.1 以降](#check-your-version)で、追加したフォルダをセッションから削除するには、[セッション詳細パネル](#see-session-details)の **Environment** カードでそのフォルダ名を右クリックし、**Remove folder** を選択します。

フォルダを削除できない場合は、状況に応じた手順に従います：

* **フォルダが別の追加済みフォルダの内側にあるために削除に失敗する場合**：外側のフォルダを削除してから、内側のフォルダを削除します。
* **[プロジェクトフォルダ](#start-a-session)やクラウドセッションのリポジトリなど、その他の場合**：セッションの[保存済み環境](#use-edit-or-remove-a-saved-environment)の **Folders** にそのフォルダが含まれている場合は、そこで削除します。次に、そのフォルダも、それを含むフォルダも含めずに新しいセッションを開始します。

Claude は、削除したフォルダや追加していないフォルダにも引き続きアクセスできます。たとえば、セッション内の親フォルダ、[`permissions.additionalDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-additionaldirectories) 設定、または [Auto または Bypass permissions モード](#choose-a-permission-mode)を通じてアクセスします。

### セッションをアーカイブする

worktree があるセッションをアーカイブする前に、[セッションのアーカイブ時にコミットされていない変更を保持する](#keep-uncommitted-changes-when-a-session-is-archived)を参照してください。セッションをアーカイブするには、サイドバーでセッションにマウスを合わせてメニューを開き、**Archive** を選択します。セッションは[アーカイブ済みセッション](#organize-and-find-sessions)に移動します。

プルリクエストがマージまたはクローズされたときにセッションを自動的にアーカイブするには、**Settings > Code** または **Settings > Claude Code** で **Auto-archive sessions after PR merge or close** をオンにします。クラウドセッションとまだ実行中のセッションは自動的にアーカイブされません。

#### セッションのアーカイブ時にコミットされていない変更を保持する

セッションがアーカイブされると、セッションの worktree 内の作業が失われる可能性があるため、保持したいものは先に保存してください：

* **`.env` など Git が無視するファイルが必要な場合**：セッションがアーカイブされる前に、worktree の外にあるフォルダにコピーします。これらは変更として扱われないため、Desktop が worktree を削除できます
* **Desktop が変更について確認してきた場合**：**Archive anyway** を選択して変更を破棄するか、キャンセルしてコミットします
* **変更が追跡されていないファイルのみの場合**：セッション内で Claude が作成したプルリクエストがマージされる前に、保持したいファイルをコミットします。マージ後は Desktop が確認なしにそれらを削除できるためです
* **コミットされていない変更があるその他の場合**：worktree は変更とともにディスク上に残ります。ローカルセッションの場合、Desktop はセッションがアーカイブされた時点または最後にセッションを開いた時点のいずれか遅いほうから約 30 日後に、その両方を削除します。変更を保持するには、[アーカイブ済みセッション](#organize-and-find-sessions)からセッションを開き、**Unarchive** を選択します

### セッションを整理して見つける

セッションのグループ化、並べ替え、検索は、サイドバーのセッションリストにあるアイコンから行います：

* **現在のレイアウト**：セッションリストの見出しにマウスを合わせると **Group and sort** アイコンが表示されるので、それをクリックします。
  * アーカイブ済みセッションを見つけるには、**View all** を選択し、**Archived** タブを開きます。このタブが表示されない場合は、**Active** メニューを開いて **Archived** を選択します。
* **[以前のレイアウト](#check-which-layout-you-have)**：**Filter** アイコンはマウスを合わせなくても表示されます。これをクリックし、**Group by** または **Sort by** でリストを整理します。アーカイブ済みセッションを表示するには、**Status** を選択し、次に **Archived** を選択します。

セッション名を変更するには、セッションを開いてタイトルバーのセッションタイトルをクリックします。

### コンテキストを確認して解放する

コンテキスト使用状況を確認するには、[使用状況を確認する](#check-usage)を参照してください。コンテキストがいっぱいになると、Claude は自動的に会話を要約して作業を続けます。`/compact`を入力して要約をより早くトリガーし、コンテキストスペースを解放することもできます。[コンテキストウィンドウ](https://code.claude.com/docs/ja/how-claude-code-works.md#the-context-window)を参照して、圧縮がどのように機能するかについての詳細を確認してください。

### セッションの完了時に通知を受け取る

デスクトップアプリは、Code セッションがタスクを完了し、現在そのセッションを表示していない場合に OS 通知を送信します。[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#see-what-needs-you-in-overview)に属するセッションの場合、代わりにプロジェクトの通知を受け取ります。

### メインセッションを脱線させずにサイドクエスチョンを尋ねる

サイドチャットを使用すると、セッションについて Claude に質問できます。サイドチャットでの Claude の回答は、メインの会話に自動的には追加されません。コードの一部を理解したり、仮定を確認したり、アイデアを探索したりする場合にサイドチャットを使用します。

macOS で **Cmd+;** を、Windows で **Ctrl+;** を押してサイドチャットを開くか、プロンプトボックスで `/btw` を入力します。サイドチャットはその時点までのメインスレッドのすべてを読み取ることができます。完了したら、サイドチャットを閉じてメインセッションに戻ります。

サイドチャットはローカル、SSH、WSL、およびクラウドセッションで利用可能です。

### バックグラウンドタスクを監視する

タスクペインは、現在のセッション内で実行されているバックグラウンド作業を表示します：サブエージェント、バックグラウンドシェルコマンド、および[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)。セッションにバックグラウンド作業がある場合は、[**Background tasks** ペインを開きます](#arrange-your-workspace)。

任意のエントリをクリックして、サブエージェントペインで出力を確認するか、停止します。他のセッションが何をしているかを確認するには、[サイドバー](#work-in-parallel-with-sessions)を使用するか、Claude に[それらをチェックしてもらう](#work-across-sessions)ことができます。

### セッション間で作業する

Claude は他の Code タブセッションをリストアップし、各セッションが何をしてきたかを読み取り、セッション間でメッセージを送信できます。平易な言語で尋ねてください：「どのセッションが認証リファクタリングに触れましたか？」、「API セッションは何を結論づけましたか？」、または「支払いセッションにスキーマが変更されたことを伝えてください」。

また、Claude にセッションの名前変更またはアーカイブを依頼することもできます。たとえば、PR がマージされたセッションをアーカイブするよう依頼してください。

このサーフェスを通じて、Claude はデスクトップアプリが自身で実行するセッションのみを見ます：ローカル、[SSH](#ssh-sessions)、および Code タブの[WSL](https://code.claude.com/docs/ja/desktop-wsl.md)セッション。Claude はクラウドセッション、またはターミナル CLI または VS Code 拡張機能から開始したセッションを見ません。同じプロジェクトの worktrees にあっても見ません。そのため、9 つのターミナル worktrees が開いていて 2 つのデスクトップセッションがある場合、それらの 1 つで回答する Claude は他の 1 つのデスクトップセッションを報告します。Claude は質問しているセッションをリストアップしません。デフォルトでは、最近アクティブな 20 個のセッションを見て、アーカイブされたセッションをスキップします。ただし、それらを要求する場合を除きます。[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)は、Claude が[他の Claude Code セッション](https://code.claude.com/docs/ja/cross-session-messaging.md#see-which-sessions-claude-can-reach)（ターミナルセッションを含む）にメッセージを送信することを別途許可します。

Claude がこのサーフェスを通じて別のセッションにメッセージを送信する場合、Claude Code はそこにカードとして表示され、送信セッションのタイトルでラベル付けされ、戻るリンクが付いているため、メッセージがどこから来たかを常に知ることができます。受信セッションがタスクの途中にある場合、Claude Code はメッセージを保持し、Claude は現在の作業が完了したら読み取ります。受信する Claude は返信でき、Claude Code はこのサーフェスを通じて返信を配信します。Claude はアーカイブされたセッションに配信できず、メッセージが届かない場合は通知します。

Claude Code はセッション間で 3 つの安全動作を適用します：

* Claude がセッションをアーカイブする前に承認カードが表示されます。ただし、auto モードと Bypass permissions モードでは、Claude は承認カードなしでセッションをアーカイブできます。確認を求められるようにするには、Manual に切り替えてください。
* Claude Code は、受信セッションが[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md#availability)自体を持たない場合でも、このサーフェスからの各メッセージを受信セッションの[インバウンドコントロール](https://code.claude.com/docs/ja/cross-session-messaging.md#control-inbound-messages)に対してチェックします。受信セッションで[`crossSessionInbound`](https://code.claude.com/docs/ja/settings-reference#crosssessioninbound)を`refuse`に設定した場合、Claude Code はこのサーフェスからのメッセージをドロップします。Claude Code は拒否を Claude デスクトップアプリに報告します。v2.1.234 より前では、Claude Code はこのサーフェスからクロスセッションメッセージングを持たない受信セッションへのすべてのメッセージをドロップしました。
* Claude Code は各受信メッセージを引用して送信元のセッションを明示し、Claude はメッセージに基づいて行動する際も受信セッション自体の権限設定に従います。

### Claude が提案するタスクを開始する

作業中の内容の範囲外で修正する価値があるものに気付くと、Claude はその作業をチャット内で提案します。その作業を行いたい場合は、別のセッションで実行するか、このセッションで実行するかを選択します。

[現在のレイアウト](#check-which-layout-you-have)のローカルセッション、SSH セッション、クラウドセッションでは、提案から開始します：

* **別のセッションで実行する**：**Start session** ボタンをクリックします。環境、モデル、[worktree](#run-a-session-in-its-own-worktree)、または権限を変更するには、先に **Options** ボタンをクリックします。ローカルセッションまたは SSH セッションから開始した場合、新しいセッションはデフォルトでこのセッションの環境を使用し、[サイドバー](#work-in-parallel-with-sessions)ではこのセッションの下に表示されます。
* **複数を並列で実行する**：Claude が複数のタスクをまとめて提案した場合、**Start all** ボタンをクリックすると、各タスクをそれぞれ独自のセッションで実行します。
* **このセッションで対応する**：**Do it here** ボタンをクリックすると、作業をメッセージとして Claude に送信します。

以前のレイアウトでは、**Suggested task** カードのメインボタン（**Send to cloud** や **Start with worktree** など）をクリックすると、ラベルに示された場所で作業を実行します。**Do it here** を含む他の選択肢については、そのボタンの横のキャレットをクリックします。

### 長時間実行されるタスクをクラウドで実行する

大規模なリファクタリング、テストスイート、マイグレーション、またはその他の長時間実行されるタスクの場合、セッションを開始するときに[環境セレクター](#start-a-session)の **Cloud** の下にある環境を選択します。クラウドセッションはデフォルトで Anthropic が管理するインフラストラクチャで実行され、アプリを閉じたりコンピュータをシャットダウンしたりしても続行します。いつでも戻ってきて進捗を確認するか、Claude を別の方向に導くことができます。[claude.ai/code](https://claude.ai/code)または[Claude モバイルアプリ](https://code.claude.com/docs/ja/mobile.md)からクラウドセッションを監視することもできます。

クラウドセッションは複数のリポジトリもサポートしています。リポジトリは次の場所で選択します：

* **現在のレイアウト**：クラウド環境を選択した後、プロンプトボックスの下の行で選択します。
* **[以前のレイアウト](#check-which-layout-you-have)**：プロンプトボックスの上で選択します。別のリポジトリを追加するには、選択されたリポジトリの横の **+** をクリックします。

[セッションにコンピュータ上のフォルダを使用させる](https://code.claude.com/docs/ja/claude-code-on-the-web.md#use-a-folder-on-your-computer-from-a-cloud-session)方法を含め、クラウドセッションがどのように機能するかについての詳細については、[クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を参照してください。1 つの作業本体が多くのクラウドセッションを必要とする場合は、[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md)を使用します。Claude が 1 つの会話からセッションを開始して追跡します。

> [!NOTE]
>
> [SSH セッション](#ssh-sessions)のタスクも [Desktop が切断されている間も実行を続ける](https://code.claude.com/docs/ja/desktop-ssh.md#leave-a-task-running)ことができますが、Claude アカウントを使用している場合は、サインインの有効期限が切れると停止することがあります。

### 別のサーフェスで続行する

セッションを別の場所で続行するには、セッションタイトルの後ろ、またはサイドバーのセッションの行にある **⋯** メニューを開きます：

* **Continue in cloud** を選択すると、会話を要約として引き継いだ[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を開始します。確定する前に、ファイルも移動するかどうか、およびクラウドセッションの準備ができた時点でこのセッションがアーカイブされるかどうかがダイアログに表示されます。[SSH](#ssh-sessions) 経由または [WSL](https://code.claude.com/docs/ja/desktop-wsl.md) で実行されるセッションは、この方法で移動できません。
* **Open in** を選択し、続いてインストール済みのエディタまたはファイルマネージャーを選択すると、セッションのフォルダをそのアプリで開きます

### チャットを Claude Code に移動する

claude.ai のチャットを **Code** タブで続行するには、チャットを新しい[ローカルセッション](#start-a-session)に移動するか、`@` を使ってローカルセッションのプロンプトに追加します。どちらのオプションも段階的に展開されています。

* **チャットを移動する**：サイドバーのチャット一覧でチャットを右クリックし、**Move to Claude Code** を選択します。移動に成功すると、新しいセッションが開き、元のチャットはアーカイブされます。元に戻すには、[セッションメニュー](#continue-in-another-surface)で **Move back to Chat** を選択します。チャットを元に戻しても、Code セッションは残ります。
* **チャットを追加する**：ローカルセッションのプロンプトボックスに `@` と入力し、チャットを選択します。元のチャットはそのまま残ります。

Claude Code はチャットのコピーをコンピュータに保存し、以降のセッションはそのコピーを読み取ることができます。コピーには、チャットのファイルやツールの結果が含まれる場合があります。チャットを削除してもコピーは残ります。組織でチャットの[カスタムデータ保持期間](https://support.claude.com/en/articles/10440198-configure-custom-data-retention-controls-for-enterprise-plans)が設定されている場合でも、その期間はコピーには適用されません。

コピーを削除するには、セッションを削除します。[claude.ai/code](https://claude.ai/code) にも表示されている場合は、そこでも削除します。他のコピーが残る場合があります。Anthropic もセッションのコピーを保持します。その使用方法については[データの使用](https://code.claude.com/docs/ja/data-usage.md)を、削除方法については[こちら](https://code.claude.com/docs/ja/data-usage.md#data-retention)を参照してください。

### 他のデバイスに表示するセッションを制御する

ローカルセッションは、[Remote Control](https://code.claude.com/docs/ja/remote-control.md) によって接続されると、他のデバイスに表示されます。接続されたセッションは、[claude.ai/code](https://claude.ai/code) のセッションリストと、claude.ai アカウントにサインインしているデバイス上の Claude アプリに表示されます。

ローカルセッションは、そのセッションで Remote Control をオンにしたとき、または開始時に自動的に接続されるときに接続されます：

* **そのセッションでオンにする**：セッションの **Remote Control** スイッチを使用するか、プロンプトボックスに `/remote-control` と入力します。
* **開始時に接続される**：新しいセッションは [Remote Control ドロップダウン](#choose-what-remote-control-does)に基づいて自動的に接続されます。ただし、管理設定で [`remoteControlAtStartup`](https://code.claude.com/docs/ja/settings-reference#remotecontrolatstartup) が `false` の場合を除きます。選択を保存するまで、Desktop はユーザー設定または管理設定の `remoteControlAtStartup` を使用します。

セッションが接続されているかどうかを確認するには、[セッション詳細パネル](#see-session-details)の **Environment** カードにある **Remote Control** スイッチを確認します。

#### Remote Control の動作を選択する

どのセッションを接続するか、および他のデバイスからセッションを開始できるかどうかを設定するには、**Settings > Code** または **Settings > Claude Code** を開きます。

**Use Remote Control from your phone and other devices** ドロップダウンで選択肢を選びます：

| 選択肢 | 新しい Desktop セッションが接続される | Desktop が[新しいセッション](https://code.claude.com/docs/ja/remote-control.md#start-a-new-session-from-your-phone-or-browser)用にフォルダを他のデバイスに提供する |
| :- | :- | :- |
| **Off** | いいえ | いいえ |
| **Only continue existing sessions** | はい | いいえ |
| **Only start new sessions** | いいえ | はい |
| **Continue and start new sessions** | はい | はい |

代わりに **Connect new sessions to Remote Control** スイッチが表示される場合は、それをオンまたはオフにして、新しいセッションを接続するかどうかを設定します。

#### セッションを他のデバイスに表示しないようにする

1 つのセッション、このコンピュータ上のセッション、または管理するコンピュータに対して Remote Control をオフにします：

* **1 つのセッション**：そのセッションの **Remote Control** スイッチをオフにします。開始時に接続されたセッションで `/remote-control` と入力すると、Remote Control はオンのままとなり、`Remote Control is already on. This session connected automatically when it started.` と表示されます。切断するには、その行の **Turn off** をクリックします。
* **このコンピュータ上の新しい Desktop セッション**：[Remote Control ドロップダウン](#choose-what-remote-control-does)を **Off** または **Only start new sessions** に変更するか、**Connect new sessions to Remote Control** スイッチをオフにします。Desktop が新しいセッションを接続するかどうかを尋ねてきた場合は、**Keep off** を選択します。そうすると、`remoteControlAtStartup` 設定が接続を指定していても、Desktop で開始したセッションは自動的に接続されなくなります。

  ドロップダウンまたはスイッチがすでに **Off** または **Only start new sessions** を表示していて、どちらのコントロールも一度も変更していない場合、Desktop には保存済みの選択がありません。新しいセッションが接続されないようにするには、`~/.claude/settings.json` で `remoteControlAtStartup` を `false` に設定します。これにより、ターミナルセッションも自動的に接続されなくなります。管理設定でこのキーが `true` に設定されている場合は、**このコンピュータ上のすべてのセッション**の手順に従ってください。
* **Desktop が他のデバイスに提供するフォルダ**：[Remote Control ドロップダウン](#choose-what-remote-control-does)で **Off** または **Only continue existing sessions** を選択します。
* **CLI を含む、このコンピュータ上のすべてのセッション**：`~/.claude/settings.json` で [`disableRemoteControl`](https://code.claude.com/docs/ja/settings-reference#disableremotecontrol) を `true` に設定すると、セッションが接続されなくなります。ファイルを保存した時点ですでに接続されていたセッションは、そのセッションで Remote Control をオフにするまで接続されたままになる場合があります。
* **管理するコンピュータ上の Desktop セッション**：コンピュータの[最も優先度の高い MDM ポリシーまたは管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)で `remoteControlAtStartup` を `false` に設定すると、[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)でこのキーが `true` であっても、そのコンピュータ上のセッションは自動的に接続されなくなります。この目的にはユーザーレベルの `HKCU` レジストリ値を使用しないでください。ユーザーは引き続き自分でセッションの Remote Control をオンにできます。これを防ぐには、[管理コンソール](#admin-console-controls)を使用してください。Claude Desktop v4.4212.0 以降が必要です。

他のデバイスにすでに表示されているセッションを非表示にするには、Desktop でそのセッションをアーカイブします。Desktop はセッションの Remote Control 側のコピーもアーカイブするため、それらのデバイスのデフォルトのセッションリストから消えます。そこで表示または削除するには、[セッションをアーカイブする](https://code.claude.com/docs/ja/claude-code-on-the-web.md#archive-sessions)を参照してください。

### Dispatch からのセッション

Dispatch は廃止されました。スマートフォンから作業を送信するには、[モバイルでの Claude Code](https://code.claude.com/docs/ja/mobile.md) を参照してください。Dispatch のメモリとチャットを保存するには、[Dispatch ヘルプ記事](https://support.claude.com/en/articles/13947068)を参照してください。

## Claude Code を拡張する

外部サービスの接続、再利用可能なワークフローの追加、Claude の動作のカスタマイズ、プレビューサーバーの設定を行えます。コネクタ、スキル、プラグインを一か所で管理するには、サイドバーの **Customize** または **Plugins** をクリックします。デスクトップアプリの [Cowork](https://claude.com/product/cowork) は、スキル、プラグイン、コネクタを CLI の `~/.claude` ディレクトリからではなく、claude.ai アカウントを通じて同期されるこの設定から取得します。

claude.ai アカウントで有効になっているスキルとプラグインが他にどこで読み込まれるかについては、[claude.ai から同期されたスキル](https://code.claude.com/docs/ja/skills.md#how-synced-skills-behave)および [claude.ai から同期されたプラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)を参照してください。

### 外部ツールを接続する

コネクタは、グラフィカルなセットアップフローを備えた [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)です。

Claude アカウントを使用するローカルセッションまたは [SSH](#ssh-sessions) セッションでコネクタを追加するには、セッションの開始前または開始後に、プロンプトボックスの横にある **+** をクリックします。メニューに表示される項目からコネクタディレクトリを開きます。

* **Add connectors**：これを選択します
* **Connectors**：これを選択してから、**Browse connectors** を選択します
* **どちらの項目もない場合**：サイドバーの **Plugins** をクリックします。そこのディレクトリにはコネクタとプラグインがまとめて一覧表示されます

> [!NOTE]
>
> 以下のケースは別のページで説明しています。
>
> * **WSL セッションで Connectors がグレーアウトしている場合**：[ターミナルまたはコネクタが利用できない場合](https://code.claude.com/docs/ja/desktop-wsl.md#check-for-the-terminal-and-connectors)を参照してください
> * **クラウドセッション**：[コネクタが Claude Code に届く仕組み](https://code.claude.com/docs/ja/mcp.md#how-connectors-reach-claude-code)を参照してください

接続すると、Claude はカレンダーの読み取り、メッセージの送信、issue の作成など、ツールを直接操作できるようになります。セッションで設定されているコネクタを Claude に尋ねることもできます。コネクタを管理または切断するには、サイドバーの **Customize** または **Plugins** をクリックし、**Connectors** タブを開きます。**Connectors** タブが表示されない場合は、**Your plugins** セクションでコネクタを確認します。

コネクタディレクトリにないインテグレーションについては、[MCP サーバーを手動で追加](https://code.claude.com/docs/ja/mcp.md#installing-mcp-servers)します。[カスタムコネクタを作成する](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)こともできます。

### スキルを使用する

[スキル](https://code.claude.com/docs/ja/skills.md)は Claude ができることを拡張します。Claude は関連する場面でスキルを自動的に読み込みます。また、スキルを直接呼び出すこともできます。プロンプトボックスに `/` と入力するか、**+** ボタンをクリックして **Slash commands** を選択すると、利用可能なものを一覧できます。これには、[組み込みコマンド](https://code.claude.com/docs/ja/commands.md)、[カスタムスキル](https://code.claude.com/docs/ja/skills.md#create-your-first-skill)、コードベースのプロジェクトスキル、[インストール済みのプラグイン](https://code.claude.com/docs/ja/plugins/install.md)のスキルが含まれます。いずれかを選択すると、入力フィールドにハイライト表示されます。その後にタスクを入力し、通常どおり送信します。

ローカルセッションは、`~/.claude/skills/` から個人用スキルを読み込みます。[SSH](#ssh-sessions) セッションは、ユーザーのマシンではなく、リモートホストのホームディレクトリにある `~/.claude/skills/` を読み取ります。

ローカルセッションとクラウドセッションは、claude.ai アカウントで有効になっているスキルも読み込みます。ただし、組織が [`disableSideloadFlags`](https://code.claude.com/docs/ja/settings-reference#disablesideloadflags) を設定している場合のローカルセッションは除きます。クラウドセッションは、[Cowork とクラウドセッションのスキル](https://code.claude.com/docs/ja/skills.md#skills-in-cowork-and-cloud-sessions)で説明しているとおり、`~/.claude/skills/` の代わりにこれらのスキルを読み込みます。

### プラグインをインストールする

[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)は、スキル、エージェント、フック、MCP サーバー、LSP 設定を Claude Code に追加する再利用可能なパッケージです。ターミナルを使用せずに、デスクトップアプリからプラグインをインストールできます。

ローカルセッションまたは [SSH セッション](#ssh-sessions)で、プロンプトボックスの横にある **+** をクリックします。メニューに表示される項目からプラグインブラウザを開きます。

* **Add plugins**：これを選択します
* **Plugins**：これを選択してから、**Browse plugins** を選択します。これがない場合は、**Manage plugins** を選択します。

**+** メニューに **Plugins** が表示される場合にプラグインを有効化、無効化、またはアンインストールするには、**Plugins > Manage plugins** を選択します。ローカルセッションでは、サイドバーの **Customize** または **Plugins** をクリックすることもできます。

プラグインのスコープは、ユーザーアカウント、特定のプロジェクト、またはローカルのみに設定できます。組織がプラグインを一元管理している場合、それらのプラグインは CLI と同じようにローカルセッションでも利用できます。ただし、デスクトップアプリが [`disableSideloadFlags` により保留する](https://code.claude.com/docs/ja/settings-reference#disablesideloadflags)ものは除きます。

> [!NOTE]
>
> コンピューターにユーザースコープまたはローカルスコープでインストールしたプラグインは、クラウドセッションでは利用できません。クラウドセッションで使用するには、[プラグインをインストールする](https://code.claude.com/docs/ja/plugins/install.md#install-a-plugin)の **クラウドセッション** タブを参照してください。プラグインは WSL セッションでは利用できません。

独自のプラグインの作成を含むプラグインの完全なリファレンスについては、[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)を参照してください。

### プレビューサーバーを設定する

Claude は開発サーバーのセットアップを自動的に検出し、セッション開始時に選択したフォルダーのルートにある `.claude/launch.json` に設定を保存します。プレビューはこのフォルダーを作業ディレクトリとして使用するため、親フォルダーを選択した場合、独自の開発サーバーを持つサブフォルダーは自動的に検出されません。サブフォルダーのサーバーを使用するには、そのフォルダーで直接セッションを開始するか、設定を手動で追加します。

サーバーの起動方法をカスタマイズするには（たとえば `npm run dev` の代わりに `yarn dev` を使用する場合やポートを変更する場合など）、`.claude/launch.json` を編集します。このファイルはコメント付きの JSON をサポートしています。

```json theme={null}
{
  "version": "0.0.1",
  "configurations": [
    {
      "name": "my-app",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```

複数の設定を定義して、フロントエンドと API など、同じプロジェクトから異なるサーバーを実行できます。以下の[例](#examples)を参照してください。

#### 変更を自動検証する

`autoVerify` が有効になっている場合、Claude はファイルを編集した後にコードの変更を自動的に検証します。応答を完了する前に、スクリーンショットを撮り、エラーをチェックし、変更が機能することを確認します。

自動検証はデフォルトでオンになっています。プロジェクトごとに無効にするには、`.claude/launch.json` に `"autoVerify": false` を追加するか、Browser ペインの **⋯** メニューで **Auto-verify changes** をオフにします。見つからない場合は、そのメニューで **More settings** を開きます。

```json theme={null}
{
  "version": "0.0.1",
  "autoVerify": false,
  "configurations": [
    {
      "name": "my-app",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```

無効にした場合でもプレビューツールは引き続き利用でき、いつでも Claude に検証を依頼できます。

#### 設定フィールド

`configurations` 配列の各エントリは、以下のフィールドを受け付けます。

| フィールド | 型 | 説明 |
| - | - | - |
| `name` | string | このサーバーの一意の識別子 |
| `runtimeExecutable` | string | 実行するコマンド（`npm`、`yarn`、`node` など） |
| `runtimeArgs` | string\[] | `runtimeExecutable` に渡される引数（`["run", "dev"]` など） |
| `port` | number | サーバーがリッスンするポート。デフォルトは 3000 |
| `cwd` | string | プロジェクトルートからの相対パスで指定する作業ディレクトリ。デフォルトはプロジェクトルート。プロジェクトルートを明示的に参照するには `${workspaceFolder}` を使用します |
| `env` | object | キーと値のペアで指定する追加の環境変数（`{ "NODE_ENV": "development" }` など）。このファイルはリポジトリにコミットされるため、シークレットはここに記述しないでください。シークレットについては、[開発サーバーの環境変数を設定する](#set-environment-variables-for-dev-servers)を参照してください。 |
| `autoPort` | boolean | ポートの競合の処理方法。[ポートの競合](#port-conflicts)を参照してください |
| `program` | string | `node` で実行するスクリプト。[`program` と `runtimeExecutable` の使い分け](#when-to-use-program-vs-runtimeexecutable)を参照してください |
| `args` | string\[] | `program` に渡される引数。`program` が設定されている場合にのみ使用されます |
| `url` | string | `http://localhost:<port>` の代わりにプレビューが開くアドレス。[特定の URL でプレビューを開く](#open-the-preview-at-a-specific-url)を参照してください |

##### `program` と `runtimeExecutable` の使い分け

パッケージマネージャー経由で開発サーバーを起動するには、`runtimeExecutable` と `runtimeArgs` を使用します。たとえば、`"runtimeExecutable": "npm"` と `"runtimeArgs": ["run", "dev"]` を組み合わせると `npm run dev` が実行されます。

`node` で直接実行したいスタンドアロンのスクリプトがある場合は、`program` を使用します。たとえば、`"program": "server.js"` は `node server.js` を実行します。追加のフラグは `args` で渡します。

##### 特定の URL でプレビューを開く

デフォルトでは、プレビューは `http://localhost:<port>` を開きます。サーバーに別のアドレスが必要な場合は `url` を設定します。よくあるケースは、ローカル HTTPS が必要なサーバー、`*.localhost` サブドメインを使用するアプリ、リダイレクト経由でサインインさせるアプリです。

```json theme={null}
{
  "version": "0.0.1",
  "configurations": [
    {
      "name": "my-app",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 8443,
      "url": "https://localhost:8443"
    }
  ]
}
```

localhost アドレスは、デフォルトのポートアドレスとまったく同じように直接開きます。これには `localhost`、任意の `*.localhost` サブドメイン、`127.0.0.1`、`::1` が含まれます。セキュリティ上の理由から、localhost の `url` はサーバーのオリジンのみで、パスやクエリを含めることはできません。そのポートはエントリのポートと一致している必要があります。特定のページを表示するには、プレビューが開いた後に Claude にそのページへ移動するよう依頼します。パス、クエリ、または一致しないポートを含む localhost の `url` は設定エラーとして報告され、その url と修正方法が表示されます。

それ以外のアドレスは、Claude がプレビューで開く新しいサイトと同じ[サイトの承認](#browse-external-sites)を経由します。外部アドレスにはパスを含めることができます。プレビューで外部サイトを制限する組織のポリシーは引き続き適用されます。

自分ですでに実行しているサーバーをプレビューするには、コマンドを指定せずに `url` を設定します。Claude はサーバーを起動する代わりに、実行中のサーバーにプレビューを接続します。

```json theme={null}
{
  "version": "0.0.1",
  "configurations": [
    {
      "name": "my-app",
      "url": "https://app.localhost:3000"
    }
  ]
}
```

`url` は `http` または `https` である必要があり、ユーザー名やパスワードを含めることはできません。

#### ポートの競合

`autoPort` フィールドは、希望するポートがすでに使用中の場合の動作を制御します。

* **`true`**：Claude は空いているポートを自動的に見つけて使用します。ほとんどの開発サーバーに適しています。
* **`false`**：Claude はエラーで失敗します。OAuth コールバックや CORS 許可リストなど、サーバーが特定のポートを使用する必要がある場合に使用します。
* **未設定（デフォルト）**：以下の 1 つのケースを除き、`true` の場合と同様に、サーバーには次の空いているポートが割り当てられます。Claude Desktop v2.37337.0 より前では、代わりにサーバーがそのポートを厳密に必要とするかどうかを Claude が尋ね、回答を `launch.json` に保存します。

希望するポートが使用中で `autoPort` が未設定の場合、以下の条件がすべて満たされると、サーバーは停止したままになります。

* `npm`、`yarn`、`pnpm`、または `bun` スクリプトを通じてサーバーを起動している。
* 希望するポートがそのスクリプトにハードコードされている、または Claude がスクリプトを検査できない。
* `runtimeArgs` でポートを渡していない。

その場合は、ポートを解放するか、ハードコードされた値を削除するか、スクリプトに合わせて `port` を変更します。代わりに `"autoPort": true` を設定する方法は、`PORT` を読み取るスクリプトでのみ機能します。

割り当てられたポートを保持する `PORT` 環境変数からポートを読み取るよう、サーバーを構成してください。Claude がサーバーを別のポートに移動する際には、`runtimeArgs` 内の `--port` または `-p` の値も一致するように書き換えます。

#### 例

以下の設定は、さまざまなプロジェクトタイプの一般的なセットアップを示しています。

> [tab] Next.js
>
> この設定は、Yarn を使用してポート 3000 で Next.js アプリを実行します。
>
> ```json theme={null}
> {
>   "version": "0.0.1",
>   "configurations": [
>     {
>       "name": "web",
>       "runtimeExecutable": "yarn",
>       "runtimeArgs": ["dev"],
>       "port": 3000
>     }
>   ]
> }
> ```

> [tab] 複数のサーバー
>
> フロントエンドと API サーバーを持つモノレポでは、複数の設定を定義します。フロントエンドは `autoPort: true` を使用するため、3000 が使用中の場合は空いているポートを選択します。一方、API サーバーはポート 8080 を厳密に必要とします。
>
> ```json theme={null}
> {
>   "version": "0.0.1",
>   "configurations": [
>     {
>       "name": "frontend",
>       "runtimeExecutable": "npm",
>       "runtimeArgs": ["run", "dev"],
>       "cwd": "apps/web",
>       "port": 3000,
>       "autoPort": true
>     },
>     {
>       "name": "api",
>       "runtimeExecutable": "npm",
>       "runtimeArgs": ["run", "start"],
>       "cwd": "server",
>       "port": 8080,
>       "env": { "NODE_ENV": "development" },
>       "autoPort": false
>     }
>   ]
> }
> ```

> [tab] Node.js スクリプト
>
> パッケージマネージャーのコマンドを使用せずに Node.js スクリプトを直接実行するには、`program` フィールドを使用します。
>
> ```json theme={null}
> {
>   "version": "0.0.1",
>   "configurations": [
>     {
>       "name": "server",
>       "program": "server.js",
>       "args": ["--verbose"],
>       "port": 4000
>     }
>   ]
> }
> ```

## 環境設定

[セッションを開始する](#start-a-session)ときに選択する環境は、Claude が実行される場所と接続方法を決定します：

* **Local**：マシンで実行され、ファイルに直接アクセスできます
* **Cloud**：デフォルトで Anthropic が管理するインフラストラクチャで実行されます。アプリを閉じても、セッションは続行されます。
* **SSH**：SSH 経由で接続するリモートマシンで実行されます。たとえば、独自のサーバー、クラウド VM、または dev コンテナなどです。実行中のタスクは [Desktop が切断されている間も続行できます](https://code.claude.com/docs/ja/desktop-ssh.md#leave-a-task-running)が、Claude アカウントの場合はサインインの期限が切れると停止することがあります。
* **WSL**（Windows）：マシン上の [WSL 2 ディストリビューション](https://code.claude.com/docs/ja/desktop-wsl.md)内で実行され、その Linux ツールチェーンとネイティブパスを使用します

### 保存済み環境を作成する

保存済み環境とは、Claude が実行される場所を記録した[環境セレクター](#start-a-session)内のエントリで、以降のセッションをそこで開始できます。ローカル環境や SSH 環境には、Claude が作業するフォルダーも保持されます。保存済みのローカル環境と SSH 環境は[現在のレイアウト](#check-which-layout-you-have)の一部であるため、表示されない場合は、使用しているレイアウトと現在のレイアウトを入手する方法を確認してください。

プロンプトボックスがウィンドウの中央にあり、まだセッションを開始していない場合は、**Environments** サブメニューが表示されるように、まず任意のフォルダーでセッションを開始してください。

**1. New environment ダイアログを開く**

プロンプトボックスの周囲にあるコントロールを使用してダイアログを開きます。

* **プロンプトボックスがウィンドウの中央にある場合**は、ボックスの下にあるコントロールを使用します。
  1. 1 番目のコントロールであるフォルダーメニューを開きます。
  2. ローカル環境または SSH 環境の場合、**Open a folder** が表示されたら、それを選択してプロジェクトフォルダーを選びます。その後、フォルダーメニューをもう一度開きます。
  3. **Environments** サブメニューで **New environment** オプションを選択します。
* **プロンプトボックスがそれ以外の場所にある場合**: 環境セレクターを開き、メニューの一番下にある **New environment** を選択します

**2. Claude の実行場所を選択する**

ダイアログの **Runs on** ドロップダウンで、**Your computer**、**SSH**、または [**Cloud**](#cloud-sessions) を選択します。タブが表示されている場合は、**Local**、**SSH**、または **Cloud** を選択します。

SSH の場合は、[接続](#ssh-sessions)とリモートマシン上のフォルダーを選択します。

**3. 環境を保存する**

**Create environment** または **Add environment** を選択します。

#### Desktop が自動作成する環境

環境セレクターに自分で作成していないローカル環境や SSH 環境が表示されている場合、それらは Desktop が作成したものです。[現在のレイアウト](#check-which-layout-you-have)で初めて Code タブを開くと、Desktop は最大 8 つの環境を作成します。これらの環境は、過去 1 か月間に最も多く使用したローカルフォルダーと SSH フォルダーから作成されます。これらは[編集または削除](#use-edit-or-remove-a-saved-environment)できます。

#### 保存済み環境を使用、編集、または削除する

保存済み環境は[環境セレクター](#start-a-session)に一覧表示されます。プロンプトボックスがウィンドウの中央にある場合は、ボックスの下にある最初のコントロールであるフォルダーメニューを開き、次に **Environments** サブメニューを開きます。

環境のエントリを探し、使用、編集、または削除します。

* **セッションを開始する**: エントリを選択します。
* **編集または削除する**: エントリにカーソルを合わせ、歯車アイコンをクリックします。ローカル環境または SSH 環境を削除するには、**Edit environment** で **Delete environment** をクリックします。
* **クラウド環境をアーカイブする**: [環境をアーカイブする](https://code.claude.com/docs/ja/cloud-environments.md#archive-an-environment)を参照してください。

### ローカルセッションの環境変数

ローカルセッションに環境変数を設定するには、[保存済みのローカル環境に追加](#set-environment-variables-for-local-sessions)してから、その環境で新しいセッションを開始します。

`PATH` や `CLAUDE_CONFIG_DIR` などの変数には、それぞれ専用の手順があります。

| 変数 | 代わりに行うこと |
| :- | :- |
| `PATH`（`npm` などのプログラムをシステムが検索するフォルダー） | [セッションがインストール済みのツールを見つけられない](#session-not-finding-installed-tools)を参照してください。Windows では Desktop は PowerShell プロファイルを読み込まないため、ユーザーまたはシステムの環境変数で `PATH` を設定してから、Desktop を終了して再度開きます。 |
| [`claude_desktop_config.json`](#mcp-servers-from-the-claude-desktop-chat-app) の MCP サーバー用の変数 | Desktop を終了し、そのサーバーの `env` ブロックで設定してから、Desktop を再度開きます |
| [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars#variables) または [`CLAUDE_CODE_TMPDIR`](https://code.claude.com/docs/ja/env-vars#variables) | [開発サーバー用の変数を設定する場所のいずれか](#set-environment-variables-for-dev-servers)で設定してから、Desktop を終了して再度開きます |
| `API_TIMEOUT_MS`、`ANTHROPIC_BASE_URL`、または Desktop 自身が設定するその他の変数 | [Desktop 自身が設定する環境変数](#environment-variables-desktop-sets-itself)を参照してください |

macOS または Linux で、`export` で設定した変数が Claude の実行するコマンドで欠落している、または誤っている場合は、[Claude が実行するコマンドでエクスポートした変数が欠落している、または誤っている](#exported-variable-missing-or-wrong-in-commands-claude-runs)を参照してください。

#### ローカルセッションの環境変数を設定する

ローカルセッションに独自の環境変数を渡すには、保存済みのローカル環境に変数を追加し、その環境からセッションを開始します。`API_TIMEOUT_MS` など [Desktop が自身で設定する](#environment-variables-desktop-sets-itself)変数については、Desktop の値がユーザーの値を置き換える場合があります。

> [!NOTE]
>
> 新しいセッションでプロンプトボックスの下ではなく上に環境が表示される場合は、保存済みのローカル環境がない[以前のレイアウト](#check-which-layout-you-have)を使用しています。代わりに[ローカル環境エディター](#use-the-local-environment-editor)を使用してください。

**1. ローカル環境のフォームを開く**

* **保存済みのローカル環境を作成するには**: [**New environment**](#create-a-saved-environment) を選択し、次に **Your computer** または **Local** を選択します
* **既存の環境を変更するには**: [環境セレクター](#start-a-session)で探します。プロンプトボックスがウィンドウの中央にある場合は、ボックスの下にある最初のコントロールであるフォルダーメニューを開き、次に **Environments** サブメニューを開きます。環境にカーソルを合わせ、歯車アイコンをクリックして [**Edit environment**](#use-edit-or-remove-a-saved-environment) を開きます

**2. 変数を入力する**

**Environment variables** を選択し、1 行に 1 つずつ `KEY=value` を入力します。**Done** が表示されている場合は、それを選択します。

**3. 環境を保存する**

**Create environment** または **Save** を選択します。

その環境から開始したセッションにのみ変数が渡されます。

すべてのローカルセッションに変数を設定するには、`~/.claude/settings.json` ファイルの [`env` キー](https://code.claude.com/docs/ja/env-vars#set-variables-in-settings-files)に追加します。Desktop がセッションを開始する環境にその変数がすでに存在する場合、Claude Code は[その値を無視します](https://code.claude.com/docs/ja/settings-reference.md#how-env-values-interact-with-your-shell)。サポートされている変数の一覧については、[環境変数](https://code.claude.com/docs/ja/env-vars.md)を参照してください。

#### 開発サーバーの環境変数を設定する

シークレットを [`launch.json`](#configure-preview-servers) にコミットせずに開発サーバーに渡すには、次のいずれかの場所で設定してから Desktop を再起動します。

* **macOS と Linux**: シェルプロファイルでエクスポートします
* **Windows**: ユーザー環境変数またはシステム環境変数に追加します
* **任意のプラットフォーム**: [ローカル環境エディター](#use-the-local-environment-editor)を開ける場合は、そこに保存します

[保存済み環境](#create-a-saved-environment)や `~/.claude/settings.json` に追加した変数は、開発サーバーには渡されません。

#### ローカル環境エディターを使用する

ローカル環境エディターを開くには、保存済み環境のエントリではなく、自分のコンピューターのエントリにある歯車アイコンをクリックします。

* **プロンプトボックスの下にあるセレクター**: **Local** の下の最初にある、自分のコンピューターのエントリにカーソルを合わせます。歯車アイコンが表示されたらクリックします。表示されない場合、エディターは利用できないため、[ローカルセッション](#set-environment-variables-for-local-sessions)または[開発サーバー](#set-environment-variables-for-dev-servers)の変数を別の方法で設定してください。
* **プロンプトボックスの上にあるセレクター**: **Local** にカーソルを合わせ、歯車アイコンをクリックします

1 行に 1 つずつ `KEY=value` のペアを入力し、**Save changes** ボタンをクリックします。ここで保存した変数は、マシン上に暗号化されて保存されます。ローカルセッションにはこれらの変数が渡されますが、[Desktop が自身で設定する値](#environment-variables-desktop-sets-itself)がユーザーの値を置き換える場合があります。開発サーバーに変数を渡すには、Desktop を再起動します。

#### Claude が実行するコマンドでエクスポートした変数が見つからない、または値が正しくない

macOS または Linux で Claude が実行するコマンドに、`~/.zshrc` または `~/.bashrc` で `export` を使って設定した変数が渡されない場合や、誤った値が渡される場合は、次の手順を順番に試してください。

**1. 新しいセッションを開始する**

Claude にコマンドを再度実行するよう依頼します。

**2. Desktop を終了して再度開く**

その後、新しいセッションを開始します。

**3. 保存済みの変数を確認する**

コマンドに誤った値が渡される場合は、その変数を[保存済み環境](#use-edit-or-remove-a-saved-environment)または[ローカル環境エディター](#use-the-local-environment-editor)でも設定していないか確認します。設定している場合は、そこで値を変更し、新しいセッションを開始します。

**4. 保存済み環境を使用する**

変数を[保存済みのローカル環境](#set-environment-variables-for-local-sessions)に追加してから、その環境から新しいセッションを開始します。`PATH`、`CLAUDE_CONFIG_DIR`、`API_TIMEOUT_MS` などの変数については、代わりに[専用の手順](#environment-variables-in-local-sessions)に従ってください。

v2.1.304 より前の Claude Code はエクスポートされた変数をコマンドに渡さないため、[セッションで実行されているバージョンを確認](#claude-code-version-in-the-code-tab)してください。

#### Desktop が自身で設定する環境変数

`API_TIMEOUT_MS` や `ANTHROPIC_BASE_URL` を設定してもローカルセッションで何も変わらなかった場合、それは Desktop がこれらの[変数](https://code.claude.com/docs/ja/env-vars.md#variables)などを自身で設定しているためです。ローカルセッションでは、設定ファイルでこれらのいずれかの変数に設定した値も Claude Code は[無視します](https://code.claude.com/docs/ja/settings-reference.md#how-env-values-interact-with-your-shell)。

* `API_TIMEOUT_MS`: ローカルセッションには `900000`（15 分）が渡されます。より長いタイムアウトが必要な場合は、[Claude Code CLI をインストール](https://code.claude.com/docs/ja/quickstart.md)し、[シェルで変数を設定](https://code.claude.com/docs/ja/env-vars.md#set-variables-in-your-shell)して、ターミナルで `claude` を実行します。
* `ANTHROPIC_BASE_URL`: Claude アカウントでサインインしている場合、ローカルセッションには Anthropic の API ホストが渡されます。ゲートウェイを使用するには、代わりに Desktop の[サードパーティ推論設定](https://code.claude.com/docs/ja/llm-gateway-connect.md#desktop-app)をセットアップしてください。
* `OTEL_RESOURCE_ATTRIBUTES` と `OTEL_SERVICE_NAME`: [Desktop のローカルセッションでカスタム属性を設定する](https://code.claude.com/docs/ja/monitoring-usage.md#set-custom-attributes-in-desktop-local-sessions)を参照してください

#### 拡張思考をオフにする

[拡張思考](https://code.claude.com/docs/ja/model-config.md#extended-thinking)はデフォルトで有効になっており、複雑な推論タスクのパフォーマンスが向上しますが、追加のトークンを消費します。オフにするには、[保存済みのローカル環境](#set-environment-variables-for-local-sessions)または[ローカル環境エディター](#use-the-local-environment-editor)で `MAX_THINKING_TOKENS` を `0` に設定します。これにより、[思考をオフにできるモデル](https://code.claude.com/docs/ja/model-config.md#where-you-cant-turn-thinking-off)では Anthropic API で思考がオフになります。

Opus 5 では、さらに、セッションを開始する前に effort を `high` 以下に選択してください。[現在のレイアウト](#check-which-layout-you-have)では、モデルピッカーを開き、**Effort** の下でレベルを選択します。より高いレベルでセッションを開始した場合は、`high` 以下で新しいセッションを開始してください。

#### 固定の思考予算

[適応的推論](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)を持つモデルでは、適応的推論が代わりに思考の深さを制御するため、`MAX_THINKING_TOKENS` に正の値を設定しても、Claude Code はその数値自体を無視します。Opus 4.6 と Sonnet 4.6 では、固定思考予算を使用するために `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` を `1` に設定します。Fable モデル、Sonnet 5 以降、Haiku 5.5、および Opus 4.7 以降は常に適応的推論を使用し、固定予算モードはありません。

### 管理対象デバイスでのローカルセッション

環境セレクターで自分のコンピューターのエントリがグレー表示され、**Disabled by your organization** というツールチップが表示されている場合、管理者が[ローカルセッションをオフにしています](#managed-settings)。Windows では、[WSL](https://code.claude.com/docs/ja/desktop-wsl.md) のエントリも同じようにグレー表示されます。管理対象デバイスでの WSL の利用可否は[別途管理されます](https://code.claude.com/docs/ja/admin-setup.md#wsl-sessions-in-claude-code-desktop)。

SSH 接続が構成されている場合、新しいセッションはデフォルトで最初の SSH 接続を使用します。既存のローカルセッションを続行しようとすると、Desktop はこのデバイスではローカルセッションを利用できないというメッセージを表示します。[保存済みのローカル環境](#create-a-saved-environment)を選択すると、`Couldn’t switch environments: the Local environment isn’t available anymore.` というエラーが表示されます。代わりに [SSH](#ssh-sessions) 環境または[クラウド](#cloud-sessions)環境を選択するか、IT チームに問い合わせてください。

### クラウドセッション

クラウドセッションはアプリを閉じても、バックグラウンドで続行されます。使用状況は[サブスクリプションプランの制限](https://code.claude.com/docs/ja/costs.md)にカウントされ、別の計算料金はありません。

クラウド環境を追加、編集、または[アーカイブ](https://code.claude.com/docs/ja/cloud-environments.md#archive-an-environment)するには、[環境セレクター](#use-edit-or-remove-a-saved-environment)を開きます。

* **環境を追加する**: [**New environment** ダイアログ](#create-a-saved-environment)を開き、環境の実行場所をダイアログで尋ねられた場合は **Cloud** を選択します
* **自分の環境の 1 つを編集またはアーカイブする**：それにマウスを合わせて、ギアアイコンをクリックします

ネットワークアクセスと環境変数の設定の詳細については、[クラウド環境を設定する](https://code.claude.com/docs/ja/cloud-environments.md)を参照してください。

### SSH セッション

SSH セッションを使用すると、デスクトップアプリをインターフェイスとして使用しながら、リモートマシンで Claude Code を実行できます。これは、クラウド VM、dev コンテナ、または特定のハードウェアまたは依存関係を持つサーバーに存在するコードベースで作業するのに便利です。

SSH セッションについては、次のページで説明しています。

* [SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)：リモートマシンの要件を確認し、接続して、タスクを実行したままにします
* [SSH セッションのトラブルシューティング](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md)：Desktop に表示されたメッセージを調べます
* [組織の SSH セッションを管理する](https://code.claude.com/docs/ja/desktop-ssh-admin.md)：ホストを制限し、チームに接続を提供し、Desktop がリモートマシンに配置するものを確認します

## エンタープライズ設定

Team または Enterprise プランの組織は、管理コンソールコントロール、管理設定ファイル、およびデバイス管理ポリシーを通じてデスクトップアプリの動作を管理できます。

### 管理コンソールコントロール

これらの設定は[管理者設定コンソール](https://claude.ai/admin-settings/claude-code)を通じて設定されます：

* **Desktop**：組織内のユーザーがデスクトップアプリで Claude Code にアクセスできるかどうかを制御します
* **Cloud sessions**：組織の[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を有効または無効にします
* **Remote Control**：組織の[Remote Control](https://code.claude.com/docs/ja/remote-control.md)を有効または無効にします

HIPAA が有効になっている Enterprise 組織では、**Desktop** トグルはデフォルトでオフになっており、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) がオンにできます。[HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md)を適用すると、**Desktop** トグルがオフになることがあります。オフになっている場合は、Owner にオンにするよう依頼してください。

HIPAA が有効になっている Enterprise 組織では、**Cloud sessions** と **Remote Control** もデフォルトでオフです。HIPAA 設定が適用されている場合、組織に[統合 HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration)が適用されると、Owner がこれらをオンにできます。

> [!NOTE]
>
> 管理コンソールの[データとプライバシー設定](https://claude.ai/admin-settings/data-privacy-controls)の**Monitoring**下の Cowork 用 OpenTelemetry フォームは、Cowork セッションのみに適用されます。このマシン上の Cowork セッションでは、デスクトップアプリはそのコレクタを Claude Code に`OTEL_*`環境変数として渡すため、Claude Code がそのセッションで[管理コンソール設定をフェッチしない](#managed-settings)場合でも、フォームは有効になります。
>
> Code タブセッションからテレメトリをエクスポートするには、Claude Code 管理設定の`env`ブロックで`CLAUDE_CODE_ENABLE_TELEMETRY`と`OTEL_*`変数を設定します。[監視用の管理者設定](https://code.claude.com/docs/ja/monitoring-usage.md#administrator-configuration)に示されているとおりです。ローカル、クラウド、SSH セッションは、それぞれ[異なるソースから管理設定を読み取ります](#managed-settings)。クラウドセッションが到達できるホストについては、[ネットワークアクセス](https://code.claude.com/docs/ja/cloud-environments.md#network-access)を参照してください。Code タブセッションが報告する`service.name`については、[サービス情報](https://code.claude.com/docs/ja/monitoring-usage.md#service-information)を参照してください。
>
> SSH セッションがどのリモートマシンで実行されたかを確認するには、[テレメトリを Desktop SSH セッションに関連付ける](https://code.claude.com/docs/ja/monitoring-usage.md#attribute-telemetry-to-desktop-ssh-sessions)を参照してください。

### 管理設定

管理設定はプロジェクトおよびユーザー設定を上書きし、Desktop の Claude Code セッションに適用されます。これらのキーを組織の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)ファイルで設定するか、管理コンソールを通じてリモートでプッシュできます。ただし、キーの行に別の記載がある場合を除きます。

| キー | 説明 |
| - | - |
| `permissions.disableBypassPermissionsMode` | ユーザーが Bypass permissions モードを有効にするのを防ぐには`"disable"`に設定します。 |
| `disableAutoMode` | モードセレクタで[Auto](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)モードを利用できないようにするには`"disable"`に設定します。`permissions`の下でも受け入れられます。 |
| `autoMode` | 組織全体で auto モード分類器が信頼およびブロックするものをカスタマイズします。[auto モードを設定する](https://code.claude.com/docs/ja/auto-mode-config.md)を参照してください。 |
| `model` | [新しいローカルセッションの開始モデル ID](#set-the-model-that-new-sessions-start-on)を設定します |
| `browserExternalPageTools` | Claude が[Browser ペイン](#browse-external-sites)の外部ページを読み取るまたは操作するためのツールを使用するのを防ぐには`"disabled"`に設定します。ユーザーは引き続き自分で外部サイトにアクセスでき、Code タブのローカル開発サーバープレビューは影響を受けません。[Cowork とチャット](#external-browsing-settings-also-apply-to-cowork-and-chat)では、Claude は組み込みブラウザ内のページ（localhost ページを含む）でツールを使用できません。 |
| `disableMobileSimulatorTools` | Claude の[iOS Simulator ペイン](https://code.claude.com/docs/ja/desktop-ios-simulator.md#turn-off-simulator-access)でデバイスを制御およびキャプチャするためのツールをブロックするには`true`に設定します。ペインはユーザー自身のタップに対して使用可能なままです。Claude のアクセスのみが削除されます。値は JSON ブール値`true`である必要があります。文字列`"true"`は無視されます。 |
| `allowMobileSimulatorToolsOutsideSandbox` | 管理設定でサンドボックスを必須にしている場合に Claude の iOS Simulator ツールをオンのままにするには、JSON ブール値`true`に設定します。[サンドボックスを必須にしているすべての場所で設定してください](https://code.claude.com/docs/ja/desktop-ios-simulator.md#keep-simulator-tools-on-with-a-required-sandbox)。Claude Desktop v5.1231.0 以降が必要です。 |
| `disableBrowserExternalNavigation` | [Browser ペイン](#browse-external-sites)でユーザーと Claude の両方に対して外部サイトをブロックするには`true`に設定します。Code タブの localhost プレビューは引き続き読み込まれます。[Cowork とチャット](#external-browsing-settings-also-apply-to-cowork-and-chat)では、組み込みブラウザがオフになります。ユーザーが Desktop の SSH および WSL セッションで開く HTML ファイルでは[スクリプトは実行されません](#turn-off-scripts-in-ssh-and-wsl-previews-for-your-organization)。ファイルペインでは、これに Claude Desktop v7.37095.0 以降が必要です。値は JSON ブール値`true`である必要があります。文字列`"true"`は無視されます。 |
| `disableRemotePreviewScripts` | 外部ブラウジングをオフにせずに、ユーザーが Desktop の SSH および WSL セッションで開く[HTML ファイルのスクリプトをオフにする](#turn-off-scripts-in-ssh-and-wsl-previews-for-your-organization)には`true`に設定します。Desktop はこれをリモートマシンや WSL ディストリビューションからは読み取りません。値は JSON ブール値`true`である必要があります。文字列`"true"`は無視されます。Browser ペインには Claude Desktop v5.1231.0 以降、ファイルペインには v7.37095.0 以降が必要です。 |
| `sshConfigs` | 環境セレクタに表示される[SSH 接続](https://code.claude.com/docs/ja/desktop-ssh-admin.md#pre-configure-ssh-connections-for-your-team)を事前設定します。ユーザーは管理接続を削除できず、自分の **Worktree folder** 以外は編集できません。 |
| `sshHostCommands` | ユーザー自身の接続に加えて、[ホストがコマンドから取得される SSH 接続](https://code.claude.com/docs/ja/desktop-ssh-admin.md#distribute-commands-to-your-team)をユーザーに提供します。Desktop はこれをコンピューター上の管理設定ファイルまたは MDM ポリシーから読み取り、[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)では無視します。macOS または Linux では Claude Desktop v3.6556.0 以降、Windows では v4.16336.0 以降が必要で、Claude アカウントでサインインしている必要があります。Windows では、Desktop が[OpenSSH クライアントを通じて接続する](https://code.claude.com/docs/ja/desktop-ssh.md#use-your-ssh-configuration)必要もあります。 |
| `sshHostAllowlist` | [SSH セッション](https://code.claude.com/docs/ja/desktop-ssh-admin.md#restrict-which-ssh-hosts-users-can-connect-to)を、解決されたホスト名がこれらのパターンのいずれかと一致するホストに制限します。管理設定からのみ読み取られます。サーバー管理設定を使用する場合は、[両方の場所で同じリストを設定してください](#which-ssh-host-allowlists-apply)。 |
| `disableDesktopLocalSessions` | [デバイスで実行されるコードセッション](#local-sessions-on-managed-devices)をオフにするには`true`に設定します。他のホストへの SSH セッションとクラウドセッションは利用可能なままです。JSON ブール値`true`を使用してください。管理設定からのみ読み取られます。Claude Desktop v1.37937.0 以降が必要です。サーバー管理設定を使用する場合は、[両方の場所で設定してください](#keys-that-apply-from-server-managed-settings-and-managed-settings-on-a-computer)。 |
| `disableSshSavedPasswords` | Desktop が SSH パスワードの保存を提案したり、接続時に保存済みのパスワードを使用したりしないようにするには、JSON ブール値`true`に設定します。オンにしても、保存済みのパスワードは削除されません。管理設定からのみ読み取られます。Claude Desktop v1.49585.0 以降が必要です。サーバー管理設定を使用する場合は、[両方の場所で設定してください](#keys-that-apply-from-server-managed-settings-and-managed-settings-on-a-computer)。 |
| `desktopMcpServersListScope` | 管理設定の`allowedMcpServers`および`deniedMcpServers`リストを、[ユーザーがデスクトップアプリに追加する MCP サーバー](https://code.claude.com/docs/ja/managed-mcp.md#local-servers-in-claude-desktop)のどこに適用するかを選択します。Claude Desktop v6.28899.2 以降が必要です。 |
| `managedMcpServers` | [3P の Claude Desktop](https://claude.com/docs/third-party/claude-desktop/overview)のすべてのユーザーに MCP サーバーをプッシュします。各エントリで、`"http"`、`"sse"`、または`"stdio"`のトランスポート、接続詳細、およびオプションでそのサーバーのツールを制限する`toolPolicy`マップを設定します。このキーは、Desktop の[デバイス管理ポリシー](#device-management-policies)、または Claude apps gateway ポリシーの[`desktop`ブロック](https://code.claude.com/docs/ja/claude-apps-gateway-config#claude-desktop-overlay)を通じて配信します。ゲートウェイを通じて配信する場合は、ゲートウェイサーバーで Claude Code v2.1.232 以降を実行してください。Claude Code の[同じ名前の設定](https://code.claude.com/docs/ja/managed-mcp.md#provide-servers-through-managed-settings)は、異なるフィールドを受け取ります。 |

コンピューターの[最上位の MDM ポリシーまたは管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)でこれら 4 つのキーのいずれかを使用して機能をオフにすると、そのコンピューターではその機能がオフのままになります：

* **`browserExternalPageTools`、`disableMobileSimulatorTools`、`disableBrowserExternalNavigation`**：Claude Desktop v4.4212.0 以降が必要です
* **`disableRemotePreviewScripts`**：Browser ペインには Claude Desktop v5.1231.0 以降が必要です

[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)でそのキーが未設定の場合や、その機能が許可されている場合でも、オフのままです。この目的でユーザーレベルの`HKCU`レジストリ値を使用しないでください。機能をオンに戻すには、値を設定した場所からその値を削除してください。

Desktop のローカル、SSH、WSL、Cowork の各セッションでは、管理設定の `env` キーを使用してプロバイダーやセッションのモデルを選択したり、`CLAUDE_CODE_DISABLE_FEATURE_FLAGS` を設定したりすることはできません。

Desktop セッションがどこで実行されるかに応じて、どの管理設定がそのセッションに到達するかが異なります。[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection)などのモデル制限は、Desktop の Claude Code セッションでターミナル CLI と同じ方法で適用されます。[サーフェスごとの適用範囲](https://code.claude.com/docs/ja/model-config.md#surface-coverage)を参照してください。

* **このマシン上のローカルセッション**：ディスクにデプロイされた管理設定ファイルが適用されます。管理コンソールを通じてリモートでプッシュされた管理設定も、セッションが[適格なログイン](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)で認証する場合、Anthropic の API でこれらのセッションに到達します。その場合、Claude Code はデフォルトで[ディスク上のファイルの大部分を無視します](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)。
* **[クラウドセッション](#cloud-sessions)**：[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)を受け取ります。デバイスにデプロイされたファイルはこれらのセッションに到達しません。Anthropic が管理する VM で実行されるためです。[自己ホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)にルーティングされたセッションは、ランナーイメージ内の管理設定ファイルも読み取ります。[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)は、そのファイルが適用される場合を示しています。[Amazon Bedrock または Google Cloud の Agent Platform](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#what-differs-from-sessions-on-the-anthropic-api) 上の自己ホストセッションは、サーバー管理設定を受け取りません。
* **[SSH セッション](#ssh-sessions)**：セッションはリモートホストから管理設定ファイルを読み取ります。ただし、[より上位のソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)が優先される場合を除きます。Desktop 自体は、ローカルマシン上で`sshConfigs`、`sshHostAllowlist`、`disableSshSavedPasswords`、および`disableDesktopLocalSessions`を読み取ります。複数の管理ソースを配信する場合、そのキーについては[`sshConfigs`](https://code.claude.com/docs/ja/settings-reference#sshconfigs)を、他の 3 つについては[サーバー管理設定とコンピューター上の管理設定から適用されるキー](#keys-that-apply-from-server-managed-settings-and-managed-settings-on-a-computer)を参照してください。
* **[Cowork](https://claude.com/docs/cowork/overview)セッション**：このマシン上の Cowork セッションでは、ユーザーが Team または Enterprise アカウントでサインインしている場合でも、Claude Code は管理コンソール設定をフェッチしません。マシンにデプロイされたポリシーを読み取ります。ただし、Claude Desktop 設定が`requireCoworkFullVmSandbox`を設定している場合を除きます。リモート Cowork セッションはどちらも受け取りません。[ポリシーが適用される場所と時期](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies)を参照して、どのデバイスファイルが Cowork に到達するかを確認してください。[MCP 権限ルール](https://code.claude.com/docs/ja/permissions.md#mcp)を参照して、`Bash`および`WebFetch`ルールが Cowork のツールにどのように適用されるかを確認してください。

  `browserExternalPageTools`または`disableBrowserExternalNavigation`を設定すると、チャット、およびローカル、フル VM サンドボックス、リモートの Cowork セッションでも、[Desktop の組み込みブラウザが制限されます](#external-browsing-settings-also-apply-to-cowork-and-chat)。Desktop はこれら 2 つのキーを、Claude Code とは別に、管理コンソール、またはマシンの Claude Code MDM ポリシーもしくは管理設定ファイルから自ら読み取ります。

ローカルおよび SSH セッションで claude.ai コネクタのツールをブロックするには、組織の[コネクタツールコントロール](https://code.claude.com/docs/ja/mcp.md#organization-controls-on-connector-tools)を使用してください。[コネクタが Claude Code に到達する方法](https://code.claude.com/docs/ja/mcp.md#how-connectors-reach-claude-code)は、各種類のセッションでコネクタを管理する設定を示しています。

ユーザーが`permissions.disableBypassPermissionsMode`または`disableAutoMode`を上書きできないようにするには、管理設定でそれを設定してください。ローカルマシンで有効な管理設定で`permissions.disableBypassPermissionsMode`または`disableAutoMode`を設定すると、リモートホストの設定に関係なく、SSH セッションのモードセレクタにはそのモードが表示されません。

管理ソースのみが設定できる権限、プラグイン、および配信キーについては、[管理設定のみが設定できるキー](https://code.claude.com/docs/ja/managed-settings.md#managed-only-settings)を参照してください。

#### サーバー管理設定とコンピューター上の管理設定から適用されるキー

Claude Desktop v3.1623.0 以降は、以下のキーを[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)と、コンピューター上の Claude Code の[MDM ポリシーまたは管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)の両方から読み取ります。MDM ポリシーを使用する場合は、Desktop 独自の[デバイス管理ポリシー](#device-management-policies)ではなく、Claude Code のポリシー（macOS では`com.anthropic.claudecode`ドメイン、Windows では`HKLM\SOFTWARE\Policies\ClaudeCode`）で設定してください。

Claude アカウントでサインインしない[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)のユーザーについては、[SSH remote sessions in Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions)を参照してください。

| キー | 適用される内容 | 制限を緩めるには |
| - | - | - |
| `sshHostAllowlist` | ホストは設定した各リストに一致する必要があります。例外は[適用される SSH ホスト許可リスト](#which-ssh-host-allowlists-apply)に記載されています | 設定した各リストにホストを追加します |
| `disableDesktopLocalSessions` | コンピューター上の`true`、または Desktop がサーバー管理設定をフェッチした後はサーバー管理設定の`true`により、もう一方が`false`であってもローカルセッションがオフになります | `true`を設定したすべての場所からそれを削除します |
| `disableSshSavedPasswords` | コンピューター上の`true`、または Desktop がサーバー管理設定をフェッチした後はサーバー管理設定の`true`により、もう一方が`false`であっても保存済みパスワードがオフになります | `true`を設定したすべての場所からそれを削除します |

* **1 台のコンピューター上の Claude Code 用 MDM ポリシーと管理設定ファイル**：これらのキーはポリシーで設定してください。ポリシーがいずれかのポリシーキーを設定している場合、Desktop は[デフォルトで](https://code.claude.com/docs/ja/settings-reference.md#managedsourcesbehavior)[ファイル内のこれらのキーを無視します](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)。
* **v3.1623.0 より前のバージョン**：各キーをサーバー管理設定でも設定してください。[デフォルトでは](https://code.claude.com/docs/ja/settings-reference.md#managedsourcesbehavior)、Desktop がサーバー管理設定をフェッチした後は、これらのキーはそこからのみ適用されます。
* **2 つの`disable`キー**：サーバー管理設定と各コンピューターの両方で`true`を設定してください。そうすることで、Desktop にソースが 1 つしかない間もキーが適用され続けます。

##### 適用される SSH ホスト許可リスト

サーバー管理設定と各コンピューターで同じリストを設定してください。次のような場合には、ユーザーに両方のリストが適用されるとは限らないためです：

* **各起動後、Desktop がサーバー管理設定をフェッチするまでの間**：コンピューター上にリストを置いてください。リストがないと、Desktop はどのホストでも許可する可能性があるためです。Claude Desktop v4.16336.0 以降は、以前のフェッチで取得したサーバー管理リストのコピーがあり、それが 30 日未満のものであれば、そのコピーに対してもホストをチェックします。ユーザーがこのコピーを削除または編集できるため、このコピーに依存しないでください。
* **ユーザーが別の組織または個人アカウントにサインインした場合**：コンピューター上にリストを置いてください。その場合、Desktop はサーバー管理リストを取得しないためです。
* **[最上位のソース](https://code.claude.com/docs/ja/managed-settings.md#compose-every-managed-source)で[`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior)を`"merge"`に設定した場合**：すべてのソースに同じリストを指定してください。Desktop は[サーバー管理リストとコンピューターのリストを組み合わせる](https://code.claude.com/docs/ja/settings-reference.md#sshhostallowlist)ため、どちらか一方にしかないホストを許可する可能性があります。

空の配列は、どのホストにも一致しないリストとして扱われます。これに対し、キーが未設定の場合は何も制限されません。SSH セッションをオフにするには、すべてのソースで空の配列を設定してください。

#### 新しいセッションの開始時に使用されるモデルを設定する

モデルピッカーでモデルの横に **Set by admin** と表示されている場合、管理設定でそのモデルが[`model`](https://code.claude.com/docs/ja/model-config#control-the-model-users-run-on)として設定されていることを意味します。このラベルが表示されている場合、新しいローカルセッションの開始時には、ユーザーがそのモデルを選択できるのであれば、ユーザーが最後に選択したモデルよりもそのモデルが優先されます。ユーザーは引き続き、セッションごとに別のモデルを選択できます。

新しいセッションの開始時に使用されるモデルの設定をやめるには、次の手順に従います：

1. `model`キーを設定している各[管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)から`model`キーを削除し、ユーザーに Claude Desktop を再起動してもらいます。
2. 各ユーザーに、使用する各フォルダで、セッションの最初のメッセージを送信する前にモデルを選択してもらいます。それまでは、新しいセッションが引き続き削除したモデルで開始される可能性があります。

[組織のデフォルトモデル](https://code.claude.com/docs/ja/model-config.md#organization-default-model)がユーザーの選択を上書きする場合、ターミナルでは`model`が優先されるにもかかわらず、これらのセッションはユーザーがそのデフォルトを選択できるときにはそのデフォルトで開始されます。ユーザーが選択できるようにするには、[**Organization settings > Models**](https://claude.ai/admin-settings/models)と、独自のデフォルトを持つ各カスタムロールでも、**Always start with the default model and effort level** をオフにしてください。

この上書きがオンの場合、モデルが **Default** のままになっているローカルの[スケジュールタスク](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md)は、スケジュールどおりに実行されるときや **Run now** から実行されるときに、設定した`model`の値で開始されます。そのモデルをユーザーが利用できない場合、または Claude Desktop v5.9827.0 より前のバージョンでは、ユーザーが組織のデフォルトを選択できるのであれば、タスクは組織のデフォルトで開始されます。アプリの起動時に開始される実行については、[スケジュールタスクを作成する](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md#create-a-scheduled-task)を参照してください。

#### すべてのユーザーにスキルをデプロイする

ローカルセッションと SSH セッションですべてのユーザーに同じスキルを提供するには、それらを[エンタープライズスキル](https://code.claude.com/docs/ja/skills.md#where-skills-live)としてデプロイします。エンタープライズスキルは、マシンに一度インストールすれば、そのマシンのすべてのユーザーが利用できます。セッションが実行されるマシンにインストールしてください：

* **ローカルセッション**：各ユーザーのコンピューター
* **SSH セッション**：各リモートホスト

各スキルを、そのマシンのプラットフォームに対応するパスにインストールします：

| プラットフォーム | パス |
| :- | :- |
| macOS | `/Library/Application Support/ClaudeCode/.claude/skills/<skill-name>/SKILL.md` |
| Linux | `/etc/claude-code/.claude/skills/<skill-name>/SKILL.md` |
| Windows | `C:\Program Files\ClaudeCode\.claude\skills\<skill-name>\SKILL.md` |

スキルが読み込まれることを確認するには、[フロントマター](https://code.claude.com/docs/ja/skills.md#frontmatter-reference)で`name`と`description`のみを設定したスキルでテストします。新しいセッションを開始してメッセージを送信し、プロンプトボックスに`/`とスキル名の先頭の数文字を入力します。リストにそのスキルが表示されます。

#### Code タブで動作が異なる Claude Code 設定

ローカルセッションでは、Code タブがターミナルインターフェースを置き換えるため、以下のキーをはじめとする一部のキーは、効果が異なるか、目に見える効果がありません。これらのキーはターミナルでは引き続き適用されるため、設定したままにしておいてかまいません。

| キー | ローカルセッションでの動作 |
| - | - |
| `askUserQuestionTimeout` | タイムアウトは適用されないため、Claude からの質問はユーザーが回答するまで開いたままになります |
| `awaySummaryEnabled` | このキーは効果がありません |
| `companyAnnouncements` | Claude Desktop v5.1231.0 以降では、アプリの起動後に初めて Code タブを開いたときに、ランダムに選ばれたアナウンスが 1 件表示されます。アナウンスは、[そのユーザーのコンピューターに適用される管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)から取得されます |
| `defaultShell` | ユーザーが`!`の後に入力したコマンドは、アプリが選択するシェルで実行されます。macOS と Linux ではユーザーのログインシェル、Windows では PowerShell です |
| `fileSuggestion` | `@`ファイルピッカーは独自のファイルリストを作成し、設定したコマンドは実行しません |
| `modelPicker` | モデルピッカーには、各ユーザーのアカウントで利用可能なモデルが表示されます。これを制限するには、[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection)を設定します。 |
| `pluginTrustMessage` | ユーザーがプラグインをインストールするときに表示される警告には、設定したメッセージは含まれません |
| `prUrlTemplate` | プルリクエストのリンクには、テンプレートではなくプルリクエスト自体の URL が使用されます |
| `respectGitignore` | `@`ファイルピッカーは独自のファイルリストを作成し、このキーは読み取りません |
| `respondToBashCommands` | 値に関係なく、Claude はユーザーが`!`で実行したコマンドの出力に応答します |
| `showClearContextOnPlanAccept` | ユーザーがプランを承認するときに、コンテキストをクリアするオプションは表示されません |
| `skipDangerousModePermissionPrompt` | Code タブには[Bypass permissions モード](#choose-a-permission-mode)用の独自の確認があり、このキーではその確認をスキップできません |
| `verbose`、`viewMode` | 各ユーザーが[セッションメニューの **Transcript view**](#switch-view-modes)でビューを選択します |
| `worktree.baseRef`、`worktree.sparsePaths`、`worktree.symlinkDirectories` | Code タブがセッション用に作成する worktree には使用されません |

#### Desktop 独自のツールを Claude が使用しないようにする

Claude Desktop が Code セッションに追加するツールを Claude が使用しないようにするには、それらの MCP サーバーに対する[拒否ルール](https://code.claude.com/docs/ja/permissions.md#mcp)を、[セッションに到達する管理設定](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)に追加します。SSH セッションの場合は、リモートマシンで適用される管理設定にルールを追加します。WSL セッションの場合は、[管理設定を WSL に拡張します](https://code.claude.com/docs/ja/admin-setup.md#wsl-sessions-in-claude-code-desktop)。

[`allowedMcpServers`または`deniedMcpServers`](https://code.claude.com/docs/ja/managed-mcp#how-a-server-is-evaluated)では、Desktop 独自のツールをブロックできません。

次の例では、Claude Desktop がサーバーに付ける名前でサーバーを拒否します：

```json theme={null}
{
  "permissions": {
    "deny": [
      "mcp__ccd_*", "mcp__terminal", "mcp__scheduled-tasks",
      "mcp__Claude_Browser", "mcp__computer-use", "mcp__claude-in-chrome",
      "mcp__Claude_Code_iOS_Simulator", "mcp__mcp-registry", "mcp__visualize"
    ]
  }
}
```

マシンにまだ管理設定がない場合は、[`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior)も`"merge"`に設定して、Claude Code が[Desktop から渡されるポリシー](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)を引き続き適用するようにしてください。これらのルールがあると、ターミナル CLI が同じ設定を読み取る場合、Claude は CLI の組み込みの[`computer-use`](https://code.claude.com/docs/ja/computer-use)サーバーと[`claude-in-chrome`](https://code.claude.com/docs/ja/chrome)サーバーも使用できなくなります。

Desktop は後からサーバーを追加することがあります。それらの名前を確認するには、[`tool_decision`イベント](https://code.claude.com/docs/ja/monitoring-usage#tool-decision-event)で`mcp_server_name`を探してください。新しい Desktop サーバーごとに拒否ルールを追加し、その際、名前に含まれるスペースや`.`を`_`に置き換えてください。

### デバイス管理ポリシー

IT チームは、macOS の MDM、Windows のグループポリシー、または Linux のポリシーファイルを通じてデスクトップアプリを管理できます。利用可能なポリシーには、Claude Code 機能の有効化または無効化が含まれます。macOS と Windows では、ポリシーで自動更新を制御することもできます。

* **macOS**：Jamf または Kandji などのツールを使用して`com.anthropic.claudefordesktop`プリファレンスドメインを通じて設定します
* **Windows**：`SOFTWARE\Policies\Claude`のレジストリを通じて設定します
* **Linux**：`/etc/claude-desktop/managed-settings.json`にある root 所有のファイルを通じて設定します。このファイルはポリシーキーを JSON オブジェクトとして保持します。root 以外のユーザーがファイルまたはそのフォルダに書き込める場合、Desktop はそのファイルを拒否します。これは Claude Code の[管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md)とは別のファイルです。

#### サインインを組織に制限する

Claude Desktop にサインインできる claude.ai 組織を制限するには、Claude Desktop ポリシーで`forceLoginOrgUUID`を設定します。

このキーには Claude Desktop v1.2581.0 以降が必要です。

Linux では、このキーのみを設定するポリシーファイルは次のようになります：

```json /etc/claude-desktop/managed-settings.json theme={null}
{
  "forceLoginOrgUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

プレースホルダーを、[claude.ai 管理者設定](https://claude.ai/admin-settings/organization)に表示される claude.ai 組織 ID に置き換えてください。これは Claude Code の[`forceLoginOrgUUID`](https://code.claude.com/docs/ja/settings-reference#forceloginorguuid)設定が受け取るものと同じ ID です。このキーを設定する macOS および Windows のサンプルについては、HIPAA 対応組織向け Cowork ガイドの[Deploy the Claude Desktop policy](https://claude.com/docs/cowork/hipaa-setup#deploy-the-claude-desktop-policy)を参照してください。

> [!WARNING]
>
> デプロイする前に`forceLoginOrgUUID`の値を確認してください。ID が自組織のものでない場合、組織のメンバーは、その ID を持つ組織にも所属していない限り Claude Desktop を使用できません。復旧するには、正しい ID をデプロイし、メンバーに Claude Desktop を再起動してもらってください。

`forceLoginMethod`キーと`forceLoginOrgUUID`キーを Claude Code の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)でのみ設定した場合、Claude Desktop ですでに Claude API キーまたは[Claude Console アカウント](https://claude.com/docs/third-party/claude-desktop/claude-api#which-devices-offer-the-claude-api-account-sign-in)を使用している開発者は、それを使って引き続き Code タブセッションを実行できます。

開発者に claude.ai 組織での Claude Desktop へのサインインを必須にするには、Claude Desktop ポリシー（Windows では`HKLM`）にも、組織 ID を指定して`forceLoginOrgUUID`をデプロイしてください。ポリシー自体が[Claude API を選択](https://claude.com/docs/third-party/claude-desktop/claude-api#choose-an-authentication-approach)している場合を除き、Claude Desktop はアプリの次回起動時から、開発者の API キーまたは Console アカウントを使用しなくなります。

デプロイする前に、次の 3 つのケースを確認してください：

* **Claude Console 組織**：Claude Console 組織の ID を指定して`forceLoginOrgUUID`を単独でデプロイしないでください。そうすると、組織のメンバーが Claude Desktop を使用できなくなります。代わりに[Which devices offer the Claude API account sign-in](https://claude.com/docs/third-party/claude-desktop/claude-api#which-devices-offer-the-claude-api-account-sign-in)を参照してください。
* **Enterprise Admin Console**：これがコンピューターの Claude Desktop 設定を配信している場合は、先にそれらのコンピューターを Claude Desktop v2.37337.0 以降に更新してください。それより前のバージョンでは、このキーが設定されるとその設定が無視されるためです。[Keep a device on its managed profile](https://claude.com/docs/third-party/claude-desktop/admin-console#keep-a-device-on-its-managed-profile)を参照してください。
* **サードパーティプロバイダー**：ユーザーがアプリ内で独自の[サードパーティ推論設定](https://claude.com/docs/third-party/claude-desktop/in-app-configuration)を行っている場合、このキーをデプロイした後の次回起動時から、Claude Desktop はその設定を無視します。ユーザーが Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、または LLM ゲートウェイを引き続き使用できるようにするには、同じ Claude Desktop ポリシーで、ユーザーのコンピューターに[設定をデプロイ](https://claude.com/docs/third-party/claude-desktop/configuration)してください。

#### サインインを Claude Console に制限する

Claude Code の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で`forceLoginMethod`を`"console"`に設定しても、ユーザーは引き続き claude.ai アカウントでローカルの Code タブセッションを実行できます。同じ管理設定で`forceLoginOrgUUID`を Console 組織 ID のみに設定すると、それらのセッションは開始されませんが、ユーザーはそのアカウントで Chat を引き続き使用できます。両方を防ぐには、アプリ全体を Claude Console サインインを使用するサードパーティ（3P）デプロイに移行してください。

Claude Desktop v4.16336.0 以降では、Claude Desktop ポリシーで次のキーを設定します：

* **`inferenceProvider`**：[`anthropic`に設定します](https://claude.com/docs/third-party/claude-desktop/claude-api)
* **`deploymentMode`**：[`3p`に設定します](https://claude.com/docs/third-party/claude-desktop/mdm#restrict-a-device-to-one-deployment-mode)
* **`disableDeploymentModeChooser`**：それより前のバージョンは`deploymentMode`を無視するため、それより前のバージョンを実行しているデバイスがある間は`true`に設定します

デプロイする前に、[機能比較](https://claude.com/docs/third-party/claude-desktop/feature-matrix)の 3P 列を確認し、[3P での Claude Code 設定の適用方法](https://claude.com/docs/third-party/claude-desktop/code#interaction-with-claude-code%E2%80%99s-own-managed-settings)を読んでください。`forceLoginMethod`は`"console"`に設定したままでかまいません。ポリシーは、Windows では`HKLM`に、macOS では[マシンプロファイル](https://claude.com/docs/third-party/claude-desktop/mdm#4-deploy-the-configuration)としてデプロイしてください。

アプリの次回起動時から、ユーザーは[Claude Console でサインイン](https://claude.com/docs/third-party/claude-desktop/claude-api#choose-an-authentication-approach)し、アプリを claude.ai アカウントに切り替えることはできなくなります。Claude Code の`forceLoginOrgUUID`が設定されていても、ユーザーは個人の組織を含む任意の Console 組織を選択できます。この選択を制限するには、[Keep a device on its managed profile](https://claude.com/docs/third-party/claude-desktop/admin-console#keep-a-device-on-its-managed-profile)に従ってください。Code タブには、ユーザーが claude.ai アカウントで開始したセッションは[一覧表示されません](https://claude.com/docs/third-party/claude-desktop/data-storage#data-shared-with-standard-claude-desktop)。

### ネットワークアクセス要件

Desktop はアプリケーションコードとユーザーコンテンツを Anthropic CDN ホストから読み込みます。

```text theme={null}
anthropic.com
*.anthropic.com
claude.ai
*.claude.ai
claude.com
*.claude.com
claude.app
*.claude.app
*.claudeusercontent.com
*.claudemcpcontent.com
```

[音声通話](#talk-to-claude-in-a-voice-call)の音声以外のトラフィックは HTTPS ポート 443 です。ただし、[OTLP](https://code.claude.com/docs/ja/monitoring-usage.md)、LLM ゲートウェイ、または MCP サーバーのカスタムポートを設定する場合を除きます。

プロキシサーバー、カスタム認証局、mTLS、およびスタンドアロン CLI が必要とするドメインについては、[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md)を参照してください。

ファイアウォールワイルドカードの数を減らすために、代わりにこれらの Anthropic ホストを許可してください。特定のサブドメインは動的に生成されるため、ワイルドカードのままである必要があります。

```text theme={null}
anthropic.com
api.anthropic.com
s-cdn.anthropic.com
assets-proxy.anthropic.com
claude.ai
a.claude.ai
assets.claude.ai
downloads.claude.ai
*.livepreview.claude.ai
claude.com
platform.claude.com
sso.claude.com
*.livepreview.claude.app
*.claudeusercontent.com
*.claudemcpcontent.com
```

どちらのリストを使用する場合も、ブラウザチェックのために次のサードパーティホストも許可してください：

* **`hcaptcha.com`と`*.hcaptcha.com`**：サインイン時の[hCaptcha](https://www.hcaptcha.com)チェックに使用されます。これらのホストをブロックすると、「couldn't verify your browser」というメッセージでサインインが失敗することがあります。
* **`challenges.cloudflare.com`**：claude.ai がページ（サインインページを含む）の読み込み前に表示することがある Cloudflare チェックに使用されます。このホストをブロックすると、チェックが完了しません。

[アーティファクト](https://code.claude.com/docs/ja/artifacts.md)は、[サードパーティホスト](https://code.claude.com/docs/ja/network-config.md#third-party-hosts-for-artifact-fonts-and-libraries)からフォントや JavaScript ライブラリを読み込むこともできます。

組織で Claude に対して[IP 許可リスト](https://support.claude.com/en/articles/13200993-restrict-access-to-claude-with-ip-allowlisting)が有効になっている場合は、`bridge.claudeusercontent.com`を`claude.ai`および`api.anthropic.com`と同じプロキシ出口を通じてルーティングしてください。そのようにルーティングできない場合は、プロキシがそのホストに使用する出口アドレスを組織の IP 許可リストに追加してください。ただし、そのアドレスが組織に専用されている場合のみです。共有プロキシ出口範囲は、プロキシベンダーの他の顧客も許可します。

Anthropic は、到着元のアドレスを使用して、組織の IP 許可リストに対してそのホストへの接続をチェックします。プロキシがそのホストのトラフィックを、その許可リストにないアドレスを通じて送信する場合、Chrome の Claude およびブリッジを通じて接続する他の機能は機能しなくなりますが、アプリの残りの部分は機能し続けます。

### 認証と SSO

Team および Enterprise 組織はすべてのユーザーに SSO を要求できます。プランレベルの詳細については[認証](https://code.claude.com/docs/ja/authentication.md)を参照し、[Setting up SSO](https://support.claude.com/en/articles/13132885-setting-up-single-sign-on-sso)で SAML 設定を参照してください。OIDC セットアップは[Claude Enterprise Administrator Guide](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide)で説明されています。

### データ処理

Claude Code はローカルセッションではコードをローカルで処理するか、クラウドセッションでは Anthropic が管理するインフラストラクチャで処理します。組織がそれらを[自己ホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)にルーティングしない限り。クラウドセッション（自己ホスト環境を含む）は、処理のために会話とコードコンテキストを Anthropic の API に送信します。ローカルおよび SSH セッションは、デプロイで設定されている[モデルプロバイダー](#feature-comparison)（デフォルトでは Anthropic の API）に送信します。データ保持、プライバシー、およびコンプライアンスの詳細については、[データ処理](https://code.claude.com/docs/ja/data-usage.md)を参照してください。

### デプロイ

Desktop はエンタープライズデプロイツールを通じて配布できます：

* **macOS**：[Deploy Claude Desktop for macOS](https://support.claude.com/en/articles/12611117-deploy-claude-desktop-for-macos)で説明されているように、モバイルデバイス管理（MDM）ツールを通じて`.pkg`インストーラーをデプロイします
* **Windows**：MSIX パッケージを通じてデプロイします。サイレントインストールを含むエンタープライズデプロイのオプションについては、[Deploy Claude Desktop for Windows](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows)を参照してください。

ファイアウォールで許可リストに登録するドメインについては、上記の[ネットワークアクセス要件](#network-access-requirements)を参照してください。プロキシ設定、カスタム認証局、および LLM ゲートウェイについては、[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md)を参照してください。

完全なエンタープライズ設定リファレンスについては、[エンタープライズ設定ガイド](https://support.claude.com/en/articles/12622667-enterprise-configuration)を参照してください。

#### Windows 仮想デスクトップ（VDI）で Code タブを実行する

Code タブの[ローカル、クラウド、SSH セッション](#environment-configuration)は、Windows 仮想デスクトップ上でネストされた仮想化を必要としません。[Cowork](https://claude.com/docs/cowork/overview)と[WSL セッション](https://code.claude.com/docs/ja/desktop-wsl.md)は、それぞれが仮想デスクトップ内で使用する仮想マシンのために、ネストされた仮想化を必要とします。Desktop 自体は、ネストされた仮想化なしでインストールして起動できます。

Desktop をデプロイするには、ベースイメージに追加し、そのデータを永続化します：

* **ベースイメージ**：管理者権限で[プロビジョニングコマンド](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows)を実行し、MSIX パッケージをイメージに追加します
* **ユーザーデータ**：非永続型の仮想デスクトップでは、各ユーザーの Windows プロファイルを永続化します。移動プロファイルを使用する場合は、プロファイルコンテナーまたは`%LOCALAPPDATA%`を永続化する別のツールを追加してください。移動プロファイルはデフォルトでこのフォルダを除外するためです。使用するツールが`%LOCALAPPDATA%`の下にある次のフォルダをすべて永続化することを確認してください：`Claude-Data`、`Claude-3p`、`Packages\Claude_pzs8sxrjxfjjc`。FSLogix を使用する場合は、[保持される内容](https://claude.com/docs/third-party/claude-desktop/data-storage#virtual-desktops)を確認してください。

これらのフォルダがないと、ユーザーは Windows にサインインするたびに Desktop のデータを失います。たとえば、Claude アカウントに再度サインインし、ローカルセッションと SSH セッションの一覧を失い、自分の SSH 接続を追加し直すことになります。また、Desktop はリモートマシンでまだ実行中の[タスクに再参加する](https://code.claude.com/docs/ja/desktop-ssh.md#continue-a-task-when-you-come-back)こともできません。

仮想デスクトップではなくリモートマシンで Code タブセッションを実行するには、[ローカルセッションをオフにして SSH 接続を配布します](https://code.claude.com/docs/ja/desktop-ssh-admin.md#turn-off-local-sessions-and-distribute-ssh-connections)。

> [!NOTE]
>
> ネストされた仮想化がない場合に Cowork に何が表示されるかについては、[Deploy Claude Desktop for Windows](https://support.claude.com/en/articles/12622703-deploy-claude-desktop-for-windows)を参照してください。

## CLI から移行する場合

Claude Code CLI を既に使用している場合、Desktop はグラフィカルインターフェイスで同じ基盤となるエンジンを実行します。同じマシン上で、同じプロジェクト上でも、両方を同時に実行できます。

CLI と Desktop は、CLAUDE.md ファイルを通じて設定とプロジェクトメモリを共有します。デフォルトでは、コンピューター上の同じリポジトリまたはフォルダで作業する場合、[自動メモリ](https://code.claude.com/docs/ja/memory.md#storage-location)のメモも両方で利用できます。Windows では、[WSL](https://code.claude.com/docs/ja/desktop-wsl.md) セッションのメモは、通常、WSL 外で保存されたメモとは別に保持されます。

### CLI セッションを Desktop に移動する

CLI セッションを Desktop に移動するには、以下のいずれかのサインイン方法で、ターミナルで `/desktop` を実行します：

* **Claude サブスクリプション**：Claude Code はセッションを保存し、デスクトップアプリで開いてから終了します。
* **Claude Console アカウントまたは API キー**：Claude Code は、セッションのコピーや新しいセッションなど、アプリで何を開くかを尋ねます。

`/desktop` コマンドは、macOS、Windows、および WSL 外の [Linux](https://code.claude.com/docs/ja/desktop-linux.md) で動作しますが、以下の制限があります：

* **ARM64 Windows**：Claude Code v2.1.334 以降が必要です。
* **Linux**：Claude Code v2.1.335 以降とグラフィカルデスクトップが必要です。Linux では、Docker 内、SSH 経由、または[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)ではこのコマンドを利用できません。
* **Console アカウントと API キー**：Claude Code v2.1.347 以降が必要です。または、[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオンの場合は v2.1.339 以降が必要です。これらのサインイン方法では、[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)経由ではこのコマンドを利用できません。
* **その他のプロバイダー**：[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)上、または [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッションではこのコマンドを利用できません。

ターミナルセッションを開始せずに現在のディレクトリで Desktop を開くには、シェルで [`claude --desktop`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を実行します。`--desktop` フラグには Claude Code v2.1.285 以降が必要で、`/desktop` コマンドと同じ要件があります。

Claude サブスクリプションでは、既存の CLI セッションを開くこともできます。現在のディレクトリの最新の会話を開くには `--continue` を追加します。

別のセッションの場合は、`/status` が表示する ID を指定して `--resume` を追加します：

```bash theme={null}
claude --desktop --resume <session-id>
```

Claude Code は `Opening session <session-id> in Claude Desktop` を出力し、セッションはアプリで開き、コマンドは終了します。セッション名やトランスクリプトのパスは ID の代わりに機能しません。Claude Code は別のターミナルで開いているセッションや、バックグラウンドで実行中のセッションを移動しません。

Desktop 内から CLI セッションを再開することもできます。`/resume` を使用します。このコマンドはローカルセッションで利用可能で、SSH、WSL、またはクラウドセッションでは利用できません。

Desktop でターミナルセッションを続行するには：

1. ターミナルでセッションを閉じます。
2. Desktop のプロンプトボックスで `/resume` と入力します。Desktop は、このコンピューターで CLI から開始したセッションをリストアップします。タイトル、フォルダ、またはブランチで検索し、各セッションがどこで終了したかをプレビューします。
3. セッションを選択します。アプリで完全な会話とコンテキストとともに続行されます。

Desktop は同じセッションを続行するため、コピーではなく、ターミナルで `claude --resume` を実行すると、その後も見つかります。

> [!TIP]
>
> Desktop と CLI をいつ使用するか：複数のセッションを 1 つのウィンドウで管理したい場合、ペインを並べて配置したい場合、または変更を視覚的に確認したい場合は Desktop を使用します。スクリプト、自動化が必要な場合、またはターミナルワークフローを好む場合は CLI を使用します。

### CLI フラグの同等物

このテーブルは、一般的な CLI フラグの Desktop アプリの同等物を示しています。

| CLI | Desktop の同等物 |
| - | - |
| `--model sonnet` | プロンプトボックスの下の行にあるモデルピッカー |
| `--resume`、`--continue` | サイドバーのセッションをクリックするか、プロンプトボックスで `/resume` と入力して CLI から開始したセッションを選択します |
| `--permission-mode` | [モードセレクタ](#choose-a-permission-mode) |
| `--dangerously-skip-permissions` | Bypass permissions モード。Pro、Max、および Ultra プランでは、**Settings > Code** または **Settings > Claude Code** で「Allow bypass permissions mode」を有効にします。Team および Enterprise プランでは、組織ポリシーで制御されます |
| `--add-dir` | ローカルセッションと SSH セッションでは[セッションにフォルダを追加](#add-folders-to-a-session)し、クラウドセッションでは[複数のリポジトリ](#run-long-running-tasks-in-the-cloud)を選択します |
| `--agent` | 新しいローカルセッションで `@` と入力し、[ユーザーレベルのサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-the-subagent-scope)を選択すると、そのサブエージェントのシステムプロンプトとツール制限でセッション全体を実行します。セッションはモデルピッカーで選択されたモデルで実行されます。 |
| `--allowedTools`、`--disallowedTools` | セッションごとの同等物はありません。[設定ファイル](https://code.claude.com/docs/ja/settings.md)の権限ルールは引き続き適用されます。 |
| `--verbose` | [詳細ビューモード](#switch-view-modes) |
| `--print`、`--output-format` | 利用できません。Desktop は対話的のみです。 |
| `ANTHROPIC_MODEL` 環境変数 | プロンプトボックスの下の行にあるモデルピッカー |
| `MAX_THINKING_TOKENS` 環境変数 | [拡張思考をオフにする](#turn-off-extended-thinking)を参照してください |

### 共有設定

SSH セッションについては、[SSH セッションでプラグイン、MCP サーバー、スキル、フックを使用する](https://code.claude.com/docs/ja/desktop-ssh.md#bring-your-setup-to-the-remote-machine)を参照してください。

ローカルセッションでは、Desktop と CLI は同じ設定ファイルを読み込むため、セットアップが引き継がれます：

* プロジェクト内の **[CLAUDE.md](https://code.claude.com/docs/ja/memory.md)** および `CLAUDE.local.md` ファイルは両方で使用されます
* `~/.claude.json` または `.mcp.json` で設定された **[MCP サーバー](https://code.claude.com/docs/ja/mcp.md)** は両方で機能します
* 設定で定義された **[フック](https://code.claude.com/docs/ja/hooks.md)** および **[スキル](https://code.claude.com/docs/ja/skills.md)** は両方に適用されます
* `~/.claude.json` および `~/.claude/settings.json` の **[設定](https://code.claude.com/docs/ja/settings.md)** は共有されます。`settings.json` の権限ルール、許可されたツール、およびその他の設定は Desktop セッションに適用されます。一部のキーは[コードタブでは異なる動作をします](#claude-code-settings-that-behave-differently-in-the-code-tab)。
* **モデル**：Desktop では、プロンプトボックスの下の行にあるモデルピッカーからモデルを選択します。セッション中にも同じピッカーからモデルを変更できます。

#### Claude Desktop チャットアプリからの MCP サーバー

Desktop アプリは、`claude_desktop_config.json` から MCP サーバーをローカルコードタブセッションに読み込み、`~/.claude.json` および `.mcp.json` のサーバーと並行して実行します。`claude_desktop_config.json` のサーバーは、セッションに[コネクタがない](https://code.claude.com/docs/ja/desktop-wsl.md#check-for-the-terminal-and-connectors)場合を除き、[WSL セッション](https://code.claude.com/docs/ja/desktop-wsl.md)でも読み込まれます。WSL セッションでは、これらのサーバーは Windows 上で実行されます。SSH セッションでは、そのほとんどがリモートマシン上で起動します：[Desktop からのプラグイン、コネクタ、MCP サーバー](https://code.claude.com/docs/ja/desktop-ssh.md#plugins-connectors-and-mcp-servers-from-desktop)を参照してください。

Desktop は、`claude_desktop_config.json` のサーバーの複数のコピーを同時に実行できます。たとえば、チャット用に 1 つ、Cowork とコードタブ用に別の 1 つを実行します。サーバーが固定ポート、ロックファイル、データファイル、またはバックグラウンド同期を使用する場合は、複数のコピーを並行して実行できることを確認してください。

> [!NOTE]
>
> スタンドアロン CLI は `claude_desktop_config.json` から MCP サーバーを読み込みません。macOS と WSL では、`claude mcp add-from-claude-desktop` を実行して、それらのサーバーを `~/.claude.json` にコピーします。[Claude Desktop から MCP サーバーをインポート](https://code.claude.com/docs/ja/mcp.md#import-mcp-servers-from-claude-desktop)を参照して、インポートフローとスコープオプションを確認してください。

### 機能比較

このテーブルは、CLI と Desktop の主要機能を比較しています。CLI フラグの完全なリストについては、[CLI リファレンス](https://code.claude.com/docs/ja/cli-reference.md)を参照してください。

| 機能 | CLI | Desktop |
| - | - | - |
| 権限モード | `dontAsk` を含むすべてのモード | Manual、Accept edits、Plan、および Auto。`dontAsk` は[デフォルトとして設定した場合](#choose-a-permission-mode)に使用できます。Team および Enterprise プランでは、Bypass permissions も表示される場合があります。これらのプランでオフのままにするには、[管理設定](#managed-settings)で `permissions.disableBypassPermissionsMode` を `"disable"` に設定します。Pro、Max、および Ultra プランでは、設定トグルで有効にします |
| [サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md) | Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry | デフォルトで Anthropic の API。ゲートウェイルーティングについては、[Desktop アプリをゲートウェイに接続](https://code.claude.com/docs/ja/llm-gateway-connect.md#desktop-app)を参照してください。Code タブを Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、または自己ホスト型 LLM ゲートウェイで実行するには、[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview)を参照してください。 |
| [MCP サーバー](https://code.claude.com/docs/ja/mcp.md) | `claude mcp add` コマンドまたは `.mcp.json` ファイル | ローカルおよび SSH セッションのコネクタ UI、または[共有設定ファイル](#shared-configuration) |
| [プラグイン](https://code.claude.com/docs/ja/plugins/overview.md) | `/plugin` コマンド | プラグインマネージャー UI |
| @mention ファイル | オートコンプリート付き | オートコンプリート付き（クラウドセッションの最初のメッセージを除く） |
| ファイル添付 | [画像（貼り付けまたはドラッグ）](https://code.claude.com/docs/ja/common-workflows.md#work-with-images) | 画像、PDF |
| セッション分離 | [`--worktree`](https://code.claude.com/docs/ja/cli-reference) フラグ | [独自の worktree でセッションを実行](#run-a-session-in-its-own-worktree) |
| 複数セッション | 別々のターミナル | サイドバータブ |
| 定期的なタスク | Cron ジョブ、CI パイプライン | [スケジュールタスク](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md) |
| コンピューター使用 | macOS で [`/mcp`](https://code.claude.com/docs/ja/computer-use) で有効化 | macOS および Windows で[アプリとスクリーン制御](#let-claude-use-your-computer) |
| iOS シミュレータ | [コンピューター使用](https://code.claude.com/docs/ja/computer-use.md#test-a-simulator-flow)経由でシミュレータを駆動 | [iOS シミュレータペイン](https://code.claude.com/docs/ja/desktop-ios-simulator.md)が自動的に開きます |
| スクリプトと自動化 | [`--print`](https://code.claude.com/docs/ja/cli-reference)、[Agent SDK](https://code.claude.com/docs/ja/headless.md) | 利用できません |

### Desktop で利用できない機能

以下の機能は Desktop では利用できません（記載されている場合を除く）：

* **サードパーティプロバイダー**：Desktop はデフォルトで Anthropic の API に接続します。Desktop をゲートウェイ経由でルーティングするか、Code タブを Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、または自己ホスト型 LLM ゲートウェイで実行するには、[サードパーティプロバイダー行](#feature-comparison)のリンクに従ってください。
* **Linux（ベータ）**：Linux デスクトップアプリではコンピューター使用はまだ利用できません。[Linux 上の Claude Desktop](https://code.claude.com/docs/ja/desktop-linux.md) を参照してください。
* **インラインコード提案**：Desktop はオートコンプリートスタイルのコード補完を提供しません。会話型プロンプトと明示的なコード変更を通じて機能し、Claude の応答後に[次のプロンプトを提案](#accept-a-suggested-prompt)できます。
* **エージェントチーム**：Claude がチームリーダーとして共有タスクリストからチームメイトにタスクを割り当てる調整されたチームは、[CLI](https://code.claude.com/docs/ja/agent-teams.md)で利用可能で、Desktop では利用できません。1 つのセッション内でマルチエージェント作業を行う場合は、Desktop で実行される[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)を使用します。Claude は[他のセッションに直接メッセージを送信して管理](#work-across-sessions)することもできます。
* **Code Mode**：Desktop セッションは、設定でオンにしていても、実験的な [Code Mode](https://code.claude.com/docs/ja/code-mode.md) なしで開始されます。使用するには、ターミナルで CLI を実行してください。
* **ターミナルダイアログコマンド**：ターミナルで対話的パネルを開く組み込みコマンドは、コードタブで異なる動作をします。[設定ファイル](https://code.claude.com/docs/ja/settings.md)を直接編集して権限ルールと設定を管理するか、スタンドアロン CLI からコマンドを実行します。
  * `/config` は **Settings > Code** または **Settings > Claude Code** を開きます。
  * `/ide` など、その他の一部のコマンドは `isn't available in this environment` と応答します。

## トラブルシューティング

以下のセクションでは、デスクトップアプリに固有の問題について説明します。チャットに表示される`API Error: 500`、`529 Overloaded`、`429`、または`Prompt is too long`などのランタイム API エラーについては、[エラーリファレンス](https://code.claude.com/docs/ja/errors.md)を参照してください。

SSH 接続またはセッションが失敗する場合は、[SSH セッションのトラブルシューティング](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md)を参照してください。

### バージョンを確認する

実行しているデスクトップアプリのバージョンを確認するには、次の手順を実行します。

* **macOS**：メニューバーの**Claude**をクリックしてから、**About Claude**をクリック
* **Windows**：**Help**をクリックしてから、**About Claude**をクリック

バージョン番号をクリックしてクリップボードにコピーします。

更新するには、macOS では **Claude > Check for Updates…**、Windows では **Help > Check for Updates…** を選択します。Microsoft Store からインストールした場合は、Store で更新してください。組織が[自動更新をオフにしている](#device-management-policies)場合、**Check for Updates…** は非表示になるため、管理者に更新を依頼してください。

Claude Desktop v4.29.0 以降で新しいバージョンをより早く入手するには、**Release channel** を **Latest** に設定します。**Settings > This computer > System** に移動するか、メニューに **This computer** が表示されない場合は **Settings > Desktop app** に移動します。この設定を利用できる場所と、**Stable** に戻したときに想定される動作については、[リリースチャネルを選択する](https://support.claude.com/en/articles/10065433-install-claude-desktop#h_ac219b3bde)を参照してください。

#### Code タブの Claude Code バージョン

セッションで実行されている Claude Code のバージョンを確認するには、**Code** タブのローカルセッションで `/status` と入力し、**Claude Code** 行を確認します。この行には `2.1.286` のようなバージョンが表示されます。

ローカルセッション用に新しいバージョンを取得するには、[Desktop を更新](#check-your-version)してから、新しいセッションを開始します。

ローカルセッションでは、**Code** タブは独自の Claude Code のコピーを実行し、そのコピーには独自のバージョン番号があります。デスクトップアプリがそのコピーをダウンロードして更新するため、ターミナルの `claude` コマンドとはバージョンが異なる場合があり、一方を更新してももう一方は更新されません。

### 使用しているレイアウトを確認する

新しいセッションで[環境](#start-a-session)がプロンプトボックスの下ではなく上に表示される場合は、以前のレイアウトを使用しています。[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)で環境をプロンプトボックスの下に移動するには、セッションの実行場所に応じたバージョンに [Desktop を更新](#check-your-version)してください：

* **コンピューター上**：v3.1623.0 以降
* **組織のインフラストラクチャ上**：管理者から入手する v4.29.0 以降。セッションがどこで実行されているかわからない場合は、管理者に確認してください。

以前のレイアウトでは、プロンプトボックスの上で環境と、必要に応じてプロジェクトフォルダまたはリポジトリを選択し、その下の行で権限モードとモデルを選択します。以前のレイアウトには[セッション詳細パネル](#see-session-details)と[保存済みのローカル環境および SSH 環境](#create-a-saved-environment)がありません。

### Code タブの 403 または認証エラー

`Sign in again to continue` というタイトルのカードについては、[再度サインインを求められた場合の対処方法](https://code.claude.com/docs/ja/errors.md#claude-code-needs-a-recent-sign-in)を参照してください。

Code タブを使用するときに`Error 403: Forbidden`またはその他の認証エラーが表示される場合：

1. アプリメニューからサインアウトして再度サインインします。これが最も一般的な修正です。
2. アクティブな有料サブスクリプション（Pro、Max、Ultra、Team、または Enterprise）があることを確認します。
3. CLI は機能するが Desktop は機能しない場合、デスクトップアプリを完全に終了し（ウィンドウを閉じるだけではなく）、再度開いてサインインします。
4. インターネット接続とプロキシ設定を確認します。

### 起動時に空白または停止画面

アプリが開いても空白または応答しない画面が表示される場合：

1. アプリを再起動します。
2. 更新を確認し、更新の準備ができたら再起動します：
   * **macOS**：メニューバーで **Claude > Check for Updates…** を選択します
   * **Windows**：**Alt** キーを押し、メニューで **Help > Check for Updates…** を選択します。Microsoft Store からアプリをインストールした場合は、Microsoft Store から更新します
   * **Linux**：[apt で更新](https://code.claude.com/docs/ja/desktop-linux.md#update)します
3. マネージドネットワーク上では、ファイアウォールが[ネットワークアクセス要件](#network-access-requirements)の CDN ホストを許可していることを確認します。
4. Windows では、**Windows Logs → Application**の Event Viewer でクラッシュログを確認します。

### 「Failed to load session」

`Failed to load session`が表示される場合、選択したフォルダが存在しなくなった可能性があります。Git リポジトリがインストールされていない Git LFS を必要とする可能性があります。またはファイル権限がアクセスを防ぐ可能性があります。別のフォルダを選択するか、アプリを再起動してみてください。

### Claude Code が「newer than the maximum version allowed by your organization」と表示される

デスクトップアプリの[独自の Claude Code のコピー](#claude-code-version-in-the-code-tab)が、組織が [`requiredMaximumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredmaximumversion) で設定した上限より新しい場合、ローカルセッションは失敗し、エラーの詳細にこのメッセージが表示されます。上限をメッセージに記載されている Claude Code のバージョン以上に引き上げるか、上限を削除するよう管理者に依頼してください。

### セッションがインストール済みツールを見つけられない

Claude が`npm`、`node`、またはその他の CLI コマンドなどのツールを見つけられない場合、ツールが通常のターミナルで機能することを確認し、シェルプロファイルが PATH を正しく設定していることを確認し、デスクトップアプリを再起動して環境変数を再度読み込みます。

### Git および Git LFS エラー

独自の worktree で実行されるセッションには Git が必要です。「Git is required」が表示される場合、[Git](https://git-scm.com/downloads)をインストールするか、Windows では[Git for Windows](https://git-scm.com/downloads/win)をインストールして、もう一度試してください。Windows では、1.49585.0 より前の Claude Desktop バージョンはローカルセッションを開始する前に Git を要求していました。そのプロンプトが表示され、worktrees を使用していない場合は、アプリを更新してください。

「Git LFS is required by this repository but is not installed」が表示される場合、[git-lfs.com](https://git-lfs.com/)から Git LFS をインストールし、`git lfs install`を実行してアプリを再起動します。

### Windows で MCP サーバーが機能しない

MCP サーバートグルが応答しない場合、または Windows でサーバーが接続に失敗する場合、サーバーが設定で正しく設定されていることを確認し、アプリを再起動し、Task Manager でサーバープロセスが実行されていることを確認し、接続エラーについてサーバーログを確認します。

### アプリが終了しない

* **macOS**：Cmd+Q を押します。アプリが応答しない場合、Cmd+Option+Esc で Force Quit を使用し、Claude を選択して Force Quit をクリックします。
* **Windows**：Ctrl+Shift+Esc で Task Manager を使用して Claude プロセスを終了します。

### Windows 固有の問題

* **インストール後に PATH が更新されない**：新しいターミナルウィンドウを開きます。PATH の更新は新しいターミナルセッションにのみ適用されます。
* **同時インストールエラー**：別のインストールが進行中であるというエラーが表示されるが、実際には進行中でない場合、インストーラーを管理者として実行してみてください。

### CLI で開くときに「Branch doesn't exist yet」

クラウドセッションはローカルマシンに存在しないブランチを作成できます。セッション内のブランチ名をクリックして **Copy branch name** を選択してから、ローカルでフェッチします：

```bash theme={null}
git fetch origin <branch-name>
git checkout <branch-name>
```

### まだ立ち往生していますか？

* デスクトップアプリで Help → Get Support を開くか、[Claude サポートセンター](https://support.claude.com/)に直接アクセスします
* スタンドアロン`claude` CLI でも再現される問題については、[GitHub Issues](https://github.com/anthropics/claude-code/issues)でバグを検索またはファイルします

問題を報告するときは、デスクトップアプリのバージョン、オペレーティングシステム、正確なエラーメッセージ、および関連ログを含めます。ログを zip ファイルとして保存するには、**Help > Troubleshooting** を開き、**Show Logs** で始まる項目を選択します。ログの抜粋を公開イシューに投稿する前に内容を確認してください。環境内のファイルパスやその他の詳細が含まれる可能性があります。
