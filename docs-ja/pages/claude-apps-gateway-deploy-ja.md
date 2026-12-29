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

# Claude apps gateway のデプロイと運用

> IdP にゲートウェイを登録し、コンテナをビルドして Kubernetes または Cloud Run にデプロイし、ヘルスチェック、シークレットローテーション、アップグレード、セキュリティを運用します。

> [!NOTE]
>
> **まずゲートウェイのネットワークを計画してください。** サインイン時、Claude Code は、ホスト名がパブリック IP アドレスに解決される Claude apps gateway を拒否します。インターネットから到達できないアドレスであっても同様です。
>
> Claude apps gateway は、シェルコマンドを実行するフックを含む設定をユーザーのマシンにプッシュできます。このチェックは、ユーザーがパブリックインターネット上の悪意のあるゲートウェイに誤ってサインインするのを防ぐのに役立ちます。自社のゲートウェイもインターネットから切り離しておいてください。
>
> ゲートウェイを実行する場所を選ぶ前に、ゲートウェイのアドレスを選んでください。通常は、ユーザーが内部ネットワーク上または VPN 経由でアクセスするプライベートアドレスです。内部ネットワークがパブリック IPv4 範囲を使用している場合は、ゲートウェイとユーザーのマシンの両方を含む範囲を 1 つ指定できます。Claude Code は、その一致をゲートウェイが内部ネットワーク上にあることを示すものとみなします。[ゲートウェイのアドレスを選択する](#choose-an-address-for-the-gateway) を参照してください。どちらもネットワークに合わない場合は、Anthropic のアカウントチームにお問い合わせください。

このページでは、[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) の運用側について説明します。ID プロバイダー（IdP）で OAuth クライアントを登録し、ゲートウェイをコンテナとしてデプロイし、日々運用します。ゲートウェイが起動時に読み込む `gateway.yaml` ファイルのすべてのオプションについては、[設定リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config.md) を参照してください。

## ID プロバイダーのセットアップ

単一のリダイレクト URI `https://<gateway>/oauth/callback` を持つ機密 OAuth/OpenID Connect（OIDC）ウェブアプリケーションを ID プロバイダーに登録し、ゲートウェイアクセスを持つべきユーザーまたはグループに割り当てます。ゲートウェイは、登録のクライアントシークレットを使用して IdP に対して認証します。IdP が代わりに[証明書認証情報](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#certificate-client-authentication)を使用する場合は、登録にアップロードした証明書を使用して認証します。

任意の OIDC 準拠 IdP が機能します：Okta、Microsoft Entra ID、Google Workspace、Keycloak、Dex、PingFederate など。IdP は 3 つの要件を満たす必要があります：

* `/.well-known/openid-configuration` を提供します。本番環境では HTTPS 経由です。ループバック [issuer](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#oidc) には `CLAUDE_GATEWAY_ALLOW_LOOPBACK=1` が必要です。
* 認可コードフローをサポートします。IdP が PKCE（Proof Key for Code Exchange）を拒否する場合は、`oidc.use_pkce: false` を設定します。
* id\_token で `email` と必要に応じて `groups` を返すか、`oidc.userinfo_fallback: true` で userinfo エンドポイントから提供します

プライベート PKI の場合は、`oidc.ca_cert_pem` を設定します。

### Okta を設定する

`oidc.issuer` が `https://example.okta.com` などの Okta の org 認可サーバーである場合は、メールとグループのクレームを取得するために次の変更を行います：

* id\_token が `email` と `groups` を省略する場合があるため、`oidc.userinfo_fallback: true` を設定します
* グループの場合は、`oidc.scopes: [openid, profile, email, offline_access, groups]` を設定し、アプリのグループクレームフィルターでグループを許可します

`https://example.okta.com/oauth2/default` などのカスタム認可サーバーを使用する場合は、id\_token で `email` と必要に応じて `groups` を返すように設定します。

### Microsoft Entra ID を設定する

Microsoft Entra ID で開発者をサインインさせるには、`oidc.issuer` を `https://login.microsoftonline.com/<tenant-id>/v2.0` に設定します。グループで開発者を照合するには、Entra がグループまたはアプリロールを送信するようにします：

* **グループ**：アプリ登録に[グループクレームを追加](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims#configure-groups-optional-claims)します。デフォルトのように Entra がグループのオブジェクト ID を発行する場合は、`managed.policies.match.groups` でそれらの ID を使用します。
* **アプリロール**：人間が読める名前を使用するには、[アプリロールを定義して割り当て](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)、`oidc.groups_claim: roles` を設定します

### Google Workspace を設定する

Google Workspace で開発者をサインインさせるには、`oidc.issuer` を `https://accounts.google.com` に設定します。Google からグループとリフレッシュトークンを取得するには、次のキーを設定します：

* **グループ**：Google の id\_token はグループを含まないため、グループベースの `allowed_groups` または `managed.policies` を使用するには [`oidc.google_groups`](https://code.claude.com/docs/ja/claude-apps-gateway-config#oidc) を設定します。これを設定しない場合は、メンバーシップゲーティングに `oidc.allowed_email_domains` を使用し、ポリシー割り当てに `managed.policies.match.email_domain` を使用します。
* **リフレッシュトークン**：Google は `offline_access` スコープを無視するため、`oidc.scopes: [openid, profile, email]` と `oidc.extra_auth_params: { access_type: offline, prompt: consent }` を設定します

### リフレッシュトークンでセッションを更新する

リフレッシュトークンにより、ゲートウェイは開発者のセッションをサイレントに更新できます。IdP がユーザーを無効にして次のリフレッシュを拒否すると、セッションは [`ttl_hours`](https://code.claude.com/docs/ja/claude-apps-gateway-config#session) 以内に終了します。

ゲートウェイはデフォルトでリフレッシュトークンを取得するために `offline_access` をリクエストします。IdP がオフラインアクセスに明示的な同意を必要とする場合は、OAuth クライアントを設定してそれを許可します。

> [!WARNING]
>
> IdP がリフレッシュトークンを発行できない場合、開発者はセッションの有効期限が切れるとブラウザログインを再実行します。これが 1 時間ごとに発生するのを防ぐには、[`session.ttl_hours`](https://code.claude.com/docs/ja/claude-apps-gateway-config#session) を `8` または `12` に上げます。その場合、無効にされたユーザーはより長い TTL が経過するまでアクセスを保持します。

## デプロイ

ゲートウェイは単一のステートレス Linux バイナリで、Postgres を通じて調整されるため、環境内で他のステートレスサービスをデプロイするのと同じ方法でデプロイします。ゲートウェイはネットワーク内に置き、開発者が HTTPS 経由で到達でき、ゲートウェイから IdP に到達できるようにします。また、本番認証情報を保持する他のサービスと同様に扱います。

デプロイメントを実行する場所を超えて形作るいくつかの決定があります：

* **コスト**：ゲートウェイの個別ライセンスまたはシートごとの料金はありません。ゲートウェイは `claude` バイナリの一部であるため、既存のコミットメントを通じて推論に対して支払い、ゲートウェイを実行するコンピュートに対しても支払います。
* **バイパス**：ゲートウェイは、モデルへの唯一のルートがそれを通過することを強制しません。独自の認証情報を持つ開発者は引き続きプロバイダーを直接呼び出すことができるため、そのパスを閉じることはネットワークポリシーの決定です。例えば、`api.anthropic.com` へのエグレスをゲートウェイ以外からブロックします。そのエグレスをブロックすると、各開発者のマシンから `api.anthropic.com` を呼び出す [WebFetch ドメインセーフティチェック](https://code.claude.com/docs/ja/data-usage.md#webfetch-domain-safety-check) も破壊されます。管理ポリシーで `skipWebFetchPreflight: true` を設定して無効にします。
* **複数ゲートウェイ**：各ゲートウェイは独自の設定を持つ個別のデプロイです。Claude Code は `CLAUDE_CONFIG_DIR` ディレクトリごとに 1 つのゲートウェイサインインを保持するため、ゲートウェイを切り替える開発者は再度サインインします。複数の OIDC issuer を提供するには、個別のインスタンスを実行します。
* **サーバーレス**：Cloud Run は、`min-instances: 1` を設定してコールド OIDC ディスカバリーを回避すれば機能します。Lambda と Cloud Functions は機能しません。ゲートウェイは長時間実行 HTTP サーバーであるためです。

### ロードバランサーまたは ingress を設定する

ゲートウェイの前にロードバランサーまたは ingress を配置する場合は、次の設定を確認してください：

* **クライアントアドレス**：ロードバランサーが各クライアントのアドレスを `X-Forwarded-For` に追加する場合は、ロードバランサーのソース範囲を [`listen.trusted_proxies`](https://code.claude.com/docs/ja/claude-apps-gateway-config#listen) に記載します。記載するまでは、開発者は IP ごとの 1 つの[サインイン制限](#large-rollouts)を共有し、ゲートウェイは [`access_control`](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning) リストと監査イベントにロードバランサーの IP を使用します。[Google Cloud](https://code.claude.com/docs/ja/claude-apps-gateway-on-gcp.md) と [AWS](https://code.claude.com/docs/ja/claude-apps-gateway-on-aws.md) の実装例に値が示されています。
* **リダイレクト**：ゲートウェイのデバイス認可とトークンエンドポイントへのリクエストをリダイレクトしないでください。例えば、ingress での HTTP から HTTPS へのリダイレクトやホスト正規化の書き換えなどです。Claude Code はこれらのリクエストでリダイレクトに従わないため、ingress ルールがそれらをリダイレクトするとサインインとトークン更新が破壊されます。
* **アイドルタイムアウト**：ロードバランサーのアイドルタイムアウトを、ゲートウェイのキープアライブ間隔より長く設定します。ALB の 60 秒などのデフォルトは、静かなストリームを開いたままにするのに十分です。

`provider: anthropic` 以外のすべての上流では、ゲートウェイはストリームが約 15 秒間サイレント状態になると SSE `ping` を書き込みます。v2.1.229 より古いゲートウェイは、これらの上流でサイレント期間中に何も送信しないため、更新するか[タイムアウトを引き上げて](https://code.claude.com/docs/ja/claude-apps-gateway-on-aws.md#troubleshooting)ください。`provider: anthropic` では、ゲートウェイは Anthropic API 独自の ping をそのまま渡します。

### ゲートウェイのアドレスを選択する

Claude Code は、次の 2 つの方法のいずれかでゲートウェイのアドレスを受け付けます：

* **プライベートアドレス**：ゲートウェイを内部ロードバランサーまたは VPN の背後に配置し、RFC 1918 や CGNAT `100.64.0.0/10` などのプライベートアドレスにのみ解決されるホスト名を使用します。ユーザーのマシンはどのアドレスでもかまいません。[プライベートネットワークの前提条件](https://code.claude.com/docs/ja/claude-apps-gateway#prerequisites) に、受け付けられる範囲が記載されています。
* **宣言済みブロック**：内部ネットワークが組織所有のパブリック IPv4 空間を使用している場合は、そのブロックを `gatewayInternalNetworks` 管理設定に記載します。ゲートウェイとユーザーのマシンの両方がそのブロック内にある必要があります。[所有するパブリックアドレス空間上のゲートウェイを許可する](https://code.claude.com/docs/ja/claude-apps-gateway#allow-a-gateway-on-public-address-space-you-own) を参照してください。

両方を含む単一のブロックがない場合は、代わりにゲートウェイにプライベートアドレスを割り当ててください。

### コンテナイメージ

標準 Claude Code リリースのネイティブ `claude` バイナリの周りに独自のイメージをビルドします：

1. ピン留めされたリリースからイメージアーキテクチャの Linux ビルドをダウンロードします：`https://downloads.claude.ai/claude-code-releases/<version>/<build>/claude`。`<version>` は[変更履歴](https://code.claude.com/docs/en/changelog.md)に記載されたリリース番号（`2.1.309` など）です。`<build>` は `linux-x64` または `linux-arm64` で、musl ベースのイメージの場合は `-musl` を付加します。
2. [バイナリの整合性とコード署名](https://code.claude.com/docs/ja/setup.md#binary-integrity-and-code-signing) で説明されているように、リリースの GPG 署名付き `manifest.json` に対して検証します。
3. `chmod +x claude` を実行してから、ビルドコンテキストにコピーします。

ビルドからリリースホストに到達できない場合は、リリースを内部レジストリにミラーリングしてください。また、フリートで実行するバージョンを固定してください。

バイナリを超えて、イメージは以下が必要です：

* **C ライブラリ**：glibc、または `-musl` ビルドの場合は musl。バイナリには他の動的依存関係はありません。
* **書き込み可能な状態ディレクトリ**：ゲートウェイは任意のユーザーとして実行されますが、最小限のイメージには書き込み可能なホームがありません。`CLAUDE_CONFIG_DIR` を `/tmp/.claude` などの書き込み可能なパスに設定します。
* **コンテナのコマンド**: `claude gateway --config /etc/claude/gateway.yaml`。設定ファイルは読み取り専用でマウントし、シークレットは環境変数として渡します。ゲートウェイは `listen.port`（デフォルトは `8080`）でリッスンします。

### Kubernetes

ゲートウェイをデプロイメントとして実行します。他のステートレスサービスと同様です：

* ConfigMap から設定をマウントし、Secret からシークレットをマウントします。YAML で `${file:/path/to/secret}` または環境変数を通じてシークレットを参照します
* Ingress で TLS を終了し、`listen.public_url` を Ingress ホスト名に設定します
* readiness プローブを `GET /readyz` に、liveness プローブを `GET /healthz` に指定します

ECS Fargate または EKS、Amazon RDS、AWS Secrets Manager を使用した AWS での具体例については、[AWS へのデプロイ](https://code.claude.com/docs/ja/claude-apps-gateway-on-aws.md)を参照してください。

静的キーよりもプラットフォームのワークロードアイデンティティを優先します。[`upstreams` リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config#upstreams) にはプラットフォームごとのセットアップ詳細があります。

### Cloud Run

Cloud Run でゲートウェイを実行するには、サービスを以下のように設定します：

* `listen.port` をデフォルトの `8080` のままにします。これは Cloud Run のデフォルト `PORT` と一致するか、`port: ${PORT}` を設定します
* `/login` は[パブリックアドレスを拒否](https://code.claude.com/docs/ja/claude-apps-gateway#prerequisites)し、`*.run.app` URL はパブリックアドレスに解決されるため、`public_url` を内部ロードバランサーの `https://` オリジンに設定します。ネットワーク上で `*.run.app` が Private Service Connect と Cloud DNS プライベートゾーンを通じてプライベートに解決される場合は、Cloud Run URL を使用できます。
* シークレットボリュームとして設定をマウントします
* `min-instances: 1` を設定して、最初のリクエストでコールド OIDC ディスカバリーを回避します

Google Cloud での完全な実装例（Cloud Run または GKE、Cloud SQL、Secret Manager をカバー）については、[Google Cloud にデプロイする](https://code.claude.com/docs/ja/claude-apps-gateway-on-gcp.md) を参照してください。

### ゲートウェイ URL を開発者マシンにプッシュする

ゲートウェイが稼働したら、MDM を通じて、または OS ごとの `managed-settings.json` を直接書き込むことで、管理設定を通じて各開発者のマシンに `forceLoginMethod`、`forceLoginGatewayUrl`、および `parentSettingsBehavior: "merge"` をプッシュします。

これらの設定をデプロイすると、Claude Code は残存する API キーや claude.ai ログインをサインインとして受け付けなくなるため、プッシュはサインイン手順と併せて計画してください。[Administrator policy requires a Cloud gateway sign-in](https://code.claude.com/docs/ja/errors.md#administrator-policy-requires-a-cloud-gateway-sign-in) は開発者が見るメッセージについて説明しています。

ファイルパスについては[各メカニズムがポリシーを保存する場所](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)を参照し、Claude Desktop `bootstrapUrl` 相当については[クライアント側の管理設定](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#client-side-managed-settings)を参照してください。

### 大規模なロールアウト

サインインはクライアント IP アドレスごとにレート制限されており、デフォルトは小規模なチームに適しています。各アドレスは 10 分ごとに 30 回のサインイン開始と 10 回のコード送信を取得します。数千人の開発者へのロールアウトは、次の 2 つの理由のいずれかで、最初の朝にこれらの制限に達する可能性があります：

* **ゲートウェイがロードバランサーの向こう側を見ることができません。** [`listen.trusted_proxies`](https://code.claude.com/docs/ja/claude-apps-gateway-config#listen) がない場合、すべての開発者はロードバランサーのアドレスから来ているように見え、1 つの制限を共有します。ゲートウェイは、`X-Forwarded-For` ヘッダーを初めて無視したときに警告をログに記録します。ロードバランサーが [`listen.trusted_proxies` に含めるべきもの](https://code.claude.com/docs/ja/claude-apps-gateway-config#listen) である場合は、他の何かを変更する前にそれを記載してください。それでも開発者が 1 つのアドレスを共有している場合は、[`rate_limits`](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning) を引き上げます。
* **多くの開発者が少数の NAT または VPN エグレスアドレスを共有しています。** `trusted_proxies` が正しい場合でも、それらのアドレスの制限を共有します。[`rate_limits`](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning) を引き上げて適合させます。

`max` のサイズを決定するには、開発者をそれらが共有するエグレスアドレスで割ります。1 つの `window_seconds` 期間内にそれらのうち何人がサインインするかを推定します。デフォルトは 10 分です。その後、リトライと Claude Code と Claude Desktop の両方にサインインする開発者をカバーするために 2 倍にします。

例えば、10,000 人の開発者が 4 つのエグレスアドレスの背後にあり、1 時間にわたって均等にサインインします。これは、アドレスごとに 2,500 人の開発者で、各 10 分ごとに約 420 人です。これを 2 倍にして 1,000 に切り上げます。以下の例は両方の制限を 1,000 に設定します：

```yaml theme={null}
rate_limits:
  device_authorization: { max: 1000, window_seconds: 600 }
  device_verify: { max: 1000, window_seconds: 600 }
```

`device_verify` は、別の開発者のサインインコードを推測するのを防ぐものであるため、推定で必要となる分だけ引き上げます。これらの制限でも、コードは 20 文字のアルファベットから 8 文字で、10 分後に期限切れになるため、推測は依然として現実的ではありません。[ユーザーコードブルートフォース耐性](#user-code-brute-force-resistance) を参照してください。

IdP がリフレッシュトークンを発行する場合、Claude Code はセッションをサイレントに更新するため、ロールアウト後に制限を戻すことができます。リフレッシュトークンがない場合、開発者は [`session.ttl_hours`](https://code.claude.com/docs/ja/claude-apps-gateway-config#session) ごとに再度サインインします。その定常状態レートの両方の制限のサイズを決定し、それらを引き上げたままにします。

制限に達すると、Claude Code v2.1.274 以降は `The gateway is limiting sign-in attempts right now` を表示します。v2.1.274 以降のゲートウェイは、検証ページに `Too many attempts came from your network address` を表示し、確認する設定を表示します。また、変更する設定に名前を付ける `sign-in refused` ログ行も書き込みます。

## 運用

ゲートウェイがトラフィックを処理するようになると、日々の運用はログの確認、ヘルスチェック、そして自社のスケジュールに沿ったシークレットのローテーションになります。

### ログ

Claude apps ゲートウェイは 2 種類のストリームを stderr に書き出します。

* **監査イベント**: セキュリティに関わるイベントごとに 1 行の JSON を出力します。stderr をログアグリゲーターにパイプしてください。

  出力されるイベントは `config.load`、`session.mint`、`session.refresh`、`device.authorize`、`device.verify`、`device.callback`、`device.token`、`auth.denied`、`access.denied`、`access.public_client`、`inference`、`managed.serve`、`desktop_bootstrap.serve`、`desktop_bootstrap.denied`、`spend.blocked`、`admin.denied`、`admin.limit.upsert`、`admin.limit.delete` です。フィールドはイベントによって異なります。

  * 成功した mint および refresh イベントには `sub`、`email`、`client_ip`、および結果が含まれます
  * `auth.denied` と `access.denied` には理由とクライアント IP が含まれ、`auth.denied` にはさらにリクエストパスが含まれます。これらの拒否の時点ではユーザー ID が存在しないためです。`access.denied` の理由のうち 2 つは、イベントに含まれる内容を変えます。
    * `xff_unparseable`: 読み取れなかった `X-Forwarded-For` のエントリもイベントに含まれます
    * `client_ip_unknown`: `access_control` リストが設定されている状態で接続にピアアドレスがなかったため、イベントにクライアント IP は含まれません
  * `access.public_client` には、`access_control.allow_cidrs` が空の状態でパブリックアドレスから届いた、プロセスごとの最初のリクエストのクライアント IP が含まれます。ゲートウェイはそのリクエストを通常どおり処理します。このイベントは、ゲートウェイがパブリックインターネットから到達可能である可能性を示します。何がパブリックとみなされるか、および推奨される許可リストについては、[`access_control` リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning)を参照してください。
  * `inference` には、どのアップストリームがリクエストを処理したか、レスポンスのステータス、およびアップストリームのサポートに伝えるための `upstream_request_id` または `upstream_cloud_request_id`（存在する場合）が記録されます。`upstream_request_id` にはゲートウェイサーバーで Claude Code v2.1.295 以降が、`upstream_cloud_request_id` には v2.1.311 以降が必要です。
  * `desktop_bootstrap.denied` には、拒否された Claude Desktop のブートストラップ取得が、理由（`not_configured`、`policy_not_opted_in`、または `no_policy_matched`）およびユーザーの ID とともに記録されます
  * `spend.metered` には、`admin.billing_group_tag` を使って[グループ別に利用額をログに記録する](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#log-spend-by-group)場合に、リクエストのトークン数と推定コストが記録されます
  * `guardrail.trace` には、[どのフィルターが発動したか](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#log-which-guardrail-filter-fired)が記録されます。一致したテキストは記録されません
  * `admin.denied` には、拒否された管理 API の認証試行が、クライアント IP、メソッド、パス、および次のいずれかの理由とともに記録されます。提示された鍵情報は記録されません。
    * `invalid_key`: `x-api-key` ヘッダーがどの設定済みキーとも一致しませんでした
    * `bearer_rejected`: リクエストに `Authorization` ヘッダーのみがあり、それが `admin.admin_groups` のゲートウェイセッションとして検証されませんでした
    * `no_credentials`: どちらのヘッダーもありませんでした
* **運用ログ**: 起動、警告、アップストリームのエラーについて、`[gateway]` というプレフィックスの付いた人間が読める形式の行を出力します

#### 運用ログのレベルを設定する

運用ログに記録する量を変更するには、`CLAUDE_GATEWAY_LOG_LEVEL` 環境変数を `debug`、`info`、`warn`、`error` のいずれかに設定します。デフォルトは `info` です。ゲートウェイはどのレベルでも監査イベントを出力します。

`debug` では、サインインとリフレッシュのたびに id\_token に含まれるクレームの名前（値ではありません）もログに記録され、`userinfo_fallback` が何らかのクレームを提供した場合は userinfo クレームの名前も記録されます。これにより、PII をログに残さずに `email_claim` と `groups_claim` の設定を診断できます。

#### 開発者のゲートウェイトークンを使用している他のプログラムを見つける

Claude Code 以外のプログラムが開発者のゲートウェイトークンを使用していないか調べるには、その開発者の `inference` 監査イベントの `user_agent` フィールドを確認します。Claude Code と Claude Desktop は `claude-cli/` で始まるか `Claude/` を含む値を送信するため、それ以外の値は別のプログラムを示しています。ゲートウェイサーバーで Claude Code v2.1.340 以降が必要です。

プログラムは Claude Code と同じ値を送信することができ、[ゲートウェイはどのプログラムがサインインしているかを検証できません](https://code.claude.com/docs/ja/claude-apps-gateway#other-gateway-implementations)。同じ `inference` イベントでは、次のフィールドも別のプログラムを示している可能性があります。

* `client_ip`: その開発者にとって通常とは異なるアドレスを探します。
* `request_id_from_client`: `true` を探します。Claude Code と Claude Desktop からのリクエストでは、ゲートウェイがリクエスト ID を生成するためです。

他のほとんどのプログラムを拒否するには、[`require_loaded_settings`](https://code.claude.com/docs/ja/claude-apps-gateway-config#reject-most-programs-other-than-claude-code) 設定をオンにします。

#### 運用ログを JSON として書き出す

ログコレクターが各行のレベルを JSON フィールドから読み取る場合は、ゲートウェイの環境で `CLAUDE_GATEWAY_LOG_FORMAT=json` を設定します。ゲートウェイサーバーで Claude Code v2.1.319 以降が必要です。

これにより、各運用ログ行は `severity`、`time`、`message` を持つ 1 つのオブジェクトになります。

```json theme={null}
{"severity":"INFO","time":"2026-11-04T17:03:21.512Z","message":"claude gateway listening on http://0.0.0.0:8080"}
```

`severity` は大文字で表したログレベルで、`warn` は `WARNING` と書かれます。

また、ゲートウェイは起動のたびに、ネットワーク構成にかかわらず、パブリックインターネットに公開しないよう注意を促す `WARNING` 行を 1 行書き出します。これを非表示にするには、ゲートウェイの環境で `CLAUDE_GATEWAY_LOG_LEVEL=error` を設定します。その場合、コレクターが受け取るのは運用ログの `ERROR` 行のみになります。

同じく stderr に出力される監査イベントは変わりません。監査イベントには `ts` と `evt` が含まれ、`severity` は含まれません。

### ヘルスチェック

各レプリカを監視するには、liveness プローブとして `GET /healthz` を、readiness プローブとして `GET /readyz` を使用します。`/readyz` はストアに到達可能かどうかを検証します。[readiness の猶予期間](#readiness-grace-period)を設定した場合、ストアが応答しなくなってからその期間が経過するまで、`/readyz` は ready を報告し続けます。

どちらのエンドポイントも `access_control.allow_cidrs` の対象外であるため、アクセスを制限したリスナーでもプローブは動作し続けます。

### アップストリームへの同時リクエスト

デフォルトでは、各ゲートウェイレプリカがアップストリームに同時に送信するリクエストは最大 256 件です。ストリーミングレスポンスは、ストリームが終了するまでこの上限にカウントされます。

レプリカが上限に達している間に届いたリクエストは、ゲートウェイ内で空きスロットを待ちます。開発者からは、レスポンスの開始が遅い、またはハングしているように見えます。`provider: anthropic` のアップストリームでは、[`timeouts.upstream_ttfb_ms`](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning) より長く待ったリクエストはそのアップストリームをあきらめ、後続のアップストリームがそれを処理しない場合は 502 で失敗します。

`upstream requests:` を含む起動時のログ行に、有効な上限が表示されます。レプリカで開いているリクエストが上限を超えている間は、`client requests are open` を含む警告も最大で 1 分に 1 回ログに記録されます。

より多くのリクエストを同時に処理するには、2 つの方法があります。

* レプリカを追加する。
* 各レプリカの上限を引き上げる。ゲートウェイコンテナで `BUN_CONFIG_MAX_HTTP_REQUESTS` 環境変数を 1 から 65535 までの整数に設定し、コンテナを再起動します。

レプリカが上限に達するリクエストレートは、おおよそ上限をリクエストが開いている平均秒数で割った値です。たとえば、リクエストが平均 10 秒間開いている場合、デフォルトの上限 256 のレプリカは毎秒約 26 件のリクエストで上限に達します。

CPU に基づいてオートスケールしている場合、上限に達したレプリカはスケールアウトをトリガーせずにリクエストをキューに入れるため、レプリカが `client requests are open` の警告をログに記録するときの CPU レベルよりも低い値をターゲットに設定してください。

> [!WARNING]
>
> 開いているリクエストはすべて、ストリーミング中および空きスロットの待機中に、ゲートウェイプロセスのメモリを保持します。上限を 256 のままにしていても、待機中のリクエストはリクエストボディを保持するため、過負荷のレプリカのメモリは増え続けます。ピーク時に開いているリクエスト数に合わせてコンテナのメモリを見積もり、上限を変更する際はメモリを監視してください。メモリ不足になったレプリカは強制終了され、保持しているすべてのストリームが切断されます。

[`load_test_mode`](https://code.claude.com/docs/ja/claude-apps-gateway-config#load_test_mode) を使用した負荷テストでは、リクエストはこの上限で待機しませんが、レプリカは引き続き `client requests are open` の警告をログに記録します。

### `API_TIMEOUT_MS` をゲートウェイの最初のバイトまでの時間より大きく保つ

応答のないリクエストをより早く再試行するために [`API_TIMEOUT_MS`](https://code.claude.com/docs/ja/network-config#streaming-idle-watchdogs) を下げる場合は、ゲートウェイがストリーミングレスポンスの最初のバイトを送信するまでにかかる時間より大きい値を保ってください。それより長く待つリクエストはタイムアウトし、同じだけ待つ再試行もそれぞれタイムアウトするため、ターンが `Request timed out` で終了する可能性があります。

使用するアップストリームに応じて値を設定します。

* **`provider: anthropic`**: アップストリームが最初のイベントを送信するまでにかかる最長時間より大きい値を `API_TIMEOUT_MS` に設定します。
* **その他すべてのアップストリーム**: アップストリームがレスポンスヘッダーを返すまでにかかる最長時間より 20 秒以上大きい値を設定します。v2.1.229 より古いゲートウェイの場合は、`provider: anthropic` のルールを使用してください。

その時間に加えて、[空きスロットの待機](#concurrent-upstream-requests)と、[フェイルオーバー](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#multiple-upstreams)前のダウンしたアップストリームでの待機を考慮してください。また、最も長い[非ストリーミングリクエスト](https://code.claude.com/docs/ja/network-config.md#streaming-idle-watchdogs)よりも大きい値を保ってください。

### 最初のバイトの期限で応答のないリクエストをより早く再試行する

Claude Code が応答のないストリーミングリクエストをより早く再試行するようにするには、開発者のマシンで [`CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS`](https://code.claude.com/docs/ja/env-vars) を設定して、最初のバイトの期限を与えます。この期限は、最初の試行がレスポンスヘッダーを待つ時間を制限します。期限がない場合、その試行はデフォルトで 5〜6 分待つことがあります。開発者のマシンで Claude Code v2.1.307 以降が必要です。

この変数には、ミリ秒単位の正の整数を、[ゲートウェイポリシーの `env` ブロック](#deliver-the-value-in-a-policy)または開発者のシェルで設定します。値はゲートウェイの最長の[最初のバイトまでの時間](#keep-api_timeout_ms-above-the-gateways-time-to-first-byte)より大きく保ってください。そうしないと、ヘッダーの返却に時間がかかる正常なリクエストを Claude Code が中止して再送信する可能性があります。次の例では、開発者のシェルで 60 秒を設定します。

```bash theme={null}
export CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS=60000
```

`API_TIMEOUT_MS` は[ボディのアイドルタイムアウト](https://code.claude.com/docs/ja/network-config.md#streaming-idle-watchdogs)より十分に大きく保ってください。そうしないと、応答のない再送信 1 回でターンが [No response from API](https://code.claude.com/docs/ja/errors.md#no-response-from-api) で終了する可能性があります。

期限が発動したことを確認するには、開発者に[デバッグログ](https://code.claude.com/docs/ja/network-config.md#verify-your-configuration)を有効にして Claude Code を起動してもらい、ログで `[first-byte] no response headers` を検索します。

### 障害時の挙動

Postgres がダウンした場合、ゲートウェイ自体はサインイン済みの開発者へのサービスを継続し、新規のサインインは失敗します。開発者が実際に作業を続けられるかどうかは、オーケストレーターが readiness をどう扱うかによって決まります。

* **既存のセッション**: ベアラートークンは JWT シークレットでローカルに検証され、セッションのリフレッシュはストアにアクセスせず、ゲートウェイプロセスは引き続き推論を処理できます
* **新規のサインイン**: デバイスフローとそのレート制限カウンターは Postgres に保存されているため、Postgres が復旧するまで失敗します
* **[利用額上限の適用](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#postgres-availability)**: デフォルトでは障害中はフェイルオープンになるため、推論は引き続き流れます。計測なしで稼働するよりもブロックしたい場合は、フェイルクローズに切り替えてください
* **Readiness**: デフォルトでは、Postgres に到達できなくなるとすぐに `/readyz` が not-ready を報告するため、すべてのレプリカが同時に readiness チェックに失敗します。チェックに合格したレプリカにのみトラフィックが届く環境では、ゲートウェイがまだ処理できる推論を含むすべてのトラフィックが、Postgres が復旧するまで失敗します。`/healthz` の liveness プローブはその間も合格し続けます。

IdP がダウンした場合、既存のセッションは `ttl_hours` まで機能し、新規のログインは失敗します。セッションのリフレッシュには再試行を求める応答が返され、IdP が復旧すると成功します。IdP のメンテナンス時間が頻繁にある場合は、`ttl_hours` を長めに設定してください。

#### Readiness の猶予期間

データベースのフェイルオーバーのような短時間の Postgres 障害の間もサインイン済みの開発者が作業を続けられるようにするには、[`store.readiness_grace_seconds`](https://code.claude.com/docs/ja/claude-apps-gateway-config#store) をフェイルオーバーにかかる時間より長い値（たとえば `300`）に設定します。利用額上限が有効でデフォルトのフェイルオープン動作の場合、ready のままのレプリカを経由するリクエストは Postgres が復旧するまで計測されないため、値はフェイルオーバーをカバーできる範囲でできるだけ小さくしてください。[`enforcement.fail_closed_on_error: true`](https://code.claude.com/docs/ja/claude-apps-gateway-config#enforcement) を設定した場合、レプリカが readiness チェックに合格している間でも、Postgres が復旧するまでゲートウェイはサインイン済みの開発者の推論を `429` の `spend limit unavailable` メッセージで拒否します。

この設定には、ゲートウェイサーバーで Claude Code v2.1.282 以降が必要です。それより前のゲートウェイはこのキーを検出すると起動を拒否するため、キーを追加する前にすべてのレプリカをアップグレードしてください。ロールバックについては[アップグレード](#upgrades)で説明しています。

代わりに readiness プローブを `/healthz` に向けた場合も、障害中にレプリカはプローブに合格し続けますが、`/healthz` は not-ready を報告することがないため、Postgres 接続が復旧しないレプリカも合格し続けます。

### JWT シークレットのローテーション

既存のセッションが有効なままになるよう、署名シークレットは段階的にローテーションします。

1. 新しいシークレットを生成します。`session.jwt_secret` フィールドを、古いシークレットを先頭、新しいシークレットを末尾に置いた配列に設定し、デプロイをロールします。
2. すべてのレプリカが再起動したら、新しいシークレットを配列の先頭に移動し、再度ロールします。新しいトークンは新しいシークレットで署名され、古いトークンも引き続き検証されます。
3. すべてのレプリカが 2 回目の再起動を終えたら、`ttl_hours` の有効期間に余裕を加えた時間だけ待ちます。その後、古いシークレットを削除して再度ロールします。

全員に一度に再サインインさせるには、IdP でリフレッシュトークンを失効させてから、`session.jwt_secret` の値全体を新しいシークレットに置き換え、デプロイをロールします。

開発者 1 人をオフボーディングするには、IdP でそのユーザーを無効化し、リフレッシュトークンを失効させます。IdP が次のリフレッシュを拒否すれば、そのユーザーのセッションは `ttl_hours` の有効期間内に終了します。

### Postgres

ゲートウェイは状態を PostgreSQL データベースに保存します。

* **データベース**: PostgreSQL 本体（セルフホストまたはマネージド）で、[最小バージョン](https://code.claude.com/docs/ja/claude-apps-gateway#prerequisites)以降のもの。分散 SQL データベースなど、Postgres プロトコルを実装しているだけのデータベースはサポートされていません。
* **アドレス**: `store.postgres_url` には 1 つのホストを指定します。データベースに複数のノードがある場合は、マネージドサービスのエンドポイント、ロードバランサー、仮想 IP など、それらの前段にあるアドレスを使用してください。フェイルオーバーにかかる時間より長い [readiness の猶予期間](#readiness-grace-period)を設定してください。
* **TLS**: `store.postgres_url` の値で `sslmode=verify-full` を設定し、データベースの証明書に含まれるホスト名を使用します。[`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/ja/network-config#custom-ca-certificates) が指すファイルにデータベースの CA 証明書を追加してください。[Google Cloud ガイド](https://code.claude.com/docs/ja/claude-apps-gateway-on-gcp.md)では `sslmode=require` を使用しており、これは証明書を検証せずに接続を暗号化します。
* **ロール**: ゲートウェイは起動時およびアップグレードのたびに独自のスキーママイグレーションを適用するため、そのデータベースロールにはテーブルを作成および変更する権限が必要です。その権限付与の範囲を狭く保つため、ゲートウェイ専用のデータベースまたはスキーマを指定してください。

ゲートウェイは次のデータテーブルと `_migrations` テーブルを保持し、いずれも起動時のマイグレーションによって作成されます。

| テーブル | 内容 | 保持期間 |
| - | - | - |
| `kv` | デバイスグラント（10 分の TTL）とレート制限カウンター | 行ごとの TTL |
| `spend` | プリンシパルごとの期間累計の利用額カウンター（セント単位） | `admin.spend_retention_months`、デフォルトは 13 |
| `spend_limits` | 設定された利用額上限とプール予算 | API で削除されるまで |
| `admin_audit` | 管理 API による変更の記録 | `admin.audit_retention_days`、デフォルトは 365 |
| `principal_emails` | 各プリンシパルの最後に確認されたメールアドレス、表示名、IdP グループ。PII を含みます。 | 最後のアクティビティから `admin.identity_retention_days`、デフォルトは 90 |
| `principal_groups` | ゲートウェイ v2.1.317 以降で、各プリンシパルのトークンに含まれる IdP グループ（UTC の日単位）。PII を含みます。 | 行の日付から `admin.identity_retention_days`、デフォルトは 90 |
| `pooled_spend` | ゲートウェイ v2.1.316 以降で、各グループのプール予算に対する月ごとの利用額（セント単位）。 | `admin.spend_retention_months`、デフォルトは 13 |

30 秒ごとのループが TTL を過ぎた `kv` の行を期限切れにし、1 時間ごとのスイープが利用額テーブルの保持期間を適用します。

利用額上限を使用している場合、データベースを失うと利用額の追跡と上限も失われるため、定期的にデータベースをバックアップしてください。

#### 接続プールのサイズを決める

各レプリカは最大 [`store.max_connections`](https://code.claude.com/docs/ja/claude-apps-gateway-config#store) 個の Postgres 接続を開きます。デフォルトは 5 です。レプリカ数 × `store.max_connections` が、データベースがゲートウェイ用に残している接続数以下になるようにしてください。

* **レプリカ数**: 同時に稼働する最大数を数えます。オートスケーリングの最大値（オートスケールしていない場合はレプリカ数）から始め、ローリングアップデートで古いレプリカを停止する前に起動される追加のレプリカを加えます。デフォルト設定の Amazon ECS や Cloud Run では、それが同数に及ぶことがあります。
* **残りの接続数**: データベースの `max_connections` から、データベースが予約している分と他のクライアントが保持している分を差し引きます。PostgreSQL は `superuser_reserved_connections` を予約しており、デフォルトは 3 です。マネージドサービスではさらに多く予約されている場合があるため、そのドキュメントを確認してください。

たとえば、オートスケーリングの最大値が 6、ローリングアップデートで起動される追加のレプリカが最大 2、デフォルトのプールが 5 の場合を考えます。必要な接続数は (6 + 2) × 5 = 40 です。`max_connections` が 50 で、他のクライアントが 2 つの接続を保持しているデータベースでは、残りは 50 − 3 − 2 = 45 となるため、合計は収まります。

合計が収まらない場合は、次のいずれかを変更します。

* **データベース**: `max_connections` を引き上げる
* **レプリカ**: 稼働数を減らすか、ローリングアップデートで起動する追加のレプリカを減らすようオーケストレーターを設定する
* **プール**: `store.max_connections` を下げる。ただし、[利用額上限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md)が有効な場合は、各レプリカの負荷に十分な大きさを保ってください。そうしないと、利用額チェックが接続を待つ間に[タイムアウト](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#postgres-availability)する可能性があり、ゲートウェイは `spend check failed: spend precheck timed out` をログに記録します。

### アップグレード

レプリカはステートレスであるため、ローリング再起動でゲートウェイの状態が失われることはありません。ゲートウェイは起動時にスキーママイグレーションを実行するため、新しいバイナリをデプロイするとデータベースが自動的にマイグレーションされます。同時に稼働するレプリカは Postgres のアドバイザリーロックで直列化されるため、各マイグレーションを適用するのは 1 つのレプリカのみです。

ローリング再起動やスケールインのように、オーケストレーターが `SIGTERM` でレプリカを停止すると、ゲートウェイは新しい接続の受け付けを停止し、処理中のリクエストとストリームが完了するのを待ってから終了します。最大 25 秒（ドレインウィンドウと呼びます）待機し、その後もまだ開いているものを閉じます。ターミナルでの Ctrl+C のような `SIGINT` でも同じドレインが開始され、ドレイン中に 2 回目のシグナルを受け取ると、開いているリクエストを閉じて直ちに終了します。ドレインにはゲートウェイ v2.1.274 以降が必要です。

長い生成は数分間ストリーミングされることがあります。Kubernetes と Amazon ECS では、それらのストリームにより多くの時間を与えるために、次の 2 つを一緒に引き上げてください。

* **ドレインウィンドウ**: ゲートウェイコンテナで `CLAUDE_GATEWAY_DRAIN_TIMEOUT_MS` 環境変数を、`120000` のようなミリ秒単位の正の整数に設定します。`120s` のような他の形式の値はゲートウェイに無視され、デフォルトの 25 秒が維持されます
* **オーケストレーターの猶予期間**: Kubernetes では `terminationGracePeriodSeconds`、Amazon ECS では `stopTimeout`

猶予期間はどちらのプラットフォームでもデフォルトで 30 秒です。ドレインウィンドウより少なくとも 5 秒長く保ってください。そうしないと、ドレインが完了する前にオーケストレーターがゲートウェイを強制終了します。Kubernetes では、`preStop` フックの所要時間も加えてください。猶予期間のカウントは、ゲートウェイが `SIGTERM` を受け取った時点ではなく、フックが実行される前から始まるためです。

プラットフォームによっては、ドレインを実行できる時間に上限がある場合もあります。

* **Fargate 上の Amazon ECS**: `stopTimeout` は最大 120 秒までです
* **Cloud Run**: `SIGTERM` の 10 秒後にインスタンスを停止するため、ドレインウィンドウの値にかかわらず、開いているストリームに与えられる時間は最大 10 秒です

リクエストが開いたままドレインウィンドウが終了すると、ゲートウェイは `drain window over after` を含む警告をログに記録し、切断したリクエストの数を数え、引き上げるべき 2 つの設定の名前を示します。

マイグレーションは追記のみであるため、認識しているマイグレーションが少ない以前のバイナリへのロールバックは安全です。以前のバイナリは余分な行を無視します。また、ロールバック時には YAML が古いバイナリのスキーマに対して再検証されるため、新しいリリースで導入されたキーを採用した設定は、古いバイナリでの起動に失敗します。ロールバックする前に新しいキーを削除してください。

> [!WARNING]
>
> アップストリームから `groups` キーだけを削除すると、そのアップストリームはすべての開発者に開放された状態になります。[ロールバックする前に削除するもの](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#roll-back-a-gateway-that-uses-groups)を参照してください。
>
> `admin.billing_group_tag` キーを削除して再デプロイした後、v2.1.327 より前のバージョンにロールバックする前に、[`session.ttl_hours`](https://code.claude.com/docs/ja/claude-apps-gateway-config#session) が経過するまで待ってください。そうしないと、まだグループを送信しているリクエストが、開発者のサインインが更新されるか開発者が `/login` を実行するまで、`400` で失敗する可能性があります。

ゲートウェイのバージョンは自社のイメージで固定するため、新しい Claude Code リリースの修正（セキュリティ修正を含む）がデプロイ環境に反映されるのは、固定バージョンを更新して再デプロイしたときだけです。本番環境の認証情報を保持する他のサービスと同じパッチ適用サイクルにゲートウェイを含めてください。

## セキュリティ

このセクションは、セキュリティレビューが尋ねる質問に答えます：ゲートウェイを通じてどのデータが流れ、どこに行くか、設計が防御する攻撃、コンプライアンスアンケートに属する回答。

### データフロー

次の表は、各種データの送信先を示しています：

| データ | パス | ゲートウェイによって Anthropic に送信 |
| - | - | - |
| 推論（プロンプト、完了） | CLI → ゲートウェイ → 上流 | この表の後で説明するとおり、上流によって異なります |
| テレメトリ（OTLP メトリクス、プラス [オプトイン ログとトレース](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#telemetry)） | CLI → ゲートウェイ → コレクター | なし |
| アイデンティティ（メール、グループ、sub） | IdP → ゲートウェイ → CLI。CLI はそれを OTLP エクスポートにスタンプします。[`forward_user_identity`](https://code.claude.com/docs/ja/claude-apps-gateway-config#per-user-identity-headers-for-a-proxy-you-run) をオンにすると、ゲートウェイは開発者のメールと IdP サブジェクトをヘッダーとしてプロキシに送信します | なし |
| 管理設定 | ゲートウェイ YAML → CLI | なし |
| 監査ログ | ゲートウェイ stderr → アグリゲーター | なし |

プロンプトを含むモデルリクエストが Anthropic に届くかどうかを確認するには、設定した[上流](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#upstreams)を確認してください。

* Claude API、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed）、Microsoft Foundry に送信されたリクエストは Anthropic が処理します。
* Google Cloud の Agent Platform では、[一部の Claude モデル](https://support.claude.com/en/articles/18466110-compare-cloud-providers)で、Anthropic とのプロンプトと応答の共有をオンにすることも必要です。
* Agent Platform と Amazon Bedrock のどちらでも、Claude Fable や Mythos モデルなどの Covered Models では、デフォルトで[少なくとも 30 日間のデータ保持](https://support.claude.com/en/articles/15425695-covered-models)が必要です。

### 脅威モデルの概要

ゲートウェイはネットワーク境界内に位置しますが、個々の開発者ラップトップは信頼されていないと見なされます。設計ではこれに 3 つの方法で対処しています：

* 開発者は生の上流キーの代わりに短命の JWT を保持します。CLI からゲートウェイへのレッグは RFC 8628 デバイスグラントを使用し、ゲートウェイの IdP との認可コード交換はデフォルト設定で PKCE を実行するため、インターセプトされた IdP 認可コードは無用です。
* デバイス検証ページは同一オリジン POST と RFC 8628 §5.1 ごとの IP ごとのレート制限を実装します。[ユーザーコードブルートフォース耐性](#user-code-brute-force-resistance) を参照してください。
* ゲートウェイの IdP、OTLP コレクター、および `provider: anthropic` 上流へのリクエストは、[サーバー側リクエストフォージェリ（SSRF）ガード](#ssrf-guard) を通じて行われます。

2 つの脅威は、あなたが保護すべきインフラストラクチャに関するものであるため、スコープ外です：

* **侵害されたゲートウェイホスト**：ホストはアップストリームの認証情報を保持し、接続しているすべての開発者に[管理設定](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#managed)を配布するため、ゲートウェイの設定を制御できることは MDM を制御できることに匹敵します。シェルを実行できる設定に対する CLI の[承認ダイアログ](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)は、気付かれないまま変更が行われることを抑制しますが、ホストのセキュリティの代わりにはなりません。
* **悪意のある OIDC プロバイダー**：プロバイダーはゲートウェイが信頼する id\_token に署名するため、任意のアイデンティティを主張できます。

#### SSRF ガード

SSRF ガードは、ゲートウェイの IdP、OTLP コレクター、および `provider: anthropic` 上流へのリクエストを対象とします。DNS を解決し、リンクローカルとクラウドメタデータアドレスに加えて、デフォルトではループバックと `0.0.0.0` もブロックし、接続を解決された IP にピン留めします。これにより、これらのリクエストはクラウドメタデータエンドポイントにリダイレクトされなくなります。

IdP と OTLP コレクターは一般的にプライベート IP 上に存在するため、ガードは RFC 1918 プライベート範囲を許可します。

次の構成では、チェックの動作が異なります：

* **`provider: anthropic` 以外の上流**：設定をロードするとき、ゲートウェイはブロック対象のアドレスまたはメタデータホスト名を指定する `base_url` を拒否します。その後、プロバイダーの SDK は DNS チェックなしで接続します。
* **[プロキシのみのエグレス](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#proxy-only-egress)**：アドレスチェックはフォワードプロキシに移動します。ゲートウェイはホスト名をプロキシに送信し、プロキシの許可リストはブロック対象の宛先を拒否する必要があります。
* **[ホスト名で IdP に接続する](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#connect-to-the-idp-by-hostname)**：フォワードプロキシが中継する IdP リクエストについて、アドレスチェックはフォワードプロキシに移動します。それらのリクエストについても、プロキシはブロック対象の宛先を拒否する必要があります。
* **ゲートウェイの環境での `CLAUDE_GATEWAY_ALLOW_LOOPBACK=1`**：ゲートウェイはすべてのオペレーター設定 URL でループバックのブロックを緩和します。また、ポッドがクラウドメタデータエンドポイントに到達できるかどうかをチェックするブート時の警告もスキップします。

ループバックは、ローカル開発用 IdP や `localhost` 上のサイドカー OTLP コレクターなど、ゲートウェイがそこにあるものに到達する必要がある場合にのみ許可してください。コレクターには独自の内部アドレスを与えることをお勧めします。

独自のエグレス制御を追加する場合は、ゲートウェイがワークロードアイデンティティなどのインスタンスメタデータ認証情報を使用するときは常に、メタデータサーバーに到達できるようにしてください。

### ユーザーコードブルートフォース耐性

開発者が `/device` 検証ページに入力する `user_code` は、20 文字のアルファベットから引き出された 8 文字です。これは 20⁸ または約 2.56×10¹⁰ の組み合わせを生成し、10 分後に期限切れになります。

ゲートウェイは [`rate_limits`](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning) を通じて設定可能なデバイスグラントエンドポイントに IP ごとのレート制限を適用します。[大規模ロールアウト](#large-rollouts) は、それらのサイズを決定する方法を示しています。制限はサインインフローにのみ適用され、推論には適用されません。

### コンプライアンス体制

* **データレジデンシー**：[データフロー](#data-flow)に、各種データの送信先を示しています。Anthropic API が設定された上流の場合、既存のデータ処理契約が推論パスに適用されます。
* **ホストプロセストラフィック**：ホストプロセスは Claude Code CLI です。`claude gateway` は Amazon Bedrock および Google Cloud の Agent Platform のデプロイと同じサードパーティルールの下で実行され、Anthropic にテレメトリを送信しません。v2.1.227 より前では、ホストプロセスは次のものを送信していました：
  * **スタートアップテレメトリ**（製品バージョンやプラットフォームなど）。コンテナ環境で `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` を設定するとオフになりました。
  * **ブート時の 1 回の `HEAD` リクエスト**。本文や認証情報を含まず、`https://api.anthropic.com` の `/api/hello`、または環境で `ANTHROPIC_BASE_URL` が設定されている場合はその `/api/hello` に送信されていました。環境で `HTTPS_PROXY` などのプロキシ変数または mTLS クライアント証明書が設定されている場合、ホストプロセスはこのリクエストをスキップしていました。レスポンスは無視されていたため、エグレスファイアウォールでこのリクエストをブロックしてもゲートウェイには影響しませんでした。
* **クライアント分析**：CLI はゲートウェイにサインインしている間、独自の使用分析とエラー報告を無効にします。最初のサインイン前に、CLI はまだ Anthropic にスタートアップイベントを送信します。これには、管理設定がゲートウェイサインインを強制するマシンも含まれます。これらもオフにするには、ゲートウェイサインインを強制する同じ [クライアント側管理設定](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#client-side-managed-settings) で [`DISABLE_TELEMETRY`](https://code.claude.com/docs/ja/managed-settings#turn-telemetry-off-for-your-organization) を配信します。
* **エラー報告**：CLI はモデルリクエストが Anthropic のファーストパーティ API 以外のエンドポイント（Amazon Bedrock やカスタム `ANTHROPIC_BASE_URL` など）に行くときはいつでもエラー報告をオフにします。
* **クライアントマシン**：開発者の CLI は、`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` と `skipWebFetchPreflight: true` が設定されていない限り、WebFetch ホスト名チェックとバージョンチェックを Anthropic に送信し続けます。[プラグインマーケットプレイスのリクエスト](#plugin-marketplace-requests) には独自のオフスイッチがあります。[データ使用](https://code.claude.com/docs/ja/data-usage.md) を参照してください。
* **サーベイ評価**：ゲートウェイにサインインしている間、CLI は Anthropic 宛ての評価アップロードを分析ストリームと一緒に無効にするため、評価を Anthropic に送信しません。
* **トランスクリプト共有**：サーベイのトランスクリプト共有プロンプトで「Yes」を選択すると、Anthropic にアップロードする代わりに `~/.claude/feedback-bundles/` の下にローカルファイルを書き込みます。
* **クライアント更新**：更新チェックはゲートウェイトラフィックとは別です。独自の配布を通じてバージョンをピン留めし、ラップトップがリリースをフェッチしてはいけない場合は `DISABLE_UPDATES` を設定します。`DISABLE_AUTOUPDATER` はバックグラウンド更新のみを停止し、`claude update` は引き続き機能します。
* **TLS**：本番環境で `public_url` を HTTPS 経由で提供します。ゲートウェイ自体のリスナー経由で `listen.tls` を使用して提供するか、プレーン HTTP レプリカの前の TLS 終了 ingress から提供し、どちらの場合でも `listen.public_url` を設定します。ゲートウェイはプレーン HTTP を拒否しません。IdP は本番環境で HTTPS を提供する必要があります。データベース接続については、[Postgres](#postgres) を参照してください。ingress で `Strict-Transport-Security` を設定します。
* **脆弱性開示**：[セキュリティ問題の報告](https://code.claude.com/docs/ja/security.md#reporting-security-issues) に従います

### プラグインマーケットプレイスのリクエスト

Claude Code は、プラグインマーケットプレイスをゲートウェイ経由ではなく、各開発者のマシンから直接取得します。ホストの一覧は [ネットワークアクセス要件](https://code.claude.com/docs/ja/network-config.md#network-access-requirements) に記載されています。

開発者が初めてインタラクティブなターミナルセッションを開始すると、Claude Code は公式マーケットプレイス `claude-plugins-official` を登録します。カタログは `downloads.claude.ai` からダウンロードされ、それが失敗した場合は `github.com` からクローンされます。その後の更新については [自動更新されるマーケットプレイスとプラグイン](https://code.claude.com/docs/ja/plugins/loading.md#which-marketplaces-and-plugins-auto-update) で説明しています。

`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` では最初の登録は止まりません。次のいずれかの管理設定で止めることができます：

* **マーケットプレイスリスト**：そのマーケットプレイスを含まない [`strictKnownMarketplaces`](https://code.claude.com/docs/ja/plugins/org#allowlist-with-strictknownmarketplaces) 許可リスト、またはそのマーケットプレイスを指定する [`blockedMarketplaces`](https://code.claude.com/docs/ja/plugins/org#blocklist-with-blockedmarketplaces) エントリ
* **環境変数**：管理設定の [`env` ブロック](https://code.claude.com/docs/ja/plugins/org#turn-updates-off-for-the-whole-fleet) で `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` を `"1"` に設定

最初の登録は、開発者がゲートウェイにサインインする前、つまりゲートウェイポリシーがまだ届いていない時点で実行される場合があります。この最初の起動にも対応するには、ゲートウェイポリシーの [`cli` または `code` ブロック](https://code.claude.com/docs/ja/claude-apps-gateway-config#what-goes-in-cli) に加えて、[クライアント側管理設定](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#client-side-managed-settings) でも選択した設定を配信してください。

## トラブルシューティング

ご質問やフィードバックについては、[Claude Code サポート](https://support.claude.com/en/collections/14445694-claude-code)をご利用いただくか、[Claude Code GitHub リポジトリ](https://github.com/anthropics/claude-code/issues)で issue を開いてください。Anthropic のアカウントチームに問い合わせることもできます。問題を報告する際は、以下の情報を含めてください。

* **Gateway の問題**: gateway の stderr（該当する時間帯の）、`gateway.yaml`（シークレットは削除）、gateway のバージョン（ランディングページの `/` と `/managed/settings` の `x-cc-gateway-version` レスポンスヘッダーに表示）、および最近の変更内容
* **ログイン問題**: 開発者が `claude --debug-file ./claude-debug.txt` を実行して再現し、そのファイルと同じ時間帯の gateway の監査ログを送信
* **推論の問題**: リクエストされたモデル、設定されたアップストリーム、およびリクエストの gateway 監査ログ

gateway の stderr には監査イベントストリームが含まれ、監査ログには開発者の ID が記録され、デバッグファイルには開発者のマシンからのフックと MCP サーバーの出力が記録されます。公開 issue に投稿する前に、これらを確認して秘匿化してください。

### ログインと起動時のエラー

開発者が Claude Code または Claude Desktop を起動・使用するとき、または `/login` を実行するときに、以下のエラーが表示されます。

| 症状 | 原因 | 修正方法 |
| - | - | - |
| 開発者の `/login` が **Cloud gateway** 画面ではなく標準のアカウントピッカーを表示する | そのマシンの管理設定で `forceLoginMethod` または `forceLoginGatewayUrl` が設定されていない | [管理設定ファイル](https://code.claude.com/docs/ja/claude-apps-gateway#set-the-gateway-url)をデバイスにデプロイしてください |
| 開発者のリクエストが `Not signed in to the Cloud gateway — run /login.` で失敗する | マシンの管理設定で `forceLoginMethod: "gateway"` または `forceLoginGatewayUrl` が設定されており、セッションに gateway サインインがない。残っている claude.ai ログインは要件を満たしていません。 | 開発者に `/login` を実行して gateway サインインを完了させてください。[Administrator policy requires a Cloud gateway sign-in](https://code.claude.com/docs/ja/errors.md#administrator-policy-requires-a-cloud-gateway-sign-in) も参照してください。 |
| Claude Desktop がブートストラップ設定を取得できないと報告する | `/user/bootstrap` が 404 を返した。ユーザーに一致するポリシーが `desktop` キーを持たないか、ポリシーが一致しなかった。 | ユーザーに一致するポリシー、または `match: {}` ベースレイヤーに `desktop` ブロックを追加してください。空の `desktop: {}` で十分です。[Claude Desktop オーバーレイ](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#claude-desktop-overlay) を参照してください。 |
| スタートアップが `Gateway login is configured in managed settings, but this Claude Code build does not include Cloud gateway support.` を表示する | インストールされている Claude Code ビルドが gateway サポート前のバージョン | 開発者に Claude Code を Cloud gateway サポートを含むリリースに更新させてください |
| スタートアップが `Administrator policy requires a Cloud gateway sign-in on this machine` で終了する | 開発者の環境が `ANTHROPIC_API_KEY` または `ANTHROPIC_AUTH_TOKEN` を設定しているか、設定が [`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) を設定しているか、または以前の Claude Console ログインからの API キーがまだ保存されている | 適用される各項目をクリアするよう開発者に指示してください: 変数を設定解除するか、`apiKeyHelper` エントリを削除するか、`claude auth logout` を実行して保存されたキーを削除してください。`CLAUDE_CODE_USE_*` でクラウドプロバイダーを選択するセッションはサインインなしで開始されます。その他のすべてのセッションについては、開発者に `claude` を起動して `/login` でサインインさせてください。[Administrator policy requires a Cloud gateway sign-in](https://code.claude.com/docs/ja/errors.md#administrator-policy-requires-a-cloud-gateway-sign-in) も参照してください。 |
| スタートアップまたは `/login` が管理設定ロード時の 403 の後に `Claude Code may not be enabled for your organization` を報告する | gateway、またはその前にあるもの、が `/managed/settings` リクエストに 403 で応答した。gateway 自体の設定ルートは 403 で応答することはありません。ステータスは [`access_control`](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning) IP チェック、または gateway の前にあるプロキシまたは WAF から来ています。監査ログは IP チェック拒否を `access.denied` として理由とともに記録します。開発者はサインイン状態を保ちます。 | 失敗時の監査ログで `access.denied` を確認し、`access_control` リストまたはフロントエンドを修正してから、開発者に `claude` を再度起動させてください |
| CLI `/login`: `The gateway is limiting sign-in attempts right now`、または古いバージョンで `Request failed with status code 429`。`/device` ページは以前に試したことのない開発者に `Too many attempts` を表示する場合があります | IP ごとのサインインレート制限に達した。`listen.trusted_proxies` がロードバランサーをカバーしていないため、すべての開発者がそのアドレスを共有するか、多くの開発者が NAT または VPN 出口アドレスを共有しています。`result: rate_limited` の監査イベントは同じ 1 つまたは少数の `client_ip` 値を表示します。 | ロードバランサーが [`listen.trusted_proxies` に含めるべきもの](https://code.claude.com/docs/ja/claude-apps-gateway-config#listen)である場合は、まずそれを記載してください。その後も開発者がアドレスを共有している場合は、`rate_limits` を上げてください。[大規模なロールアウト](#large-rollouts)を参照してください。 |
| CLI `/login`: `Gateway hosts must be on your organization's private network; <host> resolves to the public (or unrecognized) address <ip>` | gateway ホスト名が少なくとも 1 つのパブリック IP アドレスに解決される。Claude Code は各解決されたアドレスをチェックし、すべてがプライベートであることを要求します。一般的な原因は、1 つのファミリーがパブリックアドレスに解決されるデュアルスタック名です。AWS 内部デュアルスタックロードバランサーを含み、パブリック範囲の AAAA アドレスを返します。 | gateway 名が開発者マシン上でプライベートアドレスのみに解決されるようにしてください。デュアルスタック名の場合、パブリック範囲のレコードを削除するか、別の内部専用 DNS 名を提供してください。[プライベートネットワークの前提条件](https://code.claude.com/docs/ja/claude-apps-gateway#prerequisites)を参照してください。アドレスが組織で所有して内部的に使用するパブリックスペースである場合、代わりに[そのブロックを宣言](https://code.claude.com/docs/ja/claude-apps-gateway#allow-a-gateway-on-public-address-space-you-own)してください。 |
| CLI `/login`: `Gateway login would go through proxy <proxy>, which is not on a private network` | `HTTPS_PROXY` または `HTTP_PROXY` が gateway ホストに適用され、プロキシのホスト名がパブリックアドレスに解決される。ホストがプライベートアドレスのみに解決されるプロキシは許可され、このエラーをトリガーしません | 開発者のマシンの `NO_PROXY` に gateway ホストを追加して接続を直接にするか、ホスト名がプライベートアドレスに解決されるプロキシを使用してください。メッセージには追加すべき正確な `NO_PROXY` エントリが示されます |
| CLI `/login`: `Claude Code only signs in to <host> from inside its declared network <block> (managed settings), and this machine is connecting from <ip>, outside it` | 開発者のマシンが、[`gatewayInternalNetworks`](https://code.claude.com/docs/ja/claude-apps-gateway#allow-a-gateway-on-public-address-space-you-own) で宣言されたブロックの外から gateway に到達した: VPN アドレスプール、コンテナまたは WSL2 NAT セグメント、または自組織のものではないネットワーク | 開発者に自組織のネットワーク上のホスト OS から `/login` を実行させてください。表示されたアドレスも自組織のパブリックスペースである場合、gateway のエントリを両方をカバーするブロック（最大 `/8`）に置き換えてください。両方をカバーするブロックがない場合は、[gateway のアドレスを選択する](#choose-an-address-for-the-gateway)を参照してください |
| CLI `/login`: `Every address for gateway host <host> must be inside its declared network <block>, and it also resolves to <ip>` | gateway の名前が [`gatewayInternalNetworks`](https://code.claude.com/docs/ja/claude-apps-gateway#allow-a-gateway-on-public-address-space-you-own) で宣言されたブロック外のアドレスに解決される: 2 番目のサイト、またはデュアルスタック名上の IPv6 レコード。宣言されたブロックの下では、プライベートおよび IPv6 アドレスを含め、すべてのレコードがその 1 つの IPv4 ブロック内にある必要があります | 開発者マシン上の gateway 名に対してブロック内のレコードのみを公開するか、別の内部専用名を提供してください |
| CLI `/login`: `<host> is on the declared network <block>, which Claude Code checks over a direct connection, not through an HTTP proxy` | `HTTPS_PROXY` または `HTTP_PROXY` が宣言されたブロック上の gateway に適用される | 開発者のマシンで、メッセージに示された `NO_PROXY` エントリを追加してください |
| CLI `/login`: `gatewayInternalNetworks in managed settings` で始まるメッセージ | 値が[検証ルール](https://code.claude.com/docs/ja/claude-apps-gateway#allow-a-gateway-on-public-address-space-you-own)の 1 つに違反しており、メッセージにどのルールかが示されます。修正するまで、Claude Code はそのマシンで新しい gateway サインインを拒否します | デプロイする管理設定ソースで、メッセージに示されたエントリを修正してから、`/login` を再実行してください |
| CLI `/login`: `Could not resolve the configured HTTP proxy` | `HTTPS_PROXY` または `HTTP_PROXY` のホスト名が開発者のマシンから解決されない。通常、企業ネットワークに接続されていないため | 開発者にネットワークまたは VPN に接続させて再試行するか、プロキシ URL を修正してください |
| CLI `/login`: `Could not resolve gateway host <host>` | マシンが gateway の内部 DNS 名を解決できない。通常、企業ネットワーク上にないため | 開発者にネットワークまたは VPN に接続させてから、`/login` を再試行してください |

開発者がゲートウェイサインイン後に `couldn't load your organization's managed settings` を目にした場合、Claude Code は理由を示し、その場で再起動して、会話を再開します。再起動できない場合（例えば、バックグラウンドセッション）、Claude Code はセッションを終了し、サインインを保持します。

### ブートとデータベースのエラー

以下のエラーは、gateway の起動時または Postgres への接続時に表示されます。

| 症状 | 原因 | 修正方法 |
| - | - | - |
| ブート時に `store.postgres_url` を示す設定検証エラーで終了する | Postgres が設定されていない | `store.postgres_url` を設定してください。ローカル開発の場合、使い捨てコンテナを使用してください: `docker run --rm -p 127.0.0.1:5432:5432 -e POSTGRES_HOST_AUTH_METHOD=trust postgres`。 |
| ブート時に終了: `store.postgres_url in <path> is not a URL the gateway can read`、または v2.1.290 より前では単に `Invalid URL` または `URI error` | URL を解析できない。例えば、複数のホストが列挙されている、またはパスワードにエンコードされていない `/`、`?`、`#`、`%` が含まれている | [ホストを 1 つ](#postgres)指定し、パスワードを [`store.password`](https://code.claude.com/docs/ja/claude-apps-gateway-config#store) に移動してください |
| ブート時に終了: `requires the native binary` | ネイティブバイナリではなく Node で実行されている | Claude Code を[スタンドアロンインストール方法](https://code.claude.com/docs/ja/setup.md)のいずれかでインストールしてください |
| ブート時に `config.load` の後に OIDC ディスカバリーエラーで終了する | `oidc.issuer` に到達できない、または TLS チェーンが信頼されていない | 発行者がポッドから到達可能で、`/.well-known/openid-configuration` を提供していることを確認してください。プライベート PKI の場合は `ca_cert_pem` を設定してください。ポッドが IdP にフォワードプロキシ経由でのみ到達する場合、[`oidc.use_proxy: true`](https://code.claude.com/docs/ja/claude-apps-gateway-config#idp-requests-through-a-forward-proxy)を設定してください。v2.1.227 より前のバージョンでは、代わりに IdP の各エンドポイントへの直接ルートをポッドに提供してください。ポッドが IdP のホスト名を解決できない場合、またはプロキシが IP アドレスへの `CONNECT` を拒否する場合、[プロキシのみの出口](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#proxy-only-egress)を参照してください。これには v2.1.277 以降が必要です。 |
| gateway を v2.1.354 以降にアップグレードした後、起動時に次のいずれかのエラーで終了する: `Client network socket disconnected before secure TLS connection was established` `outgoing request timed out after 3500ms` `SSLV3_ALERT_ILLEGAL_PARAMETER` | gateway は X25519 の代わりに P-384 鍵交換で TLS 接続を開き、サーバーまたはプロキシがその接続を閉じるか無視している | X25519 に戻すには、gateway の[環境変数](https://code.claude.com/docs/ja/env-vars.md)に `CLAUDE_GATEWAY_KEY_EXCHANGES=X25519MLKEM768:X25519:P-256:P-384:MLKEM1024` を追加してください |
| ブート時に Postgres 権限エラーで終了する | データベースロールがそのスキーマに対する DDL 権限を持たない | ロールに gateway のスキーマに対する `CREATE` を付与してください。エラーが `must be owner of table` の場合は、ロールを [gateway のテーブル](#postgres)の所有者にもしてください。 |
| ログ: PostgreSQL からの `remaining connection slots are reserved` または `sorry, too many clients already`。実行中のレプリカの `postgres connection closed` 警告、または新しいレプリカのブートログに表示されます。 | レプリカが、データベースがゲートウェイ用に残している接続数よりも多くの接続を要求しており、PostgreSQL が余分な接続を拒否している | [接続プールのサイズを決める](#size-the-connection-pool)で説明しているように、合計が収まるようにしてください |
| ログ: `could not connect to Postgres at boot, attempt 1 of 3`（理由が `remaining connection slots are reserved` 以外のもの） | gateway が起動したときにデータベースがまだ到達可能ではなかった。例えば、ネットワークがまだ起動中のコールドインスタンス | その後 gateway がブートを完了する場合、アクションは不要です。`could not connect to Postgres` で終了する場合、`store.postgres_url`（ホストを 1 つだけ指定していることを含む）とデータベースへのネットワークパスを確認してください。試行が拒否されるのではなくタイムアウトする場合、[`store.connect_timeout_seconds`](https://code.claude.com/docs/ja/claude-apps-gateway-config#store)を上げて各試行に長い時間を与えてください。 |
| ログ: `Postgres <version> is below the supported floor` | データベースが、使用しているゲートウェイのバージョンがサポートするよりも古い PostgreSQL バージョンで動作している。ゲートウェイは動作を続けます。 | データベースをアップグレードしてください。PostgreSQL 11、12、13 の場合は、代わりにゲートウェイをアップグレードして [PostgreSQL の要件](https://code.claude.com/docs/ja/claude-apps-gateway#prerequisites)を満たすこともできます。 |

### サインインコールバックとセッションのエラー

以下のエラーは、開発者が IdP でサインインした後に表示されます。

| 症状 | 原因 | 修正方法 |
| - | - | - |
| `/oauth/callback` が「Sign-in could not be completed」を表示し、ターミナルに `Sign-in was denied in the browser.` が表示される | gateway がコールバック中にサインインを拒否した | gateway ログまたは `session.mint` 監査イベントで、`token exchange failed` の後に続く理由を確認してください。`user is not a member of an allowed group` の場合は、開発者を [`oidc.allowed_groups`](https://code.claude.com/docs/ja/claude-apps-gateway-config#oidc) のグループに追加してください。その他の理由については、以下の行を参照してください。 |
| `/oauth/callback` が「Sign-in could not be completed」を表示する | メールドメインが拒否された、id\_token 検証が失敗した、または `email_verified` が明示的に `false` である。gateway は上書きの手段なしで常にこれを拒否します | `allowed_email_domains` を確認し、IdP が検証済みの `email` クレームを返していることを確認してください。`email_verified: false` の場合、IdP 側の検証を修正してください。IdP がメールを別のクレーム名で発行する場合、`oidc.email_claim` を設定してください。 |
| ログ: `token exchange failed request_id=<id>: id_token missing email claim` | IdP がデフォルトで id\_token に `email` を含めていない。この拒否は `allowed_email_domains` が設定されている場合にのみ発火します。設定されていない場合、メールがないとメールなしのセッションが作成されます | IdP を設定して id\_token に `email` を発行させてください。Okta: カスタム認可サーバーの ID トークンクレームに `email` を追加してください。Entra: アプリ登録でオプションクレームとして `email` を追加してください。PingFederate: `email` を発行する OpenID Connect ポリシーを有効にしてください。IdP が userinfo エンドポイントから `email` を提供するが id\_token に含めない場合（Okta org 認可サーバーなど）、`oidc.userinfo_fallback: true` を設定してください。 |
| ログ: `refresh failed request_id=<id>: invalid_token (…) (at userinfo_no_id_token, …)`、および開発者が `Cloud gateway session expired` を `session.ttl_hours` ごとに見る | IdP がリフレッシュトークンを受け入れたが、それで id\_token を返さなかったため、gateway は IdP の userinfo エンドポイントにユーザーのクレームを求めました。IdP はそこでリフレッシュされたアクセストークンを拒否しました。gateway は `temporarily_unavailable` で応答するため、Claude Code はリフレッシュトークンを保持しますがセッションを更新できません。v2.1.260 より前の gateway バージョンは `(at …)` の詳細なしで同じ行をログに記録します。 | [`oidc.scope_on_refresh: true`](https://code.claude.com/docs/ja/claude-apps-gateway-config#oidc)を設定してください。gateway v2.1.260 以降で利用可能です。リフレッシュリクエストが再び `openid` を要求するようにします。Okta などの一部の IdP は、要求された場合にのみリフレッシュ時に id\_token を返します。PingFederate では、代わりに **Applications > OAuth > OpenID Connect Policy Management** の下で **Return ID Token On Refresh Grant** を有効にしてください。キーは PingFederate の動作を変更しません。それでも省略する他の IdP の場合、userinfo エンドポイントがリフレッシュによって発行されたアクセストークンを受け入れるかどうかを確認してください。一時的な対応として、[`session.ttl_hours`](https://code.claude.com/docs/ja/claude-apps-gateway-config#session)を上げてください。[ID プロバイダーのセットアップ](#identity-provider-setup) でプロビジョニング解除のトレードオフを参照してください。 |
| 開発者がサインインした後、そのセッションからのすべてのリクエストが `431` エラーで失敗する | すべてのリクエストの `Authorization` ヘッダーにあるセッショントークンには開発者の IdP グループが列挙されるため、多数のグループに所属する開発者では、ヘッダーの合計が gateway の受け入れ上限を超えることがある | どの制限が適用されるか、および何を変更すべきかについては、[サインイン後にリクエストヘッダーが大きすぎる](#request-headers-too-large-after-sign-in)を参照してください |

### スコープ、ブラウザ、リダイレクトのエラー

以下のエラーは、OIDC スコープ、ブラウザ、または gateway へのリダイレクトに起因します。

| 症状 | 原因 | 修正方法 |
| - | - | - |
| IdP エラー: unknown or unsupported scope | IdP が認識しないスコープを拒否する | `oidc.scopes` を IdP が受け入れるリストに正確に設定してください。`openid` を含める必要があります。デフォルトは `openid profile email offline_access` です。 |
| `oidc.scopes` を設定した後、セッションが自動的に更新されない | `offline_access` が上書き設定から削除された | IdP がサポートしている場合は `offline_access` を戻してください |
| ブラウザが「This request came from another site and was blocked」を表示する | クロスサイトフォーム POST。CSRF 保護としてブロックされました。埋め込みまたはプロキシされたページでは予想されます | 検証リンクを直接開いてください |
| Chrome が「Refused to send form data … violates … Content Security Policy directive: form-action」で Approve ボタンをブロックするが、同じページが Safari または Firefox で機能する | Chrome はリダイレクトチェーン全体に対して `form-action` を適用します。IdP が許可リストに登録されていない 2 番目のホストにさらにリダイレクトします。 | リダイレクトチェーン内の各追加オリジンを `oidc.form_action_origins` に追加してください。Approve ページで Chrome DevTools → Console を開いて、どのオリジンがブロックされたかを確認してください。 |
| サインインが IdP で完了するがコールバックが失敗する。Chrome で CSP エラーまたは Safari で「this sign-in link has expired」が表示される | IdP が `response_mode=form_post` 経由でコードを返しました。これは POST 経由で `/oauth/callback` にクロスオリジンで自動送信します | IdP が、gateway がリクエストする `response_mode=query` を尊重していることを確認してください |
| ログインはローカルで機能するが ALB の背後では失敗する | `public_url` がまだローカルまたは内部の `http://` オリジンを指しているため、IdP は間違った `redirect_uri` を取得します | `listen.public_url` を外部の `https://` オリジンに設定し、`<public_url>/oauth/callback` を IdP に登録してください |

### 推論とテレメトリのエラー

以下のエラーは、サインイン済みの開発者からのリクエストに影響します。

| 症状 | 原因 | 修正方法 |
| - | - | - |
| すべての Amazon Bedrock リクエストが 502 を返す。ログに `Could not load credentials from any providers` が表示される | EC2 では、IMDSv2 のデフォルトホップリミット 1 がコンテナ内からのインスタンスメタデータリクエストをブロックする | `aws ec2 modify-instance-metadata-options --instance-id <id> --http-put-response-hop-limit 2` でホップリミットを上げるか、起動テンプレートで設定してください。変更はインスタンス上のすべてのコンテナに適用されるため、利用可能な場合は ECS タスクロールを優先するか、変更を専用 gateway インスタンスに適用してください。 |
| ログ: Google 認証情報ファイルのタイプが `external_account` であるアップストリームで、`upstream <name>: Google issued an access token that expires in <N>s` を含む警告が表示される | リクエストはそのアクセストークンの有効期限が切れるまで成功し、その後は、`credential_source` が指すトークンが先に更新されていない限り失敗する。 | プロセスがそのトークンをファイルに書き込んでいる場合は、古いトークンの有効期限が切れる 5 分以上前に新しいトークンを書き込むようにしてください |
| gateway を v2.1.354 以降にアップグレードした後、リクエストが失敗またはハングする。ログには、例えば次のいずれかのエラーの後に `all upstreams failed` が表示される: `ECONNRESET: The socket connection was closed unexpectedly` `EPROTO: The TLS handshake failed` | gateway は X25519 の代わりに P-384 鍵交換で TLS 接続を開き、アップストリームまたはプロキシがその接続を閉じるか無視している | X25519 に戻すには、gateway の[環境変数](https://code.claude.com/docs/ja/env-vars.md)に `CLAUDE_GATEWAY_KEY_EXCHANGES=X25519MLKEM768:X25519:P-256:P-384:MLKEM1024` を追加してください |
| ピークロード時に、レスポンスの開始が遅い、またはハングしているように見える、または upstream が健全な場合に 502 `all upstreams failed` で失敗する | レプリカは upstream に一度に送信するよりも多くのリクエストを開いているため、余分なリクエストは gateway 内で待機します。ログは `client requests are open` を含む警告を表示します。 | レプリカを追加するか、各レプリカの制限を上げてください。[同時 upstream リクエスト](#concurrent-upstream-requests)を参照してください。 |
| `provider: anthropic` 以外のアップストリームで、長い思考の間を含むターンが失敗する。ゲートウェイの前にあるプロキシが、それぞれ約 12.5 分間開いたままのリクエストを 1 件または 2 件記録し、その後 `504` エラーを連続して記録する | Claude Code は、最初のレスポンスイベントを配信した後はキープアライブの ping のみを運んでいたストリームを終了した | 開発者向けに `CLAUDE_STREAM_IDLE_TIMEOUT_MS` を上げてください。[長い思考がプロキシのタイムアウトで終わる](#long-thinking-ends-in-proxy-timeouts)を参照してください。 |
| `provider: anthropic` で、長い思考の間を含むターンが失敗する。プロキシが、それぞれ約 20 分間開いたままのリクエストを 1 件または 2 件記録し、その後 `502` または `504` エラーを記録する | Claude Code は、最初のレスポンスイベントを配信した後はキープアライブの ping のみを運んでいたストリームを終了しました。リクエストをストリーミングなしで再送信しました。各応答には、ゲートウェイの `timeouts.upstream_ttfb_ms` の待機時間、またはプロキシのタイムアウトより長い時間がかかります。 | 開発者向けに `CLAUDE_STREAM_IDLE_TIMEOUT_MS` を上げてください。[Anthropic API アップストリームでの長い思考](#long-thinking-on-an-anthropic-api-upstream)を参照してください。 |
| 開発者のリクエストが `API Error: 400 you aren't in a group that can use this gateway. Ask your administrator to add you to one` で失敗する | すべてのアップストリームに [`groups` リスト](https://code.claude.com/docs/ja/claude-apps-gateway-config#what-happens-when-a-developer-is-in-no-listed-group)があり、開発者のセッションにはリストされたグループのいずれも含まれていない。 | IdP で開発者をリストされたグループに追加するか、`groups` のないアップストリームを最後に記載して、それ以外の全員に対応させてください。gateway は開発者の次回のトークンリフレッシュ時にグループを再度読み取ります。IdP がグループを省略しており、その userinfo エンドポイントがグループを返す場合は、[`oidc.userinfo_fallback: true`](https://code.claude.com/docs/ja/claude-apps-gateway-config#oidc) を設定してください。 |
| `tools.0.model:` などのフィールドパスで始まり、`is not in your role's availableModels allowlist`、`is blocked by your role's deniedModels denylist`、`is not in the operator's model allowlist`、または `refused by this gateway:` を含む `400` | gateway がそのフィールドのモデルまたは値を拒否した | モデルを許可するには、開発者のリストを設定している [`managed`](https://code.claude.com/docs/ja/claude-apps-gateway-config#managed) ポリシー内で、メッセージに示されたリストを編集してください。`deniedModels` の場合は、適用されるすべてのポリシーを編集してください。オペレーターの許可リストの場合は、[`models`](https://code.claude.com/docs/ja/claude-apps-gateway-config#models) を編集してください。`refused by this gateway:` の場合は、開発者にそのパスのリクエストフィールドを修正させてください。 |
| 監査ログに、`/v1/logs` または `/v1/metrics` で `reason: invalid_token` を伴う `auth.denied` が記録される | マシンの管理設定で [`otelHeadersHelper`](https://code.claude.com/docs/ja/settings-reference#otelheadershelper) を設定している。そのマシン上の Claude Desktop セッションでは、Claude Code はセッショントークンの代わりにヘルパーからの `Authorization` ヘッダーを gateway のテレメトリリレーに送信します。Claude Desktop が v2.1.307 より前の Claude Code をバンドルしている場合、それらの設定で `OTEL_EXPORTER_OTLP_HEADERS` またはシグナルごとの形式に `Authorization` ヘッダーを設定すると、同じ拒否が発生します。 | それらの設定からヘルパーを削除してください。Claude Desktop が v2.1.307 より前の Claude Code をバンドルしている場合は、変数を削除してください。 |

### 証明書のエラー

以下のエラーは、Claude Code が gateway に接続するときに受け取る TLS 証明書に関するものです。

| 症状 | 原因 | 修正方法 |
| - | - | - |
| 開発者が信頼プロンプトを繰り返し見る | TLS 証明書がレプリカごと、またはリクエストごとにローテーションしている | イングレスで安定した証明書を使用するか、TLS を 1 回終了して、レプリカをプレーン HTTP で内部的に実行してください |
| CLI `/login`: 「Could not verify the gateway's TLS certificate」または `SELF_SIGNED_CERT_IN_CHAIN` | Gateway の TLS チェーンが CLI ホストの信頼ストアにないプライベート CA によって署名されている | Claude Code はネイティブバイナリ上および Node 22.15 以降でデフォルトで OS 信頼ストアを読み込みます。[`CLAUDE_CODE_CERT_STORE`](https://code.claude.com/docs/ja/network-config#ca-certificate-store) がこの動作を制御します。CA が OS 信頼ストアにインストールされている場合、開発者が現在のランタイムを使用していることを確認してください。そうでない場合、起動前に `NODE_EXTRA_CA_CERTS` を CA 証明書 PEM に設定してください。最初の接続フィンガープリントプロンプトは引き続き適用されます。 |
| CLI `/login` がブラウザサインインを完了してから、セッションが `Cloud gateway sign-in was not completed` と TLS 証明書の不一致で終了する | サインイン後の最初のリクエストで、gateway は Claude Code がピンしたフィンガープリントと一致しない証明書を提示したため、Claude Code は gateway 認証情報を保持しませんでした。通常の原因は、1 つのアドレスの背後にあるレプリカが異なる証明書を提供するか、ネットワークパス上の何かが TLS をインターセプトしています。 | ホスト名に対して 1 つの証明書を提供してください。例えば、イングレスで TLS を 1 回終了してから、開発者に `/login` を再度実行させてください。その証明書がピンされたものと異なる場合、Claude Code は証明書が変更されたという警告とともに[信頼プロンプト](https://code.claude.com/docs/ja/claude-apps-gateway#connect-developers)を再度表示します。 |
| CLI `/login` が `The gateway's TLS certificate changed during sign-in: it no longer matches the one you trusted` で停止する | サインインリクエストが、開発者が `/login` を開始したときに受け入れた証明書と一致しない証明書を提供するサーバーに到達しました: 1 つのアドレスの背後にあるレプリカが異なる証明書を提供する、パス上の TLS インターセプション、またはサインイン中の証明書ローテーション。 | ホスト名に対して 1 つの証明書を提供してから、開発者にサインインを再度開始させ、[信頼プロンプト](https://code.claude.com/docs/ja/claude-apps-gateway#connect-developers)で新しい証明書を確認させてください。 |

### サインイン後にリクエストヘッダーが大きすぎる

開発者が多数の IdP グループに所属している場合、サインイン後に開発者のリクエストが `431` エラーで失敗することがあります。

gateway は、リクエストのヘッダーの合計が 256 KiB（[`limits.max_request_header_bytes`](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning) を設定している場合はその値）を超えると `431` で応答します。これらのリクエストについては、ログ行も監査イベントも書き込みません。v2.1.284 より前の gateway バージョンは、16 KiB を超えると `431` で応答します。

以下のうち、gateway に該当する最初の項目から対応してください。

* **v2.1.284 より古い gateway**: gateway をアップグレードしてください
* **`limits.max_request_header_bytes` が設定されている**: 値を上げるか、キーを削除してください
* **いずれにも該当しない、またはその後も `431` が続く**: IdP が発行するグループを減らしてください。Okta、Microsoft Entra ID、Google Workspace がグループを提供する方法については、[ID プロバイダーのセットアップ](#identity-provider-setup) を参照してください

groups クレームを削減する際は、以下の設定で指定したグループを残してください。

* **[`oidc.allowed_groups`](https://code.claude.com/docs/ja/claude-apps-gateway-config#oidc)**: サインインできるユーザーを決定します
* **[`admin.admin_groups`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)**: gateway セッションで管理 API を呼び出せるユーザーを決定します
* **[`managed.policies`](https://code.claude.com/docs/ja/claude-apps-gateway-config#managed) 内の `match.groups`**: 開発者に適用されるポリシーを決定します
* **[アップストリーム](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#send-each-team-to-its-own-upstream)の `groups`**: 開発者に対応するアップストリームを決定します
* **`rbac_group` [支出上限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md)**: 開発者に適用されるグループ上限を決定します
* **[Claude Code の設定](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#log-spend-by-group)内の `attributionProject`**: 各開発者の支出が記録されるグループを指定します

### 長い思考がプロキシのタイムアウトで終わる

アップストリームが `provider: anthropic` の場合は、代わりに [Anthropic API アップストリームでの長い思考](#long-thinking-on-an-anthropic-api-upstream)を参照してください。

長い思考の後にターンが失敗し、プロキシが約 12.5 分間のリクエストを 1 件または 2 件記録し、その後 `504` エラーを連続して記録する場合は、ゲートウェイのポリシーで [`CLAUDE_STREAM_IDLE_TIMEOUT_MS`](https://code.claude.com/docs/ja/env-vars) を上げてください。

Claude Code は長いストリームを終了し、その後ストリーミングなしで再試行します。

* **各長いリクエスト**: 最初のレスポンスイベントである `message_start` を配信した後、Claude が思考している間は ping のみを運ぶストリームです。デフォルト設定では、Claude Code は約 12.5 分後にこのストリームを終了します。
* **`504` エラー**: Claude Code はリクエストを[ストリーミングなしで](https://code.claude.com/docs/ja/errors.md#streaming-response-ended-before-any-complete-data-was-received)再送信し、その後再試行します。これらのリクエストのいずれかへの応答が遅いと、プロキシのタイムアウトに達します。

プロキシのタイムアウトだけを上げた場合、ストリーミングなしのリクエストは、応答が Claude Code 自身の待機時間（デフォルトでは 300 秒）より長くかかった時点で依然として失敗します。

#### 原因を確認する

開発者に `claude --debug-file ./claude-debug.txt` で失敗を再現してもらい、そのファイルで次の行を検索してください。

```text theme={null}
Error streaming, falling back to non-streaming mode: Stream idle timeout - no chunks received
```

開発者がすでに [`CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK`](https://code.claude.com/docs/ja/env-vars) を `1` に設定している場合、ストリーミングなしのリクエストは発生せず、ターンは `API Error: Stream idle timeout - no chunks received` で終了します。同じ修正が適用されます。

#### 値を選ぶ

最も長い思考の間を通してストリームを開いたままにできる `CLAUDE_STREAM_IDLE_TIMEOUT_MS` の値を選んでください。それがわからない場合は `1800000` から始めてください。

ストリームは、この値より約 7.5 分長く ping のみで維持できます。

| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | ストリームが ping のみで維持できる時間 |
| - | - |
| `300000`（デフォルト） | 約 12.5 分 |
| `900000` | 約 22.5 分 |
| `1800000` | 約 37.5 分 |

ゲートウェイが ping を送り続けている間にアップストリームがハングした場合、Claude Code がストリーミングを諦めるまでに、その長さのストリームが最大 2 つ発生することを想定してください。

#### ポリシーで値を配信する

設定を配信する最初のポリシーを追加する前に、[Claude Code が管理ソースを組み合わせる仕組み](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)をお読みください。デフォルトでは、そのポリシーにより MDM と `managed-settings.json` の設定のほとんどがオフになります。

対象とする開発者にすでに Claude Code の設定を配信している `gateway.yaml` 内の各ポリシーに、`env` エントリを追加してください。そのポリシーにすでにある `code`、`cli`、または `settings` キーの下に配置します。ポリシーの一致と継承の仕組みについては、[`managed`](https://code.claude.com/docs/ja/claude-apps-gateway-config#managed) を参照してください。

この例では、`cli` をキーとする `match: {}` ポリシーにエントリを追加します。

```yaml theme={null}
managed:
  policies:
    - match: {}
      cli:
        env:
          CLAUDE_STREAM_IDLE_TIMEOUT_MS: "1800000"
```

`cli` キーを使うと、ターミナル、IDE 拡張機能、Agent SDK のセッションが対象になります。Claude Desktop の Code タブについては、[`cli` または `code` を選ぶ](https://code.claude.com/docs/ja/claude-apps-gateway-config#choose-cli-or-code)を参照してください。

編集したファイルを読み込むようにゲートウェイを再起動してください。その後、開発者に Claude Code を再起動してもらい、`CLAUDE_STREAM_IDLE_TIMEOUT_MS` を取得させてください。

### Anthropic API アップストリームでの長い思考

`provider: anthropic` がモデルの唯一のアップストリームで、プロキシが約 20 分間のリクエストを 1 件または 2 件記録し、その後 `502` または `504` エラーを記録する場合は、ゲートウェイのポリシーで [`CLAUDE_STREAM_IDLE_TIMEOUT_MS`](https://code.claude.com/docs/ja/env-vars) を上げてください。この修正では、[`timeouts.upstream_ttfb_ms`](https://code.claude.com/docs/ja/claude-apps-gateway-config#http-tuning) はそのままにしておいてください。

[原因を確認](#confirm-the-cause)してから、最も長い思考の間をカバーする時間の値を選んでください: デフォルトでは約 20 分、`900000` では 30 分、`1800000` では 45 分です。その後、[ポリシーで値を配信する](#deliver-the-value-in-a-policy)の手順に従ってください。

## 関連

* [Claude apps gateway の概要](https://code.claude.com/docs/ja/claude-apps-gateway)：クイックスタートと開発者接続
* [設定リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config.md)：すべての `gateway.yaml` オプション
