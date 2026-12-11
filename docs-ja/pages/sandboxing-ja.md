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

# サンドボックス化された Bash ツールを設定する

> 組み込みのサンドボックスを使用して、Claude Code のシェルコマンドがアクセスできるファイルとネットワークホストを制限します。サンドボックスをオンにし、境界を設定し、それによって生じる問題を解決します。

Bash サンドボックスは、Claude がユーザーのマシン上で実行するシェルコマンドの周囲に、オペレーティングシステムが適用する境界です。これらのコマンドがアクセスできるファイルとネットワークドメインを設定すると、その制限は Bash、PowerShell、Monitor の各コマンドと、それらが起動するプロセスに適用されます。サンドボックス化されたコマンドも通常の権限フローを経由します。ただし、[自動許可モード](#sandbox-modes)を選択した場合は除きます。このモードでは、ユーザーに確認せずにコマンドを実行できます。

サンドボックスの対象はシェルコマンドのみです。Claude のファイルツール、MCP サーバー、コマンドフックは[サンドボックスの外で実行されます](#what-runs-outside-the-sandbox)。

サンドボックスは macOS、Linux、WSL2 で動作します。ネイティブ Windows では、Claude Code はコマンドをサンドボックス化せずに実行します。Windows マシンでサンドボックスを使用するには、WSL2 ディストリビューション内で Claude Code を実行してください。

> [!NOTE]
>
> このページでは、ユーザー自身のマシン上のシェルコマンドを囲むサンドボックスについて説明します。関連する内容は他のページで説明しています。
>
> * クラウドセッションがどのように分離されるかについては、[セキュリティと分離](https://code.claude.com/docs/ja/claude-code-on-the-web.md#security-and-isolation)を参照してください
> * dev container、カスタムコンテナ、仮想マシンなど、他の分離方法を比較するには、[サンドボックス環境](https://code.claude.com/docs/ja/sandbox-environments.md)を参照してください
> * Bash 以外のツールの権限プロンプトを減らすには、[権限モード](https://code.claude.com/docs/ja/permission-modes.md)を参照してください

## サンドボックスが制限する内容

サンドボックスがオンの間、Claude が実行するシェルコマンドはその境界内で起動し、それらのコマンドが起動するプロセスも同様に境界内で起動します。サンドボックスはデフォルトでオフです。オンにするには、[はじめに](#get-started)で示すようにセッションで `/sandbox` を実行するか、`~/.claude/settings.json` などの[設定ファイル](https://code.claude.com/docs/ja/settings.md)で [`sandbox.enabled`](https://code.claude.com/docs/ja/settings-reference#sandbox-enabled) を `true` に設定します。

次の表は、サンドボックス化されたコマンドがデフォルトでアクセスできる範囲と、各デフォルトを変更する設定を示しています。

| アクセス | デフォルト | 変更方法 |
| :- | :- | :- |
| 書き込み | 作業ディレクトリ、ユーザーごとの一時ディレクトリ、および[追加したディレクトリ](https://code.claude.com/docs/ja/permissions.md#additional-directories-grant-file-access-not-configuration)。[保護されたパス](#protected-paths)は書き込みが拒否されたままです | [`filesystem.allowWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowwrite)、[`filesystem.denyWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-denywrite) |
| 読み取り | `~/.ssh` や `~/.aws` などの[一般的な認証情報の保存場所](#credentials-hidden-by-default)を除く、マシンの大部分 | [`filesystem.denyRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-denyread)、[`filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread)、[`credentials`](#protect-credentials) |
| ネットワーク | 外部への直接のルートはありません。接続はマシン上のプロキシを経由し、プロキシが各ホストを許可ドメインと照合します。許可ドメインは最初は空です。[その他のホストの扱い](#hosts-outside-your-allowed-domains)は権限モードによって決まります | [`network.allowedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains)、[`network.deniedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-denieddomains) |
| 環境変数 | Claude Code から継承され、その環境内のシークレットも含まれます | [`credentials`](#protect-credentials)、[`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/ja/env-vars) |

Claude Code は、オープンソースの [`@anthropic-ai/sandbox-runtime`](https://github.com/anthropics/sandbox-runtime) パッケージを基にサンドボックスをビルドしています。

### サンドボックスの外で実行されるもの

サンドボックスはシェルコマンドをラップします。次のツールとプロセスはサンドボックスの外で実行されます。

* **組み込みのファイルツールと Web ツール**：Read、Edit、Write、WebFetch、WebSearch などのツールは、代わりに[権限ルール](https://code.claude.com/docs/ja/permissions.md)に従います。`denyRead` エントリは Read ツールを止めず、`allowedDomains` は WebFetch を制限しません
* **Claude Code が起動するその他のプロセス**：コマンド[フック](https://code.claude.com/docs/ja/hooks.md)、ローカルの [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)、[プラグインモニター](https://code.claude.com/docs/ja/plugins/components.md#monitors)、[LSP サーバー](https://code.claude.com/docs/ja/tools-reference.md#lsp-tool-behavior)、および[ステータスライン](https://code.claude.com/docs/ja/statusline.md)コマンドや `apiKeyHelper` などのヘルパーコマンドは、ユーザーの完全なアクセス権で実行されます
* **mod**：[mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) は Claude Code の内部で独自のコードを実行するため、そのファイルアクセス、ネットワークリクエスト、および [`$.process`](https://code.claude.com/docs/ja/plugins/mods/api#reach-files-processes-and-the-network) で起動したプログラムはサンドボックス化されません。[mod がアクセスできる範囲](https://code.claude.com/docs/ja/plugins/mods/overview.md#what-a-mod-can-reach)を参照してください

設定によっては、一部のシェルコマンドもサンドボックスの外で実行されます。

* **自分で入力したコマンド**：[`!` シェルモードのプロンプト](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)で入力したコマンドは、ほとんどのセッションでサンドボックス化されずに実行されます。入力したコマンドがサンドボックス内で実行されるセッションについては、[厳格サンドボックスモード](#turn-off-the-retry-with-strict-sandbox-mode)を参照してください
* **除外されたコマンド**：[`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) に一致するコマンドは、サンドボックス化されずに実行されます
* **サンドボックス外での再試行**：Claude は、通常はサンドボックス内でコマンドが失敗した後に、[そのコマンドをサンドボックス外で実行するよう求める](#the-unsandboxed-retry-escape-hatch)ことがあります

このセクションで挙げたツール、プロセス、コマンドを 1 つの境界の内側に置くには、Claude Code プロセス自体を[コンテナ、仮想マシン、またはサンドボックスランタイム](https://code.claude.com/docs/ja/sandbox-environments.md)内で実行します。

## はじめに

サンドボックスは Claude Code に組み込まれています。インストールが必要なものはプラットフォームによって異なります。

* **macOS**：サンドボックス化には組み込みの Seatbelt フレームワークが使われるため、そのまま手順に進めます
* **Linux と WSL2**：サンドボックスは `bubblewrap` と `socat` に依存しています。これらについては [Linux と WSL2 のセットアップ](#set-up-linux-and-wsl2)で説明しています。まだインストールしていなくても、`/sandbox` から始められます。そのパネルに不足しているものが表示されるためです

**1. /sandbox を実行する**

Claude Code のセッションを開始し、`/sandbox` コマンドを実行します。

```text theme={null}
/sandbox
```

これによりサンドボックスパネルが開きます。パネルには 3 つのタブがあり、Linux でオプションの seccomp フィルターが不足している場合はさらに Dependencies タブが表示されます。

* **Mode**：サンドボックス化されたコマンドの承認方法を選択します。次のステップで説明します
* **Overrides**：サンドボックス内で失敗したコマンドを、サンドボックス外での実行にフォールバックできるかどうかを選択します。これは [`allowUnsandboxedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowunsandboxedcommands) 設定です
* **Config**：解決済みのサンドボックス設定を表示します

パネルに Dependencies タブしか表示されない場合、サンドボックスはまだ起動できません。[Linux と WSL2 のセットアップ](#set-up-linux-and-wsl2)の説明に従ってタブに報告された問題を解決し、Claude Code を再起動してから、もう一度 `/sandbox` を実行してください。

**2. モードを選択する**

Mode タブで、auto-allow または regular permissions を選択します。auto-allow ではサンドボックス化されたコマンドがプロンプトなしで実行され、regular permissions ではコマンドがサンドボックス化されていても通常の権限プロンプトが維持されます。auto-allow モードでもプロンプトが表示されるコマンドについては、[サンドボックスモード](#sandbox-modes)を参照してください。

**3. Bash コマンドを実行する**

ビルドやテストスイートなどのコマンドを実行するよう Claude に依頼します。デフォルトでは、サンドボックス内のコマンドは、作業ディレクトリ、[ユーザーごとの一時ディレクトリ](https://code.claude.com/docs/ja/env-vars.md)、および `--add-dir`、`/add-dir`、`permissions.additionalDirectories` で[追加したディレクトリ](https://code.claude.com/docs/ja/permissions.md#additional-directories-grant-file-access-not-configuration)に書き込めます。

コマンドが新しいネットワークドメインを初めて必要とするとき、Claude Code は承認を求めるプロンプトを表示します。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では代わりに、コマンドが必要とするホストを Claude が[コマンド自体に](#per-command-allowed-domains-in-auto-mode)記載し、分類器がそれをコマンドとともに審査します。

サンドボックスが許可する範囲を広げたり狭めたりするには、[サンドボックス化の設定](#configure-sandboxing)を参照してください。

コンテナ内でサンドボックス化されたコマンドが `Operation not permitted` で失敗する場合は、[コンテナ内で Bubblewrap の起動に失敗する](#bubblewrap-fails-to-start-inside-a-container)を参照してください。

パネルでモードを選択すると、Claude Code はそれをプロジェクトのローカル設定 `.claude/settings.local.json` に保存します。この設定は現在のプロジェクトに適用されます。Claude Code はそこに設定を保存するときに、そのファイルをグローバル gitignore に追加します。すべてのプロジェクトでサンドボックスを有効にするには、ユーザー設定 `~/.claude/settings.json` で [`sandbox.enabled`](https://code.claude.com/docs/ja/settings-reference#sandbox-enabled) を `true` に設定します。組織内のすべての開発者にサンドボックス化を強制するには、[管理設定](#enforce-sandboxing-with-managed-settings)を使用します。

設定ファイルに書き込まずに 1 つのセッションだけサンドボックスを変更するには、[`--settings`](https://code.claude.com/docs/ja/settings#change-a-setting-for-one-session) を付けて Claude Code を起動します。たとえば次のコマンドは、ブロックされたコマンドを Claude がサンドボックス外で再試行できない、サンドボックス化されたセッションを開始します。

```bash theme={null}
claude --settings '{"sandbox": {"enabled": true, "allowUnsandboxedCommands": false}}'
```

> [!WARNING]
>
> デフォルトでは、プラットフォームがサンドボックスをサポートしていない場合、または起動時の依存関係チェックが失敗した場合、Claude Code はサンドボックス化せずにコマンドを実行します。代わりに起動時に Claude Code を終了させるには、[`sandbox.failIfUnavailable`](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable) を `true` に設定します。サンドボックス化をセキュリティゲートとして必須とする管理されたデプロイでは、この設定を使用できます。

### コマンドがサンドボックス内で実行されることを確認する

サンドボックスが機能していることを確認するには、表の各行を実行するよう Claude に依頼します。[`!` プロンプト](#what-runs-outside-the-sandbox)で入力したものは通常サンドボックス外で実行されるため、自分で行を入力してもテストにはなりません。

| コマンド | サンドボックス内での結果 |
| :- | :- |
| `touch ~/sandbox-probe` | macOS では `Operation not permitted`、Linux と WSL2 では `Read-only file system` で失敗します |
| `curl --noproxy '*' https://example.com` | コマンドにはサンドボックスプロキシを迂回する経路がないため、`Could not resolve host` で失敗します |

失敗したコマンドをサンドボックス外で再試行するよう Claude が求めてきた場合は、再試行を拒否してください。`touch` が成功し、ホームディレクトリがサンドボックスでコマンドの書き込みが許可されているディレクトリに含まれていない場合は、`~/sandbox-probe` を削除してください。その後、`/sandbox` を実行して、サンドボックスがオンになっていることと、その依存関係がインストールされていることを確認します。

### Linux と WSL2 のセットアップ

Linux と WSL2 では、サンドボックスは次のパッケージに依存しています。

* [`bubblewrap`](https://github.com/containers/bubblewrap)：ファイルシステムの分離を強制する、特権不要のサンドボックス化ツール
* [`socat`](http://www.dest-unreach.org/socat/)：ネットワークトラフィックをサンドボックスプロキシ経由でルーティングするために使われるリレー

ディストリビューションのパッケージマネージャーでインストールします。

> [tab] Ubuntu/Debian
>
> ```bash theme={null}
> sudo apt-get install bubblewrap socat
> ```

> [tab] Fedora
>
> ```bash theme={null}
> sudo dnf install bubblewrap socat
> ```

依存関係が不足している場合、`/sandbox` の Dependencies タブには、`ripgrep`、`bubblewrap`、`socat`、seccomp フィルターのうちプラットフォームに不足しているものが一覧表示されます。インストールして Claude Code を再起動した後にこのタブが表示されなければ、すべての依存関係がそろっています。

Ripgrep はネイティブの Claude Code バイナリに同梱されています。seccomp フィルターはオプションで、Unix ドメインソケットのブロックを追加します。不足している場合は `npm install -g @anthropic-ai/sandbox-runtime` でインストールしてください。

* **Dependencies タブしか表示されない**：サンドボックスは起動できません。タブに不足と表示されているものをインストールするか、Ubuntu の AppArmor 制限が報告されている場合は [bubblewrap 用の AppArmor プロファイルを追加](#add-an-apparmor-profile-for-bubblewrap)してください
* **Dependencies タブが他のタブと並んで表示される**：タブには、seccomp フィルターなど、不足しているオプションの項目が一覧表示されます。サンドボックスはそれがなくても起動できるため、それが追加する機能が必要な場合にのみインストールしてください

依存関係のチェックは起動時に実行されるため、`/sandbox` にパッケージを検出させるには、インストール後に Claude Code を再起動してください。

> [accordion] WSL2 に関する注意事項
>
> PowerShell から `wsl -l -v` を実行して WSL のバージョンを確認します。`Sandboxing needs WSL2` または `Sandboxing requires WSL2` と表示される場合、ディストリビューションは WSL1 で実行されています。WSL2 にアップグレードするか、サンドボックス化せずに Claude Code を実行してください。
>
> WSL2 では、`cmd.exe`、`powershell.exe`、または `/mnt/c/` 配下のものなど Windows バイナリの起動を、WSL が Unix ソケット経由で Windows ホストに引き渡します。そのため、サンドボックス化されたコマンドがそれらを起動できるかどうかは、サンドボックスの [Unix ソケット設定](https://code.claude.com/docs/ja/settings-reference.md#sandbox-network-allowunixsockets)に従います。そもそもソケットをブロックするには、オプションの seccomp フィルターがインストールされている必要があります。これらの起動を許可するには、`allowAllUnixSockets` を設定します。これにより、サンドボックス化されたコマンドにすべての Unix ソケットが開放されます。

#### bubblewrap 用の AppArmor プロファイルを追加する

Claude Code が `/usr/bin/bwrap` を実行していて、次のいずれかが発生する場合は、プロファイルを追加します。

* Claude Code が[ユーザー名前空間に対する Ubuntu の AppArmor 制限を報告する](#apparmor-restriction-stops-bubblewrap)
* [その制限がオンになっている](#bwrap-uid-map-permission-denied)間に、サンドボックス化されたコマンドが `bwrap: setting up uid map: Permission denied` または `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted` で失敗する

Claude Code は、管理設定の [`sandbox.bwrapPath`](https://code.claude.com/docs/ja/settings-reference#sandbox-bwrappath) で指定されていない限り、`PATH` 上の最初の `bwrap` を実行します。どの `bwrap` が最初になるかを確認するには、Claude Code を起動するシェルで `which bwrap` を実行します。Claude Code が `/usr/bin/bwrap` 以外のパスを実行する場合は、代わりに [`sysctl` で制限を解除](#apparmor-restriction-stops-bubblewrap)してください。

`/usr/bin/bwrap` 用のプロファイルを追加するには、次のコマンドを実行します。

```bash theme={null}
sudo tee /etc/apparmor.d/bwrap > /dev/null <<'EOF'
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,
  include if exists <local/bwrap>
}
EOF
```

AppArmor を再読み込みして適用します。

```bash theme={null}
sudo systemctl reload apparmor
```

その後、Claude Code を再起動し、[サンドボックスが機能することを確認](#confirm-commands-run-inside-the-sandbox)します。

### サンドボックスモード

Claude Code には 2 つのサンドボックスモードがあります。どちらのモードでも、サンドボックスは同じファイルシステムとネットワークの制限を強制します。違いは、サンドボックス化されたコマンドが自動承認されるか、明示的な権限が必要かという点だけです。

#### auto-allow モード

コマンドがサンドボックス内で実行される場合、Claude Code はプロンプトなしでそのコマンドを自動的に承認します。コマンドが [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) に一致するため、または Claude が[サンドボックス外で再試行する](#the-unsandboxed-retry-escape-hatch)ためにサンドボックス外で実行される場合、そのコマンドは通常の[権限フロー](https://code.claude.com/docs/ja/permissions.md)を経由します。

許可していないホストに接続するサンドボックス化されたコマンドは、サンドボックス内にとどまります。接続を通すかどうかを誰が決めるかについては、[許可されたドメイン外のホスト](#hosts-outside-your-allowed-domains)で説明しています。

auto-allow モードでも、次の点は引き続き適用されます。

* [`Bash` の拒否ルールが一致する形式](https://code.claude.com/docs/ja/permissions#bash-rule-limits)のコマンドは、引き続きブロックされます
* [重要なパス](https://code.claude.com/docs/ja/permission-modes.md#which-paths-are-critical)を対象とすると認識された `rm` または `rmdir` コマンドは、引き続き通常の権限フローを経由します
* `Bash(git push *)` のような内容を限定した[確認ルール](https://code.claude.com/docs/ja/permissions.md)は、サンドボックス化されたコマンドであっても引き続きプロンプトを強制します
* 単独の `Bash` 確認ルール、またはそれと同等の `Bash(*)` 形式は、サンドボックス化されて実行されるコマンドではスキップされます。サンドボックス外で実行されるコマンドには引き続き適用されます。[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)では、このルールはスキップされず、読み取り専用のものも含め、サンドボックス化されたコマンドに対してもプロンプトを表示します
* [Monitor ツール](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool)のコマンドは、引き続きサンドボックス内で実行されますが、自動的には承認されません。プロンプトをスキップするには、`Bash(npm run *)` など、そのコマンドに一致する[許可ルール](https://code.claude.com/docs/ja/permissions.md#bash)を追加します

サンドボックス化されたコマンドの中にも、自動的に承認されずに通常の[権限フロー](https://code.claude.com/docs/ja/permissions.md)を経由するものがあります。これは、コマンドの前に設定された変数によって実行されるプログラムが変わりうる `FOO=bar npm test` のようなコマンドや、`make CC=clang`、`eval "ls"` で発生します。その場合、プロンプトが表示されるかどうかは許可ルールと権限モードによって決まり、コマンドは引き続きサンドボックス内で実行されます。

これら 3 つのコマンドでは、コマンドに一致する[許可ルール](https://code.claude.com/docs/ja/permissions.md#bash)を追加すると、繰り返し表示されるプロンプトが止まります。次のルールがそのパターンを示しています。

* `Bash(make *)` は `make CC=clang` を承認します
* `Bash(FOO=bar npm *)` は `FOO=bar npm test` を承認します。コマンドが変数の代入で始まる場合は、その代入をルールに含めてください
* `Bash(eval "ls")` は `eval "ls"` を承認します。`Bash(eval *)` のようなワイルドカードルールではこのプロンプトは止まらないため、コマンド全体に一致するルールを記述してください

コマンドに一致する許可ルールは、そのコマンドの[サンドボックス外での再試行](#the-unsandboxed-retry-escape-hatch)も承認するため、コマンドはプロンプトなしでサンドボックス外で実行される可能性があります。

> [!NOTE]
>
> auto-allow モードは権限モードの設定とは独立して動作しますが、例外が 3 つあります。[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)、[コマンドごとの許可ドメイン](#per-command-allowed-domains-in-auto-mode)を持つ auto モードのコマンド、そして auto モードでのサンドボックス化されたコマンドに対する[サーバー側の分類器による審査](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)です。「accept edits」モードでなくても、auto-allow が有効な場合、サンドボックス化された Bash コマンドは自動的に実行されます。つまり、ファイル編集ツールであればプロンプトが表示される Manual モードでも、サンドボックスの境界内でファイルを変更する Bash コマンドはプロンプトなしで実行されます。
>
> plan モードでは、auto-allow によって承認の範囲は広がりません。計画中に Claude Code がコマンドをどのように制御するかについては、[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)を参照してください。

#### regular permissions モード

すべての Bash コマンドは、サンドボックス化されている場合でも通常の権限フローを経由します。より細かく制御できますが、より多くの承認が必要になります。

#### サンドボックス外での再試行という抜け道

サンドボックス外での再試行は、サンドボックスと互換性のないツールなど、サンドボックス内で失敗するコマンドのための抜け道です。サンドボックスがネットワーク接続をブロックすると、Claude Code はコマンドの結果の中で拒否されたホストを示すため、Claude は何がブロックされたかを把握できます。Claude は失敗を分析し、`dangerouslyDisableSandbox` パラメーターを付けてコマンドを再試行することがあります。

再試行されたコマンドはサンドボックス外で実行されます。インタラクティブなターミナルセッションでは、誰が承認するかは権限モードによって異なります。

* **`bypassPermissions` モード**：再試行はプロンプトなしで実行されます
* **Manual モードと `acceptEdits` モード**：タイトルに「unsandboxed」を含む権限プロンプトが表示されます
* **[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)**：別の分類器モデルが基になるコマンドを評価します
* **`dontAsk` モード**：Claude Code は再試行を拒否します
* **plan モード**：[計画中に Claude Code がコマンドをどのように制御するか](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)を参照してください

次のルールと設定によって、再試行を誰が承認するかが変わります。

* **一致する許可ルール**：`Bash(curl *)` などの許可ルールがコマンドに一致する場合、そのルールは再試行も承認するため、コマンドはプロンプトなしでサンドボックス外で実行されます
* **パラメーターに対する確認ルール**：Bash の再試行時にプロンプトを表示させるには、`Bash(dangerouslyDisableSandbox:true)` に対する[確認ルール](https://code.claude.com/docs/ja/permissions.md#match-by-input-parameter)を追加します。auto モードと `bypassPermissions` モードでもプロンプトが表示され、このルールは一致する許可ルールより優先されます
* **[`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockreadsoutsideworkingdirectories)**：これがオンの間にプロンプトが表示される再試行については、[どのモードでも自動承認されないアクション](https://code.claude.com/docs/ja/permission-modes.md#actions-no-mode-auto-approves)で説明しています

Code Mode を使用する場合、auto モードでの再試行の動作は異なります。[サンドボックスでシェルコマンドを制限する](https://code.claude.com/docs/ja/code-mode.md#limit-shell-commands-with-the-sandbox)を参照してください。

コマンドが [`Sandbox is required` メッセージ](#commands-refused-with-sandbox-is-required)で拒否されている間は、Claude Code は `dangerouslyDisableSandbox` パラメーターを無視し、再試行も拒否します。

#### strict sandbox モードで再試行をオフにする

[サンドボックス設定](https://code.claude.com/docs/ja/settings-reference.md#sandbox-settings)で `"allowUnsandboxedCommands": false` を設定すると、サンドボックス外での再試行を無効にできます。再試行が無効になると、Claude Code は `dangerouslyDisableSandbox` パラメーターを無視します。これにより、サンドボックスが動作している間、Claude が実行するコマンドは `excludedCommands` のエントリに一致しない限りサンドボックス化されます。サンドボックスを起動できないときに Claude Code がコマンドをサンドボックス外で実行しないようにするには、[`failIfUnavailable`](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable) も設定します。`/sandbox` の **Overrides** タブでは、この設定は **Strict sandbox mode** として表示されます。

ユーザー設定、`--settings`、または管理設定での `false` は、プロジェクトの設定で `true` が設定されていても維持されます。ユーザー設定での `false` によってサンドボックスが管理者必須になることはないため、プロジェクトのその他のサンドボックス設定は引き続き適用されます。v2.1.285 より前は、プロジェクトの `true` がユーザー設定の `false` を上書きしていました。

ユーザーまたは管理者が管理設定または `--settings` フラグで再試行を無効にすると、サンドボックスは管理者必須になります。その場合、Claude Code は、`excludedCommands` のエントリも含め、リポジトリのファイル内にあるサンドボックスを緩める設定を無視します。それらの一覧は、[管理者必須のサンドボックスにおけるリポジトリ設定](#repository-settings-under-an-admin-required-sandbox)に記載されています。

strict sandbox モードは、Claude が実行するコマンドに適用されます。[`!` シェルモードのプロンプト](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)で自分で入力したコマンドは、セッションが次のいずれかでない限り、サンドボックス外で実行されます。

* **[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)**：strict sandbox モードはシェルモードのコマンドにも適用されます
* **[`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/ja/env-vars#variables) が設定された Linux セッション**：シェルモードのコマンドも含め、すべてのコマンドがサンドボックス化されて実行されます

v2.1.260 より前は、strict sandbox モードはすべてのセッションでシェルモードのコマンドをサンドボックス化していました。

#### 一時ディレクトリ

デフォルトでは、作業ディレクトリに加えて、ユーザーごとの一時ディレクトリにもサンドボックス内から書き込めます。[ファイルシステムの分離を無効にする](#disable-filesystem-isolation)場合を除き、Claude Code はサンドボックス化されたコマンドに対して `$TMPDIR` をこのディレクトリに設定するため、一時ファイルを書き込むツールは追加の設定なしで動作します。

サンドボックス化されていないコマンドは、シェルの `$TMPDIR` が設定されていればそれを継承します。そのため、ファイルシステムの分離がオンの間は、サンドボックス化されたコマンドとされていないコマンドで `$TMPDIR` が異なるディレクトリに解決されます。シェルで `$TMPDIR` が未設定または空の場合、`$TMPDIR` を参照するサンドボックス外のコマンドには、[`CLAUDE_CODE_TMPDIR`](https://code.claude.com/docs/ja/env-vars) による上書き値が渡されます。上書き値を設定していない場合や上書き値が長いパスである場合はオペレーティングシステムの一時ディレクトリが渡されるため、変数が空文字列に展開されることはありません。両者の間で一時ファイルを受け渡すには、代わりに作業ディレクトリ配下に書き込んでください。

## サンドボックスを設定する

サンドボックスの動作は `settings.json` ファイルでカスタマイズできます。設定の完全なリファレンスについては、[設定](https://code.claude.com/docs/ja/settings-reference.md#sandbox-settings)を参照してください。

デフォルトでは、サンドボックス化されたコマンドが書き込めるのは、現在の作業ディレクトリ、ユーザーごとの一時ディレクトリ、そして `--add-dir`、`/add-dir`、または `permissions.additionalDirectories` で[追加したディレクトリ](https://code.claude.com/docs/ja/permissions.md#additional-directories-grant-file-access-not-configuration)です。`kubectl`、`terraform`、`npm` などのサブプロセスコマンドがこれらのディレクトリの外に書き込む必要がある場合は、`sandbox.filesystem.allowWrite` を使用して特定のパスへのアクセスを付与します。

```json theme={null}
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "allowWrite": ["~/.kube", "/tmp/build"]
    }
  }
}
```

これらのパスは OS レベルで適用されるため、サンドボックス内で実行されるすべてのコマンドは、その子プロセスも含めてこれらに従います。ツールが特定の場所への書き込みアクセスを必要とする場合は、`excludedCommands` でツールをサンドボックスから完全に除外するのではなく、この方法を使用することを推奨します。

Linux と WSL2 では、まだ存在しないパスのエントリは効果がないため、先にそのパスを作成してください。

同じファイルシステム配列を複数の[設定スコープ](https://code.claude.com/docs/ja/settings.md#settings-precedence)で定義した場合、Claude Code はそれらをマージし、あるスコープの配列を別のスコープの配列で置き換えるのではなく、すべてのスコープのパスを結合します。[開発者がポリシーを広げないようにする](#keep-developers-from-widening-the-policy)で説明しているロックがエントリを対象としている場合、Claude Code はそのエントリをマージから除外します。

CLI の [`--setting-sources`](https://code.claude.com/docs/ja/cli-reference) や Agent SDK の [`settingSources`](https://code.claude.com/docs/ja/agent-sdk/claude-code-features#control-filesystem-settings-with-settingsources) で設定ソースを除外した場合、Claude Code はサンドボックス設定を構築する際に、そのソースの `sandbox.filesystem` エントリ、`Edit` 権限ルール、`Read` 拒否ルールを無視します。Claude Code v2.1.246 以降が必要です。

セッション中にこれらのファイルシステムリストを編集すると、Claude Code は[実行中のセッションに変更を適用する](https://code.claude.com/docs/ja/settings.md#when-edits-take-effect)ため、次にサンドボックス化されたコマンドは新しいパスのもとで実行されます。

サンドボックスのファイルシステムパスは標準的な規則に従います。`/tmp/build` は絶対パスで、`~/.kube` はホームディレクトリからの相対パスです。これは、絶対パスに `//path`、プロジェクト相対パスに `/path` を使用する [Read と Edit の権限ルール](https://code.claude.com/docs/ja/permissions.md#read-and-edit)とは異なります。相対パス、末尾のスラッシュ、ワイルドカードについては、[サンドボックスのパスプレフィックス](https://code.claude.com/docs/ja/settings-reference.md#sandbox-path-prefixes)を参照してください。

`sandbox.filesystem.denyWrite` と `sandbox.filesystem.denyRead` を使用して書き込みや読み取りのアクセスを拒否することもでき、`sandbox.filesystem.allowRead` を使用して拒否された領域内の特定のパスを再び許可することもできます。読み取りルールが重なる場合は、より狭いパスのルールが適用されます。

| ルールの例 | 結果 |
| :- | :- |
| `"denyRead": ["~/"]` と `"allowRead": ["~/projects"]` | `~/projects` は読み取り可能で、ホームディレクトリの残りはブロックされたままになります。より狭い許可が、拒否された領域のその部分を再び開きます |
| `"allowRead": ["~/"]` と `"denyRead": ["~/.env"]` | `~/.env` はブロックされたままです。拒否はより広い許可の内側でも維持されるため、広範な許可によってシークレットが気付かないうちに再び公開されることはありません |
| `"allowRead": ["~/"]` と `"denyRead": ["~/**/.env"]` | ホームディレクトリ配下のすべての `.env` はブロックされたままです。[ワイルドカードによる拒否](https://code.claude.com/docs/ja/settings-reference.md#sandbox-path-prefixes)も、正確なパスと同じようにより広い許可の内側で維持されます |

以下の例では、現在のプロジェクトからの読み取りを許可しつつ、ホームディレクトリ全体からの読み取りをブロックします。相対パス `.` がプロジェクトルートに解決されるのは設定がプロジェクト設定にある場合のみなので、この設定はプロジェクトの `.claude/settings.json` に配置してください。

```json theme={null}
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "denyRead": ["~/"],
      "allowRead": ["."]
    }
  }
}
```

この設定を `~/.claude/settings.json` に配置した場合、`.` エントリはプロジェクトルートではなく `~/.claude` に解決されます。

作業ディレクトリを読み取り可能に保ちつつ、サンドボックス化されたコマンドによるホームディレクトリやマウントされたボリュームへの読み取りアクセスを拒否するには、パスルールを書く代わりに [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockreadsoutsideworkingdirectories) を設定します。

### `excludedCommands` でコマンドをサンドボックスの外で実行する

[`sandbox.excludedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-excludedcommands) にコマンドパターンを記載すると、一致するコマンドがサンドボックスの外で実行されます。つまり、ファイルシステムの制限もネットワークプロキシもありません。サンドボックス内では動作せず、完全なアクセス権を委ねても信頼できるツールに使用してください。ディレクトリやホストが 1 つ追加で必要なだけのツールであれば、コマンドをサンドボックス化したままにできる `allowWrite` や `allowedDomains` で動作する場合があります。

この例では、`docker compose` コマンドをサンドボックスから外します。すべてのプロジェクトに適用するには、`~/.claude/settings.json` に保存してください。

```json theme={null}
{
  "sandbox": {
    "enabled": true,
    "excludedCommands": ["docker compose *"]
  }
}
```

Claude Code は、Bash と Monitor の各呼び出しに対してエントリを照合します。呼び出しとは Claude が送信するコマンドライン全体であり、複数のコマンドが連結されている場合があります。呼び出しがサンドボックスの外に出るかどうかは、以下のルールによって決まります。

* **パターンの末尾は ` *` にする**: エントリは `Bash(...)` の[権限ルール](https://code.claude.com/docs/ja/permissions.md#permission-rule-syntax)と同じ構文を使用し、ワイルドカードのないパターンは完全一致になります。`docker` は引数のない `docker` のみに一致します。`docker *` は引数の有無にかかわらず `docker` に一致します
* **呼び出し内のすべてのコマンドが一致する必要がある**: `npm ci && docker compose build` は、別のエントリが `npm ci` をカバーしていない限り、サンドボックス化されたままです
* **Claude Code は呼び出しのテキストを照合する**: 内部で `docker` を呼び出すスクリプトや `make` ターゲットは一致せず、`/usr/local/bin/docker` も一致しません
* **サンドボックス化されたままになる呼び出しがある**: ファイルへのリダイレクト、`cd`、または `$(...)` のようなコマンド置換があると、呼び出し全体がサンドボックス化されたままになります。サンドボックス化されたままになるその他の呼び出しについては、[リファレンスのエントリ](https://code.claude.com/docs/ja/settings-reference.md#sandbox-excludedcommands)に記載されています
* **`git clone` には相対パスが必要**: 絶対パス、`~` で始まるパス、または `..` セグメントを含むパスを指定するクローンは、エントリの対象になりません。クローン先を作業ディレクトリ内にできる場合は、`vendor/lib` のような `..` セグメントを含まない相対パスを使用するよう Claude に依頼してください
* **エントリの保存場所が影響する場合がある**: サンドボックスが[管理者によって必須化](#repository-settings-under-an-admin-required-sandbox)されている間、Claude Code は `.claude/settings.json` と `.claude/settings.local.json` 内のエントリを無視します

除外されたコマンドは、通常の権限フローを経由します。

* [読み取り専用コマンド](https://code.claude.com/docs/ja/permissions.md#read-only-commands)と、許可ルールでカバーされているコマンドは、プロンプトなしで実行されます
* auto モードでは、その他の除外されたコマンドを分類器がレビューします
* `bypassPermissions` モードでは、除外されたコマンドは確認ルールに一致しない限りプロンプトなしで実行されます

エントリが一致することを確認するには、Manual モードに切り替えて、`docker compose up -d` のような何かを変更する一致コマンドを実行するよう Claude に依頼します。エントリが一致している場合、権限プロンプトのタイトルに「unsandboxed」と表示されます。

> [!WARNING]
>
> 除外されたコマンドは、ユーザーの完全なアクセス権で実行されます。`docker *` のような広範なエントリは、そのツールができることすべてをカバーします。インタープリター、作業ディレクトリ内のスクリプト、またはそこにあるファイルに作用するツール（`docker compose` が compose ファイルに対して行うように）をカバーするパターンを書くと、Claude はそのファイルを書き込み、その後サンドボックスの外で実行できてしまいます。パターンを狭くするほど、Claude がサンドボックスの外で実行できるものは少なくなります。

### ファイルシステム分離を無効にする

`sandbox.filesystem.disabled` を `true` に設定すると、ネットワーク分離を維持したままファイルシステム分離をスキップできます。以下の例では、ネットワークドメインの許可リストを維持したまま、ファイルシステム分離をオフにします。

```json theme={null}
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "disabled": true
    },
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"]
    }
  }
}
```

サンドボックスには独立した 2 つのレイヤーがあります。[ファイルシステム分離](#filesystem-isolation)はサンドボックス化されたコマンドが読み書きできるパスを制御し、[ネットワーク分離](#network-isolation)はそれらが到達できるドメインを制御します。ファイルシステムレイヤーをオフにすると、サンドボックス化されたコマンドはホストのファイルシステムに対して無制限の読み書きアクセスを得ます。

`sandbox.filesystem.disabled` のデフォルトは `false` です。

> [!WARNING]
>
> ファイルシステム分離がオフでコマンドが自動許可されている場合、サンドボックス化されたコマンドは、シェルの起動ファイル、`$PATH` 上の実行ファイル、`~/.claude/settings.json` など、後続のコマンドが実行または読み取るファイルを書き込み、それを利用して次回の実行時に自身のアクセス権を広げることができます。`filesystem.disabled` を `true` に設定するのは、自身のアクセス権を昇格させないと信頼できるワークロードに限定してください。[`allowManagedDomainsOnly`](#keep-developers-from-widening-the-policy) でネットワークドメインをロックするとリスクは狭まりますが、このロックはサンドボックス内で実行されるコマンドにのみ適用されるため、リスクがなくなるわけではありません。

#### 無効にできる設定

ファイルシステム分離をオフにすると、サンドボックス化されたコマンドができることが広がるため、Claude Code は以下の設定ソースからの `filesystem.disabled` のみを尊重します。

* ユーザー設定、管理設定、および `--settings` CLI フラグで設定できます。`.claude/settings.json` と `.claude/settings.local.json` のプロジェクト設定では設定できません。
* 管理設定が `sandbox.filesystem` を何らかの形で設定している場合、`"mode": "deny"` の `sandbox.credentials.files` エントリを記載している場合、または [`sandbox.credentials.preset`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-preset) を `"standard"` に設定している場合は、管理設定のみがこのキーを設定できます。全員に対してファイルシステム分離をオフにするには、管理設定で `"disabled": true` を設定します。
* [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/ja/env-vars) が設定されている場合、Claude Code は管理設定を含むすべてのソースからの `filesystem.disabled` を無視します。

[有効な](https://code.claude.com/docs/ja/settings-reference.md#invalid-credential-entries-in-managed-settings) `mask` エントリは、起動時に Claude Code がそのエントリについて [`deny` にフォールバック](#mask-credential-files)した場合でも、このキーを固定しません。認証情報ディレクトリのようにマスクできないパスは、管理設定で明示的な `deny` エントリとして記載してください。これによりキーが固定されます。

#### ファイルシステム分離がオフのときに変わること

`filesystem.disabled` を設定すると、ファイルシステムレイヤー自体が適用している保護が解除されます。他のレイヤーが適用している保護は引き続き適用されます。

| 保護 | ファイルシステム分離がオフの場合 |
| - | - |
| `filesystem.denyRead` と [`credentials.files`](#protect-credentials) の `deny` による読み取りブロック、および[デフォルトで隠される場所](#credentials-hidden-by-default) | 適用されません。これらはファイルシステムレイヤーが適用しています |
| `credentials.envVars` の `deny` と `mask` エントリ | 適用されます。環境変数の除去はファイルシステムレイヤーから独立しています |
| マスクとして適用された [`credentials.files` の `mask` エントリ](#mask-credential-files) | 適用されます。マスキングはファイルシステムレイヤーから独立しています。[`deny` にフォールバックした](#mask-credential-files)エントリは、他の `deny` エントリと同様に適用されません |

また、サンドボックス化されたコマンドは、ユーザーごとの一時ディレクトリではなく、シェルの `$TMPDIR` を継承します。すべての一時ディレクトリが書き込み可能になり、Claude Code がコマンドをユーザーごとの一時ディレクトリにリダイレクトしなくなるためです。

Linux では、親シェルでこの変数が設定されていないことがよくあります。Bash ツールのガイダンスは、`$TMPDIR` に頼るのではなく `mktemp -d` で作業用ディレクトリを作成するよう Claude に指示します。

### 認証情報を保護する

サンドボックスはデフォルトで一般的な認証情報の場所を隠します。その他の認証情報については、[独自のエントリを追加](#add-your-own-credential-entries)できます。

#### デフォルトで隠される認証情報

macOS、Linux、WSL2 では、サンドボックスはデフォルトで以下の認証情報の場所をサンドボックス化されたコマンドから隠します。これには[セルフホストランナー](https://code.claude.com/docs/ja/self-hosted-environments)上のサンドボックス化されたコマンドも含まれます。Claude Code v2.1.341 以降が必要です。[一部の Claude Desktop セッション](#hidden-credentials-in-claude-desktop)では、これらの場所は読み取り可能なままです。

| 認証情報 | 隠される場所 |
| :- | :- |
| SSH | `~/.ssh`（`known_hosts`、`allowed_signers`、および最大 100 個の `*.pub` ファイルを除く） |
| AWS | `~/.aws` |
| Google Cloud | `~/.config/gcloud` |
| Azure | `~/.azure` |
| Okta | `~/.okta` |
| Vault | `~/.vault-token` |
| Terraform | `~/.terraform.d/credentials.tfrc.json` と `~/.terraformrc` |
| GnuPG | `~/.gnupg` |
| Claude Code | Claude Code のサインイントークンファイル |

> [!WARNING]
>
> この一覧はサンドボックス化されたコマンドにのみ適用されます。Claude の Read ツール、サンドボックス外での再試行、および[サンドボックスの外で実行されるその他のもの](#what-runs-outside-the-sandbox)は、引き続きこれらの場所を読み取れます。Read ツールをブロックするには、`Read(~/.aws/**)` のような[拒否ルール](https://code.claude.com/docs/ja/permissions.md)を追加してください。

npm、GitHub CLI、HTTPS 経由の Git、Docker、Kubernetes の認証情報は、日常的なコマンドが使用するため読み取り可能なままです。環境変数、macOS キーチェーン、`~/.claude.json` に保存された API キー、およびその他の場所に保存された認証情報は対象外です。WSL2 では、Windows プロファイル内の認証情報も対象外です。別のファイルや環境変数を保護するには、[独自のエントリを追加](#add-your-own-credential-entries)してください。

サンドボックス化されたコマンドがある場所を再び読み取れるようにするには、ユーザー設定の [`filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) にその正確なパスを追加します。

```json ~/.claude/settings.json theme={null}
{
  "sandbox": {
    "filesystem": {
      "allowRead": ["~/.aws"]
    }
  }
}
```

一覧全体をオフにするには、[`sandbox.credentials.preset`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-preset) を `"none"` に設定します。Claude Code は、`preset` と、これらの場所のいずれかに対する `allowRead` エントリを、ユーザー設定、管理設定、および `--settings` フラグからのみ尊重します。組織が [`allowRead` を管理設定に制限している](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly)場合は、管理者に変更を依頼してください。

この一覧はファイルシステムレイヤーの一部であるため、[ファイルシステム分離を無効にした](#disable-filesystem-isolation)場合は適用されません。また、ある場所の中で Claude Code を起動した場合や、`filesystem.allowWrite` や `--add-dir` などでその場所に書き込みアクセスを付与した場合も、その場所は読み取り可能になります。Linux と WSL2 では、一覧のその他の制限として以下があります。

* **環境変数の除去**: [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/ja/env-vars#what-the-subprocess-environment-scrub-removes) を設定すると、この一覧は適用されません
* **マスクされたファイル**: 隠されたディレクトリ内の[ファイルをマスク](#mask-credential-files)すると、そのディレクトリの残りの部分が読み取り可能になる場合があります
* **すでに実行中のコマンド**: コマンドは、そのコマンドの開始後に作成または置き換えられた場所を読み取れます

#### Claude Desktop での認証情報の非表示

Claude Desktop の **Code** タブの一部のセッションでは、[`sandbox.credentials.preset`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-preset) を `"standard"` に設定していても、サンドボックス化されたコマンドが[デフォルトで隠される認証情報の場所](#credentials-hidden-by-default)を読み取れます。

どの Desktop セッションでこれらの場所が隠されるかは変わる可能性があるため、サンドボックス化されたコマンドがすでに動作している場合でも、隠す必要がある場所や読み取り可能にする必要がある場所をそれぞれ設定してください。Desktop セッションとターミナルセッションの両方でサンドボックス化されたコマンドが読み取れるものを選択するには、セッションを実行するマシン上の `~/.claude/settings.json` を編集します。

* **場所を隠すには**: その場所のパス（`~/.aws` や `~/.claude/.credentials.json` など）について、[`sandbox.credentials.files`](#add-your-own-credential-entries) に `deny` エントリを追加します
* **セッションがデフォルトで隠す場所をコマンドが読み取れるようにするには**: その正確なパスを [`sandbox.filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) に追加します。組織が Claude Desktop の [`allowedWorkspaceFolders`](https://claude.com/docs/third-party/claude-desktop/configuration#allowedworkspacefolders) ポリシーまたは [`allowManagedReadPathsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly) 設定を設定している場合は、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)に `allowRead` エントリを追加するよう管理者に依頼してください。

管理者の場合は、管理設定を追加する前に、[Desktop が渡すポリシーを Claude Code がいつ適用するか](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)を確認してください。[最も優先度の高い管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)が [`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior) を `"merge"` に設定している場合を除き、Claude Code はそのポリシーを破棄することがあり、Desktop だけがサンドボックスをオンにしていた場合はサンドボックスがオフになります。Windows では、管理設定ファイルを作成すると、[許可する](https://code.claude.com/docs/ja/admin-setup.md#wsl-sessions-in-claude-code-desktop)までユーザーは WSL セッションも使えなくなります。

既存の管理設定で `parentSettingsBehavior` を `"merge"` に設定すると、Claude Code は[それまで破棄していた Desktop のポリシーを適用し始めます](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)。これにはフォルダーの制限、ネットワークの制限、許可ルールが含まれる場合があります。

#### 独自の認証情報エントリを追加する

`sandbox.credentials` 設定では、サンドボックス化されたコマンドから保護する認証情報ファイルと環境変数を宣言します。各エントリには、ファイルパスまたは環境変数と、`mode` を指定します。専用の `credentials` ブロックを使うことで、認証情報のルールをまとめて、一般的なファイルシステムのルールとは分けて管理できます。

`"mode": "deny"` のエントリでは、ファイルパスはサンドボックス内での読み取りが拒否され（`filesystem.denyRead` が適用するのと同じ制限）、環境変数はサンドボックス化された各コマンドの実行前に未設定にされます。ファイルの保護はファイルシステムレイヤーの一部であるため、[ファイルシステム分離を無効にした](#disable-filesystem-isolation)場合は適用されませんが、環境変数の保護は引き続き適用されます。

以下の例では、`~/.npmrc` と `~/.kube` ディレクトリの読み取りをブロックし、サンドボックス化されたコマンドの環境から `GITHUB_TOKEN` と `NPM_TOKEN` を削除します。

```json theme={null}
{
  "sandbox": {
    "enabled": true,
    "credentials": {
      "files": [
        { "path": "~/.npmrc", "mode": "deny" },
        { "path": "~/.kube", "mode": "deny" }
      ],
      "envVars": [
        { "name": "GITHUB_TOKEN", "mode": "deny" },
        { "name": "NPM_TOKEN", "mode": "deny" }
      ]
    }
  }
}
```

環境変数のエントリとファイルのエントリは `"mode": "mask"` も受け付けます。これについては[認証情報をマスクする](#mask-credentials)で説明します。

ファイルパスは、`sandbox.filesystem.*` 設定と同じ[プレフィックスのルール](https://code.claude.com/docs/ja/settings-reference.md#sandbox-path-prefixes)に従います。

Claude Code は、セッションが読み込むすべての[設定スコープ](https://code.claude.com/docs/ja/settings.md#settings-precedence)の `deny` エントリをマージします。`deny` エントリはアクセスを狭めることしかしないため、どのスコープでも追加できますが、別のスコープが追加したエントリをどのスコープも削除することはできません。

[設定ソースを除外した](#configure-sandboxing)場合:

* **プロジェクト設定またはローカル設定**: Claude Code はそれらの `credentials` エントリをいずれも適用しません。Claude Code v2.1.246 以降が必要です。
* **ユーザー設定**: Claude Code は `~/.claude/settings.json` 内の `deny` エントリを引き続き適用し、[ファイルの `mask` エントリ](#mask-credential-files)も制限として維持します（ただし、それらはプロキシが実際の値に置換することを認可しなくなります）が、[環境変数の `mask` エントリ](#mask-environment-variables)は破棄します。

[デフォルトで隠される場所](#credentials-hidden-by-default)以外では、制限されるのは記載したファイルと変数のみです。

`sandbox.credentials` は、サンドボックス化された Bash コマンドにのみ影響します。サンドボックス化にかかわらずすべてのサブプロセスから認証情報を除去するには、[`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/ja/env-vars) を設定します。Linux と WSL2 では、この変数を設定すると[デフォルトで隠される場所](#credentials-hidden-by-default)の一覧がオフになります。

### 認証情報をマスクする

認証情報をマスクすると、Claude Code はサンドボックス化されたコマンドにセンチネルと呼ばれるセッションごとのプレースホルダーを見せ、[サンドボックスプロキシ](#network-isolation)が許可したホストへの送信リクエストで実際の値に置き換えます。[認証情報を保護する](#protect-credentials)で説明した `deny` エントリは、代わりに認証情報をブロックします。macOS 上のファイルについては、Claude Code はマスクする代わりに[ファイルをブロックします](#mask-credential-files)。すべてのフィールドは [`sandbox.credentials`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials) のリファレンスに記載されています。

マスキングには以下が必要です。

* **TLS 終端**: プロキシはリクエストの内容の中で実際の値に置換するため、その内容を参照できる必要があります。プロキシ自体が TLS を終端するように、[`network.tlsTerminate`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-tlsterminate) を設定してください。これを設定しない場合、マスキングは何も漏らさずに失敗します。コマンドにはセンチネルしか見えませんが、センチネルはそのままサーバーに届き、認証が失敗します。この設定ミスを確認するには、ターミナルで `claude doctor` を実行し、`TLS termination is unavailable` という警告がないか確認してください。
* **許可された送信先**: 各 `mask` エントリには `injectHosts`（実際の値の送信先として許可されるホスト）を記載できます。プロキシは[ドメイン許可リスト](#network-isolation)が許可する接続でのみ注入を行うため、各 `injectHosts` のホストは `network.allowedDomains` を通じても到達可能である必要があります。`injectHosts` のない `mask` エントリのほとんどでは、プロキシは `network.allowedDomains` 内のすべてのホストへのリクエストで実際の値に置換します。
* **信頼できる設定スコープ**: マスキングはプロキシが実際の認証情報をどこかに送信することを認可するため、Claude Code は `mask` エントリ、`network.tlsTerminate`、[`credentials.allowPlaintextInject`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-allowplaintextinject)、`awsPairs`、`sigv4` を、ユーザー設定、管理設定、および `--settings` フラグからのみ尊重します。リポジトリの `.claude/settings.json` や `.claude/settings.local.json` 内のこれらは無視されます。管理者がサーバー管理設定を通じて `mask` エントリ、`network.tlsTerminate`、または `credentials.allowPlaintextInject` を配布する場合、それらは[承認が必要な設定](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)として扱われます。

#### 環境変数をマスクする

環境変数をマスクするには、その `credentials.envVars` エントリに `"mode": "mask"` を設定します。同じ変数がいずれかのスコープで `deny` として記載されている場合は、`deny` が優先されます。

以下の例では、2 つのトークンをマスクします。`GH_TOKEN` は `api.github.com` へのリクエストでのみ置換され、`NPM_TOKEN` は `injectHosts` がないため、`network.allowedDomains` 内のすべてのホストへのリクエストで置換されます。

```json theme={null}
{
  "sandbox": {
    "enabled": true,
    "network": {
      "tlsTerminate": {},
      "allowedDomains": ["*.github.com", "registry.npmjs.org"]
    },
    "credentials": {
      "envVars": [
        { "name": "GH_TOKEN", "mode": "mask", "injectHosts": ["api.github.com"] },
        { "name": "NPM_TOKEN", "mode": "mask" }
      ]
    }
  }
}
```

マスキングはデフォルトで値全体を置き換えます。`DATABASE_URL` 接続文字列や JWT のように構造を持つ値には、[`extract`、`decode`、`maskClaims`、`onExtractNoMatch` フィールド](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-envvars)を使用して、値を解析するツールが動作し続けるようにしてください。

IPv6 の送信先は、2 つのリストで異なる書き方をしてください。

* **`network.allowedDomains`**: `"[::1]"` のような角括弧付きの形式
* **`injectHosts`**: `"::1"` のような、正規の圧縮形式による角括弧なしのアドレス

プロキシはポートを無視して各 `injectHosts` エントリを接続の角括弧なしの送信先アドレスと照合するため、角括弧付き、ゾーン ID 付き、または異なる圧縮方法で書かれたものは決して一致しません。`claude doctor` は、決して一致しないエントリを `Sandbox credential injectHosts entries can never match their destination` という警告で指摘します。このチェックには Claude Code v2.1.229 以降が必要です。

#### AWS リクエストを再署名する

AWS リクエストはリクエストの内容に対する SigV4 署名を持つため、`AWS_ACCESS_KEY_ID` と `AWS_SECRET_ACCESS_KEY` は一緒にマスクしてください。プロキシはアクセスキーの[センチネル](#mask-credentials)によって SigV4 リクエストを検出します。実際の値でリクエストを再署名するには Claude Code v2.1.221 以降が必要です。シークレットのみをマスクすると、リクエストはプロキシが検出できないプレースホルダーで署名されるため、AWS で失敗します。

Claude Code は、慣例的な変数である `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_SESSION_TOKEN` の値全体をマスクすると、それらを自動的に 1 つの認証情報として関連付けます。AWS の認証情報が別の名前の変数にある場合は、[`credentials.awsPairs`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-awspairs) でグループ化してください。これには Claude Code v2.1.224 以降が必要です。

ストリーミングアップロード、署名付き URL、SigV4A リクエストは、プロキシが再計算できない署名を持ちます。これらのリクエストがマスクされたペアのプレースホルダーで署名されている場合、プロキシは壊れた署名を転送するのではなく、リクエストを失敗させます。マスクされていない認証情報で署名されたリクエストが影響を受けることはありません。これらのリクエスト形式のいずれかを代わりに転送するには、[`credentials.sigv4`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-sigv4) を使用します。これには Claude Code v2.1.224 以降が必要です。AWS は依然としてリクエストを拒否するため、呼び出し元のツールはプロキシエラーではなく AWS 自身の拒否レスポンスを受け取ります。

#### 認証情報ファイルをマスクする

認証情報ファイルをマスクするには、その `credentials.files` エントリに `"mode": "mask"` を設定します。ファイルのマスキングには Claude Code v2.1.221 以降が必要です。サンドボックス化されたコマンドに何が見えるかは、プラットフォームによって異なります。

* **Linux と WSL2**: サンドボックス化されたコマンドはファイルの[センチネル](#mask-credentials)コピーを読み取り、プロキシが送信リクエストで実際の値に置換します。[デフォルトで隠される](#credentials-hidden-by-default)ディレクトリ内のファイルをマスクすると、そのディレクトリの残りの部分が読み取り可能になる場合があります。
* **macOS**: サンドボックス化されたコマンドはファイルをまったく読み取れません。Claude Code はセンチネルコピーを作成しないため、そのファイルを使って認証するツールはサンドボックス内で動作しません。これは `deny` と同じ効果です。[ファイルシステム分離を無効にした](#disable-filesystem-isolation)場合でも、読み取りブロックは維持されます。

以下の例では、`~/.config/gh/hosts.yml` に保存された GitHub トークンをマスクします。`extract` パターンはファイルのどの部分がシークレットであるかを示すため、Linux と WSL2 では `gh` が設定の残りの部分を引き続き解析できます。

```json theme={null}
{
  "sandbox": {
    "enabled": true,
    "network": {
      "tlsTerminate": {},
      "allowedDomains": ["*.github.com"]
    },
    "credentials": {
      "files": [
        {
          "path": "~/.config/gh/hosts.yml",
          "mode": "mask",
          "extract": "oauth_token:\\s*(\\S+)",
          "injectHosts": ["api.github.com"]
        }
      ]
    }
  }
}
```

マスクが有効であることを確認するには、サンドボックス化されたコマンドで `cat ~/.config/gh/hosts.yml` を実行するよう Claude に依頼します。Linux と WSL2 では出力にトークンの代わりにセンチネルが表示され、macOS では読み取りが失敗します。

`extract` も `decode` もない場合、Claude Code はファイル全体を 1 つのセンチネルに置き換えます。これは、単独のシークレットだけを保持するファイルに適しています。部分的なマスキングと、パターンが何にも一致しない場合の動作を制御するには、[`extract`、`decode`、`maskClaims`、`onExtractNoMatch`、`maskDuplicates` フィールド](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-files)を使用してください。

> [!WARNING]
>
> 照合でマスクするものが見つからなかった場合、`onExtractNoMatch` のデフォルト値である `warn` はエントリをスキップするため、サンドボックス化されたコマンドはマスクされていない実際のファイルを読み取れます。macOS では、ファイルシステム分離がオンのときは常に Claude Code がパターンの実行前に `mask` エントリを `deny` として適用するため、一致しない場合の結果が有効になるのは[ファイルシステム分離がオフ](#disable-filesystem-isolation)の場合のみです。このデフォルトは正当に存在しない場合がある認証情報に適しています。シークレットが存在する可能性があるもののパターンがそれを見逃す可能性がある場合は、[`deny`](https://code.claude.com/docs/ja/settings-reference#mask-fields-for-files) を使用してください。

`mask` は単一のファイルに適用されるため、各認証情報ファイルを個別に記載してください。Claude Code は、安全にマスクできない `mask` エントリ（ディレクトリパス、glob パターン、8 MiB を超えるファイル、UTF-8 テキストではないファイル）については `deny` にフォールバックします。

## サンドボックス化の仕組み

### ファイルシステムの分離

サンドボックス化された Bash ツールは、ファイルシステムへのアクセスを特定のディレクトリに制限します。

* **デフォルトの書き込み動作**: 現在の作業ディレクトリとそのサブディレクトリ、`--add-dir`、`/add-dir`、または [`permissions.additionalDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-additionaldirectories) で追加したディレクトリ、さらに `$TMPDIR` が指すユーザーごとの一時ディレクトリへの読み取りおよび書き込みアクセス
* **デフォルトの読み取り動作**: 特定の拒否されたディレクトリを除き、コンピューター全体への読み取りアクセス。一般的な認証情報の保存場所は[デフォルトで非表示](#credentials-hidden-by-default)になっています。コマンドに読み取らせたくないその他の[認証情報を保護](#protect-credentials)してください。
* **読み取りブロック**: [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockreadsoutsideworkingdirectories) をオンにすると、サンドボックス化されたコマンドは、[ブロック下のサンドボックス化されたコマンド](https://code.claude.com/docs/ja/settings-reference.md#sandboxed-commands-under-the-block)に記載されたパスを除き、ホームディレクトリおよびユーザーファイルを保持するその他のディレクトリへの読み取りアクセスも失います。このセクションでは、ブロックのこの部分が適用されない場合についても説明しています。
* **Git worktree**: 作業ディレクトリが[リンクされた git worktree](https://code.claude.com/docs/ja/worktrees.md) である場合、サンドボックスはメインリポジトリの共有 `.git` ディレクトリへの書き込みも許可するため、`git commit` などのコマンドで ref やインデックスを更新できます。そのディレクトリ内の `hooks/` と `config` への書き込みは引き続き拒否されます。

ネットワークの分離を維持したままファイルシステムの分離を完全にスキップするには、[`sandbox.filesystem.disabled`](#disable-filesystem-isolation) を設定します。

### 保護されたパス

サンドボックス化されたコマンドが書き込み可能なディレクトリ内であっても、サンドボックスは Claude Code が設定やコードを読み込むファイルへの書き込みを引き続き拒否します。これらのファイルを編集できるコマンドは、自身に権限を付与したり、Claude Code がサンドボックスの外で実行するフックや MCP サーバーを追加したりできてしまうためです。権限システムには独自の[保護されたパス](https://code.claude.com/docs/ja/permission-modes.md#protected-paths)があり、ツールの実行前に Claude Code が何を承認するかを制御します。サンドボックスのリストは、すでに実行中のコマンドに適用されます。対象となるパスは次の 4 つのグループです。

* **作業ディレクトリとその上位のディレクトリ**: `.claude` 設定ファイル、`.claude/skills`、`.claude/agents`、`.claude/commands`、`.claude/hooks` ディレクトリ、`.mcp.json`、および `.claude/workflows` や `.claude/scheduled_tasks.json` など Claude Code が自ら実行するファイル
* **作業ディレクトリのみ**: `.bashrc` や `.zshrc` などのシェル起動ファイル、`.gitconfig`、`.vscode` および `.idea` ディレクトリ、`.git` 内の `hooks` と `config`
* **作業ディレクトリをベア git リポジトリに変えてしまうファイル**: 最上位の `HEAD`、`objects`、`refs`、および `HEAD` ファイルまたはシンボリックリンクが隣にある場合の既存の `config` と `hooks` エントリ。`config` という名前のファイルは、`HEAD` がなくても拒否されます。[後から出現した `HEAD`、`objects`、`refs` は削除されることがあります](#when-the-sandbox-deletes-head-objects-or-refs)。Linux と WSL2 では、存在しない場合にサンドボックス化されたコマンドがそれらを作成できます。
* **`~/.claude`、または `CLAUDE_CONFIG_DIR` が指すディレクトリ内**: その内容の大部分、および `~/.claude.json` と `.credentials.json` 認証情報ストア

セッション中に保護された設定ファイルのパスにシンボリックリンクが出現した場合、サンドボックスは次のコマンドから、そのリンク先のファイルへの書き込みも拒否します。

これらのパスのいずれかを対象とする `allowWrite` エントリや `Edit` 許可ルールを追加しても、保護は引き続き適用されます。保護をオフにするには [`filesystem.disabled`](#disable-filesystem-isolation) を設定します。これにより、ファイルシステムの分離の残りの部分もオフになります。

> [!WARNING]
>
> Linux または WSL2 で [`allowNestedUserNamespaces`](https://code.claude.com/docs/ja/settings-reference#sandbox-allownestedusernamespaces) を `true` に設定した場合は、保護されたパスに頼らないでください。サンドボックス化されたコマンドのコードが、サンドボックスの外で実行されてしまう可能性があります。

ご使用のマシンで解決されたこれらのパスの大部分を確認するには、`/sandbox` を実行して **Config** タブを開きます。ここでは、これらのパスがユーザー自身の `denyWrite` エントリと混在して一覧表示されます。

これらのパスのいずれかで `git merge` または `git checkout` が `unable to unlink old` で失敗する場合は、[git コマンドが `unable to unlink old` で失敗する](#a-git-command-fails-with-unable-to-unlink-old)を参照してください。

#### サンドボックスが `HEAD`、`objects`、`refs` を削除する場合

サンドボックス化されたコマンドが終了した後、作業ディレクトリ内の新しい最上位の `HEAD`、`objects`、`refs` エントリは、内容のあるフォルダーでない限り削除されます。「新しい」とは、サンドボックスが最後に設定を構築した時点（セッション開始時、または [`/cd`](https://code.claude.com/docs/ja/commands) などの変更後）にそのエントリが存在しなかったことを意味します。

サンドボックスが最後に設定を構築した時点で `HEAD` ファイルまたはシンボリックリンクが存在していた場合、新しい `objects` または `refs` フォルダーは、代わりに `<name>.claude-sandbox-quarantine-<hex>` という名前に変更されます。その内容はそのまま保持されます。フォルダーを保持する方法や、名前が変更されたフォルダーを復元する方法については、[コマンドの実行後に `objects` または `refs` という名前のフォルダーが消える](#a-folder-named-objects-or-refs-disappears-after-a-command)を参照してください。

### ネットワークの分離

サンドボックス化されたコマンドには、ネットワークへの直接の経路がありません。

* **Linux と WSL2**: コマンドは、ユーザーのネットワークに接続されていない別のネットワーク名前空間で実行されます
* **macOS**: Seatbelt サンドボックスフレームワークが、デフォルトでサンドボックスプロキシへの接続以外の接続をブロックします

Claude Code はサンドボックスの外、ユーザーのマシン上でサンドボックスプロキシを実行し、`HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY` および関連する環境変数を使ってコマンドをプロキシに向けます。プロキシは、各接続のホスト名を許可ドメインおよび拒否ドメインと照合します。

ツールが到達できる範囲は、そのツールがプロキシを使用するかどうかによって異なります。

* **プロキシ変数を読み取るツール**: `curl`、`npm`、HTTPS 経由の `git` などのツールは、ホストが許可されると接続できます。ポートを指定しない `allowedDomains` エントリは、そのホストのすべてのポートを許可します
* **プロキシ変数を無視するツール**: 素の `ssh`、ほとんどのデータベースドライバーなどのツールは、許可されたホストであっても接続できません。[データベースクライアントやその他の非 HTTP ツールが許可されたホストに到達できない](#a-database-client-or-other-non-http-tool-fails-to-reach-an-allowed-host)を参照してください
* **TCP 以外のもの**: UDP、QUIC 上の HTTP/3、および `ping` などの ICMP ツールはサンドボックスの外に出られません

以下の設定と動作により、プロキシが許可するホストが制御されます。

* **ドメイン制限**: 許可ドメインは最初は空です。コマンドが新しいドメインを初めて必要とした場合の動作については、[許可ドメイン外のホスト](#hosts-outside-your-allowed-domains)で説明しています。
* **承認の選択**: プロンプトで Yes を選択すると、Claude Code は現在のセッションの残りの間、そのホストを許可します。「Yes, and don't ask again」を選択すると、Claude Code は `WebFetch(domain:...)` 許可ルールを[ローカル設定](https://code.claude.com/docs/ja/permissions.md#permission-system)に保存するため、今後のセッションでもそのホストは許可されたままになります。サンドボックスが[管理者必須](#repository-settings-under-an-admin-required-sandbox)の場合、Claude Code はルールをユーザー設定に保存し、すべてのプロジェクトに適用されます。
* **事前許可ドメイン**: [`allowedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains) でドメインを事前に許可すると、プロンプトを完全に回避できます。[権限ルール](#permission-rules)で説明しているように、Claude Code は `WebFetch(domain:...)` 許可ルールのドメインも事前に許可します。
* **厳格な許可リスト**: ユーザー設定、管理設定、または CLI の `--settings` 設定で [`strictAllowlist`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-strictallowlist) を `true` に設定すると、Claude Code はプロンプトを表示する代わりに、サンドボックス化されたコマンドから許可リスト外のホストへのアクセスを拒否します。許可リストは `allowedDomains` と `WebFetch(domain:...)` 許可ルールのドメインの合計で、`allowManagedDomainsOnly` が設定されている場合は管理設定のエントリのみとなります。リポジトリのエントリについては、[管理者必須のサンドボックスなしで適用されるロック](#locks-that-apply-without-an-admin-required-sandbox)で説明しています。Claude Code はこれをサンドボックス化されたコマンドにのみ適用します。`WebFetch` などのプロセス内ツールは引き続き[権限ルール](#permission-rules)に従います。リポジトリの `.claude/settings.json` または `.claude/settings.local.json` で設定しても効果はありません。Claude Code v2.1.219 以降が必要です。
* **管理設定によるロックダウン**: 管理設定で [`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) が設定されている場合、許可されていないドメインはプロンプトを表示せずに自動的にブロックされ、管理設定の `allowedDomains` と `WebFetch(domain:...)` 許可ルールのみが適用されます。
* **企業プロキシ**: ネットワークで送信トラフィックを企業プロキシ経由にする必要がある場合は、[プロキシ設定](https://code.claude.com/docs/ja/network-config.md#proxy-configuration)の説明に従って `HTTPS_PROXY`、`HTTP_PROXY`、`NO_PROXY` を設定します。[バックグラウンドエージェント](https://code.claude.com/docs/ja/network-config.md#set-network-variables-in-settings-not-the-shell)にも適用されるよう設定の `env` ブロックで設定するか、Claude Code を起動する環境で設定してください。Claude Code はドメイン許可リストを適用したうえで、許可された接続をその上流プロキシ経由でトンネリングします。`http://` と `https://` のプロキシ URL が使用でき、必要に応じて URL に Basic 認証を含めることもできます。

`WebFetch(domain:...)` ルールでは、サンドボックスは 2 つのワイルドカード形式を認識します。`*.example.com` のような先頭の `*.` と、単独の `*` です。単独の `*` 形式には Claude Code v2.1.186 以降が必要です。`WebFetch(domain:example.*)` のようにそれ以外の位置にあるワイルドカードは、フェッチには引き続き一致しますが、サンドボックス化されたコマンドには効果がありません。

> [!NOTE]
>
> 組み込みプロキシは、要求されたホスト名に基づいて許可リストを適用し、デフォルトでは TLS トラフィックの終端や検査を行いません。実験的な [`network.tlsTerminate`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-tlsterminate) 設定を使用すると、組み込みプロキシ自体が TLS を終端します。これは [`mask` 認証情報エントリ](#mask-credentials)に必要です。デフォルトの影響については[セキュリティ上の制限](#security-limitations)を、脅威モデルで TLS の検査が必要な場合は[カスタムプロキシ設定](#custom-proxy-configuration)を参照してください。

#### 許可ドメイン外のホスト

サンドボックス化されたコマンドが許可ドメインにないホストに接続すると、コマンドはサンドボックス内にとどまり、判断を待ちます。インタラクティブなターミナルセッションでは、判断は権限モードによって異なります。

| 権限モード | 接続の扱い |
| :- | :- |
| `bypassPermissions` モード、および[権限のバイパスが利用可能](https://code.claude.com/docs/ja/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)な plan モード | プロンプトなしで許可 |
| 手動モード、`acceptEdits` モード、およびそれ以外の plan モード | プロンプトが表示される |
| auto モード | コマンドが[ホストを列挙](#per-command-allowed-domains-in-auto-mode)し、分類器がそのリストを承認した場合を除き拒否 |
| `dontAsk` モード | 拒否 |

[`strictAllowlist`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-strictallowlist) または [`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) がオンの場合、組み込みのサンドボックスプロキシはすべての権限モードで接続を拒否します。`bypassPermissions` モードでは、これらのいずれかがオンでない限り、許可ドメイン外のホストは許可されます。そのモードでコマンドがサンドボックスの外に出られる場合については、[サンドボックスなしでの再試行というエスケープハッチ](#the-unsandboxed-retry-escape-hatch)で説明しています。[`deniedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-denieddomains) にあるホストへの接続も、すべての権限モードで拒否されます。

#### ローカルアドレスに解決されるホスト名

ホスト名が許可リストを通過した後、サンドボックスプロキシはその名前を解決し、ローカルアドレスのみに解決される場合は接続を拒否します。ローカルアドレスには、`127.0.0.1` などのループバックアドレス、`169.254.169.254` クラウドメタデータエンドポイントなどのリンクローカルアドレス、およびユーザー自身のマシンに割り当てられたアドレスが含まれます。`localhost` および `*.localhost` という名前は、ループバックへの解決が許可されます。

`10.0.0.0/8` などのプライベート範囲に解決される許可済みのイントラネットホスト名は接続できます。名前が拒否されるアドレスに解決されることを許可するには、`"127.0.0.1:8080"` のように、その IP アドレスを `allowedDomains` に追加します。

このチェックはホスト名に適用されます。IP アドレスへの接続は、許可ドメインと権限モードによって判断されます。また、プロキシは上流の企業プロキシ経由で送信する接続についてはこのチェックをスキップします。名前の解決はその企業プロキシが行うためです。

#### auto モードでのコマンドごとの許可ドメイン

サンドボックス化がオンの [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、Claude は接続ごとにネットワーク承認をトリガーする代わりに、コマンドが必要とするホストをコマンド自体に指定します。サンドボックス内で実行される各 Bash、PowerShell、または [Monitor](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool) コマンドは、サンドボックスの許可リストを超えるホストのリストを持つことができます。`registry.npmjs.org` のようなドメイン、`*.pythonhosted.org` のようなワイルドカード、または IP アドレスで、それぞれにオプションで `:port` を付けられます。分類器はホストをコマンドと一緒に審査します。Claude Code v2.1.271 以降が必要です。

承認されたリストは、そのコマンドの実行中に限り、そのコマンドに対してのみそれらのホストを開放します。セッションの許可ホストや設定には何も追加されず、次のコマンドは独自のホストを指定します。

ホストを持つコマンドは、権限ルールやサンドボックスの[自動許可モード](#sandbox-modes)によって承認されるのではなく、分類器に送られます。[確認ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)によってコマンドにプロンプトが強制される場合、ターミナルの権限ダイアログではコマンドの横にホストが一覧表示され、そこで承認すると両方が対象になります。

コマンドごとのリストは、サンドボックスがデフォルトで拒否する範囲のみを広げます。[`deniedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-denieddomains) のエントリは引き続きブロックされます。[`strictAllowlist`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-strictallowlist) または [`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) が許可リストをロックしている場合、Claude Code はコマンドごとのリストを拒否します。

コマンドごとのリストが適用されている間、Claude Code は、承認されたどのコマンドにも列挙されていないホストへの接続を、プロンプトや分類器のチェックなしに拒否します。拒否の際はコマンドの結果にホスト名が示され、Claude はそのホストを追加してコマンドを再実行します。

#### ドメインリスト内の IPv6 アドレス

`allowedDomains`、`deniedDomains`、または `WebFetch(domain:...)` ルールで IPv6 アドレスに一致させるには、アドレスを角括弧で囲んで記述します。`"[::1]"` はすべてのポートでそのアドレスに一致し、`"[::1]:443"` はポート 443 でのみ一致します。角括弧形式には Claude Code v2.1.229 以降が必要です。

`::1:443` のような角括弧のないエントリは、アドレスとポート付きのアドレスのどちらとも解釈できるため曖昧です。

* **拒否リスト**: Claude Code はエントリが解釈され得るすべての読み方を拒否するため、意図した読み方がどちらであってもブロックされます。解釈可能な読み方がないエントリについては、Claude Code は何もブロックしません
* **許可リスト**: Claude Code は記述された以上のものを許可しません。曖昧なエントリは、ホストとポートとしての読み方が正しく解析できる場合はその読み方に書き換え、許可リストを広げるよりはエントリを完全に破棄することがあります

曖昧なエントリを見つけるには、ターミナルで `claude doctor` を実行し、`Sandbox network domain entries have unreliable spellings` という警告を確認します。曖昧なエントリはそれぞれ角括弧形式で書き直してください。

#### プロキシ変数内のユーザー名とパスワード

コマンドの `HTTPS_PROXY` またはその他のプロキシ URL にユーザー名とパスワードが含まれている場合は、ユーザー名とホストを確認します。

* **ホストが `127.0.0.1` または `localhost` で、ユーザー名が `srt` または `srt.` で始まるもの**: 組み込みのサンドボックスプロキシ自身のログイン情報として扱います。これはユーザーの認証情報ではありません
* **それ以外のユーザー名またはホスト**: ユーザー自身の認証情報の 1 つとして扱います

### OS レベルの適用

サンドボックス化された Bash ツールは、オペレーティングシステムのセキュリティプリミティブを使用します。

* **macOS**: サンドボックスの適用に Seatbelt を使用します
* **Linux**: 分離に [bubblewrap](https://github.com/containers/bubblewrap) を使用します
* **WSL2**: Linux と同じく bubblewrap を使用します

[`@anthropic-ai/sandbox-runtime`](https://github.com/anthropics/sandbox-runtime) パッケージを単独で実行して、Claude Code プロセスをラップすることもできます。[サンドボックスランタイム](https://code.claude.com/docs/ja/sandbox-environments.md#sandbox-runtime)を参照してください。

## サンドボックスが権限と権限モードにどのように関連するか

サンドボックス、[権限ルール](https://code.claude.com/docs/ja/permissions.md)、および[権限モード](https://code.claude.com/docs/ja/permission-modes.md)は補完的なレイヤーです。以下のセクションでは、サンドボックスが各レイヤーとどのように相互作用するかについて説明します。

### 権限ルール

権限ルールとサンドボックスは異なるものを制御します。

* **権限ルール**は Claude Code が使用できるツールを制御し、ツールが実行される前に評価されます。Bash、Read、Edit、WebFetch、MCP、およびその他のツールに適用されます。拒否ルールまたは確認ルールは、他のツールが残っている間は [`EndConversation`](https://code.claude.com/docs/ja/tools-reference#endconversation-tool-behavior) をブロックできません。
* **サンドボックス化**は OS レベルの強制を提供し、シェルコマンドがファイルシステムおよびネットワークレベルでアクセスできるものを制限します。Bash、PowerShell、および [Monitor](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool) ツールのコマンドとその子プロセスに適用されます。

この 2 つのレイヤーは、強制方法も異なります。Claude Code は、コマンド文字列に基づいて、さらに auto モードでは別の分類器の、コマンドが安全かどうかについての判断に基づいて、コマンドが実行される前に権限の決定を評価します。オペレーティングシステムは、実行中のプロセスにサンドボックス境界を強制するため、モデルが実行することを選択したものに関係なく、また許可されたコマンドがその名前が示唆するもの以上のことを行う場合でも、それが保持されます。

ファイルシステムおよびネットワーク制限は、サンドボックス設定と権限ルールの両方を通じて構成されます。

| 設定またはルール | 機能 |
| :- | :- |
| `sandbox.filesystem.allowWrite` | 作業ディレクトリ外のパスへのサブプロセス書き込みアクセスを許可します |
| `sandbox.filesystem.denyWrite` および `sandbox.filesystem.denyRead` | 特定のパスへのサブプロセスアクセスをブロックします |
| `sandbox.filesystem.allowRead` | `denyRead` 領域内の特定のパス、または[デフォルトで非表示](#credentials-hidden-by-default)になっている場所の読み取りを再度許可します |
| [`sandbox.filesystem.disabled`](#disable-filesystem-isolation) | ネットワーク分離を維持しながら、ファイルシステムレイヤーを完全にオフにします |
| `Edit` allow ルール | `sandbox.filesystem.allowWrite` と同じ方法で、特定のパスへの書き込みアクセスを許可します |
| `Read` および `Edit` 拒否ルール | パスをそれぞれ `denyRead` リストと `denyWrite` リストに追加します |
| `WebFetch(domain:...)` allow および deny ルール | ドメインアクセスを制御します |
| サンドボックス `allowedDomains` | サンドボックス化されたコマンドに対してドメインを事前に許可します |
| サンドボックス `deniedDomains` | より広い `allowedDomains` ワイルドカードが許可する場合でも、特定のドメインをブロックします |

Claude Code は、サンドボックス設定からのパスとドメイン、および [`permissions.allow`](https://code.claude.com/docs/ja/settings-reference#permissions-allow) と [`permissions.deny`](https://code.claude.com/docs/ja/settings-reference#permissions-deny) 設定内のこれらのルールからのパスとドメインを、最終的なサンドボックス設定にマージします。

[claude-code リポジトリの examples ディレクトリ](https://github.com/anthropics/claude-code/tree/main/examples/settings)には、サンドボックス固有の例を含む、一般的なデプロイメントシナリオ用のスターター設定構成が含まれています。これらを出発点として使用し、ニーズに合わせて調整してください。

### 権限モード

`/sandbox` は[権限モード](https://code.claude.com/docs/ja/permission-modes.md)ではありません。権限モードは、ツール呼び出しが実行されるかどうか、および最初にプロンプトが表示されるかどうかを決定しますが、サンドボックスは Bash コマンドが実行されたら何にアクセスできるかを制限します。制御対象と、アクション単位のプロンプトに代わるものが異なります。

| | 制御対象 | プロンプトに代わるもの |
| :- | :- | :- |
| `/sandbox` | Bash コマンドが実行されたら何にアクセスできるか | [オートアロー モード](#sandbox-modes)のサンドボックス境界自体 |
| [オートモード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) | 各ツール呼び出しが実行されるかどうか | アクションをレビューする分類器 |
| `--dangerously-skip-permissions` | 各ツール呼び出しが実行されるかどうか | なし。[保護されたパス](https://code.claude.com/docs/ja/permission-modes.md#protected-paths)チェックもスキップされます。[どのモードも自動承認しないアクション](https://code.claude.com/docs/ja/permission-modes.md#actions-no-mode-auto-approves)は引き続き適用されます |

サンドボックスの[オートアロー モード](#sandbox-modes)は[オートモード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)とは別です。オートアロー はサンドボックス境界がそれらを含むため Bash コマンドを承認し、オートモードはアクションをレビューするために分類器を使用します。この 2 つは独立して機能し、[サンドボックス モード](#sandbox-modes)の下にリストされている例外を除いて組み合わせることができます。無人実行の分離境界を選択するには、[サンドボックス環境](https://code.claude.com/docs/ja/sandbox-environments.md#how-isolation-relates-to-permission-modes)を参照してください。各フラグを開始する一般的な権限モードとサンドボックスペアリングのテーブルについては、[一般的なセットアップ](https://code.claude.com/docs/ja/permission-modes.md#common-setups)を参照してください。

## 組織のサンドボックスを設定する

管理者はすべてのユーザーにサンドボックス化を要求し、開発者がポリシーを広げるのを防ぎ、サンドボックストラフィックを企業プロキシを通じてルーティングできます。

### 管理設定でサンドボックス化を実施する

すべての開発者にサンドボックスを要求するには、[管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)を通じて `sandbox` キーを配信します。MDM で管理されるファイルまたは claude.ai の[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)を通じて配信します。

以下の管理設定はサンドボックスを有効化し、プラットフォームがサポートされていない場合や依存関係が不足している場合は Claude Code の起動を拒否し、モデルがサンドボックス外でコマンドを再試行するのを防止します。

```json theme={null}
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false
  }
}
```

`enabled` 以外の 2 つのキーは、サンドボックスがコマンドを実行できない場合に何が起こるかを制御します。

* **`failIfUnavailable`**：プラットフォームがサンドボックスをサポートしていない場合や、起動時の依存関係チェックが失敗した場合、サンドボックス化されていない実行にフォールバックするのではなく、Claude Code は起動を拒否します。Anthropic がホストする環境では、それでもセッションを開始できます
* **`allowUnsandboxedCommands: false`**：Claude Code は `dangerouslyDisableSandbox` エスケープハッチを無視するため、サンドボックス内でコマンドが失敗しても、Claude はそれをサンドボックス外で再試行できません

これらと併せて、次の追加を検討してください。

* 分離なしで実行する必要がある組織承認済みのツールについて `excludedCommands` を追加します。この設定により、[リポジトリの設定でコマンドをサンドボックスの外に出すことができなくなる](#repository-settings-under-an-admin-required-sandbox)ためです
* 秘密の環境変数と、`~/.aws` や `~/.ssh` などの認証情報ディレクトリについて [`sandbox.credentials`](#protect-credentials) エントリを追加します。開発者は[デフォルトで非表示](#credentials-hidden-by-default)になっている場所を開くことができ、そのリストには Claude Code v2.1.341 以降が必要です。一部の Claude Desktop セッションは、[`sandbox.credentials.preset`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-preset) に関係なくそのリストを無視します。[管理設定が Desktop に与える影響](#hidden-credentials-in-claude-desktop)を確認してから、非表示にする場所について管理設定の [`deny` エントリ](#add-your-own-credential-entries)を追加してください。

この設定は Claude が実行するコマンドをサンドボックス化します。開発者は依然として [`!` シェルモードプロンプト](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)でコマンドを入力し、Claude Code の外の任意のターミナルで既に持っているのと同じアクセス権でサンドボックス外で実行できます。入力されたコマンドがサンドボックス内で実行されるセッションについては、[strict サンドボックスモード](#turn-off-the-retry-with-strict-sandbox-mode)を参照してください。

サンドボックスはネイティブ Windows では実行されないため、`failIfUnavailable` が設定されていると、それらのマシンでは Claude Code が起動時に終了します。フリートに Windows ホストが含まれている場合は、次の方法を取れます。

* **オペレーティングシステムごとに設定を配信する**：MDM を通じて、または[管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)として、macOS と Linux のマシンにのみデプロイします。[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md#give-groups-different-settings)はデバイスではなくメンバーに従います。
* **Windows ユーザーをサポートされている環境に移行する**：WSL2 またはコンテナ内で Claude Code を実行してもらいます

### 開発者がポリシーを広げるのを防ぐ

管理設定で `enabled` や `failIfUnavailable` などのブール値キーを設定した場合、Claude Code は管理値を使用し、開発者がローカルで設定したものを無視します。`allowRead` などの配列キーの場合、Claude Code はセッションが読み込むスコープからエントリをマージするため、そのキーがロックの対象になっていない限り、開発者はポリシーを広げるエントリを追加できます。

管理設定で設定されていない限り、開発者のユーザー設定または `--settings` で次のキーをオンにできます。サンドボックスが[管理者必須](#repository-settings-under-an-admin-required-sandbox)でない限り、リポジトリの `.claude/settings.json` でもオンにできます。いずれもサンドボックスを弱めるため、使用させたくない場合は管理設定で `false` に設定してください。

* [`enableWeakerNestedSandbox`](https://code.claude.com/docs/ja/settings-reference#sandbox-enableweakernestedsandbox)
* [`enableWeakerNetworkIsolation`](https://code.claude.com/docs/ja/settings-reference#sandbox-enableweakernetworkisolation)
* [`network.allowAllUnixSockets`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowallunixsockets)
* [`network.allowLocalBinding`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowlocalbinding)
* [`allowAppleEvents`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowappleevents)（リポジトリではオンにできません）
* [`allowNestedUserNamespaces`](https://code.claude.com/docs/ja/settings-reference#sandbox-allownestedusernamespaces)（リポジトリではオンにできません）

管理設定で `allowManagedReadPathsOnly` を `true` に設定して、管理設定からの `allowRead` エントリのみが尊重されるようにします。ネットワークドメインを同じ方法で管理値にロックするには、[`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) を設定します。`allowManagedDomainsOnly` がオンの場合、[プロキシポート](#custom-proxy-configuration)を設定できるのは管理設定のみです。

管理設定が `sandbox.filesystem` を設定する場合、`"mode": "deny"` を含む `sandbox.credentials.files` エントリをリストする場合、または [`sandbox.credentials.preset`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-preset) を `"standard"` に設定する場合、[`filesystem.disabled`](#disable-filesystem-isolation) を設定できるのは管理設定のみです。そのため、開発者はそのキーでファイルシステム分離をオフにすることはできません。[有効な](https://code.claude.com/docs/ja/settings-reference.md#invalid-credential-entries-in-managed-settings) `mask` エントリはキーをロックしません。[どの設定がそれを無効にできるか](#which-settings-can-disable-it)を参照してください。

#### 管理者必須のサンドボックスにおけるリポジトリ設定

次のいずれかの設定が有効な間、サンドボックスは管理者必須になります。

* [`allowUnsandboxedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowunsandboxedcommands) が管理設定で `false` に設定されている場合、または管理設定で `true` に設定されていない限り `--settings` フラグで `false` に設定されている場合
* [`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) が管理設定で `true` に設定されている場合

これらの設定はサンドボックスをオンにしないため、`enabled` も設定してください。

サンドボックスが管理者必須である間、Claude Code はサンドボックスを緩める設定を、管理設定、`--settings` フラグ、および各開発者の `~/.claude/settings.json` からのみ取得します。リポジトリの `.claude/settings.json` および `.claude/settings.local.json` にある次の設定は無視されます。

| リポジトリの設定 | Claude Code が無視するもの |
| :- | :- |
| `excludedCommands`、`ignoreViolations`、`network.allowedDomains`、`network.allowUnixSockets`、`network.allowMachLookup`、`network.httpProxyPort`、`network.socksProxyPort` | すべてのエントリ |
| `filesystem.allowWrite`、`Edit(...)` 許可ルール、`permissions.additionalDirectories` | 各エントリがサンドボックス化されたコマンドに与える書き込みアクセス。Claude のファイルツールは引き続き `Edit(...)` ルールと追加ディレクトリに従います |
| `WebFetch(domain:...)` 許可ルール | 各ルールがサンドボックスの許可リストに追加するホスト。WebFetch ツールは引き続きそのルールに従います |
| `enableWeakerNestedSandbox`、`enableWeakerNetworkIsolation`、`network.allowAllUnixSockets`、`network.allowLocalBinding` | `true`。`false` は引き続き適用されます |
| `enabled`、`failIfUnavailable` | 開発者の `~/.claude/settings.json` が `true` を設定している場合の `false` |
| `filesystem.allowRead` | 管理設定、`--settings`、またはユーザー設定で読み取りが拒否されているパスまたはその配下のエントリ、あるいはそれに一致する可能性のある glob |

サンドボックスが管理者必須である間も、次の設定は引き続き適用されます。

* **リポジトリのファイル内**：deny エントリと `autoAllowBashIfSandboxed` の値。リポジトリによる変更を防ぐには、管理設定でこのキーを設定してください
* **開発者自身の設定内**：表にある設定は、`allowManagedDomainsOnly` などの管理専用ロックの対象でない限り、`~/.claude/settings.json` または `--settings` から引き続き適用されます。`filesystem.allowWrite` など、そのほとんどには管理専用ロックがありません

[管理設定でサンドボックス化を実施する](#enforce-sandboxing-with-managed-settings)の設定により、サンドボックスは管理者必須になります。リポジトリからは指定できないため、承認済みのツールに必要な `excludedCommands`、`allowWrite`、およびソケットのエントリは管理設定に追加してください。

Claude Code v2.1.285 以降が必要です。v2.1.282 から v2.1.284 では、同じ設定によって Claude Code はリポジトリの `excludedCommands` エントリを無視していました。

#### 管理者必須のサンドボックスがなくても適用されるロック

一部の設定は、サンドボックスが管理者必須でない場合でも、1 つの制限を直接上書きするリポジトリのキーを Claude Code に無視させます。各設定がこの効果を持つのは、その行に記載されたファイルで設定した場合のみであり、リポジトリのその他のサンドボックス設定は引き続き適用されます。Claude Code v2.1.285 以降が必要です。

| 設定 | 設定する場所 | Claude Code がリポジトリの設定で無視するもの |
| :- | :- | :- |
| `network.deniedDomains` または `WebFetch(domain:...)` 拒否ルール | 管理設定、`--settings` | `httpProxyPort` と `socksProxyPort` |
| `network.strictAllowlist` | 管理設定、`--settings`、ユーザー設定 | プロキシポート、`allowedDomains`、および `WebFetch(domain:...)` 許可ルール |
| `filesystem.denyRead`、`Read(...)` 拒否ルール、または `credentials.files` エントリ | 管理設定、`--settings` | 管理設定、`--settings`、またはユーザー設定で読み取りが拒否されているパスまたはその配下にある `allowRead`、`allowWrite`、`Edit(...)` 許可、または `additionalDirectories` のエントリ、あるいはそれに一致する可能性のある glob |

これらのロックは、サンドボックス化されたコマンドがアクセスできる範囲を変更します。WebFetch ツールと Claude のファイルツールは、引き続きリポジトリのルールと追加ディレクトリに従います。

### カスタムプロキシ設定

独自のツールでサンドボックストラフィックを検査、フィルタリング、またはログに記録するには、組み込みのサンドボックスプロキシを、同じマシン上で実行する独自のプロキシに置き換えます。

ネットワーク上の別の場所にある企業プロキシを通じてサンドボックストラフィックをルーティングするには、代わりに [ネットワーク分離](#network-isolation)の **企業プロキシ** の項目で説明されているように `HTTPS_PROXY` を設定します。そうすることで、Claude Code の許可リストが引き続き適用されます。

サンドボックス化されたコマンドをプロキシに向けるには、[サンドボックス設定](https://code.claude.com/docs/ja/settings-reference.md#sandbox-settings)でプロキシがリッスンする localhost のポートを設定します。

```json theme={null}
{
  "sandbox": {
    "network": {
      "httpProxyPort": 8080,
      "socksProxyPort": 8081
    }
  }
}
```

ポートを設定し、さらに `HTTPS_PROXY` または `HTTP_PROXY` も設定した場合、Claude Code はサンドボックス化されたコマンドが独自のプロキシに送信したものを、これらの変数で指定されたプロキシに転送しません。企業プロキシにアクセスするには、独自のプロキシがそこへ転送するように設定してください。

どのファイルでポートを設定できるかは、その他のサンドボックス設定によって異なります。最初に一致するケースが適用されます。

* **`allowManagedDomainsOnly` がオンの場合**：管理設定のみ
* **サンドボックスが[管理者必須](#repository-settings-under-an-admin-required-sandbox)である場合、または[より限定的なネットワークロック](#locks-that-apply-without-an-admin-required-sandbox)が適用される場合**：管理設定、`--settings`、およびユーザー設定
* **それ以外の場合**：任意の設定ファイル

Claude Code はそれ以外の場所で設定されたポートを無視します。v2.1.285 より前は、任意の設定ファイルでポートを設定できました。

> [!WARNING]
>
> いずれかのポートが適用されると、そのプロキシに送信されるすべてのものをフィルタリングする責任は独自のプロキシが負います。`allowedDomains`、`deniedDomains`、`strictAllowlist`、承認プロンプト、[ローカルアドレスのチェック](#hostnames-that-resolve-to-local-addresses)など、Claude Code 自体のネットワーク制御はそのトラフィックには適用されなくなります。サンドボックス化されたコマンドはどちらのプロキシにも接続できるため、ポートを 1 つだけ設定した場合、もう一方のプロキシにおける Claude Code のドメインリストでは、コマンドが独自のプロキシを通じてアクセスする先を制限できません。

## トラブルシューティング

一部のコマンドは、サンドボックス外では機能するにもかかわらず、サンドボックス内では失敗します。症状やエラーメッセージに一致する見出しを探してください。

組織のサンドボックスが[管理者必須](#repository-settings-under-an-admin-required-sandbox)の場合、Claude Code はプロジェクトの設定ファイル内にある、これらの修正で挙げる設定を無視します。そのため、すべてのプロジェクトで適用される `~/.claude/settings.json` に保存してください。それでも修正が効果を持たない場合は、組織の管理設定がそのキーを設定している可能性があります。

`excludedCommands` パターンを追加する修正では、そのパターンに一致するコマンドからサンドボックスが外れます。[除外されたコマンドでできること](#run-commands-outside-the-sandbox-with-excludedcommands)を参照してください。

### コマンドがホスト許可なしエラーで失敗する

多くの CLI ツールは特定のホストに到達する必要があります。プロンプトが表示されたらホストを承認するか、[`allowedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains) に追加してください。組織が `allowManagedDomainsOnly` で許可リストをロックしている場合はプロンプトが表示されないため、管理者にホストの追加を依頼してください。

### `jest` がハングまたは失敗する

`watchman` はサンドボックスと互換性がありません。代わりに `jest --no-watchman` を実行してください。

### Go ベースの CLI が macOS で TLS 検証に失敗する

`gh`、`gcloud`、`terraform` などのツールは [Seatbelt](#os-level-enforcement) の下で TLS 検証に失敗する可能性があります。これらのツールをサンドボックス外で実行するには、各ツールのパターン（`gh *` など）を [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) に追加してください。そのツールはユーザーの完全なアクセス権と保存された認証情報で実行されます。`httpProxyPort` を MITM プロキシとカスタム CA で使用している場合は、代わりに [`enableWeakerNetworkIsolation`](https://code.claude.com/docs/ja/settings-reference#sandbox-enableweakernetworkisolation) を `true` に設定してください。

### `open`、`osascript`、またはブラウザベースの認証フローが macOS でエラー `-600` で失敗する

サンドボックスはデフォルトで Apple Events をブロックします。ユーザー、管理、または CLI 設定で [`allowAppleEvents`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowappleevents) を `true` に設定して、それらを許可してください。Claude Code はプロジェクト設定ではこのキーを無視します。

`allowAppleEvents` を有効にするとコード実行の分離が削除されます。サンドボックス化されたコマンドはユーザープロンプトなしで他のアプリケーションをサンドボックス化されていない状態で起動でき、macOS オートメーション同意プロンプト（TCC）の対象となる実行中のアプリケーションに AppleScript コマンドを送信できるためです。または、`open *` などのパターンを [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) に追加してください。その場合、各 `open` 呼び出しは権限フローを経由します。また、`open` は Claude が書いたものを含め、任意のファイルやアプリを起動できます。

### `docker` コマンドが失敗する

`docker` はサンドボックスと互換性がありません。必要な `docker` コマンドを、`docker compose *` などの `excludedCommands` パターンでサンドボックス外に出してください。除外された `docker` コマンドが到達できる範囲については、[`excludedCommands` でサンドボックス外でコマンドを実行する](#run-commands-outside-the-sandbox-with-excludedcommands)で説明しています。パターンを狭くするほど、サンドボックス外に出るコマンドは少なくなります。

### Chromium またはルートレス Podman が Linux のサンドボックス内で失敗する

Linux と WSL2 では、サンドボックス内のコマンドはデフォルトでユーザー名前空間を作成できないため、それに依存するツールは失敗します：

* Chromium が `No usable sandbox!` で終了する
* `unshare -U true` が `unshare: unshare failed: Operation not permitted` を出力する。[`allowAllUnixSockets`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowallunixsockets) がオンの場合は、代わりに `No space left on device` を出力することがある
* ルートレス Podman が `cannot clone: Operation not permitted` を出力する、またはそれより前に自身のフォルダのいずれかで `read-only file system` により停止する

[`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/ja/env-vars#variables) が `1` に設定されたセッションでは、Chromium または Electron を `--no-sandbox` で起動し、その他のツールは Claude Code の外で自分で実行してください。そのセッションでは[すべてのコマンドがサンドボックス内で実行される](#turn-off-the-retry-with-strict-sandbox-mode)ため、以下の他の修正で挙げる設定は効果がありません。

各修正は、挙げたツールに対して機能しますが、分離の一部を犠牲にします：

* Chromium または Electron の場合は、ブラウザを `--no-sandbox` で起動します。Claude Code のサンドボックスはそのままですが、ブラウザは独自のサンドボックスなしで Web コンテンツを実行します。
* ルートレス Podman、Buildah、またはブラウザや `unshare` を実行するスクリプトやテストコマンドの場合は、`podman *` などのパターンを [`sandbox.excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) に追加します。一致するコマンドはユーザーの完全なアクセス権でサンドボックス外で実行され、Claude は実行前に作業ディレクトリ内のスクリプトを編集できます。パターンは Claude が実行するコマンドに一致する必要があるため、ブラウザの場合はブラウザではなくテストコマンドに一致させてください。
* Chromium や Electron 独自のサンドボックスを維持する場合、またはネストされた bubblewrap や `unshare` を実行する場合は、プロジェクトの `.claude/settings.json` ではなく `~/.claude/settings.json` で [`sandbox.allowNestedUserNamespaces`](https://code.claude.com/docs/ja/settings-reference#sandbox-allownestedusernamespaces) を `true` に設定します。Claude Code v2.1.305 以降が必要です。`unshare` は他の任意のプログラムを起動できるため、`unshare` で始まるコマンドは、どの `excludedCommands` パターンを指定してもサンドボックス内のままです。この設定だけではルートレス Podman や Buildah には不十分です。サンドボックスはこれらを他の方法でも停止するためです。

> [!WARNING]
>
> `allowNestedUserNamespaces` を `true` に設定すると、セキュリティ境界がオフになります。サンドボックス化されたコマンドのコードが、最終的にサンドボックス外で実行される可能性があります。
>
> [保護されたパス](#protected-paths)や [`credentials.files`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-files) エントリを含め、サンドボックスのどの制限にも、悪意のあるコマンドの阻止を期待しないでください。[自動許可モード](#auto-allow-mode)では、そのようなコマンドが権限プロンプトなしで実行される可能性があります。組織にセキュリティチームがある場合は、この設定をオンにする前に確認してください。

### `pbcopy`、`xclip`、または `wl-copy` がクリップボードを更新しない

`pbcopy`、`xclip`、`wl-copy` のクリップボードユーティリティはサンドボックス内からシステムクリップボードに到達できない場合があり、その場合はパイプされたテキストが到達しません。

Claude の出力をクリップボードに配置するには、Claude に応答で出力するよう依頼してから、[`/copy`](https://code.claude.com/docs/ja/commands) を実行してください。`/copy` はサンドボックス化されたコマンドではなく Claude Code プロセスからクリップボードに書き込みます。

Claude がテキストをこれらのツールの 1 つにパイプする場合、ツールを [`excludedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-excludedcommands) に追加しても、それだけではその呼び出しはサンドボックス外に出ません。

### git コマンドが `unable to unlink old` で失敗する

`git merge`、`git checkout` などのコマンドは、サンドボックスが書き込みを拒否するファイルを置き換える必要がある場合に `unable to unlink old` で失敗します。Linux と WSL2 ではエラーは `Read-only file system` で終わります。そのファイルは次のいずれかの場所にある可能性があります：

* `.claude/skills` などの[保護されたパス](#protected-paths)の下
* `denyWrite` エントリの 1 つの下
* サンドボックスがコマンドに書き込みを許可するディレクトリの外

失敗後、Claude は[コマンドをサンドボックス外で再実行することを提案](#the-unsandboxed-retry-escape-hatch)する場合があります。その再試行を承認するか、別のターミナルで git コマンドを自分で実行してください。`allowUnsandboxedCommands` を `false` に設定している場合、Claude は再試行を提案できないため、コマンドを自分で実行してください。

### git コマンドが `Unable to create '…/index.lock'` で失敗する

リポジトリのサブディレクトリで Claude Code を起動した場合、このエラーは `.git` が[サンドボックス化されたコマンドが書き込める範囲](#filesystem-isolation)の外にあることを意味している可能性があります。代わりにリポジトリのルートから、または[リンクされた worktree](https://code.claude.com/docs/ja/worktrees.md) ではその worktree のルートから Claude Code を起動してください。

### `objects` または `refs` という名前のフォルダがコマンドの後に消える

セッション中に現れたトップレベルの `objects` または `refs` フォルダは、[サンドボックス化されたコマンドの終了後に名前が変更されるか削除される](#when-the-sandbox-deletes-head-objects-or-refs)ことがあります。コマンド、Claude、ユーザーのいずれが作成したかは関係ありません。

実行中のセッションはフォルダの名前を再び変更したり削除したりする可能性があるため、作業ディレクトリで実行中の Claude Code セッションを閉じてください。次に、そこで `<name>.claude-sandbox-quarantine-<hex>` という名前のエントリ（`objects.claude-sandbox-quarantine-1a2b3c4d5e6f` など）を探し、新しいセッションを開始する前にフォルダを復元してください：

* **そのエントリが見つかった場合**：フォルダは内容を保ったまま名前が変更されています。トップレベルの `HEAD` ファイルまたはシンボリックリンクを作業ディレクトリの外に移動してください。その後、エントリの名前を `objects` または `refs` に戻してください。
* **そのようなエントリが見つからない場合**：フォルダは削除されているため、再度作成してください。

新しいフォルダの名前が変更されないようにするには、作業ディレクトリで新しいセッションを開始する前に、トップレベルの `HEAD` ファイルまたはシンボリックリンクを作業ディレクトリの外に移動してください。`HEAD` がない場合は、フォルダを残すためにその中に何かを置いておいてください。

v2.1.315 より前では、フォルダが中身ごと削除されることがありました。以前のバージョンを使用している場合は、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)してください。

### ホームディレクトリがシンボリックリンクの先にあると、許可されたパスへの書き込みが失敗する

ホームディレクトリへのパスがシンボリックリンクを経由する場合、サンドボックス化されたコマンドは、[`allowWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowwrite)、[`permissions.additionalDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-additionaldirectories)、または [`Edit` ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)で許可した `~/` パスに書き込めません。Claude Code v2.1.341 以降では、CLI が `Sandboxed commands can't write through your symlinked home folder` という警告を表示します。影響を受けるパスを一覧表示するには、CLI セッションで `/status` を実行してください。

書き込みを許可するには、`~/` の許可エントリと拒否エントリをそのまま残し、それらの実際のパスを追加してください。管理者がサンドボックス設定を管理している場合は、これらの手順に従うよう依頼してください。許可されたパスより先に拒否エントリを更新してください：

1. シェルで `cd ~ && /bin/pwd -P` を実行して、ホームディレクトリの実際のパス（`/data/you` など）を確認します。
2. 許可されたパスに一致する、許可されたパスを含む、または許可されたパスの内側にある拒否エントリごとに、そのエントリの実際のパスを横に追加します。そうしないと、サンドボックスがそのエントリを適用しない可能性があります。各[設定ファイル](https://code.claude.com/docs/ja/settings.md)の [`denyRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-denyread)、[`denyWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-denywrite)、[`credentials.files`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-files)、および `Read` と `Edit` の拒否ルールを確認してください。権限ルールでは、`Read(//data/you/work/secrets/**)` のように、実際のパスを `//` で始めます。
3. 許可された各 `~/` パスの実際のパスを追加します。たとえば、`allowWrite` では `~/work` の横に `/data/you/work` を、または `Edit(~/work/**)` の横に `Edit(//data/you/work/**)` を追加します。それらのパスの内側にある [`allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) エントリについても同様にします。

### Bubblewrap がコンテナ内で起動に失敗する

非特権コンテナでは、[bubblewrap](#os-level-enforcement) は新しい `/proc` ファイルシステムをマウントできないため、サンドボックス化されたコマンドは `bwrap` エラー（`Can't mount proc on /newroot/proc: Operation not permitted` など）で失敗します。[`enableWeakerNestedSandbox`](https://code.claude.com/docs/ja/settings-reference#sandbox-enableweakernestedsandbox) を `true` に設定して、サンドボックスが代わりにコンテナの既存の `/proc` をバインドマウントするようにしてください。この設定は、外部コンテナが既に必要な分離境界を提供する場合にのみ使用してください。新しい `/proc` マウントであれば隠されるプロセス情報を、この設定はサンドボックス化されたコマンドに公開するためです。

### Ubuntu の AppArmor 制限により bubblewrap が停止する

Linux と WSL2 では、`Ubuntu's AppArmor restriction on user namespaces stops bubblewrap here` というメッセージは、Ubuntu の AppArmor 制限によってサンドボックスが起動できないことを意味します。

サンドボックスを起動するには、次の 2 つの方法のいずれかで制限を解除してください：

* Claude Code が `/usr/bin/bwrap` を実行する場合は、[bubblewrap 用の AppArmor プロファイルを追加](#add-an-apparmor-profile-for-bubblewrap)します
* シェルで `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` を実行します。これにより、マシン上のすべてのプログラムに対して制限が解除され、再起動するまで有効です

その後、Claude Code を再起動し、[サンドボックスが機能することを確認](#confirm-commands-run-inside-the-sandbox)してください。

制限を解除するまでは、コマンドはサンドボックスなしで通常の権限フローのもとで実行されます。[`sandbox.failIfUnavailable`](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable) が `true` の場合は、Claude Code の起動が拒否されます。

### サンドボックス化されたコマンドが `bwrap: setting up uid map: Permission denied` で失敗する

Linux と WSL2 では、このエラーまたは `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted` は、ユーザー名前空間に対する Ubuntu の AppArmor 制限が bubblewrap を停止していることを示している可能性があります。確認するには、シェルで `sysctl kernel.apparmor_restrict_unprivileged_userns` を実行してください：

* `kernel.apparmor_restrict_unprivileged_userns = 1`：制限がオンになっています。Claude Code が `/usr/bin/bwrap` を実行する場合は [AppArmor プロファイルを追加](#add-an-apparmor-profile-for-bubblewrap)するか、`sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` を実行します。これにより、再起動するまですべてのプログラムに対して制限が解除されます。その後、Claude Code を再起動し、[サンドボックスが機能することを確認](#confirm-commands-run-inside-the-sandbox)してください
* その他の出力：この制限は原因ではありません。失敗を報告するには、Claude Code のプロンプトで [`/feedback`](https://code.claude.com/docs/ja/commands#all-commands) を実行してください

v2.1.310 より前では、Claude Code は起動時にこの制限を確認していなかったため、`/sandbox` はこれを報告しませんでした。

### 0 バイトの読み取り専用ファイルがプロジェクトに表示される

Linux と WSL2 では、サンドボックスはサンドボックス化されたコマンドが実行されている間に、まだ存在しないファイルに対する書き込み拒否を保持するために、そこに 0 バイトの読み取り専用プレースホルダーを作成します。サンドボックスはその後プレースホルダーを削除します。

次のような場合、プレースホルダーが残ることがあります：

* SIGKILL などによって、そのクリーンアップが実行される前にセッションが強制終了された場合
* サンドボックス化されたバックグラウンドコマンドがまだ実行中の間に、[セッションをバックグラウンドに移動](https://code.claude.com/docs/ja/agent-view.md#send-the-session-to-the-background)した場合

残ったプレースホルダーを削除するまでは、同じ名前のファイルやフォルダの作成が、後のセッションであっても失敗することがあります。

残ったプレースホルダーファイルを確認するには、セッションを開始したフォルダからターミナルで `claude doctor` を実行してください。それらを削除するには、[`Sandbox mask files left behind at write-deny paths`](https://code.claude.com/docs/ja/errors#stale-sandbox-mask-files-left-by-a-killed-session) 警告の手順に従ってください。v2.1.257 より前では、Claude Code はセッションが強制終了されたときに同じプレースホルダーを残していましたが、警告していませんでした。

### サンドボックスがオンの状態で SSH 経由の `git` が失敗する

macOS では、SSH リモートに対する `git fetch`、`git pull`、`git push` は、ホストが許可されていてもサンドボックス内で失敗することがあります。

Linux と WSL2 では、接続が失敗する場合は以下を確認してください：

* **ホストがポート 22 で許可されている**：`"git.example.com"` のようにポートを指定しない `allowedDomains` エントリで対象になります。Bitbucket Cloud のリモートが `ssh.bitbucket.org` を使用している場合は、`bitbucket.org` のエントリではそのホストは対象にならないため、そのホストも追加してください。
* **企業プロキシがポート 22 を許可している**：ネットワークでアップストリームプロキシが必要な場合、接続もそれを経由します
* **鍵がファイルとして読み取り可能である**：サンドボックスは `ssh-agent` ソケットをブロックする場合があり、`~/.ssh` は公開ファイルを除いて[デフォルトで隠されています](#credentials-hidden-by-default)。Git が鍵ファイルを使用できるようにするには、そのファイルと、使用している場合は `~/.ssh/config` を、ユーザー設定の `filesystem.allowRead` に追加してください。これにより、サンドボックス化されたどのコマンドもその鍵を読み取れるようになります。組織が [`allowRead` を管理設定に制限している](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly)場合は、管理者に問い合わせてください。

macOS では、`~/.ssh` が[デフォルトで隠されている](#credentials-hidden-by-default)ため、Git が `Permission denied (publickey)` を報告することがあります。このエラーが表示された場合は、鍵ファイルと `~/.ssh/config` をユーザー設定の [`filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) に追加してください。これにより、サンドボックス化されたどのコマンドもその鍵を読み取れるようになります。組織が [`allowRead` を管理設定に制限している](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly)場合は、管理者に問い合わせてください。

macOS でそれでも接続が失敗する場合は、それらの `allowRead` エントリを削除し、リモートを HTTPS に切り替えてください。これには個人用アクセストークンなどの HTTPS 認証情報が必要です：

```bash theme={null}
git remote set-url origin https://git.example.com/example-org/example-repo.git
```

SSH リモートを維持する必要がある場合は、[`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) で git のネットワークコマンドをサンドボックス外に出してください：

```json theme={null}
{
  "sandbox": {
    "excludedCommands": ["git fetch *", "git pull *", "git push *"]
  }
}
```

これらのエントリは `git push origin main` に一致します。`cd` を追加する呼び出し、`git -C` を使用する呼び出し、またはコマンド置換を含む呼び出しは、サンドボックス内のままです。除外された git コマンドは、`allowedDomains` にあるホストだけでなく、任意のホストに到達できます。

SSH 経由の単純な `ssh`、`scp`、`rsync` は、[データベースクライアントの項目](#a-database-client-or-other-non-http-tool-fails-to-reach-an-allowed-host)で説明している理由で失敗します。

### コマンドがログインしていないと報告する

`aws`、`gcloud`、`az`、`vault` などのコマンドは、ログインしているにもかかわらず、サンドボックス内で認証情報がないと報告することがあります。サンドボックスは[保存された認証情報をデフォルトで隠す](#credentials-hidden-by-default)ため、再度ログインしても解決しません。macOS では、同じ理由で `gcloud` が `gcloud failed to load` で失敗することがあります。

[ツールの場所](#credentials-hidden-by-default)をユーザー設定の [`filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) に追加してください。これにより、サンドボックス化されたどのコマンドもその場所を読み取れるようになります。組織が [`allowRead` を管理設定に制限している](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly)場合は、管理者に問い合わせてください。コマンドによっては、それ以上の設定や別のエントリが必要です：

* **`gcloud` と `az`**：`gcloud projects list` や `az account show` など、必要なコマンドを [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) に追加します。これにより、それらはユーザーの完全なアクセス権で実行されます。`~/.config/gcloud` や `~/.azure` への書き込みは許可しないでください。サンドボックス化されたコマンドがそこにコードを残し、そのツールが後でそのコードをサンドボックス外で実行する可能性があるためです。
* **ロールを引き受ける、または SSO を使用する AWS プロファイル**：`~/.aws/cli/cache` も作成し、[`filesystem.allowWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowwrite) に追加します。SSO の場合は、`~/.aws/sso/cache` も追加します。これにより、サンドボックス化されたどのコマンドも、キャッシュされた認証情報を置き換えたり、後で `aws` にサンドボックス外のファイルを書き込ませるシンボリックリンクをそこに残したりできるようになります。
* **SSH 鍵ファイルで署名されたコミット**：これらは `No private key found` というメッセージで失敗します。秘密鍵ファイルを `filesystem.allowRead` に追加してください。

コマンドを [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) に追加して、サンドボックス外で実行することもできます。`--profile` または `AWS_PROFILE=` プレフィックスを伴う `aws` コマンドは `aws *` パターンではサンドボックス内のままになるため、`allowRead` と `allowWrite` を使用してください。`git push` については、[SSH 経由の `git` が失敗する](#git-over-ssh-fails-with-the-sandbox-on)を参照してください。

> [!WARNING]
>
> Linux と WSL2 では、サンドボックス化されたコマンドが[隠されたフォルダ](#credentials-hidden-by-default)に書き込んだファイルは、エラーなしで破棄されます。ログインコマンドはサンドボックス外で実行してください。Git リポジトリがそのフォルダ内のファイルを追跡している場合、サンドボックス化された `git` はそれらを削除済みとして表示し、`git commit -a` はその削除をコミットします。

### GPG 署名付きコミットが `No secret key` で失敗する

`~/.gnupg` が[デフォルトで隠されている](#credentials-hidden-by-default)ため、GPG 署名付きコミットは `gpg: signing failed: No secret key` で失敗することがあります。コミットはサンドボックス外で行ってください。自分のターミナルで `git commit` を実行するか、Claude が[サンドボックス外での再試行](#the-unsandboxed-retry-escape-hatch)を提案した場合はそれを承認してください。

### データベースクライアントやその他の非 HTTP ツールが許可されたホストに到達できない

プロキシの環境変数を無視するツールは、`allowedDomains` にあるホストであっても、サンドボックス内から接続できません。サンドボックス化されたコマンドには[ネットワークへの直接の経路がない](#network-isolation)ため、独自に接続を開くツールは失敗します。ほとんどのデータベースドライバー、単純な `ssh`、UDP を使用するツールはこのように動作します。

失敗はネットワークエラーまたは名前解決エラーのように見えます：

* **macOS**：`Operation not permitted`、または `Could not resolve host` などの名前解決エラー
* **Linux と WSL2**：`Network is unreachable`、または `Temporary failure in name resolution` などの名前解決エラー

プロキシを使用するツールは、ホストが許可されていない場合に異なる形で失敗します。ネットワークのプロンプトが表示されるか、ツールがプロキシから `403` レスポンスを受け取ります。

ツールが接続できるようにするには、それを必要とするコマンドを [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) でサンドボックス外で実行してください。この例では 1 つのスクリプトを除外し、[ask ルール](https://code.claude.com/docs/ja/permissions.md)を追加して、実行ごとに承認するようにしています：

```json theme={null}
{
  "sandbox": {
    "excludedCommands": ["python scripts/load_orders.py *"]
  },
  "permissions": {
    "ask": ["Bash(python scripts/load_orders.py *)"]
  }
}
```

スクリプトはユーザーの完全なアクセス権で実行され、Claude は作業ディレクトリ内にあるスクリプトを編集できるため、プロンプトが表示されたらスクリプトを確認してください。

### コマンドが localhost 上のサーバーに到達できない

デフォルトでは、サンドボックス化されたコマンドは、開発サーバーやコンテナ内のデータベースなど、マシン上でサンドボックス外で実行されているサーバーに直接接続できません。変更できる内容はプラットフォームによって異なります：

* **macOS**：[`network.allowLocalBinding`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowlocalbinding) を `true` に設定します。これにより、サンドボックス化されたコマンドはネットワークポートでリッスンし、localhost の任意のポートに接続できるようになります。これには、そこでリッスンしている他のすべてのサービスが含まれます。その結果、認証を必要としない localhost サービス（デバッガーなど）がサンドボックス外でコマンドの代わりに動作できるようになり、非ループバックアドレスでリッスンするコマンドは他のマシンからの接続を受け入れます
* **Linux と WSL2**：サンドボックス化されたコマンドの `localhost` はそのコマンド専用です。コマンドはポートでリッスンでき、自身が起動したサーバーに到達できます。`localhost` または `127.0.0.1` への直接接続はホスト上のサーバーには到達せず、`allowLocalBinding` は効果がありません。ホストのサーバーを必要とするコマンドは、[`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) でサンドボックス外で実行してください。そこではファイルシステムやネットワークの制限はありません。サンドボックスプロキシを経由する接続については、[ローカルアドレスに解決されるホスト名](#hostnames-that-resolve-to-local-addresses)を参照してください

この例では macOS でこの設定をオンにします：

```json theme={null}
{
  "sandbox": {
    "network": {
      "allowLocalBinding": true
    }
  }
}
```

`localhost` に対する `allowedDomains` エントリはプロキシを経由する接続に適用されるため、直接接続には影響しません。Claude Code はサンドボックス化されたコマンドに `NO_PROXY` を設定し、プロキシ経由ではなく `localhost` に直接接続するようにしています。また、このエントリは、プロキシを使用するコマンドに対して、マシンの localhost のすべてのポートを公開します。`127.0.0.1` を指す開発用ホスト名については、[許可されたホスト名が `resolved to a loopback address` で拒否される](#an-allowed-hostname-is-refused-with-resolved-to-a-loopback-address)を参照してください。

### 許可されたホスト名が `resolved to a loopback address` で拒否される

サンドボックスプロキシは、[ローカルアドレスに解決される](#hostnames-that-resolve-to-local-addresses)許可されたホスト名を拒否します。これは `127.0.0.1` を指す `myapp.test` などの開発用の名前に影響します。コマンドは `403` レスポンスを受け取り、その本文には `Connection to myapp.test blocked: resolved to a loopback address` のようにアドレスの種類が示されます。

名前の解決先の IP アドレスをホスト名と並べて `allowedDomains` に追加し、それぞれにサーバーがリッスンするポートを指定してください：

```json theme={null}
{
  "sandbox": {
    "network": {
      "allowedDomains": ["myapp.test:3000", "127.0.0.1:3000"]
    }
  }
}
```

ポートを指定しない IP アドレスのエントリでは、サンドボックス化されたコマンドがそのアドレスでリッスンしているすべてのサービスに到達できるようになります。

v2.1.284 より前では、プロキシは許可されたホスト名がどのアドレスに解決されても接続していました。

### コマンドが `Sandbox is required` で拒否される

[`sandbox.failIfUnavailable`](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable) でサンドボックスを必須にしていて、Claude Code の起動後にサンドボックスが次のいずれかの形で失敗した場合、Claude が実行するサンドボックス化された各コマンドは、示されたメッセージとともに拒否されます。セッションは実行を続け、拒否されたコマンドがサンドボックス外で実行されることはありません：

* **`Sandbox is required but failed to initialize: <reason>`**：Claude Code は起動しましたが、その後サンドボックスの初期化に失敗しました。メッセージに示された手順（`Restart to retry.` または `Fix the sandbox settings to retry`）に従ってください。
* **`Sandbox is required (sandbox.failIfUnavailable) and stopped being available in this session: <reason>`**：Linux または WSL2 で、サンドボックスは起動しましたが、その後 Claude Code が依存関係の不足を検出しました。理由に示された問題を修正し（[不足している依存関係のインストール](#set-up-linux-and-wsl2)など）、Claude Code を再起動してください。

除外されたコマンドとユーザーが自分で入力したコマンドは引き続き実行され、Claude は拒否されたコマンドをサンドボックス外で再試行できません：

* **除外されたコマンド**：[`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) エントリに一致するコマンドは、引き続きサンドボックス外で実行されます。そのようなコマンドが作業ディレクトリ外の [`filesystem.allowWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowwrite) パスに書き込む場合、その書き込みは通常の権限フローを経由します。[管理者必須のサンドボックス](#repository-settings-under-an-admin-required-sandbox)の下では、Claude Code はリポジトリの設定からのエントリを無視します
* **[`!` シェルモードのプロンプト](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)で入力したコマンド**：引き続きサンドボックス外で実行されます。[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)では、これらも拒否されます
* **サンドボックス外での再試行**：Claude Code は[サンドボックス外での再試行](#the-unsandboxed-retry-escape-hatch)の `dangerouslyDisableSandbox` パラメータを無視します

`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` が設定された Linux セッションでは、すべてのコマンドがサンドボックス内で実行されるため、除外されたコマンドやユーザーが入力したコマンドも拒否されます。

### `/sandbox` が `Sandbox settings can't be changed here` で失敗する

`sandbox.enabled`、`sandbox.autoAllowBashIfSandboxed`、または `sandbox.allowUnsandboxedCommands` がローカルより上位の[設定レベル](https://code.claude.com/docs/ja/settings.md#settings-precedence)で設定されている場合、`/sandbox` は `Sandbox settings can't be changed here. Higher-priority settings override them.` を出力し、パネルは閉じたままになります。パネルは選択内容を `.claude/settings.local.json` に保存しますが、そこに保存された値は上位のレベルを上書きできません。

管理設定と `--settings` はローカル設定より優先されます。このセッションでどれが読み込まれたかを確認するには、`/status` を実行して `Setting sources` 行を確認してください：

* **`Command line arguments`**：[`--settings`](https://code.claude.com/docs/ja/settings#change-a-setting-for-one-session) を指定して Claude Code を起動した場合は、渡したファイルまたは JSON がこれらのキーのいずれかを設定しているか確認してください。設定している場合は、そこで値を変更するか、これらのキーを含めずに Claude Code を再起動してください。
* **`Enterprise managed settings`**：組織の管理設定が読み込まれています。それらがこれらのキーのいずれかを設定している場合、そのキーは `/sandbox` からも、ユーザーが管理するどの設定ファイルからも変更できないため、管理者に問い合わせてください。

### `/sandbox` が `Sandbox settings not changed` を出力する

この行は、`/sandbox` がパネルで行った選択をプロジェクトの `.claude/settings.local.json` に保存できなかったことを意味します：

```text theme={null}
✗ Sandbox settings not changed: /home/you/project/.claude/settings.local.json couldn't be updated (EACCES). Start Claude Code in a project directory you can write to.
```

括弧内の理由が `EACCES`、`EPERM`、または `EROFS` の場合は、書き込み可能なプロジェクトフォルダで Claude Code を起動し、そのセッションで `/sandbox` を再度実行してください。理由が `Invalid JSON syntax in settings file` で始まる場合は、プロジェクトの `.claude/settings.local.json` 内の JSON を修正してから、`/sandbox` を再度実行してください。

書き込み可能なプロジェクトフォルダを利用できない場合は、代わりにユーザー設定からサンドボックスをオンにしてください。`~/.claude/settings.json` に次を追加します：

```json theme={null}
{
  "sandbox": {
    "enabled": true
  }
}
```

これにより[通常の権限モード](#sandbox-modes)がオンになります。自動許可モードにするには、[`sandbox.autoAllowBashIfSandboxed`](https://code.claude.com/docs/ja/settings-reference#sandbox-autoallowbashifsandboxed) も `true` に設定してください。この変更は、実行中のセッションで Claude が次にシェルコマンドを実行した時点で有効になり、その後 `/sandbox` の **Mode** タブに有効なモードが表示されます。

## 制限事項

サンドボックス化はリスクを軽減しますが、完全な分離境界ではありません。ハードセキュリティ制御として依存する前に、以下の制限事項を確認してください。

### セキュリティ上の制限

* **ネットワークフィルタリング**：サンドボックスは、プロセスが接続できるドメインを制限します。デフォルトでは、組み込みプロキシは発信トラフィックの TLS を終端または検査しないため、暗号化された接続の内容は検査されません。実験的な [`network.tlsTerminate`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-tlsterminate) 設定は、[`mask` 認証情報置換](#mask-credentials)のためにプロキシで TLS を終了しますが、コンテンツフィルタリングは追加しません。ポリシーで許可されるのは信頼できるドメインのみであることを確認する責任があります。

> [!WARNING]
>
> `github.com` などの広いドメインを許可すると、データ流出のパスが作成される可能性があります。プロキシは TLS を検査せずにクライアント提供のホスト名から許可決定を行うため、サンドボックス内で実行されるコードは [ドメインフロンティング](https://en.wikipedia.org/wiki/Domain_fronting)または同様の技術を使用して許可リスト外のホストに到達する可能性があります。脅威モデルがより強力な保証を必要とする場合は、TLS を終了してトラフィックを検査し、CA 証明書をサンドボックス内にインストールする [カスタムプロキシ](#custom-proxy-configuration)を設定してください。より強力な TLS 対応ネットワーク分離は開発の活発な領域です。

* **Unix ソケットを通じた権限昇格**：`allowUnixSockets` 設定は、サンドボックスバイパスにつながる可能性のあるシステムサービスへのアクセスを不注意に付与する可能性があります。たとえば、`/var/run/docker.sock` へのアクセスを許可すると、Docker ソケットを通じてホストシステムへのアクセスが効果的に付与されます。サンドボックスを通じて許可する Unix ソケットを慎重に検討してください。
* **ファイルシステム権限昇格**：過度に広いファイルシステム書き込み権限は権限昇格攻撃を有効にする可能性があります。`$PATH` の実行可能ファイルを含むディレクトリ、システム設定ディレクトリ、またはユーザーシェル設定ファイル（`.bashrc` または `.zshrc`）への書き込みを許可すると、他のユーザーまたはシステムプロセスがこれらのファイルにアクセスするときに異なるセキュリティコンテキストでコード実行につながる可能性があります。
* **Linux サンドボックス強度**：Linux 実装は強力なファイルシステムとネットワーク分離を提供しますが、特権付き名前空間のない Docker 環境内で動作できるようにする `enableWeakerNestedSandbox` モードが含まれています。このオプションはセキュリティを大幅に弱め、追加の分離が別の方法で実施される場合にのみ使用する必要があります。
* **macOS での Apple Events**：macOS サンドボックスはデフォルトで Apple Events をブロックします。`allowAppleEvents` 設定はこの制限を解除して、`open` や `osascript` などのツールが動作するようにしますが、コード実行分離を削除します。サンドボックス化されたコマンドは、ユーザープロンプトなしで他のアプリケーションをサンドボックス化されていない状態で起動でき、実行中のアプリケーションに AppleScript コマンドを送信できます。これはアプリごとの macOS オートメーション同意プロンプト（TCC）の対象です。これはユーザー、管理、または CLI 設定からのみ有効です。プロジェクト設定では有効にできません。
* **macOS での Mach および XPC サービス**：サンドボックス化されたコマンドは、[`network.allowMachLookup`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmachlookup) に列挙した各サービスにサンドボックスの外へ出てアクセスでき、それらのサービスがそのコマンドのために行う処理はサンドボックスによって制限されません。
* **Linux および WSL2 でのユーザー名前空間**：デフォルトでは、サンドボックス化されたコマンドはユーザー名前空間を作成できません。[`allowNestedUserNamespaces`](https://code.claude.com/docs/ja/settings-reference#sandbox-allownestedusernamespaces) を `true` に設定すると、セキュリティ境界をオフにすることになり、サンドボックス化されたコマンドのコードがサンドボックス外で実行される可能性があります。この設定をオンにする前に、[Linux のサンドボックス内で Chromium または rootless Podman が失敗する](#chromium-or-rootless-podman-fails-inside-the-sandbox-on-linux)の警告を確認してください。

### スコープ

サンドボックスはシェルコマンドとその子プロセスを分離します。サンドボックスの対象外となるツールとヘルパープロセスは、[サンドボックス外で実行されるもの](#what-runs-outside-the-sandbox)に記載されています。コンピュータ使用とサブエージェントとサンドボックスの関係は次のとおりです。

* **コンピュータ使用**：Claude がアプリを開いてスクリーンを制御する場合、分離された環境ではなく実際のデスクトップで実行されます。アプリごとの権限プロンプトが各アプリケーションをゲートします。[CLI でのコンピュータ使用](https://code.claude.com/docs/ja/computer-use.md)または [Desktop でのコンピュータ使用](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer)を参照してください。
* **サブエージェント**：[subagents](https://code.claude.com/docs/ja/sub-agents.md)は親セッションと同じプロセスで実行され、同じサンドボックス設定を使用します。親セッションでサンドボックス化が有効な場合、サブエージェント内の Bash コマンドはサンドボックス化されます。
* **バックグラウンドセッション**：[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)は独自のプロセスで実行され、[その設定](https://code.claude.com/docs/ja/agent-view.md#settings-and-provider)でサンドボックス化が有効になっている場合、その Bash コマンドはサンドボックス化されます。
* **プロセス全体を囲む境界**：[サンドボックス外で実行されるもの](#what-runs-outside-the-sandbox)に記載されたプロセスも境界の内側に置くには、承認したホストに限定したネットワーク許可リストを指定して [sandbox runtime](https://code.claude.com/docs/ja/sandbox-environments.md#sandbox-runtime) 内で Claude Code（ローカルモード）を実行するか、ファイアウォールスクリプトを備えた [dev container](https://code.claude.com/docs/ja/devcontainer.md) 内で実行します。バックグラウンドサービスとそれがホストするセッションについては、[企業ランチャーの背後で Claude Code を実行する](https://code.claude.com/docs/ja/corporate-launcher.md)を参照してください。
* **Mod**：[mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) は Claude Code 内で独自のコードを実行するプラグインであり、mod が起動するプロセスはサンドボックス外で実行されます。[mod がアクセスできる範囲](https://code.claude.com/docs/ja/plugins/mods/overview.md#what-a-mod-can-reach)を参照してください。

> [!WARNING]
>
> 効果的なサンドボックス化にはファイルシステムとネットワークの両方の分離が必要です。ネットワーク分離がない場合、侵害されたエージェントは SSH キーなどの機密ファイルを流出させる可能性があります。ファイルシステム分離がない場合、それが制限の緩いポリシーによるものであれ、[ファイルシステムレイヤーを無効化](#disable-filesystem-isolation)したことによるものであれ、侵害されたエージェントはシステムリソースにバックドアを仕掛けてネットワークアクセスを取得する可能性があります。デフォルトを広げるときは、`allowWrite` パス、広い `allowedDomains` エントリ、または `excludedCommands` 例外が反対側の制限を元に戻さないことを確認してください。

## 関連項目

* [Sandbox environments](https://code.claude.com/docs/ja/sandbox-environments.md)：組み込みサンドボックスと dev コンテナ、コンテナ、VM を比較する
* [Security](https://code.claude.com/docs/ja/security.md)：セキュリティ機能とベストプラクティス
* [Permissions](https://code.claude.com/docs/ja/permissions.md)：許可設定とアクセス制御
* [All settings](https://code.claude.com/docs/ja/settings-reference.md)：すべての設定キー
* [CLI reference](https://code.claude.com/docs/ja/cli-reference.md)：コマンドラインオプション
