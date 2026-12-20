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

# 組織の SSH セッションを管理する

> Claude Desktop が SSH で接続するホストを制限し、チームに保存済みの SSH 接続を提供し、Desktop がリモートマシンにインストールして実行するものを確認します。

リモートマシン上で Claude Code を実行する Claude Desktop の [SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)を制御するには、Claude Code の[管理設定](https://code.claude.com/docs/ja/managed-settings.md)を使用します。

[セッションを実行する場所を制限する](#limit-where-sessions-run)には、ユーザーのコンピューターに管理設定をデプロイします。[フックを強制する](#enforce-hooks-in-ssh-sessions)には、リモートマシンに管理設定をデプロイします。

> [!NOTE]
>
> このページに記載されているユーザーのコンピューター向けの手順は、Claude アカウントで Desktop にサインインするユーザーを対象としています。[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用する場合、SSH セッションはデフォルトでオフになっており、`sshHostAllowlist` キーを設定するとオンになることがあります。設定キーをデプロイする前に、[サードパーティ向け SSH ガイド](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions)をお読みください。

## Claude Desktop がセッションを実行する場所を制限する

Claude Desktop が Claude Code セッションを実行する場所を制御するには、次の[管理設定](#where-the-settings-go)キーのいずれか一方または両方を各ユーザーのコンピューターにデプロイします:

* **SSH セッションを承認済みのホストに制限する**: [`sshHostAllowlist`](https://code.claude.com/docs/ja/settings-reference#sshhostallowlist) キー
* **ローカルセッションをオフにする**: [`disableDesktopLocalSessions`](https://code.claude.com/docs/ja/settings-reference#disabledesktoplocalsessions) キー

### SSH 設定を配置する場所

`sshConfigs`、`sshHostAllowlist`、`disableDesktopLocalSessions` の各設定キーを適用するには、各ユーザーのコンピューター上の Claude Code の[管理設定](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)に配置します。コンピューターに Claude Code のモバイルデバイス管理（MDM）ポリシーがある場合は、それを使用します。このポリシーは、macOS では `com.anthropic.claudecode` 管理対象環境設定ドメイン、Windows では `HKLM\SOFTWARE\Policies\ClaudeCode` レジストリキーです。

コンピューターに Claude Code 用の MDM ポリシーがない場合は、macOS の `/Library/Application Support/ClaudeCode/managed-settings.json` などの管理設定ファイルを使用します。

次の構成は、キーを設定する場所に影響します。

* **1 台のコンピューター上の MDM ポリシーとファイル**: MDM ポリシーで[ポリシーキー](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)を 1 つでも設定すると、Claude Desktop はデフォルトで管理設定ファイル内の SSH 設定キーを無視するため、キーはポリシーで設定します
* **サーバー管理設定**: [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)を配信する場合は、そこと各コンピューターの両方でキーを設定します
* **Desktop のデバイス管理ポリシー**: Claude Code の MDM ポリシーとは別物である Desktop の[デバイス管理ポリシー](https://code.claude.com/docs/ja/desktop.md#device-management-policies)には、キーを含めないでください。Claude アカウントを使用する場合、Desktop はそこに含まれるキーを無視します。

### チームに保存済みの SSH 接続を提供する

すべてのユーザーに保存済みの SSH 接続を提供するには、[管理設定](#where-the-settings-go)の `sshConfigs` キーにエントリを追加します。

次の例では、接続を 1 つ追加します。

```json managed-settings.json theme={null}
{
  "sshConfigs": [
    {
      "id": "shared-dev-vm",
      "name": "Shared Dev VM",
      "sshHost": "dev.example.com"
    }
  ]
}
```

`sshHost` の値に `user@` プレフィックスを付けると、Claude Desktop はそのユーザー名でログインします。付けない場合、Desktop は各ユーザーの `~/.ssh/config` にあるホストの `User` の値でログインし、それもなければそのユーザーのローカルユーザー名でログインします。

ユーザーは自分の `~/.claude/settings.json` ファイルに `sshConfigs` エントリを追加できるため、接続をデプロイしても、ユーザーがそれらの接続だけに制限されるわけではありません。Desktop が接続するホストを制限するには、[ホストを制限](#restrict-hosts-or-turn-ssh-sessions-off)してください。

### ホストを制限する、または SSH セッションをオフにする

Claude Desktop の SSH セッションを承認済みのホストに制限するには、[管理設定](#where-the-settings-go)の `sshHostAllowlist` キーにホスト名のパターンを列挙します。これにより Desktop は、あるホストについて `ssh -G` が出力する `hostname` がどのパターンにも一致しない場合、そのホストへの接続を拒否します。Desktop がチェックする[ジャンプホスト](#allow-jump-hosts)も、パターンに一致する必要があります。

次の例では、`devboxes.example.com`、そのサブドメイン、およびホスト `bastion.example.com` を許可します。

```json managed-settings.json theme={null}
{
  "sshHostAllowlist": ["*.devboxes.example.com", "bastion.example.com"]
}
```

SSH セッションをオフにするには、すべての[管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)で `sshHostAllowlist` キーを空の配列 `[]` に設定します。

> [!WARNING]
>
> リストをサーバー管理設定でのみ設定した場合、Desktop は組織の設定を取得していない間、任意のホストを許可する可能性があります。そのため、各コンピューターにも同じリストを設定してください。[適用される SSH ホスト許可リスト](https://code.claude.com/docs/ja/desktop.md#which-ssh-host-allowlists-apply)を参照してください。

このリストが管理するのは Desktop が接続するホストであり、ネットワークの送信トラフィックではありません。厳格な境界が必要な場合は、組織のネットワーク制御やゼロトラスト制御と組み合わせてください。

ユーザーは、たとえば次のような方法で別のホストに到達できます。

* **Claude Code の他のサーフェス**: Claude Code CLI と IDE 拡張機能はこのキーを読み取りません
* **セッション内のコマンド**: このキーは、Claude が Bash ツールを通じて実行する `ssh` コマンドを制限しません
* **`ProxyCommand` 設定**: ある名前を許可すると、ユーザーの SSH 設定内のその名前の `Host` エントリにある `ProxyCommand` 設定の接続先もすべて許可することになります

### ジャンプホストを許可する

Claude Desktop v3.1623.0 以降で、ジャンプホストが `sshHostAllowlist` に含まれていないためにセッションが失敗した場合、セッションのエラー詳細にある `SSH host` が追加すべきホスト名です。

```text theme={null}
SSH host "bastion.example.com" is not allowed by your organization's managed settings. It is a jump host on the way to "devbox".
```

そのホスト名（この例では `bastion.example.com`）を、リストを設定しているすべての[管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)の `sshHostAllowlist` に追加します。不足しているジャンプホストが複数ある場合、エラーは一度に 1 つずつ示します。その後、ユーザーに Desktop を終了して再度開いてもらいます。

> [!WARNING]
>
> エントリをジャンプホストとしての使用に限定することはできないため、列挙したホストではユーザーがセッションを開始することもできます。ユーザーにセッションの実行も許可してよいジャンプホストだけを列挙してください。

### ローカルセッションをオフにする

ローカルセッションは、ユーザーのコンピューター上で Claude Code を実行します。これをオフにするには、[管理設定](#where-the-settings-go)で `disableDesktopLocalSessions` キーを JSON のブール値 `true` に設定します。これにより Claude Desktop は、ユーザーのコンピューター自身への SSH 接続も拒否します。このキーには Claude Desktop v1.37937.0 以降が必要です。

次の例では、ローカルセッションをオフにし、接続を 1 つ追加し、SSH セッションをその接続のホストに制限します。

```json managed-settings.json theme={null}
{
  "disableDesktopLocalSessions": true,
  "sshConfigs": [
    {
      "id": "shared-dev-vm",
      "name": "Shared Dev VM",
      "sshHost": "dev.example.com"
    }
  ],
  "sshHostAllowlist": ["dev.example.com"]
}
```

`disableDesktopLocalSessions` キーは次のものには影響しません。

* **CLI**: `disableDesktopLocalSessions` キーは、ユーザーが自分のコンピューターで Claude Code CLI を実行することを止めません
* **Cowork**: このキーは [Cowork](https://claude.com/docs/cowork/overview) セッションや Cowork のスケジュールタスクには適用されません
* **クラウドセッション**: これをオフにするには、[管理コンソールの制御](https://code.claude.com/docs/ja/desktop.md#admin-console-controls)にある **Cloud sessions** 設定を使用します

### SSH 設定が適用されたことを確認する

SSH 設定キーが適用されたことを確認するには、キーを[デプロイした](#where-the-settings-go)コンピューターで、Claude Desktop の環境セレクターにその効果が現れているかを確認します。

**1. 環境セレクターを開く**

Desktop を再起動し、**Code** タブで[環境セレクター](https://code.claude.com/docs/ja/desktop.md#start-a-session)を開きます。

**2. セレクターの表示内容を確認する**

適用された設定には次の効果があります。

* **デプロイした SSH 接続**: その名前が **SSH** または **Other machines** の下に表示されます。表示されない場合は、**SSH**、**More**、または `Show <count> more` の行を開きます。
* **`disableDesktopLocalSessions` を `true` に設定**: テストしているコンピューターがグレー表示されるか、一覧に表示されません
* **`sshHostAllowlist` を `[]` に設定**: 保存済みの接続は一覧に表示されず、**Add SSH connection** もなくなります

**3. SSH ホスト許可リストにないホストを試す**

空でない許可リストをデプロイした場合は、`other.example.com` など許可リストにないホスト名で [SSH 接続を追加](https://code.claude.com/docs/ja/desktop-ssh.md#connect-to-a-remote-machine-and-start-a-session)し、**Test connection** を選択します。許可リストが適用されていれば、`Connection failed: Blocked by policy` と表示されます。

設定キーが適用されなかった場合は、[配置した場所](#where-the-settings-go)を確認してください。管理設定ファイルの場合は、有効な JSON であること、および各ユーザーのアカウントがそのファイルを読み取れることを確認してください。

## Claude Desktop がリモートマシンにインストールして実行するものを確認する

デフォルトでは、Claude Desktop はリモートマシン上でログインに使用する各ユーザーについて、`~/.claude/remote/` に Claude Code とヘルパープログラム（Linux と macOS では `server`）をインストールします。どちらもそのユーザーとして実行され、インストールと起動に `sudo` は必要ありません。

### リモートマシン上のファイル、プロセス、ポート、SSH ユーザーアカウント

Linux または macOS では、Claude Desktop の SSH セッションは、Desktop がログインに使用するユーザーのホームディレクトリ内のパスを使用します。これには次のものが含まれます。

| パス | 内容 |
| - | - |
| `~/.claude/remote/srv/` | ヘルパープログラム `server`（バージョンごとに 1 つのフォルダー） |
| `~/.claude/remote/ccd-cli/` | Claude Code（バージョンごとに 1 つのファイル） |
| `~/.claude/remote/run/` | ヘルパーのソケットとログ、および Desktop がヘルパーに提示するトークン |
| `~/.claude/remote/plugins/` | [Claude Desktop がコピーするプラグイン、スキル、MCP サーバーの値](#plugins-and-skills-that-desktop-copies) |
| `~/.claude/uploads/` | メッセージの添付ファイル |
| `~/.claude/` と `~/.claude.json` | セッションのトランスクリプトなどの Claude Code のデータ |

Claude Code とそれが起動するプログラムは、他の場所にも書き込むことがあります。たとえば、一時ファイル用の `~/.ccd/t/` などです。

ユーザーアカウント、ポート、ソケット、サインインは次のように動作します。

* **ユーザー**: リモートマシン上で、Desktop がログインに使用するユーザーの権限を、`sudo` ルールも含めて確認してください
* **ポート**: ヘルパーはネットワークポートをリッスンしませんが、Claude Code とそれが起動するプログラムはリッスンする場合があります
* **ソケット**: Desktop は、ユーザーの SSH 接続を通じて、`~/.claude/remote/run/` 下の Unix ソケット `rpc.sock` 経由でヘルパーにアクセスします。このソケットのモードは 600、フォルダーのモードは 700 であるため、Linux または macOS マシン上の root 以外の他のユーザーはこのソケットに接続できません。
* **サインイン**: 組織が[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)上で Desktop を実行している場合を除き、Desktop は Desktop を使用する人としてリモートマシン上の Claude Code にサインインします。[SSH セッションにおける Claude Code のサインイン期間とオフボーディング](#ssh-sign-in-length-and-offboarding)を参照してください。

#### リモートマシン上の Claude Desktop のプロセスが停止するタイミング

Linux または macOS のリモートマシンでは、Desktop が切断または終了した後も、Claude Code とその親である Desktop ヘルパープロセスが実行を続けることがあります。Desktop が 30 日間接続しない場合、ヘルパーは停止し、その下にあるすべての Claude Code プロセスを終了します。

プロセスは、たとえば次のような場合にそれより早く終了することがあります。

* **ログアウト時**: Linux のリモートマシンで、systemd-logind の `KillUserProcesses` 設定が `yes` でありそのユーザーに適用される場合、SSH 接続が閉じるとそのユーザーのプロセスは終了します。そこでタスクを実行し続けるには、たとえば `KillExcludeUsers` 設定でそのユーザーを除外します。
* **設定した時間の経過後**: Linux のリモートマシンでは、[接続がない状態でプロセスが実行される時間を制限](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions#limit-how-long-engines-run-with-no-connection)できます。リンク先のガイドはサードパーティプロバイダー向けですが、この制限は Claude アカウントでも適用されます。
* **ユーザーがセッションをアーカイブしたとき**: セッションの Claude Code プロセスは、タスクが完了した後も実行を続けます。これを終了するには、Desktop がリモートマシンに接続している間に、ユーザーに[セッションをアーカイブ](https://code.claude.com/docs/ja/desktop.md#archive-a-session)してもらいます。
* **[`sshHostAllowlist`](#restrict-hosts-or-turn-ssh-sessions-off) からマシンを削除したとき**: Claude Desktop v3.6556.0 以降は、新しいリストを読み込んだ時点でまだそのマシンに接続している場合、そこでのユーザーのセッションを終了しようとします。Desktop が変更を読み込むまでに 30 分以上かかることがあります。実行を続けるセッションを停止するには、[マシン上に残っているプロセスを終了](#remove-desktops-helper-and-claude-code-for-one-user)してください。

#### 1 人のユーザーについて Claude Desktop がインストールしたプログラムを削除する

Linux または macOS のリモートマシンから、1 人のユーザーについて Claude Code と Desktop のヘルパー（`server` プロセス）を削除するには、次の手順に従います。

**1. Desktop を終了する**

ユーザーが接続元とする各コンピューターで Desktop を終了します。Desktop は次に接続したときに両方のプログラムを再びインストールし、自動的に再接続することもあります。

**2. Claude Code とヘルパーのプロセスを一覧表示する**

そのユーザーとしてリモートマシンにログインし、`pgrep -fl "$HOME/.claude/remote/"` を実行します。出力内で各 Claude Code プロセスを見つけるには、macOS では `ccd-cli/` 下のパスを、Linux では `2.1.321-3fb3e65` のようなバージョンを探します。

**3. Claude Code を終了してからヘルパーを終了する**

各 Claude Code プロセスの PID を指定して `kill` を実行します。出力に Claude Code プロセスが表示されなくなるまで `pgrep` コマンドを再実行します。その後、ヘルパーである各 `server` プロセスの PID を指定して `kill` を実行します。先に `server` プロセスを終了すると、Claude Code が実行中のコマンドが実行を続けることがあります。

**4. Claude Code がバックグラウンドに残したプログラムを終了する**

Claude Code がバックグラウンドに残したプログラムは、`pgrep` の出力には含まれません。`ps -u "$(id -un)" -f` でそれらを探し、Claude Code が起動したとわかるものを終了します。

**5. インストールされたファイルを削除する**

`~/.claude/remote/` を削除します。`~/.claude/` にある Claude Code のデータも削除するには、[設定ファイルを削除する](https://code.claude.com/docs/ja/setup.md#remove-configuration-files)を参照してください。

### SSH セッションにおける Claude Code のサインイン期間とオフボーディング

Claude アカウントを使用する場合、Claude Desktop はリモートマシン上の Claude Code に最大 30 日間、または[組織のセッション期間](#shorten-the-session-length)がそれより短い場合はその期間、サインインさせることができます。SSH セッションは、Desktop の Code タブの別個のサインインで実行することもでき、そのサインインは組織のセッション期間にかかわらず最大 30 日間続きます。

すべてのプランと組織がリモートマシン用のサインインを利用できるわけではなく、どのメンバーが利用しているかを一覧表示することもできないため、各サインインが最大 30 日間続くことを前提に計画してください。リモートマシン用の Claude Code サインインだけをオフにする設定はありません。各メンバーは claude.ai の **Settings > Account** で自分のサインインからログアウトできます。そこでは、Desktop のサインインは **Claude desktop app** という名前で表示されます。

> [!WARNING]
>
> サインインの認証情報はリモートマシン上に保持されるため、そのマシンを管理する人や、そこでユーザーのログインを共有している人はそれを読み取ることができます。リモートマシン上では、各人に個別のアカウントを用意してください。

#### サインインに対する組織のセッション期間を短縮する

組織のセッション期間を短縮するには、[**Organization settings > Organization and access**](https://claude.ai/admin-settings/organization) の **Security** で **Shortened session length** を設定します。ただし、これで Desktop の Code タブのサインインが短縮されることはありません。この設定は新しいサインインに上限を設けるものであるため、すでに行われたサインインは元の期間のまま残る場合があります。すでに行われたサインインを終了するには、[メンバーをサインアウト](#end-a-members-sign-ins)させます。

#### メンバーのサインインを終了する

リモートマシン上のものを含め、組織へのメンバーのすべてのサインインを終了するには、次のいずれかの操作を行います。

* **メンバーをサインアウトさせる**: claude.ai の [**Organization settings > Members**](https://claude.ai/admin-settings/members) で、そのメンバーの行のメニューを開き、**Sign out everywhere** を選択します。メンバーの資格はそのまま残ります。
* **メンバーを削除する**: ユーザーをオフボーディングするには、**Members** ページでそのユーザーを削除します。ID プロバイダーが [SCIM](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide) を通じてメンバーシップを管理している場合は、代わりにそちらで削除します。つまり、ユーザーを削除または無効化するか、ロールにマッピングされたすべてのグループからユーザーを外します。通常、ユーザーのサインインは数分以内に終了します。SCIM の場合、この数分は ID プロバイダーが変更を送信した時点から始まります。

削除後、メンバーのオフボーディングを完了します。

**1. 削除を確認する**

**Members** ページで、メンバーがいなくなったことを確認します。以前に ID プロバイダーでメールアドレスが変更されていた場合は、以前のアドレスも探してください。

**2. まだ一覧に表示されているメンバーをサインアウトさせる**

まだ一覧に表示されている場合は、その行のメニューで **Sign out everywhere** を選択してサインインを終了します。次に、**Members** ページの **Directory sync** で **Check for updates** を選択し、ダイアログで **Sync** を選択して、同期が完了したら再度確認します。

**3. サポートに連絡する**

同期後もまだ一覧に表示されている場合は、[Anthropic サポートに連絡](https://support.claude.com/en/articles/9015913-how-to-get-support)してください。

### Claude Desktop がコピーするプラグイン、スキル、MCP サーバーの値

Claude Desktop は、ユーザーが有効にしている[ユーザースコープ](https://code.claude.com/docs/ja/plugins/install.md#choose-an-install-scope)のプラグインのほとんどと、[Claude アカウントで有効になっているプラグインとスキル](https://code.claude.com/docs/ja/desktop-ssh.md#plugins-connectors-and-mcp-servers-from-desktop)のほとんどを、リモートマシン上の `~/.claude/remote/plugins/` にコピーします。コピーは各 SSH セッションの開始時に行われます。Desktop はコピーを秘匿化しないため、プラグインの `.mcp.json` など、コピーされるファイル内のシークレットもコピーされます。

Desktop はまた、[`claude_desktop_config.json`](https://code.claude.com/docs/ja/desktop-ssh#plugins-connectors-and-mcp-servers-from-desktop) にある各 MCP サーバーの引数と、`MCP_` で始まる環境変数を、変更せずにリモートマシンに送信します。リモートマシンにそれらのシークレットを預けられると信頼できる場合を除き、これらにシークレットを含めないでください。

### エージェント、ポート、X11 のフォワーディング

リモートマシンへの接続において、Claude Desktop は、ユーザーの SSH 設定の内容にかかわらず、`ForwardAgent`、`ForwardX11`、`LocalForward`、`RemoteForward`、`DynamicForward`、`Tunnel`、`GSSAPIDelegateCredentials` の各設定をオフのままにします。Claude Desktop v4.16336.0 以降では、[ターミナル](https://code.claude.com/docs/ja/desktop.md#run-commands-in-the-terminal)と [`!` で始まるコマンド](https://code.claude.com/docs/ja/interactive-mode#shell-mode-with-prefix)でもこれらをオフのままにします。

フォワーディングの一部またはすべてがユーザーの SSH 設定に従うケースには、次のものがあります。

* **ジャンプホスト**: 接続が経由するマシンでは、Desktop は `GSSAPIDelegateCredentials` 設定に従います。そこでこの設定を使用したい場合を除き、ジャンプホストに対するこの設定を削除してください。
* **`ssh` を実行する `ProxyCommand`**: その `ssh` は、サインイン先のホストに対してユーザーの SSH 設定が指定しているものをフォワードすることがあります。それを望まない場合は、そのホストの設定を削除してください。
* **共有接続（`ControlMaster` と `ControlPath`）**: macOS または Linux では、ユーザーの共有 `ssh` 接続に参加するターミナルや `!` コマンドは、その接続がフォワードしているものを引き継ぎます。そのフォワーディングを終了するには、ユーザーのコンピューター上の SSH 設定から、その接続のホストでフォワーディングをオンにしている設定を削除します。その後、`ssh -O exit <host>` を実行します。これにより、共有接続とそれを使用しているすべてのものが閉じられます。

### 接続したユーザーを確認する

リモートマシンに誰が接続したかを確認するには、そのマシン上の SSH サーバーのログを読みます。そこでは、Claude Desktop からのログインはターミナルからのログインと同じように記録されます。

ユーザーのキーを拒否するマシン上でタスクがまだ実行中の場合、Desktop はログインを試行し続けます。各試行は、サーバーのログにログイン失敗として記録されます。

SSH サーバーのログに、ログイン前に閉じられる接続が記録されている場合、それは Desktop による SSH ポートのテストである可能性があります。Desktop はポートへの接続を開き、何も送信せずにその接続を閉じます。

### Windows のリモートマシン

Windows のリモートマシンでは、Microsoft の OpenSSH Server を使用してください。SSH サーバーが起動するシェルは、`cmd.exe`、Windows PowerShell 5.1、Git Bash のいずれかにできます。

Claude Code と、Claude Desktop がデフォルトでそれと一緒にインストールする[ヘルパープログラム](#what-claude-desktop-puts-on-a-remote-machine)は、Linux や macOS のリモートマシンとは異なる動作をします。これには次の領域が含まれます。

| 領域 | Windows のリモートマシンでの動作 |
| - | - |
| サンドボックス | Claude Code はネイティブ Windows 上で実行され、そこではコマンドを[サンドボックスなし](https://code.claude.com/docs/ja/sandboxing.md)で実行します |
| Desktop が切断されている間のタスク | Microsoft の OpenSSH Server 9.5 を使用している場合、および、プログラムを起動した接続よりもそのプログラムが長く存続することを許可するその他の SSH サーバーを使用している場合、タスクは実行を続けます |
| 確認すべき残存プロセス | セッションの終了後、Claude Code が起動したプログラムは実行を続けることがあるため、マシン上にそれらが残っていないか確認してください。`~/.claude/remote/` 内のヘルパーは自動的には停止しません。 |

## サーバー管理設定を読み込まない SSH セッションを拒否する

[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)を読み込まない SSH セッションを拒否するには、各リモートマシンの[管理設定](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)で 2 つのキーを設定します。マシンに Claude Code の MDM ポリシーがある場合はそれを使用し、ない場合は管理設定ファイルを使用します。マシンに初めて管理設定を追加する場合は、[Desktop 自体のポリシーによる制限にどう影響するか](#enforce-hooks-in-ssh-sessions)を参照してください。

これらのキーは、次の場合にセッションを拒否します。

* **Claude Code が設定を取得できない場合**: [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/ja/settings-reference#forceremotesettingsrefresh) を `true` に設定します。マシンでプロキシが必要な場合は、先に [Claude Code 用にプロキシを設定](https://code.claude.com/docs/ja/network-config.md)してください。そうしないと、そのマシンではセッションを開始できません。
* **セッションが Amazon Bedrock などの別のプロバイダーを使用している場合**: これらのセッションは設定を取得しないため、[`allowedProviders`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) を `["anthropic"]` に設定します

これらのキーは、誰かがそのマシン上のターミナルで Claude Code を実行した場合にも適用されます。[設定を取得しない認証情報](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)を使用するセッションは、引き続き開始できます。

## SSH セッションでフックを強制する

SSH セッションの Claude Code はリモートマシンの管理設定を読み取るため、SSH セッションの[フック](https://code.claude.com/docs/ja/hooks.md)ポリシーは、ユーザーのコンピューターではなくリモートマシンの[管理設定](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)で設定します。

次の条件によって、Claude Code がリモートマシン上で適用する管理設定と、[Claude Desktop 自体のポリシー](https://code.claude.com/docs/ja/desktop.md#device-management-policies)による制限のうちそこで適用されるものが変わります。1 台のマシンが両方の条件を満たすこともあります。

* **[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、またはマシン上の Claude Code 用 [MDM ポリシー](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)**: デフォルトでは、Claude Code は[ポリシーキーを設定している最上位の管理ソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)を使用し、他のソースは無視します。ほぼすべての設定キーがポリシーキーとして扱われるため、サーバー管理設定に環境設定が 1 つあるだけで、Claude Code はマシンの管理設定ファイルや MDM ポリシーをスキップします。

  Claude Code にすべての管理ソースを適用させるには、デプロイする最上位のソースで [`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior) を `"merge"` に設定します。マシンのファイル自体が、それより上位のソースとのマージを選択することはできません。マシンに MDM ポリシーがある場合は、セッションがサーバー管理設定なしで実行される可能性があるため、そこでもキーを設定してください。マージが安全な場合については、[すべての管理ソースを組み合わせる](https://code.claude.com/docs/ja/managed-settings.md#compose-every-managed-source)で説明しています。
* **マシン自体にまだ管理設定ファイルも MDM ポリシーもない場合**: Desktop の制限を有効なまま維持するには、マシンに追加する管理設定で [`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior) キーを `"merge"` に設定します。この設定がないと、[Desktop 自体のポリシー](https://code.claude.com/docs/ja/desktop.md#device-management-policies)による制限が Claude Code で適用されなくなることがあります。

  サーバー管理設定も配信している場合、Claude Code は、サーバー管理設定が管理するセッションでは `parentSettingsBehavior` キーをサーバー管理設定からのみ読み取ります。それらのセッションでも Desktop の制限を適用するには、[埋め込みホストがポリシーを追加できるようにする](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)の手順に従ってください。そこでは、このキーによって他に何が通過するようになるかも説明しています。

### フックを制限する

組織がデプロイしたフックだけを実行するには、リモートマシンの管理設定で [`allowManagedHooksOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedhooksonly) キーを `true` に設定します。その後、新しいセッションを開始します。

### リモートマシン上でアクションをブロックするプラグインのフックを定義する

Claude Desktop はプラグインをリモートマシンにコピーする際に[一部のプラグインのフックを省略する](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#plugin-hooks-in-ssh-sessions)ため、プラグインのフックで SSH セッション内のアクションをブロックするには、各リモートマシンの管理設定でそのフックを定義します。

> [!WARNING]
>
> 以下のいずれの手順でも、フックを改ざん不可能にすることはできません。フックは各ユーザー自身のログインで実行されるため、ユーザーはそれを回避でき、そのユーザーのファイルの変更を許可されている場合は Claude も回避できます。ユーザーが解除できない制限が必要な場合は、マシン自体のアカウントと権限を使用してください。

#### プラグインのフックとスクリプトをコピーする

プラグインからコピーしたフックには、リモートマシン上にスクリプトが存在すること、プラグインの[変数](https://code.claude.com/docs/ja/plugins/components.md#environment-quoting-and-matching-mcp-tools)が置き換えられていること、そしてシークレットがファイルに移されていることが必要です。

**1. スクリプトとフックをコピーする**

フックが実行するスクリプトと、それらが読み取るファイルを、プラグインからリモートマシン上のフォルダーにコピーします。`python3` や `jq` など、スクリプトが呼び出すプログラムをインストールします。フックはプラグインの `hooks/hooks.json` ファイルからコピーします。

**2. スクリプト内のプラグインの変数を置き換える**

設定内のフックにはプラグインの[変数](https://code.claude.com/docs/ja/plugins/components.md#environment-quoting-and-matching-mcp-tools)が渡されないため、スクリプト内でそれらを置き換えます。

* **`CLAUDE_PLUGIN_ROOT`**: 新しいフォルダーのパスを使用します
* **`CLAUDE_PLUGIN_DATA`**: 各ユーザーのホームディレクトリ `$HOME` 内のフォルダーを使用し、スクリプトにそのフォルダーを作成させます。ユーザーはそこにあるファイルを変更できるため、フックの判断をそれらのファイルに依存させないでください。
* **`CLAUDE_PLUGIN_OPTION_<KEY>`**: シークレットである場合を除き、そのオプションの値を使用します

**3. スクリプトとコピーしたフックにシークレットを含めない**

トークンなどのシークレットは、スクリプトやフックのコマンドに含めないでください。これらはマシンの他のユーザーも読み取れます。フックの適用対象となる人だけが読み取れるファイルから、スクリプトにシークレットを読み取らせます。Claude はそれらの人として実行されるため、Claude もそのファイルを読み取れます。その人たちと Claude に渡してもよいシークレットを使用してください。

**4. コピーしたフック内のプラグインの変数を置き換える**

フックのコピーから、`${CLAUDE_PLUGIN_DATA}` を含む引数と、値がシークレットであるオプションを含む引数をそれぞれ取り除きます。データフォルダーのパスは `$HOME` から組み立て、シークレットはそのファイルから読み取るようスクリプトに行わせます。その後、`${CLAUDE_PLUGIN_ROOT}` を新しいフォルダーのパスに置き換え、残っている各 `${user_config.<key>}`（フックにおける `CLAUDE_PLUGIN_OPTION_<KEY>` の形式）をオプションの値に置き換えます。

**5. フックが呼び出すプログラムを保護する**

スクリプト内、スクリプトの 1 行目、およびフックのコマンド内で、各プログラムをユーザーのフォルダー外にあるフルパスで指定します。

**6. コピーしたスクリプトを格納するフォルダーを保護する**

フックの適用対象となるすべてのユーザーに、フォルダーの読み取りとスクリプトの実行の権限を付与します。フォルダー、その内容、およびその親フォルダーへの書き込みは、管理者だけに許可します。

#### プラグインからコピーしたフックを管理設定に追加する

[プラグインからコピーしたフック](#copy-a-plugins-hook-and-scripts)は、リモートマシン自体の管理設定に追加します。[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)はフックのスクリプトがないコンピューターにも適用されるため、フックをサーバー管理設定で定義しないでください。

フックを追加し、フックの適用対象となるユーザーとして Claude Desktop でテストするには、次の手順に従います。

**1. 管理設定の組み合わせ方を確認する**

フックを追加する管理設定ファイルまたは Claude Code の MDM ポリシーを選択し、[SSH セッションでフックを強制する](#enforce-hooks-in-ssh-sessions)で、Claude Code がそれを適用することを確認します。

**2. フックを管理設定に追加する**

マシン上の選択した管理設定ファイルまたはポリシーにフックを追加し、フックの適用対象となる全員がそのファイルを読み取れることを確認します。

次の例は、以前に管理設定がなかった Linux マシン向けのものであるため、[`parentSettingsBehavior`](#enforce-hooks-in-ssh-sessions) も設定しています。

```json /etc/claude-code/managed-settings.json theme={null}
{
  "parentSettingsBehavior": "merge",
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/opt/claude-hooks/scripts/guard.sh"
          }
        ]
      }
    ]
  }
}
```

マシンにすでに管理設定がある場合は、`hooks` ブロックだけをそこにマージします。

**3. コピーしたスクリプトにマーカーファイルを作成させる**

新しいフックとプラグインのフックを区別するために、コピーしたスクリプトが、アクションをブロックまたは変更する直前に `$HOME` にファイルを作成するようにします。

**4. フックをテストする**

フックの適用対象となるユーザーを選び、リモートマシン上のそのユーザーの `$HOME` に、コピーしたスクリプトのマーカーファイルがまだないことを確認します。その後、そのユーザーとして Claude Desktop で新しい SSH セッションを開始します。フックがブロックまたは変更するはずの無害なアクションを試します。

**5. 結果を確認する**

次の結果が得られれば、テストは成功です。

* アクションがブロックまたは変更された
* マーカーファイルがリモートマシン上の `$HOME` にある

**6. 失敗したテストを修正する**

マーカーファイルがない場合、新しいフックはアクションをブロックも変更もしていません。[プラグインのフックとスクリプトをコピーする](#copy-a-plugins-hook-and-scripts)で、プラグインの変数、スクリプトが呼び出すプログラム、およびスクリプトのコピー先フォルダーの権限を再確認してください。その他の原因については、[フックが起動しない](https://code.claude.com/docs/ja/hooks-guide.md#hook-not-firing)を参照してください。

**7. スクリプトを元に戻してマーカーファイルを削除する**

テストが成功したら、スクリプトへの変更を元に戻し、そのファイルを削除します。

**8. フックが失敗したときにアクションをブロックする**

次に、`"command"` の横に `"onFailure": "block"` を追加し、[その設定をテスト](https://code.claude.com/docs/ja/hooks.md#block-the-action-when-a-hook-fails)します。

後でサーバー管理設定または Claude Code の MDM ポリシーの配信を開始した場合は、**管理設定の組み合わせ方を確認する**の手順を実施し、フックを再度テストしてください。

## ユーザーがコマンドからマシンを作成できるようにする

ユーザーがコマンドラインツールでリモートマシンを作成し、Claude Desktop からそれに接続できるようにするには、[`sshHostCommands`](https://code.claude.com/docs/ja/settings-reference#sshhostcommands) エントリを追加します。

`Dev box` という名前のエントリの場合、ユーザーには[環境セレクター](https://code.claude.com/docs/ja/desktop.md#start-a-session)の **SSH** または **Other machines** の下に **Create Dev box** が表示されます。ユーザーが **Create Dev box** を選択すると、Desktop はユーザーのコンピューター上でコマンドを実行し、コマンドが出力したホストへの SSH 接続を保存して接続します。この項目は[ローカルセッション](#turn-off-local-sessions)がオフの間は表示されず、[設定リファレンス](https://code.claude.com/docs/ja/settings-reference.md#sshhostcommands)に記載されているバージョンとアカウントが必要です。

> [!WARNING]
>
> Desktop はマシンを停止または削除しません。各マシンは、誰かがツールで削除するまで実行を続け、費用が発生し続ける可能性があります。コマンドがマシンを作成したものの Desktop がそのホストを保存しなかった場合も、マシンは残ります。

### リモートマシンを作成するコマンドを記述する

ユーザーが Claude Desktop からリモートマシンを作成できるようにするには、`sshHostCommands` エントリの `command` に、マシンを作成して[そのホストを出力する](#output-that-desktop-reads-from-a-command)プログラムと引数を設定します。

プログラムの指定方法はプラットフォームによって異なります。

| 使用するもの | macOS と Linux | Windows |
| - | - | - |
| プログラム | ユーザーのログインシェルがエクスポートする `PATH` 上の名前、または絶対パス | ドライブ文字から始まる `.exe`、`.cmd`、`.bat` ファイルの絶対パス。JSON では、各バックスラッシュを 2 回書くか、`/` を書きます。 |
| パイプ、変数、引用符付きの引数などのシェル構文 | シバン（`#!`）行を持つ実行可能なスクリプトに記述し、`command` にその絶対パスを設定します | Desktop が `cmd.exe` を通じて実行する `.cmd` または `.bat` ファイルに記述します |

パスの引用符、ターミナル入力、実行時間に関する Desktop の制限に合わせてコマンドを記述します。

* **スペースを含むパス**: パスを一重引用符で囲みます。引用符（一重・二重とも）には Claude Desktop v4.16336.0 以降が必要で、プログラムのパスを囲む場合にのみ機能します。
* **ターミナルなし**: Desktop はターミナルや入力なしでプログラムを起動します。プログラムでユーザーのサインインが必要な場合は、先にターミナルからサインインしてもらいます。
* **時間制限**: Desktop は 10 分後にプログラムを停止します

配布する前にエントリを試すには、自分のコンピューターの `~/.claude/settings.json`（Windows では `%USERPROFILE%\.claude\settings.json`）に追加します。

次の macOS と Linux 向けの例では、Dev box という名前の `sshHostCommands` エントリを追加します。コマンド `acme-dev create` はツールを表し、`~/project` はコマンドが作成する各マシン上で Desktop が選択するフォルダーです。

```json ~/.claude/settings.json theme={null}
{
  "sshHostCommands": [
    {
      "id": "devbox",
      "name": "Dev box",
      "command": "acme-dev create",
      "startDirectory": "~/project"
    }
  ]
}
```

#### Claude Desktop が `sshHostCommands` コマンドから読み取る出力

`sshHostCommands` エントリのコマンドは、接続先のホストを次のいずれかの形式で標準出力に出力し、標準出力にはそれ以外は何も出力せず、終了コード 0 で終了する必要があります。

* **1 行**: `host` または `user@host`。[SSH リンク](#share-links-that-open-an-ssh-session)の `ssh_host` パラメーターと同じように記述します
* **1 つの JSON オブジェクト**: 必須の `sshHost` と省略可能な数値の `sshPort`。たとえば `{"sshHost": "dev@devbox-1234.example.com", "sshPort": 2222}` です。`sshHostCommands` エントリの `startDirectory` を置き換えるには、`startDirectory` を追加します。

### ホストキーと再利用されるホスト名

`sshHostCommands` コマンドが作成するホストについては、ホストキーのチェックをオンのままにし、それらのための `known_hosts` ファイルを維持してください。`StrictHostKeyChecking` が `no` または `accept-new` で、キーを記録するものが何もない場合、ツールがホスト名を再利用すると、ユーザーは警告なしに別のマシンに接続してしまう可能性があります。

> [!WARNING]
>
> Claude Desktop は、コンピューターの前に誰もいなくても、コマンドが作成したマシンに自動的に接続することがあります。ツールが古いホスト名を新しいマシンに割り当てると、ホストに到達できなかった間にユーザーが送信したメッセージが、その新しいマシンに送られる可能性があります。ツールがマシンを削除する前に、ユーザーに[マシンの使用を停止](#stop-using-a-machine)してもらってください。

### マシンの使用を停止する

[`sshHostCommands`](https://code.claude.com/docs/ja/settings-reference#sshhostcommands) エントリが作成したマシンを削除する前に、Claude Desktop がそのマシンに自動的に接続しないよう、ユーザーに次の手順を実施してもらいます。

**1. マシンのセッションをアーカイブする**

サイドバーで、[詳細パネル](https://code.claude.com/docs/ja/desktop.md#see-session-details)にそのマシンのホストが表示されている各セッションを[アーカイブ](https://code.claude.com/docs/ja/desktop.md#archive-a-session)します。それらのセッションはアーカイブしたままにしておきます。

**2. マシンの接続を置き換えるか削除する**

これが `sshHostCommands` エントリによって作成された最新のマシンである場合、Desktop はそれをそのエントリの SSH 接続として保持するため、次のいずれかを行います。

* 別のマシンを作成する
* `sshHostCommands` エントリを削除する。管理者がデプロイしたエントリの場合は、その管理者に削除を依頼します。

Desktop でそのマシンへの残りの SSH 接続を削除するか、その接続の [`sshConfigs`](https://code.claude.com/docs/ja/settings-reference#sshconfigs) エントリを削除します。

**3. Desktop を再起動する**

Desktop を終了して再度開きます。これにより、マシンへの接続が閉じられます。

`sshHostCommands` エントリを削除したり、その `id` を変更したりした後も、そのマシン上のセッションは残るため、Desktop は引き続きそれらのマシンに接続できます。各ユーザーは、自分のセッションを自分でアーカイブする必要があります。

### `sshHostCommands` をチームにデプロイする

[`sshHostCommands`](https://code.claude.com/docs/ja/settings-reference#sshhostcommands) をチームにデプロイするには、[各コンピューター](#where-the-settings-go)の Claude Code のモバイルデバイス管理（MDM）ポリシーまたは管理設定ファイルでこのキーを設定します。Claude Desktop は、サーバー管理設定内のこのキーを無視します。

デプロイする前に、`sshHostCommands` エントリが実行するプログラムのパスを設定し、次の設定キーを確認します。

* **プログラムのパス**: エントリの `command` フィールドにプログラムのフルパスを使用します。Windows コンピューター用と、macOS および Linux コンピューター用に、別々のエントリをデプロイします。
* **`sshHostAllowlist`**: このキーを設定している場合は、エントリのコマンドが作成するすべてのマシンのホスト名に一致するパターンを追加します。そのホスト名を調べるには、ユーザーのコンピューターで `ssh -G <host>` を実行し（`<host>` はコマンドが出力するホスト）、`hostname` の行を読みます。Claude Desktop v18.35363.0 より前のバージョンでは、コマンドが出力するホストに `user@` を除いて一致するパターンも追加します。
* **[`strictPluginOnlyCustomization`](https://code.claude.com/docs/ja/settings-reference#strictpluginonlycustomization)**: 自分のエントリだけを許可し、ユーザー独自のエントリをオフにするには、このキーを `["hooks"]` に設定するか、すでにキーを設定している場合は配列に `"hooks"` を追加します。このキーは、[他の管理ソースによっては](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)、ユーザー設定、プロジェクト設定、ローカル設定からの Claude Code のフックも停止することがあります。
* **`disableAllHooks`**: このキーでフックを無効にすると、`sshHostCommands` エントリもオフになります

デプロイ後、テスト用のコンピューターで[環境セレクターを確認](#check-that-your-settings-applied)します。**SSH** または **Other machines** の下に、次のいずれかの結果が表示されます。

* **エントリの名前が付いた項目（Create Dev box など）**: ユーザーはこれを選択してマシンを作成し、接続できます
* **グレー表示の項目**: カーソルを合わせると理由が表示されます
* **項目なし**: [キーを配置した場所](#where-the-settings-go)、[ローカルセッションがオンになっている](#turn-off-local-sessions)こと、`sshHostAllowlist` が空でないことを確認してください。また、テスト用のコンピューターが、設定リファレンスの [`sshHostCommands`](https://code.claude.com/docs/ja/settings-reference#sshhostcommands) に記載されているバージョンとアカウントの要件を満たしていることも確認してください。

## SSH セッションを開くリンクを共有する

SSH ホスト上で新しいセッションを開始するための Claude Desktop のページを開くには、`claude://code/new` リンクで `ssh_host` にそのホストを設定します。SSH リンクには Claude Desktop v2.110.0 以降が必要です。

次のリンクは、ホスト `build.example.com`、ポート 2222、フォルダー `/srv/payments` を指定し、プロンプトを事前入力します。

```text theme={null}
claude://code/new?ssh_host=build.example.com&ssh_port=2222&ssh_folder=/srv/payments&q=Investigate%20the%20failed%20deploy
```

SSH リンクは次のパラメーターを受け取ります。必須なのは `ssh_host` だけです。

| パラメーター | 値 |
| - | - |
| `ssh_host` | `host` または `user@host`。**SSH host** フィールドと同じように記述します。複数の人に向けたリンクでは、各人が自分のアカウントでログインするよう、ユーザー名を省略します。`~/.ssh/config` のエイリアスは、そのエントリを持っている人にのみ機能します。 |
| `ssh_port` | 1 から 65535 までのポート番号 |
| `ssh_folder` | リモートマシン上のフォルダー。`/` または `~/` で始めるか、`~` を使用します。 |
| `q` | プロンプトボックス用の URL エンコードされたテキスト |

誰でもリンクを作成できるため、Desktop はリンクでできることを制限しています。

* **確認**: Desktop は接続を選択する前にユーザーに確認を求めます
* **プロンプト**: Desktop はユーザーがまだ送信していないテキストの代わりにプロンプトを入力しますが、プロンプトを送信はしません。先頭の `!` と `@` によるファイルメンションは、そこではプレーンテキストとして扱われます。先頭の `/` によってプロンプトがコマンドになる場合はありますが、そのコマンドはユーザーが送信した場合にのみ実行されます。
* **SSH ホスト許可リスト**: リンクは [`sshHostAllowlist`](#restrict-which-ssh-hosts-users-can-connect-to) キーを回避しません。Desktop は接続時にこのキーをチェックします

リンクを開く人には、確認する前にホストとフォルダーを、送信する前にプロンプトと選択されている環境を確認するよう伝えてください。

## 関連リソース

* [Claude Desktop の SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)
* [SSH セッションのトラブルシューティング](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md)
* [管理設定](https://code.claude.com/docs/ja/managed-settings.md)
