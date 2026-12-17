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
| SSH サーバー | 一部の機能と接続で必要となる SFTP が有効になっていること。Linux または macOS のリモートマシンで SFTP がない場合、画像やドキュメントのプレビュー、ファイルの添付、差分ビューの使用、[手元のコンピューターのプラグイン](https://code.claude.com/docs/ja/desktop-ssh-admin.md#plugins-and-skills-that-desktop-copies)の使用ができません。手元のコンピューターが Windows で、[Claude Desktop の組み込み SSH クライアント](#use-your-ssh-config-keys-or-a-jump-host)を使用する場合は、SFTP がないと接続できません。 |
| ホームディレクトリ | Claude Code は `~/.claude/remote/` から実行されるため、`noexec` でマウントされていないファイルシステム上に約 1 GB の空き容量があること。初回接続時に、Desktop はそこに Claude Code と[ヘルパープログラム](https://code.claude.com/docs/ja/desktop-ssh-admin.md#what-claude-desktop-puts-on-a-remote-machine)をインストールします。 |
| シェル | アカウントに設定されたシェルが [SSH 経由で送信されたコマンドを実行](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#failure-after-login)できること。 |
| ネットワーク | [Claude Code に必要なネットワークアクセス](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)があること。リモートマシンが Linux で、プロキシまたは CA 証明書が必要な場合は、[SSH セッション用に設定](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#set-a-proxy-or-a-ca-certificate-for-ssh-sessions)してください。 |

## リモートマシンに接続してセッションを開始する

リモートマシン上でセッションを開始するには、Claude Desktop で SSH 接続を追加し、そのマシン上のフォルダーを選択して、タスクを送信します。

> [!WARNING]
>
> 信頼できるマシンにのみ接続してください。リモートマシンを乗っ取った人物は、接続を切断した後でも、Claude 内でユーザーになりすますことができます。接続している間は、その人物が手元のコンピューター上で Claude の一部のツールを使用することもできます。

接続してセッションを開始するには、次の手順に従います。

**1. Add SSH connection ダイアログを開く**

Desktop の **Code** タブで、ツールチップに **Runs on** または **Environment** と表示される[環境セレクター](https://code.claude.com/docs/ja/desktop.md#start-a-session)を開きます。

**Add SSH connection** を選択します。表示されない場合は、先に **Other machines** サブメニューを開きます。

**2. ホストを入力する**

**SSH host** フィールドに、`devbox` のような `~/.ssh/config` の名前、または `dev@build.example.com` のような `user@hostname` を入力します。

`ssh` コマンドでポート、ユーザー、キーファイルのみを指定している場合は、`ssh -p 2222 -i ~/.ssh/id_ed25519 dev@build.example.com` のようにコマンド全体を貼り付けることができます。`-J` などそれ以外のオプションがある場合は、すべての設定を [`~/.ssh/config`](#use-your-ssh-configuration) の `Host` エントリにまとめ、そのエントリの名前を入力します。

**3. 接続をテストする**

**Test connection** を選択します。

Desktop の接続中に、次のダイアログが表示されることがあります。

* `Connect to SSH host?`: 信頼できるホストの場合にのみ **Connect** を選択します
* `Connect to <host> for the first time?`: **Trust and connect** を選択する前に[ホストキーを確認](#check-a-remote-machines-host-key)します
* `ssh` が必要とする場合はログインプロンプト: パスワード、キーのパスフレーズ、またはワンタイムコードを入力します

`Connection failed` が表示された場合は、[SSH セッションのトラブルシューティング](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md)を参照してください。

**4. 接続を保存する**

新しいセッションが [worktree](https://code.claude.com/docs/ja/desktop.md#run-a-session-in-its-own-worktree) を使用するときに Desktop がそれを作成する場所を選ぶには、オプションの **Worktree folder** フィールドに `~/worktrees` などのリモートマシン上のフォルダーを入力します。Windows のリモートマシンでは、Desktop はこのフィールドを無視し、プロジェクトフォルダー内に worktree を作成します。

**Add SSH connection** を選択して接続を保存します。

**5. プロジェクトフォルダーを選択する**

保存後に **Select remote folder** ダイアログが自動で開かない場合は、環境セレクターの横にある **Choose folder** を選択します。メニューが開いた場合は、**Folders** が表示されていればそれを選択し、次に接続名が付いた **Open a folder on** 項目を選択します。

**Select remote folder** ダイアログで、コードを含むフォルダーを開き、**Select folder** を選択します。

**6. ワークスペースの信頼ダイアログに応答する**

Desktop が `Trust this workspace?` と尋ねた場合、フォルダーの内容を信頼できるなら **Trust workspace** を選択します。

**7. セッションを開始する**

プロンプトボックスにタスクを入力し、**Enter** を押します。

### リモートマシン上の開発サーバーを開く

リモートマシンの開発サーバーをブラウザーで開くには、そのポートを手元のコンピューターに[転送](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#reach-a-port-on-the-remote-machine)します。

### 既存の接続で worktree フォルダーを設定する

既存の SSH 接続で worktree フォルダーを設定するには、その設定を開きます。[環境セレクター](https://code.claude.com/docs/ja/desktop.md#start-a-session)を開き、**SSH** または **Other machines** の下にある接続にカーソルを合わせて、歯車アイコンをクリックします。**Edit connection…** が表示された場合は、それを選択します。**Worktree folder** に `~/worktrees` などのリモートマシン上のフォルダーを入力し、**Save changes** を選択します。

組織がセッションで使用できるフォルダーを制限している場合、Desktop はこのフィールドを非表示にし、worktree をプロジェクト内に作成します。[Windows のリモートマシン](https://code.claude.com/docs/ja/desktop-ssh-admin.md#windows-remote-machines)では、Desktop はこのフィールドを無視し、プロジェクトフォルダー内に worktree を作成します。

### 新しいホストキーを確認する

新しいホストキーを確認するには、Claude Desktop または `ssh` が表示するフィンガープリントを、マシン自体のフィンガープリントと比較します。ホストキーとは、リモートマシンが自身がどのマシンであるかを証明するために提示するキーであり、フィンガープリントはそのキーを短い形で表したものです。

> [!WARNING]
>
> 手元のコンピューターは、信頼したホストキーを保存します。それ以降は、そのキーを提示するものに再確認なしで接続します。接続が傍受されている可能性もあるため、**Trust and connect** を選択する前にキーを確認してください。

キーの確認手順は、Desktop でもターミナルでも同じです。

**1. キーがどのマシンのものかを確認する**

Desktop のダイアログのタイトル、または `ssh` が出力するメッセージでマシン名を確認します。タイトルが `Connect through <jump host> for the first time?` の場合、そのキーはジャンプホスト、つまり接続が経由するマシンのものです。フィンガープリントの横にある `ED25519` などのキーの種類を控えておきます。次の手順で必要になります。

**2. マシンのフィンガープリントを取得する**

確認対象の接続経由ではなく、マシン自体からフィンガープリントを取得します。

* **マシンを別の人が管理している場合**: その人にホストキーのフィンガープリントを尋ねます
* **自分で管理していて、Linux または macOS を実行している場合**: マシンのコンソールで、またはすでに信頼している接続経由で、マシン上で `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` を実行します。ECDSA または RSA のキーの場合は、`ed25519` を `ecdsa` または `rsa` に置き換えます。

**3. フィンガープリントを比較する**

2 つのフィンガープリントが一致する場合にのみ、キーを信頼します。

* **一致する場合**: Desktop で **Trust and connect** または **Trust new key** を選択するか、ターミナルで `yes` と応答します
* **一致しない場合、または確認できない場合**: 接続しないでください。Desktop で **Cancel** を選択するか、ターミナルで `no` と応答します。マシンを別の人が管理している場合は、表示されたフィンガープリントをその人に伝えてください。

トラブルシューティングの手順からここに来た場合は、どちらの結果になってもその手順に戻ってください。

### SSH 設定、キー、またはジャンプホストを使用する

Windows での一部のケースを除き、Claude Desktop は手元のコンピューター上の `ssh` プログラムを実行して接続するため、SSH 設定、キー、SSH エージェント、ジャンプホストが使用されます。

**SSH host** フィールドに `Host` エントリの名前を入力すると、`IdentityFile`、`CertificateFile`、`ProxyCommand`、[`ProxyJump`](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting#timeout-through-a-jump-host) など、そのエントリの設定で接続します。SSH 設定でリモートマシンに対して Kerberos サインインを有効にしている場合は、それも機能します。

> [!NOTE]
>
> Windows で Claude アカウントを使ってサインインしている場合、次のいずれかに該当するときは、Microsoft の OpenSSH クライアントではなく組み込みの SSH クライアント経由で接続します。
>
> * Desktop を Microsoft Store からインストールした
> * Microsoft の OpenSSH 9.4 以降がない
>
> 組み込みクライアントは、`ProxyJump`、Kerberos、SSH 証明書（`CertificateFile`）など、一部の構成をサポートしていません。これらのいずれかが必要な場合、または組み込みクライアントが SSH 設定内の別の設定を無視する場合は、[Microsoft の OpenSSH クライアント経由で接続](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#connect-on-windows-without-the-openssh-client)してください。

転送と `RemoteCommand` は、ターミナルでの `ssh` とは動作が異なります。

* **転送**: リモートマシンへの接続では、SSH 設定の内容にかかわらず、Desktop はエージェント転送、ポート転送、X11 転送をオフにします。`ssh` を実行する `ProxyCommand` を介する場合など、一部の転送は[オンのままになる](https://code.claude.com/docs/ja/desktop-ssh-admin.md#forwarding-that-desktop-doesnt-turn-off)ことがあります。
* **`RemoteCommand`**: Desktop はこれを実行しません。コンテナに入るためにこれを使用している場合は、[コンテナ内のセッション](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#sessions-in-a-container)を参照してください。

## SSH セッションでプラグイン、MCP サーバー、スキル、フックを使用する

### Desktop のプラグイン、コネクタ、MCP サーバー

SSH セッションでは、Claude Desktop のプラグイン、コネクタ、MCP サーバーを次のように使用できます。

* **プラグインとスキル**: 各セッションの開始時に、Desktop は有効になっている[ユーザースコープ](https://code.claude.com/docs/ja/plugins/install.md#choose-an-install-scope)のプラグインの大部分と、Claude アカウントの[プラグイン](https://code.claude.com/docs/ja/plugins/install.md#plugins-from-your-claude-ai-account)および[スキル](https://code.claude.com/docs/ja/skills.md#how-synced-skills-behave)の大部分をリモートマシンにコピーします。セッションには、Desktop が除外したプラグインが一覧表示されます。プラグインのフックがセッション内で実行されない場合は、[SSH セッションで実行されないプラグインフック](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#plugin-hooks-that-dont-run-in-an-ssh-session)を参照してください。
* **Claude アカウントの[コネクタ](https://code.claude.com/docs/ja/desktop.md#connect-external-tools)**: コネクタの呼び出しは通常、手元のコンピューター上の Desktop を経由するため、タスクがコネクタを呼び出す間は Desktop をリモートマシンに接続したままにします
* **`claude_desktop_config.json` の MCP サーバー**: これらのサーバーのほとんどはリモートマシン上で起動するため、サーバーが実行するコマンドをそのマシンにインストールします。セッションにサーバーが見当たらない場合は、[その理由を確認](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#mcp-servers-that-are-missing-or-wait-for-sign-in)してください。

> [!WARNING]
>
> Desktop はコピーするプラグインとスキルを秘匿化しないため、プラグインの `.mcp.json` などコピーされるファイル内のシークレットもコピーされます。それらのファイルを託せるマシンにのみ接続してください。
>
> Desktop は、`claude_desktop_config.json` にある各 MCP サーバーの引数と、`MCP_` で始まる環境変数も、そのままリモートマシンに送信します。リモートマシンにそれらのシークレットを託せる場合を除き、シークレットをそこに含めないでください。

### スキル、フック、MCP サーバー、Git 認証情報をセットアップする

Claude Desktop は、以下のスキル、フック、設定、MCP サーバー、Git 認証情報を手元のコンピューターからコピーしないため、リモートマシン上でセットアップしてから新しいセッションを開始してください。

* **スキル、フック、設定**: `~/.claude/skills/` フォルダーをリモートマシンの `~/.claude/` にコピーし、`~/.claude/settings.json` のフックやその他の設定を、リモートマシン上の同じファイルにコピーします。フックスクリプトもコピーし、フック内のスクリプトパスを更新してください。
* **MCP サーバー**: `~/.claude.json` またはプロジェクトの `.mcp.json` にあるサーバーをリモートマシン上の同じファイルに追加し、それらのサーバーが実行するコマンドをそのマシンにインストールします
* **Git 認証情報**: Desktop は SSH エージェント転送をオフにして接続するため、`git push` など認証情報を必要とするコマンド用に、リモートマシン上で認証情報をセットアップします

Desktop を通じてサインインするのは SSH セッション自体だけなので、フックやスクリプトが `claude` を実行する場合は、リモートマシン上でも [Claude Code にサインイン](https://code.claude.com/docs/ja/authentication.md)してください。そのサインインは、リモートマシン上でログアウトするまで保存されます。

## タスクを実行したままにする

ノートパソコンを閉じたり、オフラインになったり、Claude Desktop を終了したりしても、タスクはリモートマシン上で実行を続けられます。Desktop が接続している間にセッションをアーカイブまたは削除すると、タスクは停止します。

リモートマシンが再起動した場合、またはそのマシンが SSH 接続の終了時にプロセスを終了させる場合、タスクは停止します。

* **Linux のリモートマシン**: systemd-logind の `KillUserProcesses` 設定が `yes` で、自分のユーザーに適用されているかどうかを、マシンの管理者に確認してください。該当する場合は、[自分のユーザーを除外する](https://code.claude.com/docs/ja/desktop-ssh-admin.md#when-the-processes-stop)よう依頼してください。
* **[Windows のリモートマシン](https://code.claude.com/docs/ja/desktop-ssh-admin.md#windows-remote-machines)**: SSH サーバーが、プログラムをそれを起動した接続より長く存続させることがわかっている場合を除き、タスクの実行中は Desktop を接続したままにします

### タスクを一晩実行したままにする

タスクを夜間に実行し続けるには、リモートマシン上で Claude Code のサインイン状態を維持してください。サインインの有効期限が切れている間はタスクを続行できないためです。コンピューター上の Claude Desktop が Claude Code へのサインインを代わりに行います。ただし、組織が Desktop を[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)上で実行している場合は除きます。その場合は、[サードパーティ SSH ガイド](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions)を参照してください。

Desktop は、最大 30 日間有効なサインインを Claude Code に付与できるため、コンピューターがスリープ中または電源オフでもタスクを実行し続けられます。このサインインはすべてのプランや組織で利用できるわけではありません。利用できる場合は、SSH 接続を保存した状態で次回 Desktop にサインインしたときに付与されます。早く取得したい場合は、タスクを実行している SSH セッションがない間に、Desktop からサインアウトして再度サインインしてください。

Desktop は長期間のサインインがあるかどうかを表示しないため、離席する前に次のいずれかも行ってください。

* **タスクに必要な時間が 6 時間以内の場合**: ノートパソコンを閉じるか Desktop を終了する前に、最後のメッセージを送信し、Claude が応答を開始してから 2 分間待ちます。これにより、Desktop がサインインを更新できます。
* **タスクに必要な時間が 6 時間を超える場合**: Desktop がサインインを更新できるのは、Desktop が実行中でサインインしており、マシンに接続している間だけなので、Desktop を接続したままにします。コンピューターはスリープさせず、オンラインのまま、蓋を開けた状態にしておきます。リモートマシンおよび[ジャンプホスト](#use-your-ssh-configuration)には、プロンプトなしで機能するログインを使用して、ネットワークが切断された後に Desktop が自動で再接続できるようにします。

Desktop はサインインの残り時間を表示しないため、停止させてはならないタスクには[クラウドセッション](https://code.claude.com/docs/ja/desktop.md#run-long-running-tasks-in-the-cloud)を開始してください。

### 切断前にタスクを準備する

長時間のタスクを開始する前に Claude Desktop を更新してください。タスクの実行中に更新されると、タスクに再接続できないことがあります。

次の要因により、離席中にタスクが遅延または終了したり、Desktop がタスクに再接続できなくなったりすることがあります。

* **権限プロンプト**: 権限プロンプトを減らすには、利用可能であれば [Auto モード](https://code.claude.com/docs/ja/desktop.md#choose-a-permission-mode)を選択するか、リモートマシン上の `~/.claude/settings.json` に[許可ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)を追加します
* **その他の権限プロンプト**: Claude Code にプロンプトを表示させる代わりにステップを拒否させるには、セッションを開始する前に、リモートマシン上の `~/.claude/settings.json` で [`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) を `true` に設定します。このキーを削除するまでは、ユーザーがその場で応答できる状況でも、Claude Code はそれらのステップを拒否します。Claude は、[ユーザーに質問したり計画を提示したりするツール](https://code.claude.com/docs/ja/settings-reference.md#what-else-denyinsteadofprompting-stops)なしで作業します。[リモートマシン上](https://code.claude.com/docs/ja/desktop-ssh-admin.md#files-and-processes-on-the-remote-machine)に Claude Code v2.1.319 以降が必要です。
* **質問と計画**: どの権限モードでも、Claude は停止してユーザーを待つことがあります。たとえば、[`permissions.denyInsteadOfPrompting`](https://code.claude.com/docs/ja/settings-reference#permissions-denyinsteadofprompting) が設定されていない場合の質問や計画です
* **worktree とフォルダー制限**: Desktop が切断されている間は worktree 内での編集が失敗することがあるため、[worktree](https://code.claude.com/docs/ja/desktop.md#run-a-session-in-its-own-worktree) なしでセッションを開始します。組織がセッションで使用できるフォルダーを制限している場合は、worktree の有無にかかわらず、切断中に編集、読み取り、検索が失敗することがあるため、Desktop を接続したままにします。
* **ワークフロー**: Desktop が切断されている間は、新しいワークフローが最大 10 分後に失敗することがあるため、タスクが[ワークフロー](https://code.claude.com/docs/ja/workflows.md)を開始する場合は Desktop を接続したままにします
* **ログインノード**: **SSH host** がクラスターのログインノードなど複数のマシンにつながる場合は、代わりに 1 台のマシンのホスト名を保存して、Desktop がタスクを実行しているマシンに再接続するようにします
* **[コネクタ](https://code.claude.com/docs/ja/desktop.md#connect-external-tools)**: コネクタの呼び出しは通常 Desktop を経由し、Desktop が切断されている間は失敗することがあるため、タスクがコネクタを呼び出す場合は Desktop を接続したままにします

### 戻ってきたらタスクを続行する

実行したままにしていたタスクを続行するには、Claude Desktop でそのタスクの SSH セッションを開きます。

`Claude Code on <host> stopped when its sign-in ended` などでタスクが完了前に停止した場合は、**Try again** を選択するか、メッセージを送信します。セッションに `Claude can’t edit files` と表示された場合は、新しいセッションを開始してください。

## 次のステップ

* [SSH セッションのトラブルシューティング](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md): 接続が失敗したりタスクが停止したりしたときに Desktop が表示する内容を調べます
* [組織の SSH セッションを管理する](https://code.claude.com/docs/ja/desktop-ssh-admin.md): 組織内のユーザーが接続できる SSH ホストを制限します
