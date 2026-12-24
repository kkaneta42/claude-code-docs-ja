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

# セルフホスト型 Agent Proxy

> セルフホスト型セッション向けのセルフホスト型 Agent Proxy について、リクエストがどのように通過するか、認証情報がどこから来るか、主な制限事項を説明します。

セルフホスト型 Agent Proxy は、[セルフホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments)内の Claude Code セッションと、それらが呼び出すサービスとの間に、自社ネットワーク内で実行するプロキシです。これを使用すると、セルフホスト型の[ランナー](https://code.claude.com/docs/ja/self-hosted-environments#key-concepts)上のセッションで、claude.ai 上の [Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)のうち[そのセッションに適用されるもの](#which-sessions-get-bundle-credentials)を使用できます。バンドルとは、コネクタや許可ドメインなどのアクセスを名前付きでまとめたもので、Claude Tag で作成します。

プロキシは、セッションのリクエストを転送する前に Anthropic に確認します。Anthropic がリクエストを許可すると、プロキシは組織がそのリクエストのホスト用に保存した認証情報を追加し、リクエストを転送します。これにより、セッションにサービスの認証情報を渡すことなく、社内の API やツールをセッションから使用できます。プロキシのセットアップについては、[セルフホスト型 Agent Proxy のセットアップ](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md)を参照してください。

このプロキシはパブリックベータ版であり、[Claude Tag のセットアップ](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#what-setup-needs)が必要です。また、[HIPAA](https://code.claude.com/docs/ja/legal-and-compliance.md#healthcare-compliance-baa) などの[制限付きコンプライアンス設定](#bundle-and-compliance-limits-of-the-agent-proxy)では利用できません。セルフホスト型環境の[利用可能性の制限](https://code.claude.com/docs/ja/self-hosted-environments#availability-and-limitations)が適用されます。このプロキシは、Anthropic の[サポート対象地域](https://www.anthropic.com/supported-countries)で利用できます。セルフホスト型 Agent Proxy は、Anthropic がホストする環境向けに Anthropic が運用する [Agent Proxy](https://claude.com/docs/claude-tag/concepts/agent-identity#agent-proxy) とは別のものです。

## セルフホスト型 Agent Proxy の仕組み

セルフホスト型 Agent Proxy は、[セルフホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments#how-self-hosted-environments-work)を構成する環境、ランナー、セッションに、4 つ目の構成要素として加わります。

デフォルトでは、ランナーはプロキシ経由で[登録](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy)とポーリングを行います。ランナー上の Claude Code は、Anthropic API の呼び出しを含め、セッションのリクエストをプロキシに送信します。プロキシには、すべてのランナーとは別に、自社ネットワーク内の専用のマシンまたは Kubernetes ポッドが必要です。セッションはランナーの[エグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)が許可するあらゆる宛先に到達できるため、このルールはプロキシのみに限定してください。

次の図は、オンデマンドランナーを起動するオプションの[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)を含め、各構成要素がどこで実行され、何が Anthropic に送られるかを示しています。

![Agent Proxy を備えたセルフホスト型環境の図：ランナーとそのセッションはリクエストをプロキシに送信し、プロキシはそれらを Anthropic に確認したうえで、API 呼び出しを Anthropic に転送し、許可されたリクエストをセッションが呼び出すホストに転送します。オプションのオーケストレーターはランナーを起動し、Anthropic を直接ポーリングします。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/self-hosted-agent-proxy-pieces.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=9fdd7f88abf431cc9e306eb6ea9058b5)

### Agent Proxy を通るセッションのリクエストの経路

セッションが Agent Proxy 経由でリクエストを送信すると、リクエストは次のステップを経ます。

1. プロキシは、セッションが信頼するインターセプト用の認証局（CA）を使ってリクエストを復号します。
2. [リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)をインストールしている場合、フックが最初にリクエストをブロックしたり、リクエストに応答したりできます。
3. プロキシはリクエストの内容を記述した[チェック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#request-details-in-each-check)を Anthropic に送信し、Anthropic はプロキシがそのリクエストをどう扱うべきかを返します。
4. Anthropic が許可したリクエストについては、プロキシはリクエストのホスト用の認証情報が設定されていればそれを追加し、自社ネットワークからそのホストにリクエストを転送します。[デフォルトで許可される Anthropic ホスト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default)を除き、どのバンドルでも[直接追加されたコネクタやドメイン](#which-sessions-get-bundle-credentials)でも許可されていないホストへのセッションのリクエストは拒否されます。これには HTTPS による git クローンも含まれます（[Anthropic 管理の git](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) を使用する場合を除く）。

[Anthropic API への接続](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#api-calls-through-the-agent-proxy)と [Anthropic 管理の git を使用した GitHub トラフィック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays)では、これらのステップの一部が省略されます。

プロキシは自社ネットワーク内で実行されますが、セッションのリクエストに含まれる一部のデータは Anthropic に送られます。データフロー図と詳細については、[セルフホスト型 Agent Proxy が Anthropic に送信するもの](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md)を参照してください。

## Agent Proxy が認証情報を取得する場所

Agent Proxy は、シークレットファイル、プロキシ自身のクラウド ID、または組織の設定に保存された認証情報から、セッションのリクエストに認証情報を追加します。

* **プロキシのシークレットファイル**：プロキシのマシン上にある YAML ファイルです。claude.ai 内の認証情報は、[シークレット参照](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secret-references)によってエントリを指定します。設定するには、[シークレット参照を使用する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#use-a-secret-reference)の手順に従ってください。
* **プロキシ自身のクラウド ID**：AWS または Google Cloud では、プロキシは自身が実行されているマシンまたはポッドの ID として、リクエストに署名したりトークンを取得したりできます。セッションがその ID でできることを制限するには、[セルフホスト型 Agent Proxy のクラウド ID](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy) を参照してください。
* **組織の設定**：[**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag) でバンドルに保存した認証情報です。

組織の設定でシークレット自体を保存した場合、または OAuth でサービスにサインインした場合、Anthropic はそのシークレットを保存します。Anthropic とプロキシの間でどのシークレットやトークンがやり取りされるかについては、[セルフホスト型 Agent Proxy での認証情報](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#credentials-with-a-self-hosted-agent-proxy)を参照してください。

セッションは、保存された認証情報で到達できるものすべてを使用できます。サービスがレスポンスの中で認証情報を返した場合、セッションはそれを読み取ることもできます。プロキシのクラウド ID を使用する呼び出しはシークレットや認証情報をセッションに返す可能性があるため、[シークレットストアやその他のリスクの高いホスト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#hosts-to-keep-out-of-a-cloud-identity-entry)はその ID のシークレットファイルエントリに含めないでください。スコープを狭く絞った短期間有効なトークンを保存してください。

GitHub については、管理者権限のないトークンを保存してください。

* **GitHub トークン**：administration 権限のない fine-grained トークンまたは GitHub App トークンを保存してください。
* **Classic GitHub トークン**：これを保存する場合は、リポジトリ、組織、サイトのいずれの管理者でもないボットアカウントのトークンにしてください。

Anthropic API のホストである `api.anthropic.com` は、`*.anthropic.com` のようなワイルドカード経由の場合も含め、バンドルの許可ドメインと認証情報に含めないでください。含めると、そのホストへのリクエストが 401 エラーを繰り返して失敗することがあります。

### バンドルの認証情報を取得するセッション

セッションがバンドルを使用できるのは、そのバンドルが適用される場所に限られます。バンドルを適用する場所を選択するには、[**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag) の **Claude's access** にある **Bundles** タブからバンドルを開き、**Where it applies** の下にあるスイッチを使用します。

* **Slack、ワークスペース、またはチャンネル**：バンドルはそこでの Claude Tag セッションに適用されます。[バンドルが適用される場所](https://claude.com/docs/claude-tag/admins/attach-to-scope#choose-where-a-bundle-applies)を参照してください。デフォルトでは、そこでの Slack ユーザーは、Claude にバンドルの使用を依頼するのに Claude アカウントを必要としません。Slack で Claude を使用できるユーザーを制限するには、[Claude を使用できるユーザーを制限する](https://claude.com/docs/claude-tag/admins/restrict-access#restrict-who-can-use-claude)を参照してください。
* **Everywhere**：バンドルは、claude.ai/code で開始したセッションなど、その他のクラウドセッションにも適用されます。Anthropic がホストする環境内のクラウドセッションにも適用されます。
* **PR Steward**：PR Steward がバンドルの認証情報を取得するのは、[そのスイッチがオンになっている](https://code.claude.com/docs/ja/pr-steward-setup.md#give-pr-steward-credentials-from-a-claude-tag-bundle)場合のみです。

管理者が [Slack、ワークスペース、またはチャンネルに直接追加した](https://claude.com/docs/claude-tag/admins/attach-to-scope#add-a-single-connector-repository-plugin-or-skill)コネクタやドメインも、バンドルなしでそこでの Claude Tag セッションに適用されます。コネクタのページの **Assign access** でアクセスが **Everywhere** に設定されているコネクタは、その他のクラウドセッションにも適用されます。セッションが到達できる範囲を確認する際は、これらも考慮してください。

## セルフホスト型 Agent Proxy の制限事項

セッションを Agent Proxy の背後に移行する前に、セッションが引き続き到達・送信できるものから始めて、次の制限事項を確認してください。

* **プロキシを迂回する経路**：プロキシは、セッションが[エグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)で許可されている場合に Anthropic API に直接到達することを防ぎません。また、ランナーが起動時に持つシークレットをセッションが読み取ることも防ぎません。各経路への対策を計画するには、[セッションが Agent Proxy を迂回して保持する経路](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#paths-a-session-keeps-around-the-agent-proxy)を参照してください。
* **セッションが外部に送信するデータ**：セッションは、コードや API のレスポンスなど、読み取ったあらゆるものを、バンドルが許可するすべてのホストを含め、到達可能な任意のホストに送信できます。セッションが必要とするホスト、メソッド、パスのみを許可してください。一部の [Anthropic ホストはデフォルトで許可されています](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default)が、それらへのリクエストはブロックできます。内容に基づいてリクエストをブロックするには、[その制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#rules-for-a-request-hook)の範囲内で[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)を使用してください。

### Agent Proxy のバンドルとコンプライアンスに関する制限事項

バンドルと組織のコンプライアンス設定を、Agent Proxy の次の制限事項と照らし合わせて確認してください。

* **制限付きコンプライアンス設定**：[HIPAA が有効](https://code.claude.com/docs/ja/legal-and-compliance.md#healthcare-compliance-baa)な組織、[顧客管理の暗号化キー](https://platform.claude.com/docs/en/manage-claude/cmek)（CMEK）を使用する組織、または [Claude for Teachers](https://support.claude.com/en/articles/15926041-claude-for-teachers-your-data-and-our-terms) の組織が持つ FERPA 設定がある組織では、プロキシを利用できません。[Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md)、[BAA](https://code.claude.com/docs/ja/legal-and-compliance.md#healthcare-compliance-baa)、CMEK の契約はセルフホスト型 Agent Proxy を対象としていません。Zero Data Retention の場合も含め、セルフホスト型環境の[利用可能性の制限](https://code.claude.com/docs/ja/self-hosted-environments#availability-and-limitations)も適用されます。組織のコンプライアンス設定によってプロキシがブロックされている場合、リクエストは 403 または 503 で失敗します。Anthropic のアカウントチームにお問い合わせください。
* **1 つの環境向けのバンドル**：バンドルの [**Everywhere** スイッチ](#which-sessions-get-bundle-credentials)がオンの場合、そのバンドルを 1 つのセルフホスト型環境のセッションのみに限定することはできません。
* **認証情報の種類**：Claude は、Claude Tag の[フェデレーション接続](https://claude.com/docs/claude-tag/admins/federated-access/limits#where-federated-connections-work)や [**Body parameter**](https://claude.com/docs/claude-tag/admins/connections/custom#credential-types) の認証情報をプロキシ経由で使用できません。

### Agent Proxy のツールとプロトコルに関する制限事項

セッションのツールやプロトコルのうち、どれが Agent Proxy 経由で動作するかを確認してください。

* **Git と GitHub**：プロキシ経由では、SSH による git と GitHub の GraphQL API は動作せず、その他の git および GitHub へのアクセスにはセットアップが必要です。[セルフホスト型 Agent Proxy の背後での Git と GitHub の制限事項](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#git-and-github-limits-behind-a-self-hosted-agent-proxy)を参照してください。
* **直接接続と証明書チェック**：[ランナーのエグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)は、データベースクライアントや、セッションのプロキシ設定を無視するツールなど、プロキシを経由せずに接続するプログラムをブロックします。プロキシは HTTPS を復号するため、独自のトラストストアを持つツールには [プロキシの CA](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy) を追加する必要があります。
* **gRPC と WebSocket**：Anthropic API 以外のホストへの WebSocket は、プロキシ経由では失敗します。一部の Google Cloud クライアントライブラリや Claude Code の `grpc` テレメトリエクスポートなどの gRPC クライアントも失敗します。利用可能な場合は、ライブラリの REST トランスポートを使用してください。テレメトリについては、[`OTEL_EXPORTER_OTLP_PROTOCOL`](https://code.claude.com/docs/ja/monitoring-usage#common-configuration-variables) 変数を `http/protobuf` に、`OTEL_EXPORTER_OTLP_ENDPOINT` をコレクターの HTTP エンドポイントに設定してください。[セッションに適用されるバンドル](#which-sessions-get-bundle-credentials)で、[そのホストとポートへの `POST` を許可](https://claude.com/docs/claude-tag/admins/add-connections#add-a-domain)してください。
* **API トレーシング**：[Claude API の OpenTelemetry トレーシング](https://platform.claude.com/docs/en/manage-claude/opentelemetry)を使用している場合、プロキシの背後にあるセッションからのモデル呼び出しがトレースから欠落することがあります。これらのセッションには [Claude Code のモニタリング](https://code.claude.com/docs/ja/monitoring-usage.md)を使用してください。

### Agent Proxy のその他の制限事項

ネットワークと環境を、Agent Proxy の次の制限事項と照らし合わせて確認してください。

* **ランナーのバージョン**：環境に [Agent Proxy キー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#secrets-and-data-in-each-part-of-a-proxy-setup)が設定されると、古い Claude Code 上のその環境のセッションは、プロキシを使用しないランナー上であっても失敗することがあります。キーを発行する前に、[環境のすべてのランナーを更新](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key)してください。
* **企業のエグレスプロキシ**：転送されるセッションのトラフィックと OAuth 2.0 のトークンリクエストは `HTTPS_PROXY` を無視するため、プロキシのマシンには、Anthropic API を含め、それらのリクエストの宛先ホストへの[直接の経路](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network)が必要です。
* **IPv6 専用ネットワーク**：プロキシは、ネットワークが NAT64 経由で到達する IPv4 専用ホストに接続できません。
* **他の環境での作業**：Anthropic がホストする環境でセッションを開始するなど、セッションの環境外に作業を送る[一部の組み込みセッションツール呼び出しを Anthropic は拒否します](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#built-in-session-tool-calls-refused-behind-an-agent-proxy)。

## 関連リソース

* [セルフホスト型 Agent Proxy のセットアップ](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md)：前提条件、セットアップ手順、ランナーをプロキシに向ける方法
* [セルフホスト型 Agent Proxy が Anthropic に送信するもの](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md)：データフロー、リクエストチェック、API 呼び出し、GitHub トラフィック
* [Agent Proxy リファレンス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md)：設定、終了ステータス、ファイル、ポート、拒否されるアドレス範囲
* [セルフホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments)：ランナー、環境、セッションがどのように連携するか
