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

# Claude Desktop での SSH セッション

> Claude Desktop から SSH 経由でリモートマシン上の Claude Code を実行し、そこでタスクを実行したままにします。

SSH セッションでは、手元のコンピューター上の Claude Desktop で作業しながら、開発用マシンやクラウド VM などのリモートマシン上で Claude Code を実行します。そのマシン上のコードを扱う場合や、ノートパソコンを閉じた後もタスクを実行し続けたい場合に使用します。

> [!NOTE]
>
> 組織が Amazon Bedrock などの[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)上で Desktop を運用している場合は、[サードパーティ向け SSH ガイド](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions)に従って SSH セッションをセットアップしてください。

## リモートマシンの要件

SSH セッションを開始するには、手元のコンピューターのターミナルから `ssh` でログインできるリモートマシンが必要です。

リモートマシンには、さらに次のものも必要です。

| コンポーネント | 要件 |
| - | - |
| プラットフォーム | x86\_64 または arm64 上の Linux、macOS、または Windows で、[システム要件](https://code.claude.com/docs/ja/setup.md#system-requirements)を満たしていること。リモートマシンが Windows の場合は、[動作が異なる点](https://code.claude.com/docs/ja/desktop-ssh-admin.md#windows-remote-machines)を確認してください。 |
| SSH サーバー | SFTP が有効になっていること |
| ホームディレクトリ | `noexec` でマウントされていないファイルシステム上に約 1 GB の空き容量があること。初回接続時に、Claude Desktop は `~/.claude/remote/` に Claude Code と[ヘルパープログラム](https://code.claude.com/docs/ja/desktop-ssh-admin.md#what-claude-desktop-puts-on-a-remote-machine)をインストールします。 |
| シェル | アカウントに設定されたシェルが [SSH 経由で送信されたコマンドを実行](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#failure-after-login)できること。 |
| ネットワーク | [Claude Code に必要なネットワークアクセス](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)があること。リモートマシンが Linux で、プロキシまたは CA 証明書が必要な場合は、[SSH セッション用に設定](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#set-a-proxy-or-a-ca-certificate-for-ssh-sessions)してください。 |

## リモートマシンに接続してセッションを開始する

リモートマシン上でセッションを開始するには、Claude Desktop で SSH 接続を追加し、そのマシン上のフォルダーを選択して、タスクを送信します。

> [!WARNING]
>
> 信頼できるマシンにのみ接続してください。リモートマシンを乗っ取った人物は、接続を切断した後でも、Claude 内でユーザーになりすますことができます。接続している間は、その人物が手元のコンピューター上で Claude の一部のツールを使用することもできます。

接続してセッションを開始するには、次の手順に従います。

**1. Add SSH connection ダイアログを開く**

Desktop の **Code** タブで、ツールチップに **Runs on** または **Environment** と表示される[環境セレクター](https://code.claude.com/docs/ja/desktop.md#start-a-session)を開きます。セレクターが表示されていない場合は、プロンプトボックスの下にある最初のコントロールであるフォルダーメニューを開き、次に **Environments** サブメニューを開きます。

**Add SSH connection** を選択します。表示されない場合は、先に **Other machines** サブメニューを開きます。

**2. ホストを入力する**

**SSH host** フィールドに、次のいずれかを入力します。

* `devbox` のような `~/.ssh/config` の名前
* `dev@build.example.com` のような `user@hostname` 形式のアドレス
* `ssh -p 2222 -i ~/.ssh/id_ed25519 dev@build.example.com` のように、ポート、ユーザー、キーファイルのみを指定する `ssh` コマンド

`-J` などそれ以外の `ssh` オプションについては、[`~/.ssh/config`](#use-your-ssh-configuration) の `Host` エントリを使用します。

**3. 接続をテストする**

**Test connection** を選択します。

Desktop の接続中に、次のダイアログが表示されることがあります。

* `Connect to SSH host?`: 信頼できるホストの場合にのみ **Connect** を選択します
* `Connect to <host> for the first time?`: **Trust and connect** を選択する前に[ホストキーを確認](#check-a-remote-machines-host-key)します
* `ssh` が必要とする場合はログインプロンプト: パスワード、キーのパスフレーズ、またはワンタイムコードを入力します

`Connection failed` が表示された場合は、[SSH セッションのトラブルシューティング](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md)を参照してください。

**4. 接続を保存する**

**Add SSH connection** ボタンを選択します。

**5. プロジェクトフォルダーを選択する**

**Select remote folder** ダイアログで、コードを含むフォルダーを開き、**Select folder** を選択します。

ダイアログが表示されない場合は、環境セレクターの横にある **Choose folder** を選択します。メニューが開いた場合は、**Folders** が表示されていればそれを選択し、次に接続に対応する **Open a folder on** 項目を選択します。

**6. ワークスペースの信頼ダイアログに応答する**

Desktop が `Trust this workspace?` と尋ねた場合、フォルダーの内容を信頼できるなら **Trust workspace** を選択します。

**7. セッションを開始する**

プロンプトボックスにタスクを入力し、**Enter** を押します。

### リモートマシン上の開発サーバーを開く

リモートマシンの開発サーバーをブラウザーで開くには、そのポートを手元のコンピューターに[転送](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#reach-a-port-on-the-remote-machine)します。

### 既存の接続で worktree フォルダーを設定する

リモートマシン上で Desktop が [worktree](https://code.claude.com/docs/ja/desktop.md#run-a-session-in-its-own-worktree) を作成する場所を選ぶには、次の手順に従います。

**1. 接続の設定を開く**

[環境セレクター](https://code.claude.com/docs/ja/desktop.md#start-a-session)で、**SSH** または **Other machines** の下にある接続にカーソルを合わせて、歯車アイコンをクリックします。**Edit connection…** が表示された場合は、それを選択します。

**2. フォルダーを入力する**

**Worktree folder** フィールドに `~/worktrees` などのリモートマシン上のフォルダーを入力し、**Save changes** を選択します。

Windows のリモートマシンの場合、または組織がセッションで使用できるフォルダーを制限している場合、Desktop は worktree をプロジェクトフォルダー内に作成します。

### 新しいホストキーを確認する

ホストキーは、接続先がどのマシンであるかを証明するものです。新しいホストキーを確認するには、Claude Desktop または `ssh` が表示するフィンガープリントを、マシン自体のフィンガープリントと比較します。

Desktop のダイアログまたは `ssh` のメッセージにはマシン名が表示されます。これは[ジャンプホスト](#use-your-ssh-configuration)の場合もあります。そのマシン自体のフィンガープリントを取得するには、次のいずれかを行います。

* **マシンを別の人が管理している場合**: その人にホストキーのフィンガープリントを尋ねます
* **自分で管理していて、Linux または macOS を実行している場合**: マシンのコンソールで、またはすでに信頼している接続経由で、マシン上で `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` を実行します。ECDSA または RSA のキーが表示された場合は、`ed25519` を `ecdsa` または `rsa` に置き換えます。

フィンガープリントが一致する場合は、Desktop で **Trust and connect** または **Trust new key** を選択するか、ターミナルで `yes` と応答します。

> [!WARNING]
>
> フィンガープリントが異なる場合、または確認できない場合は、接続しないでください。何者かが接続を傍受している可能性があります。

### SSH 設定、キー、またはジャンプホストを使用する

Windows での一部のケースを除き、Claude Desktop は手元のコンピューター上の `ssh` プログラムを実行して接続するため、SSH 設定、キー、SSH エージェント、ジャンプホストが使用されます。

**SSH host** フィールドに `Host` エントリの名前を入力すると、`IdentityFile`、`CertificateFile`、`ProxyCommand`、[`ProxyJump`](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting#timeout-through-a-jump-host) など、そのエントリの設定で接続します。SSH 設定でリモートマシンに対して Kerberos サインインを有効にしている場合は、それも機能します。

> [!NOTE]
>
> Windows で Claude アカウントを使ってサインインしている場合、Desktop を Microsoft Store からインストールしたときなどに、Desktop は `ssh` ではなく組み込みの SSH クライアントを使用することがあります。`ProxyJump`、Kerberos、SSH 証明書（`CertificateFile`）などの構成を使用するには、[Microsoft の OpenSSH クライアント経由で接続](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#connect-on-windows-without-the-openssh-client)してください。

転送と `RemoteCommand` は、ターミナルでの `ssh` とは動作が異なります。

* **転送**: リモートマシンへの接続では、Desktop はエージェント転送、ポート転送、X11 転送をオフにします。[オンのままになるもの](https://code.claude.com/docs/ja/desktop-ssh-admin.md#forwarding-that-desktop-doesnt-turn-off)を参照してください。
* **`RemoteCommand`**: Desktop はこれをスキップします。コンテナに入るためにこれを使用している場合は、[コンテナ内のセッション](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#sessions-in-a-container)を参照してください。

## SSH セッションでプラグイン、MCP サーバー、スキル、フックを使用する

Claude Desktop はセットアップの一部を SSH セッションに持ち込みます。残りはリモートマシン上でセットアップします。

### Desktop のプラグイン、コネクタ、MCP サーバー

SSH セッションでは、Claude Desktop のプラグイン、コネクタ、MCP サーバーを次のように使用できます。

* **プラグインとスキル**: 各セッションの開始時に、Desktop は有効になっている[ユーザースコープ](https://code.claude.com/docs/ja/plugins/install.md#choose-an-install-scope)のプラグインの大部分と、Claude アカウントの[プラグイン](https://code.claude.com/docs/ja/plugins/install.md#plugins-from-your-claude-ai-account)および[スキル](https://code.claude.com/docs/ja/skills.md#how-synced-skills-behave)の大部分をリモートマシンにコピーします。セッションには、Desktop が除外したプラグインが一覧表示されます。プラグインのフックがセッション内で実行されない場合は、[SSH セッションで実行されないプラグインフック](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#plugin-hooks-that-dont-run-in-an-ssh-session)を参照してください。
* **Claude アカウントの[コネクタ](https://code.claude.com/docs/ja/desktop.md#connect-external-tools)**: Desktop がリモートマシンに接続している間に機能します
* **`claude_desktop_config.json` の MCP サーバー**: これらのサーバーのほとんどはリモートマシン上で起動するため、サーバーが実行するコマンドをそのマシンにインストールします。セッションにサーバーが見当たらない場合は、[その理由を確認](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#mcp-servers-that-are-missing-or-wait-for-sign-in)してください。

> [!WARNING]
>
> Desktop はプラグインとスキルのファイルをそのままコピーし、`claude_desktop_config.json` にある MCP サーバーの引数と `MCP_` 環境変数をリモートマシンに送信します。リモートマシンにそれらのシークレットを託せる場合を除き、シークレットをそこに含めないでください。

### スキル、フック、MCP サーバー、Git 認証情報をセットアップする

Claude Desktop は以下を手元のコンピューターからコピーしないため、リモートマシン上でセットアップしてから新しいセッションを開始してください。

* **`~/.claude/skills/` のスキル**: このフォルダーをリモートマシンの `~/.claude/` にコピーします
* **`~/.claude/settings.json` のフックと設定**: リモートマシン上の同じファイルにコピーします。フックスクリプトもコピーし、フック内のスクリプトパスを更新してください。
* **`~/.claude.json` またはプロジェクトの `.mcp.json` にある MCP サーバー**: リモートマシン上の同じファイルに追加し、それらのサーバーが実行するコマンドをそのマシンにインストールします
* **Git 認証情報**: Desktop は SSH エージェント転送をオフにして接続するため、`git push` など認証情報を必要とするコマンド用に、リモートマシン上で認証情報をセットアップします

Desktop を通じてサインインするのは SSH セッション自体だけなので、フックやスクリプトが `claude` を実行する場合は、リモートマシン上でも [Claude Code にサインイン](https://code.claude.com/docs/ja/authentication.md)してください。そのサインインは、リモートマシン上でログアウトするまで保存されます。

## タスクを実行したままにする

ノートパソコンを閉じたり、オフラインになったり、Claude Desktop を終了したりしても、タスクはリモートマシン上で実行を続けられます。Desktop が接続している間にセッションをアーカイブまたは削除すると、タスクは停止します。

リモートマシンが再起動した場合、またはそのマシンが SSH 接続の終了時にプロセスを終了させる場合、タスクは停止します。

* **Linux のリモートマシン**: systemd-logind の `KillUserProcesses` 設定が `yes` で、自分のユーザーに適用されているかどうかを、マシンの管理者に確認してください。該当する場合は、[自分のユーザーを除外する](https://code.claude.com/docs/ja/desktop-ssh-admin.md#when-the-processes-stop)よう依頼してください。
* **[Windows のリモートマシン](https://code.claude.com/docs/ja/desktop-ssh-admin.md#windows-remote-machines)**: Microsoft の OpenSSH Server 9.5 では、接続が閉じてもタスクは実行を続けます。別のバージョンまたは別の SSH サーバーの場合は、SSH サーバーが、プログラムをそれを起動した接続より長く存続させることがわかっている場合を除き、タスクの実行中は Desktop を接続したままにします。

### タスクを一晩実行したままにする

Claude アカウントを使用している場合、Claude Desktop がリモートマシン上の Claude Code にサインインし、そのサインインの有効期限が切れるとタスクは待機または停止します。一部のプランや組織では、最大 30 日間有効なサインインが付与されます。該当する場合は、SSH 接続を保存した状態で次回 Desktop にサインインしたときに付与されます。

Desktop は長期間のサインインがあるかどうかを表示しないため、離席する前に次のいずれかを行ってください。

* **タスクに必要な時間が 6 時間以内の場合**: ノートパソコンを閉じるか Desktop を終了する前に、最後のメッセージを送信し、Claude が応答を開始してから 2 分間待ちます。これにより、Desktop がサインインを更新できます。
* **タスクに必要な時間が 6 時間を超える場合**: Desktop がサインインを更新できるよう、Desktop を実行したまま接続した状態にし、コンピューターはスリープさせず、オンラインのまま、蓋を開けた状態にしておきます。マシンおよびジャンプホストには、パスワード、パスフレーズ、コードを求めないログインを使用して、ネットワークが切断された後に Desktop が再接続できるようにします。

Desktop はサインインの残り時間を表示しないため、停止させてはならないタスクには[クラウドセッション](https://code.claude.com/docs/ja/desktop.md#run-long-running-tasks-in-the-cloud)を開始してください。

### 権限プロンプトと質問を減らす

どの権限モードでも、Claude は停止してユーザーに何かを尋ねることがあります。離席中に Claude が尋ねる頻度を減らすには、次のいずれかまたは両方を行います。

* **より多くのステップを許可する**: [auto モード](https://code.claude.com/docs/ja/desktop.md#choose-a-permission-mode)を選択するか、リモートマシン上の `~/.claude/settings.json` に[許可ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)を追加します
* **承認が必要なステップを拒否する**: セッションを開始する前に、リモートマシンの `~/.claude/settings.json` で [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) を `true` に設定します。リモートマシン上に Claude Code v2.1.319 以降が必要です。

`permissions.denyInsteadOfPrompting` キーを設定した場合は、戻ってきたら削除してください。削除するまでは、Claude Code はユーザーの承認が必要なステップを拒否し、[質問ツールと計画ツールを省略します](https://code.claude.com/docs/ja/settings-reference.md#what-else-denyinsteadofprompting-stops)。

### 切断前にタスクを準備する

次の要因により、離席中にタスクが遅延または終了したり、Claude Desktop がタスクに再接続できなくなったりすることがあります。

* **Desktop の更新**: 更新時に実行中だったタスクに Desktop が常に再接続できるとは限らないため、長時間のタスクを開始する前に Desktop を更新します
* **worktree**: Desktop が切断されている間は worktree 内での編集が失敗することがあるため、[worktree](https://code.claude.com/docs/ja/desktop.md#run-a-session-in-its-own-worktree) なしでセッションを開始します
* **フォルダー制限**: 組織がセッションで使用できるフォルダーを制限している場合は、Desktop を接続したままにします。そうしないと、Claude がファイルの編集や読み取りに失敗することがあります
* **ワークフロー**: Desktop が切断されている間は新しいワークフローが失敗することがあるため、タスクが[ワークフロー](https://code.claude.com/docs/ja/workflows.md)を開始する場合は Desktop を接続したままにします
* **ログインノード**: **SSH host** がクラスターのログインノードなど複数のマシンにつながる場合は、代わりに 1 台のマシンのホスト名を保存して、Desktop がタスクを実行しているマシンに再接続するようにします
* **[コネクタ](https://code.claude.com/docs/ja/desktop.md#connect-external-tools)**: コネクタの呼び出しは通常 Desktop を経由し、Desktop が切断されている間は失敗することがあるため、タスクがコネクタを呼び出す場合は Desktop を接続したままにします

### 戻ってきたらタスクを続行する

実行したままにしていたタスクを続行するには、Claude Desktop でそのタスクの SSH セッションを開きます。

`Claude Code on <host> stopped when its sign-in ended` などでタスクが完了前に停止した場合は、**Try again** を選択するか、メッセージを送信します。セッションに `Claude can’t edit files` と表示された場合は、新しいセッションを開始してください。

## 次のステップ

* [SSH セッションのトラブルシューティング](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md): 接続が失敗したりタスクが停止したりしたときに Desktop が表示する内容を調べます
* [組織の SSH セッションを管理する](https://code.claude.com/docs/ja/desktop-ssh-admin.md): 組織内のユーザーが接続できる SSH ホストを制限します
