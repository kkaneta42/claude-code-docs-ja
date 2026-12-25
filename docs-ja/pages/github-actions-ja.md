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

# Claude Code GitHub Actions

> @claude メンションに応答し、タスクを自動化し、イシューをプルリクエストに変換するために GitHub Actions ワークフロー内で Claude Code を実行します

[Claude Code GitHub Actions](https://github.com/anthropics/claude-code-action) は、リポジトリのワークフロー内で Claude Code を実行する GitHub Action です。プルリクエストまたはイシューコメントで `@claude` とメンションすると、Claude はコードを分析し、変更を実装し、コミットをプッシュします。また、Claude Code GitHub Action にプロンプトを与えて、任意の GitHub イベントで自動的に実行することもできます。イシューをプルリクエストに変換したり、コメントからバグを修正したり、繰り返されるタスクを自動化したりするために使用します。

複数の製品が Claude Code という名前を共有しています。このページは、リポジトリ内のワークフローファイルで設定する `claude-code-action` ワークフロー統合について説明しています。関連製品については、以下を参照してください。

* [Code Review](https://code.claude.com/docs/ja/code-review.md)：ワークフローを記述せずに、すべてのプルリクエストで自動レビュー
* [クラウド上の Claude Code](https://code.claude.com/docs/ja/claude-code-on-the-web.md)：クラウドインフラストラクチャで実行される Claude Code セッション（マシンではなく）
* [Claude Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md)：GitHub Actions 外のカスタム自動化。Claude Code GitHub Action は SDK の上に構築されています
* [GitHub Enterprise Server](https://code.claude.com/docs/ja/github-enterprise-server.md)：自己ホスト型 GitHub での Claude Code

## セットアップ

Claude Code GitHub Action は 2 つの方法のいずれかでセットアップできます。

* **クイックセットアップ**：Claude Code から `/install-github-app` を実行します。認証シークレットとワークフローファイルが自動的にセットアップされます
* **手動セットアップ**：アプリをインストールし、シークレットを追加し、ワークフローファイルをリポジトリにコピーします。Claude Code をローカルで実行しない場合、コマンドが失敗した場合、またはワークフローファイルを完全に制御したい場合は、このパスを使用します

どちらのパスでも、リポジトリへの管理者アクセスが必要です。

### クイックセットアップ

`/install-github-app` は github.com リポジトリでのみ機能します。リポジトリの git リモートが gitlab.com または bitbucket.org にある場合、コマンドは通知を出力して終了し、セットアップを開始しません。GitLab パイプラインから Claude Code を実行するには、[Claude Code GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md) を参照してください。

クイックセットアップでは、ブラウザで Claude GitHub App をインストールし、その後プルリクエストを作成してマージします。

**1. GitHub CLI にサインインする**

[GitHub CLI](https://cli.github.com) をインストールします。まだサインインしていない場合は、シェルで `gh auth login` を実行します。

**2. Claude Code からセットアップを開始する**

シェルで、接続したいリポジトリにて `claude` を実行します。Claude Code のプロンプトで `/install-github-app` を実行します。

セットアップで GitHub CLI の権限不足が報告された場合は、表示されたコマンドを実行してから、もう一度やり直します。

**3. Claude GitHub App をインストールする**

ブラウザで [Claude GitHub App](https://github.com/apps/claude) のページが開いたら、アプリをインストールしてリポジトリへのアクセスを付与します。その後、Claude Code に戻って Enter を押します。

**4. ワークフローを選択する**

**Set up GitHub Actions workflows** を選択します。アプリのインストールのみで停止するには、ワークフローのセットアップを断り、後で `/install-github-app` を再度実行します。

ワークフローの一覧で、どちらか一方だけでよい場合は、`@claude` メンションワークフローまたはプルリクエストレビューワークフローの選択を解除します。

リポジトリに既に `claude.yml` ワークフローファイルがある場合は、ワークフローの一覧の代わりに更新プロンプトが表示されます。既存のファイルを保持するには、**Skip workflow update (configure secrets only)** を選択し、プルリクエストのステップはスキップします。

**5. ワークフロー用の認証情報を選択する**

尋ねられたら、Claude サブスクリプションで長期トークンを作成するか、API キーを貼り付けるかを選択します。Claude Code に既に API キーがある場合は、この質問はスキップされ、そのキーが使用されます。

デフォルトでは、Claude Code は認証情報をリポジトリシークレットとして保存します。API キーの場合は `ANTHROPIC_API_KEY`、サブスクリプショントークンの場合は `CLAUDE_CODE_OAUTH_TOKEN` という名前です。

**6. 変更を確認する**

Claude Code がリポジトリに対する変更予定を一覧表示したら、**Yes, make these changes** を選択します。

**7. プルリクエストを作成してマージする**

Claude Code は、シークレットを使用するよう設定済みのワークフローファイルを含むブランチをプッシュし、作成できる状態のプルリクエストとともに GitHub を開きます。そのプルリクエストを作成してマージすると、ワークフローがオンになります。メンションをテストするには、イシューコメントで `@claude` をタグ付けします。

セットアップを途中で停止するには、Claude Code で Esc を押します。Claude Code は、リポジトリに既に書き込み中の変更を完了し、新しい変更は開始しません。終了メッセージには、プッシュされたブランチや保存されたシークレットなど、リポジトリで既に発生したことがリストされます。

レビューワークフローを選択した場合、Claude は各レビューをプルリクエストに投稿します。Claude は下書きなどの[一部のプルリクエストをスキップします](#run-a-skill)。

v2.1.229 より前に作成されたレビューワークフローファイルを更新するには、以下を追加します。

* [レビュー例](#run-a-skill)のように、`prompt` 行に `--comment`
* 例の `claude_args` 行

> [!NOTE]
>
> * GitHub App をインストールすると、複数の権限を付与します。完全なセットについては [GitHub App 権限](#github-app-permissions) を参照してください
> * クイックセットアップは Claude API と Claude サブスクリプションで機能します。Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry を使用する場合は、[クラウドプロバイダーで Claude Code GitHub Actions を使用する](https://code.claude.com/docs/ja/github-actions-cloud-providers.md) を参照してください

### 手動セットアップ

`/install-github-app` を実行せずに Claude Code GitHub Action を設定するには、アプリをインストールし、シークレットを追加し、ワークフローファイルを自分でコピーします。

**1. Claude GitHub App をインストール**

[Claude GitHub App](https://github.com/apps/claude) をリポジトリにインストールします。Claude Code GitHub Action はアプリの 3 つの権限に依存しています。

* **Contents**：読み取りと書き込み。Claude がリポジトリファイルを変更できるようにするため
* **Issues**：読み取りと書き込み。Claude がイシューに応答できるようにするため
* **Pull requests**：読み取りと書き込み。Claude が PR を作成し、変更をプッシュできるようにするため

インストール中に、他の Claude 機能が使用する権限も付与します。完全なセットについては [GitHub App 権限](#github-app-permissions) を参照してください。

**2. 認証シークレットを追加**

認証方法に応じて、リポジトリに以下のシークレットのいずれかを追加します。GitHub の [GitHub Actions でシークレットを使用する](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions) ガイドを参照してください。

* `ANTHROPIC_API_KEY`：[Claude Console](https://platform.claude.com) からの Claude API キー
* `CLAUDE_CODE_OAUTH_TOKEN`：Claude サブスクリプションで認証する OAuth トークン。Pro、Max、Ultra、Team、Enterprise プランで利用可能。`claude setup-token` をローカルで実行して生成します。[長期トークンを生成する](https://code.claude.com/docs/ja/authentication.md#generate-a-long-lived-token) を参照してください

ワークフローファイルで、シークレットを一致する入力に渡します。API キーの場合は `anthropic_api_key`、OAuth トークンの場合は `claude_code_oauth_token`。

**3. ワークフローファイルをコピー**

[examples/claude.yml](https://github.com/anthropics/claude-code-action/blob/main/examples/claude.yml) をリポジトリの `.github/workflows/` ディレクトリにコピーします。ファイルは単なる例ではなく、動作するワークフローです。コミットされたとおり、Claude はイシューまたはプルリクエストで誰かが `@claude` とメンションするたびに応答し、`ANTHROPIC_API_KEY` シークレットで認証します。代わりに `CLAUDE_CODE_OAUTH_TOKEN` を追加した場合は、ワークフローの `anthropic_api_key` 行を `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}` に変更します。

> [!TIP]
>
> セットアップ後、イシューまたは PR コメントで `@claude` をタグ付けして Claude Code GitHub Action をテストします。

### 組織向けセットアップ

クイックセットアップまたは手動セットアップでは、一度に 1 つのリポジトリを設定します。Claude Code GitHub Action を組織全体に展開するには、次の手順を実行します。

* [Claude GitHub App](https://github.com/apps/claude) を組織レベルで 1 回インストールし、すべてのリポジトリまたは選択したリストを選択します
* 認証シークレットを組織レベルの Actions シークレットとして保存し、各リポジトリが独自のコピーを必要としないようにします
* Claude Code GitHub Action を実行する各リポジトリにワークフローファイルを追加するか、ジョブを [再利用可能なワークフロー](https://docs.github.com/en/actions/using-workflows/reusing-workflows) として 1 回定義し、各リポジトリが呼び出すようにします

リポジトリ間で共有するシークレットには、作成者が組織を離れた後も機能し続ける Claude Console API キーを使用します。たとえば、1 つの [Console ワークスペース](https://platform.claude.com/docs/en/manage-claude/workspaces) にスコープされた [サービスアカウントキー](https://platform.claude.com/docs/en/manage-claude/api-keys#key-types) などです。OAuth トークンは `claude setup-token` を実行した人のサブスクリプションに関連付けられているため、使用は避けてください。

長期シークレットを保存することを完全に回避するには、ワークロード ID フェデレーション経由で認証します。Claude Code GitHub Action はワークフローの GitHub OpenID Connect（OIDC）トークンを Claude Console サービスアカウント経由で Claude API アクセスと交換します。これらの入力を設定します。

* `anthropic_federation_rule_id`：フェデレーションルール ID、`fdrl_...`
* `anthropic_organization_id`：Anthropic 組織 ID
* `anthropic_service_account_id`：サービスアカウント ID、`svac_...`。オプション。Console で作成するフェデレーションルールが既にサービスアカウントをターゲットしているため
* `anthropic_workspace_id`：ワークスペース ID、`wrkspc_...`。フェデレーションルールが単一のワークスペースをターゲットしている場合はオプション

ワークフローに `id-token: write` 権限を付与します。これは Claude Code GitHub Action が独自の `github_token` を渡す場合でもフェデレーション交換に必要です。Console 側の設定については、[Claude Code GitHub Action のセットアップガイド](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md) を参照してください。

セキュリティレビューでのデータ処理と保持に関する質問については、[データ使用](https://code.claude.com/docs/ja/data-usage.md) と [セキュリティ](https://code.claude.com/docs/ja/security.md) を参照してください。

### アンインストール

Claude Code GitHub Action を削除するには、インストールに適用される各セットアップを元に戻します。

* **ワークフローファイル**：`.github/workflows/` から `anthropics/claude-code-action` を使用するワークフローを削除します。クイックセットアップを使用した場合は、`claude.yml` を探し、レビューワークフローを選択した場合は `claude-code-review.yml` を探します。ワークフローが削除されると、Claude Code GitHub Action は実行されなくなります
* **シークレット**：リポジトリから `ANTHROPIC_API_KEY` または `CLAUDE_CODE_OAUTH_TOKEN` シークレットを削除し、[リポジトリ間で共有](#set-up-for-an-organization) した場合は組織レベルの Actions シークレットから削除します。シークレットを削除しても、それが保持していた認証情報は有効なままです。API キーを完全に廃止するには、[Claude Console](https://platform.claude.com) でキーも削除します
* **GitHub App**：リポジトリまたは組織設定の GitHub Apps で Claude GitHub App をアンインストールします。ただし、Code Review や web auto-fix などの別の Claude 機能に使用しない場合のみです

[クラウドプロバイダー](https://code.claude.com/docs/ja/github-actions-cloud-providers.md) を設定した場合は、`AWS_ROLE_TO_ASSUME`、`GCP_*` シークレット、または `AZURE_*` シークレットなどのプロバイダーシークレットも削除し、`APP_ID` と `APP_PRIVATE_KEY` シークレットとともにカスタム GitHub App をアンインストールします。

### GitHub App 権限

[Claude GitHub App](https://github.com/apps/claude) は、Claude Code GitHub Action、[Code Review](https://code.claude.com/docs/ja/code-review.md)、cloud sessions の Claude Code on the web の [プルリクエストの auto-fix](https://code.claude.com/docs/ja/claude-code-on-the-web.md#auto-fix-pull-requests) など、GitHub と統合するすべての Claude 機能で共有されます。GitHub App は、すべての機能をカバーする単一の権限セットを持つため、セットには Claude Code GitHub Action が使用しない権限が含まれます。

アプリをインストールすると、以下の権限を付与します。

| 権限 | アクセス |
| - | - |
| Actions | 読み取りと書き込み |
| Administration | 読み取り |
| Checks | 読み取りと書き込み |
| Contents | 読み取りと書き込み |
| Dependabot alerts | 読み取り |
| Discussions | 読み取りと書き込み |
| Issues | 読み取りと書き込み |
| Members | 読み取り |
| Merge queues | 読み取り |
| Metadata | 読み取り |
| Pull requests | 読み取りと書き込み |
| Repository creation | 読み取りと書き込み |
| Repository hooks | 読み取りと書き込み |
| Statuses | 読み取り |
| Workflows | 読み取りと書き込み |

権限セットは、それを使用する機能よりも先に変更されることもあります。アプリが以前は持っていなかった権限を要求すると、GitHub はアカウントの所有者（組織へのインストールの場合は組織の所有者）に承認を求め、承認されるまでインストールは以前の権限を維持します。たとえば、Actions のアクセスが読み取りから書き込みに変わると、アプリは実行とログを表示するだけでなく、ワークフローを再実行することもできるようになるため、GitHub は所有者にその変更の承認を求めます。

アプリをインストールすると、その完全な権限セットを受け入れます。GitHub では、サブセットを受け入れることはできません。組織が Claude Code GitHub Action が使用する権限のみを必要とする場合は、[Claude Code GitHub Action のセットアップガイド](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md) に従って、Contents、Issues、Pull requests を持つカスタム GitHub App を作成します。カスタムアプリは Claude Code GitHub Action のみをカバーします。Code Review と web auto-fix には公式アプリが必要です。

Claude Code GitHub Action がこれらの権限で何ができるかを制限する方法の詳細については、[セキュリティドキュメント](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md) を参照してください。

## インタラクティブモードと自動化モード

Claude Code GitHub Action はワークフロー設定から実行方法を検出します。

* **インタラクティブモード**：ワークフローが `prompt` 入力を提供しない場合、Claude はトリガーフレーズ（デフォルトは `@claude`）をイシューまたはプルリクエストコメント、プルリクエストレビュー、または新しく開かれたイシューの本文またはタイトルで待機し、そのリクエストに応答します。進捗と結果は、トリガーするイシューまたは PR のコメントとして表示されます。
* **自動化モード**：ワークフローが `prompt` 入力を提供する場合、Claude はメンションを待たずに実行します。ただし、[実行をトリガーできるユーザーのチェック](#who-can-trigger-runs) の対象となります。Claude は、プロンプトが指示し、かつ投稿できるツールを持っている場合、[コードレビューの例](#run-a-skill) のように、イシューまたはプルリクエストに投稿できます。

### 実行をトリガーできるユーザー

両方のモードで、Claude Code GitHub Action はトリガーするアクターに対して 2 つのチェックを実行してから Claude を開始します。どちらかのチェックが拒否すると、実行は失敗します。

* **書き込みアクセス**：イシューおよびプルリクエストイベントで、トリガーするユーザーはリポジトリへの書き込みアクセスを持つ必要があります。書き込みアクセスのない特定のユーザーを許可するには、`allowed_non_write_users` を設定し、独自の `github_token` 入力を渡します。`schedule` トリガーなど、ユーザーが作成しないイベントはこのチェックをスキップします。
* **人間のアクター**：すべてのイベントで、Claude Code GitHub Action は `allowed_bots` にリストされていない限り、ボットアクターを拒否します。これにより、ボットが Claude をループでトリガーするのを防ぎます。このチェックはスケジュール実行にも適用されます。GitHub はこれらを、通常はワークフローの `cron` スケジュールを最後に変更したリポジトリユーザーに属性付けします。そのユーザーがボットの場合は、`allowed_bots` にリストします。

## 使用例

[examples ディレクトリ](https://github.com/anthropics/claude-code-action/tree/main/examples) には、さまざまなシナリオ用の使用可能なワークフローが含まれています。

このページの例は API キー認証を示しています。Claude サブスクリプションで認証する場合は、任意の例の `anthropic_api_key` 行を `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}` に置き換えます。

### @claude メンションに応答

このワークフローは Claude Code GitHub Action をインタラクティブモードで実行するため、イシューまたは PR コメントで誰かが `@claude` とメンションするたびに Claude が応答します。

```yaml theme={null}
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

このワークフローのボイラープレートではない部分：

* `id-token: write`：Claude Code GitHub Action のデフォルト GitHub App 認証に必要
* `actions: read`：Claude が PR の CI 結果を読み取ることができるようにします
* `actions/checkout`：Claude がリポジトリのローカルコピーで作業できるようにします
* `if`：`@claude` とメンションしないコメントでランナーが開始されるのを防ぎます。Claude Code GitHub Action はトリガーフレーズ自体をチェックしてから応答します

ワークフローが配置されたら、リクエストを含むイシューまたは PR コメントで `@claude` とメンションします。

```text wrap theme={null}
@claude implement this feature based on the issue description
@claude how should I implement user authentication for this endpoint?
@claude fix the TypeError in the user dashboard component
```

Claude は同じイシューまたは PR のコメントで応答し、作業中に更新します。

### スキルを実行

`prompt` 入力は、プレーンテキストだけでなく [スキル](https://code.claude.com/docs/ja/skills.md) 呼び出しも受け入れます。

* リポジトリの `.claude/skills/` ディレクトリ内のスキルの場合、`anthropics/claude-code-action` ステップの前に `actions/checkout` を実行してスキルファイルをランナーで利用可能にし、`/skill-name` を `prompt` として渡します。
* [プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)にパッケージされたスキルの場合、`plugin_marketplaces` と `plugins` 入力でプラグインをインストールし、名前空間付きの `/plugin-name:skill-name` を `prompt` として渡します。`plugins` 入力は `plugin-name@marketplace-name` を取ります。マーケットプレイス名はマーケットプレイスのリポジトリ URL ではなく、マーケットプレイス自体のマニフェストから取得されます。

次のワークフローは `code-review` プラグインをインストールし、プルリクエストが開かれた、更新された、レビュー準備完了、または再度開かれたときにそのスキルを実行します。クイックセットアップからのレビューワークフローと同じプラグインを実行します。プロンプト、モデル、トリガーを自分で制御したい場合は、このようなワークフローを使用します。ワークフローファイルを維持せずに自動レビューするには、[Code Review](https://code.claude.com/docs/ja/code-review.md) を参照してください。パブリックリポジトリでは、GitHub はフォークプルリクエストでトリガーされた実行からシークレットを保留するため、レビューは同じリポジトリ内のブランチからのプルリクエストでのみ実行されます。

```yaml theme={null}
name: Code Review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
      issues: read
      id-token: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: "https://github.com/anthropics/claude-plugins-official.git"
          plugins: "code-review@claude-plugins-official"
          prompt: "/code-review:code-review --comment ${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
          claude_args: '--allowedTools "mcp__github_inline_comment__create_inline_comment"'
```

このワークフローの 2 つの行がレビューの場所を制御します。

* **`--comment`**：レビューをプルリクエストに投稿させるには、このフラグを残します。レビューは、Claude が見つけた各問題へのインラインコメントとして、または何も見つからない場合は 1 つの概要コメントとして投稿されます。
* **`claude_args`**：スキル自体の `allowed-tools` frontmatter が同じツールを名前付けしていても、この行を保持します。Claude Code GitHub Action はインラインコメントを投稿する MCP サーバーを開始するのは、`claude_args` の `--allowedTools` がそれを名前付けしている場合のみです。

Claude は下書きおよび閉じられたプルリクエスト、レビューが不要と判断するプルリクエスト（自動化されたものや些細なものなど）、および Claude からのコメントが既にあるプルリクエストをスキップします。

### スケジュールで実行

cron スケジュールで Claude Code GitHub Action を実行するには、`schedule` トリガーと `prompt` 入力を追加します。GitHub はスケジュール済みワークフローをデフォルトブランチからのみ実行し、パブリックリポジトリではリポジトリアクティビティがない状態が 60 日続くとスケジュールを無効にします。

このワークフローは毎日 09:00 UTC にレポートを生成します。Claude が読み取るコミットとイシューを書くすべての人を信頼できる場合は、`with:` の下に `display_report: "true"` を追加すると、実行のサマリーでレポートを確認できます。実行を閲覧できる人は誰でもそのレポートを読むことができます。

```yaml theme={null}
name: Daily Report
on:
  schedule:
    - cron: "0 9 * * *"
jobs:
  report:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      issues: read
      id-token: write
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: "Generate a summary of yesterday's commits and open issues"
          claude_args: |
            --model claude-opus-5-5
            --allowedTools "mcp__github__list_commits,mcp__github__list_issues"
```

ワークフローの `claude_args` 行は [CLI 引数を渡す](#pass-cli-arguments) ことで、モデルを選択し、2 つの GitHub MCP ツールを許可します。Claude はこれらのツールで GitHub API を通じてコミットとイシューを読み取るため、チェックアウトステップを省略できます。

## ベストプラクティス

### CLAUDE.md でプロジェクト標準を定義

リポジトリルートに `CLAUDE.md` ファイルを作成して、コードスタイルガイドライン、レビュー基準、プロジェクト固有のルール、および推奨パターンを定義します。Claude は PR を作成し、リクエストに応答するときにこれらのガイドラインに従います。詳細については、[メモリドキュメント](https://code.claude.com/docs/ja/memory.md) を参照してください。

### 認証情報を保護

> [!WARNING]
>
> API キーまたは OAuth トークンをリポジトリに直接コミットしないでください。常に GitHub Secrets として保存し、ワークフローで参照します。例えば `anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}`。

ワークフローに必要な権限のみを付与し、マージする前に Claude の変更を確認します。

権限と認証を含むセキュリティガイダンスについては、[Claude Code Action セキュリティドキュメント](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md) を参照してください。

### コストを管理

各実行は 2 種類のリソースを消費します。

* **GitHub Actions 分**：Claude Code GitHub Action は GitHub ホストランナーで実行され、GitHub Actions 分を消費します。価格と分の制限については、[GitHub の請求ドキュメント](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions) を参照してください。
* **API トークン**：各インタラクションはプロンプトと応答の長さ、タスクの複雑さ、コードベースのサイズに基づいてトークンを消費します。現在のトークンレートについては、[Claude の価格ページ](https://claude.com/platform/api) を参照してください。OAuth トークンで認証する場合、実行は API 請求ではなく Claude サブスクリプションを使用します。

両方の種類のコストを低下させるには、Claude により明確なコンテキストを提供し、各実行が実行できる作業量を制限します。

* 具体的な `@claude` リクエストを記述して、Claude が完了するのに必要なターン数を減らします
* イシューテンプレートを使用して事前にコンテキストを提供します
* `CLAUDE.md` を簡潔に保ちます。Claude は実行ごとにそれを読み取るため
* `claude_args` で `--max-turns` を設定して反復を制限します
* ワークフローレベルのタイムアウトを設定して暴走ジョブを回避します
* GitHub の並行制御を使用して並列実行を制限します

組織全体での使用追跡については、[分析ダッシュボード](https://code.claude.com/docs/ja/analytics.md) と [監視](https://code.claude.com/docs/ja/monitoring-usage.md) を参照してください。使用量がどのように測定され、請求されるかについては、[コスト](https://code.claude.com/docs/ja/costs.md) を参照してください。

## クラウドプロバイダーを使用

デフォルトでは、Claude Code GitHub Action は API キーまたは OAuth トークンで Claude API を直接呼び出します。代わりに独自のクラウドアカウント経由で推論をルーティングするには、プロバイダーの入力を設定し、[クラウドプロバイダーで Claude Code GitHub Actions を使用する](https://code.claude.com/docs/ja/github-actions-cloud-providers.md) に従います。

* **Amazon Bedrock**：`use_bedrock: "true"`
* **Google Cloud の Agent Platform**：`use_vertex: "true"`
* **Microsoft Foundry**：`use_foundry: "true"`

3 つのプロバイダーすべてで、Claude API キーではなく OIDC ID フェデレーション経由で認証するため、リポジトリに静的クラウド認証情報を保存しません。

## トラブルシューティング

### Claude が @claude コマンドに応答しない

* GitHub App がリポジトリにインストールされていることを確認します
* リポジトリでワークフローが有効になっていることを確認します
* API キーまたは OAuth トークンがリポジトリシークレットに設定されていることを確認します
* コメントに `@claude` が完全な単語として含まれていることを確認します。`/claude` または `@claude-bot` ではなく
* コメントするユーザーがリポジトリへの書き込みアクセスを持つことを確認します。[実行をトリガーできるユーザー](#who-can-trigger-runs) の例外を参照してください

### CI が Claude のコミットで実行されない

* GitHub はデフォルトの `GITHUB_TOKEN` で作成されたコミットでワークフローをトリガーしません。Claude Code GitHub Action に `github_token: ${{ secrets.GITHUB_TOKEN }}` を渡す場合は、Claude GitHub App として認証するようにそれを削除するか、代わりにカスタムアプリトークンを渡します
* CI ワークフローのトリガーに Claude のプッシュが生成するイベント（`push` または `pull_request` など）が含まれていることを確認します

### 認証エラー

* API キーまたは OAuth トークンが有効であることを確認します。ワークフローをデバッグする前に `claude` でローカルでテストします
* Bedrock、Agent Platform、Foundry の場合は、クラウドプロバイダーページの [トラブルシューティングセクション](https://code.claude.com/docs/ja/github-actions-cloud-providers.md#troubleshooting) を参照してください

その他のソリューションについては、Claude Code GitHub Action の [FAQ](https://github.com/anthropics/claude-code-action/blob/main/docs/faq.md) を参照してください。

## 高度な設定

### アクション パラメータ

これらは最も一般的に使用される入力です。各パラメータは `anthropics/claude-code-action` ステップの `with:` キーにマップされます。

| パラメータ | 説明 | 必須 |
| - | - | - |
| `prompt` | Claude への指示。プレーン テキストまたは[スキル](https://code.claude.com/docs/ja/skills.md)呼び出しとして指定します。省略した場合、Claude は[トリガー フレーズ](#interactive-and-automation-modes)に応答します | いいえ |
| `claude_args` | Claude Code に渡される CLI 引数 | いいえ |
| `anthropic_api_key` | Claude API キー | Claude API の場合は必須です。ただし、`claude_code_oauth_token` または[ワークロード ID フェデレーション](#set-up-for-an-organization)を使用する場合は不要です。Bedrock、Agent Platform、または Foundry では不要です。[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway-connect.md#github-actions)の場合は、ステップの `env` ブロックで認証情報を設定します |
| `claude_code_oauth_token` | Claude サブスクリプションで認証するための OAuth トークン。`claude setup-token` で生成されます | いいえ |
| `github_token` | GitHub 操作用のトークン。省略した場合、Claude Code GitHub Action は Claude GitHub App として認証されます | いいえ |
| `plugin_marketplaces` | プラグイン マーケットプレイス Git URL の改行区切りリスト | いいえ |
| `plugins` | 実行前にインストールするプラグイン名の改行区切りリスト | いいえ |
| `settings` | Claude Code 設定。JSON 文字列またはセッティング JSON ファイルへのパス | いいえ |
| `trigger_phrase` | Claude が応答するトリガー フレーズ。デフォルト: `@claude` | いいえ |
| `use_bedrock` | Claude API の代わりに Amazon Bedrock を使用します | いいえ |
| `use_vertex` | Claude API の代わりに Google Cloud の Agent Platform を使用します | いいえ |
| `use_foundry` | Claude API の代わりに Microsoft Foundry を使用します | いいえ |

完全な入力リストについては、Claude Code GitHub Action の[設定リファレンス](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md#inputs)を参照してください。

### CLI 引数を渡す

`claude_args` パラメータは、任意の [Claude Code CLI 引数](https://code.claude.com/docs/ja/cli-reference.md)を受け入れます。

```yaml theme={null}
claude_args: "--max-turns 5 --model claude-sonnet-5 --mcp-config /path/to/config.json"
```

一般的な引数:

* `--max-turns`: 会話ターン数を制限します
* `--model`: 使用するモデル。例えば `claude-sonnet-5`。この引数がない場合、Claude Code は、アカウントの種類とアクションがインストールするバージョンに応じた[デフォルト モデル](https://code.claude.com/docs/ja/model-config.md#default-model-setting)を使用します。このバージョンは最新リリースより古い場合があります
* `--mcp-config`: [MCP 設定](https://code.claude.com/docs/ja/mcp.md)へのパス
* `--allowedTools`: 事前承認するツールのカンマ区切りリスト。`--allowed-tools` エイリアスも機能します
* `--debug`: デバッグ出力を有効にします

設定を通じて組み込みツールを事前承認するには、`settings` 入力に [`permissions.allow` ルール](https://code.claude.com/docs/ja/permissions#permission-rule-syntax)を追加します。

## ベータ版からアップグレード

ワークフローがまだ `anthropics/claude-code-action@beta` を参照している場合は、v1 に更新します。

1. `uses` 行の `@beta` を `@v1` に変更します
2. `mode` 入力を削除します。Claude Code GitHub Action は [モードを自動的に検出](#interactive-and-automation-modes) するようになったため
3. `direct_prompt` を `prompt` に置き換えます
4. `max_turns` や `model` などの CLI オプションを `claude_args` に移動します。`custom_instructions` は同じ名前のフラグを持たず、`--append-system-prompt` になります

完全な入力マッピングと前後の例については、[マイグレーションガイド](https://github.com/anthropics/claude-code-action/blob/main/docs/migration-guide.md) を参照してください。

## 次のステップ

* [クラウドプロバイダーで Claude Code GitHub Actions を使用する](https://code.claude.com/docs/ja/github-actions-cloud-providers.md)：Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry 経由で推論をルーティング
* [設定リファレンス](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md#inputs)：アクション入力の完全なリスト
* [Examples ディレクトリ](https://github.com/anthropics/claude-code-action/tree/main/examples)：より多くのシナリオ用の使用可能なワークフロー
* [Code Review](https://code.claude.com/docs/ja/code-review.md)：ワークフローファイルを維持せずに自動プルリクエストレビュー
