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

# 組織で Bash サンドボックス化を必須にする

> 管理設定で Bash サンドボックス化を必須にし、開発者が変更できる設定を制限して、ポリシーをテストします。

[管理設定](https://code.claude.com/docs/ja/managed-settings.md)を使用して、組織のコンピューターで [Bash サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)を必須にできます。Bash サンドボックス化では、Claude のシェルコマンドが書き込める場所と、到達できる Web サイトやサーバーをオペレーティングシステムが制限します。1 台のコンピューターについては、[Bash サンドボックス化を設定する](https://code.claude.com/docs/ja/sandbox-setup.md)を参照してください。

[サンプルポリシー](#enforce-sandboxing-with-managed-settings)のもとでは、ネイティブ Windows、および `bubblewrap` パッケージまたは `socat` パッケージがない Linux や WSL2 では、Claude Code は起動時に終了します。ポリシーをデプロイする前に[コンピューターを準備](#prepare-computers-for-sandboxing)してください。

## サンドボックス化に向けてコンピューターを準備する

Bash サンドボックス化は、macOS では何もインストールせずに動作します。Linux と WSL2 のコンピューターには 2 つのパッケージが必要で、Windows のコンピューターではロールアウト方法を選択する必要があります。

### Linux と WSL2 のコンピューターを準備する

Linux と WSL2 では、Bash サンドボックス化に必要な [`bubblewrap` パッケージと `socat` パッケージをインストール](https://code.claude.com/docs/ja/sandbox-setup#set-up-linux-and-wsl2)します。ポリシーで `sandbox.enabled` キーと [`sandbox.failIfUnavailable`](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable) キーを `true` に設定している場合、いずれかのパッケージがないコンピューターでは Claude Code は[起動時に終了](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#sandbox-required-but-unavailable)します。Ubuntu では、[bubblewrap 用の AppArmor プロファイル](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#apparmor-restriction-stops-bubblewrap)が必要かどうかを確認してください。

ポリシーを Windows にデプロイする場合は、WSL2 の Claude Code がそのポリシーを読み込むように、[`wslInheritsWindowsSettings`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings) キーを `true` に設定します。このキーは HKLM レジストリまたは Windows の管理設定ファイルで設定します。

### Windows コンピューターのロールアウト方法を選択する

Windows では、Bash サンドボックス化は WSL2 でのみ動作します。ポリシーで `sandbox.enabled` キーと `sandbox.failIfUnavailable` キーを `true` に設定している場合、ネイティブ Windows では Claude Code は起動時に終了します。ポリシーをデプロイする前に、次のいずれかの方法で Windows コンピューターに対処してください。

* **開発者を WSL2 に移行する**: 開発者に [WSL2 に Claude Code をインストール](https://code.claude.com/docs/ja/setup.md#install-in-wsl)してもらい、その後 [WSL2 環境を準備](#prepare-linux-and-windows-machines)してもらいます。[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)を使用している場合は、その設定がネイティブ Windows コンピューターにも届くため、この方法を選択してください。
* **Windows コンピューターを対象外にする**: MDM または `managed-settings.json` ファイルを通じて、macOS と Linux のコンピューターにのみポリシーを配布します

`failIfUnavailable` キーを `false` に変更するか削除した場合、ネイティブ Windows でも Claude Code は起動しますが、コマンドをサンドボックス化できません。

* **Bash ツール**: コマンドはサンドボックス化されずに実行されます
* **PowerShell ツール**: [`sandbox.allowUnsandboxedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowunsandboxedcommands) キーも `false` に設定している場合、一部の[除外コマンド](https://code.claude.com/docs/ja/sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands)を除き、コマンドは実行されません。[Git for Windows](https://code.claude.com/docs/ja/setup.md#install-on-native-windows) がないほとんどのコンピューターでは、PowerShell が Claude の唯一のシェルです。

## Bash サンドボックス化ポリシーをデプロイする

Bash サンドボックス化を必須にするには、[ポリシーを管理設定として配布](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)します。まずは[プラットフォームごとに 1 台のテスト用コンピューター](#test-your-policy-on-one-machine-per-platform)から始めてください。

> [!WARNING]
>
> 一部のツールとコマンドはポリシーのもとでも[サンドボックス化されずに実行](#plan-for-what-runs-outside-the-sandbox)され、開発者は [`excludedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-excludedcommands) キーでさらにコマンドを除外できます。Bash サンドボックス化は[セキュリティ境界ではありません](https://code.claude.com/docs/ja/sandboxing.md)。

このサンプルポリシーは、Bash サンドボックス化を必須にし、許可するホストの管理リストを設定し、2 つの認証情報パスと 1 つの環境変数を拒否します。ホストと認証情報のエントリは、自組織のものに置き換えてください。

```json managed-settings.json theme={null}
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "autoAllowBashIfSandboxed": false,
    "enableWeakerNestedSandbox": false,
    "enableWeakerNetworkIsolation": false,
    "allowAppleEvents": false,
    "allowNestedUserNamespaces": false,
    "allowNewRepositories": false,
    "filesystem": { "disabled": false },
    "network": {
      "allowManagedDomainsOnly": true,
      "allowedDomains": ["git.example.com", "packages.example.com"],
      "allowAllUnixSockets": false,
      "allowLocalBinding": false
    },
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "deny" },
        { "path": "~/.ssh", "mode": "deny" }
      ],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  }
}
```

次の表は、デプロイ後にサンプルポリシーの各キーが何をするかを示しています。

| キー | 結果 |
| - | - |
| [`enabled`](https://code.claude.com/docs/ja/settings-reference#sandbox-enabled) | Claude Code は Bash サンドボックス化をオンにし、開発者が設定した値よりも管理設定の値を優先して使用します |
| `failIfUnavailable` | パッケージがないなど、サンドボックス化が起動時のチェックに失敗すると Claude Code は終了し、セッションの途中でサンドボックス化が失敗した場合は[サンドボックス化されたコマンドを拒否](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#commands-refused-with-sandbox-is-required)します。途中で失敗した後も、除外コマンドと、開発者が [`!` の後に](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)入力したコマンドは実行できます。 |
| [`allowUnsandboxedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowunsandboxedcommands) | Claude Code は、Claude からの[コマンドをサンドボックス化せずに実行する](https://code.claude.com/docs/ja/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)要求を無視します |
| [`autoAllowBashIfSandboxed`](https://code.claude.com/docs/ja/settings-reference#sandbox-autoallowbashifsandboxed) | サンドボックス化されたコマンドは権限ルールと権限モードに従います。このキーを `true` に設定すると[自動許可](https://code.claude.com/docs/ja/sandbox-setup.md#auto-allow-mode)がオンになり、サンドボックス化されたほとんどの Bash コマンドがプロンプトなしで承認されます。 |
| [`network.allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly)、[`network.allowedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains) | [サンドボックスネットワークプロキシ](https://code.claude.com/docs/ja/sandbox-reference.md#sandbox-network-proxy)は、[auto モードで Claude がコマンドに指定したホスト](https://code.claude.com/docs/ja/sandbox-reference.md#per-command-allowed-domains-in-auto-mode)を含め、管理設定で許可していないホストを拒否します |
| [`credentials`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials) | サンドボックスは一覧にあるパスの読み取りをブロックし、Claude Code はサンドボックス化されたコマンドを起動する環境から一覧にある変数を削除します。`~/.ssh` を拒否すると、サンドボックス化されたコマンドで [SSH 経由の git が失敗する](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#git-over-ssh-fails)ことがあります。 |
| `false` に設定されたその他のキー | [サンドボックス化を緩める設定](#keep-developers-from-widening-the-policy)はオフのままになります |

サンプルから `failIfUnavailable` キーを削除すると、サンドボックス化が起動時のチェックに失敗したときに、Claude Code は Bash コマンドをサンドボックス化せずに実行します。

サンドボックス化されたコマンドは許可された任意のホストにデータを送信できるため、`allowedDomains` リストは開発者が必要とするホストに限定してください。サンドボックスネットワークプロキシはホスト名でフィルタリングするため、[ドメインフロンティング](https://code.claude.com/docs/ja/agent-sdk/secure-deployment.md#sandbox-runtime)の余地が残る可能性があります。

### デスクトップアプリで iOS Simulator ツールをオンのままにする

[サンプルポリシー](#enforce-sandboxing-with-managed-settings)は、[デプロイ先](https://code.claude.com/docs/ja/desktop-ios-simulator.md#keep-simulator-tools-on-with-a-required-sandbox)によっては、Claude Desktop v5.1231.0 以降で Claude の iOS Simulator ツールもオフにすることがあります。開発者がこれらのツールを必要とする場合は、[`allowMobileSimulatorToolsOutsideSandbox`](https://code.claude.com/docs/ja/desktop-ios-simulator#keep-simulator-tools-on-with-a-required-sandbox) を `true` に設定してください。Claude がこれらのツールで開始するビルドとアプリは、サンドボックスの外で実行されます。

### サンドボックス化されたトラフィックを企業プロキシ経由で送信する

ネットワークで企業プロキシを使用している場合は、`HTTPS_PROXY` または `HTTP_PROXY` [環境変数](https://code.claude.com/docs/ja/network-config.md#proxy-configuration)に `http://` または `https://` の URL を設定します。すると[サンドボックスネットワークプロキシ](https://code.claude.com/docs/ja/sandbox-reference.md#sandbox-network-proxy)が各ホストを許可ドメインと拒否ドメインに照らしてチェックし、許可されたトラフィックを企業プロキシ経由で転送します。

### プラットフォームごとに 1 台のコンピューターでサンドボックス化ポリシーをテストする

macOS のキーチェーンに書き込むプログラムを含め、チームが使用するプログラムでポリシーをテストしてください。

**1. ポリシーが読み込まれたことを確認する**

Claude Code のプロンプトで `/status` を実行します。`Setting sources` 行に [`Enterprise managed settings`](https://code.claude.com/docs/ja/managed-settings#read-the-source-in-/status) が表示されます。

**2. プロジェクト外への書き込みが失敗することを確認する**

ターミナルでホームフォルダー以外のプロジェクトフォルダーを開き、`claude --permission-mode manual` を実行します。Claude に `touch ~/sandbox-probe` を実行するよう依頼し、コマンドを承認します。コマンドは、Linux と WSL2 では `Read-only file system`、macOS では `Operation not permitted` で[失敗します](https://code.claude.com/docs/ja/sandbox-setup.md#confirm-commands-run-inside-the-sandbox)。

チームが使用するプログラムがポリシーのもとで失敗した場合は、[Bash サンドボックス化のトラブルシューティング](https://code.claude.com/docs/ja/sandbox-troubleshooting.md)でそのエラーに対応する設定を見つけてください。その後、その設定を管理設定に追加します。

## 開発者とリポジトリが変更できる内容を制限する

開発者はユーザー設定で、リポジトリは `.claude` 設定ファイルで Bash サンドボックス化を緩めることができます。以下のセクションでは、どの設定をロックできるかを説明します。

### 開発者が変更できるサンドボックス設定を制限する

開発者は `~/.claude/settings.json` で、または `--settings` フラグを使用して Bash サンドボックス化を緩めることができます。

次の表は、開発者による変更に対してロックできる設定の一覧です。キーは `sandbox` オブジェクト内のパスで示しています。

| 設定 | 管理設定でのロック方法 |
| - | - |
| `network.allowedDomains`、`WebFetch(domain:...)` 許可ルール、[`network.httpProxyPort`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-httpproxyport)、[`network.socksProxyPort`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-socksproxyport) | `network.allowManagedDomainsOnly` を `true` に設定します。そうしないと、開発者が独自のプロキシポート経由で送信したトラフィックは、管理設定の許可ドメインと拒否ドメインを迂回します。 |
| [`filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) | [`filesystem.allowManagedReadPathsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly) を `true` に設定します |
| [`credentials.preset`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-preset) | キーを `"standard"` に設定します。Claude Code v2.1.341 以降が必要です。開発者は、`filesystem.allowRead` エントリなどを使用して、[デフォルトで隠される](https://code.claude.com/docs/ja/sandbox-reference.md#credentials-hidden-by-default)場所を引き続き開くことができます。[一部の Claude Desktop セッション](https://code.claude.com/docs/ja/sandbox-reference.md#hidden-credentials-in-claude-desktop)はこのキーを無視するため、そこで隠したい場所については管理設定の `deny` エントリを追加してください。 |
| [`filesystem.disabled`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-disabled)、[`enableWeakerNestedSandbox`](https://code.claude.com/docs/ja/settings-reference#sandbox-enableweakernestedsandbox)、[`enableWeakerNetworkIsolation`](https://code.claude.com/docs/ja/settings-reference#sandbox-enableweakernetworkisolation)、[`allowAppleEvents`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowappleevents)、[`allowNestedUserNamespaces`](https://code.claude.com/docs/ja/settings-reference#sandbox-allownestedusernamespaces)、[`allowNewRepositories`](https://code.claude.com/docs/ja/settings-reference#sandbox-allownewrepositories)、[`network.allowAllUnixSockets`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowallunixsockets)、[`network.allowLocalBinding`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowlocalbinding) | 各キーを `false` に設定します |

開発者は、管理設定のエントリに加えて、次のキーにエントリを追加できます。

* `excludedCommands`
* [`filesystem.allowWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowwrite)
* [`filesystem.ask`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-ask)
* [`network.allowUnixSockets`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowunixsockets)
* [`network.allowMachLookup`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmachlookup)
* [`ignoreViolations`](https://code.claude.com/docs/ja/settings-reference#sandbox-ignoreviolations)

開発者は、[`Edit` 許可ルール](https://code.claude.com/docs/ja/sandbox-reference#permission-rules)、`permissions.additionalDirectories` 設定、`--add-dir` フラグを使用して、サンドボックス化されたコマンドが書き込めるパスを追加することもできます。

### リポジトリが Bash サンドボックス化を緩める方法を制限する

リポジトリの `.claude/settings.json` ファイルと `.claude/settings.local.json` ファイルには、Bash サンドボックス化を緩めるエントリを含めることができます。Claude Code にこれらのエントリの一部を無視させることができます。Claude Code v2.1.285 以降が必要です。

管理設定で `sandbox.enabled` キーを `true` に設定し、次のいずれかの変更を行います。

* `sandbox.network.allowManagedDomainsOnly` キーを `true` に設定する
* `sandbox.allowUnsandboxedCommands` キーを `false` に設定する。管理設定で `true` に設定されている場合を除き、`--settings` フラグで `allowUnsandboxedCommands` を `false` に設定することもできます。

[サンプルポリシー](#enforce-sandboxing-with-managed-settings)では両方の変更を行っています。

いずれかの変更を行うと、Claude Code はサンドボックス化されたコマンドについて、次のリポジトリのエントリを無視します。

| リポジトリの設定 | Claude Code が無視するエントリ |
| - | - |
| `excludedCommands`、`ignoreViolations`、`allowedDomains`、`allowUnixSockets`、`allowMachLookup` | リストのエントリ |
| `httpProxyPort`、`socksProxyPort` | ポートの値 |
| `allowWrite`、`Edit` 許可ルール、`additionalDirectories` | 書き込みパス |
| `WebFetch` 許可ルール | ホスト |
| `enableWeakerNestedSandbox`、`enableWeakerNetworkIsolation`、`allowAllUnixSockets`、`allowLocalBinding` | `true` の値 |
| `enabled`、`failIfUnavailable` | ユーザー設定でそのキーが `true` の場合の `false` の値 |
| `allowRead` | ネットワークパス、末尾の `/**` 以外のワイルドカードを含むパス、および管理設定、`--settings`、ユーザー設定で拒否されたパスと同じかその配下にあるパス |

リポジトリがこれらのエントリのいずれかを必要とする場合は、そのエントリを管理設定に移動してください。Claude Code がリポジトリのエントリを無視しても、開発者には通知が表示されない場合があります。

Claude Code は、リポジトリの拒否エントリと `autoAllowBashIfSandboxed` の値は引き続き適用します。自動許可を制御するには、ポリシーで `autoAllowBashIfSandboxed` キーを設定してください。

## サンドボックス化されずに実行されるツールとコマンドに備える

一部のツールとプログラムは、サンドボックス化ポリシーのファイル、ホスト、認証情報の制限の外で実行されます。次のリストは、それぞれに対する個別の制御方法を示しています。

* **Claude のファイルツールと Web ツール**: [`Read` 拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)などの[権限ルール](https://code.claude.com/docs/ja/permissions.md#tool-specific-permission-rules)を追加します
* **コマンドフック**: [`allowManagedHooksOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedhooksonly) キーを参照してください
* **ローカル MCP サーバー**: [マネージド MCP](https://code.claude.com/docs/ja/managed-mcp.md) を参照してください
* **その他のプロセス**: [サンドボックス化されずに実行されるツールとコマンド](https://code.claude.com/docs/ja/sandbox-reference.md#what-runs-outside-the-sandbox)を参照してください

一部のシェルコマンドとセッションも、ポリシーの制限の外で実行される場合があります。

* **除外コマンド**: 管理者または[開発者](#keep-developers-from-widening-the-policy)による `excludedCommands` エントリに一致するコマンドは、サンドボックス化されずに実行でき、開発者と同じファイル、認証情報、ホストに到達できます
* **入力されたコマンド**: 開発者が [`!` の後に](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)入力したコマンドは、ほとんどのセッションでサンドボックス化されずに実行されます
* **Anthropic がホストするセッション**: Anthropic がホストする環境のセッションは、サンドボックス化の依存関係がない状態で[起動できる](https://code.claude.com/docs/ja/settings-reference.md#sandbox-failifunavailable)ことがあり、その場合は `sandbox` ルールなしで実行されます

## 次のステップ

以下のページでは、サンドボックス化のエラーの修正方法、サンドボックス化されたコマンドが到達できる範囲、各サンドボックス設定の機能について説明しています。

* [Bash サンドボックス化のエラーを修正する](https://code.claude.com/docs/ja/sandbox-troubleshooting.md)
* [サンドボックス化されたコマンドが到達できる範囲を確認する](https://code.claude.com/docs/ja/sandbox-reference.md)
* [サンドボックス設定を確認する](https://code.claude.com/docs/ja/settings-reference.md#sandbox-settings)
