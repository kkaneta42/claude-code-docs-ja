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

# エンタープライズネットワーク設定

> プロキシサーバー、カスタム認証局（CA）、相互 Transport Layer Security（mTLS）認証を使用して、エンタープライズ環境向けに Claude Code を設定します。

Claude Code は、環境変数を通じてさまざまなエンタープライズネットワークおよびセキュリティ設定をサポートしています。

Claude Code を起動する前に、これらの環境変数を設定してください。シェルでエクスポートされた変数は起動時に 1 回読み込まれるため、実行中のセッションはシェル環境への後の変更を取得しません。

> [!NOTE]
>
> これらの変数は [`settings.json`](https://code.claude.com/docs/ja/settings) でも設定できますが、[クラウドセッションと Desktop セッションには制限](#network-variables-in-cloud-and-claude-desktop-sessions)があります。

[リモート MCP サーバーにサインイン](https://code.claude.com/docs/ja/mcp.md#authenticate-with-remote-mcp-servers)すると、Claude Code は送信するサインインリクエストに、[プロキシ](#proxy-configuration)、[CA](#custom-ca-certificates)、および[クライアント証明書](#mtls-authentication)の変数を適用します。[`claude mcp login`](https://code.claude.com/docs/ja/mcp#authenticate-from-the-command-line) の場合は、プロジェクト設定やローカル設定ではなく、シェル、`~/.claude/settings.json`、または[管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#deploy-a-managed-settings-file)で変数を設定してください。

## プロキシ設定

プロキシまたはゲートウェイが Anthropic の TLS 証明書で動作することを確認するには、[P-384 サポートのテスト](https://platform.claude.com/docs/en/api/errors#test-for-p-384-support)を参照してください。

### 環境変数

Claude Code は標準的なプロキシ環境変数に対応しています。

```bash theme={null}
# HTTPS プロキシ（推奨）
export HTTPS_PROXY=https://proxy.example.com:8080

# HTTP プロキシ（HTTPS が利用できない場合）
export HTTP_PROXY=http://proxy.example.com:8080

# 特定のリクエストのプロキシをバイパス - スペース区切り形式
export NO_PROXY="localhost 192.168.1.1 example.com .example.com"
# 特定のリクエストのプロキシをバイパス - カンマ区切り形式
export NO_PROXY="localhost,192.168.1.1,example.com,.example.com"
# すべてのリクエストのプロキシをバイパス
export NO_PROXY="*"
```

小文字の変数名も使用でき、Claude Code は `https_proxy`、`HTTPS_PROXY`、`http_proxy`、`HTTP_PROXY` の順で最初に設定されているものを使用します。

Claude Code は `localhost`、`::1`、`127.0.0.0/8` への WebSocket 接続をプロキシ経由で送信することはないため、これらのために `NO_PROXY` にループバックのエントリを追加する必要はありません。

> [!NOTE]
>
> Claude Code は SOCKS プロキシをサポートしていません。

### Basic 認証

プロキシで Basic 認証が必要な場合は、プロキシ URL に認証情報を含めます：

```bash theme={null}
export HTTPS_PROXY=http://username:password@proxy.example.com:8080
```

> [!WARNING]
>
> スクリプトにパスワードをハードコードすることは避けてください。代わりに環境変数または安全な認証情報ストレージを使用してください。

高度な認証（NTLM、Kerberos など）を必要とするプロキシの場合は、使用する認証方式をサポートする [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)サービスの利用を検討してください。

### Claude Desktop のローカルセッションにプロキシまたは `NO_PROXY` を設定する

組織の[ローカルの Code タブセッション](https://code.claude.com/docs/ja/desktop.md#environment-configuration)にプロキシ変数を設定するには、[MDM 経由またはファイルとしてデプロイされる](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy) Claude Code の管理設定の `env` ブロックに追加します。開発者には Claude Desktop v1.44121.0 以降が必要です。

> [!WARNING]
>
> コンピューターにまだ Claude Code の管理設定がない場合は、[`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior) キーも `"merge"` に設定して、[Desktop がセッションに渡すポリシー](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)が引き続き適用されるようにしてください。
>
> Windows では、管理設定ファイルを作成すると、[許可する](https://code.claude.com/docs/ja/admin-setup.md#wsl-sessions-in-claude-code-desktop)まで開発者は WSL セッションも使用できなくなります。

デフォルトでは、Desktop はオペレーティングシステムのプロキシ設定やプロキシ自動設定（PAC）ファイルなど、独自のプロキシ設定を読み取ります。Desktop はローカルセッションに 1 つのアドレスを渡します。それは、セッションがモデルリクエストを送信するホストに対する HTTP または HTTPS プロキシ（存在する場合）です。`NO_PROXY` リストに含まれないホストへの Claude Code のリクエストは、そのプロキシを経由します。

このデフォルトを変更するには、次のいずれかの変数セットをデプロイします。

* **一部のホストでそのプロキシをバイパスする場合**：`NO_PROXY` のみ
* **プロキシアドレスを変更する場合**：`HTTPS_PROXY`、`HTTP_PROXY`、`NO_PROXY`

`NO_PROXY` 変数には、PAC ファイルが直接接続させるホストなど、プロキシをバイパスする必要があるすべてのホストを列挙します。プロキシアドレスをデプロイする場合は、`http://localhost` の MCP サーバーへのリクエストなどのローカルリクエストがプロキシをバイパスするよう、`localhost`、`127.0.0.1`、`::1`、`.local` を残してください。

次の例では、プロキシアドレスを変更し、`git.example.com` へのリクエストがプロキシをバイパスするようにしています。

```json theme={null}
{
  "env": {
    "HTTPS_PROXY": "http://proxy.example.com:8080",
    "HTTP_PROXY": "http://proxy.example.com:8080",
    "NO_PROXY": "localhost,127.0.0.1,::1,.local,git.example.com"
  }
}
```

変更を適用するには、開発者に Claude Desktop を終了して再度開いてもらい、新しいローカルセッションを開始してもらいます。

Desktop が変数を読み取ったことを確認するには、[Desktop のログの zip ファイル](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#get-claude-desktops-logs)に含まれる `main.log` ファイルで `env from Claude Code managed settings` を検索します。そのログ行には、`set` という単語の後に変数名が列挙されます。この行が見つからない場合は、[Desktop のバージョン](https://code.claude.com/docs/ja/desktop.md#check-your-version)と、[ポリシーがコンピューターに届いていること](https://code.claude.com/docs/ja/managed-settings.md#check-that-a-policy-is-in-force)を確認してください。

## CA 証明書ストア

デフォルトでは、Claude Code はバンドルされた Mozilla CA 証明書とオペレーティングシステムの証明書ストアの両方を信頼しています。OS ストアを読み取るには、`tls.getCACertificates` を備えたランタイムが必要です。ネイティブインストーラーは常にこれを備えており、npm インストールは Node 22.15 以降が必要です。古い Node バージョンでは、バンドルされたセットと `NODE_EXTRA_CA_CERTS` のみが適用されます。エンタープライズ TLS インスペクションプロキシは、ルート証明書が OS 信頼ストアにインストールされており、ランタイムがそれを読み取ることができる場合、追加の設定なしで動作します。このようなプロキシが gzip 圧縮されたリクエストボディを正しく処理できない場合は、[`CLAUDE_CODE_GZIP_REQUEST_BODIES=0`](https://code.claude.com/docs/ja/env-vars) を設定して、Claude API、テレメトリ、およびアーティファクト公開のリクエストの圧縮をオフにしてください。

`CLAUDE_CODE_CERT_STORE` には、ソースのカンマ区切りリストを指定できます。認識される値は、Claude Code に同梱されている Mozilla CA セットを表す `bundled` と、オペレーティングシステムの信頼ストアを表す `system` です。デフォルトは `bundled,system` です。

バンドルされた Mozilla CA セットのみを信頼するには：

```bash theme={null}
export CLAUDE_CODE_CERT_STORE=bundled
```

バンドルされたセットの代わりに OS 証明書ストアを信頼するには：

```bash theme={null}
export CLAUDE_CODE_CERT_STORE=system
```

OS ストアに使用可能な証明書がまったくない場合、Claude Code はバンドルされたセットを使用します。

> [!NOTE]
>
> ターミナルセッションでは、`~/.claude/settings.json` の `env` ブロックで `CLAUDE_CODE_CERT_STORE` を設定することもできます。

## カスタム CA 証明書

環境でカスタム CA を使用している場合は、Claude Code をそれを直接信頼するように設定します。

```bash theme={null}
export NODE_EXTRA_CA_CERTS=/path/to/ca-cert.pem
```

次のいずれかの警告が表示された場合、Claude Code は `NODE_EXTRA_CA_CERTS` ファイル全体を読み込むことができておらず、スキップされた証明書を必要とする接続は失敗する可能性があります。

* `Claude Code used only the certificates that it could read in full from the NODE_EXTRA_CA_CERTS file`
* `Claude Code ignored all of the NODE_EXTRA_CA_CERTS file: it holds no certificate that Claude Code can read`

各警告の全文に、ファイルの修正方法が記載されています。スキップされた証明書でも、[CA 証明書ストア](#ca-certificate-store)にも含まれているものは引き続き機能します。

## mTLS 認証

クライアント証明書認証を必要とするエンタープライズ環境の場合：

```bash theme={null}
# 認証用のクライアント証明書
export CLAUDE_CODE_CLIENT_CERT=/path/to/client-cert.pem

# クライアント秘密鍵
export CLAUDE_CODE_CLIENT_KEY=/path/to/client-key.pem

# オプション：暗号化された秘密鍵のパスフレーズ
export CLAUDE_CODE_CLIENT_KEY_PASSPHRASE="your-passphrase"
```

Claude Code は、起動時に証明書ファイルと鍵ファイルを読み込み、設定を適用するたびにそれらを再読み込みします。たとえば、セッションの途中で組織が[管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)の `env` ブロックを変更した場合などです。

証明書と鍵をローテーションするには、同じパスにあるファイルを置き換えます。Claude Code は、実行中のセッションで再起動せずに置き換え後のファイルを取り込みます。API リクエストが接続リセットや TLS ハンドシェイクエラーなどの接続レベルのエラーで失敗すると、両方のファイルを再読み込みし、新しいペアでリクエストを再試行します。v2.1.232 より前の Claude Code は接続エラー時に再読み込みを行わなかったため、次に設定を適用するかユーザーが再起動するまで、すでに読み込んだペアを使い続けていました。

Claude Code は、ファイルの変更を監視するのではなく、失敗したリクエストに応じてファイルを再読み込みします。

* **タイミング**：ファイルを置き換えた時点では、Claude Code は何も行いません。条件に該当する失敗の後の再試行時、または設定を適用した後の次のリクエスト時のうち、先に来たほうで新しいペアを提示します。
* **ゲートウェイの拒否**：ゲートウェイが接続のリセットまたは TLS ハンドシェイクの拒否によって古い証明書を拒否した場合、Claude Code は証明書とキーファイルを再度読み込みます。ファイルを置き換えた後も HTTP エラーでリクエストが失敗し続ける場合は、Claude Code を再起動して新しい証明書とキーを読み込んでください。
* **書き込み途中のローテーション**：ローテーションの書き込み途中に Claude Code が再読み込みを行った場合（互いに一致しない証明書と鍵を読み込んだ場合など）、Claude Code は以前のペアを保持し、次の失敗時に再読み込みを行います。
* **OTLP テレメトリエクスポーター**：Claude Code は、[エクスポーター](https://code.claude.com/docs/ja/monitoring-usage.md#mtls-authentication)が初回使用時に読み込んだ証明書を保持し続けます。そのため、ローテーションした証明書をテレメトリコレクターに反映させるには Claude Code を再起動してください。
* **再読み込みをオフにする**：接続エラー時の再読み込みをオフにするには、[`CLAUDE_CODE_DISABLE_MTLS_RELOAD_ON_STALE_CONNECTION=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定します。この場合、Claude Code はローテーションされたファイルを、次に設定を適用したとき、または次回の起動時にのみ取り込みます。

Claude Code がローテーションを取り込んだことを確認するには、[デバッグログを有効にしてセッションを開始](#verify-your-configuration)し、ログ内で `Stale connection — reloaded rotated mTLS client material` を探します。設定の適用時にローテーションを取り込んだ場合、Claude Code はこの行をログに記録しません。そのため、この行がないことだけでは、ローテーションが失敗したことを意味しません。

次回の起動時に Claude Code が期限切れのペアを読み込まないよう、現在のペアの有効期限が切れる前にファイルを置き換えてください。

## クラウドセッションと Claude Desktop セッションにおけるネットワーク変数

Anthropic がホストする[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)をどこから開始した場合でも、Claude Code は設定ファイルの `env` ブロックから渡された[プロキシ変数](#environment-variables)と以下の変数を無視します。

* `CLAUDE_CODE_CLIENT_CERT`
* `CLAUDE_CODE_CLIENT_KEY`
* `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE`
* `NODE_EXTRA_CA_CERTS`
* `NODE_TLS_REJECT_UNAUTHORIZED`
* `CLAUDE_CODE_OAUTH_SCOPES`

[Claude Desktop](https://code.claude.com/docs/ja/desktop.md) では、[プロキシ変数](#environment-variables)と、上記の `CLAUDE_CODE_CLIENT_*` および `NODE_*` の TLS 変数を、セッションの種類に応じた設定で指定します。

* **claude.ai でサインインしたローカル、SSH、または WSL の Code タブセッション**：任意の設定ファイル
* **[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用する Code タブ**：[管理設定](https://code.claude.com/docs/ja/managed-settings.md)または `~/.claude/settings.json`（Claude Code v2.1.217 以降が必要）
* **ローカルマシン上の Cowork**：[管理設定](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies)（Claude Code v2.1.217 以降が必要）

Desktop セッションの起動環境ですでにプロキシ変数または TLS 変数が設定されている場合、Claude Code は[どの設定ファイルにあるその変数の値も無視することがあります](https://code.claude.com/docs/ja/settings-reference.md#how-env-values-interact-with-your-shell)。ローカルセッションで独自のプロキシや証明書の値を使用するには、[保存済みのローカル環境に追加してください](https://code.claude.com/docs/ja/desktop.md#set-environment-variables-for-local-sessions)。

> [!NOTE]
>
> 組織が[プロキシ変数をデプロイしている](#set-a-proxy-or-no_proxy-for-claude-desktop-local-sessions)場合に、同じ変数を保存済みのローカル環境にも追加すると、ローカルセッションでは組織の値が使用されます。

サードパーティプロバイダーやローカルマシン上の Cowork など、アプリがプロバイダーへの接続を管理している場合、Claude Code はリポジトリ設定内のプロキシ変数と TLS 変数を無視します。

> [!NOTE]
>
> 管理設定をデプロイする前に、[Claude Desktop がセッションに渡す制限を維持する方法](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)を確認してください。

## 設定を確認する

通常、プロキシアドレスが間違っているか、証明書パスが不正かは、後のリクエストで [接続エラーまたは証明書エラー](https://code.claude.com/docs/ja/errors.md#network-and-connection-errors) が発生することで判明します。Claude Code がシェルまたは `~/.claude/settings.json` からプロキシ URL を解析できない場合、修正する必要がある変数を名前に含むエラーで起動を停止します。

Claude Code v2.1.327 以降では、標準入力と標準出力のどちらもターミナルではない場合、`http://` が欠落した `HTTPS_PROXY` の値でも起動が続行されることがあります。これは、Claude Desktop、SDK、または cron が Claude Code を起動する場合に該当します。一部のセッションで単純な `host:port` が機能する場合でも、プロキシの値は `http://proxy.example.com:8080` のような完全な URL として記述してください。

リクエストを送信する前に設定が読み込まれたことを確認するには、デバッグログを有効にして Claude Code を起動します。

```bash theme={null}
claude --debug
```

デバッグ出力はターミナルではなく `~/.claude/debug/<session-id>.txt` に書き込まれます。`--debug-file <path>` でパスを指定した場合は、そのパスに書き込まれます。ログでは、各ファイルが読み込まれたことを確認する行を探してください：

```text theme={null}
CA certs: Appended extra certificates from NODE_EXTRA_CA_CERTS (/etc/ssl/certs/corp-ca.pem)
mTLS: Loaded client certificate from CLAUDE_CODE_CLIENT_CERT
mTLS: Loaded client key from CLAUDE_CODE_CLIENT_KEY
```

Claude Code がこれらのファイルのいずれかを読み取れない場合、ログには代わりに理由を含む `Failed to read` または `Failed to load` の行が表示されます。

対話型セッションで `/status` を実行し、次の行を確認することもできます。

* **Proxy**：アクティブなプロキシ URL を表示し、解析できない値は無効として無視されたことを示します。
* **mTLS client cert** と **mTLS client key**：ファイルが読み込まれた場合にのみ表示されます。そのため、行が表示されていない場合は読み込みに失敗しており、デバッグログにその理由が記録されています。
* **Additional CA cert(s)**：ファイルが読み込まれたかどうかを確認せずに `NODE_EXTRA_CA_CERTS` のパスを表示するため、この項目はデバッグログで確認してください。

## バックグラウンドエージェントにネットワーク設定を適用する

[バックグラウンドエージェント](https://code.claude.com/docs/ja/agent-view.md)は、それらをディスパッチしたターミナル内では実行されません。ユーザーごとのスーパーバイザープロセスが必要に応じて起動し、シェルよりも長く存続して、すべての `claude agents`、`--bg`、`/background` セッションをホストします。[バックグラウンドセッションのホスト方法](https://code.claude.com/docs/ja/agent-view.md#how-background-sessions-are-hosted)を参照してください。これにより、このページの設定がそれらのセッションに届く仕組みが変わります。

### シェルではなく設定でネットワーク変数を設定する

スーパーバイザーはすべてのターミナルで共有される 1 つのプロセスです。これは最初にそれを起動したシェルの環境を継承します。プロキシ、CA パス、または mTLS 変数をシェルにのみエクスポートする場合、そのシェルがスーパーバイザーをコールドスタートしたときはバックグラウンドエージェントに到達しますが、別のシェルが起動した場合は静かに到達しません。

代わりに、同じ変数を `~/.claude/settings.json` または[管理設定](https://code.claude.com/docs/ja/settings.md)の `env` ブロックに設定してください。このページのすべての変数はそこで設定でき、設定はすべてのマシン上のすべてのバックグラウンドセッションに届く唯一の設定手段です。

### 企業ランチャーを設定として構成する

一部の組織では、すべての Claude Code プロセスを、サンドボックス化、ネットワーク制御、または認証情報の注入を適用する企業ランチャー経由で起動することが求められます。スーパーバイザーとそのワーカーは、`PATH` 上で `claude` を検索するのではなく固定パスから Claude Code を起動するため、すべてのバックグラウンドエージェントは、`PATH` の前方に配置したラッパーを迂回します。

[`processWrapper`](https://code.claude.com/docs/ja/settings-reference#processwrapper) 設定を指定すると、スーパーバイザー、そのワーカー、および [ランチャーがカバーするもの](https://code.claude.com/docs/ja/corporate-launcher.md#what-the-launcher-covers) に記載されているその他のバックグラウンドプロセスの先頭にランチャーが付加されます。同等の [`CLAUDE_CODE_PROCESS_WRAPPER`](https://code.claude.com/docs/ja/env-vars) 環境変数は、両方が設定されている場合に優先され、同じルールが適用されます。つまり、シェルでのエクスポートではなく、管理設定または `~/.claude/settings.json` を通じて配布してください。[企業ランチャーの背後で Claude Code を実行する](https://code.claude.com/docs/ja/corporate-launcher.md) では、ランチャーが満たす必要がある要件、ランチャーが及ぶ範囲と及ばない範囲、およびその導入方法について説明しています。

> [!NOTE]
>
> 既に実行中のスーパーバイザーは、起動時に開始した起動設定を保持します。ランチャー設定をデプロイした後、[`claude daemon stop --any`](https://code.claude.com/docs/ja/agent-view#the-supervisor-process) を実行して、次の `claude agents` または `--bg` がそれを尊重するスーパーバイザーを起動するようにします。

## ストリーミングのアイドルウォッチドッグ

Claude Code は、ストリーミング中のモデルの応答が途絶えたときにそれを中止する 4 つの独立したタイマーを実行します。これにより、切断された接続はハングしたままにならず、失敗して再試行されます。レスポンスヘッダーがまったく返されないリクエストは、次の 2 つのいずれかの形で終了します。

* **ファーストバイト期限が実行される接続の場合**: 最初の試行は遅くともその期限までに終了します。期限を変更するには、`CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS` を設定します。再試行の待機時間については、[No response from API](https://code.claude.com/docs/ja/errors.md#no-response-from-api) を参照してください。
* **その他の接続の場合**: デフォルトでは、ボディアイドルタイムアウトが発動する 5〜6 分後にリクエストが終了します。リクエストをより早く終了させるには、`API_TIMEOUT_MS` を小さくします。[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッションでは、代わりに[ファーストバイト期限をオンにする](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#retry-an-unanswered-request-sooner-with-the-first-byte-deadline)ことで、最初の試行をより早く終了させることができます。

| タイマー | 中止する条件 | 実行される接続 | デフォルトのタイムアウト |
| :- | :- | :- | :- |
| ファーストバイト期限 | Claude Code がリクエストを送信した後、レスポンスヘッダーが届かない | 直接の Anthropic API と [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)（HTTPS プロキシ経由を含む）。ただし、`ANTHROPIC_BASE_URL` または `ANTHROPIC_AWS_BASE_URL` によって[ゲートウェイ](https://code.claude.com/docs/ja/gateways.md)経由でルーティングされる場合は除く。[Claude apps gateway セッション](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#retry-an-unanswered-request-sooner-with-the-first-byte-deadline)ではオプトイン、Amazon Bedrock では `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1` でオプトイン。Google Cloud の Agent Platform や Microsoft Foundry では実行されない | 直接の Anthropic API では 180 秒、Claude Platform on AWS または Amazon Bedrock では 300 秒。これにリクエストボディ 32KB ごとに 1 秒が加算される |
| イベントレベルのウォッチドッグ | レスポンスイベントがパースされない。Amazon Bedrock 以外の接続でバイトレベルのウォッチドッグが実行されている場合は、キープアライブの ping を含む到着バイトでもこのウォッチドッグがリセットされる。ただし、パースされたイベントがない状態でリセットされるのは一定時間に限られる。この時間は、少なくとも 10 秒ごとにバイトが届く場合は約 5 分。Claude apps gateway の 15 秒間隔の ping では約 7.5 分となるため、ping のみのストリームはデフォルトのタイムアウトで約 12.5 分後に終了する。 | すべてのプロバイダー | 300 秒 |
| バイトレベルのウォッチドッグ | SSE のキープアライブ ping を含め、ワイヤー上にバイトが届かない | 直接の Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、および[ゲートウェイ](https://code.claude.com/docs/ja/gateways.md)接続（カスタムの `ANTHROPIC_BASE_URL` を含む）。Amazon Bedrock の `vnd.amazon.eventstream` レスポンスでは `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1` でオプトイン。Google Cloud の Agent Platform や Microsoft Foundry では実行されない | 直接の Anthropic API では 180 秒。Claude Platform on AWS、Amazon Bedrock、[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッション、およびカスタムの `ANTHROPIC_BASE_URL` 経由では 300 秒 |
| ボディアイドルタイムアウト | レスポンスヘッダーの待機時間を含め、バイトが届かない | 直接の Anthropic API、Claude Platform on AWS、`CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1` が設定された Amazon Bedrock 以外のプロバイダー（[`API_FORCE_IDLE_TIMEOUT`](https://code.claude.com/docs/ja/env-vars) で変更されない限り） | 5 分 |

`CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1` を設定すると、Bedrock ではバイトレベルのウォッチドッグがボディアイドルタイムアウトと併用されるのではなく、ボディアイドルタイムアウトを置き換えます。その場合、`CLAUDE_STREAM_IDLE_TIMEOUT_MS` は、Claude Code が接続を切断済みとみなすまでに Bedrock のストリームが無通信のままでいられる時間も、以下に示す制限の範囲内で制御します。Bedrock では、到着バイトによってイベントレベルのウォッチドッグがリセットされることは引き続きありません。このとき、デバッグログが有効であれば、各 Bedrock ストリームは `wire-heartbeat: _chunkTimes absent` で始まるデバッグメッセージをログに記録します。

タイマーは次の変数で設定します。各変数の詳細は[環境変数リファレンス](https://code.claude.com/docs/ja/env-vars.md)を参照してください。

* `CLAUDE_ENABLE_STREAM_WATCHDOG` と `CLAUDE_ENABLE_BYTE_WATCHDOG` は、表に示した接続の範囲内で、対応するウォッチドッグを `1` で強制的にオン、`0` で強制的にオフにします。どちらの変数も、ウォッチドッグが対象としない接続タイプにまで適用範囲を広げることはありません。`CLAUDE_ENABLE_BYTE_WATCHDOG` を `0` に設定すると、ファーストバイト期限もオフになります。
* `CLAUDE_STREAM_IDLE_TIMEOUT_MS` は両方のウォッチドッグのタイムアウトを設定します。Claude Code は 5 分未満の値を 5 分に引き上げ、バイトレベルのウォッチドッグについては値の上限を 30 分とします。v2.1.328 以降では、5 分を超える値を設定すると、ボディアイドルタイムアウトも最大 30 分まで延長されます。
* `CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS` は、イベントレベルのウォッチドッグのタイムアウトを変更せずに、バイトレベルのウォッチドッグのタイムアウトを設定します。値は 10 秒から 30 分の範囲に制限され、そのウォッチドッグについては `CLAUDE_STREAM_IDLE_TIMEOUT_MS` より優先されます。
* `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS` はファーストバイト期限を設定します。Claude apps gateway セッションでは、この変数を設定して[期限をオンにします](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#retry-an-unanswered-request-sooner-with-the-first-byte-deadline)。期限が実行されるその他の接続でこの変数を未設定のままにすると、Claude Code はバイトレベルのウォッチドッグのタイムアウトを使用するため、`CLAUDE_STREAM_IDLE_TIMEOUT_MS` と `CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS` によって期限も変わります。値の制限範囲については、[No response from API](https://code.claude.com/docs/ja/errors.md#no-response-from-api) を参照してください。
* `API_TIMEOUT_MS` はレスポンスヘッダーの待機時間を制限するもので、ヘッダー受信後に応答がストリーミングされる時間を制限するものではありません。ファーストバイト期限が実行されない場合は、応答のないリクエストを 5 分未満で再試行するために、`API_TIMEOUT_MS` を `300000` 未満の正の値に設定します。`API_TIMEOUT_MS` は、想定されるヘッダーの最長待機時間や最長の[非ストリーミングリクエスト](https://code.claude.com/docs/ja/errors.md#streaming-response-ended-before-any-complete-data-was-received)よりも大きい値にしてください。それより長い時間を要するリクエストは、再試行のたびに再びタイムアウトします。
* `API_FORCE_IDLE_TIMEOUT` を `0` に設定するとボディアイドルタイムアウトがオフになり、`1` に設定するとすべてのプロバイダーでオンになります。ウォッチドッグはこの設定とは独立して実行されるため、ストリームがウォッチドッグのしきい値より長く一時停止できるようにするには、ウォッチドッグのタイムアウトも引き上げるか無効にしてください。

ウォッチドッグが停止したストリームを中止すると、Claude Code はその中止をストリーム途中の失敗として扱い、表示される内容は応答がどこまで進んでいたかによって異なります。Claude Code はリクエストを再試行するかエラーでターンを終了するか、完了した出力を保持して[不完全な応答の通知](https://code.claude.com/docs/ja/errors.md#the-response-above-may-be-incomplete)を表示するか、ターンを通常どおり終了します。各結果がどの場合に当てはまるかは、[自動再試行](https://code.claude.com/docs/ja/errors.md#automatic-retries)を参照してください。

[非対話型セッション](https://code.claude.com/docs/ja/headless.md)、およびあらゆるセッションにおけるサブエージェントの応答では、Claude Code はまず、途中で切れた応答を続けるよう Claude にプロンプトを送る場合があります。それがいつ行われるか、またいつ通知が引き続き表示されるかについては、[その通知の項目](https://code.claude.com/docs/ja/errors.md#the-response-above-may-be-incomplete)を参照してください。

ファーストバイト期限が発動した場合は、応答がまだ始まっていないため、保持すべき部分的な出力はありません。Claude Code がリクエストを再送信する方法と、代わりにターンが終了する場合については、[No response from API](https://code.claude.com/docs/ja/errors.md#no-response-from-api) を参照してください。

## ネットワークアクセス要件

Claude Code には以下の URL へのアクセスが必要です。特にコンテナ化された環境や制限されたネットワーク環境では、プロキシ設定とファイアウォールルールでこれらを許可リストに追加してください。初回セットアップの接続チェックで `api.anthropic.com` または `platform.claude.com` に到達できない場合は、ここが案内されます。チェックのメッセージと復旧手順については、[Unable to connect to Anthropic services](https://code.claude.com/docs/ja/errors.md#unable-to-connect-to-anthropic-services) を参照してください。

| URL | 必要な用途 |
| - | - |
| `api.anthropic.com` | Claude API リクエスト（WebFetch の[ドメイン安全性チェック](https://code.claude.com/docs/ja/data-usage.md#webfetch-domain-safety-check)、機能フラグの取得、テレメトリイベントのログ記録を含む）。プロキシが URL パスによってモデルリクエストを許可または検査する場合は、`/v1/messages` プレフィックスで照合してください。Claude Code は `/v1/messages/` 配下のパスにもモデルリクエストを送信することがあるためです |
| `claude.ai` | claude.ai アカウントの認証 |
| `claude.com` | claude.ai アカウントのサインイン時にブラウザで `claude.com` のページが開き、`claude.ai` にリダイレクトされます。また、事前承認された WebFetch のドキュメント参照も CLI からこのホストにアクセスします |
| `platform.claude.com` | Anthropic Console アカウントの認証。claude.ai アカウントの OAuth トークンの交換、更新、失効もこのホストに送信されるため、Console と claude.ai のどちらのサインインにも必要です |
| `sso.claude.com` | シングルサインオン（SSO）を使用する組織向けのブラウザサインインフローの一部。プロキシがこのホストをブロックすると、それらのサインインが失敗する可能性があります |
| `hcaptcha.com`、`*.hcaptcha.com` | claude.ai および Anthropic Console アカウントで、サインインに使用するブラウザ内で実行される hCaptcha チェック。プロキシがこれらのホストをブロックすると、「couldn't verify your browser」というメッセージでサインインが失敗する可能性があります |
| `challenges.cloudflare.com` | claude.ai がページの読み込み前にブラウザに表示することがある Cloudflare のブラウザチェック（claude.ai アカウントのサインイン時を含む）。プロキシがこのホストをブロックすると、チェックが完了せず、「Incompatible browser extension or network configuration」と表示されます |
| `mcp-proxy.anthropic.com` | [claude.ai の MCP コネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)（組織の管理者が設定したコネクタを含む）。コネクタのトラフィックはこのプロキシを経由します。claude.ai で認証されたユーザーでは、コネクタはデフォルトで有効になっています。Claude Code がこれらを取得しないようにするには、[`ENABLE_CLAUDEAI_MCP_SERVERS=false`](https://code.claude.com/docs/ja/env-vars) または [`disableClaudeAiConnectors`](https://code.claude.com/docs/ja/settings-reference#disableclaudeaiconnectors) 設定を指定します |
| `downloads.claude.ai` | プラグインの実行ファイルのダウンロード、ネイティブインストーラー、ネイティブ自動アップデーター、および更新バージョンのチェック |
| `storage.googleapis.com` | `/plugin` に表示されるプラグインのインストール数とメタデータ |
| `storage.googleapis.com` | 2.1.116 より前のバージョンにおけるネイティブインストーラーとネイティブ自動アップデーター |
| `registry.npmjs.org` | プラグインのインストール（npm ソースのプラグインパッケージの取得と、プラグインの Node.js パッケージ依存関係のインストール）、`npx` で起動される MCP サーバー、および npm と bun による Claude Code 自体のインストールで使用されるパッケージレジストリ |
| `bridge.claudeusercontent.com` | [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) 拡張機能の WebSocket ブリッジ |
| `*.frame.claudeusercontent.com` | [アーティファクト](https://code.claude.com/docs/ja/artifacts.md)のコンテンツ読み取り。CLI は Claude がアーティファクトを開いたときに、このホストからアーティファクトのファイルを取得します。このホストが必要なのは、Artifact ツールがアカウントで[利用可能](https://code.claude.com/docs/ja/artifacts.md#availability)な場合のみです。ツールをオフにしてこの要件を削除するには、[`"enableArtifact": false`](https://code.claude.com/docs/ja/settings-reference#enableartifact) または [`CLAUDE_CODE_DISABLE_ARTIFACT=1`](https://code.claude.com/docs/ja/env-vars) を設定してください |
| `github.com` | 公式の Anthropic マーケットプレイスを含む、GitHub でホストされている[プラグインマーケットプレイス](https://code.claude.com/docs/ja/plugins/overview.md)とプラグインの HTTPS または SSH によるクローン。GitHub の `owner/repo` ソースを HTTPS のみでクローンするには、[`CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`](https://code.claude.com/docs/ja/env-vars) を設定します |
| `api.github.com` | `github.com` リポジトリに対する [PR レビューステータス](https://code.claude.com/docs/ja/interactive-mode.md#pr-review-status)と、auto モードの[リポジトリの可視性](https://code.claude.com/docs/ja/auto-mode-config.md#define-trusted-infrastructure)チェック。オプション：このホストをブロックした場合、Claude Code はこれらのチェックなしで動作します |
| `raw.githubusercontent.com` | [`/release-notes`](https://code.claude.com/docs/ja/commands) の変更履歴フィード。対話型セッションでは、キャッシュされた変更履歴が実行中のバージョンをまだカバーしていない場合（更新後の初回起動時など）、Claude Code は起動時にもバックグラウンドでこれを取得します。非対話型セッションとクラウドセッションでは取得されません |
| `*-review.googlesource.com` | `googlesource.com` のチェックアウトにおける Gerrit の変更の検索。`origin` が `googlesource.com` ホストである[信頼済み](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)のチェックアウトで Claude Desktop の Code タブのセッションが開始または再開されると、Claude Code はそのホストの `-review` サーバーに対して、HEAD の `Change-Id` に一致するオープンな変更を匿名で問い合わせます。これは開始または再開ごとに 1 回行われます。その他の種類のセッションではこの検索は行われず、他の Gerrit ホストにも接続しません。オプション：[`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](https://code.claude.com/docs/ja/env-vars) で無効化できます |
| `http-intake.logs.us5.datadoghq.com` | 運用テレメトリイベント。CLI が Anthropic API、または `ANTHROPIC_BASE_URL` で指定した [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を使用する場合にのみ送信されます。CLI を Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry 向けに設定した場合は送信されません。オプション：[`DISABLE_TELEMETRY`](https://code.claude.com/docs/ja/data-usage#telemetry-services) または `DO_NOT_TRACK` で無効化できます |
| `browser-intake-us5-datadoghq.com` | 運用エラーレポート。CLI が Anthropic API を直接使用し、かつサーバー側のロールアウトゲートによって有効化されている場合に送信されます。オプション：`DISABLE_ERROR_REPORTING` または `DISABLE_TELEMETRY` で無効化できます。[テレメトリサービス](https://code.claude.com/docs/ja/data-usage.md#telemetry-services)を参照してください |
| `formulae.brew.sh` | Homebrew インストールにおける更新バージョンのチェック。その他のインストール方法ではこのホストに接続しません |
| `code.claude.com` | 組み込みの claude-code-guide エージェントと事前承認済みの WebFetch リクエストによる Claude Code ドキュメントの検索。このホストをブロックしても影響を受けるのはドキュメントの検索のみです |

npm を通じて Claude Code をインストールする場合や、独自にバイナリを配布する場合、エンドユーザーには `downloads.claude.ai` のネイティブインストーラーおよび自動アップデーター用途は不要です。ただし、npm と bun によるインストールでは、組織がミラーしていない限り、パッケージレジストリである `registry.npmjs.org` が必要です。表内のその他の用途は、インストール方法に関係なく適用されます。

2 つの Datadog インテークホストはオプションの運用テレメトリのみを扱い、[`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](https://code.claude.com/docs/ja/env-vars) を設定するとその両方が無効になります。サードパーティプロバイダーのセッションは、プラットフォームが [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/ja/env-vars) を設定し、テレメトリメトリクスがデフォルトでオンになっている場合でも、これらのホストに送信されません。Claude Code が送信するすべてのもの、および許可リストを最終化する前にそれを無効にする方法については、[テレメトリサービス](https://code.claude.com/docs/ja/data-usage.md#telemetry-services)を参照してください。

### クラウドプロバイダーと LLM ゲートウェイのルーティング

[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md)、またはサインイン済みの [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッションを使用する場合、モデルのトラフィックと認証は `api.anthropic.com`、`claude.ai`、`platform.claude.com` ではなく、プロバイダーまたはゲートウェイに送られます。WebFetch ツールは、[設定](https://code.claude.com/docs/ja/settings.md)で `skipWebFetchPreflight: true` を指定しない限り、[ドメイン安全性チェック](https://code.claude.com/docs/ja/data-usage.md#webfetch-domain-safety-check)のために引き続き `api.anthropic.com` を呼び出します。

Enterprise Admin Console でプロバイダーまたはゲートウェイを設定する場合、組織にサインインする開発者は[これらの Anthropic ホスト](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#before-you-start)にもアクセスできる必要があります。

開発者が [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/ja/llm-gateway-connect#set-the-base-url-and-credential) で設定した [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)の背後で [fast mode](https://code.claude.com/docs/ja/fast-mode.md) を使用する場合は、プロキシ経由で `api.anthropic.com` に到達できる状態を維持してください。Claude Code が fast mode の可用性チェックを送信する場合、そのチェックは設定済みの HTTP プロキシを経由してこのホストに送られ、ゲートウェイには決して送られません。チェックが送信されないケースと、各ケースで fast mode を復元する変数については、[プロキシと LLM ゲートウェイの背後で fast mode を使用する](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways)を参照してください。

### 組織の IP 許可リストとプロキシ送信元

組織で Claude の [IP 許可リスト](https://support.claude.com/en/articles/13200993-restrict-access-to-claude-with-ip-allowlisting)が有効になっている場合は、`bridge.claudeusercontent.com` を `claude.ai` および `api.anthropic.com` と同じプロキシ送信元（egress）経由でルーティングしてください。たとえば、同じ Zscaler アプリセグメントや Netskope ステアリングポリシーに配置します。そのようにルーティングできない場合は、プロキシがそのホストに使用する送信元アドレスを組織の IP 許可リストに追加してください。ただし、そのアドレスが組織専用である場合に限ります。共有のプロキシ送信元アドレス範囲では、プロキシベンダーの他の顧客も許可されてしまいます。

Anthropic は、`bridge.claudeusercontent.com` への接続を、その接続元アドレスを使用して組織の IP 許可リストと照合します。プロキシがそのホスト宛てのトラフィックを許可リストにないアドレスから送信する場合、Claude Code の他の機能は動作していても、Claude Code は [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) 拡張機能に接続できません。

### GitHub の許可リストとファイアウォール

Anthropic がホストする環境での[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)と [Code Review](https://code.claude.com/docs/ja/code-review.md) は、Anthropic が管理するインフラストラクチャからリポジトリに接続します。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)でのセッションはネットワーク内部から接続しますが、ランナーが [Anthropic git プロキシ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy)を使用するよう設定している場合は除きます。このプロキシは Anthropic 側から取得を行います。

GitHub Enterprise Cloud の組織が IP アドレスによってアクセスを制限している場合は、[インストール済みの GitHub Apps に対する IP 許可リストの継承](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization#allowing-access-by-github-apps)を有効にし、さらに Anthropic の[アウトバウンド IP アドレス](https://platform.claude.com/docs/en/api/ip-addresses#outbound-ip-addresses)の[許可リストエントリを追加](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization#adding-an-allowed-ip-address)してください。継承の対象となるのは、Claude GitHub App がインストールとして行うリクエストのみであり、ユーザーに代わって行うリクエストは対象外です。その他のファイアウォールについては、[Anthropic API の IP アドレス](https://platform.claude.com/docs/en/api/ip-addresses)を参照してください。

#### GitHub Enterprise Server へのアクセスを許可する

ファイアウォールの内側にあるセルフホストの [GitHub Enterprise Server](https://code.claude.com/docs/ja/github-enterprise-server.md) インスタンスの場合は、Anthropic のインフラストラクチャが GHES ホストにアクセスしてリポジトリのクローンやレビューコメントの投稿を行えるよう、Anthropic の[アウトバウンド IP アドレス](https://platform.claude.com/docs/en/api/ip-addresses#outbound-ip-addresses)を許可リストに追加してください。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#configure-git)でセッションを実行する場合も、これらのアドレスを許可リストに残しておいてください。Code Review や、リポジトリピッカーなどの[ホストされたセッション前のフロー](https://code.claude.com/docs/ja/github-enterprise-server.md#network-requirements)は Anthropic 側から接続するためです。

### デスクトップと claude.ai

上の表はスタンドアロンの CLI を対象としています。Claude Desktop アプリとブラウザ上の claude.ai は、`assets-proxy.anthropic.com` や、これらのアプリで [アーティファクト](https://code.claude.com/docs/ja/artifacts.md) を配信するその他の `*.claudeusercontent.com` オリジンなど、追加の Anthropic CDN ホストからアプリケーションコードとユーザーコンテンツを読み込みます。`claude.ai` を許可してもこれらのホストをブロックすると、エラーではなく空白のページが表示されます。Desktop ページの [ネットワークアクセス要件](https://code.claude.com/docs/ja/desktop.md#network-access-requirements) を参照してください。

Claude Desktop と claude.ai は、一部のコネクタが提供する [MCP Apps](https://claude.com/docs/connectors/building/mcp-apps/getting-started) など、会話内の一部のツール結果をインタラクティブなウィジェットとしてレンダリングすることもあります。これらのウィジェットは `claudemcpcontent.com` の生成されたサブドメインから読み込まれるため、ワイルドカードをそのまま残して `*.claudemcpcontent.com` を許可してください。これをブロックしても、アプリの残りの部分は引き続き機能しますが、これらのウィジェットは読み込まれません。

#### アーティファクトのフォントとライブラリ用のサードパーティホスト

[Google Fonts](https://code.claude.com/docs/ja/artifacts.md#improve-the-visual-design) から書体を読み込む[アーティファクト](https://code.claude.com/docs/ja/artifacts.md)は、`fonts.googleapis.com` と `fonts.gstatic.com` にもリクエストを送信します。どちらのホストも任意です。これらをブロックすると、アーティファクトはフォールバックの書体でレンダリングされます。フォントのリクエストがページの初回レンダリングを遅らせずに即座に失敗するよう、黙ってドロップするのではなく、すぐに拒否する方法でブロックしてください。

アーティファクトは、React やチャート作成パッケージなどの JavaScript ライブラリを次のホストから読み込むこともでき、それ以外の外部ホストからは読み込めません。

* `cdnjs.cloudflare.com`
* `cdn.jsdelivr.net`
* `cdn.tailwindcss.com`
* `code.jquery.com`
* `unpkg.com`
* `cdn.plot.ly`

これらのホストをブロックすると、アーティファクトのうちライブラリに依存する部分は動作しません。また、ブロックされたフォントとは異なり、ブロックされたライブラリにはフォールバックがありません。ここでも、ブロックされたライブラリのリクエストが即座に失敗するよう、すぐに拒否する方法でブロックしてください。

## 追加リソース

* [設定ファイルと優先順位](https://code.claude.com/docs/ja/settings.md)
* [環境変数リファレンス](https://code.claude.com/docs/ja/env-vars.md)
* [トラブルシューティングガイド](https://code.claude.com/docs/ja/troubleshooting.md)
