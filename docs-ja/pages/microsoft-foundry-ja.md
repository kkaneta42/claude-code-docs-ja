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

# Microsoft Foundry 上の Claude Code

> Microsoft Foundry を通じて Claude Code を構成する方法について学びます。セットアップ、構成、トラブルシューティングを含みます。

**Deploying Claude Code across your organization?** Talk to sales about enterprise plans, SSO, and centralized billing.

View plans
Contact sales

このページでは、Claude Code CLI 用に Microsoft Foundry をセットアップする方法について説明します。

> [!NOTE]
>
> Claude Desktop アプリの **Code** タブで Microsoft Foundry を使用するには、ユーザー自身または管理者がアプリを設定します。
>
> * **組織がアプリをインストールした場合**：管理者に [Microsoft Foundry 用に設定する](https://claude.com/docs/third-party/claude-desktop/foundry)よう依頼してください
> * **自分でアプリをインストールする場合**：[単一マシンのセットアップ手順](https://claude.com/docs/third-party/claude-desktop/installation#single-machine-setup)に従い、[Microsoft Foundry の接続値とモデル値](https://claude.com/docs/third-party/claude-desktop/foundry#configure-the-app)を入力してください

## 前提条件

Microsoft Foundry で Claude Code を構成する前に、以下を確認してください：

* Microsoft Foundry へのアクセス権を持つ Azure サブスクリプション
* Microsoft Foundry リソースとデプロイメントを作成するための RBAC 権限
* Azure CLI がインストールされ、構成されている（オプション - 認証情報を取得する別のメカニズムがない場合のみ必要）

> [!NOTE]
>
> Claude Code を複数のユーザーにデプロイする場合は、[モデルバージョンをピン留めして](#4-pin-model-versions)、ロールアウト前に実施してください。

## セットアップ

### 1. Microsoft Foundry リソースをプロビジョニングする

まず、Azure で Claude リソースを作成します：

1. [Microsoft Foundry ポータル](https://ai.azure.com/)に移動します
2. 新しいリソースを作成し、リソース名をメモします
3. Claude モデルのデプロイを作成します。各デプロイに付与する名前をメモしてください。ステップ 4 でこれらの名前をモデル変数として設定します：

   * Claude Opus
   * Claude Sonnet
   * Claude Haiku

   デプロイを設定する際に、[ホスティングオプション](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)も選択します。これにより、推論が Azure で実行されるか、Anthropic インフラストラクチャで実行されるかが決まります。

### 2. Azure 認証情報を構成する

Claude Code は Microsoft Foundry の 3 つの認証方法をサポートしています。セキュリティ要件に最適な方法を選択してください：

* [API キー](#use-an-api-key)：Microsoft Foundry ポータルからキーをコピーし、`ANTHROPIC_FOUNDRY_API_KEY` として設定します
* [Microsoft Entra ID](#use-microsoft-entra-id)：Claude Code は Azure SDK のデフォルト認証情報チェーンを通じて（たとえば `az login` セッションから）トークンを取得するため、API キーを保存する必要がありません
* [ベアラートークン](#use-a-bearer-token)：別のプロセスが Microsoft Entra ID アクセストークンを取得し、それを `ANTHROPIC_FOUNDRY_AUTH_TOKEN` で渡します

> [!NOTE]
>
> Microsoft Foundry を使用する場合、認証が Azure 認証情報を通じて処理されるため、`/logout` コマンドは利用できません。

#### API キーを使用する

Microsoft Foundry ポータルからキーをコピーし、環境変数として設定します：

1. Microsoft Foundry ポータルでリソースに移動します
2. **Endpoints and keys** セクションを開きます
3. **API キー**をコピーします
4. 環境変数を設定します。`your-azure-api-key` をコピーしたキーに置き換えます：

```bash theme={null}
export ANTHROPIC_FOUNDRY_API_KEY=your-azure-api-key
```

#### Microsoft Entra ID を使用する

`ANTHROPIC_FOUNDRY_API_KEY` と `ANTHROPIC_FOUNDRY_AUTH_TOKEN` を設定しないままにします。すると Claude Code は Azure SDK の[デフォルト認証情報チェーン](https://learn.microsoft.com/en-us/azure/developer/javascript/sdk/authentication/credential-chains#defaultazurecredential-overview)を使用します。
これは、ローカルおよびリモートワークロードを認証するためのさまざまな方法をサポートしています。

ローカルマシンでは、Azure CLI でサインインします：

```bash theme={null}
az login
```

ID に必要なロールについては、[Azure RBAC 設定](#azure-rbac-configuration)を参照してください。

#### ベアラートークンを使用する

Claude Code は、すべてのリクエストで `ANTHROPIC_FOUNDRY_AUTH_TOKEN` の値を `Authorization: Bearer` ヘッダーとして送信します。ホストアプリケーションやサインインスクリプトなど、別のプロセスがすでにアクセストークンを取得している場合に、このオプションを使用します。

変数を、Microsoft Entra ID がリソース用に発行したベアラートークンに設定します：

```bash theme={null}
export ANTHROPIC_FOUNDRY_AUTH_TOKEN=your-entra-access-token
```

`ANTHROPIC_FOUNDRY_AUTH_TOKEN` は `ANTHROPIC_FOUNDRY_API_KEY` およびデフォルト認証情報チェーンより優先されます。

### 3. Claude Code を構成する

Microsoft Foundry を有効にするには、以下の環境変数を設定します：

```bash theme={null}
# Microsoft Foundry 統合を有効にする
export CLAUDE_CODE_USE_FOUNDRY=1

# Azure リソース名（{resource} をリソース名に置き換えます）
export ANTHROPIC_FOUNDRY_RESOURCE={resource}
# または完全なベース URL を提供します：
# export ANTHROPIC_FOUNDRY_BASE_URL=https://{resource}.services.ai.azure.com/anthropic
```

`ANTHROPIC_FOUNDRY_RESOURCE` には、`my-resource` のようにリソース名のみを設定します。URL やホスト名を設定した場合、メッセージを送信した時点で Claude Code は[それを拒否します](https://code.claude.com/docs/ja/errors.md#anthropic-foundry-resource-must-be-a-foundry-resource-name)。

### 4. モデルバージョンをピン留めする

> [!WARNING]
>
> すべてのデプロイに対して特定のモデルバージョンをピン留めしてください。ピン留めなしでは、`sonnet` や `opus` などのモデルエイリアスが Claude Code の Microsoft Foundry 用の組み込みデフォルトに解決されます。このデフォルトは最新リリースより遅れている可能性があり、アカウントでまだ利用できない場合があります。
>
> リソースにデフォルトのモデルのデプロイがない場合、Claude Code は古いモデルに切り替えるか、リクエストが失敗します。切り替えが発生すると、`Switched to <fallback> because <model> is not available` で始まるメッセージが表示されます。Azure デプロイを作成するときは、「最新に自動更新」ではなく、特定のモデルバージョンを選択してください。

Microsoft Foundry での各エイリアスのデフォルトバージョンについては、[モデルエイリアス](https://code.claude.com/docs/ja/model-config.md#model-aliases)を参照してください。

[デプロイ](#1-provision-microsoft-foundry-resource)した各モデルについて、対応する変数（Opus モデルの場合は `ANTHROPIC_DEFAULT_OPUS_MODEL` など）をデプロイ名に設定します。

この例では、モデル ID にちなんだ名前のデプロイを使用しています：

```bash theme={null}
export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-8'
export ANTHROPIC_DEFAULT_SONNET_MODEL='claude-sonnet-5'
export ANTHROPIC_DEFAULT_HAIKU_MODEL='claude-haiku-4-5'
```

セッションタイトル生成などのバックグラウンドタスクは、通常は Haiku クラスモデルである小型/高速モデルを使用します。Microsoft Foundry では、すべてのアカウントが Haiku デプロイを持っているわけではないため、Claude Code はこれをプライマリモデルにデフォルト設定します。バックグラウンドタスクに Haiku を使用するには、上記のように、アカウントで利用可能な Haiku デプロイに `ANTHROPIC_DEFAULT_HAIKU_MODEL` を設定します。

現在および従来のモデル ID については、[モデル概要](https://platform.claude.com/docs/en/about-claude/models/overview)を参照してください。環境変数の完全なリストについては、[モデル設定](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments)を参照してください。

[プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md)は自動的に有効になります。デフォルトの 5 分ではなく 1 時間のキャッシュ TTL をリクエストするには、以下の変数を設定します。1 時間の TTL でのキャッシュ書き込みはより高いレートで課金されます：

```bash theme={null}
export ENABLE_PROMPT_CACHING_1H=1
```

メインの会話と、Claude Code がその外部で実行するリクエストとで異なる TTL を設定するには、[TTL を自分で選択](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself)してください。

### 5. Claude Code を実行する

環境変数を設定したら、プロジェクトディレクトリから Claude Code を起動します：

```bash theme={null}
claude
```

Claude Code は環境から `CLAUDE_CODE_USE_FOUNDRY` およびその他の Microsoft Foundry 変数を読み込み、最初のプロンプトで Azure リソースに接続します。Amazon Bedrock および Google Cloud の Agent Platform とは異なり、Microsoft Foundry には対話型セットアップウィザードがありません。

セットアップを確認するには、Claude Code 内で `/status` を実行します。API プロバイダー行に `Microsoft Foundry` が表示され、設定したリソース名またはベース URL が表示されます。

## Azure RBAC 構成

Microsoft Entra ID、またはそれが発行したベアラートークンで認証する場合は、Foundry リソースに対して ID に `Foundry User` ロールまたは `Cognitive Services User` ロールを割り当ててください。`Foundry User` は、以前の名前である `Azure AI User` で表示される場合もあります。

これらのロールが要件を満たさない場合は、カスタムロールについて [Microsoft Foundry RBAC ドキュメント](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry)を参照してください。

## 1M トークンのコンテキストウィンドウ

Microsoft Foundry では、Fable モデル、Sonnet 5 以降、Haiku 5.5、Opus 4.7 以降は、デフォルトで [1M トークンのコンテキストウィンドウ](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)で動作します。これらのモデルでは、Claude Code がモデルと照合できるデプロイ名であれば、`[1m]` サフィックスを省略できます。

> [!NOTE]
>
> Claude Code は、モデル変数に指定されたデプロイ名からモデルを読み取ります。各デプロイには `claude-opus-4-8` のようにモデル ID を名前として付けるか、[`modelOverrides`](https://code.claude.com/docs/ja/model-config#override-model-ids-per-version) でモデルをデプロイ名にマッピングしてください。

次の `settings.json` のエントリは、`team-opus-prod` という名前のデプロイが Opus 4.8 を提供していることを Claude Code に伝えます。

```json theme={null}
{
  "modelOverrides": {
    "claude-opus-4-8": "team-opus-prod"
  }
}
```

代わりに 200K のウィンドウを維持するには、[`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/ja/model-config#turn-off-1m-context) を設定します。

Claude Code がデプロイ名をモデルと照合できない場合、デフォルトで 1M のウィンドウを想定します。そのため、デプロイしたモデルが受け付けるウィンドウがそれより小さい場合は、[実際のウィンドウを設定](https://code.claude.com/docs/ja/model-config.md#correct-the-window-for-a-gateway-or-custom-model-id)してください。v2.1.323 より前では、Claude Code はデフォルトで 200K を想定していたため、これらのバージョンでは、モデルが 1M を受け付ける場合、モデル変数に設定した名前に `[1m]` を付加してください。

Opus 4.6 と Sonnet 4.6 は、[サードパーティデプロイ向けにモデルを固定する](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments)で説明されているように、`ANTHROPIC_DEFAULT_OPUS_MODEL` または `ANTHROPIC_DEFAULT_SONNET_MODEL` のデプロイ名に `[1m]` を付加すると 1M のウィンドウを利用できます。v2.1.287 より前では、Microsoft Foundry 上の Fable モデルおよび Opus 4.7 以降でもこのサフィックスが必要で、付けない場合はデフォルトで 200K のウィンドウで動作していました。

## トラブルシューティング

「Failed to get token from azureADTokenProvider: ChainedTokenCredential authentication failed」というエラーが表示される場合：

* 環境で Entra ID を構成するか、`ANTHROPIC_FOUNDRY_API_KEY` を設定してください。

最初のプロンプトで接続エラーが繰り返される場合、リクエストが失敗する場合：

* `ANTHROPIC_FOUNDRY_RESOURCE` がプレースホルダーではなく、実際のリソース名に設定されていることを確認してください。Claude Code はこの値からエンドポイント URL を構築するため、不正な名前は存在しないホストを指します。

API が `The requested model is not available from any serving location permitted for this request` でリクエストを拒否する場合：

* [モデルを設定した場所](https://code.claude.com/docs/ja/model-config.md#setting-your-model)または[モデルを固定した場所](#4-pin-model-versions)で、以前のモデルバージョンのデプロイに切り替えてください。

## その他のリソース

* [Microsoft Foundry ドキュメント](https://learn.microsoft.com/en-us/azure/ai-foundry/what-is-azure-ai-foundry)
* [Microsoft Foundry モデル](https://ai.azure.com/explore/models)
* [Microsoft Foundry 価格](https://azure.microsoft.com/en-us/pricing/details/ai-foundry/)
