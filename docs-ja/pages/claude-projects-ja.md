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

# Claude がプロジェクトで進行中の作業を調整する

> 関連する作業のストリームを 1 つの会話で Claude に提供し、リポジトリ、指示、メモリを共有する並列クラウドセッションを調整させます。

> [!NOTE]
>
> Projects は Pro、Max、Ultra、Team、Enterprise プランでパブリックベータとして提供されています。[claude.ai/code](https://claude.ai/code) のサイドバー、または[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)の Code タブで **Projects** 項目を探してください。そこに表示されない場合は、**More** メニューまたは **Your library** のタブを確認してください。
>
> * **Pro、Max、Ultra**: **Projects** 項目が表示されない場合、Anthropic がアカウントで Projects をオンにしていない可能性があります。
> * **Team および Enterprise**: **Projects** 項目が表示されない場合は、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) に [Projects をオンにする](#turn-projects-on-for-your-organization)よう依頼してください。「Project coordinator is off for your organization」または「Projects aren't available to you right now」と表示される場合も同様です。カスタムロールを使用している場合は、[ロールに必要な権限](#give-custom-roles-access-to-projects)を確認するよう Owner に依頼してください。
> * **Enterprise の Standard シートおよび Chat シート**: [claude.ai](https://claude.ai) のサイドバーで **Projects** を選択してください。このシートには Claude Code が含まれていないため、Code タブは利用できません。
>
> Projects を使わずに作業を並列で実行するには、[エージェントを並列で実行する](https://code.claude.com/docs/ja/agents.md)を参照してください。

プロジェクトは、Claude が関連する作業のストリームを調整する 1 つの進行中の会話です。実行する必要があることを Claude に伝えると、各タスクのスレッドを開始します。

スレッドは並列で実行され、スマートフォンから状況を確認したり方向を指示したりできます。各スレッドは、Claude に[自分のコンピューターで実行](#run-a-thread-on-your-own-computer)させない限り、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)として実行されます。クラウドスレッドは、ノートパソコンを閉じた後も実行を続けます。

## プロジェクトでできること

プロジェクトで実行したい作業がすでに決まっている場合は、[プロジェクトを作成する](#create-a-project)に直接進んでください。

プロジェクトを使うと、作業が発生するたびに Claude に送り、後で結果を確認できます。

* **作業を 1 か所に送る**：バグレポート、スタックトレース、タスクのリストなどが発生したら、いつでもプロジェクトの会話に貼り付けます。Claude は作業ごとにスレッドを開始するか、その領域ですでに作業しているスレッドに引き渡し、簡単な質問にはその場で回答します。
* **コンテキストを 1 回設定する**: すべての新しいスレッドはプロジェクトの指示で開始されるため、対象ブランチなどの 1 回述べたルールがすべてのスレッドに到達します。
* **その場を離れ、戻ってきたら作業が完了している**：[Overview ペイン](#see-what-needs-you-in-overview)には、完了したスレッド、レビューの準備ができたプルリクエスト、ユーザーの回答を待っているスレッドが表示されます。

[クラシックプロジェクト](#classic-projects)は、claude.ai のチャットと Cowork における以前の種類のプロジェクトです。会話や参照ファイルをまとめることはできますが、スレッドはありません。

## プロジェクトを使用する場合

プロジェクトは、作業に 1 つのセッションを超えて続く目標があり、タスクを生成し続ける場合に作成する価値があります。これらの種類の作業はプロジェクトに適しています。

* **多くのリポジトリにまたがる 1 つの目標**: 「すべてのサービスを新しい lint 設定に対応させる」。Claude はリポジトリごとに 1 つのスレッドを実行でき、各スレッドは独自のプルリクエストを持ち、[Overview ペイン](#see-what-needs-you-in-overview) にはどのスレッドがレビュー準備ができているかが表示されます。
* **継続的に供給する領域**: 1 つのサービスのバグ、スタックトレース、レビューリクエストが到達するたびに会話に貼り付けられます。1 つの修正後に Claude に覚えておくよう指示した落とし穴は、次のために [プロジェクトメモリ](#give-a-project-standing-context) に含まれます。
* **セッションより大きいビルドまたはマイグレーション**: 「`docs/spec.md` が説明していることをビルドする」または「アプリを非推奨の ORM から移動する」。作業は各部分を取得するスレッドに分割され、Claude に早期に覚えておくよう求めた決定は後のクラウドスレッドに到達し、ビルド中に見つかった仕様の変更とバグが同じ会話に入ります。
* **コードではない作業**: 「これらのチケットで最も一般的な 10 の統合ミスを見つける」など、新しい質問で何度も戻ってくる契約フォルダまたはサポートチケットエクスポート。リポジトリを追加する代わりにドキュメントをアップロードし、スレッドはプロジェクトの [**Context** タブ](#see-what-needs-you-in-overview) にファイルとして各レポートを配信します。

これらのいずれの場合も、タスクのバッチを送信し、確認を求めずに開始するよう Claude に指示して、その場を離れることができます。戻ったときには、対応が必要なスレッドを [**Waiting on you**](#see-what-needs-you-in-overview) の下で見つけられます。また、作業の一部を [クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md) としてスケジュールに入れるよう Claude に求めることもできます。これらのいずれかが状況に当てはまる場合は、[プロジェクトを作成してください](#create-a-project)。

### 別のものがより適切な場合

プロジェクトはまだ一部のタスクのみがマシンを必要とする場合に適しています。Cloud スレッドは GitHub リポジトリおよびプロジェクトにアップロードしたファイル、フォルダ、Google Drive フォルダで機能し、マシンを必要とする場合があるタスクについては、Claude に [そのタスクのスレッドをコンピュータで実行](#run-a-thread-on-your-own-computer) するよう求めることができます。これらの場合は別のものがより適切です。

* **セッションに収まる 1 つのタスク**: 「不安定なログインテストを修正する」。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) を自分で開始します。
* **すべてのタスクがマシンを必要とする作業**: ローカルデータベース、デバイスエミュレータ、または VPN の背後にある API。ローカルセッションを使用するか、[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md) を使用して複数を同時に実行します。作業がローカルファイルのみを必要とする場合は、代わりにプロジェクトにアップロードしてください。
* **スケジュールで繰り返される 1 つのタスク、その周りに会話がない**: 「毎週月曜日に依存関係レポートを投稿する」。[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md) を単独で作成します。
* **複数の人が Claude に作業を与え、Slack チャネルで一緒に操舵する**: [Claude Tag](https://claude.com/docs/claude-tag/overview) を参照してください。

プロジェクトは単一のセッションよりも速くプランを消費します。[使用量とコスト](#usage-and-cost) はプランに何が影響するか、およびそれを低く保つ方法をカバーしています。

## プロジェクトの構成方法

プロジェクトは Claude との 1 つの調整会話と、それが作業を行うために開始するスレッドです。これらはその部分です。

* **プロジェクトの会話**: Claude が Project コーディネーターとして機能する、1 つの長時間実行セッションです。この役割において、Claude は送信された内容を受け取り、何をスレッドにするかを決定し、開始したすべてのスレッドを追跡します。Claude が確認するのはスレッドから報告される内容であり、スレッドが実行するすべてのステップではありません。
* **スレッド**: ワーカー。各スレッドは独自のコンテキストウィンドウを持つ個別のセッションで、1 つの作業を実行し、完了時に会話に報告します。クラウドスレッドは独自のブランチで作業し、作業上必要な場合はプルリクエストを開きます。
* **クラウドスレッドが開始時に持つもの**:
  * プロジェクトのリポジトリとファイル、およびその [指示とメモリ](#give-a-project-standing-context)
  * [プロジェクトの各リポジトリ](#what-threads-pick-up-from-your-repositories) にある `CLAUDE.md`。ただし、リポジトリの `.mcp.json` のサーバーや、`.claude/settings.json` のフック、権限ルール、`env` は含まれません
  * claude.ai アカウントの [コネクタ](#get-skills-plugins-connectors-and-tools-into-threads) のうち、スレッドの環境の [ネットワークアクセス](https://code.claude.com/docs/ja/cloud-environments.md#network-access) で許可されているもの
  * ネットワークアクセス、環境変数、ネットワークシークレット、インストール済みツールを設定する [クラウド環境](#choose-an-environment-for-threads)
* **Overview ペイン**: [すべてのスレッドを一度に確認](#see-what-needs-you-in-overview) でき、どのスレッドがユーザーの対応を必要としているかを確認できる場所。

クラウドスレッドは、ユーザー自身のマシン上の Claude Code の設定を一切引き継ぎません。不足するものをスレッドに与える方法については、[スキル、プラグイン、コネクタ、ツールをスレッドで使えるようにする](#get-skills-plugins-connectors-and-tools-into-threads)を参照してください。

以下は、ユーザーから会話を経て作業を行うスレッドに至るまで、これらの部分がどのようにつながり、Overview がその状態をどのように追跡するかを示したものです。

![プロジェクトの図。プロジェクト会話に書き込み、Claude が回答するか、スレッドを開始します。各クラウドスレッドは独自のブランチとプルリクエストで作業します。Overview ペインはスレッドを状態別にリストします。例えば、レビュー準備完了、あなたを待機中、作業中など。](https://mintcdn.com/claude-code/e8CLbxM17eD7cAiv/images/claude-projects-overview.svg?fit=max\&auto=format\&n=e8CLbxM17eD7cAiv\&q=85\&s=dbf446f69f0bbdb9961d21af207cb93b)

## プロジェクトを作成する

プロジェクトは [claude.ai/code](https://claude.ai/code)、デスクトップアプリの Code タブ、または [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) と [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude) 向けの Claude モバイルアプリで作成および使用します。ブラウザとデスクトップアプリでは、次の方法でプロジェクトを開始できます。

* **ゼロから開始**：Claude に実行させたい作業の流れが決まっている場合は、**New project** ダイアログを開いて名前を付けます。[ゼロからプロジェクトを開始する](#start-a-new-project-from-scratch)でダイアログの手順を説明しています。
* **すでに作業を行っているクラウドセッションから作成する**：[セッションの作業をプロジェクトに取り込みます](#start-from-an-existing-cloud-session)。

まず[前提条件を確認](#check-the-prerequisites)してください。

### 前提条件

プロジェクトを作成する前に、プランと GitHub のセットアップ、および作業が到達する必要があるものを確認してください。

* **プラン**：Pro、Max、Ultra、または Team プランを利用しているか、**Lite** 以外の Enterprise シートを持っている必要があります。そのうえで、**New project** または **New** ボタンが表示されることを確認します。
  * **Pro、Max、Ultra**：ブラウザで [claude.ai/code/projects/browse](https://claude.ai/code/projects/browse) を開き、ボタンを探します。「Page not found」と表示される場合は、Anthropic がアカウントで Projects をオンにしていない可能性があります。
  * **Team と Enterprise**：[組織で Projects がオンになっている必要があります](#turn-projects-on-for-your-organization)。claude.ai のチャットまたは Cowork の **Projects** ページに **New project** ボタンがあっても、Projects がオンになっている証拠にはなりません。このボタンは[クラシックプロジェクト](#classic-projects)も作成するためです。確認するには、ブラウザで [claude.ai/code/projects/browse](https://claude.ai/code/projects/browse) を開いてください。このページは Enterprise の **Standard** シートと **Chat** シートでも開きます。そこに **New project** ボタンが表示されない場合は、Owner に問い合わせてください。
* **GitHub（プロジェクトでコードを扱う場合）**：コードが GitHub Enterprise Server、GitLab、Bitbucket ではなく github.com 上にある必要があります。接続した GitHub アカウントがリポジトリへのプッシュ権限を持ち、そのリポジトリに Claude GitHub App がインストールされている必要があります。手順については、[GitHub アクセスを設定する](#set-up-github-access)を参照してください。
* **ネットワークアクセス、シークレット、ツール**：クラウドスレッドの場合、これらはプロジェクトの [クラウド環境](#choose-an-environment-for-threads)から取得されます。デフォルト環境は既に [一般的なパッケージレジストリ](https://code.claude.com/docs/ja/cloud-environments.md#default-allowed-domains)に到達しているため、作業が他のドメイン、シークレット、またはプリインストールされていないツールを必要とする場合のみ確認してください。作業が MCP サーバーを必要とする場合は、[claude.ai connectors](https://claude.ai/customize/connectors)で接続済みとして表示されていることを確認してください。

### ゼロからプロジェクトを開始する

ゼロからプロジェクトを開始するとは、**New project** ダイアログを開き、作業の流れに名前を付け、オプションでゴールと作業対象のリポジトリおよびファイルを指定することを意味します。

**1. Projects を開く**

ブラウザで [claude.ai/code/projects/browse](https://claude.ai/code/projects/browse) にアクセスします。デスクトップアプリの Code タブでは、左サイドバー、その **More** メニュー、または **Your library** のタブで **Projects** を選択します。

そのページで **New project** または **New** を選択します。

**2. New project ダイアログに入力する**

プロジェクトの範囲は、継続的に追加していく 1 つの作業の流れに絞ります。たとえば、1 つの API をレイテンシ目標内に保つために必要なすべての作業などです。その他の例については、[プロジェクトを使用する場面](#when-to-use-a-project)を参照してください。続いて、ダイアログの各フィールドに入力します。

* **Name**：**Projects** リストでのプロジェクトの表示名です。
* **What do you want to work on?**（任意）：プロジェクトの目標となる 1 行です。たとえば「Hold p95 API latency under 200 ms」などです。会話内の Claude はこの目標に向けて作業します。目標は後から **Project settings > Memory** で追加できます。
* **Context**（任意）：このプロジェクトで扱う GitHub リポジトリと、スレッドが読み取るべきファイル、フォルダ、または Google Drive フォルダです。それぞれ **+** をクリックして追加します。作業で触れる可能性のあるすべてのリポジトリではなく、ほとんどのタスクで必要なリポジトリを追加してください。選び方については[追加するリポジトリを決める](#decide-which-repositories-to-add)を参照してください。リポジトリは後から **Project settings > Environment** で追加できます。
* **Project coordinator**：このトグルが表示される場合は、オンのままにしてください。オフにすると、[クラシックプロジェクト](#classic-projects)が作成されます。

スレッドがどのように機能すべきかについての常設ルールは [プロジェクト指示](#give-a-project-standing-context)に記載します。プロジェクト指示はプロジェクトの作成後に設定します。

**3. プロジェクトを作成する**

**Create project** をクリックします。プロジェクトの会話が開き、下部にメッセージボックスが表示されます。ここで Claude に作業を説明します。

最初のプロジェクトでは、最初にメッセージを送信しない限り、プロジェクトが作成されるとすぐに Claude が独自のターンを実行します。そのターンはプランを使用します。その中で Claude は以下を実行する可能性があります。

* プロジェクトに読み取り可能なリポジトリがある場合、リポジトリを調査して次のステップを提案するスレッドを 1 つ開始する。
* **Setup recommendations** を投稿する：追加するリポジトリと作成するスケジュールタスクです。推奨される各リポジトリとスケジュールタスクは、デフォルトでオンになっています。不要なものをオフにしてから **Update setup** をクリックして残りを追加するか、推奨事項を無視して自分で作業を記述してください。

プロジェクトがサイドバーに表示され、その会話が開いています。[最初のバッチ](#your-first-batch)では、作業を送信する前に何をセットアップするかについて説明しています。

### 既存のセッションから開始する

Team プランと Enterprise プランでは、セッションのサイドバーメニューに **Continue in project** オプションは表示されません。Team プランでは、クラウドセッションに対して代わりに [**Move to project**](#move-into-a-project) を使用してください。Enterprise プランでは、[セッションの作業を自分でプロジェクトに取り込んで](#bring-work-into-a-project-yourself)ください。

セッションの作業をプロジェクトに取り込むには、セッションのサイドバーメニューまたはその **Move** サブメニューで **Continue in project** または **Move to project** オプションを探します。クラウドセッションに **Move to project** オプションが表示される場合は、[セッションをプロジェクトに移動](#move-into-a-project)してください。

自分で開始したセッションに **Continue in project** オプションが表示される場合は、それを選択し、サブメニューから選択します。

* **Continue as new project** を選択すると、セッションから新しいプロジェクトを作成します。プロジェクトが開き、Claude がセッションを読み取って、確認用の **Setup recommendations** をプロジェクトの会話に投稿します。元のセッションはセッションリストに残ります。ターンの途中だった場合は実行を続けるため、両方が同時に作業するのを望まない場合は自分で停止してください。
* 既存のプロジェクトのいずれかを選択すると、セッションの作業をそのプロジェクトに持ち込みます。そのプロジェクトが開き、ユーザーに代わって送信されたメッセージが、セッションを読み取って中断したところから再開するよう Claude に求めます。元のセッションはセッションリストに変更されずに残ります。

自分のマシン上のセッションも、[Remote Control](https://code.claude.com/docs/ja/remote-control.md#start-a-remote-control-session) で接続すると、claude.ai/code で同じサイドバーメニューが使えるようになります。アカウントで [**Require trusted devices**](https://code.claude.com/docs/ja/remote-control.md#trusted-devices) 設定がオンの間に接続したセッションについては、Claude はプロジェクトからそのトランスクリプトを読み取れません。この設定がオフの場合は、次の手順を実行します。

1. セッションがまだ接続されていない場合は、そのセッションで `/remote-control` を実行します。この設定がオンの間に接続した場合は、まず切断してから再接続してください。
2. ブラウザで [claude.ai/code](https://claude.ai/code) のサイドバーにあるセッションの行を見つけ、そのメニューを開いて、**Move > Continue in project** サブメニューから選択します。

#### セッションの作業を自分でプロジェクトに取り込む

セッションに **Continue in project** または **Move to project** オプションが表示されない場合は、[プロジェクトをゼロから開始する](#start-a-new-project-from-scratch)か、既存のプロジェクトを開きます。そのうえで、プロジェクトの会話でセッションの作業内容を説明するか、セッションのブランチをプッシュしてそのリポジトリをプロジェクトに追加し、Claude にブランチ名を伝えます。

自分のマシン上のセッションについても、**Move to project** オプションが表示されず、次のいずれかに該当する場合は同じ操作を行ってください。

* アカウントで [**Require trusted devices**](https://code.claude.com/docs/ja/remote-control.md#trusted-devices) 設定がオンになっている。
* Remote Control を使用していない。

### チャットまたはクラウドセッションをプロジェクトに移動する

claude.ai のチャットまたはクラウドセッションをプロジェクトに移動できます。移動したものは、プロジェクト内でスレッドとして続行されます。チャットまたはセッションのメニューを開き、**Move to project** を選択してプロジェクトを選び、確認を求められた場合は確定します。**Move to project** は、Projects を利用できる場合、Pro、Max、Ultra、Team プランで使用できます。Enterprise プランでは使用できません。

クラウドセッションのサイドバーメニューに **Move to project** オプションが表示されない場合は、**Move** サブメニューを確認してください。セッションを新しいプロジェクトに移動するには、**Move to project** を選択し、プロジェクトの名前を入力して **Create** を選択し、確定します。

#### 移動したチャットまたはセッションを見つける・削除する

新しいスレッドはコピーから開始され、元のものはアーカイブされます。

* **チャット**：スレッドにはチャットのメッセージとファイルが含まれます。元のチャットはチャットリストの **Archived** にあり、削除はできますが、アーカイブ解除はできません。
* **クラウドセッション**：スレッドにはセッションのメッセージと添付したファイルが含まれますが、Claude が作成したファイルは含まれません。元のセッションは[アーカイブされたセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md#find-an-archived-session)にあり、削除またはアーカイブ解除ができます。

> [!WARNING]
>
> アーカイブされた元のものは、移動から早くとも 14 日後に自動的に削除され、スレッドはプロジェクトに残ります。移動ダイアログで 14 日間に関する通知を初めて目にする前に移動したものなど、自動的に削除されない元のものもあります。
>
> チャットについては、14 日後の削除を止めることはできません。クラウドセッションを保持するには、移動から 14 日以内に元のセッションのアーカイブを解除してください。

プロジェクトを削除するか、スレッドのメニューで **Delete** を選択すると、アーカイブされたチャットまたはクラウドセッションも通常は削除されます。まだアーカイブに残っている場合は、そこで削除してください。元のものだけを削除した場合、スレッドとそのファイルはプロジェクトに残ります。

スレッドを削除しても、プロジェクトの会話と他のスレッドは、Claude がすでにそのスレッドから読み取った内容を保持します。

#### デスクトップアプリからローカルセッションを移動する

ローカルセッションをスレッドとしてプロジェクトに移動するには、デスクトップアプリでセッションのメニューを使用します。セッションに worktree がある場合は、まず[セッションがアーカイブされたときにコミットされていない変更を保持する](https://code.claude.com/docs/ja/desktop.md#keep-uncommitted-changes-when-a-session-is-archived)を参照してください。そのうえでメニューを開き、メニュー内または **Move** サブメニュー内に **Move to project** オプションが表示される場合は、それを選択します。

ローカルセッションを移動すると、アプリはその一部をコピーし、元のセッションをアーカイブします。

* **移動されるもの**：貼り付けた内容を含むユーザーのメッセージ、Claude の返信、およびセッションのタイトル、フォルダパス、リモートホスト、ツール名などの詳細。添付したファイルも移動できますが、セッションのフォルダ内のコードファイルとテキストファイルは除きます。また、アプリはメニューを開いたときとセッションを移動したときに、リポジトリのアドレスとリモートホスト名（ある場合）を Anthropic に送信します。
* **移動されないもの**：ツールの出力と、フォルダ内のコードファイルおよびテキストファイル。コードを持ち込むには、セッションを移動する前に[ブランチをプッシュしてリポジトリを追加](#bring-work-into-a-project-yourself)してください。移動後、Claude にブランチ名を伝えます。
* **元のセッション**：アプリはこれをアーカイブしますが、一部を移動できなかった場合は開いたままにすることがあります。スレッドやプロジェクトを削除しても、元のセッションは削除されません。

### GitHub アクセスをセットアップする

ほとんどの GitHub セットアップはプロジェクトごとではなく、1 回だけ行われます。GitHub アカウントを Claude に 1 回接続し、Claude GitHub App はリポジトリごとに 1 回、またはすべてのリポジトリを付与する場合は GitHub 組織全体に 1 回インストールされます。Claude GitHub App がまだカバーしていないリポジトリを追加する場合、または SSO を強制する GitHub 組織内のリポジトリを追加する場合は、これらの手順に戻ります。

**1. GitHub アカウントを接続する**

以前に claude.ai/code を使用していない場合、最初のアクセスで GitHub の接続を案内します。[GitHub を接続する](https://code.claude.com/docs/ja/web-quickstart.md#connect-github)を参照してください。それ以外の場合は、[GitHub 認証オプション](https://code.claude.com/docs/ja/claude-code-on-the-web.md#github-authentication-options)のいずれかを使用します。

**2. Claude GitHub App をプロジェクトのリポジトリにインストールする**

[Claude GitHub App](https://github.com/apps/claude) をインストールし、プロジェクトが使用するリポジトリを付与します。GitHub 組織が所有するリポジトリでは、組織の所有者のみがインストールを完了できます。所有者でない場合、GitHub は所有者にインストールリクエストを送信し、所有者が承認するまでプロジェクトはそのリポジトリを使用できません。

**3. SSO を強制する組織の SSO を認可する**

GitHub 組織が SAML SSO を強制する場合、GitHub を再接続し、その組織の Claude アプリを認可します。これを行うまで、その組織のプライベートリポジトリは **New project** ダイアログまたは **Project settings > Environment** に表示されません。

これらのステップのいずれかが不完全な場合、**New project** ダイアログとプロジェクトページは不足しているステップを示し、それを完了する場所へのリンクを提供します。そこでステップを完了してから、ダイアログが提供する場合は **Check again** をクリックします。その後もリポジトリがリストに表示されない場合は、GitHub で Claude GitHub App のインストール（個人アカウントの場合は [github.com/settings/installations](https://github.com/settings/installations)）を開き、**Repository access** の下にリポジトリがリストされていることを確認します。スレッドまたはプロジェクトがアクセスがまだ間違っている場合に報告するエラーメッセージについては、[リポジトリアクセスエラー](#repository-access-errors)を参照してください。

## プロジェクトで作業する

プロジェクト会話を通じて Claude に作業を与えます。一度に 1 つのタスク、または複数のタスクを同時に、さらに更新や思いついたことを送信します。Claude は各メッセージをルーティングし、スレッドが作業を実行して報告します。

### 最初のバッチ

新しいプロジェクトに作業バッチを送信する前に、最初のスレッドが希望する方法で戻ってくるようにセットアップします。

1. [プロジェクト指示を書く](#write-project-instructions)：すべてのスレッドが開始する簡潔な指示。対象とするブランチ、スレッドが作業をチェックする方法、あなたの承認が必要なものなどが含まれます。
2. 実際の作業の小さな部分を 1 つ送信するか、Claude が提案したスレッドの 1 つを開始し、スレッドが完了したときにスレッドを開いて、どのように報告し、ブランチで何を実行したかを確認します。間違った仮定をしたか、必要なものに到達できなかった場合は、[スレッドが尋ねる代わりに推測または停止した](#threads-guessed-or-stalled-instead-of-asking)で修正する場所をカバーしています。
3. **Project settings > General** の **Threads** 設定で、新しいスレッドのモデルと effort を確認します。1 つのタスクやスレッドで別のモデルを使うには、[モデルを選択し、コンテキストは Claude に管理させる](#choose-models-and-let-claude-manage-context)を参照してください。
4. Claude に[スレッドを開始する前に提案し、一度に数個実行する](#tune-how-claude-runs-a-project)ことを求め、数個のスレッドが希望する方法で戻ってきたら、それらの制限を削除します。

### 作業を送信して結果を読む

Claude は会話で送信する各メッセージがどこに行くかを決定します。

* 簡単な質問は通常、会話で答えが得られます。
* 新しい作業は新しいスレッドまたはその領域で既に作業しているスレッドに送られ、Claude はどちらかを教えてくれます。新しい各スレッドは会話に表示され、クリックするとスレッドが開きます。
* 1 つのメッセージ内の複数の関連のないタスクは、別々のスレッドになります。

Claude がメッセージを希望と異なる方法でルーティングした場合は、そう言ってください。[Claude がプロジェクトを実行する方法を調整する](#tune-how-claude-runs-a-project)は、既存のスレッドをフォローアップに再利用するか、代わりにその場で回答するなど、Claude に伝えることができることをリストしています。

スレッドの完全な結果はスレッドに残るため、スレッドを開いて読んでください。スレッドが生成したファイルは、プロジェクトの [**Context** タブ](#see-what-needs-you-in-overview)にもあります。

時々 Claude はスレッドを開始する代わりに提案し、**Suggested threads** リストに表示されます。提案の矢印をクリックしてそのスレッドを開始します。複数がリストされている場合、リストの下のボタンはすべてを開始します。

### スレッドのプルリクエストをレビューする

クラウドスレッドがコードを変更する場合、別途指示しない限り、これが実行されます。

* **ブランチ**：リポジトリのデフォルトブランチから開始された新しいブランチで作業します。
* **プルリクエスト**：あなたが要求したときに開き、バグ修正または別の具体的な変更のために自動的に開くことができます。
* **開いた後**：[自動修正](https://code.claude.com/docs/ja/claude-code-on-the-web.md#auto-fix-pull-requests)をオンにしてプルリクエストを監視します。他のクラウドセッションで自動修正がオンかどうかに関わらず。CI が失敗したときに修正をプッシュし、レビューコメントに対処し、チェックが成功してプルリクエストの準備ができたときにスレッドで返信します。

スレッドがプルリクエストを開く時期を変更するには、たとえば要求したときのみ、またはどのブランチから開始するかを変更するには、タスクまたは[プロジェクト指示](#write-project-instructions)で言ってください。

### Overview で対応が必要なものを確認する

会話の横の Overview ペインは、プロジェクトのスレッドを追跡します。新しいプロジェクトを初めて開いたときは既に開いています。閉じた後に再度開くには、プロジェクトの右上にあるサイドパネルボタンをクリックします。ペインが閉じている間、スレッドが対応を待っているときは、このボタンにドットが表示されます。

デスクトップアプリでは、Claude が会話に投稿したとき、スレッドがエラーに達したとき、またはスレッドが入力を必要とするときに、デフォルトで通知が表示されます。プロジェクトを表示している間は通知は表示されません。スレッドがターンを完了するたびにも通知を受け取るには、またはプロジェクトの通知をオフにするには、プロジェクトのサイドバーメニューで **Notifications** を選択します。ブラウザでは、そのサイドパネルボタンのドットを確認してください。

ペインの **Threads** タブはスレッドを状態でグループ化します。

| グループ | 含まれるもの |
| :- | :- |
| **Ready for review** | プルリクエストが開いており、レビューを待っているスレッド |
| **Waiting on you** | あなたの返信または承認が必要、または失敗したスレッド |
| **Working** | まだ実行中のスレッド |
| **Landing** | プルリクエストがマージのキューに入っているスレッド、または承認済みで自動マージがオンのスレッド |
| **Idle** | 完了し、何も待っていないスレッド |
| **Resolved** | 完了としてマークされたスレッド。スレッドのメニューからあなたが、プルリクエストのマージなど最後のステップをあなたが実行した後に Claude が、または活動がない 1 週間後に自動的に。同じメニューから 1 つを再度開くことができます |

プロジェクトのファイルとスケジュールタスクをペインで開きます。

* **Context**：追加したファイルとフォルダ、およびスレッドが生成したファイル。**Threads** の横の **Context** タブをクリックします。
* **Scheduled tasks**：このプロジェクトから Claude が設定した[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)。タブの後ろにある **+** から選択します。

### コントロールが必要なときにスレッドを開く

会話でスレッドをクリックするか、**Threads** タブでその行をクリックすると、Overview ペインでスレッドが開きます。そこから以下を実行できます。

* Claude のメッセージを読み、スレッドが現在何に取り組んでいるかを確認します。
* スレッド独自のメッセージボックスに書き込んでタスクを操舵します。そこのメッセージはそのスレッドに直接送られ、プロジェクト会話でのフォローアップは Claude がフォローアップをそのスレッドと一致させるときにのみそれに到達します。
* スレッドが待機している権限プロンプトに答えます。
* **Stop** でスレッドを中断します。これはスレッドが作業中に送信ボタンの代わりに表示されます。

### モデルを選択して Claude にコンテキストを管理させる

新しいスレッドのモデルと [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)、およびプロジェクトの会話のモデルは、**Project settings > General** で設定します。

* **Threads**: 新しいスレッドのモデルと effort。1 つのタスクで別のモデルを使うには、タスク内でそう依頼します。すでに実行中のスレッドでは、そのスレッドのモデルピッカーを使います。
* **Coordinator**: プロジェクトの会話における Claude のモデル。

スレッドは自動的に[圧縮](https://code.claude.com/docs/ja/glossary.md#compaction)され、会話は履歴全体ではなく、最近のメッセージ、最近のスレッド、プロジェクトのメモリをもとに動作します。Claude に覚えておいてほしいことは[プロジェクトのメモリ](#give-a-project-standing-context)に記録してください。1 つのスレッドがコンテキストを超えると、[Claude ran out of context on this turn](#context-limit) と表示されます。

### Claude がプロジェクトを実行する方法を調整する

会話で Claude に、一度に実行するスレッド数、更新を投稿するタイミング、プルリクエストを開くタイミングを伝えます。Claude がコーディネートしている方法が希望と異なる場合は、そう言ってください。たとえば、以下のように言うことができます。

* 「スレッドを提案し、開始する前に私の承認を待ってください」または「これらを今すぐ開始してください。確認を求めないでください」
* 「一度に最大 2 つのスレッドを実行してください」または「同じ領域でのフォローアップに既存のスレッドを再利用してください」
* 「より短い更新を投稿してください」または「何かが完了またはブロックされたときのみ投稿してください」
* 「すべてのスレッドのステータス更新をください」
* 「このタスクをより小さいモデルで実行してください」
* 「計画を見るまでプルリクエストを開かないでください」
* 「これらのリポジトリで何が間違っているかを教えてください。まだ何も修正しないでください」。スレッドになる前に調査結果を確認したい場合
* 「スレッドを開始せずに、ここで答えて」（ユーザーがちょっとした質問のつもりで送ったものに対して Claude がスレッドを開始した場合）

Claude はこのような設定を[プロジェクトメモリ](#give-a-project-standing-context)に自動的に保存し、後のクラウドスレッドでそれに従います。これらは Claude が守る指示であり、強制される設定ではないため、この方法で与えるスレッド制限はハードキャップではありません。正確な文言で記述し、最初からすべてのスレッドに適用したい場合は、プロジェクト指示に 1 つを追加します。

### 承認を待機しているスレッドのブロックを解除する

スレッドで承認が必要になると、そのプロンプトはスレッド内に表示され、スレッドは回答されるまで待機します。プロジェクトの会話で Claude に続行するよう指示しても、スレッドは待機したままです。

スレッドは、auto モードが利用可能な場合は [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)で実行されるため、ほとんどのツール呼び出しはユーザーに確認せずに実行されます。クラウドスレッドはリポジトリの `.claude/settings.json` から[権限ルール](https://code.claude.com/docs/ja/permissions.md)を読み込まないため、auto モードと、ユーザーが行う承認に頼ることになります。

### コンピューターでスレッドを実行する

ローカルデータベース、デバイスエミュレーター、VPN の内側にある API など、自分のコンピューターにしかないものを必要とするタスクもあります。そのようなタスクでは、自分のコンピューターでスレッドを実行するよう Claude に依頼します。Claude がそれを [Remote Control](https://code.claude.com/docs/ja/remote-control.md) セッションとして開始すると、そのスレッドは自分のコンピューター上のフォルダーで動作する Claude Code セッションになります。

クラウドスレッドと比べて、Remote Control を介して実行されるスレッドは次のように動作します。

* プロジェクトのクラウド環境ではなく、そのマシン上のファイル、ツール、MCP サーバー、および Claude Code 設定（フックと権限ルールを含む）で機能します
* プロジェクトの指示で開始しますが、メモリファイルは読み込まれていません
* そのコンピューターが起動していて Remote Control がオンになっている間のみ実行

Team プランと Enterprise プランでは、[組織で Remote Control がオンになっている](https://code.claude.com/docs/ja/remote-control.md#requirements)必要があり、これは [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) がオンにします。

**1. フォルダーを接続する**

タスクに必要なフォルダーがあるコンピューターで、次の 2 つの方法のいずれかでそのフォルダーを Remote Control で利用できるようにします。どちらの方法でも、そのコンピューターに Claude Code v2.1.302 以降が必要です。

* **Claude デスクトップアプリの場合**: [Remote Control ドロップダウン](https://code.claude.com/docs/ja/desktop.md#choose-what-remote-control-does)を **Continue and start new sessions** または **Only start new sessions** に設定します。アプリの設定にある **Folders** リストにフォルダーを追加します。アプリが開いている間、このコンピューターでスレッドを実行できます。ドロップダウンが表示されない場合は、代わりにターミナルから接続してください。
* **ターミナルの場合**: フォルダーで `claude remote-control` を実行し、実行したままにします。Git リポジトリでは、`--spawn worktree` を追加すると、フォルダー自体ではなく、そこで実行される各スレッドに専用の [worktree](https://code.claude.com/docs/ja/worktrees.md) が割り当てられます。

**2. タスクを依頼する**

プロジェクトの会話で、**+** メニューから **Work locally**（デスクトップアプリでは **Work in a local folder**）を選択し、実行してほしい内容を書きます。メッセージ内でタスクを自分のコンピューターで実行するよう伝えることもできます。

**3. Claude に求められたらフォルダーを許可する**

**Project settings > Environment** の **Folders Claude can use without asking** に含まれていないフォルダーの場合、Claude は **Allow Claude to work in a folder on your computer** カードで応答します。カードに複数のフォルダーが表示されている場合は、1 つを選択します。

1 つのフォルダーで同時に 2 つのスレッドが作業すると、互いの変更を上書きする可能性があります。フォルダーが Git リポジトリの場合は、代わりにフォルダーのオプションで **Worktree** をオンにして、このスレッドに独自の worktree を与えることができます。次にカードの **Allow once** をクリックします。

スレッドは [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)で実行されるため、Claude は毎回あなたに尋ねることなく、そのフォルダーでコマンドを実行し、ファイルを編集します。auto モードがそのコンピューターの Claude Code で利用できないか、オフになっている場合、スレッドはそれなしで実行され、発生するすべての権限プロンプトは、[承認を待機しているスレッドのブロックを解除する](#unblock-a-thread-waiting-on-approval)が説明するように、スレッドであなたの答えを待ちます。

別のモードでスレッドを実行するには、[`disableAutoMode`](https://code.claude.com/docs/ja/settings-reference#disableautomode) を `"disable"` に設定したファイルを指定し、[`--settings`](https://code.claude.com/docs/ja/remote-control#start-a-remote-control-session) を付けて `claude remote-control` を開始します。そのうえで、そのファイルまたはそのコンピューターの設定にある [`permissions.defaultMode`](https://code.claude.com/docs/ja/permission-modes#start-in-a-different-mode) で、`default`、`plan`、`dontAsk` などの別のモードを選択できます。

スレッドが実行されている間、ヘッダーのラップトップアイコンはコンピューターが接続されているかどうかを示します。クリックしてスレッドが使用しているフォルダーを確認するか、接続をオフにします。そのコンピューターがスリープ状態の間、スレッドは一時停止し、デスクトップアプリまたは `claude remote-control` が終了すると停止します。

* **スレッドを再開するには**：[Lost contact with your folder](#lost-contact-with-your-folder) を参照してください
* **コンピューターが自動的にスリープ状態になるのを防ぐには**：デスクトップアプリで、**Settings > Code** または **Settings > Claude Code** の **Keep computer awake for Claude Code** ドロップダウンを **While Remote Control is on** に設定します

### 別のプロジェクトにメッセージを送る

あるプロジェクトの Claude は、自分の別のプロジェクトの Claude にメッセージを送り、決定事項を伝えたり、質問したり、作業を引き渡したりできます。プロジェクト間のメッセージは、Pro、Max、Ultra プランで利用できます。Team プランと Enterprise プランでは、まず [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が [**Organization settings > Projects**](https://claude.ai/admin-settings/projects) で **Messages between projects** 設定をオンにする必要があります。

プロジェクトの会話で、送信する内容と送信先のプロジェクト名を伝えます。たとえば、次のようにします。

* 「Payments API プロジェクトに、v2 エンドポイントが公開されたことを伝えて」
* 「Docs site プロジェクトに、まだ古いエンドポイントに言及しているページはどれか尋ねて」
* 「このスタックトレースを Mobile app プロジェクトに送って、修正を依頼して」

あるプロジェクトに初めてメッセージを送るとき、Claude はメッセージを表示し、送信前に確認を求めます。

* **Allow once**：このメッセージを送信します
* **Always allow**：このメッセージを送信し、以降は 2 つのプロジェクトが互いにメッセージを送れるようにします。
* **Deny**：メッセージを送信しません

相手のプロジェクトの Claude が返信すると、その返信はメッセージを送信した会話に表示されます。

#### プロジェクト間のメッセージを停止する

claude.ai/code またはデスクトップアプリで **Project settings > General** を開き、**Let this project and other projects message each other** をオフにします。これにより、そのプロジェクトのメッセージに関する **Always allow** の選択もクリアされます。

### 別のプロジェクトを Claude に読み取らせる

自分のプロジェクトの 1 つへのアクセスをオンにすると、自分の他のすべてのプロジェクトの Claude が、そのプロジェクトの[プロジェクト会話](#how-a-project-is-organized)、スレッド、ファイル、指示を読み取れるようになります。場合によっては[プロジェクトメモリ](#give-a-project-standing-context)も読み取れます。Claude はそのプロジェクトのスレッドを停止、名前変更、アーカイブ、復元することもできます。アクセスは Pro、Max、Ultra プランで利用でき、デフォルトでは各プロジェクトでオフになっています。

Claude に別のプロジェクトを読み取らせるには、プロジェクトの会話でそのプロジェクト名を挙げ、必要なことを伝えます。たとえば「Payments API プロジェクトで再試行をどのように処理しているか確認して」のようにします。すると Claude はアクセスを求めます。**Always allow** を選択すると、そのプロジェクトの **Let Claude access this project from elsewhere** 設定がオンになります。以降、その設定をオフにするまで、他のすべてのプロジェクトの Claude がそのプロジェクトにアクセスできます。

#### プロジェクトへの Claude のアクセスをオンまたはオフにする

claude.ai/code またはデスクトップアプリで、Claude に読み取らせたいプロジェクトの **Project settings > General** を開き、**Let Claude access this project from elsewhere** をオンまたはオフにします。オンの場合、[Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) もそのプロジェクトにアクセスできます。

Claude Duet でプロジェクトへのアクセスを許可すると、そのプロジェクトの設定をオフにした場合を除き、他のプロジェクトの Claude もそのプロジェクトにアクセスできます。Claude Duet の設定で **Access all my projects** をオンにすると、設定をオフにしたプロジェクトを除き、すべてのプロジェクトが互いにアクセス可能になります。後でこのスイッチをオフにしても、それによってアクセス可能になったプロジェクトはアクセス可能なままです。

## プロジェクトに常時コンテキストを付与する

プロジェクトメモリ、プロジェクト指示、そしてプロジェクトのリポジトリ、ファイル、環境は、スレッドをまたいでコンテキストを引き継ぎます。それぞれの設定は一度だけで済みます。

| コンテキスト | 保持される内容 | 設定方法 |
| :- | :- | :- |
| プロジェクトメモリ | Claude がプロジェクトについて保持するメモ（要件、決定、落とし穴など）をファイルとして保存します。すべてのクラウドスレッドは開始時にインデックスファイル `MEMORY.md` を読み込み、必要に応じて他のファイルを開きます | プロジェクト会話またはクラウドスレッド内で Claude に要件、決定、落とし穴を記憶するよう依頼するか、忘れるよう依頼します。**Project settings > Memory** でファイルを読んだり、`MEMORY.md` 以外のファイルを削除したりできます |
| プロジェクト指示 | 各新しいスレッドおよびプロジェクト会話内の Claude に送信されるテキスト（最大 16,000 文字）。[プロジェクト指示を書く](#write-project-instructions) に記載内容を説明しています | **Project settings > General > Project instructions**、または Claude に指示の変更を依頼します |
| リポジトリ、ファイル、環境 | すべてのクラウドスレッドがクローンするリポジトリ、すべてのクラウドスレッドが `/mnt/project-files` の下で読み取ることができるフォルダとファイル、およびクラウドスレッドが実行されるクラウド環境 | リポジトリと環境は **Project settings > Environment** で設定するか、会話内で Claude にリポジトリをプロジェクトに追加するよう依頼します。[ファイルとフォルダ](#add-files-and-folders) はプロジェクトの [**Context** タブ](#see-what-needs-you-in-overview) で追加します |

> [!NOTE]
>
> プロジェクトメモリは、ローカルセッションの [自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory) とは別のものです。プロジェクトメモリのファイルは、**Project settings > Memory** の **Auto memory** の下に表示されます。

各クラウドスレッドは、開始時にプロジェクトのリポジトリ内の `CLAUDE.md` ファイルも読み込みます。リポジトリに関する指示はその `CLAUDE.md` に、プロジェクトに関するメモはプロジェクトメモリに記載してください。

[claude.ai の設定](https://claude.ai/settings/capabilities?highlight=memory) でメモリがオフになっている場合、Claude はプロジェクトメモリを読み込むことも保存することもできません。そこでメモリをオンにしてから、[Claude を再起動](#claude-hasnt-responded) し、新しいスレッドを開始してください。

### プロジェクト指示を書く

プロジェクト指示は、各新しいスレッドが開始する際の指示書です。プロジェクトヘッダーの歯車アイコンをクリックして **Project settings** を開き、**General > Project instructions** に移動します。有用な指示書には以下が含まれます：

* プロジェクトの目的
* 作業が行われる場所：どのリポジトリ、どのブランチから開始するか、プルリクエストの命名方法
* スレッドが作業完了と判断する前に自分の作業をチェックする方法
* 必要なものが見つからない場合の対応方法
* あなたの承認が必要な事項

例：

```text theme={null}
This project holds p95 latency for the payments API under 200 ms: profiling, query and caching fixes, and the dependency upgrades that come with them, in the payments-api repository.

- Branch from main and open one draft pull request per thread.
- Before you call work done, run `make test` and `make lint` and paste the summary lines in your final message.
- If you can't reach something you need, such as a repository, a secret, an API, or a connector, say exactly what's missing in your first message and stop. Don't substitute, mock, or guess.
- Don't merge, force-push, or change CI configuration without asking me in the thread.
```

1 つのリポジトリに関するルール（ビルドコマンドなど）は、そのリポジトリの `CLAUDE.md` に属します。このファイルは、リポジトリがプロジェクトの一部である場合、すべてのクラウドスレッドが開始時に読み込みます。作業が進行中の場合、スレッドを修正するときは、Claude にその修正を記憶するよう依頼してください。修正は [プロジェクトメモリ](#give-a-project-standing-context) に記録され、後のクラウドスレッドはそれを使用して開始します。

### 追加するリポジトリを決定する

すべてのクラウドスレッドは、プロジェクトに追加したリポジトリのコードと `CLAUDE.md` を読み込んだ状態で開始しますが、[それらの `.mcp.json` のサーバーや、`.claude/settings.json` のフック、権限ルール、`env` は読み込みません](#what-threads-pick-up-from-your-repositories)。追加していないリポジトリにもアクセスできます：クラウドスレッドは、タスクで必要になったときに自分自身にリポジトリを追加できます。ほとんどのプロジェクトは両方を使用します：

* **プロジェクトに追加します**。**New project** ダイアログ、**Project settings > Environment**、または会話内で Claude にプロジェクトへの追加を依頼します。その後のすべてのクラウドスレッドは、タスクがそれに触れるかどうかに関わらず、それをクローンし、`CLAUDE.md` を読み込んだ状態で開始します。
* **プロジェクトには追加せず、必要な場合にスレッドに追加させます。** タスクがプロジェクトにないリポジトリを必要とするクラウドスレッドは、自分自身にそれを追加でき、スレッド内のメモはそれがこのスレッドのみに追加されたことを示します。クローンはタスクの途中で行われるため、スレッド開始時にはそのリポジトリの `CLAUDE.md` は存在しませんでした。次のスレッドはそれなしで開始します。この方法で追加するリポジトリには、プロジェクトリポジトリと同じ [前提条件](#check-the-prerequisites) が必要です：リポジトリに Claude GitHub App がインストールされていることと、GitHub アカウントからのプッシュアクセスです。

プロジェクトはリポジトリをまったく必要としません。そのクラウドスレッドは、引き続き調査、ドキュメント作成、独自のサンドボックスでのコード作成と実行を行うことができます。ファイルはプロジェクトの **Context** タブに配信されます。そのクラウドスレッドはいずれも、タスクで必要な場合、引き続き自分自身にリポジトリを追加できます。

サーバー、ウェブ、モバイル、デスクトップコードを持つ機能など、多くのリポジトリにまたがるプロジェクトの場合、ほぼすべてのタスクが触れる 1 つまたは 2 つのリポジトリを追加し、[プロジェクト指示](#write-project-instructions) で他のリポジトリを明記して、Claude が残りのコードがどこにあるかを知るようにします。クラウドスレッドは小さく開始し、それらが必要なタスクに対してのみ他のリポジトリを取得します。

### ファイルとフォルダを追加する

**New project** ダイアログの **Context** フィールド、または後でプロジェクトの [**Context** タブ](#see-what-needs-you-in-overview) で、スレッドに読み込ませたいファイルとフォルダを追加します。追加するものに適用される制限は以下の通りです：

* **claude.ai/code またはデスクトップアプリでアップロードするファイル**：1 回あたり最大 1,000 ファイル、2 GB、単一ファイルは最大 480 MB。
* **アップロードするフォルダ**：隠しファイルと `node_modules` は追加されません。プロジェクトはフォルダと Google Drive フォルダを合わせて最大 10 個まで保持でき、単一ファイルはこの制限にカウントされません。
* **アップロード後の変更**：アップロードはコピーであるため、その後コンピュータで行った変更は、ファイルを再度アップロードして既存の名前について **Replace** を選択するまで、プロジェクトに到達しません。

### スレッドがリポジトリから取得するもの

クラウドスレッドは、各リポジトリのスキル、エージェント、コマンドを読み込むことができます。クラウドスレッドは各リポジトリの `CLAUDE.md` の指示を読み込んだ状態で開始しますが、リポジトリの `.mcp.json` のサーバーや、`.claude/settings.json` のフック、権限ルール、`env` は読み込みません。

| 各リポジトリ内 | クラウドスレッドでの扱い |
| :- | :- |
| リポジトリルートの `CLAUDE.md`、`.claude/CLAUDE.md`、`.claude/rules/` | スレッド開始時にすべてのリポジトリから読み込まれます。[パス固有のルール](https://code.claude.com/docs/ja/memory.md#path-specific-rules) は開始時には読み込まれません |
| `.claude/` の下のスキル、エージェント、コマンド | すべてのリポジトリから読み込まれます。ただし、[これらをスキップするスレッド](#threads-that-skip-repository-skills) では読み込まれません |
| `.mcp.json` の MCP サーバー | 読み込まれません。代わりに、[スキル、プラグイン、コネクタ、ツールをスレッドに取得する](#get-skills-plugins-connectors-and-tools-into-threads) の説明に従って、claude.ai アカウントのコネクタを使用してください |
| `.claude/settings.json` の権限ルール | 適用されません。[承認待ちのスレッドのブロックを解除する](#unblock-a-thread-waiting-on-approval) の説明に従ってスレッド内でツール呼び出しを承認するか、[スレッドを Remote Control セッションとして実行](#run-a-thread-on-your-own-computer) してください |
| `.claude/settings.json` のフック | 実行されません。フックを使用するには、[スレッドを Remote Control セッションとして実行](#run-a-thread-on-your-own-computer) してください |
| `.claude/settings.json` の `env` | 適用されません。[クラウド環境](#choose-an-environment-for-threads) で環境変数を設定してください |

#### リポジトリのスキルをスキップするスレッド

クラウドスレッドは、次のような場合にリポジトリのスキル、エージェント、コマンドを読み込みません：

* **古いスレッド**：スレッドが 2026 年 10 月 1 日より前に開始された場合は、Claude に新しいスレッドを開始するよう依頼してください
* **ドットで始まるリポジトリ名**：スレッドが 2026 年 12 月 8 日より前に開始され、`.github` または `.permissions` 以外のリポジトリ名がドットで始まる場合は、Claude に新しいスレッドを開始するよう依頼してください
* **セルフホスト環境**：[スキル、エージェント、コマンドをランナーイメージに追加](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#how-each-session’s-config-is-assembled) してください

### スレッドの環境を選択する

新しいクラウドスレッドはすべて、プロジェクトの[クラウド環境](https://code.claude.com/docs/ja/cloud-environments.md)で開始します。環境では、スレッドがアクセスできるドメイン、スレッドが持つ環境変数、リクエストに追加されるネットワークシークレット、Claude の起動前にセットアップスクリプトがインストールするものを設定します。**Project settings > Environment** で環境を選択するまで、クラウドスレッドはデフォルトの環境を使用します。

クラウドスレッドが内部 API またはプライベートパッケージレジストリに到達する必要がある場合、またはマシンが通常保持するトークンが必要な場合は、プロジェクトではなく環境を変更してください：[ネットワークアクセス](https://code.claude.com/docs/ja/cloud-environments.md#network-access)、[ネットワークシークレットを追加](https://code.claude.com/docs/ja/cloud-environments.md#add-network-secrets)、[セットアップスクリプト](https://code.claude.com/docs/ja/cloud-environments.md#setup-scripts) を参照してください。

### スキル、プラグイン、コネクタ、ツールをスレッドに取得する

クラウドスレッドはマシンにのみインストールされているスキル、MCP サーバー、プラグイン、ツールを持っていません。[Remote Control](https://code.claude.com/docs/ja/remote-control.md) を通じてマシン上で Claude が実行するスレッドは、そこにインストールされているものを使用します。スキル、プラグイン、MCP サーバー、ツールをクラウドスレッドで利用できるようにするには、次のようにします：

* スキル：claude.ai アカウントで有効化すると、クラウドスレッドは [そこで有効化したスキル](https://code.claude.com/docs/ja/skills.md#skills-in-cowork-and-cloud-sessions) を読み込みます。ただし、[セルフホスト環境の一部のスレッド](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#how-each-session’s-config-is-assembled) は除きます。リポジトリにコミットされたスキルについては、[スレッドがリポジトリから取得するもの](#what-threads-pick-up-from-your-repositories) を参照してください。
* プラグイン：[claude.ai/customize/plugins](https://claude.ai/customize/plugins) で claude.ai アカウントに対して有効化すると、Claude が開始するクラウドスレッドがそれらを読み込みます。
* MCP サーバー：クラウドスレッドは、claude.ai アカウントのコネクタから MCP ツールを取得します。コネクタとは、[claude.ai/customize/connectors](https://claude.ai/customize/connectors) で一度接続する MCP サーバーです。クラウドセッションに関するルールと、コネクタをオフにする設定については、[コネクタが Claude Code に届く仕組み](https://code.claude.com/docs/ja/mcp.md#how-connectors-reach-claude-code)を参照してください。
* コマンドラインツールとパッケージ：環境の [セットアップスクリプト](https://code.claude.com/docs/ja/cloud-environments.md#setup-scripts) にインストールします。

実行中のクラウドスレッドが claude.ai/code でどのコネクタを持っているかを確認するには、スレッドを開き、メッセージボックスの横の **+** メニューから **Connectors** を選択します。コネクタをそこでオフにすると、そのスレッドから削除され、アカウントのデフォルトとして保存されます。そのため、新しいスレッドと claude.ai チャットは、再度オンにするまでそれなしで開始します。クラウドスレッドは、追加または再接続したコネクタを、次にそのスレッドへメッセージを送信した後に取得します。

## プロジェクト設定リファレンス

プロジェクト設定は `settings.json` ではなく claude.ai/code またはデスクトップアプリで変更します。プロジェクトのサイドバーメニューの **Settings** から、またはプロジェクトヘッダーの歯車アイコンから **Project settings** を開きます。

設定は変更時に保存されます。目標や指示などの編集中のテキストフィールドには、そのフィールドを離れるまで **Save changes** と **Discard** が表示されます。**Project settings** の指示、リポジトリ、環境への変更は、既に実行中のスレッドではなく、新しいスレッドに反映されます。

| 設定 | セクション | 制御するもの |
| :- | :- | :- |
| 名前とアイコン | General | サイドバーのプロジェクトの名前とアイコン |
| Initial goal | Memory | プロジェクトの 1 行の目標 |
| Coordinator | General | プロジェクト会話の Claude のモデル |
| Threads | General | 新しいスレッドのモデルと [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level) |
| Project instructions | General | すべての新しいスレッドが受け取る[常設ルール](#give-a-project-standing-context) |
| Repositories in every thread | Environment | 新しいクラウドスレッドがクローンするリポジトリ |
| Cloud environment | Environment | 新しいクラウドスレッドが実行される [クラウド環境](#choose-an-environment-for-threads) |
| Usage | Usage | スレッド別の [トークン使用量](#usage-and-cost) |
| Memory | Memory | プロジェクトの [メモリファイル](#give-a-project-standing-context) |
| Continue threads automatically when usage limits reset | General | [使用制限で停止した](#usage-limit-reached)スレッドまたはプロジェクト会話が、制限のリセット時に自動的に続行するかどうか。デフォルトでオンです。 |
| Let Claude access this project from elsewhere | General | [自分の他のプロジェクト](#read-another-project)の Claude がこのプロジェクトを読み取り、そのスレッドを管理できるかどうか。デフォルトでオフです。ただし、Claude Duet でアクセスを許可した場合を除きます。 |
| Let this project and other projects message each other | General | このプロジェクトが[他のプロジェクトにメッセージを送信](#message-another-project)し、他のプロジェクトからメッセージを受信できるかどうか。デフォルトでオンです。 |
| Restart Claude | Advanced | プロジェクト会話で [Claude が応答しなくなった](#claude-hasnt-responded) 場合に、プロジェクト会話を再起動します |
| Pause | Advanced | プロジェクトを一時停止します。[プロジェクトを一時停止、アーカイブ、削除する](#pause-archive-or-delete-a-project) を参照してください |

### プロジェクトを一時停止、アーカイブ、削除する

**Project settings > Advanced** の **Pause** ボタンと、プロジェクトのサイドバーメニューの **Archive** および **Delete** オプションを使用します。

* **Pause**: プロジェクトの会話と実行中のすべてのクラウドスレッドを中断し、再開するまで新しいスレッド、スケジュールタスクの実行、メッセージをブロックします。同じ場所、またはプロジェクトのメッセージボックスの代わりに表示されるバナーで **Resume** をクリックします。一時停止されたスレッドは、その後メッセージを送信すると続行されます。
* **Archive**: プロジェクトをサイドバーから非表示にし、そのクラウドスレッドをアーカイブします。これにより、実行中またはプルリクエストを監視中だったスレッドは停止します。アーカイブされている間、プロジェクト内のスケジュールタスクは実行されません。プロジェクトを元に戻すには、Projects ページからプロジェクトを開いて **Unarchive** をクリックし、プロジェクトの会話でどの作業を再開するかを Claude に伝えます。
* **Delete**: プロジェクト、そのスレッド、メモリ、ファイルを永続的に削除し、プロジェクトのスケジュールタスクをオフにします。これは取り消せません。スレッドが GitHub にプッシュしたブランチとプルリクエストは影響を受けません。

プロジェクトを一時停止またはアーカイブした後も、[自分のコンピューター上のスレッド](#run-a-thread-on-your-own-computer)は実行を続けます。そのスレッドを停止するには、ヘッダーのノートパソコンアイコンをクリックし、**Disconnect** を選択します。

## 組織で Projects をオンにする

Team または Enterprise の組織で Projects をオンにするには、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が 3 つの設定を次の順序でオンにする必要があります：**Cloud sessions**、**Chat and Cowork unified**、**Project coordinator**。Team プランでは、**Project coordinator** 設定がデフォルトでオンになっている場合があり、[オフにする](#turn-projects-off)こともできます。Projects を使用できない組織もあるため、始める前に[組織とシートの要件](#organization-and-seat-requirements)を確認してください。

**1. Cloud sessions をオンにする**

[**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code) に移動し、**Cloud sessions** 設定をオンにします。

**2. Chat and Cowork unified をオンにする**

[**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities) に移動し、[統合された Claude エクスペリエンス](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)の設定である **Chat and Cowork unified** をオンにします。

**3. Project coordinator をオンにする**

[**Organization settings > Projects**](https://claude.ai/admin-settings/projects) に移動し、**Project coordinator** 設定をオンにします。[Project coordinator](#how-a-project-is-organized) は、プロジェクト内で Claude が担うロールです。

![組織設定の Projects ページ。Beta と表示された Project coordinator 設定のトグルがオンになっています。](https://mintcdn.com/claude-code/m8g1GCAfXOC2S2lu/images/projects-admin-coordinator-light.png?fit=max\&auto=format\&n=m8g1GCAfXOC2S2lu\&q=85\&s=88b5f523430e9211c50926447a6bb5c1)

Projects がオンになっていることを確認するには、[claude.ai/code/projects/browse](https://claude.ai/code/projects/browse) に移動し、**New project** ボタンがあることを確認します。

請求とデータのエクスポートについては、ヘルプセンターの記事「[Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918-turn-on-the-new-version-of-projects-for-your-team-or-enterprise-organization)」を参照してください。

### 組織とシートの要件

次のいずれかに該当する組織など、一部の組織では Projects を利用できません：

* [HIPAA が有効](https://code.claude.com/docs/ja/hipaa-setup.md)
* [Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md)
* 顧客管理の暗号鍵（CMEK）
* 一部の[カスタムデータ保持](https://support.claude.com/en/articles/10440198-configure-custom-data-retention-controls-for-enterprise-plans)設定。組織がこれに該当する場合、**Project coordinator** 設定をオンにすると「Projects isn't available for organizations with a custom data retention period」と表示されます。

Enterprise では、メンバーには **Lite** 以外の[シートタイプ](https://support.claude.com/en/articles/13393991-purchase-and-manage-seats-on-enterprise-plans)（**Standard** や **Chat** など）が必要です。メンバーのシートタイプを変更するには、[**Organization settings > Members**](https://claude.ai/admin-settings/members) に移動します。

### カスタムロールに Projects へのアクセス権を付与する

Enterprise の組織で[カスタムロール](https://support.claude.com/en/articles/13930452)を使用している場合、カスタムロールのメンバーが Projects を使用するには 6 つの権限が必要です。[**Organization settings > Roles**](https://claude.ai/admin-settings/roles) で、ロールのこれらの権限をオンにします：

* **Chat セクション**：**Chat**、**Code execution and file creation**、**Chat and Cowork unified**、**Projects**
* **Claude Code セクション**：**Claude Code** と **Claude Code cloud sessions**。**Standard** または **Chat** シートのメンバーにも、この 2 つの権限が必要です。

カスタムロールに 6 つの権限のいずれかが欠けている場合、[**Organization settings > Projects**](https://claude.ai/admin-settings/projects) の **Project coordinator** トグルの横に **On for some roles** というキャプションが表示されます。欠けている権限を追加するには、トグルの横にある **Edit role access** を選択します。

ロールで **All generally available** オプションを使用している場合は、Projects がベータ版であるため、そのロールの **Projects** 権限もオンにしてください。

### メンバーはクラシックプロジェクトを保持する

Projects をオンにした後も、メンバーはクラシックプロジェクト（claude.ai のチャットや Cowork ですでに持っている種類のプロジェクト）を保持します。

メンバーは、自分が作成したクラシックプロジェクトを、そのプロジェクトのページからアップグレードできます。共有プロジェクトやアーカイブ済みのプロジェクトなど、アップグレードできないプロジェクトもあります。

アップグレード後、メンバーは新しいプロジェクトと元のプロジェクトの 2 つを持つことになります：

* **新しいプロジェクト**：元のプロジェクトの指示、ファイル、メモリのコピーを持ちます。`UPGRADE-NOTES.md` ファイルには、スキップされたものが一覧表示されます。
* **元のプロジェクト**：アーカイブされます。メンバーはそのページの **Restore** ボタンで復元できます。新しいプロジェクトはそのまま残り、新しいプロジェクトに追加した内容は元のプロジェクトにコピーされません。

### Projects をオフにする

Projects をオフにするには、[**Organization settings > Projects**](https://claude.ai/admin-settings/projects) に移動し、**Project coordinator** 設定をオフにします。オフの間も、メンバーはプロジェクトを開く、読む、一時停止する、アーカイブする、削除することはできますが、メッセージを送信したりスレッドを開始したりすることはできません。メッセージボックスの代わりに、「Project coordinator is off for your organization. Ask your admin to turn it on.」などのメッセージが表示されます。

**Project coordinator** 設定がオフの間、プロジェクト内の[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)は実行をスキップします。

#### すでに実行中のスレッドを停止する

**Project coordinator** 設定をオフにしても、すでに実行中のスレッドは中断されません。それらを停止するには、メンバーに次の操作を依頼してください：

* **クラウドスレッド**：[プロジェクトを一時停止](#pause-archive-or-delete-a-project)し、**Project coordinator** 設定を再びオンにした後で再開します。
* **自分のコンピューター上のスレッド**：フォルダーの接続に使用した方の[デスクトップアプリまたは `claude remote-control` を終了](#run-a-thread-on-your-own-computer)します。

## 使用状況とコスト

プランの制限で停止したスレッドは待機し、デフォルトでは制限がリセットされると自動的に続行されます。その後の作業は次の使用期間にカウントされます。スレッドが続行しないようにするには、[スレッドが使用制限に達した](#usage-limit-reached)を参照してください。

プランに含まれる以上の使用量が必要な場合は、[サブスクリプションに使用クレジットを追加](https://code.claude.com/docs/ja/costs.md#add-usage-credits-to-your-subscription)してください。Team または Enterprise の組織を管理している場合は、[組織のコストを管理する](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization)と [Claude Enterprise 消費ガイド](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide)を参照してください。

### プランに対して何が消費されるか

プロジェクトでは、単一のセッションよりも早く使用制限に達します。特に Pro プランではその傾向が顕著です。

実行中のスレッド、プロジェクトの会話、プルリクエストを監視しているスレッドは、それぞれプランの使用量を消費します。

* **実行中のスレッド**: それぞれが完全なセッションであり、複数を同時に実行できます。
* **会話**: Claude はスレッドが報告する内容を読み、次に何をするかを決定するために独自のトークンを使用します。
* **プルリクエストを監視しているスレッド**: CI が失敗するか、プルリクエストにレビューコメントが到着すると、アイドル状態のスレッドが起動し、プランを再度使用します。これを停止するには、スレッドでプルリクエストの監視を停止するよう要求してください。

アイドル状態のプロジェクトがプランの使用量を消費するのは、スケジュールタスク、監視中のプルリクエスト、[上限による待機中](#usage-limit-reached)のスレッドなど、何かがプロジェクトを起動した場合に限られます。

### プロジェクトの使用状況を確認して削減する

**Project settings** の **Usage** を開くと、スレッドごとのトークン使用量と、プロジェクトの会話に使われた量を確認できます。使用量は次の方法で削減できます。

* スレッドが[キャッシュの有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)より長くアイドル状態になっている場合は、新しい作業のために新しいスレッドを開始するよう Claude に依頼します。アイドル状態のスレッドは、フォローアップを受け取ると会話全体を読み直すため、新しいスレッドのほうが使用量を抑えられる場合があります。
* 最大のモデルを必要としない作業の場合は、[より小さいモデルを選択](#choose-models-and-let-claude-manage-context)するか、スレッドの effort レベルを下げてください。
* プロジェクト会話で Claude に、一度に実行するスレッド数を減らすか、スレッドを開始する代わりに小さな質問に自分で答えるよう要求してください。

## プロジェクトと他の Claude Code 機能の関係

複数の Claude Code 機能により、複数のセッションを同時に実行できるため、並列で作業を実行することだけがプロジェクトの目的ではありません。プロジェクトでは、Claude があなたの代わりにセッションを開始して追跡し、各セッションは同じ指示から開始します。各隣接機能がプロジェクトにどのように接続するかは以下の通りです。

* **Claude Tag**: [Claude Tag](https://claude.com/docs/claude-tag/overview) は Team および Enterprise プランでチームの Slack チャンネルに存在する Claude です。チャンネル内の誰もが作業を割り当てることができ、チャンネル内の全員がそれを見て操作でき、管理者がそのチャンネル用に設定した接続を使用します。

  プロジェクトには自分で作業を与え、プロジェクトはユーザー自身の GitHub アクセスとコネクタを使用します。比較については [How Claude Tag differs from Cowork and Claude Code](https://claude.com/docs/claude-tag/concepts/how-it-works#how-claude-tag-differs-from-cowork-and-claude-code) を参照してください。
* **クラウドセッション**：Claude に自分のマシン上で実行させる場合を除き、すべてのスレッドは[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)です。いずれの場合も、ユーザーの代わりに Claude がスレッドを開始して追跡します。また、[自分で開始したクラウドセッションの作業をプロジェクトに取り込む](#start-from-an-existing-cloud-session)こともできます。
* **スケジュールタスク**: プロジェクトでスケジュールされた作業を要求すると、Claude はそのプロジェクト内のスレッドとして実行され、その **Scheduled tasks** ビューに表示される[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)を作成します。プロジェクト外で作成したスケジュールタスクは独立して動作し続けます。
* **Remote Control**：[Remote Control](https://code.claude.com/docs/ja/remote-control.md) は、claude.ai を自分のマシン上で実行されている Claude Code セッションに接続します。プロジェクトは[自分のコンピューター上でスレッドを実行するために](#run-a-thread-on-your-own-computer)これを使用します。
* **ローカルセッションとエージェントビュー**: ターミナルまたは IDE で自分で開始したセッションはプロジェクトの外に留まりますが、[その作業をプロジェクトに取り込む](#start-from-an-existing-cloud-session)ことはできます。[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md)は複数のローカルセッションを並べて追跡するための画面であり、各セッションの開始とタスクの割り当ては引き続き自分で行います。
* **worktree**: [worktree](https://code.claude.com/docs/ja/worktrees.md) は各ローカルセッションにリポジトリの独自の作業コピーを提供します。クラウドスレッドはそれらを必要としません。各スレッドはリポジトリを独自のクラウドサンドボックスにクローンし、独自のブランチで作業します。
* **エージェントチーム**: [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)は、単一のタスクのためにチームメイトセッションを開始する 1 つのターミナルセッションです。
* **Subagents**: [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)は 1 つのセッション内で実行され、独自のコンテキストウィンドウで副次的なタスクを実行し、そのセッションに概要を返します。プロジェクトのスレッドは Claude が開始し、プロジェクト会話に報告する完全なセッションであり、スレッドは独自の副次的なタスク用に subagents を使用することができます。

[エージェントを並列実行する](https://code.claude.com/docs/ja/agents.md) はこれらのオプションを並べて比較します。

### クラシックプロジェクト

クラシックプロジェクトは、claude.ai のチャットと Cowork における以前の種類のプロジェクトです。会話と参照ファイルをまとめるもので、スレッドや [Project coordinator](#how-a-project-is-organized) はありません。クラシックプロジェクトの使用またはアップグレードについては、[What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) を参照してください。Owner の場合は、[メンバーはクラシックプロジェクトを保持する](#members-keep-classic-projects)を参照してください。

## 制限事項

* Claude アカウントでは、プロジェクトは claude.ai/code、デスクトップアプリ、Claude モバイルアプリで利用可能です。ターミナル CLI、VS Code 拡張機能、JetBrains プラグインでは利用できません。
* プロジェクトのスレッドは、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)、または [Remote Control](https://code.claude.com/docs/ja/remote-control.md) を通じて接続された自分のマシン上のセッションです。クラウドセッションがどのように分離され、何が保持されるかについては [セキュリティ](https://code.claude.com/docs/ja/security.md#cloud-execution-security) と [データの使用](https://code.claude.com/docs/ja/data-usage.md) を、自分のマシン上のスレッドがどのように接続し、何が保存されるかについては [接続とセキュリティ](https://code.claude.com/docs/ja/remote-control.md#connection-and-security) を参照してください。
* クラウドスレッドのサンドボックスはターン間で一時停止し、スレッドが続くときに再開されます。サンドボックスを再開できない場合、スレッドは新しいクローンから続きます。コミットされていない変更は失われる可能性があります。長いタスクでは、Claude に進行中の作業をコミットしてプッシュするよう求めてください。
* プロジェクトは 1 人のユーザーに属します。プロジェクトを他のユーザーと共有することはできません。
* スレッドは 1 つのプロジェクトに属します。スレッドを別のプロジェクトに移動またはコピーしたり、プロジェクトから外して単独のスレッドにしたりすることはできません。作業を取り込むには、チャットまたはクラウドセッションの場合は [**Move to project**](#move-into-a-project) を選択し、セッションのメニューに代わりに [**Continue in project**](#start-from-an-existing-cloud-session) が表示される場合はそちらを選択してください。2 つのプロジェクトを 1 つにマージすることはできません。

## トラブルシューティング

**New project** ダイアログの GitHub セットアップ プロンプトについては、[GitHub アクセスのセットアップ](#set-up-github-access)を参照してください。

### スレッドがハングしているように見える

Claude は、スレッドが実行する各ステップを投稿しないため、プロジェクト会話に新しいメッセージがない実行中として表示されるスレッドは、通常、まだ動作しています。新しいクラウド スレッドは、Claude が開始する前に、その[クラウド環境](https://code.claude.com/docs/ja/cloud-environments.md)もプロビジョニングするため、最初の更新には少し時間がかかります。スレッドを開いて、何に取り組んでいるかを確認してください。スレッドが権限プロンプトを待機している場合は、そこで応答してください。

### スレッドが尋ねる代わりに推測または停止した

複数のスレッドが間違った仮定をしたり、アクセスの欠落を回避したり、「ブロック」で停止して戻ってきた場合、原因は通常、各タスクの問題ではなく、プロジェクトのセットアップの同じギャップです。何かを修正する前に、どのスレッドが正常であるかを確認してください。

1. 会話で Claude に「すべてのオープン スレッドについて、それを何をするよう求めたか、何を仮定したか、または到達できなかったか、そして何を待機しているかをリストアップしてください」と尋ねます。Claude は各スレッドを読み、会話で応答します。
2. 間違った仮定から開始したスレッドについては、**Threads** タブからスレッドを開き、そのメニューから解決済みとしてマークするか、代わりに何をするかを指示します。そのブランチと、あればプルリクエストは、削除するまで GitHub に残ります。
3. [プロジェクト指示](#give-a-project-standing-context)または[環境](#choose-an-environment-for-threads)でギャップを 1 回修正してから、残りの作業を新しいスレッドとして再度送信する前に、1 つのスレッドを送信します。

### Claude's replies aren't getting through

プロジェクト会話に「Claude's replies aren't getting through」バナーが表示された場合は、バナーの **Restart Claude** をクリックします。**Project settings > Advanced** に移動して、**Restart Claude** 行の **Restart** をクリックすることもできます。Claude は会話に再接続します。書き込み中だった返信は失われ、スレッドは影響を受けません。

### リポジトリ アクセス エラー

次のメッセージは、スレッドまたはプロジェクトがいずれかのリポジトリにアクセスできないことを意味します。

* **「Couldn't start the session — Claude doesn't have GitHub access to this project's repository」**は、Claude GitHub App がそのリポジトリにインストールされていない場合、一時停止されている場合、または接続した GitHub アカウントにリンクされていない場合、スレッドが開始される前に報告されます。
* **「Unable to access your repository」**は、クローンが失敗したときにスレッドによって報告されます。GitHub がクローンを拒否した場合、リポジトリがプロジェクトが持つ名前の下で見つからなかった場合、またはスレッドの開始元として指定されたブランチが存在しない場合です。

GitHub アクセスを修正するには、メッセージに表示される **Install on GitHub** や **Select repositories** などのボタンをクリックします。ボタンがない場合は、[GitHub アクセスを設定する](#set-up-github-access)に従ってください。修正後、プロジェクトの会話で Claude に同じ作業のための新しいスレッドを開始するよう依頼します。

### スレッドが使用制限に達した

スレッドまたはプロジェクト会話がプランの 5 時間または週間の制限で停止すると、待機し、デフォルトでは制限がリセットされたときに自動的に続行されます。

スレッドや会話が続行されないようにするには、リセット前に [**Project settings > General**](#project-settings-reference) で **Continue threads automatically when usage limits reset** をオフにします。この設定はプロジェクト全体に適用されます。設定をオフにした状態で続行するには、リセット後にスレッドまたは会話にメッセージを送信します。[使用制限エラー](https://code.claude.com/docs/ja/errors.md#youve-hit-your-session-limit)は、制限と制限がリセットされるタイミングを説明しています。

### 追加の使用クレジットが必要です

スレッドまたはプロジェクトの会話が、プランでは使用クレジットがある場合にのみ対応するリクエストを行いましたが、使用クレジットがオンになっていません。たとえば、プランに含まれていないモデルやコンテキストサイズを要求した場合です。各プランで使用クレジットをオンにしたり購入したりできるユーザーについては、[サブスクリプションに使用クレジットを追加する](https://code.claude.com/docs/ja/costs.md#add-usage-credits-to-your-subscription)で説明しています。クレジットが利用可能になったら、別のメッセージを送信して再試行してください。

### Lost contact with your folder

コンピュータで実行されているスレッドは、Claude Code セッションがそこで応答しなくなったときにこれを表示します。通常、コンピュータがスリープ状態になったか、デスクトップ アプリまたは `claude remote-control` が終了したためです。コンピュータをウェイクアップしてください。デスクトップ アプリまたは `claude remote-control` がそこで実行されなくなった場合は、再度開始してください。

* **デスクトップ アプリ**: アプリを再度開き、[Remote Control ドロップダウン](https://code.claude.com/docs/ja/desktop.md#choose-what-remote-control-does)がまだ **Continue and start new sessions** または **Only start new sessions** に設定されていることを確認します
* **ターミナル**: 同じフォルダで `claude remote-control` を再度実行します

### その他のメッセージ

これらのメッセージには、それぞれの原因が示されています。テーブルは、各メッセージの次のステップを示しています。

| メッセージ | 実行する操作 |
| :- | :- |
| 「Unable to connect to repository」と「Claude couldn't reach GitHub to fetch your repository」 | 少し待ってから、プロジェクト会話で Claude に同じ作業のための新しいスレッドを開始するよう求めてください |
| 「Unable to connect to repository」と「Claude couldn't access your repository or environment」 | GitHub アカウントはリポジトリへのプッシュ アクセスが必要で、環境はまだ存在する必要があります。**Project settings > Environment**で両方を確認してから、再試行してください |
| 「Couldn't show the setup proposal」 | 開いているアプリは、Claude が送信した**Setup recommendations**より古いです。ページを更新するか、デスクトップ アプリを再起動するか、Claude にセットアップを再度提案するよう求めてください |
| 「The project's environment was removed」 | **Project settings > Environment**で別の環境を選択します。変更は新しいスレッドに適用されます |
| 「Setup script failed」 | [Setup script failed](https://code.claude.com/docs/ja/web-quickstart.md#setup-script-failed) は一般的な原因をリストアップしています。環境でスクリプトを修正してから、プロジェクト会話で Claude に新しいスレッドでタスクを実行するよう求めてください。これによりスクリプトが再度実行されます |
| 「Claude ran out of context on this turn」 | スレッドがコンテキスト ウィンドウを満たしました。メッセージがスレッドが新しいセッションで続行されると言っている場合、それは自動的に続行されます。そうでない場合は、プロジェクト会話で Claude に残りの作業のための新しいスレッドを開始するよう求めてください |
| 「Claude is out of date on your device」 | スレッドの実行先として選択したコンピューターには Claude Code v2.1.302 以降が必要です。そのコンピューターで Claude Code を更新するか、フォルダを接続しているのがデスクトップアプリであればデスクトップアプリを更新します。その後、Claude にタスクを再度実行するよう依頼します |
| 「Reached the turn limit」 | スレッドは [`CLAUDE_CODE_MAX_TURNS`](https://code.claude.com/docs/ja/env-vars)が設定するエージェント ターンの上限に達しました。別のメッセージを送信して続行するか、その変数を設定されている場所で引き上げるか削除してください |

## 関連リソース

* [クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md): 各クラウドスレッドの背後にあるクラウドセッションがどのように機能するか、GitHub アクセスオプションとプルリクエストの自動修正を含む
* [クラウド環境を設定する](https://code.claude.com/docs/ja/cloud-environments.md): クラウドスレッドがネットワーク上で到達できる範囲を変更し、環境変数とネットワークシークレットを提供し、セットアップスクリプトでツールをインストール
* [スケジュールタスクで作業を自動化する](https://code.claude.com/docs/ja/routines.md): スケジュールタスクのスケジュール、トリガー、管理。Claude がプロジェクトから作成するものを含む
* [エージェントビューで複数のエージェントを管理する](https://code.claude.com/docs/ja/agent-view.md): 作業がマシンのみが到達できるツールまたはサービスが必要な場合、マシンで複数のセッションを実行および追跡します
* [プロジェクトの再設計: フォルダから会話へ](https://claude.com/blog/projects-redesigned): ローンチアナウンスメント。プロジェクトを Claude との会話にすることの背景にある考え方を含む
