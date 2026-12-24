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

# Claude Code の仕組み

> エージェント型ループ、組み込みツール、Claude Code がプロジェクトとどのように相互作用するかを理解します。

Claude Code はターミナルで実行されるエージェント型アシスタントです。コーディングに優れていますが、コマンドラインからできることなら何でも支援できます。ドキュメント作成、ビルド実行、ファイル検索、トピック調査など、様々なタスクに対応します。

このガイドでは、コアアーキテクチャ、組み込み機能、および [Claude Code を効果的に使用するためのヒント](#work-effectively-with-claude-code) について説明します。ステップバイステップのウォークスルーについては、[一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md) を参照してください。スキル、MCP、フックなどの拡張機能については、[Claude Code を拡張する](https://code.claude.com/docs/ja/features-overview.md) を参照してください。

## エージェント型ループ

Claude にタスクを与えると、Claude は**コンテキストの収集**、**アクションの実行**、**結果の検証**という 3 つのフェーズを経て作業を進めます。これらのフェーズは互いに重なり合っています。Claude は全体を通してツールを使用します。たとえば、コードを理解するためにファイルを検索したり、変更を加えるために編集したり、作業を確認するためにテストを実行したりします。

![エージェント型ループの図：プロンプトを起点に、Claude がコンテキストを収集し、アクションを実行し、結果を検証し、タスクが完了するまでこれを繰り返します。ユーザーはいつでも割り込むことができます。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/agentic-loop.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=dfb74e217ab2560761b3813e66d2998f)

このループは依頼内容に応じて変化します。コードベースに関する質問であれば、コンテキストの収集だけで済む場合があります。バグ修正では 3 つのフェーズすべてを繰り返し循環します。リファクタリングでは広範な検証が必要になる場合があります。Claude は前のステップで得た情報をもとに各ステップで何が必要かを判断し、数十ものアクションを連鎖させながら、途中で軌道修正を行います。

ユーザーもこのループの一部です。任意の時点で中断して Claude を別の方向に導いたり、追加のコンテキストを提供したり、別のアプローチを試すよう求めたりできます。

エージェント型ループは、推論を行う[モデル](#models)と、行動を行う[ツール](#tools)という 2 つのコンポーネントによって動作しています。Claude Code はモデルを取り巻くレイヤーであり、ツールを提供し、モデルが参照するコンテキストを管理します。この周囲のレイヤーこそが、エージェント型ハーネスという用語が指すものです。

### モデル

Claude Code は [Claude モデル](https://platform.claude.com/docs/en/models/overview)を使用して、コードを理解し、タスクについて推論します。Claude はあらゆる言語のコードを読み、コンポーネント同士がどのようにつながっているかを理解し、目標を達成するために何を変更する必要があるかを判断できます。複雑なタスクでは、作業をステップに分割して実行し、その過程で得た情報に基づいて調整します。

このガイドで「Claude が選択する」や「Claude が判断する」と記載している場合、それは Claude モデルを指しています。モデルを変更または設定するには、[モデル設定](https://code.claude.com/docs/ja/model-config.md)を参照してください。

### ツール

ツールは Claude Code をエージェント型にするものです。ツールがなければ、Claude はテキストで応答することしかできません。ツールがあれば、Claude は行動できます。コードを読み、ファイルを編集し、コマンドを実行し、Web を検索し、外部サービスとやり取りします。各ツールの使用によって返される情報はループにフィードバックされ、Claude の次の判断に活かされます。

組み込みツールは一般に 5 つのカテゴリに分類され、それぞれが異なる種類の行動能力を表しています。

| カテゴリ | Claude ができること |
| - | - |
| **ファイル操作** | ファイルの読み取り、コードの編集、新規ファイルの作成、名前の変更と再編成 |
| **検索** | パターンによるファイルの検索、正規表現によるコンテンツの検索、コードベースの探索 |
| **実行** | シェルコマンドの実行、サーバーの起動、テストの実行、git の使用 |
| **Web** | Web の検索、ドキュメントの取得、エラーメッセージの調査 |
| **コードインテリジェンス** | 編集後の型エラーや警告の確認、定義へのジャンプ、参照の検索（[コードインテリジェンスプラグイン](https://code.claude.com/docs/ja/plugins/code-intelligence.md)が必要） |

これらが主要な機能です。Claude には、サブエージェントの生成、ユーザーへの質問、その他のオーケストレーションタスクのためのツールもあります。完全な一覧については、[Claude で利用可能なツール](https://code.claude.com/docs/ja/tools-reference.md)を参照してください。

Claude は、プロンプトと作業の途中で得た情報に基づいて、使用するツールを選択します。「失敗しているテストを修正して」と指示すると、Claude は次のように動作する場合があります。

1. テストスイートを実行して、何が失敗しているかを確認する
2. エラー出力を読む
3. 関連するソースファイルを検索する
4. それらのファイルを読んでコードを理解する
5. ファイルを編集して問題を修正する
6. テストを再度実行して検証する

各ツールの使用によって Claude は新しい情報を得て、それが次のステップに活かされます。これがエージェント型ループの実際の動作です。

**基本機能の拡張：** 組み込みツールは基盤です。[スキル](https://code.claude.com/docs/ja/skills.md)で Claude の知識を拡張し、[MCP](https://code.claude.com/docs/ja/mcp.md) で外部サービスに接続し、[フック](https://code.claude.com/docs/ja/hooks.md)でワークフローを自動化し、[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)にタスクを任せることができます。これらの拡張機能は、コアとなるエージェント型ループの上に重なるレイヤーを形成します。ニーズに合った拡張機能の選び方については、[Claude Code を拡張する](https://code.claude.com/docs/ja/features-overview.md)を参照してください。

## Claude がアクセスできるもの

ディレクトリで `claude` を実行すると、Claude Code は以下にアクセスできるようになります。

* **プロジェクト。** ディレクトリとサブディレクトリ内のファイル、および [権限モード](https://code.claude.com/docs/ja/permission-modes.md) に応じて他の場所にあるファイル。
* **ターミナル。** ユーザーが実行できるあらゆるコマンド：ビルドツール、git、パッケージマネージャー、システムユーティリティ、スクリプト。コマンドラインからできることは、Claude にもできます。
* **git の状態。** 現在のブランチ、コミットされていない変更、最近のコミット履歴。
* **[CLAUDE.md](https://code.claude.com/docs/ja/memory.md)。** プロジェクト固有の指示、規約、Claude が毎回のセッションで知っておくべきコンテキストを保存するマークダウンファイル。リポジトリに他のコーディングエージェント用の AGENTS.md がある場合、Claude は CLAUDE.md の代わりに [それを読むことができます](https://code.claude.com/docs/ja/memory.md#agents-md)。
* **[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)。** 作業中に Claude が自動的に保存する学習。設定など。自動メモリが有効な間は、MEMORY.md の最初の 200 行または 25KB のいずれか先に達した方が、セッションの開始時に読み込まれます。
* **設定した拡張機能。** 外部サービス用の [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)、ワークフロー用の [スキル](https://code.claude.com/docs/ja/skills.md)、作業の委任用の [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)、ブラウザ操作用の [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md)。

Claude はプロジェクト全体を把握しているため、プロジェクト全体にわたって作業できます。Claude に「認証のバグを修正して」と依頼すると、Claude は関連ファイルを検索し、複数のファイルを読んでコンテキストを理解し、それらのファイルにわたって連携した編集を行い、テストを実行して修正を検証し、依頼があれば変更をコミットします。これは、現在のファイルしか見ないインラインのコードアシスタントとは異なる点です。

## 環境とインターフェース

実行環境とは、Claude がファイルを編集しコマンドを実行するマシンです。インターフェースとは、ターミナルやデスクトップアプリなど、Claude にプロンプトを送信してその作業を確認する場所です。

### 実行環境

Claude Code は次の環境で動作し、コードが実行される場所についてそれぞれ異なるトレードオフがあります。

| 環境 | コードが実行される場所 | ユースケース |
| - | - | - |
| **ローカル** | 自分のマシン | デフォルト。ファイル、ツール、環境にフルアクセスできます |
| **クラウド** | Anthropic が管理する VM、または組織が運用する[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments) | タスクをオフロードしたり、ローカルにないリポジトリで作業したりできます |
| **SSH** | 開発用マシンや自分の VM など、SSH でログインできるリモートマシン | デスクトップアプリから [SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)で、そのマシン上のコードを操作できます |
| **Remote Control** | ブラウザから操作する自分のマシン | 実行とファイルをローカルに保ったまま Web UI を使用できます |

### インターフェース

Claude Code には、ターミナル、[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)、[IDE 拡張機能](https://code.claude.com/docs/ja/vs-code.md)、[claude.ai/code](https://claude.ai/code)、[Remote Control](https://code.claude.com/docs/ja/remote-control.md)、[CI/CD パイプライン](https://code.claude.com/docs/ja/github-actions.md) を通じてアクセスできます。一覧については、[Claude Code をどこでも使用する](https://code.claude.com/docs/ja/overview.md#use-claude-code-everywhere) を参照してください。

## セッションで作業する

Claude Code は作業中にローカルで会話を保存します。各メッセージ、ツール使用、結果は `~/.claude/projects/` の下のプレーンテキスト JSONL ファイルに書き込まれ、[巻き戻し](#undo-changes-with-checkpoints)、[再開、フォーク](#resume-or-fork-sessions) セッションが可能になります。Claude Code は、Claude が編集するファイルのスナップショットも作成します。パス、保持期間、このデータをクリアする方法については、[`~/.claude` のアプリケーションデータ](https://code.claude.com/docs/ja/claude-directory#application-data) を参照してください。

**セッションは互いに独立しています。** 新しいセッションはそれぞれ、以前のセッションの会話履歴を持たない新しいコンテキストウィンドウで開始されます。Claude は[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)を使用してセッションをまたいで学習内容を保持できます。また、ユーザーは独自の永続的な指示を [CLAUDE.md](https://code.claude.com/docs/ja/memory.md) に追加できます。

### ブランチ間で作業する

Claude Code の各会話は、現在のディレクトリに紐づいたセッションです。`/resume` ピッカーには、デフォルトで現在の worktree のセッションが表示され、キーボードショートカットを使って一覧を他の worktree やプロジェクトに広げることができます。ピッカーのショートカットの全一覧と名前解決の仕組みについては、[セッションを管理する](https://code.claude.com/docs/ja/sessions.md#use-the-session-picker)を参照してください。

Claude は現在のブランチのファイルを見ます。ブランチを切り替えると、Claude は新しいブランチのファイルを見ますが、会話履歴は同じままです。

セッションはディレクトリに紐づいているため、個々のブランチごとに別々のディレクトリを作成する [git worktree](https://code.claude.com/docs/ja/worktrees.md) を使えば、複数の Claude セッションを並行して実行できます。

### セッションを再開またはフォークする

`claude --continue` または `claude --resume` でセッションを再開すると、同じセッション ID のままセッションが再び開かれ、新しいメッセージは既存の会話に追加されます。`--fork-session` または `/branch` でフォークすると、履歴が新しいセッション ID にコピーされ、元のセッションは変更されません。

![セッションの継続性を示す図：再開は同じセッションを継続し、フォークは新しい ID を持つ新しい分岐を作成します。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/session-continuity.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=958e2fd66c1ea78c8f6f0c3125ffe986)

再開用のフラグ、`/resume` ピッカー、名前の付け方、同じセッションを 2 つのターミナルで開いた場合の動作については、[セッションを管理する](https://code.claude.com/docs/ja/sessions.md)を参照してください。

### コンテキストウィンドウ

Claude のコンテキストウィンドウには、会話履歴、ファイルの内容、コマンドの出力、[CLAUDE.md](https://code.claude.com/docs/ja/memory.md)、[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)、読み込まれたスキル、システム指示が保持されます。作業を進めるにつれて、コンテキストは埋まっていきます。Claude は自動的にコンテキストを圧縮しますが、会話の初期に出した指示が失われることがあります。永続的なルールは CLAUDE.md に記述し、`/context` を実行して何が容量を使用しているかを確認してください。

何がいつ読み込まれるかをインタラクティブに確認するには、[コンテキストウィンドウを探索する](https://code.claude.com/docs/ja/context-window.md)を参照してください。

#### コンテキスト Claude Code が独自に追加するもの

コミットに `Co-Authored-By` トレーラーを追加するなど、自分で書いていないルールに Claude が従っている場合、そのルールは[システムリマインダー](https://code.claude.com/docs/ja/glossary.md#system-reminder)に由来している可能性があります。作業中、Claude Code はユーザーのメッセージと並べて独自のコンテキストを会話に追加します：

* CLAUDE.md ファイル
* [出力スタイル](https://code.claude.com/docs/ja/output-styles.md)の指示
* Claude が以前に編集したファイルがその後ディスク上で変更されたことを示すメモ
* コミットとプルリクエストの帰属表示行

帰属表示行を変更または削除するには、[`attribution`](https://code.claude.com/docs/ja/settings-reference#attribution) を設定します。Claude Code に組み込まれたコミットとプルリクエストの指示を削除するには、[`includeGitInstructions`](https://code.claude.com/docs/ja/settings-reference#includegitinstructions) を `false` に設定します。その他のスイッチについては、[エージェントが置き換えるコンテキストをオフにする](https://code.claude.com/docs/ja/agent-sdk/modifying-system-prompts.md#turn-off-the-context-your-agent-replaces)を参照してください。

#### コンテキストが満杯になったとき

Claude Code は [自動圧縮のウィンドウ](https://code.claude.com/docs/ja/model-config.md#context-window-and-auto-compaction) に近づくと、自動的にコンテキストを管理します。会話を要約に圧縮します。要約にはリクエストと主要なコードスニペットが保持されますが、会話の早い段階からの詳細な指示は失われる可能性があります。永続的なルールを CLAUDE.md に入れてください。

コンテキスト圧縮中に保持される内容を制御するには、CLAUDE.md に「Compact Instructions」セクションを追加するか、フォーカスを指定して `/compact` を実行します（`/compact focus on the API changes` など）。

単一のファイルまたはツール出力が非常に大きく、要約のたびにコンテキストがすぐにいっぱいになる場合、Claude Code は数回試行した後に自動圧縮を停止し、ループする代わりにエラーを表示します。復旧手順については、[自動圧縮がスラッシングエラーで停止する](https://code.claude.com/docs/ja/troubleshooting.md#auto-compaction-stops-with-a-thrashing-error)を参照してください。

`/context` を実行すると、何が容量を使用しているかを確認できます。MCP ツール定義はデフォルトで遅延され、[ツール検索](https://code.claude.com/docs/ja/mcp.md#scale-with-mcp-tool-search)を介してオンデマンドで読み込まれるため、Claude が特定のツールを使用するまでは、ツール名とサーバーの指示のみがコンテキストを消費します。

#### スキルとサブエージェントでコンテキストを管理する

コンテキスト圧縮以外にも、他の機能を使用してコンテキストに読み込まれる内容を制御できます。

[スキル](https://code.claude.com/docs/ja/skills.md)は必要に応じて読み込まれます。Claude はセッション開始時にスキルの説明を確認しますが、完全な内容はスキルが使用されたときにのみ読み込まれます。手動で呼び出すスキルの場合は、`disable-model-invocation: true` を設定すると、必要になるまで説明をコンテキストに含めないようにできます。自分で作成していないスキルの場合は、[`skillOverrides`](https://code.claude.com/docs/ja/skills#override-skill-visibility-from-settings) を使用して、設定から同じことができます。

[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)は独自のコンテキストウィンドウで動作します。サブエージェントは、[フォーク](https://code.claude.com/docs/ja/sub-agents.md#fork-the-current-conversation)である場合を除き、まっさらな状態で開始します。フォークの場合は、それまでの会話のコピーを持った状態で開始します。いずれの場合も、サブエージェントのツール呼び出しはコンテキストに含まれず、サブエージェントが完了すると Claude は要約を受け取ります。

各機能のコストについては[コンテキストのコスト](https://code.claude.com/docs/ja/features-overview.md#understand-context-costs)を、コンテキスト管理のヒントについては[トークン使用量の削減](https://code.claude.com/docs/ja/costs.md#reduce-token-usage)を参照してください。

## チェックポイントと権限で安全に保つ

Claude には 2 つの安全機構があります。チェックポイントを使うとファイルの変更を元に戻すことができ、権限は Claude が確認なしで実行できる操作を制御します。

### チェックポイントで変更を元に戻す

Claude Code は Claude が編集するファイルのスナップショットを作成するため、それらのファイルを復元できます。[チェックポイントの制限事項](https://code.claude.com/docs/ja/checkpointing.md#limitations)を参照してください。何か問題が発生した場合は、`Esc` キーを 2 回押して前の状態に戻すか、Claude に元に戻すよう依頼してください。

チェックポイントは git とは別に管理され、会話を再開したときにも引き続き利用できます。チェックポイントの対象はファイルの変更のみで、復元時には [シンボリックリンクおよびハードリンクされたファイルはスキップされます](https://code.claude.com/docs/ja/checkpointing.md#symlinked-and-hard-linked-paths-not-restored)。リモートシステム（データベース、API、デプロイ）に影響するアクションはチェックポイントの対象にできません。これらは権限モードと権限ルールで制御します。

### Claude ができることを制御する

Claude が確認なしで実行できる操作を設定するには、[権限モード](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を選択します：

* **Auto**: 分類器がバックグラウンドでほとんどのアクションをレビューし、確認を求める代わりにリスクのあるものをブロックします。Claude Code v2.1.283 以降では、インタラクティブターミナルと VS Code セッションの [組み込みの開始権限モード](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in) です。以前のバージョンでは、Pro、Max、Ultra、Team プランでのみ組み込みの開始権限モードになります。
* **Manual**: Claude はファイル編集とシェルコマンドの前に確認します
* **Accept edits**: Claude は質問なしでファイルを編集し、`mkdir` などの一般的なファイルシステムコマンドを実行します。クラウドセッション以外では、読み取り専用ではないその他のコマンドについて引き続き質問します
* **Plan**: Claude は作業を開始する前に探索し、計画を提案します

`.claude/settings.json` で特定のコマンドを許可して、Claude が毎回確認しないようにすることもできます。これは `npm test` や `git status` などの信頼できるコマンドに便利です。設定のスコープは、組織全体のポリシーから個人の好みまで設定できます。詳細については、[権限](https://code.claude.com/docs/ja/permissions.md)を参照してください。

***

## Claude Code を効果的に使用する

これらのヒントは Claude Code からより良い結果を得るのに役立ちます。特定のプロンプト、検証、およびプロンプトで指示するのではなく強制すべきルールの詳細については、[ベストプラクティス](https://code.claude.com/docs/ja/best-practices.md)を参照してください。

### Claude Code に助言を求める

Claude Code は自身の使い方を教えることができます。「フックはどう設定すればよいですか？」や「CLAUDE.md を構成する最善の方法は何ですか？」のような質問をすると、Claude が説明してくれます。

組み込みコマンドもセットアップを案内します。

* `/init` はプロジェクト用のスターター CLAUDE.md を生成します
* `/doctor` はインストールと設定の問題を診断し、修正もできるセットアップチェックを実行します

### これは会話です

Claude Code は会話型なので、やりたいことから始めて、その後改善します：

```text theme={null}
Fix the login bug
```

\[Claude が調査し、何かを試す]

```text theme={null}
That's not quite right. The issue is in the session handling.
```

\[Claude がアプローチを調整する]

最初の試みがうまくいかなくても、最初からやり直す必要はありません。反復して改善します。

#### 割り込みと操舵

最初からやり直すことなく、いつでも Claude の方向を変えられます。次のいずれかを行います。

* **`Esc` を押す**と、Claude をすぐに停止できます。実行中のツール呼び出しはキャンセルされ、Claude は次の指示を待ちます。キューに入っているメッセージがある場合、Claude Code は[それらを次に送信します](https://code.claude.com/docs/ja/interactive-mode.md#queue-messages-while-claude-works)。
* **修正を入力して `Enter` キーを押す**と、Claude を停止せずに指示を送れます。メッセージは会話内でキューに入っているものとして表示されます。Claude がツール呼び出しを実行している場合、それらの呼び出しが完了するとすぐに、同じターン内でメッセージを読み取り、次のステップの前に調整します。[Claude が作業している間にメッセージをキューに入れる](https://code.claude.com/docs/ja/interactive-mode.md#queue-messages-while-claude-works)は、他のキューに入っているエントリがいつ送信されるかについて説明しています。

### 指示するのではなく委譲する

有能な同僚に仕事を任せるときのことを考えてみてください。コンテキストと方向性を伝えたら、細部は Claude に任せましょう：

```text theme={null}
The checkout flow is broken for users with expired cards.
The relevant code is in src/payments/. Can you investigate and fix it?
```

どのファイルを読むべきか、どのコマンドを実行すべきかを指定する必要はありません。それは Claude が判断します。

## 次のステップ

> [card] [機能で拡張する](https://code.claude.com/docs/ja/features-overview.md)
>
> スキルと MCP 接続を追加する

> [card] [一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md)
>
> 典型的なタスクのステップバイステップガイド
