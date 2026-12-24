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

# /ship と /steward でプルリクエストをマージ可能な状態にする

> `/ship` を実行すると、プルリクエストを開いてレビューを受け、Claude にフィードバックと失敗したチェックへの対応を任せられます。開いているプルリクエストでレビューを省略するには `/steward` を実行します。

`/ship` は、ブランチにプルリクエストがない場合に、変更のプルリクエストを開く Claude Code コマンドです。Claude は変更をレビューし、フィードバックと失敗したチェックに対応して、マージできる状態に仕上げる手助けをします。

`/ship` は GitHub、GitLab、Bitbucket、Azure DevOps で動作します。GitLab ではプルリクエストをマージリクエストと呼びます。始めるには、パブリックホストまたは[自社のサーバー](#connect-a-self-hosted-server)で [`/ship` をセットアップ](#set-up-%2Fship-and-%2Fsteward)します。

`/ship` と入力すると、変更は次の手順を経ます。

![/ship と入力した後に起こることを示す図。セッション内で Claude Code がプルリクエストを開き、/code-review でレビューします。続いてウォッチが始まります。Claude はブランチに修正をプッシュし、チェック、コメント、コンフリクトに対応します。プルリクエストの準備ができたら、ユーザーがマージします。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/ship-flow.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=821ce37cf6a0fe5206f2e6714c6a866c)

1. **プルリクエスト**: `/ship` はユーザーとして[作業をコミットし、ブランチをプッシュし、プルリクエストを開く](#what-%2Fship-commits-and-pushes)ことができます
2. **レビュー**: Claude が [`/code-review`](https://code.claude.com/docs/ja/code-review-local) で変更をレビューします
3. **ウォッチ**: Claude は Claude Code セッションからプルリクエストを継続的に確認します。失敗したチェック、マージコンフリクト、レビュアーのコメント、自身のレビューでの指摘事項に対応し、修正をプッシュします。この継続的な作業をウォッチと呼びます
4. **マージ**: プルリクエストの準備ができたら、自分でマージします

## /ship と /steward を使う場面

変更が完成したら `/ship` を使い、開いているプルリクエストでレビューをスキップするには [`/steward`](#start-a-watch-with-%2Fsteward) を使います。どちらもセッション内で実行されるため、その作業はプランの使用量または API の課金にカウントされます。

Claude Code には、レビューと修正のためのその他の機能もあります。

| 目的 | 使用するもの |
| :- | :- |
| レビューのみ | [`/code-review`](https://code.claude.com/docs/ja/code-review-local) |
| フィードバックが届くたびに、クラウドセッションから修正する | [Auto-fix](https://code.claude.com/docs/ja/claude-code-on-the-web.md#auto-fix-pull-requests) または `/autofix-pr` |
| リポジトリ全体を対象とし、組織に請求されるエージェント | [Claude Ship](https://code.claude.com/docs/ja/claude-ship.md) |

## /ship と /steward をセットアップする

どちらのコマンドもローカルクローンで実行します。まず次の要件を確認してください。

* **Claude Code**: GitHub の場合は v2.1.333 以降、その他のホストの場合は v2.1.348 以降を使用します。`/ship` が見つからない場合は、[セッションで /ship が使用できない](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#%2Fship-isn’t-available-in-your-session)を参照してください
* **git**: 2.38 以降。ネイティブ Windows では、[ウォッチ](#what-claude-does-during-a-watch)に [Git for Windows](https://code.claude.com/docs/ja/setup.md#install-on-native-windows) と Claude Code v2.1.339 以降が必要です
* **権限モード**: Claude に無人で作業させたい場合は、[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を選択します。[Manual モードと `acceptEdits` モード](https://code.claude.com/docs/ja/permission-modes#available-modes)では、Claude はプロンプトごとに待機します。plan モード、`bypassPermissions` モード、[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)では、ウォッチは開始されません

> [!WARNING]
>
> ウォッチは、ベースブランチにマージできる人とブランチにプッシュできる人の全員を信頼できる場合にのみ実行してください。それらの誰もが、ユーザーの認証情報を使ってユーザーのコンピューター上でプログラムを実行できます。

### 変更を準備する

`/ship` は、新規ファイルを含む未コミットの変更をすべてコミットし、未プッシュのコミットをプッシュできます。入力する前に、次の手順を実行してください。

1. シェルで `git status` を実行し、プルリクエストに含めたくないファイルごとに `git stash push -u -- <file>` を実行します。ウォッチが終了した後、`git stash pop` でそれぞれを元に戻せます。準備ができていないコミットは別のブランチに移動します。
2. `/ship` は `.env` などのファイル名しか確認しないため、ファイルの中身にシークレットが含まれていないか確認してください。`Read(./notes.txt)` などの拒否ルールでは、ファイルをコミットから除外できません。
3. パブリックリポジトリでは `/ship` はコミットしないため、デフォルトブランチ以外のブランチで自分で変更をコミットしてください。
4. リモートが複数ある GitLab、Bitbucket、または Azure DevOps のクローンでは、[新しいブランチを自分でプッシュ](#open-a-pull-request-yourself)してください。

### コードホストにサインインする

`/ship` がプルリクエストを開けるようにするには、ホストに一度サインインします。

> [tab] GitHub
>
> [GitHub CLI](https://cli.github.com) 2.63 以降をインストールし、シェルで `gh auth login` を実行します。GitHub Enterprise の場合は、`--hostname <host>` を追加します。

> [tab] gitlab.com、bitbucket.org、または Azure DevOps
>
> Claude API キー、Amazon Bedrock などのクラウドプロバイダー、Claude apps ゲートウェイ、または HIPAA 対応の組織を使用している場合、`/ship` は[代わりにプッシュしません](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#your-session-has-a-limited-watch)。
>
> それ以外の場合は、HTTPS と SSH のどちらのリモートでも、保存済みのサインイン（通常はトークン）が必要です。
>
> 1. `/ship` と入力します。ホストが受け付けるサインインが git にすでにある場合、`/ship` はすぐに[コミット、プッシュし、プルリクエストを開く](#run-%2Fship-on-a-finished-change)ことができます。
> 2. `/ship` がトークンを作成して保存する手順を表示した場合は、別のターミナルでその手順に従います。GitLab では、`api` スコープを持つパーソナルアクセストークンを作成します。Claude のレビューが完了するのを待ってから、同じコマンドをもう一度入力します。
>
> 代わりに **Sign in to Bitbucket** や **Sign in to gitlab.com** などのダイアログが表示された場合は、そこに記載されているトークンを作成し、ダイアログに貼り付けます。
>
> bitbucket.org と Azure DevOps では、Claude はチームメイトのコメントをスキップすることがあります。プライベートリポジトリでは、[それらを許可](#add-a-reviewer-or-a-review-bot)できます。

### セルフホストサーバーを接続する

自社の GitLab または Bitbucket Data Center サーバーを接続できます。これは、[Claude API キー、クラウドプロバイダー、Claude apps ゲートウェイ、または HIPAA 対応の組織](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#your-session-has-a-limited-watch)では機能しません。GitHub Enterprise の場合は、[`gh` でサインイン](#sign-in-to-your-code-host)してください。

> [!WARNING]
>
> 信頼できるサーバーのみを接続してください。Claude Code は、git がそのサーバー用に保存しているパスワードまたはトークン、あるいはユーザーがサインインダイアログに貼り付けたトークンをサーバーの Web API に送信します。これを止めるには、`~/.claude.json` の `codeHostReads` の下にある `yes` を `no` に変更します。

サーバーを接続するには、Claude Code CLI で次の手順を実行します。

1. `/ship` はコミットとプッシュまで進むため、[変更を準備](#get-your-change-ready)します。
2. `/ship https://git.example.com/team/app` のように、リポジトリのページのアドレスを付けて `/ship` と入力します。
3. Claude Code がサーバーについて尋ねてきたら（この時点または次の手順の後）、**Yes** を選択します。あらかじめ選択されている回答では、`/ship` 自身によるコミットとプッシュがスキップされます。
4. ダイアログでトークンを求められた場合は、トークンを作成してそこに貼り付けます。`/ship` がトークンを作成して保存する手順を表示した場合は、別のターミナルでその手順に従い、Claude のレビューが完了した後で同じ `/ship` コマンドをもう一度入力します。

Azure DevOps Server、Gitea、またはサブパス配下の GitLab では、[プルリクエストを自分で開いて](#open-a-pull-request-yourself)ください。そこでのウォッチはコンフリクトを解決してプッシュできますが、チェックやコメントは確認できません。

### コードホストによる違い

次の表は、ホストによって異なる点を示しています。

| 項目 | GitHub | GitLab、Bitbucket、Azure DevOps |
| :- | :- | :- |
| コミット、プッシュ、返信を利用できるユーザー | `/ship` を利用できる全員 | Claude API キーを使用している場合や [HIPAA 対応の組織](https://code.claude.com/docs/ja/hipaa-setup.md)では利用できません。[Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)や、Amazon Bedrock などの[クラウドプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)経由ではまだ利用できません。これらのセッションでは、レビューと[制限付きのウォッチ](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#your-session-has-a-limited-watch)を利用できます |
| ユーザー自身のほかに、Claude が対応するコメントの投稿者 | 書き込みアクセス権を持つユーザー、および github.com 上の Claude のボット | GitLab: Developer ロール以上のユーザー。Bitbucket: デフォルトのレビュアー、および Data Center ではプッシュできるユーザー。Azure DevOps: ブランチポリシーで必須レビュアーとして個別に指定されたユーザー |
| 失敗したチェック | Claude は GitHub Actions のログを読み、失敗したジョブを再実行します | Claude がログを読めるのは GitLab CI/CD、Bitbucket Pipelines、Azure Pipelines のみです。一部の GitLab ジョブと Azure のビルドを再実行できます |
| フォークからのプルリクエスト | [親リポジトリのリモート](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#github-enterprise-and-forks)を追加します。そこにプッシュできない場合、ウォッチは他のユーザーがコメントまたはレビューするまでしか実行されません | Claude はそのチェックやコメントを確認できません。`/ship upstream/main` のようにベースを指定します |
| 別のベースブランチ | プルリクエストを自分で開きます | `/ship origin/develop` のように、毎回指定します |
| `git push` に対する ask ルール、またはシェルコマンドに対する管理フック | ターミナルでは、`/ship` は引き続きコミットとプッシュを行います | ターミナルでは、`/ship` はコミットとプッシュをユーザーに任せます |
| [サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)が有効な場合 | ターミナルでは、HTTPS リモートを使用します | ターミナルでは、auto モードと HTTPS リモートを使用します。管理者の[ロックされたドメインリスト](https://code.claude.com/docs/ja/settings-reference.md#sandbox-network-allowmanageddomainsonly)によってプッシュが止められることがあります |

## /ship または /steward を実行する

ターミナルでクローン内の Claude Code を開き、プロンプトで `/ship` または `/steward` と入力します。

### 完成した変更に対して /ship を実行する

Claude と一緒に変更を行った場合は、同じセッションを使用してください。Claude はセッションの会話からコミットメッセージを書くためです。プルリクエストを閲覧できる人は誰でもそのメッセージを読めます。

> [!NOTE]
>
> Enter を押すと、`/ship` はユーザーとして[作業をコミットし、ブランチをプッシュし、プルリクエストを開く](#what-%2Fship-commits-and-pushes)ことができます。コミットの前と、プッシュの前にもう一度、`(esc to cancel)` で終わる行がこれから何が起こるかを示します。キャンセルするには、`/ship` が自動的に続行する前に、数秒以内に `Esc` を押します。

プッシュの前にキャンセルした場合でも、`/ship` が作成したコミットは残ります。ファイルを保持したままコミットを取り消すには、シェルで `git reset HEAD~1` を実行します。

### /ship がコミットおよびプッシュする内容

`/ship` はレビューの前に、変更をコミットし、ブランチをプッシュし、プルリクエストを開くことができます。デフォルトブランチ上では、新しいブランチを作成し、チェックアウトをそのブランチに切り替えます。

次の場合、`/ship` は異なる動作をします。

* **ブランチに他の人のプルリクエストが開いている**: `/ship` 自体は作業をコミットもプッシュもしません
* **未コミットのファイルの名前がシークレットを示唆している（`.env` など）**: 公開されていないリポジトリでは、`/ship` 自体は何もコミットもプッシュもしません
* **ブランチに自分のプルリクエストがすでに開いている**: `/ship` はそのプルリクエストにコミットしてプッシュできます。[一部のケース](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#your-pull-request-is-already-open)では、変更をコミットしません。bitbucket.org では、そのプッシュがレビューの前にマージされる可能性があるため、先に自動マージをオフにしてください
* **リポジトリが公開されている**: `/ship` は変更をコミットしません。ターミナルでは、デフォルトブランチ以外のブランチ上のコミットをプッシュし、プルリクエストが開いていない場合はプルリクエストを開きます

その後ウォッチが開始される場合、未プッシュのコミットは [Claude の次のプッシュで一緒にプッシュされる場合があります](#keep-working-while-a-watch-runs)。その他のケースについては、[/ship が何もコミットまたはプッシュしなかった](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#%2Fship-committed-or-pushed-nothing)を参照してください。

### 自分でプルリクエストを開く

ドラフト、フォーク、またはリポジトリのプルリクエストテンプレートを使用する場合や、`/ship` が代わりにプッシュしない場合は、次の手順に従います。

1. デフォルトブランチ以外のブランチに作業をコミットし、シェルで `git push -u origin <branch>` を実行します。
2. ホスト上でプルリクエストを開きます。
3. Claude Code のプロンプトで `/ship` と入力するか、Claude がすでに変更をレビューしている場合は `/steward` と入力します。

### /steward でウォッチを開始する

レビューを省略してウォッチを開始するには、自分の開いているプルリクエストのブランチをチェックアウトし、Claude Code のプロンプトで `/steward` と入力します。ウォッチを放置する前に、[ウォッチを実行する場所を決める](#decide-where-to-run-a-watch)を参照してください。

`/steward` は、組織が設定するエージェントである [PR Steward](https://code.claude.com/docs/ja/pr-steward.md) とは別のものです。プルリクエストに PR Steward のラベルが付いている場合は、ウォッチを開始する前に [PR Steward から引き継いでください](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#your-pull-request-or-branch-isn’t-ready-for-a-watch)。

### VS Code または Desktop アプリで /ship を実行する

[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)と Desktop アプリの [Code タブ](https://code.claude.com/docs/ja/desktop.md)では、`/ship` はコミットとプッシュの前に、ユーザーの回答を待つカードを表示することがあります。

* **Allow**: `/ship` が[コミットし、プッシュし、プルリクエストを開き](#what-%2Fship-commits-and-pushes)、その後 Claude が変更をレビューします
* **Deny**: `/ship` はレビューなしで終了します。すでに実行中のウォッチは続行します
* **Allow, and don't ask again**: VS Code ではこのオプションが表示されることがあります。`/ship` は **Allow** と同様に続行し、リポジトリの `Ship` 許可ルールを[ユーザー設定](https://code.claude.com/docs/ja/settings.md#settings-files-and-who-they-affect)に保存します。Claude Code v2.1.347 以降が必要です

再度確認されるようにするには、[`/permissions`](https://code.claude.com/docs/ja/permissions#manage-permissions) で `Ship` ルールを削除します。

VS Code と Desktop アプリでは、公開リポジトリの場合やサンドボックス化がオンになっている場合など、[一部のケース](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#%2Fship-committed-or-pushed-nothing)で、`/ship` はカードと独自のコミットおよびプッシュを省略します。

## ウォッチ中に Claude が行うこと

ウォッチとは、`/ship` のレビュー後、または `/steward` と入力したときに始まる、プルリクエストに対する Claude の継続的な作業です。Claude はユーザーのサインインを使用するため、Claude の作業はユーザーの名前で表示されます。

auto モードでは、Claude は確認せずに次のアクションを実行できます。

* レビューの指摘事項のうち、問題があると判断したものに対応する
* レビューをまとめたコメントを 1 件投稿する
* ブランチにコミットをプッシュする
* コンフリクトを解決するためなどに、ベースブランチをユーザーのブランチにマージする
* 失敗したチェックに対応し、[ほとんどのホストでは](#what-differs-by-code-host)失敗したチェックを再実行する
* レビューコメントに返答し、スレッドを解決し、GitHub ではレビューを再リクエストする

チェックが通り、コメントへの返答が済むと、Claude はセッション内でその旨を伝えることができます。プルリクエストは自分でマージしてください。何がマージできるかは、ユーザーの権限とリポジトリのブランチルールによって異なります。

### レビュアーまたはレビューボットを追加する

Claude は、ユーザー自身からのコメントと、[デフォルトでは一部のレビュアーからのコメント](#what-differs-by-code-host)に対応します。[信頼する](#whose-comments-to-trust)他のレビュアーやボットを追加できます。

* **レビューボット**: `/steward +my-lint-bot` のように、`/steward +` に続けてボットの[名前](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#claude-skips-a-review-bot’s-comments)を入力します
* **非公開の bitbucket.org または Azure DevOps リポジトリのレビュアー**: ユーザーが許可するまで、Claude はそのレビュアーのコメントをスキップすることがあります。その人をレビュアーとして追加します。その人がコメントした後、`/steward` と入力し、`Let Claude act on this reviewer's comments` に yes と答えます。回答は `~/.claude.json` の `codeHostReviewers` で変更できます

### ウォッチの実行中に作業を続ける

ウォッチの実行中は、セッションを開いたままにし、コンピューターをスリープさせず、プルリクエストのブランチをチェックアウトしたままにしてください。Claude はユーザーと同じチェックアウト内のファイルを編集します。

* **次の変更を始めるには**: リポジトリの 2 つ目のクローンなど別のフォルダーで作業し、そこで別の Claude Code セッションを開きます
* **自分のコミットをプッシュするには**: `git push origin <branch>` のように、リモートとブランチを指定します。`git push -u` や `git branch -u` などで git の設定を変更すると、ウォッチは終了します
* **プッシュしていないコミット**: Claude の次のプッシュで一緒にプッシュされる可能性があります
* **未コミットの作業**: Claude は作業中のファイルを編集でき、それをコミットすることもできます。Claude がユーザーからのメッセージなしで動作する場合、Claude Code は Claude からの `git stash`、`git reset`、`git checkout`、`git add -A`、`git commit -a` の各コマンドを拒否します

### 先に Claude に確認してもらう

Claude が `/ship` のレビューの指摘事項やレビュアーのコメントに対応する前にそれらを確認するには、レビューの実行中に次のようなメッセージを送信します。

```text theme={null}
From now on, don't push code changes or reply to reviewers without asking me first. Show me the review findings and wait.
```

このメッセージは Claude への依頼であり、Claude Code がそれを強制するわけではありません。

### リポジトリでのウォッチの指示を保存する

どのチェックが重要か、テストをどう実行するかを Claude に伝えるには、リポジトリの最上位フォルダーの `.claude/skills/steward/SKILL.md` に指示を保存します。[PR Steward も同じファイルを読み](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository)、そのセクションに例があります。

Claude は何かをインストールまたはダウンロードする行をスキップすることがあり、[ウォッチ中に Claude Code がブロックするもの](#what-claude-code-blocks-during-a-watch)は変わりません。ウォッチの実行中にユーザー自身がファイルを追加または編集すると、ウォッチは終了します。

## ウォッチを確認、停止、再開する

[ウォッチ](#what-claude-does-during-a-watch)はセッション内で実行されるため、Claude Code のプロンプトで確認や停止を行います。

### ウォッチが実行中かどうかを確認する

ターミナルで、Claude Code のプロンプトに `/tasks` と入力します。レビューが完了し、Claude がアイドル状態の間、実行中のウォッチは名前が `/steward --tend` で始まるスケジュールタスクとして一覧に表示されます。

### ウォッチが終了する条件

ウォッチが終了したら、`Stopped watching` で始まる行を探します。[ウォッチが停止した](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#a-watch-stopped)に、その行が示す理由の一覧があります。

次のような場合にウォッチは終了します。

| 場所 | ウォッチを終了させるもの |
| :- | :- |
| プルリクエスト上 | マージまたはクローズされた、[PR Steward](https://code.claude.com/docs/ja/pr-steward.md) がラベルを付けた、または 7 日が経過した。チェックやコメントを確認できないウォッチは、クローズした後も継続することがある |
| キーボード | ターミナルで、プロンプトで、または Claude の作業中に `Esc` または `Ctrl+C` を押した。1 回押すだけで、確認なしにウォッチが終了することがある。Desktop アプリで Claude を停止した場合も終了することがある |
| チェックアウト内 | 別のブランチをチェックアウトした、または git の設定を変更した |
| セッション内 | セッションが終了した、別のウォッチまたはタスク付きの `/loop` を開始した、`/clear`、`/resume`、`/branch` を実行した、または Claude が次にプルリクエストを確認するときにセッションが plan モードになっていた |
| 失敗後 | エラー、拒否したプロンプト、または使用制限により早期に終了することがある |

### ウォッチを停止または再開する

ウォッチを終了するには、ウォッチを実行しているセッションの Claude Code プロンプトで `/ship stop` と入力します。入力時に Claude が作業中の場合、ウォッチは現在のターンが終わった時点で終了するため、そのターンで Claude がプッシュまたは投稿したものはプルリクエストに反映されます。ターンも停止するには、`Esc` を押します。

ウォッチを再開するには、指定したベースブランチやボットがあればそれも付けて、[`/steward`](#start-a-watch-with-%2Fsteward) と入力します。

## ウォッチを実行する場所を決める

[ウォッチ](#what-claude-does-during-a-watch)中、Claude はユーザーのサインインで作業します。

### ウォッチ中に Claude Code がブロックするもの

Claude がユーザーからのメッセージなしで動作する場合、Claude Code は、プルリクエストをマージする、承認する、自動マージをオンにする、または強制プッシュする、Claude による直接の `gh` と `git` のコマンドをブロックします。

そのような場合、Claude Code はさらに、Claude の `gh` と `git` のコマンドを短いリストに制限し、コネクタ、`WebFetch`、`WebSearch` など、ウォッチに不要なツールを拒否します。これらの制限を確認するには、ウォッチの実行中に `/ship terms` と入力します。

> [!WARNING]
>
> ウォッチはユーザーの `gh` と `git` のサインインを使用するため、リポジトリのブランチルールで他者の承認なしにユーザーがマージできるプルリクエストであれば、マージしてしまう可能性があります。[ウォッチがマージにつながる場合](#when-a-watch-can-lead-to-a-merge)を参照してください。権限ルールやフックなど、セッション内の設定によって、[コマンドが制限をすり抜ける](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#messages-during-a-watch)ことがあります。

### ウォッチがコンピューター上で実行するコード

ウォッチ中、次の各ソースからのコードが、ユーザーの認証情報でコンピューター上で実行される可能性があります。

| ソース | 何が起こるか |
| :- | :- |
| ベースブランチ | Claude はベースブランチをユーザーのブランチにマージできます。これには自動的に実行されるスクリプトも含まれます |
| 他の人によるブランチへのプッシュ | Claude はそれらをマージするよう指示されています |
| テストなど、ブランチのプログラム | Claude がそれらを実行します。それらはユーザーの認証情報でマージや強制プッシュを行えます。Claude Code は、セッションの権限モードのもとで、それらを起動するコマンドのみをチェックします |
| Claude Code のフック | 確認なしで実行され、Claude が編集したファイルを実行することもあります |
| [`.claude/skills/steward/SKILL.md`](https://code.claude.com/docs/ja/pr-steward-pull-requests#save-pr-steward-instructions-for-everyone-in-a-repository) | チェックアウトにこのファイルがあれば、Claude はそれに従います。リポジトリにマージできる人なら誰でもこのファイルに書き込めます |

ベースブランチや他の人のプッシュをマージすると Claude Code の設定、`.mcp.json`、または git の設定ファイルが変更されることを Claude Code が検出した場合、Claude はそのマージをユーザーに任せます。

### 誰のコメントを信頼するか

コメントによって Claude がコマンドを実行したりプッシュしたりすることがあるため、信頼できるレビュアーとボットのみを追加してください。作成者によるフィルタリングはセキュリティ境界ではありません。Bitbucket と Azure DevOps では、プッシュ権限がなくても、デフォルトレビュアーと必須レビュアーからのコメントに基づいて Claude が動作することがあります。

### ウォッチがマージにつながる場合

次のような場合に、マージにつながる可能性があります。

| ケース | 何が起こるか |
| :- | :- |
| プルリクエストで自動マージ（または自動完了）がオンになっている | チェックとレビューの条件が満たされると、ホストがマージします。スレッドの解決など、ウォッチ中の Claude の動作がそのきっかけになることがあります。これを防ぐには、自動マージまたは自動完了をオフにします |
| ターミナルセッションで、Claude がアイドル状態のときにメッセージを入力した | Claude がメッセージに応答している間、[Claude Code の制限](#what-claude-code-blocks-during-a-watch)はオフになります。その間に届いたバックグラウンドタスクの結果を Claude が処理している間もオフになります。その場合、auto モードでは Claude がマージを許可される可能性があります |

### /ship と /steward に適用される権限ルールとフック

Claude Code は、`/ship` 自身のコミット、プッシュ、プルリクエストのコマンドを、[サンドボックスの外](https://code.claude.com/docs/ja/sandbox-reference.md#what-runs-outside-the-sandbox)で自ら実行します。ウォッチ中、Claude がユーザーからのメッセージなしで動作する場合、Claude は git の fetch、マージ、コミット、プッシュを `git -c core.hooksPath=/dev/null push` の形式で記述します。ネイティブ Windows では、形式は `git -c core.hooksPath=//./NUL push` です。

ルールとフックは次の表のように適用されます。

| 設定 | `/ship` 自身のコミットとプッシュ | ウォッチ中 |
| :- | :- | :- |
| `Bash(git push *)` などの[拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions) | `/ship` はそれらの手順をユーザーに任せます | ウォッチは開始されません |
| `Bash(git push *)` または `Bash(git *)` で確認するルール | `/ship` はそのプロンプトなしで引き続き[コミットとプッシュを行えます](#what-differs-by-code-host) | auto モードを含め、このルールが適用されます。ルールによってプロンプトが表示されると、ウォッチはユーザーの応答を待ちます |
| auto モードのチェック、および `PreToolUse` などのツールフック | 実行されません。VS Code と Desktop アプリでは、組織またはリポジトリにシェルコマンドに対する `PreToolUse` または `PermissionRequest` フックがある場合、`/ship` はコミットとプッシュをスキップすることがあります | プルリクエストの読み取りなど、Claude Code がサンドボックスの外で自ら実行する `gh` と `git` のコマンドには適用されません |
| リポジトリのフックフォルダー内の Git フック | 実行されます | それらのターンでの Claude の fetch、マージ、コミット、プッシュでは実行されません |

### GitLab、Bitbucket、Azure DevOps のトークンの送信先

GitLab、Bitbucket、Azure DevOps では、Claude Code はホストの Web API を通じて読み書きします。その際、git がリポジトリの HTTPS アドレス用に保持しているトークンまたはパスワードを、その API に送信することがあります。[制限付きウォッチ](https://code.claude.com/docs/ja/ship-command-troubleshooting.md#your-session-has-a-limited-watch)の場合を除き、SSH リモートを使っていてもこれは防げません。

Claude Code はこのサインイン情報を次のように扱います。

* **送信先**: gitlab.com、api.bitbucket.org、dev.azure.com、またはセルフホストサーバー。事前に確認されるのはセルフホストサーバーの場合のみです
* **git のサインイン情報の保存場所**: git の[認証情報ヘルパー](https://git-scm.com/docs/gitcredentials)。`store` ヘルパーは暗号化せずにディスクに保存します
* **貼り付けたトークンの保存場所**: サインインダイアログに貼り付けたトークンは、macOS キーチェーンまたは [Claude のログイン情報とともに](https://code.claude.com/docs/ja/authentication.md#credential-management)保存されます
* **Web API 呼び出しを止めるには**: ホスト名をポートなしで [`sandbox.network.deniedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-denieddomains) に追加します。これにより `/ship` のコミットとプッシュも停止します。Claude Code が API を `about to read` という通知が表示されることはありますが、呼び出しは行われません。Claude Code が自ら実行する Git コマンドは引き続きホストに接続します

## 組織で /ship と /steward をオフにする

両方のコマンドをオフにするには、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)の [`skillOverrides`](https://code.claude.com/docs/ja/skills#override-skill-visibility-from-settings) の下に次のキーを設定します。`ship-local` は `/ship` の背後にあるスキルです。

次の例では両方をオフにします。

```json theme={null}
{
  "skillOverrides": {
    "ship-local": "off",
    "steward": "off"
  }
}
```

[`CLAUDE_CODE_DISABLE_SHIP`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定することもできます（たとえば管理設定の `env` の下で設定します）。

`/ship` 自身のプッシュを止めるには、`Bash(git push *)` などの[拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)を管理設定に追加します。このルールがあると、ウォッチは開始されません。

## /ship と /steward の引数

引数を組み合わせるには、`/ship low +my-lint-bot` のように、effort レベルを先頭に置きます。

| 入力する値 | コマンド | 動作 |
| :- | :- | :- |
| `low`、`medium`、`high`、`xhigh`、または `max` | `/ship` | その effort レベルでのレビューを求めます。デフォルトは `high` です |
| `41`、またはプルリクエストの URL | `/ship`、`/steward` | GitHub では、そのプルリクエストを対象に作業します。ウォッチの場合、自分のプルリクエストであり、そのブランチがチェックアウトされている必要があります |
| `+botname` | `/ship`、`/steward` | [そのボットのコメント](#add-a-reviewer-or-a-review-bot)も読みます |
| `origin/develop`、または別のリモートとブランチ | `/ship`、`/steward` | GitLab、Bitbucket、Azure DevOps では、ベースブランチを指定します。デフォルトブランチ以外のブランチから入力してください |
| リポジトリの Web アドレス | `/ship`、`/steward` | [セルフホストの GitLab または Bitbucket サーバーに接続します](#connect-a-self-hosted-server) |
| `stop` | `/ship`、`/steward` | ウォッチを終了します |
| `terms` | `/ship`、`/steward` | ウォッチ中に Claude が行えることと、それを制限するものを表示します。ホストの条件を確認するには、ウォッチの実行中に入力してください |

## 関連リソース

* [`/ship` と `/steward` のトラブルシューティング](https://code.claude.com/docs/ja/ship-command-troubleshooting): コマンドが出力するメッセージと対処方法
