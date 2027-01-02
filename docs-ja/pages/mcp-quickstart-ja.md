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

# MCP サーバーに接続する

> MCP サーバーを Claude Code に追加し、接続を確認し、ディスク上の設定を見つけます。

[Model Context Protocol（MCP）](https://modelcontextprotocol.io/introduction)により、Claude Code は問題トラッカーの検索、データベースのクエリ、Web ブラウザの制御など、組み込みセット以外のツールを使用できます。これらのツールは MCP サーバーから提供され、マシン上で実行されるか、ホストされたサービスとして実行されます。

このガイドでは、Claude Code CLI を使用して 1 つの MCP サーバーをエンドツーエンドで接続する手順を説明します。最後には、サーバーが接続され応答している状態になり、その設定がディスク上のどこにあるかを知り、最も一般的な接続エラーを修正する方法を知ることができます。

> [!NOTE]
>
> MCP サーバーは、デスクトップアプリ、VS Code、Web など、他のサーフェスからも追加できます。[他のサーフェスから接続する](#connect-from-other-surfaces)を参照してください。

Claude Code で MCP サーバーを接続および設定するすべての方法については、[MCP リファレンス](https://code.claude.com/docs/ja/mcp.md)を参照してください。

## 開始する前に

以下があることを確認してください。

* [Claude Code がインストール](https://code.claude.com/docs/ja/quickstart.md)され、認証されている
* プロジェクトディレクトリで開いているターミナル。空のディレクトリを含む、任意のディレクトリが機能します。

## サーバーを追加して確認する

以下の例は、[Claude Code ドキュメンテーション MCP サーバー](https://code.claude.com/docs/mcp)に接続します。これは Claude Code ドキュメント全体にフルテキスト検索を備えたホストされたサーバーです。認証や特別な設定は必要ないため、セットアップフローをテストするための最初のサーバーとして適しています。

手順はすべてのサーバーで同じです。追加し、接続ステータスを確認し、セッションで使用し、最後にオプションのクリーンアップステップを実行します。[追加の MCP サーバーの例](#additional-mcp-server-examples)に示されているブラウザサインインなど、一部のサーバーはステップを追加します。接続できるその他のサーバーについては、[Anthropic Directory](https://code.claude.com/docs/ja/mcp.md#find-and-build-mcp-servers)を参照してください。

**1. MCP サーバーを追加する**

Claude Code にサーバーを登録します。`claude` セッション内ではなく、ターミナルで実行します。会話を開始する前にサーバーを設定しています。

```bash theme={null}
claude mcp add --transport http claude-code-docs https://code.claude.com/docs/mcp
```

コマンドの部分：

* `claude mcp add`：Claude Code にサーバーを登録します。
* `--transport http`：サーバーはローカルプロセスとして実行されるのではなく、URL でホストされています。
* `claude-code-docs`：自分で作成する名前。同じサーバーを `docs` と呼ぶことも同じように機能します。Claude Code は選択した名前を使用して、Claude の出力でサーバーのツールにラベルを付け、`claude mcp remove` などのコマンドでサーバーを参照します。
* `https://code.claude.com/docs/mcp`：サーバーがホストされている URL。

コマンドは `Added HTTP MCP server claude-code-docs with URL: https://code.claude.com/docs/mcp to local config` のような確認を出力します。その後に `File modified:` 行が続き、書き込まれた設定ファイルが表示されます。`local config` の部分は、サーバーがあなたに登録されていることを意味します。このプロジェクトでは、別のプロジェクトで Claude Code を開始した場合、このサーバーはそこでアクティブではありません。すべてのプロジェクトに対して一度サーバーを登録するには、ユーザースコープで追加します。これは[サーバースコープを変更する](#change-server-scope)で説明されています。

**2. 接続ステータスを確認する**

サーバーがサーバーリストに表示されることを確認し、そのステータスを確認します。

```bash theme={null}
claude mcp list
```

サーバーはステータスインジケーター付きで表示されます。

| ステータス | 意味 |
| :- | :- |
| `✔ Connected` | 使用可能です。これは `claude-code-docs` で表示されるはずです |
| `! Connected · tools fetch failed` | サーバーは接続されましたが、ツールをリストできませんでした。エラーの詳細については `claude mcp get <name>` を実行してください |
| `! Needs authentication` | サーバーに到達可能ですが、ブラウザサインインが必要です。または `--header` で渡されたトークンが必要です。[サインインが必要なサーバーに接続する](#connect-a-server-that-requires-sign-in)を参照してください |
| `✘ Failed to connect` | サーバーが応答しませんでした。[トラブルシューティング](#troubleshooting)を参照してください |
| `✘ Connection error` | 接続試行がエラーをスローしました。[トラブルシューティング](#troubleshooting)を参照してください |
| ``⏸ Pending approval (run `claude` here and approve when asked)`` | まだ承認していないプロジェクトスコープのサーバー。[.mcp.json を直接編集する](#edit-mcp-json-directly)を参照してください |
| `⊘ Disabled for this project (re-enable via /mcp)` | このプロジェクトのプロジェクトの `disabledMcpServers` リストによってこのプロジェクトに対してオフにされたサーバー。[サーバーを削除せずに無効にする](https://code.claude.com/docs/ja/mcp.md#disable-a-server-without-removing-it)を参照してください |
| `✘ Blocked by enterprise managed policy` | 組織のいずれかのポリシーがこのサーバーをブロックしているため、Claude Code は接続しません。どのポリシーかを管理者に確認してください。[サーバーステータス](https://code.claude.com/docs/ja/mcp.md#server-status)を参照してください |

Windows 10 のデフォルトコンソールなど、一部のレガシー Windows コンソールはこれらの Unicode グリフをサポートしておらず、`✔` と `✘` の代わりに `√` と `×` を表示します。

**3. サーバーを使用する**

セッションを開始し、Claude に名前で新しいサーバーを使用するよう依頼します。

```bash theme={null}
claude
```

```text wrap theme={null}
Use the claude-code-docs server to look up what MCP_TIMEOUT does
```

> [!NOTE]
>
> Claude は関連するツールを自動的に選択するため、通常はプロンプトでサーバー名を指定する必要はありません。ここで名前を指定することで、Web フェッチなど同じ質問に答えることができる別のツールではなく、新しいサーバーを通じてデモンストレーションが進むことを保証します。

Claude Code が初めてサーバーを呼び出すときに許可を求めた場合は、それを承認してください。Claude の出力のツール呼び出しはサーバー名でラベル付けされており、これにより答えが Claude の組み込み知識ではなく MCP サーバーから来たことを確認できます。

**4. サーバーを削除する**

このステップはオプションです。実験が終わったら、サーバーを削除できます。

```bash theme={null}
claude mcp remove claude-code-docs
```

コマンドは `Removed MCP server "claude-code-docs" from local config` で確認し、更新されたファイルを示す `File modified:` 行が続きます。

> [!NOTE]
>
> 接続されたサーバーはそれぞれ、ツール名とサーバー命令がすべてのセッションに読み込まれるため、[Claude のコンテキストウィンドウ](https://code.claude.com/docs/ja/how-claude-code-works.md#the-context-window)にスペースを取ります。使用しなくなったサーバーを削除すると、そのスペースが解放されます。

## サーバーが保存される場所

`claude mcp add` コマンドは、サーバーの詳細を設定ファイルに書き込みます。デフォルトでは、`local` スコープでサーバーを登録します。これはあなたのみが使用でき、現在のプロジェクトでのみアクティブです。`--scope user` を渡してすべてのプロジェクトに対して一度登録するか、`--scope project` を渡してチームメイトと共有します。[サーバースコープを変更する](#change-server-scope)では両方を説明しています。

> [!NOTE]
>
> `claude mcp add` は PowerShell やコマンドプロンプトを含むすべてのシェルで同じように機能します。`claude` セッション内では、`/mcp` コマンドを使用して、既に追加したサーバーを確認および管理します。

サーバーを追加する他の方法があり、それぞれこのページの後半で説明されています。

* [ローカルサーバーを追加する](#add-a-local-server)：URL に接続する代わりに、マシン上でプログラムを実行します。
* [`.mcp.json` を直接編集する](#edit-mcp-json-directly)：コマンドを使用する代わりに、JSON エントリを自分で書き込みます。
* [サインインが必要なサーバーに接続する](#connect-a-server-that-requires-sign-in)：ツールが機能する前にブラウザサインインが必要なホストされたサーバーを追加します。

### ディスク上の設定を見つける

`claude mcp add` コマンドは、`--scope` フラグに応じて、2 つのファイルに分散された 3 つのスコープのいずれかにサーバーを書き込みます。これらのファイルを直接編集する必要はありませんが、どこにあるかを知ることはデバッグとバージョン管理に役立ちます。

| スコープ | ファイル | 利用可能な対象 |
| :- | :- | :- |
| `local` | `~/.claude.json`、このプロジェクトのエントリの下 | あなたのみ、このプロジェクトのみ。デフォルト |
| `project` | プロジェクトルートの `.mcp.json` | プロジェクトをクローンした全員 |
| `user` | `~/.claude.json`、トップレベルの `mcpServers` キーの下 | あなたのみ、すべてのプロジェクト |

Windows では、`~/.claude.json` は `%USERPROFILE%\.claude.json`（通常は `C:\Users\YourName\.claude.json`）に解決されます。[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars)を設定している場合、Claude Code はそのディレクトリ内から `.claude.json` を読み込みます。

`claude mcp get claude-code-docs` を実行して、どのスコープがサーバーの定義を保持しているかを確認します。同じサーバーが複数のスコープで定義されている場合のスコープの相互作用については、[スコープの階層と優先順位](https://code.claude.com/docs/ja/mcp.md#scope-hierarchy-and-precedence)を参照してください。

## サーバースコープを変更する

サーバーのスコープは追加時に固定されるため、スコープを変更するには、エントリを削除して新しいスコープで再度追加することを意味します。以下の両方のケースは、最初のウォークスルーからローカルエントリを削除することから始まるため、サーバーは定義が 1 つだけです。そのウォークスルーの最後で既に削除している場合は、このコマンドをスキップしてください。

```bash theme={null}
claude mcp remove claude-code-docs --scope local
```

### すべてのプロジェクトでサーバーを使用する

サーバーを `user` スコープで再度追加して、開くすべてのプロジェクトでアクティブにします。これはあなたのみが使用できます。

```bash theme={null}
claude mcp add --scope user --transport http claude-code-docs https://code.claude.com/docs/mcp
```

### チームとサーバーを共有する

サーバーを `project` スコープで再度追加します。これはプロジェクトルートの `.mcp.json` に書き込みます。

```bash theme={null}
claude mcp add --scope project --transport http claude-code-docs https://code.claude.com/docs/mcp
```

`.mcp.json` をバージョン管理にコミットします。リポジトリをクローンして Claude Code を開始するチームメイトは、サーバーを承認するプロンプトを表示し、その後、彼らのためにも接続します。

## 追加の MCP サーバーの例

最初のウォークスルーは、サインインなしで接続するホストされたサーバーを使用しました。以下の例は、他の 2 つの一般的な形状をカバーしており、同じ追加、確認、使用フローを使用しています。

### ローカルサーバーを追加する

ローカル stdio サーバーは、Claude Code が URL 経由で到達するサービスではなく、マシン上でサブプロセスとして開始するプログラムです。ブラウザ、ファイルシステム、データベースソケットなどのローカルリソースへのアクセスが必要なツールに使用します。

[Playwright MCP サーバー](https://github.com/microsoft/playwright-mcp)は試すのに適しています。Claude にブラウザを提供し、ナビゲート、クリック、読み取りができます。アカウントは必要ありません。`npx` を通じて実行されるため、[Node.js](https://nodejs.org/en/download) 18 以降が必要です。

**1. Playwright サーバーを追加する**

Claude Code が実行して開始するコマンドでサーバーを登録します。

```bash theme={null}
claude mcp add playwright -- npx -y @playwright/mcp@latest
```

このコマンドはホストされた例と 3 つの方法で異なります。

* ローカルサーバーはデフォルトの `stdio` トランスポートを使用するため、`--transport` フラグはありません。
* `--` セパレーターの後のすべてはサーバーを開始するために Claude Code が実行するコマンドです。
* `-y` は、`npx` にプロンプトなしでパッケージをインストールするよう指示します。

コマンドは `Added stdio MCP server playwright with command: npx -y @playwright/mcp@latest to local config` のような確認を出力し、その後に書き込まれた設定ファイルを示す `File modified:` 行が続きます。

Playwright はマシンに既にインストールされている Chrome を駆動します。別のブラウザを使用するには、`@playwright/mcp@latest` の後に `--browser` を追加します。例えば `--browser firefox`。

**2. 接続を確認する**

`Added` 確認はエントリが保存されたことを意味し、コマンドが実行されることではありません。接続を確認します。

```bash theme={null}
claude mcp list
```

最初のチェックは `npx` がパッケージをダウンロードしている間に `✘ Failed to connect` を表示できるため、少し待ってから再度実行してください。ダウンロードが完了すると、ステータスは `✔ Connected` に変わります。数回の再試行後も `✘ Failed to connect` が表示される場合は、[トラブルシューティング](#troubleshooting)を参照してください。

**3. ブラウザを使用する**

Claude にブラウザが必要なタスクを与えます。

```text wrap theme={null}
Use playwright to open https://example.com and tell me the page title
```

ブラウザウィンドウが開き、動作を確認でき、Claude の出力のツール呼び出しは `playwright` サーバー名とアクション（`browser_navigate` など）でラベル付けされます。

ローカル開発サーバーを指すことで、変更後もページが引き続きレンダリングされることを確認するか、バグレポートを段階的に実行させてみてください。

### サインインが必要なサーバーに接続する

Sentry、Linear、Notion などのホストされたサービスは、MCP サーバーを OAuth の背後で実行します。サーバーの URL を追加し、ブラウザを通じてサインインします。

以下の手順は Sentry を例として使用しています。別のサービスに接続するには、その URL を置き換えます。これは [Anthropic Directory](https://code.claude.com/docs/ja/mcp.md#find-and-build-mcp-servers) またはサービスのドキュメントで見つけることができます。

**1. サーバーを追加する**

`add` コマンドはドキュメントサーバーと同じですが、Sentry の URL を使用します。

```bash theme={null}
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

追加後、`claude mcp list` はサーバーを `! Needs authentication` で表示します。これは予想されています。次のステップでサインインが完了します。

**2. ブラウザで認証する**

Claude Code セッションを開始し、MCP パネルを開きます。

```text wrap theme={null}
/mcp
```

リストから `sentry` を選択し、Enter キーを押して、`Authenticate` を選択します。ブラウザが Sentry のサインインページに開きます。そこで接続を承認します。

Claude Code に戻ると、サーバーのステータスが接続に変わります。サインインが失敗するか、ブラウザが開かない場合は、[トラブルシューティング](#troubleshooting)を参照してください。

**3. サーバーを使用する**

Claude に `What Sentry projects do I have access to?` のようなサービスが必要な何かを尋ね、出力で `sentry` サーバー名でラベル付けされたツール呼び出しを探します。

OAuth の代わりに静的トークンで認証するサーバーは、`--header "Authorization: Bearer <token>"` で追加時にトークンを受け取ります。[GitHub の例](https://code.claude.com/docs/ja/mcp.md#example-connect-to-github-for-code-reviews)で具体的な手順を参照してください。

## .mcp.json を直接編集する

[スコープテーブル](#find-your-configuration-on-disk)のすべてのファイルは、サーバーエントリに同じ JSON 形式を使用します。このセクションは `.mcp.json`（プロジェクトスコープファイル）を編集します。これはリポジトリにチェックインされるため、手で書く価値があり、チームの設定コードとしても機能します。

プロジェクトルートに `.mcp.json` を作成します。以下の例は、このガイドの両方のサーバーを定義しています。HTTP 経由で到達するホストされたドキュメントサーバーと、ローカル `stdio` プロセスとしての Playwright サーバー。

```json theme={null}
{
  "mcpServers": {
    "claude-code-docs": {
      "type": "http",
      "url": "https://code.claude.com/docs/mcp"
    },
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

フィールドはサーバータイプによって異なります。

* HTTP サーバーの場合、`url` は Claude Code が接続するエンドポイントです。
* stdio サーバーの場合、`command` と `args` は実行するプログラムです。

ファイルを保存した後、プロジェクトで新しい Claude Code セッションを開始します。Claude Code はスタートアップ時に `.mcp.json` を読み込みます。

Claude Code がサーバーの承認を求めてきた場合は、承認してください。プロンプトを閉じてしまった場合は、`claude mcp reset-project-choices` を実行して Claude Code を再起動すると、再度表示されます。その後、`/mcp` を実行し、サーバーが接続済みとして表示されることを確認します。代わりにエラーが表示される場合は、[トラブルシューティング](#troubleshooting)を参照してください。

## 他のサーフェスから接続する

このガイドは `claude mcp` CLI コマンドを使用しますが、すべての Claude Code サーフェスは MCP サーバーに接続できます。

* **Claude Code デスクトップアプリ**：[コネクタの UI](https://code.claude.com/docs/ja/desktop.md#connect-external-tools) を通じてサーバーを追加します。
* **Claude Desktop チャットアプリ**：Claude Code とは別のアプリです。`claude_desktop_config.json` からサーバーを CLI にコピーするには、macOS または WSL で `claude mcp add-from-claude-desktop` を実行します。
* **VS Code**：[MCP で外部ツールに接続する](https://code.claude.com/docs/ja/vs-code-guide.md#connect-to-external-tools-with-mcp)を参照してください。
* **クラウドセッション**：[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories)のスレッド以外では、リポジトリに `.mcp.json` をコミットします。1 つのリポジトリを持つセッションはそれを読み込みます。プロジェクト内のクラウドスレッドは、代わりに claude.ai のコネクタを使用します。[.mcp.json を直接編集する](#edit-mcp-json-directly)と[セットアップから引き継がれるもの](https://code.claude.com/docs/ja/cloud-environments.md#what-carries-over-from-your-setup)を参照してください。
* **Claude.ai**：[claude.ai/customize/connectors](https://claude.ai/customize/connectors)で追加したコネクタは、そのアカウントでサインインするとき CLI に自動的に読み込まれます。[claude.ai の MCP サーバーを使用する](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)を参照してください。

## トラブルシューティング

サーバーが接続しない場合は、セッション内の `/mcp` またはシェルから `claude mcp list` でそのステータスを確認し、以下の症状と照合してください。`/mcp` パネルでは、セッションを離れずに再接続または認証することもできます。

> [accordion] /mcp は「No MCP servers」を表示します
>
> Claude Code は現在のディレクトリのサーバーを見つけませんでした。最も一般的な原因：
>
> * 別のプロジェクトから `claude mcp add` を実行しました。ローカルスコープのサーバーは追加したプロジェクトに関連付けられています。リポジトリルート、または git リポジトリにいなかった場合は正確なディレクトリ。現在いるプロジェクトからサーバーを再度追加するか、`--scope user` で追加してプロジェクトに関連付けられないようにします。
> * 設定ファイルを間違ったパスで編集しました。正しいファイルは `~/.claude.json` と `<project>/.mcp.json` です。Claude Code は `~/.claude/.mcp.json`、`~/.claude/config/mcp.json`、`~/.claude/mcp.json`、`%APPDATA%\Claude\mcp.json` などのパスを読み込みません。ユーザースコープのサーバーの場合は、`claude mcp add --scope user` を実行します。これは `~/.claude.json` の `mcpServers` キーに書き込みます。プロジェクトスコープのサーバーの場合は、プロジェクトルートの `.mcp.json` を編集します。
> * `.mcp.json` に不正な形式のエントリを書き込みました。Claude Code はそのエントリをスキップして他のエントリを読み込みます。シェルから `claude mcp list` を実行し、解析警告を探します。この警告には問題のあるフィールド名が示されています。

> [accordion] ステータスは「Failed to connect」または「Connection error」を表示します
>
> 両方のステータスはサーバーが開始しなかったか、URL が応答しなかったことを意味します。また、`headers.Authorization` で設定したトークンを拒否する HTTP サーバーにも表示される可能性があります。トークンが必要だが設定していないサーバーは、代わりに `! Needs authentication` を表示します。これは [サインインが必要なサーバーに接続する](#connect-a-server-that-requires-sign-in)で説明されています。
>
> 最初のステップは、表示されるステータスによって異なります。
>
> * 「`Failed to connect`」：ステータス自体の失敗の詳細から始めます。`claude mcp list` と `claude mcp get <name>` は HTTP ステータスまたはエラーコード、およびサーバーが返したエラーテキストを表示します。これは多くの場合、不足しているヘッダーや拒否されたトークンなど、問題を直接名前で示します。v2.1.219 より前は、「`Failed to connect`」は単なるステータスのみを表示し、このセクションの後の curl とコマンドチェックで原因を見つける必要がありました。
> * 「`Connection error`」：Claude Code はこのステータスにどのバージョンでも詳細を追加しないため、このセクションの後の curl とコマンドチェックに直接進みます。
>
> 詳細が認証情報または URL を指している場合は、`claude mcp list` 出力の警告も確認してください。Claude Code は、トークンを貼り付けた後の認証失敗の一般的な原因である、隠れた先頭または末尾の空白を持つ設定値にフラグを立てます。
>
> HTTP サーバーが `404 Not Found` を返す場合、`/mcp` でサーバーを選択すると、Claude Code は「`MCP endpoint not found at <origin>. Check the URL in your MCP config.`」を表示します。メッセージには URL のオリジン（例：`https://mcp.example.com`）がパスなしで表示されるため、`claude mcp get <name>` を実行して設定した完全な URL を確認します。そのパスをサーバーのドキュメント化された MCP エンドポイントパスと比較してから、`claude mcp remove <name>` を実行し、正しい URL で再度追加します。v2.1.219 より前は、メッセージに URL のパスも含まれていました。v2.1.191 より前は、`404` は URL なしで汎用的な「`Error POSTing to endpoint`」メッセージを表示していました。
>
> HTTP サーバーの場合、URL がマシンから到達可能であることを確認します。
>
> ```bash theme={null}
> curl -I https://mcp.sentry.dev/mcp
> ```
>
> PowerShell では、`curl` の代わりに `curl.exe` を使用して、リクエストが `Invoke-WebRequest` エイリアスではなく実際の curl バイナリに送信されるようにします。
>
> 応答は、どの種類の問題があるかを示します。
>
> * `404` または `405`：サーバーは稼働しています。多くの MCP エンドポイントは POST リクエストのみに応答するため、これでも URL がマシンから到達可能であることが確認されます。
> * `401` または `403`：サーバーは稼働しており、認証が必要です。[サインインが必要なサーバーに接続する](#connect-a-server-that-requires-sign-in)でブラウザサインインを使用するか、GitHub のように代わりにトークンを受け付けるサーバーの場合は、`claude mcp add` コマンドで `--header "Authorization: Bearer <token>"` で渡します。
> * 応答がない：URL とネットワークを確認します。
>
> stdio サーバーの場合、設定されたコマンドをターミナルで直接実行して、基になるエラーを確認します。このガイドの Playwright サーバーの場合、実行します。
>
> ```bash theme={null}
> npx -y @playwright/mcp@latest
> ```
>
> 次に起こることは、問題がどこにあるかを示します。
>
> * コマンドが開始され、入力を待ちます。サーバー自体は機能しています。
>
>   `claude mcp get <name>` を実行し、そこに表示されるコマンドが実行したばかりのコマンドと一致することを確認します。表示されるコマンドが入力したものと異なる場合、サーバーコマンドの前に `--` セパレーターを省略した可能性があります。サーバーを削除し、`--` を配置して再度追加します。`.mcp.json` を手で書いた場合は、その構文と場所を確認します。v2.1.285 より前は、`claude mcp get` は `type` フィールドなしで保存された stdio エントリ（手書きの `.mcp.json` エントリなど）に対して `Command` 行を出力しませんでした。これらのバージョンでは、代わりに `claude mcp list` を実行します。これはどちらの方法でもコマンドラインを出力します。
> * コマンドエラー：メッセージには Node.js やブラウザなど、不足しているものが示されます。

> [accordion] 接続がスタートアップでタイムアウトしました
>
> サーバーはデフォルトの 30 秒スタートアップタイムアウトより長くかかりました。stdio サーバーの最初の実行は、`npx` がパッケージをダウンロードしている間に遅くなる可能性があります。[`MCP_TIMEOUT`](https://code.claude.com/docs/ja/env-vars)環境変数でミリ秒単位で制限を増やします。
>
> ```bash theme={null}
> MCP_TIMEOUT=60000 claude
> ```
>
> PowerShell では、同じ行のコマンドの前に変数を設定します。
>
> ```powershell theme={null}
> $env:MCP_TIMEOUT = "60000"; claude
> ```
>
> v2.1.299 より前は、稼働中の HTTP サーバーへの一部の接続が、`MCP_TIMEOUT` に関係なくスタートアップ時にタイムアウトしていました。これらのバージョンを使用していて、制限を引き上げた後も稼働中の HTTP サーバーがタイムアウトする場合は、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)してください。

> [accordion] サーバーは既に存在します
>
> 同じスコープで同じ名前のサーバーを既に追加しています。既存のエントリを削除するか、別の名前を選択します。
>
> ```bash theme={null}
> claude mcp remove claude-code-docs
> ```
>
> 名前が複数のスコープに存在する場合、`remove` は「`exists in multiple scopes`」を報告します。削除するコピーを選択するために `--scope` を渡します。例えば `claude mcp remove claude-code-docs --scope local`。

> [accordion] サーバーは接続しますが、ツールが表示されません
>
> セッション内で `/mcp` を実行し、サーバーを選択してそのツールリストを確認します。リストが空の場合、サーバーは開始しましたが、ツールを登録しませんでした。これは通常、API キーなどの必要な環境変数が不足していることを意味します。
>
> `claude mcp add` で `--env KEY=value` を使用して変数を渡すか、サーバーの `.mcp.json` エントリの `env` フィールドで渡します。サーバーのドキュメントは必要な変数をリストします。
>
> v2.1.302 より前は、[プロトコルリビジョン 2026-07-28](https://code.claude.com/docs/ja/mcp.md#mcp-client-runtimes) を使用するサーバーがレスポンスから `resultType`、`ttlMs`、または `cacheScope` を省略した場合、`/mcp` はそのサーバーのステータスとして `tools fetch failed` を表示していました。これらのバージョンを使用していて、サーバーがそのステータスを表示する場合は、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)してください。

> [accordion] .mcp.json への変更が有効になりません
>
> Claude Code はセッション開始時に `.mcp.json` を読み込みます。ファイルを編集した後、セッションを終了して再開します。
>
> サーバーがまだ表示されない場合は、`claude mcp list` を実行し、解析警告を探します。Claude Code は不正な形式のエントリをスキップし、そこに問題のあるフィールドを表示します。
>
> 以前にプロンプトでサーバーを拒否した場合は、プロジェクト承認をリセットします。
>
> ```bash theme={null}
> claude mcp reset-project-choices
> ```

> [accordion] OAuth サインインが失敗するか、ブラウザが開きません
>
> `/mcp` を実行し、サーバーを選択して、再度「`Authenticate`」を選択します。ブラウザが自動的に開かない場合は、ターミナルに表示される URL をコピーして手動で開きます。固定コールバックポートと事前設定された認証情報については、[リモート MCP サーバーで認証する](https://code.claude.com/docs/ja/mcp.md#authenticate-with-remote-mcp-servers)を参照してください。

## 次のステップ

1 つのサーバーが接続されたら、MCP が有効にする残りを探索します。

* [Anthropic Directory で MCP サーバーを見つける](https://code.claude.com/docs/ja/mcp.md#find-and-build-mcp-servers)
* [インストールスコープを使用してチームとサーバーを共有する](https://code.claude.com/docs/ja/mcp.md#mcp-installation-scopes)
* [管理設定とポリシーコントロールで組織の MCP アクセスを管理する](https://code.claude.com/docs/ja/managed-mcp.md)
* [@ メンション付きでプロンプトで MCP リソースを参照する](https://code.claude.com/docs/ja/mcp.md#use-mcp-resources)
* [`/` メニューから MCP プロンプトをコマンドとして実行する](https://code.claude.com/docs/ja/mcp#use-mcp-prompts-as-commands)
* [MCP SDK を使用して独自のサーバーを構築する](https://modelcontextprotocol.io/quickstart/server)
