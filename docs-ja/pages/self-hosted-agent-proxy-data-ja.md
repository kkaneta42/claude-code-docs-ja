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

# セルフホスト型 Agent Proxy が Anthropic に送信するデータ

> セルフホスト型 Agent Proxy が Anthropic に送信するもの（リクエストのチェック、API 呼び出し、中継される GitHub トラフィック）と、値を送信対象から除外する方法を説明します。

[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) はユーザーのネットワーク内で動作しますが、セッションのリクエストに含まれる一部のデータは Anthropic に届きます。これには次のものが含まれます。

* **API 呼び出し**：モデル呼び出し、claude.ai コネクタの呼び出し、トークンの引き換え、および Claude が読み書きした内容を記録したセッションのトランスクリプト
* **チェック**：リクエストの説明。プロキシはリクエストを転送する前にこれを送信します。1 回のチェックで、セッションから Anthropic API への複数の接続をカバーできます。
* **中継される GitHub トラフィック**：[Anthropic 管理の git](#github-traffic-the-proxy-relays) を使用するセッションの場合

Anthropic が保持できる記録については、[Agent Proxy のトラフィックから Anthropic が保持するもの](#what-anthropic-keeps-from-agent-proxy-traffic)を参照してください。

## セルフホスト型 Agent Proxy を通るデータフロー

Anthropic トークンとは、Anthropic API が直接受け付けるランナートークンとセッショントークンのことです。各構成要素、トークン、シークレットの説明については、[プロキシ構成の各構成要素におけるシークレットとデータ](#secrets-and-data-in-each-part-of-a-proxy-setup)を参照してください。

次の図は、プロキシを通るトラフィックと、各経路で運ばれるものを示しています。

![ランナーとそのセッション、セルフホスト型 Agent Proxy、Anthropic、GitHub、その他のサービスやホストの間のデータフローを示す図。矢印 A から H については、続く表で説明します。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/self-hosted-agent-proxy-data-flow.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=8f44c60a6566151482455c55e4f2ce11)

次の表は、図中の各矢印について、その経路と運ばれるものを示しています。

| 矢印 | 経路 | 運ばれるもの |
| :- | :- | :- |
| A | ランナーとセッションからプロキシ | Anthropic API 呼び出しを含むセッションのリクエスト、および Anthropic 管理の git を使用しないランナーによる HTTPS クローン。デフォルトでは、ランナーの登録とポーリングも含まれます。 |
| B | プロキシから Anthropic | [チェック](#request-details-in-each-check)：メソッド、ホスト、パスなどの詳細。デフォルトでは、クエリ文字列とヘッダーの値も含まれます。これには Cookie や、`Authorization` 以外のヘッダーに含まれる API キーが含まれますが、`Authorization` の値は省かれます。チェックにはセッションの認証情報が含まれます。その認証情報が[プロキシ経由でのみ機能する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy)場合は、代わりにプロキシがその認証情報のために保持している Anthropic トークンが含まれます。現時点では、チェックにリクエストボディやレスポンスボディは含まれません。 |
| C | Anthropic からプロキシ | 各チェックに対する Anthropic の回答。組織の設定に保存された認証情報に由来する[シークレットやトークン](#credentials-with-a-self-hosted-agent-proxy)を含むことがあります |
| D | プロキシから Anthropic | [API 呼び出し](#api-calls-through-the-agent-proxy)。モデル呼び出し、[claude.ai コネクタの呼び出し](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network)、セッションのトランスクリプトが含まれます。プロキシはこれらを復号し、モデル呼び出しを含む一部の API ルートでは、セッションのトークンをその Anthropic トークンに引き換えます。[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)ランナー上のセッションなど、トークンがプロキシなしでも機能するセッションの場合、プロキシは接続を復号せずにそのまま通過させることがあります。 |
| E | プロキシから Anthropic | [トークンの引き換え](#api-calls-through-the-agent-proxy)。秘匿化されていないリクエストのパス（クエリ文字列を除く）を含むことがあります。ランナーの登録時には、[ランナーの起動時に使われるシークレット](#secrets-and-data-in-each-part-of-a-proxy-setup)が含まれます。 |
| F | プロキシから Anthropic | [プロキシ自身の呼び出し](#calls-the-agent-proxy-makes-for-itself)：自身のキーによるトークンの取得、ハートビート、GitHub 中継用の認証局（CA）証明書の取得、および Claude Code によるプロキシのダウンロード |
| G | プロキシから Anthropic を経て GitHub | [中継される GitHub トラフィック](#github-traffic-the-proxy-relays)。プロキシが除去するヘッダーを除き、ヘッダー、Cookie、クエリ文字列、ボディを含めてそのまま送信されます。Anthropic は GitHub のレスポンスも受け取ります。 |
| H | プロキシから、ネットワーク内外のサービスやホスト | 許可されたリクエスト。ユーザーのネットワークから転送されます。現時点では、中継される GitHub トラフィックを除き、ボディはプロキシとホストの間で直接やり取りされます。ホストが Anthropic のものである場合、リクエストはボディを含めて Anthropic または[そのサイトを提供するプロバイダー](#request-details-in-each-check)に届きます。 |

サービスがセッションへのレスポンスで認証情報を繰り返す場合、または[クラウド ID を使用する呼び出し](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#hosts-to-keep-out-of-a-cloud-identity-entry)がセッションへのレスポンスで認証情報を返す場合を除き、プロキシは次の認証情報を Anthropic に送信しません。

* プロキシ自身のクラウド ID の認証情報
* [シークレットファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secrets-file-entries)のシークレット、またはプロキシが作成する Google Cloud ID トークン（エントリの `allowed_hosts` に Anthropic のホストが含まれていない場合）

セッションが読み取った内容は、[トランスクリプト](#api-calls-through-the-agent-proxy)などを通じて Anthropic に届くことがあります。プロキシを経由しないトラフィックについては、[Agent Proxy を経由しないランナーのトラフィック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy)および[セッションが Agent Proxy を迂回して維持する経路](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#paths-a-session-keeps-around-the-agent-proxy)を参照してください。

### プロキシ構成の各構成要素におけるシークレットとデータ

オーケストレーター、ランナー、セッション、Agent Proxy、Anthropic は、それぞれ異なるシークレットとデータを保持します。

* **[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)**：任意ですが、推奨されます。ランナーを登録するための認証情報である[環境シークレット](https://code.claude.com/docs/ja/self-hosted-environments#key-concepts)を保持します。利用可能なランナーがない状態でキューに入ったセッションごとに、ランナーを起動します。各ランナーがオーケストレーターとは別のホストで起動する場合、シークレットはランナーに置かれません。
* **ランナー**：Anthropic に登録し、セッションを受け取り、そのリポジトリをチェックアウトする Pod、VM、またはコンテナです。起動時に使われるシークレットを保持します。これは環境シークレット、またはオンデマンドランナーの場合はその [`spawn-runner` フック](https://code.claude.com/docs/ja/self-hosted-environments-configuration#the-spawn-runner-hook)が受け取る使い捨てのシークレットです。
  * **トークン**：デフォルトでは、ランナーとそのセッションは、その環境の [Agent Proxy 経由でのみ機能するトークン](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy)を保持します。[一部のトークンはプロキシなしでも機能します](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#paths-a-session-keeps-around-the-agent-proxy)。
* **セッション**：作業を行う Claude Code プロセスです。ランナーのユーザーとして実行され、プロキシがそのリクエストにサービスの認証情報を追加します。
* **Agent Proxy**：Anthropic に対してプロキシを識別する Agent Proxy キーと、そのマシン上に保持するシークレットを持ちます。また、傍受用 CA のキーも持ち、これによりセッションのリクエストを復号できます。セッションが受け取るのは、その CA の証明書のみです。プロキシはランナーとセッションの Anthropic トークンをメモリ内に保持し、ランナーの起動時に使われるシークレットを参照します。
* **Anthropic**：セッションのキューとトランスクリプトを保持し、プロキシのチェックに回答し、組織の設定に保存された認証情報を保管します。

## 各チェックに含まれるリクエストの詳細

セッションが HTTP または HTTPS でリクエストを送信すると、プロキシは何かを転送する前に、そのリクエストを説明するチェックを Anthropic に送信します。プロキシは、ポートを問わず HTTPS 接続を復号します。Anthropic API への接続は[異なる方法で処理される場合があります](#api-calls-through-the-agent-proxy)。

1 件のリクエストに対するチェックには、次の部分が含まれます。

* **リクエストの詳細**：リクエストのメソッド、スキーム、ホスト、ポート、パス、コンテンツ長などの詳細。チェックには、ランダムなリクエスト ID と、プロキシがサポートする機能も含まれます。
* **クエリ文字列とヘッダーの値**：デフォルトでは、チェックにはクエリ文字列全体と、プロキシが除去しないすべてのヘッダーとその値が含まれます。これには Cookie や、`Authorization` 以外のヘッダーに含まれる API キーが含まれます。
* **除去されたヘッダーの名前**：セッションの `Authorization` ヘッダーと、ユーザーが[除去](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values)するヘッダーについては、Anthropic は名前のみを受け取ります。
* **セッションの認証情報**：セッションは、Anthropic が発行した認証情報を `Proxy-Authorization` としてプロキシに送信します。プロキシはそのヘッダーを除去し、各チェックの別のフィールドで認証情報を Anthropic に送信します。認証情報がプロキシ経由でのみ機能する場合、そのフィールドにはプロキシがその認証情報のために保持している Anthropic トークンが含まれます。

現時点では、チェックにリクエストボディやレスポンスボディは含まれません。現時点では、プロキシが Anthropic に[中継する GitHub トラフィック](#github-traffic-the-proxy-relays)を除き、ボディはプロキシとホストの間で直接やり取りされます。[デフォルトで許可される](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default)ホストなど、ホストが Anthropic のものである場合、リクエストはボディを含めて Anthropic またはそのサイトを提供するプロバイダーに届きます。たとえば、`code.claude.com/docs` と `claude.com/docs` はサードパーティのプロバイダーが提供しています。

### セッションの Authorization ヘッダーの送信先

プロキシは、セッション自身の `Authorization` ヘッダーを、そのリクエスト自体のホストにのみ転送します。

セッション内のプログラムは、`.netrc` のエントリやコマンドラインツールのトークンなど、読み取り可能なサインイン情報を、許可された HTTPS ホストに送信できます。そのホストに保存済みの認証情報が追加されない場合、プロキシはそのサインイン情報を転送します。

プロキシは次の場合にヘッダーを除去します。

* `anthropic.com`、`claude.ai`、`claude.com`、およびそれらのサブドメイン（`api.anthropic.com` を除く）へのリクエスト、github.com とそのサブドメインへのリクエスト、および GitHub がユーザーコンテンツとコンテナレジストリに使用するホストへのリクエスト
* プレーン HTTP の場合
* デフォルトでは、プロキシが保存済みの認証情報を追加するリクエスト
* `Authorization` を[除去](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values)する設定にした場合、プロキシが復号するすべてのリクエスト。`Authorization` を設定する保存済みの認証情報は引き続き追加されます。`Authorization` を除去する場合、ランナーは[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)必要があります。

## Agent Proxy を経由する API 呼び出し

セッション内で Claude が読み書きした内容は、Agent Proxy の有無にかかわらず、セッションのトランスクリプトなどを通じて Anthropic に届きます。Anthropic API への接続では、[Agent Proxy を経由するセッションのリクエストの経路](https://code.claude.com/docs/ja/self-hosted-agent-proxy#path-of-a-session%E2%80%99s-request-through-the-agent-proxy)の一部の手順が省略されます。

* **API 接続の復号**：プロキシは接続を復号し、個別のチェックなしでリクエストを転送できます。モデル呼び出しを含む一部の API ルートでは、ランナーまたはセッションが送信したトークンを Anthropic トークンに引き換えます。復号されたトラフィックには、モデル呼び出し、[claude.ai コネクタの呼び出し](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#connector-traffic-leaves-your-network)、セッションのトランスクリプトが含まれます。
* **プロキシなしでも機能するトークン**：[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)ランナー上のセッションなど、トークンがプロキシなしでも機能するセッションの場合、プロキシは各 API 接続をチェックします。その後、その接続を復号せずにそのまま通過させることがあります。
* **API 接続のチェック**：1 回のチェックでセッションの複数の接続をカバーでき、そのチェックにはヘッダーが含まれません。トークンを引き換えるために、プロキシは秘匿化されていないリクエストのパス（クエリ文字列を除く）を送信することもあります。ランナーの登録時には、これらの呼び出しによって、ランナーの起動時に使われるシークレットが検証のために Anthropic に送信されます。

### Agent Proxy が自身のために行う呼び出し

プロキシは、次のタスクを行うために自身で Anthropic API を呼び出します。

* 自身のキーで有効期間の短いトークンを取得する
* ランナーとセッションの認証情報を Anthropic トークンに引き換える
* ランダムな ID やバージョンなどの詳細を含むハートビートを約 30 秒ごとに送信する
* GitHub 中継用の CA 証明書を取得する

実行中のプロキシはテレメトリを送信せず、自身のためにその他の Anthropic のアドレスを呼び出すこともありません。

これとは別に、VM 上および Kubernetes 上では、プロキシ自身の Claude Code が Anthropic API からプロキシのバイナリをダウンロードします。VM 上では、その Claude Code は `claude.ai` と `downloads.claude.ai` からインストールおよび更新されます。プロキシの [`doctor` コマンド](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy)も、`downloads.claude.ai` に到達できるかどうかを確認します。

## プロキシが中継する GitHub トラフィック

[Anthropic 管理の git](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) とは、`--use-anthropic-git-proxy` または `CLAUDE_RUNNER_USE_GIT_PROXY=1` で起動されたランナー上で、claude.ai がセッション用に設定する git アクセスです。Anthropic 管理の git を使用するセッションでは、プロキシはセッションの GitHub トラフィックを Anthropic に中継し、Anthropic はセッションの Anthropic 管理の git アクセスを使って各リクエストを行います。これは `git`、`gh`、およびプロキシの傍受用 CA を信頼するセッション内のその他のプログラムで機能します。

中継は次のホストを対象とし、Anthropic は各リクエストの次の部分を受け取ります。

* **中継されるホスト**：プロキシは、git を提供する github.com へのセッションのリクエストと、GitHub の API、アップロード、アーカイブの各ホストへのリクエストを復号します。これには、セッションのリポジトリが[すべて github.com 上にある](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy)場合でも、組織が Claude に登録した GitHub Enterprise ホストへのリクエストが含まれることがあります。プロキシはそれらの各リクエストをそのまま Anthropic に送信し、Anthropic はセッションの GitHub ID としてリクエストを行います。
* **Anthropic が受け取るもの**：Anthropic は、中継される各リクエストを、その Cookie、クエリ文字列内のトークン、ボディとともに受け取り、GitHub のレスポンスも受け取ります。
* **プロキシが除去するもの**：プロキシは `Authorization`、`Proxy-Authorization`、およびユーザーが[除去](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values)するヘッダーを除去します。そのため、ツールが `Authorization` で GitHub に送信するトークンは使用されません。ツールが中継されるリクエストのクエリ文字列やボディに含めたトークンは Anthropic に届きます。

## Agent Proxy から Anthropic が受け取るものを制限する

Anthropic が受け取るものを制限するには、値を秘匿化または除去するか、リクエストフックを使用するか、シークレットをプロキシ側に保持します。

* **ヘッダーとクエリの値**：ヘッダーの値をチェックから除外するには、[秘匿化または除去](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values)します。クエリの値も[ベストエフォート](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#limits-of-query-redaction)で秘匿化できます。秘匿化は、リクエストのパスや[プロキシが中継する GitHub トラフィック](#github-traffic-the-proxy-relays)には適用されません。
  * **転送されるリクエスト**：秘匿化によって、プロキシが転送するリクエスト内の値が変わることはありません。Anthropic 自身のホストへのリクエストでは、秘匿化した値の実際の値が引き続き Anthropic または[そのサイトを提供するプロバイダー](#request-details-in-each-check)に届きます。
  * **[Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)のルール**：秘匿化された値を比較してリクエストをブロックするルールは、[一致しなくなります](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#effect-of-redaction-on-bundle-rules)。
* **リクエスト全体**：プロキシがリクエストを Anthropic に送信しないようにするには、[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)を使用します。これは `api.anthropic.com` 以外のホストに対して実行されます。フックがブロックしたリクエストや、フック自身が応答したリクエストは Anthropic に送信されませんが、フックが返す内容はセッションのトランスクリプトに表示されることがあります。リクエストを行ったコマンドなど、セッション内で Claude が書き込んだ内容は引き続き Anthropic に届きます。
* **シークレット**：シークレットをプロキシ側に保持するには、[シークレット参照を使用します](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#use-a-secret-reference)。[組織の設定からのシークレットを拒否する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#refuse-secrets-from-your-organization%E2%80%99s-settings)こともできます。この設定を有効にしても、組織の設定に保存した内容は引き続き Anthropic に保管されます。

## セルフホスト型 Agent Proxy での認証情報

プロキシは、シークレットファイル、自身のクラウド ID、または組織の設定に保存された認証情報から認証情報を追加できます。シークレットファイルのシークレット、またはプロキシが作成する Google Cloud ID トークンは、次の場合を除き Anthropic に送信されません。

* エントリの `allowed_hosts` に Anthropic のホストが含まれている場合。
* サービスがセッションへのレスポンスでそれを繰り返す場合。
* [プロキシのクラウド ID を使用する呼び出し](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#hosts-to-keep-out-of-a-cloud-identity-entry)がそれをセッションに返す場合。

セッションが読み取った内容は、[トランスクリプト](#api-calls-through-the-agent-proxy)などを通じて Anthropic に届くことがあります。

各ソースがシークレットをどこに保持し、プロキシがそこから何を受け取るかを確認してください。

* **プロキシのシークレットファイル**：プロキシのマシン上にある YAML ファイルです。各エントリは、シークレットの送信先として許可するホストを指定します。また、ファイル、環境変数、AWS Secrets Manager、Google Cloud Secret Manager など、プロキシがシークレットを読み取る場所も指定します。プロキシはシークレットを自身で読み取ります。[セットアップ手順](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#use-a-secret-reference)と[値のソース](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#value-sources-for-a-secrets-file-entry)を参照してください。
* **プロキシ自身のクラウド ID**：AWS または Google Cloud 上では、プロキシは実行されているマシンまたは Pod の ID としてリクエストに署名したり、トークンを取得したりできます。その ID の認証情報が Anthropic に届く場合については、[セルフホスト型 Agent Proxy を通るデータフロー](#data-flow-through-the-self-hosted-agent-proxy)を参照してください。
  * **権限**：プロキシが [AWS ID](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#the-proxy%E2%80%99s-own-aws-identity) でリクエストに署名したり、Google Cloud ID のトークンを追加したりすると、そのリクエストはその ID の権限を持ちます。ID には、セッションが必要とするアクセスのみを付与してください。
* **組織の設定**：[**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag) のバンドルに保存する認証情報です。Anthropic がこれらを保管します。ベアラートークン、パスワード、AWS シークレットアクセスキーなどの静的なシークレットは、リクエストで必要になったときにプロキシに送られます。
  * **Anthropic からのトークン**：組織の設定に保存された秘密鍵または Google Cloud サービスアカウントキーについては、プロキシはそこから作成されたトークンのみを受け取ります。その有効期間はプロバイダーが設定します。キーは Anthropic に保持されます。
  * **OAuth サインイン**：組織がバンドルの認証情報として OAuth でサインインしたサービスについては、プロキシはそのサービスのアクセストークンを受け取ります。

## Agent Proxy のトラフィックから Anthropic が保持するもの

[Claude Tag](https://claude.com/docs/claude-tag/overview) 内のセッション、およびそれらが開始するセッションと [Claude Tag ルーティン](https://claude.com/docs/claude-tag/users/proactivity#manage-standing-work)について、Anthropic はプロキシを経由するリクエストの[ネットワークイベント](https://claude.com/docs/claude-tag/concepts/data-lifecycle#network-events-from-a-self-hosted-agent-proxy)を[ベストエフォート](https://claude.com/docs/claude-tag/admins/audit#what-the-network-events-export-can-miss)で保持することがあります。プロキシが Anthropic に[中継する GitHub トラフィック](#github-traffic-the-proxy-relays)の場合、イベントにはリクエストボディとレスポンスボディのそれぞれ最初の 4 KB までが含まれます。保存済みの認証情報を使用するリクエストについては、[使用状況の記録](https://claude.com/docs/claude-tag/concepts/data-lifecycle#usage-records-for-a-self-hosted-agent-proxy)も参照してください。

すべてのセッションにおけるログ、キー、その他の記録については、[セルフホスト型 Agent Proxy について Anthropic が保持するその他の記録](https://claude.com/docs/claude-tag/concepts/data-lifecycle#other-records-anthropic-keeps-for-a-self-hosted-agent-proxy)を参照してください。

### データエクスポートにおける Agent Proxy キーとネットワークイベント

組織のデータエクスポートでは、Agent Proxy キーの詳細と[ネットワークイベント](#what-anthropic-keeps-from-agent-proxy-traffic)が省かれることがあります。これには、組織が以前にプロキシを使用しており、現在は[顧客管理の暗号化キー](https://platform.claude.com/docs/en/manage-claude/cmek)（CMEK）を使用している場合も含まれます。

## 関連リソース

* [セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy)：リクエストがプロキシをどのように流れるか、認証情報の取得元、および主な制限
* [セルフホスト型 Agent Proxy のセットアップ](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md)：前提条件、セットアップ手順、ランナーをプロキシに向ける方法
* [Agent Proxy リファレンス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md)：設定、終了ステータス、ファイル、ポート、拒否されるアドレス範囲
* [セルフホスト型 Agent Proxy からのネットワークイベント](https://claude.com/docs/claude-tag/concepts/data-lifecycle#network-events-from-a-self-hosted-agent-proxy)：プロキシを経由するリクエストから Anthropic が保持できるもの
