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

# コストを効果的に管理する

> トークン使用量を追跡し、チームの支出制限を設定し、コンテキスト管理、モデル選択、拡張思考設定、前処理フックを使用して Claude Code のコストを削減します。

Claude Code は API トークン消費によって課金されます。サブスクリプションプラン価格（Pro、Max、Ultra、Team、Enterprise）については、[claude.com/pricing](https://claude.com/pricing) を参照してください。開発者あたりのコストは、モデル選択、コードベースサイズ、複数インスタンスの実行や自動化などの使用パターンに基づいて大きく異なります。

エンタープライズへの導入全体では、平均コストは開発者 1 人あたり 1 稼働日約 13 ドル、開発者 1 人あたり月額 150～250 ドルで、90% のユーザーの 1 稼働日あたりのコストは 30 ドル以下です。自分のチームの支出を見積もるには、小規模なパイロットグループから始めて、以下の追跡ツールを使用してベースラインを確立してから、より広範な導入を行ってください。

このページでは Claude Code の使用量のみを対象とし、[コストを追跡する方法](#track-your-costs)、[組織のコストを管理する方法](#manage-costs-for-your-organization)、および [トークン使用量を削減する方法](#reduce-token-usage) について説明します。その他の Claude 製品の使用制限については、[Claude ヘルプセンター](https://support.claude.com) を参照してください。

## コストを追跡する

### `/usage` コマンドを使用する

> [!NOTE]
>
> `/usage` のセッションブロックは API トークン使用量を表示し、API ユーザーを対象としています。Pro、Max、および Ultra では、`Estimated cost` の数値は請求額ではありません。使用クレジットの課金方法については、[有料 Claude プランの使用クレジットを管理する](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans) を参照してください。サブスクライバーには、同じ画面にプラン使用量バー、アクティビティ統計、および使用量の内訳が表示されます。

Claude Code のプロンプトで `/usage` を実行し、**Session** 見出しの下で現在のセッションのトークン使用量を確認します。

Claude Code は、[`modelPricing`](https://code.claude.com/docs/ja/settings-reference#modelpricing) テーブルが有効でない限り、トークン数から定価に基づいてドル数値をローカルで計算します。管理者は組織の管理設定でこのテーブルを設定し、数値が契約レートを使用するようにします。テーブルが有効な間、`Estimated cost` 行には `at your organization's configured rates` という注記が付きます。この数値は推定値であるため、正式な請求情報については [組織のコストを管理する](#manage-costs-for-your-organization) を参照してください。

```text theme={null}
Estimated cost:        $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output, 940.0k cache read, 50.0k cache write ($0.55)
```

これらの合計は `/clear` が新しいセッションを開始するとリセットされるため、次のセッションの合計コストは \$0 から始まります。v2.1.211 より前では、`/clear` 全体で累積し続け、Claude Code プロセスの存続期間中に蓄積されていました。

1.1× の [データレジデンシー料金](https://platform.claude.com/docs/en/about-claude/pricing#data-residency-pricing) で請求される Claude API からの応答については、Claude Code はセッションコスト数値において、その応答のトークンの定価に 1.1 を乗じます。同じ合計が [ステータスラインのコストフィールド](https://code.claude.com/docs/ja/statusline.md#cost-and-duration-tracking) にも表示され、乗算後の数値は [`--max-budget-usd`](https://code.claude.com/docs/ja/cli-reference#cli-flags) にもカウントされます。

#### プロンプトキャッシュ統計

メイン会話の最初の API 応答の後、Claude Code はセッションブロックに `Prompt cache (main)` 行も追加します。これはセッションの [プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md) 使用量をまとめたものです。リクエスト数、キャッシュから提供された入力トークンのシェア、キャッシュミス、およびキャッシュが現在ウォーム状態かどうかです。Claude Code v2.1.251 以降が必要です。

```text theme={null}
Prompt cache (main):   14 requests · 91% of input tokens from cache · 2 misses (last 6m 10s ago, 310.2k tokens re-cached) · 1 expected rebuild (compaction or tool-result clearing) · warm (1h TTL, last activity 40s ago)
```

行のミス、予想される再構築、およびウォーム状態またはコールド状態の部分は以下を意味します。

* **ミス**: キャッシュが既に保持していたコンテンツを再処理したリクエスト。最後のミスの時刻と、それらのリクエストがキャッシュに書き戻したトークン数が表示されます。[キャッシュを無効化するアクション](https://code.claude.com/docs/ja/prompt-caching.md#actions-that-invalidate-the-cache) は通常の原因をリストしています。Claude Code が最後のミスの可能性のある原因を特定できる場合、行にはその原因も表示されます。例えば `likely cause: tool definitions changed` のようにです。可能性のある原因テキストには Claude Code v2.1.260 以降が必要です。
* **予想される再構築**: Claude Code 自身が [圧縮](https://code.claude.com/docs/ja/prompt-caching.md#compacting-the-conversation) またはコンテキストから古いツール結果をクリアすることで会話を書き直した直後は、同じ種類のミスを代わりに予想される再構築としてカウントします。この部分は、少なくとも 1 つの予想される再構築が発生した後にのみ表示されます。
* **ウォーム状態またはコールド状態**: キャッシュされたプレフィックスが [キャッシュ有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime) 内にあるかどうか。有効な TTL が表示されます。キャッシュがコールド状態の場合、行はセッションがアイドル状態だった期間を表示します。API がキャッシュトークンを報告していない場合、行は代わりに `no prompt caching reported by the API` で終わります。

カウントは API の応答のキャッシュトークンフィールドから取得されるため、行はすべてのプロバイダーとゲートウェイで機能します。メイン会話のみをカバーし、サブエージェントはカバーしません。`/clear` はセッションブロックの残りとともにリセットします。

ステータス行スクリプトは [`prompt_cache` オブジェクト](https://code.claude.com/docs/ja/statusline#prompt-cache-fields) から同じ数値を読み取ることができます。

#### プラン使用量の内訳

Pro、Max、Ultra、Team、または Enterprise プランでは、`/usage` はプラン制限に対してカウントされるものの内訳も、推奨事項とともに表示します。

* **属性**: スキル、サブエージェント、プラグイン、および個別の MCP サーバーに属性付けされた最近の使用量。それぞれが合計のパーセンテージとして表示されます。
  MCP サーバーのシェアは、そのツール結果の 1 つを消費したリクエストのみをカウントします。v2.1.222 より前では、MCP サーバーへの 1 回の呼び出しの後、Claude Code はその後のすべてのリクエストをそのサーバーに属性付けし、そのシェアを過大評価していました。
* **推奨事項**: 提案される変更。1 行に 1 つずつ表示されます。各行は最近の使用量のシェア（10% 以上）で始まります。例: `25%  Trim ~/code/api/CLAUDE.md · 49k tokens per request`。
  * **シェアの読み方**: その行が使用量のどれだけに当てはまるかを示すものであり、変更によってどれだけ節約できるかを示すものではありません。1 つのリクエストが複数の行にカウントされることがあるため、シェアの合計が 100% を超える場合があります。
  * **推奨事項の適用方法**: Claude Code に適用可能なものを適用させるには、[修正ショートカットで推奨事項を適用する](#apply-recommendations-with-the-fix-shortcut) を参照してください
* **ループ**: 最近ターミナルセッションで実行された最も負荷の高い [`/loop` またはその他のセッションスコープのスケジュールタスク](https://code.claude.com/docs/ja/scheduled-tasks) ごとの行。合計トークン数で並べられ、残りの件数も表示されます。Claude Code v2.1.242 以降が必要です。
  * **各行が報告する内容**: タスクの実行頻度、実行回数、合計トークンと実行ごとのトークン、および最後の実行時刻
  * **停止して再作成したループ**: Claude Code はタスクのプロンプトをキーとして行を管理するため、停止して再作成したループは 1 つの行のままです

`d` または `w` を押して、過去 24 時間と過去 7 日間を切り替えます。数値は概算であり、このマシン上のローカルセッション履歴から計算されるため、他のデバイスまたは claude.ai からの使用量は含まれていません。

[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md#check-account-and-usage) では、属性シェアと推奨事項が Account & usage ダイアログに Day および Week トグルとともに表示されます。ループ行は含まれません。

#### 修正ショートカットで推奨事項を適用する

`/usage` のフッターに `f to fix 2 of 3` などのヒントが表示されている場合、`f` を押すと、Claude Code が対処可能な推奨事項に対処します。`f` ショートカットには Claude Code v2.1.305 以降が必要です。

1. 進行中のターンが終了した後、Claude Code は `run` なしで行に表示されている各 [`/effort`](https://code.claude.com/docs/ja/model-config#adjust-effort-level) コマンドを実行します。
2. 次に Claude は、対処可能なその他の各行についてのステップを含む 1 つのプロンプトを受け取ります。このプロンプトは、各変更を行う前にその変更をユーザーに示すよう Claude に求めます。

`f` を押したときに各行がどう処理されるかを確認するには、最初の列で行の形式を見つけてください。

| 行の形式 | 行の例 | `f` を押したとき |
| :- | :- | :- |
| 前に `run` がない `/effort` コマンドで終わる | `40%  Switch from max to high effort · /effort high` | Claude Code がコマンドを実行します |
| `run` とコマンドで終わる | `30%  Compact before you step away · run /compact` | この行に対しては何も起こりません。Claude Code のプロンプトで自分でコマンドを実行してください |
| その他の内容で終わる | `25%  Trim ~/code/api/CLAUDE.md · 49k tokens per request` | これらの行の一部については Claude がプロンプト内でステップを受け取り、残りについては何も起こりません。ある行について Claude が変更を示さない場合は、その推奨事項に自分で従ってください |

`f to fix 2 of 3` では、最初の数字は `f` を押したときに Claude Code が対処する行の数を、2 番目の数字は表示されている行の数を示します。`f to fix both` のように `of` を含まないヒントは、Claude Code が表示されているすべての行に対処することを意味します。

[Remote Control](https://code.claude.com/docs/ja/remote-control.md) が接続されている間、フッターに `f` ヒントは表示されません。`f` を押したときに `Nothing was sent. Turn off Remote Control to use fixes.` と表示されて `/usage` が閉じる場合は、`/usage` を開いている間に Remote Control が接続されています。`f` を再び使用するには、[Remote Control を切断](https://code.claude.com/docs/ja/remote-control.md#check-connection-status) してから、Claude Code のプロンプトで `/usage` を実行し、もう一度 `f` を押してください。

#### 使用量クレジット支出を確認する

`/usage` は [使用量クレジット](#add-usage-credits-to-your-subscription) がオンの間、使用量クレジット行も表示します。行に表示される内容はプランによって異なります。

* **Pro、Max、および Ultra**: 月間支出制限を設定している場合、その月間支出制限に対して測定された現在の月の支出。制限を設定していない場合、行は `Unlimited` を表示し、支出数値は表示されません。
* **Team および Enterprise**: 自分に適用される、組織が設定した [制限](#claude-for-teams-and-enterprise) に対して測定された、現在の月の自分の支出。組織全体をカバーする制限は行に表示されません。自分の制限がない場合、行は制限なしで支出を表示します。自分に対して使用クレジットがオフの場合、`/usage` は使用クレジット行を表示しません。

支出制限がある場合、使用クレジットがオンになるとすぐに行が表示され、最初に使用クレジットを支出するまで 0% を表示します。v2.1.236 より前では、`/usage` は Pro、Max、および Ultra プランでのみ行を表示し、支出制限のある行は何かを支出するまで非表示のままでした。

#### 使用量リクエストが失敗した場合

プラン制限のリクエストが失敗した場合（ほとんどの場合、使用量エンドポイントがレート制限されているため）、`/usage` は失敗に関する注記と、すでに取得済みの使用量バーを表示します。`Showing last-known usage` という注記が表示される場合、そのバーは過去 60 分以内にこのマシンに保存されたものです。`r` を押して再試行します。

`/usage` に `rate limited until 3:14am` などのメッセージが表示される場合、それは Claude Code がその時刻までプラン制限を再取得できないことを意味し、Claude での作業が制限されているわけではありません。それより前に `r` を押しても、同じメッセージが表示されます。新しいデータを取得するには、その時刻以降に `r` を押してください。

### スピナー横のトークン数を読む

Claude がメイン会話で作業している間、スピナー横の行の末尾に経過時間とトークン数が表示されることがあります（例: `Deciphering… (10m 27s · ↓ 5.5k tokens)`）。これは、現在のターンでこれまでに生成された出力のリアルタイムの概算カウントです。出力の受信中やツールの実行中は、カウント横の矢印が下を向きます。

* **対象となるもの**: ターンが生成する出力。Claude がストリーミングで返すテキストやツール呼び出し、思考、[フォアグラウンド](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background) で実行されるサブエージェントの出力など
* **対象外のもの**: Claude Code がモデルに送信する内容。そのため、プロンプト、会話履歴、その他のコンテキストはこのカウントに影響しません
* **リセットされるタイミング**: 各ターンの開始時と、Claude Code が [会話を圧縮する](https://code.claude.com/docs/ja/prompt-caching.md#compacting-the-conversation) とき
* **非表示になる場合**: 出力が届き始めるまでの間、行の幅が狭すぎて収まらない場合、および [スクリーンリーダーモード](https://code.claude.com/docs/ja/accessibility.md) の場合

このカウントは、`/usage` セッションブロックの `Usage by model` の出力数値とは一致しません。後者は 1 ターンではなくセッション全体を合計するためです。また、[詳細モードで追加される](https://code.claude.com/docs/ja/statusline.md#notifications-share-the-status-line-row) トークン数とも異なります。そちらは 1 ターンの出力ではなくコンテキストのサイズを測定するためです。

### 使用パターンを分析する

[`/insights`](https://code.claude.com/docs/ja/commands#all-commands) を実行して、使用したトークン数ではなく、作業方法に関するレポートを取得します。このマシン上の最近のセッションを分析し、作業内容、誤解されたリクエストやバグのあるコードなどの摩擦点、および Claude Code をより効果的に使用するための提案をカバーする HTML レポートを作成します。1 回の実行は、まだ見たことのない最大 200 セッションを分析し、非常に短いセッションはスキップします。セッションが除外される場合、レポートヘッダーは分析されたカウントを括弧内の合計とともに表示します。例えば `200 sessions (412 total)` のようにです。

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)がセッションで利用可能で、最近のセッションのほとんどがそれなしで実行された場合、レポートはそれらのセッション全体で auto モードが処理できたであろう権限プロンプトの数の推定値も含めることができます。

Claude Code は最新のレポートを `~/.claude/usage-data/report.html` に書き込み、各実行のタイムスタンプ付きコピーを同じディレクトリに保存するため、以前のレポートは上書きされません。Claude Code はセッションデータの残りと同じスケジュールでレポートを削除します。起動時に、[`cleanupPeriodDays`](https://code.claude.com/docs/ja/claude-directory#cleaned-up-automatically) より古いファイルを削除します。デフォルトは 30 日です。

任意のプランおよび任意のプロバイダーで `/insights` を実行できます。分析は通常のセッションと同じプロバイダーとアカウントを通じて実行され、トークンはプランまたは API 使用量に対してカウントされます。他のデバイスおよび claude.ai からのセッションは含まれていません。

### サブスクリプションに使用量クレジットを追加する

[使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) を使用すると、プランの使用制限を超えて作業を続けることができます。これらを管理するには、`/login` を通じて claude.ai サブスクリプションにサインインした後、`/usage-credits` を実行します。このコマンドは API キー認証では利用できず、組織が使用クレジットをオンにできない場合は表示されないことがあります。

セルフサービス Enterprise 組織、Enterprise トライアル、および AWS Marketplace を通じて請求される Enterprise 組織では、コマンドには Claude Code v2.1.248 以降が必要です。以前のバージョンは [`Unknown command: /usage-credits`](https://code.claude.com/docs/ja/errors#unknown-command) で拒否します。

次の表は、ロールごとのコマンドの動作を示しています。

| ロール | `/usage-credits` の動作 |
| :- | :- |
| Pro、Max、または Ultra サブスクライバー | ブラウザで [**Settings > Usage**](https://claude.ai/settings/usage) を claude.ai で開きます。**Usage credits** セクションで、使用クレジットをオンまたはオフにし、クレジット残高、今月の支出、および月間支出制限を確認できます |
| 請求アクセス権を持つ Team または Enterprise メンバー | 組織の使用量設定である [**Organization settings > Usage**](https://claude.ai/admin-settings/usage) をブラウザで開きます |
| 請求アクセス権を持たない Team または Enterprise メンバー | [フォアグラウンド](https://code.claude.com/docs/ja/agent-view.md) のターミナルセッションで入力すると、Claude Code は確認を求めたうえで、組織の管理者にリクエストを送信できます。v2.1.211 より前では、Claude Code は確認ステップなしでリクエストを送信していました |

以前のリクエストが管理者を待機している間に `/usage-credits` を再度実行した場合、Claude Code はリクエストが既に送信されたことを通知し、重複を送信しません。管理者がリクエストを却下した後、コマンドを再度実行すると新しいリクエストが送信されます。v2.1.222 より前では、却下されたリクエストも新しいリクエストをブロックしていました。

Pro、Max、および Ultra プランでは、使用クレジットが残っている状態で支出制限に達した場合、ターミナルで `/rate-limit-options` を実行して制限を引き上げるか削除します。サーバーが変更を拒否した場合は、[Could not update your spend limit](https://code.claude.com/docs/ja/errors.md#could-not-update-your-spend-limit) を参照してください。

## 組織のコストを管理する

Claude Code にアクセスする方法によって、利用可能なコントロールが異なります。Claude for Teams または Enterprise プラン、Claude Console、またはクラウドプロバイダーです。Console およびクラウドプロバイダーでは、使用量はトークンごとに組織に請求されます。組織がサインイン方法を混在させている場合、各開発者は認証した方法に従ってメーター化されます。

次の表は、各セットアップを、支出を確認する場所、支出をキャップする場所、およびユーザーごとの数値を取得する方法にマップしています。個別の Pro、Max、または Ultra プランでは、管理する組織がないため、[fast mode](https://code.claude.com/docs/ja/fast-mode.md#see-where-fast-mode-spend-appears) を含む [サブスクリプションに使用クレジットを追加](#add-usage-credits-to-your-subscription) の下で、独自の使用クレジット支出を追跡してください。

| セットアップ | 支出を確認 | 支出をキャップ | ユーザーごとのレポート |
| :- | :- | :- | :- |
| [Claude for Teams または Enterprise](#claude-for-teams-and-enterprise) | [org analytics の支出レポート](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans) | 管理者設定の支出制限 | [支出レポート CSV](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans)、Enterprise の [Enterprise Analytics API](https://platform.claude.com/docs/en/api/admin/analytics) |
| [Claude Console（API）](#claude-console) | [Console の Cost ページ](https://platform.claude.com/cost) | 組織およびワークスペースの支出制限 | [Console ダッシュボード](https://platform.claude.com/claude-code)、[Claude Code Analytics API](https://platform.claude.com/docs/en/build-with-claude/claude-code-analytics-api) |
| [Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry](#cloud-providers) | クラウド請求コンソール | クラウドの予算コントロール | [OpenTelemetry](https://code.claude.com/docs/ja/monitoring-usage.md) または [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway) |

[OpenTelemetry エクスポート](https://code.claude.com/docs/ja/monitoring-usage.md) はすべてのセットアップで機能し、ユーザーごとのトークンおよびコストメトリクスをほぼリアルタイムで独自の可観測性スタックにストリーミングする唯一のオプションです。

### 契約レートで支出をレポートする

デフォルトでは、Claude Code は開発者に表示するすべてのコスト数値を定価で計算するため、組織が契約レートを支払う場合、`/usage`、ステータス行、および OpenTelemetry の数値は請求書と一致しません。一致させるには、[`modelPricing`](https://code.claude.com/docs/ja/settings-reference#modelpricing) マネージド設定をレートに設定してください。この設定は Claude Code が報告する内容を変更し、Anthropic が請求する内容ではありません。Claude Code v2.1.242 以降が必要です。

**1. 設定を書き込む**

契約の条件を、次のフィールドのいずれかまたは両方に入力してください。[`modelPricing` エントリ](https://code.claude.com/docs/ja/settings-reference#modelpricing) に例があります。

* **`overrides`**: 各モデルの 100 万トークンあたりのレート
* **`multiplier`**: 一律の割引には 1 未満、マークアップには 1 より大きい値。マークアップには Claude Code v2.1.271 以降が必要です。

**2. 管理設定を通じてデプロイする**

[管理設定](https://code.claude.com/docs/ja/managed-settings.md)として配信してください。サーバー管理設定、MDM ポリシー、`managed-settings.json`、または [ポリシーヘルパー](https://code.claude.com/docs/ja/managed-settings.md#compute-the-policy-with-a-helper-program) を使用できます。

**3. 設定が読み込まれたことを確認する**

[管理設定を受け取った](https://code.claude.com/docs/ja/managed-settings.md#read-the-source-in-%2Fstatus) セッションで `/usage` を実行してください。Session ブロックの `Estimated cost` 行に `at your organization's configured rates` と表示されます。

契約が変更されたときは設定を更新してください。

数値は推定値です。`/model` ピッカーの 100 万トークンあたりの価格は定価のままです。

### Claude for Teams および Enterprise

Claude for Teams および Enterprise プランでは、claude.ai を使用して Claude Code の支出を管理します。各プランの使用制限と請求については、[Team または Enterprise プランで Claude Code を使用する](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan) を参照してください。

* **支出を確認**: [org analytics の支出レポート](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans) は、ユーザーごとおよびモデルごとの推定支出を CSV エクスポート付きで表示し、毎日更新されます。Team プランと、Standard シートおよび Premium シートを持つシートベースの Enterprise プランでは、レポートは使用クレジット支出をカバーし、Owner が [使用クレジット](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans) をオンにすると表示されます。対象の Enterprise プランでコストコード別の支出を確認するには、[プロジェクトタグを使用してコストコード別に支出を追跡する](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags) を参照してください。
* **採用を確認**: [analytics ダッシュボード](https://claude.ai/analytics/claude-code) は、日次アクティブユーザー、セッション、および貢献メトリクスを表示し、貢献データの CSV エクスポート付きです。[analytics でチーム使用状況を追跡](https://code.claude.com/docs/ja/analytics.md) を参照してください。
* **支出をキャップ**: [**Organization settings > Usage**](https://claude.ai/admin-settings/usage) で支出制限を設定します。支出制限の仕組みについては、[Team およびシートベースの Enterprise プラン](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans) または [使用量ベースの Enterprise プラン](https://support.claude.com/en/articles/11526368-how-am-i-billed-for-my-enterprise-plan) のヘルプセンター記事を参照してください。
* **ユーザーごとの数値を取得**: Enterprise プランでは、[Enterprise Analytics API](https://platform.claude.com/docs/en/api/admin/analytics) は Claude Code を含む Claude サーフェス全体のユーザーごとの使用状況およびコストレポートを返します。Primary Owner は [claude.ai/analytics/api-keys](https://claude.ai/analytics/api-keys) で `read:analytics` スコープを持つキーを作成します。Teams プランでは、[支出レポート CSV](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans) をエクスポートします。これはユーザーごとおよびモデルごとのトークン使用量と推定支出をリストします。

[Claude Enterprise 消費ガイド](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide) は管理者向けの計画リファレンスです。Claude チャット、Claude Code、および Cowork 全体で消費がどのように異なるかを説明しています。

### Claude Console

API 組織は、組織の [支出制限](https://platform.claude.com/docs/en/api/rate-limits#setting-your-own-spend-limit) と [ワークスペース](https://platform.claude.com/docs/en/build-with-claude/workspaces) を使用して Claude Code 支出を管理します。Console で [ワークスペース支出制限を設定](https://platform.claude.com/docs/en/build-with-claude/workspaces#workspace-limits) したり、[コストと使用状況レポートを表示](https://platform.claude.com/docs/en/build-with-claude/workspaces#usage-and-cost-tracking) したりできます。

> [!NOTE]
>
> メンバーが初めてサインインし、Claude Code がそのメンバー用に [API キーを作成](https://code.claude.com/docs/ja/authentication.md#sign-in-without-an-api-key) すると、Console 組織に「Claude Code」というワークスペースが自動的に作成されます。このワークスペースの API キーを自分で作成することはできません。このワークスペースは Claude Code の認証と使用専用です。
>
> ほとんどの組織では、このワークスペースの Claude Code トラフィックは組織全体の API レート制限にカウントされます。このワークスペースの割り当て分に上限を設けるには、Console の [Rate limits ページ](https://platform.claude.com/usage/limits) で [このワークスペースのレート制限](https://platform.claude.com/docs/en/api/rate-limits#setting-lower-limits-for-workspaces) を設定できます。

Console の [Cost](https://platform.claude.com/spending/cost) ページと [Usage](https://platform.claude.com/spending/api-usage) ページでは、**No API key** の項目に、[API キーなしでサインインした](https://code.claude.com/docs/ja/authentication.md#sign-in-without-an-api-key)開発者による Claude Code の使用量が含まれます。

各ユーザーの使用量を確認するには、Cost ページまたは Usage ページで **Group by** を **User** に設定します。サービスアカウントの使用量など、特定の人物に紐付かない使用量は **No user** として表示されます。ユーザー別のグループ化には、すべてのメンバーとワークスペースを閲覧できる [Admin](https://platform.claude.com/docs/en/manage-claude/admin-api#organization-roles-and-permissions) などのロールが必要です。

ユーザーごとのレポートについては、[Console ダッシュボード](https://platform.claude.com/claude-code) はメンバーごとの支出と受け入れられた行を表示し、[Claude Code Analytics API](https://platform.claude.com/docs/en/build-with-claude/claude-code-analytics-api) は [Admin API キー](https://platform.claude.com/settings/admin-keys) を使用してプログラムで日次のユーザーごとのメトリクスを返します。[API 顧客向けの analytics](https://code.claude.com/docs/ja/analytics.md#access-analytics-for-api-customers) を参照してください。

#### レート制限の推奨事項

チーム向けに Claude Code を設定する場合、組織のサイズに基づいて、これらのユーザーあたりのトークン/分（TPM）およびリクエスト/分（RPM）の推奨事項を検討してください。

| チームサイズ | ユーザーあたり TPM | ユーザーあたり RPM |
| - | - | - |
| 1～5 ユーザー | 200k～300k | 5～7 |
| 5～20 ユーザー | 100k～150k | 2.5～3.5 |
| 20～50 ユーザー | 50k～75k | 1.25～1.75 |
| 50～100 ユーザー | 25k～35k | 0.62～0.87 |
| 100～500 ユーザー | 15k～20k | 0.37～0.47 |
| 500 ユーザー以上 | 10k～15k | 0.25～0.35 |

たとえば、200 ユーザーがいる場合、各ユーザーに 20k TPM をリクエストするか、合計 400 万 TPM（200\*20,000 = 400 万）をリクエストできます。

チームサイズが大きくなるにつれて、ユーザーあたりの TPM は減少します。これは、より大きな組織では Claude Code を同時に使用するユーザーが少ない傾向があるためです。これらのレート制限は個別ユーザーレベルではなく組織レベルで適用されます。つまり、他のユーザーが積極的にサービスを使用していない場合、個別ユーザーは計算された共有量を一時的に超えて消費できます。

> [!NOTE]
>
> 大規模グループとのライブトレーニングセッションなど、異常に高い同時使用シナリオが予想される場合は、ユーザーあたりのより高い TPM 割り当てが必要になる場合があります。

### クラウドプロバイダー

Amazon Bedrock、Google Cloud の Agent Platform、および Microsoft Foundry では、Claude Code はトークンごとにクラウドアカウントに請求され、支出コントロールはクラウドプロバイダーの請求コンソールにあります。Claude Code はクラウドからメトリクスを Anthropic に送信しないため、[analytics ダッシュボード](https://code.claude.com/docs/ja/analytics.md) および Claude Code Analytics API はこの使用量をカバーしません。

ユーザーごとのコスト帰属については、3 つのオプションがあります。

* **OpenTelemetry**: 各開発者のマシンから [メトリクスをエクスポート](https://code.claude.com/docs/ja/monitoring-usage.md) して、独自の可観測性スタックに送信します。これにより、プロバイダーに関係なく、ユーザーごとのトークンカウント、コスト、およびツールアクティビティが得られます。
* **Claude apps gateway**: セルフホストされた [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) は、ユーザーごとの使用状況帰属、トークンカウント付きの OTLP メトリクス、およびこれらのプロバイダーの [ユーザーごとの支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md) を提供します。
* **LLM ゲートウェイ**: すべての Claude Code トラフィックをキーごとに支出を追跡するプロキシを通じてルーティングします。複数の大規模企業は [LiteLLM](https://code.claude.com/docs/ja/llm-gateway) を使用していると報告しており、これはオープンソースツールで [キーごとに支出を追跡](https://docs.litellm.ai/docs/proxy/virtual_keys#tracking-spend) します。このプロジェクトは Anthropic と提携しておらず、セキュリティについて監査されていません。

### 開発者が制限について質問する場合

開発者は通常、制限に関する質問を管理者に持ち込むため、どの上限に達したかを知ることが役立ちます。これらの状況は異なることを意味します。

* **「You've hit your session limit」または「You've hit your weekly limit」**: サブスクリプションプランのシートベースの使用ウィンドウ。これらのウィンドウはすべてのモデル全体で共有されるため、開発者は `/model` でモデルを切り替えてアクセスを復元することはできません。メッセージはウィンドウがリセットされるときを表示します。モデル固有の「You've hit your Opus limit」または「You've hit your Sonnet limit」メッセージの後、`/model` でそのファミリー外のモデルに切り替えると、開発者は作業を続けることができます。[使用制限エラー](https://code.claude.com/docs/ja/errors.md#youve-hit-your-session-limit) を参照してください。開発者がその間にできることは以下の通りです。
  * [`/usage-credits`](#add-usage-credits-to-your-subscription) を実行して、使用クレジットを管理またはリクエストします。
  * Claude Code v2.1.234 以降では、[リセット後に中断されたタスクを自動的に待機して続行](https://code.claude.com/docs/ja/interactive-mode.md#wait-for-a-usage-limit-to-reset) してください。そのセクションでは、Claude Code がいつ自動的に待機を開始するか、および開発者が `/rate-limit-options` からそれを選択するときを一覧表示しています。フリート全体で Claude Code が自動的に待機を開始するかどうかを制御するには、[マネージド設定](https://code.claude.com/docs/ja/settings.md#settings-precedence) で [`autoContinueAtUsageLimit`](https://code.claude.com/docs/ja/settings-reference#autocontinueatusagelimit) を設定してください。
* **「You've hit your individual spend limit」、「org's monthly spend limit」、または「team's shared budget」**: 開発者のリクエストは使用クレジットに請求され、それらのクレジットは設定した支出制限に達しています。開発者が続行できるようにするには、[**Organization settings > Usage**](https://claude.ai/admin-settings/usage) に移動して、メッセージに示された制限を増やしてください。メッセージがプランのリセット時刻も示している場合、開発者は代わりにそれまで待つことができます。各バリアントについては、[エラー リファレンス](https://code.claude.com/docs/ja/errors.md#youve-hit-your-monthly-spend-limit) を参照してください。
* **[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) からの支出制限メッセージ**: 開発者は、セルフホストされたゲートウェイで設定された支出上限を超過しました。ゲートウェイは、上限を引き上げるまで、または上限が \$0 より大きい場合は上限がリセットされるまで、そのリクエストをブロックします。上限、リセットスケジュール、および開発者に表示されるメッセージについては、[ゲートウェイ支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md) を参照してください。
* **コンテキストまたは auto-compact 警告**: 使用制限ではありません。会話がセッションの [auto-compact ウィンドウ](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window) に近づいており、Claude Code が古い履歴を要約して領域を解放するしきい値です。開発者を [トークン使用量を削減](#reduce-token-usage) に指してください。
* **API またはクラウドプロバイダープランで予期しない高い支出**: 通常、クリアされたことのない長いセッション、または Opus がデフォルトモデルとして残されていることに遡ります。共有する最も影響の大きい習慣は、関連のないタスク間でクリアすることとジョブにモデルを一致させることの両方で、[トークン使用量を削減](#reduce-token-usage) でカバーされています。

### エージェントチームのトークンコスト

[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md) は複数の Claude Code インスタンスを生成し、各インスタンスは独自のコンテキストウィンドウを持ちます。トークン使用量はアクティブなチームメイトの数と各チームメイトが実行される期間に応じてスケーリングされます。

エージェントチームのコストを管理可能に保つには、以下を実行してください。

* チームメイトに Sonnet を使用します。これは調整タスクの機能とコストのバランスを取ります。
* チームを小さく保ちます。各チームメイトは独自のコンテキストウィンドウを実行するため、トークン使用量はおおよそチームサイズに比例します。
* スポーンプロンプトを焦点を絞ったものにします。チームメイトは CLAUDE.md、MCP サーバー、およびスキルを自動的に読み込みますが、スポーンプロンプト内のすべてが最初からコンテキストに追加されます。
* エージェントチームはデフォルトで無効になっています。[settings.json](https://code.claude.com/docs/ja/settings.md) または環境で `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` を設定して有効にします。[エージェントチームを有効にする](https://code.claude.com/docs/ja/agent-teams.md#enable-agent-teams) を参照してください。

## トークン使用量を削減する

トークンコストはコンテキストサイズに応じてスケールします。Claude が処理するコンテキストが大きいほど、より多くのトークンを使用します。Claude Code は [プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md) と自動圧縮を通じてコストを自動的に最適化します。プロンプトキャッシュはシステムプロンプトなどの繰り返されるコンテンツのコストを削減し、自動圧縮は [自動圧縮ウィンドウ](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window) に近づいたときに会話履歴を要約します。

以下の戦略は、コンテキストを小さく保ち、メッセージあたりのコストを削減するのに役立ちます。

### コンテキストを積極的に管理する

`/usage` を使用して現在のトークン使用量を確認するか、[ステータスラインを設定](https://code.claude.com/docs/ja/statusline.md#context-window-usage) して継続的に表示します。

* **タスク間でクリアする**: 関連のない作業に切り替えるときは `/clear` を使用して新しく開始します。古いコンテキストは後続のすべてのメッセージでトークンを無駄にします。ターミナルでは、`/clear <name>` を実行して離れるセッションに名前を付け、その後 `/resume` でそのセッションに復帰します。
* **カスタムのコンテキスト圧縮指示を追加する**: `/compact Focus on code samples and API usage` は、要約中に保持する内容を Claude に指示します。

プロジェクトのルートにある CLAUDE.md ファイルで圧縮の動作をカスタマイズすることもできます。

```markdown theme={null}
# Compact instructions

When you are using compact, please focus on test output and code changes
```

### 適切なモデルを選択する

ほとんどのコーディングやその他の複雑な多段階の作業には Opus から始め、より軽量で範囲が明確なタスクには Opus よりもコストが低い Sonnet に切り替えます。ターミナルでは `/model` を実行してモデルを切り替えます。この操作では選択内容がデフォルトとしても保存されます。このセッションのみで切り替えるには、`/model` ピッカーで `s` を押します。

Opus への切り替えは [セッションのモデルを継承するサブエージェント](https://code.claude.com/docs/ja/model-config.md#setting-your-model) にも適用されます。シンプルなサブエージェントタスクの場合は、[サブエージェント設定](https://code.claude.com/docs/ja/sub-agents.md#choose-a-model) で `model: haiku` を指定します。

### MCP サーバーのオーバーヘッドを削減する

MCP ツール定義は [デフォルトで遅延](https://code.claude.com/docs/ja/mcp.md#scale-with-mcp-tool-search) されるため、Claude が特定のツールを使用するまで、ツール名とサーバー指示のみがコンテキストに入ります。`/context` を実行して、何がスペースを消費しているかを確認します。

* **利用可能な場合は CLI ツールを優先する**: `gh`、`aws`、`gcloud`、`sentry-cli` などのツールは、ツールごとのリストを追加しないため、MCP サーバーよりもコンテキスト効率が高いです。Claude は CLI コマンドを直接実行できます。
* **未使用のサーバーを無効にする**: `/mcp` を実行して設定されたサーバーを確認し、積極的に使用していないサーバーを無効にします。

### 型付き言語用のコード インテリジェンスプラグインをインストールする

[コード インテリジェンスプラグイン](https://code.claude.com/docs/ja/plugins/code-intelligence.md) は、Claude にテキストベースの検索の代わりに正確なシンボルナビゲーションを提供し、不慣れなコードを探索するときの不要なファイル読み取りを削減します。単一の「定義に移動」呼び出しは、複数の候補ファイルを読み取る前に grep を実行する必要があったものを置き換えます。インストールされた言語サーバーは、編集後に型エラーを自動的に報告するため、Claude はコンパイラを実行せずにエラーをキャッチします。

### フックとスキルに処理をオフロードする

カスタム [フック](https://code.claude.com/docs/ja/hooks.md) は Claude がそれを見る前にデータを前処理できます。Claude が 10,000 行のログファイルを読んでエラーを見つける代わりに、フックは `ERROR` に対して grep を実行し、一致する行のみを返すことができます。これにより、コンテキストを数万トークンから数百に削減します。

この PreToolUse フックは、テスト出力を最後の 100 行に切り詰めます。

> [tab] settings.json
>
> これを [settings.json](https://code.claude.com/docs/ja/settings.md#where-settings-live) に追加して、すべての Bash ツール呼び出しの前にフックを実行します。
>
> ```json theme={null}
> {
>   "hooks": {
>     "PreToolUse": [
>       {
>         "matcher": "Bash",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "~/.claude/hooks/filter-test-output.sh"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

> [tab] filter-test-output.sh
>
> フックはこのスクリプトを呼び出します。`mkdir -p ~/.claude/hooks` でフォルダを作成し、以下のスクリプトを `~/.claude/hooks/filter-test-output.sh` として保存し、`chmod +x ~/.claude/hooks/filter-test-output.sh` で実行可能にします。コマンドがテストランナーであるかどうかをチェックし、テストランナーである場合は出力の最後の 100 行のみを保持します。
>
> ```bash theme={null}
> #!/bin/bash
> input=$(cat)
> cmd=$(echo "$input" | jq -r '.tool_input.command')
>
> # テストを実行している場合は、最後の 100 行のみを保持します
> pattern='^(npm test|pytest|go test)( [^;&|<>`$#\\[:cntrl:]]*)?$'
> if [[ "$cmd" =~ $pattern ]]; then
>   filtered_cmd="$cmd 2>&1 | tail -n 100"
>   echo "$input" | jq --arg filtered "$filtered_cmd" \
>     '{hookSpecificOutput: {hookEventName: "PreToolUse", updatedInput: (.tool_input + {command: $filtered})}}'
> else
>   echo "{}"
> fi
> ```

セットアップを確認するには、`/hooks` を実行して、フックが PreToolUse の下に表示されることを確認します。`claude --debug-file ./claude-debug.txt` で Claude Code を起動し、Claude に `npm test` を実行するよう依頼することもできます。フックがコマンドを書き直すと、そのログファイルには `command` と他の Bash 入力フィールドをリストする `modified tool input keys` 行が含まれます。

[スキル](https://code.claude.com/docs/ja/skills.md) は Claude にドメイン知識を与えることができるため、探索する必要がありません。たとえば、「codebase-overview」スキルはプロジェクトのアーキテクチャ、主要なディレクトリ、命名規則を説明できます。Claude がスキルを呼び出すと、構造を理解するために複数のファイルを読むトークンを費やす代わりに、このコンテキストが即座に得られます。

### CLAUDE.md からスキルに指示を移動する

[CLAUDE.md](https://code.claude.com/docs/ja/memory.md) ファイルはセッション開始時にコンテキストに読み込まれます。PR レビューやデータベースマイグレーションなどの特定のワークフロー用の詳細な指示が含まれている場合、関連のない作業を行っているときでもそれらのトークンが存在します。[スキル](https://code.claude.com/docs/ja/skills.md) はオンデマンドでのみ呼び出されたときに読み込まれるため、特殊な指示をスキルに移動することで、ベースコンテキストを小さく保ちます。必須項目のみを含めることで、CLAUDE.md を 200 行以下に保つことを目指します。

### 拡張思考を調整する

拡張思考はデフォルトで有効になっています。複雑な計画と推論タスクのパフォーマンスを大幅に向上させるためです。思考トークンは出力トークンとして課金され、デフォルトの予算はモデルに応じてリクエストあたり数万トークンになる可能性があります。

よりシンプルなタスクの場合は、`/effort` または `/model` で [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level) を下げることでコストを削減できます。代わりに `/config` で思考をオフにするには、[どのモデルとプロバイダーでそれが可能か](https://code.claude.com/docs/ja/model-config.md#where-you-cant-turn-thinking-off) を確認してください。

[固定思考予算](https://code.claude.com/docs/ja/model-config.md#adaptive-reasoning-and-fixed-thinking-budgets) を持つモデルでは、`MAX_THINKING_TOKENS` [環境変数](https://code.claude.com/docs/ja/env-vars.md) を設定することで予算を下げることもできます。たとえば `MAX_THINKING_TOKENS=8000` です。適応推論モデルはゼロ以外の予算を無視するため、代わりに effort レベルを使用します。

### 冗長な操作をサブエージェントに委譲する

テストの実行、ドキュメントの取得、またはログファイルの処理は、かなりのコンテキストを消費する可能性があります。これらを [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#isolate-high-volume-operations) に委譲して、冗長な出力がサブエージェントのコンテキストに留まり、要約のみがメインの会話に返されるようにします。

サブエージェント自身のリクエストも使用量を消費します。その消費を抑えるには、[サブエージェント用により小さいモデルを選択](https://code.claude.com/docs/ja/sub-agents.md#choose-a-model) するか、[すべてのサブエージェントを 1 つのモデルで実行](https://code.claude.com/docs/ja/sub-agents.md#run-every-subagent-on-one-model) します。

### エージェントチームのコストを管理する

エージェントチームは、チームメイトが plan モードで実行されるときに標準セッションよりも約 7 倍多くのトークンを使用します。各チームメイトが独自のコンテキストウィンドウを維持し、別の Claude インスタンスとして実行されるためです。チームタスクを小さく自己完結させて、チームメイトあたりのトークン使用量を制限します。詳細は [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md) を参照してください。

### 具体的なプロンプトを作成する

「このコードベースを改善する」のような曖昧なリクエストは広範なスキャンをトリガーします。「auth.ts のログイン関数に入力検証を追加する」のような具体的なリクエストは、Claude が最小限のファイル読み取りで効率的に作業できるようにします。

### 複雑なタスクで効率的に作業する

より長いまたはより複雑な作業の場合、これらの習慣は間違った方向に進むことからのトークン浪費を回避するのに役立ちます。

* **複雑なタスクに plan モードを使用する**: 実装前に [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode) で開始します。Claude はコードベースを探索し、承認のためのアプローチを提案し、初期の方向が間違っている場合の高額な再作業を防ぎます。
* **早期に方向を修正する**: Claude が間違った方向に向かい始めたら、Escape を押してすぐに停止します。`/rewind` を使用するか、Escape をダブルタップして、会話とコードを以前のチェックポイントに復元します。
* **検証ターゲットを指定する**: テストケースを含める、スクリーンショットを貼り付ける、またはプロンプトで予想される出力を定義します。Claude が独自の作業を検証できる場合、修正を求める必要が生じる前に問題をキャッチします。
* **段階的にテストする**: 1 つのファイルを作成し、テストしてから続行します。これにより、早期に問題をキャッチします。

## バックグラウンドトークン使用量

セッション要約とアイドル時のコンテキスト圧縮は、アイドル状態の間もトークンを使用する場合があります。それぞれが実行されるタイミングとオフにする方法については、[セッション要約](https://code.claude.com/docs/ja/interactive-mode.md#session-recap)と[アイドル時のコンテキスト圧縮](https://code.claude.com/docs/ja/settings-reference.md#idlecompaction)を参照してください。

プロンプト提案がオンの場合、Claude Code は Claude が応答した後、セッションが使用しているモデルに短いリクエストを送信して、[次のプロンプトを提案](https://code.claude.com/docs/ja/interactive-mode.md#prompt-suggestions)します。そのリクエストは会話のプロンプトキャッシュを再利用するため、ほぼキャッシュ読み取りと少数の出力トークンです。Claude Code は[アカウントが使用量制限に近い、または達している場合、提案をスキップ](https://code.claude.com/docs/ja/interactive-mode.md#when-claude-code-skips-suggestions)します。これらのリクエストを停止するには、[プロンプト提案をオフにしてください](https://code.claude.com/docs/ja/interactive-mode.md#turn-prompt-suggestions-off)。

## 長いセッションで使用量が増加する理由

数時間開いているセッションは、アクティビティが示唆するよりもはるかに多くのプラン制限を使用する可能性があります。通常、以下のいずれかの理由によります。

* **長いコンテキスト**: Claude Code はすべてのリクエストで完全な会話を送信し、Claude がツールを使用するたびに、そのツール結果のバッチを含む別のリクエストを送信します。[プロンプトキャッシング](https://code.claude.com/docs/ja/prompt-caching.md)を使用すると、Claude Code はその履歴を[キャッシュされたトークンレート](https://platform.claude.com/docs/en/about-claude/pricing)で再度読み込むため、一日中開いているセッションの 1 行の質問でも、会話全体の使用量が発生します。コンテキストを小さく保つ方法については、[コンテキストを積極的に管理する](#manage-context-proactively)を参照してください。
* **キャッシュミス**: [キャッシュライフタイム](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)より長い休止後の最初のメッセージはキャッシュをミスし、完全なコンテキストを再処理します。[リクエストに適用されるライフタイム](https://code.claude.com/docs/ja/prompt-caching.md#which-ttl-each-request-gets)と[ライフタイムを設定するための制御](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself)を参照してください。
* **スケジュールタスク**: [セッションスコープのスケジュールタスク](https://code.claude.com/docs/ja/scheduled-tasks.md)はセッションがアイドル状態でも設定された間隔で実行され、毎回完全なコンテキストを送信します。
* **バックグラウンドコマンドのチェックイン**: 一部のアカウントでは、ユーザーがターミナルから離れている間に出力を停止した[バックグラウンドコマンド](https://code.claude.com/docs/ja/interactive-mode.md#background-bash-commands)の状態を Claude が確認します。各チェックインは完全なコンテキストを送信するターンです。チェックインを終了するには、`/tasks` からコマンドを停止してください。メイン会話が開始したコマンドの場合は `Background command "<description>" is still running` と表示され、任意のメッセージを送信するとチェックインを終了してコマンドの実行を継続できます。
* **クロスセッションメッセージ**: Claude Code は[別のセッションからのメッセージ](https://code.claude.com/docs/ja/cross-session-messaging.md)をこのセッションがアイドル状態のときに新しいターンとして配信し、毎回完全なコンテキストを送信します。受信メッセージを配信する代わりに保持するには、[`crossSessionInbound`](https://code.claude.com/docs/ja/settings-reference#crosssessioninbound)を`hold`に設定してください。
* **ゴールチェックイン**: バックグラウンド作業がアクティブな[ゴール](https://code.claude.com/docs/ja/goal.md)を待機させている間、Claude Code はセッションがアイドル状態でも[その作業をチェックするよう Claude に要求](https://code.claude.com/docs/ja/goal.md#background-work-defers-evaluation)し、完全なコンテキストを送信する新しいターンを開始します。Claude Code はプロンプト間で最大 3 つのアイドルチェックインをゴールごとに開始します。v2.1.246 より前は、アイドルチェックインは無制限でした。チェックインをオフにするには、[`CLAUDE_CODE_GOAL_CHECKIN_MINUTES`](https://code.claude.com/docs/ja/env-vars)を`0`に設定してください。アイドルチェックインには Claude Code v2.1.236 以降が必要です。
* **サブエージェントとワークフロー**: すべてのサブエージェント、および[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md#cost)が生成するすべてのエージェントは、メイン会話の上に独自のリクエストを送信します。[属性の内訳](#plan-usage-breakdown)はサブエージェントのシェアを表示します。
* **エージェントチームメイト**: 各[チームメイト](#agent-team-token-costs)は、作業中に独自のリクエストを送信します。
* **コンパクション**: `/compact`は要約するコンテキストを読み込むため、[大規模なコンテキストをコンパクトにする](https://code.claude.com/docs/ja/prompt-caching.md#compacting-the-conversation)こと自体が大規模なリクエストです。継続性ではなく新しいスタートが必要な場合、`/clear`はコストがかかりません。

Pro、Max、Ultra、Team、または Enterprise プランで何を変更すべきかを確認するには、Claude Code のプロンプトで [`/usage`](#plan-usage-breakdown) を実行してください。その内訳は、最近の使用量の 10% 以上を占める動作について変更を推奨します。これらの動作には、長いコンテキストやキャッシュミスが含まれます。

## Claude Code の動作の変更を理解する

Claude Code は定期的に更新を受け取り、機能の動作方法（コスト報告を含む）が変わる可能性があります。`claude --version` を実行して、現在のバージョンを確認してください。

アカウントの請求に関する質問については、Anthropic サポートにお問い合わせください。手順と、各プランで人間のエージェントに連絡できるユーザーについては、[How to get support](https://support.claude.com/en/articles/9015913-how-to-get-support) を参照してください。
