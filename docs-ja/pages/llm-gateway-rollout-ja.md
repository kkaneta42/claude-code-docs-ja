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

# 組織向けの LLM ゲートウェイをロールアウトする

> Claude Code 用のゲートウェイ製品をデプロイします。Claude Code が送信する内容を転送するように設定し、開発者認証情報を発行し、マネージド設定を通じて設定を配布し、ロールアウトを検証します。

このページでは、管理者が Claude Code 用の LLM ゲートウェイをロールアウトする手順を説明します。[ゲートウェイ要件](#gateway-requirements)を満たすゲートウェイ製品がデプロイされていることを前提としています。特定の製品のデプロイまたは運用はここでは説明しません。ベンダーのドキュメントに従って、お客様のゲートウェイをデプロイしてください。

> [!NOTE]
>
> * 自分のマシン上の Claude Code を既存のゲートウェイに接続するには、[Claude Code を LLM ゲートウェイに接続する](https://code.claude.com/docs/ja/llm-gateway-connect.md)を参照してください
> * Claude Code がゲートウェイに送信する内容と転送する内容については、[ゲートウェイプロトコルリファレンス](https://code.claude.com/docs/ja/llm-gateway-protocol.md)を参照してください

## 前提条件

ロールアウトを完了するには、以下が必要です。

* インフラストラクチャにデプロイされたゲートウェイ。HTTPS で開発者に配布する正確なアドレスで提供され、ゲートウェイへリダイレクトするアドレスではなく、Claude モデル名をプロバイダーにルーティングするように設定されている
* ゲートウェイがリクエストの転送に使用するプロバイダー認証情報。以下のいずれか。
  * Anthropic API の場合：[Claude Console](https://platform.claude.com/settings/keys)から取得した API キー
  * クラウドプロバイダーの場合：モデルアクセス権を持つクラウド認証情報。[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md#prerequisites)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md#prerequisites)、または [Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md#prerequisites)ページの前提条件を参照してください
* 開発者マシンに設定ファイルを配信する方法。MDM または設定管理など
  * まだない場合は、[設定がデバイスに到達する方法](https://code.claude.com/docs/ja/admin-setup.md#decide-how-settings-reach-devices)でオプションを比較してください

### ゲートウェイ要件

ゲートウェイを提供する製品がどれであれ、以下を満たす必要があります。

* **サポートされている API 形式を受け入れる**：[API 形式テーブル](https://code.claude.com/docs/ja/llm-gateway-protocol.md#api-formats)の形式のいずれか。以下のロールアウト手順は、ほとんどのゲートウェイが提供する `POST /v1/messages` の Anthropic Messages API を想定しています
* **レスポンスをストリーミングする**：サーバー送信イベントをバッファリングせずに到着時に通す。キープアライブピングを含め、レスポンス全体をバッファリングする代わりに到着時に通す。[ストリーミング](https://code.claude.com/docs/ja/llm-gateway-protocol.md#streaming)では、バッファリングまたはピングの削除が何を破損するかについて説明しています
* **Claude モデル名をルーティングする**：開発者が使用する各名前をアップストリームモデルにマップする。Claude Code は各リクエストで `claude-sonnet-4-6` などのモデル名を送信します。ほとんどのゲートウェイ製品では、マッピングはゲートウェイ自体の設定内のモデルリストまたはルーティングテーブルです
* **ヘッダーと本文を変更せずに転送する**：`anthropic-beta`、`anthropic-version`、およびリクエスト本文を両方向で通す。[機能パススルーテーブル](https://code.claude.com/docs/ja/llm-gateway-protocol.md#feature-pass-through)は各機能をそれなしで破損するものにマップします
* **アップストリームエラーを変更せずに返す**：Claude Code の自動復旧はエラーの文言に一致するため、ゲートウェイ独自のエンベロープでエラーをラップすると破損します。ただし、エンベロープのメッセージが [Claude apps ゲートウェイがクラウドプロバイダーのエラー文言の代わりに使用する](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#upstream-error-messages) `capability_rejected:` トークンのいずれかを含む場合は除きます
* **リクエスト本文 WAF 検査からパスを除外する**：Claude Code プロンプトはソースコードと XML スタイルのタグを含み、クロスサイトスクリプティング本文ルールに一致します。ゲートウェイの前の WAF は実際のセッションで `403` を返しますが、短いテストリクエストは通ります

オプションで、`GET /v1/models` を提供して、Claude Code が [モデル検出](https://code.claude.com/docs/ja/llm-gateway-protocol.md#model-discovery)でゲートウェイからモデルピッカーを入力できるようにします。

## ロールアウトステップ

ロールアウトは 5 つのステップで構成され、各ステップにはチェックポイントがあります。

1. [ゲートウェイがモデルをルーティングしていることを確認する](#confirm-the-gateway-routes-your-models)
2. [各開発者に認証情報を発行する](#issue-developer-credentials)
3. [ゲートウェイに対して Claude Code をテストする](#test-claude-code-against-the-gateway)
4. [ベース URL と認証情報を配布する](#distribute-the-configuration)
5. [開発者マシンからロールアウトを検証する](#verify-the-rollout)

ステップには 3 つの異なる認証情報が関わり、チェックポイントではプレースホルダーで名前を付けているため、何か失敗した場合にどの認証情報が原因かを特定できます。

| 認証情報 | 保有者 | チェックポイント内のプレースホルダー |
| :- | :- | :- |
| プロバイダー認証情報 | ゲートウェイ（アップストリームプロバイダーに転送） | ゲートウェイで設定済み。クライアントコマンドには表示されない |
| ゲートウェイ管理認証情報 | ゲートウェイ製品が管理またはテストインターフェース用に発行する場合は、あなた | `<gateway-key>` |
| 開発者キー | 各開発者（[開発者認証情報を発行する](#issue-developer-credentials)でゲートウェイが発行） | `<developer-key>` |

### ゲートウェイがモデルをルーティングしていることを確認する

ゲートウェイはプロバイダー認証情報で既に設定されており、ベース URL でリッスンしており、リクエストをプロバイダーの API に転送しているはずです。デプロイメントから 2 つの値を代入して、最小限のリクエストでパスが端から端まで機能することをテストします。

* `<gateway-key>` は、現在ゲートウェイを呼び出すことができる認証情報です。管理キー、テストキー、または既に発行した自分の開発者キーです。すべてのゲートウェイ製品に個別の管理認証情報があるわけではありません。ない場合は、まず [開発者認証情報を発行する](#issue-developer-credentials)で自分用の開発者キーを発行してください。
* `model` はゲートウェイがルーティングするように設定されている Claude モデル名です。例では `claude-sonnet-4-6` を使用しています。設定した名前に置き換えてください。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> curl -X POST "https://llm-gateway.example.com/v1/messages" \
>   -H "Authorization: Bearer <gateway-key>" \
>   -H "anthropic-version: 2023-06-01" \
>   -H "content-type: application/json" \
>   -d '{"model": "claude-sonnet-4-6", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> Invoke-RestMethod -Method Post -Uri "https://llm-gateway.example.com/v1/messages" `
>   -Headers @{ "Authorization" = "Bearer <gateway-key>"; "anthropic-version" = "2023-06-01" } `
>   -ContentType "application/json" `
>   -Body '{"model": "claude-sonnet-4-6", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
> ```

**チェックポイント**：`content` フィールド付きの `200` は、ゲートウェイがそのモデル名でプロバイダーに到達したことを意味します。`404` はその名前がゲートウェイでルーティングされていないことを意味します。プロバイダーからの `401` はゲートウェイのプロバイダー認証情報が間違っていることを意味します。

ゲートウェイのルーティング設定内の Claude モデル名ごとに 1 回リクエストを繰り返します。ゲートウェイがルーティングしない名前は、それを選択した開発者に `404` を返すため、ロールアウト前にすべての名前をテストしてください。

> [!NOTE]
>
> ゲートウェイをリダイレクトの背後で提供することは避けてください。リダイレクトにより、推論リクエストでリクエストボディが失われたり、認証情報ヘッダーが取り除かれたりする可能性があります。また、[モデル検出](https://code.claude.com/docs/ja/llm-gateway-protocol.md#model-discovery)は、認証情報がリダイレクト先に漏洩しないよう、あらゆるリダイレクトを失敗として扱います。

### 開発者認証情報を発行する

開発者が[会社のアカウントでサインイン](#set-up-sign-in-with-company-accounts)する場合は、ゲートウェイのテスト用にキーを 1 つ発行します。

それ以外の場合、各開発者は、認証するために自分専用のゲートウェイキーが必要です。製品の認証情報管理ドキュメントに従って、ゲートウェイで開発者ごとに認証情報を作成します。

新しく発行されたキーが [ゲートウェイがモデルをルーティングしていることを確認する](#confirm-the-gateway-routes-your-models)と同じリクエストでゲートウェイに対して機能することを確認し、`<gateway-key>` を新しい `<developer-key>` に置き換えます。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> curl -X POST "https://llm-gateway.example.com/v1/messages" \
>   -H "Authorization: Bearer <developer-key>" \
>   -H "anthropic-version: 2023-06-01" \
>   -H "content-type: application/json" \
>   -d '{"model": "claude-sonnet-4-6", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> Invoke-RestMethod -Method Post -Uri "https://llm-gateway.example.com/v1/messages" `
>   -Headers @{ "Authorization" = "Bearer <developer-key>"; "anthropic-version" = "2023-06-01" } `
>   -ContentType "application/json" `
>   -Body '{"model": "claude-sonnet-4-6", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
> ```

**チェックポイント**：`content` フィールド付きの `200` は、開発者キーがゲートウェイに到達し、ゲートウェイがそれを転送することを意味します。[前のステップ](#confirm-the-gateway-routes-your-models)が成功した場合のここでの `401` は、開発者キーが間違っているか、ゲートウェイでまだ有効になっていないことを意味します。

開発者ごとに 1 つのキーを発行することは、共有キーではなく、開発者ごとの使用状況の属性化と個別のオフボーディングを機能させるものです。キーを保持する環境変数は、ゲートウェイが読み取るヘッダーによって異なります。`Authorization: Bearer` ヘッダーで認証情報をチェックするゲートウェイの場合、開発者は `ANTHROPIC_AUTH_TOKEN` でキーを設定します。`x-api-key` ヘッダーからキーを読み取るゲートウェイの場合、開発者は代わりに `ANTHROPIC_API_KEY` を設定します。[認証情報テーブル](https://code.claude.com/docs/ja/llm-gateway-connect.md#set-the-credential-variable)はマッピングをカバーしています。

### ゲートウェイに対して Claude Code をテストする

何かを配布する前に、ロールアウトがフリート全体に配布する同じ設定を使用して、ゲートウェイを通じて Claude Code を自分で実行してください。これらをターミナルに直接入力し、`.env` またはセッティングファイルには入力しないでください。これらはこのターミナルセッションのみ有効なため、セッションを閉じるとマシンは通常の設定に戻ります。ゲートウェイが `x-api-key` ヘッダーを読み取る場合は、`ANTHROPIC_AUTH_TOKEN` の代わりに `ANTHROPIC_API_KEY` を使用してください。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> export ANTHROPIC_BASE_URL=https://llm-gateway.example.com
> export ANTHROPIC_AUTH_TOKEN="<developer-key>"
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $env:ANTHROPIC_BASE_URL = "https://llm-gateway.example.com"
> $env:ANTHROPIC_AUTH_TOKEN = "<developer-key>"
> ```

次に、ゲートウェイを通じてワンショットプロンプトを送信します。

```bash theme={null}
claude -p "Reply with one word: connected"
```

**チェックポイント**：プロンプトが応答を返し、リクエストがゲートウェイのログに `/v1/messages` パスへの `POST` としてステータス `200` で表示されます。Claude Code は `?beta=true` などのクエリ文字列を追加するため、完全な URL ではなくパスで照合してください。失敗メッセージを確認してください。

* `Not logged in`：ゲートウェイのログを確認してください。ログが空の場合、認証情報がセッションに到達しておらず、リクエストはマシンから送信されていません。テストしているシェルで export を再実行してください。ゲートウェイからの `x-api-key` を示す `401` が表示される場合、ゲートウェイは代わりにそのヘッダーでキーを受け取ることを想定しています。`ANTHROPIC_API_KEY` に切り替えてください。`api.anthropic.com` またはプロバイダーのエンドポイントからの `401` が表示される場合は、ゲートウェイが保持するプロバイダー認証情報を修正してください
* `Failed to authenticate. API Error: 401` は、認証情報が送信されて拒否されたことを意味し、ゲートウェイログはどこかを示しています。`api.anthropic.com` またはプロバイダーのエンドポイントを示す `401` は、ゲートウェイがアップストリームに到達したが、ゲートウェイが保持するプロバイダー認証情報が拒否されたことを意味します。開発者キーは機能し、ゲートウェイが保持するプロバイダー認証情報が間違っているか、プレースホルダーです。

間違ったまたは到達不可能なベース URL は異なる症状を生成します。Claude Code は [バックオフで接続を再試行](https://code.claude.com/docs/ja/errors.md#automatic-retries)し、エラーを報告する前に数分間出力がない状態で待機できます。コマンドがハングしているように見える場合は、待つ代わりにゲートウェイログをチェックしてください。到着するリクエストがないことは、`ANTHROPIC_BASE_URL` がゲートウェイを指していないことを意味します。

### 設定を配布する

すべての開発者マシンにはゲートウェイアドレスと認証情報が必要です。[マネージドセッティング](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)を通じて中央から配布できるため、開発者は何も設定する必要がなく、または開発者に値を設定させることができます。

#### 配布する内容

どちらのパスを選択するかに関わらず、同じ変数セットが適用されます。ほとんどのロールアウトは `ANTHROPIC_BASE_URL` と認証情報のみが必要です。ゲートウェイセットアップが必要とする場合は、条件付き行を含めてください。

| 変数またはセッティング | 機能 | 含める場合 |
| :- | :- | :- |
| `ANTHROPIC_BASE_URL` | Claude Code の API リクエストを `api.anthropic.com` の代わりにゲートウェイに送信します | 常に |
| `apiKeyHelper`、または `ANTHROPIC_AUTH_TOKEN` または `ANTHROPIC_API_KEY` の認証情報 | ゲートウェイへの各リクエストを認証します。ヘルパーはキーを取得するコマンドを実行します。変数は静的キーを保持し、それぞれ `Authorization: Bearer` と `x-api-key` として送信されます | 3 つのうち 1 つ。ただし、開発者が会社のアカウントでサインインする場合を除く |
| [`inferenceIdpOidc`](https://code.claude.com/docs/ja/settings-reference#inferenceidpoidc) | 開発者が[会社のアカウントでサインイン](#set-up-sign-in-with-company-accounts)できるようにします。Claude Code v2.1.347 以降が必要です | 管理設定を通じて配布し、ゲートウェイが ID プロバイダーからのトークンを受け入れる場合 |
| `ANTHROPIC_CUSTOM_HEADERS` | すべての API リクエストに追加の HTTP ヘッダーを追加します | ゲートウェイがすべてのリクエストでテナントまたはルーティングヘッダーを必要とする場合 |
| `CLAUDE_CODE_GATEWAY_HINT_HEADERS` | [ゲートウェイヒントヘッダー](https://code.claude.com/docs/ja/llm-gateway-protocol.md#gateway-hint-headers)を送信します。これはゲートウェイでのルーティングとスケジューリング決定のために各リクエストを分類します。Claude Code v2.1.273 以降が必要です | ゲートウェイがヒントヘッダーを読み取る場合 |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | 起動時にゲートウェイの `/v1/models` をクエリし、返された名前を `/model` ピッカーに追加します | ゲートウェイが `/v1/models` を提供し、開発者のピッカーをそこから入力したい場合 |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` | Claude Code がプリリリース機能ヘッダーとボディフィールドを送信するのを停止します。[プリリリース機能を無効にする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#disable-pre-release-capabilities)は正確なスコープをカバーしています | ゲートウェイの転送先の Amazon Bedrock または Google Cloud の Agent Platform アップストリームがベータフィールドを拒否する場合。[ゲートウェイ要件](#gateway-requirements)を参照してください。 |
| `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` または `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK` | `ANTHROPIC_BASE_URL` に従う代わりに `api.anthropic.com` に直接呼び出す可用性チェックが失敗、インターセプト、または Anthropic 認証情報がないためスキップされた場合、[fast mode](https://code.claude.com/docs/ja/fast-mode.md)を復元します | 組織が fast mode を使用し、開発者が `ANTHROPIC_AUTH_TOKEN` のみで認証する場合、`ANTHROPIC_API_KEY` のゲートウェイ発行キーまたは `apiKeyHelper` から認証する場合、またはネットワークが `api.anthropic.com` への直接リクエストをブロックまたはインターセプトする場合。[プロキシと LLM ゲートウェイの背後で fast mode を使用する](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways)は、どちらの変数が設定に一致するかをカバーしています。 |
| `ANTHROPIC_MODEL` または [`ANTHROPIC_DEFAULT_HAIKU_MODEL`](https://code.claude.com/docs/ja/model-config) | Claude Code がメインセッションとバックグラウンドトラフィックに要求するモデル名を設定します | ゲートウェイが Claude Code のデフォルトと一致しないモデル名をルーティングする場合、または [バックグラウンド機能](https://code.claude.com/docs/ja/model-config.md#environment-variables)を別のモデルにルーティングする場合。上書き名と、上書きが設定されていない場合に Claude Code が要求する組み込みモデル ID の両方をルーティングしてください。一部のバックグラウンドサブコールは上書きに関わらず組み込み ID を要求するためです |
| `ANTHROPIC_BEDROCK_BASE_URL`、`ANTHROPIC_VERTEX_BASE_URL`、`ANTHROPIC_FOUNDRY_BASE_URL`、または `ANTHROPIC_AWS_BASE_URL`（[そのプロバイダーの変数](https://code.claude.com/docs/ja/llm-gateway-connect.md#route-to-a-cloud-provider-through-a-gateway)付き） | プロバイダー固有のベース URL を通じて Claude Code をゲートウェイに向けます。Amazon Bedrock と Google Cloud の Agent Platform はそれらのプロバイダーのネイティブリクエスト形式にも切り替わります | ゲートウェイが Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、または Claude Platform on AWS の前面にある場合。[API 形式](https://code.claude.com/docs/ja/llm-gateway-protocol.md#api-formats)を参照してください。 |

#### マネージドセッティングを通じて配布する

[マネージドセッティングファイル](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)の `env` ブロックを通じて変数を配布し、MDM、レジストリポリシー、または設定管理によってプッシュします。

```json theme={null}
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://llm-gateway.example.com"
  },
  "apiKeyHelper": "/usr/local/bin/get-gateway-key"
}
```

テーブルから条件付き変数を同じ `env` ブロックに追加します。

> [!NOTE]
>
> 組織でサーバー管理設定も使用している場合、サーバー管理設定が[管理設定ファイルより優先される](https://code.claude.com/docs/ja/server-managed-settings.md#settings-precedence)ことがあります。その場合、ファイルの `apiKeyHelper` と [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/ja/server-managed-settings#per-key-exceptions-across-managed-sources) が適用されなくなる可能性があります。claude.ai のログインが保存されている開発者からのプロンプトを Claude Code が拒否する場合は、[マシンの `apiKeyHelper` が有効になっていない場合](https://code.claude.com/docs/ja/server-managed-settings#machine-apikeyhelper-not-in-effect)を参照してください。

マネージドセッティングにゲートウェイ認証情報と一緒に `forceLoginMethod`、`forceLoginOrgUUID`、または `forceLoginGatewayUrl` を含めないでください。`forceLoginMethod` または `forceLoginOrgUUID`（どちらのキーでも、任意の値で）は起動時に `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、および `apiKeyHelper` をブロックし、開発者は進行できません。`This machine's managed settings require a first-party login` または `forceLoginMethod` を `"gateway"` に設定するか `forceLoginGatewayUrl` を設定する場合は [`Administrator policy requires a Cloud gateway sign-in`](https://code.claude.com/docs/ja/errors#administrator-policy-requires-a-cloud-gateway-sign-in) が表示されます。

認証情報については、上記のように示されているマネージドセッティングファイルで 1 つの [`apiKeyHelper`](https://code.claude.com/docs/ja/llm-gateway-connect#rotate-credentials-with-apikeyhelper)コマンドを配布します。コマンドはローカル開発者としてシークレットストアに認証するため、各マシンは独自のキーを受け取ります。または、既存のシークレットプロセスを通じて各開発者にキーを配布し、自分で `ANTHROPIC_AUTH_TOKEN` を設定させます。

一部の環境には個別の配布が必要です。

* デスクトップアプリは、サードパーティ推論設定からゲートウェイルーティングを読み取ります。管理設定と一緒に MDM を通じてそのファイルをデプロイし、デスクトップセッションもゲートウェイを通じてルーティングするようにしてください。[デスクトップサードパーティ設定ドキュメント](https://claude.com/docs/third-party/claude-desktop/configuration)と[デスクトップゲートウェイドキュメント](https://claude.com/docs/third-party/claude-desktop/gateway)を参照してください。
* CI ランナーは [ランナーの環境](https://code.claude.com/docs/ja/llm-gateway-connect.md#configure-each-surface)で `ANTHROPIC_BASE_URL` と認証情報を設定する必要があります。
* マネージドされた Windows マシン上の WSL は、[`wslInheritsWindowsSettings`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings)が `true` の場合のみ Windows マネージドセッティングを読み取ります。

#### 会社のアカウントでのサインインを設定する

開発者が `ANTHROPIC_BASE_URL` を通じてゲートウェイにアクセスし、ゲートウェイが ID プロバイダーからのトークンを受け入れる場合、開発者はゲートウェイキーの代わりに会社のアカウントでゲートウェイにサインインできます。これは Microsoft Entra ID、Okta、およびクライアントシークレットを必要としないその他の OpenID Connect プロバイダーで機能します。Claude Code v2.1.347 以降が必要です。

サインインを設定するには、次の手順に従います。

**1. ID プロバイダーに Claude Code を登録する**

Claude Code をネイティブクライアントまたはパブリッククライアントとして登録し、クライアント ID をコピーします。Claude Desktop 用のクライアントを既に登録している場合は、各アプリのサインインを個別にオフにできるよう、Claude Code 用に別のクライアントを登録してください。

**2. サインインできるユーザーを選択する**

ゲートウェイを使用できるユーザーまたはグループにアプリケーションを割り当てます。Microsoft Entra ID では、[アプリケーションを制限する](https://learn.microsoft.com/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users)までテナント内の全員がサインインできます。

**3. リダイレクトアドレスを追加する**

開発者がサインインした後に ID プロバイダーが開発者を戻すアドレスを追加します。

* **Microsoft Entra ID**：**Mobile and desktop applications** で `http://127.0.0.1/gateway-sign-in/callback` を追加します。ポータルがこのアドレスを受け付けない場合は、アプリマニフェストでパブリッククライアントのリダイレクト URI として追加します
* **Okta、または正確なポートを必要とする別のプロバイダー**：`53180` などのポートを選び、`http://127.0.0.1:53180/gateway-sign-in/callback` を追加します

**4. ゲートウェイで各トークンを確認させる**

ID プロバイダーからのすべてのトークンについて、署名、発行者、有効期限、および対象者（`aud` クレーム）をゲートウェイで確認させます。他のアプリケーション向けに発行されたトークンを排除するため、次の対象者のみを受け入れます。

* **ID トークン**：Claude Code のクライアント ID。ゲートウェイが両方に対応する場合は Claude Desktop のクライアント ID も
* **アクセストークン**（**送信するトークンを選択する** でアクセストークンに切り替えた場合）：ゲートウェイに割り当てられた対象者

**5. サインイン設定を記述する**

Claude Code がゲートウェイと ID プロバイダーを参照するように、次の例のようにゲートウェイのアドレスと [`inferenceIdpOidc`](https://code.claude.com/docs/ja/settings-reference#inferenceidpoidc) を設定します。

```json managed-settings.json theme={null}
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://llm-gateway.example.com"
  },
  "inferenceIdpOidc": {
    "clientId": "YOUR_CLIENT_ID",
    "issuer": "https://YOUR_ORG.okta.com",
    "redirectPort": 53180
  }
}
```

Microsoft Entra ID の場合は、`redirectPort` を省略し、`issuer` を `https://login.microsoftonline.com/YOUR_TENANT_ID/v2.0` に設定します。

**6. 送信するトークンを選択する**

Claude Code は `Authorization: Bearer` ヘッダーで ID トークンをゲートウェイに送信します。ゲートウェイがアクセストークンを必要とする場合は、`inferenceIdpOidc` に [`bearerTokenType` と `scopes`](https://code.claude.com/docs/ja/settings-reference#inferenceidpoidc) を追加し、ゲートウェイで自身の対象者を確認させます。

**7. サインイン設定をデプロイする**

サインインを有効にするには、1 つの[管理設定ファイルまたはデバイス全体の MDM ポリシー](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)に設定をデプロイします。どちらにするかは次のケースで決まります。

* **Claude Code 用のデバイス全体の MDM ポリシーが既にある場合**：そのポリシーに追加します。その場合、Claude Code は `inferenceIdpOidc` をそこからのみ読み取るためです
* **[ポリシーヘルパー](https://code.claude.com/docs/ja/settings-reference.md#policyhelper)を使用する場合**：それを指定している MDM ポリシーまたは管理設定ファイルに追加します

**8. 開発者にサインイン方法を伝える**

各コンピューターで、開発者は次のようにサインインします。

* **ターミナル**：`claude` を実行し、サインイン画面が自動的に開かない場合は `/login` を実行します。Enter を押し、ブラウザで開いたページでサインインします
* **VS Code**：メッセージを送信します。開いたサインイン画面で **Cloud gateway**、**Sign in** の順にクリックします

次のマシンでは異なる設定を使用します。

* **CI ランナー、[セルフホストランナー](https://code.claude.com/docs/ja/self-hosted-environments)、その他誰もサインインできないマシン**：`inferenceIdpOidc` を省略します。CI ランナーの場合は、代わりに[認証情報](https://code.claude.com/docs/ja/llm-gateway-connect.md#configure-each-surface)を設定します。
* **Claude Code のバージョンが v2.1.347 より前のマシン**：更新するまで、[`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) など現在使用している認証情報を維持します。以前のバージョンは `inferenceIdpOidc` を無視します。

**チェックポイント**：開発者にサインインしてもらい、`/status` を実行させます。`Gateway sign-in` 行にその開発者のアカウントが表示されます。

#### ゲートウェイ経由での HIPAA 設定

ゲートウェイを経由するセッションは HIPAA 設定の対象外です。[開発者のサインイン方法と接続方法を確認する](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)に、対象となるサインイン方法と接続方法が記載されています。

管理設定ファイルでこれらのセッションの機能を制限するには、[送信経路を管理制御とイベントに対応付ける](https://code.claude.com/docs/ja/monitoring-usage.md#map-egress-paths-to-managed-controls-and-events)に記載されているキーを使用します。これらのキーによってセッションが HIPAA 設定の対象になるわけではなく、HIPAA 設定が変更する内容をすべてカバーするわけでもありません。例：

* **クラウドセッション**：これをオフにする管理キーはありません。[管理コンソールのコントロール](https://code.claude.com/docs/ja/desktop.md#admin-console-controls)を参照してください
* **子プロセス内の Anthropic 認証情報**：HIPAA 設定は、Claude Code が起動するプロセスからこれらを[削除します](https://code.claude.com/docs/ja/hipaa-setup.md#anthropic-credentials-in-commands-hooks-and-mcp-servers)。この処理だけを行う設定キーはありません

これらのキーの代わりに `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` を使用しないでください。これは一部の機能をオフにしますが、自動アップデーターもオフにし、WebFetch はオンのままになります。

#### 開発者に値を自分で設定させる

マネージドセッティング配布が設定されていない場合は、各開発者に [接続ページ](https://code.claude.com/docs/ja/llm-gateway-connect.md#configure-claude-code-yourself)に従うために必要なものを送信します。

* ゲートウェイ URL
* 個人認証情報
* **認証情報を入力する変数**：ベアラートークンゲートウェイの場合は `ANTHROPIC_AUTH_TOKEN`、`x-api-key` ゲートウェイの場合は `ANTHROPIC_API_KEY`。開発者にどちらかを伝えることで、[接続ページ](https://code.claude.com/docs/ja/llm-gateway-connect.md#set-the-credential-variable)で説明されている試行錯誤を節約できます。
* [配布する内容テーブル](#what-to-distribute)からの条件付き変数（値付き）

[接続ページ](https://code.claude.com/docs/ja/llm-gateway-connect.md#configure-claude-code-yourself)は、開発者に各変数の設定方法を説明しています。

**チェックポイント**：開発者マシンで、設定が届いたことを確認します。

* `claude` はログイン画面を表示せずにセッションを開始します。配布された認証情報が認証を満たすためです。[会社のアカウントでのサインイン](#set-up-sign-in-with-company-accounts)を使用する場合、開発者には初回セットアップ時、または `/login` を実行したときに **Sign in to your organization's gateway** 画面が表示されます
* `/status` の **Status** タブで、`Anthropic base URL` などのベース URL 行にゲートウェイアドレスが表示されます。管理設定による配布の場合、`Setting sources` 行に管理設定が含まれます

会社のサインイン画面以外のログイン画面が表示される場合、またはベース URL 行がない場合は、設定がマシンに届いていません。

### ロールアウトを検証する

ゲートウェイホストではなく開発者マシンからすべてが機能することを確認し、テストが開発者が使用するネットワークパスをカバーするようにします。ストリーミングリクエストを送信します。これはエンドポイント、ストリーミングパススルー、およびモデルルーティングを一度にチェックします。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> curl -N -X POST "https://llm-gateway.example.com/v1/messages" \
>   -H "Authorization: Bearer <developer-key>" \
>   -H "anthropic-version: 2023-06-01" \
>   -H "content-type: application/json" \
>   -d '{"model": "claude-sonnet-4-6", "max_tokens": 16, "stream": true, "messages": [{"role": "user", "content": "count to 3"}]}'
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $body = '{"model": "claude-sonnet-4-6", "max_tokens": 16, "stream": true, "messages": [{"role": "user", "content": "count to 3"}]}'
> $body | curl.exe -N -X POST "https://llm-gateway.example.com/v1/messages" `
>   -H "Authorization: Bearer <developer-key>" `
>   -H "anthropic-version: 2023-06-01" `
>   -H "content-type: application/json" `
>   --data-binary '@-'
> ```

`data:` 行が段階的に到着するのが見えるはずです。一時停止後にすべての応答が一度に到着することは、ゲートウェイがバッファリングしていることを意味し、Claude Code を停止させます。`404` はモデル名がルーティングされていないことを意味します。モデル名ごとに繰り返します。

次に `claude` を起動してメッセージを送信し、表示された内容を以下と照らし合わせます。

* **Sign in to your organization's gateway** 画面、または `You are not signed in to your organization's gateway`：[会社のアカウント](#set-up-sign-in-with-company-accounts)でサインインしてください。画面で Enter を押すか、セッション中の場合は `/login` を実行します
* ログイン画面、またはゲートウェイのログに新しい記録がない状態での `Not logged in` は、認証情報の欠落を意味します。`/status` を実行し、**Status** タブを開きます。`Setting sources` 行に管理設定が含まれていない場合、配布がマシンに届いていません。含まれている場合は、開発者の認証情報が配布されていないため、`ANTHROPIC_AUTH_TOKEN` または `apiKeyHelper` を設定してください
* ゲートウェイのログに `401` がある状態での `Please run /login · API Error: 401`、`Not logged in`、または `Invalid API key`：`401` を返したのがどこかを確認してください。ゲートウェイが返した場合は開発者キーまたはそのヘッダーを修正し、`api.anthropic.com` またはプロバイダーのエンドポイントから返された場合はゲートウェイが保持するプロバイダー認証情報を修正してください
* ゲートウェイが `x-api-key` ヘッダーでキーを期待し、`ANTHROPIC_API_KEY` として設定されている場合、初回使用時のキーに対する 1 回限りの承認プロンプトは想定どおりの動作です。

組織が [fast mode](https://code.claude.com/docs/ja/fast-mode.md)を使用する場合は、ここで `/fast` も実行してください。可用性チェックはゲートウェイベース URL に従う代わりに `api.anthropic.com` に直接呼び出すため、ゲートウェイルーティングセッションは推論が機能していても fast mode が利用不可または無効と報告することがあります。[プロキシと LLM ゲートウェイの背後で fast mode を使用する](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways)は、各メッセージを、fast mode を復元する変数に対応付けています。これらの変数は[設定の残り](#distribute-the-configuration)と一緒に配布されます。

最後に、送信したメッセージのゲートウェイログをチェックします。認証情報は開発者を識別し、[`x-claude-code-session-id` ヘッダー](https://code.claude.com/docs/ja/llm-gateway-protocol#request-headers)はセッションごとにリクエストをグループ化します。機能が失敗して [トラブルシューティング症状](https://code.claude.com/docs/ja/llm-gateway-connect.md#troubleshoot-gateway-errors)が現れる場合、ゲートウェイはヘッダーを削除またはエラーを書き直しています。上記の [ゲートウェイ要件](#gateway-requirements)を参照してください。

## ゲートウェイを維持する

ロールアウト後、3 種類の変更が時間とともにゲートウェイに到達します。各変更には、監視する症状と実行するアクションがあります。

| 変更 | ゲートウェイが追いついていない場合の症状 | アクション |
| :- | :- | :- |
| 新しい Claude Code リリースは `anthropic-beta` 値とリクエスト本文フィールドを追加します | 開発者は Claude Code を更新した後、新しいフィールドを示す `400` エラーを報告します。[機能パススルー](https://code.claude.com/docs/ja/llm-gateway-protocol.md#feature-pass-through)を参照してください | `anthropic-*` ヘッダーとリクエスト本文を許可リストではなく逐語的に転送します。新しい Claude Code リリースを開発者に到達する前にゲートウェイに対してテストします。[Claude Code バージョンアップグレードを計画する](#plan-claude-code-version-upgrades)の領域をチェックします |
| 新しい Claude モデルが利用可能になります | 開発者が新しいモデル名を選択すると `404` が表示されます。`/model` ピッカーはそれをリストしません | モデル名をゲートウェイのルーティング設定に追加し、[ルーティングチェック](#confirm-the-gateway-routes-your-models)を再実行します。`ANTHROPIC_MODEL` またはデフォルトモデル変数を配布する場合は、マネージド設定を更新します |
| 認証情報の有効期限が切れるか、ローテーションが必要です | すべての開発者リクエストがアップストリームからの `401` で失敗し始めます | ゲートウェイのプロバイダー認証情報を独自のスケジュールでローテーションします。開発者キーはゲートウェイでローテーションし、[`apiKeyHelper`](https://code.claude.com/docs/ja/llm-gateway-connect#rotate-credentials-with-apikeyhelper)は設定を再配布せずに開発者ごとのローテーションを処理します |

キーごとのレート制限をサイズ設定するときは、クライアントが `429` レスポンスを含む[一時的な障害を再試行](https://code.claude.com/docs/ja/errors.md#automatic-retries)することを考慮に入れます。再試行はバックオフを伴って最大 10 回行われ、`Retry-After` を尊重します。[互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md)を各 Claude Code リリースが送信する内容のリファレンスとして保持します。

### Claude Code バージョンアップグレードを計画する

一部の Claude Code の動作はゲートウェイで設定されるのではなく、インストールされたバージョンに組み込まれているため、開発者を新しいリリースに移行すると、ゲートウェイ設定が変更されていない場合でも、デプロイメント全体の動作が変わる可能性があります。これが発生するタイミングを制御するには、[`requiredMaximumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredmaximumversion)でテスト済みバージョンに開発者をピンします。または、独自のチャネルを通じて Claude Code を配布する場合は、[`DISABLE_UPDATES`](https://code.claude.com/docs/ja/setup#disable-auto-updates)を使用します。ピンを上げる前に、新しいリリースに関する[変更履歴](https://code.claude.com/docs/en/changelog.md)のエントリを読み、[ゲートウェイに対してテスト](#test-claude-code-against-the-gateway)します。

リリースをテストするときに、ゲートウェイが拒否する新しいヘッダーまたはリクエストフィールドは、[ゲートウェイを維持する](#maintain-the-gateway)で説明されている `400` エラーとして表示されます。以下の表は、エラーを生成しないバージョン依存の変更をカバーしており、各変更をアップグレード全体で一定に保つ設定を示しています。

| 領域 | 開発者がアップグレードするときに変わる可能性がある内容 | それを一定に保つ設定 |
| :- | :- | :- |
| 機能フラグのデフォルト | [Anthropic から機能フラグをフェッチしないセッション](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)（クラウドプロバイダー上のセッションやテレメトリがオフになっているセッションなど）は、インストールされたバージョンに組み込まれたフラグのデフォルトを使用します。リリースがこれらのデフォルトの 1 つを変更すると、開発者がアップグレードするとすぐにそれらの開発者の動作が変わります | バージョンピン自体、`requiredMaximumVersion` または `DISABLE_UPDATES` |
| モデル機能の仮定 | インストールされたバージョンが認識しないモデル ID（ゲートウェイエイリアス `prod-opus` など）は、[アダプティブ推論](https://code.claude.com/docs/ja/model-config.md#adaptive-reasoning-and-fixed-thinking-budgets)、effort パラメータ、および[コンテキストウィンドウ](https://code.claude.com/docs/ja/model-config.md#correct-the-window-for-a-gateway-or-custom-model-id)のデフォルト仮定で実行されます。これは、後のバージョンが ID を認識するか、ご自身でマッピングするまで続きます | ゲートウェイで Anthropic モデル ID をルーティングするか、Anthropic モデル ID をエイリアスにマップする[`modelOverrides`](https://code.claude.com/docs/ja/model-config#override-model-ids-per-version)エントリを追加します。クラウドプロバイダー接続では、代わりに[ピンされたモデルの機能を宣言](https://code.claude.com/docs/ja/model-config.md#customize-pinned-model-display-and-capabilities)できます |
| デフォルトモデルとエイリアス | 新しいセッションがデフォルトで開始するモデル、および `opus` や `sonnet` などのエイリアスが解決するモデルは、[各バージョンに組み込まれており](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments)、開発者がアップグレードしたときに変わる可能性があります | 新しいセッションが開始するモデルの場合は[`ANTHROPIC_DEFAULT_MODEL`](https://code.claude.com/docs/ja/model-config#set-a-default-model-for-new-sessions)、各エイリアスが解決する内容の場合は[`ANTHROPIC_DEFAULT_*_MODEL`](https://code.claude.com/docs/ja/model-config#environment-variables)変数（`ANTHROPIC_DEFAULT_OPUS_MODEL` など）。`ANTHROPIC_DEFAULT_MODEL` には Claude Code v2.1.236 以降が必要です |

## 関連リソース

* [Claude Code を LLM ゲートウェイに接続する](https://code.claude.com/docs/ja/llm-gateway-connect.md)：開発者向けのセットアップ手順。サーフェスごとの設定とトラブルシューティングテーブル。開発者に配布できます
* [ゲートウェイ互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md)：ゲートウェイオペレーター向けのリファレンス。エンドポイント、転送するヘッダー、および機能パススルーテーブルをカバーしています
* [Claude Code が使用する値](https://code.claude.com/docs/ja/settings.md#which-value-claude-code-uses)：マネージド、プロジェクト、およびユーザー設定がどのように組み合わさるか
* [配信メカニズム](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)：各プラットフォームでマネージドファイルがどこに行くか
* [組織向けに Claude Code をセットアップする](https://code.claude.com/docs/ja/admin-setup.md)：このゲートウェイが一部である広いロールアウト。ポリシー強制、使用状況の可視性、およびデータ処理を含みます
