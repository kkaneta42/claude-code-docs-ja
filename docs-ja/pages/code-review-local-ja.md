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

# /code-review でローカルにレビューする

> Claude Code セッションで `/code-review` を実行して、ブランチの変更に含まれるバグを見つけたり、レビュー対象をプルリクエストやパスに向けたり、Claude に修正を適用させたりします。

`/code-review` は、作業中のセッションで Claude Code のプロンプトに入力するコマンドです。Claude はブランチ上の変更をレビューし、正確性に関わるバグを探し、見つかった内容を会話内で報告します。

このコマンドはどのプランでも使用できます。レビューはユーザー自身のセッションで実行されるため、セッションの他の部分と同じように、プランの使用量または API の課金にカウントされます。

> [!NOTE]
>
> GitHub 上でリポジトリ内のすべてのプルリクエストを自動的にレビューするには、Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)が有効にするマネージドサービスである [Code Review](https://code.claude.com/docs/ja/code-review.md) を参照してください。

`/review` は `/code-review` のエイリアスです。

**1. /code-review を実行する**

次のコマンドを実行します。

```text theme={null}
/code-review
```

対象を指定しない場合、レビューは現在のブランチ上の変更を対象とします。代わりにプルリクエスト、別のブランチ、パス、またはコミットの範囲をレビュー対象にするには、[レビュー対象を選択する](#choose-what-to-review)を参照してください。

フラグを追加することもできます。

* `--fix`: レビュー後に、指摘事項を作業ツリーに適用するよう Claude に求めます。その編集は[権限モード](https://code.claude.com/docs/ja/permission-modes.md)に従います。
* `--comment`: 指摘事項を GitHub プルリクエストにはインラインコメントとして、[GitLab マージリクエスト](#post-findings-to-a-gitlab-merge-request)には単一のノートとして投稿します

**2. 作業を続ける**

ターミナルセッションでは、レビューは独自のコンテキストウィンドウを持つバックグラウンドの[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)として実行されるため、会話を圧迫しません。指摘事項はレビューが完了すると会話に届きます。

**3. 指摘事項に対応する**

レビューで見つかった問題を修正するよう Claude に依頼します。`--fix` または `--comment` を指定した場合、Claude はレビューの一環として指摘事項を適用または投稿し、その編集の承認を求められることがあります。

## レビュー対象を選択する

現在のブランチ以外のものをレビューするには、effort レベルとフラグの後に対象を入力します。Claude はそのテキストをレビュー対象として受け取ります。対象には、プルリクエスト番号、ブランチ名、ファイルパス、または Git のリビジョン範囲を指定できます。

次の表は、一般的な対象に対して入力する内容を示しています。

| レビュー対象 | 入力内容 |
| :- | :- |
| 現在のブランチとコミットされていない変更 | `/code-review` |
| 直近 15 件のコミット | `/code-review HEAD~15..HEAD` |
| あるブランチと別のブランチの比較 | `/code-review main...my-feature` |
| 単一のコミット（`abc1234` はコミットのハッシュ） | `/code-review abc1234^..abc1234` |
| 番号で指定したプルリクエスト | `/code-review 1234` |
| ファイルまたはディレクトリのパス | `/code-review src/auth` |

対象を指定しない場合、`/code-review` は `origin` リモートのデフォルトブランチより先行しているブランチのコミットと、追跡対象ファイルへのコミットされていない変更をレビューします。次のケースでは、レビュー対象となるコミットが変わります。

* **Graphite または git-town でスタックされたブランチ**：Claude Code v2.1.347 以降は、スタックを検出すると親ブランチと比較します。
* **その他のケースで、Claude Opus 5 を `medium` または `high` の [effort](#tune-effort-and-arguments) で使用している場合**：レビューはブランチのアップストリームと比較するため、すでにそこへプッシュしたコミットはスキップされます。ブランチ全体をレビューするには、`main...my-feature` などの対象を渡します。

`ultra` を指定した場合、[effort レベルとフラグの後のテキスト](#text-after-the-effort-level-and-flags)で説明しているように、Claude Code は対象を異なる方法で解釈します。

## レビューが読み取るものと編集するもの

レビューを実行する前に、特に `--fix` を使用する場合は、次の点を確認してください。

* **編集**: `--fix` を指定しない場合、レビューの指示は Claude にレポートのみを求めます。`--fix` を指定すると、指摘事項を作業ツリーに適用することも求めます。いずれの場合も、すべての編集は権限モードに従います。
* **巻き戻し**: バックグラウンドのレビューは、`--fix` による編集をセッションの[チェックポイント](https://code.claude.com/docs/ja/checkpointing.md#subagent-edits-not-restored)の外で適用します。その後に `/rewind` を実行しても、Claude がすでに会話内で編集していたファイルしか復元されません。レビューによる他のファイルへの編集は残るため、git を使用して元に戻してください。レビューが[フォアグラウンドで実行される](#run-in-the-foreground)場合は、ユーザー自身のターン中に作業ツリーを編集するため、`/rewind` で通常どおりその編集を復元できます。
* **`CLAUDE.md`**: レビューは、非対話の `-p` 実行を含め、`CLAUDE.md` に従います。
* **ルートの `REVIEW.md`**: レビューは、`origin` リモートのデフォルトブランチにあるルートの [`REVIEW.md`](https://code.claude.com/docs/ja/code-review-customize#use-review-md-for-review-only-rules) に、最後にフェッチした時点の内容で従います。Claude Code v2.1.333 以降が必要です。
* **サブディレクトリの `REVIEW.md` ファイル**: コミット範囲を渡した場合、または[対象](#choose-what-to-review)を省略した場合、レビューは、コミット済みの変更がある[ほとんどのサブディレクトリ](https://code.claude.com/docs/ja/code-review-customize.md#when-a-subdirectory-review-md-doesnt-apply)について、デフォルトブランチの `REVIEW.md` ファイルにも従います。Claude Code v2.1.334 以降が必要です。

## 指摘事項の報告方法

次のどちらの実行でも、Claude は指摘事項を応答内のテキストとして報告します。

* ターミナルセッション。この場合、`/code-review` はレビューを[フォークされたサブエージェント](https://code.claude.com/docs/ja/skills.md#run-skills-in-a-subagent)として実行します
* テキストまたは JSON 出力を使用する `-p` 実行

[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md#review-your-code)など、指摘事項のリストを要求するホストアプリケーションでは、Claude は代わりに [`ReportFindings` ツール](https://code.claude.com/docs/ja/tools-reference)を通じてレビューの指摘事項を報告します。ホストからの要求はすべての effort レベルに適用されます。セッションの後半で Claude が報告済みの指摘事項を修正すると、Claude は再度それらを報告します。その後、Claude Code は更新された指摘事項のリスト内の各指摘事項を、修正済み、スキップ、または変更不要としてマークします。

指摘事項には、重大度の高い順に次のいずれかの重大度が付きます。

| 重大度 | 意味 |
| :- | :- |
| Important | レビュー対象の変更によって追加された、または悪化したため、マージ前に修正すべきバグ |
| Pre-existing | コードベースにすでに存在し、変更によってそのまま残されているバグ |
| Nit | 修正する価値のある軽微な問題。`CLAUDE.md` のルールに違反するコードや、誤解を招くログメッセージのように誰にも害を与えないバグなど |

### nit と既存のバグを表示する

[Fable モデル](https://code.claude.com/docs/ja/model-config.md#work-with-fable)および Claude Opus 5.5 以降で [effort](#tune-effort-and-arguments) が `max` 未満の場合、`/code-review` はデフォルトで既存のバグと nit と呼ばれる軽微な問題を非表示にします。これらの指摘事項を含めるには、`/code-review --include-nits --include-pre-existing` を実行します。このデフォルトはターミナルで適用され、Claude Code v2.1.347 以降では [`claude -p`](https://code.claude.com/docs/ja/headless) と [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) でも適用されます。v2.1.348 以降では、[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)、[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)でも適用されます。

nit や既存のバグであっても、Claude がそれをセキュリティ上の問題または [`REVIEW.md`](https://code.claude.com/docs/ja/code-review-customize#use-review-md-for-review-only-rules) 違反としてマークした場合は表示されます。テキストまたは JSON 出力を使用する `claude -p` 実行では、Claude は応答テキスト内でこれらの指摘事項に `security` または `review-md` の `category` を付けてマークします。

## effort と引数を調整する

`--fix` と `--comment` のほかに、このコマンドは次のフラグを受け付けます。

* `--post`: `github.com` のプルリクエストに対する `ultra` クラウドレビューで、起動ダイアログにおいて完了した指摘事項を PR に投稿するオプションをあらかじめ選択します。[指摘事項をプルリクエストに投稿する](https://code.claude.com/docs/ja/ultrareview.md#post-findings-to-the-pull-request)を参照してください。Claude Code v2.1.227 以降が必要です。
* `--max-findings <n>`、`--max-findings all`、または `--max-findings default`: レビューの通常の上限の代わりに、最大 `n` 件の指摘事項を報告します。`all` を指定すると上限がなくなります。レビューが `ReportFindings` ツールを通じて報告する場合、報告されるのは最大 32 件です。以降のレビューでは、`--max-findings default` を渡すまで入力した値が再利用されますが、非対話の `-p` 実行で渡した値は記憶されません。Claude Code v2.1.288 以降が必要です。
* `--include-nits` と `--include-pre-existing`: レビューがデフォルトで非表示にする[細かな指摘と既存のバグ](#show-nits-and-pre-existing-bugs)を表示します。どちらか一方または両方を渡してください。Claude Code v2.1.339 以降が必要です。

[effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)を渡すと、網羅性と確信度のバランスを調整できます。`low` では、レビューは最も確信度の高い指摘事項を報告するため、誤検知が少なくなります。`medium` から `max` にかけて、レビューの網羅性が広がります。

レベルを入力しない場合、レビューは、以前のセッションであっても、最後に入力した `low` から `max` までのレベルを再利用します。Claude Code は `Reusing high effort, the level you typed last time` のような通知を表示します。実行時にどのレベルが使用されるかは、次のルールで決まります。

* **レベルを入力した場合**: `/code-review high` のように入力したレベルは、以降の実行で再利用されるレベルを変更します
* **非対話の実行**: 非対話の `-p` 実行で渡したレベルは、記憶されているレベルを更新しません
* **`ultra`**: レビューは記憶されているレベルを使用も更新もしません
* **一度もレベルを入力していない場合**: レビューはセッションの現在の effort を使用します

### 指摘事項を GitLab マージリクエストに投稿する

GitLab マージリクエストに対して `--comment` を渡すと、Claude Code は GitLab の `glab` CLI を通じて指摘事項を投稿します。Claude Code v2.1.257 以降が必要です。`glab` がインストールされていない場合、Claude は代わりにターミナルに指摘事項を出力します。

マージリクエストは URL または `!123` 形式の参照で渡してください。Claude Code が数字のみやブランチ名をマージリクエストとして扱うのは、チェックアウトの origin が `gitlab.com` にある場合のみです。セルフマネージドの GitLab インスタンスでは、URL または `!123` 形式を渡してください。

### effort レベルとフラグの後のテキスト

effort レベルとフラグの後、Claude Code は行の残りをレビュー対象として読み取ります。`ultra` 引数はこの解釈を変更します。

* **`ultra` を指定した場合**: Claude Code は単一の単語をベースブランチまたは PR 番号として読み取ります。ブランチや PR を指していない長いテキストは、[レビューに添付されるメモ](https://code.claude.com/docs/ja/ultrareview.md#pass-a-request-in-plain-words)になります。`/code-review ultra check my auth changes` は現在のブランチをレビューし、Claude は指摘事項をメモと関連付けます。
* **`ultra` を指定しない場合**: 残りはすべてレビュー対象になります。これは別のコマンド名で始まる場合も同様です。`/code-review /fix-issue 123` は、`/fix-issue` を 2 つ目の[スタックされたスキル](https://code.claude.com/docs/ja/skills.md#stack-several-skills-in-one-message)として読み込むのではなく、`/fix-issue 123` を対象テキストとしてレビューします。

## フォアグラウンドで実行する

レビューをフォアグラウンドで実行するには、次のいずれかを行います。

* `-p` フラグまたは Agent SDK を使用して、非対話モードで実行します。Claude Code はローカルレビューを待機し、指摘事項を応答に含めます。クラウドレビューについては、[ultrareview を非対話的に実行する](https://code.claude.com/docs/ja/ultrareview.md#run-ultrareview-non-interactively)を参照してください。
* [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/ja/env-vars) を `1` に設定します。これにより、他のバックグラウンドタスク機能もオフになります
* 以前のレビューがまだ進行中の間に、`/code-review` を再度実行します

## Claude にレビューを開始させる

Claude は、ユーザーがコマンドを入力しなくても、自ら `/code-review` を開始できます。

* **自然な言葉で依頼した場合**: 変更をレビューするよう Claude に依頼すると、Claude はスキルを実行できます
* **スケジュールタスクから**: `/code-review` をプロンプトとする[セッションスコープのスケジュールタスク](https://code.claude.com/docs/ja/scheduled-tasks.md)はレビューを実行します

セッションスコープのスケジュールタスクが[クラウドレビュー](#escalate-to-ultrareview)を起動することはないため、`/code-review` は `ultra` 引数なしでスケジュールしてください。

`/code-review` をユーザーが入力できる状態に保ちつつ、Claude とスケジュールタスクの両方がレビューを開始しないようにするには、`~/.claude/settings.json` などの[設定ファイル](https://code.claude.com/docs/ja/settings.md#where-settings-live)に [`skillOverrides`](https://code.claude.com/docs/ja/skills#override-skill-visibility-from-settings) エントリを追加します。

```json theme={null}
{
  "skillOverrides": {
    "code-review": "user-invocable-only"
  }
}
```

## ultrareview にエスカレーションする

`/code-review ultra --fix` は、より詳細な [ultrareview](https://code.claude.com/docs/ja/ultrareview.md) をクラウドで実行し、その指摘事項がセッションに戻ってきた時点で、作業ツリーに適用するよう Claude に求めます。

ultrareview は独自のスコープを使用します。

* **比較対象**: 現在のブランチとリポジトリのデフォルトブランチの比較に加え、作業ツリー内のコミットされていない変更とステージされた変更
* **機密ファイル**: `.env` や `*.tfvars` ファイルなど、認証情報やキーのような名前のファイルに対するコミットされていない変更については、Claude Code は[ローカルリポジトリをクラウドセッションにアップロードする](https://code.claude.com/docs/ja/claude-code-on-the-web.md#send-local-repositories-without-github)際のルールに従います
* **別のベース**: 別のベースと比較するには、`/code-review ultra develop` のようにブランチ名を渡します

対象が `github.com` のプルリクエストである場合、完了した指摘事項を GitHub アカウントからのコメントとして [PR に投稿する](https://code.claude.com/docs/ja/ultrareview.md#post-findings-to-the-pull-request)よう Claude に指示できます。Claude Code v2.1.227 以降が必要です。

> [!NOTE]
>
> ultrareview には、[その他の要件](https://code.claude.com/docs/ja/ultrareview.md#requirements)に加えて、claude.ai アカウントでの認証が必要です。組織で Zero Data Retention が有効になっている場合、Claude Code と Cowork に [HIPAA 構成](https://code.claude.com/docs/ja/hipaa-setup.md)が適用されている場合、または[顧客管理の暗号化キー](https://platform.claude.com/docs/en/manage-claude/cmek)（CMEK）を使用している場合は、ultrareview を実行できません。変更をローカルでレビューするには、`/code-review` を実行してください。
>
> ultrareview は Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry では利用できません。これらのプロバイダーで `/code-review ultra` を実行すると、Claude Code は代わりにセッション内でローカルレビューを実行します。

スクリプトや CI ジョブからクラウドレビューを実行するには、[`claude ultrareview` サブコマンド](https://code.claude.com/docs/ja/ultrareview#run-ultrareview-non-interactively)を使用します。このサブコマンドは指摘事項を待機し、stdout に出力します。

## `/eval-builder` でレビューを測定する

リポジトリの過去のバグのうち `/code-review` がどれを検出できるかを確認したり、`REVIEW.md` の変更をマージする前にテストしたりするには、[`/eval-builder`](https://code.claude.com/docs/ja/eval-builder) を実行します。

## レビューを変更する、またはレビューを基に構築する

`/code-review` は[バンドルスキル](https://code.claude.com/docs/ja/skills.md#bundled-skills)です。その指示は Claude Code に組み込まれているため、開いたり編集したりできる `SKILL.md` ファイルはディスク上にありません。レビューに従わせたいプロジェクトのルールがある場合は、[`REVIEW.md` ファイル](#what-the-review-reads-and-edits)に追加してください。さらに踏み込むには、次のいずれかのページから始めてください。

* **コマンドを置き換える**: `code-review` という名前のプロジェクトスキルまたは個人スキルを作成して、`/code-review` を置き換えます。[同じ名前を持つスキルを解決する](https://code.claude.com/docs/ja/skills.md#resolve-skills-that-share-a-name)を参照してください。
* **独自のレビュアーを構築する**: レビュアーの[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)またはレビュー用の[スキル](https://code.claude.com/docs/ja/skills.md)を作成します
* **関連するコマンドを使用する**: [`/simplify`](https://code.claude.com/docs/ja/commands#all-commands) はクリーンアップのみを目的にレビューして修正を適用し、[`/verify`](https://code.claude.com/docs/ja/skills#run-and-verify-your-app) はアプリを実行して変更が機能することを確認します

## 関連リソース

* [Code Review](https://code.claude.com/docs/ja/code-review.md): 組織の GitHub 上のすべてのプルリクエストをレビューするマネージドサービス
* [Ultrareview](https://code.claude.com/docs/ja/ultrareview.md): より詳細なクラウドレビューのセットアップ、制限、コスト
* [コマンド](https://code.claude.com/docs/ja/commands.md): `/code-review`、`/review`、`/simplify`、`/verify` の 1 行リファレンス
* [スキル](https://code.claude.com/docs/ja/skills.md): バンドルスキルの仕組みと独自のスキルの作成方法
