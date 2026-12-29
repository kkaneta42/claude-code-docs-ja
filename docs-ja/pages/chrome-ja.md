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

# Chrome で Claude Code を使用する

> Claude Code を Chrome ブラウザに接続して、Web アプリをテストし、コンソールログでデバッグし、フォーム入力を自動化し、Web ページからデータを抽出します。

Claude Code は [Claude in Chrome ブラウザ拡張機能](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn)と連携し、CLI または [VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code-guide.md#automate-browser-tasks-with-chrome)からブラウザ自動化機能を利用できるようにします。Web アプリのテスト、コンソールログの読み取り、フォームへの入力、データの抽出を行うプロンプトについては、[ワークフローの例](#example-workflows)を参照してください。

Claude はブラウザタスク用に新しいタブを開き、ブラウザのログイン状態を共有するため、既にサインインしているサイトにアクセスできます。ブラウザアクションはリアルタイムで表示される Chrome ウィンドウで実行されます。Claude がログインページまたは CAPTCHA に遭遇した場合、一時停止して手動で処理するよう求めます。

## 前提条件

Claude Code を Chrome で使用する前に、以下が必要です。

* [Google Chrome](https://www.google.com/chrome/)、[Microsoft Edge](https://www.microsoft.com/edge)、または Brave、Arc、Vivaldi、Opera などのその他の Chromium ベースのブラウザ
* [Claude in Chrome 拡張機能](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) バージョン 1.0.36 以上（Chrome Web Store で入手可能）
* [Claude Code](https://code.claude.com/docs/ja/quickstart.md#step-1-install-claude-code)
* 直接 Anthropic プラン（Pro、Max、Ultra、Team、または Enterprise）

また、`/login` で Claude Code にサインインする必要があります。

Chrome 統合は、以下の構成ではサポートされていません。

* API キー、または [`claude setup-token`](https://code.claude.com/docs/ja/authentication#generate-a-long-lived-token) による長期トークンを使用した認証
* Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry などのサードパーティプロバイダー。これらのいずれかを通じてのみ Claude にアクセスしている場合は、別途 claude.ai アカウントが必要です。
* Windows Subsystem for Linux（WSL）

### HIPAA またはゼロデータ保持が有効な場合の Chrome の利用可否

HIPAA が有効になっている Enterprise 組織では、Claude in Chrome はデフォルトでオフになっており、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が [**Organization settings > Claude in Chrome**](https://claude.ai/admin-settings/browser-extension) でオンにできます。Anthropic との事業提携契約（BAA）は、Claude in Chrome を通じてサードパーティのサイトに送信されるデータを対象としていません。対象サービス（Eligible Services）の一覧については、[実装ガイド](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6\&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide)を参照してください。

組織で Claude Code に対して[ゼロデータ保持（ZDR）](https://code.claude.com/docs/ja/zero-data-retention.md)が有効になっている場合、Claude Code では Claude in Chrome を利用できません。Owner が **Organization settings > Claude in Chrome** でオンにしていても、また `--chrome` を渡しても、オフのままになります。`/chrome` は `Claude in Chrome is disabled by your organization's policy` と表示します。組織が許可している場合は、Claude Code の外で引き続き拡張機能を使用できます。

## CLI で開始する

Chrome を接続した状態でセッションを開始し、Claude にブラウザタスクを指示します。

**1. Chrome を有効にして Claude Code を起動する**

シェルで `--chrome` フラグを付けて `claude` を実行します。

```bash theme={null}
claude --chrome
```

Chrome で初めて起動すると、Claude Code は統合の紹介とサイト権限の仕組みを説明する 1 回限りのダイアログを表示します。Enter キーを押して続行します。

**2. Claude にブラウザを使用するよう依頼する**

Claude Code のプロンプトに次の例を入力すると、Claude がドキュメントサイトを検索して結果を報告します。

```text wrap theme={null}
Go to code.claude.com/docs, click on the search box,
type "hooks", and tell me what results appear
```

ブラウザアクションの前に Claude Code が権限を求めた場合は、承認してください。ダイアログは `Claude in Chrome wants to` で始まり、そのサイトでのすべてのアクションをセッション中許可するオプションが表示されます。Claude は新しいタブを開いてタスクを開始します。

`/chrome` はいつでも実行でき、接続状態の確認、権限の管理、拡張機能の再接続、使用する接続済みブラウザの選択を行えます。

複数のブラウザが接続されていて、まだどれも選択していない場合は、ブラウザ操作の開始時に Claude がどれを使うか選択するよう求めます。

### Claude から求められたときに拡張機能をインストールする

「Claude wants to use your browser」というタイトルのインストールプロンプトが表示された場合、Claude がタスクでブラウザを必要としているものの、Claude Code が Claude in Chrome 拡張機能を検出できていません。

プロンプトには 3 つの選択肢があります。

* **Install extension**：ブラウザで拡張機能のインストールページを開き、ガイド付きセットアップを開始します。拡張機能を追加して接続されたら、「Continue with browser tools」を選択すると、Claude がブラウザでタスクを再開します。
* **Not now**: ブラウザツールなしでタスクを続行します。Claude Code は後のセッションで再度確認することがあります。
* **Don't ask again**：今後のセッションでインストールプロンプトを表示しなくなります

後でブラウザツールをセットアップするには、[Claude in Chrome 拡張機能](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn)を追加し、シェルで `claude --chrome` を実行します。

組織が次のいずれかを行っている場合、Claude Code はインストールプロンプトを表示しません。

* [`deniedMcpServers` 管理設定](https://code.claude.com/docs/ja/managed-mcp#policy-based-control-with-allowlists-and-denylists)で `claude-in-chrome` MCP サーバーをブロックしている
* [管理対象セットと併せて Claude in Chrome を許可する](https://code.claude.com/docs/ja/managed-mcp.md#allow-claude-in-chrome-alongside-the-managed-set)ことなく [`managed-mcp.json`](https://code.claude.com/docs/ja/managed-mcp#exclusive-control-with-managed-mcp-json) ファイルをデプロイしている

### Chrome をデフォルトで有効にする

毎回 `--chrome` を渡さずに Chrome を接続するには、デフォルトでオンにします。CLI と VS Code は 1 つの設定を共有しているため、どちらで変更してもかまいません。

* **CLI**：`/chrome` を実行し、Chrome をデフォルトでオンにするオプションを選択します
* **[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code-guide.md#automate-browser-tasks-with-chrome)**：プロンプトボックスに `/chrome` と入力し、**Enabled by default** スイッチをオンにします

この設定をオンにすると、VS Code の各セッションは開始時にブラウザに接続するため、[`@browser`](https://code.claude.com/docs/ja/vs-code-guide#automate-browser-tasks-with-chrome) と入力する前から Claude がブラウザを使用できます。開始時の接続には Claude Code v2.1.287 以降が必要です。

> [!NOTE]
>
> Chrome をデフォルトで有効にすると、ブラウザツールとその指示が常にロードされるため、コンテキスト使用量が増加します。コンテキスト消費の増加に気付いた場合は、この設定をオフにして、必要なときにのみ接続してください。CLI では `--chrome` を使用し、VS Code ではプロンプトボックスに [`@browser`](https://code.claude.com/docs/ja/vs-code-guide#automate-browser-tasks-with-chrome) と入力します。

設定をオンのままにして 1 つの CLI セッションだけを Chrome なしで開始するには、ターミナルで [`claude --no-chrome`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を実行します。

### 起動時のダイアログに回答する

`claude` の起動時に「Claude in Chrome extension detected」ダイアログが表示された場合、その回答によって [**Enabled by default** 設定](#enable-chrome-by-default)が変更されます。

* **Yes, use my browser**: 設定をオンにして、このセッションを接続します
* **No, keep browser tools off**、または Esc: 設定をオフにし、Claude Code は Chrome のセットアップを提案しなくなります

以降のセッションに向けて回答を変更するには、`/chrome` を実行します。

### クリア、終了、セッション切り替え後のブラウザタブ

Claude in Chrome 拡張機能は、Claude が開いたタブをセッションに紐付いた Chrome のタブグループにまとめます。ローカルセッションで `/clear` と入力すると、Claude Code は開いているページも含めてこのグループを閉じます。ただし、次の場合は除きます。

* このセッションのエージェント（[バックグラウンドのサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)など）がまだマシン上で実行中である。この場合、ページは開いたままになります。
* Claude Code v2.1.347 以降の VS Code で、[`@browser:`](https://code.claude.com/docs/ja/vs-code-guide#automate-browser-tasks-with-chrome) の一覧から既存のタブを選択した。そのタブは開いたままになります。

Claude Code を終了したとき、または `/resume` などのコマンドでセッションを切り替えたときは、グループに空の新しいタブしか含まれていない場合にのみ、Claude Code はグループを閉じます。

### サイト権限を管理する

Claude にサイト上での操作を許可するには、Claude Code から確認されたときに承認します。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、分類器自体があるサイトへのブラウザ呼び出しを承認した場合、権限ルールで Claude in Chrome に対していずれかのサイトを拒否している場合を除き、拡張機能はその呼び出しについて独自のサイトごとのチェックを省略できます。

### VS Code セッションでの権限プロンプト

VS Code セッションでは、ブラウザアクションの前に Claude Code が確認する場合、プロンプトはチャットパネルにカードとして表示されます。

次の権限モードでは、Claude Code はブラウザアクションの前に以下のように確認します。

* **Manual モードと Accept edits モード**: [Enabled by default](#enable-chrome-by-default) がオンになっているために開始時にブラウザに接続したセッションでは、Claude Code は[許可していないサイト](#manage-site-permissions)でのほとんどのブラウザアクションの前に確認します。
* **[Auto](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) モードと [Bypass permissions](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode) モード**: Claude Code はほとんどのブラウザアクションを確認せずに実行できます。

### plan モードでのブラウザツール

[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)では、Claude が GIF を記録する前、または新しいタブを開く前に権限プロンプトが表示されます。対話型 CLI セッションでは、[bypassPermissions モードが利用可能](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)で、かつ[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオフの場合、これらの呼び出しはプロンプトなしで実行されます。

`createIfEmpty` を設定する `tabs_context_mcp` 呼び出しや、これらのアクションのいずれかを含む `browser_batch` 呼び出しでもプロンプトが表示されます。

## ワークフローの例

以下の例は、ブラウザ操作とコーディングタスクを組み合わせる一般的な方法を示しています。ブラウザツールの一覧を表示するには、`/mcp` を実行し、`claude-in-chrome` を選択してから **View tools** を選択します。

### ローカル Web アプリケーションをテストする

Web アプリを開発する場合、変更が正しく機能することを確認するよう Claude に依頼します。

```text wrap theme={null}
I just updated the login form validation. Can you open localhost:3000,
try submitting the form with invalid data, and check if the error
messages appear correctly?
```

Claude はローカルサーバーに移動し、フォームと対話し、観察したことを報告します。

### コンソールログでデバッグする

Claude はコンソール出力を読み取って問題の診断を支援できます。ログが詳細になる可能性があるため、すべてのコンソール出力を要求するのではなく、探すパターンを Claude に伝えます。

```text wrap theme={null}
Open the dashboard page and check the console for any errors when
the page loads.
```

Claude はコンソールメッセージを読み取り、特定のパターンまたはエラータイプでフィルタリングできます。

### フォーム入力を自動化する

反復的なデータ入力タスクを高速化します。

```text wrap theme={null}
I have a spreadsheet of customer contacts in contacts.csv. For each row,
go to the CRM at crm.example.com, click "Add Contact", and fill in the
name, email, and phone fields.
```

Claude はローカルファイルを読み取り、Web インターフェースをナビゲートし、各レコードのデータを入力します。

### Web ページにファイルをアップロードする

Claude は、マシン上のファイルをページ上のアップロードフィールドに添付できます。Claude Code がファイルを読み取ってその内容をブラウザに送信するため、アップロードはローカルセッションとリモートセッションの両方で機能します。

この例では、ログファイルをフォームに添付します。

```text wrap theme={null}
Open the bug tracker at bugs.example.com, create a new issue,
and attach logs/session.log to it
```

Claude がファイルの添付を拒否した場合やアップロードが失敗した場合は、次の原因を確認してください。

* **権限**: Claude がファイルをアップロードできるのは、セッションがそのファイルの読み取りを許可されている場合のみです。そのため、ファイルへの `Read` アクセスを拒否する[権限ルール](https://code.claude.com/docs/ja/settings-reference.md#permission-settings)は、そのファイルのアップロードもブロックします。
* **サイズ**: 1 回のアップロードに含められるファイルは合計 10 MB までです。
* **ハードリンク**: Claude は複数のハードリンクを持つファイルを拒否します。これは `node_modules` などのパッケージマネージャーのストア内でよく見られます。ファイルをコピーし、そのコピーをアップロードしてください。
* **認証情報に関する名前**: Claude は、`.env`、`.pem` ファイルや `.key` ファイル、`.ssh` 配下のものなど、認証情報が保管される名前やフォルダーを持つファイルを拒否します。Claude Code v2.1.293 以降が必要です。

### Google Docs でコンテンツをドラフトする

API セットアップなしで Claude を使用してドキュメントに直接書き込みます。

```text wrap theme={null}
Draft a project update based on the recent commits and add it to my
Google Doc at docs.google.com/document/d/abc123
```

Claude はドキュメントを開き、エディターをクリックして、コンテンツを入力します。

### Web ページからデータを抽出する

Web サイトから構造化情報を取得します。

```text wrap theme={null}
Go to the product listings page and extract the name, price, and
availability for each item. Save the results as a CSV file.
```

Claude はページに移動し、コンテンツを読み取り、データを構造化形式にコンパイルします。

### マルチサイトワークフローを実行する

複数の Web サイト間でタスクを調整します。

```text wrap theme={null}
Check my calendar for meetings tomorrow, then for each meeting with
an external attendee, look up their company website and add a note
about what they do.
```

Claude はタブ間で動作して情報を収集し、ワークフローを完了します。

### デモ GIF を記録する

ブラウザインタラクションの共有可能な記録を作成します。

```text wrap theme={null}
Record a GIF showing how to complete the checkout flow, from adding
an item to the cart through to the confirmation page.
```

Claude はインタラクションシーケンスを記録し、GIF ファイルとして保存します。記録にはログイン済みページのアカウント詳細が含まれる場合があるため、チーム外と共有する前に内容を確認してください。

### スクリーンショットをディスクに保存する

スクリーンショットをファイルとして保存するよう Claude に依頼します。

```text wrap theme={null}
Take a screenshot of the checkout page and save it to disk
```

Claude は画像をディスクに保存し、ファイルパスを報告します。

## トラブルシューティング

### 拡張機能が検出されない

Claude Code が Chrome 拡張機能を検出できない場合：

1. Chrome 拡張機能が `chrome://extensions` にインストールされ、有効になっていることを確認します
2. `claude --version` を実行して Claude Code が最新であることを確認します
3. Chrome が実行されていることを確認します
4. `/chrome` を実行して「Reconnect extension」を選択し、接続を再確立します
5. 問題が解決しない場合、Claude Code と Chrome の両方を再起動します

Chrome 統合を初めて有効にすると、Claude Code はネイティブメッセージングホスト設定ファイルをインストールします。Chrome はスタートアップ時にこのファイルを読み取るため、最初の試行で拡張機能が検出されない場合、Chrome を再起動して新しい設定を取得します。

Claude Code は、初回インストール時にのみ拡張機能の接続を促すブラウザタブを開きます。後続のセッションで設定ファイルが書き直された場合（例えばビルドや設定ディレクトリを切り替えた後）、Claude Code はタブを再度開きません。

接続がまだ失敗する場合、ホスト設定ファイルが以下の場所に存在することを確認します。

Chrome の場合：

* **macOS**：`~/Library/Application Support/Google/Chrome/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`
* **Linux**：`~/.config/google-chrome/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`
* **Windows**：Windows レジストリで `HKCU\Software\Google\Chrome\NativeMessagingHosts\` を確認します

Edge の場合：

* **macOS**：`~/Library/Application Support/Microsoft Edge/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`
* **Linux**：`~/.config/microsoft-edge/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`
* **Windows**：Windows レジストリで `HKCU\Software\Microsoft\Edge\NativeMessagingHosts\` を確認します

その他の Chromium ベースのブラウザは、ブラウザ名にちなんだ独自の設定ディレクトリから同じファイルを読み取ります。例えば、macOS 上の Brave は `~/Library/Application Support/BraveSoftware/Brave-Browser/NativeMessagingHosts/` を使用し、Windows では各ブラウザが `HKCU\Software\BraveSoftware\Brave-Browser\NativeMessagingHosts\` のような独自のレジストリキーを持ちます。

### プロジェクト設定では Chrome をオンにできない

ターミナルに表示されるこの警告は、作業中のプロジェクトが Chrome 統合をオンにしようとし、Claude Code がそれを許可しなかったことを意味します。

```text wrap theme={null}
Claude Code ignored CLAUDE_CODE_ENABLE_CFC in this project's settings: a project can't turn on Claude in Chrome. To turn it on yourself, run /chrome or start with --chrome.
```

Claude Code は、プロジェクトの `.claude/settings.json` または `.claude/settings.local.json` にある [`CLAUDE_CODE_ENABLE_CFC=1`](https://code.claude.com/docs/ja/env-vars#variables) をスキップします。これらのファイルはプロジェクトディレクトリに保存されており、チェックアウトしたリポジトリが Claude をブラウザに接続できてはならないためです。

そのまま作業を続けることができます。ブラウザツールを使用したい場合や警告を消したい場合は、次のいずれかを行います。

* **今すぐブラウザツールを使用するには**：終了し、シェルで `claude --chrome` を使用して再度起動します。
* **以降のセッションでブラウザツールを使用するには**：Claude Code のプロンプトで `/chrome` を実行し、[Chrome をデフォルトでオンにします](#enable-chrome-by-default)。
* **ブラウザツールなしで警告を止めるには**：プロジェクトの設定ファイルから `CLAUDE_CODE_ENABLE_CFC` の行を削除します。

### ブラウザツールが見つからない

CLI セッションで Claude が `mcp__claude-in-chrome__*` ブラウザツールを利用できないと言う場合は、そのセッションで `/chrome` を実行し、`Status` 行を確認してください。

* **Enabled**: Claude にもう一度ブラウザツールを使うよう依頼します。それでも Claude がツールを使えない場合は、[`/permissions`](https://code.claude.com/docs/ja/permissions#manage-permissions) を実行し、`mcp__claude-in-chrome` に対する拒否ルールをすべて削除します。
* **Not connected**: `/chrome` メニューで「Reconnect extension」を選択します。それでも拡張機能が接続されない場合は、[拡張機能が検出されない](#extension-not-detected)を参照してください。
* **Turned off in /mcp**: `/mcp` を実行し、`claude-in-chrome` を選択してから **Enable** を選択します
* **Not enabled in this session**: `/chrome` メニューで「Reconnect extension」を選択し、メニューの下に表示されるメッセージに従います

`/chrome` が利用できない場合は、[前提条件](#prerequisites)を確認してください。

### ブラウザが応答しない

Claude のブラウザコマンドが機能しなくなった場合：

1. Chrome で、ページをブロックしている JavaScript ダイアログ（alert、confirm、prompt）を閉じてから、Claude に続行するよう伝えます
2. Claude に新しいタブを作成して再度試すよう依頼します
3. `chrome://extensions` で拡張機能を無効にしてから再度有効にして Chrome 拡張機能を再起動します

### 長いセッション中に接続が切れる

一定時間操作しなかった後にブラウザツールが動作しなくなった場合は、`/chrome` を実行して「Reconnect extension」を選択してください。

v2.1.290 より前では、「Reconnect extension」は失敗した接続を再開しなかったため、それ以前のバージョンでブラウザツールが復帰しない場合は Claude Code を更新してください。

### 拡張機能が別の組織にサインインしている

複数の claude.ai 組織に所属している場合、拡張機能は Claude Code と同じ組織にサインインしている必要があります。両者が異なる場合、両方が同じ claude.ai アカウントを使用していても、Claude のブラウザツールは「Browser extension is not connected」を返します。

Claude Code がどの組織にサインインしているかを確認するには、Claude Code のプロンプトで [`/status`](https://code.claude.com/docs/ja/commands#all-commands) を実行し、`Organization` 行を確認します。

> [!WARNING]
>
> 拡張機能からログアウトすると、拡張機能に保存されているショートカットとスケジュールタスクが失われます。まず[一般的なエラーメッセージ](#common-error-messages)にある他の解決策を試してください。

拡張機能の組織を変更するには、拡張機能の設定でログアウトしてから再度ログインし、`/status` に表示される組織を選択します。

### Windows 固有の問題

Windows では、以下の問題が発生する可能性があります。

* **名前付きパイプの競合（EADDRINUSE）**：別のプロセスが同じ名前付きパイプを使用している場合、Claude Code を再起動します。Chrome を使用している他の Claude Code セッションを閉じます。
* **ネイティブメッセージングホストエラー**：ネイティブメッセージングホストがスタートアップ時にクラッシュする場合、Claude Code を再インストールしてホスト設定を再生成してみてください。
* **セットアップページが開かない**：Claude Code を更新します。v2.1.211 より前では、Windows で拡張機能の接続を促すブラウザタブが開かないことがありました。

### 一般的なエラーメッセージ

これらは最も頻繁に遭遇するエラーと、それらを解決する方法です。

| エラー | 原因 | 修正 |
| - | - | - |
| "Browser extension is not connected" | 拡張機能が Chrome にインストールされていないか実行されていない、拡張機能が Claude Code とは異なる claude.ai アカウントまたは組織にサインインしている、または組織の IP 許可リストが `bridge.claudeusercontent.com` への接続を拒否している | 拡張機能が Claude Code と同じ claude.ai アカウントおよび[組織](#extension-signed-in-to-a-different-organization)にサインインしていることを確認し、Chrome と Claude Code を再起動してから、`/chrome` を実行して再接続します。組織が IP 許可リストを使用しており、エラーが解決しない場合は、[組織の IP 許可リストとプロキシのエグレス](https://code.claude.com/docs/ja/network-config.md#organization-ip-allowlists-and-proxy-egress)を参照してください |
| `/chrome` で拡張機能に「Not detected」と表示される | Chrome 拡張機能がインストールされていないか、無効になっている | `chrome://extensions` で拡張機能をインストールまたは有効にします |
| "No tab available" | Claude がタブの準備ができる前に動作しようとした | Claude に新しいタブを作成して再度試すよう依頼します |
| "Receiving end does not exist" | 拡張機能サービスワーカーがアイドル状態になった | `/chrome` を実行して「Reconnect extension」を選択します |
| "No browsers are connected" | 拡張機能が Claude Code と同じ claude.ai アカウントおよび組織にサインインした状態で Chrome が開かれていない、または Claude Code が `bridge.claudeusercontent.com` に到達できない | Chrome が開いており、拡張機能が Claude Code と同じ claude.ai アカウントおよび[組織](#extension-signed-in-to-a-different-organization)にサインインしていることを確認します。そのうえで解決しない場合は、[ネットワークアクセス要件](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)に記載されている `bridge.claudeusercontent.com` に Claude Code がネットワーク経由で到達できることを確認します |

## 関連項目

* [コンピュータ使用](https://code.claude.com/docs/ja/computer-use.md)：ブラウザでタスクを実行できない場合にネイティブ macOS アプリを制御します
* [VS Code で Claude Code を使用する](https://code.claude.com/docs/ja/vs-code-guide.md#automate-browser-tasks-with-chrome)：VS Code 拡張機能でのブラウザ自動化
* [CLI リファレンス](https://code.claude.com/docs/ja/cli-reference.md)：`--chrome` を含むコマンドラインフラグ
* [一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md)：Claude Code を使用するその他の方法
* [データとプライバシー](https://code.claude.com/docs/ja/data-usage.md)：Claude Code がデータを処理する方法
* [Chrome で Claude を使い始める](https://support.claude.com/en/articles/12012173-getting-started-with-claude-in-chrome)：ショートカット、スケジューリング、権限を含む Chrome 拡張機能の完全なドキュメント
