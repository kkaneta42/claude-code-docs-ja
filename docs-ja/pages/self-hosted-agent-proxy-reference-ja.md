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

# セルフホスト型 Agent Proxy リファレンス

> セルフホスト型 Agent Proxy のリファレンス：設定、ファイル、サービスのセットアップ、ポート、ネットワーク。

[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) の設定、ファイル、サービスのセットアップ、ポート、ネットワークを確認できます。プロキシをセットアップするには、[セルフホスト型 Agent Proxy をセットアップする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md)を参照してください。

## プロキシの設定

次の表は、Agent Proxy が起動時に環境変数から読み取る設定の一覧です。

| 変数 | デフォルト | 設定する内容 |
| :- | :- | :- |
| `SELF_HOSTED_AGENT_PROXY_KEY_FILE` | `/etc/agent-proxy/agent-proxy-key`（`run` が設定） | Agent Proxy キーファイルのパス |
| `SELF_HOSTED_AGENT_PROXY_CA_FILE` | 必須 | インターセプト用認証局（CA）の PEM ファイルのパス |
| `SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR` | `:8080` | リスナーの `host:port` または `:port` |
| `SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR` | `:8081` | ヘルスリスナーの `host:port` または `:port`（リスナーとは別のポート） |
| `SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE` | なし | リスナー証明書のパス |
| `SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE` | なし | リスナー証明書の秘密鍵のパス |
| `SELF_HOSTED_AGENT_PROXY_TLS_TERMINATED_IN_FRONT` | `false` | このプロキシの前段にあるロードバランサーまたは別のプロキシが TLS を終端する場合は `true`。[セルフホスト型 Agent Proxy の前段にある TLS ターミネーター](#tls-terminators-in-front-of-a-self-hosted-agent-proxy)を参照してください。 |
| `SELF_HOSTED_AGENT_PROXY_DISABLE_STRONG_TLS` | `false` | ホストおよびセッション内のプログラムとの間で、以前のプロキシリリースの TLS 鍵交換を使用する場合は `true`。[新規または更新後の Agent Proxy での TLS エラー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#tls-failures-with-a-new-or-updated-agent-proxy)を参照してください。 |
| `SELF_HOSTED_AGENT_PROXY_SECRETS_FILE` | なし | [シークレットファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secrets-file-entries)のパス |
| `SELF_HOSTED_AGENT_PROXY_ACCEPT_INLINE_SECRETS` | `true` | claude.ai の組織の設定に保存された認証情報から Anthropic が送信するシークレットとトークンを拒否する場合は `false`。[組織の設定からのシークレットを拒否する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#refuse-secrets-from-your-organization%E2%80%99s-settings)を参照してください。 |
| `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` | なし | `all`、または `secrets`、`credentials`、`compute`、`storage`、`read-only` のカンマ区切りリスト：セッションがプロキシのクラウド ID として行った場合に、ベストエフォートで拒否する呼び出しの種類。`storage` と `all` は、他の認証情報で行われた S3 および Cloud Storage のコピーも拒否することがあります。[プロキシの ID からの危険なクラウド呼び出しをブロックする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity)を参照してください。 |
| `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` | なし | リクエストを転送する前に追加で削除するリクエストヘッダーの名前（カンマ区切り）。`*` で終わる名前はプレフィックスを表します。[ヘッダーとクエリの値を秘匿化または削除する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values)を参照してください。 |
| `SELF_HOSTED_AGENT_PROXY_REDACT_HEADERS` | なし | Anthropic のチェックに `redacted-by-agent-proxy` として渡される値を持つヘッダー。秘匿化された値を比較してリクエストをブロックするルールは一致しなくなります。[ヘッダーとクエリの値を秘匿化または削除する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values)を参照してください。 |
| `SELF_HOSTED_AGENT_PROXY_REDACT_QUERY_KEYS` | なし | [ベストエフォート](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#limits-of-query-redaction)で、Anthropic のチェックに `redacted-by-agent-proxy` として渡される値を持つクエリパラメータ。秘匿化された値を比較してリクエストをブロックするルールは一致しなくなります。[ヘッダーとクエリの値を秘匿化または削除する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values)を参照してください。 |
| `SELF_HOSTED_AGENT_PROXY_EXTRA_ALLOWED_ORG_IDS` | なし | セッション内のプログラムが API キーを使用できる、他の Anthropic 組織の ID（カンマ区切り）。[Agent Proxy を通じて他の組織の API キーを許可する](#allow-api-keys-from-other-organizations-through-the-agent-proxy)を参照してください。 |
| `SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` | なし | [フックフォルダ](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#where-a-request-hook-lives)の絶対パス |
| `SELF_HOSTED_AGENT_PROXY_HOOK_TIMEOUT_SEC` | `30` | [リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)の 1 回の実行にかけられる時間（1 から 240 までの整数の秒数） |
| `SELF_HOSTED_AGENT_PROXY_HOOK_MAX_PROCESSES` | `64` | 同時に実行できるリクエストフックの数（1 から 1024 まで） |
| `SELF_HOSTED_AGENT_PROXY_HOOK_MAX_BODY_BYTES` | 64 MiB | リクエストフックに渡されるリクエスト本文の最大バイト数。整数のバイト数を設定します。`0` を指定すると、すべての本文が全体のまま渡されます。 |
| `SELF_HOSTED_AGENT_PROXY_LOG_LEVEL` | `info` | `info` または `debug`。`debug` は問題を調査している間のみ使用してください。 |
| `SELF_HOSTED_AGENT_PROXY_LOG_FILE` | なし | 標準エラー出力の代わりにログ行を追記するファイルの絶対パス |
| `GOMEMLIMIT` | なし | プロキシのランタイムのメモリ制限（`2GiB` など） |
| `GOOGLE_APPLICATION_CREDENTIALS` | なし | メタデータサーバーの代わりに使用する、プロキシの Google Cloud ID 用の[認証情報ファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#google-cloud-identity-for-the-agent-proxy)のパス |
| `AWS_EC2_METADATA_SERVICE_ENDPOINT` | なし | AWS で、移動したインスタンスメタデータサービス：ホストが IP アドレスである `http://` または `https://` の URL。ホスト名は拒否されます。プロキシはこのアドレスにセッションのトラフィックを送信しません。 |
| `GCE_METADATA_HOST` | `169.254.169.254` | Google Cloud で、メタデータサーバーの IP アドレス（ポートは任意）。IPv6 アドレスは角括弧で囲みます。ホスト名は拒否され、プロキシはこのアドレスにセッションのトラフィックを送信しません。 |

リスナーがループバック IP アドレス上にある場合を除き、リスナーには TLS が必要です。デフォルトのままではプロキシは起動しません。`:8080` はすべてのインターフェースでリッスンするためです。

TLS は次のいずれか 1 つの方法でのみセットアップしてください。

* **リスナーでの TLS**：`SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE` と `SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE` の両方の環境変数を設定します。
* **プロキシの前段での TLS**：[TLS ターミネーター](#tls-terminators-in-front-of-a-self-hosted-agent-proxy)の背後で、`SELF_HOSTED_AGENT_PROXY_TLS_TERMINATED_IN_FRONT` 環境変数を `true` に設定します。

ログファイル、ID ヘッダー、接続数の上限は、次の点に留意してセットアップしてください。

* **ログファイル**：プロキシは `SELF_HOSTED_AGENT_PROXY_LOG_FILE` で指定されたファイルのローテーションもサイズ制限も行わないため、logrotate などのツールで `copytruncate` を使用してローテーションしてください。
* **ID ヘッダー**：プロキシの前段にあるサインインプロキシやロードバランサーが、`X-Forwarded-User` などユーザーを識別するヘッダーを追加する場合は、それらを `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` に列挙してください。
* **接続**：プロキシが同時に処理する接続は最大 1024 です。`GOMEMLIMIT` が設定されている場合、制限 4 MiB ごとに最大 1 接続を処理します。

### Agent Proxy を通じて他の組織の API キーを許可する

セッション内のプログラムが別の組織のキーで Claude API を呼び出すと、呼び出しが 403 で失敗することがあります。セッションは claude.ai の組織で実行されるため、Claude Console の API キーも別の組織のものとして扱われます。[他の組織の API キーを許可する](https://code.claude.com/docs/ja/cloud-environments.md#allow-keys-from-other-organizations) claude.ai の設定は、プロキシの背後にあるセッションには適用されません。

組織を許可するには、その完全な ID（UUID）をプロキシのすべてのコピーの `SELF_HOSTED_AGENT_PROXY_EXTRA_ALLOWED_ORG_IDS` [環境変数](#run-the-agent-proxy-as-a-service)に追加し、プロキシを再起動します。Console 組織の ID は [platform.claude.com/settings/organization](https://platform.claude.com/settings/organization) で確認できます。

> [!WARNING]
>
> プロキシの背後にあるすべてのセッションが、列挙された組織にデータを送信できるため、自分が管理する組織のみを列挙してください。

列挙された組織のキーを使用しても、[一部の呼び出し](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#claude-api-errors-for-programs-in-a-session)は失敗することがあります。プログラムがそれらを必要とする場合は、セッションの外で実行してください。

### Agent Proxy の起動に失敗した場合の終了ステータス

Agent Proxy の起動に失敗すると、`claude self-hosted-agent-proxy run` は次のいずれかのステータスで終了します。

* **2**：設定が欠落しているか無効である、またはプロキシが使用できないログファイルやフックフォルダ。`invalid setting: SELF_HOSTED_AGENT_PROXY_CA_FILE: required` のようなメッセージには変数名が示されますが、その値は示されません。
* **78**：Agent Proxy キーの欠落や `run` コマンドの入力ミスなど、再起動では解決しない拒否。`run` がプロキシをダウンロードする必要がある場合、期限切れまたは入力ミスのあるキーや、サポートされなくなったバージョンでも 78 で終了します。プロキシがすでにダウンロード済みの場合、拒否されたキーは [`/readyz` が 503 を返す](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting#errors-from-the-agent-proxy)形で現れます。
* **1**：ダウンロードの失敗や、プロキシが読み込めない CA ファイルなど、その他の失敗。

## セルフホスト型 Agent Proxy が読み取るファイル

Agent Proxy は、その設定で指定されたファイルと、[シークレットファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secrets-file-entries)内の `file:` パスを読み取るため、プロキシのアカウントがそれらすべてを読み取れる必要があります。

* **Agent Proxy キー**：プロキシのアカウントだけが読み取れるファイルに保存します。変更するには、[Agent Proxy キーを置き換える](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#replace-the-agent-proxy-key)を参照してください。
* **インターセプト用 CA**：CA 証明書と、その暗号化されていない 2048 ビット以上の RSA 秘密鍵を含む 1 つの PEM ファイル。証明書は CA（`basicConstraints=critical,CA:TRUE`）であり、証明書への署名を許可し、サブジェクト鍵識別子を持っている必要があります。プロキシはこの CA を使用して、セッションが接続する各ホストの証明書に署名するため、セッションが信頼するのはこの CA の証明書であり、その鍵ではありません。
* **リスナー証明書と鍵**：PEM ファイル。証明書はサービング CA によって署名され、`serverAuth` を許可し、ランナーが接続する各アドレスをサブジェクト代替名に `DNS:` または `IP:` エントリとして含みます。サービング CA の証明書は、証明書への署名を許可する CA（`basicConstraints=critical,CA:TRUE`）です。リスナーがループバック IP アドレス上にある場合や、[TLS ターミネーター](#tls-terminators-in-front-of-a-self-hosted-agent-proxy)の背後にある場合は不要です。
* **シークレットファイル**：任意。[シークレット参照](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secret-references)を参照してください。

Claude Code はプロキシをダウンロードする際にライセンスとベータ版の通知を出力します。プロキシがサービスとして実行されている場合はログに出力されます。最初のダウンロード後、`LICENSE.txt` と `THIRD_PARTY_NOTICES.txt` は、ダウンロードされたプロキシと同じ `claude-agent-proxy/versions/<version>/` に置かれます。このフォルダはプロキシのアカウントの `$XDG_DATA_HOME` 配下にあり、デフォルトでは `~/.local/share` です。

### Agent Proxy が信頼する証明書

プライベート CA を使用するホストを信頼するには、その CA の証明書をプロキシのマシンのトラストストアに追加し、[プロキシを再起動](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)します。プロキシは、マシンの信頼済み証明書を使用して Anthropic API とセッションが呼び出すホストを検証し、`SSL_CERT_FILE` と `SSL_CERT_DIR` にも従います。最小構成のコンテナイメージには CA 証明書を含める必要があります。ポッドの場合は、プライベート CA をイメージのトラストストアに追加してください。

## Agent Proxy をサービスとして実行する

Agent Proxy の設定を変更するには、その環境変数を編集してからプロキシを再起動します。プロキシが[ランナーのリース期間より長く](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)停止したままになると、ランナーが終了してセッションが中断されることがあります。

VM または Kubernetes で変数を編集します。

* **VM の場合**：`sudo systemctl edit agent-proxy` を実行し、`[Service]` 行の下の `Environment=` 行に変数の値全体を設定して、プロキシを再起動します。この行は、サービスファイル内の同じ変数を上書きします。`EnvironmentFile=` のファイルがその変数を設定している場合は、そちらで編集してください。そのファイルはすべての `Environment=` 行を上書きするためです。
  * **サービスファイル自体を編集する場合**：再起動の前に `sudo systemctl daemon-reload` を実行します。
* **Kubernetes の場合**：ポッド仕様の `env` フィールドを編集し、変更したポッド仕様をロールアウトして、[ロールアウトの完了を待ちます](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)。

[企業の送信プロキシ](#plan-the-agent-proxy%E2%80%99s-network)の URL にパスワードが含まれる場合は、root だけが読み取れる `EnvironmentFile=` に記述するか、`secretKeyRef` を使用して Secret から読み取ってください。

[ユニットの例](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#write-the-agent-proxy-service)にある再起動、停止、メモリ不足に関する行はそのまま残してください。リクエストフックや 1024 未満のポートが必要な場合は、`sudo systemctl edit agent-proxy` で行を追加します。

* **リクエストフック**：`Environment=SELF_HOSTED_AGENT_PROXY_HOOKS_DIR=/etc/agent-proxy/hooks` を追加し、リクエストフックのタイムアウトに 15 秒を加えた合計が 30 秒を超える場合は、`TimeoutStopSec` をその合計まで引き上げます。
* **1024 未満のポート**：`AmbientCapabilities=CAP_NET_BIND_SERVICE` を追加します。プロキシに root は必要ありません。

### セルフホスト型 Agent Proxy の前段にある TLS ターミネーター

`SELF_HOSTED_AGENT_PROXY_TLS_TERMINATED_IN_FRONT=true` を設定すると、ランナーとセッションの認証情報（ランナーが起動時に使用するシークレットを含む）は、ターミネーターからリスナーまでの区間を平文の HTTP で通過します。この区間は、ループバック上、またはターミネーターだけが到達できるプライベートネットワーク上に置いてください。

ターミネーターの背後では、プロキシの設定と使用する証明書を変更します。

* **プロキシの設定**：プロキシは独自の証明書や鍵を持ちません。`SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE` と `SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE` をユニットまたはポッド仕様に含めないでください。含めるとプロキシは起動を拒否します。
* **証明書**：手順で `tls.crt` または `serving-ca.crt` を確認またはインストールする箇所では、ターミネーターの証明書と、それに署名する CA を使用します。証明書には引き続きランナーが使用するホストを記載し、インターセプト用 CA は変更しません。ターミネーターの CA が公開 CA である場合、ランナーのシステム CA バンドルにそのための追加は不要です。

## ポート、ヘルスチェック、ネットワーク

セルフホスト型 Agent Proxy には 2 つのリスナーがあります。

* **リスナー**（`SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR`）：ランナーとセッションは、HTTPS プロキシに接続するのと同様にここに接続します。
* **ヘルスリスナー**（`SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR`）：平文の HTTP。`127.0.0.1` 上に置くか、モニタリング、プローブ、ロードバランサーのヘルスチェックからのみ到達できるようにするのが最適です。`GET /healthz` はプロセスの実行中は 200 を返し、`GET /readyz` は Anthropic がハートビートを受け付けた時点から 200 を返します。

ロードバランサーの背後でプロキシの複数のコピーを実行する場合は、`/readyz` が 503 を返すコピーをロードバランサーが切り離すようにしてください。コピーを 1 つだけ実行する場合は、シャットダウンまで接続を受け付け続けるため、切り離さずに残してください。

`SIGTERM`、`SIGINT`、または `SIGHUP` を受け取ると、プロキシは処理中のリクエストが完了するのを最大 15 秒待ち、約 25 秒以内に終了します。リクエストフックがインストールされている場合は、フックのタイムアウトに 5 秒を加えた時間の方が長ければ、代わりにその時間まで待ちます。

### Agent Proxy のネットワークを計画する

[各マシンのネットワークアクセス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#network-access-for-each-machine)のルールを、次の点に留意して設定してください。

* **受信**：リスナー（またはその前段の TLS ターミネーター）へのアクセスは[ランナー](https://code.claude.com/docs/ja/self-hosted-environments#key-concepts)からのみ許可し、その他のクライアントはすべてブロックします。
* **送信**：開放したままにし、[デフォルトで許可される Anthropic ホスト](#anthropic-hosts-allowed-by-default)以外にセッションがどのホストに到達できるかは、[Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)で決定します。
* **セッションが必要としない範囲**：プロキシは[プライベートアドレス範囲に接続する](#cloud-services-and-refused-address-ranges)ため、クラスタのコントロールプレーン、管理ネットワークや本番ネットワーク、ランナーのネットワークなどの範囲への新規接続をブロックしてください。クラウドやプラットフォームのメタデータアドレスがリンクローカルでない場合は、プロキシのクラウド ID がそれを必要とする場合を除き、そのアドレスもブロックしてください。プロキシの送信経路とクラウド認証情報エンドポイントには到達できるようにしておきます。バンドルでは、[広範なドメインの確認](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy)も行ってください。
* **企業の送信プロキシ**：プロキシのマシンに、セッションが呼び出すホストと Anthropic API への直接の経路を用意してください。プロキシは OAuth 2.0 のトークンリクエストを行うときや、ランナーとセッションからの Anthropic API 呼び出しを含むトラフィックを転送するときには、直接接続し、`HTTPS_PROXY` と `NO_PROXY` を無視します。[シークレット参照](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secret-references)から取得した Google Cloud サービスアカウントキーによるトークンリクエストも直接接続します。

  プロキシ自身が行う、Anthropic API への HTTPS 呼び出しと、[クラウド ID](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#google-cloud-identity-for-the-agent-proxy) および Secret Manager のための AWS と Google Cloud への HTTPS 呼び出しは、`HTTPS_PROXY` と `NO_PROXY` に従います。[プロキシが中継する GitHub トラフィック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays)もこれらに従います。

## クラウドサービスと拒否されるアドレス範囲

プロキシがクラウド ID、シークレットマネージャー、OAuth 2.0 クライアント認証情報、または JWT ベアラー認証情報を使用する場合は、そのために呼び出すサービスへの送信アクセスも許可してください。これには、AWS STS と Secrets Manager、Google Cloud のトークンホストと `secretmanager.googleapis.com`、各 OAuth 認証情報のトークン URL が含まれます。[シークレット参照](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secret-references)から取得した Google Cloud サービスアカウントキーの場合は、`oauth2.googleapis.com` を許可してください。

プロキシは、自身のマシン上のループバックアドレス、リンクローカルアドレスと既知のクラウドメタデータアドレス、およびその他の特殊用途の範囲へのセッションリクエストの送信を拒否します。これには `198.18.0.0/15` と、IPv4 アドレスを埋め込む IPv6 範囲（NAT64、6to4、Teredo）が含まれます。プライベートアドレス範囲には接続するため、セッションはネットワーク内のホストを呼び出せます。

## デフォルトで許可される Anthropic ホスト

デフォルトでは、セルフホスト型 Agent Proxy の背後にあるセッションは、組織やセッションの種類に応じて、どの [Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)でも許可されていない一部の Anthropic ホストに到達できます。プロキシは、これらのホストへのリクエストを認証情報を追加せずに転送します。

デフォルトには次のホストが含まれます。

* **`*.frame.claudeusercontent.com`**：[アーティファクト](https://code.claude.com/docs/ja/artifacts.md)のホスト。組織外の人が公開したページも配信します
* **`code.claude.com`**：Claude Code のドキュメント
* **`claude.com/docs`、`claude.com/blog`、`claude.com/resources/articles`**：HTTPS 経由の `GET` および `HEAD` リクエスト

デフォルトでは、アーティファクトのホストと `code.claude.com` へのリクエストは `GET` と `HEAD` に限定されず、本文を含めることができます。バンドル内の[ドメインエントリ](https://claude.com/docs/claude-tag/admins/add-connections#add-a-domain)で、列挙されたホストのメソッドやパスを制限すると、そのバンドルが適用されるセッションは、そのホストについてバンドルで許可された範囲のみを利用できます。

デフォルトで許可されるホストへのリクエストは、次の方法でブロックできます。

* **バンドルでホストをブロックする**：ホストをブロック対象ドメインとしてバンドルに追加します。このブロックは、バンドルが適用されるセッションでデフォルトを上書きします。別のバンドルが同じホストを許可している場合は、[どのエントリが優先されるか](https://claude.com/docs/claude-tag/admins/attach-to-scope#allowed-and-blocked-domains)を確認してください。パスパターンなしで `claude.com` をブロックすると、そのすべてのパスがブロックされます。

  claude.ai/code のセッションや[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)など、Slack 以外で個人の claude.ai アカウントを使用するセッションには、バンドルの [**Everywhere** スイッチ](https://code.claude.com/docs/ja/self-hosted-agent-proxy#which-sessions-get-bundle-credentials)がオンの場合にブロックが適用されます。

* **リクエストフックを使用する**：バンドルの有無にかかわらずセッションでこれらのホストをブロックするには、[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)を作成し、[フックがホストをどのように照合するか](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#methods-hosts-and-paths-a-hook-matches)を確認してください。

アーティファクトのホストをブロックしても、アーティファクトツールはオフになりません。ツールをオフにするには、ランナーで [`CLAUDE_CODE_DISABLE_ARTIFACT`](https://code.claude.com/docs/ja/self-hosted-environments-reference#environment-variable-only-settings) 環境変数を `1` に設定してください。

## WebFetch とシェルコマンドに対してホストをブロックする

セッションがホストに到達できないようにするには、ランナーを[ランナー送信ルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)の下に置いたまま、プロキシでホストをブロックします。[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)を使用するか、ワイルドカード経由も含めて、どのバンドルや[直接追加されたコネクタまたはドメイン](https://code.claude.com/docs/ja/self-hosted-agent-proxy#which-sessions-get-bundle-credentials)もそのホストを許可していないことを確認してください。[デフォルトで許可される Anthropic ホスト](#anthropic-hosts-allowed-by-default)など、セッションがバンドルなしで到達できるホストもあります。GitHub については、[ホストのブロックの制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#limits-of-blocking-github-hosts-at-the-agent-proxy)を確認してください。

Claude Code の[サンドボックス設定](https://code.claude.com/docs/ja/settings-reference.md#sandbox-network)の `deniedDomains` にのみホストを列挙した場合、プロキシが許可していれば、Claude の [WebFetch ツール](https://code.claude.com/docs/ja/tools-reference.md#webfetch-tool-behavior)は引き続きそのホストに到達できます。サンドボックスのリストは、サンドボックス化されたシェルコマンドに適用されます。プロキシは WebFetch リクエストにもホストの認証情報を追加します。WebFetch をオフにするには、[セッションに届く管理設定](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies)の `permissions.deny` に `WebFetch` を追加してください。

## 次のステップ

* [セルフホスト型 Agent Proxy をセットアップする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md)：前提条件、セットアップ手順、ランナーをプロキシに向ける方法
* [セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy)：リクエストがプロキシをどのように通過するか、認証情報の取得元、主な制限
* [セルフホスト型 Agent Proxy が Anthropic に送信する内容](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md)：データフロー、リクエストのチェック、API 呼び出し、GitHub トラフィック
* [セルフホスト環境を本番環境にデプロイする](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md)：ランナーフリートの強化、送信、git
