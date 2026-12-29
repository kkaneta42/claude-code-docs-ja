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

# チェックポイント

> Claude のエディット内容と会話を追跡、巻き戻し、要約してセッション状態を管理します。

Claude Code は、作業中に Claude が行ったファイルエディットを自動的に追跡します。エディットを取り消すには、セッションで `/rewind` またはそのエイリアスである `/undo` を実行して、[巻き戻しメニュー](#rewind-and-summarize)を開きます。

## チェックポイントの仕組み

チェックポイントは、Claude が編集するファイルの復元ポイントです。

### 自動追跡

Claude Code は、自身のファイル編集ツールによって行われた変更を追跡します。

* ターンを開始するプロンプトを送信するたびに、新しいチェックポイントが作成されます
* Claude Code は、セッション内の直近 100 個のチェックポイントについてファイルのスナップショットを保持します。古いチェックポイントを破棄すると、残っているどのチェックポイントからも参照されていないスナップショットファイルが削除されます。ただし、各ファイルの最初のスナップショットは削除されません。
* Claude Code はチェックポイントを会話とともに保存するため、セッションを再開した後でも `/rewind` を実行できます
* Claude Code は、[保持期間のクリーンアップ](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)でセッションのファイルスナップショットを削除します。デフォルトでは、セッションが最後にスナップショットを保存してから約 30 日後に削除されます。スナップショットが削除されたチェックポイントに巻き戻そうとすると、[`No files were restored`](https://code.claude.com/docs/ja/errors#no-files-were-restored) で失敗することがあります。スナップショットをより長く保持するには、[`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) を設定してください。

### 巻き戻しと要約

`/rewind` を実行するか、プロンプト入力が空のときに `Esc` を 2 回押すと、巻き戻しメニューが開きます。

> [!NOTE]
>
> [vim モード](https://code.claude.com/docs/ja/interactive-mode.md#vim-editor-mode)では、NORMAL モードから `Esc` を 2 回押します。vim モード以外では、プロンプト入力にテキストが含まれている場合、`Esc` を 2 回押すとメニューは開かず、代わりにテキストがクリアされます。クリアされたテキストは入力履歴に保存されるため、巻き戻しメニューでの操作を終えた後に `Up` を押すと呼び出せます。

巻き戻しメニューには、セッション中に送信したプロンプトが一覧表示されます。操作したい時点を選択し、次のいずれかのアクションを選びます。

* **Restore code and conversation**：コードと会話の両方をその時点に戻します
* **Restore conversation**：現在のコードを維持したまま、そのメッセージまで会話を巻き戻します
* **Restore code**：会話を維持したまま、ファイルの変更を元に戻します
* **Summarize from here**：この時点以降の会話を要約に圧縮し、コンテキストウィンドウの空きを確保します
* **Summarize up to here**：この時点より前の会話を要約に圧縮し、それ以降のメッセージはそのまま残します
* **Never mind**：変更を加えずにメッセージ一覧に戻ります

2 つのコード復元オプションは、選択したチェックポイントに元に戻すべき追跡済みのファイル変更がある場合にのみ表示されます。

会話を復元するか Summarize from here を選択すると、選択したメッセージの元のプロンプトが入力フィールドに復元されるため、再送信したり編集したりできます。

Summarize up to here を選択すると、入力が空の状態で会話の末尾に戻ります。どちらの要約オプションでも、圧縮されたメッセージがあった位置に **Summarized conversation** マーカーが会話内に表示されます。

#### 巻き戻したメッセージを削除する

巻き戻しによってさかのぼったメッセージは、[保持期間のクリーンアップ](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)で削除されるまでセッションの[トランスクリプト](https://code.claude.com/docs/ja/sessions.md#where-transcripts-are-stored)に残り、送信したプロンプトは[プロンプト履歴](https://code.claude.com/docs/ja/claude-directory.md#kept-until-you-delete-them)に残ります。

プロジェクトのトランスクリプト、プロンプト履歴、および関連する状態を削除するには、シェルで [`claude purge`](https://code.claude.com/docs/ja/claude-directory#clear-local-data) を実行します。貼り付けた画像や[大きなテキスト](https://code.claude.com/docs/ja/terminal-config.md#paste-large-content)は purge 後も残り、保持期間のクリーンアップによって経過期間に応じて削除されるまで保持されます。より早く削除するには、`~/.claude/paste-cache/` と、[Claude Code の一時ディレクトリ](https://code.claude.com/docs/ja/claude-directory.md#session-scratchpad-directory)配下にある各セッションの `images/` フォルダを削除してください。

#### 次のプロンプトを送信する前に終了すると、巻き戻したメッセージが戻ることがある

戻ってきた巻き戻し済みのメッセージを削除するには、そのセッションで `/rewind` を実行し、巻き戻し先のプロンプトを選択してから、**Restore conversation** オプションを選びます。終了する前に Claude にプロンプトを送信してください。復元したファイルは、巻き戻した時点の状態のまま残ります。

#### クリアした会話より前に巻き戻す

同じ Claude Code プロセス内で以前に `/clear` を実行していた場合、巻き戻しメニューの一覧の先頭に `/resume <session-id> (previous session)` というラベルの項目が追加で表示されます。これを選択すると、`/clear` を実行する前にアクティブだった会話を再開できます。この項目は、Claude Code を終了するか別のセッションを再開するまで利用できます。

#### 要約の内容を指示する

要約してもディスク上のファイルは変更されず、元のメッセージはセッションのトランスクリプトに残るため、Claude は引き続き詳細を参照できます。要約で重点を置く内容を指示するには、矢印キーで **Summarize** オプションをハイライトし、**add context (optional)** と表示されている行に指示を入力してから `Enter` を押します。数字キーでオプションを選択すると、指示なしですぐに要約されます。

> [!NOTE]
>
> 要約は同じセッションにとどまったままコンテキストを圧縮するもので、対象を絞った `/compact` のように機能します。元のセッションをそのまま保持しつつ分岐して別のアプローチを試すには、代わりに [`/branch`](https://code.claude.com/docs/ja/sessions#branch-a-session) または `claude --continue --fork-session` を使用してください。

### VS Code での巻き戻し

[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)では、チャットパネルから巻き戻しができます。メッセージにカーソルを合わせ、その巻き戻しボタンをクリックしてから、次のいずれかのオプションを選びます。

* **Rewind code to here**：[制限事項](#limitations)の範囲内で、ファイルの変更をこのメッセージより前の状態に戻し、会話はすべて保持します。
* **Fork session from here**：このメッセージの時点で会話の新しい分岐を開始し、ファイルの変更は保持します。
* **Fork session and rewind code**：会話の新しい分岐を開始し、ファイルの変更をこのメッセージより前の状態に戻します。
* **Rewind session to here**：コードの変更をそのまま維持しつつ、このセッションをこのメッセージの前で終わるコピーに置き換えます。以降のメッセージを読むには、[**Archived sessions**](https://code.claude.com/docs/ja/vs-code-guide.md#archive-or-restore-a-session) から元のセッションを開きます。Claude Code v2.1.339 以降が必要で、[**New Look** 設定](https://code.claude.com/docs/ja/vs-code-settings.md#turn-the-new-look-on-or-off)がオンになっている必要があります。

## 一般的なユースケース

チェックポイントは以下の場合に特に便利です。

* **代替案の検討**: 開始点を失わずに異なる実装アプローチを試します
* **ミスからの回復**: バグを導入したり機能を破損させた変更をすばやく取り消します
* **機能の反復**: 動作状態に戻すことができるという確信を持って変更を試験します
* **コンテキストスペースの解放**: 冗長なデバッグセッションを中間地点から要約し、初期指示を保持します

## 制限事項

### Bash コマンドの変更は追跡されません

会話の中で Claude がファイル編集ツールでいったんファイルを編集すると、`/rewind` はその後 Bash コマンドがそのファイルに加えた変更も取り消します。Bash コマンドだけが変更したファイルは追跡されず、そのまま残ります。元に戻すには、Git などのバージョン管理を使用してください。

巻き戻しメニューでは、各プロンプトの下に、Claude がすでに編集していたファイルへの変更が、何によって行われたかにかかわらずカウントされます。シェルコマンドがそのようなファイルを変更したプロンプトにも、ファイルの変更が表示されます。

### サブエージェントの編集は復元されません

[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)は Claude のファイル編集ツールで編集を行いますが、Claude Code は通常、セッションのチェックポイントでこれらの編集をキャプチャしません。巻き戻しがそれらを復元するかどうかは、サブエージェントの実行方法によって異なります：

* **フォアグラウンドフォークスキル**：フォアグラウンドで実行される [`context: fork` を持つスキル](https://code.claude.com/docs/ja/skills#run-skills-in-a-subagent)は、ユーザー自身のターン中にワーキングツリーを編集するため、巻き戻しは通常どおりその編集を復元します。`background: false` を設定してフォークをフォアグラウンドで実行します。いくつかの状況（[スキルページに記載](https://code.claude.com/docs/ja/skills.md#run-skills-in-a-subagent)）では、この設定に関係なくそこで実行されます。
* **その他のサブエージェント**：巻き戻しで復元されるのは、会話の中で Claude がすでに編集していたファイルのみです。サブエージェントによるその他のファイルへの編集は残るため、Git などのバージョン管理を使用して元に戻してください。これには、バックグラウンドで実行されるフォークスキル（デフォルト）と、バックグラウンド [`/code-review --fix`](https://code.claude.com/docs/ja/code-review-local) 実行が含まれます。

### 外部の変更が失われる可能性があります

会話の中で Claude がファイル編集ツールを使用したファイルについては、コードを復元すると、選択したチェックポイント以降にユーザーや別のセッションがそのファイルに加えた変更が破棄される可能性があります。復元する前に、ファイルを自分でコミットまたはコピーしてください。Claude のファイル編集ツールが触れていないファイルは、そのまま残ります。

### ターン中に送信されたメッセージはチェックポイントされません

巻き戻しメニューでは、[Claude がまだ作業中に入力した](https://code.claude.com/docs/ja/interactive-mode.md#queue-messages-while-claude-works)メッセージに **No code restore**（コードの復元なし）と表示されることがあります。このように表示されたメッセージには、それ自体の[チェックポイント](#how-checkpoints-work)がありません。

そのメッセージの後に Claude が行ったファイル編集を取り消すには、ターンを開始したプロンプトを選択し、**Restore code**（コードを復元）または **Restore code and conversation**（コードと会話を復元）を選択します。これにより、メッセージが到達する前の編集を含め、ターン全体での Claude のファイル編集が元に戻されます。

### シンボリックリンクおよびハードリンクパスは復元されません

`/rewind` メニューから **Restore code**（コードを復元）または **Restore code and conversation**（コードと会話を復元）を選択すると、Claude Code は追跡されたパスのうち、シンボリックリンクまたはハードリンクであるパスをスキップし、`Restored the code, but skipped N files`（コードを復元しましたが、N 個のファイルをスキップしました）という警告を表示します。スキップされたファイルは現在の内容を保持します。これらのファイルのいずれかに対するセッションの変更を取り消すには、Claude に編集を逆にするよう依頼するか、ファイルを自分で編集してください。

復元がスキップするパスを確認するには、復元する前に `/debug` でデバッグログを有効にします：`~/.claude/debug/<session-id>.txt` のデバッグログには、スキップされた各パスが記載されます。スキップの理由と復旧手順については、[エラーリファレンスのスキップされたファイルエントリ](https://code.claude.com/docs/ja/errors.md#restored-the-code-but-skipped-files)を参照してください。

### バージョン管理の代替ではありません

チェックポイントは、クイックなセッションレベルの復旧用に設計されています。永続的なバージョン履歴とコラボレーションの場合は、Git などのバージョン管理を引き続き使用して、コミット、ブランチ、長期履歴を管理してください。

## 関連項目

* [インタラクティブモード](https://code.claude.com/docs/ja/interactive-mode.md) - キーボードショートカットとセッションコントロール
* [コマンド](https://code.claude.com/docs/ja/commands.md) - `/rewind` を使用したチェックポイントへのアクセス
* [CLI リファレンス](https://code.claude.com/docs/ja/cli-reference.md) - コマンドラインオプション
