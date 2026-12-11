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

# トラブルシューティング

> Claude Code の高い CPU またはメモリ使用量、ハング、auto-compact スラッシング、検索の問題を修正し、その他の問題に対応する適切なページを見つけます。

このページでは、Claude Code が実行中のパフォーマンス、安定性、検索の問題について説明します。

次の表は、その他の問題をどのページで扱っているかを示しています：

| 症状 | 移動先 |
| :- | :- |
| `command not found`、インストール失敗、PATH の問題、`EACCES`、TLS エラー | [インストールとログインのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md) |
| 更新またはインストールダウンロードが `The connection dropped while downloading the update` または `aborted` で失敗する | [インストールとログインのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md#the-connection-dropped-while-downloading-the-update) |
| 更新またはインストールが `Release verification failed for Claude Code` で失敗する | [インストールとログインのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md#release-verification-failed) |
| セッションのフッターに `Auto-update failed · Run claude doctor` が赤色で表示される | [インストールとログインのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md#auto-update-failed) |
| ログインループ、OAuth エラー、`403 Forbidden`、「organization disabled」、Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry 認証情報 | [インストールとログインのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md#login-and-authentication) |
| 設定が適用されない、hooks が実行されない、MCP サーバーがロードされない | [設定をデバッグする](https://code.claude.com/docs/ja/debug-your-config.md) |
| セッションが auto モードで開始された、または Claude がファイルを編集してコマンドを実行する（確認なし） | [セッションが開始するモード](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in) |
| Claude Code または Agent SDK を更新した後、`--permission-mode`、`permissionMode`、`permission_mode` のいずれも渡していない `claude -p` または SDK の実行でツール呼び出しが拒否される | [`claude -p` と Agent SDK の実行でツール呼び出しが拒否される](https://code.claude.com/docs/ja/permission-modes#which-mode-a-non-interactive-run-starts-in) |
| `API Error: 5xx`、`529 Overloaded`、`429`、リクエスト検証エラー | [エラーリファレンス](https://code.claude.com/docs/ja/errors.md) |
| `model not found` または `you may not have access to it` | [エラーリファレンス](https://code.claude.com/docs/ja/errors.md#theres-an-issue-with-the-selected-model) |
| Claude が実行するコマンドが `Disk full:`、`Disk quota used up:`、`Nearly out of inodes:`、`The command was not started:`、`Your disk quota is full`、`is full (ENOSPC)`、または `Command output was lost` で失敗する | [エラーリファレンス](https://code.claude.com/docs/ja/errors.md#disk-quota-or-temp-filesystem-is-full) |
| VS Code 拡張機能が接続されていない、または Claude を検出していない | [VS Code 統合](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#fix-common-issues) |
| VS Code または SDK アプリで `Claude Code process exited with code 1` | [エラーリファレンス](https://code.claude.com/docs/ja/errors.md#claude-code-process-exited-with-code-n) |
| JetBrains プラグインまたは IDE が検出されない | [JetBrains 統合](https://code.claude.com/docs/ja/jetbrains.md#troubleshooting) |
| CPU またはメモリ使用量が多い、応答が遅い、ハング、検索がファイルを見つけられない | [パフォーマンスと安定性](#performance-and-stability)（下記） |

どれが当てはまるかわからない場合は、Claude Code 内で `/doctor` を実行して、インストール、設定、拡張機能、コンテキスト使用量の自動チェックを実行してください。確認後に適用できる修正を提案します。`claude` がまったく起動しない場合は、代わりにシェルから `claude doctor` を実行してください。MCP サーバーのステータスを確認するには `/mcp` を実行してください。

## パフォーマンスと安定性

これらのセクションでは、リソース使用量、応答性、検索動作に関連する問題について説明します。

### CPU またはメモリ使用量が多い

Claude Code はほとんどの開発環境で動作するように設計されていますが、大規模なコードベースを処理する場合、かなりのリソースを消費する可能性があります。パフォーマンスの問題が発生している場合：

1. `/compact` を定期的に使用してコンテキストサイズを削減します。`Not enough messages to compact.` が返される場合、カンバセーションのターン数が少なすぎて要約できません。これは、単一の大規模なペーストがコンテキストを満杯にした場合でも、コンテキストが満杯でも発生する可能性があります
2. 主要なタスク間で Claude Code を閉じて再起動します
3. 大規模なビルドディレクトリを `.gitignore` ファイルに追加することを検討してください
4. [`claude --safe-mode`](https://code.claude.com/docs/ja/cli-reference#cli-flags) で再起動して、プラグイン、MCP サーバー、またはフックが原因かどうかを確認します。使用量が低下した場合は、[設定をデバッグする](https://code.claude.com/docs/ja/debug-your-config.md#test-against-a-clean-configuration)を参照して、どれが原因かを特定します

セッションのヒープメモリが 2.5GB を超える場合、重大なメモリ使用量警告が表示されます。メモリを解放するには、Claude Code を再起動して [`claude --continue`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を実行し、新しいプロセスでカンバセーションを再開します。

[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)の外では、`/compact` を実行するとメモリも解放されます。メモリ使用量が 2.5GB を下回ると、警告は消えます。

これらのステップ後もメモリ使用量が高いままの場合は、`/heapdump` を実行して 2 つのファイルを `~/Desktop` に書き込みます。`<session-id>.heapsnapshot` という名前の JavaScript ヒープスナップショットと、`<session-id>-diagnostics.json` という名前のメモリ分析です。Claude Code は[コマンドメニューからコマンドを非表示にします](https://code.claude.com/docs/ja/commands.md#how-the-command-menu-matches-what-you-type)。完全に入力してください。Linux でデスクトップフォルダがない場合、ファイルはホームディレクトリに書き込まれます。

> [!WARNING]
>
> `.heapsnapshot` ファイルには、プロセス内のすべての文字列が含まれています。これには、完全なカンバセーションと認証情報が含まれます。公開の issue に添付したり、共有したりしないでください。

コマンドはカンバセーションに要約も出力します。プロセスの合計メモリ、JS ヒープ内のメモリ量、ヒープ外のメモリ量を表示します。また、高いメモリ増加率や異常に多くのオープンハンドルなど、検出されたリーク指標も表示します。要約は、ほとんどのメモリが JS ヒープ（スナップショットがキャプチャする）にあるか、ネイティブメモリ（キャプチャしない）にあるかを示します。

出力に対して次の 2 つのいずれかを実行します：

* **報告する**：[GitHub issue](https://github.com/anthropics/claude-code/issues) を開き、`-diagnostics.json` ファイルのみを添付します。このファイルには、出力された要約の背後にある統計が含まれており、カンバセーション内容や認証情報は含まれていません
* **自分で調査する**：要約がほとんどのメモリが JS ヒープにあると示している場合、Chrome DevTools の Memory → Load で `.heapsnapshot` ファイルを開き、保持されたサイズでソートして、メモリを保持しているものを確認します

要約がほとんどのメモリがネイティブにあると示している場合、スナップショットはそれを表示できません。代わりに、要約のリーク指標をレポートに含めてください。

### ターミナルで大きなテーブルが切り取られる

200 行以上の Markdown テーブルは、最初の 200 行とそれに続く `… N more rows not shown` 行をレンダリングします。表示のみが制限されます。完全なテーブルはカンバセーションに残り、[`/copy`](https://code.claude.com/docs/ja/commands) はすべての行をコピーします。ターミナルで読むには大きすぎるテーブルの場合は、Claude にファイルに書き込むよう依頼してください。v2.1.208 より前では、Claude Code はすべての行をレンダリングしていたため、非常に大きなテーブルを含むセッションを再開すると、再レンダリング中にスタールする可能性がありました。

### 自動コンパクションがスラッシングエラーで停止する

`Autocompact is thrashing: the context refilled to the limit...` が表示される場合、自動コンパクションは成功しましたが、ファイルまたはツール出力がコンテキストウィンドウを数回連続で満杯に戻しました。Claude Code は進捗を遂行していないループで API 呼び出しを無駄にするのを避けるために再試行を停止します。

回復するには：

1. Claude に、ファイル全体ではなく、特定の行範囲または関数など、より小さなチャンクで大きなファイルを読むよう依頼します
2. `/compact` を実行して、大きな出力を削除するフォーカスを使用します（例：`/compact keep only the plan and the diff`）
3. 大規模ファイルの作業を [subagent](https://code.claude.com/docs/ja/sub-agents.md) に移動して、別のコンテキストウィンドウで実行されるようにします
4. Claude Code のプロンプトで `/autocompact` を実行します。`auto (400k tokens)` と表示される場合は、`/autocompact 1M` を実行して[自動圧縮ウィンドウを 1M に引き上げ](https://code.claude.com/docs/ja/model-config.md#compaction-near-400k-on-a-1m-model)、プロンプトを再送信します
5. 以前の会話がもう必要ない場合は `/clear` を実行します

`/clear` の後にエラーが再発する場合は、[`/context`](https://code.claude.com/docs/ja/debug-your-config) を実行し、`Messages` 行とその上の行を比較します：

* **`Messages` が最大の行である場合**：新しい会話内のファイルまたはツール出力がウィンドウを再び満杯にしているため、手順 1〜3 をもう一度実行します
* **他の行の合計のほうが大きい場合**：セッション開始時に読み込まれるものによって作業の余地がほとんど残っていないため、[起動時に読み込まれるものを削減します](https://code.claude.com/docs/ja/errors.md#prompt-is-too-long)

### コマンドがハングまたはフリーズする

Claude Code が応答しないように見える場合：

1. Ctrl+C を押して現在の操作をキャンセルしてみます
2. 応答しない場合は、ターミナルを閉じて再起動する必要があります

同じディレクトリで `claude --resume` を実行してセッションを再開してください。

### エディタの統合ターミナルでのテキストの文字化けまたは破損

VS Code、Cursor、または Devin Desktop の統合ターミナルで Claude Code を実行する場合、文字がボックス、スミア、または間違ったグリフとしてレンダリングされる場合、ターミナルの GPU レンダラーが原因である可能性があります。Claude Code 内で `/terminal-setup` を実行して、`terminal.integrated.gpuAcceleration` を `"off"` に設定するか、エディタの設定で手動で設定してウィンドウをリロードします。[ターミナル設定](https://code.claude.com/docs/ja/terminal-config.md)で、`/terminal-setup` が書き込む他の設定を参照してください。

### 起動時に `>0q`、終了後に `>4m` が表示される

これらの文字は、0.53 より古い VTE ライブラリ上に構築されたターミナルが出力するもので、Claude Code の 2 つの制御シーケンスの末尾部分です。このテキストが表示されないようにするには、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)して v2.1.301 以降にします。このバージョンでは、そのようなターミナルを識別すると両方のシーケンスをスキップします。

テキストが残る場合は、ターミナルのシェルから VTE バージョンを出力します：

```bash theme={null}
echo $VTE_VERSION
```

VTE ベースのターミナルで結果が `5300` 未満の場合、ライブラリが 0.53 より古いことを意味します。ターミナルを更新するか置き換えて、VTE 0.53 以降を使用してください。それ以外の場合は、[詳細なヘルプを取得する](#get-more-help)を参照してください。

### フルスクリーンレンダリングでマウスホイールが一度に 1 行スクロールする

[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)では、Claude Code はカンバセーション自体をスクロールし、ターミナルに任せません。各ホイールノッチが希望より少ない行を移動する場合、`/scroll-speed` を実行してノッチあたりの行数を増やして保存するか、`CLAUDE_CODE_SCROLL_SPEED` 環境変数を設定します。ただし、JetBrains IDE ターミナルでは、Claude Code は独自のスクロール処理を適用し、どちらも有効になりません。[マウスホイールスクロール](https://code.claude.com/docs/ja/fullscreen.md#mouse-wheel-scrolling)で、各値が受け入れるものを参照してください。

速度を変更せずにより速く移動するには、`PgUp` と `PgDn` を押して一度に半画面スクロールします。スクロールをターミナルのネイティブスクロールバックに戻すには、`/tui default` を実行してクラシックレンダラーに切り替えます。

### サンドボックス内で `pbcopy` などのクリップボードコマンドが失敗する

[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)がオンの場合、`pbcopy`、`xclip`、`wl-copy` などのクリップボードユーティリティは、サンドボックス化された Bash コマンド内からシステムクリップボードに到達できず、Claude がテキストをパイプした後、クリップボードが変更されないままになる可能性があります。

Claude の出力をクリップボードに配置するには、Claude に応答でコンテンツを出力するよう依頼してから、[`/copy`](https://code.claude.com/docs/ja/commands) を実行します。`/copy` はサンドボックス化されたコマンドではなく Claude Code プロセス自体からクリップボードに書き込むため、サンドボックスはそれをブロックしません。応答全体ではなく単一のコードブロックをコピーでき、コピーしたものをファイルに書き込んで、パスを出力します。これにより、クリップボード書き込みがターミナルに到達しない場合（例えば SSH 経由）のフォールバックが提供されます。

Claude がテキストをこれらのツールにパイプする場合、`pbcopy *`、`wl-copy *`、または `xclip *` を [`excludedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-excludedcommands) に追加しても、それだけではその呼び出しはサンドボックスの外で実行されません。

### SSH 経由でコピーされたテキストがローカルクリップボードに到達しない

Claude Code がリモートマシンで SSH 経由で実行されている場合、ローカルマシンでクリップボードツールを実行できません。tmux の外では、[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)でテキストを選択するか `/copy` を実行すると、Claude Code は代わりにテキストを OSC 52 エスケープシーケンスとしてターミナルに送信します。ターミナルがそれをクリップボードに配置するかどうかを決定します。

一部のターミナルは OSC 52 に対応していません。iTerm2 は **Settings > General > Selection > Applications in terminal may access clipboard** をオンにするまで無視し、macOS Terminal.app はそれをサポートしていません。`/copy` のメッセージも `sent N chars via OSC 52` 通知も、テキストが到達したことを確認するものではありません。

OSC 52 なしでテキストを取得するには：

* ターミナルのネイティブ選択キーを押しながらドラッグしてから、ターミナルの通常のショートカット（`Cmd+C` など）でコピーします。キーは Terminal.app では `Fn`、iTerm2 では `Option` です。[ネイティブテキスト選択を保持](https://code.claude.com/docs/ja/fullscreen.md#keep-native-text-selection)で他のターミナルのキーを一覧表示します。
* リモートマシンで [`CLAUDE_CODE_DISABLE_MOUSE=1`](https://code.claude.com/docs/ja/env-vars) を設定して、ターミナルがセッション全体の選択を処理するようにします。

### 検索と発見の問題

Search ツールまたは `@file` メンションがファイルを見つけられない場合、バンドルされた `ripgrep` バイナリがシステムで実行されない可能性があります。

プラットフォームの `ripgrep` パッケージをインストールして、代わりにそれを使用するよう Claude Code に指示します：

> [tab] macOS
>
> ```bash theme={null}
> brew install ripgrep
> ```

> [tab] Ubuntu/Debian
>
> ```bash theme={null}
> sudo apt install ripgrep
> ```

> [tab] Alpine
>
> ```bash theme={null}
> apk add ripgrep
> ```
>
> `ripgrep` は Alpine のコミュニティリポジトリにあります。

> [tab] Arch
>
> ```bash theme={null}
> pacman -S ripgrep
> ```

> [tab] Windows
>
> ```powershell theme={null}
> winget install BurntSushi.ripgrep.MSVC
> ```

その後、`USE_BUILTIN_RIPGREP` を `0` に設定します。シェル[環境](https://code.claude.com/docs/ja/env-vars.md)または [`settings.json`](https://code.claude.com/docs/ja/settings-reference#all-settings) の `env` ブロックで設定します：

```json theme={null}
{
  "env": {
    "USE_BUILTIN_RIPGREP": "0"
  }
}
```

切り替えが有効になったことを確認するには、ターミナルで `claude doctor` を実行して、Search 行がシステム ripgrep のパスを表示していることを確認します。`OK (bundled)` ではなく。

### WSL での遅い、または不完全な検索結果

[WSL でファイルシステム間で作業する場合](https://learn.microsoft.com/en-us/windows/wsl/filesystems)のディスク読み取りパフォーマンスペナルティにより、WSL で Claude Code を使用する場合に予想より少ないマッチが返される可能性があります。

> [!NOTE]
>
> `claude doctor` はこの場合、Search を OK として表示します。

**解決策：**

1. **より具体的な検索を送信する**：検索するファイル数を減らすために、ディレクトリまたはファイルタイプを指定します：「auth-service パッケージで JWT 検証ロジックを検索」または「JS ファイルで md5 ハッシュの使用を見つける」。

2. **プロジェクトを Linux ファイルシステムに移動する**：可能であれば、プロジェクトが Windows ファイルシステム（`/mnt/c/`）ではなく Linux ファイルシステム（`/home/`）に配置されていることを確認します。

3. **ネイティブ Windows を使用する**：WSL ではなく Windows でネイティブに Claude Code を実行することを検討して、ファイルシステムのパフォーマンスを向上させます。

## さらにヘルプを得る

ここで説明されていない問題が発生している場合：

1. `/doctor` を実行してセットアップをチェックし、`/mcp` を実行して MCP サーバーのステータスを確認します
2. Claude Code 内で `/feedback` コマンドを使用して、Anthropic に問題を直接報告します
3. [GitHub リポジトリ](https://github.com/anthropics/claude-code)で既知の問題を確認します
4. Claude に直接その機能と機能について質問します。Claude はドキュメントへの組み込みアクセスを持っています。

アカウント、請求、またはサブスクリプションの問題については、代わりに Anthropic サポートにお問い合わせください。[claude.ai](https://claude.ai) にサインインし（Console ユーザーの場合：[platform.claude.com](https://platform.claude.com)）、左下のイニシャルをクリックして、**Get help** を選択します。各プランで人間のエージェントに連絡できるユーザーを含む完全なフローについては、[How to get support](https://support.claude.com/en/articles/9015913-how-to-get-support) を参照してください。
