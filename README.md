# Claude Code 日本語ドキュメント

Claude Code公式ドキュメントの日本語版を自動更新・管理するリポジトリです。

## ドキュメント

日本語ドキュメントは [`docs-ja/`](docs-ja/index.md) を参照してください。

## 自動更新

- **ソース**: https://code.claude.com/docs/ja/
- **更新頻度**: 毎日 9:00 JST（GitHub Actions）
- **処理**: llms.txt解析 → 全ページダウンロード → 差分検知 → 自動コミット

## 更新ログ

<!-- UPDATE_LOG_START -->

<details>
<summary>2026-12-16</summary>

**変更ファイル:**

```
 docs-ja/pages/admin-setup-ja.md                    |    6 +-
 docs-ja/pages/agent-teams-ja.md                    |   14 +-
 docs-ja/pages/agent-view-ja.md                     |    2 +-
 docs-ja/pages/amazon-bedrock-ja.md                 |    6 +-
 docs-ja/pages/artifacts-ja.md                      |    8 +-
 docs-ja/pages/authentication-ja.md                 |    2 +-
 docs-ja/pages/champion-kit-ja.md                   |   10 +-
 docs-ja/pages/changelog.md                         |  107 ++
 docs-ja/pages/channels-ja.md                       |    8 +-
 docs-ja/pages/channels-reference-ja.md             |    4 -
 docs-ja/pages/chrome-ja.md                         |    2 +-
 docs-ja/pages/claude-apps-gateway-config-ja.md     |   23 +-
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     |    6 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |   13 +-
 docs-ja/pages/claude-apps-gateway-on-aws-ja.md     |    2 +-
 docs-ja/pages/claude-code-on-the-web-ja.md         |    2 +-
 docs-ja/pages/cli-reference-ja.md                  |    2 +-
 docs-ja/pages/code-mode-ja.md                      |    2 +-
 docs-ja/pages/code-review-local-ja.md              |    4 +-
 docs-ja/pages/commands-ja.md                       |   11 +-
 docs-ja/pages/common-workflows-ja.md               |    2 +-
 docs-ja/pages/costs-ja.md                          |   54 +-
 docs-ja/pages/data-usage-ja.md                     |    2 +-
 docs-ja/pages/deep-links-ja.md                     |    2 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |   23 +-
 docs-ja/pages/desktop-ja.md                        | 1878 +++-----------------
 docs-ja/pages/desktop-quickstart-ja.md             |    2 +-
 docs-ja/pages/desktop-scheduled-tasks-ja.md        |    2 +-
 docs-ja/pages/desktop-ssh-admin-ja.md              |  551 +++++-
 docs-ja/pages/desktop-ssh-ja.md                    |  217 ++-
 docs-ja/pages/desktop-ssh-troubleshooting-ja.md    |  425 ++++-
 docs-ja/pages/devcontainer-ja.md                   |    6 +-
 docs-ja/pages/env-vars-ja.md                       |   25 +-
 docs-ja/pages/errors-ja.md                         |   75 +-
 docs-ja/pages/fast-mode-ja.md                      |    2 +-
 docs-ja/pages/feature-availability-ja.md           |    5 +-
 docs-ja/pages/fullscreen-ja.md                     |    2 +
 docs-ja/pages/gateways-ja.md                       |    4 +-
 docs-ja/pages/github-actions-cloud-providers-ja.md |    6 +-
 docs-ja/pages/glossary-ja.md                       |    4 +-
 docs-ja/pages/google-vertex-ai-ja.md               |    4 +-
 docs-ja/pages/headless-ja.md                       |    1 +
 docs-ja/pages/hipaa-setup-ja.md                    |   31 +-
 docs-ja/pages/hooks-ja.md                          |   15 +-
 docs-ja/pages/how-claude-code-works-ja.md          |    4 +-
 docs-ja/pages/interactive-mode-ja.md               |   10 +-
 docs-ja/pages/keybindings-ja.md                    |    3 +-
 docs-ja/pages/large-codebases-ja.md                |    2 +-
 docs-ja/pages/llm-gateway-connect-ja.md            |   16 +-
 docs-ja/pages/llm-gateway-protocol-ja.md           |   14 +-
 docs-ja/pages/llm-gateway-rollout-ja.md            |    2 +-
 docs-ja/pages/managed-settings-ja.md               |    6 +-
 docs-ja/pages/mcp-ja.md                            |   49 +-
 docs-ja/pages/memory-ja.md                         |   11 +-
 docs-ja/pages/model-config-ja.md                   |   18 +-
 docs-ja/pages/monitoring-usage-ja.md               |   39 +-
 docs-ja/pages/network-config-ja.md                 |    2 +-
 docs-ja/pages/permission-modes-ja.md               |   41 +-
 docs-ja/pages/platforms-ja.md                      |    2 +-
 docs-ja/pages/pr-steward-pull-requests-ja.md       |    4 +-
 docs-ja/pages/pr-steward-setup-ja.md               |    2 +-
 docs-ja/pages/prompt-caching-ja.md                 |    6 -
 docs-ja/pages/quickstart-ja.md                     |   10 +-
 docs-ja/pages/remote-control-ja.md                 |   29 +-
 docs-ja/pages/routines-ja.md                       |    2 +
 docs-ja/pages/sandbox-environments-ja.md           |    8 +-
 docs-ja/pages/security-guidance-ja.md              |    2 +-
 .../self-hosted-environments-configuration-ja.md   |   40 +-
 .../pages/self-hosted-environments-deploy-ja.md    |   47 +-
 docs-ja/pages/self-hosted-environments-ja.md       |    2 +-
 .../pages/self-hosted-environments-reference-ja.md |   16 +-
 docs-ja/pages/settings-ja.md                       |    6 +-
 docs-ja/pages/settings-reference-ja.md             |  130 +-
 docs-ja/pages/setup-ja.md                          |   19 +-
 docs-ja/pages/share-sessions-ja.md                 |    4 +-
 docs-ja/pages/skills-ja.md                         |   33 +-
 docs-ja/pages/statusline-ja.md                     |    2 +-
 docs-ja/pages/sub-agents-ja.md                     |    2 +-
 docs-ja/pages/terminal-config-ja.md                |    2 +-
 docs-ja/pages/tools-reference-ja.md                |  129 +-
 docs-ja/pages/troubleshoot-install-ja.md           |    2 +-
 docs-ja/pages/troubleshooting-ja.md                |    2 +-
 docs-ja/pages/ultrareview-ja.md                    |    2 -
 docs-ja/pages/voice-dictation-ja.md                |    2 +-
 docs-ja/pages/vs-code-guide-ja.md                  |    4 +-
 docs-ja/pages/vs-code-settings-ja.md               |    8 +-
 docs-ja/pages/web-quickstart-ja.md                 |    2 +-
 docs-ja/pages/worktrees-ja.md                      |    4 +-
 88 files changed, 2237 insertions(+), 2075 deletions(-)
```

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index ddaad9b..cc693ce 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -37,5 +37,5 @@ Claude Code は複数の API プロバイダーのいずれかを通じて Claud
 | プロバイダー | 選択する場合 |
 | :- | :- |
-| Claude for Teams / Enterprise | Claude Code と claude.ai を 1 つのシート単位のサブスクリプションで実行したい場合。実行するインフラストラクチャは不要です。これがデフォルトの推奨事項です。 |
+| Claude for Teams / Enterprise | Claude Code と claude.ai を 1 つのサブスクリプションにまとめたい場合。実行するインフラストラクチャは不要です。これがデフォルトの推奨事項です。 |
 | Claude Console | API ファーストまたは従量課金を希望する場合 |
 | Amazon Bedrock | 既存の AWS コンプライアンス制御と課金を継承したい場合 |
