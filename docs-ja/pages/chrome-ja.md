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

Claude Code は [Claude in Chrome ブラウザ拡張機能](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) と統合され、CLI または [VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code-guide.md#automate-browser-tasks-with-chrome) からブラウザ自動化機能を提供します。コードをビルドしてから、コンテキストを切り替えることなくブラウザでテストおよびデバッグできます。

Claude はブラウザタスク用に新しいタブを開き、ブラウザのログイン状態を共有するため、既にサインインしているサイトにアクセスできます。ブラウザアクションはリアルタイムで表示される Chrome ウィンドウで実行されます。Claude がログインページまたは CAPTCHA に遭遇した場合、一時停止して手動で処理するよう求めます。

拡張機能は、Claude が開いたタブをセッションに紐付けられた Chrome タブグループにまとめます。ローカルセッションでは、セッション終了時に Claude Code がそのグループを閉じるかどうかは、セッションの終了方法によって異なります。

* `/clear` と入力すると、クリア後も継続する作業がまだ実行中である場合を除き、Claude Code は開いているページを含めてグループを閉じます。VS Code で Claude Code v2.1.347 以降を使用している場合、[`@browser:`](https://code.claude.com/docs/ja/vs-code-guide#automate-browser-tasks-with-chrome) と入力したときに表示されるリストから選択した既存のタブは開いたままになります
* `/resume` などのコマンドでセッションを切り替えた場合、Claude Code を終了した場合、またはクリア後も継続する作業がまだ実行中の状態で `/clear` を実行した場合、Claude Code はグループに空の新しいタブしか含まれていないときにのみグループを閉じます。そのため、まだ読んでいる可能性のあるページは開いたままになります

> [!NOTE]
>
> Chrome 統合は Google Chrome と Microsoft Edge で動作します。Claude Code は、Brave、Arc、Vivaldi、Opera など、その他の Chromium ベースのブラウザでも拡張機能を検出して接続を設定します。Chrome 統合は Windows Subsystem for Linux（WSL）ではサポートされていません。

## 機能

Chrome が接続されている場合、単一のワークフロー内でブラウザアクションとコーディングタスクをチェーンできます。

* **ライブデバッグ**：コンソールエラーと DOM 状態を直接読み取り、それらを引き起こしたコードを修正します
* **デザイン検証**：Figma モックから UI をビルドしてから、ブラウザで開いて一致することを確認します
* **Web アプリテスト**：フォーム検証をテストし、ビジュアルリグレッションをチェックするか、ユーザーフローを検証します
* **認証済み Web アプリ**：API コネクタなしで、ログインしている Google Docs、Gmail、Notion、またはその他のアプリと対話します
* **データ抽出**：Web ページから構造化情報を取得してローカルに保存します
* **タスク自動化**：データ入力、フォーム入力、またはマルチサイトワークフローなどの反復的なブラウザタスクを自動化します
* **ファイルのアップロード**：マシン上のファイルを Web ページのアップロードフィールドに添付します
* **セッション記録**：ブラウザインタラクションを GIF として記録して、何が起こったかを文書化または共有します

## 前提条件

Claude Code を Chrome で使用する前に、以下が必要です。

* [Google Chrome](https://www.google.com/chrome/)、[Microsoft Edge](https://www.microsoft.com/edge)、または Brave、Arc、Vivaldi、Opera などのその他の Chromium ベースのブラウザ
* [Claude in Chrome 拡張機能](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) バージョン 1.0.36 以上（Chrome Web Store で入手可能）
* [Claude Code](https://code.claude.com/docs/ja/quickstart.md#step-1-install-claude-code)
* 直接 Anthropic プラン（Pro、Max、Ultra、Team、または Enterprise）

Chrome 統合を使用するには、`/login` でサインインする必要もあります。API キーまたは [`claude setup-token`](https://code.claude.com/docs/ja/authentication#generate-a-long-lived-token) で発行した長期間有効なトークンで認証している場合、`--chrome` を渡しても Claude Code は Chrome 統合を無効のままにします。ブラウザ拡張機能はこれらの認証情報では認証できません。

> [!NOTE]
>
> Chrome 統合は Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry などのサードパーティプロバイダーを通じては利用できません。Claude にサードパーティプロバイダーを通じてのみアクセスする場合、この機能を使用するには別の claude.ai アカウントが必要です。

### HIPAA またはゼロデータ保持が有効な場合の Chrome の利用可否

HIPAA が有効になっている Enterprise 組織では、Claude in Chrome はデフォルトでオフになっており、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が [**Organization settings > Claude in Chrome**](https://claude.ai/admin-settings/browser-extension) でオンにできます。Anthropic との事業提携契約（BAA）は、Claude in Chrome を通じてサードパーティのサイトに送信されるデータを対象としていません。対象サービス（Eligible Services）の一覧については、[実装ガイド](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6\&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide)を参照してください。

組織で Claude Code に対して[ゼロデータ保持（ZDR）](https://code.claude.com/docs/ja/zero-data-retention.md)が有効になっている場合、Claude Code では Claude in Chrome を利用できません。Owner が **Organization settings > Claude in Chrome** でオンにしていても、また `--chrome` を渡しても、オフのままになります。`/chrome` は `Claude in Chrome is disabled by your organization's policy` と表示します。組織が許可している場合は、Claude Code の外で引き続き拡張機能を使用できます。

## CLI で開始する

**1. Chrome で Claude Code を起動する**

`--chrome` フラグで Claude Code を起動します。

```bash theme={null}
claude --chrome
```

Chrome で初めて起動すると、Claude Code は統合の紹介とサイト権限の仕組みを説明する 1 回限りのダイアログを表示します。Enter キーを押して続行します。

フラグなしで今後のセッションでも Chrome を有効にするには、[Chrome をデフォルトで有効にする](#enable-chrome-by-default)を参照してください。

**2. Claude にブラウザを使用するよう依頼する**

この例では、ページに移動してそのページを操作し、見つけた内容を報告します。これらはすべてターミナルまたはエディターから行えます。

```text wrap theme={null}
Go to code.claude.com/docs, click on the search box,
type "hooks", and tell me what results appear
```

ブラウザアクションの前に Claude Code が権限を求めた場合は、承認してください。ダイアログは `Claude in Chrome wants to` で始まり、そのサイトでのすべてのアクションをセッション中許可するオプションが表示されます。Claude は新しいタブを開いてタスクを開始します。

いつでも `/chrome` を実行して、接続ステータスの確認、権限の管理、拡張機能の再接続、または使用する接続済みブラウザの選択を行えます。VS Code については、[VS Code でのブラウザ自動化](https://code.claude.com/docs/ja/vs-code-guide.md#automate-browser-tasks-with-chrome)を参照してください。

複数のブラウザが接続されている場合は、Claude が使用するブラウザを選択します。選択する前にブラウザアクションが開始されると、Claude はいずれかを選択するよう促します。後でブラウザを切り替えるには、`/chrome` を実行して別のブラウザを選択します。別のブラウザが接続された場合でも、Claude は選択したブラウザを使い続けます。

### Claude から求められたときに拡張機能をインストールする

対話型セッションで Claude がブラウザを必要とし、Claude Code が拡張機能を検出できない場合、Claude Code は「Claude wants to use your browser」というタイトルのインストールプロンプトを表示します。Claude Code が確認するのは 1 セッションにつき最大 1 回です。

プロンプトには 3 つの選択肢があります。

* **Install extension**: ブラウザで拡張機能のインストールページを開き、ガイド付きセットアップを開始します。Claude Code はインストールを待機し、拡張機能を接続して、同じセッション内でブラウザツールを有効にします。接続の準備ができたら「Continue with browser tools」を選択すると、Claude はブラウザでタスクを再開します。「Continue without browser tools」を選択してセットアップを中断し、後で `/chrome` で完了することもできます。
* **Not now**: ブラウザツールなしでタスクを続行します。Claude Code は後のセッションで再度確認することがあります。
* **Don't ask again**: 今後のセッションでプロンプトを表示しないようにします。`/chrome` を使えば、いつでも統合をセットアップできます。

次の 2 つの管理 MCP ポリシーによってプロンプトはオフになります。

* 組織が [`deniedMcpServers` 管理設定](https://code.claude.com/docs/ja/managed-mcp#policy-based-control-with-allowlists-and-denylists)で `claude-in-chrome` MCP サーバーをブロックしている場合、Claude Code はインストールプロンプトを表示しません。
* 組織が [`managed-mcp.json`](https://code.claude.com/docs/ja/managed-mcp#exclusive-control-with-managed-mcp-json) ファイルをデプロイしており、[管理対象セットと併せて Claude in Chrome を許可](https://code.claude.com/docs/ja/managed-mcp.md#allow-claude-in-chrome-alongside-the-managed-set)していない場合、Claude Code はインストールプロンプトを表示しません。

### Chrome をデフォルトで有効にする

毎回 `--chrome` を渡さずに Chrome に接続するには、CLI セッションで `/chrome` を実行し、Chrome をデフォルトでオンにするオプションを選択します。[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code-guide.md#automate-browser-tasks-with-chrome)では、プロンプトボックスに `/chrome` と入力して **Enabled by default** スイッチをオンにします。CLI と VS Code は 1 つの設定を共有しています。

この設定がオンで Claude Code v2.1.287 以降を使用している場合、各 VS Code セッションは開始時にブラウザに接続するため、`@browser` と入力する前から Claude がブラウザを使用できます。それより前のバージョン、または設定がオフの場合、VS Code セッションは `@browser` と入力したときに接続します。

Chrome が実行されていない場合でも、Claude Code は通常どおり起動します。

> [!NOTE]
>
> Chrome をデフォルトで有効にすると、ブラウザツールとその指示が常にロードされるため、コンテキスト使用量が増加します。コンテキスト消費の増加に気付いた場合は、この設定をオフにして、必要なときにのみ接続してください。CLI では `--chrome` を使用し、VS Code ではプロンプトボックスに [`@browser`](https://code.claude.com/docs/ja/vs-code-guide#automate-browser-tasks-with-chrome) と入力します。

設定をオンのままにして 1 つの CLI セッションだけを Chrome なしで開始するには、ターミナルで [`claude --no-chrome`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を実行します。

### 起動時のダイアログに回答する

`claude` の起動時に「Claude in Chrome extension detected」ダイアログが表示された場合、その回答によって [**Enabled by default** 設定](#enable-chrome-by-default)が変更されます。

* **Yes, use my browser**: 設定をオンにして、このセッションを接続します
* **No, keep browser tools off**、または Esc: 設定をオフにし、Claude Code は Chrome のセットアップを提案しなくなります

以降のセッションに向けて回答を変更するには、`/chrome` を実行します。

### サイト権限を管理する

Claude にサイト上での操作を許可するには、Claude Code から確認されたときに承認します。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、分類器自体があるサイトへのブラウザ呼び出しを承認した場合、権限ルールで Claude in Chrome に対していずれかのサイトを拒否している場合を除き、拡張機能はその呼び出しについて独自のサイトごとのチェックを省略できます。

### VS Code セッションでの権限プロンプト

VS Code セッションでは、ブラウザアクションの前に Claude Code が確認する場合、プロンプトはチャットパネルにカードとして表示されます。

次の権限モードでは、Claude Code はブラウザアクションの前に以下のように確認します。

* **Manual モードと Accept edits モード**: [Enabled by default](#enable-chrome-by-default) がオンになっているために開始時にブラウザに接続したセッションでは、Claude Code は[許可していないサイト](#manage-site-permissions)でのほとんどのブラウザアクションの前に確認します。
* **[Auto](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) モードと [Bypass permissions](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode) モード**: Claude Code はほとんどのブラウザアクションの前に確認しません。Bypass permissions モードでは、auto モードをサポートしていないモデルを使用している場合など、そのセッションで auto モードが利用できない場合には、引き続き確認することがあります。

### plan モードでのブラウザツール

[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)では、Claude が GIF を記録する前、または新しいタブを開く前に権限プロンプトが表示されます。対話型 CLI セッションでは、[bypassPermissions モードが利用可能](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)で、かつ[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオフの場合、これらの呼び出しはプロンプトなしで実行されます。

`createIfEmpty` を設定する `tabs_context_mcp` 呼び出しや、これらのアクションのいずれかを含む `browser_batch` 呼び出しでもプロンプトが表示されます。

## ワークフロー例

これらの例は、ブラウザアクションとコーディングタスクを組み合わせる一般的な方法を示しています。`/mcp` を実行して `claude-in-chrome` を選択し、**View tools** を選択すると、利用可能なブラウザツールの完全なリストが表示されます。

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

Claude はドキュメントを開き、エディターをクリックしてコンテンツを入力します。これは、ログインしているあらゆる Web アプリで機能します。Gmail、Notion、Sheets など。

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

Claude はインタラクションシーケンスを記録し、GIF ファイルとして保存します。記録にはブラウザに表示されるすべてのもの（ログイン済みページのアカウント詳細を含む）が含まれるため、チーム外と共有する前に内容を確認してください。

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

プロジェクトの `.claude/settings.json` または `.claude/settings.local.json` が、Chrome 統合をオンにするために `env` ブロックで [`CLAUDE_CODE_ENABLE_CFC`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定しています。Claude Code はその設定を適用しなかったため、このセッションでは Chrome 統合がオフになっており、Claude はブラウザツールを使用できません。

Claude Code がこの設定をスキップするのは、これらのファイルがプロジェクトディレクトリに保存されており、チェックアウトしたリポジトリが Claude をブラウザに接続できてはならないためです。

そのまま作業を続けることができます。ブラウザツールを使用したい場合や警告を消したい場合は、次のいずれかを行います。

* **今すぐブラウザツールを使用するには**：終了し、シェルで `claude --chrome` を使用して再度起動します。
* **以降のセッションでブラウザツールを使用するには**：Claude Code のプロンプトで `/chrome` を実行し、[Chrome をデフォルトでオンにします](#enable-chrome-by-default)。
* **ブラウザツールなしで警告を止めるには**：プロジェクトの設定ファイルから `CLAUDE_CODE_ENABLE_CFC` の行を削除します。

### ブラウザが応答しない

Claude のブラウザコマンドが機能しなくなった場合：

1. モーダルダイアログ（alert、confirm、prompt）がページをブロックしているかどうかを確認します。JavaScript ダイアログはブラウザイベントをブロックし、Claude がコマンドを受け取るのを防ぎます。ダイアログを手動で閉じてから、Claude に続行するよう伝えます。
2. Claude に新しいタブを作成して再度試すよう依頼します
3. `chrome://extensions` で拡張機能を無効にしてから再度有効にして Chrome 拡張機能を再起動します

### 長いセッション中に接続が切れる

Chrome 拡張機能のサービスワーカーは長時間のセッション中にアイドル状態になる可能性があり、接続が切れます。非アクティブ期間後にブラウザツールが機能しなくなった場合、`/chrome` を実行して「Reconnect extension」を選択します。

`/chrome` を実行したら、その `Status` 行を確認します。「Not connected」と表示されている場合、実行中のセッション自体の Chrome への接続が失敗しています。「Reconnect extension」を選択してその接続を再開します。接続が成功すると、Chrome で拡張機能の再接続ページが開きます。v2.1.290 より前では、「Reconnect extension」はそのページを開くだけで、失敗した接続を再開しなかったため、以前のバージョンでブラウザツールが復帰しない場合は Claude Code を更新してください。

### 拡張機能が別の組織にサインインしている

複数の claude.ai 組織に所属している場合、拡張機能は Claude Code と同じ組織にサインインしている必要があります。両者が異なる場合、両方が同じ claude.ai アカウントを使用していても、Claude のブラウザツールは「Browser extension is not connected」を返します。

Claude Code がどの組織にサインインしているかを確認するには、Claude Code のプロンプトで [`/status`](https://code.claude.com/docs/ja/commands) を実行し、`Organization` 行を確認します。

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
