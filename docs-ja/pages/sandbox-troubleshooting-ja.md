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

# Bash サンドボックス化のトラブルシューティング

> Claude Code でサンドボックス化されたコマンドが失敗する問題を修正します。ブロックされたホスト、git エラー、Bash サンドボックス化の起動エラーなどを扱います。

[Bash サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)をオンにすると、Claude のシェルコマンドはサンドボックス内で実行されます。サンドボックスは、コマンドが書き込める場所と、アクセスできるウェブサイトやサーバー（ホストと呼ばれます）を制限します。

> [!WARNING]
>
> [`sandbox.excludedCommands` 設定](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands)のパターンに一致するコマンドは、サンドボックス化されずに、ユーザーと同じファイルおよびホストへのアクセス権で実行される可能性があるため、パターンは狭く保ってください。

## エラーを見つける

失敗したコマンドのエラーを読むには、`Ctrl+O` を押して[トランスクリプトビューア](https://code.claude.com/docs/ja/interactive-mode.md#transcript-viewer)を開きます。

次の表は、各エラーや症状と対処法を対応付けたものです。

| 表示される内容 | 対処法 |
| :- | :- |
| `CONNECT tunnel failed, response 403`、`Connection blocked by network allowlist`、またはサンドボックスネットワークプロキシからの理由（`host is on the deny list` など） | [ホストを許可する](#connection-blocked-by-network-allowlist) |
| サンドボックス化された Git コマンドが SSH 経由で失敗する、または `Permission denied (publickey)` | [SSH アクセスを確認する](#git-over-ssh-fails) |
| `ssh`、`dig`、またはデータベースクライアントからの `Network is unreachable`、`Could not resolve host`、または `Operation not permitted` | [プログラムをサンドボックス外で実行する](#tools-that-ignore-the-proxy) |
| サンドボックス化されたコマンドが localhost 上のサーバーにアクセスできない | [localhost へのアクセスを修正する](#a-command-fails-to-reach-a-server-on-localhost) |
| `resolved to a loopback address` | [IP アドレスを追加する](#hostnames-that-resolve-to-local-addresses) |
| macOS で `gh`、`gcloud`、または `terraform` が TLS 検証に失敗する | [プログラムをサンドボックス外で実行する](#go-based-clis-fail-tls-verification-on-macos) |
| `aws`、`gcloud`、`az`、または `vault` が認証情報がないと報告する、または `No private key found` | [コマンドに必要な認証情報へのアクセスを開放する](#a-command-says-you-arent-logged-in) |
| `gpg: signing failed: No secret key` | [サンドボックス外でコミットする](#gpg-no-secret-key) |
| `jest` がハングする、または失敗する | `watchman` はサンドボックスと互換性がありません。代わりに `jest --no-watchman` を実行してください。 |
| `docker` コマンドが失敗する | [`docker` をサンドボックス外で実行する](#docker-commands-fail) |
| `No usable sandbox!`、`cannot clone: Operation not permitted`、または `unshare: unshare failed: Operation not permitted` | [ユーザー名前空間のエラーを修正する](#chromium-or-rootless-podman-fails-inside-the-sandbox-on-linux) |
| ファイルの書き込み時に `Read-only file system`、`Device or resource busy`、または `Operation not permitted` | [書き込み先のパスを修正する](#read-only-file-system) |
| `Sandboxed commands can't write through your symlinked home folder` | [実際のパスを追加する](#symlinked-home-directory) |
| `unable to unlink old` | [Claude Code の外で完了させる](#a-git-command-fails-with-unable-to-unlink-old) |
| `could not lock config file .git/config` | [Claude Code の外でコマンドを実行する](#could-not-lock-config-file) |
| `Unable to create '…/index.lock'` | [リポジトリのルートで再起動する](#git-index-lock) |
| 空の読み取り専用ファイルがプロジェクトに現れる | [残ったファイルを削除する](#empty-read-only-files) |
| サンドボックス化されたコマンドの終了後に `HEAD`、`objects`、または `refs` の名前が変更される、または削除される | [エントリを再作成するか名前を変更する](#a-folder-named-objects-or-refs-disappears-after-a-command) |
| `/sandbox` に **Dependencies** タブのみが表示される、または `/status` に `Sandbox not running` と表示される | [原因を修正してから再起動する](#commands-run-unsandboxed) |
| `Ubuntu's AppArmor restriction on user namespaces stops bubblewrap here`、`setting up uid map: Permission denied`、または `loopback: Failed RTM_NEWADDR: Operation not permitted` | [AppArmor の制限を修正する](#apparmor-restriction-stops-bubblewrap) |
| `Can't mount proc on /newroot/proc` | [ネストされたサンドボックスの設定を参照する](#bubblewrap-fails-to-start-inside-a-container) |
| `sandbox required but unavailable` | [原因を修正するか、WSL2 を使用する](#sandbox-required-but-unavailable) |
| `Sandbox is required` | [原因を修正してから再起動する](#commands-refused-with-sandbox-is-required) |
| `Sandboxing is disabled for the rest of this session` | [Claude Code を再起動する](#sandbox-is-enabled-but-failed-to-initialize) |
| `Sandbox settings can't be changed here` または `Sandbox settings are overridden by a higher-priority configuration` | [キーが設定されている場所を確認する](#sandbox-settings-overridden) |
| `Sandboxing needs WSL2` または `Sandboxing requires WSL2` | [WSL2 に移行する](#sandboxing-needs-wsl2) |
| `Sandbox settings not changed` | [JSON またはフォルダを修正する](#sandbox-settings-not-changed) |

> [!NOTE]
>
> 組織が [Bash サンドボックス化を必須にしている](https://code.claude.com/docs/ja/sandbox-admin-config.md#repository-settings-under-an-admin-required-sandbox)場合は、このページの修正内容を `~/.claude/settings.json` に保存してください。Bash サンドボックス化が必須の場合、Claude Code はプロジェクトの `.claude` 設定ファイルに保存された変更を無視することがあります。
>
> [管理設定がロックしている](https://code.claude.com/docs/ja/sandbox-admin-config.md#keep-developers-from-widening-the-policy)設定を変更するには、管理設定を編集する管理者が変更する必要があります。

## サンドボックス化されたコマンドのネットワークエラー

サンドボックス化されたコマンドがホストに接続できない場合は、[ホストを許可した](https://code.claude.com/docs/ja/sandbox-setup.md#network-isolation)かどうか、およびコマンドが実行するプログラムが[サンドボックスネットワークプロキシ](https://code.claude.com/docs/ja/sandbox-reference.md#sandbox-network-proxy)を使用しているかどうかを確認してください。

### `response 403` または `Connection blocked by network allowlist`

サンドボックス化されたコマンドのリクエストが `CONNECT tunnel failed, response 403` で失敗します。

**対処法:**

1. [`sandbox.network.allowedDomains` リスト](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains)に[ホストを追加](https://code.claude.com/docs/ja/sandbox-setup.md#network-isolation)します。
2. それでもリクエストが失敗する場合は、[サンドボックスネットワークプロキシ](https://code.claude.com/docs/ja/sandbox-reference.md#sandbox-network-proxy)がホストを拒否した理由を Claude に尋ねます。

次の表は、プロキシが示す理由ごとの対処法です。

| 理由 | 対処法 |
| :- | :- |
| `host is on the deny list` | [`sandbox.network.deniedDomains` リスト](https://code.claude.com/docs/ja/settings-reference#sandbox-network-denieddomains)からホストを削除するか、そのホストに対する `WebFetch(domain:...)` 拒否ルールを削除します |
| `not in this command's allowed_domains` | auto 権限モードで、[コマンドの `allowed_domains` パラメータにホストを含めてコマンドを再実行する](https://code.claude.com/docs/ja/sandbox-reference#per-command-allowed-domains-in-auto-mode)よう Claude に依頼します |
| `only managed settings can add it` | 管理者が管理設定にホストを追加する必要があります |
| `For AWS STS and IAM the sandbox signs only GetCallerIdentity, because other calls can return credentials it cannot mask` | [その他の STS および IAM の呼び出し](https://code.claude.com/docs/ja/settings-reference.md#sandbox-credentials-awspairs)を許可するには、メッセージに示された STS または IAM のホストを、アクセスキー ID の [`sandbox.credentials.envVars` エントリ](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-envvars)の `injectHosts` リストに追加します。このリストは、許可されたすべてのホストというデフォルトを置き換えるため、`*.amazonaws.com` など、アクセスキーが必要とするその他のホストも含めてください。管理設定がアクセスキー ID をマスクしている場合は、管理者がホストを追加する必要があります |

### サンドボックス化された Git コマンドが SSH 経由で失敗する

**対処法:** 次の点を確認してください。

* **Git ホスト**: ポートを付けずに [`sandbox.network.allowedDomains` リスト](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains)にホストを追加します。`github.com:443` のようなエントリではポート 22 が除外されます。Bitbucket Cloud のリモートが `ssh.bitbucket.org` を使用している場合は、`bitbucket.org` のエントリではカバーされないため、そのホストも追加します。
* **企業プロキシ**: 企業プロキシがポート 22 を許可していることを確認します。
* **SSH キー**: Claude Code v2.1.341 以降では、デフォルトで `~/.ssh` フォルダの大部分が非表示になるため、キーファイルと `~/.ssh/config` ファイル（存在する場合）を `~/.claude/settings.json` の [`sandbox.filesystem.allowRead` リスト](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread)に追加します。これにより、サンドボックス化されたどのコマンドもそのキーを読み取れるようになります。次に、[`sandbox.credentials`](https://code.claude.com/docs/ja/sandbox-setup#protect-credentials) と [`sandbox.filesystem.denyRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-denyread) のエントリを確認し、SSH キーファイルが読み取り可能であることを確かめます。
* **SSH エージェント**: SSH エージェントのソケットはデフォルトでブロックされるため、キーファイルを使用します。

これらを確認しても Git が失敗する場合は、追加した `allowRead` エントリを削除し、次のいずれかの対処法を使用してください。

* **HTTPS リモート**: Claude Code の外のターミナルで HTTPS リモートに切り替えます。
* **サンドボックス化されない Git コマンド**: `git fetch *`、`git pull *`、`git push *` を [`sandbox.excludedCommands` リスト](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands)に追加します。除外された Git コマンドは任意のホストにアクセスできます。`cd` と `git -C` はどちらもコマンドをサンドボックス内にとどめる可能性があるため、これらのコマンドで使用しないよう Claude に指示してください。

### データベースクライアント、`ssh`、または `dig` が許可されたホストにアクセスできない

単体の `ssh`、`dig`、ほとんどのデータベースドライバーなどのプログラムは、[サンドボックスネットワークプロキシ](https://code.claude.com/docs/ja/sandbox-reference.md#sandbox-network-proxy)を無視します。これらのプログラムから許可されたホストへの接続は、`Network is unreachable`、`Could not resolve host`、`Operation not permitted` などのエラーで失敗します。

**対処法:** コマンドに一致するパターンを [`sandbox.excludedCommands` リスト](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands)に追加します。

### サンドボックス化されたコマンドが localhost 上のサーバーにアクセスできない

**対処法:** macOS と、Linux および WSL2 では対処法が異なります。

* **macOS**: [`sandbox.network.allowLocalBinding` 設定](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowlocalbinding)を `true` に設定します。この設定により、サンドボックス化されたコマンドにすべての localhost ポートが開放されます。
* **Linux および WSL2**: コマンドのパターンを [`sandbox.excludedCommands` リスト](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands)に追加します。サンドボックス化された各コマンドは、コンピューターの localhost とは別の localhost を持ちます。

### `resolved to a loopback address`

[サンドボックスネットワークプロキシ](https://code.claude.com/docs/ja/sandbox-reference.md#sandbox-network-proxy)が、自分のコンピューターを指す許可済みのホスト名を拒否しました。

**対処法:** [`sandbox.network.allowedDomains` リスト](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains)で、ホスト名と並べてそのホスト名の IP アドレスとポートを追加します（例: `["myapp.test:3000", "127.0.0.1:3000"]`）。

## サンドボックス化されたコマンドで失敗するプログラム

`gh`、`docker`、Chromium などの一部のプログラムは、Bash サンドボックス化がデフォルトでブロックするアクセスを必要とします。

### macOS で `gh`、`gcloud`、または `terraform` が TLS 検証に失敗する

macOS では、`gh`、`gcloud`、`terraform` などのプログラムが TLS 検証に失敗することがあります。デフォルトでは、Bash サンドボックス化は TLS 証明書を検証する macOS のサービスへのアクセスをブロックします。

**対処法:** `gh *` のようなパターンを [`sandbox.excludedCommands` リスト](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands)に追加し、プログラムをサンドボックス外で実行します。カスタムの TLS プロキシと認証局を使用している場合は、[`sandbox.enableWeakerNetworkIsolation` 設定](https://code.claude.com/docs/ja/settings-reference#sandbox-enableweakernetworkisolation)を参照してください。この設定により、そのサービスを経由してデータが外部に送信される可能性があります。

### コマンドがログインしていないと報告する

`aws`、`gcloud`、`az`、`vault` などのコマンドは、ログインしているにもかかわらず、サンドボックス内では認証情報がないと報告することがあります。サンドボックスは[保存された認証情報をデフォルトで非表示にする](https://code.claude.com/docs/ja/sandbox-reference.md#credentials-hidden-by-default)ため、再度ログインしても解決しません。macOS では、同じ理由で `gcloud` が `gcloud failed to load` で失敗することがあります。

**対処法:** `aws` や `vault` などのコマンドの場合は、ユーザー設定の [`filesystem.allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) に[ツールの場所](https://code.claude.com/docs/ja/sandbox-reference.md#credentials-hidden-by-default)を追加します。これにより、サンドボックス化されたどのコマンドもその場所を読み取れるようになります。組織が [`allowRead` を管理設定に制限している](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly)場合は、管理者に問い合わせてください。

次のケースでは、追加の手順または別の手順が必要です。

* **`gcloud` と `az`**: `gcloud projects list` や `az account show` など、必要なコマンドを [`excludedCommands`](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands) に追加します。これにより、それらのコマンドはユーザーの完全なアクセス権で実行されます。`~/.config/gcloud` や `~/.azure` への書き込みは許可しないでください。サンドボックス化されたコマンドがそこにコードを残し、後でツールがそれをサンドボックス外で実行する可能性があるためです。
* **ロールを引き受けるか SSO を使用する AWS プロファイル**: `~/.aws/cli/cache` も作成し、[`filesystem.allowWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowwrite) に追加します。SSO の場合は、`~/.aws/sso/cache` も追加します。これにより、サンドボックス化されたどのコマンドもキャッシュされた認証情報を置き換えたり、後で `aws` がサンドボックス外にファイルを書き込む原因となるシンボリックリンクをそこに残したりできるようになります。
* **SSH キーファイルで署名されたコミット**: これらは `No private key found` というメッセージで失敗します。秘密鍵ファイルを `filesystem.allowRead` に追加します。

コマンドを [`excludedCommands`](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands) に追加して、サンドボックス外で実行することもできます。`--profile` または `AWS_PROFILE=` プレフィックスを付けた `aws` コマンドは、`aws *` パターンの下でもサンドボックス化されたままになるため、その場合は `allowRead` と `allowWrite` を使用してください。

> [!WARNING]
>
> Linux および WSL2 では、サンドボックス化されたコマンドが[非表示のフォルダ](https://code.claude.com/docs/ja/sandbox-reference.md#credentials-hidden-by-default)に書き込んだファイルは、エラーなしで破棄される可能性があります。ログインコマンドはサンドボックス外で実行してください。Git リポジトリがそのフォルダ内のファイルを追跡している場合、サンドボックス化された `git` はそれらを削除済みとして表示し、`git commit -a` はその削除をコミットします。

### GPG 署名付きコミットが `No secret key` で失敗する

`~/.gnupg` は[デフォルトで非表示](https://code.claude.com/docs/ja/sandbox-reference.md#credentials-hidden-by-default)になっているため、GPG 署名付きコミットが `gpg: signing failed: No secret key` で失敗することがあります。

**対処法:** サンドボックス外でコミットします。自分のターミナルで `git commit` を実行するか、Claude が[サンドボックス化されない再試行](https://code.claude.com/docs/ja/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)を提案した場合はそれを承認します。

### `docker` コマンドが失敗する

**対処法:** `docker compose *` のように、必要な `docker` コマンドのみに一致するパターンを [`sandbox.excludedCommands` リスト](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands)に追加し、サンドボックス外で実行されるようにします。`cd` は[コマンドをサンドボックス内にとどめる可能性がある](https://code.claude.com/docs/ja/settings-reference.md#sandbox-excludedcommands)ため、これらのコマンドで `cd` を使用しないよう Claude に指示してください。

### Linux で Chromium または rootless Podman が失敗する

Linux および WSL2 では、Chromium や rootless Podman など、ユーザー名前空間を作成するプログラムが、サンドボックス化されたコマンド内で失敗することがあります。

**対処法:** これらのエラーにはそれぞれ異なる対処法があります。

| エラー | 対処法 |
| :- | :- |
| Chromium: `No usable sandbox!` | `--no-sandbox` フラグを渡します。これにより、ウェブコンテンツ用の Chromium のサンドボックスがオフになります |
| Podman: `cannot clone: Operation not permitted` | `podman build *` のように、必要な Podman コマンドのみに一致するパターンを [`sandbox.excludedCommands` リスト](https://code.claude.com/docs/ja/sandbox-setup#run-commands-outside-the-sandbox-with-excludedcommands)に追加します |
| `unshare: unshare failed: Operation not permitted` | [`sandbox.allowNestedUserNamespaces` 設定](https://code.claude.com/docs/ja/settings-reference#sandbox-allownestedusernamespaces)を参照してください。この設定により、コードがサンドボックスから脱出できる可能性があります |

## サンドボックス化されたコマンドの Git とファイルのエラー

Bash サンドボックス化がオンの場合、サンドボックス化されたコマンドが[書き込み可能なフォルダ](https://code.claude.com/docs/ja/sandbox-reference.md#filesystem-isolation)の外や、`.git/config` などの[保護されたパス](https://code.claude.com/docs/ja/sandbox-reference.md#protected-paths)に書き込もうとすると失敗することがあります。

### ファイルの書き込み時に `Read-only file system`、`Device or resource busy`、または `Operation not permitted`

**対処法:** コマンドが書き込もうとしたパスを特定します。非表示の認証情報フォルダ、書き込み可能なフォルダの外にあるその他のフォルダ、保護されたパスには、それぞれ次の対処法があります。

* **`~/.aws` などの[非表示の認証情報フォルダ](https://code.claude.com/docs/ja/sandbox-reference.md#credentials-hidden-by-default)**: コマンドを Claude Code の外で実行します。
* **書き込み可能なフォルダの外にあるその他のフォルダ**: フォルダを [`sandbox.filesystem.allowWrite` リスト](https://code.claude.com/docs/ja/sandbox-setup#allow-writes-to-another-folder)に追加します。Linux および WSL2 では、そのフォルダが存在することを確認してください。
* **[保護されたパス](https://code.claude.com/docs/ja/sandbox-reference.md#protected-paths)**: そのファイルは Claude Code の外で編集します。

### ホームディレクトリがシンボリックリンクの先にある場合に、許可されたパスへの書き込みが失敗する

ホームディレクトリへのパスがシンボリックリンクを経由している場合、サンドボックス化されたコマンドは、[`allowWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowwrite)、[`permissions.additionalDirectories`](https://code.claude.com/docs/ja/settings-reference#permissions-additionaldirectories)、または [`Edit` ルール](https://code.claude.com/docs/ja/permissions#read-and-edit)で許可した `~/` パスに書き込めません。Claude Code v2.1.341 以降では、CLI が `Sandboxed commands can't write through your symlinked home folder` という警告を表示します。影響を受けるパスを一覧表示するには、CLI セッションで `/status` を実行します。

書き込みを許可するには、`~/` の許可エントリと拒否エントリはそのままにして、それらの実際のパスを追加します。管理者がサンドボックス設定を管理している場合は、管理者にこの手順を実施するよう依頼してください。許可されたパスより先に拒否エントリを更新します。

1. シェルで `cd ~ && /bin/pwd -P` を実行して、ホームディレクトリの実際のパス（`/data/you` など）を確認します。
2. 許可されたパスと一致する、許可されたパスを含む、または許可されたパスの内側にある各拒否エントリについて、そのエントリの実際のパスを並べて追加します。追加しないと、サンドボックスがそのエントリを適用しない場合があります。各[設定ファイル](https://code.claude.com/docs/ja/settings.md)の [`denyRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-denyread)、[`denyWrite`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-denywrite)、[`credentials.files`](https://code.claude.com/docs/ja/settings-reference#sandbox-credentials-files)、および `Read` と `Edit` の拒否ルールを確認してください。権限ルールでは、`Read(//data/you/work/secrets/**)` のように、実際のパスを `//` で始めます。
3. 許可された各 `~/` パスの実際のパスを追加します。たとえば、`allowWrite` の `~/work` と並べて `/data/you/work` を追加するか、`Edit(~/work/**)` と並べて `Edit(//data/you/work/**)` を追加します。それらのパスの内側にある [`allowRead`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowread) エントリについても同様にします。

### `unable to unlink old`

マージまたはチェックアウト中に、Bash サンドボックス化が、[保護されたパス](https://code.claude.com/docs/ja/sandbox-reference.md#protected-paths)にあるファイルなどを Git が置き換えるのをブロックしました。Git は `unable to unlink old` と表示してブランチを切り替え、ブロックされたファイルを変更しないままにすることがあります。

**対処法:** Claude Code の外でターミナルを開き、次の手順に従います。

1. `git status` で、部分的に更新されたファイルがないか確認します。
2. `git stash list` で、stash された変更がないか確認します。
3. 同じターミナルでマージまたはチェックアウトを完了します。

### `could not lock config file .git/config`

`git config` や `git remote add` などの Git コマンドは、[保護されたパス](https://code.claude.com/docs/ja/sandbox-reference.md#protected-paths)である `.git/config` に書き込みます。

**対処法:** これらの Git コマンドは Claude Code の外のターミナルで実行します。

### `Unable to create '…/index.lock'`

Git リポジトリのサブフォルダで Claude Code を起動した場合、リポジトリの `.git` フォルダが書き込み可能なフォルダの外にある可能性があります。

**対処法:** リポジトリまたは worktree のルートで Claude Code を再起動します。

### 空の読み取り専用ファイルがプロジェクトに現れる

Linux および WSL2 では、サンドボックス化されたコマンドの実行中に、[保護されたパス](https://code.claude.com/docs/ja/sandbox-reference.md#protected-paths)など、まだファイルが存在していなかった拒否対象のパスに、0 バイトの読み取り専用プレースホルダーファイルが表示されることがあります。

サンドボックス化されたバックグラウンドコマンドがまだ実行中のときに[セッションをバックグラウンドに移動した](https://code.claude.com/docs/ja/agent-view.md#send-the-session-to-the-background)場合などに、プレースホルダーが残ることがあります。残ったプレースホルダーを削除するまで、同じ名前のファイルやフォルダの作成が、後のセッションでも失敗することがあります。

**対処法:** コマンドの終了後にプレースホルダーファイルが残っている場合は、次の手順に従います。

1. セッションを開始したフォルダで `claude doctor` を実行します。
2. [これらのサンドボックスマスクファイルを削除する手順](https://code.claude.com/docs/ja/errors.md#stale-sandbox-mask-files-left-by-a-killed-session)に従います。

### サンドボックス化されたコマンドの終了後に `HEAD`、`objects`、または `refs` の名前が変更される、または削除される

サンドボックス化されたコマンドの終了後、Claude Code は、ユーザーが作成したものも含め、新しい `HEAD`、`objects`、または `refs` エントリの名前を変更したり削除したりすることがあります。これらのエントリがあると、フォルダが bare git リポジトリのように見える可能性があるためです。

**対処法:** エントリの種類ごとに次の対処法があります。

* **ファイル、リンク、または空のフォルダ**: エントリがあったフォルダで実行中の Claude Code セッションを閉じてから、削除されたエントリを再作成します。新しい `.git` ファイルや空の `.git` フォルダも Claude Code によって削除されることがあり、その場合も同じ対処法を使用します。
* **中身のある `objects` または `refs` フォルダ**: フォルダは、中身を保持したまま `<name>.claude-sandbox-quarantine-<hex>` という名前に変更されることがあります。親フォルダで実行中の Claude Code セッションを閉じ、`HEAD` ファイルまたはシンボリックリンクを親フォルダの外に移動してから、隔離されたフォルダの名前を `<name>` に変更します。

新しい `objects` または `refs` フォルダを維持するには、フォルダと同じ場所に `HEAD` ファイルやシンボリックリンクがない状態で Claude Code セッションを開始し、フォルダ内に何かを残しておきます。

## Bash サンドボックス化の起動時およびセッション中のエラー

Bash サンドボックス化は、Claude Code の起動時に失敗したり、セッションの途中で動作しなくなったりすることがあります。Linux および WSL2 では、このセクションの対処法を試す前に、[`bubblewrap` パッケージと `socat` パッケージをインストール](https://code.claude.com/docs/ja/sandbox-setup#set-up-linux-and-wsl2)してください。

### Bash サンドボックス化がオンなのにコマンドがサンドボックス化されずに実行される

`/sandbox` に **Dependencies** タブのみが表示される、または `/status` に `Sandbox not running` と表示されます。いずれの場合も、Bash サンドボックス化の起動に失敗しており、Claude のシェルコマンドがサンドボックス化されずに実行される可能性があります。

**対処法:** `/sandbox` または `/status` に表示される失敗の原因を修正してから、Claude Code を再起動します。

### `Ubuntu's AppArmor restriction on user namespaces stops bubblewrap here`

`sysctl kernel.apparmor_restrict_unprivileged_userns` が `1` を返す場合、ユーザー名前空間に対する Ubuntu の AppArmor 制限がオンになっています。この制限がオンの場合、bubblewrap は `setting up uid map: Permission denied` または `loopback: Failed RTM_NEWADDR: Operation not permitted` を表示することもあります。この制限によって bubblewrap が停止している間は、[`sandbox.failIfUnavailable` 設定](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable)がオンになっている場合を除き、Claude のシェルコマンドはサンドボックス化されずに実行されます。

**対処法:**

1. [AppArmor プロファイルを追加します](#add-an-apparmor-profile-for-bubblewrap)。管理設定で [`sandbox.bwrapPath`](https://code.claude.com/docs/ja/settings-reference#sandbox-bwrappath) が `/usr/bin/bwrap` 以外のパスに設定されている場合は、この手順をスキップしてください。
2. それでも制限によって bubblewrap が停止する場合は、`sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` を実行して Claude Code を再起動します。このコマンドは、コンピューターを再起動するまで、すべてのプログラムに対して制限を無効にします。

#### bubblewrap 用の AppArmor プロファイルを追加する

ターミナルで次のコマンドを実行して、`/usr/bin/bwrap` にユーザー名前空間を許可する AppArmor プロファイルを作成します。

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

次に `sudo systemctl reload apparmor` を実行し、Claude Code を再起動します。それでも制限によって bubblewrap が停止する場合は、[`sysctl` で制限を解除します](#apparmor-restriction-stops-bubblewrap)。

### `Can't mount proc on /newroot/proc`

Claude Code が非特権コンテナで実行されている場合、bubblewrap が `Can't mount proc on /newroot/proc` を表示することがあります。

**対処法:** [`sandbox.enableWeakerNestedSandbox` 設定](https://code.claude.com/docs/ja/settings-reference#sandbox-enableweakernestedsandbox)を参照してください。この設定は、本来サンドボックスが隠すプロセス情報を公開します。

### `sandbox required but unavailable`

Bash サンドボックス化が利用できず、かつ [`sandbox.failIfUnavailable` 設定](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable)がオンになっているため、Claude Code が起動時に終了します。

**対処法:** `bubblewrap` パッケージや `socat` パッケージがないなど、エラーメッセージに示された原因を修正します。ネイティブ Windows または [WSL1](#sandboxing-needs-wsl2) の場合は、[WSL2 で Claude Code を実行します](https://code.claude.com/docs/ja/setup.md#install-in-wsl)。

### コマンドが `Sandbox is required` で拒否される

[`sandbox.failIfUnavailable` 設定](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable)がオンのセッションなど、Bash サンドボックス化が必須のセッションで、Bash サンドボックス化が失敗しました。

**対処法:** エラーメッセージの `but failed to initialize:` または `stopped being available in this session:` の後に示された原因を修正します。その後、Claude Code を再起動します。

### `Sandboxing is disabled for the rest of this session`

Bash サンドボックス化の初期化に失敗したため、Claude Code は Claude が実行しようとしたコマンドを拒否し、サンドボックス化をオフにしました。このセッションで Claude がこれ以降実行するコマンドは、サンドボックス化されずに実行されます。

**対処法:** Claude Code を再起動して、Bash サンドボックス化を再試行します。次に Bash サンドボックス化が失敗したときに、サンドボックス化されるはずのコマンドをサンドボックス化せずに実行するのではなく Claude Code に拒否させるには、[`sandbox.failIfUnavailable` 設定](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable)をオンにします。

## `/sandbox` コマンドのエラー

`/sandbox` コマンドが、Bash サンドボックス化の設定への変更を保存できないことがあります。

### `Sandbox settings can't be changed here`

次のいずれかのキーが管理設定または `--settings` フラグで設定されているため、`/sandbox` コマンドが `Sandbox settings can't be changed here` で停止します。

* `sandbox.enabled`
* `sandbox.autoAllowBashIfSandboxed`
* `sandbox.allowUnsandboxedCommands`

**対処法:**

1. `/status` を実行し、**Setting sources** の行を確認します。
2. その行に表示されたソースを修正します。
   * **`Command line arguments`**: `--settings` フラグからそれらのキーを削除してから、Claude Code を再起動します。
   * **`Enterprise managed settings`**: 管理者がそれらのキーを変更する必要があります。

### `Sandboxing needs WSL2`

**対処法:** Linux ディストリビューションを WSL1 から WSL2 に移行するには、次の手順に従います。

1. PowerShell で `wsl -l -v` を実行して、ディストリビューションの名前を確認します。
2. `wsl --set-version <distribution> 2` を実行します。

### `Sandbox settings not changed`

Claude Code は、`/sandbox` で行った変更を `.claude/settings.local.json` に保存できませんでした。

**対処法:** 無効な JSON と、エラーメッセージに示されたその他の原因には、それぞれ次の対処法があります。

* **`Invalid JSON syntax in settings file` で始まる場合**: そのファイルの JSON を修正します。
* **その他の原因**: 書き込み可能なフォルダで Claude Code を再起動するか、`~/.claude/settings.json` で [`sandbox` キー](https://code.claude.com/docs/ja/settings-reference#sandbox-settings)を設定します。

## 次のステップ

サンドボックス設定を変更するには、次のページを参照してください。

* [Bash サンドボックス化を設定する](https://code.claude.com/docs/ja/sandbox-setup.md)
* [サンドボックス設定を調べる](https://code.claude.com/docs/ja/settings-reference.md#sandbox-settings)
