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

# PR Steward のトラブルシューティング

> GitHub のプルリクエストで PR Steward が開始しなかった、停止した、または一時停止した場合の対処方法と、セットアップ中に表示されるメッセージの解決方法を説明します

[PR Steward](https://code.claude.com/docs/ja/pr-steward.md) がプルリクエストで期待どおりに動作しない場合は、まず PR Steward からのコメントを探してください。PR Steward がコメントを投稿している場合は、[そのコメントを照合](#pr-steward-posted-a-comment-that-says-why)してください。プルリクエストに何も残されていない場合は、[開始しなかった理由](#pr-steward-didn’t-start-on-a-pull-request)を確認してください。

## PR Steward がプルリクエストで開始しなかった

原因によってはプルリクエストに何も残らないため、以下の各セクションを確認してください。

### PR Steward がコメントに反応しなかった

github.com で `@claude steward` とコメントしたのに PR Steward が開始しなかった場合は、そのコメントを確認してください。

| 表示される内容 | 確認すること |
| :- | :- |
| 👀 リアクションがない | 編集ではなく新しいコメントであること、および書き込み権限があること |
| 👀 リアクションはあるが、その後に `claude-pr-steward-watching` ラベルが付かない | コマンドがトップレベルのコメントの先頭にあること。そのうえで、[PR Steward がプルリクエストで開始しなかった](#pr-steward-didn’t-start-on-a-pull-request)の他のセクションを確認してください |

### PR Steward が開始しないプルリクエスト

プルリクエストが PR Steward がスキップする対象かどうかを確認してください。

| 原因 | 対処方法 |
| :- | :- |
| プルリクエストがドラフトである | レビュー準備完了としてマークします。ドラフトでの作業については、[**Include your draft PRs**](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#choose-what-pr-steward-works-on) を参照してください |
| ボットがプルリクエストを作成した | [PR Steward がボットからのプルリクエストで開始しなかった](#pr-steward-didn’t-start-on-a-pull-request-from-a-bot)を参照してください |
| プルリクエストがフォークからのものである、または作成者がリポジトリへの書き込み権限を持っていない | 失敗しているチェックの修正とレビューコメントへの対応を自分で行います |
| 説明に `<!-- claude-pr-steward-disable -->` が含まれている | 説明からこのマーカーを削除し、`@claude steward` とコメントします |
| Claude 組織内の別の Claude セッションがすでにプルリクエストを監視している（たとえば [auto-fix](https://code.claude.com/docs/ja/claude-code-on-the-web.md#auto-fix-pull-requests) がオンになっているクラウドセッション） | そのセッションで auto-fix をオフにしてから、もう一度 `@claude steward` とコメントします |

### 設定によって PR Steward がオフになっている

設定によって PR Steward が開始しない場合があります。

| 原因 | 対処方法 |
| :- | :- |
| リポジトリが [**Manual** に設定されている](https://code.claude.com/docs/ja/pr-steward-setup.md#choose-when-pr-steward-starts-in-each-repository)、または[自分のオプション](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#turn-off-or-limit-pr-steward-on-all-your-pull-requests)が **Off** または **Only when tagged** になっている | 人が作成したプルリクエストで、`@claude steward` とコメントします |
| プルリクエストがチームメイトのもので、そのチームメイト自身のオプションが **Off** になっている | そのチームメイトに `@claude steward` とコメントするよう依頼します |
| リポジトリまたは作成者の GitHub アカウントに対して PR Steward がオフになっている | Claude 組織の [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)に、[リポジトリを追加する](https://code.claude.com/docs/ja/pr-steward-setup.md#turn-on-pr-steward-and-add-repositories)か、[PR Steward が対象とする作成者](https://code.claude.com/docs/ja/pr-steward-setup.md#limit-which-authors-pr-steward-works-for)を変更するよう依頼します |

最後の原因を確認するには、作成者に自分の [PR Steward 設定ページ](https://claude.ai/settings/claude-code#pr-steward)を開いてもらいます。組織が PR Steward をオフにしている場合、このページにバナーが表示されます。また、作成者がそこで接続した GitHub アカウントが除外されている場合にもバナーが表示されます。

### PR Steward がボットからのプルリクエストで開始しなかった

github.com では、PR Steward が他のサービスのボットからのプルリクエストで動作するのは、リポジトリの `.claude/skills/steward/SKILL.md` ファイル内の `steward:` ブロックが[そのボットを列挙している](https://code.claude.com/docs/ja/pr-steward-setup.md#run-pr-steward-on-pull-requests-from-bots)場合のみです。GitHub Enterprise Server の場合、または `claude[bot]` がプルリクエストを作成した場合は、失敗しているチェックを自分で修正します。PR Steward がコメントを残した場合は、[そのコメントを調べてください](#comments-pr-steward-posts-on-a-pull-request-from-a-bot)。

ボットが列挙されている場合は、PR Steward の設定で以下の原因を確認してください。

| 原因 | 対処方法 |
| :- | :- |
| リポジトリの **Steward** 設定が **Manual** になっている | [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) に [**On** に設定する](https://code.claude.com/docs/ja/pr-steward-setup.md#turn-on-pr-steward-for-a-bot)よう依頼します。これにより、人が作成した対象のプルリクエストでも PR Steward が開始します。そのうえで、書き込み権限を持つアカウントから `@claude steward` とコメントします |
| **Runs for** 設定が **Listed users only** で、列挙されたユーザーにボットのログインが含まれていない | Owner に[ログインを追加する](https://code.claude.com/docs/ja/pr-steward-setup.md#turn-on-pr-steward-for-a-bot)よう依頼してから、`@claude steward` とコメントします |
| **Excluded users** リストにボットのログインが含まれている | Owner に [**Excluded users**](https://code.claude.com/docs/ja/pr-steward-setup.md#limit-which-authors-pr-steward-works-for) からボットのログインを削除するよう依頼してから、`@claude steward` とコメントします |
| `steward:` ブロックがなかったリポジトリに、1 時間以内にこのブロックが追加された | 最大 1 時間待ってから、`@claude steward` とコメントします |
| PR Steward が `steward:` ブロックを読み取れない | [ブロックを修正します](#comments-pr-steward-posts-on-a-pull-request-from-a-bot)。これに関する PR Steward のコメントは、ボットからの別のプルリクエストにある場合があります |

PR Steward が自動的に開始しなかった場合は、プルリクエストとそのチェックについても以下の原因を確認してください。

| 原因 | 対処方法 |
| :- | :- |
| ボットを列挙した時点、またはリポジトリを **On** に設定した時点で、プルリクエストがすでに作成されており、その後プッシュ、再オープン、レビュー準備完了としてのマークのいずれも行われていない | `@claude steward` とコメントするか、チェックが再実行されるようにボットにもう一度プッシュさせます |
| プルリクエストが最後に作成、再オープン、レビュー準備完了としてマーク、またはプッシュされてから [24 時間](https://code.claude.com/docs/ja/pr-steward-setup.md#when-pr-steward-starts-on-pull-requests-from-bots)以内に失敗したチェックがない | `@claude steward` とコメントします |
| パブリックリポジトリで、書き込み権限を持たないユーザーが失敗したチェックの実行を開始した可能性がある、または PR Steward が実行の発生元を読み取れなかった。たとえば、ワークフローが `pull_request_target` または `workflow_run` イベントで実行される場合や、`github-actions[bot]` が実行を開始した場合 | `@claude steward` とコメントします |
| プルリクエストで auto-merge がオンになっている | [auto-merge がオンになっているボットからのプルリクエスト](https://code.claude.com/docs/ja/pr-steward-setup.md#pull-requests-from-bots-with-auto-merge-on)を参照してください |

### 短時間に多数のプルリクエストが作成された

組織内で PR Steward が短時間に多数のプルリクエストで開始した場合は、`@claude steward` とコメントしてください。それでも `claude-pr-steward-watching` ラベルが表示されない場合は、後でもう一度コメントしてください。

## PR Steward が理由を説明するコメントを投稿した

以下の表に、PR Steward が開始できない場合、停止した場合、または一時停止した場合に投稿するコメントと、それぞれの対処方法を示します。

### PR Steward が開始できない場合のコメント

この表は、PR Steward が開始しなかった場合に投稿するコメントごとの次の手順を示しています。

| コメントの内容 | 対処方法 |
| :- | :- |
| `PR Steward didn't start: only someone with write access` | 書き込み権限を持つユーザーに、`claude-pr-steward-watching` ラベルを追加するか `@claude steward` とコメントしてもらいます |
| `PR Steward hasn't started: your organization has no extra usage available` | Owner に、[**Organization settings > Usage**](https://claude.ai/admin-settings/usage) で使用クレジットを追加するか、支出上限を引き上げるよう依頼します。PR Steward に開始を依頼していた場合は、もう一度依頼すると開始します。それ以外の場合は、次のプッシュ時に開始します。ボットのプルリクエストでは、代わりに `@claude steward` とコメントします |
| `PR Steward hasn't started: this repository has reached its monthly spend limit` | Owner に[リポジトリの月間支出上限](https://code.claude.com/docs/ja/code-review-costs.md#set-a-monthly-spend-limit-for-a-repository)を引き上げるよう依頼するか、翌月 1 日（UTC）まで待ちます。その後、`@claude steward` とコメントします |
| `PR Steward hasn't started: billing for PR Steward isn't set up` | Owner または Claude Ship 管理者に、PR Steward がオンになっているリポジトリを 1 つ選び、その [**Steward** 設定を](https://code.claude.com/docs/ja/pr-steward-setup.md#choose-when-pr-steward-starts-in-each-repository) **Off** 以外のオプションに変更するよう依頼します。変更後すぐに元に戻してもかまいません |
| `PR Steward hasn't started: your Claude organization hasn't picked where it runs yet` | Owner に [PR Steward の環境を選択する](https://code.claude.com/docs/ja/pr-steward-setup.md#choose-the-environment-pr-steward-runs-in)よう依頼し、その後 `@claude steward` とコメントします |
| `PR Steward hasn't started: it can't use the environment that your Claude organization picked for it` | Owner に [PR Steward 用に別の環境を選択する](https://code.claude.com/docs/ja/pr-steward-setup.md#choose-the-environment-pr-steward-runs-in)よう依頼し、その後 `@claude steward` とコメントします |
| `PR Steward hasn't started: the self-hosted runners it would run on need Claude Code 2.1.317 or newer` | [セルフホスト環境](https://code.claude.com/docs/ja/pr-steward-setup.md#run-pr-steward-in-a-self-hosted-environment)を運用している担当者に[ランナーの更新](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#pin-the-version)を依頼し、その後 `@claude steward` とコメントします |
| `Claude PR Steward couldn't start, so it isn't watching this pull request` | ラベルを追加するか `@claude steward` とコメントして、再試行します |
| `Claude PR Steward couldn't start on this pull request because the setup script` | [PR Steward が実行される環境](https://code.claude.com/docs/ja/pr-steward-setup.md#choose-the-environment-pr-steward-runs-in)を編集できるユーザーにセットアップスクリプトの修正を依頼し、その後 PR Steward を再度開始します |
| `this repository has PR Steward enabled in more than one Claude workspace` | Owner または Claude Ship 管理者に、リポジトリを 1 つの Claude 組織にのみ残し、他の組織からは削除するよう依頼します |

### ボットからのプルリクエストに PR Steward が投稿するコメント

PR Steward は、他のサービスのボットが作成したプルリクエストに以下のコメントを投稿します。

| コメントの内容 | 対処方法 |
| :- | :- |
| `PR Steward didn't start: a bot opened this pull request` | デフォルトブランチで[ボットをリストに追加](https://code.claude.com/docs/ja/pr-steward-setup.md#turn-on-pr-steward-for-a-bot)し、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) にリポジトリの **Steward** 設定が **On** または **On (including drafts)** になっていることを確認するよう依頼します。リポジトリにこれまで `steward:` ブロックがなかった場合は、最大 1 時間待ちます。その後、書き込み権限を持つアカウントから `@claude steward` とコメントします |
| `PR Steward can't read this repository's settings for bots` | コメントの指示に従って、`.claude/skills/steward/SKILL.md` の `steward:` ブロックを修正します。また、各ボットが `bot:renovate` の形式で記述されていること、`bot_authors` リストのボットが 20 個以下で `bot:claude` を含まないこと、ブロックに `bot_authors`、`max_usd_per_pr`、`allow_auto_merge` 以外のキーがないことも確認します |
| `PR Steward didn't start: it pushes commits to a pull request's branch` | PR Steward は、ボットがプルリクエストのブランチを作成したことや、最後にそのブランチにプッシュしたことを GitHub から判断できません。このコメントは、人がブランチにプッシュした後に表示されることがあります。PR Steward にもそのブランチへプッシュさせたい場合は、`@claude steward` とコメントします |
| `PR Steward didn't start: this pull request has auto-merge on` | [自動マージがオンになっているボットからのプルリクエスト](https://code.claude.com/docs/ja/pr-steward-setup.md#pull-requests-from-bots-with-auto-merge-on)を参照してください |
| `PR Steward didn't start: it doesn't start by itself on a pull request from github-actions[bot]` | そのプルリクエストで PR Steward を開始するには、`@claude steward` とコメントします |
| `Claude PR Steward: I've used up this repository's limit for a bot's pull request, so I've stopped.` | 作業を自分で完了するか、`@claude steward` とコメントして、[上限](https://code.claude.com/docs/ja/pr-steward-setup.md#spending-limit-for-pull-requests-from-bots)をすべて使える状態で再度開始します |

### PR Steward が停止または一時停止した場合のコメント

PR Steward が停止または一時停止した場合に投稿するコメントを、冒頭の文言ごとに、その意味と対処方法とあわせてここに示します。

| コメントの内容 | 意味 | 対処方法 |
| :- | :- | :- |
| `PR Steward is paused on this pull request: this repository has reached its monthly spend limit` | PR Steward の支出が[リポジトリの月間支出上限](https://code.claude.com/docs/ja/code-review-costs.md#set-a-monthly-spend-limit-for-a-repository)に達しました | Owner に上限を引き上げるよう依頼するか、翌月 1 日（UTC）まで待ちます。その後、プルリクエストにプッシュするかコメントします |
| `Claude PR Steward: I've stopped watching this pull request because this repository has reached its monthly spend limit` | PR Steward はセルフホスト環境で実行されており、その支出が[リポジトリの月間支出上限](https://code.claude.com/docs/ja/code-review-costs.md#set-a-monthly-spend-limit-for-a-repository)に達しました | Owner に上限を引き上げるよう依頼するか、翌月 1 日（UTC）まで待ちます。その後、コメントの指示に従って PR Steward を再度開始します |
| `PR Steward is paused on this pull request` | コメントに記載されているとおり、PR Steward の作業中に使用クレジットが尽きたか、請求のセットアップが完了していません | Owner に、使用クレジットを追加するか支出上限を引き上げるよう、またはコメントの説明に従って請求のセットアップを完了するよう依頼します。PR Steward は次のプッシュまたはコメント時に作業を再開します |
| `Claude PR Steward stopped watching this pull request: this session's spend reached the repository's PR Steward budget` | このセッションが、リポジトリに設定された[支出上限](https://code.claude.com/docs/ja/pr-steward-setup.md#set-pr-steward’s-spend-limits)に達しました | 残りの作業を自分で完了するか、`claude-pr-steward-watching` ラベルを再度追加して新しいセッションを開始します |
| `Claude PR Steward stopped watching this pull request because several of its requests to the model were declined` | 拒否され続けているリクエストを送信し続けないよう、PR Steward が停止しました | 残りの作業を自分で完了するか、コメントに方法が記載されている場合は PR Steward を再度開始します。新しいセッションは[通常どおり課金され](https://code.claude.com/docs/ja/pr-steward.md#what-pr-steward-costs)、リクエストが拒否され続ける場合はそのセッションも停止することがあります |
| `Claude PR Steward stopped watching this pull request because your organization's PR Steward settings no longer cover it` | Owner または Claude Ship 管理者が PR Steward をオフにしたか、リポジトリまたは作成者を削除しました | Owner または Claude Ship 管理者に設定を元に戻すよう依頼します。設定が戻ったら、ラベルを追加するか `@claude steward` とコメントします |
| `Claude PR Steward stopped watching this pull request because for <N> days no person has commented or reviewed here` | コメントに記載された日数の間、誰もコメントやレビューをしておらず、PR Steward 以外の誰もプッシュしていません | ラベルを追加するか `@claude steward` とコメントします |

## Auto-fix が利用できない

PR Steward が自分のプルリクエストで作業するリポジトリでは、クラウドセッションの **Auto-fix** トグルは利用できません。PR Steward が監視しているプルリクエストに対して auto-fix を依頼すると、リクエストは失敗します。claude.ai/code では、メッセージは `PR Steward is already watching this PR.` となります。そのリポジトリで [auto-fix](https://code.claude.com/docs/ja/claude-code-on-the-web.md#auto-fix-pull-requests) を使用するには、自分に対して PR Steward をオフにします。

* **今後のプルリクエスト**: [自分の PR Steward オプション](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#turn-off-or-limit-pr-steward-on-all-your-pull-requests)を **Off** に設定します。これはすべてのリポジトリにおける自分のプルリクエストに適用されます
* **PR Steward がすでに監視しているプルリクエスト**: さらに、[そのプルリクエストで PR Steward を停止](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#start-or-stop-pr-steward-on-one-pull-request)します

## PR Steward のセットアップ中に表示されるメッセージ

[PR Steward をセットアップ](https://code.claude.com/docs/ja/pr-steward-setup.md)している間、[**Claude Ship**](https://claude.ai/admin-settings/claude-ship) ページに次のメッセージが表示されることがあります。

| 表示される内容 | 対処方法 |
| :- | :- |
| **The GitHub connector is not enabled for your organization.** | [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) でコネクタをオンにします |
| **Add** をクリックしたときのリポジトリ一覧にリポジトリが表示されない | [**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control) に移動し、GitHub 組織に [Claude GitHub App](https://github.com/apps/claude) をインストールして、そのリポジトリを含めます |
| GitHub アカウントが「cannot push to that repository」、または追加には「needs write access」というメッセージ | プッシュできるアカウントを接続するか、プッシュできる Owner または Claude Ship 管理者に作業を依頼します |
| `PR Steward can't be enabled right now: billing setup is temporarily unavailable` | 数分後にもう一度お試しください |
| **PR Steward isn’t available for your organization.** | [要件](https://code.claude.com/docs/ja/pr-steward.md#availability)を確認します。[**Runs for**](https://code.claude.com/docs/ja/pr-steward-setup.md#turn-on-pr-steward-and-add-repositories) が **Listed users only** になっている場合は、ユーザー名を追加します |
| **PR Steward is on but not watching any repositories yet.** | [リポジトリに対して PR Steward をオンにします](https://code.claude.com/docs/ja/pr-steward-setup.md#turn-on-pr-steward-and-add-repositories) |

## 関連リソース

* [プルリクエストで PR Steward を使用する](https://code.claude.com/docs/ja/pr-steward-pull-requests.md)
* [PR Steward をセットアップする](https://code.claude.com/docs/ja/pr-steward-setup.md)
* [PR Steward](https://code.claude.com/docs/ja/pr-steward.md)
