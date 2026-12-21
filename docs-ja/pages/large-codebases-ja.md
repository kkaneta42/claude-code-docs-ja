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

# モノレポまたは大規模コードベースで Claude Code をセットアップする

> ネストされた CLAUDE.md ファイル、スパースワークツリー、コード インテリジェンス、パッケージごとのスキルを使用して、モノレポと大規模シングルツリーコードベース向けに Claude Code を設定し、Claude が作業中のコードに焦点を当てるようにします。

大規模コードベースは、数百万行のコードを持つ 1 つのリポジトリ、または多くのパッケージを持つモノレポです。Claude Code はどのサイズでも動作しますが、コードベースが成長するにつれて、小規模プロジェクト向けにチューニングされたデフォルト設定は、タスクに関連しない命令とファイル読み取りでコンテキストウィンドウを満たし、トークンを消費して Claude のパフォーマンスを低下させます。

このガイドでは、個々の開発者とエンジニアリングチームが Claude をタスクが触れるコードベースの部分にスコープする方法を示します。各セクションでは、設定が個人用マシンに固有か、リポジトリにコミットされるかを記載しています。

## このガイドで説明する内容

[下の表](#settings-on-this-page)は各設定とその目的を一覧表示しています。[その後のファイルツリー](#the-example-monorepo)は、このページのすべてのコード例が参照するサンプルモノレポです。

### このページの設定

以下の各設定は独立しています。相互に置き換わるのではなく層状に重なるため、リポジトリに適したものを適用してください。[Claude を開始する場所を選択](#choose-where-to-start-claude)は設定ファイルが存在する場所を決定するため、最初にそれを読んでください。[すべてをまとめる](#put-it-together)はそれらすべてを組み合わせたものを示しています。

| 実行したいこと | 使用するもの |
| :- | :- |
| すべてのサブシステムをカバーする 1 つのルートファイルの代わりに、タッチするコードの規約のみを読み込む | ディレクトリごとの [CLAUDE.md ファイル](#layer-claude-md-files-by-directory) |
| 作業しないパッケージの CLAUDE.md ファイルを除外する | [`claudeMdExcludes`](#exclude-irrelevant-claude-md-files) |
| Claude がビルド出力、生成されたコード、ベンダリングされた依存関係を開くのをブロックする | `permissions.deny` の [`Read` 拒否ルール](#block-reads-of-generated-and-vendored-code) |
| ファイルをスキャンする代わりに言語サーバーを通じてシンボルの定義または呼び出し元を見つける | [コード インテリジェンス プラグイン](#reduce-file-reads-with-code-intelligence) |
| Claude がワークツリーを作成するときにタスクが必要とするディレクトリのみをチェックアウトする | [`worktree.sparsePaths`](#check-out-only-the-directories-you-need) |
| 同じセッションから兄弟パッケージまたは別のリポジトリを読み取り、編集する | [`--add-dir`](#grant-access-across-packages-or-repositories) または `additionalDirectories` |
| 関連する場合にのみ読み込まれる 1 つの領域に固有の手順を Claude に提供する | ディレクトリごとの [スキル](#add-per-directory-skills) |
| 多くのディレクトリごとの CLAUDE.md ファイルを、すべてがインストールする 1 つの規約セットに置き換える | 内部マーケットプレイスの [プラグイン](#centralize-conventions-when-layering-stops-scaling) |

> [!TIP]
>
> 任意のリポジトリでコンテキストを小さく保つワークフロー技術については、[Claude Code のベストプラクティス](https://code.claude.com/docs/ja/best-practices.md)を参照してください。その一例が[サブエージェントで調査を実行する](https://code.claude.com/docs/ja/best-practices.md#know-what-subagents-cost)ことで、これによりファイルの読み取りをメインの会話から切り離せます。組織内のすべての開発者にベースライン設定をロールアウトするには、[組織向けに Claude Code をセットアップする](https://code.claude.com/docs/ja/admin-setup.md)を参照してください。

### サンプルモノレポ

このページ全体の例は、3 つのパッケージを持つモノレポを参照しています。例が `packages/api/` を使用する場合は、`src/backend/` や `lib/core/` などの独自のサブシステムディレクトリに置き換えてください。

```text theme={null}
monorepo/
  CLAUDE.md                     # ルート命令
  packages/
    api/
      CLAUDE.md                 # API 固有の命令
      .claude/skills/
      src/
    web/
      CLAUDE.md                 # フロントエンド固有の命令
      .claude/skills/
      src/
    shared/
      CLAUDE.md                 # 共有ライブラリ命令
      src/
```

## Claude を起動する場所を選ぶ

`claude` を起動する場所によって、追加の権限付与なしで Claude が読み取りや編集を行えるファイル、起動時にコンテキストへ読み込まれる CLAUDE.md ファイル、適用されるプロジェクト設定が決まります。

| 起動場所 | ファイルアクセス | 起動時に読み込まれる CLAUDE.md | 使用する場面 |
| :- | :- | :- | :- |
| リポジトリのルート | すべてのファイル | ルートのみ。サブディレクトリのファイルは必要に応じて読み込まれる | タスクが複数のパッケージやサブシステムにまたがる場合 |
| サブディレクトリ | 追加で権限を付与するまでは、そのサブツリーのみ | そのディレクトリとその上位のディレクトリのファイル | 作業が 1 つのパッケージやサブシステムに限定される場合 |

`.claude/settings.json` のプロジェクト設定は、CLAUDE.md ファイルのように親ディレクトリから継承されることはありません。セッションがどのディレクトリの `.claude/settings.json` を読み取るかについては、[Claude Code が各ファイルを探す場所](https://code.claude.com/docs/ja/settings.md#where-claude-code-looks-for-each-file)を参照してください。

以下の各セクションでは、その設定ファイルをリポジトリのルートに置くべきか、起動するサブディレクトリに置くべきか、またコミットするかローカルに保持するかを示しています。

## ディレクトリごとに CLAUDE.md ファイルを層状にする

大規模コードベースでは、リポジトリルートの単一の CLAUDE.md は、すべてのサブシステムの規約をカバーするために成長する傾向があり、現在のタスクに関連しない命令でコンテキストを消費するか、有用であるには一般的すぎます。命令をディレクトリごとのファイルに分割すると、Claude はリポジトリ全体のルールと、作業中のコードの規約のみを読み込みます。

Claude Code は起動時に作業ディレクトリとその上位のディレクトリから [CLAUDE.md](https://code.claude.com/docs/ja/memory.md) ファイルを読み込み、その後、各サブディレクトリのファイルを[オンデマンド](https://code.claude.com/docs/ja/memory.md#how-claude-md-files-load)で読み込みます。ルートファイルはリポジトリ全体のルールを設定し、各サブディレクトリは独自のルールを追加します。

一般的な分割は 2 つのレベルです。

* **ルート `CLAUDE.md`**: コーディング標準やコミット規約など、どこにでも適用される命令
* **サブディレクトリごとの `CLAUDE.md`**: その領域のスタックに固有の規約。モノレポではパッケージごとに 1 つ。大規模シングルツリーでは `src/db/` や `src/api/` などのサブシステムごとに 1 つ

これらのファイルをリポジトリにコミットして、チームメイトが継承するようにします。各ディレクトリの所有者は通常、そのファイルを保守します。

既にチェックインされているファイルをトリミングするには、[`/doctor` チェックアップ](https://code.claude.com/docs/ja/memory#my-claude-md-is-too-large)を実行します。ルート `CLAUDE.md` はすべてのパッケージに適用されるルールを保持します。

```markdown CLAUDE.md theme={null}
パッケージスクリプトはモノレポルートではなく、パッケージディレクトリから実行します。
コミットサブジェクトにパッケージ名をプレフィックスします。例えば `api: add rate limiting`。
packages/*/generated/ の下のファイルを編集しないでください。代わりにパッケージで `npm run codegen` を実行します。
```

各サブディレクトリの `CLAUDE.md`（ここでは `packages/api/CLAUDE.md`）は、その領域に固有の規約を追加します。

```markdown packages/api/CLAUDE.md theme={null}
何かを実行する前に `.env.example` を `.env` にコピーします。テストと開発サーバーはそれなしでは失敗します。
Knex クエリビルダーでデータベースクエリを記述します。ルートハンドラーに生の SQL 文字列を入れないでください。
マイグレーションがマージされた後は編集しないでください。代わりに新しいマイグレーションを追加します。
```

`packages/api/` から Claude を開始すると、`packages/api/CLAUDE.md` とルート `CLAUDE.md` の両方が読み込まれます。Claude はローカル命令をリポジトリ全体のルールと一緒に見て、`packages/web/` からの命令はコンテキストに含まれません。同じことは非モノレポツリーのすべてのサブディレクトリに当てはまります。どのファイルが読み込まれたかを確認するには、[`/context all`](https://code.claude.com/docs/ja/commands#all-commands) を実行して、**Memory files** の下のリストを確認します。

コードベースとモデルが変わるにつれて、ファイルを最新に保つためのいくつかの方法があります。

* **プルリクエストで確認**: CLAUDE.md の編集を他のドキュメント変更と同じように扱い、規約がコードを追跡するようにします
* **主要なモデルリリース後に再検討**: 古いモデルの制限を回避した命令は、新しいモデルがケースを独自に処理すると、オーバーヘッドになる可能性があります。例えば、単一ファイルのリファクタリングを強制するルールは、制限がなくなると削除できます
* **Stop フックを追加して更新を提案**: [`Stop` フック](https://code.claude.com/docs/ja/hooks#stop)は Claude が応答を終了したときにセッショントランスクリプトへのパスを受け取るため、スクリプトはセッションを確認し、ギャップが新鮮なうちに CLAUDE.md の更新を提案できます

CLAUDE.md ファイルがどのように読み込まれ、相互作用するかについての詳細は、[メモリとプロジェクト命令](https://code.claude.com/docs/ja/memory.md)を参照してください。

### ディレクトリごとの CLAUDE.md とパススコープルールの選択

ディレクトリごとの `CLAUDE.md` ファイルと [パススコープルール](https://code.claude.com/docs/ja/memory.md#path-specific-rules)の下の `.claude/rules/` の両方により、ツリーの一部に命令をターゲットできます。ファイルが存在する場所と読み込まれるタイミングが異なります。

| アプローチ | ファイルの場所 | 読み込まれるタイミング | 使用する場合 |
| :- | :- | :- | :- |
| ディレクトリごとの `CLAUDE.md` | ディレクトリ内、そのコードと一緒に | そのディレクトリから開始したときの起動時、またはオンデマンド | ディレクトリ所有者が独自の規約を保守します。命令はコードでバージョン管理されます |
| `.claude/rules/` のパススコープルール | リポジトリルートの中央 `.claude/` | [オンデマンド](https://code.claude.com/docs/ja/memory.md#path-specific-rules)。例えば、Claude がルールの `paths:` グロブに一致するファイルに対して Read、Write、または Edit ツールを使用したとき | すべての規約を 1 つの場所に置きたい、または同じルールが多くの散在したパスに適用される |

スキルもカバーする比較については、[同様の機能を比較](https://code.claude.com/docs/ja/features-overview.md#compare-similar-features)を参照してください。

### 関連のない CLAUDE.md ファイルを除外する

リポジトリルートから Claude を開始すると、各サブディレクトリの CLAUDE.md はセッション中に[オンデマンドで読み込まれる](https://code.claude.com/docs/ja/memory.md#how-claude-md-files-load)場合があります。`claudeMdExcludes` 設定は特定のファイルをパスまたはグロブパターンでスキップして、読み込まれないようにします。

他のチームのパッケージ、レガシーコード、ベンダリングされたサブツリーなど、作業しないディレクトリに使用します。除外リストは静的で、タスクごとのスイッチではありません。今日は 1 つのパッケージに焦点を当て、明日は別のパッケージに焦点を当てるには、除外を編集する代わりに [そのパッケージのディレクトリから Claude を開始](#choose-where-to-start-claude)してください。

これらの除外をご自身のみに使用する場合は、`.claude/settings.local.json` に設定を配置します。Claude Code はこのファイルに設定を保存するときに、このファイルをグローバルの gitignore に追加します。ここで手動で作成しているため、gitignore に自分で追加してください。パターンはグロブ構文を使用して絶対ファイルパスに対してマッチするため、相対スタイルのパターンを `**/` で開始して、ツリーのどこにでもマッチするようにします。以下の例は他のチームが所有するパッケージを除外します。

```json .claude/settings.local.json theme={null}
{
  "claudeMdExcludes": [
    "**/packages/web/**"
  ]
}
```

これはそのパッケージの下のすべての CLAUDE.md とルールファイルをスキップします。ルート CLAUDE.md と作業するパッケージは通常どおり読み込まれます。

これらのパターンは他の一般的なケースをカバーしています。

* `"**/packages/*/CLAUDE.md"`: ルートを保持しながら、すべてのパッケージの CLAUDE.md を除外します
* `"**/packages/legacy-*/**"`: グロブに一致する名前のすべてのパッケージを除外します。ルールを含みます
* `"/home/user/monorepo/legacy/CLAUDE.md"`: 絶対パスで 1 つの特定のファイルを除外します

`claudeMdExcludes` は任意の[設定スコープ](https://code.claude.com/docs/ja/settings.md#where-settings-live)（ユーザー、プロジェクト、ローカル、または管理）で設定できます。配列はスコープ全体でマージされるため、チームはプロジェクトレベルのデフォルトを設定し、個人はローカルの上書きを追加できます。組織が[管理 CLAUDE.md ファイル](https://code.claude.com/docs/ja/memory.md#deploy-organization-wide-claude-md)をデプロイしている場合、どのスコープでパターンを設定していても、そのファイルに一致するパターンによってスキップされることはありません。

完全な除外ドキュメントについては、[特定の CLAUDE.md ファイルを除外](https://code.claude.com/docs/ja/memory.md#exclude-specific-claude-md-files)を参照してください。

## Claude が読む内容を削減する

命令は Claude のコンテキストに入るもののほんの一部です。ファイル読み取りは、コードベースとともに成長するもう 1 つのコストです。以下の設定は関連のないパスの読み取りをブロックし、徹底的なファイルスキャンを言語サーバーのルックアップに置き換えます。

### 生成されたコードとベンダリングされたコードの読み取りをブロックする

Claude のコンテンツ検索はデフォルトで `.gitignore` を尊重するため、`node_modules/`、`dist/`、`build/` などのそこにリストされているパスは、検索結果から除外されます。

ベンダリングされた SDK やコミットされた生成コードなど、チェックインされているパスについては、`permissions.deny` に `Read` 拒否ルールを追加して、Claude がそれらのファイルを開くのをブロックします。

拒否ルールは、リポジトリで作業するすべての人、あなただけ、またはマシン上のすべてのセッションに適用できます。これは、どの設定ファイルに配置するかによって異なります。

* **リポジトリで作業するすべての人**: ルールを `.claude/settings.json` にコミットします。Claude をそこから開始する場合はリポジトリルートに配置するか、サブディレクトリから開始する場合は各パッケージの `.claude/` に配置します。このページの他のプロジェクト設定と同様に、そのファイルは親ディレクトリから継承されません。
* **自分だけ**: リポジトリルートで `.claude/settings.local.json` を使用します。これは開始ディレクトリに関係なく、リポジトリ内のすべての CLI セッションで読み込まれます。ただし、Windows など Claude Code が[リポジトリルートを使用しない](https://code.claude.com/docs/ja/settings.md#where-claude-code-looks-for-each-file)場合は除きます。

  例の `Read(./**/vendor/**/*)` のような相対パターンは、引き続きリポジトリルートではなく[セッションの現在の作業ディレクトリを基準にアンカーされます](https://code.claude.com/docs/ja/permissions.md#read-and-edit)。サブディレクトリからセッションを開始する場合は、このファイルのルールを `Read(//absolute/path/to/repo/**/vendor/**/*)` のような `//` で始まる絶対パスとして記述してください。
* **すべての人、すべてのセッションで強制**: [管理設定](https://code.claude.com/docs/ja/managed-settings.md)でルールを設定します。ユーザーとプロジェクト設定はこれをオーバーライドできません。

以下の例はビルドアーティファクトとベンダリングされた SDK をブロックします。そのディレクトリパターンは `/**` ではなく `/**/*` で終わるため、各ルールはディレクトリ内のすべてをカバーしますが、ディレクトリ自体はカバーしません。Claude はその後、`ls dist` や `cd build` などでこれらのディレクトリをリストしたり、そこに移動したりできます。

```json .claude/settings.json theme={null}
{
  "permissions": {
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)",
      "Read(./**/*.generated.*)",
      "Read(./**/vendor/**/*)"
    ]
  }
}
```

拒否ルールは Claude の組み込みファイルツールをカバーします。Bash では、拒否されたパスが引数として現れる場合に、Claude Code が認識するファイルコマンド（`cat` や `head` など）を[カバーできます](https://code.claude.com/docs/ja/permissions.md#what-read-and-edit-rules-cover)。また、`< file` などの[リダイレクション](https://code.claude.com/docs/ja/permissions.md#redirections)のターゲットもカバーできます。

Claude Code は、組み込みの Grep および Glob ツールの結果から拒否されたパスを除外するために最善の努力も行います。`grep -r` や `find` などの Bash 検索を拒否されたファイルを含むディレクトリに対して実行すると、その出力にそれらが含まれます。完全なパターン構文については、[Read および Edit 権限ルール](https://code.claude.com/docs/ja/permissions.md#read-and-edit)を参照してください。

### コード インテリジェンスでファイル読み取りを削減する

大規模コードベースでは、シンボルが定義または使用されている場所を見つけることは、多くのファイル読み取りと grep 呼び出しを消費する可能性があります。[コード インテリジェンス プラグイン](https://code.claude.com/docs/ja/plugins/code-intelligence.md)は Claude を言語サーバーに接続して、ツリーをスキャンする代わりに、定義にジャンプしたり、参照を見つけたり、型エラーを直接表示したりできます。

公式マーケットプレイスには TypeScript、Python、Go、Rust、その他の一般的な言語用のプラグインがあります。VS Code 拡張機能またはデスクトップアプリでは、[プラグインをインストールする](https://code.claude.com/docs/ja/plugins/install.md#install-a-plugin)の手順に従ってインストールします。ターミナルでは、`claude` を実行して Claude Code を起動し、そのプロンプトで以下を入力して TypeScript プラグインをインストールします。

```shell theme={null}
/plugin install typescript-lsp@claude-plugins-official
```

インストールが失敗した場合は、Claude Code が報告するメッセージに該当する項目を確認します。

* `Marketplace "claude-plugins-official" not found`: `/plugin marketplace add anthropics/claude-plugins-official` でマーケットプレイスを追加してから、インストールを再試行します。
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`: マーケットプレイスカタログのローカルコピーが古くなっている可能性があります。`/plugin marketplace update claude-plugins-official` で更新してから、インストールを再試行します。再試行しても同じメッセージが表示される場合は、[Plugin not found in marketplace](https://code.claude.com/docs/ja/plugins/troubleshooting.md#plugin-not-found-in-marketplace) を参照してください。

リポジトリ内のすべての人に対してプラグインをオンにするには、[`enabledPlugins` プロジェクト設定](https://code.claude.com/docs/ja/settings-reference#plugin-settings)に追加します。ただし、各自が[インストールする](https://code.claude.com/docs/ja/plugins/loading.md#enabled-in-project-settings-but-not-installed)必要があります。

コード インテリジェンス プラグインには、各開発者のマシンに言語の言語サーバーバイナリが必要です。[各言語が必要とするバイナリ](https://code.claude.com/docs/ja/plugins/code-intelligence.md)を参照してください。公式マーケットプレイスからのインストールには、マーケットプレイスがホストされている GitHub へのネットワークアクセスが必要です。制限されたネットワークでは、代わりに[内部 Git ホストまたはローカルパスからマーケットプレイスを追加](https://code.claude.com/docs/ja/plugins/install.md#add-a-marketplace)してください。

これは上記の `claudeMdExcludes` と `Read` 拒否ルールとよく組み合わされます。これらは関連のないコンテンツをコンテキストから除外し、コード インテリジェンスは Claude が定義を見つけるために残りを読むのを防ぎます。

## ワークツリーとファイルアクセスをスコープする

これらの設定は、ワークツリーでディスク上にあるもの、および開始ポイントを超えて Claude が読み取り、書き込みできるディレクトリを制御します。

### 必要なディレクトリのみをチェックアウトする

`--worktree` フラグは新しい git worktree でセッションを開始して、変更がメインチェックアウトから分離されたままになるようにします。デフォルトではリポジトリ全体をチェックアウトします。大規模リポジトリでは、`worktree.sparsePaths` 設定は git sparse-checkout を使用して、リストされたディレクトリとルートレベルのファイルをディスクに書き込むため、worktree はより速く開始し、より少ないスペースを使用します。

このディレクトリで作業するすべての人が同じパスを必要とする場合は、設定を `.claude/settings.json` にコミットします。自分用にパスを追加するには、`.claude/settings.local.json` を使用します。リストはスコープ全体でマージされるため、ローカルファイルはコミットされたリストにパスを追加できますが、削除することはできません。

このページの JSON の例は、一度に 1 つの設定を示しています。`.claude/settings.json` に既に `permissions.deny` ルールなどの他のキーが含まれている場合は、ファイルを置き換えるのではなく、`worktree` キーをそれらと一緒に追加します。[まとめる](#put-it-together)は結合された結果を示しています。

以下の例はコミットされたファイルを示しています。

```json .claude/settings.json theme={null}
{
  "worktree": {
    "sparsePaths": [
      ".claude",
      "packages/api",
      "packages/shared"
    ]
  }
}
```

Claude が worktree を作成するとき、フルツリーの代わりに `.claude/`、`packages/api/`、`packages/shared/` をチェックアウトします。`sparsePaths` のパスはリポジトリルートからの相対パスです。

これは特に[サブエージェント ワークツリー分離](https://code.claude.com/docs/ja/worktrees.md#isolate-subagents-with-worktrees)に役立ちます。サブエージェントはサブタスク用に生成される並列 Claude インスタンスで、ワークツリーで実行されるそれぞれは、フルツリーの代わりに軽量チェックアウトを取得します。セッション内のすべてのワークツリーは同じ `sparsePaths` を共有するため、1 つのサブエージェントが `packages/api/` を必要とし、別のサブエージェントが `packages/web/` を必要とする場合は、両方をリストします。

`sparsePaths` にはディレクトリをリストし、個別のファイルはリストしません。`package.json`、`tsconfig.base.json`、ロックファイルなどのルートレベルのファイルは、リストするディレクトリと一緒に常にチェックアウトされます。ルートレベルのディレクトリはそうではないため、ワークツリー内でリポジトリルートの `.claude/settings.json` または `.claude/rules/` を利用可能にしたい場合は、リストに `.claude` を含めます。プロジェクトスキル、エージェント、コマンドについては、[ワークツリーがメインチェックアウトと共有するもの](https://code.claude.com/docs/ja/worktrees.md#what-worktrees-share-with-the-main-checkout)を参照してください。

> [!NOTE]
>
> Sparse checkout では、sparse worktree が存在する間、git がリポジトリの共有 `.git/config` で `extensions.worktreeConfig` を有効にする必要があります。Claude Code は最後の worktree が削除された後にそのエントリを削除しますが、それは Claude Code が追加した場合のみです。

`node_modules` などの大規模ディレクトリをワークツリー全体で複製するのを避けるには、同じ `.claude/settings.json` で `sparsePaths` を `symlinkDirectories` とペアにします。

```json .claude/settings.json theme={null}
{
  "worktree": {
    "sparsePaths": [
      ".claude",
      "packages/api",
      "packages/shared"
    ],
    "symlinkDirectories": [
      "node_modules"
    ]
  }
}
```

これは各ワークツリーの `node_modules/` からメインリポジトリのコピーへのシンボリックリンクを作成し、ディスク上で複製するのではなく。

> [!NOTE]
>
> `sparsePaths` と `symlinkDirectories` 設定は、ワークツリーが作成される前に開始ディレクトリから読み込まれます。作成後、セッションの作業ディレクトリはワークツリールートで、起動したサブディレクトリではありません。したがって、ワークツリー内のプロジェクト設定はワークツリールートの `.claude/settings.json`（リポジトリルートのファイルのチェックアウトされたコピー）から読み込まれます。許可ルールやフックなど、ワークツリー内で必要な他の設定は、リポジトリルートの `.claude/settings.json` に配置します。

完全なワークツリー設定リファレンスについては、[ワークツリー設定](https://code.claude.com/docs/ja/settings-reference.md#worktree)を参照してください。

### パッケージまたはリポジトリ全体でアクセスを付与する

このセクションは、サブディレクトリから Claude を開始するとき、またはタスクが複数のチェックアウトにまたがるときに適用されます。単一の大規模ツリーのリポジトリルートから開始する場合、Claude はすでにすべてのファイルにアクセスでき、これをスキップできます。

`packages/api/` から Claude を開始すると、そのディレクトリ内のファイルを読み取り、書き込みできます。タスクが `api` と `web` の両方がインポートする共有型を更新するなど、パッケージ全体の変更を必要とする場合は、兄弟ディレクトリへのアクセスを付与する必要があります。同じメカニズムは、別にチェックアウトされたリポジトリへのアクセスを付与します。

`.claude/settings.json` の `additionalDirectories` 設定は、作業ディレクトリの外のディレクトリへのアクセスを Claude に与えます。以下の例は 2 つの兄弟パッケージへのアクセスを付与します。

```json packages/api/.claude/settings.json theme={null}
{
  "permissions": {
    "additionalDirectories": [
      "../shared",
      "../web"
    ]
  }
}
```

相対パスは Claude を開始するディレクトリに対して解決されます。この設定では、Claude は `packages/api/` から作業しながら `packages/shared/` と `packages/web/` のファイルを読み取り、編集できます。

設定を編集せずに実行時にディレクトリを付与することもできます。Claude を開始するときに `--add-dir` を渡すことで。

```bash theme={null}
claude --add-dir ../shared
```

ディレクトリを追加する方法に関係なく、Claude はそのファイルを読み取り、編集できます。ディレクトリの CLAUDE.md、`.claude/rules/` ファイル、スキルも読み込まれるかどうかは、追加方法によって異なります。

| 追加方法 | CLAUDE.md とルールを読み込む | スキルを読み込む |
| :- | :- | :- |
| `additionalDirectories` 設定 | しない | [`.claude/settings.local.json` で設定した場合](https://code.claude.com/docs/ja/permissions#load-skills-from-a-listed-directory)（v2.1.349 以降） |
| `--add-dir` フラグまたは `/add-dir` コマンド | 以下の環境変数を設定した場合のみ | はい |

`--add-dir` または `/add-dir` で追加されたディレクトリから CLAUDE.md とルールファイルを読み込むには、`CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` 環境変数を設定します。

```bash theme={null}
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared
```

環境変数は `additionalDirectories` 設定にリストされているディレクトリには影響しません。詳細については、[追加ディレクトリから読み込む](https://code.claude.com/docs/ja/memory.md#load-from-additional-directories)を参照してください。

この領域のすべての人が必要とする兄弟ディレクトリについては、`additionalDirectories` を `.claude/settings.json` にコミットします。個人的な選択または 1 回限りのアクセスについては、`.claude/settings.local.json` を使用するか、起動時に `--add-dir` を渡します。

## ディレクトリごとのスキルを追加する

任意のサブディレクトリは、独自のスタックにスコープされた[スキル](https://code.claude.com/docs/ja/skills.md)を定義できます。スキルは Claude が関連性があると判断したときにオンデマンドで読み込まれます。

スキルはディレクトリ内の `.claude/skills/` の下に存在します。その領域のコードと一緒にコミットして、リポジトリをクローンした誰もがそれらを取得できるようにします。モノレポでは、パッケージごとに 1 つのスキルセットを持つことができます。大規模な単一ツリーコードベースでは、`src/db/.claude/skills/` などのサブシステムごとに 1 つのセットを持つことができます。

サブディレクトリ内にスキルディレクトリを作成します。

```bash theme={null}
mkdir -p packages/api/.claude/skills/api-testing
```

次に、そのディレクトリ内に `SKILL.md` を書きます。ここでは `packages/api/.claude/skills/api-testing/SKILL.md` です。この例は Claude に API パッケージのテストパターンを教えます。

```markdown packages/api/.claude/skills/api-testing/SKILL.md theme={null}
---
name: api-testing
description: Testing patterns for the API package. Use when writing or modifying tests in packages/api/.
---

## Test structure

Tests are in `src/__tests__/` mirroring the `src/` directory structure.
Each route file has a corresponding `.test.ts` file.

## Running tests

- All tests: `npm test`
- Single file: `npm test -- src/__tests__/routes/users.test.ts`
- Watch mode: `npm test -- --watch`

## Test utilities

- `src/__tests__/helpers/db.ts`: provides `setupTestDb()` and `teardownTestDb()` for database tests
- `src/__tests__/helpers/auth.ts`: provides `createTestUser()` and `getAuthToken()` for authenticated endpoints

## Patterns

- Use `supertest` for HTTP assertions, not raw fetch
- Always wrap database tests in a transaction that rolls back
- Mock external services in `src/__tests__/mocks/`
```

別のサブディレクトリも同じ方法で異なるスキルを保持します。`packages/web/.claude/skills/component-patterns/` はフロントエンドのコンポーネント規約を説明します。Claude が `packages/api/` のファイルで作業するときは、api-testing スキルを[読み込むことができます](https://code.claude.com/docs/ja/skills.md#discovery-from-parent-and-nested-directories)。`packages/web/` のファイルで作業するときは、component-patterns スキルを読み込むことができます。

配置の代わりにファイルパターンでスキルをスコープすることもできます。[`paths` フロントマターフィールド](https://code.claude.com/docs/ja/skills#frontmatter-reference)はグロブパターンを受け取り、Claude は一致するファイルで作業するときに自動的にスキルを読み込みます。これは、リポジトリルートの `.claude/skills/` に存在するものの特定のファイルにのみ適用されるスキル、たとえば `**/migrations/**` にスコープされたデータベースマイグレーションスキルなどに使用します。

スキルの作成と整理の詳細については、[スキル](https://code.claude.com/docs/ja/skills.md)を参照してください。

### スキルを発見可能に保つ

スキルが多くのディレクトリに分散すると、Claude が選択できるリストが大きくなる可能性があります。Claude は発見されたすべてのスキルの名前と説明を読むことでスキルを選択し、選択されたスキルの完全なコンテンツのみがコンテキストに読み込まれます。このセクションでは、そのリストを小さく保つ方法について説明します。

スコープ内のスキルは、Claude をどこから開始するかによって異なります。

* **`packages/api/` などのサブディレクトリから**: そのディレクトリのスキル、リポジトリルートまでのすべての親、およびユーザーとエンタープライズレベル
* **リポジトリルートから**: ルートスキル、およびセッション中に Claude が接触するサブディレクトリのスキル。これは数百に蓄積する可能性があります
* **[`--add-dir`](#grant-access-across-packages-or-repositories) でシブリングを追加した後**: そのシブリングのスキルも読み込まれます

名前は常に読み込まれますが、[スキルが多い場合、一部のスキルはその説明全体を失います](https://code.claude.com/docs/ja/skills.md#skill-descriptions-are-cut-short)。これにより、Claude がスキルを適用するかどうかを決定するために使用するキーワードが削除される可能性があります。説明を短く保ち、「`packages/api/` でテストを書いたり変更したりするとき」のようなリクエストに含まれる単語で始めます。

PR 規約やデプロイチェックリストなど、多くのディレクトリが共有するスキルの場合、リポジトリルートの `.claude/skills/` に配置して、任意の開始ディレクトリから読み込まれるようにします。共有スキルが独自のバージョン履歴を必要とするか、リポジトリ間で機能する必要がある場合は、代わりに[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)としてパッケージ化します。プラグインスキルは `plugin-name:skill-name` 名前空間を使用するため、ディレクトリごとのスキルと衝突することはありません。プラットフォームチームは 1 つの場所でそれらをバージョン管理および更新できます。

使用されていないスキルを見つけるには、OpenTelemetry [ログエクスポーター](https://code.claude.com/docs/ja/monitoring-usage.md)を有効にして `OTEL_LOG_TOOL_DETAILS=1` を設定し、スキル名が秘匿化されずに逐語的に記録されるようにします。[`skill_activated` イベント](https://code.claude.com/docs/ja/monitoring-usage#skill-activated-event)はその `skill.name` 属性のすべての呼び出しを記録し、`invocation_trigger` はコマンド、Claude、またはネストされたスキルが呼び出したかどうかを記録します。これにより、統合または廃止するものを判断できます。

## レイアリングが拡張を停止したときに規約を一元化する

ディレクトリごとの CLAUDE.md ファイルは、コードベースが成長するにつれて管理が難しくなる可能性があります。規約は漂流し、ファイルは古くなり、誰もルートを所有していません。これを解決することは通常、各開発者が独自の領域で作業するのではなく、リポジトリの Claude Code セットアップを保守するチームに該当します。

常に読み込まれる CLAUDE.md から規約と参照コンテンツを、タスクに関連する場合にのみ読み込まれるメカニズムに移動します。

* [スキル](https://code.claude.com/docs/ja/skills.md): Claude がタスクに関連する場合にのみ読み込む参照資料
* [プラグイン](https://code.claude.com/docs/ja/plugins/overview.md): プラットフォームチームが一元的に所有し、[管理設定を通じて全員にインストールできる](https://code.claude.com/docs/ja/plugins/org.md#pre-install-and-require-plugins)、スキル、フック、コマンドのバージョン管理されたバンドル
* [MCP サーバー](https://code.claude.com/docs/ja/mcp.md): 組織がすでにリポジトリ上でコード検索または RAG インデックスを実行している場合は、MCP ツールとして公開して、Claude がファイルを直接読む代わりにクエリを実行するようにします

プラットフォームチームがこれらを一元的に適用する方法については、[サーバー管理設定またはエンドポイント管理設定](https://code.claude.com/docs/ja/server-managed-settings.md#choose-between-server-managed-and-endpoint-managed-settings)を参照してください。

### セッション開始時に正しいプラグインを推奨する

規約がプラグインに存在すると、チームメイトがツリーの不慣れな部分で Claude を開始しても、その領域の所有者が保守するプラグインについてのシグナルがありません。[`SessionStart` フック](https://code.claude.com/docs/ja/hooks#sessionstart)はこのギャップを埋めることができます。フックが stdout に出力するプレーンテキストはすべて、最初のプロンプトの前に Claude のコンテキストに追加されるためです。

たとえば、[フック入力](https://code.claude.com/docs/ja/hooks.md#common-input-fields)から起動ディレクトリを読み取り、リポジトリにコミットされたパスからプラグインへのマップで検索し、Claude が最初の応答で中継する推奨事項を出力するスクリプトを書くことができます。フックを書き込み、登録する方法については、[フックでアクションを自動化する](https://code.claude.com/docs/ja/hooks-guide.md)を参照してください。

## すべてをまとめる

以下の組み合わせ設定はモノレポレイアウトを使用します。同じファイルは大規模シングルツリーのすべてのサブディレクトリで機能します。各サブディレクトリの `.claude/settings.json` はルートファイルに層状にされるのではなく、自己完結型である必要があります。

例は `worktree`、`additionalDirectories`、`.claude/settings.json` の `Read` 拒否ルールをコミットして、`packages/api/` のすべての開発者が同じ兄弟アクセス、スパースパス、除外を取得するようにします。以下のファイルは `packages/api/` のコミットされたエリアごとの設定です。

```json packages/api/.claude/settings.json theme={null}
{
  "worktree": {
    "sparsePaths": [
      ".claude",
      "packages/api",
      "packages/shared"
    ],
    "symlinkDirectories": [
      "node_modules"
    ]
  },
  "permissions": {
    "additionalDirectories": [
      "../shared"
    ],
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)"
    ]
  }
}
```

このセッションは `packages/api/` から開始するため、兄弟パッケージの CLAUDE.md ファイルはすでにスコープ外であるため、`claudeMdExcludes` はここで必要ありません。ルートからセッションも開始する場合は、代わりにリポジトリルートの `.claude/settings.local.json` に追加します。

`additionalDirectories` エントリは `packages/api/` から直接 Claude を開始するときに適用されます。このセッションから作成されたワークツリー内では、作業ディレクトリはワークツリールートであるため、この設定ファイルは読み込まれません。兄弟パッケージはこのエントリがなくてもワークツリー内で既にアクセス可能ですが、[ワークツリー設定に関する注記](#check-out-only-the-directories-you-need)で説明しているように、拒否ルールはワークツリーセッションに読み込まれるよう、リポジトリルートの `.claude/settings.json` に 2 番目のコピーが必要です。

```json .claude/settings.json theme={null}
{
  "permissions": {
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)"
    ]
  }
}
```

セットアップ後、リポジトリはこのレイアウトを持ちます。

```text theme={null}
monorepo/
  CLAUDE.md
  .claude/settings.json                           # ワークツリーセッション用の拒否ルール
  packages/
    api/
      CLAUDE.md
      .claude/settings.json                       # ワークツリー、additionalDirectories、拒否ルール
      .claude/skills/api-testing/SKILL.md
    web/
      CLAUDE.md
      .claude/skills/component-patterns/SKILL.md
    shared/
      CLAUDE.md
```

このセットアップで `packages/api/` から Claude を開始すると。

* ルート CLAUDE.md と `packages/api/CLAUDE.md` を読み込み、`packages/web/CLAUDE.md` をスキップ
* `packages/api/` と `packages/shared/` のファイルを読み取り、編集できます
* `packages/api/` の `dist/` と `build/` の下のビルド出力の読み取りをスキップ
* オンデマンドで利用可能な api-testing スキルを持ちます
* `.claude/`、`packages/api/`、`packages/shared/`、ルートレベルのファイルを含むワークツリーを作成し、ルート設定ファイルからワークツリー全体に適用される拒否ルール

## パッケージにまたがる変更をスコープし、計画する

上記の設定は Claude が見るものを制御します。共有型を更新し、それを使用するすべての呼び出しサイトを更新するなど、単一の変更が複数のパッケージに触れる場合、タスクをスコープし、シーケンスする方法も結果に影響します。

クロスパッケージの変更を一貫性のあるものに保つのに役立つ 2 つの技術があります。

* **1 つのセッションで Claude に全体の変更を与える**: 共有編集とその呼び出しサイトを一緒に引き渡すことで、各編集の背後にある決定を一貫性のあるものに保ちます。パッケージごとに再導出するのではなく
* **編集する前に計画する**: [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode) で最初に計画すると、Claude は計画をファイルに書き込みます。クロスパッケージの長いセッションでは、進行に伴って[コンテキストが圧縮](https://code.claude.com/docs/ja/context-window.md#what-survives-compaction)されます。Claude Code は各コンテキスト圧縮の後に計画ファイルを再注入するため、会話履歴が残らない可能性がある場合でも計画は保持されます。

## 次のステップ

このセットアップが完了したら、それを改善できます。

* [フック](https://code.claude.com/docs/ja/hooks-guide.md)を使用して、Claude がファイルを編集した後、ディレクトリごとのリンターまたは型チェッカーを実行
* [コストを効果的に管理](https://code.claude.com/docs/ja/costs.md)を確認して、コードベースサイズがトークン使用量にどのように影響するか、および広範なロールアウト前に支出制限を設定する方法を理解
* Claude ブログの [Claude Code が大規模コードベースでどのように機能するか](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start)を読んで、組織的なロールアウトパターンと所有権モデルについて学びます。このページのリポジトリごとの設定の上に位置します。
