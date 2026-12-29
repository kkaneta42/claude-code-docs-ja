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

# セッションの管理

> Claude Code の会話に名前を付け、再開し、分岐し、切り替えます。`--continue`、`--resume`、`--from-pr`、`/resume` ピッカー、セッション命名、トランスクリプトのエクスポート、およびトランスクリプトの保存場所について説明します。

[セッション](https://code.claude.com/docs/ja/glossary.md#session)は、プロジェクトディレクトリに紐付けられた保存済みの会話です。Claude Code は作業中にセッションをローカルに保存するため、中断したところから再開したり、別のアプローチを試すために分岐したり、タスク間を切り替えたりできます。

VS Code 拡張機能は [CLI の会話履歴を共有](https://code.claude.com/docs/ja/vs-code-settings.md#continue-a-conversation-in-the-cli)しており、[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md#work-in-parallel-with-sessions)は [CLI セッションを再開](https://code.claude.com/docs/ja/desktop.md#coming-from-the-cli)できます。このページでは CLI について説明します。クラウドセッションについては、[クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を参照してください。

## セッションを再開する

セッションは作業中に [ローカルトランスクリプトファイル](#export-and-locate-session-data)に継続的に保存されるため、終了後または `/clear` を実行した後に再開できます。これらのエントリポイントを使用します。

| コマンド | 機能 |
| :- | :- |
| `claude --continue` | 現在のディレクトリで最新のセッションを再び開きます |
| `claude --resume` | [セッションピッカー](#use-the-session-picker)を開きます |
| `claude --resume <name>` | 指定されたセッションを直接再開します |
| `claude --resume <session-id>` | [その ID のセッション](#resume-by-session-id-or-name)を再開します |
| `claude --resume <transcript-path>` | その絶対パスにある `.jsonl` [トランスクリプトファイル](#where-transcripts-are-stored)に保存されているセッションを再開します |
| `claude --from-pr <number>` | そのプルリクエストにリンクされたセッションでフィルタリングされたセッションピッカーを開きます |
| `/resume` | アクティブなセッション内から別のセッションに切り替えます |

### 実行中のバックグラウンドセッションを再開する

`claude --resume` または `/resume` で再開する会話が、実行中の [バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)に属する場合、Claude Code は実行中のセッション自体を開きます。コマンドラインで `--bg` を使用すると、再開は代わりに [バックグラウンドディスパッチ](https://code.claude.com/docs/ja/agent-view.md#from-your-shell)になります。v2.1.285 より前は、Claude Code は拒否し、`claude attach <id>` でセッションを開くか、先に `claude stop <id>` で停止するよう指示していました。

* **シェルから**：`claude --resume <session>` は、トランスクリプト自体を読み込む代わりに、同じターミナルでそのセッションに対して [`claude attach`](https://code.claude.com/docs/ja/agent-view#attach-to-a-session)を実行します。`claude --resume <session> "check the tests too"` のようにコマンドラインで渡すプロンプトは、最初にセッションの次のターンとして送信され、Claude Code は `Sent your prompt to the background session (<id>); opening it…` を出力してからアタッチします。ターミナルで入力した `claude -p --resume <session> "prompt"` も同じように動作するため、`-p` はその実行を非対話型に保ちません。

  Claude Code は、コマンドラインに以下のいずれかがある場合、セッションを開きません。

  * パイプまたはリダイレクトされた入力または出力
  * `--permission-mode`、`--model`、`--settings` などのセッションを設定するフラグ
  * `--output-format json` または `--json-schema` などの出力を読み込むフラグ
  * `--max-turns` または `--max-budget-usd` などの実行を制限またはリワインドするフラグ

  これらのいずれかがある場合、または [エージェントビューがオフになっている](https://code.claude.com/docs/ja/agent-view.md#turn-off-agent-view)場合、Claude Code は何も送信せず、ステータス 1 で終了し、セッションがバックグラウンドで実行中であることを出力し、それを開く `claude attach <id>` コマンドを表示するか、ID を判定できない場合は `claude agents` で見つけるよう指示します。代わりに会話のコピーを再開するには、`--fork-session` を追加します。フラグを適用した自分のセッションで会話そのものを続行するには、`claude stop <id>` を実行してからコマンドを再度実行します。

  `/` または `!` で始まるプロンプトは送信されず、セッションが質問への回答を待っている間のプロンプトも送信されません。どちらの場合も Claude Code はセッションを開かず、メッセージには `Your prompt was not sent to it` と理由が含まれます。
* **セッション内から**：`/resume` は現在の会話をバックグラウンドに移動し、このターミナルを実行中のセッションにアタッチし、`Opening "<title>", running in the background (<id>)` を出力します。空のプロンプトで `←` を押すとエージェントビューに戻ります。エージェントビューには、離れた会話も一覧表示されます。現在の会話をバックグラウンドに移動できない場合（例えば、すでにバックグラウンドセッションにアタッチしている場合や、セッション永続性がオフの場合）、`/resume` は代わりに実行する `claude attach` コマンドを出力します。

### 再開されたセッションが復元するもの

Claude Code がトランスクリプトから会話を読み込むと、再開されたセッションは会話とそれに保存された状態を復元します。

* 会話履歴：メッセージ、ツール呼び出し、および結果。セッションが [コンテキスト圧縮](https://code.claude.com/docs/ja/context-window.md#what-survives-compaction)されていた場合、Claude は、最後の圧縮の要約、その圧縮で要約されずに残ったメッセージ、およびそれ以降のすべてのメッセージを使って続行します。
* モデル：`claude --resume` または `--continue` では、セッションは使用していたモデルで続行されます。ただし、[再開されたセッションが使用するモデル](https://code.claude.com/docs/ja/model-config.md#which-model-a-resumed-session-uses)に記載されている場合は除きます。
* 権限モード：`claude --continue`、`claude --resume <session-id>`、または `claude --resume <name>`（名前が 1 つのセッションと一致する場合）で `-p` なしでターミナルから再開する場合、Claude Code はセッションが使用していた権限モードを復元します。ただし、[再開時の権限モード](#permission-mode-on-resume)に記載されている場合は除きます。このセクションでは、セッションピッカー、`/resume`、および `claude -p` で再開する場合も扱います。復元されたモードを上書きするには、`--permission-mode` または `--dangerously-skip-permissions` を渡します。
* アクティブなゴール：セッションが終了したときにまだアクティブだった [ゴール](https://code.claude.com/docs/ja/goal.md#resume-with-an-active-goal)は引き継がれます。
* セッションスコープのスケジュールタスク：復元されます（[例外](https://code.claude.com/docs/ja/scheduled-tasks.md#limitations)あり）。バックグラウンド Bash およびモニタータスクは復元されません。
* バックグラウンド作業：前のプロセスとともに終了した [バックグラウンドサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)、バックグラウンド Bash コマンド、または [ワークフロー](https://code.claude.com/docs/ja/workflows.md)は、再開されたトランスクリプトに完了しなかったというメモとして表示されます。

#### 再開時に再度渡すフラグ

> [!NOTE]
>
> [バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#what-persists-across-restarts)を実行中に再び開く場合、または停止後に `--bg` を付けて完全なセッション ID で再開する場合は、起動フラグを繰り返し指定しないでください。

それ以外の `claude --continue` または `claude --resume` では、Claude Code は以下のような [フラグ](https://code.claude.com/docs/ja/cli-reference.md#cli-flags)を復元しないため、再度渡してください。

* **MCP サーバー**：`--mcp-config`
* **プラグイン**：`--plugin-dir`
* **ディレクトリ**：`--add-dir`（例：`claude --continue --add-dir ../shared`）。`/add-dir` で追加したディレクトリにも `--add-dir` を使用します。
* **追加の設定**：`--settings`
* **フォールバックモデル**：`--fallback-model`
* **ツールアクセス**：`--tools`、`--allowedTools`、`--disallowedTools`

`--system-prompt` および `--append-system-prompt` については、[再開された会話のシステムプロンプトフラグ](https://code.claude.com/docs/ja/cli-reference.md#system-prompt-flags-in-resumed-conversations)を参照してください。

#### 再開時の権限モード

Claude Code が再開されたセッションをどの権限モードで開始するかは、再開方法によって異なります。以下のケースは、Claude Code がトランスクリプトから会話を読み込む場合に適用されます。代わりに [実行中のバックグラウンドセッションを開く](#resume-a-running-background-session)場合、そのセッションは現在の権限モードを保持します。

* ターミナル：`claude --continue`、`claude --resume <session-id>`、または `claude --resume <name>`（名前が 1 つのセッションと一致する場合）で `-p` なし。Claude Code はセッションが使用していた権限モードを復元します。ただし、表に記載されている場合は除きます。復元されたモードを上書きするには、`--permission-mode` または `--dangerously-skip-permissions` を渡します。
* 非対話型：`claude -p --resume` または `claude -p --continue`。Claude Code は新しい `claude -p` 実行が開始される権限モードで実行を開始します。ただし、plan モードで終了したセッションは、[以下の条件](#resume-in-plan-mode-with-p)を満たす場合に plan モードで再開されます。
* VS Code：拡張機能の会話パネル。表は、plan モードで終了した会話のみを扱います。その他については、[過去の会話を再開](https://code.claude.com/docs/ja/vs-code-guide.md#resume-past-conversations)を参照してください。
* 起動時のセッションピッカー：[セッションピッカー](#use-the-session-picker)から選択したセッション。`claude --resume` だけで開いたか、`claude --from-pr` で開いたか、複数のセッションと一致する名前で開いたかに関わらず。Claude Code は、同じコマンドラインから新しいセッションを開始する場合の権限モードでセッションを開始します。ただし、plan モードで終了したセッションは plan モードで再開されます。`--permission-mode`、`--dangerously-skip-permissions`、または `--fork-session` を渡した場合、Claude Code は plan モードを復元しません。それ以外の保存された権限モードは復元されません。
* セッション内の `/resume`（引数の有無を問わず）：切り替え先の会話は、現在のセッションの権限モードで続行されます。ただし、plan モードで終了した会話は、`--permission-mode` または `--dangerously-skip-permissions` で Claude Code を起動した場合でも plan モードで再開されます。その会話がこの Claude Code の実行中にすでに開かれていた場合（開始時の会話や、`/clear` または `/resume` で離れた会話など）は、代わりに現在の権限モードで続行されます。

コマンドラインから、または `/resume` で再開したときに plan モードが戻らない場合は、次の原因も確認してください。

* [拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)によって [`ExitPlanMode`](https://code.claude.com/docs/ja/tools-reference) ツールが削除されている
* [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) 設定がオンになっている

非対話型および VS Code の経路で plan モードを復元するには Claude Code v2.1.246 以降が必要です。各行は、セッションが終了した権限モード、ターミナル、非対話型、および VS Code の経路のどれで再開するか、および Claude Code が再開されたセッションを開始する権限モードを示します。

| セッションが終了した権限モード | 再開方法 | 再開後の権限モード |
| :- | :- | :- |
| `bypassPermissions` | ターミナル | 新しいセッションが開始される権限モード。再度 [権限をバイパス](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)するには、起動時にその起動フラグのいずれか、または [ユーザー設定、`--settings`、または管理設定](https://code.claude.com/docs/ja/settings-reference#permissions-defaultmode)の `permissions.defaultMode: "bypassPermissions"` で有効にします |
| `plan` | ターミナル | plan モード。`--fork-session` を使用した場合は、新しいセッションが開始される権限モード |
| `plan` | ターミナル。拒否ルールによって `ExitPlanMode` が削除されている場合、または `permissions.denyInsteadOfPrompting` がオンの場合 | 新しいセッションが開始される権限モード |
| `auto` | ターミナル | `auto`。アカウントがまだ [auto モードの要件](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を満たしている場合のみ |
| Manual | ターミナル | 新しいセッションが [組み込みデフォルト](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in)により auto モードで開始される場合は Manual。設定ファイルの `defaultMode` が [有効になる](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in)場合、Claude Code は代わりに再開されたセッションをそのモードで開始します |
| `plan` | 非対話型。[以下の条件](#resume-in-plan-mode-with-p)を満たす場合 | plan モード |
| 任意のモード | 非対話型。その他の場合 | 新しい `claude -p` 実行が開始される権限モード |
| `plan` | VS Code | plan モード。ただし [VS Code の例外](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#plan-mode-is-off-after-you-resume)あり |

##### `-p` で plan モードで再開する

`claude -p --resume` または `claude -p --continue` の実行は、以下の条件がすべて成立する場合にのみ plan モードで再開されます。

* [`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags)を渡し、[`--permission-prompts none`](https://code.claude.com/docs/ja/headless#turn-off-permission-prompts-in-unattended-runs)を渡さないことで、Claude Code がプランを承認のために提示できること
* [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) がオンになっていない
* `--permission-mode` または `--dangerously-skip-permissions` を渡さない
* `--fork-session` を渡さない
* 実行が [チャネル](https://code.claude.com/docs/ja/channels.md)を通じて開始されていない
* [拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)によって `ExitPlanMode` ツールが削除されていない

### 「Resume this conversation?」ダイアログ

セッションの再開時に「Resume this conversation?」ダイアログが表示された場合、その見積もりは、保存された会話だけで 5 時間の使用制限のうちどれだけを使用するかの割合です。この見積もりには、すでに使用した分は含まれません。

Pro、Max、および Ultra プランでは、長い会話を [長い休憩の後](https://code.claude.com/docs/ja/prompt-caching.md#resuming-a-session)に再開する場合、または別のモデルで再開する場合に、このダイアログが表示されることがあります。見積もられた使用量は、**Resume** を選択した時点ではなく、その後に最初のメッセージを送信した時点で発生します。次のタスクに保存された会話がまだ必要かどうかで選択してください。

* **Resume**：保存された会話で作業を続けます。
* **Start a new conversation**：保存された会話を必要としない作業に切り替えます。後で再び開くには、プロンプトで [`/resume`](#use-the-session-picker) を実行します。この見積もりは、新しい会話での最初のメッセージには適用されません。Claude がこの会話を参照できるとオプションに表示されている場合は、新しい会話でも以前の作業に言及できます。

> [!NOTE]
>
> **Resume from summary** オプションのある別のダイアログが表示された場合は、そのオプションを選択すると、保存された [バックグラウンド要約](https://code.claude.com/docs/ja/settings-reference.md#precomputecompactionenabled)から続行することで、使用制限の消費を抑えられます。そのダイアログで **Don't ask again** を選択すると、「Resume this conversation?」ダイアログもオフになります。

### セッションピッカーが検索する場所

Claude Code はセッションをプロジェクトディレクトリごとに保存します。デフォルトでは、セッションピッカーは以下を表示します。

* 現在の worktree からのセッション。[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)を含み、リストで `bg` とマークされています
* 他の場所で開始され、`/add-dir` で現在のディレクトリを追加したセッション

`Ctrl+W` を使用してリポジトリのすべての worktree に拡張するか、`Ctrl+A` を使用してこのマシン上のすべてのプロジェクトに拡張します。

Claude が開いたターミナルウィンドウ内など、別のセッションの中で対話型セッションを開始した場合、そのセッションは自分で開いたターミナルのピッカーには表示されません。そこでは `claude --continue` もそのセッションをスキップします。

* **セッションを再開するには**：[トランスクリプトファイル](#where-transcripts-are-stored)名にある ID を使用して `claude --resume <session-id>` を実行します。セッションが [保存されていなかった](https://code.claude.com/docs/ja/errors.md#transcript-saving-is-off-child-session-marker)場合は、再開できません。
* **次のセッションをピッカーに表示するには**：セッションの開始時に [`CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1`](https://code.claude.com/docs/ja/env-vars) を設定します。Claude が開始した tmux サーバー内のセッションは、すでにピッカーに表示されます。

#### `/loop`、`-p`、Agent SDK、およびバックグラウンドセッション

最初のプロンプトが [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks#run-a-prompt-repeatedly-with-%2Floop)コマンドだったセッションはピッカーに表示されず、`claude --continue` もそれらをスキップします。

Claude Code は [`claude -p`](https://code.claude.com/docs/ja/headless)または [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md)で作成されたセッションをセッションピッカーから除外し、`claude --continue` からも除外します。それでも、セッション ID を `claude --resume <session-id>` に渡すことで再開できます。[`claude -p --continue`](https://code.claude.com/docs/ja/headless#continue-conversations)を実行すると、Claude Code は `-p`、SDK、および `/loop` セッションを含めます。

`claude --continue` は完了した [バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)を開きますが、実行中のセッションは開きません。完了したバックグラウンドセッションを開くには Claude Code v2.1.257 以降が必要です。最新の会話が [バックグラウンドに移動した](https://code.claude.com/docs/ja/agent-view.md#send-the-session-to-the-background)セッションで、そこで実行中の場合、Claude Code は `Your most recent conversation is running in the background` と表示して終了し、そのセッションの ID を表示します。[`claude agents`](https://code.claude.com/docs/ja/agent-view#attach-to-a-session)からセッションにアタッチするか、`claude --resume` を実行して別のセッションを選択します。

#### 他の worktree やプロジェクトのセッション

同じリポジトリの別の worktree からセッションを選択すると、Claude Code はそこで再開します。セッション自体の worktree が存在しなくなった場合、Claude Code は [現在のディレクトリで再開](https://code.claude.com/docs/ja/worktrees.md#resume-a-worktree-session)します。関連のないプロジェクトからセッションを選択すると、Claude Code は代わりに `cd` と再開コマンドをクリップボードにコピーします。そのプロジェクトのディレクトリが存在しなくなった場合、Claude Code は失敗する `cd` コマンドをコピーするのではなく、現在のディレクトリでセッションを再開します。

[`/cd`](https://code.claude.com/docs/ja/commands)でセッションを移動すると、新しいディレクトリのプロジェクトストレージに再配置されるため、その後そのディレクトリのピッカーに表示されます。

#### セッション ID または名前で再開する

`claude --resume <session-id>` は任意のディレクトリから実行できるため、別の場所で開始されたセッションや [`/cd`](https://code.claude.com/docs/ja/commands)で移動したセッションも再開できます。Claude Code は次の順序で ID を検索します。

1. 現在のプロジェクトディレクトリとその git worktree
2. このマシン上の他のすべてのプロジェクト

プロジェクト横断の検索では、その ID のメッセージを含むトランスクリプトを保持している他のプロジェクトがちょうど 1 つの場合にのみ ID が解決されます。そのため、手動でコピーされた重複がある場合、Claude Code は任意のコピーを再開するのではなく、見つからないと報告します。保存されたセッションが ID と一致しない場合、Claude Code は `No conversation found with session ID: <session-id>` と報告します。

名前で再開する場合は、現在のリポジトリとその worktree 全体で解決されます。どちらの形式も完全一致を探し、別の worktree に存在する場合でも直接再開します。

| コマンド | 完全一致 | あいまいな名前 |
| :- | :- | :- |
| `claude --resume <name>` | 直接再開します | セッションピッカーを開き、名前を検索語として事前入力します |
| `/resume <name>` | 直接再開します | エラーを報告します。セッションピッカーを開くには、引数なしで `/resume` を実行します |

## セッションに名前を付ける

セッションに説明的な名前を付けて、セッションピッカーで見つけやすく、名前で再開できるようにします。これは複数のタスクを並行して処理している場合に最も重要です。

| 時期 | 名前を設定する方法 |
| :- | :- |
| 起動時 | `claude -n auth-refactor` |
| セッション中 | `/rename auth-refactor`。名前はプロンプトバーにも表示されます |
| セッションピッカーから | セッションをハイライトして `Ctrl+R` を押します |
| プラン受け入れ時 | [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)でプランを受け入れると、既にそのセッションに名前を付けていない限り、プランに基づいて生成されたタイトルがセッションに付けられます |
| claude.ai または Claude アプリから | [Remote Control セッション](https://code.claude.com/docs/ja/remote-control.md#connect-from-another-device)の名前を変更します。Claude Code は CLI でも同じ名前を適用します。Claude Code v2.1.221 以降が必要です |
| デスクトップアプリから | [デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md#organize-and-find-sessions)でセッションの名前を変更します |

CLI ルートまたは claude.ai からセッションに名前を付けたら、`claude --resume <name>` または `/resume <name>` で再開できます。デスクトップアプリセッションは[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md#work-in-parallel-with-sessions)で再開されます。

名前を付けないセッションでも、Claude Code が割り当てる 2 つのラベルが付けられます。生成されたタイトルのみが再開ハンドルとして機能します。

* デフォルト表示名：作業ディレクトリの名前に 2 文字のサフィックスを付けたもの（例：`my-app-3f`）で、インタラクティブセッションの起動時に付けられます。この名前は、[`claude agents --json`](https://code.claude.com/docs/ja/agent-view#list-sessions-as-json) の出力など、実行中セッションのリストに表示され、設定した名前または生成されたタイトルに置き換えられるまで使われます。v2.1.341 より前では、セッションに名前を付けるかプランを受け入れるまで、デフォルト表示名がそのまま残ります。

  v2.1.349 以降で Remote Control がオンの場合、タイトルのないセッションは、claude.ai と Claude アプリに表示される名前（`mac-quiet-otter` など）でリストに表示されます。

* 生成されたタイトル：セッションに名前を付けない場合、Claude Code はセッションのタイトルを生成します。タイトルは最初のプロンプトの短い要約で、通常は Haiku クラスモデルである小型/高速モデルへのバックグラウンドリクエストで作成されます。シェルまたはスクリプトから直接開始する `claude -p` 実行は生成されません。

  [`CLAUDE_CODE_DISABLE_TERMINAL_TITLE`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定すると、ターミナルと Agent SDK のセッションにはこのタイトルが付けられません。

  プランを受け入れると、生成されたタイトルがプランに基づいたタイトルに置き換わります。`claude --resume` または `/resume` にいずれかのタイトルを渡すことができ、Claude Code は設定した名前と同じ方法で解決します。

## セッションピッカーを使用する

セッション内で `/resume` を実行するか、引数なしで `claude --resume` を実行して、インタラクティブセッションピッカーを開きます。これらのキーボードショートカットを使用して、ナビゲート、検索、リストを拡張します。

| ショートカット | アクション |
| :- | :- |
| `↑` / `↓` または `k` / `j` | セッション間をナビゲートします |
| `Enter` | ハイライトされたセッションを再開します |
| `Space` | セッションコンテンツをプレビューします。ターミナルが貼り付けとしてキャプチャしない場合は `Ctrl+V` も機能します |
| `Ctrl+R` | ハイライトされたセッションの名前を変更します |
| `/` または `Space`、`j`、`k` 以外の任意の印字可能文字 | 検索モードに入り、セッションをフィルタリングします。GitHub、GitHub Enterprise、GitLab、または Bitbucket のプルまたはマージリクエスト URL を貼り付けて、それを作成したセッションを見つけます |
| `Ctrl+A` | このマシン上のすべてのプロジェクトからセッションを表示します。もう一度押すと現在のリポジトリに戻ります |
| `Ctrl+W` | 現在のリポジトリのすべての worktree からセッションを表示します。もう一度押すと現在の worktree に戻ります。マルチ worktree リポジトリでのみ表示されます |
| `Ctrl+B` | 現在の git ブランチからのセッションにフィルタリングします。もう一度押すとすべてのブランチを表示します |
| `Ctrl+E` | キーボードヒントに `ctrl+e` が表示されている場合、ハイライトされたセッションを[アーカイブまたはアーカイブ解除](#archive-a-session)します |
| `Ctrl+S` | キーボードヒントに `ctrl+s` が表示されている場合、[アーカイブされたセッション](#archive-a-session)の表示と非表示を切り替えます |
| `Esc` | セッションピッカーまたは検索モードを終了します |

各セッションの行には、設定したセッション名、AI が生成したセッションタイトル、会話の概要、またはプロンプトのいずれかのうち、存在する最初のものがラベルとして表示されます。

`/branch` または `--fork-session` で作成されたセッションは独自のセッション ID を取得し、別の行として表示されます。

### セッションをアーカイブする

ピッカーのキーボードヒントに `ctrl+e` が表示されている場合は、セッションをアーカイブして[セッションピッカー](#use-the-session-picker)から非表示にできます。

* **セッションをアーカイブする**: セッションをハイライトして `Ctrl+E` を押します。
* **セッションを元に戻す**: `Ctrl+S` を押してアーカイブされたセッションを表示し、セッションをハイライトして `Ctrl+E` を押します。

[フィーチャーフラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)が有効な場合、ピッカーからアーカイブしたセッションは、元に戻すかそのセッションにメッセージを送信するまで、`claude --continue` でスキップされます。アーカイブされたセッションのトランスクリプトは、引き続き[保持期間のクリーンアップルール](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)に従って Claude Code によって削除されます。

## セッションを分岐させる

分岐は、これまでの会話のコピーを作成し、それに切り替え、元のセッションはそのままにしておきます。別のアプローチを試す際に、進めていたパスを失わないようにするために使用します。

セッション内から、オプションの名前を付けて `/branch` を実行します。

```text theme={null}
/branch try-streaming-approach
```

名前を省略した場合、Claude Code は会話の最初のプロンプトに基づいて新しいブランチに名前を付けます。

コマンドラインから、`--continue` または `--resume` を `--fork-session` と組み合わせます。

```bash theme={null}
claude --continue --fork-session
```

`/branch` 確認は 2 つのセッション ID を出力します。現在いる新しいブランチと元のセッションです。元のセッションは変更されず、セッションピッカーで利用可能なままです。`/resume <original-name>` で元のセッションに戻るか、その ID を `/resume` に渡します。

`/branch` はトランスクリプトをコピーし、実行中の Claude Code プロセスをそれに書き込むように切り替えます。この区別により、ブランチが継承するものが決まります。

| 状態 | `/branch` 後 |
| :- | :- |
| 会話履歴 | `/branch` を実行した時点までブランチにコピーされます |
| 「Allow for this session」による権限付与 | 引き継がれます。ブランチは同じプロセスで実行されるため、既存の付与はそのまま適用されます。`--fork-session` で別のプロセスにフォークした場合、新しいプロセスはそれらなしで開始され、そこで再度承認します |
| 実行中の[バックグラウンドサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)と[バックグラウンド Bash コマンド](https://code.claude.com/docs/ja/interactive-mode.md#background-bash-commands) | 実行を続けます。それらの出力は、元のセッションではなく、切り替えた新しいブランチに表示されます |
| [Remote Control](https://code.claude.com/docs/ja/remote-control.md) 接続 | 接続されたままです。セッションに接続されている電話またはブラウザはブランチに従い、そこで新しいメッセージを受け取り続けます |

2 つのターミナル、または 2 つの `claude -p` 実行で同じセッションを同時に再開すると、両方が 1 つのトランスクリプトに書き込みます。後でそのセッションを再開すると、一方のメッセージが欠落している可能性があります。両方の会話を保持するには、各 `claude` コマンドに `--fork-session` を追加します。単一セッション内のチェックポイントベースの巻き戻しについては、[チェックポイント](https://code.claude.com/docs/ja/checkpointing.md)を参照してください。

## セッション内でコンテキストを管理する

これらのコマンドは、セッションを離れることなくコンテキストウィンドウ内の内容を制御します。

* **`/clear`**：空のコンテキストで新たに開始します。Claude Code は以前のセッションを保存します。`/resume` で再開するか、同じ Claude Code プロセス内では、[rewind メニューの前のセッションエントリ](https://code.claude.com/docs/ja/checkpointing.md#rewind-past-a-cleared-conversation)から再開できます。引数がない場合、新しいセッションは `--name` または `/rename` で設定した名前を保持しますが、AI が生成したセッションタイトルは保持しません。代わりに、離れるセッションに名前を付けるには、`/clear release-prep` のように名前を渡します。その後、新しいセッションは名前なしで開始します
* **`/compact [instructions]`**：履歴を概要に置き換え、オプションで指定した内容に焦点を当てます
* **`/context`**：現在コンテキストを消費しているものを表示します

コンテキスト圧縮が CLAUDE.md、スキル、およびルールとどのように相互作用するかについては、[コンテキストウィンドウガイド](https://code.claude.com/docs/ja/context-window.md#what-survives-compaction)を参照してください。クリアと圧縮のどちらを使用するかについての戦略については、[ベストプラクティス](https://code.claude.com/docs/ja/best-practices.md#keep-cost-and-context-down)を参照してください。

## セッションデータをエクスポートして見つける

`/export` を実行して、現在の会話をクリップボードにコピーするか、プレーンテキストファイルとして保存するメニューを開きます。ファイル名を渡して、メニューをスキップしてそのファイルに直接書き込みます。v2.1.327 以降では、そのファイルがすでに存在していてはなりません。

### スクリプトから会話にアクセスする

`/export` は人が読むためのレンダリングされたトランスクリプトを生成します。以下のインターフェースはスクリプトが解析するための構造化データを生成します。実行からの JSON 結果、セッションのトランスクリプトファイルへのパス、またはイベントのライブストリームです。スクリプトをトリガーするものによって選択してください。

* **Claude を 1 回実行して結果をキャプチャする**: [`--output-format json` または `stream-json`](https://code.claude.com/docs/ja/headless#get-structured-output) で `claude -p` を呼び出して、非インタラクティブ実行の結果、セッション ID、使用状況、およびコストを構造化 JSON としてキャプチャします。
* **既存のセッションに質問する**: [`claude -p --resume`](https://code.claude.com/docs/ja/headless#continue-conversations) にセッション ID を渡して、フォローアップ プロンプト（要約リクエストなど）を送信し、構造化された応答をキャプチャします。
* **セッションイベントに反応する**: [フック](https://code.claude.com/docs/ja/hooks.md#common-input-fields)と[ステータスラインコマンド](https://code.claude.com/docs/ja/statusline.md#available-data)が入力として受け取る `transcript_path` フィールドを読みます。`SessionEnd` hook はセッションが終了したときにトランスクリプトをアーカイブできます。
* **TypeScript または Python アプリに Claude を埋め込む**: [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) を使用して、各メッセージをプログラムで受け取ります。

以下の例は 2 番目のインターフェースを使用しています。既存のセッションにフォローアップ プロンプトを送信し、`jq` で答えを読みます。

```bash theme={null}
claude -p --resume <session-id> --output-format json "summarize what we changed" | jq -r '.result'
```

### トランスクリプトが保存される場所

デフォルトでは、Claude Code はトランスクリプトを `~/.claude/projects/<project>/<session-id>.jsonl` に JSONL として保存します。ここで `<project>` は作業ディレクトリパスで、英数字以外の文字が `-` に置き換えられています。作業ディレクトリの変換後の名前が 200 文字を超える場合、Claude Code は名前を 200 文字に切り詰め、フルパスのハッシュを追加するため、ディレクトリ名はファイルシステムの制限内に留まります。

各行は JSON オブジェクトで、メッセージ、ツール使用またはその結果、Claude Code がモデルに送信したリクエストの記録、またはメタデータエントリのいずれかです。エントリ形式は Claude Code の内部形式であり、バージョン間で変更されるため、これらのファイルを直接解析するスクリプトはどのリリースでも動作しなくなる可能性があります。セッションデータを利用するには、代わりに `/export` または [スクリプトインターフェース](#access-conversations-from-scripts) を使用してください。

場所、保持期間、および書き込み動作は設定可能です。

| 目的 | 設定 | 場所 |
| - | - | - |
| `~/.claude` からストレージを移動する | [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) | 環境変数 |
| [`<project>` ディレクトリに自分で名前を付ける](#name-the-project-directory-yourself) | [`CLAUDE_CODE_PROJECT_DIR_NAME`](https://code.claude.com/docs/ja/env-vars) | 環境変数 |
| 30 日間の保持期間を変更する | [`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) | `settings.json` |
| [Claude Desktop の Code タブのトランスクリプト](https://code.claude.com/docs/ja/claude-directory.md#code-tab-transcript-retention)の保持期限を設定する | [`desktopSessionCleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#desktopsessioncleanupperioddays) | ユーザー設定、管理設定、または `--settings` |
| `-p` または Agent SDK セッションのトランスクリプトファイルが大きくなるサイズを制限する | [`CLAUDE_CODE_TRANSCRIPT_LOCAL_GC`](https://code.claude.com/docs/ja/env-vars) | 環境変数 |
| インタラクティブ、`-p`、および Agent SDK セッションでトランスクリプト書き込みを抑制する | [`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](https://code.claude.com/docs/ja/env-vars) | 環境変数 |
| 1 回の非対話型実行でトランスクリプトの書き込みを抑制する | [`--no-session-persistence`](https://code.claude.com/docs/ja/cli-reference) | `claude -p` を使用した CLI フラグ |

### セッションデータを削除する

トランスクリプトは[保持スイープルール](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)に基づいて期限切れになります。プロジェクトのトランスクリプトと関連する状態をより早く削除するには、[`claude purge`](https://code.claude.com/docs/ja/claude-directory#clear-local-data) を実行してください。[`claude rm <id>`](https://code.claude.com/docs/ja/agent-view#what-deleting-a-session-removes) で[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)を削除した場合、そのトランスクリプトはディスク上に残り、`claude --resume` を通じて利用可能なままです。

### プロジェクトディレクトリに自分で名前を付ける

デフォルトでは、Claude Code は `<project>` 名をワーキングディレクトリパス全体から導出します。自分で名前を選択するには、`CLAUDE_CONFIG_DIR` と一緒に `CLAUDE_CODE_PROJECT_DIR_NAME` を設定してください。Claude Code はそのセッションのトランスクリプトと [自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory) を指定した名前の下に保存します。これは Claude Code を埋め込み、各セッションに独自の設定ディレクトリを与えるホストに適しています。Claude Code v2.1.234 以降が必要です。

たとえば、このローンチはテナント A のデータを `/srv/tenant-a` の下に保持し、そのプロジェクトディレクトリに `work` という名前を付けます。

```bash theme={null}
CLAUDE_CONFIG_DIR=/srv/tenant-a CLAUDE_CODE_PROJECT_DIR_NAME=work claude
```

Claude Code はセッションのトランスクリプトを `/srv/tenant-a/projects/work/` に、その自動メモリを `/srv/tenant-a/projects/work/memory/` に書き込みます。ワーキングディレクトリがどこであるかは関係ありません。

これを設定する場合、3 つのルールが適用されます。

* **`CLAUDE_CONFIG_DIR` も設定してください**: 名前はワーキングディレクトリによって変わらないため、デフォルトの `~/.claude` の下では、すべてのプロジェクトのトランスクリプトと自動メモリが 1 つのディレクトリにマージされます。Claude Code は `CLAUDE_CONFIG_DIR` が設定されていない場合、`CLAUDE_CODE_PROJECT_DIR_NAME` を無視します。
* **1 ～ 64 文字の英字、数字、ハイフン、またはアンダースコアを使用してください**: `con` などの Windows デバイス名を使用しないでください。Claude Code は他の値を無視し、導出された名前を使用します。
* **`claude` を開始するシェル環境で設定してください**: Claude Code はスタートアップ時にその環境から一度だけ読み込むため、設定ファイルの `env` ブロックはそれを設定できません。

その `CLAUDE_CONFIG_DIR` で Claude Code を開始するたびに、同じ `CLAUDE_CODE_PROJECT_DIR_NAME` の値を設定してください。省略すると、Claude Code は導出された名前のディレクトリを再び読み書きします。指定した名前の下に保存されたインタラクティブセッションを一覧表示するには、[セッションピッカー](#use-the-session-picker)で `Ctrl+A` を押します。どちらの名前の下に保存されたセッションを再開するにも、[`claude --resume <session-id>`](#resume-a-session) を実行します。

## 関連項目

これらのページは関連するセッションと並列処理のメカニクスについて説明しています。

* [Worktrees](https://code.claude.com/docs/ja/worktrees.md)：別のブランチで分離された並列セッションを実行します
* [チェックポイント機能](https://code.claude.com/docs/ja/checkpointing.md)：コードと会話を以前のポイントに巻き戻します
* [コンテキストウィンドウ](https://code.claude.com/docs/ja/context-window.md)：コンテキストを満たすもの、圧縮後に残るもの
* [非対話モード](https://code.claude.com/docs/ja/headless.md)：`claude -p` の下でのセッション動作
