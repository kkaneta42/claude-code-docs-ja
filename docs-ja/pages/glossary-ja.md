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

# 用語集

> Claude Code の用語の定義。agentic loop、compaction、CLAUDE.md、hooks、subagents、MCP などのコア概念の意味を学びます。

この用語集は Claude Code の用語を定義しています。各エントリは、その概念について詳しく説明されているページにリンクしています。トークン、temperature、RAG などのモデルレベルの概念については、[プラットフォーム用語集](https://platform.claude.com/docs/ja/about-claude/glossary)を参照してください。Claude Desktop のデスクトップ拡張機能、MCPB、DXT などの用語については、[Claude ヘルプセンター](https://support.claude.com/)を参照してください。

## A

### Advisor

タスクの重要な局面（アプローチを確定する前など）で Claude が相談する、通常はより強力な 2 つ目のモデル。オンにするには、`/advisor` でモデルを選択します。advisor は実験的機能です。

詳細情報: [Escalate hard decisions with the advisor tool](https://code.claude.com/docs/ja/advisor.md)

### AGENTS.md

AI コーディングエージェント向けに作成するプロジェクト指示のマークダウンファイル。リポジトリに AGENTS.md があり、[CLAUDE.md](#claude-md) がない場合、Claude はこれをプロジェクト指示として読み込みます。`/config` の **Project instructions** 設定を変更して、Claude が両方のファイルを読み込むか、`CLAUDE.md` のみを読み込むかを指定できます。`AGENTS.md` を直接読み込むには、Claude Code v2.1.277 以降が必要です。一部のセッションでは Claude が [`AGENTS.md` を読み込めない](https://code.claude.com/docs/ja/memory#when-agents-md-support-is-unavailable) ため、代わりに [`CLAUDE.md` からインポート](https://code.claude.com/docs/ja/memory#share-one-file-with-other-coding-tools) してください。

詳細情報: [AGENTS.md](https://code.claude.com/docs/ja/memory.md#agents-md)

### Agent teams

チームメイトと呼ばれる複数の独立した Claude Code セッションを、チームリーダーが調整する仕組み。チームメイトは互いにメッセージをやり取りし、ユーザーはどのチームメイトとも直接対話できます。Agent teams は実験的機能であり、デフォルトでは無効になっています。[Enable agent teams](https://code.claude.com/docs/ja/agent-teams.md#enable-agent-teams) を参照してください。

詳細情報: [Run agent teams](https://code.claude.com/docs/ja/agent-teams.md)

### Agent view

[background sessions](#background-session) を開始し、どのセッションがユーザーの入力を必要としているかを確認できる画面。`claude agents` で開きます。Agent view はリサーチプレビュー段階です。

詳細情報: [Manage multiple agents with agent view](https://code.claude.com/docs/ja/agent-view.md)

### Agentic coding

AI がファイルを読み取り、コマンドを実行し、自律的に変更を加えることができるワークフロー。あなたが見守ったり、方向を修正したり、立ち去ったりできます。これは、自分で適用する必要があるテキストのみで応答するチャットベースのアシスタントとは異なります。Claude Code は agentic です。なぜなら、アドバイスするだけでなく、行動できる [tools](#tool) を持っているからです。

詳細情報: [How Claude Code works](https://code.claude.com/docs/ja/how-claude-code-works.md)

### Agentic harness

言語モデルを有能なコーディングエージェントに変える、ツール、コンテキスト管理、実行環境。Claude Code はハーネスです。Claude はその中のモデルです。ハーネスはファイルアクセス、シェル実行、権限ゲーティング、メモリロード、およびアクションをチェーンするループを提供します。

詳細情報: [How Claude Code works](https://code.claude.com/docs/ja/how-claude-code-works.md)

### Agentic loop

Claude がすべてのタスクで実行するサイクル: コンテキストを収集し、アクションを実行し、結果を検証し、完了するまで繰り返します。各ツール使用は次のステップに情報を提供します。ループはいつでも中断して方向を修正できます。[hooks](#hook)、[skills](#skill)、[MCP](#mcp-model-context-protocol) を含むほとんどの拡張ポイントは、このループの特定のフェーズにプラグインします。

詳細情報: [How Claude Code works](https://code.claude.com/docs/ja/how-claude-code-works.md#the-agentic-loop)

### Artifact

Claude Code がセッションから claude.ai 上のプライベート URL に公開するライブでインタラクティブな Web ページ。出力を視覚的に確認したり、ターミナルテキストを読む代わりに共有したりできます。セッションが再公開されると、ページはその場で更新されます。Claude Code から作成した Artifact は、claude.ai の会話から作成した Artifact と同じギャラリーに表示されます。共有オプションはプランに依存します: [Share an artifact](https://code.claude.com/docs/ja/artifacts.md#share-an-artifact) を参照してください。

詳細情報: [Share session output as artifacts](https://code.claude.com/docs/ja/artifacts.md)

### Auto memory

ユーザーの修正や好みに基づいて Claude が自分自身のために書くメモで、git リポジトリごとに `~/.claude/projects/` 配下に保存されます。同じリポジトリのすべての worktree は 1 つの自動メモリディレクトリを共有します。自動メモリがオンの間は、セッション開始時に `MEMORY.md` インデックスの最初の 200 行または 25 KB が読み込まれます。自動メモリは、ユーザーが書く [CLAUDE.md](#claude-md) に対して、Claude が書く対応物です。

詳細情報: [Auto memory](https://code.claude.com/docs/ja/memory.md#auto-memory)

### Auto mode

[permission mode](#permission-mode) の一種。ユーザーの代わりに別の分類器モデルがアクションをレビューするため、Claude Code はほとんどのアクションを確認なしで実行します。明示的な ask ルールに一致するアクションについては、Claude Code は引き続き実行前に確認を求めます。分類器はスコープエスカレーション、信頼されていないインフラストラクチャ、および [prompt injection](#prompt-injection) をブロックします。

* **Claude Code v2.1.283 以降**: auto モードは、インタラクティブなターミナルセッションと VS Code セッションの [built-in starting permission mode](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in) です
* **それ以前のバージョン**: auto モードが組み込みの開始権限モードとなるのは、Pro、Max、Ultra、Team プランのみです

詳細情報: [Eliminate prompts with auto mode](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)

## B

### Background session

ターミナルが接続されていない状態でも実行を続ける[セッション](#session)。セッションから離れて、後で戻ってくることができます。`claude --bg` で開始するか、`/background` で現在のセッションをバックグラウンドに送ります。

詳細情報: [Manage multiple agents with agent view](https://code.claude.com/docs/ja/agent-view.md)

### Bare mode

`--bare` を使用すると、Claude Code はフック、スキル、カスタムコマンド、サブエージェント、MCP サーバー、自動メモリ、CLAUDE.md を読み込まずに起動します。ただし、`--add-dir` で渡したディレクトリ内のスキルは除きます。CI とスクリプト呼び出しに推奨されます。

詳細情報: [Start faster with bare mode](https://code.claude.com/docs/ja/headless.md#start-faster-with-bare-mode)

### Bundled skills

Claude Code に含まれるプロンプトベースのプレイブック。`/batch`、`/code-review`、`/debug`、`/loop` など。固定ロジックを実行する組み込みコマンドとは異なり、bundled skills は Claude に詳細なプロンプトを与え、作業をオーケストレーションさせるため、エージェントを生成し、ファイルを読み取り、コードベースに適応できます。

詳細情報: [Bundled skills](https://code.claude.com/docs/ja/skills.md#bundled-skills)

## C

### Channel

実行中のセッションにイベントをプッシュする [MCP サーバー](#mcp-model-context-protocol)で、ユーザーがターミナルから離れている間に起きた出来事に Claude が反応できるようにします。チャネルは双方向にすることができ、Claude は受信したイベントを読み取り、同じチャネルを通じて返信します。リサーチプレビューには Telegram、Discord、iMessage が含まれています。

詳細: [チャネル](https://code.claude.com/docs/ja/channels.md)

### Checkpoint

ターンを開始するプロンプトを送信するたびに作成される復元ポイントです。Claude Code は Claude が編集するファイルのスナップショットを取得するため、それらのファイルを復元できます。`Esc` を 2 回押すか `/rewind` を実行すると、コード、会話、またはその両方を以前の時点に復元したり、選択したメッセージ以降の会話の一部を要約したりできます。

チェックポイントは会話とともに保存されるため、再開したセッションでも `/rewind` でチェックポイントに戻ることができます。巻き戻しを行っても、Bash コマンドによるファイルへの変更は元に戻りません。ただし、会話の中で Claude がそのファイルに対してすでにファイル編集ツールを使用していた場合は除きます。

詳細: [チェックポイント機能](https://code.claude.com/docs/ja/checkpointing.md)

### `.claude` directory

Claude Code がプロジェクトスコープの設定（設定、フック、スキル、サブエージェント、ルール）を読み込むディレクトリです。プロジェクトではルートに `.claude/` があり、ユーザーレベルのデフォルトは `~/.claude/` にあります。

詳細: [`.claude` ディレクトリ](https://code.claude.com/docs/ja/claude-directory)

### CLAUDE.md

ユーザーが Claude 向けに記述する永続的な指示の markdown ファイルで、すべてのセッションの開始時にシステムプロンプトの後のユーザーメッセージとして読み込まれます。プロジェクトの規約、アーキテクチャに関するメモ、「常に X を行う」といったルールをここに記述します。プロジェクトルートの CLAUDE.md は[コンテキスト圧縮](#compaction)後も保持され、圧縮後にディスクから改めて読み込まれます。

CLAUDE.md は、プロジェクトスコープでは `./CLAUDE.md` または `./.claude/CLAUDE.md` に、ユーザースコープでは `~/.claude/CLAUDE.md` に、あるいは組織向けの[管理ポリシー](#managed-settings)として配置できます。検出されたすべてのファイルは互いを上書きするのではなく連結されてコンテキストに追加され、最も広いスコープから最も限定的なスコープの順に並べられます。Claude Code は CLAUDE.md の代わりにプロジェクトの [AGENTS.md](#agents-md) ファイルを読み込むこともできます。

詳細: [CLAUDE.md ファイル](https://code.claude.com/docs/ja/memory.md#claude-md-files)

### Claude Ship

チームの GitHub プルリクエストをマージ可能な状態にするのを支援する一連のエージェントで、[Code Review](https://code.claude.com/docs/ja/code-review.md)、[PR Steward](https://code.claude.com/docs/ja/pr-steward.md)、[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) で構成されます。

詳細: [Claude Ship](https://code.claude.com/docs/ja/claude-ship.md)

### Cloud session

ユーザーのマシンではなくクラウドインフラストラクチャ上で実行されるため、ノートパソコンを閉じた後も実行され続ける Claude Code セッションです。デフォルトでは Anthropic が管理するインフラストラクチャ上で実行されますが、組織が運用する[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)で実行することもできます。クラウドセッションは、claude.ai/code、Claude モバイルアプリ、**Cloud** を選択した Desktop アプリ、`claude --cloud`、または[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)から開始します。

ターミナル、IDE、または **Local** を選択した Desktop アプリでのセッションはローカルセッションです。別のデバイスからローカルセッションにアクセスするには、[Remote Control](#remote-control) を使用します。

詳細: [クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)

### Code Mode

Claude が複数の[ツール](#tool)呼び出しを 1 ステップで実行できるようにする実験的な機能です。Claude は呼び出しを行う JavaScript を記述し、Claude Code がそれをセッション内で実行します。

詳細: [Code Mode でコードからツール呼び出しを実行する](https://code.claude.com/docs/ja/code-mode.md)

### Command

プロンプトに `/name` と入力して呼び出す、再利用可能な指示です。`/clear`、`/model`、`/compact` などの組み込みコマンドはセッションを制御します。独自のコマンドを `.claude/commands/` 内のファイルとして定義することも、[プラグイン](#plugin)からインストールすることもできます。複数ステップのコマンドをパッケージ化するには、[スキル](#skill)の使用が推奨されます。

この語には無関係な用法が 2 つあります。1 つは `claude mcp add` などの `claude` CLI サブコマンドで、[CLI リファレンス](https://code.claude.com/docs/ja/cli-reference.md#cli-commands)に一覧があります。もう 1 つは stdio [MCP サーバー](#mcp-server)エントリの `command` フィールドで、サーバーを開始するために Claude Code が起動する実行ファイルを指定します。

詳細: [コマンド](https://code.claude.com/docs/ja/commands.md) · [スキル](https://code.claude.com/docs/ja/skills.md)

### Compaction

会話が[自動圧縮ウィンドウ](https://code.claude.com/docs/ja/model-config.md#context-window-and-auto-compaction)に近づいたときに、会話を自動的に要約する処理です。プロジェクトルートの CLAUDE.md と自動メモリは圧縮後も保持されますが、会話の中でのみ与えられた指示は失われる可能性があります。手動で実行するには `/compact` を実行します。`/compact focus on the API changes` のように重点を指定することもできます。

詳細: [コンテキスト圧縮後も保持されるもの](https://code.claude.com/docs/ja/context-window.md#what-survives-compaction) · [コンテキストがいっぱいになったとき](https://code.claude.com/docs/ja/how-claude-code-works.md#when-context-fills-up) · [アイドル状態のままにした会話を Claude Code が圧縮するタイミング](https://code.claude.com/docs/ja/settings-reference.md#idlecompaction)

### Connector

Claude Code で設定するのではなく、claude.ai アカウントに追加された [MCP サーバー](#mcp-server)です。そのアカウントで Claude Code にサインインすると、ローカルで追加したサーバーとともにコネクタが `/mcp` に表示されます。組織はコネクタをプロビジョニングし、ツールごとの制御を設定することもできます。

詳細: [claude.ai の MCP サーバーを使用する](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)

### Context window

セッションの作業メモリで、会話履歴、ファイルの内容、コマンド出力、CLAUDE.md、自動メモリ、読み込まれたスキル、システム指示を保持します。作業を進めるにつれてコンテキストが埋まっていき、やがて[コンテキスト圧縮](#compaction)によって要約されます。何が容量を使用しているかを確認するには、`/context` を実行します。基盤となるモデルの概念については、[プラットフォーム用語集](https://platform.claude.com/docs/en/about-claude/glossary#context-window)を参照してください。

詳細: [コンテキストウィンドウを確認する](https://code.claude.com/docs/ja/context-window.md)

## D

### Dispatch

スマートフォンから送信したタスクをもとに、Desktop アプリで Claude Code セッションを開始していた提供終了済みの機能。

詳細情報: [Sessions from Dispatch](https://code.claude.com/docs/ja/desktop.md#sessions-from-dispatch)

### 動的ワークフロー

コードベース全体の監査や大規模な移行などの作業のために、多数の[サブエージェント](#subagent)を同時に実行するスクリプト。Claude は説明したタスクに合わせてスクリプトを作成し、ユーザーが作業を続けている間、スクリプトはバックグラウンドで実行されます。

詳細情報: [動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)

## E

### Effort level

各ステップで適応的推論を行うかどうか、またどの程度行うかをモデルが決定できるようにする設定です。より高い努力はより多くの思考トークンとより深い推論を意味し、より低い努力はより速く、より安価です。Effort は Fable モデル、Opus 4.6 以降、Sonnet 4.6 以降、および Haiku 5.5 でサポートされています。

詳細情報: [Adjust effort level](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)

### Extended thinking

モデルが応答する前に実行するステップバイステップの推論です。[effort レベル](#effort-level) で調整するか、固定の思考予算を持つモデルでは `MAX_THINKING_TOKENS` で思考トークンの上限を設定できます。

詳細情報: [Use extended thinking](https://code.claude.com/docs/ja/model-config.md#extended-thinking)

## F

### Fork

これまでの会話のコピーで、別の作業を引き受けます。フォークは、結果を会話に返す[サブエージェント](#subagent)として実行することも、別の[セッション](#session)として実行することもできます。

詳細情報：[現在の会話をフォークする](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation) · [セッションをバックグラウンドに送信またはコピーする](https://code.claude.com/docs/ja/agent-view.md#from-inside-a-session)

### Frontmatter

Markdown ファイルの最上部にある YAML 設定ブロックで、開始の `---` 行と終了の `---` 行の間に配置されます。Skills、subagents、output styles、および rules は、それぞれ frontmatter から設定を読み込みます。例えば、skill の `description` や subagent の `tools` などであり、終了の `---` の後のすべてを指示として扱います。開始の `---` はファイルの最初の行である必要があります。各ファイルタイプは独自のフィールドセットを受け入れます。

詳細情報：[Skill frontmatter](https://code.claude.com/docs/ja/skills.md#frontmatter-reference)、[Subagent frontmatter](https://code.claude.com/docs/ja/sub-agents.md#supported-frontmatter-fields)、[Output style frontmatter](https://code.claude.com/docs/ja/output-styles.md#frontmatter)、[Rule frontmatter](https://code.claude.com/docs/ja/memory.md#rules-frontmatter-reference)

## H

### Hook

Claude Code のライフサイクルの特定のポイント（ツール実行前、ファイル編集後、セッション開始時など）で自動的に実行されるユーザー定義ハンドラー。ハンドラーはシェルコマンド、HTTP エンドポイント、MCP ツール、LLM プロンプト、または subagent にできます。Hooks は決定論的です。モデルの裁量ではなく、固定ライフサイクルポイントで発火します。

フック設定には 3 つのレベルがあります:

* **Hook event**: ライフサイクルポイント
* **Matcher**: どのイベントがそれを発火させるかをフィルタリング
* **Hook handler**: 実行内容

詳細情報: [Get started with hooks](https://code.claude.com/docs/ja/hooks-guide.md) · [Hooks reference](https://code.claude.com/docs/ja/hooks.md)

## M

### Managed settings

IT または DevOps によって組織全体で実施される設定。Anthropic のサーバーから管理コンソール経由で配信されるか、`~/.claude` の外の OS レベルパスにデバイスにデプロイされます。ユーザーおよびプロジェクト設定は managed settings をオーバーライドすることはできません。サーバー管理配信は[対象となる構成](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)に適用されます。[セキュリティに関する考慮事項](https://code.claude.com/docs/ja/server-managed-settings.md#security-considerations)を参照してください。セキュリティポリシー、コンプライアンス要件、またはフリート全体の標準化されたツールに使用します。

詳細情報: [Server-managed settings](https://code.claude.com/docs/ja/server-managed-settings.md) · [Settings files](https://code.claude.com/docs/ja/settings.md#where-settings-live)

### MCP (Model Context Protocol)

AI ツールを外部データソースとサービスに接続するためのオープン標準。MCP サーバーは Claude に Slack、Jira、データベース、ブラウザ、および数百の他の統合用の新しいツールを提供します。プロトコル自体については、[プラットフォーム用語集](https://platform.claude.com/docs/ja/about-claude/glossary#mcp-model-context-protocol)を参照してください。

詳細情報: [Model Context Protocol](https://code.claude.com/docs/ja/mcp.md)

### MCP server

Claude に [MCP](#mcp-model-context-protocol) 経由でツール、プロンプト、またはリソースを提供するプログラム。`claude mcp add` を使用して、`.mcp.json` で、[plugin](#plugin) を通じて、または claude.ai [connector](#connector) としてサーバーを追加します。ローカル stdio サーバーは Claude Code がその構成の `command` および `args` フィールドから開始するプロセスとして実行されます。これはプロンプトで入力する [commands](#command) とは関係ありません。

詳細情報: [Model Context Protocol](https://code.claude.com/docs/ja/mcp.md)

### MCP Tool Search

コンテキスト節約メカニズム。MCP ツールスキーマを必要になるまで遅延させます。スタートアップ時にはツール名とサーバー命令のみがロードされます。Claude は特定のツールを使用することを決定したときにオンデマンドで完全なスキーマを取得します。これにより、アイドル MCP servers がコンテキストをあまり消費しないようにします。

詳細情報: [Scale with MCP Tool Search](https://code.claude.com/docs/ja/mcp.md#scale-with-mcp-tool-search)

### Mod

会話の横にペインを追加するなど、Claude Code の外観と動作を変更する[プラグイン](#plugin)。mod は JavaScript または TypeScript のイベントハンドラーで構成されます。

詳細情報: [mod の概要](https://code.claude.com/docs/ja/plugins/mods/overview.md)

## N

### Non-interactive mode

単一のプロンプトを実行して対話プロンプトなしで終了するモード。`-p` または `--print` で呼び出されます。CI、スクリプト、パイピングに使用されます。`--no-session-persistence` を渡さない限り、実行は再開可能なセッションとして保存されます。[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) は Python および TypeScript の同等物です。以前は headless mode と呼ばれていました。

詳細情報: [Run Claude Code programmatically](https://code.claude.com/docs/ja/headless.md)

## O

### Output style

Claude Code が Claude に与える指示を変更して、応答動作、トーン、または形式を設定する設定です。プロジェクトコンテキストを Claude Code のデフォルト指示と一緒に追加する [CLAUDE.md](#claude-md) とは異なり、カスタム出力スタイルは独自の指示を追加し、デフォルトのソフトウェアエンジニアリング指示を省くことができます。

詳細情報: [Output styles](https://code.claude.com/docs/ja/output-styles.md)

## P

### Permission mode

セッションのベースライン承認動作。CLI で `Shift+Tab` でサイクルするか、VS Code、Desktop、claude.ai のモードセレクターを使用します。利用可能なモードは `default`、`acceptEdits`、`plan`、`auto`、`dontAsk`、`bypassPermissions` です。

`default` モードは CLI および VS Code と JetBrains 拡張機能では Manual とラベル付けされており、Claude Code は値の `manual` をエイリアスとして受け入れます。

詳細情報: [Permission mode を選択する](https://code.claude.com/docs/ja/permission-modes.md)

### Permission rule

ツール名と引数パターンに基づいてツール呼び出しを許可、質問、または拒否する設定エントリ。ルールは deny→ask→allow で評価され、最初にマッチしたものが優先されます。Permission rules は、より広い [permission mode](#permission-mode) の上に層状化された細粒度制御です。

詳細情報: [権限を設定する](https://code.claude.com/docs/ja/permissions.md)

### Plan mode

Claude が調査を行い、変更を提案する [権限モード](#permission-mode)。読み取り、検索、探索コマンドの実行を行い、作業を開始する前に承認用の計画を提示します。`/plan` を入力するか、`Shift+Tab` を押して plan モードに入ります。

詳細情報: [編集前に分析する（plan mode）](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)

### Plugin

skills、hooks、subagents、MCP servers のバンドル。単一のインストール可能なユニットとしてパッケージ化されます。Plugin skills は `plugin-name:skill-name` として名前空間化されるため、複数のプラグインが共存できます。[マーケットプレイス](#plugin-marketplace) を通じてチーム全体にプラグインを配布します。

詳細情報: [Plugins](https://code.claude.com/docs/ja/plugins/overview.md)

### Plugin marketplace

[プラグイン](#plugin) と、それぞれの取得先を一覧表示するカタログ。マーケットプレイスを一度追加すると、そこから名前を指定してプラグインをインストールできます。

詳細情報: [マーケットプレイスからプラグインを取得する](https://code.claude.com/docs/ja/plugins/overview.md#get-plugins-from-a-marketplace)

### Projects

Claude が 1 つの継続中の会話から、関連する一連の作業を調整する機能。Claude は各タスクを、スレッドと呼ばれる個別の [セッション](#session) で実行します。Projects はパブリックベータ版です。

詳細情報: [Projects で Claude に継続的な作業を調整させる](https://code.claude.com/docs/ja/claude-projects.md)

### Prompt injection

ファイル、ウェブページ、またはツール結果に埋め込まれた敵対的な指示で、ユーザーが求めていないアクションへ Claude を誘導しようとするもの。Claude Code の防御には、権限システム、コマンドインジェクション検出、信頼検証が含まれます。[auto モード](#auto-mode) では、サーバー側のプローブがツール結果をスキャンして疑わしいコンテンツを検出し、分類器がアクションをレビューします。

詳細情報: [Prompt injection から保護する](https://code.claude.com/docs/ja/security.md#protect-against-prompt-injection)

## R

### Remote Control

ローカル Claude Code セッションをスマートフォンまたはブラウザから claude.ai 経由で続行する方法です。コード実行とファイルはマシンに留まります。インターフェースはリモートです。クラウドサンドボックスで実行される [cloud session](https://code.claude.com/docs/ja/claude-code-on-the-web.md) とは異なります。

詳細情報: [Remote Control](https://code.claude.com/docs/ja/remote-control.md)

### Rules

`.claude/rules/` 内のモジュール化された指示ファイルで、CLAUDE.md と一緒にロードされます。ルールは YAML フロントマターの `paths:` でパススコープを設定できます。これにより、Claude が一致するファイルを読み取る、書き込む、または編集するときにのみロードされ、関連するまではコンテキストを軽量に保てます。

詳細情報: [Organize rules with `.claude/rules/`](https://code.claude.com/docs/ja/memory#organize-rules-with-claude/rules/)

## S

### Sandboxing

Bash ツールの OS レベルのファイルシステムおよびネットワーク分離。コマンドは事前に定義した境界内で実行されます。Sandboxing は [permission rules](#permission-rule) とは別のレイヤーです。

詳細情報: [Sandboxing](https://code.claude.com/docs/ja/sandboxing.md)

### Scheduled task

定期的な間隔で実行される、または設定した時刻に 1 回実行されるなど、自動的に実行されるプロンプト。スケジュールタスクは実行される場所によって異なります:

* **[Cloud scheduled task](https://code.claude.com/docs/ja/routines.md)**: [cloud session](#cloud-session) として実行されます
* **[Desktop scheduled task](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md)**: Desktop アプリを通じてユーザーのマシン上で実行されます
* **[Session-scoped scheduled task](https://code.claude.com/docs/ja/scheduled-tasks.md)**: 開いているセッション内で実行されます（たとえば `/loop` を使用）

詳細情報: [Compare scheduling options](https://code.claude.com/docs/ja/scheduled-tasks.md#compare-scheduling-options)

### Session

現在のディレクトリに関連付けられた会話。独自の独立した [context window](#context-window) を持ちます。セッションは `claude -c` で再開でき、`--fork-session` でフォークして履歴を新しいセッション ID の下に保存でき、またはターミナル全体で並列実行できます。`/clear` を実行すると新しいセッションが開始されます。前のセッションは保存されたままで、`/resume` を通じて利用可能です。各セッションのトランスクリプトは `~/.claude/projects/` に保存されます。

詳細情報: [Work with sessions](https://code.claude.com/docs/ja/how-claude-code-works.md#work-with-sessions)

### Settings layers

Claude Code が設定を読み取る階層。優先順位の高い順に、[managed policy](#managed-settings)、`--settings` フラグで渡す設定、`.claude/settings.local.json` のローカル設定、`.claude/settings.json` のプロジェクト設定、`~/.claude/settings.json` のユーザー設定のレイヤーがあります。`permissions.allow` などのほとんどのリストは、[ファイル間でマージされます](https://code.claude.com/docs/ja/settings.md#lists-merge-instead-of-overriding)。[Settings precedence](https://code.claude.com/docs/ja/settings.md#settings-precedence) を参照してください。

詳細情報: [Settings files](https://code.claude.com/docs/ja/settings.md#where-settings-live)

### Skill

指示、知識、またはワークフローを含む `SKILL.md` ファイル。Claude はそれをツールキットに追加します。Claude は関連する場合に自動的にスキルをロードします。また、`/skill-name` で直接呼び出すこともできます。Skills は Agent Skills オープン標準に従います。Claude Code はそれを呼び出し制御と subagent 実行で拡張します。

Skills は custom commands の推奨される後継者です。`.claude/commands/deploy.md` のファイルと `.claude/skills/deploy/SKILL.md` のファイルの両方が `/deploy` を作成し、同じように機能します。既存のコマンドファイルは引き続き機能します。

詳細情報: [Extend Claude with skills](https://code.claude.com/docs/ja/skills.md)

### Subagent

独自のコンテキストウィンドウで、カスタムシステムプロンプト、特定のツールアクセス、およびユーザーの権限ルールを使用して実行される特化した AI アシスタント。委任されたタスクで機能し、メイン会話に要約を返します。大規模な探索をプライマリコンテキストから除外するか、並列研究を実行するためにサブエージェントを使用します。サブエージェントは、それを生成したセッション内に留まります。別々のセッション間で調査結果を渡すには、[cross-session messaging](https://code.claude.com/docs/ja/cross-session-messaging.md) を使用してください。

組み込み subagents には Explore、Plan、汎用があります。

詳細情報: [Create custom subagents](https://code.claude.com/docs/ja/sub-agents.md)

### Surface

Claude Code にアクセスする任意の場所: CLI、VS Code、JetBrains、Desktop、または claude.ai。すべてのサーフェスは同じエンジンを共有します。マシン上のセッションはローカルの CLAUDE.md、設定、スキルを読み取ります。[cloud sessions](https://code.claude.com/docs/ja/cloud-environments.md#what-carries-over-from-your-setup) はリポジトリの新しいクローンから開始され、マシン上の `~/.claude/` を読み取りません。Slack と Chrome 拡張機能は、サーフェス自体ではなくサーフェスに接続する統合です。

詳細情報: [Platforms and integrations](https://code.claude.com/docs/ja/platforms.md)

### System prompt

Claude Code がすべてのリクエストで会話の前に送信する指示。Claude がツールをどのように使用するか、安全に動作する方法、および応答をどのようにフォーマットするかについて説明します。`--append-system-prompt` でシステムプロンプトに追加するか、`--system-prompt` で置き換えることができます。システムプロンプトは [prompt cache](https://code.claude.com/docs/ja/prompt-caching.md#how-the-cache-is-organized) の最初のレイヤーです。

[CLAUDE.md](#claude-md) ファイルと [output style](#output-style) の指示はシステムプロンプトの一部ではありません。Claude Code はそれらを会話で [system reminder](#system-reminder) として配信します。

詳細情報: [System prompt flags](https://code.claude.com/docs/ja/cli-reference.md#system-prompt-flags)

### System reminder

Claude Code が [harness](#agentic-harness) として会話に追加するメッセージ。Claude に文脈を提供します。システムリマインダーは自分で送信しません。Claude Code はセッションの実行中にそれらを挿入します。たとえば、セッションが開始されるときやフックがテキストを返すときです。Claude はそれらをメッセージと一緒に読みます。以下のすべてがシステムリマインダーとして Claude に到達します:

* [CLAUDE.md](#claude-md) ファイル
* [output style](#output-style) の指示
* [hook](#hook) が `additionalContext` として返すテキスト
* 利用可能な [skills](#skill) のリスト
* Claude が以前に編集したファイルがその後ディスク上で変更されたというメモ
* コミットおよびプルリクエストの属性行

ログに記録された API リクエストでは、システムリマインダーはユーザーメッセージ内の `<system-reminder>` タグでラップされるか、一部のモデルでは `system` ロールを持つ別のメッセージとして表示されます。

詳細情報: [Context Claude Code adds outside the system prompt](https://code.claude.com/docs/ja/agent-sdk/modifying-system-prompts.md#context-claude-code-adds-outside-the-system-prompt)

## T

### Teleport

コマンド `/teleport`。クラウド Claude Code セッションをローカルターミナルにプルします。逆方向は `--cloud` です。ローカルタスクをクラウドで実行するために送信します。

詳細情報: [ターミナルでクラウドセッションを続行する](https://code.claude.com/docs/ja/claude-code-on-the-web.md#from-cloud-to-terminal)

### Tool

Claude が実行できるアクション: ファイルを読み取る、コードを編集する、シェルコマンドを実行する、web を検索する、subagent を生成する。Tools は Claude Code を agentic にするものです。それらなしでは、Claude はテキストのみで応答できます。各ツール使用は、[agentic loop](#agentic-loop) での Claude の次の決定に情報を提供する結果を返します。

詳細情報: [Tools available to Claude](https://code.claude.com/docs/ja/tools-reference.md)

### Transcript

[session](#session) の保存されたレコード。会話はあなたと Claude が交換するもの。トランスクリプトはその会話をファイルとして保存したもので、デフォルトでは `~/.claude/projects/<project>/<session-id>.jsonl` に保存されます。Claude Code は再開時にファイルを読み込み直します。これにより、セッション終了後も会話が続きます。同じ会話の画面上のビューについては、[transcript viewer](https://code.claude.com/docs/ja/interactive-mode.md#transcript-viewer) を参照してください。

詳細情報: [トランスクリプトの保存場所](https://code.claude.com/docs/ja/sessions.md#where-transcripts-are-stored)

### Turn

Claude が [session](#session) 内で行う 1 つの完全な応答です。Turn は、メッセージを送信するときに開始され、Claude が応答を終了するときに終了します。その間に任意の数の [tool](#tool) 呼び出しがあります。[Stop hooks](#hook) は各 turn の終了時に発火します。セッションは多くの turn で構成され、[agentic loop](#agentic-loop) は 1 つの内部で何が起こるかを説明します。

詳細情報: [How Claude Code works](https://code.claude.com/docs/ja/how-claude-code-works.md#the-agentic-loop)

## U

### Ultracode

セッション内の実質的なタスクごとに Claude に[動的ワークフロー](#dynamic-workflow)を計画させる設定です。`/effort ultracode` でオンにします。オンにしている間、リクエストはより多くのトークンを使用します。

詳細：[ultracode で Claude に判断を任せる](https://code.claude.com/docs/ja/workflows.md#let-claude-decide-with-ultracode) · [プロンプトでワークフローを依頼する](https://code.claude.com/docs/ja/workflows.md#ask-for-a-workflow-in-your-prompt)

## V

### Verification loop

もっともらしく見える結果をそのまま受け入れるのではなく、作業が実際に完了したことをセッションが確認する方法です。テストスイート、ビルド、スクリーンショット比較など、Claude が実行できるチェックを提供すると、Claude は 1 回の試行で停止せず、チェックが成功するまで反復します。検証ループは [`/goal`](https://code.claude.com/docs/ja/goal)、無人実行、および[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)の前提条件です。検証ループがなければ、エージェントが完了したかどうかを判断するのはエージェント自身だけになります。

詳細情報: [Claude に実行できるチェックを提供する](https://code.claude.com/docs/ja/best-practices.md#give-claude-a-check-to-run)

## W

### Workspace trust

[ワークスペースの信頼ダイアログ](https://code.claude.com/docs/ja/security.md#additional-safeguards)でディレクトリに与える承認。ディレクトリを信頼するまで、Claude Code はそのリポジトリが提供するコンテンツの一部（`.claude/settings.json` のプロジェクトの許可ルールやマーケットプレイスなど）を保留します。Claude Code が何を保留するか、また `-p` セッションがダイアログなしで何を実行するかについては、[フォルダを信頼する前に実行されるもの](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder)を参照してください。

詳細情報: [プロジェクトの許可ルールとワークスペースの信頼](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)

### Worktree isolation

Claude を `.claude/worktrees/` の別の git worktree で実行する分離モード。`-w` フラグまたはサブエージェント設定の `isolation: worktree` で有効にされます。変更は別のディレクトリの別のブランチに留まるため、並列エージェントはそれぞれ自分用のファイルのコピーを編集します。

詳細情報: [git worktrees を使用した並列セッションの実行](https://code.claude.com/docs/ja/worktrees.md)

***

## 非推奨および名前変更された用語

これらの用語は古いドキュメント、ブログ投稿、コミュニティコンテンツに表示されます。このサイトを検索するときは現在の名前を使用してください。

| 古い用語 | 現在の呼び方 | 注記 |
| - | - | - |
| Headless mode | [Non-interactive mode](#non-interactive-mode) | 同じ `-p` フラグ、同じ動作 |
| Web session、およびクラウドセッション全般の名称としての「Claude Code on the web」 | [Cloud session](#cloud-session) | 「Claude Code on the web」は現在、claude.ai/code のブラウザサーフェスのみを指します |
| Custom commands | [Skills](#skill) | `.claude/commands/` ファイルは引き続き機能 |
| Slash commands | Commands | 製品内の文言から「Slash」を削除 |
| Routines | [Cloud scheduled tasks](https://code.claude.com/docs/ja/routines.md) | `/routines` は `/schedule` のエイリアス |
| Extra usage | [Usage credits](https://code.claude.com/docs/ja/costs.md#add-usage-credits-to-your-subscription) | コマンドは `/usage-credits` |
| サブエージェントを起動していた `Task` ツール | [Agent tool](https://code.claude.com/docs/ja/tools-reference.md#agent-tool-behavior) | 設定やエージェント定義内の `Task(...)` は引き続き機能 |
