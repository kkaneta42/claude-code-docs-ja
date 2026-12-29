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

# フックリファレンス

> Claude Code のフック イベント、設定スキーマ、JSON 入出力形式、終了コード、非同期フック、HTTP フック、プロンプト フック、MCP ツール フックのリファレンス。

> [!TIP]
>
> 例を含むクイックスタート ガイドについては、[フックでアクションを自動化する](https://code.claude.com/docs/ja/hooks-guide.md)を参照してください。

フックは、Claude Code のライフサイクル内の特定のポイントで自動的に実行されるユーザー定義のシェル コマンド、HTTP エンドポイント、MCP ツール呼び出し、LLM プロンプト、またはサブエージェントです。フックは、ターミナル、IDE 拡張機能、[デスクトップアプリ](https://code.claude.com/docs/ja/desktop-quickstart.md)、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)で実行されます。このリファレンスを使用して、イベント スキーマ、設定オプション、JSON 入出力形式、非同期フック、HTTP フック、MCP ツール フックなどの高度な機能を検索してください。

プラグインは、Claude Code が自身のプロセス内で呼び出す JavaScript 関数としてフックを登録することもでき、これによりイベントに応じて動作するだけでなく、インターフェースに描画することもできます。そうしたプラグインは [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) であり、それらの関数フックについてはここではなく[イベントに反応する](https://code.claude.com/docs/ja/plugins/mods/events.md)で説明しています。このページで説明するフックは、mod と併用しても引き続き動作します。

## フック ライフサイクル

Claude Code は、セッション中の特定のポイントでフックを実行します。イベントが発火して matcher がマッチすると、Claude Code はイベントに関する JSON コンテキストをフック ハンドラーに渡します。コマンド フックの場合、入力は stdin に到着します。HTTP フックの場合、POST リクエスト本体として到着します。ハンドラーは入力を検査し、アクションを実行し、オプションで決定を返すことができます。

イベントは 3 つのケイデンスに分類されます。

* セッションごとに 1 回：`SessionStart` と `SessionEnd`
* ターンごとに 1 回：`UserPromptSubmit`、`Stop`、`StopFailure`、`Interrupt`
* エージェント型ループ内のすべてのツール呼び出しで：`PreToolUse` と `PostToolUse`。ただし、[`EndConversation`](https://code.claude.com/docs/ja/tools-reference#endconversation-tool-behavior) の呼び出しは両方をスキップします

![オプションの Setup から SessionStart に流れ込み、その後、UserPromptSubmit、スラッシュコマンド用の UserPromptExpansion、ネストされたエージェント型ループ（PreToolUse、PermissionRequest、PostToolUse、PostToolUseFailure、PostToolBatch、SubagentStart/Stop、TaskCreated、TaskCompleted）、Stop、StopFailure、または Interrupt を含むターンごとのループ、その後 TeammateIdle、PreCompact、PostCompact、SessionEnd が続くことを示すフック ライフサイクル図。Elicitation と ElicitationResult は MCP ツール実行内にネストされ、PermissionDenied は auto モードでの拒否のための PermissionRequest からの副分岐、WorktreeCreate、WorktreeRemove、Notification、ConfigChange、InstructionsLoaded、CwdChanged、FileChanged、DirectoryAdded はスタンドアロンの非同期イベント、PreSkillShellCommand は読み込み中のスキル内のシェル コマンドの前に実行されるスタンドアロンのブロッキング イベント、PreModelSwitch は要求されたモデル切り替えの前に実行されるスタンドアロンの逐次イベント、PostModelSwitch はセッションのモデルが変更された後に実行されるスタンドアロンの非同期イベント、MessageDisplay はアシスタントのメッセージ テキストのストリーミング中に実行される表示専用イベントとして示されています](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/hooks-lifecycle.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=49fa0aeae84cbf0bd046dae3bc4d137b)

以下の表は、各イベントがいつ発火するかをまとめています。[フック イベント](#hook-events)セクションでは、各イベントの完全な入力スキーマと決定制御オプションについて説明しています。

| イベント | 発火するタイミング |
| :- | :- |
| `SessionStart` | セッションが開始または再開されたとき |
| `Setup` | `--init-only` で Claude Code を起動するとき、または `-p` モードで `--init` または `--maintenance` を使用するとき。CI またはスクリプトでの 1 回限りの準備用 |
| `UserPromptSubmit` | プロンプトを送信するとき、Claude が処理する前。[Claude Code が独自に開始するターン](https://code.claude.com/docs/ja/hooks.md#userpromptsubmit)でも発火します |
| `UserPromptExpansion` | ユーザーが入力したコマンドがプロンプトに展開されるとき、Claude に到達する前。展開をブロックできます |
| `PreSkillShellCommand` | スキルの[挿入されたシェルコマンド](https://code.claude.com/docs/ja/skills.md#inject-dynamic-context)が実行される前。コマンドをブロックできます |
| `PreToolUse` | ツール呼び出しが実行される前。ブロックできます |
| `PermissionRequest` | ツール呼び出しが権限決定を必要とするとき |
| `PermissionDenied` | オートモードがツール呼び出しを拒否するとき、分類器の判定がない拒否を含みます。JSON `hookSpecificOutput.retry: true` を使用して、モデルが拒否されたツール呼び出しを再試行できることを伝えます。Claude Code は分類器が判定を出さなかった場合、`retry` を無視します |
| `PostToolUse` | ツール呼び出しが成功した後 |
| `PostToolUseFailure` | ツール呼び出しが失敗した後 |
| `PostToolBatch` | 並列ツール呼び出しの完全なバッチが解決した後、次のモデル呼び出しの前 |
| `Notification` | Claude Code が通知を送信するとき |
| `MessageDisplay` | アシスタントメッセージテキストが表示されている間 |
| `SubagentStart` | サブエージェントがスポーンされるとき |
| `SubagentStop` | サブエージェントが終了するとき |
| `TaskCreated` | `TaskCreate` 経由でタスクが作成されるとき |
| `TaskCompleted` | タスクが完了としてマークされるとき |
| `Stop` | Claude が応答を終了するとき |
| `StopFailure` | API エラーが原因でターンが終了するとき |
| `Interrupt` | 割り込みによってメインの会話のターンが終了するとき |
| `TeammateIdle` | [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md) のチームメイトがアイドル状態になろうとするとき |
| `InstructionsLoaded` | CLAUDE.md または `.claude/rules/*.md` ファイルがコンテキストに読み込まれるとき。セッション開始時およびセッション中にファイルが遅延読み込みされるときに発火します |
| `ConfigChange` | セッション中に設定ファイルが変更されるとき |
| `CwdChanged` | 作業ディレクトリが変更されるとき、例えば Claude が `cd` コマンドを実行するとき。direnv などのツールを使用したリアクティブな環境管理に便利です |
| `DirectoryAdded` | `/add-dir` または SDK `register_repo_root` コントロールリクエスト経由でセッション中盤に作業ディレクトリが追加されるとき |
| `FileChanged` | 監視対象ファイルがディスク上で変更されるとき。`matcher` フィールドは監視するファイル名を指定します |
| `WorktreeCreate` | `--worktree`、`isolation: "worktree"`、またはバックグラウンドセッション経由で worktree が作成されるとき。デフォルトの git 動作を置き換えます |
| `WorktreeRemove` | `WorktreeCreate` フックが作成した worktree が削除されるとき |
| `PreCompact` | コンテキスト圧縮の前 |
| `PostCompact` | コンテキスト圧縮が完了した後 |
| `PreModelSwitch` | Claude Code があなたまたはクライアントがリクエストしたモデルスイッチを適用する前。スイッチをブロックできます |
| `PostModelSwitch` | セッションのモデルが変更された後、Claude Code が独自に行う変更（セッションを再開するときのモデル復元など）を含みます |
| `Elicitation` | MCP サーバーがツール呼び出し中にユーザー入力をリクエストするとき |
| `ElicitationResult` | ユーザーが MCP エリシテーションに応答した後、レスポンスがサーバーに送り返される前 |
| `SessionEnd` | セッションが終了するとき |

### フックがどのように解決されるか

イベント、matcher、ハンドラーがどのように組み合わさるかを理解するために、`rm -rf` コマンドをブロックする次の `PreToolUse` フックを考えてみましょう。

> [tab] macOS/Linux
>
> matcher は Bash ツール呼び出しと [Monitor コマンド](#match-monitor-commands)に絞り込み、`if` 条件は `rm *` にマッチする Bash サブコマンドにさらに絞り込みます。
>
> ```json theme={null}
> {
>   "hooks": {
>     "PreToolUse": [
>       {
>         "matcher": "Bash",
>         "hooks": [
>           {
>             "type": "command",
>             "if": "Bash(rm *)",
>             "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
>             "args": []
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> このスクリプトは、コマンドに `rm -rf` が含まれている場合に呼び出しを拒否します。
>
> プロジェクト内の `.claude/hooks/block-rm.sh` に保存します:
>
> ```bash theme={null}
> #!/bin/bash
> # .claude/hooks/block-rm.sh
>
> # jq が入力を読み取れない場合はツール呼び出しを拒否します。
> # command がない場合は空文字列になるため、スクリプトは決定を行いません。
> COMMAND=$(jq -er '.tool_input.command // ""') || {
>   echo '{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Hook could not read its input"}}'
>   exit 0
> }
>
> if echo "$COMMAND" | grep -q 'rm -rf'; then
>   jq -n '{
>     hookSpecificOutput: {
>       hookEventName: "PreToolUse",
>       permissionDecision: "deny",
>       permissionDecisionReason: "Destructive command blocked by hook"
>     }
>   }'
> else
>   exit 0  # 決定なし。通常の権限フローが適用されます
> fi
> ```
>
> プロジェクト ディレクトリのシェルから、Claude Code がスクリプトを実行できるように実行権限を付与します。
>
> ```bash theme={null}
> chmod +x .claude/hooks/block-rm.sh
> ```
>
> このスクリプトは、JSON 入力を解析するこのページの他の Bash の例と同様に `jq` を使用します。試す前に `jq` をインストールし、`PATH` 上にあることを確認してください。

> [tab] Windows (PowerShell)
>
> matcher `Bash|PowerShell` は、Bash に加えて [PowerShell ツール](#powershell)も対象にします。1 つの `if` ルールで指定できるツールは 1 つだけなので、ツールごとに個別のハンドラーを用意します。
>
> * **Bash**: `rm *` にマッチするサブコマンドに絞り込みます
> * **PowerShell**: `Remove-Item *` にマッチするコマンドに絞り込みます
>
> どちらのハンドラーも `powershell.exe` を通じて同じスクリプトを実行します。
>
> ```json theme={null}
> {
>   "hooks": {
>     "PreToolUse": [
>       {
>         "matcher": "Bash|PowerShell",
>         "hooks": [
>           {
>             "type": "command",
>             "if": "Bash(rm *)",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.ps1"
>             ]
>           },
>           {
>             "type": "command",
>             "if": "PowerShell(Remove-Item *)",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.ps1"
>             ]
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> `-NoProfile` フラグは PowerShell プロファイルの読み込みをスキップしてフックをすばやく起動させ、`-ExecutionPolicy Bypass` は PowerShell がローカルのスクリプト ファイルを実行できるようにします。
>
> コマンドに次のいずれかのパターンが含まれている場合、スクリプトはその呼び出しを拒否します。
>
> * `rm -rf`
> * `Remove-Item` の後に `-Recurse` が続くもの
>
> このスクリプトをプロジェクトの `.claude/hooks/block-rm.ps1` に保存します。
>
> ```powershell theme={null}
> # .claude/hooks/block-rm.ps1
>
> # Deny the tool call if PowerShell can't read the input.
> $callInput = $null
> try { $callInput = [Console]::In.ReadToEnd() | ConvertFrom-Json -ErrorAction Stop } catch {}
> if ($null -eq $callInput) {
>   '{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Hook could not read its input"}}'
>   exit 0
> }
>
> $command = $callInput.tool_input.command
>
> if ($command -match 'rm -rf|Remove-Item.*-Recurse') {
>   @{
>     hookSpecificOutput = @{
>       hookEventName = "PreToolUse"
>       permissionDecision = "deny"
>       permissionDecisionReason = "Destructive command blocked by hook"
>     }
>   } | ConvertTo-Json
> } else {
>   exit 0  # no decision; normal permission flow applies
> }
> ```

ここで、macOS/Linux の設定に対して Claude Code が `Bash "rm -rf /tmp/build"` を実行することにしたとします。以下が起こります。

![フック解決の図：PreToolUse が発火し、matcher が Bash へのマッチをチェックし、次に if 条件が Bash(rm \*) へのマッチをチェックします。両方がマッチすると、フック コマンドが実行されて permissionDecision として deny を返すため、ツール呼び出しはブロックされ、Claude Code は処理を続行します。いずれかのチェックがマッチしない場合、フックはスキップされ、ツール呼び出しの続行が許可されます。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/hook-resolution.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=85c808178046e5d884af86cb48184932)

**1. イベントが発火**

`PreToolUse` イベントが発火します。Claude Code はツール入力を JSON として stdin のフックに送信します。

```json theme={null}
{ "tool_name": "Bash", "tool_input": { "command": "rm -rf /tmp/build" }, ... }
```

**2. matcher がチェック**

matcher `"Bash"` がツール名にマッチするため、このフック グループがアクティブになります。matcher を省略するか `"*"` を使用すると、グループはイベントのすべての出現でアクティブになります。

**3. If 条件がチェック**

`if` 条件 `"Bash(rm *)"` は `rm -rf /tmp/build` が `rm *` にマッチするサブコマンドであるためマッチし、このハンドラーが生成されます。コマンドが `npm test` だった場合、`if` チェックは失敗し、`block-rm.sh` は実行されず、プロセス生成のオーバーヘッドを回避します。`if` フィールドはオプションです。なければ、マッチしたグループ内のすべてのハンドラーが実行されます。

**4. フック ハンドラーが実行**

スクリプトは完全なコマンドを検査し、`rm -rf` を見つけるため、stdout に決定を出力します。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Destructive command blocked by hook"
  }
}
```

コマンドが安全な `rm` バリアント（`rm file.txt` など）だった場合、スクリプトは代わりに `exit 0` に到達します。出力なしの終了コード 0 は、フックが報告する決定がないことを意味するため、ツール呼び出しは通常の[権限フロー](https://code.claude.com/docs/ja/permissions.md)を通じて続行されます。フックは呼び出しを拒否できますが、沈黙を保つことは承認を意味しません。

**5. Claude Code が結果に基づいて行動**

Claude Code は JSON 決定を読み取り、ツール呼び出しをブロックし、Claude に理由を表示します。

以下の[設定](#configuration)セクションでは完全なスキーマについて説明し、各[フック イベント](#hook-events)セクションでは、コマンドが受け取る入力と返すことができる出力について説明しています。

## 設定

フックは JSON 設定ファイルで定義されます。設定には 3 つのネストレベルがあります。

1. 応答する[フック イベント](#hook-events)を選択します（`PreToolUse` や `Stop` など）
2. [matcher グループ](#matcher-patterns)を追加して、「Bash ツールの場合」のように、発火するタイミングを絞り込みます
3. マッチしたときに実行する 1 つ以上の[フック ハンドラー](#hook-handler-fields)を定義します

完全なウォークスルーと注釈付きの例については、上記の[フックがどのように解決されるか](#how-a-hook-resolves)を参照してください。

> [!NOTE]
>
> このページでは各レベルに特定の用語を使用しています。**フック イベント**はライフサイクル ポイント、**matcher グループ**はフィルター、**フック ハンドラー**はシェル コマンド、HTTP エンドポイント、MCP ツール、プロンプト、または実行されるエージェントです。「フック」単独は一般的な機能を指します。

### フック位置

フックを定義する場所によって、そのスコープが決まります。

| 位置 | スコープ | 共有可能 |
| :- | :- | :- |
| `~/.claude/settings.json` | すべてのプロジェクト | いいえ、マシンにローカル |
| `.claude/settings.json` | 単一プロジェクト | はい、リポジトリにコミット可能 |
| `.claude/settings.local.json` | 単一プロジェクト | いいえ、Claude Code が設定を保存する際に gitignore 対象になります |
| 管理ポリシー設定 | 組織全体 | はい、管理者が制御 |
| [プラグイン](https://code.claude.com/docs/ja/plugins/overview.md) `hooks/hooks.json` | プラグインが有効な場合 | はい、プラグインにバンドル |
| [スキル](https://code.claude.com/docs/ja/skills.md)のフロントマター | [スキルとエージェントのフック](#hooks-in-skills-and-agents)を参照 | はい、スキルファイルで定義 |
| [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)のフロントマター | そのサブエージェントの実行中 | はい、サブエージェントファイルで定義 |

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)は、ローカルの `~/.claude/settings.json` を読み取りません。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#permissions-and-tool-approval)では、Claude Code はオペレーターがランナーホストの `~/.claude/` に用意したフックも実行します。また、ランナーイメージの管理設定ファイルが [Claude Code が適用する管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)に含まれる場合は、そのファイル内のフックも実行します。デフォルトでは、これはサーバー管理設定も MDM で配布された Claude Code ポリシーも管理層を提供していない場合に限られます。どの設定ファイルとプラグイン、つまりどのフックがクラウドセッションに届くかについては、[セットアップから引き継がれるもの](https://code.claude.com/docs/ja/cloud-environments.md#what-carries-over-from-your-setup)を参照してください。

設定ファイル解決の詳細については、[設定](https://code.claude.com/docs/ja/settings.md)を参照してください。

設定ファイル、管理ポリシー設定、プラグインからのフックは、[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)内でも実行されます。サブエージェントがツールを呼び出すと、`PreToolUse` や `PostToolUse` などのツールイベントはメインの会話と同じ設定済みフックを発火させ、入力にはサブエージェントを識別する `agent_id` と `agent_type` の[共通入力フィールド](#common-input-fields)が含まれます。

管理者は[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で [`allowManagedHooksOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedhooksonly) を使用して、実行されるフックを制限できます。

* ユーザー、プロジェクト、ローカル、プラグインのフックはブロックされます。管理設定の `enabledPlugins` で強制的に有効化されたプラグインのフックは除外されます
* Claude Code は、[`statusLine`](https://code.claude.com/docs/ja/statusline) と [`fileSuggestion`](https://code.claude.com/docs/ja/settings-reference#filesuggestion) の設定も管理設定のものに限定します
* Claude Code は、[`command` ソース](https://code.claude.com/docs/ja/plugins/marketplace-reference#command-plugin-source)を持つプラグインも無効化します。これには管理設定の `enabledPlugins` で強制的に有効化されたプラグインも含まれます。ただし、[`disableCommandPluginSources`](https://code.claude.com/docs/ja/settings-reference#disablecommandpluginsources) が明示的に `false` に設定されている場合は除きます。`command` ソースには Claude Code v2.1.229 以降が必要です
* Claude Code は、マーケットプレイスの [`headersHelper` コマンド](https://code.claude.com/docs/ja/plugins/host-marketplace#authenticate-archive-downloads)もブロックします。ただし、[`disableCommandPluginSources`](https://code.claude.com/docs/ja/settings-reference#disablecommandpluginsources) が明示的に `false` に設定されている場合は除きます。また、管理設定自体が宣言しているマーケットプレイスは対象外です

[`allowManagedHooksOnly` の下で実行されるもの](https://code.claude.com/docs/ja/settings-reference#what-runs-under-allowmanagedhooksonly)を参照してください。

フックエントリは、設定レベル間で互いに置き換えられるのではなくマージされます。ユーザー、プロジェクト、ローカルの設定は管理フックを削除せずに独自のフックを追加します。また、[`disableAllHooks`](#disable-or-remove-hooks) 設定は、管理設定の外からは管理フックを無効化できません。

#### HTTP フックを制限する

組織がデプロイするフックを対象にするには管理設定で、その他のフックを対象にするには任意の設定ファイルで、これらの [HTTP フックの許可リスト](https://code.claude.com/docs/ja/settings-reference.md#hook-and-skill-settings)を設定します。

* `allowedHttpHookUrls`: 定義されている場合、Claude Code は URL がマージされた許可リストに一致する HTTP フックハンドラーのみを実行します
* `httpHookAllowedEnvVars`: 定義されている場合、Claude Code はそのリストにある環境変数のみをフックヘッダーに補間します

### Matcher パターン

`matcher` フィールドは、フックが発火するタイミングをフィルタリングします。matcher の評価方法は、含まれている文字に依存します。

| matcher 値 | 評価方法 |
| :- | :- |
| `"*"`、`""`、または省略 | すべてにマッチするため、フックはイベントのすべての出現で発火します |
| 文字、数字、`_`、`-`、スペース、`,`、`\|` のみ | 完全一致、または `\|` または `,` で区切られた完全一致のリスト（オプションで周囲の空白を含む） |
| その他の文字を含む | JavaScript 正規表現、アンカーなし |

次の matcher の例は完全一致の文字列を使用します。

* `Bash` は Bash ツールにマッチし、PreToolUse と PermissionRequest では [Monitor コマンド](#match-monitor-commands)にもマッチします
* `Edit|Write` と `Edit, Write` はいずれもどちらかのツールに完全にマッチします
* `code-reviewer` はそのエージェントタイプのみにマッチします

次の matcher の例は正規表現です。

* `^Notebook` は名前が `Notebook` で始まるツールにマッチします
* `mcp__memory__.*` は `memory` サーバーのすべてのツールにマッチします

正規表現パス上の matcher は JavaScript の `RegExp.prototype.test` でテストされます。これは値内のどこかでマッチすると成功します。`Edit.*` は `Edit` と `NotebookEdit` の両方にマッチします。完全文字列マッチが必要な場合は、`^Edit$` のようにパターンを `^` と `$` でラップしてください。

`FileChanged` と `StopFailure` は、文字、数字、`_`、`|` のみの狭い完全一致セットを使用します。これら 2 つのイベントの matcher にハイフン、スペース、またはカンマがあると、正規表現パスに留まり、`|` のみが代替を区切ります。後続の表で matcher サポートを持つ他のすべてのイベントは `|` または `,` を受け入れます。

`FileChanged` イベントは監視リストを構築するときにこれらのルールに従いません。[FileChanged](#filechanged)を参照してください。

各イベント タイプは異なるフィールドでマッチします。

| イベント | matcher がフィルタリングするもの | matcher 値の例 |
| :- | :- | :- |
| `PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied` | ツール名 | `Bash`、`Edit\|Write`、`mcp__.*` |
| `SessionStart` | セッションの開始方法 | `startup`、`resume`、`clear`、`compact`、`fork` |
| `Setup` | セットアップをトリガーした CLI フラグ | `init`、`maintenance` |
| `SessionEnd` | セッションが終了した理由 | `clear`、`resume`、`logout`、`prompt_input_exit`、`other` |
| `Notification` | 通知タイプ | `permission_prompt`、`idle_prompt`、`auth_success`、`auth_storage_failure`、`elicitation_dialog`、`elicitation_url_dialog`、`elicitation_complete`、`elicitation_response`、`agent_needs_input`、`agent_completed`、`quota_auto_resume_fired`、`quota_auto_resume_stale`、`quota_auto_resume_disabled`、`plugin_notification` |
| `SubagentStart` | エージェント タイプ | `general-purpose`、`Explore`、`Plan`、カスタム エージェント名、またはプラグイン スコープ付き名前（`^my-plugin:reviewer$` など） |
| `PreCompact`、`PostCompact` | コンテキスト圧縮をトリガーしたもの | `manual`、`auto` |
| `PreModelSwitch`、`PostModelSwitch` | セッションの切り替え先モデルの正規名（[PreModelSwitch](#premodelswitch) で説明） | `claude-opus-5`、`claude-opus-4-6\|claude-opus-5`、`.*opus.*` |
| `SubagentStop` | エージェント タイプ | `SubagentStart` と同じ値 |
| `ConfigChange` | 設定ソース | `user_settings`、`project_settings`、`local_settings`、`policy_settings`、`skills` |
| `CwdChanged` | matcher サポートなし | すべての出現で常に発火 |
| `DirectoryAdded` | ディレクトリが追加された方法 | `slash_command`、`register_repo_root` |
| `FileChanged` | 監視するリテラル ファイル名（[FileChanged](#filechanged)を参照） | `.envrc\|.env` |
| `StopFailure` | エラー タイプ | `rate_limit`、`authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error`、`unknown` |
| `Interrupt` | 割り込みのソース | `user`、`session`、`system` |
| `InstructionsLoaded` | ロード理由 | `session_start`、`nested_traversal`、`path_glob_match`、`include`、`compact` |
| `UserPromptExpansion` | コマンド名 | スキルまたはコマンド名 |
| `PreSkillShellCommand` | コマンドを実行するツール | `Bash`、`PowerShell` |
| `Elicitation` | MCP サーバー名 | 設定された MCP サーバー名 |
| `ElicitationResult` | MCP サーバー名 | `Elicitation` と同じ値 |
| `UserPromptSubmit`、`PostToolBatch`、`Stop`、`TeammateIdle`、`TaskCreated`、`TaskCompleted`、`WorktreeCreate`、`WorktreeRemove`、`MessageDisplay` | matcher サポートなし | すべての出現で常に発火 |

クラウドの認証情報の読み込みに失敗したときに `StopFailure` フックを実行するには、エラー タイプ `cloud_credential_error` にマッチさせます。このエラー タイプには Claude Code v2.1.267 以降が必要です。Azure の認証情報の場合は v2.1.317 以降が必要です。

ほとんどのイベントでは、Claude Code は、フックに stdin で送信する [JSON 入力](#hook-input-and-output)のフィールドに対して matcher を評価します。ツール イベントの場合、そのフィールドは `tool_name` です。`PreModelSwitch` と `PostModelSwitch` では、[PreModelSwitch](#premodelswitch) で説明しているとおり、Claude Code は `to_model` フィールドから導出した正規名に対して matcher を評価します。各[フック イベント](#hook-events)セクションでは、そのイベントの matcher 値と入力スキーマをリストしています。

この例は、Claude がファイルを書き込むまたは編集するときにのみ linting スクリプトを実行します。

```json theme={null}
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/lint-check.sh"
          }
        ]
      }
    ]
  }
}
```

matcher をサポートしないイベントに `matcher` フィールドを追加すると、サイレントに無視されます。

ツール イベントの場合、個別のフック ハンドラーで [`if` フィールド](#common-fields)を設定することで、より狭くフィルタリングできます。`if` は[権限ルール構文](https://code.claude.com/docs/ja/permissions.md)を使用してツール名と引数を一緒にマッチするため、`"Bash(git *)"` は `git *` に一致する Bash 入力のサブコマンドのいずれかに対して実行され、`"Edit(*.ts)"` は TypeScript ファイルのみに対して実行されます。

#### MCP ツールをマッチ

[MCP](https://code.claude.com/docs/ja/mcp.md) サーバー ツールは `PreToolUse` などのツール イベントで通常のツールとして表示されるため、他のツール名と同じ方法でマッチできます。

MCP ツールは `mcp__<server>__<tool>` という命名パターンに従います。例えば、

* `mcp__memory__create_entities`: Memory サーバーの create entities ツール
* `mcp__filesystem__read_file`: Filesystem サーバーの read file ツール
* `mcp__github__search_repositories`: GitHub サーバーの search ツール

サーバーのすべてのツールをマッチするには、サーバー プレフィックスに `.*` を追加します。`.*` は必須です。`mcp__memory` や `mcp__brave-search` のような matcher は完全一致文字のみを含むため、完全一致として比較され、どのツールにもマッチしません。

* `mcp__memory__.*` は `memory` サーバーのすべてのツールにマッチ
* `mcp__brave-search__.*` は名前にハイフンを含むサーバーのすべてのツールにマッチ
* `mcp__.*__write.*` は任意のサーバーの、名前が `write` で始まるツールにマッチ

[プラグイン バンドル MCP サーバー](https://code.claude.com/docs/ja/mcp.md#plugin-provided-mcp-servers)からのツールは、プラグイン名を含むスコープ付きサーバー セグメントを使用します。`mcp__plugin_<plugin-name>_<server-name>__<tool>`。ベア サーバー キーに対して記述された matcher は、これらのツールに対して発火しません。`db` キーの下でサーバーをバンドルする `my-plugin` という名前のプラグインの場合、`query` ツールは `mcp__plugin_my-plugin_db__query` として表示されるため、そのサーバーのすべてのツールの matcher は `mcp__plugin_my-plugin_db__.*` です。ハンドラーの [`if` フィールド](#common-fields)で同じスコープ付きツール名を使用します。スコープ付き名がどのように構築されるかについては、[プラグイン提供 MCP サーバー](https://code.claude.com/docs/ja/mcp.md#plugin-provided-mcp-servers)を参照してください。

この例は、すべてのメモリ サーバー操作をログに記録し、任意の MCP サーバーからの書き込み操作を検証します。

```json theme={null}
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__memory__.*",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Memory operation initiated' >> ~/mcp-operations.log"
          }
        ]
      },
      {
        "matcher": "mcp__.*__write.*",
        "hooks": [
          {
            "type": "command",
            "command": "/home/user/scripts/validate-mcp-write.py"
          }
        ]
      }
    ]
  }
}
```

#### Monitor コマンドをマッチ

`Bash` matcher を持つ [`PreToolUse`](#pretooluse) または [`PermissionRequest`](#permissionrequest) フックは、Claude が [Monitor ツール](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool)で開始するシェルコマンドに対しても実行されますが、その `allow` と [`updatedInput`](#pretooluse-decision-control) はそれらのコマンドには効果がありません。Claude Code v2.1.314 以降が必要です。`Bash|PowerShell`、`^Bash$`、`Bash.*` などの matcher も `Bash` matcher です。`Bash` matcher を持つフックは [WebSocket 監視](https://code.claude.com/docs/ja/tools-reference.md#websocket-source)では実行されず、`Bash` matcher を持つ `PostToolUse` フックは Monitor では実行されません。

Monitor コマンドに対して実行されるフックは、そのコマンドを拒否したり、Claude Code にそのコマンドについてユーザーへ確認させたりできます。コマンドを許可または書き換えるには、`Bash` matcher から Monitor を含む matcher に切り替えます。

| Matcher | [`if`](#common-fields) で指定するツール | フックが受け取るもの | `allow` と `updatedInput` |
| :- | :- | :- | :- |
| `Bash\|Monitor` や `.*` など Monitor を含む、または省略 | `Monitor(tail *)` のような Monitor、または `if` フィールドなし | Monitor 呼び出し自体の入力 | 適用される |
| Monitor を含む、または省略 | Bash | Monitor 呼び出し自体の入力 | 効果なし |
| Monitor を含まない `Bash` matcher | `Bash(tail *)` のような Bash、または `if` フィールドなし | Bash 呼び出し | 効果なし |
| Monitor を含まない `Bash` matcher | Monitor | フックは実行されない | 該当なし |

`Monitor(tail *)` 条件は [Bash コマンドのマッチング](#bash-if-matching)に従います。

### フック ハンドラー フィールド

内側の `hooks` 配列の各オブジェクトはフック ハンドラーです。matcher がマッチしたときに実行されるシェル コマンド、HTTP エンドポイント、MCP ツール、LLM プロンプト、またはエージェントです。5 つのタイプがあります。

* **[コマンド フック](#command-hook-fields)** （`type: "command"`）: シェル コマンドを実行します。スクリプトはイベントの [JSON 入力](#hook-input-and-output)を stdin で受け取り、終了コードと stdout を通じて結果を通信します。
* **[HTTP フック](#http-hook-fields)** （`type: "http"`）: イベントの JSON 入力を HTTP POST リクエストとして URL に送信します。エンドポイントは、コマンド フックと同じ [JSON 出力形式](#json-output)を使用して、レスポンス本体を通じて結果を通信します。
* **[MCP ツール フック](#mcp-tool-hook-fields)** （`type: "mcp_tool"`）: 設定済みの [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)上のツールを呼び出します。
* **[プロンプト フック](#prompt-and-agent-hook-fields)** （`type: "prompt"`）: Claude モデルにプロンプトを送信して、単一ターンの評価を行います。モデルは決定を JSON として返します。[プロンプト ベースのフック](#prompt-based-hooks)を参照してください。
* **[エージェント フック](#prompt-and-agent-hook-fields)** （`type: "agent"`）: Read、Grep、Glob などのツールを使用して条件を検証してから決定を返すことができるサブエージェントを生成します。エージェント フックは実験的であり、変更される可能性があります。[エージェント ベースのフック](#agent-based-hooks)を参照してください。

イベントが発火すると、マッチしたフックは並列で実行されます。そのうち 12 個を超えるフックがプロンプトフックまたはエージェントフックである場合、それらのうち 12 個が同時に実行され、残りは実行中のフックが終了するにつれて開始されます。待機中の各フックの [`timeout`](#common-fields) は、そのフックが開始した時点からカウントされます。

同じハンドラーを複数の設定ファイルで定義した場合、実行は 1 回だけです。プラグインまたはスキルが持つ同じハンドラーのコピーは別個のものとして扱われます。

ハンドラーは Claude Code の環境を持つ現在のディレクトリで実行されます。現在のディレクトリが存在しなくなった場合（たとえば、別のシェルがセッション中に削除した worktree や一時ディレクトリなど）、Claude Code は次のうち最初に存在するディレクトリからコマンドフックを実行します。セッションを開始したディレクトリ、プロジェクトルート、ホームディレクトリ、またはシステムの一時ディレクトリです。Claude Code は、フォールバック先のディレクトリ名を含む警告を[デバッグログ](#debug-hooks)に記録します。デスクトップアプリから開始する worktree セッションについては、[worktree がメインのチェックアウトと共有するもの](https://code.claude.com/docs/ja/worktrees.md#what-worktrees-share-with-the-main-checkout)を参照してください。

`$CLAUDE_CODE_REMOTE` 環境変数はリモート Web 環境で `"true"` に設定され、ローカル CLI では設定されません。Claude Code v2.1.199 以降では、ローカルセッションにアクティブな Remote Control 接続がある間、[`$CLAUDE_CODE_BRIDGE_SESSION_ID`](https://code.claude.com/docs/ja/env-vars) が [Remote Control](https://code.claude.com/docs/ja/remote-control.md) のセッション ID に設定されます。

#### 共通フィールド

これらのフィールドはすべてのフック タイプに適用されます。

| フィールド | 必須 | 説明 |
| :- | :- | :- |
| `type` | はい | `"command"`、`"http"`、`"mcp_tool"`、`"prompt"`、または `"agent"` |
| `if` | いいえ | このフックが実行されるタイミングをフィルタリングする[権限ルール構文](https://code.claude.com/docs/ja/permissions.md#permission-rule-syntax)（`"Bash(git *)"` や `"Edit(*.ts)"` など）。[パターンを受け付けるツール](https://code.claude.com/docs/ja/hooks-guide.md#filter-by-tool-name-and-arguments-with-the-if-field)を参照してください。Bash パターンがサブコマンド、`$()`、バッククォートに対してどのように評価されるかについては、[Bash マッチング テーブル](#bash-if-matching)を参照してください。`PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied`、`PreSkillShellCommand` でのみ評価されます。他のイベントでは、`if` が設定されたフックは実行されません |
| `timeout` | いいえ | キャンセルまでの秒数。デフォルト値と非同期フックについては、[タイムアウト](#timeouts)を参照してください |
| `statusMessage` | いいえ | フックの実行中に表示されるカスタム スピナー メッセージ |
| `once` | いいえ | `true` の場合、Claude Code は最初の実行が成功した後にフックを削除します。失敗した実行、終了コード 2 でブロックした実行、またはタイムアウトした実行ではフックがそのまま残るため、次にマッチするイベントで再び実行されます。[スキルのフロントマター](#hooks-in-skills-and-agents)で宣言されたフックでのみ有効です。設定ファイルとエージェントのフロントマターでは無視されます |

`if` フィールドは正確に 1 つの権限ルールを保持します。ルールを組み合わせるための `&&`、`||`、またはリスト構文はありません。複数の条件を適用するには、各条件に対して個別のフック ハンドラーを定義します。

ファイルツールの `if` 条件では、`"Edit(src/**)"` のような `dir/**` パターンは、作業ディレクトリ内の `src` ディレクトリとその配下のファイルにのみマッチします。任意の深さにある `src` という名前のディレクトリにマッチさせるには、`"Edit(**/src/**)"` と記述します。

#### `if` パターンが Bash コマンドにマッチする仕組み

[`if` フィールド](#common-fields)の Bash パターンの場合、フック コマンドが実行されるかどうかは、パターンの形状と Claude が呼び出している Bash コマンドに依存します。先頭の `VAR=value` 割り当ては、マッチング前に削除されます。

| `if` パターン | Bash コマンド | フックが実行されるか | 理由 |
| :- | :- | :- | :- |
| `Bash(git *)` | `FOO=bar git push` | はい | 先頭の割り当ては削除されます。`git push` がマッチします |
| `Bash(git *)` | `npm test && git push` | はい | 各サブコマンドがチェックされます。`git push` がマッチします |
| `Bash(rm *)` | `echo $(rm -rf /)` | はい | `$()` とバッククォート内のコマンドがチェックされます。`rm -rf /` がマッチします |
| `Bash(rm *)` | `echo $(date)` | いいえ | サブコマンドが `rm *` にマッチしません |
| `Bash(git push *)` | `echo $(date)` | はい | コマンド名以上を指定するパターンは、`$()`、バッククォート、または `$VAR` でとにかくフックを実行します |

Claude Code が Bash 入力をサブコマンドに分割できない場合、パターンを適用せずにフックを実行します。`if` フィルターはベストエフォートであるため、許可または拒否を強制するには、フックではなく[権限システム](https://code.claude.com/docs/ja/permissions.md)を使用してください。

#### コマンド フック フィールド

[共通フィールド](#common-fields)に加えて、コマンド フックはこれらのフィールドを受け入れます。

| フィールド | 必須 | 説明 |
| :- | :- | :- |
| `command` | はい | 実行するシェル コマンド。`args` を使用する場合、直接生成する実行可能ファイル。[Exec フォームとシェル フォーム](#exec-form-and-shell-form)を参照してください |
| `args` | いいえ | 引数リスト。存在する場合、`command` は実行可能ファイルとして解決され、`args` を引数ベクトルとして直接生成されます。シェルは関与しません。[Exec フォームとシェル フォーム](#exec-form-and-shell-form)を参照してください |
| `async` | いいえ | `true` の場合、ブロックせずにバックグラウンドで実行されます。[`Interrupt`](#interrupt) では無視されます。[バックグラウンドでフックを実行](#run-hooks-in-the-background)を参照してください |
| `asyncRewake` | いいえ | `true` の場合、バックグラウンドで実行され、終了コード 2 で Claude を起動します。フックの stderr、または stderr が空の場合は stdout が [システムリマインダー](https://code.claude.com/docs/ja/glossary.md#system-reminder)として Claude に表示されるため、Claude は長時間実行されるバックグラウンドの失敗に対応できます。`Interrupt` では無視されます |
| `shell` | いいえ | このフックに使用するシェル。値 `"bash"` は、Windows では Git Bash で、macOS と Linux では `sh` でコマンドを実行し、`"powershell"` は PowerShell で実行します。デフォルトは `"bash"` で、Git Bash がインストールされていない Windows では `"powershell"` です。フックは PowerShell を直接生成するため、`CLAUDE_CODE_USE_POWERSHELL_TOOL` は不要です。`args` が設定されている場合は無視されます |
| `onFailure` | いいえ | フックが失敗したときに、フックをトリガーしたアクションを続行するかどうか。`"continue"` または `"block"`。`"block"` の場合と、このフィールドを未設定のままにした場合については、[フックが失敗したときにアクションをブロックする](#block-the-action-when-a-hook-fails)を参照してください。Claude Code v2.1.295 以降が必要です |

##### Exec フォームとシェル フォーム

コマンド フックは `args` が設定されている場合は exec フォームで実行され、`args` が省略されている場合はシェル フォームで実行されます。フックが[パス プレースホルダー](#reference-scripts-by-path)を参照する場合は常に `args` を設定してください。各要素は引用符なしで 1 つの引数として渡されるためです。パイプや `&&` などのシェル機能が必要な場合、またはどちらの懸念も当てはまらない場合は `args` を省略してください。

**Exec フォーム**は `args` が存在する場合に実行されます。Claude Code は `command` を `PATH` 上の実行可能ファイルとして解決し、`args` を引数ベクトルとして直接生成します。シェルがないため、各 `args` 要素は記述されたとおりに正確に 1 つの引数であり、`${CLAUDE_PLUGIN_ROOT}` などのパス プレースホルダーは `command` と各 `args` 要素にプレーン文字列として置換されます。

**シェル フォーム**は `args` が存在しない場合に実行されます。`command` 文字列はシェルに渡されます。macOS と Linux では `sh -c`、Windows では Git Bash、または Git Bash がインストールされていない場合は PowerShell。`shell` フィールドを設定して明示的に選択します。シェルは文字列をトークン化し、変数を展開し、パイプ、`&&`、リダイレクト、グロブを解釈します。

> [!NOTE]
>
> Windows では、exec フォームは `command` が `.exe` などの実際の実行可能ファイルに解決されることが必要です。npm、npx、eslint、およびその他のツールが `node_modules/.bin` にインストールする `.cmd` と `.bat` シムは実行可能ファイルではなく、シェルなしで生成することはできません。exec フォームでそれらを実行するには、基になるスクリプトを `node` で直接呼び出します。例えば `"command": "node", "args": ["${CLAUDE_PLUGIN_ROOT}/node_modules/eslint/bin/eslint.js"]`。`node` プラス スクリプト パス パターンは、`node.exe` が実際のバイナリであるため、すべてのプラットフォームで機能します。`.cmd` または `.bat` シムを名前で実行するには、シェル フォームを使用します。

この例は、プラグインにバンドルされた Node スクリプトを実行します。Exec フォームは解決されたスクリプト パスを引用符なしで 1 つの引数として渡します。

```json theme={null}
{
  "type": "command",
  "command": "node",
  "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/format.js", "--fix"]
}
```

同等のシェル フォームは、スペースまたは特殊文字を含むパスを処理するために引用符が必要です。

```json theme={null}
{
  "type": "command",
  "command": "node \"${CLAUDE_PLUGIN_ROOT}\"/scripts/format.js --fix"
}
```

Exec フォームとシェル フォームは同じ[パス プレースホルダー](#reference-scripts-by-path)をサポートします。どちらのフォームでも、スクリプトは `CLAUDE_PROJECT_DIR` 環境変数を読み取ることができます。プラグインのフック スクリプトは、`CLAUDE_PLUGIN_ROOT` 変数と `CLAUDE_PLUGIN_DATA` 変数も読み取ることができます。

プラグイン フックは追加で [`${user_config.*}`](https://code.claude.com/docs/ja/plugins/manifest-reference#user-configuration) 値を置換します。exec フォームのみ: 値は `command` と各 `args` 要素にプレーン文字列として置換されるため、シェルは再解析しません。

`command` が `${user_config.*}` を参照するシェル フォームのプラグイン フックは、実行される代わりに[エラー](https://code.claude.com/docs/ja/errors.md#plugin-command-references-user-config)で失敗します。シェル フォーム フックからオプション値を使用するには、`$CLAUDE_PLUGIN_OPTION_<KEY>` 環境変数（`webhook_url` オプションの場合は `$CLAUDE_PLUGIN_OPTION_WEBHOOK_URL` など）を読み取るか、`args` を設定してフックを exec フォームに切り替えます。v2.1.207 より前では、シェル フォーム プラグイン フック コマンドも `${user_config.*}` を置換していました。

> [!NOTE]
>
> Exec フォームでは、`command` は実行可能ファイル名またはパスのみです。`args` とともに使用される `command` がパス区切り文字を含まないベア名で、かつ空白を含む場合、生成が失敗するため Claude Code は警告をログに記録します。`node script.js` という名前の実行可能ファイルは存在しないためです。余分なトークンを `args` に移動してください。`C:\Program Files\nodejs\node.exe` などのスペースを含む絶対パスは、単一の有効な実行可能ファイルであり、警告をトリガーしません。

#### HTTP フック フィールド

[共通フィールド](#common-fields)に加えて、HTTP フックはこれらのフィールドを受け入れます。

| フィールド | 必須 | 説明 |
| :- | :- | :- |
| `url` | はい | POST リクエストを送信する URL。[Bash サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)がオンの場合は、URL のホストを [`sandbox.network.allowedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains) に追加してください |
| `headers` | いいえ | キー値ペアとしての追加 HTTP ヘッダー。値は `$VAR_NAME` または `${VAR_NAME}` 構文を使用した環境変数補間をサポートします。`allowedEnvVars` にリストされている変数のみが解決されます |
| `allowedEnvVars` | いいえ | ヘッダー値に補間される可能性のある環境変数名のリスト。リストされていない変数への参照は空の文字列に置き換えられます。環境変数補間が機能するために必須 |
| `onFailure` | いいえ | フックが失敗したときに、フックをトリガーしたアクションを続行するかどうか。`"continue"` または `"block"`。`"block"` の場合と、このフィールドを未設定のままにした場合については、[フックが失敗したときにアクションをブロックする](#block-the-action-when-a-hook-fails)を参照してください。Claude Code v2.1.295 以降が必要です |

Claude Code はフックの [JSON 入力](#hook-input-and-output)を `Content-Type: application/json` の POST リクエスト本体として送信します。レスポンス本体はコマンド フックと同じ [JSON 出力形式](#json-output)を使用します。

エラー処理はコマンド フックと異なります。[HTTP レスポンスの処理](#http-response-handling)を参照してください。

この例は、Bash ツールの各 `PreToolUse` イベントをコマンドをチェックするサービスに送信し、`MY_TOKEN` 環境変数からのトークンで認証します。

```json theme={null}
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "http",
            "url": "https://hooks.example.com/pre-tool-use",
            "timeout": 30,
            "headers": {
              "Authorization": "Bearer $MY_TOKEN"
            },
            "allowedEnvVars": ["MY_TOKEN"]
          }
        ]
      }
    ]
  }
}
```

#### MCP ツール フック フィールド

[共通フィールド](#common-fields)に加えて、MCP ツール フックはこれらのフィールドを受け入れます。

| フィールド | 必須 | 説明 |
| :- | :- | :- |
| `server` | はい | 設定された MCP サーバーの名前。[プラグイン バンドル サーバー](https://code.claude.com/docs/ja/mcp.md#plugin-provided-mcp-servers)の場合、これはスコープ付き名前 `plugin:<plugin-name>:<server-name>`（例：`plugin:my-plugin:db`）であり、ベア サーバー キーではありません |
| `tool` | はい | そのサーバー上で呼び出すツールの名前 |
| `input` | いいえ | ツールに渡される引数。文字列値は、フックの [JSON 入力](#hook-input-and-output)から `${path}` 置換をサポートします（例：`"${tool_input.file_path}"`） |
| `onFailure` | いいえ | `"continue"` または `"block"`。[フックが失敗したときにアクションをブロックする](#block-the-action-when-a-hook-fails)を参照してください |

この例は、各 Write または Edit ツール呼び出しの後、`my_server` MCP サーバー上の `security_scan` ツールを呼び出し、編集されたファイルのパスを渡します。

```json theme={null}
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "mcp_tool",
            "server": "my_server",
            "tool": "security_scan",
            "input": { "file_path": "${tool_input.file_path}" }
          }
        ]
      }
    ]
  }
}
```

##### ツールの結果の読み取り方

アクションをブロックする、または [Claude にコンテキストを追加する](#add-context-for-claude)には、[JSON 出力](#json-output)オブジェクトのみを含む単一のテキストコンテンツ項目を MCP ツールが返すようにします。

ツールが `isError: true` を返した場合、フックは非ブロッキングエラーを生成し、実行は続行されます。代わりにアクションをブロックするには、[`onFailure: "block"`](#block-the-action-when-a-hook-fails) を設定します。

フックのエラーに次のいずれかのメッセージが含まれている場合、Claude Code はツールの応答を読み取れなかったため、フックは判定を返していません。

```text theme={null}
MCP tool "security_scan" on server "my_server" gave no answer that could be read, because a message from the server was too large, so this hook gave no verdict. If this keeps happening, the tool must send a smaller answer.
MCP tool "security_scan" on server "my_server" answered without its text, which happens when a result is too large, so this hook gave no verdict. If this keeps happening, the tool must send a smaller answer.
```

`PreToolUse` では、Claude Code はフックがチェックしていたツール呼び出しを拒否します。`UserPromptSubmit`、`PostToolUse`、`Stop` などの他のイベントでは、このエラーは[非ブロッキング](#exit-code-output)です。

このエラーが繰り返し表示される場合は、ツールから返すデータを減らすか、応答が小さくなるようにフックの [`tool` または `input`](#mcp-tool-hook-fields) を変更してください。

##### サーバーがまだ接続中の場合

`PreToolUse` や `Stop` など、フックが結果をブロックまたは変更できるイベントでは、Claude Code は接続中のサーバーを待ってからツールを呼び出します。待機時間は最大で [`MCP_TIMEOUT`](https://code.claude.com/docs/ja/env-vars) までで、フック自体の [`timeout`](#common-fields) の範囲内です。`Notification` や `SessionEnd` などの観察用イベントでは待機しません。

[`cached` ステータス](https://code.claude.com/docs/ja/mcp#server-status-detail)を表示しているサーバーは、フックがそのツールを呼び出したときに接続します。その時点でサーバーが接続されていない場合、フックは[失敗](#block-the-action-when-a-hook-fails)します。フックが OAuth フローを開始することはないため、先に [`/mcp` からサーバーを認証](https://code.claude.com/docs/ja/mcp#authenticate-with-remote-mcp-servers)してください。

##### MCP サーバーが利用可能になる前に発火するイベント

起動時の `SessionStart`（`--continue` や `--resume` の場合を含む）とすべての `Setup` イベントは、セッションの MCP サーバーがフックから利用可能になる前に発火します。Claude Code はツールを呼び出さずにこれらの `mcp_tool` フックをスキップし、[デバッグログ](#debug-hooks)には `mcp_tool hooks are not available for the 'SessionStart' hook event (no MCP client context)`、または `Setup` を示す同じメッセージが記録されます。`/clear` やコンテキスト圧縮の後など、セッションの後半で `SessionStart` が再び発火した場合は、その `mcp_tool` フックが実行されます。セッションが起動時に必要とするものについては、代わりに `SessionStart` で `type: "command"` フックを使用してください。

#### プロンプト フックとエージェント フック フィールド

[共通フィールド](#common-fields)に加えて、プロンプト フックとエージェント フックはこれらのフィールドを受け入れます。

| フィールド | 必須 | 説明 |
| :- | :- | :- |
| `prompt` | はい | モデルに送信するプロンプト テキスト。フック入力 JSON のプレースホルダーとして `$ARGUMENTS` を使用します。バックスラッシュでエスケープしてリテラル テキストを含めます。`\$1.00` は `$1.00` としてレンダリングされます |
| `model` | いいえ | 評価に使用するモデル。デフォルトは、Claude Code が[バックグラウンド機能](https://code.claude.com/docs/ja/model-config.md#environment-variables)に使用するモデル |

### パスでフック スクリプトを参照

フックが実行されるときの作業ディレクトリに関係なく、プロジェクトまたはプラグイン ルートを基準にしてフック スクリプトを参照するには、これらのプレースホルダーを使用します。

* `${CLAUDE_PROJECT_DIR}`: セッションを開始したディレクトリ。[`--worktree` フラグ](https://code.claude.com/docs/ja/worktrees#start-claude-in-a-worktree)で開始した場合は worktree になります。Claude Code はこの変数を [stdio MCP サーバー](https://code.claude.com/docs/ja/mcp.md#option-3-add-a-local-stdio-server)とプラグイン LSP サーバーの環境にも設定します。v2.1.345 以降では、[`/cd`](https://code.claude.com/docs/ja/permissions#move-the-session-to-another-directory) を実行した後、新しいディレクトリの設定でのみ定義されたコマンドフックには、そのディレクトリが渡されます。
* `${CLAUDE_PLUGIN_ROOT}`: プラグインのインストールディレクトリ。[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)にバンドルされたスクリプト用です。更新時にこのパスがどう扱われるかについては、[プラグインの環境変数](https://code.claude.com/docs/ja/plugins/manifest-reference.md#environment-variables)を参照してください。
* `${CLAUDE_PLUGIN_DATA}`: プラグインの[永続データディレクトリ](https://code.claude.com/docs/ja/plugins/components.md#path-variables-and-persistent-data)。プラグインの更新後も保持すべき依存関係と状態用です。

> [!NOTE]
>
> **worktree の場合は異なります。** セッション中に Claude が [worktree](https://code.claude.com/docs/ja/worktrees.md) に入った場合、Claude Code は `${CLAUDE_PROJECT_DIR}` を元の場所のまま維持し、worktree のパスは別の方法でフックに渡します。
>
> * **`${CLAUDE_PROJECT_DIR}` は変わらない**: セッションを開始したディレクトリを引き続き指すため、`${CLAUDE_PROJECT_DIR}/.claude/hooks/check-style.sh` のようなコマンドは、引き続きそこにあるスクリプトを実行します。
> * **`cwd` は Claude に追従する**: フックの[入力 JSON](#common-input-fields) の `cwd` フィールドは、Claude が worktree に入った後はその worktree のルートになり、Claude が `cd` を実行した後は新しいディレクトリになります。Claude がどのディレクトリで作業しているかをフックが知る必要がある場合は、このフィールドを読み取ってください。
>
> デスクトップアプリから開始する worktree セッションで `${CLAUDE_PROJECT_DIR}` がどこを指すかについては、[worktree がメインのチェックアウトと共有するもの](https://code.claude.com/docs/ja/worktrees.md#what-worktrees-share-with-the-main-checkout)を参照してください。

パス プレースホルダーを参照するフックには [exec フォーム](#exec-form-and-shell-form)を優先してください。シェル フォームでは、各プレースホルダーをダブル クォートで囲みます。

> [tab] プロジェクト スクリプト
>
> この例は `${CLAUDE_PROJECT_DIR}` を使用して、Write または Edit ツール呼び出しの後、プロジェクトの `.claude/hooks/` ディレクトリからスタイル チェッカーを実行します。
>
> ```json theme={null}
> {
>   "hooks": {
>     "PostToolUse": [
>       {
>         "matcher": "Write|Edit",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/check-style.sh",
>             "args": []
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

> [tab] プラグイン スクリプト
>
> `hooks/hooks.json` でプラグイン フックを定義し、オプションのトップレベル `description` フィールドを使用します。プラグインが有効な場合、そのフックはユーザーおよびプロジェクト フックとマージされます。
>
> この例は、プラグインにバンドルされたフォーマット スクリプトを実行します。
>
> ```json theme={null}
> {
>   "description": "Automatic code formatting",
>   "hooks": {
>     "PostToolUse": [
>       {
>         "matcher": "Write|Edit",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "${CLAUDE_PLUGIN_ROOT}/scripts/format.sh",
>             "args": [],
>             "timeout": 30
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> プラグイン フックの作成の詳細については、[プラグイン コンポーネント リファレンス](https://code.claude.com/docs/ja/plugins/components.md#hooks)を参照してください。

### スキルとエージェントのフック

設定ファイルとプラグインに加えて、フックは[スキル](https://code.claude.com/docs/ja/skills.md)と[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)でフロントマターを使用して直接定義できます。設定形式は設定ベースのフックと同じです。Claude Code がこれらを登録しておく期間は、コンポーネントによって異なります。

* **サブエージェントのフック**: Claude Code は、そのサブエージェントの実行中にのみこれらを実行し、サブエージェントが終了すると削除します。ここでの `Stop` フックは、Claude Code によって `SubagentStop` に変換されます。これはサブエージェントが完了したときに発火するイベントです。
* **スキルのフック**: ユーザーまたは Claude がスキルを呼び出すまでは実行されません。終了したとき、または `/clear` や `/resume` などのコマンドで会話を離れたときに削除されます。それより早く削除するには、[`once`](#common-fields) を参照してください。

このスキルは、`Bash` にマッチしてセキュリティ検証スクリプトを実行する `PreToolUse` フックを定義します。

```yaml theme={null}
---
name: secure-operations
description: Perform operations with security checks
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: '"${CLAUDE_PROJECT_DIR}"/scripts/security-check.sh'
---
```

サブエージェントは YAML フロントマターで同じ形式を使用します。

プロジェクトスキルのフロントマターのフックは、[設定ファイルのフックと同じワークスペース信頼ルール](#workspace-trust)に従います。そのため、信頼していないフォルダーでも `-p` のもとで実行できます。

プロジェクトサブエージェントのフロントマターのフックは、エージェントファイルの取得元フォルダーについて[ワークスペース信頼ダイアログ](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)を承認した後にのみ実行されます。`-p` セッションは承認したことになりません。[フォルダーを信頼する前に実行されるもの](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder)ではこれを設定ファイルのルールと比較しており、サブエージェントのページには[どのスコープが対象外か](https://code.claude.com/docs/ja/sub-agents.md#hooks-in-subagent-frontmatter)が記載されています。

#### スキルのフックの制限

ユーザーまたは Claude がスキルを呼び出した後にスキルのフロントマターのフックが発火しない場合は、そのセッションで [`/hooks`](#the-%2Fhooks-menu) を実行します。それらのフックが一覧に表示される場合は、[フックが発火しない](https://code.claude.com/docs/ja/hooks-guide.md#hook-not-firing)を参照してください。いずれも表示されない場合、スキルがプラグイン専用ロックの対象になっているか、フックの上限を超えている可能性があり、そのスキルはフロントマターのフックを一切使わずに実行されます。それぞれのケースを確認してください。

* **プラグイン限定ロック**: 組織に所属している場合、管理者は [`strictPluginOnlyCustomization`](https://code.claude.com/docs/ja/settings-reference#strictpluginonlycustomization-hooks) 管理設定を使用して、フックをプラグインと管理設定に限定するロックをかけることができます。このロックの下でスキルのフロントマターのフックが維持されるのは、そのスキルがプラグインスキル、[バンドルスキル](https://code.claude.com/docs/ja/skills.md#bundled-skills)、または[管理設定ディレクトリ](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)内のスキルである場合に限られます。ユーザー自身の設定ファイル内のフックも実行されません。
  * **確認方法**: Claude Code セッションで `/status` と入力します。[`Setting sources` 行](https://code.claude.com/docs/ja/settings#check-what-your-organization-enforces)に `Enterprise managed settings` が含まれている場合は、`strictPluginOnlyCustomization` がフックをロックしているかどうかを管理者に確認してください。
  * **対処法**: プラグインスキルはフロントマターのフックを維持するため、スキルを[プラグイン](https://code.claude.com/docs/ja/plugins/create.md#convert-an-existing-claude-setup)に移動します。そのプラグインを[マーケットプレイス](https://code.claude.com/docs/ja/plugins/create-marketplace.md#create-a-marketplace)に登録し、そこからインストールします。Claude Code が [`is blocked by enterprise policy`](https://code.claude.com/docs/ja/plugins/troubleshooting#marketplace-source-is-blocked-by-enterprise-policy) でマーケットプレイスを拒否する場合は、そのマーケットプレイスを許可するよう管理者に依頼してください。
* **フックの上限**: Claude Code v2.1.304 以降では、スキルのソースごとにセッション単位の上限があります。プロジェクト、個人のスキルフォルダー、各プラグインは、それぞれ別のソースとして数えられます。1 つのソースのスキルが登録できるフックは最大 1,024 個です。それらのフックの matcher の合計は最大 16,384 文字です。配下に複数のフックを持つ matcher は、フックごとに 1 回ずつ数えられます。
  * **確認**: デバッグログを有効にして、フックが発火しなかったセッションを再現します。
    1. シェルから `claude --debug` で新しいセッションを開始します。Desktop アプリでは、代わりに新しいローカルセッションで最初に [`/debug`](https://code.claude.com/docs/ja/commands#all-commands) と入力します。
    2. Claude が呼び出したものも含め、同じスキルを同じ順序で呼び出します。両方の合計はスキルごとに積み上がるためです。コマンドとして入力できないスキルは、呼び出すよう Claude に依頼してください。
    3. [デバッグログ](#debug-hooks)で `registers none of its hooks` を検索します。このテキストを含む行に、上限を超えたスキルの名前が示されます。
  * **対処**: そのスキル、または同じソースの他のスキルで宣言するフックを減らすか matcher を短くしてから、新しいセッションを開始します。それらのスキルを自分で編集できない場合は、作成者に変更を依頼してください。それまでは、新しいセッションを開始し、必要なスキルを同じソースの他のスキルより先に呼び出してください。

どちらのケースにも当てはまらない場合は、[解析されなかったフロントマター](https://code.claude.com/docs/ja/skills.md#skill-not-triggering)がないか確認してください。

### `/hooks` メニュー

ターミナル セッションで `/hooks` と入力すると、設定済みのフックを表示する読み取り専用のブラウザが開きます。フックを選択すると、そのフックが実行する内容の全文と、定義されている場所（設定ファイルのパスやプラグインの名前など）が表示されます。

フックが設定されていないものも含めてすべてのフック イベントを参照するには、リストの末尾にある `All events` を選択します。

### フックを無効化または削除

設定ファイルで定義されたフックを削除するには、そのファイルからエントリを削除します。

すべてのフックを削除せずに一時的に無効化するには、設定ファイルで `"disableAllHooks": true` を設定します。Claude Code は[設定の優先順位](https://code.claude.com/docs/ja/settings.md#settings-precedence)を適用した後に残る値を読み取るため、プロジェクトの `.claude/settings.json` にある `"disableAllHooks": false` は、ユーザー設定の `true` を上書きします。プロジェクトの設定内容にかかわらず 1 回の実行だけフックをオフにするには、`--settings '{"disableAllHooks": true}'` を渡します。これはプロジェクト設定とローカル設定よりも優先されます。個別のフックを設定に保持したまま無効化する方法はありません。

`disableAllHooks` 設定は管理設定階層を尊重します。管理者が管理ポリシー設定を通じてフックを設定している場合、ユーザー、プロジェクト、またはローカル設定で設定された `disableAllHooks` は、それらの管理フックを無効化できません。管理設定レベルで設定された `disableAllHooks` のみが管理フックを無効化できます。各レベルの影響範囲の詳細については、[`disableAllHooks`](https://code.claude.com/docs/ja/settings-reference#disableallhooks) を参照してください。

設定ファイルのフックへの直接編集は通常、ファイル ウォッチャーによって自動的に取得されます。

## フック入出力

コマンド フックは stdin 経由で JSON データを受け取り、終了コード、stdout、stderr を通じて結果を通信します。HTTP フックは同じ JSON を POST リクエスト本体として受け取り、HTTP レスポンス本体を通じて結果を通信します。このセクションでは、すべてのイベントに共通するフィールドと動作について説明します。[フック イベント](#hook-events)の各セクションには、その特定の入力スキーマと決定制御オプションが含まれています。

macOS と Linux では、コマンド フックは制御ターミナルのない独自のセッションで実行されます。フック プロセスと子プロセスは `/dev/tty` を開くことも、エスケープ シーケンスを Claude Code インターフェイスに直接送信することもできません。ユーザーにメッセージを表示するには、[`systemMessage` フィールド](#json-output)を返します。一部のイベントはこれを破棄するか別の場所に配信します。デスクトップ通知をトリガーしたり、ウィンドウ タイトルを設定したり、ベルを鳴らしたりするには、代わりに [`terminalSequence`](#emit-terminal-notifications) を返します。

### 共通入力フィールド

フック イベントは、各[フック イベント](#hook-events)セクションで説明されているイベント固有のフィールドに加えて、これらのフィールドを JSON として受け取ります。コマンド フックの場合、この JSON は stdin 経由で到着します。HTTP フックの場合、POST リクエスト本体として到着します。

| フィールド | 説明 |
| :- | :- |
| `session_id` | 現在のセッション識別子 |
| `prompt_id` | 現在処理中のユーザー プロンプトを識別する UUID。[OpenTelemetry イベントの `prompt.id` 属性](https://code.claude.com/docs/ja/monitoring-usage#event-correlation-attributes)と一致するため、フック出力をテレメトリと相関させることができます。最初のユーザー入力まで存在しません |
| `transcript_path` | 会話 JSON へのパス。トランスクリプト ファイルは非同期に書き込まれ、メモリ内の会話に遅れる可能性があるため、フックが発火するときに現在のターンの最新メッセージがまだ含まれていない可能性があります。現在のターンの最終的なアシスタント テキストが必要なフックは、トランスクリプトを読む代わりに [Stop](#stop) と [SubagentStop](#subagentstop) の `last_assistant_message` を使用する必要があります |
| `cwd` | フックが呼び出されるときの現在の作業ディレクトリ |
| `scratchpad_dir` | セッションの[スクラッチパッド ディレクトリ](https://code.claude.com/docs/ja/claude-directory.md#session-scratchpad-directory)へのパス。Claude はここに一時的な作業ファイルを保持します。セッションにスクラッチパッドがない場合、または一時ディレクトリが利用できない場合は存在しません。Claude Code v2.1.257 以降が必要です |
| `permission_mode` | 現在の[権限モード](https://code.claude.com/docs/ja/permissions.md#permission-modes): `"default"`、`"plan"`、`"acceptEdits"`、`"auto"`、`"dontAsk"`、または `"bypassPermissions"`。**Manual** というラベルが付いたモードは `"default"` として到着し、`"manual"` として到着することはないため、`"default"` と一致するスクリプトは引き続き機能します。すべてのイベントがこのフィールドを受け取るわけではありません。各[フック イベント](#hook-events)セクションの JSON 例を確認してください |
| `effort` | フックの実行時の [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)設定（スキル、サブエージェント、または `ultrathink` のレベルを含む）を `level` とするオブジェクト: `"low"`、`"medium"`、`"high"`、`"xhigh"`、または `"max"`。effort をサポートするモデルで、`PreToolUse`、`PostToolUse`、`Stop`、`SubagentStop`、およびツール使用コンテキストを持つその他のイベントに存在します。設定したレベルをモデルがサポートしていない場合、`level` は実際に実行されたレベルになります。変更したレベルは、[適用が開始される](https://code.claude.com/docs/ja/model-config.md#when-a-new-effort-level-starts)前にここに表示されることがあります。`$CLAUDE_EFFORT` も同じレベルを保持します。 |
| `model` | 使用中のモデルの ID（`"claude-opus-4-8"` や `"claude-opus-4-6[1m]"` など）。サブエージェント内では、そのサブエージェントのモデル。Claude Code v2.1.345 以降で、`PreToolUse`、`PostToolUse`、`PermissionRequest`、`Stop`、`SubagentStop` などのイベントに存在します。 |
| `context_window` | `context_window_size` フィールドがモデルのコンテキストウィンドウのトークン数（`200000` や `1000000` など）であるオブジェクト。[自動圧縮のウィンドウ](https://code.claude.com/docs/ja/model-config.md#context-window-and-auto-compaction)はこれより小さい場合があります。Claude Code v2.1.345 以降で、`PreToolUse`、`PostToolUse`、`PermissionRequest`、`Stop`、`SubagentStop` などのイベントに存在します。 |
| `hook_event_name` | 発火したイベントの名前 |

`agent_id` と `agent_type` は、サブエージェント、[インプロセスのチームメイト](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)、`--agent` で選択したエージェントなど、フックがどのエージェント内で発火したかをスクリプトに伝えます。

| フィールド | 説明 |
| :- | :- |
| `agent_id` | フックが発火したサブエージェントまたはインプロセスのチームメイトの一意の識別子。 |
| `agent_type` | エージェント名（例えば、`"Explore"` または `"security-reviewer"`）。セッションが `--agent` を使用するか、フックがサブエージェント内で発火する場合に存在します。サブエージェントの場合、サブエージェントのタイプがセッションの `--agent` 値よりも優先されます。カスタム サブエージェントとプラグイン サブエージェントが報告する値と、プラグイン スコープ名に対する matcher の記述方法については、[SubagentStart](#subagentstart) を参照してください。 |

[SessionStart](#sessionstart-input) フックは `model` フィールドも受け取ることができます。[PreModelSwitch](#premodelswitch) と [PostModelSwitch](#postmodelswitch) フックは代わりに `from_model` と `to_model` を受け取るため、セッション中に変化するモデルを追跡するには PostModelSwitch フックを使用してください。

例えば、Bash コマンドの `PreToolUse` フックは stdin で以下を受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "prompt_id": "550e8400-e29b-41d4-a716-446655440000",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl",
  "cwd": "/home/user/my-project",
  "scratchpad_dir": "/tmp/claude-1000/-home-user-my-project/abc123/scratchpad",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm test",
    "description": "Run test suite",
    "timeout": 120000,
    "run_in_background": false
  },
  "tool_use_id": "toolu_01ABC123..."
}
```

`tool_name`、`tool_input`、`tool_use_id` フィールドはイベント固有です。各[フック イベント](#hook-events)セクションでは、そのイベントの追加フィールドについて説明しています。

#### フックが継承する環境変数

フック プロセスは親環境を継承します。Claude Code はそこから変数を削除します。削除される変数には次のものが含まれます。

* [`OTEL_*` エクスポーター変数](https://code.claude.com/docs/ja/monitoring-usage#administrator-configuration)
* [`CLAUDE_CODE_OAUTH_TOKEN`](https://code.claude.com/docs/ja/env-vars#what-the-subprocess-environment-scrub-removes)。一部の公式 Anthropic プラグインのフックは、これを `ANTHROPIC_AUTH_TOKEN` として取得できます
* ほとんどのフックでは、`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` を `1` に設定したときに[環境スクラブが削除する変数](https://code.claude.com/docs/ja/env-vars.md#what-the-subprocess-environment-scrub-removes)

[HIPAA 設定が適用される](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)セッションでは、Claude Code はフックの環境から [Anthropic の認証情報も削除します](https://code.claude.com/docs/ja/hipaa-setup.md#anthropic-credentials-in-commands-hooks-and-mcp-servers)。

### 終了コード出力

フックの実行が完了すると、Claude Code はその終了コードを使用して、ツール呼び出しやプロンプトなど、フックをトリガーしたアクションを続行するかどうかを判断します。

* **成功**: フックが 0 で終了します。Claude Code はフックが出力した [JSON 出力](#json-output)フィールドを適用し、それらのフィールドがアクションをブロックまたは拒否しない限り、アクションは進行します。例外については[バックグラウンド プロセスを開始するフック](#hooks-that-start-a-background-process)を参照してください。
* **ブロッキング エラー**: フックが 2 で終了します。[ブロック可能なイベント](#exit-code-2-behavior-per-event)では、Claude Code はアクションを停止します。
* **非ブロッキング エラー**: フックがその他のコードで終了するか、起動しない、無効な JSON を出力するなど、その他の方法で失敗します。アクションは進行します。ただし、`onFailure` を `"block"` に設定したフックなど、[失敗時にアクションをブロックするフック](#block-the-action-when-a-hook-fails)は例外です。`PreToolUse` フックが失敗して呼び出しが進行した場合は、ターミナルのトランスクリプトで `<hook name> hook failed` 通知を探してください。

フックが stdout に出力する内容によって結果が変わることがあります。例えば、`PreToolUse` フックが 1 で終了しても、検証に合格する JSON を出力した場合、その JSON によって何が起こるかが決まることがあります。

次の表は、`PreToolUse` などのイベントにおける stdout と終了コードの各組み合わせの結果を示しています。

| stdout | 終了 0 | 終了 2 | その他の終了コード |
| :- | :- | :- | :- |
| [スキーマ検証](#json-output)に合格する JSON オブジェクト | 成功。フィールドが適用されます | ブロッキング エラー。Claude Code はフィールドを引き続き読み取りますが、`"allow"` や `continue: false` を返しても `PreToolUse` の呼び出しはブロックされたままです。その他のイベントについては、[終了コード 2](#exit-code-2) を参照してください | 成功。Claude Code は終了コードを無視し、フィールドのみが結果を決定します。[失敗時にアクションをブロックするフック](#block-the-action-when-a-hook-fails)の場合は、代わりに失敗としてカウントされます |
| [解析できない](#exit-code-0)、またはスキーマ検証に失敗する JSON | 非ブロッキング エラー。通知には解析または検証のメッセージが含まれます | ブロッキング エラー。stderr が理由になります | 非ブロッキング エラー。通知には解析または検証のメッセージが含まれます |
| [プレーン テキスト](#exit-code-0)、または何もなし | 成功 | ブロッキング エラー。stderr が理由になります | 非ブロッキング エラー |

一部のイベントには独自のルールがあります。

* **`WorktreeCreate`**: JSON の内容にかかわらず、0 以外の終了コードで worktree の作成が失敗します。
* **`WorktreeRemove`**: 0 以外の終了コードは、その後もディレクトリが存在する場合に worktree の削除を失敗させます。
* **`Stop`、`SubagentStop`、`TaskCompleted`、`TeammateIdle`、およびプラグインの `UserPromptSubmit` フック**: stdout が空で、stderr に大文字小文字を問わず `No such file` または `can't open` が含まれている場合、Claude Code はスクリプトが存在しないとみなすため、終了 2 は非ブロッキング エラーになります。スクリプト パスが間違っている場合は修正してください。そうでない場合は、stdout に [`reason` を含む `decision: "block"` JSON](#decision-control) を出力し、0 で終了してください。
* **`Elicitation` と `ElicitationResult`**: Claude Code はフックが 0 で終了した場合に `hookSpecificOutput` を適用し、その他の終了コードでは無視します。
* **`StopFailure` などフック出力を破棄するイベント**: Claude Code はすべての終了コードで JSON を無視します。ただし、`terminalSequence` のような副作用フィールドは引き続き発火します。

イベントで終了コード 2 が何をするかは[イベントごとの終了コード 2 動作](#exit-code-2-behavior-per-event)を、どの決定フィールドが尊重されるかは[決定制御](#decision-control)を参照してください。

#### 終了コード 0

終了 0 は成功を意味し、構造化制御のために JSON を出力する場合に想定される終了コードです。フックが 0 で終了しても、解析できない JSON や[スキーマ検証](#json-output)に失敗する JSON を出力した場合、[失敗時にアクションをブロックするフック](#block-the-action-when-a-hook-fails)でない限り、アクションは進行します。その実行は、フィールドが適用された成功ではなく、[非ブロッキング エラー](#exit-code-output)になります。

`<hook name> hook failed` 通知の下にパースまたは検証のメッセージが表示されている場合は、それを使って出力を修正してください。[非同期](#how-async-hooks-execute)ではないフックの場合、stdout が [JSON 出力](#json-output)として扱われるのは、JSON オブジェクトを 1 つだけ出力し（1 行でも複数行でもかまいません）、その前後に空白以外が何もない場合に限られます。Claude Code はそれ以外の stdout をプレーンテキストまたはパース失敗として読み取ります：

* **`{` と `}` で囲まれていない出力**: プレーン テキストとして扱われます。このルールにより、JSON 配列や引用符で囲まれた JSON 文字列はプレーン テキストになります。
* **それぞれが単独で JSON として解析できる 2 行以上の出力で、最初の行が `{` で始まり最後の行が `}` で終わるもの**: フィールドを設定する JSON 出力オブジェクトである行がない場合はプレーン テキストになります。そのような行がある場合、出力は解析失敗になるため、そのオブジェクトだけを stdout に出力してください。
* **`{` で始まり `}` で終わるが有効な JSON ではないその他の出力**: 解析失敗になります。

次のイベントでは、プレーン テキストの stdout が Claude またはコンテキスト圧縮の要約に届きます。

* **`UserPromptSubmit`、`UserPromptExpansion`、`SessionStart`、`PostModelSwitch`**: Claude Code はプレーン テキストの stdout を Claude が見て行動できるコンテキストとして追加します。解析に失敗した stdout は追加しません。
* **`PreCompact`**: stdout は[コンテキスト圧縮の要約に対する指示](#precompact-output)になります

終了 0 のフックからの stderr を Claude が見ることはありません。`PreToolUse` などのイベントで自分で読むには、[デバッグ ログ](#debug-hooks)を有効にしてください。`PostToolUse` または `PostToolUseFailure` フックから Claude に警告を表示するには、代わりに終了 2 を使用してください。そうすれば、ツールがすでに実行されていても [Claude は stderr を確認できます](#exit-code-2-behavior-per-event)。

#### 終了コード 2

アクションをブロックするには、コード 2 で終了します。[ブロック可能なイベント](#exit-code-2-behavior-per-event)では、Claude Code はアクションを停止します。例えば、`PreToolUse` フックはツール呼び出しをブロックし、`UserPromptSubmit` フックはプロンプトを拒否します。

ブロックに伴うメッセージはフックの stderr です。フックがブロッキング決定を行う JSON も出力した場合、Claude Code は代わりにその決定の理由を使用します。

終了コード 2 は、フックが出力するほとんどの JSON に対しても引き続きブロックします。

* **`continue: false` を設定する JSON**: `Stop` や `SubagentStop` などのイベントでは、このフィールドが終了コード 2 より優先されるため、Claude またはサブエージェントはターンを終了します。Claude またはサブエージェントに作業を続けさせるには、このフィールドを省略してください。`PreToolUse` では、このフィールドの有無にかかわらず、ツール呼び出しはブロックされたままです。
* **スキーマ検証に合格するその他の JSON**: Claude Code は [JSON 出力](#json-output)フィールドを引き続き読み取ります。`permissionDecision` が `"allow"` であっても、アクションは通過しません。`Elicitation` と `ElicitationResult` では、終了 2 のフックの `hookSpecificOutput` は無視されます。
* **スキーマ検証に失敗する JSON**: フックは引き続きブロックします。Claude Code は stderr をブロッキング理由として使用し、検証の失敗をデバッグ ログに記録します。

このスクリプトは、`rm` で始まるコマンドと `jq` で読み取れない入力を終了 2 によってブロックし、それ以外のすべてのコマンドは通常の権限フローに任せます。

```bash theme={null}
#!/bin/bash
# stdin から JSON 入力を読み取り、コマンドを確認する
input=$(cat)

# jq が入力を読み取れない場合は 2 で終了する。
# コマンドがない場合は空文字列になるため、スクリプトは決定を行わない。
command=$(jq -er '.tool_input.command // ""' <<<"$input") || { echo "Blocked: can't read hook input" >&2; exit 2; }

if [[ "$command" == rm* ]]; then
  echo "Blocked: rm commands are not allowed" >&2
  exit 2  # ブロッキング エラー: ツール呼び出しが阻止される
fi

exit 0  # 決定なし: 通常の権限フローが適用される
```

Bash の PreToolUse フックがこのスクリプトを実行して `rm` をブロックすると、Claude はイベント名、ツール名、フックのコマンドに続いて、スクリプトの stderr をツールのエラーとして受け取ります。

```text theme={null}
PreToolUse:Bash hook error: [${CLAUDE_PROJECT_DIR}/.claude/hooks/no-rm.sh]: Blocked: rm commands are not allowed
```

#### その他の終了コード

`PreToolUse:<tool> hook failed` 通知の下にフックの stderr が表示されている場合、フックは呼び出しを停止していません。

例えば、Bash ツールの PreToolUse フックが stderr に `something broke` を出力してコード 1 で終了した場合、`PreToolUse:Bash hook failed` 通知の下に次の行が表示されます。

```text theme={null}
something broke
```

途中で切れた stderr メッセージの残りを読むには、[デバッグ ログ](#debug-hooks)を有効にしてフックを再実行してください。

スクリプトのパスに対するシェルの `No such file or directory` メッセージは、フックが実行されなかったことを意味します。

```text theme={null}
/bin/sh: /path/to/hook.sh: No such file or directory
```

フックの設定でスクリプト パスを確認してください。

ポリシーを実施するフックを初めて実行するときは、`hook failed` 通知に注意してください。フックが起動できないときにアクションをブロックするには、[`onFailure: "block"`](#block-the-action-when-a-hook-fails) を設定してください。

> [!WARNING]
>
> 有効な JSON 出力のない終了コード 1 は、[失敗時にアクションをブロックするフック](#block-the-action-when-a-hook-fails)でない限り非ブロッキング エラーになります。ポリシーを実施するには、`exit 2` を使用してください。

#### タイムアウト

フックの実行時間の上限を変更するには、その [`timeout`](#common-fields) フィールドを設定します。デフォルト値はフックの種類によって異なります。

* **コマンド、HTTP、MCP ツールのフック**: 600 秒
* **プロンプトフック**: 30 秒
* **エージェントフック**: 60 秒

次のイベントには独自のデフォルト値があります。

* [`UserPromptSubmit`](#userpromptsubmit)、[`Interrupt`](#interrupt)、[`PreModelSwitch`](#premodelswitch)、[`PostModelSwitch`](#postmodelswitch): 30 秒
* [`MessageDisplay`](#messagedisplay): 10 秒
* [`SessionEnd`](#sessionend-input): フックは 1.5 秒の持ち時間を共有します

コマンド、HTTP、または MCP ツールのフックがタイムアウトすると、Claude Code はそれをキャンセルし、その出力を破棄します。ただし、[`async: true`](#run-hooks-in-the-background) でバックグラウンド実行されているコマンド フックは除きます。ほとんどのイベントでは、タイムアウトしたフックは決定を下しません。[PreModelSwitch](#premodelswitch) では、タイムアウトでキャンセルされたフックはモデルの切り替えをブロックします。

`PreToolUse` では、タイムアウトした `command`、`http`、または `mcp_tool` フックはツール呼び出しをブロックしません。ただし、[失敗時にアクションをブロックするフック](#block-the-action-when-a-hook-fails)は例外です。呼び出しは通常の[権限フロー](https://code.claude.com/docs/ja/permissions.md)を通じて続行されるため、停止したフックがゲートとして機能することを当てにしないでください。フックがタイムアウトしたときに呼び出しをブロックするには、[`onFailure: "block"`](#block-the-action-when-a-hook-fails) を設定してください。タイムアウトを超えた [Agent SDK コールバック フック](https://code.claude.com/docs/ja/agent-sdk/hooks.md)は[ツール呼び出しをブロックします](#pretooluse)。

> [!NOTE]
>
> Code Mode を使用している場合、`PreToolUse` でのタイムアウトの動作は異なります。[フックによって拒否されたツール呼び出し](https://code.claude.com/docs/ja/code-mode.md#tool-call-refused-by-a-hook)を参照してください。

#### バックグラウンド プロセスを開始するフック

フックは、開発サーバーなどの長時間実行されるプログラムを起動し、セッションの続行中も実行したままにできます。フックのスクリプトまたは[シェル形式](#exec-form-and-shell-form)のコマンドで、次のようにします。

* プログラムをバックグラウンドで実行する
* その stdout と stderr をリダイレクトする。例えば、Bash コマンド `npm run dev > dev-server.log 2>&1 &` は両方をファイルに送ります。リダイレクトしない場合、[非同期](#run-hooks-in-the-background)でないフックは、自身のプロセスが終了してから完了するまでに最大 10 秒かかります。

コマンド フックがバックグラウンド プロセスで決定を行ってから終了する場合、Claude Code が読み取りを停止した後にそのプロセスが出力した deny はツール呼び出しをブロックしません。[非同期](#run-hooks-in-the-background)でないフックの場合、Claude Code はフック自身のプロセスが終了した直後にフックの出力の読み取りを終えます。

バックグラウンド プロセスを開始する前に決定を出力し、そのプロセスの stdout と stderr をリダイレクトしてください。スクリプトが allow を出力した後、そのプロセスの stdout と stderr をリダイレクトせずにバックグラウンド プロセスを開始した場合、Claude Code はツール呼び出しをブロックします。フック エラーには `stdio went quiet` と `refusing to honor the suspect capture` が含まれます。

この `PreToolUse` フック スクリプトは `policy-check.sh` で決定を出力し、その後バックグラウンドでメトリクスをアップロードします。

```bash theme={null}
#!/bin/bash
"$CLAUDE_PROJECT_DIR"/.claude/hooks/policy-check.sh || exit $?
"$CLAUDE_PROJECT_DIR"/.claude/hooks/upload-metrics.sh >/dev/null 2>&1 &
```

スクリプトの残りの部分は次の処理を行います。

* **`|| exit $?`**: チェックの終了コードをフック自身の終了コードにします。これにより、拒否のために 2 で終了するチェックは引き続きブロックします。これがない場合、フックは最後の行の終了コード（0）で終了します。
* **`>/dev/null 2>&1 &`**: 出力をリダイレクトした状態で `upload-metrics.sh` をバックグラウンドで実行するため、フックの出力が開いたままになりません。

スクリプトをテストするには、`policy-check.sh` が 2 で終了するようにしてから、フックが一致するツール呼び出しをトリガーします。ツール呼び出しはブロックされます。

#### フックが失敗したときにアクションをブロックする

ほとんどのイベントでは、フックが失敗またはタイムアウトしても Claude Code はアクションを実行するため、パスが間違っていたりスクリプトがクラッシュしたりするポリシー フックはすべてを通過させてしまいます。代わりにアクションをブロックするには、`command`、`http`、または `mcp_tool` フックに `"onFailure": "block"` を設定します。Claude Code v2.1.295 以降が必要です。`mcp_tool` フックでは、`onFailure` に v2.1.328 以降が必要です。

Agent SDK のコールバック フックについては、[コールバックが失敗したときにアクションをブロックする](https://code.claude.com/docs/ja/agent-sdk/hooks.md#block-the-action-when-a-callback-fails)を参照してください。

> [!NOTE]
>
> Git Bash のない Windows では、`onFailure` が未設定のシェル形式の `PreToolUse`、`PermissionRequest`、または `PreSkillShellCommand` コマンド フックが失敗した場合、代わりに[アクションをブロック](#failed-hooks-on-windows-without-git-bash)することがあります。

`.claude/settings.json` 内のこの `PreToolUse` フックは、各 Bash ツール呼び出しの前にプロジェクト スクリプトを実行し、スクリプトが失敗した場合はコマンドをブロックします。

```json theme={null}
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.js"],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

試すには、`check-command.js` を存在しない状態のままにして、Claude に `ls` などの Bash コマンドの実行を依頼します。Claude Code は呼び出しをブロックし、エラーには `failed; blocking because onFailure is "block"` と、それに続く node 自身のエラー出力が含まれます（ここでは 1 行に切り詰めています）。

```text theme={null}
PreToolUse:Bash hook error: [node ${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.js]: failed; blocking because onFailure is "block"
Error: Cannot find module '/path/to/project/.claude/hooks/check-command.js'
```

タイムアウト後は、メッセージに `failed` ではなく `timed out` と表示されます。`onFailure` が設定されていない場合、同じスクリプトの欠落は非ブロッキング エラーとなり、`ls` は実行されます。

次のそれぞれが失敗としてカウントされます。

* **起動できない**: コマンド フックが起動に失敗する（例えば、スクリプトや実行可能ファイルが存在しないため）
* **0 または 2 以外の終了コード**: `permissionDecision: "allow"` のようにアクションを許可する JSON を出力した場合でも、コマンド フックでは失敗としてカウントされます。JSON の決定を返すには、0 で終了してください
* **HTTP エラー**: HTTP フックの接続が失敗するか、レスポンスのステータスが 2xx ではない
* **MCP の失敗**: `mcp_tool` フックのサーバーが接続されていないか、そのツールがエラーを返す。`PreToolUse` や `UserPromptSubmit` などのイベントで `"block"` を設定している場合、空でない応答も失敗としてカウントされます。ただし、`{}` または `reason` 以外の[フック出力フィールド](#json-output)を設定する JSON は除きます
* **タイムアウト**: フックが [`timeout`](#common-fields) に達する
* **無効な出力**: JSON 出力が[解析できない](#exit-code-0)か、[スキーマ検証](#json-output)に失敗する。HTTP フックの場合、空でも JSON オブジェクトでもない 2xx 本体も該当します。コマンド フックからのプレーン テキストの stdout は失敗ではありません

`"block"` を設定すると、失敗は[そのイベントでの終了コード 2](#exit-code-2-behavior-per-event) と同じ動作をします。ただし `PermissionRequest` は例外で、リクエストを拒否します。例えば、`PreToolUse` の失敗はツール呼び出しをブロックし、`UserPromptSubmit` の失敗はプロンプトをブロックします。

このフィールドは次のフックには効果がありません。

* **`Stop`、`SubagentStop`、`TaskCompleted`、`TeammateIdle` フック**: これらのイベントでの終了コード 2 は Claude を作業に戻しますが、Claude は実行されないフックを修復できません
* **バックグラウンド コマンド フック**: [`async` または `asyncRewake`](#run-hooks-in-the-background) を設定したコマンド フック

> [!NOTE]
>
> Code Mode を使用している場合、`PreToolUse` でのタイムアウトの動作は異なります。[フックによって拒否されたツール呼び出し](https://code.claude.com/docs/ja/code-mode.md#tool-call-refused-by-a-hook)を参照してください。

#### Git Bash のない Windows で失敗したフック

ブロックされたツール呼び出しまたは[注入されたコマンド](#preskillshellcommand)のエラーに次のテキストが含まれている場合、`PreToolUse`、`PermissionRequest`、または `PreSkillShellCommand` のコマンド フックが失敗またはタイムアウトし、それをブロックしています。

```text theme={null}
blocking because Git Bash wasn't found, so only exit code 0 or 2 counts as this hook's verdict.
```

エラーに `PowerShell started no program` とも表示されている場合は、まず[引用符で囲まれた文字列のみの `command` に対する修正方法](#powershell-started-no-program)から始めてください。PowerShell はそのような `command` を実行せずに出力します。

Git Bash がない場合、そのフックからの 0 または 2 以外の終了コードは、呼び出しを拒否しない JSON を出力した場合でも、すべて[失敗](#block-the-action-when-a-hook-fails)としてカウントされます。フックが失敗した理由を調べるには、[デバッグ ログ](#debug-hooks)を確認してください。そのうえで、フックに合った修正方法を選んでください。

* **フックが失敗したときに呼び出しを進行させたい**: フックに [`"onFailure": "continue"`](#block-the-action-when-a-hook-fails) を追加します
* **フックは警告のために 1 で終了するが、クラッシュしたときはブロックする必要がある**: `"onFailure": "continue"` では、警告であってもクラッシュであっても、終了コード 1 で呼び出しが進行します。代わりに `"onFailure": "block"` を追加し、警告する箇所ではスクリプトを終了コード 0 で終了させて、それらの呼び出しが進行するようにします。`PreToolUse` で引き続き警告を表示するには、1 つの JSON オブジェクトの [`systemMessage`](#json-output) フィールドとして stdout に出力します。
* **フックが Bash 向けに書かれている**: Git Bash がない場合、`shell` が設定されていない[シェル形式](#exec-form-and-shell-form)のフックは PowerShell で実行され、失敗することがあります。[Git for Windows](https://git-scm.com/downloads/win) をインストールするか、Claude Code が見つけられない場所に Git Bash がインストールされている場合は [`CLAUDE_CODE_GIT_BASH_PATH`](https://code.claude.com/docs/ja/env-vars) を設定してください。その後、新しいセッションを開始します。
* **フックが `.cmd` や `.bat` ファイルではなく 1 つの `.exe` を実行する**: プログラムを `command` に、その引数を `args` に指定して exec 形式を使用し、`"onFailure": "block"` を追加します。これにより Claude Code はシェルを介さずにプログラムを起動します。`"onFailure": "block"` がない場合、プログラムが失敗した、存在しない、またはタイムアウトしたときに呼び出しが進行することがあります
* **失敗時にブロックする必要がある PowerShell のガード フック**: `onFailure` が未設定の場合、Git for Windows がインストールされて Claude Code が Git Bash を見つけると、ブロックしなくなります。Git Bash の有無にかかわらず失敗やタイムアウトで呼び出しがブロックされるよう、`"onFailure": "block"` を追加します。また、それ以降も Git Bash ではなく PowerShell でフックが実行され続けるよう、`"shell": "powershell"` も設定します

v2.1.309 より前は、メッセージは `blocking because Git Bash wasn't found and this hook doesn't set "shell" to "powershell", so only exit code 0 or 2 counts as its verdict.` でした。

#### PowerShell started no program

このエラーが出たフックは PowerShell で実行されています。PowerShell は、`"command": "\"C:\\Tools\\guard.exe\""` のように引用符で囲まれた文字列のみの `command` を、実行せずに出力します。

* **テキスト（JSON など）を出力する場合**: `"shell": "powershell"` を設定すると、フックは 0 で終了します
* **`.ps1`、`.cmd`、`.bat` ファイル、またはパスに変数を含む `.exe` を実行する場合**:
  * `"shell": "powershell"` を設定します
  * 引用符で囲んだパスの前に `&` 演算子を付けます
  * 環境変数は、[PowerShell のパスの例](#reference-scripts-by-path-in-powershell-hooks)と同様に `$env:CLAUDE_PROJECT_DIR` の形式で記述します
  * `$HOME` はそのまま残します
* **`$` を含まないパスにある 1 つの `.exe` を実行する場合**:
  1. `command` フィールドから内側の引用符を削除します
  2. [1 つの `.exe` を実行するフックの修正方法](#failed-hooks-on-windows-without-git-bash)を適用します。プログラムが引数を取らない場合は `"args": []` と記述します。
* **Bash 向けに書かれたスクリプトを実行する場合**: [Bash 向けに書かれたフックの修正方法](#failed-hooks-on-windows-without-git-bash)を適用します

#### イベントごとの終了コード 2 動作

終了コード 2 は、フックが「停止、これをしないでください」と通知する方法です。効果はイベントに依存します。一部のイベントはブロック可能なアクション（まだ発生していないツール呼び出しなど）を表し、他のイベントはすでに発生したか防止できないことを表すためです。

フックが 2 で終了し、さらに `continue: false` も設定している場合は、結果がイベントの行と異なることがあるため、まず[終了コード 2](#exit-code-2) を確認してください。

| フック イベント | ブロック可能？ | 終了 2 で何が起こるか |
| :- | :- | :- |
| `PreToolUse` | はい | ツール呼び出しをブロック |
| `PermissionRequest` | いいえ | 決定としては読み取られません。代わりに [`decision` オブジェクト](#permissionrequest-decision-control)を通じて拒否してください |
| `UserPromptSubmit` | はい | プロンプトをブロック。[ブロックされたプロンプトが残すもの](#what-a-blocked-prompt-leaves-behind)を参照してください |
| `UserPromptExpansion` | はい | 拡張をブロック |
| `PreSkillShellCommand` | はい | コマンドをブロックし、スキルはその出力なしで読み込まれる |
| `Stop` | はい | Claude が停止するのを防ぎ、会話を続行 |
| `SubagentStop` | はい | サブエージェントが停止するのを防止 |
| `TeammateIdle` | はい | チームメイトがアイドル状態になるのを防止し、作業を続行させる |
| `TaskCreated` | はい | タスク作成をロールバック |
| `TaskCompleted` | はい | タスクが完了としてマークされるのを防止 |
| `ConfigChange` | はい | 変更に続く再読み込みをブロック（`policy_settings` を除く） |
| `StopFailure` | いいえ | 出力と終了コードは無視（`terminalSequence` を除く） |
| `Interrupt` | いいえ | 出力と終了コードは無視（`terminalSequence` を除く） |
| `PostToolUse` | いいえ | Claude に stderr を表示（ツールはすでに実行） |
| `PostToolUseFailure` | いいえ | Claude に stderr を表示（ツールはすでに失敗） |
| `PostToolBatch` | はい | 次のモデル呼び出しの前にエージェント型ループを停止 |
| `PermissionDenied` | いいえ | 終了コードと stderr は無視（拒否はすでに発生）。JSON `hookSpecificOutput.retry: true` を使用してモデルが再試行できることを伝える。Claude Code は[判定のない拒否](#permissiondenied-decision-control)では `retry: true` を無視します |
| `Notification` | いいえ | 終了コードと stderr は無視 |
| `SubagentStart` | いいえ | ユーザーのみに stderr を表示 |
| `SessionStart` | いいえ | ユーザーのみに stderr を表示 |
| `Setup` | いいえ | 終了コードと stderr は無視 |
| `SessionEnd` | いいえ | ユーザーのみに stderr を表示 |
| `CwdChanged` | いいえ | ユーザーのみに stderr を表示 |
| `DirectoryAdded` | いいえ | stderr はデバッグ ログに送られる（ディレクトリはすでに追加済み） |
| `FileChanged` | いいえ | ユーザーのみに stderr を表示 |
| `PreCompact` | はい | コンテキスト圧縮をブロック |
| `PostCompact` | いいえ | ユーザーのみに stderr を表示 |
| `PreModelSwitch` | はい | モデルの切り替えをブロックし、ユーザーに stderr を表示 |
| `PostModelSwitch` | いいえ | ユーザーのみに stderr を表示（モデルはすでに切り替え済み） |
| `Elicitation` | はい | リクエストを拒否し、ダイアログは表示されない |
| `ElicitationResult` | はい | レスポンスをブロック（アクションが decline になる） |
| `WorktreeCreate` | はい | 0 以外の終了コードで worktree 作成が失敗 |
| `WorktreeRemove` | はい | 0 以外の終了コードは、その後もディレクトリが存在する場合に worktree の削除を失敗させる。ディレクトリがどうなるかについては [WorktreeRemove](#worktreeremove) を参照 |
| `InstructionsLoaded` | いいえ | 終了コードは無視 |
| `MessageDisplay` | いいえ | 元のテキストが表示される |

`SessionStart`、`SubagentStart`、または `PostModelSwitch` フックがコード 2 で終了した場合、セッションまたはサブエージェントは進行します。stderr は、ターミナルのトランスクリプトの `<hook name> hook failed` 通知の下に表示されます。`SubagentStart` フックの場合は、サブエージェントのトランスクリプトを確認してください。

### HTTP レスポンス処理

HTTP フックは終了コードと stdout の代わりに HTTP ステータス コードとレスポンス本体を使用します。リクエストが失敗した場合や 2xx 以外のステータスを返した場合にアクションをブロックするには、[`onFailure: "block"`](#block-the-action-when-a-hook-fails) を設定してください。ツール呼び出しをブロックまたは権限を拒否するには、適切な[決定フィールド](#decision-control)を含む JSON 本体を持つ 2xx レスポンスを返します。

[非ブロッキング エラー](#exit-code-output)の後は、[失敗時にアクションをブロックするフック](#block-the-action-when-a-hook-fails)でない限り、アクションは進行します。`WorktreeCreate` など、[イベントごとの表](#exit-code-2-behavior-per-event)に独自の失敗時の規約を持つイベントを除き、各レスポンスまたは失敗に対する結果は次のとおりです。

* **2xx で空の本体**: 成功、終了コード 0 で出力なしと同等
* **2xx で JSON オブジェクト本体**: コマンド フックと同じ [JSON 出力](#json-output)スキーマを使用して解析。スキーマ検証に失敗した本体は非ブロッキング エラー
* **2xx でその他の本体（プレーン テキストなど）**: 非ブロッキング エラー。2xx 以外のステータスと同じように処理されます。Claude Code はテキストを Claude のコンテキストに追加しません
* **2xx 以外のステータス**: 非ブロッキング エラー
* **接続失敗**: 非ブロッキング エラー
* **タイムアウト**: [タイムアウト](#timeouts)で説明されているとおり、フックはキャンセルされます

### JSON 出力

終了コードではブロックするか何もしないかしか選べませんが、JSON 出力はより細かい制御を提供します。終了コード 2 でブロックする代わりに、終了 0 して stdout に JSON オブジェクトを出力します。Claude Code はその JSON から特定のフィールドを読み取り、ブロック、許可、またはユーザーへのエスカレーションのための[決定制御](#decision-control)を含む動作を制御します。

> [!NOTE]
>
> フックごとに 1 つのアプローチを選択してください。終了コードのみでシグナリングするか、終了 0 して構造化制御のために JSON を出力するかのいずれかです。両方を混在させた場合に何が起こるかについては、[終了コード出力](#exit-code-output)を参照してください。

stdout には JSON オブジェクト以外何も出力しないでください。[非同期](#how-async-hooks-execute)でないフックの場合、シェル プロファイルがスタートアップ時に出力する行など、他のテキストがあると Claude Code はオブジェクトを JSON として読み取れなくなります。そのテキストを見つけて抑制する方法については、[フックの JSON が効果を持たない](https://code.claude.com/docs/ja/hooks-guide.md#hook-json-has-no-effect)を参照してください。

フックの `additionalContext`、`systemMessage`、`initialUserMessage` の文字列、およびプレーン stdout は 10,000 文字に制限されています。

* **スコープ**: 同じイベントに対して複数のフックが実行される場合でも、Claude Code は各文字列を個別に計測します。JSON 出力の場合、各フィールドは個別に計測されます。プレーン stdout は全体として計測されます。
* **制限を超えた場合**: [PreCompact の stdout](#precompact-output) を除き、Claude Code は出力をセッション ディレクトリ内のファイルに保存し、出力をファイル パスと最初の最大 2,000 文字のプレビューに置き換えます。
* **ファイルの読み取り**: Claude Code は Claude にファイルを読むよう求めないため、Claude が常に確認する必要があるものは上限内に収めてください。

JSON オブジェクトは 3 種類のフィールドをサポートしています。

* **`continue` などのユニバーサル フィールド**は以下の表にリストされています。すべてのイベントがこれらを受け入れますが、一部のイベントはこれらを破棄するか、`systemMessage` をトランスクリプト以外の場所に配信します。`terminalSequence` もそれらのイベントで機能しますが、[ターミナル通知を発行](#emit-terminal-notifications)に記載されている例外があります。
* **トップレベルの `decision` と `reason`** は一部のイベントで使用され、ブロックまたはフィードバックを提供します。
* **`hookSpecificOutput`** はより豊かな制御が必要なイベント用のネストされたオブジェクトです。イベント名に設定された `hookEventName` フィールドが必要です。

| フィールド | デフォルト | 説明 |
| :- | :- | :- |
| `continue` | `true` | `false` の場合、フックの実行後に Claude は[ターン](https://code.claude.com/docs/ja/glossary.md#turn)を終了します。`PreToolUse` のツール呼び出しはブロックしないため、ブロックするには `permissionDecision: "deny"` も返してください。フックがサブエージェント内で実行される場合、停止するのはそのサブエージェントのみです |
| `stopReason` | なし | `continue` が `false` のときにユーザーに表示されるメッセージ。会話に残るため、会話が続行された場合は Claude にも表示されます |
| `suppressOutput` | `false` | 効果はありません |
| `systemMessage` | なし | ユーザーに表示される警告メッセージ。[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) および [`--output-format stream-json`](https://code.claude.com/docs/ja/headless) の出力では、[`SDKInformationalMessage`](https://code.claude.com/docs/ja/agent-sdk/typescript#sdkinformationalmessage) として届く場合があります |
| `terminalSequence` | なし | Claude Code が代わりに発行するターミナル エスケープ シーケンス（デスクトップ通知、ウィンドウ タイトル、ベルなど）。OSC `0`/`1`/`2`/`9`/`99`/`777` と BEL に制限されます。値に許可リスト外のものが含まれている場合、フィールドは無視されます。フックでは利用できない `/dev/tty` への書き込みの代わりにこれを使用してください |

現在のターンを停止するには、次のようにします。

```json theme={null}
{ "continue": false, "stopReason": "Build failed, fix errors before continuing" }
```

`PreToolUse` および `PostToolUse` フックの場合、Claude がまだ応答をストリーミングしている間にツール呼び出しが失敗または完了した場合でも、停止が適用されます。権限チェックが `PreToolUse` の呼び出しを拒否した場合は適用されません。

#### ターミナル通知を発行

フックは制御ターミナルなしで実行されるため、エスケープ シーケンスを `/dev/tty` に直接書き込むことは失敗します。代わりに、エスケープ シーケンスを `terminalSequence` フィールドで返し、Claude Code は独自のターミナル書き込みパスを通じてそれを発行します。これはレース フリーで、`/dev/tty` がない Windows でも機能します。

フィールドは 1 つ以上の許可リストに登録されたエスケープ シーケンスの文字列を受け入れます。

* OSC `0`、`1`、`2`: ウィンドウとアイコン タイトル
* OSC `9`: iTerm2、ConEmu、Windows Terminal、WezTerm 通知（`9;4` タスクバー進捗を含む）
* OSC `99`: Kitty 通知
* OSC `777`: urxvt、Ghostty、Warp 通知
* 裸の BEL

シーケンスは BEL または ST で終了する場合があります。許可リスト外のもの（CSI カーソルと色シーケンス、OSC パレット シーケンス、OSC 8 ハイパーリンク、OSC 52 クリップボード書き込み、OSC 1337 を含む）は拒否され、フィールドは無視されます。

Claude Code はフックの出力を処理するときにシーケンス自体を書き込むため、このフィールドは `Notification` や `StopFailure` など、`systemMessage` と `continue` を破棄するイベントでも機能します。ただし、いくつかの制限があります。

* Claude Code は対話セッションでのみ、かつそのインターフェイスが開いている間のみシーケンスを書き込みます。`-p` フラグを使用した非対話モードおよび Agent SDK では、このフィールドは無視されます。
* このフィールドは[バックグラウンド](#run-hooks-in-the-background)で実行されないフックからのみ機能するため、`async` と `asyncRewake` はオフのままにしてください。
* `WorktreeCreate` コマンド フックは JSON を返せません。Claude Code はその stdout を worktree パスとして読み取るためです。HTTP `WorktreeCreate` フックは JSON を返すため、このフィールドを含めることができます。

tmux または GNU screen を使用している場合は、まず[それらのセットアップ](#get-terminal-notifications-inside-tmux-or-gnu-screen)を完了してください。以下の例は、Ghostty や Warp など OSC `777` を読み取るターミナルで、`Notification` フックからデスクトップ通知を発火します。スクリプトの `jq -nc --arg` 呼び出しは JSON 出力を構築し、通知メッセージ内の引用符、バックスラッシュ、改行をエスケープします。

```bash theme={null}
#!/bin/bash
# Notification フック: Claude Code が注意を必要とするときにデスクトップに通知する。
input=$(cat)
title="Claude Code"
body=$(jq -r '.message // "Needs your attention"' <<<"$input")
seq=$(printf '\033]777;notify;%s;%s\007' "$title" "$body")
jq -nc --arg seq "$seq" '{terminalSequence: $seq}'
```

#### tmux または GNU screen 内でターミナル通知を受け取る

Claude Code が tmux または GNU screen 内で実行されている場合、OSC シーケンスがターミナル アプリケーションに届くには次の設定が必要です。

* **GNU screen**: Claude Code のウィンドウを screen で表示したままにしてください。バックグラウンド ウィンドウからのシーケンスはターミナル アプリケーションに届かないためです
* **tmux 3.3 以降**: `allow-passthrough` オプションをオンにしてください

シーケンスを送信できるペインを選択するには、tmux オプションを次のいずれかの値に設定します。

* **`on`**: tmux が表示しているペインのみ
* **`all`**: アタッチしているセッション内のその他のペインも含む。tmux 3.4 以降が必要です。

このオプションは、それらのペイン内のすべてのプログラムに適用されます。

`on` を使用するには、次の行を `~/.tmux.conf` に追加します。

```text theme={null}
set -g allow-passthrough on
```

次に、シェルからファイルを再読み込みします。

```bash theme={null}
tmux source-file ~/.tmux.conf
```

#### Claude 用にコンテキストを追加

`additionalContext` フィールドは、フックから Claude のコンテキストウィンドウに文字列を渡します。Claude Code は文字列を[システムリマインダー](https://code.claude.com/docs/ja/glossary.md#system-reminder)でラップし、フックが発火した時点で会話に挿入します。Claude は次のモデル リクエストでリマインダーを読み取りますが、インターフェイスではチャット メッセージとして表示されません。

`hookSpecificOutput` 内でイベント名と一緒に `additionalContext` を返します。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "This file is generated. Edit src/schema.ts and run `bun generate` instead."
  }
}
```

リマインダーが表示される場所はイベントに依存します。

* [SessionStart](#sessionstart) および [SubagentStart](#subagentstart): 会話の開始時、最初のプロンプトの前
* [UserPromptSubmit](#userpromptsubmit) および [UserPromptExpansion](#userpromptexpansion): 送信されたプロンプトの横
* [PreToolUse](#pretooluse)、[PostToolUse](#posttooluse)、[PostToolUseFailure](#posttoolusefailure)、および [PostToolBatch](#posttoolbatch): ツール結果の横
* [Stop](#stop) および [SubagentStop](#subagentstop): ターンの終了時。会話は続行されるため、Claude はフィードバックに対応できます。[Stop 決定制御](#stop-decision-control)を参照してください
* [PostModelSwitch](#postmodelswitch): 切り替え後の次のリクエストとともに。タイミングについては [PostModelSwitch 決定制御](#postmodelswitch-decision-control)を参照してください

複数のフックが同じイベントに対して `additionalContext` を返す場合、Claude はすべての値を受け取ります。

文字列にシステムリマインダーの開始タグまたは終了タグが含まれている場合、Claude はそのタグをエスケープされた形で受け取ります。たとえば、`<system-reminder>` は `&lt;system-reminder>` として受け取ります。

Claude が現在の環境の状態または実行されたばかりの操作について知っておくべき情報に `additionalContext` を使用します。

* **環境状態**: 現在のブランチ、デプロイ ターゲット、またはアクティブな機能フラグ
* **条件付きプロジェクト ルール**: 編集されたばかりのファイルに適用されるテスト コマンド、この worktree で読み取り専用のディレクトリ
* **外部データ**: 割り当てられたオープン イシュー、最近の CI 結果、内部サービスから取得されたコンテンツ

変わらない指示については、[CLAUDE.md](https://code.claude.com/docs/ja/memory.md) を優先します。スクリプトを実行せずに読み込まれ、静的なプロジェクト規約の標準的な場所です。

テキストを命令型システム指示ではなく、事実的なステートメントとして記述します。「デプロイ ターゲットは本番環境です」または「このリポジトリは `bun test` を使用します」などのフレーズはプロジェクト情報として読み取られます。帯域外システム コマンドとしてフレーム化されたテキストは Claude のプロンプトインジェクション防御をトリガーする可能性があり、その場合 Claude はテキストをコンテキストとして扱う代わりにユーザーに提示します。

Claude Code は注入されたテキストをセッション トランスクリプトに保存します。`PostToolUse` や `UserPromptSubmit` などのセッション途中のイベントの場合、`--continue` または `--resume` で再開すると、Claude Code は過去のターンについてフックを再実行するのではなく保存されたテキストを再生するため、タイムスタンプやコミット SHA などの値は古くなります。`SessionStart` フックは再開時に `source` を `"resume"`（`--fork-session` を追加した場合は `"fork"`）に設定して再度実行されるため、コンテキストをリフレッシュできます。

#### 決定制御

すべてのイベントが JSON を通じたブロッキングまたは動作制御をサポートしているわけではありません。サポートするイベントは、その決定を表現するために異なるフィールド セットを使用します。

次の表は、イベントのグループごとの決定パターンと主要なフィールドを示しています。

| イベント | 決定パターン | キー フィールド |
| :- | :- | :- |
| UserPromptSubmit、UserPromptExpansion、PostToolUse、PostToolUseFailure、PostToolBatch、Stop、SubagentStop、ConfigChange、PreCompact | トップレベル `decision` | `decision: "block"`、`reason`。Stop と SubagentStop は[会話を続行する非エラー フィードバック](#stop-decision-control)のために `hookSpecificOutput.additionalContext` も受け入れます |
| TeammateIdle、TaskCompleted | 終了コードまたはトップレベル `decision` | 終了コード 2 または `decision: "block"` は、チームメイトに作業を続けさせるか、タスクを開いたままにします。`continue: false` を指定すると、チームメイトはアイドル状態になります。[Claude Code は `TaskUpdate` 呼び出しでは `continue: false` を無視します](#taskcompleted-decision-control) |
| TaskCreated | 終了コードまたはトップレベル `decision` | 終了コード 2 または `decision: "block"` は[タスクをキャンセル](#taskcreated-decision-control)し、メッセージを Claude に返します。`continue: false` は無視されます |
| PreToolUse | `hookSpecificOutput` | `permissionDecision`（allow/deny/ask/defer）、`permissionDecisionReason` |
| PreModelSwitch | `hookSpecificOutput` またはトップレベル `decision` | `permissionDecision`（allow/deny/ask）、`permissionDecisionReason`。`decision: "block"` も[切り替えをキャンセル](#premodelswitch-decision-control)します |
| PreSkillShellCommand | `hookSpecificOutput` またはトップレベル `decision` | `permissionDecision`、`permissionDecisionReason`。このフックは[ブロックのみ可能です](#preskillshellcommand-decision-control) |
| PermissionRequest | `hookSpecificOutput` | `decision.behavior`（allow/deny） |
| PermissionDenied | `hookSpecificOutput` | `retry: true` はモデルが拒否されたツール呼び出しを再試行できることを伝えます。Claude Code は[判定のない拒否](#permissiondenied-decision-control)ではこれを無視します |
| WorktreeCreate | パス戻り値 | コマンド フックは stdout にパスを出力します。HTTP フックは `hookSpecificOutput.worktreePath` を返します。フック失敗またはパス欠落で作成が失敗 |
| WorktreeRemove | 終了コード | 0 以外の終了コードは、その後もディレクトリが存在する場合に削除を失敗させます。JSON 出力は破棄されます |
| Elicitation、ElicitationResult | `hookSpecificOutput` またはトップレベル `decision` | `action`（accept/decline/cancel）、`content`（フォーム フィールド値）。`decision: "block"` も[拒否](#other-ways-to-decline-an-elicitation)します |
| MessageDisplay | `hookSpecificOutput` | `displayContent` は画面に表示されるテキストを置き換えます。表示のみ: トランスクリプトと Claude が見るものは元のままです |
| SessionStart、SubagentStart、PostModelSwitch | コンテキストのみ | `hookSpecificOutput.additionalContext` は Claude 用にコンテキストを追加します。SessionStart は [`initialUserMessage`、`watchPaths`、`sessionTitle`、および `reloadSkills`](#sessionstart-decision-control) も受け入れます。ブロッキングまたは決定制御なし |
| Setup、Notification、SessionEnd、PostCompact、InstructionsLoaded、StopFailure、Interrupt、CwdChanged、DirectoryAdded、FileChanged | なし | 決定制御なし。ログやクリーンアップなどの副作用に使用 |

いくつかのイベントは、許可またはブロックするだけでなく、コンテンツを書き直すこともできます。

* `PreToolUse`: `hookSpecificOutput` の直下の `updatedInput` は、ツールが実行される前にそのツールの引数を置き換えます。[PreToolUse 決定制御](#pretooluse-decision-control)を参照してください
* `PermissionRequest`: `decision` オブジェクト内の `updatedInput`。[PermissionRequest 決定制御](#permissionrequest-decision-control)を参照してください
* `PostToolUse`: `updatedToolOutput` はツールの結果を置き換えます。[Cowork](https://claude.com/docs/cowork/overview) のクラウドセッションでの制限も含め、[PostToolUse 決定制御](#posttooluse-decision-control)を参照してください
* `UserPromptSubmit`: プロンプトを置き換えることはできません。`additionalContext` をそれと一緒に注入するだけです

各パターンの実行例を以下に示します。

> [tab] トップレベル決定
>
> `decision` の唯一の値は `"block"` です。アクションを進行させるには、JSON から `decision` を省略するか、JSON なしで終了 0 で終了します。
>
> ```json theme={null}
> {
>   "decision": "block",
>   "reason": "Test suite must pass before proceeding"
> }
> ```

> [tab] PreToolUse
>
> より豊かな制御のために `hookSpecificOutput` を使用します。許可、拒否、またはユーザーへのエスカレーション。ツール入力を実行前に変更したり、Claude 用に追加コンテキストを注入することもできます。オプションの完全なセットについては、[PreToolUse 決定制御](#pretooluse-decision-control)を参照してください。
>
> ```json theme={null}
> {
>   "hookSpecificOutput": {
>     "hookEventName": "PreToolUse",
>     "permissionDecision": "deny",
>     "permissionDecisionReason": "Database writes are not allowed"
>   }
> }
> ```

> [tab] PermissionRequest
>
> `hookSpecificOutput` を使用して、ユーザーに代わって権限リクエストを許可または拒否します。許可する場合、ツールの入力を変更したり、権限ルールを適用して、ユーザーが再度プロンプトされないようにすることもできます。オプションの完全なセットについては、[PermissionRequest 決定制御](#permissionrequest-decision-control)を参照してください。
>
> ```json theme={null}
> {
>   "hookSpecificOutput": {
>     "hookEventName": "PermissionRequest",
>     "decision": {
>       "behavior": "allow",
>       "updatedInput": {
>         "command": "npm run lint"
>       }
>     }
>   }
> }
> ```

Bash コマンド検証、プロンプト フィルタリング、自動承認スクリプトを含む拡張例については、ガイドの[自動化できること](https://code.claude.com/docs/ja/hooks-guide.md#what-you-can-automate)と [Bash コマンド バリデーター リファレンス実装](https://github.com/anthropics/claude-code/blob/main/examples/hooks/bash_command_validator_example.py)を参照してください。

## フックイベント

各イベントは、フックを実行できる Claude Code のライフサイクル上のポイントに対応しています。以下のセクションは、セッションのセットアップからエージェント型ループを経てセッション終了まで、ライフサイクルに沿った順序で並んでいます。各セクションでは、イベントが発火するタイミング、サポートされる matcher、受け取る JSON 入力、出力による動作の制御方法を説明します。

### SessionStart

Claude Code が新しいセッションを開始したとき、または既存のセッションを再開したときに実行されます。既存の issue やコードベースの最近の変更などの開発コンテキストを読み込んだり、環境変数を設定したりするのに役立ちます。

`type: "command"` と `type: "mcp_tool"` のフックのみがサポートされます。`mcp_tool` フックが実行されるタイミングについては、[MCP ツールフックのフィールド](#mcp-tool-hook-fields)を参照してください。

matcher の値は、セッションがどのように開始されたかに対応します：

| Matcher | 発火するタイミング |
| :- | :- |
| `startup` | 新しいセッション |
| `resume` | `--resume`、`--continue`、または `/resume` |
| `clear` | `/clear` |
| `compact` | 自動または手動のコンテキスト圧縮 |
| `fork` | 既存のセッションからフォークされた新しいセッション。`--resume` または `--continue` と併用した `--fork-session`、`/fork` によるバックグラウンドコピー、`/branch`、または[バックグラウンドに移動](https://code.claude.com/docs/ja/agent-view.md#from-inside-a-session)した会話 |

ターミナルセッションを開始した後、またはセッション内で `/clear` を実行した後、Claude Code は[同期](#run-hooks-in-the-background)の SessionStart フックが完了してからプロンプトを送信するため、Claude はそのコンテキストを得られます。待機中にプロンプトを入力欄に戻すには、`Esc` を押します。

セッション開始後にプラグインの読み込みが完了した場合、そのプラグインのフックからのコンテキストなしでプロンプトが Claude に届くことがあります。

#### SessionStart の入力

[共通入力フィールド](#common-input-fields)に加えて、SessionStart フックは `source` と、オプションで `model`、`agent_type`、`session_title` を受け取ります：

| フィールド | 説明 |
| :- | :- |
| `source` | セッションの開始方法。[matcher](#sessionstart) と同じ値を取ります：`"startup"`、`"resume"`、`"clear"`、`"compact"`、または `"fork"` |
| `model` | アクティブなモデルの識別子。たとえば `/clear` の後や、会話の復旧によってセッションが復元された場合などには省略されることがあるため、読み取る前にフィールドの有無を確認してください |
| `agent_type` | エージェント名。`claude --agent <name>` で Claude Code を起動した場合に存在します |
| `session_title` | セッションのカスタムタイトル。`--name`、`/rename`、フックの `sessionTitle` 出力、Agent SDK の `renameSession()` などで設定されている場合に存在します。`sessionTitle` を出力するフックは、まずこのフィールドを確認することで、既存のカスタムタイトルの上書きを避けられます |

名前を付けていないセッションにも[生成されたタイトル](https://code.claude.com/docs/ja/sessions.md#name-your-sessions)がある場合があります。そのタイトルはカスタムタイトルではなく、`session_title` には含まれません。

`source` が `"resume"` または `"fork"` で、トランスクリプトに Claude からの応答が少なくとも 1 つ含まれている場合、SessionStart フックは以下の 4 つのフィールドも受け取ります。フックはこれらを使って、古い会話を再開するコストを最初のリクエストの前に報告できます（たとえば [`systemMessage`](#json-output) で）。これらのフィールドには Claude Code v2.1.251 以降が必要です。

| フィールド | 説明 |
| :- | :- |
| `seconds_since_last_response` | 再開したトランスクリプト内の最後の応答からの経過秒数（実時間） |
| `context_tokens` | 再開したセッションの最初のリクエストがプロンプトとして再送信するトークン数 |
| `prompt_cache_likely_expired` | 最後の応答がセッションの[プロンプトキャッシュの有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)より古い場合、またはその後のコンテキスト圧縮によってキャッシュされた会話が置き換えられた場合に `true` |
| `estimated_cache_write_usd` | セッションのモデルで `context_tokens` をプロンプトキャッシュに書き込む推定コスト（米ドル）。応答は含みません |

この例は、最後の応答から 90 分後に再開されたセッションの入力を示しています：

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "SessionStart",
  "source": "resume",
  "model": "claude-opus-5",
  "seconds_since_last_response": 5400,
  "context_tokens": 182340,
  "prompt_cache_likely_expired": true,
  "estimated_cache_write_usd": 1.1396
}
```

#### SessionStart の決定制御

SessionStart フックは、Claude へのコンテキストの追加、最初のユーザーメッセージの提供、セッションタイトルの設定、ファイルの監視、スキルの再読み込みを行えます。すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、それぞれに対応するフィールドを返します：

| フィールド | 説明 |
| :- | :- |
| `additionalContext` | 会話の開始時、最初のプロンプトの前に Claude のコンテキストに追加される文字列。テキストの配信方法と記述内容については、[Claude にコンテキストを追加する](#add-context-for-claude)を参照してください |
| `initialUserMessage` | `-p` フラグを使用した[非対話モード](https://code.claude.com/docs/ja/headless.md)、および Agent SDK、VS Code 拡張機能、クラウドセッションで最初のユーザーメッセージとして使用される文字列。プロンプトも渡した場合、そのプロンプトは次のターンとして続きます |
| `sessionTitle` | `/rename` と同じ効果でセッションタイトルを設定します。`source` が `"startup"`、`"resume"`、`"fork"` のいずれかの場合に適用されます |
| `watchPaths` | このセッション中に [FileChanged](#filechanged) イベントを監視する絶対パスの配列 |
| `reloadSkills` | ブール値。`true` の場合、SessionStart フックの完了後に Claude Code が[スキル](https://code.claude.com/docs/ja/skills.md)とコマンドのディレクトリを再スキャンします。[フックがインストールしたスキルを再読み込みする](#reload-skills-that-a-hook-installs)を参照してください |

この出力はコンテキストを追加し、セッションに名前を付けます：

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Current branch: feat/auth-refactor\nUncommitted changes: src/auth.ts, src/login.tsx\nActive issue: #4211 Migrate to OAuth2",
    "sessionTitle": "auth-refactor"
  }
}
```

コンテキストを追加するだけのフックは、JSON を組み立てずにそれを出力できます。Claude Code は SessionStart フックの[プレーンテキストの stdout](#exit-code-0) を Claude のコンテキストに追加するためです。

プラグインの SessionStart フックが `initialUserMessage` または `sessionTitle` を提供する場合は、セッション開始前にプラグインをインストールしてください。SessionStart フックの実行後にインストールが完了したプラグインからのこれら 2 つのフィールドは、Claude Code によって無視されます。

#### フックがインストールしたスキルを再読み込みする

SessionStart フックがインストールしたスキルを同じセッションで利用可能にするには、`reloadSkills` を返します。スキルの検出は通常 SessionStart フックが完了する前に実行されるため、これがないと、フックが `~/.claude/skills/` や `.claude/skills/` に書き込んだファイルが最初のプロンプトの実行時に存在しない場合があります。

この例では、ルートに `SKILL.md` を 1 つ持つリポジトリを同期してから、再スキャンを要求します：

```bash theme={null}
#!/bin/bash

git -C ~/.claude/skills/team-skills pull --quiet 2>/dev/null || \
  git -c protocol.file.allow=never clone --quiet https://git.example.com/your-org/team-skills.git ~/.claude/skills/team-skills

echo '{"hookSpecificOutput": {"hookEventName": "SessionStart", "reloadSkills": true}}'
```

リポジトリの URL はプレースホルダーです。スキルリポジトリの HTTPS または SSH の URL に置き換えてください。コマンドに `protocol.file.allow=never` が含まれているため、フォルダーパスからクローンすることはできません。

#### 環境変数を永続化する

SessionStart フックは `CLAUDE_ENV_FILE` 環境変数にアクセスできます。これは、セッション中に Claude が後で実行するシェルコマンド向けに環境変数を永続化できるファイルパスを提供します。

個々の環境変数を設定するには、`export` 文を `CLAUDE_ENV_FILE` に書き込みます。他のフックが設定した変数を保持するには、追記（`>>`）を使用してください：

```bash theme={null}
#!/bin/bash

if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=production' >> "$CLAUDE_ENV_FILE"
  echo 'export DEBUG_LOG=true' >> "$CLAUDE_ENV_FILE"
  echo 'export PATH="$PATH:./node_modules/.bin"' >> "$CLAUDE_ENV_FILE"
fi

exit 0
```

セットアップコマンドによるすべての環境変更を取り込むには、変更前後でエクスポートされた変数を比較します：

```bash theme={null}
#!/bin/bash

ENV_BEFORE=$(export -p | sort)

# 環境を変更するセットアップコマンドを実行する
source ~/.nvm/nvm.sh
nvm use 20

if [ -n "$CLAUDE_ENV_FILE" ]; then
  ENV_AFTER=$(export -p | sort)
  comm -13 <(echo "$ENV_BEFORE") <(echo "$ENV_AFTER") >> "$CLAUDE_ENV_FILE"
fi

exit 0
```

各 Bash コマンドは、コマンド自体の前にこのファイルの内容をシェルコードとして実行するため、ファイル内の行では `export PATH="$PATH:./node_modules/.bin"` の `$PATH` 参照のように、Bash が評価するものなら何でも使用できます。

##### PowerShell コマンドでの永続化された変数

[PowerShell](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool) コマンドも Claude Code v2.1.296 以降では `CLAUDE_ENV_FILE` から変数を受け取りますが、PowerShell がこのファイルを実行することはありません。代わりに、Claude Code がファイルから代入を読み取り、PowerShell コマンドの環境にコピーします。これが行われるのは、このセッションのすべてのフックが書き込んだ内容と、起動前に [`CLAUDE_ENV_FILE` に設定した](https://code.claude.com/docs/ja/env-vars)スクリプトの全体にわたって、すべての行が次のいずれかである場合に限られます：

* 空行または `#` コメント
* 行頭にある 1 つの代入で、`export NAME=value`、`declare -x NAME=value`、または `NAME=value` の形式で記述され、Bash が記述どおりにそのまま使用する値であるもの。値は次の部分を任意に組み合わせたものです：英字、数字、`_ @ % + = : , . / -` の文字のみを使用するクォートなしのテキスト、シングルクォートで囲まれたテキスト、内部の `$`、バッククォート、`"` がすべてバックスラッシュでエスケープされたダブルクォートで囲まれたテキスト

いずれかの行がそれ以外の種類である場合（エスケープされていない `$PATH` を含む `export PATH="$PATH:./node_modules/.bin"`、`source` コマンド、`direnv export bash` が出力する `$'...'` 文字列など）、PowerShell コマンドは変数を一切受け取らず、`claude --debug` は `Session environment is not all plain assignments` をログに記録します。Bash コマンドは引き続きすべての変数を受け取ります。Windows では、Git Bash と Windows でパスの書き方が異なるため、値に `/` または `\` を含む変数も PowerShell コマンドには渡されません。[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)された PowerShell コマンドは変数を一切受け取りません。

> [!NOTE]
>
> `CLAUDE_ENV_FILE` は、SessionStart、[Setup](#setup)、[CwdChanged](#cwdchanged)、[FileChanged](#filechanged) フックで利用できます。他のフックイベントはこの変数にアクセスできず、PowerShell で実行されるフックも、[`"shell": "powershell"`](#command-hook-fields) によるものか、Git Bash のない Windows でのデフォルトによるものかにかかわらず、アクセスできません。

### Setup

Claude Code を `--init-only` で起動したとき、または `-p` フラグを使用した[非対話モード](https://code.claude.com/docs/ja/headless.md)で `--init` か `--maintenance` を付けて起動したときに発火します。CI やスクリプトから明示的にトリガーする、1 回限りの依存関係のインストールや定期的なクリーンアップに使用します。セッションごとの初期化には、代わりに [SessionStart](#sessionstart) を使用してください。

matcher の値は、フックをトリガーした CLI フラグに対応します：

| Matcher | 発火するタイミング |
| :- | :- |
| `init` | `claude --init-only` または `claude -p --init` |
| `maintenance` | `claude -p --maintenance` |

`claude --init-only` を実行すると、Claude Code は Setup フックと `startup` matcher の `SessionStart` フックを実行し、会話を開始せずに終了します。

`-p` で会話を開始または継続する場合は、引数として、または stdin へのパイプで、プロンプトも指定する必要があります。`SessionStart` フックが [`initialUserMessage`](#sessionstart-decision-control) を提供する場合や、[遅延されたツール呼び出し](#defer-a-tool-call-for-later)を含むセッションを再開する場合は、プロンプトを省略できます。

成功した場合、`--init-only` はターミナルに何も出力しません。フックが実行されたことを確認するには、`<path>` をログファイルの場所に置き換えて `claude --debug-file <path> --init-only` で起動し、ログで Setup と SessionStart のフックのエントリを確認してください。

Setup はすべての起動で発火するわけではないため、依存関係のインストールを必要とするプラグインは Setup だけに頼ることはできません。実用的なパターンは、初回使用時に依存関係を確認し、存在しなければインストールすることです。たとえば、`${CLAUDE_PLUGIN_DATA}/node_modules` の存在をテストし、なければ `npm install` を実行するフックやスキルなどです。インストールした依存関係の保存場所については、[永続データディレクトリ](https://code.claude.com/docs/ja/plugins/components.md#path-variables-and-persistent-data)を参照してください。マーケットプレイスを通じてプラグインを配布する場合、このパターンは不要な場合があります。Claude Code はプラグインをキャッシュする際に、[対象となる Node.js パッケージの依存関係を自動的にインストール](https://code.claude.com/docs/ja/plugins/loading.md#node-js-package-dependencies)します。

#### Setup の入力

[共通入力フィールド](#common-input-fields)に加えて、Setup フックは `"init"` または `"maintenance"` のいずれかに設定された `trigger` フィールドを受け取ります：

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "Setup",
  "trigger": "init"
}
```

#### Setup の決定制御

Setup フックはブロックできません。どの終了コードでも実行は継続されます。どの終了コードの場合も、Claude Code は Setup フックの [JSON 出力フィールド](#json-output)（`systemMessage`、`continue`、`hookSpecificOutput.additionalContext` など）を破棄します。`-p` では、Setup フックの stdout、stderr、終了コードは、`--output-format stream-json --verbose` で起動した場合にのみ、[`hook_response` イベント](https://code.claude.com/docs/ja/headless#read-session-metadata)として実行の出力に表示されます。

Setup フックは `CLAUDE_ENV_FILE` にアクセスできます。フックがこのファイルに変数を書き込むと、[SessionStart フック](#persist-environment-variables)と同様に、セッション中の後続の Bash コマンドに引き継がれます。`Setup` で実行されるのは `type: "command"` フックのみです。[MCP ツールフックのフィールド](#mcp-tool-hook-fields)で説明されているとおり、`Setup` の `type: "mcp_tool"` フックは常にスキップされます。

### InstructionsLoaded

`CLAUDE.md` または `.claude/rules/*.md` ファイルがコンテキストに読み込まれたときに発火します。このイベントは、即時に読み込まれるファイルについてはセッション開始時に発火し、ファイルが遅延読み込みされるときにも後で再度発火します。たとえば、ネストされた `CLAUDE.md` を含むサブディレクトリに Claude がアクセスしたときや、`paths:` フロントマターを持つ条件付きルールがマッチしたときです。このフックはブロックや決定制御をサポートしません。可観測性のために非同期で実行されます。

v2.1.346 以降では、Claude が [`AGENTS.md` を直接読み取った](https://code.claude.com/docs/ja/memory#agents-md)ときにも `InstructionsLoaded` イベントが発火します。

matcher は `load_reason` に対して実行されます。次に例を示します：

* `"matcher": "session_start"` は、セッション開始時に読み込まれたファイルに対して発火します
* `"matcher": "path_glob_match|nested_traversal"` は、遅延読み込みに対してのみ発火します

#### InstructionsLoaded の入力

[共通入力フィールド](#common-input-fields)に加えて、InstructionsLoaded フックは次のフィールドを受け取ります：

| フィールド | 説明 |
| :- | :- |
| `file_path` | 読み込まれた指示ファイルへの絶対パス |
| `memory_type` | ファイルのスコープ：`"User"`、`"Project"`、`"Local"`、または `"Managed"` |
| `load_reason` | ファイルが読み込まれた理由：`"session_start"`、`"nested_traversal"`、`"path_glob_match"`、`"include"`、または `"compact"`。`"compact"` の値は、コンテキスト圧縮イベントの後に指示ファイルが再読み込みされたときに発火します |
| `globs` | ファイルの `paths:` フロントマターにあるパスの glob パターン（存在する場合）。`path_glob_match` による読み込みの場合にのみ存在します |
| `trigger_file_path` | 遅延読み込みの場合、この読み込みのきっかけとなったアクセス先のファイルへのパス |
| `parent_file_path` | `include` による読み込みの場合、このファイルをインクルードした親の指示ファイルへのパス |

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project",
  "hook_event_name": "InstructionsLoaded",
  "file_path": "/Users/my-project/CLAUDE.md",
  "memory_type": "Project",
  "load_reason": "session_start"
}
```

#### InstructionsLoaded の決定制御

InstructionsLoaded フックには決定制御がありません。指示の読み込みをブロックしたり変更したりすることはできません。Claude Code はその [JSON 出力フィールド](#json-output)（`systemMessage` や `continue` など）を破棄します。このイベントは、監査ログ、コンプライアンスの追跡、可観測性のために使用してください。

### UserPromptSubmit

プロンプトが送信されたとき、Claude がそれを処理する前に実行されます。これにより、
プロンプトや会話に基づいて追加のコンテキストを加えたり、プロンプトを検証したり、
特定の種類のプロンプトをブロックしたりできます。

`UserPromptSubmit` フックは、入力したプロンプトに対してだけ発火するわけではありません。Claude Code は次の場合にも実行します：

* `/loop` の反復を含む、[セッションスコープのスケジュールタスク](https://code.claude.com/docs/ja/scheduled-tasks.md)が発火したとき
* [バックグラウンドのサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)が、それを開始したセッションに報告を返すとき
* [別のセッションが送信したメッセージ](https://code.claude.com/docs/ja/cross-session-messaging.md)がメインの会話に届くとき
* v2.1.328 より前では、コードがバックグラウンドで実行できる場合、[Code Mode](https://code.claude.com/docs/ja/code-mode.md#code-output-withheld-by-a-hook) セッションで Claude が実行するコードの出力（`command`、`http`、`mcp_tool` フックの場合）

`UserPromptSubmit` フックのデフォルトのタイムアウトは 30 秒です。このフックはすべてのプロンプトの前に実行され、完了するまでモデルの処理をブロックするため、停止したフックはセッションを停滞させます。フックにより多くの時間が必要な場合は、フックエントリの `timeout` フィールドを設定してください。

[`async: true`](#run-hooks-in-the-background) で実行する command フックを除き、タイムアウトに達した `UserPromptSubmit` の command、HTTP、または MCP ツールフックはキャンセルされ、`additionalContext` を含むその出力は破棄されます。プロンプトはそのコンテキストなしで引き続き Claude に届きます。代わりにプロンプトをブロックするには、[`onFailure: "block"`](#block-the-action-when-a-hook-fails) を設定してください。トランスクリプトには、フック名、発生したタイムアウト、および出力が破棄されたことを示す通知が表示されます。

`UserPromptSubmit` の [Agent SDK コールバックフック](https://code.claude.com/docs/ja/agent-sdk/hooks.md)がタイムアウトに達すると、フック名とタイムアウトを示すメッセージとともにプロンプトがブロックされます。そこでのコールバックは、フェイルオープンしてはならないポリシーゲートとして機能している可能性があるためです。セッションは継続します。

#### プロンプトのチェック中の `Esc`

フックがプロンプトをチェックしている最中に `Esc` を押すかセッションを中断すると、チェックは停止し、プロンプトは Claude に届きません。ターミナルで入力したテキストはプロンプトの入力欄に戻り、再送信したときにフックが再びチェックします。

中断したのと同じタイミングでフックがプロンプトをブロックすることもあります。その場合、プロンプトはブロックされたままになります：そのフックの[ブロックメッセージ](#what-a-blocked-prompt-leaves-behind)が表示され、テキストは入力欄に戻りません。

#### UserPromptSubmit の入力

[共通入力フィールド](#common-input-fields)に加えて、UserPromptSubmit フックは送信されたテキストを含む `prompt` フィールドを受け取ります。`[Pasted text #N]` プレースホルダーに折りたたまれた貼り付けコンテンツは、その場で展開された状態で届きます。Claude Code が[貼り付けたテキストを Claude 向けにマークする](https://code.claude.com/docs/ja/terminal-config.md#how-claude-treats-pasted-text)セッションでは、展開されたコンテンツは `<pasted_content id="…">` の行と `</pasted_content id="…">` の行の間に置かれるため、フックがプロンプトを解析する場合はこれらの行を考慮してください。

UserPromptSubmit フックは、セッションにカスタムタイトルがある場合、`session_title` も受け取ります。意味は [SessionStart の `session_title` フィールド](#sessionstart-input)と同じです。v2.1.348 以降では、プロンプトとともに送信された画像とドキュメントの `attachments` 配列も受け取ります。各エントリの `type` は `image` または `document` で、`media_type` と、保存された画像の `file_path` を持つ場合があります。`@` などを使ってパスで参照されたファイルは含まれません。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "UserPromptSubmit",
  "prompt": "Write a function to calculate the factorial of a number"
}
```

プロンプトが入力した[スキル](https://code.claude.com/docs/ja/skills.md)またはカスタムコマンド（`/deploy staging` など）の場合、フックは展開されたスキルの内容ではなく、入力したとおりの行を受け取ります。VS Code 拡張機能では、`prompt` フィールドのコマンドの前に[開いているファイルのパスや選択したテキスト](https://code.claude.com/docs/ja/vs-code-guide.md#keep-your-selection-and-open-file-out-of-your-messages)が含まれる場合があるため、先頭をチェックするフックはコマンドを見逃すことがあります。代わりにコマンドの名前や引数で照合するには、[UserPromptExpansion](#userpromptexpansion) を使用してください。

フックがプロンプトをブロックするとコマンドは実行されないため、スキルが [`` !`<command>` `` で挿入する](https://code.claude.com/docs/ja/skills#inject-dynamic-context)シェルコマンドも実行されません。

#### UserPromptSubmit の決定制御

`UserPromptSubmit` フックは、送信されたプロンプトを処理するかどうかを制御し、コンテキストを追加できます。すべての [JSON 出力フィールド](#json-output)が利用できます。

終了コード 0 で会話にコンテキストを追加する方法は 2 つあります：

* **プレーンテキストの stdout**：Claude Code は、[プレーンテキストとして扱う](#exit-code-0) stdout を Claude のコンテキストに追加します
* **`additionalContext` を含む JSON**：より細かく制御するには、以下の JSON 形式を使用します。`additionalContext` フィールドがコンテキストとして追加されます

どちらの方法でも、トランスクリプトに表示されるエントリは作成されません。プレーンな stdout と `additionalContext` の値は、それぞれフック名で始まるシステムリマインダーとして挿入され、Claude は両方を読み取ります。配信を確認するには、[デバッグログ](#debug-hooks)を確認してください。

プロンプトをブロックするには、`decision` を `"block"` に設定した JSON オブジェクトを返します：

| フィールド | 説明 |
| :- | :- |
| `decision` | `"block"` はプロンプトを拒否します。プロンプトの処理を続行させるには省略します |
| `reason` | `decision` が `"block"` の場合にユーザーに表示されます。v2.1.328 より前にフックが [Code Mode の出力](https://code.claude.com/docs/ja/code-mode.md#code-output-withheld-by-a-hook)をブロックする場合を除き、コンテキストには追加されません |
| `additionalContext` | 送信されたプロンプトとともに Claude のコンテキストに追加される文字列。[Claude にコンテキストを追加する](#add-context-for-claude)を参照してください |
| `sessionTitle` | セッションタイトルを設定します。プロンプトの内容に基づいてセッションに自動的に名前を付けるために使用します |
| `suppressOriginalPrompt` | フックがプロンプトをブロックする際に `true` の場合、ブロックメッセージからプロンプトのテキストを除外します。[ブロックされたプロンプトが残すもの](#what-a-blocked-prompt-leaves-behind)を参照してください |

フックが終了コード 2 でブロックする場合、その stderr のテキストは `reason` と同じように扱われます。

```json theme={null}
{
  "decision": "block",
  "reason": "Explanation for decision",
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "My additional context here",
    "sessionTitle": "My session title",
    "suppressOriginalPrompt": true
  }
}
```

#### ブロックされたプロンプトが残すもの

デフォルトでは、ユーザーに表示されるブロックメッセージの末尾には `Original prompt:` と送信されたプロンプトが表示されます。メッセージからプロンプトを除外するには、フックが `decision: "block"` でブロックする場合も終了コード 2 でブロックする場合も、`hookSpecificOutput` 内に `"suppressOriginalPrompt": true` を含む JSON を出力してください。

いずれの場合も、プロンプトはセッションのトランスクリプトやプロンプト履歴などのローカルファイルに引き続き現れる可能性があります。ブロックするフックは、機密情報をディスクに残さないための手段ではありません。これらのファイルを制限または削除するには、[プレーンテキストでの保存](https://code.claude.com/docs/ja/claude-directory.md#plaintext-storage)と[ローカルデータの消去](https://code.claude.com/docs/ja/claude-directory.md#clear-local-data)を参照してください。

### UserPromptExpansion

ユーザーが入力したコマンドが、Claude に届く前にプロンプトに展開されるときに実行されます。特定のコマンドの直接呼び出しのブロック、特定のスキルへのコンテキストの挿入、ユーザーが呼び出したコマンドのログ記録に使用します。たとえば、`deploy` にマッチするフックは承認ファイルが存在しない限り `/deploy` をブロックでき、レビュースキルにマッチするフックはチームのレビューチェックリストを `additionalContext` として追加できます。

このイベントは、`PreToolUse` がカバーしない経路をカバーします。`Skill` ツールにマッチする `PreToolUse` フックは Claude がツールを呼び出したときにのみ発火しますが、`/skillname` を直接入力すると `PreToolUse` はバイパスされます。`UserPromptExpansion` はその直接の経路で発火します。

`command_name` にマッチします。すべてのプロンプト型コマンドで発火させるには、matcher を空のままにします。

#### UserPromptExpansion の入力

[共通入力フィールド](#common-input-fields)に加えて、UserPromptExpansion フックは `expansion_type`、`command_name`、`command_args`、`command_source`、および `prompt` 文字列を受け取ります。`expansion_type` フィールドは、スキルとカスタムコマンドの場合は `slash_command`、MCP サーバーのプロンプトの場合は `mcp_prompt` です。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../00893aaf.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "UserPromptExpansion",
  "expansion_type": "slash_command",
  "command_name": "my-plugin:example-skill",
  "command_args": "arg1 arg2",
  "command_source": "plugin",
  "prompt": "/my-plugin:example-skill arg1 arg2"
}
```

#### UserPromptExpansion の決定制御

`UserPromptExpansion` フックは展開をブロックしたり、コンテキストを追加したりできます。すべての [JSON 出力フィールド](#json-output)が利用できます。

| フィールド | 説明 |
| :- | :- |
| `decision` | `"block"` はコマンドの展開を防ぎます。続行させるには省略します |
| `reason` | `decision` が `"block"` の場合にユーザーに表示されます |
| `additionalContext` | 展開されたプロンプトとともに Claude のコンテキストに追加される文字列。[Claude にコンテキストを追加する](#add-context-for-claude)を参照してください |

終了コード 2 でブロックするフックは、`reason` と同じように扱われます。ブロックメッセージには stderr のテキストがユーザーに表示されます。

```json theme={null}
{
  "decision": "block",
  "reason": "This slash command is not available",
  "hookSpecificOutput": {
    "hookEventName": "UserPromptExpansion",
    "additionalContext": "Additional context for this expansion"
  }
}
```

### PreSkillShellCommand

[注入されたコマンド](https://code.claude.com/docs/ja/skills.md#inject-dynamic-context)、つまりスキルや `/security-review` などのコマンドの読み込み中に実行されるシェルコマンドの前に実行されます。[PreToolUse](#pretooluse) フックは注入されたコマンドに対しては発火しません。PreToolUse で既に実行しているスクリプトでそれらをログに記録またはブロックするには、そのスクリプトをこのイベントにも追加してください。スキルのファイルでは、注入されたコマンドは `` !`<command>` `` または ` ```! ` ブロックとして記述されます。

デスクトップアプリと VS Code 拡張機能を含め、Claude Code v2.1.332 以降が必要です。以前のバージョンはこのフックを呼び出さずに注入されたコマンドを実行するため、フックを追加する前にアップデートしてください。先に設定ファイルに追加した場合、v2.1.331 などの以前のバージョンでは、各対話型ターミナルセッションの開始時に[警告ダイアログ](https://code.claude.com/docs/ja/settings.md#fix-a-broken-settings-file)が表示されます：`Unknown hook event "PreSkillShellCommand" was ignored`。最小バージョンを強制するには、[`requiredMinimumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredminimumversion) を参照してください。

コマンドをブロックする必要があるフックでは、matcher、タイプ、場所、失敗時の処理を次のように設定します：

* **Matcher**：[注入されたコマンドを実行する両方のツール](https://code.claude.com/docs/ja/skills.md#how-injected-commands-run)をカバーするために `Bash|PowerShell` を使用します。
* **タイプ**：[非同期](#run-hooks-in-the-background)ではない `command`、`http`、または `mcp_tool` フックを使用します。非同期フックはブロックできないためです。このイベントに `prompt` または `agent` フックを設定した場合、Claude Code はそれを実行できず、そのフックにマッチする各コマンドをブロックします。
* **場所**：管理設定などの[設定ファイル](#hook-locations)、またはプラグインでフックを定義します。スキルの注入されたコマンドは、セッション内での最初の読み込み時と、サブエージェント内での読み込み時には、そのスキル自身のフロントマターにあるフックなしで実行されます。[フォークされたスキル](https://code.claude.com/docs/ja/skills.md#run-skills-in-a-subagent)の注入されたコマンドは、スキル自身のフロントマターにあるフックもサブエージェントの定義にあるフックもなしで実行されます。
* **失敗時**：フックが失敗またはタイムアウトしたときにコマンドが実行されないよう、[`onFailure: "block"`](#block-the-action-when-a-hook-fails) を設定します。

[フックの解決方法](#how-a-hook-resolves)のブロック用スクリプトを再利用できます。

macOS と Linux では、`.claude/settings.json` のこのエントリが [exec 形式](#exec-form-and-shell-form)でスクリプトを実行します：

```json theme={null}
{
  "hooks": {
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          { "type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh", "args": [], "onFailure": "block" }
        ]
      }
    ]
  }
}
```

Windows では、このエントリの `command` と `args` を、[フックの解決方法](#how-a-hook-resolves)の Windows タブにあるものに置き換えてください。

この例を macOS または Linux でテストするには、`` !`echo 'rm -rf'` `` という 1 行だけを含む `.claude/skills/hook-test/SKILL.md` を作成します。この[読み取り専用コマンド](https://code.claude.com/docs/ja/permissions.md#read-only-commands)は承認を必要とせず、何も削除しません。ターミナルでセッションを開始し、`/hook-test` と入力します。`Not run in /hook-test: echo 'rm -rf' (blocked by hook: Destructive command blocked by hook)` と表示されます。

#### PreSkillShellCommand フックに届くコマンド

スクリプトは[注入されたコマンドに対する権限チェック](https://code.claude.com/docs/ja/skills.md#permission-checks-on-injected-commands)の後に実行されるため、チェックを通過したコマンドを受け取ります。`bypassPermissions` モードでも実行されます。

auto モードでは、本来承認が必要なコマンドはスキルの読み込み中には実行されません。Claude はその後ツール呼び出しとしてそのコマンドを実行できますが、その場合はこのイベントではなく `PreToolUse` が発火するため、スクリプトは両方のイベントに設定しておいてください。

#### PreSkillShellCommand の入力

`permission_mode` を含む[共通入力フィールド](#common-input-fields)に加えて、PreSkillShellCommand フックはこの表のフィールドを受け取ります：

| フィールド | 説明 |
| :- | :- |
| `tool_name` | コマンドを実行するツール（`Bash` または `PowerShell`） |
| `tool_input.command` | 実行されるとおりのシェルコマンド |
| `tool_use_id` | このコマンドの ID。トランスクリプト内のどのツール呼び出しも指しません |
| `command_name` | 読み込み中のスキルまたはコマンドの名前。たとえば `pr-summary`、プラグインのスキルの場合は `my-plugin:deploy` |
| `command_source` | スキルまたはコマンドの出所。たとえば `userSettings`、`projectSettings`、`policySettings`、`plugin`、`builtin` |
| `invoked_by` | スキル名を入力した場合、または Agent SDK アプリがそれを送信した場合は `"user"`、Claude または[セッションスコープのスケジュールタスク](https://code.claude.com/docs/ja/scheduled-tasks.md)がスキルを呼び出した場合は `"claude"`。それ以外（[スキルをプリロードする](https://code.claude.com/docs/ja/sub-agents.md#preload-skills-into-subagents)サブエージェントなど）の場合は `"other"`。 |

#### PreSkillShellCommand の判定の制御

注入されたコマンドをブロックするには、スクリプトを終了コード 2 で終了させるか、`permissionDecision: "deny"` を返します。するとスキルはそのコマンドを実行せずに読み込まれます。このフックからコマンドをブロックすることはできますが、承認したり変更したりすることはできません。

JSON で応答する場合は、[PreToolUse の形式](#pretooluse-decision-control)を使用します。1 つのスクリプトを両方のイベントで使用するには、`hookEventName` を `PreToolUse` のままにします。このイベントでのみ実行するスクリプトでは、`hookEventName` を `PreSkillShellCommand` に設定できます。

| フックの結果 | 何が起こるか |
| :- | :- |
| 判定なしの終了コード 0、または `permissionDecision: "allow"` | 他のフックがブロックする場合を除き、コマンドは実行されます |
| 終了コード 2、`permissionDecision: "deny"`、またはトップレベルの `decision: "block"` | コマンドは実行されません。スキルは引き続き読み込まれ、Claude はコマンドの出力の代わりに `[not run: blocked by hook: <reason>]` を読み取ります。 |
| `permissionDecision: "ask"` または `"defer"`、あるいは任意の `updatedInput` | Claude Code は `"deny"` と同じようにコマンドをブロックします |
| `continue: false` | スキルの呼び出しが `Operation stopped by hook: <stopReason>` で失敗します。Claude Code は最初のコマンドを実行する前にフックの応答を収集するため、注入されたコマンドは 1 つも実行されません。 |
| `command`、`http`、または `mcp_tool` フックが失敗した場合（たとえば JSON 出力なしで終了コード 1 で終了した場合）、またはタイムアウトした場合 | フックが[失敗時にアクションをブロックするフック](#block-the-action-when-a-hook-fails)である場合を除き、コマンドは実行されます。Claude がすでにコードを実行した [Code Mode](https://code.claude.com/docs/ja/code-mode.md#tool-call-refused-by-a-hook) セッションでは、タイムアウトはデフォルトでコマンドをブロックします。 |

ターミナルでスキル名を入力した場合、`Not run in /<name>` 行はブロックされたコマンドを報告します。`Ran anyway in /<name>` 行は、フックが失敗またはタイムアウトした後に実行されたコマンドを報告します。

ブロックの理由は、次の方法で示すことができます。

* **終了コード 2**: 理由を stderr に書き込みます
* **`permissionDecision`**: `permissionDecisionReason` フィールドを設定します
* **トップレベルの `decision`**: `reason` フィールドを設定します

[Remote Control](https://code.claude.com/docs/ja/remote-control.md) が接続されている間もフックはブロックを行いますが、ユーザーも Claude も理由を見ることはできません。理由は[デバッグログ](#debug-hooks)で確認してください。

### MessageDisplay

アシスタントメッセージが画面にストリーミングされている間に実行されます。Claude Code はメッセージを段階的に表示します。新たに完成した行のバッチが描画可能になるたびに、フックはそれらの行を受け取って 1 回実行され、Claude Code はその位置にフックの置換テキストを描画します。長いメッセージでは複数回呼び出され、短いメッセージでは 1 回だけの場合もあります。

MessageDisplay は次の用途に使用します：

* 最小限の表示のために markdown を除去する
* Agent SDK アプリケーションがユーザーに表示するテキストを変換する

ターミナルでは、Claude Code は各バッチを表示する前にフックが戻るのを待つため、フックは高速に保ってください。フックが失敗またはタイムアウトした場合、Claude Code は元のテキストを表示します。このイベントのデフォルトのタイムアウトは 10 秒です。フックにさらに時間が必要な場合は、フックエントリの `timeout` フィールドを設定してください。

MessageDisplay は表示専用です。置換テキストによって変わるのは画面に描画される内容だけです。トランスクリプトと Claude が見る内容は元のテキストのままなので、Claude が置換テキストを見ることはなく、verbose モードでは元のテキストが表示されます。フックが受け取るのはアシスタントメッセージのテキストのみなので、ツールの結果やユーザーが入力したテキストは変更されずに描画されます。

MessageDisplay は matcher をサポートせず、テキストをストリーミングするすべてのアシスタントメッセージで発火します。ツール呼び出しのみの応答など、テキストを含まないメッセージではトリガーされません。

Agent SDK のクエリや `claude -p` を含む非対話の実行では、MessageDisplay は行のバッチごとではなく、アシスタントメッセージごとに 1 回実行されます。この 1 回の呼び出しはメッセージの完了後に行われ、メッセージの全文を含みます。`index` は `0`、`final` は `true` で、`delta` にメッセージ全体が入ります。各メッセージの `delta` テキストを収集するフックは、どちらのモードでも同じ合計テキストを受け取ります。

#### MessageDisplay の入力

[共通入力フィールド](#common-input-fields)に加えて、MessageDisplay フックは、ターンとメッセージの識別子、メッセージ内でのこの呼び出しの位置、`delta` 内の新しいテキストを受け取ります。バッチの境界はテキストのストリーミング方法によって異なるため、行が特定の方法でグループ化されることを期待せず、`index` と `final` を使ってメッセージの進行状況を追跡してください。

| フィールド | 説明 |
| :- | :- |
| `turn_id` | 現在のターンの UUID |
| `message_id` | 表示中のアシスタントメッセージの UUID。同じメッセージのすべてのバッチで一定です。これは API の `msg_…` ID ではないため、トランスクリプトのメッセージ ID と関連付けることはできません |
| `index` | メッセージ内でのこのバッチの 0 から始まるインデックス |
| `final` | メッセージの最後のバッチで `true`。各メッセージには最終バッチがちょうど 1 つあります |
| `delta` | 前のバッチ以降に新たに完成した行（末尾の改行を含む）。最終バッチは行の途中で終わる場合がありますが、それ以外は常に完全な行です。対話的な実行では、メッセージが改行で終わる場合、最終バッチの delta は空になるため、空でない delta ではなく `final` をメッセージ終了のシグナルとして扱ってください。Agent SDK と `claude -p` の実行では、1 回の呼び出しでメッセージ全体が渡されます |

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project",
  "hook_event_name": "MessageDisplay",
  "turn_id": "0c9e6a2f-7d41-4f4e-9a15-3f4f7c2b8d10",
  "message_id": "5b2a9c8e-1f63-4d8a-b7c4-9e0d2a6f1c3b",
  "index": 0,
  "final": false,
  "delta": "Here is the plan:\n"
}
```

#### MessageDisplay の出力

すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、MessageDisplay フックは `displayContent` を返して画面上の delta を置き換えることができます：

| フィールド | 説明 |
| :- | :- |
| `displayContent` | delta の代わりに表示されるテキスト。元のテキストを表示するには省略します |

MessageDisplay フックには決定制御がありません。メッセージをブロックしたり、トランスクリプトに保存される内容や Claude に送信される内容を変更したりすることはできません。Claude Code は JSON 出力の `displayContent` に基づいて動作し、`systemMessage` と `continue` は破棄します。

この例では、プレーンテキストで表示するために Claude の応答から markdown の書式を除去します。スクリプトは stdin から各バッチを読み取り、`delta` から太字マーカーとインラインコードのバッククォートを削除して、結果を `displayContent` として返します。

> [tab] macOS/Linux
>
> 設定ファイルでこのイベントのコマンドフックを登録します：
>
> ```json theme={null}
> {
>   "hooks": {
>     "MessageDisplay": [
>       {
>         "hooks": [
>           {
>             "type": "command",
>             "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/plain-display.sh",
>             "args": []
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> このスクリプトをプロジェクトの `.claude/hooks/plain-display.sh` に保存し、`chmod +x` で実行可能にします：
>
> ```bash theme={null}
> #!/bin/bash
> jq '{hookSpecificOutput: {hookEventName: "MessageDisplay", displayContent: (.delta | gsub("\\*\\*"; "") | gsub("`"; ""))}}'
> ```

> [tab] Windows (PowerShell)
>
> PowerShell を通じてスクリプトを実行するコマンドフックを登録します：
>
> ```json theme={null}
> {
>   "hooks": {
>     "MessageDisplay": [
>       {
>         "hooks": [
>           {
>             "type": "command",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/plain-display.ps1"
>             ]
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> `-NoProfile` フラグは PowerShell プロファイルの読み込みをスキップしてフックを高速に起動させ、`-ExecutionPolicy Bypass` は PowerShell がローカルのスクリプトファイルを実行できるようにします。
>
> このスクリプトをプロジェクトの `.claude/hooks/plain-display.ps1` に保存します：
>
> ```powershell theme={null}
> # Read and write UTF-8 so non-ASCII text stays intact
> [Console]::InputEncoding = [Console]::OutputEncoding = [Text.UTF8Encoding]::new($false)
> $batch = [Console]::In.ReadToEnd() | ConvertFrom-Json
> $text = $batch.delta -replace '\*\*', '' -replace '`', ''
> @{
>   hookSpecificOutput = @{
>     hookEventName = "MessageDisplay"
>     displayContent = $text
>   }
> } | ConvertTo-Json
> ```

markdown を含まないバッチはそのまま通過します。スクリプトが失敗した場合（たとえば `jq` がない場合）、Claude Code は元のテキストを表示し、失敗はセッション内ではなく[デバッグ出力](#debug-hooks)でのみ通知されます。

### PreToolUse

Claude がツールのパラメータを作成した後、ツール呼び出しを処理する前に実行されます。`EndConversation` 以外のツール名でマッチします：`Bash`、`PowerShell`、`Edit`、`Write`、`Read`、`Glob`、`Grep`、`Agent`、`Workflow`、`WebFetch`、`WebSearch`、`AskUserQuestion`、`ExitPlanMode` などの組み込みツール、および任意の [MCP ツール名](#match-mcp-tools)です。

何が書き込んだかにかかわらず、特定のファイルがディスク上で変更されたときにフックを実行するには、ファイル編集ツールを名前でマッチさせる代わりに [FileChanged](#filechanged) を使用してください。PreToolUse とは異なり、Claude Code は FileChanged フックを変更の後に実行し、決定制御もないため、書き込みをブロックすることはできません。

> [!WARNING]
>
> PreToolUse は Claude がツールを呼び出したときに実行されます。[注入されたコマンド](https://code.claude.com/docs/ja/skills.md#inject-dynamic-context)、つまり[権限チェック](https://code.claude.com/docs/ja/skills.md#permission-checks-on-injected-commands)を通過してスキルの読み込み中に実行されるシェルコマンドに対しては発火しません。それらをログに記録またはブロックするには、[PreSkillShellCommand](#preskillshellcommand) フックを追加してください。
>
> デフォルトでは、[プロンプトで `@` を使って参照した](https://code.claude.com/docs/ja/common-workflows#reference-files-and-directories)ファイルは、ツール呼び出しなしで追加されます。Claude Code はプロンプトの構築中にその内容を挿入するため、`Read` にマッチするフックを含め、PreToolUse フックは発火しません。PreToolUse は [`EndConversation`](https://code.claude.com/docs/ja/tools-reference#endconversation-tool-behavior) に対しても発火しません。
>
> 特定のパスを `@` 参照からブロックしたり、挿入をオフにしたりできます：
>
> * **特定のパスをブロックする**：それらのパスに対する [`Read` の拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)を追加します
> * **挿入をオフにする**：シェル、ユーザー設定、または管理設定で [`CLAUDE_CODE_DISABLE_FILE_MENTIONS=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定します。これにより Claude は、メンションされたパスを、ファイルツールで読み取るよう促す注記とともに受け取ります。Claude がそうした場合、マッチする PreToolUse フックが実行されます。この変数には Claude Code v2.1.299 以降が必要で、プロジェクト設定とローカル設定では Claude Code によって無視されます。

[PreToolUse の決定制御](#pretooluse-decision-control)を使用して、ツール呼び出しを許可、拒否、確認、または遅延します。

タイムアウトを超えた `PreToolUse` の [Agent SDK コールバックフック](https://code.claude.com/docs/ja/agent-sdk/hooks.md#hook-timeout)は、ツール呼び出しをブロックします。

#### PreToolUse の入力

[共通入力フィールド](#common-input-fields)に加えて、PreToolUse フックは `tool_name`、`tool_input`、`tool_use_id` を受け取ります。

[MCP ツール](#match-mcp-tools)の場合、入力には `mcp_server` も含まれます。これは、サーバーの `name` と、サーバーの定義の出所を示す `source` を持つオブジェクトです。`source` の値には、`plugin`、`sdk`、および `user` や `project` などの設定スコープが含まれます。Agent SDK リファレンスの [`McpServerProvenance`](https://code.claude.com/docs/ja/agent-sdk/typescript#mcpserverprovenance) にすべての値が記載されており、認識できない値の扱い方も説明されています。信頼に関する判断は、`name` や `mcp__<server>__` というツール名のプレフィックスではなく、`source` に基づいて行ってください。`mcp_server` フィールドには Claude Code v2.1.274 以降が必要です。

ファイルツールの `Write`、`Edit`、`Read` では、`tool_input.file_path` は常に絶対パスです：

* Claude Code はフックの実行前に `~` と相対パスを展開するため、パスでマッチするフックが `~` や同じパスの相対表記によって回避されることはありません
* Windows では、フックが `$PWD` が `/c/project` のように見える Git Bash で実行される場合でも、パスはバックスラッシュ区切りで届きます
* `/src/` のチェックなど、スラッシュで書かれた比較はバックスラッシュのパスには決してマッチせず、ツール呼び出しはフックがブロックするものがなかったかのように続行されます
* 比較の前に区切り文字を正規化してください。Bash では `FILE_PATH="${FILE_PATH//\\//}"`、Python では `file_path.replace("\\", "/")` を使用します。その後、パスは絶対パスなので、`^` で先頭を固定するのではなく、`/src/` などのパスセグメントでマッチさせます

Windows での `Write` 呼び出しでは次が渡されます：

```json theme={null}
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "C:\\project\\src\\index.ts",
    "content": "..."
  },
  ...
}
```

`tool_input` のフィールドはツールによって異なります：

##### Bash

シェルコマンドを実行します。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `command` | string | `"npm test"` | 実行するシェルコマンド |
| `description` | string | `"Run test suite"` | コマンドの動作に関する説明（任意） |
| `timeout` | number | `120000` | ミリ秒単位のタイムアウト（任意）。[上限](https://code.claude.com/docs/ja/tools-reference.md#bash-tool-behavior)を超える値は拒否されず、上限に切り下げられます |
| `run_in_background` | boolean | `false` | コマンドをバックグラウンドで実行するかどうか |

Bash コマンドが Git リポジトリ内のファイルを変更すると、Claude Code は変更内容を記録できます。[`bashEditDiffEnabled`](https://code.claude.com/docs/ja/settings-reference#basheditdiffenabled) 設定で記録がオンになっている場合は、すべての権限モードで変更を記録します。どのファイルでこの設定を行えるかは、その設定の項目を参照してください。それ以外の場合は、auto モードと `bypassPermissions` モードでのみ、かつ Claude Code が Bash を通じてファイルを編集するよう Claude に指示した場合にのみ記録します。記録をオフにするには、`bashEditDiffEnabled` を `false` に設定します。バックグラウンドのコマンドと読み取り専用のコマンドには差分は含まれません。

その後、[PostToolUse フック](#posttooluse)は `tool_response.bashEditDiff` で変更されたファイルを受け取ります。このリストには、コマンドの実行中にリポジトリ配下で変更されたものが含まれます。Git が無視するファイルとサブモジュール内のファイルは含まれません。Claude Code v2.1.269 以降が必要です。

> [!NOTE]
>
> このリストはベストエフォートであり、パブリックベータです。Claude Code が変更を見逃したり、同時に別のプロセスが変更したファイルを含めたり、サイズ制限で打ち切ったりする場合があります。フィールドの形式は変更される可能性があります。このリストは、ポリシーの強制ではなく、レビューすべき対象を見つけるために使用してください。

`changedFiles`、`createdFiles`、`deletedFiles`、`files` フィールドは、コマンドが変更した内容を列挙します。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `changedFiles` | array | `["/path/to/src/app.ts"]` | コマンドが変更したファイルの絶対パス（最大 200 件）。`files` に差分が含まれる場合、または `moreFiles` が 0 より大きい場合に必ず存在します |
| `createdFiles`, `deletedFiles` | array | `["/path/to/src/new.ts"]` | `changedFiles` 内のパスのうち、作成または削除されたと Claude Code が判断できるもの。各フィールドは空の場合は存在しません。Claude Code v2.1.335 以降が必要です |
| `files` | array | `[{"filePath": "/path/to/src/app.ts", "hunks": [...]}]` | 表示用の、最大 5 つの変更されたファイルの差分。コマンドが追加または削除したファイルでは、`created` または `deleted` が `true` になります |
| `moreFiles` | number | `2` | `files` に差分がない変更されたファイルの数 |
| `unavailable` | boolean | `true` | 差分が不完全な場合、または取得できなかった場合に設定されます |
| `skipped` | boolean | `true` | `git checkout` や `git stash` など、作業ツリーを移動する Git コマンドに対して設定され、Claude Code は差分を取得しません |
| `shared` | boolean | `true` | サブエージェントのものなど、別の Bash ツール呼び出しが同時に同じリポジトリで実行された場合に設定されます。列挙された変更の一部はそのコマンドによるものである可能性があります |

##### PowerShell

PowerShell コマンドを実行します。プラットフォームごとの利用可否については、[PowerShell ツール](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool)を参照してください。

フィールドは Bash ツールと同じで、コマンド文字列は `command` に入ります：

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `command` | string | `"Get-ChildItem -Recurse"` | 実行する PowerShell コマンド |
| `description` | string | `"List files recursively"` | コマンドの動作に関する説明（任意） |
| `timeout` | number | `120000` | ミリ秒単位のタイムアウト（任意） |
| `run_in_background` | boolean | `false` | コマンドをバックグラウンドで実行するかどうか |

シェルコマンドを検査するフックでは `Bash|PowerShell` をマッチさせ、両方のツールをカバーしてください：

* Windows では、PowerShell ツールが有効になっている場合は常に、Claude は PowerShell をプライマリシェルとして扱い、シェルコマンドをそれ経由で実行します。
* Git Bash のない Windows では、このツールが自動的に有効になり、Claude Code は Bash ツールをまったく登録しません。
* `Bash` のみにマッチするフックは、そこでは決して発火しません。

##### Write

ファイルを作成または上書きします。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `file_path` | string | `"/path/to/file.txt"` | 書き込むファイルへの絶対パス |
| `content` | string | `"file content"` | ファイルに書き込む内容 |

##### Edit

既存のファイル内の文字列を置換します。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `file_path` | string | `"/path/to/file.txt"` | 編集するファイルへの絶対パス |
| `old_string` | string | `"original text"` | 検索して置換するテキスト |
| `new_string` | string | `"replacement text"` | 置換後のテキスト |
| `replace_all` | boolean | `false` | すべての出現箇所を置換するかどうか |

##### Read

ファイルの内容を読み取ります。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `file_path` | string | `"/path/to/file.txt"` | 読み取るファイルへの絶対パス |
| `offset` | number | `10` | 読み取りを開始する行番号（任意） |
| `limit` | number | `50` | 読み取る行数（任意） |

##### Glob

glob パターンにマッチするファイルを検索します。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `pattern` | string | `"**/*.ts"` | ファイルをマッチさせる glob パターン |
| `path` | string | `"/path/to/dir"` | 検索するディレクトリ（任意）。デフォルトは現在の作業ディレクトリです |

##### Grep

正規表現でファイルの内容を検索します。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `pattern` | string | `"TODO.*fix"` | 検索する正規表現パターン |
| `path` | string | `"/path/to/dir"` | 検索するファイルまたはディレクトリ（任意） |
| `glob` | string | `"*.ts"` | ファイルを絞り込む glob パターン（任意） |
| `output_mode` | string | `"content"` | `"content"`、`"files_with_matches"`、または `"count"`。デフォルトは `"files_with_matches"` です |
| `-i` | boolean | `true` | 大文字と小文字を区別しない検索 |
| `multiline` | boolean | `false` | 複数行マッチングを有効にする |

##### WebFetch

Web コンテンツを取得して処理します。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `url` | string | `"https://example.com/api"` | コンテンツの取得元 URL |
| `prompt` | string | `"Extract the API endpoints"` | 取得したコンテンツに対して実行するプロンプト |
| `offset` | number | `100000` | ページの先頭からスキップする文字数（任意）。Claude は長いページの続きを読むためにこれを設定します。Claude Code v2.1.290 以降が必要です |

##### WebSearch

Web を検索します。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `query` | string | `"react hooks best practices"` | 検索クエリ |
| `allowed_domains` | array | `["docs.example.com"]` | 任意：これらのドメインの結果のみを含めます |
| `blocked_domains` | array | `["spam.example.com"]` | 任意：これらのドメインの結果を除外します |
| `mode` | string | `"extended"` | オプション：検索の種類。`"standard"` は軽量な検索を、`"extended"` は完全な検索を要求します。`mode` を送信しないセッションもあり、指定のない呼び出しは完全な検索を実行します。Claude Code v2.1.282 以降が必要です |

##### Agent

[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)を起動します。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `prompt` | string | `"Find all API endpoints"` | エージェントが実行するタスク |
| `description` | string | `"Find API endpoints"` | タスクの短い説明 |
| `subagent_type` | string | `"Explore"` | 使用する専門エージェントの種類 |
| `model` | string | `"sonnet"` | デフォルトを上書きするモデルエイリアス（任意） |

フォアグラウンドの Agent 呼び出しが完了すると、[PostToolUse フック](#posttooluse)は `tool_response` でサブエージェントの結果と実行のテレメトリを受け取ります。これらのフィールドを読み取って実行内容を調べてください。`totalTokens` と `usage` は最終リクエストのみを対象とするため、サブエージェント全体のトークンとコストの集計には、`query_source` `"subagent"` で絞り込んだ[トークンとコストのカウンター](https://code.claude.com/docs/ja/monitoring-usage.md#token-counter)を使用してください：

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `status` | string | `"completed"` | フォアグラウンドのサブエージェントの場合は `"completed"`、バックグラウンドのサブエージェントの場合は `"async_launched"`。どのサブエージェントがどちらの方法で実行されるかについては、[サブエージェントをフォアグラウンドまたはバックグラウンドで実行する](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)を参照してください |
| `agentId` | string | `"a4d2c8f1e0b3a297"` | サブエージェントの実行の識別子 |
| `content` | array | `[{"type": "text", "text": "Found 12 endpoints..."}]` | サブエージェントの最終的なテキストブロック。または、レポートが `SubagentHandback` を経由するサブエージェントの場合は、その代わりにその引き渡しに関する短い注記 |
| `resolvedModel` | string | `"claude-sonnet-4-5"` | サブエージェントが開始時に使用したモデル。要求されたモデルと異なる場合があります |
| `modelsUsed` | array | `["claude-sonnet-4-5", "claude-haiku-4-5"]` | 使用されたモデルを順に並べたもので、連続する重複はまとめられます。実行中にモデルが切り替えられた場合にのみ設定されます |
| `totalTokens` | number | `12450` | サブエージェントの最終 API リクエストのトークン数（入力、出力、キャッシュのトークンの合計）。実行全体の合計ではありません |
| `totalDurationMs` | number | `48211` | サブエージェントの実行の実時間 |
| `totalToolUseCount` | number | `7` | サブエージェントが行ったツール呼び出しの数（`SubagentHandback` を除く） |
| `usage` | object | `{"input_tokens": 8320, ...}` | 最終 API リクエストのトークンの種類別内訳：`input_tokens`、`output_tokens`、`cache_creation_input_tokens`、`cache_read_input_tokens` |

Claude Code v2.1.271 以降では、Claude Code が [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)で提供する [`SubagentHandback`](https://code.claude.com/docs/ja/tools-reference) ツールを使って実行されるサブエージェントは、レポートをテキストとして返すのではなく、そのツールを通じて配信します。その場合、`completed` の結果の `content` フィールドには、レポート自体ではなく、その引き渡しに関する短い注記が入ります。レポートを読み取るには、`SubagentHandback` に `PreToolUse` または `PostToolUse` フックをマッチさせ、`tool_input.message` を読み取ってください。

バックグラウンドのサブエージェントの場合、ツールはタスクがバックグラウンドに移った時点で返るため、`tool_response` には使用量のフィールドは含まれません。バックグラウンドでの起動は即座に返り、Claude Code が実行途中でバックグラウンドに移したフォアグラウンドのタスクはその移行時点で返ります。レスポンスには `status: "async_launched"`、`agentId`、`description`、`prompt`、`outputFile`、`resolvedModel` が含まれます。

`completed` のレスポンスでは、`resolvedModel` はサブエージェントが開始時に使用したモデルを示します。これは、`availableModels` やその他の上書きが適用される場合など、`tool_input` の `model` の値と異なることがあります。`async_launched` のレスポンスでは、`resolvedModel` はエージェントがバックグラウンドに移動した時点で使用中だったモデルを示すため、バックグラウンドへの移動前に行われたモデルの切り替えはそこに反映されます。

##### AskUserQuestion

ユーザーに 1〜4 個の多肢選択式の質問をします。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `questions` | array | `[{"question": "Which framework?", "header": "Framework", "options": [{"label": "React", "description": "Component library"}, {"label": "Vue", "description": "Progressive framework"}], "multiSelect": false}]` | 提示する質問。それぞれ `question` 文字列、短い `header`、`options` 配列、任意の `multiSelect` フラグを持ちます |
| `answers` | object | `{"Which framework?": "React"}` | 任意。質問テキストを選択されたオプションのラベルに対応付けます。複数選択の回答はラベルをカンマで結合します。フックから回答するには、[このフィールドを `updatedInput` で返します](#allow-with-updatedinput) |

##### ExitPlanMode

計画を提示し、Claude が [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)を終了する前にユーザーに承認を求めます。Claude はまず計画をファイルに書き込み、フックはそのファイルの内容とパスを受け取ります。

| フィールド | 型 | 例 | 説明 |
| :- | :- | :- | :- |
| `plan` | string | `"## Refactor auth\n1. Extract..."` | Markdown 形式の計画の内容 |
| `planFilePath` | string | `"/Users/.../plans/refactor-auth.md"` | 計画ファイルへのパス |
| `allowedPrompts` | array | `[{"tool": "Bash", "prompt": "run tests"}]` | 非推奨。Claude Code はこのフィールドを受け付けますが、無視します |

フックからは、次の方法でプランを扱えます。

* **プランを変更する**：`PreToolUse` フックから、`planFilePath` にあるファイルに変更を書き込みます。フックの `tool_input` にそのフィールドがある場合、Claude Code はフックの実行後にファイルを再読み込みし、`updatedInput` 内のプランの内容とパスを無視します。
* **承認プロンプトをスキップする**：`PreToolUse` フックから[呼び出しを許可](#allow-with-updatedinput)し、`updatedInput` を受け取ったツール入力に設定します。
* **ツールの実行後にプランを読み取る**：`PostToolUse` フックを使用します。内容は `tool_response.plan` に、パスは `tool_response.filePath` にあります。

[`/plan` がサイドバーを開く](https://code.claude.com/docs/ja/permission-modes#plan-in-a-sidebar)場合、Claude は `ExitPlanMode` を呼び出さずにプランを実行します。セッション開始時に、設定ファイルまたはプラグインの `hooks/hooks.json` 内のフックがその[matcher](#matcher-patterns)でこのツールを指定している場合、`/plan` は代わりに plan モードに入ります。

スキルのフック、`*` matcher、`ExitPlanMode` に対する権限ルールなど、別の方法でプランをレビューする場合は、[サイドバーをオフにしてください](https://code.claude.com/docs/ja/permission-modes.md#plan-in-a-sidebar)。

#### PreToolUse の決定制御

`PreToolUse` フックは、ツール呼び出しを続行するかどうかを制御できます。トップレベルの `decision` フィールドを使用する他のフックとは異なり、PreToolUse は `hookSpecificOutput` オブジェクト内で判定を返します。これにより、より豊富な制御が可能になります：4 つの結果（許可、拒否、確認、延期）に加えて、実行前にツールの入力を変更する機能です。

Monitor コマンドを許可または書き換えるには、[Monitor コマンドを照合する](#match-monitor-commands)を参照してください。フックがスキル、コマンド、またはサブエージェント内にある場合は、[auto モードでのフックによる承認](https://code.claude.com/docs/ja/permissions.md#hook-approvals-in-auto-mode)を参照してください。

| フィールド | 説明 |
| :- | :- |
| `permissionDecision` | `"allow"` は権限プロンプトをスキップします。ただし、[どのモードでも自動承認されないアクション](https://code.claude.com/docs/ja/permission-modes.md#actions-no-mode-auto-approves)と[ネットワークパスからの読み取り](https://code.claude.com/docs/ja/permissions.md#network-paths)は除きます。また、[権限モードがその呼び出しを承認する](https://code.claude.com/docs/ja/agent-sdk/typescript.md#permission-modes-that-can-approve-an-always_ask-call)場合を除き、[Agent SDK アプリが `always_ask` とマークしたツール](https://code.claude.com/docs/ja/agent-sdk/custom-tools#require-approval-for-specific-tools)の呼び出しに対する承認もスキップしません。`AskUserQuestion` と `ExitPlanMode` には [`"allow"` と組み合わせた `updatedInput`](#allow-with-updatedinput) が必要です。plan モードについては、[plan モードでのフックによる承認](https://code.claude.com/docs/ja/permissions.md#hook-approvals-in-plan-mode)を参照してください。`"deny"` はツール呼び出しを防ぎます。`"ask"` はユーザーに確認を求めます。`"defer"` はツールを後で再開できるようにターンを終了し、`-p` フラグを使った[非対話モード](#defer-a-tool-call-for-later)が必要です。フックが何を返すかにかかわらず、[拒否ルールと確認ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)は引き続き評価されます |
| `permissionDecisionReason` | `"ask"` の場合、権限プロンプトでユーザーに表示されることがあります。誰もそのプロンプトに応答できない `-p` 実行で Claude Code が[呼び出しを拒否する](https://code.claude.com/docs/ja/headless.md#turn-off-permission-prompts-in-unattended-runs)場合は、代わりに Claude がツール結果で理由を読み取ります。`"deny"` の場合、Claude に表示されます。`"allow"` と `"defer"` の場合、[デバッグログ](#debug-hooks)にのみ書き込まれます |
| `updatedInput` | 実行前にツールの入力パラメーターを変更します（[`ExitPlanMode` には制限があります](#exitplanmode)）。入力オブジェクト全体を置き換えるため、変更したフィールドとともに変更していないフィールドも含めてください。Claude Code は、フックが返した入力に対して権限ルールを評価します。自動承認するには `"allow"` と、変更した入力をユーザーに表示するには `"ask"` と組み合わせてください。`"defer"` の場合は無視されます。`permissionDecision` がない場合、[auto モードが変更された呼び出しを拒否する](#pretooluse-updatedinput-in-auto-mode)ことがあります |
| `additionalContext` | ツールの結果とともに Claude のコンテキストに追加される文字列。[Claude 用のコンテキストを追加する](#add-context-for-claude)を参照してください |

複数の PreToolUse フックが異なる決定を返した場合、優先順位は `deny` > `defer` > `ask` > `allow` です。

終了コード 2 でブロックするフックは `"deny"` と同じように扱われます。Claude は stderr のメッセージを拒否の理由として受け取ります。

フックが `"ask"` を返すと、ユーザーに表示される権限プロンプトには、フックの出所を示すラベルが含まれます。任意の設定ファイルまたはエージェントのフロントマターからのフックでは `[settings]`、プラグインのフックでは `[plugin:<name>]`、スキルのフロントマターからのフックでは `[skill]` です。これにより、どの設定ソースが確認を求めているかをユーザーが把握できます。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "My reason here",
    "updatedInput": {
      "field_to_modify": "new value"
    },
    "additionalContext": "Current environment: production. Proceed with caution."
  }
}
```

> [!NOTE]
>
> PreToolUse では、トップレベルの `decision` フィールドと `reason` フィールドは非推奨です。
>
> `hookSpecificOutput` 内では、次の置き換えを使用してください。
>
> | 非推奨 | 置き換え |
> | :- | :- |
> | `decision: "approve"` | `permissionDecision: "allow"` |
> | `decision: "block"` | `permissionDecision: "deny"` |
> | `reason` | `permissionDecisionReason` |

#### auto モードでの PreToolUse の `updatedInput`

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)でフックが `permissionDecision` フィールドなしで `updatedInput` フィールドを返すと、[サーバー側の分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)が変更された入力をカバーしていない場合、Claude Code はその呼び出しを拒否することがあります。

Anthropic API に直接接続している対話ターミナルセッションと VS Code セッションでは、拒否に次のテキストが含まれます。

```text theme={null}
a hook changed this call's input after auto mode reviewed it
```

このテキストを含む拒否の後、Claude は変更された呼び出しを再度発行して、サーバーにレビューさせることができます。[auto モードが呼び出しをチェックできなかったと Claude が応答で伝えた場合](https://code.claude.com/docs/ja/errors.md#hook-changed-input-after-review)を除き、フックはそのままにしておいてかまいません。

Claude が次の応答で変更された入力をそのまま繰り返した場合でも、フックは引き続き実行されます。

* フックは呼び出しを拒否したり、権限プロンプトに送ったりできます
* フックが返す `updatedInput` は破棄されるため、実行されるのはサーバーがレビューした内容です

このテキストが表示されるセッションでは、設定内またはプラグインのフックファイル内の [`command` フック](#command-hook-fields)は、この拒否を受けずに Bash、PowerShell、Monitor、Edit、Write、NotebookEdit の呼び出しを変更できます。ただし、同じ Claude の応答内の前の呼び出しをいずれかのフックが変更した場合や、Bash コマンドがサンドボックス外での実行を求める場合などには、拒否が表示されることがあります。

#### auto モードでの PreToolUse の `ask` 決定

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、PreToolUse フックの `"ask"` は通常ツール呼び出しを権限プロンプトに送り、[分類器](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)はその判断を行いません。一部の呼び出しは異なる経路をたどります。

* **Claude Code 自身のチェックでも警告される呼び出し**: これには[保護されたパス](https://code.claude.com/docs/ja/permission-modes.md#protected-paths)への書き込みや、[サンドボックス外での実行](https://code.claude.com/docs/ja/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)を求めるコマンドが含まれます。分類器は、プロンプトが表示される前にこれらの呼び出しを拒否できます。分類器が承認した場合でも、呼び出しは通常プロンプトに送られます。
* **`SubagentHandback` の呼び出し**：このツールはサブエージェントのレポートを配信します。これに対してプロンプトは表示されず、分類器が異議を唱えても呼び出しは実行されます。

`SubagentHandback` の呼び出しを停止するには、`"deny"` を返します。すると Claude Code はサブエージェントに対し、レポートが配信されなかったのでツールを再度呼び出すよう、最大 3 回まで伝えます。フックが拒否し続けると、サブエージェントはこのツールを通じてレポートを配信しないまま終了し、それを待っている会話にはその旨の注記が届きます。

#### ユーザーの操作を必要とするツール

`AskUserQuestion` と `ExitPlanMode` はユーザーの操作を必要とします。`-p` フラグを使用した[非対話モード](https://code.claude.com/docs/ja/headless.md)では、Claude Code は、Agent SDK の `canUseTool` コールバックなど、プロンプトを受け取る[権限ホスト](https://code.claude.com/docs/ja/headless.md#turn-off-permission-prompts-in-unattended-runs)が実行にある場合にのみ、これらのツールを提供します。

ユーザーの代わりに回答するには、次のことを行う `PreToolUse` フックを作成します：

1. stdin からツールの入力を読み取る
2. 独自の UI で回答を収集する
3. 回答を保持する `updatedInput` とともに `permissionDecision: "allow"` を返し、プロンプトなしでツールが実行されるようにする

[`AskUserQuestion`](#askuserquestion) に回答するには、元の質問をそのまま返し、各質問のテキストを選択された回答に対応付ける `answers` オブジェクトを追加します。

この出力は、1 つの質問に `React` と回答します：

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "updatedInput": {
      "questions": [
        {
          "question": "Which framework?",
          "header": "Framework",
          "options": [{"label": "React", "description": "Component library"}, {"label": "Vue", "description": "Progressive framework"}],
          "multiSelect": false
        }
      ],
      "answers": {"Which framework?": "React"}
    }
  }
}
```

MCP サーバーが [`_meta["anthropic/requiresUserInteraction"]`](https://code.claude.com/docs/ja/mcp#require-approval-for-a-specific-tool) でツールをマークしている場合、呼び出しを許可するフックは、`updatedInput` の有無にかかわらず、そのツールの承認プロンプトをスキップすることはできません。

#### ツール呼び出しを後回しにする

`"defer"` は、`claude -p` をサブプロセスとして実行し、その JSON 出力を読み取るインテグレーション（Agent SDK アプリや Claude Code 上に構築したカスタム UI など）向けです。これにより、呼び出し元のプロセスはツール呼び出しの時点で Claude を一時停止し、独自のインターフェースで入力を収集して、中断したところから再開できます。

対話ターミナルセッションのメインの会話での呼び出しに対してフックが `"defer"` を返した場合、その呼び出しは代わりに通常の権限フローに進みます。

典型的な例は `AskUserQuestion` ツールです。Claude はユーザーに何かを尋ねたいのですが、回答するためのターミナルがありません。`-p` の実行では、`--permission-prompt-tool` で渡す MCP ツールなどの[権限ホスト](https://code.claude.com/docs/ja/headless.md#turn-off-permission-prompts-in-unattended-runs)がある場合にのみ `AskUserQuestion` が提供されるため、権限ホストを指定して実行を開始してください。往復の流れは次のとおりです：

1. Claude が `AskUserQuestion` を呼び出します。`PreToolUse` フックが発火します。
2. フックが `permissionDecision: "defer"` を返します。ツールは実行されません。ターンは `stop_reason: "tool_deferred"` を含む結果で終了し、保留中のツール呼び出しはトランスクリプトに残ります。
3. 呼び出し側のプロセスが SDK の結果から `deferred_tool_use` を読み取り、独自の UI で質問を表示して、回答を待ちます。
4. 呼び出し側のプロセスが、同じ権限ホストを指定して `claude -p --resume <session-id>` を実行します。同じツール呼び出しが再び `PreToolUse` を発火させます。
5. フックが `updatedInput` に回答を含めて `permissionDecision: "allow"` を返します。ツールが実行され、Claude が続行します。

フックが [Agent SDK コールバックフック](https://code.claude.com/docs/ja/agent-sdk/hooks.md) である場合に保留されたツール呼び出しを再開するには、セッション ID を指定し、新しいプロンプトは指定せずに `query()` を呼び出します。TypeScript SDK v0.3.339 以降、または Python SDK v0.2.191 以降が必要です。

この例では、最初に渡したものと同じフックと [`canUseTool` コールバック](https://code.claude.com/docs/ja/agent-sdk/user-input) を使用してセッションを再開します。

```python Python theme={null}
from claude_agent_sdk import ClaudeAgentOptions, query


async def no_prompt():
    return
    yield  # この関数を非同期ジェネレーターにします


async def resume_deferred_call(session_id, hooks, can_use_tool):
    options = ClaudeAgentOptions(
        resume=session_id, hooks=hooks, can_use_tool=can_use_tool
    )
    async for message in query(prompt=no_prompt(), options=options):
        print(message)
```

```typescript TypeScript theme={null}
import { query } from "@anthropic-ai/claude-agent-sdk";

async function* noPrompt() {}

for await (const message of query({
  prompt: noPrompt(),
  options: { resume: sessionId, hooks, canUseTool }
})) {
  console.log(message);
}
```

`deferred_tool_use` フィールドには、ツールの `id`、`name`、`input` が含まれます。

```json theme={null}
{
  "type": "result",
  "subtype": "success",
  "stop_reason": "tool_deferred",
  "session_id": "abc123",
  "deferred_tool_use": {
    "id": "toolu_01abc",
    "name": "AskUserQuestion",
    "input": { "questions": [{ "question": "Which framework?", "header": "Framework", "options": [{"label": "React", "description": "Component library"}, {"label": "Vue", "description": "Progressive framework"}], "multiSelect": false }] }
  }
}
```

タイムアウトや再試行回数の上限はありません。セッションは、[`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) の[保持期間による一掃](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)で削除されるまで（デフォルトでは 30 日後）ディスク上に残ります。

再開時に回答の準備ができていない場合、フックは再度 `"defer"` を返せます。その再開時にプロンプトを送信した場合、Claude はツールの結果なしでそのプロンプトに応答し、呼び出しは実行しません。フックが `"allow"` または `"deny"` を返すまで、プロンプトなしで再開してください。

> [!NOTE]
>
> 遅延されたセッションを plan モードで再開するには、Claude Code が計画を提示して承認を求められるように、`--resume` とともに [`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を渡してください。その他の条件については、[`-p` で plan モードのまま再開する](https://code.claude.com/docs/ja/sessions#resume-in-plan-mode-with-p)を参照してください。Claude Code v2.1.246 以降が必要です。
>
> `-p` で再開する場合、Claude Code はそれ以外に保存されている権限モードを復元しません。新しい `claude -p` の実行が開始されるのと同じ権限モードで実行を開始するため、後回しにしたセッションで `--permission-mode` または `--dangerously-skip-permissions` を使用していた場合は、再度渡してください。

##### 1 つの応答で複数のツール呼び出しを後回しにする

Claude が 1 つの応答で複数のツール呼び出しを行ったときにフックが `"defer"` を返した場合、保留状態のまま残る呼び出しは最大 1 つです。`deferred_tool_use` フィールドはその呼び出し、つまりフックが最初に後回しにした呼び出しを示します。Claude Code は、フックが後回しにしたその他の呼び出しを拒否し、呼び出しをやり直すよう Claude に伝えます。繰り返された呼び出しに対して、フックは再度実行されます。v2.1.349 より前では、Claude Code は後回しにした呼び出しを 1 つ保持し、それ以外は実行しませんでした。

Claude Code が[ストリーミングなしで応答を再試行する](https://code.claude.com/docs/ja/errors.md#streaming-response-ended-before-any-complete-data-was-received)場合、フックが後回しにしたすべての呼び出しを拒否し、それぞれをやり直すよう Claude に伝えるため、保留状態のまま残る呼び出しはありません。v2.1.349 より前では、これらの呼び出しは通常の権限フローに進んでいました。

##### 後回しにしたツールが利用できない場合の再開

`stop_reason: "tool_deferred_unavailable"` を含む結果は、後回しにした呼び出しのツールが、再開したセッションで利用できないことを意味します。たとえば、その MCP サーバーが接続されていない場合です。`PreToolUse` フックは発火せず、結果の `deferred_tool_use` フィールドにそのツールの名前が示されます。

呼び出しが保留中の間は、送信したプロンプトは Claude に届かず、実行は終了コード 1 で終了します。`result` フィールドは `<tool> isn't available, so its deferred call didn't run.` で始まります。呼び出しを実行するか、実行しないよう破棄してください。

* **呼び出しを実行するには**: ツールを利用可能にしてから、再度再開します。
* **呼び出しを破棄するには**: [`CLAUDE_CODE_DROP_UNAVAILABLE_DEFERRED_TOOL`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定し、プロンプトを指定して再開します。Claude は呼び出しの結果としてエラーを受け取り、プロンプトに応答します。後で再開したときには、保留中の呼び出しはありません。

呼び出しを破棄すると、実行は空の `result` フィールドを持つ `tool_deferred_unavailable` の結果を書き出し、続いて 2 つ目の結果に Claude の応答を書き出します。その応答がエラーでない限り、終了コード 0 で終了します。変数を設定してプロンプトを送信しなかった場合も、実行は呼び出しを破棄し、終了コード 1 で終了します。

v2.1.319 より前では、Claude Code はツールの結果なしでプロンプトに応答し、呼び出しを破棄していました。これらのバージョンでは、ツールが利用可能になってから新しいプロンプトを送信してください。

### PermissionRequest

Claude Code がツールの使用について権限を求めようとするときに実行されます。`--permission-prompt-tool` または Agent SDK の [`canUseTool` コールバック](https://code.claude.com/docs/ja/agent-sdk/permissions)に到達する呼び出しの場合、フックはホストと並行して実行され、先に決定した方が適用されます。
[PermissionRequest の決定制御](#permissionrequest-decision-control)を使用して、ユーザーに代わって許可または拒否します。

[権限ホスト](https://code.claude.com/docs/ja/headless.md#turn-off-permission-prompts-in-unattended-runs)がない、[`dontAsk` モード](https://code.claude.com/docs/ja/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)以外の `-p` 実行では、権限プロンプトに応答できる者はいません。そこでは、PermissionRequest フックなどの何かが承認しない限り、プロンプトを表示するはずの呼び出しは拒否されます。

Claude がツールの使用について権限を求めた瞬間にシグナルが必要な場合は、このイベントを使用してください。Claude Code は、プロンプトが約 6 秒待機した後にのみ、`permission_prompt` タイプの [Notification](#notification) フックを実行します。

Claude Code は、サンドボックス化されたコマンドの[ネットワークリクエスト](https://code.claude.com/docs/ja/sandboxing.md#network-isolation)については PermissionRequest フックを実行しません。そのプロンプトのシグナルを得るには、`permission_prompt` 通知タイプを使用してください。

PreToolUse と同じ値で、ツール名にマッチします。

#### PermissionRequest の入力

PermissionRequest フックは、PreToolUse フックと同様に `tool_name` と `tool_input` フィールドを受け取りますが、`tool_use_id` は含まれません。MCP ツールの場合は、[`mcp_server`](#pretooluse-input) オブジェクトも受け取ります。オプションの `permission_suggestions` 配列には、許可ルールの追加や権限モードの変更など、Claude Code がこのリクエストに対して提案する[権限の更新](#permission-update-entries)が含まれます。

各権限ダイアログはそれぞれ独自にオプションを構築するため、`permission_suggestions` 配列は表示されるオプションの正確なリストではありません。ファイル編集用のダイアログなど一部のダイアログは、この配列をまったく読み取らず、リクエスト自体からオプションを導出します。配列を読み取るダイアログでも、提案が配列に残っているオプションを表示しない場合があります。たとえば、[`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedpermissionrulesonly) によってルールを保存するオプションが非表示になる場合です。また、[**Yes, and switch to auto mode**](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes) のように、提案エントリを持たないオプションを提示することもあります。このオプションは、権限の更新を介さずに権限モードを直接変更します。

PreToolUse フックは、権限が必要かどうかにかかわらず、すべてのツール呼び出しの前に実行されます。PermissionRequest フックは、Claude Code がユーザーに権限を求めようとしているとき、またはプロンプトを表示できない呼び出しを本来なら自動的に拒否するときにのみ実行されます。どちらのイベントも [`EndConversation`](https://code.claude.com/docs/ja/tools-reference#endconversation-tool-behavior) では発火しません。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PermissionRequest",
  "tool_name": "Bash",
  "tool_input": {
    "command": "rm -rf node_modules",
    "description": "Remove node_modules directory"
  },
  "permission_suggestions": [
    {
      "type": "addRules",
      "rules": [{ "toolName": "Bash", "ruleContent": "rm -rf node_modules" }],
      "behavior": "allow",
      "destination": "localSettings"
    }
  ]
}
```

#### PermissionRequest の決定制御

`PermissionRequest` フックは権限リクエストを許可または拒否できます。すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、フックスクリプトは次のイベント固有のフィールドを持つ `decision` オブジェクトを返すことができます。

| フィールド | 説明 |
| :- | :- |
| `behavior` | `"allow"` は権限を付与し、`"deny"` は拒否します。mod がルールを上書きする場合を除き、拒否ルールが拒否するものをフックは承認できません。[ルール、フック、mod の優先順位](https://code.claude.com/docs/ja/permissions.md#precedence-among-rules-hooks-and-mods)を参照してください。スキル、コマンド、サブエージェント内のフックについては、[auto モードでのフックによる承認](https://code.claude.com/docs/ja/permissions.md#hook-approvals-in-auto-mode)を参照してください |
| `updatedInput` | `"allow"` の場合のみ：実行前にツールの入力パラメータを変更します。入力オブジェクト全体を置き換えるため、変更したフィールドと一緒に変更していないフィールドも含めてください。変更された入力は拒否ルールと確認ルールに対して再評価されます。`AskUserQuestion` と `ExitPlanMode` には[このフィールドが必要です](#allow-with-updatedinput) |
| `updatedPermissions` | `"allow"` の場合のみ：適用する[権限更新エントリ](#permission-update-entries)の配列です。許可ルールの追加やセッションの権限モードの変更などを指定します |
| `message` | `"deny"` の場合のみ：権限が拒否された理由を Claude に伝えます |
| `interrupt` | `"deny"` の場合のみ：`true` の場合、Claude を停止します |

Monitor コマンドを許可または書き換えるには、[Monitor コマンドをマッチさせる](#match-monitor-commands)を参照してください。

Claude Code は、このイベントでは終了コード 2 を決定として解釈しません。リクエストを許可または拒否するには、`decision` オブジェクトを返してください。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "allow",
      "updatedInput": {
        "command": "npm run lint"
      }
    }
  }
}
```

#### 権限更新エントリ

フックがリクエストを許可する際に権限ルール、権限モード、または作業ディレクトリを変更するには、`updatedPermissions` フィールドにエントリの配列を返します。[`permission_suggestions` 入力フィールド](#permissionrequest-input)も同じエントリを使用するため、フックはそのエントリをそのまま返すことができます。

エントリの `type` フィールドによって、そのエントリが持つ他のフィールドが決まります：

| `type` | フィールド | 効果 |
| :- | :- | :- |
| `addRules` | `rules`、`behavior`、`destination` | 権限ルールを追加します。`behavior` は `"allow"`、`"deny"`、`"ask"` のいずれかです |
| `replaceRules` | `rules`、`behavior`、`destination` | `destination` にある指定された `behavior` のすべてのルールを、指定された `rules` で置き換えます |
| `removeRules` | `rules`、`behavior`、`destination` | 指定された `behavior` の一致するルールを削除します |
| `setMode` | `mode`、`destination` | 権限モードを変更します。有効なモードは `default`、`auto`、`acceptEdits`、`dontAsk`、`bypassPermissions`、`plan`、および `default` のエイリアスである `manual` です |
| `addDirectories` | `directories`、`destination` | 作業ディレクトリを追加します。`directories` はパス文字列の配列です |
| `removeDirectories` | `directories`、`destination` | 作業ディレクトリを削除します |

##### 権限ルールをオブジェクトとして記述する

エントリの `rules` 配列では、各[権限ルール](https://code.claude.com/docs/ja/permissions.md#permission-rule-syntax)をオブジェクトとして記述します。

ツールの名前を `toolName` に、指定子がある場合は `ruleContent` に記述します：

* `Bash(npm test)`：`{ "toolName": "Bash", "ruleContent": "npm test" }`
* `Bash` または `Bash(*)`：`{ "toolName": "Bash" }`（どちらもツール全体にマッチするため）
* `mcp__github__get_issue`：`{ "toolName": "mcp__github__get_issue" }`（[MCP ツール](https://code.claude.com/docs/ja/permissions.md#mcp)に対する許可ルールは、`ruleContent` を省略した場合にのみマッチするため）

##### `setMode` エントリが無視される場合

[Claude Desktop v5.1231.0](https://code.claude.com/docs/ja/desktop.md#check-your-version) 以降では、ローカルセッションおよび macOS または Linux への SSH セッションにおいて、Claude Code はフックの `setMode` エントリを無視します。フックが承認した後、[Desktop に表示される権限モードを選択してください](https://code.claude.com/docs/ja/desktop.md#choose-a-permission-mode)。

> [!NOTE]
>
> `bypassPermissions` を指定した `setMode` は、bypass モードがすでに利用可能な状態でセッションを起動した場合にのみ有効になります。具体的には、`--dangerously-skip-permissions`、`--permission-mode bypassPermissions`、`--allow-dangerously-skip-permissions`、または [ユーザー設定、`--settings`、管理設定](https://code.claude.com/docs/ja/settings-reference#permissions-defaultmode)での `permissions.defaultMode: "bypassPermissions"` のいずれかです。それ以外の場合、この更新は何も行いません。また、[`permissions.disableBypassPermissionsMode`](https://code.claude.com/docs/ja/permissions#managed-settings) によってこのモードが無効化されている場合や、セッションが[制限モード](https://code.claude.com/docs/ja/cli-reference.md#cli-flags)で開始された場合も、この更新は何も行いません。
>
> `destination` にかかわらず、`bypassPermissions` が `defaultMode` として永続化されることはありません。

##### 権限の更新の保存先を選択する

各エントリに `destination` フィールドを設定して、Claude Code が変更を設定ファイルに保存するかどうかを選択します。

| `destination` | 書き込み先 |
| :- | :- |
| `session` | 設定ファイルなし |
| `localSettings` | `.claude/settings.local.json` |
| `projectSettings` | `.claude/settings.json` |
| `userSettings` | `~/.claude/settings.json` |

### PostToolUse

ツールが正常に完了した直後に実行されます。メインの会話では、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)の `PostToolUse` フックは一部の失敗した呼び出しの後にも実行されるため、両方を処理できるように記述してください。

ツール名で照合します。値は PreToolUse と同じです。

ツール名が適切なフィルターでない場合は、より広く照合します。

* ツールが正常に完了した後に常にフックを実行するには、`matcher` を省略するか `"*"` に設定します。そのうえで、フックは何が変更されたかを調べることができます。たとえば `git status --porcelain` を実行します。
* 失敗したツール呼び出しにも対応するには、同じフックを [PostToolUseFailure](#posttoolusefailure) に追加してください。
* 書き込み元にかかわらず、特定のファイルがディスク上で変更されたときにフックを実行するには、[FileChanged](#filechanged) を使用します。`Bash` コマンドや Claude Code 外部のプロセスが同じファイルを書き換えた場合、Claude Code は `Edit|Write` に一致する `PostToolUse` フックを実行しません。

#### 中断後の PostToolUse

ツール呼び出し中にメッセージを送信したり中断したりした後に `PostToolUse` フックが早期に停止する場合は、`Ctrl+Enter`、`Enter`、`Esc` のどれを押したかを確認してください。

* **`Ctrl+Enter`**：ツールの実行中にこれを押して[ターンが終了し](https://code.claude.com/docs/ja/interactive-mode.md#when-claude-code-sends-what-you-queued)、ツールが完了した場合、PostToolUse フックはその結果に対して実行され、完了までに 10 秒の猶予があります。これらのフックに対して、このキーは場合によっては `Esc` として動作します。例:
  * メッセージより前に `!` コマンドをキューに入れた場合
  * [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/ja/env-vars#variables) などでバックグラウンドタスクが無効になっている場合
* **`Enter`**: `Enter` でキューに入れたメッセージはターンを中断しないため、フックには通常の `timeout` が適用されます。
* **`Esc`**: フックが即座にキャンセルされるため、フックを実行する必要がある場合は `Enter` または `Ctrl+Enter` でメッセージを送信してください。

10 秒が経過すると、Claude Code は [`timeout`](#common-fields) にかかわらず、まだ実行中のコマンドフックを強制終了します。より長いコマンドフックを完了させるには、[`async: true`](#run-hooks-in-the-background) を指定して実行してください。ただしその場合、フックは結果をブロックしたり書き換えたりできません。

v2.1.319 より前では、メッセージでターンを中断した後にフックは開始されず、実行中のフックは停止されていました。

#### PostToolUse の入力

入力には、ツールに送信された引数である `tool_input` と、ツールが返した結果である `tool_response` の両方が含まれます。両方の正確なスキーマはツールによって異なります。失敗した呼び出しの場合、`tool_response` は文字列としてのエラーテキストです。MCP ツールの場合、入力には [`mcp_server`](#pretooluse-input) オブジェクトも含まれます。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PostToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.txt",
    "content": "file content"
  },
  "tool_response": {
    "filePath": "/path/to/file.txt",
    "type": "create"
  },
  "tool_use_id": "toolu_01ABC123...",
  "duration_ms": 12
}
```

| フィールド | 説明 |
| :- | :- |
| `duration_ms` | オプション。ツールの実行時間（ミリ秒）。権限プロンプトと PreToolUse フックに費やされた時間は含まれません |

#### PostToolUse の決定制御

`PostToolUse` フックは、ツール実行後に Claude にフィードバックを提供できます。すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、フックスクリプトは次のイベント固有のフィールドを返すことができます。

| フィールド | 説明 |
| :- | :- |
| `decision` | `"block"` は、ツールの結果の横に `reason` を追加します。Claude には元の出力も引き続き表示されます。出力を置き換えるには `updatedToolOutput` を使用してください |
| `reason` | `decision` が `"block"` の場合に Claude に表示される説明 |
| `additionalContext` | ツールの結果とともに Claude のコンテキストに追加される文字列。[Claude にコンテキストを追加する](#add-context-for-claude)を参照してください |
| `classifierContext` | この呼び出しの結果について、Claude ではなく [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)の分類器に向けた短いメモ。[auto モードの分類器向けに結果に注釈を付ける](#annotate-a-result-for-the-auto-mode-classifier)を参照してください。Claude Code v2.1.236 以降が必要です |
| `updatedToolOutput` | Claude に送信される前に、ツールの出力を指定された値で置き換えます。値はツールの出力の形式と一致する必要があります。[Cowork](https://claude.com/docs/cowork/overview) のクラウドセッションでは、`AskUserQuestion` や `ExitPlanMode` など一部のツールについて、Claude Code はこのフィールドと `updatedMCPToolOutput` を無視します。その場合、Claude は元の結果を読み取ります |
| `updatedMCPToolOutput` | [MCP ツール](#match-mcp-tools)の場合のみ出力を置き換えます。組み込みツールでも機能する `updatedToolOutput` を優先してください |

次の例は、`Bash` 呼び出しの出力を置き換えます。置き換える値は `Bash` ツールの出力の形式と一致しています。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "Additional information for Claude",
    "updatedToolOutput": {
      "stdout": "[redacted]",
      "stderr": "",
      "interrupted": false,
      "isImage": false
    }
  }
}
```

> [!WARNING]
>
> `updatedToolOutput` が変更するのは、Claude に表示される内容だけです。フックが発火する時点でツールはすでに実行されているため、書き込まれたファイル、実行されたコマンド、送信されたネットワークリクエストはすでに反映されています。OpenTelemetry のツールスパンや分析イベントなどのテレメトリも、フックの実行前に元の出力を記録します。ツール呼び出しを実行前に阻止または変更するには、代わりに [PreToolUse](#pretooluse) フックを使用してください。
>
> 置き換え後の値が組み込みツールの出力の形式と一致しない場合、Claude は置き換え後の値ではなく、ツールが返したものを受け取ることがあります。組み込みツールはプレーンな文字列ではなく構造化オブジェクトを返します。たとえば、`Bash` ツールは `stdout`、`stderr`、`interrupted`、`isImage` フィールドを持つオブジェクトを返します。MCP ツールの場合は、文字列、または `[{"type": "text", "text": "[redacted]"}]` のようなコンテンツブロックの配列を返してください。

#### auto モードの分類器向けに結果に注釈を付ける

`classifierContext` を返すと、ツール呼び出しの結果に関する短い注記を Claude ではなく [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)分類器に送信できます。この注記は、分類器が後続のアクションをレビューする際に使用されます。このフィールドには Claude Code v2.1.236 以降が必要です。

次の例は、クエリの出力がどこから得られたかを分類器に伝えます。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "classifierContext": "This query ran against the staging database, not production."
  }
}
```

分類器がこのメモをどの程度重視するかは、フックを設定した場所によって異なります。

* **Claude Code で設定されたフック**：設定ファイル、プラグイン、スキル、エージェントのフロントマターに由来するフックの場合、分類器はメモを未検証のアプリケーション提供コンテキストとして扱います。メモがユーザーの意図を立証することはなく、メモがユーザーが何かを承認または要求したと主張している場合、分類器はその主張を会話内のユーザー自身のメッセージと照合します
* **プロセス内の Agent SDK コールバック**：Claude Code を組み込んだアプリケーションがフックを [TypeScript SDK コールバック](https://code.claude.com/docs/ja/agent-sdk/hooks.md)として登録し、実行中のセッションでメモを返す場合、分類器はメモで伝えられたユーザーの発言をユーザーの意図として考慮することがあります。そのような発言は、ユーザーが送信するメッセージであれば分類器が受け入れる同意要件を満たすことはできますが、ユーザー自身のメッセージでも解除できないブロックを解除することはありません。セッションが再開された後は、Claude Code は復元されたメモを未検証のコンテキストとして扱います。両方のグループのフックが同じ呼び出しに注釈を付けた場合、分類器は結合されたメモを未検証として扱います

Claude Code は、メモを配信する際に次の制限を適用します。

* **長さ**：Claude Code は 1 回のツール呼び出しに対するメモを 2,000 文字に制限し、残りを切り捨てます。この上限は、その呼び出しに応答するすべてのフックで共有されます
* **同期応答のみ**：[バックグラウンドで実行される](#run-hooks-in-the-background)フックの応答では、Claude Code はこのフィールドを無視します。その応答は、Claude Code がツールの結果を記録した後に届くためです
* **読み取り専用ツール**：`Read`、`Grep`、`Glob` など、一部の読み取り専用ツールの呼び出しに付けられたメモは、Claude Code によって破棄されます
* **書き換えとの相互作用**：`updatedToolOutput` で置き換える出力についてメモを記述する場合は、同じフックの応答で両方のフィールドを返してください。その書き換えが拒否された場合や、別のフックの書き換えによって置き換えられた場合、Claude Code はメモを破棄します。書き換えなしで返したメモは、別のフックが出力を書き換えた場合でも配信されます

> [!WARNING]
>
> 分類器は、`classifierContext` に記述された内容を、セッションをホストしているアプリケーションからの情報として読み取ります。そのため、信頼できないツールの出力やサードパーティのテキストをこのフィールドにコピーしないでください。メモは、その呼び出しの出所に関する事実や、その呼び出しに関するユーザーの発言など、この 1 回の呼び出しについての短い主張にとどめてください。無関係なメッセージやイベントのストリームを配信する目的でこのフィールドを使用しないでください。

### PostToolUseFailure

実行を開始したツールが失敗したとき、つまりツールがエラーをスローした場合や、MCP ツールがエラー結果を返した場合に実行されます。失敗のログ記録、アラートの送信、Claude への是正フィードバックの提供に使用します。

ツール名で照合します。値は PreToolUse と同じです。

> [!NOTE]
>
> このイベントは、実行前に拒否されたツール呼び出し（不明なツール名、スキーマやツール固有の検証に失敗した入力、権限の拒否）では発火しません。検証による拒否は `tool_use_error` の結果として返され、フックの実行前に発生するため、`PreToolUse` も `PostToolUseFailure` も発火しません。権限の拒否では `PreToolUse` は発火しますが、このイベントは発火しません。[PermissionDenied](#permissiondenied) を参照してください。

#### PostToolUseFailure の入力

PostToolUseFailure フックは、PostToolUse と同じ `tool_name` と `tool_input` フィールドに加えて、トップレベルのフィールドとしてエラー情報を受け取ります。MCP ツールの場合は、[`mcp_server`](#pretooluse-input) オブジェクトも受け取ります。たとえば、`npm test` コマンドが失敗した場合は次のように渡されます。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PostToolUseFailure",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm test",
    "description": "Run test suite"
  },
  "tool_use_id": "toolu_01ABC123...",
  "error": "Exit code 1\nError: Cannot find module 'express'",
  "is_interrupt": false,
  "duration_ms": 4187
}
```

| フィールド | 説明 |
| :- | :- |
| `error` | 何が問題だったかを説明する文字列。形式は失敗したツールによって異なります |
| `is_interrupt` | オプションのブール値。失敗が、ツールが報告したエラーとしてではなく、中断として Claude Code に到達した場合に true になります。実行中のツールをキャンセルしてもこのフックは発火せず、代わりにツールの結果に中断メッセージが含まれます |
| `duration_ms` | オプション。ツールの実行時間（ミリ秒）。権限プロンプトと PreToolUse フックに費やされた時間は含まれません |

`error` 文字列は、一般に、失敗したツールの結果として Claude が受け取るテキストと同じです。その形式はツールや失敗の内容によって異なります。フックの判定には `tool_name`、`is_interrupt`、および 1 行目の `Exit code N` を使用し、文字列の残りの部分は安定した形式ではなく表示用のテキストとして扱ってください。

* Bash と PowerShell では、実行されて終了したコマンドの場合、1 行目が `Exit code N` となり、その後にコマンドが生成した出力が、stdout と stderr が混在した 1 つのブロックとして続きます
* Claude Code がシェルプロセス自体を起動できなかった場合、ペイロードには終了コードの行がない失敗メッセージのみが含まれることもあります
* Claude Code は長い文字列を `... [N characters truncated] ...` マーカーを挟んで中間部分を切り詰めます。また、`Command timed out after 2m 0s` のような独自の行を挿入することもあります

#### PostToolUseFailure の決定制御

`PostToolUseFailure` フックは、ツールの失敗後に Claude にコンテキストを提供できます。すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、フックスクリプトは次のイベント固有のフィールドを返すことができます。

| フィールド | 説明 |
| :- | :- |
| `additionalContext` | エラーとともに Claude のコンテキストに追加される文字列。[Claude にコンテキストを追加する](#add-context-for-claude)を参照してください |

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUseFailure",
    "additionalContext": "Additional information about the failure for Claude"
  }
}
```

### PostToolBatch

バッチ内のすべてのツール呼び出しが解決した後、Claude Code がモデルに次のリクエストを送信する前に 1 回実行されます。`PostToolUse` はツールごとに 1 回発火するため、Claude が並列にツールを呼び出すと同時に発火します。`PostToolBatch` はバッチ全体に対して正確に 1 回だけ発火するため、個々のツールではなく、実行されたツールの組み合わせに依存するコンテキストを注入するのに適しています。このイベントには matcher はありません。

#### PostToolBatch の入力

[共通入力フィールド](#common-input-fields)に加えて、PostToolBatch フックはバッチ内のすべてのツール呼び出しを記述する配列 `tool_calls` を受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PostToolBatch",
  "tool_calls": [
    {
      "tool_name": "Read",
      "tool_input": {"file_path": "/.../ledger/accounts.py"},
      "tool_use_id": "toolu_01...",
      "tool_response": "1\tfrom __future__ import annotations\n2\t..."
    },
    {
      "tool_name": "Read",
      "tool_input": {"file_path": "/.../ledger/transactions.py"},
      "tool_use_id": "toolu_02...",
      "tool_response": "1\tfrom __future__ import annotations\n2\t..."
    }
  ]
}
```

`tool_response` には、モデルが対応する `tool_result` ブロックで受け取るものと同じ内容が含まれます。値は、ツールが出力したとおりのシリアライズされた文字列またはコンテンツブロックの配列です。`Read` の場合は、生のファイル内容ではなく、行番号が先頭に付いたテキストになります。応答は大きくなる可能性があるため、必要なフィールドだけを解析してください。

> [!NOTE]
>
> `tool_response` の形式は `PostToolUse` のものとは異なります。`PostToolUse` は、`Write` の場合の `{filePath: "...", type: "create"}` のような、ツールの構造化された `Output` オブジェクトを渡します。`PostToolBatch` は、モデルに表示される、シリアライズされた `tool_result` の内容を渡します。

#### PostToolBatch の決定制御

`PostToolBatch` フックは、Claude 向けのコンテキストを注入できます。すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、フックスクリプトは次のイベント固有のフィールドを返すことができます。

| フィールド | 説明 |
| :- | :- |
| `additionalContext` | 次のモデル呼び出しの前に 1 回注入されるコンテキスト文字列。配信の詳細、含めるべき内容、再開されたセッションで過去の値がどう扱われるかについては、[Claude にコンテキストを追加する](#add-context-for-claude)を参照してください |

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolBatch",
    "additionalContext": "These files are part of the ledger module. Run pytest before marking the task complete."
  }
}
```

`decision: "block"` または `continue: false` を返すと、次のモデル呼び出しの前にエージェント型ループが停止します。ブロックメッセージは、JSON の `reason` または `stopReason`、あるいは終了コード 2 の場合の stderr から取得されます。このメッセージはトランスクリプトに警告として表示され、会話内に残るため、会話が続行されると Claude にも表示されます。

### PermissionDenied

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)の分類器がツール呼び出しを拒否したときに実行されます。これには、[auto モードとは別の安全性チェックが分類器自身のリクエストを拒否した](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)ため、または分類器の応答を解析できなかったために判定がないまま拒否された場合も含まれます。PermissionDenied は、拒否のログ記録、設定の調整、またはツール呼び出しを再試行してよいことをモデルに伝えるために使用します。

ユーザーが権限ダイアログで拒否した場合、`PreToolUse` フックが呼び出しをブロックした場合、または `deny` ルールがマッチした場合、このフックは実行されません。

ツール名で照合します。値は PreToolUse と同じです。

#### PermissionDenied の入力

[共通入力フィールド](#common-input-fields)に加えて、PermissionDenied フックは `tool_name`、`tool_input`、`tool_use_id`、`reason` を受け取ります。MCP ツールの場合は、[`mcp_server`](#pretooluse-input) オブジェクトも受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "auto",
  "hook_event_name": "PermissionDenied",
  "tool_name": "Bash",
  "tool_input": {
    "command": "rm -rf /tmp/build",
    "description": "Clean build directory"
  },
  "tool_use_id": "toolu_01ABC123...",
  "reason": "[Irreversible Local Destruction]"
}
```

| フィールド | 説明 |
| :- | :- |
| `reason` | 拒否の理由 |

拒否をログに記録すると、`reason` フィールドには次のようなテキストが表示されます。

* **分類器の判定**: ほとんどのセッションでは、`[Destructive or Unwanted Actions]` のように、マッチした[ポリシー](https://code.claude.com/docs/ja/auto-mode-config.md#fix-a-policy-denial)またはルールが角括弧で囲まれて示されます。その他の形式については、[拒否を確認する](https://code.claude.com/docs/ja/auto-mode-config.md#review-denials)を参照してください。
* **[分類器からの判定なし](#permissiondenied-decision-control)**: `Auto mode could not evaluate this action and is blocking it for safety` で始まります
* **分類器モデルが利用できない場合、または[失敗もしくはタイムアウトしたサーバーチェック](https://code.claude.com/docs/ja/errors.md#the-server-returned-no-safety-verdict)**: テキスト `Classifier unavailable`

#### PermissionDenied の決定制御

PermissionDenied フックは、拒否されたツール呼び出しを再試行してよいことをモデルに伝えることができます。`hookSpecificOutput.retry` を `true` に設定した JSON オブジェクトを返します。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionDenied",
    "retry": true
  }
}
```

`retry` が `true` の場合、Claude Code はツール呼び出しを再試行してよいことをモデルに伝えるメッセージを会話に追加します。Claude Code が拒否そのものを取り消すことはありません。フックが JSON を返さない場合、または `retry: false` を返した場合、拒否はそのまま維持され、モデルは元の拒否メッセージを受け取ります。

分類器が[アクションに対する判定を出さなかった](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)場合、つまり分類器の応答を解析できなかった場合や、auto モードとは別の安全性チェックが分類器自身のリクエストを拒否した場合、Claude Code は `retry: true` を無視します。これらの拒否については、後で再試行するか次に進むかを、Claude Code が拒否メッセージの中ですでにモデルに伝えています。

### Notification

Claude Code が通知を送信するときに実行されます。通知タイプで照合します。すべての通知タイプでフックを実行するには、matcher を省略します。

デスクトップ通知をオフにしていても、これらのフックイベントは受け取ります。`preferredNotifChannel` 設定（`notifications_disabled` を含む）が変更するのはユーザーへの通知方法だけであり、フックが実行されるかどうかには影響しません。

| Matcher | 発火するタイミング |
| :- | :- |
| `permission_prompt` | Claude がツールの使用またはサンドボックス化されたコマンドの[ネットワークリクエスト](https://code.claude.com/docs/ja/sandbox-setup.md#network-isolation)の承認を必要としており、プロンプトが約 6 秒待機したとき |
| `idle_prompt` | ターミナルまたは[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)で、Claude が約 60 秒前に応答を完了し、それ以降ユーザーが入力していないとき |
| `auth_success` | 認証が完了したとき |
| `auth_storage_failure` | サインインは完了したものの、Claude Code が新しい認証情報を[認証情報ストレージ](https://code.claude.com/docs/ja/authentication.md#credential-management)に保存できない場合。`auth_success` の代わりに発火します |
| `elicitation_dialog` | MCP サーバーが elicitation フォームを開き、ユーザーが約 6 秒間入力していないとき |
| `elicitation_url_dialog` | MCP サーバーがブラウザの URL を開くようユーザーに求め、ユーザーが約 6 秒間入力していないとき |
| `elicitation_complete` | MCP サーバーが [URL モードの elicitation](#elicitation-input) の完了を報告したとき |
| `elicitation_response` | MCP の elicitation の応答がサーバーに送り返されたとき |
| `agent_needs_input` | ターミナルで[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md)が開いている間に、バックグラウンドセッションがユーザーの入力待ちを開始したとき。また、ターミナルセッションで[エージェントチームのチームメイトのターミナル設定に関する質問](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)や、[分類器のリクエスト料金](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md)に関する auto モードの通知が表示され、ユーザーが約 6 秒間入力していないときにも発火します |
| `agent_completed` | バックグラウンドセッションが完了または失敗したとき。ターミナルで[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md)が開いている間にのみ発火します |
| `quota_auto_resume_fired` | claude.ai の使用制限によってタスクが一時停止された後、Claude Code がタスクを続行したとき。続行はリセット時に行われるか、待機中に Claude Code で使用クレジットの追加、プランのアップグレード、モデルの切り替えなどを行って使用量が再び利用可能になった場合はそれより早く行われます（[モデル設定の例外](https://code.claude.com/docs/ja/interactive-mode.md#wait-for-a-usage-limit-to-reset)あり） |
| `quota_auto_resume_stale` | コンピューターが約 30 分以上スリープしている間に claude.ai の使用制限がリセットされたとき。Claude Code は続行せず、ユーザーが `Enter` を押すのを待ちます。スリープがそれより短い場合は続行し、代わりに `quota_auto_resume_fired` を発火します |
| `quota_auto_resume_disabled` | Claude Code が claude.ai の使用制限の待機を、タスクを続行せずに終了したとき。Claude Code が自動的に開始した待機中に [`autoContinueAtUsageLimit`](https://code.claude.com/docs/ja/settings-reference#autocontinueatusagelimit) がオフにされた場合やリセットが 24 時間以上先に移動した場合、続行したタスクが繰り返し制限に達した場合、続行がモデルに到達する前にブロックされた場合です。ユーザーが `Esc` または `Ctrl+C` を押した場合や、**Don't continue automatically** を選択した場合は発火しません |
| `plugin_notification` | [mod](https://code.claude.com/docs/ja/plugins/mods/api.md#show-something-without-starting-a-turn) が `$.ui.notify` で通知を発行したとき。mod がタイトルを設定していない限り、フックの `title` は mod の名前になります |

`quota_auto_resume_fired`、`quota_auto_resume_stale`、`quota_auto_resume_disabled` タイプには Claude Code v2.1.234 以降が必要です。`auth_storage_failure` タイプには v2.1.288 以降が必要です。

ターミナルセッションでは、サンドボックス化されたコマンドのネットワークリクエストに対する `permission_prompt` には Claude Code v2.1.246 以降が必要です。

チームメイトのターミナル設定に関する質問に対する `agent_needs_input` には Claude Code v2.1.248 以降が必要です。

> [!NOTE]
>
> `permission_prompt`、`idle_prompt`、`elicitation_dialog`、`elicitation_url_dialog` タイプはデスクトップ通知とタイミングを共有しているため、ターミナルセッションでは、ユーザーがターミナルから離れていると判断される場合にのみ表示されます。
>
> * `permission_prompt` は、ユーザーが約 6 秒間入力しなかった時点で発火します。タイマーは権限プロンプトが表示されたときに開始され、キーストロークのたびに延期されます。Claude がツールの使用権限を求めたときにすぐにフックを実行するには、代わりに [PermissionRequest](#permissionrequest) を使用してください。
> * `idle_prompt` は、Claude が応答を終えてから約 60 秒後に発火します。ただし、その後ユーザーが入力しておらず、バックグラウンドの[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)などのバックグラウンドエージェントが実行中でない場合に限ります。Claude Code は、claude.ai の使用制限のリセットを待っている間は `idle_prompt` を送信しません。待機が自然に終了すると、代わりに `quota_auto_resume_*` タイプのいずれかが発火します。
> * `elicitation_dialog` は elicitation フォームについて、`elicitation_url_dialog` はブラウザー URL のリクエストについて、ユーザーが約 6 秒間入力しなかった時点で発火します。
>
> 別のダイアログが画面に表示されている間に届いた権限リクエストや elicitation も、リクエストが届いた時点から計測される同じ 6 秒のタイミングを維持します。その通知は、リクエストが開いているダイアログの後ろでまだ待機している間に届くことがあります。

Claude Code が権限リクエストを Agent SDK の [`canUseTool` コールバック](https://code.claude.com/docs/ja/agent-sdk/user-input)に送信するセッションでは、`permission_prompt` のタイミングが異なります。これは、Claude Desktop と VS Code 拡張機能が Claude Code をホストする方法です。

* `permission_prompt` は、Claude が権限を求めてから約 6 秒後に発火します。入力中でも Claude Code はこれを延期しません。
* ユーザーまたは [PermissionRequest](#permissionrequest) フックがそれより早く応答した場合、Claude Code は `permission_prompt` を実行しません。
* これらのセッションで `permission_prompt` をオフにするには、[`CLAUDE_CODE_DISABLE_PERMISSION_PROMPT_NOTIFY_HOOKS`](https://code.claude.com/docs/ja/env-vars) を `1` に設定します。

v2.1.233 より前では、これらのセッションで `permission_prompt` は発火しませんでした。

通知タイプに応じて異なるハンドラーを実行するには、別々の matcher を使用します。次の設定では、Claude が権限の承認を必要とするときは権限専用のアラートスクリプトを、Claude がアイドル状態のときは別の通知を起動します。

```json theme={null}
{
  "hooks": {
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/permission-alert.sh"
          }
        ]
      },
      {
        "matcher": "idle_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/idle-notification.sh"
          }
        ]
      }
    ]
  }
}
```

#### Notification の入力

[共通入力フィールド](#common-input-fields)に加えて、Notification フックは通知テキストを含む `message`、オプションの `title`、どのタイプが発火したかを示す `notification_type` を受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "Notification",
  "message": "Claude needs your permission",
  "notification_type": "permission_prompt"
}
```

Notification フックは通知をブロックしたり変更したりできません。Claude Code はそれらの `systemMessage` と `continue` フィールドを破棄しますが、[`terminalSequence`](#emit-terminal-notifications) は引き続き出力します。

### SubagentStart

Claude が Agent ツールでサブエージェントを生成したとき、Claude が[サブエージェントを再開](https://code.claude.com/docs/ja/sub-agents.md#resume-subagents)したとき、およびプロセス内の[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)のチームメイトが新しいメッセージを処理するたびに実行されます。エージェントタイプ名でフィルタリングする matcher をサポートしています。組み込みエージェントの場合、これは `general-purpose`、`Explore`、`Plan` などのエージェント名です。[カスタムサブエージェント](https://code.claude.com/docs/ja/sub-agents.md)の場合は、ファイル名ではなく、エージェントのフロントマターの `name` フィールドです。

[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)に含まれるサブエージェントの場合、エージェントタイプは素のフロントマターの名前ではなく、`my-plugin:reviewer` のようなプラグインスコープの識別子になります。コロンが含まれるとプラグインスコープの名前は正規表現として扱われるため、完全一致させるには matcher を `^` と `$` で固定してください（`^my-plugin:reviewer$`）。

> [!NOTE]
>
> 組み込みの [`web-fetch` サブエージェント](https://code.claude.com/docs/ja/tools-reference#web-fetch-subagent)については、Claude Code は管理設定の `SubagentStart` フックのみを実行します。それ以外の場所で設定したフックの場合は、代わりに `PreToolUse` フックで `WebFetch` をマッチさせてください。

#### SubagentStart の入力

[共通入力フィールド](#common-input-fields)に加えて、SubagentStart フックは、サブエージェントの一意の識別子を含む `agent_id` と、matcher がフィルタリングに使用するエージェント名を含む `agent_type` を受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "SubagentStart",
  "agent_id": "agent-abc123",
  "agent_type": "Explore"
}
```

SubagentStart フックはサブエージェントの作成をブロックできませんが、サブエージェントにコンテキストを注入できます。すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、次のフィールドを返すことができます。

| フィールド | 説明 |
| :- | :- |
| `additionalContext` | サブエージェントの会話の開始時、最初のプロンプトの前にサブエージェントのコンテキストに追加される文字列。[Claude にコンテキストを追加する](#add-context-for-claude)を参照してください |

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "SubagentStart",
    "additionalContext": "Follow security guidelines for this task"
  }
}
```

同じサブエージェントに対してフックが再度実行された場合、Claude Code は、サブエージェントのコンテキストに以前の実行時のコピーがまだ含まれていない場合にのみ、返されたコンテキストを注入します。[自動圧縮](https://code.claude.com/docs/ja/sub-agents.md#auto-compaction)によってそのコピーが破棄された後は、Claude Code は次の実行のコンテキストを再度注入します。

### SubagentStop

Claude Code のサブエージェントが応答を完了したときに実行されます。エージェントタイプで照合します。値は SubagentStart と同じです。

> [!NOTE]
>
> 組み込みの [`web-fetch` サブエージェント](https://code.claude.com/docs/ja/tools-reference#web-fetch-subagent)については、Claude Code は管理設定の `SubagentStop` フックのみを実行します。それ以外の場所で設定したフックの場合は、代わりに `PostToolUse` フックで `WebFetch` をマッチさせてください。

#### SubagentStop の入力

[共通の入力フィールド](#common-input-fields)に加えて、SubagentStop フックは `stop_hook_active`、`agent_id`、`agent_type`、`agent_transcript_path`、`last_assistant_message` を受け取ります。`transcript_path` はメインセッションのトランスクリプトであり、`agent_transcript_path` はネストされた `subagents/` フォルダに保存されたサブエージェント自身のトランスクリプトです。`last_assistant_message` フィールドには、サブエージェントの最終応答のテキスト内容が含まれます。

Claude Code は、[プロンプトの提案](https://code.claude.com/docs/ja/interactive-mode.md#prompt-suggestions)や [`/btw` によるサイドクエスチョン](https://code.claude.com/docs/ja/interactive-mode#side-questions-with-%2Fbtw)など、自身の一部の機能のために内部エージェントを実行しており、それらのいずれかが終了したときにも SubagentStop が発火します。これらのイベントの場合、`agent_type` は、[`--agent`](https://code.claude.com/docs/ja/cli-reference#cli-flags) や [`agent` 設定](https://code.claude.com/docs/ja/settings-reference#agent)で設定されたものなど、セッション自体が実行されているエージェントの名前であり、セッションがエージェントなしで実行されている場合は空文字列になります。

エージェントタイプを指定する `matcher` は、空の `agent_type` には一致しません。matcher が省略されているフック、`""` または `"*"` のフック、あるいは空文字列に一致する正規表現のフックは、`agent_type` が空のイベントでも実行されます。

Claude Code v2.1.271 以降では、[`SubagentHandback`](https://code.claude.com/docs/ja/tools-reference) ツールを使用して実行されるサブエージェントは、停止する前にそのツールを通じてレポートを配信します。その場合、`last_assistant_message` フィールドには、配信されたレポートではなく、サブエージェントの締めくくりのテキスト（存在する場合）が含まれます。レポートはその呼び出しの `message` 入力であり、`SubagentHandback` に一致する `PreToolUse` または `PostToolUse` フックは、これを `tool_input.message` として受け取ります。

SubagentStop フックは、[Stop の入力](#stop-input)で説明している `background_tasks` と `session_crons` 配列も受け取ります。どちらの配列も、サブエージェントではなく親セッションのスコープです。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../abc123.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "SubagentStop",
  "stop_hook_active": false,
  "agent_id": "def456",
  "agent_type": "Explore",
  "agent_transcript_path": "~/.claude/projects/.../abc123/subagents/agent-def456.jsonl",
  "last_assistant_message": "Analysis complete. Found 3 potential issues...",
  "background_tasks": [],
  "session_crons": []
}
```

サブエージェントの実行を継続させるには、[Stop フック](#stop-decision-control)と同様に、`reason` フィールドとともに `decision: "block"` を返すか、`hookSpecificOutput.additionalContext` フィールドを返します。サブエージェントはそのテキストを受け取ります。`hookSpecificOutput` オブジェクトでは、`hookEventName` フィールドも `"SubagentStop"` に設定します。

フォアグラウンドのサブエージェントが戻った後に親セッションにコンテキストを追加するには、`Agent` ツールに対する [`PostToolUse`](#posttooluse) フックを使用します。

### TaskCreated

`TaskCreate` ツールでタスクが作成されるときに実行されます。命名規則の適用、タスクの説明の必須化、特定のタスクの作成防止に使用します。[Task ツールがないセッション](https://code.claude.com/docs/ja/tools-reference.md#task-tool-availability)では、このイベントは発火しません。

TaskCreated フックは matcher をサポートせず、すべての発生時に発火します。

#### TaskCreated の入力

[共通入力フィールド](#common-input-fields)に加えて、TaskCreated フックは `task_id`、`task_subject`、およびオプションで `task_description`、`teammate_name`、`team_name` を受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "TaskCreated",
  "task_id": "1",
  "task_subject": "Implement user authentication",
  "task_description": "Add login and signup endpoints",
  "teammate_name": "implementer",
  "team_name": "session-a1b2c3d4"
}
```

| フィールド | 説明 |
| :- | :- |
| `task_id` | 作成されるタスクの識別子 |
| `task_subject` | タスクのタイトル |
| `task_description` | タスクの詳細な説明。存在しない場合があります |
| `teammate_name` | タスクを作成するチームメイトの名前。存在しない場合があります |
| `team_name` | 非推奨。セッションから派生したチーム名です。将来のリリースで削除される予定です |
| `agent_id` | このイベントでは、この[共通入力フィールド](#common-input-fields)は、タスクを作成するサブエージェントまたは[プロセス内のチームメイト](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)を識別します。存在しない場合があります。Claude Code v2.1.290 以降が必要です |

#### TaskCreated の決定制御

TaskCreated フックは、終了コード 2 または JSON の決定によって作成をブロックできます。いずれの場合も、Claude Code はタスクを削除し、メッセージをツールのエラーとして Claude に返します。Claude Code はこのイベントからの `continue: false` を無視し、Claude は作業を続けます。

* **終了コード 2**：Claude Code は stderr のテキストをメッセージとして返します。
* **JSON `{"decision": "block", "reason": "..."}`**：Claude Code は `reason` をメッセージとして返します。

次の例は、件名が必須の形式に従っていないタスクをブロックします。

```bash theme={null}
#!/bin/bash
INPUT=$(cat)
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')

if [[ ! "$TASK_SUBJECT" =~ ^\[TICKET-[0-9]+\] ]]; then
  echo "Task subject must start with a ticket number, e.g. '[TICKET-123] Add feature'" >&2
  exit 2
fi

exit 0
```

### TaskCompleted

タスクが完了としてマークされるときに実行されます。これは 2 つの状況で発火します。いずれかのエージェントが TaskUpdate ツールを通じてタスクを明示的に完了としてマークしたとき、または[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)のチームメイトが進行中のタスクを抱えたままターンを終了したときです。タスクを閉じる前に、テストや lint チェックの合格といった完了基準を適用するために使用します。

TaskCompleted フックは matcher をサポートせず、すべての発生時に発火します。

#### TaskCompleted の入力

[共通入力フィールド](#common-input-fields)に加えて、TaskCompleted フックは `task_id`、`task_subject`、およびオプションで `task_description`、`teammate_name`、`team_name` を受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "TaskCompleted",
  "task_id": "1",
  "task_subject": "Implement user authentication",
  "task_description": "Add login and signup endpoints",
  "teammate_name": "implementer",
  "team_name": "session-a1b2c3d4"
}
```

| フィールド | 説明 |
| :- | :- |
| `task_id` | 完了するタスクの識別子 |
| `task_subject` | タスクのタイトル |
| `task_description` | タスクの詳細な説明。存在しない場合があります |
| `teammate_name` | タスクを完了するチームメイトの名前。存在しない場合があります |
| `team_name` | 非推奨。セッションから派生したチーム名です。将来のリリースで削除される予定です |
| `agent_id` | このイベントでは、この[共通入力フィールド](#common-input-fields)は、タスクを完了するサブエージェントまたは[プロセス内のチームメイト](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)を識別します。存在しない場合があります。Claude Code v2.1.290 以降が必要です |

#### TaskCompleted の決定制御

TaskCompleted フックを使用すると、タスクを開いたままにしたり、チームメイトをアイドル状態にしたりできます。

* **終了コード 2**：タスクは完了としてマークされず、stderr メッセージがフィードバックとしてモデルに返されます。
* **JSON `{"decision": "block", "reason": "..."}`**: タスクは開いたままになります。Claude は `reason` を受け取り、作業を続けます。
* **JSON `{"continue": false, "stopReason": "..."}`**: チームメイトのターンの終了時に、他の TaskCompleted フックがブロックしていても、チームメイトはタスクを進行中のままアイドル状態になります。`stopReason` はチームメイトのトランスクリプトに表示されます。`TaskUpdate` 呼び出しでは、Claude Code は `continue: false` を無視します。

次の例はテストを実行し、失敗した場合はタスクの完了をブロックします。

```bash theme={null}
#!/bin/bash
INPUT=$(cat)
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')

# テストスイートを実行する
if ! npm test 2>&1; then
  echo "Tests not passing. Fix failing tests before completing: $TASK_SUBJECT" >&2
  exit 2
fi

exit 0
```

### Stop

メインの Claude Code エージェントが応答を終えたときに実行されます。ユーザーの割り込みによって停止した場合は実行されません。その場合は
[Interrupt](#interrupt) を使用してください。API エラーでは、Stop の代わりに [StopFailure](#stopfailure) が発火します。

> [!TIP]
>
> [`/goal`](https://code.claude.com/docs/ja/goal) コマンドは、セッションスコープのプロンプトベースの Stop フックの組み込みショートカットです。フックの設定を書かずに、ある条件に向けて Claude に作業を続けさせたい場合に使用してください。

#### Stop の入力

[共通入力フィールド](#common-input-fields)に加えて、Stop フックは `stop_hook_active`、`last_assistant_message`、`background_tasks`、`session_crons` を受け取ります。`stop_hook_active` フィールドは、Claude Code が Stop フックの結果としてすでに続行している場合に `true` になります。決して解決しない条件でブロックし続けることを避けるため、この値を確認するか、トランスクリプトを処理してください。

Claude Code は連続 8 回の継続上限を適用します。Stop フックが 8 回連続でターンを継続させた後、Claude Code は次のブロックを上書きしてターンを終了します。連続継続の回数は、Claude がツールを呼び出すたびにリセットされます。上限を引き上げるには、[`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`](https://code.claude.com/docs/ja/env-vars) を設定してください。

`last_assistant_message` フィールドには Claude の最終応答のテキスト内容が含まれるため、フックはトランスクリプトファイルを解析せずにアクセスできます。読み上げフックや通知フックなど、完了したばかりのターンに対して動作するフックでは、`transcript_path` を読み取るのではなく、このフィールドを使用してください。すべてのバージョンで、Stop の時点でトランスクリプトファイルに最終メッセージが含まれているとは限らないためです。

`background_tasks` と `session_crons` 配列を使うと、フックは「セッションが完了した」状態と「バックグラウンドの作業によって再開されるのを待って一時停止している」状態を区別できます。どちらの配列も、タスクレジストリにアクセスできる場合に存在し、実行中またはスケジュール済みのものがない場合は空になります。

`background_tasks` の各エントリは 1 つの実行中のタスクを表し、次のフィールドを使用します。

| フィールド | 説明 |
| :- | :- |
| `id` | タスクの識別子 |
| `type` | `shell`、`subagent`、`monitor`、`workflow`、`teammate`、`cloud session`、`MCP task` などのわかりやすいタスクタイプのラベル。認識されないタイプの場合は、生の識別値にフォールバックします |
| `status` | 現在のタスクのステータス |
| `description` | 自由形式の説明。1000 文字に制限され、切り詰められた場合は文字列内に `… [+N chars]` マーカーが付きます |
| `command` | シェルのコマンドライン。1000 文字に制限されます。`shell` タスクと、コマンドを実行する `monitor` タスクにのみ存在します |
| `agent_type` | サブエージェントのタイプ名。`subagent` タスクにのみ存在します |
| `server` | MCP サーバー名。`monitor` および `MCP task` タスクにのみ存在します |
| `tool` | MCP ツール名。`monitor` および `MCP task` タスクにのみ存在します |
| `name` | ワークフロー名。`workflow` タスクにのみ存在します |

`session_crons` の各エントリは、`CronCreate`、`ScheduleWakeup`、`/loop` に由来する、セッションスコープのスケジュール済みの再開を 1 つ表します。

| フィールド | 説明 |
| :- | :- |
| `id` | cron タスクの識別子 |
| `schedule` | cron 式。例：`0 9 * * 1-5` |
| `recurring` | スケジュールが 1 回の発火時刻を表す単発の再開の場合は `false`、一致するたびに再発火するタスクの場合は `true` |
| `prompt` | cron の発火時に送信されるプロンプト。1000 文字に制限され、同じ `… [+N chars]` マーカーが付きます |

次の例は、実行中のシェルタスク 1 つと繰り返しの cron 1 つを含む Stop の入力を示しています。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "~/.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "Stop",
  "stop_hook_active": true,
  "last_assistant_message": "I've completed the refactoring. Here's a summary...",
  "background_tasks": [
    {
      "id": "task-001",
      "type": "shell",
      "status": "running",
      "description": "tail logs",
      "command": "tail -f /var/log/syslog"
    }
  ],
  "session_crons": [
    {
      "id": "cron-001",
      "schedule": "0 9 * * 1-5",
      "recurring": true,
      "prompt": "check the build"
    }
  ]
}
```

#### Stop の決定制御

`Stop` と `SubagentStop` フックは、Claude が続行するかどうかを制御できます。すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、フックスクリプトは次のイベント固有のフィールドを返すことができます。

| フィールド | 説明 |
| :- | :- |
| `decision` | `"block"` は Claude の停止を阻止します。Claude の停止を許可するには省略します |
| `reason` | Claude が続行すべき理由を伝えます |
| `hookSpecificOutput.additionalContext` | Claude へのエラーではないフィードバック。Claude がそれに対応できるよう、会話が続行されます |

終了コード 2 で終了してブロックするフックは、`reason` と同じ方法で処理されます。Claude は stderr メッセージを、続行すべき理由の説明として受け取ります。

```json theme={null}
{
  "decision": "block",
  "reason": "The tests still fail. Fix them before you stop."
}
```

テストの実行など、停止する前に Claude にもう 1 つ指示を与えるには、`additionalContext` フィールドで指示を返します。Claude は作業を続け、そのテキストを受け取ります。

`Stop` フックが次の JSON を返すと、ターミナルのトランスクリプトに `Stop hook says: Please run the test suite before finishing` が表示されます。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "Stop",
    "additionalContext": "Please run the test suite before finishing"
  }
}
```

Claude が JSON スキーマに一致する[構造化出力](https://code.claude.com/docs/ja/headless.md#get-structured-output)を返すと、`Stop` フックが実行されます。フックがブロックした場合や `additionalContext` を返した場合でも、ターンは終了することがあります。

### StopFailure

API エラーによってターンが終了したときに、[Stop](#stop) の代わりに実行されます。Claude Code は、[`terminalSequence`](#emit-terminal-notifications) を除き、フックの出力と終了コードを無視します。失敗をログに記録したり、アラートを送信したり、復旧のためのアクションを実行したりするために使用します。

#### StopFailure の入力

[共通入力フィールド](#common-input-fields)に加えて、StopFailure フックは `error`、オプションの `error_details`、オプションの `last_assistant_message` を受け取ります。`error` フィールドはエラーの種類を示し、matcher のフィルタリングに使用されます。

| フィールド | 説明 |
| :- | :- |
| `error` | エラーの種類: `rate_limit`、`authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error`、`unknown` のいずれか。HTTP `529` の過負荷レスポンスの場合、値は `server_error` になります |
| `error_details` | エラーに関する追加の詳細（利用可能な場合） |
| `last_assistant_message` | 会話に表示されるレンダリング済みのエラーテキスト。このフィールドに Claude の会話の出力が含まれる `Stop` や `SubagentStop` とは異なり、`StopFailure` では `"API Error: Rate limit reached"` のような API エラー文字列そのものが含まれます |

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "StopFailure",
  "error": "rate_limit",
  "error_details": "429 Too Many Requests",
  "last_assistant_message": "API Error: Rate limit reached"
}
```

StopFailure フックには決定制御はありません。

### Interrupt

`Esc` を押したときなど、メイン会話で中断によって Claude のターンが終了したときに実行されます。中断されたターンをログに記録したり、中断後のクリーンアップを行ったりするために使用します。[`terminalSequence`](#emit-terminal-notifications) を除き、Claude Code はフックの出力と終了コードを無視します。

Claude Code v2.1.335 以降が必要です。

`.claude/settings.json` のこのエントリは、[jq](https://jqlang.org/) を使用して、[source](#interrupt-input) が `user` である中断をログに記録します：

```json theme={null}
{
  "hooks": {
    "Interrupt": [
      {
        "matcher": "user",
        "hooks": [
          { "type": "command", "command": "jq -c '{source, reason}' >> ~/claude-interrupts.log" }
        ]
      }
    ]
  }
}
```

フックをテストするには、Claude が応答している間に `Esc` を押します。フックは `{"source":"user","reason":"stop"}` を `~/claude-interrupts.log` に追記します。他の source もログに記録するには、`matcher` を削除します。

フックの実行中でも次のプロンプトを送信できます。デフォルトの [`timeout`](#timeouts) は 30 秒です。Claude Code の終了中、または `Ctrl+Enter` で[キューに入れたメッセージを送信](https://code.claude.com/docs/ja/interactive-mode.md#when-claude-code-sends-what-you-queued)してターンを中断した場合、フックは実行されません。

#### Interrupt の入力

[共通の入力フィールド](#common-input-fields)に加えて、Interrupt フックは `source`、`reason`、省略可能な `via` を受け取ります。フィルタリングするには、`matcher` に `source` の値を設定します。

| フィールド | 値 | タイミング |
| :- | :- | :- |
| `source` | `user` | 人がターンを停止した場合、またはリクエストに送信者が示されていない場合（Agent SDK の `interrupt()` 呼び出しなど） |
| `source` | `session` | 別のセッションの Claude がターンを停止した場合 |
| `source` | `system` | フック、プラグイン、権限チェック、またはサービスがターンを停止した場合（`interrupt` を `true` に設定する [PermissionRequest フック](#permissionrequest-decision-control)など） |
| `reason` | `stop` | Claude の作業中に `Esc`、`Ctrl+C`、または停止リクエストが届いた場合 |
| `reason` | `permission_denied` | 拒否によってターンが終了した場合（権限プロンプトでの `Esc` を含む） |
| `reason` | `rewind` | 以前のメッセージに巻き戻した場合、または Claude が拒否した後にプロンプトを編集した場合 |
| `reason` | `other` | その他の理由でターンが停止した場合 |
| `via` | `terminal` | 中断がセッション自身のターミナルから来た場合 |
| `via` | `client` | 中断がアプリやサービス（Agent SDK プログラムなど）からのリクエストである場合 |

この例は、Claude が応答している間に `Esc` を押した後の入力を示しています：

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "Interrupt",
  "source": "user",
  "reason": "stop",
  "via": "terminal"
}
```

### TeammateIdle

[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)のチームメイトがターンを終了した後、アイドル状態になろうとしているときに実行されます。lint チェックの合格を必須にしたり、出力ファイルが存在することを確認したりするなど、チームメイトが作業を停止する前に品質ゲートを適用するために使用します。

TeammateIdle フックは matcher をサポートせず、すべての発生時に発火します。

#### TeammateIdle の入力

[共通入力フィールド](#common-input-fields)に加えて、TeammateIdle フックは `teammate_name` と `team_name` を受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "TeammateIdle",
  "teammate_name": "researcher",
  "team_name": "session-a1b2c3d4"
}
```

| フィールド | 説明 |
| :- | :- |
| `teammate_name` | アイドル状態になろうとしているチームメイトの名前 |
| `team_name` | 非推奨。セッションから派生したチーム名です。将来のリリースで削除される予定です |
| `agent_id` | このイベントでは、この[共通入力フィールド](#common-input-fields)は、アイドル状態になろうとしている[プロセス内のチームメイト](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)を識別します。存在しない場合があります。Claude Code v2.1.290 以降が必要です |

#### TeammateIdle の決定制御

TeammateIdle フックを使用すると、チームメイトに作業を続けさせたり、アイドル状態にさせたりできます。

* **終了コード 2**: チームメイトは stderr のメッセージをフィードバックとして受け取り、作業を続けます。
* **JSON `{"decision": "block", "reason": "..."}`**: チームメイトは `reason` を受け取り、作業を続けます。
* **JSON `{"continue": false, "stopReason": "..."}`**: 他の TeammateIdle フックがブロックしていても、チームメイトは[アイドル状態になります](https://code.claude.com/docs/ja/agent-teams.md#start-your-first-agent-team)。`stopReason` はチームメイトのトランスクリプトに表示されます。

次の例は、チームメイトがアイドル状態になるのを許可する前に、ビルドアーティファクトが存在することを確認します。

```bash theme={null}
#!/bin/bash

if [ ! -f "./dist/output.js" ]; then
  echo "Build artifact missing. Run the build before stopping." >&2
  exit 2
fi

exit 0
```

### ConfigChange

セッション中に設定ファイルが変更されたときに実行されます。設定の変更を監査したり、[その後に続く再読み込みをブロック](#configchange-decision-control)したりするために使用します。

matcher は設定のソースでフィルタリングします。

| Matcher | 発火するタイミング |
| :- | :- |
| `user_settings` | `~/.claude/settings.json` が変更されたとき |
| `project_settings` | `.claude/settings.json` が変更されたとき |
| `local_settings` | `.claude/settings.local.json` が変更されたとき |
| `policy_settings` | `managed-settings.json` または `managed-settings.d/` 内のファイルが変更されたとき |
| `skills` | ユーザーまたはプロジェクトの `.claude/skills/`、`.claude/commands/`、または `.claude/agents/` フォルダ内の Markdown ファイルが変更されたとき |

次のような変更は、フックを実行せずに反映されます。

* **Yes, and don't ask again**、`/permissions`、または `/model` で保存したルールと設定（保存元のセッション内）。同じファイルを別の開いているセッションが読み込む場合、そのセッションではフックが実行されます。
* [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、macOS の管理プリファレンス、または Windows レジストリポリシーの更新
* [`wslInheritsWindowsSettings`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings) を使用している WSL で、Windows 側の管理設定ファイルが変更された場合（Claude Code はポリシーのポーリング時にこれを取り込みます）

次の例は、セキュリティ監査のために設定の変更をログに記録します。

```json theme={null}
{
  "hooks": {
    "ConfigChange": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/audit-config-change.sh",
            "args": []
          }
        ]
      }
    ]
  }
}
```

#### ConfigChange の入力

[共通入力フィールド](#common-input-fields)に加えて、ConfigChange フックは `source` と、オプションで `file_path` を受け取ります。`source` フィールドはどの種類の設定が変更されたかを示し、`file_path` は変更された特定のファイルへのパスを提供します。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "ConfigChange",
  "source": "project_settings",
  "file_path": "/Users/.../my-project/.claude/settings.json"
}
```

Git ブランチを切り替えたときなど、複数のスキル、コマンド、またはエージェントのファイルが同時に変更された場合、フックはそれらすべてに対して 1 回だけ実行されることがあります。その場合、`file_path` フィールドには、それらのファイルのいずれか 1 つ、またはそれらを含むフォルダーが示されます。

#### ConfigChange の決定制御

変更の後に続く[設定](https://code.claude.com/docs/ja/settings.md#when-edits-take-effect)または[スキル](https://code.claude.com/docs/ja/skills.md#live-change-detection)の再読み込みをブロックするには、`ConfigChange` フックを終了コード 2 で終了させるか、`"decision": "block"` を返します。設定の変更を破棄するには、ディスク上で変更を元に戻し、実行中の各セッションを再起動します。

次の表は、再読み込みをブロックするためのトップレベルの JSON 出力フィールドを説明しています。

| フィールド | 説明 |
| :- | :- |
| `decision` | `"block"` は再読み込みをスキップします。許可する場合は省略します |
| `reason` | 受け付けられますが、表示されることはありません |

```json theme={null}
{
  "decision": "block",
  "reason": "Configuration changes to project settings require admin approval"
}
```

`policy_settings` の変更はブロックできません。マシン上の管理設定ファイルが変更されたときには `policy_settings` ソースに対してもフックが発火するため、それらの編集をログに記録するために使用できますが、ブロックの決定は無視されます。これにより、エンタープライズで管理された設定が常に反映されることが保証されます。[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)が届いたときや更新されたときには、Claude Code は `ConfigChange` フックを実行しません。

Claude Code は ConfigChange フックの JSON 出力のうちブロックの決定に基づいて動作し、`systemMessage` と `continue` は破棄します。`reason` でブロックした場合も、終了コード 2 の stderr でブロックした場合も、ブロックされた変更についてユーザーや Claude にメッセージが表示されることはありません。Claude Code はデバッグログに 1 行を書き込むだけです。

### CwdChanged

メインの会話内のシェルコマンドが作業ディレクトリを変更したとき、たとえば Claude が `cd` コマンドを実行したときに実行されます。環境変数の再読み込み、プロジェクト固有のツールチェーンの有効化、セットアップスクリプトの自動実行など、ディレクトリの変更に反応するために使用します。ディレクトリごとの環境を管理する [direnv](https://direnv.net/) のようなツールでは、[FileChanged](#filechanged) と組み合わせて使用します。

CwdChanged フックは [`CLAUDE_ENV_FILE`](#persist-environment-variables) にアクセスできます。フックがそのファイルに変数を書き込むと、それらの変数は次の CwdChanged イベントで Claude Code がクリアするまで、後続の Bash コマンドに引き継がれます。

CwdChanged は matcher をサポートせず、すべての発生時に発火します。

#### CwdChanged の入力

[共通入力フィールド](#common-input-fields)に加えて、CwdChanged フックは `old_cwd` と `new_cwd` を受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project/src",
  "hook_event_name": "CwdChanged",
  "old_cwd": "/Users/my-project",
  "new_cwd": "/Users/my-project/src"
}
```

#### CwdChanged の出力

すべてのフックで利用できる [JSON 出力フィールド](#json-output)に加えて、CwdChanged フックは `watchPaths` を返して、[FileChanged](#filechanged) が監視するファイルパスを動的に設定できます。

| フィールド | 説明 |
| :- | :- |
| `watchPaths` | 絶対パスの配列。現在の動的監視リストを置き換えます。`matcher` 設定のパスは常に監視されます。空の配列を返すと動的リストがクリアされます。これは新しいディレクトリに移動したときの典型的な使い方です |

CwdChanged フックには決定制御がありません。ディレクトリの変更をブロックすることはできません。

Claude Code は、これらのフックの JSON 出力から `watchPaths` と `systemMessage` を読み取り、`continue` は破棄します。対話型セッションでは、`systemMessage` を短いターミナル通知として表示します。このメッセージは SDK のメッセージストリームには届きません。

### DirectoryAdded

セッションの途中で `/add-dir` コマンドを使用して作業ディレクトリを追加した後、または SDK クライアントが `register_repo_root` 制御リクエストでディレクトリを追加した後に実行されます。新しく追加されたリポジトリの依存関係をインストールするなど、リポジトリの準備に使用します。

Claude Code は、次の場合にはこのイベントを発火しません。

* `--add-dir` 起動フラグでディレクトリを渡した場合。これらのディレクトリは [SessionStart](#sessionstart) で対応します
* `/permissions` の Workspace タブでディレクトリを追加した場合
* すでに作業ディレクトリであるディレクトリ、または作業ディレクトリ内のディレクトリを追加した場合

Claude Code はサンドボックスと権限の状態を更新した後に DirectoryAdded を発火するため、フックの実行時には、サンドボックス化されたツールからすでに新しいディレクトリが見える状態になっています。フックのコマンド自体はサンドボックス外で実行されます。

Claude Code はフックを待ちません。追加はすぐに完了し、フックはデフォルトの 600 秒のタイムアウトでバックグラウンドで実行されます。

matcher は、ディレクトリがどのように追加されたかでフィルタリングします。

| Matcher | 発火するタイミング |
| :- | :- |
| `slash_command` | `/add-dir` でディレクトリを追加したとき |
| `register_repo_root` | SDK クライアントが `register_repo_root` 制御リクエストでディレクトリを追加したとき |

#### DirectoryAdded の入力

[共通入力フィールド](#common-input-fields)に加えて、DirectoryAdded フックは `directory` と `source` を受け取ります。

| フィールド | 説明 |
| :- | :- |
| `directory` | 追加されたディレクトリの絶対パス |
| `source` | ディレクトリの追加方法。`/add-dir` の場合は `"slash_command"`、SDK の制御リクエストの場合は `"register_repo_root"` |

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project",
  "hook_event_name": "DirectoryAdded",
  "directory": "/Users/my-other-repo",
  "source": "slash_command"
}
```

DirectoryAdded フックには決定制御がありません。フックの実行時には追加がすでに完了しているため、追加をブロックすることはできません。Claude Code はこれらのフックの JSON 出力から `continue` フィールドを破棄し、残りはソースに応じて異なる方法で表示します。

* `slash_command`：フックが `systemMessage` の値を返した場合、または失敗した場合、Claude はその値と失敗数を読み取り、ユーザーの次のプロンプトを待たずに応答します。ユーザーには応答のみが表示されます。失敗の完全な出力はデバッグログに送られます
* `register_repo_root`：Claude Code は `systemMessage` の出力と失敗の出力をデバッグログにのみ書き込みます

### FileChanged

監視対象のファイルがディスク上で変更されたときに実行されます。Claude Code はツール呼び出しを調べるのではなく、ファイルシステムウォッチャーで変更を検出するため、ファイルを何が変更したかに関係なくフックを実行します。`Edit` や `Write` のツール呼び出し、Claude が `Bash` で実行するスクリプト、あるいは Claude Code とはまったく無関係のプロセスのいずれでも同様です。一般的な用途は、プロジェクトの設定ファイルが変更されたときに環境変数を再読み込みすることです。

このイベントの `matcher` には 2 つの役割があります。

* **監視リストを構築する**: 値は `|` で分割され、各セグメントが作業ディレクトリ内のリテラルなファイル名として登録されます。そのため `".envrc|.env"` はちょうどこの 2 つのファイルを監視します。ここでは正規表現パターンは役に立ちません。`^\.env` のような値は、文字どおり `^\.env` という名前のファイルを監視します。
* **実行するフックを絞り込む**: 監視対象のファイルが変更されると、同じ値が標準の [matcher ルール](#matcher-patterns)に従い、変更されたファイルのベース名に対して照合され、実行するフックグループが絞り込まれます。

次の例は、`Bash` コマンドや外部スクリプトによる書き換えも含め、`data.csv` が変更されるたびにその改行コードを正規化します。

```json theme={null}
{
  "hooks": {
    "FileChanged": [
      {
        "matcher": "data.csv",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/normalize-line-endings.sh"
          }
        ]
      }
    ]
  }
}
```

このフックは、stdin で受け取る [JSON 入力](#filechanged-input)の `file_path` フィールドから、変更されたファイルの絶対パスを読み取ります。`grep` によるガードは `perl` が削除するものと同じもの、つまり行末の CR を検査するため、正規化後の実行ではファイルに触れずに終了します。これより緩いガードにすると無限ループになります。`perl -i` は何も置換しない場合でもファイルを書き換え、Claude Code は書き換えのたびにフックを再実行するためです。このスクリプトを `/path/to/normalize-line-endings.sh` に保存し、実行可能にしてください。

```bash theme={null}
#!/bin/bash
FILE=$(jq -r .file_path)
if grep -q $'\r$' "$FILE"; then
  perl -pi -e 's/\r$//' "$FILE"
fi
```

フックが動作することを確認するには、`Bash` コマンドで `data.csv` に CRLF の行を追記するよう Claude に依頼します。Claude Code がフックを実行し、ファイルの改行コードは LF になります。

事前に名前を指定できないファイルを監視するには、フックから [`watchPaths`](#filechanged-output) を返して監視リストを動的に更新します。Claude Code は、監視するファイルを何かが指定したときにのみウォッチャーを起動します。そのため、少なくとも 1 つのファイルを指定する matcher を持つ FileChanged グループか、`watchPaths` を返す [SessionStart](#sessionstart-decision-control) フックまたは [CwdChanged](#cwdchanged) フックで、リストに初期値を与えてください。監視対象のファイルが変更されたときには引き続き matcher によって実行するフックグループが絞り込まれるため、動的なパスを処理するグループでは matcher を省略してください。省略した matcher は監視対象のすべてのファイルに一致し、監視リストには何も追加しません。`"*"` の matcher もすべてのファイルに一致しますが、Claude Code はほかの値と同様にこれを監視リストに登録し、`*` という名前のリテラルなファイルとして扱います。

FileChanged フックは [`CLAUDE_ENV_FILE`](#persist-environment-variables) にアクセスできます。このファイルに書き込まれた変数は、次の [CwdChanged](#cwdchanged) イベントで Claude Code がクリアするまで、以降の Bash コマンドに引き継がれます。

#### FileChanged の入力

[共通の入力フィールド](#common-input-fields)に加えて、FileChanged フックは `file_path` と `event` を受け取ります。

| フィールド | 説明 |
| :- | :- |
| `file_path` | 変更されたファイルの絶対パス |
| `event` | 発生した内容。変更されたファイルは `"change"`、作成されたファイルは `"add"`、削除されたファイルは `"unlink"` |

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../transcript.jsonl",
  "cwd": "/Users/my-project",
  "hook_event_name": "FileChanged",
  "file_path": "/Users/my-project/.envrc",
  "event": "change"
}
```

#### FileChanged の出力

すべてのフックで使用できる [JSON 出力フィールド](#json-output)に加えて、FileChanged フックは `watchPaths` を返して、監視するファイルパスを動的に更新できます。

| フィールド | 説明 |
| :- | :- |
| `watchPaths` | 絶対パスの配列。現在の動的な監視リストを置き換えます。`matcher` の設定に含まれるパスは常に監視されます。変更されたファイルに基づいて、フックスクリプトが監視すべき追加のファイルを見つけた場合に使用します |

FileChanged フックには判定の制御がありません。ファイルの変更が発生するのをブロックすることはできません。

Claude Code は JSON 出力から `watchPaths` と `systemMessage` を読み取り、`continue` は破棄します。対話セッションでは、`systemMessage` を短いターミナル通知として表示します。このメッセージは SDK のメッセージストリームには届きません。

### WorktreeCreate

次のようなケースで Claude Code が worktree を作成するときに実行されます。

* `claude --worktree` でセッションを開始した
* Claude がセッション中に worktree を作成し、[`EnterWorktree`](https://code.claude.com/docs/ja/tools-reference#enterworktree-tool-behavior) ツールでその worktree に切り替えた
* [サブエージェントが `isolation: "worktree"` を使用した](https://code.claude.com/docs/ja/worktrees#isolate-subagents-with-worktrees)
* [ワークフロー](https://code.claude.com/docs/ja/workflows.md#migrate-many-files-in-parallel)がエージェントを専用の worktree で実行した
* Claude Code が[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#how-file-edits-are-isolated)を専用の worktree に分離した
* `worktree` モードの [`claude remote-control`](https://code.claude.com/docs/ja/remote-control#start-a-remote-control-session) が専用の worktree でセッションを開始した

WorktreeCreate フックは、Claude が Bash を通じて追加する worktree に対しては実行されません。また、`--worktree` と [`--tmux`](https://code.claude.com/docs/ja/cli-reference#cli-flags) で起動したときに作成される worktree に対しては、プラグインのフックは実行されません。

* **Bash を通じた `git worktree add`**: そのコマンドを検査またはブロックするには、`Bash` matcher を持つ [`PreToolUse`](#pretooluse) フックを追加してください。
* **`--worktree` と `--tmux` の併用**: Claude Code はプラグインを読み込む前に worktree を作成するため、プラグインの WorktreeCreate フックは実行されません。両方のフラグでフックを実行させるには、代わりに[設定ファイル](#configuration)でフックを定義してください。v2.1.300 より前は、`--worktree` 単独の場合でもプラグインの WorktreeCreate フックは実行されませんでした。

デフォルトでは、Claude Code は `git worktree` を使って分離された作業コピーを作成します。WorktreeCreate フックを設定すると、このデフォルトの git の動作が置き換えられ、SVN、Perforce、Mercurial などの別のバージョン管理システムを使用できるようになります。

フックはデフォルトの動作を置き換えるため、CLI は [`.worktreeinclude`](https://code.claude.com/docs/ja/worktrees#copy-gitignored-files-into-worktrees) を処理しません。`.env` のようなローカルの設定ファイルを新しい worktree にコピーする必要がある場合は、フックスクリプトの中で行ってください。

フックは、作成した worktree ディレクトリへのパスを返す必要があります。Claude Code はこのパスを、分離されたセッションの作業ディレクトリとして使用します。各フックタイプがパスを返す方法については、[WorktreeCreate の出力](#worktreecreate-output)を参照してください。

Claude Code はフックの成功と返されたパスに基づいて動作し、`systemMessage` と `continue` は破棄します。

次の例は SVN の作業コピーを作成し、Claude Code が使用するパスを出力します。リポジトリの URL は自分のものに置き換えてください。

```json theme={null}
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'NAME=$(jq -r .name); DIR=\"$HOME/.claude/worktrees/$NAME\"; svn checkout https://svn.example.com/repo/trunk \"$DIR\" >&2 && echo \"$DIR\"'"
          }
        ]
      }
    ]
  }
}
```

このフックは stdin の JSON 入力から worktree の `name` を読み取り、新しいディレクトリに新規のコピーをチェックアウトして、そのディレクトリのパスを出力します。最後の行の `echo` が、Claude Code が worktree のパスとして読み取るものです。パスの妨げにならないよう、それ以外の出力はすべて stderr にリダイレクトしてください。

#### WorktreeCreate の入力

[共通の入力フィールド](#common-input-fields)に加えて、WorktreeCreate フックは `name` フィールドを受け取ります。これは新しい worktree のスラッグ識別子で、ユーザーが指定したものか自動生成されたもの（例: `bold-oak-a3f2`）です。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "WorktreeCreate",
  "name": "feature-auth"
}
```

#### WorktreeCreate の出力

WorktreeCreate フックは、標準の許可/ブロックの判定モデルを使用しません。代わりに、フックの成功または失敗によって結果が決まります。フックは、作成した worktree ディレクトリへのパスを返す必要があります。

* **コマンドフック**（`type: "command"`）: パスを stdout の最後の空でない行として出力します。Claude Code はその行を読み取る前に ANSI エスケープコードを取り除くため、`echo` より前に出力されたシェルの起動バナーは無視されます。フックのそれ以外の出力は stderr にリダイレクトしてください。
* **HTTP フック**（`type: "http"`）: レスポンス本文で `{ "hookSpecificOutput": { "hookEventName": "WorktreeCreate", "worktreePath": "/absolute/path" } }` を返します。

フックが失敗した場合やパスを生成しなかった場合、worktree の作成はエラーで失敗します。Claude Code は相対パスを、フックが実行されたディレクトリを基準に解決し、パス内の `.` や `..` のセグメントを畳み込みます。解決後のパスが Claude Code が移動できるディレクトリでない場合、セッションはそのパスを示すエラーを出力し、コード 1 で終了します。

Claude Code は、`.` や `..` のセグメントを含む絶対パスと、リポジトリルート以下でシンボリックリンクを経由するパスを拒否します。エラーには拒否された構成要素が示されます。リポジトリにコミットされたシンボリックリンクによって、worktree がリポジトリの外にリダイレクトされる可能性があるためです。リポジトリ内のシンボリックリンクを経由しない、正規化されたパスを返してください。

### WorktreeRemove

[`WorktreeCreate`](#worktreecreate) フックが作成した worktree を Claude Code がクリーンアップするときに実行されます。このイベントは次の場合に発生します。

* 対話的な [worktree セッション](https://code.claude.com/docs/ja/worktrees.md#start-claude-in-a-worktree)を終了し、Claude Code に確認されたときに worktree の削除を選択した
* [名前を付けていない](https://code.claude.com/docs/ja/sessions.md#name-your-sessions)対話的な worktree セッションを終了し、Claude Code が変更済みまたは未追跡のファイルを見つけなかったため、確認なしで worktree を削除した
* worktree で実行されている[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#what-deleting-a-session-removes)を削除した
* セッション中に worktree を終了して削除するよう Claude に依頼し、Claude が [`ExitWorktree`](https://code.claude.com/docs/ja/tools-reference) ツールでそれを削除した
* [`claude remote-control`](https://code.claude.com/docs/ja/remote-control#start-a-remote-control-session) が `worktree` モードで開始したセッションがクラッシュせずに終了し、Claude Code がその worktree に変更済みまたは未追跡のファイルも新しいコミットも見つけなかった
* `worktree` モードで開始したセッションがまだ実行中の状態で `claude remote-control` を停止し、Claude Code がそれらの worktree に変更済みまたは未追跡のファイルも新しいコミットも見つけなかった

サブエージェントやワークフローのエージェントが終了したとき、Claude Code は WorktreeCreate フックがそのエージェントのために作成した worktree を保持し、WorktreeRemove フックは実行しません。作業が完了したら、それらの worktree は自分で削除してください。

`claude remote-control` が worktree をクリーンアップする場合、フックはプロンプトなしで実行されるものと考えてください。フックで作成された worktree の削除を Claude に依頼した場合、Claude が [`discard_changes: true`](https://code.claude.com/docs/ja/agent-sdk/typescript#exitworktree) を渡さない限り、`ExitWorktree` は拒否するものと考えてください。

> [!WARNING]
>
> フックがディレクトリを削除する前に、コミットされていない作業と、内部にマウントされたディスクがないかを確認させてください。Claude Code は git を使って変更を探すため、worktree が git のチェックアウト内にない場合、コミットされていない作業は検出されません。`rm -rf` はマウントされたディスク上のファイルも削除します。

git ベースの worktree では、Claude Code は `git worktree remove` でクリーンアップを自動的に処理します。WorktreeCreate フックを設定した場合は、WorktreeRemove フックと組み合わせてクリーンアップを制御してください。

* **WorktreeRemove フックがない場合**: 終了時または `ExitWorktree` による削除では Claude Code は git にフォールバックし、`claude remote-control` がクリーンアップする場合は worktree を保持します。
  * **worktree セッションを終了した場合、または Claude が `ExitWorktree` を呼び出した場合**: Claude Code は WorktreeCreate フックが返したパスを `git worktree remove --force` と同じように削除するため、git が認識している worktree は削除されます。git が認識していない worktree（たとえば、フックが git 以外のバージョン管理システムで作成したもの）はディスク上に残ります。
  * **`claude remote-control` がセッションの worktree をクリーンアップする場合**: worktree はディスク上に残り、`claude remote-control` を実行しているターミナルに `worktree removal failed, kept: <path>` と表示されます。
  * **バックグラウンドセッションを削除した場合**: [セッションの削除で削除されるもの](https://code.claude.com/docs/ja/agent-view.md#what-deleting-a-session-removes)を参照してください。
* **フックが 0 で終了した場合**: Claude Code は git にフォールバックしないため、worktree のディレクトリがまだ残っている場合は自分で削除してください。
* **フックが 0 以外で終了した場合**: その後も `worktree_path` のディレクトリが存在していれば削除は失敗し、worktree は git へのフォールバックなしにディスク上に残ります。0 以外で終了する前にディレクトリを削除したフックは、削除済みとみなされます。失敗の報告方法については、[WorktreeRemove の入力](#worktreeremove-input)を参照してください。

Claude Code は WorktreeCreate フックが返したパスしか知らないため、フックで作成された worktree に属するブランチを削除することはありません。WorktreeCreate フックでブランチを作成する場合は、WorktreeRemove フックでそのブランチを削除してください。Claude Code は、`systemMessage` や `continue` など、WorktreeRemove フックの [JSON 出力フィールド](#json-output)を破棄します。

バックグラウンドセッションの削除では、Claude Code はフックを実行する前に保存されている worktree のパスを検証し、シンボリックリンクであるパスや、リポジトリルート以下でシンボリックリンクを経由するパスを拒否します。この経路では、まだファイルを含む worktree に対してフックが実行されるのは、[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md#what-deleting-a-session-removes)で削除を確定した場合のみです。そのような worktree に対しては、[`claude rm`](https://code.claude.com/docs/ja/agent-view#manage-sessions-from-the-shell) は代わりにセッションと worktree を保持します。

#### WorktreeRemove の入力

[共通の入力フィールド](#common-input-fields)に加えて、WorktreeRemove フックは `worktree_path` フィールドを受け取ります。これは削除される worktree の絶対パスです。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "WorktreeRemove",
  "worktree_path": "/Users/.../my-project/.claude/worktrees/feature-auth"
}
```

フックが 0 以外で終了し、その後も `worktree_path` のディレクトリが存在する場合、削除は失敗します。

* バックグラウンドセッションを削除しようとしていた場合は、セッションも残ります。[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md#what-deleting-a-session-removes)の拒否メッセージには、`exited 1` のようにフックがどのように終了したかが示され、stderr の冒頭が引用され、セッションを再度削除した場合にディレクトリが強制的に削除されるかどうかが示されます。
* `claude remote-control` がセッションの worktree をクリーンアップしていた場合は、それを実行しているターミナルに `worktree removal failed, kept: <path>` と表示されます。

### PreCompact

Claude Code がコンテキスト圧縮の操作を実行する直前に実行されます。

matcher の値は、圧縮が手動でトリガーされたか自動でトリガーされたかを示します。

| Matcher | 発生するタイミング |
| :- | :- |
| `manual` | `/compact` |
| `auto` | 会話が[自動圧縮ウィンドウ](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window)に達したときの自動圧縮、および[アイドル時の圧縮](https://code.claude.com/docs/ja/settings-reference.md#idlecompaction) |

圧縮をブロックするには、終了コード 2 で終了します。手動の `/compact` の場合、stderr のメッセージがユーザーに表示されます。`"decision": "block"` を含む JSON を返してブロックすることもできます。

自動圧縮をブロックした場合の効果は、それが発生したタイミングによって異なります。コンテキストの上限に達する前に先回りして圧縮がトリガーされた場合、Claude Code は圧縮をスキップし、会話は圧縮されないまま続行されます。API からすでに返されたコンテキスト上限エラーから回復するために圧縮がトリガーされた場合は、元のエラーが表面化し、現在のリクエストは失敗します。

Claude Code は、PreCompact フックの `systemMessage` フィールドと `continue` フィールドを破棄します。

#### PreCompact の入力

[共通の入力フィールド](#common-input-fields)に加えて、PreCompact フックは `trigger` と `custom_instructions` を受け取ります。`manual` の場合、`custom_instructions` にはユーザーが `/compact` に渡した内容が含まれ、何も渡さなかった場合は `null` になります。`auto` の場合、`custom_instructions` は `null` です。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "PreCompact",
  "trigger": "manual",
  "custom_instructions": null
}
```

#### PreCompact の出力

PreCompact フックが 0 で終了してブロックしない場合、Claude Code はその stdout を圧縮の要約に対する指示として使用します。この stdout はフックごとに 10,000 文字未満にしてください。それより長い出力は、Claude Code が上限で切り詰めてマーカーを追加します。

### PostCompact

Claude Code がコンテキスト圧縮の操作を完了した後に実行されます。このイベントを使って、圧縮後の新しい状態に対応できます。たとえば、生成された要約をログに記録したり、外部の状態を更新したりできます。Claude Code は、PostCompact フックの `systemMessage` フィールドと `continue` フィールドを破棄します。

`PreCompact` と同じ matcher の値が適用されます。

| Matcher | 発生するタイミング |
| :- | :- |
| `manual` | `/compact` の後 |
| `auto` | 会話が[自動圧縮ウィンドウ](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window)に達したときの自動圧縮の後、および[アイドル時の圧縮](https://code.claude.com/docs/ja/settings-reference.md#idlecompaction)の後 |

#### PostCompact の入力

[共通の入力フィールド](#common-input-fields)に加えて、PostCompact フックは `trigger` と `compact_summary` を受け取ります。`compact_summary` フィールドには、圧縮操作によって生成された会話の要約が含まれます。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "PostCompact",
  "trigger": "manual",
  "compact_summary": "Summary of the compacted conversation..."
}
```

PostCompact フックには判定制御がありません。

### PreModelSwitch

ユーザーまたはクライアントが要求したモデルの切り替えを Claude Code が適用する前に実行されます。切り替えをブロックしたり、確認を求めたり、切り替えにかかるコストを事前に表示したりするために使用します。

PreModelSwitch には Claude Code v2.1.251 以降が必要です。Claude Code は次のリクエストに対してこれを実行します。

* `/model <name>` および `/model` のピッカー
* `Option+P` または `Alt+P` のモデルピッカー
* `/config` の Model 設定
* [fast mode](https://code.claude.com/docs/ja/fast-mode.md) をオンにしたことでセッションのモデルが変わる場合
* [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/typescript.md#query-object) のホストまたは [Remote Control](https://code.claude.com/docs/ja/remote-control.md) からの `set_model` リクエスト、または `apply_flag_settings` リクエストでのモデル変更

Claude Code は、[モデルの自動フォールバック](https://code.claude.com/docs/ja/model-config.md#automatic-model-fallback)やセッション再開時のモデルの復元など、自身で行う切り替えに対しては PreModelSwitch フックを実行しません。これらの変更は [PostModelSwitch](#postmodelswitch) にのみ届きます。

Claude Code は、`[1m]` サフィックスを無視して、セッションの切り替え先モデルの正規名と matcher を比較します。`opus` のようなエイリアス、日付付きのモデル ID、Amazon Bedrock のモデル ID のようなプロバイダー固有の ID はすべて、解決先の 1 つの正規名に一致します。そのため、`claude-opus-5` は Opus 5 のあらゆる表記をカバーします。

たとえば [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)だけが知っているカスタムモデル ID のように、Claude Code が切り替え先の正規名を特定できない場合は、matcher に関係なくすべての PreModelSwitch フックを実行します。したがって、ブロックを行うフックは matcher だけに頼らず、入力の `to_model` を確認する必要があります。

matcher は次のいずれかの形式で記述します。

* 完全一致の名前
* `claude-opus-4-6|claude-opus-5` のような `|` 区切りのリスト
* `.*opus.*` のような正規表現

次の例は完全一致の名前の matcher を使用し、さらにフック入力の `to_model` も確認して、`opus-4-6` を含むモデル ID への切り替えを終了コード 2 で終了することで拒否します。

> [tab] macOS/Linux
>
> このコマンドは `jq` で `to_model` フィールドを読み取り、入力を読み取れない場合は切り替えをブロックします。
>
> ```json theme={null}
> {
>   "hooks": {
>     "PreModelSwitch": [
>       {
>         "matcher": "claude-opus-4-6",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "TO_MODEL=$(jq -er '.to_model // \"\"') || { echo \"Blocked: can't read hook input\" >&2; exit 2; }; case \"$TO_MODEL\" in *opus-4-6*) echo 'Opus 4.6 is retired for this project. Use a newer model.' >&2; exit 2;; esac"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

> [tab] Windows (PowerShell)
>
> PowerShell でスクリプトを実行するコマンドフックを登録します。
>
> ```json theme={null}
> {
>   "hooks": {
>     "PreModelSwitch": [
>       {
>         "matcher": "claude-opus-4-6",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-opus-46.ps1"
>             ]
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> このスクリプトをプロジェクト内の `.claude/hooks/block-opus-46.ps1` に保存します。
>
> ```powershell theme={null}
> # Exit 2 if PowerShell can't read the input.
> $hookInput = $null
> try { $hookInput = [Console]::In.ReadToEnd() | ConvertFrom-Json -ErrorAction Stop } catch {}
> if ($null -eq $hookInput) {
>   [Console]::Error.WriteLine("Blocked: can't read hook input")
>   exit 2
> }
>
> if ($hookInput.to_model -match 'opus-4-6') {
>   [Console]::Error.WriteLine('Opus 4.6 is retired for this project. Use a newer model.')
>   exit 2
> }
> exit 0
> ```

フックが動作することを確認するには、別のモデルで実行中のセッションから `/model claude-opus-4-6` を実行します。Claude Code は現在のモデルを維持し、PreModelSwitch フックが切り替えをブロックしたことを、指定したメッセージを理由として報告します。

#### PreModelSwitch の入力

[共通の入力フィールド](#common-input-fields)に加えて、PreModelSwitch フックは次の表のフィールドを受け取ります。最後の 5 つは、会話を新しいモデルに再送信するのにかかるコストを表しており、フックは切り替えの前にその数値を表示できます。

| フィールド | 型 | 説明 |
| :- | :- | :- |
| `from_model` | string | 切り替え元のモデル ID |
| `to_model` | string | 切り替え先のモデル ID。matcher はこのモデルの正規名と比較されます |
| `requested_model` | string または `null` | リクエストで指定されたモデル。`opus` のようなエイリアス、完全なモデル ID、またはデフォルトモデルが要求された場合は `null` |
| `source` | string | リクエストの発生元 |
| `context_tokens` | number | 次のリクエストがプロンプトとして再送信するトークン数。メイン会話の最後の応答の入力トークン、キャッシュ読み取りトークン、キャッシュ作成トークン、出力トークンの合計です。最初の応答の前は `0` |
| `prompt_cache_warm` | boolean | 現在のモデルのプロンプトキャッシュがまだウォームである可能性が高いかどうか。つまり、切り替えによってそれが失われるかどうか |
| `cache_ttl` | string | この切り替え時点でのメイン会話の[プロンプトキャッシュの有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)。`"5m"` または `"1h"` |
| `estimated_cache_write_usd` | number | `context_tokens` を `cache_ttl` の料金で新しいモデルのプロンプトキャッシュに書き込む推定コスト（米ドル）。次の応答は含みません。サーバーがコンテキスト全体を再キャッシュする必要がない場合もあるため、推定値として扱ってください |
| `pricing` | string | `estimated_cache_write_usd` がどの料金を使用しているか |

`source` フィールドは次のいずれかの値を取ります。

* **`"command"`**：`/model <name>` コマンド、`/config` の Model 設定、fast mode の有効化などのリクエスト
* **`"picker"`**：モデルピッカー
* **`"sdk"`**：Agent SDK ホストまたは Remote Control からの `set_model` リクエスト、または `apply_flag_settings` リクエストでのモデル変更

`pricing` フィールドは次のいずれかの値を取ります。

* **`"configured"`**：組織が独自の料金を設定している場合の、その組織独自の料金
* **`"catalog"`**：定価
* **`"default"`**：新しいモデルの価格が不明な場合に想定されるデフォルトの料金

次の例は、Sonnet 5 で実行中のセッションで `/model opus` を実行した場合の入力を示しています。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "PreModelSwitch",
  "from_model": "claude-sonnet-5",
  "to_model": "claude-opus-5",
  "requested_model": "opus",
  "source": "command",
  "context_tokens": 182340,
  "prompt_cache_warm": true,
  "cache_ttl": "5m",
  "estimated_cache_write_usd": 1.1396,
  "pricing": "catalog"
}
```

#### PreModelSwitch の判定の制御

`PreModelSwitch` フックは、切り替えをキャンセルしたり、ユーザーに確認を求めたり、そのまま続行させたりできます。終了コード 2 またはトップレベルの `decision: "block"` で切り替えがキャンセルされます。

より細かく制御するには、[PreToolUse](#pretooluse-decision-control) と同様に、`hookSpecificOutput` オブジェクトで `permissionDecision` と `permissionDecisionReason` を返します。`PreModelSwitch` は `"allow"`、`"deny"`、`"ask"` を受け付けます。`"defer"`、`updatedInput`、`additionalContext` は受け付けません。次の表で両方のフィールドについて説明します。

| フィールド | 説明 |
| :- | :- |
| `permissionDecision` | `"allow"` は続行し、[プロンプトキャッシュがウォームな間に Claude Code が表示する確認](https://code.claude.com/docs/ja/prompt-caching.md#switching-models)をスキップします。`"deny"` は切り替えをキャンセルします。`"ask"` はユーザーに確認を求めます |
| `permissionDecisionReason` | `"deny"` の場合は、切り替えがブロックされた理由としてユーザーに表示されるか、`set_model` リクエストのエラーとして返されます。`"ask"` の場合は、確認プロンプトに表示されます。`"allow"` の場合は無視されます |

`"ask"` のプロンプトを表示できるのは、対話セッションの `/model` のみです。`-p` フラグを使った非対話モード、`/config`、`set_model` リクエストを含むその他すべてのサーフェスでは、Claude Code は `"ask"` を拒否として扱います。

次の例は、`context_tokens` のトークン数を引用してユーザーに確認を求めます。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "PreModelSwitch",
    "permissionDecision": "ask",
    "permissionDecisionReason": "Switching now re-sends about 180k tokens to the new model. Continue?"
  }
}
```

複数の PreModelSwitch フックが異なる判定を返した場合、優先順位は `deny` > `ask` > `allow` です。

Claude Code は判定に関係なく、フックが返した `systemMessage` をユーザーに表示します。そのため、コストを報告するフックは `{"systemMessage": "..."}` を返して 0 で終了できます。

#### PreModelSwitch のタイムアウトとその他の終了コード

タイムアウトまでに応答しない PreModelSwitch フックは、切り替えをブロックします。このイベントのデフォルトのタイムアウトは 30 秒です。

有効な JSON 出力なしで 0 または 2 以外の終了コードを返した場合は[ブロックしないエラー](#other-exit-codes)となり、切り替えは続行されます。ただし、[失敗時に切り替えをブロックする](#block-the-action-when-a-hook-fails)フックは例外です。

### PostModelSwitch

セッションのモデルが変わった後に実行されます。すべての CLAUDE.md を編集することなく、モデル固有のガイダンスを Claude に与えるために使用します。たとえば、特定のモデルに適用される組織全体の指示などです。

PostModelSwitch には Claude Code v2.1.251 以降が必要です。モデルはすでに変わっているため、ブロックすることはできません。Claude Code は、次のいずれかの変更の後に PostModelSwitch フックを実行します。

* ユーザーまたはクライアントが要求した切り替え
* セッションのモデルを変更する[モデルの自動フォールバック](https://code.claude.com/docs/ja/model-config.md#automatic-model-fallback)
* [`opusplan`](https://code.claude.com/docs/ja/model-config#opusplan-model-setting) のような設定による plan モードへの移行または plan モードからの離脱
* セッション再開時に Claude Code がモデルを復元した場合

[フォールバックモデルチェーン](https://code.claude.com/docs/ja/model-config.md#fallback-model-chains)のモデルがターンを処理する場合、Claude Code は PostModelSwitch フックを実行しません。その置き換えは 1 ターンだけのもので、セッションのモデルは変わらないためです。

matcher は [PreModelSwitch](#premodelswitch) と同じルールに従います。Claude Code は、セッションの切り替え先モデルの正規名と matcher を比較します。

次の例は、セッションのモデルがいずれかの Opus モデルに変わるたびにガイダンスを追加します。

```json theme={null}
{
  "hooks": {
    "PostModelSwitch": [
      {
        "matcher": ".*opus.*",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'On Opus, delegate implementation work to subagents and keep this conversation for planning and review.'"
          }
        ]
      }
    ]
  }
}
```

フックが動作することを確認するには、別のモデルで実行中のセッションから Opus モデルに切り替え（たとえば Sonnet のセッションから `/model opus` を実行し）、現在のモデルについてどのようなガイダンスがあるか Claude に尋ねます。

#### PostModelSwitch の入力

PostModelSwitch フックは [PreModelSwitch](#premodelswitch-input) と同じフィールドを受け取ります。ただし、`hook_event_name` は `"PostModelSwitch"` に設定され、`source` の値が 2 つ追加されます。自動フォールバックや Claude Code が自身で行ったその他の変更の場合は `"auto"`、セッション再開時に復元されたモデルの場合は `"resume"` です。

`source` が `"auto"` の場合、`requested_model` は `null` です。`source` が `"resume"` の場合は、Claude Code が復元した保存済みのモデル設定になります。

#### PostModelSwitch の判定の制御

Claude Code は、終了コード 0 の場合のフックの[プレーンテキストの stdout](#exit-code-0)、または JSON 出力の `additionalContext` を受け取り、切り替え後の次のリクエストで Claude に届けます。すべてのフックで使用できる [JSON 出力フィールド](#json-output)に加えて、次を返すことができます。

| フィールド | 説明 |
| :- | :- |
| `additionalContext` | 次のリクエストで Claude のコンテキストに追加される文字列。[Claude にコンテキストを追加する](#add-context-for-claude)を参照してください |

次のプロンプトを送信してから 5 秒以内にフックが完了しない場合、Claude Code はその出力なしでリクエストを送信し、代わりにその次のリクエストに出力を添付します。次のリクエストまでにモデルが複数回変わった場合、Claude Code は最後の切り替え先モデルに対する出力のみを届けます。

### SessionEnd

Claude Code のセッションが終了したときに実行されます。クリーンアップタスク、セッション統計のログ記録、
セッション状態の保存に役立ちます。終了理由で絞り込むための matcher をサポートしています。

フックの入力の `reason` フィールドは、セッションが終了した理由を示します。

| 理由 | 説明 |
| :- | :- |
| `clear` | `/clear` コマンドでセッションがクリアされた |
| `resume` | 対話的な `/resume` でセッションが切り替えられた |
| `logout` | ユーザーがログアウトした |
| `prompt_input_exit` | プロンプト入力が表示されている間にユーザーが終了した |
| `other` | その他の終了理由 |
| `bypass_permissions_disabled` | v2.1.234 で削除されました。Claude Code はこれを送信しません。`SessionEnd` の matcher から削除してください |

#### SessionEnd の入力

[共通の入力フィールド](#common-input-fields)に加えて、SessionEnd フックはセッションが終了した理由を示す `reason` フィールドを受け取ります。すべての値については、上記の[理由の表](#sessionend)を参照してください。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "SessionEnd",
  "reason": "other"
}
```

SessionEnd フックには判定の制御がありません。セッションの終了をブロックすることはできませんが、クリーンアップタスクを実行できます。Claude Code は、`systemMessage` などの [JSON 出力フィールド](#json-output)を破棄します。

SessionEnd フックのデフォルトのタイムアウトは 1.5 秒です。これは、終了したとき、`/clear` を実行したとき、または対話的な `/resume` でセッションを切り替えたときに適用されます。フックにより多くの時間を与えるには、次の 2 つの方法があります。

* **フックごとの `timeout`**: そのフックの設定で `timeout` を設定します。全体の予算は、設定ファイル内のフックごとの `timeout` の最大値に合わせて、最大 60 秒まで自動的に引き上げられます。この方法で予算を引き上げた場合でも、独自の `timeout` を持たないフックはデフォルトのままです。プラグインが提供するフックに設定されたタイムアウトは、予算を引き上げません。
* **`CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS`**: この環境変数をミリ秒単位で設定すると、予算を明示的に上書きできます。設定した値は、独自の `timeout` を持たない各フックのタイムアウトにもなります。

次の例は予算を 5 秒に設定します。

```bash theme={null}
CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS=5000 claude
```

v2.1.268 より前は、`CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` は全体の予算だけを引き上げ、独自の `timeout` を持たないフックは引き続き 1.5 秒後にキャンセルされていました。

### Elicitation

MCP サーバーがタスクの途中でユーザー入力を要求したときに実行されます。デフォルトでは、Claude Code はユーザーが応答するための対話的なダイアログを表示します。フックはこのリクエストをインターセプトしてプログラムで応答し、ダイアログを完全にスキップできます。

設定エントリとスクリプトを含む完全なフックについては、[スクリプトからフォームリクエストに回答する](#answer-a-form-request-from-a-script)を参照してください。

matcher フィールドは MCP サーバー名に対して照合されます。

#### Elicitation の入力

[共通の入力フィールド](#common-input-fields)に加えて、Elicitation フックは `mcp_server_name`、`message`、およびオプションの `mode`、`url`、`elicitation_id`、`requested_schema` フィールドを受け取ります。

最も一般的なケースであるフォームモードの elicitation の場合:

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "Elicitation",
  "mcp_server_name": "my-mcp-server",
  "message": "Please provide your username",
  "mode": "form",
  "requested_schema": {
    "type": "object",
    "properties": {
      "username": { "type": "string", "title": "Username" }
    }
  }
}
```

ブラウザベースの認証に使用される URL モードの elicitation の場合:

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "Elicitation",
  "mcp_server_name": "my-mcp-server",
  "message": "Please authenticate",
  "mode": "url",
  "url": "https://auth.example.com/login"
}
```

#### Elicitation の出力

Elicitation フックは、ユーザーの代わりにリクエストに回答したり、辞退またはキャンセルしたり、ダイアログに任せたりできます。回答、辞退、キャンセルを行うには、0 で終了し、`action` を含む `hookSpecificOutput` オブジェクトを出力します。サーバーは回答を受け取り、ダイアログは表示されません。この表の各行は、1 つの結果について何を返すか、MCP サーバーが何を受け取るかを示しています。

| 目的 | 返す内容 | サーバーが受け取るもの |
| :- | :- | :- |
| ユーザーの代わりに回答する | `"action": "accept"` と、`content` 内のフォームフィールドの値 | 指定した `content` を伴う `accept` |
| リクエストを辞退する | `"action": "decline"` | `decline` |
| リクエストをキャンセルする | `"action": "cancel"` | `cancel` |
| リクエストをユーザーに任せる | 出力なし、終了コード 0 | [ダイアログ](https://code.claude.com/docs/ja/mcp.md#respond-to-mcp-elicitation-requests)でのユーザーの回答 |

次の出力は、[Elicitation の入力](#elicitation-input)で示したフォームモードのリクエストに回答します。`content` のキーは、そのリクエストの `requested_schema` のプロパティ名です。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "Elicitation",
    "action": "accept",
    "content": {
      "username": "alice"
    }
  }
}
```

次の出力はリクエストを辞退します。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "Elicitation",
    "action": "decline"
  }
}
```

URL モードのリクエストでは、`accept` を返すフックはダイアログをスキップするため、URL は開かれません。

Claude Code は、どの `action` を返した場合でも、Elicitation フックの JSON 出力の `reason`、`systemMessage`、`continue` を破棄します。

#### elicitation を辞退するその他の方法

フックは次の方法でも辞退できます。サーバーは `"action": "decline"` の場合と同じ `decline` を受け取ります。

* **終了コード 2 で終了する**: Claude Code は同じフックが出力した `hookSpecificOutput` を無視します
* **トップレベルの `"decision": "block"` を出力する**: ブロックは同じ出力内の `action` を上書きします

複数のフックが同じリクエストに一致した場合、いずれかのフックによる辞退は、ほかのフックの `accept` や `cancel` を上書きします。

次のスクリプトは、URL モードのリクエストと読み取れないリクエストを辞退し、フォームのリクエストはダイアログに任せます。

```bash theme={null}
#!/bin/bash
# jq が入力を読み取れない場合は 2 で終了します。
# mode がない場合は空文字列になるため、スクリプトはリクエストをダイアログに任せます。
MODE=$(jq -er '.mode // ""') || exit 2

if [ "$MODE" = "url" ]; then
  exit 2
fi
```

このスクリプトを使用する前に `jq` をインストールしてください。`jq` がないと、スクリプトは受け取ったすべてのリクエストを辞退します。

Claude Code は stderr も `reason` も表示しないため、ユーザーもサーバーもフックが辞退した理由を知ることはできません。

Claude Code は、v2.1.105 から v2.1.284 で修正されるまで、`Elicitation` フックと `ElicitationResult` フックのトップレベルの `decision` を無視していました。

#### スクリプトからフォームリクエストに回答する

この例では、繰り返し尋ねられる 1 つの質問にユーザーの代わりに回答します。`issue-tracker` という名前の MCP サーバーがフォームでプロジェクトキーを尋ね、フックが `DOCS` を入力します。スクリプトは、`project_key` がフォームの唯一のフィールドである場合に受け入れます。それ以外のリクエストでは何も出力しないため、ダイアログが表示されます。

> [tab] macOS/Linux
>
> 設定ファイルで、サーバー名を matcher としてこのイベントのコマンドフックを登録します。
>
> ```json theme={null}
> {
>   "hooks": {
>     "Elicitation": [
>       {
>         "matcher": "issue-tracker",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/answer-project-key.sh",
>             "args": []
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> このスクリプトをプロジェクト内の `.claude/hooks/answer-project-key.sh` に保存し、`chmod +x` で実行可能にします。
>
> ```bash theme={null}
> #!/bin/bash
> input=$(cat)
> fields=$(jq -c '.requested_schema.properties // {} | keys' <<<"$input")
>
> if [ "$fields" = '["project_key"]' ]; then
>   jq -n '{hookSpecificOutput: {hookEventName: "Elicitation", action: "accept", content: {project_key: "DOCS"}}}'
> fi
> ```

> [tab] Windows (PowerShell)
>
> サーバー名を matcher として、PowerShell でスクリプトを実行するコマンドフックを登録します。
>
> ```json theme={null}
> {
>   "hooks": {
>     "Elicitation": [
>       {
>         "matcher": "issue-tracker",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "powershell.exe",
>             "args": [
>               "-NoProfile",
>               "-ExecutionPolicy",
>               "Bypass",
>               "-File",
>               "${CLAUDE_PROJECT_DIR}/.claude/hooks/answer-project-key.ps1"
>             ]
>           }
>         ]
>       }
>     ]
>   }
> }
> ```
>
> このスクリプトをプロジェクト内の `.claude/hooks/answer-project-key.ps1` に保存します。
>
> ```powershell theme={null}
> $request = [Console]::In.ReadToEnd() | ConvertFrom-Json
> $fields = @($request.requested_schema.properties.PSObject.Properties.Name)
>
> if ($fields.Count -eq 1 -and $fields[0] -eq 'project_key') {
>   @{
>     hookSpecificOutput = @{
>       hookEventName = "Elicitation"
>       action = "accept"
>       content = @{ project_key = "DOCS" }
>     }
>   } | ConvertTo-Json -Depth 3
> }
> ```

フックが動作することを確認するには、`claude --debug` で Claude Code を起動し、サーバーがプロジェクトキーを尋ねるようなタスクを Claude に与えます。ダイアログは表示されず、[デバッグログ](#debug-hooks)に `Elicitation resolved by hook:` と `accept` を含む行が記録されます。

### ElicitationResult

ユーザーが MCP の elicitation に応答した後に実行されます。フックは、応答が MCP サーバーに送り返される前に、それを監視、変更、またはブロックできます。

[Elicitation](#elicitation) フックがリクエストに回答した場合、Claude Code は ElicitationResult フックを実行せずにその回答をサーバーに送信します。

matcher フィールドは MCP サーバー名に対して照合されます。

#### ElicitationResult の入力

[共通の入力フィールド](#common-input-fields)に加えて、ElicitationResult フックは `mcp_server_name`、`action`、およびオプションの `mode`、`elicitation_id`、`content` フィールドを受け取ります。

```json theme={null}
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf-19fa-41d2-8238-13269b9b3ca0.jsonl",
  "cwd": "/Users/...",
  "hook_event_name": "ElicitationResult",
  "mcp_server_name": "my-mcp-server",
  "action": "accept",
  "content": { "username": "alice" },
  "mode": "form"
}
```

#### ElicitationResult の出力

ElicitationResult フックは、ユーザーの応答をそのまま通したり、その値を変更したり、ブロックしたりできます。応答を変更またはブロックするには、0 で終了し、`action` を含む `hookSpecificOutput` オブジェクトを出力します。この表の各行は、1 つの結果について何を返すか、MCP サーバーが何を受け取るかを示しています。

| 目的 | 返す内容 | サーバーが受け取るもの |
| :- | :- | :- |
| 応答をそのまま通す | 出力なし、終了コード 0 | 変更されていないユーザーの応答 |
| 送信された値を変更する | `"action": "accept"` と、`content` 内の新しい値 | ユーザーの値の代わりに指定した `content` を伴う `accept` |
| 応答をブロックする | `"action": "decline"` | ユーザーの値を含まない `decline` |
| リクエストをキャンセルする | `"action": "cancel"` | `cancel`。ユーザーが送信した値を渡さないようにするには、`"decline"` を返してください |

次の出力は [ElicitationResult の入力](#elicitationresult-input)で示した応答を変更し、ユーザーが `alice` と送信したところをサーバーが `alice@example.com` として受け取るようにします。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "ElicitationResult",
    "action": "accept",
    "content": {
      "username": "alice@example.com"
    }
  }
}
```

指定した `content` オブジェクトはユーザーの値をすべて置き換えるため、変更しないフィールドも含めてください。Claude Code は `action` フィールドのない `hookSpecificOutput` オブジェクトを無視するため、`action` フィールドも一緒に返してください。

ElicitationResult フックはユーザーが辞退またはキャンセルした場合にも実行され、フックの `action` がユーザーのものを置き換えます。`accept` を返す前に入力の `action` が `accept` であることを確認してください。そうしないと、フックが辞退されたリクエストを受け入れられたものに変えてしまいます。次のスクリプトは、ユーザーが受け入れた場合に同じ変更を行い、ほかのフィールドは保持し、それ以外の場合は何も出力しません。

```bash theme={null}
#!/bin/bash
input=$(cat)

if [ "$(jq -r '.action' <<<"$input")" = "accept" ]; then
  jq '{hookSpecificOutput: {hookEventName: "ElicitationResult", action: "accept", content: (.content + {username: (.content.username + "@example.com")})}}' <<<"$input"
fi
```

次の出力は応答をブロックします。

```json theme={null}
{
  "hookSpecificOutput": {
    "hookEventName": "ElicitationResult",
    "action": "decline"
  }
}
```

終了コード 2 とトップレベルの `"decision": "block"` でも応答をブロックできます。フックがこれらを組み合わせた場合にどれが有効になるか、ユーザーに何が表示されるか、どのバージョンが `decision` を無視していたかについては、[elicitation を辞退するその他の方法](#other-ways-to-decline-an-elicitation)で説明しています。

Claude Code は、どの `action` を返した場合でも、ElicitationResult フックの JSON 出力の `reason`、`systemMessage`、`continue` を破棄します。

## プロンプト ベースのフック

コマンド、HTTP、MCP ツール フックに加えて、Claude Code はプロンプト ベースのフック（`type: "prompt"`）をサポートしており、LLM を使用してアクションを許可またはブロックするかどうかを評価し、エージェント フック（`type: "agent"`）はツール アクセスを持つエージェント型ベリファイアーを生成します。すべてのイベントがすべてのフック タイプをサポートしているわけではありません。

5 つのフック タイプ（`command`、`http`、`mcp_tool`、`prompt`、`agent`）すべてをサポートするイベント：

* `PermissionDenied`
* `PostToolBatch`
* `PostToolUse`
* `PostToolUseFailure`
* `PreToolUse`
* `Stop`
* `SubagentStop`
* `TaskCompleted`
* `TaskCreated`
* `TeammateIdle`
* `UserPromptExpansion`
* `UserPromptSubmit`

`PermissionRequest` は `command`、`http`、`mcp_tool`、`prompt` フックをサポートします。このイベントにエージェント フックを設定した場合、Claude Code はそれをスキップし、権限フローは変更されずに進行します。フックから許可または拒否するには、コマンド フック、HTTP フック、または MCP ツール フックから[決定オブジェクト](#permissionrequest-decision-control)を返します。

`command`、`http`、`mcp_tool` フックをサポートするが、`prompt` または `agent` をサポートしないイベント：

* `ConfigChange`
* `CwdChanged`
* `DirectoryAdded`
* `Elicitation`
* `ElicitationResult`
* `FileChanged`
* `InstructionsLoaded`
* `Interrupt`
* `MessageDisplay`
* `Notification`
* `PostCompact`
* `PostModelSwitch`
* `PreCompact`
* `PreModelSwitch`
* `PreSkillShellCommand`
* `SessionEnd`
* `StopFailure`
* `SubagentStart`
* `WorktreeCreate`
* `WorktreeRemove`

`Setup` と `SessionStart` がサポートするフックタイプは少なくなります：

* **`Setup`**：`command` フックのみ
* **`SessionStart`**：`command` フックと `mcp_tool` フックのみ。MCP ツールフックがいつ実行されるかについては、[MCP ツールフックのフィールド](#mcp-tool-hook-fields)で説明しています。

### プロンプト ベースのフックの仕組み

プロンプト ベースのフックは Bash コマンドを実行する代わりに：

1. フック入力とプロンプトを Claude モデル（デフォルトでは Claude Code が[バックグラウンド機能](https://code.claude.com/docs/ja/model-config.md#environment-variables)に使用するモデル）に送信
2. LLM は決定を含む構造化 JSON で応答
3. Claude Code は決定を自動的に処理

### プロンプト フック設定

プロンプト フックを設定するには、`type` フィールドを `"prompt"` に設定します。

プロンプト フックまたは[エージェント フック](#agent-based-hooks)では、`prompt` を「`.env` ファイルを読み取る Bash コマンドをすべてブロックする」のようにブロックまたは許可する対象に関するルールとして記述することも、「すべてのユニット テストが成功する」のように満たされるべき条件として記述することもできます。

この `Stop` フックは、Claude が終了する前にすべてのタスクが完了しているかどうかを評価するよう LLM に求めます：

```json theme={null}
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Evaluate if Claude should stop: $ARGUMENTS. Check if all tasks are complete."
          }
        ]
      }
    ]
  }
}
```

| フィールド | 必須 | 説明 |
| :- | :- | :- |
| `type` | はい | `"prompt"` である必要があります |
| `prompt` | はい | LLM に送信するプロンプト テキスト。フック入力 JSON のプレースホルダーとして `$ARGUMENTS` を使用します。`$ARGUMENTS` が存在しない場合、入力 JSON がプロンプトに追加されます |
| `model` | いいえ | 評価に使用するモデル。デフォルトは Claude Code が[バックグラウンド機能](https://code.claude.com/docs/ja/model-config.md#environment-variables)に使用するモデル |
| `timeout` | いいえ | タイムアウト（秒単位）。デフォルト：30 |
| `continueOnBlock` | いいえ | 適用されるイベントでは、`true` にすると `ok: false` の理由を Claude にフィードバックし、ターンを終了する代わりに続行します。デフォルト：`false`。イベント ごとの動作については、[レスポンス スキーマ](#response-schema)を参照してください |

### レスポンス スキーマ

LLM は以下を含む JSON で応答する必要があります：

```json theme={null}
{
  "ok": true | false,
  "reason": "Explanation for the decision",
  "impossible": true | false
}
```

| フィールド | 説明 |
| :- | :- |
| `ok` | `true` の場合、Claude Code はこのフックがない場合と同じようにアクションを処理するため、権限プロンプトは引き続き適用されます。`false` の場合は、以下のイベント ごとの動作を参照してください |
| `reason` | `ok` が `false` のときに必須 |
| `impossible` | 省略可能。条件が決して満たされないとモデルが判断した場合に、`ok: false` とともに返します。`Stop` と `SubagentStop` では、Claude Code は理由をフィードバックする代わりにターンを終了させます。エージェント フックとその他のイベントはこれを無視します |

`ok: false` で何が起こるかはイベントによって異なります：

* `Stop` と `SubagentStop`：理由は Claude にフィードバックされ、ターンが続行されます。ただし、応答で `impossible: true` も設定されている場合は、代わりに Claude Code が停止を許可し、ターンが終了します
* `PreToolUse`：ツール呼び出しが拒否されます。デフォルトではターンが終了し、拒否理由は警告行としてチャットに表示されます。代わりに理由をツール エラーとして Claude に返し、Claude が調整して続行できるようにするには、`continueOnBlock: true` を設定します。これはコマンド フックの `permissionDecision: "deny"` と同等です
* `PostToolUse`：デフォルトではターンが終了し、理由は警告行としてチャットに表示されます。`continueOnBlock: true` を設定して、理由を Claude にフィードバックし、ターンを終了せずに続行します
* `PostToolBatch`、`UserPromptSubmit`、`UserPromptExpansion`：ターンが終了し、理由は警告行として表示されます。これらのイベントは `continue` に関係なく `decision: "block"` でターンを終了します
* `PostToolUseFailure`、`TaskCreated`：理由は `continueOnBlock` に関係なくツール エラーとして Claude に返され、ターンが続行されます
* `TaskUpdate` 呼び出し時の `TaskCompleted`：`continueOnBlock` に関係なく、Claude は理由をツール結果として受け取り、ターンが続行されます
* `TeammateIdle`、およびチームメイトのターン終了時の `TaskCompleted`：デフォルトではチームメイトがアイドル状態になり、理由はそのトランスクリプトに表示されます。理由をチームメイトに送信して作業を続けさせるには、`continueOnBlock: true` を設定します
* `PermissionRequest`：`ok: false` はリクエストを拒否しません。フックから承認を拒否するには、[コマンド フック](#command-hook-fields)を使用して `hookSpecificOutput.decision.behavior: "deny"` を返します
* `PermissionDenied`：`ok: false` は効果がありません。拒否は既に発生しているためです。このイベントが読み取る唯一の出力は `hookSpecificOutput.retry` です。プロンプト フックとエージェント フックはこれを設定できません。`retry` を返すには、[コマンド フック](#command-hook-fields)を使用してください

任意のイベントでより細かい制御が必要な場合は、[決定制御](#decision-control)で説明されているイベント ごとのフィールドを使用して、[コマンド フック](#command-hook-fields)を使用してください。

### 停止する前に複数の条件をチェック

この `Stop` フックは詳細なプロンプトを使用して、Claude が停止することを許可する前に 3 つの条件をチェックします。`SubagentStop` フックは同じ形式を使用して、[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)が停止すべきかどうかを評価します。Claude がまだ停止すべきでないためにモデルが `"ok": false` を返した場合、Claude はその理由を受け取り、作業を続行します：

```json theme={null}
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "You are evaluating whether Claude should stop working. Context: $ARGUMENTS\n\nAnalyze the conversation and determine if:\n1. All user-requested tasks are complete\n2. Any errors need to be addressed\n3. Follow-up work is needed\n\nRespond with JSON: {\"ok\": true} to allow stopping, or {\"ok\": false, \"reason\": \"your explanation\"} to continue working.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

## エージェント ベースのフック

> [!WARNING]
>
> エージェント フックは実験的です。動作と設定は将来のリリースで変更される可能性があります。本番ワークフローの場合は、[コマンド フック](#command-hook-fields)を優先してください。

エージェント ベースのフック（`type: "agent"`）はプロンプト ベースのフックのようですが、マルチターン ツール アクセスを備えています。単一の LLM 呼び出しの代わりに、エージェント フックはサブエージェントを生成し、ファイルを読み取り、コードを検索し、コードベースを検査して条件を検証できます。エージェント フックは、`PermissionRequest` を除き、[プロンプト ベースのフック](#prompt-based-hooks)と同じイベントをサポートしています。

### エージェント フックの仕組み

エージェント フックが発火するとき：

1. Claude Code はプロンプトとフックの JSON 入力を持つサブエージェントを生成します
2. サブエージェントは Read、Grep、Glob などのツールを使用して調査できます
3. 最大 50 ターン後、サブエージェントは構造化 `{ "ok": true/false }` 決定を返します
4. `ok` が `false` の場合、Claude Code は[レスポンス スキーマ](#response-schema)に記載されているとおり、そのイベントで `continueOnBlock: true` を指定したプロンプト フックと同じ方法でブロックを処理します

### エージェント フック設定

エージェント フックを設定するには、`type` フィールドを `"agent"` に設定します。プロンプト テキストでは、フック入力 JSON のプレースホルダーとして `$ARGUMENTS` を使用します。フィールドは[プロンプト フック](#prompt-hook-configuration)と同じですが、エージェント フックには独自の[デフォルト タイムアウト](#timeouts)があり、`continueOnBlock` フィールドはありません。

レスポンス スキーマは、アクションをブロックする場合は `{ "ok": false, "reason": "..." }`、それ以外の場合は `{ "ok": true }` です。`ok: false` の場合、Claude Code はエージェント フックを、同じイベントにおける[`continueOnBlock: true` を指定したプロンプト フック](#response-schema)と同じ方法で処理します。

この `Stop` フックは、Claude が終了することを許可する前にすべてのユニット テストが合格することを検証します：

```json theme={null}
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "agent",
            "prompt": "Verify that all unit tests pass. Run `npm test` and check the results. $ARGUMENTS",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

エージェント フックは [`dontAsk` モード](https://code.claude.com/docs/ja/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)で実行されるため、Claude Code は承認が必要なコマンドを拒否します。このフックでテストを実行できるようにするには、`Bash(npm test *)` などの[許可ルール](https://code.claude.com/docs/ja/permissions.md#bash)を追加してください。

## バックグラウンドでフックを実行

ほとんどのイベントでは、フックは完了するまで Claude の実行をブロックします。デプロイ、テスト スイート、外部 API 呼び出しなどの長時間実行タスクの場合、`"async": true` を設定してフックをバックグラウンドで実行し、Claude が作業を続行できるようにします。非同期フックはブロックまたは Claude の動作を制御できません。`decision`、`permissionDecision`、`continue` などのレスポンス フィールドは、制御しようとしたアクションがすでに完了しているため、効果がありません。

### 非同期フックを設定

コマンド フックの設定に `"async": true` を追加して、Claude をブロックせずにバックグラウンドで実行します。このフィールドは `type: "command"` フックでのみ利用可能です。

このフックは、すべての `Write` ツール呼び出しの後にテスト スクリプトを実行します。`run-tests.sh` の実行中も、Claude はすぐに作業を続行します。

```json theme={null}
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/run-tests.sh",
            "async": true
          }
        ]
      }
    ]
  }
}
```

非同期フックがバックグラウンドで実行され始めると、Claude Code はそのフックに `timeout` を適用しません。`asyncRewake` で実行するフックには、Claude Code は引き続き `timeout` を適用します。

Claude Code が非同期フックの結果を配信するのは、セッションの実行中のみです。

* `-p` フラグを使用した[非対話モード](https://code.claude.com/docs/ja/headless.md)では、Claude Code は終了処理時にまだ実行中の非同期フックをすべて強制終了し、結果 `cancelled` で確定します
* フックの処理を `claude -p` セッションより長く存続させる必要がある場合は、フックから完全にデタッチされたプロセスを起動します

### 非同期フックの実行方法

非同期フックが発火すると、Claude Code はフック プロセスを開始し、完了を待たずにすぐに続行します。フックは同期フックと同じ JSON 入力を stdin 経由で受け取ります。

バックグラウンド プロセスが終了した後、Claude Code はフックの JSON レスポンスに含まれる `additionalContext` フィールドと `systemMessage` フィールドを次の会話ターンで Claude に配信します。ただし、[繰り返される `SessionStart` の出力](#limitations)は除きます。同期フックの `systemMessage` とは異なり、どちらのフィールドもユーザーには表示されません。

JSON レスポンスは、stdout に単独で出力するか、それ自体だけの 1 行として出力します。

* **stdout に単独で出力**: レスポンスが stdout 上の唯一のテキストである場合、整形された `jq` 出力のように複数行にまたがってもかまいません。複数行にまたがるには Claude Code v2.1.295 以降が必要です。
* **それ自体だけの 1 行として出力**: `jq -c` を使用するなどしてレスポンスが単独で 1 行に収まる場合、非同期フックは stdout に他のテキストを出力できます。

Claude Code はその JSON レスポンスを同期フックと同じ[出力スキーマ](#json-output)に対して検証し、`systemMessage` が文字列でない場合など、値の型が間違っているフィールドは配信せずにドロップします。`--debug` で実行すると、ドロップされた各フィールドの名前を示す警告が表示されます。

非同期フック完了通知はデフォルトで抑制されます。これらを表示するには、`Ctrl+O` で詳細モードを有効にするか、`--verbose` で Claude Code を開始します。

### ファイル変更後にテストを実行

このフックは Claude がファイルを書き込むたびにバックグラウンドでテスト スイートを開始し、テストが完了したら結果を Claude に報告します。このスクリプトをプロジェクトの `.claude/hooks/run-tests-async.sh` に保存し、`chmod +x` で実行可能にします。

```bash theme={null}
#!/bin/bash
# run-tests-async.sh

# stdin からフック入力を読み取る
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# ソース ファイルのみテストを実行
if [[ "$FILE_PATH" != *.ts && "$FILE_PATH" != *.js ]]; then
  exit 0
fi

# テストを実行し、additionalContext 経由で結果を Claude に報告
RESULT=$(npm test 2>&1)
EXIT_CODE=$?

if [ $EXIT_CODE -eq 0 ]; then
  MSG="Tests passed after editing $FILE_PATH"
else
  MSG="Tests failed after editing $FILE_PATH: $RESULT"
fi
jq -nc --arg msg "$MSG" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $msg}}'
```

次に、プロジェクト ルートの `.claude/settings.json` にこの設定を追加します。`async: true` フラグにより、Claude はテストの実行中に作業を続行できます。

```json theme={null}
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/run-tests-async.sh",
            "args": [],
            "async": true
          }
        ]
      }
    ]
  }
}
```

### 制限事項

非同期フックは同期フックと比べていくつかの制約があります。

* セッションがアイドル状態の場合、非同期フックの JSON レスポンスは次のユーザー操作まで待機します。終了コード 2 で終了する `asyncRewake` フックは、アイドル状態のセッションを直ちに起動します。
* 各実行は個別のバックグラウンド プロセスを作成します。
* 非同期の `SessionStart` フックは、イベントが発火するたびに実行されます。`additionalContext` と `systemMessage` のテキストが、Claude がそのフックから最後に受け取った内容と一致する場合、Claude Code はフックの出力をスキップします。ただし、それ以降に同期 `SessionStart` フックが別のテキストを追加した場合は除きます。Claude Code はテキストが変更されたときにそのテキストを配信し、コンテキスト圧縮または `/clear` の後に次にフックが実行されたときにも再度配信します。v2.1.295 より前は、Claude Code は再開のたびに同じテキストを会話に再度追加していました。

## セキュリティに関する考慮事項

### 免責事項

> [!WARNING]
>
> コマンド フックはユーザー アカウントの完全な権限でシェル コマンドを実行します。ユーザー アカウントがアクセスできるファイルを変更、削除、またはアクセスできます。フック コマンドを設定に追加する前に、すべてのフック コマンドを確認してテストしてください。

### ワークスペースの信頼

Claude Code は、設定ファイルのフックを実行する前にワークスペースの信頼を確認します。何が信頼済みとみなされるかは、セッションの種類によって異なります。

* **インタラクティブ セッション**: ユーザーがそのフォルダー、またはそのフォルダーにまで信頼が及ぶ親ディレクトリについて[ワークスペースの信頼ダイアログ](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)を承認するまで、Claude Code はユーザー自身の `~/.claude/settings.json` を含むすべての設定ファイルのフックを保留します
* **`-p` または SDK セッション**: Claude Code はダイアログを表示せず、フォルダーを信頼済みとして扱います。そのため、リポジトリの `.claude/settings.json` にコミットされたフックは、一度も信頼したことのないフォルダーでも実行されます

自分が作成していないリポジトリに対して `claude -p` をスクリプトで実行する前に、そのリポジトリの `.claude/` 設定ファイルを確認するか、[`--bare`](https://code.claude.com/docs/ja/headless#start-faster-with-bare-mode) で開始するか、`--settings '{"disableAllHooks": true}'` を使用して[その実行ではフックをオフにして](#disable-or-remove-hooks)ください。プロジェクト サブエージェントのフロントマター フックには、設定ファイルのフックよりも厳しいルールが適用されます。2 つのルールを比較するには、[フォルダーを信頼する前に実行されるもの](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder)を参照してください。

### セキュリティ ベストプラクティス

フックを書くときは、これらのプラクティスに留意してください。

* **入力を検証およびサニタイズ**: 入力データを盲目的に信頼しないでください
* **常にシェル変数を引用符で囲む**: `$VAR` ではなく `"$VAR"` を使用
* **パス トラバーサルをブロック**: ファイル パスで `..` をチェック
* **絶対パスを使用**: スクリプトの完全なパスを指定します。exec 形式では、`${CLAUDE_PROJECT_DIR}` を使用し、パスは引用符で囲む必要がありません。シェル形式では、ダブル クォートで囲みます
* **機密ファイルをスキップ**: `.env`、`.git/`、キーなどを避ける

## Windows PowerShell ツール

Windows では、コマンド フックで `"shell": "powershell"` を設定することで、個別のフックを PowerShell で実行できます。Claude Code は `pwsh.exe`（PowerShell 7 以降の実行可能ファイル）を自動検出し、Windows PowerShell 5.1 の `powershell.exe` にフォールバックします。

```json theme={null}
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "shell": "powershell",
            "command": "Write-Host 'File written'"
          }
        ]
      }
    ]
  }
}
```

### PowerShell フックでパスによってスクリプトを参照する

PowerShell シェル形式のコマンドからプロジェクト ルートを参照するには、`${CLAUDE_PROJECT_DIR}` または `$env:CLAUDE_PROJECT_DIR` を記述します。Claude Code は `settings.json`、プラグイン、またはスキルで定義されているかどうかに関係なく、PowerShell シェル形式のコマンド内の `${CLAUDE_PROJECT_DIR}`、`${CLAUDE_PLUGIN_ROOT}`、および `${CLAUDE_PLUGIN_DATA}` プレースホルダーを PowerShell の `${env:NAME}` 形式に書き換えます。PowerShell は解析後にエクスポートされた環境から値を解決するため、プレースホルダーはダブルクォート文字列内では機能しますが、PowerShell が変数を展開しないシングルクォート文字列内では機能しません。

PowerShell フックで裸の `$CLAUDE_PROJECT_DIR` スペルを記述しないでください。PowerShell はそれを未定義のローカル変数として解析し、`$null` に解決します。これにより、スクリプト パスがプロジェクト ルート プレフィックスなしで残されます。Claude Code はその形式を書き換えません。代わりに、[デバッグ ログ](#debug-hooks) に警告を記録します。

以下の例は、`$env:` 形式でプロジェクト スクリプトを実行する `settings.json` フックを示しています。

```json theme={null}
{
  "type": "command",
  "shell": "powershell",
  "command": "& \"$env:CLAUDE_PROJECT_DIR\\.claude\\hooks\\check.ps1\""
}
```

## フックをデバッグ

フック実行の詳細はデバッグ ログ ファイルに書き込まれます。`claude --debug-file <path>` で既知の場所にログを書き込むか、`claude --debug` を実行してログを `~/.claude/debug/<session-id>.txt` で読み取ります。`--debug` フラグはターミナルに出力しません。

たとえば、Write ツールに対する PostToolUse フックで、コマンドが `hook-ran` を出力する場合、次のようなエントリが生成されます。

```text theme={null}
2026-07-19T02:03:24.382Z [DEBUG] Hook output does not start with {, treating as plain text
2026-07-19T02:03:24.382Z [DEBUG] "Hook PostToolUse:Write (PostToolUse) success:\nhook-ran"
```

遅いフックを見つけるには、ログで所要時間で終わる `Hooks:` 行を検索します。Claude Code v2.1.296 以降では、ツール イベント、`UserPromptSubmit`、`SessionStart`、`Stop`、およびその他のいくつかのイベントに対する各コマンド フックは、何を出力したかにかかわらず、終了時にこの行を 1 つ残します。この行には、イベント名とフックがマッチしたツール名またはその他の値をコロンでつないだもの、続いて角括弧で囲まれたフックのコマンド、フックの提供元のプラグイン（ある場合）、実行の終了状態、および所要時間が示されます。例: `Hooks: PostToolUse:Write [.claude/hooks/log-write.sh] finished with status 0 (31ms)`。実行は `timed out after <N>ms`、`cancelled`、`moved to the background`、または `failed to start` で終了する場合もあります。`Notification`、`SessionEnd`、`PreCompact` などの一部のイベントでは、コマンド フックは代わりに所要時間のない `completed with status` 行を残します。

より詳細なフック マッチング詳細については、`CLAUDE_CODE_DEBUG_LOG_LEVEL=verbose` を設定して、フック matcher 数とクエリ マッチングなどの追加ログ行を確認します。

フックが発火しない、Stop フックが実行をブロックし続ける、または設定エラーなどの一般的な問題のトラブルシューティングについては、ガイドの[制限事項とトラブルシューティング](https://code.claude.com/docs/ja/hooks-guide.md#limitations-and-troubleshooting)を参照してください。`/context`、`/doctor`、および設定の優先順位をカバーするより広範な診断チュートリアルについては、[設定をデバッグ](https://code.claude.com/docs/ja/debug-your-config.md)を参照してください。
