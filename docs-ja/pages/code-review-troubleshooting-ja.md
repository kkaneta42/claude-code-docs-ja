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

# Code Review のトラブルシューティング

> 開始されなかった、失敗した、または予算のためにスキップされた Code Review の修正、表示されない指摘事項の確認、セットアップと `REVIEW.md` の問題の解決を行います。

プルリクエストで [Code Review](https://code.claude.com/docs/ja/code-review.md) のトラブルシューティングを行うには、まず **Claude Code Review** チェック実行を確認してください。そのタイトルから、レビューがどこまで進んだかがわかります。

## レビューがどこまで進んだかを確認する

次の表は、プルリクエストの **Claude Code Review** チェック実行でよく表示されるタイトルの意味と、その対処方法を示しています。

| チェック実行のタイトル | 意味 | 対処方法 |
| :- | :- | :- |
| **Code review queued...** または **Code review in progress...** | レビューが開始を待っているか、実行中です | タイトルが変わるまで待ちます |
| **Code review found no issues** | レビューが完了し、指摘事項は投稿されませんでした | プルリクエストに以前のレビューがあった場合は、レビュー本文で[レビューが除外した指摘事項](https://code.claude.com/docs/ja/code-review-pull-requests.md#what-a-later-review-covers)の件数を確認してください |
| 問題が見つかったことを示すタイトル | レビューが完了し、指摘事項があります | 差分上に表示されない場合は、[インラインコメントとして表示されない問題を見つける](#find-issues-that-aren’t-showing-as-inline-comments)を参照してください |
| **Code review skipped — no new changes** | 最新のプッシュ後、Code Review は以前のレビューの結果を維持しました | それでもレビューを受けたい場合は、`@claude review` とコメントします |
| **Code review skipped: PR Steward's own push** | 組織が [PR Steward のプッシュで Code Review をスキップする](https://code.claude.com/docs/ja/pr-steward-setup.md#skip-code-review-on-pr-steward’s-pushes)よう設定しているため、このプッシュはレビューされませんでした | それでもレビューを受けたい場合は、`@claude review` とコメントします |
| **Code review not repeated — earlier findings still open** | 最新のプッシュ後、Code Review は以前のレビューの結果を維持しており、そのレビューの Important の指摘事項がまだ未解決です | 修正をプッシュするか、それでもレビューを受けたい場合は `@claude review` とコメントします。[プッシュ後も以前の結果が維持される場合](https://code.claude.com/docs/ja/code-review-pull-requests.md#when-a-push-keeps-the-earlier-result)を参照してください |
| **Code review failed** または **Code review timed out** | レビューが完了しませんでした | 再実行するには、[失敗またはタイムアウトしたレビューを再トリガーする](#retrigger-a-failed-or-timed-out-review)を参照してください |
| **Code review not run: no policy rule uses it** | リポジトリの Claude Approvals ポリシーにより、自動レビューが実行されませんでした | [Code review not run: no policy rule uses it](#code-review-not-run-no-policy-rule-uses-it) を参照してください |
| **Code review declined** | レビューは実行されませんでした | チェック実行の概要を読んでください。予算または支出上限について記載されている場合は、[レビューが実行されず、PR に予算に関するメッセージが表示される](#review-didn’t-run-and-the-pr-shows-a-budget-message)を参照してください |
| チェック実行なし | レビューが開始されていません | `@claude review` とコメントします。その後もチェック実行が表示されない場合は、[コメントコマンドでレビューが開始されなかった](#a-comment-command-didn’t-start-a-review)を参照してください |

## レビューが開始されなかった

**Claude Code Review** のチェック実行が表示されない場合や、レビューがスキップされたというコメントを Claude が投稿した場合は、以下のケースを参照してください。そのうちの 1 つは、レビューが実行されなかったことをタイトルが示しているチェック実行に関するケースです。

### コメントコマンドでレビューが開始されなかった

`@claude review` とコメントした後、プルリクエスト上で **Code review queued...** または **Code review in progress...** というタイトルの **Claude Code Review** チェック実行を探してください。コメントに 👀 リアクションが付いても、レビューが行われることは確定しません。チェック実行が表示されない場合は、次の各原因を確認してください。

* **このリポジトリで Code Review がオンになっていない**：Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)に[リポジトリを追加する](https://code.claude.com/docs/ja/code-review-setup.md#add-more-repositories)よう依頼してください。[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) ポリシーが Claude のレビューを読み取る場合は、`@claude review` のみを含む新しいコメントでもレビューを開始できます。
* **コメントが条件を満たしていない**：コマンドをインラインコメント、レビュー本文、または編集に記述した場合は、新しいトップレベルのコメントの先頭に改めて投稿してください。その他の要件については、[コメントコマンドの条件](https://code.claude.com/docs/ja/code-review-pull-requests.md#comment-commands)を参照してください。
* **書き込みアクセス権がない**：リポジトリに対する write、maintain、または admin の権限が必要です。フォークからのプルリクエストの場合は、ベースリポジトリに対する権限が対象になります。プルリクエストが自分のものでない場合、Claude は[ヒント](https://code.claude.com/docs/ja/code-review-setup.md#turn-tip-comments-on-or-off)として「No review was started: manual reviews can only be requested by someone with write access to this repository.」と返信することがあります。書き込みアクセス権を持つ人に代わりにコメントしてもらってください。
* **予算が尽きた**：Claude は「⚠️ Code review skipped」で始まるコメントを投稿します。[レビューが実行されず、PR に予算に関するメッセージが表示される](#review-didn’t-run-and-the-pr-shows-a-budget-message)を参照してください。

### Code review not run: no policy rule uses it

**Claude Code Review** チェックにこのタイトルが表示される場合、リポジトリに [Claude Approvals](https://code.claude.com/docs/ja/approvals.md) ポリシーファイルがあり、そのポリシーがこのプルリクエストに対してレビューを求めていないことを意味します。それでもレビューを受けるには、プルリクエストに `@claude review` とコメントしてください。自動レビューを再び有効にするには、[`verdict` を持ち、変更されたファイルに一致するルールで Code Review を指定してください](https://code.claude.com/docs/ja/approvals-policy#advisory)。

### レビューが実行されず、PR に予算に関するメッセージが表示される

組織の予算でレビューをまかなえない場合、Code Review はレビューをスキップし、Claude はプルリクエストに「⚠️ Code review skipped」で始まるコメントを投稿します。場合によっては、**Code review declined** というタイトルのチェック実行も表示されます。

コメントの文言から、レビューがスキップされた理由がわかります。

* **「has reached its monthly code review spending cap」**：[Code Review の月間支出上限](https://code.claude.com/docs/ja/code-review-costs.md#limit-your-spend)に達しました。レビューは次の請求期間の開始時に再開されます。それより早く再開するには、Owner に上限の引き上げを依頼してください。
* **「monthly spend limit for this repository is used up」**：[リポジトリの月間支出上限](https://code.claude.com/docs/ja/code-review-costs.md#set-a-monthly-spend-limit-for-a-repository)の残りが、次のレビューを行うには不足しています。Owner に上限の引き上げを依頼するか、毎月 1 日（UTC）に支出がリセットされるまでお待ちください。
* **「has no extra usage available to pay for this review」**：組織の[使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)残高がなくなったか、組織全体の月間支出上限に達しました。Owner に[使用クレジットの追加またはその上限の引き上げ](https://code.claude.com/docs/ja/code-review-costs.md#limit-your-spend)を依頼してください。
* **「is too low to start another review」**：予算または残高の残りが、1 回のレビューにかかる想定コストを下回っています。Owner に[上限の引き上げまたは使用クレジットの追加](https://code.claude.com/docs/ja/code-review-costs.md#limit-your-spend)を依頼してください。

予算が回復したら、プルリクエストに `@claude review` とコメントして、スキップされたレビューを実行してください。[コメントコマンドの条件](https://code.claude.com/docs/ja/code-review-pull-requests.md#comment-commands)が適用されるため、コメントする人には書き込みアクセス権が必要です。

## 失敗またはタイムアウトしたレビューを再トリガーする

チェック実行の概要に「The review session was interrupted before it could finish. A new review of this commit has been queued automatically.」と表示されている場合は、新しいレビューを待ってください。

それ以外で、チェック実行のタイトルが **Code review failed** または **Code review timed out** の場合は、コメントまたは再実行でレビューをもう一度実行してください。

* **`@claude review` とコメントする**：プルリクエストにトップレベルのコメントとして投稿します。
* **Re-run をクリックする**：プルリクエストが[フォークからのもの](https://code.claude.com/docs/ja/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks)でない場合は、GitHub の **Checks** タブで **Claude Code Review** チェックの **Re-run** をクリックします。

## インラインコメントとして表示されない問題を見つける

チェック実行のタイトルが問題が見つかったことを示しているのに、差分上にインラインのレビューコメントが表示されない場合は、指摘事項が表示される次の別の場所を確認してください。

* **チェック実行の表**：**Checks** タブを開き、**Claude Code Review** を選択します。重大度の表には、GitHub によってインラインコメントが拒否された指摘事項も含め、指摘事項がファイル、行、概要とともに一覧表示されます。
* **Files changed のアノテーション**：PR の **Files changed** タブを開きます。行が特定されているもののインラインコメントとして投稿されなかった指摘事項は、該当する行のアノテーションとしてそこに表示されます。
* **ファイル全体へのコメント**：PR の **Conversation** タブを開き、ファイル全体に対する Claude からのコメントを探します
* **レビュー本文**：**Conversation** タブで、Claude のレビュー内にある **Additional findings** 見出しを探します

## チェック実行に REVIEW\.md が記載されている

チェック実行に表示される `REVIEW.md` に関するメッセージのうち、次の 4 つを取り上げます。

* **「This review applied the repository's review instructions (REVIEW\.md) from its default branch, which is not protected against direct pushes.」**：レビューはルートのファイルのみを読み込みました。ブランチを保護すると何が変わるかについては、[REVIEW.md の読み込み元ブランチ](https://code.claude.com/docs/ja/code-review-customize.md#which-branch-review-md-is-read-from)を参照してください。
* **「were not applied to this review: branch protection could not be confirmed」**：レビューはすべての `REVIEW.md` をスキップしました。
* **「they link to a file this pull request modifies, or carry more links than the review checks」**：レビューはルートの `REVIEW.md`、またはメッセージに示された数のサブディレクトリの `REVIEW.md` ファイルをスキップしました。スキップされたファイルについて、次の各原因を確認してください。ルートの `REVIEW.md` の場合は、[それがインクルードするファイル](https://code.claude.com/docs/ja/code-review-customize.md#include-other-files-in-review-md)も確認してください。
  * **リンクが多すぎる**：64 個を超える Markdown リンクが含まれています。リンクを [64 個以下](https://code.claude.com/docs/ja/code-review-customize.md#include-other-files-in-review-md)に減らしてください。
  * **レビューが解析できないリンク**：不正な形式の Markdown リンクが含まれています。リンクを修正するか削除してください。
  * **変更されたファイルへのリンク**：このプルリクエストが変更するファイルまたはフォルダーにリンクしており、レビューはそのリンクを含む行だけを除外することができませんでした。ルールを `REVIEW.md` 自体に記述してください。
* **「include line(s) in the root REVIEW\.md were skipped on this review」**：ルートの `REVIEW.md` は適用されましたが、それらの行で指定されたファイルは適用されませんでした。[REVIEW.md に他のファイルをインクルードする](https://code.claude.com/docs/ja/code-review-customize.md#include-other-files-in-review-md)の一覧を確認し、スキルの場合は[スキルファイルをインクルードする](https://code.claude.com/docs/ja/code-review-customize.md#include-a-skill-file)の一覧も確認してください。

## セットアップの問題

これらのケースは、Owner または Claude Ship 管理者が [Code Review をセットアップする](https://code.claude.com/docs/ja/code-review-setup.md)際に発生します。

### Add a repository にリポジトリが表示されない

ダイアログには長いリストの一部しか読み込まれないため、まずリポジトリを名前で検索してください。ダイアログにリポジトリが表示されるのは、Claude GitHub App がそのリポジトリにアクセスできる場合のみです。**Install GitHub App** をクリックし、アプリにリポジトリへのアクセス権を付与してください。リポジトリが1つも表示されていない場合、**Install GitHub App** はダイアログ内のボタンとして表示されます。それ以外の場合は、ダイアログの GitHub 組織フィルターメニューの下部にあります。

### テスト用のプルリクエストにチェック実行が表示されない

[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review) で、**Review** の下のスイッチがオンになっていること、および **Repositories** にリポジトリが表示されていることを確認してください。また、Claude GitHub App がそのリポジトリにアクセスできることも確認してください。自動レビューが設定されたリポジトリでは、ドラフトのプルリクエストをレビュー準備完了としてマークしてください。**Manual (@claude review)** に設定されたリポジトリでは、`@claude review` とコメントして最初のレビューを開始してください。

## 関連リソース

* [プルリクエストでレビューを読む・依頼する](https://code.claude.com/docs/ja/code-review-pull-requests.md)：指摘事項とチェック実行の意味、およびコメントコマンド
* [Code Review をセットアップする](https://code.claude.com/docs/ja/code-review-setup.md)：Owner および Claude Ship 管理者向けに、Code Review をオンにしてリポジトリを管理する方法
* [Code Review のコストと使用量](https://code.claude.com/docs/ja/code-review-costs.md)：予算に関するメッセージの原因となる支出上限
* [Code Review をカスタマイズする](https://code.claude.com/docs/ja/code-review-customize.md)：レビューがどの `REVIEW.md` を読み込むか
