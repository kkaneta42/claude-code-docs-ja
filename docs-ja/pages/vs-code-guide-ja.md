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

# VS Code 拡張機能を使用する

> VS Code で Claude とチャットします。ファイルの追加、モデルの切り替え、編集の確認と取り消し、セッションの管理、MCP サーバー・プラグイン・Chrome への接続を行えます。

[VS Code 拡張機能をインストール](https://code.claude.com/docs/ja/vs-code.md#install-the-extension)してサインインすると、Claude とのチャット、編集内容の確認、セッションの管理、他のツールとの接続が行えるようになります。

## VS Code 拡張機能の構成要素

VS Code 拡張機能は、Claude と対話するチャットパネル、セッションの一覧、およびそれらを開くアイコンを追加します。

**番号付きの各部分にカーソルを合わせると、その役割が表示されます。**

![7 つの番号付き部分がある VS Code ウィンドウ：Activity Bar の Claude アイコン、セッション一覧、エディターの Claude アイコン、チャットパネル、Session history ボタン、プロンプトボックス、Status Bar の項目](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-window-parts.png?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=9beb86c5392ce34b9ecf911a98bbcc81)

次の表で、番号付きの各部分について説明します。

| 番号 | 部分 | 用途 |
| :- | :- | :- |
| 1 | Activity Bar の Claude アイコン | セッション一覧（2）を開く |
| 2 | [セッション一覧](#resume-past-conversations) | 開いているフォルダーの過去の会話と実行中の会話を確認する |
| 3 | エディターの Claude アイコン | ファイルを開いている状態でチャットパネル（4）を開く |
| 4 | [チャットパネル](#use-the-chat-panel) | [エディタータブまたはサイドバー](https://code.claude.com/docs/ja/vs-code-settings.md#choose-where-claude-lives)で Claude との会話を読む |
| 5 | [**Session history** ボタン](#resume-past-conversations) | 過去の会話を探す |
| 6 | [プロンプトボックス](#use-the-prompt-box) | プロンプトの入力、ファイルの添付、モデルの選択を行う |
| 7 | Status Bar の **Claude Code** | ファイルを開いているかどうかに関係なく、チャットパネル（4）を開く |

コマンドパレットからチャットパネルを開くこともできます。`Cmd+Shift+P`（Mac）または `Ctrl+Shift+P`（Windows/Linux）を押し、**Claude Code: Open in New Tab** を実行します。

> [!NOTE]
>
> スクリーンショットは、v2.1.339 時点のデスクトップ版 VS Code に初めてインストールした場合のデフォルトのデザインを示しています。チャットパネルの見た目が異なる場合は、[**New Look** 設定](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)をオンにしてください。

## Claude とチャットする

Claude とは[チャットパネル](#other-ways-to-open-claude-code)で対話します。チャットパネルには、プロンプトボックスの上に会話が表示されます。開くには、ファイルを開いてエディター右上の Claude アイコンをクリックします。

### ファイルの添付、モデルの切り替え、コマンドの実行

プロンプトボックスは、Claude へのメッセージを書き、会話を操作する場所です。チャットパネルの下部にあります。`Enter` を押すとプロンプトを送信し、`Shift+Enter` を押すと改行を追加します。

次の拡大図では、プロンプトボックス内のコントロールに番号を付けています。

![6 つの番号付きコントロールがあるプロンプトボックス：1 プラス、2 スラッシュ、3 モデル名、4 選択行数の横の X、5 モード名、6 送信矢印](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-prompt-box.png?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=5c3a168e3fc650b56d32482304b65a00)

次の表で、番号付きの各コントロールについて説明します。

| 番号 | コントロール | クリックすると |
| :- | :- | :- |
| 1 | **+** | [ファイルを添付する](#add-context-to-a-prompt) |
| 2 | **/** | [コマンドメニュー](https://code.claude.com/docs/ja/vs-code-settings.md#command-menu)を開き、コマンドの実行、設定の変更、[アカウントの切り替え](https://code.claude.com/docs/ja/vs-code.md#switch-accounts-or-sign-out)を行う |
| 3 | モデル名 | [モデルと思考量を変更する](#change-the-model-and-effort-level) |
| 4 | 選択行数の横の **X** | 選択した行を[メッセージから除外する](#keep-your-selection-and-open-file-out-of-your-messages) |
| 5 | **Auto** などのモード名 | [Claude が権限を求めるタイミングを選ぶ](#switch-permission-modes) |
| 6 | 矢印 | プロンプトを送信する |

Claude が作業中でプロンプトボックスが空のときは、矢印が応答を停止する **Stop** ボタンに変わります。Claude が[バックグラウンドで](#monitor-background-processes)開始した作業は、**Stop** をクリックした後も実行し続けることがあります。

### プロンプトにコンテキストを追加する

デフォルトでは、Claude はどのファイルを開いているかと、選択したテキストを確認できます。ファイル、行、ターミナル出力、添付ファイルは次の方法で追加できます。

* **ファイルまたはフォルダー**：プロンプトボックスに `@` と名前の一部を入力し、一致する候補を選択します。たとえば、`@auth` は `auth.js` と `AuthService.ts` に一致します。VS Code のエクスプローラーでファイルまたはフォルダーを右クリックし、**Claude Code: Add to Chat** を選択することもできます。
* **特定の行**：エディターで行を選択し、`Option+K`（Mac）または `Alt+K`（Windows/Linux）を押すと、`@app.ts#5-10` のような参照が挿入されます
* **ターミナル出力**：プロンプトボックスに `@terminal:` とターミナルのタイトルを入力します。スペースはアンダースコアに置き換えます
* **添付ファイル**：画像をプロンプトボックスに貼り付けるか、**+** ボタンをクリックして **Attach file** を選択します

エディターでテキストを選択すると、Claude は[そのテキストを確認でき](#keep-your-selection-and-open-file-out-of-your-messages)、プロンプトボックスには選択した行数が表示されます。

たとえば、次のスクリーンショットは Python ファイルで 2 行を選択した状態を示しています。

![Python ファイルの 2～3 行目が選択された VS Code エディターと、@ メンションの参照付きでそれらの行についての質問を表示しているチャットパネル](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-send-prompt.png?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=e5d82a9dea9aa87eacbad25420356940)

#### 選択範囲と開いているファイルをメッセージに含めない

選択範囲や開いているファイルのパスが自動的に送信されないようにするには、対応する VS Code の設定をオフにします。

* **選択したテキスト**：[Attach Selection 設定](vscode://settings/claudeCode.attachSelection)をオフにします。Claude Code v2.1.300 以降が必要です。1 つの選択範囲だけを除外するには、プロンプトボックスの行数の横にある **X** をクリックします。別のテキストを選択すると、行数の表示が戻ります。
* **開いているファイル**：[Attach Open File 設定](vscode://settings/claudeCode.attachOpenFile)をオフにします。Claude Code v2.1.271 以降が必要です。メッセージにそのファイル内で選択したテキストが含まれる場合を除き、ファイルは送信されません。

どちらの設定も、VS Code の統合ターミナルで [Claude Code CLI](https://code.claude.com/docs/ja/vs-code-settings.md#run-cli-in-vs-code) を実行する場合にも適用されます。[除外または無視された一部のファイルで選択したテキストを送信しない](https://code.claude.com/docs/ja/vs-code-settings.md#selected-text-from-excluded-or-ignored-files)のは、チャットパネルだけです。

### Claude にターミナルコマンドと開いているタブを読み取らせる

チャットパネルでは、Claude は VS Code の統合ターミナルで実行した内容と、開いているファイルを調べることができます。たとえば、出力を貼り付けずに「ビルドが失敗したのはなぜ？」と尋ねることができます。拡張機能のバージョン 2.1.339 以降が必要です。うまく動作しない場合は、[Claude がターミナルコマンドや開いているタブを確認できない](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#troubleshoot-access-to-your-terminal-and-tabs)を参照してください。

[ルールを追加](#control-access-to-your-terminal-and-tabs)しない限り、Claude が先に確認するかどうかは[権限モード](#switch-permission-modes)によって決まります。

* **Manual または Accept edits**：デフォルトで Claude が確認します。**Allow reading this terminal text?** プロンプトには、Claude が受け取るテキストが表示されます。
* **Auto、Plan、または Bypass permissions**：Claude が確認しない場合があります。[`Read` 拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)がある場合は、ターミナルを読み取る前に確認します。

> [!WARNING]
>
> ターミナル出力には、シークレットや、Claude から隠しているファイルの内容が含まれる場合があります。VS Code 拡張機能は Claude が調べる出力内のシークレットと思われるものをマスクしますが、一部を見逃す可能性があります。`Read` ルール、`Read` ツールの[フック](https://code.claude.com/docs/ja/hooks.md)、[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)はターミナルのテキストをフィルタリングしません。これらを使ってファイルを隠している場合は、[Claude が先に確認するように設定してください](#control-access-to-your-terminal-and-tabs)。

#### Claude が先に確認するようにする、またはターミナルとタブへのアクセスをオフにする

VS Code 拡張機能は、Claude Code CLI と同じ場所から[権限ルール](https://code.claude.com/docs/ja/permissions.md#mcp)を読み込みます。つまり、ユーザー、プロジェクト、ローカルの[設定ファイル](https://code.claude.com/docs/ja/settings.md#settings-files-and-who-they-affect)と、組織の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)です。Claude がターミナルを読み取る前やタブを一覧表示する前に確認するようにするには、使用するツールに対して `ask` ルールを追加します。ツールをオフにするには、`deny` ルールを追加します。

ルールでは次のツール名を使用します。

| ツール | Claude が受け取る内容 |
| - | - |
| `mcp__claude-vscode__getTerminalCommands` | ワークスペースフォルダー内で開始され、まだ開いているターミナルでの最近のコマンドと、その終了コードおよび出力の末尾 |
| `mcp__claude-vscode__getOpenEditors` | エディタータブにあるワークスペースファイルのパス、表示中の行番号、未保存の変更があるファイル |

ルールを追加するには、[プロンプトボックス](#use-the-prompt-box)に `/` と入力して **Permissions** を選択するか、`~/.claude/settings.json` を編集します。

そのファイルに次のルールを記述すると、Claude はターミナルを読み取る前に確認し、タブを一覧表示できなくなります。

```json theme={null}
{
  "permissions": {
    "ask": ["mcp__claude-vscode__getTerminalCommands"],
    "deny": ["mcp__claude-vscode__getOpenEditors"]
  }
}
```

アクティブなファイルと選択範囲は、これらのツールとは別に Claude に送られます。これを止めるには、[選択範囲と開いているファイルをメッセージに含めないようにします](#keep-your-selection-and-open-file-out-of-your-messages)。

### Claude の作業中にメッセージをキューに入れる

次のプロンプトをキューに入れるには、Claude の作業中に送信します。[キューに入れたメッセージ](https://code.claude.com/docs/ja/interactive-mode.md#queue-messages-while-claude-works)は、送信時の選択範囲を保持します。

### モデルと effort レベルを変更する

モデルを切り替えるには、[プロンプトボックス](#use-the-prompt-box)の下部にある現在のモデル名をクリックするか、そこに `/model` と入力します。開いたモデルピッカーには、モデルが対応している場合、次のコントロールもあります。

* **Effort**：[effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)を選択します。`max` レベルはこのセッションの間だけ有効で、それ以外のレベルはそのモデルのデフォルトになります。
* **Ultracode**：このスイッチをオンにすると、このセッション内の実質的なタスクごとに、Claude がマルチエージェントの[ワークフロー](https://code.claude.com/docs/ja/workflows.md#let-claude-decide-with-ultracode)を計画します。[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)が必要です。

[拡張思考](https://code.claude.com/docs/ja/model-config.md#extended-thinking)を使うと、Claude は複雑な問題の推論により多くの時間をかけられます。拡張思考をオフにできるモデルでこれをオフにするには、プロンプトボックスに `/` と入力し、**Thinking** スイッチをオフにします。

### Claude の応答を活用する

次の表は、会話の保存、検索、読み返し、会話についての質問の方法を示しています。`/` で始まるコマンドはプロンプトボックスに入力します。

| 目的 | 操作 |
| :- | :- |
| 応答をコピーする | 応答にカーソルを合わせて **Copy response** をクリックするか、最新の応答であれば `/copy` と入力します |
| 後で見返すために応答を保存する | 応答にカーソルを合わせて **Bookmark response** をクリックします。このセッションのブックマークを会話と並べて読み返すには、`/bookmarks` と入力して 1 つを選択します |
| 会話全体をプレーンテキストとしてコピーする、またはファイルに保存する | `/export` と入力します |
| 会話を検索する | チャットパネル内をクリックし、`Cmd+F`（Mac）または `Ctrl+F`（Windows/Linux）を押します。サイドバーでの検索には、[**New Look** 設定](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)と拡張機能のバージョン 2.1.339 以降が必要です |
| 会話に追加せずに[サイドクエスチョンをする](https://code.claude.com/docs/ja/interactive-mode.md#side-questions-with-%2Fbtw) | `/btw` と質問を入力します |
| ツール呼び出し、結果、思考を展開可能な行に折りたたむ | `/` と入力して **Focus view** を選択します |

### 応答内の図を表示する

Claude は、図のためのテキスト形式である [Mermaid](https://mermaid.js.org/) でフローチャートなどの図を書くことができます。コードではなく描画として表示するには、[**New Look** 設定](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)をオンにします。図の表示には VS Code 拡張機能のバージョン 2.1.334 以降が必要です。

### コンテキストの使用量とプロンプトキャッシュを確認する

プロンプトボックス内の 2 つのインジケーターで、会話がどの程度埋まっているか、応答のコストが高くなるのはいつかがわかります。

* **コンテキストインジケーター**：[コンテキストウィンドウ](https://code.claude.com/docs/ja/context-window.md)の使用量を示し、デフォルトでは半分を超えると表示されます。会話は、空きが必要になると自動的に[コンパクト化](https://code.claude.com/docs/ja/context-window.md#what-survives-compaction)されます。早めにコンパクト化するには、プロンプトボックスに `/compact` と入力します。
* **時計アイコン**：[プロンプトキャッシュの有効期限](https://code.claude.com/docs/ja/prompt-caching.md#check-the-prompt-cache-in-vs-code)を追跡します。期限が切れた後の次の応答は、遅くなりコストも高くなる可能性があります。

## 編集を制御して確認する

Claude の作業は 3 つの時点で確認できます。Claude が開始する前に[計画を承認する](#review-a-plan)、Claude が提案するたびに[各編集を確認する](#review-a-proposed-edit)、または作業後に[変更を読む](#review-a-sessions-changes)ことができます。編集を取り消すには、[ファイルを以前のメッセージまで巻き戻します](#rewind-with-checkpoints)。

### 権限モードを切り替える

[権限モード](https://code.claude.com/docs/ja/permission-modes.md)は、Claude が承認を求めるタイミングを制御します。切り替えるには、[プロンプトボックス](#use-the-prompt-box)の下部にある現在のモード名をクリックし、権限モードを選択します。

* **Auto**：ユーザーに確認する代わりに、別のモデルがほとんどのアクションをレビューします。何がレビューされブロックされるかについては、[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を参照してください。
* **Manual**：Claude はファイルの編集とほとんどのシェルコマンドの前に権限を求めます。
* **Plan**：Claude は実行しようとしている内容を説明し、変更を行う前にユーザーの承認を待ちます。
* **Accept edits**：Claude はワークスペース内の[ほとんどのファイル](https://code.claude.com/docs/ja/permission-modes.md#protected-paths)を確認なしで編集します。

新しい会話を開始するときの権限モードを変更するには、[VS Code 拡張機能が開始時の権限モードを選択する方法](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を参照してください。

### Claude が開始する前に計画を確認する

Claude が変更を行う前にアプローチについて合意するには、[権限モードを](#switch-permission-modes) **Plan** に切り替えてタスクを送信します。**Plan** への切り替えとタスクの送信を 1 回で行うには、プロンプトボックスに `/plan` とタスクを入力します。

次の例では、バグ修正を計画します。`/plan` の後のテキストを自分のタスクに置き換えてください。

```text wrap theme={null}
/plan 認証のバグを修正して
```

完成した計画は、Markdown ドキュメントとしてエディターで開きます。Claude が開始する前にフィードバックを伝えるには、計画にインラインコメントを追加します。その後、チャットパネルの承認プロンプトから計画を承認するか、フィードバックを送信します。plan モード中に計画を再度開くには、プロンプトボックスに `/plan` と入力します。

### 提案された編集を確認する

[Manual モード](#switch-permission-modes)のときのように、Claude がテキストファイルを編集する権限を求めると、エディタで差分が開きます。チャットパネルで **Yes** または **No** をクリックするまで、差分は開いたまま保存しないでください。差分を保存すると、誤って編集を承認してしまう可能性があります。差分を閉じると、加えた調整が失われたり、編集が拒否されたりする可能性があります。

たとえば、次のスクリーンショットは Python ファイルへの編集案と権限プロンプトを示しています。

![Claude が提案した変更の差分と、編集を行うかどうかを尋ねる権限プロンプトを表示している VS Code](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-edits.png?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=62a7d2e74725ba3803b5dcd022d55524)

編集は次の方法で調整できます。

* **一部の変更だけを残す**：変更が 100 件以下の差分では、変更の下にある **Accept this change** ボタンと **Reject this change** ボタンを使用します。[**New Look** 設定](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)がオンの場合、最初は 1 つの変更にだけボタンが表示され、判断するごとに次の変更へ移動します。
* **変更を書き直す**：差分内で入力します。

完了したら、チャットパネルで **Yes** をクリックして調整を反映した編集を適用するか、**No** をクリックして拒否します。

### Claude の編集後に変更を確認する

このセッションで Claude が編集したファイルを確認するには、コマンドパレットから **Claude Code: Review Session Changes** を実行します。読み取り専用の差分タブが開きます。シェルコマンドによってのみ変更されたファイルなど、一部のファイルはこのタブに表示されない場合があります。

### チェックポイントで巻き戻す

Claude によるファイルの編集を取り消すには、チャットパネルで編集の前に送信したメッセージにカーソルを合わせ、曲線矢印のボタンをクリックして **Rewind code to here** を選択します。[その他の巻き戻しオプション](https://code.claude.com/docs/ja/checkpointing.md#rewind-in-vs-code)と、[巻き戻しで取り消せないもの、または上書きされる可能性があるもの](https://code.claude.com/docs/ja/checkpointing.md#limitations)を参照してください。

### 変更をコミットしてプルリクエストを作成する

確認が終わったら、Claude に編集のコミットや[プルリクエストの作成](https://code.claude.com/docs/ja/common-workflows.md#create-pull-requests)を依頼します。

### Jupyter ノートブックを編集する

Claude に最新のセルを基に作業させるには、編集を依頼する前にノートブックを保存します。

Claude がコードセルを置き換えた後は、[セルを再実行して出力を復元します](https://code.claude.com/docs/ja/tools-reference.md#replacing-a-cell-clears-its-saved-outputs-in-the-file)。

## セッションとバックグラウンドタスクを管理する

Claude との各会話はセッションとして保存されるため、タスクに戻ったり、複数のタスクを並行して進めたりできます。

### 過去の会話を再開する

チャットパネル上部の **Session history** ボタンをクリックして過去の会話にアクセスし、1 つをクリックして再開します。ボタンが表示されない場合は、[Activity Bar](#other-ways-to-open-claude-code) の Claude アイコンをクリックしてセッション一覧を開きます。

たとえば、次のスクリーンショットは **Session history** ボタンと 4 つの過去のセッションを示しています。

![右上の Session history ボタンと、その下の過去のセッション一覧が枠で囲まれたチャットパネル](https://mintcdn.com/claude-code/ixJJjRL6jU0loJl0/images/vs-code-session-history.png?fit=max\&auto=format\&n=ixJJjRL6jU0loJl0\&q=85\&s=71d8d63a74656b2cceccfddc03e82e66)

### 見つからないセッションを探す

会話が [Session history またはセッション一覧](#resume-past-conversations)にない場合は、次の場所を確認してください。

* **アーカイブ済みセッション**：[フィルター](#filter-the-sessions-list)をすべてオフにしてから、いずれかの一覧の下部にある **Archived sessions** を展開します。デフォルトでは、アクティビティのない状態が 14 日間続いたセッションは[そこに移動します](#archive-or-restore-a-session)。
* **別のフォルダー**：一覧には、開いているフォルダーのセッションが表示されます。会話を開始したフォルダーを開いてください。
* **Cloud タブ**：[claude.ai で開始したセッション](#resume-cloud-sessions-from-claude-ai)はそこで探してください。

古い会話は削除されている可能性があります。Claude Code はアーカイブ済みのものも含め、[デフォルトで 30 日後にセッションを削除する](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)ためです。

[`claudeProcessWrapper` 設定](https://code.claude.com/docs/ja/vs-code-settings#extension-settings)を使用している場合は、見つからない会話を表示するために VS Code 拡張機能を 2.1.304 以降に更新してください。

### claude.ai のクラウドセッションを再開する

claude.ai のサブスクリプションでサインインした場合は、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を自分のコンピューターで続けることができます。クラウドセッションを再開すると、VS Code 拡張機能は会話履歴のコピーをダウンロードします。変更は claude.ai に同期されません。

クラウドセッションを再開するには、[Session history またはセッション一覧](#resume-past-conversations)を開き、**Cloud** タブをクリックしてセッションを選択します。v2.1.333 より前のバージョンでは、**Web** タブをクリックします。開いているフォルダーが GitHub リポジトリの場合、タブにはそのリポジトリのセッションのみが表示されます。

### 複数の会話を実行する

別のタスクを並行して進めるには、コマンドパレットから **Claude Code: Open in New Tab** または **Claude Code: Open in New Window** を実行します。同じ履歴で別のアプローチを試すには、Claude の応答が終わった後にプロンプトボックスに `/fork` と入力します。

会話のタブに戻るべきタイミングを知るには、アイコン上のドットの色を確認します。

* **青**：Claude が権限を待っています
* **オレンジ**：タブが非表示の間に Claude の処理が完了しました

### サブエージェントとバックグラウンドタスクを確認する

開発サーバーなど、セッションの[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)と[バックグラウンドタスク](https://code.claude.com/docs/ja/tools-reference.md#background-commands)を確認するには、プロンプトボックスに `/tasks` と入力してエージェントマップを開きます。そこにそれらが一覧表示されます。サブエージェントやタスクのアクティビティを読んだり停止したりするには、その行をクリックしてカードを開きます。

Claude Code v2.1.286 以降では、Claude のターンを停止してもバックグラウンドのサブエージェントは実行を続けます。

### 実行中のコマンドやサブエージェントをバックグラウンドに移動する

コマンドやサブエージェントのせいで Claude が待たされている場合は、チャットパネルでその項目の下にある **Run in background** をクリックします。Claude はターンを続行し、作業が終わると通知を受け取ります。**Run in background** アクションが表示されない場合は、[表示される条件](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#the-run-in-background-action-is-missing-under-a-subagent)を確認してください。

### セッションの名前変更、アーカイブ、削除

[セッション一覧](#resume-past-conversations)から、セッションの名前変更、アーカイブ、削除を行えます。

* **名前変更**：セッションにカーソルを合わせ、名前変更アイコンをクリックします。
* **アーカイブ**：セッションにカーソルを合わせ、アーカイブアイコンをクリックします。復元するには、[フィルター](#filter-the-sessions-list)をすべてオフにし、**Archived sessions** を展開して、セッションにカーソルを合わせ、**Unarchive session** をクリックします。
* **削除**：[**New Look** 設定](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)と Claude Code v2.1.339 以降が必要です。削除は元に戻せません。また、Claude が変更したファイルはそのまま残ります。チャットで開いていないセッションを右クリックし、**Delete...** を選択します。

開いている、未読である、または[グループ](#organize-sessions-into-groups)に含まれているセッションを除き、アクティビティのない状態が 14 日間続いたセッションは自動的にアーカイブされます。日数を変更したり自動アーカイブをオフにしたりするには、[`archiveInactiveSessions` 設定](https://code.claude.com/docs/ja/vs-code-settings#extension-settings)を使用します。アーカイブ済みのセッションも、[自動クリーンアップ](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)によって削除されます。

### セッションをグループに整理する

セッションを新規または既存のグループに追加したり、グループから削除したりするには、[セッション一覧](#resume-past-conversations)でセッションを右クリックし、メニューから選択します。[メニューのラベル](https://code.claude.com/docs/ja/vs-code-settings.md#differences-with-new-look-off)は **New Look** 設定によって異なります。複数のセッションを移動するには、それぞれを `Cmd` キーを押しながらクリック（Mac）または `Ctrl` キーを押しながらクリック（Windows/Linux）してから、選択範囲を右クリックします。

グループの名前変更や削除を行うには、セッション一覧でそのヘッダーを右クリックします。グループを削除すると、そのセッションはグループ化されていない一覧に戻ります。

### セッション一覧をフィルタリングする

Activity Bar の長いセッション一覧を絞り込むには、一覧上部のフィルターを使用します。Claude Code v2.1.271 以降が必要です。フィルターがオンの間は、アーカイブ済みのセッションは表示されません。

* **Filter by status**：じょうごアイコンをクリックし、**Needs input**、**Working**、**Completed** など、表示したい状態にチェックを入れます。
* **Active**：このトグルをオンにすると、入力が必要なセッション、作業中のセッション、未読のセッションに加え、最後にフォーカスした Claude タブのセッションだけが表示されます。トグルが表示されない場合は、代わりに **Filter by status** メニューで **Active** にチェックを入れます。

**Active** フィルターがオンの状態で **Filter by status** メニューの他の項目にチェックを入れると、チェックした条件に一致するすべてのセッションも表示されます。

### 再読み込み後に会話を続ける

ウィンドウを再読み込みしたり VS Code を再起動したりした後に会話が再び開くかどうかは、会話をどこで開いていたかによって異なります。

* **エディタータブ**：会話はタブとともに戻ります
* **サイドバー**：過去 10 分以内にユーザーがメッセージを送信したか、Claude の応答が完了した場合、会話は戻ります。自分で再び開くには、[会話を再開してください](#resume-past-conversations)

再読み込みによって過去 1 時間以内に Claude が中断された場合、Claude はデフォルトで中断されたステップを続行します。別の Claude Code プロセスがそのセッションを開いている場合など、Claude がユーザーを待つ場合もあります。再読み込み後に Claude がユーザーを待つようにするには、[`continueAfterReload` 設定](https://code.claude.com/docs/ja/vs-code-settings#extension-settings)のチェックを外します。

[plan モード](#review-a-plan)がオフになったという通知が表示された場合、Claude は続行していません。計画を続けるには、次のメッセージを送信する前に[権限モードを](#switch-permission-modes) **Plan** に切り替えてください。

> [!NOTE]
>
> `CLAUDE_CODE_RESUME_` で始まる[変数](https://code.claude.com/docs/ja/env-vars.md#variables)は、VS Code の環境または [`environmentVariables` 設定](https://code.claude.com/docs/ja/vs-code-settings#startup-settings)で設定した場合、チャットパネルでは効果がありません。

## MCP サーバー、プラグイン、Chrome に接続する

[Model Context Protocol（MCP）](https://code.claude.com/docs/ja/mcp.md)サーバーで Claude を他のサービスに接続したり、[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)で機能を追加したり、Claude に Chrome ブラウザーを使わせたりできます。

### MCP で外部ツールに接続する

Claude に外部のツール、データベース、API へのアクセスを与えるには、次の手順で [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)を追加します。

**1. MCP ダイアログを開く**

[プロンプトボックス](#use-the-prompt-box)に `/mcp` と入力します。

**2. サーバーを追加する**

ダイアログで **Add server** をクリックし、名前を入力してトランスポートを選択します。ローカルコマンドの場合は stdio、URL の場合は HTTP を選択します。コマンドまたは URL を入力し、[スコープ](https://code.claude.com/docs/ja/mcp.md#mcp-installation-scopes)を選択して、フォーム下部の **Add server** をクリックします。

**3. 接続を確認する**

新しい会話を開始し、再度 `/mcp` と入力して、サーバーに **Connected** と表示されていることを確認します。接続できないサーバーには **Failed** と表示されます。

`/mcp` ダイアログからは、サーバーへのサインイン、再接続、オフへの切り替えを行えます。ローカル、ユーザー、プロジェクトのスコープで保存されたサーバーを削除することもできます。

`.vscode/mcp.json` や VS Code プロファイルの `mcp.json` ファイルにあるサーバーを Claude で使用するには、それらも `/mcp` ダイアログで追加します。

### プラグインを管理する

[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)は、Claude Code に[スキル](https://code.claude.com/docs/ja/skills.md)、[フック](https://code.claude.com/docs/ja/hooks-guide.md)、MCP サーバーを追加します。プラグインをインストールするには、[プロンプトボックス](#use-the-prompt-box)に `/plugins` と入力してプラグインダイアログを開きます。プラグインの行にある **Install** をクリックし、[スコープ](https://code.claude.com/docs/ja/plugins/install.md#choose-an-install-scope)を選択します。プラグインダイアログからは、[プラグインの設定やアンインストール、マーケットプレイスの管理](https://code.claude.com/docs/ja/plugins/install.md#manage-plugins-in-vs-code)も行えます。

### Chrome でブラウザータスクを自動化する

Claude に Web アプリのテストやコンソールログの読み取りを行わせるには、[Claude in Chrome の前提条件](https://code.claude.com/docs/ja/chrome.md#prerequisites)を確認してから、プロンプトボックスに `@browser` とタスクを入力します。Claude はブラウザータスク用に新しいタブを開き、ブラウザーのログイン状態を共有するため、すでにサインインしているサイトにはどれでもアクセスできます。

次の例では、Claude にローカル開発サーバーのコンソールエラーを確認させます。アドレスは自分のアプリのものに置き換えてください。

```text wrap theme={null}
@browser localhost:3000 にアクセスして、コンソールにエラーがないか確認して
```

Chrome への接続を確認または管理するには、プロンプトボックスに `/chrome` と入力します。[Claude がブラウザー操作の前に確認するタイミング](https://code.claude.com/docs/ja/chrome.md#permission-prompts-in-vs-code-sessions)も参照してください。

## 関連リソース

* [設定とショートカット](https://code.claude.com/docs/ja/vs-code-settings.md)：チャットパネルを移動する、またはショートカットを探す
* [VS Code 拡張機能のトラブルシューティング](https://code.claude.com/docs/ja/vs-code-troubleshooting.md)：エラーや症状を調べる
