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

# クラウド環境を設定する

> Claude Code クラウドセッション用のクラウド環境を設定します。ネットワークアクセスレベル、環境変数、セットアップスクリプト、環境キャッシュを構成できます。

> [!NOTE]
>
> クラウド環境は [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) に適用されます。これは Pro、Max、Ultra、Team プランで利用可能であり、[Claude Code を含むシートを持つ](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan) Enterprise ユーザー向けです。

各 [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) はクラウド環境で実行されます。環境を設定して [ネットワークアクセス](#access-levels) を許可または拒否し、セッション用に [環境変数を設定](#set-environment-variables) し、[ネットワークシークレット](#add-network-secrets) を保存し、Claude が作業を開始する前に [セットアップスクリプト](#setup-scripts) を実行できます。

同じ環境は、クラウドセッションを開始する場所に関係なく適用されます。

* [Desktop アプリ](https://code.claude.com/docs/ja/desktop.md)
* [Claude モバイルアプリ](https://code.claude.com/docs/ja/mobile.md)
* [claude.ai/code](https://claude.ai/code) のブラウザ
* [`claude --cloud`](https://code.claude.com/docs/ja/claude-code-on-the-web#from-terminal-to-cloud) を使用したターミナル
* [クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)
* [Claude Tag](https://claude.com/docs/claude-tag/overview)

これらの各サーフェスは [セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments) にもルーティングできます。[利用可能性と制限](https://code.claude.com/docs/ja/self-hosted-environments#availability-and-limitations) では、セルフホスト環境での Claude Tag セッションが [Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle) を使用できるようになるまでに必要なものを説明しています。

> [!NOTE]
>
> [Remote Control](https://code.claude.com/docs/ja/remote-control.md) セッションは Web とモバイルインターフェイスを自分のマシン上のセッションに接続します。これはクラウド環境ではなく、自分のマシンのネットワークとファイルを使用します。Claude Tag チャンネルが使用する環境を選択するには、[Claude Tag チャンネルが使用する環境を設定する](#set-the-environment-a-claude-tag-channel-uses) を参照してください。

## Default 環境

環境がまだない場合、組織が [個人環境をオフにしている](#if-your-organization-turned-off-personal-environments) 場合を除き、オンボーディングは **Default** 環境をセットアップします。どのように設定されるかは、オンボーディングの場所によって異なります。

* **CLI フロー**：Claude Code が **Default** の作成を試みます（たとえば `/web-setup` がトークンを送信した後など）
* **Pro、Max、および Ultra での Web オンボーディング**：**Default** が自動的に用意されます
* **Team および Enterprise での Web オンボーディング**：一部の組織では、claude.ai/code が **Default** を作成します。代わりに **Create your first cloud environment** フォームが表示された場合は、フォームのデフォルトを保持したまま **Create & finish** ボタンをクリックすると、同じ **Default** 環境が作成されます

**Default** は独自の設定を持ちません。

* [**Limited** ネットワークアクセス](#access-levels)：セッションはパッケージレジストリおよび他の [許可リストドメイン](#default-allowed-domains) に到達できます。
* その他の設定なし：**Default** は環境変数またはセットアップスクリプトを定義しないため、セッションは [プリインストールされたツール](#installed-tools) だけで開始されます。

**Default** のみが利用可能な場合、すべてのセッションはそれで実行されます。複数の環境がある場合、セッションはサーフェスごとに 1 つを選択します。

* Desktop アプリ、モバイルアプリ、および claude.ai/code では、自分で開始したセッションは [セレクタ](#configure-your-environment) に表示される環境を使用します。Owner が設定した [組織のデフォルト](#organization-shared-environments) は、選択していない場合にセレクションを埋めます。[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#project-settings-reference) 内のスレッドは、代わりにプロジェクトの設定で設定された環境を使用します。
* CLI からは、Claude Code は [`/remote-env` の選択](#select-an-environment-from-the-cli) を使用するか、リストに 1 つある場合は Anthropic ホスト環境にフォールバックし、そうでない場合はブリッジ環境ではないリスト内の最初の環境にフォールバックします。ブリッジ環境は、クラウド環境ではなく独自のマシンを表すために [Remote Control](https://code.claude.com/docs/ja/remote-control.md) が登録するエントリです。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments) の場合、[セッションをディスパッチする](https://code.claude.com/docs/ja/self-hosted-environments-testing.md#run-the-test-loop) ときに `ccpool_` ID を持つ `--environment <environment-id>` を渡すと、その呼び出しの `/remote-env` の選択とフォールバックをオーバーライドします。Claude Code は Anthropic ホスト `env_` ID をフラグに渡されたものを拒否するため、それらをターゲットにするには `/remote-env` を使用します。フラグには Claude Code v2.1.224 以降が必要です。

デフォルトでは不十分な場合は環境を設定します。Claude が [デフォルト許可リスト](#default-allowed-domains) 外のドメインに到達する必要がある場合、セッション用に環境変数を設定する必要がある場合、または作業を開始する前に依存関係をインストールする必要がある場合です。

## 環境を設定する

[claude.ai/code](https://claude.ai/code) で新しいセッションを開始する画面のメッセージボックスの下にある環境セレクターから、環境を追加、編集、アーカイブできます。この画面にアクセスするには、[Web オンボーディング](https://code.claude.com/docs/ja/web-quickstart.md) を完了してください。Desktop アプリについては、[クラウドセッション](https://code.claude.com/docs/ja/desktop.md#cloud-sessions) を参照してください。作成した環境はアカウントに個人的なものです。Owner が作成した [共有環境](#organization-shared-environments) も、それらと並んでセレクターに表示されます。設定なしで利用可能な内容については、[インストール済みツール](#installed-tools) を参照してください。

セレクターは、新しいセッションの最初のメッセージを送信するまでしか表示されません。実行中の自分のクラウドセッションの環境を編集するには、上部のセッションタイトルの後にある **⋯** メニューを開き、**Edit environment** を選択します。

**1. 環境セレクターを開く**

新しいセッションの画面で、メッセージボックスの下の行にある最初のコントロールを選択します。

**2. 環境を追加または編集する**

メニューのどこに環境が一覧表示されるかは、画面上のメッセージボックスの位置によって異なります。

* **ウィンドウの中央にある場合**: **Environments** サブメニューを開きます。**Default** 環境を見つけるには、最初のメニューの上部にある検索フィールドにその名前を入力します
* **それ以外の場所にある場合**: **Cloud** 見出しの下を確認します。長いリストの残りを表示するには、**More** 行を選択します

次に、環境を追加または編集します。

* **環境を追加する**: **New environment** を選択して **New environment** ダイアログを開きます。フォームに入力し、**Add environment** を選択します。新しいセッションでは、追加した環境が使用されます。
* **環境を編集する**: 環境の行にホバーし、右側に表示される設定アイコンを選択してダイアログを開きます。

環境を追加する場合、または自分の環境を編集する場合は、ダイアログの [**Network access**](#network-access)、[**Setup script**](#add-a-setup-script)、または [**Environment variables**](#set-environment-variables) 行を選択して、その設定を開きます。最後の変更が終わったら、新しい環境の場合は **Add environment**、既存の環境の場合は **Save changes** で保存します。API キーをセッションの外部に保存するには、[ネットワークシークレットを追加する](#add-network-secrets) を参照してください。

### Claude で環境を設定する

Claude に環境の設定を提案させるには、**New environment** ダイアログで **Set up with Claude** ボタンを選択し、事前入力されたメッセージを送信します。個人環境を変更するには、その環境を使用するクラウドセッションで Claude に依頼します。

たとえば、次のプロンプトはパッケージレジストリへのアクセスを求めます。

```text theme={null}
ビルドから自社のパッケージレジストリにアクセスできません。アクセスできるようにこの環境を更新してください。
```

Claude は提案をカードに表示します。カードを承認すると、その設定が環境に保存されます。承認する前に、root として実行される[セットアップスクリプト](#setup-scripts)を含め、内容を確認してください。[Claude のコマンドに読み取られたく](#set-environment-variables)ないキー、トークン、パスワードがカードに含まれている場合は、カードを拒否してください。

Claude がキーを求めた場合は、claude.ai/code で Claude が表示するフォームに入力してください。フォームはキーを [ネットワークシークレット](#add-network-secrets) として保存します。メッセージには貼り付けないでください。

### 環境変数を設定する

環境変数は `.env` 形式を使用し、1 行に 1 つの `KEY=value` ペアです。プレーン値は引用符が不要で、一致するペアで値を引用符で囲む場合、引用符は値の一部にはなりません。複数行にまたがる値または `#` を含む値を引用符で囲みます。引用符なしの値では、`#` はコメントを開始し、行の残りは削除されます。

次の例は 3 つの変数を定義しています。

```text theme={null}
NODE_ENV=development
LOG_LEVEL=debug
DATABASE_URL=postgres://localhost:5432/myapp
```

セッションは環境の値を通常の環境変数として読み込み、Claude が実行するコマンドはそれらを読み取ることができます。ただし、次のような例外があります。

* **`OTEL_*` 変数**: Claude Code はこれらを独自の [テレメトリエクスポート](https://code.claude.com/docs/ja/monitoring-usage.md#telemetry-from-cloud-sessions-and-claude-tag) 用に保持します
* **モデルプロバイダーの認証情報**: Anthropic ホスト型環境では、`ANTHROPIC_API_KEY` などの変数はコマンドに渡されません

変数を編集、追加、または削除した後、Anthropic ホスト型環境の既存セッションは、VM が復元または再構築されるまで、最後に読み込んだ値を保持します。

* **復元**: VM が [アイドル中に一時停止](#time-limits) した後にメッセージを送信した場合
* **再構築**: 一時停止した VM が [回収](https://code.claude.com/docs/ja/claude-code-on-the-web.md#environment-expired) された後にセッションを再度開いた場合

新しい値をすぐに使用するには、新しいセッションを開始するか、`LOG_LEVEL=trace npm test` のように、実行するコマンドで値を設定するよう Claude に依頼します。

クラウドセッションは起動時に自身でいくつかの変数も設定します。[`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`](https://code.claude.com/docs/ja/env-vars) の場合、セッションが設定する値がここで追加した値を上書きするため、ここでそのキーを追加しても効果がありません。

環境を使用する誰もが値を読み取ることができます。Anthropic ホスト型環境では、エージェントプロキシがリクエストに添付できるキーに対しては、代わりに [ネットワークシークレット](#add-network-secrets) を使用してください。[シークレットを取得しないリクエスト](#requests-that-never-get-the-credential) はそこにリストされています。

### ネットワークシークレットを追加する

ネットワークシークレットは、Claude がその API を呼び出せるようにクラウド環境に保存する API キーまたはトークンです。キーはセッションの VM の外部に保存され、Anthropic のエージェントプロキシは、各リクエストが VM を離れた後、リストしたホストへのリクエストにキーを追加します。セッションはキーを使用でき、API がレスポンスでキーを返した場合はそれを読み取ることもできるため、スコープを狭く限定したキーを保存してください。

ネットワークシークレットは Pro、Max、Ultra、Team、Enterprise プランで利用可能です。

#### 要件

これらの要件によって、シークレットを追加できるかどうか、および追加後にエージェントプロキシがそれを使用できるかどうかが決まります。

* **ロール**: Team および Enterprise プランでは、claude.ai 組織で Admin または User ロールを持っている場合、次の制限が適用されます。
  * **自分の環境**: **Add secret** ボタンを選択すると [短いフォーム](#add-a-secret-without-the-role) が開きます
  * **共有環境**: Owner にシークレットの追加を依頼してください。Owner は管理者設定から [シークレットを追加および削除](#add-a-credential) します
* **環境タイプ**: Anthropic ホスト型クラウド環境。[自己ホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments) にはネットワークシークレットがありません
* **API 到達可能性**: API がインターネットからの接続を受け入れます。リクエストは Anthropic のネットワークから離れるためです
* **暗号化キー**: 組織が顧客管理の暗号化キーを使用する場合、ネットワークシークレットを保存できません

#### シークレットを追加する

シークレットは一度に 1 つずつ追加します。シークレットのホストを変更するには、削除して再度追加します。

[共有環境](#organization-shared-environments) にシークレットを追加するには、[管理者設定](https://claude.ai/admin-settings) の **Cloud environments** ページから環境を編集用に開き、その **Network secrets** 行を選択して、手順 2 から続けます。Team または Enterprise プランで [Admin または User ロール](#requirements) を持っている場合は、自分の環境で手順 1 に従い、その後 [短いフォームに入力](#add-a-secret-without-the-role) します。

**1. 環境のネットワークシークレットを開く**

[claude.ai/code](https://claude.ai/code) で [環境を編集用に開きます](#configure-your-environment)。**Edit cloud environment** ダイアログで、**Network secrets** 行を選択します。環境に既にあるシークレットが表示され、それぞれが適用されるホストが表示されます。

**2. シークレットを追加する**

**Add secret** を選択してフォームに入力します。API キーがリクエストヘッダーで移動する場合はデフォルトの **Secret type**、**Bearer** を保持し、これらのフィールドに入力します。

* **Allowed websites**: `api.example.com` などの API のホスト。先頭の `*.` はすべてのサブドメインと一致します
* **Custom headers**: キーを運ぶヘッダーの 1 行。行には既に **Header name** として `Authorization`、**Prefix** として `Bearer` が入力されています。キー自体を **Value** として貼り付けます。`X-Api-Key` のように値をそのまま受け取るヘッダーの場合、名前を変更してプレフィックスをクリアします

別の方法で認証する API の場合、別の **Secret type** を選択します。リストは [Claude Tag](https://claude.com/docs/claude-tag/overview)（Team および Enterprise プランの Slack 統合）が [接続](https://claude.com/docs/claude-tag/admins/add-connections) に提供するものと同じです。

**3. シークレットを保存する**

**Add** を選択します。シークレットはリストにホストと共に表示され、ダイアログの **Save changes** ボタンなしで保存されます。保存後に値を再度表示することはできません。

シークレットが機能することを確認するには、環境でセッションを開始して Claude に API を呼び出すよう依頼します。例えば `curl` を使用します。API はキーがリクエストにあるかのように応答し、キーはセッションの環境変数に表示されません。

シークレットのリストでシークレットに **Not sent** と表示されている場合、その下のメモに理由と対処方法が示されます。2 つのシークレットが共有するホストについては、エージェントプロキシはそのうちの 1 つだけを送信します。

#### Admin または User ロールでシークレットを追加する

Team または Enterprise プランで [Admin または User ロール](#requirements) を持っている場合、**Add secret** フォームでは 1 つのホストに対して 1 つのシークレットを指定します。

シークレットを追加するには、次の手順に従います。

1. 環境の [**Network secrets** 行](#add-a-credential) を選択します
2. **Add secret** ボタンを選択します
3. 次のフィールドに入力します。
   * **Host**: シークレットを受け取る 1 つのホスト（`api.example.com` など）。フォームは `*.` ワイルドカードを受け付けません
   * **Secret type**: リクエストヘッダーで送信されるキーの場合は **Token**、または **Username and password**。トークンの場合は、キーを **Token** フィールドに貼り付けます。`X-Api-Key` など `Authorization` 以外のヘッダーの場合は、**Header** をその名前に変更します
4. フォームの **Add secret** ボタンを選択して保存します

#### どのリクエストがシークレットを取得するか

エージェントプロキシは、リクエストのホストがそのシークレットにリストしたものと一致する場合、シークレットをリクエストに添付します。セッションは、環境の [ネットワークアクセスレベル](#access-levels) がそれ以外の場合は許可しない場合でも、[シークレットを取得しないホスト](#requests-that-never-get-the-credential) を除いて、これらのホストに到達できます。シークレットは、誰が開始したかに関係なく、環境のセッションに適用されます。

[統合 HIPAA 設定](#network-access-with-the-unified-hipaa-configuration) が適用されている場合は、Owner が先にそのホストを許可する必要があります。

> [!NOTE]
>
> セットアップスクリプトのリクエストでシークレットを送信するには、[コマンドの前に `with-network-secrets` を付けます](#use-an-api-key-in-a-setup-script)。

#### シークレットを取得しないリクエスト

エージェントプロキシは、追加したシークレットをこれらのリクエストに添付しません。

* **GitHub**: [GitHub プロキシ](#github-proxy) は代わりに GitHub へのリクエストを認証するため、GitHub に対してネットワークシークレットは不要です
* **Anthropic API およびパブリックパッケージレジストリ**: `api.anthropic.com`、`registry.npmjs.org`、`jsr.io`、`npm.jsr.io`、`pypi.org`、`files.pythonhosted.org`、`index.crates.io`、および `proxy.golang.org`。プログラムが Console の API キーで Claude API を呼び出す場合は、[ブロックされた Claude API 呼び出しを修正する](#call-the-claude-api) を参照してください
* **Claude Code のテレメトリエクスポート**: OpenTelemetry コレクターが認証情報を必要とする場合は、[クラウドセッションと Claude Tag からのテレメトリ](https://code.claude.com/docs/ja/monitoring-usage.md#telemetry-from-cloud-sessions-and-claude-tag) を参照してください

### CLI から環境を選択する

ターミナルで `/remote-env` を実行して、[`claude --cloud`](https://code.claude.com/docs/ja/claude-code-on-the-web#from-terminal-to-cloud) などの CLI から作成するクラウドセッションのデフォルト環境を選択します。コマンドは既存の環境のピッカーを開き、選択を [ユーザー設定](https://code.claude.com/docs/ja/settings.md#where-settings-live) の `remote.defaultEnvironmentId` キーに保存するため、マシン上のすべてのプロジェクトに適用されます。同じキーが [設定レイヤー](https://code.claude.com/docs/ja/settings.md#settings-precedence) の高い優先度で設定されている場合（リポジトリのプロジェクト設定など）を除きます。

[自己ホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments) ID（`ccpool_...` の形式）は、より厳密なソースルールに従います。Claude Code がそれを受け入れる設定レイヤーについては、[`remote.defaultEnvironmentId`](https://code.claude.com/docs/ja/settings-reference#remote-defaultenvironmentid) を参照してください。

`/remote-env` はデフォルトのみを設定します。セッションを開始せず、環境を追加または編集することはできません。[環境セレクター](#configure-your-environment) から管理します。

### 環境をアーカイブする

環境をアーカイブする前に、その環境を使用しているものを更新してください。対象には次のものが含まれます。

* **スケジュールタスク**: アーカイブするとオフになるため、その環境を使用している [クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md#edit-and-control-scheduled-tasks) を別の環境に向けてください。
* **ネットワークシークレット**: アーカイブするとアクセスが終了する可能性があるため、環境のシークレットを使用している実行中のセッションを完了させてください。アーカイブ後も保存されたままになる可能性があるため、不要になったシークレットは削除してください。
* **CLI デフォルト**: `/remote-env` で環境を保存した場合は、そのコマンドを再度実行して別の環境を選択してください。アーカイブした後、選択し直すまでは、CLI クラウドセッションは [フォールバック環境](#the-default-environment) で開始されます。

自分が作成した環境をアーカイブするには、編集用に開いて **Archive environment** を選択し、確認します。[共有環境](#organization-shared-environments) は、Owner が [管理者設定](https://claude.ai/admin-settings) の **Cloud environments** ページからアーカイブします。環境で既に実行中のセッションは、アーカイブ後も継続します。

環境のダイアログにも **Cloud environments** ページにも、Anthropic ホスト型環境を削除するオプションはありません。[自己ホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments) は、Owner がそのページから削除できます。

### 組織共有環境

Team および Enterprise プランでは、Owner は組織のすべてのメンバーと共有されるクラウド環境を作成できます。同じロールは **Cloud environments** 管理ページで他のすべてを管理します。[自己ホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments) を含みます。Admin ロールはページを開くことができません。それを開くことができるロールの完全なリストは、[サーバー管理設定を管理する](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) ためのものです。

共有環境は各メンバーの [環境セレクター](#configure-your-environment) に表示されることがあるため、チームで 1 つの設定に統一できます。そこで共有環境の設定アイコンを選択すると、その環境の設定の概要が表示されます。この概要は、Owner を含むすべてのメンバーにとって読み取り専用です。

Owner は 2 つの方法のいずれかで環境を組織で利用可能にします。

* **共有環境を作成する**: [管理者設定](https://claude.ai/admin-settings) の **Cloud environments** ページを使用します。これは Owner が共有環境を編集およびアーカイブする場所でもあります。各環境には名前、[ネットワークアクセスレベル](#access-levels)、`.env` 形式の [環境変数](#set-environment-variables)、および [セットアップスクリプト](#setup-scripts) があります。
* **個人の環境を共有する**: 環境セレクターで、**Default** 以外の自分の環境のいずれかを開いて編集し、**Who can use it** 行から共有します。環境の ID は変わらないため、その環境をすでに使用しているセッションやスケジュールタスクは影響を受けません。共有後は、すべてのメンバーがその環境を表示し、その環境でセッションを開始できるようになります。

Owner は [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) で組織の [デフォルト環境](#the-default-environment) を別途選択します。

共有環境のセッションで API キーを使えるようにするには、**Cloud environments** ページで環境を編集する際に[ネットワークシークレット](#add-network-secrets)を追加します。メンバーのセッションがその環境の変数を読み取るため、変数にはシークレットを含めないでください。

### 個人環境をオフにする

セッションがアクセスできるドメインなど、クラウドセッションでメンバーができることを制限するには、[共有環境](#organization-shared-environments) にそれらの制限を設定してから、個人環境をオフにします。個人環境とは、その人の [**Default** 環境](#the-default-environment) など、1 人のユーザーに属する Anthropic ホスト型環境です。個人環境をオフにするには、Team または Enterprise プランと [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が必要です。

オフになっている間は、新しいセッション、[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md) の実行、および [プロジェクト](https://code.claude.com/docs/ja/claude-projects.md) のスレッドは、Owner のものを含め、個人環境で開始できません。個人環境ですでに実行中のセッションは [アイドル状態](#time-limits) になるまで続行できますが、その後はコマンドを実行したりファイルにアクセスしたりできなくなります。そのため、事前に全員に作業をプッシュするよう依頼してください。

**1. メンバー用の環境を設定する**

[**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments) で、共有環境を追加または編集します。ドメインを制限するには、[**Limited** を選択し、許可するドメインをリストします](#allow-specific-domains)。組織で [自己ホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments) が利用可能な場合は、代わりにそれを使用することもできます。

統合 HIPAA 設定が適用されている場合は、共有環境には **Allow network egress** で許可したドメインが適用されないため、[共有環境でドメインを許可する](#allow-a-domain-in-a-shared-environment) の手順に従ってください。

**2. 組織のデフォルトにする**

[**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code) で、**Default environment** リストからその環境を選択します。デフォルトがない状態では、個人環境をオフにすることはできません。

**3. 個人環境をオフにする**

[**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments) で、**Allow members to create personal environments** トグルをオフにします。適用されるまでに数分かかる場合があります。

[Code Review](https://code.claude.com/docs/ja/code-review.md)、[Cowork](https://claude.com/docs/cowork/overview)、および環境が選択されていないプロジェクトは、共有環境ではなく、Anthropic が管理する組み込み環境で引き続き実行できます。

#### 組織が個人環境をオフにした場合

「Environments are managed by your organization」または「Your organization doesn't allow sessions in this environment」と表示される場合は、Owner が個人環境をオフにした可能性があります。新しいセッション、[スケジュールタスク](https://code.claude.com/docs/ja/routines.md#edit-and-control-scheduled-tasks)、および [プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#choose-an-environment-for-threads) には、[共有](#organization-shared-environments) 環境または [自己ホスト型](https://code.claude.com/docs/ja/self-hosted-environments) 環境を選択してください。CLI では [`/remote-env`](#select-an-environment-from-the-cli) を使用します。個人環境は引き続き [**Settings > Code**](https://claude.ai/settings/claude-code#cloud-environments) に保存されています。

### Claude Tag チャンネルが使用する環境を設定する

[Claude Tag](https://claude.com/docs/claude-tag/overview) チャンネルに [事前インストール](#installed-tools) されていないツールチェーンを提供するには、Owner は、そのツールチェーンをインストールする [セットアップスクリプト](#setup-scripts) を持つ [共有環境](#organization-shared-environments) を作成できます。

次の 2 つの方法のいずれかで、チャンネルが使用する環境を指定します。

* [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) で共有環境または自己ホスト型環境を組織の [デフォルト環境](#the-default-environment) として設定します。
* Claude Tag 管理者設定で [チャンネルに 1 つをピンする](https://claude.com/docs/claude-tag/admins/troubleshooting#channel-sessions-use-the-wrong-environment-or-can%E2%80%99t-find-one)。

## ネットワークアクセス

各環境は 1 つのネットワークアクセスレベルを設定します。これは、セッションが行える送信接続を制御します。新しい環境は **Allow package managers** がチェックされた **Limited** で開始されるため、そのセッションはパッケージレジストリおよび他の [許可リストに登録されたドメイン](#default-allowed-domains) に到達できます。組織に統合 HIPAA 設定が適用されている場合は、まず [統合 HIPAA 設定でのネットワークアクセス](#network-access-with-the-unified-hipaa-configuration) をお読みください。

環境のネットワークアクセスを変更するには、[編集用に開き](#configure-your-environment)、ダイアログの **Network access** セレクターを使用します。[共有環境](#organization-shared-environments) はそこで読み取り専用で開くため、Owner は [管理者設定](https://claude.ai/admin-settings) の **Cloud environments** ページからネットワークアクセスを変更します。セレクターを開くコントロールは、[Default 環境](#the-default-environment) に記載されているアプリサーフェスと [クラウドスケジュールタスクエディター](https://code.claude.com/docs/ja/routines.md#environments-and-network-access) に表示されます。

> [!NOTE]
>
> 自分の環境では、有効にした MCP コネクタは、**Allowed domains** フィールドにホストを追加しなくても機能します。コネクタのトラフィックは Anthropic のサーバーを通じて移動するためです。不要なコネクタをオフにして、Claude が到達できるツールを制限します。
>
> **None** に設定されている、または **Allow package managers** チェックボックスがオフの状態で **Limited** として保存されたことがある [共有環境](#organization-shared-environments) では、ホストがリストされていないコネクタなしでセッションが開始されることがあります。メンバーがセッションまたはスケジュールタスクで有効にしたコネクタを維持するには、Owner が **Limited** を選択し、そのサーバー URL のホストを **Allowed domains** フィールドに追加します。その後に開始されるセッションでそのコネクタが利用できるようになります。

Anthropic ホスト環境のネットワークアクセスを変更すると、`curl` などのコマンドが[エージェントプロキシ](#add-network-secrets)を通じて送信するリクエストについて、既存のセッションは約 1 分以内に新しい設定に従います。その後もリクエストがブロックされる場合は、新しいセッションを開始してください。

### アクセスレベル

[環境ダイアログ](#configure-your-environment)の **Network access** フィールドは、3 つのレベルのいずれかを取ります。

| レベル | 送信接続 |
| :- | :- |
| **None** | セッションのネットワークを通じた送信ネットワークアクセスなし |
| **Limited** | **Allow package managers** がチェックされている間はパッケージレジストリ、GitHub、クラウド SDK の [デフォルト許可リスト](#default-allowed-domains)、およびユーザーが [リストしたドメイン](#allow-specific-domains)。[ブロックされたリクエストの表示例](https://code.claude.com/docs/ja/errors.md#host-not-allowed-in-a-cloud-session) を参照してください。 |
| **Full** | 任意のドメイン |

どのレベルを選択しても、セッションはこれらに到達できます。これらはそれぞれ、セッションのネットワーク許可リストを通じない経路を取るためです。

* GitHub（[別のプロキシ](#github-proxy)を通じて）
* 自分の環境で有効にした [MCP コネクタ](#network-access)（Anthropic のサーバーを通じて）
* 環境の [ネットワークシークレット](#add-network-secrets) にリストしたホスト（[シークレットを取得しないホスト](#requests-that-never-get-the-credential) を除く）
  * [統合 HIPAA 設定](#network-access-with-the-unified-hipaa-configuration)が適用されている場合は、先に Owner がホストを許可する必要があります
* 統合 HIPAA 設定以外では、組織が [**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag) の **Everywhere** 設定で許可しているドメイン（[エージェントプロキシ](#add-network-secrets)を通じて）
* Anthropic API（Claude Code 独自のリクエスト用。[セキュリティと分離](https://code.claude.com/docs/ja/claude-code-on-the-web.md#security-and-isolation) に記載されているように **None** でも）
* Anthropic API（コードが行う呼び出し用。[ブロックされる呼び出し](#call-the-claude-api)を除く）

**Trusted** または **Custom** として保存された環境は、引き続き同じホストに到達し、次のように開きます。

* **Trusted として保存された場合**：**Allow package managers** がチェックされた **Limited** として開きます
* **Custom として保存された場合**：設定したとおりの **Allowed domains** リストと **Allow package managers** を持つ **Limited** として開きます。リストに単独の `*` が含まれていた場合は **Full** として開きます

### 特定のドメインを許可する

統合 HIPAA 設定が適用されている場合は、代わりに [統合 HIPAA 設定でのネットワークアクセス](#network-access-with-the-unified-hipaa-configuration) に従ってください。

[デフォルト許可リスト](#default-allowed-domains) にないドメインを許可するには、環境の **Network access** セレクターで **Limited** を選択し、**Allowed domains** フィールドに 1 行に 1 つのドメインをリストします。先頭の `*.` はすべてのサブドメインにマッチします。この例は、内部プロジェクトが必要とする 3 つのホストを許可します。

```text theme={null}
api.example.com
*.internal.example.com
registry.example.com
```

**Allow package managers** がチェックされている間、この環境のセッションはリストしたドメインに加えて [デフォルト許可リスト](#default-allowed-domains) にも到達します。デフォルト許可リストを除外するには、チェックボックスをオフにします。共有環境では、チェックボックスをオフにすると [コネクタも失われる場合があります](#network-access)。再度チェックしても、コネクタが戻らないことがあります。この許可リストを通じないトラフィックについては、[アクセスレベル](#access-levels) を参照してください。

組織が[アーティファクト](https://code.claude.com/docs/ja/artifacts.md#availability)を使用する場合、セッションがそれらを読み取るために `*.frame.claudeusercontent.com` をリストに含める必要はありません。リストがそのホストを除外する場合、Claude Code はセッションの Anthropic への接続を通じてアーティファクトコンテンツを読み取ります。ホストを許可リストに保持する 2 つの状況があります。

* **この環境のセッションが別の組織のパブリックアーティファクトを開く**：Claude Code はホストから直接それらをフェッチするため、このリストに追加します。
* **ローカル CLI または自己ホスト型ランナーを設定している**：ホストをその許可リストに保持します。[ネットワークアクセス要件](https://code.claude.com/docs/ja/network-config.md#network-access-requirements) と自己ホスト型 [ネットワーク要件](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#network-requirements) を参照してください。

[統合 HIPAA 設定](#network-access-with-the-unified-hipaa-configuration)以外では、各環境は独自の許可ドメインリストを持ちます。そのリストにドメインを追加する[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)はありません。チームに 1 つの標準リストを提供するには、Owner が **Limited** ネットワークアクセスとそのリストを持つ[組織共有環境](#organization-shared-environments)を作成できます。

メンバーが独自のリストを使用できないようにするには、Owner は [個人環境をオフにする](#turn-off-personal-environments) ことができます。

### 統合 HIPAA 設定でのネットワークアクセス

組織に[統合 HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration)が適用されていて、クラウドセッションがパッケージレジストリなどの[ドメインに到達できない](https://code.claude.com/docs/ja/errors.md#host-not-allowed-in-a-cloud-session)場合は、Owner にそのドメインの許可を依頼してください。Owner には、ドメイン、セッションが実行される環境、およびそれに該当する以下の手順を伝えます。

設定が適用されているかどうかを確認するには、**Default** または他の個人環境の[環境ダイアログ](#configure-your-environment)を開き、**Network access** を選択します。ダイアログに「Your organization's policy sets which domains cloud sessions can reach.」と表示されていれば、適用されています。

#### 個人環境でドメインを許可する

統合 HIPAA 設定が適用されている場合、**Default** およびメンバーの他の個人環境のセッションについては、Owner が最初の 2 つの手順を行い、開発者が 3 つ目の手順を行います。

**1. ネットワーク送信をオンにする**

[**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities) に移動し、**Allow network egress** トグルをオンにして、通知が表示された場合は承諾します。チャットと Cowork でのコード実行も、ここで許可したドメインに到達できるようになります。

以前に保存された値はトグルがオンになるとすぐに再び適用されるため、次の手順の行をすぐに確認し、不要になった値は変更してください。

**2. ドメインを許可する**

**Allow network egress** トグルの下に表示される行を設定します。

* **Domain allowlist**：**Package managers only** を選択すると、npm、Yarn、PyPI、crates.io のレジストリと、Ubuntu のパッケージアーカイブや `raw.githubusercontent.com` などのいくつかの他のホストが許可されます。セッションは [デフォルト許可リスト](#default-allowed-domains) 全体を取得するわけではありません。**Additional allowed domains** にリストされたホストのみを許可するには、**None** を選択します。
* **Additional allowed domains**：その他の各ホストを `registry.example.com` のように正確な名前で追加します。クラウドセッションは、`*.example.com` などのワイルドカードエントリや、`.internal` または `.local` で終わる名前などの内部名をスキップします。

**Domain allowlist** が **All domains** に設定されている間、クラウドセッションはここで許可したどのドメインにも到達できないため、**Package managers only** または **None** を選択してください。変更後に通知が表示された場合は承諾します。

**3. Limited を選択して新しいセッションを開始する**

環境のダイアログで、アクティブなままの **Network access** セレクターで **Limited** を選択します。その後、保存して新しいセッションを開始します。**Full** は保存できません。また、セッションが [ネットワークシークレット](#add-network-secrets) のホストに到達するには、引き続き Owner がそのホストを許可する必要があります。

#### 共有環境でドメインを許可する

[共有環境](#organization-shared-environments)のセッションは、個人環境で許可されたドメインを取得しません。統合 HIPAA 設定が適用されている状態で 1 つの共有環境のセッションに対してドメインを許可するには、Owner が次の手順に従います。

**1. 共有環境で Limited を選択する**

[管理者設定](https://claude.ai/admin-settings) の **Cloud environments** ページに移動し、環境を編集用に開きます。**Network access** で **Limited** を選択します。**Organization settings > Capabilities** の **Allow network egress** はそのままにしておきます。

**2. ドメインを許可する**

**Limited** の下に表示されるフィールドのいずれか、または両方を使用します。

* **Allow package managers**：チェックすると、npm、Yarn、PyPI、crates.io のレジストリと、Ubuntu のパッケージアーカイブや `raw.githubusercontent.com` などのいくつかの他のホストが許可されます。セッションは [デフォルト許可リスト](#default-allowed-domains) 全体を取得するわけではありません。
* **Allowed domains**：その他の各ホストを正確な名前で追加します。

**3. 環境を保存する**

環境を保存し、通知が表示された場合は承諾します。すべてがすでに設定されていた場合でも保存してください。統合 HIPAA 設定が適用された状態で Owner が保存するまで、セッションはそのドメインを一切取得しないためです。

Owner が保存した後、開発者は共有環境で新しいセッションを開始します。

### ブロックされた Claude API 呼び出しを修正する

2026年12月14日の週から、**None** または **Limited** の[ネットワークアクセス](#access-levels)が設定された Anthropic ホストのセッションでは、コードが別の組織の認証情報を使用して行う一部の Claude API 呼び出しが失敗します。セッションは claude.ai の組織内で実行されるため、Claude Console の API キーは別の組織のものとして扱われます。

ブロックされる呼び出しには、Messages、Files、[Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) のリクエスト、および[スケジュールタスクのトリガー](https://code.claude.com/docs/ja/routines.md#trigger-a-scheduled-task)が含まれます。

API キーを使用した場合、ブロックされた呼び出しのほとんどは、次のメッセージとともに HTTP 403 を返します。

```text theme={null}
Access restricted by network policy. Contact IT Administrator.
```

ファイルのアップロードとダウンロードは HTTP 404 を返します。一部の Managed Agents のエラーは、`Requests sent from a sandbox with restricted network access` または `The organization that sent this request is not allowed from this sandbox` で始まります。

Console の API キーを引き続き使用するには、プログラムをローカルマシン、CI、または独自のサーバーで実行してください。プログラムをセッション内で実行する必要がある場合は、代わりに[他の組織の API キーを許可する](#allow-keys-from-other-organizations)を参照してください。

プログラムを移行した後、セッションがそのキーを使用しなくなるよう、次の場所からキーを削除します。

* 環境の[変数](#set-environment-variables)と[セットアップスクリプト](#setup-scripts)。[共有環境](#organization-shared-environments)の場合は、Owner に依頼してください。
* [クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)のプロンプト
* セッションが使用する `.env` ファイルとリポジトリ

#### 他の組織の API キーを許可する

プログラムをクラウドセッションで実行する必要がある場合は、セッションを実行する claude.ai の組織で **Allow API keys and sign-ins from any organization** 設定をオンにできます。この設定は、すべての組織や製品で利用できるわけではありません。

プログラムが Managed Agents のリソースを作成または変更する場合は、この設定を使用せず、プログラムをセッションの外で実行してください。セッションイベントを送信するリクエストやデプロイを実行するリクエストなど、それらのリクエストの多くは設定がオンでも失敗します。

> [!WARNING]
>
> この設定をオンにすることは推奨されません。組織内の全員が、他の組織の認証情報をブロックするセキュリティ保護を失うためです。影響を受ける製品は次のとおりです。
>
> * Claude Code のクラウドセッションとクラウドスケジュールタスク
> * 人、スケジュール、またはトリガーが開始する [Cowork](https://claude.com/docs/cowork/overview) のクラウドセッション
> * Slack の [Claude Tag](https://claude.com/docs/claude-tag/overview)
> * Claude のチャットでのコード実行

プランの **Capabilities** ページから設定をオンにします。

* **Free、Pro、Max、Ultra**：[**Settings > Capabilities**](https://claude.ai/settings/capabilities) に移動します
* **Team と Enterprise**：[**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities) で設定をオンにするよう Owner に依頼します

設定が有効になるまで約 15 分待ってから、新しいセッションを開始してください。設定をオンにできない場合、または呼び出しが引き続き失敗する場合は、プログラムをセッションの外で実行してください。

設定をオフにする場合も約 15 分かかります。それまでに開始または再開されたセッションは、[停止する](https://code.claude.com/docs/ja/claude-code-on-the-web.md#environment-expired)まで他の組織のキーを引き続き使用できます。

### ダウンロードに失敗する Go モジュールを修正する

Anthropic ホスト環境のネットワークアクセスが **Limited** の場合、`go.example.com/mylib` のようなあまり一般的でないホスト上のモジュールに対して `go get` が失敗することがあります。次のようなエラーが表示される場合があります。

* `unrecognized import path`
* `The egress proxy does not look this Go module up`

これらのエラーを修正するには、モジュールのホストを [**Allowed domains** フィールド](#allow-specific-domains) と Go の `GOPRIVATE` 変数に追加します。Go は `GOPRIVATE` 内のホストについて `sum.golang.org` による検証をスキップするため、信頼できるホストのみを追加してください。

`GOPRIVATE` を設定するには、モジュールのホストを指定した次の行を、モジュールをダウンロードするどの行よりも前に [セットアップスクリプト](#setup-scripts) へ追加します。

```bash theme={null}
go env -w GOPRIVATE=go.example.com
```

複数のホストはカンマで区切ります。[環境変数](#set-environment-variables) で `GOPRIVATE` を設定している場合は、そこにもホストを追加してください。

更新したスクリプトを実行するために新しいセッションを開始し、ダウンロードを再試行します。

### GitHub プロキシ

Anthropic ホスト環境では、すべての GitHub 操作は、環境の [アクセスレベル](#access-levels) に関係なく、セッションの VM の外に実際の GitHub 認証情報を保つ専用プロキシを通じて行われます。自己ホスト型環境のセッションは、デプロイが提供する認証情報で git 操作を認証します。[git を設定する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#configure-git) はオプションをカバーしており、セッションごとにミントされた認証情報と同じプロキシへのオプトインが含まれます。プロキシは以下を提供します。

* **Git credentials**：VM 内の git クライアントはスコープ付き認証情報を使用し、プロキシはそれを検証して実際の GitHub トークンと交換します。
* **API requests**：組み込み GitHub ツールからのリクエスト、および [`proxy-injected` プレースホルダー](#work-with-github-issues-and-pull-requests)の下の `gh` からのリクエストは、実際の認証情報に置き換えられて送信されます。
* **Push restrictions**：プロキシは、ブランチの削除と、タグなどブランチ以外のもののプッシュを拒否します。プッシュで更新できるブランチは制限しません。それを制限するには、GitHub のブランチ保護ルールまたはルールセットを使用してください。
* **Repository scope**：プロキシは、セッションに接続されたリポジトリに対する GitHub API リクエストを処理します。他のリポジトリに対する API リクエストは、`GitHub access to` で始まり `is not enabled for this session` を含むメッセージとともに 403 を受け取ります。`github.com/{owner}/{repo}/archive/` または `codeload.github.com` の URL 経由で取得するソースアーカイブも、リポジトリが接続されていない場合は、パブリックリポジトリであっても同じ 403 を受け取ります。
* **GraphQL restrictions**：プロキシは GitHub の GraphQL エンドポイントへのリクエストを、`GitHub GraphQL is not available from Claude Code sessions` で始まり REST フォールバック `gh api repos/{owner}/{repo}/...` を示すメッセージとともに 403 で拒否します。`gh pr` や `gh issue` など GraphQL を使用する `gh` サブコマンドも同じ 403 を受け取ります。制限は、提供する認証情報に関係なく、プロキシを通じたすべてのリクエストに適用されるため、設定した `GH_TOKEN` は同じ 403 を取得します。Claude はプロキシを通じて Projects v2 などの GraphQL にのみ存在する GitHub API に到達できません。

パブリックリポジトリからのコミットされたファイルは `raw.githubusercontent.com` を通じて到着し、[セキュリティプロキシ](#security-proxy) が代わりに処理します。そのドメインは [デフォルト許可リスト](#default-allowed-domains) にあるため、環境の [ネットワークアクセス](#access-levels) がそのリストを許可している限り、それらのファイルは到達可能なままです。

### セキュリティプロキシ

Anthropic ホスト環境のクラウドセッションは、セキュリティと不正使用防止のための HTTP/HTTPS ネットワークプロキシの背後で実行されます。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#default-deny-egress)では、送信トラフィックは代わりに独自のネットワーク境界を通じて離脱します。Anthropic ホストセッションの VM からの送信インターネットトラフィックはこのプロキシを通じて渡され、このプロキシは以下を提供します。

* 悪意のあるリクエストに対する保護
* レート制限と不正使用防止

Anthropic ホストセッションで、`curl` が `CONNECT tunnel failed, response 403` を報告する場合、または Chrome が `net::ERR_TUNNEL_CONNECTION_FAILED` を報告する場合は、[ネットワークアクセス](#network-access) がそのホストを許可していることを確認してください。

## クラウドセッションで利用可能な機能

Anthropic ホスト環境では、各セッションは独自のオペレーティングシステムと CPU アーキテクチャに関係なく、Ubuntu 24.04 を x86\_64 で実行する新しい仮想マシン（VM）を取得し、リポジトリがクローンされ、一般的なツールチェーンが事前にインストールされています。依存関係が Ruby ネイティブ拡張機能付きの gem やプリビルド Python wheels などのプリコンパイル済みバイナリを提供する場合は、VM に合わせて x86\_64 Linux ビルドを使用してください。このセクションでは、Anthropic ホストのデフォルト、組み込み GitHub ツール、[テストとサービスの実行](#run-tests-start-services-and-add-packages)方法、各 VM が取得する[リソース制限](#resource-limits)、および[時間制限](#time-limits)について説明します。

> [!NOTE]
>
> 組織が[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)にルーティングするセッションは、代わりに独自のランナーで実行され、ランナーイメージが提供するツールを使用します。

### セットアップから引き継がれるもの

> [!NOTE]
>
> [プロジェクト](https://code.claude.com/docs/ja/claude-projects.md)内のクラウドスレッドは、この表のリポジトリ設定のうち一部しか読み込みません。スレッドは `.mcp.json` サーバーや `.claude/settings.json` のフックと権限ルールなしで開始され、スキル、エージェント、コマンドをスキップする場合があります。[スレッドがリポジトリから取り込むもの](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories)を参照してください。
>
> [PR Steward](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository) セッションと [Approvals 分類器の実行](https://code.claude.com/docs/ja/approvals-classifiers.md#what-a-classifier-run-can-read-and-change)も、読み込むのはその一部のみです。

クラウドセッションはリポジトリの新しいクローンから開始されます。

次の表は、セットアップのどの部分がクラウドセッションで利用可能かを示しています：

| | クラウドセッションで利用可能 | 理由 |
| :- | :- | :- |
| リポジトリの `CLAUDE.md` | はい | クローンの一部 |
| リポジトリの `.claude/settings.json` フック、および `deny` と `ask` の権限ルール | はい（セッションが 1 つのリポジトリで開始され、それ以降リポジトリが追加されていない場合）。ただし [Claude Tag](https://claude.com/docs/claude-tag/overview) セッションと[読み込む内容が少ないセッション](#what-carries-over-from-your-setup)を除く | クローンの一部。複数のリポジトリを持つセッションについては、[読み取られる設定](https://code.claude.com/docs/ja/settings.md#settings-in-cloud-sessions)を参照してください |
| リポジトリの `.claude/settings.json` の `allow` ルールと [`additionalDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-additionaldirectories) | いいえ、Anthropic ホスト環境の場合 | これらには[ワークスペースの信頼](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)が必要ですが、セッションはそれなしで開始されます |
| リポジトリの `.mcp.json` MCP サーバー | はい（セッションが 1 つのリポジトリで開始され、それ以降リポジトリが追加されていない場合）。ただし Claude Tag セッションと[読み込む内容が少ないセッション](#what-carries-over-from-your-setup)を除く | クローンの一部、セッションの作業ディレクトリから検出されます。セルフホスト環境については、[どのリポジトリの設定が適用されるか](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories)を参照してください |
| リポジトリの `.claude/rules/` | はい | クローンの一部 |
| リポジトリの `.claude/skills/`、`.claude/agents/`、`.claude/commands/` | はい | クローンの一部 |
| リポジトリの `.claude/settings.json` で宣言されたマーケットプレイス | いいえ、Anthropic ホスト環境の場合 | セッションは、リポジトリが [`extraKnownMarketplaces`](https://code.claude.com/docs/ja/settings-reference#extraknownmarketplaces) の下にリストしているマーケットプレイスを追加しません。セルフホスト環境については、[どのリポジトリの設定が適用されるか](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories)を参照してください |
| 組織の[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) | はい、ただし [Claude Tag](https://claude.com/docs/claude-tag/overview) セッションと、[Amazon Bedrock または Google Cloud の Agent Platform を使用する](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#what-differs-from-sessions-on-the-anthropic-api)セルフホストランナーを除く | セッション開始時に Anthropic のサーバーから取得されます。クラウドセッションで `availableModels` がどのように適用されるかについては、[サーフェスごとの適用範囲](https://code.claude.com/docs/ja/model-config.md#surface-coverage) を参照してください。MDM または管理設定ファイルを通じてデバイスにデプロイされた設定はクラウド環境に届きません。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)では、セッションはランナーイメージの管理設定ファイルも読み取ります。[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)に従います |
| ユーザー `~/.claude/CLAUDE.md` | いいえ | マシンに存在し、リポジトリには存在しません。[リポジトリにコミットせずに個人設定を追加する](#add-personal-preferences-without-committing-to-the-repo)を参照してください |
| ユーザー `~/.claude/skills/`、`~/.claude/agents/`、`~/.claude/commands/` | いいえ | マシンに存在し、リポジトリには存在しません。代わりにリポジトリの `.claude/` ディレクトリにコミットしてください。クラウドセッションは [claude.ai で有効にしたスキル](https://code.claude.com/docs/ja/skills.md#skills-in-cowork-and-cloud-sessions)を自動的に読み込みます |
| ユーザー設定でのみ有効なプラグイン | いいえ | ユーザースコープの `enabledPlugins` はマシンの `~/.claude/settings.json` に存在します。使用するには、[プラグインをインストールする](https://code.claude.com/docs/ja/plugins/install.md#install-a-plugin)の **クラウドセッション** タブを参照してください |
| デフォルトのローカルスコープまたはユーザースコープで `claude mcp add` を使用して追加した MCP サーバー | いいえ | これらのスコープでは、コマンドはマシンの `~/.claude.json` に書き込みます。リポジトリの [`.mcp.json`](https://code.claude.com/docs/ja/mcp#project-scope) に書き込むには、リポジトリのルートから `claude mcp add --scope project` を実行し、そのファイルをコミットしてください |
| リポジトリの `.claude/settings.json` `env` ブロック内のプロキシおよび TLS 変数（`NODE_EXTRA_CA_CERTS` や [mTLS クライアント証明書変数](https://code.claude.com/docs/ja/network-config.md#mtls-authentication)など） | いいえ、Anthropic ホスト環境の場合 | ホスティング環境がセッションの API 接続を管理するため、Claude Code はこれらのキーを無視します |
| Claude が呼び出すサービスの API キーとトークン | Anthropic ホスト環境では、[ネットワークシークレット](#add-network-secrets)として | キーを環境に一度追加すると、エージェントプロキシがリストしたホストへのリクエストにそれを添付します。エージェントプロキシが[添付できない](#requests-that-never-get-the-credential)キーは環境変数に留まります |
| AWS SSO のようなインタラクティブ認証 | いいえ | サポートされていません。SSO はクラウドセッションで実行できないブラウザベースのログインが必要です |

クラウドセッションで独自の構成を利用可能にするには、リポジトリにコミットしてください。

環境を使用する誰もが環境変数とセットアップスクリプトを読むことができます。ダイアログの **Environment variables** の下のメモはそのことを述べており、シークレットをそこに置かないよう警告しています。Anthropic ホスト環境では、代わりにエージェントプロキシが添付できるキーを[ネットワークシークレット](#add-network-secrets)として保存してください。

#### リポジトリにコミットせずに個人設定を追加する

Anthropic ホスト環境では、共有リポジトリに置きたくない設定のために、`~/.claude/CLAUDE.md` を書き込む[セットアップスクリプト](#setup-scripts)を追加してください。Claude Code はそのファイルをセッション内で[ユーザー指示](https://code.claude.com/docs/ja/memory.md#choose-where-to-put-claude-md-files)として読み込みます。この例では、コミットメッセージに関する設定を指定します：

```bash theme={null}
#!/bin/bash
mkdir -p ~/.claude
cat > ~/.claude/CLAUDE.md <<'EOF'
Use conventional commit messages.
EOF
```

このスクリプトは[共有環境](#organization-shared-environments)ではなく、自分の環境のいずれかに設定してください。

次のクラウドセッションで `/context` を実行し、**Memory files** の下に `/root/.claude/CLAUDE.md` が表示されることを確認してください。

### インストール済みツール

クラウドセッションには、一般的な言語ランタイム、ビルドツール、データベースが事前にインストールされています。以下の表は、カテゴリ別に含まれるものをまとめています。

| カテゴリ | 含まれるもの |
| :- | :- |
| **Python** | Python 3.x（pip、poetry、uv、black、mypy、pytest、ruff 付き） |
| **Node.js** | 22（デフォルト）と 24（npm、yarn、pnpm、bun¹、eslint、prettier、chromedriver 付き）。24 を使用するには、`node` と同じコマンド内で `/opt/node24/bin` を `PATH` の先頭に置いてください |
| **Ruby** | 3.1、3.2、3.3（gem、bundler、rbenv 付き） |
| **PHP** | 8.3（Composer 付き） |
| **Java** | OpenJDK 21（Maven と Gradle 付き） |
| **Go** | モジュールサポート付き Go |
| **Rust** | rustc と cargo |
| **C/C++** | GCC、Clang、cmake、ninja、conan |
| **Docker** | docker、dockerd、docker compose |
| **データベース** | PostgreSQL 16、Redis 7.0 |
| **ブラウザ** | `/usr/bin/google-chrome` の Chrome for Testing（`CHROME_PATH` 環境変数がそのパスに設定されています） |
| **ユーティリティ** | git、gh、jq、yq、ripgrep、tmux、vim、nano |

¹ Bun はインストールされていますが、パッケージ取得の[プロキシ互換性の問題](#install-dependencies-with-a-sessionstart-hook)が既知です。

このテーブルのほとんどのツールのバージョンを取得するには、クラウドセッションで `check-tools` を実行するよう Claude に依頼してください。これは `/` で入力するコマンドではなく、セッション VM にインストールされたシェルコマンドです。[Claude がすべての VM コマンドを実行するため](#run-tests-start-services-and-add-packages)、Claude に依頼します。Ruby、PHP、bun、PostgreSQL、Redis など、報告されないツールについては、Claude にそのツール独自のバージョンコマンド（例：`psql --version`）を実行するよう依頼してください。

このリストの外のツールチェーン（.NET SDK など）は、パッケージレジストリが[デフォルト許可リスト](#default-allowed-domains)にある場合でも、事前にインストールされていません。[セットアップスクリプト](#setup-scripts)でインストールしてください。

### GitHub の issue とプルリクエストを操作する

クラウドセッションには、Claude が issue を読み取り、プルリクエストをリストし、diff を取得し、セットアップなしでコメントを投稿できる組み込み GitHub ツールが含まれています。これらのツールは[GitHub プロキシ](#github-proxy)を通じて認証され、[GitHub 認証オプション](https://code.claude.com/docs/ja/claude-code-on-the-web.md#github-authentication-options)で構成した方法を使用するため、トークンはコンテナに入りません。

[環境設定](#set-environment-variables)で `GH_TOKEN` または `GITHUB_TOKEN` を自分で設定するか、両方を設定しないままにして[GitHub プロキシ](#github-proxy)に認証を処理させることができます：

* トークンを設定した場合、コンテナに変更されずに渡されるため、スクリプトと GitHub の[`gh` CLI](https://cli.github.com)がそれを直接使用します。
* どちらも設定せず、[GitHub プロキシ](#github-proxy)がセッションの認証を処理している場合、Claude が実行するコマンドでは両方の変数がプレースホルダー文字列 `proxy-injected` として読み取られ、プロキシは送信 GitHub リクエストで実際の認証情報に置き換えます。アタッチされたリポジトリに対する `gh api` 呼び出しは独自のトークンなしで動作しますが、`GITHUB_TOKEN` を直接読み取るスクリプトはプレースホルダーを取得し、使用可能なトークンは取得しません。

設定したトークンは通常の環境変数であるため、環境を使用する誰もがそれを読むことができます。プロキシパスは認証情報を環境構成とセッション VM から除外します。

セッションにどちらが適用されるかを確認するには、Claude に `echo $GH_TOKEN` を実行するよう依頼してください。

GitHub の[`gh` CLI](https://cli.github.com)は事前にインストールされています。組み込みツールがカバーしていない GitHub 操作が必要な場合は、`gh api` で REST API を呼び出すよう Claude に依頼してください。`gh workflow list` など、REST API を使用する `gh` サブコマンドも動作します。`gh pr` や `gh issue` など、GraphQL を使用するサブコマンドはプロキシによって[拒否されます](#github-proxy)。`gh` は `GH_TOKEN` を自動的に読み取るため、`gh auth login` を実行する必要はありません。

### セッションに出力をリンクバックする

各クラウドセッションは claude.ai 上にトランスクリプト URL を持ち、セッションは `CLAUDE_CODE_REMOTE_SESSION_ID` 環境変数から独自の ID を読み取ることができます。これを使用して、PR 本文、コミットメッセージ、Slack 投稿、または生成されたレポートに追跡可能なリンクを配置し、レビュアーがそれらを生成した実行を開くことができるようにします。

Claude Code は、クラウドセッションでのコミットに `Claude-Session: <url>` git トレーラーを追加するよう Claude に指示します。このトレーラーの指示をオフにするには、[セッションが読み取る設定ファイル](https://code.claude.com/docs/ja/settings.md#settings-in-cloud-sessions)で [`attribution.sessionUrl`](https://code.claude.com/docs/ja/settings-reference#attribution-sessionurl) を `false` に設定します。

Claude が投稿する Slack メッセージやレポートファイルなど、コミットまたは PR 以外のものにセッションリンクを含めるには、Claude に次のコマンドを実行させ、その出力を使用してください。このコマンドは環境変数の値の `cse_` プレフィックスをトランスクリプト URL が期待する `session_` プレフィックスに変換します：

```bash theme={null}
echo "https://claude.ai/code/${CLAUDE_CODE_REMOTE_SESSION_ID/#cse_/session_}"
```

### テストの実行、サービスの開始、パッケージの追加

セッションの VM でテストを実行したりサービスを開始したりするよう Claude に依頼してください。

#### テストの実行

テストを実行するには、「`tests/` の失敗したテストを修正してください」や「各変更後に pytest を実行してください」のように、プロンプトで Claude に依頼してください。[事前にインストールされたツールチェーン](#installed-tools)に付属するテストランナー（pytest や cargo test など）は追加のセットアップなしで動作します。

#### サービスの開始

PostgreSQL と Redis は事前にインストールされていますが、デフォルトでは実行されていません。必要なものを開始するよう Claude に依頼してください。実行するコマンドは次のとおりです：

```bash theme={null}
service postgresql start
```

```bash theme={null}
service redis-server start
```

Docker はコンテナ化されたサービスを実行するために利用可能です。Claude に `docker compose up` を実行するよう依頼して、プロジェクトのサービスを開始してください。イメージをプルするためのネットワークアクセスは環境の[アクセスレベル](#access-levels)に従い、[デフォルト許可リスト](#default-allowed-domains)には Docker Hub および他の一般的なレジストリが含まれます。

イメージが大きいか遅い場合は、[セットアップスクリプト](#setup-scripts)に `docker compose pull` または `docker compose build` を追加してください。[環境キャッシュ](#environment-caching)はプルされたイメージを保持するため、各新しいセッションはディスク上にそれらを持ちます。キャッシュはファイルのみを保存し、実行中のプロセスは保存しないため、Claude は各セッションでコンテナを開始します。

#### パッケージの追加

事前にインストールされていないパッケージを追加するには、[セットアップスクリプト](#setup-scripts)を使用してください。セッション中に Claude にパッケージをインストールするよう依頼することもできますが、これらのインストールは他のセッションに引き継がれません。

### リソース制限

Anthropic ホスト環境のクラウドセッションは、時間とともに変わる可能性のある概算リソース上限で実行されます：

* 4 vCPU
* 16 GB の RAM
* 30 GB のディスク

VM は大規模なビルドジョブやメモリ集約的なテストなど、大幅により多くのメモリを必要とするタスクを停止する可能性があります。これらの制限を超えるワークロードの場合は、[Remote Control](https://code.claude.com/docs/ja/remote-control.md)を使用して Claude Code を独自のハードウェアで実行するか、組織が運用するコンピュートで[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)でクラウドセッションを実行してください。

### 時間制限

Anthropic ホスト環境では、ビルド、インストール、テスト実行など、クラウドセッションでの長時間実行作業に対して、これらの時間制限が適用されます。各エントリは制限を定義するセクションにリンクしています。

* **Claude が実行するコマンド**：クラウド環境は独自のコマンドタイムアウトを設定しないため、Bash ツールのデフォルトが適用されます。Claude はデフォルトでフォアグラウンドコマンドを 2 分間待機し、最大 10 分間要求できます。

  コマンドが[タイムアウト](https://code.claude.com/docs/ja/tools-reference.md#timeout-and-output-limits)に達すると、Claude Code はそれを[バックグラウンドに移動](https://code.claude.com/docs/ja/tools-reference.md#foreground-commands-that-move-to-the-background)できます。この方法で移動されたコマンドは、Claude Code が[バックグラウンド時間制限](https://code.claude.com/docs/ja/tools-reference.md#time-limit-for-background-commands)でそれを停止するまで実行し続けることができます。`BASH_DEFAULT_TIMEOUT_MS` を `1800000` ミリ秒より上に設定すると、その制限とフォアグラウンドデフォルトの両方が長くなります。
* **SessionStart hooks**：Claude Code は、hook エントリで[`timeout`](https://code.claude.com/docs/ja/hooks#common-fields)（秒単位）を設定しない限り、600 秒後に `command` hook をキャンセルします。Claude Code は[`async: true`](https://code.claude.com/docs/ja/hooks#run-hooks-in-the-background)で実行する hook に対してタイムアウトを適用しません。
* **セットアップスクリプト**：約 5 分以上かかるスクリプトはキャッシュされません。[スクリプト要件](#script-requirements)は、その制限内に留まる方法をカバーしています。
* **アイドルセッション**：数分間アクティビティがない場合、セッションの VM はファイルが保存された状態で一時停止され、一時停止された VM は後で回収される可能性があります。[環境変数の設定](#set-environment-variables)は、各ケースでセッションが何を取得するかについて説明し、[環境の有効期限切れ](https://code.claude.com/docs/ja/claude-code-on-the-web.md#environment-expired)は VM が回収されたセッションを再度開く方法をカバーしています。組織が[個人環境をオフにした](#turn-off-personal-environments)場合、個人環境内の一時停止された VM は再起動できません。

環境のセッションのコマンドタイムアウトを上げるには、[`BASH_DEFAULT_TIMEOUT_MS` と `BASH_MAX_TIMEOUT_MS`](https://code.claude.com/docs/ja/env-vars#variables)をその[環境変数](#set-environment-variables)に追加してください。どちらもミリ秒を取ります。例えば、`BASH_DEFAULT_TIMEOUT_MS=600000` は 10 分をデフォルトにします。

## セットアップスクリプト

セットアップスクリプトは、新しいクラウドセッションが開始されるときに実行される Bash スクリプトです。Claude Code が起動する前です。セットアップスクリプトを使用して、依存関係をインストールし、ツールを設定し、またはセッションが必要とするプリインストールされていないものをフェッチします。

スクリプトは Ubuntu 24.04 上で root として実行されるため、`apt install` およびほとんどの言語パッケージマネージャーが機能します。

### セットアップスクリプトを追加する

自分の環境にセットアップスクリプトを追加するには、スクリプトを入力または貼り付けるか、`setup.sh` などのテキストファイルを読み込みます。[環境を追加または編集](#configure-your-environment) して、**Setup script** 行を選択します。開いたボックスにスクリプトを入力するか、**Choose file** を選択して、ボックスの内容を最大 64 KB のファイルのテキストに置き換えます。その後、**Add environment** または **Save changes** を選択します。

この例は、プリインストールされていない [ShellCheck](https://www.shellcheck.net/) をインストールします。

```bash theme={null}
#!/bin/bash
apt update && apt install -y shellcheck
```

### スクリプト要件

セットアップスクリプトには、対応する 4 つの制約があります。

* **ゼロで終了**：スクリプトがゼロ以外で終了する場合、セッションは [開始に失敗](https://code.claude.com/docs/ja/web-quickstart.md#setup-script-failed) するか、スクリプトがインストールに失敗したものがない状態で開始されます。非重要なコマンドに `|| true` を追加して、一時的なインストール失敗によってスクリプトが失敗しないようにします。
* **5 分以内に完了**：スクリプトの総実行時間を約 5 分以内に保ち、[環境キャッシュ](#environment-caching) をビルドできるようにします。セットアップにそれより長くかかる場合、環境はキャッシュされません。独立したインストールを `&` と `wait` で並列実行し、その時間内に収まらない単一ダウンロードを [SessionStart フック](#setup-scripts-vs-sessionstart-hooks) に移動して、バックグラウンドで起動します。新しいセッションがセットアップ中に停止または失敗する場合は、[新しいセッションがセットアップ中にハングまたはタイムアウトする](https://code.claude.com/docs/ja/web-quickstart.md#new-sessions-hang-or-time-out-during-setup) を参照してください。
* **インストール用のネットワークアクセス**：パッケージインストールはレジストリに到達する必要があります。**Allow package managers** にチェックが入ったデフォルトの **Limited** レベルは、npm、PyPI、RubyGems、crates.io を含む [一般的なパッケージレジストリ](#default-allowed-domains) をカバーします。**None** ネットワークアクセスでは、[ネットワークシークレットを使用](#use-an-api-key-in-a-setup-script) しないレジストリからのインストールは失敗します。
* **環境の変数はまだ設定されていない**：スクリプトは、セッションが環境の [環境変数](#set-environment-variables) を設定する前に実行されます。スクリプトが必要とする値は、スクリプト自体で設定してください。API キーやトークンについては、まず [ネットワークシークレットを使用](#use-an-api-key-in-a-setup-script) できるかどうかを確認してください。

### セットアップスクリプトで API キーを使用する

セットアップスクリプトのコマンドが API キーやトークンを必要とする場合は、そのコマンドが呼び出すホストに対して [ネットワークシークレットを追加](#add-network-secrets) し、コマンドの前に `with-network-secrets` を付けます。`npm` や `curl` のようにコマンドが `HTTPS_PROXY` に従う場合、そのホストへの HTTPS リクエストにシークレットが付与されます。`registry.npmjs.org` など、一部のホストには [シークレットが付与されません](#requests-that-never-get-the-credential)。

> [!WARNING]
>
> コマンドと、それが起動するプログラム（パッケージのインストールスクリプトなど）は、環境のいずれのネットワークシークレットを使用しても、またセッションの [GitHub アクセス](#github-proxy) を使用しても、リクエストを送信できます。

このスクリプトは、`npm.example.com` 用に保存されたシークレットを使用して、企業独自のレジストリからツールをインストールします。`with-network-secrets` なしで開始するセッションもあるため、スクリプトはまずその有無を確認します。

```bash theme={null}
#!/bin/bash
if command -v with-network-secrets; then
  with-network-secrets npm install -g @example/cli --registry https://npm.example.com
fi
```

スクリプトがインストールをスキップした場合は、`with-network-secrets` を付けずにセッション内でインストールコマンドを試すよう Claude に依頼してください。

スクリプトに `with-network-secrets` が含まれている場合、新しいセッションでは [スクリプトが再度実行される](#environment-caching) ことがあるため、開始が遅くなる場合があります。

### 環境キャッシング

セットアップスクリプトは、環境でセッションを開始する最初の時間に実行されます。セットアップが [約 5 分以内](#script-requirements) に完了すると、Anthropic はファイルシステムをスナップショットし、そのスナップショットを後のセッションの開始点として再利用します。新しいセッションはディスク上に既に依存関係、ツール、Docker イメージを持ち、セットアップスクリプトステップをスキップします。これにより、スクリプトが大規模なツールチェーンをインストールしたりコンテナイメージをプルしたりする場合でも、スタートアップが高速に保たれます。セットアップが約 5 分以上かかる場合、環境はキャッシュされません。

> [!NOTE]
>
> スクリプトに [`with-network-secrets`](#use-an-api-key-in-a-setup-script) が含まれている場合、スクリプトは新しいセッションごとに再度実行されることがあります。

キャッシュはファイルシステムスナップショットであるため、セットアップスクリプトがディスクに書き込むものを保持し、実行中のみのものを失います。インストールするパッケージ、プルする Docker イメージ、書き込むファイルはすべて引き継がれます。スクリプトが開始したデータベース、`docker compose up` スタック、またはその他のバックグラウンドプロセスは引き継がれません。これらはセッションごとに Claude に依頼するか、[SessionStart フック](#setup-scripts-vs-sessionstart-hooks) で開始します。

セットアップスクリプトは、たとえば次のような場合に再度実行され、キャッシュを再ビルドします。

* 環境のセットアップスクリプトまたは許可されたネットワークホストを変更したとき
* 約 2 日後にキャッシュの有効期限が切れたとき

Anthropic ホスト環境では、セッションの VM が [アイドル後に復元](#set-environment-variables) されるときに、セットアップスクリプトは実行されません。スクリプトへの変更が既存のホスト型セッションに反映されるのは、その VM が [回収](https://code.claude.com/docs/ja/claude-code-on-the-web.md#environment-expired) されて再構築される場合のみです。変更をすぐに適用するには、セッションでコマンドを実行するか、新しいセッションを開始します。

キャッシングを有効にするか、スナップショットを自分で管理する必要はありません。

### セットアップスクリプト対 SessionStart フック

セットアップスクリプトを使用して VM 自体をプロビジョニングします。[プリインストール](#installed-tools) されていないツールチェーンと CLI ツール。[SessionStart フック](https://code.claude.com/docs/ja/hooks.md#sessionstart) をプロジェクトセットアップに使用します。クラウドとローカルで実行する必要があります。`npm install` などです。

セットアップスクリプトと SessionStart フックは、クラウドセッションが開始するときに固定順序で実行されます。テーブルは、設定場所、実行時期、実行場所を比較しています。

| | セットアップスクリプト | SessionStart フック |
| - | - | - |
| **設定場所** | [claude.ai/code](https://claude.ai/code) の環境ダイアログ、[共有環境](#organization-shared-environments) の **Cloud environments** 管理ページ | [設定ファイル](https://code.claude.com/docs/ja/settings.md#where-settings-live)（リポジトリの `.claude/settings.json` など）。[セットアップから引き継がれるもの](#what-carries-over-from-your-setup) を参照して、どのファイルがクラウドセッションに到達するかを確認してください |
| **実行時期** | Claude Code が起動する前に、[キャッシュされた環境](#environment-caching) が存在する場合はスキップ | Claude Code が起動した後、再開を含むすべてのセッションで |
| **実行場所** | クラウドセッションのみ | ローカルとクラウドセッション |

ユーザーレベルの `~/.claude/settings.json` にある SessionStart フックは、マシン上に留まります。各環境では次のフックが実行されます。

* **Anthropic ホスト環境**：Claude Code は組織の [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) からフックを実行します。[Claude Tag](https://claude.com/docs/claude-tag/overview) セッションなど、一部のセッションはこれらの設定を受け取りません。リポジトリのフックについては、[セットアップから引き継がれるもの](#what-carries-over-from-your-setup) を参照してください。
* **[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#permissions-and-tool-approval)**：Claude Code はオペレーターがランナーホストの `~/.claude/` からシードしたフックも実行し、ランナーイメージの管理設定ファイルのフック（そのファイルが [Claude Code が適用する管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources) のいずれかである場合）。

### SessionStart フックで依存関係をインストールする

[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories) のスレッド以外のクラウドセッションでのみ依存関係をインストールするには、SessionStart フックを実行場所をチェックするスクリプトと組み合わせます。

まず、SessionStart フックをリポジトリの `.claude/settings.json` に追加します。この設定は、セッションが開始または再開されるたびに Claude Code に `scripts/install_pkgs.sh` をリポジトリから実行するよう指示します。

```json theme={null}
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR\"/scripts/install_pkgs.sh"
          }
        ]
      }
    ]
  }
}
```

`matcher` はフックを `startup` および `resume` イベントに制限し、`$CLAUDE_PROJECT_DIR` はリポジトリルートに解決されるため、フックはセッションの作業ディレクトリに関係なくスクリプトを見つけます。

次に、`scripts/install_pkgs.sh` でスクリプトを作成します。クラウドの外では直ちに終了し、依存関係をインストールします。`package.json`、`package-lock.json`、およびスクリプト自体が前回のインストール成功以降変更されていない間は、`npm install` をスキップします。

```bash theme={null}
#!/bin/bash

if [ "$CLAUDE_CODE_REMOTE" != "true" ]; then
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR" || exit 1
hashes=node_modules/.install_pkgs.sha256

if ! sha256sum --check --status "$hashes" 2>/dev/null; then
  # 失敗したインストールが次回再実行されるよう、先に古いハッシュを削除する
  rm -f "$hashes"
  if npm install; then
    sha256sum scripts/install_pkgs.sh package.json package-lock.json > "$hashes" || rm -f "$hashes"
  fi
fi

# pip はすでに満たされている要件をスキップする
pip install -r requirements.txt
exit 0
```

`CLAUDE_CODE_REMOTE` チェックは、インストールをクラウドセッションにスコープするものです。セッション VM の環境は変数を `true` として持ち、ローカルでは決して `true` ではないため、ラップトップではスクリプトは何もインストールする前に終了します。

`npm install` が成功したことを確認するには、クラウドセッションを開始し、Claude に `node_modules/.install_pkgs.sha256` を表示するよう依頼します。このファイルには、3 つのファイルそれぞれのハッシュが記載されています。ファイルが存在しない場合は、Claude に `npm install` を実行してエラーを報告するよう依頼してください。

> [!NOTE]
>
> `npm install` がワークスペースの `package.json`、`.npmrc`、`postinstall` スクリプトの入力など、他のファイルを読み込む場合は、ハッシュを保存する `sha256sum` コマンドにそれらを追加してください。そうしないと、それらのファイルのいずれかが変更された後も古いパッケージが残ったままになります。

#### クラウドセッションの制限

SessionStart フックはクラウドでローカルと同じように動作しますが、これらの注意事項があります。

* **セッションごとに 1 つのリポジトリ**：Anthropic ホスト環境では、複数のリポジトリを持つセッションはどのリポジトリの `.claude/settings.json` からもフックをロードしないため、そこで定義した SessionStart フックは実行されません。これらのセッションの依存関係は、代わりに [セットアップスクリプト](#setup-scripts) でインストールしてください。セルフホスト環境については、[どのリポジトリの設定が適用されるか](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories) を参照してください。
* **プロジェクトのクラウドスレッドでは実行されない**：[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories) 内のクラウドスレッドは、リポジトリの数にかかわらず、リポジトリの `.claude/settings.json` からフックを実行しません。Anthropic ホスト環境では、スレッドの依存関係は [セットアップスクリプト](#setup-scripts) でインストールしてください。セルフホスト環境では、代わりに [ランナーホストの設定](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories) にあるフックを使用してください。
* **クラウドのみのスコープなし**：フックはローカルとクラウドセッションの両方で実行されます。ローカル実行をスキップするには、[依存関係インストールスクリプト](#install-dependencies-with-a-sessionstart-hook) のように `CLAUDE_CODE_REMOTE` 環境変数が `true` でない限り早期に終了します。
* **ネットワークアクセスが必要**：インストールコマンドはパッケージレジストリに到達する必要があります。環境が **None** ネットワークアクセスを使用する場合、これらのフックは失敗します。**Allow package managers** にチェックが入ったデフォルトの **Limited** レベルでは、[デフォルト許可リスト](#default-allowed-domains) が npm、PyPI、RubyGems、crates.io をカバーします。
* **プロキシ互換性**：Anthropic ホスト環境では、セッションの VM からの送信トラフィックは [セキュリティプロキシ](#security-proxy) を経由します。一部のパッケージマネージャーはこのプロキシで正しく機能しません。Bun は既知の例です。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#default-deny-egress) では、送信トラフィックは代わりに独自のネットワーク境界を通じて行きます。
* **スタートアップレイテンシを追加**：フックはセッションが開始または再開されるたびに実行されます。[環境キャッシング](#environment-caching) の恩恵を受けるセットアップスクリプトとは異なります。[依存関係インストールスクリプト](#install-dependencies-with-a-sessionstart-hook) のように、既に完了している作業をスキップすることで、インストールスクリプトを高速に保ちます。

ベースイメージをカスタマイズするには、セットアップスクリプトを使用して [提供されたイメージ](#installed-tools) の上にインストールするか、`docker compose` で Claude と一緒にコンテナとして独自のイメージを実行します。ベースイメージ全体を置き換えることはまだサポートされていません。

## デフォルト許可ドメイン

組織に統合 HIPAA 設定が適用されている場合、セッションが到達できるドメインについては[統合 HIPAA 設定でのネットワークアクセス](#network-access-with-the-unified-hipaa-configuration)を参照してください。

**Limited** ネットワークアクセスで **Allow package managers** チェックボックスがオンになっている場合（新しい環境ではオンになっています）、セッションは次のドメインに到達できます。

> [accordion] Anthropic サービス
>
> * api.anthropic.com
> * docs.claude.com
> * platform.claude.com
> * code.claude.com
> * claude.ai
> * claude.com
> * support.claude.com
> * anthropic.com
> * [www.anthropic.com](http://www.anthropic.com)

> [accordion] バージョン管理
>
> * github.com
> * [www.github.com](http://www.github.com)
> * api.github.com
> * npm.pkg.github.com
> * raw\.githubusercontent.com
> * pkg-npm.githubusercontent.com
> * objects.githubusercontent.com
> * release-assets.githubusercontent.com
> * codeload.github.com
> * avatars.githubusercontent.com
> * camo.githubusercontent.com
> * gist.github.com
> * gitlab.com
> * [www.gitlab.com](http://www.gitlab.com)
> * registry.gitlab.com
> * bitbucket.org
> * [www.bitbucket.org](http://www.bitbucket.org)
> * api.bitbucket.org

> [accordion] コンテナレジストリ
>
> * registry-1.docker.io
> * auth.docker.io
> * index.docker.io
> * hub.docker.com
> * [www.docker.com](http://www.docker.com)
> * production.cloudflare.docker.com
> * production.cloudfront.docker.com
> * download.docker.com
> * gcr.io
> * \*.gcr.io
> * ghcr.io
> * mcr.microsoft.com
> * \*.data.mcr.microsoft.com
> * public.ecr.aws

> [accordion] クラウドプラットフォーム
>
> * cloud.google.com
> * accounts.google.com
> * gcloud.google.com
> * \*.googleapis.com
> * storage.googleapis.com
> * compute.googleapis.com
> * container.googleapis.com
> * azure.com
> * portal.azure.com
> * microsoft.com
> * [www.microsoft.com](http://www.microsoft.com)
> * \*.microsoftonline.com
> * packages.microsoft.com
> * dotnet.microsoft.com
> * dot.net
> * visualstudio.com
> * dev.azure.com
> * \*.amazonaws.com
> * \*.api.aws
> * oracle.com
> * [www.oracle.com](http://www.oracle.com)
> * java.com
> * [www.java.com](http://www.java.com)
> * java.net
> * [www.java.net](http://www.java.net)
> * download.oracle.com
> * yum.oracle.com
> * \*.r2.cloudflarestorage.com

> [accordion] JavaScript と Node パッケージマネージャー
>
> * registry.npmjs.org
> * [www.npmjs.com](http://www.npmjs.com)
> * [www.npmjs.org](http://www.npmjs.org)
> * npmjs.com
> * npmjs.org
> * yarnpkg.com
> * registry.yarnpkg.com
> * jsr.io
> * npm.jsr.io

> [accordion] Python パッケージマネージャー
>
> * pypi.org
> * [www.pypi.org](http://www.pypi.org)
> * files.pythonhosted.org
> * pythonhosted.org
> * test.pypi.org
> * pypi.python.org
> * pypa.io
> * [www.pypa.io](http://www.pypa.io)

> [accordion] Ruby パッケージマネージャー
>
> * rubygems.org
> * [www.rubygems.org](http://www.rubygems.org)
> * api.rubygems.org
> * index.rubygems.org
> * ruby-lang.org
> * [www.ruby-lang.org](http://www.ruby-lang.org)
> * rubyforge.org
> * [www.rubyforge.org](http://www.rubyforge.org)
> * rubyonrails.org
> * [www.rubyonrails.org](http://www.rubyonrails.org)
> * rvm.io
> * get.rvm.io

> [accordion] Rust パッケージマネージャー
>
> * crates.io
> * [www.crates.io](http://www.crates.io)
> * index.crates.io
> * static.crates.io
> * rustup.rs
> * static.rust-lang.org
> * [www.rust-lang.org](http://www.rust-lang.org)

> [accordion] Go パッケージマネージャー
>
> * proxy.golang.org
> * sum.golang.org
> * index.golang.org
> * golang.org
> * [www.golang.org](http://www.golang.org)
> * goproxy.io
> * pkg.go.dev
>
> これらのホストが許可されているにもかかわらずモジュールの `go get` が失敗する場合は、[ダウンロードに失敗する Go モジュールを修正する](#fix-a-go-module-that-fails-to-download)を参照してください。

> [accordion] JVM パッケージマネージャー
>
> * maven.org
> * repo.maven.org
> * central.maven.org
> * repo1.maven.org
> * repo.maven.apache.org
> * maven.google.com
> * jcenter.bintray.com
> * gradle.org
> * [www.gradle.org](http://www.gradle.org)
> * services.gradle.org
> * plugins.gradle.org
> * plugins-artifacts.gradle.org
> * kotlinlang.org
> * [www.kotlinlang.org](http://www.kotlinlang.org)
> * spring.io
> * repo.spring.io

> [accordion] その他のパッケージマネージャー
>
> * packagist.org（PHP Composer）
> * [www.packagist.org](http://www.packagist.org)
> * repo.packagist.org
> * nuget.org（.NET NuGet）
> * [www.nuget.org](http://www.nuget.org)
> * api.nuget.org
> * pub.dev（Dart/Flutter）
> * api.pub.dev
> * hex.pm（Elixir/Erlang）
> * [www.hex.pm](http://www.hex.pm)
> * cpan.org（Perl CPAN）
> * [www.cpan.org](http://www.cpan.org)
> * metacpan.org
> * [www.metacpan.org](http://www.metacpan.org)
> * api.metacpan.org
> * cocoapods.org（iOS/macOS）
> * [www.cocoapods.org](http://www.cocoapods.org)
> * cdn.cocoapods.org
> * haskell.org
> * [www.haskell.org](http://www.haskell.org)
> * hackage.haskell.org
> * swift.org
> * [www.swift.org](http://www.swift.org)

> [accordion] Linux ディストリビューション
>
> * archive.ubuntu.com
> * security.ubuntu.com
> * ubuntu.com
> * [www.ubuntu.com](http://www.ubuntu.com)
> * \*.ubuntu.com
> * ppa.launchpad.net
> * launchpad.net
> * [www.launchpad.net](http://www.launchpad.net)
> * \*.nixos.org

> [accordion] 開発ツールとプラットフォーム
>
> * dl.k8s.io（Kubernetes）
> * pkgs.k8s.io
> * k8s.io
> * [www.k8s.io](http://www.k8s.io)
> * releases.hashicorp.com（HashiCorp）
> * apt.releases.hashicorp.com
> * rpm.releases.hashicorp.com
> * archive.releases.hashicorp.com
> * hashicorp.com
> * [www.hashicorp.com](http://www.hashicorp.com)
> * repo.anaconda.com（Anaconda/Conda）
> * conda.anaconda.org
> * anaconda.org
> * [www.anaconda.com](http://www.anaconda.com)
> * anaconda.com
> * continuum.io
> * apache.org（Apache）
> * [www.apache.org](http://www.apache.org)
> * archive.apache.org
> * downloads.apache.org
> * eclipse.org（Eclipse）
> * [www.eclipse.org](http://www.eclipse.org)
> * download.eclipse.org
> * nodejs.org（Node.js）
> * [www.nodejs.org](http://www.nodejs.org)
> * developer.apple.com
> * developer.android.com
> * pkg.stainless.com
> * binaries.prisma.sh

> [accordion] クラウドサービスと監視
>
> * http-intake.logs.datadoghq.com
> * \*.datadoghq.com
> * \*.datadoghq.eu
> * api.honeycomb.io

> [accordion] コンテンツ配信とミラー
>
> * sourceforge.net
> * \*.sourceforge.net
> * packagecloud.io
> * \*.packagecloud.io
> * fonts.googleapis.com
> * fonts.gstatic.com

> [accordion] スキーマと設定
>
> * json-schema.org
> * [www.json-schema.org](http://www.json-schema.org)
> * json.schemastore.org
> * [www.schemastore.org](http://www.schemastore.org)

> [accordion] Model Context Protocol
>
> * \*.modelcontextprotocol.io

## 関連リソース

* [クラウドセッションのリファレンス](https://code.claude.com/docs/ja/claude-code-on-the-web.md)：クラウドセッションを開始、管理、共有します
* [クラウドセッションのクイックスタート](https://code.claude.com/docs/ja/web-quickstart.md)：GitHub を接続して最初のクラウドセッションを開始します
* [Claude Tag](https://claude.com/docs/claude-tag/overview)：Claude が Slack から開始するセッションは同じ環境で実行されます
* [クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)：スケジュール実行は同じ環境とネットワークアクセスレベルを使用します
* [Remote Control](https://code.claude.com/docs/ja/remote-control.md)：代わりに独自のマシンのネットワークとファイルでセッションを実行します
* [自己ホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)：組織独自のインフラストラクチャでクラウドセッションを実行します
* [SessionStart フック](https://code.claude.com/docs/ja/hooks.md#sessionstart)：ローカルとクラウドセッションで実行されるリポジトリコミットセットアップ
* [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)：管理コンソールから配信される組織ポリシー
