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

# ツールリファレンス

> Claude Code が使用できるツールのリファレンス。権限要件とツール別の動作を含みます。

Claude Code は、コードベースを理解および変更するのに役立つ組み込みツールのセットにアクセスできます。ツール名は、[権限ルール](https://code.claude.com/docs/ja/permissions.md#tool-specific-permission-rules)、[サブエージェントツールリスト](https://code.claude.com/docs/ja/sub-agents.md)、および[フック matcher](https://code.claude.com/docs/ja/hooks.md)で使用する正確な文字列です。

Claude が使用できるツールと、いつ最初に確認するかを制御するには、設定の[権限ルール](https://code.claude.com/docs/ja/permissions.md#tool-specific-permission-rules)、[フック](https://code.claude.com/docs/ja/hooks.md)、または[サブエージェントのツールリスト](https://code.claude.com/docs/ja/sub-agents.md#supported-frontmatter-fields)を設定します。ツール名を受け入れる各場所については、[権限ルールとフックでツールを設定する](#configure-tools-with-permission-rules-and-hooks)を参照してください。

カスタムツールを追加するには、[MCP サーバー](https://code.claude.com/docs/ja/mcp.md)を接続します。再利用可能なプロンプトベースのワークフローで Claude を拡張するには、[スキル](https://code.claude.com/docs/ja/skills.md)を作成します。これは新しいツールエントリを追加するのではなく、既存の `Skill` ツールを通じて実行されます。

> [!NOTE]
>
> [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、分類器がほとんどの権限プロンプトを決定します。`権限が必要` 列は、ツールが [Manual モード](https://code.claude.com/docs/ja/permission-modes.md)で作業ディレクトリ内のパスに対してプロンプトを表示するかどうかを示します。`Read`、`Grep`、`Glob` を含むファイルアクセスツールは「いいえ」とマークされていますが、Claude Code 自体が必要とするファイルを除き、[作業ディレクトリと追加ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)外のパスに対してはプロンプトを表示します。
>
> `Bash` は「はい」とマークされていますが、プロンプトなしで組み込みの[読み取り専用コマンド](https://code.claude.com/docs/ja/permissions.md#read-only-commands)セットを実行します。

| ツール | 説明 | 権限が必要 |
| :- | :- | :- |
| `Agent` | タスクを処理するために独自のコンテキストウィンドウを持つ[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)を生成します。[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)が有効な場合、`name` を含む呼び出しは[チームメイト](https://code.claude.com/docs/ja/agent-teams.md#how-claude-starts-agent-teams)を起動できます。[Agent ツールの動作](#agent-tool-behavior)を参照してください | いいえ |
| `Artifact` | HTML または Markdown ファイルを claude.ai に[アーティファクト](https://code.claude.com/docs/ja/artifacts.md)として公開します。これはプライベートでインタラクティブなページです。公開リンクで共有することも、Team および Enterprise プランの組織内で共有することもできます。Team および Enterprise プランでの公開共有には Owner による[有効化](https://code.claude.com/docs/ja/artifacts.md#control-public-sharing)が必要です。Pro、Max、Ultra、Team、または Enterprise プランと `/login` 認証が必要です。[利用可能性](https://code.claude.com/docs/ja/artifacts.md#availability)を参照してください | はい |
| `AskUserQuestion` | 要件を収集したり曖昧さを明確にしたりするために、複数選択肢の質問をします。デフォルトでは、質問に答えるまで質問は開いたままになります。[AskUserQuestion ツールの動作](#askuserquestion-tool-behavior)を参照してください | いいえ |
| `Bash` | 環境でシェルコマンドを実行します。[Bash ツールの動作](#bash-tool-behavior)を参照してください | はい |
| `CronCreate` | 現在のセッション内で定期的または 1 回限りのプロンプトをスケジュールします。[セッションスコープのスケジュールタスク](https://code.claude.com/docs/ja/scheduled-tasks.md)を参照してください | いいえ |
| `CronDelete` | セッションスコープのスケジュールタスクを ID でキャンセルします | いいえ |
| `CronList` | セッションスコープのすべてのスケジュールタスクをリストします | いいえ |
| `Edit` | 特定のファイルに対して対象を絞った編集を行います。[Edit ツールの動作](#edit-tool-behavior)を参照してください | はい |
| `EndConversation` | セッションを終了します。持続的な不正使用入力の稀なケース、またはユーザーが Claude にセッションの終了を求めたうえで確認した場合に使用します。[EndConversation ツールの動作](#endconversation-tool-behavior)を参照してください | いいえ |
| `EnterPlanMode` | plan モードに切り替えて、コーディング前にアプローチを設計します | いいえ |
| `EnterWorktree` | 分離された[git worktree](https://code.claude.com/docs/ja/worktrees.md)を作成してそれに切り替えるか、既存の worktree に切り替えます。[EnterWorktree ツールの動作](#enterworktree-tool-behavior)を参照してください | 一部の worktree |
| `ExitPlanMode` | 承認のためのプランを提示し、plan モードを終了します | はい |
| `ExitWorktree` | worktree セッションを終了し、元のディレクトリに戻ります。このツールは、[`isolation: worktree`](https://code.claude.com/docs/ja/sub-agents#supported-frontmatter-fields) を使用する場合など、すでに独自の作業ディレクトリで実行されているサブエージェントには提供されません。[`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockwritesoutsideworkingdirectories) が有効になると、このツールは削除されるか、拒否されます | v2.1.327 以降では「はい」。Claude Code が worktree を確認できない場合、またはプッシュされていないコミットや `git status` が一覧表示するファイルなど、失われるおそれのある作業を検出した場合に、worktree を削除するとき |
| `Glob` | パターンマッチングに基づいてファイルを検索します。macOS、Linux、WSL ではデフォルトで存在しません。[Glob ツールの動作](#glob-tool-behavior)を参照してください | いいえ |
| `Grep` | ファイルコンテンツ内のパターンを検索します。macOS、Linux、WSL ではデフォルトで存在しません。[Grep ツールの動作](#grep-tool-behavior)を参照してください | いいえ |
| `ListAgents` | Claude が `SendMessage` でメッセージを送信できるエージェントをリストします。セッション内のサブエージェント、[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)チームメイト、その他のローカル Claude Code セッション、およびこのセッションが [Remote Control](https://code.claude.com/docs/ja/remote-control.md) に接続されている間、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)と他のマシン上の Remote Control セッション。`/list-agents` コマンドをサポートします。[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)を参照してください。Claude Code v2.1.224 以降が必要で、[クロスセッションメッセージングが有効](https://code.claude.com/docs/ja/cross-session-messaging.md#availability)なセッションにのみ表示されます。チームメイト行とこのセッション独自の名前を示す最初の行には v2.1.239 以降が必要です | いいえ |
| `ListMcpResourcesTool` | 接続された[MCP サーバー](https://code.claude.com/docs/ja/mcp.md)によって公開されたリソースをリストします。[MCP Apps UI リソース](https://code.claude.com/docs/ja/mcp.md#reference-mcp-resources)は除外されます。これらはホストアプリケーションがレンダリングするためのページです | いいえ |
| `ListPlugins` | [claude.ai アカウントで有効になっているプラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)をリストします。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)または[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)が必要です。[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)では利用できません | いいえ |
| `ListSkills` | [claude.ai アカウントで有効になっているスキル](https://code.claude.com/docs/ja/skills.md#how-synced-skills-behave)をリストします。`ListPlugins` と同じセッションで利用できます | いいえ |
| `LSP` | 言語サーバー経由のコードインテリジェンス。定義にジャンプ、参照を検索、型エラーと警告をレポートします。[LSP ツールの動作](#lsp-tool-behavior)を参照してください | いいえ |
| `Monitor` | コマンドをバックグラウンドで実行し、各出力行を Claude にフィードバックして、ログエントリ、ファイル変更、またはポーリングされたステータスに対応できるようにします。WebSocket を開いて、各受信メッセージをイベントとして扱うこともできます。[Monitor ツール](#monitor-tool)を参照してください | はい |
| `NotebookEdit` | Jupyter ノートブックセルを変更します。[NotebookEdit ツールの動作](#notebookedit-tool-behavior)を参照してください | はい |
| `PowerShell` | PowerShell コマンドをネイティブに実行します。[PowerShell ツール](#powershell-tool)の利用可能性を参照してください | はい |
| `propose_skills` | 提案されたスキルのカードを表示し、ユーザーがレビューして claude.ai アカウントに保存できるようにします。クラウドの [Cowork](https://claude.com/docs/cowork/overview) セッションなど、一部のクラウドセッションで利用できます | いいえ |
| `PushNotification` | ローカルセッションからデスクトップ通知を送信し、[Remote Control](https://code.claude.com/docs/ja/remote-control.md) の使用時または[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)では電話へのプッシュ通知を送信します。プッシュ配信は Anthropic ホスト型インフラストラクチャを通じて実行されます。これは Amazon Bedrock、Claude Platform on AWS、Google Cloud の Agent Platform、または Microsoft Foundry からはアクセスできません | いいえ |
| `Read` | ファイルの内容を読み取ります。[Read ツールの動作](#read-tool-behavior)を参照してください | いいえ |
| `ReadMcpResourceTool` | URI で特定の MCP リソースを読み取ります | いいえ |
| `RemoteTrigger` | claude.ai で[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)（旧ルーティン）を作成、更新、実行、リストします。`/schedule` コマンドをサポートします。タスクの作成、変更、実行には、Claude Code v2.1.317 以降では権限が必要です。[`RemoteTrigger` 入力リファレンス](https://code.claude.com/docs/ja/agent-sdk/typescript#remotetrigger)は、そのアクションと、ツールを削除する組織ポリシーを文書化しています。Pro、Max、Ultra、Team、または Enterprise プランが必要です。Amazon Bedrock、Claude Platform on AWS、Google Cloud の Agent Platform、または Microsoft Foundry では利用できません | 一部のアクション |
| `REPL` | [Code Mode](https://code.claude.com/docs/ja/code-mode.md) で Claude が書いた JavaScript を実行します。Code Mode がオンの場合にのみ利用できます。そのコード内のツール呼び出しを Claude Code がどのようにチェックするかについては、[権限チェック](https://code.claude.com/docs/ja/code-mode.md#permission-checks)を参照してください | いいえ |
| `ReportFindings` | コードレビューの検出結果を構造化リストとしてレポートします。検出結果ごとにファイル、概要、失敗シナリオを含め、Claude Code がそれらをレンダリングできるようにします。Claude はアクティブなコードレビュー指示がこれを呼び出すように指示する場合に呼び出します。Claude は検出結果に、`correctness` や `test-coverage` などのオプションの `category` スラッグを付けることもできます | いいえ |
| `ScheduleWakeup` | [自分のペースで進む `/loop`](https://code.claude.com/docs/ja/scheduled-tasks#let-claude-choose-the-interval) の次の反復をスケジュールし直します。Claude は各反復の終了時にこれを呼び出して、次の反復をいつ実行するかを 1 分後から 1 時間後の間で選択します。ユーザーが直接呼び出すことはありません。代わりにループを終了するには、Claude はこれを `stop: true` で呼び出します。これは保留中のウェイクアップをキャンセルします。保留中のウェイクアップは[Stop フックの入力](https://code.claude.com/docs/ja/hooks.md#stop-input)の `session_crons` に表示されます | いいえ |
| `SearchPlugins` | claude.ai のプラグインカタログを検索します。`ListPlugins` と同じセッションで利用できます | いいえ |
| `SearchSkills` | claude.ai のスキルを検索します。`ListPlugins` と同じセッションで利用できます | いいえ |
| `SendFeedback` | Claude Code に関するフィードバックレポートを作成します。製品の問題またはセッション内での Claude 自身の動作をカバーします。ユーザーがレビューできるよう、お使いのマシン上のキューに入れます。Claude Code は、ドラフトを送信することを選択するまで何も送信しません。[SendFeedback ツールの動作](#sendfeedback-tool-behavior)を参照してください。Claude Code v2.1.238 以降が必要です | いいえ |
| `SendMessage` | 別のエージェントにメッセージを送信します。[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)チームメイト、[エージェント ID または名前で再開するサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#resume-subagents)、またはこのマシン上またはその外にある他の Claude Code セッションのいずれか。他のセッションへのメッセージングには Claude Code v2.1.224 以降が必要です。[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)は、Claude が到達できるセッション、[メッセージが到着したときの外観](https://code.claude.com/docs/ja/cross-session-messaging.md#what-a-message-looks-like)、および[別のセッションがアイドル状態になったときに Claude が通知を受け取る方法](https://code.claude.com/docs/ja/cross-session-messaging.md#get-a-notice-when-another-session-goes-idle)をカバーしています。Claude はオプションの `summary` 入力を含めることができます。通常は 5～10 語で、Claude Code は 1 行のプレビューとして表示します。Claude が[プレーンテキストメッセージ](https://code.claude.com/docs/ja/cross-session-messaging.md#limitations)で省略した場合、Claude Code はメッセージの最初の行を概要として使用します。Claude Code は 200 文字を超える概要を省略記号で切り詰めます | いいえ |
| `SendUserFile` | セッションからファイルをオプションのキャプション付きでユーザーに送信します。生成されたレポート、図、スクリーンショット、または構築されたアーティファクトがトランスクリプトで言及されるだけでなく、デバイスに届くようにします。オプションの `display` 入力は表示方法を制御します。`render` はファイルをクライアントにインラインで開き、`attach` はダウンロードカードのみを表示し、設定されていない場合、クライアントはファイルタイプで決定します。[Remote Control](https://code.claude.com/docs/ja/remote-control.md) クライアントが接続されている場合、または[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)で利用可能です。配信は Anthropic ホスト型インフラストラクチャを通じて実行されるため、このツールは Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry では利用できません | いいえ |
| `ShareOnboardingGuide` | `ONBOARDING.md` をアップロードし、チームメイトが Claude Code で開くことができる共有リンクを返します。ガイドが作成された後、`/team-onboarding` から呼び出されます。Team および Enterprise プランの claude.ai サブスクライバーが利用できます | いいえ |
| `Skill` | メイン会話内で[スキル](https://code.claude.com/docs/ja/skills.md#control-who-invokes-a-skill)を実行します。`allowed-tools`、`disallowed-tools`、または `hooks` を設定するスキル、および[MCP サーバーからのスキル](https://code.claude.com/docs/ja/mcp.md#approvals-for-mcp-skills)ではプロンプトを表示する場合があります | 一部のスキル |
| `SubagentHandback` | サブエージェントの最終レポートを、そのサブエージェントの結果を受け取る会話に配信します。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)でのみ提供され、Agent ツールがローカルで実行するサブエージェント（[フォーク](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)以外）に提供され、ターミナル CLI、IDE 拡張機能、クラウドセッション、および Agent SDK で利用可能です。分類器はレポートが配信される前にレビューします。Claude Code v2.1.271 以降が必要です | いいえ |
| `SuggestPluginInstall` | 追加できる[推奨プラグインのカード](https://code.claude.com/docs/ja/claude-code-on-the-web.md#plugin-suggestions-in-the-conversation)を表示します。`ListPlugins` と同じセッションで利用できます | いいえ |
| `SuggestSkills` | 追加できる claude.ai スキルのカードを表示します。`ListPlugins` と同じセッションで利用できます | いいえ |
| `TaskCreate` | タスクリストに新しいタスクを作成します。[タスクツール利用可能性](#task-tool-availability)の下にリストされているモデルでのみデフォルトで提供され、他のモデルではオプトインした場合に提供されます | いいえ |
| `TaskGet` | 特定のタスクの完全な詳細を取得します。[タスクツール利用可能性](#task-tool-availability)の下にリストされているモデルでのみデフォルトで提供され、他のモデルではオプトインした場合に提供されます | いいえ |
| `TaskList` | すべてのタスクを現在のステータスでリストします。[タスクツール利用可能性](#task-tool-availability)の下にリストされているモデルでのみデフォルトで提供され、他のモデルではオプトインした場合に提供されます | いいえ |
| `TaskOutput` | v2.1.277 で削除されました。以前はバックグラウンドタスクから出力を取得していました。現在、Claude はバックグラウンドタスクの[出力ファイル](https://code.claude.com/docs/ja/interactive-mode.md#how-backgrounding-works)を `Read` で読み取ります | いいえ |
| `TaskStop` | 実行中のバックグラウンドタスクを ID で停止します。[エージェントチームのチームメイト](https://code.claude.com/docs/ja/agent-teams.md)や名前付きバックグラウンドエージェントも、エージェント ID または名前で受け付けます。ID に一致するタスクがない場合、エラーは実行中のバックグラウンドエージェントを ID と説明でリストします。別のエージェントが生成したエージェントも含まれます | いいえ |
| `TaskUpdate` | タスクステータス、依存関係、詳細を更新するか、タスクを削除します。[タスクツール利用可能性](#task-tool-availability)の下にリストされているモデルでのみデフォルトで提供され、他のモデルではオプトインした場合に提供されます | いいえ |
| `TodoWrite` | セッションタスクチェックリストを管理します。`TaskCreate`、`TaskGet`、`TaskList`、`TaskUpdate` を優先して、デフォルトで無効になっています。[タスク追跡ツールを持つセッション](#task-tool-availability)で再度有効にするには、`CLAUDE_CODE_ENABLE_TASKS=0` を設定します | いいえ |
| `ToolSearch` | [ツール検索](https://code.claude.com/docs/ja/mcp.md#scale-with-mcp-tool-search)が有効な場合、遅延ツールを検索してロードします | いいえ |
| `WaitForMcpServers` | バックグラウンドでまだ接続中の 1 つ以上の[MCP サーバー](https://code.claude.com/docs/ja/mcp.md)を待機して、セッションを再開しなくてもリクエストがそのツールを使用できるようにします。必要なサーバーがまだ接続されていない場合、Claude はこれを呼び出します。[ツール検索](https://code.claude.com/docs/ja/mcp.md#scale-with-mcp-tool-search)が無効な場合にのみ表示されます。有効な場合は `ToolSearch` が待機を処理します | いいえ |
| `WebFetch` | 指定された URL からコンテンツを取得します。[WebFetch ツールの動作](#webfetch-tool-behavior)を参照してください | はい |
| `WebSearch` | ウェブ検索を実行します。[WebSearch ツールの動作](#websearch-tool-behavior)を参照してください | はい |
| `Workflow` | [動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)を実行します。バックグラウンドで多くのサブエージェントをオーケストレーションし、1 つの統合結果を返すスクリプト | はい |
| `Write` | ファイルを作成または上書きします。[Write ツールの動作](#write-tool-behavior)を参照してください | はい |

## 権限ルールとフックでツールを設定する

ほとんどの場合、Claude がこれらのツールをいつ使用するかを決定するため、Claude と対話するときに自分でツール名を指定する必要はありません。権限やその他の設定を定義するときにツール名を直接参照します。

* 設定の [`permissions.allow`](https://code.claude.com/docs/ja/settings-reference#permissions-allow) と [`permissions.deny`](https://code.claude.com/docs/ja/settings-reference#permissions-deny)、および `/permissions` インターフェース内
* [CLI フラグ](https://code.claude.com/docs/ja/cli-reference.md)の `--allowedTools` と `--disallowedTools`
* Agent SDK の [`allowedTools` と `disallowedTools`](https://code.claude.com/docs/ja/agent-sdk/permissions#allow-and-deny-rules) オプション内
* [スキルの `allowed-tools`](https://code.claude.com/docs/ja/skills#frontmatter-reference) frontmatter 内

これらはすべて同じルール形式 `ToolName(specifier)` を受け入れます。指定子はツールによって異なり、複数のツールが形式を共有しています。

| ルール形式 | 適用対象 | 詳細 |
| :- | :- | :- |
| `Bash(npm run *)` | Bash、Monitor | [コマンドパターンマッチング](https://code.claude.com/docs/ja/permissions.md#bash) |
| `PowerShell(Get-ChildItem *)` | PowerShell | [コマンドパターンマッチング](https://code.claude.com/docs/ja/permissions.md#powershell) |
| `Read(~/secrets/**)` | Read、Grep、Glob、LSP | [パスパターンマッチング](https://code.claude.com/docs/ja/permissions.md#read-and-edit) |
| `Edit(/src/**)` | Edit、Write、NotebookEdit | [パスパターンマッチング](https://code.claude.com/docs/ja/permissions.md#read-and-edit) |
| `Skill(deploy *)` | Skill | [スキル名マッチング](https://code.claude.com/docs/ja/skills.md#restrict-claude%E2%80%99s-skill-access) |
| `Agent(Explore)` | Agent | [サブエージェントタイプマッチング](https://code.claude.com/docs/ja/permissions.md#agent-subagents) |
| `WebFetch(domain:example.com)` | WebFetch | [ドメインマッチング](https://code.claude.com/docs/ja/permissions.md#webfetch) |
| `WebSearch` | WebSearch | 指定子なし。ツール全体を許可または拒否 |

`ExitPlanMode` や `ShareOnboardingGuide` など、その他のツールの[すべての使用に一致させる](https://code.claude.com/docs/ja/permissions.md#match-all-uses-of-a-tool)には、括弧を付けずにツール名を記述します。より限定的な拒否ルールと確認ルールについては、[入力パラメータによるマッチング](https://code.claude.com/docs/ja/permissions.md#match-by-input-parameter)を参照してください。フックの `if` 条件については、[パターンを受け入れるツール](https://code.claude.com/docs/ja/hooks-guide.md#filter-by-tool-name-and-arguments-with-the-if-field)を参照してください。

`Edit(...)` 許可ルールは同じパスへの読み取りアクセスも付与するため、一致する `Read(...)` ルールは必要ありません。`Read(...)` 拒否ルールは同じパス上の Edit および Write ツールもブロックします。これには新しいファイルの作成も含まれます。両方のツールが Claude が読み戻す必要があるコンテンツを変更するためです。Write ツールについては、`Read` 拒否チェックに Claude Code v2.1.228 以降が必要です。

フックの `matcher` フィールドは、括弧で囲まれたルール形式ではなく、裸のツール名を使用します。マッチングルールについては [matcher パターン](https://code.claude.com/docs/ja/hooks.md#matcher-patterns)を参照してください。各ツールがフック内の `tool_input` に渡すフィールド名については、[PreToolUse 入力リファレンス](https://code.claude.com/docs/ja/hooks.md#pretooluse-input)を参照してください。

## Agent ツールの動作

Agent ツールは、別のコンテキストウィンドウでサブエージェントを起動します。サブエージェントはそのタスクを自律的に処理し、親の会話に結果を返します。親はサブエージェントの中間的なツール呼び出しや出力を見ることはなく、最終的な結果のみを見ます。同じツールで、チームメイトやフォークを起動することもできます。

* **チームメイト**: [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md) が有効な場合、`name` を持つ呼び出しは代わりに [チームメイト](https://code.claude.com/docs/ja/agent-teams.md#how-claude-starts-agent-teams) を起動できます。チームメイトは結果を返すのではなく、チームメッセージを通じて報告します
* **フォーク**: [フォークモード](https://code.claude.com/docs/ja/sub-agents.md#turn-fork-mode-on-or-off) がオンの場所では、このツールは [フォークされたサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation) を起動できます。フォークされたサブエージェントは、新規に開始する代わりに親の会話全体を継承します

サブエージェントが実行するターン数を制限するには、[サブエージェント定義](https://code.claude.com/docs/ja/sub-agents.md#supported-frontmatter-fields) で `maxTurns` を設定します。

非フォーク subagent が使用できるツールは、[サブエージェント定義](https://code.claude.com/docs/ja/sub-agents.md)の `tools` フィールドと `disallowedTools` フィールドに依存します。

* **どちらのフィールドも設定されていない場合**: subagent は [subagent で利用可能なすべてのツール](https://code.claude.com/docs/ja/sub-agents.md#available-tools) を継承します。
* **`tools` のみ**: サブエージェントはリストされたツールを取得します。[`memory`](https://code.claude.com/docs/ja/sub-agents#enable-persistent-memory) が有効な場合は、Read、Write、Edit も取得します。
* **`disallowedTools` のみ**: サブエージェントはリストされたツールを使用できません。
* **両方設定されている場合**: `disallowedTools` が優先されます。両方にリストされているツールは削除されます。

すべての場合において、解決されたセットは [subagent で利用可能なツール](https://code.claude.com/docs/ja/sub-agents.md#available-tools) に制限されます。subagent で利用可能でないツールは、`tools` にリストされている場合でも付与されることはありません。`SubagentHandback` ツールテーブルエントリの条件が成立する場合、Claude Code は `tools` から除外されているか `disallowedTools` にリストされている場合でも、subagent にそのツールを付与します。

`tools` 内のどのエントリも使用可能なツールと一致しない場合は、[Agent would be spawned with zero tools](https://code.claude.com/docs/ja/errors.md#agent-would-be-spawned-with-zero-tools) を参照してください。

subagent を起動すること自体は権限の確認を促しません。Claude Code は実行時に subagent 自身のツール呼び出しを権限ルールに対してチェックします。

subagent の権限プロンプトが表示される場所は、foreground で実行されるか background で実行されるかによって異なります。Claude Code は [foreground で実行されるケース](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background) を除き、デフォルトで background で subagent を実行します。

* **Foreground subagents** は、メイン会話で見られるのと同じ権限プロンプトを表示し、各ツール呼び出しが発生した時点で表示されます。
* **バックグラウンドのサブエージェント**は、メインセッションで権限プロンプトを表示します。プロンプトはどのサブエージェントがリクエストしているかを名前で示し、Esc キーを押すとそのツール呼び出しのみを拒否し、サブエージェントを停止しません。

[subagent が到達できる範囲を制限](https://code.claude.com/docs/ja/sub-agents.md#control-subagent-capabilities) するには、まず `tools` フィールドを絞り込みます。例えば、Bash をリストから除外するか、設定で拒否ルールを設定します。

## AskUserQuestion ツールの動作

Claude は `AskUserQuestion` を使用して、決定や確認が必要な場合に複数選択肢の質問をします。オプションを選択して回答するか、`Other` 行を通じて独自のテキストを入力してください。

### 質問の自動継続タイムアウト

質問は、回答するまで開いたままになります。回答しないままにした質問が最終的に閉じて、Claude がユーザーを待たずに続行できるようにしたい場合は、[`askUserQuestionTimeout`](https://code.claude.com/docs/ja/settings-reference#askuserquestiontimeout) 設定を `60s`、`5m`、または `10m` に設定します。これはユーザーの `settings.json` または `/config` の **Question auto-continue timeout** 行から設定できます。

質問がその期間入力なしで放置された後、ダイアログは自動的に閉じます。既に選択したオプションを送信し、ユーザーがキーボードから離れている可能性があることを Claude に伝えるため、Claude は独自の判断で進行し、後で再度質問できます。最後の 20 秒間はカウントダウンが表示されます。任意のキーを押してタイマーを再開します。ターミナルがウィンドウにフォーカスがあると報告している間は、タイマーはカウントダウンしません。

> [!NOTE]
>
> Claude が[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)で行った質問、[スクリーンリーダーモード](https://code.claude.com/docs/ja/accessibility.md)で行った質問、またはセッションが [Remote Control](https://code.claude.com/docs/ja/remote-control.md) に接続されている間に行った質問は、回答するまで待機します。タイムアウトは `AskUserQuestion` の複数選択肢の質問にのみ適用されます。

## Bash ツールの動作

Bash ツールは各コマンドを別々のプロセスで実行します。

### コマンド間で保持されるもの

* メインセッションでは、Claude の `cd` が後続の Bash コマンドに引き継がれるのは、終了コード 0 で終了したフォアグラウンドコマンドからのみです。また、そのコマンドはプロジェクトディレクトリ内、または `--add-dir`、`/add-dir`、もしくは設定の `additionalDirectories` で追加したものなどの[追加の作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)内で終了する必要があります。
  * デフォルトでは、そのコマンドがこれらのディレクトリの外で終了した場合、Claude Code はプロジェクトディレクトリにリセットし、ツール結果に `Shell cwd was reset to <dir>` を追加します。
  * この引き継ぎを無効にするには、`CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR=1` を設定します。
  * サブエージェントセッションは作業ディレクトリの変更を引き継ぎません。
* 環境変数は保持されません。1 つのコマンドで `export` しても、次のコマンドでは利用できません。
* Claude Code は非対話シェルを起動し、Zsh の場合は `~/.zshrc`、Bash の場合は `~/.bashrc` をソースして、キャプチャしたエイリアス、関数、シェルオプションを Bash コマンドに適用します。

Claude Code を起動する前に virtualenv または conda 環境をアクティベートしてください。環境変数を Bash コマンド間で保持するには、Claude Code を起動する前に [`CLAUDE_ENV_FILE`](https://code.claude.com/docs/ja/env-vars) をシェルスクリプトに設定するか、[SessionStart フック](https://code.claude.com/docs/ja/hooks.md#persist-environment-variables)を使用して動的に設定してください。

### タイムアウトと出力制限

各コマンドはタイムアウト下で実行され、Claude がそれを管理します。コマンドにデフォルトより長い時間が必要な場合、その呼び出しで `timeout` パラメータを渡します。

2 つの[環境変数](https://code.claude.com/docs/ja/env-vars.md)が、フォアグラウンドで実行されるコマンドに対して Claude が取得するものを制御します。

* `BASH_DEFAULT_TIMEOUT_MS` — Claude がタイムアウトを渡さない場合のデフォルト。デフォルトでは 2 分です。
* `BASH_MAX_TIMEOUT_MS` — デフォルト値とあわせて、Claude が要求するものを上限で制限します。有効な上限は 2 つの値の大きい方です。デフォルトでは 10 分です。

[バックグラウンドコマンドの時間制限](#time-limit-for-background-commands)があるセッションでは、Claude がバックグラウンドで開始するコマンドの `timeout` は、代わりにコマンドがそこで実行できる期間を設定し、その制限独自のデフォルトと最大値が適用されます。[PowerShell ツール](#powershell-tool)は同じタイムアウトルールに従い、同じ 2 つの変数を読み取ります。

#### 出力制限

Claude Code はコマンドの出力をコマンド実行中に作業ファイルにストリーミングします。出力が 5 GB を超えるコマンドは強制終了されます。コマンドが完了すると、Claude Code はそのファイルから出力を、以下で説明する読み戻しウィンドウを上限として読み戻します。出力のどの程度が Claude にインラインで到達するかは、Claude Code が結果を失敗として扱うかどうかによって異なります。

| 結果 | Claude が取得するもの |
| :- | :- |
| 有効 | デフォルトでは約 30,000 文字までインライン。それ以上の場合、セッションディレクトリに保存され 64 MiB を超える部分が切り詰められたファイルのパスと、最大 2,000 文字のプレビュー。プレビューには出力の先頭が表示されます。一部の[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)では先頭と末尾が表示されます。残りが必要なときは、Claude がファイルを読み取るか検索します。 |
| 失敗 | 約 10,000 文字までインライン。それ以上の場合、読み戻しウィンドウから切り出された同じサイズの先頭と末尾の抜粋。ファイルパスはありません。 |

終了コード 1 で終了するコマンドは、Claude Code がそのコマンドに対して終了コード 1 を良好な結果として認識する場合にのみ、Bash ツールの有効な結果としてカウントされます。`grep`、`rg`、`egrep`、`fgrep`、`find`、`diff`、`test`、`[`、および `git diff` と `git grep` です。終了コード 1 で終了する他のすべてのコマンドは失敗としてカウントされます。終了コード 1 が良好な情報結果である場合でも同様です。`pgrep` と `jq -e` の一致なし、`cmp` の異なるファイルなど。

[`BASH_MAX_OUTPUT_LENGTH`](https://code.claude.com/docs/ja/env-vars) は、Claude Code が作業ファイルからコマンド結果に読み戻す出力の文字数を設定します。デフォルトは 30,000 文字で、ハード上限は 150,000 文字です。コマンドが定期的にそのウィンドウをオーバーフローする場合、例えば詳細なビルドまたは完全なテストスイートログの場合は、これを上げてください。これを上げると読み戻しウィンドウが拡大され、これは失敗したコマンドの抜粋が切り出されるウィンドウでもあります。インラインの上限は上げません。インラインの上限を超える有効な結果は、この変数に関係なくファイルパスとプレビューとして到達します。

有効な結果の Claude が受け取るインラインの量を変更するには、代わりに [`bashOutputMaxChars`](https://code.claude.com/docs/ja/settings-reference#bashoutputmaxchars) 設定を設定してください。最大 128,000 文字まで設定できます。これはインラインの上限と読み戻しウィンドウのサイズを一緒に設定し、Claude Code は `BASH_MAX_OUTPUT_LENGTH` を無視します。Claude Code v2.1.261 以降が必要です。

### バックグラウンドコマンド

開発サーバーやウォッチビルドなどの長時間実行プロセスの場合、Claude は `run_in_background: true` を設定してコマンドをバックグラウンドタスクとして開始し、実行中に作業を続けることができます。`/tasks` でバックグラウンドタスクをリストアップして停止します。そこから停止するか、デスクトップアプリなどの接続されたクライアントから停止すると、Claude は待機する代わりに先に進みます。サブエージェントがコマンドを開始した場合、先に進むのはそのサブエージェントです。

#### バックグラウンドコマンドが停止するとき

[フォアグラウンドサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)が開始したコマンドは、そのサブエージェントの実行が終了すると停止します。完了したか、失敗したか、中断されたかに関係なく。メインの会話またはバックグラウンドサブエージェントが開始したコマンドは、最終応答の後も実行し続けます。終了するまで、停止されるまで、またはその[時間制限](#time-limit-for-background-commands)に達するまで。

`-p` フラグを使用して Claude Code を非対話モードで実行すると、メインの会話が開始したコマンドを[結果の後も待機できます](https://code.claude.com/docs/ja/headless.md#background-tasks-at-exit)。その `-p` の実行が終了すると、Claude Code はバックグラウンドサブエージェントが開始したコマンドを停止します。

#### バックグラウンドコマンドの時間制限

`-p` フラグを使用した実行、Agent SDK アプリケーション、CI ジョブ、クラウドセッションなど、無人で実行されるセッションでは、バックグラウンドの Bash および PowerShell コマンドに時間制限があります。ターミナル、デスクトップアプリ、または VS Code 拡張機能から作業するローカルセッションでは、バックグラウンドコマンドに時間制限はありません。

時間制限には Claude Code v2.1.285 以降が必要です。v2.1.288 より前は、すべてのセッションで適用されていました。

時間制限は、コマンドがバックグラウンドに入った時点からカウントされます。

* Claude がバックグラウンドで開始するコマンドは 30 分、または Claude が `run_in_background` で渡す `timeout` を取得します。最大 2 時間まで。
* フォアグラウンドで開始し、タイムアウト時にバックグラウンドに移動するコマンドは、移動から 30 分を取得します。Claude が[フォアグラウンドの上限](#timeout-and-output-limits)を超える `timeout` を要求していた場合、未使用分の方が長ければ、コマンドはその未使用分を取得します。最大 2 時間まで。

プロンプトを `--input-format stream-json` ではなくテキストとして渡す `-p` フラグ付きの実行では、両方のデフォルトが 30 分ではなく 10 分になります。

バックグラウンドコマンドが時間制限に達すると、Claude Code はそれを停止し、Claude に理由を伝えます。Claude は、作業がまだ必要な場合、より長い `timeout` でコマンドを再度開始できます。停止通知は `Background command "<description>" was stopped after reaching its background time limit` と読みます。

#### バックグラウンドコマンドの時間制限を上げる

2 つの[環境変数](https://code.claude.com/docs/ja/env-vars.md)がこれらの制限を上げます。Bash および PowerShell コマンド同様。両方ともミリ秒を取得し、どちらも制限を短縮することはできません。低い値はデフォルトと 2 時間の最大値を保ちます。

* `BASH_DEFAULT_TIMEOUT_MS` を `1800000` より上に設定して、30 分のデフォルトをその値に置き換えます。Claude が `timeout` なしで開始するコマンドと移動されたコマンドの両方に対して。プロンプトをテキストとして渡す `-p` 実行では、`600000` を超える値がその 10 分のデフォルトを置き換えます。
* `BASH_MAX_TIMEOUT_MS` を `7200000` より上に設定して、2 時間の最大値をその値に上げます。`BASH_DEFAULT_TIMEOUT_MS` を `7200000` より上に設定すると、最大値が同じ方法で上がります。

#### フォアグラウンドコマンドがバックグラウンドに移動する

フォアグラウンドコマンドが完了せずにタイムアウトに達すると、Claude Code はそれを停止する代わりにバックグラウンドに移動します。ただし、コマンドが `sleep` で始まる場合は除きます。

[`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定するか、[bare モード](https://code.claude.com/docs/ja/headless.md#start-faster-with-bare-mode)で実行すると、自動バックグラウンド化が無効になるため、タイムアウトに達したコマンドは代わりに停止します。

バックグラウンドに移動されたコマンドの結果は、何が起こったかを示します。

* タイムアウトが移動をトリガーする場合、結果は明示的に報告します。`Command did not complete within its 120s timeout and was moved to the background`。秒は適用されたタイムアウトに一致し、その後にタスク ID と出力が書き込まれているファイルのパスが続きます。
* 対話セッションでは、[バックグラウンドサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)のコマンドは、タイムアウトより前に 3 分経過した時点で移動することがあります。その場合、結果には `Command was moved to the background (ID: <id>) after running for 180s` が含まれます。
* バックグラウンドに移動されるコマンド内の `cd`、`pushd`、`popd`、または `chdir` は決して引き継がれません。結果は `Session cwd remains <dir>; directory changes made by the backgrounded command do not apply to subsequent commands.` と述べているため、Claude は発生しなかったディレクトリ変更に対して行動しません。

### Linux と WSL のメモリ制限

Linux と WSL では、[`CLAUDE_CODE_TOOL_MEMORY_LIMIT`](https://code.claude.com/docs/ja/env-vars#variables) を `4G` などのサイズに設定して、Bash、PowerShell、および [Monitor](#monitor-tool) ツールコマンドが使用できるメモリを上限に設定し、1 つの暴走ビルドがセッションの残りが必要とするメモリを奪わないようにします。Claude Code v2.1.233 以降が必要です。v2.1.246 より前では、Monitor ツールコマンドは上限の外で実行されていました。

* サイズをバイト数として、または `K`、`M`、`G`、または `T` サフィックス付きで記述します。`0`、`off`、`false`、`no`、または `none` を設定して上限をオフにします。Claude Code は `4e9` などのサイズとして読み取ることができない他の値を無視します。
* Claude Code は、各コマンドごとではなく、1 つの上限に対してセッションのすべての Bash、PowerShell、および Monitor コマンドをカウントします。
* Claude Code はメモリ cgroup で上限を適用します。cgroup をセットアップできない場合、コマンドは上限なしで実行され、`claude --debug` からのデバッグログは理由を示します。
* Claude Code が開始した最初のプロセスが上限をオンにした後、またはオフ値または cgroup セットアップの失敗のためにオフにした後、Claude Code は再起動するまでその結果を保持します。変更または削除された値、または修正されたセットアップを適用するには、`claude` を再度起動します。
* コマンドが上限の下に留まることができない場合、カーネルはコマンドを強制終了し、その結果に上限を名前で示すものはありません。

Claude Code は、開始する他の種類のプロセスも同じ制限に対してカウントできます。[`CLAUDE_CODE_TOOL_MEMORY_CGROUP_EXCLUDE`](https://code.claude.com/docs/ja/env-vars#variables) を上限から除外する種類のカンマ区切りリストに設定します。Claude Code はリストにない種類に上限を適用します。`none` に設定してすべての種類に上限を設定するか、`all-new` に設定して Bash、PowerShell、および Monitor ツールコマンドのみに上限を設定します。Claude Code v2.1.246 以降が必要です。名前を付けることができる種類は次のとおりです。

* `mcp`: ローカル [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)
* `lsp`: [言語サーバー](#lsp-tool-behavior)
* `hooks`: [フック](https://code.claude.com/docs/ja/hooks.md)コマンド
* `plugin`: [プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)が実行するコマンド
* `helper`: Claude Code 独自のヘルパーコマンド（`git` など）
* `agent`: [エージェントチームメイト](https://code.claude.com/docs/ja/agent-teams.md)などの子 Claude Code プロセス

リストするものに関係なく、これらのルールが適用されます。

* **不明な名前**: Claude Code は認識しない名前を無視します。
* **変数が設定されていない**: Claude Code は、Anthropic がサーバーから配信する設定から他のキャップされた種類のセットを取得し、そのセットは時間とともに変わる可能性があるため、変更されないセットが必要な場合は変数を設定します。
* **権限ゲーティングフック**: すべての種類がキャップされている場合でも、Claude Code はアクションをブロックまたはその結果を変更できるフック、およびそのようなフックが呼び出す MCP サーバーを上限から除外するため、カーネルが権限ゲーティングフックを強制終了してもブロックしていたアクションを許可することはできません。

## Edit ツールの動作

Edit ツールは正確な文字列置換を実行します。`old_string` と `new_string` を受け取り、最初のものを 2 番目のものに置き換えます。

編集を適用するには、これらのチェックに合格する必要があります。そのいずれよりも前に、[`Read` 拒否ルール](https://code.claude.com/docs/ja/permissions#tool-specific-permission-rules)に一致するパスは拒否されます。新しいファイルをそこに作成することも含まれます。

* **Read-before-edit**: Claude は編集前に現在の会話でファイルを読み取り、[`PARTIAL view` 通知](#large-files)で短縮された読み取りはカウントされません。Claude Opus 4.6、Claude Haiku 4.5、およびそれ以前のモデルは常に読み取りが必要です。新しいモデルは、読み取りが権限プロンプトを必要としない場合、および Read ツールが利用可能な場合、読み取られていないファイルを編集できます。
* **Match**: `old_string` は記述されたとおり正確にファイル内に存在する必要があります。空白またはインデントの 1 文字の違いだけでも一致しません。
* **Uniqueness**: `old_string` は正確に 1 回だけ出現する必要があります。複数回出現する場合、Claude は 1 つの出現を特定するのに十分な周囲のコンテキストを含む長い文字列を提供するか、`replace_all: true` を設定してすべてを置換します。

Claude が最後に読み取った後、ディスク上で変更されたファイルは、`old_string` が現在のコンテンツと正確かつ明確に一致し、Claude Code がプロンプトなしでファイルを読み取ることができる場合でも編集できます。ファイルの現在のコンテンツに対してマッチングすることでこれを安全に保ち、結果はファイルが他の変更を含むことを示すため、Claude は周囲のコンテンツに依存する編集の前に再度読み取ります。古い `old_string` や `replace_all` なしで複数回一致するものなど、その他の場合は、Claude は編集前にファイルを再度読み取ります。

Claude は、`cat` や `grep` などの Bash コマンドでファイルを表示した後も、別途 Read を行わずにそのファイルを編集できます。対象となるコマンドは `cat`、`nl`、`bat`、`batcat`、`head`、`tail`、`sed -n 'X,Yp'`、`grep`、`egrep`、`fgrep`、`rg` で、いずれもパイプやリダイレクトなしで 1 つのファイルに対して実行したものに限ります。検索が何にも一致しない場合など、コマンドがファイルのテキストを何も出力しなかった場合は、引き続き Read-before-edit チェックが適用されます。

Claude がこの方法でファイルを表示すると、Claude Code はそのファイルに適用される[サブディレクトリの `CLAUDE.md`](https://code.claude.com/docs/ja/memory#how-claude-md-files-load)と[パススコープのルール](https://code.claude.com/docs/ja/memory.md#path-specific-rules)も読み込みます。`Read` と `Edit` の拒否ルールがどの Bash コマンドをカバーするかについては、[Read と Edit の権限ルール](https://code.claude.com/docs/ja/permissions.md#read-and-edit)を参照してください。

### Perforce で読み取り専用ファイルを保護する

Edit、Write、NotebookEdit が Perforce ワークスペース内の読み取り専用ファイルを上書きしないようにするには、[`CLAUDE_CODE_PERFORCE_MODE`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定します。これにより、これらのツールは読み取り専用ファイルの変更を拒否し、先に `p4 edit` を実行するよう Claude に指示します。

### UTF-8 以外のファイル

Edit、Write、[NotebookEdit](#notebookedit-tool-behavior) ツールは、有効な UTF-8 ではなく、かつリトルエンディアンの UTF-16 バイトオーダーマークもないファイルの変更を拒否します。拒否されるファイルには、Windows-1252 や Shift-JIS などのレガシーエンコーディングで保存された非 ASCII テキスト、バイナリファイル、無効なバイトシーケンスを含む UTF-8 ファイルが含まれます。

[エラーメッセージ](https://code.claude.com/docs/ja/errors.md#file-is-not-valid-utf-8)は、ファイルのエンコーディングを維持するシェルコマンドを使って変更を行うか、先に UTF-8 への変換についてユーザーに確認するよう Claude に指示します。Claude は、拒否されたファイルを削除して Write で作成し直すことで、引き続きそのファイルを置き換えることができます。新しいファイルは UTF-8 になるため、元のエンコーディングは失われます。

## EndConversation ツールの動作

EndConversation ツールは現在のセッションを終了します。Claude がこれを使用するのは 2 つの状況のみです。

* Claude が明確な警告を出し、会話の方向を変えられなかった後も、ユーザーが攻撃的なメッセージを送り続ける場合
* ユーザーが Claude にセッションの終了を明示的に求め、続行するかどうかを Claude が尋ねた際に確認した場合

一般的なフラストレーション、下品な言葉遣い、またはタスクが上手くいかないことは該当しません。有害なコンテンツのリクエストも該当しません。Claude はセッションを終了する代わりにそれらを拒否します。Claude Code は claude.ai と同じアプローチに従い、[チャットの限定的なサブセットを終了](https://www.anthropic.com/research/end-subset-conversations)することができます。

Claude がインタラクティブセッションを終了した後、セッションはロックされます。新しいプロンプトとほとんどのコマンドは `Claude ended this conversation. Start a new session (or /clear) to continue.` を返し、`/clear`、`/resume`、`/help`、`/exit`、および `/feedback` のみが実行されます。Claude Code はセッションのトランスクリプトに終了を記録するため、終了したセッションを再開するとロックが復元されます。セッションの履歴は削除されません。

[非インタラクティブモード](https://code.claude.com/docs/ja/headless.md)で `-p` フラグを使用して終了したセッションを再開するとエラーが発生し、コード 1 で終了するため、スクリプトは終了した実行を成功として読み取りません。

このツールは権限を求めるプロンプトを表示することはなく、[PreToolUse フック](https://code.claude.com/docs/ja/hooks.md#pretooluse)はこのツールに対して実行されません。他のツールが残っている間は、これをブロックすることもできません。`EndConversation` を指定する [deny ルールと ask ルール](https://code.claude.com/docs/ja/permissions.md#tool-specific-permission-rules)は効果がなく、`--disallowedTools` も `--tools` リストもこれを削除できません。この除外は意図的です。このツールは会話を終了する以外に何もしません。ファイルやデータを読み取ったり変更したりすることはなく、この種のセーフガードは、それが適用されるセッションがそれをオフにできない場合にのみ機能します。deny ルールが他のすべてのツールを削除し、`"*"` のように `EndConversation` にも一致する場合、Claude Code は allow ルールが `EndConversation` を明示的に指定しない限り、唯一のツールとして残すのではなく、それも削除します。`EndConversation` に一致せずに他のすべてのツールを削除する deny リストは、それを所定の位置に残します。

[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)はこのツールを取得しません。メインの会話のツールリストを共有するバックグラウンドタスクはそれを見ますが、そこでそれを呼び出しても何も終了しません。

このツールは以下のすべてが当てはまる場合にのみ表示されます。

* **モデル**: セッションのモデルが Claude Opus 4.8、Claude Sonnet 5、Claude Fable 5、またはこれらのファミリーの後続バージョンです。
* **サーフェス**: インタラクティブターミナルセッション。IDE の統合ターミナルの `claude` セッションを含みます。これは [JetBrains プラグイン](https://code.claude.com/docs/ja/jetbrains.md)がそれを実行する方法です。他のサーフェスはこのツールを含みません。例えば：
  * 非インタラクティブな `-p` 実行
  * [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) TypeScript および Python パッケージを通じたセッション
  * [VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)パネル。独自の CLI をバンドルしています
  * [GitHub Actions](https://code.claude.com/docs/ja/github-actions.md)
  * [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)
* **スタートアップモード**: [`--bare`](https://code.claude.com/docs/ja/headless#start-faster-with-bare-mode) セッションではありません。ベアモードはシェルとファイルツールのみをロードするため、このツールはそこに登録されません。
* **プロバイダー**: [Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、または [Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) では利用できません。また、[クラウドゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)を通じてサインインしたセッションでも利用できません。

## EnterWorktree ツールの動作

EnterWorktree ツールは、分離された [git worktree](https://code.claude.com/docs/ja/worktrees.md) を作成し、その中に切り替えます。`path` を指定すると、新しい worktree を作成する代わりに既存の worktree に切り替えます。

* **`path` で指定できる worktree**: 初回の切り替えでは、対象は現在のリポジトリの worktree にできます。他のリポジトリを含むリポジトリでは、その中にネストされたリポジトリの worktree も指定できます。
* **承認を求められる場合**: `.claude/worktrees/` の外にある `path` は、セッションの作業ディレクトリと書き込みアクセスをその場所に移すため、切り替える前に承認を求めます。新しい worktree の作成と `.claude/worktrees/` 配下のパスでは承認を求められません。v2.1.206 より前は、Claude は `.claude/worktrees/` の外にあるパスに承認を求めずに切り替えていました。
* **worktree 内から**: worktree セッション内からは `path` 形式のみが使用でき、対象はセッションのリポジトリの `.claude/worktrees/` 配下にある必要があります。[`isolation: worktree`](https://code.claude.com/docs/ja/sub-agents#supported-frontmatter-fields) など、作業ディレクトリが固定されたサブエージェントにも同じことが当てはまります。
* **ツールがない場合**: [`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockwritesoutsideworkingdirectories) が有効になると、Claude Code は `EnterWorktree` と `ExitWorktree` を削除するか、それらの呼び出しを拒否します。worktree での作業を続けるには、[Claude に `EnterWorktree` ツールがない](https://code.claude.com/docs/ja/worktrees#claude-has-no-enterworktree-tool)を参照してください。

## Glob ツールの動作

Glob ツールはファイル名パターンでファイルを検索します。Windows では、デフォルトツールセットの一部です。macOS、Linux、および WSL では、Claude Code は Glob と [Grep](#grep-tool-behavior) をデフォルトツールセットから除外し、Claude は Bash ツールを通じて `find` と `grep` で検索します。Claude のシェルでは、これら 2 つのコマンドは `bfs` と `ugrep` の組み込みバージョンを実行し、検索は `Bash` 呼び出しとしてフックと権限ルールに到達します。

macOS、Linux、および WSL では、以下の場合に Glob と Grep ツールが戻ります。

* セッションを開始するときに [`--tools` または `--allowedTools`](https://code.claude.com/docs/ja/cli-reference#cli-flags) で `Glob` または `Grep` を指定するか、同等の [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) オプションで指定します。`--tools` を使用すると、リストしたものが取得され、`--allowedTools` でいずれかのツールを指定すると両方が復元されます。設定ファイルの許可ルールはこの効果を持ちません。
* 権限の[拒否ルール](https://code.claude.com/docs/ja/permissions.md#match-all-uses-of-a-tool)、`--disallowedTools` フラグ、または [`--restricted`](https://code.claude.com/docs/ja/cli-reference#cli-flags) がセッションから `Bash` を削除します。
* [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#available-tools)が `tools` フィールドに `Glob` または `Grep` をリストし、`Bash` を除外します。リストされたツールはそのサブエージェントのみ、または [`--agent`](https://code.claude.com/docs/ja/sub-agents#invoke-subagents-explicitly) または `agent` 設定を通じてメインセッションエージェントとして実行される場合はセッション全体に戻ります。
* [Code Mode](https://code.claude.com/docs/ja/code-mode.md) を使用します。Code Mode では、Claude が書くコードはデフォルトで両方のツールを呼び出せます。`Bash` ルールやフックで検索をチェックしている場合は、[両方のツールに対するチェックを追加してください](https://code.claude.com/docs/ja/code-mode.md#check-file-searches-from-code)。

### Glob パターンと結果

Glob は再帰的なディレクトリマッチングのための `**` を含む標準的な glob 構文をサポートしています。

* `**/*.js` は任意の深さにあるすべての `.js` ファイルにマッチします
* `src/**/*.ts` は `src/` 以下のすべての `.ts` ファイルにマッチします
* `*.{json,yaml}` は現在のディレクトリ内の `.json` および `.yaml` ファイルにマッチします

結果は変更時刻でソートされ、上限があります。上限に達した場合、Claude には結果内の切り詰めフラグが示され、パターンを絞り込むことができます。

Glob はデフォルトでは `.gitignore` を尊重しないため、gitignore されたファイルと追跡されたファイルの両方を検索します。これは gitignore されたファイルをスキップする [Grep](#grep-tool-behavior) とは異なります。Glob が `.gitignore` を尊重するようにするには、Claude Code を起動する前に `CLAUDE_CODE_GLOB_NO_IGNORE=false` を設定してください。

### Glob の権限と入力のチェック

Claude Code は Glob 呼び出しの権限を決定してから、検索ディレクトリが存在するかどうかを確認します。[作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)外の存在しない `path` に対しても読み取り権限チェックを実行するため、パスの権限プロンプトはそのパスが存在することを意味しません。

null バイトを含む `pattern` または `path` 値はエラーを返し、Claude にそれを削除するよう求めます。

## Grep ツールの動作

Grep ツールはファイルの内容からパターンを検索します。macOS、Linux、WSL では、Grep は Glob と同じ条件下ではデフォルトで存在しません。両方のツールが利用可能な場合については、[Glob ツールの動作](#glob-tool-behavior) を参照してください。

Grep は [ripgrep](https://github.com/BurntSushi/ripgrep) に基づいており、POSIX grep ではなく ripgrep の正規表現構文を使用します。正規表現のメタ文字を含むパターンはエスケープが必要です。例えば、Go コードで `interface{}` を検索する場合、パターン `interface\{\}` が必要です。

ripgrep が拒否するパターン、glob、またはファイルタイプは、ripgrep の診断を含むエラーを返すため、Claude は入力を修正して再度検索できます。v2.1.208 より前では、Claude Code は拒否された入力を、検索対象のテキストが対象ファイルに存在する場合でも、エラーではなく `No files found` として報告していました。

3 つの出力モードが何を返すかを制御します。

* `files_with_matches`: ファイルパスのみで、行の内容はありません。これがデフォルトです。
* `content`: ファイルと行番号を含む一致する行。ツールの `offset` パラメータが一致を持つパターンの最後の一致を超えて指す場合、Grep は `No entries at this offset` を返すため、Claude はパターンが一致しないと結論付けるのではなく、offset を拡大またはリセットします。
* `count`: ファイルごとの一致数、その後すべての一致するファイル全体の合計。合計はツールの `head_limit` または `offset` パラメータがリストされたファイルごとのエントリを切り詰める場合でも、すべての一致をカバーします。

Claude は `glob` パラメータ（例：`**/*.tsx`）でファイルごとに結果をスコープできます。または `type` パラメータ（例：`py` または `rust`）で言語ごとにスコープできます。デフォルトでは、パターンは単一行内で一致します。Claude は `multiline: true` を設定して、行の境界を越えて一致させることができます。

Grep は `.gitignore` を尊重するため、gitignore されたファイルはスキップされます。gitignore されたファイルを検索するには、Claude はそのパスを直接渡します。

Claude Code は Grep 呼び出しの権限を、検索 `path` が存在するかどうかを確認する前に決定します。[作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories) 外の存在しない `path` に対して読み取り権限チェックを実行するため、パスの権限プロンプトはそのパスが存在することを意味しません。

## LSP ツールの動作

LSP ツールは、実行中の言語サーバーから Claude にコード インテリジェンスを提供します。ファイルを編集するたびに、型エラーと警告を自動的に報告するため、Claude は別のビルド ステップなしで問題を修正できます。Claude はコードをナビゲートするために直接呼び出すこともできます。

* シンボルの定義にジャンプ
* シンボルへのすべての参照を検索
* 位置での型情報を取得
* ファイル内のシンボルをリスト表示
* ワークスペース全体でシンボルを名前で検索
* インターフェースの実装を検索
* コール階層をトレース

Claude Code は、言語の[コード インテリジェンス プラグイン](https://code.claude.com/docs/ja/plugins/code-intelligence.md)をインストールするまで、ツールを非アクティブに保ちます。[クラウド セッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)では、Claude Code はプラグイン言語サーバーを起動しないため、LSP ツールはそこで非アクティブなままです。Claude Code は言語サーバーの設定をプラグインから取得します。サーバー バイナリはユーザーが自分でインストールします。

Claude Code は、言語サーバーを起動できないファイルの各 LSP 呼び出しに対してエラー結果を返します。

## Monitor ツール

Monitor ツールは Claude がバックグラウンドで何かを監視し、会話を一時停止することなく変更時に反応することができます。Claude に以下のことを依頼できます。

* ログファイルをテールして、エラーが表示されたら警告する
* PR または CI ジョブをポーリングして、ステータスが変更されたときに報告する
* ディレクトリのファイル変更を監視する
* 指定した長時間実行スクリプトからの出力を追跡する
* WebSocket フィードに接続して、到着した各メッセージを報告する

ほとんどの監視では、Claude は小さなスクリプトを作成し、バックグラウンドで実行し、到着した各出力行を受け取ります。既にイベントをプッシュしているサーバーの場合、Claude はスクリプトを実行する代わりに [WebSocket](#websocket-source) を開くことができます。

Claude が開始するすべての監視には期限があります。デフォルトでは 5 分、最大 30 分、および `-p` で単一のプロンプトが与えられた [非対話型](https://code.claude.com/docs/ja/headless.md) 実行では最大 10 分です。

期限に達すると監視が終了します。Claude は 1 つの通知を受け取るため、必要に応じて監視を再度開始できます。

Monitor をキャンセルするよう Claude に依頼するか、セッションを終了することで Monitor を停止できます。Monitor を開始した [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md) を、例えば `/tasks` から停止すると、それらの Monitor も一緒に停止します。

Monitor がコマンドを実行するとき、[Bash と同じ権限ルール](https://code.claude.com/docs/ja/permissions.md#tool-specific-permission-rules) を使用するため、Bash に設定した `allow` および `deny` パターンがここにも適用されます。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) がアクティブな場合、Claude Code は `Monitor` 自体を名前に含む許可ルールを、[削除する他の広範な許可ルール](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions) とともに脇に置くため、分類器は Monitor コマンドを Bash コマンドと同じ方法で確認します。

次の場合、Monitor には最小バージョンまたは Git Bash が必要です。

* **最小バージョン**: Amazon Bedrock、Claude Platform on AWS、Google Cloud の Agent Platform、または Microsoft Foundry 上で使用する場合、あるいは `DISABLE_TELEMETRY` または `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` が設定されている場合、Monitor には Claude Code v2.1.310 以降が必要です。この要件は [フィーチャーフラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching) がオフの場合に適用されます
* **Windows**: [Git Bash](https://code.claude.com/docs/ja/setup.md#set-up-on-windows) がインストールされている場合にのみこのツールを利用できます

プラグインは Claude に開始を依頼する代わりに、プラグインがアクティブな場合に自動的に開始される Monitor を宣言できます。[プラグイン Monitor](https://code.claude.com/docs/ja/plugins/components.md#monitors) を参照してください。

### WebSocket ソース

サーバーが既に WebSocket 経由でイベントをプッシュしている場合、Claude はポーリング スクリプトを作成する代わりに直接接続できます。各種のソケット アクティビティはイベントになるか、監視を終了します。

* **テキスト メッセージ**: メッセージが複数行にまたがる場合でも、各メッセージが 1 つのイベントになります。
* **バイナリ メッセージ**: 渡されません。Claude は `[binary frame, 512 bytes]` などのプレースホルダー行を受け取ります。
* **1 MiB より大きいメッセージ**: 監視が終了するため、フィルタリングされたフィードが存在する場合はそれにサブスクライブしてください。
* **ソケット クローズ**: 監視が終了し、Claude はクローズ コードを受け取ります。

WebSocket 監視は `command` の代わりに `ws` 入力を取り、単一の Monitor 呼び出しは 2 つを組み合わせることはできません。`ws` 入力には 2 つのフィールドがあります。

| フィールド | 必須 | 説明 |
| :- | :- | :- |
| `url` | はい | 接続するエンドポイント。埋め込まれた認証情報またはホワイトスペースなしで、ASCII 文字のみを使用する `ws://` または `wss://` URL である必要があります |
| `protocols` | いいえ | ハンドシェイク中に提供する WebSocket サブプロトコル名。各エントリは有効なサブプロトコル トークンである必要があり、リストに重複を含めることはできません |

`timeout_ms` 期限は WebSocket 監視にも適用されます。監視は期限で終了し、`TaskStop` は早期にキャンセルします。

`Monitor` の許可ルールがない場合、Claude が WebSocket を開く前に確認のプロンプトが表示されます。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) では、[確認ルール](#bash-rules-that-deny-or-prompt-for-websocket-watches) が適用される場合を除き、代わりに分類器が決定します。プロンプトは同じホストの将来のプロンプトをスキップするオプションを提供しません。

#### WebSocket 監視で拒否されるアドレスとホスト

Claude Code は、プライベート、リンク ローカル、またはクラウド メタデータ アドレスを指す URL を、マシンがそれらのアドレスに解決するホスト名も含めて拒否します。[プロキシ](https://code.claude.com/docs/ja/network-config.md#proxy-configuration) を経由する場合、Claude Code はプロキシが見つけたアドレスを確認しないため、プロキシがブロックしない限り、監視はプライベート、リンク ローカル、またはクラウド メタデータ アドレスに到達できます。また、Claude Code は `sandbox.network.deniedDomains` 内のホストも拒否し、管理設定で [`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) が設定されている場合、管理された許可リスト外のホストも拒否します。

プロキシを経由する監視が `could not resolve <host>` で失敗する場合は、[`CLAUDE_CODE_PROXY_RESOLVES_HOSTS`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定して Claude Code v2.1.319 以降を再起動し、プロキシがホスト名を検索するようにしてください。

#### WebSocket 監視を拒否または確認する Bash ルール

Claude Code が WebSocket を開く `Monitor` 呼び出しを拒否する場合は、`Bash` または `Bash(*)` と記述された [拒否ルールまたは確認ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions) がないか確認してください。`Monitor` の許可ルールがあるにもかかわらず、その呼び出しで確認のプロンプトが表示される場合も同様です。すべての Bash コマンドを対象とするルールは、これらの WebSocket 監視にも適用されます。

* **拒否ルール**: セッション開始時にルールが存在する場合、Claude は Monitor ツールを持たないため、監視を開始できません。セッション中にルールを追加した場合、Claude の次の `Monitor` 呼び出しは拒否されます。拒否メッセージは `Permission to use Monitor has been denied: it runs code as Bash does, and a rule denies Bash.` です。
* **確認ルール**: 監視の承認を求められます。許可ルール、`PreToolUse` フック、`bypassPermissions` モード、または auto モードの分類器に代わりに承認させることはできません。[`PermissionRequest` フック](https://code.claude.com/docs/ja/hooks#permissionrequest) から承認することはできます。`dontAsk` モードなど、誰も応答できない場合、Claude Code は監視を拒否します。

これらの監視を実行できるようにするには、`Bash(rm *)` のように、ルールを意図したコマンドに絞り込んでください。

確認ルール、およびセッション中に追加した拒否ルールは、Claude Code v2.1.319 以降でこれらの監視に適用されます。

## NotebookEdit ツールの動作

NotebookEdit は、Jupyter ノートブックを 1 回に 1 セル、`cell_id` でセルをターゲットにして変更します。

3 つの編集モードは、ターゲット セルに何が起こるかを制御します：

* `replace`：セルのソースを上書きします。これがデフォルトです。
* `insert`：ターゲットの後に新しいセルを追加します。`cell_id` がない場合、新しいセルはノートブックの開始に移動します。`cell_type` を `code` または `markdown` に設定する必要があります。
* `delete`：ターゲット セルを削除します。

NotebookEdit は、Windows-1252 のノートブックなど、一部の [UTF-8 以外のファイル](#non-utf-8-files)の変更を拒否します。

権限ルールは `Edit(...)` パス形式を使用します。`Edit(notebooks/**)` のようなルールは、そのディレクトリ内のファイルに対する NotebookEdit 呼び出しをカバーします。

### セルを置換すると、ファイル内の保存済み出力がクリアされる

NotebookEdit がコード セルを置換すると、その実行カウントと保存済みの出力がクリアされます。出力を元に戻すには、そのセルと、そのセルが定義する関数や変数を使用するすべてのセルを再実行してください。VS Code でのワークフローについては、[Jupyter ノートブックを編集する](https://code.claude.com/docs/ja/vs-code-guide.md#work-with-jupyter-notebooks)を参照してください。

## PowerShell ツール

PowerShell ツールを使用すると、Claude は PowerShell コマンドをネイティブに実行できます。Windows では、これはコマンドが Git Bash を経由するのではなく PowerShell で実行されることを意味します。ツールが利用可能になる方法はプラットフォームによって異なります。

* **Git Bash がない Windows**: ツールは自動的に有効になります。
* **Git Bash がインストールされている Windows**: ツールは claude.ai と Console アカウントではデフォルトで有効です。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry セッションで有効にするには `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` を設定するか、無効にするには `0` を設定します。
* **Linux、macOS、WSL**: ツールはオプトインです。

[PreToolUse フック](https://code.claude.com/docs/ja/hooks.md#powershell)は、Bash ツールと同じフィールドを持つ `tool_input.command` でツールのコマンド文字列を受け取ります。

シェルコマンドを検査するフックで `Bash|PowerShell` と一致させます。[PowerShell フック入力セクション](https://code.claude.com/docs/ja/hooks.md#powershell)は、`Bash` だけと一致させるだけでは十分でない理由を説明しています。

### PowerShell ツールを有効にする

環境または `settings.json` で `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` を設定します。

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_USE_POWERSHELL_TOOL": "1"
  }
}
```

Linux、macOS、WSL では、ツールは PowerShell 7 以降が必要です。`pwsh` をインストールして、`PATH` に含まれていることを確認します。

Windows では、Claude Code は PowerShell 7 以降の `pwsh.exe` を自動検出し、PowerShell 5.1 の `powershell.exe` にフォールバックします。ツールが有効な場合、Claude は PowerShell をプライマリシェルとして扱います。Git Bash がインストールされている場合、Bash ツールは POSIX スクリプト用に利用可能なままです。

Claude Code は PowerShell をプロセススコープのみで `-ExecutionPolicy Bypass` で起動するため、`.ps1` スクリプトとモジュールインポートは、マシンのポリシーを変更することなく、デフォルトの Windows インストールで機能します。プロセススコープのバイパスは、グループポリシーの `MachinePolicy` または `UserPolicy` をオーバーライドしないため、エンタープライズポリシーは引き続き適用されます。マシンの有効な実行ポリシーを尊重するには、`CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY=1` を設定します。

### Bash の拒否ルールは PowerShell ツールもオフにする

Git Bash がインストールされている Windows では、Bash を拒否すると、そのセッションでは PowerShell ツールもオフになります。これは単独の `Bash` だけでなく `Bash(git push *)` のようなスコープ付きルールにも適用され、いずれかの設定ファイルのルールにも `--disallowedTools` のルールにも適用されます。Claude Code がこのように動作するのは、`Bash` ルールでは PowerShell ツールが制限されないためです。PowerShell ツールには[独自の権限ルール](https://code.claude.com/docs/ja/permissions.md#powershell)があります。PowerShell がオンのままだと、Claude はルールで Bash において拒否されている操作を PowerShell で実行できてしまいます。

Bash の拒否ルールと併せて PowerShell ツールをオンのままにするには、次のいずれかを行います。

* [PowerShell ツールを有効にする](#enable-the-powershell-tool)に示すように、環境または設定ファイルの `env` ブロックで `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` を設定します。
* `PowerShell(git push *)` 拒否ルールなど、スコープ付きの [`PowerShell` 権限ルール](https://code.claude.com/docs/ja/permissions#powershell)を設定ファイルに追加します。

これらのいずれも行わない場合、スコープ付きの Bash 拒否ルールでは Bash ツールは利用可能なままですが、Claude Code は警告なしに PowerShell をオフにします。Bash ツール全体を除外するルールの場合、そのセッションで Claude が使えるシェルツールはなくなります。

### 設定、フック、スキルでのシェル選択

3 つの追加設定は PowerShell が使用される場所を制御します。

* [`settings.json`](https://code.claude.com/docs/ja/settings-reference#all-settings) の `"defaultShell": "powershell"`: インタラクティブな `!` コマンドを PowerShell を経由してルーティングします。PowerShell ツールが有効になっている必要があります。
* 個別の[コマンドフック](https://code.claude.com/docs/ja/hooks.md#command-hook-fields)の `"shell": "powershell"`: そのフックを PowerShell で実行します。フックは PowerShell を直接起動するため、`CLAUDE_CODE_USE_POWERSHELL_TOOL` に関係なく機能します。
* [スキルフロントマター](https://code.claude.com/docs/ja/skills.md#frontmatter-reference)の `shell: powershell`: `` !`command` `` ブロックを PowerShell で実行します。PowerShell ツールが有効になっている必要があります。

### PowerShell コマンドにおける作業ディレクトリと変数

デフォルトでは、メインセッションのフォアグラウンドの PowerShell コマンドが[作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)の外で終了した場合、Claude Code はプロジェクトディレクトリにリセットします。コマンドごとにリセットするには、`CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR=1` を設定します。

PowerShell コマンドは、[PowerShell コマンドでの永続化された変数](https://code.claude.com/docs/ja/hooks.md#persisted-variables-in-powershell-commands)に記載されている条件のもとで、フックが `CLAUDE_ENV_FILE` を通じて永続化した変数を受け取ります。Claude Code v2.1.296 以降が必要です。

### PowerShell での検索と `git diff` からの終了コード 1

Claude が PowerShell ツールで実行した、何にも一致しない `grep` または `rg` の検索で `Error: Exit code 1` が表示された場合でも、検索は失敗していません。対処は不要です。このエラーは、検索がより長いコマンドの一部である場合に表示されることがあります。たとえば、`rg` が終了コード 1 で終了したとき、`rg foo | Out-Null` ではエラーが表示されますが、`rg foo` では表示されません。

PowerShell ツールは、`grep`、`rg`、`egrep`、`fgrep`、`findstr`、`git grep`、`git diff` からの終了コード 1 を通常の結果として扱うことができます。これらの検索は、一致がないことを報告するために終了コード 1 を使用します。`git diff` の場合、終了コード 1 はファイルが異なることを意味します。Claude が実行したときにエラーが表示されるコマンドは、`shell: powershell` を指定したスキルでは[失敗としてカウントされます](https://code.claude.com/docs/ja/skills.md#when-an-injected-command-fails)。

### Windows エンコーディングと終了コード

* `>` と `>>` でのリダイレクトは PowerShell 5.1 で UTF-8 ファイルを書き込みます
* Claude Code はネイティブコマンドの標準入力にパイプされたテキストを UTF-8 としてエンコードします
* Claude Code は ANSI エスケープシーケンスなしでエラー出力をキャプチャします
* 子プロセスが標準入力で待機するコマンドは、ハングするのではなくファイルの終わりを受け取ります
* `where.exe` で一致が見つからない場合、または `fc.exe` や `diff.exe` でファイルが異なると判定された場合、コマンドは失敗していなくても結果に `Error: Exit code 1` が表示されることがあります。対処は不要です。
* `robocopy` の終了コード 1 から 7 がエラーとして表示された場合でも、コピーは失敗しておらず、対処は不要です。`robocopy` は、コピーされたファイルなどの結果を報告するために終了コード 0 から 7 で終了し、失敗した場合は 8 以上で終了します。

### プレビューの制限事項

PowerShell ツールには、プレビュー中に以下の既知の制限事項があります。

* PowerShell プロファイルは読み込まれません
* Windows では、サンドボックス化はサポートされていません

## Read ツールの動作

Read ツールはファイルパスを受け取り、行番号付きでコンテンツを返します。

空のファイルを読み込むと、ファイルは存在するがコンテンツが空であることを示す通知が返され、最後の行を超えた `offset` はファイルの行数を示す通知を返します。

Read は平文テキスト以外のいくつかのファイルタイプを処理します。

* **画像**: PNG、JPEG、GIF、WebP ファイルは、生バイトではなく Claude が見ることができるビジュアルコンテンツとして返されます。Claude Code は大きな画像をモデルの画像サイズ制限に合わせるようにリサイズして再圧縮してから送信するため、Claude は大きなスクリーンショットのダウンスケール版を見る可能性があります。

  Claude が大きな画像の細かいピクセルレベルの詳細を見落とした場合は、Bash で ImageMagick を使用するなどして関心のある領域をトリミングするよう指示し、トリミングした画像を読み込ませてください。

  Read は 128 MB を超える画像ファイルの読み込みを拒否し、画像をリサイズするか小さいコピーをエクスポートしてからそのコピーを読み込むよう Claude に指示するエラーを返します。Claude がそうせずにエラーで止まってしまう場合は、[File is too large to read as an image](https://code.claude.com/docs/ja/errors.md#file-is-too-large-to-read-as-an-image) を参照してください。
* **PDF**: Claude は短い `.pdf` ファイルを全体として読み込みます。10 ページを超える PDF の場合、`pages` パラメータ（例：`"1-5"`）を使用して範囲で読み込み、一度に最大 20 ページまで読み込みます。ページ範囲の読み込みは poppler-utils の `pdftoppm` でページをレンダリングするため、macOS では `brew install poppler` でインストールし、Debian および Ubuntu では `apt-get install poppler-utils` でインストールしてください。Windows およびその他のプラットフォームでは、`pdftoppm` を `PATH` に配置する poppler ビルドをインストールしてください。これがない場合、ページ範囲の読み込みは `pdftoppm is not installed` というエラーで失敗します。
* **Jupyter ノートブック**: `.ipynb` ファイルは、コード、マークダウン、ビジュアライゼーションを含むすべてのセルとその出力を返します。セルの合計が 256 KB を超えるノートブック、または[トークン制限](#large-files)を超えるノートブックは、代わりにエラーを返します。v2.1.346 以降では、その後 Claude は `offset` と `limit` を使用してセルの範囲を読み込むことができます。Read は 100 MB を超えるノートブックファイルの読み込みを拒否します。

Read はファイルのみを読み込み、ディレクトリは読み込みません。Claude は `ls` などのシェルコマンドを使用してディレクトリコンテンツをリストします。

Read は、`.xlsx`、`.parquet`、`.heic`、`.zip` など、バイナリとして扱う拡張子を持つファイルの読み込みを拒否します。拒否された後も Claude は作業を続けます。エラーは、そのファイルタイプに対応するスキルがあればそれを提案し、なければその形式を読み込めるシェルコマンドまたはスクリプトを提案します。Read が拒否するファイルを [`@` メンション](https://code.claude.com/docs/ja/common-workflows#reference-files-and-directories)した場合、Claude はファイルのパスを受け取りますが、その内容は受け取りません。

### 大きなファイル

Claude は、1 回の Read 呼び出しで返される量より大きいテキストファイルを読み込むことができます。デフォルトでは、1 回の呼び出しで返されるのは最大 25,000 トークン、または [`CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS`](https://code.claude.com/docs/ja/env-vars) に設定した値までで、256 KB を超えるファイル全体の読み込みは拒否されるため、Claude はより大きなファイルを `offset` と `limit` を使用してページ単位で読み込みます。Claude Code v2.1.296 以降では、ユーザーがファイル全体を求めた場合など必要なときに、`allow_large: true` を設定して、ファイル全体または長い行範囲を 1 回の呼び出しで読み込むこともできます。その読み込みのサイズは、デフォルトの制限ではなく、セッションの[コンテキストウィンドウ](https://code.claude.com/docs/ja/context-window.md)の残り容量に基づいて判断されます。画像、PDF、ノートブックには引き続きそれぞれの制限が適用されます。

読み込みがデフォルトの制限を超えた場合に Claude が受け取る内容:

* **トークン制限を超えるファイル全体**: ファイルの最初のページと、受け取ったファイルの量および `offset` と `limit` を使用してさらに読み込む方法を示す `PARTIAL view` 通知
* **256 KB を超えるファイル全体、またはトークン制限を超える `offset` や `limit` を指定した読み込み**: `offset` と `limit` を使用して一部を読み込むか、代わりに [Grep](#grep-tool-behavior) で特定のコンテンツを検索するよう指示するエラー

## SendFeedback ツールの動作

Claude が作成したフィードバックは、Claude Code に関する Claude が作成するフィードバックレポートです。Claude Code v2.1.238 以降が必要です。Claude Code は各ドラフトをマシン上の `~/.claude/feedback/drafts/` に保存し、送信するまで何も Anthropic に到達しません。Claude は以下の場合に SendFeedback ツールでドラフトを作成します。

* ツールまたはコマンドが失敗し続ける
* 要求されたことに対応できない
* ユーザーが Claude の間違いを指摘する、または Claude 自身が間違いに気付く
* フィードバックを提出するよう要求する

### Claude がドラフトを作成するときに表示される内容

Claude がドラフトをキューに入れた後、プロンプトの上にドラフトのタイトルが表示されたカードが表示されます。`1` を押してドラフトを確認し、`2` を 2 回押して記述されたとおりに送信するか、`0` を押して却下します。却下されたドラフトはキューに残ります。カードを却下した後、Claude Code は Claude が作成したフィードバックをオフにするかどうかを尋ねます。2 回拒否すると、質問が停止します。

デフォルトでは、セッションで最大 3 つのカードが表示されます。Anthropic はリリースなしでサーバーからその制限を調整できます。制限後、および [`feedbackDrafts`](https://code.claude.com/docs/ja/settings-reference#feedbackdrafts) を `quiet` に設定するたびに、プロンプトフッターにキューに入れられたドラフトの数のみが表示されます。

### ドラフトを確認して編集する

引数なしで `/feedback` を実行してキューを開きます。これにより、カードを却下したセッションや表示されなかったセッションを含む、すべてのセッションからキューに入れられたすべてのドラフトが一覧表示されます。ドラフトを選択して確認用に開くと、以下を実行できます。

* タイトル、領域、詳細を編集する
* **Send feedback, report only** を選択すると、Claude がドラフトをキューに入れた会話を除外できます。**Send feedback with transcript** オプションが表示される場合は、それを選択して、Claude Code が添付できる範囲でその会話を Anthropic に送信できます。v2.1.332 より前のバージョンでは、会話を除外するには **Send transcript** を `yes` から `no` に変更します
* ドラフトを破棄するか、後で使用するためにキューに残す

代わりに自分でレポートを作成するには、`w` を押して標準フィードバックダイアログを開きます。その後のテキストを含む `/feedback` と `/bug` がそのダイアログを直接開きます。

### ドラフトを送信する

ドラフトを送信すると、Claude Code は `/feedback` レポートと同じ方法で送信し、同じ [保持期間](https://code.claude.com/docs/ja/data-usage.md#feedback-using-the-%2Ffeedback-command) を使用し、マシンからドラフトを削除します。カードから送信すると、`✓ Sent` が表示されます。キューから送信すると、受信 ID で閉じます。

レポートには以下の内容が含まれます：

* タイトル、領域、詳細
* Claude Code バージョン、オペレーティングシステム、モデルなどの環境情報
* ドラフトのセッション ID や最近の API リクエストの ID などのメタデータ
* 確認画面で含めることを選択し、Claude Code が添付できる場合の会話トランスクリプト。カードから送信する場合、トランスクリプトは含まれません

Claude Code はローカルドラフトに作業ディレクトリを保持してトランスクリプトを見つけることができ、ディレクトリは送信しません。

[ゼロデータ保持を使用する組織](https://code.claude.com/docs/ja/zero-data-retention.md#features-disabled-under-zdr) および [HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md) が適用された組織では、Claude Code はセッションから SendFeedback ツールを除外します。ゼロデータ保持を使用する組織のセッションがまだツールを提供している場合、ドラフトはマシンに残り、送信は `Feedback collection is not available for organizations with custom data retention policies.` で失敗します。

### ドラフトを破棄または保持する

ドラフトを破棄すると、Claude Code はマシンからそれを削除します。キューに残すドラフトは 30 日後、または [`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) がより短い場合はその後に期限切れになります。キューはすべてのセッション全体で 10 個のドラフトを保持し、Claude が 11 番目をキューに入れると、Claude Code は最も古いものを削除します。セッションからのドラフトがまだキューに入っている状態で `/exit` を実行すると、Claude Code は終了する前にそれらを確認するか破棄するかを尋ねます。

### Claude が作成したフィードバックをオフにする

`/config` で **Claude-drafted feedback** を `off` に設定する（これにより [`feedbackDrafts`](https://code.claude.com/docs/ja/settings-reference#feedbackdrafts) 設定が書き込まれます）か、1 つのセッションに対して [`CLAUDE_CODE_SEND_FEEDBACK=0`](https://code.claude.com/docs/ja/env-vars) を設定します。どちらでも、Claude はドラフトをキューに入れることができません。カードなしでドラフトを続行するには、代わりに `feedbackDrafts` を `quiet` に設定します。管理者は [管理設定](https://code.claude.com/docs/ja/managed-settings.md) で `feedbackDrafts` を設定でき、これは独自の設定よりも優先されます。

### Claude が作成したフィードバックなしのセッション

Claude Code には、クラウドプロバイダーではなく Claude API を使用する自分のマシン上のインタラクティブターミナルセッションにツールが含まれています。以下からツールを除外します。

* キューを確認する画面がない非インタラクティブ `-p` 実行と [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) セッション
* マシン上のキューに書き込むことができない[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)
* [Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、または [Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) 上のセッション
* ゲートウェイ独自のキーまたはトークンを使用して [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway) 経由で Claude にアクセスするセッション
* [`CLAUDE_CODE_SEND_FEEDBACK=0`](https://code.claude.com/docs/ja/env-vars) または [`DISABLE_FEEDBACK_COMMAND=1`](https://code.claude.com/docs/ja/env-vars) を設定したセッション、`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` を空でない値に設定したセッション、または [機能フラグ取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching) をオフにしたセッション
* 製品フィードバックをオフにした組織、[ゼロデータ保持を使用する組織](https://code.claude.com/docs/ja/zero-data-retention.md#features-disabled-under-zdr)、および [HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md) が適用された組織
* Claude Code が [レポートが拒否された後にフィードバックの提供を停止した](https://code.claude.com/docs/ja/errors.md#feedback-is-disabled-by-your-organizations-policy) セッション

## Task ツールの利用可能性

Task トラッキングツール（`TaskCreate`、`TaskGet`、`TaskUpdate`、`TaskList`、および `TodoWrite`）は、デフォルトでは Opus 4.7、Sonnet 4.6、Haiku 4.5、およびそれ以前のモデルでのみ利用可能です。ツールが利用可能な場所では、4 つの Task ツール、または [`CLAUDE_CODE_ENABLE_TASKS=0`](https://code.claude.com/docs/ja/env-vars) を設定した場合は `TodoWrite` が提供されます。

他のすべてのモデルでは、Claude Code はオプトインしない限りツールを除外します。Claude Code が認識しないモデル ID（[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway) を通じて提供されるカスタムモデル名など）にも同じことが当てはまります。新しいモデルでは、Claude は書かれたチェックリストなしで複数ステップの作業を追跡でき、ツールの定義とリマインダーはコンテキストを占有します。ツールがない場合、Claude は作業中に[タスクリスト](https://code.claude.com/docs/ja/interactive-mode.md#task-list)に何も追加しません。

デフォルトではこれらのツールを持たないモデルでこれらのツールを使用したい場合は、以下のいずれかを実行してください：

* Claude Code を開始する前に [`CLAUDE_CODE_ENABLE_TODO_TOOLS=1`](https://code.claude.com/docs/ja/env-vars) をエクスポートします。例えば `CLAUDE_CODE_ENABLE_TODO_TOOLS=1 claude`。Claude Code はすべてのモデルとすべてのプロバイダーで同じツールを提供します
* [`--allowedTools`](https://code.claude.com/docs/ja/cli-reference#cli-flags) で、例えば `claude --allowedTools TaskCreate` のようにツールの 1 つを指定します
* [`--tools`](https://code.claude.com/docs/ja/cli-reference#cli-flags) でツールをリストします。これはセッションの組み込みツールを指定されたものに制限します。使用する他の組み込みツールと一緒に必要なツールを含めます
* Agent SDK では、[`allowedTools` と `tools` オプション](https://code.claude.com/docs/ja/agent-sdk/todo-tracking#model-availability) は 2 つのフラグと同じように機能します

[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md) および[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)では、Claude Code はリストされているかどうかに関わらず、すべてのモデルで同じツールを提供します。

ここで説明されているデフォルトセットは Claude Code v2.1.268 以降に適用されます。

### サブエージェントとエージェントチームにおける Task トラッキングツール

サブエージェントが Task トラッキングツールを持つのは、サブエージェントがどのモデルを実行しているかに関わらず、セッションがそれらを持っている場合のみです。プロセス内の[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)のチームメイトは、セッションが Task トラッキングツールを持っている場合にそれらを持ちます。[分割ペイン](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)のチームメイトは別の Claude Code プロセスであり、`--allowedTools` ではなく `--tools` リストと拒否ルールを[継承](https://code.claude.com/docs/ja/agent-teams.md#permissions)するため、設定内容を確認してください：

* **`--tools` リストも拒否ルールもなく、チームメイトに対して `CLAUDE_CODE_ENABLE_TODO_TOOLS` が未設定の場合**：チームメイトは、自身のモデルがデフォルトで持つ Task トラッキングツールを持ちます。
* **シェルで `CLAUDE_CODE_ENABLE_TODO_TOOLS` をエクスポートしている場合**：Claude Code はチームメイトに固定された環境変数のセットを渡しますが、その中にエクスポートした変数は含まれません。チームメイトにも設定するには、シェルで `claude --settings '{"env":{"CLAUDE_CODE_ENABLE_TODO_TOOLS":"1"}}'` を実行してセッションを開始します。チームメイトには [`--settings`](https://code.claude.com/docs/ja/settings#change-a-setting-for-one-session) の値も渡されます。
* **`--tools` で Task トラッキングツールを指定している場合**：チームメイトはどのモデルでもそれらを持ちます。
* **Task トラッキングツールが `--tools` に含まれていない、または拒否ルールで指定されている場合**：チームメイトはそのツールを持ちません。

Task ツールがない場合、エージェントは[共有タスクリスト](https://code.claude.com/docs/ja/agent-teams.md#assign-and-claim-tasks)の代わりにメッセージを通じてチームと調整します。

## WebFetch ツールの動作

Claude は WebFetch を使用して Web ページ上の情報を調べます。URL はユーザーが指定することも、Claude が指定することもあります（たとえば [WebSearch](#websearch-tool-behavior) の結果から）。ほとんどのページでは、Claude は全文を見ません。Claude がページについて質問し、別のモデル呼び出しがページを読んで回答を返します。

### ドメインを許可する

ターミナルと VS Code のセッションは[デフォルトで auto モードで開始します](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in)。auto モードでは、`ask` ルールに一致するドメインを除き、フェッチ前にプロンプトは表示されません。代わりに[分類器](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)がフェッチを確認し、ブロックすることがあります。Manual モードと `acceptEdits` モードでは、Claude Code が権限を求めます。

事前にドメインを承認するには、[設定ファイル](https://code.claude.com/docs/ja/settings.md)に許可ルールを追加するか、プロンプトに **Yes, and don't ask again for `<domain>`** が表示されたときにそれを選択します。次の例では `example.com` を許可します。

```json theme={null}
{
  "permissions": {
    "allow": ["WebFetch(domain:example.com)"]
  }
}
```

確認するには、セッションで `/permissions` を実行します。ダイアログにルールが一覧表示されます。ルールを選択すると、どの設定から来ているかを確認できます。

| 許可する対象 | 使用するルール |
| :- | :- |
| 1 つのドメイン | `WebFetch(domain:example.com)` |
| そのサブドメイン | `WebFetch(domain:*.example.com)` |
| すべてのサイト | `WebFetch` または `WebFetch(domain:*)`。[2 つの違い](https://code.claude.com/docs/ja/permissions.md#allow-or-deny-every-fetch)を参照してください。 |

`domain:` 許可ルールがあると、[サンドボックス化された Bash コマンド](https://code.claude.com/docs/ja/sandbox-setup.md#network-isolation)もそのドメインに到達できます。ただし、管理設定の [`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/sandbox-admin-config#keep-developers-from-widening-the-policy) キーなどの設定によってサンドボックスがルールを無視する場合を除きます。

### サイトをブロックする、または WebFetch をオフにする

| 目的 | 方法 |
| :- | :- |
| ドメインをブロックする | そのドメインの `WebFetch(domain:...)` ルールを `deny` に追加します |
| ドメインに対してプロンプトを必須にする | そのドメインの `WebFetch(domain:...)` ルールを `ask` に追加します |
| WebFetch をオフにする | `WebFetch` を `deny` に追加するか、[`CLAUDE_CODE_DISABLE_WEB_FETCH`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定します |

サンドボックスの外では、Bash が許可されている場合、Claude は引き続き `curl`、`wget`、その他のツールを使用して任意の URL に到達できます。[ツール固有の権限ルール](https://code.claude.com/docs/ja/permissions.md#tool-specific-permission-rules)を参照してください。

`WebFetch` ルールを組織に適用するには、ルールを[管理設定](https://code.claude.com/docs/ja/managed-settings.md)に配置します。

### 予期しない WebFetch のプロンプトや拒否を解決する

次の表は、ブロックまたは拒否されたフェッチと、予期しない権限プロンプトや表示されるはずなのに表示されない権限プロンプトに対する解決策を示しています。

| 気づいた現象 | 対処方法 |
| :- | :- |
| 許可したドメインのフェッチが失敗する | URL は [WebFetch ドメイン安全性チェック](https://code.claude.com/docs/ja/data-usage.md#webfetch-domain-safety-check)にも合格する必要があります。ただし、[`skipWebFetchPreflight`](https://code.claude.com/docs/ja/settings-reference#skipwebfetchpreflight) でチェックをオフにした場合を除きます。[WebFetch domain safety check failed](https://code.claude.com/docs/ja/errors.md#webfetch-domain-safety-check-failed) を参照してください。 |
| auto モードでフェッチがブロックされ、プロンプトが表示されない | ドメインの許可ルールを追加します。分類器がフェッチをブロックした場合は、ターミナルで `/permissions` を開き、**Recently blocked** タブで[フェッチを承認](https://code.claude.com/docs/ja/auto-mode-config.md#review-denials)して、Claude が再試行できるようにすることもできます。 |
| `claude -p` または Agent SDK でフェッチが拒否される | これらの実行は [Manual モードで開始し](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-non-interactive-run-starts-in)、承認が必要な呼び出しは拒否されます。許可ルールを追加するか、auto モードで開始します。 |
| 自分の設定ファイルのルールが効果を持たない | 組織が [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedpermissionrulesonly) を設定している場合、Claude Code はそのルールを無視します。管理者に管理設定への追加を依頼してください。 |
| サンドボックスの [`allowedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains) にドメインを追加した後もプロンプトが表示され続ける | WebFetch はそのリストを読み取らないため、WebFetch 許可ルールを追加します |
| 許可していないドメインでプロンプトが表示されない | Claude Code は、事前承認済みドキュメンテーションドメインの組み込みセットに対して、また `auto` モードと `bypassPermissions` モードでは、プロンプトをスキップします。それでもプロンプトを必須にするには、そのドメインの `ask` ルールを追加します。サンドボックス化された Bash コマンドは事前承認セットを継承しません。 |
| claude.ai のアーティファクトリンクで別のプロンプトが表示される | [共有されたアーティファクトを読む](https://code.claude.com/docs/ja/artifacts.md#read-an-artifact-shared-with-you)を参照してください |

### 失敗した WebFetch リクエストを解決する

ここでは、Claude がページをフェッチできなかったと言う場合の解決策を説明します。

| 気づいた現象 | 対処方法 |
| :- | :- |
| クラウドセッションで、ネットワークがドメインをブロックしていると Claude が言う | クラウドセッションでは許可ルールだけでは不十分です。クラウド環境のネットワークアクセスにも[ドメインを追加](https://code.claude.com/docs/ja/cloud-environments.md#allow-specific-domains)します。 |
| Claude がローカルサーバーやイントラネットサーバーをフェッチできない | WebFetch は [`localhost` を拒否し](https://code.claude.com/docs/ja/errors#webfetch-cannot-fetch-localhost)、ドットを含まないその他のホスト名も拒否します。Bash ツール経由で `curl` を使ってサーバーに到達するよう Claude に依頼します。 |
| Claude がリダイレクトを報告し、そこで停止する | Claude に新しい URL をフェッチするよう依頼します。リダイレクトによって `www.` の追加または削除以上にホストが変わる場合、WebFetch は新しい URL を返し、ページのコンテンツは返しません。 |
| ダウンロードが時間切れになったと Claude が言う | ダウンロードは 5 分経過すると失敗します。制限を変更するには、[`CLAUDE_CODE_WEBFETCH_DEADLINE_MS`](https://code.claude.com/docs/ja/env-vars#variables) を設定します。 |

### ページの内容が欠けている、または古い問題を解決する

Claude の返答では、Claude が質問しなかったページ上の内容が省かれることがあります。ターミナルでは、`Ctrl+O` を押すと、Claude が何を質問し、どのような回答を受け取ったかを確認できます。

| 気づいた現象 | 対処方法 |
| :- | :- |
| ページにあるとわかっている内容について、ページに記載されていないと Claude が言う | Claude にページをもう一度フェッチするよう依頼し、何を探すべきかを伝えます。生のページを取得するには、Bash ツール経由で URL に対して `curl` を実行するよう依頼します。 |
| Claude が長いページの末尾を省く、またはページの一部が読み取られなかったと言う | Claude にページの次の部分をフェッチするよう依頼します。これには Claude Code v2.1.290 以降が必要です。[`web-fetch` サブエージェント](#web-fetch-subagent)は約 48,000 文字までのページを全文読み取り、Claude が WebFetch を呼び出した場合、WebFetch は最初の 100,000 文字を読み取ります。 |
| Claude が最近の変更前の状態でページを説明する | WebFetch はページのコピーを 15 分間再利用します。期間を変更するには、[`CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS`](https://code.claude.com/docs/ja/env-vars#variables) を設定します。 |

### WebFetch が利用できない理由を調べる

Claude がどのページもフェッチできない場合は、ターミナルまたは VS Code のセッションで `/status` を実行し、`Organization configuration` 行と `Organization policy` 行を確認します。

* **`Organization configuration` に `HIPAA` が表示されている**: WebFetch はオフです。[Claude Code で開発者に表示される内容](https://code.claude.com/docs/ja/hipaa-setup.md#what-developers-see-in-claude-code)を参照してください。
* **`Organization policy` でポリシーが読み込まれなかったことが報告され、Web フェッチが名前で示されている**: その行に示されている修正に従ってください。WebFetch を許可するポリシーが読み込まれると、再起動なしで WebFetch が再び利用可能になります。

`/status` にどちらも表示されない場合は、[設定ファイル](https://code.claude.com/docs/ja/settings.md#find-or-create-your-settings-files)の `deny` に `WebFetch` がないか、または `CLAUDE_CODE_DISABLE_WEB_FETCH` が `1` に設定されていないかを確認します。WebFetch を再びオンにするには、ルールを削除するか、変数の設定を解除して新しいセッションを開始します。[管理設定](https://code.claude.com/docs/ja/settings.md#check-what-your-organization-enforces)にあるルールについては、管理者に削除を依頼してください。

### web-fetch サブエージェント

`web-fetch` は Claude Code に組み込まれた[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#built-in-subagents)で、Claude のために Web ページを読み取ります。Claude がページを必要とすると、[Agent ツール](#agent-tool-behavior)を呼び出して、URL とページに関する質問を `web-fetch` に渡します。サブエージェントは WebFetch を呼び出してページを読み、Claude に回答を送ります。

Claude Code v2.1.287 以降で claude.ai アカウントでサインインしている場合、セッションでサブエージェントを使用できます。サブエージェントがない場合、Claude は WebFetch を自ら呼び出し、Claude Code が[バックグラウンドタスク](https://code.claude.com/docs/ja/model-config.md#environment-variables)に使用するモデルがページを読みます。次のような構成ではサブエージェントはオフになります。

* [サブエージェントをオフにした](#turn-off-the-web-fetch-subagent)
* Claude Code v2.1.330 以降で [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)経由で接続している
* Amazon Bedrock 上や `DISABLE_TELEMETRY` が設定されている場合など、Claude Code が[機能フラグをフェッチしない](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)

次の兆候は、サブエージェントがページをフェッチしたことを示します。

* **ターミナル**: 権限プロンプトのタイトルが `Fetch · from the web-fetch agent` になります。`Received` で始まる行には、`Received 87 bytes` のようにサイズのみが表示されます。
* **VS Code**: フェッチは **Agent** 行として表示されます
* **デスクトップアプリまたは claude.ai/code**: フェッチはサブエージェントペインを開く行として表示されます
* **`claude -p` または Agent SDK**: [`system/init` イベント](https://code.claude.com/docs/ja/headless#read-session-metadata)で、`agents` に `web-fetch` が含まれ、`tools` に `WebFetch` が含まれません

#### web-fetch サブエージェントが実行されるモデル

デフォルトでは、`web-fetch` サブエージェントは `haiku` [モデルエイリアス](https://code.claude.com/docs/ja/model-config.md#model-aliases)が指すモデルで実行されます。[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) 許可リストにそのモデルが含まれていない場合など、サブエージェントがそのモデルを使用できない場合は、サブエージェントを開始した会話と同じモデルで実行されます。モデルを自分で選択するには、[すべてのサブエージェントを 1 つのモデルで実行します](https://code.claude.com/docs/ja/sub-agents.md#run-every-subagent-on-one-model)。

#### web-fetch サブエージェントでのルール、フック、CLAUDE.md

`WebFetch` [権限ルール](https://code.claude.com/docs/ja/permissions.md#webfetch)は `web-fetch` サブエージェントがフェッチするページに適用され、`WebFetch` に一致する `PreToolUse` および `PostToolUse` [フック](https://code.claude.com/docs/ja/hooks.md)も同様に適用されます。

| 現在の設定 | サブエージェントで変わること | 対処方法 |
| :- | :- | :- |
| フェッチするページに関する CLAUDE.md の指示 | サブエージェントは、組織の管理 CLAUDE.md を含め、CLAUDE.md ファイルなしで開始します | `WebFetch` 権限ルールでフェッチを制限します |
| `SubagentStart` または `SubagentStop` フック | このサブエージェントでは、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で定義されたフックのみが実行されます | その他の設定ファイルでは、`WebFetch` に一致する `PreToolUse` または `PostToolUse` フックを使用します |
| `WebFetch` の結果を解析する `PostToolUse` フック | 結果はページのテキストです。Claude が WebFetch を自ら呼び出す場合、結果は Claude の質問への回答です。 | フックでページのテキストと回答の両方を処理します |
| `Agent` 呼び出しをブロックする `PreToolUse` フック | Claude は `Agent` ツールでサブエージェントを開始するため、ページはフェッチされません | [サブエージェントをオフにします](#turn-off-the-web-fetch-subagent) |

#### web-fetch サブエージェントをオフにする

Claude が WebFetch を自ら呼び出すことに構成が依存している場合、たとえば `PreToolUse` フックがすべての `Agent` 呼び出しをブロックする場合は、`web-fetch` サブエージェントをオフにします。この[拒否ルール](https://code.claude.com/docs/ja/sub-agents.md#disable-specific-subagents)を[設定ファイル](https://code.claude.com/docs/ja/settings.md)に追加するか、組織全体を対象にするには管理設定に追加します。

```json theme={null}
{
  "permissions": {
    "deny": ["Agent(web-fetch)"]
  }
}
```

確認するには、新しいセッションを開始し、Claude にページのフェッチを依頼して、[サブエージェントの兆候](#web-fetch-subagent)が表示されないことを確認します。`system/init` イベントでは、`tools` に再び `WebFetch` が含まれ、`agents` には引き続き `web-fetch` が含まれます。

組織が [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedpermissionrulesonly) を設定している場合、Claude Code は自分の設定ファイル内の拒否ルールを無視するため、管理者に管理設定への追加を依頼してください。

### サイトへの WebFetch リクエストを識別する

WebFetch は `Claude-User` で始まる `User-Agent` ヘッダーと、コンテンツネゴシエーションをサポートするサーバーが Markdown を直接返すことができるように HTML より Markdown を優先する `Accept` ヘッダーを設定します。

## WebSearch ツールの動作

WebSearch は Anthropic の [ウェブ検索](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) バックエンドに対してクエリを実行し、結果のタイトルと URL を返します。結果ページを取得することはありません。Claude が検索結果で見つけたページを読むには、[WebFetch](#webfetch-tool-behavior) でフォローアップします。

このツールは呼び出しごとに最大 8 つのバックエンド検索を実行できます。Claude は `allowed_domains` で結果を特定のホストのみに含めるようにスコープできます。または `blocked_domains` で結果を除外できます。この 2 つのリストは 1 回の呼び出しで組み合わせることはできません。

検索リクエストが過負荷状態の API にヒットした場合、Claude Code はバックオフで再試行します。それでも失敗した呼び出しはエラー結果を返します。

WebSearch 権限ルールは指定子を取りません。`allow` または `deny` の単なる `WebSearch` エントリが唯一の形式です。

検索バックエンドは設定不可です。別のプロバイダーで検索するには、検索ツールを公開する [MCP サーバー](https://code.claude.com/docs/ja/mcp.md) を追加します。

> [!NOTE]
>
> WebSearch は Claude API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、[Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md)、Microsoft Foundry で利用可能です。Google Cloud の Agent Platform では Opus 4、Sonnet 4、Haiku 4.5 以降のモデルで動作します。Amazon Bedrock はサーバー側ウェブ検索ツールを公開していません。

### セッション検索制限

インタラクティブなターミナルセッションには 200 回の WebSearch 呼び出しの制限があります。メイン会話からの検索と、並列リサーチのファンアウトなど [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md) からの検索は、同じ制限にカウントされます。

セッションが制限に達している間、検索は会話に何もしなかった呼び出しとして表示されます。Claude には、既に収集した情報で続行し、そのことを回答で伝え、さらに検索が必要な場合は制限を引き上げるようユーザーに求めるよう指示する通知が届きます。

さらに検索するには、上限を引き上げるか、制限の回復を待つか、新しい会話を開始します。

* **上限を引き上げる**: [`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`](https://code.claude.com/docs/ja/env-vars#variables) 環境変数に `500` などの正の整数を設定します。上限は引き上げることはできますが、オフにすることはできません。
* **回復を待つ**: Claude Code v2.1.290 以降では、インタラクティブなターミナルセッションの制限は 1 時間あたり約 100 回の呼び出しで回復します。レートを変更するには、[`CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`](https://code.claude.com/docs/ja/env-vars#variables) に 1 時間あたりの呼び出し回数（`50` など）を設定します。
* **新しい会話を開始する**: Claude Code のプロンプトで [`/clear`](https://code.claude.com/docs/ja/commands#all-commands) を実行してもカウントがリセットされます。実行中のワークフローなど、サブエージェントをまだ生成できる作業がクリア後も存在する場合、カウントは代わりに引き継がれます。

`-p` を使用した [非対話モード](https://code.claude.com/docs/ja/headless.md) および [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) では、制限はセッションごとではなくターンごとに適用されます。ターンは、ユーザーがメッセージを送信してから Claude が応答を終えるまでの期間です。制限は、その後に次のメッセージを送信したとき、または新しい `claude -p` の実行を開始したときにリセットされます。これは [`--continue` または `--resume`](https://code.claude.com/docs/ja/headless#continue-conversations) を使用した場合も同様です。さらに検索するには、[`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`](https://code.claude.com/docs/ja/env-vars#variables) を引き上げるか、[`CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`](https://code.claude.com/docs/ja/env-vars#variables) で回復レートを設定します。

## Write ツールの動作

Write ツールは新しいファイルを作成するか、既存のファイルを提供された完全なコンテンツで上書きします。Write は、Shift-JIS テキストなど、一部の[非 UTF-8 ファイル](#non-utf-8-files)の上書きを拒否します。

Claude が現在の会話で既存ファイルを上書きする前に読む必要があるかどうかは、モデルとファイルによって異なります。

* Claude Opus 4.6、Claude Haiku 4.5、およびそれ以前のモデルは常に読み込みが必要なため、読み込まれていない既存ファイルへの Write は エラーで失敗します。
* より新しいモデルは、[read-before-edit](#edit-tool-behavior) と同じ条件下で、このセッション中に読み込んだことのないファイルを上書きできます。読み込みが権限プロンプトを必要とせず、Read ツールが利用可能な場合です。
* Jupyter ノートブック、および Claude が [`PARTIAL view` 通知](#large-files)で部分的にのみ読み込んだファイルは、すべてのモデルで読み込みが必要です。

この制約は新しいファイルには適用されません。

Bash でファイルを表示することも、[Edit ツールの動作](#edit-tool-behavior) で説明されている同じルールの下でこの要件を満たします。

既存ファイルへの部分的な変更の場合、Claude は Write ではなく Edit を使用します。

## 利用可能なツールを確認する

正確なツール セットは、プロバイダー、プラットフォーム、および設定によって異なります。実行中のセッションで読み込まれているものを確認するには、Claude に直接尋ねます：

```text theme={null}
What tools do you have access to?
```

Claude は会話形式の概要を提供します。正確な MCP ツール名については、`/mcp` を実行します。

> [!NOTE]
>
> [advisor ツール](https://code.claude.com/docs/ja/advisor.md)は、Claude Code が実装するツールではなく、API が実行する [server tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool) です。権限ルールやフック matcher で参照できる名前はありません。

## 関連項目

* [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)：外部サーバーを接続してカスタム ツールを追加する
* [権限](https://code.claude.com/docs/ja/permissions.md)：権限システム、ルール構文、ツール固有のパターン
* [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)：subagent のツール アクセスを構成する
* [フック](https://code.claude.com/docs/ja/hooks-guide.md)：ツール実行の前後にカスタム コマンドを実行する
