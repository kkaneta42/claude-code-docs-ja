> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 高度なセットアップ

> Claude Code のシステム要件、プラットフォーム固有のインストール、バージョン管理、およびアンインストール。

このページでは、システム要件、プラットフォーム固有のインストール詳細、更新、およびアンインストールについて説明します。初回セッションのガイド付きウォークスルーについては、[クイックスタート](https://code.claude.com/docs/ja/quickstart.md)を参照してください。ターミナルを使用したことがない場合は、[ターミナルガイド](https://code.claude.com/docs/ja/terminal-guide)を参照してください。

## システム要件

Claude Code は以下のプラットフォームと構成で実行されます。

* **オペレーティングシステム**:
  * macOS 13.0 以降
  * Windows 10 1809 以降または Windows Server 2019 以降
  * Ubuntu 20.04 以降
  * Debian 10 以降
  * Alpine Linux 3.19 以降
* **ハードウェア**: 4 GB 以上の RAM、x64 または ARM64 プロセッサ
* **ネットワーク**: インターネット接続が必要です。[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)を参照してください。
* **シェル**: Bash、Zsh、PowerShell、または CMD。
* **地域**: [Anthropic のサポート対象国](https://www.anthropic.com/supported-countries)

### 追加の依存関係

* **ripgrep**: 通常は Claude Code に含まれています。検索が失敗する場合は、[検索のトラブルシューティング](https://code.claude.com/docs/ja/troubleshooting.md#search-and-discovery-issues)を参照してください。
* **Git**: 任意です。git がインストールされている場合、[`claude plugin eval`](https://code.claude.com/docs/ja/plugin-evals#requirements) には 2.31 以降が必要です。macOS、Linux、または WSL からの[ローカルリポジトリのクラウドセッションへのアップロード](https://code.claude.com/docs/ja/claude-code-on-the-web.md#send-local-repositories-without-github)には git 2.31 以降が必要です。`git --version` を実行してバージョンを確認してください。

## Claude Code をインストール

> [!TIP]
>
> グラフィカルインターフェースをお好みですか？[Desktop app](https://code.claude.com/docs/ja/desktop-quickstart.md)を使用すると、ターミナルなしで Claude Code を使用できます。[macOS](https://claude.ai/claude-code/desktop-download?platform=mac\&utm_source=claude_code\&utm_medium=docs)、[Windows](https://claude.ai/claude-code/desktop-download?platform=win\&utm_source=claude_code\&utm_medium=docs)、または[Linux](https://code.claude.com/docs/ja/desktop-linux.md)でダウンロードしてください。

Claude Code をインストールするには、ターミナルを開いてシステムのコマンドを実行してください。ターミナルを使用したことがない場合は、[ターミナルガイド](https://code.claude.com/docs/ja/terminal-guide)でターミナルを開いてコマンドを貼り付ける方法を確認できます。

> [tab] ネイティブインストール（推奨）
>
> **macOS、Linux、WSL：**
>
> ```bash theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null}
> curl -fsSL https://claude.ai/install.sh | bash
> ```
>
> Windows では、PowerShell を使用している場合はシェルプロンプトに `PS C:\` と表示され、CMD を使用している場合は `PS` なしで `C:\` と表示されます。
>
> **Windows PowerShell：**
>
> ```powershell theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null}
> irm https://claude.ai/install.ps1 | iex
> ```
>
> **Windows CMD：**
>
> ```batch theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null}
> curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
> ```
>
> インストールコマンドは、Claude Code のダウンロード中に進行状況を表示しません。インストーラーが完了したら、新しいターミナルウィンドウを開いて `claude --version` を実行してください。インストールが正常に完了すると、バージョン番号が表示されます。シェルが `claude` が見つからない、または認識されていないと表示される場合は、インストールディレクトリがまだ PATH に含まれていません。[PATH を修正する](https://code.claude.com/docs/ja/troubleshoot-install.md#command-not-found-claude-after-installation)を参照してください。
>
> `The token '&&' is not a valid statement separator` というエラーが表示される場合は、CMD ではなく PowerShell を使用しています。`'irm' is not recognized as an internal or external command` というエラーが表示される場合は、PowerShell ではなく CMD を使用しています。
>
> インストールコマンドが `syntax error near unexpected token '<'`、`403`、またはその他のエラーで失敗する場合は、[インストールのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md#find-your-error)を参照して、エラーを修正方法に照合し、代替インストール方法を確認してください。
>
> [Git for Windows](https://git-scm.com/downloads/win) は、Claude Code が Bash ツールを使用できるようにネイティブ Windows で推奨されます。Git for Windows がインストールされていない場合、Claude Code はシェルツールとして PowerShell を代わりに使用します。WSL セットアップは Git for Windows を必要としません。
>
> > [!NOTE]
> >
> > ネイティブインストールは、最新バージョンに保つために自動的にバックグラウンドで更新されます。

> [tab] Homebrew
>
> ```bash theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null}
> brew install --cask claude-code
> ```
>
> Homebrew は 2 つの cask を提供しています。`claude-code` は安定リリースチャネルを追跡しており、通常は約 1 週間遅れており、大きな回帰を伴うリリースをスキップします。`claude-code@latest` は最新チャネルを追跡し、新しいバージョンが出荷されるとすぐに受け取ります。
>
> > [!NOTE]
> >
> > Homebrew インストールは自動更新されません。インストールした cask に応じて、`brew upgrade claude-code` または `brew upgrade claude-code@latest` を実行して、最新の機能とセキュリティ修正を取得してください。

> [tab] WinGet
>
> ```powershell theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null} theme={null}
> winget install Anthropic.ClaudeCode
> ```
>
> > [!NOTE]
> >
> > WinGet インストールは自動更新されません。最新の機能とセキュリティ修正を取得するために、定期的に `winget upgrade Anthropic.ClaudeCode` を実行してください。

また、Debian、Fedora、RHEL、Alpine で [apt、dnf、または apk](https://code.claude.com/docs/ja/setup.md#install-with-linux-package-managers) を使用してインストールすることもできます。

インストールが完了したら、作業したいプロジェクトでターミナルを開き、Claude Code を起動します：

```bash theme={null}
claude
```

Claude Code はターミナルで対話型セッションを開きます。

インストール中に問題が発生した場合は、[インストールとログインのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md)を参照してください。

### Windows でのセットアップ

Claude Code は Windows 上でネイティブに実行することも、WSL 内で実行することもできます。プロジェクトの場所と必要な機能に基づいて選択してください：

| オプション | 要件 | [サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md) | 使用する場面 |
| - | - | - | - |
| [ネイティブ Windows](#install-on-native-windows) | なし；[Git for Windows](https://git-scm.com/downloads/win)はオプション | サポートされていません | Windows ネイティブプロジェクトとツール |
| [WSL 2](#install-in-wsl) | WSL 2 有効 | サポートされています | Linux ツールチェーンまたはサンドボックス化されたコマンド実行 |
| [WSL 1](#install-in-wsl) | WSL 1 有効 | サポートされていません | WSL 2 が利用できない場合 |

#### ネイティブ Windows へのインストール

PowerShell または CMD から[インストールコマンド](#install-claude-code)を実行します。管理者として実行する必要はありません。[Git for Windows](https://git-scm.com/downloads/win)をインストールすることはオプションです。これにより、[Bash ツール](https://code.claude.com/docs/ja/tools-reference.md#bash-tool-behavior)と[Monitor ツール](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool)に必要な Git Bash が提供されます。

PowerShell と CMD のどちらからインストールするかによって変わるのは、実行するインストールコマンドだけです。PowerShell ではプロンプトに `PS C:\Users\YourName>` と表示され、CMD では `PS` なしで `C:\Users\YourName>` と表示されます。ターミナルを初めて使う場合は、[ターミナルガイド](https://code.claude.com/docs/ja/terminal-guide#windows)で各手順を確認できます。

インストール後、任意のターミナルから `claude` を起動します。

* **Git for Windows がない場合**、Claude Code は [PowerShell ツール](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool)を介してシェルコマンドを実行します。
* **Git for Windows がある場合**、Claude Code は [Bash ツール](https://code.claude.com/docs/ja/tools-reference.md#bash-tool-behavior)に Git Bash を使用します。Claude Code が Git Bash を見つけられない場合は、[settings.json ファイル](https://code.claude.com/docs/ja/settings.md)でパスを設定します：

  ```json theme={null}
  {
    "env": {
      "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
    }
  }
  ```

Git for Windows がインストールされている場合、PowerShell ツールを Bash と並行して使用できます。claude.ai および Console のアカウントではデフォルトでオンになっており、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry のセッションでは `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` で有効になります。ツールをオフにするには `0` に設定します。セットアップと制限事項については、[PowerShell ツール](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool)を参照してください。

#### WSL へのインストール

WSL ディストリビューションを開き、[インストール手順](#install-claude-code)から Linux インストーラーを実行します。PowerShell または CMD からではなく、WSL ターミナル内で `claude` をインストールして起動します。

### Alpine Linux と musl ベースのディストリビューション

Alpine およびその他の musl ベースのディストリビューションでは、[インストールコマンド](#install-claude-code)に `bash` と `curl` が必要であり、Claude Code 自体には `bash` または `zsh` が必要です。Alpine にはデフォルトで `bash` も `curl` も含まれていないため、これらをインストールするまで、ドキュメントに記載されたインストールコマンドは `not found` エラーで失敗します。

次の例では、Alpine に必要なパッケージをインストールします。

```bash theme={null}
apk add bash curl
```

## インストールを確認

インストール後、Claude Code が動作していることを確認します：

```bash theme={null}
claude --version
```

正常にインストールされている場合は、`2.1.211 (Claude Code)` のようなバージョン番号が表示されます。

`command not found` などのエラーで失敗する場合は、[インストールとログインのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md)を参照してください。

インストールと設定をより詳しく確認するには、[`claude doctor`](https://code.claude.com/docs/ja/troubleshooting#get-more-help) を実行します：

```bash theme={null}
claude doctor
```

`claude doctor` は、セッションを開始せずに読み取り専用のインストールおよび設定の診断結果を出力します。これには、インストールの健全性、設定ファイルの検証エラー、修正案を伴う警告が含まれます。

## 認証

Claude Code には、Pro、Max、Ultra、Team、Enterprise、または Console アカウントが必要です。無料の claude.ai プランには Claude Code アクセスは含まれていません。[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、または[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md)などのサードパーティ API プロバイダーで Claude Code を使用することもできます。

インストール後、`claude` を実行してブラウザーのプロンプトに従ってログインします。`ANTHROPIC_API_KEY` 環境変数を設定しており、そのキーを使用するかどうかを Claude Code に尋ねられたときにキーを承認すると、Claude Code はログインプロンプトをスキップします。すべてのアカウントタイプとチームセットアップオプションについては、[認証](https://code.claude.com/docs/ja/authentication.md)を参照してください。

## Claude Code を更新

ネイティブインストールは自動的にバックグラウンドで更新されます。[リリースチャネルを構成](#configure-release-channel)して、更新をすぐに受け取るか遅延安定スケジュールで受け取るかを制御することも、[自動更新を完全に無効にする](#disable-auto-updates)こともできます。Homebrew、WinGet、および[Linux パッケージマネージャー](#install-with-linux-package-managers)インストールはデフォルトでは手動更新が必要です。

### 自動更新

Claude Code は起動時と実行中に定期的に更新を確認します。更新はバックグラウンドでダウンロードおよびインストールされ、次回 Claude Code を起動したときに有効になります。

シェルで `claude doctor` を実行すると、Claude Code が記録した最後の更新試行の結果を確認できます。ネイティブインストールで失敗した試行が報告された場合の対処方法については、[セッションフッターの `Auto-update failed`](https://code.claude.com/docs/ja/troubleshoot-install#auto-update-failed)を参照してください。

npm のグローバルディレクトリが書き込み可能でないために npm のグローバルインストールが自動更新できない場合、Claude Code は起動時に一度だけ通知を表示し、`claude doctor` は利用可能な修正方法を一覧表示します。詳細については、[インストール中の権限エラー](https://code.claude.com/docs/ja/troubleshoot-install.md#permission-errors-during-installation)を参照してください。

> [!NOTE]
>
> Homebrew、WinGet、apt、dnf、apk によるインストールは、デフォルトでは自動更新されません。Homebrew と WinGet でオプトインする方法については、以下を参照してください。Homebrew を手動でアップグレードするには、インストールした cask に応じて `brew upgrade claude-code` または `brew upgrade claude-code@latest` を実行します。WinGet の場合は `winget upgrade Anthropic.ClaudeCode` を実行します。Linux パッケージマネージャーについては、[Linux パッケージマネージャーでインストールする](#install-with-linux-package-managers)のアップグレードコマンドを参照してください。
>
> Homebrew または WinGet で Claude Code にアップグレードコマンドを実行させるには、[`CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE`](https://code.claude.com/docs/ja/env-vars) を `1` に設定します。これにより、新しいバージョンが利用可能になると Claude Code がバックグラウンドでアップグレードを実行し、成功すると再起動を促すプロンプトを表示します。アップグレードの対象は Claude Code パッケージのみで、インストールされている他のソフトウェアには影響しません。
>
> WinGet では、Windows が実行ファイルをロックするため、Claude Code の実行中はアップグレードが失敗することがあります。その場合、Claude Code は代わりに手動コマンドを表示します。apt、dnf、apk では、これらのコマンドに昇格された権限が必要なため、引き続き手動でのアップグレードが必要です。
>
> **既知の問題：** これらのパッケージマネージャーで新しいバージョンが利用可能になる前に、Claude Code が更新を通知する場合があります。アップグレードが失敗した場合は、しばらく待ってから再試行してください。
>
> Homebrew はアップグレード後も古いバージョンをディスク上に保持します。定期的に `brew cleanup` を実行してディスク容量を解放してください。

#### カスタムランチャー

macOS と Linux では、ネイティブインストーラーは `~/.local/bin/claude` のランチャーを `~/.local/share/claude/versions/` へのシンボリックリンクとして管理します。これを独自のスクリプトに置き換えた場合、そのスクリプトは自動更新や `claude update` の後もそのまま残ります。新しいバージョンは引き続き `versions/` の下にインストールされますが、実行されるのはランチャーが起動するバージョンのままです。

カスタムランチャーを使用する場合、Claude Code はランチャーがどのバージョンを必要とするかを判断できないため、インストール済みのすべてのバージョンをディスク上に保持します。`claude doctor` は、ランチャーが `was not created by the native installer` であると報告します。

#### 管理対象のランチャーを復元

Claude Code に `~/.local/bin/claude` を再度管理させるには、カスタムランチャーをインストール済みのバージョンへのシンボリックリンクに置き換えます。

1. ランチャーを残しておきたい場合は、`~/.local/bin/claude` を別のフォルダーにコピーします。手順 3 で上書きされます。

2. シェルで、インストール済みのバージョンを一覧表示します。

   ```bash theme={null}
   ls ~/.local/share/claude/versions/
   ```

3. シンボリックリンクを作成します。`VERSION` には、一覧にあるバージョン番号を使用します。

   ```bash theme={null}
   ln -sfn ~/.local/share/claude/versions/VERSION ~/.local/bin/claude
   ```

4. `claude doctor` を実行し、ランチャーに関する警告が表示されなくなったことを確認します。

### リリースチャネルを構成

`autoUpdatesChannel` 設定を使用して、Claude Code が自動更新と `claude update` で従うリリースチャネルを制御します：

* `"latest"`（デフォルト）：新機能がリリースされるとすぐに受け取ります
* `"stable"`：通常約 1 週間前のバージョンを使用し、重大なリグレッションがあるリリースはスキップします

これは `/config` → **Auto-update channel** から設定するか、[settings.json ファイル](https://code.claude.com/docs/ja/settings.md)に追加します：

```json theme={null}
{
  "autoUpdatesChannel": "stable"
}
```

この設定では、ネイティブインストールは stable バージョンが現在のバージョンより古い場合でも、そのバージョンに更新されます。ダウングレードを避けるには、あわせて[最小バージョンをピン留め](#pin-a-minimum-version)してください。

新しくリリースされたモデルでは、stable チャネルが提供するバージョンよりも新しい Claude Code バージョンが必要になる場合があります。そのモデルをすぐに使用するには、latest チャネルに移行してください。

エンタープライズ環境への導入では、[管理設定](https://code.claude.com/docs/ja/managed-settings.md)を使用して、組織全体で一貫したリリースチャネルを強制できます。

Homebrew インストールは、この設定ではなく cask 名でチャネルを選択します。`claude-code` は安定版を追跡し、`claude-code@latest` は最新版を追跡します。

apt、dnf、および apk リポジトリからのインストールは、この設定ではなくリポジトリでチャネルを選択します。チャネルを切り替えるには、[Linux パッケージマネージャーでインストール](#install-with-linux-package-managers)の手順に従ってください。

### 最小バージョンをピン留め

ダウングレードせずにネイティブインストールを `"stable"` [リリースチャネル](#configure-release-channel)に移行するには、[`minimumVersion`](https://code.claude.com/docs/ja/settings-reference#minimumversion) を現在実行しているバージョンに設定します。バックグラウンド自動更新と `claude update` は、最小値より下のバージョンのインストールを拒否します。

最小値は、`/config` で設定すると Claude Code が現在のバージョンを自動で入力し、設定ファイルで設定すると番号を自分で入力します。

* **`/config` の場合**: **Auto-update channel** を stable に切り替えてから、現在のバージョンに留まるオプションを選択します。`/config` で latest に戻すと、Claude Code は最小値をクリアします。
* **[設定ファイル](https://code.claude.com/docs/ja/settings.md)の場合**: シェルで `claude --version` を実行し、出力の先頭にある番号を `minimumVersion` に設定します。同じ編集で、`autoUpdatesChannel` を `"stable"` に設定します。

次の `~/.claude/settings.json` は、バージョン 2.1.323 のインストールを stable に切り替えます。

```json theme={null}
{
  "autoUpdatesChannel": "stable",
  "minimumVersion": "2.1.323"
}
```

このインストールは、stable チャネルがより新しいバージョンを提供するまで 2.1.323 に留まります。

#### 組織のバージョン制限を設定

[管理設定](https://code.claude.com/docs/ja/managed-settings.md)では、`minimumVersion` はユーザーおよびプロジェクト設定が上書きできない組織全体の最小値を適用します。

`minimumVersion` ピンは更新のみを制約します。Claude Code がバージョン範囲外で起動することを拒否するようにするには、代わりに管理設定の `requiredMinimumVersion` と `requiredMaximumVersion` を使用します。[`requiredMinimumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredminimumversion)と[`requiredMaximumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredmaximumversion)を参照してください。

### 自動更新を無効にする

[`settings.json`](https://code.claude.com/docs/ja/settings-reference#all-settings) ファイルの `env` キーで `DISABLE_AUTOUPDATER` を `"1"` に設定します。

```json theme={null}
{
  "env": {
    "DISABLE_AUTOUPDATER": "1"
  }
}
```

ネイティブインストールまたは npm インストールの場合は、`claude doctor` を実行し、`Auto-updates` の行に `enabled` ではなく `disabled (set by env: DISABLE_AUTOUPDATER)` と表示されていることを確認して、変更が反映されたことを確かめてください。

`DISABLE_AUTOUPDATER` はバックグラウンドでのチェックを停止するだけで、`claude update` と `claude install` は引き続き動作します。手動更新を含むすべての更新経路をブロックするには、代わりに [`DISABLE_UPDATES`](https://code.claude.com/docs/ja/env-vars) を設定してください。これは、独自の経路で Claude Code を配布しており、ユーザーに提供したバージョンを使い続けてもらう必要がある場合に使用します。

### 手動で更新

次回のバックグラウンドチェックを待たずに更新をすぐに適用するには、次を実行します。

```bash theme={null}
claude update
```

更新がインストールされると、コマンドは `to version <new version>` で終わる行を出力します。既に最新バージョンを使用している場合は、`Claude Code is up to date (<version>)` を報告します。Homebrew、WinGet、または apk で管理されるインストールは、代わりに `Claude is up to date!` を報告します。

## 高度なインストールオプション

これらのオプションは、特定のバージョンのインストール、Linux パッケージマネージャー、npm、ネットワークストレージ、およびバイナリ整合性の検証用です。

### 特定のバージョンをインストール

ネイティブインストーラーは、特定のバージョン番号またはリリースチャネル（`latest` または `stable`）のいずれかを受け付けます。インストール時に選択したチャネルが、自動更新のデフォルトになります。詳細については、[リリースチャネルを構成](#configure-release-channel)を参照してください。

最新バージョンをインストールするには（デフォルト）：

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> curl -fsSL https://claude.ai/install.sh | bash
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> irm https://claude.ai/install.ps1 | iex
> ```

> [tab] Windows CMD
>
> ```batch theme={null}
> curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
> ```

安定版をインストールするには:

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> curl -fsSL https://claude.ai/install.sh | bash -s stable
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> & ([scriptblock]::Create((irm https://claude.ai/install.ps1))) stable
> ```

> [tab] Windows CMD
>
> ```batch theme={null}
> curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd stable && del install.cmd
> ```

特定のバージョン番号をインストールするには：

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> curl -fsSL https://claude.ai/install.sh | bash -s 2.1.89
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> & ([scriptblock]::Create((irm https://claude.ai/install.ps1))) 2.1.89
> ```

> [tab] Windows CMD
>
> ```batch theme={null}
> curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd 2.1.89 && del install.cmd
> ```

インストールされたバージョンを確認するには、`claude --version` を実行します。このコマンドは、`2.1.89 (Claude Code)` のように、指定したバージョンを正確に出力します。

### Linux パッケージマネージャーでのインストール

Claude Code は署名付きの apt、dnf、apk リポジトリを公開しています。各リポジトリには 2 つのチャネルがあります。`stable` は通常約 1 週間前のバージョンを提供し、重大なリグレッションのあるリリースはスキップします。`latest` はすべてのリリースを公開と同時に提供します。以下のコマンドは、ほとんどのユーザーに適した `stable` チャネルを設定します。各タブには `latest` リポジトリの URL も示されています。パッケージマネージャーでインストールした場合、Claude Code による自動更新は行われません。更新は通常のシステムアップグレードのワークフローを通じて適用されます。

すべてのリポジトリは [Claude Code リリース署名キー](#binary-integrity-and-code-signing)で署名されています。キーを信頼する前に、各タブの説明に従ってキーを検証してください。

> [tab] apt
>
> Debian および Ubuntu 向けです。以下のインストールコマンドは、`curl` で署名キーをダウンロードし、`gpg` で検証します。これらは Debian や Ubuntu の新規インストール環境には含まれていない場合があります。いずれかのコマンドで `command not found` と表示された場合は、先に両方をインストールしてください：
>
> ```bash theme={null}
> sudo apt install curl gnupg
> ```
>
> 署名キーをダウンロードします：
>
> ```bash theme={null}
> sudo install -d -m 0755 /etc/apt/keyrings
> sudo curl -fsSL https://downloads.claude.ai/keys/claude-code.asc \
>   -o /etc/apt/keyrings/claude-code.asc
> ```
>
> このダウンロードが失敗すると、後で `apt update` が `NO_PUBKEY BAA929FF1A7ECACE` で失敗します。続行する前に、キーがダウンロードされ、Anthropic のものであることを確認してください：
>
> ```bash theme={null}
> gpg --show-keys /etc/apt/keyrings/claude-code.asc
> ```
>
> gpg が出力するフィンガープリントは `31DDDE24DDFAB679F42D7BD2BAA929FF1A7ECACE` のみであるはずです。ファイルを開けない、または有効な OpenPGP データが含まれていないと gpg が報告した場合は、ダウンロードが失敗したか、誤った内容が返されています。ネットワークから `downloads.claude.ai` に到達できることを確認してから、ダウンロードコマンドを再実行してください。
>
> リポジトリを `stable` チャネルで登録してインストールします：
>
> ```bash theme={null}
> echo "deb [signed-by=/etc/apt/keyrings/claude-code.asc] https://downloads.claude.ai/claude-code/apt/stable stable main" \
>   | sudo tee /etc/apt/sources.list.d/claude-code.list
> sudo apt update
> sudo apt install claude-code
> ```
>
> 代わりに `latest` チャネルを使用する場合は、URL パスとスイート名の両方が変わります。次の `deb` 行を使用してください：
>
> ```bash theme={null}
> echo "deb [signed-by=/etc/apt/keyrings/claude-code.asc] https://downloads.claude.ai/claude-code/apt/latest latest main" \
>   | sudo tee /etc/apt/sources.list.d/claude-code.list
> ```
>
> 後でアップグレードするには、`sudo apt update && sudo apt upgrade claude-code` を実行します。

> [tab] dnf
>
> Fedora および RHEL 向けです。次のコマンドで `stable` チャネルを設定します：
>
> ```bash theme={null}
> sudo tee /etc/yum.repos.d/claude-code.repo <<'EOF'
> [claude-code]
> name=Claude Code
> baseurl=https://downloads.claude.ai/claude-code/rpm/stable
> enabled=1
> gpgcheck=1
> gpgkey=https://downloads.claude.ai/keys/claude-code.asc
> EOF
> sudo dnf install claude-code
> ```
>
> 代わりに `latest` チャネルを使用するには、`baseurl` を `latest` リポジトリに設定します：
>
> ```ini theme={null}
> baseurl=https://downloads.claude.ai/claude-code/rpm/latest
> ```
>
> dnf は初回インストール時にキーをダウンロードし、フィンガープリントの確認を求めます。受け入れる前に、フィンガープリントが `31DD DE24 DDFA B679 F42D 7BD2 BAA9 29FF 1A7E CACE` と一致することを確認してください。
>
> 後でアップグレードするには、`sudo dnf upgrade claude-code` を実行します。

> [tab] apk
>
> Alpine Linux 向けです。以下のコマンドは `stable` チャネルを設定します：
>
> ```sh theme={null}
> wget -O /etc/apk/keys/claude-code.rsa.pub \
>   https://downloads.claude.ai/keys/claude-code.rsa.pub
> echo "https://downloads.claude.ai/claude-code/apk/stable" >> /etc/apk/repositories
> apk add bash claude-code
> ```
>
> `latest` チャネルに切り替えるには、`stable` リポジトリの行を削除して `latest` リポジトリを追加します：
>
> ```sh theme={null}
> sed -i '\|downloads.claude.ai/claude-code/apk/stable|d' /etc/apk/repositories
> echo "https://downloads.claude.ai/claude-code/apk/latest" >> /etc/apk/repositories
> ```
>
> ダウンロードしたキーを `sha256sum /etc/apk/keys/claude-code.rsa.pub` で検証します。`395759c1f7449ef4cdef305a42e820f3c766d6090d142634ebdb049f113168b6` と出力されるはずです。
>
> 後でアップグレードするには、`apk update && apk upgrade claude-code` を実行します。

### npm でのインストール

> [!NOTE]
>
> シェルで `npm --version` が `12` から始まるバージョンを出力する場合は、代わりに [npm 12 でのインストールを修正する](https://code.claude.com/docs/ja/troubleshoot-install.md#fix-an-npm-12-install)の手順に従ってください。`sudo` でインストールしないでください。Claude Code は自身を更新する際に `sudo` なしで npm を実行するため、`sudo` を必要とするインストールは自動更新できません。

Claude Code をグローバル npm パッケージとしてインストールすることもできます。npm パッケージには [Node.js 22 以上](https://nodejs.org/en/download)が必要です。古い Node.js バージョンでは、npm はデフォルトで、失敗するのではなく `EBADENGINE` 警告を出力してインストールを完了します。パッケージはランタイムで Node.js を使用しないネイティブバイナリをダウンロードするため、インストールされた `claude` は引き続き実行できます。

```bash theme={null}
npm install -g @anthropic-ai/claude-code@latest
```

npm パッケージは、スタンドアロンインストーラーと同じネイティブバイナリをインストールします。npm は `@anthropic-ai/claude-code-darwin-arm64` などのプラットフォームごとのオプションの依存パッケージを通じてバイナリを取得し、postinstall ステップでそれを所定の場所にリンクします。インストールされた `claude` バイナリ自体は Node を呼び出しません。

npm インストールでサポートされているプラットフォームは、`darwin-arm64`、`darwin-x64`、`linux-x64`、`linux-arm64`、`linux-x64-musl`、`linux-arm64-musl`、`win32-x64`、`win32-arm64` です。パッケージマネージャーでオプションの依存関係が許可されている必要があります。インストール後にバイナリが見つからない場合は、[トラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md#native-binary-not-found-after-npm-install)を参照してください。

npm でのインストールをアップグレードするには、`npm install -g @anthropic-ai/claude-code@latest` を実行します。`npm update -g` は避けてください。これは元のインストール時の semver 範囲に従うため、最新リリースに移行しない場合があります。

> [!WARNING]
>
> `sudo npm install -g` は使用しないでください。権限の問題やセキュリティリスクにつながる可能性があります。権限エラーが発生した場合は、[権限エラーのトラブルシューティング](https://code.claude.com/docs/ja/troubleshoot-install.md#permission-errors-during-installation)を参照してください。

### ネットワークストレージへのインストール

実行中のセッションは、起動時だけでなく動作中にも Claude Code 実行ファイルの一部をディスクから読み取ります。ネットワークストレージ上でファイルが切り詰められたり削除されたりするなどして、セッションの途中でファイルが読み取れなくなると、セッションはクラッシュします。Linux では、シェルはこれを `Bus error` として報告します。

複数のマシンにマウントされた NFS ホームなど、ホームディレクトリがネットワークストレージ上にある場合は、各セッションの実行ファイルがセッション終了まで読み取り可能な状態を保つようにインストールを配置してください:

* **ローカルディスクにインストールする**: [Linux パッケージマネージャー](#install-with-linux-package-managers)や独自のデプロイツールなどを使用して、各マシンのローカルファイルシステムにバイナリを配置します。ユーザーごとの npm プレフィックスとネイティブインストーラーのデフォルトの `~/.local/share/claude/versions/` ディレクトリは、どちらもホームディレクトリ内にあります。
* **各バージョンを専用のディレクトリに保持する**: `npm install -g` で npm インストールをその場でアップグレードすると、以前のバイナリが削除されます。複数のマシンが共有するストレージでは、他のマシン上のセッションがまだ実行中のファイルが削除されることになります。新しいバージョンはそれぞれ古いバージョンの隣にインストールし、ユーザーをそちらに移行してください。
* **古いバージョンは、どのマシンでも実行されている可能性がなくなってから削除する**: マシンは他のマシンで実行中のプロセスを確認できないため、削除前に実行中のプロセスを確認するだけでは不十分です。
* **Claude Code 自体の更新をオフにする**: [`DISABLE_UPDATES`](https://code.claude.com/docs/ja/env-vars) を設定し、独自のツールで新しいバージョンをインストールします。そうしないと、あるマシンでの npm インストールの自動更新が同じインプレースアップグレードを実行し、他のマシン上のセッションが実行中のバイナリを削除してしまいます。ユーザーは引き続き `claude update` や `claude install` を実行できるため、`DISABLE_AUTOUPDATER` を設定するだけでは不十分です。[自動更新を無効にする](#disable-auto-updates)を参照してください。

ネイティブインストーラーは `~/.local/share/claude/versions/` から古いバージョンを自動的に削除します。このディレクトリが共有ストレージ上にある場合、この点が問題になります。ランチャーが指しているバージョンと、同じマシン上のセッションが実行中のバージョンに加えて、最新の 2 つのバージョンを保持し、残りを削除します。

削除されたバージョンを実行している別のマシン上のセッションは、そのバイナリを失います。[カスタムランチャー](#custom-launchers)を使用する場合、Claude Code はインストールされたすべてのバージョンを保持し、クリーンアップはユーザーに任されます。

### バイナリ整合性とコード署名

各リリースでは、すべてのプラットフォーム向けバイナリの SHA256 チェックサムを含む `manifest.json` が公開されます。マニフェストは Anthropic の GPG キーで署名されているため、マニフェストの署名を検証すると、そこに記載されているすべてのバイナリも間接的に検証されます。

#### マニフェスト署名を検証

ステップ 1〜3 には、`gpg` と `curl` を備えた POSIX シェルが必要です。Windows では、Git Bash または WSL で実行してください。ステップ 4 には PowerShell のオプションも含まれています。

**1. 公開鍵をダウンロードしてインポートする**

リリース署名キーは固定の URL で公開されています。

```bash theme={null}
curl -fsSL https://downloads.claude.ai/keys/claude-code.asc | gpg --import
```

インポートしたキーのフィンガープリントを表示します。

```bash theme={null}
gpg --fingerprint security@anthropic.com
```

出力に次のフィンガープリントが含まれていることを確認します：

```text theme={null}
31DD DE24 DDFA B679 F42D  7BD2 BAA9 29FF 1A7E CACE
```

**2. マニフェストと署名をダウンロードする**

`VERSION` を検証したいリリースに設定します。

```bash theme={null}
REPO=https://downloads.claude.ai/claude-code-releases
VERSION=2.1.89
curl -fsSLO "$REPO/$VERSION/manifest.json"
curl -fsSLO "$REPO/$VERSION/manifest.json.sig"
```

**3. 署名を検証する**

マニフェストに対して分離署名を検証します。

```bash theme={null}
gpg --with-fingerprint --verify manifest.json.sig manifest.json
```

有効な結果は `Good signature from "Anthropic Claude Code Release Signing <security@anthropic.com>"` を報告します。デフォルト設定では、`gpg` は新しくインポートされたキーに対して `WARNING: This key is not certified with a trusted signature!` も出力します。これは想定どおりの動作です。`Good signature` 行は暗号化チェックが成功したことを確認します。

Anthropic のキーがマニフェストに署名したことを確認するには、出力の末尾にある `Primary key fingerprint` 行を、このページのステップ 1 に記載されているフィンガープリントと比較します。両者が一致し、出力に `BAD signature` が表示されていなければ、ステップ 4 に進みます。それ以外の場合は、このマニフェストを使用しないでください。

**4. マニフェストに対してバイナリを確認する**

バイナリの SHA256 チェックサムを、`manifest.json` 内の `platforms.<platform>.checksum` に記載されている値と比較します。以下のコマンドは、現在のディレクトリに `claude` バイナリがあることを前提としています。代わりにインストール済みのネイティブバイナリを検証するには、`~/.local/share/claude/versions/VERSION` に対してコマンドを実行し、VERSION をステップ 2 で設定したリリースに置き換えます。

> [tab] Linux
>
> ```bash theme={null}
> sha256sum claude
> ```

> [tab] macOS
>
> ```bash theme={null}
> shasum -a 256 claude
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> (Get-FileHash claude.exe -Algorithm SHA256).Hash.ToLower()
> ```

> [!NOTE]
>
> マニフェスト署名は、`2.1.89` 以降のリリースで利用できます。それより前のリリースでは、分離署名なしで `manifest.json` にチェックサムが公開されています。

#### プラットフォームコード署名

署名付きマニフェストに加えて、個別のバイナリには、サポートされている場合はプラットフォーム固有のコード署名が付与されています。

* **macOS**：「Anthropic PBC」によって署名され、Apple によって公証されています。`codesign --verify --verbose ./claude` で検証します。
* **Windows**：「Anthropic, PBC」によって署名されています。`Get-AuthenticodeSignature .\claude.exe` で検証します。
* **Linux**：バイナリは個別にコード署名されていません。`claude-code-releases` バケットから直接ダウンロードする場合、またはネイティブインストーラーを使用する場合は、上記のマニフェスト署名で整合性を検証してください。[apt、dnf、または apk](#install-with-linux-package-managers) でインストールする場合は、パッケージマネージャーがリポジトリの署名キーを使用して署名を自動的に検証します。

## Claude Code をアンインストール

Claude Code を削除するには、インストール方法に応じた手順に従ってください。削除後も `claude` が実行される場合は、2 つ目のインストールが存在するか、古いインストーラーによるシェルエイリアスが残っている可能性があります。それを見つけて削除するには、[競合するインストールを確認する](https://code.claude.com/docs/ja/troubleshoot-install.md#check-for-conflicting-installations)を参照してください。

### ネイティブインストールをアンインストール

Claude Code のバイナリとバージョンファイルを削除します：

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> rm -f ~/.local/bin/claude
> rm -rf ~/.local/share/claude
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> Remove-Item -Path "$env:USERPROFILE\.local\bin\claude.exe" -Force
> Remove-Item -Path "$env:USERPROFILE\.local\share\claude" -Recurse -Force
> ```

### Homebrew でアンインストール

インストールした Homebrew cask を削除します。安定版 cask をインストールした場合：

```bash theme={null}
brew uninstall --cask claude-code
```

最新版 cask をインストールした場合：

```bash theme={null}
brew uninstall --cask claude-code@latest
```

### WinGet でアンインストール

WinGet パッケージを削除します：

```powershell theme={null}
winget uninstall Anthropic.ClaudeCode
```

### apt、dnf、または apk でアンインストール

パッケージとリポジトリの設定を削除します：

> [tab] apt
>
> ```bash theme={null}
> sudo apt remove claude-code
> sudo rm /etc/apt/sources.list.d/claude-code.list /etc/apt/keyrings/claude-code.asc
> ```

> [tab] dnf
>
> ```bash theme={null}
> sudo dnf remove claude-code
> sudo rm /etc/yum.repos.d/claude-code.repo
> ```

> [tab] apk
>
> ```sh theme={null}
> apk del claude-code
> sed -i '\|downloads.claude.ai/claude-code/apk|d' /etc/apk/repositories
> rm /etc/apk/keys/claude-code.rsa.pub
> ```

### npm でアンインストール

グローバルの npm パッケージを削除します：

```bash theme={null}
npm uninstall -g @anthropic-ai/claude-code
```

### 設定ファイルを削除

> [!WARNING]
>
> 設定ファイルを削除すると、すべての設定、許可されたツール、MCP サーバーの設定、セッション履歴が削除されます。

VS Code 拡張機能、JetBrains プラグイン、Desktop アプリも `~/.claude/` に書き込みます。これらのいずれかがまだインストールされている場合、次回実行時にディレクトリが再作成されます。Claude Code を完全に削除するには、これらのファイルを削除する前に、[VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md#uninstall-the-extension)、JetBrains プラグイン、Desktop アプリをアンインストールしてください。

Claude Code の設定とキャッシュデータを削除するには：

> [tab] macOS, Linux, WSL
>
> ```bash theme={null}
> # ユーザー設定と状態を削除
> rm -rf ~/.claude
> rm ~/.claude.json
>
> # プロジェクト固有の設定を削除（プロジェクトディレクトリから実行）
> rm -rf .claude
> rm -f .mcp.json
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> # ユーザー設定と状態を削除
> Remove-Item -Path "$env:USERPROFILE\.claude" -Recurse -Force
> Remove-Item -Path "$env:USERPROFILE\.claude.json" -Force
>
> # プロジェクト固有の設定を削除（プロジェクトディレクトリから実行）
> Remove-Item -Path ".claude" -Recurse -Force
> Remove-Item -Path ".mcp.json" -Force
> ```
