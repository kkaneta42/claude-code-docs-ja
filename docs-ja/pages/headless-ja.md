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

# Claude Code をプログラムで実行する

> Agent SDK を使用して、CLI、Python、または TypeScript からプログラムで Claude Code を実行します。

[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) は、Claude Code を支える同じツール、エージェントループ、およびコンテキスト管理を提供します。スクリプトと CI/CD 用の CLI として、または完全なプログラムによる制御のための [Python](https://code.claude.com/docs/ja/agent-sdk/python.md) および [TypeScript](https://code.claude.com/docs/ja/agent-sdk/typescript.md) パッケージとして利用できます。

Claude Code を非対話型モードで実行するには、プロンプトと任意の [CLI オプション](https://code.claude.com/docs/ja/cli-reference.md) を指定して `-p` を渡します。

```bash theme={null}
claude -p "Find and fix the bug in auth.py" --allowedTools "Read,Edit,Bash"
```

このページでは、CLI（`claude -p`）経由で Agent SDK を使用することについて説明しています。構造化された出力、ツール承認コールバック、およびネイティブメッセージオブジェクトを備えた Python および TypeScript SDK パッケージについては、[完全な Agent SDK ドキュメント](https://code.claude.com/docs/ja/agent-sdk/overview.md) を参照してください。

## 基本的な使用方法

任意の `claude` コマンドに `-p` （または `--print` ）フラグを追加して、非対話的に実行します。すべての [CLI オプション](https://code.claude.com/docs/ja/cli-reference.md) が `-p` と組み合わせられるわけではありません。Claude Code は `--bg` を拒否し、タスク説明付きの `--cloud` を拒否します。競合を示すエラーが表示されます。セッション ID 付きの `--cloud` と `-p` は代わりに [そのクラウドセッションにメッセージをキューイングして終了します](https://code.claude.com/docs/ja/claude-code-on-the-web.md#send-follow-ups-from-the-cli)。`-p` と組み合わせることが多いオプションには以下が含まれます。

* `--continue` は [会話を続行する](#continue-conversations) ため
* `--allowedTools` は [ツールを自動承認する](#auto-approve-tools) ため
* `--output-format` は [構造化された出力を取得する](#get-structured-output) ため

この例は、コードベースについて Claude に質問し、応答を出力します。

```bash theme={null}
claude -p "What does the auth module do?"
```

Claude Code は成功時にコード 0 で終了し、実行が失敗した場合は 0 以外のコードで終了します。無効なフラグを渡すと、Claude Code は実行開始前にエラーを stderr に報告します。認証の欠落など、実行内で発生する一部の障害は、stdout に結果として出力されます。

### bare モードで高速に開始する

`--bare` を追加すると、フック、スキル、カスタムコマンド、[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)、MCP サーバー、自動メモリ、CLAUDE.md の自動検出がスキップされ、起動時間を短縮できます。これを指定しない場合、`claude -p` はインタラクティブセッションと同様にこれらを検出して読み込みます。これには作業ディレクトリまたは `~/.claude` で設定されたものもすべて含まれます。

bare モードでも、Claude Code は設定ファイルとその [権限ルール](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder) を読み込みますが、`~/.claude/settings.json` のフックやプロジェクトの `.mcp.json` の MCP サーバーは実行されません。`--add-dir` で指定するディレクトリは特殊なケースです。bare モードはその `.claude/skills/` フォルダからスキルを読み込みますが、その `.claude/commands/` と `.claude/agents/` フォルダは引き続きスキップします。[追加ディレクトリからのスキル](https://code.claude.com/docs/ja/skills.md#skills-from-additional-directories) は、何が読み込まれ、何が読み込まれないかについて説明しています。

> [!WARNING]
>
> `--bare` を省略すると、`claude -p` は、一度も信頼したことのないフォルダであっても、プロジェクトの `.claude/settings.json` のフックを実行し、その `.mcp.json` の MCP サーバーに接続します。ワークスペース信頼ダイアログもサーバーごとの承認プロンプトも表示されません。`-p` セッションでリポジトリが実行できるものを制限するには、[フォルダを信頼する前に実行されるもの](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder) を参照してください。

この例は、bare モードで 1 回限りの要約タスクを実行し、Read ツールを事前承認して、権限プロンプトなしで呼び出しが完了するようにします。bare モードはサブスクリプションログインを使用しないため、実行前に `ANTHROPIC_API_KEY` を設定してください。

```bash theme={null}
claude --bare -p "Summarize README.md" --allowedTools "Read"
```

bare モードで Anthropic API を使用するには、[Claude Console](https://platform.claude.com) で作成したキーを環境の `ANTHROPIC_API_KEY` に設定するか、`--settings` JSON で `apiKeyHelper` を指定します。このモードでは、Claude Code は claude.ai のログイン、Console のログイン、[`CLAUDE_CODE_OAUTH_TOKEN`](https://code.claude.com/docs/ja/authentication#generate-a-long-lived-token) 変数のいずれも使用しません。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry は、通常どおり独自のプロバイダー認証情報を読み込み続けます。

bare モードでは、Claude は Bash、ファイル読み取り、ファイル編集のツールにアクセスできます。必要なコンテキストはフラグで渡します：

| 読み込むもの | 使用 |
| - | - |
| システムプロンプト追加 | `--append-system-prompt`、`--append-system-prompt-file` |
| 設定 | `--settings <file-or-json>` |
| MCP サーバー | `--mcp-config <file-or-json>` |
| [カスタムエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-the-subagent-scope) | `--agents <file-or-json>` |
| プラグイン | `--plugin-dir <path>`、`--plugin-url <url>` |

bare モードでは、`--settings` で渡したフックや、フラグで読み込んだプラグインの [`hooks/hooks.json`](https://code.claude.com/docs/ja/plugins/components#hooks) または [`hooks` マニフェストキー](https://code.claude.com/docs/ja/plugins/manifest-reference#hooks) にあるフックも引き続き実行されません。[Agent SDK のフックコールバック](https://code.claude.com/docs/ja/agent-sdk/hooks.md) も実行されません。これらのフックが必要な実行には bare モードを使用しないでください。

bare モードでは、セッションの実行中に行われる処理も制限されます。

* **MCP サーバー**: コマンドラインで指定されたサーバー（例えば `--mcp-config` で指定したもの）のみが接続されます。対話型セッションでは、`--ide` を渡さない限り、Claude Code は IDE への自動接続もスキップします。
* **システムリマインダー**: Claude はプロンプトとツールの結果を受け取りますが、Claude Code が通常それらと一緒に追加する [システムリマインダー](https://code.claude.com/docs/ja/glossary.md#system-reminder) は含まれません。例えば、以前に編集したファイルがディスク上で変更されても Claude には通知されず、`--add-dir` フォルダのスキルを含む利用可能なスキルの一覧も Claude には渡されません。
* **バックグラウンドタスク**: Claude はバックグラウンドコマンドやバックグラウンドサブエージェントを実行できず、[`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/ja/env-vars) によってオフになるその他の機能もオフになります。[タイムアウト](https://code.claude.com/docs/ja/tools-reference.md#timeout-and-output-limits) に達したコマンドは、[バックグラウンドに移行する](https://code.claude.com/docs/ja/tools-reference.md#background-commands) 代わりに停止します。

v2.1.286 より前は、これらの制限は部分的にしか適用されていませんでした。対話型の `--bare` セッションは通常のセッションと同じ MCP サーバーに接続し、すべての `--bare` セッションがシステムリマインダーを送信し、バックグラウンドタスクも引き続き利用可能でした。

> [!NOTE]
>
> `--bare` は、フックを必要としないスクリプトおよび SDK からの呼び出しに推奨されるモードであり、将来のリリースで `-p` のデフォルトになる予定です。

### 終了時のバックグラウンドタスク

Claude がターンを終え、stdin が閉じられた後も、`claude -p` の実行は Claude が開始したバックグラウンド作業を待つために開いたままになることがあります。

デフォルトでは、Claude Code は Claude の直近のターンから 10 分後にバックグラウンド作業を停止し、その作業の部分的な結果を破棄します。[自己ペースの `/loop` ウェイクアップ](https://code.claude.com/docs/ja/scheduled-tasks#let-claude-choose-the-interval) が保留中の間、またはメイン会話からの [バックグラウンドコマンド](https://code.claude.com/docs/ja/tools-reference.md#background-commands) が実行中の間は、作業はこの 10 分の上限を超えて続行できます。上限を変更するには、[`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`](https://code.claude.com/docs/ja/env-vars) をミリ秒単位で設定するか、上限をなくす場合は `0` に設定します。

実行は、バックグラウンドコマンド、サブエージェントとワークフロー、Monitor ウォッチ、保留中の `/loop` ウェイクアップなどのバックグラウンド作業を待機します。

* **[バックグラウンドコマンド](https://code.claude.com/docs/ja/tools-reference.md#background-commands)**: メイン会話が開始したコマンド（例えば開発サーバーやウォッチビルド）の場合、実行はコマンドが終了するか [時間制限](https://code.claude.com/docs/ja/tools-reference.md#time-limit-for-background-commands) に達するまで待機します。その後、Claude はその結果を受けてもう 1 ターン実行します。コマンドの実行中は、10 分の上限によって待機が終了することはありません。
* **バックグラウンドの [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md) とワークフロー**: 実行は、それぞれが完了するか、10 分の上限によって待機が終了するまで開いたままになります。
* **[Monitor](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool) ウォッチ**: 実行は、ウォッチがタイムアウトするか 10 分の上限が待機を終了するか、どちらか先に来た方まで待機します。待機中、Claude はウォッチが報告することに応答し続けます。デフォルトでは、ウォッチは Claude が開始してから 5 分後にタイムアウトします。
* **保留中のウェイクアップ**: デフォルトの `--input-format text` を使用している場合、Claude Code は Claude がスケジュールした各 [自己ペースの `/loop` ウェイクアップ](https://code.claude.com/docs/ja/scheduled-tasks#let-claude-choose-the-interval) を待機します。ウェイクアップは、10 分の上限を超えても [ループが終了する](https://code.claude.com/docs/ja/scheduled-tasks.md#stop-a-loop) まで続きます。ウェイクアップが保留中の間にその他のバックグラウンド作業に上限を設けるには、`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` を明示的に設定します（例えば 10 分にする場合は `600000`）。

stderr がターミナルで、実行が 5 秒間待機した場合、Claude Code は `Waiting for background work to finish` で始まり、待機中の作業を示す行を stderr に出力します。[`json` または `stream-json` 出力](#get-structured-output) では、この行は stdout がターミナルでない場合にのみ出力されるため、スクリプトが読み取る JSON にこの行が含まれることはありません。

バックグラウンド作業は、完了またはタイムアウトする前に停止することがあります。例えば次のような場合です。

* **閉じられた stdout**: プログラムが `--input-format stream-json` フラグを渡し、stdin と stdout の両方を閉じた場合、バックグラウンドコマンドと Monitor ウォッチが停止し、stderr に `Nothing reads the output any more` が出力されることがあります。これらを完了させるには、実行が終了するまで stdout を読み取り続けてください。
* **予算の上限**: [`--max-budget-usd`](https://code.claude.com/docs/ja/cli-reference#cli-flags) の上限を設定し、実行がその上限に達した場合、Claude Code は待機せずに残りのバックグラウンド作業を停止します。

#### バックグラウンド作業が別のターンを開始したときに回答を読み取る

バックグラウンド作業によって別のターンが開始された場合、`json` 出力の `result` フィールドには最後のターンのテキストのみが含まれます。Claude Code v2.1.353 以降では、`earlier_results` 配列に、それより前のターンでの Claude の回答が文字列として古い順に列挙されます。Claude Code がこの配列を含めるのは、Claude がそれより前のターンで回答した場合のみです。

このコマンドは [jq](https://jqlang.org/) を使用して、それより前の回答を出力し、続いて最後のターンのテキストを出力します。

```bash theme={null}
claude -p "Run the test suite in the background and report the result" \
  --allowedTools "Bash" \
  --output-format json \
  | jq -r '.earlier_results[]?, .result'
```

デフォルトの `text` 出力では、Claude Code は各ターンの結果を出力します。v2.1.295 より前は、最後のターンの結果のみを出力していました。

#### `claude -p` がサブエージェントの待機を停止したかどうかを確認する

`claude -p` の実行がコード 0 で終了したものの、その回答にバックグラウンドサブエージェントの作業が含まれていない場合は、stderr に `Background tasks still running` で始まる行がないか確認してください。この行は、Claude Code が [バックグラウンド作業の待機に関する 10 分の上限](#background-tasks-at-exit) に達し、その行に示された作業を停止したことを意味します。

実行をより長く待機させるには、環境変数 [`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`](https://code.claude.com/docs/ja/env-vars) の値を引き上げます。例えば 30 分にする場合は `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=1800000 claude -p "<prompt>"` とします。

#### 長時間実行されるサブエージェントのコマンドにより多くの時間を与える

サブエージェントの長時間実行コマンドがタイムアウト時に [バックグラウンドに移行する](https://code.claude.com/docs/ja/tools-reference.md#foreground-commands-that-move-to-the-background) と、`claude -p` の実行はコマンドが完了する前にコード 0 で終了することがあります。

デフォルトのタイムアウトをコマンドの実行時間より長くするには、[`BASH_DEFAULT_TIMEOUT_MS`](https://code.claude.com/docs/ja/env-vars) を設定します。例えば 5 分にする場合は `BASH_DEFAULT_TIMEOUT_MS=300000 claude -p "<prompt>"` とします。10 分を超えるバックグラウンドサブエージェントのコマンドの場合は、[10 分の上限](#background-tasks-at-exit) も引き上げてください。

#### 非対話型の実行が終了したときの MCP の作業

`claude -p` の実行は、バックグラウンドの MCP の作業を待機しません。

* **[MCP タスク](https://code.claude.com/docs/ja/mcp.md#mcp-tasks-that-run-on-the-server)**: リモートサーバー上ではジョブが続行されます。再度追跡するには、1 回限りの `claude -p "<prompt>"` 実行としてではなく、[そのセッションを再開](https://code.claude.com/docs/ja/mcp.md#exit-clear-or-resume-while-an-mcp-task-runs) してください。
* **[自動バックグラウンド化](https://code.claude.com/docs/ja/mcp.md#automatic-backgrounding-of-long-tool-calls) によって移行された MCP 呼び出し**: 呼び出しの結果は失われます。

### SIGTERM で実行を停止する

`claude -p` 実行を SIGTERM で停止した場合（例えば、`kill` またはプロセススーパーバイザーから）、Claude Code はコード 143 で終了します。Claude Code は進行中のターンを未完了のままにし、そのための結果を記録しません。ターンを終了するには、SIGINT を送信するか、Agent SDK の `interrupt()` を呼び出してから、プロセスを停止します。

SIGTERM では、Claude Code はまだ実行中の Bash コマンドのプロセスツリーを終了します。Claude Code は [`SessionEnd` フック](https://code.claude.com/docs/ja/hooks#sessionend) を実行して終了します。終了中、Claude Code は新しいツール呼び出しを開始せず、新しいモデルリクエストを送信せず、`SessionEnd` 以外のフックを実行しません。シグナルを受け取ったときに実行がコマンドの途中にあった場合、または権限プロンプトへの回答を待機していた場合、Claude Code はそのステップを次のように処理します。

* **コマンドを実行中**: Claude Code はコマンドをセッションで強制終了として記録します。
* **権限プロンプトへの回答を待機中**: SIGTERM をプロセスに送信した場合、Claude Code はプロンプトを未回答のままにします。プログラムが Agent SDK を通じてセッションを閉じた場合、SDK はシグナルを送信する前に Claude Code の入力を終了し、Claude Code は入力が終了するとすぐにプロンプトをキャンセルします。

[セッションを再開](#continue-conversations) すると、Claude Code は中断されたターンをそのままにし、次のプロンプトが会話を駆動します。再開時に Claude Code が中断されたターンを続行するようにするには、[`CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1`](https://code.claude.com/docs/ja/env-vars) を設定します。

### 作業ディレクトリが削除された場合

`claude -p` または Agent SDK セッションの作業ディレクトリがセッション中に削除された場合、セッションは実行を続けます。ディレクトリが見つからない間にターンが開始されると、Claude Code は `stream-json` 出力で [警告メッセージ](https://code.claude.com/docs/ja/agent-sdk/typescript.md#sdkinformationalmessage) を発行し、ディレクトリが再度存在するまでシェルコマンドは失敗します。

### サンドボックス化されたコマンドが認証情報を見つけられない場合

[Bash サンドボックス](https://code.claude.com/docs/ja/sandboxing.md) をオンにしていると、`aws` や SSH 署名付きの `git commit` などのコマンドが `claude -p` の実行で失敗することがあります。Claude Code v2.1.341 以降では、サンドボックスは [一般的な認証情報の場所をデフォルトで非表示にします](https://code.claude.com/docs/ja/sandbox-reference.md#credentials-hidden-by-default)。[サンドボックス外でのコマンドの再試行](https://code.claude.com/docs/ja/sandbox-setup.md#the-unsandboxed-retry-escape-hatch) に承認が必要で、承認する人が誰もいない場合、再試行は拒否されます。

コマンドが認証情報にアクセスできるようにするには、スクリプトを実行するマシンで [コマンドがログインしていないと表示する場合](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#a-command-says-you-arent-logged-in) の手順に従ってください。

## 例

これらの例は、一般的な CLI パターンを紹介しています。`auth.py` や `build-error.txt` などのファイルを指定するコマンドの場合は、自分のプロジェクトのファイルに置き換えてください。CI やその他のスクリプト環境では、[`--bare`](#start-faster-with-bare-mode) を追加して、Claude Code がフック、自動メモリ、または `CLAUDE.md` を読み込まずに起動するようにしてください。

### Claude にデータをパイプする

非対話モードは stdin を読み込むため、データをパイプで渡し、応答をリダイレクトできます。

この例は、ビルドログを Claude にパイプして、説明をファイルに書き込みます。

```bash theme={null}
cat build-error.txt | claude -p 'concisely explain the root cause of this build error' > output.txt
```

`--output-format json` を使用すると、応答ペイロードに `total_cost_usd` とモデルごとのコスト内訳が含まれるため、スクリプトの呼び出し元は [使用状況ダッシュボード](https://code.claude.com/docs/ja/costs.md) を参照せずに支出を追跡できます。`--continue` または `--resume` で以前の会話を続ける場合、実行は[以前の実行の支出を含めた](https://code.claude.com/docs/ja/agent-sdk/cost-tracking.md#accumulate-costs-across-multiple-calls)会話全体の合計を報告します。どちらの数値も[クライアント側の推定値](https://code.claude.com/docs/ja/agent-sdk/cost-tracking.md)であり、実際の請求額と異なる場合があります。

> [!NOTE]
>
> パイプされた stdin は 10MB に制限されています。制限を超えた場合、Claude Code は明確なエラーを表示して終了し、ゼロ以外のステータスを返します。より大きな入力を処理するには、コンテンツをファイルに書き込み、パイプする代わりにプロンプトでファイルパスを参照してください。

Claude Code が stdin を読み込めない場合（例えば、Claude Code を起動したプロセスが自分側の接続を切断した場合）、Claude Code は stderr に警告を出力し、コマンドラインから渡されたプロンプトで続行します。

### ビルドスクリプトに Claude を追加する

非対話呼び出しをスクリプトでラップして、Claude をプロジェクト固有のリンターまたはレビュアーとして使用できます。

この `package.json` スクリプトは `main` に対する差分を Claude にパイプし、タイプミスを報告するよう指示します。差分をパイプすることで、Claude はそれを読むための Bash 権限を必要とせず、エスケープされたダブルクォートによってスクリプトを Windows でも使用できます。

```json theme={null}
{
  "scripts": {
    "lint:claude": "git diff main | claude -p \"you are a typo linter. for each typo in this diff, report filename:line on one line and the issue on the next. return nothing else.\""
  }
}
```

`npm run lint:claude` で実行します。

### 構造化された出力を取得する

`--output-format` を使用して、応答の返され方を制御します。

* `text`（デフォルト）：プレーンテキスト出力
* `json`：結果、セッション ID、メタデータを含む構造化 JSON
* `stream-json`：リアルタイムストリーミング用の改行区切り JSON

この例は、プロジェクト概要をセッションメタデータ付きの JSON で返し、テキスト結果は `result` フィールドに入ります。

```bash theme={null}
claude -p "Summarize this project" --output-format json
```

エラーを Claude の回答として扱わないように、`result` フィールドを使用する前に `is_error` フィールドを確認してください。サインインの失敗やレート制限などの [API エラー](https://code.claude.com/docs/ja/agent-sdk/agent-loop.md#handle-the-result)によって実行が終了した場合、`is_error` は `true` になります。その場合でも `subtype` フィールドは `"success"` のままです。

[バックグラウンド作業](#background-tasks-at-exit)が別のターンを開始した場合、`result` フィールドには短いフォローアップが含まれることがあります。Claude Code v2.1.353 以降では、Claude の以前の回答は [`earlier_results`](#read-answers-when-background-work-starts-another-turn) 配列で確認してください。

特定のスキーマに準拠した出力を取得するには、`--output-format json` を `--json-schema` と [JSON Schema](https://json-schema.org/) 定義と共に使用します。応答には、リクエストに関するメタデータ（セッション ID、使用状況など）が含まれ、構造化出力は `structured_output` フィールドに入ります。

この例は、関数名を抽出して文字列の配列として返します。

```bash theme={null}
claude -p "Extract the main function names from auth.py" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}'
```

値が有効な JSON Schema でない場合、`claude` は `Error: --json-schema is not a valid JSON Schema` とそれに続くバリデータの診断を出力して終了します。Claude Code は `format` キーワード（例：`"format": "email"`）を使用するスキーマを受け入れますが、`format` を注釈として扱い、強制はしません。

Claude がリクエストを断った場合など、有効な構造化出力なしで実行が終了した場合、応答には `structured_output` フィールドが含まれません。スクリプトで `structured_output` を使用する前に、このフィールドが存在することを確認してください。

> [!TIP]
>
> [jq](https://jqlang.org/) などのツールを使用して応答を解析し、特定のフィールドを抽出します。
>
> ```bash theme={null}
> # テキスト結果を抽出する
> claude -p "Summarize this project" --output-format json | jq -r '.result'
>
> # 構造化出力を抽出する
> claude -p "Extract function names from auth.py" \
>   --output-format json \
>   --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}' \
>   | jq '.structured_output'
> ```

### 応答をストリーミングする

`--output-format stream-json` を `--verbose` および `--include-partial-messages` と共に使用すると、生成されたトークンを順次受け取れます。各行は、イベントを表す JSON オブジェクトです。

```bash theme={null}
claude -p "Explain recursion" --output-format stream-json --verbose --include-partial-messages
```

各 [`result` メッセージ](https://code.claude.com/docs/ja/agent-sdk/typescript#sdkresultmessage)は `type` で見つけてください。タスク通知などのメッセージが結果の後に続き、別のターンを開始する場合があるためです。成功した `result` メッセージには、最終応答テキスト（ある場合）、累積のコスト合計、セッションメタデータが含まれます。

プログラムがストリームをゆっくり読む場合、Claude Code は終了する前に、キューに入った出力が排出されるまで最大 30 秒待機します。

次の例は [jq](https://jqlang.org/) を使用してテキストデルタをフィルタリングし、ストリーミングテキストのみを表示します。`-r` フラグは生の文字列（引用符なし）を出力し、`-j` は改行なしで結合するため、トークンが途切れなくストリーミングされます。

```bash theme={null}
claude -p "Write a poem" --output-format stream-json --verbose --include-partial-messages | \
  jq -rj 'select(.type == "stream_event" and .event.delta.type? == "text_delta") | .event.delta.text'
```

コールバックとメッセージオブジェクトを使用したプログラムによるストリーミングについては、Agent SDK ドキュメントの[リアルタイムで応答をストリーミングする](https://code.claude.com/docs/ja/agent-sdk/streaming-output.md)を参照してください。

#### サブエージェントのメッセージを追跡する

[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)からのメッセージと、[サブエージェントで実行される](https://code.claude.com/docs/ja/skills.md#run-skills-in-a-subagent)スキルからのメッセージは、ストリームに `assistant` および `user` メッセージとして表示されます。その `parent_tool_use_id` フィールドは、各メッセージがどの実行に属するかを示します。メインの会話からのメッセージは、このフィールドに `null` を持ちます。

フォークされたスキル、または[フォーク](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)以外の[フォアグラウンド](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)サブエージェントからの最初のメッセージは、サブエージェントのプロンプトまたはスキルのコンテンツを含む `user` メッセージです。その最初のメッセージの後、Claude Code は以下を発行します。

* **デフォルト**：その実行の `tool_use` および `tool_result` ブロック。
* **[`--forward-subagent-text`](https://code.claude.com/docs/ja/cli-reference#cli-flags) または [`CLAUDE_CODE_FORWARD_SUBAGENT_TEXT`](https://code.claude.com/docs/ja/env-vars) を使用した場合**：その実行のテキストブロックと思考ブロックも発行されるため、各実行のトランスクリプトを再構築できます。

いずれかのオプションを有効にすると、Claude Code は[あらゆるネストの深さのサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#let-subagents-spawn-their-own-subagents)からのメッセージを、Agent ツールで生成されたものかフォークされたスキルとして開始されたものかに関わらず転送します。`parent_tool_use_id` では、ネストされたサブエージェントのメッセージはそれを開始した Agent または Skill ツール呼び出しの ID を持つため、これらの ID をたどることで完全なネストツリーを再構築できます。

Claude がツール呼び出しで開始した実行は、そのツール呼び出しの ID を持ちます。`/<skill-name>` をプロンプトとして渡して開始したフォークされたスキルにはツール呼び出しがないため、そのメッセージは代わりに `forked-command-` で始まる値を持ち、スキルの完了後に届きます。

次の表は、実行の開始方法ごとに、`parent_tool_use_id` の値とメッセージが届くタイミングを示します。

| 実行の開始方法 | `parent_tool_use_id` | メッセージが届くタイミング |
| :- | :- | :- |
| Claude がメインの会話から Agent ツールを呼び出す | その Agent `tool_use` ブロックの ID | サブエージェントの作業中 |
| Claude がメインの会話からフォークされたスキルの Skill ツールを呼び出す | その Skill `tool_use` ブロックの ID | フォークされたスキルの作業中 |
| `/<skill-name>` をプロンプトとして渡す | `forked-command-` で始まる値 | フォークされたスキルの完了後に、まとめて順番に |

プロンプトから開始したフォークされたスキルについては、`parent_tool_use_id` を `forked-command-` プレフィックスで照合してください。プレフィックスの後に続く名前は、入力した名前と異なる場合があるためです。

これらのメッセージの一部がストリームに含まれていない場合は、Claude Code のバージョンを次の最小要件と照らし合わせて確認してください。

* **Claude がメインの会話から Skill ツールで開始するフォークされたスキル**：`tool_use` および `tool_result` ブロックには v2.1.86 以降、最初の `user` メッセージとテキストブロックおよび思考ブロックには v2.1.265 以降
* **フォークされたスキルが生成するサブエージェントのメッセージ、およびサブエージェントや別のフォークされたスキルの中で開始されたフォークされたスキルのメッセージ**：v2.1.275 以降
* **`/<skill-name>` をプロンプトとして渡して開始したフォークされたスキルのメッセージ**：v2.1.287 以降

#### API の再試行を処理する

API リクエストが再試行可能なエラーで失敗すると、Claude Code は再試行する前に `system/api_retry` イベントを発行します。v2.1.246 以降では、`401` または `403` によって [`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) の認証情報が拒否された場合、Claude Code は最初の 2 回の再試行をイベントなしで静かに行い、3 回目の連続した再試行以降は通常どおりイベントを発行します。静かな再試行も `attempt` にカウントされます。このイベントを使用して、独自のインターフェースで再試行の進行状況を表示できます。

| フィールド | 型 | 説明 |
| - | - | - |
| `type` | `"system"` | メッセージタイプ |
| `subtype` | `"api_retry"` | これを再試行イベントとして識別 |
| `attempt` | integer | 現在の試行番号（1 から開始） |
| `max_retries` | integer | この失敗の原因に対して許可される再試行の合計 |
| `retry_delay_ms` | integer | 次の試行までのミリ秒 |
| `error_status` | integer または null | 失敗した試行の HTTP ステータスコード、または試行が API から HTTP レスポンスを受け取らなかった場合は `null` |
| `no_response` | object、省略可 | 失敗した試行が[時間内にレスポンスヘッダーを受け取らなかった](https://code.claude.com/docs/ja/errors.md#no-response-from-api)場合にのみ存在します。`waited_ms` はその試行が待機した時間で、`retry_wait_ms` は再試行が待機する時間です。Claude Code v2.1.261 以降が必要です |
| `usage_limit` | object、省略可 | [`CLAUDE_CODE_RETRY_WATCHDOG`](https://code.claude.com/docs/ja/errors#tune-retry-behavior) が設定されていて、再試行が[使用制限](https://code.claude.com/docs/ja/errors.md#youve-hit-your-session-limit)のリセットを待機している間にのみ存在します。`resets_at` は Unix 秒単位のリセット時刻です。省略可能な `rate_limit_type` は、`seven_day` などの制限の名前を示します。Claude Code v2.1.348 以降が必要です |
| `error` | string | エラーカテゴリ：`authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`rate_limit`、`overloaded`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error`、または `unknown` |
| `uuid` | string | 一意のイベント識別子 |
| `session_id` | string | イベントが属するセッション |

#### セッションメタデータを読む

`system/init` イベントは、モデル、ツール、MCP サーバー、読み込まれたプラグインを含むセッションメタデータを報告します。起動時のイベントが先行しない限り、ストリームの最初のイベントです。

* `plugin_install` イベント（[`CLAUDE_CODE_SYNC_PLUGIN_INSTALL`](https://code.claude.com/docs/ja/env-vars) が設定されている場合）。
* [`hook_started`、`hook_progress`、および `hook_response` イベント](https://code.claude.com/docs/ja/agent-sdk/typescript#sdkhookstartedmessage)（設定された [`SessionStart`](https://code.claude.com/docs/ja/hooks#sessionstart) または [`Setup`](https://code.claude.com/docs/ja/hooks#setup) フックが実行されている間）。これらはフックが生成するたびにストリーミングされます。

このイベントには、この Claude Code バージョンが実装しているプロトコル動作を示す文字列の optional な `capabilities` 配列も含まれます（例：`interrupt_receipt_v1` や `interrupt_cancel_queued_v1`）。バージョン文字列を比較する代わりにこれを確認して機能を検出し、認識しない値は無視してください。機能の一覧については [`SDKSystemMessage`](https://code.claude.com/docs/ja/agent-sdk/typescript#sdksystemmessage) を参照してください。

#### プラグインまたは MCP サーバーが読み込まれない場合に CI を失敗させる

`system/init` イベントのプラグインフィールドを使用して、読み込まれなかったプラグインを検出します。

| フィールド | 型 | 説明 |
| - | - | - |
| `plugins` | array | 正常に読み込まれたプラグイン（各々 `name` と `path` を含む） |
| `plugin_errors` | array | プラグイン読み込み時のエラー（各々 `plugin`、`type`、`message` を含む）。満たされていない依存関係のバージョンや、`--plugin-dir` の読み込み失敗（パスが存在しない、アーカイブが無効など）を含みます。エラーがない場合、キーは省略されます |

`--plugin-dir` のディレクトリまたはアーカイブ自体の読み込みに失敗した場合、その `plugin_errors` エントリには解決された絶対パスが `path` として含まれます。複数の `--plugin-dir` 値のうちどれが失敗したかを判断するために使用します。`path` フィールドには Claude Code v2.1.283 以降が必要です。

MCP サーバーのフィールドも同じ方法で使用します。`-p` で [`--mcp-config`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を渡すと、Claude Code は最初のターンを実行する前に、まだ保留中のサーバーを [`MCP_TIMEOUT`](https://code.claude.com/docs/ja/env-vars) の起動タイムアウト（デフォルトは 30 秒）まで待機します。[キャッシュされたツールリスト](https://code.claude.com/docs/ja/agent-sdk/mcp.md#connection-timing)を持つリモートサーバーは待機をスキップし、`system/init` に `pending` と表示されます。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#connection-timing)では、代わりにより短い待機が適用されます。この待機には Claude Code v2.1.221 以降が必要です。

Claude Code は起動時に各 `--mcp-config` エントリを検証し、検証に失敗したエントリ（例えば、`type` のない `url` エントリ）をスキップします。実行は続行されて正常に終了するため、これらのフィールドを確認して、読み込まれなかったサーバーを検出します。

| フィールド | 型 | 説明 |
| - | - | - |
| `mcp_servers` | array | セッション内の MCP サーバー（各々 `name` と `status` を含む） |
| `mcp_server_errors` | array | 設定の検証によってスキップされた `--mcp-config` エントリ（各々 `name`、`type`、`message` を含む）。`type` はスキップカテゴリ（`unknown_type`、`url_missing_type`、`invalid_config`、`reserved_name` など）です。認識しない値は汎用的なスキップとして扱ってください。該当するサーバーは `mcp_servers` に含まれません。エラーがない場合、キーは省略されるため、CI ゲートは配列が空でない場合に失敗させることができます |

ターミナルでコマンドを手動で実行する場合、Claude Code は stderr に起動時の警告（例：`Warning: 1 MCP server skipped due to invalid config:`）も出力し、その後にスキップされた各エントリの理由が続きます。

stderr をリダイレクトする場合、または CI ランナーや SDK ホストなどのプログラムがそれをキャプチャする場合、Claude Code は警告を出力しません。スキップされたエントリは `mcp_server_errors` フィールドでのみ報告されます。

#### プラグインのインストールを追跡する

[`CLAUDE_CODE_SYNC_PLUGIN_INSTALL`](https://code.claude.com/docs/ja/env-vars) が設定されている場合、Claude Code は最初のターンの前にマーケットプレイスのプラグインをインストールしている間、`system/plugin_install` イベントを発行します。これらを使用して、独自の UI にインストールの進行状況を表示します。

| フィールド | 型 | 説明 |
| - | - | - |
| `type` | `"system"` | メッセージタイプ |
| `subtype` | `"plugin_install"` | これをプラグインインストールイベントとして識別 |
| `status` | `"started"`、`"installed"`、`"failed"`、または `"completed"` | `started` と `completed` はインストール全体の開始と終了を示します。`installed` と `failed` は個々のマーケットプレイスについて報告します |
| `name` | string、省略可 | マーケットプレイス名（`installed` と `failed` に存在） |
| `error` | string、省略可 | 失敗メッセージ（`failed` に存在） |
| `uuid` | string | 一意のイベント識別子 |
| `session_id` | string | イベントが属するセッション |

### ツールを自動承認する

`--allowedTools` を使用して、Claude が特定のツールを確認なしで使用できるようにします。`Read` と `Edit` を指定すると、Claude は権限を求めずにファイルを読み取り、編集できます（[ネットワークパス](https://code.claude.com/docs/ja/permissions.md#network-paths)からの読み取りを除く）。`Bash` を指定すると、シェルコマンドについても同様になります。ただし、[auto モード](https://code.claude.com/docs/ja/permission-modes.md#how-auto-mode-evaluates-actions)で開始される実行では、Claude Code は単独の `Bash` エントリを広すぎる許可ルールとして除外し、代わりに auto モードが各コマンドを評価します。この例は、これら 3 つのツールを指定してテストスイートを実行し、失敗を修正します。

```bash theme={null}
claude -p "Run the test suite and fix any failures" \
  --allowedTools "Bash,Read,Edit"
```

指定しなかったツールの呼び出しは、承認が不要であれば実行されます。[Manual モード](https://code.claude.com/docs/ja/permission-modes.md#available-modes)の `claude -p` 実行では、承認が必要な呼び出しは、[`PermissionRequest` フック](https://code.claude.com/docs/ja/hooks#permissionrequest)や [`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags) などによって承認されない限り拒否されます。Claude Code v2.1.302 以降では、[何も権限モードを設定しない](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-non-interactive-run-starts-in)場合、`claude -p` の実行は Manual モードで開始されます。

個別のツールを指定する代わりにセッション全体のベースラインを設定するには、`--permission-mode` で `auto`、`dontAsk`、`acceptEdits` などの[権限モード](https://code.claude.com/docs/ja/permission-modes.md)を渡します。

* **`auto`**：`--permission-mode auto` を渡すと、ユーザーに代わって分類器がほとんどのアクションをレビューします
* **`dontAsk`**：Claude Code は、本来なら確認を求めるすべての呼び出しを拒否します。これは制限された CI 実行に役立ちますが、インストールした [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) がそれらの呼び出しの一部を承認できる場合があります。mod がどの呼び出しを承認できるかを確認するには、[フックで権限を拡張する](https://code.claude.com/docs/ja/permissions.md#precedence-among-rules-hooks-and-mods)を参照してください。

  Manual モードで承認が不要なアクション（作業ディレクトリでのファイル読み取りや[読み取り専用コマンドセット](https://code.claude.com/docs/ja/permissions.md#read-only-commands)など）は引き続き実行されます。`--allowedTools` エントリまたは `permissions.allow` ルールがカバーするアクションも実行されます。`AskUserQuestion`、[組織が `ask` に設定したコネクタツール](https://code.claude.com/docs/ja/mcp#organization-controls-on-connector-tools)、[`requiresUserInteraction`](https://code.claude.com/docs/ja/mcp#require-approval-for-a-specific-tool) とマークされた MCP ツール、および[ネットワークパスからの読み取り](https://code.claude.com/docs/ja/permissions.md#network-paths)は、許可ルールが一致する場合でも拒否されます
* **`acceptEdits`**：Claude は確認なしでファイルを書き込み、Claude Code は `mkdir`、`touch`、`mv`、`cp` などの一般的なファイルシステムコマンドを自動承認します。[どのモードでも自動承認されないアクション](https://code.claude.com/docs/ja/permission-modes.md#actions-no-mode-auto-approves)は引き続き適用されます。読み取り専用コマンドセットを除き、その他のシェルコマンドとネットワークリクエストには引き続き `--allowedTools` エントリまたは `permissions.allow` ルールが必要です。完全なリストについては [`acceptEdits` が自動承認する内容](https://code.claude.com/docs/ja/permission-modes#auto-approve-file-edits-with-acceptedits-mode)を参照してください

この例は `acceptEdits` をベースラインとしてリント修正を適用します。

```bash theme={null}
claude -p "Apply the lint fixes" --permission-mode acceptEdits
```

### 無人実行で権限プロンプトをオフにする

権限プロンプトに答えられる人がいない場合（例えば、スケジュール済みジョブ）は、`--permission-prompts none` を渡します。このフラグが最も重要になるのは、実行に権限ホストがある場合です。権限ホストとは、[`canUseTool` コールバック](https://code.claude.com/docs/ja/agent-sdk/user-input)を持つ Agent SDK アプリ、または [`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags) で渡す MCP ツールです。フラグも [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) 設定もない場合、実行は各権限リクエストに対してそのホストが答えるのを待ちます。

フラグを指定すると、実行はホストに問い合わせず、待機もしません。確認を求めることになるものはすべて、`PermissionRequest` フックが許可しない限り拒否され、Claude には誰もリクエストを承認できないため再試行しないよう伝えられ、実行は続行されます。権限ルール、[`PermissionRequest` フック](https://code.claude.com/docs/ja/hooks#permissionrequest)、および設定した権限モードが引き続き最初にすべての呼び出しを判定し、Claude Code は他の何によっても解決されないリクエストのみを拒否します。

> [!NOTE]
>
> `--permission-prompts none` フラグの効果は 1 回の実行に限られます。以降の実行でも権限プロンプトを待つことになる呼び出しを拒否するには、ユーザー設定または管理設定で [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) を `true` に設定してください。

この例は [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)で無人タスクを実行します。分類器は通常どおり各アクションをレビューし、Claude Code はプロンプトにフォールバックするはずだったものをすべて拒否します。

```bash theme={null}
claude -p "Update the dependency pins and run the tests" --permission-mode auto --permission-prompts none
```

`--permission-prompts none` を使用すると、Claude Code は [`AskUserQuestion`](https://code.claude.com/docs/ja/tools-reference#askuserquestion-tool-behavior) など人の回答を必要とするツールを削除するため、Claude はそれらを呼び出せません。[`Elicitation` フック](https://code.claude.com/docs/ja/hooks#elicitation)が応答しない [MCP エリシテーションリクエスト](https://code.claude.com/docs/ja/mcp.md#respond-to-mcp-elicitation-requests)はキャンセルされます。

`--output-format stream-json` を使用すると、拒否は `permission_denied` システムメッセージとして表示され、最終結果メッセージの `permission_denials` にそれらが一覧表示されます。

> [!NOTE]
>
> `--permission-prompts` フラグには Claude Code v2.1.259 以降が必要です。それより前のバージョンでは、不明なオプションのエラーで拒否されます。

### コミットを作成する

この例は、`--allowedTools` フラグに `git commit` ルールだけを指定して、ステージされた変更をコミットします。Claude は[読み取り専用コマンド](https://code.claude.com/docs/ja/permissions.md#read-only-commands)である `git diff --staged` をルールなしで実行できるためです。

```bash theme={null}
claude -p "Look at my staged changes and create an appropriate commit" \
  --allowedTools "Bash(git commit *)"
```

`--allowedTools` フラグは[権限ルールの構文](https://code.claude.com/docs/ja/settings-reference.md#permission-rule-syntax)を使用します。末尾に ` *` があるため、`Bash(git commit *)` は引数の有無にかかわらず `git commit` に一致します。`*` の前のスペースは重要です。スペースがないと、`Bash(git commit*)` は `git commit-tree` にも一致します。

> [!NOTE]
>
> `-p` モードでは、コマンドのサポート状況が異なります。
>
> * ユーザーが呼び出す[スキル](https://code.claude.com/docs/ja/skills.md)とカスタムコマンドは機能します。実行するには、プロンプトを `/skill-name` で始めます。
> * [MCP サーバーのスキル](https://code.claude.com/docs/ja/mcp.md#requirements-for-skills-from-mcp-servers)はサポートされていません。
> * ターミナルインターフェースでのみ動作する `/login` などの組み込みコマンドは利用できません。
> * `/model`、`/effort`、`/fast`、`/color`、`/rename` は値を引数として受け付け（例：`/model sonnet`）、`/mcp` は引数なしでサーバーステータスのテキスト概要を出力します。これらの形式は各コマンドの[利用可能性に関する注記](https://code.claude.com/docs/ja/commands.md#all-commands)に従います。
> * 設定を変更するには、`/config` に `key=value` を渡します（例：`/config verbose=true`）。
> * `/output-style <style>` は[出力スタイル](https://code.claude.com/docs/ja/output-styles.md)を切り替え、`/output-style` 単体ではそれらを一覧表示します。Claude Code v2.1.269 以降が必要です。

### システムプロンプトをカスタマイズする

`--append-system-prompt` を使用して、Claude Code のデフォルト動作を保持しながら指示を追加します。この例は PR の差分を Claude にパイプし、セキュリティ脆弱性をレビューするよう指示します。シェルスクリプトとして保存します（例：`review.sh`）。

```bash theme={null}
gh pr diff "$1" | claude -p \
  --append-system-prompt "You are a security engineer. Review for vulnerabilities." \
  --output-format json
```

スクリプト内の `"$1"` は、コマンドラインで渡す最初の引数を表します。`bash review.sh 123` を実行すると、シェルは `"$1"` を `123` に置き換えるため、スクリプトは PR 123 の差分を取得します。Claude Code はレビューを JSON として出力し、テキストは `result` フィールドに入ります。

デフォルトのプロンプトを完全に置き換える `--system-prompt` を含むその他のオプションについては、[システムプロンプトフラグ](https://code.claude.com/docs/ja/cli-reference.md#system-prompt-flags)を参照してください。置き換えた場合、実行は [git ステータスのスナップショット](https://code.claude.com/docs/ja/settings-reference.md#includegitinstructions)もない状態で開始されます。

### 会話を続ける

`--continue` を使用して最新の会話を続けるか、`--resume` をセッション ID と共に使用して特定の会話を続けます。Claude Code v2.1.257 以降では、`--continue` を渡すと、Claude Code は終了済みの[バックグラウンドセッション](https://code.claude.com/docs/ja/sessions.md#where-the-session-picker-looks)は開きますが、まだ実行中のものは開きません。この例はレビューを実行してから、フォローアップのプロンプトを送信します。

```bash theme={null}
# 最初のリクエスト
claude -p "Review this codebase for performance issues"

# 最新の会話を続ける
claude -p "Now focus on the database queries" --continue
claude -p "Generate a summary of all issues found" --continue
```

複数の会話を実行している場合は、セッション ID を取得して特定の会話を再開します。

```bash theme={null}
session_id=$(claude -p "Start a review" --output-format json | jq -r '.session_id')
claude -p "Continue that review" --resume "$session_id"
```

2 つのコマンドは異なるディレクトリから実行できます。Claude Code はこのマシン上の任意のプロジェクトから[ID でセッションを検索します](https://code.claude.com/docs/ja/sessions.md#where-the-session-picker-looks)。

セッション ID の代わりに、`--resume` にセッションの `.jsonl` [トランスクリプトファイル](https://code.claude.com/docs/ja/sessions.md#where-transcripts-are-stored)への絶対パスを渡すこともでき、Claude Code はそのファイルに保存されている会話を続けます。

### セッションがコンテキスト圧縮されるタイミングを変更する

自動圧縮ウィンドウを設定していない場合、`claude -p` と Agent SDK のセッションは `auto` を使用します。これは Anthropic がモデルごとに調整するサイズです。現在のモデルでのサイズについては、[1M モデルにおける 400K 付近でのコンテキスト圧縮](https://code.claude.com/docs/ja/model-config.md#compaction-near-400k-on-a-1m-model)を参照してください。`auto` を使用しないようにするには、設定で[自動圧縮ウィンドウを設定](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window)してください。

## 次のステップ

* [Agent SDK クイックスタート](https://code.claude.com/docs/ja/agent-sdk/quickstart.md)：Python または TypeScript で最初のエージェントを構築します
* [CLI リファレンス](https://code.claude.com/docs/ja/cli-reference.md)：すべての CLI フラグとオプション
* [GitHub Actions](https://code.claude.com/docs/ja/github-actions.md)：GitHub ワークフローで Agent SDK を使用します
* [GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md)：GitLab パイプラインで Agent SDK を使用します
