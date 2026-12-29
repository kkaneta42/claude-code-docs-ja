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

# .claude ディレクトリを探索する

> Claude Code が CLAUDE.md、settings.json、hooks、skills、commands、subagents、workflows、rules、auto memory を読み込む場所。プロジェクト内の .claude ディレクトリとホームディレクトリの ~/.claude を探索します。

`.claude` は、指示、設定、スキル、サブエージェントなどの Claude Code の設定を保存するディレクトリです。

## ディレクトリを探索する

このファイルツリーは、プロジェクトの `.claude` ディレクトリ、ホームディレクトリにある [`~/.claude` ディレクトリ](#directory-locations)、および `CLAUDE.md` など、それらの隣にある関連ファイルを示しています。ツリー内のファイルをクリックして、各ファイルの機能、読み込みタイミング、および例を確認してください。

**`CLAUDE.md`**

**When it loads**: セッション開始時にコンテキストに読み込まれます

このリポジトリで Claude がどのように作業するかを方向付けるプロジェクト固有の指示です。規約、よく使うコマンド、アーキテクチャに関するコンテキストをここに記述します。

**`.mcp.json`**

**When it loads**: インタラクティブセッションでは、[承認](https://code.claude.com/docs/ja/mcp.md#project-scope)済みの MCP サーバーがセッション開始時に読み込まれます。ツールスキーマはデフォルトで遅延され、[ツール検索](https://code.claude.com/docs/ja/mcp.md#scale-with-mcp-tool-search)によって必要に応じて読み込まれます

データベース、API、ブラウザなどの外部ツールへのアクセスを Claude に提供する Model Context Protocol（MCP）サーバーを設定します。このファイルには、チーム全体で使用するプロジェクトスコープのサーバーを記述します。自分だけで使用する個人用サーバーは `~/.claude.json` に記述します。

**`.worktreeinclude`**

**When it loads**: `--worktree`、`EnterWorktree` ツール、またはサブエージェントの `isolation: worktree` によって Claude が [git worktree](https://code.claude.com/docs/ja/worktrees.md) を作成するときに読み込まれます

メインリポジトリから新しい各 worktree にコピーする、gitignore されたファイルを列挙します。worktree は新しいチェックアウトであるため、`.env` などの追跡されていないファイルはデフォルトでは存在しません。ここでのパターンは `.gitignore` 構文を使用します。パターンに一致し、かつ gitignore されているファイルのみがコピーされます。

**`.claude/`**

プロジェクトの設定、ルール、スキル、サブエージェント、その他の設定です。Git を使用している場合は、これらのファイルのほとんどをコミットして共有し、`settings.local.json` などの個人用ファイルはコミットに含めないようにしてください。

**`.claude/settings.json`**

**When it loads**: セッション開始時に読み込まれます。ほとんどの編集は[実行中のセッションに適用されます](https://code.claude.com/docs/ja/settings.md#when-edits-take-effect)

Claude Code が直接適用する設定です。権限は Claude が使用できるコマンドとツールを制御し、フックはセッション内の特定のタイミングでスクリプトを実行します。Claude がガイダンスとして読む CLAUDE.md とは異なり、これらは Claude が従うかどうかにかかわらず強制されます。

[設定の優先順位](https://code.claude.com/docs/ja/settings.md#settings-precedence)において、このファイルは `~/.claude/settings.json` より上位で、`.claude/settings.local.json`、`--settings` フラグ、および管理設定より下位です。`model` などのほとんどの単一値キーでは、Claude Code は最も上位の値を使用します。`permissions.allow` などのほとんどのリストは[ファイル間でマージされます](https://code.claude.com/docs/ja/settings.md#lists-merge-instead-of-overriding)。

**`.claude/settings.local.json`**

**When it loads**: セッション開始時に読み込まれます。ほとんどの編集は[実行中のセッションに適用されます](https://code.claude.com/docs/ja/settings.md#when-edits-take-effect)

このプロジェクト用の個人設定です。`settings.json` と同じ JSON 形式で、Claude Code が設定を保存する際に gitignore されます。

[設定の優先順位](https://code.claude.com/docs/ja/settings.md#settings-precedence)において、このファイルは `.claude/settings.json` より上位で、`--settings` フラグおよび管理設定より下位です。`model` などのほとんどの単一値キーでは、Claude Code は最も上位の値を使用します。`permissions.allow` などのほとんどのリストは[ファイル間でマージされます](https://code.claude.com/docs/ja/settings.md#lists-merge-instead-of-overriding)。

**`.claude/rules/`**

**When it loads**: `paths:` フロントマターのないルールはセッション開始時に読み込まれます。`paths:` のあるルールは、一致するファイルに対して[必要に応じて](https://code.claude.com/docs/ja/memory.md#path-specific-rules)読み込まれます

トピックごとのファイルに分割されたプロジェクトの指示です。CLAUDE.md と同様に、ルールは Claude Code が強制しないガイダンスです。強制される動作には[フック](https://code.claude.com/docs/ja/hooks.md)または[権限](https://code.claude.com/docs/ja/permissions.md)を使用します。

**`.claude/skills/`**

**When it loads**: `/skill-name` で呼び出されるか、Claude がタスクをスキルに一致させたときに呼び出されます

各スキルは、`SKILL.md` ファイルと必要なサポートファイルを含むフォルダです。デフォルトでは、ユーザーと Claude の両方がスキルを呼び出せます。これを制御するには[フロントマター](https://code.claude.com/docs/ja/skills.md#frontmatter-reference)を使用します。`disable-model-invocation: true` を指定すると、Claude は `/deploy` のようなスキルを自ら呼び出せなくなり、`user-invocable: false` を指定すると、Claude のみがそのスキルを呼び出せるようになります。

**`.claude/commands/`**

**When it loads**: `/command-name` で呼び出されるか、Claude がタスクをコマンドに一致させたときに呼び出されます

単一ファイルのコマンドを格納します。`.claude/commands/deploy.md` として保存されたプロンプトは `/deploy` として実行されます。新しいコマンドには[スキル](#ce-skills)を使用してください。スキルでは、プロンプトと一緒にリファレンスドキュメント、テンプレート、スクリプトをまとめることができます。

**`.claude/output-styles/`**

**When it loads**: ターミナルでの起動時に読み込まれるため、スタイルを追加または編集した後は Claude Code を再起動してください

各 Markdown ファイルは、Claude の作業方法を調整する指示のセットである[出力スタイル](https://code.claude.com/docs/ja/output-styles.md#how-output-styles-work)を定義します。レビューモードなどのスタイルをプロジェクトの全員と共有するには、ここにコミットします。スタイルの選択方法については [`~/.claude/output-styles/`](#ce-global-output-styles) を参照してください。

**`.claude/agents/`**

**When it loads**: 各サブエージェントは、ユーザーまたは Claude が呼び出したときに独自のコンテキストウィンドウで実行されます

`name` と `description` のフロントマターを持つ各 Markdown ファイルは、独自のシステムプロンプト、ツールアクセス、および必要に応じて独自のモデルを持つサブエージェントを定義します。並列作業や分離されたタスクに便利です。

**`.claude/workflows/`**

**When it loads**: [ワークフローが有効](https://code.claude.com/docs/ja/workflows.md)な場合に起動時に読み込まれます。保存された各ワークフローは `/<name>` コマンドとして実行されます

各 `.js` ファイルは[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)です。これは、多数のサブエージェントを起動して連携させるためにランタイムが実行するスクリプトです。追加するには、Claude にワークフローを作成させてから、セッションで `/workflows` を実行してここに保存します。

**`.claude/agent-memory/`**

**When it loads**: サブエージェントの `MEMORY.md` の最初の 200 行（上限 25KB）が、サブエージェントの実行時にそのシステムプロンプトに読み込まれます

フロントマターに [`memory: project`](https://code.claude.com/docs/ja/sub-agents#enable-persistent-memory) を持つサブエージェントは、[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)が有効な間、ここに専用のメモリディレクトリを持ちます。各サブエージェントは、`~/.claude/projects/` にあるメインセッションの自動メモリとは別に、独自の `MEMORY.md` を読み書きします。

**`.claude/agent-memory/<agent-name>/MEMORY.md`**

**When it loads**: 最初の 200 行（上限 25KB）が、サブエージェントの実行時にそのシステムプロンプトに読み込まれます

サブエージェントが保存したメモのインデックスです。サブエージェントは、メインの[自動メモリ](https://code.claude.com/docs/ja/memory.md#storage-location)のインデックスと同じ形式で、このファイルを自ら作成・更新します。

**`~/.claude.json`**

**When it loads**: 設定と MCP サーバーを取得するためにセッション開始時に読み込まれます。`/config` で[グローバル設定オプション](https://code.claude.com/docs/ja/settings-reference.md#global-config-settings)を変更したり、プロジェクトフォルダを信頼したりすると、Claude Code がこのファイルに書き戻します

アカウント情報、プロジェクトごとの信頼の決定、個人用 MCP サーバー、UI の切り替え設定を保持します。

**`~/.claude/`**

プロジェクトの [`.claude/`](#ce-dot-claude) ディレクトリに対応するグローバルなディレクトリです。このディレクトリ内の設定ファイルは、このマシン上のすべてのプロジェクトでユーザーに適用されます。

**`~/.claude/CLAUDE.md`**

**When it loads**: このマシン上のすべてのプロジェクトでセッション開始時に読み込まれます

グローバルな指示ファイルです。プロジェクトの CLAUDE.md と一緒に読み込まれます。両者が矛盾する場合、Claude はどちらに従うこともあります。このファイルには、応答スタイル、コミット形式、個人的な規約など、どこでも適用される好みのみを記述してください。

**`~/.claude/settings.json`**

**When it loads**: セッション開始時に読み込まれます。ほとんどの編集は[実行中のセッションに適用されます](https://code.claude.com/docs/ja/settings.md#when-edits-take-effect)

プロジェクトの `settings.json` と同じ形式で、権限、フック、モデル、環境変数を指定します。許可ルール、好みのモデル、通知フックなど、すべてのプロジェクトで使用したい設定をここに記述します。

[設定の優先順位](https://code.claude.com/docs/ja/settings.md#settings-precedence)において、このファイルはプロジェクトの設定ファイル、`--settings` フラグ、および管理設定より下位です。`model` などのほとんどの単一値キーでは、Claude Code は最も上位の値を使用します。`permissions.allow` などのほとんどのリストは[ファイル間でマージされます](https://code.claude.com/docs/ja/settings.md#lists-merge-instead-of-overriding)。

**`~/.claude/keybindings.json`**

**When it loads**: セッション開始時に読み込まれ、ファイルを編集するとホットリロードされます

インタラクティブ CLI のキーボードショートカットを再割り当てします。セッションで `/keybindings` を実行すると、このファイルを作成または開くことができます。キーを選ぶ前に[予約済みショートカット](https://code.claude.com/docs/ja/keybindings.md#reserved-shortcuts)を確認してください。

**`~/.claude/themes/`**

**When it loads**: セッション開始時に読み込まれ、ファイルが変更されると[ホットリロード](https://code.claude.com/docs/ja/terminal-config.md#create-a-custom-theme)されます。`/theme` に一覧表示されます

各 `.json` ファイルは、組み込みの `base` プリセットとカラートークンの `overrides` マップで構成されるカスタムカラーテーマを定義します。セッションで `/theme` を実行して作成するか、JSON を自分で記述します。カスタムテーマを選択すると、テーマの設定として `custom:<slug>` が保存されます。

**`~/.claude/projects/`**

**When it loads**: 自動メモリが有効な間、現在のプロジェクトの `memory/MEMORY.md` がセッション開始時に読み込まれます。そこに列挙されたトピックファイルは必要に応じて読み込まれます

Claude がセッションをまたいで保存するメモである[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)を保持します。ユーザーの役割や好み、ユーザーが与えた修正、プロジェクトの決定事項、プロジェクト外の情報の所在などが含まれます。各プロジェクトには、リポジトリのパスをキーとする独自のメモリディレクトリがあります。

**`~/.claude/projects/<project>/memory/MEMORY.md`**

**When it loads**: [自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)が有効な間、最初の 200 行（上限 25KB）がセッション開始時に読み込まれます

詳細を記したトピックファイルを指すインデックスです。Claude は作業しながらこのファイルを作成・更新します。ユーザーはこのファイルを編集または削除できます。

**`~/.claude/projects/<project>/memory/user_role.md`**

**When it loads**: 関連するタスクが発生したときに Claude が読み込みます

トピックファイルの例です。Claude は各メモリを個別のトピックファイルに保存し、ファイル名を決めて、`MEMORY.md` に列挙します。

**`~/.claude/rules/`**

**When it loads**: `paths:` フロントマターのないルールはセッション開始時に読み込まれます。`paths:` のあるルールは、一致するファイルに対して[必要に応じて](https://code.claude.com/docs/ja/memory.md#path-specific-rules)読み込まれます

プロジェクトの [`.claude/rules/`](#ce-rules) と同じ形式で、このマシン上のすべてのプロジェクトに適用されます。個人的なコードスタイルやコミットメッセージの形式など、すべての作業で適用したい規約に使用します。

**`~/.claude/skills/`**

**When it loads**: `/skill-name` で呼び出されるか、Claude がタスクをスキルに一致させたときに呼び出されます

自分用に作成したスキルで、このマシン上のすべてのプロジェクトで使用できます。プロジェクトの [`.claude/skills/`](#ce-skills) と同じ形式です。

**`~/.claude/commands/`**

**When it loads**: `/command-name` で呼び出されるか、Claude がタスクをコマンドに一致させたときに呼び出されます

プロジェクトの [`.claude/commands/`](#ce-commands) と同じ形式で、このマシン上のすべてのプロジェクトで使用できます。

**`~/.claude/output-styles/`**

**When it loads**: ターミナルでの起動時に読み込まれるため、スタイルを追加または編集した後は Claude Code を再起動してください

各 Markdown ファイルは、Claude の作業方法を調整する指示のセットである[出力スタイル](https://code.claude.com/docs/ja/output-styles.md#how-output-styles-work)を定義します。スタイルを使用すると、Claude Code をコーディング以外の用途に適応させたり、教育モードやレビューモードを追加したりできます。

セッションで `/output-style` または `/config` を使用するか、設定の `outputStyle` キーを使用して、組み込みまたはカスタムのスタイルを選択します。ここにあるスタイルは、このマシン上のすべてのプロジェクトで使用できます。プロジェクトのスタイルに同じ名前のものがある場合、Claude Code はプロジェクトのスタイルを使用します。

**`~/.claude/agents/`**

**When it loads**: 各サブエージェントは、ユーザーまたは Claude が呼び出したときに独自のコンテキストウィンドウで実行されます

ここで定義されたサブエージェントは、このマシン上のすべてのプロジェクトで使用できます。プロジェクトの [`.claude/agents/`](#ce-agents) と同じ形式です。

**`~/.claude/workflows/`**

**When it loads**: [ワークフローが有効](https://code.claude.com/docs/ja/workflows.md)な場合に起動時に読み込まれます。保存された各ワークフローは `/<name>` コマンドとして実行されます

ここに保存されたワークフロースクリプトは、このマシン上のすべてのプロジェクトで使用できます。`.claude/workflows/` に同じ名前のプロジェクトワークフローがある場合は、そちらが優先されます。

**`~/.claude/agent-memory/`**

**When it loads**: サブエージェントの `MEMORY.md` の最初の 200 行（上限 25KB）が、サブエージェントの実行時にそのシステムプロンプトに読み込まれます

フロントマターに `memory: user` を持つサブエージェントは、[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)が有効な間、ここに知識を保存します。その知識はすべてのプロジェクトにわたって保持されます。プロジェクトスコープのサブエージェントメモリについては、[`.claude/agent-memory/`](#ce-agent-memory) を参照してください。

## 表示されないもの

エクスプローラーは、あなたが作成および編集するファイルをカバーしています。いくつかの関連ファイルは他の場所にあります。

| ファイル | 場所 | 目的 |
| - | - | - |
| `managed-settings.json` | システムレベル、OS によって異なる | エンタープライズが強制する設定で、[限定的な例外](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を除き、自身の設定ファイルや `--settings` の値で上書きすることはできません。[ファイルの保存場所](https://code.claude.com/docs/ja/managed-settings.md#deploy-a-managed-settings-file)と [Claude Code が使用する管理ソース](https://code.claude.com/docs/ja/managed-settings.md#precedence-within-the-managed-tier)を参照してください。 |
| `CLAUDE.local.md` | プロジェクトルート | このプロジェクトの個人的な設定で、CLAUDE.md と一緒に読み込まれます。手動で作成し、`.gitignore` に追加してください。 |
| `AGENTS.md` | プロジェクトルート、`.claude/`、または任意のディレクトリ | AI コーディングエージェント向けに作成するプロジェクト指示。Claude Code は `CLAUDE.md` の代わりに[これを読み込む](https://code.claude.com/docs/ja/memory.md#agents-md)ことができます。 |
| インストール済みプラグイン | `~/.claude/plugins` | クローンされたマーケットプレイス、インストール済みプラグインバージョン、`installed_plugins.json` インストール記録、およびプラグインごとのデータで、`claude plugin` コマンドで管理されます。[claude.ai アカウントから同期された](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)プラグインは `~/.claude/plugins/synced/` にダウンロードされます。リンクモードでマーケットプレイス [`command` ソース](https://code.claude.com/docs/ja/plugins/marketplace-reference#command-plugin-source)からインストールされたプラグインの場合、Claude Code はコピーの代わりにここにリンクを保存し、プラグインのファイルはコマンドが出力するディレクトリに留まります。`command` ソースには Claude Code v2.1.229 以降が必要です。ローカルパスから追加したマーケットプレイスで相対パスによってリストされているプラグインも、キャッシュコピーではなく、ソースディレクトリから[その場で読み込まれます](https://code.claude.com/docs/ja/plugins/loading.md#find-plugins-on-disk)。[プラグインキャッシング](https://code.claude.com/docs/ja/plugins/loading.md#find-plugins-on-disk)を参照して、孤立したバージョンがどのようにクリーンアップされるかを確認してください。 |

`~/.claude` はまた、Claude Code があなたが作業する際に書き込むデータも保持しています。トランスクリプト、プロンプト履歴、ファイルスナップショット、キャッシュ、およびログです。下記の[アプリケーションデータ](#application-data)を参照してください。

## ディレクトリの場所

`.claude` ディレクトリは、配置する場所に応じて、1 つのプロジェクトまたはすべてのプロジェクトに適用されます。

* **プロジェクト内**: `.claude/` は[そのプロジェクト](https://code.claude.com/docs/ja/settings.md#where-settings-live)に適用されます。git を使用している場合は、[ほとんどのファイル](#file-reference)をコミットして共有します。
* **ホームディレクトリ内**: `~/.claude` は、このマシン上のすべてのプロジェクトに適用されます。Windows では、パスは `%USERPROFILE%\.claude` です。

個人の設定、セッション履歴、プラグイン、`.claude.json` ファイルに Claude Code が別のディレクトリを使用するようにするには、[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) 環境変数を設定します。

## 適切なファイルを選択する

異なる種類のカスタマイズは異なるファイルに存在します。

次の表は、一般的な変更がどこに属するかを示しています。

| 実行したいこと | 編集 | スコープ | リファレンス |
| :- | :- | :- | :- |
| Claude にプロジェクトコンテキストと規約を提供する | `CLAUDE.md` | プロジェクトまたはグローバル | [メモリ](https://code.claude.com/docs/ja/memory.md) |
| 特定のツール呼び出しを許可またはブロックする | `settings.json` `permissions` または `hooks` | プロジェクトまたはグローバル | [権限](https://code.claude.com/docs/ja/permissions.md)、[フック](https://code.claude.com/docs/ja/hooks.md) |
| ツール呼び出しの前後にスクリプトを実行する | `settings.json` `hooks` | プロジェクトまたはグローバル | [フック](https://code.claude.com/docs/ja/hooks.md) |
| セッションの環境変数を設定する | `settings.json` `env` | プロジェクトまたはグローバル | [設定](https://code.claude.com/docs/ja/settings-reference.md#env) |
| 個人的なオーバーライドを git から除外する | `settings.local.json` | プロジェクトのみ | [設定スコープ](https://code.claude.com/docs/ja/settings.md#where-settings-live) |
| `/name` で呼び出すプロンプトまたは機能を追加する | `skills/<name>/SKILL.md` | プロジェクトまたはグローバル | [スキル](https://code.claude.com/docs/ja/skills.md) |
| 独自のツールを持つ特化した subagent を定義する | `agents/*.md` | プロジェクトまたはグローバル | [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md) |
| スクリプトから多くの subagent をオーケストレーションする | `workflows/*.js` | プロジェクトまたはグローバル | [動的ワークフロー](https://code.claude.com/docs/ja/workflows.md) |
| MCP 経由で外部ツールを接続する | `.mcp.json` | プロジェクトのみ | [MCP](https://code.claude.com/docs/ja/mcp.md) |
| Claude がレスポンスをフォーマットする方法を変更する | `output-styles/*.md` | プロジェクトまたはグローバル | [出力スタイル](https://code.claude.com/docs/ja/output-styles.md) |

## ファイルリファレンス

このテーブルは、エクスプローラーがカバーするすべてのファイルをリストしています。プロジェクトスコープのファイルはリポジトリの `.claude/` の下に存在します（`CLAUDE.md`、`.mcp.json`、`.worktreeinclude` はルートにあります）。グローバルスコープのファイルは `~/.claude/` に存在し、すべてのプロジェクトに適用されます。

> [!NOTE]
>
> これらのファイルに入れたものをオーバーライドできるいくつかのことがあります。
>
> * 組織によってデプロイされた[管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)は、[設定の優先順位における例外](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を除き、すべての設定ファイルおよび `--settings` の値に優先します
> * `--permission-mode` や `--settings` などの CLI フラグはそのセッションの `settings.json` をオーバーライドします
> * 一部の環境変数は同等の設定に優先しますが、これは異なります。各設定について[環境変数リファレンス](https://code.claude.com/docs/ja/env-vars.md)を確認してください
>
> 完全な順序については[設定の優先順位](https://code.claude.com/docs/ja/settings.md#settings-precedence)を参照してください。

ファイル名をクリックして、上記のエクスプローラーでそのノードを開きます。

| ファイル | スコープ | コミット | 機能 | リファレンス |
| - | - | - | - | - |
| [`CLAUDE.md`](#ce-claude-md) | プロジェクトおよびグローバル | ✓ | 毎セッション読み込まれる指示 | [メモリ](https://code.claude.com/docs/ja/memory.md) |
| [`rules/*.md`](#ce-rules) | プロジェクトおよびグローバル | ✓ | トピックスコープの指示、オプションでパスゲート | [ルール](https://code.claude.com/docs/ja/memory.md#organize-rules-with-claude/rules/) |
| [`settings.json`](#ce-settings-json) | プロジェクトおよびグローバル | ✓ | 権限、hooks、環境変数、モデルデフォルト | [設定](https://code.claude.com/docs/ja/settings.md) |
| [`settings.local.json`](#ce-settings-local-json) | プロジェクトのみ | | 個人的なオーバーライド、Claude Code が設定を保存するときに gitignore | [設定スコープ](https://code.claude.com/docs/ja/settings.md#where-settings-live) |
| [`.mcp.json`](#ce-mcp-json) | プロジェクトのみ | ✓ | チーム共有 MCP サーバー | [MCP スコープ](https://code.claude.com/docs/ja/mcp.md#mcp-installation-scopes) |
| [`.worktreeinclude`](#ce-worktreeinclude) | プロジェクトのみ | ✓ | 新しい worktrees にコピーする gitignore ファイル | [Worktrees](https://code.claude.com/docs/ja/worktrees.md#copy-gitignored-files-into-worktrees) |
| [`skills/<name>/SKILL.md`](#ce-skills) | プロジェクトおよびグローバル | ✓ | `/name` で呼び出される、または自動呼び出される再利用可能なプロンプト | [スキル](https://code.claude.com/docs/ja/skills.md) |
| [`commands/*.md`](#ce-commands) | プロジェクトおよびグローバル | ✓ | シングルファイルプロンプト。skills と同じメカニズム | [スキル](https://code.claude.com/docs/ja/skills.md) |
| [`output-styles/*.md`](#ce-output-styles) | プロジェクトおよびグローバル | ✓ | Claude の動作方法を調整するカスタム指示セット | [出力スタイル](https://code.claude.com/docs/ja/output-styles.md) |
| [`agents/*.md`](#ce-agents) | プロジェクトおよびグローバル | ✓ | 独自のプロンプトとツールを持つ subagent 定義 | [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md) |
| [`workflows/*.js`](#ce-workflows) | プロジェクトおよびグローバル | ✓ | Claude によって書かれ、`/workflows` から保存された動的ワークフロースクリプト。保存された各ワークフローは `/<name>` コマンドとして実行されます | [動的ワークフロー](https://code.claude.com/docs/ja/workflows.md) |
| [`agent-memory/<name>/`](#ce-agent-memory) | プロジェクトおよびグローバル | ✓ | subagents の永続メモリ | [永続メモリ](https://code.claude.com/docs/ja/sub-agents.md#enable-persistent-memory) |
| [`~/.claude.json`](#ce-claude-json) | グローバルのみ | | アプリ状態、アカウント詳細、UI トグル、個人 MCP サーバー。存在しない場合、Claude Code はセッションの開始時や `claude auth status` などのサブコマンドの実行時に作成しますが、`--version` や `--help` では作成しません。 | [グローバル設定](https://code.claude.com/docs/ja/settings-reference.md#global-config-settings) |
| [`projects/<project>/memory/`](#ce-global-projects) | グローバルのみ | | Auto memory：Claude のセッション間のメモ | [自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory) |
| [`keybindings.json`](#ce-keybindings) | グローバルのみ | | カスタムキーボードショートカット | [キーバインディング](https://code.claude.com/docs/ja/keybindings.md) |
| [`themes/*.json`](#ce-themes) | グローバルのみ | | カスタムカラーテーマ | [カスタムテーマ](https://code.claude.com/docs/ja/terminal-config.md#create-a-custom-theme) |

## ファイル別フロントマターフィールド

スキル、コマンドファイル、サブエージェント、出力スタイル、およびルールは、ファイルの上部にある YAML [フロントマター](https://code.claude.com/docs/ja/glossary.md#frontmatter)から設定を読み込み、それぞれが独自のフィールドセットを受け入れます。このテーブルは、各ファイルのフィールド名をリストアップし、それらを説明するリファレンスへのリンクを提供します。

| ファイル | フロントマターフィールド | リファレンス |
| - | - | - |
| `skills/<name>/SKILL.md` | `name`, `description`, `when_to_use`, `argument-hint`, `arguments`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `disallowed-tools`, `model`, `effort`, `context`, `agent`, `background`, `hooks`, `paths`, `shell`, `metadata`, `license`, `compatibility` | [スキルフロントマター](https://code.claude.com/docs/ja/skills.md#frontmatter-reference) |
| `commands/*.md` | `name` と `paths` を除くスキルフィールド | [スキルフロントマター](https://code.claude.com/docs/ja/skills.md#frontmatter-reference) |
| `agents/*.md` | `name`, `description`, `tools`, `disallowedTools`, `model`, `permissionMode`, `maxTurns`, `autoCompactWindow`, `skills`, `mcpServers`, `hooks`, `memory`, `background`, `effort`, `isolation`, `color`, `initialPrompt`, `omitClaudeMd`, `experimental` | [サブエージェントフロントマター](https://code.claude.com/docs/ja/sub-agents.md#supported-frontmatter-fields) |
| `output-styles/*.md` | `name`, `description`, `keep-coding-instructions`, `force-for-plugin` | [出力スタイルフロントマター](https://code.claude.com/docs/ja/output-styles.md#frontmatter) |
| `rules/*.md` | `paths` | [ルールフロントマター](https://code.claude.com/docs/ja/memory.md#rules-frontmatter-reference) |

[プラグイン](https://code.claude.com/docs/ja/plugins/components.md#agents)に含まれるエージェントは、サブエージェントフィールドのサブセットに対応しています。

## 設定をトラブルシューティングする

設定、hook、またはファイルが有効になっていない場合は、[設定をデバッグする](https://code.claude.com/docs/ja/debug-your-config.md)を参照して、検査コマンドと症状優先ルックアップテーブルを確認してください。

## アプリケーションデータ

作成したコンフィグ以外に、`~/.claude` には Claude Code がセッション中に書き込むデータが保存されます。これらのファイルはプレーンテキストです。ツールを通過するすべてのものは、ディスク上のトランスクリプトに書き込まれます。ファイルの内容、コマンド出力、貼り付けたテキストなどです。

トランスクリプトには、Claude Code がメッセージとともにモデルに送信する内容も含まれる場合があります：

* システムプロンプト
* ツール定義
* リクエストパラメータ
* 読み込んだ指示ファイル（CLAUDE.md など）

### 自動的にクリーンアップされるファイル

Claude Code は、[`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) より古いファイルを以下のパスから削除します。ただし、保持期間を安全に判定できる場合に限ります。デフォルトは 30 日で、最小値は 1 です。`0` に設定するとバリデーションエラーが発生します。同じ経過日数の閾値が、[孤立した worktrees の自動削除](https://code.claude.com/docs/ja/worktrees.md#clean-up-subagent-and-background-session-worktrees)にも適用されます。

| `~/.claude/` 下のパス | 内容 |
| - | - |
| `projects/<project>/<session>.jsonl` | 会話トランスクリプト：メッセージ、ツール呼び出し、ツール結果、および Claude Code がモデルに送信したリクエストのシステムプロンプト、ツール定義、パラメータ |
| `projects/<project>/<session>.orphaned-<timestamp>-<suffix>.jsonl`、`projects/<project>/<session>.jsonl.superseded-<timestamp>` | Claude Code が上書きまたは削除する代わりに脇に置いたセッションの前のトランスクリプト。セッションピッカーには表示されません |
| `projects/<project>/<session>/subagents/` | セッショントランスクリプトと同じ形式の[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)トランスクリプト。親セッションのトランスクリプトが経過時間で削除されるときに一緒に削除されます |
| `projects/<project>/<session>/tool-results/` | 別ファイルにこぼれた大きなツール出力、長すぎて全体を送信できなかったメッセージ、および [MCP ツールが返す画像](https://code.claude.com/docs/ja/mcp.md#images-in-tool-results)のフルサイズコピー |
| `projects/<project>/<session>/mcp-tasks/` | 再開したセッションが実行中の [MCP タスク](https://code.claude.com/docs/ja/mcp.md#mcp-tasks-that-run-on-the-server)を再び追跡するために必要な情報、および Claude がまだ読み取っていない完了済みタスクの結果 |
| `projects/<project>.<hash>/connector-downloads/` | Claude が[コネクタから保存した](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them#h_4c5bd074f6)ファイル |
| `file-history/<session>/` | Claude が変更したファイルの編集前スナップショット。[チェックポイント復元](https://code.claude.com/docs/ja/checkpointing.md)に使用されます。最新 100 個のチェックポイントのスナップショットを保持します。保持されたチェックポイントが参照していないスナップショットファイルは削除されます。ただし、各ファイルの最初のスナップショットは除きます |
| `plans/` | [プランモード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)中に書き込まれたプランファイル |
| `debug/` | セッションごとのデバッグログ。デバッグログが有効な場合に書き込まれます。例えば、[`--debug`](https://code.claude.com/docs/ja/cli-reference#cli-flags)で起動した場合や `/debug` を実行した場合 |
| `child-logs/` | [`claude remote-control`](https://code.claude.com/docs/ja/remote-control#start-a-remote-control-session) のセッションごとのログ。[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) 変数を設定した場合も、このディレクトリは `~/.claude` に残ります。 |
| `paste-cache/` | 大きな貼り付けの内容 |
| `image-cache/<session>/` | Claude Code v2.1.274 以前で保存された添付画像。それ以降のバージョンでは、貼り付けた画像と添付画像を、[`CLAUDE_CODE_TMPDIR`](https://code.claude.com/docs/ja/env-vars) が制御する一時ディレクトリの下にあるセッションごとの `images/` ディレクトリに保存します。スイープは、`cleanupPeriodDays` の閾値を待たずに、`image-cache/` 内にある他のセッションの残されたディレクトリを削除します。 |
| `uploads/<session>/` | [Remote Control](https://code.claude.com/docs/ja/remote-control.md)セッションにメッセージを送信するときに、Web またはモバイルアプリから添付したファイル、およびモバイルアプリから添付した写真。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)への添付は、代わりにそのセッション自身のクラウド環境に保存され、マシン上には保存されません |
| `dev-mods/<session>/` | [Claude が作成した Mods](https://code.claude.com/docs/ja/plugins/mods/create.md#ask-claude-for-a-mod)。セッション中に作成されたもの |
| `session-env/` | セッションごとの環境メタデータ |
| `tasks/` | タスクツールで書き込まれたタスクリスト。リストごとに 1 つのディレクトリ |
| `shell-snapshots/` | [Bash ツール](https://code.claude.com/docs/ja/tools-reference.md#bash-tool-behavior)によって各コマンドに適用されるエイリアス、関数、シェルオプション。クリーンな終了時に削除されます。スイープはクラッシュ後に残されたものをクリアします |
| `backups/` | `~/.claude.json` の以前のバージョン。Claude Code がファイルを書き直すときにコピーされます。Claude Code は最新の 5 つと、解析できなかったバージョンのコピーを保持します。経過日数の閾値を過ぎると、設定を保持している最後のコピーも削除されます。現在のファイルが解析可能で、設定を保持しており、8 MiB 未満の場合は、その新しいコピーが残ります |
| `feedback-bundles/` | サードパーティプロバイダー上で、または Anthropic 認証情報が設定されていない場合に `/feedback` によって書き込まれた、秘匿化済みトランスクリプトアーカイブ。Anthropic アカウントチームに送信するため |
| `feedback/drafts/` | 削除された機能である [Claude が作成したフィードバック](https://code.claude.com/docs/ja/tools-reference.md#sendfeedback-tool-behavior)の未送信ドラフト。`cleanupPeriodDays` または 30 日のいずれか短い方の経過後にスイープされます。 |
| `usage-data/` | `report.html` と [`/insights`](https://code.claude.com/docs/ja/costs#analyze-your-usage-patterns)で書き込まれたタイムスタンプ付きレポートコピー。それらを構築するために使用されるキャッシュされたセッションごとの分析データ |
| `skills/.trash/`、`plugins/.trash/` | claude.ai 同期で削除された[スキル](https://code.claude.com/docs/ja/skills.md#how-synced-skills-behave)と[プラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)。例えば、claude.ai でオフにした後、または同期を停止した後。ここから復元できます。フォルダが 7 日を超えて古く、より新しいコピーが 3 つある場合、または `.trash/` に 1,024 を超えるフォルダがある場合、Claude Code は経過日数の閾値より前にフォルダを削除することがあります |
| `plugins/installed_plugins.set-aside.<date>.<hash>.json`、`plugins/installed_plugins.unreadable.<date>.<hash>.kept` | 日付付きコピー。Claude Code が [`installed_plugins.json`](https://code.claude.com/docs/ja/plugins/loading#find-plugins-on-disk) を書き直す前に作成します。削除したインストールレコード、および読み込めなかったファイルの内容 |
| `plugins/data/.set-aside/` | 組織が同じ名前の別のマーケットプレイスに置き換えたマーケットプレイスのプラグインのデータディレクトリ。経過日数は Claude Code がそれらを移動した日から数え、プロジェクト設定でより短い `cleanupPeriodDays` を指定しても適用されません。保持するには、スイープが削除する前に別の場所に移動してください |
| `plugins/mcpb/` | プラグインが宣言する [MCP バンドル](https://code.claude.com/docs/ja/plugins/components.md#include-a-packaged-mcpb-server)から Claude Code が展開したファイル。バンドルの経過日数は、それを最後に使用したセッションから数えます |
| `todos/`、`statsig/`、`logs/` | Claude Code が書き込まなくなったレガシーディレクトリ。 |

`sessions/` のセッションファイル、自動メモリ、Claude Desktop および Cowork トランスクリプトは、それぞれ独自の保持ルールに従います：

* **`sessions/`**：実行中の各セッションの小さなファイルが含まれます。その中には、同時実行セッションとクラッシュの検出に使用されるファイルもあります。Claude Code は、セッションが終了するときに各ファイルを削除し、後のセッションが開始されたときにクラッシュの残りをクリアすることがあります。

  Claude Code は、これらのファイルから、別のマシンまたは別のコンテナ上のセッションが実行中かどうかを判断できません。複数のマシンまたはコンテナ間で `~/.claude` を共有している場合、実行中のセッションが [`claude agents --json`](https://code.claude.com/docs/ja/agent-view#list-sessions-as-json) に表示されないことがあります。
* **`seed-admin/`**：[ultrareview](https://code.claude.com/docs/ja/ultrareview.md) または[クラウドセッションのアップロード](https://code.claude.com/docs/ja/claude-code-on-the-web.md#send-local-repositories-without-github)のためにリポジトリをパッケージ化する際に、Claude Code が作成する一時的な git ディレクトリです。アップロードが終了したとき、または中断された場合は後のセッションで、Claude Code はそのアップロードのディレクトリを削除し、`seed-admin/` 自体はそのまま残します。
* **自動メモリ**：スイープは、プロジェクトの[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)ディレクトリ `projects/<project>/memory/` 内のメモリファイルを削除しません。Claude Code は、保持期間全体が空だった場合にのみそのディレクトリを削除します。v2.1.228 より前では、スイープはメモリディレクトリ内のフォルダをセッションデータとして扱い、その下の古いファイルを削除できました。
* **Claude Desktop および Cowork トランスクリプト**：[Code タブのトランスクリプトの保持](#code-tab-transcript-retention)と [Cowork トランスクリプトの保持](#cowork-transcript-retention)を参照してください。

Claude Code は、以下の場合に経過期間ベースのスイープをスキップします：

* **bare モード**：[`--bare`](https://code.claude.com/docs/ja/headless#start-faster-with-bare-mode)で `claude -p` を実行する場合、Claude Code はそのセッションでスイープを実行しません。
* **一時停止されたスイープ**：Claude Code が保持期間を安全に判定できない場合、スイープを一時停止します。その理由は [`retention_sweep` イベント](https://code.claude.com/docs/ja/monitoring-usage#retention-sweep-event)で報告されます。原因が読み込みまたは解析できない設定ファイルである場合、または `cleanupPeriodDays` や `desktopSessionCleanupPeriodDays` が設定された状態で設定エラーがある場合は、原因を修正するまで `/status` に警告が表示されます。

[管理設定](https://code.claude.com/docs/ja/managed-settings.md)が `cleanupPeriodDays` を提供している場合、優先度の低い設定ファイルにエラーがあっても、Claude Code は管理値でスイープを実行します。

組織内のマシンが設定した保持期間でスイープを実行していることを確認するには、[保持スイープを確認する](https://code.claude.com/docs/ja/monitoring-usage.md#check-the-retention-sweep)を参照してください。

#### Code タブのトランスクリプトの保持

デフォルトでは、Claude Code は、Claude Desktop の [Code タブ](https://code.claude.com/docs/ja/desktop.md)で開始または最後に続行したセッションのトランスクリプトを、経過期間にかかわらず保持します。上限を設定するには、[`desktopSessionCleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#desktopsessioncleanupperioddays) 設定とそのバージョン要件を参照してください。

組織の設定で必要とされる場合、Claude Code は上限を無視し、これらのトランスクリプトを `cleanupPeriodDays` の経過後に削除します。例えば次のような場合です：

* [管理設定](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)の `cleanupPeriodDays` が有効になっている
* [HIPAA 設定がセッションに適用されている](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)

#### Cowork トランスクリプトの保持

Claude Code は、終了したローカル Cowork セッションのトランスクリプトを、どれだけ古くても削除しません。Claude Desktop はそれらを削除することがあります（例えば [HIPAA 設定](https://claude.com/docs/cowork/hipaa-setup#when-claude-desktop-deletes-cowork-tasks)の下で）。セッションが開いている間、Claude Code はそのセッションがもう使用していないトランスクリプトを削除することがあります。例えば、[管理設定](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies)の `cleanupPeriodDays` がそのセッションで有効になっている場合です。

### セッションスクラッチパッドディレクトリ

スクラッチパッドは、Claude Code が Claude に一時ファイル用に提供するセッションごとのディレクトリです。中間結果、ヘルパースクリプト、プロジェクトに属さないドラフトです。Claude が「スクラッチパッドに保存した」と言う場合、ファイルはそこにあります。Claude は `/tmp` の代わりにそれを使用し、権限プロンプトなしでそれ内のファイルを作成、編集、読み取ることができます。

スクラッチパッドの正確なパスを知るには、Claude に尋ねてください。Claude Code は、スクラッチパッドを自身の一時ディレクトリ内に作成します。各プラットフォームでの一時ディレクトリのパスは次のとおりです：

* **macOS**：`/private/tmp/claude-<uid>/`
* **Linux**：`/tmp/claude-<uid>/`、または `$TMPDIR` が設定されている場合は `$TMPDIR/claude-<uid>/`
* **Windows**：`%TEMP%\claude\`

一時ディレクトリを移動するには、[`CLAUDE_CODE_TMPDIR`](https://code.claude.com/docs/ja/env-vars) 環境変数を設定します。フックは、現在のセッションのスクラッチパッドのパスを [`scratchpad_dir`](https://code.claude.com/docs/ja/hooks#common-input-fields) フィールドで受け取ります。

スクラッチパッドファイルはセッションのトランスクリプトと同じ期間続きます。[保持スイープ](#cleaned-up-automatically)はトランスクリプトを削除するときにスクラッチパッドを削除し、[`claude purge`](#clear-local-data)は一時ディレクトリに触れません。スクラッチパッドはシステムの一時場所の下にあるため、オペレーティングシステムもそれをクリアできます。例えば、再起動時。Claude がそこに書き込んだものを保持するには、Claude にそれをプロジェクトに移動するよう依頼します。

セッションがスクラッチパッドを持つのは、以下のすべてが成り立つ場合のみです：

* API キーではなく claude.ai アカウントでサインインしている
* セッションが Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry ではなく Anthropic API を使用している
* [`enableArtifact`](https://code.claude.com/docs/ja/settings-reference#enableartifact)が `false` に設定されていない

### 削除するまで保持されるファイル

特に記載のある行を除き、保持クリーンアップスイープは以下のパスを削除せず、Claude Code はそれらを削除するまで保持します。

| `~/.claude/` 下のパス | 内容 |
| - | - |
| `history.jsonl` | 入力したプロンプトが、タイムスタンプとプロジェクトパスとともに記録されます。上矢印キーによる呼び出し、`Ctrl+R` による履歴検索、`!` によるシェルコマンドの補完に使用されます。[HIPAA 設定がセッションに適用される](https://code.claude.com/docs/ja/hipaa-setup.md#check-how-developers-sign-in-and-connect)場合、各クリーンアップ処理で `cleanupPeriodDays` より古いエントリが削除されます。 |
| `stats-cache.json` | `/usage` で表示される集計トークンとコスト数 |
| `remote-settings.json` | 組織の[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)のキャッシュコピー。組織が何も設定していない場合は `{}`。セッションが[それらを取得](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)する場合にのみ存在します。Claude Code は起動時と、セッション中は 1 時間ごとに更新を確認します。ログアウト時に削除されます |
| `remote-settings-consent.json` | 承認が必要なサーバー管理設定（フックなど）のうち、ユーザーが[承認した](https://code.claude.com/docs/ja/server-managed-settings.md#approval-memory)もの、または Claude Code が[確認なしで適用した](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)もののハッシュ。組織ごとまたはゲートウェイごとに記録されます |
| `cache/changelog.md` | Claude Code チェンジログのキャッシュコピー。`/release-notes` で表示されます。バックグラウンドで更新されます |
| `policy-limits.json` | 組織のキャッシュされた機能ポリシー設定。一部のアカウントタイプにのみ存在します。自動的に更新されます。`policy-limits.json.stamp.json` サイドカーは、キャッシュが属するアカウントまたは API キーを記録します。Claude Code はログアウト時に両方のファイルを削除します |

#### 保持するべき状態ファイル

使用する機能に応じて、`~/.claude/` には [アプリケーションデータ](#application-data)の表に記載されていないファイルも保存されます。そのうち、キャッシュとロックファイルは削除しても安全です。以下の状態ファイルは保持してください：

* `.credentials.json`：[ログイン認証情報](https://code.claude.com/docs/ja/authentication.md#credential-management)
* `agent-memory/`：[サブエージェントメモリ](https://code.claude.com/docs/ja/sub-agents.md#enable-persistent-memory)
* `jobs/` と `daemon/`：[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#where-state-is-stored)の状態

### プレーンテキストストレージ

トランスクリプトと履歴は保存時に暗号化されません。OS ファイル権限が唯一の保護です。ツールが `.env` ファイルを読み込むか、コマンドが認証情報を出力する場合、その値は `projects/<project>/<session>.jsonl` に書き込まれます。露出を減らすには、以下の方法があります：

* `cleanupPeriodDays` を低くして、Claude Code がトランスクリプトを保持する期間を短縮します
* Claude Desktop の Code タブのトランスクリプトにも経過期間の上限を設けるには、[`desktopSessionCleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#desktopsessioncleanupperioddays) 設定とそのバージョン要件を参照してください
* 以下のいずれかのオプションでトランスクリプトの書き込みをスキップします。いずれの場合も、一部のセッションファイルは引き続きディスクに保存されます。例えば、デバッグログが有効な間の[デバッグログ](#cleaned-up-automatically)などです。
  * **対話モード、`-p`、または Agent SDK のセッション**：[`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](https://code.claude.com/docs/ja/env-vars) 環境変数を設定します。これによりプロンプト履歴の書き込みもスキップされます
  * **`-p` セッション**：`--no-session-persistence` フラグを渡します
  * **TypeScript Agent SDK**：`persistSession` オプションを `false` に設定します
* [権限ルール](https://code.claude.com/docs/ja/permissions.md)を使用して、認証情報ファイルの読み取りを拒否します

### ローカルデータをクリアする

`claude purge` を実行して、1 つのプロジェクトに対して Claude Code が保持する状態を削除します。削除されるもの：

* `projects/` の下のトランスクリプトと自動メモリ
* セッションごとの `tasks/`、`debug/`、`file-history/` エントリ
* `history.jsonl` の一致するプロンプト行
* `~/.claude.json` のプロジェクトエントリ

プロジェクトのセッションで貼り付けた、または添付した画像、および各セッションの[スクラッチパッド](#session-scratchpad-directory)は、Claude Code の[一時ディレクトリ](#session-scratchpad-directory)にあるため、パージでは削除されません。[保持スイープ](#cleaned-up-automatically)は、`cleanupPeriodDays` より古くなった画像を削除します。

コマンドは完全な削除計画を出力し、何かを削除する前に確認を求めます。

v2.1.288 より前は、コマンドは `claude project purge` でした。

以下の例では、`~/work/my-repo` をプレースホルダーとして使用します。プロジェクトへのパスに置き換えます。パスに一致する状態がない場合、コマンドはエラーを出力し、ステータス 1 で終了します。

削除せずに計画をプレビューします：

```bash theme={null}
claude purge ~/work/my-repo --dry-run
```

計画は各一致するアイテムと、それが含まれる理由をリストします：

```text theme={null}
Purge plan for /home/user/work/my-repo:

  dir:    /home/user/.claude/projects/-home-user-work-my-repo
           project transcripts (.jsonl) and memory/
  config: projects["/home/user/work/my-repo"]
           project entry in ~/.claude.json (trust, history, MCP servers)
  filter: /home/user/.claude/history.jsonl
           12 prompt(s) typed in this project

shell-snapshots/ are not project-scoped and will not be touched
backups/ may still contain this project entry in old .claude.json snapshots (/home/user/.claude/backups); at most 5 are kept and they rotate out automatically
Dry run: 3 item(s) would be deleted.
```

単一の確認プロンプトで削除します：

```bash theme={null}
claude purge ~/work/my-repo
```

コマンドは同じ計画を出力してから、`Delete 3 item(s) for /home/user/work/my-repo from this computer? This can't be undone. [y/N]` と尋ね、`y` と答えた場合のみ削除します。

パスを省略して、対話的なリストからプロジェクトを選択します。

スクリプトで使用するために確認プロンプトをスキップします：

```bash theme={null}
claude purge ~/work/my-repo --yes
```

その他のオプション：

* パスの代わりに `--all` を渡して、すべてのプロジェクトの状態を一度にパージします。これは `history.jsonl` をフィルタリングするのではなく、完全に削除します。
* `-i` を渡して、削除計画を 1 つずつステップスルーします。

コマンドは `shell-snapshots/` と `backups/` をそのままにしておきます。これらはプロジェクトスコープではないため、計画出力で警告します。マシン上で誰かが [`/heapdump`](https://code.claude.com/docs/ja/troubleshooting#high-cpu-or-memory-usage) を実行した場合は、それが書き込んだ `.heapsnapshot` ファイルも削除してください。ヒープスナップショットには会話全体とプロセスが保持していた認証情報が含まれており、保持スイープもパージもそれには触れません。

[保持するべき状態ファイル](#state-files-to-keep)を除き、上記のアプリケーションデータパスのいずれかを手動で削除することもできます。

| 削除 | 失うもの |
| - | - |
| `~/.claude/projects/` | 過去のセッションの再開、続行、巻き戻し、およびすべてのプロジェクトの自動メモリ |
| `~/.claude/history.jsonl` | 上矢印プロンプトリコール、`Ctrl+R` 履歴検索、`!` シェルコマンド補完 |
| `~/.claude/paste-cache/` | リコールされたプロンプトで貼り付けたテキスト。[大きなコンテンツを貼り付ける](https://code.claude.com/docs/ja/terminal-config.md#paste-large-content)を参照 |
| `~/.claude/uploads/` | 過去の[Remote Control](https://code.claude.com/docs/ja/remote-control.md)セッションがパスで参照する添付ファイル |
| `~/.claude/file-history/` | 過去のセッションのチェックポイント復元 |
| `~/.claude/stats-cache.json` | `/usage` で表示される履歴合計 |
| `~/.claude/usage-data/` | 過去の [`/insights`](https://code.claude.com/docs/ja/costs#analyze-your-usage-patterns) レポートと、それらを構築するために使用されるキャッシュされた分析データ |
| `~/.claude/feedback-bundles/` | Anthropic アカウントチームにまだ送信していないフィードバックとバグレポートアーカイブ |
| `~/.claude/feedback/drafts/` | 送信していない [Claude が作成したフィードバック](https://code.claude.com/docs/ja/tools-reference.md#sendfeedback-tool-behavior) |
| `~/.claude/remote-settings.json` | なし。次の起動時に再取得されます |
| `~/.claude/cache/changelog.md` | なし。バックグラウンドで更新されます |
| `~/.claude/policy-limits.json` | なし。自動的に更新されます |
| `~/.claude/tasks/` | まだ使用中のものを含む[タスクリスト](https://code.claude.com/docs/ja/interactive-mode.md#task-list) |
| `~/.claude/skills/.trash/`、`~/.claude/plugins/.trash/` | Claude Code が削除した[同期されたスキル](https://code.claude.com/docs/ja/skills.md#how-synced-skills-behave)と[同期されたプラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)を復元する機会 |
| `~/.claude/plugins/installed_plugins.set-aside.<date>.<hash>.json`、`~/.claude/plugins/installed_plugins.unreadable.<date>.<hash>.kept` | Claude Code が削除したプラグインインストールレコード、または読み込めなかったファイルのコピー。何もそれらを読み込み直しません |
| `~/.claude/session-env/` | フックが [`CLAUDE_ENV_FILE`](https://code.claude.com/docs/ja/hooks#persist-environment-variables) を通じて各セッション用に保存した環境変数 |
| `~/.claude/debug/`、`~/.claude/plans/`、`~/.claude/shell-snapshots/` | ユーザーに見える何もなし |
| `~/.claude/backups/` | [`~/.claude.json` の復元元](https://code.claude.com/docs/ja/errors#configuration-error-in-claude-json)として使える以前のコピー |
| `~/.claude/todos/`、`~/.claude/statsig/`、`~/.claude/logs/`、`~/.claude/image-cache/` | なし。現在のバージョンで書き込まれていないレガシーディレクトリ |

`~/.claude.json`、`~/.claude/settings.json`、`~/.claude/plugins/` は削除しないでください。これらはアカウント情報、環境設定、インストール済みプラグインを保持しています。

#### 失敗した `claude purge` を完了する

`claude purge` が `Couldn't delete` を出力した場合は、原因を修正するか、リストされた各項目に表示される指示に従ってください。その後、同じコマンドを再度実行します。対話的なリストからプロジェクトを選択した場合は、プロジェクトのパスを追加してください。

失敗したパージが v2.1.339 より前のバージョンで実行された場合は、その `Couldn't delete` リストにあるパスのうち、`~/.claude/projects/`、`~/.claude/tasks/`、`~/.claude/debug/`、`~/.claude/file-history/` 内にあるものも手動で削除してください。

## 関連リソース

* [Claude のメモリを管理する](https://code.claude.com/docs/ja/memory.md)：CLAUDE.md、rules、auto memory を書き込んで整理します
* [設定を構成する](https://code.claude.com/docs/ja/settings.md)：パーミッション、hooks、環境変数、モデルデフォルトを設定します
* [Skills を作成する](https://code.claude.com/docs/ja/skills.md)：再利用可能なプロンプトとワークフローを構築します
* [Subagents を構成する](https://code.claude.com/docs/ja/sub-agents.md)：独自のコンテキストを持つ特化したエージェントを定義します
