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

# Claude をゴールに向かって動作させ続ける

> /goal でコンプリーション条件を設定すると、Claude はターン間でプロンプトなしに条件が満たされるまで動作し続けます。モデルが不可能と判断するか、修正が必要なエラーが発生するとゴールがクリアされます。

`/goal` コマンドはコンプリーション条件を設定し、Claude は各ステップでプロンプトを入力しなくても、その条件に向かって動作し続けます。各ターンの後、モデルが条件が成立しているかどうかをチェックします。モデルがまだ満たされていないと判断した場合、Claude は制御を返す代わりに別のターンを開始します。ゴールは条件が満たされると自動的にクリアされます。モデルが条件を満たすことが不可能と判断した場合、または [修正が必要なエラー](#errors-you-have-to-fix-clear-the-goal) でターンが失敗した場合もクリアされます。

実質的な作業で検証可能な終了状態がある場合にゴールを使用します。

* モジュールを新しい API に移行し、すべてのコールサイトがコンパイルされてテストが成功するまで
* デザインドキュメントを実装し、すべての受け入れ基準が満たされるまで
* 大きなファイルをフォーカスされたモジュールに分割し、各モジュールがサイズ予算以下になるまで
* ラベル付きの問題バックログを処理し、キューが空になるまで

## セッションを実行し続ける方法の比較

3 つのアプローチが、プロンプト間で現在のセッションを実行し続けます。次のターンを開始するべき内容に基づいて選択します。

| アプローチ | 次のターンが開始される時期 | 停止する時期 |
| :- | :- | :- |
| `/goal` | 前のターンが終了するか、インタラクティブセッションで[アイドルチェックイン](#background-work-defers-evaluation)または[自動再試行](#other-errors-retry-or-pause-the-goal)が発生する | モデルが条件が満たされたことを確認するか、それが不可能であると判断するか、[修正が必要なエラー](#errors-you-have-to-fix-clear-the-goal)でターンが失敗するか、[`/goal clear`](#clear-a-goal)を実行する |
| [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks#run-a-prompt-repeatedly-with-%2Floop) | 時間間隔が経過する | ユーザーが停止するか、[ループが自動的に終了する](https://code.claude.com/docs/ja/scheduled-tasks.md#stop-a-loop) |
| [Stop フック](https://code.claude.com/docs/ja/hooks-guide.md#prompt-based-hooks) | 前のターンが終了する | あなた自身のスクリプトまたはプロンプトが判断する |

`/goal` と Stop hook は両方とも、すべてのターンの後に実行されます。`/goal` はセッションスコープのショートカットです。条件を入力すると、現在のセッションでのみアクティブになります。Stop hook はあなたの設定ファイルに存在し、そのスコープ内のすべてのセッションに適用され、決定論的なチェックのためにスクリプトを実行するか、モデルで評価されたチェックのためにプロンプトを実行できます。

[自動モード](https://code.claude.com/docs/ja/auto-mode-config.md)は、単独では、単一のターン内でツール呼び出しを承認しますが、新しいターンを開始しません。Claude は作業が完了したと判断すると停止します。`/goal` は、すべてのターンの後にあなたの条件をチェックする別の評価器を追加するため、コンプリーションは作業を行っているモデルではなく、別のモデルによって決定されます。この 2 つは相互に補完的です。自動モードはツールごとのプロンプトを削除し、`/goal` はターンごとのプロンプトを削除します。

> [!TIP]
>
> 上記のアプローチは、現在のセッションを実行し続けます。また、夜間テストや朝のトリアージなど、開いているセッションとは無関係に実行される作業をスケジュールすることもできます。クラウドおよび Desktop のスケジュールタスクについては、[スケジューリングオプション](https://code.claude.com/docs/ja/scheduled-tasks.md#compare-scheduling-options)を参照してください。

## `/goal` を使用する

1 つのセッションで 1 つのゴールがアクティブになります。同じコマンドは引数に応じてゴールを設定、確認、クリアします。

### ゴールを設定する

`/goal` の後に満たしたい条件を実行します。ゴールがすでにアクティブな場合、新しいゴールがそれを置き換えます。

```text theme={null}
/goal all tests in test/auth pass and the lint step is clean
```

ゴールを設定すると、条件自体をディレクティブとして、すぐにターンが開始されます。別のプロンプトを送信する必要はありません。ゴールがアクティブな間、`◎ /goal active` インジケーターがゴールの実行時間を表示します。

ゴールは権限モードを変更しません。ゴールターンが無人で実行されるようにするには、[オートモード](https://code.claude.com/docs/ja/auto-mode-config.md)で `/goal` を実行します。[マニュアルモード](https://code.claude.com/docs/ja/permission-modes.md)では、テストコマンドなど、設定で既に許可されていないツール呼び出しの前に、Claude はまだ確認を求めます。

ゴールがアクティブな間、トランスクリプトは評価者が返す各判定を表示し、Ctrl+O を押すと、その背後にある理由を確認できます。ステータスビューは最新の理由も表示するため、Claude が次に何に向かって作業しているかを確認できます。

### 効果的な条件を書く

[評価者](#how-evaluation-works)は、Claude が会話で提示した内容に対して条件を判定します。独立してコマンドを実行したりファイルを読み取ったりしないため、Claude 自身の出力が実証できるものとして条件を書いてください。「`test/auth` のすべてのテストが合格する」は、Claude がテストを実行し、結果がトランスクリプトに表示されて評価者が読むことができるため、機能します。

多くのターンにわたって成立する条件には、通常以下が含まれます。

* **1 つの測定可能な終了状態**: テスト結果、ビルド終了コード、ファイル数、空のキュー
* **明記されたチェック**: Claude がそれをどのように証明すべきか。例えば「`npm test` が 0 で終了する」または「`git status` がクリーンである」
* **重要な制約**: そこに到達する途中で変更してはならないもの。例えば「他のテストファイルは変更されない」

条件は最大 4,000 文字です。

ゴールの実行時間を制限するには、条件に `or stop after 20 turns` などのターンまたは時間句を含めます。

### ステータスを確認する

引数なしで `/goal` を実行して、現在の状態を確認します。

```text theme={null}
/goal
```

ゴールがアクティブな場合、ステータスは以下を表示します。

* 条件
* 実行時間
* 評価されたターン数
* 現在のトークン支出
* 評価者の最新の理由

ターン数と最新の理由は、最初の評価が実行された後に表示されます。

ゴールがアクティブではないものの、セッション内でそれ以前にゴールが達成されたか、[ゴール自身の停止ルールによって終了した](#when-a-goal-ends-at-a-limit-in-its-condition)場合、ターミナルのステータスにはそのゴールの条件が表示されます。どのように終了したかと、その期間、ターン数、出力トークンも表示されます。

### ゴールをクリアする

`/goal clear` を実行して、解決前にアクティブなゴールを削除します。

```text theme={null}
/goal clear
```

Claude は `Goal cleared:` の後に条件を出力して確認するか、何もアクティブでない場合は `No goal set` を出力します。

`stop`、`off`、`reset`、`none`、`cancel` は `clear` のエイリアスとして受け入れられます。`/clear` を実行して新しい会話を開始すると、アクティブなゴールも削除されます。

### アクティブなゴールで再開する

セッションが終了したときにまだアクティブだったゴールは、`--continue`、`--resume`、または[セッションピッカー](https://code.claude.com/docs/ja/sessions.md#use-the-session-picker)で[セッションを再開](https://code.claude.com/docs/ja/sessions.md#resume-a-session)すると復元されます。`claude --resume` ピッカーからの復元には Claude Code v2.1.239 以降が必要です。

ゴールのターン数とタイマーはリセットされます。

### 非対話的に実行する

`/goal` は[非対話モード](https://code.claude.com/docs/ja/headless.md)、[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)、および [Remote Control](https://code.claude.com/docs/ja/remote-control.md) で機能します。

ゴールのループを 1 回の呼び出しで実行するには、次のコマンドのように `-p` フラグを使用します。このコマンドは、Claude がファイルを編集できるように [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を追加しています。

```bash theme={null}
claude -p "/goal CHANGELOG.md has an entry for every PR merged this week" --permission-mode auto
```

デフォルトのテキスト出力では、ループが終了したときに Claude の最終応答が出力されるため、多くのターンを実行するゴールは停止しているように見える場合があります。`--output-format stream-json --verbose` を追加して、ループの実行時に各メッセージを出力します。

Ctrl+C でプロセスを中断して、解決前に非対話的なゴールを停止します。

## 評価の仕組み

`/goal` は、セッションスコープの [プロンプトベースの Stop フック](https://code.claude.com/docs/ja/hooks.md#prompt-based-hooks) のラッパーです。Claude が各ターンを終了するたびに、Claude Code は条件と現在までの会話を、設定済みの [小型高速モデル](https://code.claude.com/docs/ja/model-config.md) に送信します。モデルは 3 つの判定のいずれかを返します。各判定には短い理由が付きます。

* **未達成**: Claude は作業を続け、理由を次のターンのガイダンスとして受け取ります。
* **達成**: Claude Code はゴールをクリアし、ゴールが達成されたこと、またはゴールが [条件内の上限で終了した](#when-a-goal-ends-at-a-limit-in-its-condition) ことをトランスクリプトに記録します。
* **不可能**: 評価者は条件を満たすことが不可能だと判断しました。Claude Code はゴールをクリアし、理由とともにトランスクリプトに失敗エントリを記録します。自分でクリアする必要はありません。

Claude がツールを使用せずに複数ターン連続で評価者に応答した場合、Claude Code はループを停止し、ゴールを設定したまま制御をユーザーに返します。評価は次のプロンプト後に再開されます。[フックガイド](https://code.claude.com/docs/ja/hooks-guide.md#stop-hook-hits-the-block-cap) では、基礎となるメカニズムについて説明しています。

### ゴールが条件内の上限で終了した場合

ターミナルに `Goal ended by its own stop rule` と表示された場合、ゴールは `or stop after 20 turns` のような [条件](#write-an-effective-condition) 内の上限または終了条件に達しています。作業が未完了の可能性があるため、メッセージの下にある理由を読んで、残っている作業を確認してください。Claude に作業を続行させるには、新しい上限を指定して [ゴールを再度設定](#set-a-goal) してください。

### ターンが失敗した場合

ターンが失敗した場合、Claude Code はエラーがユーザーによる修正が必要なものである場合、ゴールをクリアします。その他のエラーの場合、ゴールは設定されたままになります。

#### 修正が必要なエラーはゴールをクリアします

修正するまでクリアされないエラーでターンが失敗した場合、Claude Code はゴールをクリアし、原因を名前で示す警告を出力します。警告は `Goal cleared after an unrecoverable error` で始まり、`Run /goal again to continue` で終わります。原因を修正してから、`/goal <condition>` で [ゴールを再度設定](#set-a-goal) してください。ゴールをクリアする失敗には次のものがあります。

* 認証失敗。Claude Code が独自の認証情報を管理している場合です。デスクトップアプリや [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) など、ホストがあなたのために認証情報を管理している場合、Claude Code はホストが独自にアクセスを復元するため、ゴールをアクティブなままにします。
* Claude Code が claude.ai のログインを更新できないほどのディスク容量不足。Claude Code が独自の認証情報を管理している場合です。警告には `(disk full)` と表示されます。[Claude Code の設定ディレクトリがあるディスクの空き容量を確保してください](https://code.claude.com/docs/ja/errors.md#could-not-refresh-your-login-disk-full)。
* クレジット残高の枯渇
* [自動コンパクション](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window) でクリアできないコンテキストオーバーフロー
* 利用できないモデル

#### その他のエラーはゴールを再試行または一時停止します

その他の失敗の場合、ゴールは設定されたままになります。Claude Code v2.1.269 以降のインタラクティブセッションでは、Claude Code は原因を名前で示す行を出力し、自動的に再試行するか、あなたを待ちます。

* **再試行**: サーバーの過負荷や接続の切断など、自動的にクリアされる傾向がある失敗の場合、`Goal still active` で始まる通知は次の試行までの待機時間を示します。3 回の自動再試行後、ゴールは代わりに一時停止されます。
* **一時停止**: API レート制限、claude.ai [使用制限](https://code.claude.com/docs/ja/errors.md#youve-hit-your-session-limit)、またはターンを終了したフックなど、再試行が繰り返されるだけの失敗の場合、`Goal paused` で始まる通知は原因を名前で示します。セッションが [使用制限がリセットされたときに自動的に続行するのを待機中](https://code.claude.com/docs/ja/interactive-mode.md#wait-for-a-usage-limit-to-reset) の場合、Claude はその後、ゴール達成に向けて作業を再開します。

いつでもメッセージを送信して、次のターンをすぐに開始できます。自動再試行をオフにするには、[`CLAUDE_CODE_GOAL_CHECKIN_MINUTES`](https://code.claude.com/docs/ja/env-vars) を `0` に設定します。これにより、[チェックイン](#background-work-defers-evaluation) もオフになります。

### バックグラウンド作業は評価を遅延させます

サブエージェントまたはバックグラウンドシェルコマンドがターン終了時に実行中の場合、Claude Code はそのターンの評価をスキップします。バックグラウンド作業が実行されていない状態で終了する次のターンの終了時に評価されます。バックグラウンド作業が完了すると、Claude Code は結果を新しいターンとして Claude に配信するため、プロンプトを入力する必要はありません。

バックグラウンド作業がゴールを 30 分間待機させた後、チェックインが必要になります。チェックインでは、Claude Code は実行中のタスクをリストアップし、Claude に出力を読み取り、進捗がある場合は待機を続け、スタックしているものを修正または停止するよう求めます。最初のチェックイン後、Claude Code は後続の各チェックインの前に 2 倍の時間待機します。最初の間隔の最大 4 倍まで：デフォルトでは、最初のチェックイン後 1 時間、その後 2 時間ごと。Claude Code は期限が来たチェックイン（最初のものを含む）を 2 つの方法のいずれかで配信します。

* **ターンが終了したとき**: Claude Code は、作業がまだ実行中の状態で終了する次のターンの終了時にチェックインを配信します。`-p` で開始されたセッションなど、非インタラクティブセッションでは、これが Claude Code がチェックインを配信する唯一の方法です。
* **セッションがアイドル中**: インタラクティブセッションでは、Claude Code はあなたの次のプロンプトを待つ代わりに、チェックインを配信するために独自にターンを開始します。バックグラウンド作業が結果を報告せずに停止した場合、Claude Code は Claude にゴール達成に向けて続行するよう求めます。Claude Code はあなたのプロンプト間で、ゴールごとに最大 3 つのアイドルチェックインを開始します。3 番目のアイドルチェックインでは、Claude Code はアイドルチェックインが別のプロンプトを送信するまで一時停止されていることを示します。v2.1.246 より前では、アイドルチェックインは無制限でした。アイドルチェックインには Claude Code v2.1.236 以降が必要です。

v2.1.239 より前では、この方法でバックオフするのはアイドルチェックインのみでした。ターン終了時に配信されたチェックインは最初の間隔で繰り返されました。

最初の間隔を変更するには、[`CLAUDE_CODE_GOAL_CHECKIN_MINUTES`](https://code.claude.com/docs/ja/env-vars) を設定します。Claude Code はあなたの値を 30 分の間隔の代わりに使用し、後続の間隔をそれに応じてスケーリングします。チェックインと [自動再試行](#other-errors-retry-or-pause-the-goal) をオフにするには、`0` に設定します。

チェックインには Claude Code v2.1.234 以降が必要です。

### 評価モデルとコスト

別のモデルで評価するには、[`ANTHROPIC_DEFAULT_HAIKU_MODEL`](https://code.claude.com/docs/ja/model-config#environment-variables) を設定します。

> [!WARNING]
>
> Claude Code は `/goal` 評価だけでなく、小型高速モデルを使用するあらゆる場所で `ANTHROPIC_DEFAULT_HAIKU_MODEL` を読み取ります。これを設定すると、Claude Code は [`haiku` エイリアス](https://code.claude.com/docs/ja/model-config#model-aliases) もそのモデルに解決し、セッションタイトルの生成やその他の一部のバックグラウンドタスクをそのモデルで実行します。

評価者は、セッションが設定されているプロバイダーで実行されます。ツールを呼び出さないため、Claude が既に会話で表示したものだけを判定できます。

> [!NOTE]
>
> 評価トークンは、メインターンの支出に加えて課金されます。

## 要件

Claude Code は、評価器がフックシステムの一部であるため、[ワークスペース信頼ルール（設定ファイル内のフックと同じ）](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder)の下で `/goal` を利用可能にします。[`disableAllHooks`](https://code.claude.com/docs/ja/hooks#disable-or-remove-hooks) が `true` の場合（設定の優先順位が適用された後）、または [`allowManagedHooksOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedhooksonly) が管理設定で設定されている場合も、`/goal` は利用できません。

## 関連項目

* [プロンプトを `/loop` で繰り返し実行する](https://code.claude.com/docs/ja/scheduled-tasks#run-a-prompt-repeatedly-with-%2Floop)：条件が成立するまでではなく、時間間隔で再実行する
* [プロンプトベースのフック](https://code.claude.com/docs/ja/hooks-guide.md#prompt-based-hooks)：カスタム評価ロジックが必要な場合は、独自の Stop hook を作成する
* [自動モード](https://code.claude.com/docs/ja/auto-mode-config.md)：ツール呼び出しを自動的に承認して、各ゴール ターンが無人で実行されるようにする
* [スケジューリング比較](https://code.claude.com/docs/ja/scheduled-tasks.md#compare-scheduling-options)：開いているセッションとは無関係にスケジュールで作業を実行する
