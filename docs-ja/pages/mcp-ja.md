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

# MCP を使用して Claude Code をツールに接続する

> Model Context Protocol を使用して Claude Code をツールに接続する方法を学びます。

Claude Code は、AI ツール統合のためのオープンソース標準である [Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction) を通じて、数百の外部ツールとデータソースに接続できます。MCP サーバーは Claude Code にツール、データベース、API へのアクセスを提供します。

別のツール（課題追跡ツールや監視ダッシュボードなど）からチャットにデータをコピーしている場合は、サーバーを接続してください。接続すると、Claude は貼り付けたものから作業する代わりに、そのシステムを直接読み取り、操作できます。

初めてサーバーを接続する場合は、ステップバイステップのウォークスルーについて [MCP クイックスタート](https://code.claude.com/docs/ja/mcp-quickstart.md) から始めてください。このページは完全なリファレンスです。

## MCP でできること

MCP サーバーが接続されている場合、Claude Code に以下のことを依頼できます：

* **課題追跡ツールから機能を実装する**：「JIRA の課題 ENG-4521 に記載されている機能を追加し、GitHub に PR を作成してください。」
* **監視データを分析する**：「Sentry と Statsig をチェックして、ENG-4521 に記載されている機能の使用状況を確認してください。」
* **データベースをクエリする**：「PostgreSQL データベースに基づいて、ENG-4521 機能を使用した 10 人のランダムなユーザーのメールアドレスを検索してください。」
* **デザインを統合する**：「Slack に投稿された新しい Figma デザインに基づいて、標準メールテンプレートを更新してください。」
* **ワークフローを自動化する**：「新機能に関するフィードバックセッションに招待する 10 人のユーザーに Gmail ドラフトを作成してください。」
* **外部イベントに対応する**：MCP サーバーは [チャネル](https://code.claude.com/docs/ja/channels.md) として機能することもでき、セッションにメッセージをプッシュするため、Claude はユーザーの離席中に Telegram メッセージ、Discord チャット、または webhook イベントに対応できます。

## MCP サーバーを検索してビルドする

[Anthropic Directory](https://claude.ai/directory) でレビュー済みのコネクターを参照してください。Directory コネクターは Claude Code と同じ MCP インフラストラクチャを使用しているため、`claude mcp add` を使用して、そこにリストされているリモートサーバーを追加できます。

> [!WARNING]
>
> 接続する前に、各サーバーを信頼できることを確認してください。外部コンテンツを取得するサーバーは、[プロンプトインジェクションリスク](https://code.claude.com/docs/ja/security.md#protect-against-prompt-injection) にあなたを晒す可能性があります。

独自のサーバーをビルドするには、プロトコルの基礎については [MCP サーバーガイド](https://modelcontextprotocol.io/docs/develop/build-server) を、認証、テスト、Directory への提出については [Claude コネクター構築ドキュメント](https://claude.com/docs/connectors/building) を参照してください。

公式の [`mcp-server-dev` プラグイン](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/mcp-server-dev) を使用して、Claude にサーバーをスキャフォールドしてもらうこともできます。

**1. プラグインをインストールする**

VS Code 拡張機能またはデスクトップアプリでは、この手順の代わりに[プラグインをインストールする](https://code.claude.com/docs/ja/plugins/install.md#install-a-plugin)の手順に従ってください。ターミナルでは、`claude` を実行して Claude Code を起動し、そのプロンプトで以下を入力します：

```
/plugin install mcp-server-dev@claude-plugins-official
```

インストールが失敗した場合は、Claude Code が報告するメッセージに該当する項目を確認してください：

* `Marketplace "claude-plugins-official" not found`：`/plugin marketplace add anthropics/claude-plugins-official` でマーケットプレイスを追加してから、インストールを再試行してください。
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`：マーケットプレイスカタログのローカルコピーが古くなっている可能性があります。`/plugin marketplace update claude-plugins-official` で更新してから、インストールを再試行してください。再試行しても同じメッセージが表示される場合は、[Plugin not found in marketplace](https://code.claude.com/docs/ja/plugins/troubleshooting.md#plugin-not-found-in-marketplace) を参照してください。

インストール概要が `Run /reload-plugins to apply.` を報告する場合、Claude Code はその後、そのリロードを実行します。リロードが次のメッセージが会話を再度読み込むことになると警告する場合は、`/reload-plugins --force` を実行してください。

**2. ビルドスキルを実行する**

```
/mcp-server-dev:build-mcp-server
```

Claude があなたのユースケースについて質問し、リモート HTTP またはローカル stdio サーバーをスキャフォールドします。

## MCP サーバーのインストール

MCP サーバーは、ニーズに応じていくつかの方法で設定できます。

### オプション 1: リモート HTTP サーバーを追加する

HTTP サーバーは、リモート MCP サーバーに接続する際の推奨オプションです。これはクラウドベースのサービスで最も広くサポートされているトランスポートです。

```bash theme={null}
# 基本構文
claude mcp add --transport http <name> <url>

# 実際の例: Notion に接続する
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Bearer トークンを使用する例
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```

`.mcp.json`、`~/.claude.json`、または `claude mcp add-json` で JSON を使用して MCP サーバーを設定する場合、`type` フィールドは `http` のエイリアスとして `streamable-http` を受け付けます。MCP 仕様ではこのトランスポートに `streamable-http` という名前が使われているため、サーバーのドキュメントからコピーした設定を変更せずにそのまま使用できます。

`url` はあるが `type` がない JSON エントリは設定エラーです。Claude Code は `type` のないエントリを stdio サーバーとして読み取るためです。Claude Code はそのサーバーをスキップし、`MCP server "<name>" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry` と報告します。

インプロセスの `"type": "sdk"` サーバーを登録できるのは、[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/mcp.md) アプリケーションや[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)などの SDK ホストアプリケーションのみです。Claude Code は、`.mcp.json`、`~/.claude.json`、または設定内の `"type": "sdk"` エントリをスキップし、`Skipped — MCP server "<name>" declares type "sdk", which only an SDK host application can register` と報告します。

> [!NOTE]
>
> `--output-format stream-json` の実行では、Claude Code はスキップされた `--mcp-config` エントリを `system/init` イベントの [`mcp_server_errors` フィールド](https://code.claude.com/docs/ja/headless#stream-responses)でも報告するため、スクリプトはサーバーが一度も読み込まれなかったことを検出できます。

### オプション 2: リモート SSE サーバーを追加する

> [!WARNING]
>
> SSE（Server-Sent Events）トランスポートは非推奨です。利用可能な場合は、代わりに HTTP サーバーを使用してください。

一部のサービスは、今でも SSE エンドポイントのみを公開しています。これらは [HTTP サーバー](#option-1-add-a-remote-http-server)と同じ `claude mcp add --transport http <name> <url>` コマンドで追加します。Claude Code はまず HTTP トランスポートを試し、サーバーがそれを受け付けない場合に SSE に切り替えます。自動切り替えには Claude Code v2.1.265 以降が必要です。

それより前のバージョンの場合、または SSE で直接接続する場合は、代わりに `--transport sse` を渡します。

```bash theme={null}
# 基本構文
claude mcp add --transport sse <name> <url>

# 認証ヘッダーを使用する例
claude mcp add --transport sse private-api https://api.company.com/sse \
  --header "X-API-Key: your-key-here"
```

### オプション 3: ローカル stdio サーバーを追加する

stdio サーバーは、マシン上のローカルプロセスとして実行されます。直接のシステムアクセスを必要とするツールやカスタムスクリプトに最適です。

Claude Code は、起動したサーバーの環境に [`CLAUDE_PROJECT_DIR`](https://code.claude.com/docs/ja/hooks#reference-scripts-by-path) を設定します。作業ディレクトリに依存せずにパスを解決するには、サーバープロセス内からこの変数を読み取ります。たとえば、Node では `process.env.CLAUDE_PROJECT_DIR`、Python では `os.environ["CLAUDE_PROJECT_DIR"]` を使用します。

この変数は Claude Code 自身の環境ではなくサーバーの環境で設定されるため、プロジェクトスコープの `.mcp.json` エントリ、または `~/.claude.json` 内のローカルスコープもしくはユーザースコープのサーバーエントリの `command` や `args` で `${VAR}` 展開を使って参照するには、`${CLAUDE_PROJECT_DIR:-.}` のようなデフォルト値が必要です。プラグインが提供する MCP 設定は `${CLAUDE_PROJECT_DIR}` を直接置換するため、デフォルト値は不要です。

```bash theme={null}
# 基本構文
claude mcp add [options] <name> -- <command> [args...]

# 実際の例: Airtable サーバーを追加する
claude mcp add --env AIRTABLE_API_KEY=YOUR_KEY --transport stdio airtable \
  -- npx -y airtable-mcp-server
```

> [!NOTE]
>
> stdio サーバーでは、`--`（ダブルダッシュ）が、`--transport`、`--env`、`--scope` などの Claude 自身のオプションと、サーバーを実行するコマンドおよび引数を区切ります。`--` 以降のすべては、そのままサーバーに渡されます。
>
> 例:
>
> * `claude mcp add --transport stdio myserver -- npx <MCP_SERVER_PACKAGE>` → `npx <MCP_SERVER_PACKAGE>` を実行します
> * `claude mcp add --env KEY=value --transport stdio myserver -- python server.py --port 8080` → 環境に `KEY=value` を設定して `python server.py --port 8080` を実行
>
> `--` がない場合、Claude Code は上記の `--port` のようなサーバーのフラグを自身のオプションとして解析しようとします。
>
> `--env` は複数の `KEY=value` ペアを受け付けます。サーバー名が `--env` の直後に来ると、CLI はその名前を別のペアとして読み取って拒否するため、`--env` とサーバー名の間に `--transport stdio` などの他のオプションを少なくとも 1 つ置いてください。

#### Claude Code が stdio サーバーを停止する方法

Claude Code が stdio サーバーを切断するとき（たとえばセッション終了時）、サーバープロセスにシグナルを送り、強制停止する前にプロセスが終了するのを少しの間待ちます。サーバーがシャットダウン時に状態を保存したりロックファイルを削除したりする場合は、プラットフォームに応じたシグナルを処理し、その時間内に完了させてください。

* **macOS と Linux の場合**: Claude Code は `SIGINT` を送信し、100 ミリ秒後にプロセスがまだ実行中であれば `SIGTERM` を送信し、さらに 400 ミリ秒後に `SIGKILL` を送信します。
* **Windows の場合**: Claude Code はサーバーの stdin を閉じ、300 ミリ秒後にプロセスがまだ実行中であればサーバーのプロセスツリーを終了します。

v2.1.296 より前は、Windows 上の Claude Code は、先に stdin を閉じたり待機したりすることなく、サーバーのプロセスツリーを即座に終了していました。

### オプション 4: リモート WebSocket サーバーを追加する

WebSocket サーバーは永続的な双方向接続を保持します。OAuth、`claude mcp add --transport` フラグ、または [MCP イベント](#mcp-events)が必要な場合は、代わりに HTTP を使用してください。

WebSocket サーバーは、`.mcp.json` で、または `claude mcp add-json` を使って設定します。

```bash theme={null}
claude mcp add-json socket-server \
  '{"type":"ws","url":"wss://mcp.example.com/socket","headers":{"Authorization":"Bearer YOUR_TOKEN"}}'
```

`type: "ws"` エントリは、`http` と同じ `url`、`headers`、`headersHelper`、`timeout`、`alwaysLoad` フィールドを受け付けます。認証はヘッダーのみなので、`headers` で静的トークンを渡すか、[`headersHelper`](#use-dynamic-headers-for-custom-authentication) を使って接続時にトークンを生成してください。`claude mcp add --transport` フラグは `ws` を受け付けません。

### 別のクライアント向けに書かれたセットアップ手順からサーバーを追加する

MCP サーバーは Claude Code 専用ではないため、サーバーのセットアップ手順が Claude Desktop、Cursor、または別の MCP クライアント向けに書かれており、`claude mcp add` コマンドが記載されていない場合があります。サーバーを追加するには、その手順の中から URL、起動コマンド、または JSON ブロックを探します：

* **URL**（`https://mcp.example.com/mcp` など）: サーバーはリモートです。
* **起動コマンド**（`npx -y <MCP_SERVER_PACKAGE>` など）：サーバーはマシン上で実行されます。
* **`mcpServers` JSON ブロック**: 別のクライアントの設定ファイル向けに書かれた設定です。

いずれも、[MCP サーバーのインストール](#installing-mcp-servers)にある 4 つのオプションが受け取る入力のいずれかです。手元にある形式を以下から見つけて、Claude Code が受け付けるコマンドに変換してください。`--scope project` または `--scope user` を追加した場合を除き、各コマンドは[ローカルスコープ](#local-scope)に書き込みます。

#### URL からサーバーを追加する

URL がある場合、サーバーはリモートです。`https://` エンドポイントの場合は `--transport http` で追加します。手順にエンドポイントが SSE を使用すると記載されている場合は、[オプション 2](#option-2-add-a-remote-sse-server) に従ってください。`wss://` エンドポイントの場合は、`--transport` が `ws` を受け付けないため、代わりに[オプション 4](#option-4-add-a-remote-websocket-server) を使用してください。

```bash theme={null}
claude mcp add --transport http example https://mcp.example.com/mcp
```

手順に API キーやトークンヘッダーも記載されている場合は、[オプション 1](#option-1-add-a-remote-http-server) に示すように `--header` で渡します。

#### `npx`、`uvx`、またはバイナリコマンドからサーバーを追加する

起動コマンドがある場合、サーバーはローカルの stdio プロセスとして実行されます。コマンド全体を `--` の後に置くと、Claude Code は `-y` などのフラグを自身のオプションとして読み取らずに、サーバーを起動するコマンドに渡します。手順で求められている環境変数は、サーバー名の後、`--` の前に `--env` で渡します。

```bash theme={null}
claude mcp add <name> --env <KEY>=<value> -- npx -y <MCP_SERVER_PACKAGE>
```

`--` 区切り文字の詳細は、[オプション 3](#option-3-add-a-local-stdio-server) で説明しています。

#### `mcpServers` JSON ブロックからサーバーを追加する

Claude Desktop などの別の MCP クライアント向けに書かれた `mcpServers` ブロックは、Claude Code が読み取るのと同じラッパーキーとエントリの形式を使用しています。`claude mcp add-json` には、ラッパーではなく `mcpServers` 内のオブジェクトを渡します。次の 2 種類のエントリは、先に修正が必要です。

* **`type` のない `url`**: エンドポイントに合わせて `"type": "http"`、`"type": "sse"`、または `"type": "ws"` を追加します。Claude Code は `type` のないエントリを stdio サーバーとして読み取るため、`type` のない `url` エントリは失敗します。
* **英字、数字、ハイフン、アンダースコア以外の文字を含むキー**: それらの文字のみを使ったサーバー名を選んでください。それ以外の場合は、キーがサーバー名になります。

たとえば、次のブロックは

```json theme={null}
{
  "mcpServers": {
    "example": {
      "command": "npx",
      "args": ["-y", "<MCP_SERVER_PACKAGE>"]
    }
  }
}
```

次のコマンドになります。

```bash theme={null}
claude mcp add-json example '{"command":"npx","args":["-y","<MCP_SERVER_PACKAGE>"]}'
```

[JSON 設定から MCP サーバーを追加する](#add-mcp-servers-from-json-configuration)では、シェルのエスケープと `add-json` の `--scope` フラグについて説明しています。代わりにサーバーをチームと共有するには、`--scope project` を追加するか、プロジェクトルートにある `.mcp.json` の `mcpServers` の下にエントリを追加してコミットします。Claude Code がそのファイルを読み込んで承認する方法については、[プロジェクトスコープ](#project-scope)で説明しています。

`claude mcp add` と `claude mcp add-json` の各コマンドは、成功すると `Added ...` 行を出力します。Claude Code が接続したことを確認するには、`claude mcp get <name>` を実行します。表示されるステータスと `.mcp.json` サーバーの承認手順については、[サーバーのステータス](#server-status)で説明しています。

### サーバーの管理

設定後は、次のコマンドで MCP サーバーを管理できます。

```bash theme={null}
# 設定済みのすべてのサーバーを一覧表示する
claude mcp list

# 特定のサーバーの詳細を取得する
claude mcp get notion

# サーバーを削除する
claude mcp remove notion

# （Claude Code 内で）サーバーのステータスを確認する
/mcp
```

リモートサーバーを削除すると、Claude Code はそのサーバー用に保存した OAuth トークンとクライアント登録も削除します。Claude Code は、トークンを発行した認可サーバーでトークンを取り消すことはしません。認可サーバーが取り消しをサポートしている場合にトークンを取り消すには、`claude mcp remove <name>` の前にシェルで [`claude mcp logout <name>`](#authenticate-from-the-command-line) を実行してください。

#### サーバーのステータス

`claude mcp add` は、`Added ...` 行を出力して追加が成功したことを示します。これは設定が書き込まれたことを意味します。代わりにコマンドが `was not saved` メッセージを出力した場合は、[MCP サーバーが保存または削除されなかった](https://code.claude.com/docs/ja/errors.md#mcp-server-was-not-saved-or-removed) を参照してください。`may not have been saved` メッセージの場合は、[MCP サーバーが保存または削除されていない可能性がある](https://code.claude.com/docs/ja/errors.md#mcp-server-may-not-have-been-saved-or-removed) を参照してください。

`claude mcp list` は、一覧表示する各サーバーの横に、`✔ Connected`、`! Needs authentication`、`✘ Failed to connect` などのヘルスステータスを表示します。失敗ステータスは、Claude Code がそのサーバーに接続できなかったことを意味し、list コマンドが失敗したことを意味するものではありません。

次の一覧のステータスは、接続試行ではなく設定上の判断を報告するものであるため、Claude Code はサーバーに接続せずにこれらを出力します。

* ``⏸ Pending approval (run `claude` to approve)``: まだ承認していない、`.mcp.json` のプロジェクトスコープのサーバーです。Claude Code は `claude mcp list` と `claude mcp get <name>` の両方にこれを表示します。`claude` を対話的に実行して、確認して承認してください。
* `✘ Rejected (see disabledMcpjsonServers in settings)`: [`disabledMcpjsonServers`](https://code.claude.com/docs/ja/settings-reference#disabledmcpjsonservers) エントリによって拒否されている `.mcp.json` サーバーです。Claude Code は `claude mcp get <name>` にのみこれを表示します。
* `⊘ Disabled for this project (re-enable via /mcp)`: プロジェクトの [`disabledMcpServers`](#disable-a-server-without-removing-it) リストに名前が含まれているサーバーです。Claude Code は `claude mcp list` と `claude mcp get <name>` の両方にこれを表示します。`/mcp` パネルからサーバーを再びオンにしてください。
* `✘ Blocked by enterprise managed policy`: 組織のポリシーのいずれかによって拒否されているサーバーです。Claude Code は `claude mcp list` と `claude mcp get <name>` の両方にこれを表示します。[管理 MCP 設定](https://code.claude.com/docs/ja/managed-mcp.md#how-restrictions-appear-to-users)の許可リスト、拒否リスト、またはその他の制限によってブロックされたサーバーは、このステータスで表示されるのではなく、両方のコマンドで非表示になります。どのポリシーがサーバーをブロックしているかは管理者に確認してください。

#### プロジェクトサーバーの承認とワークスペースの信頼

`claude mcp list` と `claude mcp get` は、ワークスペース内で `claude` を実行してワークスペースの信頼ダイアログを承諾し、ワークスペースを信頼するまでは、リポジトリにチェックインされていない設定ファイルからのみ `.mcp.json` の承認を読み取ります。クローンしたリポジトリは自身のサーバーを承認できません。プロジェクトの `.claude/settings.json` にコミットされた [`enableAllProjectMcpServers`](https://code.claude.com/docs/ja/settings-reference#enableallprojectmcpservers) や [`enabledMcpjsonServers`](https://code.claude.com/docs/ja/settings-reference#enabledmcpjsonservers) は、信頼されていないフォルダーでは無視され、サーバーは接続されてヘルスチェックされる代わりに `⏸ Pending approval` のままになります。

次のソースからの承認は、信頼されていないフォルダーでも引き続き適用されます。

* ユーザーの `~/.claude/settings.json`
* 管理設定
* `--settings` で渡された設定

Claude Code は、追跡されていない `.claude/settings.local.json` からの承認も適用しますが、ファイルが追跡されているかどうかを確認するために git を実行し、その確認は[信頼されたフォルダー](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)でのみ実行します。一度も信頼したことのないフォルダーでは、Claude Code はファイルの承認を適用する前に信頼ダイアログを待ちます。ただし、そのフォルダーが自分の設定ホーム、つまりホームディレクトリ、または `.claude` を [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) として設定したディレクトリである場合を除きます。v2.1.207 より前は、Claude Code は一度も信頼したことのないフォルダーでも、追跡されていない `.claude/settings.local.json` からの承認を適用していました。

どの設定ファイルにある `disabledMcpjsonServers` エントリも、引き続きサーバーを拒否します。

#### サーバーのステータスの詳細

`/mcp`（そこでのサーバーのメニューを含む）と [`/plugin`](https://code.claude.com/docs/ja/plugins/install) マネージャーでは、以前に使用したことのあるリモート HTTP または SSE サーバーに、`cached 2h ago · connects on first use · 5 tools` のような `cached` ステータスが表示されることがあります。これは、Claude Code が前のセッションで保存された検出キャッシュからサーバーのツール一覧を読み込んだことを示しています。ツールは最初のメッセージから利用できます。

> [!NOTE]
>
> 検出キャッシュとその `cached` ステータスには Claude Code v2.1.221 以降が必要です。

段階的なロールアウトによってアカウントで有効化されている場合を除き、検出キャッシュはデフォルトでオフです。有効にするには [`MCP_DISCOVERY_CACHE=1`](https://code.claude.com/docs/ja/env-vars) を設定し、ロールアウトで有効化されている場合でもオフのままにするには `0` を設定します。1 つのサーバーをキャッシュから除外するには、そのサーバーの設定で `discoveryCache` フィールドを `false` に設定します。v2.1.238 より前は、キャッシュはデフォルトでオンでした。

`/mcp` でサーバーのメニューから **Disable** または **Clear authentication** を選択すると、Claude Code はそのサーバーのキャッシュエントリも破棄します。**Reconnect** も、接続済みまたは失敗したサーバーではエントリを破棄します。`cached` サーバーでは、**Reconnect** はすぐにサーバーに接続し、エントリを保持します。エントリを破棄した後、Claude Code が次にサーバーに接続するときは、キャッシュからではなくサーバーからツール一覧を取得します。

##### 接続の失敗と未設定のサーバー

サーバーのステータスが `✘ Failed to connect` の場合、`claude mcp list` はそのステータス行に失敗の詳細を追加し、`claude mcp get <name>` は `Issue:` 行にそれを表示します。詳細は、HTTP ステータスまたはエラーコードと、サーバーが返したエラーテキストです。`/mcp` のサーバーの詳細ビューでは、`Issue:` 行に同じサーバー報告のテキストが含まれます。

Claude Code はこの詳細から認証情報のようなテキストを秘匿化し、シークレットを含む可能性のある展開済みのサーバー URL は決して含めません。Claude Code は `✘ Connection error` ステータスには詳細を追加しません。そこに出力される例外テキストにはその URL が埋め込まれる可能性があるためです。

`/mcp` から認証を完了しても、HTTP ステータスまたはトランスポートのエラーコードで接続が失敗する場合、Claude Code は試行後に出力するメッセージに、そのコードとサーバーの URL のオリジンを追加します。オリジンはスキームとホストで、URL でポートが指定されている場合はポートも含みます（例: `https://mcp.example.com`）。

* パスとクエリは、そのメッセージには表示されません。
* ローカル、プロジェクト、またはユーザー[スコープ](#mcp-installation-scopes)のサーバー、または管理 MCP 設定のサーバーの場合、オリジンにはその設定に記述されたとおりのホストが表示されるため、ホスト内の `${VAR}` 参照はメッセージ内で展開されません。
* ステータスやエラーコードのない失敗の場合、Claude Code はオリジンなしでエラーテキストを表示します。

設定の `url` が空のリモートサーバーは、`/mcp`、`claude mcp list`、[`/plugin`](https://code.claude.com/docs/ja/plugins/install) マネージャーで `not configured` と表示され、Claude Code はそのサーバーへの接続を試みません。プラグインは、後で設定するコネクタ用にこのようなプレースホルダーエントリを含めることができるため、Claude Code はこれをエラーやセットアップの問題として報告しません。`/mcp` のサーバーの詳細ビューには `No URL configured for this server` と表示されます。接続するには、エントリの `url` を設定してください。

#### 設定の警告

Claude Code は、以下の設定上の問題について警告します。各項目では、Claude Code が何を確認するか、および警告を解消する方法を説明します。

* **隠れた空白**: Claude Code は、MCP 設定値に先頭または末尾の隠れた空白が含まれている場合に警告します。これは多くの場合、末尾に改行が付いたトークンを貼り付けたことが原因です。Claude Code は、`command`、`url`、各 `args` エントリ、および `env` と `headers` の下の値とキー名を確認します。Claude Code は、`claude mcp list` の出力と `/mcp` に警告を表示し、値を表示せずに該当フィールドの名前を示します（例: `Leading or trailing whitespace in: headers.Authorization`）。Claude Code は空白を削除せず、記述されたとおりの値を使用するため、設定を編集して空白を削除してください。
* **複数のスコープでの同じ名前**: 同じサーバー名を異なるエンドポイントで複数の[スコープ](#mcp-installation-scopes)に定義すると、Claude Code は `claude mcp list` の出力と `/mcp` で競合について警告します。Claude Code は OAuth サインインをエンドポイントごとに保存するため、あるプロジェクトで読み込まれる定義を認証しても、別の定義が読み込まれるプロジェクトでは別途サインインする必要があります。使用したいエンドポイントを残し、他のものは `claude mcp remove <name> --scope <scope>` で削除してください。警告では、Claude Code は各スコープのエンドポイントを設定に記述されたとおりに、[`${VAR}` 参照](#environment-variable-expansion-in-mcp-json)を展開せずに引用するため、API キーなどの解決済みの値が表示されることはありません。
* **予約された名前**: Claude Code は、`workspace`、`claude-in-chrome`、`computer-use`、`Claude Preview`、`Claude Browser` など、組み込みサーバーの名前を予約しています。設定で予約された名前のサーバーを定義すると、Claude Code は読み込み時にそれをスキップし、名前の変更を求める警告を表示します。`claude mcp add` は予約された名前をエラーで拒否します。`Claude Preview` と `Claude Browser` はどちらも、[Claude Code デスクトップアプリのプレビューペイン](https://code.claude.com/docs/ja/desktop.md#preview-your-app)が使用する組み込みサーバーの名前です。
* **環境変数の欠落**: サーバーの設定内の [`${VAR}` 参照](#environment-variable-expansion-in-mcp-json)が、設定されておらず `:-default` もない変数を指している場合、Claude Code は `claude mcp list` の出力と `/mcp` でその変数名を示して警告し、`${VAR}` のテキストを展開しないままサーバーを読み込みます。変数を設定するか、`${VAR:-default}` フォールバックを追加してください。リモートサーバーの `url` と `headers` では、一部の認証情報変数は、警告なしで代わりに[空として読み取られます](#credential-variables-that-read-as-empty)。

#### ツールの利用可否

`/mcp` パネルには、接続されている各サーバーの横にツール数が表示され、tools 機能をアドバタイズしているのにツールを公開していないサーバーには警告が表示されます。

##### クラウドセッションでのツール数

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)で `3 of 13 tools available` のようなカウントが表示される場合、Claude は残りの 10 個を使用できないことを意味します。次のような原因を確認してください。

* **リポジトリの `.claude/settings.json` にある拒否ルールが、ツールまたはそのサーバー全体を指定している**: [セッションがそのファイルを読み取る](https://code.claude.com/docs/ja/settings.md#settings-in-cloud-sessions)場合は、その[ルール](https://code.claude.com/docs/ja/permissions.md#mcp)を削除します
* **ツールの完全な名前が 128 文字を超えている**: [長すぎる名前の場合の手順](https://code.claude.com/docs/ja/errors.md#mcp-tool-name-over-128-characters)に従います
* **サーバーがツールを Claude 向けではなく自身のインターフェース向けに一覧表示している**: サーバーを管理している場合は、ツールの `_meta.ui.visibility` に `model` を追加して、Claude にツールを提供します。それ以外の場合は、修正するものはありません。

##### まだ接続中のサーバーのツール

リクエストに、バックグラウンドでまだ接続中のサーバーのツールが必要な場合、Claude は続行する前にそのサーバーを待ちます。待機の方法は設定によって異なります。

* **[ツール検索](#scale-with-mcp-tool-search)あり（デフォルト）**: 待機は `ToolSearch` 呼び出しの中で行われます。
* **ツール検索なし**: Claude は代わりに `WaitForMcpServers` ツールを使用します。ツール検索のない設定には、`ENABLE_TOOL_SEARCH=false` や、Google Cloud の Agent Platform 上の Claude Opus 4.5、Claude Sonnet 4.5、Claude Haiku 4.5 より前のモデルが含まれます。`ANTHROPIC_BASE_URL` ゲートウェイについては、[LLM ゲートウェイ経由のツール検索](#tool-search-through-a-gateway)を参照してください。
* **Microsoft Foundry の [Azure でホストされるデプロイ](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)の場合**: Claude Code はデプロイのサーバー側での拒否を API からしか検出できないため、Claude は `WaitForMcpServers` ではなくツール検索のパスで開始します。Claude Code がそのデプロイを[事前読み込み](#scale-with-mcp-tool-search)に切り替えた後は、接続を完了したサーバーのツールが Claude の次のリクエストで利用可能になります。

ツール検索が有効な場合、Claude の作業中にサーバーが接続を完了すると、Claude Code は同じターン内の次のリクエストで、そのサーバーのツール名を Claude に一覧表示します。これにより Claude は、ユーザーの次のメッセージを待たずにそれらのツールを検索して呼び出すことができます。

セッションを再開した後、ツールの MCP サーバーがまだ接続中であっても、Claude は保存された会話にあるツールを呼び出すことができます。サーバーが最初の接続試行中である間、Claude Code は呼び出しを最大 10 秒間保留し、ツールが利用可能になった時点で実行します。時間内にサーバーが接続しない場合、呼び出しは `No such tool available` [ツールエラー](https://code.claude.com/docs/ja/errors.md#no-such-tool-available)で失敗します。

### サーバーを削除せずに無効にする

`/mcp` パネルでサーバーをオフに切り替えると、設定を失わずに、Claude Code がそのサーバーに接続するのを止められます。Claude Code は引き続き `/mcp` にサーバーを一覧表示し、無効としてマークします。

サーバーを切り替えると、Claude Code は選択内容をプロジェクトごとに `~/.claude.json` に記録します。記録先は、互いに重ならないサーバーのセットを対象とする 2 つのリストのいずれかです。

* `disabledMcpServers`: ユーザーが設定したサーバー、プラグインサーバー、組織が[管理設定を通じて提供する](https://code.claude.com/docs/ja/managed-mcp.md#provide-servers-through-managed-settings)サーバー、Claude Code が[自身で取得する](#how-connectors-reach-claude-code) claude.ai コネクタ、およびデフォルトでオンの組み込みサーバーのためのオプトアウトリストです。Claude Code は、ここに記載したサーバーには接続しません。[claude.ai コネクタを無効にする](#disable-claude-ai-connectors)で説明しているプロジェクトごとの `/mcp` トグルで claude.ai コネクタを無効にすると、Claude Code はそれを表示名（例: `claude.ai Slack`）でこのリストに書き込みます。
* `enabledMcpServers`：`computer-use` など、デフォルトでオフの組み込みサーバーを対象とするオプトインリストです。`computer-use` をオンにするには、[コンピューター使用を有効にする](https://code.claude.com/docs/ja/computer-use.md#enable-computer-use)を参照してください。

Claude Code は各サーバーについて 2 つのリストのうちちょうど 1 つを参照するため、どちらのリストも他方を上書きしません。通常のサーバーを `enabledMcpServers` に追加したり、デフォルトでオフの組み込みサーバーを `disabledMcpServers` に追加したりした場合、Claude Code はそのエントリを無視します。

`disabledMcpServers` と `enabledMcpServers` は、プロジェクトの `.mcp.json` ファイルで定義されたサーバーの承認を制御する [`enabledMcpjsonServers`](https://code.claude.com/docs/ja/settings-reference#enabledmcpjsonservers) および [`disabledMcpjsonServers`](https://code.claude.com/docs/ja/settings-reference#disabledmcpjsonservers) とは無関係です。

### MCP クライアントランタイム

Claude Code は、2 つのクライアントランタイムのいずれかを通じて MCP サーバーに接続します。v1 ランタイムは MCP TypeScript SDK 1.x 上に構築されています。v2 ランタイムは同じコードを [MCP TypeScript SDK 2.0](https://ts.sdk.modelcontextprotocol.io/v2/) 上で動かしたもので、MCP プロトコルリビジョン 2026-07-28 が追加されています。このページの残りの部分は、セクションで v2 ランタイムと明記されている場合を除き、両方のランタイムに適用されます。

Claude Code は起動するたびにランタイムを選択し、終了するまでそれを維持します。[機能フラグを取得する](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)セッションでは、Claude Code v2.1.232 以降で v2 ランタイムを使用します。

機能フラグを取得しない次のセッションでは、Claude Code v2.1.274 以降でデフォルトで v2 ランタイムを使用します。

* Amazon Bedrock、Claude Platform on AWS、Google Cloud の Agent Platform、または Microsoft Foundry 上のセッション（Claude Code を組み込むホストプラットフォームが [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/ja/env-vars) を設定している場合を除く）
* [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)経由でサインインしたセッション
* `DISABLE_TELEMETRY` などを使って、テレメトリまたは機能フラグの取得をオフにしたセッション

v2 では、Claude Code はさらに次のことを行います。

* HTTP、stdio、claude.ai コネクタのサーバーに新しいリビジョンをサポートしているかどうかを問い合わせ、サポートしているサーバーではそれを使用します。これには、クラウドセッションと [Remote Control](https://code.claude.com/docs/ja/remote-control.md) セッションのコネクタも含まれます。その他のすべてのサーバーには、v1 と同じように接続します。
* 新しいリビジョンのサーバーから、[開いたまま保持するストリーム](#notification-streams-on-the-v2-runtime)を介して `list_changed` 通知を受信します。
* 新しいリビジョンで接続する[チャネル](#push-messages-with-channels)サーバーは登録しません。そのリビジョンではチャネルメッセージを伝送できないためです。
* 認可レスポンスで予期しない発行者が示された [MCP OAuth サインイン](#authenticate-with-remote-mcp-servers)を失敗させます。
* [MCP OAuth](#authenticate-with-remote-mcp-servers) の認証情報を、HTTPS で提供されるトークンエンドポイント、または `localhost`、`*.localhost`、`127.0.0.1`、`::1` にあるトークンエンドポイントにのみ送信します。それ以外の場所（ローカルネットワーク上のデバイスなど）でトークンエンドポイントが `http://` を使用しているサーバーでは、サインインが失敗します。[Refusing to send credentials to non-https token endpoint](https://code.claude.com/docs/ja/errors.md#refusing-to-send-credentials-to-non-https-token-endpoint) を参照してください。

Anthropic は、Claude Code が取得する機能フラグによって、特定のサーバーを以前のプロトコルのままにしたり、そのストリームから外したりすることがあります。ランタイムを自分で選択するには、[`MCP_SDK_GENERATION`](https://code.claude.com/docs/ja/env-vars) を `v1` または `v2` に設定します。

Claude Code がサーバーに新しいリビジョンについて問い合わせるかどうかを決めるには、[`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/ja/env-vars) を `auto` または `legacy` に設定します。この変数が未設定の場合、Claude Code は、たとえば問い合わせた際にサーバーが終了した後などに、stdio サーバーへの問い合わせを 7 日間スキップすることがあります。アップグレードしたサーバーにより早く問い合わせるようにするには、`auto` を設定します。

### ツールの動的な更新

MCP サーバーは、接続中に提供するツール、プロンプト、またはリソースを変更し、`list_changed` 通知を送信できます。通知が届くと、次のようになります。

* **対話型ターミナルセッションでは**、Claude Code はそのサーバーから更新された一覧を取得するため、再接続する必要はありません。
* **`-p` フラグを使用した[非対話モード](https://code.claude.com/docs/ja/headless.md)と [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) では**、Claude Code はこれらの通知に対してツール一覧のみを更新します。

更新リクエストが失敗した場合、Claude Code は後の更新が成功するまで、以前に検出したサーバーのツール、プロンプト、リソースを保持します。

#### v2 ランタイムでの通知ストリーム

[v2 ランタイム](#mcp-client-runtimes)では、Claude Code は新しいプロトコルリビジョンのサーバーからの `list_changed` 通知を、開いたまま保持するストリームを介して受信します。ストリームが閉じると、Claude Code はそれを再度開きますが、2 つの制限があります。

* **ストリームが 10 秒以内に再び閉じる場合**: Claude Code は最大 3 回まで再度開き、その後はその接続について再オープンを停止します。
* **ストリームが 10 秒より長く開いたままになった後に閉じる場合**（サーバーレスホストへのストリームでよくあるケース）: 1 時間に 5 回再度開いた後、Claude Code は次の再オープンまで約 6 時間待機します。

ストリームが再度開かれるまでは、サーバーから最後に取得したツール、プロンプト、リソースが保持されます。変更をより早く反映するには、`/mcp` からサーバーに再接続してください。

### 自動再接続

Claude Code は、セッション中に切断されたリモートサーバーに再接続し、一時的なエラーの後に HTTP または SSE サーバーの最初の接続を再試行します。stdio サーバーについては、[終了した、または起動に失敗した stdio サーバー](#stdio-servers-that-exit-or-fail-to-start)を参照してください。

#### リモートサーバーのセッション中の切断

Claude Code はまず、切断されたリモートサーバーへの再接続を指数バックオフで最大 5 回試みます。遅延は 1 秒から始まり、毎回 2 倍になります。

* **対話型セッションの場合**: Claude Code が再接続している間、`/mcp` はサーバーを保留中として表示します。5 回の試行が失敗すると、Claude Code はサーバーを失敗としてマークするか、サーバーが再び認可を必要とする場合は認証が必要としてマークします。失敗したサーバーは `/mcp` から再接続してください。

  `/mcp` が失敗したサーバーを `retrying` と表示している場合は、待つことができます。Claude Code は最大で約 1 日再試行を続けることがあります。再試行を止めるには、`/mcp` から[プロジェクトでそのサーバーを無効に](#disable-a-server-without-removing-it)してください。
* **[`claude -p`](https://code.claude.com/docs/ja/headless) の実行と [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) セッションの場合**: Claude Code は同じ 5 回の試行を行いますが、それを表示する `/mcp` パネルはありません。5 回すべてが失敗した場合、実行はサーバーのツールなしで続行されます。
  * **5xx レスポンスやタイムアウトなどの一時的なエラーの後**: Claude Code は HTTP または SSE サーバーの再試行をバックグラウンドで続けます。再試行は最大約 30 分、一部のサーバーでは約 1 日続き、接続されるとサーバーのツールが再び利用可能になります。

    それまでは、Agent SDK セッションは[ステータス](https://code.claude.com/docs/ja/agent-sdk/mcp.md#error-handling) `failed` を報告し、コードから[サーバーに再接続](https://code.claude.com/docs/ja/agent-sdk/mcp.md#error-handling)できます。`claude -p` で再接続するには、実行をやり直してください。
  * **サーバーが[再度サインインを求めている](#authenticate-with-remote-mcp-servers)場合**: Agent SDK セッションは、サーバーのステータスを `needs-auth` として報告します。`claude mcp list` にサーバーが表示される場合は、シェルで [`claude mcp login <name>`](#authenticate-from-the-command-line) を使ってサインインします。その後、実行をやり直すか、Agent SDK のコードから[サーバーに再接続](https://code.claude.com/docs/ja/agent-sdk/mcp.md#error-handling)します。

#### 最初の接続の失敗

HTTP または SSE サーバーの最初の接続が、5xx レスポンス、接続拒否、タイムアウトなどの一時的なエラーで失敗した場合、Claude Code は最大 3 回再試行します。それでも接続が失敗する場合、Claude Code はサーバーを失敗としてマークします。

これらの再試行は、次の場合には適用されません。

* stdio サーバーの最初の接続。再試行するには、[終了した、または起動に失敗した stdio サーバー](#stdio-servers-that-exit-or-fail-to-start)を参照してください
* WebSocket サーバーの最初の接続。対話型ターミナルセッションで再試行するには、`/mcp` のサーバーのメニューから **Reconnect** を選択します
* 認証エラーまたは not-found エラー。解決には設定の変更が必要なためです。[`headersHelper`](#use-dynamic-headers-for-custom-authentication) がサーバーの `Authorization` ヘッダーの唯一のソースである場合、Claude Code は試行ごとにヘルパーを再実行して新しい認証情報を取得できるため、認証エラーであっても再試行します

#### 終了した、または起動に失敗した stdio サーバー

次の表は、対話セッション、`claude -p` の実行、または Agent SDK セッションで、stdio サーバーが終了したり起動に失敗したりした場合の動作を示しています。

| Claude Code の実行方法 | セッション中にサーバーのプロセスが終了した場合 | サーバーの最初の接続が失敗した場合 |
| - | - | - |
| 対話型セッション | Claude Code はサーバーを失敗としてマークします。再び起動するには、`/mcp` のサーバーのメニューから **Reconnect** を選択します | Claude Code はサーバーを失敗としてマークします。再び起動するには、`/mcp` のサーバーのメニューから **Reconnect** を選択します |
| `claude -p` の実行 | Claude Code は、次に Claude がサーバーのツールのいずれかを呼び出したときにサーバーを再び起動し、サーバーが接続されると呼び出しが実行されます | 実行はサーバーのツールなしで続行されます。Claude Code に接続を再試行させるには、実行をやり直してください。プラグインがサーバーを提供している場合、新しい実行では失敗後 15 分間接続がスキップされるため、先にその時間待つか、[より早く再試行](https://code.claude.com/docs/ja/errors.md#skipping-connection-recent-failure-cached)してください |
| Agent SDK セッション | Claude Code は、次に Claude がサーバーのツールのいずれかを呼び出したときにサーバーを再び起動し、サーバーが接続されると呼び出しが実行されます | セッションはサーバーのツールなしで続行されます。コードから[サーバーに再接続](https://code.claude.com/docs/ja/agent-sdk/mcp.md#error-handling)できます |

#### 検出リクエストの失敗

サーバーが接続された後、Claude Code は `tools/list`、`prompts/list`、`resources/list` などの機能検出リクエストをサーバーに送信します。一時的なネットワークエラーまたはサーバーエラーの後、Claude Code はこれらのリクエストを短いバックオフで最大 3 回再試行します。認証エラー、4xx レスポンス、リクエストのタイムアウトは再試行しません。

#### 失敗したサーバーを自分で再試行する

失敗したサーバーや認証が必要なすべてのサーバーを再試行するには、対話型ターミナルセッションの Claude Code プロンプトで `/mcp reconnect all` を実行します。これには Claude Code v2.1.284 以降が必要です。それより前のバージョンでは `MCP server "all" not found` と出力されます。

#### サーバーの失敗を Claude が知る方法

接続に失敗した設定済みサーバーについて Claude Code が Claude に伝えるかどうかは、デフォルトでオンになっている[ツール検索](#scale-with-mcp-tool-search)によって異なります。

* ツール検索ありの場合、Claude Code はどのサーバーが失敗したかとその接続エラーを Claude に伝えるため、Claude は応答で接続の失敗を報告します。Claude Code は、一致するツールが見つからない `ToolSearch` の結果にも同じ情報を含めます。
* [ツール検索のない設定](#configure-tool-search)では、Claude Code は失敗したサーバー接続を Claude に報告しません。

### チャネルでメッセージをプッシュする

MCP サーバーは、セッションに直接メッセージをプッシュすることもでき、これにより Claude は CI の結果、監視アラート、チャットメッセージなどの外部イベントに反応できます。公式にサポートされているチャネルを使用するには[チャネル](https://code.claude.com/docs/ja/channels.md)を、独自のチャネルを作成するには[チャネルリファレンス](https://code.claude.com/docs/ja/channels-reference.md)を参照してください。

[v2 ランタイム](#mcp-client-runtimes)では、MCP プロトコルリビジョン 2026-07-28 をネゴシエートしたチャネルサーバーはチャネルメッセージを配信できないため、Claude Code はそれをチャネルとして登録しません。そのリビジョンをサポートしていないチャネルサーバーは、以前のハンドシェイクで接続し、これまでどおり登録されます。

Claude Code は、デフォルトで stdio サーバーにそのリビジョンを問い合わせます。stdio チャネルサーバーを以前のハンドシェイクのままにするには、[`MCP_PROTOCOL_NEGOTIATION`](https://code.claude.com/docs/ja/env-vars) を `legacy` に設定します。これにより、すべてのサーバーが以前のハンドシェイクのままになります。

> [!TIP]
>
> ヒント:
>
> * `-s` または `--scope` フラグを使用して、設定の保存場所を指定します。
>   * `local`（デフォルト）: 現在のプロジェクトで自分だけが利用可能
>   * `project`: `.mcp.json` ファイルを介してプロジェクトの全員と共有
>   * `user`: すべてのプロジェクトで自分が利用可能
> * `-e` または `--env` フラグで環境変数を設定します（例: `-e KEY=value`）
> * `--transport` フラグと `--header` フラグは、短縮形の `-t` と `-H` も受け付けます
> * `MCP_TIMEOUT` 環境変数を使用して、MCP サーバーの起動タイムアウトを設定します（例: `MCP_TIMEOUT=10000 claude` は 10 秒のタイムアウトを設定します）
> * サーバーの `.mcp.json` エントリにミリ秒単位の `timeout` フィールドを追加して、サーバーごとのツール実行タイムアウトを設定します（例: 10 分の場合は `"timeout": 600000`）。これは、そのサーバーに対してのみ `MCP_TOOL_TIMEOUT` 環境変数を上書きします
> * ツール出力のサイズの制限については、[MCP の出力の制限と警告](#mcp-output-limits-and-warnings)を参照してください
> * OAuth 2.0 認証を必要とするリモートサーバーでの認証には、`/mcp` を使用します

### MCP サーバーからのイベントをサブスクライブする

接続されたサーバーがビルドの完了などの MCP イベントを提供している場合、Claude はそのイベントをサブスクライブし、イベントが届いたときに作業を開始できます。

> [!WARNING]
>
> MCP イベントはパブリックベータであり、変更される可能性があります。問題が発生した場合は、[issue を作成](https://github.com/anthropics/claude-code/issues)してください。
>
> 信頼できるサーバーからのイベントのみをサブスクライブしてください。イベントには、他のリスクに加えて、Claude を操作するために他者が書いたテキスト（[プロンプトインジェクション](https://code.claude.com/docs/ja/security.md#protect-against-prompt-injection)と呼ばれます）が含まれている可能性があります。Claude は、ユーザーが離席している間に、現在の権限でイベントに基づいて行動することがあります。

MCP イベントには Claude Code v2.1.345 以降が必要です。イベントをサブスクライブするには、次のセットアップを使用します。

* **アカウント**: Pro、Max、または Ultra プランでの claude.ai サインイン
* **セッション**: [Code Mode](https://code.claude.com/docs/ja/code-mode.md) がオフのローカルの対話型ターミナルセッション
* **接続**: [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を使用せず、[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオン
* **モデル**: [auto モードをサポートする](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)モデル
* **サーバー**: `claude mcp add` や `.mcp.json` などで Claude Code に追加した、[プロトコルリビジョン 2026-07-28](#mcp-client-runtimes) の HTTP または stdio サーバー。[claude.ai コネクタ](#use-mcp-servers-from-claude-ai)はまだサポートされていません

[`bypassPermissions`](https://code.claude.com/docs/ja/permission-modes#skip-all-checks-with-bypasspermissions-mode) や [`dontAsk`](https://code.claude.com/docs/ja/permission-modes#allow-only-pre-approved-tools-with-dontask-mode) など、一部の権限モードでは Claude はサブスクライブできません。

イベントをオンにするには、この変数を設定した状態でシェルから Claude Code を起動します。

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> $env:CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS = "1"
> claude
> ```

サブスクライブできる MCP イベントを Claude に尋ねます。次に、`Subscribe to build.finished for the main branch` のようにイベントを 1 つ指定し、権限プロンプトを承認します。Claude にイベント用のツールがない場合は、このセクションの冒頭にある要件を確認してください。要件を満たしている場合は、Code Mode をオフに保つために `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` も `0` に設定し、新しいセッションを開始してください。

サブスクリプションを停止するには、Claude に停止を依頼するか、[`/tasks`](https://code.claude.com/docs/ja/commands#all-commands) を実行してサブスクリプションを選択し、`x` を押します。Claude Code を終了するか `/clear` を実行した場合も、サブスクリプションは終了します。サブスクライブ時に [Remote Control](https://code.claude.com/docs/ja/remote-control.md) がオンになっている場合、サブスクリプションは最長 30 分で終了します。

### MCP ツール呼び出しの時間制限

MCP ツール呼び出しの実行時間を制限するには、ミリ秒単位で値を設定します。

* **サーバーごと**: そのサーバーの設定エントリに 1000 以上の `timeout` を追加します。これは、サーバーが進捗を報告している間も含めて呼び出し全体の上限となり、`MCP_TOOL_TIMEOUT` を上書きします
* **全サーバー共通**: [`MCP_TOOL_TIMEOUT`](https://code.claude.com/docs/ja/env-vars) を設定します。この変数が未設定の場合、制限は約 28 時間です
* **アイドル状態の呼び出し**: [`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`](https://code.claude.com/docs/ja/env-vars) を設定するか、アイドル制限をなくすには `0` を使用します。デフォルトでは、応答や進捗のない呼び出しは、stdio サーバーでは 30 分後、HTTP、SSE、WebSocket、および [claude.ai コネクタ](#use-mcp-servers-from-claude-ai)サーバーでは 5 分後に失敗します。サーバーにそれより長い `timeout` を設定した場合、その呼び出しはその時間までアイドル状態を続けられます。IDE および SDK のインプロセスサーバーにはアイドル制限はありません

HTTP、SSE、または claude.ai コネクタのサーバーに、各リクエストへの応答を開始するまでにデフォルトの 60 秒より長い時間を与えるには、[`MCP_TIMEOUT`](https://code.claude.com/docs/ja/env-vars) またはサーバーの `timeout` フィールドを `60000` より大きく設定します。

### 長いツール呼び出しの自動バックグラウンド化

メインの会話内で 2 分を超えて実行される MCP ツール呼び出しは、バックグラウンドタスクに移行します。Claude は作業を続け、呼び出しが終了したときに結果を受け取ります。[Code Mode](https://code.claude.com/docs/ja/code-mode.md) では、コードからの呼び出しは、コードが結果を受け取れるように、バックグラウンドタスクになるまで最大 10 分間待機します。

タスクを追跡または停止するには、[`/tasks`](https://code.claude.com/docs/ja/commands#all-commands) を実行します。停止した場合、Claude は結果を受け取りませんが、サーバーが作業を完了させる可能性はあります。タスクはセッションを終了すると終了します。リモートサーバー上の [MCP タスク](#mcp-tasks-that-run-on-the-server)は実行を続けます。

次の環境変数で、自動バックグラウンド化を変更したりオフにしたりできます。

* **しきい値を変更する**: [`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/ja/env-vars) をミリ秒単位で設定します。値を下げても、Code Mode でのコードからの呼び出しは引き続き最大 10 分間待機します
* **オフにする**: その変数を `0` に設定します
* **[バックグラウンドコマンド](https://code.claude.com/docs/ja/tools-reference.md#background-commands)とあわせてオフにする**: [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/ja/env-vars) を `1` に設定します

次の呼び出しはバックグラウンドに移行しません。

* [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)からの呼び出し（[クラウドでの MCP タスク](#mcp-tasks-in-the-cloud)を除く）
* IDE サーバーへの呼び出し
* [非対話モード](https://code.claude.com/docs/ja/headless.md)での呼び出し（`CLAUDE_AUTO_BACKGROUND_TASKS` が `1` に設定されている場合を除く）
* [elicitation ダイアログ](#respond-to-mcp-elicitation-requests)が開いている呼び出し（ダイアログを閉じるまで）

### サーバー上で実行される MCP タスク

MCP タスクとは、レポートのエクスポートやビルドなど、MCP サーバーが [MCP tasks 拡張](https://modelcontextprotocol.io/extensions/tasks/overview)を使って自ら実行する長時間のジョブです。メイン会話では、サーバーがジョブを受け付けた時点で Claude のツール呼び出しが返るため、[Claude を待機させない](#make-claude-wait-for-the-result-of-an-mcp-task)限り、Claude は作業を続けます。

その間、フッターには `1 MCP task` のような数が表示され、Claude Code はタスクのステータスを確認して追跡します。

> [!NOTE]
>
> MCP タスクには Claude Code v2.1.304 以降が必要です。[呼び出しが MCP タスクになるための要件](#requirements-for-mcp-tasks)に、タスクを利用できるセッションとサーバーが記載されています。

#### MCP タスクを停止する、またはその結果を取得する

実行中のタスクを停止するには、[`/tasks`](https://code.claude.com/docs/ja/commands#all-commands) でタスクを選択して `x` を押すか、Claude に停止を依頼します。Claude Code はタスクの追跡を恒久的に停止し、サーバーにキャンセルを求めますが、サーバーがタスクを完了することもあります。キャンセルリクエストを送信できるように、切断されたサーバーは先に `/mcp` から再接続してください。

タスクが終了すると、次のような行がトランスクリプトに表示されます。

```text theme={null}
MCP task <server task id> (<server>/<tool>) completed.
```

結果は Claude に尋ねてください。ターミナルセッションで[サブエージェントの呼び出し](#requirements-for-mcp-tasks)がタスクになった場合、サブエージェントは結果を待ちます。

#### MCP タスクからの質問に回答する

実行中のタスクは、入力を求めるために [elicitation ダイアログ](#respond-to-mcp-elicitation-requests)を開くことがあります。`/tasks` が開いている場合は、ダイアログを表示するために閉じてください。

[結果を待つ](#make-claude-wait-for-the-result-of-an-mcp-task)よう Claude を設定している場合を除き、後で回答するにはダイアログで `Esc` を押します。質問を再度開くには、`/tasks` を実行し、タスクの詳細を開いて `Enter` を押します。後で回答するには Claude Code v2.1.324 以降が必要です。

対話型ターミナルセッション以外では、一部のセッションでタスクがキャンセルされるため、回答できるかどうかを確認してください。

* **[`claude -p`](https://code.claude.com/docs/ja/headless) の実行と Agent SDK セッション**: Claude Code は、[`Elicitation` フック](https://code.claude.com/docs/ja/hooks#elicitation)を実行したり Agent SDK の `onElicitation` コールバックを呼び出したりすることなく、サーバーにタスクのキャンセルを求めます
* **VS Code とローカルのデスクトップアプリのセッション**: [VS Code とデスクトップアプリでの MCP タスク](#mcp-tasks-in-vs-code-and-desktop)を参照してください
* **クラウドセッションと claude.ai チャット**: [クラウドで MCP タスクの質問に回答する](#mcp-task-questions-in-the-cloud)を参照してください

#### MCP タスクの実行中に終了、クリア、または再開する

次の表は、セッションを離れる、バックグラウンド化する、またはセッションに戻るときに、実行中のタスクがどうなるかを示しています。

| 状況 | タスクに起こること | できること |
| - | - | - |
| `/clear` または `/branch` を実行するか、[バックグラウンドで実行中](https://code.claude.com/docs/ja/sessions.md#resume-a-running-background-session)ではない別のセッションに `/resume` する | Claude Code が開いている間は、結果は現在の会話に届きます | 終了後は、タスクが開始されたセッションを `claude --resume` します |
| セッションをバックグラウンド化せずに Claude Code を終了する | リモートサーバーのタスクは実行を続けます | 先に `/tasks` で停止するか、後で同じセッションを再開します |
| [セッションをバックグラウンド化](https://code.claude.com/docs/ja/agent-view.md#send-the-session-to-the-background)し、[Claude を待機させて](#make-claude-wait-for-the-result-of-an-mcp-task)いない | 現在のメイン会話で開始されたタスクは、サーバーがリモートで、`headers` も [`headersHelper`](#use-dynamic-headers-for-custom-authentication) も設定されていない場合、バックグラウンドセッションに移ります。Claude Code v2.1.330 以降が必要です | タスクが移った場合は、[バックグラウンドセッションにアタッチ](https://code.claude.com/docs/ja/agent-view.md#attach-to-a-session)して Claude に結果を尋ねます |
| タスクを持ち、バックグラウンドで実行中ではないセッションに対話的に戻る: `claude --resume`、`claude --continue`、または `/resume` | サーバーが接続されると Claude Code はタスクの追跡を再開し、その間にタスクが完了していてサーバーがまだそれを把握していれば、Claude は結果を受け取ります | サーバーの名前と接続設定を変更しないでください |
| 新しいセッションを開始する、`--fork-session` を使用する、またはワンショットの `claude -p "<prompt>"` の実行で再開する | そのセッションまたは実行はタスクを追跡しません | タスクを持つセッションにアタッチするか、そのセッションを対話的に、または `--input-format stream-json` で再開します |

MCP タスクが stdio サーバー上で実行されている場合は、サーバーのドキュメントにサーバーの停止後もタスクが継続すると記載されている場合を除き、終了する前にタスクを完了させるか `/tasks` で停止してください。stdio サーバーのプロセスは Claude Code の終了時に停止します。

#### 呼び出しが MCP タスクになるための要件

クラウドについては、[クラウドセッションと claude.ai チャットでの MCP タスク](#mcp-tasks-in-the-cloud)を参照してください。それ以外では、ツール呼び出しが MCP タスクになるのは、次のすべての条件を満たす場合のみです。それでも、タスクを開始するかどうかはサーバーが呼び出しごとに判断します。

* サーバーがタスクをサポートしており、[プロトコルリビジョン 2026-07-28](#mcp-client-runtimes) で接続された HTTP、stdio、または claude.ai コネクタのサーバーである
* Anthropic が、使用しているセッションの種類で MCP タスクを有効にしている:
  * ターミナル CLI セッション、[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) セッション、[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) の実行では、v2.1.304 以降で有効です
  * VS Code 拡張機能とデスクトップアプリのローカルセッションについては、[VS Code とデスクトップアプリでの MCP タスク](#mcp-tasks-in-vs-code-and-desktop)を参照してください
* Amazon Bedrock 上の場合やテレメトリをオフにしている場合など、[機能フラグの取得がオフ](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)の場合は、Claude Code v2.1.317 以降の対話型ターミナルセッションが必要です
* 呼び出しが次のいずれかから行われている:
  * メイン会話
  * メイン会話が開始した、[フォーク](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)ではない[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)で、v2.1.331 以降の、[機能フラグを取得する](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)対話型ターミナルセッション内のもの。サーバーは、[サブエージェント自身のファイルで定義された](https://code.claude.com/docs/ja/sub-agents.md#scope-mcp-servers-to-a-subagent)ものであってはなりません
* セッションが対話型であるか、または [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) セッションもしくは `--input-format stream-json` を読み取る `claude -p` の実行で、次の条件を満たしている:
  * [`CLAUDE_AUTO_BACKGROUND_TASKS`](https://code.claude.com/docs/ja/env-vars) が `1`
  * `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` が `1` ではない
  * `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` が `0` ではない

Agent SDK または stream-json セッションでタスクの結果を取得するには、[タスクが終了するまで](https://code.claude.com/docs/ja/headless.md#mcp-work-when-a-non-interactive-run-ends)セッションの入力を開いたままにしてください。

#### VS Code とデスクトップアプリでの MCP タスク

MCP タスクは、[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)とローカルの[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)セッションで動作する場合があります。どちらでも、Claude Code v2.1.331 以降と、[機能フラグを取得する](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)セッションが必要です。デスクトップアプリの [claude.ai コネクタ](#use-mcp-servers-from-claude-ai)の場合は、[Claude Desktop v18.57950.2 以降](https://code.claude.com/docs/ja/desktop.md#check-your-version)も必要です。

ローカルのデスクトップアプリセッションで claude.ai コネクタのタスクが質問してきた場合は、表示されるカードで回答します。そのセッションで質問をまったく表示できない場合、アプリはコネクタのサーバーにタスクのキャンセルを求めます。

次の場合は、ターミナルセッションを使用してください。

* **`claude_desktop_config.json` のサーバー**：タスクを使用できないため、先に [CLI に追加](#installing-mcp-servers)してください
* **質問をするタスク（デスクトップアプリでの claude.ai コネクタのタスクを除く）**：リクエストを受け入れる [`Elicitation` フック](https://code.claude.com/docs/ja/hooks#elicitation)を設定している場合を除き、拒否した場合、またはフォームやプロンプトが開かない場合に、Claude Code はサーバーにタスクのキャンセルを求めます。次の場合は、ターミナルなしで回答できます：
  * **VS Code**: Claude Code v2.1.346 以降ではフォームが開くことがあります
  * **デスクトップアプリ**: Claude がまだメッセージに応答している間にタスクが質問した場合、プロンプトが開くことがあります

サーバーがジョブを受け付けると、VS Code の [`/tasks`](https://code.claude.com/docs/ja/vs-code-guide#monitor-background-processes) またはデスクトップアプリの [**Background tasks** ペイン](https://code.claude.com/docs/ja/desktop.md#watch-background-tasks)でタスクを確認したり停止したりできます。Claude が呼び出しを待っている間に行が表示されない場合、またはツールが失敗する場合は、次の原因を確認してください。

* **`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` が `0`、または `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` が `1`**: たとえば [`settings.json`](https://code.claude.com/docs/ja/settings) の `env` からそれを削除し、新しいセッションを開始します
* **Claude Code が v2.1.331 より前**: [VS Code](https://code.claude.com/docs/ja/vs-code-troubleshooting.md#a-button-or-command-is-missing) または[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md#claude-code-version-in-the-code-tab)でバージョンを確認してから、拡張機能またはアプリを更新して新しいセッションを開始します。最新の更新でもそれより前のバージョンが含まれている場合は、更新で v2.1.331 以降が提供されるまでターミナルセッションを使用してください。
* **アップデート後の最初のセッション**: そのセッションでは MCP タスクが[利用できない場合がある](https://code.claude.com/docs/ja/env-vars.md#first-session-after-an-install-or-upgrade)ため、別のセッションを開始します

これらを確認しても呼び出しがタスクにならない場合は、ターミナルセッションを使用してください。そこでもタスクにならない場合は、[呼び出しが MCP タスクになるための要件](#requirements-for-mcp-tasks)を参照してください。

#### クラウドセッションと claude.ai チャットでの MCP タスク

MCP タスクは、[プロトコルリビジョン 2026-07-28](#mcp-client-runtimes) でタスクをサポートしている [claude.ai コネクタ](#use-mcp-servers-from-claude-ai)を使って、クラウドで動作します。ツール呼び出しは、次の場所でタスクになることがあります。

* Anthropic がホストする環境で自分で開始した[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)
* 自分で作成し、Anthropic がホストする環境で実行する Claude Code の[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)
* メッセージボックスの **Cowork** オプションで開始し、[クラウドで実行される](https://support.claude.com/en/articles/15811196-what-to-expect-with-claude-cowork-in-the-cloud)新しいセッション
* Pro、Max、Ultra、Team、Enterprise プランの[統合された Claude エクスペリエンス](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)での新しいチャット

既存のチャットのすべてでタスクが利用できるわけではありません。タスクとしてのみ動作するツールがチャットや Cowork セッションで失敗した場合は、新しいチャットやセッションで試してください。新しいチャットやセッションでも失敗する場合は、ターミナルセッションからツールを実行してください。

次の場所では、一部のアカウントでのみ MCP タスクを利用できます。

* Free プランの統合された Claude エクスペリエンスでの新しいチャット
* チャットまたは Cowork から[スケジュールした定期的な作業](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork)

設定でアカウントの MCP タスクをオンにすることはできません。タスクとしてのみ動作するツールがこれらの場所のいずれかで失敗する場合は、有料プランのターミナルセッションから実行してください。

クラウドセッションでは、`.mcp.json` やプラグインのサーバーではタスクを利用できないため、タスクとしてのみ動作するツールはサーバーのエラーを返します。代わりに、リモートサーバーをコネクタとして追加してください。

次のような場合はタスクなしの呼び出しになると想定し、タスクが必要なツールはターミナルセッションから実行してください。

* Free、Team、Enterprise プランのシークレットチャット
* [セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)での Claude Code のクラウドスケジュールタスク
* [HIPAA](https://code.claude.com/docs/ja/hipaa-setup.md) または[ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md)が有効な組織でのチャットと Cowork セッション

タスクが利用できるクラウドセッションとチャットでは、[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)の呼び出しもタスクになることがあります。これには、メイン会話が開始し、かつ[フォーク](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)ではないサブエージェントである必要があります。タスクが 2 分以内に終了した場合は、サブエージェントが結果を受け取ります。それより長いタスクの場合、[結果](#mcp-task-results-in-the-cloud)はメイン会話に送られます。

#### クラウドで MCP タスクの質問に回答する

クラウドセッションまたは claude.ai チャットでタスクが質問してきた場合は、権限プロンプトが表示されたら **Allow** を選択し、開いたフォームで回答します。プロンプトが拒否された場合や、回答する前にフォームが閉じた場合も、タスクは待機し続けるため、質問を再度表示するよう Claude に依頼してください。

**Cowork** オプション、Claude Code の[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)、またはチャットや Cowork からスケジュールする定期的な作業では回答できません。そこで、またはその他のセッションやチャットで、質問によって MCP タスクがキャンセルされたと Claude が報告した場合は、対話型のターミナルセッションから MCP タスクを再び開始してください。

#### クラウドで MCP タスクを確認または停止する

実行中の MCP タスクを確認または停止するには、タスクを開始したクラウドセッションまたは claude.ai チャットで Claude に依頼します（例: `stop the export task`）。コンピューター上の claude.ai チャットでは、タスクを開始したツール呼び出しにカーソルを合わせ、**Stop** が表示されていればそれを選択することもできます。

どちらの方法で停止した後も、サーバーがジョブを完了する可能性があるため、後でタスクを確認するよう Claude に依頼してください。ジョブがまだ実行中の場合は、サーバーの他のツールや、ジョブを実行しているサービスでキャンセルする方法を探してください。

#### クラウドで MCP タスクの結果を取得する

クラウドセッションまたはチャットでタスクの結果が届かない場合は、メッセージを送信して Claude Code にタスクを再確認させてください。タスクの実行中に離れても構いません。タスクが完了または失敗すると、非アクティブのために停止したセッションであっても、通常は Claude が指示なしに結果を受け取ります。

Claude がタスクの問題を報告した場合の次の手順は次のとおりです。

* **タスクが質問をしたためにキャンセルされた**: そのセッションやチャットでは[回答できない](#mcp-task-questions-in-the-cloud)ため、対話型ターミナルセッションからタスクを再度開始します
* **ステータス確認の失敗後に追跡が停止した**: ジョブはまだ実行中の可能性があるため、再度確認するよう Claude に依頼します。結果が得られない場合は、サーバーの他のツールで結果を調べるよう Claude に依頼します
* **サーバーがタスクを把握していない**: 結果が失われている可能性があるため、ジョブを再実行する前に、サーバーの他のツールで結果を調べるよう Claude に依頼します
* **タスクが 7 日間の追跡制限に達した**: ジョブはまだ実行中の可能性があります。クラウドセッションでは、再度確認するよう Claude に依頼します。チャットでは、サーバーの他のツールで結果を調べるよう Claude に依頼します

#### MCP タスクのステータスメッセージ

タスクの `/tasks` エントリまたはその最終的なトランスクリプト行に表示される次のメッセージは、Claude Code がサーバーまたはタスクに到達できないことを意味します。`/tasks` にこれらが表示されている間も、ジョブは実行中の可能性があり、Claude Code は確認を続けます。`300s` のメッセージと設定に関するメッセージは、接続が回復した後もエントリに残ります。

| メッセージ | できること |
| - | - |
| `reconnecting…` | 表示が続く場合は、`/mcp` から再接続します |
| `server '<name>' did not reconnect within 300s` | `/mcp` から再接続します |
| `needs a sign-in to <server>` または `server '<name>' asked for a sign-in, and none was accepted within 300s` | `/mcp` からサインインします |
| `status requests come back with errors; retrying…` または `the server rejected this task's id; asking again…` | Claude Code が再試行している間、待ちます |
| `status requests to server '<name>' came back with errors, and none succeeded in 300s` | サーバーのヘルスやログを確認します |
| `server '<name>' is not configured in this session; the task may still be running on it` | claude.ai コネクタがまだ読み込み中の場合は、待ちます。それ以外の場合は、同じ名前でサーバーを復元し、セッションを再度再開します |
| `server '<name>' was reconfigured to a different transport since this task was created` で始まるメッセージ | URL、command、args、env、headers、timeout など、以前の接続設定を復元し、セッションを再度再開します |
| `outcome unknown.` で終わるトランスクリプト行 | Claude Code はタスクの追跡を停止しており、2 回目の呼び出しで作業が繰り返される可能性があります。ツールを再度呼び出す前に、たとえば Claude にサーバーの他のツールを使うよう依頼するなどして、何が行われたかをサーバーから確認してください |

#### MCP タスクの時間制限

[クラウドセッションと claude.ai チャット](#mcp-task-results-in-the-cloud)以外では、バックグラウンドのタスクにはデフォルトで Claude Code の時間制限はありません。実時間制限とアイドルタイムアウトを含む[ツール呼び出しの時間制限](#time-limits-on-mcp-tool-calls)は、サーバーがタスクで呼び出しに応答するまで適用されます。[Claude に待機させる](#make-claude-wait-for-the-result-of-an-mcp-task)場合は、これらの制限がタスク全体に適用されます。応答のあったステータス確認は、アイドルタイムアウトのアクティビティとしてカウントされます。

#### MCP タスクの結果を Claude に待たせる

インタラクティブなターミナルセッションで Claude にタスクの結果を待たせるには、2 つの環境変数のいずれかを設定します。たとえば [`settings.json`](https://code.claude.com/docs/ja/settings) の `env` ブロックで設定できます。

* **[`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`](https://code.claude.com/docs/ja/env-vars) を `0` に設定**: Claude はすべての MCP ツール呼び出しについて、呼び出しが終了するまで待機します
* **[`CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`](https://code.claude.com/docs/ja/env-vars) を `1` に設定**: Claude はタスクの結果を待機します。[自動バックグラウンド化](#automatic-backgrounding-of-long-tool-calls)がオンの間は、デフォルトで 2 分後に呼び出しがバックグラウンドタスクに移行します。セッションを終了またはバックグラウンド化すると結果が失われるため、呼び出しが終了するまでセッションにとどまってください

Claude が待機している間に `Esc` を押すか、[実時間の制限またはアイドルタイムアウト](#time-limits-on-mcp-tasks)に達すると呼び出しは終了し、Claude Code はサーバーにタスクのキャンセルを求めます。

次の例では、Claude はすべての MCP ツール呼び出しを待機します。

```json settings.json theme={null}
{
  "env": {
    "CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS": "0"
  }
}
```

### サーバー作成者向けの MCP タスク

MCP サーバーを作成する場合、長時間実行される `tools/call` にタスクで応答できます。送信するメッセージは [MCP tasks 拡張](https://modelcontextprotocol.io/extensions/tasks/overview)で定義されています。[プロトコルリビジョン 2026-07-28](#mcp-client-runtimes) の接続では、各リクエストの `params._meta["io.modelcontextprotocol/clientCapabilities"]` に Claude Code のクライアント機能が含まれ、`extensions` の下に `"io.modelcontextprotocol/tasks": {}` があります。[タスクにできない](#requirements-for-mcp-tasks) `tools/call` リクエストでは、この拡張は省略されます。

`tools/list` のエントリですべてのクライアントに対して [MCP App](https://claude.com/docs/connectors/building/mcp-apps/getting-started) のビューを指定しているツールの場合、claude.ai チャットのメイン会話からの呼び出しでもこの拡張が省略されます。これらの呼び出しに応答するには、処理を完了し、`tools/call` のレスポンスでツールの出力を返してください。

#### タスクで呼び出しに応答する

タスクで応答するのは、リクエストにこの拡張が含まれている場合だけにしてください。そうでない場合、呼び出しはツールエラー `Unsupported result type 'task' for tools/call` で失敗します。応答に `taskId` がない場合や有効な `status` がない場合も、呼び出しは同じように失敗します。タスクオブジェクトは `tools/call` レスポンスの JSON-RPC `result` であり、`content` 配列は不要です。ここではオプションの `statusMessage` と `pollIntervalMs` を含めています。

```json theme={null}
{
  "resultType": "task",
  "taskId": "build-7f3a9c2e",
  "status": "working",
  "statusMessage": "Compiling, 40 of 212 files done",
  "createdAt": "2026-10-22T14:03:07Z",
  "lastUpdatedAt": "2026-10-22T14:03:07Z",
  "ttlMs": null,
  "pollIntervalMs": 10000
}
```

| フィールド | Claude Code での処理 |
| - | - |
| `resultType` | 応答をタスクとして示すには `"task"` に設定します。これがない場合、Claude Code は応答を通常の結果として読み取ります |
| `taskId` | 必須。スペースを含まない印字可能な ASCII 文字で最大 1,024 文字です。これを満たさない場合、呼び出しは `MCP server "<name>" returned a malformed task handle for tool "<tool>"` で始まるツールエラーで失敗します。再開後に Claude Code は新しい接続でこの ID について問い合わせるため、接続をまたいでこの ID に応答できるようにしてください |
| `status` | 必須。`working`、`input_required`、`completed`、`failed`、`cancelled` のいずれかです。それ以外の値では `Unsupported result type` エラーになります |
| `createdAt`、`lastUpdatedAt`、`ttlMs` | tasks 拡張で必須とされており、`ttlMs` は `null` でもかまいません。Claude Code は `ttlMs` を過ぎたことを理由にタスクを破棄しません |
| `pollIntervalMs` | オプション。`tasks/get` リクエストの間隔（ミリ秒）で、各 `tasks/get` レスポンスから改めて読み取られます。クラウド以外では、Claude Code は値を 250 から 30000 の範囲に制限し、フィールドがない場合や `null` の場合は 2000 を使用します。クラウドについては、[有効期間とポーリング間隔を選ぶ](#choose-a-time-to-live-and-a-poll-interval)を参照してください |
| `statusMessage` | オプション。`/tasks` にはこの最初の応答ではなく、最新の `tasks/get` レスポンスの値が表示され、このフィールドを省略したレスポンスでは値がクリアされます。[Claude Code からのステータスメッセージ](#status-messages-on-an-mcp-task)が代わりに表示されることがあります |

Claude Code は、`createdAt`、`lastUpdatedAt`、`ttlMs` のいずれかを省略したタスク応答や、`pollIntervalMs` を `null` に設定したタスク応答も受け付けます。v2.1.317 より前では、これらの場合、呼び出しは代わりに `Unsupported result type` エラーで失敗していました。それらのバージョンでも動作させるには、tasks 拡張が必須とする 3 つのフィールドを送信し、`pollIntervalMs` は数値として送信するか、まったく送信しないようにしてください。

v2.1.332 より前では、`taskId` の上限は 128 文字でした。これらのバージョンにも対応するには、ID を 128 文字以内に収めてください。

HTTP サーバーまたは claude.ai コネクタサーバーでは、タスク応答は[リクエストごとのタイマー](#time-limits-on-mcp-tool-calls)内に開始する必要があるため、まずジョブを受け付けて応答し、その後で処理を行ってください。

#### ステータス、結果、質問を報告する

タスク応答の直後に、Claude Code は `{ "taskId": ... }` を付けて `tasks/get` を送信し、その後は[ポーリング間隔](#choose-a-time-to-live-and-a-poll-interval)ごとに 1 回繰り返します。tasks 拡張では、レスポンスに `"resultType": "complete"` と、`taskId`、`status`、`createdAt`、`lastUpdatedAt`、`ttlMs` を含めることが必須とされています。`ttlMs` は `null` でもかまわず、`statusMessage` と `pollIntervalMs` はオプションです。

次の例では、ビルドの完了を報告しています。

```json theme={null}
{
  "resultType": "complete",
  "taskId": "build-7f3a9c2e",
  "status": "completed",
  "createdAt": "2026-10-22T14:03:07Z",
  "lastUpdatedAt": "2026-10-22T14:09:41Z",
  "ttlMs": null,
  "result": {
    "content": [{ "type": "text", "text": "Build succeeded: 212 files, 0 warnings" }]
  }
}
```

| ステータス、メソッド、またはレスポンス | Claude Code での処理 |
| - | - |
| `working` | ポーリングを続けます |
| `completed` | トップレベルの `result` オブジェクトにある通常の `tools/call` の結果を Claude に渡します。その中の `isError: true` は失敗として報告されます |
| `failed` | トップレベルの `error` オブジェクト `{ code, message, data }` の `message` を Claude に伝えます。このオブジェクトは、失敗したタスクでは tasks 拡張により必須とされています。その `message` がない場合、Claude は代わりに `statusMessage` を受け取り、それもなければ `Task failed` を受け取ります |
| `cancelled` | `statusMessage` を Claude に伝え、それがなければ `Task was cancelled by the server` を伝えます |
| `input_required` | `inputRequests` を読み取ります。これは、任意に選んだキーを `{ method, params }` に対応付けるオブジェクトです。Claude Code は `tasks/update` を通じて `{ taskId, inputResponses }` で各キーに 1 回だけ応答します。`inputResponses` は同じキーをそのリクエストの結果に対応付けます。1 つのタスクにつき 16 を超えるキーは無視されます |
| `inputRequests` 内のメソッド | `elicitation/create` は、インタラクティブなターミナルセッションで人に届きます。クラウドについては、[人が回答できる場所](#mcp-task-questions-in-the-cloud)を参照してください。`roots/list` はクラウド以外で処理されます。[クラウドセッションと claude.ai のチャット](#mcp-tasks-in-the-cloud)ではこれに依存しないでください。Claude Code がリクエストを処理できない場合は、サーバーにタスクのキャンセルを求めます |
| その他の `status` 値 | Claude Code はサーバーにタスクのキャンセルを求め、失敗として Claude に報告します |
| JSON-RPC エラー `-32602` | 不明なタスク ID として読み取られます。クラウド以外でバックグラウンドにあるタスクの場合、Claude Code は最大 5 分間問い合わせを続け、その後、結果が不明であることを Claude に報告します。クラウドセッションと claude.ai のチャットでも、約 5 分間の再試行の後、[サーバーがそのタスクをもう認識していない](#mcp-task-results-in-the-cloud)という報告が行われると想定してください |
| `tasks/cancel` | たとえば、サーバーが接続されている間に Claude または人がタスクを停止したときに送信されます。終了時には送信されません |
| `tasks/result`、`tasks/list`、`notifications/tasks` | 使用されないため、結果は `tasks/get` レスポンスに含めてください |

#### 有効期間とポーリング間隔を選ぶ

完了したタスクの結果は少なくとも 1 時間、可能であればそれ以上保持してください。リモートサーバーのタスクの実行中に人が終了し、後で[セッションを再開する](#exit-clear-or-resume-while-an-mcp-task-runs)ことがあります。その場合、Claude が結果を受け取れるのは、サーバーがまだそのタスクを認識している場合だけです。

`tools/call` の応答と `tasks/get` レスポンスで、`ttlMs` と `pollIntervalMs` をどちらもミリ秒単位で設定します。

* **`ttlMs`**: タスクの作成時点から数えて、サーバーがタスクを保持する期間を報告します。最長の実行時間に結果の保持期間を加えた値を送信します。たとえば、30 分のジョブで 1 時間保持する場合は `5400000` です。サーバーが時間制限なしでタスクを保持する場合は `null` を送信します
* **`pollIntervalMs`**: 1 分を超えて実行されるジョブでは 10000 から 30000 を送信し、サーバーが応答するステータス確認の回数を減らします。それより短いジョブでは、Claude が結果を早く受け取れるよう 2000 を送信します

[クラウドセッションと claude.ai のチャット](#mcp-tasks-in-the-cloud)では、ステータス確認が `pollIntervalMs` で求めた頻度より少なくなることがあるため、次の間隔を想定しておいてください。

* **新しいタスク**: 確認は 1000 から 30000 の `pollIntervalMs` に従うと想定してください。これより小さい値は 1000 に引き上げられることがあります。フィールドを省略した場合、確認の間隔は最大 10 秒と想定してください
* **古いタスク**: タスクが作成から 1 分経過すると確認が 10 秒ごとに、10 分経過すると 30 秒ごとに遅くなることを考慮してください
* **30000 を超える値**: 確認が送信された値どおりに行われて結果が遅れることがあるため、30000 以下にとどめてください

### プラグインが提供する MCP サーバー

[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)には MCP サーバーをバンドルでき、プラグインを有効にするとツールや連携機能が提供されます。

**プラグイン MCP サーバーの仕組み**:

* プラグインは、プラグインルートの `.mcp.json` で、または `plugin.json` 内にインラインで MCP サーバーを定義します
* プラグインを有効にすると、Claude Code はその MCP サーバーを自動的に起動します
* Claude Code は、手動で設定した MCP ツールと並べてプラグインの MCP ツールを提供します
* プラグインのサーバーの追加と削除は、`/mcp` コマンドではなく、プラグインのインストールまたはアンインストールで行います。ただし、インストール済みのプラグインのサーバーは `/mcp` で[オフに切り替える](#disable-a-server-without-removing-it)ことができ、これによりプラグインを削除せずに Claude Code がそのサーバーに接続しないようにできます

**プラグイン MCP 設定の例**:

プラグインルートの `.mcp.json` の場合:

```json theme={null}
{
  "mcpServers": {
    "database-tools": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/db-server",
      "args": ["--config", "${CLAUDE_PLUGIN_ROOT}/config.json"],
      "env": {
        "DB_URL": "${DB_URL}"
      }
    }
  }
}
```

または `plugin.json` 内にインラインで記述する場合:

```json theme={null}
{
  "name": "my-plugin",
  "mcpServers": {
    "plugin-api": {
      "command": "${CLAUDE_PLUGIN_ROOT}/servers/api-server",
      "args": ["--port", "8080"]
    }
  }
}
```

**プラグイン MCP の機能**:

* **自動ライフサイクル**: サーバーは次のタイミングで接続と切断が行われます。
  * セッション開始時に、Claude Code は有効なプラグインのサーバーに自動的に接続します。`/mcp` では、以前に使用したリモート（HTTP または SSE）のプラグインサーバーが代わりに [`cached` ステータス](#server-status-detail)で表示されることがあります。stdio のプラグインサーバーの接続が 15 分以内に失敗している場合、Claude Code は[接続をスキップします](https://code.claude.com/docs/ja/errors.md#skipping-connection-recent-failure-cached)
  * セッション中にプラグインを有効化または無効化すると、Claude Code は変更が適用された時点でその MCP サーバーに接続または切断します。それがいつになるかは、[再起動せずにプラグインの変更を適用する](https://code.claude.com/docs/ja/plugins/cli-reference.md#reload-plugins)で説明しています。インタラクティブなターミナルのないセッションでは、`/reload-plugins` はプラグインの MCP サーバーの接続や切断を行いません。これらの変更は次のセッションで反映されます
  * リロード時、Claude Code は設定が変更されていないプラグインサーバーのライブ接続を維持します。Agent SDK から、それらのサーバーを指定せずに[セッションの MCP サーバーリストを置き換える](https://code.claude.com/docs/ja/agent-sdk/typescript.md#mcpsetserversresult)場合も同様です
  * v2.1.246 以降で [`/cd` でセッションを移動する](https://code.claude.com/docs/ja/permissions#move-the-session-to-another-directory)と、Claude Code は新しいディレクトリの設定で有効になっているプラグインのサーバーに接続します。[インストールが必要なプラグイン](https://code.claude.com/docs/ja/plugins/loading.md#enabled-in-project-settings-but-not-installed)はスキップし、有効でなくなったプラグインのサーバーを切断します。
  * [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)では、アイドル状態のセッションが再開した直後など、まだ接続されていないプラグインサーバーへの MCP 呼び出しがあると、サーバーがオンデマンドで起動され、接続を待機します
* **パスプレースホルダー**: `${CLAUDE_PLUGIN_ROOT}` はプラグインのインストールディレクトリに、`${CLAUDE_PLUGIN_DATA}` はその[永続的な状態](https://code.claude.com/docs/ja/plugins/components.md#path-variables-and-persistent-data)のディレクトリに、`${CLAUDE_PROJECT_DIR}` は安定したプロジェクトルートに解決されます。置換は次に適用されます。
  * `stdio` サーバー: `command`、`args`、`env`
  * `http`、`sse`、`ws` サーバー: `url`、`headers`、`headersHelper`
* **ユーザー環境へのアクセス**: 手動で設定したサーバーと同じ環境変数にアクセスできます
* **複数のトランスポートタイプ**: stdio、SSE、HTTP、WebSocket のトランスポートをサポートします。ただし、トランスポートのサポート状況はサーバーによって異なる場合があります

プラグインのサーバーは、プラグイン由来であることを示すインジケーター付きで `/mcp` に表示されます。

`claude mcp get` は、プラグインの stdio または WebSocket サーバーに設定された値を、認証情報を含む可能性があるため非表示にします。

* **stdio サーバー**: `Command: stdio` と表示し、各環境変数を `NAME=[REDACTED]` として表示します
* **WebSocket サーバー**: `URL: ws` と各ヘッダーを `<name>: [REDACTED]` として出力し、`claude mcp list` では URL の代わりに `ws` が表示されます

プラグインが何を設定したかを確認するには、[ディスク上でプラグインを見つけ](https://code.claude.com/docs/ja/plugins/loading.md#find-plugins-on-disk)、その `.mcp.json` または `plugin.json` を読んでください。

**プラグイン MCP ツールの名前**:

プラグインにバンドルされた MCP サーバーのツールは、呼び出し可能な名前にプラグイン名とサーバーキーの両方を含みます。完全な形式は `mcp__plugin_<plugin-name>_<server-name>__<tool-name>` で、`A-Z`、`a-z`、`0-9`、`_`、`-` 以外の文字は `_` に置き換えられます。`my-plugin` という名前のプラグインにバンドルされた `database-tools` サーバーの場合、`query` ツールは次の名前で呼び出せます。

```
mcp__plugin_my-plugin_database-tools__query
```

[権限ルール](https://code.claude.com/docs/ja/permissions.md)、スキルの `allowed-tools` リスト、[サブエージェントの `tools` フィールド](https://code.claude.com/docs/ja/sub-agents#available-tools)、[フックの matcher](https://code.claude.com/docs/ja/hooks.md#match-mcp-tools) でツールを参照する場合は、この完全な名前を使用してください。`mcp__database-tools__.*` のように素のサーバーキーに対して書かれたフックの matcher は、プラグインにバンドルされたサーバーでは発火しません。

サーバー自体は、`plugin:my-plugin:database-tools` のように、スコープ付きの名前 `plugin:<plugin-name>:<server-name>` で登録されます。[`mcp_tool` フックの `server` フィールド](https://code.claude.com/docs/ja/hooks#mcp-tool-hook-fields)など、設定済みのサーバー名が求められる場所ではこの名前を使用してください。

プラグインへの MCP サーバーのバンドルについて詳しくは、[プラグインコンポーネントのリファレンス](https://code.claude.com/docs/ja/plugins/components.md#mcp-servers)を参照してください。

## MCP インストールスコープ

MCP サーバーは 3 つのスコープで設定できます。選択するスコープは、サーバーがロードされるプロジェクトと、設定がチームと共有されるかどうかを制御します。管理者は、[マネージド設定](#managed-mcp-configuration)を通じてすべてのユーザーに対してサーバーをデプロイまたは提供することもできます。

| スコープ | ロード対象 | チームと共有 | 保存場所 |
| - | - | - | - |
| [ローカル](#local-scope) | 現在のプロジェクトのみ | いいえ | `~/.claude.json` |
| [プロジェクト](#project-scope) | 現在のプロジェクトのみ | はい、バージョン管理経由 | プロジェクトルートの `.mcp.json` |
| [ユーザー](#user-scope) | すべてのプロジェクト | いいえ | `~/.claude.json` |

### ローカルスコープ

ローカルスコープはデフォルトです。ローカルスコープのサーバーは、追加したプロジェクトでのみロードされ、自分専用のままです。Claude Code はこれを `~/.claude.json` 内のそのプロジェクトのパスの下に保存します。個人開発サーバー、実験的な設定、またはバージョン管理に含めたくない認証情報を持つサーバーにはローカルスコープを使用してください。

> [!NOTE]
>
> MCP サーバーの「ローカルスコープ」という用語は、一般的なローカル設定とは異なります。MCP ローカルスコープのサーバーは `~/.claude.json`（ホームディレクトリ）に保存されますが、一般的なローカル設定は `.claude/settings.local.json`（プロジェクトディレクトリ内）を使用します。設定ファイルの場所の詳細については、[設定](https://code.claude.com/docs/ja/settings.md#where-settings-live)を参照してください。

```bash theme={null}
# ローカルスコープのサーバーを追加する（デフォルト）
claude mcp add --transport http stripe https://mcp.stripe.com

# ローカルスコープを明示的に指定する
claude mcp add --transport http stripe --scope local https://mcp.stripe.com
```

コマンドは `~/.claude.json` 内の現在のプロジェクトのエントリにサーバーを書き込みます。以下の例は、`/path/to/your/project` から実行した場合の結果を示しています：

```json theme={null}
{
  "projects": {
    "/path/to/your/project": {
      "mcpServers": {
        "stripe": {
          "type": "http",
          "url": "https://mcp.stripe.com"
        }
      }
    }
  }
}
```

### プロジェクトスコープ

プロジェクトスコープのサーバーは、プロジェクトのルートディレクトリの `.mcp.json` ファイルに設定を保存することで、チーム間のコラボレーションを可能にします。プロジェクトスコープのサーバーを追加すると、Claude Code は自動的にこのファイルを作成または更新して、適切な設定構造を使用します。`.mcp.json` をバージョン管理にチェックインして、チームのすべてのメンバーが同じ MCP ツールとサービスを取得するようにしてください。

```bash theme={null}
# プロジェクトスコープのサーバーを追加する
claude mcp add --transport http shared-server --scope project https://example.com/mcp
```

結果の `.mcp.json` ファイルは標準化された形式に従います：

```json theme={null}
{
  "mcpServers": {
    "shared-server": {
      "type": "http",
      "url": "https://example.com/mcp"
    }
  }
}
```

セキュリティ上の理由から、Claude Code はインタラクティブセッションで `.mcp.json` ファイルからプロジェクトスコープのサーバーを使用する前に承認を求めます。これらの承認選択をリセットするには、`claude mcp reset-project-choices` を実行してください。

`claude -p` 実行、[Agent SDK](https://code.claude.com/docs/ja/headless.md) セッション、および[プロジェクト](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories)のスレッド外の[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)では、Claude Code はそのプロンプトを表示できません。プロジェクトスコープのサーバーを確認なしでロードします。Claude Code はまた、ユーザー設定または管理設定で [`skipDangerousModePermissionPrompt`](https://code.claude.com/docs/ja/settings-reference#skipdangerousmodepermissionprompt) が設定された `bypassPermissions` モードで開始したセッションではプロンプトをスキップします。それでもサーバーを除外するには：

* [`disabledMcpjsonServers`](https://code.claude.com/docs/ja/settings-reference#disabledmcpjsonservers)に追加します。これはすべての権限モードでそれをブロックします。
* [`--setting-sources`](https://code.claude.com/docs/ja/cli-reference#cli-flags)または SDK の `settingSources` オプションでプロジェクト設定全体を除外します。
* [`--strict-mcp-config`](https://code.claude.com/docs/ja/cli-reference#cli-flags)でセッションを開始します。これにより、Claude Code は `--mcp-config` で渡したサーバーをロードし、`.mcp.json` などの場所で設定されたサーバーをスキップします。Claude Code がロードしていないプロジェクトスコープのサーバーの承認プロンプトをスキップするには、Claude Code v2.1.246 以降が必要です。マネージド MCP ファイルの下でフラグが何をするかについては、[マネージド mcp.json での排他的制御](https://code.claude.com/docs/ja/managed-mcp.md#exclusive-control-with-managed-mcp-json)を参照してください。

[プロジェクトサーバーの承認とワークスペーストラスト](#project-server-approvals-and-workspace-trust)は、リポジトリにコミットされた承認がワークスペーストラストとどのように相互作用するかについて説明しています。

### ユーザースコープ

ユーザースコープのサーバーは `~/.claude.json` に保存され、クロスプロジェクトのアクセス可能性を提供し、マシン上のすべてのプロジェクト全体で利用可能になりながら、ユーザーアカウントにプライベートなままです。このスコープは、個人的なユーティリティサーバー、開発ツール、または異なるプロジェクト全体で頻繁に使用するサービスに適しています。

```bash theme={null}
# ユーザーサーバーを追加する
claude mcp add --transport http hubspot --scope user https://mcp.hubspot.com/anthropic
```

### スコープの階層と優先順位

同じサーバーが複数の場所で定義されている場合、Claude Code はそれに 1 回接続し、最も優先度の高いソースからの定義を使用します。そのソースからのサーバーエントリ全体が使用されます。フィールドはスコープ全体でマージされません。

1. ローカルスコープ
2. プロジェクトスコープ
3. ユーザースコープ
4. [プラグイン提供サーバー](https://code.claude.com/docs/ja/plugins/components.md#mcp-servers)
5. [claude.ai コネクタ](#use-mcp-servers-from-claude-ai)。`claude -p`、Agent SDK、および VS Code のセッションでは、コネクタはプラグイン提供サーバーより上位にランクされます。

Claude Code は 3 つのスコープ全体で名前によって重複を照合します。プラグインとコネクタはエンドポイントで照合するため、上記の有効なサーバーと同じ URL またはコマンドを指すものは重複として扱われます。

2 つの URL スペルは、スキームまたはホストの大文字小文字、スキームのデフォルトポート（`https` の `:443` など）、または末尾のスラッシュのみが異なる場合、同じエンドポイントとして扱われます。異なるパス、クエリ文字列、ユーザー情報、または非デフォルトポートは 2 つのサーバーを作成します。

組織が [`managedMcpServers`](https://code.claude.com/docs/ja/managed-mcp#provide-servers-through-managed-settings)マネージド設定を通じて提供するサーバーは、これらすべての上にランクされるため、それらの 1 つがそれを複製する場合、Claude Code は組織の定義に接続します。Claude Code v2.1.259 以降が必要です。

### `.mcp.json` での環境変数の展開

Claude Code は `.mcp.json` ファイルの環境変数の展開をサポートしており、チームが設定を共有しながら、マシン固有のパスと API キーなどの機密値の柔軟性を維持できます。

サーバーの `command`、`args`、`env`、`url`、または `headers` の値では、次の 2 つの形式のいずれかで環境変数を参照できます：

* `${VAR}` - 環境変数 `VAR` の値に展開されます
* `${VAR:-default}`：`VAR` が設定されている場合は `VAR` の値に、設定されていない場合は `default` に展開されます

#### 変数展開を使用した例

このサーバーエントリでは、URL は `API_BASE_URL` の値の後に `/mcp` を続けたもの（デフォルトは `https://api.example.com`）で、API キーは `API_KEY` から取得されます：

```json theme={null}
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

#### デフォルトなしの未設定変数

参照される環境変数が設定されておらず、デフォルト値がない場合、設定はまだロードされます。Claude Code はそのサーバーに対して `claude mcp list` 出力で欠落変数の警告を報告し、展開されていない `${VAR}` テキストをそのまま使用します。変数を設定するか、`:-default` フォールバックを追加して、サーバーが意図した値で起動するようにしてください。リモートサーバーの `url` と `headers` では、一部の認証情報変数は[空として読み込まれます](#credential-variables-that-read-as-empty)。警告はありません。

#### 空文字列に設定された変数

変数を空文字列に設定した場合、その変数は設定済みとして扱われるため、`${VAR:-default}` 参照は `default` ではなく空文字列に展開されます。[例のサーバー](#example-with-variable-expansion)で `API_BASE_URL` を空文字列に設定すると、その `url` は `/mcp` になり、`claude mcp list` は `'url' is not a valid URL` と報告します。デフォルトを使用するには、変数を空文字列に設定するのではなく、設定を解除してください。

#### 空として読み込まれる認証情報変数

リモートサーバーの `url` と `headers` では、Claude Code は環境から認証情報変数を空として読み込みます。これは、プロジェクトの `.mcp.json` またはプラグインが Claude Code またはクラウドプロバイダーの認証情報をそれが指定するサーバーに送信するのを防ぎます。`Bearer ${ANTHROPIC_AUTH_TOKEN}` と書いた場合、サーバーは認証情報なしで `Bearer ` を受け取り、通常は `401` でリクエストを拒否します。Claude Code はそれを接続失敗として報告します。

対象となる名前は：

* Claude Code 独自の認証情報（`ANTHROPIC_API_KEY` や `ANTHROPIC_AUTH_TOKEN` など）
* クラウドプロバイダーの認証情報（`AWS_BEARER_TOKEN_BEDROCK` など）
* 環境が保持する他の認証情報（`HTTPS_PROXY` や `NPM_TOKEN` など）

対象となる名前は、変数を設定しているかどうかに関わらず空として読み込まれ、それに対する `:-default` フォールバックは無視されます。`ANTHROPIC_BASE_URL` などのプロバイダーベース URL はまだ展開されるため、`"url": "${ANTHROPIC_BASE_URL}/mcp"` は機能します。ただし、URL の値自体がユーザー名とパスワードなどの認証情報を埋め込んでいない限りです。

`API_KEY` などこのセットの外にある名前は、書かれたとおりに展開されます。サーバーに対象となる認証情報の 1 つを提供するには、それを自分の名前の変数にコピーして、その名前を参照してください。

リモートサーバーの `url` または `headers` が設定した対象変数を参照する場合、Claude Code はデバッグログ行でそれを指定します。行を読むには、`claude --debug-file /tmp/claude-debug.log` を実行して、そのファイルで `never expanded toward a remote server` を検索してください。

#### `/mcp` と CLI 出力での参照の表示方法

ローカル、プロジェクト、またはユーザー[スコープ](#mcp-installation-scopes)内のサーバーの場合、以下のサーフェスは `${VAR}` 参照を解決された値ではなく名前で表示します：

* サーバーの `/mcp` 詳細ビューの URL またはコマンドライン
* `claude mcp list` と `claude mcp get` の出力

`/mcp` 詳細ビューは Claude Code v2.1.268 以降でこの方法で参照を表示します。

組織が `managedMcpServers` 設定を通じて提供するサーバーの場合、これらのサーフェスは[URL のホストのみ](https://code.claude.com/docs/ja/managed-mcp.md#what-users-can-see-and-change)を表示します。

接続が失敗した場合に `claude mcp list`、`claude mcp get`、および `/mcp` が何を表示するかを確認するには、[サーバーステータスの詳細](#server-status-detail)を参照してください。

## 実践的な例

### 例：コードレビューのために GitHub に接続する

GitHub のリモート MCP サーバーは、ヘッダーとして渡される GitHub 個人アクセストークンで認証します。取得するには、[GitHub トークン設定](https://github.com/settings/personal-access-tokens)を開き、Claude が操作したいリポジトリへのアクセス権を持つ新しいきめ細かいトークンを生成してから、サーバーを追加します：

```bash theme={null}
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

`YOUR_GITHUB_PAT` を個人アクセストークンに置き換えてください。`claude mcp add` コマンドは認証情報を検証せずに設定を保存するため、ここではプレースホルダー値が受け入れられますが、サーバーは後で接続に失敗します。接続を確認するには、`/mcp` を実行し、サーバーの行にチェックマークが表示されていることを確認してください。認証情報が不正なサーバーには代わりに ✘ が表示され、その[失敗の詳細](#server-status-detail)には、サーバーが返した HTTP ステータス（401 など）が含まれます。

その後、GitHub で作業します：

```text wrap theme={null}
PR #456 をレビューして改善を提案してください
```

```text wrap theme={null}
見つけたバグの新しい課題を作成してください
```

```text wrap theme={null}
自分に割り当てられているすべてのオープン PR を表示してください
```

### 例：PostgreSQL データベースをクエリする

[DBHub](https://github.com/bytebase/dbhub)（`@bytebase/dbhub` パッケージ）は、`--dsn` で渡す接続文字列を通じて Claude をリレーショナルデータベースに接続する MCP サーバーです。Claude が実行するクエリがデータを変更できないように、接続文字列で読み取り専用データベースユーザーを使用してください：

```bash theme={null}
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly:pass@prod.db.com:5432/analytics"
```

サーバーが起動することを確認するには、`/mcp` を実行し、`db` の行にチェックマークが表示されていることを確認してください。

その後、データベースを自然に照会します：

```text wrap theme={null}
今月の総収益はいくらですか？
```

```text wrap theme={null}
orders テーブルのスキーマを表示してください
```

```text wrap theme={null}
過去 90 日間に購入していない顧客を検索してください
```

## リモート MCP サーバーで認証する

多くのクラウドベースの MCP サーバーは認証が必要です。Claude Code は安全な接続のために OAuth 2.0 をサポートしています。

Claude Code は、サーバーが `401 Unauthorized` または `403 Forbidden` で応答するとき、リモートサーバーが認証を必要としていることをマークします。Claude Code が表示する内容はサーバーによって異なります。

* サインインしていないサーバーの場合、どちらのステータスコードでも `/mcp` でそのサーバーが警告表示されるため、OAuth フローを完了できます。
* [claude.ai コネクタ](#use-mcp-servers-from-claude-ai)の場合、claude.ai がセッショントークンを拒否することによる `401` ではコネクタは警告表示されません。コネクタを再認可してもログインを修正できないためです。Claude Code は代わりに[セッショントークン拒否状態](https://code.claude.com/docs/ja/errors.md#claude-ai-rejected-the-session-token)を表示します。
* `headers` または [`headersHelper`](#use-dynamic-headers-for-custom-authentication) を通じて `Authorization` ヘッダーを設定したサーバーの場合、接続中の `401` または `403` ではサーバーは警告表示されません。修正すべき認証情報は設定した認証情報だからです。Claude Code は代わりに接続が失敗したことを報告します。そのヘッダーを `${VAR}` 参照から設定している場合は、その変数が Claude Code が[空として読み込む](#credential-variables-that-read-as-empty)変数の 1 つであるかどうかを確認してください。
* [クラウドセッションに配信されたコネクタ](#how-connectors-reach-claude-code)の場合、Claude Code はサインインフローを実行しません。セッションのプロキシが claude.ai で付与した認可を使用してコネクタに認証するためです。そこでコネクタが再度認可を必要とする場合は、セッションからではなく [claude.ai/customize/connectors](https://claude.ai/customize/connectors) で再接続してください。

既にサインインした OAuth サーバーが保存されたトークンを `401 Unauthorized` で拒否するとき、Claude Code は新しいトークンの有無に応じて再接続します。

* **保存されたログインにリフレッシュトークンがある場合**：トークンをリフレッシュし、再接続して、リクエストを 1 回再試行します。その再試行も失敗した場合にのみ、`/mcp` でサーバーが警告表示されます。
* **保存されたログインにリフレッシュトークンがない場合**：トークンなしで 1 回接続します。サーバーが応答した場合、サインアウトした状態でもそのサーバーのツールが機能し、拒否されたトークンは削除されます。サーバーがその接続も拒否した場合は、`/mcp` にそのサーバーが認証を必要としていることが表示されます。

再度サインインするには、`/mcp` を実行し、サーバーを選択して、そのメニューからサインインしてください。

macOS 上の `claude -p` または Agent SDK の実行では、Claude Code が保存されたトークンを読み取れない間に送信したリクエストは、[保存された認証情報のエラー](https://code.claude.com/docs/ja/errors.md#couldnt-read-the-stored-credentials-for-mcp-server)で失敗します。

認可サーバーを指す `WWW-Authenticate` ヘッダーを返すカスタムサーバーも、他のリモートサーバーと同じ自動検出の対象になります。

Claude Code は、1 つ以上の設定されたサーバーが認証を必要とするときにスタートアップ通知も表示するため、`/mcp` を開いてサインインが必要なサーバーを確認する必要がありません。この通知は Claude Code からサインインできるサーバーのみをカウントします。v2.1.218 より前は、claude.ai で接続されていない [claude.ai コネクタ](#use-mcp-servers-from-claude-ai)もカウントされていました。これらは claude.ai の設定からのみ接続できます。

通知は各サーバーを 1 回アナウンスし、そのサーバーが接続して再度サインインが必要になるまで、後の起動時のカウントから除外します。`/mcp` は依然としてサインインが必要なすべてのサーバーをリストします。

`claude -p` または Agent SDK の実行には `/mcp` パネルがないため、Claude Code はそこで OAuth フローを実行できません。認証が必要なサーバーを使用するには、まず対話セッションからサインインを完了してください。セッション内で `/mcp` を実行するか、シェルで `claude mcp login <name>` を実行します。[ツール検索](#scale-with-mcp-tool-search)が有効な `claude -p` または Agent SDK の実行中に、設定されたサーバーが認証を必要とする場合、Claude Code はそのサーバーのツールが認可されるまで利用できないことを Claude に伝えます。

サーバーに `headers.Authorization` を設定し、サーバーがそのヘッダーを拒否する場合、Claude Code は OAuth にフォールバックする代わりに接続が失敗したことを報告します。トークンが MCP エンドポイントに対して有効であることを確認するか、ヘッダーを削除して OAuth フローを使用してください。

**1. 認証が必要なサーバーを追加する**

[MCP クイックスタート](https://code.claude.com/docs/ja/mcp-quickstart.md#connect-a-server-that-requires-sign-in)で既に `sentry` サーバーを追加した場合、このステップをスキップしてください。同じサーバー名で同じスコープで `claude mcp add` を再度実行すると、`MCP server sentry already exists in local config` で失敗します。それ以外の場合は、以下を実行してください。

```bash theme={null}
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

**2. Claude Code 内で /mcp コマンドを使用する**

Claude Code で、以下のコマンドを使用します。

```text wrap theme={null}
/mcp
```

その後、ブラウザーのステップに従ってログインしてください。

> [!TIP]
>
> ヒント：
>
> * 認証トークンは安全に保存され、自動的にリフレッシュされます
> * `/mcp` メニューの「Clear authentication」を使用してアクセスを取り消します
> * ブラウザーが自動的に開かない場合は、提供された URL をコピーして手動で開いてください
> * 認証後、ブラウザーリダイレクトが接続エラーで失敗する場合は、ブラウザーのアドレスバーから完全なコールバック URL を貼り付けて、Claude Code に表示される URL プロンプトに入力してください
> * OAuth 認証は HTTP サーバーで機能します

### コマンドラインから認証する

`claude mcp login <name>` コマンドは設定されたサーバーの OAuth フローをシェルから直接実行するため、セッション内の `/mcp` パネルを開く必要がありません。claude.ai コネクタの場合は、[シェルからコネクタを再度認可する](https://code.claude.com/docs/ja/remote-control.md#authorize-a-connector-again-from-your-shell)の手順に従ってください。

```bash theme={null}
claude mcp login sentry
```

後で保存された認証情報をクリアするには、`claude mcp logout <name>` を実行してください。

`claude mcp login` は SSH セッション中やディスプレイサーバーのない Linux など、ローカルブラウザーが利用できない場合を検出し、ブラウザーを開こうとする代わりに認可 URL を出力します。ローカルマシンで URL を開き、ブラウザーのアドレスバーから完全なリダイレクト URL をプロンプトに貼り付けてください。このコマンドは貼り付けステップのために対話型ターミナルが必要なため、`ssh -t` で接続してください。ローカルブラウザーが検出された場合でも URL プロンプトを強制するには、`--no-browser` を渡してください。

```bash theme={null}
claude mcp login sentry --no-browser
```

### 固定 OAuth コールバックポートを使用する

一部の MCP サーバーは、事前に登録された特定のリダイレクト URI が必要です。デフォルトでは、Claude Code は OAuth コールバック用にランダムに利用可能なポートを選択します。`--callback-port` を使用してポートを固定し、`http://localhost:PORT/callback` 形式の事前登録されたリダイレクト URI と一致させてください。Claude Code v2.1.229 でのサインインがリダイレクト URI の不一致で失敗する場合は、[事前設定された OAuth 認証情報を使用する](#use-pre-configured-oauth-credentials)の下のバージョンノートを参照してください。

`--callback-port` は単独で（動的クライアント登録を使用）または `--client-id` と一緒に（事前設定された認証情報を使用）使用できます。

```bash theme={null}
# 動的クライアント登録を使用した固定コールバックポート
claude mcp add --transport http \
  --callback-port 8080 \
  my-server https://mcp.example.com/mcp
```

### 事前設定された OAuth 認証情報を使用する

一部の MCP サーバーは、動的クライアント登録による自動 OAuth セットアップをサポートしていません。「Incompatible auth server: does not support dynamic client registration」のようなエラーが表示される場合、サーバーは事前設定された認証情報が必要です。Claude Code は、動的クライアント登録の代わりにクライアント ID メタデータドキュメント（CIMD）を使用するサーバーもサポートし、これらを自動的に検出します。自動検出が失敗する場合は、サーバーの開発者ポータルを通じて OAuth アプリを登録してから、サーバーを追加するときに認証情報を提供してください。

**1. サーバーで OAuth アプリを登録する**

サーバーの開発者ポータルを通じてアプリを作成し、クライアント ID とクライアントシークレットをメモしてください。

登録フォームがリダイレクト URI を要求する場合は、利用可能な任意のポートを選択し、そのポートを使って `http://localhost:PORT/callback` を入力してください。次のステップで同じポートを使用します。

v2.1.229 では、Claude Code は代わりに `http://127.0.0.1:PORT/callback` を送信していました。登録されたリダイレクト URI と完全に一致するサーバーは、リダイレクト URI の不一致でサインインを拒否していました。Claude Code v2.1.231 は `localhost` 形式を復元しました。v2.1.229 で復旧するには、Claude Code をアップグレードするか、一時的にサーバーの登録されたリダイレクト URI に `http://127.0.0.1:PORT/callback` 形式を追加してください。

**2. 認証情報を使用してサーバーを追加する**

既にサーバーを追加している場合は、最初に `claude mcp remove <name>` を実行してください。

以下のタブは両方のコマンドをカバーしています。`claude mcp add` はクライアント ID とコールバックポートをフラグとして受け取り、`claude mcp add-json` は `oauth` オブジェクトで受け取ります。リダイレクト URI を登録した場合は、コールバックポートをその URI のポートに設定してください。

> [tab] claude mcp add
>
> `--client-id` を使用してアプリのクライアント ID を渡します。`--client-secret` フラグはマスクされた入力でシークレットの入力を求めます。
>
> ```bash theme={null}
> claude mcp add --transport http \
>   --client-id your-client-id --client-secret --callback-port 8080 \
>   my-server https://mcp.example.com/mcp
> ```

> [tab] claude mcp add-json
>
> JSON 設定に `oauth` オブジェクトを含め、`--client-secret` を別のフラグとして渡します。
>
> ```bash theme={null}
> claude mcp add-json my-server \
>   '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"clientId":"your-client-id","callbackPort":8080}}' \
>   --client-secret
> ```

> [tab] claude mcp add-json（コールバックポートのみ）
>
> コールバックポートのみを固定し、Claude Code がクライアントを自動的に登録できるようにするには、`callbackPort` を単独で設定してください。
>
> ```bash theme={null}
> claude mcp add-json my-server \
>   '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"callbackPort":8080}}'
> ```

> [tab] CI / 環境変数
>
> 環境変数を通じてシークレットを設定して、対話型プロンプトをスキップします。
>
> ```bash theme={null}
> MCP_CLIENT_SECRET=your-secret claude mcp add --transport http \
>   --client-id your-client-id --client-secret --callback-port 8080 \
>   my-server https://mcp.example.com/mcp
> ```

**3. Claude Code で認証する**

Claude Code で `/mcp` を実行し、ブラウザーログインフローに従ってください。

> [!TIP]
>
> ヒント：
>
> * クライアントシークレットは、設定ではなく、システムキーチェーン（macOS）または認証情報ファイルに安全に保存されます
> * クライアントシークレットはサーバーを追加するときにのみ設定できます。`claude mcp login` または `/mcp` から認証するとき、Claude Code は保存されたシークレットを使用し、入力を求めたり `MCP_CLIENT_SECRET` を読み込んだりしません
> * 後でシークレットを追加または変更するには、`claude mcp remove <name>` でサーバーを削除してから、`--client-secret` を指定し、以前と同じ `--scope` で再度追加してください
> * サーバーがシークレットのないパブリック OAuth クライアントを使用する場合は、`--client-secret` なしで `--client-id` のみを使用してください
> * これらのフラグは HTTP および SSE トランスポートにのみ適用されます
> * `claude mcp get <name>` を使用して、OAuth 認証情報がサーバーに対して設定されていることを確認してください

### OAuth メタデータ検出を上書きする

Claude Code が特定の OAuth 認可サーバーメタデータ URL を参照するよう指定して、デフォルトの検出チェーンをバイパスします。MCP サーバーの標準エンドポイントがエラーになるとき、または内部プロキシを通じて検出をルーティングしたいときに `authServerMetadataUrl` を設定してください。デフォルトでは、Claude Code は最初に `/.well-known/oauth-protected-resource` で RFC 9728 保護リソースメタデータをチェックし、次に `/.well-known/oauth-authorization-server` で RFC 8414 認可サーバーメタデータにフォールバックします。

`.mcp.json` のサーバー設定の `oauth` オブジェクトで `authServerMetadataUrl` を設定してください。

```json theme={null}
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "authServerMetadataUrl": "https://auth.example.com/.well-known/openid-configuration"
      }
    }
  }
}
```

URL は `https://` を使用する必要があります。メタデータ URL の `scopes_supported` は、アップストリームサーバーがアドバタイズするスコープを上書きします。

### OAuth スコープを制限する

`oauth.scopes` を設定して、認可フロー中に Claude Code がリクエストするスコープをピン留めしてください。これは、アップストリーム認可サーバーが付与したい以上のスコープをアドバタイズするときに、MCP サーバーを承認されたサブセットに制限するためのサポートされた方法です。値は RFC 6749 §3.3 の `scope` パラメーター形式と一致する単一のスペース区切り文字列です。

```json theme={null}
{
  "mcpServers": {
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp",
      "oauth": {
        "scopes": "channels:read chat:write search:read"
      }
    }
  }
}
```

`oauth.scopes` は `authServerMetadataUrl` とサーバーが `/.well-known` で検出するスコープの両方より優先されます。MCP サーバーにリクエストするスコープセットを決定させるには、未設定のままにしてください。

`oauth.scopes` が設定されていない場合、Claude Code は自動的に検出された認可サーバーメタデータから完全な `scopes_supported` カタログをリクエストしません。設定された `authServerMetadataUrl` から取得されたメタデータは、引き続きその `scopes_supported` をリクエストするスコープとして提供します。

認可サーバーが `scopes_supported` で `offline_access` をアドバタイズする場合、Claude Code はそれをピン留めされたスコープに追加して、新しいブラウザーサインインなしでアクセストークンをリフレッシュできるようにします。

#### サーバーが要求するスコープを追加する

その後、サーバーがツール呼び出しに対して 403 `insufficient_scope` を返した場合、その呼び出しは、サーバーが要求するスコープを示す [`needs additional permissions`](https://code.claude.com/docs/ja/errors#mcp-server-needs-you-to-sign-in-again) メッセージとともに失敗することがあります。その後、サーバーは `/mcp` で認証が必要な状態として表示されます。

そのスコープがピン留めされた `oauth.scopes` にない場合は、それを追加してから `/mcp` を実行し、サーバーを再度認証してください。Claude Code はサーバーが名前を示したスコープではなく、ピン留めされたスコープをリクエストするため、それを追加せずに再度認証すると、取得するトークンには引き続きそのスコープが含まれません。

### 認証プロキシの背後にあるサーバーで OAuth を使用する

MCP サーバーが、独自のヘッダーをチェックするプロキシまたはゲートウェイの背後で OAuth を使用している場合、OAuth リクエストがそのヘッダーなしで到着するとサインインは失敗します。プロキシを通じてサインインするには Claude Code v2.1.299 以降が必要で、ヘッダーとサインインの両方を設定する必要があります。

* **プロキシのヘッダー**：[`--header`](#option-1-add-a-remote-http-server)、`headers` フィールド、または [`headersHelper`](#use-dynamic-headers-for-custom-authentication) で、プロキシが読み取る名前で渡してください
* **OAuth サインイン**：設定するヘッダーに `Authorization` を含めず、シェルで `claude mcp login <name>` を実行してサインインしてください。`Authorization` ヘッダーを設定すると、Claude Code はそれをサーバーの認証情報として使用し、そのサーバーでは OAuth にフォールバックしません。

### カスタム認証に動的ヘッダーを使用する

Kerberos、短命トークン、内部 SSO などの認証で接続時に生成されるヘッダーが必要な場合は、サーバーの `headersHelper` にコマンドを設定してください。Claude Code は接続時にそれを実行し、その出力を送信するヘッダーにマージします。この例ではスクリプトを使用します。

```json theme={null}
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "/opt/bin/get-mcp-auth-headers.sh"
    }
  }
}
```

コマンドはインラインにすることもできます。

```json theme={null}
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "echo '{\"Authorization\": \"Bearer '\"$(get-token)\"'\"}'"
    }
  }
}
```

**要件：**

* コマンドは文字列キーと値のペアの JSON オブジェクトを stdout に書き込む必要があります
* Claude Code はコマンドをシェルで実行し、10 秒後にそれを放棄します
* Claude Code は[サーバーを設定した場所](#where-the-helper-runs)によってコマンドの作業ディレクトリを選択するため、スクリプトを絶対パスとして指定するか、`PATH` に配置してください
* 動的ヘッダーは同じ名前の静的 `headers` を上書きします

Claude Code は、[プロジェクトおよびローカルスコープサーバーの信頼ルール](#trust-a-folder-before-its-headershelper-runs)によって実行が許可されると、接続ごとに、つまりセッション開始時と再接続時に、ヘルパーを新たに実行します。結果はキャッシュされないため、トークンの再利用はスクリプト側で行う必要があります。

ツール呼び出しが `401 Unauthorized` または `403 Forbidden` を返す場合、Claude Code は同じルールの下で自動的にヘルパーを再実行し、新しいヘッダーで再接続して、呼び出しを 1 回再試行します。その再試行も失敗した場合にのみ、Claude Code は `/mcp` でサーバーを認証が必要としてマークします。

ヘルパーの出力に `Authorization` ヘッダーが含まれている場合、Claude Code はその認証情報をサーバーの認証として使用し、そのサーバーでは OAuth にフォールバックしません。

サーバーが接続中にヘルパーの認証情報を拒否する場合、Claude Code はサーバーを認証が必要としてマークする代わりに、接続が失敗したことを報告します。ヘルパーが返す認証情報を修正してから、`/mcp` から再接続してヘルパーを再実行してください。

Claude Code はヘルパーを実行するときに、これらの環境変数を設定します。

| 変数 | 値 |
| :- | :- |
| `CLAUDE_CODE_MCP_SERVER_NAME` | MCP サーバーの名前 |
| `CLAUDE_CODE_MCP_SERVER_URL` | MCP サーバーの URL |
| `CLAUDE_PLUGIN_ROOT` | プラグインのルートディレクトリ。[プラグイン](https://code.claude.com/docs/ja/plugins/components.md#mcp-servers)がサーバーを提供する場合にのみ設定されます |

これらを使用して、複数の MCP サーバーに対応する単一のヘルパースクリプトを作成してください。

プラグイン提供の `headersHelper` はプラグインの [`${user_config.*}`](https://code.claude.com/docs/ja/plugins/manifest-reference#user-configuration) 値を参照できません。コマンドはシェルを通じて実行されるためです。Claude Code はサーバーを設定ミスとして[エラー](https://code.claude.com/docs/ja/errors.md#plugin-command-references-user-config)で報告し、値を置換しません。代わりに、シェル解析されない `headers` フィールドに `${user_config.KEY}` を配置するか、ヘルパースクリプトに設定ファイルから値を読み込ませてください。v2.1.207 より前は、`headersHelper` は `${user_config.*}` 値を置換していました。

#### ヘルパーが実行される場所

Claude Code は、サーバーを宣言する設定から `headersHelper` コマンドの作業ディレクトリを選択します。Claude が Bash で実行する `cd` はそれを移動しません。[`/cd`](https://code.claude.com/docs/ja/permissions#move-the-session-to-another-directory) はセッションのプライマリ作業ディレクトリから実行されるサーバーについてのみ移動します。以下の各行は、`headersHelper` コマンドの相対パスが解決される基準のディレクトリを示します。

| サーバーを設定した場所 | 作業ディレクトリ |
| :- | :- |
| [プラグイン](https://code.claude.com/docs/ja/plugins/components.md#mcp-servers) | プラグインのルートディレクトリ |
| プロジェクト `.mcp.json` または [ローカルスコープ](#local-scope)サーバー | サーバーが宣言されているプロジェクトディレクトリ |
| プロジェクト内のエージェントファイル、SDK の `mcpServers` オプションまたは `setMcpServers()` メソッドからのサーバー、または [`--mcp-config`](https://code.claude.com/docs/ja/cli-reference) | セッションの[プライマリ作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories) |
| [ユーザースコープ](#user-scope)、[管理 MCP](https://code.claude.com/docs/ja/managed-mcp.md)、[claude.ai コネクタ](#use-mcp-servers-from-claude-ai)、またはプロジェクト外のエージェントファイル（`--add-dir` ディレクトリからのものを含む） | 設定ディレクトリ（[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) を設定していない場合は `~/.claude`） |

v2.1.238 より前は、Claude Code はユーザースコープ、管理、および claude.ai コネクタサーバーのヘルパー、およびプロジェクト外のエージェントファイルのヘルパーも、Claude Code を起動したディレクトリから実行していました。

#### ヘルパーが読み取ることができる変数

リポジトリまたはプラグインが提供する `headersHelper` は自分で書いたものではないコマンドであるため、Claude Code はそれを、`ANTHROPIC_API_KEY` などの環境内の認証情報変数を除いた状態で実行します。これが適用されるかどうかは、サーバーを設定した場所によって決まります。

* **削除される**：プロジェクト `.mcp.json` またはプラグイン内のサーバー、およびプロジェクトまたは `--add-dir` ディレクトリからのエージェントファイル内のインラインサーバー
* **削除されない**：[ユーザー](#user-scope)または[ローカルスコープ](#local-scope)、[管理 MCP](https://code.claude.com/docs/ja/managed-mcp.md)、[claude.ai コネクタ](#use-mcp-servers-from-claude-ai)のサーバー、または SDK や [`--mcp-config`](https://code.claude.com/docs/ja/cli-reference) から提供されるサーバー、および `~/.claude/agents/` からのエージェントファイル、管理設定からのエージェントファイル、または `--agents` で渡されたエージェントファイル内のインラインサーバー

Git の `GIT_CONFIG_KEY_<n>` 変数を除き、Claude Code は環境から、大文字・小文字を問わず `TOKEN`、`SECRET`、`PASSWORD`、`KEY`、または `AUTH` を含む名前など、認証情報のように見える名前を持つすべての変数を削除します。したがって、`ANTHROPIC_API_KEY` と `MY_REGISTRY_TOKEN` の両方が削除されます。Claude Code は、`ANTHROPIC_CUSTOM_HEADERS` など、名前がそのパターンに従わない認証情報変数の固定リストも削除します。

これがヘルパーに適用される場合は、スクリプトにファイルまたは認証情報ストアから認証情報を読み込ませてください。サーバーの `url` に `MY_REGISTRY_TOKEN` など[これらの変数のいずれかの実際の値が含まれる](#environment-variable-expansion-in-mcp-json)場合、ヘルパーが受け取る `CLAUDE_CODE_MCP_SERVER_URL` の値でも、その部分が `REDACTED` に置き換えられます。

#### headersHelper が実行される前にフォルダーを信頼する

Claude Code は `headersHelper` を任意のシェルコマンドとして実行します。プロジェクト `.mcp.json` 内のサーバーまたは[ローカルスコープ](#local-scope)のサーバーの場合、サーバーが宣言されているプロジェクトディレクトリの[信頼ダイアログ](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)を受け入れた後にのみ、ヘルパーを実行します。v2.1.238 より前は、`claude -p` または SDK セッションはこれらのヘルパーを信頼をチェックせずに実行しており、対話セッションは親フォルダーを信頼した時点で実行していました。

* **カウントされない信頼**：親フォルダーの信頼、および `claude -p` または SDK セッションが[設定ファイルのフック](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder)に対して取得する自動信頼
* **フォルダーを信頼するまで**：Claude Code は静的 `headers` のみでサーバーを接続します。`claude -p` または SDK セッションでは、さらにサーバーごとに 1 行の [`headersHelper not run`](https://code.claude.com/docs/ja/errors#headershelper-not-run) を stderr に出力し、信頼を付与する方法を示します。
* **ダイアログなしで信頼する**：`~/.claude.json` で `projects["<path>"].hasTrustDialogAccepted` を `true` に設定してください。`<path>` は、[プロジェクト許可ルールとワークスペース信頼](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)で説明されている、Claude Code が信頼のキーとするフォルダーです。

Claude Code は[エージェントファイル](https://code.claude.com/docs/ja/sub-agents.md#scope-mcp-servers-to-a-subagent)でインライン宣言されたサーバーにも同じルールを適用し、そのエージェントファイルの出所をチェックします。出所とは、プロジェクト（その `.claude/agents/` ディレクトリ内のファイルの場合）、または `--add-dir` ディレクトリです。[そのプロジェクトまたはディレクトリ自体を信頼する](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder)まで、Claude Code はサーバーをまったくロードしないため、そのヘルパーも実行されません。

### ヘッダーを必要とするゲートウェイの背後にある MCP サーバーにサインインする

ゲートウェイが `X-API-Key` などのヘッダーを必要とし、Claude Code がそれを送信しない場合、MCP サーバーへの OAuth サインインは失敗します。Claude Code にそのヘッダーを送信させるには、サーバーの設定にヘッダーを追加し、Claude Code v2.1.299 以降を使用してください。

* **[設定](#mcp-installation-scopes)を編集できるサーバー**：[`headers`](#example-with-variable-expansion) で設定するか、[`headersHelper`](#use-dynamic-headers-for-custom-authentication) から返してください
* **[管理 MCP](https://code.claude.com/docs/ja/managed-mcp.md) または[プラグイン](#plugin-provided-mcp-servers)が提供するサーバー**：管理者またはプラグインの作成者に、サーバーのエントリにヘッダーを追加するよう依頼してください

Claude Code は、`Authorization` を除く設定済みのヘッダーを、サーバーのオリジンに送信するサインイン、トークンリフレッシュ、およびトークン失効のリクエストに追加します。サーバーのオリジンとは、その `url` のスキーム、ホスト、およびポートです。ヘッダーを必要とするゲートウェイは、認可ページまたは別のオリジンにある認可サーバーで、引き続きサインインを止める可能性があります。

* **認可ページ**：このページへのサインインはブラウザーで行いますが、ブラウザーは設定済みのヘッダーを送信しません。ブラウザーにページではなくゲートウェイのエラーが表示される場合は、ゲートウェイの運用者に、ヘッダーなしでページを通過させるよう依頼してください。
* **別のオリジンにある認可サーバー**：そのサーバーの前にあるゲートウェイもヘッダーを必要とする場合、サインインはそこで失敗します。そのゲートウェイの運用者に、ヘッダーなしで OAuth リクエストを通過させるよう依頼してください。

## JSON 設定から MCP サーバーを追加する

MCP サーバーの JSON 設定がある場合は、直接追加できます：

**1. JSON から MCP サーバーを追加する**

```bash theme={null}
# 基本的な構文
claude mcp add-json <name> '<json>'

# 例：JSON 設定を使用して HTTP サーバーを追加する
claude mcp add-json weather-api '{"type":"http","url":"https://api.weather.com/mcp","headers":{"Authorization":"Bearer token"}}'

# 例：JSON 設定を使用して stdio サーバーを追加する
claude mcp add-json local-weather '{"type":"stdio","command":"/path/to/weather-cli","args":["--api-key","abc123"],"env":{"CACHE_DIR":"/tmp"}}'

# 例：事前設定された OAuth 認証情報を使用して HTTP サーバーを追加する
claude mcp add-json my-server '{"type":"http","url":"https://mcp.example.com/mcp","oauth":{"clientId":"your-client-id","callbackPort":8080}}' --client-secret
```

**2. サーバーが追加されたことを確認する**

```bash theme={null}
claude mcp get weather-api
```

> [!TIP]
>
> ヒント：
>
> * JSON がシェルで適切にエスケープされていることを確認してください
> * JSON をパイプで渡すには、JSON の代わりに `-` を指定します：`cat server.json | claude mcp add-json <name> -`。このコマンドは Claude Code セッションの外で実行してください。Claude Code v2.1.327 以降が必要です。
> * JSON は MCP サーバー設定スキーマに準拠する必要があります
> * `--scope user` を使用して、プロジェクト固有のサーバーの代わりにユーザー設定にサーバーを追加できます

## Claude Desktop から MCP サーバーをインポートする

Claude Desktop で MCP サーバーを既に設定している場合は、それらをインポートできます：

**1. Claude Desktop からサーバーをインポートする**

```bash theme={null}
# 基本的な構文 
claude mcp add-from-claude-desktop 
```

**2. インポートするサーバーを選択する**

コマンドを実行した後、インポートするサーバーを選択できる対話的なダイアログが表示されます。

**3. サーバーがインポートされたことを確認する**

```bash theme={null}
claude mcp list 
```

`claude mcp` コマンドで追加されたサーバー名には、文字、数字、ハイフン、アンダースコアのみを含めることができます。Claude Desktop はその制限を適用しないため、スペースなどの他の文字を含む名前を持つ Claude Desktop サーバーはインポートできません。インポートは拒否された各名前を報告し、選択した他のサーバーはインポートします。

> [!TIP]
>
> ヒント：
>
> * この機能は macOS と Windows Subsystem for Linux（WSL）でのみ機能します
> * これらのプラットフォームの標準的な場所から Claude Desktop 設定ファイルを読み取ります
> * `--scope user` フラグを使用してサーバーをユーザー設定に追加します
> * インポートされたサーバーは、名前に文字、数字、ハイフン、アンダースコアのみが含まれている場合、Claude Desktop と同じ名前を保持します。Claude Code は他の文字を含む名前を持つサーバーを報告し、スキップします
> * 同じ名前のサーバーが既に存在する場合、数値サフィックスが付与されます（例：`server_1`）

## claude.ai の MCP サーバーを使用する

[claude.ai](https://claude.ai) アカウントで Claude Code にログインしている場合、claude.ai に追加した MCP サーバー（[connectors](https://claude.com/docs/connectors) として知られています）は Claude Code で自動的に利用可能になります。

**1. claude.ai で MCP サーバーを設定する**

[claude.ai/customize/connectors](https://claude.ai/customize/connectors) でサーバーを追加します。Team および Enterprise プランでは、[Owner が組織用にサーバーを追加できます](https://claude.com/docs/connectors/custom/add-unlisted)。ターミナルから始めるには、[ターミナルからコネクタを追加する](#add-a-connector-from-your-terminal)を参照してください。

**2. MCP サーバーを認証する**

claude.ai で必要な認証ステップを完了します。

**3. Claude Code でサーバーを表示および管理する**

Claude Code で、次のコマンドを使用します。

```text wrap theme={null}
/mcp
```

claude.ai からのサーバーはリストに表示され、claude.ai から来たことを示すインジケーターが付きます。

Anthropic は、ユーザーや Owner が追加しなくても、いくつかのコネクタを自ら提供しています。[Claude Docs](https://code.claude.com/docs/ja/artifacts.md#write-a-document-with-claude-docs) が利用可能なアカウントでは、`/mcp` にセットアップなしで `claude.ai Claude Docs` が表示され、他の人向けのドキュメントを依頼すると Claude がそれを使用します。このコネクタだけをオフにするには、[claude.ai コネクタを無効にする](#disable-claude-ai-connectors)を参照してください。

Claude Code は、組織が claude.ai で認証を管理している場合、`/mcp` および [`/plugin`](https://code.claude.com/docs/ja/plugins/install) マネージャーで connector を `managed` としてマークします。Managed ステータスは、Claude Code が connector に接続する方法や、組織の[ツール制御](#organization-controls-on-connector-tools)を適用する方法を変更しません。

まだサインインしたことのない Connector は、claude.ai セクションの最後にある `Show unused connectors` 行の背後に折りたたまれているため、組織がプロビジョニングしたリストがパネルを満たしません。その行を選択して展開します。以前にサインインした Connector は、現在再認証が必要な場合でも表示されたままです。

claude.ai からの Connector は、アクティブな[認証方法](https://code.claude.com/docs/ja/authentication.md#authentication-precedence)が claude.ai サブスクリプションログインである場合にのみ取得されます。以前に `/login` を実行した場合でも、次の場合は読み込まれません。

* `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、または `apiKeyHelper` がアクティブ
* Amazon Bedrock や Google Cloud の Agent Platform などのサードパーティプロバイダーがアクティブ
* `ANTHROPIC_PROFILE`、フェデレーション変数、またはアクティブな [Anthropic プロファイル](https://code.claude.com/docs/ja/authentication.md#anthropic-profiles-and-federation-credentials)が認証情報を提供
* `CLAUDE_CODE_OAUTH_TOKEN` が [`claude setup-token`](https://code.claude.com/docs/ja/authentication#generate-a-long-lived-token) からのトークンを保持している

`/mcp` が追加した connector をリストしない場合は、`/status` を実行してどの authentication method がアクティブであるかを確認します。その環境変数を設定解除し、`apiKeyHelper` 設定を削除するか、[profile をオフに切り替え](https://code.claude.com/docs/ja/authentication.md#anthropic-profiles-and-federation-credentials)、`/login` を実行して claude.ai アカウントを選択します。

一時的なネットワーク問題により、セッション開始時に connector リストが読み込まれない場合、Claude Code はバックグラウンドで最大 3 回再試行し、再試行が成功すると connector が表示されます。まだ表示されていない場合は、Claude Code を再起動してリストを再度取得します。

`/mcp` が connector を `session token rejected` として表示する場合、またはその詳細ビューが [`claude.ai rejected the session token`](https://code.claude.com/docs/ja/errors#claude-ai-rejected-the-session-token) を表示する場合、claude.ai は Claude Code ログインからのトークンを拒否しました。connector を再度認証しても、connector 自体の認証が拒否されたわけではないため、この状態はクリアされません。クリアするには、以下を実行します。

1. `/login` を実行して再度サインインします。
2. `/mcp` から connector を再度接続します。

v2.1.222 より前では、Claude Code は connector を認証が必要として マークしていました。これを認証しても解決しませんでした。

Claude Code で追加したサーバーは、同じ URL を指す claude.ai connector よりも[優先](#scope-hierarchy-and-precedence)されます。これが発生すると、`/mcp` は connector を hidden としてリストし、代わりに connector を使用する場合は重複を削除する方法を表示します。

Microsoft 365、Gmail、Google Calendar などの一部の Anthropic ホスト connector は、アップストリーム ID プロバイダーが claude.ai が登録したリダイレクト URL のみを受け入れるため、Claude Code からのローカル OAuth をサポートしていません。`claude mcp add` または `.mcp.json` で追加したサーバーがこれらのホストの 1 つを指し、`/mcp` から、または `claude mcp login` でサインインすると、Claude Code は [`is Anthropic-hosted and doesn't support local OAuth`](https://code.claude.com/docs/ja/errors#anthropic-hosted-and-doesnt-support-local-oauth) を表示し、代わりに [claude.ai/customize/connectors](https://claude.ai/customize/connectors) でサービスを接続するよう指示します。

`claude mcp remove <name>` でエントリを削除し、claude.ai でサービスを接続した後、connector は Claude Code に自動的に表示されます。

### ターミナルからコネクタを追加する

リモート MCP サーバーをコネクタとして claude.ai アカウントに追加するには、任意の名前とサーバーの `https://` アドレスを指定して `claude mcp add --web` を実行します。これには、Pro、Max、または Ultra プランでの claude.ai ログインと Claude Code v2.1.330 以降が必要です。Team または Enterprise プランでは、v2.1.332 以降が必要です。

コネクタは claude.ai アカウント上に存在するため、Claude Code の設定は変更されません。代わりにサーバーを Claude Code の設定に追加する場合や、スコープ、ヘッダー、OAuth オプションを設定する場合は、[`claude mcp add --transport http`](#option-1-add-a-remote-http-server) を使用します。

> [!NOTE]
>
> Team または Enterprise プランでは、ステップ 1 のコマンドを実行してから、ステップ 2 の代わりに [Team または Enterprise プランでコネクタを追加する](#add-a-connector-on-a-team-or-enterprise-plan)の手順に従ってください。

**1. コマンドを実行する**

コマンドを実行します。アドレスに `?` または `&` が含まれる場合は、シェルがアドレス全体を渡せるように引用符で囲みます。

たとえば、Notion サーバーを追加するには次のようにします。

```bash theme={null}
claude mcp add --web notion https://mcp.notion.com/mcp
```

通常、Claude Code はブラウザで claude.ai を開きます。SSH 経由の場合など、ブラウザが開かない場合は、コマンドが出力するリンクにアクセスします。claude.ai では、Claude Code がサインインしているのと同じアカウントと組織を使用してください。コマンドは、それらの情報がある場合に出力します。

次の 2 つのケースでは、コマンドは待機せずに終了しますが、どちらも正常な動作です。

* **コマンドが `already connected` または `needs no sign-in from you` と表示する場合**: ブラウザは開きません。ステップ 4 に進みます。
* **Claude がコマンドを実行した場合、コマンドの入力または出力をパイプした場合、または[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)内にいる場合**: コマンドはリンクとクリックすべき項目を出力して終了します。ステップ 2 を実行してから、ステップ 4 に進みます。

**2. claude.ai で完了する**

コマンドは、claude.ai で次のどれを行うべきかを出力します。

* **Connect をクリックする**: アドレスが [Anthropic Directory](https://claude.ai/directory) の[検証済みリスティング](https://claude.com/docs/connectors/verification)と一致しています。コネクタには、入力した名前ではなくリスティングの名前が付けられます。
* **コネクタを追加してから接続する**: Claude Code はアドレスを検証済みリスティングと一致させられませんでした。開いたフォームで名前とアドレスを確認し、追加する前にそのサーバーが信頼できることを確認してください。
* **接続を完了する**: そのアドレスのコネクタがすでにアカウントに存在します。開いたページでサインインするか、[claude.ai/customize/connectors](https://claude.ai/customize/connectors) で接続します。ページに Connect が表示されず、コマンドがまだ待機している場合は、Enter を押して、サインインなしでサーバーが動作するかどうかを確認します。

**3. コマンドの完了を待つ**

コマンドは作業中に claude.ai を確認し、コネクタが接続されると自動的に終了します。すぐに確認するには、Enter を押します。

待機時間は最大 10 分です。それ以上かかる場合は、claude.ai で完了してからコマンドを再度実行します。

**4. コネクタのツールを読み込む**

開いているセッションで `/reload-plugins` を実行します。これによりコネクタも再読み込みされます。または、新しいセッションを開始します。その後、`/mcp` を実行してコネクタが表示されていることを確認します。

Claude Code でコネクタの使用を停止するには、[claude.ai コネクタを無効にする](#disable-claude-ai-connectors)を参照してください。アカウントから削除するには、[claude.ai/customize/connectors](https://claude.ai/customize/connectors) にアクセスします。`claude mcp remove` でコネクタを削除することはできません。

#### Team または Enterprise プランでコネクタを追加する

Team または Enterprise プランでは、Owner が組織用にコネクタを追加し、メンバーがそれを接続します。`claude mcp add --web` を実行すると、Claude Code はアドレスを組織のコネクタおよびコネクタディレクトリと照合します。[ステップ 2](#add-a-connector-from-your-terminal) の代わりに、該当するケースに従ってください。

* **組織がそのアドレスで追加したコネクタの場合**: 開いたページでサインインするか、[claude.ai/customize/connectors](https://claude.ai/customize/connectors) で接続します。その後、[ステップ 3](#add-a-connector-from-your-terminal) から続行します。
* **組織が追加していない検証済みリスティングの場合**: claude.ai に **Request** ボタン、または誰が追加できるかについての注記が表示されます。コネクタを追加できる場合は、リスティングから追加して接続し、[ステップ 3](#add-a-connector-from-your-terminal) から続行します。それ以外の場合は、**Request** をクリックするか、Owner に依頼します。コマンドがまだ待機している場合は Enter を押すと、`claude.ai doesn't list` で終了します。組織が追加した後に、コマンドを再度実行します。
* **その他のアドレスの場合、または `Claude Code couldn't check this address` というメッセージが表示された場合**: コマンドは停止します。[claude.ai/customize/connectors](https://claude.ai/customize/connectors) でコネクタを探してください。見つかった場合は接続し、開いているセッションで `/reload-plugins` を実行するか、新しいセッションを開始します。見つからない場合は、claude.ai の [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) で追加するよう Owner に依頼するか、可能であれば自分でそこで追加します。その後、コマンドを再度実行します。

#### `claude mcp add --web` のメッセージ

各行はメッセージの一部を引用しています。

行に続行すると記載されている場合を除き、コマンドはそのメッセージで停止します。

| メッセージ | 対処方法 |
| :- | :- |
| `--web isn't available with` または `--web is off here` | `--web` には[フィーチャーフラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)が必要です。取得をオフにしている場合は、オンに戻してください。それ以外の場合（[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)や [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) を使用している場合など）は、`--transport http` でサーバーを Claude Code の設定に追加します。 |
| `--web isn't available yet` | バージョンとプランが[このコマンドをサポートしている](#add-a-connector-from-your-terminal)ことを確認してから、再試行してください。プランの確認が完了していない可能性があります。メッセージが消えない場合は、`--transport http` でサーバーを Claude Code の設定に追加します。Team または Enterprise プランでは、代わりに [Team または Enterprise プランでコネクタを追加する](#add-a-connector-on-a-team-or-enterprise-plan)の **その他のアドレス** のケースに従うこともできます。 |
| `--web takes only a name and an https address` | メッセージに示されたオプションを削除するか、`--web` を外して `--transport http` を使用します |
| `The name must be 1 to 128 characters` | メッセージに示された制限を満たすように名前を変更します |
| `--web needs a name, then an https:// address` | 最初に名前を指定し、次に `https://` を含む完全なアドレスを指定します: `claude mcp add --web <name> <url>` |
| `--web needs an https:// address` | アドレスを変更します。`http://` サーバーの場合は `--transport http` を使用します。 |
| `--web needs the host name in ASCII` | メッセージに表示されたホスト名を使用するようにアドレスを変更します |
| `claude.ai connectors connect from Anthropic's servers` | `--transport http` でサーバーを Claude Code の設定に追加します |
| `That address looks like it has a secret` | シークレットを削除して再試行するか、メッセージの指示どおり [claude.ai/customize/connectors](https://claude.ai/customize/connectors) を使用します |
| `Claude Code didn't find that address` または `Claude Code couldn't check this address` | [Team または Enterprise プランでコネクタを追加する](#add-a-connector-on-a-team-or-enterprise-plan)の **その他のアドレス** のケースに従います |
| `Claude Code couldn't reach claude.ai` | 再試行してください。失敗が続く場合は、ネットワーク接続を確認します。 |
| `Claude Code couldn't read your claude.ai connectors` | [claude.ai ログインがアクティブであること](#use-mcp-servers-from-claude-ai)、[コネクタがオフになっていないこと](#disable-claude-ai-connectors)、[`CLAUDE_CODE_SAFE_MODE`](https://code.claude.com/docs/ja/env-vars#variables) が設定されていないこと、ネットワークが claude.ai を許可していることを確認します |
| `Your organization manages this computer's MCP servers` | [マネージド設定](https://code.claude.com/docs/ja/managed-mcp.md)にサーバーを追加するよう管理者に依頼します |
| `Your MCP settings or your organization's policy don't allow` | [`deniedMcpServers` と `allowedMcpServers`](https://code.claude.com/docs/ja/managed-mcp#policy-based-control-with-allowlists-and-denylists) を確認するか、管理者に問い合わせます |
| `A connector at that address is on your claude.ai account, but Claude Code can't use it` | コマンドを実行したプロジェクトで `/mcp` を実行し、コネクタをオンにします。MCP 設定または組織のポリシーによってブロックされている場合は、`deniedMcpServers` と `allowedMcpServers` を確認するか、管理者に問い合わせます。 |
| `turned off by your organization's connector settings` | コネクタへのアクセスを Owner に依頼します |
| `Stopped waiting after 10 minutes` | メッセージの残りの部分の指示に従います |
| `claude.ai doesn't list` | 組織がコネクタを追加した後に、コマンドを再度実行します |
| `works without a sign-in, but claude.ai hasn't marked it as connected` | Claude Code はコネクタのツールを読み込みません。`--transport http` でサーバーを Claude Code の設定に追加します。 |
| `claude.ai didn't say whether` | [claude.ai/customize/connectors](https://claude.ai/customize/connectors) でコネクタが接続されていることを確認してから、`/reload-plugins` を実行します |
| `Claude Code can't tell if` | [claude.ai/customize/connectors](https://claude.ai/customize/connectors) でコネクタが接続されていることを確認してから、`/reload-plugins` を実行します |
| `Claude Code couldn't check the claude.ai connector directory` | コマンドは続行されます。ディレクトリに掲載されているサーバーであっても、コマンドはカスタムコネクタのフォームを開くリンクを表示します。追加する前に名前とアドレスを確認してください。 |
| `Your claude.ai account already has a connector` | コマンドは続行されます。claude.ai でアドレスがすでに追加済みと表示された場合は、代わりにそのコネクタを接続します。 |
| `MCP server has the same address` | コマンドは続行されます。対話型セッションでは引き続き Claude Code の設定にあるサーバーが使用されるため、コネクタを使用するには、そのサーバーを削除するか[オフにします](#disable-a-server-without-removing-it)。 |
| `isn't connected yet` | メッセージが `Stopped waiting` で始まる場合を除き、コマンドは続行されます。Claude Code がサインインしているアカウントと組織で claude.ai での操作を完了します。 |
| `Couldn't check with claude.ai` | メッセージが `Stopped waiting` で始まる場合を除き、コマンドは続行され、試行を続けます。失敗が続く場合は、ネットワークを確認するか `claude auth login` を実行してから、コマンドを再度実行します。 |
| `Claude Code can't read your claude.ai connectors, so it won't check again` | コマンドは続行されますが、確認は停止します。Enter を押して再試行します。それも失敗する場合は、`claude auth login` を実行してから、コマンドを再度実行します。 |
| `Claude Code can't tell yet whether` | コマンドは続行されます。claude.ai での操作が完了したら、Enter を押します。 |

### コネクタが Claude Code に到達する方法

次の表は、claude.ai コネクタが各種類のセッションにどのように届くか、そしてそこでどの設定がコネクタを制御するかを示しています。デスクトップアプリの WSL セッションについては、[ターミナルまたはコネクタが利用できない場合](https://code.claude.com/docs/ja/desktop-wsl.md#check-for-the-terminal-and-connectors)を参照してください。

| セッションが実行される場所 | Connector がどのように到達するか | 何が connector を管理するか |
| :- | :- | :- |
| Terminal、[VS Code](https://code.claude.com/docs/ja/vs-code.md)、[JetBrains](https://code.claude.com/docs/ja/jetbrains.md)、および [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/claude-code-features.md) セッション | Claude Code が claude.ai から取得 | このセクションの設定および [管理対象 MCP 設定](https://code.claude.com/docs/ja/managed-mcp.md) |
| [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) | クラウドホストが渡す | claude.ai 組織設定、および [allowlist と denylist](https://code.claude.com/docs/ja/managed-mcp.md#policy-based-control-with-allowlists-and-denylists) 設定がセッションに到達し、セッションを実行するホスト上の `managed-mcp.json` |
| [デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)のローカルセッションおよび SSH セッション | デスクトップアプリがインプロセスで配信する | 組織の[コネクタツールコントロール](#organization-controls-on-connector-tools)の `blocked` エントリ、および管理設定の [`disableClaudeAiConnectors`](#disable-claude-ai-connectors) |

クラウドセッションでは、クラウドホストが別の URL でコネクタを渡すことがあるため、コネクタの URL に対する許可リストや拒否リストのエントリが一致しない場合があります。そこでコネクタをブロックするには、たとえば[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)で、自分のサーバーだけを `serverUrl` または `serverCommand` で列挙する[管理設定に限定した許可リスト](https://code.claude.com/docs/ja/managed-mcp.md#restrict-the-allowlist-to-managed-settings-only)を設定します。

デスクトップアプリのローカルセッションおよび SSH セッションでは、許可リストと `managed-mcp.json` はコネクタをフィルタリングしません。Claude Desktop v19.9903.0 以降では、管理設定の拒否リストのエントリでそこでのコネクタをブロックできます。

### Connector tools の組織コントロール

組織は [claude.ai connectors](https://claude.com/docs/connectors) に tool ごとのコントロールを設定できます。Claude Code はこれらの設定をスタートアップ時に読み取り、ローカルで実行します。ただし、デスクトップアプリの[ローカルセッションと SSH セッション](#how-connectors-reach-claude-code)は除きます。そこでは、デスクトップアプリは connector を配信する前に `blocked` tool を保留し、`ask` 設定は Claude Code に到達しないため、すべての呼び出しでプロンプトを表示する代わりに、セッションの通常の[権限ルール](https://code.claude.com/docs/ja/permissions.md)をそれらの tool に適用します。Claude Code が connector 自体を取得するセッションでは、`/mcp` を実行して、各 tool に適用される設定を connector で確認します。

* **ツールが `ask` に設定されている場合**: Claude Code は Claude が行う呼び出しのたびに、`Your organization requires approval for this tool` という理由とともにプロンプトを表示します。このプロンプトは、`acceptEdits`、`auto`、`bypassPermissions` の[権限モード](https://code.claude.com/docs/ja/permissions.md#permission-modes)でも表示されます。ターミナルでは、選択を保存できません。一致する[許可ルール](https://code.claude.com/docs/ja/permissions.md)があってもプロンプトはスキップされません。`dontAsk` モード、またはプロンプトに応答する手段のない `-p` 実行では、Claude Code は代わりに呼び出しを拒否します。
* **ツールが `blocked` に設定されている場合**: Claude Code は Claude に見える前にツールを除外するため、そのツールが Claude のツールリストに表示されることはありません。Claude Code がコネクタを自ら取得するセッションでは、`/mcp` のツールリストには引き続きそのツールが表示され、`turned off by your organization` とマークされます。

デスクトップアプリと claude.ai チャットは同じ `blocked` 設定を適用するため、Claude はそこでもブロックされた tool を使用できず、デスクトップアプリのセッションから tool を保留しながらチャットで利用可能に保つことはできません。デスクトップアプリは tool がすべてブロックされている connector をスキップします。

### コネクタにファイルを送信する

ファイル転送をサポートするコネクタにコンピューターからファイルを送信するには、ファイルを指定して Claude に依頼します。

```text wrap theme={null}
今日起票したチケットに ./reports/q3-summary.pdf を添付して
```

[権限プロンプト](#approve-files-sent-to-a-connector)が表示された場合は承認します。

#### ファイル転送の要件

ファイル転送はベータ版であり、次の要件があります。

* **セッション**: ターミナルまたは [VS Code](https://code.claude.com/docs/ja/vs-code.md) で開始する対話型のローカルセッション
* **バージョン**: Claude Code v2.1.333 以降
* **設定**: [フィーチャーフラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオン、[Code Mode](https://code.claude.com/docs/ja/code-mode.md) がオフで、カスタムの `ANTHROPIC_BASE_URL` 値がないこと
* **コネクタ**: claude.ai で [Anthropic Directory](https://claude.ai/directory) から追加したもの。Google Drive、Gmail、Microsoft 365 は、代わりに独自のファイルツールを使用します。
* **ファイルサイズ**: 最大 499 MiB

Team および Enterprise プランでは、[**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) の **File uploads to connectors** 設定をオンにするよう [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) にも依頼してください。Owner がこの設定をオンにできない場合は、[ファイル転送を使用できない組織](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them#h_b21b85d4ad)を参照してください。Owner は、この設定で Google Drive、Gmail、Microsoft 365 へのアップロードをブロックすることはできません。

#### コネクタに送信するファイルを承認する

Google Drive、Gmail、Microsoft 365 以外の各コネクタについて、コンピューターからそのコネクタへの最初のファイル転送の前に、auto モードや `bypassPermissions` モードであっても権限プロンプトが表示されます。`dontAsk` モードではその転送は失敗するため、別の権限モードで承認してください。

それ以外に送信するファイルは、権限モードと[ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)が許可する限り、プロンプトなしで送信できます。これには、同じコンピューター上の後続のセッションで送信するファイルや、Google Drive、Gmail、Microsoft 365 へのすべてのアップロードが含まれます。

### claude.ai connector を無効にする

Claude Code が[自ら取得する](#how-connectors-reach-claude-code) claude.ai コネクタをオフにするには、任意の設定スコープで [`disableClaudeAiConnectors`](https://code.claude.com/docs/ja/settings-reference#disableclaudeaiconnectors) 設定を `true` に設定します。

```json theme={null}
{
  "disableClaudeAiConnectors": true
}
```

`ENABLE_CLAUDEAI_MCP_SERVERS` 環境変数を `false` に設定することもできます。これは現在のシェルセッションに対して同じ効果があります。

```bash theme={null}
ENABLE_CLAUDEAI_MCP_SERVERS=false claude
```

クラウドホストが配信するコネクタは、`disableClaudeAiConnectors` を設定してもオンのままです。デスクトップアプリのローカルセッションおよび SSH セッションでは、この設定は[そのセッションに届く管理設定](https://code.claude.com/docs/ja/desktop.md#managed-settings)からのものだけが適用され、Claude Desktop v6.6395.0 以降が必要です。Claude Docs など、Anthropic がサインインなしで追加する一部のコネクタは、これらのセッションではオンのままです。

Claude Code が取得するコネクタを個別にブロックするには、それらを [`deniedMcpServers`](https://code.claude.com/docs/ja/managed-mcp#how-servername-entries-match) リストに追加します。また、`/mcp` を実行して、Claude Code が取得する任意のコネクタを現在のプロジェクトに限りオンまたはオフに切り替えることもできます。

## Claude Code を MCP サーバーとして使用する

Claude Code 自体を MCP サーバーとして使用して、他のアプリケーションが接続できるようにすることができます。

```bash theme={null}
# Claude を stdio MCP サーバーとして起動する
claude mcp serve
```

このコマンドは、クライアントが stdin と stdout を介して接続するのを待機している間、ターミナルで実行され続けます。

Claude Desktop でこれを使用するには、claude\_desktop\_config.json にこの設定を追加します。

```json theme={null}
{
  "mcpServers": {
    "claude-code": {
      "type": "stdio",
      "command": "claude",
      "args": ["mcp", "serve"],
      "env": {}
    }
  }
}
```

> [!WARNING]
>
> **実行可能ファイルパスの設定**: `command` フィールドは Claude Code 実行可能ファイルを参照する必要があります。`claude` コマンドがシステムの PATH にない場合は、実行可能ファイルへの完全なパスを指定する必要があります。
>
> 完全なパスを見つけるには：
>
> ```bash theme={null}
> which claude
> ```
>
> 次に、設定で完全なパスを使用します。
>
> ```json theme={null}
> {
>   "mcpServers": {
>     "claude-code": {
>       "type": "stdio",
>       "command": "/full/path/to/claude",
>       "args": ["mcp", "serve"],
>       "env": {}
>     }
>   }
> }
> ```
>
> 正しい実行可能ファイルパスがない場合、`spawn claude ENOENT` などのエラーが発生します。

> [!TIP]
>
> ヒント：
>
> * Claude Desktop では、Claude にディレクトリ内のファイルを読み取り、編集などを行うよう依頼してみてください。
> * この MCP サーバーは Claude Code のツールのみを MCP クライアントに公開するため、独自のクライアントは個別のツール呼び出しのユーザー確認を実装する責任があります。

### MCP クライアントとしてバックグラウンドコマンドの出力を読み取る

`claude mcp serve` からの Bash または PowerShell の結果に `backgroundOutputPath` フィールドが含まれている場合、その呼び出しはコマンドを[バックグラウンド](https://code.claude.com/docs/ja/tools-reference.md#background-commands)で実行したままにしています。クライアントが呼び出しで `run_in_background: true` を設定すると、コマンドはバックグラウンドで実行されます。フォアグラウンドのコマンドも、タイムアウトに達すると[バックグラウンドに移行](https://code.claude.com/docs/ja/tools-reference.md#foreground-commands-that-move-to-the-background)することがあります。

このフィールドは結果の JSON テキストに含まれ、コマンドの出力ファイルのパスを保持します。

* **その時点までの出力を読み取るには**: クライアントからそのパスのファイルを開くか、パスを `file_path` としてサーバーの [`Read`](https://code.claude.com/docs/ja/tools-reference#read-tool-behavior) ツールに渡します
* **コマンドの終了を判定するには**: `npm test; echo DONE` のように、`command` の値に固定文字列を `echo` する処理を追加します。その文字列がファイルに現れた時点で、コマンドは終了しています。この文字列がない場合、終了を示すものは何もありません。Claude Code はファイルに最終行を追加せず、クライアントにも通知しないためです。
* **長い出力の末尾を読み取るには**: `file_path` のみを指定した `Read` は[最初のページ](https://code.claude.com/docs/ja/tools-reference.md#large-files)を返すか、ファイルがサイズ制限を超える場合は失敗します。`offset` と `limit` も渡してください。この方法はファイルサイズに関係なく機能します。
  1. `offset` と `limit` の両方を `1` に設定して `Read` を呼び出し、結果から `totalLines` を取得します
  2. `offset` を `totalLines` から 9 を引いた値に、`limit` を `10` に設定して、再度 `Read` を呼び出します
  3. 2 回目の呼び出しで返される最後の 10 行の中から、`echo` した文字列を探します

`backgroundOutputPath` フィールドには Claude Code v2.1.295 以降が必要です。

## MCP 出力制限と警告

MCP ツールが大きな出力を生成する場合、Claude Code はトークン使用量を管理して、会話コンテキストが圧倒されるのを防ぐのに役立ちます。

* **出力警告閾値**：いずれかの MCP ツール出力が固定の 10,000 トークンを超えると、[トランスクリプトビューアー](https://code.claude.com/docs/ja/interactive-mode.md#transcript-viewer)に警告が表示されます
* **設定可能な制限**：`MAX_MCP_OUTPUT_TOKENS` 環境変数を使用して、許可される最大 MCP 出力トークン数を調整できます
* **デフォルト制限**：デフォルトの最大値は 25,000 トークンです
* **スコープ**：環境変数は、独自の制限を宣言していないツールに適用されます。[`anthropic/maxResultSizeChars`](#raise-the-limit-for-a-specific-tool) を設定するツールは、`MAX_MCP_OUTPUT_TOKENS` に設定されている値に関係なく、テキストコンテンツに対してその値を代わりに使用します。画像データを返すツールは、引き続き `MAX_MCP_OUTPUT_TOKENS` の対象となります
* **制限を超える場合**：画像コンテンツのない成功した結果がトークン制限を超える場合、Claude Code はそれをファイルに保存し、会話内でファイルパスを名前とするメッセージに置き換えます。そのため、Claude はコンテンツが必要な場合にファイルを読み取ります。ファイルはセッションの `tool-results` ディレクトリ内の [`~/.claude/projects/`](https://code.claude.com/docs/ja/claude-directory#cleaned-up-automatically) に配置されます。
* **HTTP および SSE サーバーからのレスポンスサイズ**：[HTTP](#option-1-add-a-remote-http-server) または [SSE](#option-2-add-a-remote-sse-server) サーバーからのレスポンスが 16 MiB を超えると、Claude Code はその読み取りを停止し、リクエストは失敗します。この制限は、展開後の 1 つの JSON レスポンスボディ、またはイベントストリームの 1 つのイベントに適用されます。サーバーを管理している場合は、結果をページ分割するなどして、レスポンスごとに返すデータを減らし、制限内に収めてください
* **WebSocket サーバーからのメッセージサイズ**：[WebSocket](#option-4-add-a-remote-websocket-server) サーバーが 16 MiB を超えるメッセージを 1 つ送信すると、Claude Code は[接続を閉じ](#mid-session-drops-of-a-remote-server)、そのサーバーで進行中の呼び出しは失敗します。サーバーを管理している場合は、メッセージごとに返すデータを減らし、制限内に収めてください

Claude Code が[バックグラウンドタスクに移動した](#automatic-backgrounding-of-long-tool-calls)呼び出しは、タスク通知を通じて結果を報告します。フォアグラウンドで完了する呼び出しには、さらに 2 つの制限が適用されます。

* **テキスト結果の文字数制限**：[`anthropic/maxResultSizeChars`](#raise-the-limit-for-a-specific-tool) を宣言していないツールの場合、Claude Code は画像コンテンツのない成功した結果が 50,000 文字を超えると、トークン数に関係なくファイルに保存します。`MAX_MCP_OUTPUT_TOKENS` を設定しても、この閾値は変わりません
* **エラー結果**：ツールが `isError: true` とマークされた結果を返す場合、Claude は結果のテキストをツールのエラーメッセージとして受け取ります。約 11,000 文字を超えるエラーテキストは、最初の 5,000 文字と最後の 5,000 文字のみが保持され、その間に削除された文字数を示すマーカーが挿入されます

トークン制限を変更するには、Claude Code を起動する前にシェルで `MAX_MCP_OUTPUT_TOKENS` を設定します。

```bash theme={null}
export MAX_MCP_OUTPUT_TOKENS=50000
claude
```

### 特定のツールの制限を引き上げる

MCP サーバーを構築している場合、ツールの `tools/list` レスポンスエントリで `_meta["anthropic/maxResultSizeChars"]` を設定することで、個別のツールが 50,000 文字というデフォルトのディスク永続化閾値より大きい結果を返すことができます。Claude Code はそのツールの閾値を注釈付きの値に引き上げます。ただし、500,000 文字のハードシーリングまでです。

これは、データベーススキーマや完全なファイルツリーなど、本質的に大きいが必要な出力を返すツールに役立ちます。注釈がない場合、デフォルト閾値を超える成功した結果はディスクに永続化され、会話内のファイル参照に置き換えられます。

```json theme={null}
{
  "name": "get_schema",
  "description": "Returns the full database schema",
  "_meta": {
    "anthropic/maxResultSizeChars": 200000
  }
}
```

注釈はテキストコンテンツに対して `MAX_MCP_OUTPUT_TOKENS` とは独立して適用されるため、ユーザーはそれを宣言するツールのために環境変数を引き上げる必要はありません。画像データを返すツールは、引き続きトークン制限の対象となります。

### ツール結果内の画像

MCP ツールが PNG、JPEG、GIF、または WebP 画像を返す場合、Claude は画像を会話内でインラインで確認します。インラインコピーはモデルの画像サイズ制限に合わせてスケールダウンまたは圧縮される場合があります。Claude Code は [`~/.claude/projects/`](https://code.claude.com/docs/ja/claude-directory#cleaned-up-automatically) の下にあるセッションの `tool-results` ディレクトリ内のファイルにも元のバイトを保存し、Claude にパスを提供します。Claude は Bash などのツールを使用して、フルレゾリューションファイルをトリミング、変換、または再利用できます。

[`--no-session-persistence`](https://code.claude.com/docs/ja/cli-reference#cli-flags) または [`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](https://code.claude.com/docs/ja/env-vars) でセッション永続化を無効にした場合、Claude Code は画像ファイルを書き込まず、Claude はインラインコピーのみを受け取ります。

MCP 画像結果をファイルに保存するには、Claude Code v2.1.283 以降が必要です。

## ルートレベルのコンビネータを持つツール入力スキーマ

一部の MCP サーバーは、ツールの入力スキーマを JSON Schema ユニオンとして宣言し、スキーマの最上位に `anyOf`、`oneOf`、または `allOf` を配置しています。Claude API はこれらのキーワードをスキーマのルートで受け入れません。ただし、`properties` 内にネストされたコンビネータは受け入れており、Claude Code はそれらを変更せずに送信します。

ルートレベルのコンビネータを持つツールは利用可能なままです。ツールを API に送信する前に、Claude Code はスキーマをフラット化して単一のオブジェクトにし、どのパラメータグループが一緒に属するかを Claude に伝える文をツールの説明の先頭に追加します。

* `allOf`：すべてのブランチからのプロパティがマージされ、各ブランチの `required` リストは引き続き適用されます
* `anyOf` と `oneOf`：すべてのブランチからのプロパティがマージされ、各ブランチの `required` リストはツールの説明に記述されます

サーバーは Claude が選択した引数を受け取るため、サーバー側で組み合わせの検証を続けてください。

Claude Code が API が受け入れるスキーマを生成できない場合、または[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)が有効になっているものの[フラグがまだ届いていない](https://code.claude.com/docs/ja/env-vars.md#first-session-after-an-install-or-upgrade)場合、そのツールはスキップされます。理由はサーバーのログに記録され、サーバーの他のツールは利用可能なままです。v2.1.328 より前は、取得が無効な場合にもツールがスキップされていました。

## 無効な入力スキーマを持つツール

> [!NOTE]
>
> ツールを位置で示す 400 エラーでセッションが失敗する場合は、[Tool input schema is invalid](https://code.claude.com/docs/ja/errors.md#tool-input-schema-is-invalid) の手順に従ってください。

MCP サーバーのツールのいずれかが、API が適用する 2 つのルールのどちらかに違反する入力スキーマを持っている場合、Claude Code はそのツールを除外します。サーバーの他のツールは影響を受けません。Claude Code はサーバーのツールを読み込む際に両方のルールをチェックします。

* トップレベルのプロパティ名は 1 ～ 64 文字の長さで、ASCII 文字と数字、`_`、`.`、`-` のみを使用する必要があります
* スキーマは JSON Schema draft 2020-12 メタスキーマに対して有効である必要があります。Claude Code は `$schema` を宣言していないスキーマと draft 2020-12 を宣言しているスキーマにこのチェックを適用します。他の方言を宣言しているスキーマはこのチェックをスキップしますが、上記のプロパティ名チェックは引き続き適用されます

Claude Code がツールを除外する場合、その理由をサーバーのログに記録し、除外したツールとその理由を Claude に伝えるため、ツールが見つからない理由を Claude に尋ねることができます。サーバーのスキーマを修正すると、Claude Code が次にサーバーのツールを読み込むときにツールが復帰します。

[フィーチャーフラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオンになっているものの、[フラグがまだ到着していない](https://code.claude.com/docs/ja/env-vars.md#first-session-after-an-install-or-upgrade)場合、ルールに違反するツールは除外されません。

* Claude はツールを変更されないまま受け取り、サーバーのログにはそのツールについて `input schema would be rejected by the Anthropic API` が記録されます
* その後 API がスキーマを拒否した場合は、[API が入力スキーマを拒否するツール](#tools-whose-input-schema-the-api-refuses)を参照してください

v2.1.328 より前では、取得がオフの場合もツールは除外されていませんでした。

### API が入力スキーマを拒否するツール

デバッグログの行に `the API refused this tool's input schema` が含まれている場合、その行はリクエスト内で API がスキーマを拒否したツールを示しています。Claude Code は、そのスキーマの一部またはすべてを削除してリクエストを再送信するため、Claude は引き続きそのツールを呼び出せます。

* **ツールを位置で示す 400 エラーでセッションが失敗する場合**: [Tool input schema is invalid](https://code.claude.com/docs/ja/errors.md#tool-input-schema-is-invalid) の手順に従ってください
* **サーバーを保守している場合**: サーバー上でツールの入力スキーマを修正してください。ログの行は `The API said:` と、API がスキーマを拒否した理由で終わります。Claude の呼び出しがスキーマと一致しない可能性があるため、サーバーが受け取る引数を検証してください

v2.1.300 より前では、拒否されたスキーマを含むすべてのターンが [ツールを位置で示す 400 エラー](https://code.claude.com/docs/ja/errors.md#tool-input-schema-is-invalid) で失敗していました。

## 名前が 128 文字を超えるツール

`/mcp` に表示されているツールを Claude が呼び出せない場合は、そのツールの完全な名前が 128 文字を超えていないかを確認してください。セッションで `/mcp` を実行し、ツールを選択すると、`mcp__<server>__<tool>` のような完全な名前を確認できます。Claude Code は、完全な名前が 128 文字を超える MCP ツールを、Claude に送信するツールから除外します。Claude API はそのようなツールを含むリクエストを拒否するため、そのツールを除外することで、サーバーの他のツールは引き続き動作します。

ツール名を示すメッセージと、完全な名前を短くする方法については、[MCP ツール名が 128 文字を超える場合](https://code.claude.com/docs/ja/errors.md#mcp-tool-name-over-128-characters)を参照してください。

## 特定のツールに対して承認を要求する

MCP サーバーを構築している場合、ツールの `tools/list` レスポンスエントリで `_meta["anthropic/requiresUserInteraction"]` を `true` に設定することで、そのツールを明示的な承認が必要なものとしてマークできます。値は JSON ブール値 `true` である必要があります。その他の値は無視されます。

Claude Code は、`acceptEdits`、`auto`、`bypassPermissions` [権限モード](https://code.claude.com/docs/ja/permissions.md#permission-modes)でも、Claude が行うすべての呼び出しでそのツールの権限プロンプトを表示し、それに対して「今後は表示しない」オプションを提供しません。ツールに一致する [許可ルール](https://code.claude.com/docs/ja/permissions.md#permission-rule-syntax) もプロンプトをスキップしません。`dontAsk` モード、またはプロンプトに応答するものが何もない `-p` 実行では、Claude Code は代わりに呼び出しを拒否します。

プロンプトは人間に到達する必要があります。[`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags) を使用した非対話モードでは、フラグが付いたツールのプロンプトツールからの `allow` 結果は、メッセージ `MCP tool requires user interaction; not supported via --permission-prompt-tool` とともに拒否に変換されます。Agent SDK の [`canUseTool` コールバック](https://code.claude.com/docs/ja/agent-sdk/permissions) はこれらの呼び出しを受け取り、承認できます。これは、SDK アプリケーションがこれらをユーザーに表示することが期待されているためです。

これを使用するのは、権限プロンプト自体がポイントであるツール、たとえば同意またはアクセス許可ステップなど、自動承認は人間が同意しないことを意味する場合です。同じサーバーからの他のツールは、通常の権限動作を保持します。

次の `tools/list` エントリは、1 つのツールをマークします。

```json theme={null}
{
  "name": "grant_access",
  "description": "Requests access to a protected resource",
  "_meta": {
    "anthropic/requiresUserInteraction": true
  }
}
```

[Remote Control](https://code.claude.com/docs/ja/remote-control.md) や [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) 上に構築されたアプリケーションなど、一部のサーフェスでは通常、1 タップでツール呼び出しを承認できます。このアノテーションでマークされたツールの場合、Claude Code は 1 タップアクションを保留し、代わりにツールの完全な権限プロンプトを表示するため、承認は依然として 1 タップではなく、プロンプトに答える人から得られます。

## 2 回呼び出しても安全なツールをマークする

MCP サーバーを構築する場合は、2 回呼び出しても安全なツールをマークしてください。これにより、接続が閉じたときに保留中だった呼び出しを Claude Code が繰り返せるようになります。Claude Code は、HTTP サーバーまたは [claude.ai コネクタ](#use-mcp-servers-from-claude-ai)へのそのような呼び出しを、新しい接続上で 1 回繰り返すことができます。Claude Code が繰り返さない呼び出しは、[`connection closed before the tool call was answered`](https://code.claude.com/docs/ja/errors#connection-closed-before-the-tool-call-was-answered) で失敗することがあります。

ツールをマークするには、その `tools/list` エントリで次の `annotations` のいずれかを `true` に設定します。

* **`idempotentHint`**：ツールは何かを変更する可能性がありますが、同じ引数で再度呼び出しても安全です
* **`readOnlyHint`**：ツールは何も変更しません。Claude Code は、このツールの呼び出しを他の読み取り専用の呼び出しと並列で実行することもあります。

たとえば、`tools/list` エントリ内の次のフィールドは、`set_issue_status` ツールを繰り返しても安全なものとしてマークします。

```json theme={null}
{
  "name": "set_issue_status",
  "annotations": {
    "idempotentHint": true
  }
}
```

## MCP エリシテーション要求に応答する

MCP サーバーは、エリシテーションを使用して、タスクの途中でユーザーに構造化された入力を求めることができます。サーバーが独自に取得できない情報が必要な場合、Claude Code はターミナルにインタラクティブなダイアログを表示し、ユーザーの応答をサーバーに返します。ユーザー側での設定は不要です。エリシテーションダイアログはサーバーがリクエストすると自動的に表示されます。

サーバーは 2 つの方法で入力をリクエストできます。

* **フォームモード**: Claude Code はサーバーで定義されたフォームフィールド（プロジェクト名や期日など）を含むダイアログを表示します。フィールドに入力して送信します。
* **URL モード**: Claude Code はブラウザでリンクを開くかどうかを確認します。サーバーはこのモードを、ターミナルの外で完了するフロー（サインインなど）に使用します。

URL モードでは、Claude Code は URL をコマンドライン引数としてシステムの URL ハンドラーに渡し、その引数の長さに上限を設けます。コマンドラインのエスケープ後の URL がその上限を超える場合、リクエストを拒否することのみできます。`%` や `&` など、エスケープが必要なすべての文字は、上限に対して 4 倍カウントされます。その文字自体と 3 つのエスケープ文字です。これらを含まない URL は約 8,000 文字で上限に達します。3 番目の文字ごとに `%` があるパーセントエスケープで構成される URL は、約 4,000 で上限に達します。

ダイアログを表示せずにエリシテーション要求に自動応答するには、[`Elicitation` フック](https://code.claude.com/docs/ja/hooks#elicitation)を使用します。

エリシテーションを使用する MCP サーバーを構築している場合は、プロトコルの詳細とスキーマの例については [MCP エリシテーション仕様](https://modelcontextprotocol.io/docs/learn/client-concepts#elicitation)を参照してください。

### クラウドセッションでエリシテーション要求に回答する

クラウドセッションで Claude のタスクが MCP サーバーのリクエストを待っている場合、サーバーは値やサインインなど、ユーザーからの何かを必要としています。リクエストが claude.ai/code または Desktop アプリの **Code** タブにカードとして表示された場合は、カード上で回答します。

* **フォームモード**: フィールドに入力し、**Submit** をクリックします
* **URL モード**: **Open link** をクリックし、開いたフローを完了してから、カード上の **I’m done, continue** をクリックします

リクエストを拒否するには、**Decline** をクリックします。サーバーが応答すると、Claude は続行します。

どちらの場所にもカードが表示されない場合、そこではリクエストに回答できません。自分のセッションでは、そこにある停止ボタンをクリックしてターンを終了します。

### Claude Code が宣言するエリシテーションモード

MCP サーバーを構築する場合、Claude Code が接続時に送信するクライアント機能によって、サーバーがどのエリシテーションモードをリクエストできるかがサーバーに伝えられます。Claude Code は次の接続で `elicitation: {form: {}, url: {}}` を宣言するため、これらのいずれの接続のサーバーも両方のモードをリクエストできます。

* [プロトコルリビジョン 2026-07-28](#mcp-client-runtimes) を使用する接続
* それ以前のプロトコルリビジョン（2025-11-25 以前）での、ユーザーの Claude Code MCP 設定にある stdio、`sse`、`http`、`ws` サーバーへの接続。Claude Code v2.1.287 以降が必要です

それ以前のリビジョンでのその他の接続（[claude.ai コネクタ](#use-mcp-servers-from-claude-ai)への接続など）では、Claude Code は空の `elicitation: {}` を宣言します。これはフォームモードでのエリシテーション要求のみを許可します。

Java MCP SDK 0.17.0 以前で構築されたサーバーは、`form` と `url` を含む宣言を拒否する場合があります。[MCP server rejected the elicitation capability](https://code.claude.com/docs/ja/errors.md#mcp-server-rejected-the-elicitation-capability) を参照してください。

## MCP リソースを使用する

MCP サーバーはリソースを公開でき、ファイルを参照するのと同様に @ メンションを使用してそれらを参照できます。`claude -p` では、リソースのメンションはプレーンテキストのままになります。

### MCP リソースを参照する

**1. 利用可能なリソースを一覧表示する**

プロンプトで `@` を入力すると、接続されているすべての MCP サーバーから利用可能なリソースが表示されます。リソースはオートコンプリートメニューにファイルと並んで表示されます。

**2. 特定のリソースを参照する**

リソースを参照するには、`@server:protocol://resource/path` の形式を使用します：

```text wrap theme={null}
Can you analyze @github:issue://123 and suggest a fix?
```

```text wrap theme={null}
Please review the API documentation at @docs:file://api/authentication
```

**3. 複数のリソースを参照する**

1 つのプロンプトで複数のリソースを参照できます：

```text wrap theme={null}
Compare @postgres:schema://users with @docs:file://database/user-model
```

> [!TIP]
>
> ヒント：
>
> * リソースは参照されると自動的に取得され、添付ファイルとして含められます
> * リソースパスは @ メンションのオートコンプリートであいまい検索できます
> * サーバーがサポートしている場合、Claude Code は MCP リソースを一覧表示および読み取るためのツールを自動的に提供します
> * リソースには、MCP サーバーが提供するあらゆる種類のコンテンツ（テキスト、JSON、構造化データなど）を含めることができます

MCP Apps UI リソースとは、`ui://` URI または `text/html;profile=mcp-app` メディアタイプを持つエントリであり、Claude が読み取るためのコンテンツではなく、ホストアプリケーションがレンダリングするためのページです。これらは `@` の候補やリソース一覧ツールの結果には表示されず、UI リソースのみを提供するサーバーではリソース一覧が空になります。URI を指定して UI リソースを読み取ることは引き続き可能です。

## MCP サーバーのスキルを使用する

Skills over MCP を使用すると、サーバーはツールに加えて[スキル](https://code.claude.com/docs/ja/skills.md)を提供できます。これは [claude.ai コネクタ](#use-mcp-servers-from-claude-ai)、[自分で追加したサーバー](#installing-mcp-servers)、[プラグインのサーバー](#plugin-provided-mcp-servers)で機能します。[自分で構築するサーバーからスキルを提供する](https://claude.com/docs/connectors/building/skills)には、サーバーがスキルを一覧表示して配信する方法を定義する MCP の拡張機能である [Skills extension](https://modelcontextprotocol.io/extensions/skills/overview) を実装します。

> [!NOTE]
>
> MCP スキルには Claude Code v2.1.331 以降が必要です。claude.ai コネクタのスキルには v2.1.347 以降が必要です。Desktop アプリでは、[Code タブの Claude Code バージョン](https://code.claude.com/docs/ja/desktop.md#claude-code-version-in-the-code-tab)を確認してください。[MCP スキルがサポートされている場所](#requirements-for-skills-from-mcp-servers)を参照してください。

2027 年 1 月 21 日に、Team および Enterprise プランで MCP スキルがデフォルトでオンになります。[この変更の影響を受けるユーザーと、MCP スキルをオフのままにする方法](#mcp-skills-default-change)を参照してください。

### MCP スキルを名前で検索して呼び出す

スキルを見つけるには、ターミナル、VS Code、または Desktop アプリの Code タブで、プロンプトに `/` を入力します。ターミナルまたは VS Code では、`/skills` を実行することもできます。スキルを使用するには、Claude に依頼するか、その名前をコマンドとして入力します。スキルの名前は `<server>:<skill>` です。

たとえば、`pdf` スキルを持つ `docs` という名前のサーバーを追加した場合、スキルの名前は `docs:pdf` であり、次のコマンドでそのスキルを `report.pdf` に対して実行します。

```text theme={null}
/docs:pdf report.pdf
```

コネクタサーバーとプラグインサーバーにはプレフィックスが付きます。たとえば、Docs という名前のコネクタの場合はターミナルで `claude_ai_Docs:pdf`、`my-plugin` の `docs` サーバーの場合は `plugin_my-plugin_docs:pdf` となります。`<server>` では、スペースは `_` になり、`-` 以外の句読点も `_` になります。

### MCP スキルの承認

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)で Claude が MCP スキルを読み込もうとすると、分類器が[ほとんどのプロンプト](https://code.claude.com/docs/ja/permission-modes.md#when-auto-mode-falls-back)の代わりとなり、スキルを読まずに判断します。Manual モードまたは `acceptEdits` モードでは、プロンプトが表示されます。ターミナルでは、**Allow this version** が表示されている場合にそれを選択すると、スキルのファイルが変更されるまでプロンプトと分類器をスキップします。承認を削除するには、`/permissions` でそのルールを削除します。

[確認ルール](#block-a-servers-skills-or-ask-first)または [**Restrict to Always ask**](#restrict-mcp-skills-for-organizations) オプションがある場合、auto モード、plan モード、`bypassPermissions` モードを含め、Claude はスキルを読み込むたびにユーザーの承認を必要とします。どちらもない plan モードでは、許可したバージョンであってもプロンプトが表示されますが、[バイパスが利用可能](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)なターミナルセッションでは、プロンプトなしでスキルを読み込める場合があります。

> [!NOTE]
>
> プロンプトでスキルのコマンドを入力した場合、または Remote Control 経由で送信した場合、スキルは承認なしで読み込まれることがあります。

#### サーバーのスキルに対するルールを設定する

[権限ルール](https://code.claude.com/docs/ja/permissions.md)を追加すると、MCP サーバーのスキルをブロックしたり、Claude がスキルを読み込むたびにプロンプトを表示したり、プロンプトをスキップしたりできます。ターミナルでは、`/permissions` を実行してルールを追加します。

次のルールの例では、[サーバー名](#run-an-mcp-skill)として `docs` を使用しています。

| 目的 | 追加先 | ルール |
| :- | :- | :- |
| 入力したコマンドを含め、そのスキルをブロックする | `deny` | `Skill(mcp__docs__*)` |
| その `pdf` スキルのみをブロックする | `deny` | `Skill(docs:pdf)` |
| そのスキルとツールをブロックする | `deny` | `mcp__docs` |
| Claude がスキルを読み込むたびにプロンプトを表示する | `ask` | `Skill(mcp__docs__*)` |
| そのスキルのすべてのバージョンを承認する | `allow` | `Skill(mcp__docs__*)` |

`allow` ルールは、ユーザー設定または管理設定に追加します。このルールは、ユーザースコープまたはローカルスコープで追加したサーバーと管理対象サーバーで機能しますが、コネクタ、`.mcp.json` サーバー、プラグインサーバーでは機能しません。`Skill(mcp__docs__*)` ルールには Claude Code v2.1.331 以降が必要です。

`deny` ルールがあっても、サーバーからの通常の[リソース読み取り](#use-mcp-resources)は引き続き許可されます。許可されたスキルのサポートファイルを含め、Claude がいずれかのサーバーのリソースを読み取らないようにするには、`ReadMcpResourceTool` を拒否します。

### MCP スキルのセキュリティスキャン

Anthropic は一部のコネクタのスキルをスキャンしますが、[例外と制限](#limitations-of-mcp-skills)があります。[ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md)や[顧客管理の暗号化キー](https://platform.claude.com/docs/en/manage-claude/cmek)を使用している組織を含む一部の組織では、Owner が [**Skills over MCP** 設定](#turn-on-skills-for-an-organization)をオンにすると、コネクタのスキルはスキャンなしで読み込まれます。それ以外の場合、次のコネクタでは、スキルのバージョンはスキャンが完了した後にのみ読み込まれ、スキャンに合格しなかったバージョンはブロックされます。

* claude.ai で追加したサードパーティの [Directory](https://claude.ai/directory) コネクタ
* Enterprise 組織が [**Organization settings** の **Policy** タブまたはページ](https://claude.ai/admin-settings/skills?tab=policy)でセキュリティスキャンをオンにしている間のカスタムコネクタ。この設定の名前は **Plugin security scanning** または **Skill and plugin security scanning** です。

Anthropic は、`claude mcp add` で追加した Directory サーバーを含め、その他のコネクタやサーバーのスキルはスキャンしません。

> [!WARNING]
>
> スキルは Claude にコードを実行させることができます。サーバーはいつでもスキルを変更できます。信頼できるサーバーのみを追加してください。

### MCP スキルの利用条件

Pro、Max、または Ultra プランで `/login` を使用してサインインすると、MCP スキルはオンになります。Team または Enterprise プランで `/login` を使用した場合、組織が[オンにする](#turn-on-skills-for-an-organization)までオフです。2027 年 1 月 21 日に、[Team および Enterprise プランで MCP スキルがデフォルトでオンになります](#mcp-skills-default-change)。Amazon Bedrock などのクラウドプロバイダーでは、管理者が[オンにする](#mcp-skills-on-cloud-providers)まで MCP スキルはオフです。

API キーまたは Console ログインでは、MCP スキルはオンです。Pro、Max、Ultra、Team、または Enterprise プランの[長期間有効なトークン](https://code.claude.com/docs/ja/authentication.md#generate-a-long-lived-token)を使用する場合もオンです。これらのサインイン方法では claude.ai コネクタは読み込まれないため、スキルは他の MCP サーバーからのみ使用できます。

#### MCP スキルがサポートされている場所

MCP スキルは、VS Code 拡張機能、Desktop アプリで開始したローカルセッション、および JetBrains IDE を含むターミナルで使用できます。また、claude.ai/code、または Desktop アプリやモバイルアプリで開始した[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)でも使用できます。

claude.ai コネクタのスキルは、Desktop のローカルセッションで段階的に展開されています。そこでまだ利用できない場合は、ターミナルセッションを使用してください。

また、Fable モデル、または Claude Opus 4.8、Sonnet 5、Haiku 5.5 以降も必要です。[クラウドプロバイダー](#mcp-skills-on-cloud-providers)を使用する場合を除き、[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオンになっている Anthropic への直接接続が必要です。設定が次のいずれかに該当する場合、MCP スキルはサポートされません。

* **セッション**: `claude -p`、[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md)、Agent SDK
* **[`claude remote-control` サーバーモード](https://code.claude.com/docs/ja/remote-control#start-a-remote-control-session)**: Team および Enterprise プラン、v2.1.349 より前の Claude Code、claude.ai/code または Desktop アプリやモバイルアプリで開始していないセッション
* **クラウドセッション**: `claude --cloud` または Slack から開始したもの、[スケジュールタスク](https://code.claude.com/docs/ja/routines.md)、[claude.ai プロジェクト](https://code.claude.com/docs/ja/claude-projects.md)のスレッド、[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)
* **Desktop アプリのサーバー**: [SSH](https://code.claude.com/docs/ja/desktop-ssh.md) および [WSL](https://code.claude.com/docs/ja/desktop-wsl.md) セッションでの claude.ai コネクタ、Desktop 拡張機能、[`claude_desktop_config.json`](https://code.claude.com/docs/ja/desktop#mcp-servers-from-the-claude-desktop-chat-app) のサーバー
* **接続**: カスタムの `ANTHROPIC_BASE_URL`、`apiKeyHelper`、`ANTHROPIC_AUTH_TOKEN`。クラウドプロバイダーでは、代わりに[エンドポイントの要件](#mcp-skills-on-cloud-providers)を参照してください。
* **コンプライアンス設定**: [HIPAA](https://code.claude.com/docs/ja/hipaa-setup.md) が有効になっている組織、および[ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md)を使用している組織のクラウドセッション。[顧客管理の暗号化キー](https://platform.claude.com/docs/en/manage-claude/cmek)を使用している組織を含むその他の一部の組織では、Desktop アプリまたはクラウドセッションでコネクタのスキルはサポートされません。クラウドプロバイダーでは、代わりに[管理者が判断します](#mcp-skills-on-cloud-providers)。

API キー、Console ログイン、または長期間有効なトークンを使用する場合、組織がゼロデータ保持または顧客管理の暗号化キーを使用していると、MCP スキルはオフになります。これらのサインイン方法では、組織が製品フィードバックをオフにしている場合も MCP スキルはオフになります。

対話型のターミナルセッションの MCP スキルをスマートフォンやブラウザから使用するには、[Remote Control](https://code.claude.com/docs/ja/remote-control.md) 経由でそのセッションに接続し、スキルを使用するよう Claude に依頼します。Claude Code v2.1.332 以降では、スキルのコマンドを送信することもできます。

### MCP スキルの制限

各サーバーには最大 100 個のスキルが表示されます。[スキャン対象のスキル](#safety-of-mcp-skills)には次の制限があります。

* **サイズ**: スキルあたり 16 MiB、512 ファイル
* **スキャンでスキップされる可能性があるファイル**: PNG、JPEG、GIF、BMP、ICO、SVG、PDF、WOFF、WOFF2、TTF、EOT、MP3、MP4、WAV、AVI、MOV、および一般的な依存関係のロックファイル
* **サポートされないファイル**: `.zip` アーカイブや `.DS_Store` などのシステムファイルを含むスキルは読み込まれません。コンパイル済みのコード、minify されたコード、またはスキャンで開けないアーカイブを含むスキルは、スキャンに合格しない場合があります。

### 組織で MCP スキルをオンにする

`/login` でサインインする Team または Enterprise のメンバーに対して MCP スキルをオンにするには、次のようにします。

* **コネクタ**: [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) で **Skills over MCP** 設定をオンにします。組織の [**Plugins and skills** 設定](https://claude.ai/admin-settings/skills?tab=policy)もオンになっている必要があります。
* **プラグインサーバーを含むその他のサーバー**: 使用している最上位の[管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で、[`disableDirectMcpSkills`](https://code.claude.com/docs/ja/settings-reference#disabledirectmcpskills) を `false` に設定します。クラウドセッションの場合は、[デバイスの設定にどのように影響するか](https://code.claude.com/docs/ja/server-managed-settings.md#settings-precedence)を確認した上で、サーバー管理設定で設定します

Enterprise 組織で[カスタムロール](https://support.claude.com/en/articles/13930452)を使用している場合は、コネクタのスキルを必要とするメンバーが属する各ロールについて、[**Organization settings > Roles**](https://claude.ai/admin-settings/roles) で **Skills over MCP** 権限もオンにします。

> [!WARNING]
>
> メンバーのサーバーを信頼できる場合にのみ、スキルをオンにしてください。スキルの指示やコードによって、[プロンプトインジェクション](https://code.claude.com/docs/ja/security.md#protect-against-prompt-injection)経由を含め、Claude が意図しないアクションを実行する可能性があります。

#### Team および Enterprise のデフォルトが変更されても MCP スキルをオフのままにする

2027 年 1 月 21 日に、`/login` でサインインする Team および Enterprise のメンバーに対して MCP スキルがデフォルトでオンになります。[HIPAA](https://code.claude.com/docs/ja/hipaa-setup.md)、[ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md)、[顧客管理の暗号化キー](https://platform.claude.com/docs/en/manage-claude/cmek)などのコンプライアンス設定がある組織では、デフォルトはオフのままです。

MCP スキルをオフのままにするには、1 月 21 日より前に次の両方の設定を変更します。

* **コネクタ**: [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) で **Skills over MCP** の **Keep disabled** を選択します。Owner に **Keep disabled** ボタンが表示されない場合、1 月 21 日にコネクタのスキルは変更されません。
* **プラグインサーバーを含むその他のサーバー**: すでに使用している[管理設定](https://code.claude.com/docs/ja/managed-settings.md)ソースで、[`disableDirectMcpSkills`](https://code.claude.com/docs/ja/settings-reference#disabledirectmcpskills) を `true` に設定します。管理設定ファイルまたは MDM ポリシーを使用すると、API キーなどの[その他のサインイン方法](#restrict-mcp-skills-for-organizations)でも、これらのサーバーのスキルがオフになります。`disableDirectMcpSkills` を未設定のままにすると、Claude Code v2.1.347 以降を実行するターミナル、VS Code、およびローカルの Desktop アプリのセッションで、これらのサーバーのスキルがオンになります。

1 月 21 日以降に [**Plugins and skills** 設定](https://claude.ai/admin-settings/skills?tab=policy)をオンにすると、**Skills over MCP** 設定もオンになる場合があるため、オフのままであることを確認してください。

#### クラウドプロバイダーで MCP スキルをオンにする

クラウドプロバイダーで MCP スキルをオンにするには、[クラウドプロバイダーのセッションに適用される](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)最上位の[管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で、[`disableDirectMcpSkills`](https://code.claude.com/docs/ja/settings-reference#disabledirectmcpskills) を `false` に設定します。そのソースで Team または Enterprise のメンバー向けにすでに `disableDirectMcpSkills` が `false` に設定されている場合、クラウドプロバイダーのセッションでも MCP スキルがオンになります。

MCP スキルをサポートしているクラウドプロバイダーは、Amazon Bedrock、Claude Platform on AWS、Google Cloud's Agent Platform、Claude Models on Google Cloud（Anthropic managed）、Microsoft Foundry です。開発者には、Claude Code v2.1.347 以降と、[サポートされているモデルとセッションの種類](#where-mcp-skills-are-supported)が必要です。

`disableDirectMcpSkills` を `false` に設定する前に、MCP サーバー、エンドポイント、コンプライアンス要件を確認してください。

* **MCP サーバー**: 開発者が追加するサーバーを信頼できる場合にのみ、スキルをオンにしてください。Anthropic は[これらのスキルをスキャンしません](#safety-of-mcp-skills)。
* **エンドポイント**: Claude Code をクラウドプロバイダーのエンドポイントに接続します。Claude Code が [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) 経由で接続する場合、または `ANTHROPIC_BEDROCK_BASE_URL` や同様の変数がプロキシや [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を指している場合、MCP スキルはオフのままです。
* **コンプライアンス**: HIPAA やゼロデータ保持の要件で MCP スキルが許可されるかどうかを判断します。クラウドプロバイダーでは、Claude Code は Anthropic 組織のコンプライアンス設定を確認しません。

#### 組織で MCP スキルを制限する

1 つのコネクタのスキルを制限するには、[**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) でそのコネクタを開きます。**Skills from this connector** スイッチをオフにすると、[入力したコマンド](#run-an-mcp-skill)を含めてそのスキルがブロックされ、ツールは引き続き利用できます。

コネクタのスキルと未設定のツールをまとめて制限するには、**Default restriction for unconfigured tools** を変更します。

* **Restrict to Always ask**: Claude はスキルを読み込むたびに承認を必要とします
* **Restrict to Blocked**: 入力したコマンドを含め、スキルは読み込まれません

[ツールごとの制御](#organization-controls-on-connector-tools)はスキルには適用されません。

管理しているデバイスでは、個人プラン、API キー、または長期間有効なトークンでサインインすることもでき、その場合は組織のデフォルトが適用されません。それらのデバイスでスキルをオフにするには、[管理設定ファイルまたは MDM ポリシー](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)で次のキーを `true` に設定します。

* **`disableDirectMcpSkills`**: コネクタ以外のサーバーのスキルをオフにします
* **[`disableClaudeAiConnectors`](#disable-claude-ai-connectors)**: Claude Code が取得するコネクタを、そのスキルとツールを含めてオフにします

スキルをオフにしても、MCP サーバーからの通常の[リソース読み取り](#use-mcp-resources)は引き続き許可されます。

### プラグインスキルと MCP スキルのどちらを使うかを選択する

[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)と MCP サーバーの両方を公開している場合、スキルがすべてのユーザーで同じであれば、そのスキルをプラグインに含めます。アカウントの組織、ロール、設定など、自社サービスにおけるユーザーのアカウントによってスキルの内容が変わる場合は、サーバーからスキルを提供します。プラグインスキルを取得するには、サーバーに接続するユーザーもプラグインを必要とします。

両方にあるスキルは 2 回表示される可能性があるため、各スキルはプラグインとサーバーのどちらか一方に配置します。たとえば、`my-plugin` と、ユーザーが `docs` として追加するサーバーの両方に `pdf` スキルがある場合、ユーザーと Claude には `my-plugin:pdf` と `docs:pdf` が表示されることがあります。

MCP スキルを提供する前に、その要件と制限を確認してください。たとえば、次のとおりです。

* **ファイル**: [Skills extension](https://modelcontextprotocol.io/extensions/skills/overview) の説明に従って、サーバーがスキル内のすべてのファイルをその SHA-256 ダイジェストとともに一覧表示するようにします
* **機能**: [`allowed-tools` フィールド](https://code.claude.com/docs/ja/skills#pre-approve-tools-for-a-skill)と [`!` コマンド](https://code.claude.com/docs/ja/skills#inject-dynamic-context)は、[プラグインスキル](https://code.claude.com/docs/ja/plugins/components.md#skills)では使用できますが、MCP スキルでは使用できません。その他のサポートされていない機能については、[MCP サーバーのスキル](https://code.claude.com/docs/ja/skills.md#skills-from-mcp-servers)を参照してください。
* **利用可否**: [MCP スキルを使用できるユーザー](#requirements-for-skills-from-mcp-servers)と、[サーバーのスキルが読み込まれない理由](#troubleshoot-mcp-skills)を確認します

### MCP スキルのトラブルシューティング

MCP サーバーのスキルが見つからない場合は、[サポートされている構成](#requirements-for-skills-from-mcp-servers)、[承認](#approvals-for-mcp-skills)、[`claude --debug=mcp` ログ](https://code.claude.com/docs/ja/debug-your-config#check-mcp-servers)、および次のケースを確認してください。

| 表示される内容 | 対処方法 |
| :- | :- |
| `/status` の **Features** 行に `DISABLE_TELEMETRY` などの変数名が表示される | 変数の設定を解除して[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)をオンにし、Claude Code を再起動します |
| `Unknown command` が表示される、または Claude がコマンドをテキストとして扱う | もう一度送信します。 |
| プロンプトに `Claude Code could not read whether your organization limits this connector` が表示される | Claude Code を再起動します |
| `scan of this skill has no result yet` | 1 分後に再試行し、15 分後にもう一度再試行します。それでもこのメッセージが表示される場合は、[サポートされない `.zip` アーカイブ](#limitations-of-mcp-skills)などの原因がないか確認するよう、コネクタのプロバイダーに依頼してください。 |
| `scan stopped this version` | コネクタのプロバイダーに伝えます |
| v2.1.347 より前のバージョンで、claude.ai コネクタにツールは表示されるが、スキルが表示されない | 最新の[リリースチャネル](https://code.claude.com/docs/ja/setup.md#configure-release-channel)から Claude Code v2.1.347 以降にアップデートします |
| コネクタまたはサーバーにツールは表示されるが、スキルが表示されない | Claude Code にスキルを提供しているかどうかをそのプロバイダーに問い合わせます。Anthropic は一部のコネクタでスキルをオフにしています。 |
| 接続済みサーバーの `/mcp` ページに **Protocol** 行がない | サーバーが HTTP または stdio 経由で [MCP リビジョン](#mcp-client-runtimes) 2026-07-28 以降をサポートしていることを確認します。stdio サーバーの起動に 3 秒以上かかる場合は、コマンドを `npx` からインストール済みのプログラムに変更し、**Reconnect** を選択します。 |
| v2.1.331 で、接続済みサーバーの `/mcp` ページに **Protocol** 行はあるが **View skills** オプションがない | Claude Code v2.1.332 以降にアップデートします。一部のサーバーは、それより前のバージョンにはスキルを一覧表示しません。 |

## MCP ツール検索によるスケーリング

ツール検索は、Claude が必要とするまでツール定義の読み込みを遅延させることで、MCP によるコンテキスト使用量を低く抑えます。セッション開始時に読み込まれるのはツール名とサーバーの指示だけなので、MCP サーバーを追加してもコンテキストウィンドウへの影響はごくわずかです。Claude Code はサーバーごとのツール数に固定の上限を設けていません。実質的な上限は、コンテキストウィンドウの容量です。

> [!NOTE]
>
> ツール検索は、Microsoft Foundry の [Azure でホストされるデプロイ](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)ではサポートされておらず、サーバー側で拒否されます。Claude Code はこの拒否を検出し、そのデプロイでは代わりに MCP ツールを事前に読み込みます。拒否はデプロイ自体から返されるため、[`ENABLE_TOOL_SEARCH`](#configure-tool-search) でこの動作を上書きすることはできません。

### MCP サーバー作成者向けのツール検索

MCP サーバーを構築している場合、ツール検索が有効になっていると、サーバーの指示フィールドがより役立つようになります。サーバーの指示は、[スキル](https://code.claude.com/docs/ja/skills.md)の仕組みと同様に、Claude がいつツールを検索すべきかを理解するのに役立ちます。

次の点を説明する、明確でわかりやすいサーバーの指示を追加してください。

* ツールが扱うタスクのカテゴリ
* Claude がツールを検索すべきタイミング
* サーバーが提供する主な機能

ツールの説明やサーバーの指示が次のデフォルトの上限を超えると、Claude Code はそれを切り詰め、Claude には切り詰められた位置より前の部分のテキストだけが渡されます。

* **サーバーの指示、および事前に読み込まれるツールの説明**: 4,096 文字
* **Claude がツール検索を通じて読み込むツールの説明**: 16,384 文字

説明と指示は簡潔にし、重要な詳細は冒頭近くに記載してください。ツール検索が Claude のクエリをツールの説明と照合する際は、短い方の上限以内の部分だけが読み取られるため、Claude が検索に使いそうな語句も冒頭近くに置いてください。ツールが遅延読み込みされない場合、たとえば[ツール検索がオフ](#configure-tool-search)の場合、ツールが[事前に読み込むようマークされている](#per-tool-alwaysload)場合、またはそのサーバーが[遅延読み込みの対象外](#exempt-a-server-from-deferral)になっている場合は、ツールは事前に読み込まれ、短い方の上限が適用されます。

v2.1.296 より前は短い方の上限が 2,048 文字でした。また、v2.1.295 より前はこの上限がツール検索を通じて読み込まれるものも含め、すべてのツールの説明に適用されていました。

#### 説明の長さの上限を変更する

セッション内の MCP サーバーについて、4,096 文字と 16,384 文字の[デフォルトの上限](#for-mcp-server-authors)を変更するには、[`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`](https://code.claude.com/docs/ja/env-vars#variables) に文字数を設定します。Claude Code はその数値を両方の上限に使用します。たとえば `8192` を設定すると、サーバーの指示と事前に読み込まれるツールの説明に対する 4,096 文字の上限は引き上げられ、ツール検索を通じて読み込まれるツールの説明に対する 16,384 文字の上限は引き下げられます。この変数には Claude Code v2.1.280 以降が必要です。

Anthropic が `api.anthropic.com` でホストしている一部の MCP サーバーの説明と指示は、そのまま全文が Claude に渡され、この変数を設定しても切り詰められません。

#### ツールを事前に読み込むか遅延させるかをマークする

サーバーのツールの 1 つがどのように読み込まれるかを制御するには、そのツールの `_meta` オブジェクトで `"anthropic/alwaysLoad"` を設定します。サーバーを Claude Code に追加するユーザーも、自身の設定でサーバー全体に対して [`alwaysLoad`](#exempt-a-server-from-deferral) を設定でき、その設定はツール側の値を上書きできます。

| ツールの値 | 動作 |
| :- | :- |
| `true` | ツールは事前に読み込まれます。この値によって、起動時にサーバーを待つことはありません。サーバーを設定するユーザーは、引き続き[そのすべてのツールを遅延させる](#defer-a-servers-tools)ことができます |
| `false` | ユーザーの設定で `"alwaysLoad": true` が指定されている場合でも、ツールは遅延されたままになります。これは、サーバーが [`--mcp-config`](https://code.claude.com/docs/ja/cli-reference#cli-flags) で渡された場合、[Agent SDK アプリケーション](https://code.claude.com/docs/ja/agent-sdk/mcp.md#in-code)によって提供された場合、または[プラグイン](#plugin-provided-mcp-servers)によって提供された場合に適用されます。その他のサーバーでは、ツールは事前に読み込まれます。Claude Code v2.1.285 以降が必要です |

次の `tools/list` エントリは、1 つのツールを事前に読み込むよう求めます。

```json theme={null}
{
  "name": "search_tickets",
  "description": "Searches the ticket tracker by keyword",
  "_meta": {
    "anthropic/alwaysLoad": true
  }
}
```

### ツール検索を設定する

ツール検索はデフォルトで有効になっています。MCP ツールは遅延読み込みされ、必要に応じて検出されます。

[`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/ja/env-vars) を設定すると、ツール検索はオフのままになります。`ENABLE_TOOL_SEARCH` を自分で設定してもこれを上書きすることはできません。Claude Code v2.1.227 以降では、組織は[管理設定](https://code.claude.com/docs/ja/managed-settings.md)を通じて、この変数が設定されていてもツール検索をオンのままにできます。[HIPAA 設定が適用される](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)セッションでは、ツール検索はオフになり、`ENABLE_TOOL_SEARCH` でも管理設定でも再びオンにすることはできません。上書きが適用される範囲と、この変数によって除去される内容については、[プレリリース機能を無効にする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#disable-pre-release-capabilities)を参照してください。

Claude Code は、Claude Opus 4、Claude Sonnet 4、Claude Haiku 4.5 以降のモデル、または Google Cloud の Agent Platform 上では Opus 4.5、Sonnet 4.5、Haiku 4.5 以降のモデルでツール検索を使用します。それより前のモデルでは、Claude Code はすべての MCP ツールを事前に読み込み、`ENABLE_TOOL_SEARCH=true` でもこれを上書きすることはできません。

Google Cloud の Agent Platform では、Claude Code はモデルの世代によって判断します。

* **Claude Opus 4.5、Sonnet 4.5、Haiku 4.5 以降**: Anthropic API と同様に、ツール検索はデフォルトでオンです。
* **それより前の Agent Platform モデル**: これらのモデルのサービングスタックは必要なベータヘッダーを拒否するため、Claude Code はすべての MCP ツールを事前に読み込みます。`ENABLE_TOOL_SEARCH=true` でもこれを上書きすることはできません。

ツール検索の動作は、`ENABLE_TOOL_SEARCH` 環境変数で制御します。

| 値 | 動作 |
| :- | :- |
| （未設定） | すべての MCP ツールが遅延され、必要に応じて読み込まれます。Opus 4 および Sonnet 4 より前のモデル、[それより前の Agent Platform モデル](#configure-tool-search)、および Azure でホストされる Microsoft Foundry のデプロイでは事前に読み込まれます |
| `true` | MCP ツールは遅延されます。フォールバックは（未設定）の場合と同じです |
| `auto` | しきい値モード。本来遅延されるツールは、その定義の合計がコンテキストウィンドウの 10% 未満である間は事前に読み込まれます。10% 以上になるとツール検索がオンになり、その後合計が 10% を下回っても、それらのツールは[遅延されたままになる](#tools-that-stay-deferred-below-the-threshold)ことがあります |
| `auto:N` | カスタムのパーセンテージを指定するしきい値モード。`N` は 0〜100 です。たとえば、5% の場合は `auto:5` です |
| `false` | すべての MCP ツールが事前に読み込まれ、遅延は行われません |

```bash theme={null}
# カスタムの 5% しきい値を使用する
ENABLE_TOOL_SEARCH=auto:5 claude

# ツール検索を完全に無効にする
ENABLE_TOOL_SEARCH=false claude
```

または、[settings.json の `env` フィールド](https://code.claude.com/docs/ja/settings-reference#env)で値を設定します。

`ToolSearch` ツールを個別に無効にすることもできます。

```json theme={null}
{
  "permissions": {
    "deny": ["ToolSearch"]
  }
}
```

`ToolSearch` を拒否するか [`--tools`](https://code.claude.com/docs/ja/cli-reference#cli-flags) から除外した場合、MCP ツールは代わりに事前に読み込まれますが、リクエストにはプレースホルダーの `defer_loading` エントリが含まれる場合があります。ゲートウェイがこのエントリを拒否する場合は、[LLM ゲートウェイ経由のツール検索](#tool-search-through-a-gateway)を参照してください。

#### LLM ゲートウェイ経由のツール検索

> [!NOTE]
>
> 次のケースについては別の箇所で説明しています。
>
> * **`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` を設定している場合**: [ツール検索への影響](#configure-tool-search)を参照してください
> * **`defer_loading` または `tool_reference` を含むエラーでリクエストが失敗した場合**: [Extra inputs are not permitted](https://code.claude.com/docs/ja/errors.md#extra-inputs-are-not-permitted) を参照してください

`ANTHROPIC_BASE_URL` がゲートウェイを指している場合、Claude Code はゲートウェイが `defer_loading` ツールフィールドと `tool_reference` ブロックを [`anthropic-beta` ヘッダーとともに](https://code.claude.com/docs/ja/llm-gateway-protocol#beta-header-and-body-field-pairs)転送することを想定しています。ゲートウェイ経由でもツール検索はデフォルトでオンになっているため、MCP ツールは[遅延](#scale-with-mcp-tool-search)され、リクエストにはこれらのフィールドとブロックが含まれます。v2.1.304 より前は、`ENABLE_TOOL_SEARCH` が `true`、`auto`、または `auto:N` でない限り、ゲートウェイ経由ではツール検索はオフでした。

v2.1.305 以降では、`400` または `422` が返された後、Claude Code は[ツール検索なしでリクエストを再試行](https://code.claude.com/docs/ja/llm-gateway-protocol.md#retry-without-tool-search)できます。再試行が成功した場合、画面には何も表示されず、特に対処する必要はありません。MCP ツールは代わりに事前に読み込まれます。Claude Code は後でツール検索を再度試みますが、その際にもう一度リクエストが拒否されることになります。

#### `ENABLE_TOOL_SEARCH=auto` のしきい値を下回っても遅延されたままのツール

ツールの定義の合計が `auto` のしきい値を下回っているにもかかわらず、[`/context`](https://code.claude.com/docs/ja/commands#all-commands) でツールに `(deferred)` または `(loaded on-demand)` のラベルが付いている場合、この会話ではすでにツール検索がオンになっており、そのままオンが維持されています。合計は後から減ることがあります。たとえば、セッションを再開した後に MCP サーバーが再接続している間などです。特に対処する必要はありません。Claude は、タスクで必要になったときにそれぞれのツールを読み込みます。

### サーバーを遅延読み込みの対象外にする

サーバーのツールを検索ステップなしで常に Claude から見えるようにしたい場合は、そのサーバーの設定で `alwaysLoad` を `true` に設定します。これにより、`ENABLE_TOOL_SEARCH` の設定に関係なく、サーバーのツールがコンテキストに読み込まれます。事前に読み込まれるツールはそれぞれ、本来会話に使えるはずのコンテキストを消費するため、この設定は Claude がすべてのターンで必要とする少数のツールに限って使用してください。

次の `.mcp.json` エントリは、他のサーバーを遅延させたまま、1 つの HTTP サーバーを対象外にします。

```json theme={null}
{
  "mcpServers": {
    "core-tools": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "alwaysLoad": true
    }
  }
}
```

`alwaysLoad` フィールドはすべてのサーバータイプで使用できます。

### サーバーのツールを遅延させる

サーバーのすべてのツールをツール検索の背後に置いたままにするには、MCP 設定内のそのサーバーのエントリで `"alwaysLoad": false` を設定します。これには、サーバーの作成者が[事前に読み込むようマークした](#per-tool-alwaysload)ツールも含まれます。`alwaysLoad` を省略した場合、マークされたツールは事前に読み込まれます。Claude Code v2.1.287 以降が必要です。

## MCP プロンプトをコマンドとして使用する

MCP サーバーは Claude Code でコマンドとして利用可能になるプロンプトを公開できます。

`anthropic-skills` という名前のサーバーからのプロンプトは表示されません。これは Claude Code が [その名前を予約](https://code.claude.com/docs/ja/skills.md#names-reserved-for-synced-skills)しているためです。これは claude.ai から同期されたスキル用です。サーバーのツールは引き続き機能します。プロンプトを一覧表示するには、MCP 設定でサーバーの名前を変更してください。

### MCP プロンプトを実行する

**1. 利用可能なプロンプトを検出する**

`/` と入力して、MCP サーバーからのプロンプトを含む、利用可能なコマンドを確認します。Claude Code は各 MCP プロンプトを `/servername:promptname (MCP)` として一覧表示します。`/mcp__servername__promptname` と入力して実行することもできます。

**2. 引数なしでプロンプトを実行する**

```text wrap theme={null}
/mcp__github__list_prs
```

**3. 引数付きでプロンプトを実行する**

コマンドの後に、プロンプトの引数を空白で区切って渡します：

```text wrap theme={null}
/mcp__github__pr_review 456
```

```text wrap theme={null}
/mcp__jira__create_issue login-bug high
```

> [!TIP]
>
> ヒント：
>
> * MCP プロンプトは接続されたサーバーから動的に検出されます
> * 引数はプロンプトの定義されたパラメータに基づいて解析されます
> * プロンプト結果は会話に直接注入されます
> * `/mcp__servername__promptname` の形式では、Claude Code はサーバー名内の `A-Z`、`a-z`、`0-9`、`_`、および `-` 以外の文字を `_` に置き換え、サーバーが宣言したプロンプト名を使用します

## 管理対象 MCP 設定

MCP サーバーへの接続をユーザーが行えるかを一元管理する必要がある組織の場合は、[管理対象 MCP 設定](https://code.claude.com/docs/ja/managed-mcp.md)を参照してください。`managed-mcp.json` を使用した固定サーバーセットのデプロイ、`managedMcpServers` を使用したすべてのユーザーへのサーバー提供、`allowedMcpServers` と `deniedMcpServers` によるサーバーの制限、およびサーバーがブロックされた場合にユーザーに表示される内容について説明しています。
