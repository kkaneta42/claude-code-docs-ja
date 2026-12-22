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

# その他の LLM ゲートウェイ

> 組織が既に実行している LLM ゲートウェイを通じて Claude Code をルーティングします。Claude Code をゲートウェイに接続する方法、組織向けのロールアウト、Claude Code がゲートウェイに送信する内容について説明します。

このセクションでは、[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) ではなく、組織が既に実行しているゲートウェイ製品を使用する方法について説明します。ゲートウェイとは何か、Claude Code とプロバイダー間にどのように位置するか、Claude apps gateway と別の製品のどちらを選択するかについては、[ゲートウェイの概要](https://code.claude.com/docs/ja/gateways.md)を参照してください。

> [!NOTE]
>
> * 既存のゲートウェイに接続する開発者の場合：[Claude Code をゲートウェイに接続](https://code.claude.com/docs/ja/llm-gateway-connect.md)
> * 組織向けのゲートウェイをロールアウトする管理者の場合：[ゲートウェイをデプロイして配布](https://code.claude.com/docs/ja/llm-gateway-rollout.md)
> * ゲートウェイ製品を設定している場合：[ゲートウェイ互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md)

[サポートされている API 形式](https://code.claude.com/docs/ja/llm-gateway-protocol.md#api-formats)を公開するゲートウェイはすべて機能します。Anthropic は、サードパーティゲートウェイ製品を推奨、保守、または監査していません。また、任意のゲートウェイを通じて Claude Code を非 Claude モデルにルーティングすることはサポートしていません。ゲートウェイを独自のドキュメントに従ってデプロイしてから、以下の[ロールアウト手順](#roll-out-a-gateway)で Claude Code 側を完了してください。

## ゲートウェイが提供するもの

ゲートウェイは、組織が以下を管理する 1 つの場所を提供します：

* **認証情報**：プロバイダーキーはサーバー側に留まり、開発者はゲートウェイ認証情報を保持します
* **使用状況追跡**：リクエストを処理するプロバイダーに関係なく、開発者またはチームごとに使用状況を属性付けします
* **コスト管理**：予算とレート制限を 1 つの場所で実施します
* **監査ログ**：コンプライアンスのためにすべてのモデルリクエストをログに記録します
* **プロバイダー切り替え**：開発者マシンに触れることなく、ゲートウェイ設定でプロバイダーを変更します

プロバイダー切り替え以外のすべてが、アップストリームが Anthropic の API であるか[クラウドプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)であるかに関わらず適用されます。プロバイダー切り替えが開発者マシンの再設定なしで機能するには、アップストリームに関わらず、ゲートウェイが単一の [Anthropic 形式エンドポイント](https://code.claude.com/docs/ja/llm-gateway-protocol.md#api-formats)を公開する必要があります。プロバイダー独自の形式を公開するゲートウェイは、クライアント設定をそのプロバイダーに結び付け、[Claude Code が送信する内容と適用するデフォルトが変わります](https://code.claude.com/docs/ja/llm-gateway-protocol.md#how-the-connection-method-changes-client-behavior)。

トレードオフとして、ゲートウェイは組織が運用するインフラストラクチャになります。Claude Code は各リリースで機能を追加し、ゲートウェイがそれらを転送しない場合、対応する機能が破損するため、Claude Code の進化に合わせてゲートウェイ製品を最新に保つ必要があります。[ゲートウェイ互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md)では、何を転送するかについて説明しています。

## ゲートウェイをロールアウトする

組織に LLM ゲートウェイをロールアウトする準備ができたら、選択するゲートウェイ製品に関わらず、シーケンスは同じです：

1. ゲートウェイをデプロイし、転送するリクエストを認証できるようにプロバイダー認証情報を提供します。
2. 各開発者にゲートウェイ認証情報を発行し、使用状況が開発者に属性付けられ、オフボーディングが 1 つの認証情報を取り消すようにします。
3. [管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)とシークレットツーリングを通じて設定を配布し、すべてのマシンがベース URL と認証情報を受け取るようにします。両方が配布されると、開発者は何も設定しません。設定配布が整っていない場合、開発者は[接続ページ](https://code.claude.com/docs/ja/llm-gateway-connect.md)に従って変数を自分で設定します。
4. 各開発者に[Claude Code で設定を確認](https://code.claude.com/docs/ja/llm-gateway-connect.md#check-for-an-existing-configuration)させ、配布の問題がゲートウェイに依存する前に表面化するようにします。

[組織向けの LLM ゲートウェイをロールアウト](https://code.claude.com/docs/ja/llm-gateway-rollout.md)では、各ステップを説明し、各ステップで配布する設定ファイルを示しています。ゲートウェイは組織セットアップの 1 つの部分です。ポリシー実施、使用状況の可視性、データ処理の決定については、[組織向けに Claude Code をセットアップ](https://code.claude.com/docs/ja/admin-setup.md)を参照してください。

`ANTHROPIC_BASE_URL` を通じて到達するゲートウェイを、管理対象マシンが使用できる唯一の宛先にするには、同じ管理設定ファイルで [`allowedProviders`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) を `["customEndpoint"]` に設定し、ゲートウェイの `ANTHROPIC_BASE_URL` をそのファイルの `env` ブロックに配置します。Claude Code はその後、Anthropic に直接接続する場合や開発者独自のプロキシを含む他の場所を指すセッションを拒否し、`ANTHROPIC_BASE_URL` をそこに設定した値でのみ受け入れます。`ANTHROPIC_BEDROCK_BASE_URL` などのプロバイダー固有のエンドポイント変数を通じて到達するゲートウェイの場合、`allowedProviders` エントリはどの変数をピン留めするかを指定します。Claude Code v2.1.285 以降が必要です。

> [!NOTE]
>
> Desktop が claude.ai にサインインしている場合、[ユーザーのマシン上で直接実行される](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies) Cowork セッションは [`"anthropic"`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) として扱われます。MDM ポリシーまたは管理設定ファイルで `allowedProviders` から `"anthropic"` を除外すると、そのセッションは拒否されます。含めると、このリストは Anthropic に直接送信されるセッションも許可します。

## サブスクリプションとゲートウェイ

[ゲートウェイ認証情報変数](https://code.claude.com/docs/ja/llm-gateway-connect.md#set-the-credential-variable)または `apiKeyHelper` がアクティブな場合、リクエストは開発者の claude.ai サブスクリプションログインの代わりにその認証情報を使用し、サブスクリプションの使用制限は適用されません。Claude Code はマシンに保存された claude.ai ログインを保持していますが、それらのリクエストでは送信しません。そのトラフィックは、ゲートウェイが転送する認証情報の所有者（組織の Anthropic Console アカウント、またはゲートウェイがそこにルーティングする場合の Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry アカウント）にトークンごとに請求されます。

[`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/ja/llm-gateway-connect#set-the-base-url-and-credential)は Claude Code をゲートウェイに指し示す変数です。ゲートウェイ認証情報も[会社アカウントでのサインイン](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)もなしにその変数のみを設定しても、サブスクリプションは置き換わりません。リクエストはゲートウェイ経由でルーティングされますが、保存された claude.ai ログインはアクティブな認証情報のままなので、その使用制限と請求が適用されます。このトラフィックを Anthropic に渡すゲートウェイは、`Authorization` と `anthropic-beta` の OAuth 機能を転送する必要があります。[リクエストヘッダーリファレンス](https://code.claude.com/docs/ja/llm-gateway-protocol.md#request-headers)を参照してください。

## ゲートウェイセッションで動的ワークフローをオフのままにする

[Claude Code の管理者設定](https://claude.ai/admin-settings/claude-code)ページで[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)をオフにしても、`ANTHROPIC_BASE_URL` が LLM ゲートウェイを指しているセッションでは、開発者は引き続き動的ワークフローを実行できます。そのようなセッションでは、`/status` の `Organization policy` 行に `not fetched with a custom ANTHROPIC_BASE_URL` と表示されます。この変数は、開発者のシェルや設定ファイル（リポジトリの `.claude/settings.json` を含む）から設定される可能性があります。

ワークフローをオフのままにするか、ゲートウェイをブロックするには、[管理設定ファイルまたは MDM ポリシー](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)で次のいずれかのキーを設定します。

* **ワークフローをオフのままにする**: [`disableWorkflows`](https://code.claude.com/docs/ja/settings-reference#disableworkflows) を `true` に設定します
* **ゲートウェイをブロックする**: [`allowedProviders`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) を `["anthropic"]` に設定します。これにより、Claude Code は LLM ゲートウェイや Amazon Bedrock などのクラウドプロバイダーを使用するセッションの開始を拒否します。Claude Code v2.1.285 以降が必要です。

ファイルと[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)など、[複数のソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)から管理設定を配信している場合は、各ソースで同じキーを設定してください。

## 関連ページ

* [ゲートウェイの概要](https://code.claude.com/docs/ja/gateways.md)：ゲートウェイの仕組みと Claude apps gateway と別の製品のどちらを選択するかについて
* [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway)：SSO サインインと OTLP テレメトリを備えた Anthropic の自己ホスト型ゲートウェイ
* [Claude Code を LLM ゲートウェイに接続](https://code.claude.com/docs/ja/llm-gateway-connect.md)：自分のマシンでベース URL と認証情報を設定し、サーフェスごとの設定とトラブルシューティングテーブルを含みます
* [組織向けの LLM ゲートウェイをロールアウト](https://code.claude.com/docs/ja/llm-gateway-rollout.md)：ゲートウェイをデプロイし、開発者認証情報を発行し、管理設定を配布するための管理者チェックリスト
* [ゲートウェイ互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md)：Claude Code がゲートウェイに送信するもの、ゲートウェイを設定する運用者向け、エンドポイント、転送するヘッダー、機能パススルーをカバーしています
