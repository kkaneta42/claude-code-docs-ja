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

# Code Review のコストと使用状況

> 組織が Claude Code Review に費やす金額を見積もり、上限を設定します。使用クレジットを通じたレビューの課金方法、コストを左右する要因、使用状況の確認場所について説明します。

[Code Review](https://code.claude.com/docs/ja/code-review.md) には、レビューごとの定額料金はありません。支出額は、各レビューのコストと実行されるレビューの数によって決まります。

* **各レビューのコスト**：[レビューレベル](https://code.claude.com/docs/ja/code-review-setup.md#set-the-default-review-level)、変更の規模、周辺コードの複雑さ、検証が必要な候補の問題の数に応じて増減します
* **レビューの数**：各リポジトリで[レビューが実行される頻度](#how-often-reviews-run)によって決まります

## 料金

Code Review は、プランに含まれる使用量とは別に、[使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)を通じてトークン使用量に基づいて課金されます。レビューは、PR を作成した開発者やレビューを依頼した開発者ではなく、組織に対して課金されます。組織が他の Claude Code 機能に Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry のいずれを使用しているかにかかわらず、コストは Anthropic の請求書に記載されます。

### レビューが実行される頻度

管理ページから追加したリポジトリは、最も多くのレビューが実行される **After every push** から始まります。各リポジトリの [**Review runs** 設定](https://code.claude.com/docs/ja/code-review-setup.md#set-when-reviews-run)によって、プルリクエストが受けるレビューの数が決まります。

* **Once after PR creation**：プルリクエストが作成されたとき、再オープンされたとき、またはレビュー準備完了としてマークされたときにレビューが実行されます
* **After every push**：プッシュのたびに実行されるため、コストはプッシュ回数に比例して増えます
* **Manual (@claude review)**：作成時やプッシュ時にはレビューは実行されません

コメントコマンド、ドラフト、フォークからのプルリクエストによって、これらの回数は次のように変わります。

* **Once after PR creation または Manual モードでの `@claude review always`**：[PR をプッシュトリガーのレビューにオプトインする](https://code.claude.com/docs/ja/code-review-pull-requests.md#comment-commands)ため、そのコメント以降はプッシュごとに追加のコストが発生します
* **After every push モードでの `@claude review always`**：プッシュですでにレビューがトリガーされるため、このサブスクリプションによってプッシュごとのコストは変わりません
* **`@claude review`**：今後のプッシュをサブスクライブせずに、1 回だけレビューを実行します
* **ドラフトとフォークからのプルリクエスト**：[自動レビューはどちらもスキップする](https://code.claude.com/docs/ja/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks)ため、これらへのプッシュでレビューが増えることはありません

[Claude Approvals](https://code.claude.com/docs/ja/approvals-setup.md#what-approvals-costs) のポリシーファイルがあるリポジトリでは、**Review runs** 設定では開始されないレビューが開始されることがあり、[自動レビューが停止することもあります](https://code.claude.com/docs/ja/approvals-policy.md#advisory)。

[PR Steward](https://code.claude.com/docs/ja/pr-steward.md) が修正をプッシュする場合に支払うレビューを減らすには、[そのプッシュで Code Review をスキップする](https://code.claude.com/docs/ja/pr-steward-setup.md#skip-code-review-on-pr-steward’s-pushes)ことができます。

## 支出を見積もる

本格的に展開する前に、小規模なパイロットを実施して、自組織のプルリクエストから月間の支出を見積もります。

1. パイロット用に[月間支出上限](#limit-your-spend)を設定します。
2. 代表的ないくつかのリポジトリで Code Review をオンにし、**Review runs** を **Once after PR creation** または **Manual (@claude review)** に設定します。
3. いくつかのレビューが実行された後、[claude.ai/analytics/code-review](https://claude.ai/analytics/code-review) に移動し、パイロットのレビューの大半が実行された週または月を選択します。[**Repository breakdown**](#view-usage) テーブルで、各リポジトリの **Avg \$/run** の値を確認します。これは、Claude が投稿したレビューのクレジット適用前の推定平均コストです。
4. その平均値に、そのリポジトリで 1 か月間に作成されるプルリクエストの数を掛けます。**After every push** の場合は、さらにプルリクエストあたりの一般的なプッシュ回数を掛けます。

リポジトリの平均値は、そのプルリクエストの規模と選択したレビューレベルに応じて変動します。

## 支出を制限する

Code Review には、上限が設定されるまで、プランのトライアル中を含め、独自の月間支出上限はありません。Code Review の月間支出上限を設定するには、[claude.ai/admin-settings/usage](https://claude.ai/admin-settings/usage) に移動し、Claude Code Review サービスの上限を構成します。この上限は組織全体に適用されます。

次のいずれかが尽きると、Code Review はレビューをスキップします。

* **Code Review の支出上限**：Claude Code Review サービスに設定した月間上限です。次の請求期間の開始時にリセットされ、上限を引き上げればそれより早くレビューが再開されます。
* **組織の支出上限**：使用クレジットに対する組織全体の月間支出上限です。同じページで引き上げられます。
* **使用クレジットの残高**：組織の使用クレジットの残高です。同じページでクレジットを追加できます。

また、残りの額が 1 回のレビューの想定コストを下回った時点でも、Code Review はレビューをスキップします。これらの場合、開発者には [PR へのコメント](https://code.claude.com/docs/ja/code-review-troubleshooting.md#review-didn’t-run-and-the-pr-shows-a-budget-message)が表示されます。

支出を監視するには、[分析ダッシュボード](#view-usage)を使用します。

### リポジトリの月間支出上限を設定する

Owner はリポジトリの月間支出上限を設定できます。Code Review と [PR Steward](https://code.claude.com/docs/ja/pr-steward.md) には別々の上限があり、どちらか一方または両方を設定できます。組織のその他の上限も引き続き適用されます。金額は割引適用前の定価による米ドル建てで、支出は毎月 1 日（UTC）にリセットされます。

リポジトリの上限は、その **Edit** ダイアログで設定します。

1. [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review) で、リポジトリの横にある **Edit** をクリックします。
2. **Monthly spend limit** 行で、**Add limit** または **Change** をクリックします。
3. **Code review** または **Steward** フィールドに金額を入力します。
4. **Save** をクリックします。

すべてのリポジトリに共通のデフォルト上限を 1 つ設定するには、**Repositories** テーブルの下にある **Monthly spend limit per repository** 行を使用します。各リポジトリにはその金額全体が割り当てられます。特定のリポジトリにも上限を設定した場合は、その上限がデフォルトを上書きします。

リポジトリの上限を削除するには、そのフィールドをクリアして **Save** をクリックします。デフォルト上限を設定している場合は、それが適用されます。

Code Review と PR Steward では、上限の扱い方が異なります。

* **Code Review**：残りの額が 1 回分に満たなくなると、[有料のレビューをスキップします](https://code.claude.com/docs/ja/code-review-troubleshooting.md#review-didn’t-run-and-the-pr-shows-a-budget-message)
* **PR Steward**：[一時停止または停止し、その前に上限を超えて支出する場合があります](https://code.claude.com/docs/ja/pr-steward-setup.md#set-pr-steward’s-spend-limits)

## 使用状況を確認する

[claude.ai/analytics/code-review](https://claude.ai/analytics/code-review) に移動すると、組織全体の Code Review のアクティビティを確認できます。

| セクション | 表示内容 |
| :- | :- |
| PRs reviewed by Code Review | 選択した期間にレビューされたプルリクエストの日ごとの件数 |
| Code Review cost | 今月これまでの Code Review の支出 |
| Code Review feedback | 開発者が問題に対処したために自動的に解決されたレビューコメントの件数 |
| Code Review findings | 選択した期間に Claude が投稿したレビューにおける、[重大度レベル別の検出結果](https://code.claude.com/docs/ja/code-review-pull-requests.md#severity-levels)の日ごとの件数 |
| Repository breakdown | リポジトリごとのレビューされた PR、解決されたコメント、レビュー実行の件数と、推定コストおよび PR ごとのビュー |

Code Review cost カードには、当月が選択されている場合にのみ金額が表示されます。分析のコスト数値は請求書と異なる場合があります。Repository breakdown のコストは割引やクレジットを適用する前の定価で推定されており、Claude がプルリクエストに投稿したレビューのみが対象です。請求書と一致する正確な支出については、Anthropic の請求書を参照してください。

## 関連リソース

* [Code Review をセットアップする](https://code.claude.com/docs/ja/code-review-setup.md)：各リポジトリでレビューレベルとレビューの実行タイミングを選択する場所
* [プルリクエストでレビューを確認・依頼する](https://code.claude.com/docs/ja/code-review-pull-requests.md)：コメントコマンド、フォークからのプルリクエスト、レビューがスキップされたときに開発者に表示される予算メッセージ
* [Code Review](https://code.claude.com/docs/ja/code-review.md)：レビューで確認される内容と投稿される内容
* [コストを効果的に管理する](https://code.claude.com/docs/ja/costs.md)：Claude Code のその他の機能における支出管理と使用状況の追跡
