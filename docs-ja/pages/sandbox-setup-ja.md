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

# Bash サンドボックス化を設定する

> サンドボックスモードを選択して Bash サンドボックス化をオンにし、動作を確認したうえで、サンドボックス化されたコマンドがアクセスできるフォルダ、ホスト、認証情報を変更します。

[Bash サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)は、Claude のシェルコマンドが書き込める場所と、接続できる Web サイトやサーバーを制限します。このページでは、この機能をオンにする方法と、それらの制限を変更する方法を説明します。Bash サンドボックス化は[セキュリティ境界ではありません](https://code.claude.com/docs/ja/sandboxing.md)。

## 前提条件

Bash サンドボックス化に必要なパッケージは、オペレーティングシステムによって異なります。

> [tab] macOS
>
> macOS では、何もインストールせずに Bash サンドボックス化を実行できます。

> [tab] Linux と WSL2
>
> Linux のサンドボックスが使用する 2 つのプログラム、bubblewrap と socat をインストールします。Debian または Ubuntu では、次のコマンドで両方をインストールしてから、Claude Code を再起動します。
>
> ```bash theme={null}
> sudo apt-get install bubblewrap socat
> ```
>
> Ubuntu では、[AppArmor によって bubblewrap が起動できなくなる場合があります](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#apparmor-restriction-stops-bubblewrap)。

> [tab] Windows
>
> Windows で Bash サンドボックス化を使用するには、[WSL2](https://code.claude.com/docs/ja/setup.md#set-up-on-windows) で Claude Code を実行し、「Linux と WSL2」タブに記載されているものをインストールします。

## Bash サンドボックス化をオンにする

サンドボックス化をオンにするには、2 つのサンドボックスモードのいずれかを選択します。次に、[1 つのプロジェクト](#turn-on-for-one-project)または複数のプロジェクトにわたってサンドボックス化をオンにし、2 つのテストコマンドを実行します。

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を使用している場合は、サンドボックス化をオンにした後に Claude Code を再起動してください。再起動後、Claude は[コマンドが必要とする Web サイトやサーバーを列挙](https://code.claude.com/docs/ja/sandbox-reference.md#per-command-allowed-domains-in-auto-mode)できるようになります。

### サンドボックスモードを選択する

サンドボックスモードは、サンドボックス化されたコマンドの承認を Claude Code がどの程度の頻度で求めるかを決めます。どちらのサンドボックスモードでも、適用される制限は同じです。

次の表は、各サンドボックスモードの動作と、どのような場合に選択するかを示しています。

| モード（`/sandbox` での表示名） | 動作 | 選択する場面 |
| - | - | - |
| **Sandbox commands, with regular permissions** | Claude Code は、権限ルールと権限モードの指定どおりに承認を求めます。 | コマンドのレビューを続けたい場合。 |
| **Sandbox commands, with auto-allow** | Claude Code がサンドボックス化された Bash コマンドのほとんどを代わりに承認するため、プロンプトが少なくなります。 | プロンプトを減らしたい場合。 |

regular permissions が[デフォルト](https://code.claude.com/docs/ja/settings-reference.md#sandbox-autoallowbashifsandboxed)です。auto-allow でも、`Bash(git push *)` のような[確認ルール](https://code.claude.com/docs/ja/permissions.md)に一致するコマンドなど、[一部のコマンドでは引き続きプロンプトが表示される場合があります](https://code.claude.com/docs/ja/sandbox-reference.md#commands-auto-allow-can-still-ask-about)。

auto-allow はサンドボックスモードです。[auto モード](https://code.claude.com/docs/ja/permission-modes.md)は、[分類器](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)が Claude のアクションをレビューする権限モードです。Claude Code v2.1.345 以降では、auto モードにおいて auto-allow はコマンドを承認しません。それより前のバージョンでは、auto-allow が承認したコマンドはその分類器をスキップできます。auto モードですべてのコマンドでプロンプトが表示される場合は、[権限とサンドボックス化の相互作用](https://code.claude.com/docs/ja/permissions.md#how-permissions-interact-with-sandboxing)を参照してください。

> [!WARNING]
>
> auto-allow では、サンドボックス化されたコマンドが書き込めるフォルダ内で、Bash コマンドがプロンプトなしでファイルを変更または削除できます。コマンドがそこに書き込んだスクリプトは、後でサンドボックスの外で実行される可能性があります。たとえば、Claude がサンドボックスなしでの再実行を求めたり、ユーザー自身が実行したりする場合です。

### `/sandbox` で 1 つのプロジェクトのサンドボックス化をオンにする

`/sandbox` コマンドは、1 つのプロジェクトのサンドボックス化をオンにします。プロジェクトとは、Claude Code を起動したフォルダ、またはそのフォルダを含む git リポジトリのことです。Claude Code は、選択したサンドボックスモードをプロジェクトの `.claude/settings.local.json` ファイルに保存します。

**1. サンドボックスパネルを開く**

Claude Code で `/sandbox` と入力し、Enter を押します。

**2. サンドボックスモードを選択する**

**Mode** タブで下矢印キーを押してリストに移動します。矢印キーでサンドボックスモードまで移動し、Enter を押します。

チェックマークは、使用中のサンドボックスモードを示します。

![Mode、Overrides、Config の 3 つのタブがある Sandbox パネル。Mode タブには 3 つのオプションが表示されています：Sandbox commands, with auto-allow、カーソルが指している Sandbox commands, with regular permissions、チェックマークが付いている No sandbox。](https://mintcdn.com/claude-code/sOlfBQ4GetwJV4mg/images/sandbox-mode-tab-light.png?fit=max\&auto=format\&n=sOlfBQ4GetwJV4mg\&q=85\&s=9e66bdb7c00a71ae5b5d04e606b63136)

**3. 確認メッセージを読む**

Claude Code は `✓ Sandbox enabled with regular bash permissions` のような行を出力します。

![会話内の /sandbox コマンドと、それに続く行：Sandbox enabled with regular bash permissions。](https://mintcdn.com/claude-code/DEDiQLmRznKLGtmF/images/sandbox-enabled-light.png?fit=max\&auto=format\&n=DEDiQLmRznKLGtmF\&q=85\&s=ffdd9279ad6513890402006703058c42)

#### `/sandbox` に Dependencies タブしか表示されない場合

サンドボックスが必要とするプログラムが不足している場合、`/sandbox` パネルには **Dependencies** タブのみが表示されます。このタブには各プログラムが一覧表示され、不足しているものにマークが付きます。それらをインストールしてから、Claude Code を再起動してください。タブに Ubuntu の AppArmor の制限が報告されている場合は、[その制限を解決してください](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#apparmor-restriction-stops-bubblewrap)。

次の Linux の画像では、bubblewrap が不足しています。

![Dependencies タブのみがある Sandbox パネル。ripgrep は検出済み、bubblewrap は未インストールで apt install bubblewrap というヒント付き、socat と seccomp フィルターはインストール済みと表示されています。](https://mintcdn.com/claude-code/DEDiQLmRznKLGtmF/images/sandbox-dependencies-tab-light.png?fit=max\&auto=format\&n=DEDiQLmRznKLGtmF\&q=85\&s=a04c35d2f6a949b04e34afd0d32ed42e)

### 複数のプロジェクトにわたってサンドボックス化をオンにする

複数のプロジェクトにわたってサンドボックス化をオンにするには、`~/.claude/settings.json` に次の設定を追加します。

```json theme={null}
{
  "sandbox": {
    "enabled": true
  }
}
```

auto-allow を使用するには、`sandbox.enabled` と `sandbox.autoAllowBashIfSandboxed` の両方を `true` に設定します。Bash サンドボックス化リファレンスでは、[どの設定ファイルが適用されるか](https://code.claude.com/docs/ja/sandbox-reference.md#settings-files-for-sandbox-settings)を説明しています。

これらの編集を Claude に依頼することもできます。

### サンドボックス化が機能していることを確認する

サンドボックスがブロックする 2 つのコマンドを使うと、サンドボックス化が機能しているかどうかがわかります。この確認は Manual [権限モード](https://code.claude.com/docs/ja/permission-modes.md)で実行してください。他の権限モードでは、コマンドをサンドボックスの外で再実行するという Claude の要求が承認され、再実行が成功してしまう場合があります。

**1. Manual 権限モードで Claude Code を起動する**

サンドボックス化がオンになっているプロジェクトで Claude Code を起動し、Manual 権限モードに切り替えます。最初のテストコマンドはホームフォルダに書き込むため、ホームフォルダ以外のプロジェクトフォルダを選択してください。

**2. Claude に 2 つのコマンドの実行を依頼する**

次の 2 つのコマンドを実行するよう Claude に依頼し、確認された場合はそれぞれ承認します。

```bash theme={null}
touch ~/sandbox-probe
curl --noproxy '*' https://example.com
```

**3. サンドボックスなしでの再試行を拒否する**

Claude がいずれかのコマンドをサンドボックスなしで再実行するよう求めた場合は、**No** オプションを選択します。

**4. エラーを読む**

Claude はエラーテキストを受け取るため、各エラーの内容を Claude に尋ねてください。最初のコマンドは、Linux と WSL2 では `Read-only file system`、macOS では `Operation not permitted` で失敗します。2 番目のコマンドは `Could not resolve host` で失敗します。

ファイル `~/sandbox-probe` が作成された場合は削除してください。そのうえで `/sandbox` と入力し、サンドボックス化がオンになっていること、および[必要なプログラム](#dependencies-tab)がインストールされていることを確認します。

### サンドボックス化をオフにする

現在のプロジェクトのサンドボックス化をオフにするには、`/sandbox` を実行し、**Mode** タブで **No sandbox** オプションを選択します。

次の両方に当てはまる場合、**No sandbox** オプションが表示されないことがあります。

* 管理者が [`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/sandbox-admin-config#repository-settings-under-an-admin-required-sandbox) 設定をオンにしている
* ユーザー設定ファイル `~/.claude/settings.json` でサンドボックス化をオンにしている

このオプションを再び表示するには、ユーザー設定ファイルから `sandbox.enabled` キーを削除します。その場合、そのファイルに依存している他のプロジェクトでもサンドボックス化がオフになります。

## サンドボックス化されたコマンドがアクセスできる範囲を変更する

サンドボックス化されたコマンドは、実行するプログラムが、サンドボックスが[デフォルト](https://code.claude.com/docs/ja/sandbox-reference.md#filesystem-isolation)で許可している範囲外のフォルダやホストを必要とする場合に失敗することがあります。ホストとは、Web サイトまたはサーバーのことです。

### 別のフォルダへの書き込みを許可する

サンドボックス化されたコマンドが別のフォルダに書き込めるようにするには、`~/.claude/settings.json` の `sandbox.filesystem.allowWrite` 設定にそのフォルダを追加します。Claude Code を起動したフォルダの外にキャッシュやビルド出力を保存するプログラムは、最初にそこへ書き込む際に失敗することがあります。

> [!WARNING]
>
> 許可するフォルダは `$PATH` に含めず、`~/.bashrc` などのシェル起動ファイルからも離しておいてください。コマンドがそこにプログラムを書き込み、そのプログラムが後でサンドボックスの外で実行される可能性があります。

Linux と WSL2 では、各フォルダを追加する前に作成しておいてください。作成していないと、そこへの書き込みは `Read-only file system` で失敗します。次の `allowWrite` 設定は 2 つのフォルダを許可します。

```json theme={null}
{
  "sandbox": {
    "filesystem": {
      "allowWrite": ["~/.cache/my-tool", "/tmp/build"]
    }
  }
}
```

### Web サイトまたはサーバーを許可する

サンドボックス化されたコマンドが Web サイトまたはサーバーに接続できるようにするには、`example.com` などのホスト名を許可します。Manual 権限モードでは、許可していないホストに接続しようとするコマンドによって、**Network request outside of sandbox** プロンプトが表示されることがあります。**Yes** オプションを選ぶと、そのセッションの間はそのホストが許可されます。

> [!WARNING]
>
> コマンドは読み取ったあらゆる内容を許可したホストに送信できるため、`github.com` のような範囲の広いホストは避けてください。

事前にホストを許可するには、`~/.claude/settings.json` の `sandbox.network.allowedDomains` にそれらを列挙します。この例では、`example.com` はそのホストのみに一致し、`*.example.com` は `www.example.com` などのサブドメインに一致します。

```json theme={null}
{
  "sandbox": {
    "network": {
      "allowedDomains": ["example.com", "*.example.com"]
    }
  }
}
```

### 許可していないホストをブロックする

デフォルトでは、[許可していないホストについては権限モードが判断する](https://code.claude.com/docs/ja/sandbox-reference.md#hosts-outside-your-allowed-domains)ため、ホストを 1 つも許可していなくてもコマンドがネットワークにアクセスできる場合があります。それらのホストをプロンプトなしで拒否するには、`~/.claude/settings.json` で [`sandbox.network.strictAllowlist`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-strictallowlist) を `true` に設定します。

### 認証情報へのアクセスを拒否する

Claude Code v2.1.341 以降では、[一般的な認証情報の場所がデフォルトで非表示になります](https://code.claude.com/docs/ja/sandbox-reference.md#credentials-hidden-by-default)。サンドボックス化されたコマンドは、それ以外の認証情報ファイルを読み取ったり、環境変数としてエクスポートしたシークレットを参照したりできます。このアクセスを制限するには、`~/.claude/settings.json` の [`sandbox.credentials`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials) 設定で、各ファイル、フォルダ、変数を拒否します。

次の `sandbox.credentials` 設定は、2 つの認証情報の場所と 1 つの変数を拒否します。

```json theme={null}
{
  "sandbox": {
    "credentials": {
      "files": [
        {"path": "~/.npmrc", "mode": "deny"},
        {"path": "~/.kube", "mode": "deny"}
      ],
      "envVars": [{"name": "GITHUB_TOKEN", "mode": "deny"}]
    }
  }
}
```

Claude の Read ツールもブロックするには、[`Read` の拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)を追加します。

## サンドボックスの外で実行されるものを制御する

除外したコマンドなど、一部のコマンドはサンドボックスの外で、サンドボックスの制限を受けずに実行できます。

### プログラムをサンドボックスの外で実行する

サンドボックス内で失敗するプログラムを実行するには、`~/.claude/settings.json` の `sandbox.excludedCommands` にそのコマンドのパターンを追加します。まずは、プログラムが必要とする[フォルダ](#allow-writes-to-another-folder)や[ホスト](#network-isolation)を許可することを試してください。そうすればコマンドはサンドボックス化されたままになります。

> [!WARNING]
>
> 除外されたコマンドはサンドボックスの制限なしで実行され、権限ルールと権限モードに従って処理されるため、プロンプトがスキップされる場合があります。Claude が先にスクリプトや Docker Compose ファイルを編集し、それをサンドボックスなしで実行する可能性もあります。各パターンは、プログラムが許す限り狭く保ってください。

次の `excludedCommands` パターンは、`docker compose` コマンドをサンドボックスの外で実行します。パターンの末尾を ` *` にすると、引数の有無にかかわらずそのコマンドに一致します。

```json theme={null}
{
  "sandbox": {
    "excludedCommands": ["docker compose *"]
  }
}
```

`&&` で別のコマンドの後に連結されたものなど、一致するコマンドの一部の形式は[サンドボックス化されたままになる場合があります](https://code.claude.com/docs/ja/settings-reference.md#sandbox-excludedcommands)。Linux と WSL2 では、[`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/ja/env-vars#variables) 変数が `1` に設定されている間、Claude Code はこのリストを無視します。

### サンドボックスなしでの再試行をオフにする

デフォルトでは、コマンドが失敗した後などに、Claude がサンドボックスの外でのコマンドの再試行を求めることがあります。Manual 権限モードでは、プロンプトが表示されます。ターミナルでは、そのタイトルに **unsandboxed** という語が含まれます。一致する[許可ルール](https://code.claude.com/docs/ja/permissions.md)、auto モードの分類器、または `bypassPermissions` モードによって、プロンプトなしで要求が承認される場合があります。

これらの再試行をサンドボックス内にとどめるには、`/sandbox` の **Overrides** タブにある **Strict sandbox mode** オプションで strict サンドボックスモードをオンにします。[除外](#run-commands-outside-the-sandbox-with-excludedcommands)したコマンドや、[`!` の後](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)に入力したコマンドは、引き続きサンドボックスの外で実行できます。設定ファイルで strict サンドボックスモードを設定するには、`~/.claude/settings.json` で [`sandbox.allowUnsandboxedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowunsandboxedcommands) を `false` に設定します。

### 動作するサンドボックスを必須にする

デフォルトでは、bubblewrap がインストールされていない場合など、サンドボックス化が利用できないときは、Claude のコマンドはサンドボックスの外で実行されます。`/status` と入力すると、理由とともに **Sandbox not running** という行が表示されます。この行の表示には Claude Code v2.1.327 以降が必要です。

その場合に Claude Code が起動を拒否するようにするには、`~/.claude/settings.json` で [`sandbox.failIfUnavailable`](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable) を `true` に設定します。

## 関連リソース

以下のページでは、設定、問題の解決方法、チームでのセットアップについて説明しています。

* [Bash サンドボックス化リファレンス](https://code.claude.com/docs/ja/sandbox-reference.md)：デフォルトのファイルおよびネットワークアクセス、各権限モードの動作、サンドボックス設定の保存場所
* [Bash サンドボックス化のトラブルシューティング](https://code.claude.com/docs/ja/sandbox-troubleshooting.md)：特定のエラーメッセージに対する解決方法
* [組織で Bash サンドボックス化を必須にする](https://code.claude.com/docs/ja/sandbox-admin-config.md)：チーム向けの管理設定
