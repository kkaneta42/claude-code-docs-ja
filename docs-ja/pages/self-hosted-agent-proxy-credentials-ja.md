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

# セルフホスト Agent Proxy の認証情報

> シークレット参照を使用して認証情報の値をセルフホスト Agent Proxy 側に保持し、プロキシに独自の AWS または Google Cloud アイデンティティを付与します。

[セルフホスト Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) のシークレット参照とシークレットファイルを設定し、プロキシが各値をどこから読み取るかを選択します。プロキシに独自の AWS または Google Cloud アイデンティティを付与するには、[セルフホスト Agent Proxy のクラウドアイデンティティ](#cloud-identity-for-the-self-hosted-agent-proxy)を参照してください。

## シークレット参照

シークレット参照は、認証情報の値を claude.ai ではなくプロキシ側に保持するためのオプションの方法です。claude.ai の認証情報には `secret:<id>` のみが含まれ、この id はプロキシのシークレットファイル内のエントリを指します。プロキシは[エントリが指定するソース](#value-sources-for-a-secrets-file-entry)から値を読み取ります。値はそのエントリの `allowed_hosts` へのリクエストにのみ追加され、その値を必要とするそれ以外のリクエストは拒否されます。

VM では、各 `file:` の値を自分のターミナルでプロキシのマシン上に書き込みます。プロキシが読み取る[クラウドシークレットマネージャー](#values-from-a-cloud-secret-manager)に値を保持することもできます。

Kubernetes では、`file:` と `env:` の値は Secret から取得されます：

* **`file:` の値**：ボリューム全体として読み取り専用でマウントされた Secret から取得します。`subPath` マウントは更新されないためです
* **`env:` の値**：`secretKeyRef` から取得します

Secret を最新の状態に保つには、[その他のシークレットマネージャー用のルートスクリプト](#other-secret-managers-through-a-root-script)の代わりに独自の同期を使用してください。

## シークレット参照を使用する

認証情報の値をプロキシ側に保持するには、値をそこに保存し、[シークレットファイル](#secrets-file-entries)にそのエントリを追加します。次に、claude.ai で値の代わりにエントリの id を入力します。

### フォームでシークレット参照が提供される場合

claude.ai でシークレット参照を保存するには、[カスタムコネクタフォーム](https://claude.com/docs/claude-tag/admins/connections/custom)の **Use secret references from your self-hosted agent proxy** チェックボックスが必要です。

フォームは次の条件でチェックボックスを表示します：

* 組織全体を管理する権限を持っていること。これは[参照の保存](#where-a-secret-reference-works)に必要な権限よりも広い権限です。
* [Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)に認証情報を追加しているか、バンドルの認証情報のシークレットを置き換えていること。
* 組織のセルフホスト環境のいずれかに、失効も期限切れもしていない [Agent Proxy キー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key)があること。

> [!WARNING]
>
> チェックボックスが表示されない場合は、値フィールドに `secret:<id>` を入力しないでください。そこに入力したテキストはシークレットそのものとして保存されます。Agent Proxy キーが存在することを確認し、組織全体を管理する権限を持つユーザーに認証情報の保存を依頼してください。

### シークレット参照の例を設定する

以下の手順では、id が `example-api-token` のエントリから `api.example.com` にベアラートークンを送信します。保存される値はヘッダー値全体であるため、コマンドはトークンの前に `Bearer ` を書き込みます。その他の認証情報タイプについては、[各シークレット値の内容](#what-each-secret-value-holds)を参照してください。

Kubernetes のコマンドでは、`<context>` と `<namespace>` をプロキシのクラスターコンテキストと名前空間に置き換えてください。

参照を設定するには、次の手順に従います：

**1. VM にトークンスクリプトを保存する**

Kubernetes では、この手順をスキップしてください。

プロキシの VM 上で、このスクリプトを `/usr/local/sbin/save-agent-proxy-secret` として、所有者 root、モード 755 で保存します：

```bash theme={null}
#!/bin/bash
set -eu
umask 077
DIR=/etc/agent-proxy/secrets
[ -t 0 ] || { echo 'Run this in a terminal' >&2; exit 1; }
install -d -m 755 "$DIR"
read -rs -p 'Token: ' TOKEN
echo
[ -n "$TOKEN" ] || { echo 'No token entered' >&2; exit 1; }
TMP=$(mktemp -p "$DIR")
trap 'rm -f "$TMP"' EXIT
printf 'Bearer %s' "$TOKEN" > "$TMP"
chown agent-proxy:agent-proxy "$TMP"
mv "$TMP" "$DIR/example-api-token"
echo Saved
```

スクリプトはファイルを 1 ステップで置き換えるため、プロキシは完全な値のみを読み取ります。

**2. プロキシ側にトークンを保存する**

スクリプトまたはコマンドが入力を待っているときにのみ、自分のターミナルでトークンを入力してください。

> [tab] Linux VM
>
> `sudo -l` に `log_input`、`log_ttyin`、または `LOG_INPUT` が表示される場合、`sudo` がトークンを記録する可能性があります。その場合は、`sudo` を使わずに root としてサインインし、`sudo` なしでスクリプトを実行してください。
>
> プロキシの VM 上でスクリプトを実行し、トークンを貼り付けて、`Saved` と出力されることを確認します：
>
> ```bash theme={null}
> sudo /usr/local/sbin/save-agent-proxy-secret
> ```

> [tab] Kubernetes
>
> 自分の Bash ターミナルで、値のみを含む Secret を作成し、コマンドが入力を待ったらトークンを貼り付けます：
>
> ```bash theme={null}
> read -rs TOKEN && [ -n "$TOKEN" ] && printf 'Bearer %s' "$TOKEN" | kubectl --context '<context>' -n '<namespace>' create secret generic example-api-token --from-file=example-api-token=/dev/stdin; unset TOKEN
> ```
>
> コマンドは `secret/example-api-token created` と出力します。

**3. シークレットファイルを書き込む**

エントリを `secrets.yaml` として保存します。エントリは、値の場所と、値の送信先として許可されるホストを指定します。

> [tab] Linux VM
>
> エントリは、スクリプトが書き込んだファイルを指定します：
>
> ```yaml theme={null}
> example-api-token:
>   material: file:/etc/agent-proxy/secrets/example-api-token
>   allowed_hosts: [api.example.com]
> ```
>
> プロキシの VM 上で、プロキシのアカウントが読み取れるが変更できないようにファイルをインストールします：
>
> ```bash theme={null}
> sudo install -m 640 -o root -g agent-proxy secrets.yaml /etc/agent-proxy/secrets.yaml
> ```

> [tab] Kubernetes
>
> エントリは、ポッドが Secret をマウントするパスを指定します：
>
> ```yaml theme={null}
> example-api-token:
>   material: file:/etc/agent-proxy-secrets/example-api-token
>   allowed_hosts: [api.example.com]
> ```
>
> ファイルを含むフォルダーで次のコマンドを実行し、ファイルを ConfigMap に入れます：
>
> ```bash theme={null}
> kubectl --context '<context>' -n '<namespace>' create configmap agent-proxy-secrets-file --from-file=secrets.yaml
> ```

**4. プロキシにファイルを指定して再起動する**

ファイルを解析できない場合、プロキシは起動せず、[長時間の停止](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)によって実行中のランナーが終了する可能性があります。再起動直後に、プロキシが起動したことを確認してください。

> [tab] Linux VM
>
> プロキシの VM 上で、プロキシのユニット（systemd サービスファイル）のドロップインファイルを開きます：
>
> ```bash theme={null}
> sudo systemctl edit agent-proxy
> ```
>
> 次の行を追加して保存します：
>
> ```ini theme={null}
> [Service]
> Environment=SELF_HOSTED_AGENT_PROXY_SECRETS_FILE=/etc/agent-proxy/secrets.yaml
> ```
>
> プロキシの VM 上で、プロキシを再起動します：
>
> ```bash theme={null}
> sudo systemctl restart agent-proxy
> ```

> [tab] Kubernetes
>
> ポッドですでに `fsGroup` が設定されている場合は、それを維持してください。それ以外の場合は、プロキシのユーザーのみが属するグループを使用してください。
>
> これらの設定をプロキシのポッド仕様のコンテナ名の下に追加し、変更したポッド仕様をロールアウトします：
>
> ```yaml theme={null}
> spec:
>   securityContext:
>     fsGroup: <proxy-group-id>
>   containers:
>     - name: agent-proxy
>       env:
>         - name: SELF_HOSTED_AGENT_PROXY_SECRETS_FILE
>           value: /etc/agent-proxy-config/secrets.yaml
>       volumeMounts:
>         - name: secrets-file
>           mountPath: /etc/agent-proxy-config
>           readOnly: true
>         - name: secret-values
>           mountPath: /etc/agent-proxy-secrets
>           readOnly: true
>   volumes:
>     - name: secrets-file
>       configMap:
>         name: agent-proxy-secrets-file
>     - name: secret-values
>       projected:
>         defaultMode: 0440
>         sources:
>           - secret:
>               name: example-api-token
> ```
>
> 追加の Secret ごとに、`sources` の下に別の項目を追加します。

**5. プロキシが起動したことを確認する**

[`/readyz`](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy) が 200 を返すことを確認します。Kubernetes では、まず[ロールアウトを待ちます](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)。プロキシが起動しない場合は、ログ内の `secret config:` 行を探し、ファイルを修正してからプロキシを再起動してください。

**6. バンドルにカスタムコネクタを追加する**

[**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag) に移動し、[ランナーのセッションに適用される](https://code.claude.com/docs/ja/self-hosted-agent-proxy#which-sessions-get-bundle-credentials)バンドルを開きます。**What's in it** の下で **Add** をクリックし、**Connector** を選択してから **Custom connector** を選択します。

**Credential type** を **Bearer** に設定し、**Use secret references from your self-hosted agent proxy** チェックボックスが選択されていることを確認します。

**7. コネクタに参照を保存する**

ヘッダー名は `Authorization` のままにし、**Secret reference** 列に `example-api-token` を入力します。フォームは `secret:example-api-token` を保存します。

**Allowed websites** フィールドに `api.example.com` を入力します。ホストは、そのフィールドとエントリの `allowed_hosts` の両方に含まれている必要があります。

**8. セッションから参照をテストする**

`<path>` を、トークンなしでは 401 を返す `api.example.com` 上の読み取り専用パスに置き換えます。

ランナーのいずれかで新しいセッションを開始し、次のプロンプトを送信します：

```text wrap theme={null}
curl -sS -o /dev/null -w '%{http_code}\n' https://api.example.com/<path> を実行して、何が出力されるか教えてください。
```

200 はトークンが機能していることを意味します。401 の場合は、保存された値、その `Bearer ` プレフィックス、および **Allowed websites** フィールドを確認してください。403 または 502 の場合は、[Agent Proxy のセットアップが失敗した場合](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#if-agent-proxy-setup-fails)を参照してください。

後でエントリを追加または修正するには、新しいファイルをインストールするか ConfigMap を置き換えてから、プロキシを再起動します。Kubernetes では、その Deployment に対して `kubectl rollout restart` で再起動し、[ロールアウトを待ちます](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)。

### シークレット参照のトークンをローテーションする

サンプルトークンをローテーションするには、[セットアップ手順](#set-up-an-example-secret-reference)と同様に新しい値を保存し、セッションテストを繰り返します。次に古いトークンを失効させ、もう一度テストします。Kubernetes では、Secret を作成するコマンドに `--dry-run=client -o yaml` を追加し、その出力を同じコンテキストと名前空間で `kubectl replace -f -` にパイプします。フラグとパイプは `; unset TOKEN` の前に置いてください。

最初のテストの前に、プロキシが新しい値を使用していることを確認します：

* **`file:` の値**：プロキシは再起動なしで値を取得します。ポッドでは、ファイルは遅延の後に変更され、その遅延は 1 分を超えることがあるため、まずファイルの時刻を確認してください。古いトークンを失効させる前に、プロキシのコンテナで `ls -lL /etc/agent-proxy-secrets/example-api-token` を実行します。
* **`env:` の値または変更されたシークレットファイル**：プロキシを再起動します。
* **[クラウドシークレットマネージャー](#values-from-a-cloud-secret-manager)の値**：5 分待ちます。

### シークレットファイルのエントリを送信できるユーザー

組織の設定に保存された認証情報の編集を許可されたユーザーは、任意の参照で任意のエントリを指定できます。そのユーザーは、エントリのシークレットを、たとえばベアラーヘッダーで、その `allowed_hosts` 内のすべてのホストに送信させることができます。シークレットファイルには、各エントリにどの種類のシークレットが含まれているかは記録されません。

> [!WARNING]
>
> 各エントリには、必要な最小限のホストのリストを指定してください。AWS 全体をカバーするワイルドカードは、他の AWS 顧客が運用するエンドポイント（たとえば、その API Gateway や S3 ウェブサイトのホスト）もカバーします。`storage.googleapis.com` のように、誰でもバケットを所有できる正確なホストも共有される可能性があります。そのため、ファイルには、認証情報を編集できるすべてのユーザーに任せられるシークレットのみを保存してください。

## シークレット参照が機能する場所

シークレット参照は一部のフィールドとセッションでのみ機能し、保存できるのは一部のユーザーのみです：

* **フィールド**：ベアラーヘッダー値、Basic パスワード、OAuth 2.0 クライアントクレデンシャルのクライアントシークレットまたは秘密鍵、または OAuth 2.0 JWT ベアラーの秘密鍵。参照は、AWS SigV4 のシークレットアクセスキー、および Google Cloud サービスアカウントキーとそれと一緒に保存された追加のヘッダー値にも使用できます。
* **その他のフィールドと参照の種類**：認証情報の保存時に、Anthropic は他のフィールドにある参照や、`file:<path>` などの他の種類の参照を拒否します。
* **OAuth 2.0 クライアントクレデンシャル**：クライアントシークレットまたは秘密鍵が参照である認証情報に追加のヘッダーもある場合、フォームはその認証情報を保存しません。リソースまたは追加パラメーターがある認証情報は保存されますが、それを使用する各リクエストは拒否されます。
* **保存できるユーザー**：Slack 連携である [Claude Tag](https://claude.com/docs/claude-tag/overview) を管理する組織全体の権限を持つユーザー。1 つの Slack チャンネルに対する権限では不十分です。参照用のチェックボックスが表示されるユーザーについては、[フォームでシークレット参照が提供される場合](#when-the-form-offers-secret-references)を参照してください。
* **対象セッション**：参照は、セルフホスト Agent Proxy を経由するセッションでのみ機能します。

## シークレットファイルのエントリ

シークレットファイルは、Agent Proxy のマシン上にある YAML ファイルです。VM では、プロキシのアカウントが読み取れるが変更できないように、シークレットファイルをモード 640、`root:agent-proxy` にします。`SELF_HOSTED_AGENT_PROXY_SECRETS_FILE` 環境変数にそのパスを設定します。各エントリには、最大 256 文字の英字、数字、`.`、`_`、`-` からなる id があります。

このエントリは、ファイルから `api.example.com` に API トークンを送信します：

```yaml theme={null}
example-api-token:
  material: file:/etc/agent-proxy/secrets/example-api-token
  allowed_hosts: [api.example.com]
```

### シークレットファイルのエントリが許可するホスト

これらのルールは、Agent Proxy がシークレットを送信する先を制限します：

* **`allowed_hosts`**：必須です。各項目は、ドットを 1 つ以上含む正確なホスト、または `*.` と自分が管理する 2 つ以上のラベルからなるドメインです。単独の `*` は拒否され、一部の共有ドメインに対するワイルドカードも拒否されます。誰でも名前を登録できるドメインに対してワイルドカードを使用しないでください。シークレットの送信先を決めるのは、認証情報のホストではなくこのリストです。
* **Anthropic のホスト**：`allowed_hosts` に含めないでください。含めると、シークレットやプロキシが作成する Google Cloud ID トークンが Anthropic に届く可能性があります。
* **TLS のみ**：保存された認証情報をプレーン HTTP で送信することになるリクエストは HTTP 403 で拒否され、ホストには何も送信されません。`allowed_hosts` はポートを制限しません。

[シークレットファイルのエントリを送信できるユーザー](#who-can-send-a-secrets-file-entry)で説明しているように、各エントリには必要な最小限の `allowed_hosts` を指定してください。AWS または Google Cloud のキーで行われる S3 および Cloud Storage のコピーに対するベストエフォートのブロックを追加するには、[`storage` タイプのブロック](#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity)をオンにします。

### シークレットファイルのエントリの値のソース

これらのルールは、エントリの `material` フィールドと、Agent Proxy がシークレットファイルを読み取る方法を扱います：

* **`material`**：値のソースです。`file:<path>`、`env:<NAME>`、AWS では `aws-secretsmanager:<arn-or-name>`、Google Cloud では `gcp-secretmanager:projects/<project>/secrets/<secret>/versions/<version>` を指定します。値をファイルに書き込むことになる `inline:` は記述しないでください。`file:` の値はリクエストごとに読み取られるため、変更は再起動なしで適用されます。`env:` の値は起動時に読み取られます。
* **VM での `env:`**：シークレット値をユニットの `Environment=` 行に含めないでください。`file:` マテリアル、または root が所有するモード 600 の `EnvironmentFile=` を使用してください。そのファイルでは、systemd がバックスラッシュや引用符を含む値を変更する可能性があるため、`env:` は単純なトークンに限定してください。
* **読み取り**：プロキシはシークレットファイルを起動時にのみ読み取り、ファイルを解析できない場合は起動しません。読み取れない値、空の値、または制御文字を含む値を必要とする各リクエストは、HTTP 502 で拒否されます。

## 各シークレット値の内容

Agent Proxy は末尾の改行を削除し、残りを保存されたとおりに読み取るため、各シークレット値は認証情報タイプが必要とする形式で保存してください：

* **Bearer**：ヘッダー値全体をプレフィックス付きで保存します。たとえば `Bearer ` とトークンです。
* **Basic**：パスワードのみ。ユーザー名はフォームにプレーンテキストとして入力します。ユーザー名は空であってはならず、コロンや制御文字を含めることはできません。プロキシは 2 つをコロンで結合し、`Authorization: Basic` を送信します。
* **OAuth 2.0 クライアントクレデンシャル**：クライアントシークレット。クライアントシークレットまたは任意の秘密鍵（JWT ベアラーを含む）の場合、id の `allowed_hosts` には、トークン URL のホストと、認証情報が使用されるすべてのホストの両方を列挙する必要があります。いずれかが欠けている場合、プロキシはリクエストを拒否します。
* **秘密鍵**：クライアントクレデンシャルまたは JWT ベアラーの場合、暗号化されていない鍵の PEM テキストを改行なしで base64 エンコードしたもの。Linux では `base64 -w0 <key-file>`、macOS では `base64 -i <key-file>` を使用します。PKCS #1 または PKCS #8 形式の 2048～4096 ビットの RSA 鍵を使用してください。クライアントクレデンシャルでは、SEC 1 または PKCS #8 形式の P-256、P-384、または P-521 の EC 鍵も使用できます。
* **AWS SigV4**：認証情報全体を、`access_key_id` と `secret_access_key`、およびセッショントークンがある場合は `session_token` を含む 1 行の JSON として保存します。参照を含む SigV4 認証情報では、認証情報にはセッショントークンが保存されないため、セッショントークンはこの JSON に含めてください。
* **Google Cloud サービスアカウントキー**：キーファイルを、JSON または base64 として、どちらの場合も 1 行で保存します。エントリの `allowed_hosts` には、`oauth2.googleapis.com` と、トークンの送信先のホスト（プロキシがキーから ID トークンを作成する Identity-Aware Proxy（IAP）の背後にあるホストなど）を列挙する必要があります。

### 各シークレット値を入力して確認する

各値は、コマンドラインやチャットではなく、自分で入力してください。秘密鍵の base64 テキストなど、短いトークンより長い値は、ファイルまたは標準入力のパイプから渡してください。ターミナルは入力または貼り付けられた行を、Linux では 4,095 文字、macOS では 1,024 文字で切り詰めます。

各値は、出力して確認するのではなく、プロキシのアカウントとしてサイズで確認するか、秘密鍵の場合は `base64 -d <file> | openssl pkey -noout -passin pass:` で確認してください。

## クラウドシークレットマネージャーからの値

AWS または Google Cloud では、Agent Proxy は [AWS Secrets Manager](#aws-secrets-manager-references) または [Google Cloud Secret Manager](#google-cloud-secret-manager-references) から値を直接読み取ります。その他のシークレットマネージャーの場合は、[ルートスクリプトで各シークレットをファイルにコピー](#other-secret-managers-through-a-root-script)してください。

### AWS Secrets Manager 参照

AWS では、Agent Proxy は次の要件と制限のもとで AWS Secrets Manager を直接読み取ります：

* **`material` の値**：`aws-secretsmanager:<arn-or-name>`。シークレットの ARN、または `AWS_REGION` 変数で設定されたリージョン内のシークレット名を指定します。JSON オブジェクトを含むシークレットの 1 つの文字列フィールドを送信するには、`#<key>` を追加します。
* **アイデンティティ**：VM では、[別のソース](#where-the-agent-proxy-finds-its-aws-identity)が提供する場合を除き、インスタンスプロファイルです。Kubernetes では、EKS Pod Identity または IAM roles for service accounts（IRSA）を通じて[プロキシのポッドに独自の IAM ロールを付与](#where-the-agent-proxy-finds-its-aws-identity)します。アイデンティティには、それらのシークレットのみに対する `secretsmanager:GetSecretValue` と、カスタマーマネージドキーに対する `kms:Decrypt` が必要です。VM 上のどのプロセスもそのアイデンティティを使用できるため、`aws-secretsmanager:` マテリアルの場合は、それ以外の権限を付与しないでください。
* **`identity: aws_credentials` エントリがある場合**：セッションの呼び出しは、これらのシークレットを読み取るアイデンティティを使用します。[AWS の制限](#limit-aws-permissions-for-session-calls)を適用し、[Secrets Manager やその他のリスクのあるホスト](#hosts-to-keep-out-of-a-cloud-identity-entry)をそのエントリに含めないでください。
* **ネットワーク**：リージョンの Secrets Manager エンドポイント、またはその VPC エンドポイントへのアウトバウンド 443。
* **キャッシュ**：プロキシは各値を 5 分間再利用するため、ローテーションまたは失効した値が最大 5 分間使用され続ける可能性があります。

### Google Cloud Secret Manager 参照

Google Cloud では、Agent Proxy は次の要件と制限のもとで、自身の Google Cloud アイデンティティとして Secret Manager を読み取ります：

* **`material` の値**：`gcp-secretmanager:projects/<project>/secrets/<secret>/versions/<version>`。バージョンは数値、または `latest` などのエイリアスです。この値でバージョンが省略されている場合、プロキシは起動しません。
* **アイデンティティ**：VM では、[認証情報ファイル](#google-cloud-identity-for-the-agent-proxy)が別のアカウントを指定する場合を除き、アタッチされたサービスアカウントです。Kubernetes では、[Workload Identity を設定](#google-cloud-identity-for-the-agent-proxy)して、プロキシが Kubernetes サービスアカウントのアイデンティティとしてシークレットを読み取るようにします。アイデンティティには、それらのシークレットのみに対する Secret Manager Secret Accessor ロールを付与し、VM には `cloud-platform` スコープを付与します。VM 上のどのプロセスもそのアイデンティティを使用できるため、`gcp-secretmanager:` マテリアルの場合は、それ以外の権限を付与しないでください。
* **Workload Identity**：Kubernetes では、そのワークロード ID プールを共有するどのクラスターでも、その名前空間とサービスアカウントとして他に何も実行できないことを確認してください。
* **`identity: gcp_access_token` エントリがある場合**：セッションの呼び出しは、これらのシークレットを読み取るアイデンティティを使用します。[Google Cloud の制限](#limit-google-cloud-roles-for-session-calls)を適用し、[Secret Manager やその他のリスクのあるホスト](#hosts-to-keep-out-of-a-cloud-identity-entry)をそのエントリに含めないでください。
* **ネットワーク**：`secretmanager.googleapis.com` へのアウトバウンド 443。これは Private Google Access 経由で機能します。
* **キャッシュ**：プロキシは各値を 5 分間再利用するため、`latest` の背後にある新しいバージョンは 5 分以内に有効になり、無効化されたバージョンは 5 分以内に使用されなくなります。

### ルートスクリプトによるその他のシークレットマネージャー

AWS Secrets Manager または Google Cloud Secret Manager 以外のシークレットマネージャーの場合は、各シークレットをファイルにコピーするルートスクリプトを作成します。シークレットファイルでは、各ファイルを `file:` で指定します。

スクリプトは次の要件を満たす必要があります：

* **アクセス**：VM 自身のアイデンティティとしてサインインし、そのアイデンティティはそれらのシークレットのみを読み取れるようにします。VM 上のどのプロセスもそのアイデンティティを使用できるため、それ以外の権限を付与しないでください。
* **ファイル**：各値を、モード 755、`root:root` のディレクトリ内の `/run/agent-proxy-secrets/<id>` に、モード 600、プロキシのアカウント所有で書き込みます。そのディレクトリ内で `umask 077` のもとで作成した一時ファイルに書き込んでから、所定の位置に移動します。値をログに記録しません。
* **失効したシークレット**：タイムアウトなど「後で再試行」を意味する失敗の場合は、最後のファイルを保持します。削除または無効化されたシークレットなど、その他の失敗の場合はファイルを削除し、失効したシークレットが送信されないようにします。
* **サービス**：root が所有し、独自の root サービスから、起動時にプロキシの起動前に実行され、その後はタイマーで実行されます。プロキシのユニットからは実行しないでください。ローテーションで外された値や失効した値は最大 1 間隔の間使用され続ける可能性があり、「後で再試行」を意味する理由で取得が失敗し続ける間はさらに長くなります。

## 組織の設定からのシークレットを拒否する

組織の設定に保存されたシークレットを拒否するには、プロキシの環境で `SELF_HOSTED_AGENT_PROXY_ACCEPT_INLINE_SECRETS` を `false` に設定します。デフォルトでは、プロキシは、組織の設定に保存された認証情報から Anthropic が送信するシークレットとトークンを受け入れます。`false` にすると、プロキシはそのことを Anthropic に通知し、Anthropic はそのプロキシを経由するリクエストのうち、次のいずれかを必要とする各リクエストを拒否します：

* 組織の設定に保存されたシークレット
* バンドル内のルールが追加するヘッダー値
* OAuth サインイン用のトークン
* 保存された秘密鍵またはサービスアカウントキーから作成されたトークン

プロキシ自体も送信されたそのような値を拒否しますが、[プロキシが保持する Anthropic トークン](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy)（Anthropic API が直接受け入れるランナートークンとセッショントークン）は引き続き取得します。シークレットファイルへのシークレット参照を使用する認証情報は引き続き機能します。

設定が `false` の場合でも、Anthropic は組織の設定に保存した内容を引き続き保存します。デフォルトでは、[チェック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#request-details-in-each-check)には、Cookie、`Authorization` 以外のヘッダー内の API キー、クエリ文字列内のトークンなど、セッション自体のリクエストが保持する値が引き続き含まれます。

## セルフホスト Agent Proxy のクラウドアイデンティティ

[セルフホスト Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) に独自の AWS または Google Cloud アイデンティティを付与し、プロキシの[シークレットファイル](#secrets-file-entries)のエントリからそのアイデンティティを使用できます。

> [!WARNING]
>
> デフォルトでは、セッションは、プロキシのクラウドアイデンティティが権限を持つ呼び出しを、そのシークレットファイルのエントリに列挙されたホストに対して実行できます。これには書き込みやシークレットの読み取りも含まれます。エントリを追加する前に、次を含む [AWS](#limit-aws-permissions-for-session-calls) または [Google Cloud](#limit-google-cloud-roles-for-session-calls) の制限を適用してください：
>
> * **ロール**：Owner、Editor、または管理者レベルのロールやポリシー、あるいは IAM を管理する権限を付与しないでください。
> * **コンピューティング**：プロキシ、ランナー、または[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)をホストするアカウントやプロジェクトで、VM を変更する権限、ディスクを読み取る権限、コードをデプロイまたは実行する権限を付与しないでください。同じ制限は、プロキシのクラウドアイデンティティまたはシークレットがあるアカウントやプロジェクトにも適用されます。
> * **シークレット**：プロキシが読み取るシークレットに対してのみ読み取りアクセスを付与し、それ以外には付与しないでください。また、[シークレットストアやその他のリスクのあるホスト](#hosts-to-keep-out-of-a-cloud-identity-entry)をエントリに含めないでください。
> * **ブロック**：`SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` 環境変数を `all` に設定するか、`all` がブロックする呼び出しをセッションが必要とする場合はタイプのリストに設定します。[これらのブロック](#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity)はデフォルトでオフであり、ベストエフォートであるため、制限としてはアイデンティティの権限に依存してください。

## プロキシ独自の AWS アイデンティティ

AWS で、Agent Proxy にセッションのリクエストを自身の AWS アイデンティティとして署名させるには、シークレットファイルのエントリで、`material` フィールドの代わりに `identity: aws_credentials` を設定します。これにより、組織の設定に保存された認証情報がプロキシの AWS アイデンティティを使用する場合、プロキシはそのアイデンティティとしてリクエストに署名します。

プロキシはそのエントリの `allowed_hosts` に対してのみ署名します。`allowed_hosts` は正確なホストである必要があり、シークレットファイルにはそのようなエントリを 1 つしか含めることができません。Kubernetes では、このエントリを追加する前に[プロキシのポッドに独自の IAM ロールを付与](#where-the-agent-proxy-finds-its-aws-identity)してください。

### AWS アイデンティティエントリ用の認証情報を保存する

エントリを追加または変更した後、プロキシを再起動します。次に、[サンプル手順](#set-up-an-example-secret-reference)と同様に、[同じ条件](#when-the-form-offers-secret-references)のもとで、新しいカスタムコネクタをバンドルに追加します。次のフィールドに入力し、**Connect** をクリックします：

* **Credential type**：リストの **Self-hosted agent proxy** グループにある **AWS attached IAM role**
* **Allowed websites**：エントリのホスト

### Agent Proxy が AWS アイデンティティを見つける場所

Agent Proxy は、[`aws-secretsmanager:` マテリアル](#aws-secrets-manager-references)または `identity: aws_credentials` エントリのために AWS アイデンティティを必要とし、AWS SDK と同じ方法でそれを見つけます。ソースには、EKS Pod Identity、サービスアカウント用の IAM ロール、ECS タスクロール、EC2 インスタンスプロファイル、またはプロキシ用に設定された `AWS_*` 環境変数が含まれます。プロキシのアカウントに、個人のサインインや個人のアクセスキーを付与しないでください。

プロキシは、IAM Identity Center、`aws login`、または `credential_process` を使用するプロファイルを拒否します。Kubernetes では、EKS Pod Identity または IAM roles for service accounts（IRSA）を通じてプロキシのポッドに独自の IAM ロールを付与してください。ポッドに独自のロールやその他の AWS 認証情報がなく、インスタンスメタデータにアクセスできる場合、プロキシはノードのロールを使用します。

### セッションの呼び出しに対する AWS 権限を制限する

セッションの呼び出しについては、次の制限の範囲内で、呼び出しに必要なものだけをプロキシの AWS アイデンティティに付与してください：

* **コンピューティング**：[Agent Proxy VM とそのディスクを保護する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#protect-the-agent-proxy-vm-and-its-disk)で除外されている権限を付与しないでください。プロキシ、そのアイデンティティ、そのシークレット、ランナー、または[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)があるアカウントで、VM の管理やコードのデプロイまたは実行を許可しないでください。
* **ポリシーとロール**：`AdministratorAccess` などの管理者レベルのポリシーや CloudFormation アクションを付与しないでください。プロキシのロール、オーケストレーターのロール、またはプロキシのシークレットやプロキシ、ランナー、オーケストレーターのディスクを読み取れるロールに対する `iam:PassRole` を付与しないでください。これらのロールの引き受けや、これらのロールのもとで実行されるコードの変更を許可しないでください。
* **共有**：リソースポリシーやオブジェクト ACL の設定、リソースの共有、データのエクスポート、S3 Object Lock の保持とリーガルホールドの設定の変更や回避を許可しないでください。
* **データ**：各バケット独自の S3 ホストをエントリに列挙し、S3 アクセスをバケットとプレフィックスごとに付与し、S3 Block Public Access をオンのままにしてください。[Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)の[パス制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy)は、コピーが読み取るオブジェクトや、バッチ削除が削除するオブジェクトをチェックしません。S3 のコピーとバッチ削除を拒否するには、[`storage` タイプのブロック](#types-of-cloud-call-the-agent-proxy-can-block)をオンにします。

Amazon ECR、AWS CodeArtifact、Amazon S3 の読み取り専用ポリシーには、トークンを返す呼び出しが含まれる場合があります。そのようなトークンは、有効期限が切れるまで（最大 12 時間）プロキシの外部で機能します。セッションがそれらを必要とする場合を除き、アイデンティティのポリシーからそれらの呼び出しを除外してください。[`credentials` タイプのブロック](#types-of-cloud-call-the-agent-proxy-can-block)は、ECR、CodeArtifact、S3 Access Grants、S3 Express のトークン呼び出しをカバーします。

## Agent Proxy の Google Cloud アイデンティティ

シークレットファイルが [Google Cloud Secret Manager を読み取る](#google-cloud-secret-manager-references)場合、またはセッションのリクエストに [Google Cloud トークンを追加する](#google-cloud-tokens-from-the-proxy%E2%80%99s-identity)場合、Agent Proxy には Google Cloud アイデンティティが必要です。それ以外の場合は、このセクションをスキップしてください。

プロキシには、個人のサインインではなくサービスアカウントを付与してください。プロキシは、Google Cloud の Application Default Credentials と同じ方法でアカウントを見つけます：

* **Google Cloud VM または GKE 上**：`GOOGLE_APPLICATION_CREDENTIALS` 環境変数が設定されている場合を除き、プロキシは VM にアタッチされたサービスアカウント、または Workload Identity による Kubernetes サービスアカウントのアイデンティティを使用します。どちらもメタデータサーバーから取得します。GKE では、プロキシの Kubernetes サービスアカウントに Workload Identity を設定してください。設定しないと、プロキシがノードのサービスアカウントを使用できてしまうためです。
* **認証情報ファイルから**：Google Cloud 外のマシン上などでは、`GOOGLE_APPLICATION_CREDENTIALS` 環境変数にファイルのパスを設定します。プロキシは不正なファイルでも起動するため、テストリクエストを送信してください。
* **ネットワーク**：プロキシはプレーン HTTP でメタデータサーバーにアクセスします。HTTPS では、`secretmanager.googleapis.com` と、認証情報ファイルが指定するトークンホスト（`oauth2.googleapis.com`、`sts.googleapis.com`、`iamcredentials.googleapis.com` など）にアクセスします。これらの呼び出しは Private Google Access 経由で機能します。

認証情報ファイルは、サービスアカウントキー、Workload Identity 連携、またはソースがこれら 2 つのいずれかであるサービスアカウントの権限借用にすることができます。連携の場合、トークンはファイルから、またはループバックまたはリンクローカル IP アドレス上の URL から取得する必要があります。プロキシは AWS、実行可能ファイル、および証明書のソースを拒否します。

連携で ID トークンを使用するには、ファイルに `service_account_impersonation_url` が必要です。権限借用、または連携での ID トークンの場合、ソース認証情報または連携プリンシパルには、サービスアカウントに対する Service Account Token Creator ロールが必要です。

## プロキシのアイデンティティからの Google Cloud トークン

セッションのリクエストに Google Cloud トークンを追加するには、シークレットファイルのエントリで、`material` フィールドの代わりに `identity: gcp_access_token` または `identity: gcp_id_token` を設定します。

このようなエントリがある場合、Agent Proxy は自身の Google Cloud アイデンティティとしてトークンを作成し、エントリのホストへのリクエストに追加します。シークレットファイルには、各種類のエントリを 1 つずつしか含めることができません。

この例には、各種類のエントリが 1 つずつあります：

```yaml theme={null}
gcp-access:
  identity: gcp_access_token
  allowed_hosts: [storage.googleapis.com, bigquery.googleapis.com]
  scopes: [https://www.googleapis.com/auth/cloud-platform]
gcp-id:
  identity: gcp_id_token
  allowed_hosts: [example.com]
```

`gcp_access_token` エントリでは、`scopes` フィールドは、リクエストが要求できるスコープを制限します。トークンでできることを制限するには、`scopes` ではなく[アイデンティティのロール](#limit-google-cloud-roles-for-session-calls)に依存してください。`gcp_id_token` エントリでは、`audiences` フィールドで、許可された各ホストについて、そのホスト用のトークンの対象として許可されるオーディエンスのみを指定できます。何も列挙されていない場合、オーディエンスはホスト自身の URL である必要があります。

各エントリのホストを、そのタイプに応じて制限してください：

* **`gcp_access_token`**：Google の API ホストのみを列挙してください。プロキシは他のホストへの呼び出しを拒否するためです。独自の DNS 名を使用する Private Service Connect エンドポイントは、Google API ホストではありません。
* **`gcp_id_token`**：危険なクラウド呼び出しに対するほとんどのブロックはそのエントリをカバーしないため、Google の API ホストを `allowed_hosts` に含めないでください。

### Google Cloud トークンエントリ用の認証情報を保存する

エントリを追加または変更した後、プロキシを再起動します。次に、[サンプル手順](#set-up-an-example-secret-reference)と同様に、[同じ条件](#when-the-form-offers-secret-references)のもとで、新しいカスタムコネクタをバンドルに追加します。**Allowed websites** フィールドにエントリのホストを入力します。

**Credential type** を、リストの **Self-hosted agent proxy** グループにある、エントリの `identity` 値に対応するタイプに設定します。そのタイプのフィールドに入力し、**Connect** をクリックします：

* **`gcp_access_token`**：**GCP workload identity access token** を選択します。エントリに `scopes` が列挙されている場合は、**OAuth scopes (optional)** にそのリストにあるスコープのみを入力します。フィールドを空のままにするのは、エントリがデフォルトのスコープ `https://www.googleapis.com/auth/cloud-platform` を許可している場合のみにしてください。
* **`gcp_id_token`**：**GCP workload identity IAP** を選択します。**Audience** にサービスが想定するオーディエンスを入力するか、フィールドを空のままにして最初のホストの URL を使用します。すべてのホストがこのオーディエンスを取得します。エントリの `audiences` フィールドで、URL がオーディエンスと異なるホスト、またはすでにオーディエンスが列挙されているホストごとに、このオーディエンスを列挙してください。

### セッションの呼び出しに対する Google Cloud ロールを制限する

セッションの呼び出しについては、次の制限の範囲内で、呼び出しに必要なものだけをプロキシの Google Cloud アイデンティティに付与してください：

* **アイデンティティ**：自身として、[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)として、またはプロキシのシークレットやプロキシ、ランナー、オーケストレーターのディスクにアクセスできるアイデンティティとして、コードやコマンドを実行することを許可しないでください。これらのアイデンティティの権限借用を許可しないでください。
* **プロジェクト**：プロキシ、そのサービスアカウント、そのシークレット、ランナー、またはオーケストレーターがあるプロジェクトでコードをデプロイすることを許可しないでください。任意のプロジェクトでのモデル呼び出しには、`aiplatform.endpoints.predict` を含むカスタムロールを使用してください。`roles/aiplatform.user` ではトレーニングジョブも実行できるためです。
* **ロール**：自身、オーケストレーターのサービスアカウント、またはそれらのプロジェクト、フォルダー、組織に対する Service Account User や Service Account Token Creator を付与しないでください。Owner、Editor、またはロールを付与したりサービスアカウントキーを作成したりするロールを付与しないでください。[認証情報ファイル](#google-cloud-identity-for-the-agent-proxy)の連携や権限借用に必要な Token Creator の付与はそのままにしておいてください。その付与を持つ連携プリンシパルやソース認証情報をセッションに使用させないでください。
* **データ**：管理者ロールなしで、バケットまたはデータセットごとにアクセスを付与してください。セッションで BigQuery クエリを実行できるようにするには、プロジェクトに対する BigQuery Job User も付与します。セッションが書き込めるバケットについては、均一なバケットレベルのアクセスと公開アクセス防止をオンにしてください。

[バンドルのメソッドとパスの制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy)はリクエストに示される内容のみをチェックするため、バッチリクエストやコピーリクエストは、アイデンティティがアクセスできる他のオブジェクトに作用する可能性があります。バッチリクエストを拒否するには、少なくとも 1 つの[ブロックのタイプ](#types-of-cloud-call-the-agent-proxy-can-block)をオンにします。`storage` タイプは一部の Cloud Storage のコピーもカバーします。

[Agent Proxy VM とそのディスクを保護する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#protect-the-agent-proxy-vm-and-its-disk)で除外されている権限（ディスクの読み取りなど）を、プロキシの Google Cloud アイデンティティに付与しないでください。各 VM のディスクとサービスアカウントから組織まで、各レベルでロールを確認してください。読み取り専用ロールにもディスクへの読み取りアクセスを含むものがあるため、それらも確認してください。

## プロキシのアイデンティティからの危険なクラウド呼び出しをブロックする

シークレット、クラウド認証情報、またはプロキシのマシンを露出させる可能性のあるセッションの呼び出しに対してベストエフォートのブロックを追加するには、`SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` 環境変数を設定します。この変数は、`identity: aws_credentials` または `identity: gcp_access_token` エントリを使用する呼び出しに適用され、`gcp_id_token` エントリには部分的に適用されます。デフォルトでは空であり、これらの呼び出しはいずれもブロックされません。

`all` を設定するか [`storage` タイプ](#types-of-cloud-call-the-agent-proxy-can-block)を列挙すると、保存されたキーなど別の認証情報で行われた S3 および Cloud Storage のコピーも失敗する可能性があります。それらの認証情報に適用されるタイプは他にないため、それら自身の権限で制限してください。ブロックはベストエフォートであるため、制限としてはアイデンティティの [AWS 権限](#limit-aws-permissions-for-session-calls)または [Google Cloud ロール](#limit-google-cloud-roles-for-session-calls)に依存し、[エントリに含めないホスト](#hosts-to-keep-out-of-a-cloud-identity-entry)を確認してください。

設定する値は、セッションがアイデンティティで何を行うかによって異なります：

* **S3 の読み取り、Google Cloud の `GET` 読み取り、BigQuery クエリのみ**：`all` を設定します。これはすべての[呼び出しのタイプ](#types-of-cloud-call-the-agent-proxy-can-block)をブロックします。その場合、AWS アイデンティティとしてのセッションの呼び出しは、バケット独自のホスト上での S3 読み取りに限定されます。`gcp_access_token` エントリでは、BigQuery のクエリとジョブ、およびどのタイプもブロックしない `GET` と `HEAD` の読み取りのみが通過します。
* **その他の呼び出し**：セッションが必要としない呼び出しの[タイプ](#types-of-cloud-call-the-agent-proxy-can-block)のみを列挙します。セッションが書き込みを行う場合、他の AWS サービスを呼び出す場合、または Google Cloud の Agent Platform での予測など Google Cloud の呼び出しを `POST` として送信する場合は、`read-only` を省略してください。他の 4 つのタイプをブロックするには、`secrets,credentials,compute,storage` を設定します。

ブロックをオンにするには、[変数を設定してプロキシを再起動します](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service)。次に、プロキシのログに、設定した値を含む `agent_proxy_dangerous_cloud_calls_blocked` 行があることを確認します。この行がない場合、ブロックはオフになっているため、[プロキシを更新](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#update-the-agent-proxy-or-replace-its-key)してください。

### Agent Proxy がブロックできるクラウド呼び出しのタイプ

一部のタイプのクラウド呼び出しをブロックするには、`SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` 環境変数を `secrets,credentials` のようなカンマ区切りのリストに設定します。リストに不明な値が含まれている場合、プロキシは起動しません。あるタイプの呼び出しが、別のタイプがブロックするアクセスにつながる可能性があるため、可能な場合は `all` を使用してください。

Anthropic の[各リクエストのチェック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#request-details-in-each-check)がブロックを適用するため、プロキシのバージョンが変わらなくても呼び出しが失敗し始める可能性があります。これは、ブロックしているタイプに Anthropic が呼び出しを追加した場合や、`all` を使用している間に Anthropic がタイプを追加した場合に発生します。タイプのセットを固定するには、名前で列挙してください。

次の表は、各タイプがブロックするサービスと呼び出しの例を示しています：

| タイプ | AWS | Google Cloud |
| :- | :- | :- |
| `secrets` | Secrets Manager、Systems Manager API、KMS | Secret Manager、Parameter Manager、Cloud KMS |
| `credentials` | STS、IAM、および別のサービスのトークンを返す一部の呼び出し | STS、IAM、API キー、`setIamPolicy` 呼び出し、および Cloud Build や GKE などのサービス |
| `compute` | EC2 と EBS | 書き込みを行う、または VM のシリアルコンソール出力やスクリーンショットを読み取る Compute Engine の呼び出し |
| `storage` | S3 のコピーとバッチ削除 | 一部の Cloud Storage のコピー |
| `read-only` | バケットまたはアクセスポイント独自のホスト上での S3 の `GetObject`、`HeadObject`、`HeadBucket`、`ListObjects`、`ListObjectsV2`、`GetBucketLocation` を除くすべての呼び出し | `GET` と `HEAD` の読み取り、および BigQuery のクエリとジョブを除くすべての呼び出し |

いずれかのタイプを列挙すると、AWS CloudFormation の呼び出し、Google Cloud のバッチリクエスト、Google API に送信されるフォーム本文など、これらのサービスに間接的に到達する一部の呼び出しも失敗します。

Google Cloud では、`read-only` タイプには次の制限があります：

* **シークレットと認証情報の読み取り**：単独では、Secret Manager の読み取りなど、他のタイプがブロックする `GET` 呼び出しを許可します。他のタイプと一緒に列挙するか、`all` を設定してください。
* **BigQuery**：`all` の場合でも、クエリとジョブはデータの書き込みやエクスポートを行える可能性があります。アイデンティティには、BigQuery Data Viewer と BigQuery Job User 以外の BigQuery ロールを付与しないでください。これらのロールでもエクスポートは可能です。ジョブは、アイデンティティに書き込みアクセスを付与している任意のデータセットやバケットにも書き込めます。データの送信先を制限するには [VPC Service Controls](https://docs.cloud.google.com/bigquery/docs/vpc-sc) を使用してください。

### クラウドアイデンティティエントリに含めないホスト

`aws_credentials` または `gcp_access_token` エントリを使用する呼び出しはプロキシのクラウドアイデンティティとして実行されるため、セッションがそのクラウドシークレットを読み取ったり、プロキシの外部で機能するクラウド認証情報を取得したりする可能性があります。

> [!WARNING]
>
> `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` 環境変数を設定するかどうかにかかわらず、次の種類のホストをそのエントリの `allowed_hosts` に含めないでください：
>
> * **シークレットストアとキーストア**：AWS Secrets Manager、AWS Systems Manager、AWS KMS、Google Cloud Secret Manager、Parameter Manager、Cloud KMS など
> * **アイデンティティサービス**：STS や IAM など
> * **AWS CloudFormation**
> * **呼び出し元としてコマンドを実行するサービス**：`cloudcli.googleapis.com` や `geminicloudassist.googleapis.com` など
> * **共有ホスト**：複数の Google API を提供する `www.googleapis.com` など
>
> EC2、Lambda、ECS、Compute Engine など、VM を管理したりコードをデプロイまたは実行したりするサービスを列挙する前に、[AWS](#limit-aws-permissions-for-session-calls) または [Google Cloud](#limit-google-cloud-roles-for-session-calls) の制限を適用してください。プロキシ、そのアイデンティティ、そのシークレット、ランナー、または[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)があるアカウントやプロジェクトで、アイデンティティに VM の管理やコードのデプロイまたは実行を許可しないでください。
>
> `read-only` タイプがない場合、Lambda の呼び出しやほとんどの ECS の呼び出しなど、これらの呼び出しの一部はブロックされないままになります。`all` の場合でも、Compute Engine のほとんどの `GET` 読み取りはブロックされません。

## 次のステップ

* [フックと秘匿化](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md)：リクエストフック、ヘッダーとクエリの値の秘匿化、ヘッダーの削除
* [セルフホスト Agent Proxy が Anthropic に送信する内容](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md)：データフロー、リクエストのチェック、API 呼び出し、GitHub トラフィック
* [Agent Proxy リファレンス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md)：設定、終了ステータス、ファイル、ポート、拒否されるアドレス範囲
