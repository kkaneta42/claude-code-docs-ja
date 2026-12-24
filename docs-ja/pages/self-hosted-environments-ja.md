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

# 自己ホスト環境

> 自分たちが管理するインフラストラクチャで Claude Code クラウドセッションを実行します。自己ホスト環境をセットアップし、ランナーをデプロイし、セッションを自分たちのコンピューティングリソースにルーティングします。

> [!NOTE]
>
> 自己ホスト環境は Team および Enterprise プランでパブリックベータ版であり、デフォルトではオフになっています。有効化パスと除外される内容については、[利用可能性と制限事項](#availability-and-limitations)を参照してください。

自己ホスト環境は、組織が運用するインフラストラクチャで Claude Code クラウドセッションを実行します。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)は、開発者のマシン以外の場所で実行されるセッションです。開発者は claude.ai、モバイルおよびデスクトップアプリ、[`claude --cloud`](https://code.claude.com/docs/ja/claude-code-on-the-web#from-terminal-to-cloud) を使用したターミナル、および[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)からクラウドセッションを開始します。デフォルトでは、クラウドセッションは Anthropic のインフラストラクチャで実行されます。

自己ホスト環境では、これらの同じセッションがネットワーク内で実行されます。それ以外の開発者体験は、[利用可能性と制限事項](#availability-and-limitations)の違いとデプロイページの[既知の問題](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#known-issues-and-limitations)を除いて同じです。

* チームが Claude Code を開発者自身のマシンでのみ実行している場合、ここで設定することはありません
* Claude Code を常時稼働している自分のマシンで実行し、他のデバイスから駆動したい場合は、[Remote Control](https://code.claude.com/docs/ja/remote-control.md) を使用してください。これは Pro、Max、Ultra プランでも利用可能です
* セットアップの準備ができたら、[クイックスタート](https://code.claude.com/docs/ja/self-hosted-environments-quickstart.md)に直接進んでください。セキュリティ体制を最初に確認したい場合は、[本番環境へのデプロイ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md)から始めてください

自己ホスティングの仕組みと、それを選択すべき場合については、[自己ホスト環境の仕組み](#how-self-hosted-environments-work)と[自己ホストする理由](#why-self-host)を参照してください。

## セルフホスト環境の仕組み

セルフホストは 3 つの必須要素と、推奨される[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) で構成されます。

* **環境**: クラウドセッションの送信先となる名前付きの宛先です。組織は claude.ai の管理者設定で環境を作成し、各環境は一連のランナーをまとめます。
* **ランナー**: ネットワーク内のホスト上で動作するプログラムです。ランナーがセッションを実行します。考え方はセルフホスト型 CI ランナーと同じです。
* **セッション**: 開発者が開始した 1 つの Claude Code タスクです。
* **セルフホスト型 Agent Proxy**: ネットワーク内で実行するプロキシで、保存された認証情報をセッションのリクエストに追加します。[その制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy#limits-of-the-self-hosted-agent-proxy)により使用できない場合を除き、デフォルトで使用してください。パブリックベータ版であり、[Claude Tag](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#what-setup-needs) が必要で、[リクエストの詳細を Anthropic に送信します](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md)。

開発者がクラウドセッションを開始すると、セッション開始 UI に環境ピッカーが表示され、Anthropic がホストする環境と、組織が作成した環境が並んで表示されます。開発者が自社の環境を選択すると、Anthropic のコントロールプレーンがそのセッションを環境のキューに配置します。そこでランナーがセッションを取得し、開発者が選択したリポジトリをクローンして、ホスト上で Claude Code プロセスを起動してセッションを実行します。ランナーは、設定された認証情報を使用して Git ホストに認証します。選択肢については [Git を設定する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#configure-git)で説明しています。セッションはネットワーク内部から社内サービスにアクセスし、Git ホストが社内にある場合は Git ホストにも同様にアクセスします。Anthropic への通信（キューのポーリング、セッションのイベントストリーム、およびデフォルトではモデル推論）は `api.anthropic.com` へのアウトバウンド HTTPS であり、セッションがアクセスできるその他の少数のホストについては[ネットワーク要件](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#network-requirements)に記載されています。Anthropic がネットワークの外部から内部へ接続することは一切ありません。

次の図は、セルフホスト型 Agent Proxy を使用しない場合のネットワーク経路を示しています。

![セルフホスト環境のアーキテクチャ図：ネットワーク境界の内側にはランナー、その中の 2 つの Claude Code セッションプロセス、および Git ホストがあり、外側の api.anthropic.com にはキュー、セッションストリーム、推論があります。ランナーはキューをポーリングして Git ホストにアクセスし、各セッションプロセスはそれぞれ独自のストリーム、推論、Git の接続を開きます。すべての接続はネットワークからのアウトバウンドであり、インバウンドの接続はありません。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/self-hosted-network-paths.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=bb83788f86eaf972040adde36f8b4474)

図中の 2 つの Claude Code ボックスはセッションプロセスです。1 つのランナーが、設定された容量の上限まで、2 つのセッションを同時に実行しています。ランナーは一度に 1 つの[オーナー](#key-concepts)にのみ対応し、最初のセッションを取得した時点でそのオーナーに固定されるため、チェックアウトされたコードがオーナー間で混在することはありません。このルールについては[ランナーのライフサイクル](#runner-lifecycle)で説明しています。

ランナーを自分で起動して稼働させ続けることも、[オートスケーリングオーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)を実行することもできます。オーケストレーターは自社でホストする別のプロセスで、セッションがキューに入るとランナーを起動します。いずれの場合も、環境の設定は一度だけで済み、サポートされているすべてのサーフェスのピッカーに表示されます。

## 利用可能性と制限事項

ロールアウトを計画する前に、これらを確認してください。

* **プラン**: Team および Enterprise 組織向けのパブリックベータ版。自己ホスト環境はデフォルトではオフになっています。[Owner](https://code.claude.com/docs/ja/cloud-environments.md#organization-shared-environments) が [**Cloud environments** 管理ページ](https://claude.ai/admin-settings/cloud-environments)で **Allow self-hosted environments** をオンにします。これには、組織に対して[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)が有効になっている必要があります。
* **ゼロデータ保持と HIPAA**: [ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md)が有効になっている組織、または [HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md)が適用されている組織では利用できません。
* **モデル推論**: セッションはデフォルトで Anthropic API を使用します。ランナーを構成して、[Amazon Bedrock または Google Cloud の Agent Platform にモデルリクエストを送信する](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform)こともできます。いずれの場合も、セッションのコンテンツは Anthropic に送信されます。このように構成されたランナーでは、claude.ai の[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)と組織ポリシーはセッションに適用されません。
* **サーフェス**: [claude.ai/code](https://claude.ai/code)、モバイルおよびデスクトップアプリ、[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)、およびターミナルから開始されたセッション（[`claude --cloud`](https://code.claude.com/docs/ja/claude-code-on-the-web#from-terminal-to-cloud)または[`--environment`ディスパッチ](https://code.claude.com/docs/ja/self-hosted-environments-testing#run-the-test-loop)を使用）は、自己ホスト環境で実行できます。[Claude Tag](https://claude.com/docs/claude-tag/overview)セッションもそれらで実行できますが、Claude がそれらのセッションで [Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)を使用できるのは、[自己ホスト Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を経由する場合のみです。[Claude Security](https://code.claude.com/docs/ja/claude-security.md)および[Code Review](https://code.claude.com/docs/ja/code-review.md)セッションはまだそれらにルーティングされません。これら 2 つのサーフェスのサポートは別途提供されます。
* **リポジトリ**: セッションは GitHub または GitHub Enterprise Server からリポジトリをチェックアウトします。`--environment` ディスパッチで開始されたセッションでは、他の git ホストも使用できます。
  * **GitHub**: [GitHub 認証オプション](https://code.claude.com/docs/ja/claude-code-on-the-web.md#github-authentication-options)を参照してください。
  * **GitHub Enterprise Server**: その[ネットワーク要件](https://code.claude.com/docs/ja/github-enterprise-server.md#network-requirements)を参照してください。
  * **その他の git ホスト**: [`--environment` でセッションを開始するための要件](https://code.claude.com/docs/ja/self-hosted-environments-deploy#start-a-session-on-a-repository-outside-github)を参照してください。
* **請求**: 自己ホスト環境のセッションは、Anthropic ホスト環境のセッションと同じ方法で組織の Claude Code 使用量を消費します。
* **Ultrareview**: **Allow self-hosted environments** 設定がオンになっている間、Claude Code は [ultrareview](https://code.claude.com/docs/ja/ultrareview.md#requirements) の開始を拒否します。

## 自己ホスティングを選ぶ理由

ほとんどのチームは、実行または保守するインフラストラクチャが不要な Anthropic ホスト環境の方が適しています。自己ホスティングは、ネットワーク、ツール、またはコンプライアンス要件により、セッション実行を管理するインフラストラクチャに保つ必要があるチーム向けです。その場合、運用上の所有権を計画してください。ランナーイメージを構築および保守し、フリートを運用し、ネットワークを制御します。

その代わりに、自己ホスティングはネットワークアクセス、カスタムツール、およびコンプライアンス制御を提供します。

* **ネットワークアクセス**: セッションはネットワーク内で実行され、内部サービス、データベース、およびレジストリに到達でき、それらをパブリックインターネットに公開する必要がありません。
* **カスタムツール**: コンパイラ、SDK、および内部 CLI をランナーイメージにプリインストールして、すべてのセッションが構築の準備ができた状態で開始されるようにします。
* **コンプライアンス**: リポジトリのチェックアウトとビルドアーティファクトは、管理するインフラストラクチャに保たれます。ただし、セッションコンテンツは引き続き `api.anthropic.com` に送信されます。

## 環境、ランナー、セッション

環境は claude.ai の管理者設定にある **Cloud environments** ページで管理します。ランナーは、ユーザーが自身のインフラストラクチャ上で起動・管理するプロセスです。

### 主要な概念

以下の用語はセルフホスト関連のページ全体で使われます。

| 用語 | 説明 |
| :- | :- |
| 環境 | claude.ai の設定で作成する、ランナーの名前付きグループです。セッションは個々のランナーではなく、環境にルーティングされます。 |
| 環境シークレット | ランナーが環境に対して認証・登録する際に使用する、共有の単一の認証情報です。環境の作成時に一度だけ表示され、管理 UI では **environment key** というラベルで表示されます。 |
| ランナー | デプロイする長時間稼働のプロセスです。ランナーは環境に登録し、ランナートークンを受け取り、セッションをポーリングします。 |
| セッション | claude.ai、モバイルアプリ、またはスケジュールタスクやエージェントなどの他の Anthropic サーフェスから開始される、1 つの Claude Code タスクです。各セッションは、ランナーが生成する子 Claude Code プロセスとして実行されます。 |

API のフィールド、トークンのクレーム、メトリクス名では、環境は `pool` として表記され、環境 ID は `pool_id` です。[リファレンス](https://code.claude.com/docs/ja/self-hosted-environments-reference.md)では、非推奨の `pool` フラグ名を含め、2 つの表記の対応を示しています。

ランナーは一度に 1 人のオーナーにのみサービスを提供します。ランナーが最初に取得したセッションによって、ランナーはそのセッションのオーナーにロックされ、以降は設定された容量の範囲内で、そのオーナーのセッションのみを実行します。オーナーが誰になるかは、セッションの開始方法によって異なります。

* **ユーザーが開始したセッション**：オーナーはそのユーザーのアカウントです。
* **Claude Tag チャネルセッション**：Claude はユーザーアカウントを紐付けずにこれらを実行するため、オーナーはセッションを開始した [Claude Tag エージェント](https://claude.com/docs/claude-tag/concepts/glossary#agent-identity)になります。そのエージェントが開始するチャネルセッションは、誰が Slack メッセージを送信したかにかかわらず、すべて同じオーナーを持ちます。そのため、`--capacity` を 1 より大きくするか、`--drain-grace-sec` を正の値にして実行した場合、このエージェントにロックされたランナーは、異なるユーザーが開始したセッションも処理します。

したがって、フリートの最小サイズは、同時にアクティブになると想定されるオーナーの数（ユーザーと Claude Tag エージェントを合わせた数）になります。

### セッションのライフサイクル

開発者がセッションを開始して環境を選択すると、Anthropic のコントロールプレーンはそのセッションを環境のキューに配置します。その後の流れは次のとおりです。

1. 空き容量のあるランナーがセッションを取得し、そのリースを保持します。
2. ランナーはリポジトリを作業ディレクトリにクローンし、子 Claude Code プロセスを生成します。
3. 子プロセスは HTTPS 経由でイベントをストリーミングし、その間ランナーはポーリングを続けます。各ポーリングはリースを更新し、ハートビートも兼ねます。
4. ランナーがポーリングを停止すると、リースは約 60 秒後に失効します。その後、サーバーがそのセッションを別のランナー向けに再度キューに入れるまでに、数分、場合によってはそれ以上かかることがあります。

ランナーは各ポーリングリクエストに 10 秒を割り当てます。リクエストがタイムアウトした場合、失われた場合、またはランナーが解析できないレスポンスを受け取った場合、ランナーは稼働中のセッションの処理を続け、次のスケジュールされたポーリングを待たずに 1〜2 秒後に再試行します。たとえば、ポーリングに対して独自のページを返すインターセプトプロキシは、ランナーが解析できないレスポンスを生成します。リクエストがこのいずれかの形で失敗するたびに、ランナーは次の再試行までの間隔を最大 20 秒まで倍増させ、リースの期限が近づくと間隔を短縮します。

### ランナーのライフサイクル

ランナーが最初に取得したセッションによって、ランナーはそのセッションのオーナーにロックされ、そのオーナーのセッションを最大 `--capacity` 件まで同時に実行します。ランナーにアクティブなセッションがあり、シャットダウンシグナルを受信しておらず、リタイア時刻にも達していない間は、ランナーはロックされたオーナーのキューにある作業を取得し続けます。それらのセッションが終了した後の動作は [`--drain-grace-sec`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) によって異なります。

* **デフォルトの `0` の場合**：ランナーはアクティブなセッションが終了するとすぐに、追加のポーリングを行わずに終了します。これにより、Kubernetes などランナーをデプロイしているオーケストレーターが、新しいディスクでランナーを再起動し、任意のオーナーにサービスを提供できる状態にできます。
* **正の値の場合**：ランナーは終了する前に、その秒数だけロックされたオーナーのキューをポーリングし続けます。

このライフサイクルにより、オーナー間でランナーがディスクの状態を削除しなくても、各オーナーのチェックアウトされたコードが分離されます。

`--retire-at` が必要かどうかは、インフラストラクチャがランナーをどのように停止するかによって決まります。`SIGTERM` を送信する kill の場合、フラグは不要です。ランナーは[シャットダウンのタイミング](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#shutdown-timing)で説明されているとおりにドレインするか、[`--defer-shutdown-max-min`](https://code.claude.com/docs/ja/self-hosted-environments-deploy#defer-the-drain-past-the-first-signal) を設定している場合は、すでに保持しているセッションの処理を続けます。一方、サンドボックスの存続期間の上限やスポットインスタンスの回収など、インフラストラクチャがシグナルなしで、またはドレインするには短すぎる猶予期間で、既知の時刻にホストを破棄する場合は、その時刻の数分前に設定した `--retire-at <epoch-seconds>` を渡してください。リタイア時刻になると、次のように動作します。

1. ランナーは新しい作業の受け付けを停止します。
2. ランナーは、[`--release-idle-session-min`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) フラグが使用するのと同じリリース経路を通じて各アクティブセッションをリリースします。これにより、ユーザーが次のメッセージを送信したときに、セッションは新しいランナー上で再開されます。ランナーが各セッションをリリースするタイミングは、そのセッションの状態によって異なります。
   * ターンの途中にあるセッションは、そのターンが終了した後にリリースされます。ランナーはまず、セッションのプロセスがターンの終了を Anthropic に報告するのを待ちますが、待機時間は [`SELF_HOSTED_RUNNER_POST_TURN_SETTLE_MS`](https://code.claude.com/docs/ja/self-hosted-environments-reference#environment-variable-only-settings) を超えません。v2.1.280 より前は、ターンが終了するとすぐにセッションをリリースしていました。
   * ターンが終了してもバックグラウンドタスクが実行中のままの場合、ランナーは最大 60 秒間それらを待ち、まだ実行中であってもセッションをリリースします。タスクが終了していても、その結果を読み取る後続のターンがまだ実行されていない場合、ランナーはそのターンが終了するまでセッションを保持します。そのターンの開始を待つ時間は、最長でも [`SELF_HOSTED_RUNNER_BG_RESULT_GRACE_MS`](https://code.claude.com/docs/ja/self-hosted-environments-reference#environment-variable-only-settings) までです。
3. すべてのセッションがリリースされると、ランナーは終了コード 0 で終了します。

kill の時点を過ぎても続くターンは失われます。マージンの見積もりについては[シャットダウンのタイミング](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#shutdown-timing)を参照してください。`--retire-at` を指定しない場合、シグナルなしのホスト kill はクラッシュと区別できません。コントロールプレーンはクリーンなリリースではなくワーカーの喪失として記録し、セッションは別のランナーに再度キューイングされます。

### ネットワーク経路

ランナーとそのセッションは数種類のアウトバウンド接続を行いますが、Anthropic からのインバウンド接続は必要ありません。

* **コントロールプレーン**：ランナーは `api.anthropic.com` をポーリングして作業を取得し、セットアップの進行状況や失敗のイベントを送信します。これらはすべてアウトバウンドの HTTPS です。ポーリングはランナーのハートビートも兼ねます。
* **Git**：ランナーは、デプロイによって提供される認証情報で認証し、HTTPS または SSH 経由で git ホストからクローンおよびプッシュを行います。セッションごとに発行される認証情報を含むオプションについては、[git の設定](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#configure-git)を参照してください。[Anthropic git プロキシ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy)を使用する場合、github.com 上のリポジトリに対する git トラフィックは代わりに `api.anthropic.com` を経由します。
* **セッションの子プロセス**：子 Claude Code プロセスは、`api.anthropic.com` へのセッションのイベントストリームを保持し、モデル推論とセッション中に実行される Git コマンドのために独自のアウトバウンド呼び出しを行います。[Anthropic 管理の Git](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) を使用するセッションでは、子プロセスは `api.anthropic.com` への WebSocket 接続を開き、`git` と `gh` からの github.com トラフィックを伝送します。
* **SCM コネクタ**：オプションのオーケストレーター [SCM コネクタ](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#scm-connector-flags)は利用できないため、そのトンネルは開かれません。このトンネルは `api.anthropic.com` への WebSocket 接続です。

エグレスの完全な一覧については[ネットワーク要件](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#network-requirements)を参照してください。[上の図](#how-self-hosted-environments-work)は、オプションの SCM コネクタと Anthropic が管理する git 接続を除く、これらの経路を示しています。

デフォルトでは、モデル推論には Anthropic API を使用します。コントロールプレーンは各セッションに API エンドポイントを渡し、セッションは Anthropic が発行したセッションスコープの OAuth トークンで認証します。モデルリクエストを代わりに自社のクラウドアカウントに送信する方法については、[モデルリクエストを Bedrock または Agent Platform に送信する](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform)を参照してください。

企業のエグレスプロキシもサポートされています。ランナーとオプションの[オートスケーリングオーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)は、`HTTPS_PROXY` や `NO_PROXY` など、[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md)で説明されているプロキシおよび mTLS の環境変数に従います。これらは各プロセスの環境で設定してください。これらの変数は、コントロールプレーンへの呼び出し、オーケストレーターの [SCM コネクタ](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#scm-connector-flags)の WebSocket、および HTTPS リモートの組み込みクローンに適用され、セッションはランナーからこれらを継承します。セッションのストリーミングは HTTPS 上の server-sent events を使用するため、経路上のプロキシはレスポンスをバッファリングしてはいけません。

* **プロキシ認証**：プロキシで `Proxy-Authorization` ヘッダーも必要な場合、ランナーはプロキシに対して開く各接続にそのヘッダーを追加できます。[エグレスプロキシへの認証](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#authenticate-to-an-egress-proxy)を参照してください。
* **長時間維持されるレスポンス**：ランナーがセッションを取得したにもかかわらず、Claude が最初のメッセージに一向に応答しない場合、プロキシが原因である可能性があります。[セッションは取得されたが、Claude が最初のメッセージに応答しない](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#when-a-sessions-first-message-is-never-answered)を参照してください。

#### セルフホスト Agent Proxy を使用する場合のネットワーク経路

ランナーの接続先を[セルフホスト Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) に設定すると、ランナーはデフォルトでそのプロキシを経由して[登録](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#how-runners-register-through-the-agent-proxy)とポーリングを行います。そのランナー上の Claude Code は、`api.anthropic.com` へのリクエストを含め、各セッションのリクエストを Agent Proxy に送信します。セッションが他のホストに直接到達するのを防げるのはそのルールだけであるため、各ランナーに[ランナーのエグレスルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)を適用してください。

次の図は、セルフホスト Agent Proxy を使用する場合のネットワーク経路を示しています。

![Agent Proxy を使用するセルフホスト環境の図：ランナーとそのセッションはリクエストをプロキシに送信し、プロキシはそれらを Anthropic で確認したうえで、API 呼び出しを Anthropic に転送し、許可されたリクエストをセッションが呼び出すホストに転送します。オプションのオーケストレーターはランナーを起動し、Anthropic を直接ポーリングします。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/self-hosted-agent-proxy-pieces.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=9fdd7f88abf431cc9e306eb6ea9058b5)

セルフホスト Agent Proxy が [Anthropic 管理の Git](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) および企業のエグレスプロキシとどのように連携するかを確認してください。

* **Anthropic 管理の Git**：セルフホスト Agent Proxy は、[セッションの子プロセスの WebSocket 接続](#network-paths)の代わりに、[GitHub トラフィックを Anthropic に中継](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays)します。
* **企業のエグレスプロキシ**：セルフホスト Agent Proxy は、企業のエグレスプロキシとは別のものです。ランナーとそのセッションは Agent Proxy に直接接続し、Agent Proxy への接続では `HTTPS_PROXY` を無視します。ランナーの [`--agent-proxy-url`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) フラグを `--proxy-authorization-command` または `--proxy-authorization-file` と組み合わせることはできません。[Agent Proxy の背後にあるランナーの要件](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#runner-requirements-behind-the-agent-proxy)を参照してください。

## インフラストラクチャに保たれるもの

リポジトリのチェックアウト、ビルドアーティファクト、シークレット、およびセッションが作成または変更するファイルは、プロビジョニングしたマシンに保たれます。会話自体（プロンプト、応答、ツール結果を含む）は `api.anthropic.com` に送信され、Anthropic はセッショントランスクリプトを保存して、別の[サポートされているサーフェス](#availability-and-limitations)からセッションを再開できるようにします。ランナーが[モデルリクエストを Amazon Bedrock または Google Cloud の Agent Platform に送信する](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform)場合でも、会話はセッションのイベントストリーム内で引き続き `api.anthropic.com` に送信されます。

自己ホスト環境はセッション実行をネットワークに移動させます。コントロールプレーンは Anthropic ホスト型のままです。セッションオーケストレーション、キューイング、および claude.ai インターフェースは Anthropic のインフラストラクチャで実行され続けます。

> [!NOTE]
>
> セッションが[自己ホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を経由する場合、Anthropic はプロキシの[チェック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#request-details-in-each-check)と[プロキシが中継する GitHub トラフィック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays)も受信します。受信する内容には、Cookie、ヘッダー内の API キー、クエリ文字列のトークンなど、セッションが送信するシークレットが含まれる場合があります。[自己ホスト型 Agent Proxy が Anthropic に送信するもの](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md)を参照してください。

## 開始する

自己ホスト環境ページは、実行している内容によって整理されています。

* [クイックスタート](https://code.claude.com/docs/ja/self-hosted-environments-quickstart.md): Claude Code をインストールし、環境を作成し、ランナーを開始し、最初のセッションをルーティングします。
* [本番環境へのデプロイ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md): セキュリティ強化、ネットワーク送信、git 認証情報、Kubernetes および Compose レシピ、既知の問題、およびトラブルシューティング
* [セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy): ネットワーク内でプロキシを実行し、[Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)の認証情報をセッションのリクエストに追加します
* [セッションをカスタマイズ](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md): セッションごとの認証情報のためのラッパースクリプト、ライフサイクルフック、オンデマンドランナー、MCP サーバー、および権限
* [エンドツーエンドをテスト](https://code.claude.com/docs/ja/self-hosted-environments-testing.md): ランナーイメージをプロモーション前に検証する CI スモークテスト
* [リファレンス](https://code.claude.com/docs/ja/self-hosted-environments-reference.md): すべての CLI フラグ、環境変数、メトリック、およびヘルスエンドポイント
* [セッション ID を検証](https://code.claude.com/docs/ja/self-hosted-environments-identity.md): 独自のサービスからセッショントークンを検証してから、アクセスを許可します。
