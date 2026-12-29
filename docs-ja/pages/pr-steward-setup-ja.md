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

# PR Steward をセットアップする

> Claude の組織で PR Steward をオンにします。レビューの必須化、リポジトリの追加、支出上限の設定を行い、開始するタイミングと対象の作成者を選択します

[PR Steward](https://code.claude.com/docs/ja/pr-steward.md) をセットアップするには、Claude の組織でオンにしてから、リポジトリごとにオンにします。[Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)または [Claude Ship Admin 権限](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)が必要です。

リポジトリでオンにすると、PR Steward はそのリポジトリのプルリクエストにコミットをプッシュしてレビューのフィードバックに対応し、失敗しているチェックの修正やマージコンフリクトの解消を試みます。PR Steward は自動で開始するか、誰かが依頼したときに開始します。どちらにするかは[リポジトリごとに選択](#choose-when-pr-steward-starts-in-each-repository)できます。

## 前提条件

組織が [PR Steward の対象となっている](https://code.claude.com/docs/ja/pr-steward.md#availability)ことを確認してください。

[claude.ai](https://claude.ai/admin-settings) で管理する Claude の組織では、次のものが必要です。

* [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)または [Claude Ship Admin 権限](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)
* PR Steward の作業の支払いに使われる[使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)
* [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) でオンにした GitHub コネクタ。これをオンにすると、組織のメンバーが自分の [GitHub アカウントを Claude に接続](https://code.claude.com/docs/ja/web-quickstart.md#connect-github)できるようになります

Claude Ship Admin 権限のみを持っている場合は、開始する前に、使用クレジットの追加と GitHub コネクタをオンにすることを Owner に依頼してください。セットアップ中は、[月間の支出上限](#set-pr-steward’s-spend-limits)の設定と、PR Steward に必要な場合は[ビルド環境](#set-up-pr-steward’s-build-environment)の選択を、その Owner に依頼してください。

GitHub では、次のアクセス権が必要です。または、これを持っている人の協力が必要です。

* GitHub 組織の Owner。[Claude GitHub App](https://github.com/apps/claude) をインストールし、[Claude の組織にリンク](https://code.claude.com/docs/ja/admin-setup.md#connected-github-accounts)するために必要です
* リポジトリの Admin。ブランチルールを追加するために必要です。プライベートリポジトリでは、[有料の GitHub プラン](https://docs.github.com/en/get-started/learning-about-github/githubs-plans)も必要です
* Claude に接続する GitHub アカウントからの、追加する各リポジトリへのプッシュアクセス

## ブランチルールでレビューを必須にする

PR Steward をオンにする前に、GitHub で次のルールを追加してください。

**1. 承認を必須にする**

デフォルトブランチに、少なくとも 1 件の承認があるプルリクエストを必須とするルールセットのルールを追加します。

**2. プッシュ後に新しい承認を必須にする**

そのルールで、新しいコミットがプッシュされたときに古い承認を却下するか、最新のプッシュの承認を必須にします。

**3. ルールセットのバイパスリストを確認する**

Claude GitHub App をルールセットのバイパスリストに含めないでください。GitHub Enterprise Server では、[組織が作成したアプリ](https://code.claude.com/docs/ja/github-enterprise-server.md#admin-setup)が対象です。PR Steward が[セルフホスト環境](#run-pr-steward-in-a-self-hosted-environment)で実行される場合は、ランナーの git ID もバイパスリストに含めないでください。

**4. ほかのブランチを保護する**

PR Steward によるプッシュから保護したいほかのブランチにもルールを追加します。履歴を保持したいブランチでは、フォースプッシュをブロックしてください。

> [!NOTE]
>
> [Claude Approvals ポリシーで Claude による承認が許可されている](https://code.claude.com/docs/ja/approvals-github-rules.md#merges-without-human-review)場合、Claude のレビューはステップ 1 の承認としてカウントされることがあります。[セルフホスト環境](#run-pr-steward-in-a-self-hosted-environment)のセッションからの承認もカウントされることがあります。

## PR Steward をオンにしてリポジトリを追加する

[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) から始めます。

このページの **Repositories** テーブルには、各リポジトリとその **Steward** 設定が一覧表示されます。

![Claude Ship ページの Repositories テーブル。Add ボタンと、Steward 設定がそれぞれ Manual、Off、On の 3 つのリポジトリが表示されています。各行には Edit ボタンがあります。](https://mintcdn.com/claude-code/m8g1GCAfXOC2S2lu/images/pr-steward-setup-repositories.png?fit=max\&auto=format\&n=m8g1GCAfXOC2S2lu\&q=85\&s=260950e9b8090a8295c678097002de9c)

> [!WARNING]
>
> リポジトリを追加すると、そのリポジトリで [Code Review](https://code.claude.com/docs/ja/code-review-setup.md) が開始されることがあり、これは課金対象です。
>
> * **まだリポジトリが 1 つも表示されていない場合**：追加するリポジトリで Claude が何を行うかを尋ねるダイアログが表示され、デフォルトで **Code review** が選択されています。ダイアログで **Steward** を選択すると、支出上限を設定する前に、組織とそれらのリポジトリで PR Steward がオンになります。
> * **ほかのリポジトリがすでに表示されている場合**：ダイアログは表示されず、新しいリポジトリはデフォルトでプッシュのたびにレビューを行うように設定されます。
>
> これを変更するには、そのリポジトリで[レビューを実行するタイミングを設定する](https://code.claude.com/docs/ja/code-review-setup.md#set-when-reviews-run)か、[Code Review をオフにします](https://code.claude.com/docs/ja/code-review-setup.md#turn-off-code-review-or-remove-a-repository)。

**1. リポジトリを追加する**

リポジトリがすでに **Repositories** に表示されている場合は、このステップをスキップしてください。それ以外の場合は、**Add** をクリックし、求められたら GitHub アカウントを接続して、リポジトリを選択します。その後、Claude がそのリポジトリで何を行うかを尋ねるダイアログが表示された場合は、**Not now** をクリックします。これでリポジトリは一覧に残ります。

**2. PR Steward の対象とする作成者を設定する**

**Steward** スイッチの下にある **Runs for** で、PR Steward が誰のプルリクエストで作業するかを設定します。**All eligible authors** を選択するか、少人数で試験運用する場合は **Listed users only** を選択して、対象者の GitHub ユーザー名を入力します。

リポジトリが GitHub Enterprise Server インスタンス上にある場合は、各ユーザーがそのインスタンスで使用しているユーザー名を入力してください。github.com 上のリポジトリでもプルリクエストを作成するユーザーについては、両方のユーザー名を入力してください。

**3. 組織で PR Steward をオンにする**

**Steward** スイッチをクリックし、**Turn on** をクリックします。

**4. PR Steward の月間上限を設定する**

Claude Ship Admin 権限のみを持っている場合は、先に進む前に、このステップを完了するよう Owner に依頼してください。

[**Organization settings > Usage**](https://claude.ai/admin-settings/usage) に移動します。**Services** の **PR Steward** の行で上限を設定します。上限を設定するまで、PR Steward 独自の支出上限はありません。

**5. リポジトリで PR Steward をオンにする**

**Claude Ship** ページで、リポジトリの横にある **Edit** をクリックします。**Steward** を [**Manual (@claude steward)**](#choose-when-pr-steward-starts-in-each-repository) に設定します。**Steward spend cap** の横にある **Change** をクリックし、上限額を米ドルで入力します。[上限額の仕組み](#set-pr-steward’s-spend-limits)を参照してください。

**6. PR Steward をテストする**

書き込みアクセス権があり、かつ **Runs for** の対象となっているアカウントからプルリクエストを作成します。`@claude steward` とコメントします。`claude-pr-steward-watching` ラベルが表示されます。[PR Steward をミュート](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#mute-pr-steward’s-comments)していない限り、**Claude PR Steward** という見出しのコメントも表示されます。

ラベルが表示されない場合は、[PR Steward のトラブルシューティング](https://code.claude.com/docs/ja/pr-steward-troubleshooting.md)を参照してください。

## PR Steward をより多くのプルリクエストに展開する

PR Steward の修正がレビュアーの対応と一致するようになったら、リポジトリを **On** に設定します。後から追加する各リポジトリについては、まずそのリポジトリで[レビューを必須にします](#require-reviews-with-branch-rules)。その後、[PR Steward をオンにしてリポジトリを追加する](#turn-on-pr-steward-and-add-repositories)の手順を繰り返します。リポジトリを追加し、そのリポジトリで PR Steward をオンにして、PR Steward をテストします。PR Steward は最大 256 個のリポジトリでオンにできます。

### 各リポジトリで PR Steward が開始するタイミングを選択する

**Claude Ship** ページで、リポジトリの横にある **Edit** をクリックし、**Steward** メニューを開きます。

![リポジトリの Edit ダイアログにある Steward メニュー。Off、On、On (including drafts)、Manual (@claude steward) が表示され、Manual (@claude steward) が選択されている。](https://mintcdn.com/claude-code/m8g1GCAfXOC2S2lu/images/pr-steward-setup-edit-options-light.png?fit=max\&auto=format\&n=m8g1GCAfXOC2S2lu\&q=85\&s=2566eeee961b793ea64817c39f600b35)

PR Steward を開始するタイミングを選択します。

| オプション | PR Steward が開始するタイミング |
| :- | :- |
| **Manual (@claude steward)** | 書き込みアクセス権を持つ人が `@claude steward` とコメントするか、`claude-pr-steward-watching` ラベルを追加したとき |
| **On** | [対象となるプルリクエスト](https://code.claude.com/docs/ja/pr-steward.md#when-pr-steward-starts)がオープン、再オープン、またはレビュー準備完了としてマークされたとき。また、まだ開始したことのないオープン中のプルリクエストに次のプッシュがあったとき。リストに登録されたボットのプルリクエストでは、[チェックが失敗した後](#when-pr-steward-starts-on-pull-requests-from-bots)、または誰かが依頼したときのみ |
| **On (including drafts)** | **On** と同じで、ドラフトのプルリクエストも対象 |
| **Off** | このリポジトリでは PR Steward は開始しない |

**Manual** のリポジトリでは、コメントまたはラベルによって[ドラフト](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#choose-what-pr-steward-works-on)で PR Steward を開始できます。[PR Steward がスキップする](https://code.claude.com/docs/ja/pr-steward.md#when-pr-steward-starts)その他のプルリクエストでは、コメントやラベルで PR Steward は開始しません。

開発者が [**Act on its own**](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#turn-off-or-limit-pr-steward-on-all-your-pull-requests) を選択した場合、**Manual** のリポジトリでもその開発者のプルリクエストで PR Steward が開始します。

### PR Steward の対象とする作成者を制限する

作成者を対象外にするには、**Steward** スイッチの下にある **Excluded users** にその人の GitHub ユーザー名を追加します。

## ボットからのプルリクエストで PR Steward を実行する

PR Steward は、`renovate[bot]` や `dependabot[bot]` による依存関係の更新など、他のサービスのボットが作成したプルリクエストで作業できます。それらのプルリクエストでチェックが失敗すると、PR Steward は自ら開始して修正を試みることができます。そのためには、リポジトリが github.com 上にあり、その `.claude/skills/steward/SKILL.md` ファイルにボットが記載されている必要があります。

ボットを記載する前に、[ブランチルールを追加](#require-reviews-with-branch-rules)し、次に [PR Steward をオンにしてリポジトリを追加](#turn-on-pr-steward-and-add-repositories)します。

### 信頼するボットを決め、PR Steward がアクセスできる範囲を制限する

ボットを記載するのは、そのプルリクエストを書き込みアクセス権を持つチームメイトのプルリクエストと同程度に信頼できる場合だけにしてください。たとえば、ミラーボットやインポートボットのように、外部のコントリビューターのコミットを含むプルリクエストを作成するボットは除外します。

失敗したチェックを再現するために、PR Steward はプルリクエストのブランチをチェックアウトし、リポジトリのインストール、ビルド、テストを実行できます。その結果、更新された依存関係のコードが [PR Steward の実行場所](https://code.claude.com/docs/ja/pr-steward-security.md#pr-steward’s-session-environment)で実行されます。依存関係スキャナーやパッケージをブロックする他のツールによるチェックの失敗でも PR Steward が開始されることがあるため、CI が拒否したバージョンを PR Steward がインストールする可能性があります。

ボットを記載する前に、[人が読む前に修正がマージされうる場合](#pull-requests-from-bots-with-auto-merge-on)と、[PR Steward セッション](https://code.claude.com/docs/ja/pr-steward-security.md)がアクセスできる範囲を確認してください。

* **ブランチ**: セッションは、[GitHub が Claude GitHub App にプッシュを許可しているリポジトリ内の任意のブランチ](https://code.claude.com/docs/ja/pr-steward-security.md#requests-left-to-github’s-branch-rules)にプッシュできます。デフォルトブランチとリリースブランチに[ブランチルールを追加](#require-reviews-with-branch-rules)してください。アプリと、[セルフホスト環境のランナー](#run-pr-steward-in-a-self-hosted-environment)の Git ID は、それらのバイパスリストに含めないでください
* **ワークフローファイル**: アプリのインストールが[ワークフローへの書き込み権限を付与しているか](https://code.claude.com/docs/ja/pr-steward-security.md#pr-steward’s-github-access)を確認してください。この権限があると、PR Steward はワークフローファイルへの変更をプッシュできます。この権限がある場合、セッションはワークフローファイルを新しいブランチにプッシュでき、GitHub Actions はそのブランチで Actions シークレットを使ってそれを実行できます。デフォルトブランチとリリースブランチのブランチルールは、そのブランチには適用されません
* **環境と認証情報**: PR Steward の[環境](#choose-the-environment-pr-steward-runs-in)と[認証情報](#give-pr-steward-credentials-from-a-claude-tag-bundle)は、コードのビルドとテストに必要なものに限定してください。環境の[セットアップスクリプト](https://code.claude.com/docs/ja/cloud-environments.md#setup-scripts)は、Claude Code の起動前にプルリクエストのブランチ上で実行されることがあります。それがリポジトリの依存関係をインストールする場合、PR Steward が作業を開始する前に更新された依存関係のコードが実行される可能性があります

### PR Steward がトリガーする GitHub Actions ワークフローを確認する

PR Steward のプッシュや、PR Steward が追加・削除する[ラベル](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#what-pr-steward-adds-to-a-pull-request)は、GitHub Actions ワークフローをトリガーすることがあります。その場合、それらのワークフローが更新された依存関係を実行する可能性があります。

Dependabot を記載する前に、Actions シークレットと `GITHUB_TOKEN` の権限を確認してください。PR Steward がワークフローをトリガーした場合と Dependabot がトリガーした場合とでは、ワークフローが得るアクセス権が異なるためです。

* **Dependabot が実行をトリガーした場合、または誰かがその実行を再実行した場合**: ほとんどのイベントで、GitHub はデフォルトで読み取り専用の `GITHUB_TOKEN` と、[Actions シークレットの代わりに Dependabot シークレット](https://docs.github.com/en/code-security/reference/supply-chain-security/troubleshoot-dependabot/dependabot-on-actions)を与えます
* **PR Steward のプッシュまたはそのラベルのいずれかが実行をトリガーした場合**: その実行には、チームメイトがトリガーした実行と同じ `GITHUB_TOKEN` の権限と Actions シークレットが与えられます

`github.actor != 'dependabot[bot]'` のように、`github.actor` の条件を使って記載済みのボットに対するジョブをスキップしている場合、PR Steward がワークフローをトリガーすると、そのジョブが実行される可能性があります。そのジョブがアクセスできる範囲を確認してください。

### ボットに対して PR Steward をオンにする

リポジトリには最大 20 個のボットを記載できます。ボットとは、ログイン名が `[bot]` で終わる他のサービスのアカウントです。`claude[bot]` は除外してください。リストにこのアカウントが含まれていると、PR Steward はリスト全体を拒否します。手順 2 と 3 には [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) ロールまたは [Claude Ship Admin 権限](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)が必要です。

ボットに対して PR Steward をオンにするには、ボットを記載し、組織の設定を確認して、結果をテストします。

**1. .claude/skills/steward/SKILL.md にボットを記載する**

デフォルトブランチで、リポジトリに `.claude/skills/steward/SKILL.md` がなければ作成し、そのフロントマターに `steward:` ブロックを追加します。

次の例では、`renovate[bot]` を記載し、[支出上限](#spending-limit-for-pull-requests-from-bots)を設定しています。

```markdown theme={null}
---
name: steward
description: このリポジトリにおける PR Steward のハウスルール
user-invocable: false
disable-model-invocation: true
steward:
  bot_authors: ["bot:renovate"]
  max_usd_per_pr: 10
---
```

フロントマターはファイルの 1 行目から始める必要があります。各ボットは、`bot:` に続けて `[bot]` を除いたログイン名を記述します。ファイルに[すでにフロントマターがある](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository)場合は、`steward:` ブロックだけを追加します。

**2. リポジトリの Steward を On に設定する**

[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、リポジトリの横にある **Edit** をクリックします。PR Steward がボットのプルリクエストで、自ら、または誰かに依頼されたときに開始できるようにするには、**Steward** を **On** または **On (including drafts)** に設定します。どちらのオプションでも、PR Steward は人が作成した[対象となるプルリクエスト](https://code.claude.com/docs/ja/pr-steward.md#when-pr-steward-starts)でも自ら開始します。

**3. PR Steward が対象とする作成者を確認する**

**Edit** ダイアログを閉じます。**Claude Ship** ページで、**Steward** スイッチの下にある **Runs for** 設定を確認します。**Listed users only** になっている場合は、`renovate[bot]` などのボットのログイン名を記載ユーザーに追加します。

**4. ボットのプルリクエストの 1 つで PR Steward をテストする**

リポジトリにこれまで `steward:` ブロックがなかった場合は、それがデフォルトブランチに反映されてから最大 1 時間待ちます。その後、書き込みアクセス権を持つアカウントから、ドラフトではなく自動マージがオフになっている、ボットからのオープンなプルリクエストに `@claude steward` とコメントします。`claude-pr-steward-watching` ラベルと、**Claude PR Steward** という見出しのコメントが表示されます。

`claude-pr-steward-watching` ラベルが表示されない場合は、[ボットからのプルリクエストで PR Steward が開始されなかった](https://code.claude.com/docs/ja/pr-steward-troubleshooting.md#pr-steward-didn’t-start-on-a-pull-request-from-a-bot)を参照してください。

### ボットからのプルリクエストで PR Steward が開始されるタイミング

記載済みのボットのプルリクエストでは、最新のコミットでチェックが失敗またはタイムアウトすると、PR Steward が自ら開始します。チェックは、プルリクエストが作成、再オープン、レビュー準備完了としてマーク、またはプッシュされてから 24 時間以内に失敗またはタイムアウトする必要があります。

記載済みのボットからのプルリクエストでも、PR Steward が自ら開始しないものがあります。たとえば次のとおりです。

* **ボットに対して PR Steward をオンにした時点ですでにオープンだったプルリクエスト**: PR Steward はボットの次のプッシュ後に開始できます。より早く開始するには、`@claude steward` とコメントします
* **ドラフト**: **Steward** が **On (including drafts)** に設定されている場合を除き、レビュー準備完了としてマークします。チェックがすでに失敗している場合は、さらに `@claude steward` とコメントします
* **`github-actions[bot]` からのプルリクエスト**: `@claude steward` とコメントします
* **自動マージがオンになっているプルリクエスト**: [自動マージがオンになっているボットからのプルリクエスト](#pull-requests-from-bots-with-auto-merge-on)を参照してください

その他の原因については、[ボットからのプルリクエストで PR Steward が開始されなかった](https://code.claude.com/docs/ja/pr-steward-troubleshooting.md#pr-steward-didn’t-start-on-a-pull-request-from-a-bot)を参照してください。

### ボットからのプルリクエストの支出上限

記載済みのボットからの各プルリクエストには独自の支出上限があり、そのプルリクエストでの PR Steward のすべてのセッションが対象になります。`max_usd_per_pr` キーを設定した場合を除き、上限は \$10 です。このキーには 5 から 50 までの数値を指定します。キーの変更が適用されるまでには最大 5 分かかることがあり、次回 PR Steward がそのプルリクエストで開始されたときに反映されます。

上限に達すると、PR Steward はそのプルリクエストでの作業を停止し、その旨をコメントで伝えます。停止する前に支出が上限を超えることがあります。書き込みアクセス権を持つユーザーは、上限全額を使える状態で再び開始できます。

次のコストと上限も適用されます。

* **リポジトリの支出キャップと組織の上限**: [PR Steward の支出上限を設定する](#set-pr-steward’s-spend-limits)を参照してください。各セッションは、支出キャップとプルリクエストの上限の残額のうち、低い方で開始します
* **Code Review**: [プッシュのたびにレビューが実行される](https://code.claude.com/docs/ja/code-review-setup.md#set-when-reviews-run)場合、PR Steward のプッシュによってレビューが開始されることがあり、これには[独自のコスト](https://code.claude.com/docs/ja/code-review-costs.md)がかかります

### 自動マージがオンになっているボットからのプルリクエスト

GitHub の自動マージがオンになっている記載済みのボットのプルリクエストでは、誰かが読む前に GitHub が修正をマージする可能性があるため、PR Steward は自ら開始しません。書き込みアクセス権を持つユーザーは、`@claude steward` でそこで開始できます。

自動マージがオンのときに PR Steward が自ら開始できるようにするには、デフォルトブランチの `.claude/skills/steward/SKILL.md` で `steward:` の下に `allow_auto_merge: true` を追加します。キーを追加する前に PR Steward がプルリクエストをスキップしていた場合は、ボットにそのプルリクエストへ再度プッシュさせてください。

> [!WARNING]
>
> PR Steward による修正は、誰かが読む前にマージされることがあります。たとえば次のような場合です。
>
> * `allow_auto_merge: true` を設定している
> * 自動マージがオンになっているプルリクエストで、ユーザーが PR Steward を開始した
> * PR Steward が開始した後に自動マージがオンにされた
> * ボットが自身のプルリクエストをマージする
>
> 修正に事前のレビューが必要かどうかは、[ブランチルール](#require-reviews-with-branch-rules)によって決まります。

### ボットからのプルリクエストで PR Steward を停止する

ボットのプルリクエストで PR Steward が開始されないようにするには、デフォルトブランチの `.claude/skills/steward/SKILL.md` にある `bot_authors` リストからボットを削除します。変更が適用されるまでには最大 5 分かかることがあります。

PR Steward は、すでに `claude-pr-steward-watching` ラベルが付いているプルリクエストでは作業を続けます。それらのプルリクエストのいずれかで停止するには、ラベルを削除するか、[`@claude stop` とコメント](https://code.claude.com/docs/ja/pr-steward-pull-requests#start-or-stop-pr-steward-on-one-pull-request)します。

## PR Steward の支出を管理する

[使用クレジットがオフになっている間も課金は継続されます](https://code.claude.com/docs/ja/claude-ship.md#how-each-claude-ship-agent-is-billed)。

### PR Steward の支出額を確認する

リポジトリにおける PR Steward の推定支出額を確認するには、そのリポジトリの **Edit** ダイアログを開きます。過去 30 日間の組織全体の推定合計を確認するには、[claude.ai/analytics/pr-steward](https://claude.ai/analytics/pr-steward) に移動します。

### PR Steward の支出上限を設定する

月間上限は、[**Organization settings > Usage**](https://claude.ai/admin-settings/usage) の **Services** にある **PR Steward** の行で変更します。この行は、初めて PR Steward をオンにした後に表示されます。リポジトリの支出上限額または[月間支出上限](https://code.claude.com/docs/ja/code-review-costs.md#set-a-monthly-spend-limit-for-a-repository)は、そのリポジトリの **Edit** ダイアログで変更します。PR Steward が上限に達したら、プルリクエスト上の PR Steward のコメントを確認してください。

* **PR Steward の月間上限、または組織の使用クレジット上限**：PR Steward は一時停止します。使用クレジットで再び支払えるようになると、次回のプッシュまたはコメント時に再開します
* **リポジトリの月間支出上限**：PR Steward は、各プルリクエストで動きのない期間が続いた後、そのプルリクエストでの作業を一時停止します。それまでは、新しいプッシュやコメントへの対応も含めて作業を続けます。[セルフホスト環境](#run-pr-steward-in-a-self-hosted-environment)では、PR Steward は一時停止ではなく停止し、書き込みアクセス権を持つ人が再び開始する必要があります。どちらの場合も、先に支出が上限を超えることがあります
* **支出上限額**：PR Steward はそのプルリクエストでの作業を停止します。停止する前に支出が上限額を超えることがあります。書き込みアクセス権を持つ人が、上限額を全額リセットした状態で再び開始できます。PR Steward が 1 つのプルリクエストで約 1 週間を超えて作業すると、新しい[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を開始することがあり、その場合は上限額が再び全額適用されます
* **ボットのプルリクエストに対する上限**：[ボットからのプルリクエストの支出上限](#spending-limit-for-pull-requests-from-bots)を参照してください

リポジトリの月間支出上限に達すると、PR Steward はそのリポジトリで新たなプルリクエストの作業を開始しません。上限を引き上げるか、その月の支出がリセットされると、一時停止中の PR Steward は次回のプッシュまたはコメント時に再開します。[プロモーションクレジット](https://code.claude.com/docs/ja/claude-ship.md#how-each-claude-ship-agent-is-billed)でまかなわれる作業は、その上限を超えても継続されます。

支出できる使用クレジットが残っていない場合、PR Steward は開始せず、**Claude Ship** ページに **Steward cannot start on pull requests** と表示されます。**Usage** ページで使用クレジットを追加するか、上限を引き上げてください。

## PR Steward のプッシュで Code Review をスキップする

レビュー回数を減らして費用を抑えるには、**Skip reviews of Steward's own pushes** スイッチを使って、[Code Review](https://code.claude.com/docs/ja/code-review.md) に PR Steward のプッシュをスキップさせることができます。デフォルトでは、これらのプッシュのたびに[課金対象のレビュー](https://code.claude.com/docs/ja/code-review-costs.md#how-often-reviews-run)が開始される可能性があります。

> [!WARNING]
>
> これらのレビューをスキップすると、必須の **Claude Code Review** チェックは引き続きパスするため、PR Steward のコミットがレビューされないままマージされる可能性があります。スキップする前に、[ブランチルールで各プッシュ後の承認を必須にしてください](#require-reviews-with-branch-rules)。[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) を使用している場合は、[ポリシーが人によるレビューなしのマージを許可しているかどうか](https://code.claude.com/docs/ja/approvals-github-rules.md#merges-without-human-review)も確認してください。

Code Review と PR Steward の両方がオンの状態で、[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、次のいずれかの場所で **Skip reviews of Steward's own pushes** スイッチをオンにします。

* **組織全体の場合**: **Steward** スイッチの下にあります。
* **1 つのリポジトリの場合**: リポジトリの横にある **Edit** をクリックします。リポジトリでの選択は組織の設定を上書きします。

Code Review が PR Steward のプッシュをスキップすると、チェック実行のタイトルは **Code review skipped: PR Steward's own push** になります。スキップされたコミットをレビューするには、[`@claude review`](https://code.claude.com/docs/ja/code-review-pull-requests#comment-commands) とコメントします。

### PR Steward のプッシュ後にも実行される可能性があるレビュー

**Skip reviews of Steward's own pushes** スイッチがオンでも、PR Steward からのプッシュによって課金対象のレビューが開始される場合があります。例:

* **レビューが進行中の場合**: プルリクエストのレビューがキューに入っているか実行中のときに PR Steward がプッシュした場合
* **他のユーザーのコミットが未レビューの場合**: 他のユーザーがプッシュし、Code Review がまだレビューを完了していないコミットの上に PR Steward がプッシュした場合

### Code Review が PR Steward のプッシュをスキップした後の Claude Approvals

Claude Approvals ポリシーの条件で Code Review の結果を使用している場合、Approvals はスキップされたレビューに対していくつかの方法で対応できます。例:

* ポリシーの [`reuse`](https://code.claude.com/docs/ja/approvals-policy#reuse) キーで保持されている結果など、以前のレビューの結果を使用します。この場合、Code Review がスキップしたコミットでも **Claude Approvals** チェックがパスすることがあります。
* 自ら課金対象のレビューを開始します。
* **Claude Approvals** チェックを失敗させます。ポリシーに新しい結果を与えるには、`@claude review` とコメントします。

## PR Steward のビルド環境をセットアップする

コードのビルドとテストにより多くのものが必要な場合は、PR Steward 用の環境を選択します。

### PR Steward を実行する環境を選択する

セットアップスクリプト、環境変数、または異なるネットワークアクセスを追加するには、[組織共有環境](https://code.claude.com/docs/ja/cloud-environments.md#organization-shared-environments)を使用します。**Claude Ship** ページで、**Where it runs** の下にある **Default environment** を選択します。1 つのリポジトリでこれを上書きするには、**Edit** ダイアログで **Environment** の横にある **Change** をクリックします。

どちらも設定されていない場合、PR Steward は組織の[デフォルト環境](https://code.claude.com/docs/ja/cloud-environments.md#the-default-environment)を使用できます。そのデフォルト環境が[セルフホスト](#run-pr-steward-in-a-self-hosted-environment)の場合は、**Where it runs** でその環境または別の環境を PR Steward 用に選択してください。選択するまでは、プルリクエストに [PR Steward が開始されていないというコメント](https://code.claude.com/docs/ja/pr-steward-troubleshooting.md#pr-steward-posted-a-comment-that-says-why)が投稿されることがあります。組織にデフォルト環境がない場合、PR Steward はセットアップスクリプトも環境変数もない Anthropic ホスト環境で実行されます。

### セルフホスト環境で PR Steward を実行する

PR Steward を実行する環境として、[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)を選択できます。そのランナーには Claude Code v2.1.317 以降が必要です。

> [!NOTE]
>
> [2027 年 2 月 16 日](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#when-the-fallback-ends)以降、PR Steward を実行するには、ランナーに Claude Code v2.1.345 以降が必要です。その日付までに、[auto モード用にランナーを更新する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#update-runners-for-auto-mode)の手順に従ってください。PR Steward の最小バージョン以上を維持するには、Claude Code の新しいリリースが公開されるたびに[ランナーをアップグレード](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#pin-the-version)してください。
>
> ランナーで [`CLAUDE_CODE_AUTO_MODE_SERVER`](https://code.claude.com/docs/ja/env-vars) を `0` に設定している場合は、プロキシやゲートウェイが [auto モードのサーバーレビューをそのまま転送する](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#make-the-session-eligible)ことを確認してから、この変数を削除してください。これは一時的な設定です。

[承認とマージに関する制限](https://code.claude.com/docs/ja/pr-steward-security.md#limits-on-approvals-and-merges)は、Anthropic ホストのセッションについてのみ記載されています。[Anthropic 管理の git](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) を使用していないランナーでは、PR Steward はランナー自身の git 認証情報でプッシュします。

> [!WARNING]
>
> セルフホスト環境では、Claude は[セッションが読み取れる任意の GitHub 認証情報](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)を使用して GitHub に直接アクセスできます。この方法で行われた承認を Anthropic のサービスが拒否することはできません。GitHub は、その承認を必須の承認数にカウントすることがあります。

セルフホスト環境では、PR Steward はランナーからも、ランナーがチェックアウトしたプルリクエストからも、`CLAUDE.md` やルールファイルを読み込みません。[管理された `CLAUDE.md`](https://code.claude.com/docs/ja/memory#deploy-organization-wide-claude-md) も読み込みません。PR Steward に従わせたい内容は、[リポジトリのデフォルトブランチ](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository)に配置してください。

### Claude Tag バンドルから PR Steward に認証情報を渡す

プライベートパッケージレジストリのログインなどの認証情報を PR Steward に渡すには、その認証情報を [Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)に保存し、PR Steward に対してそのバンドルをオンにします。[セルフホスト環境](#run-pr-steward-in-a-self-hosted-environment)では、PR Steward は[セルフホスト Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を経由する場合にのみバンドルを使用できます。Agent Proxy の背後での PR Steward のプッシュについては、[セルフホスト Agent Proxy の背後での Git と GitHub の制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#git-and-github-limits-behind-a-self-hosted-agent-proxy)を参照してください。

バンドルに認証情報を追加するには、[Claude Tag をセットアップ](https://claude.com/docs/claude-tag/admins/setup-overview)し、[バンドルを作成](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle)します。

> [!WARNING]
>
> PR Steward は無人で動作し、[他の人が書いたプルリクエストのテキストを読み取る](https://code.claude.com/docs/ja/pr-steward-security.md#pr-steward’s-session-environment)ため、そのテキストによって認証情報の使い方が誘導される可能性があります。[各認証情報を制限](https://claude.com/docs/claude-tag/admins/add-connections#limit-access-to-specific-resources)し、コードのビルドとテストに必要なホストと権限のみに絞ってください。

PR Steward に対してバンドルをオンにすると、そのスイッチはバンドル内のすべての認証情報に適用され、組織内で PR Steward が作業するすべてのプルリクエストが対象になります。

PR Steward に対してバンドルをオンにするには:

**1. バンドルを開く**

[**Organization settings > Claude Tag**](https://claude.ai/admin-settings/claude-tag) に移動し、**Bundles** タブを選択して、バンドルを開きます。

**2. バンドルで PR Steward をオンにする**

**Where it applies** で、**PR Steward** 行のスイッチをオンにし、**Save changes** をクリックします。

PR Steward セッション内のインストールやテストが、次のテキストで始まる 403 で失敗することがあります:

```text wrap theme={null}
denied by policy: this host's bundle of logins and rules isn't turned on for PR Steward
```

PR Steward がコードのビルドやテストにそのホストを必要とする場合は、そのホストの認証情報を保持しているバンドルで **PR Steward** スイッチをオンにしてください。2 つのスイッチは別々であるため、**Everywhere** がオンになっているバンドルでもこの操作が必要になることがあります。バンドルに PR Steward が必要とする以上のものが含まれている場合は、その認証情報のみを含む[バンドルを作成](https://claude.com/docs/claude-tag/admins/add-connections#create-a-bundle)し、そのバンドルで PR Steward をオンにしてください。

## PR Steward をオフにする

PR Steward をオフにすると、新たなプルリクエストでの開始を停止できます。オフにした後も、すでに `claude-pr-steward-watching` ラベルが付いているプルリクエストでは、しばらくの間動作を続けます。1 人の作成者に対してオフにした場合、その期間は約 1 週間になることがあります。

それらのプルリクエストでも PR Steward を停止するには、まず変更の対象となるプルリクエストからラベルを削除してください。

その後、**Claude Ship** ページで PR Steward をオフにします。

| PR Steward をオフにする対象 | 操作 |
| :- | :- |
| 組織 | **Steward** スイッチをクリックする |
| 1 つのリポジトリ | リポジトリの横にある **Edit** をクリックし、**Steward** を **Off** に設定する |
| 1 人の作成者 | その人の GitHub ユーザー名を **Excluded users** に追加する |

先にオフにした場合は、GitHub 組織が複数の Claude 組織にリンクされている場合を除き、後からラベルを削除して PR Steward を停止してください。

## 次のステップ

* [PR Steward を使って作業する](https://code.claude.com/docs/ja/pr-steward-pull-requests.md)
* [PR Steward がアクセスできる範囲](https://code.claude.com/docs/ja/pr-steward-security.md)
