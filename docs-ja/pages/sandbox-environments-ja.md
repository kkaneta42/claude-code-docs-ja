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

# サンドボックス環境を選択する

> Claude Code のサンドボックスオプションを比較します。組み込みのサンドボックス化された Bash ツール、サンドボックスランタイム、dev コンテナ、Docker、VM があります。脅威モデルに適した分離を選択してください。

Claude Code を分離することで、セッションが読み取り、書き込み、ネットワーク上でアクセスできる内容を制限します。これは、Claude に権限プロンプトを少なくして作業させたり、無人で実行したりする場合に最も重要です。

Claude Code は、軽量なコマンド単位のサンドボックスから完全に独立した仮想マシンまで、複数の種類の分離環境で実行できます。このページでは、それらを分離内容と必要な要件で比較し、脅威モデルに合ったものを選択するのに役立ち、組織全体でその選択を強制する方法を示します。

> [!NOTE]
>
> より広いセキュリティモデルについては、[セキュリティ](https://code.claude.com/docs/ja/security.md)を参照してください。Agent SDK デプロイメントについては、[セキュアなデプロイメント](https://code.claude.com/docs/ja/agent-sdk/secure-deployment.md)を参照してください。

## サンドボックス化アプローチの比較

以下の表の最初の 2 つのアプローチはコンテナなしでホストオペレーティングシステム上で実行されます。残りはコンテナまたは仮想マシンを使用します。

| アプローチ | 何が分離されるか | Docker が必要 | セットアップの手間 |
| :- | :- | :- | :- |
| [サンドボックス化された Bash ツール](#sandboxed-bash-tool) | Bash、PowerShell、Monitor ツールのコマンドとその子プロセス | いいえ | macOS では最小限。Linux と WSL2 では低い |
| [サンドボックスランタイム](#sandbox-runtime) | Claude Code プロセス全体（ファイルツール、MCP サーバー、hooks を含む） | いいえ | 低い |
| [Dev コンテナ](#dev-containers) | 完全な開発環境 | はい | 中程度 |
| [カスタムコンテナ](#custom-container) | 完全な開発環境 | はい | 中程度から高い |
| [仮想マシン](#virtual-machine) | 完全なオペレーティングシステム | いいえ | 高い |
| [クラウドセッション](#cloud-sessions) | デフォルトでは、Anthropic がホストする VM 内でのシェルコマンドとファイル編集 | いいえ | なし。Claude サブスクリプションが必要で、GitHub リポジトリをクローンするには接続された GitHub アカウントが必要 |

[サンドボックス化された Bash ツール](https://code.claude.com/docs/ja/sandboxing.md)は Claude Code に組み込まれており、Bash コマンドを制限します。組み込みファイルツール、MCP サーバー、フックは引き続きホスト上で直接実行されます。サンドボックスランタイムと独自のコンテナまたは VM は、Claude Code プロセス全体を分離境界内に配置するため、ファイルツール、MCP サーバー、フックも制限されます。

> [!WARNING]
>
> サンドボックス分離はセキュリティ侵害の影響を軽減しますが、リスクを完全に排除することはできません。ネットワーク出力を許可するアプローチは、エージェントが読み取ることができるデータをリークする可能性があり、プロジェクトディレクトリを書き込み可能にマウントするアプローチはそのコードを変更する可能性があります。ハード制御としてサンドボックスに依存する前に、[セキュリティの制限事項](https://code.claude.com/docs/ja/sandboxing.md#security-limitations)を確認してください。
>
> 分離はモデルに送信される内容を変更しません。プロンプトと Claude が読み取るファイルは、サンドボックスの有無にかかわらず、Anthropic API または設定されたプロバイダーに送信されます。Claude Code が送信する内容と削減方法については、[データ使用](https://code.claude.com/docs/ja/data-usage.md)を参照してください。

## アプローチを選択する

目標を以下の行と照合してから、その後に続く詳細セクションを読んでください。

| 実現したいこと | 開始するもの |
| :- | :- |
| 自分のマシンでの日常的な作業中に権限プロンプトを減らす | 自動許可モードの [サンドボックス化された Bash ツール](https://code.claude.com/docs/ja/sandboxing.md)（`/sandbox` で設定） |
| Claude に `--dangerously-skip-permissions` または自動モードで無人で作業させる | 事前設定された [dev コンテナ](https://code.claude.com/docs/ja/devcontainer.md)、任意のコンテナまたは VM、または [サンドボックスランタイム](#sandbox-runtime) |
| Bash だけでなく MCP サーバーと hooks も分離し、Docker なしで実行する | サンドボックスランタイム |
| チーム全体でサンドボックス化された環境を標準化する | 事前設定された [dev コンテナ](https://code.claude.com/docs/ja/devcontainer.md)（リポジトリにコピー） |
| ローカルセットアップなしのデバイスから Claude Code を使用する | [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)（Claude サブスクリプションが必要。GitHub リポジトリをクローンするには接続された GitHub アカウントも必要） |
| 組織内のすべての開発者に対して分離を要求する | [組織全体で分離を強制](#enforce-isolation-across-an-organization) |
| ネイティブ Windows ホストで作業する | コンテナまたは VM、または WSL2 内で Bash サンドボックスを実行 |

### 分離が権限モードとどのように関連するか

[権限モード](https://code.claude.com/docs/ja/permission-modes.md)は、ツール呼び出しが実行されるかどうか、および最初にプロンプトが表示されるかどうかを決定します。分離は、コマンドが実行されたら何にアクセスできるかを制限します。この 2 つは連携して機能します。権限モードがアクションを確認なしで実行させる場合、分離境界はそれらのアクションが到達できる内容を制限します。

`--dangerously-skip-permissions` を渡すと、Claude は最初にあなたに尋ねることなく行動します。[どのモードも自動承認しないアクション](https://code.claude.com/docs/ja/permission-modes.md#actions-no-mode-auto-approves)は依然として適用されます。

間違いをキャッチするプロンプトがないため、選択した分離境界があなたのシステムを保護するものです。常にコンテナ、VM、または [サンドボックスランタイム](#sandbox-runtime)内で `--dangerously-skip-permissions` セッションを実行してください。ファイルツール、MCP サーバー、hooks も境界内にあります。Linux と macOS では、Claude Code はこのフラグを使用して root として実行されている場合は起動を拒否するため、コンテナ、VM、またはサンドボックスランタイムを非 root ユーザーとして実行してください。

[自動モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)はプロンプトを、アクションをレビューする分類器に置き換えます。分類器はアクション単位の制御であり、分離境界ではないため、分離境界は無人実行の防御層を追加し、`--dangerously-skip-permissions` の場合のように必須ではありません。

[サンドボックス化された Bash ツール](#sandboxed-bash-tool)単独ではシェルコマンドのみを制限するため、どちらのモードでも完全に無人で実行するには不十分です。アプローチを重ねることができます。サンドボックス化された Bash ツールをコンテナまたは VM 内で実行すると、外側の環境境界の上に OS レベルのコマンド制限が得られます。Bash サンドボックス自体が権限ルールおよび権限モードとどのように相互作用するかについては、[サンドボックス化が権限および権限モードとどのように関連するか](https://code.claude.com/docs/ja/sandboxing.md#how-sandboxing-relates-to-permissions-and-permission-modes)を参照してください。

## サンドボックス化された Bash ツール

> [!NOTE]
>
> このオプションはネイティブ Windows をサポートしていません。Windows ホストでは、WSL2 または以下のコンテナまたは VM アプローチのいずれかを使用してください。

サンドボックス化された Bash ツールは Claude Code に組み込まれています。オペレーティングシステムプリミティブを使用して、Claude が実行する Bash、PowerShell、Monitor ツールのコマンドのファイルシステムとネットワークアクセスを制限します。

`/sandbox` コマンドを実行してサンドボックスパネルを開き、モードを選択してください。[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)ガイドでは、承認モード、デフォルト境界、および拡大または縮小する方法について説明しています。

コマンド単位のサンドボックスはセッションで実行されるすべてをカバーしていません。

* Read、Edit、WebFetch などの他の [組み込みツール](https://code.claude.com/docs/ja/tools-reference.md)は Claude Code プロセス内で実行され、任意のコードを生成しません。[権限ルール](https://code.claude.com/docs/ja/permissions.md)がパスまたはドメインでそれらをゲートします。
* [MCP](https://code.claude.com/docs/ja/mcp.md) サーバー、[コマンドフック](https://code.claude.com/docs/ja/hooks.md#command-hook-fields)、[プラグインモニター](https://code.claude.com/docs/ja/plugins/components.md#monitors)は、ホスト上で制約なく実行される別のプロセスです。このように実行されるその他のプロセスについては、[サンドボックスの外部で実行されるもの](https://code.claude.com/docs/ja/sandboxing.md#what-runs-outside-the-sandbox)を参照してください。

組み込みツール、MCP サーバー、hooks をすべて 1 つの OS 境界の背後に配置するには、Claude Code プロセス全体を [サンドボックスランタイム](#sandbox-runtime)、[dev コンテナ](#dev-containers)、または [カスタムコンテナ](#custom-container)内で実行してください。

## Sandbox ランタイム

[`@anthropic-ai/sandbox-runtime`](https://github.com/anthropics/sandbox-runtime) パッケージは、プロセス全体を、組み込み Bash サンドボックスが使用するのと同じ Seatbelt または bubblewrap 分離でラップします。Claude Code をランタイムを通じて実行すると、シェルコマンドだけでなく、セッションのツール、フック、MCP サーバーも制約されます。ランタイムはベータ版のリサーチプレビューであり、パッケージの進化に伴い、その設定形式が変わる可能性があります。

このセクションでは、設定する内容とランタイムが独自に実施する内容について説明します。Agent SDK アプリケーションでランタイムをデプロイする場合は、[セキュアデプロイガイド](https://code.claude.com/docs/ja/agent-sdk/secure-deployment.md#sandbox-runtime)を参照してください。

### ランタイムのセットアップと起動

Linux と WSL2 では、ランタイムは組み込みサンドボックスと同じ `bubblewrap` および `socat` パッケージに加えて、`ripgrep` に依存します。Claude Code はこれをバンドルしていますが、スタンドアロンランタイムは PATH から解決します。[Linux と WSL2 のセットアップ](https://code.claude.com/docs/ja/sandboxing.md#set-up-linux-and-wsl2)で説明されているように `bubblewrap` と `socat` をインストールし、ディストリビューションのパッケージマネージャーから `ripgrep` をインストールしてください。macOS では追加のパッケージは不要です。ランタイムはそこで組み込み Seatbelt サンドボックスを使用します。

デフォルトでは、ランタイムはネットワークアクセスを拒否し、書き込みを組み込みランタイムパスの小さなセットに限定するため、Claude Code をランタイムを通じて起動する前に設定してください。設定を `~/.srt-settings.json` に配置するか、`--settings` で渡すファイルに配置します。パッケージの [README](https://github.com/anthropics/sandbox-runtime) に設定スキーマが記載されています。

少なくとも以下への書き込みアクセスを許可してください：

* プロジェクトディレクトリ。
* Claude Code の設定パス `~/.claude` および `~/.claude.json`。
* Claude Code がランタイムファイルを書き込むディレクトリ。[`CLAUDE_CODE_TMPDIR`](https://code.claude.com/docs/ja/env-vars) を設定していない場合、そのディレクトリは次のとおりです：
  * **Linux と WSL2**：`/tmp`
  * **macOS**：`/private/tmp`。`/tmp` はこのディレクトリへのシンボリックリンクであり、Seatbelt は解決後のパスをチェックします。

セッションが必要とするネットワークドメインを許可してください：

* `api.anthropic.com`、または設定したプロバイダーのエンドポイント。サードパーティプロバイダーでは、`api.anthropic.com` も保持してください。WebFetch ドメインセーフティチェックは、`skipWebFetchPreflight: true` を設定しない限り、デフォルトでそれを呼び出します。
* `claude.ai` および `platform.claude.com`。[OAuth サインインとトークンリフレッシュ](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)に必要です。API キーで認証された実行では、これら 2 つを削除できます。

Linux と WSL2 では、ランタイムは既に存在するパスにのみ書き込み許可を適用します。新しい環境では、最初の起動前に Claude Code の設定パスを作成してください：

```bash theme={null}
mkdir -p ~/.claude && { [ -f ~/.claude.json ] || echo '{}' > ~/.claude.json; }
```

ランタイムをグローバルにインストールします。インストール先のプレフィックスは、書き込みを許可するすべてのパスの外側にしてください：

```bash theme={null}
npm install -g @anthropic-ai/sandbox-runtime
```

設定ファイルが配置されたら、プロジェクトディレクトリから Claude Code をランタイムを通じて起動します：

```bash theme={null}
srt claude
```

Claude Code は、設定したファイルシステムおよびネットワーク境界を持つサンドボックス内で起動します。同じ `srt` コマンドは、スタンドアロン MCP サーバーや他のヘルパープロセスのサンドボックス化にも使用できます。

### ランタイムが独自にブロックするもの

ランタイムは、ユーザーによる設定なしで最高リスクの書き込みをブロックします：

* `denyWrite` は `allowWrite` より優先されます。
* プロジェクトルートでは、ランタイムは `.git/hooks` を拒否し、`filesystem.allowGitConfig: true` を設定しない限り `.git/config` を拒否し、`.mcp.json`、`.claude/commands`、`.claude/agents`、およびシェルスタートアップファイルを拒否します。
* macOS では、これらの拒否は書き込みが発生したときにチェックされるため、ネストされたファイルとセッション中に作成されたリポジトリもカバーします。
* Linux と WSL2 では、ランタイムは起動時に拒否リストを一度だけ構築します。プロジェクトルートを確実にカバーし、その時点で存在するネストされたコピーの浅いスキャンをベストエフォートで実行し、`git init`、`git clone`、またはスキャフォルディングなど、セッションが後で作成するものはカバーしません。README の `mandatoryDenySearchDepth` セクションでは、スキャンの正確なセマンティクスについて説明しています。
* `~/.srt-settings.json` が存在せず、`--settings` を渡さない場合でも、ランタイムは起動します。ネットワークアクセスをブロックし、書き込みを `/tmp/claude`、`~/.npm/_logs`、`~/.claude/debug` などの組み込みランタイムパスに限定します。クリーンスタートを設定が読み込まれた証拠として受け取らないでください。
* 設定ファイルが存在するが空、読み取り不可、または無効な場合、ランタイムは起動を拒否します。これは `~/.srt-settings.json` でも、`--settings` で渡すファイルでも同じです。また、`--settings` ファイルが存在しない場合も起動を拒否します。

書き込み許可には、Claude Code が設定を読み込む他のパスも依然として含まれるため、`denyWrite` でそれらを拒否してください。それらに書き込みできるサンドボックス化されたセッションは、次に Claude Code を起動するときに、サンドボックス化されずに実行されるフック、権限ルール、または MCP サーバーを永続化できます。

### 無人実行後

書き込み可能なままにしたパスを確認してください。Linux と WSL2 では、セッションが作成したものも確認してください。

## Dev コンテナ

Dev コンテナは Claude Code を Docker コンテナ内で実行します。VS Code または互換性のあるエディターが管理し、プロジェクトがマウントされます。リポジトリの `.devcontainer/` ディレクトリで独自に定義できます。

claude-code リポジトリは、デフォルト拒否 iptables ファイアウォールを備えた [example dev container](https://code.claude.com/docs/ja/devcontainer.md) を出発点として公開しています。リポジトリにコピーし、ファイアウォール許可リスト、ベースイメージ、ピン留めされた Claude Code バージョンを環境に合わせて調整します。

## カスタムコンテナ

Claude Code は、独自のネットワークポリシー、マウントされたボリューム、seccomp プロファイルを備えた任意の Docker または OCI コンテナイメージで実行できます。これは、既存のコンテナインフラストラクチャまたは CI ランナーを持つ組織にとって最も一般的なパスです。

複数のマネージドサンドボックスおよびリモート実行サービスがコンテナをホストできます。操作するコンテナと同じチェックリストが適用されます。書き込み可能にマウントされているもの、その内部で到達可能な認証情報とトークン、ネットワーク出力ポリシーが許可するものを確認します。

コマンド単位の制限のためにコンテナ内に組み込みの Bash サンドボックスを重ねることができます。特権のないコンテナには、[コンテナ内で Bubblewrap が起動しない](https://code.claude.com/docs/ja/sandboxing.md#bubblewrap-fails-to-start-inside-a-container)で説明されている `enableWeakerNestedSandbox` が必要です。

## 仮想マシン

専用の仮想マシンは、独自のカーネルと、クラウドまたは microVM デプロイでは独自の仮想化ハードウェアを備えた最強の分離を提供します。オプションには、クラウドインスタンス、ローカルハイパーバイザー、Firecracker などの microVM が含まれます。セキュリティポリシーがエージェントとホスト間のカーネルレベルの分離を要求する場合、またはどのホストレベルのアプローチもコンプライアンス要件を満たさない場合に、このアプローチを使用します。

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) は、独自の Docker デーモンとワークスペース同期を備えた microVM を提供し、Docker Sandboxes がインストールされているホストで Claude Code を実行できます。これは Docker の無料のスタンドアロン製品であり、Docker Desktop は必要ありません。

## クラウドセッション

デフォルトでは、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)はシェルコマンドとファイル編集を、分離された Anthropic 管理の仮想マシンで実行します。ネットワークプロキシはデフォルト許可リストを強制し、別のプロキシはサンドボックス内のリポジトリアクセスのためにスコープ付き認証情報を発行しながら、GitHub トークンをサンドボックスの外に保持します。組織が[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)にルーティングするセッションは、代わりにユーザーがプロビジョニングするインフラストラクチャ上で実行され、分離、エグレス制御、および git 認証情報はユーザー側のデプロイの責任です。

インフラストラクチャをプロビジョニングせずに VM でコマンドを実行したい場合、またはローカル開発環境がないデバイスからタスクを委任する場合に、このアプローチを使用します。次のものが必要です。

* **サブスクリプション**: Claude サブスクリプション
* **GitHub**: GitHub リポジトリで作業するための接続された GitHub アカウント。`--cloud` を使用して CLI から起動する場合、Claude Code が[ローカルリポジトリをバンドルしてアップロード](https://code.claude.com/docs/ja/claude-code-on-the-web.md#send-local-repositories-without-github)するのであれば不要です

プランの利用可否と GitHub 認証オプションについては、[クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を参照してください。

## 組織全体で分離を強制する

個々の開発者は、このページのいずれかのサンドボックス化アプローチにオプトインできます。組織が強制できるもの、およびどのツールで強制できるかは、アプローチによって異なります。

* **組み込み Bash サンドボックス**：Claude Code が自体で強制する唯一のアプローチです。[管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)を通じて `sandbox` 設定キーを配信します。MDM で管理されるファイルとして、または Claude.ai の[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)を通じて。デプロイするキーと開発者がポリシーを拡大するのを防ぐ方法については、[管理設定でサンドボックス化を強制](https://code.claude.com/docs/ja/sandboxing.md#enforce-sandboxing-with-managed-settings)を参照してください。
* **Dev コンテナ**：[example dev container](https://code.claude.com/docs/ja/devcontainer.md)をリポジトリにコミットして、チーム全体で環境を標準化します。Claude Code がコンテナを要求しないため、これは強制境界ではなく慣例です。開発者が Claude Code をその外で実行できないようにする場合は、組織のデバイス管理またはソフトウェア許可リストツールでそれを強制します。
* **カスタムコンテナと VM**：承認されたイメージを通じて Claude Code を配布し、組織のデバイス管理またはソフトウェア許可リストツールを使用して、その外でのインストールを防止します。

## 関連項目

これらのページでは、このページで説明しているサンドボックス化アプローチの設定とポリシーの詳細について説明しています。

* [サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)：組み込みのサンドボックス化された Bash ツールを設定します
* [Dev コンテナ](https://code.claude.com/docs/ja/devcontainer.md)：事前設定された Docker 開発コンテナ
* [セキュリティ](https://code.claude.com/docs/ja/security.md)：完全な Claude Code セキュリティモデル
* [セキュアなデプロイメント](https://code.claude.com/docs/ja/agent-sdk/secure-deployment.md)：Agent SDK アプリケーションの分離ガイダンス
* [設定](https://code.claude.com/docs/ja/settings-reference.md#sandbox-settings)：管理設定配信を含むすべてのサンドボックス設定キー
