> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# VS Code で Claude Code を使用する

> Claude Code 拡張機能を VS Code にインストールして設定します。インラインの差分表示、@-メンション、プラン確認、キーボードショートカットを使用した AI コーディング支援を取得します。

![VS Code エディタの右側に Claude Code 拡張機能パネルが開いており、Claude との会話が表示されている](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-extension-interface.jpg?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=fdfd3aa45138ec91397478cf79199b35)

VS Code 拡張機能は、Claude Code 用のネイティブグラフィカルインターフェースを提供し、IDE に直接統合されています。これは VS Code で Claude Code を使用する推奨方法です。

この拡張機能を使用すると、次のことができます。

* Claude のプランを受け入れる前に確認および編集する
* 編集が行われるときに自動的に受け入れる
* 選択範囲から特定の行範囲を指定してファイルを @-メンションする
* 会話履歴にアクセスする
* 複数の会話を別々のタブまたはウィンドウで開く

## 前提条件

インストール前に、以下があることを確認してください。

* VS Code 1.94.0 以上
* Anthropic アカウント：任意の有料 Claude サブスクリプション（Pro、Max、Ultra、Team、または Enterprise）または Claude Console アカウントが機能し、API キーは不要です。拡張機能を初めて開くときに、このアカウントで[サインイン](https://code.claude.com/docs/ja/authentication.md#log-in-to-claude-code)します。Amazon Bedrock や Google Cloud の Agent Platform などのプロバイダーについては、[サードパーティプロバイダーを使用する](#use-third-party-providers)を参照してください。Claude apps ゲートウェイについては、[Claude apps ゲートウェイにサインインする](#sign-in-to-a-claude-apps-gateway)を参照してください。

> [!TIP]
>
> 拡張機能には、チャットパネル用の CLI（コマンドラインインターフェース）の独自コピーが含まれています。VS Code の統合ターミナルで `claude` を実行するには、[スタンドアロン CLI インストール](https://code.claude.com/docs/ja/setup.md)も必要です。詳細については、[VS Code 拡張機能と Claude Code CLI](#vs-code-extension-vs-claude-code-cli)を参照してください。

## 拡張機能をインストールする

使用している IDE のリンクをクリックすると、直接インストールできます。

* [VS Code 用にインストール](vscode:extension/anthropic.claude-code)
* [Cursor 用にインストール](cursor:extension/anthropic.claude-code)

または、VS Code で `Cmd+Shift+X`（Mac）または `Ctrl+Shift+X`（Windows/Linux）を押して拡張機能ビューを開き、「Claude Code」を検索して **Install** をクリックします。

> [!NOTE]
>
> 拡張機能のマーケットプレイスはサードパーティのソフトウェアであり、Anthropic はこれを推奨、保守、監査していません。Anthropic は、Visual Studio Marketplace と Open VSX Registry に拡張機能を公開申請しています。

拡張機能のバージョン番号は、同梱されている Claude Code のバージョンです。たとえば、Claude Code v2.1.286 以降を必要とする機能には、拡張機能のバージョン 2.1.286 以降が必要です。拡張機能のバージョンは拡張機能ビューに表示されます。

Claude Code は、ほかのエディタやコンテナでも動作します。

* **その他の VS Code フォーク**：この拡張機能は Devin Desktop や Kiro などのフォークにもインストールできます。エディタの拡張機能ビューで「Claude Code」を検索するか、[Open VSX Registry](https://open-vsx.org/extension/Anthropic/claude-code) からインストールしてください。
* **拡張機能をインストールできないエディタ**：代わりに [CLI をインストール](https://code.claude.com/docs/ja/quickstart.md)し、エディタの統合ターミナルで `claude` を実行してください。CLI はどのターミナルでも動作します。
* **開発コンテナ**：開発コンテナ内で Claude Code を実行するには、[開発コンテナ](https://code.claude.com/docs/ja/devcontainer.md)を参照してください。

> [!NOTE]
>
> インストール後に拡張機能が表示されない場合は、VS Code を再起動するか、コマンドパレットから「Developer: Reload Window」を実行してください。

## はじめに

VS Code で Claude との最初の会話を始めるには、次の手順に従います。

**1. Claude Code パネルを開く**

ファイルを開き、エディターの右上隅にある**エディターツールバー**の Spark アイコンをクリックします。

![エディターツールバーに Spark アイコンが表示されている VS Code エディター](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-editor-icon.png?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=ba48a59d51bace601160154f5ad9c43f)

**2. サインインする**

表示された画面でサインイン方法を選択し、ブラウザーで認可を完了してください。

[API キーを作成せずに](https://code.claude.com/docs/ja/authentication.md#sign-in-without-an-api-key) Console アカウントを使用するには、画面に **Anthropic Console (no API key)** ボタンが表示されている場合はそれを選択します。Claude Code v2.1.324 以降が必要です。

**3. プロンプトを送信する**

質問したいコードを選択すると、Claude は自動的にそれを認識します。次に、プロンプトボックスに質問やタスクを入力し、`Enter` を押します。

次の例では、選択した 2 行について、プロンプト内でそれらの行を [@メンション](#automatic-context-from-your-selection-and-open-file)して質問しています。

![Python ファイルの 2〜3 行目が選択された VS Code エディターと、@メンション参照を使ってそれらの行について質問している Claude Code パネル](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-send-prompt.png?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=410d911568fce446c3efffbbbbd4ca4b)

**4. 変更を確認する**

プロンプトボックスの下部に表示されている[権限モード](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in)を確認してください。

* **Auto または Accept edits**：Claude はワークスペース内の[ほとんどのファイル](https://code.claude.com/docs/ja/permission-modes.md#protected-paths)を確認なしで編集します。
* **Manual**：Claude は[提案された編集の差分](#review-a-proposed-edit)を表示し、権限を求めます。承認、拒否、または代わりに何をすべきかを Claude に伝えることができます。

  ![Claude が提案した変更の差分と、編集を行うかどうかを尋ねる権限プロンプトを表示している VS Code](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-edits.png?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=70102e023e5eff2f5279574f9d18f2fc)

コマンドパレットから **Claude Code: Open Walkthrough** を実行すると、基本操作のガイド付きツアーを利用できます。パネルに **Learn Claude Code** チェックリストが表示されている場合は、項目の **Show me** をクリックして試してみてください。閉じたチェックリストを再表示するには、VS Code の設定の **Extensions > Claude Code** で **Hide Onboarding** のチェックを外します。

Claude に依頼できることのアイデアについては、[一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md)を参照してください。

### Claude Code を開くその他の方法

ファイルを開いているかどうかにかかわらず、VS Code の次の場所から Claude Code を開くこともできます。

* **Activity Bar**：左サイドバーの Spark アイコンをクリックすると、セッション一覧が開きます。任意のセッションをクリックすると[優先する場所](#extension-settings)で開きます。新しいセッションを開始することもできます。
* **Command Palette**：`Cmd+Shift+P`（Mac）または `Ctrl+Shift+P`（Windows/Linux）を押し、「Claude Code」と入力して、**Open in New Tab** などのオプションを選択します。
* **Status Bar**：ウィンドウ右下の **Claude Code** をクリックします。

![Python ファイルが開かれ、下部の Status Bar の右端付近に Claude Code が表示されている VS Code ウィンドウ](https://mintcdn.com/claude-code/ZM_Xdmq21rwEcTze/images/vs-code-status-bar.png?fit=max\&auto=format\&n=ZM_Xdmq21rwEcTze\&q=85\&s=5ded3bac4d28ab565abafedfa08d7189)

### 提案された編集を確認する

Claude がファイルの編集の権限を求めたとき、承認する前に差分内で編集内容を変更したり、一部を拒否したりできます。

* **提案内容を編集する**：差分ビューで直接入力します。編集を承認すると、内容を変更したことが Claude に伝えられます。
* **1 つの変更ずつ確認する**：差分内の変更の下にある **Accept this change** ボタンと **Reject this change** ボタンを使用します。変更を拒否すると提案内容からその変更が元に戻され、承認するとその変更は確認済みとしてマークされます。Claude Code v2.1.275 以降が必要です。

変更ごとの操作は、エディターのコンテキストメニューとコマンドパレットからも、**Claude Code: Accept Change at Cursor** および **Claude Code: Reject Change at Cursor** として実行できます。100 を超える変更を含む差分は、変更ごとのボタンなしで開かれます。

確認を完了するには、権限プロンプトで **Yes** を選択して変更を反映した編集を適用するか、**No** を選択して編集全体を拒否します。

## プロンプトボックスを使用する

プロンプトボックスには次の機能があります。

* **権限モード**: プロンプトボックス下部のモードインジケーターをクリックすると、権限モードを切り替えられます。Claude Code v2.1.283 以降では Auto が組み込みの開始時の権限モードです。それより前のバージョンでは、Pro、Max、Ultra、Team プランでのみ Auto が開始時の権限モードになります。何によって変わるか、およびインジケーターで選択できるすべての権限モードについては、[拡張機能が開始時の権限モードを選択する仕組み](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を参照してください。
  * **Auto**: ユーザーに確認する代わりに、分類器がほとんどのアクションをレビューします。レビューおよびブロックされる内容については、[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を参照してください。
  * **Manual**: Claude はファイルの編集やほとんどのシェルコマンドの前に権限を求めます。
  * **Plan**: Claude は実行する内容を説明し、変更を加える前に承認を待ちます。VS Code はプランを完全な Markdown ドキュメントとして自動的に開き、Claude が作業を始める前にインラインコメントを追加してフィードバックを伝えられます。

    プロンプトボックスに `/plan` と入力することもできます。Claude Code v2.1.280 以降が必要です。

    * `/plan`: plan モードに切り替えます。すでに plan モードの場合は、現在のプランを表示します。
    * `/plan fix the auth bug` のようにタスクを付けた `/plan`: plan モードに切り替え、そのタスクの計画を開始します。
    * `/plan open`: すでに plan モードの場合、エディターでプランファイルを開きます。
  * **Accept edits**: Claude はワークスペース内の[ほとんどのファイル](https://code.claude.com/docs/ja/permission-modes.md#protected-paths)を確認せずに編集します。
* **モデル**: コマンドメニューから **Switch model** を選択すると、セッションの途中でモデルを変更できます。プロンプトボックス下部のモデル名をクリックしても、同じピッカーを開けます。Claude Code v2.1.284 以降では、プロンプトボックスに `/model` のみを入力してもピッカーが開きます。

  現在のモデルが [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)をサポートしている場合、ピッカーには **Effort** 行も表示され、モデル名ボタンには選択したレベルが表示されます。`max` 以外のレベルを選択すると、Claude Code はそれを現在のモデルのデフォルトとして、ユーザー設定の [`modelSettings`](https://code.claude.com/docs/ja/settings-reference#modelsettings) に保存します。`max` は現在のセッションにのみ適用されます。モデル名ボタンと **Effort** 行には Claude Code v2.1.257 以降が必要です。

  [動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)が有効で、現在のモデルがそれをサポートしている場合、**Effort** 行の下に **Ultracode** スイッチが表示されます。これをオンにすると、Claude はこのセッションの実質的なタスクごとに、選択した effort レベルで[ワークフロー](https://code.claude.com/docs/ja/workflows.md#let-claude-decide-with-ultracode)を計画します。オンの間、モデル名ボタンにはレベルの後に `· Ultracode` と表示されます。このスイッチには Claude Code v2.1.284 以降が必要です。
* **コマンドメニュー**: `/` をクリックするか `/` と入力すると、コマンドメニューが開きます。ファイルの添付やモデルの切り替えなどのオプションがあります。

  Customize セクションには、MCP サーバー、コマンド、出力スタイル、フック、メモリ、指示、権限、プラグインなどの項目があります。ターミナルアイコンの付いた項目は統合ターミナルで開きます。

  * `/usage` や [`/remote-control`](https://code.claude.com/docs/ja/remote-control) などのコマンドを一覧するには、Customize セクションで **Slash commands** を選択します。フィルターボックス付きのダイアログにコマンドが一覧表示されます。いずれかを選ぶと実行されます。プロンプトボックスに `/` と入力した場合も、引き続きインラインでコマンドが候補表示されます。Claude Code v2.1.257 以降が必要です。

    `/skills` と入力してもこのダイアログが開きます。各[スキル](https://code.claude.com/docs/ja/skills.md)の行には、**On** や **Name only** などの[表示設定](https://code.claude.com/docs/ja/skills.md#override-skill-visibility-from-settings)が表示されます。表示設定をクリックすると変更できます。ただし、プラグインのスキルなど **locked** と表示された行は変更できません。`/skills` ショートカットと表示設定のコントロールには Claude Code v2.1.280 以降が必要です。
  * Customize セクションで **Output styles** を選択すると、カスタムスタイルを含む[出力スタイル](https://code.claude.com/docs/ja/output-styles.md)を選択できます。Claude Code v2.1.257 以降が必要です。

    代わりにカスタムスタイルを作成するには、**Output styles** メニューから **Build a custom style** を選択します。Claude Code がプロジェクトレベルまたはユーザーレベルで[スタイルファイル](https://code.claude.com/docs/ja/output-styles.md#create-a-custom-output-style)を作成します。Claude Code v2.1.261 以降が必要です。
  * Customize セクションで **Hooks** を選択すると、セッションで読み込まれている[フック](https://code.claude.com/docs/ja/hooks.md)をイベントごとにグループ化して表示できます。ユーザー、プロジェクト、ローカルの設定ファイルに保存されているフックは追加、編集、削除できます。管理設定やプラグインなど、その他のソースからのフックは読み取り専用です。Claude Code v2.1.269 以降が必要です。
  * Customize セクションで **Permissions** を選択すると、セッションの[権限ルール](https://code.claude.com/docs/ja/permissions.md)を Allow、Ask、Deny に分けて表示できます。ユーザー、プロジェクト、ローカルの設定にルールを追加したり、そこに保存されているルールを削除したりできます。管理設定や、このセッションのみを対象とした承認など、その他のソースからのルールは読み取り専用です。Claude Code v2.1.269 以降が必要です。
  * Customize セクションで **Memory** を選択すると、[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)のオン/オフを切り替えられます。オンの間は、Claude が保存したメモリを参照したり、それらを保存しているフォルダーをファイルマネージャーで表示したりすることもできます。Claude Code v2.1.274 以降が必要です。

    保存されたメモリをクリックするとダイアログで内容を読むことができ、そこでテキストの編集、メモリの削除、エディターでのファイルのオープンが行えます。ダイアログでのメモリの表示、編集、削除には Claude Code v2.1.275 以降が必要です。
  * Customize セクションで **Instructions** を選択すると、Claude が読み込む [CLAUDE.md ファイル](https://code.claude.com/docs/ja/memory.md#claude-md-files)を編集できます。ファイルを選ぶとエディターで開きます。ファイルがまだ存在しない場合は、Claude Code が先に作成します。Claude Code v2.1.274 以降が必要です。
  * コマンドメニューで **Status** を選択するか `/status` と入力すると、セッションの Claude Code のバージョン、アカウント、モデル、MCP サーバーの詳細を確認できます。Claude Code v2.1.280 以降が必要です。
  * Customize セクションで **Sandbox** を選択するか `/sandbox` と入力すると、Claude の Bash コマンドが[サンドボックス内](https://code.claude.com/docs/ja/sandboxing.md)で実行されるかどうかを確認できます。そこでサンドボックスモードを切り替えたり、[除外コマンド](https://code.claude.com/docs/ja/settings-reference.md#sandbox-excludedcommands)を追加したりできます。Claude Code v2.1.280 以降が必要です。
  * コマンドメニューで **Claude in Chrome** を選択するか `/chrome` と入力すると、[Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) の接続を確認および管理できます。いずれも claude.ai アカウントでのサインインが必要です。Claude Code v2.1.280 以降が必要です。
  * コマンドメニューで **Export session** を選択するか `/export` と入力すると、会話をプレーンテキストとしてコピーしたり、ファイルに保存したりできます。`/export notes.txt` のようにファイル名を付けると、ダイアログを省略してファイルの保存先を選択できます。Claude Code v2.1.280 以降が必要です。
  * Settings セクションには **Enable Remote Control for all sessions** があり、[`remoteControlAtStartup`](https://code.claude.com/docs/ja/settings-reference#remotecontrolatstartup) を設定して、[新しい対話型セッションが自動的に Remote Control に接続するか](https://code.claude.com/docs/ja/remote-control.md#enable-remote-control-for-all-sessions)どうかを制御します。Claude Code v2.1.203 以降が必要です。

    VS Code ウィンドウでこのトグルをオンまたはオフにすると、その変更は以降に開始するセッションだけに限定されません。その VS Code ウィンドウですでに開いているセッションにも適用されます。オフにすると、開いているセッションは切断されます。Claude Code v2.1.261 以降では、この変更は他の VS Code ウィンドウで開いているセッションにも反映されます。
  * Settings セクションには **Focus view** もあり、ツール呼び出し、ツールの結果、思考を展開可能な行の中に隠し、ユーザーのプロンプトと Claude の応答だけを表示します。そこで切り替えるか、`Ctrl+Option+F`（Mac）/ `Ctrl+Alt+F`（Windows/Linux）を使うか、コマンドパレットから **Claude Code: Toggle Focus View** を実行して切り替えます。変更は開いているすべてのセッションに適用され、セッションをまたいで保持されます。Claude Code v2.1.221 以降が必要です。

    Claude の最新の To-Do リストは表示されたままになり、Claude からの保留中の質問が対象としているテキストも表示されたままになります。これには Claude Code v2.1.225 以降が必要です。Claude が[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)を実行している間は、それらを開始したツール呼び出しグループの下に、最新のアクティビティを示すライブ進捗行が表示されます。これには Claude Code v2.1.269 以降が必要です。
  * Anthropic アカウントからサインアウトするには、コマンドメニューで **Sign out** を選択するか、`/logout` と入力します。[サードパーティプロバイダー](#use-third-party-providers)を使用している場合、メニューにはどちらも表示されません。Claude Code v2.1.277 以降が必要です。
  * バグを報告するには、メニュー下部の **Report a problem** をクリックするか、`/bug` または `/feedback` と入力します。任意で説明を付けると、それがレポートにあらかじめ入力されます。ファーストパーティ接続で Anthropic にサインインしている状態でレポートを送信すると、Claude Code はそれを Anthropic に送信します。Claude Code v2.1.229 以降が必要です。

    サードパーティプロバイダーを使用している場合や Anthropic の認証情報がない場合は、何も送信されません。そのことは、入力を始める前にダイアログに表示されます。送信すると、既知の API キーやトークンのパターンを伏せた上で、レポートが [`~/.claude/feedback-bundles/` 配下のローカルアーカイブ](https://code.claude.com/docs/ja/data-usage#telemetry-services)として保存されます。レポートをコンピューターに保存するには Claude Code v2.1.284 以降が必要です。

    レポートが保存されると、確認メッセージにファイル名が表示され、**Show folder** ボタンが含まれます。そのファイルを Anthropic のアカウント担当者に送るか、サポートリクエストに添付してください。

    組織のポリシーで製品フィードバックがオフになっている場合、メニューに **Report a problem** は表示されず、`/bug` と `/feedback` はレポートを開く代わりに `Feedback is turned off by your organization's policy or this environment's settings.` という通知を表示します。Claude Code v2.1.284 以降では、`DISABLE_FEEDBACK_COMMAND` または `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 環境変数を設定した場合もフィードバックがオフになり、レポートを開こうとするとその通知が表示されます。
* **サイドクエスチョン**: `/btw` に続けて質問を入力すると、[会話に追加せずに](https://code.claude.com/docs/ja/interactive-mode.md#side-questions-with-%2Fbtw)セッションについて質問できます。回答はチャットの横のパネルに開き、そこでフォローアップの質問ができます。Claude Code v2.1.227 以降が必要です。

  このスレッドはウィンドウを再読み込みしても保持されます。Claude Code は最新の 20 件のやり取りを保持し、Claude Code が[保持期間を安全に判断できる](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)限り、保存されたスレッドを [`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) のスケジュールに従って期限切れにします。スレッドを消去するには、パネルのゴミ箱アイコンをクリックします。
* **応答をコピーする**: 応答にカーソルを合わせて **Copy response** をクリックするとクリップボードにコピーされます。また、`/copy` と入力すると最新の応答をコピーできます。`/copy 2` は最後から 2 番目の応答をコピーします。Claude Code v2.1.277 以降が必要です。
* **ブックマーク**: 応答にカーソルを合わせて **Bookmark response** をクリックすると保存されます。保存済みの応答で **Remove bookmark** をクリックすると削除されます。

  保存した応答を確認するには、Bookmarks パネルを開きます。Claude Code パネル上部のブックマークアイコンをクリックするか、コマンドメニューで **Bookmarks** を選択するか、`/bookmarks` と入力します。Claude Code v2.1.286 以降が必要です。
* **Claude から送られたファイル**: セッションが [Remote Control](https://code.claude.com/docs/ja/remote-control.md#start-a-remote-control-session) に接続されていて、Claude が [`SendUserFile` ツール](https://code.claude.com/docs/ja/tools-reference)でファイルを送った場合、会話には **Sent report.md, chart.png** のような行が表示されます。ファイル名をクリックするとエディターで開きます。この行は Focus view でも表示されたままになります。Claude Code v2.1.295 以降が必要です。

  パスがネットワークホストを指しているファイルは、`\\server\share\report.md` のようにクリックできない完全なパスとして表示されます。そのファイルを開くとそのホストに接続することになり、Windows では [Windows の認証情報がそのホストに送信される可能性がある](https://code.claude.com/docs/ja/permissions.md#read-only-commands)ため、Claude Code はそのファイルをリンクにしません。
* **コンテキストインジケーター**: 使用量が [`contextUsageThreshold`](#extension-settings)（デフォルトは 50%）を超えると、プロンプトボックスには Claude のコンテキストウィンドウをどれだけ使用しているかが表示されます。Claude は必要に応じて自動的に圧縮しますが、`/compact` を手動で実行することもできます。
* **プロンプトキャッシュの時計**: プロンプトボックス内の時計アイコンは、会話の[プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md)の有効期限が切れるまでの残り時間を推定して表示します。キャッシュの 5 分または 1 時間の[有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)からカウントダウンし、キャッシュを使用する応答があるたびにカウントダウンがリセットされます。コンテキスト圧縮を除き、[キャッシュを無効化するアクション](https://code.claude.com/docs/ja/prompt-caching.md#actions-that-invalidate-the-cache)では時計はリセットされません。
  * [**New Look** 設定](#turn-the-new-look-on-or-off)がオフの場合、カウントダウン中のアイコンには **12m** のように残りの分数が表示されます。
  * **New Look** 設定がオンの場合、カウントダウン中はアイコンが非表示になるため、残りの分数を確認するにはプロンプトボックス内のモデル名にカーソルを合わせます。モデル、effort レベル、思考、または fast mode を変更した後もカウントダウンは続きますが、次の応答まで分数は表示されません。
  * カウントダウンが終わったとき、または会話が[圧縮](https://code.claude.com/docs/ja/prompt-caching.md#compacting-the-conversation)された直後は、次の応答までアイコンが分数なしで表示されます。カウントダウン後はキャッシュが期限切れになっている可能性が高いため、キャッシュが再構築される間、次のメッセージへの応答は遅く、コストも高くなる可能性があります。5 分の有効期間がメッセージの間に何度も切れてしまう場合は、[TTL を自分で選択する](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself)を参照してください。
* **エージェントマップ**: 会話に[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)が含まれている場合、プロンプトボックス下部に **2 agents** のようなエージェント数が表示されます。そのドットは、いずれかのサブエージェントが作業中か、ユーザーの権限を待っているかを示します。

  エージェント数をクリックするとエージェントマップが開き、会話のサブエージェントがメインエージェントの下にツリーとして描画され、それぞれのステータス、経過時間、トークン数が表示されます。サブエージェントをクリックすると、そのプロンプトとツール呼び出しを確認したり、読み取り専用のトランスクリプトを開いたり、実行中のサブエージェントを停止したりできます。Claude Code v2.1.269 以降が必要です。

  マップには、エージェントの下にセッションのその他の[バックグラウンドタスク](https://code.claude.com/docs/ja/tools-reference.md#background-commands)（バックグラウンドのシェルコマンドや[モニター](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool)など）も一覧表示されます。行をクリックするとタスクのカードが開き、そこで停止できます。

  Claude がバックグラウンドシェルを開始したもののサブエージェントがない場合など、エージェント数が表示されていないときにマップを開くには、プロンプトボックスに `/tasks` または `/workflows` と入力します。マップ内のバックグラウンドタスクと、入力による `/tasks` には Claude Code v2.1.277 以降が必要です。入力による `/workflows` には Claude Code v2.1.330 以降が必要です。

  Claude Code v2.1.286 以降では、Claude を停止すると、現在のターンが終了します。バックグラウンドエージェントは、完了するか、マップから停止するまで実行を続けます。
* **拡張思考**: 複雑な問題について Claude がより多くの時間をかけて推論できるようにします。オフにしたり再びオンにしたりするには、コマンドメニュー（`/`）の Model セクションにある **Thinking** スイッチを使用します。[思考をオフにできない](https://code.claude.com/docs/ja/model-config.md#extended-thinking)モデルでは、メニューに **Thinking** スイッチはなく、思考はオンのままになります。

  `Thought for 12s` のようなラベルだけが表示される思考ブロックにはテキストがなく、クリックしても開きません。思考の要約を表示するには、`~/.claude/settings.json` で [`showThinkingSummaries`](https://code.claude.com/docs/ja/settings-reference#showthinkingsummaries) を `true` に設定し、コマンドパレットから **Developer: Reload Window** を実行します。

  既存の思考ブロックは空のままです。再読み込み後の応答では、ブロックをクリックするか、`Ctrl+O` を押してすべてを展開します。
* **複数行入力**: `Shift+Enter` を押すと、送信せずに改行を追加できます。これは質問ダイアログの「Other」自由記述入力でも機能します。

### 提案されたプロンプトを使用する、またはオフにする

Claude が応答した後、パネルには次のプロンプトの提案が、空のプロンプトボックス内にグレーの斜体テキストとして表示されることがあります。各提案は[短いバックグラウンドリクエスト](https://code.claude.com/docs/ja/interactive-mode.md#prompt-suggestions)を使用し、これはプランの使用制限または API コストにカウントされます。

* **提案を使用する**: `Tab` を押して編集可能なテキストに変換してから送信します。受け入れる前に `Enter` を押しても、提案は送信されません。
* **独自のプロンプトを書く**: 入力を始めると、提案は非表示になります。

提案をオフにするには、`~/.claude/settings.json` で [`promptSuggestionEnabled`](https://code.claude.com/docs/ja/settings-reference#promptsuggestionenabled) を `false` に設定します。新しい会話では提案が表示されなくなり、開いている会話ではコマンドパレットから **Developer: Reload Window** を実行した後に表示されなくなります。[`CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION`](https://code.claude.com/docs/ja/env-vars) を `true` に設定している場合は、設定した場所で `false` に変更してください。変更しないと、提案は引き続き表示されます。

### ファイルとフォルダーを参照する

@メンションを使用すると、特定のファイルやフォルダーに関するコンテキストを Claude に与えられます。`@` に続けてファイル名やフォルダー名を入力すると、Claude はその内容を読み込み、それについての質問に答えたり、変更を加えたりできます。Claude Code はあいまい一致をサポートしているため、名前の一部を入力するだけで目的のものを見つけられます。

```text wrap theme={null}
Explain the logic in @auth (fuzzy matches auth.js, AuthService.ts, etc.)
What's in @src/components/ (include a trailing slash for folders)
```

エクスプローラーからファイルやフォルダーを @メンションするには、それらを右クリックして **Claude Code: Add to Chat** を選択します。Claude Code v2.1.327 以降が必要です。

### PDF の特定のページを読む

大きな PDF の場合は、ファイル全体ではなく特定のページを読むよう Claude に依頼できます。単一のページ、1～10 ページのような範囲、3 ページ以降のような終わりを指定しない範囲を指定できます。特定のページを読むには、Claude Code を実行しているマシンに [poppler-utils](https://code.claude.com/docs/ja/tools-reference.md#read-tool-behavior) が必要です。

### プロンプトにターミナル出力を含める

`@terminal:name`（`name` はターミナルのタイトル）を使用して、プロンプトでターミナル出力を参照できます。これにより、コピー＆ペーストせずに、コマンド出力、エラーメッセージ、ログを Claude に見せることができます。

### 画像とファイルを添付する

* 画像を添付するには、クリップボードからプロンプトボックスに貼り付けます。
* ファイルを添付するには、`Shift` を押しながらプロンプトボックスにドラッグします。
* 添付ファイルをコンテキストから削除するには、その X をクリックします。

### テキストを貼り付ける

貼り付けたテキストは、[ターミナル](https://code.claude.com/docs/ja/terminal-config.md#paste-large-content)のようにプレースホルダーに折りたたまれることなく、プロンプトボックスに表示されたままになります。Claude Code が[貼り付けたテキストをマークする](https://code.claude.com/docs/ja/terminal-config.md#how-claude-treats-pasted-text)セッションでは、大きな貼り付けは、入力したものではなく貼り付けたテキストとして Claude に認識されます。

Claude Code は、プロンプトボックスに貼り付けたテキストや送信するその他すべての内容から、[不可視の Unicode 文字](https://code.claude.com/docs/ja/interactive-mode.md#invisible-characters-in-prompts)も削除します。

* 貼り付け時に `Removed 3 invisible characters from the pasted text` のような通知が表示された場合、テキストはそれらの文字を除いて入力されています。
* 送信時に削除された文字に関する通知が表示された場合、何も送信されていません。クリーンアップされたテキストはプロンプトボックスに戻されています。表示されたとおりのテキストを送信するには、再度送信してください。

### 選択範囲と開いているファイルからの自動コンテキスト

エディターでテキストを選択すると、Claude はハイライトされたコードを自動的に認識できます。プロンプトボックスのフッターには選択されている行数が表示されます。何も選択していない場合でも、Claude はエディターで開いているファイルを認識し、プロンプトボックスにはその名前が表示されます。

`Option+K`（Mac）/ `Alt+K`（Windows/Linux）を押すと、`@app.ts#5-10` のように、ファイルパスと行番号を含む @メンションが挿入されます。

#### 選択範囲と開いているファイルをメッセージに含めない

選択したテキストや開いているファイルがメッセージに含まれないようにするには、VS Code の設定で対応する設定をオフにします。

* **選択したテキスト**: [Attach Selection 設定](vscode://settings/claudeCode.attachSelection)をオフにします。Claude Code v2.1.300 以降が必要です。1 つの選択範囲だけを除外するには、行数の横にある **X** をクリックします。別のテキストを選択すると、行数は再び表示されます。
* **開いているファイル**: [Attach Open File 設定](vscode://settings/claudeCode.attachOpenFile)をオフにします。Claude Code v2.1.271 以降が必要です。メッセージにそのファイル内で選択したテキストが含まれていない限り、ファイルは含まれません。

Attach Selection がオフの状態でテキストを @メンションとして追加するには、テキストを選択して、Mac では `Option+K`、Windows と Linux では `Alt+K` を押します。

どちらの設定も、VS Code の統合ターミナルで `claude` を実行する場合にも適用されます。

#### 除外または無視されたファイルからの選択テキスト

チャットパネルでは、拡張機能は一部のファイルの選択テキストを渡しません。

* ファイルがワークスペース内にあり、`files.exclude` または `search.exclude` の設定に一致する場合、Claude が受け取るのは最大でもファイルのパスのみで、選択したテキストは受け取りません。
* VS Code の `search.useIgnoreFiles` 設定と拡張機能の [`respectGitIgnore` 設定](#extension-settings)の両方がオン（デフォルト）の場合、git が無視するファイルにも同じことが当てはまります。

このフィルターはチャットパネルにのみ適用されます。Claude Code が統合ターミナルで実行されている場合、Claude はこれらのファイルで選択したテキストを受け取ることがあります。その場合にファイルの内容を Claude に渡さないようにするには、[`Read` の拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)を追加します。

### 応答内の LaTeX 数式

チャットパネルは、Claude の応答内の LaTeX 数式を組版された数式として表示します。数式のレンダリングには Claude Code v2.1.301 以降が必要です。[ターミナルモード](#switch-to-terminal-mode)では、数式は組版されません。パネルはディスプレイ数式とインライン数式の両方を組版します。

* **ディスプレイ数式**: 独立した 1 行または複数行に記述された `$$ … $$` または `\[ … \]` ブロック、および言語が `math` のフェンス付きコードブロック
* **インライン数式**: `$E = mc^2$` や `\(a^2 + b^2 = c^2\)` のように、同じ行で開始と終了がある `$…$` または `\(…\)`

パネルは同じ文字の他の用途と数式を区別しようとするため、`$HOME`、`$5` のような価格、`sed 's/\(foo\)/\1/'` などのテキストは組版されません。コードスパン内や、フェンス付き `math` ブロック以外のコードブロック内のテキストも組版されません。組版されるはずの数式が記述どおりに表示される場合は、[数式が生の LaTeX として表示される](#a-formula-shows-as-raw-latex)を参照してください。

組版された数式を含むテキストを選択してコピーすると、描画された記号ではなく、`$…$` または `$$…$$` の区切り文字で囲まれた数式の TeX ソースが得られます。[**Copy response**](#use-the-prompt-box) と `/copy` では、TeX ソースを含め、Claude が書いたとおりの応答が得られます。

### 応答内の Mermaid 図

Claude の応答内の `mermaid` コードブロックをチャットパネルで図として表示するには、[**New Look** 設定](#turn-the-new-look-on-or-off)をオンにします。図の表示には拡張機能のバージョン 2.1.334 以降が必要です。

`This diagram couldn’t be drawn. Showing its source.` と表示された場合は、図を修正または短くするか、フローチャートなど別の種類の図を使用するよう Claude に依頼してください。VS Code のスクリーンリーダーモードでは、**Show diagram** をクリックするまで、`mermaid` コードブロックはそのソースを表示します。

### 過去の会話を再開する

Claude Code パネル上部の **Session history** ボタンをクリックすると、会話履歴にアクセスできます。キーワードで検索したり、時系列で参照したりできます。

任意の会話をクリックすると、その会話を再開できます。その会話が現在のウィンドウの別のタブですでに開いている場合は、クリックするとそのタブに切り替わります。セッションがまだ別の場所で開かれているという通知が表示された場合は、[このウィンドウで続行する方法](#the-conversation-is-still-open-somewhere-else)を参照してください。会話を開いたときにメッセージが表示されない場合は、[再開した会話が最初は空白になる理由](#a-resumed-conversation-is-blank-at-first)を参照してください。セッションの再開について詳しくは、[セッションを管理する](https://code.claude.com/docs/ja/sessions.md)を参照してください。

* **セッションタイトル**: 新しいセッションには、最初のメッセージに基づいて AI が生成したタイトルが付けられます。
* **名前の変更とアーカイブ**: セッションにカーソルを合わせると、これらのアクションが表示されます。名前を変更してわかりやすいタイトルを付けたり、アーカイブしてリスト下部の **Archived sessions** グループに移動したりできます。
* **[`claudeProcessWrapper`](#extension-settings) を設定していると会話が表示されない**: 拡張機能をバージョン 2.1.304 以降に更新してください。更新後は、表示されていなかった会話に加えて、このワークスペースで `claude -p` または [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) が開始したセッションもリストに含まれます。

デフォルトでは、14 日間アクティビティのないセッションは、開いている、未読である、または[グループ](#organize-sessions-into-groups)に属している場合を除き、自動的に **Archived sessions** に移動します。自動アーカイブには Claude Code v2.1.265 以降が必要です。期間を変更したりオフにしたりするには、[Archive Inactive Sessions 設定](vscode://settings/claudeCode.archiveInactiveSessions)を開き、日数または **Never** を選択します。

アーカイブしたセッションは、1 つずつ、またはすべてを一括で復元できます。

* **1 つのセッション**: **Archived sessions** を展開し、**Unarchive session** をクリックします。Claude Code v2.1.336 以降では、アーカイブしたセッションを開いてプロンプトを送信することでも復元できます。
* **アーカイブしたすべてのセッションを一括で**: アクティビティバーのセッションリストにある **Archived sessions** ヘッダーにカーソルを合わせ、そのアーカイブ解除アイコンをクリックします。Claude Code v2.1.277 以降が必要です。

v2.1.257 より前は、このアクションは **Delete session** で、セッションを復元する手段のない形で非表示にしていました。その際に削除したセッションは、アップグレード後に **Archived sessions** の下に表示されます。

再開した会話が plan モードで終了していた場合、Claude Code は plan モードを復元します。Claude Code v2.1.246 以降が必要です。次の場合、Claude Code は、拡張機能のバージョン 2.1.335 以降で plan モードに切り替えていたときにのみ plan モードを復元します。

* 拡張機能が `claudeCode.initialPermissionMode` から、または以前の会話から引き継がれた選択から[開始時の権限モードを選択する](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)場合
* `claudeCode.claudeProcessWrapper` を設定している場合
* [拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)によって [`ExitPlanMode`](https://code.claude.com/docs/ja/tools-reference) ツールが除外されている場合
* [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) がオンになっている場合

#### 会話がまだ別の場所で開かれている場合

セッションがまだ別の場所で開かれているという通知が表示されたときにこのウィンドウで続行するには、該当するケースの手順を行った後に **Open here anyway** をクリックします。

* **他に何も開いていない場合**: 拡張機能の再起動前の Claude プロセスが、まだ会話を開いたままになっている可能性があります。そのプロセスは通常約 10 分以内に自動的に終了するため、それだけ待ってからクリックしてください。終了する前にクリックすると、終了するまでの間、会話は 2 か所で開かれた状態になります。
* **会話を別の場所で開いている場合**: まずそちらで閉じます。たとえば、ターミナルで `claude` を終了するか、別の VS Code ウィンドウでそのタブを閉じます

会話がまだ別の Claude Code プロセスで開かれている場合、プロンプトボックスの代わりに次の通知が表示されます。

```text theme={null}
This session is still open somewhere else. Using it in two places at once can mix up its messages. If the extension restarted recently, a Claude process from before the restart may still be finishing. It usually ends on its own within about 10 minutes. This notice stays until you choose Open here anyway.
```

[`claudeProcessWrapper`](#extension-settings) が設定されている場合、拡張機能はこのチェックをスキップして会話を直接開きます。

### claude.ai のクラウドセッションを再開する

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を実行している場合は、VS Code で直接再開できます。これには、Anthropic Console ではなく **Claude.ai Subscription** でのサインインが必要です。

**1. セッション履歴を開く**

Claude Code パネル上部の **Session history** ボタンをクリックします。

**2. Cloud タブを選択する**

**Cloud** タブをクリックすると、claude.ai のセッションが表示されます。v2.1.333 より前は、**Web** タブをクリックします。

**3. 再開するセッションを選択する**

セッションを参照または検索します。いずれかをクリックすると、ローカルで会話を続行できます。

> [!NOTE]
>
> 開いているフォルダーが GitHub リポジトリの場合、Cloud タブにはそのリポジトリのセッションのみが表示されます。
>
> クラウドセッションを再開すると、拡張機能は会話履歴のコピーをダウンロードします。変更は claude.ai には同期されません。

Cloud タブには [Remote Control](https://code.claude.com/docs/ja/remote-control.md) セッションも一覧表示されます。開いているフォルダーで実行された Remote Control セッションをクリックすると、そのローカルの会話が開きます。既存のタブがある場合は、そのタブで開きます。別の Claude プロセスがその会話を開いている可能性がある場合は、代わりにダウンロードしたコピーが表示されます。

会話の一部のダウンロードに失敗した場合は、エラーが表示され、コピーは保存されません。再試行するには、もう一度セッションを選択してください。ダウンロードできる会話がまだないセッションを選択した場合は、代わりにどこで続行すればよいかをエラーで案内します。

### アカウントと使用量を確認する

`/usage` を実行すると Account & usage ダイアログが開き、サインインしているアカウントと使用量が表示されます。使用量の数値はサインイン方法に応じて異なります。

* **claude.ai プラン**: 現在のセッションや週など、プランの制限ごとの使用量バーが表示されます。

  ダイアログでは、プランの制限に影響している要因の内訳も確認できます。

  * **推奨事項**: `Trim ~/code/api/CLAUDE.md · 49k tokens per request` のような、推奨される変更です。1 行に 1 つずつ表示されます
  * **修正ボタン**: Claude Code に適用可能な推奨事項を適用させるには、推奨事項の下にあるボタン（**Fix both** など）をクリックします。ボタンがどの行に作用し、その後セッションで何が起こるかについては、[修正ショートカットで推奨事項を適用する](https://code.claude.com/docs/ja/costs.md#apply-recommendations-with-the-fix-shortcut)を参照してください。Claude Code v2.1.305 以降が必要です。

    [Remote Control](https://code.claude.com/docs/ja/remote-control.md) が接続されている間、このボタンは表示されません。Remote Control の接続後に `The usage fix wasn’t fully sent. Open usage and try again.` という警告が表示された場合は、再試行する前に [Remote Control を切断](https://code.claude.com/docs/ja/remote-control.md#check-connection-status)してください。
  * **帰属**: 各スキル、サブエージェント、プラグイン、MCP サーバーによる使用量を示すテーブル

  Day と Week のトグルを使用すると、過去 24 時間と過去 7 日間を切り替えられます。数値は概算であり、このマシン上のローカルセッションから計算されるため、他のデバイスや claude.ai での使用量は含まれません。
* **その他のサインイン**: [サードパーティプロバイダー](#use-third-party-providers)や API キーを使用している場合など、サインイン方法にプランの制限が適用されない場合は、Usage セクションに代わりにセッション自体のコストとトークン使用量が表示されます。CLI の `/usage` でも、[Session ブロック](https://code.claude.com/docs/ja/costs.md#track-your-costs)に同じ合計が表示されます。アクティビティバーのセッションリストにも、**Account & usage** ヘッダーの下にアクティブなセッションの合計が表示されます。Claude Code v2.1.277 以降が必要です。

使用量の追跡と削減について詳しくは、[コストを追跡する](https://code.claude.com/docs/ja/costs.md#track-your-costs)を参照してください。

### チェックポイントで巻き戻す

[チェックポイント](https://code.claude.com/docs/ja/checkpointing.md)は Claude によるファイル編集を追跡し、以前の状態に巻き戻せるようにします。メッセージにカーソルを合わせて巻き戻しボタンをクリックし、オプションを選択します。

* **Fork session from here**: すべてのコード変更をそのまま保持しつつ、このメッセージから新しい会話の分岐を開始します
* **Rewind code to here**: 会話履歴全体を保持しつつ、ファイルの変更を会話のこの時点まで元に戻します
* **Fork session and rewind code**: 新しい会話の分岐を開始し、ファイルの変更をこの時点まで元に戻します
* **Rewind session to here**: コードの変更をそのまま保持しつつ、このセッションを、このメッセージの前で終わるコピーに置き換えます。以降のメッセージを読むには、[**Archived sessions**](#resume-past-conversations) で元のセッションを開きます。Claude Code v2.1.339 以降が必要で、[**New Look** 設定](#turn-the-new-look-on-or-off)がオンになっている必要があります。

最新のメッセージからフォークするには、Claude の応答が完了した後にプロンプトボックスに `/fork` と入力します。`/fork try the other approach` のように追加したテキストは、送信されずにフォーク先のプロンプトボックスに入った状態で待機します。Claude Code v2.1.330 以降が必要です。

チェックポイントの仕組みと制限について詳しくは、[チェックポイント機能](https://code.claude.com/docs/ja/checkpointing.md)を参照してください。

## ワークフローをカスタマイズする

Claude パネルの位置を変更したり、フォントを変更したりできます。また、複数の会話を実行したり、セッションリストをグループ化またはフィルタリングしたり、ターミナルモードに切り替えたりすることもできます。

### Claude の配置場所を選ぶ

Claude パネルをドラッグして、VS Code 内の任意の場所に移動できます。パネルのタブまたはタイトルバーをつかんで、次の場所にドラッグします。

* **セカンダリサイドバー**：ウィンドウの右側です。コーディング中も Claude を表示したままにできます。
* **プライマリサイドバー**：エクスプローラーや検索などのアイコンがある左側のサイドバーです。
* **エディター領域**：Claude をファイルと並ぶタブとして開きます。サイドタスクに便利です。

Claude が新しいエディターグループでタブを開くと、拡張機能はそのグループをロックします。その後、Claude のタブにフォーカスがある状態で開いたファイルは、その隣ではなく別のグループに開かれます。

拡張機能がグループをロックしないようにするには、[Lock Editor Groups 設定](vscode://settings/claudeCode.lockEditorGroups)をオフにします。すでにロックされているグループは、ロックを解除するまでロックされたままです。この設定には Claude Code v2.1.274 以降が必要です。

> [!TIP]
>
> メインの Claude セッションにはサイドバーを使い、サイドタスクには追加のタブを開きましょう。Claude は好みの配置場所を記憶します。アクティビティバーのセッションリストアイコンは Claude パネルとは別のものです。セッションリストは常にアクティビティバーに表示されますが、Claude パネルのアイコンがそこに表示されるのは、パネルが左側のサイドバーにドッキングされている場合のみです。

### フォントを変更する

Claude パネルは VS Code のチャットフォント設定を使用します。これは VS Code の組み込みチャットビューのスタイルを決めるのと同じ設定です。Mac では `Cmd+,`、Windows と Linux では `Ctrl+,` で VS Code の設定を開き、`chat font` を検索します。

| 設定 | 適用対象 |
| - | - |
| [`chat.fontSize`](vscode://settings/chat.fontSize) | 会話テキストとプロンプトボックスのサイズ（ピクセル単位）。コードブロックとツール出力もこれに合わせて拡大縮小されます。VS Code 1.104 以降が必要です |
| [`chat.fontFamily`](vscode://settings/chat.fontFamily) | 会話テキストとプロンプトボックスのフォント。VS Code 1.104 以降が必要です |
| [`chat.editor.fontSize`](vscode://settings/chat.editor.fontSize) | 差分のサイズ（ピクセル単位）。Claude Code v2.1.300 以降が必要です |
| [`chat.editor.fontFamily`](vscode://settings/chat.editor.fontFamily) | コードブロックとツール出力のフォント |

Claude パネルとともに VS Code 全体を拡大縮小するには、Mac では `Cmd+=`、Windows と Linux では `Ctrl+=` でウィンドウをズームします。

### New Look 設定をオンまたはオフにする

New Look は、チャットパネルとセッションリストのデザインを刷新したものです。[Mermaid 図](#mermaid-diagrams-in-responses)や[プロンプトとセッションを順にたどるコマンド](#vs-code-commands-and-shortcuts)などの機能が追加されます。デスクトップ版 VS Code でバージョン 2.1.339 以降の拡張機能を初めてインストールした場合、New Look は最初からオンになっています。それ以外の場合、デフォルトではオフです。

New Look をオンまたはオフにするには、**New Look** 設定を変更します。Claude Code v2.1.333 以降が必要です。

**1. User タブで設定を開く**

[New Look 設定](vscode://settings/claudeCode.newLook)を開くか、VS Code の設定で `claudeCode.newLook` を検索します。拡張機能は **Workspace** タブの値を無視するため、**User** タブを選択してください。

**2. 設定をオンまたはオフにする**

チェックボックスをオンにするか、チェックを外します。v2.1.335 より前では、設定のドロップダウンから **On**（`true`）または **Off**（`false`）を選択します。

**3. ウィンドウをリロードする**

開いている各ウィンドウで、コマンドパレットから **Developer: Reload Window** を実行します。その後、チャットパネルとセッションリストに選択した外観が表示されます。チェックボックスをオンにしたのに外観が変わらない場合は、VS Code と拡張機能を更新してから、もう一度リロードしてください。

### リロード後に会話を続ける

**Developer: Reload Window** を実行するか VS Code を再起動した後は、会話がどこで開かれていたかを確認してください。

* **エディタータブ**：会話はそのタブとともに復元されます。
* **サイドバー**：過去 10 分以内にその会話でメッセージを送信したか Claude が応答した場合、会話は復元されます。復元されない場合は、[セッション履歴](#resume-past-conversations)から会話を再開してください。

プロンプトボックスの代わりに、セッションがまだ別の場所で開いているという通知が表示される場合は、[ここで会話を続ける方法](#the-conversation-is-still-open-somewhere-else)を参照してください。メッセージが最初は空白のままの場合は、[空白である理由と表示されるタイミング](#a-resumed-conversation-is-blank-at-first)を参照してください。

#### リロード後に中断されたステップ

リロードによって Claude がステップの途中で中断された場合、会話が復元されると Claude はそのステップを続行し、チャット内の通知で続行であることが示されます。Claude Code v2.1.274 以降が必要です。ステップが中断されてから 1 時間以上経過している場合や、セッションが別の場所で開かれている場合は、代わりに会話はアイドル状態で復元されます。

チャット内の通知に plan モードがオフになったと表示されている場合、Claude は中断されたステップを続行していません。計画を続けるには、次のメッセージを送信する前にモードインジケーターで **Plan** を選択してください。

#### リロード後の続行をオフにする

リロード後に Claude が中断されたステップを続行しないようにするには、[Continue After Reload 設定](vscode://settings/claudeCode.continueAfterReload)を開いてチェックを外します。

VS Code の環境または [`environmentVariables` 設定](#extension-settings)で [`CLAUDE_CODE_RESUME_INTERRUPTED_TURN`](https://code.claude.com/docs/ja/env-vars#variables) やその他の `CLAUDE_CODE_RESUME_` 変数を設定しても、パネルでは効果がありません。これは、拡張機能がパネルのセッションを開始する前にそれらの変数を削除するためです。

#### 会話が再度開かれなかった

リロード後、プロンプトボックスの上に次のような通知が表示された新しいチャットが開いた場合、その会話の直近 2 回の読み込みが完了しなかったため、パネルが会話を閉じたままにしたことを意味します。

```text theme={null}
“Fix the login bug” was not reopened. It did not finish opening the last 2 times, and opening it again may stop Claude Code from responding here.
```

会話の読み込み中にパネルがクラッシュしたり応答しなくなったりした場合、または会話が開いてから約 3 秒以内にウィンドウをリロードしたり閉じたりした場合、読み込みは完了しません。会話は変更されず、[セッション履歴](#resume-past-conversations)に残ります。

* **それでも開く場合**：**Open it anyway** をクリックするか、セッション履歴から会話を選択します。会話の読み込みが完了すると、[以降のリロード後も通常どおり復元されます](#continue-conversations-after-a-reload)。
* **会話の読み込み中にパネルが応答しなくなった場合**：ウィンドウをリロードします。新しいチャットが開きます。
* **閉じたままにする場合**：新しいチャットで作業を続けてください。プロンプトを送信すると通知は消えます。

### 複数の会話を実行する

コマンドパレットから **Open in New Tab** または **Open in New Window** を使用して、追加の会話を開始できます。各会話は独自の履歴とコンテキストを保持するため、異なるタスクを並行して進められます。

タブを使用している場合、スパークアイコン上の小さな色付きのドットがステータスを示します。青は権限リクエストが保留中であること、オレンジはタブが非表示の間に Claude が処理を完了したことを意味します。

### セッションをグループに整理する

アクティビティバーのセッションリストでは、関連するセッションを名前付きの折りたたみ可能なグループにまとめられます。Claude Code v2.1.229 以降が必要です。

* **セッションをグループ化またはグループ解除する**：セッションを右クリックして、そのセッションからグループを作成したり、既存のグループに移動したり、グループから削除したりします。各セッションは一度に 1 つのグループにのみ所属するため、別のグループに移動すると元のグループからは削除されます。
* **複数のセッションを一度に移動する**：各セッションを `Cmd` クリック（Mac）/ `Ctrl` クリック（Windows/Linux）するか、`Shift` クリックで範囲を選択してから、選択部分を右クリックします。
* **タブからセッションをグループ化する**：コマンドパレットから **Claude Code: Add Session Tab to Group** を実行し、グループを選択または作成します。Claude Code v2.1.257 以降が必要です。
* **グループの名前を変更または削除する**：グループのヘッダーを右クリックします。グループを削除してもグループ自体が削除されるだけで、そのセッションはグループ化されていないリストに戻ります。

拡張機能はグループをワークスペースフォルダーごとに保存するため、グループはウィンドウのリロード後も保持され、同じフォルダーを開いたすべてのウィンドウに表示されます。リストを検索すると、拡張機能はすべてのグループにまたがる一致結果を 1 つのフラットなリストで表示します。

### セッションリストをフィルタリングする

アクティビティバーの長いセッションリストを絞り込むには、リスト上部にあるフィルターを使用します。Claude Code v2.1.271 以降が必要です。いずれかのフィルターがオンの間は、アーカイブされたセッションは表示されません。

* **Active**：このトグルをオンにすると、入力が必要なセッション、処理中のセッション、未読のセッションと、最後にフォーカスした Claude タブのセッションのみが表示されます。トグルが表示されない場合は、代わりに **Filter by status** メニューで **Active** にチェックを入れてください。
* **ステータスでフィルタリング**：じょうごアイコンをクリックし、**Needs input**、**Working**、または **Completed** にチェックを入れると、それらのいずれかの状態にあるセッションが表示されます。**Open** または **Closed** にチェックを入れると、セッションが開いているかどうかで絞り込めます。このウィンドウにタブがある場合、またはこのマシン上の別の Claude Code プロセス（ターミナルなど）で実行中の場合、セッションは開いているとみなされます。

**Active** がオンの状態でステータス、**Open**、または **Closed** にチェックを入れると、チェックした条件に一致するすべてのセッションもリストに表示されます。設定したフィルターはウィンドウのリロード後も保持されます。

### ターミナルモードに切り替える

デフォルトでは、拡張機能はグラフィカルなチャットパネルを開きます。CLI スタイルのインターフェースを使いたい場合は、[Use Terminal 設定](vscode://settings/claudeCode.useTerminal)を開いてチェックボックスをオンにします。

Mac では `Cmd+,`、Windows/Linux では `Ctrl+,` を押して VS Code の設定を開き、**Extensions > Claude Code** に移動して **Use Terminal** にチェックを入れることもできます。

## プラグインを管理する

VS Code 拡張機能には、[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)をインストールおよび管理するためのグラフィカルインターフェースが含まれています。プロンプトボックスに `/plugins` と入力すると、**Manage plugins** インターフェースが開きます。

### プラグインをインストールする

プラグインをインストールしたり、オン/オフを切り替えたりするには、**Plugins** タブを使用します。

* **インストール済みのプラグイン**は上部に表示され、トグルスイッチで有効化または無効化できます。
  * プロジェクトの共有 `.claude/settings.json` でオンになっているプラグインをオフにしようとすると、拡張機能が事前に確認します。**Disable for me** は自分だけに対してオフにし、**Disable for everyone** は共有ファイルを変更します。
  * 読み込みに失敗したプラグインの行には、短い理由が表示されます。理由をクリックすると対処方法が表示されます。これには、[プラグインのトラブルシューティング](https://code.claude.com/docs/ja/plugins/troubleshooting.md)で調べるために完全なエラーメッセージをコピーする操作も含まれます。
* 設定済みのマーケットプレイスから**利用可能なプラグイン**がその下に表示されます
* 検索して、名前または説明でプラグインを絞り込めます
* 利用可能なプラグインの **Install** をクリックします

プラグインをインストールするときは、インストールスコープを選択します。

* **Install for you**: すべてのプロジェクトで利用可能（ユーザースコープ）
* **Install for this project**: プロジェクトの共同作業者と共有（プロジェクトスコープ）
* **Install locally**: 自分だけ、このリポジトリ内のみ（ローカルスコープ）

インストールが完了すると、プラグインの必須の[設定オプション](https://code.claude.com/docs/ja/plugins/components.md#user-configuration)のうち、まだ設定されておらずデフォルト値もないものを入力するフォームが表示されます。オプションを設定または変更するには、プラグインの行にある歯車アイコンをクリックします。

機密性の高いテキストフィールドはマスクされ、以前に保存したシークレットには **(unchanged)** と表示されます。保存済みの値を維持するには、フィールドを空欄のままにします。歯車アイコンから開くフォームで変更を保存すると、開いているセッションがプラグインを再読み込みし、ダイアログに **Restart Claude to apply plugin changes** と表示されます。

### プラグインをアンインストールする

インストール済みの各行には、インストールされている[スコープ](https://code.claude.com/docs/ja/plugins/install.md#choose-an-install-scope)が表示されます。そのインストールをアンインストールするには、行のゴミ箱アイコンをクリックします。ゴミ箱アイコンが薄く表示されている行は、このワークスペースからアンインストールできないことを示します。たとえば、組織が管理しているプラグインや、別のプロジェクト用にインストールされたプラグインなどです。

プロジェクトでオンになっているプラグインに対して **Uninstall for everyone** を選択した場合、プラグインの[データディレクトリ](https://code.claude.com/docs/ja/plugins/cli-reference.md#what-an-uninstall-deletes-and-keeps)はディスク上に残ります。

### プラグインのインストールリンクを共有する

特定のプラグインのインストール画面に直接誘導するには、拡張機能の `install-plugin` URL を渡します。このURLを開くと、VS Code が起動またはフォーカスされ、Claude Code パネルが開き、そのプラグインのスコープ選択画面で **Manage plugins** ダイアログが開きます。相手がスコープを選択するまで、何もインストールされません。プラグインのマーケットプレイスが相手の Claude Code でまだ設定されていない場合は、ダイアログでまずマーケットプレイスの追加を求められます。

```text theme={null}
vscode://anthropic.claude-code/install-plugin?plugin=code-review&marketplace=anthropics/claude-plugins-official
```

URL は 2 つのクエリパラメータを受け取ります。

| パラメータ | 説明 |
| - | - |
| `plugin` | マーケットプレイスに掲載されているプラグインの名前。必須。 |
| `marketplace` | マーケットプレイスの[ソース](https://code.claude.com/docs/ja/plugins/install.md#add-a-marketplace)。GitHub の `owner/repo`、`https://` URL、または `git@github.com:owner/repo.git` などの git SSH アドレスを指定します。省略した場合のデフォルトは `anthropics/claude-plugins-official` です。 |

拡張機能は、何かを開く前に両方の値をチェックします。

* **プラグイン名**: 最大 100 文字で、ASCII 英字または数字で始まり、それ以外は ASCII 英字、数字、`.`、`_`、`-` のみを使用する必要があります。
* **マーケットプレイスのソース**: `marketplace` パラメータに記載された形式のみが使用できます。ローカルパス、`http://` アドレス、`claude-plugins-official` のようなマーケットプレイス名は使用できません。`https://` URL にはユーザー名、パスワード、クエリ文字列を含めることはできません。
* **Git ref**: マーケットプレイスをブランチまたはタグに固定するには、`marketplace=owner/repo%23v1.0` のように、`#` をエンコードした形式である `%23` の後に ref をソースに追加します。エンコードされていない `#` を含むリンクは失敗します。`anthropics` GitHub 組織内のマーケットプレイスは、リンクで固定できません。

これらのルールに違反するリンクを開くと、`Invalid plugin installation URL` で始まるエラーが表示されます。Claude Code パネルとダイアログは開かず、何もインストールされません。プラグインの名前やマーケットプレイスをリンクに含められない場合は、**Marketplaces** タブでマーケットプレイスを追加してから **Plugins** タブでプラグインをインストールするよう案内してください。

次の場合は、スコープ選択画面ではなく、ダイアログ内のメッセージで終了します。

* **マーケットプレイスにその名前のプラグインが掲載されていない**: ダイアログに、プラグインが見つからなかったことが表示されます。`plugin` の値をマーケットプレイスの掲載内容と照らし合わせて確認してください。
* **プラグインがすでにインストールされている**: ダイアログにその旨が表示され、何も変更されません。
* **同じ名前の別のマーケットプレイスがすでに追加されている**: ダイアログに、リンクのマーケットプレイスが追加されなかったことが表示され、何もインストールされません。

GitHub の README や issue、その他一部の Markdown ホストでは、スキームが `http` または `https` ではないリンクが除去されるため、そこでは `vscode://` リンクがプレーンテキストとして表示されます。`claude-cli://` リンクについて[リンクがクリック可能にならずプレーンテキストとして表示される](https://code.claude.com/docs/ja/deep-links.md#the-link-renders-as-plain-text-instead-of-being-clickable)で説明しているとおり、これらのホストでは URL をコードブロックに入れてください。

### マーケットプレイスを管理する

**Marketplaces** タブに切り替えて、プラグインのソースを追加または削除します。

* GitHub リポジトリ、URL、またはローカルパスを入力して、新しいマーケットプレイスを追加します
* 更新アイコンをクリックして、マーケットプレイスのプラグインリストを更新します
* ゴミ箱アイコンをクリックして、マーケットプレイスを削除します。マーケットプレイスを削除すると、ダイアログに表示されるプラグインが[アンインストールされる場合がある](https://code.claude.com/docs/ja/plugins/install.md#manage-marketplaces)ため、確定する前にそれらのプラグインを確認してください

ダイアログで行ったプラグインの変更は、その VS Code ウィンドウで開いている Claude Code セッションにすぐに適用されます。

ダイアログを開いたセッションがプラグインを再読み込みできない場合、ダイアログは再試行するか、そのセッションで Claude を再起動するかを提案します。

> [!NOTE]
>
> 拡張機能は、CLI と同じコマンドを実行してプラグインを管理します。拡張機能で設定したプラグインとマーケットプレイスは CLI でも利用でき、その逆も同様です。

プラグインシステムの詳細については、[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)と[プラグインマーケットプレイス](https://code.claude.com/docs/ja/plugins/overview.md)を参照してください。

### パネルに描画するプラグイン

[mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) を含むプラグインは、チャットパネルに描画できます。描画には、拡張機能のバージョン 2.1.299 以降が必要です。Amazon Bedrock 上のセッションなど、[機能フラグを取得しない](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)セッションでは、2.1.304 以降が必要です。そのようなプラグインからは、次のものが表示されることがあります。

* 会話の横またはプロンプトボックスの上にあるペイン
* プロンプトボックスの上に表示されるトーストまたはステータスライン
* プラグイン独自の方法で描画されたメッセージまたはツール呼び出し

インストールしたプラグインがパネルに何かを追加または変更すると、次のようなフレーズでそのプラグイン名を示すラベルが表示されます。

* **From the token-chart plugin**: プラグインがこれを描画または出力した、あるいはこのカードはプラグインからの問いかけである
* **Edited by the token-chart plugin**: プラグインが、ツール呼び出しなど Claude Code が描画するものを変更した
* **Prompt from the token-chart plugin**: プラグインがユーザーに代わってこのメッセージを送信した

プラグインによる描画を停止するには、[プラグインダイアログ](#install-plugins)でそのプラグインをオフにします。

## Chrome でブラウザタスクを自動化する

Claude を Chrome ブラウザに接続すると、VS Code を離れることなく、Web アプリのテスト、コンソールログを使ったデバッグ、ブラウザワークフローの自動化を行えます。これには [Claude in Chrome 拡張機能](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn)のバージョン 1.0.36 以降が必要です。

プロンプトボックスに `@browser` と入力し、続けて Claude に実行してほしい内容を入力します。

```text wrap theme={null}
@browser go to localhost:3000 and check the console for errors
```

添付メニューを開いて、新しいタブを開く、ページの内容を読み取るといった特定のブラウザツールを選択することもできます。

Claude はブラウザタスク用に新しいタブを開き、ブラウザのログイン状態を共有するため、すでにサインインしているサイトであればどこにでもアクセスできます。

ブラウザの操作について詳しくは、以下を参照してください。

* [デフォルトで Chrome を有効にする](https://code.claude.com/docs/ja/chrome.md#enable-chrome-by-default): `@browser` と入力しなくても、各セッションの開始時にブラウザへ接続するようにします
* [VS Code セッションでの権限プロンプト](https://code.claude.com/docs/ja/chrome.md#permission-prompts-in-vs-code-sessions): Claude Code がブラウザ操作の前に確認を求めるタイミング
* [Chrome で Claude Code を使用する](https://code.claude.com/docs/ja/chrome.md): セットアップ手順、機能の一覧、トラブルシューティング

## git で作業する

Claude Code は git と統合されており、VS Code 内で直接バージョン管理ワークフローをサポートします。Claude にコミット、プルリクエストの作成、またはブランチ間での作業を依頼できます。独立した worktree とそれ自身のファイルおよびブランチで Claude を開始するには、[worktrees を使用した並列セッションの実行](https://code.claude.com/docs/ja/worktrees.md)を参照してください。

### コミットとプルリクエストを作成する

Claude はコミット、コミットメッセージの作成、および実装に基づいてプルリクエストを作成できます。

```text wrap theme={null}
commit my changes with a descriptive message
create a pr for this feature
summarize the changes I've made to the auth module
```

プルリクエストを作成する場合、Claude は実際のコード変更に基づいて説明を生成し、テストまたは実装の決定に関するコンテキストを追加できます。

### worktree に移動した会話を再度開く

再度開いた会話に **This session is in worktree** バナーが表示される場合、その会話の作業ディレクトリは、このウィンドウで開いているフォルダではなく、バナーに示された [worktree](https://code.claude.com/docs/ja/worktrees.md) です。新しい VS Code ウィンドウで worktree を開くには、バナーの **Open worktree** をクリックします。

会話が worktree に移動するのは、たとえば [Claude に worktree で作業するよう依頼した](https://code.claude.com/docs/ja/worktrees.md#ask-claude-to-create-a-worktree)場合です。会話を再度開いたとき、またはパネルが[ウィンドウの再読み込み後に会話を再度開いた](#continue-conversations-after-a-reload)とき、Claude Code がその worktree を `.claude/worktrees/` 配下に作成しており、かつそれがまだ存在する場合は、会話は worktree 内で再開されます。Claude Code v2.1.300 より前のバージョンでは、代わりに空の会話が開かれていました。これらのバージョンを使用している場合は、拡張機能を更新してください。

## Jupyter ノートブックを操作する

Claude Code は [NotebookEdit ツール](https://code.claude.com/docs/ja/tools-reference.md#notebookedit-tool-behavior)を使用してノートブックを編集します。

### 編集したセルを再実行する

Claude がコードセルを置き換えると、ファイル内のセルのソースが書き換えられ、セルに保存されている出力と実行カウントがクリアされます。

この編集にカーネルの再起動は必要ありません。NotebookEdit はファイルに書き込むだけで、カーネルには接続しないためです。そのセルと、そのセルで定義された関数や変数を使用するセルをすべて再実行してください。

### 編集前にノートブックを保存する

編集を依頼する前にノートブックを保存してください。拡張機能の [`autosave` 設定](#extension-settings)は、NotebookEdit の実行前には保存を行いません。

## バックグラウンドで作業を実行する

長時間実行されるコマンドやサブエージェントをバックグラウンドに送り、プロンプトボックスから状況を確認します。

### 実行中のコマンドまたはサブエージェントをバックグラウンドに移動する

コマンドや[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)のために Claude が想定以上に長く待機している場合は、会話内のそのツール呼び出しの下にある **Run in background** をクリックします。Claude Code v2.1.287 以降が必要です。

* **タイミング**：このアクションは、コマンドが約 2 秒間実行された時点、または Claude がメインの会話から起動した[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)の待機を開始した直後に表示されます。
* **クリック後**：Claude は待機をやめてターンを続行します。コマンドまたはサブエージェントは、完了時に Claude に通知する[バックグラウンドタスク](https://code.claude.com/docs/ja/tools-reference.md#background-commands)として実行を続けます。

その間にタスクを確認したり停止したりするには、プロンプトボックスに `/tasks` と入力して[エージェントマップ](#use-the-prompt-box)を開きます。サブエージェントはそこでエージェントツリー内の位置を保持し、コマンドはエージェントの下に一覧表示され、その[カードに最新の出力](#monitor-background-processes)が表示されます。

#### サブエージェントの下に Run in background アクションが表示されない

VS Code では、デフォルトでほとんどのサブエージェントにこのアクションは表示されません。特定のサブエージェントについてその理由を確認するには、[エージェントマップ](#use-the-prompt-box)でそのサブエージェントがどのエージェントから分岐しているかを確認します：

* **メインエージェント**：サブエージェントはバックグラウンドで開始されたため、Claude はその完了を待っておらず、そのまま作業を続けられます。代わりに Claude にサブエージェントを待機させるには、[Claude にサブエージェントを待機させる](https://code.claude.com/docs/ja/sub-agents.md#let-claude-wait-for-a-subagent)を参照してください。
* **別のサブエージェント**：このアクションは、メインエージェントが起動したサブエージェントにのみ表示されます。[ネストされたサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#let-subagents-spawn-their-own-subagents)を早期に終了するには、マップでその行をクリックし、そのカードで **Stop agent** をクリックします。その後、そのサブエージェントを待機していたサブエージェントが処理を続行します。

### バックグラウンドプロセスを監視する

プロンプトボックスに `/tasks` と入力して[エージェントマップ](#use-the-prompt-box)を開くと、セッションのバックグラウンドタスク（Claude がバックグラウンドのシェルコマンドとして実行したままにした開発サーバーなど）が一覧表示されます。タスクをクリックするとそのカードが開き、そこでタスクを停止できます。Claude Code v2.1.277 以降が必要です。

バックグラウンドのシェルコマンド、またはコマンドを実行する[モニター](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool)の場合、カードにはコマンドの最新の出力も表示され、コマンドの実行中は更新され続けます。

#### バックグラウンドのサブエージェントのツール呼び出しを確認する

サブエージェントがツール呼び出しのない 1 行のステータスラインとして表示される場合は、プロンプトボックスに `/tasks` と入力して[エージェントマップ](#use-the-prompt-box)を開き、そこでそのサブエージェントをクリックします。そのサブエージェントは[バックグラウンドで実行中](#the-run-in-background-action-is-missing-under-a-subagent)であり、そのカードにはツール呼び出しと、トランスクリプトを開くボタンが表示されます。

## VS Code のコマンドとショートカット

コマンドパレットを開くには、Mac では `Cmd+Shift+P`、Windows/Linux では `Ctrl+Shift+P` を押します。そこで「Claude Code」と入力すると、拡張機能のコマンドパレットコマンドが表示されます。

一部のショートカットは、どのパネルが「フォーカス」されているか（キーボード入力を受け付けているか）によって動作が変わります。カーソルがコードファイル内にあるときはエディターがフォーカスされています。カーソルが Claude のプロンプトボックス内にあるときは Claude がフォーカスされています。

> [!NOTE]
>
> これらは拡張機能を操作するための VS Code コマンドです。Claude Code の組み込みコマンドのすべてが拡張機能で使用できるわけではありません。詳細については [VS Code 拡張機能と Claude Code CLI の比較](#vs-code-extension-vs-claude-code-cli)を参照してください。

| コマンド | ショートカット | 説明 |
| - | - | - |
| Focus Input | `Cmd+Esc`（Mac）/ `Alt+Y`（Windows）/ `Ctrl+Esc`（Linux） | エディターと Claude の間でフォーカスを切り替えます。Windows では[バージョン要件](#toggle-focus-and-open-tabs-on-windows)を確認してください |
| Focus Last Message | - | キーボードフォーカスを会話内の最新のメッセージ、または待機中の権限プロンプトに移動し、そこからキーボードやスクリーンリーダーで読めるようにします。[ターミナルモード](#switch-to-terminal-mode)では使用できません。Claude Code v2.1.268 以降が必要です |
| Go to Previous Prompt, Go to Next Prompt | `Cmd+Option+Up`、`Cmd+Option+Down`（Mac）/ `Ctrl+Alt+Up`、`Ctrl+Alt+Down`（Windows/Linux） | 会話を前または次のプロンプトまでスクロールします。ショートカットを使用するには Claude がフォーカスされている必要があります。Claude Code v2.1.339 以降で、[**New Look** 設定](#turn-the-new-look-on-or-off)がオンになっている必要があります |
| Open in Side Bar | - | Claude をサイドバーで開きます。Claude Code v2.1.330 以降で新しい会話に事前入力するには、`"args": { "prompt": "Review this file" }` を指定して `claude-vscode.sidebar.open` にキーをバインドします |
| Open in Terminal | - | Claude をターミナルモードで開きます |
| Open in New Tab | `Cmd+Shift+Esc`（Mac）/ `Shift+Alt+Y`（Windows）/ `Ctrl+Shift+Esc`（Linux） | 新しい会話をエディタータブとして開きます。Windows では[バージョン要件](#toggle-focus-and-open-tabs-on-windows)を確認してください |
| Open in New Window | - | 新しい会話を別のウィンドウで開きます |
| New Session | `Cmd+N`（Mac）/ `Ctrl+N`（Windows/Linux） | 新しい会話を開始します。Claude がフォーカスされており、`enableNewConversationShortcut` が `true` に設定されている必要があります |
| Reopen Closed Session | `Cmd+Shift+T`（Mac）/ `Ctrl+Shift+T`（Windows/Linux） | 最後に閉じた Claude セッションタブを再度開きます。最後に閉じたタブが Claude セッションでなかった場合は、VS Code の通常の「閉じたエディターを再度開く」動作になります。`enableReopenClosedSessionShortcut` で無効にできます |
| Next Session, Previous Session | - | [セッション履歴](#resume-past-conversations)で現在のセッションの下または上にあるセッションに切り替えます。Claude Code v2.1.339 以降で、[**New Look** 設定](#turn-the-new-look-on-or-off)がオンになっている必要があります |
| Insert @-Mention Reference | `Option+K`（Mac）/ `Alt+K`（Windows/Linux） | 現在のファイルと選択範囲への参照を挿入します（エディターがフォーカスされている必要があります） |
| Add Cell to Chat | - | ノートブックのセル、そのテキスト出力またはエラー、およびノートブックへの @-メンションをプロンプトボックスに追加します。Claude Code v2.1.331 以降が必要です |
| Resolve Merge Conflicts | - | コンフリクト解決のリクエストをプロンプトボックスに入力します。コンフリクトのあるファイルの **Editor Toolbar**、またはソース管理の **Merge Changes** にあるこのコマンドのボタンをクリックします。Claude Code v2.1.331 以降が必要です |
| Review Session Changes | - | このセッションで Claude が編集したファイルの読み取り専用の差分タブを開きます。シェルコマンドによってのみ変更されたファイルなど、一部のファイルはタブに含まれません。[ターミナルモード](#switch-to-terminal-mode)では使用できません。Claude Code v2.1.334 以降が必要です |
| Accept Change at Cursor | - | [提案された編集を変更ごとにレビュー](#get-started)しているときに、カーソル位置の変更を承認します。Claude Code v2.1.275 以降が必要です |
| Reject Change at Cursor | - | 提案された編集を変更ごとにレビューしているときに、カーソル位置の変更を元に戻します。Claude Code v2.1.275 以降が必要です |
| Toggle Focus View | `Ctrl+Option+F`（Mac）/ `Ctrl+Alt+F`（Windows/Linux） | 会話内のツールのアクティビティを非表示または表示にします。Claude パネルまたはサイドバーが表示されている間に機能します。Windows/Linux では、フォーカスがデバッグコンソールまたはエクスプローラーなどの検索可能なリストにある間は、`Ctrl+Alt+F` を押すと代わりに VS Code の検索が開きます。エディターまたは Claude パネルにフォーカスしてから、もう一度押してください。Claude Code v2.1.221 以降が必要です |
| Rename Session Tab | - | アクティブな Claude タブのセッション名を変更します。Claude Code v2.1.257 以降が必要です |
| Add Session Tab to Group | - | アクティブな Claude タブのセッションを、選択または作成した[セッショングループ](#organize-sessions-into-groups)に追加します。Claude Code v2.1.257 以降が必要です |
| Mark Session as Unread | - | アクティブな Claude タブのセッションを、セッション一覧で未読としてマークします。Claude Code v2.1.257 以降が必要です |
| `claude-vscode.toggleDictation` | `Cmd+D`（Mac）/ `Ctrl+D`（Windows/Linux） | [音声入力](https://code.claude.com/docs/ja/voice-dictation.md)を開始または停止します。ショートカットを使用するには Claude がフォーカスされている必要があります。このコマンドはコマンドパレットにはありません |
| Show Logs | - | 拡張機能のデバッグログを表示します |
| Logout | - | Anthropic アカウントからサインアウトします |

### Windows でのフォーカスの切り替えとタブを開く操作

`Alt+Y` でフォーカスを切り替えたり、`Shift+Alt+Y` で新しいタブを開いたりするには、Claude Code v2.1.335 以降が必要です。拡張機能ビューにそれより前の[拡張機能のバージョン](#install-the-extension)が表示されている場合は、そこで拡張機能を更新してください。

Windows 上の VS Code が WSL、SSH ホスト、または dev container に接続している場合も、同じ 2 つのショートカットを使用します。

### 他のツールから VS Code タブを起動する

拡張機能は `vscode://anthropic.claude-code/open` に URI ハンドラーを登録します。これを使用すると、シェルエイリアス、ブラウザーのブックマークレット、URL を開くことができる任意のスクリプトなど、独自のツールから新しい Claude Code タブを開くことができます。VS Code がまだ起動していない場合は、URL を開くとまず VS Code が起動します。VS Code がすでに起動している場合は、現在フォーカスされているウィンドウで URL が開きます。

オペレーティングシステムの URL オープナーを使用してハンドラーを呼び出します。

> [tab] macOS
>
> ```bash theme={null}
> open "vscode://anthropic.claude-code/open"
> ```

> [tab] Linux
>
> ```bash theme={null}
> xdg-open "vscode://anthropic.claude-code/open"
> ```
>
> `xdg-open` コマンドは `xdg-utils` パッケージに含まれています。シェルでコマンドが見つからないと報告された場合は、[Linux で xdg-open が見つからない](https://code.claude.com/docs/ja/deep-links.md#xdg-open-is-not-found-on-linux)を参照してください。

> [tab] Windows
>
> PowerShell の場合：
>
> ```powershell theme={null}
> Start-Process "vscode://anthropic.claude-code/open"
> ```
>
> `cmd.exe` では、`start` は最初の引用符付き引数をウィンドウタイトルとして扱うため、URL の前に空のタイトルを渡します。
>
> ```cmd theme={null}
> start "" "vscode://anthropic.claude-code/open"
> ```

ハンドラーは 2 つのオプションのクエリパラメーターを受け付けます。

| パラメーター | 説明 |
| - | - |
| `prompt` | プロンプトボックスに事前入力するテキスト。URL エンコードされている必要があります。プロンプトは事前入力されますが、自動的には送信されません。 |
| `session` | 再開するセッションの ID。VS Code で開いているフォルダーのセッションを指定します。Claude Code v2.1.300 以降では、そのフォルダーのリポジトリのメインチェックアウトまたは [worktree](https://code.claude.com/docs/ja/worktrees.md) のセッションも再開できます。セッションが見つからない場合は、代わりに新しい会話が開始されます。セッションがすでにタブで開いている場合は、そのタブにフォーカスが移ります。セッション ID をプログラムで取得するには、[会話を続ける](https://code.claude.com/docs/ja/headless.md#continue-conversations)を参照してください。 |

たとえば、「review my changes」が事前入力されたタブを開くには次のようにします。

```text theme={null}
vscode://anthropic.claude-code/open?prompt=review%20my%20changes
```

拡張機能は `vscode://anthropic.claude-code/install-plugin` も処理します。これは[特定のプラグインを対象にプラグインダイアログを開きます](#share-a-plugin-install-link)。VS Code タブではなくターミナルセッションを起動するには、CLI の `claude-cli://` ハンドラーを使用します。[リンクからセッションを起動する](https://code.claude.com/docs/ja/deep-links.md)を参照してください。

## 設定を構成する

拡張機能は、VS Code の拡張機能設定と Claude Code の設定ファイルで構成します：

* VS Code の**拡張機能設定**：VS Code 内での拡張機能の動作を制御します。`Cmd+,`（Mac）または `Ctrl+,`（Windows/Linux）で開き、**Extensions > Claude Code** に移動します。
* `~/.claude/settings.json` の **Claude Code 設定**：拡張機能と CLI の間で共有されます。許可するコマンド、環境変数、フック、MCP サーバーに使用します。Claude Code v2.1.283 以降では、会話が開始される権限モードを決める入力の 1 つにもなります。それより前のバージョンでは、Pro、Max、Ultra、Team プランでのみ該当します。順序については[権限モードを切り替える](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を参照してください。詳細は[設定](https://code.claude.com/docs/ja/settings.md)を参照してください。

> [!TIP]
>
> `settings.json` に `"$schema": "https://json.schemastore.org/claude-code-settings.json"` を追加すると、利用可能なすべての設定について、VS Code 上で直接オートコンプリートとインライン検証を利用できます。

### 拡張機能設定

VS Code は `initialPermissionMode` をユーザー設定から読み取り、ワークスペースの値は無視します。v2.1.225 より前は、VS Code はこの設定のデフォルトを `default` とし、ワークスペースの値を適用していました。

| 設定 | デフォルト | 説明 |
| - | - | - |
| `useTerminal` | `false` | グラフィカルパネルの代わりにターミナルモードで Claude を起動します |
| `initialPermissionMode` | - | 新しい会話の承認プロンプトを制御します：`default`、`plan`、`acceptEdits`、または `bypassPermissions`。`manual` は `default` のエイリアスで、モードインジケーターで **Manual** と表示されるモードを選択します。未設定のままにすると、拡張機能は[権限モードを切り替える](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)で説明されているとおりに開始時の権限モードを選択します。 |
| `preferredLocation` | `panel` | Claude を開く場所：`sidebar`（右側）または `panel`（エディタータブ） |
| `lockEditorGroups` | `true` | [Claude がタブ用に開始したエディターグループをロック](#choose-where-claude-lives)し、Claude タブにフォーカスがある間に開いたファイルが別のグループで開くようにします。Claude Code v2.1.274 以降が必要です |
| `openSessionsInActiveGroup` | `false` | Claude タブを持つエディターグループがない場合、セッションリストから開くタブにアクティブなグループを使用します。Claude Code v2.1.335 以降が必要です |
| `autosave` | `true` | Read、Edit、Write ツールが実行される前にファイルを自動保存します |
| `attachOpenFile` | `true` | エディターで開いているファイルをメッセージに追加し、プロンプトボックスに表示します。オフにすると、ファイルはテキストを選択した場合にのみ、そのテキストと一緒に追加されます。Claude Code v2.1.271 以降が必要です |
| `attachSelection` | `true` | エディターで選択したテキストをメッセージに追加し、プロンプトボックスに表示します。オフにしても、[選択範囲を @-メンションとして追加](#automatic-context-from-your-selection-and-open-file)することはできます。Claude Code v2.1.300 以降が必要です |
| `showFixActions` | `true` | エディターのエラー、警告、失敗したテストに **Fix with Claude Code** を表示します。これを選択すると、修正リクエストがプロンプトボックスに入力されます。Claude Code v2.1.331 以降が必要です |
| `useCtrlEnterToSend` | `false` | プロンプトの送信に Enter の代わりに Ctrl/Cmd+Enter を使用します |
| `scrollToBottomOnSend` | `true` | メッセージを送信したときに会話を最下部までスクロールします。オフにすると、会話は表示していた位置のままになります。Claude Code v2.1.275 以降が必要です |
| `pinPrompt` | `true` | Claude の応答をスクロールしている間、自分のメッセージを上部に固定したままにします。Claude Code v2.1.330 以降が必要です |
| `showMessageTimestamps` | `true` | 各メッセージの送信日時を表示します。日付が変わる箇所には日付行が表示されます。Claude Code v2.1.284 以降が必要です。v2.1.290 より前はデフォルトが `false` でした |
| `promptSuggestions` | `true` | Claude が応答した後、チャットパネルのプロンプトボックスに[次のプロンプトの提案](#use-or-turn-off-suggested-prompts)を表示します。Claude Code v2.1.326 以降が必要です |
| `spinnerVerbs` | `{"mode": "append", "verbs": []}` | ターンの実行中に会話のスピナーが順番に表示する動詞を設定します。CLI の [`spinnerVerbs`](https://code.claude.com/docs/ja/settings-reference#spinnerverbs) と同じ `mode` および `verbs` フィールドを使用します。 |
| `escapeStopsClaude` | `true` | `Esc` でターンの途中の Claude を停止します。オフにすると、代わりに **Stop** をクリックします。`Esc` は引き続きメニューを閉じ、権限リクエストや質問を拒否します。Claude Code v2.1.330 以降が必要です |
| `contextUsageThreshold` | `50` | コンテキスト使用量がこのパーセンテージを超えたときに、コンテキストインジケーターを表示します。Claude Code v2.1.330 以降が必要です |
| `enableNewConversationShortcut` | `false` | Cmd/Ctrl+N で新しい会話を開始できるようにします |
| `enableReopenClosedSessionShortcut` | `true` | Cmd/Ctrl+Shift+T で、[最後に閉じた Claude セッションタブを再度開きます](#vs-code-commands-and-shortcuts)。 |
| `archiveInactiveSessions` | `14` | アクティビティがないままこの日数が経過すると、[セッションを自動的にアーカイブ](#resume-past-conversations)します：`1`、`2`、`7`、または `14`。`0` に設定するとオフになります。Claude Code v2.1.265 以降が必要です |
| `continueAfterReload` | `true` | ウィンドウの再読み込み後、Claude は復元されたセッションで[中断されたステップを続行](#continue-conversations-after-a-reload)します。Claude Code v2.1.274 以降が必要です |
| `hideOnboarding` | `false` | オンボーディングチェックリスト（卒業帽アイコン）を非表示にします |
| `focusView` | `false` | ツール呼び出し、ツールの結果、思考を展開可能な行の中に隠し、ユーザーのプロンプトと Claude の応答だけを残します。Claude の最新の To-Do リストは表示されたままになります。これには Claude Code v2.1.225 以降が必要です。コマンドメニューから Focus view を切り替えることもできます。Claude Code v2.1.221 以降が必要です |
| `newLook` | [インストールによって異なります](#turn-the-new-look-on-or-off) | [チャットパネルとセッションリストのデザインを切り替えます](#turn-the-new-look-on-or-off)。ウィンドウの再読み込みと Claude Code v2.1.333 以降が必要です |
| `respectGitIgnore` | `true` | `.gitignore` のパターンに一致するファイルを、ワークスペース相対パスの @-メンション候補および[選択コンテキスト](#selected-text-from-excluded-or-ignored-files)から除外します |
| `usePythonEnvironment` | `true` | Claude の実行時にワークスペースの Python 環境をアクティブ化します。Python 拡張機能が必要です。 |
| `environmentVariables` | `[]` | Claude プロセスの環境変数を設定します。共有する構成には、代わりに Claude Code 設定を使用してください。[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) のエントリは、値が絶対パスの場合にのみ適用されます。拡張機能は `~` を展開せず、相対パスの値は無視します。 |
| `disableLoginPrompt` | `false` | 認証プロンプトをスキップします（サードパーティプロバイダーの構成向け） |
| `allowDangerouslySkipPermissions` | `false` | モードセレクターに Bypass permissions を追加します。インターネットにアクセスできないサンドボックスでのみ使用してください。 |
| `claudeProcessWrapper` | - | Claude プロセスの起動に使用する実行ファイルです。バンドルされたバイナリのパスが存在する場合は、引数として渡されます。拡張機能のビルドにお使いのプラットフォーム用のバイナリが含まれていない場合は、別途インストールした `claude` バイナリを設定してください。 |

## サードパーティプロバイダーを使用する

デフォルトでは、Claude Code は Anthropic の API に直接接続します。Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry を使用して Claude にアクセスしている場合は、代わりにそのプロバイダーを使用するように拡張機能を設定します。

**1. ログインプロンプトを無効にする**

[Disable Login Prompt 設定](vscode://settings/claudeCode.disableLoginPrompt)を開き、チェックボックスをオンにします。

Mac では `Cmd+,`、Windows/Linux では `Ctrl+,` を押して VS Code の設定を開き、「Claude Code login」を検索して **Disable Login Prompt** をオンにすることもできます。

**2. プロバイダーを設定する**

使用しているプロバイダーのセットアップガイドに従ってください。

* [Amazon Bedrock での Claude Code](https://code.claude.com/docs/ja/amazon-bedrock.md)
* [Google Cloud の Agent Platform での Claude Code](https://code.claude.com/docs/ja/google-vertex-ai.md)
* [Microsoft Foundry での Claude Code](https://code.claude.com/docs/ja/microsoft-foundry.md)

`CLAUDE_CODE_USE_FOUNDRY` などのプロバイダー変数は `~/.claude/settings.json` の [`env`](https://code.claude.com/docs/ja/settings-reference#env) ブロックで設定してください。これにより、VS Code 拡張機能と CLI の間でそれらが共有されます。

サードパーティプロバイダーを使用している場合、プランの使用量バー、[音声入力](https://code.claude.com/docs/ja/voice-dictation.md)、[クラウドセッション](#resume-cloud-sessions-from-claude-ai)用の Cloud タブなど、claude.ai アカウントを必要とする機能は拡張機能で提供されません。これらのサインイン方法で Account & usage ダイアログに何が表示されるかについては、[アカウントと使用量を確認する](#check-account-and-usage)を参照してください。

以前の `/login` で残った claude.ai のサインインは使用されません。拡張機能はどのリクエストでもそれを送信しません。

## Claude apps gateway にサインインする

マシンの設定で[ゲートウェイが指定](https://code.claude.com/docs/ja/claude-apps-gateway#set-the-gateway-url)されていれば、Claude Code パネルから [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) にサインインできます。Claude Code v2.1.316 以降が必要です。

1. パネルがチャットの画面で開いた場合は、プロンプトボックスに `/` と入力し、**Sign in to Cloud gateway** を選択します。これが表示されない場合は、**Switch account** を選択します。
2. サインイン画面で **Cloud gateway** をクリックします。
3. 表示されたゲートウェイ URL と証明書フィンガープリント（表示された場合）を、管理者が公開しているものと照合します。いずれかが異なる場合は、**Cancel sign-in** をクリックして管理者に連絡してください。一致している場合は、URL については **Sign in** を、フィンガープリントについては **Yes, trust this gateway** をクリックします。
4. ブラウザで開いたページで、コードがパネルに表示されているものと一致することを確認します。一致している場合は、そのまま進んで職場のアカウントでサインインします。一致していない場合は、ページを閉じて管理者に連絡してください。

サインイン画面に `managed by your organization and must be completed in the terminal.` で終わるメッセージが表示された場合は、拡張機能を更新してください。メッセージが消えない場合、または更新したくない場合は、[CLI をインストール](https://code.claude.com/docs/ja/setup.md)し、**Run `claude` in terminal** をクリックして、そこで `/login` を実行します。

## スクリーンリーダーを使用する

拡張機能のチャットパネルはスクリーンリーダーに対応しています。何かをオンにする必要はありません。拡張機能は、視覚的な変化を伴わずに、すべてのユーザーに対して会話のアクティビティを読み上げます。これは、ターミナルインターフェイスを調整する CLI のオプトイン方式の[スクリーンリーダーモード](https://code.claude.com/docs/ja/accessibility.md)とは別のものです。

チャットパネルでのスクリーンリーダーのサポートには、Claude Code v2.1.236 以降が必要です。

会話中、拡張機能は次の内容を読み上げます。

* **Claude の返信**: 拡張機能は各返信を完了時に 1 回だけ読み上げ、テキストのストリーミング中は何も読み上げません。スクリーンリーダーは、コードブロックを行数の要約として、リンクをラベルで、テーブルをセルごとに読み上げます。返信の全文はトランスクリプトで引き続き読むことができます。
* **権限リクエストと質問**: 拡張機能は、権限プロンプトが表示されたときに、Claude が使用しようとしているツール名を含めてリクエストを読み上げます。Claude がユーザーに質問したときや、Claude がプランを完成させてユーザーのレビューを待っているときも、同様に読み上げます。
* **ステータスの変化**: 拡張機能は、Claude が作業を開始したとき、Claude がユーザーの入力を受け付ける準備ができたとき、Claude Code が会話のコンパクト化を開始したときに読み上げます。セッションの [SessionStart](https://code.claude.com/docs/ja/hooks.md#sessionstart) フックがまだ実行中のときにプロンプトを送信すると、スクリーンリーダーは「Running start-up hooks.」とも読み上げます。
* **キューに入れられたメッセージ**: Claude の作業中にメッセージを送信すると、拡張機能はそのメッセージについて「Message queued.」と読み上げます。
* **エラーとモデルのプロンプト**: 拡張機能は会話中のエラーを読み上げるほか、[使用クレジットの同意プロンプト](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits)や[フラグ付きリクエストのプロンプト](https://code.claude.com/docs/ja/model-config.md#ask-before-switching)が表示されたときにも読み上げます。

Claude の作業中は、スクリーンリーダーが進行状況スピナーのアニメーションの代わりにテキストラベルを読み上げます。

### キーボードからチャットパネルを使用する

トランスクリプト内の各ターンは、そのターンを開始したプロンプトでラベル付けされた、視覚的に非表示の見出しで始まります。スクリーンリーダーの見出しナビゲーションを使用して、ターン間を移動できます。

ターン内を移動すると、スクリーンリーダーは現在どちらのメッセージにいるかを読み上げます。

* **ユーザーのメッセージ**: 「You」
* **Claude のメッセージ**: 「Claude」
* **ツールのステップ**: 「Claude」とツール名（例: 「Claude, Bash」）
* **思考ブロック**: 「Claude, thinking」

拡張機能はトランスクリプトをラベル付きのリージョンとして公開しているため、`Tab` でトランスクリプト自体にフォーカスを移動し、自分のペースで読むこともできます。代わりに最新のメッセージや待機中の権限プロンプトにフォーカスを移動するには、[コマンドパレット](#vs-code-commands-and-shortcuts)から **Claude Code: Focus Last Message** を実行します。

権限プロンプトの選択肢が権限ルールやディレクトリアクセスを保存するものである場合、そのラベルには「all projects」や「this session」など、承認の保存先が示されます。保存先は、キーボードまたはクリックで変更できます。

* その選択肢にフォーカスした状態で、`Left` または `Right` の矢印キーを押します。拡張機能は、移動先の保存先をそれぞれ読み上げます。矢印キーを使用するには、Claude Code v2.1.268 以降が必要です。
* ラベル内の保存先をクリックします。

## VS Code 拡張機能と Claude Code CLI の比較

Claude Code は、VS Code 拡張機能（グラフィカルパネル）と CLI（ターミナルのコマンドラインインターフェース）の両方で利用できます。一部の機能は CLI でのみ利用できます。CLI 専用の機能が必要な場合は、VS Code の統合ターミナルで `claude` を実行してください。これには [スタンドアロン CLI のインストール](https://code.claude.com/docs/ja/setup.md) が必要です。拡張機能は `claude` を PATH に追加しません。[VS Code で CLI を実行する](#run-cli-in-vs-code)を参照してください。

| 機能 | CLI | VS Code 拡張機能 |
| - | - | - |
| コマンドとスキル | [すべて](https://code.claude.com/docs/ja/commands.md) | 一部（`/` を入力すると利用可能なものを確認できます） |
| MCP サーバーの設定 | はい | はい：チャットパネルで `/mcp` を使用して[サーバーを追加・管理](#connect-to-external-tools-with-mcp)できます |
| チェックポイント | はい | はい |
| `!` Bash ショートカット | はい | いいえ |

### VS Code で CLI を実行する

VS Code から離れずに CLI を使用するには、Windows/Linux では `` Ctrl+` ``、Mac では `` Cmd+` `` を押して統合ターミナルを開き、`claude` を実行します。

差分の表示や診断情報の共有などの機能を利用するには、統合ターミナルまたは外部ターミナルから CLI を拡張機能に接続します。

* **統合ターミナル**：[拡張機能をインストール](#install-the-extension)してから `claude` を起動します。CLI は自動的に接続されます。Claude Code v2.1.318 以降では拡張機能が自動的にインストールされないため、インストールするまでは `/ide` で「No available IDEs detected」と表示され、`/status` では IDE が「Not connected」と表示されます。
* **外部ターミナル**：Claude Code 内で `/ide` を実行して VS Code に接続します。拡張機能なしで VS Code が実行されている場合、[`autoInstallIdeExtension`](https://code.claude.com/docs/ja/settings-reference#autoinstallideextension) をオフにしていない限り、`/ide` によって拡張機能がインストールされます。

拡張機能をインストールしても、`claude` はシェルの PATH に追加されません。拡張機能はチャットパネル用に CLI の専用コピーを同梱していますが、ターミナルで `claude` と入力するには [スタンドアロン CLI のインストール](https://code.claude.com/docs/ja/setup.md) が必要です。一度インストールすれば、`claude mcp add` や `claude --resume` を含むこのページのコマンドが任意のターミナルで動作します。インストール後も `claude` が見つからない場合は、[PATH を確認してください](https://code.claude.com/docs/ja/troubleshoot-install.md#verify-your-path)。

### 拡張機能と CLI を切り替える

拡張機能と CLI は同じ会話履歴を共有します。拡張機能での会話を CLI で続けるには、ターミナルで `claude --resume` を実行します。インタラクティブな選択画面が開き、会話を検索して選択できます。

## MCP で外部ツールに接続する

MCP（Model Context Protocol）サーバーは、Claude に外部ツール、データベース、API へのアクセスを提供します。

VS Code を離れずに MCP サーバーを管理するには、チャットパネルで `/mcp` と入力します。開いたダイアログから、次の操作を行えます。

* サーバーを追加する
* ローカル、ユーザー、またはプロジェクトの[スコープ](https://code.claude.com/docs/ja/mcp.md#mcp-installation-scopes)に保存されたサーバーを削除する
* サーバーを有効化または無効化する
* サーバーに再接続する
* OAuth 認証を管理する

ダイアログでサーバーを追加および削除するには、Claude Code v2.1.261 以降が必要です。

VS Code の統合ターミナル（`` Ctrl+` `` または `` Cmd+` ``）で `claude mcp add` を実行することもできます。ダイアログとターミナルのコマンドは同じ MCP 設定に保存され、どちらからの変更も、その後に開始する会話で有効になります。以下の例では、ヘッダーとして渡される[個人用アクセストークン](https://github.com/settings/personal-access-tokens)で認証する GitHub のリモート MCP サーバーを追加します。

```bash theme={null}
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

`YOUR_GITHUB_PAT` を個人用アクセストークンに置き換えてください。`claude mcp add` コマンドは認証情報を検証せずに設定を保存するため、ここではプレースホルダーの値も受け入れられますが、後でサーバーへの接続に失敗します。接続を確認するには、新しい会話を開始して `/mcp` と入力し、サーバーに **Connected** と表示されていることを確認します。認証情報が正しくないサーバーには **Failed** と表示されます。

設定が完了したら、Claude にツールを使用するよう依頼します（例：「Review PR #456」）。

> [!NOTE]
>
> 接続するサーバーを見つけるには、[MCP サーバーを見つけてビルドする](https://code.claude.com/docs/ja/mcp.md#find-and-build-mcp-servers)を参照してください。

## 組み込みの IDE MCP サーバー

拡張機能が有効な間は、ローカルの MCP サーバーが実行され、CLI は自動的にそのサーバーに接続します。このサーバーを通じて、CLI は次のことを行います。

* VS Code のネイティブ差分ビューアーで差分を開く
* `@` メンションのために現在の選択範囲を読み取る
* Jupyter ノートブックで作業している場合に、VS Code にセルの実行を依頼する

このサーバーの名前は `ide` で、設定する項目が何もないため `/mcp` には表示されません。ただし、組織で `PreToolUse` フックを使用して MCP ツールの許可リストを管理している場合は、このサーバーの存在を把握しておく必要があります。

**選択範囲と開いているファイルのコンテキスト。** 接続中、CLI は送信する各プロンプトに、現在のエディターの選択範囲とアクティブなファイルのパスをコンテキストとして含めます。このとき、トランスクリプトには `⧉ Selected N lines from <file>` という行が表示されます。次の場合には、このコンテキストが変わります。

* **[Attach Selection 設定](#keep-your-selection-and-open-file-out-of-your-messages)がオフの場合**: CLI は選択範囲をコンテキストとして含めません。
* **Attach Open File 設定がオフの場合**: CLI は、選択範囲も含める場合にのみ、アクティブなファイルのパスを含めます。
* **キューに入れたメッセージ**: [Claude の作業中にメッセージをキューに入れた](https://code.claude.com/docs/ja/interactive-mode.md#queue-messages-while-claude-works)場合、その後に何を選択しても、`Enter` を押した時点の選択範囲が保持されます。
* **機密ファイル**: `.env` などの機密ファイルを除外するには、そのパスに対する [`Read` 拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)を追加します。一致する拒否ルールがあると、そのファイルの選択テキストと開いているファイルの通知のどちらも Claude に届かなくなります。

**トランスポートと認証。** サーバーは `127.0.0.1` の 10000〜65535 の範囲のランダムなポートにバインドされ、ポートは設定できません。トランスポートと認証トークンは次のように動作します。

* **トランスポート**: 暗号化されていない `ws://` です。ソケットはループバック専用であるため、通信を傍受できるプロセスであればロックファイルからトークンも読み取れます。そのため、TLS を使用しても保護は強化されません。
* **認証トークン**: 拡張機能が有効化されるたびに新しいランダムな認証トークンが生成され、`~/.claude/ide/<port>.lock` のロックファイルに書き込まれます。CLI が接続するには、このトークンを `X-Claude-Code-Ide-Authorization` ヘッダーとして提示する必要があります。
* **ロックファイルの権限**: ロックファイルは `0700` のディレクトリ内で `0600` の権限を持つため、VS Code を実行しているユーザーだけが読み取れます。`CLAUDE_CONFIG_DIR` が設定されている場合、ロックファイルは代わりに `$CLAUDE_CONFIG_DIR/ide/` に書き込まれます。

**モデルに公開されるツール。** サーバーのツールのうち、モデルから見えるのは 2 つだけです。残りは、ツールリストが Claude に届く前に CLI によって除外されます。

| ツール名（フックから見た名前） | 機能 | 読み取り専用 |
| - | - | - |
| `mcp__ide__getDiagnostics` | 言語サーバーの診断情報（VS Code の Problems パネルに表示されるエラーと警告）を返します。必要に応じて 1 つのファイルに範囲を限定できます。 | はい |
| `mcp__ide__executeCode` | アクティブな Jupyter ノートブックのカーネルで Python コードを実行します。後述の確認フローを参照してください。 | いいえ |

**チャットパネルでの診断情報。** Claude Code v2.1.285 以降のチャットパネルでは、Claude は `claude-vscode` という名前の別の組み込みサーバーを通じて VS Code の Problems パネルを読み取ります。Claude は、1 つのファイル、または VS Code が診断情報を持つすべてのファイルについて、現在のエラーと警告をこのサーバーに問い合わせることができます。

フックと権限ルールからは、チャットパネルの診断ツールは `mcp__claude-vscode__getDiagnostics` として見えます。CLI とチャットパネルの両方の診断情報を対象にするには、フックまたはルールで `mcp__ide__getDiagnostics` と `mcp__claude-vscode__getDiagnostics` の両方を指定してください。

次の `settings.json` の例では、[拒否ルール](https://code.claude.com/docs/ja/permissions.md#mcp)で両方のツールを名前で指定してブロックしています。

```json theme={null}
{
  "permissions": {
    "deny": [
      "mcp__ide__getDiagnostics",
      "mcp__claude-vscode__getDiagnostics"
    ]
  }
}
```

**Jupyter での実行は必ず事前に確認されます。** `mcp__ide__executeCode` が何かを暗黙のうちに実行することはありません。各呼び出しは次の手順を経ます。

1. コードがアクティブなノートブックの末尾に新しいセルとして挿入されます。
2. VS Code がそのセルを表示位置までスクロールします。
3. ネイティブの Quick Pick で **Execute** または **Cancel** を選択するよう求められます。

キャンセルするか、`Esc` でピッカーを閉じると、Claude にエラーが返され、何も実行されません。また、アクティブなノートブックがない場合、Jupyter 拡張機能（`ms-toolsai.jupyter`）がインストールされていない場合、またはカーネルが Python でない場合、ツールは実行自体を拒否します。

> [!NOTE]
>
> Quick Pick による確認は `PreToolUse` フックとは別のものです。`mcp__ide__executeCode` を許可リストに登録すると、Claude はセルの実行を*提案*できるようになります。*実際に*実行できるようにするのは、VS Code 内の Quick Pick です。

## よくある問題の解決

サインイン、ネットワーク、起動時のエラーについては、インストールのトラブルシューティングページとエラーリファレンスページにそれぞれ専用の項目があります。

次の表は、メッセージと症状から該当する項目へのリンクをまとめたものです。

| 表示される内容 | 参照先 |
| - | - |
| サインイン後に `API Error: 403 Request not allowed` が表示される | [403 Forbidden after login](https://code.claude.com/docs/ja/troubleshoot-install.md#403-forbidden-after-login) |
| `Not logged in · Please run /login` | [Claude Code パネルでサインインを求められる](#the-claude-code-panel-asks-you-to-sign-in) |
| すでにサインインしたのに再度サインインを求められる | [Not logged in or token expired](https://code.claude.com/docs/ja/troubleshoot-install.md#not-logged-in-or-token-expired) |
| `managed by your organization and must be completed in the terminal.` で終わるメッセージ | [Claude apps ゲートウェイにサインインする](#sign-in-to-a-claude-apps-gateway) |
| クラウドプロバイダーの認証情報がターミナルでは機能するが拡張機能では機能しない | [Bedrock、Agent Platform、または Foundry の認証情報が読み込まれない](https://code.claude.com/docs/ja/troubleshoot-install.md#bedrock-agent-platform-or-foundry-credentials-not-loading) |
| `SSL certificate verification failed` または `Self-signed certificate detected` | [SSL 証明書エラー](https://code.claude.com/docs/ja/errors.md#ssl-certificate-errors) |
| プロキシの背後で `Dictation error: Couldn’t connect to the speech service` が表示される | [TLS インスペクションを行うプロキシの背後で音声入力または Cloud タブが失敗する](#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy) |
| `Dictation error: WebSocket error:` に続いて `unable to get local issuer certificate` などの証明書エラーが表示される | [TLS インスペクションを行うプロキシの背後で音声入力または Cloud タブが失敗する](#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy) |
| プロキシの背後の Cloud タブで `Cloud sessions could not be loaded` / `Cloud sessions could not be read right now` / `Your organization's policy could not be checked` / `Couldn’t load cloud sessions` / `Remote server is not connected` が表示される | [TLS インスペクションを行うプロキシの背後で音声入力または Cloud タブが失敗する](#dictation-or-the-web-tab-fails-behind-a-tls-inspecting-proxy) |
| `Claude Code process exited with code 1` またはその他のコード | [Claude Code process exited with code N](https://code.claude.com/docs/ja/errors.md#claude-code-process-exited-with-code-n) |
| `Claude Code didn’t finish starting in time` / `Claude Code did not finish starting` / `Subprocess initialization did not complete within 60000ms` | [Subprocess initialization did not complete within 60000ms](https://code.claude.com/docs/ja/errors.md#subprocess-initialization-did-not-complete-within-60000ms) |
| `Could not locate the Claude CLI on PATH` | [Could not locate the Claude CLI on PATH](https://code.claude.com/docs/ja/errors.md#could-not-locate-the-claude-cli-on-path) |
| `The connection to Claude Code ended. Your message may not have been processed` / `The connection to Claude Code ended before this message completed` | [The connection to Claude Code ended](https://code.claude.com/docs/ja/errors.md#the-connection-to-claude-code-ended-before-this-message-completed) |
| `The Claude Code program for this computer, the <build> build, could not be found` / `Claude Code couldn’t start. The program for this computer, the <build> build, couldn’t be found` | [The Claude Code program for this computer could not be found](https://code.claude.com/docs/ja/errors.md#the-claude-code-program-for-this-computer-could-not-be-found) |
| `Couldn’t set the model: Settings file is not valid JSON` / `Failed to set model: Settings file is not valid JSON` | [壊れた設定ファイルを修正する](https://code.claude.com/docs/ja/settings.md#fix-a-broken-settings-file) |
| VS Code の統合ターミナルで `claude` が見つからない | [VS Code で CLI を実行する](#run-cli-in-vs-code) |

### 拡張機能をインストールできない

* 互換性のあるバージョンの VS Code（1.94.0 以降）を使用していることを確認してください
* VS Code に拡張機能をインストールする権限があることを確認してください
* [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) から直接インストールしてみてください

### Claude Code パネルでサインインを求められる

Claude Code パネルは、サインイン済みの場合や、シェルに API キーを設定している場合でも、サインインを求めることがあります。

* **Not logged in · Please run /login が表示される**: 拡張機能は自動的にサインイン画面を再度開きます。表示されない場合は、コマンドパレットから **Developer: Reload Window** を実行してください。
* **シェルで `ANTHROPIC_API_KEY` を設定している**: VS Code がシェル環境を継承していない可能性があります。環境変数を継承するように、ターミナルから `code .` で VS Code を起動するか、Claude アカウントでサインインしてください。

### Spark アイコンが表示されない

Spark アイコンは、ファイルを開いているときに **Editor Toolbar**（エディターの右上）に表示されます。表示されない場合は、次の手順を試してください。

1. **ファイルを開く**: アイコンを表示するにはファイルを開いている必要があります。
2. **VS Code のバージョンを確認する**: 1.94.0 以降が必要です。**Help > About** で確認してください
3. **VS Code を再起動する**: コマンドパレットから「Developer: Reload Window」を実行します
4. **競合する拡張機能を無効にする**: 他の AI 拡張機能（Cline、Continue など）を一時的に無効にします
5. **ワークスペースの信頼を確認する**: 拡張機能は制限モードでは動作しません

Editor Toolbar のアイコンを使わずに Claude Code を開くには、[Status Bar、Activity Bar、またはコマンドパレット](#other-ways-to-open-claude-code)を使用してください。

### macOS で Cmd+Esc を押しても何も起こらない

macOS Tahoe 以降では、システムの Game Overlay ショートカットがデフォルトで `Cmd+Esc` に割り当てられており、キー入力が VS Code に届く前に横取りされます。このショートカットを解放するには、次の手順を実行します。

1. システム設定を開きます
2. キーボード、キーボードショートカット、ゲームコントローラの順に移動します
3. Game Overlay のチェックボックスをオフにします

または、拡張機能を別のキーに割り当て直すこともできます。VS Code の [Keyboard Shortcuts エディター](https://code.visualstudio.com/docs/configure/keybindings)（`Cmd+K Cmd+S`）を開き、`Claude Code: Focus Input` を検索して、新しいキーボードショートカットを割り当ててください。検索結果にこのコマンドが複数回表示される場合は、各行に同じキーボードショートカットを割り当ててください。

### プロンプトボックスで Ctrl+J を押すと改行が追加される

プロンプトボックスで `Ctrl+J` を押したときに改行が追加されないようにするには、Claude Code の `keybindings.json` ファイルで[キーの割り当てを解除](https://code.claude.com/docs/ja/keybindings.md#unbind-default-shortcuts)します。拡張機能がこのファイルを読み取るのはバージョン 2.1.309 以降のため、古い拡張機能を使用している場合は、まず Extensions ビューで更新してください。

この例は、キーの割り当てを解除する 1 つのエントリ（`Chat` ブロック内の `"ctrl+j": null`）のみを含むファイル全体です。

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

このファイルは Claude Code の設定ディレクトリに配置します。`CLAUDE_CONFIG_DIR` で移動していない限り、このディレクトリは `~/.claude` です。そこにファイルを作成するか、既存のファイルを更新してください。

* **`keybindings.json` がまだない**: 例とまったく同じ内容でファイルを作成します
* **`keybindings.json` に `Chat` ブロックがない**: 例の `Chat` ブロックを最上位の `bindings` 配列の任意の位置に追加します
* **`Chat` ブロックに `"ctrl+j"` の行がない**: そのブロックの `bindings` に `"ctrl+j": null` を追加します
* **`Chat` ブロックにすでに `"ctrl+j"` の行がある**: その行の値を `null` に変更します

ファイルを保存すると、プロンプトボックスで `Ctrl+J` を押しても改行は追加されなくなります。

それでもプロンプトボックスで `Ctrl+J` を押すと改行が追加される場合は、コマンドパレットから次の 2 つのコマンドを順番に実行してください。

1. **Developer: Reload Window** を実行し、プロンプトボックスでもう一度 `Ctrl+J` を押します
2. **Claude Code: Show Logs** を実行し、`Ctrl+J in the chat input still inserts a newline` を含む警告を探します。警告で示されたファイル内の、報告された問題を修正してファイルを保存し、もう一度 `Ctrl+J` を押します。

ログにそのような警告がない場合は、ファイルが Claude Code の設定ディレクトリにあること、およびその `Chat` ブロックで `"ctrl+j"` が `null` に設定されていることを確認してください。それでも `Ctrl+J` で改行が追加される場合は、[問題を報告](https://github.com/anthropics/claude-code/issues)してください。

### Claude Code パネルが空白になる、または読み込めない

Claude Code パネルは開くものの、プロンプトボックスも含めて何も表示されない場合は、Extensions ビューで拡張機能を v2.1.309 以降に更新してください。その後、コマンドパレットから **Developer: Reload Window** を実行します。`Claude Code couldn’t load` という通知が表示された場合は、通知に記載されている手順を順番に実行してください。

それでもパネルが読み込まれない場合は、拡張機能のログを開き、そのコピーを添えて[問題を報告](https://github.com/anthropics/claude-code/issues)してください。

* **v2.1.309 以降でも空白のまま**: コマンドパレットから **Claude Code: Show Logs** を実行してログを開きます
* **通知の手順で解決しなかった**: 通知の **Show logs** をクリックしてログを開きます

### 再開した会話が最初は空白になる

[過去の会話を再開](#resume-past-conversations)したときや、会話が[リロード後に復元](#continue-conversations-after-a-reload)されたとき、その会話の Claude Code プロセスが起動している間はメッセージが空白のままになることがあります。約 1 秒後、空白部分に `Waiting for your plugins…` または `Starting Claude Code…` が表示されます。

何もする必要はありません。プロセスが起動し、事前にメッセージを確認する必要のあるプラグインがないことが確認されると、メッセージが表示されます。起動に時間がかかる場合は 20 秒後に表示されます。

### リロードで会話が再度開かれるたびにパネルが応答しなくなる

リロードして会話が復元されるたびに、パネル全体がクラッシュする、フリーズする、または `Something went wrong` のみが表示される場合は、拡張機能を v2.1.301 以降に更新してください。その後、もう一度ウィンドウをリロードするか VS Code を再起動します。会話を開く処理が 2 回連続で完了しなかった場合は、その会話の代わりに新しいチャットが開き、[会話が再度開かれなかった](#a-conversation-was-not-reopened)ことを示す通知が表示されます。

### 数式が LaTeX のまま表示される

Claude の応答内の数式がまったく組版されない場合は、[数式のレンダリング](#latex-math-in-responses)にはバージョン 2.1.301 以降が必要なため、Extensions ビューで拡張機能のバージョンを確認してください。[ターミナルモード](#switch-to-terminal-mode)を使用している場合は、バージョンにかかわらず数式は組版されないため、[Use Terminal 設定](vscode://settings/claudeCode.useTerminal)のチェックを外して、Claude Code がチャットパネルで開くようにしてください。

周囲の数式は組版されているのに、1 つの数式だけが書かれたまま表示される場合は、次の原因を確認してください。

* **インライン数式がパネルで数式として扱われない**: 独立した行に置いた `$$` ブロックとしてもう一度送信するよう Claude に依頼してください。パネルは、`$…$` 区切り文字の間のテキストが次のいずれかに該当する場合、インライン数式を書かれたまま表示します。
  * 単純な算術式を超える内容なのに、`$O(n log n)$` のように、数式であることを示す `=`、`+`、`^` などの文字が含まれていない
  * `$30$` や `$1/N$` のように、数字で始まり、そのような文字が含まれていない
  * `$ x^2 $` のように、ドル記号の内側にスペースがある
  * v2.1.339 以降では 1,024 文字、それより前のバージョンでは 60 文字を超えている
  * 2 行にまたがっている。2 行にまたがる `\(…\)` の数式も組版されません。
* **数式に TeX の構文エラーがある**: エラーを修正して書き直すよう Claude に依頼してください。
* **数式でマクロを定義している**: `\newcommand` や `\def` などのマクロ定義を含む数式は、書かれたまま表示されます。マクロを使わずに書き直すよう Claude に依頼してください。
* **数式にエスケープされていない `%` が含まれている**: パーセント記号に `\%` を使って書き直すよう Claude に依頼してください。
* **数式が大きすぎる**: 8,192 文字を超える数式や、組版後の出力が TeX ソースよりもはるかに大きくなる数式は、書かれたまま表示されます。より小さな数式に分割するか、よりコンパクトに書くよう Claude に依頼してください。
* **数式が大量の数式の後にある**: 応答内の 1 つのテキストブロックでは、パネルは上限に達するまで数式を順番に組版します。上限を超える後続の数式は書かれたまま表示されます。必要な数式を単独でもう一度送信するよう Claude に依頼してください。

### TLS インスペクションを行うプロキシの背後で音声入力または Cloud タブが失敗する

TLS インスペクションを行うプロキシの背後で音声入力または Cloud タブが失敗する場合は、`~/.claude/settings.json` の `env` ブロックに [`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/ja/network-config#custom-ca-certificates) 変数を設定してください。変数には、プロキシのルート CA 証明書を含む PEM ファイルのパスを設定します。このファイルは IT チームから入手できます。マイクボタン、Cloud タブ、またはログに次のいずれかのメッセージが表示されていないか確認してください。

* **音声入力**: マイクボタンに `Dictation error: Couldn’t connect to the speech service` が表示されます。[コマンドパレット](#vs-code-commands-and-shortcuts)から **Claude Code: Show Logs** を実行し、出力内で `Speech-to-text error` を検索します。一致する最新の行に `unable to get local issuer certificate` などの証明書エラーが示されている場合は、プロキシの CA 証明書を追加してください。v2.1.336 より前は、ボタンに `Dictation error: WebSocket error:` に続けてエラーテキストが表示されていました。
* **[Cloud タブ](#resume-cloud-sessions-from-claude-ai)**: `Cloud sessions could not be loaded`、`Cloud sessions could not be read right now`、`Your organization's policy could not be checked` などのメッセージが表示されます。
* **ログの警告**: `an authority that Claude Code does not trust` を含む警告は、証明書エラーを示しています。TLS インスペクションを行うプロキシの背後では、`~/.claude/settings.json` の `env` に `NODE_EXTRA_CA_CERTS` を設定してください。v2.1.309 より前のバージョンでは、この警告はログに記録されません。

#### プロキシの CA 証明書を追加する

この修正には拡張機能バージョン 2.1.307 以降が必要なため、まず拡張機能を更新してください。次に、`NODE_EXTRA_CA_CERTS` に証明書ファイルのフルパスを `~` を使わずに設定します。Windows のパスの場合、`settings.json` では `C:\\certs\\example-ca.pem` のように各バックスラッシュを 2 つずつ記述してください。

> [!NOTE]
>
> WSL、SSH ホスト、開発コンテナ、またはその他のシステムに接続されたウィンドウでは、ローカルコンピューターではなく、そのシステム上で証明書ファイルを保存し、`~/.claude/settings.json` を編集してください。

この例では、Linux または macOS のパス `/etc/ssl/certs/example-ca.pem` にある証明書ファイルを指定しています。

```json ~/.claude/settings.json theme={null}
{
  "env": {
    "NODE_EXTRA_CA_CERTS": "/etc/ssl/certs/example-ca.pem"
  }
}
```

`settings.json` を保存してから、失敗した機能を再試行します。

* **音声入力**: 録音を開始します。
* **Cloud タブ**: コマンドパレットから **Developer: Reload Window** を実行し、タブを開きます。**Reconnect** が表示されている場合は、それをクリックします。

エラーが再発する場合は、**Claude Code: Show Logs** を実行し、出力内で `NODE_EXTRA_CA_CERTS` を検索してください。Claude Code が証明書ファイルを使用できない場合は、一致する行に示された理由を確認してください。

次の表は、`NODE_EXTRA_CA_CERTS` を設定した場所ごとの対処方法を示しています。

| 設定した場所 | 対処方法 |
| - | - |
| VS Code の起動時の環境 | 値を修正または削除してから、VS Code を再起動してください |
| `~/.claude/settings.json` の `env` | 値または値が指定するファイルを修正してから、失敗した機能を再試行してください |
| VS Code の [`claudeCode.environmentVariables`](#extension-settings) 設定、`~/.claude.json`、プロジェクトの `.claude/settings.json` または `.claude/settings.local.json`、または管理設定 | `~/.claude/settings.json` の `env` ブロックにも `NODE_EXTRA_CA_CERTS` 変数を設定してください。プロジェクト設定にある誤った値も修正し、管理設定にある誤った値は管理者に修正を依頼してください |

### Claude Code がまったく応答しない

Claude Code がプロンプトに応答しない場合は、次の手順を試してください。

1. **インターネット接続を確認する**: 安定したインターネット接続があることを確認してください
2. **新しい会話を開始する**: 新しい会話を開始して、問題が解消されないか確認してください
3. **CLI を試す**: ターミナルから `claude` を実行して、より詳細なエラーメッセージが表示されるか確認してください

問題が解決しない場合は、エラーの詳細を添えて [GitHub で issue を作成](https://github.com/anthropics/claude-code/issues)してください。

## 拡張機能のアンインストール

Claude Code 拡張機能をアンインストールするには：

1. Mac では `Cmd+Shift+X`、Windows/Linux では `Ctrl+Shift+X` を押して拡張機能ビューを開きます
2. 「Claude Code」を検索します
3. **Uninstall** をクリックします

アンインストール後に次のいずれかを行うと、拡張機能が再びインストールされます：

* VS Code の実行中に外部ターミナルから `/ide` を実行する
* v2.1.318 より前の Claude Code バージョンで、統合ターミナルから `claude` を起動する

拡張機能が再びインストールされないようにするには、次のいずれかを行ってください。すでに再インストールされている場合は、その後にもう一度アンインストールします：

* `~/.claude.json` で [`autoInstallIdeExtension`](https://code.claude.com/docs/ja/settings-reference#autoinstallideextension) を `false` に設定する
* [設定ファイル](https://code.claude.com/docs/ja/env-vars.md#in-settings-files)の `env` で [`CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定する
* 統合ターミナルから `/config` で **Auto-install IDE extension** をオフにする

拡張機能のデータも削除してすべての設定をリセットするには、使用しているプラットフォームに応じて拡張機能のストレージディレクトリを削除します。

macOS の場合：

```bash theme={null}
rm -rf ~/Library/"Application Support"/Code/User/globalStorage/anthropic.claude-code
```

Linux の場合：

```bash theme={null}
rm -rf ~/.config/Code/User/globalStorage/anthropic.claude-code
```

Windows の場合（PowerShell）：

```powershell theme={null}
Remove-Item -Recurse -Force "$env:APPDATA\Code\User\globalStorage\anthropic.claude-code"
```

その他のヘルプについては、[トラブルシューティングガイド](https://code.claude.com/docs/ja/troubleshooting.md)を参照してください。

## 次のステップ

VS Code で Claude Code のセットアップが完了したら、次のことを行いましょう：

* [一般的なワークフローを確認する](https://code.claude.com/docs/ja/common-workflows.md)ことで、Claude Code を最大限に活用できます
* [MCP サーバーをセットアップする](https://code.claude.com/docs/ja/mcp.md)ことで、外部ツールを使って Claude の機能を拡張できます。MCP サーバーの追加と管理は、チャットパネルで `/mcp` を使って行います。
* [Claude Code の設定を構成する](https://code.claude.com/docs/ja/settings.md)ことで、許可するコマンドやフックなどをカスタマイズできます。これらの設定は拡張機能と CLI の間で共有されます。
* Claude Code の[セキュリティ保護機能](https://code.claude.com/docs/ja/security.md)と[データの使用](https://code.claude.com/docs/ja/data-usage.md)を確認しましょう
