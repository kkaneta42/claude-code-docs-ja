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

# Claude Approvals

> ポリシーファイルとプルリクエストのチェックを使って、GitHub リポジトリ内のパスに必要な人数と、Claude が承認できる場所を設定します

Claude Approvals は、GitHub のプルリクエストに対するチェックで、まだ誰の承認が必要かを報告します。Claude Approvals は[ポリシー](https://code.claude.com/docs/ja/approvals-policy.md)に従います。ポリシーとはリポジトリ内のファイルで、あるパスへの変更を何人が承認する必要があるか、また Claude がどこで承認できるかを設定できます。

> [!TIP]
>
> リポジトリで Claude Approvals をオンにするには、[Claude Approvals を設定する](https://code.claude.com/docs/ja/approvals-setup.md)の手順に従ってください。

プルリクエストを評価するために、Approvals はポリシーを読み取り、適用されるルールを見つけ、承認の数を数えます。

![Claude Approvals がプルリクエストを評価する仕組みの図。Approvals はデフォルトブランチ上のポリシーを読み取り、適用されるルールを見つけて最も厳しいものを採用し、承認の数を数えます。プルリクエストにチェックとコメントが表示されます。ポリシーが許可する場合は、承認レビューも表示されます。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/approvals-flow.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=9055354de5c1cb55a80d9b17dd717d8c)

Approvals を使用すると、変更の承認に必要な人数を設定できます。リスクの高い変更では人数を増やし、日常的な変更では減らせます。たとえば、請求関連のコードには 2 人の承認を必須にし、テストフィクスチャには [Code Review](https://code.claude.com/docs/ja/code-review.md) を通過した後に 1 人の承認を必須にできます。

> [!NOTE]
>
> Claude Code セッションでの権限プロンプトについては、[権限を設定する](https://code.claude.com/docs/ja/permissions.md)を参照してください。

## プルリクエスト上で Claude Approvals を見つける

Approvals は、評価するプルリクエストに **Claude Approvals** という名前のチェックを追加します。チェックのタイトルには、まだ何が必要かが示されます（例：**Waiting on human review from any person (1/2)**）。タイトルが **(observe mode)** で始まる場合は、チェックの実行時にポリシーが適用されていなかったことを意味します。[observe モード](#set-up-claude-approvals)では、チェックはポリシーがどのように判定するかを示します。

Claude は理由を記載したコメントも投稿します。ポリシーが許可している場合、Claude は承認レビューを投稿できます。

* **Claude GitHub App がチェックを報告する github.com のリポジトリの場合**：そのレビューは `claude[bot]` から投稿されます
* **`claude[bot]` が作成したプルリクエストの場合**：[Claude Approvals GitHub App](https://code.claude.com/docs/ja/approvals-pull-requests.md#pull-requests-that-claude-opens) を追加すると、そのレビューは `claude-approvals[bot]` から投稿されます

よく表示されるタイトルとそれぞれへの対処方法については、[承認ステータスと次に行うことを確認する](https://code.claude.com/docs/ja/approvals-pull-requests.md#find-your-approval-status-and-what-to-do-next)を参照してください。プルリクエストにチェックがない場合は、[Claude Approvals のチェックが表示されない](https://code.claude.com/docs/ja/approvals-troubleshooting.md#no-claude-approvals-check-appeared)を参照してください。

## ポリシーの例

ポリシーは、`.claude/approvals.yml` にルールのリストとして記述します。

次のポリシーにはルールが 1 つあり、すべての変更に 2 人を求めます。

```yaml theme={null}
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people, and Claude doesn't approve."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
```

ポリシーの各部分は、それぞれ 1 つのことを設定します。

* **`mode: observe`**：ポリシーを [observe モード](#set-up-claude-approvals)で開始します
* **`purpose`**：ルールが存在する理由を記述します
* **`paths`**：ルールが一致するファイルを指定します。ここではすべてのファイルです
* **`seats: 2`**：2 人を求めます。そのうち 1 人は[作成者でもかまいません](https://code.claude.com/docs/ja/approvals-policy.md#whether-a-pull-request’s-author-counts)
* **`claude: comments`**：Claude が承認しないことを意味します
* **`advisory`**：[自動の Code Review を維持します](#keep-automatic-code-reviews)

ルールには条件を付けることもできます。条件では、プルリクエストに関する事実や分類器の回答を読み取れます。

* **プルリクエストに関する[事実](https://code.claude.com/docs/ja/approvals-policy.md#if)**：変更された行数、誰がプルリクエストを作成したか、どのブランチを対象としているかなど
* **[分類器](https://code.claude.com/docs/ja/approvals-classifiers.md)の回答**：変更のリスクの高さなどの問いに対するモデルの判断

条件では CI の結果を読み取れないため、CI は GitHub で独立した必須チェックとして維持してください。

## Approvals をオンにする前に

リポジトリにポリシーファイルを追加する前に、組織が要件を満たしているか、また誰が Approvals をオンまたはオフにできるかを確認してください。その上で、Approvals によってマージ、Code Review、請求に関して何が変わるかを確認してください。

### 利用可能性

Approvals は、[Team および Enterprise](https://code.claude.com/docs/ja/feature-availability.md#features-that-require-a-claude-subscription) プランの Claude 組織向けに、[Claude Ship](https://code.claude.com/docs/ja/claude-ship.md) の一部としてパブリックベータで提供されています。GitHub Enterprise Cloud を含む github.com で動作します。コンプライアンス設定によって利用できるユーザーが制限されます。

* **利用不可**：[Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md) が有効な場合、[HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md)が適用されている場合、または顧客管理の暗号鍵（CMEK）を使用している場合
* **Approvals を開始できない**：FERPA または Access Transparency の設定がある場合

### Approvals をオンまたはオフにできるユーザー

[前提条件](https://code.claude.com/docs/ja/approvals-setup.md#prerequisites)を満たしていれば、デフォルトブランチにポリシーファイルをマージできるユーザーであれば誰でも Approvals をオンにできます。Claude 組織の Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)は組織全体で [Approvals をオフにする](https://code.claude.com/docs/ja/approvals-setup.md#turn-off-approvals)ことができ、その場合はポリシーファイルがマージされてもオフのままになります。

### 人によるレビューなしのマージ

ポリシーまたは GitHub のルールで許可されている場合、プルリクエストは人によるレビューなしでマージできます。例：

* **チェックを任意のままにしている**：**Claude Approvals** チェックでマージをブロックするには、GitHub でそれを必須チェックにし、ポリシーを enforce モードにします
* **[`seats`](https://code.claude.com/docs/ja/approvals-policy#verdict) フィールドを `1` または `0` に設定している**：`seats: 1` では、作成者が 1 人で条件を満たせます。`seats: 0` では、人とボットのどちらが作成したかにかかわらず、プルリクエストは人によるレビューなしでマージできます。作成者以外の人による承認を必須にするには、[作成者を除外するポリシールールを追加します](https://code.claude.com/docs/ja/approvals-github-rules.md#ask-for-a-person-who-isn’t-an-author)
* **GitHub が Claude の承認をカウントする**：GitHub のブランチルールで 1 件の承認を必須にしている場合、Claude の承認レビューがその承認になり得ます。これを防ぐには、enforce モードのルートポリシーファイルに無条件の `claude: comments` ルールを追加します。[作成者を除外するルール](https://code.claude.com/docs/ja/approvals-github-rules.md#ask-for-a-person-who-isn’t-an-author)と同様に、すべてのパスを対象として記述し、`nested: inherit` を設定します。親ポリシーファイルは [`nested: bypass`](https://code.claude.com/docs/ja/approvals-policy#rule-keys) でそのルールをバイパスできます
* **ルールに `claude: approves` を設定している**：Claude はレビューされていない変更を承認できます。先にレビューを行うには、[Code Review がパスした場合にのみ Claude に承認させます](https://code.claude.com/docs/ja/approvals-setup.md#let-claude-approve-when-code-review-passes)

その他のケースについては、[人によるレビューなしのマージ](https://code.claude.com/docs/ja/approvals-github-rules.md#merges-without-human-review)を参照してください。

### 自動の Code Review を維持する

Claude Ship のもう 1 つのエージェントである [Code Review](https://code.claude.com/docs/ja/code-review.md) は、各プルリクエストを自動的にレビューできます。変更されたファイルがいずれもポリシーファイルのあるディレクトリの配下にあるプルリクエストでは、それらのファイルに対するルールが `claude/code_review` 分類器を指定している場合を除き、自動レビューは通常停止します。これは enforce モードのポリシーにも [observe モード](#set-up-claude-approvals)にも当てはまります。

自動レビューを維持するには、[ポリシーの例](#example-policy)が `advisory` の下で行っているように、[ルールに `claude/code_review` を記載します](https://code.claude.com/docs/ja/approvals-policy#advisory)。

### Approvals の請求

Approvals は、ポリシーによって開始される Code Review と分類器の実行について、トークン単位で組織の[使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)に課金します。[課金が発生する条件](https://code.claude.com/docs/ja/approvals-setup.md#what-approvals-costs)を参照してください。

## Claude Approvals を設定する

Approvals を設定するには、ポリシーを observe モードで開始します。observe モードでは、**Claude Approvals** チェックがポリシーがどのように判定するかを示します。observe モードでも、レビューと分類器の実行は課金されます。スターターポリシーと手順については、[Claude Approvals を設定する](https://code.claude.com/docs/ja/approvals-setup.md)を参照してください。

## 関連リソース

* [プルリクエスト上で Claude Approvals を使用する](https://code.claude.com/docs/ja/approvals-pull-requests.md)：チェックのタイトルとコメントコマンド
* [Approvals と GitHub のルール](https://code.claude.com/docs/ja/approvals-github-rules.md)：必須レビュー、CODEOWNERS、マージキュー
* [ポリシーファイルのリファレンス](https://code.claude.com/docs/ja/approvals-policy.md)：キーとポリシーの例
* [Claude Approvals のトラブルシューティング](https://code.claude.com/docs/ja/approvals-troubleshooting.md)：チェックが表示されない場合やポリシーファイルが拒否された場合
* [権限を設定する](https://code.claude.com/docs/ja/permissions.md)：Claude Code の権限プロンプト
