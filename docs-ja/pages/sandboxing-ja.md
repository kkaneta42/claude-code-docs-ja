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

# Bash サンドボックス化の概要

> Bash サンドボックス化とは何か、どのコマンドを制限するのか、権限とどのように連携するのか、そして自分の作業に適しているかどうかを理解します。

Claude は、パッケージのインストールやテストの実行などを行うために、ユーザーのコンピューター上でシェルコマンドを実行します。デフォルトでは、これらのコマンドはユーザーが編集できるあらゆるファイルを変更でき、ユーザーがアクセスできるあらゆる Web サイトやサーバーに接続できます。

Bash サンドボックス化は、Claude のシェルコマンドをサンドボックス内で実行します。サンドボックスとは、オペレーティングシステムが実行中のプログラムに課す一連の制限です。サンドボックス化は、[オンにする](https://code.claude.com/docs/ja/sandbox-setup.md)までオフのままです。

サンドボックス化がオンの場合、Claude のシェルコマンドはデフォルトで次のアクセス権を持ちます。

* **ファイルの書き込み**：コマンドは、Claude Code を起動したフォルダーと、Claude Code が作成する一時フォルダーに書き込めます。ホームフォルダーの直下など、それ以外の場所への書き込みは失敗する場合があります。
* **ネットワークへの接続**：許可していない Web サイトやサーバー（パッケージレジストリなど）にコマンドが接続する前に、Claude Code がユーザーに確認することがあります。
* **ファイルの読み取り**：コマンドは、多くの認証情報を含め、ユーザーのファイルの大部分を読み取れます。特定のファイルについては[アクセスを拒否](https://code.claude.com/docs/ja/sandbox-setup.md#protect-credentials)できます。

## Bash サンドボックス化を使用する場面

Claude が実行するコマンドが、誤ったフォルダー内のファイルを削除したり、見慣れない Web サイトからスクリプトをダウンロードしたりするなど、意図しないことを不注意に行ってしまう場合があります。

Bash サンドボックス化は、こうしたミスを食い止めることができます。サンドボックス化がオンの場合、そのようなコマンドは、Claude Code を起動したフォルダーの外にあるファイルを変更したり、許可していない Web サイトに接続したりする代わりに、失敗することがあります。これらの制限は、ユーザー自身がコマンドを承認する場合でも [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を使用する場合でも、サンドボックス化されたコマンドに適用されます。

> [!WARNING]
>
> Bash サンドボックス化はセキュリティ境界ではありません。悪意のあるリポジトリを通じてなど、Claude が実行するコマンドを選べる人であれば誰でも、これを回避できます。その方法の 1 つは、Claude にコマンドをサンドボックスの外で再実行させることです。Claude Code 自体がアクセスできる範囲を制限するには、[コンテナまたは仮想マシン](https://code.claude.com/docs/ja/sandbox-environments.md)内で Claude Code を実行してください。

Bash サンドボックス化は macOS、Linux、WSL2 で動作します。Windows でこれを使用するには、[WSL2](https://code.claude.com/docs/ja/setup.md#install-in-wsl) 内で Claude Code を実行してください。チームにサンドボックス化を必須にするには、[組織に Bash サンドボックス化を必須にする](https://code.claude.com/docs/ja/sandbox-admin-config.md)を参照してください。

## Bash サンドボックス化の対象となるコマンド

Claude は[ツール](https://code.claude.com/docs/ja/tools-reference.md)を通じて動作し、そのうち 3 つのツールがシェルコマンドを実行します。サンドボックス化は、次の 3 つのツールからのコマンドを対象とします。

* **Bash**：ビルドやテストなどのシェルコマンドを実行します
* **[PowerShell](https://code.claude.com/docs/ja/tools-reference.md#powershell-tool)**：PowerShell ツールをオンにした場合に、PowerShell コマンドを実行します
* **[Monitor](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool)**：コマンドをバックグラウンドで実行し、その出力を Claude にストリーミングします

Bash、PowerShell、Monitor のコマンドが起動するプログラムも、サンドボックス内で実行されます。[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)も同じサンドボックスを使用します。

### サンドボックスの外で実行されるツールとプログラム

Claude は、[Read](https://code.claude.com/docs/ja/tools-reference.md#read-tool-behavior)、[Edit](https://code.claude.com/docs/ja/tools-reference.md#edit-tool-behavior)、[Write](https://code.claude.com/docs/ja/tools-reference.md#write-tool-behavior) などの組み込みツールを通じて、シェルコマンドを使わずにファイルを読み取ったり変更したりすることもできます。これらのツールは Claude Code 自身が実行するため、サンドボックスによる制限を受けません。これらのツールが読み取ったり変更したりできるファイルは、[権限ルール](https://code.claude.com/docs/ja/permissions.md#read-and-edit)と[権限モード](https://code.claude.com/docs/ja/permission-modes.md)によって決まります。Claude が `sed` などのシェルコマンドでファイルを変更する場合、そのコマンドはデフォルトでサンドボックス内で実行されます。

コマンド[フック](https://code.claude.com/docs/ja/hooks.md)とローカルの [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)は、サンドボックスの外で、ユーザーと同じアクセス権で実行されます。[Bash サンドボックス化リファレンス](https://code.claude.com/docs/ja/sandbox-reference.md#what-runs-outside-the-sandbox)には、除外したコマンドなど、サンドボックスの外で実行されるその他のプログラムやコマンドが記載されています。

## 権限とサンドボックス化の連携

Claude が実行しようとするシェルコマンドは、まず権限を経由し、次にサンドボックス化を経由します。

1. **権限が、コマンドを実行するかどうかを決定します。** Claude Code は、[権限ルール](https://code.claude.com/docs/ja/permissions.md)と[権限モード](https://code.claude.com/docs/ja/permission-modes.md)を確認します。Manual 権限モードでは、Claude Code がコマンドの承認をユーザーに求めることがあります。[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、Claude Code はユーザーに確認せずにコマンドを承認できます。
2. **サンドボックス化が、実行中のコマンドを制限します。** デフォルトでは、オペレーティングシステムがコマンドのファイル書き込みを許可またはブロックします。ブロックされた書き込みはエラーで失敗します。Claude Code は、コマンドが接続する Web サイトやサーバーも確認します。

たとえば、`~/my-app` という名前のフォルダーで Claude Code を起動し、Manual 権限モードを使用しているとします。Claude が、空のファイルを作成する 2 つの `touch` コマンドの実行を求め、ユーザーは両方を承認します。

次の表は、サンドボックス化がオフの場合とオンの場合に何が起こるかを示しています。

| Claude が実行するコマンド | サンドボックス化がオフ | サンドボックス化がオン |
| :- | :- | :- |
| `touch notes.txt` | `~/my-app` にファイルを作成します | `~/my-app` にファイルを作成します |
| `touch ~/notes.txt` | ホームフォルダーにファイルを作成します | Linux と WSL2 では `Read-only file system`、macOS では `Operation not permitted` で失敗します |

どちらのコマンドも権限チェックを通過しました。サンドボックスが `touch ~/notes.txt` をブロックしたのは、ホームフォルダーが、サンドボックス化されたコマンドが書き込めるフォルダーの外にあるためです。auto モードでは、サンドボックスは同じ書き込みをブロックし、その後 Claude はユーザーに確認せずにサンドボックスの外でコマンドを再実行できます。

サンドボックス化がオンの場合、コマンドがサンドボックスの外に出られるかどうか、また許可していない Web サイトやサーバーに接続できるかどうかも、権限によって決まります。

* **サンドボックスの外でのコマンドの実行**：コマンドが失敗した後などに、Claude がこれを求めることがあります。Manual 権限モードでは、プロンプトが表示されます。ターミナルでは、そのタイトルに **unsandboxed** という語が含まれます。auto モード、`bypassPermissions` モード、または一致する[許可ルール](https://code.claude.com/docs/ja/permissions.md)は、プロンプトなしでこの要求を承認できます。
* **許可していない Web サイトやサーバーへの接続**：Manual 権限モードでは、デフォルトで Claude Code がユーザーに確認します。`bypassPermissions` モードでは、コマンドはプロンプトなしで接続できます。Bash サンドボックス化リファレンスでは、[各権限モードの動作](https://code.claude.com/docs/ja/sandbox-reference.md#hosts-outside-your-allowed-domains)を示しています。

[auto-allow](https://code.claude.com/docs/ja/sandbox-setup.md#sandbox-modes) をオンにすることもできます。これは、サンドボックス化されたほとんどの Bash コマンドを自動で承認するサンドボックスモードで、表示される権限プロンプトが少なくなります。

## Bash サンドボックス化を使い始める

Bash サンドボックス化をオンにするには、Claude Code で `/sandbox` を実行し、サンドボックスモードを選択します。Linux と WSL2 では、先に 2 つのパッケージをインストールします。[Bash サンドボックス化を設定する](https://code.claude.com/docs/ja/sandbox-setup.md)では、両方の手順を順に説明し、その後、作業に必要なフォルダー、Web サイト、プログラムを許可する方法を示しています。

サンドボックス化をオンにした後にコマンドが失敗する場合は、[Bash サンドボックス化のトラブルシューティング](https://code.claude.com/docs/ja/sandbox-troubleshooting.md)でそのエラーメッセージを調べてください。このページには [Ubuntu 用の AppArmor プロファイル](https://code.claude.com/docs/ja/sandbox-troubleshooting.md#add-an-apparmor-profile-for-bubblewrap)も記載されています。デフォルトのアクセス権と各権限モードの動作については、[Bash サンドボックス化リファレンス](https://code.claude.com/docs/ja/sandbox-reference.md)を参照してください。
