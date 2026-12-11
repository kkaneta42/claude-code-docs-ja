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

# Linux 上の Claude Desktop（ベータ版）

> Ubuntu と Debian に Claude デスクトップアプリをインストールおよび更新する

> [!NOTE]
>
> Claude デスクトップアプリの Linux サポートはベータ版です。

Linux 上のデスクトップアプリでは、Chat、[Cowork](#cowork-requirements)、Claude Code を利用できます。デスクトップアプリの Claude Code には、並列セッション、ビジュアル差分レビュー、統合ターミナルとエディタ、ライブアプリプレビューが備わっています。機能リファレンスについては、[Claude Code Desktop を使用する](https://code.claude.com/docs/ja/desktop.md)を参照してください。

## 要件

* Debian ベースのディストリビューション：Ubuntu 22.04 以降、または Debian 12 以降
* x86\_64 または arm64

これらの要件を満たすその他の Debian ベースのディストリビューションでも動作する可能性がありますが、公式にはテストされていません。Fedora や Arch など、Debian ベースではないディストリビューションでは、代わりに [CLI](https://code.claude.com/docs/ja/setup.md#system-requirements) を実行してください。WSL 2 を使用して Windows で作業している場合は、Windows デスクトップアプリをインストールし、ディストリビューション内でセッションを実行してください。詳しくは [WSL での Claude Code Desktop](https://code.claude.com/docs/ja/desktop-wsl.md) を参照してください。

### Cowork の要件

Cowork は、[より長いエージェント型の作業](https://claude.com/docs/cowork/overview)のためのデスクトップアプリの一部です。Linux では、Cowork はこれらのタスクを、デスクトップアプリが QEMU と KVM でホストする仮想マシン内で実行します。Cowork を使用するには、マシンが以下を必要とします。

* **ハードウェア仮想化**：ファームウェア設定で有効にされていること。これがない場合、Cowork は「Cowork requires hardware virtualization (KVM)」と報告します。
* **QEMU と UEFI ファームウェア**：x86\_64 では `qemu-system-x86`、`ovmf`、`virtiofsd`、または arm64 では `qemu-system-arm`、`qemu-efi-aarch64`、`virtiofsd`。`apt install claude-desktop` はデフォルトで推奨パッケージとしてこれらをインストールします。`--no-install-recommends` でインストールした場合、またはシステムが推奨パッケージをスキップする最小イメージの場合、Cowork は「Cowork requires QEMU」と報告し、実行する `apt install` コマンドを表示します。Ubuntu 22.04 には `virtiofsd` パッケージがありません。アプリはそこでバンドルされたコピーを使用します。
* **`/dev/kvm` へのアクセス**：`sudo usermod -aG kvm $USER` でユーザーを `kvm` グループに追加し、ログアウトしてからログインし直してください。一部のデスクトップ環境では、グループに属していなくてもログイン中のユーザーに `/dev/kvm` へのアクセスが許可されますが、Cowork は `/dev/vhost-vsock` も必要とし、これは `kvm` グループのメンバーしか開けません。`/dev/kvm` がすでに使える場合でも、グループに参加してください。

アプリはこれらの要件を起動時に 1 回チェックします。パッケージをインストール後にアプリを再起動し、グループに参加後にログアウトしてからログインし直してください。`/dev/vhost-vsock` が見つからず、実行中のカーネルが `/lib/modules` の下にモジュールディレクトリを持たない場合、Cowork は、カーネルが Cowork が必要とする仮想化サポートを含まず、手動で追加できないことを報告します。この組み合わせは ChromeOS とコンテナベースの Linux 環境で一般的です。

## インストール

Anthropic の apt リポジトリからインストールすると、システムの通常のパッケージ更新を通じてアップデートが届くようになります。ターミナルを開き、各ステップのコマンドを実行してください。

**1. Anthropic の apt リポジトリを追加する**

このステップでは、`curl` で署名キーをダウンロードし、`gpg` で検証します。これらは新規にインストールした Debian や Ubuntu には含まれていない場合があります。いずれかのコマンドで `command not found` と表示された場合は、先に両方をインストールしてください：

```bash theme={null}
sudo apt install curl gnupg
```

Anthropic の署名キーをダウンロードします。

```bash theme={null}
sudo curl -fsSLo /usr/share/keyrings/claude-desktop-archive-keyring.asc https://downloads.claude.ai/claude-desktop/key.asc
```

このコマンドは成功すると何も出力せず、失敗すると `curl:` エラーを出力します。キーが存在しないか間違っている場合、後で `apt update` が `NO_PUBKEY BAA929FF1A7ECACE` で失敗するため、続行する前にキーがダウンロードされ、Anthropic のものであることを確認してください：

```bash theme={null}
gpg --show-keys /usr/share/keyrings/claude-desktop-archive-keyring.asc
```

gpg が出力するフィンガープリントは `31DDDE24DDFAB679F42D7BD2BAA929FF1A7ECACE` のみである必要があります。gpg がファイルを開けない、または有効な OpenPGP データが含まれていないと報告する場合は、ダウンロードが失敗したか、間違ったコンテンツが返されました。ネットワークが `downloads.claude.ai` に到達できることを確認してから、ダウンロードコマンドを再度実行してください。

リポジトリを登録します。

```bash theme={null}
echo "deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/claude-desktop-archive-keyring.asc] https://downloads.claude.ai/claude-desktop/apt/stable stable main" | sudo tee /etc/apt/sources.list.d/claude-desktop.list
```

**2. パッケージをインストールする**

```bash theme={null}
sudo apt update && sudo apt install claude-desktop
```

**3. 起動してサインインする**

アプリケーションランチャーから **Claude** を起動するか、ターミナルから `claude-desktop` を実行し、Anthropic アカウントでサインインします。

Linux アプリは macOS と Windows と同じ方法でサインインします。claude.ai サブスクリプション、または組織の SSO を通じてサインインします。代わりに Claude API キー、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、または LLM ゲートウェイで Desktop を使用する場合は、[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview) を参照してください。これらのデプロイにおけるプロキシサーバーとカスタム認証局については、[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md) を参照してください。

### ダウンロードしたファイルからインストールする

apt リポジトリを通じてインストールできない場合は、リポジトリのパッケージプールから `.deb` パッケージを直接ダウンロードします。次のコマンドは、リポジトリのインデックスから使用中のアーキテクチャに対応する最新のパッケージを検索し、現在のディレクトリにダウンロードします。

```bash theme={null}
curl -fLO "https://downloads.claude.ai/claude-desktop/apt/stable/$(curl -s "https://downloads.claude.ai/claude-desktop/apt/stable/dists/stable/main/binary-$(dpkg --print-architecture)/Packages" | grep '^Filename: pool/main/c/claude-desktop/claude-desktop_' | sort -V | tail -n 1 | cut -d' ' -f2)"
```

コマンドが `Remote file name has no length` で失敗した場合、検索でパッケージのパスが返されなかったことを意味します。これは、ネットワークが `downloads.claude.ai` をブロックしている場合などにリポジトリのインデックスを取得できなかったか、使用しているアーキテクチャ向けのパッケージが存在しないことが原因である可能性があります。ネットワークから `downloads.claude.ai` に到達できること、および `dpkg --print-architecture` が `amd64` または `arm64` を出力することを確認してください。リポジトリではその他のアーキテクチャ向けのパッケージは公開されていません。

Anthropic の apt リポジトリを登録せずにインストールするには、まず `CLAUDE_DESKTOP_ADD_REPO="false"` という行を含む `/etc/default/claude-desktop` を作成します。リポジトリがない場合、apt は新しいバージョンを提供しません。更新するには、ダウンロードコマンドを再実行して再インストールするか、後から [リポジトリを登録](#install) してください。

次に、ダウンロードしたファイルを GNOME Software などのソフトウェアインストーラーで開くか、ダウンロードしたファイルがあるディレクトリから apt でインストールします。

```bash theme={null}
sudo apt install ./claude-desktop_*.deb
```

apt が `E: Unsupported file ./claude-desktop_*.deb given on commandline` と報告する場合、パターンが現在のディレクトリ内の `.deb` ファイルに一致しませんでした。ダウンロードが完了したことを確認してから、ファイルを含むディレクトリでコマンドを再度実行してください。

`.deb` には Anthropic の署名キーが含まれており、`/usr/share/keyrings/claude-desktop-archive-keyring.asc` にインストールされるため、キーを自分でダウンロードする必要はありません。`CLAUDE_DESKTOP_ADD_REPO` で登録を無効にしていない限り、パッケージは apt リポジトリも `/etc/apt/sources.list.d/claude-desktop.list` に登録するため、今後の更新はシステムの [通常のパッケージ更新](#update) で提供されます。

## 更新

Linux では、デスクトップアプリは自動的に更新されません。更新はシステムの通常のパッケージ更新とともに配信されます：

```bash theme={null}
sudo apt update && sudo apt upgrade
```

ディストリビューションのグラフィカルなソフトウェアアップデーターでも新しいバージョンが検出されます。

## アンインストール

```bash theme={null}
sudo apt remove claude-desktop
```

パッケージをアンインストールすると、そのパッケージが登録したリポジトリエントリと署名キーも削除されます。[Anthropic の apt リポジトリを追加する](#install)手順でリポジトリエントリを自分で追加した場合は、それも削除してください：

```bash theme={null}
sudo rm /etc/apt/sources.list.d/claude-desktop.list
```

## トラブルシューティング

### claude-desktop パッケージが見つからない

`sudo apt install claude-desktop` が `E: Unable to locate package claude-desktop` で失敗する場合、追加したリポジトリを apt が見つけられていません。次の点を確認してください。

* リポジトリを追加した後に `sudo apt update` を実行してください。`apt install` だけでは、最後に `apt update` を実行した後に追加したリポジトリは認識されません。
* リポジトリのエントリが書き込まれたことを確認します。`cat /etc/apt/sources.list.d/claude-desktop.list` を実行すると、[Anthropic の apt リポジトリを追加する](#install)手順の `deb` 行が表示されるはずです。ファイルが空であるか存在しない場合は、その手順をもう一度実行してください。
* お使いのアーキテクチャがサポートされていることを確認します。`dpkg --print-architecture` は `amd64` または `arm64` を出力するはずです。リポジトリでは、それ以外のアーキテクチャ向けのパッケージは公開されていません。
* `sudo apt update` を再度実行し、その出力に `downloads.claude.ai` に関連するエラーがないか確認します。そこでネットワークエラーまたはキーのエラーが出ている場合、リポジトリは追加されたものの、到達または検証ができなかったことを意味します。

リポジトリが設定済みで到達可能であるにもかかわらずパッケージが見つからない場合は、代わりに[ダウンロードしたファイルからインストール](#install-from-a-downloaded-file)してください。

### 未解決の依存関係

`apt` が `The following packages have unmet dependencies` または `Unsatisfied dependencies` で停止した場合は、どの依存関係が示されているかを確認してください。

* `libc6 (>= 2.34)`：使用しているディストリビューションが、パッケージがサポートするバージョンより古いことを示しています。Ubuntu 20.04 には `libc6` 2.31 が同梱されています。Ubuntu 22.04 以降、または Debian 12 以降にアップグレードしてください。
* 不足しているすべての依存関係に `:amd64` または `:arm64` のサフィックス付きで `not installable` と表示される場合：マシンとは異なるアーキテクチャ用の `.deb` をダウンロードしています。`dpkg --print-architecture` を実行して一致する `.deb` をダウンロードするか、アーキテクチャに合ったパッケージを選択する [apt リポジトリからのインストール](#install)を行ってください。

### Running as root without `--no-sandbox` is not supported

`claude-desktop` がこのメッセージを表示して終了する場合は、root として起動しています。一般ユーザーとしてログインし、そのユーザーで起動してください。

### このデバイスではサインインが保存されません

Claude Desktop はサインインをデスクトップのキーリング（GNOME Keyring や KDE Wallet など）に保存します。ロック解除されたキーリングに到達できない場合、サインインは保存されず、アプリを起動するたびに再度サインインします。次のキーリングの問題は修正できます。

* **キーリングがインストールされておらず、KDE Plasma 以外のデスクトップを使用している場合**：`--no-install-recommends` を指定してインストールした場合や、推奨パッケージをスキップする最小構成のイメージを使用している場合、apt はキーリングをインストールしていません。`sudo apt install gnome-keyring` で GNOME Keyring をインストールしてください。
* **KDE Plasma を使用していて、GNOME Keyring もインストールされている場合**：KDE Wallet は Plasma デスクトップに付属しています。2 つのキーリングは競合するため、KDE Wallet が動作していても Claude Desktop がこの通知を表示することがあります。`sudo apt remove gnome-keyring` で余分なほうを削除してから、コンピューターを再起動してください。
* **キーリングはインストールされているがロックされている場合**：ロックを解除してください。

修正後、アプリを再起動してサインインしてください。その後、アプリを終了して再度起動し、サインインしたままアプリが開くことを確認してください。

### Cowork が利用できない

Cowork でこれらのメッセージのいずれかが表示される場合は、名前が付けられている要件を修正してから、アプリを再起動してください。

* **Cowork requires QEMU**：メッセージに記載されている [QEMU および UEFI ファームウェアパッケージ](#cowork-requirements)をインストールしてください。
* **Cowork requires hardware virtualization (KVM)**：ファームウェア設定で[ハードウェア仮想化](#cowork-requirements)をオンにしてください。
* **Claude doesn't have permission to use virtualization (/dev/kvm)**：ユーザーを [`kvm` グループ](#cowork-requirements)に追加してから、ログアウトして再度ログインしてください。
* **Cowork requires the `vhost_vsock` kernel module**：`sudo modprobe vhost_vsock` を実行してから、アプリを再起動してください。この操作でモジュールが読み込まれるのは、現在のシステム起動中のみです。システムの起動のたびに読み込むには、`echo vhost_vsock | sudo tee /etc/modules-load.d/vhost_vsock.conf` を実行してください。

## Linux ベータ版にまだ含まれていない機能

* **Computer Use**: [アプリと画面の操作](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer)は Linux では利用できません。
* **Quick Entry のグローバルホットキー**: X11 で動作します。ネイティブ Wayland では、デスクトップ環境の GlobalShortcuts ポータルが必要です。
* **Fedora と RHEL**: 現在、Debian ベースのディストリビューションのみがサポートされています。

デスクトップアプリでまだ利用できない機能については、[CLI](https://code.claude.com/docs/ja/quickstart.md)は同じ Claude Code エンジンを実行し、より広い範囲の Linux ディストリビューションをサポートしています。[システム要件](https://code.claude.com/docs/ja/setup.md#system-requirements)を参照してください。
