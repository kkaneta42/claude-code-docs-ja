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

# /eval-builder でコードレビューをテストして調整する

> 過去のバグのうち `/code-review` がどれを検出できるかを確認し、その結果をもとに `REVIEW.md` を調整し、Claude Approvals の分類器をテストします。

`/eval-builder` コマンドは、リポジトリの過去のバグのうち [`/code-review`](https://code.claude.com/docs/ja/code-review-local) が見逃すものを示し、より多くのバグを検出できるように [`REVIEW.md`](https://code.claude.com/docs/ja/code-review-customize#use-review-md-for-review-only-rules) のルールを書く手助けをします。

このコマンドは、Git 履歴にある古いプルリクエストに対して `/code-review` を実行する eval を構築し、そのレビューでバグを検出できたかどうかを確認します。

初めて `/eval-builder` を実行すると、Claude が次の手順を案内します。

1. **過去のバグを見つける**：Claude は、ユーザーが後で修正したバグを持ち込んだプルリクエストを見つけ、テストセットとして保存します。
2. **レビューをテストする**：`/code-review` がセット内の各プルリクエストをマージ時点の状態でレビューし、どのバグを検出できるかを確認します。
3. **ギャップを埋める**：見逃したバグに対するルールを `REVIEW.md` に追加し、再度テストを実行してルールが役立ったかどうかを確認します。

`/eval-builder` では、[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) の[カスタム分類器をテストする](#test-a-claude-approvals-classifier)こともできます。

## `/eval-builder` を使用するタイミング

次のような場合に `/eval-builder` を使用します。

* **自分のコードで `/code-review` を評価したい場合**：どの過去のバグを検出でき、どこにギャップがあるかを確認します
* **バグがレビューをすり抜けた場合**：`/code-review` がそのバグを見逃した理由を突き止め、`REVIEW.md` のルールでギャップを埋めます
* **ルートの `REVIEW.md` を変更する場合**：マージする前に、その変更が役立つかどうかを確認します

## `/eval-builder` の要件

`/eval-builder` はパブリックベータ版です。使用するには、次のものが必要です。

* [Claude サブスクリプション](https://code.claude.com/docs/ja/feature-availability.md#features-that-require-a-claude-subscription)。API キーはサポートされていないため、シェルまたは設定で [`ANTHROPIC_API_KEY` 環境変数](https://code.claude.com/docs/ja/authentication#authentication-precedence)を設定している場合は、Claude Code を起動する前に削除してください。
* Claude Code v2.1.346 以降
* テレメトリがオンのままであること。`DISABLE_TELEMETRY`、`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`、および[その他いくつかの設定](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)は `/eval-builder` をオフにします。
* バグ修正またはリバートを含む履歴を持つ Git リポジトリの完全なクローン
* コードレビューの eval では、レビューの実行と採点のために、Claude Opus 5 以外のセッション[モデル](https://code.claude.com/docs/ja/model-config.md#setting-your-model)（Claude Opus 5.5 など）
* ネイティブ Windows でのコードレビューの eval では、[Git Bash](https://code.claude.com/docs/ja/setup.md#install-on-native-windows)

Claude サブスクリプションでは、[HIPAA が有効](https://code.claude.com/docs/ja/hipaa-setup.md)になっている組織は `/eval-builder` を利用できません。

## `/eval-builder` を使用して `/code-review` をテストする

eval を開始するには、ターミナルでリポジトリのルートにて Claude Code を開き、プロンプトで `/eval-builder` を実行します。

```text theme={null}
/eval-builder
```

その後、Claude がテストセットの構築、eval の実行、セットの拡充、`REVIEW.md` の調整を案内します。コマンドを再度実行すると、Claude は保存済みのセットを再利用します。

### テストセットを構築する

テストセットは、`/code-review` を実行する過去のプルリクエストのリストです。一部はユーザーが後で修正したバグを持ち込んだもので、残りは既知のバグがない正常なものです。

Claude がプルリクエストを見つけ、ユーザーがそれを確認します。

1. インシデントを記録している場所を Claude に伝えるか、Git 履歴のみを使用させます。Claude は、バグを持ち込んだプルリクエストを最大 3 件と、それに類似した正常なプルリクエストを見つけます。
2. 各プルリクエストが実際にそのバグを持ち込んだこと、および説明が正しいことを確認します。その後、セットを `.claude/code-review/eval/` フォルダに保存するよう Claude に指示します。

テストセットをチームと共有するには、そのフォルダをコミットします。

### eval を実行する

eval は、テストセット内の各プルリクエストに対して `/code-review` を実行し、既知のバグを報告するかどうかを確認します。開始するには、Claude が実行を提案したときに承認します。デフォルトでは、`/code-review` は各プルリクエストを `high` effort で 3 回レビューします。

> [!NOTE]
>
> テストセットの構築と eval の実行は、どちらも使用量にカウントされます。各実行の前に、Claude はレビュー数と実行のコスト上限を表示しますが、合計がその上限を超える場合があります。

### eval のスコアを読む

eval が終了すると、Claude は既知のバグのうち `/code-review` が検出した数と、正常なプルリクエストに対して付けたコメントの数を表示します。

次の短縮例は、公開リポジトリでの初回実行のものです。

```text theme={null}
Recall      3 of 4 findings caught
Noise       4.1 comments per review of a healthy PR, 0.3 of them important
```

これらの行は、`/code-review` の成績を示します。

* **Recall**：既知のバグのうち `/code-review` が検出した数。各バグが 1 つの検出項目（finding）であり、1 つのプルリクエストに複数ある場合もあります。そのプルリクエストのレビューの半数を超えるものがそのバグに重要度 important を付けた場合に、そのバグは検出されたとみなされます。
* **Noise**：`/code-review` が正常なプルリクエストをレビューするときに付けるコメントの平均数。この数には、[レビューで非表示にできる細かい指摘（nit）と既存のバグ](https://code.claude.com/docs/ja/code-review-local.md#show-nits-and-pre-existing-bugs)も含まれます。ユーザーが実際のバグとしてラベル付けしたコメントはカウントされません。

> [!NOTE]
>
> これらのスコアは `/code-review` コマンドのものです。GitHub 上のプルリクエストにコメントする [Code Review](https://code.claude.com/docs/ja/code-review.md) サービスは独自のレビューを実行するため、結果が異なる場合があります。

各スコアは、多数のプルリクエストの結果をまとめたものです。`/code-review` がどのバグを見逃したか、またその理由を確認するには、Claude に尋ねてください。結果はテストセットの横に保存されるため、以前の実行についても尋ねることができます。

正常なプルリクエストに付いた重要なコメントを実際のバグとしてラベル付けするには、それらを一覧表示するよう Claude に依頼します。`REVIEW.md` の変更後にノイズが減った場合は、どのコメントが消えたかを Claude に尋ねてください。その中には実際のバグが含まれていた可能性があります。

### テストセットを拡充する

`REVIEW.md` のルールをテストする前に、Claude にテストセットへプルリクエストを追加させます。スコアを比較できる程度に安定させるため、バグを持ち込んだものを少なくとも 20 件、正常なものを同数用意することを目指してください。

別のバグを修正した後は、`/eval-builder` を再度実行し、そのバグを持ち込んだプルリクエストを Claude に追加させます。

### `REVIEW.md` を調整する

テストセットにバグを持ち込んだプルリクエストが 20 件揃うと、eval はその約 3 分の 1 を最終チェック用に確保します。その 3 分の 1 については合計スコアのみが表示されるため、ルールを書く対象にしなかったバグに対してもそのルールが機能するかどうかを判断できます。

各 `REVIEW.md` ルールは、マージする前にテストします。

1. 実行結果を比較可能に保つため、[自動更新を無効にし](https://code.claude.com/docs/ja/setup.md#disable-auto-updates)、同じモデルとテストセットを使い続けます。
2. 同一条件での実行間でスコアがどの程度ばらつくかを確認するため、`REVIEW.md` を変更する前に eval を 2 回実行します。
3. リポジトリのルートにある `REVIEW.md` にルールを追加するか、Claude にルールを提案させます。ファイルがない場合は作成します。
4. eval を再度実行します。Claude は、スコアが `more than chance`（偶然以上）の変化をしたかどうかを示し、ルールを残すべきかどうかを推奨します。
5. [`/code-review` がルールに従う](https://code.claude.com/docs/ja/code-review-local#what-the-review-reads-and-edits)ようにするには、`REVIEW.md` をデフォルトブランチにマージします。マネージドの Code Review サービスも[同じファイルを読み込む](https://code.claude.com/docs/ja/code-review-customize.md#which-branch-review-md-is-read-from)ため、そのレビューも変わる可能性があります。

## `/eval-builder` を使用して Approvals 分類器をテストする

[カスタム分類器](https://code.claude.com/docs/ja/approvals-classifiers.md)の回答をマージ前に確認するには、ターミナルの Claude Code プロンプトで `/eval-builder classifier` に続けて分類器の名前を指定して実行します。[`/eval-builder` の要件](#requirements)に加えて、分類器の [`outputs`](https://code.claude.com/docs/ja/approvals-classifiers#outputs) キーでは `criteria` または `ordinal` 型を使用する必要があります。

次の例は、`change_risk` という名前の分類器をテストします。

```text theme={null}
/eval-builder classifier change_risk
```

Claude が過去のプルリクエストの選定を手伝い、ユーザーはそれぞれに対して分類器が返すべき回答を指定します。

その後、eval はそれらに対して分類器を実行し、正しかった回答の数を表示します。次の短縮された概要がその例です。

```text theme={null}
Right       5 of 6 answers (83%), each by more than half of its case's 3 reviews
Wrong       pr-2092 (high, expected risk = low)
```

誤った回答を修正するには、作業ツリー内の分類器のファイルを変更し、eval を再度実行します。分類器の eval も[使用量にカウントされます](#run-an-eval)。

## 関連リソース

* [`/code-review` でローカルにレビューする](https://code.claude.com/docs/ja/code-review-local)：`/eval-builder` がテストするレビューを実行します
* [Code Review をカスタマイズする](https://code.claude.com/docs/ja/code-review-customize.md)：テストする `REVIEW.md` のルールを書きます
* [Approvals 分類器](https://code.claude.com/docs/ja/approvals-classifiers.md)：テストするカスタム分類器を書きます
