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

# Claude Code を LLM ゲートウェイに接続する

> Claude Code を組織の LLM ゲートウェイに指定します。管理者がすでに設定しているかどうかを確認するか、基本 URL と認証情報を自分で設定してから、接続を確認し、ゲートウェイエラーを修正します。

[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)は、Claude Code とモデルプロバイダーの間に組織が実行するプロキシです。組織の[ゲートウェイ認証情報](https://code.claude.com/docs/ja/llm-gateway#subscriptions-and-gateways)が有効な間、Claude Code は個人の claude.ai ログインではなく、その認証情報を使用します。

このページは、組織が運用するゲートウェイを通じて Claude Code を実行している開発者向けです。2 つのパスをカバーしています。[管理者がすでに設定しているかどうかを確認する](#check-for-an-existing-configuration)場合と、[設定していない場合に自分で設定する](#configure-claude-code-yourself)場合です。

> [!NOTE]
>
> * 組織用のゲートウェイをデプロイするには、[LLM ゲートウェイをロールアウトする](https://code.claude.com/docs/ja/llm-gateway-rollout.md)を参照してください
> * Claude Code がゲートウェイに送信する内容については、[ゲートウェイプロトコルリファレンス](https://code.claude.com/docs/ja/llm-gateway-protocol.md)を参照してください

## 既存の設定を確認する

管理者は、ゲートウェイアドレスと認証情報を [管理設定](https://code.claude.com/docs/ja/managed-settings.md)、デバイス管理、または [`apiKeyHelper`](#rotate-credentials-with-apikeyhelper) を通じて配布できるため、Claude Code は起動時にこれらを自動的に取得します。組織がすでにこれを実施したかどうかを確認するには、以下の手順に従ってください。

**1. Claude Code を起動する**

`claude` を実行してください。**Sign in to your organization's gateway** 画面が開いた場合は、Enter を押して会社のアカウントでサインインしてください。別のログイン画面が開いた場合、ゲートウェイ認証情報は配布されていません。以下の [自分で設定](#configure-claude-code-yourself) を参照してください。

**2. Status タブを確認する**

セッションに入ったら、`/status` を実行して **Status** タブを開き、次の行を確認してください。

* `Anthropic base URL`: このラインはゲートウェイアドレスが設定されている場合にのみ表示されます。表示されていない場合、Claude Code はゲートウェイを指していません。以下の [自分で設定](#configure-claude-code-yourself) を参照してください。
* `Auth token` または `API key`: `ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_API_KEY`、または `apiKeyHelper` を示すラインがあれば、ゲートウェイ認証情報がアクティブであることが確認されます。代わりに claude.ai アカウントを示す `Login method` ラインが表示される場合は、認証情報が配布されていません。[自分で設定](#set-the-credential-variable) してください。
* `Gateway sign-in`: このラインは、組織が会社のアカウントでのサインインを求めている場合に表示されます。`not signed in` と表示されている場合は、`/login` を実行してください。

**3. テストメッセージを送信する**

`/status` メニューを閉じて、Claude Code で任意のプロンプトを送信してください。Claude からの通常の応答でエラーがない場合、ゲートウェイ接続が機能していることが確認されます。

`/status` メニューのラインが正しく見えるが、Claude へのメッセージが失敗する場合は、[トラブルシューティングテーブル](#troubleshoot-gateway-errors) を参照してください。

## Claude Code を自分で設定する

Claude Code をゲートウェイ用に自分で設定するには、ゲートウェイチームから以下が必要です：

* ゲートウェイの基本 URL
* 認証情報：キーまたはトークン文字列、またはそれを取得するコマンド
  * ゲートウェイチームが認証情報の種類を指定しなかった場合、以下の[認証情報変数セクション](#set-the-credential-variable)で試すべきことをカバーしています

以下のセクションは設定を順番にカバーしています：

* [認証情報変数を設定する](#set-the-credential-variable)と[基本 URL と認証情報を設定する](#set-the-base-url-and-credential)：すべてのゲートウェイ接続に必要な 2 つの変数
* [接続を確認する](#verify-the-connection)：何かを永続化する前に機能することを確認します
* [各サーフェスを設定する](#configure-each-surface)：Claude Code CLI 以外のサーフェス（VS Code など）を使用している場合、ゲートウェイ認証情報で設定する方法を参照してください
* [追加の設定](#additional-configuration)：カスタムヘッダー、認証情報ヘルパー、モデル検出、プロバイダー形式のベース URL、ゲートウェイ経路外のトラフィックの無効化など、ベース URL と認証情報以外に一部のゲートウェイで必要となる変数です。これらは、管理者から指定された場合、またはネットワークでエグレスが制限されている場合にのみ設定してください

### 認証情報変数を設定する

Claude Code をゲートウェイに認証するには、環境変数に認証情報を設定します。どの変数を使用するかは、ゲートウェイチームが何を言ったかによって異なります：

| 認証情報を設定する場所 | 使用する場合 |
| :- | :- |
| `ANTHROPIC_AUTH_TOKEN` | ゲートウェイチームが「bearer token」または「Authorization header」と言った場合 |
| `ANTHROPIC_API_KEY` | ゲートウェイチームが「API key」または「x-api-key」と言った場合 |
| [`apiKeyHelper`](#rotate-credentials-with-apikeyhelper) | 認証情報がローテーションするか、ボールトから来る場合 |

どの種類かを指定されなかった場合は、`ANTHROPIC_AUTH_TOKEN` を使用します。以下の[検証リクエスト](#verify-the-connection)は、切り替える必要があるかどうかを判断する方法を示しています。

### 基本 URL と認証情報を設定する

ゲートウェイの基本 URL と、上記で選択した認証情報変数を環境変数として設定します。例は `ANTHROPIC_AUTH_TOKEN` を使用しています。[選択した変数](#set-the-credential-variable)が `ANTHROPIC_API_KEY` の場合は、それに置き換えてください。[シェルで](#set-as-shell-environment-variables)設定する（1 つのターミナルセッションの間のみ有効）か、[Claude Code 設定ファイルで](#set-in-a-settings-file)設定する（セッションをまたいで永続化）ことができます。

最初の接続の場合、シェルエクスポートから始めて、値を設定ファイルに移動する前に[検証リクエスト](#verify-the-connection)を実行してください。

#### シェル環境変数として設定する

ゲートウェイチームが提供した値に置き換えます：

> [tab] Bash または Zsh
>
> ```bash theme={null}
> export ANTHROPIC_BASE_URL=https://llm-gateway.example.com
> export ANTHROPIC_AUTH_TOKEN=sk-gateway-key
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $env:ANTHROPIC_BASE_URL = "https://llm-gateway.example.com"
> $env:ANTHROPIC_AUTH_TOKEN = "sk-gateway-key"
> ```

シェルエクスポートはそのターミナルセッションと、そこから開始されたプログラムにのみ適用されます。ドックまたはスタートメニューから起動されたエディターはそれらを見ません。新しいターミナル全体で値を永続化するには、同じ行をシェルプロファイル（`~/.zshrc`、`~/.bashrc`、PowerShell `$PROFILE` など）に追加してください。

ゲートウェイをシェルのみでエクスポートする場合、[スーパーバイザー](https://code.claude.com/docs/ja/agent-view.md#how-background-sessions-are-hosted)によってホストされるバックグラウンドエージェントに確実に到達しません。[各バックグラウンドセッションがゲートウェイをどのようにソースするか](https://code.claude.com/docs/ja/agent-view.md#llm-gateway)を参照してください。バックグラウンドエージェントが常にルーティングする必要があるゲートウェイには、設定ファイルを使用してください。

#### 設定ファイルで設定する

セッションをまたいで設定を保持し、[バックグラウンドエージェント](https://code.claude.com/docs/ja/agent-view.md#how-background-sessions-are-hosted)にも適用するには、[設定ファイル](https://code.claude.com/docs/ja/settings.md)の `env` ブロックで変数を設定します。設定ファイルはスコープが異なります：

* `~/.claude/settings.json` はすべてのプロジェクトに適用されます。Windows ではパスは `%USERPROFILE%\.claude\settings.json` です
* `.claude/settings.local.json` は 1 つのプロジェクトに適用されます。Claude Code はそこに設定を保存するときにグローバル gitignore に追加します。自分で作成する場合または Claude に書かせる場合は、認証情報を誤ってコミットしないように、最初に gitignore に手動で追加してください

> [!WARNING]
>
> プロジェクトの `.claude/settings.json` に認証情報を入れないでください。このファイルはコミットされ、リポジトリをクローンするすべての人と共有されます。

`env` ブロックはどちらのファイルでも同じように見えます：

```json theme={null}
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://llm-gateway.example.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-gateway-key"
  }
}
```

シェルエクスポートと設定ファイルの `env` ブロックの両方が同じ変数を設定する場合、設定ファイルの値が適用されます。`/status` を実行して、Claude Code が使用している基本 URL と認証情報ソースを確認してください。

### 接続を確認する

シェルで変数をエクスポートした状態で、ゲートウェイに 1 トークンのリクエストを直接送信します。これは Claude Code を開く前に URL と認証情報が機能することを確認するため、失敗はゲートウェイを指し、設定ではなく。以下のコマンドはシェル変数を読み取るため、設定ファイルに値を入れた場合でも[シェルエクスポート](#set-as-shell-environment-variables)が必要です。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> curl -sS -w '\n%{http_code}\n' -X POST "$ANTHROPIC_BASE_URL/v1/messages" \
>   -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
>   -H "anthropic-version: 2023-06-01" \
>   -H "content-type: application/json" \
>   -d '{"model": "claude-sonnet-4-6", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> Invoke-RestMethod -Method Post -Uri "$env:ANTHROPIC_BASE_URL/v1/messages" `
>   -Headers @{ "Authorization" = "Bearer $env:ANTHROPIC_AUTH_TOKEN"; "anthropic-version" = "2023-06-01" } `
>   -ContentType "application/json" `
>   -Body '{"model": "claude-sonnet-4-6", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
> ```

ゲートウェイが `x-api-key` ヘッダーのキーを期待する場合、Bash コマンドの `Authorization` ヘッダーを `x-api-key: $ANTHROPIC_API_KEY` に置き換えるか、PowerShell コマンドの `"Authorization"` ハッシュテーブルエントリを `"x-api-key" = "$env:ANTHROPIC_API_KEY"` に置き換えてください。

`{"id":"msg_` で始まり、`"content":[...]` フィールドを含む JSON レスポンスは、ゲートウェイに到達可能で、認証情報が機能していることを意味します。不明なモデルを示すエラーでも、ゲートウェイがリクエストを認証してからモデル名を拒否したため、URL と認証情報が機能していることを証明します。このテストのためにゲートウェイが提供するモデルを見つける必要はありません。`401` は認証情報が拒否されたことを意味します。変数を推測した場合は、もう一方に切り替えて再度エクスポートしてください。

#### Claude Code で確認する

同じシェルから `claude` を起動して、エクスポートを継承し、メッセージを送信して、`/status` を実行します。

**Status** タブで、`Anthropic base URL` 行はゲートウェイアドレスを表示する必要があり、リクエストがそこにルーティングされていることを確認します。行がない場合、変数がセッションに到達しませんでした。設定した変数を示す `Auth token` または `API key` 行があれば、保存された claude.ai ログインではなく、ゲートウェイ認証情報がアクティブであることが確認されます。

メッセージが失敗するか、`/status` がゲートウェイ URL を表示しない場合は、以下の[トラブルシューティングテーブル](#troubleshoot-gateway-errors)を参照してください。

### 認証情報変数がヘッダーにマップされる方法

各変数は認証情報を異なる HTTP ヘッダーで送信します：`ANTHROPIC_AUTH_TOKEN` は `Authorization: Bearer` で、`ANTHROPIC_API_KEY` は `x-api-key` で、`apiKeyHelper` は両方で。間違った変数の認証情報はゲートウェイが読まないヘッダーに到達し、リクエストは `401` で失敗します。検証リクエストが `401` を返した場合、もう一方の変数に切り替えて再度試してください。

### 既存のログインとの競合

claude.ai にもサインインしている場合は、CLI または [VS Code 拡張機能](#vs-code-extension)用にゲートウェイ変数を設定してから、使用する変数に応じて切り替えを完了します：

* **`ANTHROPIC_API_KEY`**：メッセージを送信する前に、[シェルでこの変数と基本 URL を設定し](#set-as-shell-environment-variables)、[`claude` を実行して](https://code.claude.com/docs/ja/setup)、[確認を求められたら](#troubleshoot-gateway-errors)キーを承認します。それまでは、インタラクティブセッションと拡張機能はログインを使用します。
* **`ANTHROPIC_AUTH_TOKEN`**：これで完了です。ログインは直ちに置き換えられます。

`/status` を実行して、どの認証情報ソースがアクティブかを確認します。起動時に 2 つのソースを示す認証競合警告が表示される場合は、使用したい認証情報について警告に示された手順に従ってください。保存されたログインをクリアするには、`/logout` を実行します。これにより API キーの承認もクリアされるため、その後キーを再度承認してください。

## 各サーフェスを設定する

CLI は、[シェルで](#set-as-shell-environment-variables)または[設定ファイルで](#set-in-a-settings-file)設定した変数を読み取ります。他のサーフェスは VS Code 拡張機能、デスクトップアプリ、GitHub Actions、Agent SDK、Claude Tag やウェブなどのクラウドサーフェスです。

### VS Code 拡張機能

[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)のゲートウェイ変数を設定するには、**Preferences: Open User Settings (JSON)** コマンドを実行し、`claudeCode.environmentVariables` 設定に追加します：

```json theme={null}
{
  "claudeCode.environmentVariables": [
    { "name": "ANTHROPIC_BASE_URL", "value": "https://llm-gateway.example.com" },
    { "name": "ANTHROPIC_AUTH_TOKEN", "value": "sk-gateway-key" }
  ]
}
```

### デスクトップアプリ

デスクトップアプリは、[サードパーティ推論設定](https://claude.com/docs/third-party/claude-desktop/gateway)からゲートウェイルーティングを読み取ります。その設定は組織から、またはアプリ自体のフォームから来ることができます：

* **管理者によって配布される**：組織が[設定を配布](https://code.claude.com/docs/ja/llm-gateway-rollout.md#distribute-through-managed-settings)している場合、**Configure Third-Party Inference** フォームは読み取り専用です
* **ローカルで設定される**：管理者配布設定がないデバイスの場合、**Help > Troubleshooting > Enable Developer Mode** を開きます。これによりアプリが **Developer** メニュー付きで再起動します。その後、**Developer > Configure Third-Party Inference** を開き、ゲートウェイのベース URL を入力します

ゲートウェイ設定がアクティブな場合、環境セレクターは Anthropic ホスト型クラウド環境を提供せず、[Remote Control](https://code.claude.com/docs/ja/remote-control.md) は利用できません。

ゲートウェイ設定での SSH セッションには、Claude Desktop v1.40609.0 以降が必要です。接続する前に、許可リストとゲートウェイのアドレスを確認してください：

* **許可されたホスト**：SSH セッションはデフォルトでオフです。オンにするには、ユーザーまたは管理者がサードパーティ推論設定の [`sshHostAllowlist`](https://claude.com/docs/third-party/claude-desktop/configuration#sshhostallowlist) キーに許可するホストを列挙します
* **ゲートウェイのアドレス**：リモートマシンはゲートウェイに直接接続するため、自分のコンピューター上の `localhost` にあるゲートウェイは SSH セッションでは機能しません

[3P 環境の Claude Desktop における SSH リモートセッション](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions)を参照してください。また、リモートホストで CLI を実行し、そこで [`ANTHROPIC_BASE_URL` とゲートウェイ認証情報](#set-the-base-url-and-credential)を設定することもできます。

デスクトップアプリが `Gateway was unreachable` を表示する場合、アプリは起動時に設定されたベース URL に到達できませんでした。URL とネットワークパスを上記の [curl テスト](#verify-the-connection)で確認してください。

### GitHub Actions

[Claude Code GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) は環境変数から `ANTHROPIC_BASE_URL`、`ANTHROPIC_API_KEY`、`ANTHROPIC_CUSTOM_HEADERS` を読み取ります。アクションをゲートウェイ経由でルーティングするには、アクションのステップの `env` ブロックでベース URL と認証情報を設定します。

アクションのステップから `anthropic_api_key` 入力を削除してください。この入力は `ANTHROPIC_API_KEY` 変数を上書きするためです。その結果ステップに入力が残らない場合は、`with` キーも削除してください。

`x-api-key` ゲートウェイの場合、ベース URL とゲートウェイキーを設定します：

```yaml theme={null}
steps:
  - uses: anthropics/claude-code-action@v1
    env:
      ANTHROPIC_BASE_URL: https://llm-gateway.example.com
      ANTHROPIC_API_KEY: ${{ secrets.GATEWAY_API_KEY }}
```

bearer token ゲートウェイの場合、`ANTHROPIC_API_KEY` 変数と `ANTHROPIC_AUTH_TOKEN` 変数の両方にゲートウェイキーを設定します：

```yaml theme={null}
steps:
  - uses: anthropics/claude-code-action@v1
    env:
      ANTHROPIC_BASE_URL: https://llm-gateway.example.com
      ANTHROPIC_API_KEY: ${{ secrets.GATEWAY_API_KEY }}
      ANTHROPIC_AUTH_TOKEN: ${{ secrets.GATEWAY_API_KEY }}
```

bearer token ゲートウェイでは、Claude Code は `ANTHROPIC_AUTH_TOKEN` の値を `Authorization` ヘッダーで送信します。`ANTHROPIC_API_KEY` 変数は、アクションが Claude Code を起動する前に実行する認証情報チェックを通過するために残しておいてください。

アクションの他の認証オプション（`CLAUDE_CODE_OAUTH_TOKEN` やワークロード ID フェデレーションを含む）については、[Claude Code GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) とアクションの [README](https://github.com/anthropics/claude-code-action#readme) を参照してください。

### Agent SDK

[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) にはゲートウェイ固有のオプションはありません。生成する Claude Code プロセスに環境変数を渡します。各 SDK は生成されたプロセスの環境を設定する `env` オプションを受け入れ、TypeScript と Python SDK はそれを異なる方法で処理します：

* TypeScript：生成されたプロセスはデフォルトで親環境を継承しますが、`options.env` を設定すると環境全体が置き換わります。ゲートウェイ変数を保つために `process.env` をそこに広げます。
* Python：`ClaudeAgentOptions(env=...)` は継承された環境の上にマージされるため、親プロセスで設定されたゲートウェイ変数は広げずに通ります。

```ts TypeScript theme={null}
const result = query({
  prompt: "...",
  options: {
    env: {
      ...process.env,
      ANTHROPIC_BASE_URL: "https://llm-gateway.example.com",
      ANTHROPIC_AUTH_TOKEN: process.env.GATEWAY_KEY,
    },
  },
})
```

```python Python theme={null}
options = ClaudeAgentOptions(
    env={
        "ANTHROPIC_BASE_URL": "https://llm-gateway.example.com",
        "ANTHROPIC_AUTH_TOKEN": os.environ["GATEWAY_KEY"],
    }
)
```

### クラウドセッション、Claude Tag、Remote Control

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)と [Claude Tag](https://claude.com/docs/claude-tag/overview) は、ゲートウェイのデプロイには含まれません。トラフィックがゲートウェイに留まる必要がある場合は、これらのサーフェスをオフにしてください。

[Remote Control](https://code.claude.com/docs/ja/remote-control.md) と[音声ディクテーション](https://code.claude.com/docs/ja/voice-dictation.md)は両方とも claude.ai ID に依存します。Remote Control はライブセッションをアカウントとペアリングし、音声ディクテーションは claude.ai トランスクリプションエンドポイントに到達します。`ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、または `apiKeyHelper` がアクティブな間は利用できません。Remote Control は `ANTHROPIC_BASE_URL` が Anthropic 以外のホストを指している場合も無効になるため、claude.ai でサインインするだけでは十分ではありません。

どちらかの機能を復元するには、claude.ai でログインし、その機能がチェックするゲートウェイ変数を設定解除してください。`claude doctor` の Remote Control セクションは、現在 Remote Control をブロックしているものを示します。

* 音声ディクテーション：ゲートウェイ認証情報を設定解除する
* Remote Control：ゲートウェイ認証情報と `ANTHROPIC_BASE_URL` を設定解除する

[会社アカウントでのサインイン](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)を使用している場合、どちらの機能も引き続き利用できません。

## 追加設定

これらの設定は、ベース URL と認証情報を超えたケースに対応します。管理者の指示、ネットワークの出力ルール、または[トラブルシューティング表](#troubleshoot-gateway-errors)で必要とされる場合にのみ設定してください。

### 追加ヘッダーを送信する

一部のゲートウェイは、認証情報に加えて、テナント識別子やルーティングキーなどのカスタムヘッダーを使用してリクエストをルーティングまたはタグ付けします。これを送信するには、[`ANTHROPIC_CUSTOM_HEADERS`](https://code.claude.com/docs/ja/env-vars)を 1 行に 1 つの`Name: Value`ペアで設定します。以下の例は、`X-Org-Route`という名前のルーティングヘッダーを追加します。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> export ANTHROPIC_CUSTOM_HEADERS="X-Org-Route: prod"
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $env:ANTHROPIC_CUSTOM_HEADERS = "X-Org-Route: prod"
> ```

設定ファイルの`env`ブロックで`ANTHROPIC_CUSTOM_HEADERS`を設定することもできます。JSON 文字列は複数行にまたがることができないため、ペア間で`\n`を使用します。

```json theme={null}
{
  "env": {
    "ANTHROPIC_CUSTOM_HEADERS": "X-Org-Route: prod\nX-Tenant: example"
  }
}
```

これらのようなルーティングおよびテナントヘッダー名は、[承認が必要なヘッダー](https://code.claude.com/docs/ja/server-managed-settings.md#environment-variables-and-the-approval-dialog)としてカウントされます。ヘッダーがプロジェクト設定ファイルから取得される場合、Claude Code は[`env`値を適用する場合のルール](https://code.claude.com/docs/ja/settings-reference#when-claude-code-applies-env-values)に従ってそれらを適用します。

追加ヘッダーで短期間有効なトークンを送信するには、[`customHeadersHelper`](https://code.claude.com/docs/ja/settings-reference#customheadershelper)設定キーに、ヘッダーを JSON として出力するコマンドを設定します。`Authorization`または`x-api-key`に含める認証情報には、[`apiKeyHelper`](#rotate-credentials-with-apikeyhelper)キーを使用します。

### ゲートウェイモデルをモデルピッカーに追加する

モデルディスカバリーが有効な場合、Claude Code はスタートアップ時にゲートウェイにモデルリストをクエリし、それらの名前を組み込みエントリと共に`/model`ピッカーに追加します。あなたまたは管理者が[`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker)ラインアップで`replaceBuiltInOptions`を設定した場合、Claude Code は検出された名前も非表示にします。セッションが既に使用しているモデルの行は保持されます。

ゲートウェイが Claude Code の組み込みリストにないモデル名を提供し、ピッカーから選択したい場合は、これを有効にします。組み込みモデルが使用するものである場合、ディスカバリーは不要です。管理者がマネージド設定を通じて既に有効にしている可能性もあります。

有効にするには、シェルまたは`~/.claude/settings.json`の`env`ブロックで`CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`を設定します。

検出されたモデルは追加の`/model`エントリとして表示されます。各エントリは、ゲートウェイが提供するモデルの説明、またはゲートウェイが提供しない場合は`From gateway`を表示します。

ディスカバリーが実行されたことを確認するには、`claude --debug`を開始し、`~/.claude/debug/<session-id>.txt`のデバッグログで`[gatewayDiscovery]`行を探します。ディスカバリーが初めて成功すると、Claude Code はキャッシュしたモデル数をログに記録し、ゲートウェイのリストが変更された場合にのみ再度ログに記録します。`404`、タイムアウト、またはリダイレクトもそこに表示されます。ディスカバリーが実行される場合、フィルタリング内容、およびゲートウェイが提供する応答形式については、[モデルディスカバリーリファレンス](https://code.claude.com/docs/ja/llm-gateway-protocol.md#model-discovery)を参照してください。

### apiKeyHelper で認証情報をローテーションする

`apiKeyHelper`は、静的環境変数から読み取る代わりに、ゲートウェイ認証情報を取得するために Claude Code が実行するコマンドです。

認証情報がスケジュールに従って期限切れになる場合、ボールトまたは SSO コマンドから取得される場合、または管理者が設定を指示した場合は、ヘルパーを使用します。認証情報が一度設定する固定文字列である場合、[認証情報変数](#set-the-credential-variable)で十分であり、このセクションをスキップできます。

ヘルパーは、現在の認証情報を stdout に出力する任意のシェルコマンドです。Claude Code はシステムシェルを通じて実行するため、Windows では実行可能ファイルまたは PowerShell 呼び出しを指定できます。コマンドが認証情報以外に何も出力しないようにします。Claude Code v2.1.227 以降では、キーと一緒に出力されるバナーまたはログ行により、[ヘルパーが失敗します](https://code.claude.com/docs/ja/errors.md#your-apikeyhelper-script-is-failing)。スクリプトを作成し、実行可能にして、[設定ファイル](https://code.claude.com/docs/ja/settings.md)の`apiKeyHelper`から参照します。

> [tab] Bash または Zsh
>
> 例えば、ボールトから読み取るスクリプト：
>
> ```bash theme={null}
> #!/bin/bash
> vault kv get -field=api_key secret/llm-gateway/claude-code
> ```
>
> `~/.claude/settings.json`でそのパスを参照します：
>
> ```json theme={null}
> {
>   "apiKeyHelper": "~/bin/get-gateway-key.sh"
> }
> ```

> [tab] PowerShell
>
> 例えば、ボールトから読み取るスクリプト：
>
> ```powershell theme={null}
> vault kv get -field=api_key secret/llm-gateway/claude-code
> ```
>
> `%USERPROFILE%\.claude\settings.json`で PowerShell 呼び出しを参照し、JSON 文字列内のバックスラッシュをエスケープします：
>
> ```json theme={null}
> {
>   "apiKeyHelper": "powershell -NoProfile -File C:\\scripts\\get-gateway-key.ps1"
> }
> ```

Claude Code はデフォルトでヘルパーの出力を 5 分間キャッシュし、キャッシュの有効期限が経過した後にヘルパーを再実行します。有効期限を変更するには、ミリ秒単位で`CLAUDE_CODE_API_KEY_HELPER_TTL_MS`を設定します。例えば、15 分の場合は`CLAUDE_CODE_API_KEY_HELPER_TTL_MS=900000`です。

Claude Code がヘルパーを再実行する他のケースについては、[`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper)を参照してください。

ヘルパーの値は`Authorization`と`x-api-key`の両方のヘッダーで送信されるため、ゲートウェイがどちらのヘッダーを読み取るかに関わらず機能します。

### ゲートウェイパス外のトラフィックをオフにする

ゲートウェイはモデルリクエストを処理しますが、Claude Code はゲートウェイパス外の非必須バックグラウンドトラフィックも Anthropic および GitHub などのサードパーティサービスに送信します。バージョンチェック、テレメトリ、リリースノート、および同様のリクエストです。ゲートウェイへの出力のみを許可するネットワークでは、これらのリクエストが失敗し、出力監視に接続がブロックされたものとして表示される可能性があります。

そのトラフィックをオフにするには、ゲートウェイ変数と同じシェルエクスポートまたは設定ファイルの`env`ブロックで`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`を設定します。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"
> ```

変数を設定すると、以下の効果と制限があります。

* 自動更新が無効になるため、パッケージマネージャーやマネージド配布などの別の更新パスを計画してください。
* [fast mode](https://code.claude.com/docs/ja/fast-mode.md)の可用性チェックが抑制されます。Anthropic API で、その後`/fast`が fast mode を利用できないと報告する場合は、[プロキシや LLM ゲートウェイの背後で fast mode を使用する](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways)を参照して fast mode を復元してください。
* [ゲートウェイモデルディスカバリー](#add-gateway-models-to-the-model-picker)には影響しません。これはゲートウェイのみをクエリします。v2.1.257 より前では、変数はディスカバリーのリフレッシュも停止したため、ピッカーは以前キャッシュされたリストを保持していました。
* WebFetch ツールの[ドメイン安全チェック](https://code.claude.com/docs/ja/data-usage.md#webfetch-domain-safety-check)は影響を受けず、引き続き`api.anthropic.com`を呼び出します。ネットワークがそのホストをブロックする場合は、[設定](https://code.claude.com/docs/ja/settings.md)で`skipWebFetchPreflight: true`を使用して個別にオフにします。
* 各テレメトリストリームとそれを制御する変数については、[テレメトリサービス](https://code.claude.com/docs/ja/data-usage.md#telemetry-services)を参照してください。

### ゲートウェイを通じてクラウドプロバイダーにルーティングする

これらの設定は、`ANTHROPIC_BASE_URL`の代わりにプロバイダー固有のベース URL 変数を通じてゲートウェイを指すように Claude Code を設定します。Amazon Bedrock および Google Cloud の Agent Platform ゲートウェイはそれらのプロバイダーのネイティブリクエスト形式を受け入れます。Microsoft Foundry および Claude Platform on AWS ゲートウェイは Anthropic Messages 形式を受け入れます。Amazon Bedrock および Google Cloud の Agent Platform ルートでは、Claude Code はベータヘッダーとリクエストフィールドをそのプロバイダーが受け入れるセットに制限します。各ルートでゲートウェイが受け取るものについては、[ゲートウェイ互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md)を参照してください。

ゲートウェイチームが Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、または Claude Platform on AWS を具体的に指定した場合にのみ、1 つを使用します。上記の[検証リクエスト](#verify-the-connection)が JSON を返した場合、このセクションをスキップできます。

ゲートウェイチームが指定したプロバイダーのブロックを設定します。Amazon Bedrock、Google Cloud の Agent Platform、および Claude Platform on AWS ブロック内のスキップ認証変数は、ゲートウェイがそれらを保持しているため、Claude Code にクラウドプロバイダーの認証情報でリクエストに署名しないよう指示します。ゲートウェイが独自のトークンも必要とする場合、それを配置する場所はプロバイダーによって異なります。

* **Amazon Bedrock、Google Cloud の Agent Platform、または Claude Platform on AWS**：ブロックの後に`ANTHROPIC_AUTH_TOKEN`を追加します。Claude Code はそれを`Authorization: Bearer`ヘッダーとしてゲートウェイに送信します。異なるスキームまたはヘッダーの認証情報については、代わりに[`ANTHROPIC_CUSTOM_HEADERS`](#send-additional-headers)を使用します。スキップ認証変数を設定したままにしてください。これがないと、Claude Code は`ANTHROPIC_AUTH_TOKEN`、[`apiKeyHelper`](#rotate-credentials-with-apikeyhelper)、または`ANTHROPIC_CUSTOM_HEADERS`が追加する`Authorization`ヘッダーを削除します。
* **Microsoft Foundry**：[そのブロック](#microsoft-foundry)に示すように`ANTHROPIC_FOUNDRY_API_KEY`を使用します。

#### Amazon Bedrock

ゲートウェイが独自の認証情報を発行する場合、`AWS_BEARER_TOKEN_BEDROCK`を設定しないままにします。設定した場合、Claude Code は`CLAUDE_CODE_SKIP_BEDROCK_AUTH`が設定されていても、ゲートウェイトークンの代わりにその[Amazon Bedrock API キー](https://code.claude.com/docs/ja/amazon-bedrock.md#2-configure-aws-credentials)を`Authorization`ヘッダーとして送信します。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> export ANTHROPIC_BEDROCK_BASE_URL=https://llm-gateway.example.com/bedrock
> export CLAUDE_CODE_SKIP_BEDROCK_AUTH=1
> export CLAUDE_CODE_USE_BEDROCK=1
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $env:ANTHROPIC_BEDROCK_BASE_URL = "https://llm-gateway.example.com/bedrock"
> $env:CLAUDE_CODE_SKIP_BEDROCK_AUTH = "1"
> $env:CLAUDE_CODE_USE_BEDROCK = "1"
> ```

#### Google Cloud の Agent Platform

プロジェクト ID とリージョンを独自の値に置き換えます。Claude Code はゲートウェイに送信する各リクエストのパスに両方を含めます。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> export ANTHROPIC_VERTEX_BASE_URL=https://llm-gateway.example.com/vertex
> export ANTHROPIC_VERTEX_PROJECT_ID=your-gcp-project-id
> export CLAUDE_CODE_SKIP_VERTEX_AUTH=1
> export CLAUDE_CODE_USE_VERTEX=1
> export CLOUD_ML_REGION=us-east5
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $env:ANTHROPIC_VERTEX_BASE_URL = "https://llm-gateway.example.com/vertex"
> $env:ANTHROPIC_VERTEX_PROJECT_ID = "your-gcp-project-id"
> $env:CLAUDE_CODE_SKIP_VERTEX_AUTH = "1"
> $env:CLAUDE_CODE_USE_VERTEX = "1"
> $env:CLOUD_ML_REGION = "us-east5"
> ```

ブロックはルーティングと認証をカバーします。[Agent Platform セットアップ](https://code.claude.com/docs/ja/google-vertex-ai.md#4-configure-claude-code)からのリージョンオーバーライドとモデルピンはゲートウェイを通じても適用されます。

* **モデルごとのリージョン**：ゲートウェイが一部のモデルを`CLOUD_ML_REGION`以外のリージョンから提供する場合、各モデルに対して一致する`VERTEX_REGION_CLAUDE_*`変数を設定します。例えば`VERTEX_REGION_CLAUDE_4_6_SONNET=europe-west1`です。[環境変数リファレンス](https://code.claude.com/docs/ja/env-vars.md)に正確な名前が記載されています。
* **モデルバージョン**：[モデルバージョンをピン留めする](https://code.claude.com/docs/ja/google-vertex-ai.md#5-pin-model-versions)のように`ANTHROPIC_DEFAULT_OPUS_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL`、および`ANTHROPIC_DEFAULT_HAIKU_MODEL`をピン留めします。`ANTHROPIC_DEFAULT_HAIKU_MODEL`を設定すると、セッションタイトルなどのバックグラウンドタスクもそのモデルに移動し、そのセクションではそれ以外の場合にどのモデルが実行されるかを説明します。
* **モデル機能**：Claude Code バージョンが認識しないモデル ID をピン留めする場合、努力レベルや拡張思考などの機能は無効のままになる可能性があります。[`ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES`](https://code.claude.com/docs/ja/model-config#customize-pinned-model-display-and-capabilities)とその Sonnet および Haiku カウンターパートを使用して、モデルがサポートするものを宣言します。

#### Microsoft Foundry

ゲートウェイの認証情報を`ANTHROPIC_FOUNDRY_API_KEY`に入れます。これは`x-api-key`ヘッダーとしてゲートウェイに送信されます。ベアラートークンを期待するゲートウェイは、代わりに[`ANTHROPIC_FOUNDRY_AUTH_TOKEN`](https://code.claude.com/docs/ja/env-vars)を使用できます。Claude Code はその値を`Authorization: Bearer`ヘッダーとして送信し、両方が設定されている場合は`ANTHROPIC_FOUNDRY_API_KEY`よりも優先されます。Claude Code v2.1.203 以降が必要です。

独自の`Authorization`ヘッダーを挿入するゲートウェイの場合、`CLAUDE_CODE_SKIP_FOUNDRY_AUTH=1`を設定し、両方の認証情報変数を設定しないままにします。Claude Code はその後、Azure 認証情報なしでリクエストを送信し、例えば`ANTHROPIC_CUSTOM_HEADERS`を通じて提供する`Authorization`ヘッダーを保持します。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> export ANTHROPIC_FOUNDRY_BASE_URL=https://llm-gateway.example.com/foundry
> export ANTHROPIC_FOUNDRY_API_KEY=sk-gateway-key
> export CLAUDE_CODE_USE_FOUNDRY=1
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $env:ANTHROPIC_FOUNDRY_BASE_URL = "https://llm-gateway.example.com/foundry"
> $env:ANTHROPIC_FOUNDRY_API_KEY = "sk-gateway-key"
> $env:CLAUDE_CODE_USE_FOUNDRY = "1"
> ```

#### Claude Platform on AWS

ワークスペース ID については、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) を参照してください。

> [tab] Bash または Zsh
>
> ```bash theme={null}
> export ANTHROPIC_AWS_BASE_URL=https://llm-gateway.example.com/anthropic-aws
> export ANTHROPIC_AWS_WORKSPACE_ID=wrkspc_01ABCDEFGHIJKLMN
> export CLAUDE_CODE_SKIP_ANTHROPIC_AWS_AUTH=1
> export CLAUDE_CODE_USE_ANTHROPIC_AWS=1
> ```

> [tab] PowerShell
>
> ```powershell theme={null}
> $env:ANTHROPIC_AWS_BASE_URL = "https://llm-gateway.example.com/anthropic-aws"
> $env:ANTHROPIC_AWS_WORKSPACE_ID = "wrkspc_01ABCDEFGHIJKLMN"
> $env:CLAUDE_CODE_SKIP_ANTHROPIC_AWS_AUTH = "1"
> $env:CLAUDE_CODE_USE_ANTHROPIC_AWS = "1"
> ```

#### プロバイダーのルートを確認する

設定したブロックがあるシェルから`claude`を開始し、`/status`を実行します。Amazon Bedrock ブロックでは、**Status**タブに以下のような行が表示されます。

```text theme={null}
API provider: Amazon Bedrock
Bedrock base URL: https://llm-gateway.example.com/bedrock
AWS auth skipped
```

他のブロックは、例えば Google Cloud の Agent Platform の場合は`Vertex base URL`と`GCP auth skipped`など、プロバイダーの名前の下に同じ行を生成します。Microsoft Foundry ブロックは、`CLAUDE_CODE_SKIP_FOUNDRY_AUTH`を設定した場合にのみ認証スキップ行を表示します。企業プロキシを通じてルーティングする場合、`Proxy`行はプロキシ URL を表示します。ベース URL 行が見つからない場合、変数がセッションに到達しませんでした。

## ゲートウェイエラーのトラブルシューティング

ゲートウェイを通じて Claude Code を実行する場合の最も一般的なエラーで、ゲートウェイ側の原因と修正方法です：

| エラー | 原因 | 修正 |
| :- | :- | :- |
| 2 つの認証情報ソースを示す起動警告で、`auth may not work as expected` で終わります。古いバージョンは代わりに `Auth conflict: Both a token (SOURCE) and an API key (SOURCE) are set` を表示します。 | 2 つの認証情報ソースが設定されています | 使用したい認証情報について、警告に記載されている手順に従います |
| 無効または認識されないトークンを示す `401` エラー | 認証情報はゲートウェイが発行したものではないか、ゲートウェイが読まないヘッダーにあります | [認証情報テーブル](#set-the-credential-variable)で変数が認証情報の種類と一致することを確認し、ゲートウェイで失効した場合はキーを再生成します |
| `Your apiKeyHelper script is failing`、または非対話型モードで stderr に `apiKeyHelper failed:` | [`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) 設定のコマンドが使用可能なキーを生成しなかったため、リクエストはプレースホルダーキーを含みます | コマンドを直接実行して失敗の理由を確認し、期限切れセッションを報告する場合は認証情報プロバイダーで再認証します。[エラーリファレンス](https://code.claude.com/docs/ja/errors.md#your-apikeyhelper-script-is-failing)を参照してください |
| アドレスで何も応答しない場合は `Connection refused — a firewall or proxy may be blocking it (ConnectionRefused)`、またはホスト名が解決しない場合は `Can't reach the API server — check your internet or DNS (ENOTFOUND)`。多くの場合、Claude Code が[バックオフで再試行](https://code.claude.com/docs/ja/errors.md#automatic-retries)している間の静かな一時停止の後です。括弧内のコードは異なります。[Unable to connect to API](https://code.claude.com/docs/ja/errors.md#unable-to-connect-to-api) はコードのスペルと以前の表現をカバーしています | 基本 URL で何も応答しません。アドレスが間違っているか、VPN またはファイアウォールがゲートウェイへのパスをブロックしています | 上記の [curl テスト](#verify-the-connection)を実行します。これは同じ原因で直ちに失敗し、URL とネットワークパスをゲートウェイチームで確認します |
| `API returned an empty or malformed response (HTTP 200)` | ゲートウェイまたは中間プロキシが非 API レスポンス（多くの場合 HTML エラーまたはログインページ）を返しました | 上記の [curl リクエスト](#verify-the-connection)でテストします。Claude API レスポンス以外で応答するゲートウェイルートを修正します。[エラーリファレンス](https://code.claude.com/docs/ja/errors.md#api-returned-an-empty-or-malformed-response)はメッセージが報告する詳細を説明しています |
| `context_management`、`Extra inputs are not permitted`、または他の認識されないフィールドを示す `400` エラー | ゲートウェイは Anthropic 形式エンドポイントに Claude Code が送信するフィールドを拒否する上流にリクエストを転送します | `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定します。これはほとんどのプレリリースフィールドを抑制します。[機能パススルー](https://code.claude.com/docs/ja/llm-gateway-protocol.md#feature-pass-through)を参照してください。一部のベータはこのフラグでゲートされていません。それらについては、一致する `CLAUDE_CODE_USE_*` プロバイダー変数を設定して、Claude Code がそのプロバイダーが受け入れるもののみを送信するようにします。メッセージが示すフィールドに応じた手順については、[Extra inputs are not permitted](https://code.claude.com/docs/ja/errors.md#extra-inputs-are-not-permitted) を参照してください |
| `thinking` または `adaptive` を示す `400` エラー（`Input tag 'adaptive' found` など） | 上流モデルビルドは、Claude Code が Claude Opus 4.6、Claude Sonnet 4.6、Claude Haiku 5.5、Claude Fable 5 以降のモデルに要求する適応推論を受け入れません | ゲートウェイの上流をアップグレードします。Opus 4.6 と Sonnet 4.6 では、代わりに `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1` が機能します。[モデル設定](https://code.claude.com/docs/ja/model-config.md)機能変数は、`CLAUDE_CODE_USE_BEDROCK` や `CLAUDE_CODE_USE_VERTEX` などのプロバイダー設定にのみ適用され、`ANTHROPIC_BASE_URL` ゲートウェイの背後には適用されません |
| ゲートウェイ独自の言葉でコンテキストまたはトークン制限を述べる `400` エラー（`prompt token count of N exceeds the limit of M` など） | ゲートウェイはモデルのネイティブウィンドウより小さいコンテキストを強制し、上流エラーを書き直します。書き直されたエラーを Claude Code が[長すぎるエラー](https://code.claude.com/docs/ja/errors.md#prompt-is-too-long)として認識しない場合、自動的にコンパクト化して再試行することはありません。 | セッションを復旧するには、[`/rewind`](https://code.claude.com/docs/ja/checkpointing#rewind-and-summarize) を実行し、最初にエラーを返したプロンプトを選択して、会話を復元します。その後、入力をクリアして `/compact` を実行します。それも失敗する場合は、さらに巻き戻します。エラーを防ぐには、`CLAUDE_CODE_AUTO_COMPACT_WINDOW` をゲートウェイの制限に設定します。最小値は 100,000 トークンです。また、`CLAUDE_CODE_MAX_OUTPUT_TOKENS` をゲートウェイモデルの出力制限より下に設定します |
| Claude Code v2.1.265 から v2.1.267 で、ツールの入力スキーマまたはその `pattern` を拒否するゲートウェイ独自の言葉での `400` エラー | これらのバージョンでの段階的なロールアウトで、[Artifact ツール](https://code.claude.com/docs/ja/artifacts.md#availability)スキーマは `\p{...}` Unicode 文字クラスを持つ正規表現を含みます。Anthropic API はそれを受け入れますが、各ツールスキーマの `pattern` を独自の正規表現エンジンでチェックするゲートウェイまたは上流は、リクエスト全体を拒否します | v2.1.268 以降に更新します。これは正規表現を送信しません。影響を受けるバージョンでは、[アーティファクトをオフにします](https://code.claude.com/docs/ja/artifacts.md#disable-artifacts)。これはツールとそのスキーマをリクエストから削除します |
| `400` エラーがすべてのリクエストで、ゲートウェイ独自の言葉で認識されないツールタイプを拒否します。例えば `Input tag 'advisor_20260301'`。Claude Code v2.1.275 | そのバージョンでの段階的なロールアウトで、リクエストはアドバイザーがオフの場合でも[アドバイザーツール](https://code.claude.com/docs/ja/advisor.md)エントリを含みます。Anthropic API はそれを受け入れますが、ツールタイプを検証するゲートウェイまたは上流はリクエスト全体を拒否します。[リクエスト本体フィールドを変更せずに転送](https://code.claude.com/docs/ja/llm-gateway-protocol.md#forward-as-open-lists)するものはそれを影響を受けずに通します。エントリは会話コンテンツを含まない宣言です | v2.1.276 以降に更新します。これは `ANTHROPIC_BASE_URL` ゲートウェイの背後でエントリを送信しません。アドバイザーをオンにしない限り。v2.1.275 では、[`CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`](https://code.claude.com/docs/ja/env-vars)を設定します。これはリクエストからエントリを削除します |
| `/model` ピッカーから欠落しているモデル | ゲートウェイモデル名は Claude Code の組み込みリストにありません。または Claude Code は組み込みオプションを置き換える [`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker) ラインアップを表示しています | [ゲートウェイモデル検出](#add-gateway-models-to-the-model-picker)を有効にするか、[モデル設定](https://code.claude.com/docs/ja/model-config.md)変数で名前を追加します。Claude Code が置き換える `modelPicker` ラインアップを表示している場合は、ゲートウェイモデルをそれに追加するか、管理設定がそれを提供する場合は管理者に追加を依頼します |
| 推論リクエストが機能している間に `/fast` が `Fast mode unavailable due to network connectivity issues` を報告します | [fast mode](https://code.claude.com/docs/ja/fast-mode.md) の可用性チェックは `api.anthropic.com` に直接送られ、`ANTHROPIC_BASE_URL` に従いません。そのため、直接エグレスがブロックされているとチェックに失敗します | エグレスがブロックされている場合は `api.anthropic.com` を許可リストに登録するか、スキップ変数を設定します。[プロキシと LLM ゲートウェイの背後で fast mode を使用する](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways)を参照してください |
| `ANTHROPIC_API_KEY` のゲートウェイ発行キーで認証するセッションで、`/fast` が `Fast mode is currently unavailable` を報告します | `ANTHROPIC_BASE_URL` がゲートウェイを指していて、キーが Anthropic API キーの形式ではない間、Claude Code は [fast mode](https://code.claude.com/docs/ja/fast-mode.md) の可用性チェックを送信しません。以前に成功したチェックがキャッシュされていない場合、fast mode を利用不可として扱います | `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1` を設定します。[プロキシと LLM ゲートウェイの背後で fast mode を使用する](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways)を参照してください |
| `ANTHROPIC_AUTH_TOKEN` で認証されたセッションで `/fast` が `Fast mode has been disabled by your organization` を報告します。組織が fast mode を有効にしている場合でも | 可用性チェックには claude.ai ログインまたは API キーが必要です。ベアラートークンのみの場合、Claude Code は fast mode をチェックを送信せずに無効として扱います | `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK=1` を設定します。[プロキシと LLM ゲートウェイの背後で fast mode を使用する](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways)を参照してください |
| `ANTHROPIC_BASE_URL` を使用するセッションで、`/feedback` がローカルファイルを保存します | ゲートウェイの背後では、`ANTHROPIC_AUTH_TOKEN` および Anthropic API キーの形式ではないキーは Anthropic の認証情報ではありません。これがない場合、Claude Code はレポートを送信する代わりに、`~/.claude/feedback-bundles/` 配下のローカルアーカイブに書き込みます | ファイルを Anthropic のアカウント担当者に送信するか、サポートリクエストに添付します。[テレメトリサービス](https://code.claude.com/docs/ja/data-usage.md#telemetry-services)を参照してください |
| [curl テスト](#verify-the-connection)が成功しても、Claude Code はログインするよう求めます | CLI には独自の認証情報がありません。到達可能な基本 URL は認証情報ではなく、対話型セッションではプロジェクトの `.claude/settings.json` または `.claude/settings.local.json` の `env` ブロックは最初の実行ウィザードと[信頼プロンプト](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder)の後にのみ適用されます | `ANTHROPIC_AUTH_TOKEN` を Claude Code が最初の実行セットアップの前に読み取る場所に設定します。シェルエクスポート、`~/.claude/settings.json` の `env` ブロック、または管理設定 |
| `ANTHROPIC_API_KEY` が設定されていますが、プロンプトなしで無視されます | キーはインタラクティブセッションで 1 回の承認が必要で、以前に拒否されたキーは再度尋ねられずに無視されます | `/config` で `Use custom API key` オプションで有効にします |
| `This machine's managed settings require a first-party login`、または管理設定が `forceLoginMethod` を `"gateway"` に設定する場合は [`Administrator policy requires a Cloud gateway sign-in`](https://code.claude.com/docs/ja/errors#administrator-policy-requires-a-cloud-gateway-sign-in)、または `forceLoginGatewayUrl` も設定する場合 | 管理設定に `forceLoginMethod` または `forceLoginOrgUUID` が含まれています。これは `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、または `apiKeyHelper` と共存できません | 管理者は管理設定から `forceLoginMethod`、`forceLoginOrgUUID`、および `forceLoginGatewayUrl` を削除してゲートウェイ認証情報を使用するか、ゲートウェイ認証情報を削除して管理設定が必要とするサインインを使用する必要があります。2 つは組み合わせることはできません |
| `403` と HTML 本体（`403 Forbidden` など）。ゲートウェイ独自のログに受信したリクエストがない場合 | ゲートウェイの前の Web アプリケーションファイアウォールまたはリバースプロキシがゲートウェイに到達する前にリクエスト本体をブロックしました。Claude Code プロンプトには XML スタイルタグとソースコードが含まれており、クロスサイトスクリプティング本体ルールと一致するため、短い curl テストは成功しますが、実際のセッションは成功しません | ゲートウェイの `/v1/messages` パスをリクエスト本体検査から除外します。AWS WAF ではこれは `CrossSiteScripting_Body` マネージドルールです。nginx と ModSecurity では、同等の OWASP CRS 本体ルールです |
| 証明書または TLS エラー（`SSL certificate verification failed` または `Self-signed certificate detected` など）。[curl テスト](#verify-the-connection)が成功する場合 | Claude Code のランタイムは `curl` が使用するのと同じ認証局を信頼していません。一般的に企業 TLS 検査プロキシの背後 | `NODE_EXTRA_CA_CERTS` を CA バンドルパスに設定します。[CA 証明書ストア](https://code.claude.com/docs/ja/network-config.md#ca-certificate-store)を参照してください |

ゲートウェイ設定を削除した後、Claude Code が繰り返しログインするよう求める場合、原因は通常、ゲートウェイではなく認証情報ストレージです。[認証エラー](https://code.claude.com/docs/ja/errors.md#authentication-errors)を参照してください。

## 関連リソース

* [LLM ゲートウェイの概要](https://code.claude.com/docs/ja/llm-gateway)：ゲートウェイとは何か、および claude.ai サブスクリプションとどのように相互作用するか
* [組織用の LLM ゲートウェイをロールアウトする](https://code.claude.com/docs/ja/llm-gateway-rollout.md)：ゲートウェイをデプロイして配布するための管理者向けチェックリスト
* [ゲートウェイ互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md)：Claude Code がゲートウェイに送信するもの。ゲートウェイが転送する必要があるヘッダーとフィールドを含む
* [設定](https://code.claude.com/docs/ja/settings.md)：設定ファイルが存在する場所と `env` ブロックがどのように読み取られるか
* [認証](https://code.claude.com/docs/ja/authentication.md)：認証情報変数、`apiKeyHelper`、OAuth ログインがどのように相互作用するか
