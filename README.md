# Claude Code 日本語ドキュメント

Claude Code公式ドキュメントの日本語版を自動更新・管理するリポジトリです。

## ドキュメント

日本語ドキュメントは [`docs-ja/`](docs-ja/index.md) を参照してください。

## 自動更新

- **ソース**: https://code.claude.com/docs/ja/
- **更新頻度**: 毎日 9:00 JST（GitHub Actions）
- **処理**: llms.txt解析 → 全ページダウンロード → 差分検知 → 自動コミット

## 更新ログ

<!-- UPDATE_LOG_START -->

<details>
<summary>2026-12-24</summary>

**変更ファイル:**

```
 docs-ja/pages/approvals-ja.md                     |  2 +-
 docs-ja/pages/claude-apps-gateway-ja.md           |  2 +-
 docs-ja/pages/claude-apps-gateway-on-aws-ja.md    |  2 +-
 docs-ja/pages/claude-apps-gateway-on-gcp-ja.md    |  2 +-
 docs-ja/pages/claude-ship-ja.md                   |  2 +-
 docs-ja/pages/code-review-ja.md                   |  2 +-
 docs-ja/pages/data-usage-ja.md                    |  2 +-
 docs-ja/pages/devcontainer-ja.md                  |  2 +-
 docs-ja/pages/features-overview-ja.md             |  2 +-
 docs-ja/pages/gateways-ja.md                      |  2 +-
 docs-ja/pages/hooks-ja.md                         |  4 ++--
 docs-ja/pages/how-claude-code-works-ja.md         |  4 ++--
 docs-ja/pages/managed-settings-ja.md              |  2 +-
 docs-ja/pages/memory-ja.md                        |  2 +-
 docs-ja/pages/pr-steward-ja.md                    |  2 +-
 docs-ja/pages/pr-steward-pull-requests-ja.md      |  2 +-
 docs-ja/pages/prompt-caching-ja.md                |  2 +-
 docs-ja/pages/self-hosted-agent-proxy-data-ja.md  |  2 +-
 docs-ja/pages/self-hosted-agent-proxy-ja.md       |  2 +-
 docs-ja/pages/self-hosted-agent-proxy-setup-ja.md |  2 +-
 docs-ja/pages/self-hosted-environments-ja.md      |  4 ++--
 docs-ja/pages/setup-ja.md                         | 10 +++++-----
 docs-ja/pages/ship-command-ja.md                  |  2 +-
 23 files changed, 30 insertions(+), 30 deletions(-)
```

<details>
<summary>approvals-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-ja.md b/docs-ja/pages/approvals-ja.md
index 28f929d..a65d917 100644
--- a/docs-ja/pages/approvals-ja.md
+++ b/docs-ja/pages/approvals-ja.md
@@ -23,5 +23,5 @@ Claude Approvals は、GitHub のプルリクエストに対するチェック
 プルリクエストを評価するために、Approvals はポリシーを読み取り、適用されるルールを見つけ、承認の数を数えます。
 
