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

# コンテキストウィンドウを探索する

> Claude Code のコンテキストウィンドウがセッション中にどのように満たされるかのインタラクティブなシミュレーション。自動的に読み込まれるもの、各ファイル読み込みのコスト、ルールとフックが発火するタイミングを確認できます。

Claude Code のコンテキストウィンドウには、セッションについて Claude が知っているすべてのものが含まれます。つまり、あなたの指示、読み込まれたファイル、Claude 自身の応答、およびターミナルに表示されないコンテンツです。以下のタイムラインは、スタートアップからコンパクションまでの完全なセッションを再生します。何が読み込まれ、各ファイル読み込み、ルール、フックが Claude の作業中に追加するもの、そしてサブエージェントが大きな読み込みをコンテキストから外す方法を確認できます。[書かれた説明](#what-the-timeline-shows)で同じコンテンツをリストとして確認できます。

## タイムラインが示すもの

* **何も入力する前に**: CLAUDE.md、自動メモリ、MCP ツール名、スキルの説明がすべてコンテキストに読み込まれます。CLAUDE.md の代わりに [AGENTS.md ファイル](https://code.claude.com/docs/ja/memory.md#agents-md)が読み込まれる場合もあります。ユーザー自身のセットアップによっては、[出力スタイル](https://code.claude.com/docs/ja/output-styles.md)や [`--append-system-prompt`](https://code.claude.com/docs/ja/cli-reference) からのテキストなど、ここにさらに多くのものが追加される可能性があります。
* **Claude が作業するとき**: 各ファイル読み込みがコンテキストに追加され、[パススコープ付きルール](https://code.claude.com/docs/ja/memory.md#path-specific-rules)は一致するファイルと一緒に自動的に読み込まれ、[PostToolUse フック](https://code.claude.com/docs/ja/hooks-guide.md)は各編集後に発火します。
* **フォローアップ プロンプト**: [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)は独自の別のコンテキストウィンドウで研究を処理するため、大きなファイル読み込みはあなたのコンテキストウィンドウから外れます。サマリーと小さなメタデータトレーラーだけが戻ってきます。
* **セッションの最後に**: `/compact` を実行すると、会話が構造化されたサマリーに置き換えられます。ほとんどのスタートアップコンテンツは自動的に再読み込みされます。何が再読み込みされ、何が要約されるかについては、[コンテキスト圧縮後に残るもの](#what-survives-compaction)を参照してください。

> [accordion] 各ステップのトークン数
>
> タイムラインのセッション例で、各ステップがどれだけのトークンを追加するかを比較します。数値は例示であり、CLAUDE.md のサイズ、MCP サーバー、ファイルの長さによって変わります。実際の数値については、[自分のセッションを確認する](#check-your-own-session)を参照してください。
>
> | フェーズ | コンテキストに入るもの | トークン数の例 |
> | :- | :- | -: |
> | 入力する前 | システムプロンプト | 4,200 |
> | 入力する前 | 自動メモリ（`MEMORY.md`） | 680 |
> | 入力する前 | 環境情報 | 280 |
> | 入力する前 | MCP ツール名 | 120 |
> | 入力する前 | スキルの説明 | 450 |
> | 入力する前 | `~/.claude/CLAUDE.md` | 320 |
> | 入力する前 | プロジェクトの CLAUDE.md | 1,800 |
> | 最初のプロンプト | ユーザーのプロンプト | 45 |
> | Claude が作業するとき | `src/api/auth.ts` の読み込み | 2,400 |
> | Claude が作業するとき | `src/lib/tokens.ts` の読み込み | 1,100 |
> | Claude が作業するとき | ルール `api-conventions.md` | 380 |
> | Claude が作業するとき | `middleware.ts` の読み込み | 1,800 |
> | Claude が作業するとき | `auth.test.ts` の読み込み | 1,600 |
> | Claude が作業するとき | ルール `testing.md` | 290 |
> | Claude が作業するとき | `refreshToken` の検索 | 600 |
> | Claude が作業するとき | Claude の分析 | 800 |
> | Claude が作業するとき | `auth.ts` の編集 | 400 |
> | Claude が作業するとき | Prettier フックの出力 | 120 |
> | Claude が作業するとき | `auth.test.ts` の編集 | 600 |
> | Claude が作業するとき | Prettier フックの出力 | 100 |
> | Claude が作業するとき | `npm test` の出力 | 1,200 |
> | Claude が作業するとき | Claude による変更内容のサマリー | 400 |
> | フォローアップのプロンプト | ユーザーのフォローアップのプロンプト | 40 |
> | フォローアップのプロンプト | Claude によるサブエージェントの呼び出し | 80 |
> | フォローアップのプロンプト | サブエージェントのサマリー | 420 |
> | フォローアップのプロンプト | Claude の応答 | 1,200 |
> | セッションの最後 | `!git status` とその出力 | 180 |
> | セッションの最後 | `/commit-push` スキルの本文 | 620 |
>
> `/compact` の前は、22,225 トークンが使用されています。サブエージェントは、独自のコンテキストウィンドウでさらに 9,890 トークンを使用します。
>
> `/compact` の後は、17,095 トークンが使用されています。内訳は、「入力する前」の行、1,725 トークンの会話サマリー、「Claude が作業するとき」で読み込まれた 4 つのファイル、そして `/commit-push` スキルの本文です。

## コンテキスト圧縮後に残るもの

長いセッションでコンテキスト圧縮が行われると、Claude Code は会話履歴をコンテキストウィンドウに収まるようにまとめます。

| メカニズム | 圧縮後 |
| :- | :- |
| システムプロンプトと出力スタイル | 両方とも引き続き適用されます |
| プロジェクトルート CLAUDE.md とスコープなしルール | ディスクから再度読み込まれます |
| 自動メモリ | ディスクから再度読み込まれます |
| スキルの説明 | 現在の[スキル](https://code.claude.com/docs/ja/skills.md)から再構築され、再度読み込まれます。Claude Code v2.1.304 以降が必要です |
| [Git ステータススナップショット](https://code.claude.com/docs/ja/settings-reference.md#includegitinstructions) | セッション開始時にスナップショットがあった場合、Claude Code はリポジトリから新しいものを読み込みます |
| [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)で Claude が作成したプラン | ディスクから再度読み込まれます |
| `paths:` フロントマターを持つルール | Claude Code が[必要に応じて](https://code.claude.com/docs/ja/memory.md#path-specific-rules)再度読み込みます |
| サブディレクトリ内のネストされた CLAUDE.md | Claude Code が[必要に応じて](https://code.claude.com/docs/ja/memory.md#how-claude-md-files-load)再度読み込みます |
| Claude が読み込んだまたは編集したファイル | Claude は最近変更されたファイルを最大 5 つまで取り戻します。ファイルのテキスト、またはファイルを再度読み込めるようにファイルのパスのいずれかを受け取ります |
| 呼び出されたスキル本体 | スキルごとおよび合計の[トークン上限](https://code.claude.com/docs/ja/skills.md#skill-content-lifecycle)まで再度追加されます。最も古いものが最初にドロップされます |
| [バックグラウンドコマンド](https://code.claude.com/docs/ja/interactive-mode.md#background-bash-commands)とバックグラウンド[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background) | 実行を続けます。Claude Code は Claude に対して、どのコマンドがまだ実行中であるかを通知し、重複を開始しないようにします |
| フックが以前に追加したコンテキスト | 会話の残りの部分と一緒にまとめられます |
| `compact` ソースと一致する [SessionStart フック](https://code.claude.com/docs/ja/hooks-guide.md#re-inject-context-after-compaction) | Claude Code がそれらを実行し、その出力を圧縮されたコンテキストに追加します |

Claude が読み込んだまたは編集したファイルを取り戻すと、ターミナルには 2 つのラベルのいずれかに続けてファイル名が表示されます。

* **`Read`**: Claude はファイルのテキストを保持しています。
* **`Referenced file`**: Claude はファイルのパスのみを保持しています。たとえば、5,000 トークンを超えるファイルの場合にこうなります。

パススコープ付きルールとネストされた CLAUDE.md ファイルは、Claude がそのトリガーファイルを読み込む、書き込む、または編集するときにメッセージ履歴に読み込まれるため、圧縮によって他のすべてのものと一緒にまとめられて消えます。ルールを圧縮後も保持する必要がある場合は、`paths:` フロントマターを削除するか、プロジェクトルート CLAUDE.md に移動してください。

スキル本体は圧縮後に再度追加されますが、大きなスキルはスキルあたりの上限に収まるようにトリミングされ、合計予算を超えると最も古い呼び出されたスキルがドロップされます。トリミングはファイルの開始部分を保持するため、`SKILL.md` の上部に最も重要な指示を配置してください。

## コンテキストがいっぱいになったとき

Claude Code は[自動圧縮のウィンドウ](https://code.claude.com/docs/ja/model-config.md#context-window-and-auto-compaction)に近づくと自動的にコンテキスト圧縮を行うため、長い会話によってセッションが終了することはありません。自動圧縮は、タイムラインの `/compact` ステップと同じように動作します。何が保持されるかについては、[コンテキストがいっぱいになったとき](https://code.claude.com/docs/ja/how-claude-code-works.md#when-context-fills-up)を参照してください。放置された会話を Claude Code が圧縮する場合については、[アイドル時の圧縮](https://code.claude.com/docs/ja/settings-reference.md#idlecompaction)を参照してください。

自動圧縮が実行される前に、自分で対処することもできます。

* **焦点を指定して圧縮する**: 長い新しいタスクを始める前に、`/compact focus on the auth bug fix` のように指示を付けて `/compact` を実行します。要約には、自動圧縮が重要だと推測する内容ではなく、ユーザーが選んだ内容が残ります。
* **会話の一部を圧縮する**: `/rewind` を実行してメッセージを選択し、**Summarize from here** または **Summarize up to here** を選びます。各オプションで何が保持されるか、また要約をどのように誘導するかについては、[巻き戻しと要約](https://code.claude.com/docs/ja/checkpointing.md#rewind-and-summarize)を参照してください。
* **圧縮のタイミングを早める・遅らせる**: `/autocompact 500k` のようにトークン数を指定して [`/autocompact`](https://code.claude.com/docs/ja/commands#all-commands) を実行し、自動圧縮が実行されるまでにコンテキストウィンドウがどれだけ埋まるかを設定します。指定できる値と上書きについては、[自動圧縮のウィンドウを設定する](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window)を参照してください。
* **タスクの合間にクリアする**: 関係のない作業に切り替えるときは `/clear` を実行します。古い会話は次に必要なファイルを押し出し、メッセージごとにトークンを消費します。
* **大量の読み込みを委任する**: 調査を[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)に任せると、ファイルの内容はユーザーのコンテキストウィンドウではなく、サブエージェントのコンテキストウィンドウにとどまります。

会話を小さくするのではなく、より大きなウィンドウが必要な場合は、100 万トークンのコンテキストウィンドウを持つモデルを選択してください。Fable モデル、Sonnet 5 以降、Haiku 5.5、Opus 4.6 以降、Sonnet 4.6 がこれに対応しています。プランごとの利用可否と `[1m]` モデルバリアントの選択方法については、[拡張コンテキスト](https://code.claude.com/docs/ja/model-config.md#extended-context)を参照してください。100 万トークンよりかなり手前でセッションが圧縮されないようにするには、[1M モデルで 400K 付近で圧縮される場合](https://code.claude.com/docs/ja/model-config.md#compaction-near-400k-on-a-1m-model)を参照してください。

自動圧縮が実行されるタイミングは、モデルと設定によって異なります。モデルごとの境界については[デフォルトの自動圧縮のしきい値](https://code.claude.com/docs/ja/model-config.md#default-auto-compact-thresholds)を参照してください。また、[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)のエイリアスなど、Claude Code がモデル ID に対して誤ったウィンドウを想定している場合は、[ゲートウェイまたはカスタムモデル ID のウィンドウを修正する](https://code.claude.com/docs/ja/model-config.md#correct-the-window-for-a-gateway-or-custom-model-id)を参照してください。

## あなた自身のセッションを確認する

ビジュアライゼーションは代表的な数値を使用しています。任意の時点でのあなたの実際のコンテキスト使用状況を確認するには、`/context` を実行して、カテゴリ別の詳細な内訳と最適化の提案を取得してください。これには、どの CLAUDE.md と自動メモリファイルが読み込まれたかが含まれます。`/memory` を実行して、これらのファイルを開いて編集してください。

[フルスクリーンモード](https://code.claude.com/docs/ja/fullscreen.md)では、`/context all` を実行するとファイルごとの一覧を確認できます。

## 関連リソース

タイムラインに示されている機能の詳細なカバレッジについては、これらのページを参照してください。

* [Claude Code を拡張する](https://code.claude.com/docs/ja/features-overview.md): CLAUDE.md とスキルとルールとフックと MCP をいつ使用するか
* [指示とメモリを保存する](https://code.claude.com/docs/ja/memory.md): CLAUDE.md 階層と自動メモリ
* [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md): 研究を別のコンテキストウィンドウに委譲する
* [ベストプラクティス](https://code.claude.com/docs/ja/best-practices.md#keep-cost-and-context-down): セッションを焦点を絞ったものに保ち、コストを抑える
* [プロンプト キャッシング](https://code.claude.com/docs/ja/prompt-caching.md): キャッシュされたプレフィックスを無効にするアクション
* [トークン使用量を削減する](https://code.claude.com/docs/ja/costs.md#reduce-token-usage): コンテキスト使用量を低く保つための戦略
