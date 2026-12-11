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

# インタラクティブモード

> Claude Code セッションのキーボードショートカット、入力モード、インタラクティブ機能のリファレンス。

## キーボードショートカット

> [!NOTE]
>
> キーボードショートカットはプラットフォームとターミナルによって異なる場合があります。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)では、トランスクリプトビューアで `?` を押すと、そこで利用可能なショートカットが表示されます。
>
> **macOS ユーザー**: Option/Alt キーショートカット（`Alt+B`、`Alt+F`、`Alt+D`、`Alt+Y`、`Alt+P`）を使用するには、ターミナルで Option を Meta として設定する必要があります。各ターミナルの設定については、[macOS で Option キーショートカットを有効にする](https://code.claude.com/docs/ja/terminal-config.md#enable-option-key-shortcuts-on-macos)を参照してください。

### 一般的なコントロール

| ショートカット | 説明 | コンテキスト |
| :- | :- | :- |
| `Ctrl+C` | 割り込み、または入力をクリア | 実行中の操作を割り込みます。何も実行されていない場合、最初のプレスはプロンプト入力をクリアし、2 番目のプレスで Claude Code を終了します。クリアされたドラフトを元に戻すには、[クリアされたドラフトを元に戻す](#bring-back-a-cleared-draft)を参照してください |
| `Ctrl+X Ctrl+K` | このセッション内のすべての実行中の[バックグラウンドサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)を停止し、[アーティファクト自動返信](https://code.claude.com/docs/ja/artifacts.md#let-claude-reply-to-comments-on-its-own)をセッションの残りの部分で無効にします。3 秒以内に 2 回押して確認します。バックグラウンドサブエージェントの権限プロンプトが開いている間も押すことができます | サブエージェント制御 |
| `Ctrl+D` | Claude Code セッションを終了 | 最初のプレスで確認ヒントが表示され、800ms 以内に 2 番目のプレスで終了します。プロンプトにテキストがある場合、`Ctrl+D` はカーソルの後の文字を削除します |
| `Ctrl+G` または `Ctrl+X Ctrl+E` | デフォルトのテキストエディタで開く | プロンプトやカスタム応答をデフォルトのテキストエディタで編集します。`Ctrl+X Ctrl+E` は readline ネイティブのキーボードショートカットです。`/config` で **Show last response in external editor** をオンにすると、Claude の直前の応答が `#` でコメントアウトされたコンテキストとしてプロンプトの上に追加されます。保存時に Claude Code がこのコメントブロックを削除します |
| `Ctrl+L` | 画面を再描画 | 完全なターミナル再描画を強制し、入力と会話履歴を保持します。ディスプレイが乱れたり部分的に空白になった場合に使用して復旧します。[会話をクリア](https://code.claude.com/docs/ja/fullscreen.md#clear-the-conversation)を参照してください（フルスクリーンレンダリング） |
| `Ctrl+O` | トランスクリプトビューアを切り替え | 詳細なツール使用法と実行を表示し、各アシスタントメッセージにタイムスタンプと使用されたモデルを表示します。また、デフォルトで折りたたまれる行（MCP 呼び出しなど、`Called slack 3 times` という 1 行として表示される行）や[他のセッションからのメッセージ](https://code.claude.com/docs/ja/cross-session-messaging.md#what-a-message-looks-like)（`Message from @<sender>` プレビューとして 1 行で表示される）を展開します |
| `Ctrl+R` | コマンド履歴を逆検索 | 前のコマンドを対話的に検索 |
| `Ctrl+V` または `Cmd+V`（iTerm2）または `Alt+V`（Windows および WSL） | クリップボードから画像を貼り付け | カーソルに `[Image #N]` チップを挿入して、プロンプト内で位置的に参照できます。WSL では、`Ctrl+V` と `Alt+V` の両方がバインドされています。ターミナルが `Ctrl+V` をインターセプトする場合は `Alt+V` を使用してください |
| `Ctrl+B` | バックグラウンドで実行中のタスク | Bash コマンドとエージェントをバックグラウンドで実行します。Tmux ユーザーは 2 回押してください |
| `Ctrl+T` | Claude のタスクチェックリストを切り替え | ステータス領域に[Claude のやることリスト](#task-list)を表示または非表示にします。これはバックグラウンドタスクビューではありません。実行中のシェルとサブエージェントを確認するには [`/tasks`](https://code.claude.com/docs/ja/commands) を使用してください |
| `Ctrl+S` | プロンプトを保存または復元 | 入力にテキストがある場合、それを保存してプロンプトをクリアします。空のプロンプトで再度押すと、保存されたテキスト、カーソル位置、貼り付けられたコンテンツ、および入力モードが復元されるため、保存された `!` [シェルコマンド](#shell-mode-with-prefix)はシェルモードで戻ります |
| `Ctrl+Z` | Claude Code を一時停止 | Unix のみ。プロセスをシェルに一時停止します。`fg` を実行して再開します |
| `Left/Right arrows` | ダイアログタブを循環 | 権限ダイアログとメニューのタブ間を移動します。タブ付きダイアログでは、タブ行がフォーカスされている間、キーはタブを切り替えます。[タブアクション](https://code.claude.com/docs/ja/keybindings.md#tabs-actions)を参照して、フォーカスがどのように移動するかを確認してください |
| `Tab` | オートコンプリート候補を受け入れるか、権限回答にコメントを追加 | プロンプト入力にオートコンプリート候補が表示されている場合、選択された候補を受け入れます。ほとんどの権限プロンプトで、**はい**または**いいえ**がフォーカスされている場合、そのオプションのコメントフィールドを開き、再度押すとフィールドを閉じます。[権限プロンプトに回答するときにコメントを追加](https://code.claude.com/docs/ja/permissions.md#add-a-comment-when-you-answer-a-permission-prompt)を参照してください |
| `Up/Down arrows` または `Ctrl+P`/`Ctrl+N` | カーソルを移動またはコマンド履歴を移動 | 入力が複数の視覚行にまたがる場合（ラップされているか複数行かどうか）、最初にプロンプト内でカーソルを移動します。カーソルが最初または最後の視覚行にある場合、再度押すとコマンド履歴を移動します。メッセージがキューに入っている場合、最初の行から `Up` を押すと代わりに[キューに入れたものを取り戻します](#take-back-what-you-queued) |
| `Esc` | Claude を割り込むか、ダイアログを閉じる | 現在の応答またはツール呼び出しを途中で停止して、リダイレクトできます。Claude はこれまでの作業を保持します。[メッセージがキューに入っている](#queue-messages-while-claude-works)場合、Claude Code は次にそれらを送信します。ダイアログが開いている場合、`Esc` はダイアログを閉じます。フッター項目（[サブエージェントパネル](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)内の行など）が選択されている場合、`Esc` は割り込みの代わりに[それを選択解除](https://code.claude.com/docs/ja/keybindings.md#footer-actions)します。権限プロンプトでは、`Esc` はアクション（[コメントなしの**いいえ**](https://code.claude.com/docs/ja/permissions.md#add-a-comment-when-you-answer-a-permission-prompt)と同じ）を拒否します |
| `Esc` + `Esc` | 入力ドラフトをクリアするか、巻き戻す | [vim モード](#vim-editor-mode)以外では、プロンプト入力にテキストが含まれている場合、ダブル `Esc` はそれをクリアし、ドラフトを履歴に保存して `Up` で呼び出せるようにします。入力が空の場合、ダブル `Esc` は[巻き戻しメニュー](https://code.claude.com/docs/ja/checkpointing.md)を開いて、前の時点からコードと会話を復元または要約できます。vim モードでは、メニューは NORMAL モードから開きます |
| `Ctrl+Enter` または `Ctrl+X Ctrl+S` | キューに入れたメッセージを今すぐ送信 | [キューに入れたメッセージ](#queue-messages-while-claude-works)とドラフトを直ちに送信します。[Claude Code がキューに入れたものを送信するとき](#when-claude-code-sends-what-you-queued)は、Claude が作業中のターンに何が起こるかについて説明しています。[シェルモード](#shell-mode-with-prefix)では、キーはコマンドをキューに入れるだけです。拡張キーを報告しないターミナルでは、`Ctrl+Enter` は通常の `Enter` として到着します。`Ctrl+X Ctrl+S` はすべてのターミナルで機能します。Claude Code v2.1.275 以降が必要です |
| `Shift+Tab`、または Node または Bun ランタイムが VT 入力モードを有効にしない場合は Windows で `Alt+M` | 権限モードを循環 | `default`（モード指標で Manual とラベル付け）、`acceptEdits`、`plan`、および利用可能な場合は `bypassPermissions` と `auto` を循環します。[権限モード](https://code.claude.com/docs/ja/permission-modes.md)を参照してください。ファイル権限プロンプトでは、同じキーが開いている[コメントフィールド](https://code.claude.com/docs/ja/permissions.md#add-a-comment-when-you-answer-a-permission-prompt)を閉じます。フィールドが開いていない場合、プロンプトがそのオプションを提供するときに、セッションの残りの部分でアクションを許可するオプションを選択します。プラン承認プロンプトでは、プランを承認します |
| `Option+P`（macOS）または `Alt+P`（Windows/Linux） | モデルを切り替え | プロンプトをクリアせずにモデルを切り替え |
| `Option+T`（macOS）または `Alt+T`（Windows/Linux） | 拡張思考を切り替え | 拡張思考モードを有効または無効にします。Opus 5.5、Sonnet 5.5、Haiku 5.5、または Fable モデルには効果がありません。これらは常に拡張思考を使用します。macOS で Option を Meta として設定せずに動作します |
| `Option+O`（macOS）または `Alt+O`（Windows/Linux） | 高速モードを切り替え | [高速モード](https://code.claude.com/docs/ja/fast-mode.md)を有効または無効にします |

### テキスト編集

| ショートカット | 説明 | コンテキスト |
| :- | :- | :- |
| `Ctrl+A` | カーソルを現在の行の開始に移動 | 複数行入力では、現在の論理行の開始に移動します |
| `Ctrl+E` | カーソルを現在の行の終了に移動 | 複数行入力では、現在の論理行の終了に移動します |
| `Ctrl+K` | 行の終了まで削除 | 削除されたテキストは貼り付け用に保存されます |
| `Ctrl+U` | カーソルから行の開始まで削除 | 削除されたテキストは貼り付け用に保存されます。複数行入力で複数行にわたってクリアするには繰り返してください。macOS では、iTerm2 および Terminal.app を含むターミナルエミュレータは `Cmd+Backspace` をこのショートカットにマップします |
| `Ctrl+W` | 前の空白文字まで戻って削除 | 削除されたテキストは貼り付け用に保存されます。1 回のプレスでパス全体または `--flag=value` を削除します。前の単語だけを削除するには、macOS で `Option+Delete` を押すか、Windows で `Ctrl+Backspace` を押してください |
| `Ctrl+Y` | 削除されたテキストを貼り付け | `Ctrl+K`、`Ctrl+U`、`Ctrl+W` などの単語または行削除ショートカットで最後に削除したテキストを貼り付けます |
| `Alt+Y`（`Ctrl+Y` の後） | 貼り付け履歴を循環 | 貼り付けた後、以前に削除されたテキストを循環します。macOS では[Option を Meta として](#keyboard-shortcuts)設定する必要があります |
| `Alt+B` | カーソルを 1 単語戻す | 単語ナビゲーション。macOS では[Option を Meta として](#keyboard-shortcuts)設定する必要があります |
| `Alt+F` | カーソルを 1 単語進める | 現在の単語の終了に移動するか、カーソルが単語間にある場合は次の単語の終了に移動します。macOS では[Option を Meta として](#keyboard-shortcuts)設定する必要があります |
| `Alt+D` | 単語の終了まで削除 | 現在の単語の終了まで削除するか、カーソルが単語間にある場合は次の単語の終了まで削除します。削除されたテキストは貼り付け用に保存されます。macOS では[Option を Meta として](#keyboard-shortcuts)設定する必要があります |
| `Ctrl+_` または `Ctrl+Shift+-` | 最後の入力編集を元に戻す | 前の入力テキストとカーソル位置を復元します |

### 編集ショートカットの単語境界

単語ショートカット `Alt+B`、`Alt+F`、`Alt+D`、`Option+Delete`、`Ctrl+Backspace` は、単語を文字と数字の実行として扱うため、`_`、`.`、`/` などの句読点は単語を分離します。プロンプトに `src/utils/foo.ts` がある場合、`Alt+B` を繰り返し押すと `ts`、`foo`、`utils`、`src` の開始で停止します。

`Ctrl+W` は異なります。句読点を無視して前の空白文字まで戻って削除するため、1 回のプレスで `src/utils/foo.ts` 全体を削除します。

中国語や日本語など、スペースなしで書かれたテキストでは、単語ショートカットは依然として 1 回に 1 単語移動または削除します。

これらの readline 規約は Claude Code v2.1.261 以降に適用されます。以前のバージョンでそれらをオンにした [`keybindingFlavor`](https://code.claude.com/docs/ja/settings-reference#keybindingflavor) 設定は非推奨であり、効果がありません。

これらのショートカットは[キーバインディング設定ファイル](https://code.claude.com/docs/ja/keybindings.md)で再マップできません。このファイルにはそれらのアクションがありません。

### テーマと表示

| ショートカット | 説明 | コンテキスト |
| :- | :- | :- |
| `Ctrl+T` | コードブロックの構文強調表示を切り替え | `/theme` ピッカーメニュー内でのみ機能します。Claude の応答のコードが構文色を使用するかどうかを制御します |

### 複数行入力

| 方法 | ショートカット | コンテキスト |
| :- | :- | :- |
| クイックエスケープ | `\` + `Enter` | すべてのターミナルで機能 |
| Option キー | `Option+Enter` | macOS で[Option を Meta として](https://code.claude.com/docs/ja/terminal-config.md#enable-option-key-shortcuts-on-macos)有効にした後 |
| Shift+Enter | `Shift+Enter` | iTerm2、WezTerm、Ghostty、Kitty、Warp、Windows Terminal 1.25 以降でネイティブ。他のターミナルについては、[複数行プロンプトを入力](https://code.claude.com/docs/ja/terminal-config.md#enter-multiline-prompts)を参照してください |
| 制御シーケンス | `Ctrl+J` | 設定なしで任意のターミナルで機能 |
| ペーストモード | 直接貼り付け | コードブロック、ログの場合 |

### クイックコマンド

| ショートカット | 説明 | 注記 |
| :- | :- | :- |
| `/` で開始 | コマンドまたはスキル | [コマンド](#commands)と[スキル](https://code.claude.com/docs/ja/skills.md)を参照してください |
| `!` で開始 | シェルモード | コマンドを直接実行し、その出力をセッションに追加し、Claude がそれに応答するようにします |
| `@` | ファイルパスメンション | ファイルパスオートコンプリートをトリガーします。[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md#message-another-session)を使用するセッションでは、`@` の後に少なくとも 1 文字を入力すると、Claude Code はこのマシン上の他のライブセッションも提案するため、Claude にメッセージを送信するセッションを選択するよう指示できます。Claude Code v2.1.232 以降が必要です |
| `:` | 絵文字ショートコード | 完全な `:name:` を入力して絵文字を挿入するか、2 文字以上で候補を表示します。[絵文字ショートコード](#emoji-shortcodes)を参照してください |
| `?` 空の入力で | ショートカットヘルプパネルを切り替え | 入力にテキストが既に含まれている場合、`?` を入力すると文字が挿入されます |

### トランスクリプトビューア

トランスクリプトビューアが開いている場合（`Ctrl+O` で切り替え）、これらのショートカットが利用可能です。`/tui` を引数なしで実行して、どのレンダラーがアクティブかを確認します。`Ctrl+E` は [`transcript:toggleShowAll`](https://code.claude.com/docs/ja/keybindings) で再バインドできます。

| ショートカット | 説明 |
| :- | :- |
| `?` | キーボードショートカットヘルプパネルを切り替えます。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)が必要です |
| `{` / `}` | vim 段落モーションのように、前または次のユーザープロンプトにジャンプします。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)が必要です |
| `Ctrl+E` | すべてのコンテンツを表示を切り替えます。クラシックレンダラーでのみ利用可能で、[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)では利用できません |
| `[` | 完全な会話をターミナルのネイティブスクロールバックに書き込んで、`Cmd+F`、tmux コピーモード、その他のネイティブツールで検索できるようにします。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md#search-and-review-the-conversation)が必要です |
| `v` | 会話を一時ファイルに書き込んで、`$VISUAL` または `$EDITOR` で開きます。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)が必要です |
| `q`、`Ctrl+C`、`Esc` | トランスクリプトビューを終了します。3 つすべて [`transcript:exit`](https://code.claude.com/docs/ja/keybindings) で再バインドできます |

### 音声入力

| ショートカット | 説明 | 注記 |
| :- | :- | :- |
| `Space` を保持またはタップ | 音声ディクテーション | [音声ディクテーション](https://code.claude.com/docs/ja/voice-dictation.md)が有効になっている必要があります。保持して記録するか、`/voice tap` を実行してタップトグルを実行します。[再バインド可能](https://code.claude.com/docs/ja/voice-dictation.md#rebind-the-dictation-key) |

## コマンド

Claude Code で `/` と入力すると、利用可能なコマンドが表示されます。または `/` の後に任意の文字を入力してフィルタリングできます。`/` メニューには、組み込みコマンド、バンドルされたユーザー作成の [skills](https://code.claude.com/docs/ja/skills.md)、および [plugins](https://code.claude.com/docs/ja/plugins/overview.md) と [MCP servers](https://code.claude.com/docs/ja/mcp.md#use-mcp-prompts-as-commands) によって提供されるコマンドが表示されます。すべての組み込みコマンドがすべてのユーザーに表示されるわけではありません。プラットフォームまたはプランに依存するコマンドもあり、[設計上、メニューから非表示になっているが、完全な名前を入力すると実行される利用可能なコマンドもいくつかあります](https://code.claude.com/docs/ja/commands.md#how-the-command-menu-matches-what-you-type)。

[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md#use-the-mouse) では、`/` コマンドと `@` ファイル提案リストもマウスに応答します。行にマウスを置くとハイライトされ、クリックするとそれが選択されます。

Claude Code に含まれるコマンドの完全なリストについては、[コマンドリファレンス](https://code.claude.com/docs/ja/commands.md) を参照してください。

### プロンプトの途中でコマンドを完成させる

コマンド補完はプロンプトの途中でも機能します。スペースの後に `/` を入力し、その後に名前の最初の文字を入力します。例えば `run the tests, then /com` のようにします。名前がそれらの文字で始まるコマンドのみが一致するため、`/tmp/notes.md` のようなファイルパスではリストが開いたままになりません。Claude Code がコマンド自体を実行するのは、コマンドが [メッセージを開始する](https://code.claude.com/docs/ja/commands.md) 場合のみです。

* **[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md) の場合**：入力中に一致するコマンドがリストとして開き、行がハイライトされていないため、`Enter` キーを押すとプロンプトがそのまま送信されます。`Tab` キーを押すと最上位の一致が挿入されます。または矢印キーと `Enter` キーで行を選択します。
* **フルスクリーン外の場合**：最上位の一致の残りがカーソルでゴーストテキストとして表示され、複数のコマンドが一致する場合は `+2` などのカウントが表示されます。`Tab` キーを押すと唯一の一致が挿入されるか、複数が一致する場合はリストが開き、矢印キーと `Enter` キーで行を選択します。

両方のレンダラーで、プロンプトの途中の裸の `/` で `Tab` キーを押すと、すべてのコマンドがリストされます。

プラグインスキルはその裸の名前でも一致するため、`/deploy` は `myplugin:deploy-app` という名前のスキルを見つけます。一致を挿入すると、Claude Code は完全な `/myplugin:deploy-app` を書き込みます。

## Vim エディタモード

`/config` → Editor mode から vim スタイルの編集を有効にします。

### モード切り替え

| コマンド | アクション | 元のモード |
| :- | :- | :- |
| `Esc` または `Ctrl+[` | NORMAL モードに入ります。Kitty キーボードプロトコルを使用するターミナルでは、`Ctrl+[` は v2.1.242 以降が必要です | INSERT、VISUAL |
| `i` | カーソルの前に挿入 | NORMAL |
| `I` | 行の開始位置に挿入 | NORMAL |
| `a` | カーソルの後に挿入 | NORMAL |
| `A` | 行の終了位置に挿入 | NORMAL |
| `o` | 下に行を開く | NORMAL |
| `O` | 上に行を開く | NORMAL |
| `v` | 文字単位のビジュアル選択を開始 | NORMAL |
| `V` | 行単位のビジュアル選択を開始 | NORMAL |

### INSERT モードのキーシーケンスを再マップ

[`vimInsertModeRemaps`](https://code.claude.com/docs/ja/settings-reference#viminsertmoderemaps) 設定は、2 キーの INSERT モードシーケンスを Escape にマップするため、`jj` のようなマッピングで NORMAL モードに戻ります。

以下の `~/.claude/settings.json` の例は、vim モードをオンにして `jj` を Escape にマップします：

```json theme={null}
{
  "editorMode": "vim",
  "vimInsertModeRemaps": { "jj": "<Esc>" }
}
```

各キーは連続して入力される正確に 2 つの印字可能文字で、`"<Esc>"` は唯一サポートされているターゲットです。

シーケンスの最初の文字を入力すると、通常通り挿入されます。1 秒以内に 2 番目の文字を押すと、保留中の文字が削除され、NORMAL モードに切り替わり、入力に文字は残りません。1 秒のウィンドウの後、または異なるキーが続く場合、両方の文字はリテラルテキストとして残るため、2 つのキーの間で一時停止することで、シーケンスを含む単語を入力できます。

Claude Code は、ユーザー設定ファイル、`--settings` フラグ、および[マネージド設定](https://code.claude.com/docs/ja/managed-settings.md)からのみこの設定を読み込みます。プロジェクトの `.claude/settings.json` または `.claude/settings.local.json` のエントリは無視されるため、チェックアウトされたリポジトリはキーストロークを再マップできません。

### ナビゲーション（NORMAL モード）

| コマンド | アクション |
| :- | :- |
| `h`/`j`/`k`/`l` | 左/下/上/右に移動 |
| `Space` | 右に移動 |
| `w` | 次の単語 |
| `e` | 単語の終わり |
| `b` | 前の単語 |
| `0` | 行の開始 |
| `$` | 行の終わり |
| `^` | 最初の空白以外の文字 |
| `gg` | 入力の開始 |
| `G` | 最後の行の先頭 |
| `f{char}` | 現在の行で次の文字の出現位置にジャンプ |
| `F{char}` | 現在の行で前の文字の出現位置にジャンプ |
| `t{char}` | 現在の行で次の文字の出現位置の直前にジャンプ |
| `T{char}` | 現在の行で前の文字の出現位置の直後にジャンプ |
| `;` | 最後の f/F/t/T モーションを繰り返す |
| `,` | 最後の f/F/t/T モーションを逆方向で繰り返す |
| `%` | 対応する `()`、`[]`、`{}` の括弧にジャンプします。カーソルが括弧の上にない場合は、現在の行の次の括弧を起点にします。Claude Code v2.1.301 以降が必要です |
| `/` | 逆履歴検索を開く、`Ctrl+R` と同じです。空の検索プロンプトはヒントを表示します：代わりにコマンドメニューを開くには、`Esc` を押してから `i` を押してから `/` を押します |

> [!NOTE]
>
> vim NORMAL モードでは、カーソルが入力の開始または終了にあり、それ以上移動できない場合、`j`/`k` と `↑`/`↓` はコマンド履歴をナビゲートします。`←` は空のプロンプトで INSERT だけでなく NORMAL モードからも[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md)を開きます。

### 編集（NORMAL モード）

| コマンド | アクション |
| :- | :- |
| `x` | 文字を削除 |
| `r{char}` | カーソルの下の文字を `{char}` に置換 |
| `dd` | 行を削除 |
| `D` | 行の終わりまで削除 |
| `dw`/`de`/`db` | 単語を削除/終わりまで/逆方向へ |
| `df{char}`/`dt{char}` | 現在の行で次の文字の出現位置まで削除（含む）、または直前まで |
| `dj`/`dk` | 現在の行と下または上の行を削除 |
| `dgg`/`dG` | 現在の行から最初または最後の行まで削除 |
| `d0`/`c0`/`y0` | カーソルから行の開始まで削除、変更、またはヤンク。Claude Code v2.1.281 以降が必要です |
| `d%`/`c%`/`y%` | カーソルから `%` のジャンプ先の括弧までを削除、変更、またはヤンク。Claude Code v2.1.301 以降が必要です |
| `cc` | 行を変更 |
| `C` | 行の終わりまで変更 |
| `cw`/`ce`/`cb` | 単語を変更/終わりまで/逆方向へ |
| `s` | 文字を置換：カーソルの下の文字を削除して INSERT モードに入ります |
| `S` | 行を置換：行をクリアして INSERT モードに入ります |
| `yy`/`Y` | 行をヤンク（コピー） |
| `yw`/`ye`/`yb` | 単語をヤンク/終わりまで/逆方向へ |
| `p` | カーソルの後に貼り付け |
| `P` | カーソルの前に貼り付け |
| `>>` | 行をインデント |
| `<<` | 行をデデント |
| `J` | 行を結合 |
| `u` | 元に戻す |
| `.` | 最後の変更を繰り返す |

### テキストオブジェクト（NORMAL モード）

テキストオブジェクトは `d`、`c`、`y` などのオペレータで機能します：

| コマンド | アクション |
| :- | :- |
| `iw`/`aw` | 内部/周囲の単語 |
| `iW`/`aW` | 内部/周囲の WORD（空白区切り） |
| `i"`/`a"` | 内部/周囲のダブルクォート |
| `i'`/`a'` | 内部/周囲のシングルクォート |
| `i(`/`a(` | 内部/周囲の括弧 |
| `i[`/`a[` | 内部/周囲の角括弧 |
| `i{`/`a{` | 内部/周囲の波括弧 |

### ビジュアルモード

文字単位の選択は `v` を、行単位の選択は `V` を押します。モーションは選択を拡張し、オペレータはそれに直接作用します。

| コマンド | アクション |
| :- | :- |
| `d`/`x` | 選択を削除 |
| `y` | 選択をヤンク |
| `c`/`s` | 選択を変更 |
| `p`/`P` | 選択をレジスタの内容に置換 |
| `r{char}` | 選択されたすべての文字を `{char}` に置換 |
| `~`/`u`/`U` | 選択を切り替え、小文字、または大文字 |
| `>`/`<` | 選択された行をインデントまたはデデント |
| `J` | 選択された行を結合 |
| `o` | カーソルとアンカーを交換 |
| `iw`/`aw`/`i"`/… | テキストオブジェクトを選択 |
| `v`/`V` | 文字単位と行単位を切り替え、またはビジュアルモードを終了 |

`Ctrl+V` を使用したブロック単位のビジュアルモードはサポートされていません。

### vim モードで質問をキャンセル

[Claude が尋ねる質問](https://code.claude.com/docs/ja/tools-reference.md#askuserquestion-tool-behavior)の `Other` 行に自分の回答を入力しているときは、`Esc` を 2 回押すと質問をキャンセルできます。

代わりに 1 回のキー押下でキャンセルするには、[質問をキャンセルする別のキーをバインド](https://code.claude.com/docs/ja/keybindings.md#cancel-a-question-with-one-key-press)します。

## コマンド履歴

Claude Code はあなたが入力したプロンプトの履歴を保持し、上矢印キーでの呼び出しは同じプロジェクトの過去のセッションからプロンプトを取得します。

* 入力履歴は作業ディレクトリごとに保存されます
* `/clear` を実行すると新しいセッションが開始されます。呼び出しの際には新しいセッションのプロンプトが最初に表示され、その後に以前のセッションのプロンプトが表示されます。前のセッションの会話は保存され、再開することができます。
* 同じプロンプトを連続して 2 回送信すると、1 つの履歴エントリが記録されるため、上矢印キーを押すと前の異なるプロンプトにステップします
* 貼り付けたテキストを含むプロンプトを呼び出すと、再度送信する際に Claude Code は完全な貼り付けコンテンツを送信します。コンテンツが [自動的にクリーンアップ](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically) されている場合、Claude Code は文字通りの `[Pasted text #N]` 文字列を送信しません。プロンプトに何が起こるかについては、[大きなコンテンツを貼り付ける](https://code.claude.com/docs/ja/terminal-config.md#paste-large-content) を参照してください
* `!` を使用した履歴展開はデフォルトで無効になっています

### クリアした下書きを復元する

`Ctrl+C` でクリアした下書きを復元するには、クリアした直後、またはメッセージやコマンドを送信した後に `Up` を押します。

* **下書きをクリアした直後**: プロンプトが空のままの状態で `Up` を 1 回押します。Claude Code v2.1.288 以降が必要です。
* **メッセージまたはコマンドを送信した後**: `Up` を押して下書きまで戻ります。Claude Code は現在のセッションでクリアされた直近 10 件の下書きを、貼り付けたテキストや画像とともに保持し、終了時に破棄します。Claude Code v2.1.292 以降が必要です。

### Ctrl+R での逆方向検索

`Ctrl+R` を押してコマンド履歴をインタラクティブに検索します。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md) では、`Ctrl+R` は検索ダイアログを開きます。ダイアログで入力してフィルタリングし、`Up` と `Down` を押してマッチのリストを移動します。プレビューペインには、ハイライトされたマッチの先頭部分が表示されます。

ダイアログで `Ctrl+S` を押すと、スコープをこのセッション、このプロジェクト、すべてのプロジェクトの間で循環させます。`Enter` または `Tab` を押してマッチをプロンプト入力に配置するか、`Esc` を押してキャンセルします。以下のステップは、クラシックレンダラーのインライン検索について説明しています。

1. **検索を開始**: `Ctrl+R` を押して逆方向履歴検索を有効にします
2. **クエリを入力**: 前のコマンドで検索するテキストを入力します。現在のマッチがプロンプト入力に表示されます。
3. **マッチを移動**: `Ctrl+R` をもう一度押して、より古いマッチを循環させます
4. **検索スコープ**: インライン検索は常にすべてのプロジェクトからプロンプトを検索します
5. **マッチを受け入れる**:
   * `Tab` または `Esc` を押して現在のマッチを受け入れ、編集を続けます
   * `Enter` を押して受け入れ、コマンドを直ちに実行します
6. **検索をキャンセル**:
   * `Ctrl+C` を押してキャンセルし、元の入力を復元します
   * 空の検索で `Backspace` を押してキャンセルします

エラーログなど、以前のプロンプトに貼り付けた長い内容しか覚えていない場合にそのプロンプトを見つけるには、`Ctrl+R` を押して貼り付けた内容に含まれる単語を入力します。Claude Code v2.1.314 以降が必要です。

## バックグラウンド Bash コマンド

Claude Code はバックグラウンドで Bash コマンドを実行することをサポートしており、長時間実行されるプロセスが実行されている間も作業を続けることができます。

### バックグラウンド実行の仕組み

Claude Code がコマンドをバックグラウンドで実行する場合、コマンドを非同期で実行し、すぐにバックグラウンドタスク ID を返します。Claude Code はコマンドがバックグラウンドで実行され続けている間、新しいプロンプトに応答できます。

コマンドをバックグラウンドで実行するには、以下のいずれかを行うことができます。

* Claude Code にコマンドをバックグラウンドで実行するよう指示する
* `Ctrl+B` を押して、通常の Bash ツール呼び出しをバックグラウンドに移動する。Tmux ユーザーは tmux のプリフィックスキーのため、`Ctrl+B` を 2 回押す必要があります。

コマンドが完了する前にタイムアウトに達した場合、Claude Code は自動的に[それをバックグラウンドに移動](https://code.claude.com/docs/ja/tools-reference.md#foreground-commands-that-move-to-the-background)します。停止する代わりにバックグラウンドに移動します。ただし、コマンドが `sleep` で始まる場合は除きます。[`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/ja/env-vars#variables) でバックグラウンドコマンドをオフにしているか、[bare モード](https://code.claude.com/docs/ja/headless.md#start-faster-with-bare-mode)で開始している場合、コマンドはタイムアウト時に停止します。タイムアウトを変更するには、[Bash タイムアウト環境変数](https://code.claude.com/docs/ja/tools-reference.md#timeout-and-output-limits)を設定してください。

**主な機能：**

* 出力はファイルに書き込まれ、Claude は Read ツールを使用してそれを取得できます
* バックグラウンドタスクには、追跡と出力取得のための一意の ID があります
* バックグラウンドタスクは、Claude Code が終了するときに自動的にクリーンアップされます。macOS と Linux では、[`/tasks`](https://code.claude.com/docs/ja/commands)からバックグラウンドタスクを停止するか、Claude Code が終了時に停止する場合、`setsid` または `timeout` の下で開始されたものなど、タスクのシェルから切り離されたプロセスも停止します
* セッションを終了する代わりにセッションをバックグラウンドにする場合、バックグラウンドセッションでバックグラウンドタスクが実行され続けます。[実行中のセッションをバックグラウンドにする](https://code.claude.com/docs/ja/agent-view.md#from-inside-a-session)を参照してください
* 出力が 5GB を超える場合、バックグラウンドタスクは自動的に終了され、stderr に理由を示すメモが表示されます
* macOS と Linux では、オペレーティングシステムが重大なメモリプレッシャーを報告する場合、Claude Code は実行中のバックグラウンドタスクを停止します。ただし、セッションが少なくとも 30 分間アイドル状態にあり、ターンまたはサブエージェントが実行されていない場合に限ります
  * [デバッグログ](https://code.claude.com/docs/ja/debug-your-config.md)には、タスクが停止された理由、またはプレッシャーイベントがそれらを実行し続けた理由が記載されています
  * [`CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP`](https://code.claude.com/docs/ja/env-vars) を `1` に設定して、メモリプレッシャー停止をオフにします
* ターミナル、デスクトップアプリ、または VS Code 拡張機能から作業するローカルセッションでのバックグラウンドコマンドには時間制限がありません。`-p` 実行やクラウドセッションなど、無人で実行されるセッションでは、Claude Code はバックグラウンドコマンドを[時間制限](https://code.claude.com/docs/ja/tools-reference.md#time-limit-for-background-commands)に達した時点で停止します
* フォアグラウンド[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)が開始したバックグラウンドコマンドは、そのサブエージェントの実行が終了するときに終了します。完了、失敗、または中断されたかどうかに関わらず。ツール参照の[バックグラウンドコマンドが停止するとき](https://code.claude.com/docs/ja/tools-reference.md#when-a-background-command-stops)を参照してください

バックグラウンドコマンドをオフにするには、[`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/ja/env-vars#variables) 環境変数を `1` に設定してください。これを設定すると、`Ctrl+B` ショートカットや、[スキルのバックグラウンド実行](https://code.claude.com/docs/ja/skills.md#run-skills-in-a-subagent)などの[その他のバックグラウンド機能](https://code.claude.com/docs/ja/env-vars.md#variables)も使用できなくなります。[bare モード](https://code.claude.com/docs/ja/headless.md#start-faster-with-bare-mode)で開始しても同じ効果があります。

**一般的なバックグラウンド実行コマンド：**

* ビルドツール（webpack、vite、make）
* パッケージマネージャー（npm、yarn、pnpm）
* テストランナー（jest、pytest）
* 開発サーバー
* 長時間実行プロセス（docker、terraform）

### `!` プリフィックスを使用したシェルモード

入力に `!` をプリフィックスして、Claude を経由せずにシェルコマンドを直接実行します。

```bash theme={null}
! npm test
! git status
! ls -la
```

シェルモード：

* コマンドとその出力を会話コンテキストに追加します
* リアルタイムの進捗と出力を表示します
* 長時間実行コマンドの同じ `Ctrl+B` バックグラウンド実行をサポートします
* Claude がコマンドを解釈または承認する必要がありません
* 履歴ベースのオートコンプリートをサポートします。部分的なコマンドを入力して `Tab` を押すと、現在のプロジェクトの前の `!` コマンドから完成します
* ライブファイルパスオートコンプリートをサポートします。`./src/` または `~/` などのフォワードスラッシュを含むトークンを入力して、一致するファイルとディレクトリのドロップダウンを表示し、`Tab` を押して受け入れます。Windows でもフォワードスラッシュを使用してください。ドロップダウンは `/` でトリガーされ、`\` ではありません
* 空のプロンプトで `Escape`、`Backspace`、または `Ctrl+U` で終了します
* `!` で始まるテキストを空のプロンプトに貼り付けると、シェルモードが自動的に入力されます。入力された `!` の動作と一致します

セッションが[厳密なサンドボックスモード](https://code.claude.com/docs/ja/sandboxing.md#turn-off-the-retry-with-strict-sandbox-mode)の下にリストされているものの 1 つでない限り、シェルモードで入力するコマンドは、サンドボックスを有効にしている場合でも[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)の外で実行されます。これは、サンドボックスが Claude が実行するコマンドに適用されるためです。

Claude はコマンド出力がトランスクリプトに到達すると自動的に応答するため、`! npm test` を実行して、2 番目のプロンプトなしで失敗の説明を取得できます。応答は通常のプロンプトを送信するのと同じコストがかかります。代わりに応答なしで出力をコンテキストに追加するには、`settings.json` で [`respondToBashCommands`](https://code.claude.com/docs/ja/settings-reference#respondtobashcommands) を `false` に設定します。

## Claude が作業中にメッセージをキューに入れる

Claude が作業中に、メッセージを入力して `Enter` キーを押すと、Claude Code はターンを中断する代わりにメッセージをキューに入れ、送信するまでキューに入れられたエントリを会話に表示します。`!` [シェルコマンド](#shell-mode-with-prefix)と、ほとんどの[コマンド](https://code.claude.com/docs/ja/commands.md)も同じようにキューに入れることができます。ただし、Claude Code が送信直後に実行する `/status` などのコマンドは除きます。

送信されたメッセージとキューに入れられたメッセージは、Claude が応答を開始するまでグレーで表示されるため、Claude がまだ処理していないメッセージを判別できます。[接続された IDE](https://code.claude.com/docs/ja/vs-code-settings.md#the-built-in-ide-mcp-server)からの選択が付いたメッセージをキューに入れた場合、`Enter` キーを押したときに選択していた内容が保持されます。

### Claude Code がキューに入れたものを送信するタイミング

キューに入れたエントリが Claude に到達するタイミングは、何をキューに入れたかによって異なります。

* メッセージ：Claude がツール呼び出しを実行している間にメッセージをキューに入れた場合、Claude Code はそれらのツール呼び出しが完了するとすぐに、同じターン内で Claude に渡します。ターンがメッセージがまだキューに入った状態で終了した場合、別のキープレスなしに送信され、入力した順序で送信されます。
* コマンドとシェルコマンド：Claude Code はターンが終了するまでそれらを保持し、その後 1 つずつ実行し、キューに入れた順序を保持します。

キューに入れたものをターンの終了を待たずに送信するには、`Ctrl+Enter` キーを押します。キューに入れたメッセージがすぐに送信され、入力していたドラフトがある場合はそれがその後ろにキューに入れられます。Claude Code v2.1.275 以降が必要です。

キューに入れた `!` シェルコマンドがメッセージの前にある場合、このキーはターンを中断します。それ以外の場合、ターンに何が起こるかは、キーを押したときに Claude が何をしているかによって異なります。

* シェルコマンド、サブエージェント、または[バックグラウンド](#background-bash-commands)に移動できるその他の作業を実行している：その作業はバックグラウンドに移動して実行を続け、Claude は同じターン内でメッセージを読みます。
* 応答を書き込むだけ、またはバックグラウンドに移動できないものを実行している：Claude Code はターンを中断し、メッセージを次に送信します。v2.1.281 より前では、このキーは両方の場合でターンを中断していました。

[シェルモード](#shell-mode-with-prefix)では、このキーはコマンドをキューに入れるだけです。拡張キーを報告しないターミナルでは、`Ctrl+Enter` は通常の `Enter` として到達し、ドラフトをキューに入れます。`Ctrl+X Ctrl+S` はどのターミナルでも機能します。どちらのキーも [`chat:sendNow` アクション](https://code.claude.com/docs/ja/keybindings#chat-actions)のバインディングです。

`Esc` キーを押してターンを中断し、ドラフトを送信しません。Claude Code はキューに入れたものを保持し、すぐに送信します。

Claude Code は、キューに入れる代わりに、送信直後に実行するコマンドがあります。その中には `/model`、`/effort`、`/fast` があります。これら 3 つはそれぞれ設定を変更します。モデル、effort レベル、または fast mode です。Claude Code が新しい設定を Claude が既に作業しているターンに適用するか、次のターンからのみ適用するかは、コマンドによって異なります。

* [`/model`](https://code.claude.com/docs/ja/model-config#setting-your-model)：Claude Code が[キャッシュ警告](https://code.claude.com/docs/ja/prompt-caching.md#switching-models)を表示する場合は、確認後、Claude Code はそのターン内で次に行うリクエストから新しいモデルを使用します。
* `/effort`：次に送信するメッセージが新しいレベルで実行されます。[Claude が既に作業しているターンで新しいレベルを開始する](https://code.claude.com/docs/ja/model-config.md#when-a-new-effort-level-starts)には、Claude がツール呼び出しを実行している間にメッセージをキューに入れます。
* [`/fast`](https://code.claude.com/docs/ja/fast-mode#toggle-fast-mode)：Claude Code はターンが開始されたときにアクティブだった fast mode 設定を保持するため、速度の変更は次のターンから適用されます。fast mode をオンにすると[モデルも切り替わる](https://code.claude.com/docs/ja/prompt-caching.md#turning-on-fast-mode)場合、Claude Code はそのターン内で次に行うリクエストから新しいモデルを使用します。

### メッセージをキューに入れたままセッションをバックグラウンドに移動する

[`←` を押した](https://code.claude.com/docs/ja/agent-view#switch-sessions-without-leaving-the-terminal)後にセッションがバックグラウンドに移動すると、キューに入れていたメッセージもセッションとともに移動します。Claude は移動先で、送信した順序でそれらを読みます。

コマンドと `!` シェルコマンドは移動できません。また、[IDE の選択](https://code.claude.com/docs/ja/vs-code-settings.md#the-built-in-ide-mcp-server)が付いたメッセージなど、一部のメッセージも移動できません。これらのいずれかがキューに入っている間に `←` を押すと、セッションはフォアグラウンドに留まり、`Cannot open agents` で始まる通知が表示されます。セッションをバックグラウンドに移動するには、そのエントリをキューから取り除いてから、もう一度 `←` を押します。

* **コマンドと `!` シェルコマンド**：ターンの終了時に実行されるのを待つか、[取り戻して](#take-back-what-you-queued)入力ボックスをクリアします。他に何かがキューに入っている間は `!` シェルコマンドを取り戻せないため、実行されるのを待ってください。
* **移動できないメッセージ**：Claude がそれらを読むまで待ちます

### キューに入れたものを取り戻す

入力ボックスの最初の行から `Up` キーを押すと、キューに入れたメッセージとコマンドを取り戻すことができます。Claude Code はそれらをキューから削除し、入力ボックスに 1 行に 1 つずつ、入力していたテキストの前に配置します。テキストを編集して `Enter` キーを押すと、1 つのエントリとして再度キューに入れられます。または、入力ボックスをクリアして削除します。

Claude Code は、入力ボックスが空で、キューに入れたものが他にない場合にのみ、キューに入れたシェルコマンドを取り戻し、その際に入力ボックスをシェルモードに切り替えます。それ以外の場合は、それらをキューに留めておき、`!` プレフィックス付きでリストし、ターンが終了した後に実行します。

`←` が[セッションをバックグラウンドに移動するのを待っている](https://code.claude.com/docs/ja/agent-view.md#switch-sessions-without-leaving-the-terminal)間にキューに入れたテキストを取り戻した場合、テキストは入力ボックスに残り、Claude Code は切り替えをキャンセルします。セッションが移動する瞬間に取り戻した場合、テキストはフォアグラウンド画面とともに消えます。このテキストは送信されていません。取り戻した各メッセージは、それぞれ個別のエントリとして[コマンド履歴](#command-history)に保存されます。復元するには、セッションを再度開き、キューに何もない状態で空のプロンプトで `Up` キーを押します。

## プロンプト提案

セッションを最初に開くと、Claude Code はプロンプト入力に薄い灰色で表示されたコマンド例を表示して、開始を支援します。このコマンド例はプロジェクトの git 履歴から選択されるため、最近作業していたファイルが反映されます。

Claude が応答した後、Claude Code は会話履歴に基づいて次のプロンプトを提案できます。例えば、複数部分のリクエストからのフォローアップステップや、ワークフローの自然な続きなどです。

* `Tab` キーまたは `Right arrow` キーを押して提案をプロンプト入力に配置し、`Enter` キーを押して送信します
* 入力を開始して提案を閉じます

Claude Code は、これらの次のプロンプト提案を、セッションが使用しているのと同じモデルへのバックグラウンドリクエストで生成します。このリクエストはプランの使用制限または API コストにカウントされます。会話のプロンプトキャッシュを再利用するため、主にキャッシュ読み取りと少数の出力トークンで構成されるため、追加コストは最小限です。

### Claude Code が提案をスキップする場合

インタラクティブモードでは、Claude Code はデフォルトでプロンプト提案をオフにし、`/config` の **Prompt suggestions** トグルを、[フィーチャーフラグを取得しないセッション](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)（サードパーティプロバイダー上のセッションや Claude アプリゲートウェイを通じたセッションなど）および[インストールまたはアップグレード後の最初のセッション](https://code.claude.com/docs/ja/env-vars.md#first-session-after-an-install-or-upgrade)（フラグがまだ到着していないセッション）で非表示にします。

Claude Code は、以下を含むいくつかの状況で個別の提案もスキップします。

* 不要なコストを避けるため、プロンプトキャッシュがコールドの場合
* 会話の最初のターンの後、一部のセッションで
* 前の応答がエラーで終了した場合
* Plan Mode にいる場合
* アカウントが使用制限に近い、またはその制限に達している場合。制限に達するまでこのスキップが適用されないようにするには、[`CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION`](https://code.claude.com/docs/ja/env-vars) を `true` に設定します。v2.1.238 より前では、変数が `true` に設定されていても、Claude Code は制限に近い場合に提案をスキップしていました
* [agent team](https://code.claude.com/docs/ja/agent-teams.md) では、デフォルトでチームメイトのセッションで。リーダーのセッションは提案を表示します

`Showing fewer prompt suggestions · use one to bring them back` という通知は、提案を使用しないまま連続して多数見送ったため、Claude Code が提案を表示する頻度を下げていることを意味します。通常の頻度に戻すには、提案を使用するか、[`CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION`](https://code.claude.com/docs/ja/env-vars) を `true` に設定します。

Print Mode では、Claude Code はデフォルトでは提案を生成しません。Claude Code が生成した各ターンの後に `prompt_suggestion` メッセージを出力するには、`-p "<prompt>" --output-format stream-json --verbose` で [`--prompt-suggestions`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を渡します。ジェネレータはここでも非常に短い会話とコールドプロンプトキャッシュをスキップするため、単一の短い `-p` クエリは何も出力しない可能性があります。

### プロンプト提案をオフにする

プロンプト提案を完全に無効にするには、以下のいずれかを使用します。

* `/config` で **Prompt suggestions** をオフにします
* 設定ファイルで [`promptSuggestionEnabled`](https://code.claude.com/docs/ja/settings-reference#promptsuggestionenabled) を `false` に設定します
* [`CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION`](https://code.claude.com/docs/ja/env-vars) 環境変数を `false` に設定します。これは設定よりも優先されます。
  ```bash theme={null}
  export CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false
  ```

組織全体でプロンプト提案をオフにするには、[managed settings](https://code.claude.com/docs/ja/managed-settings.md) で `promptSuggestionEnabled` を `false` に設定します。また、ユーザーが独自の環境変数で再度有効にできないように、managed [`env`](https://code.claude.com/docs/ja/settings-reference#env) キーの下で `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` を `false` に設定します。

## You should know の提案

「You should know」は、Claude が明示せずに選んだトレードオフや、誤っている可能性のある結果など、知っておくべきなのに見落としているかもしれない事柄を 1 つ探します。見つかると、プロンプト入力欄の上に短いメモを表示します。

```text theme={null}
  Heads up · There was a change to how folder sharing starts in June, which may have bumped usage metrics artificially.
  1: Learn more   2: Knew this already   0: Dismiss
```

これは Claude Code の[組み込み mod](https://code.claude.com/docs/ja/plugins/mods/overview.md#mods-built-into-claude-code) の 1 つで、Claude Code に組み込まれたプラグインであり、デフォルトではオフになっています。Claude Code v2.1.287 以降が必要です。

オンになっている間は、Claude が長めのタスクを進めるにつれて、サイドエージェントが会話をときどき読み直します。サイドエージェントは同じモデルへの別のリクエストであり、ツールを持たないため、ファイルを読んだり、コマンドを実行したり、Claude の動作を変更したりすることはできません。

組織でこの mod が利用可能な場合、claude.ai アカウントまたは Console API キーで Claude API に直接接続していると、`/plugin` に表示されます。[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)や [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)を介して接続している場合や、[`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) からキーを取得している場合は表示されません。直接接続の場合でも、次のセッションでは表示されません。

* `DISABLE_TELEMETRY` が設定されているセッションなど、mod が依存する[機能フラグを取得しない](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)セッション
* フラグがまだ届いていない、[インストールまたはアップグレード後の最初のセッション](https://code.claude.com/docs/ja/env-vars.md#first-session-after-an-install-or-upgrade)

オンにするには、Claude Code のプロンプトで次を実行します。

```text theme={null}
/plugin enable cc-plugin-you-should-know@builtin
```

`/plugin` に mod が表示されない環境では、有効化コマンドは、このプロジェクトにプラグインがインストールされていないと応答します。

### チェックのコスト

mod がオンの間、チェックはセッションで使用しているのと同じモデルへのバックグラウンドリクエストであり、プランの使用制限または API コストにカウントされます。各チェックでは、Claude のコンテキストに既にあるもの、つまりツールの結果を含むこれまでの会話を送信し、その後に mod 自体の指示と最近のメモのテキストを送信します。会話部分は、Claude 自身の次のリクエストと同じ条件でセッションの[プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md)から読み取られます。数千トークンに及ぶ指示と、サイドエージェントの応答は、チェックのたびに全額課金されます。

チェックの実行を確認するには、Claude Code を起動する前にシェルで [`CLAUDE_CODE_YOU_SHOULD_KNOW_DEBUG=1`](https://code.claude.com/docs/ja/env-vars) を設定します。

### メモに応答する

空のプロンプト入力欄に、選択肢の数字だけを入力します。メモには次の選択肢があります。

* **Learn more**：メモの下に短い説明を開き、独自の選択肢を表示します。
  * **Understood**：説明を閉じ、そのトピックを既知としてマークします
  * **Chat in main session**：メモをプロンプト入力欄に引用し、質問を追加して Claude に送信できるようにします
  * **Dismiss**：トピックを既知としてマークせずに閉じます
* **Knew this already**：メモを閉じ、そのトピックを既知としてマークします。
* **Dismiss**：メモを閉じます。

**Chat in main session** で送信しない限り、メインエージェントはメモを見ることはありません。

Claude Code は、最近のメモと既知としてマークしたトピックを、`~/.claude/plugins/store/` の下にある `cc-plugin-you-should-know` で始まる名前のファイルに保存します。どのセッションからも読み書きされないまま [`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) 設定の日数が経過すると、Claude Code はこのファイルを削除します。メモとトピックをそれより早く消去するには、セッションが実行されていないときにそのファイルを削除してください。

### You should know をオフにする

You should know をオフにするには、次のいずれかを使用します。

* Claude Code のプロンプトで `/plugin disable cc-plugin-you-should-know@builtin` を実行するか、`/plugin` の [**Built-in** タブ](https://code.claude.com/docs/ja/plugins/mods/overview.md#mods-built-into-claude-code)からプラグインをオフにする
* 先に **Learn more** を開かずにメモで **Dismiss** を選んだ後、20 秒後に消える `Dismissed.` の行で **Turn off suggestions** を選ぶ

## 絵文字ショートコード

プロンプト入力で `:` に続けて絵文字ショートコードを入力すると、絵文字が挿入されます。

* `:heart:` などの完全なショートコードを入力すると、Claude Code は閉じる `:` を入力した直後に ❤️ に置き換えます
* `:` に加えて名前の少なくとも 2 文字を入力します（例：`:hea`）。提案ポップアップが開き、`Tab` または `Enter` を押してハイライトされた絵文字を挿入します

ショートコードは入力の開始時またはスペースの後に続く必要があります。単語または URL 内の `:` は提案を開きません。

この機能をオフにするには、`settings.json` で [`emojiCompletionEnabled`](https://code.claude.com/docs/ja/settings-reference#emojicompletionenabled) を `false` に設定します。これにより、提案ポップアップとインライン置換の両方が無効になります。

## 入力中にスペルチェックを実行する

Claude Code は、入力中にプロンプト入力のスペルミスのある単語に下線を引くことができます。入力ボックス内のテキストのみをチェックし、Claude の返信やファイルはチェックしません。また、入力ボックスが [シェルモード](#shell-mode-with-prefix)、`Ctrl+R` 履歴検索、または [音声入力](https://code.claude.com/docs/ja/voice-dictation.md) にある場合は何もチェックしません。

スペルチェックはデフォルトでオフになっており、Claude Code は [スクリーンリーダーモード](https://code.claude.com/docs/ja/accessibility.md) では何もチェックしません。

### 前提条件

* [aspell](https://github.com/GNUAspell/aspell)、[hunspell](https://github.com/hunspell/hunspell)、または [ispell](https://en.wikipedia.org/wiki/Ispell) をインストールし、`PATH` に含まれていることを確認してください。Claude Code は、Windows の `.cmd` シムを含むすべてのプラットフォームで、見つかった 3 つのうち最初のものを実行します。
* プログラムが `PATH` にあることを確認するには、ターミナルで `aspell --version`、`hunspell --version`、または `ispell -v` を実行してください。

### スペルチェックをオンまたはオフにする

Claude Code は [`spellcheck`](https://code.claude.com/docs/ja/settings-reference#spellcheck) 設定を 3 つの場所から読み込み、プロジェクトの `.claude/settings.json` と `.claude/settings.local.json` では無視します。使用している場所からオンにしてください。

> [tab] ユーザー設定
>
> `~/.claude/settings.json` に `spellcheck` を追加してください。これは、[ユーザー設定](https://code.claude.com/docs/ja/settings.md#where-settings-live) の残りの部分と同様に、開くすべてのプロジェクトに適用されます。
>
> ```json theme={null}
> {
>   "spellcheck": { "enabled": true }
> }
> ```

> [tab] コマンドライン
>
> `spellcheck.json` などの JSON ファイルに `spellcheck` を保存してください。
>
> ```json theme={null}
> {
>   "spellcheck": { "enabled": true }
> }
> ```
>
> 次に、ファイルを `--settings` に渡してください。これはそのセッションのみに適用されます。
>
> ```bash theme={null}
> claude --settings spellcheck.json
> ```

> [tab] 管理設定
>
> 組織の [管理設定ソース](https://code.claude.com/docs/ja/permissions.md#managed-settings) の 1 つに `spellcheck` を追加してください。これは、それらの設定を受け取るすべてのユーザーに適用され、ユーザーはそれをオフにすることはできません。
>
> ```json theme={null}
> {
>   "spellcheck": { "enabled": true }
> }
> ```

スペルチェックがオンになっていることを確認するには、スペルミスのある単語とスペースを入力してください。Claude Code は単語に下線を引きます。下線が引かれない場合は、[Claude Code が何も下線を引かない場合](#when-claude-code-underlines-nothing) を参照してください。スペルチェックを再度オフにするには、同じ場所で `enabled` を `false` に設定するか、`spellcheck` を削除してください。

Claude Code が実行する 3 つのプログラムのうちどれを実行するか、どの辞書を使用するか、または下線の色を選択するには、同じ場所で `enabled` の隣に次のフィールドのいずれかを追加してください。

* `checker`: `aspell`、`hunspell`、または `ispell`。
* `language`: チェッカーの形式の辞書名（`en_GB` など）。Claude Code は、パスや空白を含む名前など、プレーンな辞書名ではない値を無視し、チェッカーはデフォルト辞書を使用します。
* `color`: `yellow` などの色名、または `#rrggbb`、`#rgb`、`rgb(r,g,b)`、`ansi256(n)`、または `ansi:<name>` 値。Claude Code はデフォルトではテーマのエラー色を使用し、認識しない値に対しても同様です。

例えば、この `spellcheck` 設定は hunspell を `en_GB` 辞書で実行し、単語を黄色で下線を引きます。

```json theme={null}
{
  "spellcheck": {
    "enabled": true,
    "checker": "hunspell",
    "language": "en_GB",
    "color": "yellow"
  }
}
```

3 つの場所のうち複数に `spellcheck` 設定がある場合、Claude Code は 1 つだけを使用します。管理設定が最初に、次に `--settings`、次にユーザー設定です。2 つの場所からフィールドを組み合わせることはありません。例えば、`--settings` が `spellcheck` を設定する場合、ユーザー設定の `language` は効果がありません。

### Claude Code が下線を引く内容

入力を一時停止した直後、Claude Code は辞書が認識しない単語に下線を引きます。入力中の単語は、カーソルがその単語を通り過ぎるまでそのままにします。また、コードのように見えるテキストもスキップします。

* `/help`、`@` メンション、URL、ファイルパス、`--verbose` などのフラグなどのコマンド
* 数字、アンダースコア、または最初の後に大文字を含む単語、およびバッククォート内のテキスト

Claude Code は、中国語、日本語、韓国語、タイ語、ラオ語、クメール語、およびミャンマー語のテキストもスキップします。

Claude Code には独自の単語リストがありません。単語がスペルミスであるかどうかは、チェッカーが判断します。Claude Code が単語に下線を引くのを停止するには、チェッカーのドキュメントに従って、チェッカーの個人辞書に単語を追加してください。Claude Code はそれを再起動した後、新しい単語を取得します。

### Claude Code が何も下線を引かない場合

Claude Code がチェッカーを実行し続けることができない場合、何も下線を引きません。

* チェッカーがインストールされていない、または `checker` で指定したものが見つからない
* チェッカーが 2 回連続で失敗する（起動時またはセッション中）。Claude Code は最初の失敗後に再起動し、2 番目の失敗後はチェックを停止します（Claude Code を再起動するまで）
* チェッカーが 15 秒以上かかって回答する（3 回）。毎回、Claude Code は待機していた単語をマークしません。3 回目の後、Claude Code を再起動するまでチェックを停止します

これらのうちどれが起こったかを確認するには、スペルチェックをオンにして `claude --debug` を開始し、単語を入力してください。次に、`~/.claude/debug/<session-id>.txt` のデバッグログで `[spellcheck]` 行を探してください。1 行は Claude Code が開始したプログラムに名前を付けるか、探したが見つからなかったプログラムをリストします。後の行は停止した理由を説明します。そこの辞書欠落エラーは、チェッカーが `language` 値の辞書を持っていないか、`language` が設定されていない場合はデフォルトの辞書を持っていないことを意味します。1 つをインストールするか、`language` を持っている辞書に設定してください。

## プロンプト内の見えない文字

貼り付けたテキストには、タグ文字、双方向制御、ゼロ幅スペースなど、ターミナルが何も描画しない Unicode 文字が含まれる可能性があるため、プロンプトには見えないテキストが含まれることがあります。コピーしたテキストがターミナルに描画されない命令を含まないようにするため、Claude Code は Enter キーを押すときにそれらの文字を削除してから、何かを送信します。プロンプトと、プロンプトに含まれる任意の折りたたまれた[貼り付けテキスト参照](https://code.claude.com/docs/ja/terminal-config.md#paste-large-content)の内容の両方をクリーンアップします。Claude Code はペルシア語とインド系スクリプトが書く結合文字と、絵文字シーケンス内のセレクタを保持します。

Claude Code が何かを削除した場合、クリーンアップされたプロンプトを送信するか、確認できるように入力ボックスに戻すかのどちらかです。どちらになったかは、通知で確認できます。

* **`Removed 3 invisible characters from your prompt`**: 入力ボックスが空の場合、プロンプトはそれらの文字を除いて送信されています。プロンプトがまだ残っている場合は送信されていないため、もう一度 Enter キーを押してください。
* **`Removed 3 invisible characters · review your prompt · Enter to send`**: 何も送信されていません。入力ボックス内のクリーンアップされたプロンプトを確認してから Enter キーを押すと、表示されたとおりに送信されます。

`claude "fix the login bug"` のようにコマンドラインでプロンプトを渡す場合、Claude Code は文字を削除し、通知を表示し、クリーンアップされたプロンプトを送信します。クリーンアップされたプロンプトが `/` で始まる場合は、代わりに Claude Code はそれを入力ボックスに入れて、確認して送信するようにします。

## /diff で変更内容を確認する

`/diff` を実行して、Claude Code を離れることなく、ワーキングツリーの変更内容を確認できます。Claude がこれまでに行った編集と、コミットしていないその他の変更が表示されます。`/diff` で開くものは、有効になっているレンダラーによって異なります。

* **[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)**：[diff パネル](#diff-panel)が会話の横に開きます。パネルは開いたままで、作業を続ける間も更新されます。
* **クラシックレンダラー**：[diff ダイアログ](#diff-dialog)がプロンプトの上に開き、読み終わったら閉じます。

パネルとダイアログはどちらも、[Claude Code に組み込まれた mod](https://code.claude.com/docs/ja/plugins/mods/overview.md#mods-built-into-claude-code) の 1 つである `cc-plugin-diff` によって提供されます。`/plugin` でこの mod を無効にすると、`/diff` は代わりに Claude Code の以前のパネルと [diff ビューアー](https://code.claude.com/docs/ja/keybindings.md#diff-actions)を開きます。

`/diff` が git から読み取る変更では、サブモジュールは単一のエントリとして表示され、それもサブモジュールが指すコミットが変わった場合のみです。サブモジュール内のファイルへの編集はそこには表示されません。Claude がファイルを編集すると、パネルとダイアログには各ターンの編集を示すビューも表示されます。これらのターンビューは git ではなく Claude のファイル編集から作成されるため、Claude がシェルコマンドを通じて行った変更は、ワーキングツリーのビューである `Current` の下にのみ表示されます。

### Diff パネル

diff パネルは、変更されたファイルを追加行数と削除行数とともにリストアップし、リストの下に各ファイルの差分を表示します。Claude Code は、Claude がファイルを編集するか、シェルコマンドを実行するたびに、パネルを更新します。パネルを閉じるには、`/diff` を再度実行するか、ヘッダーの `✕` をクリックします。

パネルを使用するには、以下が必要です。

* [フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)
* Git リポジトリ
* 少なくとも 110 列幅のターミナル
* Claude Code v2.1.287 以降

ターミナルが少なくとも 144 列幅の場合、Claude がファイルの編集を開始すると、パネルは自動的に開きます。`/diff` で自分で開いた後、後続のセッションでは、Claude がそれに適した幅のターミナルでファイルを編集するとすぐにパネルが開きます。パネルを閉じると、このセッションと後続のセッションでも閉じたままになり、`/diff` を再度実行するまで開きません。

パネルが開いている間、以下のことができます。

* **ファイルにジャンプする**：リストの行をクリックします。マウスホイールでパネルをスクロールします。ファイルリスト自体が長すぎて収まらない場合は、`Alt+Up` と `Alt+Down`、または `Ctrl+Up` と `Ctrl+Down` でスクロールします。
* **ファイルの変更について Claude に質問する**：[`Current` ビュー](#diff-dialog)で、ファイルの差分の上にあるファイル名の右側の `ask` ボタンをクリックします。次のプロンプトにそのファイルの差分が含まれ、そのプロンプトを送信するまでボタンには `asked ✓` と表示されます。別のファイルについて質問すると、最初のファイルの差分がそのファイルの差分に置き換えられます。
* **1 つのターンの編集を表示する**：パネルのヘッダーにある `source` ピッカーをクリックし、`Up` と `Down` でターンを選択して `Enter` を押します。ターンには `T1`、`T2` などのラベルが付きます。ピッカーは Claude がファイルを編集すると表示され、`Current` を選ぶとワーキングツリーに戻ります。
* **パネルが除外するファイルを表示する**：リストはテストファイルと生成されたファイルをスキップし、このセッション前の変更を下部の 1 行に折りたたみます。いずれかのカウント行をクリックして展開します。
* **パネルが比較する対象を変更する**：`Ctrl+X B` を押して、このセッションの変更から、コミットされていない変更を 1 つのリストとして、デフォルトブランチからの分岐以降のすべてに循環します。Claude Code は、各リポジトリの選択を記憶します。

ファイルリストのスクロールや比較対象の変更に使うキーを再バインドするには、[Diff パネルアクション](https://code.claude.com/docs/ja/keybindings.md#diff-panel-actions)を参照してください。

マージ、リベース、チェリーピック、またはリバートが完了していない間、パネルは最後に git から読み取った変更を表示し続けるため、その操作で取り込まれる変更でパネルが埋まることはありません。パネルは操作の終了後の最初の更新時（たとえば、Claude が次にファイルを編集したとき）に更新されます。

### Diff ダイアログ

diff ダイアログは、プロンプトの上に枠付きのブロックとして開き、変更されたファイルを追加行数と削除行数とともにリストアップします。ファイルは `HEAD` と比較されるか、このリポジトリで最後に [diff パネルで選択した](#diff-panel)対象と比較されます。

Claude がファイルを編集すると、リストの上に `source` ピッカーが表示されます。ピッカーには、Claude にファイルを編集させた各プロンプトに対して 1 つずつ、`T1`、`T2` などのラベルが付いたターンビューが用意されます。ターンビューにはそのターンの編集のみが表示され、`Current` を選ぶとワーキングツリーに戻ります。

ダイアログでは次のキーを使用します。

* **上と下**：ファイルを選択します。
* **Enter**：選択したファイルの差分を開きます。上下、または PageUp と PageDown でスクロールします。
* **Esc**：ファイルの差分からリストに戻るか、リストからダイアログを閉じます。
* **Tab**：`source` ピッカーに移動し、上下で `Current` ビューまたはターンビューを選択して Enter を押します。`Current` ビューのファイルの差分では、`ask` ボタンがハイライトされるまで Tab を押します。Enter を押すと、そのファイルの差分が次のプロンプトに添付されます。

## /btw で補足質問をする

`/btw` を使用して、現在の作業に関する質問をしながら、会話履歴に追加しないようにします。

```
/btw what was the name of that config file again?
```

Claude は、会話にすでに含まれている内容（ユーザーのメッセージ、Claude の返答、Claude が収集したツール結果）からサイドクエスチョンに回答します。Claude がすでに読み込んだコード、以前に行った判断、その他セッション内のあらゆる内容について質問できます。後のサイドクエスチョンからは、それ以前のサイドクエスチョンも参照できます。Claude Code は、ユーザーがクリアするまで、質問のたびに最新 20 件のやり取りを再送します。質問と回答が会話履歴に入ることはありません。ターミナルでは、閉じることのできるオーバーレイに表示されます。ターミナルはこのスレッドをメモリに保持します。`x` を押すと以前のやり取りをクリアできます。また、スレッドは Claude Code を終了すると消去されます。

VS Code 拡張機能については、[VS Code での補足質問](#side-questions-in-vs-code)を参照してください。

* **Claude の作業中でも利用可能**: Claude が応答を処理している間でも `/btw` を実行できます。サイドクエスチョンは独立して実行され、メインのターンを中断しません。Claude がまだ書いている途中の返信を除き、これまでの会話のすべてを参照できます。
* **ツールアクセスなし**：補足質問は既にコンテキストにあるものからのみ回答します。
* **単一の応答**：オーバーレイにはフォローアップターンがありません。スレッドを続行するには、別の `/btw` 質問をしてください。ローカルセッションで完全なツールアクセスを続行するには、`f` を押してこの質問と回答を[バックグラウンドサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)にフォークします。
* **低コスト**：会話の[プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md)がウォーム状態の間、補足質問は回答自体を超えるコストはほとんどかかりません。

5 つの最新の以前の補足質問は、現在の回答の上に薄い色のリストとして表示され、古いものの数がカウントされます。

オーバーレイを却下した後に戻るには、質問なしで `/btw` を実行します。オーバーレイは最新のやり取りで再度開きます。

回答が表示されたら、オーバーレイはこれらのキーを受け入れます。

| キー | アクション |
| :- | :- |
| `Space`、`Enter`、`Escape` | 回答を却下してプロンプトに戻る |
| `Up` / `Down` | 回答をスクロール |
| `Shift+Left` / `Shift+Right` | この回答と以前の `/btw` 回答の間をステップします。`Shift+Left` は古い回答に移動し、`Shift+Right` は現在の回答に戻ります。`[` と `]` も同じことを行い、ターミナルが矢印キーで `Shift` を報告しない場合に使用します。`Tab` / `Shift+Tab` は同じ回答をサイクルします。Claude Code v2.1.257 以降が必要です |
| `c` | 回答をクリップボードに生の Markdown としてコピーします。マウス選択の代わりにこれを使用してください。マウス選択はソーステキストではなく、ハードラップされたターミナルレンダリングをキャプチャします |
| `f` | 親会話にこの質問と回答を継承する[フォークされたサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)を開始して、完全なツールアクセスで続行できるようにします。現在のセッションに留まり、プロンプトの下の[パネル](https://code.claude.com/docs/ja/sub-agents.md#observe-and-steer-running-forks)でフォークを見つけます。ローカルセッションでのみ利用可能 |
| `x` | 現在の回答の上に表示される以前の `/btw` やり取りのリストをクリア |

接続された[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#attach-to-a-session)では、`Left` はデタッチしてエージェントビューに戻ります。これは、回答がまだ到着している間でも行われます。補足質問は、あなたが離れている間も実行を続けます。次回セッションに接続するときに、オーバーレイは補足質問、またはその回答で再度開きます。v2.1.257 より前では、`Left` はそこでデタッチしませんでした。

`/btw` は完全な会話、または[開いているサブエージェントのトランスクリプト](#ask-btw-about-a-subagent)を参照しますが、ツールはありません。[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)はツールを持ち、受け取るプロンプトから開始します。[フォーク](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)はこの会話のコピーから開始します。`/btw` を使用して、Claude がこのセッションから既に知っていることについて質問してください。サブエージェントを使用して、何か新しいことを見つけてください。

### サブエージェントについて /btw で質問する

[サブエージェントのトランスクリプトを開いている](https://code.claude.com/docs/ja/sub-agents.md#observe-and-steer-running-forks)場合、Claude はメインの会話ではなくそのトランスクリプトから `/btw` に回答するため、サブエージェントが何をしたかを質問できます。そのトランスクリプトからの後続の `/btw` は、そこから行った補足質問のみを参照します。Claude Code v2.1.314 以降が必要です。

[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)のチームメイトのトランスクリプトからの場合、Claude はメインの会話から回答します。

### VS Code での補足質問

[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code-guide.md#work-with-responses)のチャットパネルでは、`/btw` はオーバーレイではなく補足質問パネルを開き、そのパネルでフォローアップ質問をします。拡張機能は v2.1.227 以降が必要です。

補足質問はスレッドを形成します。スレッドはウィンドウの再読み込み後も保持されます。Claude Code は最新 20 件のやり取りを保持し、Claude Code が[保持期間を安全に判断できる](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)限り、[`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) のスケジュールに従って保存済みのスレッドを期限切れにします。スレッドをクリアするには、補足質問パネルのゴミ箱アイコンをクリックします。

## タスクリスト

タスクリストは Claude のやることリストです。複数ステップの作業を計画するために Claude が作成したアイテムで、保留中、進行中、完了を示すインジケーターが付いています。バックグラウンドタスクビューとは別です。実行中のシェルとサブエージェントを確認するには、代わりに [`/tasks`](https://code.claude.com/docs/ja/commands) を使用してください。

リストは、タスク追跡ツールを持つセッションにのみ入力されます。Claude Code は [Opus 4.7、Sonnet 4.6、Haiku 4.5、およびそれ以前のモデル](https://code.claude.com/docs/ja/tools-reference.md#task-tool-availability) でデフォルトでこれらのツールを提供します。他のモデル（Claude Code が認識しないモデル ID を含む）では、`CLAUDE_CODE_ENABLE_TODO_TOOLS=1` でオプトインするか、[タスクツールの利用可能性](https://code.claude.com/docs/ja/tools-reference.md#task-tool-availability) の下にある他の方法のいずれかを使用しない限り、リストは空のままです。セッションにツールがある場合、タスクリストは次のように機能します。

* `Ctrl+T` を押してタスクリストビューを切り替えます。表示は一度に最大 5 つのタスクを表示します。Claude がまだチェックリストアイテムを作成していない場合、表示するものがないため、切り替えは目に見える効果がありません
* リストを展開したままにしておくと、Claude Code は `--resume` や `--continue` などでタスクがまだあるセッションを次回起動したときに、展開されたビューを復元します
* すべてのタスクを表示したり、クリアしたりするには、Claude に直接尋ねてください。「すべてのタスクを表示して」または「すべてのタスクをクリアして」
* タスクはコンテキスト圧縮後も保持され、Claude がより大規模なプロジェクトで整理された状態を保つのに役立ちます
* タスクリストをセッション間で共有するには、`CLAUDE_CODE_TASK_LIST_ID` を `~/.claude/tasks/` 内の名前付きディレクトリを使用するように設定します。`CLAUDE_CODE_TASK_LIST_ID=my-project claude`

## セッションの要約

ターミナルから離れた後に戻ると、Claude Code はこれまでのセッションで何が起きたかの 1 行の要約を表示します。この要約は、最後に完了したターンから少なくとも 3 分が経過し、ターミナルがフォーカスされていない状態で、バックグラウンドで生成されるため、戻ってきたときに準備ができています。要約はセッションに少なくとも 3 ターンがある場合にのみ表示され、連続して 2 回表示されることはありません。

`/recap` を実行して、オンデマンドで要約を生成します。これはユーザー自身が要求した場合にのみ実行されます。Slack、Teams、またはプロジェクトのスレッドから中継されたメッセージに含まれていた場合は、要約の代わりに[通知](https://code.claude.com/docs/ja/errors.md#recap-only-runs-when-you-ask-for-it-yourself)が表示されます。クラウドのスケジュールタスクが送信したプロンプトに `/recap` が含まれていた場合も、通知が表示されます。

セッションの要約はすべてのプランとプロバイダーでデフォルトでオンになっています。自動要約をオフにするには、`/config` を開いて **Session recap** をオフにします。自動要約は非対話モードでは表示されません。Claude Code は自動要約と `/recap` 出力の両方を 400 文字に制限しています。

## 使用制限に達した後も少しの間作業を続ける

タスクの途中で claude.ai プランの 5 時間の[使用制限](https://code.claude.com/docs/ja/errors.md#youve-hit-your-session-limit)に達した場合でも、Claude は区切りのよいところまで少しの間作業を続けられます。この作業はラップアップ枠で実行され、週間制限にカウントされます。

Claude がこの枠を使用している間は、プロンプトの下に次のように始まる行が表示されます。

```text theme={null}
Usage limit reached · wrapping up · limit resets 3:45pm · clau.de/wrap-up
```

枠が終了した後も作業を続けるには、Claude Code のプロンプトで [`/usage-credits`](https://code.claude.com/docs/ja/costs#add-usage-credits-to-your-subscription) を実行するか、[リセットを待ちます](#wait-for-a-usage-limit-to-reset)。対象となるユーザーや枠が適用される頻度については、ヘルプセンターの [Claude Code Wrap-Up Allowance](https://support.claude.com/en/articles/17040437-claude-code-wrap-up-allowance) を参照してください。

## 使用制限がリセットされるまで待機する

claude.ai の[使用制限](https://code.claude.com/docs/ja/errors.md#youve-hit-your-session-limit)が Claude Code の途中でタスクを停止した場合、Claude Code はオープンセッションで待機し、制限がリセットされた後に自動的にタスクを続行します。自動続行は、claude.ai サブスクリプションでサインインしたインタラクティブセッションではデフォルトで有効です。Claude Code v2.1.234 以降が必要です。

Claude Code が待機している間、セッションの下部に、制限がリセットされる時刻と Claude が続行する時刻を示す行が表示されます。

```text theme={null}
Usage limit reached · limit resets 3:45pm
Continuing automatically at 3:45pm · Esc to cancel
```

いずれの行にも、これらの文言の後に追加の内容が続く場合があります。たとえば、1 行目にはヘルプリンク、2 行目には `/usage-credits to continue now` が表示されることがあります。

セッションをオープンのままにしておいてください。その後の動作は、待機の終わり方によって異なります。

* **リセット時**：2 行目が `Continuing shortly · Esc to cancel` に変わります。その後、会話に `Usage limit reset · Continuing automatically` が表示され、Claude Code は Claude に停止した場所からタスクを再開するよう促します。最後のメッセージは再送信されません。
* **コンピューターがスリープした後**：約 30 分以上スリープし、スリープ中に制限がリセットされた場合、1 行目は `Your usage limit has reset` と表示されます。`Enter` キーを押して続行してください。スリープが短かった場合や、リセット前にスリープが終了した場合は、Claude Code が自動的に続行します。
* **早期**：待機中に `/usage-credits` で[使用クレジットを追加](https://code.claude.com/docs/ja/costs.md#add-usage-credits-to-your-subscription)したり、`/upgrade` の後に再度サインインしたり、`/model` でモデルを切り替えたりした場合、Claude Code は使用可能な使用量があるかどうかを確認し、ある場合はすぐに続行します。ブラウザで自分で行ったアップグレードまたは購入の後は確認されません。[`opusplan`](https://code.claude.com/docs/ja/model-config#opusplan-model-setting) および他のモデル設定で異なるモデルでプランモードを実行する場合、Claude Code はリセットを待機します。

続行されたタスクでも、Claude Code は通常どおり[権限](https://code.claude.com/docs/ja/permissions.md)を求めるため、不在の間にタスクが権限プロンプトで停止する可能性があります。タスクが再び制限に達した場合、待機が再び開始されます。

自動続行が 3 回行われると、自動続行は停止し、`Automatic continue stopped after repeated usage-limit hits` という通知が表示されます。次にどうするかを選ぶには `/rate-limit-options` を実行してください。別のプロンプトを送信するか、そのメニューから待機を選択すると、回数のカウントは最初からやり直しになります。複数のリセットウィンドウにまたがって実行される [`/goal`](https://code.claude.com/docs/ja/goal) や[セッションスコープのスケジュールタスク](https://code.claude.com/docs/ja/scheduled-tasks.md)でも、自動続行は 3 回の続行後に停止します。

### 待機をキャンセルする

行が表示されている間に、空のプロンプトで `Esc` キーを押すか `Ctrl+C` を押すか、[`/rate-limit-options`](https://code.claude.com/docs/ja/commands#all-commands) を実行して **Don't continue automatically** を選択してください。Claude Code は `Automatic continue cancelled` で始まる行で確認します。

キャンセル後、プロンプトを送信するか、`/rate-limit-options` から**Wait here, then continue automatically** で始まる行を再度選択するまで、何も続行されません。Claude Code はそのリセットウィンドウに対して自動的に待機を開始しません。次のリセットウィンドウは新たに開始されます。

待機は以下の場合にもタスクを続行せずに終了します。

* **プロンプトを送信する**：Claude Code は待機する代わりにプロンプトを送信します。そのプロンプトも制限に達した場合、プロンプトは会話に残り、Claude Code は再び待機を開始します。
* **Claude Code を終了する**：セッションを再開しても待機は再開されません。
* **会話の所有者が変わる**：`/login` でアカウントを切り替えたり、会話をクリアまたはリワインドしたり、`/resume` で別のセッションを再開したり、`/teleport` で取得したり、`/tui` または [`/restart`](https://code.claude.com/docs/ja/commands#all-commands) で再起動したり、セッションを Claude Desktop、バックグラウンドセッション、またはクラウドに渡したりします。
* **設定がオフになるか、リセットが 24 時間を超える**：これは Claude Code が自動的に開始した待機のみを終了します。`/rate-limit-options` から選択した待機はカウントダウンを続けます。
* **続行がブロックされる**：続行プロンプトをブロックする[`UserPromptSubmit` フック](https://code.claude.com/docs/ja/hooks#userpromptsubmit)、またはモデルに到達する前の失敗により、待機が終了します。Claude Code は続行が実行されなかったことを通知します。プロンプトを送信して続行してください。

### 自分で待機を開始する

Claude Code は以下の場合に自動的に待機を開始しません。

* **リモートコントロールとエージェントチームメイトセッション**：そのターミナルにいる人は依然として開始できます。
* **24 時間以上先のリセット**：週単位の制限は数日先にリセットされる可能性があります。
* **そのファミリー外のモデルを実行している間の Opus または Sonnet 制限**：次のターン時にその制限に達しない可能性があります。[`opusplan`](https://code.claude.com/docs/ja/model-config#opusplan-model-setting) および制限されたファミリーでプランモードを実行する他のモデル設定はこの例外を取得しません。

これらの場合、および自動続行がオフの場合、Claude Code は自分のターミナルで制限に達したときに、リセットウィンドウごとに 1 回使用制限オプションメニューを開きます。**Wait here, then continue automatically** で始まる行を選択して待機を開始してください。[リモートコントロール](https://code.claude.com/docs/ja/remote-control.md)または[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)メイトセッションでは、自分で `/rate-limit-options` を実行してメニューを開いてください。

Claude Code は以下の場合に待機をまったく提供しません。

* **バックグラウンドセッションと `-p` 実行**：メニュー行は利用できません。
* **API キー、クラウドプロバイダー、および使用量ベースの課金**：そこでの使用はリクエストごとにメーター化されるため、待機するリセットはありません。
* **保存された claude.ai ログインのない[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway#subscriptions-and-gateways)**：Claude Code は保存された claude.ai ログインがアクティブな認証情報である場合にのみ待機を提供します。

### 自動続行をオフにする

`/config` で **Continue automatically at usage limit** をオフにするか、ユーザー設定で [`autoContinueAtUsageLimit`](https://code.claude.com/docs/ja/settings-reference#autocontinueatusagelimit) を `false` に設定してください。`/config autoContinueAtUsageLimit=false` も機能します（`-p` を含む）が、この設定は無人実行を許可するものであるため、`key=value` 形式でオンに戻すことはできません。

## PR レビューステータス

オープンなプルリクエストを持つブランチで作業している場合、Claude Code はフッターに「PR #446」などのクリック可能な PR リンクを表示します。リンクには、レビュー状態を示す色付きの下線があります：

* 緑：承認済み
* 黄：レビュー待ち
* 赤：変更をリクエスト
* グレー：ドラフト

プルリクエストがマージまたはクローズされると、バッジは消えます。

`Cmd+click`（macOS）または `Ctrl+click`（Windows/Linux）でリンクをクリックして、プルリクエストをブラウザで開きます。

ステータスは、`git push` または `gh pr create` や `gh pr merge` などのプルリクエストを変更する `gh pr` コマンドがセッションで成功するとすぐに更新されます。

Claude Code は、SSH または tmux 経由でよく発生するターミナルでハイパーリンクサポートを検出できない場合でも、バッジをハイパーリンクとしてレンダリングします。[`FORCE_HYPERLINK=0`](https://code.claude.com/docs/ja/env-vars) を設定して、バッジをプレーンテキストとしてレンダリングします。

[`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](https://code.claude.com/docs/ja/env-vars) を設定すると、Claude Code はプルリクエストまたはマージリクエストのステータスをチェックしません。

> [!NOTE]
>
> GitHub リポジトリの PR ステータスには GitHub トークンが必要です。Claude Code はリモートのホストに基づいてトークンを検出します：
>
> * **github.com**：`GH_TOKEN` または `GITHUB_TOKEN`、または `gh auth login` で保存されたトークン。トークンがない場合、フッターは `gh` CLI がインストールされていないときは `install gh for PR status` を表示し、インストールされているときは `gh auth login for PR status` を表示します
> * **`GH_HOST` として設定された GitHub Enterprise ホスト**：`GH_ENTERPRISE_TOKEN` または `GITHUB_ENTERPRISE_TOKEN`、または `gh auth login --hostname <host>` で保存されたトークン。トークンがない場合、フッターは同じヒントを表示します
> * **その他の GitHub ホスト**：`gh auth login --hostname <host>` で保存されたトークン。トークンがない場合、Claude Code はバッジもヒントも表示しません

### GitLab マージリクエスト

オープンな GitLab マージリクエストを持つブランチで作業している場合、Claude Code は、通常は GitHub PR リンクが表示されるフッタースロットに、クリック可能な `MR !N` バッジを表示します。色付きの下線はマージリクエストの状態を示します：

* 緑：GitLab がマージリクエストをマージ可能として報告
* 黄：その他のオープン状態
* グレー：ドラフト

マージリクエストがマージまたはクローズされると、バッジは消えます。

`git push` または `glab mr create` や `glab mr merge` などのマージリクエストを変更する `glab mr` コマンドがセッションで成功するとすぐに更新されます。

バッジを取得するには、以下が必要です：

* Claude Code v2.1.234 以降
* gitlab.com またはセルフマネージドインスタンスのいずれかを指す、GitLab ホストへのリポジトリリモート
* `PATH` 上の [`glab` CLI](https://gitlab.com/gitlab-org/cli)。`glab auth login` で認証済み

Claude Code はステータスをチェックするときに `glab` のトークン環境変数（`GITLAB_TOKEN` など）を無視するため、エクスポートされたトークンだけではバッジが取得されません。Claude Code はまた、セッションごとに 1 回 `glab` とそのログインを探すため、`glab` をインストールした後または `glab auth login` を実行した後に Claude Code を再起動してください。

## Issue 参照リンク

Claude が `owner/repo#123` という形式で issue を言及する場合、ターミナルがハイパーリンクをサポートしていれば、その参照をクリックして開くことができます。Claude Code がターミナルのハイパーリンクサポートを検出できない場合は、[`FORCE_HYPERLINK`](https://code.claude.com/docs/ja/env-vars) を `1` に設定してリンクをオンにするか、`0` に設定して参照をプレーンテキストのままにしておくことができます。

リンクは 2 部構成の `owner/repo#123` 形式でのみ取得できます。以下は プレーンテキストのままです：

* 単独の `#123`
* `group/subgroup/project#123` などのネストされた GitLab パス
* コードスパンまたはコードブロック内の任意の参照
* 約 1,000 行または 100,000 文字を超える応答内の任意の参照

Claude Code は、参照が指すリポジトリではなく、git remote から識別したリポジトリのホストに対してリンクを構築します：

| リポジトリのホスト | `owner/repo#123` のリンク先 |
| :- | :- |
| github.com、GitHub Enterprise ホスト、または以下にリストされていないホスト | `https://<host>/owner/repo/issues/123` |
| gitlab.com | `https://gitlab.com/owner/repo/-/issues/123` |
| bitbucket.org、codeberg.org、または gitea.com | リンクなし；参照はプレーンテキストのままです |

## 関連項目

* [スキル](https://code.claude.com/docs/ja/skills.md) - カスタムプロンプトとワークフロー
* [チェックポイント](https://code.claude.com/docs/ja/checkpointing.md) - Claude の編集を巻き戻し、前の状態を復元
* [CLI リファレンス](https://code.claude.com/docs/ja/cli-reference.md) - コマンドラインフラグとオプション
* [設定](https://code.claude.com/docs/ja/settings.md) - 設定オプション
* [メモリ管理](https://code.claude.com/docs/ja/memory.md) - CLAUDE.md ファイルの管理