-![Claude Approvals がプルリクエストを評価する仕組みの図。Approvals はデフォルトブランチ上のポリシーを読み取り、適用されるルールを見つけて最も厳しいものを採用し、承認の数を数えます。プルリクエストにチェックとコメントが表示されます。ポリシーが許可する場合は、承認レビューも表示されます。](https://mintcdn.com/claude-code/sMH7RDpTvyWlAkrg/images/approvals-flow.svg?fit=max\&auto=format\&n=sMH7RDpTvyWlAkrg\&q=85\&s=29bc7cd0a0a49c1986cab5afdf57ca3b)
+![Claude Approvals がプルリクエストを評価する仕組みの図。Approvals はデフォルトブランチ上のポリシーを読み取り、適用されるルールを見つけて最も厳しいものを採用し、承認の数を数えます。プルリクエストにチェックとコメントが表示されます。ポリシーが許可する場合は、承認レビューも表示されます。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/approvals-flow.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=9055354de5c1cb55a80d9b17dd717d8c)
 
 Approvals を使用すると、変更の承認に必要な人数を設定できます。リスクの高い変更では人数を増やし、日常的な変更では減らせます。たとえば、請求関連のコードには 2 人の承認を必須にし、テストフィクスチャには [Code Review](https://code.claude.com/docs/ja/code-review.md) を通過した後に 1 人の承認を必須にできます。
```

</details>

<details>
<summary>claude-apps-gateway-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-apps-gateway-ja.md b/docs-ja/pages/claude-apps-gateway-ja.md
index 76dfd11..c58ec0c 100644
--- a/docs-ja/pages/claude-apps-gateway-ja.md
+++ b/docs-ja/pages/claude-apps-gateway-ja.md
@@ -38,5 +38,5 @@ Claude apps gateway は Anthropic 独自の[ゲートウェイ](https://code.cla
 * **アップストリームルーティング**：クライアントはゲートウェイに対して Anthropic Messages API で通信し、ゲートウェイは各アップストリーム向けに変換を行い、それらの間でフェイルオーバーします。アップストリームには、Amazon Bedrock、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、[Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#claude-models-on-google-cloud-anthropic-managed)、Google Cloud の Agent Platform、Microsoft Foundry、または Anthropic API を使用できます。開発者が気付いたり再設定したりすることなく、リージョン、プロバイダー、またはフェイルオーバー順序を変更できます。
 
-![Claude Code クライアントと Claude Desktop がベアラートークンを使用して HTTPS 経由でインフラストラクチャ内の自己ホスト型 Claude apps gateway に接続し、ゲートウェイが IdP に対してユーザーをサインインさせ、PostgreSQL に認証状態を保存し、テレメトリを OTLP コレクターにリレーし、Amazon Bedrock、Claude Platform on AWS、Google Cloud、Microsoft Foundry、または Anthropic API に推論を転送する図](https://mintcdn.com/claude-code/VbyXug8hBU9UK6oT/images/claude-gateway-architecture.svg?fit=max\&auto=format\&n=VbyXug8hBU9UK6oT\&q=85\&s=9e4f1190fc56718144190a3db61c63af)
+![Claude Code クライアントと Claude Desktop がベアラートークンを使用して HTTPS 経由でインフラストラクチャ内の自己ホスト型 Claude apps gateway に接続し、ゲートウェイが IdP に対してユーザーをサインインさせ、PostgreSQL に認証状態を保存し、テレメトリを OTLP コレクターにリレーし、Amazon Bedrock、Claude Platform on AWS、Google Cloud、Microsoft Foundry、または Anthropic API に推論を転送する図](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/claude-gateway-architecture.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=ee639bd50f643e8f461a1fa9be3a6274)
 
 どのデータが Anthropic に届くかについては、[データフロー](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#data-flow)を参照してください。
```

</details>

<details>
<summary>claude-apps-gateway-on-aws-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-apps-gateway-on-aws-ja.md b/docs-ja/pages/claude-apps-gateway-on-aws-ja.md
index 5764e77..4565914 100644
--- a/docs-ja/pages/claude-apps-gateway-on-aws-ja.md
+++ b/docs-ja/pages/claude-apps-gateway-on-aws-ja.md
@@ -29,5 +29,5 @@ agent:
 Claude apps gateway は、開発者が IdP を通じてサインインするネットワーク上のプライベート HTTPS エンドポイントとして実行されます。Claude Code セッションは、ゲートウェイの IAM ロールを通じて Amazon Bedrock 上の Claude モデルに到達するため、モデル認証情報は開発者マシンに到達しません。
 
-![AWS 上の Claude apps gateway の図：Claude Code クライアントは HTTPS 経由でゲートウェイ（ECS Fargate または EKS）の前にある内部アプリケーションロードバランサーに接続します。ゲートウェイは、セッション状態用の Amazon RDS for PostgreSQL インスタンスとともにプライベートサブネット内で実行されます。ゲートウェイは OIDC 経由でユーザーを企業 IdP に対してサインインさせ、AWS Secrets Manager からシークレットを読み取り、IAM ロールを使用してモデルリクエストを Amazon Bedrock に転送し、デプロイ時に Amazon ECR からイメージをプルします。](https://mintcdn.com/claude-code/PHweeRmDUYEKff49/images/claude-gateway-aws-architecture.svg?fit=max\&auto=format\&n=PHweeRmDUYEKff49\&q=85\&s=8599cc34aa28522cde208ee831439bb4)
+![AWS 上の Claude apps gateway の図：Claude Code クライアントは HTTPS 経由でゲートウェイ（ECS Fargate または EKS）の前にある内部アプリケーションロードバランサーに接続します。ゲートウェイは、セッション状態用の Amazon RDS for PostgreSQL インスタンスとともにプライベートサブネット内で実行されます。ゲートウェイは OIDC 経由でユーザーを企業 IdP に対してサインインさせ、AWS Secrets Manager からシークレットを読み取り、IAM ロールを使用してモデルリクエストを Amazon Bedrock に転送し、デプロイ時に Amazon ECR からイメージをプルします。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/claude-gateway-aws-architecture.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=2b2c53a5972f2c9c4fde9e0911bb0b3c)
 
 例のアーキテクチャ。Amazon Bedrock をモデルアップストリームとして使用しています。Claude Platform on AWS アップストリームは同じ位置を占めます。
```

</details>

<details>
<summary>claude-apps-gateway-on-gcp-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-apps-gateway-on-gcp-ja.md b/docs-ja/pages/claude-apps-gateway-on-gcp-ja.md
index 273a5ad..5154d28 100644
--- a/docs-ja/pages/claude-apps-gateway-on-gcp-ja.md
+++ b/docs-ja/pages/claude-apps-gateway-on-gcp-ja.md
@@ -25,5 +25,5 @@ agent:
 次の図は、サンプルのデプロイを構成する各部分がどのように接続されるかを示しています。
 
-![Google Cloud 上の Claude apps gateway の図：Claude Code クライアントは HTTPS 経由でゲートウェイ（Cloud Run または GKE）に接続し、ゲートウェイは VPC 内でプライベート IP Cloud SQL データベースと並行して実行され、セッション状態を保存します。ゲートウェイは OIDC 経由で Google Workspace に対してユーザーをサインインさせ、Secret Manager から設定とシークレットを読み取り、モデルリクエストを Google Cloud の Agent Platform に転送し、デプロイ時に Artifact Registry からイメージをプルします。](https://mintcdn.com/claude-code/-uq-4JE0W_JO5Er5/images/claude-gateway-gcp-architecture.svg?fit=max\&auto=format\&n=-uq-4JE0W_JO5Er5\&q=85\&s=cb705151c69128ac0da235852d5600ab)
+![Google Cloud 上の Claude apps gateway の図：Claude Code クライアントは HTTPS 経由でゲートウェイ（Cloud Run または GKE）に接続し、ゲートウェイは VPC 内でプライベート IP Cloud SQL データベースと並行して実行され、セッション状態を保存します。ゲートウェイは OIDC 経由で Google Workspace に対してユーザーをサインインさせ、Secret Manager から設定とシークレットを読み取り、モデルリクエストを Google Cloud の Agent Platform に転送し、デプロイ時に Artifact Registry からイメージをプルします。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/claude-gateway-gcp-architecture.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=19b535b03213823ecdc5c446dba8e573)
 
 デプロイは以下で構成されます：
```

</details>

<details>
<summary>claude-ship-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-ship-ja.md b/docs-ja/pages/claude-ship-ja.md
index cb08c23..02322f6 100644
--- a/docs-ja/pages/claude-ship-ja.md
+++ b/docs-ja/pages/claude-ship-ja.md
@@ -33,5 +33,5 @@ Claude Ship は、チームの GitHub プルリクエストをマージできる
 次の図は、プルリクエストにおける各エージェントの役割と、ユーザーと GitHub に委ねられる部分を示しています。
 
-![3 つの Claude Ship エージェントをすべてオンにしたプルリクエストの図：Code Review が問題を見つけ、PR Steward が修正をプッシュし、修正によって別のレビューが始まることがあります。Claude Approvals がポリシーを適用し、マージはブランチルールに従います。](https://mintcdn.com/claude-code/sMH7RDpTvyWlAkrg/images/claude-ship-overview.svg?fit=max\&auto=format\&n=sMH7RDpTvyWlAkrg\&q=85\&s=6c972cdcb9dfc1c7a9a54e421bcf35a5)
+![3 つの Claude Ship エージェントをすべてオンにしたプルリクエストの図：Code Review が問題を見つけ、PR Steward が修正をプッシュし、修正によって別のレビューが始まることがあります。Claude Approvals がポリシーを適用し、マージはブランチルールに従います。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/claude-ship-overview.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=a124a17e9398c54813ed77f2147a1d41)
 
 > [!NOTE]
```

</details>

<details>
<summary>code-review-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-review-ja.md b/docs-ja/pages/code-review-ja.md
index 8745b22..c37bbb3 100644
--- a/docs-ja/pages/code-review-ja.md
+++ b/docs-ja/pages/code-review-ja.md
@@ -19,5 +19,5 @@ agent:
 結果は該当する行へのインラインコメントとして届き、[重大度](https://code.claude.com/docs/ja/code-review-pull-requests.md#severity-levels)でランク付けされ、プルリクエストにはチェック実行が追加されます。レビュー自体がプルリクエストを承認またはブロックすることはありません。レビュー結果に基づいて誰が承認する必要があるかを設定するには、[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) のポリシーファイルを使用します。
 
-![4 段階のレビューの図。GitHub 上のプルリクエストが、Anthropic インフラストラクチャ上で並行して探索する複数のエージェントに渡されます。検証ステップで偽陽性が除外され、残った結果は重複排除されて重大度でランク付けされ、レビューはインラインコメント、概要、チェック実行を GitHub に投稿します。](https://mintcdn.com/claude-code/gLJVaPQEgKC8ZyUD/images/code-review-pipeline.svg?fit=max\&auto=format\&n=gLJVaPQEgKC8ZyUD\&q=85\&s=0351c96df9efa3105172eb00a672f130)
+![4 段階のレビューの図。GitHub 上のプルリクエストが、Anthropic インフラストラクチャ上で並行して探索する複数のエージェントに渡されます。検証ステップで偽陽性が除外され、残った結果は重複排除されて重大度でランク付けされ、レビューはインラインコメント、概要、チェック実行を GitHub に投稿します。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/code-review-pipeline.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=536ed72154271e9f16d87ecc91d7d854)
 
 > [!NOTE]
```

</details>

<details>
<summary>data-usage-ja.md</summary>

```diff
diff --git a/docs-ja/pages/data-usage-ja.md b/docs-ja/pages/data-usage-ja.md
index 60ed33b..c854f40 100644
--- a/docs-ja/pages/data-usage-ja.md
+++ b/docs-ja/pages/data-usage-ja.md
@@ -80,5 +80,5 @@ claude.ai アカウントを使用して自分のコンピューターで実行
 下の図は、Claude Code がインストール中および通常の操作中に外部サービスにどのように接続するかを示しています。実線は必須の接続を示し、破線はオプションまたはユーザーが開始するデータフローを表します。
 
-![Claude Code の外部接続を示す図：インストール/更新は配布サーバーに接続し、ユーザーリクエストは Anthropic の Console 認証と public-api に接続します。オプションのテレメトリフローはメトリクスとエラーレポートを Anthropic とサードパーティサービスに送信します。/feedback で送信されたフィードバックは Google Cloud Storage に送信され、オプションで GitHub issue を作成します](https://mintcdn.com/claude-code/YR4DRZyI3CdsXkiT/images/claude-code-data-flow.svg?fit=max\&auto=format\&n=YR4DRZyI3CdsXkiT\&q=85\&s=2846ea92cfc2297b8620c31c82b482ad)
+![Claude Code の外部接続を示す図：インストール/更新は配布サーバーに接続し、ユーザーリクエストは Anthropic の Console 認証と public-api に接続します。オプションのテレメトリフローはメトリクスとエラーレポートを Anthropic とサードパーティサービスに送信します。/feedback で送信されたフィードバックは Google Cloud Storage に送信され、オプションで GitHub issue を作成します](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/claude-code-data-flow.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=edc3b9dc49e97cadd7dcd868da5b8a4e)
 
 Claude Code はローカルで実行されます。LLM と相互作用するために、Claude Code はネットワーク経由でデータを送信します。このデータには、すべてのユーザープロンプトとモデル出力が含まれ、TLS 1.2 以上で転送中に暗号化されます。Claude Code はほとんどの一般的な VPN と LLM プロキシと互換性があります。
```

</details>

<details>
<summary>devcontainer-ja.md</summary>

```diff
diff --git a/docs-ja/pages/devcontainer-ja.md b/docs-ja/pages/devcontainer-ja.md
index 60c7254..aca3021 100644
--- a/docs-ja/pages/devcontainer-ja.md
+++ b/docs-ja/pages/devcontainer-ja.md
@@ -28,5 +28,5 @@ agent:
 > [accordion] 開発コンテナがエディタとどのように連携するか
 >
-> ![ホスト上のエディタが Docker 開発コンテナに接続する図。Claude Code、ターミナル、ビルドツールはコンテナ内で実行されます。ホストリポジトリはコンテナにバインドマウントされ、ワークスペースとして機能します。](https://mintcdn.com/claude-code/YvJyjZfd9yMihr0i/images/devcontainer-architecture.svg?fit=max\&auto=format\&n=YvJyjZfd9yMihr0i\&q=85\&s=9017b1d16a446c6cc37ba562f35b9aae)
+> ![ホスト上のエディタが Docker 開発コンテナに接続する図。Claude Code、ターミナル、ビルドツールはコンテナ内で実行されます。ホストリポジトリはコンテナにバインドマウントされ、ワークスペースとして機能します。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/devcontainer-architecture.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=5d77e61d125620732a3ea86d5c298171)
 >
 > 開発コンテナは Docker コンテナとして実行され、マシン上または GitHub Codespaces などのクラウドホスト上で実行されます。Dev Containers 仕様をサポートするエディタ（VS Code、GitHub Codespaces、JetBrains IDE、Cursor など）がそのコンテナに接続します。通常どおりエディタでファイルを参照および編集しますが、統合ターミナル、言語サーバー、ビルドツールはすべてホストではなくコンテナ内で実行されます。プレーン Vim などの開発コンテナをサポートしていないエディタはこのワークフローの対象外です。
```

</details>

<details>
<summary>features-overview-ja.md</summary>

```diff
diff --git a/docs-ja/pages/features-overview-ja.md b/docs-ja/pages/features-overview-ja.md
index c78dfa6..d77c540 100644
--- a/docs-ja/pages/features-overview-ja.md
+++ b/docs-ja/pages/features-overview-ja.md
@@ -245,5 +245,5 @@ Claude Code は、コードについて推論するモデルと、ファイル
 各機能はセッション内の異なるポイントでロードされます。以下のタブは、各機能がいつロードされるか、およびコンテキストに何が入るかを説明しています。
 
-![コンテキストロード：CLAUDE.md はセッション開始時にロードされ、すべてのリクエストに留まります。MCP ツール名は開始時にロードされ、完全なスキーマは使用時に遅延されます。スキルは開始時に説明をロードし、呼び出し時に完全なコンテンツをロードします。サブエージェントは独立したコンテキストを取得します。フックは外部で実行されます。](https://mintcdn.com/claude-code/ikqp3_70mqIahteV/images/context-loading.svg?fit=max\&auto=format\&n=ikqp3_70mqIahteV\&q=85\&s=aab139e750494a237ae2e0c8f9139b0a)
+![コンテキストロード：CLAUDE.md はセッション開始時にロードされ、すべてのリクエストに留まります。MCP ツール名は開始時にロードされ、完全なスキーマは使用時に遅延されます。スキルは開始時に説明をロードし、呼び出し時に完全なコンテンツをロードします。サブエージェントは独立したコンテキストを取得します。フックは外部で実行されます。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/context-loading.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=58de81c4e5e3037d22826e38819f4244)
 
 > [tab] CLAUDE.md
```

</details>

<details>
<summary>gateways-ja.md</summary>

```diff
diff --git a/docs-ja/pages/gateways-ja.md b/docs-ja/pages/gateways-ja.md
index 5f6cfd8..40257ae 100644
--- a/docs-ja/pages/gateways-ja.md
+++ b/docs-ja/pages/gateways-ja.md
@@ -25,5 +25,5 @@ Claude Code は各モデルリクエストをゲートウェイに送信しま
 プロバイダーは Anthropic の API、または Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry などの [クラウドプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md) にできます。Claude apps ゲートウェイ、または単一の Anthropic 形式エンドポイントを公開する別のゲートウェイを使用する場合、プロバイダーを変更しても開発者マシンに触れる必要はありません。
 
-![Claude Code がゲートウェイを通じてルーティングされることを示す図。開発者マシンゾーンでは、Claude Code CLI と VS Code 拡張機能が、開発者ごとの認証情報を使用してゲートウェイアドレスにリクエストを送信します。あなたのインフラストラクチャというラベルのゾーンでは、ゲートウェイが認証、使用状況の追跡、予算、ルーティングを処理し、組織の認証情報を使用してリクエストを転送します。モデルプロバイダーゾーンでは、実線矢印が設定したプロバイダー（Anthropic API として表示）に向かい、破線矢印が他のプロバイダーオプション（Amazon Bedrock、Google Cloud、Microsoft Foundry の例として示されている）に向かいます。](https://mintcdn.com/claude-code/-uq-4JE0W_JO5Er5/images/llm-gateway-flow.svg?fit=max\&auto=format\&n=-uq-4JE0W_JO5Er5\&q=85\&s=1c1a8dcc0cfcc3a58652cc8e28cd3e20)
+![Claude Code がゲートウェイを通じてルーティングされることを示す図。開発者マシンゾーンでは、Claude Code CLI と VS Code 拡張機能が、開発者ごとの認証情報を使用してゲートウェイアドレスにリクエストを送信します。あなたのインフラストラクチャというラベルのゾーンでは、ゲートウェイが認証、使用状況の追跡、予算、ルーティングを処理し、組織の認証情報を使用してリクエストを転送します。モデルプロバイダーゾーンでは、実線矢印が設定したプロバイダー（Anthropic API として表示）に向かい、破線矢印が他のプロバイダーオプション（Amazon Bedrock、Google Cloud、Microsoft Foundry の例として示されている）に向かいます。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/llm-gateway-flow.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=bb21b971604043e7da29cd572941b204)
 
 2 種類の認証情報が関係しています。
```

</details>

<details>
<summary>hooks-ja.md</summary>

```diff
diff --git a/docs-ja/pages/hooks-ja.md b/docs-ja/pages/hooks-ja.md
index f18931c..b9d2d70 100644
--- a/docs-ja/pages/hooks-ja.md
+++ b/docs-ja/pages/hooks-ja.md
@@ -33,5 +33,5 @@ Claude Code は、セッション中の特定のポイントでフックを実
 * エージェント型ループ内のすべてのツール呼び出しで：`PreToolUse` と `PostToolUse`。ただし、[`EndConversation`](https://code.claude.com/docs/ja/tools-reference#endconversation-tool-behavior) の呼び出しは両方をスキップします
 
-![オプションの Setup から SessionStart に流れ込み、その後、UserPromptSubmit、スラッシュコマンド用の UserPromptExpansion、ネストされたエージェント型ループ（PreToolUse、PermissionRequest、PostToolUse、PostToolUseFailure、PostToolBatch、SubagentStart/Stop、TaskCreated、TaskCompleted）、Stop、StopFailure、または Interrupt を含むターンごとのループ、その後 TeammateIdle、PreCompact、PostCompact、SessionEnd が続くことを示すフック ライフサイクル図。Elicitation と ElicitationResult は MCP ツール実行内にネストされ、PermissionDenied は auto モードでの拒否のための PermissionRequest からの副分岐、WorktreeCreate、WorktreeRemove、Notification、ConfigChange、InstructionsLoaded、CwdChanged、FileChanged、DirectoryAdded はスタンドアロンの非同期イベント、PreSkillShellCommand は読み込み中のスキル内のシェル コマンドの前に実行されるスタンドアロンのブロッキング イベント、PreModelSwitch は要求されたモデル切り替えの前に実行されるスタンドアロンの逐次イベント、PostModelSwitch はセッションのモデルが変更された後に実行されるスタンドアロンの非同期イベント、MessageDisplay はアシスタントのメッセージ テキストのストリーミング中に実行される表示専用イベントとして示されています](https://mintcdn.com/claude-code/dPifexZooABIGKLL/images/hooks-lifecycle.svg?fit=max\&auto=format\&n=dPifexZooABIGKLL\&q=85\&s=35596bd7aeb6de06d551ede2a595919c)
+![オプションの Setup から SessionStart に流れ込み、その後、UserPromptSubmit、スラッシュコマンド用の UserPromptExpansion、ネストされたエージェント型ループ（PreToolUse、PermissionRequest、PostToolUse、PostToolUseFailure、PostToolBatch、SubagentStart/Stop、TaskCreated、TaskCompleted）、Stop、StopFailure、または Interrupt を含むターンごとのループ、その後 TeammateIdle、PreCompact、PostCompact、SessionEnd が続くことを示すフック ライフサイクル図。Elicitation と ElicitationResult は MCP ツール実行内にネストされ、PermissionDenied は auto モードでの拒否のための PermissionRequest からの副分岐、WorktreeCreate、WorktreeRemove、Notification、ConfigChange、InstructionsLoaded、CwdChanged、FileChanged、DirectoryAdded はスタンドアロンの非同期イベント、PreSkillShellCommand は読み込み中のスキル内のシェル コマンドの前に実行されるスタンドアロンのブロッキング イベント、PreModelSwitch は要求されたモデル切り替えの前に実行されるスタンドアロンの逐次イベント、PostModelSwitch はセッションのモデルが変更された後に実行されるスタンドアロンの非同期イベント、MessageDisplay はアシスタントのメッセージ テキストのストリーミング中に実行される表示専用イベントとして示されています](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/hooks-lifecycle.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=49fa0aeae84cbf0bd046dae3bc4d137b)
 
 以下の表は、各イベントがいつ発火するかをまとめています。[フック イベント](#hook-events)セクションでは、各イベントの完全な入力スキーマと決定制御オプションについて説明しています。
@@ -223,5 +223,5 @@ Claude Code は、セッション中の特定のポイントでフックを実
 ここで、macOS/Linux の設定に対して Claude Code が `Bash "rm -rf /tmp/build"` を実行することにしたとします。以下が起こります。
 
-![フック解決の図：PreToolUse が発火し、matcher が Bash へのマッチをチェックし、次に if 条件が Bash(rm \*) へのマッチをチェックします。両方がマッチすると、フック コマンドが実行されて permissionDecision として deny を返すため、ツール呼び出しはブロックされ、Claude Code は処理を続行します。いずれかのチェックがマッチしない場合、フックはスキップされ、ツール呼び出しの続行が許可されます。](https://mintcdn.com/claude-code/ikqp3_70mqIahteV/images/hook-resolution.svg?fit=max\&auto=format\&n=ikqp3_70mqIahteV\&q=85\&s=be0bf3053550c26de5f54cd64674c197)
+![フック解決の図：PreToolUse が発火し、matcher が Bash へのマッチをチェックし、次に if 条件が Bash(rm \*) へのマッチをチェックします。両方がマッチすると、フック コマンドが実行されて permissionDecision として deny を返すため、ツール呼び出しはブロックされ、Claude Code は処理を続行します。いずれかのチェックがマッチしない場合、フックはスキップされ、ツール呼び出しの続行が許可されます。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/hook-resolution.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=85c808178046e5d884af86cb48184932)
 
 **1. イベントが発火**
```

</details>

<details>
<summary>how-claude-code-works-ja.md</summary>

```diff
diff --git a/docs-ja/pages/how-claude-code-works-ja.md b/docs-ja/pages/how-claude-code-works-ja.md
index 6916f45..f1bb164 100644
--- a/docs-ja/pages/how-claude-code-works-ja.md
+++ b/docs-ja/pages/how-claude-code-works-ja.md
@@ -23,5 +23,5 @@ Claude Code はターミナルで実行されるエージェント型アシス
 Claude にタスクを与えると、Claude は**コンテキストの収集**、**アクションの実行**、**結果の検証**という 3 つのフェーズを経て作業を進めます。これらのフェーズは互いに重なり合っています。Claude は全体を通してツールを使用します。たとえば、コードを理解するためにファイルを検索したり、変更を加えるために編集したり、作業を確認するためにテストを実行したりします。
 
-![エージェント型ループの図：プロンプトを起点に、Claude がコンテキストを収集し、アクションを実行し、結果を検証し、タスクが完了するまでこれを繰り返します。ユーザーはいつでも割り込むことができます。](https://mintcdn.com/claude-code/ikqp3_70mqIahteV/images/agentic-loop.svg?fit=max\&auto=format\&n=ikqp3_70mqIahteV\&q=85\&s=4a30fb7ce2815012a9f27c955e2c6bb0)
+![エージェント型ループの図：プロンプトを起点に、Claude がコンテキストを収集し、アクションを実行し、結果を検証し、タスクが完了するまでこれを繰り返します。ユーザーはいつでも割り込むことができます。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/agentic-loop.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=dfb74e217ab2560761b3813e66d2998f)
 
 このループは依頼内容に応じて変化します。コードベースに関する質問であれば、コンテキストの収集だけで済む場合があります。バグ修正では 3 つのフェーズすべてを繰り返し循環します。リファクタリングでは広範な検証が必要になる場合があります。Claude は前のステップで得た情報をもとに各ステップで何が必要かを判断し、数十ものアクションを連鎖させながら、途中で軌道修正を行います。
@@ -116,5 +116,5 @@ Claude は現在のブランチのファイルを見ます。ブランチを切
 `claude --continue` または `claude --resume` でセッションを再開すると、同じセッション ID のままセッションが再び開かれ、新しいメッセージは既存の会話に追加されます。`--fork-session` または `/branch` でフォークすると、履歴が新しいセッション ID にコピーされ、元のセッションは変更されません。
 
-![セッションの継続性を示す図：再開は同じセッションを継続し、フォークは新しい ID を持つ新しい分岐を作成します。](https://mintcdn.com/claude-code/ikqp3_70mqIahteV/images/session-continuity.svg?fit=max\&auto=format\&n=ikqp3_70mqIahteV\&q=85\&s=04ed0984a58e4127e05b3640265241a3)
+![セッションの継続性を示す図：再開は同じセッションを継続し、フォークは新しい ID を持つ新しい分岐を作成します。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/session-continuity.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=958e2fd66c1ea78c8f6f0c3125ffe986)
 
 再開用のフラグ、`/resume` ピッカー、名前の付け方、同じセッションを 2 つのターミナルで開いた場合の動作については、[セッションを管理する](https://code.claude.com/docs/ja/sessions.md)を参照してください。
```

</details>

<details>
<summary>managed-settings-ja.md</summary>

```diff
diff --git a/docs-ja/pages/managed-settings-ja.md b/docs-ja/pages/managed-settings-ja.md
index 6346ec4..2bc744b 100644
--- a/docs-ja/pages/managed-settings-ja.md
+++ b/docs-ja/pages/managed-settings-ja.md
@@ -162,5 +162,5 @@ Claude Code は、優先度の高い順に次の順序でソースを確認し
 次の図は、この順位付けと、どちらの設定でも Claude Code が最初の 3 つのソースから読み取るソース横断キーの例を示しています。
 
-![4 つの管理設定ソースを、最上位のリモート設定から MDM、管理設定ファイルを経て最下位の HKCU レジストリまで順位付けして示した図。デフォルトでは、ポリシーキーを持つ最初のソースがポリシーを提供し、残りはスキップされます。managedSourcesBehavior を merge に設定すると、ポリシーキーを持つすべての管理ソースがキーの種類ごとに組み合わされて反映され、HKCU レジストリは対象外のままです。サイドパネルには、サンドボックスのロック、forceRemoteSettingsRefresh、変数ごとの env マージなどのソース横断キーが、HKCU レジストリを除くすべての管理ソースから読み取られることが示されています。](https://mintcdn.com/claude-code/zuWID2B-Rxm8DEC8/images/managed-source-precedence.svg?fit=max\&auto=format\&n=zuWID2B-Rxm8DEC8\&q=85\&s=53f6be49f06eff48e01422c8ae1bc2e6)
+![4 つの管理設定ソースを、最上位のリモート設定から MDM、管理設定ファイルを経て最下位の HKCU レジストリまで順位付けして示した図。デフォルトでは、ポリシーキーを持つ最初のソースがポリシーを提供し、残りはスキップされます。managedSourcesBehavior を merge に設定すると、ポリシーキーを持つすべての管理ソースがキーの種類ごとに組み合わされて反映され、HKCU レジストリは対象外のままです。サイドパネルには、サンドボックスのロック、forceRemoteSettingsRefresh、変数ごとの env マージなどのソース横断キーが、HKCU レジストリを除くすべての管理ソースから読み取られることが示されています。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/managed-source-precedence.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=e5f64cac69f2fbe65599ae3572133e40)
 
 ### 管理ドキュメントが存在するとみなされる場合
```

</details>

<details>
<summary>memory-ja.md</summary>

```diff
diff --git a/docs-ja/pages/memory-ja.md b/docs-ja/pages/memory-ja.md
index a7069c8..72b26a3 100644
--- a/docs-ja/pages/memory-ja.md
+++ b/docs-ja/pages/memory-ja.md
@@ -165,5 +165,5 @@ Claude はまた、現在の作業ディレクトリの下のサブディレク
 この図は、これらの各ファイルの場所とロードされるタイミングを示しています。
 
-![ネストされたディレクトリ shop、api、tests の図。api で起動すると、起動時に 3 つのファイルが最上位のディレクトリから順にロードされる。tests 内のファイルは、Claude がそこでファイルを読み取り、書き込み、または編集した時点でロードされる。](https://mintcdn.com/claude-code/ZNZmIlCWqdNcjk7m/images/claude-md-load-order.svg?fit=max\&auto=format\&n=ZNZmIlCWqdNcjk7m\&q=85\&s=1536891041de9e323ea3387fe592a716)
+![ネストされたディレクトリ shop、api、tests の図。api で起動すると、起動時に 3 つのファイルが最上位のディレクトリから順にロードされる。tests 内のファイルは、Claude がそこでファイルを読み取り、書き込み、または編集した時点でロードされる。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/claude-md-load-order.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=698853fa3c591719fc431f6c2481a59f)
 
 大規模なモノレポで他のチームの CLAUDE.md ファイルが取得される場合は、[`claudeMdExcludes`](#exclude-specific-claude-md-files) を使用してそれらをスキップしてください。ルートおよびディレクトリごとの CLAUDE.md ファイルとルールの完全なレイアウトについては、[モノレポと大規模リポジトリ](https://code.claude.com/docs/ja/large-codebases.md) を参照してください。
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-23</summary>

**変更ファイル:**

```
 docs-ja/pages/changelog.md                      | 12 +++++++++
 docs-ja/pages/code-review-costs-ja.md           |  2 ++
 docs-ja/pages/code-review-pull-requests-ja.md   |  2 ++
 docs-ja/pages/code-review-troubleshooting-ja.md |  1 +
 docs-ja/pages/env-vars-ja.md                    |  1 +
 docs-ja/pages/errors-ja.md                      | 18 +++++++++----
 docs-ja/pages/github-actions-ja.md              |  2 +-
 docs-ja/pages/hipaa-setup-ja.md                 |  2 +-
 docs-ja/pages/hooks-ja.md                       |  4 ++-
 docs-ja/pages/llm-gateway-rollout-ja.md         |  2 +-
 docs-ja/pages/managed-settings-ja.md            |  6 ++---
 docs-ja/pages/mobile-ja.md                      |  2 +-
 docs-ja/pages/monitoring-usage-ja.md            | 34 +++++++++++------------
 docs-ja/pages/overview-ja.md                    | 10 +++----
 docs-ja/pages/permission-modes-ja.md            |  4 +++
 docs-ja/pages/permissions-ja.md                 | 36 ++++++++++++++++++++-----
 docs-ja/pages/pr-steward-pull-requests-ja.md    | 14 +++++++++-
 docs-ja/pages/pr-steward-setup-ja.md            | 34 +++++++++++++++++++++--
 docs-ja/pages/prompt-caching-ja.md              |  2 +-
 docs-ja/pages/remote-control-ja.md              |  2 +-
 docs-ja/pages/sandbox-setup-ja.md               |  9 ++++++-
 docs-ja/pages/sessions-ja.md                    | 11 ++++++++
 docs-ja/pages/settings-ja.md                    |  2 +-
 docs-ja/pages/settings-reference-ja.md          | 18 +++++++------
 docs-ja/pages/setup-ja.md                       | 12 ++++-----
 docs-ja/pages/tools-reference-ja.md             |  9 +++----
 docs-ja/pages/troubleshoot-install-ja.md        |  2 +-
 docs-ja/pages/troubleshooting-ja.md             |  4 ---
 28 files changed, 185 insertions(+), 72 deletions(-)
```

<details>
<summary>changelog.md</summary>

```diff
diff --git a/docs-ja/pages/changelog.md b/docs-ja/pages/changelog.md
index 7af54d8..9b17a25 100644
--- a/docs-ja/pages/changelog.md
+++ b/docs-ja/pages/changelog.md
@@ -1,4 +1,16 @@
 # Changelog
 
+## 2.1.357
+
+- Bug fixes and reliability improvements
+
+## 2.1.356
+
+- Bug fixes and reliability improvements
+
+## 2.1.355
+
+- Bug fixes and reliability improvements
+
 ## 2.1.354
 
```

</details>

<details>
<summary>code-review-costs-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-review-costs-ja.md b/docs-ja/pages/code-review-costs-ja.md
index e265dc0..a069344 100644
--- a/docs-ja/pages/code-review-costs-ja.md
+++ b/docs-ja/pages/code-review-costs-ja.md
@@ -41,4 +41,6 @@ Code Review は、プランに含まれる使用量とは別に、[使用クレ
 [Claude Approvals](https://code.claude.com/docs/ja/approvals-setup.md#what-approvals-costs) のポリシーファイルがあるリポジトリでは、**Review runs** 設定では開始されないレビューが開始されることがあり、[自動レビューが停止することもあります](https://code.claude.com/docs/ja/approvals-policy.md#advisory)。
 
+[PR Steward](https://code.claude.com/docs/ja/pr-steward.md) が修正をプッシュする場合に支払うレビューを減らすには、[そのプッシュで Code Review をスキップする](https://code.claude.com/docs/ja/pr-steward-setup.md#skip-code-review-on-pr-steward’s-pushes)ことができます。
+
 ## 支出を見積もる
 
```

</details>

<details>
<summary>code-review-pull-requests-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-review-pull-requests-ja.md b/docs-ja/pages/code-review-pull-requests-ja.md
index dcfe4d6..1dc4b68 100644
--- a/docs-ja/pages/code-review-pull-requests-ja.md
+++ b/docs-ja/pages/code-review-pull-requests-ja.md
@@ -120,4 +120,6 @@ gh api repos/OWNER/REPO/check-runs/CHECK_RUN_ID --jq '
 * **行が存在しない**: コマンドは件数の代わりに `no severity line` を含むエラーを出力し、0 以外のステータスで終了します。これは指摘 0 件ではなく、判定なしとして扱います。
 
+タイトルが `Code review skipped: PR Steward's own push` の場合、件数は前回のレビューからコピーされたものです。その後 PR Steward が修正した指摘が含まれることがあり、[Code Review がスキップしたコミット](https://code.claude.com/docs/ja/pr-steward-setup.md#skip-code-review-on-pr-steward’s-pushes)内の問題は含まれません。件数を更新するには、`@claude review` とコメントします。マージ前にそれらのコミットのレビューを必須にするには、このタイトルの場合にジョブを失敗させます。
+
 ## レビューをリクエストする
 
```

</details>

<details>
<summary>code-review-troubleshooting-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-review-troubleshooting-ja.md b/docs-ja/pages/code-review-troubleshooting-ja.md
index 33145d9..a72da69 100644
--- a/docs-ja/pages/code-review-troubleshooting-ja.md
+++ b/docs-ja/pages/code-review-troubleshooting-ja.md
@@ -27,4 +27,5 @@ agent:
 | 問題が見つかったことを示すタイトル | レビューが完了し、指摘事項があります | 差分上に表示されない場合は、[インラインコメントとして表示されない問題を見つける](#find-issues-that-aren’t-showing-as-inline-comments)を参照してください |
 | **Code review skipped — no new changes** | 最新のプッシュ後、Code Review は以前のレビューの結果を維持しました | それでもレビューを受けたい場合は、`@claude review` とコメントします |
+| **Code review skipped: PR Steward's own push** | 組織が [PR Steward のプッシュで Code Review をスキップする](https://code.claude.com/docs/ja/pr-steward-setup.md#skip-code-review-on-pr-steward’s-pushes)よう設定しているため、このプッシュはレビューされませんでした | それでもレビューを受けたい場合は、`@claude review` とコメントします |
 | **Code review not repeated — earlier findings still open** | 最新のプッシュ後、Code Review は以前のレビューの結果を維持しており、そのレビューの Important の指摘事項がまだ未解決です | 修正をプッシュするか、それでもレビューを受けたい場合は `@claude review` とコメントします。[プッシュ後も以前の結果が維持される場合](https://code.claude.com/docs/ja/code-review-pull-requests.md#when-a-push-keeps-the-earlier-result)を参照してください |
 | **Code review failed** または **Code review timed out** | レビューが完了しませんでした | 再実行するには、[失敗またはタイムアウトしたレビューを再トリガーする](#retrigger-a-failed-or-timed-out-review)を参照してください |
```

</details>

<details>
<summary>env-vars-ja.md</summary>

```diff
diff --git a/docs-ja/pages/env-vars-ja.md b/docs-ja/pages/env-vars-ja.md
index 56e9eaf..80ac0e7 100644
--- a/docs-ja/pages/env-vars-ja.md
+++ b/docs-ja/pages/env-vars-ja.md
@@ -655,4 +655,5 @@ Claude Code の一部の機能は、Anthropic から取得する機能フラグ
 * [`/project` または `/tags`](https://code.claude.com/docs/ja/commands) を実行する
 * [`/notifications`](https://code.claude.com/docs/ja/commands) を実行するか、[`showNotificationPreviews`](https://code.claude.com/docs/ja/settings-reference#shownotificationpreviews) でプレビューをオンにする
+* セッションピッカーから[セッションをアーカイブする](https://code.claude.com/docs/ja/sessions.md#archive-a-session)
 * claude.ai アカウントで有効にした[スキル](https://code.claude.com/docs/ja/skills.md#where-synced-skills-load)と[プラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)をターミナルセッションに自動的に同期する。`DISABLE_TELEMETRY` または `DO_NOT_TRACK` のみで取得をオフにした場合は、v2.1.341 以降であれば引き続き同期できます。[スキル](https://code.claude.com/docs/ja/skills.md#where-synced-skills-load)と[プラグイン](https://code.claude.com/docs/ja/plugins/loading.md#sign-in-requirements-for-terminal-sync)の同期に関するその他の要件を確認してください
 * ターミナルまたは VS Code から[クラウドセッション用の自動圧縮ウィンドウを保存する](https://code.claude.com/docs/ja/model-config.md#save-a-window-for-cloud-sessions)
```

</details>

<details>
<summary>errors-ja.md</summary>

```diff
diff --git a/docs-ja/pages/errors-ja.md b/docs-ja/pages/errors-ja.md
index a33ffef..5db34c4 100644
--- a/docs-ja/pages/errors-ja.md
+++ b/docs-ja/pages/errors-ja.md
@@ -131,5 +131,5 @@ agent:
 | `Your account does not have access to Claude. Please login again or contact your administrator.` | [認証](#oauth-token-revoked-or-expired) |
 | `API Error: 401 Invalid authentication credentials` | [認証](#api-error-401-invalid-authentication-credentials) |
-| `Login expired · Please run /login` | [認証](#login-expired) |
+| `Login expired · Please run /login` / `Login expired · Sign in again to continue` | [認証](#login-expired) |
 | クラウドセッションでの `Authentication error · This may be a temporary network issue` | メッセージを再送信してください。 |
 | エージェントビューでの `login required — run /login` | その後にこの表に記載されたメッセージが続く場合は、その行を参照してください。それ以外の場合は `/login` を実行してください。 |
@@ -239,4 +239,5 @@ agent:
 | `Prompt is too long · this conversation is a single exchange` / `A single-exchange conversation cannot be compacted` | [リクエストエラー](#prompt-is-too-long) |
 | `Prompt is too long · the provider said:` | [リクエストエラー](#prompt-is-too-long) |
+| `Prompt is too long · compacted` / `Compacted, but the messages alone are still` / `Compacted, but nothing more can be compacted` | [リクエストエラー](#prompt-is-too-long) |
 | `Context limit reached · /compact or /clear to continue` | [リクエストエラー](#prompt-is-too-long) |
 | `Context limit reached · /clear to continue` | [リクエストエラー](#prompt-is-too-long) |
@@ -435,4 +436,5 @@ agent:
 | `This conversation is also open in` の後に `can't see each other's work` が続く | [セッションを分岐する](https://code.claude.com/docs/ja/sessions.md#branch-a-session) |
 | `The original session is still open and keeps its goal` | [目標に向けて Claude に作業を続けさせる](https://code.claude.com/docs/ja/goal.md) |
+| `Every session you can continue here is archived` | [セッションをアーカイブする](https://code.claude.com/docs/ja/sessions.md#archive-a-session) |
 | `Windows reported an error (EBADF) when Claude Code read this session's transcript file` | [コマンドラインエラー](#windows-reported-an-error-ebadf) |
 | `Failed to resolve base branch "HEAD"` / `Failed to resolve HEAD in <folder>` | [worktree で並列セッションを実行する](https://code.claude.com/docs/ja/common-workflows.md#run-parallel-sessions-with-worktrees) |
@@ -743,4 +745,5 @@ agent:
 | `Instruction file not loaded` | [設定の警告](#instruction-file-not-loaded) |
 | `~/.claude/CLAUDE.md and ~/.claude/rules no longer load here because CLAUDE_CONFIG_DIR is set` / `~/.claude/CLAUDE.md no longer loads` | [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars#variables) ディレクトリ内の `CLAUDE.md` ファイルに `@~/.claude/CLAUDE.md` を追加し、ルールを維持するために、そのディレクトリの `rules` フォルダを `~/.claude/rules` へのシンボリックリンクにしてください。 |
+| `CLAUDE_CONFIG_DIR needs a full path` | [設定ファイルで変数を設定する](https://code.claude.com/docs/ja/env-vars.md#in-settings-files) |
 | `Not loaded: rename <path>, then restart — its name uses "<name>", a name reserved for the skills synced from your claude.ai account` | [設定の警告](#a-skill-command-or-workflow-wasnt-loaded-because-its-name-is-reserved) |
 | `N skill or command names refused: run with --debug to see which ([names]), rename, then restart` | [設定の警告](#skill-or-command-name-refused) |
@@ -796,4 +799,5 @@ agent:
```

</details>

<details>
<summary>github-actions-ja.md</summary>

```diff
diff --git a/docs-ja/pages/github-actions-ja.md b/docs-ja/pages/github-actions-ja.md
index 49c8cfd..cb060b6 100644
--- a/docs-ja/pages/github-actions-ja.md
+++ b/docs-ja/pages/github-actions-ja.md
@@ -57,5 +57,5 @@ Claude Code GitHub Action は 2 つの方法のいずれかでセットアップ
 **Set up GitHub Actions workflows** を選択します。アプリのインストールのみで停止するには、ワークフローのセットアップを断り、後で `/install-github-app` を再度実行します。
 
-ワークフローの一覧で、両方が不要な場合は、`@claude` メンションワークフローまたはプルリクエストレビューワークフローの選択を解除します。
+ワークフローの一覧で、どちらか一方だけでよい場合は、`@claude` メンションワークフローまたはプルリクエストレビューワークフローの選択を解除します。
 
 リポジトリに既に `claude.yml` ワークフローファイルがある場合は、ワークフローの一覧の代わりに更新プロンプトが表示されます。既存のファイルを保持するには、**Skip workflow update (configure secrets only)** を選択し、プルリクエストのステップはスキップします。
```

</details>

<details>
<summary>hipaa-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/hipaa-setup-ja.md b/docs-ja/pages/hipaa-setup-ja.md
index 699f0cf..90e267f 100644
--- a/docs-ja/pages/hipaa-setup-ja.md
+++ b/docs-ja/pages/hipaa-setup-ja.md
@@ -321,5 +321,5 @@ Owner がクラウドセッションをオンにした後も、次の制限が
 | クラウドセッションがドメインにアクセスできない | クラウドセッションがアクセスできるドメインは Owner が設定します。正確な名前で [Owner にドメインの許可を依頼](https://code.claude.com/docs/ja/cloud-environments.md#network-access-with-the-unified-hipaa-configuration)してください。クラウドセッションは、ワイルドカードのエントリや、`.internal` や `.local` で終わる名前などの内部名をスキップします |
 | `claude --cloud` がローカルリポジトリのアップロードを拒否する | ローカルリポジトリのアップロードはオフになっています。GitHub からセッションを開始するには、開発者がまだ接続していなければ [GitHub を接続](https://code.claude.com/docs/ja/web-quickstart.md#connect-github)します。これには Owner が [GitHub をオンにする](#decide-on-github-and-network-access)必要があります。その後、リポジトリに Claude GitHub App をインストールしてもらい、ブランチをプッシュします |
-| `/web-setup` が利用できない | クイックセットアップはオフになっています。開発者は代わりにブラウザで GitHub を接続します |
+| `/web-setup` が利用できない | Quick setup はオフになっています。開発者は代わりにブラウザで GitHub を接続します |
 | WebFetch ツールが利用できない | クラウドセッションでも WebFetch はオフになっています |
 | [`/big-bets`](https://code.claude.com/docs/ja/claude-code-on-the-web#big-bets)、[Code Review](https://code.claude.com/docs/ja/code-review.md)、[ultrareview](https://code.claude.com/docs/ja/ultrareview.md)、[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)が利用できない | これらをオンにする設定はありません |
```

</details>

<details>
<summary>hooks-ja.md</summary>

```diff
diff --git a/docs-ja/pages/hooks-ja.md b/docs-ja/pages/hooks-ja.md
index 73486a6..f18931c 100644
--- a/docs-ja/pages/hooks-ja.md
+++ b/docs-ja/pages/hooks-ja.md
@@ -2256,5 +2256,7 @@ Monitor コマンドを許可または書き換えるには、[Monitor コマン
 #### auto モードでの PreToolUse の `updatedInput`
 
-[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)でフックが `permissionDecision` なしで `updatedInput` を返すと、Claude Code は変更された呼び出しを拒否することがあります。[サーバーがレビューした](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)のは Claude が書いた入力であり、フックが返した入力ではないためです。Anthropic API に直接接続している対話ターミナルセッションと VS Code セッションでは、拒否に次のテキストが含まれます。
+[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)でフックが `permissionDecision` フィールドなしで `updatedInput` フィールドを返すと、[サーバー側の分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)が変更された入力をカバーしていない場合、Claude Code はその呼び出しを拒否することがあります。
+
+Anthropic API に直接接続している対話ターミナルセッションと VS Code セッションでは、拒否に次のテキストが含まれます。
 
 ```text theme={null}
```

</details>

<details>
<summary>llm-gateway-rollout-ja.md</summary>

```diff
diff --git a/docs-ja/pages/llm-gateway-rollout-ja.md b/docs-ja/pages/llm-gateway-rollout-ja.md
index c5d49d1..b79ea65 100644
--- a/docs-ja/pages/llm-gateway-rollout-ja.md
+++ b/docs-ja/pages/llm-gateway-rollout-ja.md
@@ -235,5 +235,5 @@ Claude Code をネイティブクライアントまたはパブリッククラ
 ID プロバイダーからのすべてのトークンについて、署名、発行者、有効期限、および対象者（`aud` クレーム）をゲートウェイで確認させます。他のアプリケーション向けに発行されたトークンを排除するため、次の対象者のみを受け入れます。
 
-* **ID トークン**：Claude Code のクライアント ID。ゲートウェイが両方に対応する場合は Claude Desktop のクライアント ID
+* **ID トークン**：Claude Code のクライアント ID。ゲートウェイが両方に対応する場合は Claude Desktop のクライアント ID も
 * **アクセストークン**（**送信するトークンを選択する** でアクセストークンに切り替えた場合）：ゲートウェイに割り当てられた対象者
 
```

</details>

<details>
<summary>managed-settings-ja.md</summary>

```diff
diff --git a/docs-ja/pages/managed-settings-ja.md b/docs-ja/pages/managed-settings-ja.md
index 38a4ae8..6346ec4 100644
--- a/docs-ja/pages/managed-settings-ja.md
+++ b/docs-ja/pages/managed-settings-ja.md
@@ -196,5 +196,5 @@ WSL では `/etc/claude-code` もユーザーが書き込み可能です。Windo
 * `sandbox.filesystem.disabled` と `sandbox.network.strictAllowlist`
 * [`useAutoModeDuringPlan`](https://code.claude.com/docs/ja/settings-reference#useautomodeduringplan)、[`syncClaudeAiSkills`](https://code.claude.com/docs/ja/settings-reference#syncclaudeaiskills)、[`syncClaudeAiPlugins`](https://code.claude.com/docs/ja/settings-reference#syncclaudeaiplugins)。いずれかの管理ソースからの `false` でその動作がオフになります。各キーは拒否することしかできません。
-  * 開発者のユーザー設定またはローカル設定の `false` でもオフになります
+  * 開発者の[ユーザー設定またはローカル設定](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)にある `false` でも、その開発者自身のマシン上でその動作をオフにできます
   * `useAutoModeDuringPlan` については、開発者が [`--setting-sources`](https://code.claude.com/docs/ja/cli-reference#cli-flags) などのオプションで除外したユーザーファイルまたはローカルファイルの `false` はカウントされません。除外されたファイルを無視するには Claude Code v2.1.314 以降が必要です
 * [`enableArtifact`](https://code.claude.com/docs/ja/settings-reference#enableartifact)。いずれかの管理ソースからの `false` で [Artifact ツール](https://code.claude.com/docs/ja/artifacts.md)がオフになります。開発者のユーザー設定、プロジェクト設定、またはローカル設定の `false` でもオフになり、どのソースからも再びオンにすることはできません。[下位レベルのどの値が引き続き有効か](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を参照してください。Claude Code v2.1.242 以降が必要です
@@ -338,5 +338,5 @@ Claude Desktop アプリの [Cowork](https://claude.com/docs/cowork/overview) 
 * `(remote + file, merged)` または別のリスト（`, merged` で終わる）：組織が[すべての管理対象ソースを構成](#compose-every-managed-source)し、Claude Code がリストされたソースをポリシーにマージしました。下位のソースは、リストに表示されなくても `env` 変数を提供できます。Claude Code v2.1.242 以降が必要です
 * `(HKCU)`：ユーザー書き込み可能なレジストリ フォールバック
-* `(parent process)`：[埋め込みホスト](#let-an-embedding-host-add-policy)が制限的な設定を提供しました
+* `(parent process)`：[埋め込みホスト](#let-an-embedding-host-add-policy)が設定を提供しました
 * `(helper)`：選択した MDM またはファイル ソースによって構成された [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper)
 
@@ -406,5 +406,5 @@ Claude Code は `permissions`、`autoMode`、`worktree`、および `attribution
 | `allowedChannelPlugins` | 値を修正するまで空のアローリストとして適用されるため、`--channels` に渡されるチャネル プラグインは許可されません。個別のエントリが無効なだけの場合、それを削除し、残りを適用します。 |
 | `strictKnownMarketplaces` | 値が修正されるまで空のアローリストとして適用されるため、[マーケットプレイス ソース](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install)は許可されません。無効なエントリ、または `hostPattern` 正規表現がコンパイルされないなど適用できないエントリは削除され、有効なサブセットが適用されます。 |
-| `availableModels` | 修正されるまで空のアローリストとして適用されるため、デフォルト モデルのみが利用可能です。文字列以外のエントリは削除され、有効なサブセットが適用されます。 |
+| `availableModels` | 修正されるまで空のアローリストとして適用されるため、Default モデルのみが利用可能です。文字列以外のエントリは削除され、有効なサブセットが適用されます。 |
 | [`availableModelsMatch`](https://code.claude.com/docs/ja/settings-reference#availablemodelsmatch) | 値が修正されるまで `exact` として扱われます。 |
 | [`allowedAdminConsoleOrgUUIDs`](https://code.claude.com/docs/ja/settings-reference#allowedadminconsoleorguuids) | 値が修正されるまで空のリストとして扱われます。 |
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-22</summary>

**変更ファイル:**

```
 docs-ja/pages/accessibility-ja.md                  |   3 +-
 docs-ja/pages/admin-setup-ja.md                    |  33 +-
 docs-ja/pages/advisor-ja.md                        |  11 +-
 docs-ja/pages/agent-teams-ja.md                    |  20 +-
 docs-ja/pages/agent-view-ja.md                     |  12 +-
 docs-ja/pages/amazon-bedrock-ja.md                 |  65 ++-
 docs-ja/pages/analytics-ja.md                      |   8 +-
 docs-ja/pages/approvals-classifiers-ja.md          |   5 +-
 docs-ja/pages/approvals-github-rules-ja.md         |   2 +-
 docs-ja/pages/approvals-policy-ja.md               |  24 +-
 docs-ja/pages/approvals-pull-requests-ja.md        |  16 +-
 docs-ja/pages/approvals-troubleshooting-ja.md      |   2 +-
 docs-ja/pages/artifacts-ja.md                      |  36 +-
 docs-ja/pages/authentication-ja.md                 |   2 +-
 docs-ja/pages/auto-mode-classifier-billing-ja.md   |   2 +-
 docs-ja/pages/auto-mode-config-ja.md               |  61 ++-
 docs-ja/pages/best-practices-ja.md                 |   8 +-
 docs-ja/pages/changelog.md                         | 163 ++++++
 docs-ja/pages/channels-ja.md                       |   2 +-
 docs-ja/pages/channels-reference-ja.md             |   4 +-
 docs-ja/pages/chrome-ja.md                         | 107 ++--
 docs-ja/pages/claude-apps-gateway-config-ja.md     |  83 ++-
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     |  31 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |  28 +-
 .../pages/claude-apps-gateway-spend-limits-ja.md   |  12 +-
 docs-ja/pages/claude-code-on-the-web-ja.md         |  33 +-
 docs-ja/pages/claude-directory-ja.md               |  12 +-
 ...-models-on-google-cloud-anthropic-managed-ja.md |   2 +-
 docs-ja/pages/claude-platform-on-aws-ja.md         |   2 +-
 docs-ja/pages/claude-projects-ja.md                | 117 +++--
 docs-ja/pages/claude-security-ja.md                |   2 +-
 docs-ja/pages/claude-ship-ja.md                    |   2 +-
 docs-ja/pages/cli-reference-ja.md                  |   6 +-
 docs-ja/pages/cloud-environments-ja.md             |  39 +-
 docs-ja/pages/code-mode-ja.md                      |   2 +-
 docs-ja/pages/code-review-costs-ja.md              |   2 +-
 docs-ja/pages/code-review-customize-ja.md          |  17 +-
 docs-ja/pages/code-review-ja.md                    |   2 +-
 docs-ja/pages/commands-ja.md                       |   5 +-
 docs-ja/pages/computer-use-ja.md                   |  45 +-
 docs-ja/pages/context-window-ja.md                 |   2 +-
 docs-ja/pages/corporate-launcher-ja.md             |   2 +
 docs-ja/pages/cross-session-messaging-ja.md        |   2 +-
 docs-ja/pages/data-usage-ja.md                     |   2 +-
 docs-ja/pages/debug-your-config-ja.md              |   4 +-
 docs-ja/pages/deep-links-ja.md                     |   6 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |  12 +-
 docs-ja/pages/desktop-ja.md                        | 121 +++--
 docs-ja/pages/desktop-ssh-admin-ja.md              | 133 ++---
 docs-ja/pages/desktop-ssh-ja.md                    |   2 +-
 docs-ja/pages/desktop-ssh-troubleshooting-ja.md    |  27 +-
 docs-ja/pages/desktop-wsl-ja.md                    |  10 +-
 docs-ja/pages/env-vars-ja.md                       |  24 +-
 docs-ja/pages/errors-ja.md                         | 145 +++++-
 docs-ja/pages/fast-mode-ja.md                      |  76 +--
 docs-ja/pages/feature-availability-ja.md           |   9 +-
 docs-ja/pages/github-actions-ja.md                 |  14 +-
 docs-ja/pages/github-enterprise-server-ja.md       |  72 +--
 docs-ja/pages/glossary-ja.md                       |   2 +-
 docs-ja/pages/goal-ja.md                           |  12 +-
 docs-ja/pages/google-vertex-ai-ja.md               |  46 +-
 docs-ja/pages/hipaa-setup-ja.md                    |   5 +-
 docs-ja/pages/hooks-guide-ja.md                    |   6 +-
 docs-ja/pages/hooks-ja.md                          | 252 ++++++---
 docs-ja/pages/how-claude-code-works-ja.md          |   3 +-
 docs-ja/pages/interactive-mode-ja.md               |   3 +-
 docs-ja/pages/keybindings-ja.md                    |   2 +
 docs-ja/pages/llm-gateway-connect-ja.md            |  43 +-
 docs-ja/pages/llm-gateway-ja.md                    |   2 +-
 docs-ja/pages/llm-gateway-protocol-ja.md           |  19 +-
 docs-ja/pages/llm-gateway-rollout-ja.md            |  31 +-
 docs-ja/pages/managed-mcp-ja.md                    |   2 +-
 docs-ja/pages/managed-settings-ja.md               |  48 +-
 docs-ja/pages/mcp-ja.md                            |  89 ++--
 docs-ja/pages/mcp-quickstart-ja.md                 |   2 +-
 docs-ja/pages/memory-ja.md                         |   6 +-
 docs-ja/pages/microsoft-foundry-ja.md              |   6 +-
 docs-ja/pages/mobile-ja.md                         |  12 +-
 docs-ja/pages/model-config-ja.md                   | 406 +++++++++------
 docs-ja/pages/monitoring-usage-ja.md               |  19 +-
 docs-ja/pages/overview-ja.md                       |  12 +-
 docs-ja/pages/permission-modes-ja.md               |  27 +-
 docs-ja/pages/permissions-ja.md                    |   6 +-
 docs-ja/pages/platforms-ja.md                      |   4 +-
 docs-ja/pages/plugin-evals-ja.md                   |  16 +-
 docs-ja/pages/prompt-caching-ja.md                 |  31 +-
 docs-ja/pages/remote-control-ja.md                 |  27 +-
 docs-ja/pages/routines-ja.md                       |  20 +-
 docs-ja/pages/sandbox-admin-config-ja.md           |   1 +
 docs-ja/pages/scheduled-tasks-ja.md                |  12 +-
 .../self-hosted-agent-proxy-credentials-ja.md      |   2 +-
 docs-ja/pages/self-hosted-agent-proxy-ja.md        |   2 +-
 docs-ja/pages/self-hosted-agent-proxy-setup-ja.md  |   2 +-
 .../self-hosted-environments-configuration-ja.md   |   8 +-
 .../pages/self-hosted-environments-deploy-ja.md    |  28 +-
 docs-ja/pages/self-hosted-environments-ja.md       |  11 +-
 .../self-hosted-environments-quickstart-ja.md      |   6 +-
 .../pages/self-hosted-environments-reference-ja.md |   2 +-
 docs-ja/pages/server-managed-settings-ja.md        |  24 +-
 docs-ja/pages/sessions-ja.md                       |   2 +-
 docs-ja/pages/settings-example-ja.md               |   7 +-
 docs-ja/pages/settings-ja.md                       |  14 +-
 docs-ja/pages/settings-reference-ja.md             | 571 ++++++++++++---------
 docs-ja/pages/skills-ja.md                         |   6 +-
 docs-ja/pages/sub-agents-ja.md                     |  22 +-
 docs-ja/pages/third-party-integrations-ja.md       |   4 +-
 docs-ja/pages/tools-reference-ja.md                |  25 +-
 docs-ja/pages/troubleshoot-install-ja.md           |   1 +
 docs-ja/pages/ultrareview-ja.md                    |   3 +
 docs-ja/pages/vs-code-settings-ja.md               |   3 +-
 docs-ja/pages/web-quickstart-ja.md                 |  34 +-
 docs-ja/pages/workflows-ja.md                      |   8 +-
 docs-ja/pages/worktrees-ja.md                      |  14 +-
 docs-ja/pages/zero-data-retention-ja.md            |   8 +-
 114 files changed, 2330 insertions(+), 1340 deletions(-)
```

<details>
<summary>accessibility-ja.md</summary>

```diff
diff --git a/docs-ja/pages/accessibility-ja.md b/docs-ja/pages/accessibility-ja.md
index f094531..dbfbe4a 100644
--- a/docs-ja/pages/accessibility-ja.md
+++ b/docs-ja/pages/accessibility-ja.md
@@ -55,5 +55,6 @@ Claude Code が最初に出力する行がモードを確認します。`[Screen
 | [`CLAUDE_AX_STARTUP_QUIET_MS`](https://code.claude.com/docs/ja/env-vars#variables) | 環境変数 | Claude Code が確認行の後、スクリーンリーダーモードで最初のプロンプトを描画する前に待機する時間。Claude Code v2.1.217 以降が必要です。 |
 | [`CLAUDE_AX_PREPARK_MS`](https://code.claude.com/docs/ja/env-vars#variables) | 環境変数 | 設定した場合、スクリーンリーダーモードで新しい行または変更された行を書き込む前に、Claude Code がターミナルカーソルを現在の行の先頭に保持するミリ秒数。Claude Code v2.1.233 以降が必要です。 |
-| [`CLAUDE_CODE_ACCESSIBILITY`](https://code.claude.com/docs/ja/env-vars#variables) | 環境変数 | `1` に設定した場合、macOS Zoom などのスクリーン拡大鏡に対して表示されたままのターミナルカーソル。カーソルは入力キャレットに従い、Claude Code v2.1.218 以降では、`/config` や `/plugin` などのメニューとパネルの強調表示された行に従います。 |
+| [`CLAUDE_AX_ANNOUNCEMENT_HOLD_MS`](https://code.claude.com/docs/ja/env-vars#variables) | 環境変数 | スクリーンリーダーモードでプランを承認した後、スクリーンリーダーが新しい権限モードを読み上げられるように画面の更新を停止するミリ秒数。Claude Code v2.1.288 以降が必要です。 |
+| [`CLAUDE_CODE_ACCESSIBILITY`](https://code.claude.com/docs/ja/env-vars#variables) | 環境変数 | `1` に設定した場合、macOS Zoom などのスクリーン拡大鏡に対して表示されたままのターミナルカーソル。カーソルは入力キャレットと、`/config` や `/plugin` などのメニューとパネルの強調表示された行に従います。 |
 | [`prefersReducedMotion`](https://code.claude.com/docs/ja/settings-reference#prefersreducedmotion) | 設定 | `true` の場合、スピナー、シマー、およびその他のアニメーションが削減または非表示になります。 |
 | [`theme`](https://code.claude.com/docs/ja/settings-reference#theme) | 設定 | 色覚異常対応の `dark-daltonized` および `light-daltonized` テーマを含むインターフェースカラー。[`/theme`](https://code.claude.com/docs/ja/commands#all-commands) で選択することもできます。 |
```

</details>

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index 5622968..ed11f12 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -43,7 +43,7 @@ Claude Code は複数の API プロバイダーのいずれかを通じて Claud
 | Microsoft Foundry | 既存の Azure コンプライアンス制御と課金を継承したい場合 |
 
-一部の Claude Code 機能には claude.ai アカウントが必要です。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)、[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)、[Code Review](https://code.claude.com/docs/ja/code-review.md)、[Remote Control](https://code.claude.com/docs/ja/remote-control.md)、および [Chrome 拡張機能](https://code.claude.com/docs/ja/chrome.md) は、Console API キーまたはクラウドプロバイダーの認証情報だけでは利用できません。Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry を通じてデプロイする場合は、開発者が Claude for Teams または Enterprise シートも必要かどうかを検討してください。各機能ページにはプラン要件が記載されています。
+[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)、[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)、[Code Review](https://code.claude.com/docs/ja/code-review.md)、[Remote Control](https://code.claude.com/docs/ja/remote-control.md)、および [Chrome 拡張機能](https://code.claude.com/docs/ja/chrome.md) には [Claude サブスクリプション](https://code.claude.com/docs/ja/feature-availability.md#features-that-require-a-claude-subscription) が必要です。Claude Console、Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry を通じてデプロイする場合は、開発者が Claude for Teams または Enterprise シートも必要かどうかを検討してください。
 
-認証、リージョン、機能パリティをカバーする完全なプロバイダー比較については、[エンタープライズ展開概要](https://code.claude.com/docs/ja/third-party-integrations.md) を参照してください。各プロバイダーの認証セットアップは [認証](https://code.claude.com/docs/ja/authentication.md) にあります。
+課金、リージョン、認証の観点でプロバイダーを比較するには、[エンタープライズデプロイの概要](https://code.claude.com/docs/ja/third-party-integrations.md) を参照してください。各プロバイダーの認証セットアップは [認証](https://code.claude.com/docs/ja/authentication.md) にあります。
 
 [ネットワーク設定](https://code.claude.com/docs/ja/network-config.md) のプロキシとファイアウォール要件は、プロバイダーに関係なく適用されます。複数のプロバイダーの前に単一のエンドポイントを配置したい場合、または集中化されたリクエストログを記録したい場合は、[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を参照してください。
@@ -101,5 +101,5 @@ WSL 2 ユーティリティ VM 内のプロセスは、Windows 側のエンド
 | :- | :- | :- |
 | [権限ルール](https://code.claude.com/docs/ja/permissions.md) | 特定のツールやコマンドを許可、確認、または拒否します | `permissions.allow`、`permissions.deny` |
-| [権限のロックダウン](https://code.claude.com/docs/ja/permissions.md#managed-only-settings) | 管理設定を[権限ルールの唯一の設定ソース](https://code.claude.com/docs/ja/settings-reference.md#allowmanagedpermissionrulesonly)にします。`--dangerously-skip-permissions` を無効にします | `allowManagedPermissionRulesOnly`、`permissions.disableBypassPermissionsMode` |
+| [権限のロックダウン](https://code.claude.com/docs/ja/permissions.md#managed-only-settings) | 開発者の設定にある[権限ルール](https://code.claude.com/docs/ja/settings-reference.md#allowmanagedpermissionrulesonly)のうち、どれを適用するかを制限します。`--dangerously-skip-permissions` を無効にします | `allowManagedPermissionRulesOnly`、`permissions.disableBypassPermissionsMode` |
 | [開始時の権限モード](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in) | 組み込みの開始時権限モードの代わりに、開発者のターミナルセッションが開始する権限モードを選択するか、auto モードを削除します。VS Code 拡張機能が設定された `defaultMode` を読み込むタイミングについては、[権限モードの切り替え](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を参照してください | `permissions.defaultMode`、`permissions.disableAutoMode` |
 | [サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md) | ドメイン許可リストを使用した OS レベルのファイルシステムおよびネットワークの分離 | `sandbox.enabled`、`sandbox.network.allowedDomains` |
@@ -122,5 +122,5 @@ WSL 2 ユーティリティ VM 内のプロセスは、Windows 側のエンド
 | [テレメトリのオプトアウト](https://code.claude.com/docs/ja/data-usage.md#telemetry-services) | すべてのデバイスで、Anthropic に送信される使用状況メトリクス、エラーレポート、アンケートをオフにします | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` を `1` に設定した `env`。カテゴリごとの変数はリンク先のセクションに記載されています |
 
-メンバーが claude.ai または Anthropic API 経由でサインインし、Claude Enterprise プランを利用している場合は、何もデプロイせずに組織の管理設定からモデルを管理することもできます。
+メンバーが claude.ai または Anthropic API 経由でサインインし、Claude Enterprise プランを利用している場合は、何もデプロイせずに組織の管理者設定からモデルを管理することもできます。
 
 * [組織のモデル制限](https://code.claude.com/docs/ja/model-config.md#organization-model-restrictions)：個々のモデルを無効にします。サーバー側で強制されます。
@@ -132,7 +132,7 @@ WSL 2 ユーティリティ VM 内のプロセスは、Windows 側のエンド
 [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)には、claude.ai 上に独自の管理画面があります。
```

</details>

<details>
<summary>advisor-ja.md</summary>

```diff
diff --git a/docs-ja/pages/advisor-ja.md b/docs-ja/pages/advisor-ja.md
index 62f8fd1..bed4ada 100644
--- a/docs-ja/pages/advisor-ja.md
+++ b/docs-ja/pages/advisor-ja.md
@@ -19,5 +19,5 @@ agent:
 > advisor ツールは非推奨であり、Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、または [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md) が必要です。Claude Platform on AWS または Claude Models on Google Cloud (Anthropic managed) では、Claude Code v2.1.300 以降が必要です。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry では利用できません。動作、価格設定、および利用可能性は変更される可能性があります。
 
-advisor ツールを使用すると、Claude はタスク中の重要な瞬間（アプローチをコミットする前、繰り返し発生するエラーで行き詰まった場合、またはタスク完了を宣言する前など）に、通常はより強力な 2 番目のモデルに相談できます。advisor は、すべてのツール呼び出しと結果を含む完全な会話を受け取り、Claude が続行する前に適用するガイダンスを返します。
+advisor ツールを使用すると、Claude はタスク中の重要な瞬間（アプローチを決定する前、繰り返し発生するエラーで行き詰まった場合、またはタスク完了を宣言する前など）に、通常はより強力な 2 番目のモデルに相談できます。advisor は、すべてのツール呼び出しと結果を含む完全な会話を受け取り、Claude が続行する前に適用するガイダンスを返します。
 
 > [!WARNING]
@@ -111,7 +111,8 @@ Claude Code はアドバイザーの役割における能力に基づいてモ
 | Opus 4.6 | Fable、Opus、Sonnet 5 以降、Haiku 5.5 |
 | Sonnet 5 または Haiku 5.5 | Fable、Opus 4.7 以降、Sonnet 5 以降、Haiku 5.5 |
-| Opus 4.7 または Opus 4.8 | Fable、Opus 4.7 以降、Sonnet 5.5 |
-| Sonnet 5.5 | Fable、Opus 5 以降、Sonnet 5.5 |
-| Opus 5 または Opus 5.5 | Fable、Opus 5 以降 |
+| Opus 4.7 または Opus 4.8 | Fable、Opus 4.7 以降、Sonnet 5.5 以降 |
+| Sonnet 5.5 | Fable、Opus 5 以降、Sonnet 5.5 以降 |
+| Sonnet 5.6 | Fable、Opus 5 以降、Sonnet 5.6 |
+| Opus 5 以降 | Fable、Opus 5 以降 |
 | Fable 5 | Fable 5.2、Fable 5.1、または Fable 5 |
 | Fable 5.1 | Fable 5.2 または Fable 5.1 |
@@ -153,5 +154,5 @@ Claude Code はリクエストを送信する前にペアリングを検証し
 ## Claude が advisor に相談する場合
 
-Claude は advisor をいつ呼び出すかを決定します。アプローチをコミットする前、エラーが繰り返し発生する場合、およびタスク完了を宣言する前に相談する傾向がありますが、タイミングはルールベースではなくモデル駆動です。
+Claude は advisor をいつ呼び出すかを決定します。アプローチを決定する前、エラーが繰り返し発生する場合、およびタスク完了を宣言する前に相談する傾向がありますが、タイミングはルールベースではなくモデル駆動です。
 
 任意のツールをリクエストするのと同じ方法で、プロンプトで相談をリクエストできます。例えば、`consult the advisor before you continue` のように依頼します。advisor 呼び出しをキャップまたは強制する設定はありません。タスク中に Claude が advisor に相談する頻度を増減したい場合は、指示で言及してください。
```

</details>

<details>
<summary>agent-teams-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-teams-ja.md b/docs-ja/pages/agent-teams-ja.md
index 1bbbc96..e1f465c 100644
--- a/docs-ja/pages/agent-teams-ja.md
+++ b/docs-ja/pages/agent-teams-ja.md
@@ -13,5 +13,5 @@ agent:
 # Claude Code セッションのチームを調整する
 
-> 複数の Claude Code インスタンスがチームとして連携して動作するように調整し、共有タスク、エージェント間メッセージング、および一元管理を実現します。
+> 複数の Claude Code インスタンスがチームとして連携して動作するように調整し、エージェント間メッセージングと一元管理を実現します。
 
 > [!WARNING]
@@ -40,5 +40,5 @@ agent:
 ![Subagent とエージェントチームのアーキテクチャを比較する図。Subagents はメインエージェントによって生成され、作業を実行し、結果を報告します。エージェントチームは共有タスクリストを通じて調整され、チームメンバーが互いに直接通信します。](https://mintcdn.com/claude-code/nsvRFSDNfpSU5nT7/images/subagents-vs-agent-teams-light.png?fit=max\&auto=format\&n=nsvRFSDNfpSU5nT7\&q=85\&s=2f8db9b4f3705dd3ab931fbe2d96e42a)
 
-サブエージェントは結果をメインエージェントに報告します。エージェントチームでは、チームメンバーがタスクリストを共有し、作業を引き受け、互いに直接通信します。
+サブエージェントは結果をメインエージェントに報告します。エージェントチームでは、チームメイトが互いに直接通信します。
 
 | | サブエージェント | エージェントチーム |
@@ -92,5 +92,5 @@ Claude は時々、チームを作成する代わりに [サブエージェン
 アイドル状態のチームメイトの行は、いずれかのチームメイトまたはサブエージェントがまだ作業中の間、パネルに留まるため、選択してトランスクリプトを確認したり、さらに作業を割り当てたりできます。パネル内のすべてのエージェントがアイドル状態になると、アイドル行は 30 秒後に非表示になり、チームメイトの次のターンで再表示されます。チームメイトは非表示中も実行中で、引き続き指示を送ることができます。
 
-3 人を超えるチームメンバーが同時にアイドル状態の場合、最初の 3 行を超える行は、折りたたまれたチームメンバーをカウントする単一の行に折りたたまれます。例えば、5 人がアイドル状態の場合は `2 idle agents` のようになります。それを選択して Enter キーを押すと折りたたまれた行が展開され、Esc キーを押すと再び折りたたまれます。作業中のチームメンバー、失敗したチームメンバー、および表示中のチームメンバーは常に独自の行を保持します。
+3 人を超えるチームメイトが同時にアイドル状態の場合、最初の 3 行を超える行は 1 つの行に折りたたまれます。その行には折りたたまれたチームメイトの数が表示されます。例えば、5 人がアイドル状態の場合は `2 idle agents` のようになります。それを選択して Enter キーを押すと折りたたまれた行が展開され、Esc キーを押すと再び折りたたまれます。作業中のチームメイトと表示中のチームメイトは、それぞれ独自の行を保持します。
 
 各チームメンバーを独自の分割ペインに配置したい場合は、[表示モードを選択](#choose-a-display-mode)を参照してください。
@@ -205,5 +205,5 @@ Spawn an architect teammate to refactor the authentication module.
 
 * **In-process モード**：エージェントパネルで上下矢印キーを使用してチームメンバーを選択し、Enter キーを押してそのセッションを表示して、メッセージを入力してください。選択したチームメンバーで `x` を押してそれを停止してください。Ctrl+T を押してタスクリストを切り替えてください。
-* **分割ペインモード**：チームメンバーのペインをクリックして、セッションと直接対話してください。各チームメンバーは独自のターミナルの完全なビューを持っています。
+* **分割ペインモード**：チームメンバーのペインに切り替えて、セッションと直接対話してください。
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index c21b2d2..130c816 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -603,9 +603,6 @@ Claude が入った worktree でバックグラウンドセッションがコー
 * **コミットとプッシュ**: Claude は確認なしでコミットし、リポジトリにリモートがある場合はブランチをプッシュします。
 * **ドラフトプルリクエスト**: タスクが必要とする場合、Claude はプルリクエストを作成し、行に [`#N` ラベル](#pull-request-status) が表示されます。
-* **行わないこと**: `main` または `master` へのプッシュ、フォースプッシュ、マージ。
 * **ユーザーの git に関する指示が優先されます**: タスク、`CLAUDE.md`、または [メモリ](https://code.claude.com/docs/ja/memory.md) で、コミットやプッシュはユーザー自身が行うと指定されている場合、Claude は git 操作をユーザーに任せます。
 
-自身で分離したのではないチェックアウトを編集するセッションは、コミットやブランチの切り替えの前に引き続き確認を求めます。これは、分離が `"none"` に設定されている場合、worktree への移動が失敗した場合、または既存の worktree 内でセッションが開始された場合に適用されます。
-
 タスクの内容にかかわらず、Claude は何を行ったか、および作業がどこにあるか（パス、ブランチ、プルリクエスト、または回答そのもの）を示すレポートでジョブを終えます。
 
@@ -794,5 +791,10 @@ claude agents --settings ./ci-settings.json --add-dir ../shared-lib
 ### セッションを JSON として一覧表示
 
-`claude agents --json` はアクティブなセッションを JSON 配列として出力して終了します。すべてのライブセッションに加えて、プロセスが終了した場合でも引き続き動作またはブロックされているバックグラウンドセッションが含まれます。`--all` を追加して、完了したバックグラウンドセッションも含めます。`--cwd <path>` を追加して、そのディレクトリの下で開始されたセッションに一覧を制限します。
+`claude agents --json` は次のセッションを JSON 配列として出力して終了します。
+
+* プロセスが実行中のセッション。複数のマシンまたはコンテナ間で `~/.claude` を共有している場合、実行中のセッションが[含まれないことがあります](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)。
+* 実行中のプロセスがない、`working` または `blocked` 状態のバックグラウンドセッション。
+
+`--all` を追加すると完了したバックグラウンドセッションも含まれ、`--cwd <path>` を追加するとそのディレクトリの下で開始されたセッションに一覧が制限されます。
 
 各エントリは 1 つのセッションを説明します。
@@ -928,5 +930,5 @@ Claude はこの通知を確認して自動的に返信します。Claude の返
 これらのメッセージは、このマシン上の別の Claude Code プロセスが停止したセッションの保存された会話を開いているため、エージェントビューと `claude attach` がセッションを開かないことを意味します：
 
-* `Can't open — this session is running in another terminal`：`claude -p` の実行や、会話を再開したターミナルなど、別のプロセスが会話を開いています。そのターミナルで続行するか、そのプロセスを終了するか完了させてから、セッションを再度開いてください。
```

</details>

<details>
<summary>amazon-bedrock-ja.md</summary>

```diff
diff --git a/docs-ja/pages/amazon-bedrock-ja.md b/docs-ja/pages/amazon-bedrock-ja.md
index 7a06e45..9bc15b4 100644
--- a/docs-ja/pages/amazon-bedrock-ja.md
+++ b/docs-ja/pages/amazon-bedrock-ja.md
@@ -242,8 +242,10 @@ Claude Code で Amazon Bedrock を有効にする場合、以下の点に注意
 >
 > 複数のユーザーにデプロイする場合、特定のモデルバージョンをピンしてください。ピンしない場合、`sonnet` や `opus` などのモデルエイリアスは Claude Code の Amazon Bedrock 用の組み込みデフォルトに解決されます。これは最新リリースより遅れる可能性があり、アカウントでまだ利用できない場合があります。Claude Code はスタートアップ時にデフォルトが利用できない場合、[以前のモデルまたは下位層のモデルにフォールバック](#startup-model-checks)しますが、ピンすることでユーザーが新しいモデルに移行するタイミングを制御できます。
+>
+> Claude Opus 5.6 にはデータ保持の要件があります。デプロイする前に、[Amazon Bedrock でのデータ保持](#data-retention-on-amazon-bedrock)をお読みください。
 
-これらの環境変数を特定の Amazon Bedrock モデル ID に設定してください。
+モデルバージョンをピンするには、`ANTHROPIC_DEFAULT_*_MODEL` 環境変数を特定の Amazon Bedrock モデル ID に設定してください。
 
-`ANTHROPIC_DEFAULT_OPUS_MODEL` がない場合、Amazon Bedrock の `opus` エイリアスは Opus 5.5 に解決されます。`ANTHROPIC_DEFAULT_SONNET_MODEL` がない場合、`sonnet` エイリアスは Sonnet 4.5 に解決されます。[Mantle](#use-the-mantle-endpoint) のみを使用するセッションでは Sonnet 5 に解決されます。`ANTHROPIC_DEFAULT_HAIKU_MODEL` がない場合、`haiku` エイリアスは Haiku 4.5 に解決されます。v2.1.293 以降の Invoke API で Haiku 5.5 を使用するには、その [Anthropic モデル ID](#map-each-model-version-to-an-inference-profile) を渡します: `claude --model claude-haiku-5-5`。
+Amazon Bedrock での各エイリアスのデフォルトバージョンについては、[モデルエイリアス](https://code.claude.com/docs/ja/model-config.md#model-aliases)を参照してください。v2.1.293 以降の Invoke API で Haiku 5.5 を使用するには、その [Anthropic モデル ID](#map-each-model-version-to-an-inference-profile) を渡します: `claude --model claude-haiku-5-5`。
 
 この例では各エイリアスを特定のバージョンにピンしています。
@@ -262,16 +264,18 @@ export ANTHROPIC_DEFAULT_HAIKU_MODEL='us.anthropic.claude-haiku-4-5-20251001-v1:
 | :- | :- |
 | `ANTHROPIC_DEFAULT_OPUS_MODEL='us.anthropic.claude-opus-4-8'` | `us.anthropic.claude-opus-4-8`、ピンした正確な ID |
-| `ANTHROPIC_BEDROCK_REGION_PREFIX=eu` | `eu.anthropic.claude-opus-5-5`、優先プレフィックス付きの組み込みデフォルト |
+| `ANTHROPIC_BEDROCK_REGION_PREFIX=global` | `global.anthropic.claude-opus-5-6`、優先プレフィックス付きの組み込みデフォルト |
 
 現在および従来のモデル ID については、[Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) を参照してください。ピン環境変数の完全なリストについては、[モデル設定](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments) を参照してください。
 
+ピンした後は、[`/model` ピッカーから古いバージョンを非表示にする](https://code.claude.com/docs/ja/model-config#model-picker-with-a-pinned-model)こともできます。
+
 ピン変数が設定されていない場合、Claude Code はこれらのデフォルトモデルを使用します。
 
 | モデルタイプ | デフォルトモデル |
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-21</summary>

**変更ファイル:**

```
 docs-ja/pages/best-practices-ja.md                 | 61 +++++++++++-----------
 docs-ja/pages/chrome-ja.md                         |  2 +-
 docs-ja/pages/claude-directory-ja.md               |  4 +-
 docs-ja/pages/claude-projects-ja.md                | 17 ++++--
 docs-ja/pages/context-window-ja.md                 |  2 +-
 docs-ja/pages/errors-ja.md                         |  2 +-
 docs-ja/pages/glossary-ja.md                       |  2 +-
 docs-ja/pages/headless-ja.md                       | 23 +++++++-
 docs-ja/pages/hooks-ja.md                          | 34 ++++++++++++
 docs-ja/pages/large-codebases-ja.md                |  2 +-
 docs-ja/pages/mcp-ja.md                            |  2 +-
 docs-ja/pages/memory-ja.md                         |  4 +-
 docs-ja/pages/model-config-ja.md                   | 18 ++++++-
 docs-ja/pages/plugin-evals-ja.md                   | 44 +++++++++++-----
 docs-ja/pages/remote-control-ja.md                 | 15 ++----
 .../self-hosted-environments-configuration-ja.md   | 19 +++++++
 .../pages/self-hosted-environments-reference-ja.md |  1 +
 docs-ja/pages/troubleshoot-install-ja.md           | 20 ++++++-
 18 files changed, 202 insertions(+), 70 deletions(-)
```

<details>
<summary>best-practices-ja.md</summary>

```diff
diff --git a/docs-ja/pages/best-practices-ja.md b/docs-ja/pages/best-practices-ja.md
index f7d4898..3b89cf4 100644
--- a/docs-ja/pages/best-practices-ja.md
+++ b/docs-ja/pages/best-practices-ja.md
@@ -20,5 +20,5 @@ Claude Code は、ほとんどの場合、新しいセッションで最初に
 
 * 各コマンドを逐一承認しなくても実行できるよう、新しいターミナルおよび VS Code セッションは [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)で開始します。
-* 独立した作業を並列で進めながらメインの会話を集中した状態に保つため、Claude はサブエージェントに委譲し、必要なときだけ確認を求めます。
+* 独立した作業を並列で進めながらメインの会話を集中した状態に保つため、Claude は[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)に委譲できます。
 * ユーザーが管理しなくても長いセッションを続けられるよう、コンテキストウィンドウがいっぱいになる前に、会話が自動でコンテキスト圧縮されます。
 
@@ -54,5 +54,5 @@ Claude Code に与える指示は、すべて次のいずれかです：
 Claude Code のほとんどの機能には、両方の形式があります：
 
-| | 非決定論的（Claude が判断） | 決定論的（Claude Code が強制） |
+| | 非決定論的（Claude が判断） | 決定論的（ユーザーが設定） |
 | :- | :- | :- |
 | 何をするか | プロンプト、`CLAUDE.md`、Claude が自ら使うスキル | フック、およびユーザーだけが開始できるスキル |
@@ -64,5 +64,5 @@ Claude Code のほとんどの機能には、両方の形式があります：
 ほとんどの場合、判断は Claude に任せるのが望ましいです。ほぼすべてのガイドラインには例外があり、現在のモデルは目の前のコードを読み、ガイドラインが状況に合うかどうかを判断するのが得意です。実際のコードを目の前にしている Claude のほうが、事前に書いたルールよりもうまく判断できることが多いのです。
 
-決定論的な方式は、モデルの判断にかかわらず、特定のことが*必ず*起きる（あるいは決して起きない）ようにしたい場合のためのものです。大げさなものである必要はありません。本番デプロイや他人の作業を上書きする force push のような重大なことは、auto モードがすでに[ブロックしています](https://code.claude.com/docs/ja/permission-modes.md#what-the-classifier-blocks-by-default)。通常は*自分の*プロジェクト固有のことで、いくらでもニッチなもので構いません：
+決定論的な方式は、Claude の判断に委ねたくないルールのためのものです。大げさなものである必要はありません。本番デプロイや他人の作業を上書きする force push のような重大なことは、auto モードがすでに[ブロックしています](https://code.claude.com/docs/ja/permission-modes.md#what-the-classifier-blocks-by-default)。通常は*自分の*プロジェクト固有のことで、いくらでもニッチなもので構いません：
 
 * `src/gen/` にある生成されたクライアントは決して編集しない
@@ -164,7 +164,7 @@ Claude Code は [`CLAUDE.md`](https://code.claude.com/docs/ja/memory) をすべ
 ```
 
-セッション内で [`/context all`](https://code.claude.com/docs/ja/commands#all-commands) を実行すると、Claude がファイルを読み込んだことを確認できます。
+ファイルが読み込まれたことを確認するには、[Remote Control](https://code.claude.com/docs/ja/remote-control.md#check-connection-status) をオフにした状態で、新しいセッションで [`/context all`](https://code.claude.com/docs/ja/commands#all-commands) を実行します。**Memory files** の一覧に `CLAUDE.md` があるか確認してください。
```

</details>

<details>
<summary>chrome-ja.md</summary>

```diff
diff --git a/docs-ja/pages/chrome-ja.md b/docs-ja/pages/chrome-ja.md
index eb5b255..e2bbad3 100644
--- a/docs-ja/pages/chrome-ja.md
+++ b/docs-ja/pages/chrome-ja.md
@@ -140,5 +140,5 @@ VS Code セッションでは、ブラウザアクションの前に Claude Code
 
 * **Manual モードと Accept edits モード**: [Enabled by default](#enable-chrome-by-default) がオンになっているために開始時にブラウザに接続したセッションでは、Claude Code は[許可していないサイト](#manage-site-permissions)でのほとんどのブラウザアクションの前に確認します。
-* **[Auto](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) モードと [Bypass permissions](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode) モード**: Claude Code はほとんどのブラウザアクションの前に確認しません。Bypass permissions モードでは、auto モードをサポートしていないモデルを使用している場合など、そのセッションで auto モードが利用できない場合には、引き続き確認することがあります。
+* **[Auto](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) モードと [Bypass permissions](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode) モード**: Claude Code はほとんどのブラウザアクションを確認せずに実行できます。
 
 ### plan モードでのブラウザツール
```

</details>

<details>
<summary>claude-directory-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-directory-ja.md b/docs-ja/pages/claude-directory-ja.md
index 8f793bc..bc76085 100644
--- a/docs-ja/pages/claude-directory-ja.md
+++ b/docs-ja/pages/claude-directory-ja.md
@@ -61,5 +61,5 @@ Claude Code が直接適用する設定です。権限は Claude が使用でき
 **`.claude/rules/`**
 
-**When it loads**: `paths:` フロントマターのないルールはセッション開始時に読み込まれます。`paths:` のあるルールは、Claude が一致するファイルを読み取り、書き込み、または編集するときに読み込まれます
+**When it loads**: `paths:` フロントマターのないルールはセッション開始時に読み込まれます。`paths:` のあるルールは、一致するファイルに対して[必要に応じて](https://code.claude.com/docs/ja/memory.md#path-specific-rules)読み込まれます
 
 トピックごとのファイルに分割されたプロジェクトの指示です。CLAUDE.md と同様に、ルールは Claude Code が強制しないガイダンスです。強制される動作には[フック](https://code.claude.com/docs/ja/hooks.md)または[権限](https://code.claude.com/docs/ja/permissions.md)を使用します。
@@ -163,5 +163,5 @@ Claude がセッションをまたいで保存するメモである[自動メモ
 **`~/.claude/rules/`**
 
-**When it loads**: `paths:` フロントマターのないルールはセッション開始時に読み込まれます。`paths:` のあるルールは、Claude が一致するファイルを読み取り、書き込み、または編集するときに読み込まれます
+**When it loads**: `paths:` フロントマターのないルールはセッション開始時に読み込まれます。`paths:` のあるルールは、一致するファイルに対して[必要に応じて](https://code.claude.com/docs/ja/memory.md#path-specific-rules)読み込まれます
 
 プロジェクトの [`.claude/rules/`](#ce-rules) と同じ形式で、このマシン上のすべてのプロジェクトに適用されます。個人的なコードスタイルやコミットメッセージの形式など、すべての作業で適用したい規約に使用します。
```

</details>

<details>
<summary>claude-projects-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-projects-ja.md b/docs-ja/pages/claude-projects-ja.md
index 10b6221..9256bad 100644
--- a/docs-ja/pages/claude-projects-ja.md
+++ b/docs-ja/pages/claude-projects-ja.md
@@ -151,5 +151,5 @@ Team プランと Enterprise プランでは、セッションのサイドバー
 セッションのサイドバーメニューに **Continue in project** オプションが表示されない場合は、[プロジェクトをゼロから開始する](#start-a-new-project-from-scratch)か、既存のプロジェクトを開きます。そのうえで、プロジェクトの会話でセッションの作業内容を説明するか、セッションのブランチをプッシュしてそのリポジトリをプロジェクトに追加し、Claude にブランチ名を伝えます。
 
-自分のマシン上のセッションについても、次のいずれかに該当する場合は同じ操作を行ってください。
+自分のマシン上のセッションについても、**Move to project** オプションが表示されず、次のいずれかに該当する場合は同じ操作を行ってください。
 
 * アカウントで [**Require trusted devices**](https://code.claude.com/docs/ja/remote-control.md#trusted-devices) 設定がオンになっている。
@@ -167,8 +167,18 @@ claude.ai のチャットまたはクラウドセッションをプロジェク
 * **クラウドセッション**：スレッドにはセッションのメッセージが含まれますが、添付ファイルは含まれません。元のセッションは[アーカイブされたセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md#find-an-archived-session)にあり、削除またはアーカイブ解除ができます。
 
-プロジェクトを削除するか、スレッドのメニューで **Delete thread** を選択すると、アーカイブされた元のものも通常は削除されます。まだアーカイブに残っている場合は、そこで削除してください。元のものだけを削除した場合、スレッドとそのファイルはプロジェクトに残ります。
+プロジェクトを削除するか、スレッドのメニューで **Delete thread** を選択すると、アーカイブされたチャットまたはクラウドセッションも通常は削除されます。まだアーカイブに残っている場合は、そこで削除してください。元のものだけを削除した場合、スレッドとそのファイルはプロジェクトに残ります。
 
 スレッドを削除しても、プロジェクトの会話と他のスレッドは、Claude がすでにそのスレッドから読み取った内容を保持します。
 
+#### デスクトップアプリからローカルセッションを移動する
+
+ローカルセッションをスレッドとしてプロジェクトに移動するには、デスクトップアプリでセッションのメニューを使用します。セッションに worktree がある場合は、まず[セッションがアーカイブされたときにコミットされていない変更を保持する](https://code.claude.com/docs/ja/desktop.md#keep-uncommitted-changes-when-a-session-is-archived)を参照してください。そのうえでメニューを開き、メニュー内または **Move** サブメニュー内に **Move to project** オプションが表示される場合は、それを選択します。
+
+ローカルセッションを移動すると、アプリはその一部をコピーし、元のセッションをアーカイブします。
+
+* **移動されるもの**：貼り付けた内容を含むユーザーのメッセージ、Claude の返信、およびセッションのタイトル、フォルダパス、リモートホスト、ツール名などの詳細。添付したファイルも移動できますが、セッションのフォルダ内のコードファイルとテキストファイルは除きます。また、アプリはメニューを開いたときとセッションを移動したときに、リポジトリのアドレスとリモートホスト名（ある場合）を Anthropic に送信します。
+* **移動されないもの**：ツールの出力と、フォルダ内のコードファイルおよびテキストファイル。コードを持ち込むには、セッションを移動する前に[ブランチをプッシュしてリポジトリを追加](#bring-work-into-a-project-yourself)してください。移動後、Claude にブランチ名を伝えます。
+* **元のセッション**：アプリはこれをアーカイブしますが、一部を移動できなかった場合は開いたままにすることがあります。スレッドやプロジェクトを削除しても、元のセッションは削除されません。
+
 ### GitHub アクセスをセットアップする
```

</details>

<details>
<summary>context-window-ja.md</summary>

```diff
diff --git a/docs-ja/pages/context-window-ja.md b/docs-ja/pages/context-window-ja.md
index e69252e..78de23c 100644
--- a/docs-ja/pages/context-window-ja.md
+++ b/docs-ja/pages/context-window-ja.md
@@ -85,5 +85,5 @@ Claude Code のコンテキストウィンドウには、セッションにつ
 圧縮後に `Referenced file` ラベルとファイル名が表示された場合、Claude はそのファイルのパスのみを保持しています。
 
-パススコープ付きルールとネストされた CLAUDE.md ファイルは、Claude がそのトリガーファイルを読み込む、書き込む、または編集するときにメッセージ履歴に読み込まれるため、圧縮によって他のすべてのものと一緒にまとめられて消えます。ルールを圧縮後も保持する必要がある場合は、`paths:` フロントマターを削除するか、プロジェクトルート CLAUDE.md に移動してください。
+[パススコープ付きルール](https://code.claude.com/docs/ja/memory.md#path-specific-rules)とネストされた CLAUDE.md ファイルは必要に応じて会話履歴に読み込まれるため、圧縮によって他のすべてのものと一緒にまとめられて消えることがあります。ルールを圧縮後も保持するには、`paths:` フロントマターなしでプロジェクトルートの `.claude/rules/` に配置するか、プロジェクトルート CLAUDE.md に移動してください。
 
 スキル本体は圧縮後に再度追加されますが、大きなスキルはスキルあたりの上限に収まるようにトリミングされ、合計予算を超えると最も古い呼び出されたスキルがドロップされます。トリミングはファイルの開始部分を保持するため、`SKILL.md` の上部に最も重要な指示を配置してください。
```

</details>

<details>
<summary>errors-ja.md</summary>

```diff
diff --git a/docs-ja/pages/errors-ja.md b/docs-ja/pages/errors-ja.md
index 8a4246c..d0491bc 100644
--- a/docs-ja/pages/errors-ja.md
+++ b/docs-ja/pages/errors-ja.md
@@ -1171,5 +1171,5 @@ Claude デスクトップアプリが実行するセッションでは、ヒン
 以下の手順は、明示的に `[1m]` モデルを選択した場合に適用されます。
 
-* `/model` を実行し、`[1m]` サフィックスのないバリアントを選択して標準のコンテキストウィンドウに戻します
+* `/model` を実行し、`[1m]` サフィックスのないモデルを選択してエラーを解消します
 * メッセージに `/usage-credits` が示されている場合は、それを実行して、Pro、Max、Ultra では 100 万バリアントの従量課金をオンにし、Team と Enterprise では管理者に使用クレジットを要求します。使用クレジットがオンになったら、メッセージの指示に従って Claude Code を再起動するか、新しいセッションを開始します。それまでは、セッションは標準のコンテキスト制限のままです。
 * `/model` の後もエラーが続く場合は、100 万モデルの ID が別の場所で設定されている可能性があります。優先順位順に確認すべき設定場所については、[モデルの設定](https://code.claude.com/docs/ja/model-config.md#setting-your-model)を参照してください。
```

</details>

<details>
<summary>glossary-ja.md</summary>

```diff
diff --git a/docs-ja/pages/glossary-ja.md b/docs-ja/pages/glossary-ja.md
index f491fed..2f7d1f1 100644
--- a/docs-ja/pages/glossary-ja.md
+++ b/docs-ja/pages/glossary-ja.md
@@ -338,5 +338,5 @@ Claude が 1 つの継続中の会話から、関連する一連の作業を調
 ### Rules
 
-`.claude/rules/` 内のモジュール化された指示ファイルで、CLAUDE.md と一緒にロードされます。ルールは YAML フロントマターの `paths:` でパススコープを設定できます。これにより、Claude が一致するファイルを読み取る、書き込む、または編集するときにのみロードされ、関連するまではコンテキストを軽量に保てます。
+`.claude/rules/` 内のモジュール化された指示ファイルで、CLAUDE.md と一緒にロードされます。ルールは YAML フロントマターの `paths:` でパススコープを設定できます。これにより、一致するファイルに対してのみ[オンデマンド](https://code.claude.com/docs/ja/memory.md#path-specific-rules)でロードされるようになり、コンテキストを軽量に保てます。
 
 詳細情報: [`.claude/rules/` でルールを整理する](https://code.claude.com/docs/ja/memory#organize-rules-with-claude/rules/)
```

</details>

<details>
<summary>headless-ja.md</summary>

```diff
diff --git a/docs-ja/pages/headless-ja.md b/docs-ja/pages/headless-ja.md
index 50ddb2f..560ee47 100644
--- a/docs-ja/pages/headless-ja.md
+++ b/docs-ja/pages/headless-ja.md
@@ -103,5 +103,24 @@ stderr がターミナルで、実行が 5 秒間待機した場合、Claude Cod
 * **予算の上限**: [`--max-budget-usd`](https://code.claude.com/docs/ja/cli-reference#cli-flags) の上限を設定し、実行がその上限に達した場合、Claude Code は待機せずに残りのバックグラウンド作業を停止します。
 
-バックグラウンド作業によって別のターンが開始された場合、デフォルトの `text` 出力では各ターンの結果が出力され、`json` 出力では最後のターンの結果が出力されます。v2.1.295 より前は、`text` 出力でも最後のターンの結果のみが出力されていました。
+#### バックグラウンド作業が別のターンを開始したときに回答を読み取る
+
+バックグラウンド作業によって別のターンが開始された場合、`json` 出力の `result` フィールドには最後のターンのテキストのみが含まれます。Claude Code v2.1.353 以降では、`earlier_results` 配列に、それより前のターンでの Claude の回答が文字列として古い順に列挙されます。Claude Code がこの配列を含めるのは、Claude がそれより前のターンで回答した場合のみです。
+
+このコマンドは [jq](https://jqlang.org/) を使用して、それより前の回答を出力し、続いて最後のターンのテキストを出力します。
+
+```bash theme={null}
+claude -p "Run the test suite in the background and report the result" \
+  --allowedTools "Bash" \
+  --output-format json \
+  | jq -r '.earlier_results[]?, .result'
+```
+
+デフォルトの `text` 出力では、Claude Code は各ターンの結果を出力します。v2.1.295 より前は、最後のターンの結果のみを出力していました。
+
+#### `claude -p` がサブエージェントの待機を停止したかどうかを確認する
+
+`claude -p` の実行がコード 0 で終了したものの、その回答にバックグラウンドサブエージェントの作業が含まれていない場合は、stderr に `Background tasks still running` で始まる行がないか確認してください。この行は、Claude Code が [バックグラウンド作業の待機に関する 10 分の上限](#background-tasks-at-exit) に達し、その行に示された作業を停止したことを意味します。
+
+実行をより長く待機させるには、環境変数 [`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`](https://code.claude.com/docs/ja/env-vars) の値を引き上げます。例えば 30 分にする場合は `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=1800000 claude -p "<prompt>"` とします。
 
 #### 長時間実行されるサブエージェントのコマンドにより多くの時間を与える
```

</details>

<details>
<summary>hooks-ja.md</summary>

```diff
diff --git a/docs-ja/pages/hooks-ja.md b/docs-ja/pages/hooks-ja.md
index c6796df..f1c8ae7 100644
--- a/docs-ja/pages/hooks-ja.md
+++ b/docs-ja/pages/hooks-ja.md
@@ -2242,4 +2242,38 @@ a hook changed this call's input after auto mode reviewed it
 5. フックが `updatedInput` に回答を含めて `permissionDecision: "allow"` を返します。ツールが実行され、Claude が続行します。
 
+フックが [Agent SDK コールバックフック](https://code.claude.com/docs/ja/agent-sdk/hooks.md) である場合に保留されたツール呼び出しを再開するには、セッション ID を指定し、新しいプロンプトは指定せずに `query()` を呼び出します。TypeScript SDK v0.3.339 以降、または Python SDK v0.2.191 以降が必要です。
+
+この例では、最初に渡したものと同じフックと [`canUseTool` コールバック](https://code.claude.com/docs/ja/agent-sdk/user-input) を使用してセッションを再開します。
+
+```python Python theme={null}
+from claude_agent_sdk import ClaudeAgentOptions, query
+
+
+async def no_prompt():
+    return
+    yield  # この関数を非同期ジェネレーターにします
+
+
+async def resume_deferred_call(session_id, hooks, can_use_tool):
+    options = ClaudeAgentOptions(
+        resume=session_id, hooks=hooks, can_use_tool=can_use_tool
+    )
+    async for message in query(prompt=no_prompt(), options=options):
+        print(message)
+```
+
+```typescript TypeScript theme={null}
+import { query } from "@anthropic-ai/claude-agent-sdk";
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-20</summary>

**変更ファイル:**

```
 docs-ja/pages/advisor-ja.md                        | 15 +++++++++++---
 docs-ja/pages/approvals-classifiers-ja.md          |  7 ++++---
 docs-ja/pages/auto-mode-classifier-billing-ja.md   |  3 ++-
 docs-ja/pages/claude-projects-ja.md                |  6 +-----
 docs-ja/pages/claude-security-ja.md                | 20 +++++++++++++++++--
 docs-ja/pages/cli-reference-ja.md                  |  4 ++--
 docs-ja/pages/code-review-customize-ja.md          |  5 ++++-
 docs-ja/pages/commands-ja.md                       |  2 +-
 docs-ja/pages/desktop-ssh-admin-ja.md              |  2 +-
 docs-ja/pages/desktop-ssh-ja.md                    |  2 +-
 docs-ja/pages/env-vars-ja.md                       | 21 ++++++++++----------
 docs-ja/pages/errors-ja.md                         |  5 +++--
 docs-ja/pages/feature-availability-ja.md           |  2 +-
 docs-ja/pages/glossary-ja.md                       |  2 +-
 docs-ja/pages/google-vertex-ai-ja.md               |  5 +++--
 docs-ja/pages/mcp-ja.md                            |  6 ++----
 docs-ja/pages/model-config-ja.md                   |  2 --
 docs-ja/pages/permission-modes-ja.md               | 23 +++++++++++++++++++---
 docs-ja/pages/permissions-ja.md                    |  6 +++---
 docs-ja/pages/pr-steward-setup-ja.md               | 16 ++++++++-------
 .../self-hosted-agent-proxy-credentials-ja.md      | 10 +++++-----
 docs-ja/pages/self-hosted-agent-proxy-deploy-ja.md | 10 +++++-----
 docs-ja/pages/self-hosted-agent-proxy-ja.md        |  5 +++--
 .../pages/self-hosted-agent-proxy-reference-ja.md  |  2 +-
 docs-ja/pages/self-hosted-agent-proxy-setup-ja.md  | 21 +++++++++++++-------
 .../self-hosted-agent-proxy-troubleshooting-ja.md  |  3 ++-
 .../pages/self-hosted-environments-deploy-ja.md    | 14 ++++++-------
 docs-ja/pages/server-managed-settings-ja.md        |  2 +-
 docs-ja/pages/settings-reference-ja.md             | 18 ++++++++---------
 docs-ja/pages/terminal-config-ja.md                |  2 +-
 30 files changed, 147 insertions(+), 94 deletions(-)
```

<details>
<summary>advisor-ja.md</summary>

```diff
diff --git a/docs-ja/pages/advisor-ja.md b/docs-ja/pages/advisor-ja.md
index ca9b47a..62f8fd1 100644
--- a/docs-ja/pages/advisor-ja.md
+++ b/docs-ja/pages/advisor-ja.md
@@ -17,8 +17,17 @@ agent:
 > [!NOTE]
 >
-> advisor ツールは実験的機能であり、Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、または [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md) が必要です。Claude Platform on AWS または Claude Models on Google Cloud (Anthropic managed) では、Claude Code v2.1.300 以降が必要です。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry では利用できません。動作、価格設定、および利用可能性は変更される可能性があります。
+> advisor ツールは非推奨であり、Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、または [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md) が必要です。Claude Platform on AWS または Claude Models on Google Cloud (Anthropic managed) では、Claude Code v2.1.300 以降が必要です。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry では利用できません。動作、価格設定、および利用可能性は変更される可能性があります。
 
 advisor ツールを使用すると、Claude はタスク中の重要な瞬間（アプローチをコミットする前、繰り返し発生するエラーで行き詰まった場合、またはタスク完了を宣言する前など）に、通常はより強力な 2 番目のモデルに相談できます。advisor は、すべてのツール呼び出しと結果を含む完全な会話を受け取り、Claude が続行する前に適用するガイダンスを返します。
 
+> [!WARNING]
+>
+> Claude Code の advisor は非推奨であり、以下の日付でオフになります。
+>
+> * **Claude サブスクリプションおよび Anthropic Console アカウント**: 2027 年 1 月 5 日 UTC。AWS Marketplace 経由で請求される Enterprise 組織の場合は 2027 年 1 月 20 日 UTC
+> * **Claude Platform on AWS および Claude Models on Google Cloud (Anthropic managed)**: Claude Code v2.1.353 以降では 2027 年 1 月 20 日 UTC。それより前のバージョンで advisor の使用を停止するには、[自分でオフにしてください](#turn-the-advisor-off)。
+>
+> Claude Code は advisor なしで動作するように最適化されているため、代わりに [`/model`](https://code.claude.com/docs/ja/model-config#setting-your-model) で単一の強力なモデルを選択することをお勧めします。オフになった後も advisor を使い続けるには、[`CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR`](https://code.claude.com/docs/ja/env-vars#variables) 環境変数を `1` に設定してから、Claude Code を再起動してください。この変数には Claude Code v2.1.353 以降が必要です。
+
 advisor は Anthropic インフラストラクチャ上でサーバー側で実行され、[サーバーツール](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)として、サブスクリプションと API 課金の両方のアカウントで利用できます。どのモデルが advisor として機能するかを選択し、Claude がそれをいつ呼び出すかを決定します。
 
@@ -39,5 +48,5 @@ advisor モデルは 3 つの方法で設定できます。
 * **`--advisor` フラグ**：起動時に単一セッションの advisor を設定します
 
-これらのいずれかが advisor を有効にするのは、メインモデルが[それをサポートしている](#choose-an-advisor-model)セッションです。セッションが開始されると、Claude Code は `Advisor Tool (experimental) is on and may use more tokens · /advisor` 通知を表示します。advisor の使用を停止するには、[advisor をオフにする](#turn-the-advisor-off)を参照してください。
+advisor を使用するには、[それをサポートしている](#choose-an-advisor-model)メインモデルが必要です。advisor の使用を停止するには、[advisor をオフにする](#turn-the-advisor-off)を参照してください。
 
 一部のプランでは、Fable を advisor として使用する場合、[Fable の使用を使用クレジットに請求することへの同意](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits)も必要です。その同意を与える前に何が起こるかについては、[Fable advisor と使用クレジット](#fable-advisor-and-usage-credits)を参照してください。
```

</details>

<details>
<summary>approvals-classifiers-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-classifiers-ja.md b/docs-ja/pages/approvals-classifiers-ja.md
index cc03d43..c4e08f1 100644
--- a/docs-ja/pages/approvals-classifiers-ja.md
+++ b/docs-ja/pages/approvals-classifiers-ja.md
@@ -210,8 +210,7 @@ rules:
 | `reviewers` | レビュアーを追加し、自身が追加したレビュアーを削除する | レビュアー 8 人 |
 
-Approvals は、observe モードや一部のプルリクエストでは、実行の `tools` の一部を制限します。
+記載したツールは、[フォークや外部コントリビューターからのプルリクエスト](https://code.claude.com/docs/ja/approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors)でも機能します。プルリクエストの作成者は、実行がそれらのツールをどのように使うかを誘導するテキストを書くことができます。
 
-* **observe モードの場合**: 実行は `tools` のうち `findings` と `code` のみを保持します。Approvals は自身のコメントに指摘を一覧表示でき、新しいレビュースレッドは開きません。これは、ポリシーファイル、または分類器を指定し変更されたファイルに一致するすべてのルールが [`mode: observe`](https://code.claude.com/docs/ja/approvals-policy#rule-keys) を指定している間適用されます。
-* **一部のプルリクエストの場合**: 実行はコメント、ラベル、レビュースレッド、GitHub のレビューリクエストを追加しません。例としては、フォークからのプルリクエストや、作成者に書き込み権限がないプルリクエストがあります
+observe モードでは、実行は `tools` のうち `findings` と `code` のみを保持します。Approvals は、新しいレビュースレッドの代わりに、判定を説明するコメントの中に新しい指摘を一覧表示できます。これは、ポリシーファイル、または分類器を指定し変更されたファイルに一致するすべてのルールが [`mode: observe`](https://code.claude.com/docs/ja/approvals-policy#rule-keys) を指定している間適用されます。
 
 #### `labels`
@@ -219,4 +218,6 @@ Approvals は、observe モードや一部のプルリクエストでは、実
 ラベルによってマージ、デプロイ、ワークフローが制御されている場合は、`labels` を付与しないでください。実行が追加するラベルはプルリクエスト上の実際のラベルであり、ラベルを読み取るものはすべてそれに基づいて動作する可能性があります。
 
+たとえば、メンテナーが[フォークのコミットを信頼できるものと認める](https://code.claude.com/docs/ja/approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors)と、プルリクエストのテキストによって実行が誘導され、シークレットを使ってワークフローを開始する `safe-to-test` ラベルが追加される可能性があります。
+
 #### `reviewers`
 
```

</details>

<details>
<summary>auto-mode-classifier-billing-ja.md</summary>

```diff
diff --git a/docs-ja/pages/auto-mode-classifier-billing-ja.md b/docs-ja/pages/auto-mode-classifier-billing-ja.md
index b2a0e14..1508019 100644
--- a/docs-ja/pages/auto-mode-classifier-billing-ja.md
+++ b/docs-ja/pages/auto-mode-classifier-billing-ja.md
@@ -66,5 +66,5 @@ v2.1.337 以降では、次の手順でプロンプトや拒否を止めます
 ### Claude Code 独自の分類器リクエストが終了する時期
 
-2027 年 2 月 16 日 18:00 UTC 以降、`CLAUDE_CODE_AUTO_MODE_SERVER=0` を設定している場合、Claude Code v2.1.345 以降は独自の分類器リクエストを送信しなくなります。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)以外では、同日以降 Claude Code は `0` も無視し、チェックが必要な各アクションのチェックをサーバーに求めます。ほとんどのアクションでこれらのチェックを避けるには、[Manual モードまたは Accept edits モード](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を使用してください。
+2027年2月16日 18:00 UTC 以降、`CLAUDE_CODE_AUTO_MODE_SERVER=0` を設定している場合、Claude Code v2.1.345 以降は、どのプロバイダーでも独自の分類器リクエストを送信しなくなります。また、同日以降、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)以外では、Claude Code はこの `0` を無視し、チェックが必要な各アクションのチェックをサーバーに依頼します。ほとんどのアクションでこれらのチェックを回避するには、[Manual モードまたは Accept edits モード](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を使用してください。
 
 Anthropic API を直接または `ANTHROPIC_BASE_URL` 経由で使用している場合も、2027 年 2 月 16 日以降は `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定していてもサーバーのチェックはオンのままになります。ゲートウェイの背後では、`CLAUDE_CODE_AUTO_MODE_SERVER` の設定値にかかわらず、すでに[承認プロンプト](#stop-approval-prompts-behind-a-gateway)または拒否が Claude Code 独自の分類器リクエストに代わる場合があります。
@@ -84,4 +84,5 @@ auto モードのチェックを維持するには、2027 年 2 月 16 日より
 * Anthropic が[サポートしていない](https://code.claude.com/docs/ja/llm-gateway) Claude 以外のモデルを使用するセッション
 * [チェックに必要なもの](#make-the-session-eligible)を転送しないゲートウェイの背後にあるセッション
+* [チェックがまだ提供されていないリージョン](#why-the-notice-appears)のセッション
 
 auto モードがチェックするアクションには、何かを変更するシェルコマンドが含まれます。読み取り専用のアクションと作業ディレクトリ内のほとんどのファイル編集は、[保護されたパス](https://code.claude.com/docs/ja/permission-modes.md#protected-paths)を除き、引き続き確認なしで実行されます。
```

</details>

<details>
<summary>claude-projects-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-projects-ja.md b/docs-ja/pages/claude-projects-ja.md
index 44ccdee..10b6221 100644
--- a/docs-ja/pages/claude-projects-ja.md
+++ b/docs-ja/pages/claude-projects-ja.md
@@ -456,5 +456,5 @@ This project holds p95 latency for the payments API under 200 ms: profiling, que
 ## 組織で Projects をオンにする
 
-Team または Enterprise の組織で Projects をオンにするには、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が 3 つの設定を次の順序でオンにする必要があります：**Cloud sessions**、**Chat and Cowork unified**、**Project coordinator**。Projects を使用できない組織もあるため、始める前に[組織とシートの要件](#organization-and-seat-requirements)を確認してください。
+Team または Enterprise の組織で Projects をオンにするには、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が 3 つの設定を次の順序でオンにする必要があります：**Cloud sessions**、**Chat and Cowork unified**、**Project coordinator**。Team プランでは、**Project coordinator** 設定がデフォルトでオンになっている場合があり、[オフにする](#turn-projects-off)こともできます。Projects を使用できない組織もあるため、始める前に[組織とシートの要件](#organization-and-seat-requirements)を確認してください。
 
 **1. Cloud sessions をオンにする**
@@ -522,8 +522,4 @@ Projects をオフにするには、[**Organization settings > Projects**](https
 * **自分のコンピューター上のスレッド**：フォルダーの接続に使用した方の[デスクトップアプリまたは `claude remote-control` を終了](#run-a-thread-on-your-own-computer)します。
 
-#### Team プランで Projects をオフのままにする
-
-**Project coordinator** トグルの下に、チームで Projects がオンになるという通知が表示されている場合は、通知の下にある **Keep disabled** を選択すると、オフのままにできます。
-
 ## 使用状況とコスト
 
```

</details>

<details>
<summary>claude-security-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-security-ja.md b/docs-ja/pages/claude-security-ja.md
index 2fb2632..d226087 100644
--- a/docs-ja/pages/claude-security-ja.md
+++ b/docs-ja/pages/claude-security-ja.md
@@ -285,5 +285,5 @@ Claude が草案を表示したら、次の手順を行います。
 ## シェルからスキャンする
 
-`claude-security` コマンドは、実行したフォルダをスキャンし、[同じレポート](#read-the-scan-results)をそのフォルダに書き込みます。スキャンは[プラグインのサンドボックス](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-security/README.md#running-in-a-sandbox)内で実行されます。Claude Code のログイン情報、またはプロバイダーの環境変数を使用してサインインします。
+`claude-security` コマンドは、実行したフォルダをスキャンし、[スキャンレポート](#read-the-scan-results)をそのフォルダに書き込みます。スキャンは[プラグインのサンドボックス](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-security/README.md#running-in-a-sandbox)内で実行されます。
 
 サンドボックスは Linux でのみ動作します。
@@ -297,4 +297,9 @@ Claude が草案を表示したら、次の手順を行います。
 > このコマンドはリポジトリの `.claude/` の設定やフックを読み込まないため、そこにある拒否ルールは適用されません。サンドボックス内では、組織の[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md#security-considerations)も適用されません。`--no-sandbox` を追加した場合、スキャンはユーザーのアクセス権限で [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)で実行されます。プラグインの[信頼モデル](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-security/SECURITY.md#trust-model)を参照してください。
 
+サンドボックスが使用しているサインイン方法をサポートしているか確認してください。
+
+* **サンドボックスで動作するもの**：Claude Code のログイン、アクティブな `gcloud` アカウント、または環境変数に設定したプロバイダーのアクセスキー、API キー、トークン
+* **Linux では代わりに[セッション内でスキャン](#scan-and-fix-your-codebase)するもの**：AWS プロファイル、AWS SSO、`az login`、Application Default Credentials など、その他のクラウドプロバイダーのサインイン
+
 このコマンドはプラグインに含まれています。`PATH` に追加するには、Claude Code で `/claude-security:install-cli` と入力し、表示される指示に従ってください。
 
@@ -334,5 +339,16 @@ Claude が草案を表示したら、次の手順を行います。
 > パブリックリポジトリでは、レビュー、ジョブサマリー、またはジョブのレポートアーティファクトによって、修正されていない脆弱性が開示される可能性があります。検出結果を非公開にしておくには、代わりに[セッション内でスキャン](#scan-only-your-changes)してください。
 
-このジョブには、GitHub.com 上の GitHub ホストの Linux ランナーと、[Anthropic API アクセス](https://platform.claude.com/docs/en/get-api-key)または[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)が必要です。これは、有料プランではサインインできないためです。プラグインの [GitHub Actions ガイド](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-security/CI.md)に従ってワークフローを追加し、このジョブ専用の認証情報を作成してください。バージョン 0.13.0 に移行するには、各ワークフローの `@` の後にそのコミットを記述します：`d0d514288960e7a78e1a76e4a3ec694416458726`。
+このジョブは有料プランではサインインできません。実行するには、次のものが必要です：
+
+* GitHub.com 上の GitHub ホストの Linux ランナー
+* [Anthropic API アクセス](https://platform.claude.com/docs/en/get-api-key)または[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)
+
```

</details>

<details>
<summary>cli-reference-ja.md</summary>

```diff
diff --git a/docs-ja/pages/cli-reference-ja.md b/docs-ja/pages/cli-reference-ja.md
index 5b993e9..b55538d 100644
--- a/docs-ja/pages/cli-reference-ja.md
+++ b/docs-ja/pages/cli-reference-ja.md
@@ -54,5 +54,5 @@ agent:
 | `claude respawn <id>` | 実行中または停止中の [バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#manage-sessions-from-the-shell) を再起動します。`--all` を使用すると、実行中のセッションを再起動します。たとえば、更新された Claude Code バイナリを反映させる場合に使用します | `claude respawn 7c5dcf5d` |
 | `claude rm <id>` | [バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#manage-sessions-from-the-shell) をリストから削除します。Claude Code が worktree を理由にセッションの削除を拒否した場合は、[Claude Code が拒否した後にセッションを削除する](https://code.claude.com/docs/ja/agent-view.md#delete-a-session-after-claude-code-refuses) を参照してください。会話トランスクリプトはローカルマシンに残り、`claude --resume` を通じて利用可能です | `claude rm 7c5dcf5d` |
-| `claude self-hosted-agent-proxy` | [自己ホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を実行します。これは、[自己ホスト環境](https://code.claude.com/docs/ja/self-hosted-environments) 内のセッションからのリクエストに保存済みの認証情報を追加します。`run` で起動し、`download` で固定されたプロキシバージョンを取得し、`status` で準備ができているかどうかを表示し、`doctor` で [正常性を確認](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#health-checks-for-the-agent-proxy) します。Linux のみで、パブリックベータ版です。[`latest` チャネル](https://code.claude.com/docs/ja/setup#configure-release-channel) の最新の Claude Code が必要です。[自己ホスト型 Agent Proxy をセットアップする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md) を参照してください | `claude self-hosted-agent-proxy status` |
+| `claude self-hosted-agent-proxy` | [自己ホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を実行します。これは、[自己ホスト環境](https://code.claude.com/docs/ja/self-hosted-environments) 内のセッションからのリクエストに保存済みの認証情報を追加します。`run` で起動し、`download` で固定されたプロキシバージョンを取得し、`status` で準備ができているかどうかを表示し、`doctor` で [正常性を確認](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#health-checks-for-the-agent-proxy) します。Linux のみで、パブリックベータ版です。Claude Code v2.1.352 以降を使用してください。[自己ホスト型 Agent Proxy をセットアップする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md) を参照してください | `claude self-hosted-agent-proxy status` |
 | `claude self-hosted-runner` | このマシンまたはコンテナを [自己ホスト環境](https://code.claude.com/docs/ja/self-hosted-environments) に登録し、Claude Code クラウドセッションをインフラストラクチャ上でホストするランナープロセスを開始します。`claude self-hosted-runner setup` でガイド付きオペレーターウォークスルーを実行し、`claude self-hosted-runner doctor` で [デプロイされたランナーを診断](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#troubleshooting) し、`claude self-hosted-runner orchestrator` で [オンデマンドランナー](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners) をスポーンします。Claude Code v2.1.224 以降が必要です | `claude self-hosted-runner setup` |
 | `claude setup-token` | CI とスクリプト用の長期間有効な OAuth トークンを生成します。ターミナルにトークンを出力し、保存しません。Claude サブスクリプションが必要です。[長期間有効なトークンを生成](https://code.claude.com/docs/ja/authentication.md#generate-a-long-lived-token) を参照してください | `claude setup-token` |
@@ -71,5 +71,5 @@ agent:
 | :- | :- | :- |
 | `--add-dir` | Claude がファイルを読み取り・編集するための作業ディレクトリを追加します。ファイルへのアクセスを許可するものであり、Claude Code はこれらのディレクトリからほとんどの `.claude/` 設定を[検出しません](https://code.claude.com/docs/ja/permissions.md#additional-directories-grant-file-access-not-configuration)。各パスがディレクトリとして存在することを検証します。`\\server\share` などのほとんどの[ネットワークパス](https://code.claude.com/docs/ja/errors.md#working-directory-is-a-network-path)は追加できません。これらのディレクトリをセッション間で保持するには、設定で [`permissions.additionalDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-additionaldirectories) を設定します | `claude --add-dir ../apps ../lib` |
-| `--advisor <model>` | モデルエイリアス（`fable`、`opus`、`sonnet`）または完全なモデル ID を指定して、このセッションでサーバー側の[アドバイザーツール](https://code.claude.com/docs/ja/advisor.md)を有効にします。このセッションでは `advisorModel` 設定よりも優先されます。`fable` には [Fable へのアクセス](https://code.claude.com/docs/ja/advisor.md#choose-an-advisor-model)が必要です | `claude --advisor opus` |
+| `--advisor <model>` | アドバイザーは非推奨であり、2027 年 1 月以降はオフになります。モデルエイリアス（`fable`、`opus`、`sonnet`）または完全なモデル ID を指定して、このセッションでサーバー側の[アドバイザーツール](https://code.claude.com/docs/ja/advisor.md)を有効にします。このセッションでは `advisorModel` 設定よりも優先されます。`fable` には [Fable へのアクセス](https://code.claude.com/docs/ja/advisor.md#choose-an-advisor-model)が必要です | `claude --advisor opus` |
 | `--agent` | 現在のセッションのエージェントを指定します（`agent` 設定を上書きします） | `claude --agent my-custom-agent` |
 | `--agents` | JSON を使用してカスタムサブエージェントを動的に定義します。[CLI で定義するサブエージェント用に記載されたフィールド](https://code.claude.com/docs/ja/sub-agents.md#choose-the-subagent-scope)を受け付けます。`--print` と併用する場合は、値の代わりにオブジェクトを含む JSON ファイルへのパスを指定することもできます。ファイル形式には Claude Code v2.1.281 以降が必要です。Claude Code は起動時に値を検証し、無効な値の場合は終了します。メッセージと、検証をスキップするフラグおよび環境変数については [`Invalid --agents configuration`](https://code.claude.com/docs/ja/errors#invalid-agents-configuration) を参照してください。検証には Claude Code v2.1.242 以降が必要です | `claude --agents '{"reviewer":{"description":"Reviews code","prompt":"You are a code reviewer"}}'` |
```

</details>

<details>
<summary>code-review-customize-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-review-customize-ja.md b/docs-ja/pages/code-review-customize-ja.md
index ed414e3..37869a3 100644
--- a/docs-ja/pages/code-review-customize-ja.md
+++ b/docs-ja/pages/code-review-customize-ja.md
@@ -231,5 +231,8 @@ Code Review は、次の設定を保護とみなします。
 * **その他のブランチ**：ルールセットのみ
 
-ルールセットが保護とみなされるようにするには、更新を制限するか、少なくとも 1 件の承認を伴うプルリクエストを必須にするよう設定します。プルリクエストを選択する場合は、新しいプッシュ時にその承認を取り消すか、最後のプッシュ以降の承認を必須にするようにも設定してください。
+ルールセットが保護とみなされるようにするには、次のいずれかのルールをオンにします。
+
+* **Restrict updates**
+* **Require a pull request before merging**：必須の承認を 1 件以上に設定します。デフォルトブランチ以外のブランチでは、さらに、新しいプッシュ時に承認を取り消すか、最後のプッシュの承認を必須にしてください。
 
 #### ブランチ構成ごとにレビューが読み込むもの
```

</details>

<details>
<summary>commands-ja.md</summary>

```diff
diff --git a/docs-ja/pages/commands-ja.md b/docs-ja/pages/commands-ja.md
index 16cffa0..3ab8fd2 100644
--- a/docs-ja/pages/commands-ja.md
+++ b/docs-ja/pages/commands-ja.md
@@ -70,5 +70,5 @@ Claude は副次的なタスクを [サブエージェント](https://code.claud
 | `/access` | アカウントが参加している検証プログラム（[Cyber Verification Program](https://support.claude.com/en/articles/14604842-cyber-verification-program) など）の読み取り専用リストを開きます。Claude サブスクリプションと Claude Code v2.1.334 以降が必要です |
 | `/add-dir <path>` | ファイルアクセスのための作業ディレクトリを追加します。部分的なパスを入力して一致するディレクトリの提案を表示し、`Tab` を押して 1 つを受け入れます。ほとんどの `.claude/` 設定は追加されたディレクトリから[検出されません](https://code.claude.com/docs/ja/permissions.md#additional-directories-grant-file-access-not-configuration)。ほとんどの[ネットワークパス](https://code.claude.com/docs/ja/errors.md#working-directory-is-a-network-path)（`\\server\share` など）は追加できません。正常に追加された後、[`DirectoryAdded` フック](https://code.claude.com/docs/ja/hooks#directoryadded)が実行されます。Claude が応答している間に `/add-dir` を実行した場合、追加を確認すると、Claude の次のツール呼び出しでそのディレクトリにアクセスできます |
-| `/advisor [model\|off]` | [advisor ツール](https://code.claude.com/docs/ja/advisor.md)を有効または無効にします。このツールはタスク中の重要な瞬間に 2 番目のモデルに相談します。`fable`、`opus`、`sonnet`、または完全なモデル ID を受け入れます。`fable` には [Fable アクセス](https://code.claude.com/docs/ja/advisor.md#choose-an-advisor-model)が必要です。引数がない場合、ピッカーが開きます。インタラクティブなターミナルがないセッション、または [Remote Control](https://code.claude.com/docs/ja/remote-control.md#limitations) 経由では、モデルまたは `off` を引数として渡します。そこで引数を指定しない場合、コマンドは現在の advisor をテキストとして出力します。これらの形式には Claude Code v2.1.260 以降が必要です |
+| `/advisor [model\|off]` | advisor は非推奨であり、2027 年 1 月以降オフになります。[advisor ツール](https://code.claude.com/docs/ja/advisor.md)を有効または無効にします。このツールはタスク中の重要な瞬間に 2 番目のモデルに相談します。`fable`、`opus`、`sonnet`、または完全なモデル ID を受け入れます。`fable` には [Fable アクセス](https://code.claude.com/docs/ja/advisor.md#choose-an-advisor-model)が必要です |
 | `/agents` | Claude に[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)の作成または管理を依頼するか、`.claude/agents/` または `~/.claude/agents/` を直接編集するよう促すリマインダーを出力します。v2.1.197 以前では、サブエージェント設定を作成および管理するためのインタラクティブなインターフェイスが開きます |
 | `/artifact-capabilities` | **[スキル](https://code.claude.com/docs/ja/skills.md#bundled-skills)。** 公開された[アーティファクト](https://code.claude.com/docs/ja/artifacts.md)が使用できるランタイム機能のリファレンスを読み込みます。たとえば、[コネクタを呼び出す](https://code.claude.com/docs/ja/artifacts.md#pull-live-data-with-mcp-connectors)か[ファイルダウンロードを提供する](https://code.claude.com/docs/ja/artifacts.md#offer-a-file-download)など、アカウントが持つものを含みます。[アーティファクト](https://code.claude.com/docs/ja/artifacts.md#availability)を利用できる一部のセッションで提供されます |
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-19</summary>

**変更ファイル:**

```
 docs-ja/pages/admin-setup-ja.md                    |   6 +-
 docs-ja/pages/agent-view-ja.md                     |   2 +-
 docs-ja/pages/amazon-bedrock-ja.md                 |  56 +++---
 docs-ja/pages/approvals-github-rules-ja.md         |   1 +
 docs-ja/pages/approvals-ja.md                      |   2 +-
 docs-ja/pages/approvals-policy-ja.md               |   2 +-
 docs-ja/pages/approvals-pull-requests-ja.md        |   2 +-
 docs-ja/pages/approvals-setup-ja.md                |   8 +-
 docs-ja/pages/approvals-troubleshooting-ja.md      |   6 +-
 docs-ja/pages/auto-mode-classifier-billing-ja.md   |  27 ++-
 docs-ja/pages/champion-kit-ja.md                   | 199 ---------------------
 docs-ja/pages/changelog.md                         | 140 +++++++++++++++
 docs-ja/pages/channels-reference-ja.md             |   2 +-
 docs-ja/pages/claude-apps-gateway-config-ja.md     |   2 +-
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     |   4 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |   3 +-
 .../pages/claude-apps-gateway-spend-limits-ja.md   |   6 +-
 ...-models-on-google-cloud-anthropic-managed-ja.md |  36 ++--
 docs-ja/pages/claude-platform-on-aws-ja.md         |   4 +
 docs-ja/pages/claude-ship-ja.md                    |  24 ++-
 docs-ja/pages/cli-reference-ja.md                  |   1 +
 docs-ja/pages/cloud-environments-ja.md             |   6 +-
 docs-ja/pages/code-review-ja.md                    |   8 +-
 docs-ja/pages/code-review-local-ja.md              |   2 +-
 docs-ja/pages/code-review-pull-requests-ja.md      |   4 +-
 docs-ja/pages/code-review-setup-ja.md              |  20 ++-
 docs-ja/pages/code-review-troubleshooting-ja.md    |   8 +-
 docs-ja/pages/commands-ja.md                       |   4 +-
 docs-ja/pages/computer-use-ja.md                   |   6 +-
 docs-ja/pages/costs-ja.md                          |   4 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |  13 +-
 docs-ja/pages/desktop-ja.md                        |   4 +-
 docs-ja/pages/desktop-ssh-troubleshooting-ja.md    |   4 +-
 docs-ja/pages/devcontainer-ja.md                   |   4 +-
 docs-ja/pages/env-vars-ja.md                       |   2 +-
 docs-ja/pages/errors-ja.md                         |  20 ++-
 docs-ja/pages/feature-availability-ja.md           |   5 +-
 docs-ja/pages/fullscreen-ja.md                     |   2 +-
 docs-ja/pages/github-enterprise-server-ja.md       |   2 +-
 docs-ja/pages/hipaa-setup-ja.md                    |  72 ++++----
 docs-ja/pages/llm-gateway-protocol-ja.md           |   4 +-
 docs-ja/pages/managed-settings-ja.md               |   1 +
 docs-ja/pages/mcp-ja.md                            |  30 +++-
 docs-ja/pages/permission-modes-ja.md               |  12 +-
 docs-ja/pages/permissions-ja.md                    |  14 +-
 docs-ja/pages/platforms-ja.md                      |   2 +-
 docs-ja/pages/pr-steward-ja.md                     |   8 +-
 docs-ja/pages/pr-steward-pull-requests-ja.md       |   2 +-
 docs-ja/pages/pr-steward-setup-ja.md               |  14 +-
 docs-ja/pages/pr-steward-troubleshooting-ja.md     |  12 +-
 docs-ja/pages/scheduled-tasks-ja.md                |   6 +-
 .../self-hosted-environments-configuration-ja.md   |  44 +++--
 .../pages/self-hosted-environments-deploy-ja.md    |  46 ++++-
 .../pages/self-hosted-environments-identity-ja.md  |   4 +
 docs-ja/pages/self-hosted-environments-ja.md       |  25 ++-
 .../pages/self-hosted-environments-reference-ja.md |   5 +
 docs-ja/pages/server-managed-settings-ja.md        |   1 +
 docs-ja/pages/settings-reference-ja.md             |  39 ++--
 docs-ja/pages/ship-command-ja.md                   |  15 +-
 docs-ja/pages/ship-command-troubleshooting-ja.md   |  20 ++-
 docs-ja/pages/skills-ja.md                         |   2 +-
 docs-ja/pages/tools-reference-ja.md                |   2 +-
 docs-ja/pages/workflows-ja.md                      |   4 +
 63 files changed, 613 insertions(+), 422 deletions(-)
```

**新規追加:**


**削除:**


<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index 7173ff5..5622968 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -143,14 +143,14 @@ WSL 2 ユーティリティ VM 内のプロセスは、Windows 側のエンド
 ### 接続された GitHub アカウント
 
-Team プランと Enterprise プランでは、[**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control) の GitHub セクションに、[Claude GitHub App](https://github.com/apps/claude) を通じて Claude 組織にリンクされた GitHub 組織と個人アカウントが一覧表示されます。Claude Code、[Claude Tag](https://claude.com/docs/claude-tag/admins/configure-github)、Claude Security はこの一覧を共有します。このページを開くには、Claude 組織の [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)が必要です。Admin ロールではこのページを開けません。
+Team プランと Enterprise プランでは、[**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control) の GitHub セクションに、[Claude GitHub App](https://github.com/apps/claude) を通じて Claude 組織にリンクされた GitHub 組織と個人アカウントが一覧表示されます。Claude Code、[Claude Tag](https://claude.com/docs/claude-tag/admins/configure-github)、Claude Security はこの一覧を共有します。このページを開くには、Claude 組織の [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)または [Claude Ship Admin 権限](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)が必要です。組み込みの Admin ロールではこのページを開けません。
 
 デフォルトでは、Git プロバイダーページから、または GitHub を Claude に接続することで、アカウントをリンクできます。
 
-* **Owner による接続**：Owner がそのセクションで **Connect** をクリックするか、アカウントが接続済みの場合は **Add organization** をクリックし、GitHub 組織に Claude GitHub App をインストールします。この方法で組織をリンクするには、Claude 組織の Owner であり、かつ GitHub 組織の所有者でもあるユーザーが必要です。
+* **Owner による接続**：Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)がそのセクションで **Connect** をクリックするか、アカウントが接続済みの場合は **Add organization** をクリックし、GitHub 組織に Claude GitHub App をインストールします。この方法で組織をリンクするには、そのユーザーが GitHub 組織の所有者でもある必要があります。
 * **メンバーによる接続**：メンバーが自分の GitHub アカウントを Claude に接続すると（たとえば[クラウドセッションのセットアップ](https://code.claude.com/docs/ja/web-quickstart.md#connect-github)中）、Claude は、そのメンバーが所有し、Claude GitHub App がすでにインストールされている GitHub アカウントをリンクします。これには、メンバーの個人アカウントや、メンバーが所有する GitHub 組織が含まれる場合があります。
 
 **Not linked** と表示されている行は、自分自身の GitHub サインインに由来する場合があります。これは、GitHub 上で自分が参照でき、Claude GitHub App がインストールされているアカウントです。
 
-Claude 組織からアカウントのリンクを解除するには、その行のメニューを開いて **Unlink from this workspace** を選択します。Claude GitHub App は GitHub 上にインストールされたままです。[リンクできるアカウントを制限](#limit-which-github-accounts-can-be-linked)している場合を除き、そのアカウントの所有者のいずれかが次に GitHub を Claude に接続すると、アカウントは再びリンクされます。再びリンクされないようにするには、GitHub 上でそのアカウントから Claude GitHub App をアンインストールしてください。
+[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) としてアカウントのリンクを解除するには、そのアカウントのメニューを開いて **Unlink from this workspace** を選択します。Claude GitHub App は GitHub 上にインストールされたままです。[リンクできるアカウントを制限](#limit-which-github-accounts-can-be-linked)している場合を除き、そのアカウントの所有者のいずれかが次に GitHub を Claude に接続すると、アカウントは再びリンクされます。再びリンクされないようにするには、GitHub 上でそのアカウントから Claude GitHub App をアンインストールしてください。
 
 > [!NOTE]
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index adeb2f0..c21b2d2 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -794,5 +794,5 @@ claude agents --settings ./ci-settings.json --add-dir ../shared-lib
 ### セッションを JSON として一覧表示
 
-`claude agents --json` はアクティブなセッションを JSON 配列として出力して終了します。すべてのライブセッション、およびプロセスが終了した場合でも引き続き動作またはブロックされているバックグラウンドセッションが含まれます。`--all` を追加して、完了したバックグラウンドセッションも含めます。`--cwd <path>` を追加して、そのディレクトリの下で開始されたセッションに一覧を制限します。
+`claude agents --json` はアクティブなセッションを JSON 配列として出力して終了します。すべてのライブセッションに加えて、プロセスが終了した場合でも引き続き動作またはブロックされているバックグラウンドセッションが含まれます。`--all` を追加して、完了したバックグラウンドセッションも含めます。`--cwd <path>` を追加して、そのディレクトリの下で開始されたセッションに一覧を制限します。
 
 各エントリは 1 つのセッションを説明します。
```

</details>

<details>
<summary>amazon-bedrock-ja.md</summary>

```diff
diff --git a/docs-ja/pages/amazon-bedrock-ja.md b/docs-ja/pages/amazon-bedrock-ja.md
index 8856ccc..7a06e45 100644
--- a/docs-ja/pages/amazon-bedrock-ja.md
+++ b/docs-ja/pages/amazon-bedrock-ja.md
@@ -165,5 +165,9 @@ Claude Code は AWS SSO および企業 ID プロバイダーの自動認証情
 `awsAuthRefresh` コマンドを実行する前に、Claude Code は STS `GetCallerIdentity` 呼び出しを行って、認証情報が実際に期限切れであることを確認し、認証情報がまだ機能している場合はコマンドをスキップします。Claude Code はこのチェックを [プロキシ設定](https://code.claude.com/docs/ja/network-config.md#proxy-configuration) を通じて送信し、`HTTPS_PROXY` と `NO_PROXY` を尊重します。v2.1.239 より前では、Claude Code はこのチェックを直接送信し、プロキシを通じてのみエグレスを許可するネットワークでスタートアップでハングしていました。
 
-##### 設定例
+##### `awsAuthRefresh` で認証情報を更新する
+
+`awsAuthRefresh` 設定は、ブラウザベースの SSO サインインなど、`.aws` ディレクトリを変更するコマンドに使用します。インタラクティブセッションでは、URL やコードなどのコマンドの出力が表示されます。コマンドに入力することはできません。
+
+この例では、`myprofile` プロファイルに対して `aws sso login` を実行します。
 
 ```json theme={null}
@@ -176,9 +180,9 @@ Claude Code は AWS SSO および企業 ID プロバイダーの自動認証情
 ```
 
-##### 設定の説明
+##### `awsCredentialExport` で認証情報をエクスポートする
 
-**`awsAuthRefresh`**: `.aws` ディレクトリを変更するコマンド（認証情報、SSO キャッシュ、または設定ファイルの更新など）に使用してください。コマンドの出力はユーザーに表示されますが、インタラクティブ入力はサポートされていません。これは CLI が URL またはコードを表示し、ブラウザで認証を完了するブラウザベースの SSO フローに適しています。
+`awsCredentialExport` 設定は、認証情報を出力するコマンドに使用します。Claude Code は出力を表示せずにキャプチャします。
 
-**`awsCredentialExport`**: `.aws` を変更できず、認証情報を直接返す必要がある場合にのみ使用してください。出力はサイレントにキャプチャされ、ユーザーに表示されません。コマンドは次の形式で JSON を出力する必要があります。
+コマンドは次の形式で JSON を出力する必要があります。
 
 ```json theme={null}
@@ -197,6 +201,4 @@ Claude Code は AWS SSO および企業 ID プロバイダーの自動認証情
 `Expiration` はオプションです。コマンドが有効な ISO 8601 `Expiration` を返すと、Claude Code はその時刻の 5 分前まで認証情報をキャッシュします。それがない場合、認証情報は 1 時間キャッシュされます。
```

</details>

<details>
<summary>approvals-github-rules-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-github-rules-ja.md b/docs-ja/pages/approvals-github-rules-ja.md
index a41ce50..e3e313b 100644
--- a/docs-ja/pages/approvals-github-rules-ja.md
+++ b/docs-ja/pages/approvals-github-rules-ja.md
@@ -102,4 +102,5 @@ Approvals は、マージキューが作成するコミットを評価しませ
 | Claude 組織の Owner ロール | 別の設定リポジトリを選択したり、組織ポリシーをオフにしたりできます |
 | GitHub リポジトリの管理者 | リポジトリ自体のブランチルールで **Claude Approvals** チェックの必須化をやめられます |
+| [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration) | 組織ポリシーをオフにしたり、[Approvals をオフにしたり](https://code.claude.com/docs/ja/approvals-setup.md#turn-off-approvals)できます |
 | チェックを必須にしているすべてのルールをバイパスできる人 | チェックを無視してマージできます |
 | Claude 組織の [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) | GitHub 組織、**Edit** ダイアログに **Claude Approvals** が表示されるリポジトリ、または Claude 組織全体で [Approvals をオフにする](https://code.claude.com/docs/ja/approvals-setup.md#turn-off-approvals)ことができます |
```

</details>

<details>
<summary>approvals-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-ja.md b/docs-ja/pages/approvals-ja.md
index dbb45c2..28f929d 100644
--- a/docs-ja/pages/approvals-ja.md
+++ b/docs-ja/pages/approvals-ja.md
@@ -88,5 +88,5 @@ Approvals は、[Team および Enterprise](https://code.claude.com/docs/ja/feat
 ### Approvals をオンまたはオフにできるユーザー
 
-[前提条件](https://code.claude.com/docs/ja/approvals-setup.md#prerequisites)を満たしていれば、デフォルトブランチにポリシーファイルをマージできるユーザーであれば誰でも Approvals をオンにできます。Claude 組織の Owner は組織全体で [Approvals をオフにする](https://code.claude.com/docs/ja/approvals-setup.md#turn-off-approvals)ことができ、その場合はポリシーファイルがマージされてもオフのままになります。
+[前提条件](https://code.claude.com/docs/ja/approvals-setup.md#prerequisites)を満たしていれば、デフォルトブランチにポリシーファイルをマージできるユーザーであれば誰でも Approvals をオンにできます。Claude 組織の Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)は組織全体で [Approvals をオフにする](https://code.claude.com/docs/ja/approvals-setup.md#turn-off-approvals)ことができ、その場合はポリシーファイルがマージされてもオフのままになります。
 
 ### 人によるレビューなしのマージ
```

</details>

<details>
<summary>approvals-policy-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-policy-ja.md b/docs-ja/pages/approvals-policy-ja.md
index 6b887e8..fee1e1f 100644
--- a/docs-ja/pages/approvals-policy-ja.md
+++ b/docs-ja/pages/approvals-policy-ja.md
@@ -505,5 +505,5 @@ rules:
 1. リポジトリのポリシーファイルで、現在の構成リポジトリへの各 `"@name"` および `org/<name>` 参照を削除します。ただし、同じ名前を定義している構成リポジトリに移行する場合は除きます。
 2. ルールがなくなる各リポジトリで、[GitHub が古い承認をどのように扱うかを確認し、**Claude Approvals** チェックを必須にするのをやめます](https://code.claude.com/docs/ja/approvals-setup.md#turn-off-approvals)。
-3. [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)で [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、GitHub 組織の行で **Edit** をクリックします。別の **Config repository** を選択するか、**Organization policy** をオフにします。
+3. [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)または [Claude Ship Admin 権限](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)を持つユーザーが、[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、GitHub 組織の行で **Edit** をクリックします。**Organization policy** をオフにするか、Owner に別の **Config repository** を選択してもらいます。
 4. ルールがなくなった各リポジトリで、オープンなプルリクエストに対する Claude の承認レビューを却下します。
 
```

</details>

<details>
<summary>approvals-pull-requests-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-pull-requests-ja.md b/docs-ja/pages/approvals-pull-requests-ja.md
index 14ccc0f..4844946 100644
--- a/docs-ja/pages/approvals-pull-requests-ja.md
+++ b/docs-ja/pages/approvals-pull-requests-ja.md
@@ -124,5 +124,5 @@ Approvals は、GitHub App のボットアカウントからの `@claude approva
 
 1. **インストールする**: GitHub 組織のオーナーに、リポジトリへの [Claude Approvals GitHub App](https://github.com/apps/claude-approvals/installations/new) のインストールを依頼します。
-2. **リンクする**: GitHub 組織のオーナーであり、かつ Claude 組織の Owner または Primary Owner である人に、[アプリを Claude の組織にリンクする](https://claude.ai/settings/claude-approvals/github/finish)よう依頼します。その人がリンクできない場合は、[Anthropic サポート](https://support.claude.com)にお問い合わせください。
+2. **リンクする**: Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)であり、かつ GitHub 組織のオーナーでもある人に、[アプリを Claude の組織にリンクする](https://claude.ai/settings/claude-approvals/github/finish)よう依頼します。その人がリンクできない場合は、[Anthropic サポート](https://support.claude.com)にお問い合わせください。
 
 その後、`claude[bot]` が作成したオープンなプルリクエストで[チェックを再実行します](#comment-commands-for-approvals)。[Claude GitHub App](https://github.com/apps/claude) が引き続きチェックを報告するため、必須チェックのソースはそのままにしておいてください。
```

</details>

<details>
<summary>approvals-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-setup-ja.md b/docs-ja/pages/approvals-setup-ja.md
index 271e666..0955b3e 100644
--- a/docs-ja/pages/approvals-setup-ja.md
+++ b/docs-ja/pages/approvals-setup-ja.md
@@ -152,5 +152,5 @@ observe モードで表示される **Claude Approvals** チェックのタイ
 ## Approvals の支出を管理する
 
-Approvals は、ポリシーが開始するモデル実行に対して組織の使用クレジットを課金し、observe モードも課金されます。課金は、[使用クレジットがオフになっている間も開始されることがあり、継続します](https://code.claude.com/docs/ja/claude-ship.md#how-each-claude-ship-agent-is-billed)。どのポリシーファイルからも課金が開始されないようにするには、Owner が組織全体で [Approvals をオフにする](#turn-off-approvals)ことができます。
+Approvals は、ポリシーが開始するモデル実行に対して組織の使用クレジットを課金し、observe モードも課金されます。課金は、[使用クレジットがオフになっている間も開始されることがあり、継続します](https://code.claude.com/docs/ja/claude-ship.md#how-each-claude-ship-agent-is-billed)。どのポリシーファイルからも課金が開始されないようにするには、Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)が組織全体で [Approvals をオフにする](#turn-off-approvals)ことができます。
 
 ポリシーが開始する課金対象の実行は、次の方法で停止できます。
@@ -205,7 +205,7 @@ Approvals をオンのままにしてチェックによるブロックを止め
 | スコープ | Approvals をオフにする方法 |
 | :- | :- |
-| 1 つのリポジトリ（Owner ロールなし） | デフォルトブランチからすべてのポリシーファイルを削除します。[組織ポリシー](https://code.claude.com/docs/ja/approvals-policy.md#organization-policy)がある場合は、その設定リポジトリで、組織ポリシーの各ルールの `paths` に `"!org:<repository>/**"` も追加します |
-| GitHub 組織、または **Edit** ダイアログに **Claude Approvals** が表示されるリポジトリ | [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)で [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、その行の **Edit** をクリックして、**Claude Approvals** をオフにします |
-| Claude 組織全体 | Owner ロールで [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、**Approve** 行の **Block globally** をクリックします。再度オンにするには、同じ行の **Allow policy files** をクリックします |
+| 1 つのリポジトリ（Owner または Claude Ship 管理者なし） | デフォルトブランチからすべてのポリシーファイルを削除します。[組織ポリシー](https://code.claude.com/docs/ja/approvals-policy.md#organization-policy)がある場合は、その設定リポジトリで、組織ポリシーの各ルールの `paths` に `"!org:<repository>/**"` も追加します |
+| GitHub 組織、または **Edit** ダイアログに **Claude Approvals** が表示されるリポジトリ | [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)または [Claude Ship Admin 権限](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)で [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、その行の **Edit** をクリックして、**Claude Approvals** をオフにします |
+| Claude 組織全体 | Owner ロールまたは Claude Ship Admin 権限で [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、**Approve** 行の **Block globally** をクリックします。再度オンにするには、同じ行の **Allow policy files** をクリックします |
 
 Claude 組織全体で Approvals をオフにした後は、後でポリシーファイルがマージされてもオフのままです。Code Review もオフにする場合は、先に Approvals をオフにしてください。Code Review がオフの場合でも、ポリシーが課金対象のレビューを開始する可能性があるためです。
```

</details>

<details>
<summary>approvals-troubleshooting-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-troubleshooting-ja.md b/docs-ja/pages/approvals-troubleshooting-ja.md
index 25bff0c..7b1167d 100644
--- a/docs-ja/pages/approvals-troubleshooting-ja.md
+++ b/docs-ja/pages/approvals-troubleshooting-ja.md
@@ -42,9 +42,9 @@ agent:
 | :- | :- |
 | Approvals "did not run on this change" | コメントの指示に従います。原因の 1 つは、ポリシーのルールが対象とするパスへ、またはそのパスからファイルを移動するプルリクエストです。その移動は 2 つのプルリクエストに分けて行います。1 つは新しい名前でファイルを追加し、もう 1 つは古いファイルを削除します |
-| "More than one Claude organization is connected to this GitHub account" | Approvals を実行する Claude 組織の Owner に、[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) でリポジトリの GitHub 組織の横にある **Connect** をクリックするよう依頼します。その後、コミットをプッシュします |
+| "More than one Claude organization is connected to this GitHub account" | Approvals を実行する Claude 組織の Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)に、[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) でリポジトリの GitHub 組織の横にある **Connect** をクリックするよう依頼します。その後、コミットをプッシュします |
 
-### Owner に Claude 組織の確認を依頼する
+### Owner または Claude Ship 管理者に Claude 組織の確認を依頼する
 
-Owner に、Claude 組織について次の各項目を確認するよう依頼します。
+Owner または Claude Ship 管理者に、Claude 組織について次の各項目を確認するよう依頼します。
 
 | 確認する内容 | 場所 |
```

</details>

<details>
<summary>auto-mode-classifier-billing-ja.md</summary>

```diff
diff --git a/docs-ja/pages/auto-mode-classifier-billing-ja.md b/docs-ja/pages/auto-mode-classifier-billing-ja.md
index faaf376..b2a0e14 100644
--- a/docs-ja/pages/auto-mode-classifier-billing-ja.md
+++ b/docs-ja/pages/auto-mode-classifier-billing-ja.md
@@ -62,5 +62,30 @@ v2.1.337 以降では、次の手順でプロンプトや拒否を止めます
 ゲートウェイがこれに対応したら、[`CLAUDE_CODE_AUTO_MODE_SERVER=0`](https://code.claude.com/docs/ja/env-vars) を設定している場合は削除してください。その後、新しいセッションでは再びサーバーのチェックが使用されます。`CLAUDE_CODE_AUTO_MODE_SERVER` は一時的な設定であり、今後のリリースで削除される可能性があります。
 
-`CLAUDE_CODE_AUTO_MODE_SERVER` が未設定の状態で `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定すると、[プレリリース機能を無効にする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#disable-pre-release-capabilities)で説明されている場合を除き、サーバーのチェックはオフになります。
+[2027 年 2 月 16 日](#when-the-fallback-ends)より前は、`CLAUDE_CODE_AUTO_MODE_SERVER` が未設定の状態で `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定すると、[プレリリース機能を無効にする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#disable-pre-release-capabilities)で説明されている場合を除き、サーバーのチェックはオフになります。
+
+### Claude Code 独自の分類器リクエストが終了する時期
+
+2027 年 2 月 16 日 18:00 UTC 以降、`CLAUDE_CODE_AUTO_MODE_SERVER=0` を設定している場合、Claude Code v2.1.345 以降は独自の分類器リクエストを送信しなくなります。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)以外では、同日以降 Claude Code は `0` も無視し、チェックが必要な各アクションのチェックをサーバーに求めます。ほとんどのアクションでこれらのチェックを避けるには、[Manual モードまたは Accept edits モード](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を使用してください。
+
+Anthropic API を直接または `ANTHROPIC_BASE_URL` 経由で使用している場合も、2027 年 2 月 16 日以降は `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定していてもサーバーのチェックはオンのままになります。ゲートウェイの背後では、`CLAUDE_CODE_AUTO_MODE_SERVER` の設定値にかかわらず、すでに[承認プロンプト](#stop-approval-prompts-behind-a-gateway)または拒否が Claude Code 独自の分類器リクエストに代わる場合があります。
+
+#### auto モードのチェックを維持する
+
+auto モードのチェックを維持するには、2027 年 2 月 16 日より前に次の手順を実行してください。
+
+1. 実行しているすべての Claude Code を、[各インストール方法の手順](https://code.claude.com/docs/ja/errors.md#claude-code-does-not-support-this-model)に従って v2.1.345 以降に更新します。同日以降、それより前のバージョンでは、権限プロンプト、拒否、または[リクエストエラー](https://code.claude.com/docs/ja/errors.md#auto-mode-needs-a-newer-version-of-claude-code)が表示される場合があります。
+2. [承認プロンプトや拒否を止める手順](#stop-approval-prompts-behind-a-gateway)に従います。
+3. 構成でサーバーのチェックが行われるかどうかを確認するには、[auto モードのチェックをデバッグする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#debug-auto-mode-checks)の説明に従って v2.1.345 以降でテストします。このセクションでは、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を必要とするゲートウェイについても説明しています。
+
+#### サーバーのチェックがないセッション
+
+2027 年 2 月 16 日以降、次のようなセッションでは、auto モードがチェックするはずのアクションをユーザーが承認するか、[Claude Code がそれらを拒否します](#stop-approval-prompts-behind-a-gateway)。
+
+* Anthropic が[サポートしていない](https://code.claude.com/docs/ja/llm-gateway) Claude 以外のモデルを使用するセッション
+* [チェックに必要なもの](#make-the-session-eligible)を転送しないゲートウェイの背後にあるセッション
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-18</summary>

**変更ファイル:**

```
 docs-ja/pages/admin-setup-ja.md                    |   6 +-
 docs-ja/pages/agent-view-ja.md                     |   6 +-
 docs-ja/pages/approvals-classifiers-ja.md          |   5 +-
 docs-ja/pages/approvals-github-rules-ja.md         |   2 +-
 docs-ja/pages/approvals-policy-ja.md               |  59 +-
 docs-ja/pages/approvals-pull-requests-ja.md        |   2 +-
 docs-ja/pages/approvals-setup-ja.md                |   6 +-
 docs-ja/pages/approvals-troubleshooting-ja.md      |   4 +-
 docs-ja/pages/authentication-ja.md                 |  22 +-
 docs-ja/pages/auto-mode-classifier-billing-ja.md   |  20 +-
 docs-ja/pages/auto-mode-config-ja.md               |   2 +-
 docs-ja/pages/changelog.md                         | 115 ++++
 docs-ja/pages/chrome-ja.md                         |   5 +-
 docs-ja/pages/claude-apps-gateway-config-ja.md     | 617 ++++++++++++---------
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     | 270 +++++----
 docs-ja/pages/claude-apps-gateway-ja.md            | 115 ++--
 docs-ja/pages/claude-apps-gateway-on-aws-ja.md     | 141 +++--
 docs-ja/pages/claude-apps-gateway-on-gcp-ja.md     |  60 +-
 .../pages/claude-apps-gateway-spend-limits-ja.md   | 133 ++++-
 docs-ja/pages/claude-code-on-the-web-ja.md         |  13 +-
 docs-ja/pages/claude-directory-ja.md               |   7 +-
 ...-models-on-google-cloud-anthropic-managed-ja.md |   2 +-
 docs-ja/pages/claude-projects-ja.md                |   8 +-
 docs-ja/pages/cloud-environments-ja.md             |  42 +-
 docs-ja/pages/code-mode-ja.md                      |   1 +
 docs-ja/pages/code-review-ja.md                    |   2 +-
 docs-ja/pages/commands-ja.md                       |   5 +-
 docs-ja/pages/context-window-ja.md                 |   4 +-
 docs-ja/pages/costs-ja.md                          |  26 +-
 docs-ja/pages/data-usage-ja.md                     |  19 +-
 docs-ja/pages/debug-your-config-ja.md              |   2 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |  50 +-
 docs-ja/pages/desktop-ja.md                        |  34 +-
 docs-ja/pages/desktop-ssh-ja.md                    | 111 ++--
 docs-ja/pages/desktop-ssh-troubleshooting-ja.md    |  12 +-
 docs-ja/pages/env-vars-ja.md                       |  18 +-
 docs-ja/pages/errors-ja.md                         |  42 +-
 docs-ja/pages/fast-mode-ja.md                      |  26 +-
 docs-ja/pages/feature-availability-ja.md           |   6 +-
 docs-ja/pages/fullscreen-ja.md                     |   2 +-
 docs-ja/pages/gateways-ja.md                       |  29 +-
 docs-ja/pages/glossary-ja.md                       |   2 +-
 docs-ja/pages/google-vertex-ai-ja.md               |  22 +-
 docs-ja/pages/headless-ja.md                       |   2 +
 docs-ja/pages/hooks-ja.md                          |  18 +-
 docs-ja/pages/interactive-mode-ja.md               |   2 +-
 docs-ja/pages/llm-gateway-protocol-ja.md           |   8 +-
 docs-ja/pages/mcp-ja.md                            |   4 +-
 docs-ja/pages/memory-ja.md                         |   8 +-
 docs-ja/pages/model-config-ja.md                   |  33 +-
 docs-ja/pages/monitoring-usage-ja.md               |  30 +-
 docs-ja/pages/network-config-ja.md                 |  56 +-
 docs-ja/pages/permission-modes-ja.md               |  11 +-
 docs-ja/pages/permissions-ja.md                    |   2 +-
 docs-ja/pages/plugin-evals-ja.md                   |   2 +-
 docs-ja/pages/prompt-caching-ja.md                 |   2 +-
 docs-ja/pages/remote-control-ja.md                 |   2 +-
 docs-ja/pages/sandbox-admin-config-ja.md           |   9 +-
 .../self-hosted-environments-configuration-ja.md   |   4 +-
 .../pages/self-hosted-environments-deploy-ja.md    |  61 +-
 docs-ja/pages/self-hosted-environments-ja.md       |   2 +-
 .../self-hosted-environments-quickstart-ja.md      |   4 +-
 .../pages/self-hosted-environments-reference-ja.md |  11 +-
 docs-ja/pages/sessions-ja.md                       |   5 +-
 docs-ja/pages/settings-reference-ja.md             |  97 ++--
 docs-ja/pages/statusline-ja.md                     |   4 +-
 docs-ja/pages/tools-reference-ja.md                |  68 +--
 docs-ja/pages/troubleshooting-ja.md                |   2 +-
 docs-ja/pages/web-quickstart-ja.md                 |   2 +-
 69 files changed, 1567 insertions(+), 957 deletions(-)
```

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index cb5c6f8..7173ff5 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -182,4 +182,6 @@ Team または Enterprise プランでは、[Owner](https://code.claude.com/docs
 アカウントのリンクを解除すると、Claude 組織では、Code Review などの機能がそのアカウントのリポジトリで動作しなくなります。[Claude エージェント ID](https://claude.com/docs/claude-tag/concepts/agent-identity) がそれらのリポジトリで実行するスケジュールタスクはオフになります。メンバー自身の[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)はオンのままです。
 
+組織がそのアカウントのリポジトリで [Claude Approvals](https://code.claude.com/docs/ja/approvals.md) を実行している場合は、リンクを解除する前に、それらのリポジトリで [Approvals をオフにしてください](https://code.claude.com/docs/ja/approvals-setup.md#turn-off-approvals)。そうしないと、必須チェックによってマージがブロックされる可能性があります。
+
 許可されていないアカウントを確認するには、組織については **Not allowed** を、個人アカウントについては **Linked personal accounts** を展開します。削除するリンク済みアカウントを選択して **Unlink** をクリックするか、残すアカウントについては **Allow** をクリックします。
 
@@ -203,5 +205,5 @@ Team または Enterprise プランでは、[Owner](https://code.claude.com/docs
 | 支出管理 | 支出制限とレート制限 | Teams / Enterprise の [組織設定](https://claude.ai/admin-settings/usage)、Console の組織およびワークスペース制限、サードパーティクラウドではクラウド予算管理またはユーザーごとの [支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md) を備えた [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) | [コスト](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization) |
 
-Teams および Enterprise では、ユーザーごとの使用状況と支出の数値は分析ダッシュボードではなく、組織の分析設定の [支出レポート](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans) から取得されます。クラウドプロバイダーは AWS Cost Explorer、GCP Billing、または Azure Cost Management を通じて支出を公開します。Claude チャット、Claude Code、Cowork 全体にわたるエンタープライズ予算計画については、[Claude Enterprise 消費ガイド](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide) を参照してください。
+Teams および Enterprise では、ユーザーごとの使用状況と支出の数値は、組織の分析設定の [支出レポート](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans) から取得されます。クラウドプロバイダーは AWS Cost Explorer、GCP Billing、または Azure Cost Management を通じて支出を公開します。Claude チャット、Claude Code、Cowork 全体にわたるエンタープライズ予算計画については、[Claude Enterprise 消費ガイド](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide) を参照してください。
 
 ## データ処理を確認する
@@ -212,5 +214,5 @@ Team、Enterprise、Claude API、およびクラウドプロバイダープラ
 | :- | :- | :- |
 | データ使用ポリシー | Anthropic が収集する内容、保持期間、トレーニングに使用されない内容 | [データ使用](https://code.claude.com/docs/ja/data-usage.md) |
-| Zero Data Retention（ZDR） | リクエスト完了後は何も保存されません。Claude for Enterprise の適格なアカウントで利用可能 | [ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md) |
+| Zero Data Retention（ZDR） | Claude Code セッション中に生成されたプロンプトとモデルの応答は、法令の遵守または不正利用への対処に必要な場合を除き、応答が返された後に Anthropic によって保存されることはありません。Claude for Enterprise の適格なアカウントで利用可能 | [ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md) |
 | HIPAA 設定 | HIPAA が有効になっている Claude for Enterprise の組織向け。Claude Code の一部の機能は無効になり、別の一部の機能はデフォルトで無効になります | [HIPAA 対応組織向けに Claude Code をセットアップする](https://code.claude.com/docs/ja/hipaa-setup.md) |
 | セキュリティアーキテクチャ | ネットワークモデル、暗号化、認証、監査証跡 | [セキュリティ](https://code.claude.com/docs/ja/security.md) |
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index 19e6a1e..adeb2f0 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -805,5 +805,5 @@ claude agents --settings ./ci-settings.json --add-dir ../shared-lib
 | `pid`、`status` | プロセスが生きている間 | プロセス ID および `busy`、`waiting`、`idle` のいずれか |
 | `waitingFor` | `status` が `waiting` の場合 | セッションがブロックされている内容。承認のための `permission prompt`、Claude または MCP サーバーからの質問のための `input needed`、`sandbox request`、`worker request`、`dialog open` |
-| `sessionId`、`name` | 設定されている場合 | `sessionId` は [`claude --resume`](https://code.claude.com/docs/ja/sessions) で使用可能な完全なセッション UUID です。インタラクティブセッションの `name` は、セッションに名前を付けるか、その中でプランを受け入れるまで、その[デフォルト表示名](https://code.claude.com/docs/ja/sessions.md#name-your-sessions)です |
+| `sessionId`、`name` | 設定されている場合 | `sessionId` は [`claude --resume`](https://code.claude.com/docs/ja/sessions) で使用可能な完全なセッション UUID です。名前を付けていないインタラクティブセッションの場合、`name` は [Claude Code が割り当てる名前](https://code.claude.com/docs/ja/sessions.md#name-your-sessions)です |
 
 ### スクリプトからセッション状態を読み取る
@@ -1011,7 +1011,5 @@ macOS 15 以降では、ターミナルで動作するコマンドが、ロー
 ### セッションがアタッチ後に応答が遅い
 
-完了したセッション、または次のメッセージを待機しているセッションが約 1 時間アタッチされないままの場合、スーパーバイザーはリソースを解放するためにそのプロセスを停止します。アタッチすると、中断したところから新しいプロセスが開始され、プロセスが再起動している間にセッションにすぐに切り替わります。作業中のセッション、権限プロンプトまたは別のダイアログで一時停止しているセッション、または[ピン留めされた](#organize-the-list)セッションはこの方法で停止されることはありません。セッションを `Ctrl+T` でピン留めして、応答性を保つことができます。
-
-プロセスが開始している間、Claude Code はセッションのトランスクリプトの末尾を、ライブセッションが描画する方法でフォーマットして表示します。マークダウン、ハイライトされたコードブロック、薄暗い行として表示されるツール呼び出しが含まれ、`Session is starting` ノートを持つ薄暗いプロンプト領域の上に表示されます。ライブセッションは準備ができるとすぐにそれを置き換えます。
+アタッチ後に `Session is starting` ノートが表示される場合は、[スーパーバイザー](#the-supervisor-process)がセッションのプロセスを再起動するまで待ってください。セッションの応答性を保つには、エージェントビューで `Ctrl+T` を押して[ピン留め](#organize-the-list)します。
 
 ### `.claude/worktrees/` が満杯になっている
```

</details>

<details>
<summary>approvals-classifiers-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-classifiers-ja.md b/docs-ja/pages/approvals-classifiers-ja.md
index c613adf..cc03d43 100644
--- a/docs-ja/pages/approvals-classifiers-ja.md
+++ b/docs-ja/pages/approvals-classifiers-ja.md
@@ -244,8 +244,9 @@ Approvals は推定支出額が `cost` に達した時点で実行を停止し
 `repo/` 分類器は、一致するルールでその名前を指定した場合にのみ、プルリクエストで実行されます。指定場所は、`if`、上書きの `if`、`reuse` 条件、または `advisory` です。[フォークからのプルリクエスト](https://code.claude.com/docs/ja/approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors)では、メンテナーがコミットを信頼できると確認するまで `repo/` 分類器は開始されません。`claude/code_review` については、[Approvals がレビューを開始するタイミング](https://code.claude.com/docs/ja/approvals-setup.md#what-approvals-costs)を参照してください。
 
-* **実行を開始できるもの**: プルリクエストがレビュー可能な状態で開かれる、レビュー可能としてマークされる、または再オープンされる場合です。差分を変更するプッシュ、ベースブランチの変更、[Claude Approvals チェックの再実行](https://code.claude.com/docs/ja/approvals-pull-requests.md#comment-commands-for-approvals)によっても開始されることがあります。[ポリシーが observe を停止した](https://code.claude.com/docs/ja/approvals-setup.md#enforce-your-policy-and-require-claude-approvals)後、Approvals は一部の未解決のプルリクエストを自動的に評価し、それによって実行が開始されることがあります。
+* **実行を開始できるもの**: プルリクエストがレビュー可能な状態で開かれる、レビュー可能としてマークされる、または再オープンされる場合です。差分を変更するプッシュ、ベースブランチの変更、[Claude Approvals チェックの再実行](https://code.claude.com/docs/ja/approvals-pull-requests.md#comment-commands-for-approvals)によっても開始されることがあります。ポリシーファイルの変更（[observe モードを終了する](https://code.claude.com/docs/ja/approvals-setup.md#enforce-your-policy-and-require-claude-approvals)変更など）をマージすると、Approvals は一部の未解決のプルリクエストを自動的に評価し、それぞれで実行が開始されることがあります。
 * **どの定義が実行されるか**: デフォルトブランチにある定義とプロンプトのコピーです。プルリクエスト自体のコピーは実行されません。このフォルダーのファイルは[保護されたファイル](https://code.claude.com/docs/ja/approvals-policy.md#protected-files)です。
 * **定義を変更すると以前の回答は無効になる**: `def.yml` または `prompt.md` への編集は、デフォルトブランチに反映された時点で有効になります。未解決のプルリクエストは、プッシュや再実行などの次の評価までチェックを保持します。その評価で以前の回答は破棄され、分類器が再度実行されることがあります。
 * **差分を変更するプッシュの後**: [`reuse`](https://code.claude.com/docs/ja/approvals-policy#reuse) が保持する場合、またはプッシュが分類器を指定していないルールの対象ファイルのみを変更する場合は、以前の回答が引き続き有効になることがあります
+* **コミットメッセージを読み取った実行の後**: どのプッシュでも別の実行が開始されることがあります
 * **順序**: デフォルトの `run: sequential` では、上書きの分類器は通常、それより上にある上書きを待ちます。`run: parallel` では、すべてが同時に開始できますが、どの判定にも必要なかった実行が課金される可能性があります。
 
@@ -256,5 +257,5 @@ Approvals は推定支出額が `cost` に達した時点で実行を停止し
 セッションが何を読み取れて、何を変更できるかを確認してください。
 
-* **読み取れるもの**: プルリクエストのタイトル、説明、ラベル、作成者、変更されたファイル、差分、承認、必須レビュアー、分類器の以前の実行、ポリシーファイル、`.claude/classifiers/` 以下のファイル。`tools` に `findings` がある場合は、レビュースレッドの一部も読み取ります
+* **読み取れるもの**: プルリクエストのタイトル、説明、ラベル、作成者、コミットメッセージ、変更されたファイル、差分、承認、必須レビュアー、分類器の以前の実行、ポリシーファイル、`.claude/classifiers/` 以下のファイル。`tools` に `findings` がある場合は、レビュースレッドの一部も読み取ります
 * **`code` で追加されるもの**: プルリクエストの head とデフォルトブランチにあるファイルの読み取り専用コピー。ただし、`CLAUDE.md`、`AGENTS.md`、`.claude/`、`.mcp.json`、名前が `.pdf` で終わるファイルなど、一部のファイルは除きます
 * **変更できるもの**: セッションの GitHub アクセスは読み取り専用です。[`tools`](#tools) に書き込みを行うエントリが記載されている場合、実行は要求内容を記録し、Approvals が実行後にそれを実施することがあります。
```

</details>

<details>
<summary>approvals-github-rules-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-github-rules-ja.md b/docs-ja/pages/approvals-github-rules-ja.md
index a80d811..a41ce50 100644
--- a/docs-ja/pages/approvals-github-rules-ja.md
+++ b/docs-ja/pages/approvals-github-rules-ja.md
@@ -100,5 +100,5 @@ Approvals は、マージキューが作成するコミットを評価しませ
 | デフォルトブランチにマージできるすべての人 | ポリシーファイルを変更できます。ポリシーファイルは[保護されたファイル](https://code.claude.com/docs/ja/approvals-policy.md#protected-files)であり、これを変更するプルリクエストには書き込みアクセス権を持つ人が必要になる場合があります。その人はプルリクエストの作成者でもかまいません。[マシンユーザー](https://code.claude.com/docs/ja/approvals-policy.md#whether-a-pull-request’s-author-counts)は人としてカウントされます |
 | GitHub 組織内に `claude-config` リポジトリを作成できるすべての人、または[設定リポジトリ](https://code.claude.com/docs/ja/approvals-policy.md#organization-policy)のデフォルトブランチにプッシュできるすべての人 | 組織のルールを設定したり、`nested: bypass` でリポジトリのルールをバイパスしたりできます |
-| Claude 組織の Admin または Owner ロール | 別の設定リポジトリを選択したり、組織ポリシーをオフにしたりできます |
+| Claude 組織の Owner ロール | 別の設定リポジトリを選択したり、組織ポリシーをオフにしたりできます |
 | GitHub リポジトリの管理者 | リポジトリ自体のブランチルールで **Claude Approvals** チェックの必須化をやめられます |
 | チェックを必須にしているすべてのルールをバイパスできる人 | チェックを無視してマージできます |
```

</details>

<details>
<summary>approvals-policy-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-policy-ja.md b/docs-ja/pages/approvals-policy-ja.md
index 3e816c5..6b887e8 100644
--- a/docs-ja/pages/approvals-policy-ja.md
+++ b/docs-ja/pages/approvals-policy-ja.md
@@ -41,5 +41,5 @@ rules:
     override:
       - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }
-  - purpose: "A change to the review rules takes two people."
+  - purpose: "A change in a .claude folder takes two people."
     paths: ["**/.claude/**"]
     nested: inherit
@@ -143,5 +143,5 @@ rules:
 ### `if`
 
-条件は `true`、`false`、または左側にファクト名か分類器名を置いた 1 つの二重引用符付き文字列（`"pr/files_changed > 50"` など）として記述します。ルールに `if` を指定する場合は、同じパスに対して `if` のない別のルールを残しておいてください。`if` が false の間、それを持つルールは適用されません。ファイルをカバーするルールがあるのに適用されるルールが 1 つもない場合、[Claude Approvals チェックは失敗します](#how-rules-combine-into-one-verdict)。
+条件は `true`、`false`、または左側にファクト名か分類器名を置いた 1 つの二重引用符付き文字列（`"pr/files_changed > 50"` など）として記述します。
 
 * **演算子**: `=`、`!=`、`<`、`<=`、`>`、`>=`
@@ -156,12 +156,27 @@ rules:
 | :- | :- | :- |
 | `pr/files_changed`、`pr/files_added`、`pr/files_removed` | `"pr/files_changed > 50"` | プルリクエスト全体での件数 |
-| `pr/diff_lines` | `"pr/diff_lines <= 20"` | プルリクエスト全体で変更された行 |
+| `pr/diff_lines` | `"pr/diff_lines <= 20"` | プルリクエスト全体で変更された行。画像などのバイナリファイルが 1 つあるだけで、設定したどの数値よりも件数が大きくなることがある |
 | `rule/files_changed`、`rule/files_added`、`rule/files_removed` | `"rule/files_changed = pr/files_changed"` | このルールの `paths` に一致するファイルの中での件数 |
 | `pr/authors` | `"ALL pr/authors = bot:dependabot"` | コミットを作成またはプッシュしたアカウント、およびプルリクエストを作成したアカウント |
 | `pr/opened_by` | `"pr/opened_by = acme/release"` | プルリクエストを作成したアカウント。bot のプルリクエストに他の誰かがプッシュすると、`pr/opened_by = bot:dependabot` に対する上書きは、ルールが求めるものを引き下げなくなる |
-| `pr/approved_by` | `"ANY pr/approved_by = acme/security"` | 現在の差分を承認した、書き込み権限を持つ人。作成者と bot は含まれない。`ANY` や `ALL` なしで `= empty` と `!= empty` も使用できる |
+| `pr/approved_by` | `"ANY pr/approved_by = acme/security"` | 現在の差分を承認した、書き込みアクセス権を持つアカウント（作成者と Claude を除く）。ボットは、条件の右側にある[ユーザーリスト](#people-lists)に含まれている場合にのみカウントされます。`ANY` や `ALL` を付けずに `= empty` と `!= empty` も指定できます |
 | `pr/base` | `"pr/base = 'release/**'"` | プルリクエストの対象ブランチ |
 | `settings/repo_visibility` | `"settings/repo_visibility = public"` | リポジトリの可視性: `public`、`internal`、`private` のいずれか。 |
```

</details>

<details>
<summary>approvals-pull-requests-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-pull-requests-ja.md b/docs-ja/pages/approvals-pull-requests-ja.md
index fc31d72..14ccc0f 100644
--- a/docs-ja/pages/approvals-pull-requests-ja.md
+++ b/docs-ja/pages/approvals-pull-requests-ja.md
@@ -43,5 +43,5 @@ Approvals は、プッシュや承認などのイベントの後にプルリク
 | タイトル | 対応 |
 | :- | :- |
-| **Waiting on human review from any person (1/2)** | 書き込みアクセス権を持つ人に承認を依頼します。数字は、これまでにカウントされた承認の数と、ポリシーが求める承認の数です。通常、作成者はすでに[1 人としてカウントされています](https://code.claude.com/docs/ja/approvals-policy.md#whether-a-pull-request’s-author-counts)。「any person」の部分には、ルールが求める人やチームの名前が入ることもあれば、誰の名前も入らないこともあります |
+| **Waiting on human review from any person (1/2)** | 書き込みアクセス権を持つ人に承認を依頼します。数字は、これまでにカウントされた承認の数と、ポリシーが求める承認の数です。通常、作成者はすでに[1 人としてカウントされています](https://code.claude.com/docs/ja/approvals-policy.md#whether-a-pull-request’s-author-counts)。タイトルでは「from any person」が省略されることや、ルールが求める人やチームの名前が示されることもあります。タイトルに「any person」がなく人やチームの名前が示されている場合、数字はその人たちの承認のみをカウントします |
 | **Claude's approval still stands; dismiss it** | [Claude のレビューを却下する](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/dismissing-a-pull-request-review)か、そのブランチでレビューを却下できる人に依頼します。GitHub が Approvals によるレビューの却下を許可しませんでした |
 
```

</details>

<details>
<summary>approvals-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-setup-ja.md b/docs-ja/pages/approvals-setup-ja.md
index 9b4087b..271e666 100644
--- a/docs-ja/pages/approvals-setup-ja.md
+++ b/docs-ja/pages/approvals-setup-ja.md
@@ -58,5 +58,5 @@ rules:
     override:
       - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }
-  - purpose: "A change to the review rules takes two people."
+  - purpose: "A change in a .claude folder takes two people."
     paths: ["**/.claude/**"]
     nested: inherit
@@ -81,5 +81,5 @@ rules:
     verdict: { claude: comments, seats: 2 }
     advisory: [claude/code_review]
-  - purpose: "A change to the review rules takes two people."
+  - purpose: "A change in a .claude folder takes two people."
     paths: ["**/.claude/**"]
     nested: inherit
@@ -136,4 +136,6 @@ observe モードで表示される **Claude Approvals** チェックのタイ
 **3. GitHub で Claude Approvals を必須にする**
 
+チェックを必須にするのは、デフォルトブランチに[ルートポリシーファイル](https://code.claude.com/docs/ja/approvals-policy.md#where-to-put-a-policy-file)があるリポジトリ、または[組織ポリシー](https://code.claude.com/docs/ja/approvals-policy.md#organization-policy)のルールに一致するリポジトリのみにしてください。それ以外のリポジトリでは、必須チェックがマージをブロックする可能性があります。
+
 デフォルトブランチと列挙した各ブランチについて、[ステータスチェックのパスを必須にし](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)、**Claude Approvals** を追加します。そのソースとして、チェックを報告した Claude アプリを選択します。
 
```

</details>

<details>
<summary>approvals-troubleshooting-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-troubleshooting-ja.md b/docs-ja/pages/approvals-troubleshooting-ja.md
index 95db23a..25bff0c 100644
--- a/docs-ja/pages/approvals-troubleshooting-ja.md
+++ b/docs-ja/pages/approvals-troubleshooting-ja.md
@@ -62,7 +62,7 @@ GitHub は、組織の IP 許可リストに含まれていないアドレスか
 ## レビュースレッドを解決しても Approvals が合格しない
 
-ポリシーの [`findings`](https://code.claude.com/docs/ja/approvals-policy#findings) リストに自分の名前が含まれているか確認します。
+レビュースレッドを解決しても **Claude Approvals** チェックが合格しない場合は、ポリシーの [`findings`](https://code.claude.com/docs/ja/approvals-policy#findings) リストに自分の名前が含まれているか確認します。指摘事項をクローズするには、修正をプッシュするか、リストに含まれる人にスレッドの解決を依頼します。
 
-自分による解決がカウントされない場合は、修正をプッシュするか、リストに含まれる人にスレッドの解決を依頼します。
+リストを追加または変更するには、[`findings` キー](https://code.claude.com/docs/ja/approvals-policy#findings)を編集して変更をマージします。マージから 5 分後、スレッドがまだ解決済みの場合は再オープンし、リストに含まれる人に解決してもらいます。それでもチェックが合格しない場合は、修正をプッシュします。
 
 ## Approvals は合格したが GitHub がまだマージをブロックしている
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-17</summary>

**変更ファイル:**

```
 docs-ja/pages/admin-setup-ja.md                    |   2 +-
 docs-ja/pages/advisor-ja.md                        |   2 +-
 docs-ja/pages/agent-teams-ja.md                    |   8 +-
 docs-ja/pages/agent-view-ja.md                     |   4 +-
 docs-ja/pages/analytics-ja.md                      |   2 +-
 docs-ja/pages/artifacts-ja.md                      |  20 +-
 docs-ja/pages/authentication-ja.md                 |  18 +-
 docs-ja/pages/auto-mode-classifier-billing-ja.md   |  19 +-
 docs-ja/pages/auto-mode-config-ja.md               |   4 +-
 docs-ja/pages/champion-kit-ja.md                   |   2 +-
 docs-ja/pages/changelog.md                         |  98 ++++++++
 docs-ja/pages/checkpointing-ja.md                  |   2 +-
 docs-ja/pages/chrome-ja.md                         |   2 +-
 docs-ja/pages/claude-apps-gateway-config-ja.md     |   4 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |   6 +-
 docs-ja/pages/claude-code-on-the-web-ja.md         |  20 +-
 docs-ja/pages/claude-platform-on-aws-ja.md         |   6 +-
 docs-ja/pages/claude-projects-ja.md                |  14 +-
 docs-ja/pages/cli-reference-ja.md                  |   4 +-
 docs-ja/pages/cloud-environments-ja.md             |  68 +++++-
 docs-ja/pages/code-mode-ja.md                      |   2 +-
 docs-ja/pages/code-review-local-ja.md              |  17 +-
 docs-ja/pages/commands-ja.md                       |  44 ++--
 docs-ja/pages/common-workflows-ja.md               |   6 +-
 docs-ja/pages/computer-use-ja.md                   |   2 +-
 docs-ja/pages/costs-ja.md                          |   8 +-
 docs-ja/pages/cross-session-messaging-ja.md        |   8 +-
 docs-ja/pages/desktop-ja.md                        | 181 +++++++++-----
 docs-ja/pages/desktop-quickstart-ja.md             |   4 +-
 docs-ja/pages/desktop-scheduled-tasks-ja.md        |  19 +-
 docs-ja/pages/desktop-ssh-admin-ja.md              |  10 +-
 docs-ja/pages/desktop-ssh-ja.md                    |  36 +--
 docs-ja/pages/desktop-ssh-troubleshooting-ja.md    |  13 +-
 docs-ja/pages/desktop-wsl-ja.md                    |   9 +-
 docs-ja/pages/env-vars-ja.md                       |  30 ++-
 docs-ja/pages/errors-ja.md                         | 129 ++++++----
 docs-ja/pages/eval-builder-ja.md                   |   2 +-
 docs-ja/pages/fast-mode-ja.md                      |   2 +-
 docs-ja/pages/feature-availability-ja.md           |  20 +-
 docs-ja/pages/features-overview-ja.md              |   2 +-
 docs-ja/pages/github-enterprise-server-ja.md       |   2 +-
 docs-ja/pages/headless-ja.md                       |   4 +-
 docs-ja/pages/hipaa-setup-ja.md                    |  65 ++++-
 docs-ja/pages/hooks-guide-ja.md                    |   3 +-
 docs-ja/pages/hooks-ja.md                          |  50 ++--
 docs-ja/pages/interactive-mode-ja.md               |  22 +-
 docs-ja/pages/keybindings-ja.md                    |   8 +-
 docs-ja/pages/large-codebases-ja.md                |   6 +-
 docs-ja/pages/llm-gateway-connect-ja.md            |   2 +-
 docs-ja/pages/llm-gateway-protocol-ja.md           |  23 +-
 docs-ja/pages/llm-gateway-rollout-ja.md            |   2 +-
 docs-ja/pages/managed-mcp-ja.md                    |   2 +
 docs-ja/pages/managed-settings-ja.md               |   4 +-
 docs-ja/pages/mcp-ja.md                            |  53 +++--
 docs-ja/pages/memory-ja.md                         |   6 +-
 docs-ja/pages/model-config-ja.md                   |  26 +-
 docs-ja/pages/monitoring-usage-ja.md               |  49 ++--
 docs-ja/pages/network-config-ja.md                 |  29 ++-
 docs-ja/pages/permission-modes-ja.md               |  55 +++--
 docs-ja/pages/permissions-ja.md                    |  17 +-
 docs-ja/pages/platforms-ja.md                      |   2 +-
 docs-ja/pages/plugin-evals-ja.md                   |   3 +-
 docs-ja/pages/pr-steward-pull-requests-ja.md       |   2 +-
 docs-ja/pages/prompt-caching-ja.md                 |   2 +-
 docs-ja/pages/remote-control-ja.md                 |  24 +-
 docs-ja/pages/routines-ja.md                       |  16 +-
 docs-ja/pages/sandbox-admin-config-ja.md           |   2 +-
 docs-ja/pages/sandbox-environments-ja.md           |   2 +-
 docs-ja/pages/sandbox-reference-ja.md              |   4 +-
 docs-ja/pages/sandbox-setup-ja.md                  |   2 -
 docs-ja/pages/sandbox-troubleshooting-ja.md        |   1 +
 docs-ja/pages/security-guidance-ja.md              |   2 +-
 .../pages/self-hosted-environments-deploy-ja.md    |   6 +-
 .../self-hosted-environments-quickstart-ja.md      |  15 +-
 docs-ja/pages/server-managed-settings-ja.md        |   4 +-
 docs-ja/pages/sessions-ja.md                       |   4 +
 docs-ja/pages/settings-ja.md                       |   4 +-
 docs-ja/pages/settings-reference-ja.md             |  59 +++--
 docs-ja/pages/setup-ja.md                          |  12 +-
 docs-ja/pages/ship-command-ja.md                   | 263 +++++++++++----------
 docs-ja/pages/ship-command-troubleshooting-ja.md   | 131 +++++++---
 docs-ja/pages/skills-ja.md                         |  29 ++-
 docs-ja/pages/statusline-ja.md                     |   5 +-
 docs-ja/pages/sub-agents-ja.md                     |  21 +-
 docs-ja/pages/terminal-config-ja.md                |   4 +-
 docs-ja/pages/tools-reference-ja.md                |  23 +-
 docs-ja/pages/troubleshoot-install-ja.md           |   2 +-
 docs-ja/pages/troubleshooting-ja.md                |   2 +-
 docs-ja/pages/ultrareview-ja.md                    |  19 +-
 docs-ja/pages/vs-code-guide-ja.md                  |   8 +-
 docs-ja/pages/web-quickstart-ja.md                 |  19 +-
 docs-ja/pages/worktrees-ja.md                      |   2 +-
 92 files changed, 1273 insertions(+), 698 deletions(-)
```

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index cc693ce..cb5c6f8 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -213,5 +213,5 @@ Team、Enterprise、Claude API、およびクラウドプロバイダープラ
 | データ使用ポリシー | Anthropic が収集する内容、保持期間、トレーニングに使用されない内容 | [データ使用](https://code.claude.com/docs/ja/data-usage.md) |
 | Zero Data Retention（ZDR） | リクエスト完了後は何も保存されません。Claude for Enterprise の適格なアカウントで利用可能 | [ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md) |
-| HIPAA 設定 | HIPAA が有効になっている Claude for Enterprise の組織向け。Claude Code の一部の機能は無効になり、その他の機能はデフォルトで無効になります | [HIPAA 対応組織向けに Claude Code をセットアップする](https://code.claude.com/docs/ja/hipaa-setup.md) |
+| HIPAA 設定 | HIPAA が有効になっている Claude for Enterprise の組織向け。Claude Code の一部の機能は無効になり、別の一部の機能はデフォルトで無効になります | [HIPAA 対応組織向けに Claude Code をセットアップする](https://code.claude.com/docs/ja/hipaa-setup.md) |
 | セキュリティアーキテクチャ | ネットワークモデル、暗号化、認証、監査証跡 | [セキュリティ](https://code.claude.com/docs/ja/security.md) |
 
```

</details>

<details>
<summary>advisor-ja.md</summary>

```diff
diff --git a/docs-ja/pages/advisor-ja.md b/docs-ja/pages/advisor-ja.md
index 42d492b..ca9b47a 100644
--- a/docs-ja/pages/advisor-ja.md
+++ b/docs-ja/pages/advisor-ja.md
@@ -111,5 +111,5 @@ Claude Code はアドバイザーの役割における能力に基づいてモ
 Fable 5.2 には Claude Code v2.1.321 以降が必要で、Fable 5.1 には v2.1.257 以降が必要です。Fable モデルには [Fable アクセス](https://code.claude.com/docs/ja/model-config.md#work-with-fable) が必要です。Opus 4.7 または Opus 4.8 のメインモデルに対して Sonnet 5.5 をアドバイザーとして使用するには、Claude Code v2.1.287 以降が必要です。Haiku 5.5 をメインモデルまたはアドバイザーとして使用するには、Claude Code v2.1.293 以降が必要です。
 
-アドバイザーを `fable`、`opus`、または `sonnet` として設定します。これらのエイリアスは Claude Code の各モデルファミリーの[組み込みデフォルトバージョン](https://code.claude.com/docs/ja/model-config.md#model-aliases)に解決され、新しい Claude Code リリースで進化します。`claude-opus-5-5` や `claude-haiku-5-5` などの完全なモデル ID を渡すこともできます。Haiku 4.5 はアドバイザーを呼び出すことはできますが、アドバイザーとして機能することはできません。
+アドバイザーを `fable`、`opus`、または `sonnet` として設定します。これらのエイリアスは、各モデルファミリーにおける Claude Code の[デフォルトバージョン](https://code.claude.com/docs/ja/model-config.md#model-aliases)に解決されます。`claude-opus-5-5` や `claude-haiku-5-5` などの完全なモデル ID を渡すこともできます。Haiku 4.5 はアドバイザーを呼び出すことはできますが、アドバイザーとして機能することはできません。
 
 サブエージェントは設定されたアドバイザーを継承し、独自のモデルに対して同じペアリングチェックを適用します。
```

</details>

<details>
<summary>agent-teams-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-teams-ja.md b/docs-ja/pages/agent-teams-ja.md
index 9137c87..1bbbc96 100644
--- a/docs-ja/pages/agent-teams-ja.md
+++ b/docs-ja/pages/agent-teams-ja.md
@@ -105,5 +105,5 @@ Claude は時々、チームを作成する代わりに [サブエージェン
 
 * **In-process**：すべてのチームメンバーがメインターミナル内で実行されます。エージェントパネルで上下矢印キーを使用してチームメンバーを選択し、Enter キーを押してそれを表示して、直接メッセージを入力してください。任意のターミナルで動作します。
-* **分割ペイン**：各チームメンバーが独自のペインを取得します。すべてのチームメンバーの出力を一度に表示でき、ペインをクリックして直接対話できます。tmux または iTerm2 が必要です。
+* **分割ペイン**：各チームメンバーが独自のペインを取得します。すべてのチームメンバーの出力を一度に表示でき、ペインに切り替えて直接対話できます。tmux または iTerm2 が必要です。Windows では、[WSL](https://code.claude.com/docs/ja/setup.md#install-in-wsl) 内で Claude Code と tmux を実行してください。
 
 > [!NOTE]
@@ -142,5 +142,5 @@ tmux 内または iTerm2 で `claude` を実行し、Claude にチームメイ
 iTerm2 で `it2` のセットアッププロンプトが表示された場合は、**Install it2 now** を選択すると、iTerm2 ウィンドウでペインが開きます。
 
-Claude Code を tmux でも iTerm2 でもない環境で実行する場合、または iTerm2 ウィンドウでペインが開かない場合は、`teammateMode` を再度変更してください。
+macOS、Linux、または WSL 上で tmux と iTerm2 の外部で Claude Code を実行する場合、または iTerm2 ウィンドウでペインが開かない場合は、`teammateMode` 設定を再度変更してから再起動してください。
 
 * **tmux と iTerm2 の外部**：tmux がインストールされている状態で、`teammateMode` を `"tmux"` に設定してください。ペインは別の tmux セッションで開きます。それらを確認するには、Claude Code プロンプトの `View teammates` 行からコマンドをコピーし、2 つ目のターミナルでそのコマンドを実行してください。
@@ -270,5 +270,5 @@ Claude は、後でメッセージを送れるように、通常のサブエー
 各エージェントのメールボックスは、`~/.claude/teams/{team-name}/inboxes/{agent-name}.json` にある JSON ファイルです。Claude Code はメールボックスファイルを読み込む際に、すべてのエントリを検証します。メッセージ形式に一致しないエントリはエラーとして報告され、ファイルから削除されます。有効なメッセージは引き続き配信されます。
 
-Claude Code は、受信者のメールボックスファイルへの書き込みが成功した場合にのみ、メッセージを送信済みとして報告します。これは、メッセージがプレーンテキストであっても、プラン承認やシャットダウン要求などの構造化プロトコルメッセージであっても同様です。ディスクがいっぱいである、メールボックスディレクトリに書き込めないなどの理由で書き込みが失敗した場合、送信側のエージェントはエラーを受け取り、何も送信されません。エラーメッセージと復旧手順については、[チームメイトの受信箱への書き込みに失敗した場合](https://code.claude.com/docs/ja/errors.md#failed-to-write-to-a-teammate-inbox)を参照してください。
+Claude Code は、受信者のメールボックスファイルへの書き込みが成功した場合にのみ、メッセージを送信済みとして報告します。これは、メッセージがプレーンテキストであっても、プラン承認やシャットダウン要求などの構造化プロトコルメッセージであっても同様です。ディスクがいっぱいである、メールボックスディレクトリに書き込めないなどの理由で書き込みが失敗した場合、送信側のエージェントはエラーを受け取り、何も送信されません。エラーメッセージと復旧手順については、[Failed to write to a teammate's inbox](https://code.claude.com/docs/ja/errors.md#failed-to-write-to-a-teammate-inbox) を参照してください。
 
 Claude Code はタスクの依存関係を自動的に管理します。他のタスクが依存しているタスクをチームメイトが完了すると、ユーザーが何も操作しなくても、依存しているタスクのブロックが解除されます。
@@ -460,5 +460,5 @@ Claude にチームメンバーを生成するよう指示した後、チーム
 * アイドル状態で消えたチームメンバー行は停止されていなく、非表示になっています。アイドル行はパネル全体がアイドル状態になってから 30 秒後に非表示になり、チームメンバーの次のターンで再表示されます。3 人を超えるチームメンバーがアイドル状態の場合、余剰行は `N idle agents` という 1 つの行に折りたたまれ、Enter キーで展開されます。チームメンバーに名前でメッセージを送信して、非表示の行を戻してください。
 * Claude に提供したタスクがチームを必要とするほど十分複雑であることを確認してください。Claude はタスクに基づいてチームメンバーを生成するかどうかを決定します。
-* 明示的に分割ペインをリクエストした場合は、tmux がインストールされ、PATH で利用可能であることを確認してください。
+* 明示的に分割ペインをリクエストした場合は、macOS、Linux、または WSL で tmux がインストールされ、PATH で利用可能であることを確認してください。
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index be7ba42..19e6a1e 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -782,5 +782,5 @@ claude agents --settings ./ci-settings.json --add-dir ../shared-lib
 | `claude stop <id>` | セッションを停止する。`claude kill` も受け入れます |
 | `claude respawn <id>` | セッションを再開する。実行中または停止状態のセッションを再開します。例えば、更新された Claude Code バイナリを取得するため。保存された会話があるセッションはその会話を再開します |
-| `claude respawn --all` | すべての実行中のセッションを再開する。例えば、すべてのセッションを一度に更新された Claude Code バイナリに移動するため |
+| `claude respawn --all` | 実行中のセッションを再開する。例えば、セッションを更新された Claude Code バイナリに移動するため |
 | `claude rm <id>` | セッションをリストから削除します。削除が安全な場合、Claude が作成した worktree も削除します。Claude Code が worktree を理由にセッションの削除を拒否した場合は、[Claude Code が拒否した後にセッションを削除する](#delete-a-session-after-claude-code-refuses)を参照してください。会話トランスクリプトはローカルマシンに保存され、`claude --resume` を通じて利用可能なままです |
 | `claude rm <id> --discard-unpushed <commit>@<worktree-id>` | プッシュされていないコミットを理由に Claude Code が拒否した後、セッションの削除を再試行し、その worktree を破棄します。このコマンドを提示する `claude rm` のメッセージからコマンドをコピーしてください。[Worktree has commits that are not pushed anywhere](https://code.claude.com/docs/ja/errors.md#worktree-has-commits-that-are-not-pushed-anywhere) を参照してください。v2.1.260 以降が必要です |
@@ -922,5 +922,5 @@ Claude はこの通知を確認して自動的に返信します。Claude の返
   セッションの保存された会話を再開するには、行で `Enter` を押し、フッターに `resume this session` が表示されたらもう一度 `Enter` を押します。セッションに返信するか、`claude attach <id>` を実行することもできます。
 
-[トランスクリプトクリーンアップ](https://code.claude.com/docs/ja/settings-reference.md#cleanupperioddays)が停止したセッションの保存された会話を削除した場合、Claude Code は行を開くことを拒否します。メッセージは再開するものがないことを示しています。`claude rm <id>` は行を削除し（ただし [Claude Code が拒否する](#what-deleting-a-session-removes)場合を除きます）、`claude respawn <id>` は元のプロンプトを再度実行します。[このセッションの保存された会話はディスク上にもはやありません](https://code.claude.com/docs/ja/errors.md#this-sessions-saved-conversation-is-no-longer-on-disk)を参照してください。
+[トランスクリプトクリーンアップ](https://code.claude.com/docs/ja/settings-reference.md#cleanupperioddays)が停止したセッションの保存された会話を削除した場合、Claude Code は行を開くことを拒否します。メッセージは再開するものがないことを示しています。`claude rm <id>` は行を削除し（ただし [Claude Code が拒否する](#what-deleting-a-session-removes)場合を除きます）、`claude respawn <id>` は元のプロンプトを再度実行します。[This session's saved conversation is no longer on disk](https://code.claude.com/docs/ja/errors.md#this-sessions-saved-conversation-is-no-longer-on-disk) を参照してください。
 
 ### セッションを開くと、会話が既に開いていると表示される
```

</details>

<details>
<summary>analytics-ja.md</summary>

```diff
diff --git a/docs-ja/pages/analytics-ja.md b/docs-ja/pages/analytics-ja.md
index 1bbc1e2..45dc9e3 100644
--- a/docs-ja/pages/analytics-ja.md
+++ b/docs-ja/pages/analytics-ja.md
@@ -180,5 +180,5 @@ Enterprise プランでは、[Claude Enterprise Analytics API](https://platform.
 ## API カスタマー向けの分析にアクセスする
 
-Claude Console を使用している API カスタマーは、[platform.claude.com/claude-code](https://platform.claude.com/claude-code) で分析にアクセスできます。ダッシュボードにアクセスするには UsageView 権限が必要です。これは Developer、Billing、Admin、Owner、Primary Owner ロールに付与されます。日次のユーザーごとのメトリクスをプログラムで取得するには、Admin API キーを使用して [Claude Code Analytics API](https://platform.claude.com/docs/ja/build-with-claude/claude-code-analytics-api) を使用してください。
+Claude Console を使用している API カスタマーは、[platform.claude.com/claude-code](https://platform.claude.com/claude-code) で分析にアクセスできます。Developer、Billing、Admin、Owner、Primary Owner ロールがダッシュボードを開くことができます。日次のユーザーごとのメトリクスをプログラムで取得するには、Admin API キーを使用して [Claude Code Analytics API](https://platform.claude.com/docs/ja/build-with-claude/claude-code-analytics-api) を使用してください。
 
 > [!NOTE]
```

</details>

<details>
<summary>artifacts-ja.md</summary>

```diff
diff --git a/docs-ja/pages/artifacts-ja.md b/docs-ja/pages/artifacts-ja.md
index 0a2ef2e..841e507 100644
--- a/docs-ja/pages/artifacts-ja.md
+++ b/docs-ja/pages/artifacts-ja.md
@@ -270,5 +270,5 @@ Add a button that downloads this table as a CSV file.
 Claude はダウンロード機能を公開の一部として宣言します。
 
-Team または Enterprise の組織内のユーザーがファイルを保存できるようにするには、[共有ダイアログ](#share-an-artifact)で **Viewer** より上のロール（**Commenter** など）を付与してください。公開リンクによるアクセスしか持たない組織外のユーザーは、ファイルを保存できません。
+Team または Enterprise の組織内のユーザーは、**Viewer** ロールであっても、共有されたほとんどのアーティファクトからファイルを保存できます。このロールのユーザーがファイルを保存できない場合は、[共有ダイアログ](#share-an-artifact)で **Commenter** などのより上位のロールを付与してみてください。公開リンクによるアクセスしか持たない組織外のユーザーは、ページのダウンロードコントロールを使用できません。
 
 ## 構築できるもの
@@ -388,5 +388,5 @@ README などのコードベースに属するドキュメントはファイル
 **1. アーティファクトのリンクを見つける**
 
-claude.ai で [**Settings > Design systems**](https://claude.ai/settings/design-systems) を開き、デザインシステムを選択して、アーティファクトのリンクをコピーします。デザインシステムが見つからない場合、または **Standalone** のタグが付いている場合、次の手順はオーナーによって異なります：
+claude.ai で [**Design systems** 設定](https://claude.ai/settings/design-systems)を開き、デザインシステムを選択して、アーティファクトのリンクをコピーします。デザインシステムが見つからない場合、または **Standalone** のタグが付いている場合、次の手順はオーナーによって異なります：
 
 * **ユーザー本人がオーナーの場合**：[移行できるかどうかとその方法](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)を確認してから、この手順を繰り返します。
@@ -399,9 +399,9 @@ claude.ai で [**Settings > Design systems**](https://claude.ai/settings/design-
 **3. 同期を開始する**
 
-`/design-sync` を実行します。Claude は最初に古いデザインシステムを検索するため、`/design-login` の入力など、求められたサインインや同意の手順を完了してください。
+`/design-sync` を実行します。
 
 **4. アーティファクトのリンクを Claude に渡す**
 
-Claude がスタンドアロンのプロジェクトにアクセスできないと報告し、同期先を尋ねてきたら、アーティファクトのリンクで回答します。質問されずに同期が停止した場合は、[`/design-sync` の要件](#design-sync-requirements)を確認してください。
+Claude が同期先を尋ねてきたら、アーティファクトのリンクで回答します。質問されずに同期が停止した場合は、[`/design-sync` の要件](#design-sync-requirements)を確認してください。
 
 **5. ファイルを確認して承認する**
```

</details>

<details>
<summary>authentication-ja.md</summary>

```diff
diff --git a/docs-ja/pages/authentication-ja.md b/docs-ja/pages/authentication-ja.md
index 3e7e184..168bf30 100644
--- a/docs-ja/pages/authentication-ja.md
+++ b/docs-ja/pages/authentication-ja.md
@@ -141,4 +141,6 @@ API キーを作成しなくても Console アカウントにサインインで
 * マシン上に管理設定ファイル、MDM プロファイル、キャッシュされたサーバー管理設定などの管理設定ソースが存在しますが、Claude Code が [それを読み取ることができず](https://code.claude.com/docs/ja/managed-settings.md#invalid-entries-in-managed-settings)、他の管理ソースがポリシーを提供していない
 
+組織が [API キーなしのサインインをオフにしている](#turn-off-sign-ins-without-an-api-key)場合は、`/login` プロンプトで **Create an API key** を選択してください。
+
 キーなしでサインインする前に `ANTHROPIC_API_KEY` を設定解除してください。
 
@@ -151,4 +153,18 @@ API キーを作成しなくても Console アカウントにサインインで
 プロファイルに関するその他すべてのことがこのサインインに適用されます。これには、他の認証情報に対するランク付け、`/status` で取得される `Profile` 行、および claude.ai ログインが必要な機能が含まれます。[Anthropic プロファイルとフェデレーション認証情報](#anthropic-profiles-and-federation-credentials)を参照してください。
 
+#### API キーなしのサインインをオフにする
+
+開発者が Console で Claude Code にサインインする際に、API キーの使用を必須にできます。Claude Console 組織の [Security](https://platform.claude.com/settings/security) ページで、**Allow signing in to apps without an API key** をオフにします。その組織で [Admin ロール](https://platform.claude.com/docs/en/manage-claude/admin-api#organization-roles-and-permissions)が必要です。
+
+オフにする前に、影響を受ける開発者への準備を行ってください。
+
+* **Console で Claude Code にサインインする開発者**: Security ページで、**Allow creating new API keys** 設定がオンになっていることを確認します。各開発者に [API キーを作成できるロール](#claude-console-authentication)を付与します。Console 組織へのサインインを続けるには、開発者にこの両方が必要です。
+* **他のアプリを使用するユーザー**: API キーなしのサインインをオフにすると、[`ant auth login`](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/authentication) と、Console アカウントでの Claude Desktop へのサインインも停止します。[`ant` で API キーを使用](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/authentication#api-key)し、[API キーで Claude Desktop を設定](https://claude.com/docs/third-party/claude-desktop/claude-api)してもらってください。
+
+オフにした後は、以下のようになります。
+
+* **新規サインイン**: 開発者は `/login` プロンプトで **Create an API key** を選択するか、VS Code で API キーを作成するオプションを選択します。代わりに **Sign in with your Console account** を選択すると、サインインは失敗します。`This organization doesn't allow signing in without an API key. Use an API key, or ask an admin.` と表示される場合があります。
+* **[API キーなし](#sign-in-without-an-api-key)の既存のサインイン**: ほとんどは 8 時間以内に終了しますが、それより長く続くものもあります。開発者をより早く API キーに移行するには、`/logout` で、または `ant auth login` でサインインを作成した場合は `ant auth logout` でログアウトしてもらいます。その後、`/login` を実行して **Create an API key** を選択してもらいます。
+
 #### 管理対象マシンでキーレスサインインの提供を停止する
 
```

</details>

<details>
<summary>auto-mode-classifier-billing-ja.md</summary>

```diff
diff --git a/docs-ja/pages/auto-mode-classifier-billing-ja.md b/docs-ja/pages/auto-mode-classifier-billing-ja.md
index ec11d83..779a86c 100644
--- a/docs-ja/pages/auto-mode-classifier-billing-ja.md
+++ b/docs-ja/pages/auto-mode-classifier-billing-ja.md
@@ -15,5 +15,5 @@ agent:
 > Claude Code の auto モードで表示される、このセッションは対象外であるという通知を解決します：その意味、表示される理由、対処方法。
 
-[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、シェルコマンドやネットワークリクエストなどのアクションが実行される前に、分類器がそれらをチェックします。[サーバー側のチェックが有効](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)な環境では、サーバーがセッション自体のモデルリクエストの一部としてこれらのチェックを実行します。
+[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、シェルコマンドやネットワークリクエストなどのアクションが実行される前に、分類器がそれらをチェックします。[サーバー側のチェックが有効](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)な環境では、サーバーがセッション自体のモデルリクエストの一部としてこれらのチェックの大部分を実行します。
 
 この通知は、サーバーのチェックがセッションに届いていないため、Claude Code が代わりに独自の分類器リクエストを行っていることを意味します：
@@ -33,14 +33,21 @@ We're changing auto mode to no longer charge for classifier requests in Claude C
 * **Enter** で続行します。保留中のアクションとセッションの残りの部分では Claude Code 独自の分類器リクエストが使用され、これまでどおりトークン使用量として課金されます。ただし、[API がそれらの受け付けを停止している](#stop-approval-prompts-behind-a-gateway)場合を除きます。そのセッションでは通知は再び表示されません。通知にゲートウェイが示されていた場合、確認するとこのマシンでは 24 時間その通知が再表示されなくなります。示されていなかった場合は、次にセッションがフォールバックしたときに通知が再び表示されます。
 * **Esc** または **Ctrl+C** でキャンセル：保留されたアクションは実行されず、現在のターンが停止し、セッションは自動モードのままになります。何も記憶されないため、次のチェック済みアクションの前にダイアログが再度表示されます。
+* 代わりに auto モードの使用を停止するには、応答した後に `Shift+Tab` で権限モードを切り替えてください。
 
-代わりに自動モードの使用を停止するには、答えた後に `Shift+Tab` で権限モードを切り替えてください。
+[非対話モード](https://code.claude.com/docs/ja/headless.md)のように通知が応答を待てない場合、セッションは auto モードで続行されます。v2.1.337 以降では、[API が Claude Code 独自の分類器リクエストの受け付けを停止している](#stop-approval-prompts-behind-a-gateway)場合、Claude Code は auto モードがチェックするアクションを拒否することがあります。
 
-[非対話モード](https://code.claude.com/docs/ja/headless.md)のように通知が応答を待てない場合、セッションは auto モードで続行されます。`-p` を使用する場合は、stderr で通知のテキストを確認してください。`stream-json` 出力では、代わりに `system` 警告メッセージを確認してください。これは Agent SDK アプリケーションがメッセージストリームから読み取ることができます。ゲートウェイを示す通知を確認した後は、Claude Code はこのマシンで 24 時間、通知のテキストを省略することがあります。
+`-p` を使用する場合は、stderr で通知のテキストを確認してください。`stream-json` 出力では、通知は `system` 警告メッセージであり、Agent SDK アプリケーションはメッセージストリームからこれを読み取ることができます。ゲートウェイを示す通知を確認した後は、Claude Code はこのマシンで 24 時間、通知のテキストを省略することがあります。
 
 ## ゲートウェイ経由での承認プロンプトを止める
 
-auto モードのサーバー側チェックが対話型のターミナルセッションに届いておらず、かつ API が Claude Code のフォールバック分類器リクエストを受け付けなくなっている場合、auto モードがチェックするはずの各アクションをユーザーが承認することになります。プロンプトには `Auto mode can't check actions in this session, so this one needs your approval` と表示されます。
+サーバー側チェックがセッションに届いておらず、かつ API が Claude Code のフォールバック分類器リクエストを受け付けなくなっている場合、auto モードがチェックするはずのほとんどのアクションをユーザーが承認することになり、承認しない場合は拒否されます。ターミナルでは `Auto mode can't check actions in this session, so this one needs your approval` と表示されます。v2.1.337 以降では、VS Code パネルと Desktop の Code タブでも承認が求められます。
 
-プロンプトを止めるには、[セッションを対象にする](#make-the-session-eligible)で説明しているとおりにゲートウェイがサーバーのチェックをそのまま転送するよう設定し、Claude Code を再起動します。`/clear` だけでは不十分です。
+v2.1.337 以降では、`-p` での実行、バックグラウンドセッション、[エージェントチームのチームメイトの分割ペイン](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)、Desktop のルーティン、およびデフォルトでは Agent SDK において、Claude Code は承認を求める代わりにアクションを拒否します。また、`autoMode.soft_deny` または `autoMode.hard_deny` のルールが管理設定または `--settings` フラグから指定されている場合も、承認を求める代わりに拒否します。
+
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-16</summary>

**変更ファイル:**

```
 docs-ja/pages/admin-setup-ja.md                    |    6 +-
 docs-ja/pages/agent-teams-ja.md                    |   14 +-
 docs-ja/pages/agent-view-ja.md                     |    2 +-
 docs-ja/pages/amazon-bedrock-ja.md                 |    6 +-
 docs-ja/pages/artifacts-ja.md                      |    8 +-
 docs-ja/pages/authentication-ja.md                 |    2 +-
 docs-ja/pages/champion-kit-ja.md                   |   10 +-
 docs-ja/pages/changelog.md                         |  107 ++
 docs-ja/pages/channels-ja.md                       |    8 +-
 docs-ja/pages/channels-reference-ja.md             |    4 -
 docs-ja/pages/chrome-ja.md                         |    2 +-
 docs-ja/pages/claude-apps-gateway-config-ja.md     |   23 +-
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     |    6 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |   13 +-
 docs-ja/pages/claude-apps-gateway-on-aws-ja.md     |    2 +-
 docs-ja/pages/claude-code-on-the-web-ja.md         |    2 +-
 docs-ja/pages/cli-reference-ja.md                  |    2 +-
 docs-ja/pages/code-mode-ja.md                      |    2 +-
 docs-ja/pages/code-review-local-ja.md              |    4 +-
 docs-ja/pages/commands-ja.md                       |   11 +-
 docs-ja/pages/common-workflows-ja.md               |    2 +-
 docs-ja/pages/costs-ja.md                          |   54 +-
 docs-ja/pages/data-usage-ja.md                     |    2 +-
 docs-ja/pages/deep-links-ja.md                     |    2 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |   23 +-
 docs-ja/pages/desktop-ja.md                        | 1878 +++-----------------
 docs-ja/pages/desktop-quickstart-ja.md             |    2 +-
 docs-ja/pages/desktop-scheduled-tasks-ja.md        |    2 +-
 docs-ja/pages/desktop-ssh-admin-ja.md              |  551 +++++-
 docs-ja/pages/desktop-ssh-ja.md                    |  217 ++-
 docs-ja/pages/desktop-ssh-troubleshooting-ja.md    |  425 ++++-
 docs-ja/pages/devcontainer-ja.md                   |    6 +-
 docs-ja/pages/env-vars-ja.md                       |   25 +-
 docs-ja/pages/errors-ja.md                         |   75 +-
 docs-ja/pages/fast-mode-ja.md                      |    2 +-
 docs-ja/pages/feature-availability-ja.md           |    5 +-
 docs-ja/pages/fullscreen-ja.md                     |    2 +
 docs-ja/pages/gateways-ja.md                       |    4 +-
 docs-ja/pages/github-actions-cloud-providers-ja.md |    6 +-
 docs-ja/pages/glossary-ja.md                       |    4 +-
 docs-ja/pages/google-vertex-ai-ja.md               |    4 +-
 docs-ja/pages/headless-ja.md                       |    1 +
 docs-ja/pages/hipaa-setup-ja.md                    |   31 +-
 docs-ja/pages/hooks-ja.md                          |   15 +-
 docs-ja/pages/how-claude-code-works-ja.md          |    4 +-
 docs-ja/pages/interactive-mode-ja.md               |   10 +-
 docs-ja/pages/keybindings-ja.md                    |    3 +-
 docs-ja/pages/large-codebases-ja.md                |    2 +-
 docs-ja/pages/llm-gateway-connect-ja.md            |   16 +-
 docs-ja/pages/llm-gateway-protocol-ja.md           |   14 +-
 docs-ja/pages/llm-gateway-rollout-ja.md            |    2 +-
 docs-ja/pages/managed-settings-ja.md               |    6 +-
 docs-ja/pages/mcp-ja.md                            |   49 +-
 docs-ja/pages/memory-ja.md                         |   11 +-
 docs-ja/pages/model-config-ja.md                   |   18 +-
 docs-ja/pages/monitoring-usage-ja.md               |   39 +-
 docs-ja/pages/network-config-ja.md                 |    2 +-
 docs-ja/pages/permission-modes-ja.md               |   41 +-
 docs-ja/pages/platforms-ja.md                      |    2 +-
 docs-ja/pages/pr-steward-pull-requests-ja.md       |    4 +-
 docs-ja/pages/pr-steward-setup-ja.md               |    2 +-
 docs-ja/pages/prompt-caching-ja.md                 |    6 -
 docs-ja/pages/quickstart-ja.md                     |   10 +-
 docs-ja/pages/remote-control-ja.md                 |   29 +-
 docs-ja/pages/routines-ja.md                       |    2 +
 docs-ja/pages/sandbox-environments-ja.md           |    8 +-
 docs-ja/pages/security-guidance-ja.md              |    2 +-
 .../self-hosted-environments-configuration-ja.md   |   40 +-
 .../pages/self-hosted-environments-deploy-ja.md    |   47 +-
 docs-ja/pages/self-hosted-environments-ja.md       |    2 +-
 .../pages/self-hosted-environments-reference-ja.md |   16 +-
 docs-ja/pages/settings-ja.md                       |    6 +-
 docs-ja/pages/settings-reference-ja.md             |  130 +-
 docs-ja/pages/setup-ja.md                          |   19 +-
 docs-ja/pages/share-sessions-ja.md                 |    4 +-
 docs-ja/pages/skills-ja.md                         |   33 +-
 docs-ja/pages/statusline-ja.md                     |    2 +-
 docs-ja/pages/sub-agents-ja.md                     |    2 +-
 docs-ja/pages/terminal-config-ja.md                |    2 +-
 docs-ja/pages/tools-reference-ja.md                |  129 +-
 docs-ja/pages/troubleshoot-install-ja.md           |    2 +-
 docs-ja/pages/troubleshooting-ja.md                |    2 +-
 docs-ja/pages/ultrareview-ja.md                    |    2 -
 docs-ja/pages/voice-dictation-ja.md                |    2 +-
 docs-ja/pages/vs-code-guide-ja.md                  |    4 +-
 docs-ja/pages/vs-code-settings-ja.md               |    8 +-
 docs-ja/pages/web-quickstart-ja.md                 |    2 +-
 docs-ja/pages/worktrees-ja.md                      |    4 +-
 88 files changed, 2237 insertions(+), 2075 deletions(-)
```

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index ddaad9b..cc693ce 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -37,5 +37,5 @@ Claude Code は複数の API プロバイダーのいずれかを通じて Claud
 | プロバイダー | 選択する場合 |
 | :- | :- |
-| Claude for Teams / Enterprise | Claude Code と claude.ai を 1 つのシート単位のサブスクリプションで実行したい場合。実行するインフラストラクチャは不要です。これがデフォルトの推奨事項です。 |
+| Claude for Teams / Enterprise | Claude Code と claude.ai を 1 つのサブスクリプションにまとめたい場合。実行するインフラストラクチャは不要です。これがデフォルトの推奨事項です。 |
 | Claude Console | API ファーストまたは従量課金を希望する場合 |
 | Amazon Bedrock | 既存の AWS コンプライアンス制御と課金を継承したい場合 |
@@ -106,5 +106,5 @@ WSL 2 ユーティリティ VM 内のプロセスは、Windows 側のエンド
 | [管理ポリシーの CLAUDE.md](https://code.claude.com/docs/ja/memory.md#deploy-organization-wide-claude-md) | クライアントで強制されるルールではなく、組織全体で Claude に与える動作のガイダンス | 管理ポリシーのパスに置くファイル |
 | [MCP サーバーの制御](https://code.claude.com/docs/ja/managed-mcp.md) | ユーザーが追加または接続できる MCP サーバーを制限したり、固定のセットをデプロイしたり、各ユーザー自身のサーバーに加えてリモートサーバーを全ユーザーに提供したりします | `allowedMcpServers`、`deniedMcpServers`、`allowManagedMcpServersOnly`、`managedMcpServers`、またはデプロイされた `managed-mcp.json` ファイル |
-| [プラグインマーケットプレイスの制御](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install) | ユーザーが追加およびインストールできるマーケットプレイスソースを制限し、単一の実行のためにプラグイン、エージェント、MCP サーバーをサイドロードする CLI フラグを拒否します。[`command` プラグインソース](https://code.claude.com/docs/ja/plugins/marketplace-reference#command-plugin-source)をブロックし、ターミナルでどのマーケットプレイスのプラグインを提案できるかを許可リストで指定します | `strictKnownMarketplaces`、`blockedMarketplaces`、`disableSideloadFlags`、`disableCommandPluginSources`、`pluginSuggestionMarketplaces` |
+| [プラグインマーケットプレイスの制御](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install) | ユーザーが追加してインストール元にできるマーケットプレイスソースを制限し、単一の実行のためにプラグイン、エージェント、MCP サーバーをサイドロードする CLI フラグを拒否します。[`command` プラグインソース](https://code.claude.com/docs/ja/plugins/marketplace-reference#command-plugin-source)をブロックし、ターミナルでどのマーケットプレイスのプラグインを提案できるかを許可リストで指定します | `strictKnownMarketplaces`、`blockedMarketplaces`、`disableSideloadFlags`、`disableCommandPluginSources`、`pluginSuggestionMarketplaces` |
 | [カスタマイズのロックダウン](https://code.claude.com/docs/ja/settings-reference.md#strictpluginonlycustomization) | ユーザーおよびプロジェクトのソースからのスキル、エージェント、フック、MCP サーバーをブロックします。スキルをロックすると、[開発者が claude.ai で有効にしたスキル](https://code.claude.com/docs/ja/skills.md#where-synced-skills-load)の同期も停止します | `strictPluginOnlyCustomization` |
 | [claude.ai 同期の無効化](https://code.claude.com/docs/ja/settings-reference.md#syncclaudeaiskills) | 開発者が claude.ai で有効にした[スキル](https://code.claude.com/docs/ja/skills.md#how-synced-skills-behave)と[プラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)をターミナルセッションがダウンロードしないようにします。claude.ai で組織の **Plugins and skills** 設定をオフにすると、Claude Code は両方の同期を停止します。v2.1.273 以降では、同期済みのものも削除します。その設定をオンのままにしていずれかを停止するには、管理設定でそのキーを `false` に設定します | `syncClaudeAiSkills`、`syncClaudeAiPlugins` |
@@ -201,5 +201,5 @@ Team または Enterprise プランでは、[Owner](https://code.claude.com/docs
 | 分析ダッシュボード | Teams / Enterprise でのリーダーボード付き採用度と貢献度メトリクス、Console でのユーザーごとの使用状況と支出メトリクス | Teams / Enterprise は [claude.ai/analytics](https://claude.ai/analytics/claude-code)、Console は [platform.claude.com/claude-code](https://platform.claude.com/claude-code) | [分析](https://code.claude.com/docs/ja/analytics.md) |
 | プログラムによるレポート | API を通じたユーザーごとの使用状況とコストデータ | Enterprise 向け [Enterprise Analytics API](https://platform.claude.com/docs/en/api/admin/analytics)、Console 向け [Claude Code Analytics API](https://platform.claude.com/docs/en/build-with-claude/claude-code-analytics-api) | [コスト](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization) |
-| 支出管理 | 支出制限とレート制限 | Teams / Enterprise の [組織設定](https://claude.ai/admin-settings/usage)、Console のワークスペース制限、サードパーティクラウドではクラウド予算管理またはユーザーごとの [支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md) を備えた [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) | [コスト](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization) |
+| 支出管理 | 支出制限とレート制限 | Teams / Enterprise の [組織設定](https://claude.ai/admin-settings/usage)、Console の組織およびワークスペース制限、サードパーティクラウドではクラウド予算管理またはユーザーごとの [支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md) を備えた [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) | [コスト](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization) |
 
 Teams および Enterprise では、ユーザーごとの使用状況と支出の数値は分析ダッシュボードではなく、組織の分析設定の [支出レポート](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans) から取得されます。クラウドプロバイダーは AWS Cost Explorer、GCP Billing、または Azure Cost Management を通じて支出を公開します。Claude チャット、Claude Code、Cowork 全体にわたるエンタープライズ予算計画については、[Claude Enterprise 消費ガイド](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide) を参照してください。
```

</details>

<details>
<summary>agent-teams-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-teams-ja.md b/docs-ja/pages/agent-teams-ja.md
index 3c79d67..9137c87 100644
--- a/docs-ja/pages/agent-teams-ja.md
+++ b/docs-ja/pages/agent-teams-ja.md
@@ -105,5 +105,5 @@ Claude は時々、チームを作成する代わりに [サブエージェン
 
 * **In-process**：すべてのチームメンバーがメインターミナル内で実行されます。エージェントパネルで上下矢印キーを使用してチームメンバーを選択し、Enter キーを押してそれを表示して、直接メッセージを入力してください。任意のターミナルで動作します。
-* **分割ペイン**：各チームメンバーが独自のペインを取得します。すべてのユーザーの出力を一度に表示でき、ペインをクリックして直接対話できます。tmux または iTerm2 が必要です。
+* **分割ペイン**：各チームメンバーが独自のペインを取得します。すべてのチームメンバーの出力を一度に表示でき、ペインをクリックして直接対話できます。tmux または iTerm2 が必要です。
 
 > [!NOTE]
@@ -175,11 +175,9 @@ Claude Code は各チームメンバーのモデルを、以下の最初に適
 [`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`](https://code.claude.com/docs/ja/sub-agents#run-every-subagent-on-one-model) を設定した場合、最初の 2 つのソースは適用されません。Claude Code は `CLAUDE_CODE_SUBAGENT_MODEL` が `inherit` 以外に設定されている場合はそこからすべてのチームメンバーのモデルを選択し、それ以外の場合はリーダーの現在のモデルから選択します。Claude Code v2.1.257 以降が必要です。
 
-v2.1.251 より前は、`CLAUDE_CODE_SUBAGENT_MODEL` がこの順序で最初に来ていました。
-
 > [!NOTE]
 >
 > `teammateDefaultModel` は v2.1.234 で削除されました。Claude Code は残された値を無視します。代わりにプロンプトでモデルを指定してください。
 
-Claude Code は、チームメンバーに対して選択したモデルを、[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) 許可リストが存在する場合はそれに対してチェックします。許可リストが値をブロックすると、Claude Code は別のモデルを代替します。
+Claude Code は、チームメンバーに対して選択したモデルを、[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) 許可リストが存在する場合はそれに対してチェックします。許可リストが値をブロックすると、Claude Code は別のモデルで代替します。
 
 * **`opus` などのファミリーエイリアス**：Anthropic API および Claude Platform on AWS では、Claude Code はチームメンバーを許可リストが許可するそのファミリーの最新バージョンで実行します。プロバイダー固有のモデル ID を持つプロバイダーでは、[代替が動作しない](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection)ため、ブロックされたエイリアスは次の箇条書きに従って他のブロックされた値のようにフォールバックします。
@@ -190,5 +188,7 @@ Claude Code は、チームメンバーに対して選択したモデルを、[`
 ### チームメンバーが実装前にプランを立てるようにする
 
-複雑またはリスクの高いタスクの場合、チームメンバーが実装前にプランを立てることができます。リーダーが [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)にある間に Claude がスポーンするチームメンバーも、プランが準備できるまで plan モードで動作します。まずリーダーを plan モードに切り替えてから、チームメンバーを要求してください。
+複雑またはリスクの高いタスクの場合、チームメンバーが実装前にプランを立てることができます。リーダーが [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)にある間に Claude がスポーンするチームメンバーも、プランが準備できるまで plan モードで動作します。
+
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index c8087f5..be7ba42 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -593,5 +593,5 @@ git worktree が実用的でないリポジトリで worktree 分離をオフに
 git リポジトリの外では、セッションは作業ディレクトリに直接書き込み、互いに分離されないため、同じファイルを編集する並列セッションのディスパッチは避けてください。別のバージョン管理システムを使用している場合は、[`WorktreeCreate` フック](https://code.claude.com/docs/ja/worktrees#non-git-version-control) を設定すると、Claude は git の場合と同じ方法で編集を分離します。
 
-git リポジトリではないディレクトリでフックが失敗した場合、Claude はそのディレクトリの分離をスキップし、作業ディレクトリをその場で編集します。git リポジトリ内では、編集前に Claude が worktree に移動させるセッションは、その移動が行われるまで共有チェックアウトに対して `Edit`、`Write`、`NotebookEdit` ツールを使用できません。
+git リポジトリではないディレクトリでフックが失敗した場合、Claude はそのディレクトリの分離をスキップし、作業ディレクトリをその場で編集します。Claude が分離するセッションでは、Claude がセッションを worktree に移動するまで、`Edit`、`Write`、`NotebookEdit` ツールは現在のディレクトリ配下にあるメインチェックアウトのパスを拒否します。
 
 セッションの worktree のパスを確認するには、アタッチしてその作業ディレクトリを確認します。
```

</details>

<details>
<summary>amazon-bedrock-ja.md</summary>

```diff
diff --git a/docs-ja/pages/amazon-bedrock-ja.md b/docs-ja/pages/amazon-bedrock-ja.md
index 2a190d7..8856ccc 100644
--- a/docs-ja/pages/amazon-bedrock-ja.md
+++ b/docs-ja/pages/amazon-bedrock-ja.md
@@ -299,5 +299,5 @@ export ANTHROPIC_MODEL='arn:aws:bedrock:us-east-2:your-account-id:application-in
 ```
 
-1 時間のキャッシュ TTL はデフォルトの 5 分より高いレートで請求されます。[キャッシュの有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)を参照してください。メイン会話と Claude Code が外部で行うリクエストに異なる TTL を設定するには、[TTL を自分で選択してください](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself)。
+1 時間のキャッシュ TTL はデフォルトの 5 分より高いレートで請求されます。[キャッシュの有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)を参照してください。メイン会話と Claude Code がその外部で行うリクエストに異なる TTL を設定するには、[TTL を自分で選択してください](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself)。
 
 > [!NOTE]
@@ -322,5 +322,7 @@ export ANTHROPIC_MODEL='arn:aws:bedrock:us-east-2:your-account-id:application-in
 ```
 
-ユーザーが `/model` でこれらのバージョンのいずれかを選択すると、Claude Code はマップされた ARN で Amazon Bedrock を呼び出します。同じマッピングは `--model` または `ANTHROPIC_MODEL` を通じて Anthropic モデル ID を直接渡す場合に適用されます。オーバーライドのないバージョンは、組み込み Amazon Bedrock モデル ID またはスタートアップで検出された一致する推論プロファイルにフォールバックします。v2.1.200 より前では、`--model` と `ANTHROPIC_MODEL` の値はオーバーライドマップを通さずに Amazon Bedrock に到達していました。オーバーライドが `availableModels` および他のモデル設定とどのように相互作用するかについては、[バージョンごとのモデル ID の上書き](https://code.claude.com/docs/ja/model-config.md#override-model-ids-per-version) を参照してください。
+ユーザーが `/model` でこれらのバージョンのいずれかを選択すると、Claude Code はマップされた ARN で Amazon Bedrock を呼び出します。同じマッピングは、`--model` または `ANTHROPIC_MODEL` を通じて Anthropic モデル ID を直接渡す場合にも適用されます。上書きのないバージョンは、組み込み Amazon Bedrock モデル ID またはスタートアップで検出された一致する推論プロファイルにフォールバックします。
+
+上書きが `availableModels` および他のモデル設定とどのように相互作用するかについては、[バージョンごとのモデル ID の上書き](https://code.claude.com/docs/ja/model-config.md#override-model-ids-per-version) を参照してください。
 
 ## スタートアップモデルチェック
```

</details>

<details>
<summary>artifacts-ja.md</summary>

```diff
diff --git a/docs-ja/pages/artifacts-ja.md b/docs-ja/pages/artifacts-ja.md
index 663ca14..0a2ef2e 100644
--- a/docs-ja/pages/artifacts-ja.md
+++ b/docs-ja/pages/artifacts-ja.md
@@ -56,6 +56,6 @@ Build a dashboard artifact of last week's deploy failures by service and keep it
 最初の公開後、Claude は URL を出力し、ブラウザで新しいページが開きます。
 
-* **ページを再度開く**：任意の時点で `Ctrl+]` を押すと、セッションの最新のアーティファクトを再度開けます
-* **このセッションのアーティファクトを確認する**：プロンプトの下にある `⧉` ピルに、アーティファクトの名前、またはセッションに複数ある場合はその数が表示されます。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)では、これをクリックすると [`/artifacts`](#find-an-artifact-again) の一覧が開きます
+* **ページを再度開く**：`Ctrl+]` を押すと、セッションの最新のアーティファクトを再度開けます
+* **このセッションのアーティファクトを確認する**：プロンプトの下にある `⧉` ピルに、アーティファクトの名前、またはセッションに複数ある場合はその数が表示されます。[フルスクリーンモード](https://code.claude.com/docs/ja/fullscreen.md)では、これをクリックすると [`/artifacts`](#find-an-artifact-again) の一覧が開きます
 * **ブラウザが開かないようにする**：環境で `CLAUDE_CODE_ARTIFACT_AUTO_OPEN=0` を設定します
 * **Remote Control**：claude.ai、Claude Desktop、または Claude モバイルアプリから [Remote Control](https://code.claude.com/docs/ja/remote-control.md) 経由でプロンプトを送信した場合、セッションを実行しているマシンではタブが開きません。ブラウザは、ターミナルで入力したプロンプトから Claude が次にアーティファクトを公開したときに開きます
@@ -395,5 +395,5 @@ claude.ai で [**Settings > Design systems**](https://claude.ai/settings/design-
 **2. アーティファクトの編集権限を取得する**
 
-他のユーザーがアーティファクトのオーナーである場合は、ユーザー本人を[編集者](#let-someone-edit-with-you)にするよう依頼してください。
+他のユーザーがアーティファクトのオーナーである場合は、自分を[編集者](#let-someone-edit-with-you)にするよう依頼してください。
 
 **3. 同期を開始する**
@@ -439,5 +439,5 @@ Claude がスタンドアロンのプロジェクトにアクセスできない
 | ソースファイルタイプ | 公開されるファイルは `.html`、`.htm`、または `.md` である必要があり、UTF-8 として、またはバイトオーダーマークによってリトルエンディアン UTF-16 としてデコードできる必要があります。Markdown ファイルはスタイル付きドキュメントページとしてレンダリングされ、構文強調表示されたコードが含まれます。デコードできないファイル、または置換文字 `U+FFFD` を含むファイルは、[修正する行と列とともに拒否されます](https://code.claude.com/docs/ja/errors.md#the-source-file-is-not-valid-utf-8-text)。 |
 | ソースの場所 | ネットワークホストを指すパスにあるファイルは、読み込まれることなく拒否されます。拒否されるパスと、Windows でのマップされたドライブの例外については、[公開されませんでした：そのファイルはネットワーク共有上にあります](https://code.claude.com/docs/ja/errors.md#not-published-that-file-is-on-a-network-share)を参照してください。 |
-| レンダリングサイズ | レンダリングされたページは 16 MiB 以下である必要があります。大きな埋め込み画像は、サイズ超過で公開が失敗する場合の通常の原因です。 |
+| レンダリングサイズ | レンダリングされたページは 23 MiB 以下である必要があります。16 MiB を超えるページには Claude Code v2.1.348 以降が必要です。大きな埋め込み画像は、サイズ超過で公開が失敗する場合の通常の原因です。 |
 
 アーティファクトを生成することは、他のレスポンスと同様に出力トークンを使用し、スタイル付きページはターミナルテキストと同じコンテンツよりもトークン集約的です。インライン CSS、インタラクティブコントロール用の JavaScript、特にデータ URI として埋め込まれた画像が主な要因です。アーティファクトのトークンコストを削減するには：
```

</details>

<details>
<summary>authentication-ja.md</summary>

```diff
diff --git a/docs-ja/pages/authentication-ja.md b/docs-ja/pages/authentication-ja.md
index ceede60..3e7e184 100644
--- a/docs-ja/pages/authentication-ja.md
+++ b/docs-ja/pages/authentication-ja.md
@@ -274,5 +274,5 @@ Sign-in ends: between 2026-11-20 and 2026-11-23 (2026-11-23T17:04:11.000Z)
 ### 認証の優先順位
 
-複数の認証情報が存在する場合、Claude Code は以下の順序で 1 つを選択します。組織が[会社のアカウントで組織の LLM ゲートウェイにサインインする](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)よう求めている場合、そのサインインが項目 2 から 7 に置き換わります。
+複数の認証情報が存在する場合、Claude Code は以下の順序で 1 つを選択します。組織が[会社のアカウントで組織の LLM ゲートウェイにサインインする](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)よう求めている場合、そのサインインが項目 2 から 7 の代わりに使われます。
 
 1. `CLAUDE_CODE_USE_BEDROCK`、`CLAUDE_CODE_USE_VERTEX`、または `CLAUDE_CODE_USE_FOUNDRY` が設定されている場合のクラウドプロバイダー認証情報。セットアップについては、[サードパーティ統合](https://code.claude.com/docs/ja/third-party-integrations.md)を参照してください。
```

</details>

<details>
<summary>champion-kit-ja.md</summary>

```diff
diff --git a/docs-ja/pages/champion-kit-ja.md b/docs-ja/pages/champion-kit-ja.md
index f3bbb35..56a194f 100644
--- a/docs-ja/pages/champion-kit-ja.md
+++ b/docs-ja/pages/champion-kit-ja.md
@@ -51,5 +51,5 @@ agent:
 
 * 「ディレクトリを @-mention することが機能することを学びました。`@src/components/` を指して、どれがテストを欠いているかを尋ねたところ、見落としていた 2 つが浮かび上がりました。」
-* 「plan モード（`Shift+Tab`）は提案された変更を最初に示してくれます。だからこそ、共有コードでも安心して使えます。」
+* 「plan モードは提案された変更を最初に示してくれます。だからこそ、共有コードでも安心して使えます。」
 * 「Stop hook を設定して、長いタスクが完了したときにデスクトップ通知を受け取るようにしました。設定はスレッドにあります。」
 * 「`/init` を実行すると、リポジトリから `CLAUDE.md` が生成されるため、アシスタントは規約について再度質問するのを停止します。」
@@ -86,5 +86,5 @@ Stop フックを設定して、長いタスクが完了したときにデスク
 ```text theme={null}
 plan モードがあるからこそ、重要なコードでも安心してこれを使えます。
-「plan」が表示されるまで Shift+Tab を押してください。Claude は作業を始める前に、
+ターミナルで claude --permission-mode plan を実行してください。Claude は作業を始める前に、
 提案する変更を示してくれます。
 ```
@@ -108,5 +108,5 @@ plan モードがあるからこそ、重要なコードでも安心してこれ
 ### ドキュメントではなく機能を指す
 
-「Plan mode を試してください。`Shift+Tab` を押して、それが表示されるまで」のような応答は、その瞬間のドキュメントへのリンクよりも有用です。後で詳細が必要な場合、その人は自分で見つけます。今、彼らはブロックを解除する 1 つのことが必要です。
+「プロンプトの先頭に `/plan` を付けてください」のような応答は、その場ではドキュメントへのリンクよりも有用です。後で詳細が必要な場合、その人は自分で見つけます。今、彼らはブロックを解除する 1 つのことが必要です。
 
 ### 聞く可能性のある質問
@@ -115,5 +115,5 @@ plan モードがあるからこそ、重要なコードでも安心してこれ
 | - | - | - |
 | 「最初に何を試すべきですか？」 | 実際だが限定的なタスク、理想的には退屈だが難しくないため、その人が延期している bug または chore を推奨します。 | [一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md) |
-| 「自分のコードを任せても大丈夫ですか？」 | plan モードを紹介します。`Shift+Tab` を押すと plan モードに切り替わり、Claude は作業を始める前に調査を行い、変更を提案します。 | [権限](https://code.claude.com/docs/ja/permissions.md) |
+| 「自分のコードを任せても大丈夫ですか？」 | plan モードを紹介します。Claude は作業を始める前に調査を行い、変更を提案します。 | [権限](https://code.claude.com/docs/ja/permissions.md) |
```

</details>

<!-- UPDATE_LOG_END -->
