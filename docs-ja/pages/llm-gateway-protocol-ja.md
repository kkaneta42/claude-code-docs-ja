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

# Claude Code ゲートウェイ互換性ガイド

> Claude Code と互換性のある LLM ゲートウェイを保つ：呼び出すエンドポイント、転送する必要があるヘッダーとボディフィールド、および削除されると機能しなくなるもの。

このページでは、Claude Code がゲートウェイに送信するリクエストについて説明します。呼び出すエンドポイント、ゲートウェイが転送する必要があるヘッダーとボディフィールド、および転送されない場合に機能しなくなる機能が含まれます。このガイドは、Claude Code と連携するようにゲートウェイ製品を構成するオペレーター向けに作成されています。

[Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)は Anthropic の自己ホスト型ゲートウェイであり、`GET /protocol` でその独自のエンドポイントリファレンスを提供しており、そのゲートウェイのサインイン、推論、管理設定、モデル検出、およびテレメトリエンドポイントをカバーしています。

> [!NOTE]
>
> * 既存またはサードパーティのゲートウェイを組織にロールアウトするには、[LLM ゲートウェイのロールアウト](https://code.claude.com/docs/ja/llm-gateway-rollout.md)を参照してください
> * Claude Code を認証情報を使用してゲートウェイに認証する個別の開発者の場合は、[Claude Code を LLM ゲートウェイに接続](https://code.claude.com/docs/ja/llm-gateway-connect.md)を参照してください

このページでは、以下について説明します：

* [API 形式](#api-formats)および各形式で提供するエンドポイント
* [接続方法別のクライアント動作](#how-the-connection-method-changes-client-behavior)：モデル ID、`anthropic-beta` 値、リクエストフィールド、およびデフォルトが形式と Claude apps ゲートウェイサインイン間でどのように異なるか
* [リクエストヘッダー](#request-headers)：アップストリームに到達する必要があるもの、およびゲートウェイが使用できるもの
* [レスポンスヘッダー](#response-headers)：スタール検出、再試行、および使用制限表示が機能するように返すもの
* [システムプロンプト属性ブロック](#system-prompt-attribution-block)およびプロンプトキャッシングとの相互作用
* [機能パススルー](#feature-pass-through)：ヘッダーまたはボディフィールドが削除されると機能しなくなるもの
* [モデル検出](#model-discovery)

このページでは、ゲートウェイが各ヘッダーとボディフィールドで実行する操作に対して 2 つの用語を使用します：

* **変更なしで転送**：アップストリームにバイト単位で渡す
* **使用**：ゲートウェイはルーティング、属性、またはトレース用に読み取ることができ、転送する必要はありません

変更なしで転送とマークされていないものは、使用または無視するものです。

## API フォーマット

ゲートウェイは、Claude Code クライアントに対して以下の API フォーマットのうち少なくとも 1 つを公開する必要があります。クライアントはフォーマットを選択し、下の表の「選択方法」列にある変数を使って Claude Code をゲートウェイに向けます。

Google Cloud's Agent Platform は Google Cloud の Claude エンドポイントで、以前は Vertex AI と呼ばれていました。その変数名には `VERTEX` という表記が引き続き使われています。

| フォーマット | 選択方法 | エンドポイント | 変更せずに転送するもの |
| :- | :- | :- | :- |
| Anthropic Messages | `ANTHROPIC_BASE_URL` | `/v1/messages`、`/v1/messages/count_tokens`（任意） | `anthropic-beta` および `anthropic-version` リクエストヘッダー、ならびに [claude.ai ログイン](#request-headers)によって Anthropic へのリクエストが認証される場合は `Authorization` |
| Amazon Bedrock InvokeModel | `ANTHROPIC_BEDROCK_BASE_URL` と `CLAUDE_CODE_USE_BEDROCK=1` | `/model/{model}/invoke`、`/model/{model}/invoke-with-response-stream`、`/model/{model}/count-tokens`（任意） | `anthropic_beta` および `anthropic_version` リクエストボディフィールド |
| Google Cloud's Agent Platform rawPredict | `ANTHROPIC_VERTEX_BASE_URL` と `CLAUDE_CODE_USE_VERTEX=1` | `:rawPredict`、`:streamRawPredict`、`count-tokens:rawPredict`（任意） | `anthropic-beta` および `anthropic-version` リクエストヘッダー、ならびに `anthropic_version` リクエストボディフィールド |

### Foundry と Claude Platform on AWS

Microsoft Foundry と [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) は Anthropic Messages フォーマットを実装しています。Claude Code はそれぞれ専用の変数 `ANTHROPIC_FOUNDRY_BASE_URL` と `ANTHROPIC_AWS_BASE_URL` を通じてこれらにルーティングしますが、いずれかの前段に置かれるゲートウェイは [API フォーマット](#api-formats)の Anthropic Messages の行を実装します。Claude Platform on AWS の前段に置かれるゲートウェイは、`anthropic-workspace-id` ヘッダーも転送する必要があります。このヘッダーは[同プラットフォームがすべてのリクエストで必須としている](https://code.claude.com/docs/ja/claude-platform-on-aws.md#2-configure-claude-code)ものです。

### 任意のエンドポイントと起動時のトラフィック

トークンカウント用のエンドポイントは任意です。これらを省略した場合、Claude Code はコンテキスト使用量を文字数から推定します。

[Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)では、トークンカウントが `501` を返した場合に、Claude Code がカウントを取得するために課金対象のモデルリクエストを送信することがあります。課金対象のリクエストは次のセッションで送信されます。

* `/login` でサインインしたセッション
* Claude Desktop のセッション（ゲートウェイポリシーに [`code` 設定](https://code.claude.com/docs/ja/claude-apps-gateway-config#choose-cli-or-code)がある場合）

完全な URL ではなく、パスでマッチさせてください。

* 推論リクエストは `/v1/messages?beta=true` に POST されます
* Google Cloud's Agent Platform のメソッドサフィックスは、`/projects/{project}/locations/{location}/publishers/anthropic/models/{model}:streamRawPredict` のように、パブリッシャーモデルのパスに付加されます

ゲートウェイには、何も壊すことなく拒否できるベストエフォートの起動時トラフィックも届きます。Anthropic Messages フォーマットのゲートウェイは `HEAD /api/hello` という接続ウォームアップ用のプローブを受信します。HTTP プロキシまたはクライアント証明書が設定されている場合、Claude Code はこのプローブを省略します。Amazon Bedrock フォーマットのゲートウェイは `GET /inference-profiles?type=SYSTEM_DEFINED` リクエストを受信し、設定されたモデルが推論プロファイルである場合は `GET /inference-profiles/{profile}` による参照も受信します。

ゲートウェイを経由するセッションは、HIPAA 設定の対象外です。どのサインイン方法と接続方法が対象となるかは、[開発者のサインイン方法と接続方法を確認する](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)に記載されています。[ゲートウェイの背後での HIPAA 設定](https://code.claude.com/docs/ja/llm-gateway-rollout.md#the-hipaa-configuration-behind-a-gateway)を参照してください。

[fast mode](https://code.claude.com/docs/ja/fast-mode.md) の利用可否チェックはゲートウェイのログには一切現れません。このチェックは `ANTHROPIC_BASE_URL` に従わず `api.anthropic.com` を直接呼び出すため、`api.anthropic.com` への直接の外向き通信をブロックしているネットワークでは、ゲートウェイ経由の推論は動作し続けていても、fast mode が接続エラーを報告することがあります。[WebFetch のドメイン安全性チェック](https://code.claude.com/docs/ja/data-usage.md#webfetch-domain-safety-check)も `api.anthropic.com` を直接呼び出します。これを復旧させる変数については、[プロキシや LLM ゲートウェイの背後で fast mode を使用する](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways)を参照してください。

### ストリーミング

Claude Code はストリーミングの推論応答を、到着したそばからイベントごとに読み取ります。そのため、ゲートウェイがストリームをどのように中継するかによって、ユーザーに表示される内容が変わります。

* ゲートウェイが応答を完了するまでバッファリングすると、Claude Code は停止してしまいます。
* Claude Code は、各応答のイベントシーケンス全体が、最後の `message_delta` および `message_stop` イベントまで順序どおりに届くことを前提としています。コンテンツブロックが開始された後、その最後の `message_delta` より前にボディが正常に終了した場合、Claude Code はその応答を接続の切断として扱います。その場合にユーザーに何が表示されるかは [The response above may be incomplete](https://code.claude.com/docs/ja/errors.md#the-response-above-may-be-incomplete) で、Claude Code が代わりにリクエストを再発行する条件は[自動再試行](https://code.claude.com/docs/ja/errors.md#automatic-retries)で説明しています。
* Amazon Bedrock のガードレールが応答をブロックした場合、Bedrock が送信するイベントは、すでに `content_block_stop` が到着したコンテンツブロックを参照することがあり、Claude Code はそれらを送信されたとおりに受信することを前提としています。その応答がどのように終了するかは [AWS Guardrails](https://code.claude.com/docs/ja/amazon-bedrock.md#aws-guardrails) で説明しています。
* Claude Code は、[ストリーミングのアイドルタイムアウト](https://code.claude.com/docs/ja/network-config.md#streaming-idle-watchdogs)を超えて 1 バイトも届かない状態が続くと、ストリーミング応答を中止します。長い思考の一時停止中は、アップストリームの SSE `ping` イベントがストリーム上の唯一のバイトになることがあるため、それらを除去またはバッファリングするゲートウェイは、応答の途中でこのタイムアウトを発生させる可能性があります。Amazon Bedrock のバイナリイベントストリームのように ping を送信しないアップストリームから変換するゲートウェイも、独自の `ping` イベントを送出しない限り、同じ空白が生じます。
* [Amazon Bedrock InvokeModel フォーマット](#api-formats)では、Claude Code は `/model/{model}/invoke-with-response-stream` のレスポンスを、Bedrock が返すバイナリの `application/vnd.amazon.eventstream` ボディとして読み取ります。そのため、ゲートウェイがそれを Server-Sent Events に変換したり、その `Content-Type` ヘッダーを書き換えたりすると、解析できなくなります。その場合にユーザーに何が表示されるかは[ゲートウェイまたはプロキシの背後でのストリーミングエラー](https://code.claude.com/docs/ja/amazon-bedrock.md#streaming-errors-behind-a-gateway-or-proxy)で説明しています。

### アップストリームとのフォーマットの不一致

クライアントがどのフォーマットを使用するかによって、ゲートウェイが受信する内容が決まります。よくある障害パターンは、クライアントがゲートウェイに送信するフォーマットと、その背後にあるアップストリームプロバイダーが受け付けるフォーマットの不一致です。

* クライアントが Amazon Bedrock または Google Cloud's Agent Platform のフォーマットを使用する場合、Claude Code は全機能セットのうち、それらのプロバイダーが受け付けるサブセットのみを送信します
* クライアントが Anthropic Messages フォーマットを使用する場合、ゲートウェイが Amazon Bedrock または Google Cloud's Agent Platform のアップストリームに転送する場合であっても、Claude Code は全機能セットを送信します

この違いを橋渡しするのはゲートウェイの役割です。橋渡しが行われない場合に何が壊れるかについては、[機能のパススルー](#feature-pass-through)で説明しています。

アップストリームが Amazon Bedrock または Google Cloud's Agent Platform である場合は、代わりにそのプロバイダーのフォーマットを公開することで、橋渡しを回避できます。そのフォーマットのクライアント設定については、[ゲートウェイ経由でクラウドプロバイダーにルーティングする](https://code.claude.com/docs/ja/llm-gateway-connect.md#route-to-a-cloud-provider-through-a-gateway)を参照してください。

#### Amazon Bedrock に転送する場合に auto モードのサーバー側レビューを維持する

ゲートウェイが Anthropic Messages フォーマットを受け付けて Amazon Bedrock に転送する場合に auto モードの[サーバー側の分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)を維持するには、リクエストを Bedrock の [InvokeModel API](#api-formats) または [Mantle エンドポイント](https://code.claude.com/docs/ja/amazon-bedrock.md#use-the-mantle-endpoint)に送信してください。このレビューは Converse API 経由ではサポートされていません。

InvokeModel でレビューを要求するには、Amazon Bedrock が受け付ける `anthropic-beta` ヘッダーの値を、[レビュー用の値](#beta-header-and-body-field-pairs)も含めて、配列として `anthropic_beta` ボディフィールドに移してください。`safeguards` フィールドはボディに残してください。

## 接続方法によるクライアントの動作の違い

開発者がゲートウェイにどのように接続するかによって、Claude Code が送信するモデル ID、`anthropic-beta` の値、リクエストフィールド、および適用するデフォルトが決まります。ゲートウェイから見えるクライアントの動作は、次の 3 つのいずれかです。

* **Amazon Bedrock または Agent Platform 形式**：開発者が `CLAUDE_CODE_USE_BEDROCK=1` と `ANTHROPIC_BEDROCK_BASE_URL`、または `CLAUDE_CODE_USE_VERTEX=1` と `ANTHROPIC_VERTEX_BASE_URL` を設定し、ゲートウェイを指すようにします。Claude Code はそのプロバイダーのモデル ID、リクエストフィールド、デフォルトを使用します。
* **Anthropic Messages 形式**：開発者が `ANTHROPIC_BASE_URL` にゲートウェイを設定します。Claude Code はゲートウェイを Claude API として扱い、転送先のアップストリームを判別できません。
* **Claude apps ゲートウェイへのサインイン**：開発者が [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)にサインインします。このゲートウェイは Anthropic Messages 形式を使用しますが、任意のアップストリームにルーティングできるため、Claude Code は Amazon Bedrock と Agent Platform も受け付ける `anthropic-beta` の値とモデル機能の前提のみを送信します。

### 接続方法ごとのリクエストとデフォルト

次の表は、3 つの接続方法を比較したものです。Claude Code が独自の変数を通じて接続する [Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) と [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) は、この表には含まれていません。

| 動作 | Amazon Bedrock または Agent Platform 形式 | Anthropic Messages 形式 | Claude apps ゲートウェイへのサインイン |
| :- | :- | :- | :- |
| リクエスト内のデフォルトのモデル ID | プロバイダーの形式（Amazon Bedrock の `us.anthropic.claude-opus-4-8` など） | Anthropic の ID（`claude-opus-4-8` など） | Anthropic の ID。ただし、ゲートウェイがプロバイダーの ID でのみ一覧表示しているモデルについては、そのプロバイダーの ID。v2.1.354 より前は Anthropic の ID |
| 送信される `anthropic-beta` の値 | Amazon Bedrock と Agent Platform が受け付けるサブセット | [機能のパススルー](#feature-pass-through)で説明しているすべての値（開発者が [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](#disable-pre-release-capabilities) を設定している場合を除く） | Amazon Bedrock と Agent Platform が受け付けるサブセット |
| Claude Code が認識しないモデル ID（ゲートウェイのエイリアスなど）に対するリクエストフィールド | アダプティブ推論ではなく固定予算での思考を使用し、effort やコンテキスト管理のフィールドは送信しません。[会話途中のシステムメッセージ](#feature-pass-through)は引き続き送信します | 現行の Claude モデルが Claude API で受け付けるすべてのフィールド（アダプティブ推論、effort、コンテキスト管理を含む）。Amazon Bedrock または Agent Platform のアップストリームではこれらが拒否される場合があります | Amazon Bedrock または Agent Platform 形式と同じ |
| 開発者がオプトインした場合の 1 時間の[プロンプトキャッシュ TTL](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself) | `cache_control` の `ttl` フィールドでリクエストされ、ベータ値は使用しません | `ttl` フィールドに加えて `anthropic-beta` の `extended-cache-ttl` 値でリクエストされます。この値は転送する必要があります | `ttl` フィールドでリクエストされ、ベータ値は使用しません。[1 時間のプロンプトキャッシュ](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#one-hour-prompt-cache)を参照してください |
| セッションタイトルなどのバックグラウンドタスクのモデル（`ANTHROPIC_DEFAULT_HAIKU_MODEL` でモデルを固定している場合を除く） | [Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md#4-pin-model-versions) と [Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md#5-pin-model-versions) のページで説明しているとおり、デフォルトの Sonnet モデル、またはメインモデルが選択されている場合はそのメインモデル | メインモデル。ただし、`ANTHROPIC_API_KEY` または `apiKeyHelper` が Anthropic Console のキーを提供し、`ANTHROPIC_AUTH_TOKEN` が未設定の場合はデフォルトの Haiku モデル | ゲートウェイが Haiku 4.5 を提供しており、[`availableModels`](https://code.claude.com/docs/ja/settings-reference#availablemodels) と [`deniedModels`](https://code.claude.com/docs/ja/settings-reference#deniedmodels) の設定で許可されている場合は Haiku 4.5。それ以外の場合は、ゲートウェイが提供し、これらの設定で許可されている最新の Haiku。該当する Haiku がない場合はメインモデル。v2.1.295 から v2.1.353 までは、Haiku 4.5、それ以外の場合はメインモデル |

各接続方法でサポートされる機能と、デフォルトで Anthropic に送信されるテレメトリについては、[機能の利用可能性](https://code.claude.com/docs/ja/feature-availability.md#availability-by-model-provider)と [API プロバイダーごとのデフォルトの動作](https://code.claude.com/docs/ja/data-usage.md#default-behaviors-by-api-provider)を参照してください。

### 認識されないモデル ID の設定

開発者がどの接続方法を使用しているかにかかわらず、Claude Code が認識しないモデル ID について想定する内容は、2 つのクライアント側の設定で変更できます。

* **コンテキストウィンドウ**：v2.1.323 以降、Claude Code はデフォルトで 1M トークンのコンテキストウィンドウを想定します。実際のウィンドウサイズを宣言するには、[ゲートウェイまたはカスタムモデル ID のウィンドウを修正する](https://code.claude.com/docs/ja/model-config.md#correct-the-window-for-a-gateway-or-custom-model-id)を参照してください
* **機能**：ゲートウェイのエイリアスに、その背後にあるモデルの機能を持たせるには、配布する設定の [`modelOverrides`](https://code.claude.com/docs/ja/errors#unrecognized-model-id-on-a-request) エントリで、そのモデルの Anthropic ID をエイリアスにマッピングします。`ANTHROPIC_DEFAULT_*_MODEL_SUPPORTED_CAPABILITIES` 変数が適用される場面については、[機能のパススルー](#feature-pass-through)を参照してください

## リクエストヘッダー

Claude Code は API リクエストにこれらのヘッダーを含めます。ヘッダー名はワイヤ上では大文字と小文字を区別しません。`anthropic-version` および `anthropic-beta` を変更なしで転送し、アップストリームが [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) の場合は `anthropic-workspace-id` も転送してください。また、ゲートウェイが独自のキーではなく開発者の claude.ai ログインで Anthropic に認証する場合は、`Authorization` も転送してください。残りはゲートウェイがルーティング、属性、およびトレース用に使用でき、転送する必要はありません。

| ヘッダー | 説明 |
| :- | :- |
| `Authorization`、`x-api-key` | 開発者のゲートウェイ認証情報。開発者が設定した[認証情報変数](https://code.claude.com/docs/ja/llm-gateway-connect.md#set-the-credential-variable)に応じて、一方または両方のヘッダーに含まれます。[会社アカウントでのサインイン](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)を使用する場合、`Authorization` にはそのサインインのトークンが含まれます。claude.ai ログインを使用していて、ゲートウェイ認証情報も会社アカウントでのサインインもない場合、`Authorization` にはログインのトークンが含まれます |
| `anthropic-version` | API バージョン。現在は `2023-06-01`。Amazon Bedrock および Google Cloud の Agent Platform フォーマットリクエストは、`anthropic_version` ボディフィールドも含みます。その値はこのヘッダーの値ではなく、プロバイダー方言文字列です |
| `anthropic-beta` | リクエストの機能値をカンマで区切ったもの。ヘッダーをそのまま転送してください。個別の値を許可リストに登録しないでください。セットは Claude Code リリースで変わるためです。開発者が claude.ai ログインで認証する場合、このヘッダーはアップストリームが必要とする OAuth 機能も含み、それを削除するとそれらのリクエストは `401` で失敗します |
| `x-claude-code-session-id` | 現在の Claude Code セッションの一意の識別子。リクエストボディを解析せずに 1 つのセッションからのすべてのリクエストを集約するために使用してください |
| `x-claude-code-agent-id` | リクエストを発行した[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)の識別子。セッション内で Claude Code が生成したエージェントからのリクエストにのみ存在します。セッション ID と共に使用して、並列エージェントにコストを帰属させてください |
| `x-claude-code-parent-agent-id` | リクエストするエージェントを生成したエージェントの識別子。ネストされたエージェントにのみ存在します |

サブエージェント ID は、Claude Code がサブエージェントを起動するたびに新しく生成されます。チームメイトエージェント（[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)の名前付きメンバー）は、再接続全体で安定した名前ベースの ID を再利用します。どちらの場合も、ID はエージェントを識別し、人またはデバイスを識別しないため、エージェント ID ヘッダーをユーザー識別子として扱わないでください。

開発者が `ANTHROPIC_CUSTOM_HEADERS` を設定した場合、それらのヘッダーもリクエストに表示されます。[会社アカウントでのサインイン](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)を使用する場合、Claude Code はカスタムの `Authorization` または `x-api-key` ヘッダーを破棄します。

### ゲートウェイヒントヘッダー

Claude Code はルーティングヒントも送信できます。ゲートウェイまたはルーターがリクエストのスケジュール、キャッシュ、または帰属先の特定に使用できるリクエストごとの事実です。Claude Code v2.1.273 以降が必要です。

リクエストがそれらを含むかどうかは、Claude Code がそれをどこに送信するかによって異なります。

* Anthropic API への直接接続：デフォルトで送信されます
* カスタムベース URL：デフォルトでオフです。不明なヘッダーを拒否するプロキシはリクエストを失敗させるためです。それらを受け取るには、開発者向けに [`CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`](https://code.claude.com/docs/ja/env-vars) を設定してください。例えば、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)の `env` ブロックで設定できます
* Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、Claude Platform on AWS を含む他のバックエンド：`CLAUDE_CODE_GATEWAY_HINT_HEADERS=1` が設定されている場合にのみ送信されます

`CLAUDE_CODE_GATEWAY_HINT_HEADERS` を `0` に設定すると、すべての接続でヘッダーが停止します。

ヘッダーは以下の行にリストされているもののみを含みます。固定語彙、ツール名、期間、およびランダムプロンプト識別子です。プロンプトテキストまたはファイルコンテンツは含まれません。すべての値は印字可能な ASCII です。

| ヘッダー | 説明 |
| :- | :- |
| `x-claude-code-request-class` | このリクエストの種類：メイン会話のターンの場合は `main`、[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)のターンの場合は `subagent`、ワークフロー内で実行されているエージェントの場合は `workflow`、会話をコンパクト化する要約リクエストの場合は `compaction`、セッションタイトル、分類器、および要約などのサイドリクエストの場合は `auxiliary`。すべてのリクエストで送信されます |
| `x-claude-code-agent-type` | リクエストを発行したサブエージェントの種類：`Explore`、`Plan`、または `general-purpose` などの組み込みエージェント型名、ユーザー定義エージェントの場合は `custom`、[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)メンバーがリードのプロセスで実行されている場合は `teammate`、または [フォーク](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)の場合は `fork`。サブエージェント自身のターンにのみ存在します。サブエージェントのコンパクト化またはサイドリクエストはエージェント ID を保持しますが、タイプは含みません。ユーザーが選択したエージェント名は送信されません |
| `x-claude-code-compaction` | [コンテキスト圧縮](https://code.claude.com/docs/ja/prompt-caching.md#compacting-the-conversation)中に会話を要約するリクエストに存在します。値は何がトリガーしたかを示します。会話が[自動圧縮ウィンドウ](https://code.claude.com/docs/ja/model-config.md#context-window-and-auto-compaction)に近づいた場合は `auto`、`/compact` の場合は `manual`、API がリクエストが長すぎると拒否した場合は `reactive`。インタラクティブなターミナルセッションでの[アイドル時の圧縮](https://code.claude.com/docs/ja/settings-reference.md#idlecompaction)の場合も値は `auto` です。他のすべてのリクエストでは存在しません。これには、圧縮の前にバックグラウンドで要約を書き込むリクエストも含まれます |
| `x-claude-code-context-compacted` | コンパクト化後の最初のメイン会話リクエストに 1 回存在し、`x-claude-code-compaction` と同じ値を持ちます。このリクエストの前の会話プレフィックスはもう使用されないため、それをキーとしたキャッシュは削除できます |
| `x-claude-code-prev-tool-durations` | このリクエストが含む結果のツール呼び出しの測定実行時間。`<name>=<ms>;<name>=<ms>` として、例えば `Bash=742;Read=9`。同じ会話のツール呼び出しのバッチ後の次のリクエストで送信されます。メインセッションまたはサブエージェントから送信されます |
| `x-claude-code-prompt-id` | リクエストが処理するユーザープロンプトを識別するランダム UUID。1 つのプロンプトを処理するリクエストは値を共有します。これには、プロンプトが開始したサブエージェントのターンが含まれます。プロンプトに帰属しないリクエストはそれを省略します。セッションのリクエストをプロンプトでグループ化するために使用してください。Claude Code v2.1.283 以降が必要です |

`x-claude-code-prev-tool-durations` を解析する前に、Claude Code が値をどのように構築し、何を除外するかを確認してください。

* エントリ：実行されたツール呼び出しごとに 1 つ。その結果が収集された順序で、ミリ秒単位です
* キャップ：Claude Code は最大 32 エントリと 4 KB を送信し、最初のエントリを保持します
* エンコーディング：ツール名はパーセントエンコードされ、`%`、`;`、`=`、カンマ、スペース、および印字可能な ASCII 外の任意の文字をカバーします
* 解析：`;` で分割し、次に `=` で分割し、各名前をデコードします
* 不在：コンパクト化呼び出し、サイドリクエスト、および新しいプロンプトの最初のリクエストはそれを含みません。不足しているヘッダーをツールを実行しなかったターンとして読まないでください
* 時間：各エントリは権限プロンプトとフックを除外し、並列ツール呼び出しは各自の時間を報告するため、エントリの合計はリクエスト間のギャップと一致しません

### オープンリストとして転送

ヘッダーとボディフィールドをクローズドリストではなく、オープンリストとして扱ってください。Claude Code はリリース全体で機能を獲得し、新しい `anthropic-beta` 値、新しいリクエストボディフィールド、および時々新しい `anthropic-*` または `x-claude-code-*` ヘッダーとして到着します。

Anthropic フォーマットアップストリームに転送する場合、今日見ている値をホワイトリストに登録するのではなく、`anthropic-*` リクエストヘッダーとリクエストボディフィールドを変更なしで渡してください。観察されたリストに固定されたゲートウェイは、次の機能のヘッダーまたはフィールドを削除し、それを導入するリリースで壊します。

例外は Amazon Bedrock や Google Cloud の Agent Platform などの非 Anthropic アップストリームです。スキーマの違いを橋渡けするのはゲートウェイの仕事です。[機能パススルー](#feature-pass-through)を参照してください。

## レスポンスヘッダー

Claude Code はこれらのレスポンスヘッダーを読み取り、ストリームの停止を検出し、再試行するかどうかと再試行のタイミングを決定し、使用量制限を表示します。表には各ヘッダーについて返すべき内容を示しています。また、エラーレスポンスボディは未修正のまま転送してください。これにより Claude Code の[機能拒否リカバリー](#automatic-retry-and-error-forwarding)がアップストリームのエラーメッセージと一致させることができます。

| ヘッダー | 返すべき内容と理由 |
| :- | :- |
| `content-type` | ストリーム化された Anthropic Messages 形式のレスポンスでは `text/event-stream` を返し、Amazon Bedrock 形式のレスポンスでは `application/vnd.amazon.eventstream` を未修正のまま返してください。Amazon Bedrock 形式では[異なるタイプを返すとリクエストが失敗します](https://code.claude.com/docs/ja/amazon-bedrock.md#streaming-errors-behind-a-gateway-or-proxy) |
| `retry-after` | HTTP 日付ではなく整数秒を返してください。Claude Code は次の[自動再試行](https://code.claude.com/docs/ja/errors.md#automatic-retries)の前に少なくともその時間待機し、[`CLAUDE_CODE_RETRY_WATCHDOG`](https://code.claude.com/docs/ja/env-vars)セッション外では 60 を超える値は再試行を停止し、エラーを直ちに表示します |
| `x-should-retry` | アップストリームの値を未修正のまま渡してください。Claude Code はこのヘッダーを失敗したリクエストを再試行するかどうかを決定する際の 1 つの入力として読み取ります。`true` はレスポンスが再試行可能であることを示し、`false` は再試行不可能であることを示します。再試行回数、バックオフ、および Claude Code が再試行する失敗については、[自動再試行](https://code.claude.com/docs/ja/errors.md#automatic-retries)を参照してください |
| `anthropic-ratelimit-unified-*` | すべてのレスポンスでアップストリームの値を未修正のまま転送してください。Claude Code はこれらを成功したレスポンスで読み取り、claude.ai でサインインしている開発者にプラン制限に対する使用量を表示し、`429` では一時的なスロットルからプラン制限または支出上限を区別します。[使用量制限](https://code.claude.com/docs/ja/errors.md#usage-limits)を参照してください |

## システムプロンプト属性ブロック

Claude Code は、クライアント名とバージョン、および会話から派生したフィンガープリントを含む短い属性ブロックをシステムプロンプトの前に付加します。`api.anthropic.com` エンドポイントは、このブロックが変更されていない状態で最初のシステムブロックとして到着したときに処理前にブロックを削除するため、ファーストパーティのプロンプトキャッシュに影響しません。他のアップストリームはプロンプトの一部として受け取ります。

この除去は位置に基づいて行われるため、ゲートウェイが `system` 配列を変更せずに転送する場合にのみ機能します。他のシステムコンテンツを失わずにこのブロックをプロンプトから除外するには、次の手順を実行します。

* ゲートウェイが属性ブロックより前に別のシステムブロックを追加または移動すると、モデルが属性ブロックを参照し、そのブロックがプロンプトキャッシュキーの一部になります。受け取った `system` 配列を正確にそのまま転送し、ブロックを最初に保ちます。
* ブロックを独自の配列エントリに保ち、`system` を単一の文字列に変換しないでください。エンドポイントは属性ヘッダーで始まるマージされたブロックを属性全体として扱い、マージされたすべてのコンテンツ（システムプロンプトの残りを含む）を削除します。
* ゲートウェイがシステムコンテンツを再形成する必要がある場合は、[`CLAUDE_CODE_ATTRIBUTION_HEADER=0`](https://code.claude.com/docs/ja/env-vars) を設定して Claude Code がブロックを省略するようにしてください。Anthropic とクラウドプロバイダーの Claude エンドポイントは属性用にブロックを読み取るため、ゲートウェイで削除または移動するのではなく、クライアント側で省略してください。

この変数はゲートウェイとサードパーティキャッシング互換性のために存在し、プライバシーコントロールではありません。直接接続では、完全なリクエストはいずれにしても Anthropic API に送信されます。以下の両方が当てはまる場合、Claude Code は変数を `0` に設定した場合でも [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)の分類器リクエストでブロックを保持します。

* リクエストは `api.anthropic.com` に送信され、`ANTHROPIC_BASE_URL` が設定されていないか、そのホストを指定しており、サードパーティプロバイダーが選択されていません。
* アクティブな認証情報は [Anthropic プロファイルまたはフェデレーション認証情報](https://code.claude.com/docs/ja/authentication.md#anthropic-profiles-and-federation-credentials) ではありません。

分類器リクエストは Claude Code のシステムプロンプトの残りをスキップするため、これらのリクエストではブロックはリクエストボディ内でそれらを Claude Code トラフィックとして識別する唯一のマーカーです。いずれかの条件が失敗した場合、LLM ゲートウェイを通じて、サードパーティプロバイダー上で、またはプロファイルまたはフェデレーション認証情報がアクティブな場合、`0` を設定すると分類器リクエストからもブロックが削除されます。v2.1.229 より前では、この例外は存在しませんでした。`0` を設定するとそれらの分類器リクエストからブロックが削除され、API がリクエストを拒否したときに、auto モードは分類器に送信するすべてのアクションで失敗しました。

Claude Code v2.1.181 から、リクエストがカスタムベース URL を通じてルーティングされる場合、ブロックは会話の存続期間中安定しているため、完全なリクエストボディをキーとするゲートウェイ側プロンプトキャッシュは無効化せずに機能し、ゲートウェイが転送するすべてのプロバイダーは安定したプロンプトプレフィックスを受け取ります。v2.1.181 より前のバージョンでは、ブロックはリクエストごとのトークンを含み、リクエストのたびにシステムプロンプトの先頭が変わっていました。それらのバージョンでは、ゲートウェイが以下のいずれかを実装する場合は `CLAUDE_CODE_ATTRIBUTION_HEADER=0` を設定してください。

* リクエストボディをキーとするプロンプトキャッシュを実装します。
* Amazon Bedrock、Microsoft Foundry、Google Cloud の Agent Platform などのサードパーティプロバイダーにリクエストを転送します。Anthropic Messages 形式またはプロバイダー独自の形式で、変更されるプレフィックスはそのプロバイダー上のプロンプトキャッシュ再利用を削減します。

## 機能パススルー

Claude Code は `ANTHROPIC_BASE_URL` ゲートウェイを Anthropic フォーマットエンドポイントとして扱い、`api.anthropic.com` に送信するベータヘッダーとリクエストボディフィールドを送信します。ただし、直接接続用に予約されている小さな診断とデフォルトのセットは除きます。以下で説明するきめ細かいツールストリーミングデフォルトなど、そのセットはリリースごとに異なるため、その内容に依存しないでください。

きめ細かいツールストリーミングは直接接続デフォルトの 1 つです。リクエストがカスタムベース URL を通じてルーティングされるときはデフォルトでオフになり、開発者が [`CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING=1`](https://code.claude.com/docs/ja/env-vars) を設定するとゲートウェイはそれを受け取ります。

### ベータヘッダーとボディフィールドのペア

機能がボディフィールドを追加する場合、それらはベータヘッダーと組み合わされ、ペアは一緒に移動します。ヘッダーを削除しながらボディを渡すゲートウェイ、または Anthropic フォーマットボディを異なるスキーマのアップストリームに転送するゲートウェイは、`400` エラーを生成します。

リクエストボディをコンテンツ検査のために書き直したり秘匿化したりするゲートウェイは、削除と同じ方法でペアリングを壊すため、変更せずに検査してください。表は機能がペアリングから逸脱する場所を記載しています。

| 機能 | ヘッダーとボディペア | 壊れた場合の症状 | 修復 |
| :- | :- | :- | :- |
| [適応的推論](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level) | ベータヘッダーなし。Claude Code は Claude Opus 4.6、Claude Sonnet 4.6、Claude Haiku 5.5、Claude Fable 5 以降のモデルに `thinking: {"type": "adaptive"}` を送信し、ゲートウェイエイリアスなど認識しないモデル名を、フィールドを受け取る現在のモデルとして扱います | `thinking` フィールドまたは `adaptive` タグを命名する `400`。アップストリームモデルビルドがそれを受け入れない場合 | アップストリームをアップグレードしてください。Opus 4.6 および Sonnet 4.6 では、開発者は代わりに `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1` を設定できます |
| [コンテキスト管理](https://platform.claude.com/docs/en/build-with-claude/context-editing) | コンテキスト管理ベータヘッダーは `context_management` ボディフィールドと組み合わされます | `Extra inputs are not permitted` を含む `400`。ゲートウェイが Anthropic フォーマットリクエストを受け入れるが Amazon Bedrock に転送する場合に一般的です。v2.1.304 以降では、Claude Code は[このペアなしで自動的に再試行します](#automatic-retry-and-error-forwarding) | 両方を転送するか、[`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`](#disable-pre-release-capabilities) |
| [拡張コンテキスト](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)および[インターリーブ思考](https://platform.claude.com/docs/en/build-with-claude/extended-thinking#interleaved-thinking) | ベータヘッダーのみ。ボディフィールドなし | ヘッダーが削除されると静かに利用不可。アップストリームは機能リクエストを見ません | `anthropic-beta` をそのまま転送してください |
| ベータ[ツールフィールド](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | ツール関連ベータヘッダーは `strict` および `defer_loading` などのツールスキーマフィールドと組み合わされます | ボディがヘッダーなしで渡される場合、認識されないツールスキーマフィールドを命名する `400`。`defer_loading` については、[ツール検索なしでの再試行](#retry-without-tool-search)を参照してください | 両方を転送するか、[`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`](#disable-pre-release-capabilities) |
| [effort](https://platform.claude.com/docs/en/build-with-claude/effort)および[構造化出力](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) | `output_config` ボディフィールドは effort、構造化出力フォーマット、およびタスク予算設定を含みます。各々は独自のベータヘッダーと組み合わされます | `output_config` を命名する `400`。多くの場合 `Extra inputs are not permitted`。Amazon Bedrock および Google Cloud の Agent Platform アップストリーム上 | フィールドとそのヘッダーを一緒に転送するか、開発者に [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`](#disable-pre-release-capabilities) を設定してもらってください。この変数はフォーマットとタスク予算設定を削除しますが、effort は削除しません。フォーマットのみを削除するには、代わりに [`CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS=1`](https://code.claude.com/docs/ja/env-vars) を設定できます。これには v2.1.288 以降が必要です |
| 会話中のシステムメッセージ | ベータヘッダーなし。Claude Code は Claude Opus 4.8、それ以降にリリースされたモデル、および認識されないモデル ID に対して、一部のリマインダーや添付テキストを `messages` 内の `role: "system"` エントリとして送信します | `Unexpected role "system"` などの `400` | Claude Code は[システムメッセージなしで再試行します](#automatic-retry-and-error-forwarding)。Claude Opus 4.8 より前にリリースされたモデルのエイリアスでシステムメッセージを停止するには、配布する設定に [`modelOverrides` エントリ](#settings-for-unrecognized-model-ids)を追加してください |
| [ターンごとに設定される effort](https://code.claude.com/docs/ja/prompt-caching.md#changing-effort-level) | Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2、Fable 5.1 などのモデルでは、ベータヘッダーが `role: "system"` エントリ（システムメッセージ、または空のコンテンツを持つエントリ）上の `output_config.effort` と組み合わされます | ゲートウェイが空のエントリからフィールドを削除すると、`messages.N: system content must contain at least one block` を含む `400` | 両方を転送するか、たとえば[管理設定](https://code.claude.com/docs/ja/managed-settings.md)の `env` ブロックで [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`](#disable-pre-release-capabilities) を設定して、フィールドと空のエントリの送信を停止してください |
| auto モードでの[サーバー側分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review) | レビューを要求する `anthropic-beta` 値（現在は `dangerous-tool-use-2026-09-03`）は `safeguards` ボディフィールドと組み合わされます。レビュー結果はレスポンスの `safeguard_results` フィールドで返されます | ペアまたは結果が削除された場合、ツール使用 ID が書き換えられた場合、または `400` が値やフィールドを挙げる場合、Claude Code は独自の分類器リクエストにフォールバックすることがあります。Claude Code v2.1.345 以降では、[このフォールバックは 2027 年 2 月 16 日に終了します](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#when-the-fallback-ends)。v2.1.319 以降では、変数によって[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオフになっている `ANTHROPIC_BASE_URL` セッションは、すでにフォールバックがない場合があります。レスポンスが途中で切れた場合や読み取れない場合は、[判定のない拒否](https://code.claude.com/docs/ja/errors.md#the-server-returned-no-safety-verdict)になります | ヘッダーとフィールドを変更せずに転送してください。ゲートウェイが `anthropic-beta` 値を名前で許可する場合は、その値を許可し、フィールドも引き続き転送してください。`safeguard_results` とツール使用 ID を含め、レスポンスとストリーミングイベントを変更せずに返してください |
| [プロンプトキャッシング](https://code.claude.com/docs/ja/prompt-caching.md) | ベータペアリングなし。Claude Code は `cache_control` マーカーを `system` ブロックおよび `messages` エントリ（会話の途中で追加される `role: "system"` エントリを含む）に付加します | エラーなし。会話は毎ターン、キャッシュされていない入力として課金されます。`usage` でキャッシュアクティビティがほとんどまたはまったくない高い `input_tokens` として表示されます | `cache_control` が表示される場所ならどこでも変更なしで転送し、ブロック形式の `system` またはメッセージコンテンツをプレーン文字列に変換しないでください |
| [トークンカウント](https://platform.claude.com/docs/en/build-with-claude/token-counting) | ベータペアリングなし。`count_tokens` エンドポイントを使用します | エラーなし。Claude Code は文字ベースの推定にフォールバックするため、`/context` は概算カウントを表示します。Claude apps ゲートウェイでは、Claude Code は代わりに[課金対象のリクエストを送信してカウントを取得する](#optional-endpoints-and-startup-traffic)ことがあります | 正確なトークンカウントのためにエンドポイントを公開してください |

`ANTHROPIC_DEFAULT_*_MODEL_SUPPORTED_CAPABILITIES` [変数](https://code.claude.com/docs/ja/model-config.md)は、プロバイダー設定でのみモデル機能を宣言します：`CLAUDE_CODE_USE_BEDROCK`、`CLAUDE_CODE_USE_VERTEX`、`CLAUDE_CODE_USE_FOUNDRY`、および [`CLAUDE_CODE_USE_MANTLE`](https://code.claude.com/docs/ja/amazon-bedrock#use-the-mantle-endpoint)。`ANTHROPIC_BASE_URL` ゲートウェイの背後では効果がありません。

### 自動リトライとエラー転送

アップストリームがこれらの機能のいずれかを拒否した場合、Claude Code は拒否された部分を削除または変更してリクエストを自動的に再試行できます：

* `thinking.type` の値 `enabled` または `adaptive` がサポートされていないと `400` が示す場合、Claude Code はもう一方のタイプで 1 回再試行し、`thinking` フィールドは維持します。そのモデルへの以降のリクエストは、Claude Code が終了するまで切り替え後のタイプを使い続けます。v2.1.121 より前では、Claude Code は再試行しなかったため、[`thinking.type.enabled is not supported`](https://code.claude.com/docs/ja/errors#thinking-type-enabled-is-not-supported-for-this-model) が開発者に届いていました
* アップストリームが `messages` 配列内の `role: "system"` エントリを拒否した場合、Claude Code は会話中のシステムテキストをユーザーメッセージに移して 1 回再試行します。再試行が成功すると、会話内の以降のリクエストは、開発者が `/clear` コマンドを実行するか会話が圧縮されるまで、そのテキストをユーザーメッセージ内に保持します
* アップストリームが会話中のシステムメッセージの `cache_control` マーカーのみを拒否した場合、Claude Code はシステムメッセージを維持し、マーカーを移動して 1 回再試行します。その再試行と、Claude Code が終了するまでの以降のリクエストでは、マーカーは `messages` 内でシステムメッセージではない最後のエントリに付けられます
* アップストリームが[思考署名](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)を拒否する場合（`bound to a different conversation` という `400` を含む）、Claude Code はリクエストを以前の思考ブロックなしでリトライし、それらを後のすべてのリクエストから除外します。新しい応答には依然として思考が含まれます
* ゲートウェイまたはそのアップストリームが [advisor ツール](https://code.claude.com/docs/ja/advisor.md)エントリを `tools` で認識されないツールタイプとして拒否する場合、Claude Code はそのエントリとその `anthropic-beta` 値なしでリクエストを 1 回リトライします。[以降のリクエスト](#how-long-a-rejected-beta-value-stays-out)ではそれらが省略されます。Claude Code はこの拒否を `Input tag` の後にツールタイプを命名するメッセージを含む `400` または `422` レスポンスによって認識します。例えば `Input tag 'advisor_20260301'` です。v2.1.280 より前では、Claude Code はこの拒否をリトライしませんでした
* アップストリームが `output_config.effort` またはその `anthropic-beta` 値を拒否する場合、ゲートウェイにはそれらを除いたリクエストがもう一度届きます。[以降のリクエスト](#how-long-a-rejected-beta-value-stays-out)ではそれらが省略されます。ゲートウェイがアップストリームの `400` を変更せずに転送し、メッセージが次のいずれかに該当する場合、ゲートウェイ側の変更は不要です：
  * `Extra inputs are not permitted` とともに `output_config.effort` を挙げている
  * モデルが effort パラメーターをサポートしていないと述べている
  * `Unexpected value(s)` で始まり、`anthropic-beta` ヘッダーについて `effort-2025-11-24` を挙げている。v2.1.310 以降が必要です。[`ANTHROPIC_BETAS`](https://code.claude.com/docs/ja/env-vars) にこの値を含めている開発者は引き続きそれを送信して `400` を受け取るため、そのエントリを削除してもらってください
* アップストリームが `context_management` フィールドまたはその `anthropic-beta` 値を拒否する場合、ゲートウェイにはそれらを除いたリクエストがもう一度届きます。[以降のリクエスト](#how-long-a-rejected-beta-value-stays-out)ではそれらが省略されます。Claude Code はこの拒否をメッセージによって認識します。たとえば `context_management: Extra inputs are not permitted` を含むメッセージです。v2.1.304 より前では、Claude Code はこの拒否を再試行しませんでした
* `400` が別の `anthropic-beta` 値を名前で拒否した場合、[その値が再試行の対象であれば](#retry-without-a-rejected-beta-value)、ゲートウェイにはその値を除いたリクエストがもう一度届きます
* アップストリームが `strict` など `defer_loading` 以外のベータツールフィールドを拒否する場合、`400` は開発者に届きます。その前に、ゲートウェイには[ツール検索フィールドを除いた](#retry-without-tool-search)リクエストが再び届くことがあります。このようなフィールドの送信を停止するには、開発者に [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`](#disable-pre-release-capabilities) を設定してもらってください

`bound to a different conversation` 拒否は API の[保存された思考](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)チェックから来ます。これは、`system`、`tools`、または以前の `messages` コンテンツが思考を生成したリクエストと異なる場合に失敗します。そのコンテンツのいずれかを書き直すゲートウェイは、拒否自体を引き起こす可能性があります。[ライブラリ、プロキシ、およびゲートウェイ](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking#libraries-proxies-gateways)は、変更なしで渡すべき内容をカバーしています。

この再試行ロジックの大部分はアップストリームのエラー文言に一致するため、エラーレスポンスボディを変更なしで転送してください。アップストリームエラーを独自のエンベロープでラップするゲートウェイは、ステータスコードを保持する場合でも回復パスを壊します。ただし、エンベロープのメッセージが安定した `capability_rejected:` トークンを含む場合は除きます。[Claude apps ゲートウェイはクラウドプロバイダーのエラー文言をそれらのトークンに置き換えます](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#upstream-error-messages)。例えば `capability_rejected: prompt_too_long` です。

#### 変更なしで再試行し、次に以前の思考なしで再試行

ゲートウェイが返す `400` または `422` のエラーボディを Claude Code が認識できない場合、以前のターンの `thinking` または `redacted_thinking` ブロックを含んでいたリクエストを再試行することがあります。Claude Code は、エラーが一時的なものである場合に備えて 1 回、また拒否された思考署名についてゲートウェイがアップストリームのエラーボディを書き換えたかどうかを確認するためにもう 1 回再試行します。

ゲートウェイのログで 2 回の再試行を確認してください：

1. 同じボディの再送
2. それらのブロックを除いた同じボディ。ゲートウェイが最初の再試行に対して、Claude Code が認識できない `400` または `422` を再び返した場合にのみ送信されます

次の表は、ゲートウェイが再試行を受け入れた場合または拒否した場合に Claude Code が行うことと、ユーザーが行うべきことを示しています：

| ゲートウェイ | その後の動作 | 対応 |
| :- | :- | :- |
| 最初の再試行を受け入れる | 以降のリクエストにも引き続きそれらのブロックが含まれます | 何もする必要はありません |
| 最初の再試行を拒否し、2 回目を受け入れる | 以降のリクエストでもそれらのブロックが省略されます | ゲートウェイがアップストリームのエラーボディを書き換えない限り、何もする必要はありません。書き換える場合は、それらを変更せずに転送するか、アップストリームが思考署名を拒否したときに、書き換えたメッセージに `capability_rejected: thinking_signature` を含めてください。そうすると Claude Code は拒否を認識し、[ブロックを除いた 1 回の再試行](#automatic-retry-and-error-forwarding)を送信します。 |
| 両方の再試行を拒否する | [ツール検索なしでの再試行](#retry-without-tool-search)など、同じリクエストの別の再試行が続くことがあります。何も続かない場合、開発者には元のエラーと、それに続いて `If other sessions work and this one keeps failing, start a new session` が表示されます。以降のリクエストには再びそれらのブロックが含まれます。 | ゲートウェイがアップストリームのエラーボディを書き換える場合は、Claude Code がエラーを認識できるよう、それらを変更せずに転送してください。それ以外の場合は、何もする必要はありません。 |

たとえばゲートウェイがコンテンツポリシーに基づいて自らリクエストを拒否するなどの理由で両方の再試行を無効にするには、開発者に [`CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE`](https://code.claude.com/docs/ja/env-vars) を `1` に設定してもらってください。これには Claude Code v2.1.334 以降が必要です。再試行を無効にすると、2 回目の再試行で回復できたはずの会話は、開発者が新しいセッションを開始するまで失敗し続けます。

#### 拒否されたベータ値なしでの再試行

この再試行の対象となる `anthropic-beta` 値を `400` が名前で拒否した場合、ゲートウェイにはその値を除いたリクエストがもう一度届きます。[以降のリクエスト](#how-long-a-rejected-beta-value-stays-out)ではその値が省略されます。対象となる値のほとんどは v2.1.314 以降が必要です。

ゲートウェイが返す `400` のメッセージが次のいずれかの形式で値を含んでいれば、ゲートウェイ側の変更は不要です：

* **API の文**：`anthropic-beta` ヘッダーについてその値を挙げる `Unexpected value(s)` の文
* **`beta_header:` トークン**：`capability_rejected: beta_header:` の後に値が続くもの。[`capability_rejected:` トークン](#automatic-retry-and-error-forwarding)の一種です

この再試行は、独自の再試行を持つ値、Claude Code が認識しない値、値を挙げていないメッセージなどのケースには対応しません：

* **advisor やツール検索など、独自の再試行を持つ値**：ゲートウェイには代わりに[その機能独自の再試行](#automatic-retry-and-error-forwarding)が届きます
* **Claude Code が認識しない値**：開発者が `ANTHROPIC_BETAS` で設定した値は各リクエストに残るため、その開発者のリクエストは `400` で失敗し続けます。開発者にそのエントリを削除してもらってください
* **値を伴わない `invalid beta flag`**：Claude Code はアップストリームがどの値を拒否したかを推測します。推測対象となる値がリクエストに含まれていた場合、ゲートウェイにはその値を除いたリクエストが再び届きます。それでも `400` が開発者に届く場合は、ゲートウェイが拒否された値を上記いずれかの形式で挙げるようにしてください

#### 拒否されたベータ値が除外される期間

| アップストリームが拒否したもの | それを省略するリクエスト | 期間 |
| :- | :- | :- |
| advisor ツールタイプ、または advisor の `anthropic-beta` 値 | 同じベース URL へのリクエスト。`/advisor` は利用できません | Claude Code が終了するまで |
| `output_config.effort` またはその `anthropic-beta` 値 | 同じモデルへのリクエスト | Claude Code が終了するまで |
| `context_management`、または[名前による再試行](#retry-without-a-rejected-beta-value)の対象となるその他の `anthropic-beta` 値 | 同じ会話内のリクエスト | 会話が終了するか、メイン会話の圧縮時など Claude Code がプロンプトを再構築するまで |
| `context_management`、またはその再試行の対象となるその他の値で、エラーメッセージが `Unexpected value(s)` など拒否に関する API 独自の文で始まるか、`beta_header:` トークンを含む場合 | 拒否されたリクエストが指定していたモデルでの新しい会話も対象（`/clear` の後も含む） | Claude Code が終了するまで |

#### ツール検索なしでの再試行

v2.1.305 以降では、ツール検索を挙げる `400` または `422`、あるいは原因を認識できない `400` または `422` の後に、Claude Code は [`defer_loading` フィールドと `tool_reference` ブロック](https://code.claude.com/docs/ja/mcp#tool-search-through-a-gateway)を除いてリクエストを再送信します。再試行が成功すると、その会話内の以降のリクエストでもそれらは省略されます。

開発者のリクエストはゲートウェイ側で何も変更しなくても引き続き機能し、MCP ツールは事前に読み込まれます。Claude Code がツール検索を再度試みると、ゲートウェイでは、拒否されたリクエストとそれに続く再試行がもう一度確認されることがあります。ツール検索そのものについては、Claude Code はゲートウェイが `defer_loading` フィールドと `tool_reference` ブロックを、その `anthropic-beta` の値とともに転送することを想定しています。

### `metadata.user_id` の `fallback_check`

Claude Code は、[auto モードのサーバー側チェック](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)がセッションに届かない場合、自身の一部の分類器リクエストで、`metadata.user_id` 内の JSON 文字列に `"fallback_check":1` を追加します。このキーを持つリクエストを拒否しないでください。一部の拒否の後、Claude Code はそのリクエストがチェックしていたアクションを拒否します。

[API が組織からのこれらのリクエストの受け付けを停止した](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#stop-approval-prompts-behind-a-gateway)場合、API は `error.details.error_code` が `auto_mode_gateway_check_retired` である `400` を返します。ゲートウェイがエラーを書き換える場合は、`400` ステータスを維持し、`error.details.error_code` またはエラーメッセージに `auto_mode_gateway_check_retired` を残してください。

### `metadata.user_id` の `cc_entrypoint`

Claude Code は、ゲートウェイを経由するリクエストで、`metadata.user_id` 内の JSON 文字列に `cc_entrypoint` キーを追加することがあります。その値は[システムプロンプトの帰属ブロック](#system-prompt-attribution-block)にあるクライアント名（`cli` や `sdk-ts` など）です。リクエストはこのキーがなくても成功します。この名前をアップストリームに渡すには、`metadata.user_id` を変更せずに転送してください。Claude Code v2.1.346 以降が必要です。

Claude Code が `CLAUDE_CODE_ATTRIBUTION_HEADER=0` で実行されている場合、帰属ブロックとともにこのキーも省略されます。

### プレリリース機能を無効化

ゲートウェイまたはそのアップストリームがプレリリースの `anthropic-beta` 値やそれと組み合わされるボディフィールドを拒否し、両方の半分を転送できない場合は、開発者に `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定してもらってください。この変数を設定すると、Claude Code はプレリリース機能とそれと組み合わされる `anthropic-beta` 値の送信を停止します。対象には次のものが含まれます：

* コンテキスト管理とその `context_management` ボディフィールド
* `strict` や `defer_loading` などのベータツールスキーマフィールド。標準の `name`、`description`、`input_schema`、`cache_control` ツールフィールドは残ります
* 構造化出力の `output_config.format` フィールド。Claude Code v2.1.287 以降が必要です
* `output_config.task_budget` フィールド
* [MCP ツール検索](https://code.claude.com/docs/ja/mcp.md#scale-with-mcp-tool-search)。このため、[ツール検索が有効なまま](https://code.claude.com/docs/ja/mcp.md#configure-tool-search)の場合を除き、すべての MCP ツールが事前に読み込まれます

この変数はすべての `anthropic-beta` 値を削除するわけではありません。そのまま残るものには次のものがあります：

* 拡張コンテキスト、インターリーブ思考、および effort の `anthropic-beta` 値（クラウドプロバイダーもこれらを受け入れます）
* 最上位の `output_config.effort` フィールド。これを拒否するアップストリームについては、[自動リトライとエラー転送](#automatic-retry-and-error-forwarding)を参照してください
* 適応的推論の `thinking` フィールド（ベータヘッダーはありません）
* [会話中のシステムメッセージ](#feature-pass-through)を運ぶ `role: "system"` エントリ
* auto モードの[サーバー側分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)用の `anthropic-beta` 値と `safeguards` フィールド（`/status` で **Auto mode server** が `Enabled` と表示される場合など、そのレビューが有効なままのセッションの場合）
* サブスクリプション認証に必要な OAuth の `anthropic-beta` 値
* 開発者が [`ANTHROPIC_BETAS`](https://code.claude.com/docs/ja/env-vars) または [`CLAUDE_CODE_EXTRA_BODY`](https://code.claude.com/docs/ja/env-vars) を通じて自分で追加したヘッダー値とボディフィールド

ホストプラットフォームが Claude Code を埋め込み、[`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/ja/env-vars) を設定する場合、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` は Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、または [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)上の auto モードセッションが[分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)をサーバーに要求するのを停止しません。そのレビューは `anthropic-beta` 値と `safeguards` リクエストフィールドを追加します。

Claude Code v2.1.227 以降では、組織は [MCP ツール検索](https://code.claude.com/docs/ja/mcp.md#scale-with-mcp-tool-search)を[管理設定](https://code.claude.com/docs/ja/managed-settings.md)を通じてこの変数の下で有効に保つことができます。このオーバーライドが有効な場合に Claude Code が送信する内容は、接続方法によって異なります：

* HIPAA 設定のない直接接続、または `ANTHROPIC_BASE_URL` で設定されたゲートウェイを通じて接続している場合、Claude Code はツール検索ベータヘッダー、`defer_loading` ツールフィールド、および `tool_reference` ブロックを送信し続けます
* クラウドプロバイダー、または [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)を通じてサインインしている場合、オーバーライドは効果がありません
* [HIPAA 設定を受け取る](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)セッションでは、上書きは効果がなく、ツール検索はオフのままです

Claude Code が送信する機能セットはリリース全体で増加します。現在のベータヘッダー文字列については、[ベータヘッダーリファレンス](https://platform.claude.com/docs/en/api/beta-headers)を参照してください。観察されたリストに固定するのではなく、新しい Claude Code リリースに対してゲートウェイをテストしてください。

## auto モードのチェックをデバッグする

ゲートウェイの背後にいる開発者に [`this session isn't eligible`](https://code.claude.com/docs/ja/auto-mode-classifier-billing) や [`Auto mode can't check actions in this session`](https://code.claude.com/docs/ja/auto-mode-classifier-billing#stop-approval-prompts-behind-a-gateway) などのメッセージが表示される場合は、auto モードの[サーバー側チェック](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)がそれらの開発者に届いているかどうかを確認してください。サードパーティプロバイダー上の Claude Desktop をテストするには、[Test Auto mode checks on one device](https://claude.com/docs/third-party/claude-desktop/gateway#test-auto-mode-checks-on-one-device) の手順に従ってください。

セッションをテストするには、影響を受けている開発者が普段使用しているシェルで Claude Code v2.1.345 以降を使用します。それより前のバージョンでは、tool use ID を変更するゲートウェイを検出できないことがあります。ゲートウェイ経由で `claude --permission-mode auto` を実行します。最初のプロンプトの前に `/status` の **Auto mode server** 行を確認します。次に、Claude にシェルコマンドの実行を依頼し、応答の後にもう一度その行を確認します。

2 つの値から、次に何を確認すべきかがわかります。

* **両方とも `Enabled` で、コマンドが実行された場合**: ゲートウェイは [`safeguard_results`](#beta-header-and-body-field-pairs) を返しています。tool use ID も確認するには、[ログに記録されたリクエストを比較](#compare-a-logged-auto-mode-request)してください。このテストはストリーミングレスポンスのみを対象とするため、非ストリーミングレスポンスについても、ゲートウェイが同じフィールドをどのように扱っているかを確認してください。
* **両方とも `Enabled` だが、セッションに `auto mode's check had no usable answer` または [`gave no verdict`](https://code.claude.com/docs/ja/errors#the-server-returned-no-safety-verdict) と表示される場合**: レスポンスを途中で切り詰めるタイムアウトやバッファリングがないか確認してください。次に、レスポンスボディを書き換えるものがないか確認してください。フックなど、ゲートウェイ以外の原因については、リンク先の項目を参照してください。
* **値に `not offered here` が含まれる場合**: このセッションではチェックを利用できないため、サポートに連絡してください。
* **値に `not offered for this model` が含まれる場合**: セッションが古い Amazon Bedrock モデルで実行されているため、[auto モードがサポートする](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)モデルまたは推論プロファイルに切り替えてください。
* **セッション開始直後から `Disabled` の場合**: Claude Code はチェックなしでリクエストを送信しています。テスト対象のセッションについて、設定ファイルとシェルから [`CLAUDE_CODE_AUTO_MODE_SERVER=0`](https://code.claude.com/docs/ja/env-vars) を削除してください。ゲートウェイがベータ機能を受け付ける場合は、[`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`](#disable-pre-release-capabilities) も削除してください。

  `ANTHROPIC_BASE_URL` のゲートウェイで `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` が必要な場合は、それを残したまま、シェルまたはユーザー設定で `CLAUDE_CODE_AUTO_MODE_SERVER=1` を設定してください。管理設定で `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` が設定されている場合は、そこにも `CLAUDE_CODE_AUTO_MODE_SERVER=1` を設定してください。
* **Claude の応答後に `Disabled` または `Not reaching this session` に変わった場合**: [ログに記録されたリクエストを比較](#compare-a-logged-auto-mode-request)してください。`/status` に **Proxy** 行が表示されていて、[そのプロキシ](https://code.claude.com/docs/ja/network-config.md#proxy-configuration)が HTTPS トラフィックを検査している場合、チェックに必要なフィールドが削除されることがあります。プロキシの管理者に、プロキシの前後で同じ比較を行うよう依頼してください。

変更を行うたびに、Claude Code を再起動してもう一度確認してください。

見つかった問題は、[Claude Code 自体の分類器リクエストが終了する 2027 年 2 月 16 日](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#when-the-fallback-ends)より前に修正してください。

### ログに記録された auto モードのリクエストを比較する

ゲートウェイがどのヘッダー値やフィールドを削除または変更しているかを特定するには、[テストしたセッション](#debug-auto-mode-checks)のゲートウェイのログを使用します。`safeguards` フィールドを含んでゲートウェイに到達した最初のリクエストを見つけてください。セッションは失敗後にそのフィールドの送信を停止することがあるためです。

そのリクエストとそのレスポンスをゲートウェイの前後で比較し、次のうち欠落しているものや値が異なるものがあれば[パススルー](#beta-header-and-body-field-pairs)してください。

* リクエスト内の `safeguards` フィールドと `dangerous-tool-use-2026-09-03` ベータ値
* レスポンスの最後の `message_delta` イベント内、または非ストリーミングレスポンスのトップレベルにある `safeguard_results`
* レスポンス内の `tool_use` ID。開発者に `Auto mode couldn't check this action` が表示される場合は、まずこれらを確認してください。

アップストリームのレスポンスに `safeguard_results` フィールドがない場合は、ルートが[アップストリームが受け付ける形式](#format-mismatch-with-the-upstream)の Claude モデルで終わっていることを確認してください。また、チェックが[そのプラットフォームにまだ提供されていない](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#why-the-notice-appears)可能性もあります。

開発者に `Request too large` などのサイズエラーが表示される場合は、リクエストサイズの上限を確認してください。`safeguards` を含むリクエストは最大で約 1 MB 大きくなることがあるためです。

### カスタムモデル名に対応するために Claude Code を更新する

ゲートウェイまたは Microsoft Foundry のモデル名に、実際に提供するモデルより古いモデルの ID が含まれている場合にチェックが機能し続けるようにするには、Claude Code v2.1.348 以降を使用してください。そのような名前の場合、v2.1.347 より前のバージョンでは、[フック](https://code.claude.com/docs/ja/hooks.md)が変更したツール呼び出しや、[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)が返す作業に対するチェックが失敗することがあります。v2.1.347 は一部のゲートウェイの背後で失敗することがあるため、使用しないでください。

## モデル検出

`ANTHROPIC_BASE_URL` が Anthropic Messages フォーマットを公開するゲートウェイを指す場合、Claude Code はスタートアップ時にゲートウェイの `/v1/models` エンドポイントをクエリし、返されたモデルを `/model` ピッカーに追加できます。あなたまたはあなたの管理者が [`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker) ラインアップで `replaceBuiltInOptions` を設定した場合、Claude Code はピッカーから検出されたモデルを非表示にします。

開発者は [`CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`](https://code.claude.com/docs/ja/env-vars) を設定することで有効にします。独自の環境またはマネージド設定を通じて。検出はデフォルトでオフになっているため、共有 API キーでバックアップされたゲートウェイはすべてのユーザーにキーがアクセスできるすべてのモデルを表示しません。

### 検出が実行される場合

検出は Anthropic Messages フォーマットにのみ適用されます。以下の場合は実行されません：

* `ANTHROPIC_BASE_URL` も設定されている場合でも、任意の `CLAUDE_CODE_USE_*` プロバイダー変数が設定されている
* `ANTHROPIC_BASE_URL` が設定されていないか、`api.anthropic.com` を指している

検出は [非必須トラフィックがオフになっている](https://code.claude.com/docs/ja/llm-gateway-connect.md#turn-off-traffic-outside-the-gateway-path) 場合でも実行されます。リクエストはゲートウェイのみに送信されるためです。v2.1.257 より前では、非必須トラフィックがオフになっている間は検出は実行されませんでした。

### リクエストとレスポンス

リクエストはデフォルトで 3 秒のタイムアウト付きの `GET /v1/models?limit=1000` であり、リダイレクトはクレデンシャルがリダイレクトターゲットにリークされないように失敗として扱われます。タイムアウトより遅く応答するゲートウェイや、`/v1/models` をリダイレクトするゲートウェイ（`http` から `https` へのリダイレクトでも）は検出を静かに失敗させます。設定されたベース URL で直接エンドポイントを提供してください。

遅いゲートウェイにより長い時間を与えるには、[`CLAUDE_CODE_GATEWAY_MODEL_DISCOVERY_TIMEOUT_MS`](https://code.claude.com/docs/ja/env-vars#variables) を設定します。この変数には Claude Code v2.1.269 以降が必要です。

Claude Code は検出リクエストを以下の両方のクレデンシャルヘッダーで送信し、値が解決されないヘッダーは省略します。両方のヘッダーを送信するには Claude Code v2.1.248 以降が必要です。以前のバージョンは `ANTHROPIC_AUTH_TOKEN` が設定されている場合は `Authorization` のみを送信し、それ以外の場合は `x-api-key` のみを送信します。

* `Authorization`：`ANTHROPIC_AUTH_TOKEN` をベアラートークンとして、またはそれ以外の場合は [`apiKeyHelper`](https://code.claude.com/docs/ja/llm-gateway-connect#rotate-credentials-with-apikeyhelper) 値をベアラートークンとして。[会社アカウントでのサインイン](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)を使用する場合は、代わりにサインインのトークン。
* `x-api-key`：Claude Code が解決した API キー（`ANTHROPIC_API_KEY` など）。ヘルパー値が唯一の認証情報である場合、このヘッダーもそれを含むため、値は両方のヘッダーに到達します。会社アカウントでのサインインを使用する場合、Claude Code はこのヘッダーを省略します。

Claude Code は `ANTHROPIC_CUSTOM_HEADERS` からのすべてのヘッダーも送信します。カスタムヘッダーが空でない値を持つ場合、Claude Code はそれを同じ名前の組み込みヘッダーの代わりに送信し、名前を大文字と小文字を区別せずにマッチングします。会社アカウントでのサインインを使用する場合、カスタムの `Authorization` ヘッダーまたは `x-api-key` ヘッダーは破棄されます。

どちらのクレデンシャルヘッダーの値も解決されない場合、Claude Code は検出をスキップし、`claude --debug` セッションのデバッグログに `[gatewayDiscovery] skipped` 行を書き込みます。`ANTHROPIC_CUSTOM_HEADERS` を通じてのみクレデンシャルを提供する場合、Claude Code は検出をスキップします。

Claude Code はレスポンスの `data` 配列の各エントリから `id`、オプションの `display_name`、およびオプションの `description` を読み取ります：

```json theme={null}
{
  "data": [
    {
      "id": "claude-sonnet-4-6",
      "display_name": "Claude Sonnet 4.6",
      "description": "Default model for everyday coding tasks"
    },
    { "id": "claude-opus-4-8" }
  ]
}
```

Claude Code は `id` が文字列内の任意の場所に `claude` または `anthropic` を含むエントリを保持し、大文字と小文字を区別せずにマッチングし、残りを無視します。`vertex_ai/claude-sonnet-4-6` または `bedrock/anthropic.claude-sonnet-4-5` などのプロバイダープレフィックス付き ID はフィルターを通過します。どちらの部分文字列も含まない ID は通過しません。v2.1.223 より前では、Claude Code は `id` が `claude` または `anthropic` で始まる場合のみエントリを保持し、プロバイダープレフィックス付き ID を非表示にしていました。

### ピッカーエントリとキャッシング

ピッカーは、開発者が Claude Code で `/model` を実行するときに開く対話型モデルリストです。各検出されたエントリは、ゲートウェイが `id` と異なるものを送信する場合、`display_name` をその名前として使用します。それ以外の場合、エントリは Claude Code が [`id` を認識する](https://code.claude.com/docs/ja/model-config#customize-pinned-model-display-and-capabilities) 場合はモデルの名前を表示し、認識しない場合は `id` を表示します。たとえば、`id` が `my-gateway-claude-sonnet-4-6` で `display_name` がないエントリは `Sonnet 4.6` として表示されます。

検出は [`availableModels` マネージド設定](https://code.claude.com/docs/ja/settings-reference#availablemodels) が許可するモデルのみを追加します。

各エントリはモデルの `description` も表示し、1 行に折りたたまれます。`description` がないエントリは代わりに「From gateway」と表示されます。v2.1.257 より前では、すべての検出されたエントリが「From gateway」と表示されていました。

検出された ID は、ピッカーに既に存在する行と一致する場合、独自の行を取得しません：

* 同じ ID：検出された ID は既存の行の ID と正確に一致するか、2 つの ID は同じ [Fable](https://code.claude.com/docs/ja/model-config.md#work-with-fable) バージョンのスペルです。
* 組み込みエイリアスと同じモデル：検出された明示的な ID が、組み込みエイリアスが現在解決されるモデルを指している場合、ピッカーはエイリアス行のみを表示します。たとえば、`sonnet` が `claude-sonnet-5-5` に解決される間、検出された `claude-sonnet-5-5` は `sonnet` 行に折りたたまれ、検出された `claude-sonnet-5` は依然として独自の行を取得します。

結果は `~/.claude/cache/gateway-models.json`（Windows では `%USERPROFILE%\.claude\cache\gateway-models.json`）にキャッシュされ、起動のたびに更新されます。[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) を設定した場合、キャッシュは `~/.claude` ではなく、そのディレクトリ配下に保存されます。リクエストが失敗した場合やゲートウェイが `/v1/models` を実装していない場合、ピッカーは前回の起動時にキャッシュされた一覧、または組み込みのモデル一覧にフォールバックします。ゲートウェイが検出フィルターに一致しないエイリアスで Claude モデルを提供している場合、開発者は[モデル設定](https://code.claude.com/docs/ja/model-config.md)の変数を使用して、それらのエイリアスを手動で追加できます。

## 関連リソース

ゲートウェイドキュメントセットの残りと基礎となる API リファレンス：

* [ゲートウェイの概要](https://code.claude.com/docs/ja/gateways.md)：ゲートウェイとは何か、および Claude アプリゲートウェイと別の製品の間で選択する方法
* [その他の LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)：組織が実行するゲートウェイをロールアウトする方法、および claude.ai サブスクリプションとどのように相互作用するか
* [組織用 LLM ゲートウェイのロールアウト](https://code.claude.com/docs/ja/llm-gateway-rollout.md)：このガイドを使用する管理者チェックリスト
* [Claude Code を LLM ゲートウェイに接続](https://code.claude.com/docs/ja/llm-gateway-connect.md)：開発者ごとの設定とトラブルシューティング表
* [ベータヘッダーリファレンス](https://platform.claude.com/docs/en/api/beta-headers)：現在の `anthropic-beta` 値のセット
* [Messages API](https://platform.claude.com/docs/en/api/messages)：Anthropic フォーマットゲートウェイが実装する API フォーマット
