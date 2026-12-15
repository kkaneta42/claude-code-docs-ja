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

# チャネルリファレンス

> webhook、アラート、チャットメッセージを Claude Code セッションにプッシュする MCP サーバーを構築します。チャネルコントラクトのリファレンス：機能宣言、通知イベント、返信ツール、送信者ゲーティング、権限リレー。

> [!NOTE]
>
> チャネルは[リサーチプレビュー](https://code.claude.com/docs/ja/channels.md#research-preview)段階にあります。Team および Enterprise 組織は[明示的に有効化](https://code.claude.com/docs/ja/channels.md#enterprise-controls)する必要があります。

チャネルは、Claude Code セッションにイベントをプッシュする MCP サーバーで、Claude がターミナルの外で発生していることに反応できるようにします。

一方向または双方向のチャネルを構築できます。一方向チャネルは、アラート、webhook、または監視イベントを転送して Claude が対応できるようにします。チャットブリッジのような双方向チャネルは、Claude がメッセージを返送できるように[返信ツールを公開](#expose-a-reply-tool)することもできます。信頼できる送信者パスを持つチャネルは、[権限プロンプトをリレー](#relay-permission-prompts)することを選択して、ツール使用をリモートで承認または拒否できます。

このページでは以下をカバーしています：

* [概要](#overview)：チャネルの仕組み
* [必要なもの](#what-you-need)：要件と一般的な手順
* [例：webhook レシーバーを構築](#example-build-a-webhook-receiver)：最小限の一方向ウォークスルー
* [サーバーオプション](#server-options)：コンストラクタフィールド
* [通知フォーマット](#notification-format)：イベントペイロードと配信動作
* [返信ツールを公開](#expose-a-reply-tool)：Claude がメッセージを返送できるようにする
* [インバウンドメッセージをゲート](#gate-inbound-messages)：プロンプトインジェクションを防ぐための送信者チェック
* [権限プロンプトをリレー](#relay-permission-prompts)：ツール承認プロンプトをリモートチャネルに転送

既存のチャネルを使用する場合は、[チャネル](https://code.claude.com/docs/ja/channels.md)を参照してください。Telegram、Discord、iMessage、および fakechat はリサーチプレビューに含まれています。

## 概要

チャネルは、Claude Code と同じマシン上で実行される[MCP](https://modelcontextprotocol.io) サーバーです。Claude Code はそれをサブプロセスとして生成し、stdio 経由で通信します。チャネルサーバーは、外部システムと Claude Code セッション間のブリッジです：

* **チャットプラットフォーム**（Telegram、Discord）：プラグインはローカルで実行され、プラットフォームの API をポーリングして新しいメッセージを取得します。誰かがボットに DM を送信すると、プラグインはメッセージを受け取り、Claude に転送します。公開する URL は不要です。
* **Webhook**（CI、監視）：サーバーはローカル HTTP ポートでリッスンします。外部システムがそのポートに POST し、サーバーはペイロードを Claude にプッシュします。

![外部システムがローカルチャネルサーバーに接続し、そのサーバーが stdio 経由で Claude Code と通信するアーキテクチャ図](https://mintcdn.com/claude-code/9FG0ZKj9uKYiHmbi/images/channel-architecture.svg?fit=max\&auto=format\&n=9FG0ZKj9uKYiHmbi\&q=85\&s=9a037b7da80184ae49015c0256b21a1f)

## 必要なもの

唯一のハード要件は、[`@modelcontextprotocol/sdk`](https://www.npmjs.com/package/@modelcontextprotocol/sdk) パッケージと Node.js 互換ランタイムです。[Bun](https://bun.sh)、[Node](https://nodejs.org)、[Deno](https://deno.com) すべて動作します。

サーバーは以下を実行する必要があります：

1. `claude/channel` 機能を宣言して、Claude Code が通知リスナーを登録するようにする
2. 何かが発生したときに `notifications/claude/channel` イベントを発行する
3. [stdio トランスポート](https://modelcontextprotocol.io/docs/concepts/transports#standard-io)経由で接続する

[サーバーオプション](#server-options)と[通知フォーマット](#notification-format)セクションでは、これらのそれぞれについて詳しく説明しています。完全なウォークスルーについては、[例：webhook レシーバーを構築](#example-build-a-webhook-receiver)を参照してください。

リサーチプレビュー中、カスタムチャネルは[承認許可リスト](https://code.claude.com/docs/ja/channels.md#supported-channels)にありません。ローカルでテストするには `--dangerously-load-development-channels` を使用してください。詳細については、[リサーチプレビュー中のテスト](#test-during-the-research-preview)を参照してください。

## 例：webhook レシーバーを構築する

このウォークスルーでは、HTTP リクエストを待ち受けて Claude Code セッションに転送する単一ファイルのサーバーをビルドします。完了すると、CI パイプライン、監視アラート、`curl` コマンドなど、マシン上で HTTP POST を送信できるものであれば何でも Claude にイベントをプッシュできるようになります。

この例では、組み込みの HTTP サーバーと TypeScript サポートを備えた [Bun](https://bun.sh) をランタイムとして使用します。代わりに [Node](https://nodejs.org) や [Deno](https://deno.com) を使用することもできます。唯一の要件は [MCP SDK](https://www.npmjs.com/package/@modelcontextprotocol/sdk) です。

**1. プロジェクトを作成する**

[権限リレー](#relay-permission-prompts)の例では `zod` を直接インポートするため、MCP SDK と一緒にインストールします。新しいディレクトリを作成し、両方をインストールします。

```bash theme={null}
mkdir webhook-channel && cd webhook-channel
bun add @modelcontextprotocol/sdk zod
```

**2. チャネルサーバーを作成する**

`webhook.ts` という名前のファイルを作成します。これがチャネルサーバーの全体です。stdio 経由で Claude Code に接続し、ポート 8788 で HTTP POST を待ち受けます。POST が届くと、その本文をチャネルイベントとして Claude にプッシュします。

```ts title="webhook.ts" theme={null}
#!/usr/bin/env bun
import { Server } from '@modelcontextprotocol/sdk/server/index.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'

// MCP サーバーを作成し、チャネルとして宣言する
const mcp = new Server(
  { name: 'webhook', version: '0.0.1' },
  {
    // このキーによってチャネルになる — Claude Code はこれに対してリスナーを登録する
    capabilities: { experimental: { 'claude/channel': {} } },
    // サーバー接続時に Claude Code がこれをコンテキストとして Claude に渡すので、Claude はこれらのイベントの扱い方を把握できる
    instructions: 'Events from the webhook channel arrive as <channel source="webhook" ...>. They are one-way: read them and act, no reply expected.',
  },
)

// stdio 経由で Claude Code に接続する（Claude Code がこのプロセスを起動する）
await mcp.connect(new StdioServerTransport())

// POST を Claude に転送する HTTP サーバーを起動する
Bun.serve({
  port: 8788,  // 空いているポートならどれでもよい
  // 他のマシンからのアクセスをブロックする。このマシン上の Web ページは下の fetch ハンドラーがブロックする
  hostname: '127.0.0.1',
  async fetch(req) {
    // このマシン上の Web ページもこのポートに到達できる。ブラウザーは POST やクロスサイトの
    // 読み取りに Origin を付け、DNS リバインディングではローカルでない Host が残るため、どちらも拒否する
    const local = /^(localhost|127\.0\.0\.1)(:\d+)?$/i.test(req.headers.get('host') ?? '')
    if (!local || req.headers.has('origin')) return new Response('forbidden', { status: 403 })
    if (req.method !== 'POST') return new Response('POST only', { status: 405 })
    const body = await req.text()
    await mcp.notification({
      method: 'notifications/claude/channel',
      params: {
        content: body,  // <channel> タグの本文になる
        // 各キーがタグの属性になる。例：<channel path="/" method="POST">
        meta: { path: new URL(req.url).pathname, method: req.method },
      },
    })
    return new Response('ok')
  },
})
```

このファイルは、サーバーの設定、stdio 経由での接続、HTTP リスナーの起動をこの順序で行います。

* **サーバー設定**：capabilities に `claude/channel` を含めて MCP サーバーを作成します。これにより、Claude Code はこれがチャネルであると認識します。サーバーが接続すると、Claude Code は [`instructions`](#server-options) 文字列をコンテキストとして Claude に渡します。どのようなイベントが届くのか、返信すべきかどうか、返信する場合はどのようにルーティングするかを Claude に伝えてください。
* **stdio 接続**：stdin/stdout 経由で Claude Code に接続します。これはあらゆる [MCP サーバー](https://modelcontextprotocol.io/docs/concepts/transports#standard-io)で標準的な方法です。
* **HTTP リスナー**：ポート 8788 でローカル Web サーバーを起動します。`Host` が `localhost` または `127.0.0.1` でない場合や、`Origin` ヘッダーを含む場合を除き、各 POST 本文は `mcp.notification()` を介してチャネルイベントとして Claude に転送されます。`content` がイベント本文になり、各 `meta` エントリは `<channel>` タグの属性になります。

  リスナーは `mcp` インスタンスにアクセスする必要があるため、同じプロセス内で実行されます。大規模なプロジェクトでは、別々のモジュールに分割することもできます。

**3. サーバーを Claude Code に登録する**

Claude Code がサーバーの起動方法を認識できるように、MCP 設定にサーバーを追加します。同じディレクトリ内のプロジェクトレベルの `.mcp.json` では、相対パスを使用します。`~/.claude.json` のユーザーレベルの設定では、どのプロジェクトからでもサーバーを見つけられるように完全な絶対パスを使用します。

```json title=".mcp.json" theme={null}
{
  "mcpServers": {
    "webhook": { "command": "bun", "args": ["./webhook.ts"] }
  }
}
```

Claude Code は起動時に MCP 設定を読み込み、各サーバーをサブプロセスとして起動します。

**4. チャネルを指定してセッションを開始する**

リサーチプレビュー期間中、カスタムチャネルは許可リストに含まれていないため、開発用フラグを付けて Claude Code を起動します。

```bash theme={null}
claude --dangerously-load-development-channels server:webhook
```

セッションが開く前に、次のダイアログに応答します。ダイアログは以下の順序で表示されます。

* **フォルダーの信頼**：このフォルダーまたはその上位のフォルダーを[信頼していない](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)場合に表示されます。**Yes, I trust this folder** で始まるオプションを選択します。
* **プロジェクトサーバーの同意**：プロジェクトレベルの `.mcp.json` ファイルにサーバーを追加した後、初めてセッションを開始するときに表示されます。ダイアログには「New MCP server found in this project: webhook」と表示されます。**Use this MCP server** を選択します。
* **開発用チャネルの警告**：読み込もうとしている開発用チャネルを一覧表示します。続行するには **I am using this for local development** を、終了するには **Exit** を選択します。

同意すると、Claude Code は `webhook.ts` をサブプロセスとして起動し、設定したポート（この例では 8788）で HTTP リスナーが自動的に起動します。サーバーを自分で実行する必要はありません。

起動バナーの下に薄く表示される通知に、指定したチャネルが一覧表示されます：`Channels (experimental) messages from server:webhook inject directly in this session · restart without --dangerously-load-development-channels to stop`。

「blocked by org policy」と表示された場合は、まず組織の管理者が[チャネルを有効化](https://code.claude.com/docs/ja/channels.md#enterprise-controls)する必要があります。

**5. テストイベントを送信する**

別のターミナルで、メッセージを含む HTTP POST をサーバーに送信して webhook をシミュレートします。この例では、CI の失敗アラートをポート 8788（または設定したポート）に送信します。

```bash theme={null}
curl -X POST localhost:8788 -d "build failed on main: https://ci.example.com/run/1234"
```

ペイロードは `<channel>` タグとして Claude のコンテキストに届きます。

```text theme={null}
<channel source="webhook" path="/" method="POST">
build failed on main: https://ci.example.com/run/1234
</channel>
```

ターミナルでは、イベントは生のタグではなく、`← webhook: build failed on main: https://ci.example.com/run/1234` という 1 行の要約として表示されます。その後、Claude が応答を開始し、ファイルの読み取りやコマンドの実行など、メッセージが必要とする作業を行う様子が確認できます。これは一方向のチャネルなので、Claude はセッション内で動作しますが、webhook を通じて何かを送り返すことはありません。返信を追加するには、[返信ツールを公開する](#expose-a-reply-tool)を参照してください。

イベントが届かない場合、診断方法は `curl` が返した結果によって異なります。

* **`curl` は成功したが Claude に何も届かない**：セッションで `/mcp` を実行してサーバーのステータスを確認します。`failed` ステータスは通常、サーバーファイル内の依存関係またはインポートのエラーを意味します。stderr のトレースを確認するには、`claude --debug --dangerously-load-development-channels server:webhook` で再起動し、`~/.claude/debug/<session-id>.txt` のデバッグログを確認します。
* **`curl` が「connection refused」で失敗する**：ポートがまだバインドされていないか、以前の実行で残った古いプロセスがポートを占有しています。`lsof -i :<port>` で待ち受けているものを確認できます。セッションを再起動する前に、古いプロセスを `kill` してください。
* **`curl` が `forbidden` を出力する**：サーバーは、`Host` が `localhost` または `127.0.0.1` で、かつ `Origin` ヘッダーがないリクエストのみを受け付けます。`Origin` ヘッダーを付けずに、使用しているポートの `localhost` にリクエストを送信してください。

[fakechat サーバー](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/fakechat)は、このパターンを拡張し、Web UI、ファイル添付、双方向チャットのための返信ツールを追加しています。

## リサーチプレビュー中のテスト

リサーチプレビュー中、すべてのチャネルは登録するために[承認許可リスト](https://code.claude.com/docs/ja/channels.md#research-preview)にある必要があります。開発フラグは、確認プロンプトの後、特定のエントリの許可リストをバイパスします。この例は両方のエントリタイプを示しています：

```bash theme={null}
# 開発中のプラグインをテスト
claude --dangerously-load-development-channels plugin:yourplugin@yourmarketplace

# ベアな .mcp.json サーバーをテスト（プラグインラッパーはまだない）
claude --dangerously-load-development-channels server:webhook
```

開発フラグは、Claude Code が確認プロンプトを表示できる対話セッションで実行してください。`-p` を使用した非対話モードや Agent SDK 経由でフラグを渡した場合、Claude Code はフラグを無視し、チャネルは登録されません。

バイパスはエントリごとです。このフラグを `--channels` と組み合わせても、バイパスは `--channels` エントリに拡張されません。リサーチプレビュー中、あなたのチャネルは承認許可リストにないため、構築とテスト中は開発フラグに留まります。

> [!NOTE]
>
> このフラグは許可リストのみをスキップします。`channelsEnabled` 組織ポリシーは引き続き適用されます。信頼できないソースからチャネルを実行するために使用しないでください。

## サーバーオプション

チャネルは [`Server`](https://modelcontextprotocol.io/docs/learn/server-concepts) コンストラクタでこれらのオプションを設定します。`instructions` と `capabilities.tools` フィールドは[標準 MCP](https://modelcontextprotocol.io/docs/learn/server-concepts) です。`capabilities.experimental['claude/channel']` と `capabilities.experimental['claude/channel/permission']` はチャネル固有の追加です：

| フィールド | タイプ | 説明 |
| :- | :- | :- |
| `capabilities.experimental['claude/channel']` | `object` | 必須。常に `{}`。存在は通知リスナーを登録します。 |
| `capabilities.experimental['claude/channel/permission']` | `object` または `false` | オプション。`{}` に設定して、このチャネルが権限リレーリクエストを受け取ることができることを宣言します。宣言されると、Claude Code はツール承認プロンプトをチャネルに転送して、リモートで承認または拒否できるようにします。オプトアウトするには、キーを省略するか、`false` に設定します。v2.1.234 より前では、Claude Code は `false` を宣言として扱いました。[権限プロンプトをリレー](#relay-permission-prompts)を参照してください。 |
| `capabilities.tools` | `object` | 双方向のみ。常に `{}`。標準 MCP ツール機能。[返信ツールを公開](#expose-a-reply-tool)を参照してください。 |
| `instructions` | `string` | 推奨。Claude Code はサーバーが接続するときにそれを Claude にコンテキストとして配信します。Claude に期待するイベント、`<channel>` タグ属性の意味、返信するかどうか、返信する場合はどのツールを使用するか、どの属性を返送するか（`chat_id` など）を伝えます。 |

一方向チャネルを作成するには、`capabilities.tools` を省略します。この例は、チャネル機能、ツール、および設定された命令を含む双方向セットアップを示しています：

```ts theme={null}
import { Server } from '@modelcontextprotocol/sdk/server/index.js'

const mcp = new Server(
  { name: 'your-channel', version: '0.0.1' },
  {
    capabilities: {
      experimental: { 'claude/channel': {} },  // チャネルリスナーを登録
      tools: {},  // 一方向チャネルの場合は省略
    },
    // Claude Code はサーバーが接続するときにこれを Claude に配信するため、イベントの処理方法を知っている
    instructions: 'Messages arrive as <channel source="your-channel" ...>. Reply with the reply tool.',
  },
)
```

## 通知フォーマット

サーバーは `notifications/claude/channel` を 2 つのパラメータで発行します：

| フィールド | タイプ | 説明 |
| :- | :- | :- |
| `content` | `string` | イベント本文。`<channel>` タグの本文として配信されます。 |
| `meta` | `Record<string, string>` | オプション。各エントリは `<channel>` タグの属性になり、chat ID、送信者名、またはアラート重大度などのルーティングコンテキストを提供します。キーは識別子である必要があります：文字、数字、アンダースコアのみ。ハイフンまたは他の文字を含むキーはサイレントにドロップされます。 |

サーバーは `Server` インスタンスで `mcp.notification()` を呼び出してイベントをプッシュします。この例は、2 つのメタキーを持つ CI 失敗アラートをプッシュします：

```ts theme={null}
await mcp.notification({
  method: 'notifications/claude/channel',
  params: {
    content: 'build failed on main: https://ci.example.com/run/1234',
    meta: { severity: 'high', run_id: '1234' },
  },
})
```

イベントは Claude のコンテキストに `<channel>` タグでラップされて到着します。`source` 属性はサーバーの設定名から自動的に設定されます：

```text theme={null}
<channel source="your-channel" severity="high" run_id="1234">
build failed on main: https://ci.example.com/run/1234
</channel>
```

Claude Code は通知の受信確認を返しません。`mcp.notification()` の `await` は、メッセージがトランスポートに書き込まれるときに解決され、Claude が処理したときではありません。セッションがチャネルとしてサーバーを読み込んでいない場合、または組織ポリシーがそれをブロックしている場合、Claude Code はイベントをサイレントにドロップし、サーバーにエラーを返しません。

配信確認が必要な場合は、サーバーでイベント状態を追跡し、Claude が状態を報告するために呼び出せる[返信ツール](#expose-a-reply-tool)を公開します。

イベントはセッションにキューイングされ、順番に処理されます。Claude がビジーの間に複数の通知が到着した場合、次のターンで一緒に配信され、Claude はそれらをグループとして処理します。独立したイベントストリームを同時に処理するには、別のセッションを実行します。

## 返信ツールを公開

チャネルが双方向の場合、アラートフォワーダーではなくチャットブリッジのような場合、Claude がメッセージを返送するために呼び出せる標準 [MCP ツール](https://modelcontextprotocol.io/docs/concepts/tools)を公開します。返信ツールには 3 つのコンポーネントがあります：

1. `Server` コンストラクタ機能に `tools: {}` エントリがあり、Claude Code がツールを検出できるようにする
2. ツールのスキーマを定義し、送信ロジックを実装するツールハンドラー
3. Claude に何時どのようにツールを呼び出すかを伝える `Server` コンストラクタの `instructions` 文字列

これらを[上記の webhook レシーバー](#example-build-a-webhook-receiver)に追加するには：

**1. ツール検出を有効化**

`webhook.ts` の `Server` コンストラクタで、Claude Code がサーバーがツールを提供することを知るように、機能に `tools: {}` を追加します：

```ts theme={null}
capabilities: {
  experimental: { 'claude/channel': {} },
  tools: {},  // ツール検出を有効化
},
```

**2. 返信ツールを登録**

以下を `webhook.ts` に追加します。`import` はファイルの上部の他のインポートと一緒に移動します。2 つのハンドラーは `Server` コンストラクタと `mcp.connect()` の間に移動します。これは、Claude が `chat_id` と `text` で呼び出せる `reply` ツールを登録します：

```ts theme={null}
// webhook.ts の上部に追加
import { ListToolsRequestSchema, CallToolRequestSchema } from '@modelcontextprotocol/sdk/types.js'

// Claude は起動時にこれをクエリして、サーバーが提供するツールを検出
mcp.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: 'reply',
    description: 'Send a message back over this channel',
    // inputSchema は Claude に渡すべき引数を伝える
    inputSchema: {
      type: 'object',
      properties: {
        chat_id: { type: 'string', description: 'The conversation to reply in' },
        text: { type: 'string', description: 'The message to send' },
      },
      required: ['chat_id', 'text'],
    },
  }],
}))

// Claude がツールを呼び出したいときにこれを呼び出す
mcp.setRequestHandler(CallToolRequestSchema, async req => {
  if (req.params.name === 'reply') {
    const { chat_id, text } = req.params.arguments as { chat_id: string; text: string }
    // send() はアウトバウンド：チャットプラットフォームに POST、またはローカル
    // テストの場合は下の完全な例に示されている SSE ブロードキャスト。
    send(`Reply to ${chat_id}: ${text}`)
    return { content: [{ type: 'text', text: 'sent' }] }
  }
  throw new Error(`unknown tool: ${req.params.name}`)
})
```

**3. 命令を更新**

`Server` コンストラクタの `instructions` 文字列を更新して、Claude がツール経由で返信をルーティングすることを知るようにします。この例は、Claude にインバウンドタグから `chat_id` を渡すように伝えます：

```ts theme={null}
instructions: 'Messages arrive as <channel source="webhook" chat_id="...">. Reply with the reply tool, passing the chat_id from the tag.'
```

以下は、双方向サポート付きの完全な `webhook.ts` です。アウトバウンド返信は [Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)（SSE）を使用して `GET /events` でストリーミングされるため、`curl -N localhost:8788/events` はそれらをライブで見ることができます。インバウンドチャットは `POST /` に到着します：

```ts title="返信ツール付きの完全な webhook.ts" expandable theme={null}
#!/usr/bin/env bun
import { Server } from '@modelcontextprotocol/sdk/server/index.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'
import { ListToolsRequestSchema, CallToolRequestSchema } from '@modelcontextprotocol/sdk/types.js'

// --- アウトバウンド：/events の任意の curl -N リスナーに書き込み ---
// 実際のブリッジはチャットプラットフォームに POST します。
const listeners = new Set<(chunk: string) => void>()
function send(text: string) {
  const chunk = text.split('\n').map(l => `data: ${l}\n`).join('') + '\n'
  for (const emit of listeners) emit(chunk)
}

const mcp = new Server(
  { name: 'webhook', version: '0.0.1' },
  {
    capabilities: {
      experimental: { 'claude/channel': {} },
      tools: {},
    },
    instructions: 'Messages arrive as <channel source="webhook" chat_id="...">. Reply with the reply tool, passing the chat_id from the tag.',
  },
)

mcp.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: 'reply',
    description: 'Send a message back over this channel',
    inputSchema: {
      type: 'object',
      properties: {
        chat_id: { type: 'string', description: 'The conversation to reply in' },
        text: { type: 'string', description: 'The message to send' },
      },
      required: ['chat_id', 'text'],
    },
  }],
}))

mcp.setRequestHandler(CallToolRequestSchema, async req => {
  if (req.params.name === 'reply') {
    const { chat_id, text } = req.params.arguments as { chat_id: string; text: string }
    send(`Reply to ${chat_id}: ${text}`)
    return { content: [{ type: 'text', text: 'sent' }] }
  }
  throw new Error(`unknown tool: ${req.params.name}`)
})

await mcp.connect(new StdioServerTransport())

let nextId = 1
Bun.serve({
  port: 8788,
  hostname: '127.0.0.1',
  idleTimeout: 0,  // アイドル SSE ストリームを閉じない
  async fetch(req) {
    // このマシン上の Web ページもこのポートに到達できる：ブラウザは POST やクロスサイトの読み取りに
    // Origin を付与し、DNS リバインディングではローカルでない Host が残るため、どちらも拒否する
    const local = /^(localhost|127\.0\.0\.1)(:\d+)?$/i.test(req.headers.get('host') ?? '')
    if (!local || req.headers.has('origin')) return new Response('forbidden', { status: 403 })
    const url = new URL(req.url)

    // GET /events：SSE ストリーム、curl -N が Claude の返信をライブで見ることができる
    if (req.method === 'GET' && url.pathname === '/events') {
      const stream = new ReadableStream({
        start(ctrl) {
          ctrl.enqueue(': connected\n\n')  // curl が何かをすぐに表示するように
          const emit = (chunk: string) => ctrl.enqueue(chunk)
          listeners.add(emit)
          req.signal.addEventListener('abort', () => listeners.delete(emit))
        },
      })
      return new Response(stream, {
        headers: { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache' },
      })
    }

    if (req.method !== 'POST') return new Response('POST only', { status: 405 })

    // POST：チャネルイベントとして Claude に転送
    const body = await req.text()
    const chat_id = String(nextId++)
    await mcp.notification({
      method: 'notifications/claude/channel',
      params: {
        content: body,
        meta: { chat_id, path: url.pathname, method: req.method },
      },
    })
    return new Response('ok')
  },
})
```

[fakechat サーバー](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/fakechat)は、ファイル添付とメッセージ編集を含むより完全な例を示しています。

## インバウンドメッセージをゲート

ゲートなしチャネルはプロンプトインジェクションベクトルです。エンドポイントに到達できる誰もが Claude の前にテキストを置くことができます。チャットプラットフォームまたはパブリックエンドポイントをリッスンするチャネルは、何かを発行する前に実際の送信者チェックが必要です。

`mcp.notification()` を呼び出す前に、送信者を許可リストに対してチェックします。この例は、許可リストにない送信者からのメッセージをドロップします：

```ts theme={null}
const allowed = new Set(loadAllowlist())  // access.json またはそれに相当するもの

// メッセージハンドラー内、発行する前：
if (!allowed.has(message.from.id)) {  // 送信者、ルームではない
  return  // サイレントにドロップ
}
await mcp.notification({ ... })
```

チャットまたはルーム ID ではなく、送信者の ID でゲートします：例では `message.from.id`、`message.chat.id` ではありません。グループチャットでは、これらは異なり、ルームでゲートすると、許可リストに登録されたグループ内の誰もがセッションにメッセージを注入できます。

[Telegram](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram) と [Discord](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/discord) チャネルは、同じ方法でダイレクトメッセージを送信者許可リストでゲートします。[ペアリング](https://code.claude.com/docs/ja/channels.md#security)でリストをブートストラップします。完全なペアリングフローについては、いずれかの実装を参照してください。[iMessage](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/imessage) チャネルは異なるアプローチを取ります：起動時にメッセージデータベースからユーザー自身のアドレスを検出し、それらを自動的に通します。他の送信者はハンドルで追加されます。

> [!WARNING]
>
> `127.0.0.1` にバインドすると、他のマシンはポートに到達できませんが、同じマシン上のブラウザで開いている Web ページは到達できます。ハンドラーの冒頭で[ウォークスルー](#example-build-a-webhook-receiver)の `Host` と `Origin` のチェックを行い、何かが Claude に届く前に POST 以外のリクエストを拒否してください。

## 権限プロンプトをリレー

Claude が承認が必要なツールを呼び出すと、ローカルターミナルダイアログが開き、セッションが待機します。双方向チャネルは、同じプロンプトを並行して受け取り、別のデバイスでそれをリレーすることを選択できます。両方がライブのままです：ターミナルまたは電話で答えることができ、Claude Code は最初に到着した答えを適用し、もう一方を閉じます。

リレーは `Bash`、`Write`、`Edit` などのツール使用承認をカバーします。プロジェクト信頼と MCP サーバー同意ダイアログはリレーされません。これらはローカルターミナルにのみ表示されます。

Claude Code v2.1.234 以降は、セッション用にチャネルとして登録したサーバーにのみ権限リクエストを送信するため、リレーは[セッションオプトインと組織コントロール](https://code.claude.com/docs/ja/channels.md#security)と同じ背後にあります。リレーはまた、`--channels` または開発フラグでサーバーをオプトインし、サーバーが権限機能を宣言することを必要とします。

### リレーの仕組み

権限プロンプトが開くと、リレーループには 4 つのステップがあります：

1. Claude Code は短いリクエスト ID を生成し、サーバーに通知
2. サーバーはプロンプトと ID をチャットアプリに転送
3. リモートユーザーは yes または no と ID で返信
4. インバウンドハンドラーは返信を判定に解析し、Claude Code は ID が開いているリクエストと一致する場合のみそれを適用

ローカルターミナルダイアログはこのすべてを通じて開いたままです。ターミナルの誰かがリモート判定が到着する前に答えた場合、その答えが代わりに適用され、保留中のリモートリクエストはドロップされます。

![シーケンス図：Claude Code は権限リクエスト通知をチャネルサーバーに送信し、サーバーはプロンプトと ID をチャットアプリにフォーマットして送信し、人間は判定で返信し、サーバーはその返信を権限通知に解析して Claude Code に戻す](https://mintcdn.com/claude-code/9FG0ZKj9uKYiHmbi/images/channel-permission-relay.svg?fit=max\&auto=format\&n=9FG0ZKj9uKYiHmbi\&q=85\&s=97d57f128f0da55f105ab1e3a7e10240)

### 権限リクエストフィールド

Claude Code からのアウトバウンド通知は `notifications/claude/channel/permission_request` です。[チャネル通知](#notification-format)のように、トランスポートは標準 MCP ですが、メソッドとスキーマは Claude Code 拡張です。`params` オブジェクトには、サーバーが発信プロンプトにフォーマットする 4 つの文字列フィールドがあります：

| フィールド | 説明 |
| - | - |
| `request_id` | `a`-`z` から `l` なしで描画された 5 つの小文字。電話で入力するときに `1` または `I` として読まれることはありません。発信プロンプトに含めて、返信で反映できるようにします。Claude Code は発行した ID を持つ判定のみを受け入れます。ローカルターミナルダイアログはこの ID を表示しないため、アウトバウンドハンドラーはそれを学ぶ唯一の方法です。 |
| `tool_name` | Claude が使用したいツールの名前、例えば `Bash` または `Write`。 |
| `description` | この特定のツール呼び出しが何をするかの人間が読める要約。コマンド自体ではありません。Bash 呼び出しの場合、これは Claude のコマンドの説明です。モデルが説明を与えない場合、フィールドは定数 `Run shell command` であり、ゼロのコマンド詳細を持ちます。余地がある場合は `input_preview` をレンダリングします。 |
| `input_preview` | ツールの引数を JSON 形式の表示テキストとして、トップレベルフィールドごとにキー付けされたもの。Bash の場合はコマンド。Write の場合はファイルパスとコンテンツ。1 行のメッセージの余地しかない場合はプロンプトから省略します。サーバーは何を表示するかを決定します。 |

Claude Code v2.1.211 以降のクライアントは、リレーする前に `description` と `input_preview` を 3 つの方法でサニタイズします：

* Claude Code は方向オーバーライド文字、非表示文字、および引用符や山括弧に似た文字を中立化します。
* Claude Code は連続するホワイトスペースをそれぞれ単一スペースにまとめます。
* Claude Code はテキスト全体を最大 3,500 コードポイントまでリレーします。より長い値の場合、カウント済みの `⋯ N code points elided ⋯` マーカーの周りにその開始と終了を受け取ります。長いコマンドの終了は依然として承認者に到達します。

`input_preview` の場合、Claude Code は 3,500 制限を引数の各トップレベルフィールドに個別に適用し、JSON 自体の構造的引用符を保持します。v2.1.211 より前のクライアントは `description` をそのままリレーし、`input_preview` を 200 UTF-16 ユニットに末尾の省略記号で切り詰めます。

Claude Code v2.1.234 以降のクライアントは、循環構造や極めて大きな配列など、安全にシリアライズできない `input_preview` フィールド値の代わりに、マーカー `(value unserializable)` をリレーします。フィールドのキーは依然として受け取り、プレビューの他のフィールドは変わりません。

Claude Code v2.1.234 以降のクライアントはまた、`description` と `input_preview` の認証情報をマスクします。API キーまたは個人アクセストークンなど、認識可能なプロバイダー認証情報トークンの代わりに `[REDACTED]` を受け取ります。フィールドをレンダリングするときにマスキングの 3 つの効果を予想してください：

* Claude Code は `input_preview` 内のキー名とその値をマスクします。表示するキー名は入力のキー名と一致しない場合があります。
* Claude Code はシェル構文、パス文字、または URL 文字を含むスパンをマスクしません。マスクは承認されるコマンド、ファイルパス、または宛先を隠すことはできません。
* Claude Code は認識可能なプレフィックスを持たないシークレット、またはホワイトスペースにまたがるシークレット（秘密鍵ブロックなど）をマスクしません。両方ともサーバーにマスクされていない状態で到達します。

マスクによって、フィールドを受け取る相手が変わることはありません。マスクされずに残ったものは、`--channels` または開発用フラグでオプトインしたサーバーにのみ送られます。クライアント群をユーザー自身が管理している場合を除き、両方のフィールドを信頼できないものとして扱ってください。

サーバーが返送する判定は `notifications/claude/channel/permission` で、2 つのフィールド：上記の ID を反映する `request_id` と、`'allow'` または `'deny'` に設定された `behavior`。Allow はツール呼び出しを続行させます。Deny はそれを拒否します。どちらの判定も将来の呼び出しに影響しません。

### チャットブリッジにリレーを追加

双方向チャネルに権限リレーを追加するには、3 つのコンポーネントが必要です：

1. `Server` コンストラクタの `experimental` 機能の下に `claude/channel/permission: {}` エントリがあり、Claude Code がプロンプトを転送することを知るようにする
2. `notifications/claude/channel/permission_request` の通知ハンドラーがプロンプトをフォーマットしてプラットフォーム API 経由で送信
3. インバウンドメッセージハンドラーの確認が `yes <id>` または `no <id>` を認識し、テキストを Claude に転送する代わりに `notifications/claude/channel/permission` 判定を発行

チャネルが[送信者を認証](#gate-inbound-messages)する場合のみ機能を宣言してください。チャネル経由で返信できる誰もがセッションのツール使用を承認または拒否できるためです。

これらを[返信ツールを公開](#expose-a-reply-tool)で組み立てられたような双方向チャットブリッジに追加するには：

**1. 権限機能を宣言**

`Server` コンストラクタで、`experimental` の下に `claude/channel` と一緒に `claude/channel/permission: {}` を追加します：

```ts theme={null}
capabilities: {
  experimental: {
    'claude/channel': {},
    'claude/channel/permission': {},  // 権限リレーにオプトイン
  },
  tools: {},
},
```

**2. 受信リクエストを処理**

`Server` コンストラクタと `mcp.connect()` の間に通知ハンドラーを登録します。権限ダイアログが開くと、Claude Code は[4 つのリクエストフィールド](#permission-request-fields)で呼び出します。ハンドラーはプロンプトをプラットフォーム用にフォーマットし、ID で返信するための命令を含めます：

```ts theme={null}
import { z } from 'zod'

// setNotificationHandler はメソッドフィールドで z.literal にルーティングするため、
// このスキーマはバリデータとディスパッチキーの両方です
const PermissionRequestSchema = z.object({
  method: z.literal('notifications/claude/channel/permission_request'),
  params: z.object({
    request_id: z.string(),     // 5 つの小文字、プロンプトに逐語的に含める
    tool_name: z.string(),      // 例：'Bash'、'Write'
    description: z.string(),    // この呼び出しの要約。信頼されないものとして扱う。
    input_preview: z.string(),  // ツール引数を JSON 形式のテキストとして。信頼されないものとして扱う。
  }),
})

mcp.setNotificationHandler(PermissionRequestSchema, async ({ params }) => {
  // send() はアウトバウンド：チャットプラットフォームに POST、またはローカル
  // テストの場合は下の完全な例に示されている SSE ブロードキャスト。
  send(
    `Claude wants to run ${params.tool_name}: ${params.description}\n` +
    // input_preview は実際の引数を持ちます。余地がある場合はレンダリングします：
    // Bash の場合、説明だけは「Run shell command」で、ゼロのコマンド詳細かもしれません
    `${params.input_preview}\n\n` +
    // 命令の ID はステップ 3 でインバウンドハンドラーが解析するもの
    `Reply "yes ${params.request_id}" or "no ${params.request_id}"`,
  )
})
```

**3. インバウンドハンドラーで判定をインターセプト**

インバウンドハンドラーは、プラットフォームからメッセージを受け取るループまたはコールバック：[送信者でゲート](#gate-inbound-messages)し、`notifications/claude/channel` を発行してチャットを Claude に転送する同じ場所。判定フォーマットを認識し、チャット転送呼び出しの代わりに権限通知を発行するチェックを追加します。

正規表現は Claude Code が生成する ID フォーマットと一致します：5 文字、`l` なし。`/i` フラグは電話オートコレクトが返信を大文字にすることを許容します。送信する前に取得した ID を小文字にします。

```ts theme={null}
// 'y abcde'、'yes abcde'、'n abcde'、'no abcde'と一致
// [a-km-z] は Claude Code が使用する ID アルファベット（小文字、'l'をスキップ）
// /i はオートコレクト大文字を許容；送信する前に取得を小文字にする
const PERMISSION_REPLY_RE = /^\s*(y|yes|n|no)\s+([a-km-z]{5})\s*$/i

async function onInbound(message: PlatformMessage) {
  if (!allowed.has(message.from.id)) return  // 最初に送信者でゲート

  const m = PERMISSION_REPLY_RE.exec(message.text)
  if (m) {
    // m[1] は判定単語、m[2] はリクエスト ID
    // チャットの代わりに Claude Code に判定通知を発行
    await mcp.notification({
      method: 'notifications/claude/channel/permission',
      params: {
        request_id: m[2].toLowerCase(),  // オートコレクト大文字の場合は正規化
        behavior: m[1].toLowerCase().startsWith('y') ? 'allow' : 'deny',
      },
    })
    return  // 判定として処理、チャットとしても転送しない
  }

  // 判定フォーマットと一致しない：通常のチャットパスにフォールスルー
  await mcp.notification({
    method: 'notifications/claude/channel',
    params: { content: message.text, meta: { chat_id: String(message.chat.id) } },
  })
}
```

リモート返信が効果を持たず、ローカルターミナルダイアログが開いたままの場合は、次の原因を確認してください：

* **フォーマットが間違っている**：インバウンドハンドラーの正規表現が一致しないため、`approve it` や ID なしの `yes` のようなテキストは通常のメッセージとして Claude にフォールスルーします。
* **ID が間違っている**：サーバーは判定を発行しますが、Claude Code はその ID を持つ開いているリクエストを見つけられず、サイレントにドロップします。
* **ID が以前のプロンプトで使用されていた**：サーバーはリクエストの ID を使って判定を発行しますが、セッション内の以前のプロンプトが同じ ID を持っていました。ID が重複すると、Claude Code はその ID を持つチャネル判定をすべてドロップします。これにより、一方のプロンプト向けの返信がもう一方を承認することはありません。ID はランダムな 5 文字なので、重複はまれです。代わりにターミナルで応答してください。

### 完全な例

以下の組み立てられた `webhook.ts` は、このページからの 3 つの拡張をすべて組み合わせます：返信ツール、送信者ゲーティング、権限リレー。ここから始める場合は、初期ウォークスルーから[プロジェクト設定と `.mcp.json` エントリ](#example-build-a-webhook-receiver)も必要です。

curl から両方向をテスト可能にするために、HTTP リスナーは 2 つのパスを提供します：

* **`GET /events`**：SSE ストリームを開いたままにし、各アウトバウンドメッセージを `data:` 行としてプッシュするため、`curl -N` は Claude の返信と権限プロンプトがライブで到着するのを見ることができます。
* **`POST /`**：インバウンド側、以前と同じハンドラー、チャット転送ブランチの前に判定フォーマットチェックが挿入されました。

```ts title="権限リレー付きの完全な webhook.ts" expandable theme={null}
#!/usr/bin/env bun
import { Server } from '@modelcontextprotocol/sdk/server/index.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'
import { ListToolsRequestSchema, CallToolRequestSchema } from '@modelcontextprotocol/sdk/types.js'
import { z } from 'zod'

// --- アウトバウンド：/events の任意の curl -N リスナーに書き込み ---
// 実際のブリッジはチャットプラットフォームに POST します。
const listeners = new Set<(chunk: string) => void>()
function send(text: string) {
  const chunk = text.split('\n').map(l => `data: ${l}\n`).join('') + '\n'
  for (const emit of listeners) emit(chunk)
}

// 送信者許可リスト。ローカルウォークスルーの場合、単一の X-Sender
// ヘッダー値「dev」を信頼します。実際のブリッジはプラットフォームのユーザー ID をチェックします。
const allowed = new Set(['dev'])

const mcp = new Server(
  { name: 'webhook', version: '0.0.1' },
  {
    capabilities: {
      experimental: {
        'claude/channel': {},
        'claude/channel/permission': {},  // 権限リレーにオプトイン
      },
      tools: {},
    },
    instructions:
      'Messages arrive as <channel source="webhook" chat_id="...">. ' +
      'Reply with the reply tool, passing the chat_id from the tag.',
  },
)

// --- 返信ツール：Claude がメッセージを返送するために呼び出す ---
mcp.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: 'reply',
    description: 'Send a message back over this channel',
    inputSchema: {
      type: 'object',
      properties: {
        chat_id: { type: 'string', description: 'The conversation to reply in' },
        text: { type: 'string', description: 'The message to send' },
      },
      required: ['chat_id', 'text'],
    },
  }],
}))

mcp.setRequestHandler(CallToolRequestSchema, async req => {
  if (req.params.name === 'reply') {
    const { chat_id, text } = req.params.arguments as { chat_id: string; text: string }
    send(`Reply to ${chat_id}: ${text}`)
    return { content: [{ type: 'text', text: 'sent' }] }
  }
  throw new Error(`unknown tool: ${req.params.name}`)
})

// --- 権限リレー：ダイアログが開くと Claude Code（Claude ではない）がこれを呼び出す
const PermissionRequestSchema = z.object({
  method: z.literal('notifications/claude/channel/permission_request'),
  params: z.object({
    request_id: z.string(),
    tool_name: z.string(),
    description: z.string(),
    input_preview: z.string(),
  }),
})

mcp.setNotificationHandler(PermissionRequestSchema, async ({ params }) => {
  send(
    `Claude wants to run ${params.tool_name}: ${params.description}\n` +
    `${params.input_preview}\n\n` +
    `Reply "yes ${params.request_id}" or "no ${params.request_id}"`,
  )
})

await mcp.connect(new StdioServerTransport())

// --- HTTP on :8788：GET /events はアウトバウンドをストリーム、POST はインバウンドをルート ---
const PERMISSION_REPLY_RE = /^\s*(y|yes|n|no)\s+([a-km-z]{5})\s*$/i
let nextId = 1

Bun.serve({
  port: 8788,
  hostname: '127.0.0.1',
  idleTimeout: 0,  // アイドル SSE ストリームを閉じない
  async fetch(req) {
    // このマシン上の Web ページもこのポートに到達できる：ブラウザーは POST やクロスサイトの読み取りに Origin を付け、
    // DNS リバインディングではローカルでない Host が残るため、どちらも拒否する
    const local = /^(localhost|127\.0\.0\.1)(:\d+)?$/i.test(req.headers.get('host') ?? '')
    if (!local || req.headers.has('origin')) return new Response('forbidden', { status: 403 })
    const url = new URL(req.url)

    // GET /events：SSE ストリーム、curl -N が返信とプロンプトをライブで見ることができる
    if (req.method === 'GET' && url.pathname === '/events') {
      const stream = new ReadableStream({
        start(ctrl) {
          ctrl.enqueue(': connected\n\n')  // curl がすぐに何かを表示するように
          const emit = (chunk: string) => ctrl.enqueue(chunk)
          listeners.add(emit)
          req.signal.addEventListener('abort', () => listeners.delete(emit))
        },
      })
      return new Response(stream, {
        headers: { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache' },
      })
    }

    if (req.method !== 'POST') return new Response('POST only', { status: 405 })

    // その他すべてはインバウンド：最初に送信者でゲート
    const body = await req.text()
    const sender = req.headers.get('X-Sender') ?? ''
    if (!allowed.has(sender)) return new Response('forbidden', { status: 403 })

    // チャットとして扱う前に判定フォーマットをチェック
    const m = PERMISSION_REPLY_RE.exec(body)
    if (m) {
      await mcp.notification({
        method: 'notifications/claude/channel/permission',
        params: {
          request_id: m[2].toLowerCase(),
          behavior: m[1].toLowerCase().startsWith('y') ? 'allow' : 'deny',
        },
      })
      return new Response('verdict recorded')
    }

    // 通常のチャット：チャネルイベントとして Claude に転送
    const chat_id = String(nextId++)
    await mcp.notification({
      method: 'notifications/claude/channel',
      params: { content: body, meta: { chat_id, path: url.pathname } },
    })
    return new Response('ok')
  },
})
```

判定パスを 3 つのターミナルでテストします。最初は Claude Code セッションで、[開発フラグ](#test-during-the-research-preview)で開始されるため、`webhook.ts` を生成します：

```bash theme={null}
claude --dangerously-load-development-channels server:webhook
```

このウォークスルーは権限ダイアログ自体をテストするため、セッションが開いたら、ステータスバーが `⏸ manual mode on` を表示するまで `Shift+Tab` を押してください。オートモードでは分類器がユーザーの代わりに `reply` 呼び出しを判断し、リモート側が答えるためのダイアログは開きません。

2 番目では、アウトバウンド側をストリーミングして、Claude の返信と権限プロンプトがライブで到着するのを見ることができます：

```bash theme={null}
curl -N localhost:8788/events
```

3 番目では、Claude がコマンドを実行しようとするメッセージを送信します：

```bash theme={null}
curl -d "list the files in this directory" -H "X-Sender: dev" localhost:8788
```

ファイルをリストすることは読み取り専用なので、Claude は承認なしでそれを実行します。権限ダイアログは Claude が `reply` ツールを呼び出して答えを返送するときに開きます。ローカルダイアログは Claude Code ターミナルで開き、少し後、`mcp__webhook__reply` のプロンプトが `/events` ストリームに表示され、5 文字の ID を含みます。リモート側から承認します：

```bash theme={null}
curl -d "yes <id>" -H "X-Sender: dev" localhost:8788
```

ローカルダイアログが閉じ、`reply` ツールが実行され、Claude の返信がストリームに到着します。

このファイルの 3 つのチャネル固有の部分：

* **`Server` コンストラクタの機能**：`claude/channel` は通知リスナーを登録し、`claude/channel/permission` は権限リレーにオプトイン、`tools` は Claude がツールを検出できるようにします。
* **アウトバウンドパス**：`reply` ツールハンドラーは Claude が会話応答のために呼び出すもの。`PermissionRequestSchema` 通知ハンドラーは権限ダイアログが開くと Claude Code が呼び出すもの。両方とも `/events` 経由でブロードキャストするために `send()` を呼び出しますが、システムの異なる部分によってトリガーされます。
* **HTTP ハンドラー**：`GET /events` は SSE ストリームを開いたままにするため、curl はアウトバウンドをライブで見ることができます。`POST` はインバウンド、`X-Sender` ヘッダーでゲート。`yes <id>` または `no <id>` 本文は Claude Code に判定通知として送信され、Claude に到達しません。その他はすべてチャネルイベントとして Claude に転送されます。

## プラグインとしてパッケージ化

チャネルをインストール可能で共有可能にするには、[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)でラップして[マーケットプレイス](https://code.claude.com/docs/ja/plugins/overview.md)に公開します。ユーザーは `/plugin install` でインストールし、`--channels plugin:<name>@<marketplace>` でセッションごとに有効化します。

独自のマーケットプレイスに公開されたチャネルは、[承認許可リスト](https://code.claude.com/docs/ja/channels.md#supported-channels)にないため、実行するには `--dangerously-load-development-channels` が必要です。デフォルトの許可リストは `claude-plugins-official` のチャネルプラグインです。管理者はプラグインを組織の独自の [`allowedChannelPlugins`](https://code.claude.com/docs/ja/channels#restrict-which-channel-plugins-can-run) リストに含めることができます。これはデフォルトの Anthropic 許可リストを置き換えます。

## 関連項目

* [チャネル](https://code.claude.com/docs/ja/channels.md)：Telegram、Discord、iMessage、または fakechat デモをインストールして使用し、Team または Enterprise 組織のチャネルを有効化
* [動作するチャネル実装](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins)：ペアリングフロー、返信ツール、ファイル添付を含む完全なサーバーコード
* [MCP](https://code.claude.com/docs/ja/mcp.md)：チャネルサーバーが実装する基礎となるプロトコル
* [プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)：チャネルをパッケージ化して、ユーザーが `/plugin install` でインストールできるようにする
