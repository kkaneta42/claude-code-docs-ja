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

# セッション出力をアーティファクトとして共有する

> アーティファクトは Claude Code の成果物を claude.ai 上のライブでインタラクティブなページに変え、プライベートに保つ、組織と共有する、または公開リンクで公開することができます。

> [!NOTE]
>
> アーティファクトは Pro、Max、Ultra、Team、Enterprise プランで利用可能で、[`/login`](https://code.claude.com/docs/ja/setup#authenticate) でサインインしたセッションが必要です。要件の完全なセットについては、[利用可能性](#availability)を参照してください。

[アーティファクト](https://claude.com/features/artifacts)は、Claude Code がセッションから claude.ai 上のプライベート URL に公開するライブでインタラクティブな Web ページです。ブラウザで開くと、セッションが続く間、その場で更新されます。他の人にも見てもらいたい場合は、ページヘッダーから共有します。

![Deploy failures by service というタイトルのアーティファクト。ページヘッダーの右側に Share ボタンがあります。ページはサンプルデータのダッシュボードで、メトリクスカード、サービス別および原因別の失敗、1 日あたりのデプロイ数のチャート、最近の失敗が表示されています。](https://mintcdn.com/claude-code/UCPg5ZI_NTwXUI09/images/artifacts-viewer-light.png?fit=max\&auto=format\&n=UCPg5ZI_NTwXUI09\&q=85\&s=7944147b3367ba3aeb8be7a5cf2f71b6)

## アーティファクトを使用する場合

ターミナルテキストが Claude が生成したものを表示するのに適さない場合にアーティファクトを使用してください。つまり、1 行ずつ読むよりも見たり操作したりする方が簡単な出力です。Claude はセッションが到達できるもの（コードベースや [接続されたツール](https://code.claude.com/docs/ja/mcp.md) を通じて取得するデータを含む）からページを構築するため、説明に段落が必要になるようなものを表示できます。たとえば、Claude に以下のことを依頼してください。

* 注釈付きの差分を使用してレビュアーをプルリクエストの説明をする
* セッションが既に取得したデータからダッシュボードをレンダリングする
* 複数の設計または実装オプションを並べて配置する
* 長いタスクが実行されている間に入力される調査タイムラインを保持する
* Slack に出力を貼り付ける代わりに、チームメイトにリンクを送信する
* 誰かが開くたびに[MCP コネクタを通じて新しいデータを取得](#pull-live-data-with-mcp-connectors)する状態ボードを公開する

これらに対応するプロンプトについては [構築できるもの](#what-you-can-build) を参照し、コネクタバックアップボードのプロンプトについては [MCP コネクタを使用してライブデータを取得](#pull-live-data-with-mcp-connectors) を参照してください。

バックエンドを必要とする内部ツールの場合は、アーティファクトを公開する代わりに独自のインフラストラクチャにデプロイしてください。アーティファクトのページが読み込めるものについては [ページの制約](#page-constraints) を参照してください。

## アーティファクトを作成する

Claude は出力がページに適している場合、自動的にアーティファクトを公開することがあります。また、直接リクエストすることもできます。リクエストするには、機能の名前を指定するか、希望する視覚的な出力をプレーンテキストで説明してください。テキストとして読むより見る方が簡単なもの（注釈付きの diff、チャート、比較するオプションのセットなど）が良い候補です。以下のプロンプトは 2 つの例です。詳細は[構築できるもの](#what-you-can-build)を参照してください。

```text wrap theme={null}
Make an artifact that walks through this PR with the diff annotated inline.
```

```text wrap theme={null}
Build a dashboard artifact of last week's deploy failures by service and keep it updated as you investigate.
```

アーティファクトは[共有](#share-an-artifact)するまで、ユーザー本人だけが見られるプライベートな状態のままです。

最初の公開後、Claude は URL を出力し、ブラウザで新しいページが開きます。

* **ページを再度開く**：`Ctrl+]` を押すと、セッションの最新のアーティファクトを再度開けます
* **このセッションのアーティファクトを確認する**：プロンプトの下にある `⧉` ピルに、アーティファクトの名前、またはセッションに複数ある場合はその数が表示されます。[フルスクリーンモード](https://code.claude.com/docs/ja/fullscreen.md)では、これをクリックすると [`/artifacts`](#find-an-artifact-again) の一覧が開きます
* **ブラウザが開かないようにする**：環境で `CLAUDE_CODE_ARTIFACT_AUTO_OPEN=0` を設定します
* **Remote Control**：claude.ai、Claude Desktop、または Claude モバイルアプリから [Remote Control](https://code.claude.com/docs/ja/remote-control.md) 経由でプロンプトを送信した場合、セッションを実行しているマシンではタブが開きません。ブラウザは、ターミナルで入力したプロンプトから Claude が次にアーティファクトを公開したときに開きます

Claude はアーティファクトのタイトルと、チャートやカレンダーなどページの内容に合ったブラウザタブアイコンを選択します。タイトルは claude.ai の[アーティファクトギャラリー](#find-an-artifact-again)と共有リンクに表示されます。特定のタイトルやタブアイコンを使いたい場合は、Claude に依頼してください。

Claude が公開できないと応答した場合、またはリンクなしでローカル HTML ファイルを書き込んだ場合、セッションでアーティファクトが有効になっていません。[利用可能性](#availability)の要件を確認してください。ターミナルに `Artifacts need a claude.ai login` と表示された場合は、サインイン方法について[該当するエラーの項目](https://code.claude.com/docs/ja/errors.md#artifacts-need-a-claude-ai-login)を参照してください。

### 公開前に Claude Code が確認する場合

権限モードによっては、入力したプロンプトに応じて Claude が公開する新しいアーティファクトが、権限プロンプトなしで処理される場合があります。クラウドのスケジュールタスクについては、[実行が確認なしでアーティファクトを公開する場合](https://code.claude.com/docs/ja/routines.md#when-a-run-publishes-an-artifact-without-asking)を参照してください。

`bypassPermissions` モード以外では、次のような場合に公開にはユーザーの承認が必要になります（[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では分類器のレビューが必要になります）。

| 条件 | Claude Code の動作 |
| :- | :- |
| セッションが [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)になっている | 各アーティファクトの最初の公開前に確認する |
| 公開が、[コネクタ呼び出し](#pull-live-data-with-mcp-connectors)や[ファイルダウンロード](#offer-a-file-download)など、ページのランタイム機能を宣言している | その公開の前に確認する |
| アーティファクトを公開共有している | 変更前に会話ごとに少なくとも 1 回確認し、アーティファクトへのコメントに返信する前にも毎回確認する |
| 入力したプロンプトではなく、セッション内で実行された[セッションスコープのスケジュールタスク](https://code.claude.com/docs/ja/scheduled-tasks.md)によって開始されたターンで Claude が公開する | 各アーティファクトの最初の公開前に確認する |
| Claude がユーザーの承認なしでは読み取れないファイルから公開する | 公開前に確認するか、そのファイルを拒否する。`Artifact` ツールの許可ルールは承認とはみなされない |
| [Manual](https://code.claude.com/docs/ja/permission-modes.md) モードまたは `acceptEdits` モードで、Claude がユーザーの承認なしでは編集できないアーティファクトのファイル（Manual モードでのプロジェクトファイルなど）に小さな変更を加える | 変更を公開する前に確認する。ファイルの編集にはユーザーの承認が必要なため、`Artifact` ツールが許可ルールの対象になっていても確認される |

[作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)外のファイルをユーザーの承認なしで Claude が読み取れるようにするには、起動時に [`--add-dir`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を使用するか、セッション中に `/add-dir` を使用して、そのフォルダを作業ディレクトリとして追加します。

公開のプロンプトに `Also makes 1 edit to that file on disk.` のような文が含まれている場合、Claude はアーティファクトのファイルの変更と公開を 1 つのステップで行います。プロンプトを承認すると、Claude Code はページを公開してから、変更をファイルに書き込みます。

## アーティファクトを更新する

Claude にページを修正するよう依頼するか、長時間実行されるタスクが進行状況に応じて再度公開するようにします。Claude は同じ URL に再度公開します。

```text wrap theme={null}
Add a per-region breakdown below the summary chart and republish.
```

別のセッションからアーティファクトを更新するには、Claude にその URL を指定するか、[`/artifacts`](#find-an-artifact-again) で添付します。

```text wrap theme={null}
Update https://claude.ai/code/artifact/5fbea6f3-... with today's numbers.
```

### ワンステップのアーティファクト更新をオフにする

ワンステップ更新とは、Claude が `Edit` や `Write` の呼び出しを介さずに、公開処理の一部としてアーティファクトのファイルに加える小さな変更です。

ワンステップ更新をオフにするには、[`CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS`](https://code.claude.com/docs/ja/env-vars) を `0` に設定します。次の例では、`~/.claude/settings.json` の `env` ブロックにこの変数を追加しています。

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS": "0"
  }
}
```

その後、Claude Code を終了して再起動してください。実行中のセッションは変数を再読み込みしないためです。

## アーティファクトを再度見つける

Claude Code で `/artifacts` を実行すると、所有しているアーティファクトと共有されているアーティファクトが一覧表示されます。現在のセッションのアーティファクトは **This session** の下に最初に表示されます。

アーティファクトを選択し、次のいずれかのキーを押します。

* **`Enter`**：現在のセッションにすでに添付されている場合はブラウザで開き、添付されていない場合は添付します
* **`o`**：ブラウザで開きます
* **`c`**：リンクをコピーします
* **`d`**：[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)以外では、確認後に所有しているアーティファクトを完全に削除します。そのリンクは自分を含むすべてのユーザーに対して機能しなくなります

Claude Code は claude.ai アカウントからリストを読み込むため、`/artifacts` は新しいセッションでも、`/clear` の後でアーティファクトのリンクがターミナルからスクロールアウトした場合でも機能します。ブラウザでは、[claude.ai/code/artifacts](https://claude.ai/code/artifacts) のギャラリーに作成したアーティファクトが一覧表示されます。

## アーティファクトを共有する

新しいアーティファクトは自分だけに表示されます。共有するには、ブラウザでアーティファクトを開き、ページヘッダーの **Share** コントロールを使用してください。

一部のビューアーは、アーティファクトを公開した人を確認できます。

* **組織内のサインイン済みビューアー**: 組織内で共有されたアーティファクトではタイトルメニューに、公開アーティファクトではページヘッダーに、自分の名前が表示されます
* **公開リンクのその他のビューアー**: アーティファクトを [Claude プロフィール](https://support.claude.com/en/articles/18519800) に追加している場合は、自分のユーザー名が表示されます。それ以外の場合は、自分の名前の代わりに `Content is user-generated and unverified.` が表示されます

共有できる相手はプランによって異なります。

* **組織内**: Team プランと Enterprise プランでは、組織内の特定のユーザーまたは全員にアクセス権を付与できます。ビューアーは、ページを表示するために claude.ai に組織のメンバーとしてサインインします。
* **共有フォルダーにアクセスできるユーザー**: Team プランと Enterprise プランでは、自分が所有しているフォルダー、または自分がエディターになっているフォルダーにアーティファクトを移動します。移動は [Artifacts ページ](https://claude.ai/artifacts) から行います。このページは claude.ai のチャットを利用できる場合に使用できます。移動後は、フォルダーにアクセスできるすべてのユーザーがアーティファクトを開けるようになり、フォルダーの所有者とエディターはアーティファクトを変更できます。
* **公開**: インターネット上の誰でも開くことができるリンクを共有でき、claude.ai へのサインインは不要です。Team プランと Enterprise プランでは、Owner が [組織に対して公開共有を有効にする](#control-public-sharing) まで、公開共有はオフになっています。

### 特定のビューにリンクする

ページにタブやセクションなど複数のビューがある場合は、そのうちの 1 つに直接リンクできます。Claude にリンクを依頼してください。

```text wrap theme={null}
Give me a link to each tab of the deploy failures dashboard.
```

各リンクは、アーティファクトのリンクの末尾に `#overview` などのアンカーを付けたものです。

### 他のユーザーと一緒に編集する

Team プランと Enterprise プランでは、ユーザーをアーティファクトのエディターにできます。アーティファクトの [共有ダイアログ](#share-an-artifact) でユーザーを追加し、その役割として **Editor** を選択します。

エディターは、[別のセッションからアーティファクトを更新する](#update-an-artifact) のと同じ方法で新しいバージョンを公開します。アーティファクトの URL を Claude に提供するか、[`/artifacts`](#find-an-artifact-again) から添付し、Claude が現在のコンテンツを取得して変更を反映して再公開します。ページを開いているすべてのユーザーが各更新をリアルタイムで確認できます。

Claude がページの古いコピーを保持している間にエディターが公開した場合、Claude Code はそのコピーに基づく公開を拒否します。その後、Claude は自身の変更を新しいバージョンにマージして、再度公開します。

## 共有されたアーティファクトを読む

誰かがアーティファクトを共有した場合、Claude にそれを読ませることができます。Claude にその URL を提供するか、[`/artifacts`](#find-an-artifact-again) から添付してください。

Claude Code はページの完全なソースをローカルファイルに保存でき、Claude はそのファイルを開くことができます。

次の場合、Claude Code は、権限モードやルールによって求められるプロンプトに加えて、[Artifact ツール](https://code.claude.com/docs/ja/tools-reference.md)がアーティファクトを読む前にユーザーの承認を求めることがあります。

* **ネットワークアクセスのないクラウドセッション**：[クラウド環境](https://code.claude.com/docs/ja/cloud-environments.md#access-levels) の場合、**None** レベルがこれに該当します。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) では代わりに分類器が承認できますが、[Cowork](https://claude.com/product/cowork) セッションでは、承認できるのはユーザー本人だけです。
* **別の組織の公開アーティファクト**：このツールは auto モードであっても、まずユーザーに確認します。`bypassPermissions` モードなど、Claude Code がユーザーに確認できない場合、このツールはこの会話でユーザーが承認していないアーティファクトを読むことができません。このツールがこれらのアーティファクトを読めるのは、[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching) がオンになっている間だけです。
* **所有者またはネットワーク設定が未確認**：Claude Code がアーティファクトの作成者を確認できない場合、またはクラウドセッションのネットワーク設定を確認できない場合は確認を求めます。ユーザーの承認はその 1 回のリクエストにのみ適用されます。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) では、ユーザーに確認する代わりに、分類器が読み取りを承認またはブロックできます。
* **plan モード**：[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode) では、Claude Code は、組織内の他の人が作成したアーティファクトを Artifact ツールが読む前に確認を求めます。

Claude が WebFetch でアーティファクトを読む場合も、WebFetch 自体の [プロンプトのルール](https://code.claude.com/docs/ja/tools-reference.md#webfetch-tool-behavior) は引き続き適用されます。

## アーティファクトのコメントを収集する

組織内のユーザーがアーティファクトにコメントできるようにするには、[共有ダイアログ](#share-an-artifact)を開き、そのユーザーに **Commenter** ロールを付与します。Claude にそのコメントを読ませ、返信させることができます。Claude Code v2.1.221 以降が必要です。Claude にコメントを読ませるには、次のいずれかを行います。

* **Claude に読むよう依頼する**：Claude にアーティファクトの URL を提供し、コメントを求めます。
* **Claude にコメントを送信する**：ページのスレッドで、**Send to Claude** チェックボックスを選択した状態でコメントを送信するか、コメント内で `@claude` にメンションします。どちらの方法でも、スレッドが有効になります。Claude にコメントを送信できるのは、アーティファクトを編集できるユーザーのみです。

Claude が返信または解決できるのは、あなたが有効にしたスレッドのみです。誰も有効にしていないスレッドは、ユーザーがページで解決するまで開いたままになります。スレッドを読むユーザーには、あなたのセッションからの返信に `Claude · via <your name>` としてあなたの名前が表示されます。

アーティファクトを公開共有する場合、公開リンク経由でのみアクセスできるユーザーはコメントを表示できず、追加することもできません。既存のコメントスレッドはアーティファクトに残り、あなたとそのエディターはまだそれらを読んで返信できます。

コメントを読むよう自分で Claude に依頼するには、URL を提供します。

```text wrap theme={null}
Read the comments on https://claude.ai/code/artifact/5fbea6f3-... and make the changes the commenters ask for.
```

v2.1.326 より前のバージョンでは、Claude がコメントを読んだり監視したりするには、[フィーチャーフラグ取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオンになっている必要があります。

### Claude にコメントに自動で返信させる

セッションがアーティファクトを公開した後、Claude Code はそのアーティファクトのコメントを監視します。アーティファクトについて Claude にコメントを送信すると、そのコメントはすぐにセッションに届き、Claude はスレッドを読んで、ユーザーが依頼しなくても返信できます。

Claude Code v2.1.228 以降が必要です。

[権限モード](https://code.claude.com/docs/ja/permission-modes.md)によって、Claude にコメントを送信したときに Claude が何をするかが決まります。

* **Claude が自動で返信する**：Claude が確認なしで返信を投稿できる権限モードを使用している場合、Claude はスレッドを読んで返信します。
* **Claude がユーザーを待つ**：plan モード外で、返信の投稿に[ユーザーの承認が必要な場合](#when-claude-code-asks-before-publishing)、`Comments are waiting on Artifact: <name>` が表示されます。その後、Claude はスレッドを読む承認を求め、返信を投稿する承認を再度求めます。後続のコメントについて通知が表示されない場合は、読んで返信するよう Claude に依頼してください。
* **Claude が plan モードで一時停止する**：`Comments are waiting on Artifact: <name>` が表示され、plan モードを終了して読んで返信するよう依頼するまで、Claude は返信しません。すべてのコメントについて通知が表示されるとは限りません。

別の編集者が Claude にコメントを送信した場合も、そのコメントがあなたのコンピューター上のセッションに届くことがあり、Claude はあなたが依頼しなくてもスレッドを読むことができます。Claude がそのスレッドで返信できるのは、あなた自身がそこで Claude にコメントを送信した後です。

1 時間以内にアーティファクトで他の編集者からのコメントまたはスレッド有効化が 60 件に達すると、その時間のコメントが古くなるまで、Claude はそのアーティファクトでの他の編集者の新しいコメントをスキップします。

`/tasks` を実行すると、セッションが監視しているアーティファクトを確認できます。`/tasks` は、Claude Code が自動で開始した監視を **System tasks** 行の下にまとめます。その行で `Enter` を押すと、一覧が表示されます。

以下のいずれかの方法で、Claude の自動返信を停止できます。

* **アイドル状態の空のプロンプトで Ctrl+C を 1 回押す**：Claude はセッションが監視しているすべてのアーティファクトへの返信を一時停止します。次のメッセージを送信した後、返信が再開されます。
* **`/tasks` でタスクを停止する**：Claude はそのアーティファクトへの返信を停止します。アーティファクトを再度公開しても返信は再開されず、後でセッションを再開しても停止は適用されたままになります。そのアーティファクトへの返信を再開するよう Claude に依頼することはできますが、Claude が常に再開できるとは限りません。
* **3 秒以内に `Ctrl+X Ctrl+K` を 2 回押す**：[すべての実行中のバックグラウンドサブエージェントを停止](https://code.claude.com/docs/ja/interactive-mode.md#general-controls)するキーの組み合わせは、セッションの残りの間、Claude がすべてのアーティファクトに返信するのも停止します。Claude に返信を再開するよう求めても、この停止は元に戻りません。

`Stopped watching Artifact: <name>` に続けて `(idle)`、`(connection lost)`、または `(made room for a newer watch)` が表示された場合は、監視を再開するために、アーティファクトを再度公開するよう Claude に依頼してください。Claude Code が自動で開始した監視は、数時間アクティビティがない状態が続くと終了することがあります。

## MCP コネクタでライブデータを取得する

アーティファクトは、誰かが閲覧するたびに [MCP コネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)を呼び出せます。そのため、ページにはそれを作成したセッション時点のスナップショットではなく、最新のデータが表示されます。アーティファクトからのコネクタ呼び出しは Pro、Max、Ultra、Team、Enterprise プランで利用でき、Claude Code v2.1.209 以降が必要です。それより前のバージョンでは、Claude はページの作成中にセッションが収集したデータをそのまま使ってページを公開します。

コネクタを利用するページを作成するには、プロンプトでコネクタと必要なデータを指定します。

```text wrap theme={null}
Build a dashboard artifact of our open pull requests that pulls the live list through my GitHub connector when the page loads.
```

claude.ai アカウントのコネクタを使用してください。`.mcp.json` のサーバーなど、Claude Code で設定したローカルの MCP サーバーは、Claude がページを作成する間はデータを提供できますが、公開されたページからは呼び出せません。

ページは読み込み時にデータを取得し、一定間隔で、または閲覧者がページ上の更新コントロールを使ったときに再取得できます。レスポンスは閲覧者のブラウザにキャッシュされるため、再度開いたページはキャッシュされたレスポンスからすぐに描画され、その後新しい結果で更新されます。

### 閲覧者に対するコネクタ呼び出しの仕組み

デフォルトでは、公開されたページがコネクタを呼び出すとき、その呼び出しには公開した人のアカウントではなく、ページを閲覧している人のアカウントが使われます。

* **各閲覧者は自分のコネクタを使用します**：呼び出しは閲覧しているアカウントの接続済みツールを通じて行われるため、同じダッシュボードを開いた 2 人でも、それぞれのアカウントがアクセスできる内容に応じて異なるデータが表示されることがあります。ページが誰かの認証情報を参照することはありません。claude.ai がページに代わって呼び出しを行います。
* **閲覧者は最初にアクセスを承認します**：claude.ai は、ページが最初にコネクタを呼び出す前に、各閲覧者に権限を求めます。拒否した閲覧者や、ページが使用するコネクタを接続していない閲覧者にも、ライブセクションを除いたページが表示されます。
* **アクションにも閲覧者のアカウントが使われます**：ページには、メッセージの投稿や issue の更新など、副作用のあるコネクタツールを呼び出すコントロールを用意できます。そのアクションは、コントロールを選択した人のアカウントを通じて実行されます。

コネクタを利用するページを共有する予定がある場合は、各ライブセクションに、必要なコネクタ名を示すフォールバックメッセージを含めるよう Claude に依頼してください。そうすれば、接続が不足している閲覧者には空のセクションではなく、何を接続すべきかが表示されます。

プランと組織の設定で許可されている範囲で、[コネクタを利用するページを共有](#share-an-artifact)し、組織内または一般に公開できます。claude.ai にサインインせずに公開リンクを開いた閲覧者や、組織外の閲覧者に対しては、コネクタ呼び出しは実行されません。そのような閲覧者には、ライブセクションを除いたページが表示されます。

> [!WARNING]
>
> ダッシュボードで[ライブ共有](https://support.claude.com/en/articles/17454700-get-started-with-claude-data#h_9b12806a2a)をオンにすると、共有する呼び出しは自分のアカウントを通じて実行されます。共有する前に、ダッシュボードにどのようなデータが表示されるかを確認してください。

### 閲覧者にライブデータが表示されない

コネクタを利用するページは描画されるものの、組織内の閲覧者に対してライブセクションが空のままになる場合は、次の原因を確認してください。

* **閲覧者がコネクタを接続していない**：閲覧者は [claude.ai/customize/connectors](https://claude.ai/customize/connectors) でコネクタを追加してから、ページを再読み込みできます。
* **閲覧者が権限の確認を拒否した**：拒否はそのページ読み込みの間だけ有効です。ページを再読み込みすると、権限の確認が再び表示されます。
* **組織でコネクタ呼び出しが無効になっている**：Owner が管理者設定の [**Enable artifact connectors** トグル](#control-connector-calls-from-artifacts)を制御します。
* **ページが、コネクタの公開していないツール名を呼び出している**：該当するセクションは、自分を含むすべての人に対して空のままになります。これは、独自のツールを少数しか公開していないゲートウェイ型のコネクタについて、その背後にある個々のツールをページが指定している場合に発生することがあります。ページが呼び出すツール名を修正して再度公開するよう Claude に依頼してください。

## ファイルダウンロードを提供する

アーティファクトは、ページが生成するファイル（テーブルの CSV エクスポートやチャートの PNG など）を[閲覧者](#share-an-artifact)に提供できます。閲覧者は、claude.ai がアーティファクトに提供するダウンロード機能を使用するボタンなどのコントロールを通じてそれを保存します。

claude.ai のアーティファクトビューアーは、ページ自体が開始するダウンロード（`data:` または `blob:` URL へのリンクを含む）をすべてブロックします。ページにこのような方法で構築されたダウンロードボタンがある場合は、Claude にダウンロード機能を使用して再構築するよう依頼してください。

ファイルを提供するには、プロンプトでコントロールとファイル形式をリクエストしてください。

```text wrap theme={null}
Add a button that downloads this table as a CSV file.
```

Claude はダウンロード機能を公開の一部として宣言します。

Team または Enterprise の組織内のユーザーは、**Viewer** ロールであっても、共有されたほとんどのアーティファクトからファイルを保存できます。このロールのユーザーがファイルを保存できない場合は、[共有ダイアログ](#share-an-artifact)で **Commenter** などのより上位のロールを付与してみてください。公開リンクによるアクセスしか持たない組織外のユーザーは、ページのダウンロードコントロールを使用できません。

## 構築できるもの

アーティファクトは Web ページであるため、HTML、CSS、およびインラインの JavaScript で表現できるものはすべてスコープ内です。以下のパターンが最も頻繁に発生します。

### 変更を通じて説明する

差分またはデザイン変更をレンダリングするページを、関連する行の横に注釈を付けてリクエストします。これにより、レビュアーは説明から再構築するのではなく、コードの横にあなたの推論を読むことができます。

```text wrap theme={null}
このプルリクエストを通じて説明するアーティファクトを作成してください。差分をマージン注釈でレンダリングし、重大度別に検出結果をカラーコーディングしてください。
```

### 代替案を比較する

1 つのページに複数のバリアントをリクエストして、互いに評価できるようにします。これはレイアウト、文言、API シェイプ、または実装計画に機能します。

```text wrap theme={null}
設定パネルの 4 つの明らかに異なるレイアウトを含むアーティファクトを作成してください。密度とグループ化を変更し、それぞれの下に 1 行のトレードオフを含むグリッドとしてレイアウトしてください。
```

### インタラクティブコントロールで調整する

スライダー、トグル、または入力フィールドを調整しているものにバインドするようリクエストします。これにより、説明する代わりに値を直接探索できます。

```text wrap theme={null}
イージングカーブ、期間、および遅延のスライダーを含むアーティファクトを構築してください。これにより、このトランジションの値を試すことができます。移動するとアニメーションがライブで表示されます。
```

### 結果をセッションに戻す

アーティファクトは、Claude に返す決定の軽量エディタとして機能できます。エクスポートコントロールをリクエストして、ターミナルに貼り付けることができるテキストを生成します。これにより、ページとの相互作用の結果がページに留まるのではなく、セッションに流れ込みます。

```text wrap theme={null}
各オープンイシューをドラッグ可能なカードとして Now、Next、Later、Cut 列全体に配置するトリアージボードアーティファクトを作成してください。「Copy as prompt」ボタンを追加して、ここに貼り付けるための最終的な順序を提供してください。
```

### 進行中の作業を追跡する

長いタスクが実行される間、Claude にアーティファクトを最新の状態に保つよう依頼します。これにより、リンクを持つ人は誰でもターミナルを読まずにフォローできます。

```text wrap theme={null}
この移行計画をチェックリストアーティファクトに変換してください。完了したアイテムをチェックし、スキップしたものについてはメモを追加してください。
```

## ビジュアルデザインを改善する

Claude がアーティファクトを構築する際、独自のパレット、タイポグラフィ、レイアウトを選択する前に、プロジェクト内の既存のデザインシステムを探します。デザイントークンは、デザインシステムが再利用する名前付きの色、タイポグラフィ、スペーシング値です。

アーティファクトを製品のブランディングと一致させるために、デザイントークンを Claude が見つけられる場所（プロジェクトの [CLAUDE.md](https://code.claude.com/docs/ja/memory.md) またはリポジトリのテーマファイルなど）に記録します。

```markdown theme={null}
## Design system

- Colors: primary #1a4d8f, accent #f59e0b, surface #f8fafc
- Typography: Inter for body, JetBrains Mono for code
- Spacing: 8px scale, 6px border radius
```

Claude はデザインシステムを独自の選択肢より高い優先度として扱い、プロンプトを両方より高い優先度として扱います。上記の見出しと形式は例です。色、フォント、スペーシングの明確なリストであれば、どのようなものでも機能します。

タイポグラフィについて、Claude は Google Fonts からタイプフェイスを読み込むことができます。Claude はその他のタイプフェイスを `@font-face` データ URI としてインライン化し、すべてのタイプフェイスにフォールバックスタックを提供するため、フォントが読み込まれない場合でもページは引き続きレンダリングされます。特定のタイプフェイスを使用するには、プロンプトまたはデザインシステムで名前を指定します。

## テンプレートからアーティファクトを開始する

claude.ai アカウント上の[アーティファクトテンプレート](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them#h_11d5a9a5fa)は Claude Code からも使用できます。たとえば、ビジュアルデザインには [Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design) テンプレートを、他の人が読んで編集するドキュメントには [Claude Docs](https://support.claude.com/en/articles/16923645-get-started-with-claude-docs) テンプレートを使用します。アカウントには Sheets、Whiteboards、Data などの他のテンプレートが含まれている場合もあります。セッションで利用できるテンプレートを確認するには、利用可能なアーティファクトテンプレートを一覧表示するよう Claude に依頼してください。

Claude Code からテンプレートを使用するには、次のものが必要です。

* [アーティファクトが利用可能](#availability)なセッション
* Team プランと Enterprise プランでは、組織でそのテンプレートがオンになっていること。オフになっている場合は、claude.ai の [**Organization settings > Artifacts**](https://claude.ai/admin-settings/artifacts) で[テンプレートをオンにする](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans#h_6e06d8f1a8)よう Owner に依頼してください。
* カスタムロールを使用する Enterprise プランでは、[そのテンプレートを含む](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans#h_d830917488)ロール
* Docs テンプレートと Sheets テンプレートの場合は、[Claude Docs コネクタ](#write-a-document-with-claude-docs)。Claude は両方のコンテンツを作成する際にこのコネクタを使用します。[コネクタをオフにした](https://code.claude.com/docs/ja/mcp.md#disable-claude-ai-connectors)場合は、先にオンに戻してください。
* Design テンプレートを [`/design` コマンド](#draft-a-design-canvas)で開始する場合は、Claude Code v2.1.265 以降

テンプレートから開始するには、テンプレート名を指定するか、「このプランをチーム用のドキュメントとして作成する」や「共有タスクスプレッドシートを作成する」など、必要な内容を説明します。Claude は一致するテンプレートを選択し、リクエストとセッションが既に持っている内容から入力し、リンクを提供します。代わりにファイルを取得するには、`.csv` などの形式を指定します。

アーティファクトを自分で編集するには、リンクを開きます。リンクは claude.ai 上のそのテンプレートのエディターに移動します。セッションから引き続き Claude に変更を依頼することもできます。エクスポート形式については、[表示とエクスポート](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them#h_1403132eb8)を参照してください。

### デザインキャンバスを作成する

UI、画面フロー、ランディングページ、またはポスターをモックアップするために、ページを構築するのではなく、`/design` をブリーフと共に実行します。Claude はデザインを 1 つのキャンバス上のアートボードとして作成し、キャンバスを Claude Design アーティファクトとして公開します。ブリーフは描画する内容を指定します。

```text wrap theme={null}
/design a settings screen for a mobile banking app
```

公開されたアーティファクトをデスクトップブラウザーで開いてアートボードを確認します。アートボード上の要素を選択して変更すると、編集は自動的に保存されます。各アートボードを PNG または PDF としてエクスポートできます。

### Claude Docs でドキュメントを作成する

Claude Docs は Claude Code にコマンドではなく claude.ai [コネクター](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai) として到達します。接続されている場合、`/mcp` はそれを `claude.ai Claude Docs` としてリストします。他の人のためのドキュメントのリクエストは、アーティファクトページではなく Claude Docs に送られます。仕様、提案、またはセッションで作成したプランのまとめです。Claude はドキュメントが作成されたときにドキュメントのリンクを提供します。

README などのコードベースに属するドキュメントはファイルのままです。Claude が Claude Docs に配置するであろう何かのためにファイルを取得するには、`.docx` またはリポジトリ内の Markdown ファイルなどの形式を指定します。`claude.ai Claude Docs` コネクタのみをオフにするには、[claude.ai コネクタを無効にする](https://code.claude.com/docs/ja/mcp.md#disable-claude-ai-connectors)を参照してください。Sheets テンプレートを使用する場合は、このコネクタも必要なため、オンのままにしてください。

## リポジトリからデザインシステムを同期する

[`/design-sync`](https://code.claude.com/docs/ja/commands#all-commands) は、React デザインシステムのリポジトリにあるコンポーネントを [Design System アーティファクト](https://support.claude.com/en/articles/14604397)として claude.ai に公開します。これにより、デザインで実際のコンポーネントを使用できます。

リポジトリ内の Claude Code プロンプトで `/design-sync` を実行します。必要に応じて、デザインシステムの名前などのヒントを添えることもできます。

```text wrap theme={null}
/design-sync Acme DS
```

リポジトリに以前の同期がない場合、Claude は名前の確認を求め、新しいアーティファクトを作成してそのリンクを提供します。初回の同期ではすべてのコンポーネントが検証されるため、大規模なリポジトリでは数時間かかることがあります。新しいアーティファクトは、[共有する](#share-an-artifact)まではユーザー本人だけが閲覧できます。同じアーティファクトへの同期を続けるには、次の手順を実行します：

* **コードでデザインシステムを変更する**：同期後のアーティファクトのページは読み取り専用になるため、コードを編集してから `/design-sync` を再度実行します。
* **`.design-sync/artifact.json` をコミットする**：Claude はアーティファクトのリンクをこのファイルに記録するため、以降の同期でユーザー本人とチームメイトが同じアーティファクトを更新できます。
* **チームメイトが同期できるようにする**：Team プランと Enterprise プランでは、チームメイトをアーティファクトの[編集者](#let-someone-edit-with-you)にすると、チームメイトの同期でもそのアーティファクトに公開できるようになります。

### スタンドアロン版 Claude Design から移行したデザインシステムに同期する

リポジトリがスタンドアロン版 Claude Design（claude.ai/design、現在は閉鎖済み）に同期されていた場合は、デザインシステムの移行先のアーティファクトを見つけ、そのリンクを `/design-sync` に渡してください。

**1. アーティファクトのリンクを見つける**

claude.ai で [**Design systems** 設定](https://claude.ai/settings/design-systems)を開き、デザインシステムを選択して、アーティファクトのリンクをコピーします。デザインシステムが見つからない場合、または **Standalone** のタグが付いている場合、次の手順はオーナーによって異なります：

* **ユーザー本人がオーナーの場合**：[移行できるかどうかとその方法](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)を確認してから、この手順を繰り返します。
* **他のユーザーがオーナーの場合**：リンクを依頼します。まだ移行されていない場合は、そのユーザーに[移行ガイド](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)を送信します。

**2. アーティファクトの編集権限を取得する**

他のユーザーがアーティファクトのオーナーである場合は、自分を[編集者](#let-someone-edit-with-you)にするよう依頼してください。

**3. 同期を開始する**

`/design-sync` を実行します。

**4. アーティファクトのリンクを Claude に渡す**

Claude が同期先を尋ねてきたら、アーティファクトのリンクで回答します。質問されずに同期が停止した場合は、[`/design-sync` の要件](#design-sync-requirements)を確認してください。

**5. ファイルを確認して承認する**

この同期によるアーティファクトへの変更は元に戻せません。Claude がアーティファクトのリンクと、置き換えまたは削除されるファイルを表示したら、それらのファイルの現在のバージョンが必要かどうかを判断します。

* **必要ない場合**：承認します。
* **必要な場合、またはわからない場合**：承認を拒否し、アーティファクトのリンクを開いて、タイトルメニューで **Duplicate** を選択してバックアップを残します。**Duplicate** を利用できない場合は、オーナーにアーティファクトの複製を依頼してください。その後、`/design-sync` を再度実行して承認します。

代わりに新しいアーティファクトに同期するには、Claude が同期先を尋ねてきたときに新しい Design System アーティファクトを依頼します。古いデザインシステムが移行済みの場合や後から移行された場合は、1 つのデザインシステムに対して 2 つのアーティファクトが存在することになります。

### `/design-sync` がアーティファクトを公開しなかった理由を確認する

`/design-sync` が公開できないと表示する場合、ローカルでのビルドしか提示しない場合、またはスタンドアロンのプロジェクトにアクセスできないと表示して終了する場合は、次の表で不足している要件を満たしてください。その後、新しいセッションを開始して `/design-sync` を再度実行してください。

| 確認項目 | 必要なもの |
| :- | :- |
| バージョン | Claude Code v2.1.334 以降、または[フィーチャーフラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオンになっている v2.1.329 以降 |
| テレメトリまたはフィーチャーフラグがオフ | v2.1.334 以降では `DISABLE_TELEMETRY`、`DO_NOT_TRACK`、`CLAUDE_CODE_DISABLE_FEATURE_FLAGS` を設定したままにできるため、それより前のバージョンを使用している場合は更新してください。いずれかを設定した状態で公開するには、`ANTHROPIC_BASE_URL` も未設定のままにするか、`api.anthropic.com` を指すようにしてください。 |
| セッション | プランとサインイン方法で[アーティファクトが利用可能](#availability)なローカルセッション。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)と [`claude remote-control`](https://code.claude.com/docs/ja/remote-control) のセッションは、アーティファクトに同期できません。 |
| Team または Enterprise での最初のアーティファクト | [**Organization settings > Artifacts**](https://claude.ai/admin-settings/artifacts) で **Design systems** がオンになっていること。組織でカスタムロールを使用している場合は、[**Design systems** 機能](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans#h_d830917488)も必要です。この設定は Enterprise ではデフォルトでオフです。いずれも Owner に依頼してください。 |
| 既存のアーティファクト | ユーザー本人がアーティファクトのオーナーまたは[編集者](#let-someone-edit-with-you)であり、そのアーティファクトに[公開リンク](#share-an-artifact)がないこと。オーナーは、ユーザー本人を編集者にしたり、公開リンクを削除したりできます。 |
| サイズ | 公開ファイルが最大 4,080 個、合計 256 MiB まで。コンポーネントごとに最大 2 ファイルとして数え、[スタンドアロン版からの移行](#move-a-design-system-from-standalone-claude-design)後の初回同期では移行されたファイルも加えます。収まるようにするには、除外するコンポーネントを Claude に伝え、`.design-sync/config.json` の変更をコミットしてください。v2.1.334 より前では同期が約 1,000 ファイルで停止することがあるため、Claude Code を更新してください。 |

## ページの制約

各アーティファクトは、ページが実行できることを制限する厳密なコンテンツセキュリティポリシー（CSP）の下で提供されます。

| 制約 | 効果 |
| :- | :- |
| 外部フォントとスクリプト | ページは Google Fonts からタイプフェイスを読み込むことができます。また、[6 つのパブリック CDN ホスト](https://code.claude.com/docs/ja/network-config.md#third-party-hosts-for-artifact-fonts-and-libraries)からスクリプトを読み込むことができます：cdnjs、Tailwind、jQuery、unpkg、Plotly、および jsDelivr 上の `/npm/` などの選択されたパス。 |
| その他の外部リクエスト | CSP は、ページがその他のホストからスクリプトを読み込むことをブロックします。自分のサーバーからの画像や、自分の API への `fetch`、XHR、WebSocket 呼び出しは失敗します。[コネクタ呼び出し](#pull-live-data-with-mcp-connectors)は claude.ai を経由し、claude.ai がネットワーク呼び出しを自身で実行します。 |
| ダウンロード | ページが生成するファイルを閲覧者が保存できるようにするために、Claude はダウンロード機能を宣言します。[ファイルダウンロードを提供する](#offer-a-file-download)を参照してください。 |
| ソースファイルタイプ | Claude は、UTF-8 で保存された HTML ファイルからページを公開します。デコードできないファイル、または置換文字 `U+FFFD` を含むファイルは[拒否されます](https://code.claude.com/docs/ja/errors.md#the-source-file-is-not-valid-utf-8-text)。 |
| ソースの場所 | ネットワークホストを指すパスにあるファイルは、読み込まれることなく拒否されます。拒否されるパスと、Windows でのマップされたドライブの例外については、[Not published: that file is on a network share](https://code.claude.com/docs/ja/errors.md#not-published-that-file-is-on-a-network-share) を参照してください。 |
| レンダリングサイズ | レンダリングされたページは 23 MiB 以下である必要があります。16 MiB を超えるページには Claude Code v2.1.348 以降が必要です。大きな埋め込み画像は、サイズ超過で公開が失敗する場合の通常の原因です。 |

アーティファクトを生成することは、他のレスポンスと同様に出力トークンを使用し、スタイル付きページはターミナルテキストと同じコンテンツよりもトークン集約的です。インライン CSS、インタラクティブコントロール用の JavaScript、特にデータ URI として埋め込まれた画像が主な要因です。アーティファクトのトークンコストを削減するには：

* 埋め込みラスター画像よりも図表に SVG または HTML と CSS を優先する
* 必要のないインタラクティビティを省略する
* ページが大規模なデータセットを完全にインライン化するのではなく要約するようにする

## 利用可能性

アーティファクトには以下のすべての条件が必要です。いずれかが満たされていない場合、Claude はローカル HTML ファイルを作成するか、公開できないと述べます。

| 要件 | 利用可能な場合 |
| :- | :- |
| プラン | Pro、Max、Ultra、Team、または Enterprise。Pro、Max、および Ultra プランでは、アーティファクトは共有するまで本人のみがアクセスでき、管理者管理は適用されません。Team および Enterprise プランでは、アーティファクトはデフォルトで有効です。Owner が claude.ai 管理者設定で[それらを組織に対して無効にする](#manage-artifacts-for-your-organization)ことができます。 |
| 認証 | セッションが claude.ai アカウントでサポートされています。CLI またはデスクトップアプリで `/login` でサインインします。Claude Tag セッションではサインイン手順は不要です。API キー、[ゲートウェイトークン](https://code.claude.com/docs/ja/llm-gateway)、またはクラウドプロバイダー認証情報を使用するセッションは公開できません。 |
| モデルプロバイダー | Anthropic API。[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、または[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md)では利用できません。 |
| 組織ポリシー | カスタマー管理暗号化キー（CMEK）、HIPAA、および[Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md)は組織に対して有効になっていません。 |
| サーフェス | Claude Code CLI、[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)、Claude デスクトップアプリバージョン 1.13576.0 以降、または[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)。[Claude Tag](https://claude.com/docs/claude-tag/overview) セッションは、Claude Tag とアーティファクトの両方が組織に対して有効な場合にもアーティファクトを公開できます。[`claude remote-control`](https://code.claude.com/docs/ja/remote-control) によって提供されるセッションは、自分でセッションを開始した場合にアーティファクトを公開できます。Claude Code v2.1.281 以降が必要です。 |

アーティファクトは次の場合にデフォルトで無効です。

* [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md)、GitHub Action、および MCP サーバーコンテキスト
* 自分のターミナルやスクリプトから [`-p` フラグ](https://code.claude.com/docs/ja/headless) を付けて Claude Code を実行する場合
* [`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](https://code.claude.com/docs/ja/env-vars) 変数が設定されている場合

アーティファクトが組織に対して許可されているかどうかは、Claude Code が `api.anthropic.com` から読み込む組織のポリシーから決まります。Claude Code がポリシーを読み込めない場合、アーティファクトは利用できません。リクエストすると、Claude がその理由を説明します。

プロキシ、VPN、またはウェブフィルターが関係している場合は、それを運用している担当者に `api.anthropic.com` を通過させるよう依頼してください。Claude Code はバックグラウンドで再試行を続け、ポリシーが読み込まれて許可されると、アーティファクトが利用可能になります。

## アーティファクトを無効にする

組織の設定に関わらず、自分のセッションのアーティファクトをオフにするには、以下のいずれかを使用します。

| 場所 | 実行内容 |
| :- | :- |
| [`/config`](https://code.claude.com/docs/ja/commands#all-commands) | **Artifacts** 行をオフにします。これにより、ユーザー設定に [`"enableArtifact": false`](https://code.claude.com/docs/ja/settings-reference#enableartifact) が書き込まれます |
| [設定ファイル](https://code.claude.com/docs/ja/settings.md) | `"enableArtifact": false` を設定します。非推奨の `"disableArtifact": true` もアーティファクトをオフにします |
| [環境変数](https://code.claude.com/docs/ja/env-vars.md) | `CLAUDE_CODE_DISABLE_ARTIFACT=1` を設定します |
| [権限ルール](https://code.claude.com/docs/ja/permissions.md) | `permissions.deny` に `Artifact` を追加します |

[`--settings`](https://code.claude.com/docs/ja/cli-reference#cli-flags) ファイルで、または `CLAUDE_CODE_DISABLE_ARTIFACT` でアーティファクトをオフにした場合、あるいは管理者が [管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) でアーティファクトをオフにした場合、どの設定ファイルもアーティファクトを再度オンにすることはできません。

プロジェクトの [`.claude/settings.json` または `.claude/settings.local.json`](https://code.claude.com/docs/ja/settings#where-claude-code-looks-for-each-file) で `"enableArtifact": false` を設定して、そのファイルを読み込むセッションのアーティファクトをオフにすることもできます。どちらのファイルでも `"enableArtifact": true` はアーティファクトを再度オンにしません。プロジェクトおよびローカル設定でこのキーを尊重するには、Claude Code v2.1.242 以降が必要です。

`domain:` 部分のない `WebFetch` 拒否またはアスクルールを追加した場合、アーティファクトをオフにしたり、アーティファクト読み取りをブロックしたりしません。[`deny` または `ask` の `WebFetch(domain:claude.ai)` ルールはアーティファクト読み取りに適用されます](https://code.claude.com/docs/ja/permissions#allow-or-deny-every-fetch)。

## 組織のアーティファクトを管理する

Team プランと Enterprise プランの Owner は、[claude.ai 管理者設定](https://claude.ai/admin-settings/artifacts)からアーティファクトを管理できます。アーティファクトのコンテンツは Anthropic が運用するインフラストラクチャに保存され、アーティファクトが[公開で共有](#control-public-sharing)されていない限り、発行元の組織の認証済みメンバーと共有先の人のみに表示されます。

### アーティファクトを有効または無効にする

組織全体のアーティファクトを有効または無効にするには、[**Organization settings > Artifacts**](https://claude.ai/admin-settings/artifacts)に移動して、**Artifacts** トグルを使用します。ロールベースのアクセス制御を備えた Enterprise プランでは、アーティファクトを特定のロールにスコープすることもできます。[**Organization settings > Roles**](https://claude.ai/admin-settings/roles)に移動してロールを編集し、**Artifacts** 権限を設定します。

### アーティファクトからのコネクタ呼び出しを制御する

[アーティファクトからのコネクタ呼び出し](#pull-live-data-with-mcp-connectors)には、アーティファクトのオン/オフを切り替える **Artifacts** トグルとは別の専用トグルがあります。[**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities)に移動して、**Enable artifact connectors** トグルを使用します。同じトグルは claude.ai の会話で作成されたアーティファクトからのコネクタ呼び出しも管理します。

### 公開共有を制御する

公開共有は Team プランと Enterprise プランではデフォルトでオフになっています。メンバーがサインインなしで誰でも表示できるパブリックリンクにアーティファクトを公開できるようにするには、[**Organization settings > Artifacts**](https://claude.ai/admin-settings/artifacts)に移動して、**Artifacts** トグルの下の **External sharing** をオンにします。オフに戻すと、各アーティファクトのオーディエンスを変更することなく、既存のパブリックリンク経由のアクセスがブロックされます。再度有効にすると、アクセスが再開されます。

### Enterprise プランで保持ポリシーを設定する

アーティファクトが自動削除される前に保持される期間を設定するには、[**Organization settings > Data and privacy**](https://claude.ai/admin-settings/data-privacy-controls)に移動します。作成者にのみプライベートなアーティファクトと共有されたアーティファクトに対して、別々の保持期間を設定できます。

### Compliance API でアーティファクトのアクティビティを監査する

Enterprise プランでは、Compliance API の [Activity Feed](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed) をクエリして、誰がアーティファクトを公開、共有、または削除したかを確認できます。フィルタリングに使用するアクティビティタイプを見つけるには、[Activity Feed リファレンス](https://platform.claude.com/docs/en/api/compliance/activities/list)で `activity_types` を展開し、`artifact` を含む名前を探します。

### ビューアドメインをホワイトリストに登録する

claude.ai のビューアは、サンドボックス化された `*.claudeusercontent.com` オリジンから各アーティファクトを読み込みます。組織が送信ネットワークアクセスを制限している場合は、`claude.ai` と共にそのドメインをホワイトリストに追加します。完全なリストについては、[ネットワークアクセス要件](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)を参照してください。

アーティファクトは、[サードパーティホスト](https://code.claude.com/docs/ja/network-config.md#third-party-hosts-for-artifact-fonts-and-libraries)からフォントや JavaScript ライブラリを読み込むこともできます。

### Compliance API でアーティファクトをリストおよび削除する

[Compliance API](https://docs.claude.com/en/api/compliance)は、組織のアーティファクトをリストアップし、特定のバージョンのコンテンツを取得し、アーティファクトを削除するエンドポイントを提供します。

| メソッド | エンドポイント |
| :- | :- |
| `GET` | `/v1/compliance/apps/code/artifacts` |
| `GET` | `/v1/compliance/apps/code/artifacts/{artifact_id}/versions/{version_id}` |
| `DELETE` | `/v1/compliance/apps/code/artifacts/{artifact_id}` |

リクエストとレスポンスのスキーマについては、[Compliance API リファレンス](https://platform.claude.com/docs/en/api/compliance/apps/code/artifacts)を参照してください。

## 関連リソース

* アーティファクトと組み合わせる[プロンプティングパターンとワークフロー](https://code.claude.com/docs/ja/prompt-library.md)を参照する
* 再利用するアーティファクトプロンプトを[スキル](https://code.claude.com/docs/ja/skills.md)に変換して、コマンドとして呼び出せるようにする
* [MCP サーバーを接続](https://code.claude.com/docs/ja/mcp.md)して、Claude がページの構築中にアーティファクトにデータを取得できるようにする
