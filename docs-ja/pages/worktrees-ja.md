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

# worktree を使用して並列セッションを実行する

> 並列 Claude Code セッションを個別の git worktree に分離して、変更が衝突しないようにします。`--worktree` フラグ、サブエージェントの分離、`.worktreeinclude`、クリーンアップ、および非 git VCS フックについて説明します。

[git worktree](https://git-scm.com/docs/git-worktree) は、独自のファイルとブランチを持つ別の作業ディレクトリであり、メインのチェックアウトと同じリポジトリ履歴とリモートを共有します。各 Claude Code セッションを独自の worktree で実行すると、各セッションが編集用にファイルの個別のコピーを持つため、1 つのセッションで機能を構築しながら、2 つ目のセッションでバグを修正できます。

> [!NOTE]
>
> 別のバージョン管理システムまたはデスクトップアプリを使用している場合は、ご自身の環境に応じた手順に従ってください。
>
> * **その他のバージョン管理システム**：[git のロジックを置き換えるフックを設定](#non-git-version-control)してください
> * **デスクトップアプリ**：[セッションを独自の worktree で実行する](https://code.claude.com/docs/ja/desktop.md#run-a-session-in-its-own-worktree)を参照してください

worktree は Claude を並列で実行するいくつかの方法の 1 つで、ファイル編集を分離します。[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)は 1 つのセッション内で作業を分割し、[セッション間メッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)を使用すると、Claude は worktree 内のセッション間で調査結果を受け渡せます。アプローチを比較するには [エージェントを並列で実行する](https://code.claude.com/docs/ja/agents.md) を参照するか、worktree とサブエージェントを一緒に使用するには [worktree でサブエージェントを分離する](#isolate-subagents-with-worktrees) に進んでください。

ほとんどのセッションで必要なのは最初の 2 つのセクションだけです。[worktree で Claude を開始](#start-claude-in-a-worktree)し、[終了時にクリーンアップ](#clean-up-worktrees)します。[セッションを再開する](#resume-a-worktree-session)、[worktree の作成方法を変更する](#customize-worktree-creation)、または[失敗をデバッグする](#troubleshooting)必要がある場合は、このページの残りの部分に戻ってください。

## worktree で Claude を開始する

`--worktree` または `-w` に名前を付けて渡すと、worktree を作成し、その中で Claude を開始します。デフォルトでは、worktree はリポジトリルートの `.claude/worktrees/<name>/` の下に、`worktree-<name>` という名前の新しいブランチ上に作成されます。

```bash theme={null}
claude --worktree feature-auth
```

別のターミナルで異なる名前を使用してコマンドを再度実行すると、2 つ目の分離されたセッションを開始できます。名前を省略すると、Claude は `bright-running-fox` などの名前を生成します。

信頼していないディレクトリで `--worktree` を使用して対話セッションを開始する前に、そこで `claude` を 1 回実行して[信頼ダイアログ](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)を受け入れてください。この信頼がないと、Claude Code はエラーで終了します。`claude -p --worktree` ではこの手順を省略できますが、`--restricted` も渡す場合は除きます。

> [!TIP]
>
> `.claude/worktrees/` を `.gitignore` に追加して、worktree の内容がメインのチェックアウトで追跡されていないファイルとして表示されないようにします。

### worktree の環境をセットアップする

worktree は新しいチェックアウトなので、そこで開発環境を初期化してください。Claude に依存関係のインストールを依頼するか、`.claude/worktrees/` の下の worktree ディレクトリでプロジェクトのセットアップを自分で実行します。`.env` などの gitignore されたファイルをすべての新しい worktree に自動的に持ち込むには、[`.worktreeinclude` ファイル](#copy-gitignored-files-into-worktrees)を追加します。

### Claude に worktree の作成を依頼する

セッション中に Claude に「worktree で作業する」と指示することもでき、Claude は [`EnterWorktree`](https://code.claude.com/docs/ja/tools-reference#enterworktree-tool-behavior) ツールを使用して worktree を作成します。worktree に入ると、Claude はターゲットパスを指定して `EnterWorktree` を呼び出すことで、`.claude/worktrees/` の下の別の worktree に直接切り替えることができます。前の worktree はディスク上に変更されずに残ります。

Claude がリポジトリの `.claude/worktrees/` ディレクトリの外のパスに入る場合、Claude Code は最初に承認を求めます。この移動により、セッションの作業ディレクトリ、書き込みアクセス、および `CLAUDE.md` や設定などのプロジェクト設定がその場所に移るためです。`EnterWorktree` の[権限ルール](https://code.claude.com/docs/ja/permissions.md)や「今後は確認しない」の選択ではこのプロンプトは抑制されず、`bypassPermissions` モードのみがスキップします。

> [!NOTE]
>
> **フックのパスは worktree に追従しません。** Claude が worktree に入った後も、Claude Code は[フック](https://code.claude.com/docs/ja/hooks.md#reference-scripts-by-path)内の `${CLAUDE_PROJECT_DIR}` を元の場所のままにし、worktree のパスは別の方法でフックに渡します。
>
> * **`${CLAUDE_PROJECT_DIR}` は変わらない**: セッションが開始されたディレクトリを引き続き指すため、`${CLAUDE_PROJECT_DIR}/.claude/hooks/check-style.sh` などのフックコマンドは引き続きそこにあるスクリプトを実行します。
> * **`cwd` は Claude に追従する**: フックの[入力 JSON](https://code.claude.com/docs/ja/hooks.md#common-input-fields) の `cwd` フィールドは worktree のルートであり、Claude が `cd` を実行すると再び移動します。フックが worktree のパスを必要とする場合はこれを読み取ります。

#### Claude に `EnterWorktree` ツールがない

Claude に worktree で作業するよう依頼しても `EnterWorktree` や `ExitWorktree` ツールがない場合は、[`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockwritesoutsideworkingdirectories) が有効になっているかどうかを確認してください。このキーが有効になると、Claude Code は両方の worktree ツールを削除するか、それらの呼び出しを拒否します。

このキーが有効なままでも、worktree での作業は続けられます。

* **対話セッション**: `claude --worktree` を使用して worktree でセッションを開始します。
* **[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#how-file-edits-are-isolated)**: Claude Code は、セッションが `EnterWorktree` を呼び出すまで、メインチェックアウトでのバックグラウンドセッションの編集を拒否しますが、セッションにはそのツールがありません。次のいずれかを行うと、セッションが編集できるようになります。
  * `claude --bg --worktree` で開始する
  * [`worktree.bgIsolation`](https://code.claude.com/docs/ja/settings-reference#worktree-bgisolation) を `"none"` に設定する
  * セッションを開始したディレクトリの下に `git worktree add` で作成した worktree で Claude に編集させる

ツールを元に戻すには、セッションで `/status` を実行して[読み込まれた設定ソース](https://code.claude.com/docs/ja/settings.md#check-what-loaded)を一覧表示し、このキーを設定しているすべてのファイルからキーを削除します。その後、Claude Code を再起動します。管理設定でこのキーが設定されている場合は、ポリシーを変更すべきかどうかを管理者に確認してください。

## worktree をクリーンアップする

Claude が git で作成した worktree 内の対話的なセッションを終了すると、Claude は作業がないか確認します。対象は、変更されたファイルや追跡されていないファイル、チェックアウトされたサブモジュール内のコミットされていない作業、および新しいコミットです。`.env` など gitignore の対象となっているファイルは対象外のため、終了時に失われる可能性があります。必要なファイルは終了前に別の場所へコピーしてください。[WorktreeCreate フック](https://code.claude.com/docs/ja/hooks.md#worktreecreate)が作成した worktree については、[WorktreeRemove](https://code.claude.com/docs/ja/hooks.md#worktreeremove) を参照してください。

* **Claude Code が worktree 内で別のセッションを検出した場合**: 削除を選択しても、worktree とブランチは保持されます。`Worktree kept at` メッセージに従ってください
* **worktree がクリーンな場合**: 名前のないセッションでは、Claude は worktree とそのブランチを自動的に削除します。[名前付き](https://code.claude.com/docs/ja/sessions.md#name-your-sessions)セッションでは最初にプロンプトが表示されるため、後で使用するために worktree を保持できます
* **worktree に作業が含まれている場合**: Claude は worktree を保持するか削除するかを求めるプロンプトを表示します。保持するとディレクトリとブランチが保存されるため、[後で戻る](#resume-a-worktree-session)ことができます。削除すると worktree ディレクトリとそのブランチが、その中のすべての作業とともに削除されます
* **別のブランチがチェックアウトされている場合**: worktree が自身のブランチ以外のブランチ上にあり、そのブランチに worktree の開始コミット以降のコミットがある場合、Claude は worktree を保持するか削除するかを求めるプロンプトを表示します。どちらを選択しても、その別のブランチとそのコミットは保持されます。削除すると、worktree ディレクトリと、Claude が worktree とともに作成した worktree 自身のブランチが削除されます
* **worktree の状態を検証できない場合**: Claude Code が worktree の変更をカウントできない、またはサブモジュールのチェックアウトを検査できない場合、worktree を自動的に削除するのではなくプロンプトを表示します。プロンプトには確認できなかった内容が示されます

`-p` を使用した非対話実行には終了プロンプトがないため、Claude はその worktree をクリーンアップしません。また Claude Code は、作成時に各 worktree に設定したロックを、後続のセッションの[古いロックのスイープ](#clean-up-subagent-and-background-session-worktrees)が解放するまでそのまま残します。削除するには `git worktree remove` を実行します。worktree がロックされているために git が拒否した場合は、先にその worktree に対して `git worktree unlock` を実行してください。

Windows では、worktree を削除しても worktree 外のファイルは削除されません。worktree 内のフォルダーが NTFS ジャンクションやディレクトリのシンボリックリンクなど、別の場所へのリンクである場合、Claude Code はリンクのみを削除します。

## worktree セッションを再開する

保持した worktree に戻るには、終了時に表示されたセッション ID を使用して、メインのチェックアウトから `claude --worktree <name> --resume <session-id>` を実行します。`<name>` には、`.claude/worktrees/` の下のフォルダ名を入力し、`+` はすべて `/` に置き換えてください。

### `--worktree` なしで再開する

worktree 内で[分離](#how-claude-code-enforces-isolation)された状態のまま終わり、ユーザーが[終了](#clean-up-worktrees)していないセッションを再開すると、Claude Code はそのセッションを元の worktree に戻し、分離された状態を維持します。これは対話的な再開、`-p` を使用した[非対話モード](https://code.claude.com/docs/ja/headless.md)での `--continue` と `--resume`、および Agent SDK に当てはまります。worktree 内に戻った後、[`ExitWorktree`](https://code.claude.com/docs/ja/tools-reference) ツールが[セッションにある場合](#claude-has-no-enterworktree-tool)、Claude はそのツールを使って worktree から退出できます。

セッションを worktree に戻す前に、Claude Code は worktree がメインのチェックアウトとは別のチェックアウトのままであることを検証し、チェックに失敗した worktree への再入を拒否します。git worktree の場合、チェックはその git メタデータを読み取ります。[`WorktreeCreate` フック](#non-git-version-control)が作成したものなど、git メタデータを持たない worktree はチェックに合格する場合があります。Claude Code が引き続き拒否するケースは、その回復方法とともに [Claude Code が worktree の使用を拒否する](#claude-code-refuses-to-use-a-worktree) に記載されています。メッセージとそれぞれからの回復方法については、[セッションが worktree の外で再開される](#the-session-resumes-outside-its-worktree) を参照してください。

起動する場所と再開の方法によって、Claude Code が再入する対象が変わります。

* **起動ディレクトリ**: メインのチェックアウトまたはリポジトリの別のディレクトリから `--resume` で再開します。Claude Code は、`.claude/worktrees/` の下に git で作成した worktree には、その内部から起動した場合でも再入します。その他の worktree の内部から起動した場合、Claude Code はそこからその worktree が安全であると確認できる場合にのみ再入します。独自のリポジトリである worktree、git メタデータを持たない worktree、または `git worktree add` で作成した worktree のサブディレクトリからの起動は拒否されるため、これらはメインのチェックアウトから起動してください。
* **`--continue`**: Claude Code は、起動したディレクトリの下に記録されている最新のセッションを選択します。
* **`--fork-session`**: フォークされたセッションは Claude を起動したディレクトリで開始され、Claude Code は元のセッションの worktree に手を加えません。
* **削除された worktree**: worktree ディレクトリが存在しなくなった場合、Claude Code は Claude を起動したディレクトリでセッションを再開します。worktree がなくなったことを通知し、セッションの worktree バインディングをクリアします。

> [!NOTE]
>
> v2.1.212 より前は、非対話的な再開は開始ディレクトリにとどまり、`ExitWorktree` は終了するアクティブな worktree セッションがないと報告していました。

### VS Code で worktree セッションを再開する

VS Code 拡張機能で worktree セッションを再開するには、[会話を再度開きます](https://code.claude.com/docs/ja/vs-code-guide.md#resume-past-conversations)。会話を再度開いたとき、または拡張機能が[ウィンドウの再読み込み後に会話を再度開いた](https://code.claude.com/docs/ja/vs-code-guide.md#continue-conversations-after-a-reload)とき、Claude Code が `.claude/worktrees/` の下に worktree を作成しており、その worktree がまだ存在する場合は、worktree 内で再開されます。worktree を新しい VS Code ウィンドウで開くには、チャットパネルの worktree バナーにある **Open** または **Open worktree** ボタンをクリックします。

### トランスクリプトの場所

Claude Code が git で作成した worktree に Claude が入るか出ると、トランスクリプトもそれに追従します。Claude Code は [`/cd`](https://code.claude.com/docs/ja/permissions#move-the-session-to-another-directory) と同じ方法で、セッションの新しい作業ディレクトリの下にセッションを記録するため、`/desktop` と `--resume` はそこでセッションを見つけます。終了すると同じ方法で元に戻ります。

## Claude Code が分離を強制する仕組み

セッションが worktree 内で分離されている間、Claude Code は以下のチェックで定義されるツール呼び出しをブロックします。セッションは、`--tmux` なしで `--worktree` を指定して開始した場合、または Claude が `EnterWorktree` でセッションを移動した場合に分離されます。

同じ強制は、Claude が分離されたセッションから起動するすべてのサブエージェントにも適用されます。これは、セッションがインタラクティブであっても、[バックグラウンド](https://code.claude.com/docs/ja/agent-view.md#how-file-edits-are-isolated)で開始されたものであっても適用されます。[独自の worktree で実行されるサブエージェント](#isolate-subagents-with-worktrees)にも同じチェックが適用されます。

Claude Code は次のチェックを適用します。

* **ファイル編集**: Claude Code は、メインチェックアウト内のパスを対象とする `Edit`、`Write`、または `NotebookEdit` をブロックします。メインチェックアウト内のファイルを変更するには、自分で編集するか、そこで対話型セッションを開始してください。
* **コマンドの作業ディレクトリ**: Claude Code は、作業ディレクトリがメインチェックアウトに解決される Bash、PowerShell、または Monitor コマンド、あるいは作業ディレクトリがメインチェックアウトの外にとどまることを検証できないコマンドをブロックします。
* **Git のリダイレクト**: Claude Code は、コマンドが git をメインチェックアウトにリダイレクトすることをコマンドのテキストから判断できる場合、その Bash または Monitor コマンドをブロックします。リダイレクトは、`git -C`、`--git-dir`、`GIT_DIR` または `GIT_WORK_TREE` 変数、あるいは git を実行する前のメインチェックアウトへの `cd` によって発生する可能性があります。

コマンドは、次のような方法で依然としてメインチェックアウトに到達できます。

* **git を使用しない場合**: `cp` やシェルのリダイレクトなどで、コマンドがそこにファイルを書き込む
* **git を使用するが、git がどこで実行されるかを Claude Code がテキストから判断できない場合**: たとえば、スクリプト内で実行される場合や、コマンドが実行時にパスを算出する場合

それらのコマンドには、引き続き[権限](https://code.claude.com/docs/ja/permissions.md)と[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)の設定が適用されます。

チェックは、Claude Code を起動したリポジトリに適用されます。リンクされた worktree のリンク元であるメインチェックアウトも対象になります。PowerShell コマンドについては、Claude Code は作業ディレクトリのチェックのみを適用します。

Claude は各拒否を、worktree の名前と続行方法を示すツールエラーとして受け取ります。拒否されたコマンドについては、[拒否メッセージの意味とその解消方法](https://code.claude.com/docs/ja/errors.md#command-blocked-by-the-worktree-isolation-checks) を参照してください。

## worktree でサブエージェントを分離する

サブエージェントは独自の worktree で実行できるため、並列編集が競合しません。Claude に「エージェントに worktree を使用する」と指示するか、[カスタムサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#supported-frontmatter-fields)のフロントマターに `isolation: worktree` を追加します。

`.claude/agents/` 内のこのサブエージェントは、このフィールドを設定しています。

```markdown theme={null}
---
name: refactorer
description: Applies mechanical refactors across many files
isolation: worktree
---

Apply the requested refactor across every affected file, then run the tests
and report the results.
```

[WorktreeCreate フック](https://code.claude.com/docs/ja/hooks.md#worktreecreate)がサブエージェントの worktree を作成した場合は、[WorktreeRemove](https://code.claude.com/docs/ja/hooks.md#worktreeremove) を参照してください。それ以外の場合、Claude Code はサブエージェントが完了したときに git で worktree を確認します。

* **変更されたファイル、追跡されていないファイル、または新しいコミットがある場合**: worktree は[定期スイープ](#clean-up-subagent-and-background-session-worktrees)の対象になるまで残ります。
* **`git status` がクリーンで、新しいコミットがない場合**: Claude Code は worktree をすぐに削除できます。

サブエージェントの worktree は `--worktree` と同じ[ベースブランチ](#choose-the-base-branch)を使用するため、`worktree.baseRef` が `"head"` に設定されていない限り、リポジトリのデフォルトブランチからブランチします。

独自の worktree で実行されるサブエージェントは、[起動時に読み込む](https://code.claude.com/docs/ja/sub-agents.md#what-loads-at-startup)指示ファイルを、その worktree からではなくメインの会話から取得します。その worktree が `.claude/worktrees/` 配下のデフォルトの場所にある場合、サブエージェントは worktree 内のファイルを読み取る際にも、worktree のルートにある `CLAUDE.md` ファイルや `.claude/rules/` ディレクトリを読み込みません。これらが worktree のブランチ上で異なっている場合でも同様です。

### サブエージェントとバックグラウンドセッションの worktree をクリーンアップする

Claude Code は定期的なスイープを実行し、Claude がサブエージェントと[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#how-file-edits-are-isolated)用に作成した worktree のうち、[`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) 設定より古くなったものを、[保持スイープのルール](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)に従って削除します。

`--worktree` セッションを[バックグラウンドに送る](https://code.claude.com/docs/ja/agent-view.md#send-the-session-to-the-background)と、その worktree はスイープで削除可能なバックグラウンドセッションの worktree になります。スイープは次のような場合に worktree をそのまま残します。

* worktree にまだ作業が含まれている: 変更されたファイルや追跡されていないファイル、またはプッシュされていないコミット。gitignore されたファイルはこれに含まれないため、必要なものは別の場所へコピーしておいてください。
* worktree 内のチェックアウトされたサブモジュールに変更されたファイルや追跡されていないファイルがある、または Claude Code が worktree のサブモジュールを検査できない。このチェックには Claude Code v2.1.274 以降が必要です。
* [worktree の作成をブロックする git 設定エラー](#git-lfs-content-is-missing-from-a-worktree-claude-code-created)のいずれかに該当する。
* `.claude/worktrees/` の外で `git worktree add` を使って worktree を自分で作成した。

#### worktree のロックと手動削除

Claude Code は、エージェント用に作成した worktree に `git worktree lock` をかけ、エージェントの最初の実行中、つまり[再開](https://code.claude.com/docs/ja/sub-agents.md#resume-subagents)される前に、同時実行のクリーンアップで削除されないようにします。Claude Code がバックグラウンドに送られたセッション用に作成した worktree にも、セッションの実行中は同じロックがかかるため、スイープはその worktree を保持し、`git worktree remove` は削除を拒否します。

スイープは、プロセスが終了したセッションのために Claude Code が設定したロックも解放するため、強制終了されたバックグラウンドセッションが worktree を永続的にロックしたままにすることはありません。スイープは、`git worktree lock` で自分で設定したロックを解放することはありません。

スイープが保持する worktree をクリーンアップするには、`git worktree remove` を実行し、worktree にコミットされていない変更または追跡されていないファイルがある場合は `--force` を追加します。worktree がロックされているために git が拒否した場合は、先にその worktree に対して `git worktree unlock` を実行してください。

## worktree の作成をカスタマイズする

Claude Code の worktree 作成のデフォルトは、ほとんどのセッションに対応しています。worktree を `.claude/worktrees/` の下に作成し、リポジトリのデフォルトブランチからブランチし、追跡されているファイルのみをチェックアウトします。このセクションのオプションでこれらのデフォルトを変更できます。

### ベースブランチを選択する

新しい worktree はリポジトリのデフォルトブランチからブランチします。代わりにローカルの `HEAD` からブランチするには、[設定](https://code.claude.com/docs/ja/settings-reference.md#worktree-baseref)で `worktree.baseRef` を設定します。この設定は 2 つの値を受け入れます。

* `"fresh"`（デフォルト）: リモート上のリポジトリのデフォルトブランチ（通常は `main`）からブランチするため、worktree はリモートと一致するクリーンなツリーから開始します。
* `"head"`: 現在のローカル `HEAD` からブランチするため、worktree はプッシュされていないコミットを保持します。worktree 内では、`"head"` はその worktree の `HEAD` に解決されます。

`worktree.baseRef` をブランチ名に設定することはできません。特定の既存ブランチから worktree を開始するには、[git で直接作成](#manage-worktrees-manually)してください。

`"fresh"` ベースの場合、Claude Code は `origin/HEAD` を最新の状態に保ちます。

* 過去 24 時間にリポジトリがフェッチされていない場合、デフォルトブランチを 5 秒を上限としてフェッチし、フェッチが失敗した場合はローカルにキャッシュされたリファレンスを使用します。
* このフェッチはターミナルでの入力を待機しません。git または ssh がパスワード、鍵のパスフレーズ、または新しい SSH ホストの確認を求める場合も、失敗として扱われます。
* リモートが設定されていない場合、または `origin/HEAD` がローカルにキャッシュされておらずフェッチできない場合、worktree は現在のローカル `HEAD` にフォールバックします。

この例では、新しい worktree がローカルの `HEAD` からブランチするように設定します。

```json theme={null}
{
  "worktree": {
    "baseRef": "head"
  }
}
```

### プルリクエストからブランチする

特定のプルリクエストまたはマージリクエストからブランチするには、`#` を前に付けた番号、GitHub プルリクエスト URL、または `https://gitlab.com/group/repo/-/merge_requests/123` などの GitLab マージリクエスト URL を `--worktree` に渡します。Claude Code はその変更の head コミットを `origin` からフェッチし、`.claude/worktrees/pr-<number>` に worktree を作成します。シェルが `#` をコメントの開始として扱わないように、引数を引用符で囲んでください。

```bash theme={null}
claude --worktree "#1234"
```

Claude Code は渡された URL 内のホストとリポジトリを無視し、`origin` のホストに応じてフェッチパスを選択します。

* **github.com**: `pull/<number>/head` をフェッチします
* **gitlab.com**: `merge-requests/<number>/head` をフェッチします
* **GitHub Enterprise、セルフマネージド GitLab、またはその他のホスト**: プルリクエスト URL には `pull/` を、マージリクエスト URL には `merge-requests/` を使用し、`#` 番号の場合は存在する方を使用します。両方が異なるコミットで存在する場合は、`Cannot use PR/MR #<number>` メッセージに従ってください。

このフェッチはターミナルでの入力を待機しません。git または ssh がパスワード、鍵のパスフレーズ、または新しい SSH ホストの確認を求める場合、フェッチは代わりに失敗し、Claude Code は `Error creating worktree: Failed to fetch PR/MR #<number>` メッセージを表示して終了します。`ssh-agent` が保持している鍵は引き続き使用できるため、開始する前に鍵を `ssh-agent` に読み込み、`git fetch` を一度手動で実行して新しいホストを記録してください。

### gitignore されたファイルを worktree にコピーする

worktree は新しいチェックアウトなので、メインリポジトリの `.env` や `.env.local` などの追跡されていないファイルは存在しません。Claude が worktree を作成するときに自動的にコピーするには、プロジェクトルートに `.worktreeinclude` ファイルを追加します。

このファイルは `.gitignore` 構文を使用します。パターンに一致し、かつ gitignore されているファイルのみがコピーされるため、追跡されているファイルは決して複製されません。

`**/` で始まるパターンを記述し、対象のファイルがディレクトリ全体として gitignore されているディレクトリ内にある場合、Claude Code は、そのディレクトリ自体がパターンに一致する場合、または `**/` の後の最初の名前がディレクトリのパスに含まれる名前のいずれかである場合にのみ、それらをコピーします。たとえば `**/.claude/skills/*.md` と記述した場合、その最初の名前は `.claude` なので、Claude Code は無視された `.claude/` ディレクトリから一致するファイルをコピーします。`**/` パターンが届かない無視されたディレクトリからファイルをコピーするには、代わりにパターン内でディレクトリ名を指定します。`**/config.json` ではなく `vendor/**/config.json` と記述してください。v2.1.239 より前は、Claude Code は `**/` パターンについて、ディレクトリ自体がパターンに一致する場合にのみ、全体が無視されたディレクトリからファイルをコピーしていました。

この `.worktreeinclude` は 2 つの env ファイルと 1 つのシークレット設定を各新しい worktree にコピーします。

```text .worktreeinclude theme={null}
.env
.env.local
config/secrets.json
```

これは Claude Code が git で作成するすべての worktree に適用されます。対象は、`--worktree` の worktree、[サブエージェントの worktree](#isolate-subagents-with-worktrees)、および[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md#work-in-parallel-with-sessions)の並列セッションです。[`WorktreeCreate` フック](#non-git-version-control)を使用する場合は、フックスクリプト内でファイルをコピーしてください。

### worktree 名を再利用する

`--worktree` に渡した名前の worktree が既に存在する場合、Claude Code は新しい worktree を作成する代わりにその worktree を開きます。Claude Code が `belongs to a different repository` または `is a leftover worktree` を含むエラーで停止した場合は、[worktree ディレクトリが `belongs to a different repository` となる](#belongs-to-a-different-repository)を参照してください。

> [!WARNING]
>
> `git worktree remove` で worktree を削除し、後でその名前を再利用すると、Claude Code はマージされていないコミットを確認せずに `worktree-<name>` ブランチを上書きします。先にそれらのコミットをプッシュまたはマージしてください。既にコミットを失っている場合は、`git fsck --no-reflogs` でそれらを探すよう Claude に依頼してください。

Claude Code は既存の worktree を以前の先端コミットのまま再度開くか、リポジトリのデフォルトブランチにリセットします。そのリセットには、デフォルトの `"fresh"` [ベース](#choose-the-base-branch)であることに加え、以下のすべての条件が必要です。

* [サンドボックス](https://code.claude.com/docs/ja/sandboxing.md#filesystem-isolation)がセッション内のファイル書き込みを制限しておらず、worktree とメインチェックアウトのどちらの `.claude` 設定ファイルもサンドボックスを有効にしていない。
* worktree に、git が報告するコミットされていない変更や追跡されていないファイルがない。gitignore されたファイルは対象外です。
* Claude Code が作成したブランチ上にまだある。
* 独自のコミットがない、またはその作業がマージされている。つまり、リモートブランチが削除され、マージ以外のコミットが既にデフォルトブランチ上にある。

Claude Code は、worktree の状態を検証できない場合や、名前がプルリクエストまたはマージリクエストの参照である場合など、その他のケースでもリセットをスキップします。

`"fresh"` ベースでサンドボックスを使用する場合は、`git fetch origin` を実行してから、`--worktree` に新しい名前を渡して最新のデフォルトブランチから開始してください。

### フックで worktree の作成を置き換える

[`WorktreeCreate` フック](https://code.claude.com/docs/ja/hooks#worktreecreate)を設定すると、`.claude/worktrees/` 以外の場所に worktree を配置することも含め、デフォルトの `git worktree` ロジックを完全に置き換えることができます。完全な例については、[非 git バージョン管理](#non-git-version-control) を参照してください。

## worktree がメインチェックアウトと共有するもの

worktree は独自のファイルとブランチを持ちますが、以下をメインチェックアウトと共有します。

* **リポジトリの `.git` ディレクトリ**: worktree 内の git コマンドは、メインリポジトリの共有 `.git` ディレクトリに書き込みます。[サンドボックス](https://code.claude.com/docs/ja/sandbox-reference.md#filesystem-isolation)が有効な場合、`git commit` などのコマンドは worktree のルートで実行されるセッションで動作します。`--worktree` はこのルートでセッションを開始します。デフォルトでは、[worktree のサブディレクトリで `claude` を実行すると、これらのコマンドは `index.lock` エラーで失敗します](https://code.claude.com/docs/ja/sandbox-troubleshooting#git-index-lock)。
* **プラグイン**: CLI セッションでは、メインチェックアウトから[プロジェクトスコープ](https://code.claude.com/docs/ja/plugins/loading.md#find-where-a-plugin-is-enabled)でインストールされたプラグインは、worktree の `.claude/settings.json` ファイルでそれらが有効になっている場合、同じリポジトリの worktree でも読み込まれます。
* **権限の承認**: worktree セッションで Bash コマンドに対して「Yes, and don't ask again」を選択すると、そのルールはメインのチェックアウトの `.claude/settings.local.json` に保存されます。このルールはメインのチェックアウトとリポジトリの他のすべての worktree に適用され、worktree を削除した後も残ります。

  Windows や、Claude Code が[リポジトリルートを使用しない](https://code.claude.com/docs/ja/settings.md#where-claude-code-looks-for-each-file)その他のケースでは、ルールはその worktree に残ります。[承認が保存される場所](https://code.claude.com/docs/ja/permissions.md#permission-system)を参照してください。
* **追跡されていないスキル、エージェント、コマンド**: worktree のチェックアウトのルートに `.claude/skills` ディレクトリがない場合（たとえば `.claude/skills` が gitignore されている場合）、Claude Code は worktree セッションでメインチェックアウトの[プロジェクトスキル](https://code.claude.com/docs/ja/skills.md#where-skills-live)を読み込みます。独自の `.claude/skills` ディレクトリを持つ worktree では、そのコピーのみが読み込まれます。

  同じ読み取りの引き継ぎは `.claude/agents` と `.claude/commands` にも適用されます。スキルについては、この引き継ぎには Claude Code v2.1.277 以降が必要です。

これらはすべて、worktree を `--worktree` で作成した場合も、`git worktree add` で作成した場合も適用されます。

### デスクトップアプリからの worktree セッション

[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md#run-a-session-in-its-own-worktree)から開始した worktree セッションでは、Claude Code はメインチェックアウトと worktree の両方を使用します。

* **メインチェックアウトのルート**: Claude Code は、設定、フック、スキル、エージェント、コマンド、[`.mcp.json`](https://code.claude.com/docs/ja/mcp#project-scope) サーバーなどのプロジェクト設定をこのフォルダから読み込みます。フックのコマンドはこのフォルダで実行され、`${CLAUDE_PROJECT_DIR}` はこのフォルダを指します。[MCP サーバーが起動する場所](https://code.claude.com/docs/ja/desktop.md#where-mcp-servers-start-in-a-worktree-session)を参照してください。
* **worktree**: `CLAUDE.md` ファイルと `.claude/rules/` は引き続きこのフォルダから読み込まれます。Claude が作業しているファイルにアクセスするには、フックの [`cwd` 入力フィールド](https://code.claude.com/docs/ja/hooks#common-input-fields)から worktree のパスを読み取ってください。

これらのセッションの中には、リポジトリのサブフォルダで開いた SSH セッションのように、代わりに worktree でプロジェクト設定を読み込み、フックのコマンドを実行するものもあります。その場合、`${CLAUDE_PROJECT_DIR}` は worktree を指します。

## worktree を手動で管理する

特定の既存ブランチをチェックアウトする必要がある場合や、worktree をリポジトリの外に配置する必要がある場合は、Git を直接使用して worktree を作成します。

新しいブランチに worktree を作成します。

```bash theme={null}
git worktree add ../project-feature-a -b feature-a
```

既存のブランチから worktree を作成します。`fix-issue-456` は、リポジトリに既に存在するブランチに置き換えてください。

```bash theme={null}
git worktree add ../project-bugfix fix-issue-456
```

worktree で Claude を開始します。

```bash theme={null}
cd ../project-feature-a
claude
```

worktree を一覧表示します。

```bash theme={null}
git worktree list
```

完了したら削除します。

```bash theme={null}
git worktree remove ../project-feature-a
```

完全なコマンドリファレンスについては、[Git worktree ドキュメント](https://git-scm.com/docs/git-worktree) を参照してください。

## 非 git バージョン管理

worktree の分離はデフォルトで git を使用します。SVN、Perforce、Mercurial、またはその他のシステムの場合、[`WorktreeCreate` および `WorktreeRemove` フック](https://code.claude.com/docs/ja/hooks#worktreecreate) を設定して、カスタム作成およびクリーンアップロジックを提供します。フックはデフォルトの git 動作を置き換えるため、`--worktree` を使用する場合、[`.worktreeinclude`](#copy-gitignored-files-into-worktrees) は処理されません。フックスクリプト内でローカル設定ファイルをコピーしてください。

この `WorktreeCreate` フックは、`jq` を使用して stdin の JSON から worktree 名を読み取り、新しい SVN 作業コピーをチェックアウトし、ディレクトリパスを出力して Claude Code がセッションの作業ディレクトリとして使用できるようにします。設定を [`settings.json`](https://code.claude.com/docs/ja/settings#where-settings-live) に追加します。

```json theme={null}
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'NAME=$(jq -r .name); DIR=\"$HOME/.claude/worktrees/$NAME\"; svn checkout https://svn.example.com/repo/trunk \"$DIR\" >&2 && echo \"$DIR\"'"
          }
        ]
      }
    ]
  }
}
```

セッションが終了するときにクリーンアップするために `WorktreeRemove` フックとペアにします。入力スキーマについては、[フックリファレンス](https://code.claude.com/docs/ja/hooks.md#worktreeremove) を参照してください。

`WorktreeCreate` フックを使用すると、git リポジトリの外で [`/batch`](https://code.claude.com/docs/ja/commands#all-commands) を実行することもできます。その場合、各 `/batch` サブエージェントはプロジェクトのバージョン管理コマンドで変更を公開し、プルリクエストを開けない場合は、代わりに公開した内容を報告します。git リポジトリの外で `/batch` を実行するには、Claude Code v2.1.281 以降が必要です。

## トラブルシューティング

Claude Code は、worktree を作成するとき、起動時に worktree に入るとき、または再開したセッションを worktree に戻すときに、以下のエラーを報告します。

### Claude Code が起動時に worktree に入れない

Claude Code が起動時に worktree ディレクトリに入ることができない場合、パスを示すエラーを出力し、コード 1 で終了します。これは、[`WorktreeCreate` フック](https://code.claude.com/docs/ja/hooks#worktreecreate)が作成したディレクトリ以外のものを出力した場合や、セットアップ後にディレクトリが削除された場合に発生する可能性があります。

### シンボリックリンクされたパスで worktree の作成が失敗する

`.claude`、`.claude/worktrees`、または worktree ディレクトリ自体がシンボリックリンクである場合、Claude Code は worktree の作成を拒否し、エラーにはシンボリックリンクのパスが示されます。シンボリックリンクを削除して再試行してください。v2.1.212 より前は、リポジトリにこれらのパスのいずれかにコミットされたシンボリックリンクが既に含まれていた場合、worktree の作成はそれをたどり、リポジトリの外にファイルを作成する可能性がありました。

### Claude Code が作成した worktree に置き換えられたオブジェクトの元の内容が含まれる

リポジトリで [`git replace`](https://git-scm.com/docs/git-replace) を使用している場合、Claude Code が作成する worktree 内のファイルには、`refs/replace/` エントリが指定する置き換え後の内容ではなく、元のオブジェクトの内容が保持されます。Claude Code は、worktree のファイルをチェックアウトする git コマンドを `GIT_NO_REPLACE_OBJECTS=1` を付けて実行し、その変数に対してエクスポートした値はすべて無視します。

置き換え後の内容を取得するには、`git worktree add` で[自分で worktree を作成](#manage-worktrees-manually)し、その中で Claude Code を起動してください。

### Claude Code が作成した worktree で Git LFS ファイルがポインターファイルになる

`git lfs install --local` で [Git LFS](https://git-lfs.com) をセットアップした場合、Claude Code が作成する worktree には実際のファイルではなく LFS ポインターファイルが含まれます。`--local` フラグは、LFS フィルターをグローバル git 設定ではなく、リポジトリ独自の `.git/config` に書き込みます。通常の `git lfs install` はグローバル設定に書き込むため、影響を受けません。リポジトリ独自の設定で定義されているその他の[フィルタードライバー](https://git-scm.com/docs/gitattributes)にも同じことが当てはまります。

Claude Code は、worktree を作成する際にリポジトリ独自のフィルタードライバーをスキップします。フィルタードライバーはシェルコマンドであり、Claude を含め、リポジトリに書き込めるものなら何でもそこに配置できた可能性があるためです。v2.1.247 より前は、Claude Code は worktree の作成中にこれらのドライバーを実行していました。

実際のファイルを取得するには、worktree 内で `git lfs pull` を実行します。

worktree の作成は以下のエラーで失敗することがあり、それぞれに固有の修正方法があります。

* **`Could not read the repository git config to neutralize filter drivers`**: Claude Code がリポジトリの `.git/config` を読み取れませんでした（たとえばそのファイルの権限が原因）。それを修正して再試行してください。
* **`The repository git config defines a filter driver whose name cannot be neutralized (contains "=" or a newline)`**: `.git/config` 内のそのフィルタードライバーの名前を変更するか削除して、再試行してください。
* **`The repository git config has a conditional include (includeIf)`**: `.git/config` 内の `includeIf` が取り込む設定をそのファイルに直接移動し、`includeIf` を削除して再試行してください。グローバル git 設定内の `includeIf` はこれをトリガーしません。
* **`Git was not run: the repository's own git config sets <key>`**: メッセージには、`lfs.customtransfer.<name>.path` や `lfs.standalonetransferagent` など、Git LFS に実行するプログラムを指定するキーが示されます。その設定が自分のものであれば、グローバル git 設定に移動します。心当たりがない場合は、信頼していないツールやチェックアウトが書き込んだ可能性があるため、リポジトリの git 設定から削除してください。リポジトリの設定からキーがなくなったら再試行してください。

### パーシャルクローンで worktree の作成が失敗する

`This repository is a partial clone` を含むエラーは、worktree の開始コミットに必要なすべての git オブジェクトを Claude Code が取得できなかったことを意味します。メッセージ内の `try again` で終わる文に示された手順を実行してください。その後、その手順を実行したシェルから再試行します。`claude --worktree` を実行するか、そこで `claude` を起動して再度依頼してください。

### `Can only use --worktree in a git repository`

このエラーは、git チェックアウトではないディレクトリで `--worktree` を渡し、かつ [`WorktreeCreate` フック](#non-git-version-control)が有効になっていないことを意味します。

* バージョン管理を使用していないフォルダーでは、そこで `git init` を実行し、最初のコミットを作成してから再試行してください。
* 別のバージョン管理システムのチェックアウトでは、メッセージが提案するフックをセットアップしてください。
* ディレクトリで直接作業するには、`--worktree` を付けずに Claude を起動してください。

### worktree ディレクトリが `belongs to a different repository` と表示される

エラー `belongs to a different repository` と `is a leftover worktree` はどちらも、渡した worktree 名に対応するディレクトリを git が別の場所に結び付けていることを意味します。これは、プロジェクトをコピーまたは移動した後に発生する可能性があります。

別の worktree 名を渡してください。ディレクトリに残すべき作業がなく、プロジェクトをコピーも移動もしていない場合は、そのディレクトリを削除して同じ名前で再試行できます。コピーまたは移動の後では、同じ名前で再試行すると `is already checked out` エラーで失敗することがあります。

### Claude Code が worktree の使用を拒否する

`Refusing to use <path> as an isolation worktree` で始まるエラーは、Claude Code がディレクトリをセッションまたはサブエージェントの分離されたチェックアウトとして採用する前にそのディレクトリの git ID を確認し、拒否したことを意味します。このチェックは、Claude Code が worktree を作成する場合、既存の worktree に入る場合、以前の実行の worktree を再利用する場合のいずれでも実行されます。

ほとんどの場合、メッセージの残りの部分には、ディレクトリの git メタデータがメインチェックアウトに解決されることが示されています。たとえば、その `.git` ファイルがメインリポジトリ自体の `.git` ディレクトリを指している場合や、`core.worktree` リダイレクトによって git がその作業ツリーをメインチェックアウトに解決する場合です。そのようなディレクトリからは、`git reset --hard` などの通常の git コマンドが worktree ではなくメインチェックアウトに作用してしまいます。Claude Code は、ディレクトリに読み取れない `.git` エントリがある場合も、worktree が安全であると想定せずに拒否します。

[`WorktreeCreate` フック](#non-git-version-control)が作成するディレクトリなど、git メタデータをまったく持たないディレクトリは、それを含む git リポジトリがない場合にのみチェックに合格します。フックがリポジトリ内にディレクトリを作成すると、git はそれをそのリポジトリのチェックアウトに解決し、Claude Code は `git resolves its working tree to` メッセージで拒否するため、フックはディレクトリをリポジトリの外に作成するようにしてください。

拒否されたディレクトリには作業が含まれている可能性があるため、Claude Code はそのまま残します。メッセージが `Refusing to use <path>` に続くものであっても、[再開メッセージ](#the-session-resumes-outside-its-worktree)に表示されるものであっても、メッセージと回復方法を照らし合わせてください。一部の末尾は再開メッセージにのみ表示されます。

* **`launch from the parent checkout` または `Run the resume from the project checkout` と表示される**: worktree 内から Claude Code を起動しました。代わりにメインチェックアウトから起動してください。worktree を再作成する必要はありません。
* **`it cannot be resumed or re-entered` と表示される**: このセッションには、起動した場所からその worktree を安全と確認できるものがありません。worktree を再作成してください。ディレクトリとその作業は手動回復のためにディスク上に残ります。worktree に親チェックアウトがある場合は、そこから再開することもできます。
* **`it contains the protected checkout` と表示される**: 拒否されたディレクトリは、ホームディレクトリなど、メインチェックアウトの親です。削除しないでください。`WorktreeCreate` フックが返すパスや `EnterWorktree` のターゲットなど、worktree のパスを変更して、worktree がチェックアウトを含まないようにしてください。
* **`the protected checkout <path> has a .git entry that could not be examined` または `has git metadata that could not be resolved` と表示される**: 問題は worktree ではなくメインチェックアウトの git メタデータにあります。worktree を削除しないでください。また、メッセージ末尾の worktree を再作成するようにというアドバイスは、これら 2 つの末尾には当てはまらないため無視してください。メインチェックアウトを修復し（たとえば `.git` に対する権限の問題や git の `dubious ownership` による拒否）、再試行してください。

  v2.1.302 より前は、git 2.56 以降を使用している場合、`the protected checkout` の後の `<path>` に孤立した `.git` ファイルがあるときにも、`could not be resolved` という末尾が表示されていました。ここでいう孤立とは、そのファイルの `gitdir:` 行にあるパスが有効な git リポジトリにつながらないことを意味します。回復するには、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)して再試行してください。その `gitdir:` パスがもう存在しない場合は、`.git` ファイルを削除して再試行することもできます。
* **`its recorded path` と表示される**: そのパスにあるフォルダーを開けない場合は、そのフォルダーへのアクセスを回復してください。それ以外の場合は、ローカルパスに worktree を再作成してください。Claude Code はネットワークパスにある worktree へ再開することはありません。
* **その他の末尾**: メッセージには、`core.worktree` リダイレクトの削除や worktree の再作成など、問題とその修正方法が示されています。それに従ってください。git ID を検証できなかったというメッセージが表示されたディレクトリを削除する前に、worktree のパス内のシンボリックリンクや git 自体の実行失敗など、示された原因に先に対処してください。ディレクトリが正常である可能性があるためです。再作成する場合は、先に古いディレクトリから必要な変更を回収してください。古いディレクトリはディスク上に残ります。

### セッションが worktree の外で再開される

セッションを対話的に再開し、Claude Code がそれを worktree に戻せない場合、Claude Code は以下のいずれかのメッセージでその旨を伝えます。Claude Code が worktree バインディングをクリアすると、そのクリアをセッションのトランスクリプトに記録します。[トランスクリプトの書き込みを抑制](https://code.claude.com/docs/ja/sessions.md#where-transcripts-are-stored)している場合、メッセージは代わりに、バインディングをクリアできなかったこと、および Claude Code が後の再開時に worktree を再確認することを示します。

| メッセージの先頭 | 発生したことと対処方法 |
| :- | :- |
| `Your worktree <path> no longer exists` | worktree ディレクトリが削除されました。セッションは分離なしで現在のディレクトリで続行され、Claude Code は worktree バインディングをクリアします。対処は不要です。 |
| `Could not verify your worktree <path> this time` | Claude Code は、通常は一時的な理由で worktree を検証できませんでした。バインディングは保持され、セッションは分離なしで現在のディレクトリで続行されます。再試行するには再度再開してください。繰り返し発生する場合は、新しいセッションで worktree に入り、拒否メッセージを [Claude Code が worktree の使用を拒否する](#claude-code-refuses-to-use-a-worktree) と照らし合わせてください。このメッセージは、worktree ではなくメインチェックアウトのメタデータを示している場合があります。 |
| `Did not re-enter your worktree <path>` | Claude Code は worktree バインディングを安全でないとして拒否しました。バインディングをクリアし、セッションは分離なしで続行されます。メッセージには具体的な拒否理由が含まれています。一部の拒否では再作成、その他の拒否ではパスの変更が修正方法となるため、[Claude Code が worktree の使用を拒否する](#claude-code-refuses-to-use-a-worktree) と照らし合わせてください。 |
| `Could not re-enter your worktree <path>` | 起動した場所から Claude Code が worktree を安全と確認できませんでした。最も一般的な原因は worktree 内から起動したことです。バインディングは保持されます。メッセージの残りの部分に修正方法が示されているので、[Claude Code が worktree の使用を拒否する](#claude-code-refuses-to-use-a-worktree) と照らし合わせてください。 |

[非対話的な `-p` 実行](https://code.claude.com/docs/ja/headless)および [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/sessions.md) では、Claude Code が stderr に `Notice:` メッセージを出力した場合、セッションは分離なしで続行されます。`Error:` メッセージを出力した場合は、再開を拒否して停止します。

`--output-format stream-json` を使用すると、拒否は stdout にもサブタイプ `error_during_execution` の `result` メッセージとして届き、その `errors` 配列に同じテキストが含まれるため、Agent SDK アプリケーションはゼロ以外の終了コードだけでなく理由も受け取れます。v2.1.260 より前は、worktree の再開拒否で `result` メッセージは生成されませんでした。

メッセージは、表にある対話的なメッセージとは異なる形式になります。

* 表で `Did not re-enter` として示される拒否の場合は `Error: cannot resume into worktree <path>: ...This session was not started.`。Claude Code は終了前に worktree バインディングをクリアし、エラーにもそのことが示されます。次に会話を再開すると、セッションは worktree 分離なしで現在のディレクトリで続行されます。v2.1.260 より前は、Claude Code はクリアされたバインディングを書き込まなかったため、同じ再開を再試行するたびに同じエラーで失敗していました。

  [トランスクリプトの書き込みを抑制](https://code.claude.com/docs/ja/sessions.md#where-transcripts-are-stored)している場合、クリアを保存できません。その場合、エラーには同じコマンドが再び拒否されることが示され、worktree なしで続行する方法として `--fork-session` と新しい会話の開始が挙げられます。
* `Could not verify` の場合は `Error: could not verify worktree <path> for this resume, so the resume was aborted...`
* `Could not re-enter` の場合は `Error: ...The worktree binding is kept.`
* worktree が削除された場合は `Notice: the worktree <path> for this session no longer exists...` または `was partly removed...`。Claude Code はこれを出力し、対話的な再開と同様にセッションを続行します

各エラーに埋め込まれた拒否の末尾は対話的な通知と共通であるため、引き続き [Claude Code が worktree の使用を拒否する](#claude-code-refuses-to-use-a-worktree) の該当項目と照らし合わせることができます。

stream-json の結果では、[`startup_failure_reason`](https://code.claude.com/docs/ja/agent-sdk/typescript#startup_failure_reason) は、`could not verify worktree` エラーの場合は `worktree_unverified`、`cannot resume into worktree` および `The worktree binding is kept` エラーの場合は `worktree_resume_refused` になります。アプリケーションはエラーテキストを照合する代わりに、これに基づいて分岐できます。v2.1.274 より前は、結果に `startup_failure_reason` フィールドは含まれていませんでした。

## 関連項目

worktree はファイルの分離を処理します。以下の関連ページでは、これらの分離されたチェックアウトに作業を委任する方法、チェックアウト間で調査結果を受け渡す方法、および作成したセッション間を切り替える方法について説明しています。

* [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md): セッション内の分離されたエージェントに作業を委任する
* [セッション間メッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md): worktree 内のセッション同士で調査結果を受け渡せるようにする
* [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md): 複数の Claude セッションを自動的に調整する
* [セッションを管理する](https://code.claude.com/docs/ja/sessions.md): 会話に名前を付け、再開し、切り替える
* [デスクトップセッションを専用の worktree で実行する](https://code.claude.com/docs/ja/desktop.md#run-a-session-in-its-own-worktree): デスクトップアプリの worktree でサポートされるセッション
