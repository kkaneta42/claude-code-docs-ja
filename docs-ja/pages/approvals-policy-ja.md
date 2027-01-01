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

# Claude Approvals ポリシーファイルリファレンス

> Claude Approvals のポリシーファイル `.claude/approvals.yml` のリファレンスです。キー、ルールの組み合わせ方、承認のカウント方法、ポリシーの例を説明します。

ポリシーファイル `.claude/approvals.yml` は、プルリクエストを誰が承認する必要があるか、また Claude がいつ承認してよいかを [Claude Approvals](https://code.claude.com/docs/ja/approvals.md) に伝えます。

> [!NOTE]
>
> プルリクエストの **Claude Approvals** チェックのタイトルの意味を確認するには、[プルリクエストで Claude Approvals を使用する](https://code.claude.com/docs/ja/approvals-pull-requests.md)を参照してください。

## ポリシーファイルの仕組み

ポリシーファイルはルールのリストです。各ルールは、対象とするファイルを `paths` で指定し、それらを変更するプルリクエストに何が必要かを示します。

* **`seats`**: 承認する必要がある人数
* **`claude`**: Claude が `approves`（承認する）、`comments`（コメントする）、`blocks`（ブロックする）のいずれを行うか
* **`override`**: 別の判定。その `if` が true の間、ルール自身の判定を置き換えます

次のポリシーファイルは、[Claude Approvals をセットアップする](https://code.claude.com/docs/ja/approvals-setup.md#let-claude-approve-when-code-review-passes)で出発点として使うものです。変更には 2 人の承認を求め、Claude のレビューがパスした場合は 1 人で済みます。どちらの場合も、プルリクエストの作成者を 1 人としてカウントできます。

```yaml theme={null}
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people. When Claude's review passes, one is enough and Claude approves."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    override:
      - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }
  - purpose: "A change in a .claude folder takes two people."
    paths: ["**/.claude/**"]
    nested: inherit
    verdict: { claude: comments, seats: 2 }
```

このファイルの各行はそれぞれ 1 つの役割を担います。

| 行 | 役割 |
| :- | :- |
| [`mode: observe`](#top-level-keys) | **Claude Approvals** チェックが、ルールによって何が決まるかを表示します。ルールを適用するにはこの行を削除します |
| `purpose` | ルールが存在する理由を示します |
| [`paths: ["**"]`](#paths) | 1 つ目のルールはすべてのファイルにマッチします |
| [`verdict`](#verdict) | 2 人が承認する必要があり、[作成者を 1 人としてカウントできます](#whether-a-pull-request’s-author-counts)。Claude はコメントし、承認はしません |
| [`override`](#override) | [`claude/code_review`](https://code.claude.com/docs/ja/approvals-classifiers#classifiers-anthropic-provides) が `pass` を示している間は、作成者であってもよい 1 人で十分になり、Claude は承認できます |
| `paths: ["**/.claude/**"]` | 2 つ目のルールは、任意の `.claude/` ディレクトリ配下のファイルにマッチします。これにはポリシーファイル自体も含まれます |
| [`nested: inherit`](#policy-files-in-subdirectories) | ポリシーを適用した後、独自のポリシーファイルを持つサブディレクトリでも 2 つ目のルールを有効に保ちます |

`.claude/` 配下のファイルは両方のルールにマッチします。Approvals は[適用される判定のうち最も厳しいものを採用する](#how-rules-combine-into-one-verdict)ため、ポリシーを適用した後は、2 つ目のルールに `override` がないことから、そのファイルへの変更には 2 人が必要です。

## ポリシーファイルの配置場所

ポリシーファイルをリポジトリのルートに `.claude/approvals.yml` として保存し、デフォルトブランチにマージします。Approvals はデフォルトブランチからポリシーファイルを読み込むため、マージされた時点でファイルのルールが適用されます。

ファイル名を `.claude/approvals.yaml` にすることもできます。Approvals は `.yml` ファイルがない場合にこれを読み込みます。

### ポリシーファイルへの変更が有効になるタイミング

ポリシーファイルへの変更がオープンなプルリクエストにある間、Approvals は変更されたファイルのエラーをチェックすることがありますが、そのルールは一切適用しません。そのプルリクエストについては、デフォルトブランチ上のルールが判断します。

変更がマージされると、新しいプルリクエストには新しいルールが適用され、オープン中のプルリクエストには次回の評価から適用されます。Approvals はその後数分間、以前のコピーを読み込むことがあります。オープン中のプルリクエストを今すぐ評価するには、[`@claude approvals rerun`](https://code.claude.com/docs/ja/approvals-pull-requests#comment-commands-for-approvals) とコメントします。

### サブディレクトリのポリシーファイル

ルートのポリシーファイルとは別に、あるディレクトリに独自のルールを与えるには、`services/billing/.claude/approvals.yml` のように、そのディレクトリ内に `.claude/approvals.yml` を追加します。

変更された各ファイルについて、Approvals はそのファイルのディレクトリから上へたどります。変更されたファイルをカバーし、かつそのファイルに[適用される](#how-rules-combine-into-one-verdict) `verdict` キー付きのルールを含む、最初の適用モードのポリシーファイルが、そのファイルについて判断します。

* **最も近いポリシーファイルが判断する**: ルートのポリシーファイルより少ない要件にすることもできます。それより上位では、`nested: inherit` が指定されたルールが引き続きカウントされます。親のポリシーファイルは、`nested: bypass` で[それをバイパス](#how-rules-combine-into-one-verdict)できます。
* **`paths` はそのディレクトリを起点とする**: `services/billing/.claude/approvals.yml` では、`services/billing/api/` 配下のファイルにマッチさせるには `api/**` と記述します
* **`locals` は下位に届く**: ポリシーファイルでは、その上位にあるポリシーファイルの locals を使用できます
* **各ポリシーファイルは独自の `mode` を持つ**: ルートのポリシーファイルが observe モードの間、ディレクトリの適用モードのポリシーファイルの下では、`nested: inherit` ルールも含め、そのルールは一切カウントされません
* **一部のカスタム分類器は `advisory` の下にのみ置く**: これは、[`tools`](https://code.claude.com/docs/ja/approvals-classifiers#tools) に `reviewers` または `labels` が含まれる分類器、または `merge` のない[入力](https://code.claude.com/docs/ja/approvals-classifiers.md#inputs)を持つ分類器です。`if` のない適用ルールに記載してください。ルールがその結果を読み取る場合、ディレクトリのポリシーファイル配下のプルリクエストでは、チェックに **Cannot evaluate: classifier outside advisory** と表示されることがあります

## ポリシーファイルの構文

ポリシーファイルのすべての部分で次の構文に従ってください。

* **キーと固定値**: キー、および `observe` や `approves` などの固定値は小文字で記述します。Approvals は未知のキーを含むファイルを拒否します
* **目的、パターン、条件**: すべての目的、`paths` パターン、条件をダブルクォートで囲みます
* **`!` 項目**: 条件の外にある各 `"!"` 項目はダブルクォートで囲み、条件の中にある項目はシングルクォートで囲みます。Approvals はクォートされていない `!` 項目を含むファイルを拒否します
* **YAML**: ファイルは 1 つの YAML ドキュメントにまとめてください。そうしないと Approvals はファイルを拒否します。アンカー、エイリアス、`!!` タグは少なくとも警告の対象になります

## トップレベルのキー

以下のキーはファイルのトップレベルに記述します。

| キー | 必須 | 値 | デフォルト | 説明 |
| :- | :- | :- | :- | :- |
| `version` | はい | `1` | | スキーマのバージョン。引用符なしの数値で指定します |
| `rules` | はい | [ルール](#rule-keys)のリスト | | ルールの順序は関係ありません |
| `mode` | いいえ | `enforce`、`observe` | `enforce` | `observe` はルールがどのような判定を下すかを表示し、ファイル内のすべてのルールに適用されます。それでも中立にならないチェックや、他のブランチへのプルリクエストについては、[observe モードでの承認](https://code.claude.com/docs/ja/approvals-pull-requests.md#approvals-in-observe-mode)を参照してください |
| `nested` | いいえ | `overwrite`、`inherit`、[`bypass`](#organization-rules-and-repository-rules) | `overwrite` | このファイルのルールのデフォルトです。[サブディレクトリ内のポリシーファイル](#policy-files-in-subdirectories)を参照してください |
| `run` | いいえ | `sequential`、`parallel` | `sequential` | このファイルのルールのデフォルトです。[分類器が実行されるタイミング](https://code.claude.com/docs/ja/approvals-classifiers.md#when-a-classifier-runs)を参照してください |
| `locals` | いいえ | 名前と値のマップ | | 再利用する値です。[`locals` と `use`](#locals-and-use) を参照してください |

## ルールのキー

ポリシーファイルにルールを追加するには、ルールに `purpose` キーと `paths` キー、および `verdict`、`advisory`、`findings` キーのうち少なくとも 1 つを指定します。

ルールには次のキーを記述できます。

| キー | 型 | デフォルト | 説明 |
| :- | :- | :- | :- |
| `purpose` | 1 行のテキスト | 必須 | ルールが存在する理由 |
| [`paths`](#paths) | パターンのリスト | 必須 | ルールが一致する変更済みファイル |
| [`verdict`](#verdict) | マップ | | Claude が何をするか、および誰が承認する必要があるか |
| [`if`](#if) | 条件 | `true` | 条件が true の間だけルールが適用される |
| [`override`](#override) | リスト | | それぞれ条件付きの別の判定 |
| [`advisory`](#advisory) | 分類器のリスト | | 実行されるが何も決定しない分類器 |
| [`reuse`](#reuse) | 条件またはマップ | | 差分を変更するプッシュの後も、どの以前の[承認](#earlier-approvals-after-a-new-push)と[分類器の回答](https://code.claude.com/docs/ja/approvals-classifiers.md#when-a-classifier-runs)が引き続き有効か |
| [`findings`](#findings) | マップ | リストなし | 分類器の指摘をクローズできる人 |
| [`use`](#locals-and-use) | `"@name"` のリスト | | キーがルールにコピーされるローカル |
| `mode` | `enforce`、`observe` | ファイルの値 | enforce モードのルールだけが、ファイルに[適用されるか、ファイルをカバーする](#how-rules-combine-into-one-verdict) |
| `nested` | `overwrite`、`inherit`、`bypass` | ファイルの値 | `inherit` は、下位のポリシーファイルのもとでもルールを有効に保つ。`verdict` を持つルールでは、[`bypass`](#organization-rules-and-repository-rules) は、下位のポリシーファイルのルールおよびこのファイルの `overwrite` ルールに代えて、このルールを適用する |
| `run` | `sequential`、`parallel` | ファイルの値 | ルール自身の分類器を順番に開始するか、同時に開始するか |

### `paths`

各パターンは、`.claude` フォルダを含むディレクトリからのパスとして記述します。移動されたファイルは、古いパスと新しいパスの両方でカウントされます。

| パターン | 一致するもの |
| :- | :- |
| `*` | 1 つのフォルダ内の任意の文字列 |
| `**` | 任意の数のフォルダ（ドットフォルダも含む）。`**/*.go` のように、セグメント全体である必要がある |
| `{a,b}`、`[ab]`、`?` | 選択肢、集合のうち 1 文字、任意の 1 文字 |
| `infra/**` | フォルダ内のすべてのファイル。単なる `infra` はその中のどのファイルにも一致せず、`infra/` は拒否される |
| `*.md` | ポリシーファイルの `.claude` フォルダと同じ階層にある Markdown ファイル。任意の深さを対象にするには `**/*.md` と記述する |
| `"!docs/**"` | このルールに限り、該当ファイルを除外する。ルールには `!` のないパターンが少なくとも 1 つ必要 |

### `if`

条件は `true`、`false`、または左側にファクト名か分類器名を置いた 1 つの二重引用符付き文字列（`"pr/files_changed > 50"` など）として記述します。

* **演算子**: `=`、`!=`、`<`、`<=`、`>`、`>=`
* **結合**: 大文字の `AND` と `OR`。両者を混在させる場合は括弧を使用します。
* **リスト**: `pr/authors` と `pr/approved_by` の前には `ANY` または `ALL` を記述します。条件がより緩い判定につながる場合は `ALL` を使用します。`ANY` では、リストに含まれる作成者が 1 人いるだけで、他の全員のコミットに対してもルールが緩和されてしまいます。より厳しい判定につながる場合は `ANY` を使用します。`ALL` では、リストに含まれない作成者が 1 人いるだけでルールが無効になってしまいます。空のリストをテストするには、`"pr/approved_by = empty"` のようにどちらも記述しません。
* **引用符**: ログイン名、ブランチパターン、または[人のリスト](#people-lists)内の `!` 付き項目全体は、`"ANY pr/authors = [humans, '!acme/interns']"` のように単一引用符で囲みます。チーム、`bot:` 名、`!` のないファクトは、`"ALL pr/authors = ['ana-acme', acme/payments]"` のように引用符で囲みません。
* **分類器**: `claude/code_review = pass`、`repo/change_risk <= medium`、および[ルールから分類器の回答を読み取る](https://code.claude.com/docs/ja/approvals-classifiers.md#read-a-classifier’s-answer-from-a-rule)に記載されているその他の形式

ファクトはプルリクエストまたはそのリポジトリから得られます。

| ファクト | 例 | 保持する内容 |
| :- | :- | :- |
| `pr/files_changed`、`pr/files_added`、`pr/files_removed` | `"pr/files_changed > 50"` | プルリクエスト全体での件数 |
| `pr/diff_lines` | `"pr/diff_lines <= 20"` | プルリクエスト全体で変更された行。画像などのバイナリファイルが 1 つあるだけで、設定したどの数値よりも件数が大きくなることがある |
| `rule/files_changed`、`rule/files_added`、`rule/files_removed` | `"rule/files_changed = pr/files_changed"` | このルールの `paths` に一致するファイルの中での件数 |
| `pr/authors` | `"ALL pr/authors = bot:dependabot"` | [既知の作成者](#whether-a-pull-request’s-author-counts): コミットを作成またはプッシュしたアカウント、およびプルリクエストを作成したアカウント。クラウドセッションからのコミットについては、[人のリスト](#people-lists)を参照 |
| `pr/opened_by` | `"pr/opened_by = acme/release"` | プルリクエストを作成したアカウント。bot のプルリクエストに他の誰かがプッシュすると、`pr/opened_by = bot:dependabot` に対する上書きは、ルールが求めるものを引き下げなくなる |
| `pr/approved_by` | `"ANY pr/approved_by = acme/security"` | 現在の差分を承認した、書き込みアクセス権を持つアカウント（作成者と Claude を除く）。ボットは、条件の右側にある[ユーザーリスト](#people-lists)に含まれている場合にのみカウントされます。`ANY` や `ALL` を付けずに `= empty` と `!= empty` も指定できます |
| `pr/base` | `"pr/base = 'release/**'"` | プルリクエストの対象ブランチ |
| `settings/repo_visibility` | `"settings/repo_visibility = public"` | リポジトリの可視性: `public`、`internal`、`private` のいずれか。 |

ルールに `if` キーを指定する場合は、同じファイルに対して、`verdict` キーを持ち `if` キーを持たない 2 つ目のルールを追加してください。2 つ目のルールは、条件が false の場合にも[適用されます](#how-rules-combine-into-one-verdict)。

次の例では、50 を超えるファイルを変更するプルリクエストには 2 人が必要で、それより小さいプルリクエストには 1 人が必要です。

```yaml theme={null}
# .claude/approvals.yml 内、rules の下に記述
  - purpose: "A large change takes two people."
    paths: ["src/**"]
    if: "pr/files_changed > 50"
    verdict: { claude: comments, seats: 2 }
  - purpose: "Every change takes one person."
    paths: ["src/**"]
    verdict: { claude: comments, seats: 1 }
```

### `verdict`

`verdict` は、Claude が何をするか、および誰が承認する必要があるかを指定します。ルールの `verdict` には `claude` を記述し、`claude` が `blocks` である場合を除き `seats` も記述します。

| フィールド | 値 | 説明 |
| :- | :- | :- |
| `claude` | `approves`、`comments`、`blocks` | `approves`: [適用されるすべてのルールがそう指定し、変更されたすべてのファイルがカバーされている](#how-rules-combine-into-one-verdict)場合、**Claude Approvals** チェックに合格すると Claude は承認レビューを投稿できます。`comments`: Claude は承認しません。`blocks`: チェックは失敗します |
| `seats` | `0` から `16`、または最大 8 個のセットのリスト | ルールが求める[アカウント](#how-people’s-approvals-are-counted)の数。作成者も[その 1 人になれる](#whether-a-pull-request’s-author-counts)。数値 `N` は `[{ count: N, from: humans }]` の省略形。`claude: blocks` と併用すると拒否される |
| `max_age` | 整数と `s`、`m`、`h`、`d` のいずれか（`1m` から `83d` まで） | 評価結果が有効な期間。それを過ぎると、チェックは **Results are older than the policy allows** というタイトルで失敗する |

`seats` の各セットには、`1` から `16` までの `count` と、[人のリスト](#people-lists)である `from` を指定します。すべてのセットが満たされる必要があり、1 人が複数のセットのシートを満たすこともできます。

### 人のリスト

人のリストはアカウントを指定します。[`seats`](#verdict) の下のセットの `from` として、または [`findings`](#findings) の下に、1 つの項目として、または角括弧で囲んだリストとして記述します。カウントされるのは、リポジトリへの書き込み権限を持つアカウントだけです。

| 項目 | 意味 |
| :- | :- |
| `humans` | 作成者を含むすべての人。スクリプトやエージェントが操作するユーザーアカウントであるマシンユーザーは人としてカウントされる。Claude のクラウドセッションがコミットに使用する `claude` ユーザーアカウントはカウントされない |
| `bots` | Claude のアプリや `github-actions` を含む、すべての bot と GitHub App |
| `everyone` | `humans` と `bots` を合わせたもの。角括弧なしで単独で記述する |
| `nobody` | 誰もいない。`findings` の下でのみ、単独で記述する |
| `ana-acme` | 1 つのログイン名。条件内では単一引用符で囲む |
| `acme/payments` | リポジトリの GitHub 組織のチーム |
| `bot:dependabot` | `[bot]` サフィックスなしの 1 つの bot。`bot:claude` は Claude のアプリを意味する |
| `pr/authors`、`pr/opened_by` | そのファクトが保持するアカウント |
| `"!pr/authors"` | アカウントを除外する。引用符で囲み（条件内では単一引用符）、`!` のない項目と並べて記述する |

セットの `from` リストが Claude を含む場合（たとえば `bots`、`everyone`、`bot:claude` を通じて）、かつ適用されるすべての判定が `approves` を指定している場合、Approvals は Claude をそのセットにカウントできます。その結果、**Claude Approvals** チェックは人によるレビューなしに合格する可能性があります。

`pr/authors` に対する[条件](#if)では、`bot:claude` は Claude のアプリに一致することがあります。github.com では、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)が作成して署名したコミットにも一致することがあります。`ALL` を使用する場合、リストには、プルリクエストを作成した人など、`pr/authors` に含まれる他のすべてのアカウントも含める必要があります。その場合、条件は、それらのアカウントが Claude なしで作成したプルリクエストにも一致します。

> [!WARNING]
>
> 書き込みアクセス権を持つ人は誰でも、クラウドセッションに任意のコードをコミットさせることができ、そのコミットは `bot:claude` に一致することがあります。Approvals は、コミットを作成したクラウドセッションが誰のものかを判別できません。

### `override`

上書きは、上書き自身の `if` が true の間、そのルールの判定を変更します。Approvals は `override` リストを上から読み取り、最初に true となった上書きが適用されます。

| キー | 必須 | 説明 |
| :- | :- | :- |
| `if` | はい | [条件](#if) |
| `verdict` | この 3 つのうち少なくとも 1 つ | 記述した各フィールドがルールのものを置き換える。`seats` は全体として置き換えられる |
| `reuse`、`findings` | この 3 つのうち少なくとも 1 つ | ルールの値全体を置き換える |
| `purpose`、`use` | いいえ | ルールの場合と同じ。ここでは `use` で `verdict` と `findings` をコピーできる |

上書きの `if` が分類器を読み取る場合、**Claude Approvals** チェックは通常、分類器の実行を待ちます。

* **実行がまだ進行中の場合**: チェックは進行中のままです。ルールがまだ選択し得るすべての判定を承認がすでに満たしている場合は早く完了することがありますが、分類器の `tools` に [`reviewers`](https://code.claude.com/docs/ja/approvals-classifiers#reviewers) が含まれている場合を除きます。サブディレクトリにポリシーファイルがある場合は、[そのような分類器は `advisory` の下にのみ記述してください](#policy-files-in-subdirectories)
* **[1 つの分類器を再実行した](https://code.claude.com/docs/ja/approvals-pull-requests.md#rerun-one-classifier)場合**: 新しい回答が届くまで、以前の回答がカウントされることがあります
* **実行が回答なしで終了した場合**: 読み取りはその上書きで停止し、ルール自身の `verdict` が適用されます。このため、厳しい判定はルール側に記述してください。
* **回答がないことを検出したい場合**: 回答を読み取る上書きよりも上に、`= error` または `= incomplete` に対する上書きを置きます

> [!WARNING]
>
> プルリクエストの作成者は、`fail` などの回答が出た後であっても、分類器の結果を強制的に `error` または `incomplete` にすることができます。

ルール自身の `if` では、回答のない比較は、条件の他の部分で結果が確定する場合を除き、誰が承認してもチェックを失敗させます。

### `advisory`

ルールを分類器の回答に依存させずに分類器を実行するには、`[claude/code_review, repo/change_risk]` のように、分類器名または呼び出しを `advisory` の下に記述します。

Code Review の自動レビューを維持するには、レビュー対象にしたいファイルに一致するルールで、`claude/code_review` を `advisory` の下に記述するか、`if` で読み取ってください。分類器を指定するルールが `if` を持つか observe モードである場合は、そのルールに `verdict` を指定してください。

`advisory` の下に記述した分類器については、課金されることがあります。

* **`repo/` 分類器**: [実行](https://code.claude.com/docs/ja/approvals-classifiers.md#when-a-classifier-runs)ごとに課金されます
* **`claude/code_review`**: Code Review がオフになっている場合や[レビューの頻度を下げるよう設定されている](https://code.claude.com/docs/ja/code-review-setup.md#set-when-reviews-run)場合でも、[プッシュごとにレビューが課金される](https://code.claude.com/docs/ja/approvals-setup.md#what-approvals-costs)ことがあります

プッシュの後に Approvals が分類器の以前のレビューまたは回答を再利用できるようにするには、enforce モードのルールで、その分類器に対する条件を [`reuse`](#reuse) の下に記述します。それでも、一部のプッシュでは新たな課金対象のレビューが行われることがあります。

### `reuse`

`reuse` は、差分を変更するプッシュの後も、どの以前の承認と分類器の回答が引き続き有効かを、通常は [`claude/diff`](https://code.claude.com/docs/ja/approvals-classifiers#classifiers-anthropic-provides) を読み取る条件のもとで指定します。

次の例では、`claude/diff` の回答が最大でも `same_intent` であり、新しいコミットに対する Claude のレビューが合格した場合に、人の承認を保持できます。

```yaml theme={null}
# .claude/approvals.yml 内、ルールに記述
    reuse:
      seats: "claude/diff <= same_intent AND claude/code_review = pass"
```

`reuse` は次のいずれかの形式で記述します。

| 形式 | 保持できるもの |
| :- | :- |
| `seats: <condition>` | 人の承認 |
| `<classifier>: <condition>` | その分類器の以前の回答 |
| `reuse: <condition>` | 人の承認、およびルールが読み取るか `advisory` の下に記述している分類器の以前の回答 |
| `false` | プッシュがルールのファイルのいずれかを変更した時点で、何も保持しない。ただし、[プッシュの後も引き続きカウントされ得るもの](#what-can-still-count-after-a-push)は除く |

上書きでルールの `reuse` の値を削除するには、`reuse: unset` と記述します。

`reuse` に頼る前に、次のケースを確認してください。

* **ファイルに一致するすべてのルール**: それぞれに `reuse` を記述します
* **`claude/diff` が回答を返さない場合**: それを読み取る条件は何も保持しません
* **却下または強制プッシュの後**: 変更されたファイルのルールがこの例を使用している場合、プッシュ時に GitHub が却下した承認はカウントされなくなります。また、リベース、amend、squash のように、差分を変更して承認済みのコミットを置き換える強制プッシュの後もカウントされなくなります。`"claude/diff <= same_intent"` のように、唯一の分類器が `claude/diff` である `seats` 条件を使えば、それらの承認を保持できます。
* **保護されたファイル**: `reuse` キーが承認を保持する場合、プルリクエストの作成者は承認を得た後に[保護されたファイル](#protected-files)を編集し、その編集を人によるレビューなしにマージできてしまいます。以前の承認がカウントされないようにするには、[そのファイルに対するルールを追加してください](#stop-reusing-approvals-after-a-protected-file-changes)。
* **以前の作成者もカウントされる**: `reuse` キーが承認を保持する場合、以前のコミット時点で[承認せずにカウントされた](#whether-a-pull-request’s-author-counts)作成者も引き続きカウントされることがあります。そのような作成者 2 人で、誰も承認しないまま `seats: 2` を満たせてしまいます。これを防ぐには、`seats: [{ count: 2, from: [humans, "!pr/authors"] }]` のように、ルールの判定と上書きで作成者を除外してください。
* **他のファイルへのプッシュ**: ポリシーファイルに `reuse` キーがあると、ある人の承認がカウントされ得なかったファイルだけを変更するプッシュの後も、その承認は引き続きカウントされることがあります。他の承認者だけを指定するルールが適用されるファイルはその一例です。

#### プッシュの後も引き続きカウントされ得るもの

ポリシーファイルで `reuse` キーを省略するか `false` に設定した場合でも、一部の承認と回答はプッシュの後も引き続きカウントされることがあります。たとえば次のものです。

* プッシュがどのルールにも[一致](#how-rules-combine-into-one-verdict)しないファイルだけを変更する場合の、以前の承認と回答
* 差分が、[承認](#earlier-approvals-after-a-new-push)、Code Review の合格、または `repo/` や `org/` 分類器の回答が与えられたときのバージョンに戻った場合の、その承認、合格、または回答

### `findings`

分類器は指摘をレビュースレッドとして報告でき、条件ではその重大度を `.severity` として読み取れます。`findings` を使用して、スレッドを解決するか [`@claude approvals resolve`](https://code.claude.com/docs/ja/approvals-pull-requests#comment-commands-for-approvals) を使用して、誰が指摘をクローズできるかを指定します。

ルールの `findings` で指摘をクローズできる人が列挙されるまでは、人による解決だけでは `.severity` は下がりません。分類器が自身の指摘をクローズするのにリストは不要です。たとえば Code Review は、後のレビューで修正済みであることが判明した場合に指摘をクローズできます。

この例では、`acme/leads` チームが Code Review の指摘事項をクローズできるようにし、プルリクエストの作成者は除外します：

```yaml theme={null}
# .claude/approvals.yml 内、if のないルールに verdict と並べて記述
    findings:
      resolution:
        claude/code_review: [acme/leads, "!pr/authors"]
```

`findings` の下には、次のいずれかの値を持つ `resolution` を記述します。

| 値 | 意味 |
| :- | :- |
| [人のリスト](#people-lists) | すべての分類器の指摘に対する 1 つのリスト。`resolution: humans` にすると、作成者を含め、書き込み権限を持つ人が指摘をクローズできる |
| 分類器名からリストへのマップ | 分類器ごとのリスト |
| それぞれ `{ if, from }` であるセットのリスト | 各セットの `if` 条件は `{ if: "finding/severity >= high", from: acme/leads }` のように `finding/severity` を読み取れる。条件が `finding/severity` だけを読み取る場合、条件が true となる最初のセットが決定する。最後は `if` キーを省略したセットで終える |
| `nobody` | 人による解決だけでは検出結果はオープンのままです。分類器は自身の検出結果をクローズできます |

人が指摘をクローズできるようにするには、`if` がなく、指摘のファイルをカバーするルールにリストを記述します。そのルールは、そのファイルについて[決定を行うポリシーファイル](#policy-files-in-subdirectories)に置いてください。解決だけでカウントされるには、そのファイルに適用されるすべてのリストが、解決する人を含んでいる必要があります。

失敗した `claude/code_review` は、プルリクエスト全体に対する 1 つの回答です。`claude/code_review = pass` のようにその回答を比較するルールのもとで、変更されたすべてのファイルを確認してください。

* **すべてのファイルのリストが解決する人を含んでいる場合**: レビューの Important な指摘がすべてクローズされると、新しいレビューなしで `pass` と読み取られることがあります
* **あるファイルのリストが解決する人を含んでいない場合、またはそのファイルが `nobody` であるかリストがない場合**: その人による解決では、レビューは `fail` のままです。そのファイルに対して、その人を含むリストを記述してください。

指摘をクローズしてもコードは変わらないため、人は何も修正しないまま `.severity` を下げ、失敗したレビューを合格させることができます。リストは短く保ってください。

### `locals` と `use`

値を再利用するには、ポリシーファイルの先頭にある `locals` の下で名前を付けます。その後、値を置く場所に `"@name"` と記述するか、`use` でマップ全体をルールにコピーします。

この例では、`payments_owner` が 1 つの人のセットに名前を付け、`strict` が最初のルールで `use` によってコピーされる判定全体に名前を付けています。

```yaml theme={null}
# .claude/approvals.yml
version: 1
locals:
  payments_owner: { count: 1, from: [acme/payments, "!pr/authors"] }
  strict:
    verdict: { claude: comments, seats: [{ count: 2, from: humans }, "@payments_owner"] }
rules:
  - purpose: "The payments API takes two people, one of them a payments owner."
    paths: ["services/payments/api/**"]
    use: ["@strict"]
  - purpose: "Everything else takes two people."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
```

ローカルが保持できるものと、それを使用できる場所を確認してください。

* **ローカルが保持するもの**: テキスト、数値、`true` または `false`、リスト、または 1 つのマップ
* **値全体として**: `paths`、人のリスト、`seats`、`verdict`、`override` の値として `"@name"` と記述します
* **リストの項目として**: `paths`、人のリスト、`seats` の 1 つの項目として `"@name"` と記述します
* **条件内で**: `"pr/files_changed > @many"` のように、名前を引用符なしで記述します

`use` キーは次のルールに従います。

* **コピーするキー**: `verdict`、`override`、`if`、`paths`、`reuse`、`advisory`、`findings`
* **ルールに設定した値**: `verdict`、`findings`、`reuse` マップの中ではキーごとに、その他のキーでは全体として、コピーされた値を置き換えます

## ルールを 1 つの判定に組み合わせる方法

Approvals は、適用される判定のうち最も厳しいものを採用します。`blocks` は `comments` より優先され、`comments` は `approves` より優先されます。また、すべてのルールの枠が埋まる必要があります。どの判定が適用されるかは、ルールが変更ファイルにマッチするか、適用されるか、カバーするかによって決まります。

* **マッチする**: ルールの `paths` がファイルを含み、どの `"!"` 項目もそれを除外しない場合、ルールは変更ファイルにマッチします
* **適用される**: ルールがマッチし、その [`mode`](#rule-keys) が `enforce` で、その `if` が true であるか存在しない場合、ルールは変更ファイルに適用されます
* **カバーする**: ルールがマッチし、その `mode` が `enforce` で、`verdict` を持つ場合、`if` がリポジトリの公開範囲を除外する場合を除き、`if` の内容にかかわらず、ルールは変更ファイルをカバーします

Approvals は、ポリシーファイル、ルール、判定の順に選択します。

1. **ポリシーファイル**: 変更された各ファイルについて、それをカバーし、かつ適用される `verdict` キーを持つルールを含む、[最も近い enforce モードのポリシーファイル](#policy-files-in-subdirectories)。
2. **ルール**: 変更された各ファイルに適用されるルールのうち、そのポリシーファイルにあるもの、または上位のポリシーファイルで `nested: inherit` と指定されたもの。`verdict` を持つ [`nested: bypass`](#rule-keys) ルールが適用される場合、そのルールのポリシーファイル内の `overwrite` ルールと、それより下位のポリシーファイルにあるすべてのルールがバイパスされます。
3. **各ルールの判定**: ルール自身の判定、または最初に true になった [`override`](#override)。
4. **プルリクエストに対する 1 つの判定**: 変更されたすべてのファイルを通じて最も厳しいもの。1 人が複数のルールの枠を埋めることができ、最も短い `max_age` が適用されます。

適用モードのポリシーのもとでは、次のケースは別の結果になります。

| ケース | 結果 |
| :- | :- |
| どのルールも変更ファイルをカバーしない | Approvals はカバーされたファイルに対してのみ要件を設定しますが、[保護されたファイル](#protected-files)については引き続き 1 人を必要とすることがあります |
| どのルールも、どの変更ファイルもカバーしない | 通常、チェックは表示されません。GitHub がデフォルトブランチでチェックを必須にしている場合、通常は **Nothing ran, not blocking: no file is covered** というタイトルで neutral として終了します。GitHub はこれをパスとしてカウントします |
| 変更ファイルをカバーするすべてのルールで `if` 条件が false であり、かつそのファイルが[保護されていない](#who-has-to-approve-a-change-to-a-protected-file) | チェックは失敗し、**No rule applies to "src/app.go"** のようなタイトルになります |
| ルールがカバーするパスとカバーしないパスの間でファイルが移動する | Claude は Approvals が実行されなかったことをコメントします。GitHub がチェックを必須にしている場合、マージするにはその要件をバイパスする権限が必要です |

これらを避けるには、[スターターポリシー](#how-a-policy-file-works)の 1 つ目のルールのように、`if` のないルートのルールですべてのパスをカバーしてください。

## 人の承認のカウント方法

承認は、書き込み権限を持つアカウントが GitHub のレビューまたは [`@claude approve`](https://code.claude.com/docs/ja/approvals-pull-requests#comment-commands-for-approvals) コメントで行った場合にカウントされます。最新のコミット、または[引き続きカウントされる](#earlier-approvals-after-a-new-push)以前のコミットに対するものである必要があります。

### プルリクエストの作成者がカウントされるかどうか

書き込み権限を持つ人がオープンしたプルリクエストでは、作成者は、自分を含むセットで、承認しなくても 1 つの枠を埋めることができます。[フォークや外部コントリビューターからのプルリクエスト](https://code.claude.com/docs/ja/approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors)を除き、作成者 1 人だけで `seats: 1` を満たせます。`seats: 2` は作成者ともう 1 人で満たせます。

* **作成者の枠を保持する人**: プルリクエストがオープンされた時点のコミットでは、それをオープンした人。その後のプッシュの後は、通常、最新のコミットを作成し、かつプッシュした人。
* **クラウドセッションからのその後のプッシュ**: 自分がオープンしたプルリクエストでは、プルリクエストが[保護されたファイル](#protected-files)を変更する場合を除き、作成者の枠を保持し続けることができます。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)が最新のコミットを作成して署名し、自分の github.com アカウントでプッシュする必要があります。
* **誰もシートを保持していない場合**: たとえば、ある人が作成したコミットを別の人がプッシュした場合です。**Claude Approvals** チェックのサマリーに理由が表示されます。ユーザー自身がプルリクエストを作成した場合は、その後 [`@claude approve`](https://code.claude.com/docs/ja/approvals-pull-requests#comment-commands-for-approvals) とコメントできます。
* **作成者を除外するには**: `seats: [{ count: 1, from: [humans, "!pr/authors"] }]` と記述します。名前を指定した人のセットでは、`count` より少なくとも 1 人多く指定してください。そうしないと、作成者自身のプルリクエストが待機状態になることがあります。
* **`"!pr/authors"` が基準とするもの**: 既知の作成者、つまり GitHub が、コミットを作成またはプッシュした、あるいはプルリクエストをオープンしたとして示すアカウント。`Co-authored-by` 行は読み取らず、別のアカウントのもとで行われたエージェントのコミットによって人が作成者になることはありません。[フォークのプルリクエスト](https://code.claude.com/docs/ja/approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors)では、Approvals がプッシュした人を把握できないことがあります。
* **bot**: bot は、自身を含むセットで、かつ自身がオープンし最新のコミットをプッシュしたプルリクエストでのみ枠を埋めます
* **マシンユーザー**: `claude` 以外のユーザーアカウントのもとで動作するエージェントは、人と同様に枠を保持し、[保護されたファイル](#protected-files)が必要とする 1 人になることができます。これを除外するには、`[humans, "!acme-ci"]` のように `"!"` でルールのセットからそのログイン名を除外します。保護されたファイルについては、そのセットを、それらを `paths` に指定し `nested: inherit` を付けたルールに置いてください。

### 新しいプッシュの後の以前の承認

プッシュの後、以前の承認がカウントされ続けるかどうかは、プッシュで何が変わったかによって決まります。

* **差分のテキストが承認されたバージョンと一致する**: GitHub が却下していない以前の承認はカウントされることがあります
* **差分のテキストが変わる**: 以前の承認は通常カウントされなくなります。ポリシーが [`reuse`](#reuse) を記述している場合、一部はカウントされ続けることがあります

Approvals は通常、プッシュを評価する際に Claude 自身の承認を[却下するよう GitHub に求め](https://code.claude.com/docs/ja/approvals-github-rules.md#required-reviews-and-codeowners)、Claude は **Claude Approvals** チェックが再びパスした場合にのみ新しいコミットを承認します。

## 保護されたファイル

保護されたファイルとは、ポリシーファイル自体のように、プルリクエストのレビュー方法を制御するファイルを指す Approvals の用語です。これらを編集すると、以降のプルリクエストのレビューが弱まる可能性があります。

ルールが変更ファイルをカバーしている場合、Approvals は通常、保護されたファイルへの変更に対して[人を求めます](#who-has-to-approve-a-change-to-a-protected-file)。保護されたファイルのリストは組み込みです。

* **ポリシーファイルと分類器ファイル**: すべてのポリシーファイルと、`.claude/classifiers/` 配下のすべて
* **レビュー指示**: リポジトリのルートにある `REVIEW.md`
* **Git ファイル**: `.gitmodules`、`.gitattributes`、シンボリックリンク、サブモジュールポインター
* **コードオーナー**: `CODEOWNERS` という名前のすべてのファイル

他のファイルが保護されていることを前提にしないでください。`.github` フォルダ、`CLAUDE.md`、`AGENTS.md`、`.mcp.json`、`.claude` フォルダの残りの部分など、重要なファイルにはルールを記述してください。

### 保護されたファイルへの変更を誰が承認する必要があるか

Approvals が求める人は、プルリクエストの作成者であってもかまいません。

| プルリクエスト | 承認する必要がある人 |
| :- | :- |
| ルールが変更ファイルをカバーしている | 通常、書き込み権限を持つ人が少なくとも 1 人。その人はプルリクエストの作成者でもよく、bot ではありません |
| どのルールも、どの変更ファイルもカバーしない | 作成者でもよい 1 人が必要な場合と、誰も必要ない場合があります |
| [observe モード](https://code.claude.com/docs/ja/approvals-pull-requests.md#approvals-in-observe-mode)でポリシーファイルまたは分類器ファイルを変更する | 作成者でもよい 1 人が必要な場合があります |

### 保護されたファイルが変更された後に承認の再利用を停止する

ポリシーが[承認を再利用する](#reuse)場合、保護されたファイルへの変更を追加するプッシュの後も、承認がカウントされ続けることがあります。その承認がカウントされないようにするには、ルートのポリシーファイルに保護されたファイルのルールを追加します。そのルールからのみ `reuse` キーを省略してください。

この例では、`nested: inherit` により、[サブディレクトリ内のポリシーファイル](#policy-files-in-subdirectories)の配下でもルールが有効なまま維持されます。

```yaml theme={null}
# .claude/approvals.yml の rules 配下
  - purpose: "Earlier approvals stop counting when a push adds a change to these files."
    paths: ["**/.claude/**", "REVIEW.md", "**/CODEOWNERS", "**/.gitmodules", "**/.gitattributes"]
    nested: inherit
    verdict: { claude: comments, seats: 1 }
```

`claude: comments` を設定しているため、Claude はこれらのファイルのいずれかを変更するすべてのプルリクエストについても[承認を保留します](#when-claude-approves-a-change-to-a-protected-file)。このルールで[作成者を除外](#whether-a-pull-request’s-author-counts)しない限り、作成者だけで `seats: 1` を満たせます。

> [!WARNING]
>
> [組織ポリシー](#organization-policy)がある場合は、代わりにそのポリシーに、`nested: inherit` と `"org:*/REVIEW.md"` のような `org:` パターンを指定してルールを追加してください。リポジトリのポリシーファイルにルールを追加すると、[より厳格な組織ルールを置き換える可能性があります](#organization-rules-and-repository-rules)。

このルールは、それを含むポリシーを [enforce モードにする](https://code.claude.com/docs/ja/approvals-setup.md#enforce-your-policy-and-require-claude-approvals)と機能します。

### Claude が保護されたファイルへの変更を承認するタイミング

Claude は、保護されたファイルを変更するプルリクエストを、そのファイルにルールが適用され、かつ適用されるすべてのルールが `approves` を示す場合にのみ承認します。`"**"` に対するルールもカウントされます。ルールの内容にかかわらず、Claude は `.gitattributes` ファイル、シンボリックリンク、サブモジュールポインターを変更するプルリクエストを承認しません。

## 組織ポリシー

GitHub 組織全体に同じルールを適用するには、ルールを組織ポリシーに記述します。組織ポリシーとは、1 つの構成リポジトリで管理するポリシーファイルです。

1. `claude-config` という名前のリポジトリを作成し、組織のすべてのリポジトリに [Claude GitHub App](https://code.claude.com/docs/ja/approvals-setup.md#prerequisites) をインストールします。ルールは App がインストールされているリポジトリでのみ適用されます。

2. `claude-config` のデフォルトブランチを保護します。そこにプッシュできるユーザーは誰でも、他のリポジトリのルールを変更できます。

3. `claude-config` で、`.claude/approvals.yml` にルールを記述します。各 `paths` パターンは、`"org:*/src/**"` のように `org:` とリポジトリ名またはワイルドカードで始めます。ファイルを除外するには `"!org:*/docs/**"` のように記述します。

   組織ルールで Code Review またはカスタム分類器を使用する場合、observe モードであっても、そのルールに一致するすべてのリポジトリで[実行に対して課金される可能性があります](https://code.claude.com/docs/ja/approvals-setup.md#what-approvals-costs)。

4. ルールでカスタム分類器を使用する場合は、[`claude-config` に保存します](#share-locals-and-classifiers-across-repositories)。組織ポリシーからは `repo/<name>` として参照できます。他のリポジトリからは `org/<name>` として参照します。

5. `.claude/approvals.yml` を `claude-config` のデフォルトブランチにマージします。組織ポリシーはデフォルトでオンになっているため、ファイルが無効な場合、observe モードであっても他のリポジトリでも **Claude Approvals** チェックが失敗します。

以下のパターンは、リポジトリとそのファイルを一致させる方法を示しています。

| パターン | 一致対象 |
| :- | :- |
| `"org:**"` | すべてのリポジトリのすべてのファイル |
| `"org:web-*/src/**"` | 名前が `web-` で始まるリポジトリの最上位の `src` フォルダ |
| `"org:**/.claude/**"` | すべてのリポジトリ内の、任意の深さにある `.claude` フォルダ |
| `"!org:sandbox/**"` | `sandbox` リポジトリをこのルールから除外 |
| `"src/**"` | 構成リポジトリの `src` フォルダのみ |

この例では、デフォルトで 2 人の承認を求め、`REVIEW.md` または `.claude/` 配下の変更には `acme/security` のメンバーの承認を求めます。

```yaml theme={null}
# claude-config 内の .claude/approvals.yml
version: 1
mode: observe  # enforce モードにするにはこの行を削除します
rules:
  - purpose: "By default, a change takes two people."
    paths: ["org:**", "!org:sandbox/**"]
    verdict: { claude: comments, seats: 2 }
  - purpose: "A change to the review rules takes someone from security."
    paths: ["org:**/.claude/**", "org:**/REVIEW.md", "!org:sandbox/**"]
    nested: inherit
    verdict: { claude: comments, seats: [{ count: 1, from: [acme/security, "!pr/authors"] }] }
```

`.claude/approvals.yml` をマージしたら、ルールをテストしてから enforce モードにします。

1. ポリシーファイルのないリポジトリで、ルールに一致するファイルを変更するプルリクエストを作成し、**Claude Approvals** チェックを確認します。
2. `claude-config` で、ファイルに `mode: observe` 行がある場合は削除します。
3. ルールに一致する各リポジトリで[チェックを必須にします](https://code.claude.com/docs/ja/approvals-setup.md#enforce-your-policy-and-require-claude-approvals)。

### 組織ルールとリポジトリルール

組織ポリシーは各リポジトリのルートポリシーファイルの親であるため、`nested` は[任意の親ポリシーファイル](#policy-files-in-subdirectories)と同様に機能します。

どのルールを優先するかを選択するには、組織のルールに `nested` を設定します。

| `nested` | 結果 |
| :- | :- |
| `overwrite`（デフォルト） | `verdict` を持つリポジトリ独自のルールがファイルに適用される場合、Approvals は、より厳しいかより緩いかにかかわらず、組織のルールの代わりにそのルールを使用します |
| `inherit` | プルリクエストは、組織のルールとリポジトリのルールの両方を満たす必要があります |
| `bypass` | 組織のルールに `verdict` があり、それがファイルに適用される場合、そのファイルについてはリポジトリのルール（より厳しいルールや `inherit` が指定されたルールを含む）をバイパスします。また、組織の `overwrite` ルールもバイパスします |

### ローカルと分類器をリポジトリ間で共有する

複数のリポジトリのポリシーファイルでローカルまたは分類器を使用するには、まずそれを構成リポジトリにマージします。

* **[ローカル](#locals-and-use)**：組織のポリシーファイルでローカルを定義し、リポジトリのポリシーファイルに `"@name"` と記述します
* **[カスタム分類器](https://code.claude.com/docs/ja/approvals-classifiers.md#add-a-custom-classifier)**：構成リポジトリの `.claude/classifiers/<name>/` フォルダに分類器を保存し、別のリポジトリのポリシーファイルに `org/<name>` と記述します

共有のローカルまたは分類器を削除する前に、それへの参照を削除してください。削除しないと、Approvals はそれらのポリシーファイルを拒否します。

### 組織ポリシーを変更またはオフにする

別の構成リポジトリを使用する場合、または組織のルールの適用を停止する場合は、次の手順に従います。

1. リポジトリのポリシーファイルで、現在の構成リポジトリへの各 `"@name"` および `org/<name>` 参照を削除します。ただし、同じ名前を定義している構成リポジトリに移行する場合は除きます。
2. ルールがなくなる各リポジトリで、[GitHub が古い承認をどのように扱うかを確認し、**Claude Approvals** チェックを必須にするのをやめます](https://code.claude.com/docs/ja/approvals-setup.md#turn-off-approvals)。
3. [Owner ロール](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)または [Claude Ship Admin 権限](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)を持つユーザーが、[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) に移動し、GitHub 組織の行で **Edit** をクリックします。**Organization policy** をオフにするか、Owner に別の **Config repository** を選択してもらいます。
4. ルールがなくなった各リポジトリで、オープンなプルリクエストに対する Claude の承認レビューを却下します。

**Organization policy** スイッチがオフの間、ポリシーファイルのないリポジトリでは、デフォルトブランチで必須になっている **Claude Approvals** チェックは通常 neutral で終了します。GitHub はこれを合格として扱います。

組織のポリシーファイルを削除した場合、または構成リポジトリから Claude GitHub App を削除した場合も、組織のルールは適用されなくなります。いずれかを行う前に手順 1 と 2 を完了し、その操作の後に手順 4 を行ってください。

### 複数の GitHub ホストのユーザーを指定する

複数の GitHub ホスト間で共有するポリシーファイルでユーザーを指定するには、各ログインとチームをホストごとに 1 回ずつ列挙します。github.com の場合は名前の前に `github:` を付け、その他のホストの場合はホスト名を付けます（例：`[github:acme/security, acme.ghe.com:corp/security]`）。`bot:claude` と `bot:github-actions` 以外のボットの場合は、`github:bot:renovate` のようにホストを先頭に置きます。単一のホストでは、プレフィックスなしで名前を記述します。

## ポリシーファイルのサイズと数の上限

各ファイルは次の上限内に収めてください。そうしないと Approvals はファイルを拒否します。

| 対象 | 上限 |
| :- | :- |
| 1 つのポリシーファイル | 448 KiB |
| ファイル内のルール | 512 |
| ファイル内の locals | 512 |
| ルール内のパターン（`"!"` 項目を除く） | 256 |
| 上書き | ルールあたり 16、ファイルあたり 128 |
| 任意のリストの要素 | 1,024 |
| `purpose` | 1,000 文字 |
| 条件 | 4,096 文字、括弧のネストは 8 レベル |
| 数値としての `seats`、またはセットの `count` | 16 |
| 1 つの `seats` 内のセット | 8 |
| `resolution` 配下のセット | 16 |
| 1 つのリスト内、または 1 つの `seats` のすべてのセット内のチーム | 10 |
| 1 つの `use` 配下の名前 | 8 |
| ファイルが指定するカスタム分類器 | 16 |
| ファイルが要求する異なる分類器の実行 | 32 |

## プルリクエストのサイズ制限

Approvals は数千の変更ファイルを含むプルリクエストも評価できますが、その場合[分類器](https://code.claude.com/docs/ja/approvals-classifiers.md)の結果が [`incomplete`](https://code.claude.com/docs/ja/approvals-classifiers#what-a-rule-sees-when-a-classifier-run-gives-no-answer) になることがあります。分類器から結果を得るには、プルリクエストを分割してください。

ポリシーが適用されている場合、変更ファイルやコミットが多すぎるプルリクエストでは、GitHub は **Claude Approvals** チェックを **Action required** として表示します。

* **変更ファイル**: Approvals が一覧化できないほど多い場合です。チェックのタイトルは **Change too large to evaluate** と表示されます。プルリクエストを分割してください。
* **コミット**: セットが `"!pr/authors"` で作成者を除外している場合に 250 を超えるとき。タイトルは **Too many commits to tell who wrote it** になります。作成者にコミットを 250 以下にスカッシュして強制プッシュしてもらってください。

各プルリクエストに適用されるポリシーファイルは、64 ファイル以下かつ合計 1 MiB 以下に収めてください。これには、変更ファイルのディレクトリとそのすべての上位のディレクトリにあるポリシーファイルが含まれますが、ルートのポリシーファイルは除きます。

いずれかの上限を超えると、チェックは **Too many policy files apply; split the change** または **Policy files too large; split the change** とともに **Action required** を表示することがあります。プルリクエストをディレクトリごとに分割するか、それらのポリシーファイルの数またはサイズを減らしてください。

## 関連リソース

* [Claude Approvals をセットアップする](https://code.claude.com/docs/ja/approvals-setup.md): observe モードをオンにし、ポリシーを適用し、**Claude Approvals** チェックを必須にします
* [Claude Approvals のトラブルシューティング](https://code.claude.com/docs/ja/approvals-troubleshooting.md): チェックが拒否するポリシーファイルを修正します
* [Claude Approvals の分類器](https://code.claude.com/docs/ja/approvals-classifiers.md): 条件が読み取れる分類器と、独自の分類器を定義する方法
