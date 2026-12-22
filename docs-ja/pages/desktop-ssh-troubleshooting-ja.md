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

# Claude Desktop の SSH セッションのトラブルシューティング

> Claude Desktop で失敗する SSH 接続や停止する SSH セッションを修正します。Desktop に表示されるメッセージを見つけ、その手順に従ってください。

Claude Desktop の [SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)が接続に失敗した場合や停止した場合は、メッセージに表示される指示に従ってください。指示が表示されない場合や、メッセージが再び表示される場合は、[その意味を調べてください](#find-your-message)。

> [!NOTE]
>
> `Blocked by policy` または組織の設定に関するメッセージが表示された場合は、組織の管理者にそのメッセージと [管理者向けの SSH](https://code.claude.com/docs/ja/desktop-ssh-admin.md) へのリンクを送ってください。
>
> 組織が Amazon Bedrock などのサードパーティプロバイダー上で Desktop を実行している場合は、一部の原因と手順が異なるため、[サードパーティ向け SSH ガイド](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions)も参照してください。

## メッセージを見つける

メッセージに対応するセクションを見つけるには、このページでエラーのタイトル、または `Connection failed:` の後に続く短い理由を検索してください。メッセージにホスト名が含まれている場合は、検索時にその名前を `<host>` に置き換えてください。

一致するセクションがない場合は、次のいずれかから始めてください。

* **`Couldn’t connect to <host>` というタイトルのエラー**: エラーがホストキーに言及している場合は、[変更された、または信頼されていないホストキー](#changed-or-untrusted-host-key)を参照してください。それ以外の場合は、[ターミナルで接続を試してください](#try-an-ssh-connection-in-a-terminal)。
* **短い理由付きの `Connection failed:`、または `Connection failed` のみ**: [ターミナルで接続を試してください](#try-an-ssh-connection-in-a-terminal)
* **セッションが停止した**: [停止したセッション](#stopped-sessions)を参照してください

## 接続の失敗

接続が失敗した後にエラー全文を読むには、エラーカードの **View details** を選択するか、**Test connection** ボタンの下にある **Technical details** を開きます。

### リモートマシンからの応答がない、またはホスト名が不明

次のメッセージは、コンピューターがリモートマシンへの SSH 接続を開けなかったことを意味します。

* `Host did not respond`、または `<host> didn’t respond in time`
* `Host unreachable`、または `Couldn’t reach <host>`
* `Host name not found`、または `Couldn’t find <host>`
* `Connection refused`、または `The connection to <host> was refused`
* `Connection timed out`、`Network error`、`SSH handshake failed`、または `Host closed the connection`

マシンの応答に 30 秒を超える時間がかかる場合、または[ジャンプホストや `ProxyCommand`](https://code.claude.com/docs/ja/desktop-ssh#use-your-ssh-configuration) を経由して接続する場合は、[タイムアウトとジャンプホストの失敗](#timeout-through-a-jump-host)を参照してください。それ以外の場合、またはそれでもメッセージが表示される場合は、[ターミナルで接続を試してください](#try-an-ssh-connection-in-a-terminal)。

### ターミナルで SSH 接続を試す

Claude Desktop の外でも接続が失敗するかどうかを確認するには、コンピューターのターミナルで `ssh` を実行します。Windows では、Desktop は Git Bash や WSL の `ssh` を使用しないため、PowerShell を使用してください。

エラーの **View details** の下に `ssh` コマンドが表示されている場合は、そのコマンドを実行します。

それ以外の場合は、接続の設定からコマンドを組み立てます。

**1. 接続の設定を開く**

[環境セレクター](https://code.claude.com/docs/ja/desktop.md#start-a-session)を開き、**SSH** または **Other machines** の下にある接続にカーソルを合わせて、歯車アイコンをクリックします。**Edit connection…** が表示された場合は、それを選択します。

**2. 自分の値で ssh を実行する**

次の例のように、`-i` と **SSH key (optional)** の値、`-p` と **SSH port** の値、最後に **SSH host** の値を指定して `ssh -v` を実行します。

```bash theme={null}
ssh -v -i ~/.ssh/id_ed25519 -p 2222 devbox
```

キーまたはポートのフィールドが空の場合は、`-i` または `-p` を省略します。

`ssh` コマンドの結果は次のいずれかになります。

* **`ssh` が接続する**: [ターミナルでは動作するが Claude Desktop では動作しない SSH 構成](#connections-that-work-in-a-terminal-only)のいずれかを使用していないか確認してください
* **`ssh` がホストキーについて確認または警告する**: 応答する前に[ホストキーを確認してください](#check-the-host-key-from-a-terminal)
* **PowerShell で `ssh` が見つからない**: [Windows での `ProxyJump`、Kerberos、ホストキー確認のメッセージ](#proxyjump-certificates-and-kerberos-on-windows)にある、Microsoft の OpenSSH クライアントをインストールする手順に従ってください
* **`ssh` も失敗する**: 出力をリモートマシンの管理者またはネットワーク管理者に送ってください

### ログインの拒否

次のメッセージは、リモートマシンがログインを拒否したことを意味します。

* **`SSH key not accepted`、または `Check your username and SSH key for <host>`**: [接続の設定](#open-the-connections-settings)で、**SSH host** を `ssh` の後に入力する `user@hostname` または `~/.ssh/config` の名前に設定します。**SSH key (optional)** には、`-i` で渡すキーファイルを設定します。
* **`Password or code not accepted`、または `Sign in to <host> again`**: 再度サインインしてください

それでもマシンがログインを拒否する場合は、そのマシンの管理者に、ユーザー名、[`ssh -v`](#try-an-ssh-connection-in-a-terminal) の出力、サインインに使用するキーのフィンガープリントを送ってください。フィンガープリントを表示するには、`~/.ssh/id_ed25519.pub` を自分のキーファイルに置き換えて、コンピューターのターミナルで `ssh-keygen -l -f ~/.ssh/id_ed25519.pub` を実行します。

### タイムアウトとジャンプホストの失敗

`Proxy or jump host didn’t connect` または `Check the proxy or jump host for <host>` が表示された場合は、**View details** を選択してジャンプホストまたは `ProxyCommand` の出力を確認します。出力に原因が示されていない場合は、[ターミナルで接続を試してください](#try-an-ssh-connection-in-a-terminal)。

Desktop に `Change how you reach <host>’s jump host` が表示されることや、`ProxyCommand` を経由して接続するジャンプホストがパスワードやコードを要求することがあります。いずれの場合も、コンピューターの `~/.ssh/config` にある `ProxyCommand` を置き換えるか書き直してください。

* **`ProxyJump` に切り替える**: `ProxyCommand` の行を `ProxyJump <jump host>` に置き換えます
* **`ProxyCommand` を維持する**: コマンドを `ssh -W %h:%p <jump host>` として記述し、絶対パスではなく `ssh` を使用します。`-i` や `-o` などのその他のオプションは、ジャンプホスト自体の `Host` エントリに移動します。

`Connecting to <host> timed out` などで接続がタイムアウトした場合は、`ConnectTimeout` を増やします。

**1. ConnectTimeout の値を選ぶ**

ジャンプホスト、`ProxyCommand`、低速な接続には、次の `ConnectTimeout` の値が必要です。

* **ジャンプホストまたは `ProxyCommand` を経由して接続する場合**: 90 秒を超える値。スマートフォンでの承認など、ジャンプホストがユーザーを待つ時間を加算してください。
* **リモートマシンの応答に 30 秒を超える時間がかかる場合**: Desktop の `ssh` のデフォルトのタイムアウトは 30 秒であるため、その応答時間を超える値

**2. ConnectTimeout を設定する**

コンピューターの `~/.ssh/config` で、リモートマシンの `Host` エントリに `ConnectTimeout` を設定します。**SSH host** フィールドに `user@hostname` を入力した場合は、エントリを `Host hostname` という名前にします。`ssh` はホストに対して最初に見つかった値を使用するため、このエントリは `ConnectTimeout` を設定している `Host *` エントリよりも上に置いてください。

この例では、ジャンプホストと 120 秒のタイムアウトを使用しています。

```text theme={null}
Host devbox
  HostName devbox.internal.example.com
  User alice
  ProxyJump bastion.example.com
  ConnectTimeout 120
```

**3. Desktop を再起動する**

Desktop を終了して再度開きます。

リモートマシン自体がログイン時にスマートフォンでの承認を待つ場合、`ConnectTimeout` をどれだけ大きく設定しても、承認に使える時間は最大 75 秒です。

### 変更された、または信頼されていないホストキー

次のメッセージは、マシンが提示した[ホストキー](https://code.claude.com/docs/ja/desktop-ssh.md#check-a-remote-machines-host-key)を Claude Desktop が拒否したことを意味します。

* `Host key changed or not trusted` または `Host key changed`
* `<host>’s host key is not trusted` または `<host>’s host key has changed`
* `SSH host key verification failed` または `Host denied (verification failed)`

> [!WARNING]
>
> 再構築または再インストールされたマシンは新しいキーを提示しますが、接続を傍受するものも同様に新しいキーを提示します。以前に接続したことがあり、マシンに何も変更がない場合は、接続しないでください。

再度接続する前にキーを確認してください。

* **Desktop に Review new key ボタンが表示される場合**: ボタンを選択し、Desktop に表示されるフィンガープリントをマシン自体のフィンガープリントと[比較](https://code.claude.com/docs/ja/desktop-ssh.md#check-a-remote-machines-host-key)します。一致する場合は **Trust new key** を選択します。これにより、そのホストに保存されているすべてのキーが置き換えられます。一致しない場合は、**Cancel** を選択し、接続しないでください。マシンを別の人が管理している場合は、Desktop に表示されたフィンガープリントをその人に伝えてください。
* **Desktop がコマンドまたは設定を示す場合**: フィンガープリントが[マシン自体のものと一致する](https://code.claude.com/docs/ja/desktop-ssh.md#check-a-remote-machines-host-key)場合にのみキーを信頼し、Desktop の指示に従ってください
* **Desktop にボタン、コマンド、設定のいずれも表示されない、`Couldn’t show the new key` が表示される、またはキーが再度拒否される場合**: [ターミナルからキーを確認してください](#check-the-host-key-from-a-terminal)

#### ターミナルからホストキーを確認する

ホストキーについて `ssh` が何を表示するかを確認するには、コンピューターの[ターミナルで接続します](#try-an-ssh-connection-in-a-terminal)。キーはコンピューターとリモートマシンの間にあるジャンプホストのものである可能性があるため、`ssh` がメッセージでどのマシンを示しているかを読み取ってください。

`ssh` がホストキーに対して応答する方法のいくつかを次に示します。

| `ssh` の動作 | 対処方法 |
| - | - |
| 接続を続けるかどうかを尋ねる | `ssh` が表示するフィンガープリントをそのマシン自体のものと[比較](https://code.claude.com/docs/ja/desktop-ssh.md#check-a-remote-machines-host-key)します。一致する場合にのみ `yes` と答えてください。異なる場合、または確認できない場合は、接続しないでください。 |
| ホストキーが変更されたと警告する | 警告のフィンガープリントをそのマシン自体のものと[比較](https://code.claude.com/docs/ja/desktop-ssh.md#check-a-remote-machines-host-key)します。異なる場合、または確認できない場合は、接続しないでください。一致する場合にのみ、警告内の `Offending <type> key in <file>:<line>` を見つけ、そのファイルをテキストエディタで開いて、その行を削除します。その後、`ssh` を再度実行します。 |
| 尋ねることなく不明なホストキーを拒否する | そのマシンの `known_hosts` 行を、確認対象の接続経由ではなく、そのマシンの管理者から入手します。`ssh` のメッセージにある名前を行のホスト名として、その行を `known_hosts` ファイルに追加し、`ssh` を再度実行します。 |
| キーについて尋ねずに、ログインするかパスワードを要求する | パスワードを入力しないでください。[`ssh` がすでに信頼しているキーを確認してください](#check-the-keys-that-ssh-already-trusts)。 |

確認したキーを `ssh` が受け入れたら、Claude Desktop で再試行します。Desktop がキーを再度拒否する場合は、[Desktop のログを取得してください](#get-claude-desktops-logs)。

#### `ssh` がすでに信頼しているキーを確認する

同じ `ssh` コマンドに `-v -S none` を追加して再実行し、パスワードは入力しないでください。出力では、`Server host key:` 行にフィンガープリントが表示され、その次の `Host '<name>' is known` 行にそのフィンガープリントが属するマシンが示されます。見つかった各フィンガープリントを、そのマシン自体のものと[比較](https://code.claude.com/docs/ja/desktop-ssh.md#check-a-remote-machines-host-key)してください。

* **ジャンプホストに `Server host key:` 行がない場合**: `ssh -v -S none <jump host>` も実行し、同じ方法でそのフィンガープリントを比較します。
* **フィンガープリントが一致しない、または確認できない場合**: 再度接続しないでください。保存されたキーを削除します。`Host '<name>' is known` の下にある `Found key in <file>:<line>` 行に、キーを含むファイルが示されています。`ssh-keygen -R "<name>" -f <file>` を実行します。ホストキーを複数のファイルに保存している場合は、それぞれからキーを削除します。ファイルを変更できない場合は、コンピューターの管理者に伝えてください。
* **すべてのフィンガープリントが一致する場合**: Desktop で再試行します。Desktop がキーを再度拒否する場合は、[Desktop のログを取得してください](#get-claude-desktops-logs)。

### 古い暗号化方式と `Incompatible SSH server`

SSH サーバーまたは自分のキーが古い暗号化方式を使用している場合、警告 `Claude may stop connecting to <host>` またはエラー `Incompatible SSH server` が表示されます。どの方式かを確認するには、警告の **Details** またはエラーの **View details** を選択します。

その方式に応じた変更を行い、Claude Desktop を終了して再度開きます。

* **`SSH key exchange`、または `no matching key exchange method`**: サーバーの OpenSSH を更新します。テキストに `jump host` とある場合は、ジャンプホストの OpenSSH を更新します。そのマシンの `sshd_config` と `/etc/ssh/sshd_config.d/` 内のファイルを確認します。リストが `-` で始まらない各 `KexAlgorithms` 行に、Claude Desktop が受け入れる `ecdh-sha2-nistp521` を追加します。いずれかを編集した場合は、`sshd` をリロードします。
* **`SSH key type ssh-dss (DSA)`**: SSH エージェントが DSA キーでサインインしています。新しいキーを追加し、DSA キーはエージェント内も含めてそのままにしておいてください。エージェントにしかコピーがない可能性があります。Windows コンピューターの PowerShell で次の手順を実行します。

  1. キーを作成するには、`ssh-keygen -t ecdsa -b 384` を実行し、デフォルトのファイル名を受け入れます。ファイルを上書きするかどうかを尋ねられた場合は `n` を入力し、以降の手順では既存の `id_ecdsa` キーを使用します。
  2. キーを SSH エージェントに読み込むには、`ssh-add` を実行します。
  3. DSA キーで接続している各 Linux または macOS サーバーにキーを追加するには、次のコマンドを実行します。`<host>` は接続の **SSH host** の値に置き換えます。接続に **SSH port** の値がある場合は、ホストの前に `-p <port>` を追加します。Windows サーバーの場合は、代わりに `id_ecdsa.pub` 内の行をアカウントの `authorized_keys` ファイルに追加します。

     ```powershell theme={null}
     cat ~/.ssh/id_ecdsa.pub | ssh -o PubkeyAcceptedKeyTypes=+ssh-dss <host> "(echo; cat) >> .ssh/authorized_keys"
     ```
  4. 新しいキーを確認するには、`ssh <host>` を実行します。手順 3 で `-p <port>` を使用した場合は、同じものを付けてください。アカウントのパスワードを入力せずにサインインできれば、キーは機能しています。

  Claude Desktop が DSA キーのサポートを終了するまで、警告が表示され続ける場合があります。それ以降は、新しいキーが使用されます。
* **`no matching` の後に `host key type`、`cipher`、または `MAC` が続く場合**: サーバーの管理者に SSH サーバーの更新を依頼してください

### SSH ログイン後のリモートセットアップの失敗

次のメッセージは、SSH ログインは成功したものの、Claude Desktop がリモートマシンの `~/.claude/remote/` に Claude Code をコピーできなかったか、そこで起動できなかったことを意味します。

* `Remote setup failed` または `Setup didn’t finish`
* `Couldn’t set up Claude Code on <host>` または `Claude Code won’t start on <host>`

メッセージ内の角括弧で示される次のコードには、それぞれ固有の手順があります。

* **`[CLI_UNRESPONSIVE]`**: 1 分待ってから再試行してください
* **`[LINE_NOT_RUN]`**: メッセージに示されている確認を行ってください。`ForceCommand` ラッパー、コマンドフィルター、またはセッションレコーダーが、シェルで実行される前に Desktop のコマンドを拒否している場合は、アカウントのコマンドをフィルタリングせずに通すようマシンの管理者に依頼してください。

その他のメッセージについては、[リモートマシンの要件](https://code.claude.com/docs/ja/desktop-ssh.md#remote-machine-requirements)を確認してください。

メッセージが再び表示される場合、またはメッセージが再試行するかマシンの管理者に問い合わせるよう示すだけの場合は、その管理者にコードを含むメッセージ全文と [Desktop のログ](#get-claude-desktops-logs)を送ってください。

## 停止したセッション

停止したタスクを続行するには、[戻ったときにタスクを続行する](https://code.claude.com/docs/ja/desktop-ssh.md#continue-a-task-when-you-come-back)を参照してください。

### セッション内のエラーカード

SSH セッション内の一部のエラーカードは、停止したセッション、見つからない会話、失われた接続、または macOS がブロックする可能性のあるフォルダーを報告します。

| カードのタイトル | 意味 | 対処方法 |
| - | - | - |
| `Session was interrupted` | たとえばリモートマシン上の Claude Code プロセスが終了したため、セッションが停止しました | カードがメッセージを再送信するよう指示している場合を除き、**Try again** を選択するか `continue` を送信します |
| `<host> doesn’t have this conversation` | Claude Code が会話の[保存された履歴](https://code.claude.com/docs/ja/sessions.md#where-transcripts-are-stored)を見つけられませんでした。履歴はデフォルトでリモートマシンの `~/.claude/projects/` にあります | SSH ユーザーの `~/.claude/projects/` が見つからない場合は、ホームディレクトリをマウントするなどして復元します。見つかった場合も復元した場合も、**Try again** を選択します。**Start fresh** を選択すると、セッションは以前の会話に戻れなくなります。 |
| `Lost connection to Claude Code on <host>` | Claude Desktop は、リモートマシン上の Claude Code の作業がまだ進行中かどうかを判断できません | 作業を 2 回実行してはならない場合は、まずリモートマシン上で作業が完了しているかどうかを確認します。**Continue here anyway** を選択すると、Claude Code がその作業を繰り返す可能性があります。会話の Claude Code プロセスがまだ実行中の可能性があるため、リモートマシン上でその会話に対して `claude --resume` を実行しないでください。 |
| macOS リモートマシンでの `Couldn’t access this folder`、またはフォルダーを参照するときの `Couldn’t open this path` | macOS は、`~/Desktop`、`~/Documents`、`~/Downloads` 以下のフォルダーに SSH ログインからアクセスできないようにすることがあります | プロジェクトを `~/Desktop`、`~/Documents`、または `~/Downloads` から、ホームディレクトリ内の別のフォルダーに移動します。または、その Mac の管理者が **System Settings > General > Sharing > Remote Login** で [**Allow full disk access for remote users**](https://support.apple.com/guide/mac-help/mchlp1066/mac) をオンにすることもできます。この設定により、すべてのリモートユーザーがその Mac のディスクにフルアクセスできるようになります。 |

同じカードが繰り返し表示される場合は、[Desktop のログを取得してください](#get-claude-desktops-logs)。

### 不在中に停止したタスク

Claude Desktop が切断されている間、たとえば次のような理由でタスクが停止したり待機したりすることがあります。

* **リモートマシン上の Claude Code のサインインの有効期限が切れた**: タスクは Desktop が再接続するまで待機するか、`Claude Code on <host> stopped when its sign-in ended` と表示されて停止します。次回これを避けるには、[タスクを夜間に実行し続ける](https://code.claude.com/docs/ja/desktop-ssh.md#keep-a-task-running-overnight)に従ってください。
* **Claude がユーザーからの承認または回答を必要としている**: Claude が尋ねる頻度を減らすには、[権限プロンプトと質問を減らす](https://code.claude.com/docs/ja/desktop-ssh.md#reduce-permission-prompts-and-questions)を参照してください

不在中に停止したタスクを続行するには、そのセッションを開き、**Try again** を選択するか、タスクの会話でメッセージを送信します。

> [!WARNING]
>
> リモートマシンのターミナルから会話を続行する場合は、その会話の Claude Code プロセスがまだ実行中の間は、その会話に対して `claude --resume` を実行しないでください。実行すると、両方のプロセスが同じ会話に書き込みます。確信が持てない場合は、`--fork-session` フラグを追加してください。このフラグを使うと、会話のコピーで続行します。ただし、両方のプロセスは引き続き同じファイルを操作します。

### スリープまたはネットワーク切断後に再接続する

`Can’t reach <host>, and automatic retries have stopped.` が表示された場合は、**Retry** を選択します。**Retry** が失敗した場合は、[ターミナルでも `ssh` が失敗するかどうかを確認し、結果に応じた手順に従ってください](#try-an-ssh-connection-in-a-terminal)。

## SSH がターミナルでは動作するが Claude Desktop では動作しない

次の SSH 構成は、ターミナルの `ssh` では動作しても、Claude Desktop では接続に失敗したり、動作が異なったりすることがあります。

* [Windows での `ProxyJump`、SSH 証明書、または Kerberos](#proxyjump-certificates-and-kerberos-on-windows)
* [macOS または Linux で、シェル変数または AWS 認証情報を必要とする `ProxyCommand`](#shell-variables-and-aws-credentials-in-a-proxycommand)
* [コンテナに入る `RemoteCommand`](#sessions-in-a-container)
* [ポートフォワーディング](#reach-a-port-on-the-remote-machine)
* [ローカルネットワーク上の他のデバイスに接続する macOS のリモートマシン](#no-route-to-host-on-a-macs-local-network)

これらの構成をいずれも使用していない場合は、[Desktop のログを取得して](#get-claude-desktops-logs)接続をトラブルシューティングしてください。

### Windows での `ProxyJump`、Kerberos、ホストキー確認のメッセージ

Windows で次のいずれかのメッセージが表示される場合、Claude Desktop は Microsoft の OpenSSH クライアントではなく、独自の組み込み SSH クライアントで接続しています。

* `ProxyJump isn’t supported`、または `<host> needs a jump host, which Claude can’t use here`
* `Kerberos isn’t supported`、または `<host> needs Kerberos, which Claude can’t use here`
* `Host key can’t be checked`、または `Claude can’t check <host>’s key here`

組み込みクライアントは、`CertificateFile` 設定など、SSH 構成の一部の設定も無視します。

Microsoft の OpenSSH クライアント経由で接続するには、次の手順に従います。

**1. Microsoft Store からのインストールを置き換える**

Microsoft Store から Desktop をインストールした場合は、Desktop が Microsoft の OpenSSH クライアントを使用できるように、[Desktop ページ](https://code.claude.com/docs/ja/desktop.md)のダウンロードボタンから Desktop をインストールします。

**2. OpenSSH クライアントのバージョンを確認する**

PowerShell で `ssh -V` を実行します。出力に `OpenSSH_for_Windows_` と 9.4 以降のバージョンが含まれている必要があります。

**3. クライアントをインストールまたは更新する**

出力がそれ以外の場合は、Windows で **OpenSSH Client** オプション機能を追加して保留中の Windows 更新プログラムをインストールするか、[Microsoft の新しい OpenSSH ビルド](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/upgrade-in-box-openssh-to-latest-openssh-release)をインストールします。

その後、Desktop を終了して再度開きます。

同じメッセージが再び表示され、Windows コンピューターを別の人が管理している場合は、その人に [Desktop のログ](#get-claude-desktops-logs)を送ってください。

### `Proxy program not found`、またはターミナルでのみ動作する `ProxyCommand`

macOS と Linux では、`ProxyCommand` がターミナルでは動作しても Claude Desktop では失敗することがあります。Desktop の起動時にログインシェルがエクスポートしない環境変数が欠けている可能性があります。`~/.zshrc` などのシェルの起動ファイルで変数をエクスポートし、Desktop を終了して再度開いてください。

macOS と Linux では、プロキシプログラムと AWS CLI のエラーを次の方法で修正できます。

* **`Proxy program not found`、または `Install <host>’s proxy program, or fix its path`**: `ProxyCommand` でプログラムのフルパスを指定するか、プログラムのフォルダーを含む `PATH` をエクスポートします
* **AWS CLI からの `You must specify a region` または `Unable to locate credentials`**: シェルが `AWS_SESSION_TOKEN`、`AWS_SECURITY_TOKEN`、または `AWS_CREDENTIAL_EXPIRATION` をエクスポートしている場合、`ProxyCommand` はシェルの AWS 認証情報、`AWS_REGION`、`AWS_PROFILE` のいずれも取得しません。`ProxyCommand` の `aws` コマンドで、`--profile` を使用してプロファイルを指定します。`~/.aws/config` のそのプロファイルでは、リージョンを設定し、`credential_process` などを使用してユーザーの入力なしで認証情報を取得できるようにする必要があります。

### コンテナ内のセッション

SSH ポートを公開していないコンテナ内でセッションを実行するには、`ProxyCommand` を使用して接続します。接続に使用する `~/.ssh/config` エントリが `RemoteCommand` を使用してコンテナに入る場合、セッションはコンテナ内ではなく、`ssh` がログインするマシン上で実行されます。

次の `~/.ssh/config` エントリは、接続ごとにコンテナ内で SSH サーバーを起動します。Docker コンテナ `devbox`、そのユーザー `dev`、マシン `build.example.com` を自分のものに置き換えてください。

```text theme={null}
Host devbox-container
  User dev
  ProxyCommand ssh build.example.com docker exec -i devbox /usr/sbin/sshd -i
```

`build.example.com` のエントリで `RemoteCommand` または `RequestTTY` を設定している場合は、両方とも削除します。削除後は、`ssh build.example.com` はコンテナ内ではなく、そのマシン上でシェルを開きます。

コンテナには OpenSSH サーバーと、イメージを再ビルドしても保持されるホストキーが必要です。また、`ssh` はユーザーに入力を求めることなく、コンテナのユーザー（ここでは `dev`）としてログインできる必要があります。コンピューターのターミナルで `ssh devbox-container` を実行します。報告された問題を修正し、入力を求められることなくコンテナ内でシェルが開くまで再実行します。

* **`ssh` が `Cannot execute command-line and remote command.` または `Bad packet length` を報告する場合**: `build.example.com` のエントリで、まだ `RemoteCommand` または `RequestTTY` が設定されています
* **`ssh` が `Connection closed by UNKNOWN port 65535` を報告する場合**: コンテナの SSH サーバーの設定をテストするには、同じターミナルで `ssh build.example.com docker exec devbox /usr/sbin/sshd -t` を実行します。
  * `Missing privilege separation directory: /run/sshd` と出力された場合は、コンテナ内にそのフォルダーを作成します。
  * `no hostkeys available` と出力され、コンテナにホストキーがある場合は、このコマンドとエントリの両方で `exec` の後に `-u root` を追加します。

その後、**SSH host** フィールドに `devbox-container` を入力します。

### リモートマシン上のポートにアクセスする

リモートマシン上の開発サーバーをブラウザで開くには、コンピューターのターミナルでそのポートをフォワードします。Claude Desktop は、リモートマシンへの接続でポートフォワーディングをオフのままにします。

この例では、`ssh devbox` で接続するリモートマシンのポート 3000 をフォワードします。

```bash theme={null}
ssh -N -L 3000:localhost:3000 devbox
```

接続されると、コマンドは何も出力しません。実行したままにして、`http://localhost:3000` を開きます。リモートマシンへの接続に SSH ポートまたはキーを指定する必要がある場合は、ポートを `-p` で、キーを `-i` で渡します。`ssh` が `open failed: administratively prohibited` を出力した場合は、マシンの管理者に `sshd_config` で `AllowTcpForwarding` を有効にするよう依頼してください。

### Mac のローカルネットワークでの `No route to host`

macOS のリモートマシンでは、macOS がセッションから Mac のローカルネットワークへのアクセスをブロックすることがあります。その場合、そのネットワーク上の別のデバイスに接続するコマンドは、ターミナルの `ssh` 経由では動作するにもかかわらず、`No route to host` で失敗します。

セッションがネットワークにアクセスできるようにするには、その Mac の管理者に[ネットワークを Mac の許可されたローカルネットワークに追加する](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy)よう依頼し、Mac を再起動します。これにより、Mac 上のすべてのプログラムがそのネットワークにアクセスできるようになります。この設定には macOS 15.5 以降が必要です。

## API、プロキシ、証明書のエラー

Linux リモートマシンでプロキシまたは CA 証明書が必要で、次のいずれかのメッセージが表示される場合は、そのマシンの `~/.claude/settings.json` で[プロキシと CA の変数](https://code.claude.com/docs/ja/network-config.md)を設定します。

* `The connection from <host> to the API failed`
* `Claude Code on <host> couldn’t verify the API connection’s certificate`

SSH セッションは、次のファイルで設定したプロキシと CA の変数がない状態で開始されることがあります。

* `/etc/profile`
* `~/.profile`
* `~/.bash_profile`
* `~/.zprofile`
* `~/.zshrc`

変数を追加するときは、`settings.json` にすでにあるキーを残してください。

この例では、プロキシと [CA 証明書ファイル](https://code.claude.com/docs/ja/network-config.md#custom-ca-certificates)を設定します。

```json theme={null}
{
  "env": {
    "HTTPS_PROXY": "http://proxy.example.com:8080",
    "NODE_EXTRA_CA_CERTS": "/etc/ssl/certs/example-ca.pem"
  }
}
```

その後、Claude にメッセージを再送信します。それでも失敗する場合は、新しいセッションを開始します。新しいセッションも失敗する場合は、[別のファイルでプロキシまたは CA の変数が設定されていないか](#change-a-variable-that-the-remote-machine-sets-elsewhere)確認してください。

### `settings.json` 以外で設定されたプロキシまたは CA の変数を変更する

[`settings.json` に変数を追加](#api-proxy-and-certificate-errors)した後もセッションが失敗したり、`The proxy setting isn’t a valid URL` が表示されたりすることがあります。その場合、Linux リモートマシン上の別のファイルが同じ変数を設定している可能性があります。そのファイルの値は、`settings.json` の値よりも[優先される](https://code.claude.com/docs/ja/settings-reference.md#how-env-values-interact-with-your-shell)ことがあります。そのファイルの値を変更するには、次の手順に従います。

**1. リモートマシンの環境変数を一覧表示する**

コンピューターのターミナルで、`devbox` を自分のホストに置き換えて `ssh devbox env` を実行します。

**2. 変数を変更する**

出力にプロキシまたは CA の変数が表示された場合は、リモートマシン上の `~/.zshenv`、`/etc/environment`、`~/.bashrc` など、その変数を設定しているファイルで変更します。

**3. セッションが新しい値を取得できるように Desktop のヘルパープログラムを停止する**

この手順は、実行中のタスクを中断します。[ヘルパープログラムを削除する手順](https://code.claude.com/docs/ja/desktop-ssh-admin.md#remove-desktops-helper-and-claude-code-for-one-user)に従って、Desktop を終了し、Desktop がリモートマシン上で実行しているヘルパープログラムのプロセスを終了します。`~/.claude/remote/` フォルダーを削除する手順の前で止めてください。

## 見つからない、またはサインインを待っている MCP サーバー

`claude_desktop_config.json` の MCP サーバーが SSH セッションに表示されない場合や、そこで起動しない場合は、プロンプトボックスに `/mcp` と入力して **MCP servers** ダイアログを開きます。ダイアログでサーバーを選択し、そのステータスラインを読んで理由を確認します。

### SSH ホスト上の MCP サーバーにサインインする

ステータスラインに `Needs a browser sign-in on <host>.` と表示されている MCP サーバーにサインインするには、リモートマシンのターミナルからサーバーのサインインリンクを取得します。その後、コンピューターのブラウザでそのリンクを開きます。

次の手順は、Linux リモートマシンと、コンピューターの `claude_desktop_config.json` 内のエントリが `env` ブロックなしで [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) を実行する MCP サーバーを対象としています。

**1. サーバーの mcp-remote プロセスを停止する**

リモートマシンのターミナルで、自分の `mcp-remote` プロセスを一覧表示します。

```bash theme={null}
pgrep -u "$(id -un)" -af '^[^ ]*node [^ ]*/mcp-remote '
```

サーバーの URL を含む行がある場合は、各行の先頭にある PID を指定して `kill` を実行します。

**2. サーバーのコマンドを実行する**

同じターミナルで、次の例のように `claude_desktop_config.json` にあるサーバーのコマンドを実行し、実行したままにします。

```bash theme={null}
npx mcp-remote https://mcp.example.com/mcp
```

**3. サインインを承認する**

コンピューターのブラウザで、`Please authorize this client by visiting:` の下に出力されたリンクを開き、サインインを承認します。ブラウザが `http://localhost:` の URL にリダイレクトされたら、URL 全体をコピーし、ページの読み込みエラーは無視します。

**4. localhost の URL を mcp-remote に送る**

リモートマシンの 2 つ目のターミナルで次のコマンドを実行し（プロンプトは表示されません）、`http://localhost:` の URL を貼り付けて **Enter** を押します。

```bash theme={null}
read -r url && printf 'url = "%s"\n' "$url" | curl --noproxy localhost -K -
```

出力に `Authorization successful!` が含まれます。

**5. サーバーを再接続する**

1 つ目のターミナルで `Ctrl+C` を押します。その後、Desktop のプロンプトボックスに `/mcp` と入力し、サーバーの行で **Reconnect** を選択します。

## SSH セッションで実行されないプラグインフック

Claude Desktop がプラグインをリモートマシンにコピーするとき、プラグインの[フック](https://code.claude.com/docs/ja/hooks.md)が省略されることがあり、その場合、それらのフックは SSH セッションで実行されません。たとえば、コンピューターまたはリモートマシンで Windows が実行されている場合、Desktop はフックを省略します。

> [!WARNING]
>
> 組織がアクションをブロックするためにフックに依存している場合は、管理者に[リモートマシン上でフックを定義する](https://code.claude.com/docs/ja/desktop-ssh-admin.md#define-a-guardrail-hook)よう依頼してください。

次の方法でプラグインのフックを実行させることができます。

* **実行すべき手順とともに `<plugin> runs without its hooks on <host>` が表示される場合**: その手順に従い、新しいセッションを開始します
* **`A hook of the "<plugin>" plugin gave no usable answer` が表示される場合**: リモートマシンに、`python3` や `jq` など、フックのコマンドが呼び出すプログラムをインストールします
* **プラグインが組織から提供されている場合**: 組織の管理者に[リモートマシン上でフックを定義する](https://code.claude.com/docs/ja/desktop-ssh-admin.md#define-a-guardrail-hook)よう依頼してください
* **その他のプラグイン（ただし、組織がアクションをブロックするためにそのフックに依存している場合を除く）**: [リモートマシンにプラグインをインストールします](#install-a-plugin-on-the-remote-machine)。組織が[フックを制限している](https://code.claude.com/docs/ja/desktop-ssh-admin.md#restrict-hooks-in-ssh-sessions)場合は、代わりに管理者に[フックを管理設定に追加する](https://code.claude.com/docs/ja/desktop-ssh-admin.md#define-a-guardrail-hook)よう依頼してください。

### リモートマシンにプラグインをインストールする

SSH セッションでプラグインのフックを実行するには、コンピューターで使用したのと同じプラグインマーケットプレイスから、リモートマシンのターミナルで[プラグインをインストール](https://code.claude.com/docs/ja/plugins/install.md#install-a-plugin)します。ターミナルで `claude` コマンドが見つからない場合は、Desktop がそのマシンにインストールする Claude Code は `PATH` 上にないため、先にそのマシンに [Claude Code をインストール](https://code.claude.com/docs/ja/setup.md#install-claude-code)します。その後、新しいセッションを開始し、フックが実行されることを確認します。

## Claude Desktop のログを取得する

Desktop の SSH 接続の記録である `ssh.log` を取得するには、**Help > Troubleshooting** を開き、使用しているシステムに対応する項目を選択します。

* **macOS**: **Show Logs in Finder**
* **Windows**: **Show Logs in File Explorer**
* **Linux**: **Show Logs in File Manager**

Desktop はログの zip ファイルをダウンロードフォルダーに保存します。

> [!WARNING]
>
> ファイルには環境の名前やその他の詳細が含まれる可能性があるため、送信する前に内容を確認してください。

ログにホスト名が含まれていない場合があるため、zip ファイルをリモートマシンの管理者に送る際は、どのホストでいつ失敗したかも伝えてください。自分でマシンを管理している場合は、[まだ解決しない場合](https://code.claude.com/docs/ja/desktop.md#still-stuck)を参照してください。

## 関連リソース

* [Claude Desktop の SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)
* [組織の SSH セッションを管理する](https://code.claude.com/docs/ja/desktop-ssh-admin.md)
* [サードパーティプロバイダーでの SSH セッション](https://claude.com/docs/third-party/claude-desktop/ssh-remote-sessions)
