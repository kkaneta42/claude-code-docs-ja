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

# AWS に Claude apps gateway をデプロイする

> AWS で Claude apps gateway を実行する実装例：ECS Fargate または EKS、Amazon RDS for PostgreSQL、AWS Secrets Manager、および Amazon Bedrock への IAM ロール認証。

> [!NOTE]
>
> このページは、AWS で Claude apps gateway を実行する 1 つの方法を説明しています。この設定は、サポートされている本番環境デプロイメントではなく、カスタマー管理インフラストラクチャの実装例です。各部分がどのように組み合わさるかを確認してから、自分の環境に適応させてください。プラットフォーム非依存の要件については、[デプロイメントガイド](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md)を参照してください。

この例では、Amazon Bedrock をモデルアップストリームとして使用し、[Amazon ECS](https://aws.amazon.com/ecs/) を [AWS Fargate](https://aws.amazon.com/fargate/) で実行するか、[Amazon EKS](https://aws.amazon.com/eks/) をコンピュートに使用して、AWS に Claude apps gateway をプロビジョニングします。[Okta](https://www.okta.com/) は例の ID プロバイダー（IdP）ですが、OpenID Connect（OIDC）準拠の任意の IdP が機能します。IdP ごとの詳細については、[ID プロバイダーのセットアップ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#identity-provider-setup)を参照してください。

> [!NOTE]
>
> Bedrock は AWS 上の唯一の Claude アップストリームではありません。ゲートウェイは、Bedrock の代わりに、または Bedrock と並行して、AWS 認証と AWS Marketplace 課金を備えた Anthropic 運営の Claude API である Claude Platform on AWS もサポートしています。そのアップストリームエントリ、認証情報、および IAM 権限は、このページの Bedrock スコープのものとは異なります。[Claude Platform on AWS アップストリームリファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#claude-platform-on-aws)は何が変わるかをカバーしており、このページの残りは変わらずに適用されます。

## アーキテクチャ

Claude apps gateway は、開発者が IdP を通じてサインインするネットワーク上のプライベート HTTPS エンドポイントとして実行されます。Claude Code セッションは、ゲートウェイの IAM ロールを通じて Amazon Bedrock 上の Claude モデルに到達するため、モデル認証情報は開発者マシンに到達しません。

![AWS 上の Claude apps gateway の図：Claude Code クライアントは HTTPS 経由でゲートウェイ（ECS Fargate または EKS）の前にある内部アプリケーションロードバランサーに接続します。ゲートウェイは、セッション状態用の Amazon RDS for PostgreSQL インスタンスとともにプライベートサブネット内で実行されます。ゲートウェイは OIDC 経由でユーザーを企業 IdP に対してサインインさせ、AWS Secrets Manager からシークレットを読み取り、IAM ロールを使用してモデルリクエストを Amazon Bedrock に転送し、デプロイ時に Amazon ECR からイメージをプルします。](https://mintcdn.com/claude-code/PHweeRmDUYEKff49/images/claude-gateway-aws-architecture.svg?fit=max\&auto=format\&n=PHweeRmDUYEKff49\&q=85\&s=8599cc34aa28522cde208ee831439bb4)

例のアーキテクチャ。Amazon Bedrock をモデルアップストリームとして使用しています。Claude Platform on AWS アップストリームは同じ位置を占めます。

この例では、以下の AWS リソースを使用します：

* **Amazon ECS on AWS Fargate** サービスまたは **Amazon EKS** デプロイメント（ゲートウェイコンテナを実行）
* **Amazon ECR** リポジトリ（ゲートウェイイメージ用）
* **Amazon RDS for PostgreSQL** インスタンス（プライベートサブネット内、公開アクセス不可、ゲートウェイの[ストア](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#store)用）
* **AWS Secrets Manager** シークレット（JWT 署名キー、OIDC クライアントシークレット、Postgres URL 用）
* **IAM ロール**（`bedrock:InvokeModel`、`bedrock:InvokeModelWithResponseStream`、`bedrock:CountTokens` 権限付き、ECS タスクロールとしてアタッチされるか、EKS 上の IAM Roles for Service Accounts（IRSA）経由でバインドされる）
* **内部アプリケーションロードバランサー**（HTTPS 用）

## 前提条件

開始する前に、以下を用意してください。

* [この例のリソース](#architecture)を作成する権限を持つ AWS アカウント
* [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) がインストールされ[認証済み](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-authentication.html)であること、および [Docker](https://docs.docker.com/get-started/get-docker/) がローカルにインストールされていること
* 異なるアベイラビリティゾーンに少なくとも 2 つの[プライベートサブネット](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)を持つ [VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)。[NAT ゲートウェイ](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)を通じたアウトバウンドインターネットアクセスがあること。内部ロードバランサーは 2 つの AZ のサブネットが必要であり、ゲートウェイは Bedrock および IdP へのエグレスが必要です
* リダイレクト URI が `https://<gateway-host>/oauth/callback` の Okta OIDC ウェブアプリケーション。[ID プロバイダーのセットアップ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#identity-provider-setup)を参照してください
* ゲートウェイ用の TLS ホスト名。通常は [Route 53 プライベートホストゾーン](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-private.html)内の内部 DNS 名でロードバランサーを指し、そのホスト名用の [ACM 証明書](https://docs.aws.amazon.com/acm/latest/userguide/gs.html)があり、インポートされているか、[AWS Private CA](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html)によって発行されていること

### 環境変数を設定する

このページのコマンドはシェルから 4 つの値を読み込みます。`AWS_REGION`、`ACCOUNT_ID`、`VPC_ID`、および `PRIVATE_SUBNETS` です。

必要な Claude モデルを Bedrock が提供する US リージョンを選択してください。このウォークスルーはゲートウェイの組み込みモデルカタログに依存しており、これは `us.anthropic.*` 推論プロファイルに解決され、IAM ポリシーはそれらの ARN を許可します。US 以外のリージョンでは、そのジオの推論プロファイル ID を含む [`models:` ブロック](https://code.claude.com/docs/ja/claude-apps-gateway-config#models)を追加し、IAM ポリシーの ARN プレフィックスを変更して一致させてください。

VPC ID が手元にない場合は、`aws ec2 describe-vpcs` で VPC をリストアップし、その VPC のサブネットをリストアップして、異なるアベイラビリティゾーンにある 2 つのプライベートサブネットを見つけてください。

```bash theme={null}
aws ec2 describe-subnets --filters "Name=vpc-id,Values=<your-vpc-id>" \
  --query 'Subnets[].{ID:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock}' --output table
```

続行する前に、4 つすべてをエクスポートしてください。

```bash theme={null}
export AWS_REGION=us-east-1   # 必要な Claude モデルを Bedrock が提供する US リージョン
export ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export VPC_ID=<your-vpc-id>
export PRIVATE_SUBNETS="<subnet-id-a> <subnet-id-b>"
```

## ゲートウェイをデプロイする

以下の手順は、`aws` コマンドを使用して完全なデプロイをプロビジョニングします。

**1. セキュリティグループを作成する**

3 つのセキュリティグループがトラフィックパスをチェーンし、次のインバウンドトラフィックのみを許可します。

* 企業ネットワークからロードバランサーへの 443 番ポート
* ロードバランサーからゲートウェイへの 8080 番ポート
* ゲートウェイから Postgres への 5432 番ポート

グループとそのルールを作成します。

```bash theme={null}
ALB_SG="$(aws ec2 create-security-group --group-name claude-gateway-alb \
  --description "Claude gateway ALB" --vpc-id "$VPC_ID" \
  --query GroupId --output text)"
GW_SG="$(aws ec2 create-security-group --group-name claude-gateway-svc \
  --description "Claude gateway service" --vpc-id "$VPC_ID" \
  --query GroupId --output text)"
DB_SG="$(aws ec2 create-security-group --group-name claude-gateway-db \
  --description "Claude gateway Postgres" --vpc-id "$VPC_ID" \
  --query GroupId --output text)"

aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" \
  --protocol tcp --port 443 --cidr <your-corporate-cidr>
aws ec2 authorize-security-group-ingress --group-id "$GW_SG" \
  --protocol tcp --port 8080 --source-group "$ALB_SG"
aws ec2 authorize-security-group-ingress --group-id "$DB_SG" \
  --protocol tcp --port 5432 --source-group "$GW_SG"
```

EKS では、`$ALB_SG` と `$GW_SG` は使用されません。それらに代わるものについては、デプロイステップの EKS タブで説明しています。

**2. IAM ロールを作成して使用例フォームを送信する**

ゲートウェイは、Bedrock で Claude モデルを呼び出す権限のみを持つ専用タスクロールで実行されます。[Bedrock アップストリームリファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#amazon-bedrock)に従い、ポリシーはクロスリージョン推論プロファイル ARN と基盤となるファウンデーションモデル ARN の両方をカバーする必要があります。

```bash theme={null}
cat > bedrock-invoke.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream", "bedrock:CountTokens"],
    "Resource": [
      "arn:aws:bedrock:${AWS_REGION}:${ACCOUNT_ID}:inference-profile/us.anthropic.*",
      "arn:aws:bedrock:*::foundation-model/anthropic.*"
    ]
  }]
}
EOF
cat > ecs-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ecs-tasks.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name claude-gateway-task \
  --assume-role-policy-document file://ecs-trust.json
aws iam put-role-policy --role-name claude-gateway-task \
  --policy-name bedrock-invoke --policy-document file://bedrock-invoke.json
```

ECS には実行ロールも必要です。これは ECS エージェント自体が ECR からイメージをプルし、後で作成される Secrets Manager 値を注入するために使用します。

```bash theme={null}
aws iam create-role --role-name claude-gateway-execution \
  --assume-role-policy-document file://ecs-trust.json
aws iam attach-role-policy --role-name claude-gateway-execution \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
cat > secrets-read.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
    "Resource": [
      "arn:aws:secretsmanager:${AWS_REGION}:${ACCOUNT_ID}:secret:gateway-jwt-secret-??????",
      "arn:aws:secretsmanager:${AWS_REGION}:${ACCOUNT_ID}:secret:gateway-oidc-client-secret-??????",
      "arn:aws:secretsmanager:${AWS_REGION}:${ACCOUNT_ID}:secret:gateway-postgres-url-??????"
    ]
  }]
}
EOF
aws iam put-role-policy --role-name claude-gateway-execution \
  --policy-name read-gateway-secrets --policy-document file://secrets-read.json
```

シークレットごとに 1 つの ARN を指定し、Secrets Manager が追加する 6 文字のランダムな文字と正確に一致する末尾の `-??????` を維持してください。`*` ワイルドカードでは、共有アカウント内の他のシークレットにも一致してしまいます。

IAM ポリシーはゲートウェイに Bedrock を呼び出す権限を付与し、Bedrock は商用リージョンでデフォルトでモデルアクセスを有効にします。残りのアカウントレベルのゲートは Anthropic の 1 回限りの使用例フォームです。アカウント内の誰もそれを送信していない場合は、[Amazon Bedrock コンソール](https://console.aws.amazon.com/bedrock/)を開き、モデルカタログから Anthropic モデルを選択して、フォームを完成させます。アクセスは送信直後に付与されます。[Amazon Bedrock 上の Claude Code](https://code.claude.com/docs/ja/amazon-bedrock.md#1-submit-use-case-details) で AWS Organizations フォームと送信者が必要な IAM 権限を参照してください。

EKS トラックは、2 つの ECS ロールの代わりに IRSA ロール上で両方のポリシードキュメントを再利用します。デプロイステップを参照してください。

**3. Amazon RDS for PostgreSQL をプロビジョニングする**

インスタンスはプライベートサブネットで Postgres 16 を実行し、パブリックアドレスを持たず、ストレージ暗号化が有効です。

まず、プライベートサブネットにデータベースを配置するサブネットグループと、`rds.force_ssl=1` を使用してサーバーがプレーンテキスト接続を拒否するパラメータグループを作成します。

```bash theme={null}
aws rds create-db-subnet-group --db-subnet-group-name claude-gateway-db \
  --db-subnet-group-description "Claude gateway" --subnet-ids $PRIVATE_SUBNETS

PG_VERSION=16
PG_FAMILY="postgres${PG_VERSION}"
aws rds create-db-parameter-group --db-parameter-group-name claude-gateway-db \
  --db-parameter-group-family "$PG_FAMILY" \
  --description "Claude gateway - require TLS on every connection"
aws rds modify-db-parameter-group --db-parameter-group-name claude-gateway-db \
  --parameters "ParameterName=rds.force_ssl,ParameterValue=1,ApplyMethod=immediate"
```

次に、生成されたマスターパスワードでインスタンスを作成します。

```bash theme={null}
PGPASS="$(openssl rand -hex 24)"
aws rds create-db-instance --db-instance-identifier claude-gateway-db \
  --engine postgres --engine-version "$PG_VERSION" \
  --db-instance-class db.t4g.micro \
  --allocated-storage 20 --db-name claude_gateway \
  --master-username gateway --master-user-password "$PGPASS" \
  --db-subnet-group-name claude-gateway-db \
  --db-parameter-group-name claude-gateway-db \
  --vpc-security-group-ids "$DB_SG" \
  --no-publicly-accessible --storage-encrypted
```

リテラル `--master-user-password` 引数は、コマンド実行中のプロセステーブルおよび監査/EDR ログに表示されます。共有またはモニタリングされたホストでは、バンドルの `setup.sh` と同様に、代わりに `0600` ファイルから `--cli-input-json` を介してパスワードを渡してください。

インスタンスが起動するのを待ちます。これには数分かかる場合があります。その後、プライベートエンドポイントを読み取り、ゲートウェイが使用する接続文字列を組み立てます。

```bash theme={null}
aws rds wait db-instance-available --db-instance-identifier claude-gateway-db
DB_HOST="$(aws rds describe-db-instances --db-instance-identifier claude-gateway-db \
  --query 'DBInstances[0].Endpoint.Address' --output text)"
GATEWAY_POSTGRES_URL="postgres://gateway:${PGPASS}@${DB_HOST}:5432/claude_gateway?sslmode=verify-full"
```

`sslmode=verify-full` により、ゲートウェイは接続を暗号化し、RDS サーバー証明書のチェーンとホスト名を検証します。

**4. gateway.yaml を書き込む**

`upstreams` ブロックは `auth: {}` で Bedrock を指します。ゲートウェイは ECS のタスクロールまたは EKS の IRSA ロールから AWS デフォルト認証情報チェーンを介して認証します。すべてのフィールドについては、[設定リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config.md)を参照してください。

2 つの `listen` フィールドは、ゲートウェイの前段にあるものを記述します。

* `public_url`：外部 `https://` オリジン。ループバック以外へのバインドでは必須です。[`listen` リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config#listen)を参照してください。ゲートウェイは IdP `redirect_uri` と検出ドキュメントをこの値からのみ構築し、`X-Forwarded-*` ヘッダーからは構築しません。
* `trusted_proxies`：フロントエンドのソース範囲。ゲートウェイは TCP ピアがこのリストにある場合にのみ `X-Forwarded-For` を尊重し、信頼できるホップを過ぎてチェーンをたどります。そのため、IP ごとのサインインレート制限と監査イベントは、ロードバランサーの IP ではなく開発者の IP を記録します。

両方のトラックでフロントエンドは内部 ALB であり、そのノードはアタッチされたサブネットからアドレスを取得します。`trusted_proxies` をそれらのサブネットの CIDR に設定します。これはそれらのサブネット内のすべてのホストをプロキシとして信頼します。ALB のイングレスソース（企業 CIDR）がそれらと重複しないようにし、`X-Forwarded-For` を介してクライアント IP をスプーフできる信頼できないワークロードとサブネットを共有しないでください。

独自のホスト名、サブネット CIDR、Okta の値、メールドメイン、リージョンを指定して、この設定を `gateway.yaml` として保存します。

```yaml gateway.yaml theme={null}
listen:
  host: 0.0.0.0
  port: 8080
  public_url: https://claude-gateway.internal.example.com
  trusted_proxies: [<your-alb-subnet-cidrs>]

oidc:
  issuer: https://example.okta.com
  client_id: 0oa1example2
  client_secret: ${OIDC_CLIENT_SECRET}           # EKS: ${file:/secrets/oidc-client-secret}
  allowed_email_domains: [example.com]
  # Okta org 認可サーバーは、メールとグループを省略した薄い id_token を返します。
  # ゲートウェイは /userinfo からそれらを入力します。
  userinfo_fallback: true
  # Okta は、`groups` スコープがリクエストされ、アプリのグループクレーム
  # フィルターがそれらを許可する場合にのみグループを発行します。
  scopes: [openid, profile, email, offline_access, groups]

session:
  jwt_secret: ${GATEWAY_JWT_SECRET}              # EKS: ${file:/secrets/jwt-secret}
  ttl_hours: 8 # セッションの有効期間。より厳密な
# 取り消しのためには 1 に向けて下げます

store:
  postgres_url: ${GATEWAY_POSTGRES_URL}          # EKS: ${file:/secrets/postgres-url}
  # readiness_grace_seconds: 300                 # RDS フェイルオーバー中も
# ヘルスチェックを通過し続けます

upstreams:
  - provider: bedrock
    region: <your-region>                        # IAM ポリシーの ARN がカバーするように
# $AWS_REGION と一致させます
    auth: {} # AWS デフォルト認証情報チェーン：
# ECS タスクロール、または EKS の IRSA
```

> [!NOTE]
>
> `oidc` ブロックのみが Okta 固有です。Microsoft Entra ID を代わりに使用するには、`issuer` を `https://login.microsoftonline.com/<tenant-id>/v2.0` に設定し、`userinfo_fallback` キーと `groups` スコープを削除します。Entra グループで [`managed.policies`](https://code.claude.com/docs/ja/claude-apps-gateway-config#managed) を一致させるには、[Microsoft Entra ID を設定する](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#configure-microsoft-entra-id)を参照してください。

**5. AWS Secrets Manager にシークレットを保存する**

3 つのシークレットを作成します。IAM ステップからの実行ロールはすでにそれらを読み取ることができます。

```bash theme={null}
aws secretsmanager create-secret --name gateway-jwt-secret \
  --secret-string "$(openssl rand -base64 32)"
aws secretsmanager create-secret --name gateway-oidc-client-secret \
  --secret-string '<your-okta-client-secret>'
aws secretsmanager create-secret --name gateway-postgres-url \
  --secret-string "$GATEWAY_POSTGRES_URL"
```

各呼び出しが出力する ARN に注意してください。ECS タスク定義は ARN でシークレットを参照します。

> [!NOTE]
>
> リテラル `--secret-string` 引数は、各コマンド実行中のプロセステーブルおよび監査/EDR ログに表示されます。共有またはモニタリングされたホストでは、値を `0600` ファイルに入れ、代わりに `--secret-string file://<path>` を渡してください。

`gateway.yaml` ファイルにはシークレット値が含まれていません。すべての認証情報は [`${VAR}` または `${file:...}` 展開](https://code.claude.com/docs/ja/claude-apps-gateway-config#secret-expansion)を通じてブート時に解決されるためです。

設定とシークレットがコンテナに到達する方法は、トラックごとに異なります。

* ECS では、次のステップのビルドが `gateway.yaml` をイメージにコピーし、タスク定義は 3 つのシークレットを環境変数として注入します。
* EKS では、`gateway.yaml` を ConfigMap からマウントし、シークレットを `/secrets` のファイルとしてマウントし、`${file:/secrets/...}` として参照します。Kubernetes Secrets を External Secrets Operator または Secrets Store CSI ドライバーの AWS プロバイダーで Secrets Manager からソースするか、`kubectl` で直接作成します。

**6. イメージをビルドして Amazon ECR にプッシュする**

[コンテナイメージ要件](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#container-image)に従ってイメージをビルドし、`linux-x64` glibc バイナリをビルドコンテキストの `./claude` に配置します。

独自の Dockerfile を作成するか、バンドルの [`Dockerfile`](https://github.com/anthropics/claude-code/blob/main/examples/gateway/aws/Dockerfile)から始めます。これは、前のステップで記入した `gateway.yaml` をイメージにコピーして `/etc/claude/gateway.yaml` に配置します。ECS では、独自の Dockerfile でもファイルをそのパスにコピーする必要があります。

イメージには、接続文字列の `sslmode=verify-full` のトラストアンカーとして AWS RDS 証明書バンドルも必要です。

AWS は証明書バンドルをローテーションするため、ビルドごとにビルドコンテキストにダウンロードします。

```bash theme={null}
curl -fL --proto '=https' -o rds-global-bundle.pem \
  https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
```

独自の Dockerfile を作成する場合は、証明書バンドルをコピーして信頼する 2 行を追加してください。

```dockerfile theme={null}
COPY rds-global-bundle.pem /etc/claude/rds-global-bundle.pem
ENV NODE_EXTRA_CA_CERTS=/etc/claude/rds-global-bundle.pem
```

ECR リポジトリを作成し、Docker をそれにサインインします。イミュータブルタグにより、デプロイステップがピンする `<version>` タグが後で別のイメージに気付かないうちに再ポイントされることはありません。

```bash theme={null}
aws ecr create-repository --repository-name claude-gateway \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true
aws ecr get-login-password --region "$AWS_REGION" \
  | docker login --username AWS --password-stdin \
    "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
```

イメージをビルドしてプッシュします。以下のタスク定義は `linux/amd64` を実行するため、プラットフォームはここで一致する必要があります。Fargate on ARM64（Graviton）の場合は、`linux-arm64` バイナリで `linux/arm64` をビルドし、代わりに `cpuArchitecture` を `ARM64` に設定します。

```bash theme={null}
docker build --platform=linux/amd64 \
  -t "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/claude-gateway:<version>" .
docker push "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/claude-gateway:<version>"
```

**7. デプロイ**

> [tab] ECS Fargate
>
> クラスターと、ゲートウェイの stderr 用のロググループを作成します。stderr には監査イベントと運用ログの両方が含まれます。保持期間は別の呼び出しで設定し、設定しない場合、CloudWatch はログを永久に保持します。90 日を監査保持ポリシーに合わせて調整してください。
>
> ```bash theme={null}
> aws ecs create-cluster --cluster-name claude-gateway
> aws logs create-log-group --log-group-name /ecs/claude-gateway
> aws logs put-retention-policy --log-group-name /ecs/claude-gateway \
>   --retention-in-days 90
> ```
>
> Secrets Manager ステップからのシークレット ARN を使用してタスク定義を書き込みます。
>
> ```json claude-gateway-task.json theme={null}
> {
>   "family": "claude-gateway",
>   "networkMode": "awsvpc",
>   "requiresCompatibilities": ["FARGATE"],
>   "cpu": "1024",
>   "memory": "2048",
>   "runtimePlatform": { "cpuArchitecture": "X86_64", "operatingSystemFamily": "LINUX" },
>   "executionRoleArn": "arn:aws:iam::<account-id>:role/claude-gateway-execution",
>   "taskRoleArn": "arn:aws:iam::<account-id>:role/claude-gateway-task",
>   "containerDefinitions": [
>     {
>       "name": "gateway",
>       "image": "<account-id>.dkr.ecr.<region>.amazonaws.com/claude-gateway:<version>",
>       "portMappings": [{ "containerPort": 8080 }],
>       "secrets": [
>         { "name": "GATEWAY_JWT_SECRET",   "valueFrom": "<gateway-jwt-secret ARN>" },
>         { "name": "OIDC_CLIENT_SECRET",   "valueFrom": "<gateway-oidc-client-secret ARN>" },
>         { "name": "GATEWAY_POSTGRES_URL", "valueFrom": "<gateway-postgres-url ARN>" }
>       ],
>       "logConfiguration": {
>         "logDriver": "awslogs",
>         "options": {
>           "awslogs-group": "/ecs/claude-gateway",
>           "awslogs-region": "<region>",
>           "awslogs-stream-prefix": "gateway"
>         }
>       }
>     }
>   ]
> }
> ```
>
> それを登録します。
>
> ```bash theme={null}
> aws ecs register-task-definition --cli-input-json file://claude-gateway-task.json
> ```
>
> ゲートウェイをヘルスチェックするターゲットグループを持つ内部 ALB を前に配置します。`--ip-address-type ipv4` は重要です。内部デュアルスタック ALB はパブリック範囲の AAAA レコードを公開し、`/login` プライベートネットワークチェックはそれらを拒否します。
>
> ```bash theme={null}
> ALB_ARN="$(aws elbv2 create-load-balancer --name claude-gateway \
>   --scheme internal --type application --ip-address-type ipv4 \
>   --subnets $PRIVATE_SUBNETS --security-groups "$ALB_SG" \
>   --query 'LoadBalancers[0].LoadBalancerArn' --output text)"
>
> TG_ARN="$(aws elbv2 create-target-group --name claude-gateway \
>   --protocol HTTP --port 8080 --vpc-id "$VPC_ID" --target-type ip \
>   --health-check-path /readyz \
>   --query 'TargetGroups[0].TargetGroupArn' --output text)"
> ```
>
> HTTPS リスナーを追加します。`--ssl-policy` は最新の TLS フロアをピンします。これを省略すると、レガシー `ELBSecurityPolicy-2016-08` デフォルトにフォールバックします。これは TLS 1.0/1.1 をまだ受け入れます。
>
> これらのコマンドは、ALB のアイドルタイムアウトも 60 秒から 1 時間に引き上げます。これはゲートウェイの[ストリーミングキープアライブ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#configure-your-load-balancer-or-ingress)に対するマージンです。
>
> ```bash theme={null}
> aws elbv2 create-listener --load-balancer-arn "$ALB_ARN" \
>   --protocol HTTPS --port 443 \
>   --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 \
>   --certificates CertificateArn=<your-acm-certificate-arn> \
>   --default-actions Type=forward,TargetGroupArn="$TG_ARN"
>
> aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$ALB_ARN" \
>   --attributes Key=idle_timeout.timeout_seconds,Value=3600
> ```
>
> タスクが失敗し続けるデプロイをロールバックするデプロイサーキットブレーカーを使用して、サービスを作成します。
>
> ```bash theme={null}
> aws ecs create-service --cluster claude-gateway --service-name claude-gateway \
>   --task-definition claude-gateway --desired-count 1 --launch-type FARGATE \
>   --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true}" \
>   --health-check-grace-period-seconds 60 \
>   --network-configuration "awsvpcConfiguration={subnets=[$(echo $PRIVATE_SUBNETS | tr ' ' ',')],securityGroups=[$GW_SG],assignPublicIp=DISABLED}" \
>   --load-balancers "targetGroupArn=$TG_ARN,containerName=gateway,containerPort=8080"
> ```
>
> RDS フェイルオーバーなどの短いデータベース停止中もタスクが `GET /readyz` ヘルスチェックを通過し続けるようにするには、[停止動作](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#outage-behavior)の説明に従って `store.readiness_grace_seconds` を設定します。
>
> Bedrock トラフィックをパブリックパスから外すには、[Bedrock アップストリームリファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#amazon-bedrock)に示されているように、`bedrock-runtime` インターフェース VPC エンドポイントを作成し、アップストリームの `base_url` フィールドをそれに向けます。IdP にはインターネットエグレスが引き続き必要です。
>
> 開発者にプライベートに解決可能なホスト名を与えることで完了します。Route 53 プライベートホストゾーンで、ゲートウェイの内部 DNS 名を ALB にエイリアスし、`listen.public_url` をそのホスト名に設定します。ALB 自体の `*.elb.amazonaws.com` 名は内部 ALB のプライベートアドレスに解決されますが、ACM 証明書を搭載できないため、独自の名前を使用します。
>
> 最初のサインイン前に OAuth クライアントの認可リダイレクト URI を `<public_url>/oauth/callback` に更新します。`public_url` を変更した後、新しいタグでイメージを再ビルドしてプッシュし、新しいタスク定義リビジョンを登録し、再デプロイします。

> [tab] EKS
>
> このトラックには、ローカルにインストールされた `kubectl` と `eksctl` が必要です。また、IAM OIDC プロバイダーと AWS Load Balancer Controller がインストールされた既存の EKS クラスターが必要です。ポッドが RDS プライベートエンドポイントに到達できるよう、クラスターは `$VPC_ID` 上にある必要があり、`claude-gateway-db` セキュリティグループは `$GW_SG` の代わりにクラスターのポッドまたはノードのセキュリティグループを許可する必要があります。
>
> EKS では、ゲートウェイは ECS ロールではなく IRSA を通じて Bedrock 認証情報を取得します。IRSA には、クラスターの OIDC プロバイダーにフェデレートし、`system:serviceaccount:claude-gateway:gateway` にスコープされたトラストポリシーを持つロールが必要です。`eksctl create iamserviceaccount` は、そのロールを作成し、ポリシーをアタッチし、Kubernetes サービスアカウントにロール ARN のアノテーションを付与します。
>
> IAM ステップの 2 つのポリシードキュメントをマネージドポリシーに変換し、ロールを作成します。
>
> ```bash theme={null}
> BEDROCK_POLICY_ARN="$(aws iam create-policy --policy-name claude-gateway-bedrock-invoke \
>   --policy-document file://bedrock-invoke.json --query Policy.Arn --output text)"
> SECRETS_POLICY_ARN="$(aws iam create-policy --policy-name claude-gateway-secrets-read \
>   --policy-document file://secrets-read.json --query Policy.Arn --output text)"
>
> kubectl create namespace claude-gateway
> eksctl create iamserviceaccount --cluster <your-cluster> --region "$AWS_REGION" \
>   --namespace claude-gateway --name gateway --role-name claude-gateway \
>   --attach-policy-arn "$BEDROCK_POLICY_ARN" \
>   --attach-policy-arn "$SECRETS_POLICY_ARN" \
>   --approve
> ```
>
> シークレットポリシーは、Secrets Store CSI ドライバーの AWS プロバイダーがマウントするポッドのサービスアカウントを使用して行うように、ポッド自体が Secrets Manager を読み取る場合にのみ必要です。別の方法で Kubernetes Secrets を作成する場合は削除してください。プロバイダーにはポリシーの両方のアクションが必要です。ローテーションされたシークレットを調整するときに `DescribeSecret` を呼び出すため、`GetSecretValue` のみの付与では最初のデプロイ時にはマウントできますが、ローテーションが反映されなくなります。
>
> [Kubernetes デプロイ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#kubernetes)で説明されているように、ゲートウェイを標準の Deployment、Service、および Ingress としてデプロイします。設定内容は以下のとおりです。
>
> * `serviceAccountName: gateway`
> * ConfigMap からマウントされた `gateway.yaml` と `/secrets` にマウントされたシークレット
> * `GET /readyz` を指すレディネスプローブ
>
> フロントエンドの場合、AWS Load Balancer Controller によって管理される Ingress が内部 ALB をプロビジョニングします。以下のアノテーションを付けます。
>
> * `alb.ingress.kubernetes.io/scheme: internal` と `alb.ingress.kubernetes.io/target-type: ip`
> * `alb.ingress.kubernetes.io/ip-address-type: ipv4`。`/login` の[プライベートネットワークチェック](https://code.claude.com/docs/ja/claude-apps-gateway#prerequisites)で拒否されるパブリック範囲の AAAA レコードが公開されないようにするためです
> * `alb.ingress.kubernetes.io/inbound-cidrs: <your-corporate-cidr>`。コントローラー管理のフロントエンドセキュリティグループが `0.0.0.0/0` デフォルトの代わりに企業ネットワークのみを許可するようにします
> * ACM 証明書を指定した `alb.ingress.kubernetes.io/certificate-arn`
> * `alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-2021-06`。リスナーが TLS 1.0 と 1.1 を受け入れるレガシーデフォルトポリシーにフォールバックしないようにするためです
> * `alb.ingress.kubernetes.io/load-balancer-attributes: idle_timeout.timeout_seconds=3600`。ゲートウェイの[ストリーミングキープアライブ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#configure-your-load-balancer-or-ingress)に対するマージンです
>
> IRSA では、AWS SDK は投影されたサービスアカウントトークンを AWS STS と交換します。そのため、エグレス NetworkPolicy でゲートウェイポッドの `169.254.169.254` にある EC2 インスタンスメタデータサービスをブロックできます。

**8. ゲートウェイ URL を開発者マシンにプッシュする**

ゲートウェイは実行されていますが、ゲートウェイ URL が開発者のマシンに配置されるまで、開発者は `/login` からゲートウェイに到達できません。`forceLoginMethod`、`forceLoginGatewayUrl`、および `parentSettingsBehavior: "merge"` のオプトインを含む完全な[管理設定スニペット](https://code.claude.com/docs/ja/claude-apps-gateway#set-the-gateway-url)を、MDM を介して各デバイスにデプロイします。

## Terraform リファレンス

[`examples/gateway/aws`](https://github.com/anthropics/claude-code/tree/main/examples/gateway/aws) の付属バンドルは、このページをコードとしてパッケージ化しています。

* **`setup.sh`** は、ECS Fargate トラックの[プロビジョニング手順](#deploy-the-gateway)をスクリプト化しています。
* **`gateway.yaml.example`** は gateway.yaml ステップの設定テンプレートで、オプションキーはコメントアウトされた状態で含まれています。これを `gateway.yaml` にコピーし、ビルド前にすべての `REPLACE_ME` を置き換えてください。
* **`Dockerfile`** は、プリビルドされた `linux-x64` バイナリからランタイムイメージをビルドし、入力済みの `gateway.yaml` と AWS RDS 証明書バンドルをコピーします。設定ファイルにはシークレット値が含まれません。すべての認証情報はブート時に `${VAR}` 展開を通じて解決されるためです。したがって、設定ファイルの編集は新しいタグでの再ビルドを意味します。`setup.sh` はファイルのハッシュでイメージにタグを付けることでこれを自動化します。
* **`terraform/`** は、同じ ECS Fargate スコープを宣言的にプロビジョニングします。ECR リポジトリを対象とした apply を実行し、イメージをビルドしてプッシュしてから、フル apply を実行します。バンドルの `terraform/README.md` は変数、リモート状態、およびティアダウンについて説明しています。

`setup.sh` が完了すると、残りの手動ステップが出力されます。また、次の時点でユーザーの入力が必要です。

* **最初のデプロイの前**: Okta OIDC クライアントシークレットを Secrets Manager に保存し、ACM 証明書を作成します。いずれかが欠けている場合、スクリプトは ECS/ALB のデプロイをスキップし、不足している入力を示して、`create-secret` コマンドを出力します。両方を作成して再実行してください。
* **デプロイ済みのサービスで再実行する前**: `DESIRED_COUNT` 変数をサービスのタスク数に設定してください。設定しないと、タスク数が 1 にリセットされます。
* **AWS CA ローテーションの後**: ビルドコンテキストから RDS 証明書バンドルを削除し、新しいタグで再ビルドします。スクリプトは、ファイルが存在しない場合にのみダウンロードします。

このページと同様に、バンドルはサポートされている本番環境デプロイメントではなく、カスタマー管理インフラストラクチャの動作例です。それに依存する前に、自分の環境に合わせてレビューして適応させてください。

## トラブルシューティング

ゲートウェイの起動エラーおよびログインエラーについては、プラットフォームに依存しない[トラブルシューティング表](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#troubleshooting)を参照してください。以下の項目は AWS に固有のものです。

| 症状 | 原因 | 修正 |
| - | - | - |
| CLI `/login`: `Gateway hosts must be on your organization's private network; <host> resolves to the public (or unrecognized) address <ip>` | ゲートウェイ名が少なくとも 1 つのパブリックアドレスに解決されます。デュアルスタック内部 ALB はパブリック範囲の AAAA レコードを公開し、[プライベートネットワークチェック](https://code.claude.com/docs/ja/claude-apps-gateway#prerequisites)は解決されたすべてのアドレスがプライベートであることを要求します | ALB を `--ip-address-type ipv4` で作成するか、パブリック AAAA レコードのない別の内部専用 DNS 名を提供してください |
| すべての Bedrock リクエストが 502 を返す。ログに `Could not load credentials from any providers` が表示される | タスクがタスクロールなしで ECS EC2 起動タイプで実行されているか、ポッドが IRSA なしで EKS ノードで実行されています。この場合、認証情報はインスタンスメタデータから取得されますが、IMDSv2 のデフォルトのホップリミット 1 によりコンテナ内では取得が止められます。Fargate タスクロールと IRSA はインスタンスメタデータを使用しないため、このページのトラックには影響しません。 | タスクロールと IRSA を優先してください。インスタンス認証情報が避けられない場合は、`aws ec2 modify-instance-metadata-options --instance-id <id> --http-put-response-hop-limit 2` でホップリミットを上げてください。トレードオフについてはプラットフォーム非依存の[推論エラーテーブル](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#inference-and-telemetry-errors)で説明しています |
| Bedrock リクエストが `403 AccessDeniedException` を返す | アカウントが Anthropic のワンタイム使用ケースフォームを送信していない、アカウントの最初の呼び出しで開始される自動 AWS Marketplace サブスクリプションがまだ完了していない、またはタスクロールのポリシーに推論プロファイルまたは基盤モデル ARN が不足している | Bedrock コンソールのモデルカタログから使用ケースフォームを送信してください。フォームが送信されたばかりの場合、またはこれがアカウントの最初の呼び出しの場合は、数分後に再試行してください。`bedrock:InvokeModel` と `bedrock:InvokeModelWithResponseStream` を両方の ARN ファミリーに付与してください。 |
| 開発者に `model <id> is not available on bedrock` が表示され、ゲートウェイのログに `runs only through an inference profile here` が表示される。ゲートウェイ v2.1.295 より前では、ログには `with on-demand throughput` を含む AWS の拒否メッセージが表示される | ゲートウェイが素の基盤モデル ID を送信したが、そのリージョンではその ID がオンデマンドで提供されていない | [`models:`](https://code.claude.com/docs/ja/claude-apps-gateway-config#models) で、モデルを上流の地域に対応するクロスリージョン推論プロファイル ID（EU リージョンでは `eu.` ID など）にマップしてください |
| ECS タスクがゲートウェイがログに何も出力する前に `ResourceInitializationError` で停止する | 実行ロールが Secrets Manager シークレットを読み取ることができない、またはプライベートサブネットが Secrets Manager または ECR へのパスを持たない | 実行ロールに 3 つの `gateway-` シークレット ARN に対する `secretsmanager:GetSecretValue` を付与し、NAT ゲートウェイ経由でエグレスを提供するか、NAT ゲートウェイなしで Secrets Manager、ECR、CloudWatch Logs のインターフェースエンドポイント（`awslogs` ドライバーが同じステージで必要とする）と S3 ゲートウェイエンドポイントを提供してください |
| ゲートウェイブートが Postgres 接続タイムアウトエラーで終了する | データベースセキュリティグループがゲートウェイのセキュリティグループを 5432 で許可していない、またはサービスがデータベースの VPC 外で実行されている | データベースのセキュリティグループでゲートウェイのセキュリティグループから 5432 を許可し、サービスを DB サブネットグループと同じ VPC で実行してください |
| ゲートウェイブートが Postgres TLS 証明書検証エラーで終了する | 接続文字列が `sslmode=verify-full` を設定しているが、イメージが RDS CA バンドルを信頼していない。バンドルがイメージにコピーされていない、または `NODE_EXTRA_CA_CERTS` がそれを指していない | ビルドステップの 2 つの Dockerfile 行を追加してバンドルをコピーし、`NODE_EXTRA_CA_CERTS` を設定してから、リビルドして新しいタグで プッシュし、再デプロイしてください |
| ストリーミング応答が静止期間後にストリーム途中でドロップする | Bedrock または Claude Platform on AWS 上流では、v2.1.229 より前のゲートウェイは、上流が静止している間（例えば拡張思考中）は何も送信しません。ALB はデフォルトで、60 秒間アイドル状態が続くと接続を閉じます。 | ゲートウェイを v2.1.229 以降に更新するか、`idle_timeout.timeout_seconds` 属性を `3600` に設定してください。`modify-load-balancer-attributes` または EKS の `load-balancer-attributes` Ingress アノテーション経由で設定します |

## テレメトリ

ゲートウェイは、マシンごとの OTEL 設定なしで、開発者ごとの使用状況メトリクスを提供します。Claude Code は OpenTelemetry（OTLP）メトリクス、ログ、およびオプトイン トレースを出力します。[使用状況の監視](https://code.claude.com/docs/ja/monitoring-usage.md)は、CLI が報告するすべてをカバーしています。`/login` を通じてサインインしたセッションでは、CLI は認証された IdP ID 属性 `user.id`、`user.email`、および `user.groups` を[各エクスポートにスタンプ](https://code.claude.com/docs/ja/monitoring-usage.md#standard-attributes)するため、使用状況は開発者ごとにロールアップされます。

ゲートウェイ自体は認証された OTLP リレーです。[`telemetry.forward_to`](https://code.claude.com/docs/ja/claude-apps-gateway-config#telemetry) を `listen.public_url` と一緒に設定すると、OTEL エクスポーター設定を接続クライアントにプッシュし、クライアントの OTLP トラフィックを指定した各宛先に逐語的に転送します。デフォルトでは、宛先はメトリクスのみを受信します。ログとトレースも送信するには、[`telemetry` リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config#telemetry)を参照してください。ゲートウェイはテレメトリをバッファリング、集約、または保存しないため、データが到達する場所はコレクターのエクスポーター設定に完全に依存します。

> [!NOTE]
>
> クライアント テレメトリはデフォルトでオフです。`telemetry.forward_to` を設定すると、接続された開発者に対してオンになり、各インタラクティブ クライアントはプッシュされた設定に対する[セキュリティ承認ダイアログ](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#what-goes-in-cli)を表示します。

### クライアント メトリクス、ログ、およびトレース

`telemetry.forward_to` を OpenTelemetry コレクター（[AWS Distro for OpenTelemetry（ADOT）コレクター](https://aws-otel.github.io/)など）にポイントし、そこから Amazon CloudWatch、Amazon Managed Service for Prometheus、または任意の OTLP バックエンドにエクスポートします。

コレクターを `https://` 経由で到達可能な独自の内部サービスとして実行します。[`telemetry` リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config#telemetry)はループバック例外と `CLAUDE_GATEWAY_ALLOW_LOOPBACK` をカバーしています。

### ゲートウェイ ログ

ゲートウェイは監査イベントと運用ログを stderr に書き込みます。これらを CloudWatch に取り込む方法はトラックによって異なります。

* **ECS Fargate**：`awslogs` ドライバーがこれらを `/ecs/claude-gateway` ログ グループに配信します。
* **EKS**：コンテナ ログ キャプチャを有効にした Amazon CloudWatch Observability アドオン、または Fluent Bit DaemonSet をインストールしてください。ポッド ログはデフォルトで CloudWatch に到達しないため、インストールするまで監査証跡は失われます。

## コスト帰属

ゲートウェイはすべての Bedrock リクエストに独自のプリンシパル（ECS タスクロールまたは EKS IRSA ロール）で署名するため、デフォルトでは AWS はそのすべての支出を 1 つの IAM プリンシパルの下に表示します。AWS 独自の請求データで分割する方法は 2 つあり、これらは組み合わせることができます。

### `assume_role` を使用した開発者ごと

Bedrock 権限を保持し、ゲートウェイのプリンシパルを信頼する 2 番目の IAM ロールを作成し、そのプリンシパルに対して `sts:AssumeRole` を付与し、Bedrock アップストリームで [`assume_role`](https://code.claude.com/docs/ja/claude-apps-gateway-config#per-developer-aws-cost-attribution) を `session_name: email` で設定します。ゲートウェイは、開発者ごとに 1 時間に 1 回そのロールを引き受け、セッション名をメールアドレスに設定して、その結果でリクエストに署名します。Claude Code v2.1.281 以降を実行しているゲートウェイが必要です。ロールは別の AWS アカウントに配置することもできます。[別の AWS アカウントの Bedrock](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#bedrock-in-another-aws-account) を参照してください。Terraform では、[Terraform バンドル](#terraform-reference) のタスクロールの隣に以下を配置します。

```hcl theme={null}
resource "aws_iam_role" "bedrock_user" {
  name = "claude-gateway-bedrock-user"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Action = "sts:AssumeRole", Principal = { AWS = aws_iam_role.task.arn } }]
  })
}
resource "aws_iam_role_policy" "bedrock_user_invoke" {   # タスクロールと同じ Bedrock ポリシー
  role   = aws_iam_role.bedrock_user.id
  policy = aws_iam_role_policy.bedrock_invoke.policy
}
resource "aws_iam_role_policy" "task_assume_bedrock_user" {
  role   = aws_iam_role.task.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{ Effect = "Allow", Action = "sts:AssumeRole", Resource = aws_iam_role.bedrock_user.arn }]
  })
}
```

`assume_role` が設定されている場合、ゲートウェイはすべての Bedrock 呼び出し（支出メータリング用の無料 `CountTokens` 呼び出しを含む）に引き受けたロールの認証情報で署名するため、ゲートウェイのプリンシパルは `assume_role` のないアップストリームの場合のみ独自の Bedrock ポリシーが必要です。

ゲートウェイはリクエスト時に STS を呼び出すため、プライベートサブネットは `sts.<region>.amazonaws.com` へのパスが必要です。前提条件の NAT ゲートウェイがそのパスを提供し、そのホスト名に応答する STS インターフェース VPC エンドポイントも提供します。アクティブな開発者ごとに、ゲートウェイレプリカあたり 1 時間に 1 回の STS 呼び出しがかかります。

各開発者のリクエストは、プリンシパル `arn:aws:sts::<account>:assumed-role/<role>/<email>` として AWS に到達します。プリンシパルごとの支出を確認するには、IAM プリンシパルデータを含む請求エクスポートを使用します。AWS の [IAM プリンシパルコスト配分](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/iam-principal-cost-allocation.html) ページでは、有効にする方法と、どの請求ツールがそれを表示するかについて説明しています。

### アプリケーション推論プロファイルを使用したチームごと

Bedrock の支出をチームごとに分割するには、まず AWS で次の手順を実行します。

1. チームとモデルごとに 1 つの Bedrock [アプリケーション推論プロファイル](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-create.html) を作成します。
2. 各プロファイルにチームでタグを付け、そのタグをコスト配分タグとして有効化します。
3. このアップストリームの Bedrock リクエストに署名するロールに、`application-inference-profile/*` ARN の呼び出しを許可します。そのロールはゲートウェイのプリンシパル、または `assume_role` を使用する場合は引き受けるロールです。

次に、`gateway.yaml` の [`models`](https://code.claude.com/docs/ja/claude-apps-gateway-config#models) で各チームに独自のモデル ID を付与し、[`managed`](https://code.claude.com/docs/ja/claude-apps-gateway-config#managed) で各 IdP グループをそのチームの ID にピン留めします。

```yaml theme={null}
models:
  # ゲートウェイの支出メーターが価格を設定できるよう、各 ID に claude-opus-4-8 などの提供モデルの ID を含めます。
  - id: platform-claude-opus-4-8
    upstream_model:
      bedrock: arn:aws:bedrock:us-east-1:123456789012:application-inference-profile/abc123
  - id: data-claude-opus-4-8
    upstream_model:
      bedrock: arn:aws:bedrock:us-east-1:123456789012:application-inference-profile/def456
managed:
  policies:
    - match: {groups: [team-platform]}
      cli: {availableModels: [platform-claude-opus-4-8], enforceAvailableModels: true}
    - match: {groups: [team-data]}
      cli: {availableModels: [data-claude-opus-4-8], enforceAvailableModels: true}
    - match: {}
      cli: {availableModels: [claude-opus-4-8, claude-sonnet-4-6], enforceAvailableModels: true}
```

ピン留めされたチームの開発者に、チームの ID を使用して `--model platform-claude-opus-4-8` で Claude Code を起動するよう指示します。セッションがそれなしで開始された場合、デフォルトモデルが実行され、ゲートウェイはそれらの開発者に対してそのモデルを拒否するためです。

ゲートウェイはすべてのリクエストで `availableModels` を強制し、AWS 請求は有効化したタグで支出をグループ化します。

> [!WARNING]
>
> `match: {}` キャッチオールがない場合、ポリシーに一致しない開発者はカタログ内のすべてのモデルを取得でき、どちらのチームのプロファイルでも請求できます。

ゲートウェイ独自の支出メーターがこれらの ID をどのように価格設定するかについては、[リクエストの価格設定方法](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#how-requests-are-priced) を参照してください。

#### 開発者が請求先のチームを選択できるようにする

2 つのチームで作業する開発者が、各セッションをどちらのチームに請求するかを選択できるようにするには、そのチームの組み合わせに専用の IdP グループとポリシーを割り当てます。

**1. 組み合わせ用のグループを追加する**

IdP で、`team-platform-and-data` などの新しいグループに開発者を追加します。開発者がすでにサインインしている場合は、ゲートウェイが新しいグループを認識できるよう、`/login` を再度実行してもらうか、次の[サイレントリフレッシュ](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#managed)を待ちます。

**2. そのポリシーを最初に記載する**

グループのポリシーを単一チームのポリシーより上に配置し、その中で両方のチームの ID を許可します。2 つのチームのポリシーで設定しているその他の設定もコピーします。

```yaml theme={null}
managed:
  policies:
    - match: {groups: [team-platform-and-data]}
      cli: {availableModels: [platform-claude-opus-4-8, data-claude-opus-4-8], enforceAvailableModels: true}
    - match: {groups: [team-platform]}
      cli: {availableModels: [platform-claude-opus-4-8], enforceAvailableModels: true}
    - match: {groups: [team-data]}
      cli: {availableModels: [data-claude-opus-4-8], enforceAvailableModels: true}
    - match: {}
      cli: {availableModels: [claude-opus-4-8, claude-sonnet-4-6], enforceAvailableModels: true}
```

**3. 各セッションをチームの ID で開始する**

開発者には、`claude --model data-claude-opus-4-8` のように、その作業の対象となるチームの ID を渡してもらいます。

デフォルトでは、ゲートウェイは[最初に一致したポリシー](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#managed)を適用するため、2 つのチームグループにのみ所属する開発者には `team-platform` ポリシーが適用されます。その場合、データチームの ID でのセッションは `is not in your role's availableModels allowlist` で失敗し、エラーには入力した ID ではなく Claude Code のデフォルトモデルが示されます。代わりに 1 つのポリシーの `groups` に両方のチームグループを記載すると、どちらかのチームに所属する全員が、どちらのチームのプロファイルにも請求できるようになります。

ゲートウェイ独自の[支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md#set-a-cap)では、セッションがどの ID を使用するかにかかわらず、開発者には期間ごとに 1 つの合計と 1 つの上限があり、上限はデフォルトで所属グループの上限のうち最も低いものになります。一方のチームの低い上限によってもう一方のチームの作業が止まらないようにするには、その開発者にユーザーごとの上限を設定します。

## 次のステップ

* [設定リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config.md)：すべての `gateway.yaml` オプション。`managed.policies` と `telemetry` を含む
* [デプロイメントと運用](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md)：IdP セットアップ、ヘルスチェック、JWT シークレットローテーション、アップグレード、およびセキュリティモデル
* [負荷テストモード](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#load_test_mode)：モデルプロバイダーを呼び出さずにゲートウェイの負荷テストを行う
* [Claude apps gateway 概要](https://code.claude.com/docs/ja/claude-apps-gateway)：クイックスタートと開発者の接続
* [Claude apps gateway の AWS サンプル](https://github.com/aws-samples/anthropic-on-aws/tree/main/claude-apps-gateway)：顧客環境の範囲をカバーする AWS 保守デプロイメントサンプル
