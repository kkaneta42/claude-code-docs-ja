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

# VS Code 拡張機能の設定とショートカット

> Claude Code VS Code 拡張機能の設定、コマンド、ショートカットのリファレンスと、VS Code での CLI の使用方法およびアンインストール方法。

このページでは、[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)の設定、コマンド、キーボードショートカットと、Claude Code CLI と組み合わせて使う方法について説明します。拡張機能の設定を開くには、VS Code で `Cmd+,`（Mac）または `Ctrl+,`（Windows/Linux）を押し、「Claude Code」で検索します。

権限ルール、フック、環境変数は、拡張機能が CLI と共有する [Claude Code の設定](https://code.claude.com/docs/ja/settings.md)です。これらは `~/.claude/settings.json` で設定するか、[チームと共有する](https://code.claude.com/docs/ja/settings.md#share-settings-with-your-team)か、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で組織向けに設定します。

## よく使う設定を変更する

VS Code 拡張機能のデザイン、表示位置、フォントに加え、何を送信し何を提案するかを変更できます。

### New Look 設定をオンまたはオフにする

**New Look** 設定は、[チャットパネル](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-chat-panel)と[セッションリスト](https://code.claude.com/docs/ja/vs-code-guide.md#resume-past-conversations)のデザインを変更します。最新の VS Code デスクトップアプリでバージョン 2.1.339 以降の VS Code 拡張機能を初めてインストールした場合、この設定はデフォルトでオンになっています。

ウィンドウにどちらのデザインが表示されているかを確認するには、[プロンプトボックス](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-prompt-box)に `/` と入力します。**Turn off new look** という項目が表示される場合、そのウィンドウでは New Look がオンになっています。

設定をオンまたはオフにするには、バージョン 2.1.333 以降の VS Code 拡張機能で次の手順に従います。

**1. New Look 設定を開く**

[**New Look** 設定](vscode://settings/claudeCode.newLook)を開くか、VS Code の設定で `claudeCode.newLook` を検索します。次に **User** タブを選択します。

**2. 設定をオンまたはオフにする**

チェックボックスをオンまたはオフにします。v2.1.335 より前では、設定のドロップダウンから **On**（`true`）または **Off**（`false`）を選択します。

**3. ウィンドウを再読み込みする**

開いている各ウィンドウで、コマンドパレットから **Developer: Reload Window** を実行します。これにより、チャットパネルとセッションリストに選択したデザインが表示されます。チェックボックスをオンにしてもデザインが変わらない場合は、VS Code と拡張機能を更新してから、もう一度再読み込みしてください。

#### New Look 設定によって異なる操作

次の表は、**New Look** 設定のオンとオフで操作方法が異なる主なタスクを示しています。

| タスク | 設定オン | 設定オフ |
| :- | :- | :- |
| 会話のエディタータブから過去の会話を開く | **Session history** ボタン | **Session history** ボタン、またはボタンがない場合は[セッションリスト](https://code.claude.com/docs/ja/vs-code-guide.md#resume-past-conversations) |
| [コンテキストインジケーター](https://code.claude.com/docs/ja/vs-code-guide.md#prompt-box-indicators)から会話をコンパクトにする | インジケーターをクリックしてから **Compact** をクリック | インジケーターをクリック |
| セッションの右クリックメニューからセッションを[グループ](https://code.claude.com/docs/ja/vs-code-guide.md#organize-sessions-into-groups)に追加する | **Move to Group...** | **Add to group** または **New group from session** |
| [`/plugins`](https://code.claude.com/docs/ja/plugins/install#manage-plugins-in-vs-code) のプラグインの行からプラグインを設定する | **More actions > Configure options** | 歯車アイコン |
| `/plugins` のプラグインの行からプラグインをアンインストールする | **More actions > Uninstall** | ゴミ箱アイコン |

### チャットパネルを開く場所を選ぶ

チャットパネルを開く場所を選ぶには、コマンドパレットから次のいずれかのコマンドを実行します。

* **Claude Code: Open in Side Bar**: 作業中も常に表示しておく
* **Claude Code: Open in New Tab**: 新しい会話をファイルの横のタブとして開く

以降、Claude Code はデフォルトでその場所に開きます。

会話のタブが新しいエディターグループで開かれると、VS Code 拡張機能はそのグループをロックするため、開いたファイルは別のグループに表示されます。拡張機能が新しいグループをロックしないようにするには、[`lockEditorGroups` 設定](#appearance-settings)をオフにします。すでにロックされているグループは、ロックを解除するまでロックされたままです。

### チャットパネルのフォントを変更する

チャットパネルのフォントを変更するには、VS Code の設定で `chat font` を検索します。チャットフォントの設定は、VS Code の組み込みチャットのスタイルにも適用されます。

次の表は、各フォント設定で変更される内容を示しています。

| 設定 | 適用対象 |
| - | - |
| [`chat.fontSize`](vscode://settings/chat.fontSize) | 会話テキストとプロンプトボックスのサイズ（ピクセル単位）。コードブロックとツール出力もこれに合わせて拡大縮小されます。VS Code 1.104 以降が必要です |
| [`chat.fontFamily`](vscode://settings/chat.fontFamily) | 会話テキストとプロンプトボックスのフォント。VS Code 1.104 以降が必要です |
| [`chat.editor.fontSize`](vscode://settings/chat.editor.fontSize) | 差分のサイズ（ピクセル単位）。[**New Look** 設定](#turn-the-new-look-on-or-off)がオンの場合、ここで設定したサイズはコードブロックとツール出力にも適用されます。Claude Code v2.1.300 以降が必要です |
| [`chat.editor.fontFamily`](vscode://settings/chat.editor.fontFamily) | コードブロックとツール出力のフォント |

### 除外されたファイルや gitignore されたファイルでの選択範囲をメッセージに含めない

デフォルトでは、VS Code 拡張機能は選択したテキストをチャットパネルのメッセージに追加します。次のファイルについては、選択したテキストではなく、最大でもファイルのパスのみを追加します。

* ワークスペース内のファイルのうち、`files.exclude` または `search.exclude` の設定に一致するもの
* git が無視するファイル（VS Code の `search.useIgnoreFiles` 設定と拡張機能の [`respectGitIgnore` 設定](#extension-settings)の両方がオンである場合。これがデフォルトです）

このフィルターはチャットパネルにのみ適用されます。VS Code の統合ターミナルで [Claude Code CLI](#run-cli-in-vs-code) を実行すると、これらのファイルで選択したテキストを Claude が受け取る可能性があります。その場合にファイルの内容が Claude に渡らないようにするには、[`Read` 拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)を追加します。

### 提案されたプロンプトを使用する、またはオフにする

Claude が応答した後、チャットパネルの空のプロンプトボックスに、次のプロンプトの提案がグレーの斜体テキストで表示されることがあります。各提案は[短いバックグラウンドリクエスト](https://code.claude.com/docs/ja/interactive-mode.md#prompt-suggestions)を使用し、プランの使用制限または API コストにカウントされます。

提案を使用するには、`Tab` を押してから送信します。新規セッションと再度開いたセッションで提案をオフにするには、[`promptSuggestions` 設定](#appearance-settings)のチェックを外します。この設定には Claude Code v2.1.326 以降が必要です。

## VS Code 拡張機能の設定

Claude Code 拡張機能の設定を変更するには、VS Code の設定でその完全な名前を検索します。完全な名前はすべて `claudeCode.` で始まります（例: `claudeCode.useTerminal`）。このページの **最小バージョン** 列は拡張機能のバージョンを示します。

### 権限とコンテキストの設定

これらの設定は、Claude が承認を求めるタイミングと、エディターのファイルをどのように扱うかを制御します。

| 設定 | デフォルト | 説明 | 最小バージョン |
| :- | :- | :- | :- |
| `initialPermissionMode` | - | [新しい会話が開始する権限モード](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes): `default`、`plan`、`acceptEdits`、または `bypassPermissions`（`allowDangerouslySkipPermissions` をオンにする必要があります）。`default` 値とそのエイリアス `manual` は **Manual** モードを選択します | - |
| `allowDangerouslySkipPermissions` | `false` | モードセレクターに Bypass permissions を追加します。インターネットにアクセスできないサンドボックスでのみ使用してください。 | - |
| `attachOpenFile` | `true` | エディターで開いているファイルのパスをメッセージに追加します。オフの場合、パスは選択したテキストとともにのみ追加されます | v2.1.271 |
| `attachSelection` | `true` | エディターで選択したテキストをメッセージに追加し、プロンプトボックスに表示します。オフの場合でも、[選択範囲を @-メンションとして追加](https://code.claude.com/docs/ja/vs-code-guide.md#add-context-to-a-prompt)できます | v2.1.300 |
| `respectGitIgnore` | `true` | `.gitignore` パターンに一致するファイルを、ワークスペース相対パスの @-メンション候補と[チャットパネルの選択範囲コンテキスト](#selected-text-from-excluded-or-ignored-files)から除外します | - |
| `autosave` | `true` | Read、Edit、Write ツールの実行前にファイルを自動保存します | - |
| `showFixActions` | `true` | エディターのエラー、警告、失敗したテストに **Fix with Claude Code** を表示します。選択すると、修正リクエストがプロンプトボックスに入力されます | v2.1.331 |

v2.1.225 以降では、VS Code は `initialPermissionMode` をユーザー設定から読み取り、ワークスペースの値は無視します。WSL、SSH、または dev container のウィンドウでは、VS Code のリモート設定で設定してください。

### 外観の設定

これらの設定は、Claude が開く場所とチャットパネルに表示される内容を制御します。

| 設定 | デフォルト | 説明 | 最小バージョン |
| :- | :- | :- | :- |
| `newLook` | [インストールによって異なる](#turn-the-new-look-on-or-off) | チャットパネルとセッションリストのデザインを切り替えます。ウィンドウの再読み込みが必要です | v2.1.333 |
| `useTerminal` | `false` | チャットパネルではなくターミナルモードで Claude を起動します | - |
| `preferredLocation` | `panel` | Claude を開く場所: `sidebar` または `panel`（エディタータブ） | - |
| `lockEditorGroups` | `true` | [Claude がタブ用に開始したエディターグループをロック](#choose-where-claude-lives)し、Claude タブにフォーカスがある間に開いたファイルが別のグループに表示されるようにします | v2.1.274 |
| `openSessionsInActiveGroup` | `false` | Claude タブを持つエディターグループがない場合、セッションリストから開くタブにアクティブなグループを使用します | v2.1.335 |
| `focusView` | `false` | ツール呼び出し、ツール結果、思考を展開可能な行の中に隠します。v2.1.225 以降では、Claude の最新の ToDo リストは表示されたままになります | v2.1.221 |
| `scrollToBottomOnSend` | `true` | メッセージを送信したときに会話を一番下までスクロールします。オフの場合、会話は元の位置のままになります | v2.1.275 |
| `pinPrompt` | `true` | Claude の応答をスクロールしている間、メッセージを上部に固定表示します | v2.1.330 |
| `showMessageTimestamps` | `true` | 各メッセージの送信時刻を表示します。[**New Look** 設定](#turn-the-new-look-on-or-off)がオンの場合、ほとんどのタイムスタンプはホバー時に表示されます | v2.1.284 |
| `promptSuggestions` | `true` | Claude の応答後、プロンプトボックスに[次のプロンプトの提案](#use-or-turn-off-suggested-prompts)を表示します | v2.1.326 |
| `contextUsageThreshold` | `50` | コンテキスト使用量がこのパーセンテージを超えたときにコンテキストインジケーターを表示します | v2.1.330 |
| `spinnerVerbs` | `{"mode": "append", "verbs": []}` | ターンの実行中に会話のスピナーが順に表示する動詞を設定します。フィールドは CLI の [`spinnerVerbs`](https://code.claude.com/docs/ja/settings-reference#spinnerverbs) と同じ `mode` と `verbs` です。 | - |
| `hideOnboarding` | `false` | オンボーディングチェックリスト（卒業帽アイコン）を非表示にします | - |

### キーボードとセッションの設定

これらの設定は、キーボードショートカット、通知、およびアイドル状態または中断されたセッションの扱いを制御します。

| 設定 | デフォルト | 説明 | 最小バージョン |
| :- | :- | :- | :- |
| `useCtrlEnterToSend` | `false` | プロンプトの送信に Enter ではなく Ctrl/Cmd+Enter を使用します | - |
| `escapeStopsClaude` | `true` | ターンの途中で `Esc` により Claude を停止します。オフの場合は、代わりに **Stop** をクリックします。`Esc` は引き続きメニューを閉じ、権限リクエストや質問を拒否します | v2.1.330 |
| `enableNewConversationShortcut` | `false` | Cmd/Ctrl+N で新しい会話を開始できるようにします | - |
| `enableReopenClosedSessionShortcut` | `true` | Cmd/Ctrl+Shift+T で[最後に閉じた Claude セッションタブを再度開きます](#vs-code-commands-and-shortcuts)。 | - |
| `archiveInactiveSessions` | `14` | アクティビティがないまま指定した日数が経過すると、[セッションを自動的にアーカイブ](https://code.claude.com/docs/ja/vs-code-guide.md#archive-or-restore-a-session)します: `1`、`2`、`7`、または `14`。オフにするには `0` を設定します | v2.1.265 |
| `continueAfterReload` | `true` | ウィンドウの再読み込み後、Claude は復元されたセッションで[中断されたステップを続行](https://code.claude.com/docs/ja/vs-code-guide.md#continue-conversations-after-a-reload)します | v2.1.274 |
| `systemNotifications` | `false` | 別のウィンドウにいる間に Claude が完了したとき、または回答を必要としているときに、オペレーティングシステムから通知を受け取ります。[**New Look** 設定](#turn-the-new-look-on-or-off)がオンになっている必要があります | v2.1.354 |

### 起動の設定

これらの設定は、VS Code 拡張機能が Claude Code を起動する方法を制御します。

| 設定 | デフォルト | 説明 |
| :- | :- | :- |
| `environmentVariables` | `[]` | チャットパネルのセッション用の環境変数を、`name` フィールドと `value` フィールドを持つオブジェクトのリストとして設定します |
| `usePythonEnvironment` | `true` | Claude の実行時にワークスペースの Python 環境をアクティブにします。Python 拡張機能が必要です。 |
| `disableLoginPrompt` | `false` | 認証プロンプトをスキップします（サードパーティプロバイダーのセットアップ向け） |
| `claudeProcessWrapper` | - | Claude プロセスの起動に使用する実行ファイル。バンドルされたバイナリのパスが存在する場合は、最初の引数として渡されます。拡張機能のビルドにお使いのプラットフォーム用のバイナリが含まれていない場合は、別途インストールした `claude` バイナリを設定してください。 |

`environmentVariables` 設定で [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) 変数を設定する場合は、絶対パスを使用してください。拡張機能は `~` を展開せず、相対パスの値は無視します。

#### 独自の Claude Code バイナリを実行する

VS Code 拡張機能にバイナリがバンドルされている場合に、チャットパネルで独自の `claude` バイナリを実行するには、`claudeProcessWrapper` を Claude Code v2.1.339 以降のバイナリに設定します。これを設定すると、他の動作も変わります。たとえば、会話が別の[権限モード](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)で開始される場合があり、[ターミナルとタブへのアクセス](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#troubleshoot-access-to-your-terminal-and-tabs)は利用できません。

それより前のバイナリは、バンドルされたバイナリのパスをプロンプトとして読み取り、`unknown option` エラーで失敗することがあります。macOS または Linux でそれより前のバイナリを使用するには、最初の引数を破棄して残りの引数をそのバイナリに渡す実行可能なシェルスクリプトを `claudeProcessWrapper` に設定します。

## プロンプトボックスのコマンドメニューを使用する

コマンドを実行したり、Claude Code のセットアップ方法を変更したりするには、[プロンプトボックス](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-prompt-box)に `/` と入力し、コマンドメニューから項目を選択します。ターミナルアイコンが付いた項目は、VS Code の統合ターミナルで開きます。

次の表は、Claude Code をカスタマイズできる項目の一部と、それぞれに必要な VS Code 拡張機能のバージョンを示しています。

| 項目 | できること | 最小バージョン |
| :- | :- | :- |
| **Slash commands** | `/usage` や [`/remote-control`](https://code.claude.com/docs/ja/remote-control) などのコマンドを閲覧、絞り込み、実行します | v2.1.257 |
| `/skills` | [スキルの表示設定](https://code.claude.com/docs/ja/skills.md#override-skill-visibility-from-settings)を変更します | v2.1.280 |
| **Instructions** | Claude が読み取る [CLAUDE.md ファイル](https://code.claude.com/docs/ja/memory.md#claude-md-files)を開くか作成します | v2.1.274 |
| **Memory** | [自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)をオンまたはオフにします。オンの間は、保存されたメモリを読み取り、編集、削除できます | v2.1.274、読み取り、編集、削除には v2.1.275 |
| **Output styles** | [出力スタイル](https://code.claude.com/docs/ja/output-styles.md)を選択するか、カスタムスタイルを作成します | v2.1.257、作成には v2.1.261 |
| **Permissions** | セッションの Allow、Ask、Deny の[権限ルール](https://code.claude.com/docs/ja/permissions.md)を表示します。ユーザー、プロジェクト、またはローカルの設定でルールを追加または削除します。管理設定や、このセッションのみを対象とした承認など、他のソースからのルールは編集できません | v2.1.269 |
| **Hooks** | セッションの[フック](https://code.claude.com/docs/ja/hooks.md)をイベントごとに表示します。ユーザー、プロジェクト、ローカルの設定ファイルに保存されたフックを追加、編集、削除します。管理設定やプラグインなど、他のソースからのフックは編集できません | v2.1.269 |
| **Sandbox** | Claude の Bash コマンドが[サンドボックス内](https://code.claude.com/docs/ja/sandboxing.md)で実行されるかどうかを確認し、サンドボックスモードを切り替え、[除外コマンド](https://code.claude.com/docs/ja/settings-reference.md#sandbox-excludedcommands)を追加します | v2.1.280 |
| **Enable Remote Control for all sessions** | [セッションを自動的に Remote Control に接続します](https://code.claude.com/docs/ja/remote-control.md#enable-remote-control-for-all-sessions)。この変更は VS Code ですでに開いているセッションにも適用され、オフにするとそれらのセッションは切断されます | v2.1.203、他の VS Code ウィンドウのセッションには v2.1.261 |

## VS Code のコマンドとショートカット

次の表は、よく使うコマンド、そのキーボードショートカット、それぞれに必要な VS Code 拡張機能のバージョンを示しています。ほとんどのコマンドを名前で実行するには、`Cmd+Shift+P`（Mac）または `Ctrl+Shift+P`（Windows/Linux）でコマンドパレットを開き、「Claude Code」と入力します。ショートカットで Claude にフォーカスがある必要がある場合は、ショートカットを押す前に、エディターから **Focus Input** コマンドを実行して[プロンプトボックス](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-prompt-box)にフォーカスを移動してください。

### Claude Code を開いて移動するためのコマンド

これらのコマンドは、Claude Code を開いたり、フォーカスを移動したり、表示を変更したりします。

| コマンド | ショートカット | 説明 | 最小バージョン |
| :- | :- | :- | :- |
| Focus Input | `Cmd+Esc`（Mac）/ `Alt+Y`（Windows）/ `Ctrl+Esc`（Linux） | エディターと Claude の間でフォーカスを切り替えます | - |
| Open in New Tab | `Cmd+Shift+Esc`（Mac）/ `Shift+Alt+Y`（Windows）/ `Ctrl+Shift+Esc`（Linux） | 新しい会話をエディタータブとして開きます | - |
| Open in New Window | - | 新しい会話を別のウィンドウで開きます | - |
| Open in Side Bar | - | Claude をサイドバーで開きます。Claude Code v2.1.330 以降で新しい会話にあらかじめ入力するには、`"args": { "prompt": "Review this file" }` を指定して `claude-vscode.sidebar.open` にキーを割り当てます | - |
| Open in Terminal | - | Claude を[ターミナルモード](#switch-to-terminal-mode)で開きます | - |
| Focus Last Message | - | キーボードフォーカスを、チャットパネルの最新のメッセージまたは待機中の権限プロンプトに移動します | v2.1.268 |
| Go to Previous Prompt, Go to Next Prompt | `Cmd+Option+Up`、`Cmd+Option+Down`（Mac）/ `Ctrl+Alt+Up`、`Ctrl+Alt+Down`（Windows/Linux） | 会話を前または次のプロンプトまでスクロールします。ショートカットを使うには Claude にフォーカスがある必要があります。Claude Code v2.1.339 以降と、[**New Look** 設定](#turn-the-new-look-on-or-off)がオンになっていることが必要です | v2.1.339 |
| Toggle Focus View | `Ctrl+Option+F`（Mac）/ `Ctrl+Alt+F`（Windows/Linux） | 会話内のツールのアクティビティを非表示または表示にします。ショートカットを使うにはチャットパネルが表示されている必要があります | v2.1.221 |

Windows では、`Alt+Y` と `Shift+Alt+Y` には拡張機能のバージョン 2.1.335 以降が必要です。Windows の VS Code ウィンドウが WSL、SSH ホスト、または dev container に接続されている場合も、そこで `Alt+Y` と `Shift+Alt+Y` を使用してください。

### プロンプトと編集のためのコマンド

これらのコマンドは、プロンプトに内容を追加したり、Claude の編集に対して操作を行ったりします。

| コマンド | ショートカット | 説明 | 最小バージョン |
| :- | :- | :- | :- |
| Insert @-Mention Reference | `Option+K`（Mac）/ `Alt+K`（Windows/Linux） | 現在のファイルと選択範囲への参照を挿入します（エディターにフォーカスがある必要があります） | - |
| Add Cell to Chat | - | ノートブックのセル、そのテキスト出力またはエラー、およびノートブックの @-メンションをプロンプトボックスに追加します | v2.1.331 |
| Resolve Merge Conflicts | - | 競合解決のリクエストをプロンプトボックスに入力します。競合のあるファイルの **Editor Toolbar** またはソース管理の **Merge Changes** にあるこのコマンドのボタンをクリックします | v2.1.331 |
| `claude-vscode.toggleDictation` | `Cmd+D`（Mac）/ `Ctrl+D`（Windows/Linux） | [音声入力](https://code.claude.com/docs/ja/voice-dictation.md)を開始または停止します。ショートカットを使うには Claude にフォーカスがある必要があります。このコマンドはコマンドパレットにはありません | - |
| Accept Change at Cursor | - | [提案された編集を確認](https://code.claude.com/docs/ja/vs-code-guide.md#review-a-proposed-edit)する際に、変更を 1 つずつ確認しながらカーソル位置の変更を承認します | v2.1.275 |
| Reject Change at Cursor | - | 提案された編集を変更ごとに確認する際に、カーソル位置の変更を元に戻します | v2.1.275 |
| Review Session Changes | - | このセッションで Claude が編集したファイルの読み取り専用の差分タブを開きます。シェルコマンドによってのみ変更されたファイルなど、一部のファイルはタブに含まれません。[ターミナルモード](#switch-to-terminal-mode)では使用できません。Claude Code v2.1.334 以降が必要です | v2.1.334 |

### セッション、ログ、サインアウトのためのコマンド

これらのコマンドは、セッションと VS Code 拡張機能を管理します。

| コマンド | ショートカット | 説明 | 最小バージョン |
| :- | :- | :- | :- |
| New Session | `Cmd+N`（Mac）/ `Ctrl+N`（Windows/Linux） | 新しい会話を開始します。Claude にフォーカスがあり、`enableNewConversationShortcut` が `true` に設定されている必要があります | - |
| Reopen Closed Session | `Cmd+Shift+T`（Mac）/ `Ctrl+Shift+T`（Windows/Linux） | 最後に閉じた Claude セッションタブを再度開きます。最後に閉じたタブがファイルだった場合、ショートカットはそのファイルを再度開きます | - |
| Next Session, Previous Session | - | [Session history](https://code.claude.com/docs/ja/vs-code-guide.md#resume-past-conversations) で現在のセッションの下または上にあるセッションに切り替えます。Claude Code v2.1.339 以降と、[**New Look** 設定](#turn-the-new-look-on-or-off)がオンになっていることが必要です | v2.1.339 |
| Rename Session Tab | - | アクティブな Claude タブのセッション名を変更します | v2.1.257 |
| Add Session Tab to Group | - | アクティブな Claude タブのセッションを、選択または作成した[セッショングループ](https://code.claude.com/docs/ja/vs-code-guide.md#organize-sessions-into-groups)に追加します | v2.1.257 |
| Mark Session as Unread | - | アクティブな Claude タブのセッションを、セッションリストで未読としてマークします | v2.1.257 |
| Show Logs | - | 拡張機能のデバッグログを表示します | - |
| Logout | - | Anthropic アカウントからサインアウトします | - |

## スクリーンリーダーを使用する

VS Code 拡張機能のバージョン 2.1.236 以降では、チャットパネルはセットアップなしでスクリーンリーダーに対応します。ターミナルインターフェースの場合は、Claude Code CLI の別の[スクリーンリーダーモード](https://code.claude.com/docs/ja/accessibility.md)をオンにしてください。

スクリーンリーダーは、チャットパネルで次のイベントを読み上げます。

* **応答**: 各応答が完了した時点で読み上げ、コードブロックは行数として要約されます
* **リクエスト**: 権限プロンプト、Claude からの質問、確認の準備ができたプラン
* **ステータスの変化**: たとえば、Claude が作業を開始したとき、入力を受け付けられる状態になったとき、メッセージをキューに入れたとき
* **エラーと同意プロンプト**: 会話内のエラー、[使用クレジットの同意プロンプト](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits)、[警告されたリクエストのプロンプト](https://code.claude.com/docs/ja/model-config.md#ask-before-switching)

### スクリーンリーダーで会話内を移動する

次の方法で会話内を移動できます。

* **ターン間を移動する**: 見出しナビゲーションを使用します。各プロンプトとその応答には、そのターンを開始したプロンプトのラベルが付いた非表示の見出しがあります。
* **自分のペースで読む**: フォーカスが会話に到達するまで `Tab` を押します。
* **最新のメッセージまたは待機中の権限プロンプトに移動する**: コマンドパレットから **Claude Code: Focus Last Message** を実行します。

### キーボードを使用して承認の保存先を変更する

権限プロンプトの一部のオプションは承認を保存し、オプションのラベルに「all projects」や「this session」などの保存先が示されます。キーボードで保存先を変更するには、オプションにフォーカスを移動して `Left` または `Right` の矢印キーを押します。Claude Code v2.1.268 以降が必要です。

## Claude Code CLI、スクリプト、リンクを VS Code に接続する

Claude Code CLI を VS Code に接続したり、スクリプトやリンクから会話を開いたりできます。

### VS Code 拡張機能と Claude Code CLI の比較

Claude Code は、ターミナルで実行するコマンドラインインターフェース（CLI）としても提供されています。VS Code 拡張機能と CLI は会話履歴と [Claude Code の設定](https://code.claude.com/docs/ja/settings.md)を共有するため、一方でタスクを開始してもう一方で続行できます。

一部の[コマンド](https://code.claude.com/docs/ja/commands.md)と [`!` シェルショートカット](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)は CLI でのみ使用できます。これらを使用するには、[VS Code のターミナルで CLI を実行](#run-cli-in-vs-code)します。

### Claude Code CLI を VS Code で実行する

VS Code 拡張機能に含まれる Claude Code はチャットパネル用であり、ターミナルに `claude` コマンドを追加しません。VS Code のターミナルを含む任意のターミナルで `claude` を実行するには、[スタンドアロン CLI](https://code.claude.com/docs/ja/setup.md) をインストールします。それでもシェルがコマンドを見つけられない場合は、[PATH を確認](https://code.claude.com/docs/ja/troubleshoot-install.md#verify-your-path)してください。

CLI が拡張機能に接続されていると、差分がエディターで開き、Claude は VS Code のエラーと警告を読み取れます。接続方法はターミナルによって異なります。

* **VS Code の統合ターミナル**: 拡張機能がインストールされた状態で、`` Ctrl+` `` でターミナルを開き、`claude` を実行します。CLI は自動的に接続されます。
* **外部ターミナル**: VS Code で開いているフォルダーで `claude` を実行し、`/ide` と入力して VS Code を選択します。

`/ide` と入力して `No available IDEs detected` と表示される場合は、拡張機能がインストールされていること、および `claude` を実行したフォルダーが VS Code で開かれていることを確認してください。

#### チャットパネルの会話を CLI で続行する

[チャットパネル](https://code.claude.com/docs/ja/vs-code-guide.md#use-the-chat-panel)の会話を CLI で続行するには、会話を開始したフォルダーで `claude --resume` を実行し、会話を選択します。

#### ターミナルモードに切り替える

エディターの [Claude アイコン](https://code.claude.com/docs/ja/vs-code.md#get-started)で、チャットパネルではなく CLI を開くようにできます。これを設定するには、[**Use Terminal** 設定](vscode://settings/claudeCode.useTerminal)を開くか、VS Code の設定で `claudeCode.useTerminal` を検索し、チェックボックスをオンにします。[スタンドアロン CLI](https://code.claude.com/docs/ja/setup.md) が必要です。

### Claude Code CLI が VS Code に接続する仕組み

CLI は、VS Code 拡張機能が実行する `ide` という名前のローカル [MCP](https://code.claude.com/docs/ja/mcp.md) サーバーを介して VS Code に接続します。このサーバーは設定不要のため、`/mcp` には表示されません。確認するには、[CLI が送信する内容](#editor-context-the-cli-sends)と[接続の保護方法](#ide-server-connection-security)を参照してください。組織で [`PreToolUse` フック](https://code.claude.com/docs/ja/hooks#pretooluse)を使って MCP ツールを許可リストで管理している場合は、フックで[このサーバーのツール](#ide-server-tools)を考慮してください。

#### CLI が送信するエディターのコンテキスト

CLI が接続されている間、CLI は各プロンプトとともにエディターの選択範囲とアクティブなファイルのパスを送信します。選択範囲が含まれる場合、CLI のトランスクリプトには `⧉ Selected N lines from <file>` と表示されます。送信する内容は次のように制限できます。

* **すべてのファイル**: [**Attach Selection** と **Attach Open File** の設定](https://code.claude.com/docs/ja/vs-code-guide.md#keep-your-selection-and-open-file-out-of-your-messages)の両方をオフにします。
* **機密性の高いファイル**: `.env` などの機密性の高いファイルを除外するには、そのパスに対する [`Read` 拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)を追加します。一致する拒否ルールがあると、そのファイルについては選択したテキストと開いているファイルの通知のどちらも Claude に届きません。

#### IDE MCP サーバーの接続セキュリティ

**トランスポートと認証。** サーバーは `127.0.0.1` の 10000～65535 の範囲のランダムなポートにバインドされ、ポートは設定できません。トランスポートと認証トークンは次のように機能します。

* **トランスポート**: 暗号化されていない `ws://`。ソケットはループバック専用であるため、トラフィックをキャプチャできるプロセスはロックファイルからトークンを読み取ることもでき、TLS を使用しても保護は強化されません。
* **認証トークン**: 拡張機能がアクティブになるたびに新しいランダムな認証トークンが生成され、`~/.claude/ide/<port>.lock` のロックファイルに書き込まれます。CLI が接続するには、このトークンを `X-Claude-Code-Ide-Authorization` ヘッダーとして提示する必要があります。
* **ロックファイルの権限**: macOS と Linux では、ロックファイルの権限は `0600` であるため、VS Code を実行しているユーザーのみが読み取れます。環境に `CLAUDE_CONFIG_DIR` を設定して VS Code を起動した場合、ロックファイルは代わりに `$CLAUDE_CONFIG_DIR/ide/` に書き込まれます。

#### IDE MCP サーバーのツール

**モデルに公開されるツール。** サーバーのツールのうち、モデルから見えるのは 2 つだけです。CLI は、ツールリストが Claude に届く前に残りのツールを除外します。

| ツール名（フックから見た名前） | 機能 | 読み取り専用 |
| - | - | - |
| `mcp__ide__getDiagnostics` | 言語サーバーの診断情報（VS Code の問題パネルにあるエラーと警告）を返します。必要に応じて 1 つのファイルに限定できます。 | はい |
| `mcp__ide__executeCode` | アクティブな Jupyter ノートブックのカーネルで Python コードを実行します。[各実行を確認](#confirm-notebook-cell-runs)します。 | いいえ |

`mcp__ide__executeCode` ツールには、アクティブなノートブック、Python カーネル、および Jupyter 拡張機能 `ms-toolsai.jupyter` が必要です。

#### フックと権限ルールで VS Code の診断ツールに一致させる

Claude が VS Code のエラーと警告を読み取る際に使用するツールは、CLI とチャットパネルで異なります。フックまたは権限ルールで両方を対象にするには、CLI には `mcp__ide__getDiagnostics`、チャットパネルには `mcp__claude-vscode__getDiagnostics` を指定します。チャットパネルのツールには Claude Code v2.1.285 以降が必要です。

次の `~/.claude/settings.json` の例では、[拒否ルール](https://code.claude.com/docs/ja/permissions.md#mcp)で両方の診断ツールをブロックします。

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

#### Jupyter ノートブックのセル実行を確認する

**Jupyter の実行は必ず事前に確認されます。** `mcp__ide__executeCode` が何かを黙って実行することはできません。各呼び出しは次の手順を経ます。

1. コードがアクティブなノートブックの末尾に新しいセルとして表示されます。
2. Quick Pick メニューで **Execute** または **Cancel** の選択を求められます。キャンセルするか `Esc` を押すと、何も実行されません。

Quick Pick による確認は `PreToolUse` フックとは別のものです。`mcp__ide__executeCode` の許可リストエントリは、Claude にセルの実行を*提案*させるものであり、*実際に*実行させるのは VS Code 内の Quick Pick です。

### 他のツールから Claude Code タブを開く

シェルエイリアスやスクリプトから Claude Code タブを開くには、URL `vscode://anthropic.claude-code/open` を開きます。タブはフォーカスのある VS Code ウィンドウで開き、VS Code が実行されていない場合は先に VS Code が起動します。

次のコマンドで、シェルから URL を開きます。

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

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> Start-Process "vscode://anthropic.claude-code/open"
> ```

> [tab] Windows CMD
>
> ```cmd theme={null}
> start "" "vscode://anthropic.claude-code/open"
> ```

この URL は、オプションのクエリパラメーターを 2 つ受け付けます。

| パラメーター | 説明 |
| - | - |
| `prompt` | プロンプトボックスにあらかじめ入力するテキスト。URL エンコードする必要があります。プロンプトはあらかじめ入力されますが、自動的には送信されません。 |
| `session` | 再開する[セッションの ID](https://code.claude.com/docs/ja/headless.md#continue-conversations)（VS Code で開いているフォルダーのもの）。セッションが見つからない場合は、新しい会話が開始されます。 |

たとえば、次の URL はプロンプトボックスに「review my changes」が入力された状態でタブを開きます。

```text theme={null}
vscode://anthropic.claude-code/open?prompt=review%20my%20changes
```

### プラグインのインストールリンクを共有する

特定の[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)のインストール画面に直接誘導するには、VS Code 拡張機能の `install-plugin` URL を共有します。この URL を開くと、VS Code が起動またはフォーカスされ、チャットパネルが開き、そのプラグインのスコープ選択画面でプラグインダイアログが開きます。相手がスコープを選択するまで、何もインストールされません。プラグインのマーケットプレイスが相手の Claude Code にまだ設定されていない場合、ダイアログはまずマーケットプレイスの追加を求めます。

次の例は、Anthropic の公式マーケットプレイスにある `code-review` プラグインへのリンクです。`plugin` と `marketplace` の値を、ご自身のプラグインの値に置き換えてください。

```text theme={null}
vscode://anthropic.claude-code/install-plugin?plugin=code-review&marketplace=anthropics/claude-plugins-official
```

`install-plugin` URL は次のクエリパラメーターを受け付けます。

| パラメーター | 説明 |
| - | - |
| `plugin` | マーケットプレイスに掲載されているプラグインの名前。必須です。 |
| `marketplace` | マーケットプレイスの[ソース](https://code.claude.com/docs/ja/plugins/install.md#add-a-marketplace): GitHub の `owner/repo`、`https://` URL、または `git@github.com:owner/repo.git` などの git SSH アドレス。省略した場合のデフォルトは `anthropics/claude-plugins-official` です。 |

リンクが `Invalid plugin installation URL` で失敗する場合は、マーケットプレイスの名前は受け付けられないため、`marketplace` パラメーターにマーケットプレイスのソースを設定していることを確認してください。`anthropics` GitHub 組織外のマーケットプレイスをブランチまたはタグに固定するには、`marketplace` の値の末尾に `%23` とブランチ名またはタグ名を追加します。

GitHub では、[リンクがプレーンテキストとして表示される](https://code.claude.com/docs/ja/deep-links.md#the-link-renders-as-plain-text-instead-of-being-clickable)ため、URL をコードブロックに入れてください。

## VS Code 拡張機能を無効化またはアンインストールする

Claude Code 拡張機能をオフにするか削除するには、VS Code の拡張機能ビューを開き、**Claude Code** を選択して、操作を選びます。

* **Disable**: 拡張機能をインストールしたままオフにします。現在のワークスペースでのみオフにするには、**Disable** ボタンのドロップダウンから **Disable (Workspace)** を選択します。
* **Uninstall**: 拡張機能を削除します。その後、[残ったデータを削除](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#remove-leftover-data)したり、[Claude Code CLI によって再インストールされないようにしたり](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#an-uninstalled-extension-comes-back)できます。

## 関連リソース

* [CLI リファレンス](https://code.claude.com/docs/ja/cli-reference.md): `claude` のコマンドとフラグ
* [リンクからセッションを起動する](https://code.claude.com/docs/ja/deep-links.md): `claude-cli://` リンクからターミナルセッションを開く
