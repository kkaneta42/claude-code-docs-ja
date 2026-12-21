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

# セルフホストされた環境でセッションをカスタマイズする

> セッションごとの認証情報のためのラッパースクリプト、ライフサイクルフック、オンデマンドランナースポーニングを使用して、セルフホストされた環境のセッションをカスタマイズします。

> [!NOTE]
>
> セルフホストされた環境は Team および Enterprise プランでパブリックベータ版です。[Owner](https://code.claude.com/docs/ja/cloud-environments.md#organization-shared-environments) が [**Cloud environments** 管理ページ](https://claude.ai/admin-settings/cloud-environments) で **Allow self-hosted environments** をオンにすることで有効になります。このページは動作するランナーを前提としています。セットアップについては [クイックスタート](https://code.claude.com/docs/ja/self-hosted-environments-quickstart.md) を、フリートレシピについては [本番環境へのデプロイ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md) を参照してください。

[セルフホストされた環境](https://code.claude.com/docs/ja/self-hosted-environments) は、デプロイするランナープロセスによって実行される独自のインフラストラクチャ上で Claude Code [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) を実行します。設定がない場合、そのランナーはセッションのリポジトリをクローンし、Claude Code をスポーンし、クリーンアップします。このページはランナーを操作するプラットフォームエンジニア向けです。デフォルトが適さない場合の拡張ポイント、セッションごとの認証情報プロビジョニングからチェックアウト全体の置き換えまでをカバーしています。ラッパーとフックはランナーホスト上の実行可能ファイルとして実行され、Linux または macOS であり、このページの例は POSIX シェルを想定しています。

このページのいくつかのフック環境変数は `pool` を使用しています（例：`CLAUDE_RUNNER_POOL_ID`）。CLI フラグと環境変数名は `environment` を使用しています（例：`--environment-secret-file`）。

## ラッパースクリプト

各セッションでランナー単体では実行できないセットアップが必要な場合は、ラッパースクリプトを使用します。

* セッション作成者にスコープされた短期認証情報のプロビジョニング
* 環境固有のシークレットのエクスポート
* 言語ツールチェーンの準備
* 子プロセスの周囲へのリソース制限の適用

ランナーは、セッションを開始するたびに（セッションの再開時や再キュー時を含む）、Claude Code バイナリの代わりにラッパーを起動します。ラッパーの最後で `$CLAUDE_RUNNER_CLAUDE_BIN`（ランナー自体のバイナリ）に `exec` することで、シグナルと終了コードが正しく伝播します。

ランナーを起動するときに `--exec-path` または `SELF_HOSTED_RUNNER_EXEC_PATH` をラッパーに指定し、[クイックスタート](https://code.claude.com/docs/ja/self-hosted-environments-quickstart.md#set-up-manually)の説明に従って `<writable-dir>` を置き換えます。

```bash theme={null}
claude self-hosted-runner --environment-secret-file /etc/claude/environment-secret --base-dir '<writable-dir>' --exec-path /etc/claude/session-wrapper.sh
```

ランナーはラッパーの環境に以下を設定します。

| 変数 | 説明 |
| :- | :- |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | セッション JWT。プレフィックス `sk-ant-cc-` が付きます。その `act` クレームはセッション作成者を識別し、作成サーフェスが記録した場合は作成者のメールを含みます。値はスポーン時のトークンです。更新は子プロセスの stdin を介して到着するため、ラッパーは初期値のみを見ます。[セッション ID を検証する](https://code.claude.com/docs/ja/self-hosted-environments-identity.md) を参照してください。[セルフホスト Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) の背後では、ランナーが[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)場合を除き、代わりに[プロキシ経由でのみ機能するトークン](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy)になります。 |
| `CCR_SESSION_ACCOUNT_EMAIL` | セッション作成者のメール。ランナーによってトークンの `act.email` クレームから署名検証なしで事前抽出されます。コミットトレーラーなどのラベリングに適しています。メールが認証情報の発行をゲートする場合、トークンを検証し、代わりにクレームから読み取ります。[セッション作成者にスコープされた認証情報をプロビジョニングする](#provision-credentials-scoped-to-the-session-creator) を参照してください。トークンが作成者メールを含まない場合（例えば、組織のサービス ID が作成するセッション）は設定されません。個人識別情報として扱います。 |
| `CLAUDE_RUNNER_CLIENT_PLATFORM` | セッションを作成したクライアントサーフェス（`web_claude_ai`、`desktop_app`、`ios`、`claude_code_cli`、`scheduled_trigger` など）。Anthropic はセッション作成時に値を 1 回記録するため、ラッパーとすべてのライフサイクルフックは同じ値を見ます。採用分析とラベリングにのみ使用し、認可シグナルとしては使用しないでください。セッションに記録または認識されたサーフェスがない場合は設定されません。Claude Code v2.1.229 以降が必要です。 |
| `CLAUDE_RUNNER_CLAUDE_BIN` | ランナー自体の Claude Code バイナリへの絶対パス。`exec "$CLAUDE_RUNNER_CLAUDE_BIN" "$@"` でラッパーを終了して、インストールパスをハードコードせずにピン留めされたバイナリに制御を渡します。 |
| `CLAUDE_CODE_REMOTE_SESSION_ID` | タグ付き `cse_...` 形式のセッション ID。これは [ライフサイクルフック](#lifecycle-hooks) が `session_...` 形式の `CLAUDE_RUNNER_SESSION_ID` として見るのと同じセッションです。UUID 変数は両方で一致し、`cse_` プレフィックスを `session_` に置き換えるとセッション URL に表示される ID が得られます。 |
| `CLAUDE_CODE_REMOTE_SESSION_UUID` | 正規 UUID 形式の同じセッション ID。UUID をキーとするシステム用です。 |
| `CLAUDE_CODE_REMOTE_SLACK_THREAD_URL` | 1 つの Slack スレッドに属する [Claude Tag](https://claude.com/docs/claude-tag/overview) セッションの場合、そのスレッドへのリンク。他のセッションでは設定されず、スレッドセッションでも設定されない場合があります。 |
| `CLAUDE_CODE_REMOTE_SLACK_THREAD_TS` | 1 つの Slack スレッドに属する Claude Tag セッションの場合、そのスレッドの Slack タイムスタンプ（`1700000000.000100` など）。設定されない場合があり、`CLAUDE_CODE_REMOTE_SLACK_THREAD_URL` が設定されていないときに設定される場合もあるため、各変数を個別に確認してください。 |
| `CLAUDE_CODE_REMOTE_SLACK_CHANNEL_ID` | Claude Tag セッションの場合、セッションが対応する、またはそのスレッドが属する Slack チャンネルまたはダイレクトメッセージの ID（`C0123ABCDE` など）。Slack タイムスタンプは 1 つのチャンネル内のメッセージを識別するため、この ID は `CLAUDE_CODE_REMOTE_SLACK_THREAD_TS` と一緒に記録してください。他のセッションでは設定されず、Claude Tag セッションでも設定されない場合があります。 |
| `CLAUDE_SESSION_INGRESS_TOKEN_FILE` | 現在のセッション JWT を保持する、セッションごとのファイルへの絶対パス。トークン更新全体で最新に保たれます。シェルサブプロセスは、ユーザーがセッションに追加した添付ファイルをダウンロードするときに、その `Authorization` ヘッダーに対して読み取ります。`exec` は変数を自動的に保持します。子プロセスの環境を再構築するラッパーは変数を引き継ぐ必要があります。そうしないと、添付ファイルのダウンロードが静かに停止します。 |
| `CLAUDE_CONFIG_DIR` | セッションごとの Claude 設定ディレクトリ。ランナーが起動時にキャプチャするランナーホストの設定のスナップショットからセッション開始時に書き込まれます。[権限とツール承認](#permissions-and-tool-approval) を参照してください。このディレクトリへの書き込みはこのセッションに分離されます。ディレクトリはセッション終了後、ランナーを [`--remove-session-state`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) で起動しない限り `<base-dir>/_sessions/` の下に留まります。[事前ウォーミングされたチェックアウトを再利用する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#reuse-a-pre-warmed-checkout) を参照してください。 |
| `CLAUDE_CODE_REMOTE_MCP_CONFIG` | コントロールプレーンが配信した MCP サーバーを保持する、`CLAUDE_CONFIG_DIR` 内のファイルへのパス。ラッパーが子プロセスの環境を再構築する場合は、この変数、[`CLAUDE_CODE_REMOTE`](https://code.claude.com/docs/ja/env-vars#variables)、`CLAUDE_CODE_ENVIRONMENT_KIND` を変更せずに引き継いでください。ランナーはこの 3 つすべてを設定します。`CLAUDE_CODE_REMOTE` が届いても、この変数または `CLAUDE_CODE_ENVIRONMENT_KIND` が届かない場合、配信されたサーバーの更新に含まれない stdio、HTTP、SSE サーバーのうち、ラッパーが [`--mcp-config`](https://code.claude.com/docs/ja/cli-reference#cli-flags) で追加したものを子プロセスが停止します。Claude Code v2.1.299 以降が必要です。 |
| `ANTHROPIC_BASE_URL` | 子プロセスが使用する API ベース URL。コントロールプレーンによってセッションごとに配信され、通常は `https://api.anthropic.com` です。上書きしないでください。セッションの推論認証情報は Anthropic が発行した OAuth トークンであり、他のプロバイダーはこれを受け入れません。 |
| `CLAUDE_CODE_OAUTH_TOKEN` | 子プロセスがモデル推論に使用する短期 OAuth アクセストークン。約 30 分の有効期限があります。ランナーは有効期限前に再発行し、子プロセスの stdin を介して更新を配信するため、[stdin を接続したままにしない](#keep-stdin-and-file-descriptor-3-attached) ラッパーは初期値のみを見ます。組織の IP 許可リストに依存してこのトークンの使用を制限しないでください。リークした場合に約 30 分間使用可能なままのベアラー認証情報として扱い、ログに記録したり、ディスクに書き込んだり、セッションコンテナの外に転送したりしないでください。セルフホスト Agent Proxy の背後では、ランナーが[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)場合を除き、代わりにセッションの[プロキシ経由でのみ機能するトークン](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy)になります。 |
| `CLAUDE_RUNNER_ALIVE_EVERY_MS` | [子プロセスの初期化前にターンが開始した](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#session-startup-timeout)場合に、子プロセスが生存を報告する間隔（ミリ秒）をランナーが設定します。ラッパーが子プロセスの環境を再構築する場合は、この変数を引き継いでください。引き継がないと、ランナーがそのターン中にセッションを解放し、`no child output for <n> — releasing` をログに記録する可能性があります。ランナーと子プロセスの両方で v2.1.309 以降が必要です。 |
| `CLAUDE_RUNNER_REPORT_READY_IDLE` | ランナーはこの変数を `1` に設定し、セッションが実行するものがない状態で読み込まれたときに子プロセスがそれを報告するようにします。ラッパーが子プロセスの環境を再構築する場合は、この変数を引き継いでください。引き継がないと、`ready_idle_sessions` [メトリクス](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#prometheus-metrics)が `0` のままになります。ランナーと子プロセスの両方で v2.1.337 以降が必要です。 |
| `SESSION_INGRESS_URL`, `CLAUDE_RUNNER_API_BASE_URL` | セッションスコープの呼び出しに使用する Anthropic API のアドレス。ラッパーが子プロセスの環境を再構築する場合は、両方の変数を引き継いでください。ラッパーは v2.1.339 以降のランナーから `CLAUDE_RUNNER_API_BASE_URL` を受け取ります。 |
| `CLAUDE_CODE_RUNNER_FORWARDER_ORIGIN` | 設定されている場合、ランナーの[プロキシ認可リスナー](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#what-the-runner-changes-while-a-proxy-authorization-flag-is-set)のアドレス。ラッパーが子プロセスの環境を再構築する場合は、この変数を引き継いでください。ランナーと子プロセスの両方で v2.1.339 以降が必要です。 |

ラッパーは子プロセスの管理環境の残りの部分も継承します。これには、サーバーが提供する環境変数が含まれます。`exec` はすべてを自動的に伝播します。ラッパーが別の方法で子プロセスをスポーンする場合、完全な環境を転送します。

`CLAUDE_CODE_REMOTE_SLACK_*` 変数は、ラッパーまたは [`command` フック](#command) で読み取ることができます。また、シェルコマンド、git フック、Claude Code フックなど、セッションが実行するものでも読み取れます。[`spawn-runner` フック](#the-spawn-runner-hook) はこれらを受け取りません。

### 設定されない可能性のある変数にデフォルト値を与える

スクリプトで `set -u` を使用している場合は、`CCR_SESSION_ACCOUNT_EMAIL`、`CLAUDE_RUNNER_CLIENT_PLATFORM`、`CLAUDE_CODE_RUNNER_FORWARDER_ORIGIN`、`CLAUDE_CODE_REMOTE_SLACK_THREAD_URL`、`CLAUDE_CODE_REMOTE_SLACK_THREAD_TS`、`CLAUDE_CODE_REMOTE_SLACK_CHANNEL_ID` を `"${CCR_SESSION_ACCOUNT_EMAIL:-}"` のようにデフォルト値付きで展開してください。これらはそれぞれ設定されない場合があり、`set -u` の下では、設定されていない変数を展開すると Bash は `unbound variable` で停止します。

### スクリプトが展開する引数と変数を引用符で囲む

ランナーがラッパーまたは [`command` フック](#command) に渡すすべての引数と変数を引用符で囲んでください。JSON、文全体、または `Bash(npm run test *)` などの[権限ルール](https://code.claude.com/docs/ja/permissions.md#permission-rule-syntax)を保持するため、シェルが解釈する文字を含む値があります。

* **引数**: `"$@"` として渡します
* **変数**: `"${CLAUDE_CODE_REMOTE_SLACK_THREAD_URL:-}"` のように、それぞれを引用符で囲みます。例えば、Slack スレッドのリンクには `?` や `&` が含まれる場合があります。
* **`eval` と `sh -c` の文字列**: 引用符の内側であっても、`eval` や `sh -c` が実行する文字列に値を代入しないでください。代わりに、その文字列から変数を参照するようにします。

### stdin とファイルディスクリプタ 3 を接続したままにする

子プロセスの stdin はランナーのコントロールチャネルです。トークン更新とセッション終了シグナルがそこに到着します。ランナーはファイルディスクリプタ 3 でパイプも開き、子プロセスのアクティビティシグナルを読み取ってアイドルおよびスタートアップタイムアウトを駆動します。プレーンな `exec "$CLAUDE_RUNNER_CLAUDE_BIN" "$@"` は両方を自動的に保持します。

ラッパーが裸の `&` で子プロセスをバックグラウンドにする場合、子プロセスの stdin が切断されます。セッションは初期 OAuth トークンの約 30 分の有効期限が切れるまで健全に見えますが、その後そのトークンを使用するすべての API 呼び出しが `401 authentication_error` で失敗します。ラッパーが子プロセスをバックグラウンドにする必要がある場合（例えば、ティアダウントラップを生かしておくため）、stdin をファイルディスクリプタ 9 に保存し、明示的に再接続します。

```bash theme={null}
exec 9<&0   # ランナーは 3 を使用し、v2.1.309 以降は 4 と 5 を予約します
"$CLAUDE_RUNNER_CLAUDE_BIN" "$@" <&9 9<&- &
CHILD=$!
trap 'teardown' EXIT
wait "$CHILD"
```

子プロセスの stdout はリダイレクトできます。ファイルディスクリプタ 3 と stderr はランナーに接続したままにしてください。

* **ファイルディスクリプタ 3**: 子プロセスのアクティビティシグナルをランナーに伝えます。ラッパーで閉じたり再利用したりしないでください。
* **ファイルディスクリプタ 4 と 5**: Claude Code v2.1.309 以降のランナーは、これらを子プロセス用に予約しています。ラッパーで閉じたり再利用したりしないでください。ラッパーでいずれかを使用している場合（例えば stdin の保存のため）、その用途を 6 から 9 のディスクリプタに移してください。これらは以前のバージョンでも空いています。
* **stderr**: ラッパーまたは子プロセスがゼロ以外で終了すると、ランナーは stderr の最後の数行をセッションに投稿し、自身のログにも出力します。セッションのユーザーにはこれらの行が表示されるため、シークレットを stderr に出力しないでください。また、ラッパーをデプロイする前に `set -x` を削除してください。stderr をリダイレクトしてもセッションは実行されますが、ランナーは終了コードのみで失敗を報告します。

### システムプロンプトフラグをそのまま渡す

Anthropic のコントロールプレーンがセッションに送信するシステムプロンプトと追加システムプロンプトは、インラインテキストではなくファイルパスとしてラッパーに届きます。ランナーは各プロンプトをセッションの設定ディレクトリ `CLAUDE_CONFIG_DIR` 内のファイルに書き込み、そのパスをラッパーが受け取る引数の中で [`--system-prompt-file <path>` または `--append-system-prompt-file <path>`](https://code.claude.com/docs/ja/cli-reference#system-prompt-flags) として渡します。

Claude Code v2.1.281 以降のランナーは、プロンプトをファイルとして配信します。v2.1.281 より前は、ランナーはプロンプトを `--system-prompt <text>` および `--append-system-prompt <text>` として渡していました。

ラッパースクリプトまたは [`command` フック](#command) では、これらのフラグを次のように扱います。

* **そのまま渡す**: ラッパーを `exec "$CLAUDE_RUNNER_CLAUDE_BIN" "$@"` で終了します。これにより、ファイルフラグが他のすべての引数とともに転送されます。フラグを削除したり書き換えたりしないでください。セッションがプロンプトファイルフラグを失うと、コントロールプレーンがそのセッションに送信した指示なしで実行されます。
* **v2.1.281 以降のランナーでは、追加したファイルフラグはサーバーのフラグを置き換えるものであり、追加されることはない**: 各プロンプトファイルフラグは単一の値を取り、Claude Code は最後に出現したものを保持します。そのため、`"$@"` の後に `--append-system-prompt-file <path>` を追加すると、ファイルの内容がサーバーの追加指示を置き換えます。サーバーの指示に加えて指示を追加するには、ランナーイメージの `CLAUDE.md` に記述します。ランナーはこれを[すべてのセッションのユーザーレベル設定にシードします](#how-each-session’s-config-is-assembled)。

#### セッション開始時の `Argument list too long` を修正する

Linux で、コントロールプレーンのプロンプトと独自のテキストを 1 つの `--append-system-prompt` 引数に結合すると、引数が 128 KB に達した時点で、ランナーは次のような行をログに記録します。

```text theme={null}
Session <id> finished: failed — reason: child exited 126: /opt/wrapper.sh: line 9: /usr/local/bin/claude: Argument list too long
```

Linux は個々の引数を 32 メモリページ、つまり一般的な 4 KB ページで 128 KB に制限しています。`getconf ARG_MAX` で得られる値（多くの場合 2 MB）は、すべての引数と環境を合わせたものに対する別の制限です。

Claude Code v2.1.283 以降では、ファイルフラグを `"$@"` に残したまま、独自のテキストのみを `--append-system-prompt` として渡します。Claude Code は[両方を使用](https://code.claude.com/docs/ja/cli-reference.md#system-prompt-flags)し、コントロールプレーンのプロンプトを先に、独自のテキストをその後に配置します。

```bash theme={null}
exec "$CLAUDE_RUNNER_CLAUDE_BIN" "$@" --append-system-prompt "$(cat /opt/team-instructions.md)"
```

Linux で独自のテキストが 128 KB に達する場合は、それでも 1 つの引数であることに変わりはないため、ランナーイメージの `CLAUDE.md` に移してください。

v2.1.281 または v2.1.282 では、このコマンドは `Cannot use both --append-system-prompt and --append-system-prompt-file` で終了します。それより前のバージョンでは、エラーなしで独自のテキストがコントロールプレーンのプロンプトを置き換えます。いずれのバージョンでも、まず更新するか、独自のテキストを `CLAUDE.md` に移してください。

### セッション作成者にスコープされた認証情報をプロビジョニングする

`decode-token` サブコマンドを使用してセッション JWT からクレームを読み取ります。引数、`CLAUDE_CODE_SESSION_ACCESS_TOKEN`、または stdin からトークンを読み取ります（この順序で）。[セッション内のトークンを検証する](https://code.claude.com/docs/ja/self-hosted-environments-identity.md#verify-the-token-inside-the-session) を参照して、何をチェックするかを確認してください。セルフホスト Agent Proxy の背後では、`decode-token` には[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)ランナーが必要です。

以下の例は作成者 ID をデコードし、短期 AWS 認証情報と交換し、Claude Code に exec します。

```bash theme={null}
#!/bin/bash
# 安定した Anthropic ユーザー ID をキーにし、人間の作成者を要求します。
CREATOR_SUB=$("$CLAUDE_RUNNER_CLAUDE_BIN" self-hosted-runner decode-token \
  | jq -re '.act.sub // "" | select(startswith("user:"))') \
  || { echo "decode-token: verification failed or no human creator" >&2; exit 1; }

creds=$(your-sts-helper assume-role --subject "$CREATOR_SUB") \
  || { echo "credential exchange failed" >&2; exit 1; }
eval "$creds"

exec "$CLAUDE_RUNNER_CLAUDE_BIN" "$@"
```

抽出されたクレームが認可決定をゲートする場合、`jq -r` ではなく `jq -re` を使用して、不在のクレームが下流に文字列 `null` を渡す代わりにゼロ以外で終了するようにします。組織のサービス ID（ボットおよびエージェントセッションなど）によって作成されたセッションは、`user:` サブジェクトではなく `agent:` サブジェクトを持つため、この例はそれらを拒否します。環境がそれらのセッションを提供する場合、ラッパーが終了する代わりにデフォルト認証情報にフォールバックするかどうかを明示的に決定します。認証情報交換で代わりにメールが必要な場合は、`.act.email` を読み取り、その不在を処理します。トークンは作成サーフェスが記録した場合にのみメールを持ち、[CLI ディスパッチセッション](https://code.claude.com/docs/ja/self-hosted-environments-testing.md#run-the-test-loop) はそれを欠く可能性があります。完全なクレーム参照とランナーの外のサービスからの検証については、[セッション ID を検証する](https://code.claude.com/docs/ja/self-hosted-environments-identity.md) を参照してください。

## ライフサイクルフック

ライフサイクルフックは、ランナーのセッションごとのパイプラインのステージを独自のスクリプトに置き換えます。`--hooks-dir <path>` または `SELF_HOSTED_RUNNER_HOOKS_DIR` を使用して、ランナーをフックのディレクトリに指定します。ランナーは既知の名前を持つ実行可能ファイルを探します。存在しないフックはすべて組み込み動作にフォールスルーするため、必要なものだけを記述します。フックはランナー自身の権限で実行され、セッション子プロセスはその UID を共有するため、フックディレクトリを読み取り専用でマウントするか、イメージに組み込んで、セッションコードが変更できないようにしてください。[強化セクション](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)を参照してください。

これらのフックは、[Claude Code フック](https://code.claude.com/docs/ja/hooks.md)（セッション内で実行される）とは異なります。ライフサイクルフックはランナー上で、セッションの周囲で実行されます。

### checkout

ランナーがセッションを開始するたびに（セッションの再開時や再キュー時を含む）、リポジトリごとに実行され、ランナーの組み込みクローンとフェッチの代わりになります。フックを使用して、HTTPS または SSH 経由でアクセスするリードスルーミラーからクローンしたり、アーカイブからワーキングツリーをシードしたり、セッションごとの git 認証を適用したりします。

ランナーは以下の変数を設定します。また、表に記載されていない他の `CLAUDE_RUNNER_` 変数を設定する場合もあります。

| 変数 | 説明 |
| :- | :- |
| `CLAUDE_RUNNER_REPO_URL` | クローンするリポジトリ URL。`--git-host-rewrite` と `--git-ssh-rewrite` が適用された後 |
| `CLAUDE_RUNNER_REPO_REF` | チェックアウトするリビジョン。セッションがリクエストしたとおりの値で、ブランチ、タグ、コミット SHA、または `refs/heads/<branch>` や `refs/pull/<number>/head` などの完全な参照名。空の場合はリポジトリのデフォルトブランチ |
| `CLAUDE_RUNNER_CHECKOUT_PATH` | ワーキングツリーを配置する必要がある絶対パス。[チェックアウトフォルダー名](#checkout-folder-names)を参照 |
| `CLAUDE_RUNNER_SESSION_ID` | ログと相関のための `session_...` 形式のセッション ID |
| `CLAUDE_RUNNER_SESSION_UUID` | 正規 UUID 形式の同じセッション ID |
| `CLAUDE_RUNNER_API_BASE_URL` | セッションスコープの呼び出し用の Anthropic API ベース URL |
| `CLAUDE_RUNNER_CLIENT_PLATFORM` | セッションを作成したクライアントサーフェス。`web_claude_ai`、`desktop_app`、`ios` など。セッションに記録または認識されたサーフェスがない場合は未設定のため、`set -u` の下では `"${CLAUDE_RUNNER_CLIENT_PLATFORM:-}"` として参照してください。Claude Code v2.1.229 以降が必要 |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | セッションスコープの API 呼び出し用のセッションアクセストークン。セルフホストの Agent Proxy の背後では、これを検証する場合、または Anthropic が管理する git からの git フェッチ以外の宛先に送信する場合は、[ランナーを直接登録](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)してください。 |
| `GIT_CONFIG_COUNT`、`GIT_CONFIG_KEY_n`、`GIT_CONFIG_VALUE_n` | フックが実行する git に対してランナーが固定する git 設定。[ライフサイクルフック内の Git 設定](#git-configuration-inside-lifecycle-hooks)で説明しています。Claude Code v2.1.280 以降が必要 |

スクリプトは `CLAUDE_RUNNER_CHECKOUT_PATH` にワーキングツリーを残し、リクエストされたリビジョンでチェックアウトする必要があります。デタッチド HEAD は問題ありません。ランナーはその上にセッションのワーキングブランチを作成します。

フックが返った後、ランナーは `CLAUDE_RUNNER_CHECKOUT_PATH` に `.git` が含まれていることを確認します。フックが Perforce やアンパックされたタールボールなどの非 git ソースを具体化する場合は、ランナーの環境で `CLAUDE_RUNNER_SKIP_GIT_VERIFY=1` を設定して、そのチェックをスキップしてください。ワーキングブランチの作成と結果のプッシュなどの git ベースのフローには git チェックアウトが必要なため、非 git ツリーから結果をエクスポートするには [`post-session` フック](#post-session)を使用してください。

#### チェックアウトフォルダー名

`CLAUDE_RUNNER_CHECKOUT_PATH` の末尾は、`acme-api` のように `<repo-owner>-<repo>` という名前のフォルダーです。セッション内の 2 つのリポジトリは、名前の違いが大文字と小文字だけであっても、同じフォルダーを共有できません。たとえば、セッションが `acme/api`、続いて `Acme/API` を列挙した場合、1 つ目は `acme-api`、2 つ目は `Acme-API-2` になります。

#### フックで git 認証情報を取得する

ランナーは git 認証情報をフックに渡しません。`CLAUDE_RUNNER_CLAUDE_BIN` はチェックアウトフック環境では設定されていないため、`decode-token` サブコマンドもここでは利用できません。代わりに、セッションの ID からセッションごとのクローン認証情報を発行するか、ホスト自身の git 認証にフォールバックしてください。

* **セッションごとのクローン認証情報**：[サービスからトークンを検証する](https://code.claude.com/docs/ja/self-hosted-environments-identity.md#verify-the-token-from-your-service) で説明されているように、`CLAUDE_RUNNER_API_BASE_URL` の下の JWKS エンドポイントに対して標準 JWT ライブラリを使用して `CLAUDE_CODE_SESSION_ACCESS_TOKEN` を検証します。その後、認証情報サービスに、トークンの `act` クレーム内の ID に対する短期間のクローン認証情報を発行させます。その認証情報は `act.sub` をキーとし、`act.email` を必須にしないでください。セルフホストの Agent Proxy の背後では、トークンの検証には[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)ランナーが必要です。
* **ホストの git 認証**：SSH エージェント、認証情報ヘルパー、`.netrc` など、ホストが既に持っている git 認証を使用します。

#### フックが失敗した場合

フックが 0 以外で終了した場合、または 0 で終了しても使用可能なチェックアウトを残さなかった場合、フックは失敗となります。

* **セッションが結果をプッシュするリポジトリ**：ランナーはセッションを失敗させ、0 以外の終了時にスクリプトの stderr の末尾をユーザーに表示します。理由は短い 1 行として stderr に書き込み、最後に書き込んでから 0 以外で終了してください。stderr にシークレットを出力せず、フックをデプロイする前に `set -x` を削除してください。

  git の `couldn't find remote ref` がフックの stderr の末尾約 4 KB 以内に現れた場合、ランナーは代わりにブランチが見つからないものとして報告します。そのブランチが存在する場合は、[セッションが `couldn't be found in the remote repository` または `couldn't find remote ref` で失敗する](https://code.claude.com/docs/ja/self-hosted-environments-deploy#no-longer-exists-on-the-remote)を参照してください。
* **セッションが読み取りのみを行うリポジトリ**（実行中のセッションに追加されたリポジトリなど）：ランナーはそのリポジトリをスキップし、残りのリポジトリで続行します。ランナーは `Skipped` ステップをセッションにポストし、フックがチェックアウトパスに残したものを削除します。

  `Skipped` ステップがチェックアウトフックに言及している場合は、ランナーのログの `[runner:warn] checkout hook failed` 行で失敗の詳細を確認してください。ステップがソース ref が `no longer exists on remote` であると示している場合は、[セッションが `couldn't be found in the remote repository` または `couldn't find remote ref` で失敗する](https://code.claude.com/docs/ja/self-hosted-environments-deploy#no-longer-exists-on-the-remote)を参照してください。スキップによってセッションにリポジトリがまったくなくなった場合、ランナーはとにかくセッションを失敗させます。

フックが成功した場合、ランナーはセッション終了後にチェックアウトパスを削除します。

### post-session

Claude Code 子プロセスが終了した後、ランナーがワークスペースを破棄する前に実行されます。コミットされていない追跡変更はどちらのパスでも保存されないため、このフックはコミットされていない作業を保存する唯一のチャンスです。

* **`--capacity` が 1 より大きい場合**：ランナーはフックが返された直後にセッションごとの worktree を削除します
* **`--capacity 1` の場合**：再利用される[正規クローン](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#reuse-a-pre-warmed-checkout)は次のセッションが開始されるときにハードリセットされるか、再度クローンされます

典型的な用途は、コミットされていない変更のスナップショットブランチをプッシュしたり、ログをアーカイブしたり、セッション終了イベントを独自のシステムに発行したりすることです。

フックは、子プロセスをスポーンしたセッションが終了したときに発火します。以下の `CLAUDE_RUNNER_EXIT_REASON` 値がケースを列挙しています。ランナーが VM プリエンプションや停電などで突然終了する場合は発火できません。突然の終了に対する保証が必要な場合は、Claude Code `PostToolUse` フックを使用してセッション内から定期的にスナップショットを取得してください。

フックは、ランナーが設定する以下の変数を読み取れます。

| 変数 | 説明 |
| :- | :- |
| `CLAUDE_RUNNER_SESSION_ID` | `session_...` 形式のセッション ID |
| `CLAUDE_RUNNER_SESSION_UUID` | 正規 UUID 形式の同じセッション ID |
| `CLAUDE_RUNNER_EXIT_REASON` | セッションがどのように終了したか。テーブル下の値を参照 |
| `CLAUDE_RUNNER_WORKSPACE_PATHS` | セッションのワーキングツリーのコロン区切り絶対パス。ゼロリポジトリセッションの場合は空 |
| `CLAUDE_RUNNER_DEBUG_LOG_PATH` | セッションのデバッグログへのパス。フック実行中もディスク上に存在 |
| `CLAUDE_RUNNER_API_BASE_URL` | セッションスコープの呼び出し用の Anthropic API ベース URL |
| `CLAUDE_RUNNER_CLIENT_PLATFORM` | セッションを作成したクライアントサーフェス。`web_claude_ai`、`desktop_app`、`ios` など。セッションに記録または認識されたサーフェスがない場合は未設定のため、`set -u` の下では `"${CLAUDE_RUNNER_CLIENT_PLATFORM:-}"` として参照してください。Claude Code v2.1.229 以降が必要 |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | セッションスコープの API 呼び出し用のセッションアクセストークン。セルフホストの Agent Proxy の背後では、これを検証または交換する場合、または Anthropic API に直接送信する場合は、[ランナーを直接登録](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)してください。 |
| `GIT_CONFIG_COUNT`、`GIT_CONFIG_KEY_n`、`GIT_CONFIG_VALUE_n` | フックが実行する git に対してランナーが固定する git 設定。[ライフサイクルフック内の Git 設定](#git-configuration-inside-lifecycle-hooks)で説明しています。Claude Code v2.1.280 以降が必要 |

`CLAUDE_RUNNER_EXIT_REASON` は 4 つの値のいずれかを取ります。

* `completed`：セッションがクリーンに終了しました。Claude Code プロセスが正常に終了したか、セッションがアーカイブまたは削除された後に自ら終了しました。
* `failed`：Claude Code プロセスがクラッシュしたか、開始後にセットアップが失敗しました。
* `interrupted`：セッションが停止されたか、このランナーから外されました。たとえば次のような場合です。
  * ランナーがスロットを解放するためにセッションをリリースした。
  * セッションがスタートアップでタイムアウトした。
  * サーバーがセッションをこのランナーから移動した。
  * プロセスが終了する前に、ランナーのポーリングがアーカイブまたは削除を検出した。
  * ランナーがドレイン中だった。
  * セッションが [`--kill-session-after-min`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) 制限を超えた。
* `abandoned`：別のランナーが取得したセッション用に予約されています。フックは現在その場合には発火しません。

フックが `interrupted` と報告するセッションの一部は、[セッションライフサイクルカウンター](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#session-lifecycle-counter-semantics)では `completed` としてカウントされます。カウンターは、リリース、スタートアップタイムアウト、サーバー移動、およびランナーのポーリングが先に検出したアーカイブまたは削除を `completed` としてカウントします。

フックの終了ステータスがセッションの結果に影響することはありません。失敗はログに記録され、無視されます。ランナーは、ランナーのシャットダウン時を含むすべてのセッション終了時に、`--post-session-hook-timeout-sec`（デフォルトは 60 秒）まで待機します。次の例では、コミットされていない作業をレスキューブランチに保存します。

```bash theme={null}
#!/usr/bin/env bash
set -u
export GIT_ALLOW_PROTOCOL=${GIT_ALLOW_PROTOCOL:-https:http:ssh}
IFS=':'
rc=0  # ステップが失敗すると 1 になる。0 以外で終了するとランナーがそれをログに記録する
# -c による上書きはリポジトリローカルの設定より優先され、セッションが書き込んだ fsmonitor、
# hook-path、gpg-program の設定がフックの権限でコードを
# 実行するのを防ぐ。-c commit.gpgsign=false により、--configure-git の下でも
# これらのレスキューコミットは署名されないままになる。
# リポジトリローカルの credential.helper と pushurl は引き続き適用され、v2.1.280
# より前のランナーでは core.sshCommand も適用される。このプッシュに認証情報を
# 渡す前に、スクリプトの下の注記を参照すること。
g() { git -c core.fsmonitor=false -c core.hooksPath=/dev/null \
        -c commit.gpgsign=false "$@"; }
for ws in $CLAUDE_RUNNER_WORKSPACE_PATHS; do
  cd "$ws" || { rc=1; continue; }
  g add -A || rc=1
  g diff-index --cached --quiet HEAD && continue  # 保存するものがない
  g commit -q -m "runner snapshot: $CLAUDE_RUNNER_SESSION_ID ($CLAUDE_RUNNER_EXIT_REASON)" || { rc=1; continue; }
  g push -q origin "HEAD:refs/heads/rescue/$CLAUDE_RUNNER_SESSION_ID" || rc=1
done
exit "$rc"
```

スクリプト内の `GIT_ALLOW_PROTOCOL` 行は、git を HTTPS、HTTP、SSH のリモートに制限します。ランナーの環境で独自の空でない `GIT_ALLOW_PROTOCOL` リストがすでに設定されている場合、スクリプトはそのリストを維持します。

フックは、ランナーホスト上の独自の環境で利用可能な git 認証情報を使用してプッシュします。[イメージに認証情報がない姿勢](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#configure-git)の下では、組み込みクローンが Anthropic git プロキシを通過する場合を含めて、認証情報がないため、フック内で短期間のプッシュ認証情報を発行します。フックが受け取る `CLAUDE_CODE_SESSION_ACCESS_TOKEN` のセッショントークンを独自のトークンサービスと交換し、[セッション ID を検証する](https://code.claude.com/docs/ja/self-hosted-environments-identity.md)の説明に従って検証します。

> [!NOTE]
>
> セルフホストの Agent Proxy の背後では、セッショントークンの交換には[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)ランナーが必要です。

フックが git に渡す認証情報はすべて、セッションが取得できるものとして扱い、このプッシュ以上のことができないように発行してください。フック内の git はセッションが書き込める設定ファイルを読み取り、そのいずれかで指定された認証情報ヘルパーやフィルタードライバーはフックの権限で実行されます。また、これらのファイル内の設定によって、どのリモートを指定してもプッシュの送信先が変わる可能性があります。ランナーがフック内で固定する git 設定と、これらのファイルに委ねる設定については、[ライフサイクルフック内の Git 設定](#git-configuration-inside-lifecycle-hooks)を参照してください。

#### ランナーがセッションをリリースするときのフックタイミング

リリースされたセッションは別のランナーで再開できます。v2.1.236 以降のランナーでは、セッションがリリース時に何をしていたかによって、このフックが終了する前に再開できるかどうかが決まります。

* **ターンの後にアイドル状態、またはスタートアップでタイムアウト**：ランナーは子プロセスを停止し、このフックを完了まで実行します。その後でのみセッションをリリースします。フック実行中に送信されたユーザーメッセージは、フックが終了する前に別のランナーでセッションを再開できません。
* **ユーザーが権限プロンプトなどのプロンプトに答えるのを待機中**：ランナーは最初にセッションをリリースし、その後このフックを実行します。フック実行中に送信されたユーザーメッセージは、フックが終了する前に別のランナーでセッションを再開できます。

これはランナーがセッションをリリースするたびに適用されます。アイドルタイムアウト時、[`--retire-at`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) 時、および v2.1.260 以降のランナーでは、セッションの [`--kill-session-after-min`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) 制限時。ターンが終了し、バックグラウンドタスクのみを保持するセッションはここではアイドル状態としてカウントされます。v2.1.236 より前は、ランナーは両方のケースで最初にセッションをリリースし、その後このフックを実行していました。

`SIGTERM` ドレイン中、ランナーはフックが終了するまでセッションリースを保持します。[シャットダウンタイミング](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#shutdown-timing) を参照してください。

### ライフサイクルフック内の Git 設定

`checkout` フックと `post-session` フックは、環境にセッションのアクセストークンを持った状態で実行され、これらが実行する git は、`~/.gitconfig` やチェックアウトの `.git/config` など、セッションが書き込める設定ファイルを読み取ります。どちらかのフックを実行する前に、ランナーは以下を含む git 設定を、`GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_n`/`GIT_CONFIG_VALUE_n` のペアおよび git 環境変数として、フックの環境に設定します。git はこれらをすべての設定ファイルより優先し、これらはフックが実行する git にのみ適用され、セッション自身の git には適用されません。起動時に、ランナーは有効なフックパス、許可されたプロトコル、gpg プログラム、署名モードを示す `[runner:git] lifecycle hooks:` 行を出力します。Claude Code v2.1.280 以降が必要です。

* **Git フック**：値を指定しない限り、`core.hooksPath` は `/dev/null` になるため、git はリポジトリの `.git/hooks` 内のフックと、`~/.gitconfig` が指定するフックディレクトリをスキップします。値を指定するには、ランナーの環境で `core.hooksPath` を `GIT_CONFIG_KEY_n`/`GIT_CONFIG_VALUE_n` ペアとしてエクスポートします。ランナーはシステムの git 設定からも `core.hooksPath` を読み取りますが、ランナーのユーザーがそのファイル、それが指定するディレクトリ、またはその中のフックファイルに書き込めない場合にのみ使用します。ランナーが値を無視した場合、起動時の `[runner:warn]` 行にその値と理由が示されます。
* **ファイルシステムモニター**：`core.fsmonitor` は空であるため、フック内の git は設定ファイルが指定するモニタープログラムを実行しません。
* **リモートプロトコル**：`GIT_ALLOW_PROTOCOL` は `https:http:ssh` です。ローカルパス、`file://` URL、または `git://` URL を使用するクローン、フェッチ、プッシュは、`fatal: transport 'file' not allowed` または `fatal: transport 'git' not allowed` で失敗します。
* **SSH コマンドと認証情報プロンプト**：フック内の git は、設定ファイルの `core.sshCommand` と `core.askPass` を無視します。独自の SSH コマンドを使用するには、ランナーの環境で `GIT_SSH_COMMAND` を設定します。認証情報プロンプトプログラムを使用するには、同じくランナーの環境で `GIT_ASKPASS` を設定します。セッションはランナーの環境を継承するため、両方の変数はセッション自身の git にも渡ります。どちらにも認証情報を入れないでください。
* **gpg プログラム**：`gpg.program`、`gpg.openpgp.program`、`gpg.x509.program`、`gpg.ssh.program` はランナーが設定するパスであり、設定ファイルの値が使われることはありません。
* **コミット署名**：[`--configure-git`](https://code.claude.com/docs/ja/self-hosted-environments-deploy#let-the-runner-configure-git) を使用すると、フックから作成したコミットはセッションとして署名されます。このフラグがない場合、`commit.gpgsign` と `tag.gpgsign` は `false` です。

これらの設定のいずれかを変更するには、ランナーの環境またはフック内の `git -c` オプションを使用します。

* **設定ペア**：ランナーの環境でエクスポートした `GIT_CONFIG_KEY_n`/`GIT_CONFIG_VALUE_n` ペアは、同じキーに対するランナーの値を置き換えます。ペアには `0` から番号を付け、`GIT_CONFIG_COUNT` をペアの数に設定します。カウントが示す最後のペアが欠けている場合、ランナーは指定したすべてのペアを無視し、起動時に `[runner:warn]` 行をログに記録します。
* **Git 環境変数**：ランナーは、`GIT_ALLOW_PROTOCOL`、`GIT_SSH_COMMAND`、`GIT_ASKPASS` を、ランナーの環境で設定したとおりのまま残します。
* **`git -c` オプション**：フック内の `git -c` オプションは、ランナーのものか自分で設定したものかにかかわらず、`GIT_CONFIG_KEY_n` ペアを上書きします。git があらゆる設定より先に読み取る `GIT_ALLOW_PROTOCOL`、`GIT_SSH_COMMAND`、`GIT_ASKPASS` は変更しません。

フック内の git は、認証情報ヘルパー、`url.*.insteadOf` による書き換え、フィルタードライバーなど、ランナーが設定しないすべての設定項目を、セッションが書き込めるものを含むすべての設定ファイルから引き続き読み取ります。これらのファイルのいずれかで指定された認証情報ヘルパーやフィルタードライバーは、フックの権限でプログラムとして実行され、これらのファイル内の設定によって、コマンドラインで渡した URL へのプッシュを含め、フックからのプッシュの送信先が変わる可能性もあります。

v2.1.280 より前は、ランナーはこれらの設定をいずれも設定しておらず、`--configure-git` の下では、フックが `-c commit.gpgsign=false` を渡さない限り、フックから作成したコミットは失敗していました。

### command

セッションが開始または再開するたびにチェックアウト後に実行され、組み込みの子プロセスのスポーンの代わりになります。フックは[ラッパースクリプト](#wrapper-scripts)と同じ環境を受け取り、同じ方法で `"$CLAUDE_RUNNER_CLAUDE_BIN"` に `exec` する必要があります。`command` フックを使用すると、すべてのカスタマイズを 1 つのフックディレクトリに保持できます。ラッパーが別の場所にある場合は `--exec-path` を使用します。`--exec-path` も設定されている場合、フラグが優先され、`command` フックは無視されます。

PATH で解決された `claude` ではなく、ランナー自身のバイナリに常に `exec` してください。そうしないと、[バージョンピンニング](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#pin-the-version)を無効にしてしまいます。

## オンデマンドランナー

固定フリートを実行する代わりに、セッションごとに 1 つのランナーをブートできます。オーケストレーターは別の、ステートレスなサブコマンドで、Anthropic にスポーン要求をポーリングします。利用可能なランナーがないキューに入っているセッションごとに 1 つの要求をポーリングし、各要求に対して `spawn-runner` フックを実行します。フックは、ワークロードをプラットフォームに送信します。Kubernetes Job、EC2 インスタンス、Nomad dispatch などです。

オンデマンドランナーは認証情報の衛生状態を改善します。固定フリートでは、すべてのランナーホストが環境シークレットを保持し、ユーザーセッションを実行します。フックが各ランナーをオーケストレーターとは別のホストで起動する場合、環境シークレットはオーケストレーターホストにのみ存在し、ユーザーセッションからは切り離されます。各スポーンされたランナーは、正確に 1 つのランナーを登録してから期限切れになる単一用途の作業指示を受け取ります。

オーケストレーターを開始するには、環境シークレットと実行可能な `spawn-runner` スクリプトを含むフックディレクトリを渡します。

```bash theme={null}
claude self-hosted-runner orchestrator \
  --environment-secret-file /etc/claude/environment-secret \
  --hooks-dir /etc/claude/hooks
```

オーケストレーターはポーリング間で状態を保持しないため、可用性のために同じ環境に対して 2 つ以上のレプリカを実行できます。各スポーン要求は、サーバー側で正確に 1 つのレプリカによって取得されます。すべてのレプリカは同じ `--expected-spawn-seconds` 値を使用する必要があります。[フックコントラクト](#the-spawn-runner-hook)を参照してください。

> [!NOTE]
>
> [セルフホスト Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を使用する場合は、`--agent-proxy-url https://<proxy-host>:8443` を指定してオーケストレーターを起動します。`spawn-runner` フックはプロキシのアドレスを `SELF_HOSTED_RUNNER_AGENT_PROXY_URL` として受け取り、起動する各ランナーにそれを設定する必要があります。新規セットアップでは、最初のランナーが起動する前に[ランナーのエグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)を適用してください。[ランナーを Agent Proxy に向ける](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#point-runners-at-the-agent-proxy)を参照してください。

### spawn-runner フック

オーケストレーターは、スポーン要求ごとに 1 回 `${hooks-dir}/spawn-runner` を実行します。フックは非同期でワークを送信する必要があり、ランナーのブートを待たずに、`--hook-timeout`（デフォルトは 60 秒）以内に戻る必要があります。フックは以下を受け取ります。

| 変数 | 説明 |
| :- | :- |
| `CLAUDE_RUNNER_WORK_ORDER_FILE` | 新しいランナーが登録する署名済みワークオーダー JWT を含む一時ファイルへのパス。フック終了後に削除されます。ファイルの内容をログに記録しないでください。 |
| `CLAUDE_RUNNER_ORDER_ID` | 不透明なべき等性キー。スポーン要求ごとに一意で、Kubernetes リソース名に対して安全です。プロビジョナーの重複排除キーには、オーダー ID のみを使用してください。 |
| `CLAUDE_RUNNER_SESSION_ID` | この要求が対象とするセッション。セッションの URL に含まれる `session_...` ID の形式です。セッションの再要求のたびに繰り返されるため、ログとルーティングに使用し、重複排除キーとしては使用しないでください。事前ウォーミング要求では空です。事前ウォーミング要求は、[`--min-idle`](https://code.claude.com/docs/ja/self-hosted-environments-reference#orchestrator-cli-flags) が設定されている場合に、特定のセッションに先立ってスタンバイランナーをブートします。 |
| `CLAUDE_RUNNER_SESSION_UUID` | 正規 UUID 形式の同じセッション ID。事前ウォーミング要求では空です。 |
| `CLAUDE_RUNNER_ATTEMPT` | ログ記録に使用するセッションごとのカウンター。再試行回数でもリクエスト数でもありません。事前ウォーミング要求では `0` ですが、セッションに対する要求でも `0` になる場合があります。 |
| `CLAUDE_RUNNER_ORDER_SERVER_TIME` | ポーリング応答の HTTP `Date` ヘッダーからのサーバー時刻。フックがワークオーダー JWT の `exp` を検証する場合、ローカルクロックの代わりにこの値と比較して、スキューを許容してください。ゲートウェイがヘッダーを省略した場合は空です。 |
| `CLAUDE_RUNNER_POOL_ID` | 新しいランナーが参加する環境の ID。`ccpool_...` 形式です。 |
| `CLAUDE_RUNNER_ACCOUNT_ID` | セッションをエンキューしたアカウントのタグ付き ID。アカウントごとのルーティング、クォータ、またはチャージバックに使用し、重複排除キーとしては使用しないでください。利用できない場合は空です。 |
| `CLAUDE_RUNNER_ACCOUNT_EMAIL` | セッションをエンキューしたアカウントのメール。利用できない場合は空です。メールを個人識別情報として扱い、ログに記録しないでください。 |
| `CLAUDE_RUNNER_PRIMARY_REPO_URL` | セッションの最初の git ソースの URL。そのリポジトリが事前ウォーミングされたランナーへのルーティング用です。セッションに git ソースがない場合は空です。 |
| `CLAUDE_RUNNER_PRIMARY_REPO_REVISION` | セッションの最初の git ソースのリビジョン。ブランチ、SHA、タグ、または完全な参照名です。指定されていない場合は空です。 |
| `CLAUDE_RUNNER_REPO_SOURCES` | セッションのすべての git ソースの `{url, revision}` の JSON 配列。セカンダリリポジトリでルーティングするフック用です。ソースがない場合は空です。 |
| `CLAUDE_RUNNER_CORRELATION_ID` | セッション作成時に提供された相関 ID。フックがこのワークオーダーをセッションを作成した要求にマップできるようにエコーバックされます。セッションに相関 ID がない場合は空です。 |
| `CLAUDE_RUNNER_META_<LABEL>` | [`--hook-label`](https://code.claude.com/docs/ja/self-hosted-environments-reference#orchestrator-cli-flags) で指定したラベルに対するセッションの値。未設定の場合があります。ラベル `size` は `"${CLAUDE_RUNNER_META_SIZE:-}"` として読み取ってください。 |
| `CLAUDE_RUNNER_CLIENT_PLATFORM` | セッションを作成したクライアント表面。`web_claude_ai`、`desktop_app`、`ios`、`scheduled_trigger` など。採用分析用です。セッションに記録または認識された表面がない場合は未設定で、事前ウォーミング要求の場合も未設定です。`[ -n "${CLAUDE_RUNNER_CLIENT_PLATFORM:-}" ]` で確認してください。これは `set -u` の下で安全なままです。 |
| `CLAUDE_RUNNER_SPAWN_REASON` | [Anthropic がこのスポーン要求を送信した理由](#find-out-why-a-spawn-request-was-sent)。`runner_lost` や `resumed` など。要求に正しい形式の理由が含まれていない場合は未設定のため、`"${CLAUDE_RUNNER_SPAWN_REASON:-}"` として読み取ってください。オーケストレーターに Claude Code v2.1.318 以降が必要です |

スポーンされたランナーは、環境シークレットの代わりにワークオーダーで登録します。

* **ワークオーダーで開始します**。[`--environment-secret-file`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) をワークオーダー JWT を含むファイルに指定するか、`SELF_HOSTED_RUNNER_ENVIRONMENT_SECRET` を JWT 値に設定します。
* **フック終了前に JWT をコピーします**。オーケストレーターはフック終了後にワークオーダーファイルを削除するため、JWT を送信するワークロード（スポーンされたジョブの Kubernetes Secret など）にコピーし、ファイルパスを渡さないでください。
* **スポーンされたランナーで `--capacity 1` を使用します**。セッションバウンドワークオーダーは正確に 1 つのランナーをそのセッションにバウンドするため、より高い容量を使用するとスロットが追加されますが、これらのスロットは作業を受け取らず、ランナーはスタートアップで警告をログに記録します。
* **事前ウォーミングワークオーダーはアンバウンドで登録します**。スタンバイランナーはセッションにバウンドされず、固定フリートランナーのようにキューに入った作業を取得します。

コントラクトには 4 つのプロビジョナー非依存ルールがあります。

1. **`CLAUDE_RUNNER_ORDER_ID` でべき等です。** 同じ要求の再配信は、最大 1 つのランナーをスポーンする必要があります。オーダー ID から決定論的なリソース名を導出し、プラットフォームに重複を拒否させてください。`CLAUDE_RUNNER_SESSION_ID` をキーとして使用しないでください。セッションの再要求のたびに、同じセッション ID が新しいオーダー ID とともに渡されます。セッション ID で名前付けまたは重複排除されたワークロードは、最初のワークロードが存在する間は再び作成されません。
2. **ワークロードを再試行しないでください。** 1 つのオーダー ID は、最大 1 つの作成されたワークロードを意味します。ランナーが登録されない場合、Anthropic は `--expected-spawn-seconds` 後に新しいオーダー ID で再要求します。
3. **終了コードコントラクトを使用します。** 結果に一致するステータスで終了してください。

   * **終了 0**：送信済み。
   * **終了 1、または `--hook-timeout` の終了時点でまだ実行中**：再試行可能な失敗。セッションはバックオフして再度提供されます。10 回連続で要求が失敗すると、終了 2 以上の場合と同様にブロックされます。
   * **終了 2 以上**：再試行不可の失敗。ユーザーがセッションに新しいメッセージを送信するか、[Owner](https://code.claude.com/docs/ja/cloud-environments.md#organization-shared-environments) が環境の **Activity** タブでそのセッションに対して **Retry** を選択するまで、セッションは再度スポーンされることがブロックされます。

   セッションがバックオフしている間は、**Activity** タブにスポーンエラーなしで **Queued** と表示されるため、フックの出力はオーケストレーターのログで確認してください。ブロックされると、セッションには **Failed** と表示されます。展開すると、フックの stderr の末尾 512 文字から取得されたスポーンエラーを確認できます。対処可能なエラーを stderr に書き込み、シークレットは書き込まないでください。シェルフックでは、[一時的な失敗を再試行可能なままにしてください](#keep-transient-failures-retryable-in-a-shell-hook)。

   事前ウォーミング要求には失敗するセッションがありません。オーケストレーターはゼロ以外の終了をローカルでのみログに記録し、サーバーは `--expected-spawn-seconds` のリースが期限切れになった後にスポーンを再要求します。
4. **`--expected-spawn-seconds` を、スポーン要求からランナー登録までの p99 時間以上に設定します。** オーケストレーターがスポーン要求を受け取った時点から測定し、ブート時間に加えて、プラットフォームでのキャパシティ待ちの時間も含めてください。この値はサーバー側のリースであり、ワークオーダーもこれと同時に期限切れになるため、ワークロードにこれより長い時間がかかるランナーは登録できません。すべてのオーケストレーターレプリカは同じ値を使用する必要があります。

フックの stdout と stderr はオーケストレーターのログに表示されるため、そこにシークレットを含めないでください。

セッションがキューに入ったままの場合、オーケストレーターの `/healthz` ボディをチェックしてキュー数を確認し、[**Cloud environments** 管理ページ](https://claude.ai/admin-settings/cloud-environments)で環境の **Activity** タブを開きます。失敗したセッションをそこで展開してスポーンエラーを確認し、**Retry** を選択して再要求してください。

#### 再開したセッションが Queued のままになる、または Failed と表示される場合の修正

再開したセッションが **Queued** のままになる、**Failed** と表示される、またはそれらのセッションでフックがタイムアウトする場合、原因の 1 つとして、フックがセッション ID でワークロードの名前付けや重複排除を行っていることが考えられます。セッションは、ランナーが終了した後にユーザーがそのセッションにメッセージを送信すると再開されます。たとえば、各ワークロードの名前を次のように作成するフックを考えます。

```bash theme={null}
name="runner-${CLAUDE_RUNNER_SESSION_ID}"
```

1. セッションの最初のスポーン要求で、フックはその名前でワークロードを作成し、ランナーが起動します
2. ランナーが終了し（たとえば [`--release-idle-session-min`](#make-on-demand-runners-exit-when-idle) の後）、その後ユーザーがセッションを再開します
3. セッションの次のスポーン要求は同じセッション ID と新しいオーダー ID を持つため、フックは同じ名前を作成します
4. ランナーの終了時に何もワークロードを[削除](#make-on-demand-runners-exit-when-idle)しなかったために、最初の要求のワークロードがプラットフォームにまだ残っている場合、フックは新しいワークロードを作成せず、ランナーは起動しません
5. そのセッションに対する以降のスポーン要求もすべて同じ結果になります

自分のフックを開き、ワークロードがすでに存在する場合（たとえばプラットフォームが重複した名前を拒否した場合）にどう動作するかを確認してください。

次の表は、フックの応答と、再開したセッションが **Activity** タブに表示する内容を示しています。

| ワークロードが存在する場合のフックの動作 | **Queued** が **Failed** に変わるタイミング | スポーンエラー |
| :- | :- | :- |
| 何も作成せずに 0 で終了する | そのような要求が 10 回連続した後 | `runner did not register within ETA after max attempts` |
| 1 で終了する | そのような要求が 10 回連続した後 | フックの stderr の末尾、または stderr に何も書き込まなかった場合は `exit 1` |
| 2 以上で終了する | すぐに | フックの stderr の末尾、または stderr に何も書き込まなかった場合は `exit` とコード（`exit 2` など） |
| `--hook-timeout` の終了まで待機する | そのような要求が 10 回連続した後 | フックの stderr の末尾、または stderr に何も書き込まなかった場合は `spawn-runner hook timed out after 60000ms` |

最後の行のスポーンエラーの `60000` は、ミリ秒単位の `--hook-timeout` です。フックが `--hook-timeout` の終了まで待機した場合、オーケストレーターのログにも `timed out after` の行が記録されます。

フックを修正するには、[フックコントラクトのルール 1](#the-spawn-runner-hook) で求められているとおり、各名前やキーを `CLAUDE_RUNNER_ORDER_ID` から作成します。この例では、名前は次のようになります。

```bash theme={null}
name="runner-${CLAUDE_RUNNER_ORDER_ID}"
```

フックが待機する場合は、待機するフックは[そのオーケストレーターの次のフックを遅らせる](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#orchestrator-cli-flags)ため、ワークロードを送信した時点で終了するようにも変更してください。フックを変更した後、**Activity** タブで停滞している各セッションのステータスを確認します。

* **Queued**：セッションは次のスポーン要求を自動的に受け取ります
* **Failed**：Owner としてそのセッションで **Retry** を選択するか、ユーザーにセッションへ新しいメッセージを送信してもらいます

#### オンデマンドランナーをアイドル時に終了させる

デフォルトでは、フックが起動したランナーはセッションのターンが終了しても終了しないため、送信したワークロードは実行され続けます。ランナーを終了させるには、フックから次の[ランナーフラグ](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#runner-cli-flags)を渡すようにします。

| フラグ（値の例） | 渡す対象 | 動作 |
| :- | :- | :- |
| `--release-idle-session-min 30` | フックが起動するすべてのランナー | ランナーは指定した分数アイドル状態が続くとセッションを解放し、その後 0 で終了します。セッションはユーザーが次のメッセージを送信すると再開されますが、[プッシュされていなかった作業は失われます](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#resumed-sessions-lose-unpushed-work)。セッションが実行したままにしたプロセスについては、[セッションを保持](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#keep-an-idle-session-while-its-processes-run)してください。 |
| `--kill-session-after-min 480` | フックが起動するすべてのランナー | 各セッションをその分数に制限します。[アイドルとしてカウントされないセッション](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#some-sessions-don’t-count-as-idle)に対するバックストップとして機能するため、想定される最長のセッションより大きい値を設定してください。 |
| `--exit-if-unused-min 60` | スタンバイランナー（事前ウォーミング要求に対してフックが起動するもの） | セッションを一度も受け取らないスタンバイは、その分数が経過すると終了します。[`--min-idle`](https://code.claude.com/docs/ja/self-hosted-environments-reference#orchestrator-cli-flags) を設定している場合、スタンバイが余剰でない限り代わりのランナーが起動されるため、ブート時間を十分に上回る値を使用してください。 |

ランナーが終了したらワークロードを削除してください。たとえば、Kubernetes Job に `ttlSecondsAfterFinished` を設定するか、VM の起動スクリプトでその後に VM を削除するようにします。

#### バックグラウンドプロセスの出力をファイルに送る

`spawn-runner` フックがプロセスをバックグラウンドで実行したままにする場合は、そのプロセスの出力を、フックのユーザーが作成できるファイルに送ってください。たとえば、プロセスを開始するコマンドに、`&` より前の位置で `>> "$HOME/claude-runner.log" 2>&1` を追加します。次のフックの行はリダイレクトの位置を示しており、`your-background-command` はフックがバックグラウンドで実行するコマンドの代わりです。

```bash theme={null}
your-background-command >> "$HOME/claude-runner.log" 2>&1 &
```

リダイレクトがない場合、プロセスはフックの stdout と stderr に書き込みます。

* フックの終了から約 1 秒後、オーケストレーターは `exited, but a process it started still has the hook's stdout or stderr open` をログに記録します。その行以降、オーケストレーターはその出力をさらに最大 64 KB まで `[runner:hook:spawn-runner:after-exit jti=<order id>]` の下にログとして記録し、残りは破棄します。
* オーケストレーターが終了すると、プロセスによるそこへの書き込みは失敗します。

フック自体が起動するランナーは、[環境シークレット](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)を保持するオーケストレーターホスト上でセッションを実行します。

v2.1.305 より前は、終了済みのフックでも、そのフックが開始したプロセスがフックの stdout または stderr を開いている間は [`--hook-timeout`](https://code.claude.com/docs/ja/self-hosted-environments-reference#orchestrator-cli-flags) に達し、次のように表示されていました。

* **Activity タブ**（失敗したセッションのスポーンエラー内）：`spawn-runner hook timed out after 60000ms`、またはフックの stderr の最後の行。
* **オーケストレーターのログ**：`timed out after 60000ms, sending SIGTERM to process tree`。

#### ランナーを待たずにフックを終了する

すべてのオンデマンドランナーがフックの開始から約 60 秒後に停止し、同じセッションに対してフックが再び実行される場合は、フックがランナーを待機していないか確認してください。この 60 秒はデフォルトの [`--hook-timeout`](https://code.claude.com/docs/ja/self-hosted-environments-reference#orchestrator-cli-flags) であるため、独自の値を設定している場合は、フックの開始からその時間が経過した時点でランナーが停止します。

オーケストレーターのホスト上で `claude self-hosted-runner` を起動し、フォアグラウンドまたは `wait` でそれを待機するフックは、`--hook-timeout` の終了時点でまだ実行中です。その場合、オーケストレーターはフックとその配下で実行されているプロセス（そのランナーとセッションの Claude プロセスを含む）を停止するため、実行中のターンは中断されます。

* **タイムアウトがランナーを停止させていることを確認するには**：オーケストレーターのログで、すべてのスポーン要求について `timed out after 60000ms, sending SIGTERM to process tree` が記録されていないか確認します。`60000` はミリ秒単位の `--hook-timeout` です。
* **修正するには**：フックでランナーをプラットフォームに送信し、0 で終了するようにします。代わりに `--hook-timeout` を引き上げても、ランナーが停止するのが遅くなるだけです。

#### シェルフックで一時的な失敗を再試行可能なままにする

`set -e` を使用するシェルフックでは、再試行で解消できたはずの失敗によってセッションがブロックされることがあります。フックは失敗したコマンドで停止し、そのコマンド自体のステータスで終了します。オーケストレーターはそのステータスに終了コードコントラクトを適用します。多くの失敗は 2 以上のステータスを返します。たとえば、コマンドがインストールされていない場合の `127` や、HTTP エラー時の `curl --fail` による `22` などです。そのため、これらは最初の失敗でセッションをブロックします。

フックがすでにブロックしたセッションは、ユーザーが新しいメッセージを送信するか、[Owner](https://code.claude.com/docs/ja/cloud-environments.md#organization-shared-environments) が環境の **Activity** タブでそのセッションに対して **Retry** を選択するまで、ブロックされたままです。

このような失敗を代わりに終了 1 にするには、フックの `#!` 行の直下、失敗する可能性のあるものより上に次の行を配置します。

```bash theme={null}
set -e
PERMANENT=; permanent() { printf '%s\n' "$*" >&2; PERMANENT=1; exit 2; }
trap 'rc=$?; [ "$rc" -eq 0 ] || [ -n "${PERMANENT:-}" ] || exit 1' EXIT
```

これらの行はフックの残りの部分の動作を変更するため、追加した後、以下の各パターンについてフックを確認してください。

* **単独の `exit 2` 以上**：trap が設定されていると、これは終了 1 になります。どの再試行でも修正できないエラーの場合は、代わりに理由を付けて `permanent` を呼び出します（例：`permanent "namespace claude-runners does not exist"`）。`$( )`、`( )`、またはパイプの内部ではなく、メインシェルで呼び出してください。
* **`exec`**：フックの最後のコマンドを `exec` で開始しないでください。`exec` はシェルを置き換えるため、trap が実行されません。
* **2 つ目の `EXIT` trap**：2 つ目の `trap ... EXIT` は 1 つ目を置き換えるため、2 つを 1 つの trap にマージしてください。クリーンアップコマンドを `rc=$?;` の直後に配置し、それぞれの末尾に `|| true;` を付けます。これにより、クリーンアップは成功時だけでなく失敗時にも実行され、失敗したクリーンアップコマンドはフックの終了ステータスを設定しません。次のマージされた trap はその形を示しており、`your-cleanup-command` は独自のコマンドに置き換えてください。

  ```bash theme={null}
  trap 'rc=$?; your-cleanup-command || true; [ "$rc" -eq 0 ] || [ -n "${PERMANENT:-}" ] || exit 1' EXIT
  ```
* **失敗が許容されるコマンド**：フックが以前 `set -e` を使用していなかった場合、ゼロ以外を返す最初のコマンドで停止するようになります。たとえば、何も見つからない検索などです。フックが結果に基づいて動作する場合は、そのコマンドを `if` の条件にしてください。結果を無視する場合は、コマンドの後に `|| true` を付けてください。
* **ワークロードを送信するコマンド**：その後に `|| true` を付けないでください。`|| true` を付けると、プラットフォームが送信を拒否した場合（たとえばクォータ超過）でもフックは 0 で終了し、セッションは起動されなかったランナーを待ち続けます。

  [フックの最初のルール](#the-spawn-runner-hook)にあるとおり、ワークロードには `CLAUDE_RUNNER_ORDER_ID` に基づいた名前を付けてください。そうすると、「既に存在する」という応答は同じ要求の再配信を意味するため、その応答だけを成功として扱います。それ以外の場合は、応答を stderr に出力して終了 1 にするか、どの再試行でも修正できない場合は `permanent` を呼び出します。次の例は `kubectl create` でこれを行うもので、`job.yaml` にはワークロードのみが含まれています。

  ```bash theme={null}
  if ! out=$(kubectl create -f job.yaml 2>&1); then
    case "$out" in
      *AlreadyExists*) ;;
      *) printf '%s\n' "${out:-kubectl create failed}" >&2; exit 1 ;;
    esac
  fi
  ```

  これにより、オーケストレーターのログにそのメッセージが表示されます。フックが他のオブジェクトを作成する場合は、それぞれにオーダー ID に基づいた名前を付け、それぞれ個別のコマンドで作成し、同様に「既に存在する」という応答を成功として扱ってください。シークレットを保持するオブジェクトの場合は、コマンドの出力の代わりに固定のメッセージを出力してください。

trap が機能することを確認するには、`trap` 行の直下に、`no-such-command` などの存在しないコマンドを呼び出す行を追加します。シェルからフックファイルを実行し、`echo $?` が `1` を出力することを確認してから、その行を削除します。

#### スポーン要求が送信された理由を確認する

フックは各スポーン要求の理由を `CLAUDE_RUNNER_SPAWN_REASON` で受け取るため、`CLAUDE_RUNNER_SESSION_UUID` とあわせて、フックが実行された理由をログに記録できます。オーケストレーターに Claude Code v2.1.318 以降が必要です。未設定の場合があるため `"${CLAUDE_RUNNER_SPAWN_REASON:-}"` として読み取り、値にかかわらずランナーを起動してください。フックがこの値で分岐する場合は、Anthropic が値を追加する可能性があるため、デフォルトの分岐を残してください。

以前の要求の理由を確認するには、すべてのオーケストレーターレプリカのログで、`session=` と、セッションの `session_...` ID ではなく `CLAUDE_RUNNER_SESSION_UUID` を検索します。`ok session=` 行と `nack session=` 行には、`reason=` の後に `CLAUDE_RUNNER_SPAWN_REASON` の値が表示されます。未設定だった場合は `reason=-` と表示されます。

* **`[runner:orchestrator] ok session=`**：フックが 0 で終了した
* **`[runner:orchestrator] nack session=`**：オーケストレーターが失敗したスポーン要求を Anthropic に報告している

各値は、Anthropic がそのセッションについて最後に記録した原因のみを示し、履歴は示しません。

| 値 | 発生した内容 | 確認する内容 |
| :- | :- | :- |
| `session_created` | 新しいセッションに対する最初のスポーン要求です | 特にありません。セッションの最初の要求を見分けるためにこの値に頼らないでください。固定フリートランナーまたはスタンバイランナーがセッションを保持していた後は、フックが最初に受け取る要求が `runner_lost` を持つことがあるためです。 |
| `no_runner_registered` | 前の要求に対して `--expected-spawn-seconds` 以内にランナーが登録されず、Anthropic はその要求に対する失敗報告を記録しませんでした | セッションの以前の行に `stop: no nack for session=` または `nack failed session=` がある場合、失敗報告が記録されなかったことを意味します。その前にあるフックのエラーを読み、オーケストレーターが停止中だった場合は[オーケストレーターを停止または再起動する](#stop-or-restart-the-orchestrator)を参照してください。`ok session=` 行の後であれば、そのランナーが起動し、`--expected-spawn-seconds` 以内に登録されたかを確認してください。どのレプリカもその要求をログに記録していない場合は、オーケストレーターの再起動と `poll failed` 行を確認してください。 |
| `hook_failed` | オーケストレーターが、前の要求が失敗し再試行可能であることを報告しました。たとえば、フックが 1 で終了した場合や、`--hook-timeout` の終了時点でまだ実行中だった場合です。オーケストレーターがフックを実行せずに要求を Anthropic に返した場合（オーケストレーターの停止中など）も、値は同じです。 | この要求より前の、セッションの最後の `[runner:orchestrator] nack session=` 行または `stop: handing back session=` 行を探します。オーケストレーターが送信したスポーンエラーは `reason=` の値の後に続き、後続の行にまたがる場合があります。`handing back session=` 行は、オーケストレーターが停止中でフックを実行しなかったことを意味するため、フック側で修正すべき点はありません。 |
| `runner_lost` | セッションを保持していたランナーが Anthropic への報告を停止した、登録解除された、または削除されました | ノードの退避、メモリ不足による強制終了、スポットインスタンスの回収、独自のロールアウトやスケールダウンなど、ランナーを停止させた原因や Anthropic から切断した原因を特定してください |
| `runner_reported_failure` | 前のランナーが、そのランナー上でセッションが失敗したことを報告しました（チェックアウト中など） | 前のランナーのログを読んでください。多くのセッションがこの値を受け取る場合は、イメージとリポジトリのセットアップを確認してください。 |
| `resumed` | セッションが一時停止されていて、再びランナーが必要になりました。たとえば、ランナーが [`--release-idle-session-min`](#make-on-demand-runners-exit-when-idle) に基づいてセッションを解放し、その後セッションが新しいメッセージを受け取った場合です。 | 特にありません |
| `requeued` | セッションがキューに戻されました。たとえば、Owner が **Retry** を選択した場合や、ブロックされたセッションが新しいメッセージを受け取った場合です | 同じセッションがこの値を受け取り続ける場合は、その `nack session=` 行のエラーを読んでください。フックが 0 で終了した場合は、ランナーのログを読んでください。 |
| `server_retry` | Anthropic が前の要求、またはランナー上でのセッションの開始を断念し、再試行しています。フックは失敗していません。 | 1 回の要求であれば対処は不要です。この値が 1 つのセッションまたは多くのセッションにわたって繰り返し現れる場合は、[Anthropic のアカウントチーム](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#report-an-issue)に報告してください。 |
| `prewarm` | 事前ウォーミング要求で、まだセッションはありません | 特にありません |

### オーケストレーターを停止または再起動する

実行中の `spawn-runner` フックを中断せずにオーケストレーターを停止または再起動するには、[`--shutdown-drain-sec`](https://code.claude.com/docs/ja/self-hosted-environments-reference#orchestrator-cli-flags) を指定して起動します。これにより、オーケストレーターは `SIGTERM` を受け取ると、実行中のフックに対して、設定した秒数まで完了するための猶予を与えます。値の選び方と、それに合わせたプロセススーパーバイザーの設定方法については、[`--shutdown-drain-sec` とオーケストレーターの停止タイムアウトのサイズ設定](#size-shutdown-drain-sec-and-the-supervisors-stop-timeout-for-the-orchestrator)を参照してください。

次の起動コマンドでは 70 秒を許容します。

```bash theme={null}
claude self-hosted-runner orchestrator \
  --environment-secret-file /etc/claude/environment-secret \
  --hooks-dir /etc/claude/hooks \
  --shutdown-drain-sec 70
```

オーケストレーターは、すでに送信済みのポーリングとすべてのフックが完了した時点で終了します。`--shutdown-drain-sec` の秒数が経過すると、まだ実行中のフックは `SIGTERM` を受け取り、オーケストレーターは終了します。2 回目の `SIGTERM` または任意の `SIGINT` を受け取った場合も、待機せずに同じ動作をします。`[runner:orchestrator] stop summary:` を含むログ行には、フックとスポーン要求の数が、それぞれの終了の仕方ごとに集計されます。

`--shutdown-drain-sec` を指定していないオーケストレーターに `SIGTERM` または `SIGINT` を送信すると、実行中の各フックはすぐに `SIGTERM` を受け取り、フックが停止されたことは Anthropic に通知されません。その結果、ランナーが起動されなかったセッションは、Anthropic が[再要求する](#the-spawn-runner-hook)までキューに残る可能性があります。再要求は `--expected-spawn-seconds`（デフォルトは 120 秒）が経過した時点で行われます。

> [!NOTE]
>
> `--shutdown-drain-sec` には Claude Code v2.1.299 以降が必要です。それより古いバージョンでは、起動時に `error: unknown flag --shutdown-drain-sec` で終了します。

#### `--shutdown-drain-sec` とオーケストレーターの停止タイムアウトのサイズ設定

デフォルト設定では、[`--shutdown-drain-sec 70`](https://code.claude.com/docs/ja/self-hosted-environments-reference#orchestrator-cli-flags) と 85 秒の停止タイムアウトを使用します。つまり、Kubernetes では `terminationGracePeriodSeconds: 85`、systemd では `TimeoutStopSec=85` です。`--hook-timeout` を変更した場合は、両方を調整してください。

* **`--shutdown-drain-sec`**：`--hook-timeout` に 10 秒を加えた値以上。これにより、`SIGTERM` の直前に開始したフックも完了できます
* **停止タイムアウト**：`--shutdown-drain-sec` に 15 秒を加えた値以上。オーケストレーターは起動時にこの値をログに記録します。`shutdown drain:` を含む行を探してください。

プロセススーパーバイザーからは、オーケストレーターのプロセスのみに `SIGTERM` を 1 回だけ送信するようにしてください。2 回目の `SIGTERM` は `--shutdown-drain-sec` の待機を打ち切るためです。systemd のデフォルトの [`KillMode=control-group`](https://code.claude.com/docs/ja/self-hosted-environments-deploy#what-reaches-a-running-post-session-hook) をそのままにすると、フックも `SIGTERM` を受け取り、フックがワークロードを送信する前に終了する可能性があります。`KillMode` を変更する前に、`spawn-runner` フックがランナーをどのように起動するかを確認してください。

* **フックがワークロードをプラットフォームに送信して終了する場合**：オーケストレーターをユニットのメインプロセスとして実行し、`KillMode=mixed` を設定します。これにより、`SIGTERM` はそのプロセスのみに送信されます。
* **フックがオーケストレーター自身のユニット内のプロセスとしてランナーを起動する場合**：`KillMode=mixed` では、それらのランナーに `SIGTERM` が送信されません。代わりに systemd が後で `SIGKILL` を送信するため、ランナーはセッションをドレインせず、`post-session` フックも実行せずに終了します。

### オーケストレーターのヘルスエンドポイントをループバックのみで提供する

オーケストレーターの [`/healthz`](https://code.claude.com/docs/ja/self-hosted-environments-reference#health-endpoint) エンドポイントと [`/metrics`](https://code.claude.com/docs/ja/self-hosted-environments-reference#prometheus-metrics) エンドポイントを `127.0.0.1` のみで提供するには、[`--health-host 127.0.0.1`](https://code.claude.com/docs/ja/self-hosted-environments-reference#orchestrator-cli-flags) フラグを指定して起動します。どちらのエンドポイントも認証情報なしで応答し、デフォルトではオーケストレーターはすべてのネットワークインターフェースでこれらを提供します。このフラグを設定しても、オーケストレーターのループバックインターフェースを共有するプロセス（同じ Pod 内の別のコンテナなど）は引き続きこれらを読み取ることができます。

ネットワーク経由でヘルスポートに接続するクライアントは動作しなくなるため、フラグを設定する前に、Prometheus と Kubernetes のプローブをはじめとして、各クライアントを確認してください。

* **Prometheus**：Prometheus が別の Pod またはホストからオーケストレーターをスクレイプする場合は、フラグを設定せずに、独自のネットワーク制御でヘルスポートへのアクセスを制限してください。
* **Kubernetes のプローブ**：ヘルスポートに対する `httpGet` プローブと `tcpSocket` プローブを、`127.0.0.1` にリクエストする `exec` プローブに置き換えてください。Kubernetes は liveness プローブが失敗したコンテナを再起動します。

次の `exec` liveness プローブは、オーケストレーターのコンテナ内で `curl` を実行し、ポート `8080`（`--health-port` のデフォルト）の `/healthz` をリクエストします。そのため、イメージに `curl` が必要です。

```yaml theme={null}
livenessProbe:
  exec:
    command: ["curl", "-fsS", "--noproxy", "*", "127.0.0.1:8080/healthz"]
```

`curl` が `http_proxy` などのプロキシ変数を無視するように、`--noproxy "*"` オプションは残してください。

## モデルリクエストを Bedrock または Agent Platform に送信する

組織でモデルリクエストを自社の AWS または Google Cloud アカウント経由にする必要がある場合は、ランナーを [Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md) または [Google Cloud の Agent Platform（旧 Vertex AI）](https://code.claude.com/docs/ja/google-vertex-ai.md) 向けに設定します。これにより、ランナーが開始するセッションは、自社のクラウド認証情報を使用して自社のクラウドアカウント内のモデルを呼び出します。

ランナーは引き続き Anthropic にセッションをポーリングし、各セッションは引き続きイベントストリームを `api.anthropic.com` に送信します。イベントストリームにはプロンプト、応答、ツールの結果が含まれます。[利用条件と制限事項](https://code.claude.com/docs/ja/self-hosted-environments#availability-and-limitations)に記載されているプランの要件と Zero Data Retention の除外も引き続き適用されます。

セッションはランナーではなく環境にルーティングされ、再キューされたセッションや再開されたセッションは別のランナーで実行される場合があります。環境内のすべてのランナーを同じ方法で設定してください。開始する前に、[これらのプロバイダーでの違い](#what-differs-from-sessions-on-the-anthropic-api)を確認してください。

**1. クラウドアカウントと egress ルールを準備する**

モデルへのアクセス、範囲を限定したポリシーまたはロール、ネットワークアクセスを設定します。

* **Amazon Bedrock**：[ユースケースの詳細を送信](https://code.claude.com/docs/ja/amazon-bedrock.md#1-submit-use-case-details)してから、[IAM 設定](https://code.claude.com/docs/ja/amazon-bedrock.md#iam-configuration)に従ってポリシーを作成し、`bedrock:InvokeModel` と `bedrock:InvokeModelWithResponseStream` を、セッションが使用する推論プロファイルとその背後にある基盤モデルに限定します
* **Agent Platform**：[API を有効化](https://code.claude.com/docs/ja/google-vertex-ai.md#1-enable-agent-platform-api)し、[モデルへのアクセスをリクエスト](https://code.claude.com/docs/ja/google-vertex-ai.md#2-request-model-access)してから、[IAM 設定](https://code.claude.com/docs/ja/google-vertex-ai.md#iam-configuration)で説明されているカスタムロールを、`aiplatform.endpoints.predict` のみを含めて作成します
* **Egress**：egress ルールでプロバイダーのエンドポイントへの通信を許可します。[ネットワーク要件](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#network-requirements)を参照してください。セッションがこれらに到達できない場合、Claude Code はセッションにエラーが表示されるまで何時間も再試行を続けることがあります。

**2. セッションに範囲を限定した認証情報を与える**

ステップ 1 のポリシーまたはロールを、それ以外に何もできない ID にアタッチします。Claude Code が受け付ける方法については、[AWS 認証情報を設定する](https://code.claude.com/docs/ja/amazon-bedrock.md#2-configure-aws-credentials)と [GCP 認証情報を設定する](https://code.claude.com/docs/ja/google-vertex-ai.md#3-configure-gcp-credentials)を参照してください。

> [!WARNING]
>
> プロンプトインジェクションを含め、セッション内でコードを実行させることができる人は誰でも、認証情報が有効である限り、これらの認証情報をユーザーの費用負担で使用できます。Claude Code はセッション内で実行されるため、モデルの呼び出しに使用する認証情報はセッション内で読み取り可能である必要があります。
>
> Claude が実行するシェルコマンド、[Claude Code フック](https://code.claude.com/docs/ja/hooks.md)、stdio MCP サーバーはセッションの環境を継承し、Claude Code と同じユーザーとして実行されます。その結果、これらは認証情報の変数や認証情報ファイルを読み取ることができます。
>
> [デプロイを強化](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)すると、ホストの認証情報をセッションから遠ざけることはできますが、この認証情報を遠ざけることはできません。その背後にある ID には、ステップ 1 のポリシーまたはロール以外の権限を与えないでください。

選択した方法を、次のランナーの動作と照らし合わせて確認してください。

* **メタデータエンドポイント**：セッションに対して[クラウドメタデータエンドポイント](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)を完全に拒否すると、インスタンスプロファイルなど、そこから提供される認証情報も Claude Code に届きません。Amazon EKS の IAM Roles for Service Accounts（IRSA）や Workload Identity Federation の認証情報ファイルなど、ファイルベースの Web ID はこれに依存しません。
* **更新**：セッションは認証情報よりも長く存続する場合があるため、ファイルベースの Web ID など、自動的に更新される方法を使用してください
* **ラッパースクリプト**：[ラッパースクリプト](#provision-credentials-scoped-to-the-session-creator)がエクスポートする認証情報の値は Claude Code の実行中に更新されないため、長時間のセッションでは自動的に更新される方法を使用してください。Claude Code は環境から AWS 認証情報を読み取るため、ラッパーが他の作業のためにすでに AWS 認証情報をエクスポートしている場合、Claude Code はそれを使用してモデルリクエストに署名する可能性があります。

**3. ランナーの環境に 1 つのプロバイダーの変数を設定する**

コンテナ仕様やサービスユニットなど、ランナーの他の環境変数を設定している場所に、1 つのプロバイダーの変数のみを設定してから、ランナーを再起動します。例ではシェルのエクスポートとして示しています。[オンデマンドランナー](#on-demand-runners)の場合は、`spawn-runner` フックが起動するワークロードに設定します。

これらのランナーは [`--confine-repo-settings enforce`](https://code.claude.com/docs/ja/self-hosted-environments-deploy#harden-your-deployment) を指定して起動してください。このモードでは、コミットされた設定が警告対象となったリポジトリでのセッションを拒否するため、まずデフォルトの `warn` モードで実行し、ログに記録された内容を解消してください。

> [tab] Amazon Bedrock
>
> リージョンを自分のものに置き換えます。
>
> ```bash theme={null}
> export CLAUDE_CODE_USE_BEDROCK=1
> export AWS_REGION=us-east-1
> ```
>
> Claude Code がリージョンを解決する方法については、[Claude Code を設定する](https://code.claude.com/docs/ja/amazon-bedrock.md#3-configure-claude-code)を参照してください。Claude Code がリージョンに応じて使用する推論プロファイルのプレフィックスについては、[クロスリージョン推論プロファイルのプレフィックス](https://code.claude.com/docs/ja/amazon-bedrock.md#cross-region-inference-profile-prefixes)を参照してください。

> [tab] Google Cloud の Agent Platform
>
> リージョンとプロジェクト ID を自分のものに置き換えます。
>
> ```bash theme={null}
> export CLAUDE_CODE_USE_VERTEX=1
> export CLOUD_ML_REGION=global
> export ANTHROPIC_VERTEX_PROJECT_ID=YOUR-PROJECT-ID
> ```
>
> リージョンの選択については、[リージョンの設定](https://code.claude.com/docs/ja/google-vertex-ai.md#region-configuration)を参照してください。

**4. 変数がセッションに届いたことを確認する**

ホスト上の自分のシェルは別のプロセスであるため、セッション内から確認します。環境でセッションを開始し、Claude に次のコマンドを実行するよう依頼します。

```bash theme={null}
env | grep -E 'CLAUDE_CODE_USE_(BEDROCK|VERTEX)'
```

`CLAUDE_CODE_USE_BEDROCK` または `CLAUDE_CODE_USE_VERTEX` を `1` に設定する行が表示されれば、変数はセッションに届いています。両方が表示された場合、Claude Code は Amazon Bedrock を使用します。何も出力されない場合は、どちらも届いていません。

このコマンドが示すのは設定であり、トラフィックではありません。リクエスト自体を確認するには、クラウドアカウント自体のメトリクスまたはリクエストログで探してください。最初のメッセージが失敗した場合は、[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md#troubleshooting) または [Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md#troubleshooting) のトラブルシューティングを参照してください。

### Anthropic API 上のセッションとの違い

モデルリクエストを Amazon Bedrock または Google Cloud の Agent Platform に送信するセッションは、Anthropic API 上のセッションと次の点で異なります。

* **claude.ai からのポリシー**：[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)はこれらのセッションに届きません。Owner が Claude Code の管理者設定で設定する組織ポリシーも届かないため、Claude Code はセッション内でそれらを適用しません。依存するルールは、ランナーイメージの[管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)に記述してください。
* **アカウントのスキルとプラグイン**：これらのセッションは、各ユーザーの claude.ai アカウントで有効になっているスキルやプラグインをダウンロードしません。[各セッションの設定の組み立て方](#how-each-session’s-config-is-assembled)を参照してください。
* **ファイル**：claude.ai やモバイルアプリ、デスクトップアプリでセッションに添付されたファイルはセッションに届かず、Claude は [`SendUserFile` ツール](https://code.claude.com/docs/ja/tools-reference)でファイルを送り返すこともできません。代わりに、入力ファイルはリポジトリまたはランナー上に配置してください。
* **モデルの選択**：Anthropic のコントロールプレーンが各セッションのモデルを送信し、モデルが指定されずにセッションが開始された場合、Claude Code はそのプロバイダーのデフォルトを使用します。ランナーの環境で `ANTHROPIC_MODEL` や `ANTHROPIC_DEFAULT_MODEL` を使ってモデルを選択することはできませんが、エイリアスの解決先を固定することはできます。
  * **`ANTHROPIC_MODEL` と `ANTHROPIC_DEFAULT_MODEL`**：プロバイダーのページの例では `ANTHROPIC_MODEL` を設定していますが、ランナーはセッションに渡す環境からこれらを削除します。
  * **ファミリーごとの固定用変数**：[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md#4-pin-model-versions) と [Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md#5-pin-model-versions) の「モデルバージョンを固定する」に記載されている変数はセッションに届きます。これらは `opus` などのエイリアスの解決先を決定するものであり、完全なモデル ID の解決先を決定するものではありません。
* **アカウントで提供されていないモデル**：セッションが、モデル名を示すエラーでメッセージの処理に失敗する場合があります。開発者が選択できるモデル、「モデルバージョンを固定する」で説明されているバックグラウンドモデル、[auto モード](https://code.claude.com/docs/ja/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry)が使用する分類器モデルを有効にしてください。Amazon Bedrock では、それぞれをポリシーで許可してください。
* **Web 検索と fast mode**：[Web 検索](https://code.claude.com/docs/ja/tools-reference.md#websearch-tool-behavior)は Amazon Bedrock では利用できず、[fast mode](https://code.claude.com/docs/ja/fast-mode.md) はどちらのプロバイダーでも利用できません。プロバイダーによって異なるその他の機能については、[プロバイダーによって異なる CLI 機能](https://code.claude.com/docs/ja/feature-availability.md#cli-capabilities-that-vary-by-provider)を参照してください。

## MCP サーバー

[MCP サーバー](https://code.claude.com/docs/ja/mcp.md)をすべてのセッションで利用できるようにするには、デスクトップへのインストール時と同じ `claude mcp add` コマンドを使って、イメージのビルド時に追加します。ランナーがコンテナではなくベアプロセスの場合は、ホスト上でランナーのユーザーとして同じコマンドを実行してから、ランナーを再起動します。ランナーはホストの設定を起動時に一度だけ読み込むためです。`--scope user` フラグは必須です。デフォルトのローカルスコープはディレクトリごとのキーの下に書き込みますが、ランナーはこのキーをセッションに引き継ぎません。たとえば、Dockerfile では次のようにします。

```dockerfile theme={null}
RUN claude mcp add --scope user sidecar -- /usr/local/bin/mcp-sidecar
RUN claude mcp add --scope user --transport http internal http://mcp-gateway.svc.cluster.local:8080
```

ランナーは起動時に一度だけホストの設定のスナップショットを取得します。スナップショットは、`~/.claude/` の中ではなくその隣にあるホストの `.claude.json` から `mcpServers` キーを取得し、ランナーはそのキーだけを各セッションの分離された設定に引き継ぎます。アカウントの状態とプロジェクト履歴は破棄されます。サーバーがセッションに届いたことを確認するには、その環境でセッションを開始し、Claude に MCP ツールの一覧を表示するよう依頼します。また、取得したエントリの `type` をランナーが認識できない場合、ランナーは起動時に警告をログに記録してそのエントリを破棄するため、そのサーバーがセッションに存在しない理由を確認できます。`SELF_HOSTED_RUNNER_HOST_CONFIG_DIR` が設定されている場合、ランナーは代わりにそのディレクトリから `.claude.json` を読み込むため、この変数を空のディレクトリに向けると MCP の引き継ぎも無効になります。

Claude Code は、ほかのソースからも MCP サーバーを読み込みます。

* 標準のシステムパスにあるエンタープライズスコープの[管理 MCP ファイル](https://code.claude.com/docs/ja/managed-mcp.md)：Linux のランナーホストでは `/etc/claude-code/managed-mcp.json`、macOS のホストでは `/Library/Application Support/ClaudeCode/managed-mcp.json` です。優先順位のルールについては、[managed-mcp.json による排他的な制御](https://code.claude.com/docs/ja/managed-mcp.md#exclusive-control-with-managed-mcp-json)を参照してください。

  このファイルがランナーホスト上にある場合、Claude Code は、[いくつかの例外](https://code.claude.com/docs/ja/managed-mcp.md#exclusive-control-with-managed-mcp-json)を除き、claude.ai のコネクタを含め、Anthropic のコントロールプレーンが配信する MCP サーバーをスキップします。どのサーバーがスキップされたかを確認するには、セッションの子プロセスの stderr に出力される警告を探してください。ランナーはこの警告を `debug` ログレベルで記録します。

  v2.1.229 より前は、これらのセッションは起動時に `You cannot dynamically configure MCP servers when an enterprise MCP config is present` というメッセージを出して終了していました。
* ランナーホスト上の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)にある [`managedMcpServers`](https://code.claude.com/docs/ja/settings-reference#managedmcpservers) キー：排他的な制御を行わずに HTTP および SSE サーバーを提供するため、ほかのソースからのサーバーも引き続き読み込まれます。Claude Code v2.1.259 以降が必要です。
* `<repo>/.mcp.json`：プロジェクトスコープです。[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories)のスレッド以外では、このファイルをリポジトリにコミットすると、そのサーバーはクラウドセッションで自動承認されます。複数のリポジトリを含むセッションでは、[読み込まれるのは最大 1 つのリポジトリのファイルのみです](#repository-settings-in-sessions-with-several-repositories)。[`--trust-workspace false`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) を指定すると、ホストの `~/.claude/settings.json` にある [`enabledMcpjsonServers`](https://code.claude.com/docs/ja/settings-reference#enabledmcpjsonservers) など、リポジトリがコミットしていない設定で承認されている場合を除き、セッションはこのファイルのサーバーをスキップします。Claude Code v2.1.319 以降が必要です。
* ラッパースクリプトから指定する [`--mcp-config`](https://code.claude.com/docs/ja/cli-reference#cli-flags) ファイル：`exec "$CLAUDE_RUNNER_CLAUDE_BIN" "$@" --mcp-config /etc/claude/mcp.json` のように、`"$@"` の後にフラグを追加します。セッションに配信されるサーバーがセッションの途中で更新されたときにもこのファイルのサーバーを実行し続けるには、`exec` のように、ラッパーから子プロセスに[環境全体](#wrapper-scripts)を渡すようにしてください。v2.1.299 より前は、このファイル内の stdio、HTTP、SSE サーバーは、それらを指定していない最初の更新の時点でシャットダウンしていました。

組織でコネクタ配信が有効になっている場合、Anthropic のコントロールプレーンは、claude.ai で設定したコネクタを、サーバーが提供する MCP 設定を通じて対話的に作成されたセッションに配信します。この配信は `api.anthropic.com` を経由します。[CLI からのディスパッチ](https://code.claude.com/docs/ja/self-hosted-environments-testing.md#run-the-test-loop)のようにプログラムで作成されたセッションには、コネクタは配信されません。そうしたセッションには、このセクションで挙げたほかのいずれかのソースを通じて MCP サーバーを提供してください。子プロセスの OAuth トークンにはコネクタを直接取得するためのスコープが含まれていないため、子プロセスが自らその取得を試みることはありません。配信はサーバー主導で行われます。

> [!NOTE]
>
> コネクタを受け取ったセッションでは、ホストの `.claude.json` またはリポジトリの `.mcp.json` にある同じ名前のサーバーは接続されません。両方を使用するには、自分のサーバーに別の名前を付けてください。

`settings.json` には MCP サーバーの定義は含まれず、設定スキーマにはトップレベルの `mcpServers` フィールドはありません。管理設定では、代わりに [`managedMcpServers`](https://code.claude.com/docs/ja/settings-reference#managedmcpservers) キーでサーバーを提供してください。

セッションはランナーの環境を継承するため、ランナーで [`ENABLE_TOOL_SEARCH`](https://code.claude.com/docs/ja/mcp#scale-with-mcp-tool-search) を設定すると、そのランナーが起動するすべてのセッションで MCP ツール検索を制御できます。値については MCP のページで説明しています。

### 最初のターンの前に MCP サーバーを待機する

セルフホストのセッションは、まだ接続中の MCP サーバーを、2 つの異なる時点で短時間待機します。待機時間内に接続できなかったサーバーのツールは最初のターンの開始時には存在しませんが、ユーザーが何も操作しなくても後で利用可能になります。2 つの待機は次のとおりです。

* **セッションの起動時**：ツールの一覧が最初に取得される前に、セッションは、エントリで [`alwaysLoad: true`](https://code.claude.com/docs/ja/mcp#exempt-a-server-from-deferral) を設定した HTTP または SSE サーバーを、またはランナーの環境で [`MCP_CONNECTION_NONBLOCKING=0`](https://code.claude.com/docs/ja/env-vars) を設定した場合はすべてのサーバーを、デフォルトで最大 5 秒間待機します。それ以外の場合、HTTP および SSE サーバーはバックグラウンドで接続します。ここで待機している間、セッションの初期化は遅くなります。[`MCP_CONNECT_TIMEOUT_MS`](https://code.claude.com/docs/ja/env-vars) で 5 秒のデフォルトを変更できます。
* **最初のターン**：メッセージが届いた後、最初のターンはまだ接続中の stdio サーバーを最大 2 秒間待機します。ここで待機している間、最初の応答は遅くなります。この待機時間を変更するには、ランナーの環境で [`CLAUDE_CODE_MCP_STARTUP_WAIT_MS`](https://code.claude.com/docs/ja/env-vars) を設定します。待機の対象となるサーバーは変わりません。Claude Code v2.1.274 以降が必要です。

`claude mcp add` には `alwaysLoad` フラグはありません。このキーを設定するには、代わりに `claude mcp add-json` でサーバーを追加します。このコマンドはサーバーの JSON でキーを受け取り、`.claude.json` に書き込みます。Dockerfile では次のようにします。

```dockerfile theme={null}
RUN claude mcp add-json core '{"type":"http","url":"https://mcp.example.com/mcp","alwaysLoad":true}' --scope user
```

後のターンでもサーバーのツールが表示されない場合は、[MCP サーバー](#mcp-servers)で説明しているとおり、サーバーがそもそもセッションに届いているかどうかを確認してください。

### 組み込みのセッションツールをオフにする

Anthropic のコントロールプレーンは、Claude Code Remote という名前の独自の MCP サーバーをクラウドセッションに接続します。Claude はこのサーバーのツールを使用して、[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)の作成、ほかのクラウドセッションの開始と操作、リポジトリの追加、プルリクエストのアクティビティの追跡を行います。

サーバー全体をオフにするには、設定に[サーバーレベルの拒否ルール](https://code.claude.com/docs/ja/permissions.md#mcp)を追加します。コントロールプレーンは、セッションの作成方法に応じて、3 つの名前のいずれかでサーバーを登録します。Claude Code はルール内の名前を大文字と小文字も含めて完全一致で照合するため、次のように名前ごとに 1 回ずつルールを記述してください。

```json theme={null}
{
  "permissions": {
    "deny": [
      "mcp__Claude_Code_Remote",
      "mcp__claude-code-remote",
      "mcp__bf7c680d-5fdc-5ef4-b4a0-abadb619bf0a"
    ]
  }
}
```

サーバー全体を指定するルールは、サーバーに後から追加されるツールにも適用されます。1 つのツールだけをオフにして残りを維持するには、`mcp__Claude_Code_Remote__add_repo` のように、各ルールにアンダースコアを 2 つとツール名を付け加えます。ツールを削除するのではなく、サーバーの接続そのものをブロックするには、代わりに 3 つの名前を `mcp__` プレフィックスなしで [`deniedMcpServers`](https://code.claude.com/docs/ja/managed-mcp#policy-based-control-with-allowlists-and-denylists) の下に `serverName` エントリとして追加します。

ランナーを変更せずにセッションに適用するにはルールを[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)に、それ以外の場合はランナー上の `~/.claude/settings.json` に記述します。[モデルリクエストを Bedrock または Agent Platform に送信する](#send-model-requests-to-bedrock-or-agent-platform)ランナー、または Claude Tag のチャネルセッションを提供するランナーでは、サーバー管理設定がそれらのセッションに届かないため、このファイルを使用してください。ランナー上の設定がセッションにどのように反映されるかについては、[権限とツールの承認](#permissions-and-tool-approval)で説明しています。

ルールが有効になったことを確認するには、その環境でセッションを開始し、Claude に MCP ツールの一覧を表示するよう依頼します。Claude Code は拒否されたツールを Claude のコンテキストから削除するため、拒否されたツールは回答に含まれません。

> [!NOTE]
>
> `managed-mcp.json` ファイル、`disableSideloadFlags` 設定、または `allowedMcpServers` リストで `claude-code-remote` サーバーをブロックしても、新しいセッションでは引き続きそのリポジトリツールが読み込まれます。これには `add_repo`、`check_repo_access`、`list_repos`、`register_repo_root` が含まれる場合があります。これらを削除するには、このセクションの拒否ルールを追加してください。Claude Code v2.1.301 以降が必要です。

## セッションに作業をプッシュするよう促す

Anthropic ホストセッションは [`Stop` フック](https://code.claude.com/docs/ja/hooks#stop)（Claude Code フック。Claude が応答を終了するときに実行）を実行し、Claude にその作業をコミットしてプッシュするよう促します。ランナーはそれをインストールしません。それなしで、コミットされていない変更で終了するセッションはその作業をランナーのディスク上のみに残し、claude.ai/code の **Create PR** ボタンはブランチがリモートに存在するまで非アクティブなままです。

以下の参照実装には 2 つの部分があります。設定ブロックを `~/.claude/settings.json` にランナーホストにマージし、スクリプトを `~/.claude/hooks/stop-hook-nudge.sh` にランナーホストに保存して実行可能にします。

```json theme={null}
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "timeout": 10,
            "command": "\"$CLAUDE_CONFIG_DIR/hooks/stop-hook-nudge.sh\""
          }
        ]
      }
    ]
  }
}
```

```sh theme={null}
#!/bin/sh
# セルフホストランナー用の Stop フック参照実装。
#
# プロジェクトディレクトリにコミットされていない変更または
# プッシュされていないコミットがある場合、ターンごとに 1 回 Claude を促します。
# これにより、アイドルセッションがリリースされるときに作業が失われず、
# claude.ai/code の "Create PR" ボタンが点灯します。
#
# ランナーレベル（リポジトリ変更なし）：このファイルを
# ランナーホストの ~/.claude/hooks/ にドロップし、
# 付属の Stop フック設定ブロックを ~/.claude/settings.json にマージします。
# ランナーは両方をすべてのセッションにシードします。
# リポジトリレベルの代替：<repo>/.claude/hooks/ にコミットし、
# settings.json コマンドパスを $CLAUDE_PROJECT_DIR/.claude/hooks/ に変更します。
#
# stdin：フック JSON ペイロード（https://code.claude.com/docs/en/hooks を参照）
# stdout：{"decision":"block","reason":"..."} で促すか、何もなしで停止を許可。

# 再入力ガード：ハーネスはブロック後に Stop フックを再呼び出しするときに
# stop_hook_active=true を設定します。ターンごとに 1 回だけ促すようにベイルします。
# ハーネスはコンパクト JSON（コロン後にスペースなし）を発行します。
# このパターンはそれに依存します。スペース許容チェックが必要な場合は jq を使用します。
in=$(cat)
case "$in" in *'"stop_hook_active":true'*) exit 0 ;; esac

d="$CLAUDE_PROJECT_DIR"

# 強化：このスクリプトは Claude Code の Bash サンドボックスの外で実行されるため、
# その git 呼び出しは、チェックアウトの git 設定で指定されたプログラムを
# 起動できる一部の機能をスキップします。すべてをスキップするわけではないため、
# サンドボックスだけに頼らないでください。
GIT_OPTIONAL_LOCKS=0
export GIT_OPTIONAL_LOCKS
git() { command git -c core.fsmonitor= -c core.hooksPath=/dev/null "$@"; }

# git リポジトリではない → 促すものはありません。
git -C "$d" rev-parse --git-dir >/dev/null 2>&1 || exit 0

# リモートがない → "リモートにプッシュ" は満たせません。ベイルします。
[ -z "$(git -C "$d" remote 2>/dev/null)" ] && exit 0

# コミットされていない変更（ステージ、アンステージ、または未追跡）。
# .claude/ 全体を除外します。オペレーターシード設定と CLI 書き込み
# ランタイム状態（スケジューラロック、worktree、ルーティン状態）
# がそこに存在し、どちらも「モデルがプッシュする必要がある
# コミットされていない作業」ではありません。
s=$(git -C "$d" status --porcelain --ignore-submodules=dirty -- . ':(exclude).claude/' 2>/dev/null)
if [ -n "$s" ]; then
  printf '{"decision":"block","reason":"There are uncommitted changes in the repository. Please commit and push these changes to the remote branch."}'
  exit 0
fi

# プッシュされていないコミット。HEAD 上のコミット数を数えます。
# リモート追跡参照または FETCH_HEAD から到達不可。これは
# 以下に対して均一に機能します。
#   - init+fetch チェックアウト（ランナーデフォルト：FETCH_HEAD のみ存在）
#   - クローンベースのチェックアウト（origin/* が存在）
#   - ランナーデフォルト：子プロセスはセッションの結果ブランチで開始します。
#     ランナーはチェックアウト後にそれを作成します。
#   - デタッチされた HEAD。カスタムセットアップがそのブランチ作成をスキップする場合
# 参照ポイントがまったくない場合（フェッチされたことがない）、
# 読み取り専用のターンで偽陽性を出すのではなく静かに留まります。
base=""
git -C "$d" rev-parse --verify -q FETCH_HEAD >/dev/null && base="FETCH_HEAD"
if [ -z "$base" ] && [ -z "$(git -C "$d" for-each-ref --count=1 refs/remotes/origin 2>/dev/null)" ]; then
  exit 0
fi
# shellcheck disable=SC2086  # $base は "" または "FETCH_HEAD"。意図的なワード分割
unpushed=$(git -C "$d" rev-list HEAD --not $base --remotes=origin --count 2>/dev/null) || unpushed=0
if [ "$unpushed" -gt 0 ]; then
  # ブランチ名は信頼できるテキストではないため、メッセージには含めません。
  # $unpushed は git rev-list によるカウント、または 0 です。
  # -q を指定すると、symbolic-ref はデタッチされた HEAD で 1 を返して終了します。
  git -C "$d" symbolic-ref -q HEAD >/dev/null 2>&1
  if [ $? -eq 1 ]; then
    printf '{"decision":"block","reason":"There are %s unpushed commit(s) on a detached HEAD. Please create a branch and push it to the remote repository."}' "$unpushed"
  else
    printf '{"decision":"block","reason":"There are %s unpushed commit(s) on the branch checked out in the project directory. Please push these changes to the remote repository."}' "$unpushed"
  fi
  exit 0
fi

exit 0
```

フックはセッション終了前に Claude にコミットしてプッシュするよう促し、ディレクトリが git リポジトリではないか、リモートがない場合は静かに留まります。複数のリポジトリを含むセッションについては、[`$CLAUDE_PROJECT_DIR` が指すもの](#repository-settings-in-sessions-with-several-repositories)を参照してください。

Stop フックは Claude に促すだけです。コミットとプッシュを機能させるには、以下を設定します。

* **git ID**：ランナーイメージで `user.name` と `user.email` を設定するか、[`--configure-git`](https://code.claude.com/docs/ja/self-hosted-environments-deploy#let-the-runner-configure-git) を付けてランナーを起動します
* **プッシュ用の認証情報**：[Anthropic 管理の git](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) を使用するか、[イメージに git 設定を含める](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#ship-git-config-in-your-image)の説明に従って認証情報を提供します
* **再開されたセッションの場合**：環境内のすべてのランナーで [`--push-outcome-on-release`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) を設定します。これにより、再開されたセッションは、Claude がセッションのブランチにプッシュしたコミットから開始されます。このフラグの制限については、[再開されたセッションはプッシュされていない作業を失う](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#resumed-sessions-lose-unpushed-work)を参照してください。セルフホストの Agent Proxy を経由している場合は、フラグを設定する前に[セルフホストの Agent Proxy を経由する場合の Git と GitHub の制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#git-and-github-limits-behind-a-self-hosted-agent-proxy)を参照してください。

Stop フックが促すのは 1 ターンにつき最大 1 回です。コミットまたはプッシュが失敗しても、ターンは終了します。セッション内で git のエラーを探し、それが示す問題を修正してください。

大規模なチェックアウトでは、Stop フック設定の `timeout` を引き上げてランナーを再起動します。スクリプトの `git status` は `core.fsmonitor` をスキップするため、そこで設定された 10 秒より長くかかることがあります。タイムアウトしたフックは、促すことなくターンを終了します。

### サブモジュールと Stop フック

Stop フックは、各サブモジュールがどのコミットにあるかを確認しますが、その中のファイルは確認しません。

* **サブモジュール内の新しいコミット**：親リポジトリがそれを記録するまで Claude は促されます。`.gitmodules` でそのサブモジュールに `ignore = all` が設定されている場合でも同様です
* **サブモジュール内のコミットされていないファイル**：Claude は促されないため、その作業はランナーのディスク上にのみ残ります
* **サブモジュール内のプッシュされていないコミット**：Stop フックはそれらがプッシュされているかどうかを確認しないため、親が他の誰もフェッチできないコミットを指すことがあります

### 以前のバージョンの Stop フックスクリプトを置き換える

お手元の `stop-hook-nudge.sh` のコピーで `checked out in the project directory` というテキストを検索してください。このテキストが見つからない場合は、インストールしたすべての場所で、その古いコピーを今すぐ[最新のスクリプト](#prompt-sessions-to-push-their-work)に置き換えてから、ランナーを再起動してください。Stop フックの設定はそのまま維持してください。ただし、大きなチェックアウトの場合は `timeout` の値を引き上げてください。

チェックアウトにサブモジュールがある場合は、[現在のスクリプトがサブモジュールをどのように扱うか](#submodules-and-the-stop-hook)を確認してください。スクリプトを置き換えると、サブモジュール内のコミットされていないファイルに関するプロンプトは表示されなくなります。

> [!WARNING]
>
> フックは [Bash サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)の外で実行されるため、現在のスクリプトの git 呼び出しは、チェックアウトの git 設定で指定されたプログラムを起動できる一部の git 機能をスキップします。すべてをスキップするわけではありません。サンドボックスだけに頼らず、[デプロイを強化する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)の説明に従ってセッションを分離してください。

## 権限とツール承認

セルフホストセッションには接続されたターミナルがないため、未回答の権限プロンプトはユーザーが UI で応答するまでターンを停止させます。

Anthropic のコントロールプレーンは、各セッションのツールリストと権限ルールをワークペイロードとともに送信します。デフォルト設定では、`Bash` を含む日常的なツール呼び出しが事前承認されます。Accept edits モードでは、Claude はほとんどのクラウドセッションで、確認を求めずに [ほとんどのファイル編集を行う](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes) こともできます。何も事前承認していない呼び出しは、セッション UI を通じて権限プロンプトを表示します。

### ラッパーから権限モードを固定する

> [!NOTE]
>
> [ネットワーク送信トラフィックのデフォルト拒否](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#default-deny-egress)を適用したセッションコンテナと [強化セクション](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment) の残りを備えた環境でのみ、auto モードをピン留めします。ルーチンツール呼び出し（`Bash` ネットワークリクエストを含む）は、デフォルト事前承認ツールセットと auto モードの両方で人間のループなしで実行されるため、ネットワーク境界がそれらの呼び出しが到達できる場所を制限するものです。

claude.ai/code または別のクライアントがセッションの権限モードを設定するまでセッションを [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) で開始するには、ラッパースクリプトまたは [`command` フック](#command) から auto モードを固定します。ランナーは自身のフラグを引数としてラッパーを呼び出し、Claude Code はコマンドラインの最後の `--permission-mode` を適用するため、`"$@"` の後に自分のフラグを追加します。

```bash theme={null}
#!/bin/bash
exec "$CLAUDE_RUNNER_CLAUDE_BIN" "$@" --permission-mode auto
```

クライアントがモードを設定すると、追加したモードは適用されなくなります。これはランナー上でセッションが再起動した後も同様です。たとえば claude.ai/code は、モードのドロップダウンに Auto が表示されている場合、または誰かがそこでモードを選択した場合に、セッションの最初のメッセージでモードを設定します。

auto モードでは、分類器モデルがアクションの実行前にレビューを行い、拒否したものをブロックします。[拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions) がブロックする呼び出しは、どのモードでもブロックされたままです。

### 特定のツールを事前承認する

特定のツールを事前承認するには、ラッパースクリプトで `"$@"` の後にルールを指定した `--allowed-tools` を追加します。例えば `--allowed-tools "Bash(bazel *) Bash(yarn *) mcp__internal__*"` です。`--allowed-tools` や `--disallowed-tools` などのリストフラグは、上書きされるのではなく出現ごとに蓄積されるため、追加したルールはコントロールプレーンが送信するルールに加えて適用されます。絞り込むには `--disallowed-tools` を追加します。これは別のルールで許可されている場合でもツールを拒否します。

### 各セッションの設定がどのように組み立てられるか

セルフホストランナーは各セッションに独自の設定ディレクトリを提供し、このディレクトリはランナーが起動時に 1 回キャプチャするホストの `~/.claude/` のスナップショットからシードされます。ランナーイメージ内の `settings.json`、`CLAUDE.md`、フック、エージェント、コマンド、スキルは、ユーザーレベルのベースラインとしてセッションに適用されます。実行中のホストで設定を変更する場合、変更はランナーを再起動した後にのみ有効になります。

`SELF_HOSTED_RUNNER_HOST_CONFIG_DIR` を設定して別のパスからシードするか、空のディレクトリに指定してシーディングを無効にします。

セッションは次の設定ファイルも読み取ります。

* **プロジェクト設定**：[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories) のスレッド以外では、リポジトリにコミットされた `.claude/settings.json` は、ユーザーレベルのベースラインの上に重ねて適用されます。複数のリポジトリを含むセッションでは、[有効になるのは最大 1 つのリポジトリのファイルのみです](#repository-settings-in-sessions-with-several-repositories)。
* **管理設定**：セッションはランナーイメージの標準システムパスから [`managed-settings.json`](https://code.claude.com/docs/ja/settings#where-settings-live) を読み取ります。そのキーが [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) と一緒に適用されるかどうかについては、[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources) を参照してください。

これらのソースが適用される順序については、[設定の優先順位](https://code.claude.com/docs/ja/settings.md#settings-precedence) を参照してください。

> [!NOTE]
>
> [PR Steward](https://code.claude.com/docs/ja/pr-steward-setup.md#choose-the-environment-pr-steward-runs-in) のセッションでは、Claude Code はランナーから `CLAUDE.md` やルールファイルを一切読み込みません。これにはランナーイメージとリポジトリのチェックアウトの両方が含まれます。PR Steward はリポジトリの指示ファイルを [デフォルトブランチから](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository) 読み取るため、従わせたい内容はそこに記述してください。

Anthropic のコントロールプレーンがセッションに [Claude Code フック](https://code.claude.com/docs/ja/hooks.md) を提供する場合、ランナーはそれらを独自の設定の上ではなく隣に設定します。Claude Code v2.1.229 以降が必要です。それより古いランナーは提供されたフックを無視します。提供されたフックは `python3` を実行するため、[ランナーイメージ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#build-the-runner-image) に `python3` をインストールしてください。

* **どこに着地するか**：ランナーは提供された各フックスクリプトをセッションの設定ディレクトリの予約済み `hooks/.ccr-launcher/` サブディレクトリに書き込み、スクリプトを `--settings` で渡す別の設定ファイルに登録し、シードされた `settings.json` と `hooks/<name>` の独自のスクリプトを変更しないままにします。ランナーは各セッションの予約済みサブディレクトリを再作成し、`~/.claude/hooks/.ccr-launcher/` のホストコンテンツをセッションにシードしません。
* **誰がそれらを作成するか**：コントロールプレーンはセッションごとまたはサードパーティ入力からではなく、独自のデプロイメント内の固定定数からスクリプトを入力します。
* **何がそれらを管理するか**：[Claude Code が適用する管理設定](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources) です。そこで [`disableAllHooks`](https://code.claude.com/docs/ja/settings-reference#disableallhooks) を設定すると、提供されたフックは実行されません。また、それらは [`allowManagedHooksOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedhooksonly) が読み込んだままにするカテゴリーには含まれません。

ユーザーが自分でセッションを開始すると、Claude Code は [その claude.ai アカウントで有効になっているスキル](https://code.claude.com/docs/ja/skills.md#skills-in-cowork-and-cloud-sessions) をそのセッションの設定ディレクトリにダウンロードします。[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md) の実行ではオーナーのスキルは取得されず、[Bedrock または Agent Platform にモデルリクエストを送信する](#send-model-requests-to-bedrock-or-agent-platform) セッションはスキルを一切ダウンロードしません。これらのセッションで必要なスキルは、ランナーイメージに追加するか、[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories) のスレッド以外ではリポジトリの `.claude/skills/` にコミットしてください。

[Claude Tag](https://claude.com/docs/claude-tag/overview) セッション以外では、セルフホスト環境のセッションはデフォルトで [自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory) がオフの状態で実行されます。セッションをまたいで引き継ぐべき指示には、ランナーイメージまたはリポジトリ内の `CLAUDE.md` を使用してください。

ランナーによるホストの `~/.claude/` のスナップショットには `projects/` ディレクトリは含まれません。自動メモリのデフォルトの保存場所はこのディレクトリの下にあります。そこにメモリファイルを置いても、ランナーはそれらをセッションにシードせず、自動メモリがオンになることもありません。

#### Kubernetes の ConfigMap または Secret からシードする

Linux で Kubernetes の ConfigMap または Secret からセッションをシードするには、それをランナーの [ホスト設定ディレクトリ](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#environment-variable-only-settings)（デフォルトでは `~/.claude`）に読み取り専用でマウントします。そこにある `hooks/` や `skills/` などの Claude Code フォルダー、またはその配下にマウントすることもできます。Claude Code v2.1.339 以降が必要です。フックスクリプトの場合は、ボリュームに `defaultMode: 0755` を設定してください。セッションはボリュームのファイルを読み取れるため、認証情報はボリュームに含めないでください。

> [!WARNING]
>
> v2.1.339 以降に更新する前に、ホスト設定ディレクトリまたはその配下にマウントしている ConfigMap や Secret を確認してください。更新後、セッションはそこに含まれる設定、ルール、フック、`env` を使用します。ラッパースクリプトまたはフックがボリュームからセッションの `CLAUDE_CONFIG_DIR` にファイルをコピーまたはリンクする場合は、そこに存在しないファイルのみを追加するようにしてください。

### サーバー管理設定の取得に失敗したセッションを停止する

[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) を取得するセッションについて、その取得が失敗したときにセッションが開始しないようにするには、ランナーイメージ内の [`managed-settings.json`](https://code.claude.com/docs/ja/settings#where-settings-live) で [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/ja/settings-reference#forceremotesettingsrefresh) を `true` に設定します。組織にサーバー管理設定がないという Anthropic の API からの応答は、取得の成功として扱われます。

キーを追加する前に、その環境で Claude Tag チャネルセッションを実行しているか、Bedrock または Agent Platform にモデルリクエストを送信しているかを確認してください。

* **Claude Tag チャネルセッション**：Owner が [Claude Tag チャネルのルーティング先に設定している](https://code.claude.com/docs/ja/cloud-environments.md#set-the-environment-a-claude-tag-channel-uses) 環境のランナーでは、このキーを設定しないでください。Anthropic の API はこれらのセッションによるサーバー管理設定のリクエストを拒否するため、キーを設定するとこれらのセッションは開始に失敗します。これらのセッションのルールはランナーイメージの `managed-settings.json` に記述してください。これらのセッションも [このファイルは読み取ります](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies)。他のセッションでこのキーを使用するには、それらのセッションを別の環境で実行してください。
* **Bedrock または Agent Platform**：これらのプロバイダー上のセッションは [サーバー管理設定を取得しない](#what-differs-from-sessions-on-the-anthropic-api) ため、キーを設定するかどうかにかかわらず開始します。代わりに同じ `managed-settings.json` からルールを適用してください。

次の `managed-settings.json` はこのキーを設定します。

```json managed-settings.json theme={null}
{
  "forceRemoteSettingsRefresh": true
}
```

claude.ai の管理コンソールでもキーを設定している場合でも、このファイルでキーを設定してください。新しいセッションにはサーバー管理設定の [キャッシュされたコピー](https://code.claude.com/docs/ja/server-managed-settings.md#fetch-and-caching-behavior) がないため、コンソールでのみキーを設定した場合、セッションはまだそのキーを持っていません。その状態で取得が失敗すると、セッションは後の取得が成功するまでそれらの設定なしで実行されます。

設定の取得失敗がセッションが開始しなかった原因であることを確認するには、セッション内の [Claude Code の最後の出力](#keep-stdin-and-file-descriptor-3-attached) またはランナーのログを確認してください。そこには `Your organization requires remote managed settings to load, but they could not be loaded.` が含まれます。

### 複数のリポジトリを含むセッションでのリポジトリ設定

[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories) 内のスレッドでは、スレッドがどこで開始しても、どのリポジトリの `.claude/settings.json` もプロジェクト設定として有効にならず、どのリポジトリの `.mcp.json` やスキルも読み込まれません。これらのスレッドにスキルを提供するには、ランナーイメージに追加してください。

それ以外の複数のリポジトリを含むセッションでは、Claude Code はセッションの開始ディレクトリからプロジェクト設定を読み取るため、プロジェクト設定として有効になるのは最大 1 つのリポジトリの `.claude/settings.json` のみです。別のリポジトリのファイルで定義されたフックは実行されず、そのファイル内の拒否ルールは適用されず、その `env` も設定されません。

* **デフォルトである `--capacity 1` と組み込みのチェックアウトを使用する場合**: セッションは、リポジトリのリストにある最初のリポジトリで開始されます。そのリポジトリの `.claude/settings.json` がプロジェクト設定として有効になり、その [`.mcp.json`](#mcp-servers) が読み込まれますが、他のリポジトリのものは有効にならず、読み込まれません。
* **1 より大きい `--capacity`、または [`checkout` フック](#checkout) を使用する場合**：セッションはチェックアウトを含むセッションごとのディレクトリで開始します。どのリポジトリの `.claude/settings.json` もプロジェクト設定として有効にならず、どのリポジトリの `.mcp.json` も読み込まれず、フックコマンド内の [`$CLAUDE_PROJECT_DIR`](https://code.claude.com/docs/ja/hooks#reference-scripts-by-path) はチェックアウトではなくそのディレクトリになります。

各リポジトリの `CLAUDE.md` は、セッションがどこで開始しても読み込まれます。プロジェクトのスレッド以外では、そのスキルも読み込まれます。ランナーはすべてのリポジトリを [追加ディレクトリ](https://code.claude.com/docs/ja/permissions.md#additional-directories-grant-file-access-not-configuration) として Claude Code に渡します。プロジェクトのスレッド以外では、`enabledPlugins` キーと `extraKnownMarketplaces` キーも各リポジトリの `.claude/settings.json` から取得される場合があります。[`--trust-workspace false`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) を指定してランナーを起動した場合、Claude Code は両方のキーをスキップします。`enabledPlugins` のスキップには Claude Code v2.1.323 以降が必要です。

すべてのセッションでフックを実行したり権限ルールを適用したりするには、ランナーホストの `~/.claude/settings.json` に記述します。ランナーは、セッションがどこで開始しても、[ホストのファイルをすべてのセッションにシードします](#how-each-session’s-config-is-assembled)。`Read` ルールまたは `Edit` ルールのパスは、`//` による絶対パスまたは `~/` によるホーム相対の [パターン](https://code.claude.com/docs/ja/permissions.md#read-and-edit) として記述してください。それ以外のパターンは設定ソースまたは現在のディレクトリを基準とするためです。

### リポジトリコミット権限ルール

リポジトリコミット `permissions.allow` にベアな `"Edit"`、`"Write"`、または `"NotebookEdit"` エントリを入れないでください。ベアなファイルツールルールはパスに関係なくツールにマッチし、ワークスペースのみではなくホスト全体への書き込みを許可するため、ランナーの書き込みスコープ閉じ込めガードはセッションにフラグを立てます。[`--confine-repo-settings enforce`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) を使用すると、ログして続行する代わりにセッションのスポーンを拒否します。[強化セクション](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment) を参照してください。

ファイルツールルールの書き方は、それを記述する設定ファイルによって異なります。

* **リポジトリにコミットされた設定**：`"Edit(/**)"` のように、ルールをワークスペースにスコープします。単一の先頭スラッシュはプロジェクトルートからの相対パスです。
* **ランナーホストの `settings.json`**：ベアなファイルツールルールを使用できます。

`defaultMode` の `auto` はイメージ全体またはユーザーレベルの設定ファイルからのみ尊重されるため、チェックアウトされたリポジトリはそれ自体に auto モードを許可できません。クラウドセッションが受け入れるモードと完全なルール構文については、[権限モード](https://code.claude.com/docs/ja/permission-modes.md) を参照してください。

## 次のステップ

* [リファレンス](https://code.claude.com/docs/ja/self-hosted-environments-reference.md)：すべての CLI フラグ、環境変数、メトリック
* [セッション ID を検証する](https://code.claude.com/docs/ja/self-hosted-environments-identity.md)：ランナーの外のサービスからセッショントークンを検証
