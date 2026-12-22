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

# Claude apps gateway 設定

> gateway.yaml のすべてのオプションのリファレンス：リスナーと TLS、OIDC、セッション、Postgres ストア、Amazon Bedrock、Claude Platform on AWS、Google Cloud の Agent Platform、Microsoft Foundry アップストリーム、モデルルーティング、マネージドポリシー、テレメトリ。

Claude apps gateway のデプロイは、1 つの YAML ファイル（慣例的に `gateway.yaml`）で設定されます。このファイルは、ゲートウェイが行うすべてのことを定義します。どこでリッスンするか、開発者がどのようにサインインするか、推論がどこに送られるか、どのポリシーとテレメトリが適用されるかです。このページは、そのファイル内のすべてのオプションのリファレンスです。

最初の `gateway.yaml` ファイルを作成するには、[クイックスタート](https://code.claude.com/docs/ja/claude-apps-gateway#quickstart)から始めてください。Kubernetes、Cloud Run、または独自のプラットフォームでゲートウェイをホストするには、[デプロイガイド](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md)を参照してください。ゲートウェイは、`claude gateway --config /path/to/gateway.yaml` により、起動時にファイルを 1 回読み込みます。

## ファイル構造

`gateway.yaml` ファイルには 5 つの[必須セクション](#required-sections)があります。

* [`listen`](#listen)：バインドアドレス、パブリック URL、TLS ターミネーション
* [`oidc`](#oidc)：ID プロバイダー（IdP）、発行者、クライアント、クレームマッピング、サインイン可能なユーザーを含む
* [`session`](#session)：ゲートウェイが発行するベアラートークン、シークレット、ライフタイム
* [`store`](#store)：デバイスグラント、レート制限カウンター用の PostgreSQL
* [`upstreams`](#upstreams)：推論の送信先、Anthropic、Amazon Bedrock、Claude Platform on AWS、Google Cloud 上の Claude Models（Anthropic 管理）、Google Cloud の Agent Platform、Microsoft Foundry のいずれか

その他のセクションはすべて[オプション](#optional-sections)であり、省略されたセクションはデフォルト値を使用します。

* [`login_notice`](#login_notice)：開発者がサインイン時に表示される通知
* [`admin`](#admin)：Admin API 認証、支出制限の保持
* [`enforcement`](#enforcement)：支出制限のフェイルオープンまたはフェイルクローズ動作
* [`pricing`](#pricing)：契約レート、支出メーター用の乗数、開発者が表示するコスト数値用の乗数
* [`models`](#models) と `auto_include_builtin_models`：管理者がキュレーションしたモデルリスト、アップストリームごとの ID
* [`managed`](#managed)：IdP グループ別の管理設定ポリシー
* [`telemetry`](#telemetry)：オブザーバビリティスタックへの OTLP フォワーディング
* [`access_control`、`limits`、`timeouts`、`rate_limits`](#http-tuning)：IP 許可/拒否、リクエストサイズ上限、アップストリーム初バイト到達時間、IP ごとのサインイン制限
* [`load_test_mode`](#load_test_mode)：モデルプロバイダーを呼び出さずにゲートウェイをロードテストする

## シークレット展開

`client_secret`、`jwt_secret`、`postgres_url` などのシークレットを `gateway.yaml` に直接書き込まないでください。

以下のいずれかの形式を使用して環境変数またはファイルを参照してください。ゲートウェイはブート時にこれらを解決します：

| 形式 | 解決先 | 用途 |
| - | - | - |
| `${VAR}` | 環境変数 `VAR`。未定義の場合はブート失敗。 | コンテナ環境変数、env インジェクション経由の AWS Secrets Manager |
| `${file:/path}` | その絶対パスにあるファイルの内容、トリミング済み。参照はフィールド全体の値である必要があります：`${VAR}` とは異なり、より長い文字列内で展開されないため、データベースパスワードの場合は `postgres_url` に埋め込むのではなく `store.password` を設定してください。 | Kubernetes Secret ボリュームマウント、Vault Agent、SOPS |

## 必須セクション

すべての `gateway.yaml` ファイルには、次の 5 つのセクションが必要です。

### `listen`

`listen` ブロックは、ゲートウェイがどこでサービスを提供するかを制御します。バインドアドレスとポート、外部から見えるオリジン、およびオプションの TLS 終端を設定します。

| フィールド | 必須 | 説明 |
| - | - | - |
| `host` | いいえ | バインドアドレス。デフォルトは `0.0.0.0`。 |
| `port` | いいえ | バインドポート。デフォルトは `8080`。 |
| `public_url` | `host` がループバックでない場合 | 外部から見える `https://` オリジン。IdP の `redirect_uri` とディスカバリメタデータの構築に使用されます。ゲートウェイはクライアントが偽装できる `X-Forwarded-*` ヘッダーから自身のオリジンを導出しないため、`host` がループバックアドレスでない場合、この値がないと起動に失敗します。[テレメトリ](#telemetry)を有効にする場合にも必要です。 |
| `tls.cert` / `tls.key` | いいえ | ゲートウェイ自体が TLS を終端する場合の PEM パス |
| `trusted_proxies` | いいえ | 信頼するフロントエンドの CIDR または IP。設定すると、ゲートウェイはこれらのピアからの `X-Forwarded-For` のみを信頼し、IP ごとのレート制限と監査のために実際のクライアント IP を記録します。 |

`trusted_proxies` にフロントエンドを記載するのは、そのフロントエンドが渡す最後の `X-Forwarded-For` エントリが、どの開発者も書き込んでいないものである場合に限ってください。開発者の接続元となるアドレスや範囲は記載しないでください。受信した各接続のアドレスを追記するフロントエンドは条件を満たします。開発者が送信したままの状態でヘッダーを渡すフロントエンドは条件を満たしません。

プロキシが IPv6 アドレスに角括弧なしでポートを付加する場合は、そのポートオプションをオフにしてください。ゲートウェイがその `X-Forwarded-For` エントリを別のアドレスとして読み取るか、まったく読み取れない可能性があります。

### `oidc`

`oidc` ブロックは、OpenID Connect（OIDC）を介してゲートウェイをアイデンティティプロバイダー（IdP）に接続し、誰がサインインできるかを決定します。IdP 側で何を登録するかについては、[アイデンティティプロバイダーの設定](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#identity-provider-setup)を参照してください。

| フィールド | 必須 | 説明 |
| - | - | - |
| `issuer` | はい | OIDC ディスカバリのベース。`/.well-known/openid-configuration` でディスカバリを提供している必要があります。本番環境では HTTPS を使用してください。ゲートウェイは `http://` の issuer も受け付けます。`http://localhost:8081` のようなループバックの issuer は、ゲートウェイの環境で `CLAUDE_GATEWAY_ALLOW_LOOPBACK=1` が設定されていない限り、[SSRF ガード](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#ssrf-guard)によって拒否されます。 |
| `client_id` | はい | OAuth クライアント登録から取得 |
| `client_secret` | `token_endpoint_auth_method` が `private_key_jwt` でない場合 | OAuth クライアント登録から取得。[証明書によるクライアント認証](#certificate-client-authentication)を使用する場合は省略してください。 |
| `allowed_email_domains` | いいえ | メールアドレスがこれらのドメインのいずれにも含まれない id\_token を拒否します（大文字と小文字は区別されません）。マルチテナント IdP の設定ミスに対する多層防御です。この設定とは無関係に、`email_verified` クレームが明示的に `false` である id\_token は拒否されます。 |
| `allowed_groups` | いいえ | サインインをこれらの IdP グループのメンバーに制限します。IdP がグループを発行する必要があります。照合は完全一致で、大文字と小文字を区別します。ネストされたグループのメンバーを許可するには、そのネストされたグループをここに記載するか、フラット化したメンバーシップを発行するよう IdP を設定してください。 |
| `groups_claim` | いいえ | グループメンバーシップを伝える id\_token クレーム。デフォルトは `groups`。Microsoft Entra はアプリロールを `roles` の下に発行します。フラットなキー、またはネストされたクレーム用の `/resource_access/gateway/roles` のような RFC 6901 JSON Pointer を受け付けます。 |
| `groups_jsonpath` | いいえ | `groups_claim` の代わりに、トークン内の[オブジェクトのリストからグループを読み取ります](#read-groups-from-a-list-of-objects)。古いゲートウェイはこのキーがあると起動に失敗するため、各ゲートウェイレプリカで v2.1.331 以降が必要です。 |
| `google_groups` | いいえ | Google の id\_token にはグループクレームが含まれないため、Google Workspace Admin SDK Directory API を通じて、サインインしたユーザーのグループを検索します。`service_account_json_path` には、`https://www.googleapis.com/auth/admin.directory.group.readonly` スコープでドメイン全体の委任が設定されたサービスアカウントのキーファイルを、`admin_email` にはサービスアカウントが偽装する Workspace 管理者を設定します。Directory API では実際の管理者サブジェクトが必要です。各ユーザーのグループのメールアドレスがそのユーザーのグループクレームになるため、`allowed_groups` と `managed.policies.match.groups` はグループのメールアドレスで照合します。 |
| `email_claim` | いいえ | ユーザーのメールアドレスを含む id\_token クレーム。デフォルトは `email`。ADFS など一部の IdP は代わりに `upn` を発行します。フラットなキー、JSON Pointer、またはフォールバックキーのリスト（最初に存在するキーが使用されます）を受け付けます。 |
| `scopes` | いいえ | ゲートウェイが要求する OIDC スコープを完全に上書きします。デフォルトは `[openid, profile, email, offline_access]`。IdP が認識しないスコープを拒否する場合や、グループやメールアドレスを発行するためにカスタムスコープが必要な場合に設定します。`openid` を含める必要があります。`offline_access` を外すとリフレッシュトークンが無効になるため、開発者は `session.ttl_hours` ごとにブラウザログインをやり直すことになります。Google のリフレッシュトークンフローなど、IdP ごとのスコープのレシピについては[ID プロバイダーのセットアップ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#identity-provider-setup)を参照してください。 |
| `scope_on_refresh` | いいえ | ゲートウェイがリフレッシュトークンを交換する際にも、サインインリクエストと同じリストで `scope` を送信します。デフォルトは `false` で、リフレッシュリクエストは `scope` を省略します。ほとんどの IdP はリフレッシュのたびに id\_token を返すため、この設定は不要です。IdP が再度 `openid` を要求された場合にのみリフレッシュ時に id\_token を返す場合は `true` に設定します。Okta はリフレッシュグラントについてこの動作を文書化しています。id\_token がない場合、すべてのリフレッシュは、IdP の userinfo エンドポイントがリフレッシュされたアクセストークンを受け入れるかどうかに依存します。サインインの制限やポリシーの照合にグループを使用しており、IdP のリフレッシュ時の id\_token にグループが含まれない場合は、ゲートウェイが userinfo エンドポイントからグループを補完できるよう `userinfo_fallback: true` も設定してください。要求されたよりも少ないスコープしか付与していない IdP は、`invalid_scope` でリフレッシュを拒否する可能性があります。これには、この設定がオンの間に `scopes` にエントリを追加した場合の既存セッションも含まれます。設定後に `token_endpoint` でリフレッシュが失敗し始めた場合は、このキーを削除してください。ゲートウェイサーバーで Claude Code v2.1.260 以降が必要です。 |
| `extra_auth_params` | いいえ | IdP の認可リクエストにそのまま付加される追加のクエリパラメータ。これは IdP 固有の動作を上書きするための仕組みで、たとえば Google のリフレッシュトークン用の `access_type: offline`、一部の Entra テナント用の `domain_hint`、ステップアップフロー用の `acr_values` などがあります。ゲートウェイが管理するプロトコルパラメータ（`state`、`nonce`、`redirect_uri`、PKCE、`scope`、`response_type`、`response_mode`、`client_id`）は上書きできません。 |
| `userinfo_fallback` | いいえ | id\_token にメールアドレスまたはグループが含まれない場合、`/userinfo` から取得します。Keycloak の軽量アクセストークン、Okta の組織サーバー、ADFS の最小トークンで必要です。id\_token が引き続き正となり、userinfo は欠けている部分を補うだけです。デフォルトは `false`。 |
| `use_pkce` | いいえ | 認可リクエストで PKCE（S256）チャレンジを送信します。デフォルトは `true`。IdP がこのコンフィデンシャルクライアントに対して PKCE を拒否する場合にのみ `false` に設定してください。 |
| `clock_skew_seconds` | いいえ | id\_token の時刻クレームを検証する際に時刻のずれを許容します。デフォルトは `0` で、厳格です。ホストと IdP 間の時刻のずれにより、サインイン直後に "token expired / not yet valid" エラーが表示される場合は値を上げてください。 |
| `token_endpoint_auth_method` | いいえ | ゲートウェイが IdP のトークンエンドポイントに対して認証する方法です。`client_secret_basic`、`client_secret_post`、または[証明書によるクライアント認証](#certificate-client-authentication)用の `private_key_jwt` のいずれかです。デフォルトでは、ゲートウェイは IdP が公開している内容から 2 つの `client_secret` 方式のいずれかを選択します。 |
| `client_assertion` | `private_key_jwt` 使用時 | `private_key_pem` と `certificate_pem` を持つブロック。[証明書によるクライアント認証](#certificate-client-authentication)用の秘密鍵と証明書です。v2.1.284 以降が必要です。 |
| `id_token_signed_response_alg` | いいえ | 想定される id\_token の署名アルゴリズム。デフォルトは `RS256`。ES256、PS256、または EdDSA で署名する IdP の場合に設定します。 |
| `additional_authorized_parties` | いいえ | Keycloak のブローカーフローおよびトークン交換フロー用に、`client_id` 以外に受け入れる追加の `azp` 値 |
| `discovery_url` | いいえ | issuer のホストを書き換えるプロキシの背後にある IdP の場合に、`issuer` から導出する代わりにこの URL からディスカバリドキュメントを取得します。パスには `/.well-known/` を含める必要があります。 |
| `use_proxy` | いいえ | ゲートウェイ自身の IdP リクエストを、`NO_PROXY` に従いつつ `HTTPS_PROXY` または `HTTP_PROXY` のフォワードプロキシ経由で送信します。`false` にするとそれらのリクエストは直接送信されます。v2.1.227 以降が必要です。下記の[フォワードプロキシ経由の IdP リクエスト](#idp-requests-through-a-forward-proxy)を参照してください。 |
| `form_action_origins` | いいえ | `/device` ページの `Content-Security-Policy: form-action` ディレクティブに追加するオリジン。ゲートウェイはすでに `'self'` と検出された `authorization_endpoint` のオリジンを許可していますが、Chrome はリダイレクトチェーン全体に対して `form-action` を適用します。Azure AD から ADFS へのフェデレーション、ハブアンドスポーク型の Okta、企業の SSO インターセプターなど、IdP が 2 つ目のホストを経由してリダイレクトする場合は、認可リクエストがリダイレクトで経由する可能性のあるすべてのオリジンを列挙してください。 |
| `ca_cert_pem` | いいえ | ファイルへのパスではなく、PEM エンコードされた CA 証明書そのもの。IdP リクエストに限り、他のすべての信頼された CA の代わりに、この証明書だけが信頼されます。マウントされたファイルを読み込むには `${file:/etc/gateway/idp-ca.pem}` と記述します。企業 PKI の背後にある Keycloak または Dex で使用します。 |

#### オブジェクトのリストからグループを読み取る

IdP がアプリケーションごとに 1 エントリといった形でオブジェクトのリストにロールを含めて送信する場合は、`groups_claim` の代わりに `groups_jsonpath` を使ってそこからグループを読み取ります。

この例では、`resource_id` が `<id>` であるエントリからロール名を読み取ります。フィールド名と `<id>` は、使用している IdP のものに置き換えてください:

```yaml theme={null}
oidc:
  groups_jsonpath: $.user_authorization[?@.resource_id=='<id>'].permissions[*].name
```

`groups_jsonpath` フィールドは、RFC 9535 JSONPath の次の要素を受け付けます:

* `.name` または `['name']`: フィールド
* `[*]`: リスト内の各エントリ
* `[?@.field=='value']`: `field` がその文字列であるエントリ

他のアプリケーションのロールがグループとして扱われないようにするには、表示名ではなく IdP が割り当てる ID でフィルタリングしてください。

#### 証明書によるクライアント認証

Microsoft Entra の証明書の認証情報のように、ID プロバイダーが OAuth クライアントをクライアントシークレットではなく証明書で認証する場合は、`token_endpoint_auth_method: private_key_jwt` を設定します。ゲートウェイサーバーで Claude Code v2.1.284 以降が必要です。

この設定では、ゲートウェイはシークレットを送信しません。開発者がサインインするとき、およびゲートウェイがその開発者のセッションをリフレッシュするたびに、証明書の秘密鍵で署名された短命の JWT を使って IdP のトークンエンドポイントに対して認証します。JWT は RS256 で署名され、`kid` ではなく `x5t` および `x5t#S256` のサムプリントヘッダーで証明書を識別します。IdP は、登録された証明書をサムプリントで見つけられる必要があります。

**1. 鍵と証明書を作成する**

PKCS#8 または PKCS#1 の PEM 形式で、2048 ビット以上の暗号化されていない RSA 秘密鍵と、それに対応する証明書を作成します。ゲートウェイは、これらの条件を満たさない鍵では起動を拒否します。次の `openssl` コマンドは、そのような鍵と、1 年間有効な自己署名証明書を作成します。

```bash theme={null}
openssl req -x509 -newkey rsa:2048 -nodes -keyout idp-client.key -out idp-client.crt -days 365 -subj "/CN=claude-gateway"
```

現在のディレクトリに `idp-client.key` と `idp-client.crt` が書き込まれます。両方のファイルを、ゲートウェイが読み取れる場所にコピーまたはマウントしてください。ステップ 3 の例では `/etc/gateway/` を使用しています。

**2. 証明書を IdP にアップロードする**

秘密鍵ではなく証明書を、IdP 上のゲートウェイのアプリ登録にアップロードします。

**3. 鍵と証明書を gateway.yaml に追加する**

`client_assertion` ブロックで、ゲートウェイに秘密鍵と証明書を渡します。`client_secret` は省略してください。`private_key_jwt` と一緒に設定されていると、ゲートウェイは起動を拒否するためです。次の `oidc` ブロックは、証明書を使用してゲートウェイを Microsoft Entra テナントに対して認証します。

```yaml theme={null}
oidc:
  issuer: https://login.microsoftonline.com/<tenant-id>/v2.0
  client_id: <application-id>
  token_endpoint_auth_method: private_key_jwt
  client_assertion:
    private_key_pem: ${file:/etc/gateway/idp-client.key}
    certificate_pem: ${file:/etc/gateway/idp-client.crt}
```

どちらの値もファイルパスではなく PEM の内容であるため、例のように `${file:/path}` でマウントされたファイルを読み込んでください。`certificate_pem` が、チェーンの残りを含まない単一の PEM 証明書であり、かつその公開鍵が `private_key_pem` と一致するものでなければ、ゲートウェイは起動を拒否します。

**4. ゲートウェイを再起動して起動ログを確認する**

ゲートウェイを再起動し、起動ログで次の行を探します。

```text theme={null}
[gateway] 2026-10-01T23:07:40.512Z info oidc: client authentication private_key_jwt; certificate CN=claude-gateway, SHA-1 thumbprint DE92821854EE8BAA1D98C758FAA04AABE80B9F57, expires Oct  1 23:07:31 2027 GMT
```

SHA-1 サムプリントを、アップロードした証明書について IdP が表示するサムプリントと比較してください。証明書の有効期限が切れている場合や、まだ有効になっていない場合でも、ゲートウェイは起動しますが、証明書を置き換えるまでサインインとリフレッシュが失敗するという警告をログに記録します。IdP が証明書を受け入れることを確認するには、開発者 1 人にゲートウェイ経由でサインインしてもらいます。

#### クライアント証明書をローテーションする

ゲートウェイは起動時に鍵と証明書を一度だけ読み取るため、ファイルの変更は再起動後にのみ有効になります。IdP が持っていない証明書をトークンリクエストが提示することのないよう、次の順序でローテーションしてください。

1. 新しい証明書を、古い証明書と並べて IdP にアップロードします。
2. `gateway.yaml` が読み込む鍵と証明書のファイルを置き換えてから、ゲートウェイを再起動します。複数のレプリカを実行している場合は、古い証明書を削除するまで IdP が両方の証明書を持っているため、[ローリング再起動](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#upgrades)が機能します。
3. すべてのレプリカが再起動したら、古い証明書を IdP から削除します。

#### フォワードプロキシ経由の IdP リクエスト

デフォルトでは、ゲートウェイのディスカバリ、JWKS、トークン、userinfo の各リクエストは IdP に直接送信されます。v2.1.227 以降でこれらをフォワードプロキシ経由で送信するには、次の手順に従います:

1. `gateway.yaml` で `oidc.use_proxy: true` を設定します。
2. ゲートウェイの環境で、`HTTPS_PROXY` または `HTTP_PROXY` に `http://` のプロキシ URL を設定します。
3. プロキシで、issuer と、ディスカバリドキュメントに記載されているすべてのホストの IP アドレスへの `CONNECT` を許可します。ゲートウェイは各ホスト名を自身で解決し、そのアドレスをプロキシに要求します。
4. アップストリーム、テレメトリ、Google グループの検索など、ゲートウェイの[その他の送信リクエスト](#proxy-only-egress)もプロキシで許可します。

`ca_cert_pem` と [SSRF ガード](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#ssrf-guard)は、プロキシ経由の経路にも適用されます。

[プロキシ専用エグレス](#proxy-only-egress)が有効な間は、`use_proxy: false` を設定しない限り IdP リクエストはプロキシ経由になり、ゲートウェイは各 IdP ホスト名を事前に解決せずにプロキシに送信します。

##### ホスト名で IdP に接続する

プロキシが IP アドレスへの `CONNECT` を拒否し、かつ `NO_PROXY` のエントリが必要なために[プロキシ専用エグレス](#proxy-only-egress)を使えない場合は、代わりにゲートウェイから IdP のホスト名をプロキシに渡すようにします。v2.1.331 以降が必要です。

1. `gateway.yaml` で `oidc.use_proxy: true` を設定します。
2. ゲートウェイの環境で `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME=1` を設定します。
3. IdP のディスカバリドキュメントに含まれるホストを、`NO_PROXY` と `no_proxy` に含めないようにします。
4. プロキシを経由する各 IdP URL には `https` を使用します。`http://` の URL は `ECONNREFUSED_SSRF` エラーで失敗します。

次の構成では、さらに 1 つ変更が必要です:

* **IdP として Amazon Cognito を使用する場合**: `.amazonaws.com` は Cognito にも一致するため、`NO_PROXY` と `no_proxy` の AWS エントリは完全なホスト名で記述します。
* **`provider: anthropic` のアップストリーム、その Workload Identity Federation のトークン交換、または `telemetry.forward_to`**: プロキシで、それらのホストの IP アドレスへの `CONNECT` を許可します。ゲートウェイは引き続きこれらに IP アドレスで接続します。

> [!WARNING]
>
> `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME` を設定すると、ゲートウェイはプロキシ経由の IdP ホスト名が解決されるアドレスをチェックしなくなります。プロキシで IdP のホストを許可し、ループバック、未指定（`0.0.0.0`）、リンクローカル、またはクラウドメタデータのアドレスに解決される名前を拒否するようにしてください。

#### プロキシのみのエグレス

プロキシ専用エグレスでは、ゲートウェイはホスト名を解決せずにフォワードプロキシに送信します。プロキシが IP アドレスへの `CONNECT` を拒否する場合や、Pod が他のホストにプロキシ経由でしか到達できず、自身でパブリック DNS 名を解決できない場合にオンにしてください。v2.1.277 以降が必要です。

> [!WARNING]
>
> プロキシの許可リストが少なくともゲートウェイ自身のチェックと同じくらい厳格である場合にのみ、これをオンにしてください。要求された任意の接続先に接続するプロキシでは、そのプロキシが中継するリクエストについてゲートウェイの [SSRF ガード](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#ssrf-guard)が無効になります。
>
> プロキシ専用エグレスが有効な間、ゲートウェイはプロキシ経由のホスト名が解決されるアドレスをチェックしません。プロキシは、次の接続先を名前と解決後のアドレスの両方で拒否する必要があります:
>
> * `169.254.169.254` や `metadata.google.internal` などのクラウドメタデータエンドポイント
> * リンクローカルアドレス
> * プロキシホスト自身のループバックと、未指定アドレス `0.0.0.0`

プロキシ専用エグレスは、ゲートウェイの環境が次の 3 つの条件をすべて満たさない限りオフのままです:

* `HTTPS_PROXY` または `HTTP_PROXY` が設定されている。
* `NO_PROXY` と `no_proxy` が空である。プラットフォームがこれらのいずれかを Pod に注入する場合は、ゲートウェイのコンテナで両方を空の値に設定してください。
* `CLAUDE_GATEWAY_ALLOW_LOOPBACK` がオンになっていない。プロキシ専用エグレスが有効な間、ゲートウェイは `localhost` 形式の名前を拒否するため、Pod 自身のループバック上にあるコレクターや IdP には、プロキシから到達できるアドレスを割り当ててください。

これは環境変数でオンにします。そのため、`gateway.yaml` のどの設定によってもゲートウェイのアドレスチェックを緩めることはできません。

ゲートウェイの環境で、プロキシ変数と並べて `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1` を設定します:

```bash theme={null}
export HTTPS_PROXY=http://proxy.corp.example.com:3128
export NO_PROXY=
export no_proxy=
export CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1
```

プロキシでは、内部のコレクターや IP アドレスで設定したホストを含め、ゲートウェイが必要とするすべての接続先を許可してください。

有効になっていることを確認するには、デフォルトのログレベルの起動ログで `network: proxy <host> is the egress boundary` という行を探します。3 つの条件のいずれかが満たされていない場合、ログには該当する変数を示す警告が表示され、ゲートウェイはデフォルトの動作を維持します。

次の表は、`HTTPS_PROXY` が設定されたゲートウェイから送信リクエストがどのように出ていくかを示しています:

| 送信リクエスト | デフォルト | プロキシのみのエグレスが有効 |
| - | - | - |
| `provider: anthropic` のアップストリーム、Workload Identity Federation のトークン交換、`telemetry.forward_to` のエクスポート | ローカルで解決およびチェックされた後、チェック済みの IP アドレスへプロキシ経由で `CONNECT`。`NO_PROXY` に列挙されたテレメトリコレクターには代わりに直接到達 | ホスト名をプロキシに渡す |
| IdP のディスカバリ、JWKS、トークン、userinfo | 直接。ただし [`oidc.use_proxy: true`](#idp-requests-through-a-forward-proxy) の場合は、チェック済みの IP アドレスへ `CONNECT`、または[ホスト名で接続する](#connect-to-the-idp-by-hostname)場合はホスト名へ `CONNECT` | ホスト名をプロキシに渡す。ただし `oidc.use_proxy: false` で内部 IdP を直接接続のままにしている場合を除く |
| Amazon Bedrock、Claude Platform on AWS、Claude Models on Google Cloud (Anthropic managed)、Google Cloud の Agent Platform、Microsoft Foundry のアップストリーム、Google グループの検索 | ホスト名をプロキシに渡す | 変更なし |

### `session`

`session` ブロックは、ゲートウェイがサインイン後に発行するベアラートークンの性質を決めます。トークンに署名するシークレットと、トークンの有効期間です。

| フィールド | 必須 | 説明 |
| - | - | - |
| `jwt_secret` | はい | 少なくとも 32 バイトのエントロピー。たとえば `openssl rand -base64 32` で生成します。ゲートウェイの HS256 ベアラートークンに署名します。単一の文字列、またはローテーション用の配列を受け付けます。インデックス 0 が署名に使われ、すべてのエントリが検証に使われます。シークレットをローテーションするには、[JWT シークレットのローテーション](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#jwt-secret-rotation)を参照してください。 |
| `ttl_hours` | いいえ | ゲートウェイのベアラートークンの有効期間。デフォルトは `1`。IdP がリフレッシュトークンを発行する場合、CLI は有効期限前にサイレントにリフレッシュします。有効期間を短くするとプロビジョニング解除が速くなり、長くすると IdP とのラウンドトリップが減ります。`offline_access` が利用できず IdP がリフレッシュトークンを発行できない場合、サイレントリフレッシュは行われないため、開発者を 1 時間ごとにブラウザログインに戻さないよう、この値を `8` または `12` に上げてください。 |

### `store`

`store` ブロックは、デバイスグラントとレート制限カウンターを保持する PostgreSQL データベースをゲートウェイに指定します。

| フィールド | 必須 | 説明 |
| - | - | - |
| `postgres_url` | はい | カンマ区切りのリストではなく、ホストが 1 つの `postgres://` または `postgresql://` URL。ゲートウェイは起動時とアップグレード時に独自のスキーママイグレーションを実行するため、ロールには対象スキーマでテーブルを作成および変更する権限が必要です。[アップグレード](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#upgrades)と [Postgres](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#postgres) を参照してください。 |
| `username` | いいえ | `postgres_url` 内のユーザーを上書きします |
| `password` | いいえ | データベースの認証情報。認証情報が URL に含まれないよう、`postgres_url` ではなくここで設定してください。任意の文字を受け付け、URL の認証情報よりも優先されます。 |
| `max_connections` | いいえ | レプリカあたりの Postgres コネクションプールのサイズ。デフォルトは `5`。[支出上限](#admin)を有効にすると、ゲートウェイは推論リクエストごとに数回のデータベース操作を行うため、負荷のかかる専用データベースでは、[コネクションプールのサイズを決める](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#size-the-connection-pool)で許容される範囲内で値を上げてください。 |
| `connect_timeout_seconds` | いいえ | ゲートウェイが Postgres 接続を開く際に待機する秒数。`1` から `60` までの整数で、デフォルトは `5`。新しいゲートウェイインスタンスの起動時に接続試行がタイムアウトする場合は値を上げてください。ゲートウェイサーバーで Claude Code v2.1.274 以降が必要です。 |
| `readiness_grace_seconds` | いいえ | Postgres が応答しなくなった後も `/readyz` が準備完了を報告し続ける秒数。`0` から `3600` までの整数で、デフォルトは `0`。値の選び方については[障害時の動作](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#outage-behavior)を参照してください。ゲートウェイサーバーで Claude Code v2.1.282 以降が必要です。 |

ローカル開発では、`postgres_url` を使い捨ての Postgres コンテナに向けてください。たとえば `docker run --rm -p 127.0.0.1:5432:5432 -e POSTGRES_HOST_AUTH_METHOD=trust postgres` です。

### `upstreams`

`upstreams` は順序付きのリストです。ゲートウェイは、要求されたモデルを解決できる最初のアップストリームに推論を転送します。その際、[`groups` リスト](#send-each-team-to-its-own-upstream)で開発者が除外されているアップストリームはスキップします。

`5xx`、`429`、`401`、`403`、`404`、またはタイムアウトの場合、ゲートウェイは次のアップストリームにフェイルオーバーします。その他の `4xx` はリクエストに起因するエラーであるため、フェイルオーバーしません。`404` でのフェイルオーバーには、ゲートウェイ v2.1.198 以降が必要です。

ゲートウェイは、次の `429` および `403` レスポンスではフェイルオーバーしません。

* **`429`**: `forward_user_identity: true` を設定したアップストリームが、開発者のメールアドレスを含むリクエストに対して返したもの。[ユーザーごとの制限による拒否が開発者にどのように届くか](#per-user-identity-headers-for-a-proxy-you-run)を参照してください。
* **`403`**: Amazon Bedrock が、[ユーザープロファイル ID](https://platform.claude.com/docs/en/manage-claude/user-profiles/platforms#amazon-bedrock) を含むリクエストに対して、ゲートウェイの AWS 認証情報や Bedrock の IAM 権限以外の理由で返したもの。Anthropic が[そのユーザープロファイルを制限または禁止しているかどうか](https://platform.claude.com/docs/en/manage-claude/user-profiles/manage-profiles#check-whether-anthropic-has-restricted-or-banned-a-profile)を確認してください。この例外にはゲートウェイ v2.1.348 以降が必要です。

> [!NOTE]
>
> アップストリームの `auth` ブロックで指定したキー、トークン、またはキーファイルをローテーションした後は、ゲートウェイは起動時にそれらを読み取るため、[ゲートウェイを再起動](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#upgrades)してください。[`identity_token_file`](#anthropic-api) の新しいトークンは、再起動しなくても反映されます。

#### アップストリームのエラーメッセージ

ゲートウェイが[フェイルオーバー](#upstreams)しないステータスをアップストリームが返した場合、開発者はそのアップストリームのレスポンスを受け取ります。

ゲートウェイが試行したすべてのアップストリームが、フェイルオーバー対象となる形で失敗した場合、開発者は次のうち最初に該当するレスポンスを受け取ります:

1. 最後の `429`
2. 最後の `401` または `403`
3. 最後の `404`
4. 最後の `501`
5. ゲートウェイ自身の `502`、`all upstreams failed (N attempted)`。N は、スキップされたものを含む [`upstreams`](#upstreams) のエントリ数から、[`groups`](#send-each-team-to-its-own-upstream) リストで開発者が除外されているものを差し引いた数です。

ゲートウェイがアップストリームのレスポンスを返す場合、アップストリームのステータスコードはそのまま維持されます。Anthropic API アップストリームのエラー本文は、変更されずに開発者に届きます。

`provider: anthropic` 以外のアップストリームは、エラーテキストにアカウント ID、ロール ARN、プロジェクト ID を含めることがあります。ゲートウェイはそのテキスト全体を[運用ログ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#logs)に記録します。開発者には、これらのアップストリームから次のようなメッセージが表示されます:

* Anthropic の標準エラーエンベロープでの `400` または `413`: `prompt is too long` などのアップストリーム自身のメッセージ。Claude Platform on AWS、Agent Platform、Microsoft Foundry は、モデル API の拒否についてこのエンベロープを返します。
* プロバイダー独自の形式での `400` または `413`: `capability_rejected:` トークン。ゲートウェイが拒否を分類できない場合は、`400` では `upstream rejected the request`、`413` では `request too large for this upstream`。
* その他のステータス: `429` での `upstream rate limit exceeded` など、ステータスごとの汎用的な文言。

たとえば、ゲートウェイは Amazon Bedrock の `Input is too long for requested model.` を `capability_rejected: prompt_too_long` に置き換えます。Claude Code は、`prompt is too long` の場合と同様に、このトークンに対して[自動的にコンパクト化](https://code.claude.com/docs/ja/errors.md#prompt-is-too-long)します。

クラウドアップストリームの `400` または `413` のメッセージを維持すること、または `capability_rejected:` トークンに置き換えることには、ゲートウェイ v2.1.233 以降が必要です。

#### Anthropic API

最小構成の Anthropic アップストリームは、[Claude Console](https://platform.claude.com) から取得した API キーです。

```yaml theme={null}
upstreams:
  - provider: anthropic
    auth:
      api_key: ${ANTHROPIC_API_KEY}
    # または OAuth ベアラー（例: Workload Identity Federation で交換したトークン）:
    #   oauth_token: ${file:/var/run/secrets/anthropic-oauth-token}
    # base_url: https://api.anthropic.com   # default
```

2 つの認証情報の形式は、送信するヘッダーが異なります。

* **`api_key`**: `x-api-key` を送信します
* **`oauth_token`**: `Authorization: Bearer` を送信します。組織が長期間有効な API キーの代わりに短命のトークンを発行する場合は、ベアラー形式を使用してください。ベアラーは起動時に一度だけ読み込まれるため、シークレットを再マウントして再起動することでリフレッシュします。

静的なキーやベアラーの代わりに Workload Identity Federation を使用するには、[フェデレーションルールを作成](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation)します。次に、Kubernetes の projected サービスアカウントトークンや CI プラットフォームの id-token など、ワークロードの OIDC JWT をファイルとしてマウントします。ゲートウェイは JWT を有効期間の短いベアラーと交換し、自動的にリフレッシュします。

```yaml theme={null}
upstreams:
  - provider: anthropic
    auth:
      federation_rule_id: ${ANTHROPIC_FEDERATION_RULE_ID}
      organization_id: ${ANTHROPIC_ORGANIZATION_ID}
      identity_token_file: /var/run/secrets/anthropic/id-token
      # workspace_id: wrkspc_...       # required if the rule covers >1 workspace
      # service_account_id: svac_...   # optional expected-target check
```

##### 自分で運用するプロキシ向けのユーザーごとの ID ヘッダー

`provider: anthropic` アップストリームの `base_url` を、Anthropic API ではなく自分で運用するプロキシに向けることができます。各リクエストをどの開発者が送信したかをそのプロキシに伝えるには、そのアップストリームで `forward_user_identity: true` を設定します。これにより、プロキシは開発者ごとに支出を帰属させることができます。Claude Code v2.1.233 以降を実行しているゲートウェイが必要です。

たとえば、`upstream-gateway.internal.example.com` にあるプロキシの場合は次のようになります。

```yaml theme={null}
upstreams:
  - provider: anthropic
    base_url: https://upstream-gateway.internal.example.com
    auth:
      api_key: ${PROXY_KEY}
    forward_user_identity: true        # デフォルトは false
```

ゲートウェイは、そのアップストリームに転送するすべてのリクエストに次のヘッダーを追加します。

| ヘッダー | 値 |
| - | - |
| `x-litellm-end-user-id` | IdP が提供した場合の、開発者のメールアドレス。 |
| `x-claude-gateway-user-id` | トークンの `sub` クレームから取得した、開発者の IdP サブジェクト。 |
| `x-claude-gateway-user-email` | IdP が提供した場合の、開発者のメールアドレス。 |

IdP トークンにメールアドレスが含まれない場合、ゲートウェイは `x-claude-gateway-user-id` のみを送信し、2 つのメールヘッダーは省略します。IdP がメールアドレスを別のクレームに格納している場合は、[`oidc.email_claim`](#oidc) をそのクレームに設定してください。

Claude Code が送信する [`x-claude-code-*` ヘッダー](https://code.claude.com/docs/ja/llm-gateway-protocol#request-headers)（`x-claude-code-session-id` など）は、プロキシには届きません。ゲートウェイはこれらをどのアップストリームにも渡さないため、上の表のヘッダーを使用して開発者ごとにリクエストをグループ化してください。

開発者のメールアドレスを含むリクエストに対してプロキシが `429` を返した場合、ゲートウェイは次のアップストリームにフェイルオーバーする代わりに、そのレスポンスをそのまま開発者に返すため、プロキシのユーザーごとの予算やレート制限が維持されます。プロキシのその他のレスポンスは、通常の[フェイルオーバールール](#upstreams)に従います。開発者の IdP トークンにメールアドレスが含まれない場合、ゲートウェイはメールヘッダーなしでその開発者のリクエストを転送するため、そうしたリクエストへの `429` はアップストリームの容量としてカウントされ、フェイルオーバーします。ゲートウェイサーバーが v2.1.267 より前の場合は、すべての `429` がフェイルオーバーしていました。

`forward_user_identity` は、`base_url` が自分で運用するプロキシであるアップストリームでのみ設定してください。ゲートウェイは、その `base_url` が指すサーバーがどこであっても開発者のメールアドレスを送信します。`base_url` がデフォルトである Anthropic API の場合、ゲートウェイは起動を拒否します。

> [!NOTE]
>
> Amazon Bedrock アップストリームで `forward_user_identity` を設定すると、ゲートウェイは起動時に `Unrecognized key(s) in object: 'forward_user_identity'` で終了します。プロキシが Bedrock の前段にある場合は、代わりに `provider: anthropic` アップストリームとして列挙してください。ゲートウェイはそのアップストリームに Anthropic Messages 形式を送信するため、プロキシで [Bedrock 向けにリクエストを変換](https://code.claude.com/docs/ja/llm-gateway-protocol.md#format-mismatch-with-the-upstream)する必要があります。代わりに AWS に対して各開発者を識別させるには、[開発者ごとの AWS コスト帰属](#per-developer-aws-cost-attribution)を参照してください。

#### Amazon Bedrock

[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md) 経由で推論を送信するには、リージョンと AWS 認証情報を指定した `bedrock` アップストリームを追加します:

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}                           # 推奨: AWS のデフォルト認証情報チェーン
    # または明示的な認証情報:
    # auth:
    #   aws_access_key_id: ${AWS_AKID}
    #   aws_secret_access_key: ${AWS_SK}
    #   aws_session_token: ${AWS_ST}
    # または Bedrock API のベアラートークン:
    # auth:
    #   aws_bearer_token: ${AWS_BEARER_TOKEN}
    # FIPS または VPC エンドポイントのデプロイでは bedrock-runtime エンドポイントを上書き:
    # base_url: https://bedrock-runtime-fips.us-east-1.amazonaws.com
```

空の `auth` ブロックは、AWS SDK のデフォルト認証情報チェーン（環境変数、`~/.aws/credentials`、ECS タスクロール、EC2 インスタンスメタデータ、または EKS 上の IRSA）を使用します。本番環境では、コンテナイメージに静的キーを埋め込むのではなく、ゲートウェイ Pod に IAM ロールを付与してください。

Amazon Bedrock アップストリームの AWS 側の設定では、権限、モデルアクセス、認証情報、リージョンを扱います:

| セットアップ | 方法 |
| - | - |
| IAM 権限 | ゲートウェイのプリンシパルに、推論プロファイルの ARN と基盤となる foundation-model の ARN の両方に対する `bedrock:InvokeModel` と `bedrock:InvokeModelWithResponseStream` を付与します。US リージョンの組み込みカタログの場合: `arn:aws:bedrock:<region>:<account>:inference-profile/us.anthropic.*` と `arn:aws:bedrock:*::foundation-model/anthropic.*`。ゲートウェイが入力トークンを数えられるよう、foundation-model の ARN に対する `bedrock:CountTokens` も付与してください。これを省略すると、ゲートウェイまたは Claude Code がカウントを得るために課金対象のモデルリクエストを送信することがあります。 |
| モデルアクセス | Amazon Bedrock は、商用リージョンではデフォルトでモデルアクセスを有効にしています。残るアカウントレベルの関門は、Anthropic の 1 回限りのユースケースフォームです。AWS アカウント内の誰もまだ送信していない場合は、Amazon Bedrock コンソールを開き、Model catalog から Anthropic モデルを選択してフォームに記入してください。AWS Organizations 用のフォームと送信者に必要な権限については、[ユースケースの詳細を送信する](https://code.claude.com/docs/ja/amazon-bedrock.md#1-submit-use-case-details)を参照してください。 |
| EKS（IRSA） | 上記のポリシーと、ゲートウェイのサービスアカウントにスコープを限定した、クラスターの OIDC プロバイダー用の信頼ポリシーを持つ IAM ロールを作成します。サービスアカウントに `eks.amazonaws.com/role-arn: arn:aws:iam::<acct>:role/claude-gateway` のアノテーションを付けます。`auth: {}` がそれを取得します。 |
| ECS / EC2 | IAM ロールをタスク定義またはインスタンスプロファイルにアタッチします。`auth: {}` がそれを取得します。 |
| その他の環境 | `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_SESSION_TOKEN` 環境変数で認証情報を渡すか、`${VAR}` 展開を使用して `auth:` で明示的に設定します |
| リージョン | `region:` は API エンドポイントのリージョンです。クロスリージョン推論プロファイルは地域（US、EU、APAC）内でルーティングします。US 以外または [AWS GovCloud (US)](#aws-govcloud-us) のリージョン、あるいはプロビジョンドスループットの ARN を使う場合は、アップストリームごとの正しい ID を指定した [`models:`](#models) ブロックを追加してください。 |

##### Amazon Bedrock ガードレールを適用する

ゲートウェイが Bedrock アップストリーム経由で送信するすべての推論リクエストに Amazon Bedrock ガードレールを適用するには、そのアップストリームに `guardrail` ブロックを追加します。ゲートウェイサーバーで Claude Code v2.1.281 以降が必要です。

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}
    guardrail:
      id: gr-abc123                    # guardrail ID or full ARN
      version: "1"                     # a published version number, or DRAFT
 # keep the quotes: a bare 1 fails at boot
```

また、このアップストリームのリクエストに署名するプリンシパル（ゲートウェイの AWS プリンシパル、または [`assume_role`](#bedrock-in-another-aws-account) を使用する場合は `role_arn` で指定したロール）に、ガードレールに対する `bedrock:ApplyGuardrail` を付与してください。

ガードレールは、他のアップストリームやリクエストに次のように影響します:

* **他の `bedrock` アップストリーム**: `guardrail` はすべてに設定するか、どれにも設定しないかのいずれかにしてください。混在していると、[フェイルオーバー](#multiple-upstreams)によってガードレールのない Bedrock アップストリームにリクエストが送られる可能性があるため、ゲートウェイは起動を拒否します。
* **他のプロバイダー**: ガードレールは Bedrock アップストリームのみを対象とします。ゲートウェイは `upstreams` 内の別のプロバイダーへのリクエストをガードレールなしで送信します。そのプロバイダーが [`mantle`](#amazon-bedrock-mantle-endpoint) の場合は起動を拒否します。
* **`amazon-bedrock-*` 本文フィールドを含むリクエスト**: `amazon-bedrock-guardrailConfig` などのフィールドを含む `/v1/messages` リクエストが `guardrail` を設定した Bedrock アップストリームに届くと、ゲートウェイは 400 を返します。

> [!WARNING]
>
> デフォルトでは、ゲートウェイはプロンプトに入力タグを追加しません。そのため、Amazon Bedrock がタグ付けされた入力にのみ適用するガードレールフィルターは、ゲートウェイ経由のトラフィックでは実行されません。タグを追加するには、[`input_tagging`](#add-guardrail-input-tags) を設定してください。どのフィルターが入力タグに依存するかについては、Amazon Bedrock ドキュメントの[入力タグ](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-tagging.html)を参照してください。

##### ガードレールの入力タグを追加する

Amazon Bedrock ガードレールの[プロンプト攻撃フィルター](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html)が必要とする入力タグをゲートウェイに追加させるには、`guardrail` ブロックで `input_tagging` を設定し、ゲートウェイを再起動します。すべての `bedrock` アップストリームに同じ値を設定してください。そうしないと、ゲートウェイは起動を拒否します。ゲートウェイサーバーで Claude Code v2.1.316 以降が必要です。このキーがないバージョンのゲートウェイは、起動時に `Unrecognized key(s) in object: 'input_tagging'` で終了します。

> [!WARNING]
>
> [Amazon Bedrock のドキュメント](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-tagging.html)によると、リクエストに入力タグが含まれると、ガードレール内のすべてのフィルターはタグ付けされていないコンテンツの評価を停止します。開発者が使用するゲートウェイに設定する前に、テスト用のゲートウェイで `input_tagging` を試してください。

`input_tagging` には次のいずれかの値を指定します。

| `input_tagging` | ゲートウェイがテキストにタグを付ける場所 | ガードレールがプロンプトをブロックした後 |
| :- | :- | :- |
| `last_message` | Claude の最後の応答以降の `user` メッセージ | Claude Code では次のプロンプトが通過する可能性があり、その場合 Claude はブロックされたプロンプトを会話の一部として受け取ります |
| `user_messages` | `user` メッセージ | 開発者がブロックされたプロンプトを削除するまで、セッション内の後続のプロンプトもブロックされる可能性があります |
| `all_messages` | `user` メッセージと `assistant` メッセージ | `user_messages` と同じ |
| `all_messages_and_system` | システムプロンプトと、[会話途中のシステムメッセージ](https://code.claude.com/docs/ja/llm-gateway-protocol.md#feature-pass-through)を含むすべてのメッセージ | `user_messages` と同じ |

`last_message` の場合、Claude の最後の応答以降の `user` メッセージにタグを付けるテキストがなければ、ゲートウェイは代わりにその応答以降の会話途中のシステムメッセージにタグを付けます。ツール呼び出しも応答として数えられます。

プロンプト攻撃フィルターに関する Amazon Bedrock のガイダンスは、[システムプロンプトが除外されるようにユーザー入力にタグを付ける](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html)ことです。`all_messages_and_system` を設定すると、Claude Code 自身のシステムプロンプトを警告対象とするフィルターによってリクエストがブロックされる可能性があります。

次の例では、すべての `user` メッセージのテキストにタグを付けます。

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}
    guardrail:
      id: gr-abc123
      version: "1"
      input_tagging: user_messages
```

`user` メッセージには、[システムリマインダー](https://code.claude.com/docs/ja/glossary.md#system-reminder)など、Claude Code が追加するテキストも含まれることがあるため、通常のリクエストがブロックされないことをテスト用のゲートウェイで確認してください。

Anthropic のテストでは、タグ付けされたセッションでもプロンプトをまたいで[プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md)の読み取りが維持され、タグによる入力トークンの増加はありませんでした。

##### 入力タグの対象外となるもの

どの `input_tagging` の値でも、タグが付かない場所に意図的にテキストを置く開発者を止めることはできません。リクエストの次の部分については、ガードレールによる評価を当てにしないでください。

* **ゲートウェイがタグを付けないコンテンツ**: `input_tagging` の値が対象外とするメッセージ、ツール定義、ツール呼び出しの入力、画像、PDF などです。`all_messages_and_system` を設定しない限り、システムプロンプトもタグ付けされません。
* **ツールの結果**: ファイルの内容や Web ページなど、Claude のツールが返す内容が含まれます。Anthropic のテストでは、タグの有無にかかわらず、単語フィルターはこれらを評価しませんでした。

AWS アカウントまたは組織がガードレールを強制している場合、そのガードレールが入力タグをどのように扱うかについては、[Amazon Bedrock のドキュメント](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html)を参照してください。

##### どのガードレールフィルターが作動したかをログに記録する

開発者のリクエストをどの Amazon Bedrock ガードレールフィルターがブロックしたかを調べるには、Bedrock アップストリームで `guardrail_trace: true` を設定してゲートウェイを再起動し、開発者にリクエストを再送信してもらいます。その後、[監査ログ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#logs)でそのリクエストの `guardrail.trace` イベントを探します。ゲートウェイサーバーで Claude Code v2.1.314 以降が必要です。

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}
    guardrail:
      id: gr-abc123
      version: "1"
    guardrail_trace: true              # デフォルトは false。guardrail の中ではなく横に置く
```

ゲートウェイは、フィルターが作動した場合、またはガードレールのアクションが `INTERVENED` の場合に、一致したテキストを含まない `guardrail.trace` イベントを書き込みます。開発者のイベントは `email` または `sub` で探してください。1 つのストリーミングリクエストから複数のイベントが生成されることがあり、そのうちの 1 つの `filters` リストが空の場合もあるため、同じ `request_id` を持つすべてのイベントを確認してください。

`guardrail.trace` イベントには次のフィールドがあります:

| フィールド | 内容 |
| - | - |
| `request_id` | リクエストの ID |
| `sub`、`email` | 開発者のユーザー ID とメールアドレス |
| `upstream` | 返答元のアップストリーム |
| `action` | `INTERVENED` などのガードレールのアクション |
| `filters` | 作動したフィルター。AWS がフィルターの詳細を送信しない場合、リストは空になります |
| `filters[].side` | `input` または `output` |
| `filters[].guardrail` | ガードレールの ID |
| `filters[].policy` | `contentPolicy.filters` や `sensitiveInformationPolicy.piiEntities` などの Bedrock のポリシーとリスト |
| その他の `filters[]` フィールド | エントリには、`action`、`name`、`type`、`confidence`、`filterStrength`、`score`、`threshold` などのフィールドが含まれることもあります |

イベントには、Bedrock のトレースの `match` フィールドを含め、フィルターが一致したテキストは含まれません。ゲートウェイはストリーミングかどうかにかかわらず各返答から Bedrock のトレースデータを削除するため、開発者がそれを受け取ることはありません。

クライアントが `/v1/messages` リクエストの本文で `amazon-bedrock-*` フィールドを送信した場合、`guardrail_trace` を設定しているアップストリームでは、ゲートウェイは 400 を返します。

##### AWS GovCloud (US)

AWS GovCloud (US) で Amazon Bedrock を使用するには、アップストリームのリージョン、モデル ID、IAM 権限を変更します。GovCloud では、ゲートウェイの組み込みカタログにある `us.` プロファイルの代わりに `us-gov.` 推論プロファイルを使用します。

1. アップストリームの `region` フィールドを `us-gov-west-1` または `us-gov-east-1` に設定します。
2. `aws bedrock list-inference-profiles --region <region>` を実行して、アカウントで利用できるプロファイルを確認します。
3. 提供する各モデルを [`models`](#models) ブロックに記載し、`upstream_model` フィールドにアップストリームの名前をキーとしてその `us-gov.` プロファイルを指定します。たとえば `name` フィールドのないアップストリームでは `bedrock: us-gov.anthropic.claude-sonnet-5` とします。
4. 記載したモデルのみを公開するよう、`auto_include_builtin_models: false` を設定します。
5. [IAM 権限](#amazon-bedrock)では、`arn:aws:` を `arn:aws-us-gov:` に、`us.anthropic.*` を `us-gov.anthropic.*` に置き換えて記述します。
6. `models` ブロックに、Claude Code のデフォルトモデルと、その[バックグラウンドタスク用の Haiku モデル](https://code.claude.com/docs/ja/llm-gateway-protocol.md#requests-and-defaults-by-connection-method)が含まれていることを確認します。いずれかが含まれていない場合は、これらの手順の後に説明するとおりポリシーを追加してください。

最初の[ポリシー](#managed)は、[他の管理ソースからの設定をオフにする](#precedence-with-other-managed-sources)ことがあります。ステップ 6 のポリシーを追加するには、次の手順に従います:

1. ポリシーの `availableModels` キーに、`models` ブロックの各エントリの `id` を設定します。
2. [ポリシーで許可されたモデルでセッションを開始する](#start-sessions-on-a-model-the-policy-allows)ようにします。

FIPS エンドポイントを使用するには、`AWS_USE_FIPS_ENDPOINT=true` ではモデルリクエストの送信先が変わらないため、アップストリームの `base_url` フィールドを `https://bedrock-runtime-fips.<region>.amazonaws.com` に設定してください。

> [!WARNING]
>
> ゲートウェイに GovCloud 外のアップストリームもある場合、開発者の会話全体が通知なしにそのいずれかに送られる可能性があります。これを防ぐには、すべてのアップストリームに [`groups` リスト](#send-each-team-to-its-own-upstream)を設定し、各開発者のグループが、すべて GovCloud 内またはすべて GovCloud 外のアップストリームにのみ含まれるようにしてください。ゲートウェイサーバーで v2.1.314 以降が必要です。

##### 別の AWS アカウントの Bedrock

Bedrock アップストリームで `assume_role` を設定すると、ゲートウェイは自身の AWS ID を、指定したロールに対する `sts:AssumeRole` の呼び出しにのみ使用します。このロールはゲートウェイとは別の AWS アカウントにあってもかまいません。そのアップストリームからのすべての Bedrock リクエストは STS が返す 1 時間有効な認証情報で署名されるため、長期間有効なアクセスキーがアカウントをまたぐことはありません。

Claude Code v2.1.281 以降を実行しているゲートウェイが必要です。それより前のゲートウェイは、このキーを見つけると起動を拒否します。

```yaml theme={null}
upstreams:
  - name: bedrock-isolated
    provider: bedrock
    region: us-east-1
    auth: {}                           # ゲートウェイ自身のロール: STS の呼び出しにのみ使用
    assume_role:
      role_arn: arn:aws:iam::222222222222:role/claude-gateway-bedrock
      # external_id: ${BEDROCK_ROLE_EXTERNAL_ID}   # when the role's trust policy requires one
```

`assume_role` ブロックは 3 つのキーを取ります。

| キー | 意味 |
| - | - |
| `role_arn` | ゲートウェイが引き受ける IAM ロール。`arn:aws:iam::` または `arn:aws-us-gov:iam::` の ARN で指定します。このアップストリームに必要な [Bedrock の権限](#amazon-bedrock)（`bedrock:CountTokens` を含む）に加え、アップストリームで `guardrail` を設定する場合は `bedrock:ApplyGuardrail` を付与してください。 |
| `external_id` | 省略可能。すべての `sts:AssumeRole` 呼び出しで外部 ID として送信されます。ロールの信頼ポリシーで必要な場合に設定し、すべて数字の場合は引用符で囲んでください。 |
| `session_name` | 省略可能。`email` または `sub` を指定すると、開発者ごとに個別のセッションが作られます。[開発者ごとの AWS コスト帰属](#per-developer-aws-cost-attribution)を参照してください。未設定の場合、すべてのリクエストで `claude-apps-gateway` という名前の 1 つのセッションが使用されます。 |

ロールの信頼ポリシーでは、IRSA や ECS タスクロールなど、ゲートウェイ自身のプリンシパルを指定します。そのプリンシパルにはロールに対する `sts:AssumeRole` が必要で、それ自体に Bedrock の権限は不要です。`external_id` を設定しない場合は `Condition` を削除してください。

```json theme={null}
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111111111111:role/claude-gateway" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "your-external-id" } }
  }]
}
```

* STS が拒否した場合や到達できない場合、ゲートウェイはアップストリーム自身の認証情報でリクエストを送信しません。確認すべき点とともに STS エラーをログに記録し、列挙した次のアップストリームを試行します。どのアップストリームも成功しなかった場合にクライアントが受け取る内容については、[アップストリームのエラーメッセージ](#upstream-error-messages)で説明しています。`assume_role` のない後続のアップストリームは自身の認証情報でリクエストを処理するため、それを意図する場合にのみ列挙してください。
* ゲートウェイはリージョンの STS エンドポイント `sts.<region>.amazonaws.com` を呼び出すため、ゲートウェイのネットワークからそこに到達できる必要があります。FIPS エンドポイントを使用するには、AWS 設定ファイルの `use_fips_endpoint` ではなく、ゲートウェイの環境で `AWS_USE_FIPS_ENDPOINT=true` を設定してください。
* `assume_role` には SigV4 のソース認証情報が必要です。`aws_bearer_token` と並べて設定すると、ゲートウェイは起動を拒否します。
* [`groups` リスト](#send-each-team-to-its-own-upstream)がない場合、ゲートウェイが許可するすべての開発者がこのアップストリームを使用できます。開発者が使用できるモデルを制限するには、[`managed`](#managed) ポリシーで `availableModels` を設定してください。
* ロール経由で提供されるモデルが別のアカウントからも提供されないようにするには、そのモデルに、`upstream_model` マップにこのアップストリームの名前のみを持つカスタム ID を割り当ててください。そのような ID の場合、ゲートウェイは他のすべてのアップストリームをスキップするため、リクエストも、中断されたリクエストのトークンカウントも、別のアカウントにフェイルオーバーすることはありません。
* 組み込みのモデル名に対するリクエストは引き続き[このアップストリームに到達する](#multiple-upstreams)可能性があり、ゲートウェイはそれを同じロールで署名します。このアカウントでもそれらのモデルを提供すべき場合を除き、このアップストリームは最後に記載してください。

次の例では、分離されたアップストリームのみが提供するカスタム id を 1 つのモデルに付与しています。

```yaml theme={null}
models:
  - id: restricted-claude-opus-4-8      # 組み込みのモデル名ではなくカスタム ID
    upstream_model:
      bedrock-isolated: us.anthropic.claude-opus-4-8   # これを提供する唯一のアップストリーム
```

##### 開発者ごとの AWS コスト帰属

デフォルトでは、ゲートウェイは 1 つの認証情報で Bedrock リクエストに署名するため、AWS からはすべての開発者のリクエストが単一の IAM プリンシパルのものとして見えます。[`assume_role`](#bedrock-in-another-aws-account) ブロックに `session_name: email` を追加すると、ゲートウェイは各開発者のモデルリクエストに、その開発者のメールアドレスで名付けた個別の引き受けロールセッションで署名します。ロールはゲートウェイ自身のアカウントに置くこともできます。

Claude Code v2.1.281 以降を実行しているゲートウェイが必要です。[AWS でのコスト帰属](https://code.claude.com/docs/ja/claude-apps-gateway-on-aws.md#cost-attribution)では、IAM ロールと、AWS の請求でセッションがどこに表示されるかを説明しています。

> [!NOTE]
>
> 開発者ごとの帰属を行うには、`aws_bearer_token` を使用するものを除くすべての `bedrock` および [`mantle`](#amazon-bedrock-mantle-endpoint) アップストリームで、`session_name` を指定した `assume_role` を設定してください。`aws_bearer_token` を使用するアップストリームは [`assume_role` を使用できない](#bedrock-in-another-aws-account)ため、そのリクエストは 1 つのプリンシパルのままになります。

```yaml theme={null}
upstreams:
  - provider: bedrock
    region: us-east-1
    auth: {}                           # ゲートウェイ自身のロール: STS の呼び出しにのみ使用
    assume_role:
      role_arn: arn:aws:iam::123456789012:role/claude-gateway-bedrock-user
      session_name: email              # または sub
```

トークンカウントの呼び出しと、カウントできない場合にゲートウェイが送信する 1 トークンのリクエストは、AWS では `claude-apps-gateway` セッションとして表示されます。セッション名では、ASCII の英字、数字、`_+,.@-` 以外の文字は、UTF-8 の 1 バイトごとに `=XX` の 16 進数で表されます。64 文字を超える名前は、プレフィックスとハッシュの組み合わせになります。

ユーザー ID でセッションに名前を付けるには、`session_name: sub` を設定します。開発者のトークンに `session_name` が指定するクレームがない場合、その開発者のリクエストはこのアップストリームを通じて送信されず、運用ログには `sub` に切り替えるか [`oidc.email_claim`](#oidc) を設定するよう表示されます。

#### Amazon Bedrock Mantle エンドポイント

`mantle` プロバイダーは、Amazon Bedrock の [Mantle エンドポイント](https://code.claude.com/docs/ja/amazon-bedrock.md#use-the-mantle-endpoint)に推論を送信します。すべてのゲートウェイレプリカで Claude Code v2.1.283 以降が必要です。

次の例では Mantle を最初に置き、`models` フィールドで除外されたすべてのモデルを提供するために、その後ろに Amazon Bedrock アップストリームを置いています。

```yaml theme={null}
upstreams:
  - provider: mantle
    region: us-east-1
    models: [claude-opus-4-7, claude-haiku-4-5]   # 必須
    auth: {}                           # AWS のデフォルト認証情報チェーン
  - provider: bedrock
    region: us-east-1
    auth: {}
```

次の表は、`mantle` アップストリームに固有のフィールドを示しています。

| フィールド | 必須 | 説明 |
| - | - | - |
| `region` | はい | AWS リージョン。ゲートウェイはこれからエンドポイントを `https://bedrock-mantle.<region>.api.aws/anthropic` として導出します。 |
| `models` | はい | AWS アカウントに Mantle で付与されているモデル。`claude-haiku-4-5` のように、クライアントが送信する名前で指定します。これらのモデルのみがこのアップストリームに送信され、その他のモデルはすべて次のアップストリームにスキップされます。 |
| `auth` | いいえ | [Amazon Bedrock](#amazon-bedrock) アップストリームの `auth` ブロックと同じキーを受け付けます。 |
| `assume_role` | いいえ | このアップストリームのリクエストが経由するロール。[`bedrock` アップストリームの場合](#bedrock-in-another-aws-account)と同じキーを受け付け、[開発者ごとの帰属](#per-developer-aws-cost-attribution)用の `session_name` も含まれます。Claude Code v2.1.318 以降を実行しているゲートウェイが必要です。それより前のゲートウェイは、起動時に `Unrecognized key(s) in object: 'assume_role'` で終了します。 |
| `base_url` | いいえ | 導出されたエンドポイントを上書きします。末尾の `/anthropic` パスは残してください。 |

[Mantle の IAM アクション](https://code.claude.com/docs/ja/amazon-bedrock.md#use-the-mantle-endpoint)は、このアップストリームの `assume_role` ロールを設定している場合はそのロールに、設定していない場合はアップストリームの AWS ID に付与してください。

ゲートウェイが認識しない Mantle モデル ID の場合は、トップレベルの [`models:`](#models) ブロックに、`upstream_model` でこのアップストリームの名前をその ID にマッピングするエントリを追加します。その後、そのエントリの `id` をこのアップストリームの `models` フィールドにも追加してください。

> [!WARNING]
>
> ゲートウェイは、Mantle に送信するリクエストには [Bedrock ガードレール](#apply-an-amazon-bedrock-guardrail)を適用しません。いずれかの `bedrock` アップストリームで `guardrail` を設定している状態で `mantle` アップストリームを記載すると、ゲートウェイは起動を拒否します。

Mantle 自身のエラーレスポンスの意味については、[Mantle エンドポイントのエラー](https://code.claude.com/docs/ja/amazon-bedrock.md#mantle-endpoint-errors)を参照してください。

#### Claude Platform on AWS

Claude Platform on AWS は、AWS インフラストラクチャ上の `aws-external-anthropic.<region>.api.aws` でファーストパーティの Anthropic API を提供します。ファーストパーティのモデル ID を使用し、`anthropic-beta` ヘッダーを送信されたとおりに尊重し、`count_tokens` を提供するため、Bedrock 固有の変換は一切適用されません。`anthropicAws` プロバイダーには Claude Code v2.1.198 以降が必要です。それより前のゲートウェイリリースは起動時にこれを拒否します。

同じプラットフォームのクライアント側のデプロイについては、[Claude Platform on AWS での Claude Code](https://code.claude.com/docs/ja/claude-platform-on-aws.md) を参照してください。ゲートウェイ側のアップストリームは次のとおりです。

```yaml theme={null}
upstreams:
  - provider: anthropicAws
    region: us-east-1
    workspace_id: wrkspc_...
    auth:
      api_key: ${ANTHROPIC_AWS_API_KEY}   # x-api-key として送信
    # または AWS のデフォルト認証情報チェーンによる SigV4:
    # auth: {}
    # または明示的な SigV4 認証情報:
    # auth:
    #   aws_access_key_id: ${AWS_ACCESS_KEY_ID}
    #   aws_secret_access_key: ${AWS_SECRET_ACCESS_KEY}
    # 導出されたエンドポイントを上書き:
    # base_url: https://aws-external-anthropic.us-east-1.api.aws
```

このプラットフォームは Amazon Bedrock とは別の AWS アカウントで実行され、自身のサービス名 `aws-external-anthropic` で SigV4 リクエストに署名するため、Bedrock にスコープされた IAM ロールでは認可されません。SigV4 の認証情報も設定されている場合は、`auth.api_key` の API キーが優先されます。空の `auth` ブロックは、[Amazon Bedrock](#amazon-bedrock) アップストリームと同じ、AWS SDK のデフォルト認証情報チェーンを使用します。

| フィールド | 必須 | 説明 |
| - | - | - |
| `region` | はい | AWS リージョン（小文字の英字、数字、ハイフン）。ゲートウェイはこれからエンドポイントを `https://aws-external-anthropic.<region>.api.aws` として導出します。 |
| `workspace_id` | はい | すべてのリクエストでヘッダーとして送信されます。プラットフォームで必須です |
| `auth.api_key` | いいえ | プラットフォーム用の API キーで、`x-api-key` として送信されます。ベアラートークンではありません。2 つの認証モードは API キーまたは SigV4 です。 |
| `auth.aws_access_key_id` / `auth.aws_secret_access_key` | いいえ | 明示的な SigV4 認証情報。一方だけを設定すると起動時に失敗します。`auth.aws_session_token` もあわせて受け付けます。 |
| `base_url` | いいえ | 導出されたエンドポイントを上書きします |

このプラットフォームはファーストパーティのモデル ID を解決するため、ほとんどの組み込みモデルは [`models:`](#models) ブロックなしでこのプラットフォームにルーティングされます。[Opus 5.6 または Sonnet 5.6](#offer-a-later-opus-or-sonnet) を提供するには、このブロックを追加します。各エントリの `upstream_model` マップで、`anthropicAws` キーにファーストパーティの ID を設定してください。

#### Claude Models on Google Cloud (Anthropic managed)

Claude Models on Google Cloud (Anthropic managed) は、Google Cloud プロジェクトを通じてアクセスする、Anthropic が運用する Claude API です。モデルリクエストをここに送信するには、`anthropicGoogleCloud` プロバイダーを使用したアップストリームを追加します。

アップストリームを追加する前に、ゲートウェイのレプリカを Claude Code v2.1.307 以降にアップグレードし、[Google Cloud プロジェクトでサービスをセットアップ](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed#set-up-your-account)してください。ゲートウェイの Google 認証情報が解決される ID に、そのプロジェクトに対する `roles/claude.user` を付与します。

この例では、アプリケーションのデフォルト認証情報（Application Default Credentials）で認証します:

```yaml theme={null}
upstreams:
  - provider: anthropicGoogleCloud
    project_id: example-prod
    workspace_id: wrkspc_01ABCDEFGHIJKLMN
    auth: {}                           # API キーではなく Google の認証情報。{} は Application Default Credentials を使用
    # またはサービスアカウントキーファイルへのパス:
    # auth: { service_account_json: /secrets/sa.json }
```

`project_id` と `workspace_id` はどちらも必須です。`project_id` はサービスをセットアップしたプロジェクトの ID で、[`wrkspc_` ID は Claude Console で確認できます](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed#find-your-workspace-id)。

#### Google Cloud Agent Platform

Google Cloud's Agent Platform にモデルリクエストを送信するには、`vertex` プロバイダーのアップストリームを追加します。クライアント側の設定については、[Google Cloud での Claude Code](https://code.claude.com/docs/ja/google-vertex-ai.md) を参照してください。

この例では、空の `auth` ブロックがアプリケーションのデフォルト認証情報を使用します:

```yaml theme={null}
upstreams:
  - provider: vertex
    region: us-east5
    project_id: example-prod
    auth: {}                           # 推奨: Application Default Credentials
    # またはサービスアカウントのキーファイル:
    # auth: { service_account_json: /secrets/sa.json }
    # Private Service Connect 用に aiplatform エンドポイントを上書きします:
    # base_url: https://us-east5-aiplatform-<endpoint-name>.p.googleapis.com/v1
```

リージョンのエンドポイントではなく [Google Cloud の Agent Platform のグローバルエンドポイント](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/locations)を使用するには、`region: global` を設定します。その場合、Google が各リクエストを利用可能なリージョンにルーティングするため、リージョンごとのモデルの提供状況を追跡する必要はありません。特定のリージョンを設定すると、すべてのリクエストがそのリージョンに固定されます。

Google Cloud で、Agent Platform アップストリームの権限、モデルアクセス、認証情報を設定します:

| セットアップ | 方法 |
| - | - |
| IAM 権限 | ゲートウェイのサービスアカウントに、プロジェクトに対する `roles/aiplatform.user`、または `aiplatform.endpoints.predict` を含むカスタムロールを付与します。Google Cloud の Agent Platform API（`aiplatform.googleapis.com`）を有効にしてください。 |
| モデルアクセス | Model Garden で、プロジェクトの Claude モデルを有効にします。モデルは特定のリージョンで公開されるため、サポートされているリージョンはモデルカードで確認してください。 |
| GKE（Workload Identity） | GCP サービスアカウントをゲートウェイの Kubernetes サービスアカウントにバインドし、KSA に `iam.gke.io/gcp-service-account: claude-gateway@<proj>.iam.gserviceaccount.com` のアノテーションを付けます。`auth: {}` がそれを取得します。 |
| Cloud Run / GCE | サービスのサービスアカウントを、`roles/aiplatform.user` を持つものに設定します。`auth: {}` がそれを取得します。 |
| その他の環境 | `auth: { service_account_json: /secrets/sa.json }`。シークレットとしてマウントされた JSON キーファイルへのパスです。このフィールドはキーの内容ではなくファイルパスを受け取るため、`${file:…}` 展開は関係しません。 |
| その他の環境（Workload Identity Federation を使用） | [Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation) を設定し、[`gcloud iam workload-identity-pools create-cred-config`](https://docs.cloud.google.com/sdk/gcloud/reference/iam/workload-identity-pools/create-cred-config) で認証情報の構成ファイルを作成します。そのファイルをゲートウェイに配置し、`GOOGLE_APPLICATION_CREDENTIALS` にそのパスを設定して、`auth: {}` を使用します。認証情報のソースとしてトークンファイルを選択した場合は、トークンの有効期限が切れる前にそのファイルを更新してください。 |

#### Microsoft Foundry

クライアント側の Microsoft Foundry デプロイについては、[Microsoft Foundry での Claude Code](https://code.claude.com/docs/ja/microsoft-foundry.md) を参照してください。ゲートウェイ側のアップストリームは次のとおりです。

```yaml theme={null}
upstreams:
  - provider: foundry
    resource: example-foundry              # https://example-foundry.services.ai.azure.com
    auth: { use_azure_ad: true }        # 推奨: DefaultAzureCredential / Managed Identity
    # または API キー:
    # auth:
    #   api_key: ${FOUNDRY_API_KEY}
```

`use_azure_ad: true` は `DefaultAzureCredential` を通じて解決されます（AKS、ACI、App Service 上の Managed Identity、Azure CLI、または環境の認証情報）。API キーも機能しますが、プロジェクト全体に適用され、自動的にローテーションされません。Microsoft Foundry のエンドポイントは `resource:` から導出されます。Azure Government などのソブリンクラウドの場合は、オプションの `base_url` を設定して上書きしてください。

| セットアップ | 方法 |
| - | - |
| RBAC | ゲートウェイの ID に、Microsoft Foundry リソースに対する `Foundry User` または `Cognitive Services User` ロールを付与します |
| デプロイ | Microsoft Foundry は、正規のモデル ID ではなく管理者が選択したデプロイ名を使用します。各正規 ID をデプロイ名にマッピングする [`models:`](#models) ブロックを追加してください。 |
| AKS（ワークロード ID） | ユーザー割り当てマネージド ID をクラスターの OIDC 発行者とフェデレーションし、ゲートウェイのサービスアカウントにバインドします。`use_azure_ad: true` が `WorkloadIdentityCredential` 経由でそれを取得します。 |
| ACI / App Service | リソースでシステム割り当てまたはユーザー割り当てのマネージド ID を有効にします。`use_azure_ad: true` がそれを取得します。 |
| その他の環境 | `auth: { api_key: "${FOUNDRY_API_KEY}" }`。`{ }` 内の `${…}` は引用符で囲んでください。 |

#### アップストリームリクエストの静的ヘッダー

ゲートウェイが 1 つのアップストリームに送信するリクエストに固定ヘッダーを追加するには、そのアップストリームに `headers:` を設定します。プロバイダーの前段で運用しているプロキシがヘッダーによってトラフィックをルーティングまたは帰属させる場合に使用します。プロキシがヘッダーを削除しない限り、プロバイダーもヘッダーを受け取ります。

`headers:` を使用するには、すべてのゲートウェイレプリカで Claude Code v2.1.277 以降が必要です。

この例では、`upstream-proxy.internal.example.com` にあるプロキシを経由して `provider: vertex` アップストリームに到達します。プロキシが読み取る `x-source` ヘッダーを設定し、`PROXY_TOKEN` 環境変数のトークンを `x-proxy-token` として送信します。

```yaml theme={null}
upstreams:
  - provider: vertex
    region: us-east5
    project_id: example-prod
    base_url: https://upstream-proxy.internal.example.com/v1
    auth: {}
    headers:
      x-source: claude-apps-gateway
      x-proxy-token: ${PROXY_TOKEN}
```

値は、両端にスペースのない印刷可能な ASCII テキストです。YAML がテキストとして読み取るよう、数値、`true`、`false` は引用符で囲んでください。

設定ファイルにシークレットを含めないようにするには、[シークレット展開](#secret-expansion)を使用して、`${VAR}` で環境変数から、または `${file:/path}` でファイルから値を読み込みます。空の値に解決される `${VAR}` があると、ゲートウェイは起動しません。

次の表は、アップストリームへのどのリクエストにそのヘッダーが含まれるかを示しています。

| ゲートウェイがこのアップストリームに送信するリクエスト | `headers:` を含むか |
| - | - |
| 任意のプロバイダーでの `/v1/messages`（ストリーミングかどうかを問わない）、および `bedrock` 以外のプロバイダーでの `/v1/messages/count_tokens` | はい |
| 別のアップストリームからフェイルオーバーしたリクエスト | はい（このアップストリームの `headers:` のみ） |
| `/v1/messages/count_tokens` およびクライアントが中断したリクエストに対する Amazon Bedrock の `CountTokens` 呼び出し | いいえ。プロキシで `/model/{id}/count-tokens` をこれらのヘッダーなしで通過させてください |
| Workload Identity Federation のトークン交換 | いいえ |

AWS SigV4 でリクエストに署名する Amazon Bedrock または Claude Platform on AWS アップストリームでは、これらのヘッダーは署名の一部になるため、プロキシはヘッダーを変更せずに通過させる必要があります。

ゲートウェイが予約している名前を使用すると、ゲートウェイは起動を拒否し、起動エラーにそのヘッダー名が示されます。予約されている名前には次のものがあります。

* `authorization` と `x-api-key`
* `host`、`content-type`、`user-agent`
* `anthropic-`、`x-goog-`、`x-amz-`、`x-amzn-` で始まる名前

#### 複数のアップストリーム

リージョン、アカウント、プロバイダー間でフェイルオーバーするには、複数のアップストリームを列挙します。ゲートウェイはそれらを順番に試し、[フェイルオーバー対象のレスポンス](#upstreams)を受け取ると次のアップストリームに移ります。同じプロバイダーの複数のアップストリームには、それぞれ異なる `name:` を設定する必要があります。

アップストリームがダウンしている間も、そこに到達するすべてのリクエストはそのアップストリームを試し、失敗するのを待ってから次に移ります。

ゲートウェイがレスポンスの開始を待機する時間は次のとおりです。

* **`provider: anthropic` アップストリーム**: [`timeouts.upstream_ttfb_ms`](#http-tuning)。デフォルトは 120 秒
* **その他のプロバイダー**: 最大 1 時間。ストリーミングリクエストでこの待機時間を短縮するには、ゲートウェイ v2.1.295 以降で `timeouts.upstream_ttfb_ms` を設定します。非ストリーミングのモデルリクエストは、いずれの場合も最大 1 時間待機します

この例では、プロビジョンドスループットの Amazon Bedrock の割り当てを最初にルーティングし、オンデマンドと 2 つ目のアカウントにオーバーフローさせ、最後に Anthropic API にフォールバックします。

```yaml theme={null}
upstreams:
  # プライマリ：ホームリージョンのプロビジョンドスループット。
  - name: bedrock-pt
    provider: bedrock
    region: us-east-1
    auth: {}
  # オーバーフロー：クロスリージョンのオンデマンド。
  - name: bedrock-od
    provider: bedrock
    region: us-west-2
    auth: {}
  # 別のアカウント：静的キーを使った別の Bedrock 割り当て。
  - name: bedrock-acct2
    provider: bedrock
    region: us-east-1
    auth:
      aws_access_key_id: ${ACCT2_AKID}
      aws_secret_access_key: ${ACCT2_SK}
  # 最後の手段：Anthropic API への直接接続。
  - name: anthropic-fallback
    provider: anthropic
    auth:
      api_key: ${ANTHROPIC_API_KEY}

# アップストリームごとのモデル ID は、アップストリームの `name:` をキーにします。
models:
  - id: claude-opus-4-8
    label: Claude Opus 4.8
    upstream_model:
      bedrock-pt: arn:aws:bedrock:us-east-1:111111111111:provisioned-model/abcdef
      bedrock-od: us.anthropic.claude-opus-4-8
      bedrock-acct2: us.anthropic.claude-opus-4-8
      anthropic-fallback: claude-opus-4-8
```

よく使われるルーティングの選択肢は、次の設定に対応します。

| 手段 | 方法 |
| - | - |
| 異なるリージョン | リージョンごとに 1 つの Amazon Bedrock アップストリームを用意し、それぞれに `region:` を設定します。米国以外または [AWS GovCloud (US)](#aws-govcloud-us) のリージョンでは、[`models:`](#models) ブロックを使用します。 |
| 異なるアカウント | アカウントごとに 1 つの Amazon Bedrock アップストリームを設けます。デフォルトのチェーン（`auth: {}`）は Pod の ID を使用します。2 つ目のアカウントについては、[`assume_role`](#bedrock-in-another-aws-account) を追加して短命の認証情報で到達するか、`auth:` で明示的な認証情報またはベアラートークンを設定してください。 |
| 異なるチーム | 各チームのアップストリームに `groups` リストを指定し、該当する IdP グループの開発者だけがそのアップストリームに到達するようにします。[各チームを専用のアップストリームに送る](#send-each-team-to-its-own-upstream)を参照してください。 |
| プロビジョンドスループット | そのアップストリームの名前について、`models:` でモデルをプロビジョンドスループットの ARN にマッピングします。他のアップストリームはオンデマンド ID のままにするため、プロビジョンドキャパシティを使い切ってからフェイルオーバーします。 |
| VPC / FIPS エンドポイント | アップストリームの `base_url:` を VPC エンドポイントまたは FIPS エンドポイントの URL に設定します |
| モデル単位のルーティング | 組み込みの Claude モデルではないカスタムモデルの `id` は、その `upstream_model:` マップに含まれないアップストリームをスキップします。`models` リストを持つアップストリーム（[`mantle` アップストリーム](#amazon-bedrock-mantle-endpoint)では必須）は、それらのモデルに対してのみ試行されます。 |
| 組み込みモデルのルーティング | `models` リストも `groups` リストも持たないアップストリームでは、ゲートウェイは組み込みモデルを順番に試し、`upstream_model:` マップにエントリがない場合はプロバイダーのデフォルト ID を使用します。プロバイダーにデフォルト ID がある組み込みモデルでは、マップはアップストリームを試すかどうかではなく、アップストリームが受け取る ID を変更します。 |

クラウドプロバイダー間、または直接の Anthropic API へのフェイルオーバーでは、リクエストに適用される契約、地域、その他の条件が変わります。

#### 各チームを専用のアップストリームに送る

各チームのリクエストをそれぞれの AWS アカウントまたは Google Cloud プロジェクトに送るには、チームごとに 1 つのアップストリームを列挙し、それぞれに `groups` リストを指定します。列挙された IdP グループに属する開発者だけが、初回の試行時にも[フェイルオーバー](#multiple-upstreams)時にも、そのアップストリームに到達します。すべてのプロバイダーで `groups` を指定できます。すべてのゲートウェイレプリカで Claude Code v2.1.314 以降が必要です。

次の例では、`payments-eng` グループと `search-eng` グループにそれぞれ AWS アカウントを割り当て、すべての開発者が使用できる `groups` リストなしのアップストリームを追加しています。

```yaml theme={null}
upstreams:
  - name: bedrock-payments
    provider: bedrock
    region: us-east-1
    auth: {}
    assume_role:
      role_arn: arn:aws:iam::111111111111:role/claude-gateway-bedrock
    groups: [payments-eng]
  - name: bedrock-search
    provider: bedrock
    region: us-east-1
    auth: {}
    assume_role:
      role_arn: arn:aws:iam::222222222222:role/claude-gateway-bedrock
    groups: [search-eng]
  - name: bedrock-shared               # groups なし：全員に開放されているため最後に記載
    provider: bedrock
    region: us-east-1
    auth: {}
```

この設定例では、各開発者のリクエストは該当する行の最初のアップストリームから始まり、フェイルオーバー時には次のアップストリームに移ります。

| 開発者のグループ | アップストリーム（順番） |
| - | - |
| `payments-eng` | `bedrock-payments`、次に `bedrock-shared` |
| `search-eng` | `bedrock-search`、次に `bedrock-shared` |
| `payments-eng` と `search-eng` | `bedrock-payments`、次に `bedrock-search`、次に `bedrock-shared` |
| いずれでもない | `bedrock-shared` |

チームのアップストリームが、[フェイルオーバーする](#upstreams) `403` で要求されたモデルを拒否した場合、ゲートウェイはそのチームの行にある、そのモデルを提供する次のアップストリームを試行します。

チームを 1 つのアップストリームにとどめるには、すべてのアップストリームに `groups` リストを指定し、そのチームの開発者が属するグループを他のアップストリームが列挙していないことを確認してください。この場合、そのチームにはフェイルオーバーがなくなり、列挙されたどのグループにも属さない開発者のリクエストは [`400` で失敗します](#what-happens-when-a-developer-is-in-no-listed-group)。

各開発者を意図したアップストリームに到達させるには、完全に一致するエントリを記述し、制限のないアップストリームを最後に配置します。

* **エントリ**: 各グループは、IdP が [groups クレーム](#oidc)で送信するとおりに正確に記述します。[`match.groups`](#managed) もこのクレームを読み取ります。ゲートウェイはエントリを IdP と照合しないため、グループ名のスペルミスがあっても警告なしで読み込まれます。
* **順序**: `groups` リストを持たないアップストリームは最後に配置します。このアップストリームはすべてのユーザーに対応するため、前のほうに列挙すると、チーム専用のアップストリームより先にそのチームのリクエストを受け取ってしまいます。

1 つのチームのアップストリームにしかないモデルを提供するには、そのアップストリームだけにマッピングされるカスタム ID で [`models`](#models) に列挙します。ゲートウェイが組み込みの ID も提供している場合、他の開発者が[デフォルトでそのモデルを使い始める](#which-opus-and-sonnet-versions-developers-get)可能性があり、そのリクエストが失敗することがあります。

> [!WARNING]
>
> v2.1.314 より前のゲートウェイにロールバックする前に、`groups` リストを持つ各アップストリームと、それを指定しているすべての `upstream_model` キーまたは料金の上書きを削除してください。少なくとも 1 つのアップストリームは残してください。`groups` キーだけを削除すると、そのアップストリームはすべての開発者に開放されます。削除したアップストリームを指定したままのキーまたは上書きがあると、ゲートウェイは `references unknown upstream` というエラーで起動しません。

##### 開発者が列挙されたどのグループにも属さない場合

すべてのアップストリームに `groups` リストがある場合、いずれのグループにも属さない開発者には次のエラーが表示され、ゲートウェイはどのプロバイダーにも接続しません。

```text theme={null}
API Error: 400 you aren't in a group that can use this gateway. Ask your administrator to add you to one
```

IdP でその開発者を列挙されたグループに追加するか、`groups` リストを持たないアップストリームを追加してください。

ゲートウェイは、トークンの更新のたびに開発者のグループを再度読み取ります。IdP が更新時にグループを省略した場合、その開発者はグループを持たない状態になり、[`oidc.allowed_groups`](#oidc) を設定していればセッションは終了します。そうでない場合、そのリクエストは `groups` リストのないアップストリームに移るか、すべてのアップストリームに `groups` リストがある場合はそのエラーで失敗します。

IdP の userinfo エンドポイントが groups クレームを返し、かつ `oidc.google_groups` が設定されていない場合は、[`oidc.userinfo_fallback`](#oidc) を `true` に設定すると、そこからグループを補完できます。

## オプションセクション

`gateway.yaml` ファイルには、以下のセクションも含めることができます。

### `login_notice`

開発者がサインインするときにお知らせを表示するには、トップレベルの `login_notice` キーにお知らせのテキストを最大 500 文字で設定します。次の例では、ゲートウェイの対象者とアクセスに関する問い合わせ先を示しています。

```yaml theme={null}
login_notice: This gateway is for Example Corp staff. For access questions, email it-help@example.com.
```

開発者には、ブラウザーのゲートウェイ確認ページと、ターミナルの対話型サインイン画面で、`Notice from <gateway hostname>` の下にこのテキストが表示されます。お知らせはサインイン前に表示されるため、ゲートウェイにアクセスできる人なら誰でも読むことができます。

すべてのゲートウェイレプリカで Claude Code v2.1.319 以降が必要です。ターミナルの画面については、開発者のマシンでも必要です。

### `admin`

オプション。`/v1/organizations/spend_limits` を有効にします。これは Anthropic のパブリック Admin API をミラーリングし、`/v1/messages` でデベロッパーごとの支出強制を行います。キャップの設定と強制方法については [支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md) を参照してください。このセクションでは、この機能をオンにしてチューニングする `gateway.yaml` キーについて説明します。

```yaml theme={null}
admin:
  # 管理エンドポイント用の名前付き静的 API キー。x-api-key として送信されます。
  # id は監査ログに admin-key:<id> として記録されるため、各キーの
  # 使用元を特定できます。ローテーション用の配列: 新しいキーを追加し、クライアントを切り替え、
  # 古いキーを削除します。
  write_keys:
    - { id: terraform, key: "${GATEWAY_ADMIN_WRITE_KEY_TF}" }
    - { id: ci,        key: "${GATEWAY_ADMIN_WRITE_KEY_CI}" }
  read_keys:
    - { id: reporting, key: "${GATEWAY_ADMIN_READ_KEY}" }
  # 通常のゲートウェイ JWT を介して完全な管理者権限が付与される IdP グループ（API キーなし）。
  admin_groups: [platform-finops]
  blocked_message: request an increase at https://go.example.com/claude-limits
  # まず eng-platform のプール予算を試し、次に eng-all、次にその他のグループの予算を試します。
  pooled_conflict_rule: priority_list
  pooled_priority_order: [eng-platform, eng-all]
```

`admin` ブロックは以下のフィールドを受け付けます。

| フィールド | 必須 | 説明 |
| - | - | - |
| `write_keys` | いいえ | `{id, key}` の配列。これらのいずれかと一致する `x-api-key` は、支出制限をリスト、設定、削除できます。キー値は最低 32 文字である必要があります。`id` は `read_keys` と `write_keys` 全体で一意である必要があります。 |
| `read_keys` | いいえ | `{id, key}` の配列。読み取り専用：すべての `GET` エンドポイント（キャップのリスト、ID による 1 つの取得、[`/effective`](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits#%2Feffective) と [`/audit`](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits#%2Faudit) の読み取りを含む）。 |
| `admin_groups` | いいえ | IdP グループ名。`groups` クレームにこれらのいずれかを含むゲートウェイ JWT は、完全な管理者アクセス（読み取りと書き込み）を持ち、`oidc:<sub>` として監査されます。人間の管理者にはこれを使用し、マシンには API キーを使用してください。このリストの空のエントリはブート時にゲートウェイを停止します。[ゲートウェイをブート時に停止させる matcher 値](#matcher-values-that-stop-the-gateway-at-boot) を参照してください。 |
| `blocked_message` | いいえ | ブロックされたデベロッパーが見る `429 billing_error` に逐語的に追加されます。URL や Slack チャンネルなど、完全な指示を記述してください。設定されていない場合、ゲートウェイはデフォルトメッセージのみを送信します。[強制の仕組み](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#how-enforcement-works) を参照してください。 |
| `audit_retention_days` | いいえ | デフォルト `365`。古い `admin_audit` 行は削除されます。 |
| `spend_retention_months` | いいえ | デフォルト `13`。この期間より古い `spend` カウンター行は削除されます。デフォルトは前年比レポート用に完全な 1 年と現在の部分月を保持します。 |
| `identity_retention_days` | いいえ | デフォルトは `90`。`principal_emails` 行の最終確認からの TTL です。この行には、各開発者のメールアドレス、表示名、グループ（PII）が保持されます。プロビジョニング解除された ID は期限切れになり、その支出カウンターは残るように、意図的に支出の保持期間より短くしています。 |
| `group_limit_mode` | いいえ | `min`（デフォルト）または `max`。デベロッパーがキャップのある複数のグループに属する場合、`min` は最も制限的なものを強制し、`max` は最も制限の緩いものを強制します。強制と `/effective` の両方で使用されます。 |
| `pooled_conflict_rule` | いいえ | `default_order`（デフォルト）または `priority_list`。ゲートウェイが開発者のプール予算を試す順序です。[プール予算の順序](#pooled-budget-order) を参照してください。v2.1.319 以降が必要です。 |
| `pooled_priority_order` | `priority_list` の場合 | 最大 50 個のグループ名。それぞれ 1 回だけ、IdP が送信する表記どおりに記載します。ゲートウェイが最初にプール予算を試すグループです。[プール予算の順序](#pooled-budget-order) を参照してください。v2.1.319 以降が必要です。 |
| `billing_group_tag` | いいえ | `team` などの短いラベル。[グループごとの支出のログ記録](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#log-spend-by-group)を有効にします。v2.1.327 以降が必要です。 |

#### プール予算の順序

プール予算とは、グループ全体で消費する 1 つの月次制限です。設定するには、[グループの月次上限を設定するリクエスト](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#set-a-cap) に `pooled_budget` を追加します。たとえば \$5,000 の場合は `"pooled_budget": {"amount": "500000"}` とします。このリクエストでは、グループの `scope`、`"period": "monthly"`、`amount` も指定します。`amount` は引き続き各メンバー個人の上限になります。

このようなグループに複数属している開発者の場合、各リクエストは支出が制限を下回っている最初の予算に計上され、すべての予算を使い切るとリクエストは拒否されます。`pooled_conflict_rule` は、ゲートウェイが予算を試す順序を設定します。

* **`default_order`**: 制限額が最も大きいものから順に試し、制限額が同じ場合はグループ名の昇順で試します
* **`priority_list`**: `pooled_priority_order` 内のグループの予算をリストの順に試し、その後、その他のグループの予算をグループ名の順に試します

`pooled_conflict_rule: priority_list` を指定せずにグループをリストした場合、ゲートウェイはそのリストを無視し、起動時に警告をログに記録します。

### `enforcement`

`enforcement` ブロックは、ストアが利用できない場合に支出制限チェックがどのように動作するかを制御します。

| フィールド | 必須 | 説明 |
| - | - | - |
| `fail_closed_on_error` | いいえ | デフォルトは `false`。Postgres の障害時には支出上限の強制がフェイルオープンになるため、推論は停止しません。`true` に設定するとフェイルクローズになります。上限を超えた開発者はブロックされますが、ストアに到達できない場合は他の全員もブロックされます。`true` に設定するには [`admin:`](#admin) ブロックが必要です。 |

### `pricing`

`pricing` ブロックは、USD の定価の代わりに何を課金するかを支出メーターに指示します。これにより、上限と [`/effective`](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits#%2Feffective) に契約レートが反映されます。金額は USD のままで、推定値であることに変わりはありません。

このブロックには 2 つの前提条件があります。

* ゲートウェイサーバー上の Claude Code v2.1.227 以降。以前のバージョンはブート時に不明なキーを拒否します。
* [`admin:`](#admin) ブロック、または v2.1.268 以降では少なくとも 1 つのポリシーを持つ [`managed:`](#managed) ブロック。

この例では、`bedrock-eu` アップストリームに Sonnet 4.6 のレートを設定し、すべての金額を 85% で計測します。

```yaml theme={null}
pricing:
  multiplier: 0.85
  overrides:
    - upstream: bedrock-eu
      model: claude-sonnet-4-6
      input: 3.30
      output: 16.50
      cache_read: 0.33
      cache_write: 4.125
```

このブロックは 2 つのフィールドを受け付けます。

| フィールド | 必須 | 説明 |
| - | - | - |
| `multiplier` | いいえ | デフォルト `1`。メーターはリスト価格か上書きされた価格かに関わらず、すべてのメーター量にこれを乗算するため、`0.85` は価格の 85% を請求します。0 より大きく最大 10 である必要があり、1 より上の値は [マークアップ](#mark-prices-up) です。 |
| `overrides` | いいえ | 100 万トークンあたりの USD で表した `{upstream, model, input, output, cache_read, cache_write_5m, cache_write_1h}` の行。各レートは 0 より大きく 10000 以下である必要があります。 |

各 `overrides` 行には 5 つのレートすべてが必要です。ただし、従来の `cache_write` は、設定されていない方のキャッシュ書き込みレートを補完します。v2.1.334 より前では、2 つのキャッシュ書き込みキーの代わりに `cache_write` を使用してください。

Haiku 5.5 の[長いプロンプトのレート](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#long-prompt-rates)を設定するには、その行に `long_prompt` ブロックを追加し、`above_prompt_tokens: 100000`、`input`、`output`、`cache_read`、`cache_write_5m`、`cache_write_1h` を含めます。v2.1.334 以降が必要です。

#### メーターが上書き行を照合する仕組み

上書き行は、1 つのアップストリーム上の 1 つのモデルについて定価を置き換えます。`upstream` フィールドには [`upstreams[].name`](#upstreams) の値を設定します。リージョンごとのレートを使うには、各リージョンに独自の名前付きアップストリームを用意し、アップストリームごとに 1 行を設定します。

`model` フィールドには、次のいずれかを記述します。

* **組み込み ID**（`claude-sonnet-4-6` など）: メーターがそのモデルとして価格付けする、日付付きの形式、Amazon Bedrock のリージョン形式、Google Cloud の Agent Platform 形式のすべてを対象とします
* **その他の文字列**（エイリアスや inference-profile ARN など）: クライアントが送信した ID、またはアップストリームに送信された文字列と、大文字と小文字を区別せずに照合します

1 つのアップストリームに対して同じモデルを指定する 2 つの行があると、起動に失敗します。これには、`claude-sonnet-4-6` と `us.anthropic.claude-sonnet-4-6` のように、1 つの組み込みモデルを 2 通りの表記で指定した場合も含まれます。

他の行が重複する場合、メーターは次の順序で最も具体的な行を選びます。

1. `model` がアップストリームに送信された文字列と完全に一致する行
2. クライアントが送信した ID と完全に一致する行
3. 組み込みモデルを指定する行

行のレートは、より高い [fast mode](https://code.claude.com/docs/ja/fast-mode.md#understand-the-cost-tradeoff) のレートも置き換えるため、fast と標準のリクエストは同じレートで計測されます。Web 検索リクエストは \$0.01 の定価に乗数を掛けた金額のままです。

#### 価格をマークアップする

社内のチャージバックレートなど、プロバイダーの請求額より多く計測するには、`multiplier` を 1 より大きく 10 以下の値に設定します。すべてのゲートウェイレプリカで Claude Code v2.1.271 以降が必要です。

この例では、すべてのリクエストを価格の 120% で計測します。

```yaml theme={null}
pricing:
  multiplier: 1.2
```

[`admin:`](#admin) ブロックがある場合、マークアップは支出上限にも適用されます。メーターは価格の 120% をカウントするため、開発者はより早く上限に達します。

ゲートウェイが[サインイン済みのクライアントにもレートを送信する](#send-the-rates-to-signed-in-clients)場合、開発者がマークアップを確認するには Claude Code v2.1.271 以降が必要です。

#### サインイン済みクライアントにレートを送信する

ゲートウェイサーバーが v2.1.268 以降の場合、ゲートウェイは `pricing` の料金を、提供する [`managed`](#managed) ポリシーにも [`modelPricing`](https://code.claude.com/docs/ja/settings-reference#modelpricing) 管理設定として含めます。

その後、ポリシーに一致した開発者には、`/usage`、ステータスライン、OpenTelemetry で `pricing` の料金が表示されます。どのポリシーにも一致しない開発者は管理設定を受け取らないため、その数値は定価のままです。クライアントは Claude Code v2.1.242 以降でこの設定を適用します。

* ゲートウェイが追加するもの：ポリシーの `cli` ブロックが既に `modelPricing` を設定していない限り、ゲートウェイは `multiplier` と、クライアントがリクエストできるすべてのモデル ID について、その ID を処理する最初の上流の上書き行を追加します。フェイルオーバー上流のみが請求するレートはゲートウェイに留まります。
* [`groups` リスト](#send-each-team-to-its-own-upstream) を持つアップストリーム: そのようなアップストリームがあるモデル ID を処理する最初のアップストリームである場合、ゲートウェイはその ID の行を追加しません。その場合、開発者にはその ID に対する Claude Code 独自の料金（Claude Code が ID を認識する場合はモデルの標準料金）に `multiplier` を掛けた値が表示されます。
* 1 つのポリシーをオプトアウトする：そのポリシーの `cli` ブロックで `modelPricing` を `{}` に設定すると、そのデベロッパーはリスト価格のままです。
* ポリシー独自のレートを保持する：`cli` ブロックが独自の `multiplier` または `overrides` で `modelPricing` を設定するポリシーは、その `modelPricing` 全体を保持し、ゲートウェイはそれに独自のレートを追加しません。

### `models`

`models` ブロックは、管理者が選定するオプションのモデルリストで、`/v1/models` で提供され、アップストリームごとのモデル ID の変換に使用されます。米国以外および [AWS GovCloud (US)](#aws-govcloud-us) の Amazon Bedrock リージョン、Amazon Bedrock のプロビジョンドスループット ARN、Microsoft Foundry のデプロイ名には必須です。

この例では、1 つのモデルを 3 つのアップストリーム上の ID にマッピングしています。

```yaml theme={null}
auto_include_builtin_models: true   # false: 以下のリストのみを公開
models:
  - id: claude-opus-4-8
    label: Claude Opus 4.8
    # description: これを表示するクライアントで表示されるオプションのテキスト
    upstream_model:
      anthropic: claude-opus-4-8
      bedrock: us.anthropic.claude-opus-4-8   # または推論プロファイル ARN
      foundry: your-opus-deployment-name
```

`upstream_model` の各キーは、設定された上流の `name` と一致する必要があります。デフォルトはプロバイダー名です。キーが上流と一致しない場合、ブート失敗を引き起こすため、使用しないプロバイダーの行は省略してください。

`auto_include_builtin_models: false` で開発者が `fable` エイリアスを使用できるようにするには、モデルリストに `claude-fable-5` エントリを追加します。これは、ゲートウェイにサインインした開発者に対して [エイリアス](https://code.claude.com/docs/ja/model-config.md#fable-alias-resolution) が解決される ID です。リストに Fable 5 のエントリがない場合、メッセージは `API Error: 400 model claude-fable-5 is not in the operator's model allowlist` で始まるエラーで失敗します。

#### Opus 5.6 または Sonnet 5.6 を提供する

Opus 5.6 または Sonnet 5.6 を提供するには、`auto_include_builtin_models` 設定がオンの場合でも、次の手順に従います。

1. ゲートウェイサーバーで Claude Code v2.1.354 以降を実行します。
2. `models` ブロックで、そのモデルを組み込み ID で、古い Opus または Sonnet のエントリよりも前に記載します。
3. [上流独自のリスト](#multiple-upstreams)または[ポリシー](#managed)の `availableModels` リストがそのモデルを除外している場合は、そのリストにモデルを追加します。

次の `gateway.yaml` の例では、Opus 5.6 を古い Opus よりも前に記載し、両方をそれぞれの Amazon Bedrock ID にマッピングしています。

```yaml theme={null}
models:
  - id: claude-opus-5-6
    upstream_model:
      bedrock: us.anthropic.claude-opus-5-6
  - id: claude-opus-4-8
    upstream_model:
      bedrock: us.anthropic.claude-opus-4-8
```

モデルを記載するまで、そのモデルへのリクエストは、モデルが `is not in the operator's model allowlist` であることを示す 400 エラーで失敗します。

#### ゲートウェイセッションのデフォルトモデル

`/login` を通じてゲートウェイにサインインした開発者は、[Claude Enterprise](https://code.claude.com/docs/ja/model-config.md#default-model-setting) プランと同様に Opus で開始します。Claude Code v2.1.352 以降では、デフォルトはゲートウェイが提供する最新の Opus になり、`sonnet` エイリアスは最新の Sonnet を使用します。v2.1.352 より前では、開発者は Opus 4.7 で開始します。

開発者が Claude Code を更新する前に、ポリシーとプロバイダーアカウントが、ゲートウェイが提供する最新の Opus と Sonnet を許可していることを確認するか、[他のバージョンを固定](#pin-opus-and-sonnet-versions-for-gateway-sessions)してください。そうしないと、リクエストが失敗する可能性があります。

ゲートウェイが提供するモデルによって、デフォルトが変わることがあります。

* **`models` ブロックに Opus を記載している場合**: 開発者は、Opus 4.7 以降のうち、組み込み ID で記載されている最新のものを使用します。新しいバージョンを先に記載してください。そうしないと、Claude Code がそれらをスキップする可能性があります。Sonnet にも、Sonnet 4.6 以降について同じルールが適用されます。
* **Opus を記載していない場合**: [`auto_include_builtin_models`](#models) 設定がオンであれば、ゲートウェイをアップグレードするにつれて、開発者はより新しいバージョンに移行できます。Opus 5.6 または Sonnet 5.6 を提供するには、[モデルを記載してください](#offer-a-later-opus-or-sonnet)。
* **ゲートウェイが Opus を提供していない場合**: 開発者は Sonnet で開始します。

[デフォルトモデル](https://code.claude.com/docs/ja/model-config.md#setting-your-model)、[ポリシー](#start-sessions-on-a-model-the-policy-allows)、または上流の [`models` リスト](#multiple-upstreams)によっても、開発者が使用するモデルが変わることがあります。

#### ゲートウェイセッションで Opus と Sonnet のバージョンを固定する

開発者を特定の Opus と Sonnet のバージョンに固定する場合、またはカスタム ID を使用する場合は、開発者の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `ANTHROPIC_DEFAULT_OPUS_MODEL` と `ANTHROPIC_DEFAULT_SONNET_MODEL` を設定します。

次の例では、開発者を Opus 4.7 と Sonnet 4.6 に固定します。

```json theme={null}
{
  "env": {
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-4-7",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-4-6"
  }
}
```

### `managed`

`managed` ブロックは、IdP グループまたはメールドメインをキーとするロールベースのアクセスポリシーを定義します。ポリシーは順番に評価され、デフォルトでは最初に一致したものが選択されて、`match: {}` のキャッチオールのベースにマージされます。2 つのロールポリシーに一致するユーザーには最初のポリシーのみが適用されるため、[一致するすべてのポリシーを適用](#apply-every-matching-policy)しない限り、2 番目のポリシーの拒否ルールは適用されません。

この例では、契約社員を 1 つのモデルに制限し、`WebFetch` と `WebSearch` を拒否しています。

```yaml theme={null}
managed:
  policies:
    # 特定のグループを先に記述します。
    - match: { groups: [eng-contractors] }
      cli:
        availableModels: [claude-sonnet-4-6]
        permissions: { deny: ["WebFetch", "WebSearch"] }
    # デフォルトのキャッチオールは最後に: 認証済みの全員に一致します。
    - match: {}
      cli:
        availableModels: [claude-opus-4-8, claude-sonnet-4-6, claude-haiku-4-5]
        # /model の Default オプションが各ポリシーの
        # リスト内で解決されるようにします。eng-contractors ポリシーは enforceAvailableModels を継承します。
        enforceAvailableModels: true
```

`match: {}` キャッチオール（慣例的に最後にリストされる）は基盤層として扱われます。他のすべてのポリシーは、設定しないキーをキャッチオールから継承するため、ロールごとのエントリは組織のデフォルトと異なる内容のみをリストすれば済みます。マージルールはキータイプに依存します：

* **許可リスト**：`availableModels` と `permissions.allow`。特定のポリシーのリストは基盤のリストを完全に置き換えます。
* **拒否リストとフック配列**: ベースとポリシーの和集合になります。
  * `permissions.deny` と `permissions.ask`
  * `disabledMcpjsonServers` と `deniedMcpServers`
  * `blockedMarketplaces` と `deniedModels`
  * `hooks` のイベントタイプ配列
* **レコード型キー**：`env`、`modelOverrides`、`skillOverrides`。これらは浅くマージされるため、ロールごとの `env` ブロックは設定するキーを上書きし、残りを基盤から継承します。
* **`sandbox`**: `match: {}` 以外のポリシーで `sandbox` ブロックを設定する場合は、キャッチオールの `sandbox` ブロックの残りの部分もそこにコピーしてください。設定したブロックがキャッチオールのブロックを置き換えるためです。

`availableModels` は `/v1/messages` でサーバー側でも強制されるため、拒否されたモデルはクライアントが送信する内容に関わらず `400` を返します。空のリストはすべてのモデルを拒否します。このチェックは、デベロッパーがモデルを選択する前にセッションが開始するモデルにも適用されるため、[ポリシーが許可するモデルでセッションを開始](#start-sessions-on-a-model-the-policy-allows) してください。

`model` の値が不正なリクエストは、ゲートウェイで `400` と次のいずれかのメッセージで失敗します。

* **`model is required`**: 値がないか空です。ゲートウェイ v2.1.228 以降が必要です。
* **`model must be a string`**: 値が文字列ではありません。ゲートウェイ v2.1.221 以降が必要です。

この表は、`match` ブロックの各形式がどのユーザーを選択するかを示しています。

| Matcher | 動作 |
| - | - |
| `match: {}` | 認証されたすべてのユーザーに一致します |
| `match: { groups: [a, b] }` | JWT の `groups` クレームにリストされたグループのいずれかが含まれている場合にマッチします。大文字小文字を区別します：グループは IdP の正確な大文字小文字と一致する必要があります。 |
| `match: { email_domain: example.com }` | JWT の `email` クレームの最後の `@` の後の部分に、大文字小文字を区別せずにマッチします。ポリシーごとに 1 つのドメインを受け入れます。 |
| `match: { groups: [a], email_domain: example.com }` | 両方の条件がマッチする必要があります |

認証されたユーザーがどのポリシーにもマッチしない場合、ゲートウェイのデフォルトが適用されます。これはカタログ内のすべてのモデルが利用でき、管理設定がないことを意味します。確実にデフォルトポリシーを適用したい場合は、最後に `match: {}` キャッチオールを追加してください。

組織全体の拒否ルールは `match: {}` ポリシーに記述してください。グループポリシーは、トークンにそのグループが含まれるユーザーにのみ一致するためです。

> [!NOTE]
>
> ゲートウェイは独自のユーザーディレクトリを保持しません。ユーザーの IdP トークンから各リクエストを認可し、トークンの `groups` クレームからグループメンバーシップを読み取り、それに対してポリシーを評価します。列挙するロスターはなく、事前作成するアカウントもなく、したがって SCIM エンドポイントもありません。SCIM が同期する先がないためです。
>
> ユーザーとグループは IdP で管理してください。
>
> ポリシーの編集とグループの変更では、開発者に反映されるまでの時間が異なります：
>
> * **ポリシーの内容**：ポリシーを編集して再デプロイすると、[次回起動時にのみ適用される変更](https://code.claude.com/docs/ja/server-managed-settings.md#fetch-and-caching-behavior) を除き、接続中の Claude Code クライアントに次回の管理設定のポーリング時（1 時間以内）に反映されます
> * **グループメンバーシップ**：ユーザーのグループを変更すると、次の [サイレント更新](#session) 時（`session.ttl_hours` 以内）に一致するポリシーが変わります。実行中の Claude Code セッションは、その更新から最大 1 時間後の次回の管理設定のポーリング時に、新しいポリシーの権限ルールを取得します。
>
> Claude Desktop は [独自のスケジュール](#when-a-policy-change-reaches-claude-desktop) に従います。

#### 一致するすべてのポリシーを適用する

ユーザーに一致するすべてのポリシーを、最初の `match: {}` ポリシーまで適用するには、`policies` と並べて `policy_mode: layered` を設定します。すべてのゲートウェイレプリカで Claude Code v2.1.316 以降が必要です。

この例には、`WebFetch` を失うグループと、Opus を得るグループが 1 つずつあります。

```yaml theme={null}
managed:
  policy_mode: layered
  policies:
    - match: { groups: [no-web] }
      cli:
        permissions: { deny: ["WebFetch"] }
    - match: { groups: [opus-users] }
      cli:
        availableModels: [opus, sonnet]
    - match: {}
      cli:
        availableModels: [sonnet]
        enforceAvailableModels: true
```

次の表は、`no-web` と `opus-users` の両方に属するユーザーが、デフォルトの `first_match` と `layered` のそれぞれで受け取る内容を示しています。

| 設定 | `first_match` | `layered` |
| - | - | - |
| `availableModels` | `sonnet` | `opus`, `sonnet` |
| `enforceAvailableModels` | `true` | `true` |
| `permissions.deny` | `WebFetch` | `WebFetch` |

`policy_mode: layered` を設定すると、ゲートウェイは一致する各ポリシーを、`policies` リストでその下にあるポリシーに、次のルールでマージします。

* **許可リスト、単一の値、`sandbox` などのブロック**：それぞれ、それを設定している一致ポリシーのうち最初に記述されたものから丸ごと取得されるため、2 つのグループの `availableModels` リストが合算されることはありません。
* **拒否リストとフック配列**：一致するすべてのポリシーにわたって合算されるため、2 つのグループに属するユーザーには両方のグループの拒否ルールが適用されます。
* **`env`、`modelOverrides`、`skillOverrides`**：エントリは名前ごとにマージされ、その名前を設定している一致ポリシーのうち最初に記述されたものの値が使用されます。
* **`managedMcpServers`**: ゲートウェイ v2.1.321 からは、サーバーが名前で合算されます。そのため、ゲートウェイをアップグレードすると、ユーザーはより多くのサーバーと、それらのサーバーの `headers` に含まれる認証情報を取得できるようになる場合があります。ポリシーの `cli` または `code` ブロックでこれを `{}` に設定すると、そのブロックは下にあるポリシーからサーバーを取得しません。
* **`managedMcpServers` 以外の `desktop` キー**: [ベースの `desktop` ブロックのルール](#how-a-role-policy-inherits-the-base-desktop-block)に従ってマージされます。

> [!WARNING]
>
> ポリシーが組み合わさることで、どのポリシー単独よりも緩いルールになる場合があります。たとえば、`match: {}` ポリシーで `sandbox.enabled: true` を設定し、あるグループのポリシーで `permissions.allow: ["Bash"]` を設定し、別のグループのポリシーで `sandbox.enabled: false` を設定したとします。両方のグループに属するユーザーには、サンドボックスがオフの状態で `Bash` が許可されます。この場合、`Bash` を許可するポリシーを最初に記述し、`match: {}` ポリシーの `sandbox` ブロック全体をそのポリシーにコピーしてください。

##### `policy_mode: layered` が拒否する設定

`layered` では、次のような一部の設定があるとゲートウェイは起動を拒否します。

* **`!` パターン**：いずれかのポリシー（`match: {}` ポリシーを含む）の `permissions.deny` または `permissions.ask` リスト内の `Read` ルールまたは `Edit` ルールにおける [`!` による否定](https://code.claude.com/docs/ja/permissions#special-characters-and-negation)
* **キャッチオール以外でのフックの制限**：`match: {}` 以外のポリシーにおける `disableAllHooks`、`allowedHttpHookUrls`、または `httpHookAllowedEnvVars`

#### ポリシーが許可するモデルでセッションを開始する

`availableModels` に Claude Code のデフォルトモデルが含まれていない場合、デベロッパーが `/model` などでリストにあるモデルを選択するまで、リクエストが `400` で失敗することがあります。

これを解決するには、同じ `cli` ブロックで [`enforceAvailableModels: true`](https://code.claude.com/docs/ja/model-config#enforce-the-allowlist-for-the-default-model) を設定し、リストに含まれるエントリの種類を確認します：

* **`sonnet` などのエイリアス、または `claude-sonnet-4-6` などの組み込み ID**：セッションはそれらのモデルのいずれかで開始し、`/model` の Default オプションはそのモデルに解決されます
* **`best`**：ゲートウェイは `best` をモデルに対応付けないため、`opus` に置き換えてください
* **リストにエイリアスも組み込み ID もない場合**：セッションは引き続き組み込みのデフォルトで開始する可能性があるため、そのポリシーの `cli` ブロックで [`model`](https://code.claude.com/docs/ja/model-config#control-the-model-users-run-on) もリスト内の ID のいずれかに設定してください

このポリシーは [`models`](#models) で定義された 1 つのカスタム ID をリストし、その ID でセッションを開始します：

```yaml theme={null}
managed:
  policies:
    - match: { groups: [restricted-projects] }
      cli:
        availableModels: [restricted-claude-opus-4-8]
        enforceAvailableModels: true
        model: restricted-claude-opus-4-8
        env:
          ANTHROPIC_DEFAULT_OPUS_MODEL: restricted-claude-opus-4-8   # opus と Default もこの ID に解決されます
```

#### ゲートウェイをブート時に停止させる matcher 値

ブート時に、ゲートウェイはすべてのポリシーの `match` ブロックと [`admin_groups`](#admin) リストをチェックします。以下の値のいずれかがあると、ゲートウェイはそのフィールドを示すエラーで停止します：

* 空の `groups` リスト
* `groups` または `admin_groups` の空のエントリ
* 空の `email_domain`
* `@`、空白、またはコンマを含む `email_domain`。ゲートウェイはこのチェックの前に値をトリミングし、先頭の `@` を 1 つ削除します。`example.com` のように、ドメインのみを 1 つ記述してください。

v2.1.232 より前は、ゲートウェイはこれらの値があっても起動していました。その場合、空の `email_domain` を持ち `groups` リストを持たないポリシーは認証されたすべてのユーザーに一致し、空の `admin_groups` エントリは管理者アクセス権を付与する可能性がありました。

#### `cli` と `code` のどちらを選ぶか

> [!WARNING]
>
> ポリシーで `code` キーを使用する場合、次のいずれかによってゲートウェイが起動しなくなります。
>
> * **ゲートウェイのバージョン**: `code` には、ゲートウェイサーバー上の Claude Code v2.1.296 以降が必要です。それより前のゲートウェイは、このキーを見つけると起動を拒否します。キーを追加する前にすべてのレプリカをアップグレードし、以前のバージョンにロールバックする前に `code` を `cli` に戻してください。
> * **キーの混在**: `code` と `cli`（またはその以前の表記である `settings`）の両方を含むファイルは、起動時にゲートウェイを停止させます。1 回の編集で、すべてのブロックを 1 つのキーの下に置いてください。

`.env` ファイルの読み取りを拒否するルールなど、ポリシーの Claude Code の設定は、`cli` または `code` キーの下のブロックに記述します。`code` が推奨されるキーで、`cli` は従来のキーです。どちらのキーも同じ内容を受け付けます。キーによって、設定が適用される場所が決まります。

* **`cli`**: ターミナル、VS Code と JetBrains の拡張機能、Agent SDK。`cli` の下では、Claude Desktop の Code タブには [派生した設定](#claude-desktop-overlay) が適用されるため、`Read(./.env)` のようなスコープ付きルールはそこでのユーザーの操作を止めません。
* **`code`**: 同じ場所に加え、Claude Desktop の Code タブもカバーできます。

`cli` を使用するファイルは従来どおり動作し、[`desktop`](#claude-desktop-overlay) キーを持つポリシーで `cli` を検出したゲートウェイは、起動時に警告を出しますが起動は続行します。設定が Code タブにも適用されるように、`code` に切り替えてください。

切り替える前に、[Code タブで `code` 設定を適用する](#apply-code-settings-in-the-code-tab) をお読みください。設定がそこで適用されるには、ポリシーに `desktop` キーが必要で、ユーザーのマシンでのセットアップも必要です。また、Claude Desktop では Web 検索がオフになります。

次のポリシーは、拒否ルールを `code` の下に置き、空の `desktop` キーを持っています。

```yaml theme={null}
managed:
  policies:
    - match: {}
      code:
        permissions: { deny: ["Read(./.env)"] }
      desktop: {}
```

切り替える際は、ブロック名を変更するのと同じ編集で、`serve_to_desktop` の行をすべて削除してください。説明で `cli` ブロックに言及している箇所では、`code` ブロックを使用してください。

`serve_to_desktop: true` は、ポリシーの `cli` 設定を Code タブに提供するためのレガシーな方法です。Claude Desktop が [`bootstrapUrl`](#claude-desktop-overlay) を通じて接続する場合は効果がありません。ポリシーで `cli` を使用している間に、このキーを示す起動時の警告が表示された場合、それらの設定は Code タブに届いていません。

* **Code タブを対象にするには**：ユーザーのマシンが [Code タブで `code` の設定を適用する](#apply-code-settings-in-the-code-tab)の条件を満たしたら、`code` に切り替えます
* **`cli` のままにするには**：ポリシーで `cli` の横に `serve_to_desktop: false` を設定して、警告を抑制します

#### `cli` に何を入れるか

各 `code` または `cli` の値は、完全な Claude Code の `managed-settings.json` ドキュメントであり、MDM や `/etc/claude-code/managed-settings.json` でデプロイするものと同じスキーマを、ここでは YAML で表現したものです。CLI は配信されたドキュメントを、ユーザー設定やプロジェクト設定より上位の管理レベルで、サーバー管理設定の代わりに適用します。そのため、`policyHelper` や `wslInheritsWindowsSettings` など、[OS レベルのポリシーソースに限定された](https://code.claude.com/docs/ja/server-managed-settings.md#current-limitations) 設定は無視されます。

ゲートウェイはブート時に各ドキュメントを CLI の設定スキーマに対して検証するため、認識されないトップレベルキーがあるとブートが失敗し、違反するすべてのキーを示すエラーが表示されます。スキーマの意図的にオープンな部分は引き続き任意の値を受け入れます。新しいクライアントが、ゲートウェイのスキーマが認識しないエントリを認識する可能性があるためです。これらのオープンキーには `env`、`pluginConfigs`、`permissions` の下にネストされたキーが含まれます。

検証はゲートウェイのインストール済みバージョンにバンドルされたスキーマを使用するため、新しい Claude Code リリースで導入されたトップレベル設定キーを管理設定に入れるには、まずゲートウェイをアップグレードする必要があります。新しいポリシーはロールアウトする前に 1 つのクライアントでスモークテストしてください。

完全なキーリファレンスは [Claude Code 設定](https://code.claude.com/docs/ja/settings-reference.md#all-settings) にあります。オペレーターが最初に使うことの多いキー：

```yaml theme={null}
managed:
  policies:
    - match: {}
      cli:
        # モデルアクセス（/v1/messages でサーバー側でも適用）
        availableModels: [claude-opus-4-8, claude-sonnet-4-6, claude-haiku-4-5]
        enforceAvailableModels: true              # Default はリスト内で解決される

        # 権限ポリシー
        permissions:
          deny:
            - "WebFetch"
            - "Read(./.env)"
            - "Read(./secrets/**)"
          disableBypassPermissionsMode: disable   # --dangerously-skip-permissions をブロック
        allowManagedPermissionRulesOnly: true     # 適用されるユーザー/プロジェクトの権限ルールを制限

        # CLI プロセスに送られる環境変数。DISABLE_UPDATES は
        # バックグラウンド更新と手動更新をブロックし、DISABLE_AUTOUPDATER は
        # バックグラウンド更新のみを停止します。
        env:
          DISABLE_UPDATES: "1"                    # 独自の配布方法でバージョンを固定

        # 組織全体のフック。フックコマンドはゲートウェイではなく開発者のマシンで実行されるため、
        # パスはポリシー内のすべてのクライアント OS に存在する必要があります。
        hooks:
          PostToolUse:
            - matcher: "Edit|Write"
              hooks:
                - { type: command, command: /usr/local/bin/audit-edit.sh }
```

| キー | 強制元 | 効果 |
| - | - | - |
| `availableModels` | ゲートウェイ + CLI | モデル許可リスト。`/v1/messages` でもチェックされるため、パッチされたクライアントはバイパスできません。 |
| [`deniedModels`](https://code.claude.com/docs/ja/settings-reference#deniedmodels)、[`availableModelsMatch`](https://code.claude.com/docs/ja/settings-reference#availablemodelsmatch) | ゲートウェイ + CLI | `availableModels` では本来許可される [特定のモデルやバージョンをブロック](https://code.claude.com/docs/ja/model-config.md#block-specific-models-or-versions) します。ブロックされたモデルは `/v1/messages` で `400` により拒否され、`/v1/models` から除外されます。ゲートウェイ自体のチェックには、ゲートウェイサーバー上の Claude Code v2.1.299 以降が必要です。CLI のチェックにはクライアント上の v2.1.283 以降が必要で、それより前のクライアントは両方のキーを無視します。 |
| `permissions.allow` / `.deny` | CLI | ツールとコマンドのルール。[権限](https://code.claude.com/docs/ja/permissions.md)と [Bash ルールが一致しないもの](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits)を参照してください。 |
| `permissions.disableBypassPermissionsMode` | CLI | `disable` に設定すると、[`bypassPermissions`](https://code.claude.com/docs/ja/permission-modes#skip-all-checks-with-bypasspermissions-mode)（権限プロンプトをスキップするモード）と `--dangerously-skip-permissions` フラグをブロックします |
| `allowManagedPermissionRulesOnly` | CLI | `true` に設定すると、開発者の設定のうちどの[権限ルール](https://code.claude.com/docs/ja/settings-reference.md#allowmanagedpermissionrulesonly)を適用するかを制限します。 |
| `env` | CLI | CLI プロセスにマージされる環境変数。テレメトリ、自動更新、モデル名の上書きに使用します。 |
| `hooks` | CLI | 組織全体の [フック](https://code.claude.com/docs/ja/hooks.md) |
| `managedMcpServers` | CLI | デベロッパーが自分で追加するサーバーとともに [マッチするすべてのデベロッパーに提供される](https://code.claude.com/docs/ja/managed-mcp.md#provide-servers-through-managed-settings) リモート MCP サーバー（`http` と `sse` のみ）。[ポリシー内の MCP サーバー](#mcp-servers-in-a-policy) を参照してください。ゲートウェイサーバーとクライアントの両方で Claude Code v2.1.259 以降が必要です。以前のクライアントはキーを無視します。 |

これらの設定はネットワーク経由で届くため、CLI は次のような設定を適用する前に、各開発者にセキュリティ承認ダイアログを表示します。

* `hooks`
* プロキシやベース URL の変数など、開発者の承認が必要な `env` 変数と、ゲートウェイの[テレメトリ](#telemetry)設定が送り込む `OTEL_EXPORTER_OTLP_ENDPOINT` の値
* `apiKeyHelper` や `statusLine` などのシェル実行設定
* サンドボックスバイナリ設定 `sandbox.bwrapPath`、`sandbox.socatPath`、`sandbox.ripgrep`
* `sandbox.network.tlsTerminate` やプロキシポート設定など、トラフィックをインターセプトしたり、認証情報を注入したり、分離を弱めたりするサンドボックス設定。[セキュリティ承認ダイアログ](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs) にすべてがリストされています。

承認がどのくらい持続し、いつダイアログが再表示されるかについては [承認の記憶](https://code.claude.com/docs/ja/server-managed-settings.md#approval-memory) を参照してください。

Claude Code は、モデル選択の設定や数値の上限など、配信された一部の `env` 変数を、開発者に承認ダイアログを表示せずに適用します。配信されたその他の変数は開発者の承認を必要とする場合があり、空でないプロキシ、ベース URL、または `OTEL_EXPORTER_OTLP_ENDPOINT` の値は常に承認が必要です。配信された変数に承認が必要な場合、ダイアログにその変数名が表示されます。詳細は[環境変数と承認ダイアログ](https://code.claude.com/docs/ja/server-managed-settings.md#environment-variables-and-the-approval-dialog)を参照してください。配信された値によって承認が必要かどうかが決まる 4 つのプライバシー切り替えについても記載されています。

`claude -p`、Agent SDK セッション、Claude Desktop の Code タブのセッションなどの[非インタラクティブ実行](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)では、ダイアログを表示できません。その実行に限りプッシュされた設定を適用し、承認済みとして記録しないため、開発者の次のインタラクティブセッションでは引き続きダイアログが表示されます。

デベロッパーが拒否した場合、Claude Code はポリシーを適用せずにそのセッションを終了します。そのため、新しいフックやダイアログが表示される env 変数を広範なポリシーにプッシュすると、マッチするすべてのデベロッパーのインタラクティブセッションでダイアログが表示されます。実行中のインタラクティブセッションでは次の 1 時間ごとのポーリング時に表示され、それ以外の場合はデベロッパーの次のインタラクティブ起動時に表示されます。

`cli` キーは以前のリリースでは `settings` という名前で、ゲートウェイは引き続きその表記をエイリアスとして受け付けます。新しいデプロイでは [`code`](#choose-cli-or-code) を使用してください。

#### デプロイ前にポリシーをテストする

CI で、またはデプロイ前に設定ファイルとそのポリシーをチェックするには、`--check config` を使用します。これには Claude Code v2.1.334 以降が必要です。

```bash theme={null}
claude gateway --config gateway.yaml --check config
```

ファイルが参照する各 `${VAR}` を設定し、各 `${file:/path}` のファイルを用意してください。チェックはデータベースなしで実行されます。

#### ターミナルセッションのコンテキストウィンドウ

`/login` でサインインしたターミナルセッションでは、Opus 4.7 以降、Sonnet 5 以降、Haiku 5.5、Fable モデルで 1M のコンテキストウィンドウが使用されます。デフォルトでは、セッションは[モデル向けに調整された自動圧縮ウィンドウ](https://code.claude.com/docs/ja/model-config.md#compaction-near-400k-on-a-1m-model)の付近で圧縮され、これらのモデルでは 400K トークンです。v2.1.334 より前のバージョンを実行しているマシンでこれらのデフォルトを得るには、開発者に更新してもらってください。

* **v2.1.334 より前**: 1M ウィンドウのセッションは約 967K トークンで圧縮されていました
* **v2.1.287 より前**: Claude Code は、モデル ID が `[1m]` で終わっている場合を除き、Opus と Fable のモデルを 200K ウィンドウを持つものとして扱っていました

これらのセッションでウィンドウ全体を維持するには、[組織向けの `modelSettings` エントリ](https://code.claude.com/docs/ja/model-config#compaction-near-400k-on-a-1m-model) をポリシーの `cli` ブロックに記述してください。

代わりにターミナルセッションを 200K の境界で圧縮させるには、ポリシーの `env` で [自動圧縮ウィンドウ](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window) を設定します：

```yaml theme={null}
managed:
  policies:
    - match: {}
      cli:
        env:
          CLAUDE_CODE_AUTO_COMPACT_WINDOW: "200000"
```

Claude Code は、デベロッパーに承認ダイアログを表示せずにこの変数を適用します。この変数は、`[1m]` で終わるモデル ID を含むすべてのモデルに適用されます。

代わりに 1M コンテキストをオフにするには、同じ `env` ブロックで [`CLAUDE_CODE_DISABLE_1M_CONTEXT: "1"`](https://code.claude.com/docs/ja/model-config#extended-context) を設定します。すると Claude Code はすべてのモデルのウィンドウを 200K として扱います。インタラクティブセッションでは、この変数が有効になる前に、各デベロッパーが [承認ダイアログ](#what-goes-in-cli) でこれを承認します。

> [!NOTE]
>
> Claude Code は、コンテキストウィンドウのサイズを決めるためにエイリアスの `upstream_model` を読み取りません。Claude Code が認識しない `models` 内のエイリアスに、そのモデルのウィンドウを与えるには、[ゲートウェイまたはカスタムモデル ID のウィンドウを修正する](https://code.claude.com/docs/ja/model-config.md#correct-the-window-for-a-gateway-or-custom-model-id) を参照してください。

#### 1 時間のプロンプトキャッシュ

デフォルトの 5 分の代わりに 1 時間の [プロンプトキャッシュ TTL](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime) をリクエストするには、ポリシーの既存の [`code`、`cli`、または `settings` ブロック](#choose-cli-or-code) にこれらのキーを追加し、ゲートウェイを再起動します。これらのキーには、ゲートウェイサーバーとクライアントの両方で Claude Code v2.1.242 以降が必要です。

`promptCacheTtl` はメインの会話をカバーします。`subagentPromptCacheTtl` はオプションで、サブエージェント、ワークフロー、バックグラウンドリクエストをカバーします。次の例では、`cli` をキーとする `match: {}` ポリシーに両方を追加しています。

```yaml theme={null}
managed:
  policies:
    - match: {}
      cli:
        promptCacheTtl: 1h
        subagentPromptCacheTtl: 1h
```

> [!WARNING]
>
> アップストリームが、ゲートウェイが提供するすべてのモデルで 1 時間の TTL を提供している場合にのみ、これらのキーを設定してください。アップストリームが TTL を拒否した場合、リクエストは失敗し、ゲートウェイも Claude Code も 5 分の TTL で再試行しません。Amazon Bedrock については、[サポートされているモデル、リージョン、制限](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html#prompt-caching-models) を確認してください。

`promptCacheTtl` を確認するには、ポリシーが一致するユーザーとしてゲートウェイにサインインし、[キャッシュ書き込みに使用された TTL を確認](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself) します。`--model` を渡して、ゲートウェイが提供する各モデルについて確認を繰り返してください。

1 時間のキャッシュ書き込みは、5 分の書き込みより [コストが高く](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime) なります。[支出上限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#how-requests-are-priced) でその高い料金をカウントするには、ゲートウェイサーバーに v2.1.286 以降が必要です。

#### ポリシー内の MCP サーバー

ポリシーがマッチする Claude Code クライアントに MCP サーバーを提供するには、そのポリシーの `cli` ブロックで [`managedMcpServers`](https://code.claude.com/docs/ja/managed-mcp#provide-servers-through-managed-settings) を設定します。ゲートウェイサーバーとクライアントの両方で Claude Code v2.1.259 以降が必要です。

ゲートウェイはブート時に [Claude Code がクライアントで適用するのと同じルール](https://code.claude.com/docs/ja/managed-mcp.md#what-an-entry-can-contain) で各エントリをチェックし、エントリがチェックに失敗した場合は起動を拒否してそのエントリを示します。

`gateway.yaml` に `${VAR}` 参照を記述した場合、ゲートウェイはエントリチェックを実行する前に、ブート時に [シークレット展開](#secret-expansion) を通じて自身の環境から解決します。そのため、マッチするすべてのクライアントはリテラル値を受け取り、それを読むことができます。[提供されるサーバーのヘッダーに関するガイダンス](https://code.claude.com/docs/ja/managed-mcp.md#provide-servers-through-managed-settings) は展開後の値に適用されます。

#### Claude Desktop オーバーレイ

組織が [Claude Desktop](https://code.claude.com/docs/ja/desktop.md) もデプロイしている場合、同じゲートウェイが両方のクライアントに対応します。Claude Desktop の [管理設定](https://claude.com/docs/third-party/claude-desktop/configuration) の `bootstrapUrl` を `<listen.public_url>/user/bootstrap` に向けてください。Claude Desktop はその URL から OAuth 発行者を導出し、このゲートウェイに対して同じデバイスコードサインインを実行し、レスポンスから設定を取得します。

> [!NOTE]
>
> ゲートウェイサーバー上の Claude Code v2.1.203 以降と、明示的なオプトインが必要です：ユーザーにマッチするポリシーが `desktop` キーを持たない限り、`/user/bootstrap` は 404 を返します。空の `desktop: {}` でポリシーをオプトインでき、`match: {}` 基盤層の `desktop` キーはそれを継承するすべてのポリシーをオプトインします。監査ログは各リクエストを `desktop_bootstrap.serve` または `desktop_bootstrap.denied` として記録します。

##### ゲートウェイが Claude Desktop 用に導出する設定

ゲートウェイは、ブートストラップレスポンスの大部分を、一致したポリシーの `cli` または `code` ブロックと、トップレベルのゲートウェイ設定から導出します。

* モデルリスト。`availableModels` から導出されます。このリストには、ポリシーが [`deniedModels` または `availableModelsMatch: exact`](#what-goes-in-cli) でブロックしたモデルは含まれません。このフィルターには、ゲートウェイサーバー上の Claude Code v2.1.299 以降が必要です。各モデルの 1M コンテキストオプションについては [Claude Desktop の拡張コンテキスト](#extended-context-in-claude-desktop) で説明しています
* ツール名のみの `permissions.deny` エントリからの無効化されたツール。ポリシーの `desktop` ブロックで `disabledBuiltinTools` を設定した場合、ゲートウェイは指定した値と導出されたリストの和集合を提供します。そのため、この方法でさらにツールを無効化できますが、`permissions.deny` で無効化したツールを再度有効化することはできません
* `sandbox.network.allowedDomains` から導出される送信許可リスト。ポリシーの `desktop` ブロックで `coworkEgressAllowedHosts` を設定すると、ゲートウェイは導出リストの代わりにその値を使用します。ゲートウェイが提供する許可リストに `*` が含まれ、かつゲートウェイが Claude Desktop の [`allowedWorkspaceFolders`](https://claude.com/docs/third-party/claude-desktop/code#applied-as-managed-policy) も提供していない場合、Claude Desktop は Code タブで [Bash サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)をオンにしません
* ゲートウェイ自体を指す OTLP エンドポイントと、サインインしたユーザーのアイデンティティ属性。ゲートウェイはそのエンドポイントで受け取ったエクスポートを `forward_to` の宛先にリレーします。[`telemetry.forward_to`](#telemetry) と `listen.public_url` の両方を設定した場合に、エンドポイントと属性が含まれます。

  Claude Desktop はすべてのシグナルを 1 つのエンコーディングでエクスポートします：`http/protobuf`、またはポリシーの `env` で `OTEL_EXPORTER_OTLP_PROTOCOL` またはそのシグナルごとのバリアントのいずれかを `http/json` に設定した場合は `http/json` です。ゲートウェイサーバー上の Claude Code v2.1.261 より前では、レスポンスは常に `http/json` を設定していたため、protobuf のみを受け入れるコレクターは Claude Desktop のエクスポートを拒否していました

ポリシーの `desktop` ブロックで `disabledBuiltinTools`、`coworkEgressAllowedHosts`、または Claude Desktop 独自の `managedMcpServers` 設定を設定するには、ゲートウェイサーバー上の Claude Code v2.1.232 以降が必要です。Claude Desktop の `managedMcpServers` はオブジェクトではなく配列値を取ります。

ゲートウェイは、`hooks` や `Bash(npm *)` のようなスコープ付き権限ルールなど、Claude Desktop に相当するものがないキーをブートストラップレスポンスから省略します。

##### Code タブで `code` 設定を適用する

[一部のプロバイダーとモデルの変数](https://code.claude.com/docs/ja/desktop.md#managed-settings) を除き、ポリシーが [`code`](#choose-cli-or-code) キーの下に持つ Claude Code の設定は、次のすべてが満たされる場合に Claude Desktop の Code タブで適用されます。

1. ポリシーに `desktop` キーもあること。空の `desktop: {}` も該当します
2. Claude Desktop のバージョンが 2.9939.2 以降であること
3. セッションを実行するマシンの Claude Code 管理設定が[このゲートウェイを指定している](#client-side-managed-settings)こと。SSH 経由の場合、そのマシンはリモートホストです。
4. そのマシンがプライベートネットワーク上で HTTPS 経由でゲートウェイに到達できること

`cli` を `code` に名前変更する前に、それらのマシンに [クライアント側の管理設定](#client-side-managed-settings) をデプロイしてください。最初の 2 つの条件が成り立ち、最後の 2 つのいずれかが成り立たない場合、ポリシーに一致するユーザーには次のいずれかの結果になります。

* **HTTPS 経由で、Claude Desktop に Claude Code v2.1.296 以降がバンドルされている場合**: Code タブは開始されず、ユーザーのプロンプトへの応答でその理由が示されます
* **HTTPS 経由で、Claude Desktop にそれより前のバージョンがバンドルされている場合**: Code タブは `code` 設定なしで開始され、セッション内ではそのことは何も示されません
* **プレーン HTTP 経由の場合**: Claude Desktop にどのバージョンがバンドルされていても、Code タブは `code` 設定なしで開始されます

ゲートウェイの前段にあるプロキシが `/managed/settings` に独自の 404 で応答する場合も、4 つの条件をすべて満たすマシンであっても、Code タブは `code` 設定なしで開始されます。

`desktop` キーを持つポリシーで、設定を含む `code` ブロックがあると、Cowork、Chat、Code タブで WebSearch ツールがオフになります。MCP サーバーについては、[`managedMcpServers` が適用される場所](https://code.claude.com/docs/ja/managed-mcp#where-managedmcpservers-applies) を参照してください。

##### Claude Desktop の設定を直接指定する

Claude Desktop の設定を直接指定するには、`cli` と並べてオプションの `desktop` ブロックを追加します。Claude Desktop の [管理設定リファレンス](https://claude.com/docs/third-party/claude-desktop/configuration) にある設定をフラットなキー名で記述してください。`bootstrapUrl` など、Claude Desktop が MDM またはローカルファイルからのみ読み取るキーは省略してください。ゲートウェイはブート時にそれらを拒否します。

この例では、`eng-contractors` グループに対して、その `cli` 設定と並べて 3 つの Claude Desktop キーを設定します：

```yaml theme={null}
managed:
  policies:
    - match: { groups: [eng-contractors] }
      cli:
        availableModels: [claude-sonnet-4-6]
        enforceAvailableModels: true
      desktop:
        isLocalDevMcpEnabled: false
        disableAutoUpdates: true
        banner: { enabled: true, text: "Contractor build: internal use only" }
```

##### ゲートウェイがブート時に拒否するもの

`desktop` ブロックに次のものが含まれていると、ゲートウェイは起動時に失敗します：

* 空の値など、Claude Desktop が拒否するか暗黙的に破棄する値を持つ認識済みのキー。
* ゲートウェイ自身が計算するキー：推論接続、モデルリスト、OTLP リレー。これらは [`upstreams`](#upstreams)、[`models`](#models)、[`telemetry`](#telemetry) セクションの `forward_to` で設定してください。
* 現行キーの従来のエイリアス。
* v2.1.300 以降では、セルフホスト型セッションホスト用のキーなど、名前が `selfHosted` で始まるすべてのキー。ゲートウェイを v2.1.300 以降にアップグレードする前に、これらのキーを削除してください。

v2.1.232 より前では、ゲートウェイは `chatTabEnabled` や `disableAutoUpdates` など 11 個の機能ゲートキーの固定リストを受け入れ、その他のすべてのキーをブート時に拒否していました。v2.1.227 より前では、ゲートウェイは `chatTabEnabled` と `chatAdvancedFileAnalysisEnabled` もブート時に拒否していました。

##### ゲートウェイが認識しないキー

Claude Code v2.1.295 以降を実行しているゲートウェイでは、新しい Claude Desktop リリースのほとんどのキーはゲートウェイのアップグレードを必要としません。v2.1.321 以降では、既知のキー内のほとんどの新しいサブキーも同様です。

一部のキーと値は、次のように引き続き起動時に失敗します：

* 既知のキーの固定値リストにおける新しい選択肢。
* `disableAutoUpdates` に対する `disable_auto_updates` など、`desktop` ブロックで設定できるキーのタイプミスと思われるもの。エラーで名前が提案されます。

いずれの場合も、その名前または値が新しい Claude Desktop リリースで実在するものであれば、[ゲートウェイを最新リリースにアップグレード](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#upgrades)してください。そうでなければ、修正または削除してください。デプロイ前に確認するには、[ポリシーをテスト](#test-a-policy-before-deployment)してください。

##### より新しいゲートウェイまたは Claude Desktop のバージョンが必要なキー

以下の `desktop` のキーと値には、ゲートウェイサーバーで最低限の Claude Code バージョンが必要です。

| ゲートウェイサーバー | キーと値 |
| - | - |
| v2.1.260 以降 | `userPluginMarketplacesEnabled` と `userPluginUploadsEnabled` |
| v2.1.281 以降 | `blockReadsOutsideWorkingDirectories`、`disableBypassPermissionsMode`、`configRecheckIntervalMinutes`、`sshClientPath`、`microsoftAuthBroker` の `required` 値、Microsoft 365 の `managedMcpServers` エントリの `continuousAccessEvaluation` フィールド |
| v2.1.293 以降 | [`sshTransport`](https://claude.com/docs/third-party/claude-desktop/configuration#sshtransport) |

Claude Desktop の[管理設定リファレンス](https://claude.com/docs/third-party/claude-desktop/configuration)には、各キーを最初に読み取るリリースが記載されています。次のような設定に依存する前に、メンバーのマシンの Claude Desktop を更新してください。

* **`userPluginMarketplacesEnabled` と `userPluginUploadsEnabled`**: Claude Desktop 1.37937.0 以降が必要です
* **`microsoftAuthBroker: required`**: `required` 値より前のリリースはこれを `disabled` として読み取るため、すべてのメンバーの Claude Desktop がこれをサポートしてから設定してください
* **`orgPluginSettings`**: 1.15200.0 より前のリリースは、ゲートウェイが提供する配列形式を無視し、プラグインのツールポリシーを強制しません

##### ロールポリシーが基盤の `desktop` ブロックを継承する仕組み

ゲートウェイは、ポリシーの `cli` ブロックを基盤から補完するのと同じ方法で、ポリシーの `desktop` ブロックが設定していないキーを `match: {}` キャッチオールの `desktop` ブロックから補完します。基盤とロールポリシーの両方で `disabledBuiltinTools` または `builtinToolPolicy` を設定した場合、ゲートウェイは基盤の制限を維持します：

* `disabledBuiltinTools`：ゲートウェイは基盤のリストとポリシーのリストの和集合を使用します
* `builtinToolPolicy`：基盤でツールを `allow` 以外の値に設定した場合、ロールポリシーで同じツールに `allow` を設定しても、ゲートウェイはその値を維持します

その他のすべてのキーについては、ロールポリシーで設定した場合、ゲートウェイはロールポリシーの値を使用します。ゲートウェイは配列や `banner` などのネストされたオブジェクトを丸ごと置き換えるため、ロールポリシーで `banner.text` を設定すると、ゲートウェイはベースの `banner.backgroundColor` の値を除外します。`policy_mode: layered` の下では、`managedMcpServers` キーは[独自のマージルール](#apply-every-matching-policy)に従います。

##### ポリシーの変更が Claude Desktop に届くタイミング

変更したポリシーでゲートウェイを再デプロイした後、Claude Desktop はほとんどの設定を次回の起動時にのみ適用します：

* **閉じている場合**：Claude Desktop は起動時にブートストラップレスポンスを取得するため、変更は次回の起動から適用されます
* **開いている場合**：Claude Desktop はデフォルトで 10 分ごとにレスポンスの変更を確認し、一部の設定は再起動なしで適用します。[`skillCreationEnabled`](https://claude.com/docs/third-party/claude-desktop/configuration#skillcreationenabled) などのその他の設定については、ユーザーのサイドバーに **Relaunch Claude Desktop** カードが表示され、アプリを再起動するまで以前の設定が維持されます。デフォルトでは 24 時間後に、Claude Desktop は再起動ダイアログを表示し、2 分間操作がないと自動的に再起動します

24 時間を短縮するには、ポリシーの `desktop` ブロックで [`relaunchEnforcementHours`](https://claude.com/docs/third-party/claude-desktop/configuration#relaunchenforcementhours) を設定します。ゲートウェイサーバー上の Claude Code v2.1.260 以降と、メンバーのマシン上の Claude Desktop 1.40609.0 以降が必要です。`0` にすると、Claude Desktop が変更を検出するとすぐにダイアログが表示されます。

#### Claude Desktop の拡張コンテキスト

ゲートウェイから [Claude Desktop](#claude-desktop-overlay) に提供している場合、そのモデルピッカーは、1M のコンテキストウィンドウで実行できるリスト内の各モデルについて 1M コンテキストオプションを提供します。これには Claude Opus 4.6 以降、Claude Sonnet 4.6 以降、および Fable モデルが含まれます。このオプションはモデルの `[1m]` バリアントであり、[拡張コンテキスト](https://code.claude.com/docs/ja/model-config.md#extended-context) で説明されています。ゲートウェイサーバー上の Claude Code v2.1.284 以降が必要です。

次の場合、[`models`](#models) エントリには 1M オプションが表示されません：

* エントリを処理できる上流が、1M をサポートしないモデルにエントリをマッピングしている場合。ゲートウェイがフェイルオーバー時にのみ到達する上流も含みます
* `id` も `upstream_model` の値も Claude モデルを指定していない場合。例えば、アプリケーション推論プロファイル ARN にルーティングされるカスタムエイリアスなど

ピッカーに表示される内容を変更するには、次のいずれかを使用します：

* **1M オプションのみを表示する**: ポリシーの `desktop` ブロックで [`modelPrefer1mContext`](https://claude.com/docs/third-party/claude-desktop/configuration#modelprefer1mcontext) を `true` に設定します。メンバーのマシンに Claude Desktop 2.31226.0 以降が必要です。
* **オプションを手動で提供する**：ゲートウェイサーバーが v2.1.284 より古いバージョンを実行している場合や、エントリが Claude モデルを指定していない場合に使用します。`models` にモデルを 2 回リストします。1 回はプレーンな ID で、もう 1 回は `[1m]` を付加して、どちらも同じ `upstream_model` マップを指定します。Claude Desktop はこのペアを 1M オプション付きの 1 つのモデルとして表示します。ゲートウェイは `[1m]` エントリをチェックせずに提供するため、上流が 1M で処理するモデルに対してのみ追加してください。

この例では、アプリケーション推論プロファイルにルーティングされるカスタムエイリアスとその `[1m]` バリアントを記載し、`modelPrefer1mContext` を設定しています。

```yaml theme={null}
models:
  - id: corp-sonnet
    upstream_model:
      bedrock: arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/sonnet-5-prod
  - id: corp-sonnet[1m]
    upstream_model:
      bedrock: arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/sonnet-5-prod

managed:
  policies:
    - match: {}
      desktop:
        modelPrefer1mContext: true
```

##### 1M オプションを削除する

ピッカーからオプションを削除するには、ポリシーの `cli` キーの下の `env` ブロックで `CLAUDE_CODE_DISABLE_1M_CONTEXT: "1"` を設定します。`id` が `[1m]` で終わるエントリもリストしていた場合、ゲートウェイは引き続きそれを提供するため、そのエントリも削除してください。

この変数は、ポリシーがマッチするデベロッパーのターミナルセッションにも届きます。そこで何が変わるかについては、[拡張コンテキスト](https://code.claude.com/docs/ja/model-config.md#extended-context) を参照してください。

#### Claude Code 以外のほとんどのプログラムを拒否する

ゲートウェイで Claude Code 以外のほとんどのプログラムを拒否するには、`policies` と同じ階層に `require_loaded_settings: true` を設定します。これにより、ゲートウェイは、Claude Code が管理設定を読み込んだ後に送信するヘッダーを含まないモデルリクエストに対して `403` を返します。Claude Code の設定を含むポリシーが少なくとも 1 つと、すべてのゲートウェイレプリカでの Claude Code v2.1.340 以降が必要です。

ヘッダーをコピーするプログラムは通過できます。ゲートウェイがチェックするのは、Claude Code の設定を含むポリシーに一致するデベロッパーのみです。より多くのデベロッパーをチェックするためにポリシーを追加する場合は、デベロッパーの [MDM または `managed-settings.json` ポリシー](https://code.claude.com/docs/ja/managed-settings#where-each-mechanism-stores-the-policy)から、必要な拒否ルール、フック、その他の設定をそのポリシーにコピーしてください。ゲートウェイが設定を配信する場合、Claude Code はデフォルトで[それらのソースのほとんどのキーを無視します](#precedence-with-other-managed-sources)。

デベロッパーの作業を妨げないように、この設定をオンにする前に次の手順を順番に完了してください。

1. デベロッパーに Claude Code を v2.1.340 以降に更新してもらいます。
2. デベロッパーに Claude Desktop を v18.57950.0 以降に更新してもらい、[その設定をこのゲートウェイから提供します](#claude-desktop-overlay)。
3. Claude Code の設定を含む各ポリシーの `env` に `CLAUDE_CODE_GATEWAY_HINT_HEADERS: "1"` を追加します。その後、開いているセッションがそれを読み込むまで 1 時間待ちます。v2.1.340 より前の Claude Code を使用しているデベロッパーには、この変数を承認するよう求めるプロンプトが表示され、拒否すると Claude Code は終了します。
4. `claude plugin eval` が動作しなくなることをデベロッパーに伝えます。

#### 他の管理ソースとの優先順位

[ゲートウェイのサインイン](https://code.claude.com/docs/ja/claude-apps-gateway#ci-pipelines-and-remote-machines)を使用する Claude Code セッションは、非対話型の `claude -p` の実行や Agent SDK セッションを含め、ゲートウェイのポリシーを受け取ります。起動時にゲートウェイに到達できない場合、サインイン済みのセッションはエラーで終了します。

デバイスに MDM で配信されたポリシーやローカルの `managed-settings.json` もある場合、ゲートウェイから配信された設定が最優先されます。ゲートウェイが設定を配信すると、Claude Code はデフォルトでそれらのローカルソースのほとんどのキーを無視します。

その他の各ソースには、それぞれ独自のルールがあります。

* **MDM ポリシーまたは `managed-settings.json`**: [ローカルソースが適用される場合](https://code.claude.com/docs/ja/managed-settings.md#precedence-within-the-managed-tier)と、サンドボックスのロックキー、`forceRemoteSettingsRefresh`、`env` など、[Claude Code がすべての管理ソースから読み取るキー](https://code.claude.com/docs/ja/managed-settings.md#keys-read-from-every-admin-source)を参照してください
* **MDM プロファイルまたは管理設定ファイル内の [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper)**: ゲートウェイが設定を配信しない場合にのみ実行されます
* **[Claude Desktop](https://code.claude.com/docs/ja/desktop.md) などの埋め込みホスト**: ホストは SDK の `managedSettings` オプションでポリシーを提供できます。[Claude Code がそれを適用する場合](https://code.claude.com/docs/ja/managed-settings.md#parent-settings-from-embedding-hosts)と、[`allowManaged*Only` ロックでそれを制限する方法](https://code.claude.com/docs/ja/claude-apps-gateway#restrict-parent-settings)を参照してください。

### `telemetry`

CLI はメトリクス、ログ、および有効な場合はトレースをゲートウェイに送信し、ゲートウェイはそれらをそのまま各設定済みの宛先にリレーします。エクスポートは HTTP 上の OpenTelemetry Protocol（OTLP）を使用します。リレーをスキップしてセッションからコレクターに直接エクスポートするには、[ポリシーでコレクターを指定](#export-directly-to-your-collector) します。CLI が出力するメトリクスとイベントについては [使用状況の監視](https://code.claude.com/docs/ja/monitoring-usage.md) を参照してください。

#### テレメトリ内の ID 属性

`/login` でサインインしたセッションでは、CLI は各エクスポートに、ゲートウェイが発行した JWT から読み取った認証済みユーザーの ID、つまり `user.id`、`user.email`、`user.groups` 属性を付与します。開発者がサインインする前に Claude Code がログに記録したイベントは、[この ID を持ちません](https://code.claude.com/docs/ja/monitoring-usage.md#standard-attributes)。

ゲートウェイでサインインした [Claude Desktop](#claude-desktop-overlay) と Cowork のセッションは、テレメトリに `enduser.id` とともに `user.email` と `user.groups` を付与するため、`user.email` または `user.groups` に対する 1 つのクエリでターミナル、Desktop、Cowork の使用状況をカバーできます。`user.groups` はコンマ区切りの IdP グループリストです。

Desktop と Cowork のテレメトリには `enduser.sub` も含まれます。これはアイデンティティプロバイダーがユーザーに対して発行する `sub` クレームであり、ユーザーのメールが変わっても同じままです。ターミナルセッションは同じ値を `user.id` として付与するため、`enduser.sub` をターミナルの `user.id` とマッチングするクエリで、1 人のユーザーのターミナル、Desktop、Cowork の使用状況をまとめてカバーできます。Desktop と Cowork のエクスポートでは、`user.id` はサブジェクトではなく匿名の識別子です。

Claude Code からのすべての OpenTelemetry データと同様に、これらの属性は組織が設定した宛先にのみ送信され、Anthropic には送信されません。

ユーザーのグループリストがパーセントエンコード後に 255 文字を超える場合、またはグループ名にコンマや等号が含まれる場合、ゲートウェイは切り詰めるのではなく、そのユーザーの Desktop と Cowork のテレメトリから `user.groups` を除外します。そのユーザーのターミナルセッションには引き続き完全なリストが含まれます。

サブジェクトがパーセントエンコード後に 255 文字を超える場合、またはスペース、印字可能 ASCII 以外の文字、あるいは `,` `;` `=` `\` `"` `%` のいずれかを含む場合、ゲートウェイは `enduser.sub` を除外します。そのユーザーの Desktop と Cowork のテレメトリには他の属性が残ります。

Desktop と Cowork のテレメトリでこれらの属性を取得するには、次のものが必要です。

* **`user.email` と `user.groups`**: ゲートウェイサーバーで Claude Code v2.1.265 以降。`user.groups` には、各開発者のマシンで Claude Desktop 1.24012 以降も必要です。
* **`enduser.sub`**: ゲートウェイサーバーで Claude Code v2.1.274 以降

#### テレメトリの送信先を設定する

テレメトリをコレクターに中継するには、`telemetry.forward_to` キーの下に各コレクターを列挙します。

この例では、メトリクスを 2 つの送信先に送信します。

```yaml theme={null}
telemetry:
  forward_to:
    - url: https://otel-collector.internal.example.com
      headers:
        Authorization: ${OTLP_TOKEN}
      # シグナルごとのオプトイン。デフォルト: メトリクスのみ。
      metrics: true
      logs: false
      traces: false
    - url: https://otlp.vendor.example.com   # /v1/metrics は不要: ゲートウェイがシグナルのパスを付加します
      headers:
        api-key: ${VENDOR_API_KEY}
```

> [!WARNING]
>
> 各宛先は `metrics`、`logs`、`traces` に個別にオプトインし、デフォルトはメトリクスのみです。シグナルごとに機密性が異なります：
>
> * **メトリクス**: トークン数、コスト、セッション数などの集計カウンター
> * **ログとトレース**：完全な Bash コマンド、ツール入力、ファイルパスを含むことがあり、Claude Code がデベロッパーのマシンで行うあらゆることをカバーします
>
> ログとトレースは、そのデータに必要なアクセス制御と保持ポリシーを備えた宛先でのみ有効にしてください。

あるシグナルに対する `forward_to` の送信先がない場合、ゲートウェイはそのシグナルを受け付けて破棄します。開発者がすでに Claude Code のテレメトリをいずれかのコレクターにエクスポートしている場合は、サインイン後もデータを受け取り続けられるよう、そのコレクターを `forward_to` の送信先として追加してください。開発者がログやトレースをエクスポートしている場合は、そこでログやトレースを有効にしてください。

protobuf と JSON の両方の OTLP エンコーディングが中継され、OpenTelemetry 互換のバックエンドであればどれでも送信先として機能します。

各 `forward_to` URL は `https://` を使用する必要があります。ただし、ゲートウェイ自身のループバックインターフェイス上のコレクターについては 1 つの例外があります：

* `http://localhost:<port>` は設定検証を通過しますが、ゲートウェイの環境で `CLAUDE_GATEWAY_ALLOW_LOOPBACK=1` を設定しない限り、[SSRF ガード](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#threat-model-summary) がすべてのエクスポートを `ECONNREFUSED_SSRF` でブロックします
* `http://127.0.0.1:<port>` または `http://[::1]:<port>` は、その変数が設定されていない限りブートが失敗します

クラスター内コレクターの場合は、独自の内部アドレスで HTTPS で公開するか、変数を設定したサイドカーとして実行してください。

`HTTPS_PROXY` が設定されている場合、ゲートウェイはそのプロキシを通じてエクスポートを送信します。

内部コレクターに直接到達するには、ホスト名、または `.internal.example.com` のような先頭にドットを付けたドメインで `NO_PROXY` に追加します。これにはゲートウェイサーバー上の Claude Code v2.1.277 以降が必要です。ゲートウェイがプロキシなしでコレクターに到達できることを確認してください。先頭にドットのないエントリは、その下の名前ではなく、その正確な名前のみにマッチします。CIDR 範囲はマッチしません。

[プロキシのみの出力](#proxy-only-egress) がオンの場合は、代わりにプロキシでコレクターを許可してください。`NO_PROXY` エントリがあるとプロキシのみの出力がオフのままになるためです。

#### 開発者マシンでのテレメトリ設定

テレメトリは CLI ではデフォルトでオフです。`telemetry.forward_to` と `listen.public_url` の両方を設定すると、ゲートウェイは `/managed/settings` を通じて 6 つの環境変数をプッシュし、接続されたクライアントのテレメトリをオンにします：

* `CLAUDE_CODE_ENABLE_TELEMETRY=1`
* `OTEL_METRICS_EXPORTER`、`OTEL_LOGS_EXPORTER`、`OTEL_TRACES_EXPORTER`。少なくとも 1 つの `forward_to` 宛先がそのシグナルを有効にしている場合は `otlp` に、そうでない場合は `none` に設定されます
* `OTEL_EXPORTER_OTLP_ENDPOINT=<public_url>`
* `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`

[独自のラベルを追加](#add-your-own-labels) した場合、ゲートウェイは `OTEL_RESOURCE_ATTRIBUTES` もプッシュします。

ゲートウェイサーバー上の Claude Code v2.1.265 より前では、ゲートウェイは、どの宛先もオプトインしていないシグナルも含め、3 つのエクスポーターセレクターすべてを `otlp` としてプッシュしていました。

`/login` でサインインしたデベロッパーは、独自の OTEL 設定でエクスポートをリダイレクトできません：

* **ローカルで設定された変数**：Claude Code はプッシュされた変数を管理層で適用するため、それぞれがデベロッパーがローカルで設定した値を上書きします。
* **ローカルで設定されたエンドポイント**：OTLP/HTTP エクスポートが有効な場合、ゲートウェイがテレメトリ変数をプッシュしたかどうかに関わらず、CLI はローカルで設定されたエンドポイントを無視します。ポリシーが [コレクターをエンドポイントとして指定](#export-directly-to-your-collector) しない限り、エクスポートはゲートウェイに送られます。

[トレース](https://code.claude.com/docs/ja/monitoring-usage.md#traces-beta) には、各クライアントで `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` も必要です。ゲートウェイはこれをプッシュしないため、管理ポリシーの `env` ブロックで設定してください。デベロッパーは、プッシュされたエンドポイントで既に表示される同じ [セキュリティ承認ダイアログ](#managed) でこれを承認します。

トレースしたいグループのポリシーでのみ `1` に設定してください。これを設定しないポリシーは、[マージルール](#managed) に従い、`match: {}` キャッチオールポリシーが値を設定していればその値を継承します。デベロッパーがローカルで変数を設定してもグループのクライアントからトレースが送信されないようにするには、そのグループのポリシーで `0` に設定してください。

#### 累積メトリクスを送信する

コレクターが累積メトリクスのみを受け付ける場合は、[`OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE`](https://code.claude.com/docs/ja/monitoring-usage#common-configuration-variables) を `cumulative` に設定します。Claude Code はデフォルトでデルタメトリクスを送信し、ゲートウェイはそれらを変換せずに中継します。各種類のセッションがこの変数を読み取る場所で設定してください。

* **ターミナルセッション**: ポリシーの [`cli` または `code` キー](#choose-cli-or-code) の下の `env` ブロック
* **[ユーザーのマシンで実行される](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies) Cowork セッション**: そのマシン上の [クライアント側の管理設定](#client-side-managed-settings) の `env` ブロック
* **`code` ポリシーの下の Code タブセッション**: [`code` 設定が適用される条件](#apply-code-settings-in-the-code-tab) を満たしたうえで、ポリシーの `env` ブロック
* **`cli` ポリシーの下の Code タブセッション**: セッションを実行するマシン上のクライアント側の管理設定の `env` ブロック。SSH 経由の場合はリモートホストです。

マシンの管理設定に変数を追加する場合は、そのマシン上の優先順位が最も高いソースで [`parentSettingsBehavior: "merge"`](https://code.claude.com/docs/ja/claude-apps-gateway#set-the-opt-in) も設定してください。そうしないと、`cli` ポリシーの下の Code タブセッションは [エグレス許可リスト](#claude-desktop-overlay) を失い、それらのセッションと Cowork セッションは、Claude Desktop が [親設定](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy) として渡すその他のポリシーを失います。

#### 独自のラベルを追加する

ゲートウェイでサインインしたセッションのテレメトリに `service.namespace` や `deployment.environment.name` などの固定ラベルを付けるには、`telemetry.resource_attributes` を設定します。各ラベルは OpenTelemetry のリソース属性であり、すべての宛先が同じラベルを受け取ります。

セッションがラベルを受け取るのは、`telemetry.forward_to` と `listen.public_url` も設定している場合のみです。この例では 2 つのラベルを追加します：

```yaml theme={null}
telemetry:
  forward_to:
    - url: https://otel-collector.internal.example.com
  resource_attributes:
    service.namespace: claude
    deployment.environment.name: prod
```

ラベルがルールに違反している場合、ゲートウェイは起動を拒否し、起動エラーにそのラベル名が示されます。ルールには次のものがあります。

* **名前**: 大文字小文字を問わず、予約名を使用しないでください。予約名は、`user.`、`enduser.`、`identity.` で始まるすべての名前と、`service.name`、`service.version`、`claude.deployment_mode`、`host.arch`、`os.type`、`os.version`、`wsl.version` です。
* **値**: スペースおよび `, ; = \ " %` のいずれも含まない印字可能な ASCII を使用し、数値、`true`、`false` は引用符で囲んでください

`telemetry.resource_attributes` を設定するには、すべてのゲートウェイレプリカで Claude Code v2.1.281 以降が必要です。

ポリシーの `env` ブロックで `OTEL_RESOURCE_ATTRIBUTES` を設定した場合、そのポリシーに一致するターミナルセッションには、ラベルではなくその値が適用されます。

Claude Code は各ラベルをすべてのメトリクスデータポイントにもコピーするため、リソース属性をインデックス化しないバックエンドでもラベルでメトリクスをフィルタリングできます。このコピーをオフにするには、[メトリクスのカーディナリティ制御](https://code.claude.com/docs/ja/monitoring-usage.md#metrics-cardinality-control) を参照してください。

#### Google Cloud の認証情報でエクスポートを認証する

テレメトリを Google Cloud に直接中継するには、ゲートウェイが Google Cloud の認証情報でエクスポートを認証するようにします。ゲートウェイサーバーで Claude Code v2.1.284 以降が必要です。

1. ゲートウェイサーバーでアプリケーションのデフォルト認証情報を利用できるようにし、その背後のアカウントに、`roles/telemetry.writer` など [Google の Telemetry API が必要とするロール](https://docs.cloud.google.com/stackdriver/docs/otlp/overview#auth)を付与します。
2. [`telemetry.forward_to`](#telemetry) の送信先で、`auth` フィールドを `{ google: {} }` に、`url` フィールドを Google の OTLP ホストである `telemetry.googleapis.com` の先頭に `https://` を付けたものに設定します。
3. [`telemetry.resource_attributes`](#add-your-own-labels) の下で、`cloud.region`、`service.instance.id`、`gcp.project_id` をラベルとして設定します。Google はメトリクスにロケーションとインスタンスを必要とします。

#### セッション中のグループの変更

ターミナルセッションは、`user.groups` を OTLP リソースに付与し、さらに各メトリクスのデータポイントとイベントにも付与します。セッション中に開発者のグループが変更された場合、次の[サイレントリフレッシュ](#session)以降の使用に関するデータポイントとイベントには新しいグループが含まれます。リソースは開発者が Claude Code を再起動するまで古いグループを保持するため、データポイントまたはイベント上の属性でグループ化してください。

OpenTelemetry Collector の Prometheus リモート書き込みエクスポーターで `resource_to_telemetry_conversion` をオンにすると、エクスポーターは各データポイントの `user.groups` をリソースのもので置き換えるため、すべてのデータポイントに古いグループが表示されます。データポイントの値を維持するには、そのエクスポーターの前にリソースから `user.groups` を削除してください。

次の OpenTelemetry Collector の `resource` プロセッサーは、それを列挙したパイプラインで属性を削除します。

```yaml theme={null}
processors:
  resource/drop-user-groups:
    attributes:
      - key: user.groups
        action: delete
```

メトリクスパイプラインの `processors` に `resource/drop-user-groups` を追加すると、各系列は自身のデータポイントから `user_groups` ラベルを持つようになります。

#### コレクターに直接エクスポートする

`/login` でサインインしたセッションからリレーを経由せずにコレクターに直接テレメトリを送信するには、[管理ポリシー](#managed) の `env` ブロックで `OTEL_EXPORTER_OTLP_ENDPOINT` をコレクターの `https://` ベース URL に設定します。Claude Code は `https://otel-collector.example.com:4318` のように設定した URL に `/v1/metrics`、`/v1/logs`、または `/v1/traces` を付加し、各シグナルを OTLP/HTTP でそこにエクスポートします。各デベロッパーのマシン上の Claude Code v2.1.265 以降が必要です。以前のクライアントはリレー経由でエクスポートします。

コレクターへの認証には、同じ `env` ブロックで `OTEL_EXPORTER_OTLP_HEADERS` を設定します。セッションは、この方法で指定されたコレクターにデベロッパーのゲートウェイセッショントークンを送信することはありません。

ポリシーでこのエンドポイントを追加または変更すると、Claude Code はインタラクティブセッションで適用する前に、[セキュリティ承認ダイアログ](#managed) で各デベロッパーに承認を求めます。

Claude Code はシグナルを直接エクスポートする前にエンドポイントをチェックし、チェックに失敗した場合はそのシグナルをリレーに残します。チェックには次のものが含まれます：

* エンドポイントがゲートウェイ自体から来ていること。MDM プロファイルやローカルの `managed-settings.json` で同じ変数を設定した場合、エクスポートはリレーに残ります。
* URL が `https://`、またはループバックアドレスへの `http://` を使用していること
* URL がクエリやフラグメントを含まず、`/v1/<signal>` で終わるパスに解決されること。Claude Code は `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` などのシグナル別の変数を記述どおりに使用するため、そこには完全なパスを含めてください。
* URL がゲートウェイ自身のホストではないこと。ゲートウェイ宛てのエンドポイントはリレーパスとそのセッショントークンを維持します。
* [`otelHeadersHelper`](https://code.claude.com/docs/ja/settings-reference#otelheadershelper) が、管理者によっても開発者によっても、どの設定ソースでも設定されていないこと

エクスポートをオンにするには、同じ `env` ブロックで次の変数を設定します。

* **ゲートウェイが[テレメトリ変数をプッシュする](#telemetry-settings-on-developer-machines)場合**: それらの変数が有効化、セレクター、プロトコルをカバーします。`OTEL_*_EXPORTER` セレクターを自分で `otlp` に設定するのは、どの `forward_to` 送信先も有効にしていないシグナルの場合のみです。設定したエンドポイントは、プッシュされた `<public_url>` の値を上書きします。
* **ゲートウェイがそれらをプッシュしない場合**: `CLAUDE_CODE_ENABLE_TELEMETRY=1`、`OTEL_*_EXPORTER` セレクター、`OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` を設定します。

デベロッパーがサインアウトするか別のゲートウェイにサインインすると、コレクターへのエクスポートは停止し、Claude Code は残りの各バッチを送信せずに破棄します。

#### 宛先が失敗した場合

ゲートウェイはテレメトリをバッファリング、再試行、保存しないため、送信先に届かなかったエクスポートは破棄されます。送信先が失敗するとゲートウェイは警告をログに記録しますが、エクスポートしたクライアントはどちらの場合も成功のレスポンスを受け取ります。

### HTTP チューニング

4 つのオプションのトップレベルブロック `access_control`、`limits`、`timeouts`、`rate_limits` で HTTP サーフェスをチューニングします。デフォルトはほとんどのデプロイに適しています。

| ブロック | キー | デフォルト | 説明 |
| - | - | - | - |
| `access_control` | `allow_cidrs` / `deny_cidrs` | 空 | `trusted_proxies` による解決後のクライアントアドレスによるインバウンド IP の許可/拒否。`deny_cidrs` が最初にチェックされ、それにマッチするクライアントは `allow_cidrs` にもマッチしても拒否されます。`allow_cidrs` が空でない場合、ゲートウェイはデフォルト拒否になります。`/healthz` と `/readyz` は `allow_cidrs` の対象外です。信頼されたプロキシが IP アドレスではない `X-Forwarded-For` エントリを送信した場合、実際のクライアントは不明となり、ゲートウェイは確認すべき内容を示す警告を 1 回ログに記録します。いずれかのリストがリクエストに適用される場合は、`403` と監査理由 `xff_unparseable` でリクエストを拒否します。どちらも適用されない場合は、リクエストを処理し、IP ごとのレート制限と監査のクライアント IP としてプロキシ自身のアドレスを使用します。 |
| `limits` | `max_request_bytes` | 32 MiB | インバウンドリクエストボディの最大サイズ。サイズを超えたリクエストはボディがバッファリングされる前に `413` を受け取ります。大きなファイルや画像のリクエストの場合は上げてください。 |
| `limits` | `max_request_header_bytes` | 未設定 | リクエストのヘッダー全体に対するゲートウェイの 256 KiB の制限を引き下げます。制限を超えたリクエストは `431` を返し、256 KiB を超える値は効果がありません。サインイン後にデベロッパーが `431` を受け取る場合は、[サインイン後にリクエストヘッダーが大きすぎる](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#request-headers-too-large-after-sign-in) を参照してください。 |
| `limits` | `max_url_length` | 未設定 | 設定されている場合、長すぎる URL は `414` を返します |
| `timeouts` | `upstream_ttfb_ms` | 120000 | アップストリームのレスポンスヘッダーを待つ最大時間（最初のバイトまでの時間）。その後のレスポンス本文は経過時間の上限なしでストリーミングされます。キーが未設定の場合、デフォルトは `provider: anthropic` のアップストリームに適用され、その他のプロバイダーではゲートウェイはレスポンスの開始まで最大 1 時間待機します。この待機時間を短くするには、[複数のアップストリーム](#multiple-upstreams)を参照してください。 |
| `rate_limits` | `device_authorization.max` / `.window_seconds` | 30 / 600 | 認証されていないデバイス認可エンドポイントの IP ごとのレート制限。共有出力 IP や NAT の背後にある大規模な組織の場合は上げてください。サイズの決め方は [大規模ロールアウト](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#large-rollouts) を参照してください。これらの制限はデバイスグラントのサインインフローにのみ適用され、`/v1/messages` の推論には適用されません。[ユーザーコードのブルートフォース耐性](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#user-code-brute-force-resistance) を参照してください。 |
| `rate_limits` | `device_verify.max` / `.window_seconds` | 10 / 600 | `/device` での `user_code` 送信の IP ごとのレート制限。他のデベロッパーのコードの推測を防ぐものです。どこまで上げるかについては [大規模ロールアウト](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#large-rollouts) を参照してください。 |

デフォルトのように両方の `access_control` リストを空のままにすると、ゲートウェイはすべてのクライアントアドレスにサービスを提供するため、ゲートウェイに到達できるユーザーを制限するのはネットワークのみになります。ゲートウェイはデベロッパーのマシンでコマンドを実行する [管理設定](#managed) をプッシュできるため、これは重要です。

ネットワーク外部からのクライアントを拒否するには、`allow_cidrs` に次のプライベート範囲と、開発者が接続に使用するその他の内部範囲を設定します。

* **IPv4**：`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`、`100.64.0.0/10`、`127.0.0.0/8`
* **IPv6**：`::1/128` と `fc00::/7`

`allow_cidrs` が空の間、ゲートウェイは上記のプライベート範囲外からのリクエストを監視しますが、それらへの応答方法は変更しません。

* **プロセスごとに 1 回**：そのようなリクエストを処理すると、ゲートウェイは警告をログに記録し、クライアント IP を含む [`access.public_client` 監査イベント](https://code.claude.com/docs/ja/claude-apps-gateway-deploy#logs)を出力します。
* **パブリックとして数えられないもの**：リンクローカルアドレス、`169.254.0.0/16` と `fe80::/10`。
* **チェックされないもの**：`/healthz` と `/readyz` へのヘルスプローブ。ゲートウェイはこのチェックの実行前にこれらに応答します。

どちらのシグナルも、ゲートウェイが解決したクライアントアドレスを使用します。ロードバランサー、ポートフォワード、またはトンネルがトラフィックをリレーしていて、`listen.trusted_proxies` にリストされていない場合、ゲートウェイにはリレーのアドレス（通常はプライベート）が見えるため、実行時の警告もプライベートの許可リストも、それを経由してリレーされたトラフィックを検出できません。

中継元が [`listen.trusted_proxies` に含めるべきもの](#listen)であれば、そこに列挙してください。いずれにしても、ゲートウェイとその前段にあるすべてのものは、パブリックインターネットから到達できないようにしてください。

### `load_test_mode`

`load_test_mode` ブロックを使用すると、モデルプロバイダーを呼び出さずにゲートウェイをロードテストできます。このモードがオンの間、ゲートウェイは各プロバイダーリクエストを通常どおり構築して署名しますが、送信せずに破棄し、通常のレスポンスパスを通じて定型の返信をストリーミングで返します。返信は、定型であることを示す文で始まるフィラーテキストです。

ゲートウェイサーバー上の Claude Code v2.1.282 以降が必要です。以前のゲートウェイはキーを見つけると起動を拒否します。ブロックを追加する前にすべてのレプリカをアップグレードし、ロールバックする前にブロックを削除してください。

以下の例は、デフォルト値（約 10 秒かけてストリーミングされる約 750 トークンのテキストの返信）でモードをオンにします：

```yaml theme={null}
load_test_mode:
  enabled: true
  reply_tokens: 750     # 各定型応答に含まれるテキストのおおよそのトークン数
  reply_seconds: 9.5    # ストリーミング応答にかかる時間
```

| フィールド | 必須 | 説明 |
| - | - | - |
| `enabled` | はい | `true` でモードをオンにします。`false` にすると、モードをオフにしたままファイルに数値を残せます。ブロックがあってこのフィールドがない場合、ゲートウェイは起動を拒否します。 |
| `reply_tokens` | いいえ | デフォルト `750`。各定型返信に含まれるテキストのおおよそのトークン数で、1 から 100000 までの整数です。 |
| `reply_seconds` | いいえ | デフォルト `9.5`。ストリーミング返信にかかる時間で、0 から 600 までです。`0` は返信全体を一度に送信します。非ストリーミングリクエストへの返信は常に一度に返されます。 |

このモードでの負荷テストは、ゲートウェイ、Postgres、およびゲートウェイの前段にあるすべてを対象とします。プロバイダーの制限、速度、ネットワーク経路や、各レプリカの[同時アップストリームリクエスト数の上限](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#concurrent-upstream-requests)での待機は対象外です。開いているリクエストがその上限を超えた場合、つまり本番環境のリクエストが待機し始める時点では、レプリカは引き続き `client requests are open` 警告をログに記録します。

プロバイダーにはモデルリクエストが送信されないため、レプリカのリクエストあたりの CPU は見積もりであり、プロバイダーへのトラフィックも暗号化する本番環境より低く表示されます。レプリカ数は、実際のプロバイダーに対する小規模なパイロットで確認してください。v2.1.283 より前では、見積もりはさらに大幅に低く表示されます。

モードがオンの間、リクエストに最大 7 桁の整数を含む `x-load-test-user` ヘッダーを付けることができます。ゲートウェイは各数値を別々のデベロッパーとしてカウントし、リクエストに付随したトークンのデベロッパーのメールとグループを使用します。

ロードテスト用のデプロイには専用の空のデータベースを用意してください。いずれかのデベロッパーが既に支出しているデータベースに対してモードをオンにすると、ゲートウェイは起動を拒否するためです。

> [!WARNING]
>
> デベロッパーが使用するゲートウェイでは絶対にこれをオンにしないでください。すべてのリクエストが定型の返信を受け取り、モデルは呼び出されません。モードがオンの間、ゲートウェイはブート時に `load_test_mode is on` 警告をログに記録し、各 `inference` [監査イベント](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#logs) に `load_test: true` を付けます。

## 完全な例

この例ではコアセクションを設定し、[HTTP チューニングブロック](#http-tuning)はデフォルト値のままにしています。これをコピーして、不要な部分を削除し、値を入力してください。

```yaml gateway.yaml theme={null}
# 実行方法:
#   claude gateway --config gateway.yaml
#
# 運用ログの詳細度は CLAUDE_GATEWAY_LOG_LEVEL 環境変数で制御します
# （debug | info | warn | error、デフォルトは info）。debug では
# groups_claim の診断用に、各 id_token 内のクレーム名もログに記録されます。
# 監査イベントには影響しません。監査イベントは常に出力されます。
# CLAUDE_GATEWAY_LOG_FORMAT=json を設定すると、運用ログの各行が severity、time、
# message を含む JSON オブジェクトとして書き出されます。

listen:
  host: 0.0.0.0
  port: 8080
  public_url: https://claude-gateway.internal.example.com
  # TLS を終端するイングレスの背後で実行する場合は、tls ブロックを省略します。
  # tls:
  #   cert: /certs/gateway.crt
  #   key: /certs/gateway.key
  # trusted_proxies:
  #   - <your-proxy-source-ranges>

oidc:
  issuer: https://example.okta.com
  client_id: 0oa1example2
  client_secret: ${OIDC_CLIENT_SECRET}
  allowed_email_domains:
    - example.com
  # issuer が Okta の組織サーバーの場合に必要です。このサーバーの id_token では
  # email と groups が省略されることがあり、ゲートウェイが /userinfo から補完します。
  userinfo_fallback: true
  # allowed_groups: [claude-code-users]
  # Okta は、`groups` スコープがリクエストされ、かつアプリの groups クレーム
  # フィルターで許可されている場合にのみ groups を出力します。以下の contractors ポリシーは
  # groups でマッチするため、ここでこのスコープをリクエストしています。
  scopes: [openid, profile, email, offline_access, groups]
  # extra_auth_params: { access_type: offline, prompt: consent }  # Google
  # groups_claim: groups          # Entra app roles: use `roles`
  # email_claim: email

session:
  jwt_secret: ${GATEWAY_JWT_SECRET}   # openssl rand -base64 32
  # ttl_hours: 1

store:
  postgres_url: ${GATEWAY_POSTGRES_URL}
  # max_connections: 5
  # connect_timeout_seconds: 5
  # readiness_grace_seconds: 300   # keep passing the readiness check through a database failover

# サインイン時に表示される通知。ゲートウェイにアクセスできる人は誰でも読むことができます。
# login_notice: This gateway is for Example Corp staff. For access questions, email it-help@example.com.

# /v1/organizations/spend_limits（Anthropic Admin API と同等）と、
# /v1/messages での開発者ごとの支出制限の適用を有効にします。無効にするには省略します。
# 上限自体はここではなく、管理 API で設定します。
# admin:
#   write_keys:
#     - { id: terraform, key: "${GATEWAY_ADMIN_WRITE_KEY_TF}" }
#   read_keys:
#     - { id: reporting, key: "${GATEWAY_ADMIN_READ_KEY}" }
#   admin_groups: [platform-finops]
#   blocked_message: request an increase at https://go.example.com/claude-limits
#   # audit_retention_days: 365
#   # spend_retention_months: 13
#   # identity_retention_days: 90
#   # group_limit_mode: min
#   # pooled_conflict_rule: priority_list
#   # pooled_priority_order: [eng-platform, eng-all]
#   # billing_group_tag: team

# enforcement:
#   fail_closed_on_error: false

# モデルプロバイダーを呼び出さずにこのデプロイを負荷テストします。開発者が使用する
# ゲートウェイでは絶対に使用しないでください。すべてのリクエストに定型の応答が返されます。
# load_test_mode:
#   enabled: true
#   # reply_tokens: 750
#   # reply_seconds: 9.5

# USD の定価ではなく契約料金で計量します。admin: または
# managed: ポリシーが必要です。managed: を使用すると、同じ料金がサインイン済みのクライアントにも送られます。
# 以下の料金はプレースホルダーであり、実際の契約価格ではありません。
# pricing:
#   multiplier: 0.85
#   overrides:
#     - { upstream: anthropic, model: claude-sonnet-4-6, input: 3.30, output: 16.50, cache_read: 0.33, cache_write: 4.125 }

upstreams:
  - provider: anthropic
    auth:
      api_key: ${ANTHROPIC_API_KEY}

  # - provider: bedrock
  #   region: us-east-1
  #   auth: {}

  # - provider: mantle
  #   region: us-east-1
  #   models: [claude-opus-4-8, claude-opus-4-7, claude-haiku-4-5]
  #   auth: {}

  # - provider: anthropicAws
  #   region: us-east-1
  #   workspace_id: wrkspc_...
  #   auth:
  #     api_key: ${ANTHROPIC_AWS_API_KEY}

  # - provider: vertex
  #   region: us-east5
  #   project_id: example-prod
  #   auth: {}

  # - provider: foundry
  #   resource: example-foundry
  #   auth: { use_azure_ad: true }

auto_include_builtin_models: true
models:
  - id: claude-opus-4-8
    label: Claude Opus 4.8
    upstream_model:
      anthropic: claude-opus-4-8
      # bedrock: us.anthropic.claude-opus-4-8
      # mantle: anthropic.claude-opus-4-8
      # anthropicAws: claude-opus-4-8
      # vertex: claude-opus-4-8
      # foundry: <your-opus-deployment-name>
  - id: claude-sonnet-4-6
    label: Claude Sonnet 4.6
    upstream_model:
      anthropic: claude-sonnet-4-6
  - id: claude-haiku-4-5
    label: Claude Haiku 4.5
    upstream_model:
      anthropic: claude-haiku-4-5

managed:
  policies:
    - match: { groups: [contractors] }
      cli:
        availableModels: [claude-haiku-4-5]
        # allow はこれらのツールを自動承認しますが、それ以外をブロックはしません。
        # ツールを制限するには deny ルールを追加します。
        permissions: { allow: [Read, Grep] }
    - match: {}
      cli:
        availableModels: [claude-opus-4-8, claude-sonnet-4-6, claude-haiku-4-5]
        # Default ピッカーオプションを組み込みのデフォルトではなく各ポリシーの availableModels に
        # 制限し、どのロールでも Default で 400 が返されないようにします。
        # contractors ポリシーはこのキーを継承します。
        enforceAvailableModels: true
        permissions:
          allow: [Read, Grep, Edit]
          deny: ["WebFetch"]
        env: { HTTP_PROXY: http://proxy.example.com:8080 }

telemetry:
  forward_to:
    - url: https://otel.internal.example.com:4318
      headers:
        Authorization: Bearer ${OTEL_TOKEN}
```

## クライアント側の管理設定

Claude Code の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)を通じて、各開発者マシンをゲートウェイに向けます。ゲートウェイはログインキー自体をプッシュできません。これらのキーがクライアントにゲートウェイの場所を伝えるためです。

CLI の場合、`managed-settings.json` ファイルを各デバイスにデプロイします。通常は MDM プラットフォーム経由です。ファイルパスについては、[各メカニズムがポリシーを保存する場所](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)を参照してください。

この例のファイルでは、2 つのログインキーが各開発者の `/login` をゲートウェイにルーティングします。

```json theme={null}
{
  "forceLoginMethod": "gateway",
  "forceLoginGatewayUrl": "https://claude-gateway.internal.example.com",
  "parentSettingsBehavior": "merge"
}
```

`parentSettingsBehavior: "merge"` は Claude Desktop の出力許可リストの配信を埋め込み Claude Code セッションで機能させ続けます。[Claude Desktop セッションにポリシーを配信する](https://code.claude.com/docs/ja/claude-apps-gateway#deliver-policy-to-claude-desktop-sessions)はメカニズムと opt-in が配置される場所を説明しています。

`forceLoginGatewayUrl` が指定するゲートウェイ上にない Claude Code セッションを拒否するには、ログインキーの横に [`"allowedProviders": ["gateway"]`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) を追加します。Claude Code v2.1.285 以降が必要です。`claude gateway` はこのキーがあると実行を拒否するため、ゲートウェイホストでは `allowedProviders` キーを設定しないでください。

> [!NOTE]
>
> Windows の Group Policy または macOS の設定プロファイルを通じて設定を配信する場合、Claude Code はデフォルトで `managed-settings.json` ファイル内の[ほとんどのキー](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)を無視します。ファイルのすべてのキーをそのポリシーまたはプロファイルにも配置してください。ファイルのデプロイは継続してください。Windows では、Claude Code がレジストリを読み取れない場合にファイルを使用できます。

### Claude Desktop を Claude apps ゲートウェイに接続する

Claude Desktop の場合、Claude Desktop 独自の[管理設定](https://claude.com/docs/third-party/claude-desktop/configuration)で `bootstrapUrl` キーを `<listen.public_url>/user/bootstrap` に設定します。ゲートウェイ側では、[Claude Desktop オーバーレイ](#claude-desktop-overlay)で説明されているとおり、ポリシー内の `desktop` キーでユーザーを opt-in させます。

`managed-settings.json` で `allowedProviders` キーを設定する場合、Claude Desktop の Cowork および Code タブのセッションもそのリストに一致する必要があります。

* **ゲートウェイ経由でサインインした Claude Desktop**：ゲートウェイポリシーが [`code`](#choose-cli-or-code) キーの下で設定を配信するユーザーの場合、Cowork および Code タブのセッションはすでに `"gateway"` として扱われます。その他のユーザーの場合は、[`"customEndpoint"`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) も追加し、`managed-settings.json` の `env` ブロックでゲートウェイの URL を `ANTHROPIC_BASE_URL` として固定してください。
* **claude.ai にサインインした Claude Desktop**：Cowork を引き続き機能させるには、リストに [`"anthropic"`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) を追加します。これにより、Anthropic に直接接続する Claude Code セッションも許可されます。

### マネージドソースでゲートウェイのサインインキーを設定する

Claude Code は [`forceLoginGatewayUrl`](https://code.claude.com/docs/ja/settings-reference#forcelogingatewayurl)、[`gatewayInternalNetworks`](https://code.claude.com/docs/ja/settings-reference#gatewayinternalnetworks)、および [`forceLoginMethod`](https://code.claude.com/docs/ja/settings-reference#forceloginmethod) の `"gateway"` 値をマシン上の管理ソースから認識します。`managed-settings.json`、macOS plist または Windows HKLM レジストリ、またはポリシーヘルパーです。開発者自身の `~/.claude/settings.json` については、[ユーザー設定でゲートウェイ URL を設定する](https://code.claude.com/docs/ja/claude-apps-gateway#set-the-gateway-url-in-user-settings)を参照してください。

`forceLoginMethod` と `forceLoginOrgUUID` をゲートウェイペイロードから除外してください。Claude Code はスタートアップ認証情報チェックのために引き続きペイロードから両方のキーを読み込みます。そのため、Anthropic が発行した認証情報をマシンに保持している開発者は、サインイン後でも [Administrator policy requires a Cloud gateway sign-in](https://code.claude.com/docs/ja/errors.md#administrator-policy-requires-a-cloud-gateway-sign-in) で説明されている起動時の終了に遭遇します。

## 関連

* [Claude apps gateway 概要](https://code.claude.com/docs/ja/claude-apps-gateway)：クイックスタートと開発者接続
* [デプロイメントガイド](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md)：IdP セットアップ、コンテナイメージ、Kubernetes と Cloud Run、運用
* [支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md)：開発者ごとのキャップと Admin API
