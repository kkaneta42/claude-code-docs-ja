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

# セルフホスト型 Agent Proxy を本番環境にデプロイする

> ランナーがセルフホスト型 Agent Proxy を経由してどのように登録されるかを確認し、開いたままの経路と GitHub の制限を考慮した計画を立て、Kubernetes Pod でプロキシを実行します。

ランナーが[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を経由してどのように登録されるか、プロキシを迂回してどの経路が開いたままになるか、git と GitHub で何が機能するかを確認します。Kubernetes でプロキシを実行するには、[Kubernetes Pod で Agent Proxy を実行する](#run-the-agent-proxy-in-a-kubernetes-pod)を参照してください。

## ランナーが Agent Proxy を経由して登録される仕組み

デフォルトでは、[プロキシのアドレス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#runner-requirements-behind-the-agent-proxy)を持つランナーはプロキシを経由して登録されます。プロキシの背後では、ランナーとそのセッションは、自身の環境用の Agent Proxy を経由した場合にのみ機能するトークンを保持します。プロキシは、Anthropic API が直接受け付けるランナーおよびセッションのトークンである Anthropic トークンをメモリ内に保持します。そして、モデル呼び出しを含む一部の API ルートへのリクエストにそれらを付与します。[一部のトークンはプロキシなしでも機能します](#paths-a-session-keeps-around-the-agent-proxy)。

### Agent Proxy を経由して登録されるランナーの障害

Agent Proxy が停止している場合、それを経由して登録されるランナーは起動できず、その API 呼び出しは失敗します。プロキシの停止がそのランナーの[リース](https://code.claude.com/docs/ja/self-hosted-environments#session-lifecycle)より長く続くと、ランナーは[削除されてから終了する可能性があり](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#when-the-runner-exits)、その上で実行中のセッションが中断されます。別のランナーで再開したセッションは、[プッシュされていない作業を失います](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#resumed-sessions-lose-unpushed-work)。

### ランナーを Anthropic に直接登録する

ランナーを直接登録すると、その登録とランナー自身の Anthropic への呼び出しは Agent Proxy を経由しません。そのセッションは引き続きプロキシを経由しますが、プロキシなしでも機能するトークンを使用します。

可能な限り、ランナーはプロキシを経由して登録させてください。直接登録するランナーには Anthropic API への直接アクセスが必要であり、そのアクセスが開いている間、セッションは[プロキシを経由せずに Anthropic API に到達](#paths-a-session-keeps-around-the-agent-proxy)できます。GitHub ホストをブロックしている場合は、[それらのブロックの制限](#limits-of-blocking-github-hosts-at-the-agent-proxy)も確認してください。

ランナーの直接登録は、次のような場合など、必要なときにのみ行ってください。

* [`Authorization` ヘッダーを除去](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks#redact-or-strip-header-and-query-values)している
* ランナー自体がプロキシに到達できない、または[ラッパースクリプト](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#wrapper-scripts)だけがプロキシの[認証局（CA）](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy)を信頼している
* ラッパースクリプト、[ライフサイクルフック](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#lifecycle-hooks)、またはサービスが[セッショントークンを検証、デコード、または交換](https://code.claude.com/docs/ja/self-hosted-environments-identity.md)する、トークンの形式をチェックする、またはトークンを Anthropic API に直接送信する
* セッションが独自のランナーを起動する

ランナーを直接登録するには、まずそれらの[Anthropic API への直接アクセス](#runner-traffic-that-skips-the-agent-proxy)を再び開きます。次に、`--no-agent-proxy-session-tokens` フラグを付けてランナーを起動するか、`SELF_HOSTED_RUNNER_NO_AGENT_PROXY_SESSION_TOKENS` 環境変数を `1` に設定します。[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)を使用する場合は、オーケストレーターにフラグを設定し、`spawn-runner` フックが起動する各ランナーにこの変数を設定するようにします。

> [!NOTE]
>
> ランナー自体がプロキシに到達できない場合、またはプロキシの[リスナー証明書](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#make-the-agent-proxy-cas-and-listener-certificate)を信頼していない場合は、まず直接の API アクセスを再び開きます。次に、そのフラグまたは変数の代わりに、ランナーに [`SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK=1`](https://code.claude.com/docs/ja/self-hosted-environments-reference#environment-variable-only-settings) を設定すると、ランナーは直接登録されます。この場合、ランナーとそのセッションはプロキシなしでも機能するトークンを保持します。`SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK` がないと、各セッションはランナーの[プロキシチェック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#runners-that-fail-to-reach-an-agent-proxy)に失敗します。

ランナーをプロキシ経由の登録に戻すには、設定したフラグまたは変数を削除し、ランナーを置き換えます。ランナーが終了するまでは、プロキシなしでも機能するトークンを保持し続けます。直接の API アクセスを再び閉じるタイミングについては、[ランナーのエグレスルールを適用する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)を参照してください。

### Agent Proxy を経由しないランナーのトラフィック

[ランナーのエグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)を適用するときは、Agent Proxy を経由しない次の送信元からのトラフィックを考慮して計画してください。

* **オーケストレーターとその `spawn-runner` フック**: セッションのないマシン上、または Kubernetes ではランナーのない名前空間で、エグレスルールが選択する範囲の外で実行します。これらには Anthropic API への直接アクセスを与えます。
* **[直接登録する](#register-a-runner-directly-with-anthropic)ランナー**: Anthropic API の[インバウンドアドレス](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses)への 443 番ポートでの通信も許可し、`api.anthropic.com` の hosts エントリを追加します。Kubernetes では、[`claude-runner-direct-api` ポリシー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup#apply-the-runner-egress-rule)を適用し、それらのランナーにその `direct-api` ラベルを付与します。
* **ライフサイクルフック自身のネットワーク呼び出し、SSH クローン、および[ランナーがユーザー自身の git 認証情報で行うプッシュ](#git-and-github-limits-behind-a-self-hosted-agent-proxy)**: これらはランナーのユーザーとして実行されるため、エグレスルールによってブロックされます。これらのために開いたホストは、セッションに対しても開かれます。
  * **Anthropic API の [Anthropic 管理の git](#git-and-github-limits-behind-a-self-hosted-agent-proxy) からの git フェッチ**: ランナーが直接登録する場合を除き、これらはプロキシを経由できます。

### Agent Proxy を経由して登録されるランナーのエラー

次の表は、Agent Proxy の背後にあるランナーで発生する各メッセージまたは障害の原因と対処法を示しています。

| 表示される内容 | 原因または対処法 |
| :- | :- |
| `decode-token error: this is a proxy session token` | セッションのトークンはプロキシを経由した場合にのみ機能するため、想定どおりの動作です。ラッパースクリプトまたはライフサイクルフックがクレームを必要とする場合は、[ランナーを直接登録](#register-a-runner-directly-with-anthropic)してから、新しいセッションを開始します。 |
| Agent Proxy の名前を含むエラーに `(HTTP 407)` が表示され、ランナーが起動時に終了する | プロキシのすべてのコピーを更新します。[ランナーが起動時に使用するシークレット](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#secrets-and-data-in-each-part-of-a-proxy-setup)が最新であること、および [Agent Proxy キー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key)が同じ環境用であることを確認します。それでも失敗する場合は、Anthropic のアカウントチームに連絡してください。エラーが示すとおりにオプトアウトする前に、[ランナーを Anthropic に直接登録する](#register-a-runner-directly-with-anthropic)を参照してください。 |
| ランナーが起動時に終了し、プロキシが `refused the connection (HTTP 403)` を返す | プロキシの前段にあるデバイスがランナーを拒否していないか確認します。そうでない場合は、組織のコンプライアンス設定がプロキシを許可していない可能性があるため、Anthropic のアカウントチームに連絡してください。 |
| ランナーが起動時に終了し、プロキシが `refused the connection (HTTP 503)` を返す | [Agent Proxy を経由するリクエストのエラー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#errors-on-requests-through-the-agent-proxy)で `proxy unavailable` について挙げられている原因を確認します。 |
| [エグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)の適用下にあるランナーが `RegisterRunner failed: getaddrinfo EAI_AGAIN api.anthropic.com` で終了する | ランナーは直接登録しようとしています。ランナーがプロキシのアドレスを取得していることを確認します。次に、ラッパースクリプトが起動するものも含め、[古い `claude`](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup#runner-requirements-behind-the-agent-proxy) がないか確認します。[プロキシのすべてのコピーを更新し、次にランナーの Claude Code を更新します](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#update-the-agent-proxy-or-replace-its-key)。最後に、[ランナーを直接登録させる設定](#register-a-runner-directly-with-anthropic)がないか確認します。DNS は閉じたままにし、`HTTPS_PROXY` は未設定のままにします。 |
| 403 `proxy refused: with no live session, this credential carries only its own calls` | セッションが終了していないか確認します。拒否されたリクエストをランナーが送信しており、`Authorization` ヘッダーを除去している場合は、ランナーを直接登録します。 |
| セッションが起動したプログラムで Anthropic API から 401 が返される | 原因の 1 つは、セッションのトークンが更新される前にプログラムが読み取ったトークンです。セッションにプログラムを再度起動させてください。 |

## セッションが Agent Proxy を迂回して保持する経路

Agent Proxy が閉じない次の各経路について計画を立ててください。

* **Anthropic API**: [エグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)が許可している場所であればどこでも、たとえば[直接登録する](#register-a-runner-directly-with-anthropic)ランナー上などで、セッションは Anthropic API に直接到達できます。そのアクセスが開いている間は、セッションがデータを送信する先を制限するためにプロキシに依存しないでください。
* **ランナーのシークレット、環境、ファイル**: セッションはランナーのユーザーとして実行されるため、ランナーが起動時に使用するシークレットを読み取ることができます。ランナーの環境や、そのユーザーが読み取れるあらゆるファイルを読み取れる可能性があります。そのシークレットやセッションのトークンの一部を含め、ランナー上の一部のトークンはプロキシなしでも機能します。
  * **対処法**: エグレスルールを維持し、[ランナーの権限、シークレット、ホストアクセスを制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#limit-runner-privileges-secrets-and-host-access)します。
* **DNS、クラウドメタデータサーバー、Pod 自身のノード**: セッションが実行されるアカウントまたは Pod に対して DNS とメタデータをブロックします。Kubernetes では、一部のネットワークプラグインが依然として Pod から自身のノードへの到達を許可するため、[これらの経路をテスト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#check-the-egress-rule-from-a-throwaway-runner)してください。

[ライフサイクルフック内の Git 設定](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#git-configuration-inside-lifecycle-hooks)で説明されているように、ライフサイクルフックは、セッションが git config で指定した認証情報ヘルパーやフィルタードライバーを実行する可能性があります。フックが git に渡す認証情報は、セッションが取得できるものとして扱ってください。

### Agent Proxy で GitHub ホストをブロックする場合の制限

[Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)のルールまたは[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)で GitHub ホストをブロックしても、セッションは Anthropic を経由して一部の GitHub アクセスを保持できます。[Anthropic 管理の git](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays) を使用するランナーや[直接登録する](#register-a-runner-directly-with-anthropic)ランナーでは、名前が `mcp__github__` で始まる組み込み GitHub ツールの呼び出しなど、より多くのアクセスが開いたままになる可能性があります。

Anthropic を経由したセッションの GitHub アクセスを制限するには、環境内のすべてのランナーを Anthropic 管理の git なしで[プロキシ経由で登録](#how-runners-register-through-the-agent-proxy)させてください。それらのランナーでは、[プルリクエストの監視](https://code.claude.com/docs/ja/claude-code-on-the-web.md#auto-fix-pull-requests)を開始または停止する場合を除き、Claude による組み込み GitHub ツールの呼び出しは失敗します。

## セルフホスト型 Agent Proxy の背後での git と GitHub の制限

Agent Proxy を経由する場合、SSH 経由の git と GitHub の GraphQL API は機能せず、その他の git と GitHub へのアクセスには設定が必要です。

* **Anthropic 管理の git**: claude.ai がセッション用に設定する git アクセスは、[Anthropic git プロキシを使用する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy)の要件を満たすランナー上で github.com に対して機能します。GitHub ホストをブロックしている場合は、まず[それらのブロックの制限](#limits-of-blocking-github-hosts-at-the-agent-proxy)を確認してください。
* **ランナーからのプッシュ**: `--push-outcome-on-release` フラグまたはライフサイクルフックによる git ホストへのプッシュはプロキシを経由しないため、[エグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)によってブロックされます。代わりに、セッションに作業をプッシュさせてください。

### Agent Proxy の背後での GitHub トークンと保存された認証情報

Agent Proxy は、セッション内の `GH_TOKEN` 環境変数と保存された GitHub 認証情報を次のように扱います。

* **セッション内の `GH_TOKEN`**: プロキシは github.com とそのサブドメインへのリクエストからセッションの `Authorization` ヘッダーを削除するため、セッション内の `GH_TOKEN` では `gh` のアクセスは得られません。
* **保存された GitHub 認証情報**: github.com の REST API では、保存された認証情報を使用してトークンやシークレットを取得する、リポジトリや組織を削除する、または永続的なアクセスを付与する既知のリクエストをプロキシは拒否します。永続的なアクセスを付与するリクエストには、キーやユーザーの追加、リポジトリの移譲が含まれます。その他のホストでは、ルールとトークン自体の権限に依存して認証情報を制限してください。
* **GitHub トークンの権限**: プロキシは、設定、ブランチ保護、webhook の変更を含め、github.com へのその他のリクエストに保存された認証情報を付与して送信します。トークンには必要最小限の権限を与え、その他のポリシーには[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)を使用してください。

### Agent Proxy を経由してセッションがプルリクエストを作成できるようにする

Claude がプルリクエストを作成できるようにするには、セッションに GitHub の REST API へのアクセスを与えます。`gh pr` コマンドは、プロキシが中継しない GitHub の GraphQL API を呼び出すため失敗します。Anthropic 管理の git を使用するランナーについては、[Claude が組み込みの `gh api` コマンドを利用できる条件](https://code.claude.com/docs/ja/self-hosted-environments-deploy#github-api-access-without-the-github-cli)を参照してください。

Anthropic 管理の git を使用しないランナーでは、[管理者権限のない GitHub トークン](https://code.claude.com/docs/ja/self-hosted-agent-proxy#where-the-agent-proxy-gets-credentials)を使った 2 つの認証情報を、[それらのセッションに適用されるバンドル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy)に追加します。

* **REST API 呼び出し**: `api.github.com` 用の **Bearer** 認証情報。これにより、Claude は `curl` で API を呼び出せます。
* **ブランチのプッシュ**: `github.com` 用の **Basic** 認証情報。ユーザー名に `x-access-token`、パスワードにトークンを指定します。

[認証情報のメソッドを制限](https://claude.com/docs/claude-tag/admins/add-connections#restrict-by-path-or-method)する場合は、`GET` と `POST` を許可したままにしてください。

Claude が **Bearer** 認証情報で `gh api` を使用できるようにするには、ランナーイメージに GitHub CLI をインストールします。`gh` の起動にはトークンが必要なため、ランナーの環境で `GH_TOKEN` 環境変数を `unused` などのプレースホルダーに設定してください。

## Kubernetes Pod で Agent Proxy を実行する

[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) は Kubernetes Pod で実行できます。プロキシはパブリックベータ版です。設定する前に[その制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy#limits-of-the-self-hosted-agent-proxy)を確認してください。Linux VM での手順については、[セルフホスト型 Agent Proxy を設定する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md)を参照してください。

いずれかのキーを Secret に格納する前に、次の両方の条件が満たされている場合にのみ Pod を使用してください。

* **他の誰もそのシークレットを読み取れない**: このクラスターまたは他のいずれのクラスターにおいても、他のワークロードやアカウント、またはそれらが取得できる ID のいずれも、Agent Proxy キーやプロキシの Secret を読み取れないこと。それらのいずれも、プロキシやそのノードのクラウド ID を取得したり、そのノード上で実行したり、そのディスクにアクセスしたりできないこと。
* **他の誰もそれを変更できない**: イメージがダイジェストで固定されていること。クラスター自身のコントローラーと管理者を除き、他のワークロードやアカウント、またはそれらが取得できる ID のいずれも、そのワークロード、設定、Secret、サービスアカウントを変更できないこと。それらのいずれも、その名前空間で Pod を起動したり、Pod に exec したりできないこと。

両方を確認できない場合は VM を使用し、Agent Proxy キーをそのクラスターに配置しないでください。

Pod を使用し、ランナーがそのクラスターを共有する場合は、ランナーの名前空間内でプロキシのノードを対象とする Pod をアドミッションポリシーで拒否するようにもしてください。この手順と関連する名前空間の設定については、[ランナーの権限、シークレット、ホストアクセスを制限する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#limit-runner-privileges-secrets-and-host-access)の **ランナーの起動に使うシークレットを渡す方法** を展開してください。

## Agent Proxy Pod の要件

Agent Proxy の Pod では、VM 用のプロキシの[サンプル systemd サービスファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#write-the-agent-proxy-service)にあるコマンドと設定を使用します。これらを、[プロキシが読み取るファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#files-a-self-hosted-agent-proxy-reads)とともに、プロキシの非 root ユーザーとして実行します。

プロキシの認証局（CA）とリスナー証明書は、[VM の手順](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#make-the-agent-proxy-cas-and-listener-certificate)に従って、信頼できるマシン上で作成します。CA スクリプトは自分自身のユーザーとして実行し、その `DEST` 変数をホームディレクトリ内の新しいフォルダーに、`OWNER` を自分のアカウントに設定します。ローカルの秘密鍵は、Secret に格納した後に削除してください。

プロキシのイメージは次の要件を満たす必要があります。

* **プロキシのバイナリではなく、Claude Code v2.1.352 以降**: `run` コマンドは起動時にバイナリを `$XDG_DATA_HOME` にダウンロードします。このコマンドは、`emptyDir` の最上位フォルダーなど、他のユーザーが書き込めるフォルダーがそのパス上にある場合は拒否します。
* **イメージ内のユーザー**: プロキシのユーザー ID に対応するアカウントエントリ。これがないと、[`doctor`](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy) はログインチェックに失敗します。
* **自動更新をオフにする**: イメージ内のそのユーザー用の[設定ファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#create-the-agent-proxy-account-and-install-its-claude-code)で、またはコンテナの環境で `DISABLE_AUTOUPDATER` 変数を使用してオフにします。

### Agent Proxy Pod のレプリカと Secret

Agent Proxy は 1 つのレプリカでも複数のレプリカでも実行でき、レプリカは 1 つの Agent Proxy キーを共有できます。Claude Code セッションは、Kubernetes Service またはロードバランサーの背後にある任意のレプリカに到達できます。レプリカには同じ[インターセプト CA とリスナー証明書](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#files-a-self-hosted-agent-proxy-reads)、[プロキシ設定](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#proxy-settings)、[シークレットファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secrets-file-entries)、[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)を与えてください。

[`/readyz`](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference#ports-health-checks-and-network) を readiness プローブとして使用する場合、レプリカが 1 つなら Service の `publishNotReadyAddresses` フィールドを `true` に設定し、複数なら省略します。

プロキシの Pod は、Secret について次の要件を満たす必要があります。

* **個別の Secret**: Agent Proxy キー用、インターセプト CA 用、TLS ファイル用にそれぞれ 1 つずつ用意し、他を読み取ることなく 1 つを置き換えられるようにします。
* **キーのマウント**: `doctor` は Secret ボリュームのリンクされたファイルが `/etc/agent-proxy/agent-proxy-key` にある場合は拒否するため、キーの Secret はそれ以外のパスにマウントします。`SELF_HOSTED_AGENT_PROXY_KEY_FILE` 環境変数をキーファイルに設定します。
* **Secret を読み取るユーザー**: プロキシのユーザー。各 Secret のファイルモード、または Pod 内の他のワークロードやコンテナと共有しない Pod のグループを通じて読み取れるようにします。

> [!WARNING]
>
> Pod のクラウド ID を使用するセッションは、その ID の権限を得ます。それを許可する前に、[クラウド ID の制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy)を適用し、[危険なクラウド呼び出しのベストエフォートでのブロック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity)をオンにしてください。[Agent Proxy VM とそのディスクを保護する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#protect-the-agent-proxy-vm-and-its-disk)の制限は、プロキシ、ランナー、またはオーケストレーターをホストする各クラスターおよびクラウドアカウントにも適用されます。

**イメージとマニフェストを使ってプロキシの Pod をデプロイする手順の例**

この例では、同じクラスター内のランナー向けに、専用の名前空間 `agent-proxy` でプロキシを実行します。クラスター外のランナーには、`ClusterIP` Service の代わりに内部ロードバランサーが必要です。各 `kubectl` コマンドはクラスターにアクセスできるシェルから実行し、`<context>` をクラスターのコンテキストに置き換えてください。

この例をデプロイするには、次の手順に従います。

**1. 名前空間と Service を作成する**

Service の IP アドレスをリスナー証明書やランナーの hosts エントリに含める場合は、まず Service を作成します。新しい Service には新しいアドレスが割り当てられる可能性があるため、作成後はその Service を維持してください。

次のマニフェストを `agent-proxy-service.yaml` として保存します。

```yaml theme={null}
apiVersion: v1
kind: Namespace
metadata:
  name: agent-proxy
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: agent-proxy
  namespace: agent-proxy
automountServiceAccountToken: false
---
apiVersion: v1
kind: Service
metadata:
  name: agent-proxy
  namespace: agent-proxy
spec:
  type: ClusterIP
  publishNotReadyAddresses: true
  selector:
    app: agent-proxy
  ports:
    - port: 8443
```

マニフェストを適用し、Service のクラスター IP を控えておきます。

**2. CA と TLS ファイルを格納する**

まず、クラスターが両方の [Pod の条件](#run-the-agent-proxy-in-a-kubernetes-pod)を満たしていることを確認します。まだ実行していない場合は、[CA スクリプトを実行](#requirements-for-the-agent-proxy-pod)します。

スクリプトの `DEST` フォルダーで、インターセプト CA 用と TLS ファイル用の Secret をそれぞれ 1 つずつ作成します。

```bash theme={null}
kubectl --context '<context>' -n agent-proxy create secret generic agent-proxy-ca --from-file=interception-ca.pem
kubectl --context '<context>' -n agent-proxy create secret generic agent-proxy-tls --from-file=tls.crt --from-file=tls.key
```

両方の Secret が作成されたら、フォルダーから `interception-ca.pem` と `tls.key` を削除し、`.crt` ファイルは保持します。

**3. Dockerfile を保存する**

Docker がインストールされた Linux または macOS マシンで、この `Dockerfile` を空のフォルダーに保存します。Arm ノードの場合は、ここでは `linux-arm64` を、ビルドコマンドでは `linux/arm64` を使用します。ダウンロードを検証するには、[バイナリの整合性とコード署名](https://code.claude.com/docs/ja/setup.md#binary-integrity-and-code-signing)を参照してください。

このイメージには、Claude Code、CA 証明書、`curl`、および専用のグループを持つユーザーが含まれます。

```dockerfile theme={null}
FROM debian:bookworm-slim
ARG CLAUDE_CODE_VERSION
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL "https://downloads.claude.ai/claude-code-releases/${CLAUDE_CODE_VERSION:?set with --build-arg CLAUDE_CODE_VERSION}/linux-x64/claude" \
      -o /usr/local/bin/claude && chmod 755 /usr/local/bin/claude
RUN useradd --uid 10001 --user-group --create-home --home-dir /var/lib/agent-proxy agent-proxy
ENV DISABLE_AUTOUPDATER=1
USER 10001:10001
ENTRYPOINT ["/usr/local/bin/claude", "self-hosted-agent-proxy", "run"]
```

**4. イメージをビルドしてプッシュする**

`Dockerfile` のフォルダーで、`<your-registry>` にイメージレジストリを指定して、`latest` チャネルからイメージをビルドします。

```bash theme={null}
docker build --pull --no-cache --platform linux/amd64 \
  --build-arg CLAUDE_CODE_VERSION="$(curl -fsSL https://downloads.claude.ai/claude-code-releases/latest)" \
  -t <your-registry>/agent-proxy:latest .
```

次に、`docker push` でイメージをプッシュし、出力の最終行から `sha256:` ダイジェストをコピーします。

**5. Deployment マニフェストを保存する**

マニフェスト内の `<your-registry>` と `<digest>` をイメージの値に置き換えます。`<pool-label>`、`<pool-name>`、`<pool-taint-key>` は、プロキシのみを実行するノードプールのラベルと taint に置き換えます。

マニフェストを `agent-proxy-deployment.yaml` として保存します。

```yaml theme={null}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: agent-proxy
  namespace: agent-proxy
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: agent-proxy
  template:
    metadata:
      labels:
        app: agent-proxy
    spec:
      serviceAccountName: agent-proxy
      automountServiceAccountToken: false
      enableServiceLinks: false
      terminationGracePeriodSeconds: 30
      nodeSelector:
        <pool-label>: <pool-name>
      tolerations:
        - key: <pool-taint-key>
          operator: Exists
          effect: NoSchedule
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: agent-proxy
          image: <your-registry>/agent-proxy@sha256:<digest>
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: [ALL]
          env:
            - name: SELF_HOSTED_AGENT_PROXY_KEY_FILE
              value: /etc/agent-proxy-key/agent-proxy-key
            - name: SELF_HOSTED_AGENT_PROXY_CA_FILE
              value: /etc/agent-proxy-tls/interception-ca.pem
            - name: SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE
              value: /etc/agent-proxy-tls/tls.crt
            - name: SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE
              value: /etc/agent-proxy-tls/tls.key
            - name: SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR
              value: ":8443"
            - name: SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR
              value: ":8081"
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8081
            timeoutSeconds: 5
          volumeMounts:
            - name: key
              mountPath: /etc/agent-proxy-key
              readOnly: true
            - name: tls
              mountPath: /etc/agent-proxy-tls
              readOnly: true
      volumes:
        - name: key
          secret:
            secretName: agent-proxy-key
            defaultMode: 0440
        - name: tls
          projected:
            defaultMode: 0440
            sources:
              - secret:
                  name: agent-proxy-ca
              - secret:
                  name: agent-proxy-tls
```

**6. マニフェストを調整して適用する**

`/readyz` は liveness ではなく readiness に使用します。リクエストフックを使用する場合、フックの[タイムアウト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#proxy-settings)に 15 秒を加えた合計が 30 秒を超えるときは、`terminationGracePeriodSeconds` をその合計まで引き上げます。[複数のレプリカ](#replicas-and-secrets-for-the-agent-proxy-pod)の場合は、`replicas` フィールドの値を増やし、`strategy` の type を `RollingUpdate` に設定し、Service から `publishNotReadyAddresses` を削除します。その後、マニフェストを適用します。キーの Secret が作成されるまで、Pod は `ContainerCreating` のままになります。

**7. キーを配置する**

まず、[ネットワークポリシーの例](#network-access-for-the-agent-proxy-pod)などを使用して Pod のネットワークアクセスを制限します。次に、`agent-proxy` 名前空間の `agent-proxy-key` という名前の Secret に[キーを配置](#place-an-agent-proxy-key-in-a-pod)します。

プロキシを更新するには、[更新の順序](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#update-to-a-newer-agent-proxy-version)に従ってください。[ロールバック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#roll-back-an-agent-proxy-update)できるように、新しい Pod を経由してセッションが機能するまでは、以前のダイジェストとそのイメージを保持してください。

### Agent Proxy Pod のネットワークアクセス

Agent Proxy の Pod に固定アドレスと到達可能なヘルスリスナーを与え、そのネットワークアクセスを制限します。

* **固定アドレス**: Pod の前段に Service または内部ロードバランサーを配置し、Pod が置き換えられてもランナーが使用するアドレスが変わらないようにします。同じクラスター内のランナーについては、[ランナーのエグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)を参照してください。
* **ヘルスリスナー**: プローブや監視は Pod 内の `127.0.0.1` に到達できないため、それらのために `SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR` 環境変数を `:8081` に設定します。
* **インバウンドアクセス**: リスナーはランナー、またはその前段の [TLS ターミネーター](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy)にのみ開き、ヘルスリスナーは監視、プローブ、ロードバランサーのヘルスチェックにのみ開きます。Pod にはパブリックアドレスを与えないでください。これを、ネットワークプラグインが IPv4 と IPv6 の両方で適用する NetworkPolicy で強制します。クラスター外のランナーについては、内部ロードバランサーの送信元ルールもそれらのネットワークに制限してください。
* **アウトバウンドアクセス**: 開いたままにし、[セッションが必要としない範囲](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network)をブロックします。許可リストが必要な場合は、[各マシンのネットワークアクセス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#network-access-for-each-machine)にあるプロキシのアウトバウンド経路を、`claude.ai` と `downloads.claude.ai` を除いて含めます。Pod が[独自のクラウド ID](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy) を持つ場合は、その認証情報を提供するエンドポイントに到達できるようにしておきます。

**プロキシの Pod 用のネットワークポリシーの例とその確認方法**

このポリシーは同じクラスター内のランナー向けで、プロキシの名前空間（この例では `agent-proxy`）内の各 Pod を対象とします。適用する前に、クラスターに合わせて調整してください。

* **ランナー**: この例では、`claude-runners` 内の `app: claude-runner` ラベルを持つ Pod を許可します。[`spawn-runner` フック](https://code.claude.com/docs/ja/self-hosted-environments-configuration#the-spawn-runner-hook)が起動する Pod にもそのラベルを追加してください。
* **ブロックする範囲**: [ブロックする各範囲](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network)を、IPv4 と IPv6 それぞれについて `except` の下に列挙します。クラスターの Pod と Service の範囲、ノードと API サーバーのアドレス、および Pod の ID がクラウドメタデータアドレスを使用する場合を除きそのアドレスを含めます。
* **同じクラスター内のホスト**: セッションが呼び出す各ホストについて、その Pod とポートに対する `egress` 項目を追加します。ネットワークプラグインがクラスター IP で照合する場合は、DNS とそれらのホストのクラスター IP も許可します。
* **DNS と監視**: クラスターの DNS に合わせ、`<monitoring-namespace>` を置き換えます。ポート `8081` を読み取る監視やロードバランサーがない場合は、その `ports` を含め、その `ingress` 項目全体を削除します。

ポリシーを適用して確認するには、クラスターにアクセスできるシェルから次の手順に従います。

**1. ポリシーを保存する**

ポリシーを `agent-proxy-network.yaml` として保存します。

```yaml theme={null}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: agent-proxy-network
  namespace: agent-proxy
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: claude-runners
          podSelector:
            matchLabels:
              app: claude-runner
      ports:
        - port: 8443
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: <monitoring-namespace>
      ports:
        - port: 8081
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - <blocked-range>
        - ipBlock:
            cidr: ::/0
            except:
              - <blocked-ipv6-range>
```

**2. ポリシーを適用する**

保存したファイルを `kubectl apply` で適用します。

**3. ポリシーを確認する**

Pod の準備ができたら、次の結果を確認します。

* プロキシのコンテナ内で、[`doctor`](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy) の `API:` 行が合格する。
* ランナーの Pod はプロキシの Service のポート 8443 に接続でき、別の名前空間の Pod は接続できない。
* プロキシのコンテナは、Kubernetes API、ブロックした各範囲内のホスト、および自身のノードのいずれのアドレスにも接続できない。

ブロックされたホストをプロキシのコンテナからテストするには、ノード上の `10250` など、開いている HTTPS ポートに対して `curl --noproxy '*' --connect-timeout 5` を実行します。証明書エラーが表示された場合は、接続が通っていることを示します。いずれかのチェックが失敗した場合は、ポリシーを修正して再度適用します。一部のネットワークプラグインは依然として Pod から自身のノードへの到達を許可するため、ノードのアドレスが応答する場合は、プラグインの設定を確認してください。

ポリシーを削除するには、まずプロキシを停止し、修正したポリシーを適用してからプロキシを再び起動します。

## Pod に Agent Proxy キーを配置する

Agent Proxy キーを発行する前に、その配置先であるクラスターコンテキスト、名前空間、Secret 名を確認します。`kubectl` がその名前空間に到達できることを確認します。[VM の手順](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key)に従ってキーを発行し、自分のターミナルで、入力内容をエコーせずに読み取るプロンプトにのみ入力または貼り付けます。

このキーやその他の秘密鍵を、`kubectl apply` や `--from-literal` で Secret に書き込まないでください。デフォルトでは、`kubectl apply` は値をアノテーションにコピーし、`--from-literal` は値をコマンドラインに含めます。

自分のターミナルで次のコマンドを実行すると、キーをエコーせずに読み取り、キーのみを含む新しい Secret を作成します。

```bash theme={null}
read -rs KEY && [ -n "$KEY" ] && printf '%s' "$KEY" | kubectl --context '<context>' -n '<namespace>' create secret generic '<secret>' --from-file=agent-proxy-key=/dev/stdin; unset KEY
```

後でファイルを置き換えるには、新しいファイルと、Pod が古い Secret から読み取るその他の各ファイルを含む新しい Secret を作成します。Pod が新しい Secret を参照するようにし、[ロールアウトを待ちます](#wait-for-an-agent-proxy-rollout-to-finish)。`doctor` の `API:` 行が合格し、プロキシを経由してセッションが機能したら、古い Secret を削除します。

キーを配置したら、次の方法でプロキシを確認します。

* Pod の初回起動時のログで、ライセンスとベータに関する通知を読む。
* [ヘルスチェック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#health-checks-for-the-agent-proxy)を実行する。
* [Agent Proxy を起動して確認する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#start-and-check-the-agent-proxy)にあるリスナーのチェックを実行する。

設定を完了するには、[ランナーがプロキシを参照するように設定](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#point-runners-at-the-agent-proxy)します。

## Agent Proxy のロールアウトが完了するのを待つ

Agent Proxy の Deployment を変更した後は、プロキシを確認する前にロールアウトが完了するのを待ちます。それまでは、古い Pod が古い設定、シークレットファイル、リクエストフックでリクエストを処理する可能性があり、チェックがそのような Pod で合格してしまうことがあります。

クラスターにアクセスできるシェルから、自分のコンテキスト、名前空間、Deployment 名を使用してロールアウトを待ちます。

```bash theme={null}
kubectl --context '<context>' -n agent-proxy rollout status deployment/agent-proxy
```

成功メッセージが表示されたら、同じ名前空間で `kubectl get pods` を使用して Pod を一覧表示し、`Terminating` の Pod がなくなったら[プロキシを確認](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#health-checks-for-the-agent-proxy)します。複数のレプリカがある場合は、各 Pod を名前で確認します。ロールアウトが待機し続ける場合や、Pod に `CrashLoopBackOff` が表示される場合は、その Pod のログを読んで、キーが拒否されたなどの原因を確認してください。

## 次のステップ

* [セルフホスト型 Agent Proxy を設定する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md): 前提条件、設定手順、およびランナーがプロキシを参照するように設定する方法
* [Agent Proxy リファレンス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md): 設定、終了ステータス、ファイル、ポート、拒否されるアドレス範囲
* [認証情報](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md): シークレット参照、シークレットファイル、クラウドのシークレットマネージャー、およびプロキシ自身の AWS と Google Cloud の ID
* [更新とトラブルシューティング](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md): 新しいバージョン、キー、サービング CA、ロールバック、ヘルスチェック、エラーメッセージ
* [セルフホスト環境を本番環境にデプロイする](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md): ランナー群の強化、エグレス、git
