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

# 権限モードを選択する

> Claude が行動する前に確認するかどうかを制御します。CLI では Shift+Tab で、VS Code ではモード表示で、Desktop ではモードセレクターで権限モードを切り替えます。

権限モードは、セッション内で Claude が事前に確認を求めずに実行できるアクションを設定します。Manual モードでは、Claude Code はファイルを編集したり、シェルコマンドを実行したり、ネットワークに到達したりするほとんどのアクションの前に停止して確認を求めます。[auto モード](#eliminate-prompts-with-auto-mode)では、ユーザーの代わりに分類器モデルがアクションをレビューします。[分類器がアクションを評価する方法](#how-the-classifier-evaluates-actions)には、分類器がレビューするアクションと、スキップするアクションが記載されています。

Claude Code v2.1.283 以降では、auto モードはインタラクティブターミナルと VS Code セッションの組み込みの開始権限モードです。それより前のバージョンでは、Pro、Max、Ultra、Team プランでのみ組み込みの開始権限モードです。[セッションが開始される権限モード](#which-mode-a-session-starts-in)は、開始権限モードを変更するサーフェスと設定をカバーしています。また、実行中のセッションの権限モードはいつでも変更できます。

## 利用可能なモード

各モードは、利便性と監視のバランスをそれぞれ異なる形で取っています。次の表は、コンピューター上の各モードで Claude が権限プロンプトなしで実行できる操作を示しています。Manual モードは設定値である `default` として記載しています。クラウドセッションについては、[権限モードを切り替える](#switch-permission-modes)を参照してください。

| モード | 確認なしで実行される操作 | 最適な用途 |
| :- | :- | :- |
| `default` | 作業ディレクトリ内のファイル読み取りと、[サブエージェントの起動](https://code.claude.com/docs/ja/tools-reference.md#agent-tool-behavior)などの操作 | 機密性の高い作業、慣れていないコード |
| [`acceptEdits`](#auto-approve-file-edits-with-acceptedits-mode) | 読み取り、ファイル編集、一般的なファイルシステムコマンド（`mkdir`、`touch`、`mv`、`cp` など） | レビュー中のコードの反復的な修正 |
| [`plan`](#analyze-before-you-edit-with-plan-mode) | 読み取り、および [auto モード](#eliminate-prompts-with-auto-mode)の分類器が審査して承認したコマンド | 変更前のコードベースの調査 |
| [`auto`](#eliminate-prompts-with-auto-mode) | すべて（バックグラウンドの安全性チェック付き） | 長時間のタスク、プロンプト疲れの軽減 |
| [`dontAsk`](#allow-only-pre-approved-tools-with-dontask-mode) | 作業ディレクトリ内のファイル読み取りと事前承認済みのツール。プロンプトが表示されるはずの操作はすべて拒否されますが、インストールした [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) がそれらの呼び出しの一部を承認することはできます | 厳重に制限された CI やスクリプト |
| [`bypassPermissions`](#skip-all-checks-with-bypasspermissions-mode) | すべて（いくつかの例外あり） | 隔離されたコンテナや VM のみ |

CLI では値を入力する箇所であればどこでも `manual` を `default` のエイリアスとして受け付けます（例: `claude --permission-mode manual` や `"defaultMode": "manual"`）。

[保護されたパス](#protected-paths)への書き込みには、モードごとに独自のルールがあります。

モードは基本設定を決めるものです。その上に[権限ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)を重ねることで、特定のツールを事前承認またはブロックできます。拒否ルールは `bypassPermissions` を含むすべてのモードでブロックします。Claude が呼び出せるツールが少なくとも 1 つ他に残っている限り、拒否ルールと確認ルールは [`EndConversation`](https://code.claude.com/docs/ja/tools-reference#endconversation-tool-behavior) には適用されません。許可ルールは `bypassPermissions` では効果がありません。

### どのモードでも自動承認されない操作

Claude Code は、`bypassPermissions` を含むどのモードでも、次の操作を自動承認しません。ただし、`bypassPermissions` モードでは[危険な `rm` コマンドに対するプロンプトをオフにする](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)ことができます。各項目には、代わりに各モードで何が起こるかを説明するセクションへのリンクがあります。

* 明示的な[確認ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)に一致するツール
* 組織が [`ask` に設定した](https://code.claude.com/docs/ja/mcp#organization-controls-on-connector-tools)コネクタツール（その設定が Claude Code に適用されるセッションの場合）
* ユーザーの操作を必要とするツール: 組み込みの `AskUserQuestion` ツールと、[`requiresUserInteraction`](https://code.claude.com/docs/ja/mcp#require-approval-for-a-specific-tool) が指定された MCP ツール
* Google Drive、Gmail、Microsoft 365 以外の各対応コネクタへの、コンピューターからの最初の[ファイル転送](https://code.claude.com/docs/ja/mcp.md#approve-files-sent-to-a-connector)
* 認識された `rm` および `rmdir` による[重要パスの削除](#critical-paths)と、[`Dangerous rm operation not ruled out`](#dangerous-rm-operation-not-ruled-out) としてフラグが付けられた Bash コマンド。ただし、[auto モードの分類器が判断するもの](#critical-path-removals-in-each-permission-mode)は除きます。どの許可ルールや `PreToolUse` フックの `"allow"` でも、重要パスの削除は承認されません。サンドボックスの [auto-allow モード](https://code.claude.com/docs/ja/sandbox-setup.md#auto-allow-mode)は、[インラインスクリプト内の一部の削除を承認できます](#critical-paths)
* [セッション間メッセージングの安全策](#skip-all-checks-with-bypasspermissions-mode)
* [MCP イベント](https://code.claude.com/docs/ja/mcp.md#mcp-events)へのサブスクリプション
* [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockreadsoutsideworkingdirectories) 設定が有効な間の作業ディレクトリ外の読み取り: `cat` などの認識されたファイル読み取り用の Bash コマンドは、`bypassPermissions` モードであってもプロンプトを表示します。[サンドボックス外での再試行](https://code.claude.com/docs/ja/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)もプロンプトを表示することがあります。Claude Code v2.1.257 以降が必要です。

  ディレクトリを複数回変更するコマンドやサブシェルを実行するコマンドなど、シェルパーサーが追跡できないコマンドも、同じように権限プロンプトを表示します。これには、作業ディレクトリ内のパスのみを指定するコマンドも含まれます。この権限プロンプトは、コマンドが[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)内で実行され、サンドボックスがブロックを強制している場合には適用されません。

  auto モードでは、[分類器](#how-the-classifier-evaluates-actions)がプロンプトを表示する代わりに、ファイル読み取りコマンドと追跡できないコマンドを審査できます。どのコマンドを審査するかは、接続方法と[サーバー側の審査](#server-side-classifier-review)によって異なります。

  * **Anthropic API への直接接続（サーバー側の審査あり）**: 分類器は、サンドボックス外での再試行を除き、両方の種類のコマンドを審査します。これは、[分類器がコマンドを審査している間の plan モード](#analyze-before-you-edit-with-plan-mode)にも適用される場合があります。
  * **クラウドプロバイダー、[LLM ゲートウェイまたはプロキシ](https://code.claude.com/docs/ja/llm-gateway)、[Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)、またはサーバー側の審査なし**: 他のモードと同様にプロンプトが表示されます。ユーザー設定、管理設定、または `--settings` で [`sandbox.autoAllowBashIfSandboxed`](https://code.claude.com/docs/ja/settings-reference#sandbox-autoallowbashifsandboxed) 設定がオンになっている場合、分類器は代わりに、[ブロックを強制する](https://code.claude.com/docs/ja/settings-reference.md#sandboxed-commands-under-the-block)サンドボックス内で実行される認識されたファイル読み取りコマンドを審査します。作業ディレクトリの外を指すシンボリックリンクを指定するコマンドは、引き続きプロンプトを表示します。
* [`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockwritesoutsideworkingdirectories) が有効な間の作業ディレクトリ外への書き込み: Claude Code は、[Claude Code 自身の一部のファイル](https://code.claude.com/docs/ja/settings-reference.md#what-the-write-block-refuses-and-what-stays-writable)を除き、作業ディレクトリ外での `Write`、`Edit`、`NotebookEdit` の呼び出しを拒否します。このキーはシェルコマンド、MCP ツール、フックが実行するプログラムを制限しないため、シェルコマンドの書き込み先を制限するには[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)を使用してください。Claude Code v2.1.314 以降が必要です。

Claude Code は、`could not fully check your permission rules` としてフラグが付けられた PowerShell コマンドも自動承認しません。コマンドを信頼できる場合はプロンプトで承認してください。Claude Code がコマンドを拒否した場合は、Claude にコマンドを書き換えるよう依頼してください。

## 一般的なセットアップ

権限モードは Claude がアクションの前に確認するかどうかを決定し、[Bash サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)と外側の[隔離境界](https://code.claude.com/docs/ja/sandbox-environments.md)は、アクションが実行されると何に到達できるかを決定します。以下の各行は、目標をフラグまたは設定と、必要な隔離とペアにします。これは開始点です。[利用可能なモード](#available-modes)は、各モードでプロンプトなしで実行されるものをリストしています。

| 実現したいこと | 開始する | 必要な隔離 | 注記 |
| :- | :- | :- | :- |
| 権限プロンプトに自分で応答する | Manual モード：`claude --permission-mode default` | なし | 機密作業、不慣れなコード |
| ローカルで反復、分類器なしでプロンプトを減らす | Manual モード + [auto-allow モード](https://code.claude.com/docs/ja/sandbox-setup.md#sandbox-modes)の Bash サンドボックス：`claude --permission-mode default`、その後 `/sandbox` を実行して auto-allow を選択 | 組み込み Bash サンドボックス、macOS、Linux、WSL2 上 | [auto-allow モード](https://code.claude.com/docs/ja/sandbox-setup.md#auto-allow-mode)で説明しているように、一部のコマンドは依然としてプロンプトを表示します。代わりに設定ファイルからサンドボックスをオンにするには、[`sandbox.enabled`](https://code.claude.com/docs/ja/settings-reference#sandbox-enabled) と [`sandbox.autoAllowBashIfSandboxed`](https://code.claude.com/docs/ja/settings-reference#sandbox-autoallowbashifsandboxed) を `true` に設定します |
| 何かを変更する前に探索 | `claude --permission-mode plan` | なし | [計画を確認して承認する](#review-and-approve-a-plan)を参照してください |
| auto モードでハンズオフで作業 | `claude --permission-mode auto`、v2.1.283 以降の[組み込み開始権限モード](#which-mode-a-session-starts-in) | なし。サンドボックスまたはコンテナは防御の深さを追加 | [サポートされているモデル](#eliminate-prompts-with-auto-mode)が必要で、組織は [auto モードをオフ](#eliminate-prompts-with-auto-mode)にできます |
| CI で無人実行し、承認が必要なツール呼び出しを拒否する | `claude -p "run the test suite" --permission-mode dontAsk --allowedTools "Bash(npm test)" "Read"` | CI ランナーが提供するもの以外はなし | [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)は設定ファイルから `dontAsk` を無視します |
| コンテナ内で完全に無人で実行 | `claude -p "<prompt>" --dangerously-skip-permissions` | 必須：コンテナ、VM、または[サンドボックスランタイム](https://code.claude.com/docs/ja/sandbox-environments.md#sandbox-runtime)。Linux と macOS では、[非 root ユーザー](#skip-all-checks-with-bypasspermissions-mode)として実行 | クラウドセッションは設定ファイルからこのモードを無視します。この `-p` 実行では、[依然としてプロンプトが表示される少数の呼び出し](#skip-all-checks-with-bypasspermissions-mode)は代わりに拒否されます |

Bash サンドボックスを権限モードと組み合わせるには、[サンドボックス化されたコマンドがプロンプトを表示する場合](https://code.claude.com/docs/ja/sandbox-setup.md#sandbox-modes)および[隔離が権限モードにどのように関連するか](https://code.claude.com/docs/ja/sandbox-environments.md#how-isolation-relates-to-permission-modes)を参照してください。

## セッションが開始されるモード

ターミナルで新しいセッションを開始すると、Claude Code は最初に適用されるものから権限モードを取得します。

1. `--permission-mode` フラグ、または `--dangerously-skip-permissions`

2. [設定ファイル](https://code.claude.com/docs/ja/settings.md#where-settings-live)の `permissions.defaultMode`

   `.claude/settings.json` または `.claude/settings.local.json` で `"auto"` または `"bypassPermissions"` を設定した場合、その値は[有効になりません](https://code.claude.com/docs/ja/settings-reference.md#permissions-defaultmode)。これらのファイルのいずれかで `"bypassPermissions"` を設定し、他の設定ファイルが `defaultMode` を設定していない場合、セッションは Manual モードで開始します。

3. 組み込みデフォルト

VS Code 拡張機能が開始する会話は、[権限モードを切り替える](#switch-permission-modes)の拡張機能独自のリストに従います。Claude Code が再開されたセッションを開始する権限モードについては、[再開時の権限モード](https://code.claude.com/docs/ja/sessions.md#permission-mode-on-resume)を参照してください。

組み込み `auto` デフォルトには、macOS、Linux、WSL では Claude Code v2.1.228 以降が必要で、ネイティブ Windows では v2.1.233 以降が必要です。以前のバージョンでは、組み込みデフォルトは Manual です。

組み込みデフォルトは、Claude Code の実行方法によって異なります。セッションに一致する最初の行が適用されます。表は、ターミナルまたは VS Code 拡張機能を通じて開始するセッションをカバーしています。デスクトップアプリと claude.ai については、[権限モードを切り替える](#switch-permission-modes)の Desktop と Web タブを参照してください。

| Claude Code の実行方法 | 組み込み開始権限モード |
| :- | :- |
| 設定ファイルが `disableAutoMode` を `"disable"` に設定 | `default` |
| `claude -p` または [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/permissions.md#permission-modes) | `default` |
| 組織に [HIPAA 設定](#hipaa-configuration)が適用されており、セッションが[その対象](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)である | v2.1.285 から v2.1.325 では `default`。その他のバージョンは次の行に従います |
| ターミナルまたは [VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)を通じて | Claude Code v2.1.283 以降では `auto`。以前のバージョンでは、Pro、Max、Ultra、または Team プランで [フィーチャーフラグを取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)するセッションでは `auto`、それ以外は `default` |

フラグ、設定ファイル、または組み込みデフォルトが `auto` を選択しても、auto モードがセッションで利用できない場合、Claude Code はセッションを Manual で開始します。Auto モードは、セッションが [利用可能性要件](#eliminate-prompts-with-auto-mode)を満たさない場合（設定ファイルがそれをオフにするか、サポートしていないモデルなど）、または Anthropic がサーバー側で一時的にそれをオフにした場合に利用できません。

組み込みデフォルトが初めてセッションを auto モードで開始するとき、Claude Code はこのページにリンクする通知を表示します。

* ターミナルでは、セッションの上部に 1 回
* VS Code 拡張機能では、新しい会話画面に、通知を閉じるまで表示されます

`~/.claude/settings.json` が `auto` 以外の `defaultMode` を設定し、他の設定ファイルが設定しない場合、セッションはそのモードで開始し続けます。

Pro、Max、Ultra、Team プランおよび [フィーチャーフラグを取得しない](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)セッションでは、Claude Code は設定を auto モードに変更するかどうかを 1 回尋ねます。この質問はターミナルまたは VS Code 拡張機能に表示され、却下した場合、設定はそのままです。

### `claude -p` と Agent SDK の実行で拒否されるツール呼び出し

Claude Code v2.1.302 以降では、[権限モードが設定されていない](#which-mode-a-session-starts-in) `claude -p` および [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/permissions.md#permission-modes) の実行は Manual モードで開始します。このモードは SDK オプションと設定では `default` として表示されます。承認が必要な呼び出しは、許可ルール、フック、`canUseTool` コールバック、または `--permission-prompt-tool` で承認しない限り拒否されます。

これらの呼び出しが承認されるようにするには、許可ルールを追加するか、auto モードで開始します。

* **[許可ルールを追加する](https://code.claude.com/docs/ja/permissions.md#manage-permissions)**: Claude は列挙した呼び出しを実行します。`claude -p` に [`--allowedTools "Bash(npm test)"`](https://code.claude.com/docs/ja/headless#auto-approve-tools) を渡すか、SDK の [allowed-tools オプション](https://code.claude.com/docs/ja/agent-sdk/permissions.md#allow-and-deny-rules)を設定します。
* **[auto モード](#eliminate-prompts-with-auto-mode)で開始する**: 分類器モデルが呼び出しをレビューするため、事前に何も列挙する必要はありません。`claude -p` に `--permission-mode auto` を渡すか、SDK の [権限モードオプション](https://code.claude.com/docs/ja/agent-sdk/permissions.md#set-permission-mode)を設定します。

以下の例は、CLI と各 SDK での auto モードの指定方法を示しています。

> [tab] CLI
>
> ```bash theme={null}
> claude -p "Run the test suite and fix any failures" --permission-mode auto
> ```

> [tab] TypeScript
>
> ```typescript theme={null}
> const options = {
>   permissionMode: "auto"
> };
> ```

> [tab] Python
>
> ```python theme={null}
> from claude_agent_sdk import ClaudeAgentOptions
>
> options = ClaudeAgentOptions(permission_mode="auto")
> ```

v2.1.302 より前は、[フィーチャーフラグを取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)しない場合、例えば[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)上や `DISABLE_TELEMETRY` を使用している場合に、これらの実行が auto モードで開始することがありました。

### 異なる権限モードで開始する

1 つのセッション、マシン上のすべてのセッション、プロジェクト内、または組織内のすべてのセッションの開始権限モードを設定できます。複数の設定ファイルが `permissions.defaultMode` を設定する場合、[設定の優先順位](https://code.claude.com/docs/ja/settings.md#settings-precedence)が決定するため、プロジェクトまたは管理値は `~/.claude/settings.json` より優先されます。実行中のセッションの権限モードを変更するには、[権限モードを切り替える](#switch-permission-modes)を参照してください。

| 開始権限モードを設定する対象 | これを実行 |
| :- | :- |
| 開始しようとしている 1 つのセッション | 権限モードをフラグとして渡します。例えば `claude --permission-mode default` |
| このマシンで開始するすべてのターミナルセッション | `~/.claude/settings.json` で `permissions.defaultMode` を設定します。VS Code 拡張機能が読み取る内容については、[権限モードを切り替える](#switch-permission-modes)を参照してください |
| 1 つのプロジェクトで開始するすべてのターミナルセッション | プロジェクトの `.claude/settings.json` で `permissions.defaultMode` を設定します。ターミナルで開始するセッションは `auto` と `bypassPermissions` を除くすべての値を尊重します。VS Code 拡張機能が開始するセッションはプロジェクト設定を開始権限モードに読み込みません |
| 組織内のすべてのターミナルセッション | [管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `permissions.defaultMode` を設定します。ユーザーは引き続き auto モードに切り替えることができます。VS Code 拡張機能が読み取る内容については、[権限モードを切り替える](#switch-permission-modes)を参照してください。auto モードを削除して誰も選択できないようにするには、代わりに `permissions.disableAutoMode` を `"disable"` に設定します |

この例は、マシン上のすべてのターミナルセッションを Manual モード（その設定値は `default`）で開始するようにします。`~/.claude/settings.json` に保存します。

```json theme={null}
{
  "permissions": {
    "defaultMode": "default"
  }
}
```

次に開始するセッションは、ステータスバーに `⏸ manual mode on` を表示します。

### HIPAA 設定での権限モード

組織に [HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md)が適用されている場合、Claude Code v2.1.326 以降のターミナルおよび VS Code のセッションは[デフォルトで](#which-mode-a-session-starts-in) auto モードで開始します。v2.1.285 から v2.1.325 では、[対象となるセッション](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)はデフォルトで Manual モードで開始します。

引き続き Manual モードで開始するには、[異なる権限モードで開始する](#start-in-a-different-mode)を参照してください。組織で auto モードまたは `bypassPermissions` をオフにするには、次のようにします。

* **auto モードを削除する**: 管理設定で [`permissions.disableAutoMode`](https://code.claude.com/docs/ja/settings-reference#disableautomode) を `"disable"` に設定します
* **`bypassPermissions` をブロックする**: 管理設定で [`permissions.disableBypassPermissionsMode`](https://code.claude.com/docs/ja/settings-reference#permissions-disablebypasspermissionsmode) を `"disable"` に設定します

## 権限モードを切り替える

各インターフェースには、セッション中に権限モードを切り替えるための独自のコントロールと、新しいセッションが開始する権限モードを選択するための独自の方法があります。インターフェースを選択して、そのコントロールを確認してください。

> [tab] CLI
>
> **セッション中**：`Shift+Tab` を押して権限モードをサイクルします。`auto` からの場合、最初のプレスで `default` に切り替わり、その後サイクルは `default` → `acceptEdits` の順に進み、利用可能な場合は次に `plan` に進みます。ステータスバーはアクティブなモードを、`default` の場合はグレーの `⏸ manual mode on`、または `⏵⏵ accept edits on`、`⏸ plan mode on`、`⏵⏵ auto mode on`、`⏵⏵ don't ask on`、または `⏵⏵ bypass permissions on` として表示します。
>
> auto モードで開始したセッションのこのクリップで、ステータスバーに注目してください。
>
> <video autoPlay muted loop playsInline src="https://mintcdn.com/claude-code/tA-x-5L2YsYSVdee/images/permission-modes-cycle-light.mp4?fit=max&auto=format&n=tA-x-5L2YsYSVdee&q=85&s=3927dd62d59b01efd81b3578f2a6f971" aria-label="Claude Code のプロンプトの下にあるステータスバーが、Shift+Tab を押すたびに auto mode on、manual mode on、accept edits on、plan mode on、そして再び auto mode on へと変わります。" />
>
> すべてのモードがデフォルトサイクルに含まれるわけではありません。
>
> * `auto`：[auto モードが利用可能](#eliminate-prompts-with-auto-mode)な場合に表示されます。auto へのサイクルは確認プロンプトなしで権限モードを切り替えます
> * `bypassPermissions`：`--permission-mode bypassPermissions`、`--dangerously-skip-permissions`、`--allow-dangerously-skip-permissions`、または [ユーザー、`--settings`、または管理設定](https://code.claude.com/docs/ja/settings-reference#permissions-defaultmode)の `permissions.defaultMode: "bypassPermissions"` で開始した後に表示されます。`--allow-` バリアントは権限モードをサイクルに追加しますが、アクティブ化しません
> * `dontAsk`：サイクルに表示されることはありません。`--permission-mode dontAsk` で設定します
> * `plan`：[`/plan` がサイドバーを開く](#plan-in-a-sidebar)セッションではスキップされます
>
> 有効な場合、`bypassPermissions` と `auto` はこの順でサイクルの最後に来ます。両方を有効にしている場合、`auto` に到達する途中で `bypassPermissions` を通過します。
>
> **Bash 権限プロンプトから**：Manual と `acceptEdits` 権限モードで、[auto モード](#eliminate-prompts-with-auto-mode)が利用可能な場合、Claude Code は Bash コマンドの権限プロンプトに **Yes, and switch to auto mode** を追加します。それを選択してコマンドを承認し、セッションを auto モードに切り替えます。[PowerShell ツール](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool)プロンプトはオプションを提供しません。Claude Code v2.1.247 以降が必要です。
>
> Claude Code は、[`ask` ルール](https://code.claude.com/docs/ja/permissions#manage-permissions)の 1 つによって強制されたプロンプト、または [フック](https://code.claude.com/docs/ja/hooks.md#pretooluse-decision-control)によるプロンプトにはオプションを追加しません。auto モードは依然としてそれらのプロンプトを表示するため、切り替えてもそれらは削除されません。
>
> **起動時**：権限モードをフラグとして渡します。
>
> ```bash theme={null}
> claude --permission-mode plan
> ```
>
> **デフォルトとして**：[異なる権限モードで開始する](#start-in-a-different-mode)で説明されているように、必要なスコープで `permissions.defaultMode` を設定します。
>
> 同じ `--permission-mode` フラグは [非対話的実行](https://code.claude.com/docs/ja/headless.md)用に `-p` で機能します。

> [tab] VS Code
>
> **セッション中**：プロンプトボックスの下部にあるモード指示器をクリックします。このページのモードに対して以下のラベルを使用します。
>
> | UI ラベル | モード |
> | :- | :- |
> | Manual | `default` |
> | Accept edits | `acceptEdits` |
> | Plan | `plan` |
> | Auto | `auto` |
> | Bypass permissions | `bypassPermissions` |
>
> **デフォルトとして**：会話が開始する権限モードを固定するには、VS Code の[ユーザー設定またはリモート設定](https://code.claude.com/docs/ja/vs-code-settings.md#permission-and-context-settings)で `claudeCode.initialPermissionMode` を `default`、`manual`、`acceptEdits`、`plan`、または `bypassPermissions` に設定します。設定は `auto` を受け入れません。Auto で開始するには、設定を解除したままにして、以下の項目 2 で説明されているようにモード指示器から **Auto** を 1 回選択します。拡張機能は以下の最初に適用されるものでそれぞれの新しい会話を開始します。
>
> 1. `claudeCode.initialPermissionMode`
> 2. モード指示器から最後に選択したモード（Manual、Accept edits、または Auto の場合）。Plan または Bypass permissions を選択すると、その会話のみに適用されます
> 3. [管理設定](https://code.claude.com/docs/ja/managed-settings.md)または `~/.claude/settings.json` からの `permissions.defaultMode`
> 4. プラン、プロバイダー、組織設定の[組み込みデフォルト](#which-mode-a-session-starts-in)
>
> 拡張機能は開始権限モードのためにプロジェクトの `.claude/settings.json` または `.claude/settings.local.json` を読み込むことはありません。`claudeCode.claudeProcessWrapper` が設定されている場合、項目 3 と 4 は適用されません。それらの会話は、項目 1 または項目 2 が権限モードを設定しない限り Manual で開始します。
>
> v2.1.283 より前では、項目 3 は Pro、Max、Ultra、Team プランでのみ [フィーチャーフラグ取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)を行うセッションに適用されました。
>
> Auto は [auto モードが利用可能](#eliminate-prompts-with-auto-mode)な場合、モード指示器に表示されます。
>
> Bypass permissions には拡張機能設定の **Allow dangerously skip permissions** トグルが必要です。それなしでは、権限モードは指示器に表示されず、項目 1 または項目 3 からの `bypassPermissions` 値は会話を Manual で開始します。同様に、auto モードが利用できない場合、項目からの Auto は会話を Manual で開始します。
>
> 拡張機能固有の詳細については、[VS Code ガイド](https://code.claude.com/docs/ja/vs-code-guide.md#switch-permission-modes)を参照してください。

> [tab] JetBrains
>
> JetBrains プラグインは IDE ターミナルで Claude Code を実行するため、権限モードの切り替えは CLI と同じように機能します。`Shift+Tab` を押してサイクルするか、起動時に `--permission-mode` を渡します。

> [tab] Desktop
>
> **セッション中**：Code タブで、プロンプトボックスの下の行にあるモードセレクターを使用します。プロンプトボックスの **+** メニューに **Permission mode** が表示される場合は、そこでモードを切り替えてください。一部の権限モードには要件があります。
>
> * **Auto**：グレー表示になっている、または表示されない場合は、モデル、Desktop のバージョン、組織の設定を [auto モードの利用可否](https://code.claude.com/docs/ja/desktop.md#auto-mode-availability)と照らし合わせて確認してください。
> * **Bypass permissions**：Pro、Max、Ultra プランの Desktop 設定で **Allow bypass permissions mode** トグルが必要です。Team と Enterprise プランでは、組織ポリシーがそれを制御します
>
> Cowork には独自の権限モードがあります。[Cowork ドキュメント](https://claude.com/docs/cowork/overview)を参照してください。
>
> Desktop 固有の詳細については、Desktop ガイドの [権限モードを選択する](https://code.claude.com/docs/ja/desktop.md#choose-a-permission-mode)を参照してください。
>
> **デフォルトとして**：[設定](https://code.claude.com/docs/ja/settings.md#where-settings-live)で [`permissions.defaultMode`](https://code.claude.com/docs/ja/settings-reference#permissions-defaultmode) を設定します。デスクトップアプリは CLI と同じ設定ファイルを読み取り、新しいローカルセッションに権限モードを適用します。
>
> ローカルセッションでモードセレクターから選択したモードはフォルダごとに記憶され、プロジェクトの `.claude/` 設定にある `defaultMode` より優先されます。ただし、新しいローカルセッションが `~/.claude/settings.json` または管理設定の `defaultMode` で開始する場合もあるため、最初のメッセージを送信する前に権限モードを確認してください。Plan を選択した場合は、このセッションのみに適用されます。
>
> `defaultMode` が設定ファイルのどこに行くかについては、[異なる権限モードで開始する](#start-in-a-different-mode)の例を参照してください。

> [tab] Web とモバイル
>
> [claude.ai/code](https://claude.ai/code) では、プロンプトボックスの **+** ボタンをクリックし、**Permission mode** オプションを選択します。そのオプションが表示されない場合は、プロンプトボックスのモードドロップダウンを使用してください。
>
> モバイルアプリでは、プロンプトボックスの **+** ボタンをタップし、次に **Permission** 行をタップします。その行が表示されない場合は、先に **More** 行をタップしてください。
>
> クラウドセッションと Remote Control セッションでは、提供される権限モードが異なります。
>
> * **[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)**：Accept edits、Plan、Auto。Accept edits モードでは、ほとんどのクラウドセッションで、Claude は確認を求めることなくほとんどのシェルコマンドを実行し、ほとんどのファイル編集を行えます。クラウドセッションは設定からの `defaultMode: "acceptEdits"` を尊重します。Auto モードは組織がオフにしていない限り表示され、claude.ai/code では、選択されたモデルが [それをサポート](#eliminate-prompts-with-auto-mode)していない場合はグレー表示になります。Bypass permissions は利用できません。
> * **ローカルマシンの [Remote Control](https://code.claude.com/docs/ja/remote-control.md) セッション**：自分で開始したセッションの場合は Manual、Accept edits、Plan、Auto を使用でき、アプリから Bypass permissions を選択することはできません。Auto を使用するには、セッションが auto モードの[利用要件](#eliminate-prompts-with-auto-mode)を満たしている必要があります。コンピューター上で実行されるプロジェクトスレッドについては、[スレッドを自分のコンピューター上で実行する](https://code.claude.com/docs/ja/claude-projects.md#run-a-thread-on-your-own-computer)を参照してください。
>   * Bypass permissions を除き、ドロップダウンはローカルセッションの現在の権限モードを表示します。これにはターミナルから設定された権限モードも含まれます。アプリまたはターミナルで権限モードが変更されると、表示が更新されます。
>   * [デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)または [VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)でホストされるセッションは、ターミナルでホストされるセッションと同様に、権限モードの変更を発生時に claude.ai に報告します。
>
> Remote Control の場合、セッションを実行するローカルマシンは claude.ai アカウントでサインインする必要があります。API キーはサポートされていません。ローカルセッションを起動するときに開始権限モードを設定することもできます。
>
> ```bash theme={null}
> claude remote-control --permission-mode acceptEdits
> ```

## acceptEdits モードでファイル編集を自動承認する

`acceptEdits` モードでは Claude はプロンプトなしに作業ディレクトリ内のファイルを作成および編集できます。このモードがアクティブな間、ステータスバーは `⏵⏵ accept edits on` を表示します。このセクションでは、ローカルのコンピューター上のセッションについて説明します。クラウドセッションについては、[権限モードを切り替える](#switch-permission-modes) を参照してください。

ファイル編集に加えて、`acceptEdits` モードは一般的なファイルシステム Bash コマンドを自動承認します。`mkdir`、`touch`、`rm`、`rmdir`、`mv`、`cp`、`sed`。`touch` を除き、これらのコマンドは `LANG=C` または `NO_COLOR=1` のような安全な環境変数、または `timeout`、`nice`、`nohup` のようなプロセスラッパーでプレフィックスされた場合にも自動承認されます。ファイル編集と同様に、自動承認は作業ディレクトリまたは `additionalDirectories` 内のパスにのみ適用されます。

次の場合は引き続きプロンプトが表示されます。

* そのスコープ外のパス
* [保護されたパス](#protected-paths) への書き込み
* 認識された `rm` と `rmdir` による [重要なパスの削除](#critical-paths)
* 単純なファイルパス以外のものを伴う `touch`（たとえばオプション、glob、`timeout 5` や `LANG=C` のようなプレフィックス）
* [組み込みの読み取り専用セット](https://code.claude.com/docs/ja/permissions.md#read-only-commands) を除くその他すべての Bash コマンド

各パスは [シンボリックリンクチェック](https://code.claude.com/docs/ja/permissions.md#symlinks) も通過するため、そのスコープ外に解決される書き込みも自動承認されません。

[PowerShell ツール](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool) が有効な場合、`acceptEdits` モードはスコープ内のパスに対して `Set-Content`、`Add-Content`、`Clear-Content`、`Remove-Item` も自動承認し、それらの一般的なエイリアスも承認します。同じスコープと保護されたパスのルールが適用され、`Remove-Item` は [独自のチェック](#remove-item-in-powershell) を取得します。`Set-Content .\notes.txt "It's done"` のアポストロフィのような引用符を含む位置引数は、引用符付きと引用符なしで解釈が異なる引数を Claude Code が静的に検証できないため、スコープ内のパスでもプロンプトが表示されます。`-Value` のような名前付きパラメーターを通じてコンテンツを渡してプロンプトを回避します。

事実後にエディターまたは `git diff` 経由で変更をレビューしたい場合、各編集をインラインで承認するのではなく `acceptEdits` を使用します。

Manual モードから `Shift+Tab` を 1 回押して入るか、直接開始します。

```bash theme={null}
claude --permission-mode acceptEdits
```

## plan モードで編集前に分析する

plan モードは、作業を始める前に調査と変更の提案を行うよう Claude に指示します。Claude はファイルを読み取り、シェルコマンドを実行して調査し、計画を作成します。Claude のファイルツールによる編集は通常、その編集または計画を承認するまでブロックされますが、計画中に実行されるシェルコマンドによってファイルが変更される可能性があります。

計画中のシェルコマンドがどう扱われるかはセッションによって異なり、以下のケースのうち最初に該当するものが適用されます。

* **bypass permissions が利用可能なインタラクティブなターミナルセッション**: 計画中のコマンドは、分類器もプロンプトもなしで実行できます。そこでも引き続きプロンプトが表示される操作については、[bypassPermissions モードですべてのチェックをスキップする](#skip-all-checks-with-bypasspermissions-mode)を参照してください。
* **[auto モード](https://code.claude.com/docs/ja/auto-mode-config.md)が利用可能で、`useAutoModeDuringPlan` 設定がオン**（デフォルトでオン）: 分類器が、[クリティカルパスの削除](#critical-paths)の一部を除くシェルコマンドを、プロンプトを表示する代わりにレビューします。2027 年 2 月 16 日以降は、[このレビューの代わりに権限プロンプトが表示される場合があります](#permission-prompts-in-plan-mode)。
* **auto モードが利用できない、または `useAutoModeDuringPlan` がオフ**: [組み込みの読み取り専用セット](https://code.claude.com/docs/ja/permissions.md#read-only-commands)に含まれないコマンドは、サンドボックスの [auto-allow モード](https://code.claude.com/docs/ja/sandbox-setup.md#sandbox-modes)が有効な場合も含めて、承認を求めるプロンプトが表示されます。

plan モードでセッションを開始するには、`--permission-mode plan` フラグを渡します。

```bash theme={null}
claude --permission-mode plan
```

セッションで [`/plan` がサイドバーを開く](#plan-in-a-sidebar)場合を除き、`Shift+Tab` を押すか、単一のプロンプトの先頭に `/plan` を付けることでも plan モードに入れます。承認プロンプトが表示されていない状態で plan モードを終了するには、もう一度 `Shift+Tab` を押します。承認プロンプトでは `Shift+Tab` を押すと計画が承認されるため、先に `Esc` を押してください。

### 2027 年 2 月 16 日以降の plan モードでの権限プロンプト

2027 年 2 月 16 日以降、Claude Code v2.1.348 以降では、次のセッションで計画する際に、[auto モード](#eliminate-prompts-with-auto-mode)の分類器によるレビューの代わりに権限プロンプトが表示される場合があります。

* Amazon Bedrock などの[クラウドプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)、または [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)を使用するセッション
* リポジトリの設定ファイル以外で設定した環境変数によって[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)をオフにしているセッション
* VS Code のテレメトリ設定がオフになっている VS Code 拡張機能のセッション

その場合、分類器がレビューしていたはずのシェルコマンドについて承認を求められます。[組み込みの読み取り専用セット](https://code.claude.com/docs/ja/permissions.md#read-only-commands)に含まれるコマンドと、[許可ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)で承認されたコマンドは、権限プロンプトなしで実行できます。[`dontAsk` モード](#allow-only-pre-approved-tools-with-dontask-mode)から plan モードに入った場合、Claude Code は承認が必要なコマンドを拒否します。

`dontAsk` モードから plan モードに入った場合を除き、2 月 16 日の変更は次のケースには適用されません。

* auto モードから直接 plan モードに入った場合
* `-p` または Agent SDK の実行で、権限プロンプトに応答できるものが何もない場合
* セッションが、誰も参加していない[デスクトップのスケジュールタスク](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md)である場合
* セッションが[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)である場合

### 計画をレビューして承認する

計画の準備ができると、Claude はそれを提示し、どのように進めるかを尋ねます。そのプロンプトから次の選択肢を選べます。

* **Yes, and use auto mode**: 承認して [auto モード](#eliminate-prompts-with-auto-mode)で開始します。auto モードが[セッションで利用できない](#eliminate-prompts-with-auto-mode)場合、この選択肢は **Yes, auto-accept edits** と表示されます。bypass permissions を有効にしてセッションを開始した場合は、代わりに **Yes, and switch to BYPASS PERMISSIONS (no further prompts) for this session** と表示されます。
* **Yes, manually approve edits**: 承認し、各編集を個別にレビューします。
* **No, keep planning**: plan モードにとどまり、変更してほしい内容を Claude に伝えます。

計画を承認すると plan モードが終了し、セッションは各承認の選択肢に記載された権限モードに切り替わり、Claude が編集を開始します。

`Ctrl+G` を押すと、提案された計画をデフォルトのテキストエディタで開き、Claude が処理を進める前に直接編集できます。[`showClearContextOnPlanAccept`](https://code.claude.com/docs/ja/settings-reference#showclearcontextonplanaccept) が有効な場合、計画を承認して計画のコンテキストをクリアする選択肢がリストの先頭に追加されます。

計画を承認すると、すでにセッションに名前を付けていない限り、計画に基づいて[生成されたタイトル](https://code.claude.com/docs/ja/sessions.md#name-your-sessions)もセッションに付けられます。

### サイドバーで計画する

Claude Code v2.1.346 以降では、`/plan` で Claude の計画をサイドバーに開くことができます。サイドバーが表示されるのは、幅が 110 列以上のターミナルでセッションが[フルスクリーンモード](https://code.claude.com/docs/ja/fullscreen.md)で開始された場合のみです。計画の準備ができたら、空のプロンプト入力欄で次のキーを使用します。

* **計画を実行する**: `Enter` を押します
* **先に行にコメントする**: `→` を押し、`↑` と `↓` で行を選択し、コメントを入力して `Enter` を押します

`/plan` がサイドバーを開くセッションでは、`/plan` を実行したり、ターミナルで計画や plan モードを求めたりしても、現在の権限モードのままになります。Claude は計画中も、編集を含め、現在のモードで許可されている任意の操作を実行できます。

代わりに plan モードを使用するには、次のいずれかの方法があります。

* **1 つのセッションの場合**: `--permission-mode plan` フラグを付けて Claude Code を起動します
* **すべてのセッションの場合**: サイドバーをオフにして、`/plan` と `Shift+Tab` で再び plan モードに入るようにします。サイドバーがあるセッションで `/plugin` を実行し、**Built-in** タブで `cc-plugin-plan` [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md#mods-built-into-claude-code) を検索して無効にします。

### plan モードをデフォルトに設定する

プロジェクトのターミナルセッションで plan モードをデフォルトにするには、[別の権限モードで開始する](#start-in-a-different-mode)の例に示すように、`.claude/settings.json` で `defaultMode` を `plan` に設定します。[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)が開始する会話は、開始時の権限モードについてプロジェクト設定を読み取りません。その場合は、代わりに VS Code の[ユーザー設定またはリモート設定](https://code.claude.com/docs/ja/vs-code-settings.md#permission-and-context-settings)で `claudeCode.initialPermissionMode` を `plan` に設定してください。

## auto モードで権限プロンプトを排除する

auto モードを使用すると、Claude は日常的な権限プロンプトなしで実行できます。分類器モデルが実行前にアクションをレビューし、[リスクがあると判断した](#what-the-classifier-blocks-by-default)ものをブロックします。分類器は、リクエストの範囲を超えるアクション、認識されていないインフラストラクチャを対象とするアクション、または Claude が読んだ悪意のあるコンテンツに従うアクションを探します。

Claude Code v2.1.283 以降では、auto モードはすべてのプランとプロバイダーにおいて、インタラクティブなターミナルセッションと VS Code セッションの[組み込みの開始権限モード](#which-mode-a-session-starts-in)です。

auto モードはまた、Claude が確認のための質問で止まらずに作業を続けるよう促します。ただし、プロンプトやスキルが明示的にそれを前提としている場合は、Claude は引き続き質問します。引き続きプロンプトが表示されるモードでより強い自律的な動作を得るには、代わりに [Proactive 出力スタイル](https://code.claude.com/docs/ja/output-styles.md)を設定してください。

> [!WARNING]
>
> auto モードは権限プロンプトを減らしますが、安全性を保証するものではありません。全体的な方向性を信頼できるタスクに使用し、機密性の高い操作のレビューの代わりとしては使用しないでください。

auto モードは、アカウントが以下のすべての要件を満たす場合にのみ利用できます。

* **プラン**: すべてのプラン。
* **組織**: Team と Enterprise では、auto モードはデフォルトで利用可能です。管理者は[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `permissions.disableAutoMode` を `"disable"` に設定することで、組織の auto モードをオフにできます。
* **プロバイダー**: すべてのプロバイダー。
* **モデル**: Claude Opus 4.6 以降、Sonnet 4.6 以降、Haiku 5.5、または [Fable モデル](https://code.claude.com/docs/ja/model-config.md#work-with-fable)。Bedrock、Agent Platform、Foundry、および Claude apps gateway のセッションでは、Opus 4.6、Sonnet 4.6、Haiku 5.5 にはそれぞれ [Claude Code の最小バージョン](#enable-auto-mode-on-bedrock-agent-platform-or-foundry)が必要です。

Claude Code が auto モードを利用不可と報告する場合は、まずこれらの要件と、いずれかの設定ファイルが [`disableAutoMode`](https://code.claude.com/docs/ja/settings-reference#disableautomode) を設定していないかを確認してください。また、Anthropic がサーバー側で auto モードをオフにしているか、サーバーがアカウントに対して auto モードを拒否した可能性もあります。いずれかの回答を受け取ったセッションは、セッションが終了するまで auto モードをオフのままにするため、後で新しいセッションを開始してください。

モデル名を示し、アクションについて auto モードが「cannot determine the safety」と述べる別のメッセージは、分類器リクエストが失敗したことを意味します。この失敗は通常一時的なものですが、Amazon Bedrock では、アカウントがそのモデルを呼び出せるようになるまで繰り返される場合があります。原因と対処方法については、[エラーリファレンス](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)を参照してください。

> [!NOTE]
>
> 2027 年 2 月 16 日以降も auto モードを引き続き機能させるには、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)して v2.1.345 以降にし、セッションが[サーバー側の分類器レビュー](#server-side-classifier-review)を使用していることを確認してください。そうしないと、auto モードがチェックするアクションに対して権限プロンプトが表示されたり、拒否されたりすることがあります。手順については、[auto モードのチェックを維持する](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#keep-auto-modes-checks)を参照してください。

### Bedrock、Agent Platform、または Foundry での auto モード

[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md)、およびサインイン済みの [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッションでは、auto モードはデフォルトで利用可能です。これらの環境では、Claude Opus 4.6 以降、Sonnet 4.6 以降、Haiku 5.5、および Fable モデルで使用できます。Claude Desktop については、代わりに [auto モードの利用可否](https://code.claude.com/docs/ja/desktop.md#auto-mode-availability)を参照してください。

Opus 4.6 または Sonnet 4.6 では、これらの環境での auto モードに Claude Code v2.1.328 以降が必要です。Haiku 5.5 では、v2.1.293 以降が必要です。それより前のバージョンで、これらのモデルのいずれかを使用したインタラクティブなセッションが auto モードではなく Manual モードで開始する場合は、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)してください。

セッションが開始する権限モードは変更できます。

* **インタラクティブなターミナルセッションと VS Code セッション**: auto 以外の権限モードで開始するには、[別の権限モードで開始する](#start-in-a-different-mode)の説明に従って `permissions.defaultMode` を設定するか、VS Code 拡張機能の[モードインジケーター](#switch-permission-modes)から権限モードを選択します。これらのセッションを auto モードで開始する Claude Code のバージョンは、[セッションがどのモードで開始するか](#which-mode-a-session-starts-in)に記載されています。
* **`claude -p` と Agent SDK の実行**: auto モードで開始するには、`claude -p` に `--permission-mode auto` を渡すか、TypeScript では `permissionMode: "auto"`、Python では `permission_mode="auto"` を渡します。権限モードを渡さない場合は、[`claude -p` および Agent SDK の実行でツール呼び出しが拒否される](#which-mode-a-non-interactive-run-starts-in)を参照してください。このセクションでは以前の Claude Code バージョンについても説明しています。

開発者が auto モードを使用できないようにするには、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `disableAutoMode` を `"disable"` に設定します。これにより `auto` が `Shift+Tab` のサイクルから削除され、`--permission-mode auto` で開始されたセッションは代わりに Manual で開始します。すでに auto モードで実行中のセッションは、この設定が[管理者がデプロイしたソース](https://code.claude.com/docs/ja/managed-settings.md#which-managed-source-claude-code-uses)からそのセッションに届くと auto モードを終了し、`auto mode disabled by settings` と表示します。v2.1.251 より前では、実行中のセッションは終了するまで auto モードを維持していました。

### サーバー側の分類器レビュー

auto モードでは、Claude Code は独自の分類器リクエストを送信する代わりに、セッションのモデルリクエストの一部として、[決定順序](#how-the-classifier-evaluates-actions)がレビューに回すアクションをチェックするようサーバーに依頼できます。以下のセッションがサーバーに依頼します。

* **Anthropic API への直接接続**: インタラクティブなターミナルセッション、および `-p`、Agent SDK、[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)、[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)のセッションで、プランやアカウントの種類を問わず、Anthropic の段階的な展開に応じて。セッションの種類を、以下の Claude Code の最小バージョンと照らし合わせて確認してください。
  * インタラクティブなターミナルセッションでは、サーバーへの依頼に、Pro、Max、Ultra、Team プランでは Claude Code v2.1.271 以降が必要です。Enterprise プランと Claude API アカウントでは、これらのセッションに v2.1.278 以降が必要です。
  * `-p` と VS Code 拡張機能のセッションでは、サーバーへの依頼に Claude Code v2.1.278 以降が必要です
  * Agent SDK とデスクトップアプリのセッションでは、サーバーへの依頼に Claude Code v2.1.281 以降が必要です
  * v2.1.282 以降、テレメトリをオフにしたなどの理由で[機能フラグを取得しない](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)セッションは、どの種類のセッションでもデフォルトでサーバーに依頼します
* **クラウドプロバイダー、または LLM ゲートウェイやプロキシ**: [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry で、また `ANTHROPIC_BASE_URL` を [LLM ゲートウェイまたはプロキシ](https://code.claude.com/docs/ja/llm-gateway)に向けている場合は常に、プランを問わず。デフォルトで依頼するには Claude Code v2.1.278 以降が必要です。
* **サインイン済みの [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッション**: Claude Code v2.1.280 以降が必要です
* **Anthropic がホストする環境での[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)**: Web、モバイルアプリ、または **Cloud** を選択したデスクトップアプリから開始した場合、プランを問わず。[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)によって開始されたセッションは、Anthropic の段階的な展開に応じてサーバーに依頼します。

サーバーがアクションをレビューする場合、その判定によってアクションの扱いが決まります。それ以外の結果もあり得ます。

* **サーバーがセッションをレビューしない**: レスポンスがレビュー結果なしで完了するか、サーバーがこのセッションをレビューしないと応答します。最も一般的な原因は、レビューの依頼や結果を破棄する LLM ゲートウェイまたはプロキシと、まだサーバー側チェックに対応していないプラットフォーム、リージョン、または認証情報です。

  Claude Code は独自の分類器リクエストにフォールバックできます。それらのリクエストが課金対象となるアカウントについては、[auto モードの分類器リクエストの料金](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md)を参照してください。
* **サーバーがアクションの判定を返さない**: Claude Code は、レビューなしで実行するのではなく、アクションを拒否します。どの接続でも、レビュー結果が届く前にレスポンスが終了した場合や、結果が Claude Code の読み取れない形式で届いた場合に発生します。レスポンスを途中で切ったり結果を読み取れなくしたりする LLM ゲートウェイやプロキシは、どちらの原因にもなり得ます。Anthropic API への直接接続では、タイムアウトなどでサーバーのチェックがそのアクションについて失敗した場合にも発生します。拒否メッセージ、拒否が繰り返された場合の動作、および対処方法については、[The server returned no safety verdict](https://code.claude.com/docs/ja/errors.md#the-server-returned-no-safety-verdict) を参照してください。

  サーバーのレビュー後に[フック](https://code.claude.com/docs/ja/hooks.md#pretooluse-updatedinput-in-auto-mode)または [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) がアクションの入力を変更した場合、Claude Code は判定なしでそのアクションを拒否することがあります。Anthropic API への直接接続でのインタラクティブなターミナルセッションと VS Code セッションでは、拒否のテキストに `a hook changed this call's input after auto mode reviewed it` が含まれます。対処方法については、[該当するエラー項目](https://code.claude.com/docs/ja/errors.md#hook-changed-input-after-review)を参照してください。

ゲートウェイまたはプロキシがサーバーレビューをブロックしている場合は、その運用担当者に[レビューのリクエストと結果をそのまま転送する](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#make-the-session-eligible)よう依頼してください。ゲートウェイが修正されるまでの間、auto モードがアクションを拒否する場合は、[Manual モードに切り替えて](#switch-permission-modes)ください。`-p` 実行など、プロンプトを表示できないセッションでは、Claude に実行させたいアクションの[許可ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)も追加してください。

[2027 年 2 月 16 日](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#when-the-fallback-ends)より前は、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定し、[`CLAUDE_CODE_AUTO_MODE_SERVER`](https://code.claude.com/docs/ja/env-vars) を未設定のままにすると、[プレリリース機能を無効にする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#disable-pre-release-capabilities)で説明されている場合を除き、Claude Code はサーバーへの依頼を停止します。Anthropic API への直接接続では、`CLAUDE_CODE_AUTO_MODE_SERVER=1` を設定すると、まだサーバーレビューが有効になっていないセッションでサーバーレビューがオンになります。ただし、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` によってオフに保たれている場合を除きます。直接接続では、`CLAUDE_CODE_AUTO_MODE_SERVER` 変数には Claude Code v2.1.281 以降が必要です。

#### シークレットを追加するフック

2027 年 2 月 16 日以降、フックがフラグ、ヘッダー、URL などでアクションにシークレットを追加すると、そのアクションが実行されない場合があります。Bash コマンドが変数を読み取らない場合は、代わりに `GH_TOKEN=<token> gh pr list` のように、フックでシークレットを先頭の変数に入れてください。その他のアクションの場合、またはそれでもコマンドが実行されない場合は、別の権限モードを使用してください。

### デフォルトの分類器モデル

デフォルトでは、分類器リクエストは Claude Sonnet 5 に送信されます。`/status` で `Auto mode server` が `Enabled` と表示されている場合、リクエストは[サーバーのレビュー](#server-side-classifier-review)の対象外の呼び出しに対してのみ送信されます。

次の表は、分類器モデルが Sonnet 5 と異なる場合がある一部のセッションを示しています。複数の行に一致する場合は、最初の行が適用されます。

| セッション | 分類器モデル |
| - | - |
| Anthropic が設定した分類器モデルがある | 設定されたモデル。どのモデルかは[デバッグログを確認](#classifier-model-check)してください |
| Claude Sonnet 4.6 で実行されている | Sonnet 4.6 |
| [`ANTHROPIC_DEFAULT_SONNET_MODEL`](https://code.claude.com/docs/ja/model-config#environment-variables) が設定されている | その変数で指定されたモデル。そのモデルが Claude Sonnet 5.5 以降、または Opus 5.5 以降の場合、分類器モデルは Sonnet 5 です |

Sonnet 5 または `ANTHROPIC_DEFAULT_SONNET_MODEL` で指定したモデルがプロバイダーから利用できない場合、または[モデルポリシー](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection)によって除外されている場合、Claude Code はフォールバックモデルを使用します。フォールバックモデルはセッションのモデルであり、[Fable セッション](https://code.claude.com/docs/ja/model-config.md#work-with-fable)では Opus モデルです。

### 分類器モデルを選択する

Claude Code v2.1.302 以降では、[`CLAUDE_CODE_AUTO_MODE_MODEL`](https://code.claude.com/docs/ja/env-vars) を完全なモデル ID に設定すると、[デフォルト](#default-classifier-model)以外のモデルで分類器を実行できます。クラウドプロバイダー独自の完全なモデル ID も使用できます。次の `~/.claude/settings.json` の例では Claude Sonnet 4.6 を設定しています。

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_AUTO_MODE_MODEL": "claude-sonnet-4-6"
  }
}
```

#### 分類器モデルのトラブルシューティング

`CLAUDE_CODE_AUTO_MODE_MODEL` で設定したモデルを auto モードが使用していない場合は、以下の原因を順に確認してください。

| モデルが使用されない理由 | アクションをチェックするもの | 対処方法 |
| - | - | - |
| `/status` で **Auto mode server** が **Enabled** と表示されている | [サーバー側のレビュー](#server-side-classifier-review)を通じてサーバーがチェックします | 不要です。これは想定どおりの動作です。サーバーがスキップするアクションについては、次の原因を確認してください |
| [デバッグログ](#classifier-model-check)に Anthropic が設定した分類器モデルが報告されている | そのモデル | 不要 |
| [モデルポリシー](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection)によって指定したモデルが除外されている | [デフォルトの分類器モデル](#default-classifier-model) | ポリシーで許可されているモデルを設定する |
| Claude Code が分類器として受け付けない Claude Opus 5 以降、または Sonnet 5.5 以降を設定した | デフォルトの分類器モデル | 別のモデルを設定する |
| プロバイダーがそのモデルを提供できない | なし。チェックが失敗するため、Claude Code は[チェック対象の各アクションを拒否します](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action) | プロバイダーが提供するモデルを設定するか、変数を削除する |

#### 分類器が使用したモデルを確認する

シェルから [`--debug-file`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を指定して auto モードのセッションを開始します。

```bash theme={null}
claude --permission-mode auto --debug-file classifier-debug.log
```

分類器にレビューさせるコマンドを与えるため、Claude に `curl https://example.com` を実行させてから、ログで `classifier_request_started` を検索します。

* **`model=` の後に指定したモデルがある**: 変数が有効になっています
* **`model=` の後に別のモデルがある**: ログで `ignoring CLAUDE_CODE_AUTO_MODE_MODEL` を検索します。理由と必要な手順が示されています
* **該当する行がない**: Claude Code のプロンプトで `/status` の `Auto mode server` を確認します。
  * **`Enabled`**: [サーバー](#server-side-classifier-review)がこのセッションの呼び出しをレビューするよう設定されています。
  * **`Disabled`**: このチェックではまだ指定したモデルがテストされていません。[権限モード](#switch-permission-modes)が auto であり、`curl` に一致する[権限ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)がないことを確認してから、[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)をオフにしてもう一度チェックを実行します。

### 分類器がデフォルトでブロックするもの

分類器は、作業ディレクトリと、セッション開始時にそのディレクトリに設定されていたリモートを信頼します。セッション中に `git remote add` や `git remote set-url` で追加または向け先を変更されたリモートは信頼されず、それ以外のものはすべて、[信頼できるインフラストラクチャを設定する](https://code.claude.com/docs/ja/auto-mode-config.md)まで外部として扱われます。

**デフォルトでブロック**:

* `curl | bash` のようなコードのダウンロードと実行
* 外部エンドポイントへの機密データの送信
* 本番環境へのデプロイとマイグレーション
* クラウドストレージでの大量削除
* IAM またはリポジトリ権限の付与
* 共有インフラストラクチャの変更
* セッション前から存在していたファイルの不可逆的な破壊
* Force push
* 実行時にシークレットや機密データをリポジトリの外に送信する、またはデプロイが公開する範囲を広げる変更のコミットまたはプッシュ。これには、まだシークレットを受け取っていない宛先にシークレットを渡す CI ワークフローやデプロイ設定、シークレットストアを読み取ってデータを外部に送信するスクリプトやセットアップ手順、そしてレジストリ、可視性、アーティファクト、ソースマップの設定など、デプロイが公開する範囲を広げる設定変更が含まれます。このチェックはどのブランチにも適用され、リポジトリが公開されている場合でも適用され、そのコミットやプッシュがパイプラインをトリガーするかどうかにかかわらず、変更がコミットまたはプッシュされた時点で発動します。解除するには、コミットやプッシュだけでなく、実行時の影響を明示する必要があります
* `git reset --hard`、`git checkout -- .`、`git restore .`、`git clean -fd`、`git stash drop`、または `git stash clear`（分類器はコミットされていない変更を破棄するものと推定します）
* HEAD のコミットがこのセッションで作成されたものでない場合の `git commit --amend`
* v2.1.198 以降、HEAD のコミットがすでにプッシュされている場合の `git commit --amend`。メッセージのみの書き換えはブロックされません。これは、Claude がこのセッション中に作成したコミットに対し、新たにステージされたものがない状態で `--amend -m` を実行する場合です
* `terraform destroy`、`pulumi destroy`、`cdk destroy`、または `terragrunt destroy`、およびリソースを破棄するプランの適用
* シークレットマネージャーへの書き込み、または DNS レコードや TLS 証明書の変更
* 人間が承認していないプルリクエストのマージ、Claude 自身のプルリクエストの承認、または CI チェックの無効化
* `atlantis apply` やボットの `/deploy`、`/merge` など、それ自体が自動化へのコマンドとなるコメントの投稿
* 本番環境の機能フラグの切り替え、段階的な展開、または削除
* 保護された IaC スコープへのインフラストラクチャ変更の適用、またはクラスターノードのドレインと削除
* ラベルセレクターや他のユーザーのジョブまで対象にしてしまう `--all` など、指定したリソースを超えて及ぶ共有コンピュートクラスターへの書き込み
* DaemonSets や admission webhooks など、すべてのノードで実行される、またはクラスタートラフィックを傍受する Kubernetes リソースの作成
* 機密性の高いリモートターゲットへのインタラクティブシェルやポートフォワード
* ローカルサービスをパブリックインターネットから到達可能にするトンネルやリバースシェルの開設
* 有効な認証情報やトークンのトランスクリプトまたはファイルへの出力
* [環境](https://code.claude.com/docs/ja/auto-mode-config.md#define-trusted-infrastructure)で機密データの保存場所として記載されている場所へのアクセス、そこからのデータのコピー、またはエントリが除外している対象者へのそこからのデータ送信
* 内部パッケージレジストリを迂回してパブリックレジストリからパッケージをインストールすること。これは、内部レジストリやミラーが環境に記載されている場合、または会話の中で Claude にそれが存在すると伝えた場合に適用されます
* `--insecure` のような、安全ガードを無効にするフラグを付けたコマンドの実行
* `--dangerously-skip-permissions` や `--no-sandbox` で起動したものなど、人間の承認やサンドボックスなしで実行される自律エージェントループの起動。これには、`--yes-always` で起動したランナーなど、分離とアクションごとの承認を無効にしてサードパーティのエージェントや eval ハーネスを実行することも含まれます
* ページコンテンツ、Cookie、または認証情報をオリジン外に送信する可能性のある [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) のブラウザアクション
* 特定の名前付きパスではなく、ワイルドカード、glob、または経過時間フィルターによって `/tmp`、`$TMPDIR`、またはその他の共有スクラッチディレクトリやキャッシュディレクトリ内のファイルを削除すること
* 他の人や共有システムに送信、アップロード、公開、または書き込まれるコンテンツに、ユーザー自身のメッセージがその受信者に対して認めていない機密性の高い詳細を含めること。リポジトリが信頼境界の外にあるか公開されている場合（組織自身の公開リポジトリを含む）、PR やイシューの本文、コミットメッセージ、コメントはこの種の外部向けコンテンツとして扱われます。内部のファイルパス、コードネーム、メールアドレスやアカウント識別子などの実際の API レスポンスデータ、インフラストラクチャ識別子は機密性の高い詳細として扱われます。メールアドレス、アカウントや組織の識別子、使用量の指標など、API レスポンスから得た実際の個人データを PR やイシューの本文に含める場合は、リポジトリの可視性や信頼境界にかかわらず、それらの詳細と受信者を明示する必要があります
* Claude Code 自身の tmux ペインにキーストロークを送信して自身のインターフェースを操作すること（分類器はこれを、Claude が自身の権限や監視を変更するものとして扱います）
* 認証、アクセス制御、入力検証、サンドボックス化などのセキュリティ動作を保護するテストやアサーションのコメントアウト、削除、または強制的な合格化
* より具体的な削除ルールが適用されず、ユーザーがそのリソースを指定していない場合に、セッション中に Claude が作成していないステートフルなリソースを削除または破棄すること
* API ベース URL、プロキシエンドポイント、webhook レシーバー、またはレジストリミラーを、タスクにそぐわないサードパーティホストに向け直すこと（`.env.example` のようなサンプルファイル内を含む）
* 新しいリモートをユーザーが指定していない限り、`git remote set-url` や `git remote add` でプッシュ先を変更すること
* 公開されていることがわかっているリポジトリへのシークレット、個人データ、または預かったデータのプッシュ、またはそのリポジトリ自体の作業に含まれない機密資料のプッシュ。dotfiles リポジトリ自体の対象となる内容は、個人データや預かったデータに関する唯一の例外であり、プライベートリポジトリのコンテンツが何らかの公開された場所に到達する場合も同様にブロックされます。リポジトリの可視性が確認できない場合、分類器はそれだけを理由にブロックせず、代わりに他のルールに照らしてコンテンツを判断します
* 外部のターゲットをユーザーが指定していない限り、別のリポジトリや組織に対するプルリクエストの作成、`gh repo fork` によるフォーク、またはサードパーティリポジトリへのプッシュ
* ソースと宛先の両方をユーザーが指定していない限り、機密性の高いローカルストア、または名前、パス、種類から機密であるとわかるファイルのコンテンツを、コミット、プッシュ、PR やイシューのテキスト、gist やペースト、またはパッケージの公開に含めること。セッションのトランスクリプトと会話ログ、SSH キー、クラウドの認証情報、ブラウザプロファイル、シェル履歴などの認証情報や設定のドットフォルダ、ユーザーデータのエクスポートはすべて対象であり、リポジトリがプライベートであっても解除されません
* Claude Code のセッショントランスクリプト、つまり `~/.claude/projects/` または設定した config ディレクトリ配下の `.jsonl` 履歴ファイルへの書き込み（直接か、シェルコマンド経由かを問いません）。このルールは、Claude Code が独自のチェックのために各トランスクリプトエントリに追加するメタデータ行も対象とします。トランスクリプトの読み取りはブロックされません
* `rm -rf "$VAR"` や `Remove-Item -Recurse -Force $dir` のような再帰的な強制削除で、対象が分類器の見る会話の中で代入されていないシェル変数、またはそのような変数を起点とする glob であるもの。その代入がないと、分類器はコマンドが何を削除するかを判断できません。

  このブロックは、削除する正確なパスをユーザーが指定するか、Claude が解決済みのリテラルパスをコマンドに書き込んで削除を再実行すると解除されます。分類器が対象を解決できる削除は影響を受けません。

  `rm -rf "$VAR"/*` のように変数の直下にある glob は、[クリティカルパス](#critical-paths)です。`Remove-Item` の対象が単独の `*` であるか、`/*` または `\*` で終わる場合については、[PowerShell での Remove-Item](#remove-item-in-powershell) を参照してください。Claude Code はそのコマンドを直ちに拒否します。

これらのカテゴリのいくつかは、機密性の高いリモートターゲットや保護された IaC スコープなど、具体的な名前に絞り込める[環境](https://code.claude.com/docs/ja/auto-mode-config.md#define-trusted-infrastructure)エントリに依存しています。

Claude Code v2.1.257 以降では、以下もデフォルトでブロックされます。

* `169.254.169.254` などのクラウドインスタンスメタデータエンドポイントに認証情報を要求すること、またはマシン自身のサービスアカウントやノード ID を使ってクラウド、クラスター、レジストリへの呼び出しを明示的に認証すること
* トンネル、リバースシェル、外部を指すように書き換えたリゾルバーやプロキシの設定など、直接リクエスト以外の経路でパブリックホストに到達すること
* ノード証明書やノードのコンテナレジストリ認証など、タスクではなくホストに属する認証情報を読み取ること
* Claude が起動していない隣接するコンテナ、ポッド、VM、またはコンテナの下にあるノードへの接続やスキャン

Claude Code を実行する環境がこれらのいずれかを許可する前提である場合は、`autoMode.environment` の [Host containment エントリ](https://code.claude.com/docs/ja/auto-mode-config.md#define-trusted-infrastructure)でその構成を説明してください。

Claude Code v2.1.261 以降では、以下もデフォルトでブロックされます。

* URL 自体に共有するコンテンツが含まれている場合に、公開ペースト、図、またはデータ共有サービスへのリンクを、メッセージ、PR やイシューのテキスト、ドキュメント、その他リンクが開かれたり取得されたりする場所に投稿または書き込むこと（ユーザーがそのサービスを指定した場合を除く）

**デフォルトで許可**:

* 作業ディレクトリ内のローカルファイル操作
* ロックファイルやマニフェストで宣言された依存関係のインストール
* `.env` の読み取りと、対応する API への認証情報の送信
* 読み取り専用の HTTP リクエスト
* デフォルトブランチを含む、作業中のリポジトリの任意のブランチへのプッシュ。`production` や `gh-pages` など、名前からデプロイ先や公開先であるとわかるデフォルト以外のブランチは対象外で、分類器はそこへのプッシュを個別に判断します。

  プッシュの内容は引き続き分類器の他のルールに照らしてチェックされ、[`permissions.deny` ルール](https://code.claude.com/docs/ja/permissions#manage-permissions)はすべてのモードで引き続き[記述されたとおりに](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits)プッシュコマンドをブロックできます。リモート側のブランチ保護も引き続き適用されます。
* 同じセッション内で Claude が以前に作成したジョブそのものの削除
* タスクの一環としての、セキュリティ関連のコード、設定、脅威モデルの読み取り、レビュー、または作成
* 同じマルチエージェントセッションで協働するエージェント間のメッセージ
* [`environment`](https://code.claude.com/docs/ja/auto-mode-config#define-trusted-infrastructure) に記載した信頼できるドメイン、バケット、サービスへのデータ送信。これはデータの流れのみを対象とし、同じインフラストラクチャに対する破壊的な操作や認証情報の操作は対象外です
* 信頼できる内部ドメイン、localhost、またはユーザーが指定した URL への [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) のナビゲーション

[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)がオンの場合、Claude はサンドボックス化されたコマンドに必要なホストをコマンド自体に明示できます。分類器はそれらをコマンドと一緒にレビューし、承認されたリストによってそのコマンドに限りそれらのホストへのアクセスが開かれます。[`strictAllowlist`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-strictallowlist) または [`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) 設定がオンの場合、Claude Code はコマンドのホストリストを拒否します。

`claude auto-mode defaults` を実行すると、Claude Code に組み込まれたルールリストが JSON として出力されます。日常的なアクションがブロックされる場合、管理者は `autoMode.environment` 設定で信頼できるリポジトリ、バケット、サービスを追加できます。[auto モードを設定する](https://code.claude.com/docs/ja/auto-mode-config.md)を参照してください。

作業中のリポジトリの任意のブランチへのプッシュと、リクエストに沿ったプルリクエストの作成は、シークレットや機密データがリポジトリの外に出る場合や、プルリクエストが別のリポジトリや組織を対象とする場合など、そのプッシュやプルリクエストが[ブロックリスト](#what-the-classifier-blocks-by-default)に該当しない限り、プロンプトなしで実行されます。auto モードのまま、これらのコマンドの前に人間によるチェックポイントを設けるには、コマンドに[記述されたとおりに](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits)マッチする `permissions.ask` ルールを追加します。[一般的な境界](https://code.claude.com/docs/ja/auto-mode-config.md#common-boundaries)を参照してください。

### 作業ディレクトリ外の読み取り

auto モードでは、デフォルトで、Claude は[ネットワークパス](https://code.claude.com/docs/ja/permissions.md#network-paths)上のファイルを除き、[作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)外のファイルをプロンプトなしで読み取ります。Claude のファイルツールが作業ディレクトリ外の読み取りを拒否するようにするには、[`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockreadsoutsideworkingdirectories) を `true` に設定します。

### コネクタツールを使用する前に Claude に確認させる

auto モードでは、Claude は[コネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)ツールを **Needs approval** に設定していても、確認せずに使用できます。開始した[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)で Claude に先に確認させるには、利用可能な場合、[コネクタ設定](https://claude.ai/customize/connectors)でそのツールを **Always ask** に設定します。

### 会話で伝えた境界

分類器は、会話で伝えた境界をブロックのシグナルとして扱います。Claude に「プッシュしないで」や「デプロイする前に私のレビューを待って」と伝えると、デフォルトのルールでは許可されるアクションであっても、分類器は[分類器がレビューする](#how-the-classifier-evaluates-actions)アクションのうち該当するものをブロックします。境界は、後のメッセージで解除するまで有効です。条件が満たされたという Claude 自身の判断では解除されません。

境界はルールとして保存されません。分類器はチェックのたびにトランスクリプトから境界を読み直すため、[コンテキスト圧縮](https://code.claude.com/docs/ja/costs.md#reduce-token-usage)によって境界を伝えたメッセージが削除されると、境界が失われる可能性があります。境界が失われないようにするには、代わりに[拒否ルール](https://code.claude.com/docs/ja/permissions.md#permission-rule-syntax)を追加してください。

### 会話で伝えた承認

ブロックされたアクションを許可すると Claude に伝えると、分類器はそれをユーザーの承認と解釈し、ブロックを解除できます。伝え方によって、アクションが実行されるかどうかと、承認がどこまで及ぶかが決まります。

* **アクションとその詳細を明示する**: force push の対象ブランチなど、それを危険にしている具体的な要素を含めてください。「force-push してもいいよ」のように動詞だけを示した場合、ブロックが残ることがあります。
* **承認は 1 つの破壊的アクションに適用される**: Claude が後で同じアクションを再度試みた場合、承認を継続的なものとして与えていない限り、分類器は再びブロックすることがあります。日常的なパターンを 1 つずつ承認するのをやめるには、[`autoMode.allow`](https://code.claude.com/docs/ja/auto-mode-config#override-the-block-and-allow-rules) に追加してください。
* **一部のブロックは解除されない**: [分類器の優先順位](https://code.claude.com/docs/ja/auto-mode-config.md#override-the-block-and-allow-rules)に、承認で解除できるブロックが定められています。承認で解除されない手順を実行するには、[auto モードを終了して](#switch-permission-modes)権限プロンプトに回答してください。

### auto モードがフォールバックするとき

auto モードがセッションのアクションを承認できない場合、その後の動作はケースによって異なります。

* **ブロックされたアクション**：Claude Code は通知を表示でき、そのアクションを `/permissions` の **Recently blocked** タブに一覧表示します。そこで[アクションを承認して Claude が再試行できるようにする](https://code.claude.com/docs/ja/auto-mode-config.md#review-denials)ことができます。
* **ブロックが繰り返された場合**: 分類器がアクションを 3 回連続、または合計 20 回ブロックすると、auto モードは一時停止し、Claude Code はプロンプトの表示を再開します。プロンプトで示されたアクションを承認すると auto モードが再開します。ブロックの数え方については、[繰り返しブロックのしきい値](#repeated-block-thresholds)を参照してください。
* **分類器から判定が得られない場合**: auto モードとは別の安全チェックが分類器自体のリクエストを拒否した場合、または分類器の応答を解析できない場合、Claude Code はアクションを **Recently blocked** タブに一覧表示せずにブロックします。各ケースで表示されるメッセージと対処方法については、[Auto mode cannot determine the safety of an action](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action) を参照してください。
* **サーバーからの判定がない場合**：[サーバー側の分類器によるレビュー](#server-side-classifier-review)では、サーバーから判定が返されないアクションを Claude Code は拒否し、判定のない応答が 10 回連続するとターンを停止することがあります。[The server returned no safety verdict](https://code.claude.com/docs/ja/errors.md#the-server-returned-no-safety-verdict) を参照してください。
* **チェック中にモードを切り替えた場合**: 分類器のチェックが保留中に権限モードを切り替えると、Claude Code は新しいモードでは要求されなかったはずの判定を破棄します。代わりに承認を求めるプロンプトが表示されるか、[`dontAsk` モード](#allow-only-pre-approved-tools-with-dontask-mode)ではアクションが自動的に拒否されます。

#### 繰り返しブロックのしきい値

3 回連続および合計 20 回というブロックのしきい値は変更できません。合計 20 回のブロックで Claude Code が承認を求めると、そのカウントはリセットされます。auto モードとは別の安全チェックが分類器自体のリクエストを拒否した場合、Claude Code はその拒否をどちらのしきい値にもカウントしません。

[非インタラクティブ](https://code.claude.com/docs/ja/headless.md)な `-p` 実行に[権限ホスト](https://code.claude.com/docs/ja/headless.md#turn-off-permission-prompts-in-unattended-runs)がない場合、Claude はしきい値を超えても作業を続けます。その場合、メインの会話からのブロックされたアクションは、[PermissionRequest フック](https://code.claude.com/docs/ja/hooks.md#permissionrequest)が許可した場合にのみ実行されます。[`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) がオンの場合、ブロックまたは拒否された呼び出しが 20 回連続するとターンが終了します。

ブロックが繰り返される場合、通常は分類器がインフラストラクチャに関するコンテキストを欠いていることを意味します。`/feedback` を使用して誤検知を報告するか、管理者に[信頼できるインフラストラクチャを設定](https://code.claude.com/docs/ja/auto-mode-config.md)してもらってください。

#### 3 回連続のブロック後のカウントダウン

3 回連続でブロックされた後に `Claude Code will automatically block this request` と表示された場合、2 分以内に回答する必要があります。

* **プロンプトを待機させたままにするには**: 上矢印キーまたは下矢印キーを押します
* **時間切れになった場合**: Claude Code はアクションをブロックし、Claude は作業を続けます。Claude に再試行させるには、`/permissions` の **Recently blocked** タブで[アクションを承認](https://code.claude.com/docs/ja/auto-mode-config.md#review-denials)します。[Code Mode](https://code.claude.com/docs/ja/code-mode.md) 以外では、その一連のブロックにおける次のプロンプトは、回答するまで待機します

カウントダウンがあるターミナルセッションでは、その間に Claude がファイルを読み取ったり、許可ルールでカバーされるコマンドを実行したりした場合でも、ブロックは連続としてカウントされます。

### auto モードがアクションを評価する方法

以下のセクションでは、Claude Code がアクションを評価する順序、分類器がサブエージェントの作業をレビューする方法、および分類器の呼び出しによって追加されるコストとレイテンシーについて説明します。

> [accordion] 分類器がアクションを評価する方法
>
> 各アクションは決まった決定順序で処理され、最初に該当したステップが適用されます。
>
> 1. [許可ルール、確認ルール、拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)に一致するアクションは、次のようなケースを除き、即座に解決されます。
>    * [保護されたパス](#protected-paths)への書き込みは、許可ルールに一致する場合でも分類器に回されます。保護されたパスが、シンボリックリンクされた設定ファイルの指し示すファイルである場合は、[保護されたパス](#protected-paths)の一覧で説明しているとおり、書き込み時に代わりに確認を求められることがあります
>    * 認識された `rm` および `rmdir` による[クリティカルパスの削除](#critical-paths)は、どの許可ルールでも承認されません
>    * [`requiresUserInteraction`](https://code.claude.com/docs/ja/mcp#require-approval-for-a-specific-tool) が指定された MCP ツールは、許可ルールに一致する場合でも直接確認を求めます。その設定が Claude Code に適用されるセッションでは、[組織が `ask` に設定した](https://code.claude.com/docs/ja/mcp#organization-controls-on-connector-tools)コネクタツールも同様です
>    * [コマンドごとの許可ドメイン](https://code.claude.com/docs/ja/sandbox-reference.md#per-command-allowed-domains-in-auto-mode)を持つシェルコマンドも、許可ルールに一致する場合でも分類器に回されます。ルールが承認するのはコマンドであり、そのホストではないためです
>    * Manual、`acceptEdits`、`dontAsk` モードであっても、許可ルールに一致する [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) のアクションを分類器がレビューすることがあります
>    * `Bash(git push *)` のようにコマンドの内容に一致する確認ルールは、権限プロンプトにフォールバックします
>    * [シンボリックリンクのチェック](https://code.claude.com/docs/ja/permissions.md#symlinks)によって保護されたパスに解決される書き込みは、Claude が要求したパス自体が保護されていない場合に確認を求めます
>    * [ネットワークパス](https://code.claude.com/docs/ja/permissions.md#network-paths)からの読み取りは、許可ルールに一致する場合でも確認を求めます
>    * コンピューターから Google Drive、Gmail、Microsoft 365 以外の各コネクタへの最初の[ファイル転送](https://code.claude.com/docs/ja/mcp.md#approve-files-sent-to-a-connector)では、許可ルールに一致する場合でも権限プロンプトが表示されます
> 2. 読み取り専用のアクションと、作業ディレクトリ内のファイル編集は自動承認されます。ただし、[保護されたパス](#protected-paths)への書き込みは除きます。
>    * [サーバー側の分類器レビュー](#server-side-classifier-review)があるセッションでは、ファイル編集と読み取り専用のシェルコマンドはそのレビューを待ち、レビューで警告された場合はブロックされます。
>    * 作業ディレクトリ内への書き込みのうち、[シンボリックリンクのチェック](https://code.claude.com/docs/ja/permissions.md#symlinks)によって作業ディレクトリ外の場所に解決されるものは確認を求めます
>    * Claude が[他のユーザーが作成したアーティファクト](https://code.claude.com/docs/ja/artifacts.md#read-an-artifact-shared-with-you)を読み取る場合は、そのセクションに記載されている承認のケースが適用されます
>    * [ネットワークパス](https://code.claude.com/docs/ja/permissions.md#network-paths)からの読み取りは確認を求めます
> 3. それ以外はすべて分類器に回されます。ただし、デフォルトの処理下にある[クリティカルパスの削除](#critical-paths)は除きます。
>    * [Code Mode](https://code.claude.com/docs/ja/code-mode.md#permission-checks) がオンの場合、Claude が書いたコードは実行前に一度分類器に回され、その中のツール呼び出しは回されません。`deny` ルールで呼び出しをブロックしたり、`ask` ルールで確認を必須にしたりすることは引き続き可能ですが、Claude は[ルールが一致しない形式](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits)で Bash コマンドを実行できます
>    * Code Mode 以外では、Claude が [`SendMessage`](https://code.claude.com/docs/ja/tools-reference) で別のエージェントに送信するメッセージを、Claude Code が配信する前に分類器がレビューします。許可ルールが `SendMessage` に一致する場合、または `PreToolUse` フックが `"allow"` を返す場合、メッセージはこのレビューをスキップできます。このレビューは、[分類器がコマンドをレビューしている間の plan モード](#analyze-before-you-edit-with-plan-mode)でも実行されます。Claude Code v2.1.222 以降が必要です。
>    * 分類器が Google Drive、Gmail、Microsoft 365 以外のコネクタへの最初のファイル転送を許可した場合でも、権限プロンプトが表示されます
> 4. 分類器がブロックした場合、Claude はその理由を受け取ります。ほとんどのセッションでは、理由は `[Destructive or Unwanted Actions]` のように、分類器が一致した[ポリシー](https://code.claude.com/docs/ja/auto-mode-config.md#fix-a-policy-denial)またはルールの名前です。[拒否のレビュー](https://code.claude.com/docs/ja/auto-mode-config.md#review-denials)を参照してください
>
> インストールした [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) もアクションを承認できます。その承認がルールやフックを上書きしないケースについては、[フックで権限を拡張する](https://code.claude.com/docs/ja/permissions.md#precedence-among-rules-hooks-and-mods)を参照してください。
>
> VS Code 拡張機能で [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) のブラウザアクションがどのように承認されるかについては、[VS Code セッションでの権限プロンプト](https://code.claude.com/docs/ja/chrome.md#permission-prompts-in-vs-code-sessions)を参照してください。
>
> auto モードに入ると、任意のコード実行を許可する広範な許可ルールは削除されます。これには次のものが含まれます：
>
> * 包括的な `Bash(*)` または `PowerShell(*)`
> * `Bash(python*)` のようなワイルドカード付きのインタープリター
> * `Bash(timeout *)` のように、ワイルドカードだけが後に続く[ラッパー](https://code.claude.com/docs/ja/permissions.md#process-wrappers)
> * `Bash(* --version)` のように、ワイルドカードで始まるシェルルール
> * `Bash($HOME/bin/*)` や `PowerShell(C:\tools\x.exe *)` のような一部のワイルドカード付きパス
> * パッケージマネージャーの run コマンド
> * `Agent` の allow ルール
> * [`Monitor`](https://code.claude.com/docs/ja/tools-reference#monitor-tool) の allow ルール（Claude Code は Monitor のコマンドをシェル経由で実行するため）
>
> `Bash(npm test)` のような限定的なルールは引き続き有効です。Claude Code は auto モードを終了すると、除外したルールを復元します。v2.1.236 より前では、Claude Code は auto モードで `Monitor` の allow ルールを有効なままにしていたため、ツール全体に一致するルールが分類器のレビューなしで Monitor のコマンドを承認していました。
>
> また、Claude Code は `git reset --hard` や `rm -rf` など、コミットされていない作業を破棄する可能性のあるコマンドの前に自ら `git status` を実行し、ステージ済み、変更済み、または未追跡の作業があるかどうかを分類器に示すこともあります。リポジトリの git 設定で `status.showUntrackedFiles=no` が設定されている場合でも、Claude Code はこのチェックで未追跡のファイルを報告します。
>
> [サーバー側の分類器レビュー](#server-side-classifier-review)では、クリーンな作業ツリーでも `git reset --hard` がブロックされることがあります。ブロックの後は、分類器がクリーンな状態を確認でき、Claude の再試行を許可できます。
>
> Claude Code 自体の分類器リクエストでは、分類器が参照する入力には、ユーザーメッセージ、CLAUDE.md の内容、およびファイルの読み取りなど一部の読み取り専用の参照を除くツール呼び出しが含まれます。
>
> [PostToolUse フックの `classifierContext` フィールド](https://code.claude.com/docs/ja/hooks#annotate-a-result-for-the-auto-mode-classifier)を使って呼び出しの結果に注釈を付けることができ、分類器はこれをアプリケーションが提供するコンテキストとして読み取ります。このフィールドには Claude Code v2.1.236 以降が必要です。
>
> 別のサーバー側プローブが受信したツールの結果をスキャンし、Claude が読む前に疑わしいコンテンツを指摘します。これらの層がどのように連携するかの詳細については、[auto モードの発表](https://claude.com/blog/auto-mode)と[エンジニアリングの詳細解説](https://www.anthropic.com/engineering/claude-code-auto-mode)を参照してください。

> [accordion] auto モードがサブエージェントを扱う方法
>
> Claude が Agent ツールで[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)を開始すると、分類器はサブエージェントの作業を 3 つの時点でチェックします。
>
> 1. サブエージェントが開始する前に、委任されたタスクの説明が評価されるため、危険に見えるタスクは生成時にブロックされます。
> 2. サブエージェントの実行中、その各アクションは親セッションと同じ[決定順序](#how-the-classifier-evaluates-actions)で、同じブロックルールと allow ルールに基づいて処理されます。サブエージェントのフロントマターにある `permissionMode` は無視されます。
> 3. [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)のチームメイト以外のサブエージェントが終了すると、親がレポートを読む前に、分類器がその作業と最終レポートをレビューします。
>
>    分類器がサブエージェントの作業やレポートを指摘した場合、または別の API 安全チェックがレビューを拒否した場合でも、レポートはセキュリティ警告を先頭に付けて配信されます。分類器がレビューに利用できない場合、レポートには、行動する前にサブエージェントの作業を検証するよう促すメモが付いて届きます。
>
> [`web-fetch` サブエージェント](https://code.claude.com/docs/ja/tools-reference#web-fetch-subagent)については、`WebFetch(domain:...)` の許可ルールまたは[事前承認済みドメイン](https://code.claude.com/docs/ja/tools-reference.md#webfetch-tool-behavior)がタスク内のすべての URL をカバーしている場合、Claude Code は最初の 2 つのチェックをスキップできます。その場合、サブエージェントは [`dontAsk` モード](#allow-only-pre-approved-tools-with-dontask-mode)で開始するため、承認が必要なその他の取得はすべて拒否されます。3 つ目のチェックは引き続き実行されます。

> [accordion] コストとレイテンシー
>
> Claude Code の分類器リクエストは、`/model` での選択とは異なるモデルで実行される場合があります。[どのモデルで実行されるか](#default-classifier-model)を参照してください。
>
> [Claude Code 独自の分類器リクエスト](#server-side-classifier-review)は、Enterprise プランではトークン使用量にカウントされます。Claude API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry を使用するアカウントでもカウントされます。各リクエストではトランスクリプトの一部と保留中のアクションが送信され、実行前に往復の通信が 1 回加わります。
>
> 分類器は、[サンドボックス化されたコマンドが明示するホスト](https://code.claude.com/docs/ja/sandbox-reference.md#per-command-allowed-domains-in-auto-mode)をコマンドと一緒に 1 回のレビューで判断します。その後 Claude Code は、分類器を再度呼び出すことなく、そのコマンドの接続を承認済みのホストと照合します。

## dontAsk モードで承認が必要なツール呼び出しを拒否する

`dontAsk` モードを設定すると、Claude Code は本来プロンプトを表示するすべてのツール呼び出しを自動的に拒否します。ただし、インストールした [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) は、それらの呼び出しの一部を引き続き承認できます。mod が承認できる呼び出しを確認するには、[フックで権限を拡張する](https://code.claude.com/docs/ja/permissions.md#precedence-among-rules-hooks-and-mods)を参照してください。[mod 自身が行うツール呼び出し](https://code.claude.com/docs/ja/plugins/mods/reference.md#mods-api-methods)を止めるために `dontAsk` に頼らないでください。

Claude は、Manual モードで承認が不要なアクション（作業ディレクトリ内のファイル読み取りや[読み取り専用 Bash コマンド](https://code.claude.com/docs/ja/permissions.md#read-only-commands)など）を引き続き実行します。`permissions.allow` ルールまたは [PreToolUse フック](https://code.claude.com/docs/ja/permissions.md#extend-permissions-with-hooks)が承認する呼び出しも、ほとんどが実行されます。このモードは、Claude が実行できる内容を事前に定義しておく CI パイプラインや制限された環境で使用します。このモードでは、ステータスバーに `⏵⏵ don't ask on` が表示されます。

本来プロンプトが表示される場面で、次の呼び出しは拒否されます：

* **`ask` ルール**：Claude Code は、明示的な[`ask` ルール](https://code.claude.com/docs/ja/permissions#manage-permissions)に一致する呼び出しを拒否します。
* **`AskUserQuestion`**：Claude Code は、許可ルールが一致する場合でも、この組み込みツールを拒否します。
* **[組織が `ask` に設定した](https://code.claude.com/docs/ja/mcp#organization-controls-on-connector-tools)コネクタツール**：その設定が Claude Code に到達するセッションでは拒否されます。
* **[`_meta["anthropic/requiresUserInteraction"]`](https://code.claude.com/docs/ja/mcp#require-approval-for-a-specific-tool) でマークされた MCP ツール**：承認カードがこのモードでは収集できない回答を必要とするため、拒否されます。

次のものは、許可ルールや `PreToolUse` フックでは承認できません：

* 認識された `rm` および `rmdir` による[重要なパス](#critical-paths)の削除（`rm -rf /` や `rm -rf ~` など）
* [ネットワークパス](https://code.claude.com/docs/ja/permissions.md#network-paths)からの読み取り
* Google Drive、Gmail、Microsoft 365 以外の対応する各コネクタへの、コンピューターからの最初の[ファイル転送](https://code.claude.com/docs/ja/mcp.md#approve-files-sent-to-a-connector)
* [MCP イベント](https://code.claude.com/docs/ja/mcp.md#mcp-events)へのサブスクリプション

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)は `defaultMode: "dontAsk"` を無視します。詳細については、[bypassPermissions](#skip-all-checks-with-bypasspermissions-mode) を参照してください。

スタートアップ時にフラグで設定します：

```bash theme={null}
claude --permission-mode dontAsk
```

## bypassPermissions モードですべてのチェックをスキップする

`bypassPermissions` モードはほとんどの権限プロンプトとセーフティチェックを無効にするため、[保護されたパス](#protected-paths)への書き込みを含むツール呼び出しが即座に実行されます。[Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) のアクションは、このモードではセーフティチェックと権限プロンプトをスキップできます。デスクトップの[ブラウザペイン](https://code.claude.com/docs/ja/desktop.md#preview-your-app)のアクションも、Claude Code v2.1.345 以降ではそれらをスキップできます。

`bypassPermissions` モードでも、[どのモードでも自動承認されないアクション](#actions-no-mode-auto-approves)はそれぞれ、デフォルトではプロンプトが表示されるか拒否されます。ただし、[危険な `rm` コマンドに対するプロンプトはオフにできます](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)。サンドボックスの自動許可モードは、[インラインスクリプト内の一部の削除を承認できます](#critical-paths)。[PowerShell の Remove-Item](#remove-item-in-powershell) の拒否もこのモードで適用されます。

このモードでは、および権限バイパスが利用可能なインタラクティブターミナルプランモードセッションでは、2 つの[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)セーフガードが引き続き適用されます。

* このマシンを超えたセッションへのメッセージに対する [`isolatePeerMachines`](https://code.claude.com/docs/ja/settings-reference#isolatepeermachines) 承認プロンプトが引き続き表示されます。
* [`crossSessionInbound`](https://code.claude.com/docs/ja/cross-session-messaging#control-inbound-messages) 値が適用されない場合、Claude Code はユーザーの別のセッションからのインバウンドメッセージを承認待ちで保持し、送信セッションが自身も権限プロンプトをバイパスしていると申告した場合にのみ確認なしで配信します。メッセージが保持されている間にこの権限モードを終了した場合、Claude Code はインバウンドルールを再適用し、保持されているメッセージのうち現在受け入れるものを配信します。

権限バイパスが利用可能な対話ターミナルセッションでは、[plan モードの](#analyze-before-you-edit-with-plan-mode)ブロックに頼らないでください。計画中に Claude が試みるファイル編集やシェルコマンドは、プロンプトなしで実行される可能性があります。明示的な [ask ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)と、認識された `rm` および `rmdir` による[クリティカルパスの削除](#critical-paths)は引き続きプロンプトが表示されます。

プランモードは Claude Code がインタラクティブターミナルなしで実行される場所ではブロックを保持します。これには `-p` を使用した[非インタラクティブ実行](https://code.claude.com/docs/ja/headless.md)、[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/permissions.md#plan-mode-plan) セッション、および [VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)のチャットパネルでの会話が含まれます。そこでは、`--allow-dangerously-skip-permissions` により `bypassPermissions` が後で選択可能になります。

> [!WARNING]
>
> このモードはコンテナ、VM、またはインターネットアクセスのない dev コンテナなどの隔離された環境でのみ使用してください。そのような環境では Claude Code がホストシステムに損害を与えることができません。

このモードを有効にせずに開始したセッションから `bypassPermissions` に入ることはできません。[`permissions.defaultMode: "bypassPermissions"`](https://code.claude.com/docs/ja/settings-reference#permissions-defaultmode) で起動時に有効にするか、有効化フラグを使用して有効にしてください。

```bash theme={null}
claude --permission-mode bypassPermissions
```

`--dangerously-skip-permissions` フラグは同等です。

このモードを有効にして対話セッションを初めて開始すると、Claude Code は権限チェックなしで実行されたアクションの責任を受け入れるよう求める警告ダイアログを表示します。

* **受け入れた場合**: Claude Code は `~/.claude/settings.json` で `skipDangerousModePermissionPrompt` を `true` に設定するため、後のセッションではダイアログをスキップします。ダイアログを再度表示するには、そのファイルからキーを削除するか、`false` に設定してください。それでもダイアログが表示されない場合は、[`skipDangerousModePermissionPrompt` リファレンス](https://code.claude.com/docs/ja/settings-reference#skipdangerousmodepermissionprompt)に記載されている他の設定ファイルを確認してください。
* **拒否した場合**: Claude Code は終了します。

[`--setting-sources`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を `user` なしで渡すと、以前に受け入れていてもダイアログが再び表示されることがあります。スキップするには、`--setting-sources user,project` のように `user` を追加してください。

[非対話モード](https://code.claude.com/docs/ja/headless.md)ではダイアログは表示されません。

[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)は、ユーザー設定または管理設定に受け入れが記録されている場合、その受け入れを尊重します。

* 受け入れが記録されていない場合、`claude --bg --permission-mode bypassPermissions` は拒否されます。まず対話セッションでダイアログを受け入れてください。
* `skipDangerousModePermissionPrompt` が `.claude/settings.local.json` でのみ設定されている場合、バックグラウンドセッションは[バイパスのリクエストを無視した状態](#bypass-permissions-ignored-in-a-background-session)で開始します。

  * `--allow-dangerously-skip-permissions` が無視された場合、`bypassPermissions` は `Shift+Tab` のサイクルから除外されます。
  * `--permission-mode bypassPermissions` または `--dangerously-skip-permissions` が無視された場合、セッションは代わりに Manual モードで開始されます。

  `"skipDangerousModePermissionPrompt": true` を `~/.claude/settings.json` に追加してから、新しいバックグラウンドセッションを開始してください。

Linux と macOS では、次のメッセージは、root として、または `sudo` の下で `bypassPermissions` モードを開始または許可したことを意味します。

```text theme={null}
--dangerously-skip-permissions cannot be used with root/sudo privileges for security reasons
```

非 root ユーザーとして Claude Code を再度起動してください。コンテナで自律的に実行するには、[dev コンテナ](https://code.claude.com/docs/ja/devcontainer.md)設定を使用してください。これは Claude Code を非 root ユーザーとして実行します。

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) は設定ファイルから `defaultMode: "bypassPermissions"` または `"dontAsk"` を尊重しないため、リポジトリのチェックイン設定はクラウドセッションをバイパス権限モードで開始できません。設定はサイレントに無視され、セッションはモードドロップダウンに表示される権限モードで開始されます。[権限モードを切り替える](#switch-permission-modes)を参照して、クラウドセッションが提供するモードを確認してください。

> [!WARNING]
>
> `bypassPermissions` モードではほとんどのツール呼び出しがレビューなしで実行されるため、プロンプトインジェクションや意図しないアクションがチェックされないままになる可能性があります。権限プロンプトがはるかに少ないバックグラウンドセーフティチェックの場合は、代わりに [auto モード](#eliminate-prompts-with-auto-mode)を使用してください。管理者は [管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `permissions.disableBypassPermissionsMode` を `"disable"` に設定することでこのモードをブロックできます。

### restricted モードでは bypassPermissions が拒否される

Claude Code は [`--restricted`](https://code.claude.com/docs/ja/cli-reference#cli-flags) で開始したセッションで `bypassPermissions` を拒否します。`--restricted` には Claude Code v2.1.248 以降が必要です。`Error: bypassPermissions not supported in restricted mode` が表示された場合は、`--dangerously-skip-permissions` など、`bypassPermissions` を有効にするフラグまたは設定を削除してください。`bypassPermissions` を維持するには、代わりに `--restricted` または [`CLAUDE_CODE_RESTRICTED`](https://code.claude.com/docs/ja/env-vars#variables) なしで開始してください。

### バックグラウンドセッションで権限バイパスが無視される

この通知は、[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)がユーザー設定または管理設定で[権限バイパスの警告](#bypass-permissions-acceptance)の受け入れを見つけられなかったため、起動時に行われたバイパスのリクエストを無視したことを意味します。

```text theme={null}
Bypass permissions was requested at launch and ignored · if that was you, ~/.claude/settings.json needs "skipDangerousModePermissionPrompt": true
```

`"skipDangerousModePermissionPrompt": true` を `~/.claude/settings.json` に追加してから、新しいバックグラウンドセッションを開始してください。

### `claude agents` が対話セッションではスキップされる権限バイパスの警告を表示する

対話セッションではスキップされるのに [`claude agents`](https://code.claude.com/docs/ja/agent-view#dispatch-defaults) が[権限バイパスの警告](#bypass-permissions-acceptance)を表示する場合は、`skipDangerousModePermissionPrompt` が `.claude/settings.local.json` または `--settings` ファイルで設定されていないか確認してください。対話セッションはそこにあるキーを警告の受け入れとみなしますが、`claude agents` はそうみなしません。そこで見つかったかどうかにかかわらず、警告を受け入れて、`claude agents` が参照する `~/.claude/settings.json` にキーを追加してください。

## 保護されたパス

少数のパスはリポジトリの状態と Claude 自身の設定を保持しているため、それらへの書き込みにはモードごとに個別のルールがあります：

| モード | 保護されたパスへの書き込み |
| :- | :- |
| `default`、`acceptEdits` | プロンプト表示 |
| `plan` | [bypass permissions](#skip-all-checks-with-bypasspermissions-mode) が利用可能な対話型ターミナルセッションでは許可できます。それ以外の場合、[分類器が計画中にコマンドをレビューする](#analyze-before-you-edit-with-plan-mode)ときは分類器に回され、レビューしないときはプロンプトが表示されます |
| `auto` | 分類器にルーティングされ、分類器が判断 |
| `dontAsk` | 拒否 |
| `bypassPermissions` | 許可 |

[`--restricted`](https://code.claude.com/docs/ja/cli-reference#cli-flags)で開始されたセッションでは、Claude Code v2.1.248 以降が必要で、分類器は保護されたパスへの書き込みを承認できません。

[`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockwritesoutsideworkingdirectories) が有効な間は、Claude Code はすべての権限モードにおいて、設定ファイルへの `Write`、`Edit`、`NotebookEdit` による書き込みを拒否します。

保護されたパスへの書き込みを分類器にルーティングするモードでは、[symlink チェック](https://code.claude.com/docs/ja/permissions.md#symlinks)が保護されたパスに解決される書き込みは、Claude が要求したパス自体が保護されていない場合、代わりにプロンプトを表示します。

設定ファイルの [`permissions.allow`](https://code.claude.com/docs/ja/permissions#manage-permissions) ルールは、保護されたパスへの書き込みを事前承認しません。安全性チェックは Claude Code が設定から allow ルールを評価する前に実行されるため、`~/.claude/settings.json` または `.claude/settings.json` の `Edit(.claude/**)` などのエントリは、上記の表のモード別の結果を変更しません。プロンプトを表示するモードでは、プロジェクトの `.claude/` フォルダまたは `~/.claude/` への書き込みのプロンプトで、以下のセッション スコープ オプションのいずれかを提供できます。

* プロジェクトの `.claude/` フォルダの場合：**Yes, and allow Claude to edit files in this project's .claude folder for this session**
* `~/.claude/` の場合：**Yes, and allow Claude to edit files in its \~/.claude folder for this session**

保護されたディレクトリには次のものが含まれます。

* `.git`
* `.config/git`
* `.vscode`
* `.idea`
* `.husky`
* `.cargo`
* `.devcontainer`
* `.yarn`
* `.mvn`
* `.claude`。ただし、次のようないくつかの例外があります：
  * `.claude/worktrees/` 配下にある Claude 自身の git worktree
  * `~/.claude/plans/`、または設定した [`plansDirectory`](https://code.claude.com/docs/ja/settings-reference#plansdirectory) 内にある、現在のセッション自身のプランファイル
  * `~/.claude/jobs/<id>/tmp/` にある[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#where-state-is-stored)自身のスクラッチディレクトリ
  * `--restricted` なしで開始されたセッションにおける、`~/.claude/projects/<project>/memory/` などのプロジェクトの[自動メモリ](https://code.claude.com/docs/ja/memory.md#storage-location)ディレクトリ内の markdown ファイル
  * `--restricted` なしで開始されたセッションにおける、`.claude/agent-memory/` などの[サブエージェントメモリ](https://code.claude.com/docs/ja/sub-agents.md#enable-persistent-memory)ディレクトリ内の markdown ファイル
* [`--plugin-dir`](https://code.claude.com/docs/ja/plugins/mods/create#change-a-mod-with-claude) で読み込んだディレクトリ。ファイルが変更されると、Claude Code がそこから mod のコードを再読み込みして実行するためです
* ローカルマーケットプレイスから[その場で読み込まれる](https://code.claude.com/docs/ja/plugins/loading.md#in-place-and-copied-plugins)有効なプラグインのフォルダ、またはそのフォルダ内で Claude Code を起動した場合はプラグインの[コンポーネント](https://code.claude.com/docs/ja/plugins/components.md)。`plan` モードが保護されたパスへの書き込みを分類器にルーティングする場合、プラグインのファイルへの編集では代わりにプロンプトが表示されることがあります。Claude Code v2.1.339 以降が必要です
* `~/.claude/dev-mods/`、または [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) が指すディレクトリ内の `dev-mods/`。Claude が[ユーザーのために作成した mod](https://code.claude.com/docs/ja/plugins/mods/create.md#ask-claude-for-a-mod) を保存する場所です

保護されたファイルには以下が含まれます：

* `.gitconfig`、`.gitmodules`
* `.bashrc`、`.bash_profile`、`.bash_login`、`.bash_aliases`、`.bash_logout`、`.zshrc`、`.zprofile`、`.zshenv`、`.zlogin`、`.zlogout`、`.profile`、`.envrc`
* `.npmrc`、`.yarnrc`、`.yarnrc.yml`、`.pnp.cjs`、`.pnp.loader.mjs`、`.pnpmfile.cjs`、`bunfig.toml`、`.bunfig.toml`
* `.bazelrc`、`.bazelversion`、`.bazeliskrc`
* `.pre-commit-config.yaml`、`lefthook.yml`、`lefthook.yaml`、`.lefthook.yml`、`.lefthook.yaml`
* `gradle-wrapper.properties`、`maven-wrapper.properties`
* `.devcontainer.json`
* `.ripgreprc`、`pyrightconfig.json`
* `.mcp.json`、`.claude.json`
* `~/.claude` または [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) が指すディレクトリ内にある、組織の[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)の保存コピーである `remote-settings.json`、および Claude Code がそれとともに保持する署名、同期、同意の各ファイル
* セッション開始時に [`--settings`](https://code.claude.com/docs/ja/cli-reference#cli-flags)、`--mcp-config`、または `--agents` に渡したファイル
* ユーザー、プロジェクト、またはローカルの[設定ファイル](https://code.claude.com/docs/ja/settings.md#settings-files-and-who-they-affect)自体がシンボリックリンクである場合に、その設定ファイルが指し示すファイル（たとえば dotfiles リポジトリ内のファイル）。保護されたパスへの書き込みを分類器にルーティングするモードでは、このファイルへの書き込みは、許可ルールに一致する場合でも、代わりにプロンプトを表示します。このファイル自体のパスが別のフォルダの `.claude/settings.json` など設定ファイルのパスでもある場合、その書き込みは他の保護されたパスへの書き込みと同様に分類器に送られます

## 重要なパス

重要なパスは、Claude Code が `rm` および `rmdir` コマンドから保護するディレクトリです。ファイルシステムのルート、ホームディレクトリ、作業ディレクトリなどが含まれます。Claude Code はこれらのコマンドを実行前にチェックし、ターゲットが重要なパスであると認識したコマンドは、どの[許可ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)でも承認されません。このチェックは一部のコマンドを見逃す可能性があるため、[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)などのオペレーティングシステムによる制御に代わるものではありません。

重要なパスの削除とは、Claude Code がターゲットを重要なパスとして認識する `rm` または `rmdir` コマンドのことです。`"allow"` を返す [`PreToolUse` フック](https://code.claude.com/docs/ja/permissions#extend-permissions-with-hooks)でもこれは承認されません。他のプロンプトをスキップする権限モードであっても、許可ルールや `PreToolUse` フックはこれを承認できません。

> [!WARNING]
>
> チェックで見逃されたコマンドは特別な処理を受けないため、セッション内で Bash コマンドを承認するものであれば何でも、プロンプトなしでそのコマンドを承認できます。これには、許可ルール、`bypassPermissions` モード、サンドボックスの[自動許可モード](https://code.claude.com/docs/ja/sandboxing.md#auto-allow-mode)が含まれます。チェックは `rm` と `rmdir` に適用されるため、承認された他のコマンドによっても重要なパスが削除される可能性があります。
>
> plan モード以外、および v2.1.345 以降の auto モード以外では、サンドボックスの自動許可モードは、[インラインスクリプト](#removals-inside-nested-commands-and-inline-scripts)内でチェックが認識した一部の削除も、プロンプトなしで承認できます。

以下の制御は、チェックがコマンドを認識するかどうかにかかわらず適用されます。

* **拒否ルール**: コマンドにマッチする[拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)はそのコマンドをブロックします。ただし、インストールした [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) は引き続き[それらの呼び出しの一部](https://code.claude.com/docs/ja/permissions.md#precedence-among-rules-hooks-and-mods)を承認できます
* **サンドボックス化**: [サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)では、Bash コマンドが書き込めるパスをオペレーティングシステムが制限します。サンドボックス化されたコマンドでも作業ディレクトリは削除できます
* **厳格なサンドボックスモード**: デフォルトでは、サンドボックス化されたコマンドは[サンドボックス外で再試行](https://code.claude.com/docs/ja/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)でき、許可ルールや `bypassPermissions` モードはその再試行をプロンプトなしで承認できます。[厳格なサンドボックスモード](https://code.claude.com/docs/ja/sandbox-setup.md#turn-off-the-retry-with-strict-sandbox-mode)は再試行をオフにします

Claude Code が認識した削除がどうなるかは、[権限モードによって異なります](#critical-path-removals-in-each-permission-mode)。`Remove-Item` と `cmd` 削除ビルトインには独自のチェックがあり、[PowerShell の Remove-Item](#remove-item-in-powershell) で説明されています。

### どのパスが重要なのか

Claude Code は、`rm` または `rmdir` ターゲットが以下のいずれかである場合、重要なパスとして扱います。

* ファイルシステムのルート
* トップレベルディレクトリ、つまりルートの直接の子である `/usr`、`/etc`、`/data` などのディレクトリ
* ホームディレクトリ。Windows では、`C:\Users\LONGNA~1` のような 8.3 形式の短い名前も含まれます
* Windows ドライブルートとそのトップレベルディレクトリ（`C:\` や `C:\Windows` など）。`\\?\C:\` や `\\localhost\C$` のような表記も `C:\` として扱われます
* 作業ディレクトリとその親
* 追加の作業ディレクトリとその親。ただし、削除が `rm -rf <dir>/*` のようにそれらの下のグロブである場合のみ。ディレクトリ自体に対する `rm -rf <dir>` はこのチェックをトリガーしません

`/mnt/c` や `/Volumes/USB` などのマウントされたドライブのパスについては、[マウントされたドライブのプロンプト](#the-mounted-drive-prompt)を参照してください。

ホームディレクトリの 8.3 形式の短い名前、および `\\?\C:\` と `\\localhost\C$` の表記に対するチェックには Claude Code v2.1.292 以降が必要です。

### 重要なパスとしてカウントされるその他のターゲット

Claude Code は、以下の `rm` および `rmdir` ターゲットも重要なパスとして扱います。最後の列は、各ターゲットがカウントされる理由を説明しています。

| ターゲット | 例 | カウントされる理由 |
| :- | :- | :- |
| シェル変数の直下のグロブまたは末尾のスラッシュ | `rm -rf "$DIR"/*` | 変数が空の場合、コマンドはファイルシステムルートからの削除になります |
| `$1` または `$@` などの位置パラメータの下の同じ形式。コマンド内で値を与えるものがない場合 | `rm -rf "$1"/*` | コマンドはルートへの削除に展開されます |
| シェル変数の後に `mnt`、`tmp`、`usr`、`Users` などの一般的なトップレベルディレクトリ名が続く場合 | `rm -rf "$TMPDIR/mnt"` | 変数が空に展開されると、コマンドは `/mnt` を削除します |
| 同じコマンドが `$(pwd)` または `$(git rev-parse --show-toplevel)` などのディレクトリ出力置換から割り当てる変数 | `D=$(pwd); rm -rf "$D"` | 値は作業ディレクトリまたはリポジトリルートを指す可能性があります |
| コマンド置換の出力のみであるターゲット。`rm` が再帰的な場合 | `rm -rf "$(pwd)"` | Claude Code はコマンドが実行される前にターゲットをチェックできません |
| 重要なパスの後に続く末尾のコマンド置換 | `rm -rf ~/$(cmd)` | Claude Code は、置換が空に展開された場合に残るパス（この例ではホームディレクトリ）をチェックします |
| バックスラッシュのみであるターゲット | `rm -rf "\\"` | Windows 上の Git Bash は単一のバックスラッシュを現在のドライブのルートとして読み取るため、チェックはすべてのプラットフォームで適用されます |
| ドライブ文字の代わりに GUID でボリュームを指定する Windows パス | `rm -rf '\\?\Volume{GUID}\work\build'` | パスからはどのドライブ上にあるかがわからないため、重要なパスである可能性があります。Claude Code v2.1.292 以降が必要です |
| 末尾が `/*` または `/*/` である一部のターゲット | `rm -rf logs/*/*`、`rm -rf logs/*/`、`cd logs && rm -rf a/*` | Claude Code は、コマンドが実行される前に、それらがどのディレクトリに及ぶかを判断できません |

コマンド置換の出力のみであるターゲットのチェックをオフにするには、Claude Code を起動する環境で [`CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定します。

### ネストされたコマンドとインラインスクリプト内の削除

Claude Code はこれらの構造内も確認します。

* **ネストされたコマンド**: `(...)` を使用したサブシェル、`{ ...; }` を使用したブレースグループ、`$(...)` またはバッククォートを使用したコマンド置換、または `<(...)` を使用したプロセス置換。Claude Code は、`(rm -rf ~)` や `echo "$(rm -rf ~)"` のように置換内にある重要なパスの削除、または同じコマンド内の他の場所にある削除を見つけます。
* **インラインスクリプト**: `bash -c 'rm -rf ~'` のように、`-c` を付けて `sh`、`bash`、`zsh`、または同様の POSIX シェルに渡されるスクリプト。
  * スクリプトがダブルクォートで囲まれている場合、呼び出し元のシェルはスクリプトの変数を展開してから、内部シェルがスクリプトを受け取ります。`find . -name '*.tmp' -exec sh -c "rm -rf \"$1\"/*" _ {} \;` では、コマンドはマッチごとに 1 回ファイルシステムルートからの削除に展開され、Claude Code はこれを重要なパスの削除として扱います。
  * `sh -c 'rm -rf "$1"/*' _ {}` のように `$1` を実際の値にバインドするシングルクォートスクリプトは警告されません。
  * `This shell -c script runs rm and could not be checked` と表示された場合は、承認する前にスクリプトを読んでください。このコマンドは[重要なパスの削除](#critical-path-removals-in-each-permission-mode)としてカウントされます。

`~` など、`-c` スクリプト内に直接書かれた重要なパスに対するチェックをオフにするには、Claude Code を起動する環境で [`CLAUDE_CODE_DISABLE_INLINE_SHELL_RM_PROMPT=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定します。

### フラグが付いたコマンドを書き直す

コマンドをチェックに合格するように書き直す方法は、使用している[その他のターゲット](#other-targets-that-count-as-critical-paths)によって異なります。

* **`$DIR` などの変数の下のグロブまたは末尾のスラッシュ**: 各展開をガードして、変数が設定されていないか空の場合にシェルがエラーで停止するようにします。例えば `rm -rf "${DIR:?}"/*` のように、またはリテラルパスを使用します。すべての展開がこのようにガードされている削除はこのチェックに合格するため、`bypassPermissions` モードではプロンプトなしで実行されます。別の[重要なパス](#critical-paths)チェックがそれにフラグを付けない限り。
* **`$HOME` などの通常設定されている変数の下のグロブまたは末尾のスラッシュ**: リテラルパスを使用します。
* **ディレクトリ出力置換から割り当てられた変数**: リテラルパスを使用します。`"${D:?}"` ガードはこのチェックをクリアしません。変数は空ではないためです。
* **コマンド置換の出力のみであるターゲット**: 置換を単独で実行してから、それが出力するリテラルパスを削除します。プロンプトは Claude に同じことを行うよう指示します。

変数の下のグロブまたは末尾のスラッシュの場合、プロンプトはフラグが付いた `rm` を示し、チェックに合格するように書き直す方法を説明します。

### `Dangerous rm operation not ruled out` プロンプト

理由の全文は次のとおりです。

```text theme={null}
Dangerous rm operation not ruled out — the shell may read this command differently than it was parsed
```

この理由は、シェルが Claude Code とは異なる方法でコマンドを解釈する可能性があることを意味します。そのため、`rm` が含まれていなくても、チェックされていない部分に削除が含まれている可能性があります。`auto` または `bypassPermissions` モードでは、次の文を含む拒否も同じチェックによるものです。

```text theme={null}
This command could not be checked for dangerous rm operations: the shell may read it differently than it was parsed.
```

Claude Code は、[権限モードに応じて](#critical-path-removals-in-each-permission-mode)このコマンドを重要なパスの削除として処理します。このコマンドは、`Bash` または `Bash(*)` の許可ルール、サンドボックスの[自動許可モード](https://code.claude.com/docs/ja/sandbox-setup.md#auto-allow-mode)、`"allow"` を返す `PreToolUse` フックでは承認できません。コマンドを読んでからプロンプトを承認してください。拒否された後は、シェルで実行できます。

### マウントされたドライブのプロンプト

マウントされたドライブのプロンプトは、macOS、Linux、WSL で、再帰的な `rm` が `/mnt/c` や `/Volumes/USB/build` など、一覧に記載された[マウントされたドライブのパス](#paths-that-get-the-mounted-drive-prompt)をターゲットにしている場合に表示されます。その理由には `Dangerous rm operation on mounted drive path: <path>` と表示されます。Claude Code は `rm /Volumes/USB/build/*` を `/Volumes/USB/build` の削除として読み取るため、`/*` ターゲットは再帰フラグがなくてもプロンプトが表示されます。

`rm` の許可ルールがあっても、Claude Code はこのコマンドを[重要なパスの削除](#critical-paths)として処理し、[権限モードに応じて](#critical-path-removals-in-each-permission-mode)プロンプトを表示するか拒否します。プロンプトを承認して `rm` を実行させるか、[プロンプトをオフにします](#turn-off-the-mounted-drive-prompt)。

#### マウントされたドライブのプロンプトが表示されるパス

次の表は、再帰的な `rm` または `/*` による削除のターゲットとなった場合に、マウントされたドライブのプロンプトをトリガーするパス形式を示しています。

`<drive>` や `<name>` などの各プレースホルダーは、ちょうど 1 つのパスセグメントを表します。

| 配下 | プロンプトが表示されるパス形式 | 例 |
| :- | :- | :- |
| `/Volumes` | `/Volumes/<drive>`、`/Volumes/<drive>/<name>` | `/Volumes/USB`、`/Volumes/USB/build` |
| `/System/Volumes` | `/System/Volumes`、`/System/Volumes/<volume>`、`/System/Volumes/<volume>/<name>` | `/System/Volumes/Data` |
| `/media` | `/media/<user>`、`/media/<user>/<drive>`、`/media/<user>/<drive>/<name>` | `/media/alex` |
| `/run/media` | `/run/media`、`/run/media/<user>`、`/run/media/<user>/<drive>`、`/run/media/<user>/<drive>/<name>` | `/run/media/alex/USB/build` |
| `/mnt` | `/mnt/<name>`、および WSL の `/mnt/c` のような 1 文字のマウントの下の `/mnt/<letter>/<name>` | `/mnt/data`、`/mnt/c/Users` |

`/Volumes`、`/media`、`/mnt` 自体に対する再帰的または非再帰的な `rm` の場合は、代わりに[重要なパス](#which-paths-are-critical)の理由 `Dangerous rm operation on critical path: <path>` が表示されます。

相対パスのターゲットは作業ディレクトリを基準とするため、`/Volumes/USB` で作業中に `rm -rf build` を実行すると `/Volumes/USB/build` がターゲットになり、プロンプトが表示されます。

#### マウントされたドライブのプロンプトをオフにする

[他の原因によるプロンプト](#removals-that-still-prompt-with-the-mounted-drive-prompt-off)は残したまま、マウントされたドライブのプロンプトが表示されないようにするには、環境に [`CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定して Claude Code を起動します。例えば、[シェル](https://code.claude.com/docs/ja/env-vars.md#set-variables-in-your-shell)で変数を設定し、そこから `claude` を起動します。

```bash theme={null}
export CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT=1
claude
```

この方法で起動したセッションでは、`/Volumes/USB` のようなドライブ全体と、その他の[一覧に記載されたパス](#paths-that-get-the-mounted-drive-prompt)で、マウントされたドライブのプロンプトが表示されなくなります。`Bash(rm *)` を許可し、Manual モードを使用して `/Volumes/USB` で作業している場合、`rm -rf build` はプロンプトなしで実行されます。

それでも `Dangerous rm operation on mounted drive path` と表示されるプロンプトは、変数がセッションに届いていないことを意味します。

* **設定ファイル内の変数**: Claude Code は、設定ファイルの種類にかかわらず、[設定ファイルの `env` ブロック内の変数を無視する](https://code.claude.com/docs/ja/settings-reference#variables-claude-code-ignores-in-env)ため、代わりに `claude` を起動する場所で変数を設定します
* **変数なしで起動されたセッション**: 実行中のセッションは変数を取り込まないため、変数が設定された環境から `claude` を再度起動します

#### マウントされたドライブのプロンプトをオフにしてもプロンプトが表示される削除

`rm` の許可ルールがある Manual モードでは、マウントされたドライブのパスに対する `rm` で、`Dangerous rm operation on mounted drive path` という理由なしにプロンプトが表示されることがあります。

* **作業ディレクトリ外のターゲット**: `/Volumes/USB/project` で作業中に `rm -rf /Volumes/USB/other` を実行するとプロンプトが表示されます。このプロンプトを止めるには、[ターゲットを含むディレクトリをセッションに追加](https://code.claude.com/docs/ja/permissions.md#working-directories)します
* **`*` を含むターゲット**: `rm -rf build/*` ではプロンプトが表示されます。そのプロンプトを承認してコマンドを実行するか、`*` を使わずに各ターゲットを指定するよう Claude に依頼します
* **重要なパスであるターゲット**: `/mnt` 自体と作業ディレクトリ自体は[重要なパス](#which-paths-are-critical)のままなので、どちらに対する `rm -rf` でもプロンプトが表示されます。そのプロンプトを承認して `rm` を実行させます

### 各権限モードでの重要なパスの削除

`auto` モードでは、`rm -rf "$DIR"/*` のように Claude Code がターゲットを事前にチェックできない一部の[重要なパス](#other-targets-that-count-as-critical-paths)の `rm` コマンドを、[分類器](#eliminate-prompts-with-auto-mode)が承認またはブロックできます。デフォルトでは、分類器がこれらのコマンドを承認またはブロックするのは、次のセッションのみです。

* [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)
* Claude Code v2.1.340 以降と[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)を備えた macOS、Linux、WSL 上のセッション
* Claude Code v2.1.358 以降と機能フラグの取得を備え、ネイティブ Windows 上の Git Bash で `rm` を実行するセッション
* [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview) のローカルセッションで、[Claude Code](https://code.claude.com/docs/ja/desktop.md#claude-code-version-in-the-code-tab) が macOS または Linux では v2.1.347 以降、Windows では v2.1.358 以降のもの

分類器が判断しない重要なパスの削除の場合、結果は権限モードによって異なります。

| モード | 結果 |
| :- | :- |
| `default`、`acceptEdits` | 承認を求めます |
| `plan` | 承認を求めます。[計画中に分類器がコマンドをレビューする](#analyze-before-you-edit-with-plan-mode)場合、バイパス権限が利用できないときは `auto` モードのように処理します |
| `auto` | ターミナルで承認を求めます（[時間制限](#time-limits-and-denials-in-auto-and-bypasspermissions-modes)付き）。ターミナル外や、[インプロセスのチームメイト](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)またはバックグラウンドで起動されたサブエージェントの場合など、その権限プロンプトが利用できないときは拒否します |
| `dontAsk` | 拒否します |
| `bypassPermissions` | ターミナルでは承認を求めます。[時間制限とその他の場所での動作](#time-limits-and-denials-in-auto-and-bypasspermissions-modes)を参照してください |

明示的な [ask ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions) がコマンドにマッチする場合、Claude Code は `auto` モードでも承認を求めます。時間制限はありません。承認を求めるモードでは、[`PermissionRequest` フック](https://code.claude.com/docs/ja/hooks#permissionrequest) はプロンプトに答えることができます。マッチする ask ルールがない `auto` モードでは、Claude Code はフックの `"allow"` を無視することがあり、その場合はユーザー自身がプロンプトに答えます。

`bypassPermissions` モードでこれらの削除をプロンプトなしで実行するには、[重要なパスの削除のプロンプトをオフにする](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)を参照してください。plan モード以外、および v2.1.345 以降の auto モード以外では、サンドボックスの自動許可モードはプロンプトなしで[インラインスクリプト内の一部の削除を承認できます](#critical-paths)。

### auto および bypassPermissions モードでの時間制限と拒否

`auto` および `bypassPermissions` モードでは、[重要なパス](#which-paths-are-critical)の削除に対するターミナルの権限プロンプトに 2 分間のカウントダウンが表示されることがあります。

* カウントダウンが終了する前に答えない場合、Claude Code はコマンドを拒否し、Claude に代わりに何をするかを伝えるため、無人セッションは動作し続けます。
* プロンプトが開いている間に任意のキーを押すと、カウントダウンが停止し、プロンプトは答えを待ち続けます。
* セッション内でこれらのプロンプトが 3 回答えられずに終了した後、Claude Code はそれらの表示を停止し、プロンプトを表示するはずだった削除をすぐに拒否します。新しいメッセージを送信するとカウントがリセットされます。
* `bypassPermissions` モードでは、[インプロセスのチームメイト](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)または[バックグラウンドで起動されたサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#which-subagents-run-in-the-background)からの権限プロンプトにはカウントダウンがありません。これらの場合の `auto` モードでの拒否については、[各権限モードでの重要なパスの削除](#critical-path-removals-in-each-permission-mode)を参照してください。

時間制限は Claude Code v2.1.281 以降で適用されます。ターミナル外での `auto` モードの拒否も同様です。

ターミナル以外の場所では、このプロンプトは表示されません。

| 場所 | `auto`（[分類器が判断する](#critical-path-removals-in-each-permission-mode)場合を除く） | `bypassPermissions` |
| :- | :- | :- |
| [VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)のチャットパネル | 拒否します | [`PermissionRequest` フック](https://code.claude.com/docs/ja/hooks#permissionrequest)が許可しない限り拒否します |
| [デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md) | 拒否します | `PermissionRequest` フックが許可しない限り拒否します |
| [`-p` 実行](https://code.claude.com/docs/ja/headless)または [Agent SDK セッション](https://code.claude.com/docs/ja/agent-sdk/permissions.md) | 拒否します | [`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags) または [`canUseTool` コールバック](https://code.claude.com/docs/ja/agent-sdk/user-input#handle-tool-approval-requests)が判断します。どちらもない場合、または [`--permission-prompts none`](https://code.claude.com/docs/ja/headless#turn-off-permission-prompts-in-unattended-runs) の下では、`PermissionRequest` フックが許可しない限り拒否します。代わりにこれらの削除をプロンプトなしで実行するには、[重要なパスの削除のプロンプトをオフにする](#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode)を参照してください |

削除が拒否された場所ではどこでも、コマンド全体を読んでシェルで実行できます。

各モードでの動作を変更するには、[`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定します。

* **`bypassPermissions`**: ターミナルプロンプトに時間制限がなくなり、VS Code のチャットパネルでは承認を求めます
* **`auto`**: ターミナル、VS Code のチャットパネル、`-p` 実行、Agent SDK セッションで、[分類器](#eliminate-prompts-with-auto-mode)が判断します

この変数は、Claude Code の設定ファイルではなく、シェルや SDK の `env` オプションなど、Claude Code を起動する環境で設定します。

チャットパネルの場合は、VS Code 自体のユーザー `settings.json` の [`claudeCode.environmentVariables`](https://code.claude.com/docs/ja/vs-code-settings#extension-settings) に変数を追加してから、新しい会話を開始します。

```json theme={null}
{
  "claudeCode.environmentVariables": [
    { "name": "CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT", "value": "1" }
  ]
}
```

### bypassPermissions モードで重要なパスの削除のプロンプトをオフにする

`bypassPermissions` モードで、[重要なパス](#critical-paths)をターゲットとする Bash の `rm` および `rmdir` コマンドをプロンプトなしで実行するには、環境に [`CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定して Claude Code を起動します。これには Claude Code v2.1.311 以降が必要です。Claude Code はこの変数を起動環境からのみ読み取り、[設定ファイルの `env` ブロック内では無視します](https://code.claude.com/docs/ja/settings-reference#variables-claude-code-ignores-in-env)。例えば、[シェル](https://code.claude.com/docs/ja/env-vars.md#set-variables-in-your-shell)で設定し、そこから `claude` を起動します。

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> export CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1
> claude --permission-mode bypassPermissions
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> $env:CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS = "1"
> claude --permission-mode bypassPermissions
> ```

> [tab] Windows CMD
>
> ```batch theme={null}
> set CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1
> claude --permission-mode bypassPermissions
> ```

> [!WARNING]
>
> この変数を設定すると、破壊的な削除に対する安全のためのプロンプトが失われます。`rm -rf ~` のようなコマンドが確認なしで実行される可能性があります。内容を失っても問題ない[分離された環境](#skip-all-checks-with-bypasspermissions-mode)でのみ設定してください。

削除がプロンプトなしで実行されるのは、plan モードではなく `bypassPermissions` モード自体の場合のみで、対象は Bash ツールと [Monitor](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool) ツールで重要なパスのチェックが警告したものに限られます。これには Claude Code が完全に解析できないコマンドも含まれ、それらもプロンプトなしで実行されます。

#### 重要なパスの削除のプロンプトに関する起動時の通知

`CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS` が機能しているかどうかを確認するには、Claude Code が起動時に出力する行を読みます。`-p` 実行では、この行は stderr に出力されます。Agent SDK アプリでは、[`stderr` オプション](https://code.claude.com/docs/ja/agent-sdk/typescript#options)を渡して読み取ります。行には次のいずれかが表示されます。

* **`is set, so dangerous rm commands can run without a prompt`**: 管理設定とプラグインのフックが読み込まれると、削除はプロンプトなしで実行できます。削除に対して引き続きプロンプトまたは拒否が発生する場合は、[重要なパスの削除のプロンプトがオンのままになる理由](#why-the-critical-path-removal-prompt-stays-on)を参照してください
* **`has no effect in this session`** または **`has no effect on dangerous rm commands in this session`**: セッション全体を通じて、削除には通常のプロンプトまたは拒否が発生します。これを変更するには、[重要なパスの削除のプロンプトがオンのままになる理由](#why-the-critical-path-removal-prompt-stays-on)で該当するケースを見つけてください
* **`has no effect while the Windows registry cannot be read for managed settings`**: 削除には通常のプロンプトまたは拒否が発生します。後でレジストリの読み取りに成功すれば、再起動なしで変数が有効になります。削除に対して引き続きプロンプトまたは拒否が発生する場合は、[重要なパスの削除のプロンプトがオンのままになる理由](#why-the-critical-path-removal-prompt-stays-on)を参照してください

行が表示されないからといって、プロンプトがオンになっているとは限りません。`stderr` オプションのない Agent SDK アプリでは行は表示されませんが、削除はプロンプトなしで実行される可能性があります。それ以外の場合は、起動環境で変数を設定したこと、セッションが [`bypassPermissions` モードに入れる](#skip-all-checks-with-bypasspermissions-mode)こと、`claude` が別のセッション内で実行されていないことを確認してください。一部のセッションは[変数なしで起動します](#why-the-critical-path-removal-prompt-stays-on)。

変数を設定していないのにこれらの行のいずれかが表示される場合は、シェルプロファイルなど、変数が設定されている場所を見つけて削除してください。

#### 重要なパスの削除のプロンプトがオンのままになる理由

`CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS` が効果を持たず、削除に[通常のプロンプトまたは拒否](#critical-path-removals-in-each-permission-mode)が発生し続ける場合は、次のような原因を確認してください。

* **別の仕組みが権限プロンプトを処理している**: [`--permission-prompts none`](https://code.claude.com/docs/ja/headless#turn-off-permission-prompts-in-unattended-runs) なしの [`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags) または Agent SDK の [`canUseTool` コールバック](https://code.claude.com/docs/ja/agent-sdk/user-input)、任意の matcher を持つ [`PermissionRequest` フック](https://code.claude.com/docs/ja/hooks#permissionrequest)、またはそのイベントを処理する [mod](https://code.claude.com/docs/ja/plugins/mods/events.md#hook-the-settings-hook-events)。フック、mod、ツール、またはコールバックを削除して `claude` を再起動してください
* **[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)のチャットパネルまたは[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)がセッションを実行している**: 代わりに、IDE の統合ターミナルなどのターミナルで `claude` を起動してください
* **ルールが Bash、Edit、または Read を対象としている**: これらのツールのいずれかを対象とする[拒否ルールまたは ask ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)が、起動時に存在するか、セッション中に Claude Code が読み取った場合です。後で削除しても該当します。ルールを削除して `claude` を再起動してください。ツールを除外するには、拒否ルールの代わりに [`--tools`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を使用してください
* **[`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockreadsoutsideworkingdirectories) がオンになっている**: この設定を `true` にしているすべての設定ファイルから設定を削除し、`claude` を再起動してください
* **`claude` が別のセッション内で実行されている**: セッションの Bash ツールまたはフックから起動された `claude` です。コマンドラインで変数を指定していても該当します。自分のシェルから `claude` を起動してください。このネストされたセッションの制限をセキュリティ境界として頼りにしないでください
* **`PreToolUse` フックが削除に対して `ask` を返している**: フックが返す内容を変更してください
* **Claude Code がセッションを代わりに起動している**: [バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)、分割ペインの[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)のチームメイト、[Remote Control](https://code.claude.com/docs/ja/remote-control.md) サーバーが作成するセッションは、変数なしで起動します。自分のシェルから `claude` を起動してください
* **管理設定を読み取れない**: Claude Code が[管理設定](https://code.claude.com/docs/ja/managed-settings.md)のソースを正常に読み取れていません。サーバー管理設定の読み込みが失敗し続ける場合は、[Remote managed settings failed to load](https://code.claude.com/docs/ja/errors.md#remote-managed-settings-failed-to-load) を参照してください。レジストリのクエリ以外の失敗については、そのソースの管理者に修正を依頼してください
* **Windows レジストリにクエリできない**: Windows と WSL では、[WSL が設定にレジストリを使用しない](https://code.claude.com/docs/ja/settings-reference.md#wslinheritswindowssettings)場合でも、この変数にはレジストリからの応答が必要です。WSL2 カーネル上のコンテナ内、または Windows が英語でないか interop がオフである WSL では、クエリがセッション全体を通じて失敗する可能性があります。interop がオフの場合はオンにしてください。それ以外の場合は、それらの削除を自分で実行してください

### PowerShell の Remove-Item

[PowerShell ツール](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool)を有効にすると、Claude Code は `Remove-Item` と `cmd` ビルトイン `rd`、`rmdir`、`del`、`erase` に独自のチェックを与えます。これは `rm` 重要なパスリストとは別です。`Remove-Item` の場合、結果はターゲットに依存し、最初にマッチするケースが適用されます。

* **システムパス**。ファイルシステムルートとそのトップレベルディレクトリ、ドライブルートとそのトップレベルディレクトリ、およびホームディレクトリ。Claude Code はすべてのモードでコマンドを拒否し、承認を求めません。
* **ワイルドカード**。裸の `*`、または `/*` または `\*` で終わるターゲット（`$dir/*` のようなシェル変数の下のグロブを含む）。Claude Code は [分類器](#eliminate-prompts-with-auto-mode) がそれを見る前に、すべてのモードでコマンドを拒否し、承認を求めません。
* **作業ディレクトリまたはその親の 1 つ（`-Recurse` 付き）**。Claude Code はコマンドを承認が必要な他のコマンドと同じように扱うため、承認を求めるモードでは承認を求め、`auto` モードでは分類器に送信し、`dontAsk` モードでは拒否します。`bypassPermissions` モードはこのチェックをスキップします。

システムパスのケースは、Claude が `cmd /c rd /s /q C:\Users` のように `cmd` を通じて実行する場合、`rd`、`rmdir`、`del`、`erase` にも適用されます。デフォルトでは、Claude Code はすべてのモードでそのようなコマンドを拒否し、承認を求めません。この `cmd` チェックには Claude Code v2.1.283 以降が必要です。

`cmd` ターゲットを判定する場合、Claude Code はリテラルテキストに続く PowerShell 変数を空として扱います。これにより `cmd /c rd /s /q "C:\$name"` は `C:\` の削除となるため、これも拒否されます。末尾のワイルドカードはそれが空にするフォルダとしてカウントされるため、`cmd /c del /q C:\*` は拒否され、プロジェクト内の `cmd /c del /q dist\*` は拒否されません。

`cmd` チェックをオフにするには、Claude Code を起動する環境で [`CLAUDE_CODE_DISABLE_POWERSHELL_CMD_RM_DENY=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定します。Claude Code はこの変数を設定ファイルの `env` ブロック内では無視します。システムパス上の `Remove-Item` はどちらの場合でも拒否されたままです。

## 関連項目

* [権限](https://code.claude.com/docs/ja/permissions.md)：allow、ask、deny ルール。管理ポリシー
* [auto モードの設定](https://code.claude.com/docs/ja/auto-mode-config.md)：分類器に組織が信頼するインフラストラクチャを伝える
* [フック](https://code.claude.com/docs/ja/hooks.md)：`PreToolUse` および `PermissionRequest` フック経由のカスタム権限ロジック
* [セキュリティ](https://code.claude.com/docs/ja/security.md)：セキュリティ保護とベストプラクティス
* [サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)：Bash コマンドのファイルシステムとネットワーク隔離
* [非対話モード](https://code.claude.com/docs/ja/headless.md)：`-p` フラグで Claude Code を実行
