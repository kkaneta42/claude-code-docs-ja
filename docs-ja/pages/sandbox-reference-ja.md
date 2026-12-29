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

# Bash サンドボックス化リファレンス

> Bash サンドボックス化のリファレンス：デフォルトのアクセス、サンドボックス外で実行されるもの、権限モード別の新しいホストの扱い、サンドボックス設定のための設定ファイル。

Bash サンドボックス化は Claude Code の機能で、Claude が実行するシェルコマンドがファイルを書き込める場所と接続できるネットワークホストを、オペレーティングシステムが制限します。このページでは、サンドボックス化されたコマンドがアクセスできる対象、サンドボックス外で実行されるもの、そして引き続き権限モードが判断するリクエストを一覧にまとめます。サンドボックス化の仕組みについては [Bash サンドボックス化の概要](https://code.claude.com/docs/ja/sandboxing.md)で、各設定については[設定リファレンス](https://code.claude.com/docs/ja/settings-reference.md#sandbox-settings)で説明しています。

## サンドボックス化されたコマンドがアクセスできる対象

以下のセクションでは、サンドボックス化されたコマンドがデフォルトで書き込み、読み取り、接続できる対象と、そのアクセスを変更する権限設定を一覧にまとめます。

### サンドボックス化されたコマンドのデフォルトのアクセス

次の表は、サンドボックス設定を変更する前に、サンドボックス化されたコマンドがアクセスできる対象を示しています。

| コマンドが扱う対象 | デフォルトでアクセスできる範囲 |
| :- | :- |
| ファイルの書き込み | [作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)、`$TMPDIR` の一時フォルダー、および[その他の一部のフォルダー](https://code.claude.com/docs/ja/settings-reference.md#sandbox-filesystem) |
| ファイルの読み取り | Claude Code を実行しているコンピューター上でユーザーが読み取れるほとんどのファイル。`~/.npmrc` や `~/.kube/config` などの認証情報ファイルも含まれます。[一般的な認証情報の保存場所の一部は非表示になります](#credentials-hidden-by-default) |
| 環境変数 | Claude Code の環境。エクスポートしている場合は `GITHUB_TOKEN` などのシークレットも含まれます |
| ネットワーク | [許可リスト](https://code.claude.com/docs/ja/sandbox-setup.md#network-isolation)にあるホスト。許可リストは最初は空です |

ホストとは、`example.com` のようにドメインで名前が付けられた Web サイトまたはサーバーです。その他のホストについては、確認を求められるか、コマンドが接続するか、ブロックされるかを[権限モードが判断します](#hosts-outside-your-allowed-domains)。

[Bash サンドボックス化をセットアップする](https://code.claude.com/docs/ja/sandbox-setup.md#configure-sandboxing)では、その他のフォルダーやホストを許可する方法、または認証情報へのアクセスを拒否する方法を説明しています。

### デフォルトで非表示になる認証情報

macOS、Linux、WSL2 では、サンドボックスはデフォルトで、サンドボックス化されたコマンドからこれらの認証情報の保存場所を非表示にします。これには[セルフホストランナー](https://code.claude.com/docs/ja/self-hosted-environments)上のサンドボックス化されたコマンドも含まれます。Claude Code v2.1.341 以降が必要です。[Claude Desktop の一部のセッション](#hidden-credentials-in-claude-desktop)では、これらの場所は読み取り可能なままになります。

| 認証情報 | 非表示になる場所 |
| :- | :- |
| SSH | `~/.ssh`（`known_hosts`、`allowed_signers`、および最大 100 個の `*.pub` ファイルを除く） |
| AWS | `~/.aws` |
| Google Cloud | `~/.config/gcloud` |
| Azure | `~/.azure` |
| Okta | `~/.okta` |
| Vault | `~/.vault-token` |
| Terraform | `~/.terraform.d/credentials.tfrc.json` と `~/.terraformrc` |
| GnuPG | `~/.gnupg` |
| Claude Code | サインイントークンのファイル |

> [!WARNING]
>
> このリストはサンドボックス化されたコマンドにのみ適用されます。Claude の Read ツール、サンドボックス外での再試行、および[サンドボックス外で実行されるその他のもの](#what-runs-outside-the-sandbox)は、引き続きこれらの場所を読み取れます。Read ツールをブロックするには、`Read(~/.aws/**)` のような[拒否ルール](https://code.claude.com/docs/ja/permissions.md)を追加してください。
>
> [ファイルシステムの分離を無効にした](https://code.claude.com/docs/ja/settings-reference.md#sandbox-filesystem-disabled)場合、または Linux と WSL2 で [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/ja/env-vars#what-the-subprocess-environment-scrub-removes) を設定した場合、このリストは適用されません。また、ある場所の内部で Claude Code を起動した場合や、`filesystem.allowWrite` や `--add-dir` などでその場所への書き込みアクセスを付与した場合も、その場所は読み取り可能になります。Linux と WSL2 では、コマンドの開始後に作成または置き換えられた場所を、そのコマンドが読み取れることがあります。

npm、GitHub CLI、HTTPS 経由の Git、Docker、Kubernetes の認証情報は、日常的なコマンドが使用するため、読み取り可能なままです。環境変数、macOS のキーチェーン、`~/.claude.json` に保存された API キー、およびその他の場所に保存された認証情報は対象外です。WSL2 では、Windows プロファイル内の認証情報も対象外です。別のファイルや環境変数を保護するには、[独自のエントリを追加](https://code.claude.com/docs/ja/sandbox-setup.md#protect-credentials)してください。

サンドボックス化されたコマンドが特定の場所を再び読み取れるようにするには、ユーザー設定の [`filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) にその正確なパスを追加します。リスト全体をオフにするには、同じファイルで [`sandbox.credentials.preset`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-preset) を `"none"` に設定します。組織が [`allowRead` を管理設定に制限している](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly)場合は、管理者に変更を依頼してください。信頼しているリポジトリは、フック、MCP サーバー、その他[サンドボックス外で実行される](#what-runs-outside-the-sandbox)あらゆるものを通じて、引き続きこれらの場所を読み取れます。

### Claude Desktop で非表示になる認証情報

Claude Desktop の **Code** タブの一部のセッションでは、[`sandbox.credentials.preset`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-preset) を `"standard"` に設定していても、サンドボックス化されたコマンドが[デフォルトで非表示になる認証情報の保存場所](#credentials-hidden-by-default)を読み取れます。

どの Desktop セッションでこれらの場所が非表示になるかは変わる可能性があるため、サンドボックス化されたコマンドがすでに動作している場合でも、非表示にしたい場所や読み取り可能にしたい場所はそれぞれ設定してください。Desktop とターミナルの両方のセッションで、サンドボックス化されたコマンドが読み取れる対象を選ぶには、セッションを実行するマシン上の `~/.claude/settings.json` を編集します。

* **場所を非表示にするには**：[`sandbox.credentials.files`](https://code.claude.com/docs/ja/sandbox-setup#protect-credentials) に、`~/.aws` や `~/.claude/.credentials.json` など、そのパスの `deny` エントリを追加します
* **セッションがデフォルトで非表示にする場所をコマンドが読み取れるようにするには**：[`sandbox.filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) にその正確なパスを追加します。組織が [`allowRead` を管理設定に制限している](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly)場合は、管理者にエントリの追加を依頼してください。

管理者の場合は、管理設定を追加する前に、[Desktop が渡すポリシーを Claude Code が適用するタイミング](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)を確認してください。[最優先の管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)が [`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior) を `"merge"` に設定している場合を除き、Claude Code はそのポリシーを破棄することがあり、Desktop だけがサンドボックスをオンにしていた場合はサンドボックスがオフになります。Windows で管理設定ファイルを作成すると、[許可する](https://code.claude.com/docs/ja/admin-setup.md#wsl-sessions-in-claude-code-desktop)までユーザーは WSL セッションも使えなくなります。

### 作業ディレクトリ外の読み取りをブロックする

サンドボックス化されたコマンドは、デフォルトでホームフォルダー内のファイルを読み取れます。この読み取りを制限するには、[設定ファイル](#settings-files-for-sandbox-settings)で [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-blockreadsoutsideworkingdirectories) キーを `true` に設定します。Claude Code v2.1.257 以降が必要です。

このキーは、サンドボックス化されたコマンドがホームフォルダーや `/mnt` などの一般的なマウントポイントで読み取れる対象を制限します。それでも、[作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)や、Git と Claude Code が必要とする一部のファイルは読み取れます。Read や Grep などの Claude のファイルツールも、作業ディレクトリ外のほとんどの読み取りを拒否します。設定リファレンスでは、[読み取り可能なままのものと、ブロックがサンドボックス化されたコマンドに適用されない場合](https://code.claude.com/docs/ja/settings-reference.md#sandboxed-commands-under-the-block)を一覧にまとめています。

### サンドボックス化された書き込みが失敗する可能性のある設定ファイル

サンドボックス化されたコマンドによる一部の設定ファイルへの書き込みは、作業ディレクトリ内であっても失敗することがあります。このようなファイルには、`.claude` の設定ファイル、`.mcp.json`、`.git/hooks`、`.git/config`、`.zshrc`、`.vscode`、`.idea`、および `~/.claude` の大部分が含まれます。たとえば、`git config user.name "Your Name"` は `.git/config` に書き込むため、失敗することがあります。これらの設定ファイルは、Claude Code の外で自分で編集してください。

セッションのその他のパスを確認するには、`/sandbox` を実行し、**Config** タブの **Writes denied** 行を確認します。

### サンドボックスのアクセスを変更する権限ルール

Claude Code は、[設定ファイル](#settings-files-for-sandbox-settings)にある次の[権限ルール](https://code.claude.com/docs/ja/permissions.md)をサンドボックス化されたコマンドに適用できます。

* **ドメイン**：`WebFetch(domain:host)` の許可ルールと拒否ルール。ネットワークの権限プロンプトで **Yes, and don't ask again** オプションを選ぶと、この許可ルールが 1 つ追加されます。
* **書き込みパス**：`Edit(path)` の許可ルールと拒否ルール
* **読み取りパス**：`Read(path)` の拒否ルール

サンドボックス化では `example.*` のようなドメインのワイルドカードは無視されるため、ドメインには正確なホストまたは `*.example.com` を使用してください。パスのワイルドカードについては、[サンドボックスのパスでワイルドカードが機能する場所](https://code.claude.com/docs/ja/settings-reference.md#where-wildcards-work-in-sandbox-paths)を確認してください。

### サンドボックスのネットワークプロキシ

デフォルトでは、オペレーティングシステムがサンドボックス化されたコマンドの直接のネットワーク接続をブロックするため、コマンドはコンピューター上のサンドボックスのネットワークプロキシを経由して接続します。プロキシは、許可されたドメインと拒否されたドメインに照らして各ホストをチェックします。

ほとんどのデータベースドライバーは `HTTPS_PROXY` などのプロキシの環境変数を無視するため、許可したホストに対しても接続に失敗します。[Bash サンドボックス化のトラブルシューティング](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#tools-that-ignore-the-proxy)では、このようなプログラムを実行する方法を説明しています。

> [!WARNING]
>
> プロキシはホスト名をチェックするため、[ドメインフロンティング](https://code.claude.com/docs/ja/agent-sdk/secure-deployment.md#sandbox-runtime)の余地が残る可能性があります。

## サンドボックス外で実行されるもの

サンドボックス化の対象は、Claude が Bash、PowerShell、Monitor ツールで実行するシェルコマンドと、それらのコマンドが起動するプログラムです。Read、Edit、Write、WebFetch、WebSearch などの Claude のファイルツールと Web ツールは、サンドボックス外で実行され、[権限ルール](https://code.claude.com/docs/ja/permissions.md)に従います。Claude が[コンピューター使用](https://code.claude.com/docs/ja/computer-use.md)を通じて操作するアプリもサンドボックス化されずに実行され、Claude Code が [worktree](https://code.claude.com/docs/ja/worktrees.md) などの機能のために実行する git コマンドも同様です。

Claude Code で設定されたプログラムは、ユーザーがコンピューター上で持つのと同じアクセス権で実行される可能性があります。たとえば次のものです。

* コマンド[フック](https://code.claude.com/docs/ja/hooks.md)
* ローカルの [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)
* [プラグイン](https://code.claude.com/docs/ja/plugins/security.md#understand-what-a-plugin-can-do)の LSP サーバーとモニター
* [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md#what-a-mod-can-reach)
* [ステータスライン](https://code.claude.com/docs/ja/statusline.md)のコマンドと [`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) スクリプト

シェルコマンドもサンドボックス化されずに実行されることがあります。たとえば次のものです。

* [除外](https://code.claude.com/docs/ja/sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands)したコマンド
* Claude が[サンドボックス外で再試行](https://code.claude.com/docs/ja/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)するコマンド
* [Claude Code のプロンプトで `!` の後に](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)入力したコマンド
* [サンドボックス化の起動に失敗した](https://code.claude.com/docs/ja/sandbox-setup.md#require-a-working-sandbox)ときに Claude が実行するコマンド

サンドボックス外で実行されるツールとコマンドを制限するには、ネットワークの許可リストを設定した[コンテナーまたは仮想マシン](https://code.claude.com/docs/ja/sandbox-environments.md)内で Claude Code（ローカルモード）を実行してください。

### サンドボックス内で書き込まれた Git データ

サンドボックス化されたコマンドは、リポジトリの `.git` フォルダーの一部に書き込めます。そこに悪意のあるファイルが仕込まれると、次にユーザー、Claude Code、または CI が git を実行したときに、git がサンドボックス外でファイルを書き込んだりプログラムを実行したりする可能性があります。

このリスクを下げるには、[通常の権限](https://code.claude.com/docs/ja/sandbox-setup.md#sandbox-modes)サンドボックスモードで [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を使用するか、`.git` フォルダーへの[書き込みをブロック](https://code.claude.com/docs/ja/settings-reference.md#sandbox-filesystem-denywrite)してください。リンクされた worktree では、メインリポジトリの `.git` フォルダーをブロックします。書き込みをブロックすると、`git commit` など書き込みを行う git コマンドはサンドボックス内で失敗します。

## サンドボックス化がオンのときの承認

以下のセクションでは、引き続き[権限モード](https://code.claude.com/docs/ja/permission-modes.md)が判断するリクエストと、[自動許可](https://code.claude.com/docs/ja/sandbox-setup.md#auto-allow-mode)がオンでも確認を求められることがあるコマンドを一覧にまとめます。

### 権限モード別の新しいホストとサンドボックス化されないコマンドの扱い

サンドボックス化がオンの間も、許可していないホストにコマンドが接続しようとしたときは、権限モードが判断します。また、失敗後など、Claude がサンドボックス化せずにコマンドを実行する許可を求めたときも、権限モードが判断します。拒否されたドメイン、`strictAllowlist` 設定、または管理設定の `allowManagedDomainsOnly` 設定によって、権限モードが判断する前に[ホストが拒否される](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#connection-blocked-by-network-allowlist)ことがあります。

次の表は、両方の[サンドボックスモード](https://code.claude.com/docs/ja/sandbox-setup.md#sandbox-modes)で、許可されたドメインのリストが空の場合も含め、各権限モードが両方のリクエストをどう扱うかを示しています。

| 権限モード | 許可していないホスト | 承認が必要なサンドボックス化されないコマンド |
| :- | :- | :- |
| 手動、`acceptEdits` | 確認を求められます | 確認を求められます |
| `auto` | Claude はコマンドの `allowed_domains` パラメーターでホストを指定し、[分類器](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)がコマンドとともに確認できるようにします。Claude が指定しなかったホストはブロックされることがあります | [どのモードでも自動承認されないアクション](https://code.claude.com/docs/ja/permission-modes.md#actions-no-mode-auto-approves)を除き、分類器が判断します |
| `plan` | `bypassPermissions` モードが利用可能な場合、コマンドは接続できます。それ以外の場合は、確認を求められます | [plan モードでのコマンドの扱い](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)を参照してください |
| `dontAsk` | ブロックされます | 拒否されます |
| `bypassPermissions` | コマンドは確認なしで接続します | [どのモードでも自動承認されないアクション](https://code.claude.com/docs/ja/permission-modes.md#actions-no-mode-auto-approves)を除き、コマンドは確認なしで実行できます |

一部のサンドボックス化されないコマンドは、承認を省略できます。たとえば次のものです。

* `Bash(curl *)` のような許可ルールに一致する、サンドボックス外での再試行と[除外されたコマンド](https://code.claude.com/docs/ja/sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands)
* 読み取り専用の除外されたコマンド
* `acceptEdits` モードでの、`mkdir` や `touch` などの除外されたファイルシステムコマンド

### 自動許可がオンでも確認を求められることがあるコマンド

[自動許可](https://code.claude.com/docs/ja/sandbox-setup.md#auto-allow-mode)がオンの場合、Claude Code はサンドボックス化されたほとんどの Bash コマンドを確認なしで承認します。それでも Claude Code は、サンドボックス化されたコマンドについて確認を求めたりブロックしたりすることがあります。たとえば次のものです。

* [Bash の拒否ルール](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits)、または `Bash(git push *)` のような[確認ルール](https://code.claude.com/docs/ja/permissions.md#how-permissions-interact-with-sandboxing)に一致するコマンド
* [`Read` または `Edit` の拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)の対象となるパスを指定する一部のコマンド（そのパスが [`allowRead` リスト](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread)にある場合も含む）。Claude Code v2.1.345 以降が必要です
* 認識された[重要なパス](https://code.claude.com/docs/ja/permission-modes.md#which-paths-are-critical)に対するトップレベルの `rm` または `rmdir` コマンド
* PowerShell コマンドと一部の Monitor コマンド
* [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)または [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)でのコマンド
* `FOO=bar npm test` のように、最初に変数を設定するコマンド

## サンドボックス設定のための設定ファイル

サンドボックス設定は、次のいずれかのファイルに追加します。どのファイルに追加するかによって、設定がすべてのプロジェクトに適用されるか、1 つのプロジェクトに適用されるかが決まります。

* **`~/.claude/settings.json`**：すべてのプロジェクトに適用されます。
* **`.claude/settings.local.json`**：1 つのプロジェクトに適用されます。管理設定で `allowManagedDomainsOnly` が `true` に設定されている場合や `allowUnsandboxedCommands` が `false` に設定されている場合など、Claude Code は[このファイルのエントリを無視することがあります](https://code.claude.com/docs/ja/sandbox-admin-config.md#repository-settings-under-an-admin-required-sandbox)。[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#settings-and-provider)は、実行されているフォルダーから設定を読み取ります。

## 関連リソース

以下のページでは、Bash サンドボックス化、そのセットアップ、およびエラーについて説明しています。

* [Bash サンドボックス化の概要](https://code.claude.com/docs/ja/sandboxing.md)：サンドボックス化とは何か、および権限とどのように連携するか
* [Bash サンドボックス化をセットアップする](https://code.claude.com/docs/ja/sandbox-setup.md)：サンドボックス化をオンにし、フォルダー、ホスト、プログラムを許可する
* [Bash サンドボックス化のトラブルシューティング](https://code.claude.com/docs/ja/sandbox-troubleshooting.md)：特定のエラーメッセージへの対処法
