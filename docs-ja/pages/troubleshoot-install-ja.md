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

# インストールとログインのトラブルシューティング

> Claude Code のインストールまたはサインイン時に、コマンドが見つからない、PATH、権限、ネットワーク、認証エラーを修正します。

インストールが失敗した場合、またはサインインできない場合は、以下からエラーを見つけてください。Claude Code が動作している場合のランタイム問題については、[トラブルシューティング](https://code.claude.com/docs/ja/troubleshooting.md)を参照してください。設定が適用されない、またはフックが発火しないなどの設定の問題については、[設定をデバッグする](https://code.claude.com/docs/ja/debug-your-config.md)を参照してください。

## エラーを探す

次の表は、インストールとログインに関するエラーメッセージと症状、およびそれぞれの解決策をまとめたものです。

| 表示される内容 | 解決策 |
| :- | :- |
| `command not found: claude` または `'claude' is not recognized` | [PATH を修正する](#command-not-found-claude-after-installation) |
| `Native installation exists but ... is not in your PATH` | [インストールディレクトリを PATH に追加する](#verify-your-path) |
| `where.exe claude` の実行結果が `INFO: Could not find files for the given pattern(s).` | [Claude Code がインストールされているか確認する](#check-for-conflicting-installations) |
| `zsh: permission denied: /Users/you/.zshrc` または `bash: /home/you/.bashrc: Permission denied` | [シェル設定ファイルを書き込み可能にする](#permission-denied-when-adding-to-your-path) |
| `syntax error near unexpected token '<'` | [インストールスクリプトが HTML を返す](#install-script-returns-html-instead-of-a-shell-script) |
| CMD で `< was unexpected at this time` | [インストールスクリプトが HTML を返す](#install-script-returns-html-instead-of-a-shell-script) |
| `The term 'System.Xml.XmlDocument' is not recognized` | [インストールスクリプトが HTML を返す](#install-script-returns-html-instead-of-a-shell-script) |
| `curl: (22) The requested URL returned error: 403` | [インストールスクリプトが 403 を返した](#install-script-returns-html-instead-of-a-shell-script) |
| `curl: (23)` または `curl: (56) Failure writing output to destination` | [接続を確認するか、別のインストーラーを使用する](#curl-56-failure-writing-output-to-destination) |
| Linux でのインストール中に `Killed` | [メモリを解放するか、スワップ領域を追加する](#install-killed-on-low-memory-linux-servers) |
| `Installation was killed before it could finish` | [メモリを解放してから、インストーラーを再実行する](#installation-was-killed-before-it-could-finish) |
| インストール中に `Raw mode is not supported` | [インストーラーを再実行する](#raw-mode-is-not-supported-during-install) |
| インストール中に `EACCES: permission denied` | [インストールディレクトリの権限を修正する](#permission-errors-during-installation) |
| `TLS connect error` または `SSL/TLS secure channel` | [CA 証明書を更新する](#tls-or-ssl-connection-errors) |
| `CRYPT_E_NO_REVOCATION_CHECK` または `CRYPT_E_REVOCATION_OFFLINE` | [ブロックされた失効確認を回避する](#tls-or-ssl-connection-errors) |
| `Failed to fetch version` またはダウンロードサーバーに到達できない | [ネットワークとプロキシの設定を確認する](#check-network-connectivity)か、証明書エラーの場合は[企業の CA 証明書を設定する](#tls-or-ssl-connection-errors) |
| `The connection dropped while downloading the update` または `Download timed out: exceeded the total deadline` | [アップデートを再実行するか、プロキシを設定する](#the-connection-dropped-while-downloading-the-update) |
| `Failed to get latest version`、`Failed to get manifest`、または `Failed to download binary` | [メッセージの原因となっているエラーを特定して修正する](#windows-install-script-download-errors) |
| `Release verification failed for Claude Code` | [`claude update` または `claude install` を再実行する](#release-verification-failed) |
| セッションのフッターに赤字で `Auto-update failed · Run claude doctor` | [シェルから `claude update` を実行する](#auto-update-failed) |
| `claude update` または `claude install` から `did not return a version` | ダウンロードサーバーが何を返しているかを確認するには、`curl -s https://downloads.claude.ai/claude-code-releases/latest` を実行します。PowerShell では、`curl` の代わりに `curl.exe` と入力してください。出力がバージョン番号でない場合は、ネットワークフィルターまたはプロキシで `downloads.claude.ai` を許可してください。その後、アップデートまたはインストールを再試行します |
| `irm is not recognized` または `The token '&&' is not a valid statement separator` | [シェルに合ったコマンドを使用する](#wrong-install-command-on-windows) |
| `Cask 'claude-code' is unavailable: No Cask with this name exists` | [Homebrew を更新する](#homebrew-cask-unavailable-or-outdated) |
| `Cask 'claude-code@latest' is not installed` | [インストールした cask をアップグレードする](#cask-is-not-installed) |
| `'bash' is not recognized as the name of a cmdlet` | [Windows 用のインストーラーコマンドを使用する](#wrong-install-command-on-windows) |
| `A parameter cannot be found that matches parameter name 'fsSL'` | [Windows 用のインストーラーコマンドを使用する](#wrong-install-command-on-windows) |
| `Claude Code on Windows requires either Git for Windows (for bash) or PowerShell` | [シェルをインストールする](#claude-code-on-windows-requires-either-git-for-windows-for-bash-or-powershell) |
| `Claude Code does not support 32-bit Windows` | [x86 版ではなく Windows PowerShell を開く](#claude-code-does-not-support-32-bit-windows) |
| `The process cannot access the file ... because it is being used by another process` | [ダウンロードフォルダーをクリアして再試行する](#the-process-cannot-access-the-file-during-windows-install) |
| `Error loading shared library` | [システムに合わないバイナリバリアントを使用している](#linux-musl-or-glibc-binary-mismatch) |
| `Illegal instruction` | [アーキテクチャまたは CPU 命令セットの不一致](#illegal-instruction) |
| WSL で `cannot execute binary file: Exec format error` | [WSL1 でのネイティブバイナリのリグレッション](#exec-format-error-on-wsl1) |
| セッション実行中に `Bus error` または `oh no: Bun has crashed` | [実行ファイルを読み取り可能な状態に保つ](#bus-error-while-a-session-is-running) |
| PowerShell インストーラーは完了するが、`claude` が見つからないか古いバージョンが表示される | [インストールディレクトリを PATH に追加し](#verify-your-path)、新しいターミナルを開く |
| macOS で `dyld: Symbol not found`、`dyld: cannot load`、または `Abort trap` | [バイナリの非互換性](#dyld-cannot-load-on-macos) |
| `claude update` が `Checking for updates` の後で停止する、または `claude doctor` が何も出力せずに停止する | [シェル設定ファイルのパスにあるディレクトリを移動する](#claude-update-or-claude-doctor-hangs) |
| HTML タグや CSS を含む `Invoke-Expression` または `iex` の解析エラー、あるいは `ParseException` を伴う `ParserError` | [インストールスクリプトが HTML を返す](#install-script-returns-html-instead-of-a-shell-script) |
| `running scripts is disabled on this system` または `PSSecurityException` | [npm のシムの実行を許可する](#running-scripts-is-disabled-on-this-system) |
| `Error: claude native binary not installed` | [npm でのインストールを完了する](#native-binary-not-found-after-npm-install) |
| `npm skipped the install script` | [npm 12 でのインストールを修正する](#fix-an-npm-12-install) |
| npm でのインストールまたは更新中に `Native package "<name>" not found in full` | インストールを再実行する。ディスクがいっぱいの場合は、先に空き容量を確保する |
| 更新または再インストール中に `npm error code ENOTEMPTY` | [残っているパッケージディレクトリを削除する](#npm-enotempty-during-update-or-reinstall) |
| Windows で更新直後に `'claude' is not recognized` | [バックアップから `claude.exe` を復元する](#claude-exe-missing-after-an-update-on-windows) |
| Windows で、インストールコマンドがスクリプトのテキストを表示するだけで何もインストールされない | [完全なインストールコマンドを実行する](#wrong-install-command-on-windows) |
| `App unavailable in region` | Claude Code はお住まいの国では利用できません。[サポート対象の国](https://www.anthropic.com/supported-countries)を参照してください。 |
| `unable to get local issuer certificate` | [企業の CA 証明書を設定する](#tls-or-ssl-connection-errors) |
| `OAuth error`、`That doesn't look like the full code`、または `403 Forbidden` | [認証を修正する](#login-and-authentication) |
| `Claude Code access has not been granted for this account` | [Claude Code を含むロールを取得する](#claude-code-access-has-not-been-granted-for-this-account) |
| `That code wasn't accepted` | 再度サインインして、新しいコードを貼り付ける |
| セットアップ中に `Unable to connect to Anthropic services` | エラーリファレンスの [Unable to connect to Anthropic services](https://code.claude.com/docs/ja/errors.md#unable-to-connect-to-anthropic-services) を参照してください |
| `Could not load the default credentials` または `Could not load credentials from any providers` | [Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry の認証情報](#bedrock-agent-platform-or-foundry-credentials-not-loading) |
| `ChainedTokenCredential authentication failed` または `CredentialUnavailableError` | [Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry の認証情報](#bedrock-agent-platform-or-foundry-credentials-not-loading) |
| `API Error: 500`、`529 Overloaded`、`429`、または上記にないその他の 4xx および 5xx エラー | [エラーリファレンス](https://code.claude.com/docs/ja/errors.md)を参照してください |

問題が一覧にない場合は、以下の診断チェックを順に実行して原因を絞り込んでください。

> [!TIP]
>
> ターミナルを一切使いたくない場合は、[Claude Code デスクトップアプリ](https://code.claude.com/docs/ja/desktop-quickstart.md)を使えば、グラフィカルインターフェースから Claude Code をインストールして使用できます。[macOS](https://claude.ai/claude-code/desktop-download?platform=mac\&utm_source=claude_code\&utm_medium=docs) 版または [Windows](https://claude.ai/claude-code/desktop-download?platform=win\&utm_source=claude_code\&utm_medium=docs) 版をダウンロードすれば、コマンドラインでのセットアップなしでコーディングを始められます。Linux では、[Linux のインストール手順](https://code.claude.com/docs/ja/desktop-linux.md)に従って apt でアプリをインストールしてください。

## 診断チェックを実行する

### ネットワーク接続を確認する

インストーラーは `downloads.claude.ai` からダウンロードします。到達可能であることを確認してください：

> [tab] macOS/Linux
>
> ```bash theme={null}
> curl -sI https://downloads.claude.ai/claude-code-releases/latest
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> curl.exe -sI https://downloads.claude.ai/claude-code-releases/latest
> ```
>
> PowerShell は `curl` を `Invoke-WebRequest` にエイリアスしており、`-sI` フラグを拒否するため、`curl.exe` を明示的に呼び出してください。

最初の行が `200` ステータスを表示している場合、サーバーに到達しました。macOS と Linux では `HTTP/2 200` が表示され、Windows に含まれる `curl.exe` からは `HTTP/1.1 200 OK` が表示されます。その他の結果は原因を示しています：

* `403`：通常、プロキシまたはネットワークフィルターがホストをブロックしているか、Claude Code が[ご利用の地域では利用できません](https://www.anthropic.com/supported-countries)
* `5xx`：通常、一時的なサービスの問題です。数分待ってから再試行してください

出力がない場合、またはインストーラーに `Could not resolve host` や接続タイムアウトが表示される場合は、接続に失敗しています。次の原因を確認してください：

* `downloads.claude.ai` をブロックしている企業ファイアウォールまたはプロキシ
* 地域的なネットワーク制限：VPN または別のネットワークを試してください
* TLS/SSL の問題：[TLS または SSL 接続エラー](#tls-or-ssl-connection-errors)を参照してください

企業プロキシの背後にいる場合は、インストール前に `HTTPS_PROXY` と `HTTP_PROXY` をプロキシのアドレスに設定してください。プロキシ URL がわからない場合は IT チームに問い合わせるか、ブラウザのプロキシ設定を確認してください。

この例は両方のプロキシ変数を設定してから、プロキシを通じてインストーラーを実行します：

> [tab] macOS/Linux
>
> ```bash theme={null}
> export HTTP_PROXY=http://proxy.example.com:8080
> export HTTPS_PROXY=http://proxy.example.com:8080
> curl -fsSL https://claude.ai/install.sh | bash
> ```

> [tab] Windows PowerShell
>
> Windows に含まれているバージョンである Windows PowerShell 5.1 では、Windows の **設定 > ネットワークとインターネット > プロキシ** ページでもプロキシが設定されていることを確認してください。インストールスクリプトはそのプロキシを経由してダウンロードします。
>
> 次に、新しい PowerShell ウィンドウで以下のコマンドを実行します：
>
> ```powershell theme={null}
> $env:HTTP_PROXY = 'http://proxy.example.com:8080'
> $env:HTTPS_PROXY = 'http://proxy.example.com:8080'
> irm https://claude.ai/install.ps1 | iex
> ```

### PATH を確認する

インストールが成功しても、`claude` を実行するときに `command not found` または `not recognized` エラーが表示される場合、インストールディレクトリが PATH に含まれていません。シェルは PATH にリストされているディレクトリ内のプログラムを検索し、インストーラーは macOS/Linux では `~/.local/bin/claude` に、Windows では `%USERPROFILE%\.local\bin\claude.exe` に `claude` を配置します。

インストーラーはこのケースを検出し、出力の `Setup notes:` の下に報告します。macOS と Linux では `Native installation exists but ~/.local/bin is not in your PATH.`、Windows では `Native installation exists but C:\Users\you\.local\bin is not in your PATH.` と表示されます。インストーラーはこの注記とともに修正方法を出力しますが、PATH 自体は変更しません。

> [!NOTE]
>
> [VS Code 拡張機能](https://code.claude.com/docs/ja/vs-code.md)は `claude` をこの場所に配置しません。拡張機能ディレクトリ内に CLI のプライベートコピーをバンドルし、独自のチャットパネル用に使用し、PATH に追加しません。拡張機能のみをインストールした場合、`~/.local/bin/claude` は存在しません。ターミナルから `claude` を使用するには[スタンドアロンインストール](https://code.claude.com/docs/ja/setup.md)を実行してから、以下を続行してください。

まずプログラムがそもそも存在するかを確認し、次にそのフォルダーが PATH に含まれているかを確認します。PATH の修正は永続的なので、一度適用すれば済みます。使用しているプラットフォームのタブを選び、そのコマンドを実行してください。macOS と Linux ではターミナルで、Windows では PowerShell またはコマンドプロンプトで実行します。

> [tab] macOS/Linux
>
> インストーラーがプログラムを配置したことを確認します：
>
> ```bash theme={null}
> ls -la ~/.local/bin/claude
> ```
>
> * **`No such file or directory`**：ネイティブインストールがありません。npm、Homebrew、Linux パッケージマネージャーなど別の方法で Claude Code をインストールしていない場合は、[Claude Code をインストール](https://code.claude.com/docs/ja/setup.md#install-claude-code)してください。別の方法でインストールした場合は、[競合するインストールを確認する](#check-for-conflicting-installations)を参照してください。
> * **ファイルの一覧が表示される**：プログラムは存在します。次に PATH を確認してください。
>
> PATH エントリをリストし、インストールフォルダーでフィルタリングします：
>
> ```bash theme={null}
> echo $PATH | tr ':' '\n' | grep -Fx "$HOME/.local/bin"
> ```
>
> これが `/Users/you/.local/bin` または `/home/you/.local/bin` を出力する場合、ディレクトリは PATH に含まれており、[競合するインストールを確認する](#check-for-conflicting-installations)にスキップできます。出力がない場合は、使用しているシェル用の 2 つのコマンドでシェル設定に追加してください。`echo` コマンドは新しいターミナルすべてに対して設定を保存し、`source` は現在のウィンドウに設定を適用します。`echo` コマンドは成功しても何も出力しません。
>
> macOS のデフォルトである Zsh の場合：
>
> ```bash theme={null}
> echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
> source ~/.zshrc
> ```
>
> Linux 上の Bash（ほとんどのディストリビューションでデフォルト）の場合：
>
> ```bash theme={null}
> echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
> source ~/.bashrc
> ```
>
> macOS 上の Bash の場合は、代わりに行を `~/.bash_profile` に追加してください。macOS 上のターミナルは Bash をログインシェルとして起動し、`~/.bashrc` を無視して、存在する `~/.bash_profile`、`~/.bash_login`、または `~/.profile` の最初のものだけを読み込みます。既に `~/.bash_login` または `~/.profile` があり、`~/.bash_profile` がない場合は、`~/.bash_profile` を作成するのではなく、そのファイルに行を入れてください：
>
> ```bash theme={null}
> echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bash_profile
> source ~/.bash_profile
> ```
>
> または、ターミナルを閉じて再度開いてください。
>
> `echo` コマンドが `permission denied` を出力する場合は、[PATH への追加時の `permission denied`](#permission-denied-when-adding-to-your-path) を参照してください。
>
> fish や Nushell などの他のシェルの場合は、シェル独自の設定構文を使用して `~/.local/bin` を PATH に追加してから、ターミナルを再起動してください。
>
> 修正が機能したことを確認してください：
>
> ```bash theme={null}
> claude --version
> ```
>
> それでも `claude` が見つからない場合は、次の原因を確認してください：
>
> * **ターミナルが変更前から開いている**：既に開いていたウィンドウは古い PATH を保持し、エディター内のターミナルはエディターから PATH を引き継ぎます。新しいウィンドウを開くか、エディターを終了して再度開いてください。
> * **行が保存されていない**：使用しているシェルのファイル名で `grep -n '.local/bin' ~/.zshrc` を実行してください。行が存在すれば、行番号付きでその行が出力されます。何も出力されない場合は、2 つの PATH コマンドを再度実行してください。
> * **行が別のシェルのファイルに追加された**：`echo $0` を実行して使用しているシェルを確認し、そのシェル用の 2 つの PATH コマンドを実行してください。

> [tab] Windows PowerShell
>
> インストーラーがプログラムを配置したことを確認します：
>
> ```powershell theme={null}
> Test-Path "$env:USERPROFILE\.local\bin\claude.exe"
> ```
>
> * **`False`**：ネイティブインストールがありません。npm や WinGet など別の方法で Claude Code をインストールしていない場合は、[Claude Code をインストール](https://code.claude.com/docs/ja/setup.md#install-claude-code)してください。別の方法でインストールした場合は、[競合するインストールを確認する](#check-for-conflicting-installations)を参照してください。
> * **`True`**：プログラムは存在します。次に PATH を確認してください。
>
> PATH エントリをリストし、インストールフォルダーでフィルタリングします：
>
> ```powershell theme={null}
> $env:PATH -split ';' | Select-String '\.local\\bin'
> ```
>
> これが `C:\Users\you\.local\bin` を出力する場合、ディレクトリは PATH に含まれており、[競合するインストールを確認する](#check-for-conflicting-installations)にスキップできます。出力がない場合は、インストールディレクトリをユーザー PATH に追加してください：
>
> ```powershell theme={null}
> $currentPath = [Environment]::GetEnvironmentVariable('PATH', 'User')
> [Environment]::SetEnvironmentVariable('PATH', ("$currentPath;$env:USERPROFILE\.local\bin" -replace ';+', ';').TrimStart(';'), 'User')
> ```
>
> 変更を有効にするためにターミナルを再起動してください。
>
> 修正が機能したことを確認してください：
>
> ```powershell theme={null}
> claude --version
> ```
>
> 新しいターミナルでもまだ `claude` が見つからない場合は、次の原因を確認してください：
>
> * **ターミナルがエディター内で実行されている**：エディターから PATH を引き継ぐため、エディターを終了して再度開いてください。
> * **変更が保存されていない**：`[Environment]::GetEnvironmentVariable('PATH', 'User')` を実行し、出力される PATH に `.local\bin` が含まれているか確認してください。含まれていない場合は、2 つのコマンドを再度実行してください。

> [tab] Windows CMD
>
> インストーラーがプログラムを配置したことを確認します：
>
> ```batch theme={null}
> dir "%USERPROFILE%\.local\bin\claude.exe"
> ```
>
> * **`File Not Found` または `The system cannot find the path specified.`**：ネイティブインストールがありません。npm や WinGet など別の方法で Claude Code をインストールしていない場合は、[Claude Code をインストール](https://code.claude.com/docs/ja/setup.md#install-claude-code)してください。別の方法でインストールした場合は、[競合するインストールを確認する](#check-for-conflicting-installations)を参照してください。
> * **`claude.exe` の一覧が表示される**：プログラムは存在します。次に PATH を確認してください。
>
> PATH エントリをリストし、インストールフォルダーでフィルタリングします：
>
> ```batch theme={null}
> echo %PATH% | findstr /i "local\bin"
> ```
>
> 出力がない場合は、システム設定を開き、環境変数に移動して、`%USERPROFILE%\.local\bin` をユーザー PATH 変数に追加してください。ターミナルを再起動してください。
>
> 修正が機能したことを確認してください：
>
> ```batch theme={null}
> claude --version
> ```
>
> 新しいターミナルでもまだ `claude` が見つからない場合、エディター内のターミナルはエディターから PATH を引き継ぐため、エディターも終了して再度開いてください。

### 競合するインストールを確認する

複数の Claude Code インストールはバージョンの不一致または予期しない動作を引き起こす可能性があります。インストールされているものを確認してください：

> [tab] macOS/Linux
>
> PATH に見つかったすべての `claude` バイナリをリストします：
>
> ```bash theme={null}
> which -a claude
> ```
>
> これが `claude not found`、`no claude in` で始まる行を出力する場合、または何も出力しない場合、PATH 上に `claude` はありません。次のチェックで、そもそもインストールされているかどうかがわかります。
>
> `claude` バイナリが来ることができる 3 つの場所を確認してください。`~/.local/bin/claude` はネイティブインストーラー、`~/.claude/local/` は Claude Code の古いバージョンによって作成されたレガシーローカル npm インストール、npm グローバルリストは `-g` インストールを示します：
>
> ```bash theme={null}
> ls -la ~/.local/bin/claude
> ```
>
> ネイティブインストールは `~/.local/share/claude/versions/` へのシンボリックリンクを表示します。このパスに独自のランチャーを配置している場合は、[カスタムランチャー](https://code.claude.com/docs/ja/setup.md#custom-launchers)を参照してください。
>
> いずれかの `ls` コマンドが `No such file or directory` を出力する場合、それはエラーではありません。その場所に何もインストールされていないことを意味するため、次のチェックに進んでください。
>
> ```bash theme={null}
> ls -la ~/.claude/local/
> ```
>
> ```bash theme={null}
> npm -g ls @anthropic-ai/claude-code 2>/dev/null
> ```
>
> `ls -la ~/.local/bin/claude` が `No such file or directory` を出力した場合、ネイティブインストールはありません。npm、Homebrew、Linux パッケージマネージャーなど別の方法で Claude Code をインストールしていない場合は、[Claude Code をインストール](https://code.claude.com/docs/ja/setup.md#install-claude-code)してください。`~/.local/bin/claude` が存在するのに `which -a claude` にリストされなかった場合、そのフォルダーは PATH に含まれていません。[PATH を確認する](#verify-your-path)を参照してください。

> [tab] Windows PowerShell
>
> PATH に見つかったすべての `claude` バイナリをリストします：
>
> ```powershell theme={null}
> where.exe claude
> ```
>
> これが `INFO: Could not find files for the given pattern(s).` を出力する場合、PATH 上に `claude` はありません。
>
> ネイティブインストーラーがバイナリを配置したかどうかを確認してください：
>
> ```powershell theme={null}
> Test-Path "$env:USERPROFILE\.local\bin\claude.exe"
> ```
>
> * **`True`**：ネイティブインストールは存在します。`where.exe` で何も見つからなかった場合、そのフォルダーは PATH に含まれていません。[PATH を確認する](#verify-your-path)を参照してください。
> * **`False`**：ネイティブインストールがありません。npm や WinGet など別の方法で Claude Code をインストールしていない場合は、[Claude Code をインストール](https://code.claude.com/docs/ja/setup.md#install-claude-code)してください。

複数のインストールが見つかった場合は、1 つだけを保持してください。macOS/Linux の `~/.local/bin/claude` または Windows の `%USERPROFILE%\.local\bin\claude.exe` でのネイティブインストールが推奨されます。余分なものを削除してください：

npm グローバルインストールをアンインストールします：

```bash theme={null}
npm uninstall -g @anthropic-ai/claude-code
```

レガシーローカル npm インストールを削除します：

> [tab] macOS/Linux
>
> ```bash theme={null}
> rm -rf ~/.claude/local
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\local"
> ```

macOS で Homebrew インストールを削除します。`claude-code@latest` cask をインストールした場合は、その名前に置き換えてください：

```bash theme={null}
brew uninstall --cask claude-code
```

Windows で WinGet インストールを削除します：

```powershell theme={null}
winget uninstall Anthropic.ClaudeCode
```

### ディレクトリ権限を確認する

権限が原因でインストールが失敗した場合は、作成または書き込みできなかったパスが表示されます。Windows ではインストールは `%USERPROFILE%` の下に書き込まれ、そこはデフォルトでユーザーが書き込み可能なため、このセクションはそこではほとんど適用されません。

macOS と Linux では、インストールは次の場所に書き込みます：

* `~/.claude/downloads/`：インストールコマンドがダウンロードしたバイナリを配置する場所
* `~/.local/bin/`：`claude` ランチャー
* `~/.local/share/claude/`：ダウンロードした各バージョン
* `~/.local/state/claude/`：ロックファイル
* `~/.cache/claude/`：ステージングされたダウンロード
* [`~/.claude.json`](https://code.claude.com/docs/ja/claude-directory)：グローバル設定ファイル。インストーラーはここにインストール方法を記録します

`XDG_DATA_HOME`、`XDG_STATE_HOME`、または `XDG_CACHE_HOME` を設定している場合、インストールは `~/.local/share`、`~/.local/state`、`~/.cache` の代わりにそれらを使用します。[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) を設定している場合、グローバル設定ファイルはホームディレクトリではなくそのディレクトリの下に置かれます。

Bash または Zsh で、不足しているディレクトリを作成し、それぞれが書き込み可能かどうかを確認してください：

```bash theme={null}
for dir in ~/.claude/downloads ~/.local/bin ~/.local/share/claude ~/.local/state/claude ~/.cache/claude; do
  mkdir -p "$dir" && test -w "$dir" && echo "writable: $dir" || echo "not writable: $dir"
done
```

書き込み可能でないディレクトリがある場合、またはインストールエラーにそのいずれかの中のパスが表示される場合は、これらすべてのディレクトリの所有権を取得してください。

最初の `chown` は `~/.local/bin` とその親ディレクトリ用、2 つ目はインストールディレクトリとその中身用です：

```bash theme={null}
sudo mkdir -p ~/.claude/downloads ~/.local/bin ~/.local/share/claude ~/.local/state/claude ~/.cache/claude
sudo chown -h $(whoami) ~/.claude ~/.local ~/.local/bin ~/.local/share ~/.local/state ~/.cache
sudo chown -R $(whoami) ~/.claude/downloads ~/.local/share/claude ~/.local/state/claude ~/.cache/claude
```

その後、[インストールコマンド](https://code.claude.com/docs/ja/setup.md#install-claude-code)を再度実行してください。

### バイナリが機能することを確認する

`claude --version` がバージョンを出力しても `claude` が起動時にクラッシュまたはハングする場合は、これらのチェックを実行して原因を特定してください。`claude --version` がコマンドが見つからないと言う場合は、最初に [PATH を確認する](#verify-your-path)に移動してください。以下のコマンドは `claude` が PATH にあることを前提としています。

バイナリが存在し、実行可能であることを確認してください：

> [tab] macOS/Linux
>
> ```bash theme={null}
> ls -la "$(command -v claude)"
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> Get-Command claude | Select-Object Source
> ```

Linux では、不足している共有ライブラリを確認してください。`ldd` が不足しているライブラリを表示する場合は、システムパッケージをインストールする必要があるかもしれません。Alpine Linux およびその他の musl ベースのディストリビューションについては、[Linux の musl または glibc バイナリの不一致](#linux-musl-or-glibc-binary-mismatch)を参照してください。

```bash theme={null}
ldd "$(command -v claude)" | grep "not found"
```

バイナリが実行できることを確認してください：

```bash theme={null}
claude --version
```

## よくあるインストールの問題

これらは最も頻繁に遭遇するインストール問題とその解決策です。

### インストールスクリプトが shell スクリプトではなく HTML を返す

ダウンロードしたものがインストールスクリプトでない場合、インストールコマンドは次のいずれかのエラーで失敗します。

**Bash または Zsh**：エラーには返されたページの最初の行が引用されます。

```text theme={null}
bash: line 1: syntax error near unexpected token `<'
bash: line 1: `<!DOCTYPE html>'
```

**PowerShell、パースエラー**：エラーは返されたページ内を指し、`iex` が HTML と CSS を PowerShell として実行しようとします。

```text theme={null}
iex : At line:1 char:2310
+ ... igin="anonymous"/><script type="text/javascript">!function(o,c){var n ...
Missing argument in parameter list.
...
```

表現は PowerShell のバージョンとシステム言語によって異なります。`Missing expression after unary operator '--'` または `ParserError` と `ParseException` が表示される場合があります。引用符で囲まれたテキスト内の HTML タグまたは CSS がこの失敗を示します。代わりに `-OutFile install.ps1` でダウンロードしても、保存されたファイルは同じウェブページなので、それも役に立ちません。

**PowerShell、`System.Xml.XmlDocument`**：エラーはページを引用する代わりにこの型名を示します。

```text theme={null}
System.Xml.XmlDocument : The term 'System.Xml.XmlDocument' is not recognized as the name of a cmdlet, function, script
file, or operable program.
```

`irm` がレスポンスを XML として解析できる場合、テキストではなく XML オブジェクトを返し、`iex` はそのオブジェクトの型名をコマンドとして実行しようとします。インストールスクリプトは PowerShell コードであり XML として解析できないため、このエラーもレスポンスがスクリプト以外のものだったことを意味します。型名の前後の表現は PowerShell のバージョンとシステム言語によって異なりますが、`System.Xml.XmlDocument` 自体は変わらないため、型名で照合してください。

**CMD**：次のエラーが表示され、その後に返されたページの HTML が続きます。

```text theme={null}
< was unexpected at this time.

C:\Users\you><!DOCTYPE html>...
```

最初の行はシステム言語で表示されるため、その後に続く HTML を確認してください。

**ページなしの 403**：リクエストのルーティング方法によっては、curl が HTML ボディなしで 403 ステータスを報告します。

```text theme={null}
curl: (22) The requested URL returned error: 403
```

これらはすべて、インストール URL がインストールスクリプトではなく、ウェブページ、XML ドキュメント、またはエラーステータスを返したことを意味します。エラー出力に「App unavailable in region」と引用されている場合、お住まいの国では Claude Code を利用できません。[サポートされている国](https://www.anthropic.com/supported-countries)を参照してください。

ボディなしの 403 は多くの場合同じ原因ですが、企業プロキシまたはファイアウォールがダウンロードをブロックしている場合もあります。サポートされている国にいるのに 403 が表示される場合は、以下の代替インストーラーを試す前に[ネットワーク接続を確認](#check-network-connectivity)してください。これらは同じホストに到達するためです。

それ以外の場合、これはネットワークの問題、地域的なルーティング、または一時的なサービス中断が原因で発生する可能性があります。

**解決策：**

1. **数分後に再試行する**：この問題は多くの場合一時的です。待機して元のコマンドを再度試してください。

2. **別のインストール方法を使用する**：ネイティブインストールとは異なり、Homebrew または WinGet でのインストールは[デフォルトでは自動更新されません](https://code.claude.com/docs/ja/setup.md#auto-updates)。

   macOS では、Homebrew 経由でインストールします。

   ```bash theme={null}
   brew install --cask claude-code
   ```

   Windows では、WinGet 経由でインストールします。

   ```powershell theme={null}
   winget install Anthropic.ClaudeCode
   ```

   次に `claude --version` を実行して確認します。コマンドは `2.1.211 (Claude Code)` などのバージョン番号を出力します。シェルが `claude` が見つからないと報告する場合は、新しいターミナルウィンドウを開いて再試行してください。インストール元のセッションは古い `PATH` を保持しています。

### インストール後の `command not found: claude`

インストールは完了しましたが、`claude` が機能しません。正確なエラーはプラットフォームによって異なります。

| プラットフォーム | エラーメッセージ |
| :- | :- |
| macOS | `zsh: command not found: claude` |
| Linux | `bash: claude: command not found` |
| Windows CMD | `'claude' is not recognized as an internal or external command` |
| PowerShell | `claude : The term 'claude' is not recognized as the name of a cmdlet` |

Windows で、Claude Code の更新直後にこのエラーが発生し始めた場合は、[バックアップから `claude.exe` を復元](#claude-exe-missing-after-an-update-on-windows)を参照してください。

それ以外の場合は、各プラットフォームの修正について[PATH を確認](#verify-your-path)を参照してください。

### PATH への追加時の `permission denied`

PATH に `~/.local/bin` を追加する `echo` コマンドが `zsh: permission denied: /Users/you/.zshrc` または `bash: /home/you/.bashrc: Permission denied` を出力する場合、ユーザーにはそのファイルへの書き込み権限がなく、何も保存されていません。ターミナルで、`~/.zshrc` の代わりに使用しているシェルのファイル名を指定して、ファイルの所有者を確認してください。

```bash theme={null}
ls -l ~/.zshrc
```

出力の 3 番目のフィールドが所有者です。

* **所有者が `root` などの別のユーザーの場合**：`sudo chown $(whoami) ~/.zshrc` で所有権を取得します。これには管理者権限が必要です。
* **所有者が自分の場合**：ファイルは読み取り専用です。`chmod u+w ~/.zshrc` で書き込み可能にしてください。

その後、[PATH を確認](#verify-your-path)にあるシェル用の 2 つの PATH コマンドを再度実行してください。

### `curl: (56) Failure writing output to destination`

`curl ... | bash` コマンドはスクリプトをダウンロードして Bash にパイプして実行します。このエラーと関連する `curl: (23) Failure writing output to destination` は、Bash が完全なスクリプトを受け取らなかったことを意味します。終了コード 56 はダウンロード自体が中断されたことを示し、終了コード 23 は curl が受け取ったものをパイプに書き込めなかったことを示します。通常は Bash が早期に終了したためです。

[ネットワーク接続を確認](#check-network-connectivity)のチェックで `downloads.claude.ai` に到達できるかテストしてください。サーバーに到達した場合、元の失敗は一時的だった可能性があります。インストールコマンドを再試行してください。[別のインストール方法を試す](https://code.claude.com/docs/ja/setup.md#install-claude-code)こともできます。

### Homebrew cask が利用できないか古い

Homebrew が `Error: Cask 'claude-code' is unavailable: No Cask with this name exists` を報告する場合、Homebrew cask インデックスのローカルコピーが cask の公開より前のものです。インデックスを更新して再試行してください。

```bash theme={null}
brew update
brew install --cask claude-code
```

Homebrew が予想より古い Claude Code バージョンをインストールする場合、同じ古いインデックスが通常の原因です。`claude-code` cask は安定チャネルを追跡し、通常は最新リリースより約 1 週間遅れています。最新バージョンを実行するには、代わりに `brew install --cask claude-code@latest` を実行してください。2 つの cask の違いについては、[リリースチャネルを設定](https://code.claude.com/docs/ja/setup.md#configure-release-channel)を参照してください。

### `Cask 'claude-code@latest' is not installed`

Homebrew には `claude-code` と `claude-code@latest` の 2 つの cask があります。インストールされていない方の cask に対して `brew upgrade --cask claude-code@latest` を実行すると、`Error: Cask 'claude-code@latest' is not installed.` と出力されます。どの cask がインストールされているかを確認するには、ターミナルで次を実行してください。

```bash theme={null}
brew list --cask | grep claude-code
```

出力された cask をアップグレードしてください。何も出力されない場合は、どちらの cask もインストールされていません。

### TLS または SSL 接続エラー

これらのようなエラーは TLS ハンドシェイクが失敗したことを意味します。

* `curl: (35) TLS connect error`
* `schannel: next InitializeSecurityContext failed`
* PowerShell の `Could not create SSL/TLS secure channel`
* PowerShell の `Could not establish trust relationship for the SSL/TLS secure channel`

`CRYPT_E_NO_REVOCATION_CHECK` または `CRYPT_E_REVOCATION_OFFLINE` の場合は、手順 4 に進んでください。

**解決策：**

1. **システム CA 証明書を更新する**：

   Ubuntu/Debian では：

   ```bash theme={null}
   sudo apt-get update && sudo apt-get install ca-certificates
   ```

   macOS では、システム curl は Keychain トラストストアを使用します。macOS 自体を更新するとルート証明書が更新されます。

2. **Windows PowerShell 5.1 では、TLS 1.2 を有効にする**：
   ```powershell theme={null}
   [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
   ```
   次に、同じウィンドウでインストーラーを実行します。
   ```powershell theme={null}
   irm https://claude.ai/install.ps1 | iex
   ```

3. **プロキシまたはファイアウォールの干渉を確認する**：TLS 検査を実行する企業プロキシは、`unable to get local issuer certificate`、`unable to verify the first certificate`、`SELF_SIGNED_CERT_IN_CHAIN` などのこれらのエラーを引き起こす可能性があります。インストールのダウンロードが企業プロキシの CA を信頼するようにしてください。

   > [tab] macOS/Linux
   >
   > インストールスクリプトの `curl` ダウンロードには `CURL_CA_BUNDLE` を、スクリプトがその後に実行する `claude install` コマンドには [`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/ja/network-config#custom-ca-certificates) を設定します。プロキシのルート CA 証明書を含む PEM ファイルがない場合は、IT チームに依頼してください。次の例では、両方をプロキシの CA ファイルに設定し、同じターミナルでスクリプトを実行します。
   >
   > ```bash theme={null}
   > export CURL_CA_BUNDLE=/path/to/corporate-ca.pem
   > export NODE_EXTRA_CA_CERTS=/path/to/corporate-ca.pem
   > curl -fsSL https://claude.ai/install.sh | bash
   > ```
   >
   > それでもこれらの証明書エラーのいずれかでインストールが失敗する場合は、公開ルート証明書とプロキシの完全な CA チェーンの両方を含むファイルを IT チームに依頼してください。その後、両方の変数をそのファイルに設定してください。

   > [tab] Windows PowerShell
   >
   > PowerShell インストーラーは .NET 経由でダウンロードされ、Windows 証明書ストアに対して TLS を検証します。プロキシの CA 証明書がまだそこにない場合は、IT チームに Windows ストアに追加するよう依頼してから、インストーラーを実行してください。
   >
   > ```powershell theme={null}
   > irm https://claude.ai/install.ps1 | iex
   > ```

   インストール後の Claude Code 自体については、`NODE_EXTRA_CA_CERTS` を設定して API リクエストが同じバンドルを信頼するようにします。

   > [tab] macOS/Linux
   >
   > ```bash theme={null}
   > export NODE_EXTRA_CA_CERTS=/path/to/corporate-ca.pem
   > ```

   > [tab] Windows PowerShell
   >
   > ```powershell theme={null}
   > $env:NODE_EXTRA_CA_CERTS = 'C:\path\to\corporate-ca.pem'
   > ```

4. **Windows では、ブロックされた失効確認を回避する**。エラー `CRYPT_E_NO_REVOCATION_CHECK (0x80092012)` と `CRYPT_E_REVOCATION_OFFLINE (0x80092013)` は curl がサーバーに到達したが、ネットワークが証明書失効確認をブロックしていることを意味します。これは企業ファイアウォールの背後では一般的です。失敗しているコマンドが `install.cmd` をダウンロードする `curl` の場合、`--ssl-revoke-best-effort` を追加してコマンドプロンプトから再実行してください。
   ```batch theme={null}
   curl --ssl-revoke-best-effort -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
   ```
   スクリプト自体のダウンロードが同じエラーに遭遇すると、自動的にベストエフォート失効確認で再試行されるため、フラグは自分で実行するコマンドにのみ必要です。ベストエフォート確認は到達不可能な失効サーバーを許容しますが、既知の失効証明書は拒否します。ブラウザが失効を処理する方法と一致します。curl の失効確認を完全に回避することもできます。PowerShell から PowerShell インストーラーを実行してください。これは .NET 経由でダウンロードされ、失効サーバーが到達不可能な場合は失敗しません。
   ```powershell theme={null}
   irm https://claude.ai/install.ps1 | iex
   ```
   `winget install Anthropic.ClaudeCode` でインストールすることもできます。これは curl を完全に回避します。

### `Failed to fetch version from downloads.claude.ai`

メッセージの末尾に理由が示されます。`unable to verify the first certificate` などの証明書エラーの場合は、[TLS または SSL 接続エラー](#tls-or-ssl-connection-errors)を参照してください。その他の理由の場合は、[ネットワーク接続を確認](#check-network-connectivity)を参照してください。

### `Failed to get latest version`、`Failed to get manifest`、または `Failed to download binary`

これらのメッセージは、Windows のインストールスクリプトが `downloads.claude.ai` からバージョン番号、マニフェスト、またはバイナリを取得している途中で停止したことを意味します。具体的なエラーは、PowerShell ではメッセージの最初のコロンの後に、CMD ではメッセージの上に出力された `curl` の行にあります。

原因がロックされたファイル、TLS エラー、またはネットワークである場合はそれを修正してから、インストールコマンドを再度実行してください。

* **`The process cannot access the file`**：[Claude Code の downloads フォルダーをクリアする](#the-process-cannot-access-the-file-during-windows-install)
* **`SSL/TLS secure channel` や `schannel` などの TLS または証明書エラー**：[TLS または SSL 接続エラー](#tls-or-ssl-connection-errors)の手順に従う
* **`Failed to get latest version` を伴うその他のエラー**：[ネットワーク接続を確認](#check-network-connectivity)のチェックを実行し、見つかった問題を修正する
* **`Failed to get manifest` または `Failed to download binary` を伴うその他のエラー**：インストールコマンドを再度実行する

同じ具体的なエラーが再び発生する場合は、[問題を報告](#still-stuck)してください。

### The connection dropped while downloading the update

`claude install` または `claude update` が Claude Code バイナリを取得している間にダウンロードサーバーへの接続が切断され、再試行でも回復しませんでした。Claude Code は、接続が切断された場合、転送が停止した場合、またはダウンロードしたファイルがチェックサム検証に失敗した場合に、合計 3 回までダウンロードを再試行します。404 などの完了した HTTP エラーは、サーバーがすでに応答しているため再試行されません。v2.1.202 より前では、接続が 1 回切断されただけで、再試行せずに `aborted` という簡素なエラーでダウンロードがただちに失敗していました。

```text theme={null}
The connection dropped while downloading the update (attempt 3/3: aborted). Check your network — proxies sometimes cut off large downloads.
```

括弧内のテキストは、どの試行が失敗したかと、その根本的なネットワークエラーを示します。`claude update` は、このメッセージの前に `Failed to install native update` を出力します。

接続が維持されていても 10 分以内に完了しないダウンロードは、代わりに `Download timed out: exceeded the total deadline` で失敗します。期限内に完了できないほど遅い接続では、すぐに再試行しても完了しないため、Claude Code はタイムアウトしたダウンロードを再試行しません。以下の手順は両方のメッセージに当てはまります。

プロキシやゲートウェイは長い転送を完了前に切断することがあり、Claude Code バイナリはサイズの大きいダウンロードです。

**対処方法：**

* `claude update` を再度実行してください。ネットワークにほかに問題がなければ、通常は次の実行でダウンロードが成功します。タイムアウトのメッセージの場合は、より高速な、または帯域制限の少ないネットワークから再度実行してください。
* ネットワークでプロキシが必要な場合は、インストーラーまたは `claude update` を実行する前に `HTTPS_PROXY` を設定してください。[ネットワーク接続を確認](#check-network-connectivity)を参照してください。
* 企業プロキシが転送を切断し続ける場合は、`downloads.claude.ai` からの完全なダウンロードを許可するようネットワークチームに依頼してください。[ネットワークアクセス要件](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)を参照してください。
* シェルから `claude doctor` を実行してインストールの診断を確認する

### Release verification failed for Claude Code

`claude update` または `claude install` からのこのメッセージは、インストールしようとしていたリリースが正規のものであることを Claude Code が確認できなかったため、何もインストールしなかったことを意味します。すでにインストールされているバージョンは引き続き動作します。

```text theme={null}
Release verification failed for Claude Code <version> (<reason>). The update was not installed.
```

メッセージの括弧内の値に対応する手順を実行してください。

* **`sidecar_fetch_` で始まる値**：シェルから同じコマンドを再度実行してください。`claude update` は `to version <new version>` で終わる行を出力すれば成功しており、`claude install` は `Claude Code successfully installed!` を出力すれば成功しています。
* **その他の値**：後で同じコマンドを再度試してください

どの値の場合も、メッセージが繰り返し表示される場合は、完全なメッセージを添えて[問題を報告](#still-stuck)してください。

### セッションフッターの `Auto-update failed · Run claude doctor`

この赤い行は、Claude Code がバックグラウンドで自身の更新を試みたものの、更新がインストールされなかったことを意味します。何もしなくても作業を続けられます。

この行は `claude doctor` を案内しますが、その `Last update attempt: failed (install_failed)` 行には日付が示されるだけで原因は示されません。更新を完了するか失敗の理由を確認するには、代わりにシェルで `claude update` を実行してください。そのインストールも失敗する場合は、`claude update` が出力するエラーを[エラーを見つける](#find-your-error)で探してください。

### Windows での間違ったインストールコマンド

`'irm' is not recognized`、`The token '&&' is not a valid statement separator`、`A parameter cannot be found that matches parameter name 'fsSL'`、または `'bash' is not recognized as the name of a cmdlet` が表示される場合、別のシェルまたはオペレーティングシステムのインストールコマンドをコピーしました。コマンドが何もインストールせずにスクリプトのテキストを出力する場合、その一部のみを実行しました。

* **`irm` が認識されない**：CMD にいます。PowerShell ではありません。2 つのオプションがあります。

  スタートメニューで「PowerShell」を検索して PowerShell を開き、元のインストールコマンドを実行します。

  ```powershell theme={null}
  irm https://claude.ai/install.ps1 | iex
  ```

  または CMD にとどまり、代わりに CMD インストーラーを使用します。

  ```batch theme={null}
  curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
  ```

* **`&&` が有効なステートメント区切り文字ではない**：PowerShell にいますが、CMD インストーラーコマンドを実行しました。PowerShell インストーラーを使用してください。
  ```powershell theme={null}
  irm https://claude.ai/install.ps1 | iex
  ```

* **`A parameter cannot be found that matches parameter name 'fsSL'`**：macOS/Linux の `curl -fsSL ... | bash` インストーラーを Windows PowerShell で実行しました。ここで `curl` は `Invoke-WebRequest` のエイリアスであり、`-fsSL` フラグを拒否します。代わりに PowerShell インストーラーを使用してください。
  ```powershell theme={null}
  irm https://claude.ai/install.ps1 | iex
  ```

* **`bash` が認識されない**：macOS/Linux インストーラーを Windows で実行しました。代わりに PowerShell インストーラーを使用してください。
  ```powershell theme={null}
  irm https://claude.ai/install.ps1 | iex
  ```

* **コマンドがインストールせずにスクリプトテキストを出力する**：ダウンロード部分を実行部分なしで実行しました。`irm https://claude.ai/install.ps1` 単独でダウンロードされたスクリプトをターミナルに出力します。`iex` にパイプして実行してください。

  ```powershell theme={null}
  irm https://claude.ai/install.ps1 | iex
  ```

  CMD では、`-o` なしの `curl -fsSL https://claude.ai/install.cmd` はバッチスクリプトを保存する代わりに出力します。完全なコマンドを実行してください。

  ```batch theme={null}
  curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
  ```

どのインストーラーを使用するにしても、それが機能したことを確認してください。新しいターミナルを開いて `claude --version` を実行します。これは `2.1.211 (Claude Code)` などのバージョン番号を出力します。

### `running scripts is disabled on this system`

Windows で npm 経由で Claude Code をインストールまたは実行すると、`SecurityError` で失敗する場合があります。

```text theme={null}
npm : File C:\Program Files\nodejs\npm.ps1 cannot be loaded because running scripts is disabled on this system. For more information, see about_Execution_Policies at https:/go.microsoft.com/fwlink/?LinkID=135170.
...
    + CategoryInfo          : SecurityError: (:) [], PSSecurityException
```

npm インストール後に `claude` を実行すると、同じエラーが `claude.ps1` に名前を付けます。PowerShell の実行ポリシーは npm がそのコマンド用に作成する `.ps1` ランチャースクリプトをブロックしています。ポリシーはスクリプトファイルに適用されるため、ダウンロードされたテキストを直接実行する PowerShell インストーラー `irm https://claude.ai/install.ps1 | iex` には影響しません。

**解決策：**

1. **ユーザーのローカルで作成されたスクリプトを許可**してから再試行してください。
   ```powershell theme={null}
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
2. **`.cmd` ランチャーを呼び出す**：`npm.cmd` と `claude.cmd` は同じ仕事をし、ポリシーはそれらをカバーしません。
3. **npm の代わりに [PowerShell インストーラー](https://code.claude.com/docs/ja/setup.md#install-claude-code)を使用する**。これは `.ps1` スクリプトではなくバイナリをインストールします。

### Windows インストール中の `The process cannot access the file`

PowerShell インストーラーが `Failed to download binary: The process cannot access the file ... because it is being used by another process` で失敗する場合、インストーラーは `%USERPROFILE%\.claude\downloads` に書き込めませんでした。これは通常、前のインストール試行がまだ実行中であるか、アンチウイルスソフトウェアがそのフォルダー内の部分的にダウンロードされたバイナリをスキャンしていることを意味します。

インストーラーを実行している他の PowerShell ウィンドウを閉じ、アンチウイルススキャンがファイルを解放するまで待機してください。次に downloads フォルダーを削除してインストーラーを再度実行してください。

```powershell theme={null}
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\downloads"
irm https://claude.ai/install.ps1 | iex
```

### Windows での更新後に `claude.exe` が見つからない

ターミナルが Windows で Claude Code が更新された直後に `'claude' is not recognized` を報告する場合、`%USERPROFILE%\.local\bin` に `claude.exe` が含まれているかどうかを確認してください。そのディレクトリが PATH にまったくない場合は、代わりに [PATH を確認](#verify-your-path)を参照してください。Windows で更新するために、Claude Code は既存の `claude.exe` をバックアップに名前変更し、新しいバージョンをその場所に移動します。新しいバージョンをその場所に移動できず、Claude Code がバックアップを名前変更できない場合、ディレクトリはバックアップを保持しますが `claude.exe` はありません。

バックアップは、`claude.exe.old.` で始まり、その後に数値タイムスタンプが続く名前を持つ同じディレクトリ内のファイルです。PowerShell で以下を実行して、最新のバックアップを `claude.exe` に名前変更してください。

```powershell theme={null}
Get-ChildItem "$env:USERPROFILE\.local\bin\claude.exe.old.*" | Sort-Object Name | Select-Object -Last 1 | Rename-Item -NewName claude.exe
```

次に `claude --version` を実行して修正を確認してください。復元された `claude.exe` はバージョン番号を出力します。

`claude.exe.old.*` ファイルがない場合、または名前変更後も `claude` が失敗する場合は、代わりに再インストールしてください。

```powershell theme={null}
irm https://claude.ai/install.ps1 | iex
```

v2.1.281 より前では、Claude Code は `claude.exe` がまだ見つからない間にバックアップを削除する可能性がありました。

### 低メモリ Linux サーバーでインストールが強制終了される

インストール中の `Killed` メッセージは通常、Linux メモリ不足（OOM）キラーがシステムのメモリが不足したため `claude install` ステップを終了したことを意味します。これは小規模な VPS とクラウドインスタンスで一般的です。インストールスクリプトは原因を報告し、終了コード 137 で終了します。この例では、行番号とプロセス ID はリリースと実行によって異なります。

```text theme={null}
Setting up Claude Code...
bash: line 183: 34803 Killed    "$binary_path" install ${TARGET:+"$TARGET"}
Installation was killed before it could finish (exit code 137). This usually means the system ran out of memory.
Claude Code needs roughly 512MB of free memory to install. Free up memory, then run this script again.
```

インストールには約 512 MB の空きメモリが必要であり、Claude Code を実行するにはさらに多くが必要です。[システム要件](https://code.claude.com/docs/ja/setup.md#system-requirements)を参照してください。

**解決策：**

1. **スワップスペースを追加する**（サーバーの RAM が限定されている場合）。スワップはディスク領域をオーバーフローメモリとして使用し、物理 RAM が少ない場合でもインストールを完了できます。

   2 GB スワップファイルを作成して有効にします。

   ```bash theme={null}
   sudo fallocate -l 2G /swapfile
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile
   sudo swapon /swapfile
   ```

   次にインストールを再試行してください。

   ```bash theme={null}
   curl -fsSL https://claude.ai/install.sh | bash
   ```

2. **他のプロセスを閉じて**インストール前にメモリを解放します。

3. **可能であれば、より大きなインスタンスを使用する**。Claude Code には最低 4 GB の RAM が必要です。

### Installation was killed before it could finish

インストールスクリプトは、`claude install` ステップがシグナルによって終了された場合にそれを報告します。Linux では、終了コード 137 はプロセスが SIGKILL を受け取ったことを意味し、メモリの少ないホストでは通常、カーネルのメモリ不足（OOM）キラーによるものです。スクリプトは次の説明を出力し、終了コード 137 で終了します。

```text theme={null}
Installation was killed before it could finish (exit code 137). This usually means the system ran out of memory.
Claude Code needs roughly 512MB of free memory to install. Free up memory, then run this script again.
```

その他の致命的なシグナルの場合、および macOS での終了コード 137 の場合、スクリプトは実際の終了コードを含む `Installation was killed before it could finish (exit code <N>)` を出力し、メモリ不足の説明は省略します。このメッセージは macOS と Linux が使用するインストールスクリプトから出力され、WSL 内でのインストールも対象になります。ネイティブ Windows のインストールスクリプトがこのメッセージを出力することはありません。v2.1.200 より前では、スクリプトはシェルの簡素な `Killed` 行だけを出力して終了していました。

**対処方法：**

* 他のプロセスを停止してメモリを解放してから、インストーラーを再実行する
* スワップ領域を追加するか、より大きなインスタンスに移行する。スワップファイルのコマンドについては、[低メモリ Linux サーバーでインストールが強制終了される](#install-killed-on-low-memory-linux-servers)を参照してください。

### Docker でのインストールハング

**解決策：**

1. **インストーラーを実行する前に作業ディレクトリを設定する**：
   ```dockerfile theme={null}
   WORKDIR /tmp
   RUN curl -fsSL https://claude.ai/install.sh | bash
   ```

2. **Docker Desktop を使用している場合、Docker にさらにメモリを与える**。ビルドコンテナーは Docker Desktop 仮想マシンに割り当てられたメモリを共有するため、Docker Desktop で **Settings > Resources** を開き、メモリ制限を上げて、ビルドを再実行してください。

### インストール中の `Raw mode is not supported`

組織の [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)に [セキュリティ承認](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)が必要な変更が含まれている場合、v2.1.246 より前の Claude Code バージョンは `claude install` 中に承認ダイアログを表示しようとします。ダイアログは stdin のターミナルが必要です。インストーラーが `curl -fsSL https://claude.ai/install.sh | bash` のようにパイプから `claude install` を実行する場合、stdin はターミナルではなくパイプであるため、インストールは `Raw mode is not supported` を含むエラーで失敗します。

Claude Code v2.1.246 以降は、`claude install` または `claude update` 中にダイアログを表示しません。コマンドは最後に承認した設定で実行され、Claude Code は次の対話型セッションでダイアログを表示します。組織のスタートアップ設定が [設定フェッチを待つ](https://code.claude.com/docs/ja/server-managed-settings.md#enforce-fail-closed-startup)場合（`forceRemoteSettingsRefresh` を設定する場合など）、ダイアログはこれらのコマンド中に表示され、パイプから実行されたインストールは失敗します。

他のすべての設定では、インストーラーを再実行するとこのエラーを回避できます。スクリプトは古いバージョンのインストールを要求した場合でも、最新リリースの `install` コマンドを実行するためです。プラットフォームのコマンドを再実行してください。

> [tab] macOS/Linux
>
> ```bash theme={null}
> curl -fsSL https://claude.ai/install.sh | bash
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> irm https://claude.ai/install.ps1 | iex
> ```

`claude --version` は再実行がインストールしたバージョンを出力します。

### `claude update` または `claude doctor` がハングする

`claude update` と `claude doctor` は古い `claude` エイリアスを探してシェル設定ファイル `~/.zshrc`、`~/.bashrc`、`~/.config/fish/config.fish` をスキャンします。macOS では、さらに `~/.bash_profile`、`~/.bash_login`、`~/.profile` のうち最初に存在するものもスキャンします。`ZDOTDIR` を設定する場合、Zsh ファイルは代わりに `$ZDOTDIR/.zshrc` です。これらのパスの 1 つがディレクトリの場合、Claude Code はそれをスキップし、両方のコマンドが正常に完了します。v2.1.214 より前では、これらのパスの 1 つにあるディレクトリは両方のコマンドをハングさせ、`/status` のシステム診断セクションを空白のままにしました。`claude doctor` はハングして出力がありません。`claude update` は `Checking for updates` を出力した直後にハングしました。

影響を受けたバージョンでハングが発生した場合は、ディレクトリを見つけてください。このコマンドの出力では、`d` で始まる行がそのパスをディレクトリとしてマークします。`No such file or directory` 行は、そのパスに何も存在せず、原因ではないことを意味します。

```bash theme={null}
ls -ld ~/.zshrc ~/.bashrc ~/.bash_profile ~/.bash_login ~/.profile ~/.config/fish/config.fish
```

ディレクトリを移動するか、v2.1.214 以降に更新してください。影響を受けたバージョンでは `claude update` がハングするため、代わりに [インストールスクリプト](https://code.claude.com/docs/ja/setup.md#install-claude-code)を再実行して更新してください。

### Claude Desktop が Windows で `claude` コマンドを上書きする

古いバージョンの Claude Desktop をインストールした場合、`WindowsApps` ディレクトリに `Claude.exe` を登録して、Claude Code CLI より PATH の優先度を高くする可能性があります。`claude` を実行すると、CLI ではなくデスクトップアプリが開きます。

Claude Desktop を最新バージョンに更新して、この問題を修正してください。

### Claude Code on Windows requires either Git for Windows (for bash) or PowerShell

Git for Windows はオプションです。Claude Code は Git Bash がない場合、[PowerShell ツール](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool)を使用するため、このエラーはどちらのシェルも見つからなかったことを意味します。

**PowerShell が PATH にない場合**、デフォルトの場所は `C:\Windows\System32\WindowsPowerShell\v1.0\` です。そのディレクトリを `PATH` に追加するか、`pwsh` を提供する [PowerShell 7](https://aka.ms/powershell) をインストールしてください。

**代わりに Git for Windows をインストールするには**、[git-scm.com/downloads/win](https://git-scm.com/downloads/win) からダウンロードしてください。セットアップ中に「Add to PATH」を選択してください。インストール後にターミナルを再起動してください。インストールすると Bash ツールが有効になり、Bash ベースのスクリプトとツーリングを操作するときに便利です。

**Git が既にインストールされている**が Claude Code が見つけられない場合は、その場所を Claude Code がチェックする場所と比較してください。`CLAUDE_CODE_GIT_BASH_PATH` が設定されていない場合、Claude Code は次の順序で `bash.exe` を探します。

1. デフォルトのインストール場所 `C:\Program Files\Git` と `C:\Program Files (x86)\Git`。
2. `PATH` 上の `git`。その Git インストールから `bin\bash.exe` を使用します。

ステップ 2 では、Claude Code は Claude Code を起動したフォルダーに存在する `git`、またはその配下で `node_modules` や `.venv`、`env` などの仮想環境フォルダーを含むパスにある `git` をスキップします。例えば、`C:\dev\env\myproject` から起動した場合の `C:\dev\env\myproject\Git` です。これにより、Claude Code がプロジェクトがそこに配置した実行可能ファイルを実行することを防ぎます。Git がそのような場所にある場合は、`CLAUDE_CODE_GIT_BASH_PATH` でそのパスを指定してください。

**Claude Code に特定の Git インストールを指定する**には、PowerShell で `where.exe git` を実行してそれを見つけ、そのインストールから `bin\bash.exe` パスを [settings.json ファイル](https://code.claude.com/docs/ja/settings.md)の `CLAUDE_CODE_GIT_BASH_PATH` として設定してください。

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

**`CLAUDE_CODE_GIT_BASH_PATH` が正しいパスに設定されており、ファイルが存在する**が Claude Code がそれを使用しない場合は、ファイルの名前を最初に確認してください。Claude Code は `bash.exe`、`sh.exe`、`bash`、または `sh` という名前のファイルのみを受け入れます。Git for Windows の `git-bash.exe` ランチャーなど、他の名前では、変数を無視して未設定の場合と同様に Git Bash を自動検出し、`--debug` で表示される警告をログに記録します。存在しないパスも同じフォールバックと警告の対象になります。v2.1.219 より前では、Claude Code は名前をチェックせずに既存のファイルをシェルとして使用し、パスが存在しない場合は `Claude Code was unable to find CLAUDE_CODE_GIT_BASH_PATH path` で起動時に終了しました。

ファイルの名前が正しい場合、AppLocker、グループポリシーソフトウェア制限ポリシー、EDR エージェントなどのエンドポイントセキュリティソフトウェアが干渉している可能性があります。IT チームに、エンドポイント保護ポリシーで `claude.exe` と、`cmd.exe` や `bash.exe` を含むそれが生成するプロセスを許可リストに登録するよう依頼してください。

### Claude Code は 32 ビット Windows をサポートしていません

Windows には、スタートメニューに 2 つの PowerShell エントリがあります。`Windows PowerShell` と `Windows PowerShell (x86)`。x86 エントリは 32 ビットプロセスとして実行され、64 ビットマシンでもこのエラーをトリガーします。どちらの場合かを確認するには、エラーを生成した同じウィンドウで以下を実行してください。

```powershell theme={null}
[Environment]::Is64BitOperatingSystem
```

これが `True` を出力する場合、オペレーティングシステムは問題ありません。ウィンドウを閉じ、x86 サフィックスなしで `Windows PowerShell` を開き、インストールコマンドを再度実行してください。

これが `False` を出力する場合、32 ビット版の Windows にいます。Claude Code には 64 ビットオペレーティングシステムが必要です。[システム要件](https://code.claude.com/docs/ja/setup.md#system-requirements)を参照してください。

### Linux musl または glibc バイナリの不一致

インストール後に `ld-linux-x86-64.so.2` や `ld-linux-aarch64.so.1` などの共有ライブラリが見つからないというエラーが表示される場合、インストーラーはシステムの間違ったバイナリバリアントをダウンロードした可能性があります。

```text theme={null}
Error loading shared library ld-linux-x86-64.so.2: No such file or directory
```

**解決策：**

1. **システムが使用する libc を確認する**：
   ```bash theme={null}
   ldd --version 2>&1 | head -1
   ```
   `GNU libc` または `GLIBC` に言及する出力は glibc を意味します。`musl` に言及する出力は musl を意味します。

2. **glibc にいるが musl バイナリを取得した場合**、インストールを削除して再インストールしてください。`https://downloads.claude.ai/claude-code-releases/{VERSION}/manifest.json` のマニフェストを使用して正しいバイナリを手動でダウンロードすることもできます。`ldd --version` と `ls /lib/libc.musl*` の出力を含む [GitHub issue](https://github.com/anthropics/claude-code/issues) をファイルしてください。

3. **musl にいるが glibc バイナリを取得した場合**、[インストールを削除](https://code.claude.com/docs/ja/setup.md#uninstall-claude-code)してください。Alpine Linux では、まず [Alpine Linux セットアップ](https://code.claude.com/docs/ja/setup.md#alpine-linux-and-musl-based-distributions)に記載されているパッケージをインストールしてください。その後、[インストールコマンド](https://code.claude.com/docs/ja/setup.md#install-claude-code)を実行すると、musl バイナリがインストールされます。

### `Illegal instruction`

`claude` またはインストーラーを実行すると `Illegal instruction` が出力される場合、ネイティブバイナリはプロセッサーがサポートしていない CPU 命令を使用しています。2 つの異なる原因があります。

**アーキテクチャの不一致。** インストーラーは間違ったバイナリをダウンロードしました。例えば ARM サーバーで x86。macOS または Linux で `uname -m` を使用して確認するか、PowerShell で `$env:PROCESSOR_ARCHITECTURE` を使用してください。結果が受け取ったバイナリと一致しない場合は、出力を含む [GitHub issue](https://github.com/anthropics/claude-code/issues) をファイルしてください。

**AVX 命令セットが見つかりません。** アーキテクチャが正しいが、それでも `Illegal instruction` が表示される場合、CPU はおそらく AVX またはバイナリが必要とする別の命令がありません。これは約 2013 年以前の Intel および AMD プロセッサー、およびハイパーバイザーが AVX をゲストに渡さない仮想マシンに影響します。

VPS または VM では、`grep -m1 -ow avx /proc/cpuinfo` を実行してください。空の結果は AVX がゲストで利用できないことを意味します。

ネイティブバイナリの回避策はありません。ステータスについては [issue #50384](https://github.com/anthropics/claude-code/issues/50384) を追跡し、Linux で `grep -m1 "model name" /proc/cpuinfo` または macOS で `sysctl -n machdep.cpu.brand_string` から CPU モデルを報告する際に含めてください。

代替インストール方法は同じネイティブバイナリをダウンロードし、どちらの原因も解決しません。

### macOS での `dyld: cannot load`

インストール中に `dyld: Symbol not found`、`dyld: cannot load`、または `Abort trap: 6` が表示される場合、バイナリは macOS バージョンまたはハードウェアと互換性がありません。

`libicucore` を参照する `Symbol not found` エラーは、macOS バージョンがバイナリがサポートするより古いことを意味します。

```text theme={null}
dyld: Symbol not found: _ubrk_clone
  Referenced from: claude-darwin-x64 (which was built for Mac OS X 13.0)
  Expected in: /usr/lib/libicucore.A.dylib
```

ローダーは代わりにバイナリのロードコマンドを拒否する可能性があります。これは macOS バージョンが古すぎることも意味します。

```text theme={null}
dyld: cannot load 'claude-2.1.42-darwin-x64' (load command 0x80000034 is unknown)
Abort trap: 6
```

**解決策：**

1. **macOS バージョンを確認する**：Claude Code には macOS 13.0 以降が必要です。Apple メニューを開き、「この Mac について」を選択してバージョンを確認してください。

2. **macOS を更新する**（古いバージョンにいる場合）。バイナリは古い macOS バージョンがサポートしていないロードコマンドとシステムライブラリを使用しています。Homebrew などの代替インストール方法は同じバイナリをダウンロードし、このエラーを解決しません。

### 実行中のセッションで `Bus error` が発生する

実行中のセッションが終了し、シェルに `Bus error` と出力される場合、原因の 1 つとして、Claude Code がディスク上の自身の実行可能ファイルを読み取れなくなったことが考えられます。たとえば、セッションの実行中にファイルが切り詰められた場合や、ネットワークストレージ上で削除された場合です。

シェルのメッセージの前に、Claude Code のランタイムが `panic(main thread): Bus error at address` と `oh no: Bun has crashed. This indicates a bug in Bun, not your code.` を含むクラッシュレポートを出力することがあります。実行可能ファイルが読み取れなくなった場合、クラッシュの原因は Bun のバグではなく、読み取れないファイルです。ランタイムがレポートを出力するコードも読み取れなかった場合は、レポート自体が出力されないこともあります。

続行するには新しいセッションを開始してください。Claude Code がネットワークストレージにインストールされている場合は、[ネットワークストレージへのインストール](https://code.claude.com/docs/ja/setup.md#install-on-network-storage)の手順に従い、実行中のセッションがまだ必要とするバイナリがアップグレードによって削除されないようにしてください。

### WSL1 での `Exec format error`

WSL で `claude` を実行すると `cannot execute binary file: Exec format error` が出力される場合、WSL1 にいて、[issue #38788](https://github.com/anthropics/claude-code/issues/38788) で追跡されている既知のネイティブバイナリ回帰に遭遇しています。バイナリのプログラムヘッダーが WSL1 のローダーが処理できない方法で変更されました。

最もクリーンな修正は、PowerShell からディストリビューションを WSL2 に変換することです。

```powershell theme={null}
wsl --set-version <DistroName> 2
```

WSL1 にとどまる必要がある場合は、動的リンカーを通じてバイナリを呼び出してください。ホームディレクトリが異なる場合はパスを置き換えて、WSL 内の `~/.bashrc` にこの関数を追加してください。

```bash theme={null}
claude() {
  /lib64/ld-linux-x86-64.so.2 "$(readlink -f "$HOME/.local/bin/claude")" "$@"
}
```

次に `source ~/.bashrc` を実行して `claude` を再試行してください。

### WSL での npm インストールエラー

これらの問題は、WSL 内で `npm install -g` を使用して Claude Code をインストールした場合に適用されます。[ネイティブインストーラー](https://code.claude.com/docs/ja/setup.md)を使用した場合は、このセクションをスキップしてください。npm 12 の場合は、[npm 12 のインストールを修正する](#fix-an-npm-12-install)の説明に従ってインストールしてください。

**OS またはプラットフォーム検出の問題。** npm がインストール中にプラットフォームの不一致を報告する場合は、最初に `npm config set os linux` を実行してから、`npm install -g @anthropic-ai/claude-code@latest --force` でインストールしてください。`sudo` を使用しないでください。

**`claude` を実行するときの `exec: node: not found`。** WSL 環境は Node.js の Windows インストールを使用している可能性があります。`which npm` と `which node` で確認してください。`/mnt/c/` で始まるパスは Windows バイナリであり、Linux パスは `/usr/` で始まります。これを修正するには、Linux ディストリビューションのパッケージマネージャーまたは [`nvm`](https://github.com/nvm-sh/nvm) 経由で Node をインストールしてください。

**nvm バージョンの競合。** WSL と Windows の両方に nvm がインストールされている場合、WSL で Node バージョンを切り替えると、WSL がデフォルトで Windows PATH をインポートし、Windows nvm が優先されるため、破損する可能性があります。最も一般的な原因は、nvm がシェルに読み込まれていないことです。nvm ローダーを `~/.bashrc` または `~/.zshrc` に追加してください。

```bash theme={null}
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```

または現在のセッションに読み込んでください。

```bash theme={null}
source ~/.nvm/nvm.sh
```

nvm が読み込まれているが Windows パスがまだ優先される場合は、Linux Node パスを明示的に先頭に追加してください。

```bash theme={null}
export PATH="$HOME/.nvm/versions/node/$(node -v)/bin:$PATH"
```

> [!WARNING]
>
> `appendWindowsPath = false` 経由で Windows PATH インポートを無効にすることは避けてください。これは WSL から Windows 実行可能ファイルを呼び出す機能を破壊します。同様に、Windows 開発に使用する場合は Windows から Node.js をアンインストールすることを避けてください。

### インストール中の権限エラー

ネイティブインストーラーが権限エラーで失敗する場合、ターゲットディレクトリが書き込み可能でない可能性があります。[ディレクトリ権限を確認](#check-directory-permissions)を参照してください。

以前に npm でインストールしており、npm 固有の権限エラーに遭遇している場合は、ネイティブインストーラーに切り替えてください。

```bash theme={null}
curl -fsSL https://claude.ai/install.sh | bash
```

### npm インストール後にネイティブバイナリが見つからない

`@anthropic-ai/claude-code` npm パッケージは、`@anthropic-ai/claude-code-darwin-arm64` などのプラットフォーム固有のオプション依存関係としてネイティブバイナリをダウンロードします。`@anthropic-ai/claude-code` パッケージの postinstall ステップが実行され、プレースホルダーをそのバイナリに置き換えるまで、`claude` はプレースホルダースクリプトです。ダウンロードまたは postinstall ステップのいずれかがスキップされた場合、プレースホルダーはその場所に残り、macOS と Linux で `claude` を実行すると次のように出力されます。

```text theme={null}
Error: claude native binary not installed.

Claude Code's install script didn't run, or the binary wasn't downloaded.
npm 12 and later skip install scripts by default. If your organization
restricts install scripts, ask before you run these commands.

For a global npm install, close Claude Code and reinstall the latest version:
  npm i -g @anthropic-ai/claude-code --allow-scripts=@anthropic-ai/claude-code

With ignore-scripts on, run the script yourself:
  node "$(npm root -g)/@anthropic-ai/claude-code/install.cjs"

For a local install, run this in the folder you installed to:
  node node_modules/@anthropic-ai/claude-code/install.cjs

To fix future updates too, or for pnpm and --omit=optional, see:
  https://code.claude.com/docs/en/troubleshoot-install#native-binary-not-found-after-npm-install
```

Windows では、`bin/claude.exe` はその同じシェルスクリプトプレースホルダーであり、実際の実行可能ファイルではないため、PowerShell と CMD はこのメッセージを出力する代わりにファイルを実行できないと報告します。

次の原因を確認してください。

* **npm 12 はデフォルトで postinstall ステップをスキップする。** npm 12 で Claude Code をインストールまたは更新すると、npm はこのステップを実行しないままインストールを完了します。[npm 12 のインストールを修正する](#fix-an-npm-12-install)を参照してください。
* **オプション依存関係が無効になっている。** npm インストールコマンドから `--omit=optional` を削除し、pnpm から `--no-optional` を削除し、yarn から `--ignore-optional` を削除し、`.npmrc` が `optional=false` を設定していないことを確認してください。次に再インストールしてください。ネイティブバイナリはオプション依存関係としてのみ配信されるため、スキップされた場合は JavaScript フォールバックがなく、`install.cjs` を再度実行してもダウンロードされなかったバイナリを配置できません。
* **インストールスクリプトが無効になっている。** `--ignore-scripts` と一部の pnpm 設定は postinstall ステップをスキップしますが、プラットフォームパッケージはダウンロードします。`node node_modules/@anthropic-ai/claude-code/install.cjs` を実行するか（グローバルインストールの場合はパスを調整してください）、フラグなしで再インストールしてください。

  postinstall が環境でまったく実行できない場合、`node node_modules/@anthropic-ai/claude-code/cli-wrapper.cjs` はダウンロードされたパッケージを見つけて起動します。ただし、起動のたびに追加の Node プロセスが必要になります。ラッパーが代わりに `Could not find native binary package` を出力する場合、プラットフォームパッケージはダウンロードされなかったため、最初に上記のオプション依存関係の原因を修正してください。
* **サポートされていないプラットフォーム。** プリビルトバイナリは `darwin-arm64`、`darwin-x64`、`linux-x64`、`linux-arm64`、`linux-x64-musl`、`linux-arm64-musl`、`win32-x64`、`win32-arm64` に対して公開されています。Claude Code は他のプラットフォーム用のバイナリを出荷しません。[システム要件](https://code.claude.com/docs/ja/setup.md#system-requirements)を参照してください。FreeBSD では、インストーラーはプラットフォームをサポートされていないと報告します。v2.1.205 より前では、FreeBSD を Linux として扱い、実行できないバイナリをダウンロードしました。
* **企業 npm ミラーがプラットフォームパッケージを欠落している。** レジストリがメタパッケージに加えて 8 つすべての `@anthropic-ai/claude-code-*` プラットフォームパッケージをミラーしていることを確認してください。

#### npm 12 のインストールを修正する

npm でのインストールまたは更新後に `claude` が `Error: claude native binary not installed.` を出力する場合、または Windows でシェルがそれを実行できない場合は、`npm --version` を実行してください。バージョンが `12` で始まる場合、npm の設定で許可していない限り、npm はバイナリを配置する Claude Code の postinstall ステップをスキップしています。その他のバージョンの場合は、[その他の原因](#native-binary-not-found-after-npm-install)を確認してください。

npm 12 のインストールを修正するには、ネイティブインストーラーに切り替えるか、このステップを許可します。

* **ネイティブインストーラーに切り替える**：[ネイティブインストーラーでインストール](https://code.claude.com/docs/ja/setup.md#install-claude-code)してから、[npm パッケージをアンインストール](https://code.claude.com/docs/ja/setup.md#uninstall-with-npm)します。以降の更新では npm を使用しないため、このエラーは再発しません。
* **npm を使い続ける**：グローバル npm インストールの場合は、ユーザーの npm 設定の `allow-scripts` に Claude Code を追加します。これにより npm は、以降のすべてのインストールと更新、および `package.json` で `allowScripts` を設定していないプロジェクトインストールで、Claude Code のインストールスクリプトを実行します。

  `~/.claude/local` へのローカルインストールには、ネイティブインストーラーを使用してください。`package.json` のスクリプトが `npm install` を呼び出し、それを pnpm 9、pnpm 10、Yarn 1、またはこの設定をスクリプトに渡すその他のツールで実行する場合も、ネイティブインストーラーを使用してください。npm 12.1 以降では、この設定が保存されると、これらのインストールが `EALLOWSCRIPTS` で失敗することがあります。

  1. `npm --version` が 12.0.x を出力した場合は、`npm install -g npm@latest` などで npm を 12.1 以降に更新してください。12.0.x では、この設定が保存されると、`npx` ツールや `npm run` スクリプトが開始するプロジェクトインストールが `EALLOWSCRIPTS` で失敗することがあります。

  2. 次のコマンドは値全体を置き換えるため、`npm config get allow-scripts` を実行し、一覧表示されたパッケージを控えておいてください。`"allow-scripts=@anthropic-ai/claude-code,<package>"` のように、それらのパッケージを引用符内に含めて設定を保存します。

     ```bash theme={null}
     npm config set "allow-scripts=@anthropic-ai/claude-code" --location=user
     ```

  3. 再インストールします。

     ```bash theme={null}
     npm install -g @anthropic-ai/claude-code@latest
     ```

     このコマンドまたは手順 1 が `EACCES` で失敗する場合は、`sudo` を付けて再実行するのではなく、ネイティブインストーラーに切り替えてください。Claude Code は自身を更新する際に `sudo` なしで npm を実行するため、自動更新も同じように失敗します。

  4. `claude --version` がバージョン番号を出力しない場合は、[その他の原因](#native-binary-not-found-after-npm-install)を確認してください。

  元に戻すには、`@anthropic-ai/claude-code` を除いたリストを再設定するか、`npm config delete allow-scripts --location=user` でリスト全体を削除してください。npm 12 では、次回の更新後にエラーが再発します。

### npm `ENOTEMPTY` エラー（更新または再インストール中）

既存のインストールに対して `npm install -g @anthropic-ai/claude-code@latest` を実行すると、npm は古いパッケージディレクトリを移動しようとしている間に失敗する可能性があります。

```text theme={null}
npm error code ENOTEMPTY
npm error syscall rename
npm error path /home/you/.nvm/versions/node/v22.13.1/lib/node_modules/@anthropic-ai/claude-code
npm error dest /home/you/.nvm/versions/node/v22.13.1/lib/node_modules/@anthropic-ai/.claude-code-tVWAnUUt
npm error errno -39
npm error ENOTEMPTY: directory not empty, rename '...'
```

`npm error path` 行は npm が移動できなかったディレクトリを示します。そのディレクトリと、以前の中断された実行が残す可能性のある隣接する `.claude-code-*` ディレクトリを削除してください。以下のコマンドは `npm root -g` でグローバルパッケージディレクトリを見つけます。`npm error path` 行が示すディレクトリが `npm root -g` が出力するディレクトリの下にない場合（例えば nvm で Node バージョンを切り替えたため）、エラーが示すディレクトリを削除してください。

> [tab] macOS/Linux
>
> ```bash theme={null}
> rm -rf "$(npm root -g)/@anthropic-ai/claude-code"
> ```
>
> 次に残りの一時ディレクトリを削除してください。Zsh が `no matches found` を出力する場合、削除するものはありませんでした。
>
> ```bash theme={null}
> rm -rf "$(npm root -g)/@anthropic-ai/.claude-code-"*
> ```

> [tab] Windows PowerShell
>
> ```powershell theme={null}
> Remove-Item -Recurse -Force "$(npm root -g)/@anthropic-ai/claude-code", "$(npm root -g)/@anthropic-ai/.claude-code-*"
> ```

次に再インストールしてください。npm 12 の場合は、[npm 12 のインストールを修正する](#fix-an-npm-12-install)に従ってください。それ以外の場合は、次を実行してください。

```bash theme={null}
npm install -g @anthropic-ai/claude-code@latest
```

`claude --version` で確認してください。これは `2.1.211 (Claude Code)` などのバージョン番号を出力します。

## ログインと認証

これらのセクションはログイン失敗、OAuth エラー、およびトークンの問題に対処します。

### ログインをリセットする

ログインが失敗し、原因が明らかでない場合、クリーンな再認証がほとんどの場合を解決します：

1. `/logout` を実行して完全にサインアウトしてください
2. Claude Code を閉じてください
3. `claude` で再起動して、認証プロセスを再度完了してください

ログイン中にブラウザが自動的に開かない場合は、`c` を押して OAuth URL をクリップボードにコピーしてから、手動でブラウザに貼り付けてください。これは、URL が狭いまたは SSH ターミナルで行をまたいでラップされ、直接クリックできない場合にも機能します。

### That doesn't look like the full code

`That doesn't look like the full code` が表示される場合は、中央にある `#` も含めてログインコード全体をブラウザからコピーし、もう一度貼り付けてください。

`OAuth error: Invalid code. Please make sure the full code was copied` が表示される場合、ログインコードが期限切れになったか、コピー貼り付け中に切り詰められました。

**解決策：**

* Enter キーを押して再試行し、ブラウザが開いた後、迅速にログインを完了してください
* ブラウザが自動的に開かない場合は、`c` を入力して完全な URL をコピーしてください
* リモート/SSH セッションを使用している場合、ブラウザは間違ったマシンで開く可能性があります。ターミナルに表示されている URL をコピーして、代わりにローカルブラウザで開いてください。

### ログイン後の 403 Forbidden

ログイン後に `API Error: 403 Request not allowed` が表示される場合：

* **Claude Pro/Max/Ultra ユーザー**：[claude.ai/settings](https://claude.ai/settings) でサブスクリプションがアクティブであることを確認してください
* **Anthropic Console ユーザー**：アカウントに「Claude Code」または「Developer」ロールがあることを確認してください。管理者は Console の Members ページ（[platform.claude.com/settings/members](https://platform.claude.com/settings/members)）でこれを割り当てます。
* **プロキシの背後**：企業プロキシは API リクエストに干渉する可能性があります。[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md) を参照してプロキシセットアップを確認してください。

### Claude Code アクセスがこのアカウントに付与されていません

サインインページに `Authorization failed` と表示され、Claude Code からログインした後に `Claude Code access has not been granted for this account. Contact your administrator.` というメッセージが表示される場合、Claude Enterprise 組織はロールを Custom に設定しており、グループに割り当てられた [カスタムロール](https://support.claude.com/en/articles/13930452) のいずれも Claude Code アクセスを付与していません。Custom ロールでは、それらのカスタムロールからのみアクセスを取得するため、Claude Code で変更しても、このエラーは解決されません。

アクセスを取得するには：

1. Claude 組織の Owner に、Claude Code アクセスを付与するカスタムロールをグループの 1 つに割り当てるか、ロールを Custom から User などの標準ロールに変更するよう依頼してください。Owner は組織の [ロール設定](https://claude.ai/admin-settings/roles) でロールを管理します。
2. Owner が変更を加えた後、`claude` を実行してもう一度ログインしてください。

### アクティブなサブスクリプションがあるのに This organization has been disabled と表示される

Claude Code が送信した認証情報が無効化された組織に属しているため、API がリクエストを拒否しました。その認証情報は、サブスクリプションのログインを上書きする API キーである可能性があります。それを見つけて置き換えるには、エラーリファレンスの [This organization has been disabled](https://code.claude.com/docs/ja/errors.md#this-organization-has-been-disabled) を参照してください。

### WSL2、SSH、またはコンテナでの OAuth ログイン失敗

ブラウザが開かない場合、またはブラウザでサインインした後に `localhost` アドレスへの接続エラーが表示される場合でも、どちらの問題も解決することなくサインインを完了できます。代わりに、ターミナルが貼り付けプロンプトの上に表示する別のログイン URL からサインインしてください：

**1. ログイン URL をコピーする**

対話型ログインプロンプトで `c` を押して URL をコピーするか、ターミナルで URL を選択してください。`claude auth login` の場合は、出力される URL をコピーしてください。

**2. その URL からサインインする**

ローカルマシンのブラウザで URL を開き、サインインしてください。するとブラウザは `localhost` に戻る代わりにコードを表示します。

**3. コードを貼り付ける**

`Paste code here` で始まるターミナルのプロンプトにそのコードを貼り付けてください。

対話型プロンプトにコードを貼り付けても何もしない場合、ターミナルの貼り付けバインディングはおそらく入力フィールドに到達していません。ターミナルの別の貼り付けショートカット（Windows Terminal では右クリックまたは Shift+Insert）を試すか、標準入力から貼り付けられたコードを読み取る `claude auth login` を使用してください：

```bash theme={null}
claude auth login
```

このフォールバックは、ネイティブ Windows またはコードを対話型プロンプトに貼り付けるのが失敗するその他のターミナルにも適用されます。

WSL2 でブラウザが開かなかった場合は、`BROWSER` 環境変数にそのブラウザのパスを設定することで、次回から Claude Code が Windows のブラウザを開くようにすることもできます：

```bash theme={null}
export BROWSER="/mnt/c/Program Files/Google/Chrome/Application/chrome.exe"
claude
```

### ログインしていないか、トークンが期限切れ

Claude Code がセッション後に再度ログインするよう求める場合、OAuth トークンが期限切れになった可能性があります。

`/login` を実行して再認証してください。これが頻繁に発生する場合は、トークン検証が正しいタイムスタンプに依存するため、システムクロックが正確であることを確認してください。

`Login expired` が繰り返し表示される場合は、保存されたログインを他に何が使用しているかを確認してください：

* **コピーしたログイン**：[`.credentials.json` ファイル](https://code.claude.com/docs/ja/authentication#credential-management) などの保存されたログインを別のマシンにコピーした場合は、各マシンで `/login` を実行し、再度コピーしないでください。
* **別のプログラム**：使用状況を表示するツールなど、保存されたログインを使用できる Claude Code 以外のプログラムを実行している場合は、それを終了して `/login` を実行してください。ログアウトが発生しなくなった場合は、そのプログラムが再び起動しないようにしてください。

1 台のマシン上の並列セッションは保存されたログインを共有し、その更新を調整して、一度に 1 つのプロセスだけがトークンを更新するようにします。いずれかのセッションで再度サインインした後に他のセッションがどう動作するかについては、[Not logged in](https://code.claude.com/docs/ja/errors.md#not-logged-in) を参照してください。

v2.1.211 より前では、マシンをスリープから起動すると、2 つのセッションが同じトークンで更新される可能性があり、これは保存されたログインを取り消し、すべてのオープンセッションに一度にログインするよう求めました。

macOS では、Claude Code は認証情報をログイン Keychain に保存します。Keychain が書き込みを拒否する場合（SSH セッションでロックされている場合、またはパスワードがアカウントパスワードと同期していない場合など）、Claude Code は代わりにログインをプレーンテキスト `~/.claude/.credentials.json` ファイルに保存します。Keychain が再び書き込み可能になるまで、API キーを作成する Console ログインは失敗します。

Keychain を再び書き込み可能にし、ログインを暗号化された Keychain に戻すには、次の手順に従ってください：

**1. Keychain アクセスを確認する**

Claude Code を実行しているシェルで `claude doctor` を実行し、`macOS Keychain is not writable` で始まる警告を探してください。レポートの内容によって次のステップが決まります：

* **該当する警告がない場合**：最後のステップにスキップしてください
* **修正内容に `Unlocking the Keychain won't help` と記載された警告がある場合**：その修正に従ってください。そのシェルがサンドボックス化されている場合は、ログインを戻すためにサンドボックスの外でこれらのステップを最初からやり直してください
* **別の修正内容が記載された警告がある場合**：次のステップに進んでください

**2. Keychain をロック解除する**

次のコマンドを実行して、ログイン Keychain のロックを解除してください：

```bash theme={null}
security unlock-keychain ~/Library/Keychains/login.keychain-db
```

コマンドが Keychain パスワードを要求したら入力し、`claude doctor` を再度実行してください。ロック解除が成功した場合、レポートは Keychain 警告をリストしなくなります。

**3. ロック解除が役に立たない場合は Keychain パスワードを再同期する**

Keychain Access を開き、`login` キーチェーンを選択して、**編集 > キーチェーン「login」のパスワードを変更** を選択してアカウントパスワードと再同期してください。その後、`claude doctor` を再度実行してください。レポートが Keychain 警告をリストしなくなったら、次のステップに進んでください。

**4. ログアウトしてから再度ログインする**

> [!WARNING]
>
> ログアウトすると、Claude Code はログイン、保存された MCP サーバーのログイン、プラグインシークレットなどの認証情報を、Keychain とプレーンテキストファイルの両方から削除します。

Keychain が再び書き込み可能になったら、`/logout` を実行してから `claude` を実行し、再度ログインしてログインを Keychain に保存してください。その後、MCP サーバーを再度認可し、プラグインシークレットを再入力してください。

#### ネットワーク上のホームディレクトリでログインが失敗する

リクエストが `API Error: 401` で失敗し、[設定ディレクトリ](https://code.claude.com/docs/ja/claude-directory.md) がネットワークファイルシステム上にある場合は、そのファイルシステム、またはそのファイルシステム上のクォータがいっぱいになっていないか確認してください。空き容量がないと、Claude Code は新規または更新されたログインをプレーンテキストの [`.credentials.json` ファイル](https://code.claude.com/docs/ja/authentication#credential-management) に保存できませんが、それでも `claude auth login` は `Login successful.` と出力することがあります。

**1. ファイルシステムの空き容量を確保する**

`~/.claude`、または [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) で設定したディレクトリを含むファイルシステム上の不要なファイルを削除してください。

**2. 再度サインインする**

Claude Code のプロンプトで `/login` を実行するか、シェルで `claude auth login` を実行してください。

v2.1.318 より前では、Claude Code が満杯のネットワークファイルシステムにログインファイルを保存すると、まだ有効な保存済みのログインが空のファイルで置き換えられる可能性がありました。その結果、後続のコマンドで `Not logged in` と報告されていました。

### Bedrock、Agent Platform、または Foundry 認証情報が読み込まれない

Claude Code をクラウドプロバイダーを使用するように設定し、Amazon Bedrock で `Could not load credentials from any providers`、Google Cloud の Agent Platform で `Could not load the default credentials`、または Microsoft Foundry で `ChainedTokenCredential authentication failed` が表示される場合、クラウドプロバイダー CLI は現在のシェルで認証されていない可能性があります。

Amazon Bedrock の場合、AWS 認証情報が有効であることを確認してください：

```bash theme={null}
aws sts get-caller-identity
```

Google Cloud の Agent Platform の場合、`ANTHROPIC_VERTEX_PROJECT_ID` と `CLOUD_ML_REGION` がシェルに設定されていることを確認してから、アプリケーションのデフォルト認証情報を設定してください：

```bash theme={null}
gcloud auth application-default login
```

Microsoft Foundry の場合、`ANTHROPIC_FOUNDRY_API_KEY` が設定されていることを確認するか、Azure CLI でサインインして、デフォルト認証情報チェーンがアカウントを見つけられるようにしてください：

```bash theme={null}
az login
```

認証情報がターミナルで機能するが VS Code または JetBrains 拡張機能では機能しない場合、IDE プロセスはおそらくシェル環境を継承していません。IDE 独自の設定でプロバイダー環境変数を設定するか、既にエクスポートされているターミナルから IDE を起動してください。

完全なプロバイダーセットアップについては、[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、または [Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) を参照してください。

## まだ立ち往生している

上記のいずれも問題を解決しない場合：

1. [GitHub リポジトリ](https://github.com/anthropics/claude-code/issues)で既知の問題を確認するか、オペレーティングシステム、実行したインストールコマンド、および完全なエラー出力を含めて新しい問題を開いてください
2. `claude --version` が機能するが他に何か問題がある場合は、`claude doctor` を実行して自動診断レポートを取得してください
3. セッションを開始できる場合は、Claude Code 内で `/feedback` を使用して問題を報告してください
4. 問題がインストールではなくアカウントに関するものである場合（ログインループ、認識されないサブスクリプション、無効な組織など）は、Anthropic サポートにお問い合わせください。手順については、[How to get support](https://support.claude.com/en/articles/9015913-how-to-get-support) を参照してください。