@@ -106,5 +106,5 @@ WSL 2 ユーティリティ VM 内のプロセスは、Windows 側のエンド
 | [管理ポリシーの CLAUDE.md](https://code.claude.com/docs/ja/memory.md#deploy-organization-wide-claude-md) | クライアントで強制されるルールではなく、組織全体で Claude に与える動作のガイダンス | 管理ポリシーのパスに置くファイル |
 | [MCP サーバーの制御](https://code.claude.com/docs/ja/managed-mcp.md) | ユーザーが追加または接続できる MCP サーバーを制限したり、固定のセットをデプロイしたり、各ユーザー自身のサーバーに加えてリモートサーバーを全ユーザーに提供したりします | `allowedMcpServers`、`deniedMcpServers`、`allowManagedMcpServersOnly`、`managedMcpServers`、またはデプロイされた `managed-mcp.json` ファイル |
-| [プラグインマーケットプレイスの制御](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install) | ユーザーが追加およびインストールできるマーケットプレイスソースを制限し、単一の実行のためにプラグイン、エージェント、MCP サーバーをサイドロードする CLI フラグを拒否します。[`command` プラグインソース](https://code.claude.com/docs/ja/plugins/marketplace-reference#command-plugin-source)をブロックし、ターミナルでどのマーケットプレイスのプラグインを提案できるかを許可リストで指定します | `strictKnownMarketplaces`、`blockedMarketplaces`、`disableSideloadFlags`、`disableCommandPluginSources`、`pluginSuggestionMarketplaces` |
+| [プラグインマーケットプレイスの制御](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install) | ユーザーが追加してインストール元にできるマーケットプレイスソースを制限し、単一の実行のためにプラグイン、エージェント、MCP サーバーをサイドロードする CLI フラグを拒否します。[`command` プラグインソース](https://code.claude.com/docs/ja/plugins/marketplace-reference#command-plugin-source)をブロックし、ターミナルでどのマーケットプレイスのプラグインを提案できるかを許可リストで指定します | `strictKnownMarketplaces`、`blockedMarketplaces`、`disableSideloadFlags`、`disableCommandPluginSources`、`pluginSuggestionMarketplaces` |
 | [カスタマイズのロックダウン](https://code.claude.com/docs/ja/settings-reference.md#strictpluginonlycustomization) | ユーザーおよびプロジェクトのソースからのスキル、エージェント、フック、MCP サーバーをブロックします。スキルをロックすると、[開発者が claude.ai で有効にしたスキル](https://code.claude.com/docs/ja/skills.md#where-synced-skills-load)の同期も停止します | `strictPluginOnlyCustomization` |
 | [claude.ai 同期の無効化](https://code.claude.com/docs/ja/settings-reference.md#syncclaudeaiskills) | 開発者が claude.ai で有効にした[スキル](https://code.claude.com/docs/ja/skills.md#how-synced-skills-behave)と[プラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)をターミナルセッションがダウンロードしないようにします。claude.ai で組織の **Plugins and skills** 設定をオフにすると、Claude Code は両方の同期を停止します。v2.1.273 以降では、同期済みのものも削除します。その設定をオンのままにしていずれかを停止するには、管理設定でそのキーを `false` に設定します | `syncClaudeAiSkills`、`syncClaudeAiPlugins` |
@@ -201,5 +201,5 @@ Team または Enterprise プランでは、[Owner](https://code.claude.com/docs
 | 分析ダッシュボード | Teams / Enterprise でのリーダーボード付き採用度と貢献度メトリクス、Console でのユーザーごとの使用状況と支出メトリクス | Teams / Enterprise は [claude.ai/analytics](https://claude.ai/analytics/claude-code)、Console は [platform.claude.com/claude-code](https://platform.claude.com/claude-code) | [分析](https://code.claude.com/docs/ja/analytics.md) |
 | プログラムによるレポート | API を通じたユーザーごとの使用状況とコストデータ | Enterprise 向け [Enterprise Analytics API](https://platform.claude.com/docs/en/api/admin/analytics)、Console 向け [Claude Code Analytics API](https://platform.claude.com/docs/en/build-with-claude/claude-code-analytics-api) | [コスト](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization) |
-| 支出管理 | 支出制限とレート制限 | Teams / Enterprise の [組織設定](https://claude.ai/admin-settings/usage)、Console のワークスペース制限、サードパーティクラウドではクラウド予算管理またはユーザーごとの [支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md) を備えた [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) | [コスト](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization) |
+| 支出管理 | 支出制限とレート制限 | Teams / Enterprise の [組織設定](https://claude.ai/admin-settings/usage)、Console の組織およびワークスペース制限、サードパーティクラウドではクラウド予算管理またはユーザーごとの [支出制限](https://code.claude.com/docs/ja/claude-apps-gateway-spend-limits.md) を備えた [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) | [コスト](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization) |
 
 Teams および Enterprise では、ユーザーごとの使用状況と支出の数値は分析ダッシュボードではなく、組織の分析設定の [支出レポート](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans) から取得されます。クラウドプロバイダーは AWS Cost Explorer、GCP Billing、または Azure Cost Management を通じて支出を公開します。Claude チャット、Claude Code、Cowork 全体にわたるエンタープライズ予算計画については、[Claude Enterprise 消費ガイド](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide) を参照してください。
```

</details>

<details>
<summary>agent-teams-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-teams-ja.md b/docs-ja/pages/agent-teams-ja.md
index 3c79d67..9137c87 100644
--- a/docs-ja/pages/agent-teams-ja.md
+++ b/docs-ja/pages/agent-teams-ja.md
@@ -105,5 +105,5 @@ Claude は時々、チームを作成する代わりに [サブエージェン
 
 * **In-process**：すべてのチームメンバーがメインターミナル内で実行されます。エージェントパネルで上下矢印キーを使用してチームメンバーを選択し、Enter キーを押してそれを表示して、直接メッセージを入力してください。任意のターミナルで動作します。
-* **分割ペイン**：各チームメンバーが独自のペインを取得します。すべてのユーザーの出力を一度に表示でき、ペインをクリックして直接対話できます。tmux または iTerm2 が必要です。
+* **分割ペイン**：各チームメンバーが独自のペインを取得します。すべてのチームメンバーの出力を一度に表示でき、ペインをクリックして直接対話できます。tmux または iTerm2 が必要です。
 
 > [!NOTE]
@@ -175,11 +175,9 @@ Claude Code は各チームメンバーのモデルを、以下の最初に適
 [`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`](https://code.claude.com/docs/ja/sub-agents#run-every-subagent-on-one-model) を設定した場合、最初の 2 つのソースは適用されません。Claude Code は `CLAUDE_CODE_SUBAGENT_MODEL` が `inherit` 以外に設定されている場合はそこからすべてのチームメンバーのモデルを選択し、それ以外の場合はリーダーの現在のモデルから選択します。Claude Code v2.1.257 以降が必要です。
 
-v2.1.251 より前は、`CLAUDE_CODE_SUBAGENT_MODEL` がこの順序で最初に来ていました。
-
 > [!NOTE]
 >
 > `teammateDefaultModel` は v2.1.234 で削除されました。Claude Code は残された値を無視します。代わりにプロンプトでモデルを指定してください。
 
-Claude Code は、チームメンバーに対して選択したモデルを、[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) 許可リストが存在する場合はそれに対してチェックします。許可リストが値をブロックすると、Claude Code は別のモデルを代替します。
+Claude Code は、チームメンバーに対して選択したモデルを、[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) 許可リストが存在する場合はそれに対してチェックします。許可リストが値をブロックすると、Claude Code は別のモデルで代替します。
 
 * **`opus` などのファミリーエイリアス**：Anthropic API および Claude Platform on AWS では、Claude Code はチームメンバーを許可リストが許可するそのファミリーの最新バージョンで実行します。プロバイダー固有のモデル ID を持つプロバイダーでは、[代替が動作しない](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection)ため、ブロックされたエイリアスは次の箇条書きに従って他のブロックされた値のようにフォールバックします。
@@ -190,5 +188,7 @@ Claude Code は、チームメンバーに対して選択したモデルを、[`
 ### チームメンバーが実装前にプランを立てるようにする
 
-複雑またはリスクの高いタスクの場合、チームメンバーが実装前にプランを立てることができます。リーダーが [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)にある間に Claude がスポーンするチームメンバーも、プランが準備できるまで plan モードで動作します。まずリーダーを plan モードに切り替えてから、チームメンバーを要求してください。
+複雑またはリスクの高いタスクの場合、チームメンバーが実装前にプランを立てることができます。リーダーが [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)にある間に Claude がスポーンするチームメンバーも、プランが準備できるまで plan モードで動作します。
+
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index c8087f5..be7ba42 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -593,5 +593,5 @@ git worktree が実用的でないリポジトリで worktree 分離をオフに
 git リポジトリの外では、セッションは作業ディレクトリに直接書き込み、互いに分離されないため、同じファイルを編集する並列セッションのディスパッチは避けてください。別のバージョン管理システムを使用している場合は、[`WorktreeCreate` フック](https://code.claude.com/docs/ja/worktrees#non-git-version-control) を設定すると、Claude は git の場合と同じ方法で編集を分離します。
 
-git リポジトリではないディレクトリでフックが失敗した場合、Claude はそのディレクトリの分離をスキップし、作業ディレクトリをその場で編集します。git リポジトリ内では、編集前に Claude が worktree に移動させるセッションは、その移動が行われるまで共有チェックアウトに対して `Edit`、`Write`、`NotebookEdit` ツールを使用できません。
+git リポジトリではないディレクトリでフックが失敗した場合、Claude はそのディレクトリの分離をスキップし、作業ディレクトリをその場で編集します。Claude が分離するセッションでは、Claude がセッションを worktree に移動するまで、`Edit`、`Write`、`NotebookEdit` ツールは現在のディレクトリ配下にあるメインチェックアウトのパスを拒否します。
 
 セッションの worktree のパスを確認するには、アタッチしてその作業ディレクトリを確認します。
```

</details>

<details>
<summary>amazon-bedrock-ja.md</summary>

```diff
diff --git a/docs-ja/pages/amazon-bedrock-ja.md b/docs-ja/pages/amazon-bedrock-ja.md
index 2a190d7..8856ccc 100644
--- a/docs-ja/pages/amazon-bedrock-ja.md
+++ b/docs-ja/pages/amazon-bedrock-ja.md
@@ -299,5 +299,5 @@ export ANTHROPIC_MODEL='arn:aws:bedrock:us-east-2:your-account-id:application-in
 ```
 
-1 時間のキャッシュ TTL はデフォルトの 5 分より高いレートで請求されます。[キャッシュの有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)を参照してください。メイン会話と Claude Code が外部で行うリクエストに異なる TTL を設定するには、[TTL を自分で選択してください](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself)。
+1 時間のキャッシュ TTL はデフォルトの 5 分より高いレートで請求されます。[キャッシュの有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)を参照してください。メイン会話と Claude Code がその外部で行うリクエストに異なる TTL を設定するには、[TTL を自分で選択してください](https://code.claude.com/docs/ja/prompt-caching.md#choose-the-ttl-yourself)。
 
 > [!NOTE]
@@ -322,5 +322,7 @@ export ANTHROPIC_MODEL='arn:aws:bedrock:us-east-2:your-account-id:application-in
 ```
 
-ユーザーが `/model` でこれらのバージョンのいずれかを選択すると、Claude Code はマップされた ARN で Amazon Bedrock を呼び出します。同じマッピングは `--model` または `ANTHROPIC_MODEL` を通じて Anthropic モデル ID を直接渡す場合に適用されます。オーバーライドのないバージョンは、組み込み Amazon Bedrock モデル ID またはスタートアップで検出された一致する推論プロファイルにフォールバックします。v2.1.200 より前では、`--model` と `ANTHROPIC_MODEL` の値はオーバーライドマップを通さずに Amazon Bedrock に到達していました。オーバーライドが `availableModels` および他のモデル設定とどのように相互作用するかについては、[バージョンごとのモデル ID の上書き](https://code.claude.com/docs/ja/model-config.md#override-model-ids-per-version) を参照してください。
+ユーザーが `/model` でこれらのバージョンのいずれかを選択すると、Claude Code はマップされた ARN で Amazon Bedrock を呼び出します。同じマッピングは、`--model` または `ANTHROPIC_MODEL` を通じて Anthropic モデル ID を直接渡す場合にも適用されます。上書きのないバージョンは、組み込み Amazon Bedrock モデル ID またはスタートアップで検出された一致する推論プロファイルにフォールバックします。
+
+上書きが `availableModels` および他のモデル設定とどのように相互作用するかについては、[バージョンごとのモデル ID の上書き](https://code.claude.com/docs/ja/model-config.md#override-model-ids-per-version) を参照してください。
 
 ## スタートアップモデルチェック
```

</details>

<details>
<summary>artifacts-ja.md</summary>

```diff
diff --git a/docs-ja/pages/artifacts-ja.md b/docs-ja/pages/artifacts-ja.md
index 663ca14..0a2ef2e 100644
--- a/docs-ja/pages/artifacts-ja.md
+++ b/docs-ja/pages/artifacts-ja.md
@@ -56,6 +56,6 @@ Build a dashboard artifact of last week's deploy failures by service and keep it
 最初の公開後、Claude は URL を出力し、ブラウザで新しいページが開きます。
 
-* **ページを再度開く**：任意の時点で `Ctrl+]` を押すと、セッションの最新のアーティファクトを再度開けます
-* **このセッションのアーティファクトを確認する**：プロンプトの下にある `⧉` ピルに、アーティファクトの名前、またはセッションに複数ある場合はその数が表示されます。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)では、これをクリックすると [`/artifacts`](#find-an-artifact-again) の一覧が開きます
+* **ページを再度開く**：`Ctrl+]` を押すと、セッションの最新のアーティファクトを再度開けます
+* **このセッションのアーティファクトを確認する**：プロンプトの下にある `⧉` ピルに、アーティファクトの名前、またはセッションに複数ある場合はその数が表示されます。[フルスクリーンモード](https://code.claude.com/docs/ja/fullscreen.md)では、これをクリックすると [`/artifacts`](#find-an-artifact-again) の一覧が開きます
 * **ブラウザが開かないようにする**：環境で `CLAUDE_CODE_ARTIFACT_AUTO_OPEN=0` を設定します
 * **Remote Control**：claude.ai、Claude Desktop、または Claude モバイルアプリから [Remote Control](https://code.claude.com/docs/ja/remote-control.md) 経由でプロンプトを送信した場合、セッションを実行しているマシンではタブが開きません。ブラウザは、ターミナルで入力したプロンプトから Claude が次にアーティファクトを公開したときに開きます
@@ -395,5 +395,5 @@ claude.ai で [**Settings > Design systems**](https://claude.ai/settings/design-
 **2. アーティファクトの編集権限を取得する**
 
-他のユーザーがアーティファクトのオーナーである場合は、ユーザー本人を[編集者](#let-someone-edit-with-you)にするよう依頼してください。
+他のユーザーがアーティファクトのオーナーである場合は、自分を[編集者](#let-someone-edit-with-you)にするよう依頼してください。
 
 **3. 同期を開始する**
@@ -439,5 +439,5 @@ Claude がスタンドアロンのプロジェクトにアクセスできない
 | ソースファイルタイプ | 公開されるファイルは `.html`、`.htm`、または `.md` である必要があり、UTF-8 として、またはバイトオーダーマークによってリトルエンディアン UTF-16 としてデコードできる必要があります。Markdown ファイルはスタイル付きドキュメントページとしてレンダリングされ、構文強調表示されたコードが含まれます。デコードできないファイル、または置換文字 `U+FFFD` を含むファイルは、[修正する行と列とともに拒否されます](https://code.claude.com/docs/ja/errors.md#the-source-file-is-not-valid-utf-8-text)。 |
 | ソースの場所 | ネットワークホストを指すパスにあるファイルは、読み込まれることなく拒否されます。拒否されるパスと、Windows でのマップされたドライブの例外については、[公開されませんでした：そのファイルはネットワーク共有上にあります](https://code.claude.com/docs/ja/errors.md#not-published-that-file-is-on-a-network-share)を参照してください。 |
-| レンダリングサイズ | レンダリングされたページは 16 MiB 以下である必要があります。大きな埋め込み画像は、サイズ超過で公開が失敗する場合の通常の原因です。 |
+| レンダリングサイズ | レンダリングされたページは 23 MiB 以下である必要があります。16 MiB を超えるページには Claude Code v2.1.348 以降が必要です。大きな埋め込み画像は、サイズ超過で公開が失敗する場合の通常の原因です。 |
 
 アーティファクトを生成することは、他のレスポンスと同様に出力トークンを使用し、スタイル付きページはターミナルテキストと同じコンテンツよりもトークン集約的です。インライン CSS、インタラクティブコントロール用の JavaScript、特にデータ URI として埋め込まれた画像が主な要因です。アーティファクトのトークンコストを削減するには：
```

</details>

<details>
<summary>authentication-ja.md</summary>

```diff
diff --git a/docs-ja/pages/authentication-ja.md b/docs-ja/pages/authentication-ja.md
index ceede60..3e7e184 100644
--- a/docs-ja/pages/authentication-ja.md
+++ b/docs-ja/pages/authentication-ja.md
@@ -274,5 +274,5 @@ Sign-in ends: between 2026-11-20 and 2026-11-23 (2026-11-23T17:04:11.000Z)
 ### 認証の優先順位
 
-複数の認証情報が存在する場合、Claude Code は以下の順序で 1 つを選択します。組織が[会社のアカウントで組織の LLM ゲートウェイにサインインする](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)よう求めている場合、そのサインインが項目 2 から 7 に置き換わります。
+複数の認証情報が存在する場合、Claude Code は以下の順序で 1 つを選択します。組織が[会社のアカウントで組織の LLM ゲートウェイにサインインする](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)よう求めている場合、そのサインインが項目 2 から 7 の代わりに使われます。
 
 1. `CLAUDE_CODE_USE_BEDROCK`、`CLAUDE_CODE_USE_VERTEX`、または `CLAUDE_CODE_USE_FOUNDRY` が設定されている場合のクラウドプロバイダー認証情報。セットアップについては、[サードパーティ統合](https://code.claude.com/docs/ja/third-party-integrations.md)を参照してください。
```

</details>

<details>
<summary>champion-kit-ja.md</summary>

```diff
diff --git a/docs-ja/pages/champion-kit-ja.md b/docs-ja/pages/champion-kit-ja.md
index f3bbb35..56a194f 100644
--- a/docs-ja/pages/champion-kit-ja.md
+++ b/docs-ja/pages/champion-kit-ja.md
@@ -51,5 +51,5 @@ agent:
 
 * 「ディレクトリを @-mention することが機能することを学びました。`@src/components/` を指して、どれがテストを欠いているかを尋ねたところ、見落としていた 2 つが浮かび上がりました。」
-* 「plan モード（`Shift+Tab`）は提案された変更を最初に示してくれます。だからこそ、共有コードでも安心して使えます。」
+* 「plan モードは提案された変更を最初に示してくれます。だからこそ、共有コードでも安心して使えます。」
 * 「Stop hook を設定して、長いタスクが完了したときにデスクトップ通知を受け取るようにしました。設定はスレッドにあります。」
 * 「`/init` を実行すると、リポジトリから `CLAUDE.md` が生成されるため、アシスタントは規約について再度質問するのを停止します。」
@@ -86,5 +86,5 @@ Stop フックを設定して、長いタスクが完了したときにデスク
 ```text theme={null}
 plan モードがあるからこそ、重要なコードでも安心してこれを使えます。
-「plan」が表示されるまで Shift+Tab を押してください。Claude は作業を始める前に、
+ターミナルで claude --permission-mode plan を実行してください。Claude は作業を始める前に、
 提案する変更を示してくれます。
 ```
@@ -108,5 +108,5 @@ plan モードがあるからこそ、重要なコードでも安心してこれ
 ### ドキュメントではなく機能を指す
 
-「Plan mode を試してください。`Shift+Tab` を押して、それが表示されるまで」のような応答は、その瞬間のドキュメントへのリンクよりも有用です。後で詳細が必要な場合、その人は自分で見つけます。今、彼らはブロックを解除する 1 つのことが必要です。
+「プロンプトの先頭に `/plan` を付けてください」のような応答は、その場ではドキュメントへのリンクよりも有用です。後で詳細が必要な場合、その人は自分で見つけます。今、彼らはブロックを解除する 1 つのことが必要です。
 
 ### 聞く可能性のある質問
@@ -115,5 +115,5 @@ plan モードがあるからこそ、重要なコードでも安心してこれ
 | - | - | - |
 | 「最初に何を試すべきですか？」 | 実際だが限定的なタスク、理想的には退屈だが難しくないため、その人が延期している bug または chore を推奨します。 | [一般的なワークフロー](https://code.claude.com/docs/ja/common-workflows.md) |
-| 「自分のコードを任せても大丈夫ですか？」 | plan モードを紹介します。`Shift+Tab` を押すと plan モードに切り替わり、Claude は作業を始める前に調査を行い、変更を提案します。 | [権限](https://code.claude.com/docs/ja/permissions.md) |
+| 「自分のコードを任せても大丈夫ですか？」 | plan モードを紹介します。Claude は作業を始める前に調査を行い、変更を提案します。 | [権限](https://code.claude.com/docs/ja/permissions.md) |
```

</details>

<details>
<summary>changelog.md</summary>

```diff
diff --git a/docs-ja/pages/changelog.md b/docs-ja/pages/changelog.md
index 8e4a7db..97a48f0 100644
--- a/docs-ja/pages/changelog.md
+++ b/docs-ja/pages/changelog.md
@@ -1,4 +1,111 @@
 # Changelog
 
+## 2.1.348
+
+- Added `attachments` to the input of `UserPromptSubmit` hooks: the images and documents sent with the prompt, with a file path for each image
+- Added keys to select text and open links in fullscreen mode: `Shift+Left` at an empty prompt shows a cursor to select from, and `Ctrl+]` opens the link under it
+- Added `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`: with it set, `claude -p` restores a damaged `~/.claude.json` from its newest good backup instead of exiting
+- Added a warning on stderr when `claude -p` continues although a managed hook couldn't run, timed out or returned invalid JSON (on Windows, only with text output in a terminal)
+- Added a note field to permission prompts in screen reader mode. Select an option, then press Tab
+- Windows: Added a check that refuses an `rm` of your home folder typed directly in a Git Bash command, though not one in a script, `bash -c` or PowerShell
+- Fixed some HTTP MCP servers losing their tools after a short network loss (regression in 2.1.347)
+- Fixed every message failing on newer models behind a gateway or cloud proxy that refuses a new beta header with a 403 naming it (regression in 2.1.347)
+- Fixed Claude restarting a background command, agent, monitor or MCP call that you had stopped, after the app restarts or you reopen the session
+- Fixed the usage limit message repeating each time a background command, scheduled task, teammate or other notice woke Claude at the limit
+- Fixed messages typed during `/compact` or a `!` command being sent as separate turns, one per message
+- Fixed Claude removing passwords and codes from auto memory after you had asked it to remember them, in conversations started on 2.1.341 through 2.1.346
+- Fixed auto mode blocking steps of a plan that you had just approved in the terminal, VS Code or Claude Desktop's Code tab
+- Fixed auto mode refusing Claude's first edit to common project files, such as `package.json`, just because your `PreToolUse` or `PermissionRequest` hooks mention them (regression in 2.1.346)
+- Fixed auto mode refusing some Bash commands that delete nothing as dangerous removals
+- Fixed Claude waiting indefinitely when told to continue only after a background subagent completes
+- Fixed auto mode behind a gateway sending a message up to 13 times when the gateway refuses it with an unexplained 400 or 422 later in a session (regression in 2.1.347)
+- Fixed a slow commit or push being moved to the background when a subagent reported back, where a failing commit hook could erase Claude's next edits
+- Fixed resumed sessions outside auto mode failing with a 400 at every message when a non-Claude model behind a gateway requires its earlier thinking (regression in 2.1.347)
+- Fixed a session resumed right after a compaction overwriting its earlier file backups, so that rewinding code restored the wrong text
+- Fixed rewinds in cloud and `claude remote-control` sessions: one to before a `/compact` came undone when the session restarted, and some were reported as done though the server hadn't saved them
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-16</summary>

**変更ファイル:**

```
 docs-ja/pages/accessibility-ja.md                  |   2 +-
 docs-ja/pages/admin-setup-ja.md                    |  10 +-
 docs-ja/pages/advisor-ja.md                        |   6 +-
 docs-ja/pages/agent-teams-ja.md                    |  34 ++---
 docs-ja/pages/agent-view-ja.md                     |  30 ++---
 docs-ja/pages/agents-ja.md                         |  10 +-
 docs-ja/pages/amazon-bedrock-ja.md                 |   8 +-
 docs-ja/pages/analytics-ja.md                      |  14 +--
 docs-ja/pages/approvals-troubleshooting-ja.md      |   2 +-
 docs-ja/pages/artifacts-ja.md                      |  39 +++---
 docs-ja/pages/authentication-ja.md                 |  14 +--
 docs-ja/pages/auto-mode-classifier-billing-ja.md   |   2 +-
 docs-ja/pages/auto-mode-config-ja.md               |   8 +-
 docs-ja/pages/champion-kit-ja.md                   |  12 +-
 docs-ja/pages/changelog.md                         | 112 +++++++++++++++++
 docs-ja/pages/channels-ja.md                       |   6 +-
 docs-ja/pages/channels-reference-ja.md             |  12 +-
 docs-ja/pages/checkpointing-ja.md                  |   4 +-
 docs-ja/pages/claude-apps-gateway-config-ja.md     |  10 +-
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     |  20 +--
 docs-ja/pages/claude-apps-gateway-ja.md            |  18 +--
 docs-ja/pages/claude-apps-gateway-on-aws-ja.md     |  20 +--
 .../pages/claude-apps-gateway-spend-limits-ja.md   |   8 +-
 docs-ja/pages/claude-code-on-the-web-ja.md         |  14 ++-
 docs-ja/pages/claude-directory-ja.md               |  22 ++--
 docs-ja/pages/claude-platform-on-aws-ja.md         |  38 +++---
 docs-ja/pages/claude-projects-ja.md                |  12 +-
 docs-ja/pages/cli-reference-ja.md                  |   4 +-
 docs-ja/pages/cloud-environments-ja.md             | 112 ++++++++++++++---
 docs-ja/pages/code-mode-ja.md                      |   2 +-
 docs-ja/pages/code-review-costs-ja.md              |   2 +-
 docs-ja/pages/code-review-local-ja.md              |  17 ++-
 docs-ja/pages/commands-ja.md                       |  67 +++++-----
 docs-ja/pages/common-workflows-ja.md               |   8 +-
 docs-ja/pages/context-window-ja.md                 |   2 +-
 docs-ja/pages/corporate-launcher-ja.md             |  12 +-
 docs-ja/pages/costs-ja.md                          |  10 +-
 docs-ja/pages/cross-session-messaging-ja.md        |  10 +-
 docs-ja/pages/data-usage-ja.md                     |   8 +-
 docs-ja/pages/debug-your-config-ja.md              |   6 +-
 docs-ja/pages/deep-links-ja.md                     |   6 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |   2 +-
 docs-ja/pages/desktop-ja.md                        |  10 +-
 docs-ja/pages/desktop-quickstart-ja.md             |   6 +-
 docs-ja/pages/desktop-scheduled-tasks-ja.md        |   4 +-
 docs-ja/pages/devcontainer-ja.md                   |   2 +-
 docs-ja/pages/env-vars-ja.md                       |   8 +-
 docs-ja/pages/errors-ja.md                         |  45 +++----
 docs-ja/pages/eval-builder-ja.md                   |   4 +-
 docs-ja/pages/fast-mode-ja.md                      |   8 +-
 docs-ja/pages/feature-availability-ja.md           |   6 +-
 docs-ja/pages/features-overview-ja.md              |   6 +-
 docs-ja/pages/fullscreen-ja.md                     |  20 +--
 docs-ja/pages/gateways-ja.md                       |  12 +-
 docs-ja/pages/github-actions-ja.md                 |   6 +-
 docs-ja/pages/github-enterprise-server-ja.md       |   6 +-
 docs-ja/pages/gitlab-ci-cd-ja.md                   |   8 +-
 docs-ja/pages/glossary-ja.md                       |  68 +++++-----
 docs-ja/pages/goal-ja.md                           |   8 +-
 docs-ja/pages/google-vertex-ai-ja.md               |   6 +-
 docs-ja/pages/hipaa-setup-ja.md                    | 125 +++++++++++++++++--
 docs-ja/pages/hooks-guide-ja.md                    |  14 +--
 docs-ja/pages/hooks-ja.md                          |   6 +-
 docs-ja/pages/interactive-mode-ja.md               |  20 +--
 docs-ja/pages/jetbrains-ja.md                      |   4 +-
 docs-ja/pages/keybindings-ja.md                    |   8 +-
 docs-ja/pages/large-codebases-ja.md                |  18 +--
 docs-ja/pages/legal-and-compliance-ja.md           |   4 +-
 docs-ja/pages/llm-gateway-connect-ja.md            |  29 +++--
 docs-ja/pages/llm-gateway-ja.md                    |  22 ++--
 docs-ja/pages/llm-gateway-protocol-ja.md           |  62 ++++++---
 docs-ja/pages/llm-gateway-rollout-ja.md            | 104 +++++++++++++---
 docs-ja/pages/managed-mcp-ja.md                    |   2 +-
 docs-ja/pages/managed-settings-ja.md               |  20 +--
 docs-ja/pages/mcp-ja.md                            | 138 ++++++++++++---------
 docs-ja/pages/mcp-quickstart-ja.md                 |  12 +-
 docs-ja/pages/memory-ja.md                         |   6 +-
 docs-ja/pages/model-config-ja.md                   |  13 +-
 docs-ja/pages/monitoring-usage-ja.md               |  14 +--
 docs-ja/pages/network-config-ja.md                 |   2 +-
 docs-ja/pages/output-styles-ja.md                  |  12 +-
 docs-ja/pages/permission-modes-ja.md               |  20 +--
 docs-ja/pages/permissions-ja.md                    |   8 +-
 docs-ja/pages/platforms-ja.md                      |   6 +-
 docs-ja/pages/plugin-evals-ja.md                   |   2 +-
 docs-ja/pages/pr-steward-ja.md                     |   4 +-
 docs-ja/pages/pr-steward-setup-ja.md               | 121 +++++++++++++++++-
 docs-ja/pages/pr-steward-troubleshooting-ja.md     |  43 ++++++-
 docs-ja/pages/prompt-caching-ja.md                 |   6 +-
 docs-ja/pages/prompt-library-ja.md                 |   4 +-
 docs-ja/pages/quickstart-ja.md                     |  12 +-
 docs-ja/pages/remote-control-ja.md                 |  18 +--
 docs-ja/pages/routines-ja.md                       |   4 +
 docs-ja/pages/sandbox-admin-config-ja.md           |   2 +-
 docs-ja/pages/sandbox-environments-ja.md           |  12 +-
 docs-ja/pages/sandbox-setup-ja.md                  |   4 +-
 docs-ja/pages/sandboxing-ja.md                     |  12 +-
 docs-ja/pages/security-guidance-ja.md              |  22 ++--
 docs-ja/pages/security-ja.md                       |  14 +--
 .../self-hosted-environments-configuration-ja.md   |  18 ++-
 .../pages/self-hosted-environments-deploy-ja.md    |  34 ++---
 .../pages/self-hosted-environments-identity-ja.md  |  16 +--
 docs-ja/pages/self-hosted-environments-ja.md       |   2 +-
 .../self-hosted-environments-quickstart-ja.md      |   2 +-
 .../pages/self-hosted-environments-reference-ja.md |  11 +-
 .../pages/self-hosted-environments-testing-ja.md   |  32 ++---
 docs-ja/pages/server-managed-settings-ja.md        |   4 +-
 docs-ja/pages/sessions-ja.md                       |  14 +--
 docs-ja/pages/settings-reference-ja.md             | 116 +++++++++++------
 docs-ja/pages/setup-ja.md                          |  12 +-
 docs-ja/pages/skills-ja.md                         |  28 ++---
 docs-ja/pages/statusline-ja.md                     |   2 +-
 docs-ja/pages/sub-agents-ja.md                     |  12 +-
 docs-ja/pages/terminal-config-ja.md                |   6 +-
 docs-ja/pages/third-party-integrations-ja.md       |   4 +-
 docs-ja/pages/tools-reference-ja.md                |  28 ++---
 docs-ja/pages/troubleshoot-install-ja.md           |   2 +-
 docs-ja/pages/troubleshooting-ja.md                |   8 +-
 docs-ja/pages/voice-dictation-ja.md                |   4 +-
 docs-ja/pages/web-quickstart-ja.md                 |  26 ++--
 docs-ja/pages/workflows-ja.md                      |  41 +++---
 docs-ja/pages/zero-data-retention-ja.md            |   6 +-
 122 files changed, 1520 insertions(+), 845 deletions(-)
```

**新規追加:**


<details>
<summary>accessibility-ja.md</summary>

```diff
diff --git a/docs-ja/pages/accessibility-ja.md b/docs-ja/pages/accessibility-ja.md
index 35a5f7f..f094531 100644
--- a/docs-ja/pages/accessibility-ja.md
+++ b/docs-ja/pages/accessibility-ja.md
@@ -15,5 +15,5 @@ agent:
 > VoiceOver や NVDA などのスクリーンリーダー、スクリーン拡大鏡、モーション削減、色覚異常対応テーマの設定で Claude Code をセットアップします。
 
-Claude Code には、ビジュアルターミナルインターフェースをプレーンな線形テキストに置き換えるスクリーンリーダーモードがあります。ボックス、プログレスアニメーション、インプレース再描画の代わりに、Claude Code はラベル付きの行を出力し、VoiceOver や NVDA などのスクリーンリーダーが順番に読み上げます。完全な会話を保持し、ツール権限を承認し、出力を最後まで確認できます。
+Claude Code には、ビジュアルターミナルインターフェースをプレーンな線形テキストに置き換えるスクリーンリーダーモードがあります。ボックス、プログレスアニメーション、インプレース再描画の代わりに、Claude Code はラベル付きの行を出力し、VoiceOver や NVDA などのスクリーンリーダーが順番に読み上げます。完全な会話を行い、ツール権限を承認し、出力を最後まで確認できます。
 
 スクリーンリーダーモードはオプトインです。スクリーンリーダーの代わりにスクリーン拡大鏡、モーション削減、または色覚異常対応テーマを使用する場合は、[アクセシビリティ設定](#accessibility-settings)テーブルから `CLAUDE_CODE_ACCESSIBILITY`、`prefersReducedMotion`、または `theme` を設定してください。VS Code では、Claude Code v2.1.236 以降であれば、拡張機能のチャットパネルはこのモードなしで[スクリーンリーダーと連携して動作](https://code.claude.com/docs/ja/vs-code-settings.md#use-a-screen-reader)します。
```

</details>

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index 40cf884..ddaad9b 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -26,5 +26,5 @@ Claude Code は、ローカル開発者設定よりも優先されるマネー
 | :- | :- | :- |
 | [API プロバイダーを選択する](#choose-your-api-provider) | Claude Code が認証される場所と課金方法 | [認証](https://code.claude.com/docs/ja/authentication.md)、[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) |
-| [設定がデバイスに到達する方法を決定する](#decide-how-settings-reach-devices) | マネージドポリシーが開発者マシンに到達する方法 | [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、[Delivery mechanisms](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) |
+| [設定がデバイスに到達する方法を決定する](#decide-how-settings-reach-devices) | マネージドポリシーが開発者マシンに到達する方法 | [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、[配信メカニズム](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) |
 | [適用する内容を決める](#decide-what-to-enforce) | どのツール、コマンド、統合が許可されるか | [権限](https://code.claude.com/docs/ja/permissions.md)、[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)、[サンドボックスポリシー](https://code.claude.com/docs/ja/sandbox-admin-config.md) |
 | [使用状況の可視性をセットアップする](#set-up-usage-visibility) | 支出と採用を追跡する方法 | [分析](https://code.claude.com/docs/ja/analytics.md)、[監視](https://code.claude.com/docs/ja/monitoring-usage.md)、[コスト](https://code.claude.com/docs/ja/costs.md) |
@@ -47,5 +47,5 @@ Claude Code は複数の API プロバイダーのいずれかを通じて Claud
 認証、リージョン、機能パリティをカバーする完全なプロバイダー比較については、[エンタープライズ展開概要](https://code.claude.com/docs/ja/third-party-integrations.md) を参照してください。各プロバイダーの認証セットアップは [認証](https://code.claude.com/docs/ja/authentication.md) にあります。
 
-[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md) のプロキシとファイアウォール要件は、プロバイダーに関係なく適用されます。複数のプロバイダーの前に単一のエンドポイントを配置したい場合、または集中化されたリクエストログを記録したい場合は、[LLM gateway](https://code.claude.com/docs/ja/llm-gateway) を参照してください。
+[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md) のプロキシとファイアウォール要件は、プロバイダーに関係なく適用されます。複数のプロバイダーの前に単一のエンドポイントを配置したい場合、または集中化されたリクエストログを記録したい場合は、[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を参照してください。
 
 ## 設定がデバイスに到達する方法を決定する
@@ -137,5 +137,5 @@ WSL 2 ユーティリティ VM 内のプロセスは、Windows 側のエンド
 * **Projects ページ**：Owner は組織の [Projects をオンまたはオフにします](https://code.claude.com/docs/ja/claude-projects.md#turn-projects-on-for-your-organization)。
 
-権限ルールとサンドボックス化は異なるレイヤーを対象とします。WebFetch を拒否すると Claude のフェッチツールはブロックされますが、Bash が許可されている場合、`curl` や `wget` は引き続き任意の URL にアクセスできます。Bash のサンドボックス化によってこれらのコマンドがアクセスできるホストを制限できますが、[セキュリティ境界ではありません](https://code.claude.com/docs/ja/sandboxing.md#limitations)。
+権限ルールとサンドボックス化は異なるレイヤーを対象とします。WebFetch を拒否すると Claude のフェッチツールはブロックされますが、Bash が許可されている場合、`curl` や `wget` は引き続き任意の URL にアクセスできます。Bash のサンドボックス化によってこれらのコマンドがアクセスできるホストを制限できますが、[セキュリティ境界ではありません](https://code.claude.com/docs/ja/sandboxing.md)。
 
 これらの制御が防御する脅威モデルについては、[セキュリティ](https://code.claude.com/docs/ja/security.md)を参照してください。
@@ -213,5 +213,5 @@ Team、Enterprise、Claude API、およびクラウドプロバイダープラ
 | データ使用ポリシー | Anthropic が収集する内容、保持期間、トレーニングに使用されない内容 | [データ使用](https://code.claude.com/docs/ja/data-usage.md) |
 | Zero Data Retention（ZDR） | リクエスト完了後は何も保存されません。Claude for Enterprise の適格なアカウントで利用可能 | [ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md) |
-| HIPAA 設定 | HIPAA が有効になっている Claude for Enterprise の組織向け。Claude Code（ローカルモード）の一部の機能は無効になり、その他の機能はデフォルトで無効になります | [HIPAA 対応組織向けに Claude Code（ローカルモード）をセットアップする](https://code.claude.com/docs/ja/hipaa-setup.md) |
+| HIPAA 設定 | HIPAA が有効になっている Claude for Enterprise の組織向け。Claude Code の一部の機能は無効になり、その他の機能はデフォルトで無効になります | [HIPAA 対応組織向けに Claude Code をセットアップする](https://code.claude.com/docs/ja/hipaa-setup.md) |
```

</details>

<details>
<summary>advisor-ja.md</summary>

```diff
diff --git a/docs-ja/pages/advisor-ja.md b/docs-ja/pages/advisor-ja.md
index ebb1f62..42d492b 100644
--- a/docs-ja/pages/advisor-ja.md
+++ b/docs-ja/pages/advisor-ja.md
@@ -146,5 +146,5 @@ Claude Code はリクエストを送信する前にペアリングを検証し
 Claude は advisor をいつ呼び出すかを決定します。アプローチをコミットする前、エラーが繰り返し発生する場合、およびタスク完了を宣言する前に相談する傾向がありますが、タイミングはルールベースではなくモデル駆動です。
 
-プロンプトで相談をリクエストするのと同じ方法で、プロンプトで相談をリクエストできます。例えば、`continue する前に advisor に相談してください`。advisor 呼び出しをキャップまたは強制する設定はありません。タスク中に Claude が advisor に相談する頻度を増やしたい場合は、指示で言及してください。
+任意のツールをリクエストするのと同じ方法で、プロンプトで相談をリクエストできます。例えば、`consult the advisor before you continue` のように依頼します。advisor 呼び出しをキャップまたは強制する設定はありません。タスク中に Claude が advisor に相談する頻度を増減したい場合は、指示で言及してください。
 
 ## セッション中に表示される内容
@@ -165,5 +165,5 @@ Claude が advisor を呼び出すと、advisor モデルが会話を読むた
 
 * **API の課金**: advisor トークンは advisor モデルの入力および出力の料金で課金されます
-* **サブスクリプションプラン**: advisor 使用量はプランの使用制限にカウントされます。ただし、Fable advisor は Fable 使用量が課金される計画では[使用クレジット](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits)に課金されます
+* **サブスクリプションプラン**: advisor 使用量はプランの使用制限にカウントされます。ただし、Fable advisor は Fable 使用量が使用クレジットに課金されるプランでは[使用クレジット](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits)に課金されます
 
 Fable advisor と使用クレジットの連携については、[Fable advisor と使用クレジット](#fable-advisor-and-usage-credits)を参照してください。
@@ -204,5 +204,5 @@ advisor は、モデルの強みを組み合わせるいくつかの方法の 1
 | Advisor ツール | タスク中の決定ポイント | Claude がガイダンスが必要な場合に呼び出します |
 | [`opusplan`](https://code.claude.com/docs/ja/model-config#opusplan-model-setting) | プランモード中（[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection)で許可されている場合）、その後実行用に Sonnet に切り替わります | プランモードに入ります |
-| [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-a-model)（`model` 設定） | 委任されたサブタスク全体 | Claude が委任するか、サブエージェントを呼び出します |
+| [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-a-model)（`model` 設定） | 委任されたサブタスク全体 | Claude が委任するか、ユーザーがサブエージェントを呼び出します |
 | [`/model`](https://code.claude.com/docs/ja/model-config#setting-your-model) | 後続のすべてのリクエストから | モデルを切り替えます |
 
```

</details>

<details>
<summary>agent-teams-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-teams-ja.md b/docs-ja/pages/agent-teams-ja.md
index 4261f6a..3c79d67 100644
--- a/docs-ja/pages/agent-teams-ja.md
+++ b/docs-ja/pages/agent-teams-ja.md
@@ -21,5 +21,5 @@ agent:
 エージェントチームを使用すると、複数の Claude Code インスタンスが連携して動作するように調整できます。1 つのセッションがチームリーダーとして機能し、作業を調整し、タスクを割り当て、結果を統合します。チームメンバーは独立して動作し、それぞれ独自のコンテキストウィンドウで動作し、互いに直接通信します。リーダーを経由せずに、任意のチームメンバーと直接対話することもできます。
 
-チームを設定する前に、より軽量なオプションで十分かどうかを確認してください。[Subagents](https://code.claude.com/docs/ja/sub-agents.md) は単一セッション内で動作し、[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md) を使用すると Claude は自分で実行するセッション間で検出結果を渡すことができます。
+チームを設定する前に、より軽量なオプションで十分かどうかを確認してください。[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)は単一セッション内で動作し、[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md) を使用すると Claude はユーザー自身が実行するセッション間で検出結果を渡すことができます。
 
 ## エージェントチームを使用する場合
@@ -32,13 +32,13 @@ agent:
 * **クロスレイヤー調整**：フロントエンド、バックエンド、テストにまたがる変更で、それぞれ異なるチームメンバーが担当します
 
-エージェントチームは調整オーバーヘッドを追加し、単一セッションよりも大幅に多くのトークンを使用します。チームメンバーが独立して動作できる場合に最も効果的です。順序付きタスク、同じファイルの編集、または多くの依存関係を持つ作業の場合は、単一セッションまたは [subagents](https://code.claude.com/docs/ja/sub-agents.md) がより効果的です。
+エージェントチームは調整オーバーヘッドを追加し、単一セッションよりも大幅に多くのトークンを使用します。チームメンバーが独立して動作できる場合に最も効果的です。順序付きタスク、同じファイルの編集、または多くの依存関係を持つ作業の場合は、単一セッションまたは[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)がより効果的です。
 
 ### subagents との比較
 
-エージェントチームと [subagents](https://code.claude.com/docs/ja/sub-agents.md) の両方を使用すると、作業を並列化できますが、動作方法が異なります。チームなしでメッセージを相互に渡す別々のセッションについては、[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)を参照してください。
+エージェントチームと[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)の両方を使用すると、作業を並列化できますが、動作方法が異なります。チームなしでメッセージを相互に渡す別々のセッションについては、[クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)を参照してください。
 
 ![Subagent とエージェントチームのアーキテクチャを比較する図。Subagents はメインエージェントによって生成され、作業を実行し、結果を報告します。エージェントチームは共有タスクリストを通じて調整され、チームメンバーが互いに直接通信します。](https://mintcdn.com/claude-code/nsvRFSDNfpSU5nT7/images/subagents-vs-agent-teams-light.png?fit=max\&auto=format\&n=nsvRFSDNfpSU5nT7\&q=85\&s=2f8db9b4f3705dd3ab931fbe2d96e42a)
 
-Subagents は結果をメインエージェントに報告します。エージェントチームでは、チームメンバーがタスクリストを共有し、作業を要求し、互いに直接通信します。
+サブエージェントは結果をメインエージェントに報告します。エージェントチームでは、チームメンバーがタスクリストを共有し、作業を引き受け、互いに直接通信します。
 
 | | サブエージェント | エージェントチーム |
@@ -80,5 +80,5 @@ one on UX, one on technical architecture, one playing devil's advocate.
 ```
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index cf78062..c8087f5 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -23,5 +23,5 @@ Claude が複数の独立したタスクに対して、あなたが毎ステッ
 任意のエージェントのセッションでより直接的に作業したい場合は、行にアタッチして完全な会話に入ります。
 
-エージェントビューを subagents、agent teams、worktrees と比較するには、[エージェントを並列で実行する](https://code.claude.com/docs/ja/agents.md)を参照してください。エージェントビューはあなたのマシン上でセッションを実行し、各セッションをディスパッチします。1 つの会話からクラウドで Claude が並列セッションを開始して追跡するには、[Projects](https://code.claude.com/docs/ja/claude-projects.md)を参照してください。
+エージェントビューを subagents、agent teams、worktrees と比較するには、[エージェントを並列で実行する](https://code.claude.com/docs/ja/agents.md)を参照してください。エージェントビューはあなたのマシン上でセッションを実行し、各セッションはあなたがディスパッチします。代わりに、1 つの会話からクラウドで Claude に並列セッションを開始して追跡させるには、[Projects](https://code.claude.com/docs/ja/claude-projects.md)を参照してください。
 
 > [!NOTE]
@@ -203,5 +203,5 @@ Completed
 | :- | :- |
 | 黄色 | チェックまたはレビューを待機中、またはチェックが失敗 |
-| 緑 | チェックが成功し、レビューがブロックされていない |
+| 緑 | チェックが成功し、ブロックしているレビューがない |
 | 紫 | マージ済み |
 | グレー | ドラフトまたはクローズ |
@@ -473,10 +473,8 @@ Completed
 セッションをバックグラウンドに移動すると、進行中のバックグラウンド作業は種類ごとに、バックグラウンドセッションに引き継がれるか、Claude がそこで再起動した場合にのみ続行されるか、停止するかのいずれかになります。
 
-* **引き継がれるもの**: 実行中のバックグラウンドシェルコマンド、バックグラウンド化されたサブエージェント、および [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks) で作成したスケジュールタスクは、バックグラウンドセッションで実行を続けます。サブエージェントは自身が開始したすべてのものと一緒に移動するため、その作業のすべてが移動できる場合にのみ引き継がれます。
+* **引き継がれるもの**: 実行中のバックグラウンドシェルコマンド、バックグラウンド化されたサブエージェント、および [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks) で作成したスケジュールタスクは、バックグラウンドセッションで実行を続けます。サブエージェントは自身が開始したすべてのものと一緒に移動するため、その作業のすべてが移動できる場合にのみ引き継がれます。リモートサーバー上の MCP タスクも [引き継ぐことができます](https://code.claude.com/docs/ja/mcp.md#exit-clear-or-resume-while-an-mcp-task-runs)。
 * **Claude が再起動した場合にのみ続行されるもの**: 実行中の [動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)。バックグラウンドセッションを確認したときにワークフローが続行されていない場合は、[Claude に再起動を依頼してください](#dynamic-workflows-when-you-background)。
 * **停止するもの**: 実行中の [モニター](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool) など、バックグラウンドセッションに移動できない作業。そのような作業が実行中の場合、Claude Code は `Background this session?` ダイアログを表示し、作業を停止する前に確認できるようにします。モニターを所有するバックグラウンド化されたサブエージェントは、モニターと一緒に停止します。
 
-バックグラウンドに移動した後、セッションは新しいサブエージェント、モニター、バックグラウンドコマンドを開始でき、それらはその後のデタッチや再アタッチをまたいで実行を続けます。
-
 元の起動時の設定フラグはバックグラウンド化されたセッションに引き継がれるため、その MCP サーバー、設定、フォールバックモデルは引き続き有効です。
 
```

</details>

<details>
<summary>agents-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agents-ja.md b/docs-ja/pages/agents-ja.md
index 2d673d8..d2472cb 100644
--- a/docs-ja/pages/agents-ja.md
+++ b/docs-ja/pages/agents-ja.md
@@ -20,8 +20,8 @@ Claude Code には、複数のタスクを同時に処理する 5 つの方法
 | :- | :- | :- |
 | [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md) | 1 つのセッション内で委任されたワーカーが、独自のコンテキストでサイドタスクを実行し、サマリーを返す | サイドタスクが検索結果、ログ、またはファイルコンテンツで主な会話を埋め尽くす場合（再度参照しない） |
-| [エージェントビュー](https://code.claude.com/docs/ja/agent-view.md) | `claude agents` で開く、バックグラウンドで実行されているセッションをディスパッチして監視する 1 つの画面。リサーチプレビュー | 複数の独立したタスクがあり、それらを引き継いで、一目で状態を確認し、必要な場合のみ介入したい場合 |
+| [エージェントビュー](https://code.claude.com/docs/ja/agent-view.md) | `claude agents` で開く、バックグラウンドで実行されているセッションをディスパッチして監視する 1 つの画面。リサーチプレビュー | 複数の独立したタスクがあり、それらを任せて、一目で状態を確認し、必要な場合のみ介入したい場合 |
 | [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md) | 共有タスクリストとエージェント間メッセージングを備えた複数の調整されたセッション。リーダーによって管理される。実験的で、デフォルトでは無効 | Claude にプロジェクトを分割させ、割り当てさせ、ワーカーを同期させたい場合 |
 | [プロジェクト](https://code.claude.com/docs/ja/claude-projects.md) | claude.ai/code またはデスクトップアプリでの 1 つの継続的な会話。Claude は threads と呼ばれる並列セッションを開始し、各セッションにプロジェクトの指示を渡し、どのセッションでユーザーの対応が必要かを表示します。threads はクラウドで実行されるか、指示した場合は Remote Control を介してコンピューター上で実行されます。Pro、Max、Ultra、Team、Enterprise でのパブリックベータ | 作業が数日または数週間にわたる多くのタスクに及び、マシンがオフの場合でも実行を続け、各セッションをディスパッチして追跡するのではなく、一度説明したい場合 |
-| [動的ワークフロー](https://code.claude.com/docs/ja/workflows.md) | 多くのサブエージェントを実行し、その結果をチェックするスクリプト。1 回のターンで調整するには大きすぎるジョブ向け | タスクが大きすぎてサブエージェント数個では対応できない場合、または検出結果を相互に検証したい場合。コードベース全体の監査、500 ファイルのマイグレーション、相互検証が必要な調査、または複数の角度から作成されたプランなど |
+| [動的ワークフロー](https://code.claude.com/docs/ja/workflows.md) | 多くのサブエージェントを実行し、その結果を相互にチェックするスクリプト。1 ターンずつ調整するには大きすぎる作業や、複数回のパスが必要な作業向け | タスクが大きすぎてサブエージェント数個では対応できない場合、または検出結果を相互に検証したい場合。コードベース全体の監査、500 ファイルのマイグレーション、相互検証が必要な調査、または複数の角度から作成されたプランなど |
 
 すべてのアプローチにおいて、ワーカーは Claude セッションです。別のツールを関与させるには、それを Claude に [MCP サーバー](https://code.claude.com/docs/ja/mcp.md) として公開します。
@@ -31,5 +31,5 @@ Claude Code には、複数のタスクを同時に処理する 5 つの方法
 * [Worktree](https://code.claude.com/docs/ja/worktrees.md) は各セッションに個別の git チェックアウトを提供するため、並列セッションはそれぞれ自分のファイルのコピーを編集します。自分で実行するセッションに使用します。エージェントビューからディスパッチしたセッションは、[ファイルを編集する前に専用の worktree に移動](https://code.claude.com/docs/ja/agent-view.md#how-file-edits-are-isolated) し、スポーンするサブエージェントもそれぞれ worktree を取得できます。
 * [クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md) により、Claude はこのマシン上、別のマシン上、または [クラウド](https://code.claude.com/docs/ja/claude-code-on-the-web.md) 上の他の Claude Code セッションをリストして、メッセージを送信できます。自分で実行するセッションは、検出結果とステータスを相互に渡すことができます。
-* [`/batch`](https://code.claude.com/docs/ja/commands) は、1 つの大きな変更を 5 ～ 30 個のワークツリー分離サブエージェントに分割する [skill](https://code.claude.com/docs/ja/skills.md) です。これはサブエージェントとワークツリーのパッケージ化された使用法であり、別の調整スタイルではありません。
+* [`/batch`](https://code.claude.com/docs/ja/commands) は、1 つの大きな変更を 5 ～ 30 個の worktree 分離サブエージェントに分割する[スキル](https://code.claude.com/docs/ja/skills.md)です。これはサブエージェントと worktree のパッケージ化された使用法であり、別の調整スタイルではありません。
 
 他にも Claude を各ステップで駆動することなく実行する機能がいくつかありますが、これらはエージェント間で作業を分割することとは異なる問題を解決します。
@@ -49,8 +49,8 @@ Claude Code には、複数のタスクを同時に処理する 5 つの方法
 * **誰が作業を調整するか？**
   * Claude が 1 つの会話内で委任と結果の収集を行う場合：[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)
-  * 独立したタスクを引き継いで後で確認する場合：[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md)
+  * 独立したタスクを任せて後で確認する場合：[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md)
   * Claude がワーカーのグループを計画、割り当て、監督する場合：[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)（実験的で、デフォルトでは無効）
   * スクリプトが Claude のターンバイターン判断の代わりに計画を保持する場合：[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)。[ワークフローがサブエージェントとスキルとどのように比較されるか](https://code.claude.com/docs/ja/workflows.md#when-to-use-a-workflow)を参照してください
-* **ワーカーが互いに通信する必要があるか？** Claude は [クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)を使用して、自分で実行するセッション（エージェントビューから派遣するセッションを含む）間で調査結果を渡すことができます。サブエージェントは結果をそれらを生成した会話に報告し、エージェントビューセッションはあなたにのみ報告します。エージェントチームのチームメイトは互いに直接メッセージを送信し、[Task ツールを持つ場合](https://code.claude.com/docs/ja/tools-reference.md#task-tool-availability)、タスクリストを共有します。
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-12</summary>

**変更ファイル:**

```
 docs-ja/pages/admin-setup-ja.md                    |   58 +-
 docs-ja/pages/advisor-ja.md                        |    4 +-
 docs-ja/pages/agent-teams-ja.md                    |    6 +-
 docs-ja/pages/agent-view-ja.md                     |   10 +-
 docs-ja/pages/amazon-bedrock-ja.md                 |   10 +-
 docs-ja/pages/approvals-classifiers-ja.md          |    4 +-
 docs-ja/pages/approvals-policy-ja.md               |    2 +-
 docs-ja/pages/approvals-pull-requests-ja.md        |    2 +-
 docs-ja/pages/approvals-setup-ja.md                |    2 +-
 docs-ja/pages/artifacts-ja.md                      |   16 +-
 docs-ja/pages/authentication-ja.md                 |    2 +-
 docs-ja/pages/auto-mode-config-ja.md               |   10 +-
 docs-ja/pages/best-practices-ja.md                 |   10 +-
 docs-ja/pages/champion-kit-ja.md                   |   18 +-
 docs-ja/pages/changelog.md                         |   86 ++
 docs-ja/pages/channels-ja.md                       |    2 +-
 docs-ja/pages/checkpointing-ja.md                  |    6 +-
 docs-ja/pages/chrome-ja.md                         |    2 +-
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     |   12 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |    4 +-
 docs-ja/pages/claude-apps-gateway-on-aws-ja.md     |    2 +-
 .../pages/claude-apps-gateway-spend-limits-ja.md   |    2 +-
 docs-ja/pages/claude-code-on-the-web-ja.md         |   20 +-
 docs-ja/pages/claude-directory-ja.md               |    2 +-
 docs-ja/pages/claude-platform-on-aws-ja.md         |    2 +-
 docs-ja/pages/claude-projects-ja.md                |    6 +-
 docs-ja/pages/cli-reference-ja.md                  |    3 +-
 docs-ja/pages/cloud-environments-ja.md             |  102 +-
 docs-ja/pages/code-mode-ja.md                      |    4 +-
 docs-ja/pages/code-review-customize-ja.md          |    3 +-
 docs-ja/pages/code-review-ja.md                    |    2 +-
 docs-ja/pages/code-review-local-ja.md              |    8 +-
 docs-ja/pages/code-review-setup-ja.md              |    4 +-
 docs-ja/pages/commands-ja.md                       |    5 +-
 docs-ja/pages/communications-kit-ja.md             |   10 +-
 docs-ja/pages/context-window-ja.md                 |    5 +-
 docs-ja/pages/costs-ja.md                          |    6 +-
 docs-ja/pages/data-usage-ja.md                     |    2 +-
 docs-ja/pages/debug-your-config-ja.md              |    4 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |   46 +-
 docs-ja/pages/desktop-ja.md                        |   12 +-
 docs-ja/pages/desktop-quickstart-ja.md             |    2 +-
 docs-ja/pages/desktop-scheduled-tasks-ja.md        |    2 +-
 docs-ja/pages/env-vars-ja.md                       |   29 +-
 docs-ja/pages/errors-ja.md                         |   65 +-
 docs-ja/pages/fast-mode-ja.md                      |    2 +-
 docs-ja/pages/feature-availability-ja.md           |   11 +-
 docs-ja/pages/features-overview-ja.md              |   64 +-
 docs-ja/pages/github-enterprise-server-ja.md       |   10 +-
 docs-ja/pages/glossary-ja.md                       |   72 +-
 docs-ja/pages/headless-ja.md                       |   16 +-
 docs-ja/pages/hooks-guide-ja.md                    |   10 +-
 docs-ja/pages/hooks-ja.md                          |   60 +-
 docs-ja/pages/interactive-mode-ja.md               |   12 +-
 docs-ja/pages/keybindings-ja.md                    |   30 +-
 docs-ja/pages/large-codebases-ja.md                |   16 +-
 docs-ja/pages/llm-gateway-ja.md                    |   11 +
 docs-ja/pages/llm-gateway-protocol-ja.md           |   12 +-
 docs-ja/pages/llm-gateway-rollout-ja.md            |    8 +-
 docs-ja/pages/mcp-ja.md                            |   64 +-
 docs-ja/pages/memory-ja.md                         |   31 +-
 docs-ja/pages/monitoring-usage-ja.md               |   16 +-
 docs-ja/pages/network-config-ja.md                 |    4 +-
 docs-ja/pages/output-styles-ja.md                  |    2 +-
 docs-ja/pages/overview-ja.md                       |   10 +-
 docs-ja/pages/permission-modes-ja.md               |   32 +-
 docs-ja/pages/permissions-ja.md                    |   66 +-
 docs-ja/pages/plugin-evals-ja.md                   |    2 +-
 docs-ja/pages/pr-steward-troubleshooting-ja.md     |    1 +
 docs-ja/pages/prompt-caching-ja.md                 |    2 +-
 docs-ja/pages/prompt-library-ja.md                 |    4 +-
 docs-ja/pages/remote-control-ja.md                 |   24 +-
 docs-ja/pages/routines-ja.md                       |    2 +-
 docs-ja/pages/sandbox-environments-ja.md           |   12 +-
 docs-ja/pages/sandboxing-ja.md                     | 1239 +-------------------
 docs-ja/pages/scheduled-tasks-ja.md                |    4 +-
 docs-ja/pages/security-guidance-ja.md              |    4 +-
 docs-ja/pages/security-ja.md                       |   16 +-
 .../self-hosted-environments-configuration-ja.md   |   12 +-
 .../pages/self-hosted-environments-deploy-ja.md    |    2 +-
 .../pages/self-hosted-environments-identity-ja.md  |    2 +-
 docs-ja/pages/self-hosted-environments-ja.md       |    2 +-
 .../self-hosted-environments-quickstart-ja.md      |    4 +-
 .../pages/self-hosted-environments-reference-ja.md |    3 +
 docs-ja/pages/server-managed-settings-ja.md        |    6 +-
 docs-ja/pages/sessions-ja.md                       |    4 +-
 docs-ja/pages/settings-example-ja.md               |   10 +-
 docs-ja/pages/settings-ja.md                       |    2 +-
 docs-ja/pages/settings-reference-ja.md             |  415 ++++---
 docs-ja/pages/setup-ja.md                          |    2 +-
 docs-ja/pages/ship-command-ja.md                   |    2 +-
 docs-ja/pages/skills-ja.md                         |   18 +-
 docs-ja/pages/sub-agents-ja.md                     |   19 +-
 docs-ja/pages/terminal-config-ja.md                |    2 +-
 docs-ja/pages/third-party-integrations-ja.md       |    4 +-
 docs-ja/pages/tools-reference-ja.md                |   22 +-
 docs-ja/pages/troubleshoot-install-ja.md           |   22 +-
 docs-ja/pages/ultrareview-ja.md                    |    2 +-
 docs-ja/pages/voice-dictation-ja.md                |    2 +-
 docs-ja/pages/vs-code-troubleshooting-ja.md        |    7 +-
 docs-ja/pages/web-quickstart-ja.md                 |   16 +-
 docs-ja/pages/workflows-ja.md                      |    4 +-
 docs-ja/pages/worktrees-ja.md                      |   16 +-
 docs-ja/pages/zero-data-retention-ja.md            |    2 +-
 104 files changed, 1101 insertions(+), 1984 deletions(-)
```

**新規追加:**


<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index 92bcb75..40cf884 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -25,9 +25,9 @@ Claude Code は、ローカル開発者設定よりも優先されるマネー
 | 決定 | 選択内容 | 参照 |
 | :- | :- | :- |
-| [API プロバイダーを選択する](#choose-your-api-provider) | Claude Code が認証される場所と課金方法 | [Authentication](https://code.claude.com/docs/ja/authentication.md)、[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) |
-| [設定がデバイスに到達する方法を決定する](#decide-how-settings-reach-devices) | マネージドポリシーが開発者マシンに到達する方法 | [Server-managed settings](https://code.claude.com/docs/ja/server-managed-settings.md)、[Delivery mechanisms](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) |
-| [適用する内容を決める](#decide-what-to-enforce) | どのツール、コマンド、統合が許可されるか | [Permissions](https://code.claude.com/docs/ja/permissions.md)、[Sandboxing](https://code.claude.com/docs/ja/sandboxing.md) |
-| [使用状況の可視性をセットアップする](#set-up-usage-visibility) | 支出と採用を追跡する方法 | [Analytics](https://code.claude.com/docs/ja/analytics.md)、[Monitoring](https://code.claude.com/docs/ja/monitoring-usage.md)、[Costs](https://code.claude.com/docs/ja/costs.md) |
-| [データ処理を確認する](#review-data-handling) | データ保持とコンプライアンス体制 | [Data usage](https://code.claude.com/docs/ja/data-usage.md)、[Security](https://code.claude.com/docs/ja/security.md) |
+| [API プロバイダーを選択する](#choose-your-api-provider) | Claude Code が認証される場所と課金方法 | [認証](https://code.claude.com/docs/ja/authentication.md)、[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) |
+| [設定がデバイスに到達する方法を決定する](#decide-how-settings-reach-devices) | マネージドポリシーが開発者マシンに到達する方法 | [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、[Delivery mechanisms](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) |
+| [適用する内容を決める](#decide-what-to-enforce) | どのツール、コマンド、統合が許可されるか | [権限](https://code.claude.com/docs/ja/permissions.md)、[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)、[サンドボックスポリシー](https://code.claude.com/docs/ja/sandbox-admin-config.md) |
+| [使用状況の可視性をセットアップする](#set-up-usage-visibility) | 支出と採用を追跡する方法 | [分析](https://code.claude.com/docs/ja/analytics.md)、[監視](https://code.claude.com/docs/ja/monitoring-usage.md)、[コスト](https://code.claude.com/docs/ja/costs.md) |
+| [データ処理を確認する](#review-data-handling) | データ保持とコンプライアンス体制 | [データ使用](https://code.claude.com/docs/ja/data-usage.md)、[セキュリティ](https://code.claude.com/docs/ja/security.md) |
 
 ## API プロバイダーを選択する
@@ -45,5 +45,5 @@ Claude Code は複数の API プロバイダーのいずれかを通じて Claud
 一部の Claude Code 機能には claude.ai アカウントが必要です。[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)、[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)、[Code Review](https://code.claude.com/docs/ja/code-review.md)、[Remote Control](https://code.claude.com/docs/ja/remote-control.md)、および [Chrome 拡張機能](https://code.claude.com/docs/ja/chrome.md) は、Console API キーまたはクラウドプロバイダーの認証情報だけでは利用できません。Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry を通じてデプロイする場合は、開発者が Claude for Teams または Enterprise シートも必要かどうかを検討してください。各機能ページにはプラン要件が記載されています。
 
-認証、リージョン、機能パリティをカバーする完全なプロバイダー比較については、[エンタープライズ展開概要](https://code.claude.com/docs/ja/third-party-integrations.md) を参照してください。各プロバイダーの認証セットアップは [Authentication](https://code.claude.com/docs/ja/authentication.md) にあります。
+認証、リージョン、機能パリティをカバーする完全なプロバイダー比較については、[エンタープライズ展開概要](https://code.claude.com/docs/ja/third-party-integrations.md) を参照してください。各プロバイダーの認証セットアップは [認証](https://code.claude.com/docs/ja/authentication.md) にあります。
 
 [ネットワーク設定](https://code.claude.com/docs/ja/network-config.md) のプロキシとファイアウォール要件は、プロバイダーに関係なく適用されます。複数のプロバイダーの前に単一のエンドポイントを配置したい場合、または集中化されたリクエストログを記録したい場合は、[LLM gateway](https://code.claude.com/docs/ja/llm-gateway) を参照してください。
@@ -55,14 +55,14 @@ Claude Code は複数の API プロバイダーのいずれかを通じて Claud
 | メカニズム | 配信 | 優先度 | プラットフォーム |
 | :- | :- | :- | :- |
-| Server-managed | claude.ai 管理コンソール、またはゲートウェイサインイン用の自己ホスト型 [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) | 最高 | すべて |
```

</details>

<details>
<summary>advisor-ja.md</summary>

```diff
diff --git a/docs-ja/pages/advisor-ja.md b/docs-ja/pages/advisor-ja.md
index fab6796..ebb1f62 100644
--- a/docs-ja/pages/advisor-ja.md
+++ b/docs-ja/pages/advisor-ja.md
@@ -162,7 +162,7 @@ advisor は常に完全な会話を受け取り、Claude がタイミングを
 ## コスト
 
-Claude が advisor を呼び出すと、advisor モデルが会話を読むため、各呼び出しはメインモデルの使用に加えて advisor モデルのレートでトークンを消費します。これらの advisor トークンがどのように課金されるかは、お支払い方法によって異なります。
+Claude が advisor を呼び出すと、advisor モデルが会話を読むため、各呼び出しはメインモデルの使用に加えて advisor モデルのレートでトークンを消費します。これらの advisor トークンがどのように課金されるかは、アカウントの種類によって異なります。
 
-* **API 課金**: advisor トークンに対して advisor モデルの入力および出力レートで課金されます
+* **API の課金**: advisor トークンは advisor モデルの入力および出力の料金で課金されます
 * **サブスクリプションプラン**: advisor 使用量はプランの使用制限にカウントされます。ただし、Fable advisor は Fable 使用量が課金される計画では[使用クレジット](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits)に課金されます
 
```

</details>

<details>
<summary>agent-teams-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-teams-ja.md b/docs-ja/pages/agent-teams-ja.md
index 5214691..4261f6a 100644
--- a/docs-ja/pages/agent-teams-ja.md
+++ b/docs-ja/pages/agent-teams-ja.md
@@ -42,5 +42,5 @@ agent:
 Subagents は結果をメインエージェントに報告します。エージェントチームでは、チームメンバーがタスクリストを共有し、作業を要求し、互いに直接通信します。
 
-| | Subagents | エージェントチーム |
+| | サブエージェント | エージェントチーム |
 | :- | :- | :- |
 | **コンテキスト** | 独自のコンテキストウィンドウ。結果は呼び出し元に返される | 独自のコンテキストウィンドウ。完全に独立 |
@@ -181,5 +181,5 @@ v2.1.251 より前は、`CLAUDE_CODE_SUBAGENT_MODEL` がこの順序で最初に
 Claude Code は、チームメンバーに対して選択したモデルを、[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) 許可リストが存在する場合はそれに対してチェックします。許可リストが値をブロックすると、Claude Code は別のモデルを代替します。
 
-* **`opus` などのファミリーエイリアス**：Anthropic API および AWS 上の Claude Platform では、Claude Code はチームメンバーを許可リストが許可するそのファミリーの最新バージョンで実行します。プロバイダー固有のモデル ID を持つプロバイダーでは、[代替が動作しない](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection)場合、ブロックされたエイリアスは次の箇条書きに従って他のブロックされた値のようにフォールバックします。
+* **`opus` などのファミリーエイリアス**：Anthropic API および AWS 上の Claude Platform では、Claude Code はチームメンバーを許可リストが許可するそのファミリーの最新バージョンで実行します。プロバイダー固有のモデル ID を持つプロバイダーでは、[代替が動作しない](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection)ため、ブロックされたエイリアスは次の箇条書きに従って他のブロックされた値のようにフォールバックします。
 * **プロバイダー固有のモデル ID を持つプロバイダーで代替が動作しないファミリーエイリアス、またはそのファミリーに許可されたバージョンがないもの、またはその他のブロックされた値**：Claude Code はチームメンバーをリーダーのモデルで実行します。`CLAUDE_CODE_SUBAGENT_MODEL` を設定した場合、Claude Code はそのモデルを最初に試し、これらの同じルールの下で実行します。
 
@@ -235,5 +235,5 @@ Ask the researcher teammate to shut down
 リーダーはシャットダウンリクエストを送信します。チームメンバーは承認して適切に終了するか、説明付きで却下できます。
 
-リーダーのセッションが正常に終了すると、Claude Code はチーム設定ディレクトリを削除します。削除されるディレクトリと、ディスク上に残るディレクトリについては、[Architecture](#architecture) を参照してください。
+リーダーのセッションが正常に終了すると、Claude Code はチーム設定ディレクトリを削除します。削除されるディレクトリと、ディスク上に残るディレクトリについては、[アーキテクチャ](#architecture) を参照してください。
 
 ### hooks で品質ゲートを実施する
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index 29b592c..cf78062 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -438,5 +438,5 @@ Completed
 サブエージェントやワークフローなど、特定の種類のバックグラウンド作業が実行中にセッションを終了すると、`Background work is running` ダイアログが表示され、その作業が停止することを警告します。`Move to background and exit` を選択すると、`/background` と同じ方法でセッションをバックグラウンドに移動してシェルに戻ります。エージェントビューが [オフになっている](#turn-off-agent-view) 場合、このオプションは表示されません。
 
-リスト上のバックグラウンドセッションが既にその会話の名前を持っている場合、Claude Code は新しい行の名前に `my-session (2)` のような番号を付け、既存の行の名前はそのままにします。新しい行の名前を変更するには、エージェントビューでその行を選択して `Ctrl+R` を押します。
+リスト上の別のバックグラウンドセッションがすでにその会話の名前を持っている場合、Claude Code は新しい行の名前に `my-session (2)` のように番号を付け、既存の行の名前はそのまま残します。新しい行の名前を変更するには、エージェントビューでその行を選択して `Ctrl+R` を押します。
 
 #### /fork でセッションをコピーする
@@ -627,4 +627,5 @@ Claude Code がセッションの削除を拒否する理由の 1 つは、[work
 * worktree を自分で作成し、その中からセッションを開始した場合、worktree はディスク上に残り、保持するか削除するかを自分で決められます。
 * Claude がリポジトリ内に作成した worktree ディレクトリに `.git` ファイルがなくなっている場合、そのディレクトリはディスク上に残るため、自分で削除してください。worktree のブランチはリポジトリに残るため、そのブランチ上のコミットは保持されます。
+* `worktree kept because session <id> also uses it` が表示された場合は、別のセッションがその worktree を共有しています。削除したセッションはリストから消え、worktree はコミットされていない変更とともにディスク上に残ります。worktree を削除するには、もう一方のセッションが終了するまで待ち、残しておきたいものをコミットしてプッシュしてから、そのセッションも削除してください。
 
 ##### Claude Code が拒否した後にセッションを削除する
@@ -843,5 +844,5 @@ Claude Code は、エージェントビューに一覧表示されるすべて
 * **スーパーバイザー自体が停止した**（たとえば、そのプロセスが Claude Code の外部から終了された場合）：macOS と Linux では、約 1 分以内に新しいスーパーバイザーが接続しない限り、セッションは停止します。スーパーバイザーを起動するには、シェルで `claude agents` を実行します。その 1 分を過ぎた場合は、[スーパーバイザー停止後もセッションを実行し続ける](#keep-sessions-running-after-the-supervisor-stops)を参照してください。
 
-セッションのプロセスが停止または再起動すると、Claude がそのセッションで開始したバックグラウンドのシェルコマンドとバックグラウンドのサブエージェントは、次のプロセスに引き継がれます。動的ワークフローは、[Claude が再起動した場合にのみ続行されます](#dynamic-workflows-when-you-background)。実行中のモニターと、サブエージェントが開始したシェルコマンドは、プロセスとともに停止します。セッションを削除すると、引き継がれたものはすべて停止します。代わりにこれらすべてをプロセスとともに停止するには、[`CLAUDE_CODE_DISABLE_BG_EXIT_HANDOFF`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定します。
+セッションのプロセスが停止または再起動すると、Claude がそのセッションで開始したバックグラウンドのシェルコマンドとバックグラウンドのサブエージェントは、次のプロセスに引き継がれます。動的ワークフローは、[Claude がワークフローを再起動した場合にのみ続行されます](#dynamic-workflows-when-you-background)。実行中のモニターと、サブエージェントが開始したシェルコマンドは、プロセスとともに停止します。セッションを削除すると、引き継がれたものはすべて停止します。代わりにこれらすべてをプロセスとともに停止するには、[`CLAUDE_CODE_DISABLE_BG_EXIT_HANDOFF`](https://code.claude.com/docs/ja/env-vars#variables) を `1` に設定します。
 
 スーパーバイザーとそのセッションは、対話型セッションと同じ保存済みの認証情報で認証します。`PATH` を含め、どの設定とシェル変数がセッションに渡されるかについては、[設定とプロバイダー](#settings-and-provider)を参照してください。ゲートウェイのエンドポイントについては、[LLM ゲートウェイ](#llm-gateway)を参照してください。
@@ -1035,5 +1036,5 @@ Claude を並列実行する他の方法、および実行するセッション
 * [クロスセッションメッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)：セッション間で検出結果を相互に渡す
 * [Agent teams](https://code.claude.com/docs/ja/agent-teams.md)：互いにメッセージを送信する複数のセッションを調整
-* [Claude Code on the web](https://code.claude.com/docs/ja/claude-code-on-the-web.md)：ローカルではなく、マネージドクラウド環境でセッションを実行
+* [クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)：ローカルではなく、マネージドクラウド環境でセッションを実行
 * [Projects](https://code.claude.com/docs/ja/claude-projects.md)：Claude が 1 つの会話から並列クラウドセッションを調整し、どのセッションが必要かを通知します
```

</details>

<details>
<summary>amazon-bedrock-ja.md</summary>

```diff
diff --git a/docs-ja/pages/amazon-bedrock-ja.md b/docs-ja/pages/amazon-bedrock-ja.md
index 12b532f..e3fc7a7 100644
--- a/docs-ja/pages/amazon-bedrock-ja.md
+++ b/docs-ja/pages/amazon-bedrock-ja.md
@@ -262,5 +262,5 @@ export ANTHROPIC_DEFAULT_HAIKU_MODEL='us.anthropic.claude-haiku-4-5-20251001-v1:
 | `ANTHROPIC_BEDROCK_REGION_PREFIX=eu` | `eu.anthropic.claude-opus-5-5`、優先プレフィックス付きの組み込みデフォルト |
 
-現在および従来のモデル ID については、[Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) を参照してください。ピン環境変数の完全なリストについては、[Model configuration](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments) を参照してください。
+現在および従来のモデル ID については、[Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) を参照してください。ピン環境変数の完全なリストについては、[モデル設定](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments) を参照してください。
 
 ピン変数が設定されていない場合、Claude Code はこれらのデフォルトモデルを使用します。
@@ -322,5 +322,5 @@ export ANTHROPIC_MODEL='arn:aws:bedrock:us-east-2:your-account-id:application-in
 ```
 
-ユーザーが `/model` でこれらのバージョンのいずれかを選択すると、Claude Code はマップされた ARN で Amazon Bedrock を呼び出します。同じマッピングは `--model` または `ANTHROPIC_MODEL` を通じて Anthropic モデル ID を直接渡す場合に適用されます。オーバーライドのないバージョンは、組み込み Amazon Bedrock モデル ID またはスタートアップで検出された一致する推論プロファイルにフォールバックします。v2.1.200 より前では、`--model` と `ANTHROPIC_MODEL` の値はオーバーライドマップを通さずに Amazon Bedrock に到達していました。オーバーライドが `availableModels` および他のモデル設定とどのように相互作用するかについては、[Override model IDs per version](https://code.claude.com/docs/ja/model-config.md#override-model-ids-per-version) を参照してください。
+ユーザーが `/model` でこれらのバージョンのいずれかを選択すると、Claude Code はマップされた ARN で Amazon Bedrock を呼び出します。同じマッピングは `--model` または `ANTHROPIC_MODEL` を通じて Anthropic モデル ID を直接渡す場合に適用されます。オーバーライドのないバージョンは、組み込み Amazon Bedrock モデル ID またはスタートアップで検出された一致する推論プロファイルにフォールバックします。v2.1.200 より前では、`--model` と `ANTHROPIC_MODEL` の値はオーバーライドマップを通さずに Amazon Bedrock に到達していました。オーバーライドが `availableModels` および他のモデル設定とどのように相互作用するかについては、[バージョンごとのモデル ID の上書き](https://code.claude.com/docs/ja/model-config.md#override-model-ids-per-version) を参照してください。
 
 ## スタートアップモデルチェック
@@ -555,5 +555,5 @@ export CLAUDE_CODE_USE_MANTLE=1
 ```
 
-Mantle モデルを `/model` ピッカーに表示するには、[settings file](https://code.claude.com/docs/ja/settings.md) の `availableModels` にその ID をリストします。この設定は、ピッカーをリストされたエントリに制限する働きもあります。`anthropic.claude-haiku-4-5` をリストすると、単独の `haiku` エイリアスがピッカーから削除されるため、引き続き選択可能にしておきたいバージョンについては、バージョンプレフィックスまたは完全な ID もリストしてください。Mantle ID と `haiku` エイリアスは同じモデルファミリーに解決されるため、マージはより具体的なエントリのみを保持します。[Merge behavior](https://code.claude.com/docs/ja/model-config.md#merge-behavior) を参照してください。
+Mantle モデルを `/model` ピッカーに表示するには、[設定ファイル](https://code.claude.com/docs/ja/settings.md) の `availableModels` にその ID をリストします。この設定は、ピッカーをリストされたエントリに制限する働きもあります。`anthropic.claude-haiku-4-5` をリストすると、単独の `haiku` エイリアスがピッカーから削除されるため、引き続き選択可能にしておきたいバージョンについては、バージョンプレフィックスまたは完全な ID もリストしてください。Mantle ID と `haiku` エイリアスは同じモデルファミリーに解決されるため、マージはより具体的なエントリのみを保持します。[マージの動作](https://code.claude.com/docs/ja/model-config.md#merge-behavior) を参照してください。
 
 ```json theme={null}
@@ -563,5 +563,5 @@ Mantle モデルを `/model` ピッカーに表示するには、[settings file]
 ```
 
-`anthropic.` プレフィックス付きのエントリはカスタムピッカーオプションとして追加され、そのうち Mantle 形式に一致するものが Mantle にルーティングされます。`anthropic.claude-haiku-4-5` をアカウントに付与されたモデル ID に置き換えます。`availableModels` が他のモデル設定とどのように相互作用するかについては、[Restrict model selection](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection) を参照してください。
+`anthropic.` プレフィックス付きのエントリはカスタムピッカーオプションとして追加され、そのうち Mantle 形式に一致するものが Mantle にルーティングされます。`anthropic.claude-haiku-4-5` をアカウントに付与されたモデル ID に置き換えます。`availableModels` が他のモデル設定とどのように相互作用するかについては、[モデル選択を制限する](https://code.claude.com/docs/ja/model-config.md#restrict-model-selection) を参照してください。
```

</details>

<details>
<summary>approvals-classifiers-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-classifiers-ja.md b/docs-ja/pages/approvals-classifiers-ja.md
index 0ddcd8c..c613adf 100644
--- a/docs-ja/pages/approvals-classifiers-ja.md
+++ b/docs-ja/pages/approvals-classifiers-ja.md
@@ -101,5 +101,7 @@ Claude Approvals には、事前構築済みの分類器 `claude/code_review` 
 ## カスタム分類器を追加する
 
-カスタム分類器では、プルリクエストに関する質問を記述し、Claude モデルがそれに回答します。分類器をリポジトリ内のファイルで定義し、ルールでその名前を指定します。
+カスタム分類器では、プルリクエストに関する質問を記述し、Claude モデルがそれに回答します。マージする前に回答を確認するには、[過去のプルリクエストでテストします](https://code.claude.com/docs/ja/eval-builder.md#test-a-claude-approvals-classifier)。
+
+分類器をリポジトリ内のファイルで定義し、ルールでその名前を指定します。
 
 1. **分類器を定義する**: `.claude/classifiers/` の下に、小文字、数字、`_` で名前を付けたフォルダーを作成します。その中に、質問と選択肢となる回答を記述した [`def.yml`](#classifier-definition-file-keys) を保存します。ルールでは、フォルダー `change_risk` を `repo/change_risk` と記述します。
```

</details>

<details>
<summary>approvals-policy-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-policy-ja.md b/docs-ja/pages/approvals-policy-ja.md
index eb9568e..3e816c5 100644
--- a/docs-ja/pages/approvals-policy-ja.md
+++ b/docs-ja/pages/approvals-policy-ja.md
@@ -468,5 +468,5 @@ rules:
 **Organization policy** スイッチがオフの間、ポリシーファイルのないリポジトリでは、デフォルトブランチで必須になっている **Claude Approvals** チェックは通常 neutral で終了します。GitHub はこれを合格として扱います。
 
-組織のポリシーファイルを削除した場合、または構成リポジトリから Claude GitHub App を削除した場合も、組織のルールは適用されなくなります。いずれかを行う前に手順 1 と 2 を完了し、その後に手順 4 を行ってください。
+組織のポリシーファイルを削除した場合、または構成リポジトリから Claude GitHub App を削除した場合も、組織のルールは適用されなくなります。いずれかを行う前に手順 1 と 2 を完了し、その操作の後に手順 4 を行ってください。
 
 ### 複数の GitHub ホストのユーザーを指定する
```

</details>

<details>
<summary>approvals-pull-requests-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-pull-requests-ja.md b/docs-ja/pages/approvals-pull-requests-ja.md
index efa0b71..fc31d72 100644
--- a/docs-ja/pages/approvals-pull-requests-ja.md
+++ b/docs-ja/pages/approvals-pull-requests-ja.md
@@ -15,5 +15,5 @@ agent:
 > Claude Approvals のチェックのタイトルが何を意味し、次に何をすべきかを確認し、コメントコマンドを使い、Claude やフォークからのプルリクエストに対応します
 
-[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) が有効になっている場合、評価対象のプルリクエストに **Claude Approvals** という名前のチェックが追加されます。このチェックは、リポジトリ内の[ポリシーファイル](https://code.claude.com/docs/ja/approvals-policy.md)に従って、まだ誰がプルリクエストを承認する必要があるかを報告します。リポジトリでこのチェックが必須になっている場合、GitHub はチェックが成功するまでマージをブロックできます。ドラフトであるなどの理由でプルリクエストにチェックがない場合は、[No Claude Approvals check appeared](https://code.claude.com/docs/ja/approvals-troubleshooting.md#no-claude-approvals-check-appeared) を参照してください。
+[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) が有効になっている場合、評価対象のプルリクエストに **Claude Approvals** という名前のチェックが追加されます。このチェックは、リポジトリ内の[ポリシーファイル](https://code.claude.com/docs/ja/approvals-policy.md)に従って、まだ誰がプルリクエストを承認する必要があるかを報告します。リポジトリでこのチェックが必須になっている場合、GitHub はチェックが成功するまでマージをブロックできます。ドラフトであるなどの理由でプルリクエストにチェックがない場合は、[Claude Approvals チェックが表示されない](https://code.claude.com/docs/ja/approvals-troubleshooting.md#no-claude-approvals-check-appeared) を参照してください。
 
 ## Claude Approvals を通過させる
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-11</summary>

**変更ファイル:**

```
 docs-ja/pages/accessibility-ja.md                  |   8 ++
 docs-ja/pages/admin-setup-ja.md                    |  10 +-
 docs-ja/pages/advisor-ja.md                        |   8 ++
 docs-ja/pages/agent-teams-ja.md                    |   8 ++
 docs-ja/pages/agent-view-ja.md                     |  12 +-
 docs-ja/pages/agents-ja.md                         |   8 ++
 docs-ja/pages/amazon-bedrock-ja.md                 |  20 +++-
 docs-ja/pages/analytics-ja.md                      |  10 +-
 docs-ja/pages/approvals-classifiers-ja.md          |   8 ++
 docs-ja/pages/approvals-github-rules-ja.md         |  12 +-
 docs-ja/pages/approvals-ja.md                      |  10 +-
 docs-ja/pages/approvals-policy-ja.md               | 133 ++++++++++++++++++---
 docs-ja/pages/approvals-pull-requests-ja.md        |   9 +-
 docs-ja/pages/approvals-setup-ja.md                |  14 ++-
 docs-ja/pages/approvals-troubleshooting-ja.md      |  10 ++
 docs-ja/pages/artifacts-ja.md                      |  16 ++-
 docs-ja/pages/authentication-ja.md                 |  18 ++-
 docs-ja/pages/auto-mode-classifier-billing-ja.md   |   8 ++
 docs-ja/pages/auto-mode-config-ja.md               |   8 ++
 docs-ja/pages/best-practices-ja.md                 |   8 ++
 docs-ja/pages/champion-kit-ja.md                   |  10 +-
 docs-ja/pages/changelog.md                         | 108 +++++++++++++++++
 docs-ja/pages/channels-ja.md                       |  20 +++-
 docs-ja/pages/channels-reference-ja.md             |  10 +-
 docs-ja/pages/checkpointing-ja.md                  |   8 ++
 docs-ja/pages/chrome-ja.md                         |   8 ++
 docs-ja/pages/claude-apps-gateway-config-ja.md     |  24 ++--
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     |  12 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |  10 +-
 docs-ja/pages/claude-apps-gateway-on-aws-ja.md     |   8 ++
 docs-ja/pages/claude-apps-gateway-on-gcp-ja.md     |   8 ++
 .../pages/claude-apps-gateway-spend-limits-ja.md   |   8 ++
 docs-ja/pages/claude-code-on-the-web-ja.md         |  15 ++-
 docs-ja/pages/claude-directory-ja.md               |  14 +++
 ...-models-on-google-cloud-anthropic-managed-ja.md |   8 ++
 docs-ja/pages/claude-platform-on-aws-ja.md         |  16 ++-
 docs-ja/pages/claude-projects-ja.md                |  37 +++---
 docs-ja/pages/claude-security-ja.md                |   8 ++
 docs-ja/pages/claude-ship-ja.md                    |   8 ++
 docs-ja/pages/cli-reference-ja.md                  |   8 ++
 docs-ja/pages/cloud-environments-ja.md             |  35 ++++--
 docs-ja/pages/code-mode-ja.md                      |   8 ++
 docs-ja/pages/code-review-costs-ja.md              |   8 ++
 docs-ja/pages/code-review-customize-ja.md          |   8 ++
 docs-ja/pages/code-review-ja.md                    |   8 ++
 docs-ja/pages/code-review-local-ja.md              |   8 ++
 docs-ja/pages/code-review-pull-requests-ja.md      |   8 ++
 docs-ja/pages/code-review-setup-ja.md              |  10 +-
 docs-ja/pages/code-review-troubleshooting-ja.md    |  14 ++-
 docs-ja/pages/commands-ja.md                       |   8 ++
 docs-ja/pages/common-workflows-ja.md               |   8 ++
 docs-ja/pages/communications-kit-ja.md             |   8 ++
 docs-ja/pages/computer-use-ja.md                   |   9 +-
 docs-ja/pages/context-window-ja.md                 |   8 ++
 docs-ja/pages/corporate-launcher-ja.md             |   8 ++
 docs-ja/pages/costs-ja.md                          |  10 +-
 docs-ja/pages/cross-session-messaging-ja.md        |   8 ++
 docs-ja/pages/data-usage-ja.md                     |   8 ++
 docs-ja/pages/debug-your-config-ja.md              |  10 +-
 docs-ja/pages/deep-links-ja.md                     |  11 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |  19 ++-
 docs-ja/pages/desktop-ja.md                        |  69 +++++------
 docs-ja/pages/desktop-linux-ja.md                  |  10 +-
 docs-ja/pages/desktop-quickstart-ja.md             |   8 ++
 docs-ja/pages/desktop-scheduled-tasks-ja.md        |   8 ++
 docs-ja/pages/desktop-wsl-ja.md                    |   8 ++
 docs-ja/pages/devcontainer-ja.md                   |   8 ++
 docs-ja/pages/env-vars-ja.md                       |  13 +-
 docs-ja/pages/errors-ja.md                         |  87 +++++++++-----
 docs-ja/pages/fast-mode-ja.md                      |   8 ++
 docs-ja/pages/feature-availability-ja.md           |  15 ++-
 docs-ja/pages/features-overview-ja.md              |   9 +-
 docs-ja/pages/fullscreen-ja.md                     |   8 ++
 docs-ja/pages/gateways-ja.md                       |   8 ++
 docs-ja/pages/github-actions-cloud-providers-ja.md |   8 ++
 docs-ja/pages/github-actions-ja.md                 |  14 ++-
 docs-ja/pages/github-enterprise-server-ja.md       |   8 ++
 docs-ja/pages/gitlab-ci-cd-ja.md                   |   8 ++
 docs-ja/pages/glossary-ja.md                       | 107 +++++++++++++++--
 docs-ja/pages/goal-ja.md                           |  14 ++-
 docs-ja/pages/google-vertex-ai-ja.md               |  20 +++-
 docs-ja/pages/headless-ja.md                       |  10 +-
 docs-ja/pages/hipaa-setup-ja.md                    |   8 ++
 docs-ja/pages/hooks-guide-ja.md                    |  26 +++-
 docs-ja/pages/hooks-ja.md                          | 119 ++++++++++++++----
 docs-ja/pages/how-claude-code-works-ja.md          |   8 ++
 docs-ja/pages/interactive-mode-ja.md               |  10 +-
 docs-ja/pages/jetbrains-ja.md                      |   8 ++
 docs-ja/pages/keybindings-ja.md                    |   8 ++
 docs-ja/pages/large-codebases-ja.md                |   8 ++
 docs-ja/pages/legal-and-compliance-ja.md           |   8 ++
 docs-ja/pages/llm-gateway-connect-ja.md            |  14 ++-
 docs-ja/pages/llm-gateway-ja.md                    |   8 ++
 docs-ja/pages/llm-gateway-protocol-ja.md           |   8 ++
 docs-ja/pages/llm-gateway-rollout-ja.md            |   8 ++
 docs-ja/pages/managed-mcp-ja.md                    |  18 ++-
 docs-ja/pages/managed-settings-ja.md               |  21 ++--
 docs-ja/pages/mcp-ja.md                            |  51 +++++---
 docs-ja/pages/mcp-quickstart-ja.md                 |   8 ++
 docs-ja/pages/memory-ja.md                         |  10 +-
 docs-ja/pages/microsoft-foundry-ja.md              |  24 ++--
 docs-ja/pages/mobile-ja.md                         |  24 ++--
 docs-ja/pages/model-config-ja.md                   |   8 ++
 docs-ja/pages/monitoring-usage-ja.md               |  14 ++-
 docs-ja/pages/network-config-ja.md                 |   8 ++
 docs-ja/pages/output-styles-ja.md                  |   8 ++
 docs-ja/pages/overview-ja.md                       |  19 ++-
 docs-ja/pages/permission-modes-ja.md               |  34 ++++--
 docs-ja/pages/permissions-ja.md                    |  40 ++++---
 docs-ja/pages/platforms-ja.md                      |  16 ++-
 docs-ja/pages/plugin-evals-ja.md                   |  22 ++--
 docs-ja/pages/pr-steward-ja.md                     |   8 ++
 docs-ja/pages/pr-steward-pull-requests-ja.md       |  26 ++--
 docs-ja/pages/pr-steward-security-ja.md            |   8 ++
 docs-ja/pages/pr-steward-setup-ja.md               |  12 +-
 docs-ja/pages/pr-steward-troubleshooting-ja.md     |  10 +-
 docs-ja/pages/prompt-caching-ja.md                 |   8 ++
 docs-ja/pages/prompt-library-ja.md                 |  92 +++++++++++++-
 docs-ja/pages/quickstart-ja.md                     |   8 ++
 docs-ja/pages/remote-control-ja.md                 |  11 +-
 docs-ja/pages/routines-ja.md                       |  10 +-
 docs-ja/pages/sandbox-environments-ja.md           |   8 ++
 docs-ja/pages/sandboxing-ja.md                     |  16 ++-
 docs-ja/pages/scheduled-tasks-ja.md                |   8 ++
 docs-ja/pages/security-guidance-ja.md              |  10 +-
 docs-ja/pages/security-ja.md                       |   8 ++
 .../self-hosted-environments-configuration-ja.md   |   8 ++
 .../pages/self-hosted-environments-deploy-ja.md    |  76 +++++++++++-
 .../pages/self-hosted-environments-identity-ja.md  |   8 ++
 docs-ja/pages/self-hosted-environments-ja.md       |   8 ++
 .../self-hosted-environments-quickstart-ja.md      |  10 +-
 .../pages/self-hosted-environments-reference-ja.md |   8 ++
 .../pages/self-hosted-environments-testing-ja.md   |   8 ++
 docs-ja/pages/server-managed-settings-ja.md        |   8 ++
 docs-ja/pages/sessions-ja.md                       |  10 +-
 docs-ja/pages/settings-example-ja.md               |  14 ++-
 docs-ja/pages/settings-ja.md                       |  12 +-
 docs-ja/pages/settings-reference-ja.md             |  72 ++++++-----
 docs-ja/pages/setup-ja.md                          |  12 +-
 docs-ja/pages/share-sessions-ja.md                 |  10 +-
 docs-ja/pages/ship-command-ja.md                   |   8 ++
 docs-ja/pages/ship-command-troubleshooting-ja.md   |   8 ++
 docs-ja/pages/skills-ja.md                         |  16 ++-
 docs-ja/pages/statusline-ja.md                     |  10 +-
 docs-ja/pages/sub-agents-ja.md                     |   8 ++
 docs-ja/pages/terminal-config-ja.md                |   8 ++
 docs-ja/pages/third-party-integrations-ja.md       |   8 ++
 docs-ja/pages/tools-reference-ja.md                |  10 +-
 docs-ja/pages/troubleshoot-install-ja.md           |  30 ++---
 docs-ja/pages/troubleshooting-ja.md                |  12 +-
 docs-ja/pages/ultrareview-ja.md                    |  30 +++--
 docs-ja/pages/voice-dictation-ja.md                |  10 +-
 docs-ja/pages/vs-code-guide-ja.md                  |  14 ++-
 docs-ja/pages/vs-code-ja.md                        | 107 +++++++++++++++++
 docs-ja/pages/vs-code-settings-ja.md               |  12 +-
 docs-ja/pages/vs-code-troubleshooting-ja.md        |   8 ++
 docs-ja/pages/web-quickstart-ja.md                 |  14 ++-
 docs-ja/pages/workflows-ja.md                      |  10 +-
 docs-ja/pages/worktrees-ja.md                      |  10 +-
 docs-ja/pages/zero-data-retention-ja.md            |   8 ++
 160 files changed, 2324 insertions(+), 446 deletions(-)
```

<details>
<summary>accessibility-ja.md</summary>

```diff
diff --git a/docs-ja/pages/accessibility-ja.md b/docs-ja/pages/accessibility-ja.md
index 8ba8ffd..35a5f7f 100644
--- a/docs-ja/pages/accessibility-ja.md
+++ b/docs-ja/pages/accessibility-ja.md
@@ -1,2 +1,10 @@
+---
+agent:
+  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
+  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
+  method: GET
+  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
+---
+
 > ## Documentation Index
 > Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
```

</details>

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index 72dcd4d..92bcb75 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -1,2 +1,10 @@
+---
+agent:
+  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
+  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
+  method: GET
+  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
+---
+
 > ## Documentation Index
 > Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
@@ -226,5 +234,5 @@ Team、Enterprise、Claude API、およびクラウドプロバイダープラ
 * 更新後にターミナルを再起動する
 
-開発者が「You haven't been added to your organization yet」というメッセージを見た場合、そのシートには Claude Code アクセスが含まれておらず、管理コンソールで更新する必要があります。
+開発者に「You haven't been added to your organization yet」と表示された場合は、[プロビジョニングモード](https://support.claude.com/en/articles/13133195-set-up-jit-or-scim-provisioning) が求める方法でその開発者を追加したこと、および利用可能なシートがあることを確認してください。
 
 ## 次のステップ
```

</details>

<details>
<summary>advisor-ja.md</summary>

```diff
diff --git a/docs-ja/pages/advisor-ja.md b/docs-ja/pages/advisor-ja.md
index c42ee78..fab6796 100644
--- a/docs-ja/pages/advisor-ja.md
+++ b/docs-ja/pages/advisor-ja.md
@@ -1,2 +1,10 @@
+---
+agent:
+  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
+  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
+  method: GET
+  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
+---
+
 > ## Documentation Index
 > Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
```

</details>

<details>
<summary>agent-teams-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-teams-ja.md b/docs-ja/pages/agent-teams-ja.md
index c8e2907..5214691 100644
--- a/docs-ja/pages/agent-teams-ja.md
+++ b/docs-ja/pages/agent-teams-ja.md
@@ -1,2 +1,10 @@
+---
+agent:
+  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
+  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
+  method: GET
+  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
+---
+
 > ## Documentation Index
 > Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index f6179f1..29b592c 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -1,2 +1,10 @@
+---
+agent:
+  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
+  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
+  method: GET
+  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
+---
+
 > ## Documentation Index
 > Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
@@ -73,5 +81,5 @@ claude agents
 **1. 設定をオンにする**
 
-通常の `claude` セッションで `/config` を実行し、**デフォルトでエージェントビューを開く**をオンにします。メニューをスキップするには、[`defaultToAgentsView`](https://code.claude.com/docs/ja/settings-reference#defaulttoagentsview) キーを直接設定します。
+通常の `claude` セッションで `/config` を実行し、**Open agents view by default** をオンにします。メニューを使わずに設定するには、[`defaultToAgentsView`](https://code.claude.com/docs/ja/settings-reference#defaulttoagentsview) キーを直接設定します。
 
 ```text theme={null}
@@ -379,5 +387,5 @@ Completed
 | 入力 | 効果 |
 | :- | :- |
-| `<agent-name> <prompt>` | 最初の単語がカスタム [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md) 名と一致する場合、そのサブエージェントがフロントマターの設定でセッションのメインエージェントとして実行されます |
+| `<agent-name> <prompt>` | 最初の単語がカスタム [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md) 名と一致する場合、そのサブエージェントがセッションのメインエージェントとして実行されます |
 | `@<agent-name>` | プロンプト内の任意の場所でカスタムサブエージェントをメンションして、メインエージェントとして実行します |
 | `@<repo>` | リポジトリをメンションして、そこでセッションを実行します。どのリポジトリがリストされるかについては [特定のディレクトリにディスパッチする](#dispatch-to-a-specific-directory) を参照してください |
```

</details>

<details>
<summary>agents-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agents-ja.md b/docs-ja/pages/agents-ja.md
index c13774f..2d673d8 100644
--- a/docs-ja/pages/agents-ja.md
+++ b/docs-ja/pages/agents-ja.md
@@ -1,2 +1,10 @@
+---
+agent:
+  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
+  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
+  method: GET
+  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
+---
+
 > ## Documentation Index
 > Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
```

</details>

<details>
<summary>amazon-bedrock-ja.md</summary>

```diff
diff --git a/docs-ja/pages/amazon-bedrock-ja.md b/docs-ja/pages/amazon-bedrock-ja.md
index e03a6e5..12b532f 100644
--- a/docs-ja/pages/amazon-bedrock-ja.md
+++ b/docs-ja/pages/amazon-bedrock-ja.md
@@ -1,2 +1,10 @@
+---
+agent:
+  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
+  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
+  method: GET
+  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
+---
+
 > ## Documentation Index
 > Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
@@ -54,5 +62,5 @@ AWS への認証方法を選択します。`~/.aws` ディレクトリから検
 ウィザードの代わりに環境変数を使用して Amazon Bedrock を設定する場合（例えば CI やスクリプト化されたエンタープライズロールアウト）、以下の手順に従ってください。
 
-### ユースケースの詳細を送信する
+### 1. ユースケースの詳細を送信する
 
 Anthropic モデルを初めて呼び出す前に、ユースケースの詳細を送信してください。これは AWS アカウントごとに 1 回行います。
@@ -65,5 +73,5 @@ Anthropic モデルを初めて呼び出す前に、ユースケースの詳細
 AWS Organizations を使用している場合、[`PutUseCaseForModelAccess` API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutUseCaseForModelAccess.html) を使用して管理アカウントからフォームを 1 回送信できます。この呼び出しには `bedrock:PutUseCaseForModelAccess` IAM 権限が必要です。承認は自動的に子アカウントに拡張されます。
 
-### AWS 認証情報を設定する
+### 2. AWS 認証情報を設定する
 
 Claude Code は AWS SDK のデフォルト認証情報チェーンを使用します。Amazon EC2 インスタンスプロファイルや Amazon ECS タスク認証情報など、マシンがすでにそのチェーンに認証情報を提供している場合は、[ステップ 3](#3-configure-claude-code) に進んでください。
@@ -191,5 +199,5 @@ Claude Code は AWS SSO および企業 ID プロバイダーの自動認証情
```

</details>

<details>
<summary>analytics-ja.md</summary>

```diff
diff --git a/docs-ja/pages/analytics-ja.md b/docs-ja/pages/analytics-ja.md
index 980ce64..800ff3e 100644
--- a/docs-ja/pages/analytics-ja.md
+++ b/docs-ja/pages/analytics-ja.md
@@ -1,2 +1,10 @@
+---
+agent:
+  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
+  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
+  method: GET
+  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
+---
+
 > ## Documentation Index
 > Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
@@ -24,5 +32,5 @@ Team と Enterprise ダッシュボードには以下が含まれます。
 * **使用メトリクス**：受け入れられたコード行数、提案受け入れ率、日次アクティブユーザー数とセッション数
 * **貢献メトリクス**：[GitHub 統合](#enable-contribution-metrics)を使用した Claude Code 支援による PR とシップされたコード行数
-* **リーダーボード**：Claude Code 使用量でランク付けされたトップコントリビューター
+* **リーダーボード**：プルリクエスト数またはコード行数によるトップコントリビューター
 * **データエクスポート**：カスタムレポート用に貢献データを CSV としてダウンロード
 
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-10</summary>

**変更ファイル:**

```
 docs-ja/pages/accessibility-ja.md                  |    2 +-
 docs-ja/pages/admin-setup-ja.md                    |    8 +-
 docs-ja/pages/agent-view-ja.md                     |    2 +-
 docs-ja/pages/amazon-bedrock-ja.md                 |   10 +-
 docs-ja/pages/artifacts-ja.md                      |    2 +-
 docs-ja/pages/auto-mode-classifier-billing-ja.md   |    6 +-
 docs-ja/pages/auto-mode-config-ja.md               |    2 +-
 docs-ja/pages/best-practices-ja.md                 |    8 +-
 docs-ja/pages/champion-kit-ja.md                   |    8 +-
 docs-ja/pages/changelog.md                         |   93 ++
 docs-ja/pages/checkpointing-ja.md                  |    9 +
 docs-ja/pages/chrome-ja.md                         |   12 +-
 docs-ja/pages/claude-apps-gateway-config-ja.md     |   58 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |   44 +-
 docs-ja/pages/claude-code-on-the-web-ja.md         |   18 +-
 docs-ja/pages/claude-directory-ja.md               |    2 +-
 docs-ja/pages/claude-projects-ja.md                |   36 +-
 docs-ja/pages/claude-security-ja.md                |    2 +-
 docs-ja/pages/cloud-environments-ja.md             |   13 +-
 docs-ja/pages/code-review-costs-ja.md              |    2 +-
 docs-ja/pages/common-workflows-ja.md               |    2 +-
 docs-ja/pages/communications-kit-ja.md             |   22 +-
 docs-ja/pages/computer-use-ja.md                   |    2 +-
 docs-ja/pages/context-window-ja.md                 |   19 +-
 docs-ja/pages/costs-ja.md                          |    4 +-
 docs-ja/pages/data-usage-ja.md                     |    2 +-
 docs-ja/pages/deep-links-ja.md                     |    2 +-
 docs-ja/pages/desktop-ja.md                        |   47 +-
 docs-ja/pages/desktop-linux-ja.md                  |    1 -
 docs-ja/pages/desktop-quickstart-ja.md             |   13 +-
 docs-ja/pages/desktop-scheduled-tasks-ja.md        |    4 +-
 docs-ja/pages/env-vars-ja.md                       |   17 +-
 docs-ja/pages/errors-ja.md                         |   65 +-
 docs-ja/pages/fast-mode-ja.md                      |    4 +-
 docs-ja/pages/fullscreen-ja.md                     |    2 -
 docs-ja/pages/github-enterprise-server-ja.md       |    2 +-
 docs-ja/pages/gitlab-ci-cd-ja.md                   |   20 +-
 docs-ja/pages/glossary-ja.md                       |   14 +-
 docs-ja/pages/google-vertex-ai-ja.md               |   11 +-
 docs-ja/pages/headless-ja.md                       |    6 +
 docs-ja/pages/hooks-guide-ja.md                    |   18 +-
 docs-ja/pages/hooks-ja.md                          |   64 +-
 docs-ja/pages/how-claude-code-works-ja.md          |    2 +-
 docs-ja/pages/interactive-mode-ja.md               |   14 +-
 docs-ja/pages/jetbrains-ja.md                      |    4 +-
 docs-ja/pages/keybindings-ja.md                    |    6 +-
 docs-ja/pages/large-codebases-ja.md                |    4 +-
 docs-ja/pages/llm-gateway-connect-ja.md            |    4 +-
 docs-ja/pages/managed-mcp-ja.md                    |   38 +-
 docs-ja/pages/managed-settings-ja.md               |    4 +-
 docs-ja/pages/mcp-ja.md                            |   65 +-
 docs-ja/pages/mcp-quickstart-ja.md                 |    2 +-
 docs-ja/pages/microsoft-foundry-ja.md              |    2 +-
 docs-ja/pages/mobile-ja.md                         |    2 +-
 docs-ja/pages/model-config-ja.md                   |   23 +-
 docs-ja/pages/monitoring-usage-ja.md               |    4 +-
 docs-ja/pages/network-config-ja.md                 |    3 +-
 docs-ja/pages/output-styles-ja.md                  |    4 +-
 docs-ja/pages/overview-ja.md                       |   12 +-
 docs-ja/pages/permission-modes-ja.md               |   21 +-
 docs-ja/pages/permissions-ja.md                    |   13 +-
 docs-ja/pages/plugin-evals-ja.md                   |   22 +-
 docs-ja/pages/pr-steward-setup-ja.md               |    8 +-
 docs-ja/pages/pr-steward-troubleshooting-ja.md     |    2 +-
 docs-ja/pages/prompt-caching-ja.md                 |   31 +-
 docs-ja/pages/remote-control-ja.md                 |    6 +-
 docs-ja/pages/routines-ja.md                       |   15 +-
 docs-ja/pages/sandboxing-ja.md                     |  131 ++-
 docs-ja/pages/security-guidance-ja.md              |    4 +-
 docs-ja/pages/security-ja.md                       |    2 +-
 .../self-hosted-environments-configuration-ja.md   |    4 +-
 docs-ja/pages/server-managed-settings-ja.md        |   11 +-
 docs-ja/pages/sessions-ja.md                       |    6 +-
 docs-ja/pages/settings-reference-ja.md             |  146 ++-
 docs-ja/pages/setup-ja.md                          |    2 +-
 docs-ja/pages/ship-command-troubleshooting-ja.md   |    1 +
 docs-ja/pages/skills-ja.md                         |    7 +-
 docs-ja/pages/sub-agents-ja.md                     |   21 +-
 docs-ja/pages/tools-reference-ja.md                |    6 +-
 docs-ja/pages/troubleshoot-install-ja.md           |    5 +
 docs-ja/pages/troubleshooting-ja.md                |    2 +-
 docs-ja/pages/voice-dictation-ja.md                |    2 +-
 docs-ja/pages/vs-code-ja.md                        | 1236 ++------------------
 docs-ja/pages/web-quickstart-ja.md                 |    2 +-
 docs-ja/pages/worktrees-ja.md                      |    8 +
 85 files changed, 1003 insertions(+), 1582 deletions(-)
```

**新規追加:**


<details>
<summary>accessibility-ja.md</summary>

```diff
diff --git a/docs-ja/pages/accessibility-ja.md b/docs-ja/pages/accessibility-ja.md
index fbe1ee3..8ba8ffd 100644
--- a/docs-ja/pages/accessibility-ja.md
+++ b/docs-ja/pages/accessibility-ja.md
@@ -9,5 +9,5 @@
 Claude Code には、ビジュアルターミナルインターフェースをプレーンな線形テキストに置き換えるスクリーンリーダーモードがあります。ボックス、プログレスアニメーション、インプレース再描画の代わりに、Claude Code はラベル付きの行を出力し、VoiceOver や NVDA などのスクリーンリーダーが順番に読み上げます。完全な会話を保持し、ツール権限を承認し、出力を最後まで確認できます。
 
-スクリーンリーダーモードはオプトインです。スクリーン拡大鏡、モーション削減、またはスクリーンリーダーの代わりにカラーブラインド対応テーマを使用する場合は、[アクセシビリティ設定](#accessibility-settings)テーブルから `CLAUDE_CODE_ACCESSIBILITY`、`prefersReducedMotion`、または `theme` を設定してください。スクリーンリーダーモードはターミナルインターフェースのみを適応させるため、VS Code 拡張機能のチャットパネルではこれを必要としません。Claude Code v2.1.236 以降では、拡張機能は設定なしで[スクリーンリーダーにコンバーセーション活動を通知](https://code.claude.com/docs/ja/vs-code.md#use-a-screen-reader)します。
+スクリーンリーダーモードはオプトインです。スクリーンリーダーの代わりにスクリーン拡大鏡、モーション削減、または色覚異常対応テーマを使用する場合は、[アクセシビリティ設定](#accessibility-settings)テーブルから `CLAUDE_CODE_ACCESSIBILITY`、`prefersReducedMotion`、または `theme` を設定してください。VS Code では、Claude Code v2.1.236 以降であれば、拡張機能のチャットパネルはこのモードなしで[スクリーンリーダーと連携して動作](https://code.claude.com/docs/ja/vs-code-settings.md#use-a-screen-reader)します。
 
 ## スクリーンリーダーモードをオンにする
```

</details>

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index 6155261..72dcd4d 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -5,7 +5,7 @@
 # 組織向けに Claude Code をセットアップする
 
-> Claude Code を展開する管理者向けの決定マップ。API プロバイダー、マネージド設定、ポリシー実行、使用状況監視、データ処理をカバーしています。
+> Claude Code を展開する管理者向けの決定マップ。API プロバイダー、マネージド設定、ポリシーの強制適用、使用状況監視、データ処理をカバーしています。
 
-Claude Code は、ローカル開発者設定よりも優先されるマネージド設定を通じて組織ポリシーを実行します。これらの設定は Claude 管理コンソール、モバイルデバイス管理（MDM）システム、またはディスク上のファイルから配信します。設定は Claude が到達できるツール、コマンド、サーバー、ネットワーク宛先を制御します。
+Claude Code は、ローカル開発者設定よりも優先されるマネージド設定を通じて組織ポリシーを強制適用します。これらの設定は Claude 管理コンソール、モバイルデバイス管理（MDM）システム、またはディスク上のファイルから配信します。設定は Claude が到達できるツール、コマンド、サーバー、ネットワーク宛先を制御します。
 
 このページでは、展開の決定を順番に説明します。各行は以下のセクションと、その領域の参照ページにリンクしています。
@@ -19,5 +19,5 @@ Claude Code は、ローカル開発者設定よりも優先されるマネー
 | [API プロバイダーを選択する](#choose-your-api-provider) | Claude Code が認証される場所と課金方法 | [Authentication](https://code.claude.com/docs/ja/authentication.md)、[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) |
 | [設定がデバイスに到達する方法を決定する](#decide-how-settings-reach-devices) | マネージドポリシーが開発者マシンに到達する方法 | [Server-managed settings](https://code.claude.com/docs/ja/server-managed-settings.md)、[Delivery mechanisms](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) |
-| [実行する内容を決定する](#decide-what-to-enforce) | どのツール、コマンド、統合が許可されるか | [Permissions](https://code.claude.com/docs/ja/permissions.md)、[Sandboxing](https://code.claude.com/docs/ja/sandboxing.md) |
+| [適用する内容を決める](#decide-what-to-enforce) | どのツール、コマンド、統合が許可されるか | [Permissions](https://code.claude.com/docs/ja/permissions.md)、[Sandboxing](https://code.claude.com/docs/ja/sandboxing.md) |
 | [使用状況の可視性をセットアップする](#set-up-usage-visibility) | 支出と採用を追跡する方法 | [Analytics](https://code.claude.com/docs/ja/analytics.md)、[Monitoring](https://code.claude.com/docs/ja/monitoring-usage.md)、[Costs](https://code.claude.com/docs/ja/costs.md) |
 | [データ処理を確認する](#review-data-handling) | データ保持とコンプライアンス体制 | [Data usage](https://code.claude.com/docs/ja/data-usage.md)、[Security](https://code.claude.com/docs/ja/security.md) |
@@ -58,5 +58,5 @@ claude.ai の [**Organization settings > Desktop 3P**](https://claude.ai/admin-s
 組織が複数のプロバイダーを混在させている場合、claude.ai ユーザー向けに [server-managed settings](https://code.claude.com/docs/ja/server-managed-settings.md) を設定し、他のユーザーがマネージドポリシーを受け取るように [ファイルベースまたは plist/registry フォールバック](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)を設定してください。
 
-plist と HKLM レジストリの場所は任意のプロバイダーで機能し、書き込みに管理者権限が必要なため、改ざんに強いです。HKCU の Windows ユーザーレジストリは昇格なしで書き込み可能なため、実行チャネルではなく便利なデフォルトとして扱ってください。
+plist と HKLM レジストリの場所は任意のプロバイダーで機能し、書き込みに管理者権限が必要なため、改ざんに強いです。HKCU の Windows ユーザーレジストリは昇格なしで書き込み可能なため、強制適用チャネルではなく便利なデフォルトとして扱ってください。
 
 デフォルトでは WSL は `/etc/claude-code` の Linux ファイルパスのみを読み取ります。同じマシン上の WSL に Windows レジストリと `C:\Program Files\ClaudeCode` ポリシーを拡張するには、これらの管理者のみが使用できる Windows ソースのいずれかで [`wslInheritsWindowsSettings: true`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings) を設定してください。
```

</details>

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index 50a84c4..f6179f1 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -369,5 +369,5 @@ Completed
 エージェントビューの下部の入力にプロンプトを入力して `Enter` キーを押すと、新しいバックグラウンドセッションが開始されます。セッションはプロンプトから自動的に名前が付けられます。後で `Ctrl+R` で名前を変更できます。
 
-自動名は [Haiku クラスのモデル](https://code.claude.com/docs/ja/model-config.md) が書いた短いラベルです。セッションが後から取得した名前もその行に表示されます。これには、そのセッションで [プランを承認](https://code.claude.com/docs/ja/permission-modes.md#review-and-approve-a-plan) したときにセッションに付けられる [生成されたタイトル](https://code.claude.com/docs/ja/sessions.md#name-your-sessions) も含まれます。
+自動名は [Haiku クラスのモデル](https://code.claude.com/docs/ja/model-config.md) が書いた短いラベルです。後で [セッションの名前を変更](https://code.claude.com/docs/ja/sessions.md#name-your-sessions) すると、新しい名前がその行に表示されます。
 
 プロンプトに画像を貼り付けて、スクリーンショットや図をタスクに含めることができます。
```

</details>

<details>
<summary>amazon-bedrock-ja.md</summary>

```diff
diff --git a/docs-ja/pages/amazon-bedrock-ja.md b/docs-ja/pages/amazon-bedrock-ja.md
index a266295..e03a6e5 100644
--- a/docs-ja/pages/amazon-bedrock-ja.md
+++ b/docs-ja/pages/amazon-bedrock-ja.md
@@ -235,5 +235,5 @@ Claude Code で Amazon Bedrock を有効にする場合、以下の点に注意
 これらの環境変数を特定の Amazon Bedrock モデル ID に設定してください。
 
-`ANTHROPIC_DEFAULT_OPUS_MODEL` がない場合、Amazon Bedrock の `opus` エイリアスは Opus 5.5 に解決されます。`ANTHROPIC_DEFAULT_SONNET_MODEL` がない場合、`sonnet` エイリアスは Sonnet 4.5 に解決されます。[Mantle](#use-the-mantle-endpoint) のみを使用するセッションでは Sonnet 5 に解決されます。
+`ANTHROPIC_DEFAULT_OPUS_MODEL` がない場合、Amazon Bedrock の `opus` エイリアスは Opus 5.5 に解決されます。`ANTHROPIC_DEFAULT_SONNET_MODEL` がない場合、`sonnet` エイリアスは Sonnet 4.5 に解決されます。[Mantle](#use-the-mantle-endpoint) のみを使用するセッションでは Sonnet 5 に解決されます。`ANTHROPIC_DEFAULT_HAIKU_MODEL` がない場合、`haiku` エイリアスは Haiku 4.5 に解決されます。v2.1.293 以降の Invoke API で Haiku 5.5 を使用するには、その [Anthropic モデル ID](#map-each-model-version-to-an-inference-profile) を渡します: `claude --model claude-haiku-5-5`。
 
 この例では各エイリアスを特定のバージョンにピンしています。
@@ -467,5 +467,11 @@ Claude Code に必要な権限を持つ IAM ポリシーを作成します。
 ## 1M トークンコンテキストウィンドウ
 
-Fable モデル、Sonnet 5 以降、および Opus 4.7 以降は、Amazon Bedrock の Invoke API と [Mantle エンドポイント](#use-the-mantle-endpoint)の両方で、デフォルトで [1M トークンコンテキストウィンドウ](https://platform.claude.com/docs/ja/build-with-claude/context-windows#context-window-sizes-by-model)で実行されます。`[1m]` サフィックスは不要です。アプリケーション推論プロファイル ARN は、[`modelOverrides`](#map-each-model-version-to-an-inference-profile) のエントリがそのモデルを ARN にマッピングしている場合に 1M ウィンドウを使用します。代わりに 200K ウィンドウを維持するには、[`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/ja/model-config#turn-off-1m-context) を設定します。
+次のモデルは、Amazon Bedrock の Invoke API と [Mantle エンドポイント](#use-the-mantle-endpoint)の両方で、デフォルトで [1M トークンコンテキストウィンドウ](https://platform.claude.com/docs/ja/build-with-claude/context-windows#context-window-sizes-by-model)で実行されます。`[1m]` サフィックスは不要です。
+
+* Fable モデル
+* Sonnet 5 以降
+* Opus 4.7 以降
+
+Haiku 5.5 も、Invoke API ではデフォルトで 1M ウィンドウで実行されます。アプリケーション推論プロファイル ARN は、[`modelOverrides`](#map-each-model-version-to-an-inference-profile) のエントリがそのモデルを ARN にマッピングしている場合に 1M ウィンドウを使用します。代わりに 200K ウィンドウを維持するには、[`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/ja/model-config#turn-off-1m-context) を設定します。
 
 Invoke API 上の Opus 4.6 と Sonnet 4.6 は、`[1m]` バリアントを選択すると 1M ウィンドウを使用します。[セットアップウィザード](#sign-in-with-bedrock)は、モデルをピン留めするときに 1M コンテキストオプションを提供します。代わりに手動でピン留めしたモデルで有効にするには、モデル ID に `[1m]` を追加します。ピンを変更せずに 1M ウィンドウを使用する方法を含む詳細については、[サードパーティデプロイ用にモデルをピン留めする](https://code.claude.com/docs/ja/model-config.md#pin-models-for-third-party-deployments)を参照してください。
```

</details>

<details>
<summary>artifacts-ja.md</summary>

```diff
diff --git a/docs-ja/pages/artifacts-ja.md b/docs-ja/pages/artifacts-ja.md
index c390ba7..2fdd29d 100644
--- a/docs-ja/pages/artifacts-ja.md
+++ b/docs-ja/pages/artifacts-ja.md
@@ -84,5 +84,5 @@ Add a per-region breakdown below the summary chart and republish.
 ```
 
-別のセッションからアーティファクトを更新するには、Claude にその URL を指定するか、[`/artifacts`](#find-an-artifact-again) で添付します。どちらもない場合、新しいセッションは既存のアーティファクトを更新する代わりに、新しいアーティファクトを作成します。
+別のセッションからアーティファクトを更新するには、Claude にその URL を指定するか、[`/artifacts`](#find-an-artifact-again) で添付します。
 
 ```text wrap theme={null}
```

</details>

<details>
<summary>auto-mode-classifier-billing-ja.md</summary>

```diff
diff --git a/docs-ja/pages/auto-mode-classifier-billing-ja.md b/docs-ja/pages/auto-mode-classifier-billing-ja.md
index ca12149..3aea70d 100644
--- a/docs-ja/pages/auto-mode-classifier-billing-ja.md
+++ b/docs-ja/pages/auto-mode-classifier-billing-ja.md
@@ -5,7 +5,9 @@
 # auto モード分類器リクエスト料金
 
-> Claude Code の通知「このセッションは auto モードの無料分類器リクエストの対象ではありません」を解決する：その意味、表示される理由、対処方法。
+> Claude Code の auto モードで表示される、このセッションは対象外であるという通知を解決します：その意味、表示される理由、対処方法。
 
-[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、シェルコマンドやネットワークリクエストなどのアクションが実行される前に、分類器がそれらをチェックします。[サーバー側のチェックが有効](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)な環境では、サーバーがセッション自体のモデルリクエストの一部としてこれらのチェックを無料で実行します。この通知は、サーバーのチェックがセッションに届いていないため、Claude Code が代わりに独自の分類器リクエストを行っていることを意味します。
+[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、シェルコマンドやネットワークリクエストなどのアクションが実行される前に、分類器がそれらをチェックします。[サーバー側のチェックが有効](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)な環境では、サーバーがセッション自体のモデルリクエストの一部としてこれらのチェックを実行します。
+
+この通知は、サーバーのチェックがセッションに届いていないため、Claude Code が代わりに独自の分類器リクエストを行っていることを意味します：
 
 ```text theme={null}
```

</details>

<details>
<summary>auto-mode-config-ja.md</summary>

```diff
diff --git a/docs-ja/pages/auto-mode-config-ja.md b/docs-ja/pages/auto-mode-config-ja.md
index f045801..bd200b9 100644
--- a/docs-ja/pages/auto-mode-config-ja.md
+++ b/docs-ja/pages/auto-mode-config-ja.md
@@ -60,5 +60,5 @@ Claude のプッシュおよびプルリクエストコマンドの前に人間
 ## 分類器が設定を読み込む場所
 
-分類器は Claude 自体が読み込む同じ [CLAUDE.md](https://code.claude.com/docs/ja/memory.md) コンテンツを読み込むため、プロジェクトの CLAUDE.md に「force push を絶対にしない」のような指示があれば、Claude と分類器の両方を同時に制御します。プロジェクト規約と動作ルールについては、ここから始めてください。
+分類器は、起動時に読み込まれる [CLAUDE.md](https://code.claude.com/docs/ja/memory.md) のコンテンツを読み込みます。作業ディレクトリのサブディレクトリにある CLAUDE.md や [パススコープのルール](https://code.claude.com/docs/ja/memory.md#path-specific-rules) など、[オンデマンドで読み込まれる](https://code.claude.com/docs/ja/memory.md#how-claude-md-files-load) ファイルは、読み込まれてもそのコンテンツには追加されません。Claude と分類器の両方を制御するには、「force push を絶対にしない」のような指示をプロジェクトルートの CLAUDE.md に記述してください。
 
 複数のプロジェクトに適用されるルール（信頼できるインフラストラクチャや組織全体の拒否ルールなど）については、`autoMode` 設定ブロックを使用してください。分類器は以下のスコープから `autoMode` を読み込みます。
```

</details>

<details>
<summary>best-practices-ja.md</summary>

```diff
diff --git a/docs-ja/pages/best-practices-ja.md b/docs-ja/pages/best-practices-ja.md
index fc37a9d..681eb22 100644
--- a/docs-ja/pages/best-practices-ja.md
+++ b/docs-ja/pages/best-practices-ja.md
@@ -247,5 +247,5 @@ Claude が結果を読める限り、チェックはほぼ何でも構いませ
 * プロンプトで：`run the auth tests after, and keep going until they pass`。満足したかどうかは Claude 自身が判断します。これはどんなタスクでも、今すぐ、設定なしで機能します。
 * ゴールとして：[`/goal all tests in tests/auth pass and lint is clean`](https://code.claude.com/docs/ja/goal) は、別のモデルが毎ターン後に会話と照らし合わせてチェックする条件を設定し、Claude はそれが満たされるまで作業を続けます。セッション内で自分でこれが必要になることはまれです。重要になるのは長時間のバックグラウンド実行で、未完了の項目が残っているのに Claude が進捗の要約でターンを終えることがあり、その場合にゴールが Claude を作業に戻します。
-* Stop フックとして：[`Stop` フック](https://code.claude.com/docs/ja/hooks#stop)は Claude がターンを終えようとするたびにスクリプトを実行し、スクリプトが終了コード 2 で終了した場合は Claude を作業に戻します。これは Claude Code（ハーネス）によって強制されるため、型チェックが合格するか[ブロック上限](https://code.claude.com/docs/ja/hooks.md#stop-input)に達するまでターンは終了しません。[後述の例](#enforce-the-check-with-a-stop-hook)があります。
+* Stop フックとして：[`Stop` フック](https://code.claude.com/docs/ja/hooks#stop)は Claude がターンを終えようとするたびにスクリプトを実行し、スクリプトが終了コード 2 で終了した場合は Claude を作業に戻します。これは Claude Code（ハーネス）によって強制されます。ただし、[ブロック上限](https://code.claude.com/docs/ja/hooks.md#stop-input)や[スキーマに一致する構造化出力](https://code.claude.com/docs/ja/hooks.md#stop-decision-control)などの例外があります。[後述の例](#enforce-the-check-with-a-stop-hook)があります。
 * コードを書いていない誰かによって：ターミナルでは、[`/code-review`](https://code.claude.com/docs/ja/code-review-local) が、ユーザーとの会話を一度も見ていない新しいサブエージェントで差分をレビューします。
 
@@ -324,7 +324,7 @@ use a subagent to review the rate limiter diff against SPEC.md, check every requ
 ```
 
-フックを確認するには、Prettier がフォーマットするファイルにインデントの崩れた行を追加するよう Claude に依頼します。保存されたファイルはインデントが修正された状態になります。
+フックを確認するには、Prettier がフォーマットするファイルにインデントの崩れた行を追加するよう Claude に依頼します。保存されたファイルはインデントが修正された状態になります。`sed -i` などのシェルコマンドで Claude が変更したファイルもフォーマットするには、変更されたファイルを探して[作業ツリーをスキャンするフックを追加します](https://code.claude.com/docs/ja/hooks-guide.md#filter-hooks-with-matchers)。
 
-マイグレーションのルールは、`migrations/` 配下のパスに対して終了コード 2 で終了する [`PreToolUse` フック](https://code.claude.com/docs/ja/hooks-guide#block-edits-to-protected-files)になります。自分で書く必要はありません。`write a hook that blocks edits to the migrations folder` とプロンプトすればよく、結果は `/hooks` で確認できます。ただし、やりすぎは禁物です。フックは例外が*ゼロ*のルールのためのもので、`Prefer named exports` には例外がたくさんあるため、これは `CLAUDE.md` に残します。
+マイグレーションのルールは、`migrations/` 配下のパスに対して終了コード 2 で終了する [`PreToolUse` フック](https://code.claude.com/docs/ja/hooks-guide#block-edits-to-protected-files)になります。Claude に `write a hook that blocks edits to the migrations folder` と依頼し、`/hooks` で確認します。一部のシェルコマンドによる編集もブロックするには、[`Edit(./migrations/**)` の拒否ルール](https://code.claude.com/docs/ja/permissions#what-read-and-edit-rules-cover)を追加します。ただし、やりすぎは禁物です。フックは例外が*ゼロ*のルールのためのもので、`Prefer named exports` には例外がたくさんあるため、これは `CLAUDE.md` に残します。
 
 ### 権限ルールとサンドボックスでアクセスを制限する
@@ -438,5 +438,5 @@ auto モードがアクションをブロックすると通知が届き、その
 * 正しく仕上げられるかどうかが見落としやすいケースにかかっているときは、`/effort high` または `/effort xhigh` で引き上げます。自分が書いていないコードのバグ、不安定なテスト、古い形式を読んでいる箇所を Claude がすべて見つけなければならないスキーマ変更などです。Claude はより多くのエッジケースをチェックし、回答前に自分の作業をより多く検証します。追加の時間とトークンはそこに使われます。
 * 素早くやり取りしながら、いずれにせよ各結果をレビューするときは、`/effort low` で引き下げます。ブレインストーミング、最初のスケッチ、いくつかのファイルにわたる名前変更などです。Claude はより早く出発点を示してくれますし、すべてのステップをユーザーが舵取りしているので、追加の熟考をしても待ち時間以外はあまり変わらなかったでしょう。
-* `max` は、セキュリティ脆弱性の調査のように、ユーザーなしで Claude に取り組んでほしい難しい問題のために取っておきます。通常のタスクでは考えすぎる傾向があり、`high` で得られたものと変わらないかもしれない回答に多く支払うことになります。
+* `max` は、セキュリティ脆弱性の調査のように、ユーザーの手を借りずに Claude にじっくり取り組ませたい難しい問題のために取っておきましょう。通常のタスクでは考えすぎる傾向があるため、回答のコストが高くなり、`high` で得られた回答より良くなるとは限りません。
 * 日常的な作業の途中で難しい質問が 1 つだけあるときのように、次のメッセージだけに必要な場合は、設定を変更する代わりにそのプロンプトに [`ultrathink`](https://code.claude.com/docs/ja/model-config#use-ultrathink-for-one-off-deep-reasoning) を入れます。
 
```

</details>

<details>
<summary>champion-kit-ja.md</summary>

```diff
diff --git a/docs-ja/pages/champion-kit-ja.md b/docs-ja/pages/champion-kit-ja.md
index 2258b6b..e0c2692 100644
--- a/docs-ja/pages/champion-kit-ja.md
+++ b/docs-ja/pages/champion-kit-ja.md
@@ -71,5 +71,5 @@
 
 ```text theme={null}
-Stop hook を設定して、長いタスクが完了したときにデスクトップ通知を受け取るようにしました。
+Stop フックを設定して、長いタスクが完了したときにデスクトップ通知を受け取るようにしました。
 リファクタリングを開始し、立ち去り、完了したときに通知されました。
 設定はスレッドにあります。
@@ -78,5 +78,5 @@ Stop hook を設定して、長いタスクが完了したときにデスクト
 ```text theme={null}
 plan モードがあるからこそ、重要なコードでも安心してこれを使えます。
-「plan」が表示されるまで Shift+Tab を押してください。ソースを編集せずに、
+「plan」が表示されるまで Shift+Tab を押してください。Claude は作業を始める前に、
 提案する変更を示してくれます。
 ```
@@ -107,5 +107,5 @@ plan モードがあるからこそ、重要なコードでも安心してこれ
 | - | - | - |
 | 「最初に何を試すべきですか？」 | 実際だが限定的なタスク、理想的には退屈だが難しくないため、その人が延期している bug または chore を推奨します。 | [Common workflows](https://code.claude.com/docs/ja/common-workflows.md) |
-| 「自分のコードを任せても大丈夫ですか？」 | plan モードを紹介します。`Shift+Tab` を押すと plan モードに切り替わり、Claude はソースを編集せずに調査を行い、変更を提案します。 | [Permissions](https://code.claude.com/docs/ja/permissions.md) |
+| 「自分のコードを任せても大丈夫ですか？」 | plan モードを紹介します。`Shift+Tab` を押すと plan モードに切り替わり、Claude は作業を始める前に調査を行い、変更を提案します。 | [Permissions](https://code.claude.com/docs/ja/permissions.md) |
 | 「セットアップの価値はありますか？」 | インストールには約 2 分かかり、ターミナルで実行され、IDE 拡張機能は不要です。`/init` を 1 回実行するだけで、作業を開始するのに十分です。 | [Quickstart](https://code.claude.com/docs/ja/quickstart.md) |
 | 「不正な結果が生成されました。」 | 失敗を Claude に戻すことを奨励します。エラーメッセージまたは失敗したテストを貼り付けることは、元のリクエストを言い換えるよりもはるかに効果的です。 | [Common workflows](https://code.claude.com/docs/ja/common-workflows.md) |
@@ -180,5 +180,5 @@ plan モードがあるからこそ、重要なコードでも安心してこれ
 | - | - |
 | 適切なコンテキストを提供する | `@file` または `@directory/` 参照を使用するか、エラーまたはログ出力を直接貼り付けます。関連するコンテキストを提供することは、精巧なプロンプトよりも効果的です。 |
-| 編集前に計画を確認する | `Shift+Tab` を押して plan モードに入ります。Claude はソースを編集せずに調査を行い、変更を提案します。 |
+| 編集前に計画を確認する | `Shift+Tab` を押して plan モードに入ります。Claude は作業を開始する前に調査を行い、変更を提案します。 |
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-09</summary>

**変更ファイル:**

```
 docs-ja/pages/approvals-setup-ja.md                |   9 +-
 docs-ja/pages/artifacts-ja.md                      |   9 +-
 docs-ja/pages/best-practices-ja.md                 |   8 +-
 docs-ja/pages/changelog.md                         |  80 +++++++++++-
 docs-ja/pages/channels-ja.md                       |   2 +-
 docs-ja/pages/claude-directory-ja.md               |  37 +++---
 docs-ja/pages/claude-platform-on-aws-ja.md         |   2 +-
 docs-ja/pages/common-workflows-ja.md               |  10 +-
 docs-ja/pages/context-window-ja.md                 |   2 +
 docs-ja/pages/deep-links-ja.md                     |   4 +
 docs-ja/pages/desktop-ja.md                        |   9 +-
 docs-ja/pages/env-vars-ja.md                       |   5 +-
 docs-ja/pages/errors-ja.md                         |   2 +
 docs-ja/pages/features-overview-ja.md              |  15 +--
 docs-ja/pages/goal-ja.md                           |   2 +-
 docs-ja/pages/how-claude-code-works-ja.md          |   8 +-
 docs-ja/pages/interactive-mode-ja.md               |  20 +--
 docs-ja/pages/keybindings-ja.md                    |  12 +-
 docs-ja/pages/large-codebases-ja.md                |   4 +-
 docs-ja/pages/managed-mcp-ja.md                    |  24 +++-
 docs-ja/pages/managed-settings-ja.md               |   6 +-
 docs-ja/pages/mcp-ja.md                            |   5 +-
 docs-ja/pages/memory-ja.md                         |  33 +++--
 docs-ja/pages/mobile-ja.md                         |  30 +++++
 docs-ja/pages/monitoring-usage-ja.md               |  13 +-
 docs-ja/pages/network-config-ja.md                 |  11 +-
 docs-ja/pages/overview-ja.md                       |  10 +-
 docs-ja/pages/permission-modes-ja.md               |  17 +--
 docs-ja/pages/permissions-ja.md                    |   4 +-
 docs-ja/pages/prompt-caching-ja.md                 |   2 +-
 docs-ja/pages/remote-control-ja.md                 |  21 +++-
 docs-ja/pages/sandboxing-ja.md                     |   8 +-
 .../pages/self-hosted-environments-reference-ja.md |   2 +-
 docs-ja/pages/server-managed-settings-ja.md        |   6 +-
 docs-ja/pages/sessions-ja.md                       |   8 +-
 docs-ja/pages/settings-ja.md                       |   3 +-
 docs-ja/pages/settings-reference-ja.md             |  38 ++++--
 docs-ja/pages/setup-ja.md                          |  10 +-
 docs-ja/pages/sub-agents-ja.md                     |  30 ++---
 docs-ja/pages/vs-code-ja.md                        | 135 +++++++++++----------
 40 files changed, 424 insertions(+), 232 deletions(-)
```

<details>
<summary>approvals-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-setup-ja.md b/docs-ja/pages/approvals-setup-ja.md
index 41427f8..5dc7fe2 100644
--- a/docs-ja/pages/approvals-setup-ja.md
+++ b/docs-ja/pages/approvals-setup-ja.md
@@ -62,5 +62,5 @@ rules:
 このスターターポリシーを使用すると、各変更に 2 人を求めることができます。ポリシーを適用すると、プルリクエストには通常、作成者以外に 1 人のユーザーが必要で、Claude はコメントのみ行います。
 
-このポリシーでは、両方のルールが 2 人を求めます。最初のルールは `claude/code_review` を [`advisory`](https://code.claude.com/docs/ja/approvals-policy#advisory) の下に記載しているため、レビューは Code Review の設定に従います。
+このポリシーでは、最初のルールが `claude/code_review` を [`advisory`](https://code.claude.com/docs/ja/approvals-policy#advisory) の下に記載しているため、プルリクエストは[課金対象の Code Review](#what-approvals-costs) を受けることがあります。
 
 ```yaml theme={null}
@@ -144,7 +144,12 @@ observe モードで表示される **Claude Approvals** チェックのタイ
 Approvals は、ポリシーが開始するモデル実行に対して組織の使用クレジットを課金し、observe モードも課金されます。課金は、[使用クレジットがオフになっている間も開始され、継続します](https://code.claude.com/docs/ja/claude-ship.md#how-each-claude-ship-agent-is-billed)。どのポリシーファイルからも課金が開始されないようにするには、Owner が組織全体で [Approvals をオフにする](#turn-off-approvals)ことができます。
 
+ポリシーが開始する課金対象の実行は、次の方法で停止できます。
+
+* **分類器を削除する**: `claude/code_review` とその他の[分類器](https://code.claude.com/docs/ja/approvals-classifiers.md)をポリシーファイルから取り除きます。これにより承認が必要な人が変わる可能性があり、通常は[自動 Code Review も停止します](https://code.claude.com/docs/ja/approvals.md#keep-automatic-code-reviews)。
+* **ポリシーファイルを削除するか Approvals をオフにする**: リポジトリまたは組織について、[Approvals をオフにする](#turn-off-approvals)の順序に従います。その後、Code Review は[独自の設定](https://code.claude.com/docs/ja/code-review-setup.md#set-when-reviews-run)に従って実行され、それらのレビューは課金されます。
+
 ### Approvals のコスト
 
-`if` 条件に `claude/code_review` を含むポリシーは、プルリクエストが開かれたときとプッシュのたびに、[課金対象の Code Review](https://code.claude.com/docs/ja/code-review-costs.md) を開始する可能性があります。これらのレビューを停止するには、条件から `advisory` に移動します。`claude/code_review` が [`level`](https://code.claude.com/docs/ja/approvals-classifiers#read-a-classifier’s-answer-from-a-rule) なしで `advisory` の下にのみある場合、レビューは Code Review の設定に従います。
+`if` 条件または [`advisory`](https://code.claude.com/docs/ja/approvals-policy#advisory) の下で `claude/code_review` を指定すると、プルリクエストが開かれたときとプッシュのたびに、[Code Review の課金](https://code.claude.com/docs/ja/code-review-costs.md)が発生する可能性があります。
 
 ルールは他の[分類器](https://code.claude.com/docs/ja/approvals-classifiers.md)を読み取ることもできます。`claude/diff` とカスタム分類器では、[モデルを呼び出す実行](https://code.claude.com/docs/ja/approvals-classifiers.md#what-a-classifier-run-costs)ごとに課金されます。カスタム分類器の各実行を制限するには、その [`budget`](https://code.claude.com/docs/ja/approvals-classifiers#budget) キーを設定します。
```

</details>

<details>
<summary>artifacts-ja.md</summary>

```diff
diff --git a/docs-ja/pages/artifacts-ja.md b/docs-ja/pages/artifacts-ja.md
index 678384a..c390ba7 100644
--- a/docs-ja/pages/artifacts-ja.md
+++ b/docs-ja/pages/artifacts-ja.md
@@ -322,5 +322,5 @@ Claude がアーティファクトを構築する際、独自のパレット、
 Claude はデザインシステムを独自の選択肢より高い優先度として扱い、プロンプトを両方より高い優先度として扱います。上記の見出しと形式は例です。色、フォント、スペーシングの明確なリストであれば、どのようなものでも機能します。
 
-タイポグラフィについて、Claude は Google Fonts からタイプフェイスを読み込むことができます。これはアーティファクトページが読み込むことができる唯一の外部フォントソースです。Claude は他のタイプフェイスを `@font-face` データ URI としてインライン化し、すべてのタイプフェイスにフォールバックスタックを提供するため、フォントが読み込まれない場合でもページは引き続きレンダリングされます。特定のタイプフェイスを使用するには、プロンプトまたはデザインシステムで名前を付けます。
+タイポグラフィについて、Claude は Google Fonts からタイプフェイスを読み込むことができます。Claude はその他のタイプフェイスを `@font-face` データ URI としてインライン化し、すべてのタイプフェイスにフォールバックスタックを提供するため、フォントが読み込まれない場合でもページは引き続きレンダリングされます。特定のタイプフェイスを使用するには、プロンプトまたはデザインシステムで名前を指定します。
 
 ## テンプレートからアーティファクトを開始する
@@ -414,5 +414,6 @@ README などのコードベースに属するドキュメントはファイル
 | 制約 | 効果 |
 | :- | :- |
-| 外部リクエスト | ページは Google Fonts からタイプフェイスを読み込むことができ、[5 つのパブリック CDN ホスト](#allowlist-the-viewer-domain)からスクリプトを読み込むことができます：cdnjs、unpkg、Tailwind と jQuery CDN、および jsDelivr 上の `/npm/` などの選択されたパス。CSP はすべての外部画像とその他すべての外部スクリプト、スタイルシート、フォントをブロックし、`fetch`、XHR、WebSocket 呼び出しがページ自身のオリジンと Google Fonts ホストにのみ到達できるようにします。Claude はページが必要とするライブラリをこれらの CDN の 1 つから読み込み、その他すべての CSS と JavaScript をインライン化し、画像をデータ URI として埋め込みます。[コネクタ呼び出し](#pull-live-data-with-mcp-connectors)は claude.ai を通じて行われ、ネットワーク呼び出しを自身で実行します。 |
+| 外部フォントとスクリプト | ページは Google Fonts からタイプフェイスを読み込むことができます。また、[6 つのパブリック CDN ホスト](https://code.claude.com/docs/ja/network-config.md#third-party-hosts-for-artifact-fonts-and-libraries)からスクリプトを読み込むことができます：cdnjs、Tailwind、jQuery、unpkg、Plotly、および jsDelivr 上の `/npm/` などの選択されたパス。 |
+| その他の外部リクエスト | CSP はその他すべてのサードパーティスクリプトをブロックします。自分のサーバーからの画像や、自分の API への `fetch`、XHR、WebSocket 呼び出しは失敗します。そのため Claude は、ページが必要とするライブラリを許可された CDN のいずれかから読み込み、その他すべての CSS と JavaScript をインライン化し、画像をデータ URI として埋め込みます。[コネクタ呼び出し](#pull-live-data-with-mcp-connectors)は claude.ai を経由し、claude.ai がネットワーク呼び出しを自身で実行します。 |
 | バックエンドなし | アーティファクトは静的ページです。ビューアを自身で認証することはできません。 |
 | ダウンロード | ページはダウンロードを自身で開始することはできません。ビューアがページが生成するファイルを保存できるようにするには、Claude はダウンロード機能を宣言します。[ファイルダウンロードを提供する](#offer-a-file-download)を参照してください。 |
@@ -488,7 +489,5 @@ Enterprise プランでは、Compliance API の [Activity Feed](https://platform
 claude.ai のビューアは、サンドボックス化された `*.claudeusercontent.com` オリジンから各アーティファクトを読み込みます。組織が送信ネットワークアクセスを制限している場合は、`claude.ai` と共にそのドメインをホワイトリストに追加します。完全なリストについては、[ネットワークアクセス要件](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)を参照してください。
 
-[Google Fonts](#improve-the-visual-design)からタイプフェイスを読み込むアーティファクトは、`fonts.googleapis.com` と `fonts.gstatic.com` もリクエストします。どちらのホストもオプションです。ブロックすると、アーティファクトはフォールバックタイプフェイスでレンダリングされます。フォントリクエストが即座に失敗するように、サイレントドロップではなく高速拒否でブロックして、ページの最初のレンダリングが遅延しないようにします。
-
-アーティファクトは、React やチャートパッケージなどの JavaScript ライブラリを `cdnjs.cloudflare.com`、`cdn.jsdelivr.net`、`cdn.tailwindcss.com`、`code.jquery.com`、および `unpkg.com` から読み込むことができ、他の外部ホストからは読み込めません。これらのホストをブロックすると、ライブラリに依存するアーティファクトの部分が機能しません。ブロックされたフォントとは異なり、ブロックされたライブラリにはフォールバックがありません。ブロックされたライブラリリクエストが即座に失敗するように、ここでも高速拒否でブロックして、タイムアウトするまでハングしないようにします。
+アーティファクトは、[サードパーティホスト](https://code.claude.com/docs/ja/network-config.md#third-party-hosts-for-artifact-fonts-and-libraries)からフォントや JavaScript ライブラリを読み込むこともできます。
 
 ### Compliance API でアーティファクトをリストおよび削除する
```

</details>

<details>
<summary>best-practices-ja.md</summary>

```diff
diff --git a/docs-ja/pages/best-practices-ja.md b/docs-ja/pages/best-practices-ja.md
index 720eb11..fc37a9d 100644
--- a/docs-ja/pages/best-practices-ja.md
+++ b/docs-ja/pages/best-practices-ja.md
@@ -248,5 +248,5 @@ Claude が結果を読める限り、チェックはほぼ何でも構いませ
 * ゴールとして：[`/goal all tests in tests/auth pass and lint is clean`](https://code.claude.com/docs/ja/goal) は、別のモデルが毎ターン後に会話と照らし合わせてチェックする条件を設定し、Claude はそれが満たされるまで作業を続けます。セッション内で自分でこれが必要になることはまれです。重要になるのは長時間のバックグラウンド実行で、未完了の項目が残っているのに Claude が進捗の要約でターンを終えることがあり、その場合にゴールが Claude を作業に戻します。
 * Stop フックとして：[`Stop` フック](https://code.claude.com/docs/ja/hooks#stop)は Claude がターンを終えようとするたびにスクリプトを実行し、スクリプトが終了コード 2 で終了した場合は Claude を作業に戻します。これは Claude Code（ハーネス）によって強制されるため、型チェックが合格するか[ブロック上限](https://code.claude.com/docs/ja/hooks.md#stop-input)に達するまでターンは終了しません。[後述の例](#enforce-the-check-with-a-stop-hook)があります。
-* コードを書いていない誰かによって：ターミナルでは、[`/code-review`](https://code.claude.com/docs/ja/code-review-local) が、ユーザーとの会話を一度も見ていない新しいサブエージェントで差分をレビューします。コードを生み出した推論に左右されません。
+* コードを書いていない誰かによって：ターミナルでは、[`/code-review`](https://code.claude.com/docs/ja/code-review-local) が、ユーザーとの会話を一度も見ていない新しいサブエージェントで差分をレビューします。
 
 どの選択肢を使う場合でも、Claude に*証拠*を求めてください。実行したコマンドとその出力、またはスクリーンショットです。「すべてのテストが合格しました」だけではほとんど何もわかりませんし、出力を読むほうが自分でチェックを再実行するより速く済みます。見ていなかったセッションでは、それが唯一の証拠でもあります。
@@ -356,5 +356,5 @@ use a subagent to review the rate limiter diff against SPEC.md, check every requ
 > [!WARNING]
 >
-> auto モードは、厳格なルールではなく、各アクションを判断する分類器モデルです。判断は得意ですが、あらゆる判断と同様に間違うこともあります。また、何をリスクとみなすかを調整することもでき、組織がそれを完全にオフにすることもできます。そのため、「決して」のルールは拒否ルールまたはフックに置くべきです。
+> auto モードは、アクションを判断する分類器モデルです。その判断は得意ですが、あらゆる判断と同様に間違うこともあります。また、何をリスクとみなすかを調整することもでき、組織がそれを完全にオフにすることもできます。そのため、「決して」のルールは拒否ルールまたはフックに置くべきです。
 
 ### ルールを誰に適用するかを選ぶ
@@ -390,5 +390,5 @@ use a subagent to review the rate limiter diff against SPEC.md, check every requ
 * **`bypassPermissions`**：拒否ルールと確認ルールの対象外のものをすべて承認します。使い捨てのコンテナでのみ意味があります。
 
-[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)はこの 2 つの中間に位置し、対話型のターミナルおよび VS Code セッションは[このモードで開始します](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in)。Claude は日常的な承認で止まることなく作業し、別の分類器モデルが実行前に[決まった順序](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)でアクションをチェックします。分類器が重点を置くのは、[人間に止めてほしいと思うようなもの](https://code.claude.com/docs/ja/permission-modes.md#what-the-classifier-blocks-by-default)です：
+[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)はこの 2 つの中間に位置し、対話型のターミナルおよび VS Code セッションは[このモードで開始します](https://code.claude.com/docs/ja/permission-modes.md#which-mode-a-session-starts-in)。Claude は日常的な承認で止まることなく作業し、分類器モデルが実行前に[決まった順序](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)でアクションをチェックします。分類器が重点を置くのは、[人間に止めてほしいと思うようなもの](https://code.claude.com/docs/ja/permission-modes.md#what-the-classifier-blocks-by-default)です：
 
 * `curl | bash`
@@ -546,5 +546,5 @@ Claude に `have the reviewer compare the rate limiter against SPEC.md` と依
 * [`--bare`](https://code.claude.com/docs/ja/headless#start-faster-with-bare-mode) は、フック、スキル、MCP サーバー、およびリポジトリとホームディレクトリにある `CLAUDE.md` ファイルをスキップします。bare モードは claude.ai のログインを使用しないため、`ANTHROPIC_API_KEY` を設定するか、`--settings` で渡すファイル内で [`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) を渡すか、クラウドプロバイダーの認証情報を使用してください。
 * `--append-system-prompt`、`--mcp-config`、`--settings` は、その実行で*実際に*必要なものを明示的に渡します。`--settings` で渡したフックは [`--bare` では実行されない](https://code.claude.com/docs/ja/headless#start-faster-with-bare-mode)ため、フックを必要とする実行では `--bare` を使わないでください。
-* `--allowedTools` はツールを事前承認し、[`--permission-mode dontAsk`](https://code.claude.com/docs/ja/permission-modes#allow-only-pre-approved-tools-with-dontask-mode) はそれ以外で確認が必要になるものをすべて拒否します。
+* `--allowedTools` はツールを事前承認し、[`--permission-mode dontAsk`](https://code.claude.com/docs/ja/permission-modes#allow-only-pre-approved-tools-with-dontask-mode) はそれ以外で確認が必要になる呼び出しのほとんどを拒否します。
```

</details>

<details>
<summary>changelog.md</summary>

```diff
diff --git a/docs-ja/pages/changelog.md b/docs-ja/pages/changelog.md
index dfac87d..b53b186 100644
--- a/docs-ja/pages/changelog.md
+++ b/docs-ja/pages/changelog.md
@@ -1,4 +1,82 @@
 # Changelog
 
+## 2.1.340
+
+- Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization
+- Added Google sign-in in `/login` for organizations that use Vertex AI and are managed in Anthropic's Enterprise Admin Console; it's used instead of your own gcloud credentials
+- Added warnings when a plugin that your organization set up can't be installed, and when `claude -p` can't save its transcript
+- Gateway: Added `managed.require_loaded_settings`, which refuses requests from people whose Claude Code hasn't loaded your organization's settings
+- Gateway: Added sign-ins, and each request's IP address and user agent, to the audit events
+- Gateway: Added startup warnings for four settings that Claude Desktop stops accepting on December 17, 2026, such as `chatTabEnabled`
+- Fixed Claude Code crashing in Intel (x64) Linux containers on Macs with Apple silicon
+- Fixed messages sometimes missing from a resumed conversation after Claude Code was killed in the middle of a response
+- Fixed Claude Code hanging when git doesn't respond, such as when you quit, resume a session or use a worktree
+- Fixed pasted text being lost when you paste twice in quick succession, and some garbled non-English characters
+- Fixed a message you type at startup being taken as your answer to the question about Remote Control
+- Fixed computer use not being available after you sign in until you restart Claude Code
+- Fixed Code Mode sometimes closing questions and permission prompts before you could answer, and holding back your messages while a background agent was busy
+- Fixed Code Mode stopping when it took over 20 seconds to read or edit a file; it now waits up to 5 minutes
+- Fixed long waits with nothing on screen after an API error when telemetry is turned off
+- Fixed auto mode refusing many actions that one of your hooks had changed
+- Fixed MCP tools staying unavailable after a slow reply from a remote server, calls hanging after a bad reply, and results with many images being cut short
+- Fixed HTTP hooks at `localhost` being refused on some computers, and SessionStart hooks' output not reaching Claude after you edit an earlier message in the desktop app
+- Fixed artifacts that couldn't be published after `/clear`, a rewind or a fork, couldn't be opened after switching accounts, or were wrongly reported as missing
+- Fixed `pkill` and `kill` commands that Claude runs sometimes crashing the desktop app or ending their own session
+- Fixed Claude being told, in side chats and forks in the desktop app, that running background commands had stopped
```

</details>

<details>
<summary>channels-ja.md</summary>

```diff
diff --git a/docs-ja/pages/channels-ja.md b/docs-ja/pages/channels-ja.md
index 8c7ba33..b43186a 100644
--- a/docs-ja/pages/channels-ja.md
+++ b/docs-ja/pages/channels-ja.md
@@ -294,5 +294,5 @@ iMessage は異なります。自分自身にテキストを送信するとゲ
 `.mcp.json` にあるだけではメッセージをプッシュするのに十分ではありません。サーバーも `--channels` で名前を付ける必要があります。
 
-許可リストは、チャネルが宣言する場合、[パーミッションリレー](https://code.claude.com/docs/ja/channels-reference.md#relay-permission-prompts)もゲートします。チャネルを通じて返信できるすべてのユーザーは、セッションでのツール使用を承認または拒否できるため、その権限を信頼できる許可リスト送信者だけを追加してください。
+許可リストは、チャネルが宣言する場合、[パーミッションリレー](https://code.claude.com/docs/ja/channels-reference.md#relay-permission-prompts)もゲートします。チャネルを通じて返信できるすべてのユーザーは、セッションでのツール使用を承認または拒否できるため、その権限を任せられると信頼できる送信者だけを許可リストに追加してください。
 
 ## Enterprise コントロール
```

</details>

<details>
<summary>claude-directory-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-directory-ja.md b/docs-ja/pages/claude-directory-ja.md
index 88cdaf0..32e5180 100644
--- a/docs-ja/pages/claude-directory-ja.md
+++ b/docs-ja/pages/claude-directory-ja.md
@@ -7,13 +7,9 @@
 > Claude Code が CLAUDE.md、settings.json、hooks、skills、commands、subagents、workflows、rules、auto memory を読み込む場所。プロジェクト内の .claude ディレクトリとホームディレクトリの ~/.claude を探索します。
 
-Claude Code は、プロジェクトディレクトリとホームディレクトリの `~/.claude` から、指示、設定、スキル、サブエージェント、メモリを読み込みます。プロジェクトファイルを共有するには git にコミットします。`~/.claude` 内のファイルは、すべてのプロジェクトに適用される個人設定です。
-
-Windows では、`~/.claude` は `%USERPROFILE%\.claude` に解決されます。[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) を設定した場合、このページのすべての `~/.claude` パスはそのディレクトリの下に存在します。同じことが `.claude.json` にも当てはまります。このファイルは、設定しない場合は `~/.claude.json` に配置されます。
-
-ほとんどのユーザーは `CLAUDE.md` と `settings.json` のみを編集します。リポジトリに他のコーディングエージェント用の `AGENTS.md` が既にある場合、Claude Code は `CLAUDE.md` の代わりに[それを読み込むことができます](https://code.claude.com/docs/ja/memory.md#agents-md)。ディレクトリの残りはオプションです。必要に応じてスキル、ルール、またはサブエージェントを追加してください。
+`.claude` は、指示、設定、スキル、サブエージェントなどの Claude Code の設定を保存するディレクトリです。
 
 ## ディレクトリを探索する
 
-ツリー内のファイルをクリックして、各ファイルの機能、読み込みタイミング、および例を確認してください。
+このファイルツリーは、プロジェクトの `.claude` ディレクトリ、ホームディレクトリにある [`~/.claude` ディレクトリ](#directory-locations)、および `CLAUDE.md` など、それらの隣にある関連ファイルを示しています。ツリー内のファイルをクリックして、各ファイルの機能、読み込みタイミング、および例を確認してください。
 
 Configuration files
@@ -216,4 +212,13 @@ Claude がセッションをまたいで保存するメモである[自動メモ
 `~/.claude` はまた、Claude Code があなたが作業する際に書き込むデータも保持しています。トランスクリプト、プロンプト履歴、ファイルスナップショット、キャッシュ、およびログです。下記の[アプリケーションデータ](#application-data)を参照してください。
 
+## ディレクトリの場所
+
+`.claude` ディレクトリは、配置する場所に応じて、1 つのプロジェクトまたはすべてのプロジェクトに適用されます。
+
+* **プロジェクト内**: `.claude/` は[そのプロジェクト](https://code.claude.com/docs/ja/settings.md#where-settings-live)に適用されます。git を使用している場合は、[ほとんどのファイル](#file-reference)をコミットして共有します。
+* **ホームディレクトリ内**: `~/.claude` は、このマシン上のすべてのプロジェクトに適用されます。Windows では、パスは `%USERPROFILE%\.claude` です。
+
```

</details>

<details>
<summary>claude-platform-on-aws-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-platform-on-aws-ja.md b/docs-ja/pages/claude-platform-on-aws-ja.md
index 2a1147e..c1715f4 100644
--- a/docs-ja/pages/claude-platform-on-aws-ja.md
+++ b/docs-ja/pages/claude-platform-on-aws-ja.md
@@ -74,5 +74,5 @@ export ANTHROPIC_AWS_API_KEY=your-workspace-api-key
 > [!NOTE]
 >
-> `/login` および `/logout` コマンドは Claude.ai サブスクリプションに対して Claude Platform on AWS にサインインしません。認証は AWS 認証情報またはワークスペース API キーを通じて実行されます。
+> `/login` および `/logout` コマンドは、Claude Platform on AWS では claude.ai サブスクリプションへのサインインを行いません。認証は AWS 認証情報またはワークスペース API キーを通じて実行されます。
 
 ### Claude Code を設定する
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-08</summary>

**変更ファイル:**

```
 docs-ja/pages/agent-view-ja.md                   |   8 +-
 docs-ja/pages/auto-mode-classifier-billing-ja.md |  28 +-
 docs-ja/pages/changelog.md                       | 126 ++++
 docs-ja/pages/channels-ja.md                     |   2 +-
 docs-ja/pages/claude-code-on-the-web-ja.md       |   6 +-
 docs-ja/pages/claude-projects-ja.md              |   2 +-
 docs-ja/pages/code-review-customize-ja.md        |   2 +-
 docs-ja/pages/code-review-ja.md                  |   2 +-
 docs-ja/pages/code-review-local-ja.md            |   4 +-
 docs-ja/pages/computer-use-ja.md                 |  12 +-
 docs-ja/pages/cross-session-messaging-ja.md      |   2 +-
 docs-ja/pages/desktop-ja.md                      |   4 +-
 docs-ja/pages/env-vars-ja.md                     |   6 +-
 docs-ja/pages/errors-ja.md                       |  13 +-
 docs-ja/pages/features-overview-ja.md            |   2 +-
 docs-ja/pages/hooks-guide-ja.md                  |  12 +-
 docs-ja/pages/hooks-ja.md                        |   2 +-
 docs-ja/pages/how-claude-code-works-ja.md        |   6 +-
 docs-ja/pages/interactive-mode-ja.md             |   6 +-
 docs-ja/pages/llm-gateway-connect-ja.md          |  14 +-
 docs-ja/pages/llm-gateway-protocol-ja.md         |  11 +-
 docs-ja/pages/llm-gateway-rollout-ja.md          |   8 +-
 docs-ja/pages/mcp-ja.md                          |  32 +-
 docs-ja/pages/model-config-ja.md                 |   8 +-
 docs-ja/pages/monitoring-usage-ja.md             | 924 ++++++++++++-----------
 docs-ja/pages/output-styles-ja.md                |   4 +-
 docs-ja/pages/permission-modes-ja.md             |  10 +-
 docs-ja/pages/remote-control-ja.md               |  11 +-
 docs-ja/pages/routines-ja.md                     |   2 +-
 docs-ja/pages/sandboxing-ja.md                   |   2 +-
 docs-ja/pages/settings-ja.md                     |   2 +-
 docs-ja/pages/settings-reference-ja.md           |   2 +-
 docs-ja/pages/ship-command-ja.md                 |   9 +-
 docs-ja/pages/ship-command-troubleshooting-ja.md |  27 +-
 docs-ja/pages/skills-ja.md                       |   2 +-
 docs-ja/pages/sub-agents-ja.md                   |   2 +-
 docs-ja/pages/terminal-config-ja.md              |   4 +-
 docs-ja/pages/tools-reference-ja.md              |  10 +-
 docs-ja/pages/voice-dictation-ja.md              |  14 +-
 docs-ja/pages/vs-code-ja.md                      |  53 +-
 docs-ja/pages/worktrees-ja.md                    |   2 +-
 41 files changed, 777 insertions(+), 621 deletions(-)
```

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index 6f13407..50a84c4 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -252,6 +252,4 @@ Completed
 `←` は [`/btw` オーバーレイ](https://code.claude.com/docs/ja/interactive-mode#side-questions-with-%2Fbtw) が開いている間もデタッチします。Claude Code v2.1.257 以降が必要です。回答中のサイド質問は、離れている間も実行を続けます。次にアタッチすると、オーバーレイがその質問、またはその回答とともに再び開きます。
 
-Windows では、アタッチしてから約 0.5 秒以内に `←` を押すと、Claude Code は `Ambiguous ←, press again to detach` を表示します。その時間内は、アタッチ前の押下をターミナルが再送することがあるためです。デタッチするには `←` を再度押します。
-
 `Ctrl+Z` もデタッチしますが、開始した場所に戻ります。エージェントビューからアタッチした場合はエージェントビュー、`claude attach` を実行した場合はシェルです。ダイアログがフォーカスを持っていて `←` に応答しない場合は `Ctrl+Z` を使用します。
 
@@ -913,10 +911,8 @@ Claude はこの通知を確認して自動的に返信します。Claude の返
 * 48 時間以上経過した場合（マシンが数日間オフになっていた後など）、セッションは `ended while the background service was off` として停止として表示されます。
 
-  行で `Enter` を押すと、フッターに `Press Enter again to resume this session (it ended while the background service was off), or ctrl+x to remove it.` が表示されます。同じ行で再度 `Enter` を押して、保存された会話を再開します。返信または `claude attach <id>` でそのフッタープロンプトなしで再開します。
+  セッションの保存された会話を再開するには、行で `Enter` を押し、フッターに `resume this session` が表示されたらもう一度 `Enter` を押します。セッションに返信するか、`claude attach <id>` を実行することもできます。
 
 [トランスクリプトクリーンアップ](https://code.claude.com/docs/ja/settings-reference.md#cleanupperioddays)が停止したセッションの保存された会話を削除した場合、Claude Code は行を開くことを拒否します。メッセージは再開するものがないことを示しています。`claude rm <id>` は行を削除し（ただし [Claude Code が拒否する](#what-deleting-a-session-removes)場合を除きます）、`claude respawn <id>` は元のプロンプトを再度実行します。[このセッションの保存された会話はディスク上にもはやありません](https://code.claude.com/docs/ja/errors.md#this-sessions-saved-conversation-is-no-longer-on-disk)を参照してください。
 
-セッションはスリープ中も保持され、スーパーバイザーはウェイク時にそれらに再接続します。
-
 ### セッションを開くと、会話が既に開いていると表示される
 
@@ -933,5 +929,5 @@ Claude Code は拒否された試みで入力した返信を保存し（`!` ま
 
 * `claude attach` は `This session has no saved transcript` を出力します。
-* エージェントビューでは、リストの下に `Press Enter again to restart this session fresh` が表示されます。
+* エージェントビューでは、セッションリストの下に `restart this session fresh` というヒントが表示されます。
 
 同じ行で再度 `Enter` を押して空の会話でセッションを再開するか、シェルから `claude respawn <id>` を実行します。
```

</details>

<details>
<summary>auto-mode-classifier-billing-ja.md</summary>

```diff
diff --git a/docs-ja/pages/auto-mode-classifier-billing-ja.md b/docs-ja/pages/auto-mode-classifier-billing-ja.md
index 6c1ae09..ca12149 100644
--- a/docs-ja/pages/auto-mode-classifier-billing-ja.md
+++ b/docs-ja/pages/auto-mode-classifier-billing-ja.md
@@ -7,5 +7,5 @@
 > Claude Code の通知「このセッションは auto モードの無料分類器リクエストの対象ではありません」を解決する：その意味、表示される理由、対処方法。
 
-[Auto mode](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode) では、分類器がシェルコマンドやネットワークリクエストなどのアクションをチェックしてから実行します。[サーバー側チェックが有効な場合](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)、サーバーはセッション自体のモデルリクエストの一部としてこれらのチェックを実行し、料金は請求されません。この通知は、サーバーのチェックがセッションに到達していないことを意味するため、Claude Code は代わりに独自の分類器リクエストを作成しており、アカウントではこれらのリクエストはトークン使用量にカウントされます：
+[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、シェルコマンドやネットワークリクエストなどのアクションが実行される前に、分類器がそれらをチェックします。[サーバー側のチェックが有効](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)な環境では、サーバーがセッション自体のモデルリクエストの一部としてこれらのチェックを無料で実行します。この通知は、サーバーのチェックがセッションに届いていないため、Claude Code が代わりに独自の分類器リクエストを行っていることを意味します。
 
 ```text theme={null}
@@ -13,7 +13,7 @@ We're changing auto mode to no longer charge for classifier requests in Claude C
 ```
 
-プロンプトで、Claude Code はこのようにチェックする最初のアクションを保留し、回答を待ちます。auto モードは引き続き動作し、その分類器リクエストは以前と同じように課金されます。
+[API がこれらのリクエストの受け付けを停止している](#stop-approval-prompts-behind-a-gateway)場合を除き、これらのリクエストはアカウントのトークン使用量にカウントされます。このプロンプトでは、Claude Code はその方法でチェックすることになる最初のアクションを、ユーザーが応答するまで保留します。auto モードは引き続き動作し、[API がこれらのリクエストの受け付けを停止している](#stop-approval-prompts-behind-a-gateway)場合を除き、その分類器リクエストは以前と同様に課金されます。
 
-最も一般的な原因は Claude Code と API の間の LLM ゲートウェイまたはプロキシであり、Claude Code がそれを識別できる場合、通知はそれに名前を付けます。**Enter** キーを押して続行するか、[セッションを対象にする](#make-the-session-eligible)を参照して、新しいセッションに表示されないようにしてください。
+最も一般的な原因は Claude Code と API の間にある LLM ゲートウェイまたはプロキシであり、Claude Code がそれを特定できる場合は、通知にその名前が表示されます。続行するには **Enter** を押します。ゲートウェイが原因である場合に、新しいセッションでこの通知が表示されないようにするには、[セッションを対象にする](#make-the-session-eligible)を参照してください。
 
 ## ダイアログに応答する
@@ -21,5 +21,5 @@ We're changing auto mode to no longer charge for classifier requests in Claude C
 ダイアログはあなたが答えるまでアクションを保留します：
 
-* **Enter** で続行：保留されたアクションとセッションの残りの部分は Claude Code 独自の分類器リクエストを使用し、以前と同じようにトークン使用量として課金され、そのセッション内ではダイアログが再度表示されません。ダイアログがゲートウェイに名前を付けた場合、それを確認することで、このマシンで 24 時間再表示されなくなります。そうでない場合、ダイアログはセッションがフォールバックするたびに戻ります。
+* **Enter** で続行します。保留中のアクションとセッションの残りの部分では Claude Code 独自の分類器リクエストが使用され、これまでどおりトークン使用量として課金されます。ただし、[API がそれらの受け付けを停止している](#stop-approval-prompts-behind-a-gateway)場合を除きます。そのセッションでは通知は再び表示されません。通知にゲートウェイが示されていた場合、確認するとこのマシンでは 24 時間その通知が再表示されなくなります。示されていなかった場合は、次にセッションがフォールバックしたときに通知が再び表示されます。
 * **Esc** または **Ctrl+C** でキャンセル：保留されたアクションは実行されず、現在のターンが停止し、セッションは自動モードのままになります。何も記憶されないため、次のチェック済みアクションの前にダイアログが再度表示されます。
 
@@ -28,4 +28,12 @@ We're changing auto mode to no longer charge for classifier requests in Claude C
 [非対話モード](https://code.claude.com/docs/ja/headless.md)のように通知が応答を待てない場合、セッションは auto モードで続行されます。`-p` を使用する場合は、stderr で通知のテキストを確認してください。`stream-json` 出力では、代わりに `system` 警告メッセージを確認してください。これは Agent SDK アプリケーションがメッセージストリームから読み取ることができます。ゲートウェイを示す通知を確認した後は、Claude Code はこのマシンで 24 時間、通知のテキストを省略することがあります。
```

</details>

<details>
<summary>changelog.md</summary>

```diff
diff --git a/docs-ja/pages/changelog.md b/docs-ja/pages/changelog.md
index e5aca99..dfac87d 100644
--- a/docs-ja/pages/changelog.md
+++ b/docs-ja/pages/changelog.md
@@ -1,4 +1,130 @@
 # Changelog
 
+## 2.1.339
+
+- Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry
+- Added a prompt in the terminal before a conversation continues on a different account or organization than it started on, with options to exit, change login or continue in a copy
+- Added a "don't ask again" choice to the "This session belongs to another account" dialog, and `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to turn the dialog off (anthropics/claude-code#113656)
+- Added Remote Control, `/background` and `/fork` to Code Mode
+- Added View live output to running commands in Remote Control sessions
+- Added a warning that auto mode's built-in safety check is ending, in sessions that connect to Anthropic directly or through a gateway and don't get the server-side check that replaces it
+- Added a warning about what will change for hooks that edit tool input after auto mode's built-in safety check ends, for sessions that connect to Anthropic directly or through a gateway
+- Mods: Added messages, tools and a `from` option to `$.model.complete` and `$.model.stream`; `from` continues a conversation from its cached prefix
+- Self-hosted runner: Added a startup warning when the host config can't be copied; fix the cause before you next update
+- Fixed worktrees being removed although work had just been saved in them, a workflow was running in them, or the session was launched in them
+- Fixed Edit rewriting every line ending in files that mix CRLF and LF
+- Fixed a partly shown reply disappearing when the connection drops and Claude can't finish it
+- Fixed the first message after a pause, or after resuming a session, occasionally being sent twice and counted twice toward usage
+- Fixed `/btw` after a break making your next message pay for the whole conversation again; it now follows `promptCacheTtl`, not `subagentPromptCacheTtl`
+- Fixed recurring scheduled tasks skipping a run after a resume or restart, and firing extra times on `*/11` and `*/55` minute schedules
+- Fixed conversations not being saved on encrypted Linux home folders when the project path is long
+- Fixed text that you paste, dictate or type in Japanese, Chinese or Korean at a permission prompt being lost: it now goes to your message
+- Fixed Ctrl+C and Ctrl+D doing nothing at permission prompts, in MCP server forms and in `claude setup-token`: pressed twice, they now cancel or exit
+- Fixed more menus, lists and forms ignoring keys and clicks just after they open, and background sessions on Windows doing the same
+- Fixed a multi-line paste being sent line by line when a slow connection interrupts it
+- Fixed Page Up skipping messages in a fullscreen session reopened after a compaction
```

</details>

<details>
<summary>channels-ja.md</summary>

```diff
diff --git a/docs-ja/pages/channels-ja.md b/docs-ja/pages/channels-ja.md
index 0a74f97..8c7ba33 100644
--- a/docs-ja/pages/channels-ja.md
+++ b/docs-ja/pages/channels-ja.md
@@ -285,5 +285,5 @@ Telegram と Discord はペアリングでリストをブートストラップ
 1. Telegram または Discord でボットを見つけ、任意のメッセージを送信します。
 2. ボットはペアリングコードで返信します。
-3. Claude Code セッションで、プロンプトが表示されたときにコードを承認します。
+3. Claude Code セッションで、`/telegram:access pair <code>` または `/discord:access pair <code>` を実行します。
 4. 送信者 ID が許可リストに追加されます。
 
```

</details>

<details>
<summary>claude-code-on-the-web-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-code-on-the-web-ja.md b/docs-ja/pages/claude-code-on-the-web-ja.md
index 8238ad7..b3f5a3b 100644
--- a/docs-ja/pages/claude-code-on-the-web-ja.md
+++ b/docs-ja/pages/claude-code-on-the-web-ja.md
@@ -231,5 +231,5 @@ View: https://claude.ai/code/session_01HJKLMNOPQRSTUVWXYZ?from=cli&m=0
 Teleport がセッションのブランチをフェッチする際、フェッチがターミナルでの入力を待つことはありません。Git や ssh がパスワード、キーのパスフレーズ、または新しい SSH ホストの確認を求める場合、フェッチは失敗し、ローカルのクローンにすでにそのブランチがある場合にのみチェックアウトが機能します。SSH の 2 つのケースについては、キーを `ssh-agent` に読み込み、先に一度手動で `git fetch` を実行してホストを記録してください。
 
-#### `--teleport` is unavailable
+#### `--teleport` を使用できない
 
 Teleport には claude.ai のサブスクリプション認証が必要です。該当するケースを確認してください。
@@ -335,10 +335,8 @@ Claude Code はこれらの差分を raw git blob コンテンツから計算す
 その他のモデルでは、会話が[自動圧縮ウィンドウ](https://code.claude.com/docs/ja/model-config.md#set-the-auto-compact-window)を満たす前に、クラウドセッションが自動的に圧縮されます。どのモデルでもより早く圧縮するには、[環境変数](https://code.claude.com/docs/ja/cloud-environments.md#set-environment-variables)で [`CLAUDE_CODE_AUTO_COMPACT_WINDOW`](https://code.claude.com/docs/ja/env-vars) を使用して、`150000` などのより小さいウィンドウを設定します。
 
-#### サブエージェントとエージェントチームを使用する
+#### サブエージェントを使用する
 
 Claude は Agent ツールで[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)をスポーンして、調査や並列作業を別のコンテキストウィンドウにオフロードし、メインの会話を軽く保つことができます。リポジトリの `.claude/agents/` ディレクトリで定義されたサブエージェントは自動的に読み込まれます。プロジェクトの場合は、[どのスレッドがリポジトリのサブエージェントを読み込むか](https://code.claude.com/docs/ja/claude-projects.md#what-threads-pick-up-from-your-repositories)を確認してください。
 
-[Agent teams](https://code.claude.com/docs/ja/agent-teams.md)はデフォルトでオフですが、[環境変数](https://code.claude.com/docs/ja/cloud-environments.md#set-environment-variables)に `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` を追加することで有効にできます。
-
 ### 会話内のプラグインの提案
 
```

</details>

<details>
<summary>claude-projects-ja.md</summary>

```diff
diff --git a/docs-ja/pages/claude-projects-ja.md b/docs-ja/pages/claude-projects-ja.md
index 6fcfc54..4bbc063 100644
--- a/docs-ja/pages/claude-projects-ja.md
+++ b/docs-ja/pages/claude-projects-ja.md
@@ -551,5 +551,5 @@ Projects をオフにするには、[**Organization settings > Projects**](https
 * **ローカルセッションと agent view**: ターミナル、IDE、またはデスクトップアプリのローカル環境で自分で開始したセッションはプロジェクトの外に留まりますが、[その作業をプロジェクトに取り込む](#start-from-an-existing-cloud-session)ことはできます。[Agent view](https://code.claude.com/docs/ja/agent-view.md) は複数のローカルセッションを並べて追跡するための画面であり、各セッションの開始とタスクの割り当ては引き続き自分で行います。
 * **worktree**: [worktree](https://code.claude.com/docs/ja/worktrees.md) は各ローカルセッションにリポジトリの独自の作業コピーを提供します。クラウドスレッドはそれらを必要としません。各スレッドはリポジトリを独自のクラウドサンドボックスにクローンし、独自のブランチで作業します。
-* **Agent teams**: [agent team](https://code.claude.com/docs/ja/agent-teams.md) は、マシン上またはクラウドセッション内で単一のタスク用にチームメイトセッションを開始し、そのタスクで終了する 1 つのセッションです。
+* **エージェントチーム**: [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)は、単一のタスクのためにチームメイトセッションを開始する 1 つのターミナルセッションです。
 * **Subagents**: [subagent](https://code.claude.com/docs/ja/sub-agents.md) は 1 つのセッション内で実行され、独自のコンテキストウィンドウで副次的なタスクを実行し、そのセッションに概要を返します。プロジェクトのスレッドは Claude が開始し、プロジェクト会話に報告する完全なセッションであり、スレッドは独自の副次的なタスク用に subagents を使用することができます。
 
```

</details>

<details>
<summary>code-review-customize-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-review-customize-ja.md b/docs-ja/pages/code-review-customize-ja.md
index aa76133..ab34aa1 100644
--- a/docs-ja/pages/code-review-customize-ja.md
+++ b/docs-ja/pages/code-review-customize-ja.md
@@ -45,5 +45,5 @@ your-repo/
 > [!NOTE]
 >
-> Code Review サービスとローカルの [`/code-review` コマンド](https://code.claude.com/docs/ja/code-review-local)は別々のツールであり、読み込むファイルが異なります。サービスは `CLAUDE.md` と `REVIEW.md` の両方を読み込みます。自分のマシン上の Claude Code セッション内で実行する `/code-review` コマンドは、`CLAUDE.md` ファイルを読み込みますが、`REVIEW.md` は読み込みません。両方で適用したいガイダンスは `CLAUDE.md` に記述し、`REVIEW.md` はプルリクエストのレビューに固有のルールのために使用してください。
+> Claude Code v2.1.333 以降では、ローカルの [`/code-review` コマンド](https://code.claude.com/docs/ja/code-review-local)もルートの `REVIEW.md` に従います。サブディレクトリのファイルについては、[レビューが読み込み、編集する内容](https://code.claude.com/docs/ja/code-review-local.md#what-the-review-reads-and-edits)を参照してください。
 
 ### サブディレクトリの REVIEW\.md が適用されない場合
```

</details>

<details>
<summary>code-review-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-review-ja.md b/docs-ja/pages/code-review-ja.md
index a566f40..994c6c0 100644
--- a/docs-ja/pages/code-review-ja.md
+++ b/docs-ja/pages/code-review-ja.md
@@ -7,5 +7,5 @@
 > Code Review で GitHub のプルリクエストのバグを検出します。Claude が各変更をレビューし、結果を検証して、インラインでコメントします。Team および Enterprise プラン向けです
 
-Code Review を使用すると、Claude が GitHub リポジトリのプルリクエストをレビューします。複数のエージェントが各変更を周囲のコードとあわせて読み込み、ロジックエラー、セキュリティ脆弱性、壊れたエッジケースなどの問題を探します。検証ステップでは、結果を報告する前にコードと照らし合わせて確認します。
+[Code Review](https://claude.com/product/code-review) を使用すると、Claude が GitHub リポジトリのプルリクエストをレビューします。複数のエージェントが各変更を周囲のコードとあわせて読み込み、ロジックエラー、セキュリティ脆弱性、壊れたエッジケースなどの問題を探します。検証ステップでは、結果を報告する前にコードと照らし合わせて確認します。
 
 結果は該当する行へのインラインコメントとして届き、[重大度](https://code.claude.com/docs/ja/code-review-pull-requests.md#severity-levels)でランク付けされ、プルリクエストには概要とチェック実行が追加されます。レビュー自体がプルリクエストを承認またはブロックすることはありません。[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) のポリシーファイルでレビュー結果を使用しているリポジトリでは、その結果が承認の判定に反映されます。
```

</details>

<details>
<summary>code-review-local-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-review-local-ja.md b/docs-ja/pages/code-review-local-ja.md
index 1e9095f..c5b65d1 100644
--- a/docs-ja/pages/code-review-local-ja.md
+++ b/docs-ja/pages/code-review-local-ja.md
@@ -65,5 +65,7 @@
 * **編集**: `--fix` を指定しない場合、レビューの指示は Claude にレポートのみを求めます。`--fix` を指定すると、指摘事項を作業ツリーに適用することも求めます。いずれの場合も、すべての編集は権限モードに従います。
 * **巻き戻し**: バックグラウンドのレビューは、`--fix` による編集をセッションの[チェックポイント](https://code.claude.com/docs/ja/checkpointing.md#subagent-edits-not-restored)の外で適用します。その後に `/rewind` を実行しても、Claude がすでに会話内で編集していたファイルしか復元されません。レビューによる他のファイルへの編集は残るため、git を使用して元に戻してください。レビューが[フォアグラウンドで実行される](#run-in-the-foreground)場合は、ユーザー自身のターン中に作業ツリーを編集するため、`/rewind` で通常どおりその編集を復元できます。
-* **指示**: レビューは、非対話の `-p` 実行を含め、`CLAUDE.md` に従います。`REVIEW.md` は読み取りません。このファイルは、GitHub プルリクエストに対するマネージドの [Code Review サービス](https://code.claude.com/docs/ja/code-review-customize.md#use-review-md-for-review-only-rules)を設定するものです。
+* **`CLAUDE.md`**: レビューは、非対話の `-p` 実行を含め、`CLAUDE.md` に従います。
+* **ルートの `REVIEW.md`**: レビューは、`origin` リモートのデフォルトブランチにあるルートの [`REVIEW.md`](https://code.claude.com/docs/ja/code-review-customize#use-review-md-for-review-only-rules) に、最後にフェッチした時点の内容で従います。Claude Code v2.1.333 以降が必要です。
+* **サブディレクトリの `REVIEW.md` ファイル**: コミット範囲を渡した場合、または[対象](#choose-what-to-review)を省略した場合、レビューは、コミット済みの変更がある[ほとんどのサブディレクトリ](https://code.claude.com/docs/ja/code-review-customize.md#when-a-subdirectory-review-md-doesnt-apply)について、デフォルトブランチの `REVIEW.md` ファイルにも従います。Claude Code v2.1.334 以降が必要です。
 
 ## 指摘事項の報告方法
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-07</summary>

**変更ファイル:**

```
 docs-ja/pages/code-mode-ja.md                      |  1 +
 docs-ja/pages/env-vars-ja.md                       |  5 ++--
 docs-ja/pages/errors-ja.md                         | 15 ++++++------
 docs-ja/pages/github-enterprise-server-ja.md       |  2 +-
 docs-ja/pages/mcp-ja.md                            | 28 ++++++++++++++++++++++
 docs-ja/pages/permission-modes-ja.md               |  4 ++++
 .../pages/self-hosted-environments-reference-ja.md |  2 +-
 docs-ja/pages/sessions-ja.md                       |  5 ++++
 docs-ja/pages/ship-command-troubleshooting-ja.md   |  3 ++-
 docs-ja/pages/sub-agents-ja.md                     |  2 +-
 10 files changed, 53 insertions(+), 14 deletions(-)
```

<details>
<summary>code-mode-ja.md</summary>

```diff
diff --git a/docs-ja/pages/code-mode-ja.md b/docs-ja/pages/code-mode-ja.md
index e9ec47b..6cb0d53 100644
--- a/docs-ja/pages/code-mode-ja.md
+++ b/docs-ja/pages/code-mode-ja.md
@@ -43,4 +43,5 @@ Code Mode をオンにする前に、次の制限を受け入れられるか確
 * **auto モード**: auto モードの分類器は、[各ツール呼び出しではなくコードをレビューします](#permission-checks)
 * **長時間実行されるコード**: [コードをバックグラウンドで実行できる](#long-running-code)場合を除き、完了するまで待つ必要があり、コードは 10 分後に停止します
+* **コネクタ**: [ファイル転送](https://code.claude.com/docs/ja/mcp.md#send-files-to-a-connector)を使用してファイルを送信することはできません
 * **フック**: デフォルトでは、`PreToolUse` フックが完了しない場合は[ツール呼び出しが拒否される](#tool-call-refused-by-a-hook)こと、フックがそれ以外の形で失敗した場合は[呼び出しが実行される可能性がある](#tool-call-ran-after-a-hook-failed)ことを想定してください
 * **利用できない機能**: [Remote Control](https://code.claude.com/docs/ja/remote-control.md)、[Claude in Chrome](https://code.claude.com/docs/ja/chrome.md)、[computer use](https://code.claude.com/docs/ja/computer-use.md) は使用できません
```

</details>

<details>
<summary>env-vars-ja.md</summary>

```diff
diff --git a/docs-ja/pages/env-vars-ja.md b/docs-ja/pages/env-vars-ja.md
index 9d8e922..57007e2 100644
--- a/docs-ja/pages/env-vars-ja.md
+++ b/docs-ja/pages/env-vars-ja.md
@@ -224,5 +224,5 @@ Claude Code はスタートアップ時にシェル環境変数を読み込む
 | `CLAUDE_CODE_BS_AS_CTRL_BACKSPACE` | `0` に設定すると Claude Code は `0x08` バイト（`^H` とも表記）を通常の Backspace として読み取り、`1` に設定すると Ctrl+Backspace として読み取ります。どちらの値もプラットフォームのデフォルトを置き換えます。デフォルトでは、Claude Code は Windows ではこれを Ctrl+Backspace として読み取り（`TERM_PROGRAM` が `mintty` の場合や `TERM` が `cygwin` の場合を除く）、macOS と Linux では通常の Backspace として読み取ります。[Backspace で単語全体が削除される](https://code.claude.com/docs/ja/terminal-config.md#fix-backspace-deleting-a-whole-word-on-windows) Windows ターミナルでは `0` を設定します |
 | `CLAUDE_CODE_CERT_STORE` | TLS 接続用の CA 証明書ソースのカンマ区切りリスト。`bundled` は Claude Code に同梱されている Mozilla の CA セットです。`system` はオペレーティングシステムの信頼ストアで、`tls.getCACertificates` を備えたランタイム（ネイティブバイナリ、または npm インストールの場合は Node 22.15 以降）でのみ読み取られます。[CA 証明書ストア](https://code.claude.com/docs/ja/network-config.md#ca-certificate-store)を参照してください。デフォルトは `bundled,system` です |
-| `CLAUDE_CODE_CHILD_SESSION` | Claude Code が Bash、PowerShell、Monitor ツール、[フック](https://code.claude.com/docs/ja/hooks.md)コマンド、[ステータスライン](https://code.claude.com/docs/ja/statusline.md)コマンドを介して起動するサブプロセスで `1` に設定されます。stdio [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)のサブプロセスには設定されません。これらは長時間存在し、起動元のセッションよりも長く存続するためです。`CLAUDECODE` とは異なり、これは Claude Code 自体がサブプロセスを起動するときにのみ設定され、IDE 拡張機能では設定されないため、ネストされたセッションと、IDE の統合ターミナルで起動されたトップレベルの `claude` を確実に区別できます。この方法で起動されたネストされた対話型の `claude` TUI は、`--resume`、`--continue`、上矢印キーの履歴、`claude agents` リストから自動的に除外されます。非対話の `claude -p` セッションは引き続き保存されます。この除外を上書きするには、`CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1` を設定します。Claude Code v2.1.172 以降が必要です |
+| `CLAUDE_CODE_CHILD_SESSION` | Claude Code が Bash、PowerShell、Monitor ツール、[フック](https://code.claude.com/docs/ja/hooks.md)コマンド、[ステータスライン](https://code.claude.com/docs/ja/statusline.md)コマンドを介して起動するサブプロセスで `1` に設定されます。stdio [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)のサブプロセスには設定されません。Claude Code v2.1.172 以降が必要です |
 | `CLAUDE_CODE_CLIENT_CERT` | mTLS 認証用のクライアント証明書ファイルへのパス |
 | `CLAUDE_CODE_CLIENT_KEY` | mTLS 認証用のクライアント秘密鍵ファイルへのパス |
@@ -317,5 +317,5 @@ Claude Code はスタートアップ時にシェル環境変数を読み込む
 | `CLAUDE_CODE_EXTRA_BODY` | モデルリクエストボディの最上位にマージする JSON オブジェクト。ただし、`/model` のチェックなど、会話外の一部のリクエストは除きます。Claude Code が直接公開していないプロバイダー固有のパラメーターを渡すのに便利です。シェルでエクスポートした値は、`claude agents` または `--bg` でディスパッチする[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)にも適用されます。v2.1.206 より前は、バックグラウンドセッションはシェルでエクスポートした値を無視し、バックグラウンドのスーパーバイザープロセスが継承したコピーを使用していました |
 | `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS` | [ファイル読み取り](https://code.claude.com/docs/ja/tools-reference.md#large-files)のデフォルトのトークン制限（25,000 トークン）を上書きします。大きなファイルを全体的に読み取る必要がある場合に便利です。Claude が `allow_large` パラメーターを使って行う読み取りは、コンテキストウィンドウに余裕がある場合はこの制限を超えることができます |
-| `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE` | `1` に設定すると、この `claude` が別の Claude Code セッション内から起動された場合でも、トランスクリプトの永続化、プロンプト履歴、`claude agents` への登録を強制します。`screen` セッションや、Claude Code の Bash ツールが最初に起動したバックグラウンドランチャーなどから継承された `CLAUDE_CODE_CHILD_SESSION` 値によって、本来のトップレベルセッションがネストされたセッションと誤分類される場合に使用します。v2.1.178 以降、Claude Code は tmux のケースを自動的に検出して継承されたマーカーを無視するため、tmux ではこの変数は不要になりました。v2.1.169 以前でも有効です。この変数が上書きするネストされたセッションの検出が削除されていた v2.1.170 および v2.1.171 では効果がありません |
+| `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE` | `1` に設定すると、[別の Claude Code セッション内](https://code.claude.com/docs/ja/sessions.md#where-the-session-picker-looks)で対話セッションを開始した場合でも、そのセッションとプロンプト履歴を通常どおり保存します |
 | `CLAUDE_CODE_FORCE_STRIKETHROUGH` | `TERM_PROGRAM` が転送されていない SSH 経由など、ターミナルが取り消し線をサポートしているのに自動検出されない場合に、`1` に設定すると Claude の応答内の `~~text~~` を強制的に取り消し線で表示します。これがない場合、検出されないターミナルではテキストが取り消し線で表示されず、`~~` マーカーがそのまま表示されます |
 | `CLAUDE_CODE_FORCE_SYNC_OUTPUT` | ターミナルがサポートしているものの自動検出されない場合に、`1` に設定すると DEC プライベートモード 2026 の [同期出力](https://gist.github.com/christianparpart/d8a62cc1ab659194337d73e399004036) を強制的に有効にします。BSU/ESU を実装しているものの機能プローブに応答しない Emacs `eat` などのエミュレーターに便利です。tmux の下では効果がありません。[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md) に切り替える `CLAUDE_CODE_NO_FLICKER` とは異なり、これはレンダラーを変更しません |
@@ -613,4 +613,5 @@ Claude Code の一部の機能は、Anthropic から取得する機能フラグ
 * claude.ai アカウントで有効にした[スキル](https://code.claude.com/docs/ja/skills.md#where-synced-skills-load)と[プラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)をターミナルセッションに自動的に同期する
 * [You should know mod](https://code.claude.com/docs/ja/interactive-mode.md#you-should-know-suggestions) をオンにする
+* ローカルセッションで[ファイル転送](https://code.claude.com/docs/ja/mcp.md#send-files-to-a-connector)を使用してコネクタにファイルを送信する
 * [アドバイザーツール](https://code.claude.com/docs/ja/advisor.md#requirements)を使用する。ただし、Claude Platform on AWS または [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/feature-availability.md#availability-by-model-provider) で Claude Code v2.1.300 以降を使用する場合を除きます
 * 対話型ターミナルセッションの外で、またはサブエージェントから [MCP タスク](https://code.claude.com/docs/ja/mcp.md#requirements-for-mcp-tasks)を使用する
```

</details>

<details>
<summary>errors-ja.md</summary>

```diff
diff --git a/docs-ja/pages/errors-ja.md b/docs-ja/pages/errors-ja.md
index 9ed8ca6..7dd9dd5 100644
--- a/docs-ja/pages/errors-ja.md
+++ b/docs-ja/pages/errors-ja.md
@@ -422,4 +422,6 @@
 | `Error: No such tool available: <tool name>` | [ツールエラー](#no-such-tool-available) |
 | `MCP server "<name>" connection closed before the tool call was answered` | [ツールエラー](#connection-closed-before-the-tool-call-was-answered) |
+| `No file was sent: the first time that Claude Code sends a file to a connector` | [コネクタに送信されるファイルを承認する](https://code.claude.com/docs/ja/mcp.md#approve-files-sent-to-a-connector) |
+| `No file was sent: an organization policy doesn't allow sending files to claude.ai connectors` / `Your organization's settings don't allow sending files to connectors` | [コネクタにファイルを送信する](https://code.claude.com/docs/ja/mcp.md#send-files-to-a-connector) |
 | `MCP server "<name>" is disabled — re-enable it via /mcp to use its tools` | [ツールエラー](#mcp-server-is-disabled) |
 | `Computer use is disabled by your organization's policy` / `Couldn't verify your organization's policy for computer use` / `Computer use is off because Claude Code couldn’t read your organization’s app list` | メッセージに修正方法が示されている場合は、それに従ってください。Team および Enterprise の要件については、[Computer use](https://code.claude.com/docs/ja/computer-use.md) を参照してください。 |
@@ -6159,5 +6161,5 @@ Transcript saving is off — CLAUDE_CODE_SKIP_PROMPT_HISTORY is set · --resume
 ### CLAUDE\_CODE\_CHILD\_SESSION マーカーを継承しているため、トランスクリプト保存がオフになっています
 
-Claude Code は、生成するサブプロセスで [`CLAUDE_CODE_CHILD_SESSION`](https://code.claude.com/docs/ja/env-vars) を設定し、それを継承するインタラクティブセッションをネストされたものとして扱います：Claude Code はそのトランスクリプトを保存しないため、Claude 自体が開始するセッションは `--resume` リストを埋めません。この通知は、現在のセッションがマーカーを継承したことを意味します：
+[`claude -p --no-session-persistence`](https://code.claude.com/docs/ja/cli-reference#cli-flags) の実行など、保存がオフになっている別のセッション内でインタラクティブセッションを開始すると、新しいセッションにこの通知が表示されることがあります：
 
 ```text theme={null}
@@ -6165,13 +6167,10 @@ Transcript saving is off — inherited CLAUDE_CODE_CHILD_SESSION marker · resta
 ```
 
-この通知は、別の Claude Code セッション内から `claude` を実行した場合に予想されます。マーカーが長寿命の仲介者（例えば、Claude Code セッションが元々開始したターミナル、`screen` セッション、またはランチャー）を通じてリークした場合、誤分類を示します。
-
-tmux 内では、Claude Code は tmux サーバーのグローバル環境を通じて到達したマーカーを検出し、保存を続けるため、このケースではこの通知は表示されません。
-
 **対応方法：**
 
-* このセッションを別の Claude Code セッション内から意図的に開始した場合、アクションは不要です
-* これがトップレベルセッションの場合、終了して [`CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1`](https://code.claude.com/docs/ja/env-vars) を設定して再起動します。保存は再起動から適用されるため、その前に送信されたメッセージは保存されません。
-* 同じターミナルまたはランチャーからの将来の起動を修正するには、その環境から `CLAUDE_CODE_CHILD_SESSION` を削除します
```

</details>

<details>
<summary>github-enterprise-server-ja.md</summary>

```diff
diff --git a/docs-ja/pages/github-enterprise-server-ja.md b/docs-ja/pages/github-enterprise-server-ja.md
index 4363161..a9a589f 100644
--- a/docs-ja/pages/github-enterprise-server-ja.md
+++ b/docs-ja/pages/github-enterprise-server-ja.md
@@ -70,5 +70,5 @@ GHES インスタンスの GitHub App ページから、Claude がアクセス
 | Repository hooks | 読み取りと書き込み | [**組織設定 > プラグイン & スキル**](https://claude.ai/admin-settings/skills?tab=marketplaces)（新しいレイアウトでは **マーケットプレイス** ページ）でマーケットプレイスの **自動同期** がオンになっている場合、プラグインマーケットプレイスリポジトリに webhook を作成する |
 | Merge queues | 読み取り | マージキュー内のコミットの読み取りと `merge_group` イベントの受信 |
-| Metadata | 読み取り | すべてのアプリに GitHub が必須 |
+| Metadata | 読み取り | GitHub がすべてのアプリに必須としている権限 |
 | Organization members | 読み取り | github.com の Claude GitHub App と一致させるため。インストールをリンクするときに接続ユーザーの組織ロールを確認するために使用します |
 
```

</details>

<details>
<summary>mcp-ja.md</summary>

```diff
diff --git a/docs-ja/pages/mcp-ja.md b/docs-ja/pages/mcp-ja.md
index c8311a7..00456a0 100644
--- a/docs-ja/pages/mcp-ja.md
+++ b/docs-ja/pages/mcp-ja.md
@@ -1610,4 +1610,32 @@ claude.ai コネクタをどの設定が制御するかは、セッションの
 デスクトップアプリと claude.ai チャットは同じ `blocked` 設定を適用するため、Claude はそこでも tool を使用できず、デスクトップアプリのセッションから tool を保留しながらチャットで利用可能に保つことはできません。デスクトップアプリは tool がすべてブロックされている connector をスキップします。
 
+### コネクタにファイルを送信する
+
+ファイル転送をサポートするコネクタにコンピューターからファイルを送信するには、ファイルを指定して Claude に依頼します。
+
+```text wrap theme={null}
+今日起票したチケットに ./reports/q3-summary.pdf を添付して
+```
+
+[権限プロンプト](#approve-files-sent-to-a-connector)が表示された場合は承認します。
+
+#### ファイル転送の要件
+
+ファイル転送はベータ版であり、次の要件があります。
+
+* **セッション**: ターミナルまたは [VS Code](https://code.claude.com/docs/ja/vs-code.md) で開始する対話型のローカルセッション
+* **バージョン**: Claude Code v2.1.333 以降
+* **設定**: [フィーチャーフラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)がオン、[Code Mode](https://code.claude.com/docs/ja/code-mode.md) がオフで、カスタムの `ANTHROPIC_BASE_URL` 値がないこと
+* **コネクタ**: claude.ai で [Anthropic Directory](https://claude.ai/directory) から追加したもの。Google Drive、Gmail、Microsoft 365 は、代わりに独自のファイルツールを使用します。
+* **ファイルサイズ**: 最大 499 MiB
+
+Team および Enterprise プランでは、[**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) の **File uploads to connectors** 設定をオンにするよう[オーナー](https://code.claude.com/docs/ja/server-managed-settings.md#access-control)にも依頼してください。オーナーがこの設定をオンにできない場合は、[ファイル転送を使用できない組織](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them#h_b21b85d4ad)を参照してください。オーナーは、この設定で Google Drive、Gmail、Microsoft 365 へのアップロードをブロックすることはできません。
+
+#### コネクタに送信するファイルを承認する
```

</details>

<details>
<summary>permission-modes-ja.md</summary>

```diff
diff --git a/docs-ja/pages/permission-modes-ja.md b/docs-ja/pages/permission-modes-ja.md
index a86d863..22dcb67 100644
--- a/docs-ja/pages/permission-modes-ja.md
+++ b/docs-ja/pages/permission-modes-ja.md
@@ -37,4 +37,5 @@ Claude Code は、`bypassPermissions` を含むどのモードでも、次の操
 * 組織が [`ask` に設定した](https://code.claude.com/docs/ja/mcp#organization-controls-on-connector-tools)コネクタツール（その設定が Claude Code に適用されるセッションの場合）
 * ユーザーの操作を必要とするツール: 組み込みの `AskUserQuestion` ツールと、[`requiresUserInteraction`](https://code.claude.com/docs/ja/mcp#require-approval-for-a-specific-tool) が指定された MCP ツール
+* Google Drive、Gmail、Microsoft 365 以外の各対応コネクタへの、コンピューターからの最初の[ファイル転送](https://code.claude.com/docs/ja/mcp.md#approve-files-sent-to-a-connector)
 * 認識された `rm` および `rmdir` による[重要パスの削除](#critical-paths)（どの許可ルールや `PreToolUse` フックの `"allow"` でも承認されません）、および [`Dangerous rm operation not ruled out`](#dangerous-rm-operation-not-ruled-out) としてフラグが付けられた Bash コマンド
 * [セッション間メッセージングの安全策](#skip-all-checks-with-bypasspermissions-mode)
@@ -600,4 +601,5 @@ auto モードがセッションのアクションを承認できない場合、
 >    * [シンボリックリンクのチェック](https://code.claude.com/docs/ja/permissions.md#symlinks)によって保護されたパスに解決される書き込みは、Claude が要求したパス自体が保護されていない場合に確認を求めます
 >    * [ネットワークパス](https://code.claude.com/docs/ja/permissions.md#network-paths)からの読み取りは、許可ルールに一致する場合でも確認を求めます
+>    * コンピューターから Google Drive、Gmail、Microsoft 365 以外の各コネクタへの最初の[ファイル転送](https://code.claude.com/docs/ja/mcp.md#approve-files-sent-to-a-connector)では、許可ルールに一致する場合でも権限プロンプトが表示されます
 > 2. 読み取り専用のアクションと、作業ディレクトリ内のファイル編集は自動承認されます。ただし、[保護されたパス](#protected-paths)への書き込みと、[初回読み取りプロンプト](#first-read-outside-the-working-directories)が表示される読み取りは除きます。
 >    * [サーバー側の分類器レビュー](#server-side-classifier-review)があるセッションでは、ファイル編集、読み取り専用のシェルコマンド、[サンドボックス化された](https://code.claude.com/docs/ja/sandboxing.md#sandbox-modes)シェルコマンドはそのレビューを待ち、レビューで警告された場合はブロックされます
@@ -608,4 +610,5 @@ auto モードがセッションのアクションを承認できない場合、
 >    * [Code Mode](https://code.claude.com/docs/ja/code-mode.md#permission-checks) がオンの場合、Claude が書いたコードは実行前に一度分類器に回され、その中のツール呼び出しは回されません。`deny` ルールで呼び出しをブロックしたり、`ask` ルールで確認を必須にしたりすることは引き続き可能ですが、Claude は[ルールが一致しない形式](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits)で Bash コマンドを実行できます
 >    * Code Mode 以外では、Claude が [`SendMessage`](https://code.claude.com/docs/ja/tools-reference) で別のエージェントに送信するメッセージを、Claude Code が配信する前に分類器がレビューします。許可ルールが `SendMessage` に一致する場合、または `PreToolUse` フックが `"allow"` を返す場合、メッセージはこのレビューをスキップできます。このレビューは、[分類器がコマンドをレビューしている間の plan モード](#analyze-before-you-edit-with-plan-mode)でも実行されます。Claude Code v2.1.222 以降が必要です。
+>    * 分類器が Google Drive、Gmail、Microsoft 365 以外のコネクタへの最初のファイル転送を許可した場合でも、権限プロンプトが表示されます
 > 4. 分類器がブロックした場合、Claude はその理由を受け取ります。ほとんどのセッションでは、理由は `[Destructive or Unwanted Actions]` のように、分類器が一致した[ポリシー](https://code.claude.com/docs/ja/auto-mode-config.md#fix-a-policy-denial)またはルールの名前です。[拒否のレビュー](https://code.claude.com/docs/ja/auto-mode-config.md#review-denials)を参照してください
 >
@@ -674,4 +677,5 @@ Claude は、Manual モードで承認が不要なアクション（作業ディ
 * 認識された `rm` および `rmdir` による[重要なパス](#critical-paths)の削除（`rm -rf /` や `rm -rf ~` など）
 * [ネットワークパス](https://code.claude.com/docs/ja/permissions.md#network-paths)からの読み取り
+* Google Drive、Gmail、Microsoft 365 以外の対応する各コネクタへの、コンピューターからの最初の[ファイル転送](https://code.claude.com/docs/ja/mcp.md#approve-files-sent-to-a-connector)
 
 [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)は `defaultMode: "dontAsk"` を無視します。詳細については、[bypassPermissions](#skip-all-checks-with-bypasspermissions-mode) を参照してください。
```

</details>

<details>
<summary>self-hosted-environments-reference-ja.md</summary>

```diff
diff --git a/docs-ja/pages/self-hosted-environments-reference-ja.md b/docs-ja/pages/self-hosted-environments-reference-ja.md
index 719cd60..0f13ff8 100644
--- a/docs-ja/pages/self-hosted-environments-reference-ja.md
+++ b/docs-ja/pages/self-hosted-environments-reference-ja.md
@@ -124,5 +124,5 @@ SCM コネクタは利用できないため、このセクションのフラグ
 | :- | :- | :- |
 | `SELF_HOSTED_RUNNER_BG_RESULT_GRACE_MS` | `30000` | バックグラウンドタスクが終了した後、その結果を読み取る後続ターンが開始されていない間、ランナーがセッションをビジーと見なす時間。[`--drain-wait-sec` および `--release-idle-session-min` 行](#runner-cli-flags) はドレインおよびアイドルリリース時にホールドが適用される場所を説明し、[ランナーライフサイクル](https://code.claude.com/docs/ja/self-hosted-environments#runner-lifecycle) は `--retire-at` リタイアメント時に適用される場所を説明しています。`0` または使用不可能な値はデフォルトにフォールバックするため、ホールドをオフにすることはできません。Claude Code v2.1.228 以降が必要です。 |
-| `SELF_HOSTED_RUNNER_HOST_CONFIG_DIR` | `~/.claude` | ランナーのスタートアップスナップショットにキャプチャされ、各セッションの `CLAUDE_CONFIG_DIR` にシードされるディレクトリ。ディスク上の変更はランナーの再起動後に適用されます。変数を設定すると、ランナーが [MCP シーディング](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#mcp-servers) 用に `.claude.json` を読み取る場所も移動します。設定すると、独自のデフォルトを含めて、その検索を再配置します。空のディレクトリを指してシーディングを完全に無効にします。 |
+| `SELF_HOSTED_RUNNER_HOST_CONFIG_DIR` | `~/.claude` | ランナーのスタートアップスナップショットにキャプチャされ、各セッションの `CLAUDE_CONFIG_DIR` にシードされるディレクトリ。ディスク上の変更はランナーの再起動後に適用されます。変数を設定すると、ランナーが [MCP シーディング](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#mcp-servers) 用に `.claude.json` を読み取る場所も移動します。そのため、デフォルトと同じ値に設定した場合でも、参照先が変わります。シーディングを完全に無効にするには、空のディレクトリを指定します。 |
 | `SELF_HOSTED_RUNNER_MAX_LIFETIME_GRACE_MS` | `900000` | セッションが `--kill-session-after-min` 制限に達した後、実行中のターンが終了するか、リリースが完了するのを待つ時間。その後、ランナーはセッションを終了します。 |
 | `SELF_HOSTED_RUNNER_POST_TURN_SETTLE_MS` | `7000` | ターンが終了した後、セッションのプロセスがターンの終了を Anthropic に報告している間、ランナーが `--drain-wait-sec` ドレイン用にセッションをビジーとしてカウントする時間の上限。`0` または使用不可能な値はデフォルトにフォールバックするため、ホールドをオフにすることはできません。Claude Code v2.1.275 以降が必要です。 |
```

</details>

<details>
<summary>sessions-ja.md</summary>

```diff
diff --git a/docs-ja/pages/sessions-ja.md b/docs-ja/pages/sessions-ja.md
index 055388f..9402456 100644
--- a/docs-ja/pages/sessions-ja.md
+++ b/docs-ja/pages/sessions-ja.md
@@ -128,4 +128,9 @@ Claude Code はセッションをプロジェクトディレクトリごとに
 `Ctrl+W` を使用してリポジトリのすべての worktree に拡張するか、`Ctrl+A` を使用してこのマシン上のすべてのプロジェクトに拡張します。
 
+Claude が開いたターミナルウィンドウ内など、別のセッションの中で対話型セッションを開始した場合、そのセッションは自分で開いたターミナルのピッカーには表示されません。そこでは `claude --continue` もそのセッションをスキップします。
+
+* **セッションを再開するには**：[トランスクリプトファイル](#where-transcripts-are-stored)名にある ID を使用して `claude --resume <session-id>` を実行します。セッションが [保存されていなかった](https://code.claude.com/docs/ja/errors.md#transcript-saving-is-off-child-session-marker)場合は、再開できません。
+* **次のセッションをピッカーに表示するには**：セッションの開始時に [`CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1`](https://code.claude.com/docs/ja/env-vars) を設定します。Claude が開始した tmux サーバー内のセッションは、すでにピッカーに表示されます。
+
 #### `/loop`、`-p`、Agent SDK、およびバックグラウンドセッション
 
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-06</summary>

**変更ファイル:**

```
 docs-ja/pages/agent-view-ja.md                     |   3 +-
 docs-ja/pages/approvals-policy-ja.md               |   6 +-
 docs-ja/pages/auto-mode-config-ja.md               |   2 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |   2 +-
 docs-ja/pages/desktop-linux-ja.md                  |  64 ++++----
 docs-ja/pages/desktop-quickstart-ja.md             |  42 ++---
 docs-ja/pages/env-vars-ja.md                       |   2 +
 docs-ja/pages/errors-ja.md                         |  10 +-
 docs-ja/pages/github-enterprise-server-ja.md       |   5 +-
 docs-ja/pages/how-claude-code-works-ja.md          | 144 ++++++++--------
 docs-ja/pages/mobile-ja.md                         |  56 +++----
 docs-ja/pages/network-config-ja.md                 | 125 +++++++-------
 docs-ja/pages/overview-ja.md                       |  32 ++--
 docs-ja/pages/permission-modes-ja.md               |   2 +-
 docs-ja/pages/sandboxing-ja.md                     |   4 +-
 .../self-hosted-environments-configuration-ja.md   |   1 +
 .../pages/self-hosted-environments-reference-ja.md |   4 +-
 docs-ja/pages/sessions-ja.md                       |   4 +-
 docs-ja/pages/settings-reference-ja.md             |   2 +-
 docs-ja/pages/setup-ja.md                          | 182 ++++++++++-----------
 docs-ja/pages/sub-agents-ja.md                     |   2 +-
 21 files changed, 354 insertions(+), 340 deletions(-)
```

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index b2b39ef..6f13407 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -272,5 +272,5 @@ Windows では、アタッチしてから約 0.5 秒以内に `←` を押すと
 `←` を押したときにツールが実行中の場合、Claude Code はその完了を最大約 10 秒待ってからセッションを移動し、Claude は移動先で応答を続けます。すぐにセッションを移動するには、`←` を再度押します。[フォアグラウンドのサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background) が実行中の間、または権限プロンプトが回答を必要としている間は、Claude Code はさらに長く待機します。
 
-プロンプトを空にした直後、またはプロンプト履歴を移動した直後に `←` を押した場合は、確認のためにもう一度押します。`Backgrounding cancelled` が表示された場合は、メッセージの指示に従ってから、`←` を再度押します。
+`Backgrounding cancelled` が表示された場合は、メッセージの指示に従ってから、`←` を再度押します。
 
 セッションが移動すると、一部の作業は停止します：
@@ -1040,4 +1040,5 @@ Agent view はリサーチプレビュー中に急速に進化しました。古
 | バージョン | 変更 |
 | - | - |
+| v2.1.337 | プロンプトを空にした直後やプロンプト履歴を移動した直後でも、`←` を 1 回押すだけで agent view を開けます。このリリースより前は、確認のためにもう一度押す必要がありました。 |
 | v2.1.331 | [`/ship` または `/steward` のウォッチ](https://code.claude.com/docs/ja/ship-command-troubleshooting#a-session-setting-blocks-a-watch)は、バックグラウンドセッションでは開始されません。このリリースより前は、バックグラウンドセッションでも開始できました。 |
 | v2.1.331 | `/ship` または `/steward` のウォッチが有効な間は、[`/background`](#send-the-session-to-the-background) でセッションがバックグラウンドに移動しません。このリリースより前は、セッションが移動し、ウォッチは終了していました。 |
```

</details>

<details>
<summary>approvals-policy-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-policy-ja.md b/docs-ja/pages/approvals-policy-ja.md
index eb7b25c..211d01d 100644
--- a/docs-ja/pages/approvals-policy-ja.md
+++ b/docs-ja/pages/approvals-policy-ja.md
@@ -217,5 +217,5 @@ Code Review の自動レビューを維持するには、レビュー対象に
 
 ```yaml theme={null}
-# in .claude/approvals.yml, on a rule
+# .claude/approvals.yml 内、ルールに記述
     reuse:
       seats: "claude/diff <= same_intent AND claude/code_review = pass"
@@ -229,5 +229,5 @@ Code Review の自動レビューを維持するには、レビュー対象に
 | `<classifier>: <condition>` | その分類器の以前の回答 |
 | `reuse: <condition>` | 両方: シートと、ルールが読み取る分類器 |
-| `false` | 何も保持しない。上書き内の `unset` はルールの値を削除する |
+| `false` | プッシュがルールのファイルのいずれかを変更した時点で、何も保持しない。上書き内の `unset` はルールの値を削除する |
 
 `reuse` に頼る前に、次のケースを確認してください。
@@ -248,5 +248,5 @@ Code Review の自動レビューを維持するには、レビュー対象に
 
 ```yaml theme={null}
-# in .claude/approvals.yml, on a rule with no if, beside verdict
+# .claude/approvals.yml 内、if のないルールに verdict と並べて記述
     findings:
       resolution:
```

</details>

<details>
<summary>auto-mode-config-ja.md</summary>

```diff
diff --git a/docs-ja/pages/auto-mode-config-ja.md b/docs-ja/pages/auto-mode-config-ja.md
index 7af8b9a..f045801 100644
--- a/docs-ja/pages/auto-mode-config-ja.md
+++ b/docs-ja/pages/auto-mode-config-ja.md
@@ -227,5 +227,5 @@ Claude Code のプロンプトで `/auto-mode-setup` と入力すると `Unknown
 分類器内では、優先順位は 4 つのレベルで機能します。
 
-* `hard_deny` ルールは無条件にブロックします。ユーザーの意図と `allow` 例外は適用されません。
+* `hard_deny` ルールが最初にブロックします。ユーザーの意図と `allow` 例外は適用されません。
 * `soft_deny` ルールが次にブロックします。ユーザーの意図と `allow` 例外はこれらをオーバーライドできます。
 * `allow` ルールは一致する `soft_deny` ルールを例外としてオーバーライドします。
```

</details>

<details>
<summary>desktop-ios-simulator-ja.md</summary>

```diff
diff --git a/docs-ja/pages/desktop-ios-simulator-ja.md b/docs-ja/pages/desktop-ios-simulator-ja.md
index 2bccab3..a4127f2 100644
--- a/docs-ja/pages/desktop-ios-simulator-ja.md
+++ b/docs-ja/pages/desktop-ios-simulator-ja.md
@@ -121,5 +121,5 @@ Claude はデバイスを制御する前に同意を求めますが、アプリ
 Claude がシミュレータを初めて使用するときは、デスクトップアプリがそれを許可するよう求めます。同意はそのデバイスの制御とスクリーンショットの撮影をカバーし、セッションごとではなくデバイスごとに 1 回与えます。Claude のデバイスのスクリーンショットは Anthropic に送信され、通常の会話保持設定の下で保持されるため、Claude が使用するデバイスで実際のアカウントにサインインしないでください。
 
-デバイスを許可した後、タップ、入力、スクリーンショットの撮影など、Claude のそのデバイス上のアクションはプロンプトなしに実行されますが、アプリの起動は[権限モード](#actions-that-follow-your-permission-mode)の要求に応じて承認します。これらはユーザーがペインをクリックするのと同じ信頼を持ち、シミュレートされたデバイスのみに触れるため、ペインはコンピュータの使用が必要とする macOS アクセシビリティおよびスクリーン録画権限を必要としません。
+デバイスを許可した後、タップ、入力、スクリーンショットの撮影など、Claude のそのデバイス上のアクションはプロンプトなしに実行されますが、アプリの起動は[権限モード](#actions-that-follow-your-permission-mode)の要求に応じて承認します。
 
 Claude の要求を拒否した場合、デバイスは接続されず、Desktop はデバイスを起動しません。デバイスを自分で使用するには、次の手順を実行します。
```

</details>

<details>
<summary>desktop-linux-ja.md</summary>

```diff
diff --git a/docs-ja/pages/desktop-linux-ja.md b/docs-ja/pages/desktop-linux-ja.md
index dfe9c36..4a069c9 100644
--- a/docs-ja/pages/desktop-linux-ja.md
+++ b/docs-ja/pages/desktop-linux-ja.md
@@ -18,5 +18,5 @@ Linux 上のデスクトップアプリでは、Chat、[Cowork](#cowork-requirem
 * x86\_64 または arm64
 
-これらの要件を満たす他の Debian ベースのディストリビューションは動作する可能性がありますが、公式にはテストされていません。Fedora や Arch などの Debian ベース以外のディストリビューションでは、代わりに [CLI](https://code.claude.com/docs/ja/setup.md#system-requirements) を実行してください。Windows で WSL 2 を使用している場合は、Windows デスクトップアプリをインストールし、ディストリビューション内でセッションを実行してください。[Claude Code Desktop in WSL](https://code.claude.com/docs/ja/desktop-wsl.md) を参照してください。
+これらの要件を満たすその他の Debian ベースのディストリビューションでも動作する可能性がありますが、公式にはテストされていません。Fedora や Arch など、Debian ベースではないディストリビューションでは、代わりに [CLI](https://code.claude.com/docs/ja/setup.md#system-requirements) を実行してください。WSL 2 を使用して Windows で作業している場合は、Windows デスクトップアプリをインストールし、ディストリビューション内でセッションを実行してください。詳しくは [WSL での Claude Code Desktop](https://code.claude.com/docs/ja/desktop-wsl.md) を参照してください。
 
 ### Cowork の要件
@@ -26,5 +26,5 @@ Cowork は、[Dispatch とより長い agentic work](https://claude.com/docs/cow
 * **ハードウェア仮想化**：ファームウェア設定で有効にされていること。これがない場合、Cowork は「Cowork requires hardware virtualization (KVM)」と報告します。
 * **QEMU と UEFI ファームウェア**：x86\_64 では `qemu-system-x86`、`ovmf`、`virtiofsd`、または arm64 では `qemu-system-arm`、`qemu-efi-aarch64`、`virtiofsd`。`apt install claude-desktop` はデフォルトで推奨パッケージとしてこれらをインストールします。`--no-install-recommends` でインストールした場合、またはシステムが推奨パッケージをスキップする最小イメージの場合、Cowork は「Cowork requires QEMU」と報告し、実行する `apt install` コマンドを表示します。Ubuntu 22.04 には `virtiofsd` パッケージがありません。アプリはそこでバンドルされたコピーを使用します。
-* **`/dev/kvm` へのアクセス**：`sudo usermod -aG kvm $USER` でユーザーを `kvm` グループに追加し、ログアウトしてからログインし直してください。一部のデスクトップ環境は、グループなしでログインユーザーに `/dev/kvm` へのアクセスを許可しますが、Cowork は `/dev/vhost-vsock` も必要とし、これは `kvm` グループメンバーのみが開くことができます。`/dev/kvm` が既に機能している場合でも、グループに参加してください。
+* **`/dev/kvm` へのアクセス**：`sudo usermod -aG kvm $USER` でユーザーを `kvm` グループに追加し、ログアウトしてからログインし直してください。一部のデスクトップ環境では、グループに属していなくてもログイン中のユーザーに `/dev/kvm` へのアクセスが許可されますが、Cowork は `/dev/vhost-vsock` も必要とし、これは `kvm` グループのメンバーしか開けません。`/dev/kvm` がすでに使える場合でも、グループに参加してください。
 
 アプリはこれらの要件を起動時に 1 回チェックします。パッケージをインストール後にアプリを再起動し、グループに参加後にログアウトしてからログインし直してください。`/dev/vhost-vsock` が見つからず、実行中のカーネルが `/lib/modules` の下にモジュールディレクトリを持たない場合、Cowork は、カーネルが Cowork が必要とする仮想化サポートを含まず、手動で追加できないことを報告します。この組み合わせは ChromeOS とコンテナベースの Linux 環境で一般的です。
@@ -32,9 +32,9 @@ Cowork は、[Dispatch とより長い agentic work](https://claude.com/docs/cow
 ## インストール
 
-Anthropic の apt リポジトリからインストールして、更新がシステムの通常のパッケージ更新を通じて提供されるようにします。ターミナルを開き、各ステップのコマンドを実行してください。
+Anthropic の apt リポジトリからインストールすると、システムの通常のパッケージ更新を通じてアップデートが届くようになります。ターミナルを開き、各ステップのコマンドを実行してください。
 
 **1. Anthropic の apt リポジトリを追加する**
 
-このステップでは `curl` を使用して署名キーをダウンロードし、`gpg` で検証します。新しい Debian および Ubuntu インストールには、これらのコマンドが含まれていない場合があります。どちらかのコマンドが `command not found` を報告する場合は、まず両方をインストールしてください。
+このステップでは、`curl` で署名キーをダウンロードし、`gpg` で検証します。これらは新規にインストールした Debian や Ubuntu には含まれていない場合があります。いずれかのコマンドで `command not found` と表示された場合は、先に両方をインストールしてください：
 
 ```bash theme={null}
```

</details>

<details>
<summary>desktop-quickstart-ja.md</summary>

```diff
diff --git a/docs-ja/pages/desktop-quickstart-ja.md b/docs-ja/pages/desktop-quickstart-ja.md
index abb7938..bda696e 100644
--- a/docs-ja/pages/desktop-quickstart-ja.md
+++ b/docs-ja/pages/desktop-quickstart-ja.md
@@ -48,9 +48,9 @@ macOS と Windows では、上記のリンクからインストーラーをダ
 * **403 エラー**：[認証のトラブルシューティング](https://code.claude.com/docs/ja/desktop.md#403-or-authentication-errors-in-the-code-tab)を参照してください
 
-デスクトップアプリには Claude Code が含まれています。Code タブを使用するために Node.js または CLI をインストールする必要はありません。
+デスクトップアプリには Claude Code が含まれているため、Code タブを使用するために Node.js や CLI をインストールする必要はありません。
 
 ## 最初のセッションを開始する
 
-Code タブを開いた状態で、プロジェクトを選択し、Claude に何かをさせます。
+Code タブを開いた状態で、プロジェクトを選択し、Claude にタスクを与えます。
 
 **1. 環境とフォルダを選択する**
@@ -62,9 +62,9 @@ Code タブを開いた状態で、プロジェクトを選択し、Claude に
 > [!TIP]
 >
-> よく知っている小さなプロジェクトから始めてください。Claude Code が何ができるかを見る最速の方法です。
+> よく知っている小さなプロジェクトから始めてください。Claude Code で何ができるかを確認する最も早い方法です。
 
 次のオプションも選択できます。
 
-* **Cloud**: アプリを閉じても続行するクラウドセッションを実行します。クラウドセッションの動作方法については [Claude Code in the cloud](https://code.claude.com/docs/ja/claude-code-on-the-web.md) を参照してください。
+* **Cloud**: アプリを閉じても続行されるセッションをクラウドで実行します。クラウドセッションの仕組みについては、[クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を参照してください。
 * **SSH**: SSH 経由でリモートマシン（独自のサーバー、クラウド VM、dev コンテナなど）に接続します。最初に[接続を追加](https://code.claude.com/docs/ja/desktop.md#ssh-sessions)してください。Desktop は初回接続時にリモートマシンに Claude Code を自動的にインストールします。実行中のタスクは [Desktop が切断されている間も続行できます](https://code.claude.com/docs/ja/desktop.md#keep-a-task-running-while-desktop-is-disconnected)が、Claude アカウントを使用している場合は、サインインの有効期限が切れると停止することがあります。
 * **WSL**（Windows）: [WSL 2 distribution](https://code.claude.com/docs/ja/desktop-wsl.md) 内でセッションを実行します。Claude Code、ツール、git は Linux 側でネイティブパスで実行されます。
@@ -78,7 +78,7 @@ Code タブを開いた状態で、プロジェクトを選択し、Claude に
 Claude に何をさせたいかを入力します。
```

</details>

<details>
<summary>env-vars-ja.md</summary>

```diff
diff --git a/docs-ja/pages/env-vars-ja.md b/docs-ja/pages/env-vars-ja.md
index 3e29c2c..9d8e922 100644
--- a/docs-ja/pages/env-vars-ja.md
+++ b/docs-ja/pages/env-vars-ja.md
@@ -282,4 +282,5 @@ Claude Code はスタートアップ時にシェル環境変数を読み込む
 | `CLAUDE_CODE_DISABLE_SHELL_HEAD_START` | `1` に設定すると、Claude がセッションの最初の Bash コマンドを書いている間、そのコマンドの権限プロンプトより前にシェルの起動ファイルを実行できる先行起動をオフにします。Claude Code v2.1.327 以降が必要です |
 | `CLAUDE_CODE_DISABLE_SHIP` | `1` に設定すると、[`/ship` と `/steward`](https://code.claude.com/docs/ja/ship-command#turn-off-%2Fship-and-%2Fsteward-for-your-organization) をオフにします。Claude Code v2.1.331 以降が必要です |
+| `CLAUDE_CODE_DISABLE_STREAM_DAMAGE_CHECK` | `1` に設定すると、ストリームイベントの名前が破損しているか欠落している場合に[ストリーミング応答を失敗させる](https://code.claude.com/docs/ja/errors.md#the-response-above-may-be-incomplete)チェックをオフにします。チェックをオフにすると、ツール呼び出しが不完全な入力で実行される可能性があります。Claude Code v2.1.337 以降が必要です |
 | `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` | `1` に設定すると、アップストリームが構造化出力の `output_config.format` フィールドとそれと対になる `anthropic-beta` 値を拒否する [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway-protocol.md#feature-pass-through)向けに、Claude Code がそれらを送信しないようにします。[`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/ja/llm-gateway-protocol#disable-pre-release-capabilities) がオフにするその他のプレリリース機能はオンのままになります。Claude Code v2.1.288 以降が必要です |
 | `CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT` | `1` に設定すると、ターゲットが完全にコマンド置換の出力である再帰的な `rm`（`rm -rf "$(cat target.txt)"` など）に対する[クリティカルパス](https://code.claude.com/docs/ja/permission-modes.md#critical-paths)チェックをオフにします。その他のクリティカルパスチェックは引き続き実行されます。Claude Code は設定の `env` ブロックを通じて渡された値を無視するため、Claude Code を起動する環境で設定してください。Claude Code v2.1.281 以降が必要です |
@@ -288,4 +289,5 @@ Claude Code はスタートアップ時にシェル環境変数を読み込む
 | `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK` | `1` に設定すると、ターミナルなしで、または `CI=true` で実行した場合に、[`claude ultrareview`](https://code.claude.com/docs/ja/ultrareview#trust-the-folder-before-the-review-runs) が `Error: Workspace not trusted` で終了しなくなります。`claude ultrareview` は、確認できる場合は引き続き確認を求めます。v2.1.314 以降、この変数は `/ultrareview` と `/code-review ultra` の信頼チェックもスキップします。設定の `env` ブロックではなく起動環境で設定し、すべてのレビューが信頼できるフォルダーで開始される場合にのみ設定してください。Claude Code v2.1.309 以降が必要です |
 | `CLAUDE_CODE_DISABLE_ULTRATHINK` | `1` に設定すると、[`ultrathink`](https://code.claude.com/docs/ja/model-config#use-ultrathink-for-one-off-deep-reasoning) キーワードをオフにします。Claude Code v2.1.316 以降が必要です |
+| `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` | `1` に設定すると、[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)が[アクションをチェックできなかった](https://code.claude.com/docs/ja/agent-sdk/typescript.md#sdkpermissiondenial)後に `claude -p` または Agent SDK の実行が終了したとき、`success` 結果の `is_error` フィールドを false のままにします。テキストまたは JSON 出力では、セッションで auto モードの安全性チェックが実行されない場合、`claude -p` は引き続き終了コード 1 で終了することがあります。Claude Code はこの変数を起動環境からのみ読み取ります。Claude Code v2.1.337 以降が必要です |
 | `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` | `1` に設定すると、[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)のエイリアスなど、Claude Code がモデル ID を認識しない場合の事前の[自動圧縮](https://code.claude.com/docs/ja/costs.md#reduce-token-usage)をスキップします。この変数がない場合、Claude Code はその ID に対して想定するコンテキストウィンドウで圧縮します。代わりに `CLAUDE_CODE_MAX_CONTEXT_TOKENS` で想定されるウィンドウを補正することもできます。各変数が適用される場面については、[ゲートウェイまたはカスタムモデル ID のウィンドウを補正する](https://code.claude.com/docs/ja/model-config.md#correct-the-window-for-a-gateway-or-custom-model-id)を参照してください。Claude Code v2.1.223 以降が必要です |
 | `CLAUDE_CODE_DISABLE_VIRTUAL_SCROLL` | `1` に設定すると、[フルスクリーンレンダリング](https://code.claude.com/docs/ja/fullscreen.md)で仮想スクロールを無効にし、トランスクリプト内のすべてのメッセージをレンダリングします。フルスクリーンモードでスクロールしたときに、メッセージが表示されるべき場所に空白の領域が表示される場合に使用します |
```

</details>

<details>
<summary>errors-ja.md</summary>

```diff
diff --git a/docs-ja/pages/errors-ja.md b/docs-ja/pages/errors-ja.md
index aa7621e..9ed8ca6 100644
--- a/docs-ja/pages/errors-ja.md
+++ b/docs-ja/pages/errors-ja.md
@@ -37,4 +37,5 @@
 | `The model's tool call could not be parsed (retry also failed).` | [自動再試行](#automatic-retries) |
 | `<model> is temporarily unavailable, so auto mode cannot determine the safety of...` | [サーバーエラー](#auto-mode-cannot-determine-the-safety-of-an-action) |
+| `The request to <model> failed with HTTP <status>, so auto mode cannot determine the safety of...` | [サーバーエラー](#auto-mode-cannot-determine-the-safety-of-an-action) |
 | `Auto mode could not evaluate this action and is blocking it for safety` | [サーバーエラー](#auto-mode-cannot-determine-the-safety-of-an-action) |
 | `Not run · auto mode's check had no usable answer` | [サーバーエラー](#auto-mode-cannot-determine-the-safety-of-an-action) |
@@ -42,4 +43,5 @@
 | `Agent aborted: auto mode classifier request refused by the safety safeguard` | [サーバーエラー](#auto-mode-cannot-determine-the-safety-of-an-action) |
 | `The server-side auto mode classifier gave no verdict` | [サーバーエラー](#the-server-returned-no-safety-verdict) |
+| `Something on the network between this self-hosted runner and Anthropic may be blocking auto mode's safety check` | [セッションを対象にする](https://code.claude.com/docs/ja/auto-mode-classifier-billing.md#make-the-session-eligible) |
 | `Auto mode fell back to billed classifier requests` | [`denyInsteadOfPrompting` が停止するその他の操作](https://code.claude.com/docs/ja/settings-reference#what-else-denyinsteadofprompting-stops) |
 | `<tool> was not reviewed and did not run: the conversation is too long for auto mode's classifier` | [サーバーエラー](#was-not-reviewed-and-did-not-run) |
@@ -96,4 +98,5 @@
 | `Remote Control is disabled by your organization's policy` | [Remote Control のトラブルシューティング](https://code.claude.com/docs/ja/remote-control.md#remote-control-is-disabled-by-your-organizations-policy) |
 | `Remote Control was turned off by your organization's policy` | [Remote Control のトラブルシューティング](https://code.claude.com/docs/ja/remote-control.md#remote-control-was-turned-off-by-your-organizations-policy) |
+| `Didn't start session <id>` の後に `(its folder was picked on claude.ai)` が続くもの、または `Couldn't start —` で始まり、選択されたフォルダーに言及するセッションタイトル | メッセージまたはタイトルに修正方法が示されている場合は、それに従ってください。それ以外の場合は、サブフォルダーを選択せずに新しいセッションを開始してください。 |
 | `Session failed: working folder not found:` | [Remote Control のトラブルシューティング](https://code.claude.com/docs/ja/remote-control.md#working-folder-not-found) |
 | `The program file this Remote Control started from is gone` | [Remote Control のトラブルシューティング](https://code.claude.com/docs/ja/remote-control.md#program-file-is-gone) |
@@ -204,4 +207,5 @@
 | `Could not compact` | メッセージで示されたコマンドを実行してください。コマンドが示されていない場合は、表示されたエラーを修正してから `/compact` を実行してください。 |
 | Claude apps gateway セッションでの `capability_rejected: prompt_too_long` | [リクエストエラー](#prompt-is-too-long) |
+| VS Code での `Your message was too long to send to Claude in full, so it was saved to a file for Claude to read.` | Claude の応答が、メッセージで求めたすべての内容に対応しているか確認してください。 |
 | Claude apps gateway セッションでの `upstream rejected the request` / `request too large for this upstream` | [アップストリームのエラーメッセージ](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#upstream-error-messages) |
 | Claude apps gateway セッションでの `upstream rate limit exceeded` | [アップストリームのエラーメッセージ](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#upstream-error-messages) |
@@ -419,4 +423,5 @@
 | `MCP server "<name>" connection closed before the tool call was answered` | [ツールエラー](#connection-closed-before-the-tool-call-was-answered) |
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-05</summary>

**変更ファイル:**

```
 docs-ja/pages/agent-view-ja.md                 |  11 ++-
 docs-ja/pages/approvals-github-rules-ja.md     |   5 +-
 docs-ja/pages/approvals-policy-ja.md           |   6 +-
 docs-ja/pages/approvals-pull-requests-ja.md    |   2 +-
 docs-ja/pages/artifacts-ja.md                  |   6 +-
 docs-ja/pages/changelog.md                     | 123 +++++++++++++++++++++++++
 docs-ja/pages/channels-reference-ja.md         |  48 +++++++---
 docs-ja/pages/claude-apps-gateway-config-ja.md |  68 +++++++-------
 docs-ja/pages/claude-apps-gateway-deploy-ja.md |   8 +-
 docs-ja/pages/computer-use-ja.md               |  15 ++-
 docs-ja/pages/desktop-ja.md                    |  40 +++++---
 docs-ja/pages/desktop-wsl-ja.md                |   4 +-
 docs-ja/pages/env-vars-ja.md                   |   4 +-
 docs-ja/pages/errors-ja.md                     |   9 +-
 docs-ja/pages/feature-availability-ja.md       |   4 +-
 docs-ja/pages/features-overview-ja.md          |   8 +-
 docs-ja/pages/headless-ja.md                   |  19 ++--
 docs-ja/pages/hooks-guide-ja.md                |  12 +--
 docs-ja/pages/hooks-ja.md                      |  26 +++---
 docs-ja/pages/jetbrains-ja.md                  |   2 +-
 docs-ja/pages/managed-mcp-ja.md                |   4 +-
 docs-ja/pages/managed-settings-ja.md           |  17 +++-
 docs-ja/pages/mcp-ja.md                        |   4 +-
 docs-ja/pages/memory-ja.md                     |   2 +-
 docs-ja/pages/model-config-ja.md               |   2 +-
 docs-ja/pages/monitoring-usage-ja.md           |   2 +-
 docs-ja/pages/permission-modes-ja.md           |   8 +-
 docs-ja/pages/platforms-ja.md                  |   2 +-
 docs-ja/pages/prompt-caching-ja.md             |   2 -
 docs-ja/pages/routines-ja.md                   |   5 +-
 docs-ja/pages/server-managed-settings-ja.md    |   9 +-
 docs-ja/pages/sessions-ja.md                   |   2 +-
 docs-ja/pages/settings-reference-ja.md         |  37 ++++++--
 docs-ja/pages/skills-ja.md                     |  18 ++--
 docs-ja/pages/tools-reference-ja.md            |   2 +-
 35 files changed, 373 insertions(+), 163 deletions(-)
```

<details>
<summary>agent-view-ja.md</summary>

```diff
diff --git a/docs-ja/pages/agent-view-ja.md b/docs-ja/pages/agent-view-ja.md
index 508a678..b2b39ef 100644
--- a/docs-ja/pages/agent-view-ja.md
+++ b/docs-ja/pages/agent-view-ja.md
@@ -702,10 +702,11 @@ Claude Code は、転送したゲートウェイをそのセッションの実
 
 1. 対象ディレクトリの [`permissions.defaultMode`](https://code.claude.com/docs/ja/settings-reference#permissions-defaultmode)。`auto` と `bypassPermissions` は、[管理設定、`--settings` ファイル、または `~/.claude/settings.json` からのみ有効になります](https://code.claude.com/docs/ja/settings-reference#permissions-defaultmode)。Claude Code は、プロジェクトの `.claude/settings.json` または `.claude/settings.local.json` の `defaultMode` が、移動元のセッションのモードより許容度の高いモードを選択している場合、それを拒否します。
+
+   たとえば、plan モードのセッションから、`.claude/settings.json` で `defaultMode` を `acceptEdits` に設定しているディレクトリにディスパッチした場合、新しいセッションは plan モードで開始されます。その `defaultMode` を `~/.claude/settings.json` に移すと、新しいセッションは `acceptEdits` モードで開始されます。
+
 2. 移動元のセッションの権限モード。
 
    そのセッションが `bypassPermissions` モードだった場合、新しいセッションは代わりに Manual モードで開始され、`Bypass permissions was requested at launch and ignored` という通知が表示されることがあります。これは、バイパスの免責事項への同意が `.claude/settings.local.json` または `--settings` ファイルにのみ記録されている場合に発生します。Manual モードのまま続行するか、[その同意を `~/.claude/settings.json` に追加してください](https://code.claude.com/docs/ja/permission-modes#bypass-permissions-ignored-in-a-background-session)。
 
-Claude Code がある取得元のモードを許容度が高すぎるとして拒否した場合、リストの次の取得元で決まります。たとえば、plan モードのセッションから、チェックインされた設定で `acceptEdits` を要求するディレクトリにディスパッチした場合、新しいセッションは plan モードで開始されます。その `defaultMode` を `~/.claude/settings.json` に移すと、移動元のセッションの権限モードに関係なく適用されます。
-
 許容度は、plan、次に Manual と `dontAsk`、次に `acceptEdits` と auto（互いに相手より許容度が高いとみなされます）、次に `bypassPermissions` の順に高くなります。
 
@@ -1001,5 +1002,5 @@ macOS では、バックグラウンドセッションホストは独自のプ
 ### macOS でバックグラウンドセッションがローカルネットワークホストに到達できない
 
-macOS 15 以降では、システムはローカルネットワークアクセス権限を付与するまで、プロセスがローカルネットワーク上のデバイスに到達することをブロックします。そのため、LAN アドレスをターゲットとするコマンドは、同じコマンドがフォアグラウンドターミナルで機能していても、バックグラウンドセッションで `connect: no route to host` で失敗する可能性があります。バックグラウンドセッションでローカルネットワークアドレスに接続する最初のコマンドは、Claude Code の macOS ローカルネットワークアクセス権限プロンプトをトリガーします。一度許可すると、これらのコマンドはフォアグラウンドターミナルと同じ方法で LAN ホストに到達します。
+macOS 15 以降では、ターミナルで動作するコマンドが、ローカルネットワーク権限を持たないバックグラウンドセッションでは `connect: no route to host` で失敗することがあります。macOS がローカルネットワーク上のデバイスを検出する権限を求めてきた場合は、**Allow** をクリックしてから、そのセッションにコマンドを再度実行させてください。
 
 ### セッションがアタッチ後に応答が遅い
@@ -1112,5 +1113,7 @@ Agent view はリサーチプレビュー中に急速に進化しました。古
 | v2.1.200 | 古い Claude Code バージョンが `roster.json` のセッションリストを書き換える場合も、既存の `state.json` の保証と同様に新しいバージョンが書き込んだフィールドを保持するため、新しいバージョンで開始されたセッションはスーパーバイザーの再起動後も入力を受け付け続けます。応答しなくなったセッションを開くと、スーパーバイザーがそのプロセスを再起動し、セッションは中断された応答を中断した箇所から続行します。agent view は、`agents` の後に指定された `--plugin-dir` フラグを、ディスパッチされたセッションだけでなく、ディスパッチ入力での自身のサブエージェントとスキルのオートコンプリートにも適用します。 |
 | v2.1.199 | プロセスが低メモリホストで起動を完了する前に終了するバックグラウンドセッションは、単に終了理由だけではなく、その行ステータスに `possibly low memory — free some up and retry` を表示します。`←` または `/background` でセッションをバックグラウンド化すると、その `/color` が新しい行に引き継がれます。 |
-| v2.1.198 | バックグラウンドセッションが入力を必要とするとき、完了したとき、または失敗したときに、agent view は `preferredNotifChannel` を通じて通知を送信し、`agent_needs_input` または `agent_completed` タイプで `Notification` フックを発火します。`claude attach <id>` 内での `←` と `/exit` は、シェルに戻るのではなく agent view に戻ります。`Ctrl+Z` でシェルに戻ります。作業を worktree に分離したバックグラウンドセッションは、完了時に事前に確認することなくコミットし、独自の分離ブランチをプッシュして（`main` や `master` は決してプッシュしません）、ドラフトのプルリクエストを開きます。`/login` は agent view で実行され、サインインダイアログを開きます。`Background work is running` 終了ダイアログは `Move to background and exit` を提供します。終了ハンドオフはバックグラウンドサブエージェントもカバーし、失敗として報告される代わりに次の起動時にトランスクリプトから再開します。`claude --bg` を `-p` または `--print` と組み合わせるとエラーで拒否されます。バックグラウンドセッションホストは、`connect: no route to host` で失敗する代わりに、最初の LAN アクセス時に macOS のローカルネットワーク権限を要求します。 |
+| v2.1.198 | バックグラウンドセッションが入力を必要とするとき、完了したとき、または失敗したときに、agent view は `preferredNotifChannel` を通じて通知を送信し、`agent_needs_input` または `agent_completed` タイプで `Notification` フックを発火します。`claude attach <id>` 内での `←` と `/exit` は、シェルに戻るのではなく agent view に戻ります。`Ctrl+Z` でシェルに戻ります。 |
```

</details>

<details>
<summary>approvals-github-rules-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-github-rules-ja.md b/docs-ja/pages/approvals-github-rules-ja.md
index 5a722a7..3d3d0cf 100644
--- a/docs-ja/pages/approvals-github-rules-ja.md
+++ b/docs-ja/pages/approvals-github-rules-ja.md
@@ -26,4 +26,5 @@ GitHub で **Claude Approvals** チェックが任意になっている場合、
 * プッシュ後もシートを維持する [`reuse`](https://code.claude.com/docs/ja/approvals-policy#reuse)
 * どのルールもカバーしないファイル。この場合、GitHub は neutral の結果を成功としてカウントします
+* observe モードの neutral チェックが残ったままのオープンなプルリクエスト。GitHub はこれを成功としてカウントします。マージされる前、または[マージキューに入る](#auto-merge-and-merge-queues)前に、そのプルリクエストで[チェックを再実行してください](https://code.claude.com/docs/ja/approvals-setup.md#switch-from-observe-mode-to-enforcement)
 * ルールまたは上書きの `if` 条件、あるいは `reuse` 条件で使用する[分類器](https://code.claude.com/docs/ja/approvals-classifiers.md)の回答。[プルリクエストのテキストがこの回答を誘導できる](#classifier-answers-that-a-pull-request-can-steer)ためです。誘導された回答が変更できる範囲を制限するには、[作成者を除外するルールを追加します](#ask-for-a-person-who-isn’t-an-author)
 
@@ -78,7 +79,7 @@ rules:
 Approvals は、マージキューが作成するコミットを評価しません。
 
-* **キューのコミット**: Approvals は通常、これらを **Stamped for merge queue** というタイトルで成功としてマークします。ただし、[observe モード](https://code.claude.com/docs/ja/approvals-pull-requests.md#approvals-in-observe-mode)でのみ評価されたプルリクエストは除きます
+* **キューのコミット**: Approvals は通常、これらを **Stamped for merge queue** というタイトルで成功としてマークします。プルリクエストが最後に [observe モード](https://code.claude.com/docs/ja/approvals-pull-requests.md#approvals-in-observe-mode)で評価された場合、そのコミットのチェックは通常 neutral で終了し（GitHub はこれを成功として扱います）、タイトルは **(observe mode)** で始まります
 * **キューへの投入**: GitHub 独自のルールによって決まり、通常はプルリクエストの必須チェックが成功した後に行われます。チェックの実行中にプルリクエストがキューに入ることもあります。その後チェックが成功しなかった場合は、プルリクエストをキューから削除してください
-* **observe のみされたプルリクエスト**: ポリシーの適用を開始した後は、各オープンなプルリクエストをキューに入れる前に[チェックを再実行](https://code.claude.com/docs/ja/approvals-setup.md#enforce-your-policy-and-require-claude-approvals)してください。最新のコミットがポリシーのもとで成功するまで、キュー内のそのコミットには通常チェックが行われず、チェックが必須の場合はそこで待機し続ける可能性があります
+* **observe のみされたプルリクエスト**: ポリシーの適用を開始した後は、各オープンなプルリクエストをキューに入れる前に[チェックを再実行](https://code.claude.com/docs/ja/approvals-setup.md#enforce-your-policy-and-require-claude-approvals)してください。チェックを再実行する前にプルリクエストをキューに入れると、ポリシーを満たさないままマージされる可能性があります
 * **アプリの権限**: GitHub 組織のオーナーに、Claude GitHub App の [**Merge queues** 権限](https://code.claude.com/docs/ja/github-actions.md#github-app-permissions)を承諾するよう依頼してください。この権限がないと、キューのコミットにはチェックが行われないため、GitHub がチェックを必須にしている場合、キューのエントリは待機し続けます
 
```

</details>

<details>
<summary>approvals-policy-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-policy-ja.md b/docs-ja/pages/approvals-policy-ja.md
index 3fe51dd..eb7b25c 100644
--- a/docs-ja/pages/approvals-policy-ja.md
+++ b/docs-ja/pages/approvals-policy-ja.md
@@ -69,5 +69,5 @@ rules:
 ルートのポリシーファイルとは別に、あるディレクトリに独自のルールを与えるには、`services/billing/.claude/approvals.yml` のように、そのディレクトリ内に `.claude/approvals.yml` を追加します。
 
-変更された各ファイルについて、Approvals はそのファイルのディレクトリから上へたどります。変更されたファイルをカバーし、かつ `verdict` キーを持つルールがそのファイルに[適用される](#how-rules-combine-into-one-verdict)、最初の適用モードのポリシーファイルが、そのファイルについて判断します。上位のポリシーファイルにある `nested: inherit` ルールは、判断するポリシーファイルのルールの 1 つとしてカウントされます。
+変更された各ファイルについて、Approvals はそのファイルのディレクトリから上へたどります。変更されたファイルをカバーし、かつそのファイルに[適用される](#how-rules-combine-into-one-verdict) `verdict` キー付きのルールを含む、最初の適用モードのポリシーファイルが、そのファイルについて判断します。
 
 * **最も近いポリシーファイルが判断する**: ルートのポリシーファイルより少ない要件にすることもできます。それより上位では、`nested: inherit` が指定されたルールのみが引き続きカウントされます。
@@ -310,6 +310,6 @@ Approvals は、適用される判定のうち最も厳しいものを採用し
 Approvals は、ポリシーファイル、ルール、判定の順に選択します。
 
-1. **ポリシーファイル**: 変更された各ファイルについて、それをカバーし、かつ `verdict` を持つルールが適用される、[最も近い適用モードのポリシーファイル](#policy-files-in-subdirectories)。上位のポリシーファイルにある `nested: inherit` ルールは、そのファイルのルールとしてカウントされます。
-2. **ルール**: 変更された各ファイルに適用されるルール。
+1. **ポリシーファイル**: 変更された各ファイルについて、それをカバーし、かつ適用される `verdict` キーを持つルールを含む、[最も近い enforce モードのポリシーファイル](#policy-files-in-subdirectories)。
+2. **ルール**: 変更された各ファイルに適用されるルールのうち、そのポリシーファイルにあるもの、または上位のポリシーファイルで `nested: inherit` と指定されたもの。
 3. **各ルールの判定**: ルール自身の判定、または最初に true になった [`override`](#override)。
 4. **プルリクエストに対する 1 つの判定**: 変更されたすべてのファイルを通じて最も厳しいもの。1 人が複数のルールの枠を埋めることができ、最も短い `max_age` が適用されます。
```

</details>

<details>
<summary>approvals-pull-requests-ja.md</summary>

```diff
diff --git a/docs-ja/pages/approvals-pull-requests-ja.md b/docs-ja/pages/approvals-pull-requests-ja.md
index f082f0c..a15d92c 100644
--- a/docs-ja/pages/approvals-pull-requests-ja.md
+++ b/docs-ja/pages/approvals-pull-requests-ja.md
@@ -71,5 +71,5 @@ Approvals は、プッシュや承認などのイベントの後にプルリク
 | **Passed; no approval from Claude** | GitHub が承認を必須としている場合は、人に依頼します |
 | **Nothing ran, not blocking: no file is covered** | プルリクエストで変更されるファイルを誰かがレビューすべき場合は、[ポリシーファイル](https://code.claude.com/docs/ja/approvals-policy.md)の管理者にそれらのファイルを対象に含めるよう依頼します |
-| **Observe mode ended: not evaluated yet** | コミットをプッシュするか、[Claude Approvals チェックを再実行します](#comment-commands-for-approvals)。成功した場合、自動マージが有効なプルリクエストやマージキューにあるプルリクエストはすぐにマージされることがあります |
+| **Observe mode ended: not evaluated yet** | コミットをプッシュするか、[Claude Approvals チェックを再実行します](#comment-commands-for-approvals)。成功した場合、自動マージが有効なプルリクエストはすぐにマージされることがあります |
 
 **Passed; no approval from Claude** が表示された場合は、次のような原因がないか確認してください。
```

</details>

<details>
<summary>artifacts-ja.md</summary>

```diff
diff --git a/docs-ja/pages/artifacts-ja.md b/docs-ja/pages/artifacts-ja.md
index 5c9f4cc..678384a 100644
--- a/docs-ja/pages/artifacts-ja.md
+++ b/docs-ja/pages/artifacts-ja.md
@@ -171,9 +171,9 @@ Claude が WebFetch でアーティファクトを読む場合も、WebFetch 自
 * **Claude にコメントを送信する**：ページのスレッドで、**Send to Claude** チェックボックスを選択した状態でコメントを送信するか、コメント内で `@claude` にメンションします。どちらの方法でも、スレッドが有効になります。Claude にコメントを送信できるのは、アーティファクトを編集できるユーザーのみです。
 
-Claude が返信または解決できるのは、自分が有効にしたスレッドのみです。誰も有効にしていないスレッドは、ユーザーがページで解決するまで開いたままになります。スレッドを読むユーザーには、自分のセッションからの返信に `Claude · via <your name>` として自分の名前が表示されます。
+Claude が返信または解決できるのは、あなたが有効にしたスレッドのみです。誰も有効にしていないスレッドは、ユーザーがページで解決するまで開いたままになります。スレッドを読むユーザーには、あなたのセッションからの返信に `Claude · via <your name>` としてあなたの名前が表示されます。
 
 アーティファクトを公開共有する場合、公開リンク経由でのみアクセスできるユーザーはコメントを表示できず、追加することもできません。既存のコメントスレッドはアーティファクトに残り、あなたとそのエディターはまだそれらを読んで返信できます。
 
-コメントを自分で読むよう Claude に依頼するには、URL を提供します。
+コメントを読むよう自分で Claude に依頼するには、URL を提供します。
 
 ```text wrap theme={null}
@@ -195,5 +195,5 @@ Claude Code v2.1.228 以降が必要です。
 * **Claude が plan モードで一時停止する**：`Comments are waiting on Artifact: <name>` が表示され、plan モードを終了して読んで返信するよう依頼するまで、Claude は返信しません。すべてのコメントについて通知が表示されるとは限りません。
 
-別の編集者が Claude にコメントを送信した場合も、そのコメントが自分のコンピューター上のセッションに届くことがあり、Claude はユーザーが依頼しなくてもスレッドを読むことができます。Claude がそのスレッドで返信できるのは、自分自身がそこで Claude にコメントを送信した後です。
+別の編集者が Claude にコメントを送信した場合も、そのコメントがあなたのコンピューター上のセッションに届くことがあり、Claude はあなたが依頼しなくてもスレッドを読むことができます。Claude がそのスレッドで返信できるのは、あなた自身がそこで Claude にコメントを送信した後です。
 
 1 時間以内にアーティファクトで他の編集者からのコメントまたはスレッド有効化が 60 件に達すると、その時間のコメントが古くなるまで、Claude はそのアーティファクトでの他の編集者の新しいコメントをスキップします。
```

</details>

<details>
<summary>changelog.md</summary>

```diff
diff --git a/docs-ja/pages/changelog.md b/docs-ja/pages/changelog.md
index c4af6cc..e5aca99 100644
--- a/docs-ja/pages/changelog.md
+++ b/docs-ja/pages/changelog.md
@@ -1,4 +1,127 @@
 # Changelog
 
+## 2.1.337
+
+- Added `overflowY="scroll"` for a mod's pane, unbound chords in `ui.key`, a spinner for a running `Progress`, and clickable file paths in a mod's Markdown
+- Added `/plugin install <git address>` in the terminal: type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away
+- Added picture cards for mods: in the terminal, a `Button` can hold `Box` and `Image` elements as one control
+- Added `built_in` to the MCP server details that hooks receive: Claude Desktop sets it on its own servers, some of which run commands or control the computer
+- Added "Run in background" for a running skill in Desktop, cloud and Remote Control sessions, except on third-party providers; `background: false` in its frontmatter keeps it in the conversation
+- Fixed more cases of Claude and artifact publish prompts calling an artifact private when other people can open it
+- Fixed Claude losing the git branch and status after a compaction in folders where `git status` is slow
+- Fixed multi-line commands copied from Claude's replies with their left margin not running correctly when pasted in shell mode
+- Fixed a long pasted `!` command running twice after pasting it again to expand it
+- Fixed a freeze when a long diff with tabs or thousands of small hunks was shown with syntax highlighting off
+- Fixed background sessions being restarted with "Session not responding" when they were only slow to start
+- Fixed worktree sessions and subagents refusing commands that name a path or branch such as `tests/eval` or `x/source`
+- Fixed `/loop` and other session-only scheduled tasks running twice after forking a session that is still open
+- Self-hosted runner: Fixed a resumed session getting no branch when git refuses its pushed branch under `--push-outcome-on-release`, unless the local branch has unpushed commits
+- Fixed empty Remote Control sessions staying in the session list after Claude Code was killed before the first prompt
+- Fixed session names splitting Persian, Urdu or Hindi words and joined emoji at a zero-width joiner or non-joiner
+- Fixed cloud and self-hosted sessions telling Claude a workflow was lost after a restart, when it could be resumed without rerunning its finished agents
+- Fixed an in-process teammate's spinner showing the lead's effort, and its compaction between turns running at the lead's effort, when the teammate has its own level
+- Fixed `/diff` showing "No diff content" instead of file changes when git's `color.ui` or `color.diff` is `always`
+- Fixed voice dictation staying on while the external editor (Ctrl+G) was open or Claude Code was suspended (Ctrl+Z)
+- Fixed launches stopping when `--allowedTools` or `--tools` held an old tool name or a bare `*`, and the resume command printed at exit being refused for some lists (regression in 2.1.333)
```

</details>

<details>
<summary>channels-reference-ja.md</summary>

```diff
diff --git a/docs-ja/pages/channels-reference-ja.md b/docs-ja/pages/channels-reference-ja.md
index 39eb19d..4d12b2c 100644
--- a/docs-ja/pages/channels-reference-ja.md
+++ b/docs-ja/pages/channels-reference-ja.md
@@ -53,5 +53,5 @@
 ## 例：webhook レシーバーを構築する
 
-このウォークスルーでは、HTTP リクエストを待ち受けて Claude Code セッションに転送する単一ファイルのサーバーを構築します。最終的には、CI パイプライン、監視アラート、`curl` コマンドなど、HTTP POST を送信できるものであれば何でも Claude にイベントをプッシュできるようになります。
+このウォークスルーでは、HTTP リクエストを待ち受けて Claude Code セッションに転送する単一ファイルのサーバーをビルドします。完了すると、CI パイプライン、監視アラート、`curl` コマンドなど、マシン上で HTTP POST を送信できるものであれば何でも Claude にイベントをプッシュできるようになります。
 
 この例では、組み込みの HTTP サーバーと TypeScript サポートを備えた [Bun](https://bun.sh) をランタイムとして使用します。代わりに [Node](https://nodejs.org) や [Deno](https://deno.com) を使用することもできます。唯一の要件は [MCP SDK](https://www.npmjs.com/package/@modelcontextprotocol/sdk) です。
@@ -68,5 +68,5 @@ bun add @modelcontextprotocol/sdk zod
 **2. チャネルサーバーを作成する**
 
-`webhook.ts` という名前のファイルを作成します。これがチャネルサーバーのすべてです。stdio 経由で Claude Code に接続し、ポート 8788 で HTTP POST を待ち受けます。リクエストが届くと、その本文をチャネルイベントとして Claude にプッシュします。
+`webhook.ts` という名前のファイルを作成します。これがチャネルサーバーの全体です。stdio 経由で Claude Code に接続し、ポート 8788 で HTTP POST を待ち受けます。POST が届くと、その本文をチャネルイベントとして Claude にプッシュします。
 
 ```ts title="webhook.ts" theme={null}
@@ -75,30 +75,35 @@ import { Server } from '@modelcontextprotocol/sdk/server/index.js'
 import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'
 
-// Create the MCP server and declare it as a channel
+// MCP サーバーを作成し、チャネルとして宣言する
 const mcp = new Server(
   { name: 'webhook', version: '0.0.1' },
   {
-    // this key is what makes it a channel — Claude Code registers a listener for it
+    // このキーによってチャネルになる — Claude Code はこれに対してリスナーを登録する
     capabilities: { experimental: { 'claude/channel': {} } },
-    // Claude Code delivers this to Claude as context when the server connects, so it knows how to handle these events
```

</details>

*...以降省略*

</details>


<details>
<summary>2026-12-04</summary>

**変更ファイル:**

```
 docs-ja/pages/admin-setup-ja.md                    |   6 +-
 docs-ja/pages/agent-teams-ja.md                    |  38 ++-
 docs-ja/pages/agent-view-ja.md                     |  57 ++--
 docs-ja/pages/amazon-bedrock-ja.md                 |   8 +-
 docs-ja/pages/approvals-classifiers-ja.md          |  16 +-
 docs-ja/pages/approvals-github-rules-ja.md         |  12 +-
 docs-ja/pages/approvals-ja.md                      |  16 +-
 docs-ja/pages/approvals-policy-ja.md               |  30 +-
 docs-ja/pages/approvals-pull-requests-ja.md        |   4 +-
 docs-ja/pages/approvals-setup-ja.md                |   4 +-
 docs-ja/pages/approvals-troubleshooting-ja.md      |  12 +-
 docs-ja/pages/artifacts-ja.md                      |  26 +-
 docs-ja/pages/authentication-ja.md                 |   2 +-
 docs-ja/pages/auto-mode-config-ja.md               |  10 +-
 docs-ja/pages/best-practices-ja.md                 |   4 +-
 docs-ja/pages/changelog.md                         | 313 +++++++++++++++++++++
 docs-ja/pages/channels-ja.md                       |   4 +-
 docs-ja/pages/channels-reference-ja.md             |  20 +-
 docs-ja/pages/chrome-ja.md                         |   2 +-
 docs-ja/pages/claude-apps-gateway-config-ja.md     |  14 +-
 docs-ja/pages/claude-apps-gateway-deploy-ja.md     |   2 +-
 docs-ja/pages/claude-apps-gateway-ja.md            |   2 +-
 docs-ja/pages/claude-apps-gateway-on-aws-ja.md     |   2 +-
 docs-ja/pages/claude-code-on-the-web-ja.md         |  35 ++-
 docs-ja/pages/claude-directory-ja.md               |   8 +-
 docs-ja/pages/claude-projects-ja.md                |  35 ++-
 docs-ja/pages/claude-ship-ja.md                    |   6 +-
 docs-ja/pages/cli-reference-ja.md                  |   8 +-
 docs-ja/pages/cloud-environments-ja.md             |  41 ++-
 docs-ja/pages/code-mode-ja.md                      |  20 +-
 docs-ja/pages/code-review-customize-ja.md          |   4 +-
 docs-ja/pages/code-review-ja.md                    |  10 +-
 docs-ja/pages/code-review-local-ja.md              |   4 +-
 docs-ja/pages/code-review-setup-ja.md              |   4 +-
 docs-ja/pages/code-review-troubleshooting-ja.md    |   8 +-
 docs-ja/pages/commands-ja.md                       |  14 +-
 docs-ja/pages/computer-use-ja.md                   |   4 +-
 docs-ja/pages/cross-session-messaging-ja.md        |   6 +-
 docs-ja/pages/desktop-ios-simulator-ja.md          |  24 +-
 docs-ja/pages/desktop-ja.md                        |  55 ++--
 docs-ja/pages/desktop-linux-ja.md                  |   2 +-
 docs-ja/pages/desktop-scheduled-tasks-ja.md        |   6 +-
 docs-ja/pages/env-vars-ja.md                       |   7 +-
 docs-ja/pages/errors-ja.md                         |  78 +++--
 docs-ja/pages/fast-mode-ja.md                      |   2 +-
 docs-ja/pages/fullscreen-ja.md                     |  10 +-
 docs-ja/pages/github-actions-ja.md                 |   4 +-
 docs-ja/pages/github-enterprise-server-ja.md       |   4 +-
 docs-ja/pages/glossary-ja.md                       |   4 +-
 docs-ja/pages/goal-ja.md                           |   2 +-
 docs-ja/pages/google-vertex-ai-ja.md               |   6 +-
 docs-ja/pages/headless-ja.md                       |  12 +-
 docs-ja/pages/hipaa-setup-ja.md                    |   2 +-
 docs-ja/pages/hooks-guide-ja.md                    |   6 +-
 docs-ja/pages/hooks-ja.md                          |  85 +++---
 docs-ja/pages/how-claude-code-works-ja.md          |   2 +-
 docs-ja/pages/interactive-mode-ja.md               |  12 +
 docs-ja/pages/jetbrains-ja.md                      |   2 +-
 docs-ja/pages/large-codebases-ja.md                |   4 +-
 docs-ja/pages/llm-gateway-connect-ja.md            |   6 +-
 docs-ja/pages/llm-gateway-protocol-ja.md           |   4 +-
 docs-ja/pages/managed-mcp-ja.md                    |  23 +-
 docs-ja/pages/managed-settings-ja.md               |  30 +-
 docs-ja/pages/mcp-ja.md                            |  24 +-
 docs-ja/pages/memory-ja.md                         |   2 +-
 docs-ja/pages/model-config-ja.md                   |  30 +-
 docs-ja/pages/monitoring-usage-ja.md               |  10 +-
 docs-ja/pages/overview-ja.md                       |  12 +-
 docs-ja/pages/permission-modes-ja.md               |  18 +-
 docs-ja/pages/permissions-ja.md                    |  16 +-
 docs-ja/pages/plugin-evals-ja.md                   |   7 +-
 docs-ja/pages/pr-steward-ja.md                     |   6 +-
 docs-ja/pages/pr-steward-security-ja.md            |   2 +-
 docs-ja/pages/pr-steward-setup-ja.md               |   2 +-
 docs-ja/pages/pr-steward-troubleshooting-ja.md     |   6 +-
 docs-ja/pages/remote-control-ja.md                 |   6 +-
 docs-ja/pages/routines-ja.md                       |   8 +-
 docs-ja/pages/sandboxing-ja.md                     |  16 +-
 docs-ja/pages/scheduled-tasks-ja.md                |   2 +-
 docs-ja/pages/security-guidance-ja.md              |   2 +-
 docs-ja/pages/security-ja.md                       |   4 +-
 .../self-hosted-environments-configuration-ja.md   |  33 ++-
 .../pages/self-hosted-environments-deploy-ja.md    |  12 +-
 .../pages/self-hosted-environments-reference-ja.md |   8 +-
 docs-ja/pages/server-managed-settings-ja.md        |  30 +-
 docs-ja/pages/sessions-ja.md                       |   5 +-
 docs-ja/pages/settings-example-ja.md               |   8 +-
 docs-ja/pages/settings-ja.md                       |  14 +-
 docs-ja/pages/settings-reference-ja.md             |  82 ++++--
 docs-ja/pages/ship-command-ja.md                   |   2 +-
 docs-ja/pages/ship-command-troubleshooting-ja.md   |  12 +-
 docs-ja/pages/skills-ja.md                         |  31 +-
 docs-ja/pages/statusline-ja.md                     |  12 +-
 docs-ja/pages/sub-agents-ja.md                     |  24 +-
 docs-ja/pages/terminal-config-ja.md                |   4 +-
 docs-ja/pages/tools-reference-ja.md                |  11 +-
 docs-ja/pages/troubleshoot-install-ja.md           |   3 +-
 docs-ja/pages/troubleshooting-ja.md                |   7 +-
 docs-ja/pages/voice-dictation-ja.md                |   2 +-
 docs-ja/pages/vs-code-ja.md                        |  79 ++++--
 docs-ja/pages/web-quickstart-ja.md                 |   2 +-
 docs-ja/pages/workflows-ja.md                      |   8 +-
 docs-ja/pages/worktrees-ja.md                      |   4 +-
 docs-ja/pages/zero-data-retention-ja.md            |   2 +-
 104 files changed, 1205 insertions(+), 566 deletions(-)
```

<details>
<summary>admin-setup-ja.md</summary>

```diff
diff --git a/docs-ja/pages/admin-setup-ja.md b/docs-ja/pages/admin-setup-ja.md
index 6b896ac..6155261 100644
--- a/docs-ja/pages/admin-setup-ja.md
+++ b/docs-ja/pages/admin-setup-ja.md
@@ -88,5 +88,5 @@ WSL 2 ユーティリティ VM 内のプロセスは、Windows 側のエンド
 ## 適用する内容を決める
 
-管理設定では、ツールのロックダウン、実行のサンドボックス化、MCP サーバーやプラグインソースの制限、実行するフックの制御を行えます。各行は制御対象とそれを動かす設定キーを示しています。
+管理設定を使用すると、ツールのロックダウン、サンドボックス化の有効化、MCP サーバーとプラグインのソースの制限、実行するフックの制御を行えます。各行はコントロールサーフェスと、それを制御する設定キーを示しています。
 
 | 制御 | 内容 | 主な設定 |
@@ -184,5 +184,7 @@ Team または Enterprise プランでは、[Owner](https://code.claude.com/docs
 ## 使用状況の可視性をセットアップする
 
-必要なレポート内容に基づいて監視を選択してください。ダッシュボード、API、支出管理は Claude for Teams または Enterprise プランと Claude Console 組織で異なるため、機能に基づいてレポートを計画する前に「利用可能性」列を確認してください。
+必要なレポート内容に基づいて監視を選択してください。ダッシュボード、API、支出管理は Claude for Teams または Enterprise プランと Claude Console 組織で異なります。
+
+次の表は、各監視機能で得られる内容と、その機能が利用可能な場所を示しています。
 
 | 機能 | 取得内容 | 利用可能性 | 開始場所 |
```

</details>

<!-- UPDATE_LOG_END -->
