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

# Amazon Bedrock 上の Claude Code

> Amazon Bedrock を通じた Claude Code の設定方法（セットアップ、IAM 設定、トラブルシューティングを含む）について学習します。

**Deploying Claude Code across your organization?** Talk to sales about enterprise plans, SSO, and centralized billing.

View plans
Contact sales

このページでは、Claude Code CLI および IDE 拡張機能向けに Amazon Bedrock をセットアップする方法について説明します。

> [!NOTE]
>
> Claude Desktop アプリの **Code** タブで Amazon Bedrock を使用するには、ユーザー自身または管理者がアプリを設定します。
>
> * **組織がアプリをインストールした場合**：管理者に [Amazon Bedrock 向けの設定](https://claude.com/docs/third-party/claude-desktop/bedrock)を依頼してください
> * **ユーザー自身がアプリをインストールする場合**：[単一マシンのセットアップ手順](https://claude.com/docs/third-party/claude-desktop/installation#single-machine-setup)に従い、[Amazon Bedrock の接続値とモデル値](https://claude.com/docs/third-party/claude-desktop/bedrock#configure-the-app)を入力してください

## 前提条件

Claude Code を Amazon Bedrock で設定する前に、以下を確認してください。

* Amazon Bedrock アクセスが有効になっている AWS アカウント
* Amazon Bedrock で目的の Claude モデル（例：Claude Sonnet 4.6）へのアクセス
* AWS CLI がインストールされ、設定されていること（オプション - 認証情報を取得する別のメカニズムがない場合のみ必要）
* 適切な IAM 権限

Amazon Bedrock 認証情報を使用してサインインするには、以下の [Amazon Bedrock でサインイン](#sign-in-with-bedrock)に従ってください。チーム全体に Claude Code をデプロイするには、[手動でセットアップ](#set-up-manually)の手順を使用し、ロールアウト前に[モデルバージョンをピン留め](#4-pin-model-versions)してください。

## Bedrock でサインイン

AWS 認証情報を持っていて、Amazon Bedrock を通じて Claude Code の使用を開始したい場合、ログインウィザードがその手順を案内します。AWS 側の前提条件はアカウントごとに 1 回完了します。ウィザードが Claude Code 側を処理します。

**1. AWS アカウントで Anthropic モデルを有効にする**

[Amazon Bedrock コンソール](https://console.aws.amazon.com/bedrock/)で、モデルカタログを開き、Anthropic モデルを選択して、ユースケースフォームを送信します。送信直後にアクセスが許可されます。AWS Organizations については[ユースケースの詳細を送信](#1-submit-use-case-details)を、権限については[IAM 設定](#iam-configuration)を参照してください。

**2. Claude Code を起動して Amazon Bedrock を選択する**

`claude` を実行します。ログインプロンプトで、**3rd-party platform** を選択してから、**Amazon Bedrock** を選択します。既にサインインしていてチャットプロンプトが表示されている場合は、`/setup-bedrock` を実行してウィザードを開きます。`CLAUDE_CODE_USE_BEDROCK=1` が設定されるまで、Claude Code は[コマンドメニューからコマンドを非表示にします](https://code.claude.com/docs/ja/commands.md#how-the-command-menu-matches-what-you-type)。完全に入力してください。

**3. ウィザードプロンプトに従う**

AWS への認証方法を選択します。`~/.aws` ディレクトリから検出された AWS プロファイル、Amazon Bedrock API キー、アクセスキーとシークレット、または環境に既に存在する認証情報です。ウィザードはリージョンを要求し、アカウントが呼び出せる Claude モデルを確認し、それらをピン留めできます。結果は[ユーザー設定ファイル](https://code.claude.com/docs/ja/settings.md)の `env` ブロックに保存されるため、環境変数を自分でエクスポートする必要はありません。

サインイン後、いつでも `/setup-bedrock` を実行してウィザードを再度開き、認証情報、リージョン、またはモデルピンを変更できます。モデルピンステップは、現在ピン留めされているモデルから開始します。ウィザードは `~/.claude/settings.json` に書き込むか、[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars#variables) が設定されている場合は `$CLAUDE_CONFIG_DIR/settings.json` に書き込みます。

## 手動でセットアップする

ウィザードの代わりに環境変数を使用して Amazon Bedrock を設定する場合（例えば CI やスクリプト化されたエンタープライズロールアウト）、以下の手順に従ってください。

### 1. ユースケースの詳細を送信する

Anthropic モデルを初めて呼び出す前に、ユースケースの詳細を送信してください。これは AWS アカウントごとに 1 回行います。

1. 以下に説明する適切な IAM 権限があることを確認してください
2. [Amazon Bedrock コンソール](https://console.aws.amazon.com/bedrock/)に移動します
3. **Model catalog** から Anthropic モデルを選択します
4. ユースケースフォームを完成させます。アクセスは送信直後に付与されます。

AWS Organizations を使用している場合、[`PutUseCaseForModelAccess` API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutUseCaseForModelAccess.html) を使用して管理アカウントからフォームを 1 回送信できます。この呼び出しには `bedrock:PutUseCaseForModelAccess` IAM 権限が必要です。承認は自動的に子アカウントに拡張されます。

### 2. AWS 認証情報を設定する

Claude Code は AWS SDK のデフォルト認証情報チェーンを使用します。Amazon EC2 インスタンスプロファイルや Amazon ECS タスク認証情報など、マシンがすでにそのチェーンに認証情報を提供している場合は、[ステップ 3](#3-configure-claude-code) に進んでください。

AWS は、専用ソフトウェアを開発する場合や実データを扱う場合に [IAM ユーザーのアクセスキーを使用しないよう警告しています](https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-user.html)。以下のいずれかの方法で認証情報を設定してください。

* [`aws configure`](#use-aws-configure): IAM ユーザーのアクセスキーを `~/.aws` ディレクトリ内のプロファイルに保存します
* [アクセスキーの環境変数](#export-an-access-key): アクセスキー、またはセッショントークン付きの一時的な認証情報を、現在のシェルでのみ設定します
* [SSO プロファイル](#use-an-sso-profile): ブラウザで IAM Identity Center を通じてサインインし、一時的な認証情報を取得します。IAM Identity Center を通じて AWS アカウントにアクセスしている場合は、この方法を使用してください。
* [AWS Management Console 認証情報](#use-aws-management-console-credentials): AWS Management Console の認証情報を使ってブラウザでサインインし、一時的な認証情報を取得します。ルートユーザー、IAM ユーザー、または IAM とのフェデレーションを通じて AWS アカウントにアクセスしている場合、AWS は[この方法を推奨しています](https://docs.aws.amazon.com/signin/latest/userguide/command-line-sign-in.html)。
* [Amazon Bedrock API キー](#use-an-amazon-bedrock-api-key): AWS 認証情報の代わりに、Amazon Bedrock でのみ機能するベアラートークンで認証します

#### `aws configure` を使用する

`aws configure` を実行し、プロンプトが表示されたらアクセスキー ID、シークレットアクセスキー、デフォルトリージョンを入力します。

```bash theme={null}
aws configure
```

AWS CLI はキーを `~/.aws/credentials` の `default` プロファイルに保存し、認証情報チェーンはそこからキーを読み取ります。

#### アクセスキーをエクスポートする

アクセスキーを環境変数としてエクスポートします。`AWS_SESSION_TOKEN` は一時的な認証情報の場合にのみ必要なため、アクセスキーが IAM ユーザーのものである場合はその行を省略してください。

```bash theme={null}
export AWS_ACCESS_KEY_ID=your-access-key-id
export AWS_SECRET_ACCESS_KEY=your-secret-access-key
export AWS_SESSION_TOKEN=your-session-token
```

#### SSO プロファイルを使用する

プロファイルがない場合は、`aws configure sso` で作成します。次に IAM Identity Center にサインインし、認証情報チェーンがそのプロファイルを使用するように `AWS_PROFILE` を設定します。これらのコマンドを実行する前に、`your-profile-name` を AWS プロファイルの名前に置き換えてください。

```bash theme={null}
aws sso login --profile=your-profile-name

export AWS_PROFILE=your-profile-name
```

Claude Code は、プロファイルの `sso_region` で指定された IAM Identity Center リージョンからロール認証情報をリクエストします。これは Amazon Bedrock を実行するリージョンと一致する必要はありません。

#### AWS Management Console 認証情報を使用する

`aws login` コマンドには AWS CLI 2.32.0 以降が必要です。ID に必要な IAM ポリシーについては、[`aws login` に関する AWS の手順](https://docs.aws.amazon.com/signin/latest/userguide/command-line-sign-in.html)を参照してください。

次のコマンドを実行し、AWS Management Console の認証情報を使ってブラウザでサインインします。

```bash theme={null}
aws login
```

セッションは最大 12 時間有効で、その後は再度 `aws login` を実行します。

#### Amazon Bedrock API キーを使用する

Amazon Bedrock API キーは、AWS 認証情報の代わりにリクエストを認証するベアラートークンです。AWS は [2 種類のキー](https://docs.aws.amazon.com/bedrock/latest/userguide/api-keys.html)を発行します。

* **短期キー**: 最大 12 時間有効です。本番環境では、AWS は長期キーよりも短期キーを推奨しています。
* **長期キー**: 設定した有効期限まで有効です。AWS は検証目的でのみ使用することを推奨しています。

キーを `AWS_BEARER_TOKEN_BEDROCK` としてエクスポートします。

```bash theme={null}
export AWS_BEARER_TOKEN_BEDROCK=your-bedrock-api-key
```

`AWS_BEARER_TOKEN_BEDROCK` が設定されている場合、Claude Code はこのキーで認証します。[Amazon Bedrock API キーについて詳しく学ぶ](https://aws.amazon.com/blogs/machine-learning/accelerate-ai-development-with-amazon-bedrock-api-keys/)。

#### 認証情報キャッシングと解決タイムアウト

Claude Code は AWS デフォルト認証情報プロバイダーチェーンを 1 回解決し、解決された認証情報をメモリに保持します。認証情報の有効期限の 5 分前まで、または有効期限がない場合は 1 時間の間、それらを再利用するため、SSO でサポートされたプロファイルは認証情報の有効期間ごとに約 1 回 IAM Identity Center から認証情報をリクエストします。API からの認証情報エラーはキャッシュをクリアし、再試行は新しい認証情報を解決します。

キャッシュはこのステップの冒頭に挙げたすべての認証情報の方法をカバーしていますが、Amazon Bedrock API キーはプロバイダーチェーンを使用しないため除外されます。代わりにすべてのリクエストでチェーンを解決するには、[`CLAUDE_CODE_SKIP_AWS_CRED_CACHE=1`](https://code.claude.com/docs/ja/env-vars) を設定してください。

キャッシュを埋める解決は 60 秒後にタイムアウトします。チェーン内のステップが停止した場合（例えば、受け取ることができない入力を待つ `credential_process` ヘルパー）、リクエストは [`AWS default-chain credential resolve timed out`](https://code.claude.com/docs/ja/errors#aws-default-chain-credential-resolve-timed-out) で失敗します。チェーンが正当に長い時間を必要とするインタラクティブサインイン（`aws-vault` のようなラッパーを使用した MFA 付きブラウザベースの SSO など）を実行する場合、[`CLAUDE_CODE_AWS_CHAIN_RESOLVE_TIMEOUT_MS`](https://code.claude.com/docs/ja/env-vars) でミリ秒単位で制限を引き上げてください。`CLAUDE_CODE_SKIP_AWS_CRED_CACHE=1` を設定している場合、各 API リクエストはこの制限なしでチェーンを解決します。

Amazon Bedrock API キーで認証する場合を除き、[セットアップウィザード](#sign-in-with-bedrock)は認証情報を検証する際に行う各 AWS 呼び出しに同じ制限を適用し、各モデルチェック前の認証情報ルックアップにも適用します。認証情報検証中に、制限を超えるチェックは [`Timed out after 60s waiting for AWS`](https://code.claude.com/docs/ja/errors#bedrock-setup-verification-timed-out-waiting-for-aws) で失敗します。

#### 高度な認証情報設定

Claude Code は AWS SSO および企業 ID プロバイダーの自動認証情報更新をサポートしています。これらの設定を Claude Code 設定ファイルに追加してください（ファイルの場所については[設定](https://code.claude.com/docs/ja/settings.md)を参照）。

これら 2 つの設定には異なるトリガー条件があります。

* **`awsAuthRefresh`**: Claude Code がタイムスタンプに基づいてローカルで AWS 認証情報が期限切れであることを検出した場合、または API が認証情報エラーを返した場合にのみ実行され、更新された認証情報でリクエストを再試行します。
* **`awsCredentialExport`**: セッション開始時および各認証情報リロード時に実行されます。AWS デフォルト認証情報プロバイダーチェーン内の認証情報がまだ有効な場合でも実行されます。Amazon Bedrock アカウントがデフォルトプロバイダーチェーンが解決するものと異なるクロスアカウント認証情報を必要とする場合に使用してください。

`awsAuthRefresh` コマンドを実行する前に、Claude Code は STS `GetCallerIdentity` 呼び出しを行って、認証情報が実際に期限切れであることを確認し、認証情報がまだ機能している場合はコマンドをスキップします。Claude Code はこのチェックを [プロキシ設定](https://code.claude.com/docs/ja/network-config.md#proxy-configuration) を通じて送信し、`HTTPS_PROXY` と `NO_PROXY` を尊重します。v2.1.239 より前では、Claude Code はこのチェックを直接送信し、プロキシを通じてのみエグレスを許可するネットワークでスタートアップでハングしていました。

##### `awsAuthRefresh` で認証情報を更新する

`awsAuthRefresh` 設定は、ブラウザベースの SSO サインインなど、`.aws` ディレクトリを変更するコマンドに使用します。インタラクティブセッションでは、URL やコードなどのコマンドの出力が表示されます。コマンドに入力することはできません。

この例では、`myprofile` プロファイルに対して `aws sso login` を実行します。

```json theme={null}
{
  "awsAuthRefresh": "aws sso login --profile myprofile",
  "env": {
    "AWS_PROFILE": "myprofile"
  }
}
```

##### `awsCredentialExport` で認証情報をエクスポートする

`awsCredentialExport` 設定は、認証情報を出力するコマンドに使用します。Claude Code は出力を表示せずにキャプチャします。

コマンドは次の形式で JSON を出力する必要があります。

```json theme={null}
{
  "Credentials": {
    "AccessKeyId": "value",
    "SecretAccessKey": "value",
    "SessionToken": "value",
    "Expiration": "2026-01-01T00:00:00Z"
  }
}
```

`aws configure export-credentials --format process` からのフラット出力も受け入れられます。同じキーが `Credentials` の下にネストされるのではなく、トップレベルにあります。

`Expiration` はオプションです。コマンドが有効な ISO 8601 `Expiration` を返すと、Claude Code はその時刻の 5 分前まで認証情報をキャッシュします。それがない場合、認証情報は 1 時間キャッシュされます。

### 3. Claude Code を設定する

Amazon Bedrock を有効にするには、以下の環境変数を設定してください。

```bash theme={null}
# Bedrock 統合を有効にする
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=us-east-1  # AWS プロファイルがすでにリージョンを設定している場合はオプション

# オプション: 小型/高速モデル（Bedrock と Mantle）の AWS リージョンをオーバーライドします。
# Bedrock では ANTHROPIC_DEFAULT_HAIKU_MODEL
# または非推奨の ANTHROPIC_SMALL_FAST_MODEL が設定されていない場合、効果がありません。
export ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION=us-west-2

# オプション: カスタムエンドポイントまたはゲートウェイ用に Bedrock エンドポイント URL をオーバーライドします
# export ANTHROPIC_BEDROCK_BASE_URL=https://bedrock-runtime.us-east-1.amazonaws.com
```

Claude Code で Amazon Bedrock を有効にする場合、以下の点に注意してください。

* `AWS_REGION` を設定する必要があるのは、AWS プロファイルのリージョンをオーバーライドする場合、またはプロファイルにリージョンがない場合のみです。Claude Code はこの順序でリージョンを解決します。

  * `AWS_REGION`
  * `AWS_DEFAULT_REGION`
  * AWS 共有認証情報ファイルから最初に読み込まれ、次に共有設定ファイルから読み込まれるアクティブな AWS プロファイルに設定された `region`（AWS SDK の優先順位と一致）
  * `us-east-1`

  これらのソースからの値がリージョン名のような形をしていない場合、Claude Code はそれを未設定として扱い、順序を続けます。例えば、Claude Code はスラッシュ、ドット、またはスペースを含む値を未設定として扱います。

  アクティブなプロファイルは、設定されている場合は `AWS_PROFILE`、そうでない場合は `default` です。`AWS_SHARED_CREDENTIALS_FILE` または `AWS_CONFIG_FILE` を設定して、デフォルト以外のファイルパスを指定してください。

  `/status` を実行して、解決されたリージョンを確認してください。リージョンが AWS 設定ファイルまたはデフォルトフォールバックから来た場合、Claude Code は `/status` 出力でソースも記載します。
* Amazon Bedrock を使用する場合、認証は AWS 認証情報を通じて処理されるため、`/logout` コマンドは利用できません。
* WebSearch ツールは Amazon Bedrock では利用できません。[WebSearch ツールの動作](https://code.claude.com/docs/ja/tools-reference.md#websearch-tool-behavior)を参照してください。
* `AWS_PROFILE` のような他のプロセスにリークしたくない環境変数に設定ファイルを使用できます。詳細については[設定](https://code.claude.com/docs/ja/settings.md)を参照してください。

### 4. モデルバージョンをピンする

> [!WARNING]
>
> 複数のユーザーにデプロイする場合、特定のモデルバージョンをピンしてください。ピンしない場合、`sonnet` や `opus` などのモデルエイリアスは Claude Code の Amazon Bedrock 用の組み込みデフォルトに解決されます。これは最新リリースより遅れる可能性があり、アカウントでまだ利用できない場合があります。Claude Code はスタートアップ時にデフォルトが利用できない場合、[以前のモデルまたは下位層のモデルにフォールバック](#startup-model-checks)しますが、ピンすることでユーザーが新しいモデルに移行するタイミングを制御できます。
>
> Claude Opus 5.6 にはデータ保持の要件があります。デプロイする前に、[Amazon Bedrock でのデータ保持](#data-retention-on-amazon-bedrock)をお読みください。

モデルバージョンをピンするには、`ANTHROPIC_DEFAULT_*_MODEL` 環境変数を特定の Amazon Bedrock モデル ID に設定してください。

Amazon Bedrock での各エイリアスのデフォルトバージョンについては、[モデルエイリアス](https://code.claude.com/docs/ja/model-config.md#model-aliases)を参照してください。v2.1.293 以降の Invoke API で Haiku 5.5 を使用するには、その [Anthropic モデル ID](#map-each-model-version-to-an-inference-profile) を渡します: `claude --model claude-haiku-5-5`。

この例では各エイリアスを特定のバージョンにピンしています。

```bash theme={null}
export ANTHROPIC_DEFAULT_OPUS_MODEL='us.anthropic.claude-opus-4-8'
export ANTHROPIC_DEFAULT_SONNET_MODEL='us.anthropic.claude-sonnet-4-6'
export ANTHROPIC_DEFAULT_HAIKU_MODEL='us.anthropic.claude-haiku-4-5-20251001-v1:0'
```

これらの ID は `us.` クロスリージョン推論プロファイルプレフィックスを使用しています。別のリージョンプレフィックスまたはアプリケーション推論プロファイルを使用する場合は、それに応じて調整してください。AWS GovCloud リージョンでは、`us-gov.` プレフィックスを使用してください。

組み込みデフォルトモデルを保持し、優先プレフィックスのみを変更するには、ピンの代わりに [`ANTHROPIC_BEDROCK_REGION_PREFIX`](#cross-region-inference-profile-prefixes) を設定してください。`opus` エイリアスが解決する内容の違いを示します。

| 設定内容 | `opus` エイリアスが解決する内容 |
| :- | :- |
| `ANTHROPIC_DEFAULT_OPUS_MODEL='us.anthropic.claude-opus-4-8'` | `us.anthropic.claude-opus-4-8`、ピンした正確な ID |
| `ANTHROPIC_BEDROCK_REGION_PREFIX=global` | `global.anthropic.claude-opus-5-6`、優先プレフィックス付きの組み込みデフォルト |

現在および従来のモデル ID については、[Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) を参照してください。ピン環境変数の完全なリストについては、[モデル設定](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments) を参照してください。

ピンした後は、[`/model` ピッカーから古いバージョンを非表示にする](https://code.claude.com/docs/ja/model-config#model-picker-with-a-pinned-model)こともできます。

ピン変数が設定されていない場合、Claude Code はこれらのデフォルトモデルを使用します。

| モデルタイプ | デフォルトモデル |
| :- | :- |
| プライマリモデル | Opus 5.6、例えば Invoke API の `us-*` リージョンでは `us.anthropic.claude-opus-5-6` |
| 小型/高速モデル | Invoke API では Sonnet 5.6、例えば `us-*` リージョンの `us.anthropic.claude-sonnet-5-6` |

Invoke API では、リージョンによっては古いモデルバージョンのままになる場合があります。[デフォルトモデルがリージョン外で実行される場合](#when-a-default-model-would-run-outside-your-region)を参照してください。

セッションタイトル生成などのバックグラウンドタスクは、小型/高速モデル（通常は Haiku クラスモデル）を使用します。Invoke API では、一部のアカウントまたはリージョンでは Haiku が有効になっていない可能性があるため、Claude Code はバックグラウンドタスクにデフォルト Sonnet モデルを使用します。[Mantle](#use-the-mantle-endpoint) のみを使用するセッションでは、バックグラウンドタスクはプライマリモデルを使用します。2 つの選択がどのモデルがそれらを実行するかを変更します。

* `--model`、`ANTHROPIC_MODEL`、または `model` 設定でプライマリモデルを選択する場合、バックグラウンドタスクはそのモデルを使用します。Claude Code が [`ANTHROPIC_DEFAULT_MODEL`](https://code.claude.com/docs/ja/model-config#set-a-default-model-for-new-sessions) で設定したモデルでセッションを開始する場合、バックグラウンドタスクもそのモデルを使用します。`ANTHROPIC_DEFAULT_SONNET_MODEL` なしで `ANTHROPIC_DEFAULT_OPUS_MODEL` を設定することも、組み込み Sonnet モデルが独自の Opus を操舵するアカウントで有効になっていない可能性があるため、選択としてカウントされます。
* バックグラウンドタスクに Haiku を使用するには、`ANTHROPIC_DEFAULT_HAIKU_MODEL` をアカウントで利用可能なモデル ID に設定してください。

> [!WARNING]
>
> Opus モデルは Sonnet モデルよりトークンあたりの価格が高いため、プライマリモデルをピンしない場合は Opus のレートで請求されます。Sonnet をプライマリモデルとして使用するには、次のいずれかを行ってください。
>
> * `ANTHROPIC_MODEL` を Sonnet の完全なモデル ID に設定します。
> * Invoke API では、`ANTHROPIC_DEFAULT_SONNET_MODEL` を設定し、`ANTHROPIC_DEFAULT_OPUS_MODEL` は未設定のままにします。これは [Default モデルに対する許可リストの強制](https://code.claude.com/docs/ja/model-config.md#enforce-the-allowlist-for-the-default-model)がオフの場合にのみ機能します。

モデルをさらにカスタマイズするには、以下のいずれかの方法を使用してください。

```bash theme={null}
# 推論プロファイル ID を使用する
export ANTHROPIC_MODEL='us.anthropic.claude-sonnet-4-6'
export ANTHROPIC_DEFAULT_HAIKU_MODEL='us.anthropic.claude-haiku-4-5-20251001-v1:0'

# アプリケーション推論プロファイル ARN を使用する
export ANTHROPIC_MODEL='arn:aws:bedrock:us-east-2:your-account-id:application-inference-profile/your-model-id'

# オプション: 必要に応じてプロンプトキャッシングを無効にする
# export DISABLE_PROMPT_CACHING=1

# オプション: デフォルトの 5 分の代わりに 1 時間のプロンプトキャッシュ TTL をリクエストする
# export ENABLE_PROMPT_CACHING_1H=1
```

1 時間のキャッシュ TTL はデフォルトの 5 分より高いレートで請求されます。[キャッシュの有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)を参照してください。メイン会話と Claude Code がその外部で行うリクエストに異なる TTL を設定するには、[TTL を自分で選択してください](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself)。

> [!NOTE]
>
> プロンプトキャッシングは一部の Amazon Bedrock リージョンで利用できない場合があります。キャッシュトークンカウントがゼロのままの場合、Amazon Bedrock ドキュメントの [サポートされているモデル、リージョン、および制限](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html#prompt-caching-models)を確認してください。

#### Amazon Bedrock でのデータ保持

Claude Opus 5.6 は、AWS リージョンで提供されている場合の[デフォルトの Opus モデル](https://code.claude.com/docs/ja/model-config.md#model-aliases)であり、[Covered Model](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) です。Anthropic または AWS が、アカウントでゼロデータ保持のもとでこのモデルを使用できることを確認している場合を除き、このモデルはプロンプトと応答を保持する[データ保持モード](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)でのみ実行されます。

* Claude Fable を使用するためなど、アカウントですでにデータ保持がオンになっている場合、Claude Code がこのモデルの使用を開始すると、プロンプトと応答が保持されます。
* データ保持がオフで、かつアカウントがゼロデータ保持の確認を受けていない場合、Amazon Bedrock はこのモデルへのリクエストを拒否します。

データ保持ありでこのモデルを使用するには、使用する各 AWS リージョンで [`aws_review` モードをオンにします](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html)。このモードでは、AWS がプロンプトと応答をレビューできます。AWS GovCloud (US) については、代わりに[そこでこのモデルを使用できるユーザー](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention)を参照してください。

ゼロデータ保持が必要な場合は、AWS または Anthropic のアカウントチームがアカウントを確認するまで Claude Opus 5.5 を使い続けてください。ユーザー向けにこれをピンするには、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `ANTHROPIC_DEFAULT_OPUS_MODEL` 変数を `us.anthropic.claude-opus-5-5` などの ID に設定します。[Mantle](#select-a-mantle-model) では、`us.` プレフィックスを省略してください。

#### 各モデルバージョンを推論プロファイルにマップする

`ANTHROPIC_DEFAULT_*_MODEL` 環境変数は、モデルファミリーごとに 1 つの推論プロファイルを設定します。組織が同じファミリーの複数のバージョンを `/model` ピッカーで公開し、それぞれを独自のアプリケーション推論プロファイル ARN にルーティングする必要がある場合は、[設定ファイル](https://code.claude.com/docs/ja/settings.md#where-settings-live)の `modelOverrides` 設定を使用してください。

この例は 4 つの Opus バージョンを異なる ARN にマップするため、ユーザーは組織の推論プロファイルをバイパスすることなくそれらを切り替えることができます。

```json theme={null}
{
  "modelOverrides": {
    "claude-opus-4-7": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-47-prod",
    "claude-opus-4-6": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-46-prod",
    "claude-opus-4-5-20251101": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-45-prod",
    "claude-opus-4-1-20250805": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-41-prod"
  }
}
```

ユーザーが `/model` でこれらのバージョンのいずれかを選択すると、Claude Code はマップされた ARN で Amazon Bedrock を呼び出します。同じマッピングは、`--model` または `ANTHROPIC_MODEL` を通じて Anthropic モデル ID を直接渡す場合にも適用されます。上書きのないバージョンは、組み込み Amazon Bedrock モデル ID またはスタートアップで検出された一致する推論プロファイルにフォールバックします。

上書きが `availableModels` および他のモデル設定とどのように相互作用するかについては、[バージョンごとのモデル ID の上書き](https://code.claude.com/docs/ja/model-config.md#override-model-ids-per-version) を参照してください。

## スタートアップモデルチェック

起動時に、Claude Code は使用予定のモデルをアカウントで使用できるかどうかを確認します。結果は、[モデルバージョンをピン留め](#4-pin-model-versions)しているかどうかによって異なります。

* **古いモデルバージョンをピン留めしている場合**: アカウントが、ピンと同じ[プレフィックス](#cross-region-inference-profile-prefixes)（`eu.` など）で新しいバージョンを呼び出せる場合、Claude Code はピンを更新するよう促します。受け入れると、Claude Code は新しいモデル ID を[ユーザー設定ファイル](https://code.claude.com/docs/ja/settings.md)に書き込み、再起動します。
* **ピン留めしておらず、デフォルトモデルが利用できない場合**: Claude Code は通知を表示し、そのセッションでは以前のモデルバージョンを使用します。Opus バージョンが利用できない場合は Sonnet モデルを使用します。通知を止めるには、通知に示されたモデルを有効にするか、そのモデルのバージョンをピン留めしてください。
* **ピン留めしておらず、デフォルトモデルのクォータがない場合**: クォータを引き上げるか[モデルバージョンをピン留め](#4-pin-model-versions)するまで、リクエストが失敗することがあります。

Claude Code は、次のピンについてはチェックも更新の促しも行いません。

* [管理設定](https://code.claude.com/docs/ja/managed-settings.md)の `env` ブロック内のピン
* v2.1.354 以降では、プロジェクト設定、ローカル設定、または `--settings` で渡す設定の `env` ブロック内のピン
* [アプリケーション推論プロファイル ARN](#map-each-model-version-to-an-inference-profile) を指すピン（管理者が管理しているため）

### デフォルトモデルがリージョン外で実行される場合

Invoke API では、Claude Code はリージョンの[プレフィックス](#cross-region-inference-profile-prefixes)で古いモデルバージョンを維持することがあります。

* **EU またはアジア太平洋のプレフィックスの場合**: アカウントがリージョンのプレフィックスで 5.6 バージョンを一覧表示するまで、Opus 5.5 と Sonnet 4.5 はそれぞれデフォルトのままです。
* **`<model> would run outside your AWS region` と表示される場合**: セッションは古いバージョンを使用します。

リクエストは引き続き `global.` 推論プロファイルに送られることがあります。例えば次の場合です。

* ユーザーまたは設定が、Anthropic モデル ID で新しいモデルバージョンを選択している
* アカウントが Opus 5.5 と 5.6、または Sonnet 4.5 と 5.6 を `global.` でのみ一覧表示している
* [スタートアップチェック](#startup-model-checks)がタイムアウトし、プレフィックスが EU またはアジア太平洋のものではない

ターミナルセッションでプレフィックスを制御するには、[モデル ID をピン留め](#4-pin-model-versions)してください。

### 特定のモデルでセッションを開始する

`--model` などで特定の Sonnet または Opus バージョンで[セッションを開始](https://code.claude.com/docs/ja/model-config.md#setting-your-model)すると、Claude Code はそのセッションの間、一致するエイリアスをそのバージョンにピン留めします。また、そのモデルが置き換えるデフォルトのスタートアップチェックもスキップします。すでにピン留めしているエイリアスは、そのバージョンを維持します。

次のものでセッションを開始しても、ピンとしては機能しません。

* `opus` などのモデルエイリアス
* Claude Code が認識しないモデル ID（アプリケーション推論プロファイル ARN など）

### 記憶されたモデルの拒否

スタートアップモデルチェックでアカウントが呼び出せないモデルが見つかった場合、Claude Code はこのマシンで最大 1 日間その拒否を記憶できます。管理者が現在のデフォルトモデルを再度有効にした場合は、最後のチェックから少なくとも 10 分経過してから Claude Code を起動すると、そのモデルを再び使用できます。Claude Code が拒否を記憶しないようにするには、[`CLAUDE_CODE_SKIP_MODEL_ACCESS_MEMORY=1`](https://code.claude.com/docs/ja/env-vars)を設定してください。

### 組織がモデルの許可リストを強制する場合

スタートアップモデルチェックとその[フォールバック](#startup-model-checks)を `availableModels` リストで許可されたモデルに限定するには、管理設定で [`enforceAvailableModels`](https://code.claude.com/docs/ja/model-config#enforce-the-allowlist-for-the-default-model) を設定してください。これは Amazon Bedrock Invoke API に適用され、Claude Code v2.1.287 以降が必要です。

チェックは各エントリを、送信する推論プロファイル ID（[リージョンプレフィックス](#cross-region-inference-profile-prefixes)を含む）と比較するため、リストはそれらの ID で記述してください。

この例では、モデルが `us.` プロファイルに解決されるデプロイに対して Opus 4.8 と Sonnet 4.5 を許可します。

```json theme={null}
{
  "availableModels": ["us.anthropic.claude-opus-4-8", "us.anthropic.claude-sonnet-4-5-20250929-v1:0"],
  "enforceAvailableModels": true
}
```

エイリアス、バージョンプレフィックス、`modelOverrides` エントリについては、[サードパーティデプロイ用にモデルをピン留めする](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments)を参照してください。

### モデルがセッション中に無効化される場合

Amazon Bedrock がセッションのモデルをアカウントで利用できないとして拒否した場合、Claude Code はセッションを別のモデルに切り替えるため、作業を続けられます。`Switched to <fallback> because <model> is not available` で始まるメッセージが表示されます。

[フォールバックモデルチェーン](https://code.claude.com/docs/ja/model-config.md#fallback-model-chains)を設定している場合、Claude Code は代わりに設定したフォールバックに切り替えます。

チェーンがない場合、次のようなケースではリクエストが失敗します。

* セッションが[ピン留めされたモデル](#4-pin-model-versions)または[アプリケーション推論プロファイル ARN](#map-each-model-version-to-an-inference-profile) で実行されている
* セッションが、`--model` フラグなどで[開始時に指定した特定の Sonnet または Opus バージョン](#start-a-session-on-a-specific-model)のまま実行されている
* このセッションで、最後に `/model` を特定の[デフォルト以外の](#4-pin-model-versions) Sonnet または Opus バージョン（Opus 4.8 など）に設定した
* [Claude Code が試すモデル](#startup-model-checks)がどれも利用できない。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry)では、Claude Code は Amazon Bedrock で auto モードがサポートするモデルにのみ切り替えます。

モデルが利用できないためにリクエストが失敗した場合は、[`/model`](https://code.claude.com/docs/ja/model-config#setting-your-model) を実行し、アカウントで使用できるモデルをハイライトして `s` を押すと、このセッションのモデルを切り替えられます。`403` は [AWS authentication failed](https://code.claude.com/docs/ja/errors.md#aws-authentication-failed) として表示されます。

拒否されたリクエストが切り替わるのではなく失敗するようにするには、[`CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1`](https://code.claude.com/docs/ja/env-vars)を設定し、設定したフォールバックモデルチェーンがあれば削除してください。

## クロスリージョン推論プロファイルプレフィックス

Amazon Bedrock の [Invoke API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModelWithResponseStream.html) では、Claude Code は組み込みのデフォルトモデルを [クロスリージョン推論プロファイル](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html) ID に解決します。独自の推論プロファイルを通じてモデルバージョンをルーティングするには、[各モデルバージョンを推論プロファイルにマップする](#map-each-model-version-to-an-inference-profile) を参照してください。このテーブルは、解決された各 AWS リージョンに対して Claude Code が優先するプレフィックスを示しています。

| AWS リージョン | プレフィックス |
| :- | :- |
| `us-gov-*` (AWS GovCloud) | `us-gov.` |
| `us-*` | `us.` |
| `eu-*` | `eu.` |
| `ap-*` | `apac.` |
| その他すべてのリージョン | `global.` |

`ANTHROPIC_BEDROCK_REGION_PREFIX` を設定して、Claude Code が最初に試すプレフィックスを選択します。有効な値は `us`、`eu`、`apac`、`jp`、`au`、および `global` です。たとえば、アカウントに `global.` プロファイルが有効になっているが、Claude Code が AWS リージョンから地理的に固有のプロファイルを導出する場合は、`global` に設定します。

この例は、デフォルトモデルを `global.` プロファイルを通じてルーティングします。

```bash theme={null}
export ANTHROPIC_BEDROCK_REGION_PREFIX=global
# us-* リージョンでは、プライマリモデルは us.anthropic.claude-opus-5-6 の代わりに
# global.anthropic.claude-opus-5-6 に解決されるようになります
```

優先プレフィックスは保証ではなく、リージョンから来ているか変数から来ているかに関わらず、単なる優先度です。Claude Code がそれを適用する方法は、アカウント内のプロファイル可用性を確認できるかどうかによって異なります。

* Claude Code がアカウント内の [推論プロファイルをリストできる](#iam-configuration) 場合、各モデルを次の順序で解決します。
  1. 優先プレフィックスを持つプロファイル。
  2. そのプレフィックスを持つプロファイルがないモデルの場合、一致するプロファイル。
  3. 一致するプロファイルがないモデルの場合、優先プレフィックスを持つ組み込みモデル ID。Claude Code はこのステップで可用性を確認せずにこの ID を適用します。[スタートアップモデルチェック](#startup-model-checks) はセッションのデフォルトモデルをカバーします。
* プロファイル検出が利用できない場合、Claude Code は可用性を確認せずにプレフィックスを適用します。アカウントにそのプレフィックスを持つ推論プロファイルが有効になっていない場合、リクエストは 400 エラーで失敗します。

Claude Code は、自分で設定した Amazon Bedrock 推論プロファイル ID または ARN、または [`modelOverrides`](#map-each-model-version-to-an-inference-profile) 値を書き直しません。Anthropic 形式のモデル ID は [`/model` ピッカーと同じマッピング](#map-each-model-version-to-an-inference-profile) を通じて解決されます。Claude Code は次の 2 つのケースでも変数を無視します。

* AWS GovCloud リージョンでは、Claude Code は常に `us-gov.` を使用します。これは GovCloud パーティション内でルーティングする唯一のプレフィックスです。
* 有効な値の 1 つではない値を設定した場合、Claude Code はリージョン導出の優先プレフィックスにフォールバックします。

## IAM 設定

Claude Code に必要な権限を持つ IAM ポリシーを作成します。

```json theme={null}
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowModelAndInferenceProfileAccess",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream",
        "bedrock:ListInferenceProfiles",
        "bedrock:GetInferenceProfile"
      ],
      "Resource": [
        "arn:aws:bedrock:*:*:inference-profile/*",
        "arn:aws:bedrock:*:*:application-inference-profile/*",
        "arn:aws:bedrock:*:*:foundation-model/*"
      ]
    },
    {
      "Sid": "AllowMarketplaceSubscription",
      "Effect": "Allow",
      "Action": [
        "aws-marketplace:ViewSubscriptions",
        "aws-marketplace:Subscribe"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:CalledViaLast": "bedrock.amazonaws.com"
        }
      }
    }
  ]
}
```

より制限的な権限の場合は、リソースを特定の推論プロファイル ARN に制限できます。

`bedrock:GetInferenceProfile` により、Claude Code は[アプリケーション推論プロファイル ARN](#map-each-model-version-to-an-inference-profile)をそのバッキング基盤モデルに解決でき、そのモデルに対して正しいリクエスト形状を選択するために使用されます。

トークンにこの権限がない場合、Claude Code は代替形状で 1 回再試行することで自動的に復旧するため、リクエストは成功しますが、新しいモデルが追加されるたびに追加のラウンドトリップが発生します。権限を付与することで再試行を回避できます。これは `AWS_BEARER_TOKEN_BEDROCK` デプロイメントに最も頻繁に適用され、トークンのポリシーは通常、完全な IAM ロールよりも狭くなります。

詳細については、[Amazon Bedrock IAM ドキュメント](https://docs.aws.amazon.com/bedrock/latest/userguide/security-iam.html)を参照してください。

> [!NOTE]
>
> コスト追跡とアクセス制御を簡素化するために、Claude Code 用の専用 AWS アカウントを作成してください。

## 1M トークンコンテキストウィンドウ

次のモデルは、Amazon Bedrock の Invoke API と [Mantle エンドポイント](#use-the-mantle-endpoint)の両方で、デフォルトで [1M トークンコンテキストウィンドウ](https://platform.claude.com/docs/ja/build-with-claude/context-windows#context-window-sizes-by-model)で実行されます。`[1m]` サフィックスは不要です。

* Fable モデル
* Sonnet 5 以降
* Opus 4.7 以降

Haiku 5.5 も、Invoke API ではデフォルトで 1M ウィンドウで実行されます。アプリケーション推論プロファイル ARN は、[`modelOverrides`](#map-each-model-version-to-an-inference-profile) のエントリがそのモデルを ARN にマッピングしている場合に 1M ウィンドウを使用します。代わりに 200K ウィンドウを維持するには、[`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/ja/model-config#turn-off-1m-context) を設定します。

Invoke API 上の Opus 4.6 と Sonnet 4.6 は、`[1m]` バリアントを選択すると 1M ウィンドウを使用します。[セットアップウィザード](#sign-in-with-bedrock)は、これらのいずれかのモデルをピン留めするときに 1M コンテキストオプションを提供します。代わりに手動でピン留めしたモデルで有効にするには、モデル ID に `[1m]` を追加します。ピンを変更せずに 1M ウィンドウを使用する方法を含む詳細については、[サードパーティデプロイ用にモデルをピン留めする](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments)を参照してください。

v2.1.287 より前は、Fable モデルと Opus 4.7 以降は Invoke API ではデフォルトで 200K ウィンドウで実行され、`[1m]` サフィックスを付けることで 1M ウィンドウを使用していました。

## サービスティア

[Amazon Bedrock サービスティア](https://docs.aws.amazon.com/bedrock/latest/userguide/service-tiers-inference.html)を使用すると、コストとレイテンシーのトレードオフを行うことができます。`ANTHROPIC_BEDROCK_SERVICE_TIER` を `default`、`flex`、または `priority` に設定します。

```bash theme={null}
export ANTHROPIC_BEDROCK_SERVICE_TIER=priority
```

Claude Code は、この変数が設定されたセッションからのすべての [Invoke API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModelWithResponseStream.html) リクエストで、これを `X-Amzn-Bedrock-Service-Tier` ヘッダーとして送信します。ただし、[モデルアクセスチェック](#startup-model-checks)は除きます。この設定は、[Mantle エンドポイント](#use-the-mantle-endpoint)へのリクエストや [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)を経由するリクエストには影響しません。ティアの可用性はモデルとリージョンによって異なります。

ターミナルから開始する[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#settings-and-provider)にも適用するには、設定の [`env`](https://code.claude.com/docs/ja/settings-reference#env) ブロックで `ANTHROPIC_BEDROCK_SERVICE_TIER` を設定します。これらのセッションがエクスポートした値を受け取るのは、[スーパーバイザー](https://code.claude.com/docs/ja/agent-view.md#the-supervisor-process)を開始したシェルがその値をエクスポートしていた場合のみです。

## AWS Guardrails

[Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)を使用すると、Claude Code のコンテンツフィルタリングを実装できます。[Amazon Bedrock コンソール](https://console.aws.amazon.com/bedrock/)で Guardrail を作成し、バージョンを公開します。クロスリージョン推論プロファイルを使用している場合は、Guardrail でクロスリージョン推論を有効にしてください。

[Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)経由で Guardrail を適用するには、[Amazon Bedrock ガードレールを適用する](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#apply-an-amazon-bedrock-guardrail)の手順に従ってください。

Claude apps ゲートウェイを使用しない場合は、[設定ファイル](https://code.claude.com/docs/ja/settings.md)に Guardrail ヘッダーを追加します：

```json theme={null}
{
  "env": {
    "ANTHROPIC_CUSTOM_HEADERS": "X-Amzn-Bedrock-GuardrailIdentifier: your-guardrail-id\nX-Amzn-Bedrock-GuardrailVersion: 1"
  }
}
```

guardrail が応答を途中でブロックした場合、それまでにストリーミングされたテキストはそのまま残り、応答はブロックされた応答用に guardrail で設定されたメッセージで終了します。

## Mantle エンドポイントを使用する

Mantle は、Bedrock Invoke API ではなく、ネイティブ Anthropic API シェイプを通じて Claude モデルを提供する Amazon Bedrock エンドポイントです。同じ [AWS 認証情報](#2-configure-aws-credentials) と [`awsAuthRefresh` 設定](#advanced-credential-configuration) を使用します。

Mantle は `bedrock-mantle:` プレフィックスの下に独自の IAM アクションを持つため、[IAM 設定](#iam-configuration) の `bedrock:` アクションはこれをカバーしていません。推論用に `bedrock-mantle:CreateInference` と、トークンカウント用に `bedrock-mantle:CountTokens` を IAM アイデンティティに付与します。AWS ドキュメントの [推論リクエストの実行](https://docs.aws.amazon.com/bedrock/latest/userguide/inference.html) と [トークンのカウント](https://docs.aws.amazon.com/bedrock/latest/userguide/count-tokens.html)、および [サービス認可リファレンス](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonbedrockpoweredbyawsmantle.html) を参照して、すべての Mantle アクションを確認してください。

### Mantle を有効にする

AWS 認証情報が既に設定されている場合、`CLAUDE_CODE_USE_MANTLE` と AWS リージョンを設定します。

```bash theme={null}
export CLAUDE_CODE_USE_MANTLE=1
export AWS_REGION=us-east-1
```

Claude Code は AWS リージョンからエンドポイント URL を構築します。リージョンは [上記の Amazon Bedrock](#3-configure-claude-code) と同じ優先順位で解決されます。カスタムエンドポイントまたはゲートウェイの URL をオーバーライドするには、`ANTHROPIC_BEDROCK_MANTLE_BASE_URL` を設定します。

Claude Code 内で `/status` を実行して確認します。Mantle がアクティブな場合、プロバイダー行は `Amazon Bedrock (Mantle)` を表示します。

### Mantle モデルを選択する

Mantle は `anthropic.` で始まり、バージョンサフィックスのないモデル ID を使用します。例えば `anthropic.claude-sonnet-5` または `anthropic.claude-haiku-4-5` です。アカウントで利用可能なモデルは、組織に付与されたものに依存します。追加のモデル ID は AWS からのオンボーディング資料に記載されています。AWS アカウントチームに連絡して、許可リストされたモデルへのアクセスをリクエストしてください。

`--model` フラグまたは Claude Code 内の `/model` でモデルを設定します。

```bash theme={null}
claude --model anthropic.claude-haiku-4-5
```

### Mantle を Invoke API と並行して実行する

Mantle で利用可能なモデルは、今日使用するすべてのモデルを含まない場合があります。ゲートウェイを介さずに接続する場合は、`CLAUDE_CODE_USE_BEDROCK` と `CLAUDE_CODE_USE_MANTLE` の両方を設定すると、同じセッションから Mantle と Invoke API の両方を呼び出せます。Mantle 形式に一致するモデル ID は Mantle にルーティングされ、他のすべてのモデル ID は Amazon Bedrock Invoke API に移動します。

```bash theme={null}
export CLAUDE_CODE_USE_BEDROCK=1
export CLAUDE_CODE_USE_MANTLE=1
```

Mantle モデルを `/model` ピッカーに表示するには、[設定ファイル](https://code.claude.com/docs/ja/settings.md) の `availableModels` にその ID をリストします。この設定は、ピッカーをリストされたエントリに制限する働きもあります。`anthropic.claude-haiku-4-5` をリストすると、単独の `haiku` エイリアスがピッカーから削除されるため、引き続き選択可能にしておきたいバージョンについては、バージョンプレフィックスまたは完全な ID もリストしてください。Mantle ID と `haiku` エイリアスは同じモデルファミリーに解決されるため、マージはより具体的なエントリのみを保持します。[マージの動作](https://code.claude.com/docs/ja/model-config.md#merge-behavior) を参照してください。

```json theme={null}
{
  "availableModels": ["opus", "sonnet", "claude-haiku-4-5", "anthropic.claude-haiku-4-5"]
}
```

`anthropic.` プレフィックス付きのエントリはカスタムピッカーオプションとして追加され、そのうち Mantle 形式に一致するものが Mantle にルーティングされます。`anthropic.claude-haiku-4-5` をアカウントに付与されたモデル ID に置き換えます。`availableModels` が他のモデル設定とどのように相互作用するかについては、[モデル選択を制限する](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection) を参照してください。

両方のプロバイダーがアクティブな場合、`/status` は `Amazon Bedrock + Amazon Bedrock (Mantle)` を表示します。

### Mantle をゲートウェイ経由でルーティングする

組織がモデルトラフィックを集中化された [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を通じてルーティングし、AWS 認証情報をサーバー側に注入する場合、クライアント側認証を無効にして、Claude Code が SigV4 署名または `x-api-key` ヘッダーなしでリクエストを送信するようにします。

```bash theme={null}
export CLAUDE_CODE_USE_MANTLE=1
export CLAUDE_CODE_SKIP_MANTLE_AUTH=1
export ANTHROPIC_BEDROCK_MANTLE_BASE_URL=https://your-gateway.example.com
```

## auto モードのチェック

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry)では、Claude Code はデフォルトで、Claude のアクションが実行される前にそれらをチェックするよう Amazon Bedrock に依頼します。チェックなしのセッションで何が起こるかについては、[サーバー側の分類器によるレビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)を参照してください。

メインの会話でチェックが実行されていることを確認するには、接続方法に応じたテストを使用します。

* **直接接続する場合**：Claude Code v2.1.319 以降で、[サポートされているモデル](https://code.claude.com/docs/ja/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry)を使用して auto モードでプロンプトを送信し、応答を待ちます。次に `/status` を実行し、**Auto mode server** 行に `Enabled` と表示されていることを確認します。
* **ゲートウェイまたはプロキシ経由で接続する場合**：[auto モードのチェックをデバッグする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#debug-auto-mode-checks)の手順に従ってください。

### サブエージェントに対する auto モードのチェック

auto モードでは、Claude Code は Sonnet 4.5、Opus 4.1、またはそれ以前のモデルで動作するサブエージェントのチェックを Amazon Bedrock に依頼しません。サブエージェントに対してチェックを行うには、[その `model` フィールドを](https://code.claude.com/docs/ja/sub-agents#choose-a-model) Sonnet 5 などのより新しいモデルの完全な ID に設定してください。

Haiku 4.5 および Opus 4.5 で動作するサブエージェントのチェックには、Claude Code v2.1.341 以降が必要です。

## トラブルシューティング

### SSO と企業プロキシでの認証ループ

AWS SSO を使用しているときにブラウザのサインインタブが繰り返し開く場合は、[設定ファイル](https://code.claude.com/docs/ja/settings.md)から `awsAuthRefresh` 設定を削除してください。Claude Code を起動する前に、シェルで AWS プロファイルの名前を指定して `aws sso login --profile=your-profile-name` を実行します。

このループは、企業の VPN や TLS インスペクションプロキシが SSO のブラウザフローを中断した場合に発生することがあります。後続のリクエストで認証情報がまだ期限切れであることが判明すると、Claude Code は `awsAuthRefresh` を再実行し、それによって別のタブが開きます。

### TLS インスペクションプロキシ配下での証明書エラー

Claude Code は、AWS へのリクエストに [CA 証明書ストア](https://code.claude.com/docs/ja/network-config.md#ca-certificate-store)の設定を適用します。対象には次のものが含まれます。

* モデルの検出
* トークンのカウント
* AWS 認証情報を解決する STS および SSO のロール認証情報の呼び出し
* [セットアップウィザード](#sign-in-with-bedrock)の認証情報の検証とモデルのチェック

これらのリクエストについては、OS のトラストストアまたは `NODE_EXTRA_CA_CERTS` バンドルにある企業のルート証明書に、Amazon Bedrock 固有の設定は必要ありません。

v2.1.260 より前では、Claude Code はこれらのリクエストが設定済みのプロキシを経由する場合にのみ CA 設定を適用しており、直接接続ではランタイムのデフォルトの証明書ストアのみを信頼していました。

v2.1.261 より前では、**Use credentials already in my environment** オプションを使用した場合のセットアップウィザードのモデルチェックの背後にある認証情報の検索は、引き続きランタイムのデフォルトの証明書ストアのみを信頼していました。ルート証明書が OS のストアにのみ存在する TLS インスペクションプロキシ配下では、推論リクエストは成功する一方で、影響を受けるリクエストが `unable to get local issuer certificate` で失敗するか、ウィザードでモデルが `unreachable` と表示されていました。v2.1.261 以降に更新してください。

### リージョンの問題

リージョンの問題が発生した場合:

* モデルの利用可能性を確認します: `aws bedrock list-inference-profiles --region your-region`
* サポートされているリージョンに切り替えます: `export AWS_REGION=us-east-1`
* クロスリージョンアクセスには推論プロファイルの使用を検討してください

「on-demand throughput isn't supported」というエラーが表示された場合:

* モデルを[推論プロファイル](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html) ID として指定してください

### ゲートウェイまたはプロキシ配下でのストリーミングエラー

Amazon Bedrock は、`InvokeModelWithResponseStream` のレスポンスを、ヘッダー `Content-Type: application/vnd.amazon.eventstream` を持つバイナリのイベントストリーム形式でストリーミングします。Claude Code と Amazon Bedrock の間にあるゲートウェイやプロキシは、レスポンスボディとそのヘッダー（`Content-Type` を含む）を Amazon Bedrock が送信したとおりに転送する必要があります。

ゲートウェイが `Content-Type` を別の値に書き換えると、Claude Code は `Bedrock streaming response has content-type` で始まるエラーでレスポンスを拒否し、受信した値をエラー内に示します。よくある書き換えは `text/event-stream` で、これはストリームを server-sent events として再送出するインテグレーションによるものです。エラーメッセージで示される `CLAUDE_CODE_DISABLE_BEDROCK_CONTENT_TYPE_GUARD` 変数については、[Bedrock streaming response has an unexpected content-type](https://code.claude.com/docs/ja/errors.md#bedrock-streaming-response-has-an-unexpected-content-type) を参照してください。

一方、ゲートウェイが書き換えではなくヘッダーを削除するか空にする場合、Claude Code はボディを Amazon Bedrock のイベントストリームとみなしてデコードするため、ゲートウェイが変更せずに通過させたボディはストリーミングを継続します。

ヘッダーを削除するゲートウェイがストリームを server-sent events として再送出もする場合、Claude Code はボディをデコードできず、毎ターンより低速な非ストリーミングの経路にフォールバックします。その結果、各応答はストリーミングで表示されるのではなく、完了した時点でのみ表示されます。この場合は、[`CLAUDE_CODE_DISABLE_BEDROCK_CONTENT_TYPE_DEFAULT=1`](https://code.claude.com/docs/ja/env-vars) を設定して、Claude Code が代わりにボディを server-sent events として読み取るようにしてください。

エラーまたはフォールバックを解消するには、`InvokeModelWithResponseStream` のレスポンスボディとその `Content-Type` ヘッダーを変更せずに転送するようゲートウェイを設定してください。

ストリームを server-sent events に変換するゲートウェイは、もはや Amazon Bedrock API を提供していることにはなりません。そのゲートウェイが Anthropic Messages API のリクエストも受け付ける場合は、`CLAUDE_CODE_USE_BEDROCK` ではなく `ANTHROPIC_BASE_URL` を使用して [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway-connect.md)として接続してください。

### /context でトークン数がゼロになる

`/context` コマンドは、ツールのスキーマを Amazon Bedrock の count-tokens API に送信して、ツールグループごとのトークン数をカウントします。v2.1.196 より前の Claude Code バージョンでは、スキーマに count-tokens API が受け付けないフィールドが含まれていたため、Amazon Bedrock がそのリクエストを拒否し、すべてのツールグループで 0 トークンと表示されていました。

v2.1.196 以降に更新してください。

### Mantle エンドポイントのエラー

`CLAUDE_CODE_USE_MANTLE` を設定した後に `/status` で `Amazon Bedrock (Mantle)` が表示されない場合、変数がプロセスに届いていません。`claude` を起動したシェルで変数がエクスポートされていることを確認するか、[設定ファイル](https://code.claude.com/docs/ja/settings.md)の `env` ブロックで設定してください。

Mantle エンドポイントからの `403` を解決するには、エラーが IAM アクションを示しているかどうかを確認します。

* エラーで `bedrock-mantle:` アクションが示されている場合は、IAM アイデンティティにそのアクションを付与してください。
* エラーでアクションが示されておらず、認証情報が有効な場合は、AWS アカウントにリクエストしたモデルへのアクセスが付与されていません。AWS アカウントチームに連絡してアクセスをリクエストしてください。

モデル ID が示された `400` は、そのモデルが Mantle で提供されていないことを意味します。Mantle には標準の Amazon Bedrock カタログとは別の独自のモデルラインナップがあるため、`us.anthropic.claude-sonnet-4-6` などの推論プロファイル ID は機能しません。

`400` を解決するには、ゲートウェイ経由で接続しているかどうかを確認します。

* **ゲートウェイを使用しない場合**: Mantle が提供している [Mantle 形式の ID](#select-a-mantle-model) を使用するか、[Mantle を Invoke API と併用して実行](#run-mantle-alongside-the-invoke-api)し、他の形式の ID をその API に送信します。
* **ゲートウェイを経由する場合**: 使用するモデル ID をゲートウェイの運用者に確認してください。

## 追加リソース

* [Amazon Bedrock ドキュメント](https://docs.aws.amazon.com/bedrock/)
* [Amazon Bedrock 料金](https://aws.amazon.com/bedrock/pricing/)
* [Amazon Bedrock 推論プロファイル](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html)
* [Amazon Bedrock トークンバーンダウンとクォータ](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas-token-burndown.html)
* [Claude Code on Amazon Bedrock: Quick Setup Guide](https://builder.aws.com/content/2tXkZKrZzlrlu0KfH8gST5Dkppq/claude-code-on-amazon-bedrock-quick-setup-guide)
* [Claude Code Monitoring Implementation（Amazon Bedrock）](https://github.com/aws-solutions-library-samples/guidance-for-claude-code-with-amazon-bedrock/blob/main/assets/docs/MONITORING.md)
