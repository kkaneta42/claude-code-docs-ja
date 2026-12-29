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

# Claude Code と GitHub Enterprise Server

> Claude Code を自社ホストの GitHub Enterprise Server インスタンスに接続して、クラウドセッション、コードレビュー、プラグインマーケットプレイスを利用できます。

> [!NOTE]
>
> GitHub Enterprise Server サポートは Team プランと Enterprise プランで利用できます。

GitHub Enterprise Server（GHES）サポートにより、組織は github.com ではなく自社管理の GitHub インスタンスでホストされているリポジトリで Claude Code を使用できます。Owner が GHES インスタンスを接続すると、開発者はリポジトリごとの設定なしでクラウドセッションを実行し、自動コードレビューを取得できます。インスタンスでホストされているプラグインマーケットプレイスもサポートされており、認証情報の要件は [GHES 上のプラグインマーケットプレイス](#plugin-marketplaces-on-ghes) で説明されているように、サーフェスによって異なります。

github.com 上のリポジトリについては、[クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md) および [Code Review](https://code.claude.com/docs/ja/code-review.md) を参照してください。Claude を独自の CI インフラストラクチャで実行するには、[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) を参照してください。データレジデンシーを備えた GitHub Enterprise Cloud でクラウドセッションを実行するには、Owner に [管理者セットアップ](#admin-setup) の手順に従ってもらい、`acme.ghe.com` などのエンタープライズのホスト名を入力してもらいます。

## GitHub Enterprise Server で動作する機能

以下の表は、Claude Code のどの機能が GHES をサポートしているか、および github.com の動作との違いを示しています。

| 機能 | GHES サポート | 注記 |
| :- | :- | :- |
| クラウドセッション | ✅ サポート | Owner が GHES インスタンスを 1 回接続すると、開発者は `claude --cloud` または [claude.ai/code](https://claude.ai/code) を使用できます |
| Code Review | ✅ サポート | github.com と同じ自動 PR レビュー |
| Claude Security | ✅ サポート | Enterprise プランの公開ベータで [claude.ai/security](https://claude.ai/security) で利用可能 |
| Teleport セッション | ✅ サポート | `--teleport` で Cloud とターミナル間でセッションを移動 |
| プラグインマーケットプレイス | ✅ サポート | 表面によって認証情報の要件が異なります。[GHES 上のプラグインマーケットプレイス](#plugin-marketplaces-on-ghes)を参照してください |
| 貢献度メトリクス | ❌ サポートなし | github.com でホストされているリポジトリが必要です。[分析ダッシュボード](https://code.claude.com/docs/ja/analytics.md)には、GHES リポジトリでの作業に関する使用状況メトリクスが引き続き表示されます |
| GitHub Actions | ✅ サポート | 手動ワークフロー設定が必要。`/install-github-app` は github.com のみ |
| GitHub MCP サーバー | ❌ サポートなし | GitHub MCP サーバーは GHES インスタンスでは動作しません |

## 管理者セットアップ

Owner は GHES インスタンスを Claude Code に 1 回接続します。Claude 組織で Owner または Primary Owner ロールを持ち、GHES インスタンスで GitHub Apps を作成する権限が必要です。

ガイド付きセットアップは GitHub App マニフェストを生成し、GHES インスタンスにリダイレクトしてアプリをワンクリックで作成します。環境がリダイレクトフローをブロックしている場合は、[代替の手動セットアップ](#manual-setup)が利用可能です。

**1. Git プロバイダー設定を開く**

[**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control#github-enterprise) にアクセスして、GitHub Enterprise セクションを見つけます。

**2. ガイド付きセットアップを開始する**

**Connect** をクリックします（すでにインスタンスが接続されている場合は **Add instance** をクリックします）。次に **Set up automatically** を選択します。接続の表示名（最大 20 文字）と GHES ホスト名（例：`github.example.com`）を入力します。GHES インスタンスが自己署名またはプライベートの認証局を使用している場合は、CA 証明書をオプションフィールドに貼り付けます。

**3. GitHub App を作成する**

**Continue to GitHub Enterprise** をクリックします。ブラウザが GHES インスタンスにリダイレクトされ、事前入力されたアプリマニフェストが表示されます。設定を確認して **Create GitHub App** をクリックします。GHES から Claude にリダイレクトされ、アプリ認証情報は自動的に保存されます。

**4. リポジトリにアプリをインストールする**

GHES インスタンスの GitHub App ページから、Claude にアクセスさせたいリポジトリまたは組織にアプリをインストールします。最初はサブセットで開始して、後で追加できます。

**5. Code Review を有効にする**

[**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship#code-review) にアクセスし、GHES リポジトリの [Code Review](https://code.claude.com/docs/ja/code-review-setup.md) を github.com と同じ設定を使用して有効にします。

### GitHub App 権限

マニフェストは GitHub App を以下の権限と webhook イベントで設定します。これらは一緒にクラウドセッション、Code Review、Claude Security、およびプラグインマーケットプレイスをカバーします。

| 権限 | アクセス | 用途 |
| :- | :- | :- |
| Contents | 読み取りと書き込み | リポジトリのクローンとブランチのプッシュ |
| Pull requests | 読み取りと書き込み | PR の作成とレビューコメントの投稿 |
| Issues | 読み取りと書き込み | Issue メンションへの応答 |
| Checks | 読み取りと書き込み | コードレビューチェック実行の投稿 |
| Actions | 読み取り | 自動修正の CI ステータスの読み取り |
| Commit statuses | 読み取り | チェック実行の代わりにコミットステータスを報告するプロバイダーから CI ステータスを読み取る |
| Repository hooks | 読み取りと書き込み | [claude.ai の **Organization settings** にある **Marketplaces** タブまたはページ](https://claude.ai/admin-settings/skills?tab=marketplaces)でマーケットプレイスの **Sync automatically** 設定がオンになっている場合に、プラグインマーケットプレイスリポジトリに webhook を作成する |
| Merge queues | 読み取り | マージキュー内のコミットの読み取りと `merge_group` イベントの受信 |
| Metadata | 読み取り | GitHub がすべてのアプリに必須としている権限 |
| Organization members | 読み取り | github.com の Claude GitHub App と一致させるため。インストールをリンクするときに接続ユーザーの組織ロールを確認するために使用します |

ガイド付きセットアップで作成されたアプリは、`pull_request`、`issue_comment`、`pull_request_review_comment`、`pull_request_review`、`pull_request_review_thread`、`push`、`check_run`、`check_suite`、`status`、`merge_group`、および `release` イベントをサブスクライブします。GHES インスタンスで Merge queues 権限または `merge_group` イベントが提供されていない場合は、[手動セットアップ](#manual-setup)でアプリを作成し、両方を省略します。クラウドセッション、Code Review、Claude Security、およびプラグインマーケットプレイスは、これらがなくても動作します。

### 既存のアプリを更新する

GitHub App に[権限またはイベント](#github-app-permissions)のいずれかが不足している場合は、GHES インスタンスのアプリ設定で追加します。その後、GitHub は各インストールの所有者に新しい権限を承認するよう求め、インストールは承認されるまで古い権限を保持します。

### 手動セットアップ

ガイド付きリダイレクトフローがネットワーク設定によってブロックされている場合は、**Connect** または **Add instance** をクリックし、**Set up automatically** の代わりに **Add manually** を選択します。GHES インスタンスで [上記の権限とイベント](#github-app-permissions) を使用して GitHub App を作成し、フォームに接続詳細を入力します。表示名、GHES ホスト名とオプションのポート、アプリの ID、クライアント ID、クライアントシークレット、webhook シークレット、および秘密鍵です。フォームはオプションのカスタム CA 証明書と読み取りレプリカホスト名も受け入れます。

Claude は接続を保存するときにアプリの webhook URL を生成します。**Add configuration** をクリックした後、接続の **More options** メニューを開き、**Copy webhook URL** を選択して、URL をアプリの webhook 設定に GHES インスタンスで貼り付けます。フォームに入力したのと同じ webhook シークレットを使用します。

### ネットワーク要件

Anthropic ホスト型セッションの場合、GHES インスタンスは Anthropic インフラストラクチャから到達可能である必要があります。これにより Claude はリポジトリをクローンしてレビューコメントを投稿できます。GHES インスタンスがファイアウォールの背後にある場合は、Anthropic の [アウトバウンド IP アドレス](https://platform.claude.com/docs/en/api/ip-addresses#outbound-ip-addresses) を許可リストに登録します。

デフォルトでは、[自己ホスト型環境](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#configure-git) のセッションは代わりにネットワーク内からクローンします。リポジトリピッカーなどのホスト型プリセッションフローは、セッション開始前に Anthropic 側で実行されます。そのため、自己ホスト型セッションの場合でも、GHES インスタンスを Anthropic インフラストラクチャから到達可能な状態に保ってください。

## 開発者ワークフロー

Claude Code は作業ディレクトリの git リモートから GHES ホスト名を自動的に検出します。

GHES インスタンスからリポジトリをクローンします。`github.example.com` とリポジトリパスを GHES ホスト名とリポジトリに置き換えてください。

```bash theme={null}
git clone git@github.example.com:platform/api-service.git
cd api-service
```

次にクラウドセッションを開始します。Claude は git リモートから GHES ホストを検出し、セッションを組織の設定されたインスタンスを通じてルーティングします。

```bash theme={null}
claude --cloud "Add retry logic to the payment webhook handler"
```

セッションは GHES からリポジトリをクローンし、変更をブランチにプッシュバックします。[claude.ai/code](https://claude.ai/code) で進捗を監視します。差分レビュー、自動修正、クラウドのスケジュールタスクを含む完全なクラウドセッションワークフローについては、[クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md) を参照してください。

### セッションをターミナルに Teleport する

クラウドセッションをローカルターミナルに `claude --teleport` でプルします。Teleport は、セッション履歴を読み込む前に、同じ GHES リポジトリのチェックアウトにいることを確認します。詳細については、[teleport 要件](https://code.claude.com/docs/ja/claude-code-on-the-web.md#teleport-requirements) を参照してください。

## GHES 上のプラグインマーケットプレイス

GHES インスタンスでプラグインマーケットプレイスをホストして、組織全体に内部ツールを配布します。マーケットプレイス構造は github.com でホストされているマーケットプレイスと同じですが、マーケットプレイスを追加する場所によってインストール方法が異なり、サーフェス全体で認証情報が異なります。

| サーフェス | インストール方法 | 各ユーザーに必要なもの |
| :- | :- | :- |
| Claude Code CLI とデスクトップ | Claude Code はマシンの既存の git 認証情報を使用してマーケットプレイスリポジトリをクローンします | マシンから GHES ホストへの Git アクセス |
| 管理設定（`extraKnownMarketplaces`） | Claude Code はエントリを登録し、マシンの既存の git 認証情報を使用してリポジトリをクローンします | マシンから GHES ホストへの Git アクセス |
| claude.ai 組織プラグイン設定 | Anthropic のバックエンドが [管理者セットアップ](#admin-setup) の GitHub App を使用してリポジトリをフェッチして同期します | 追加後はユーザーごとに不要です |
| claude.ai ユーザー設定 | Anthropic のバックエンドが送信ユーザーの GitHub Enterprise 接続を使用してリポジトリをフェッチします | [Claude に接続された](#marketplace-add-on-claude-ai-fails-with-a-github-access-error) 独自の GitHub Enterprise アカウント |
| クラウドセッション | クラウドセッションはセッションサンドボックス内でマーケットプレイスをクローンします。サンドボックスは、セッションのリポジトリが同じインスタンス上にある場合にのみ GHES インスタンスに到達でき、git 認証情報はセッションのリポジトリにスコープされます | GHES でホストされているマーケットプレイスには信頼できません。セッションのリポジトリとは異なるホストに到達できず、同じインスタンスのインストールでも失敗する可能性があります。代わりに CLI、管理設定、または claude.ai を使用してください |

claude.ai の組織プラグイン設定で GHES マーケットプレイスを追加するには、次のものが必要です。

* Claude 組織の Owner ロール、または **Libraries** 権限が **Can manage** である Claude Enterprise の [カスタムロール](https://support.claude.com/en/articles/13930452-manage-custom-roles-on-enterprise-plans)
* マーケットプレイスリポジトリへの読み取りアクセス権を持ち、[Claude に接続された](#marketplace-add-on-claude-ai-fails-with-a-github-access-error) 独自の GitHub Enterprise アカウント
* マーケットプレイスリポジトリにインストールされた [GitHub App](#admin-setup)

マーケットプレイスを追加するときは、ソースとして GHES インスタンスを選択します。

### GHES マーケットプレイスを追加

`owner/repo` ショートハンドは常に github.com に解決されます。GHES でホストされているマーケットプレイスの場合は、完全な git URL を使用して、`github.example.com` とリポジトリパスを自分のものに置き換えます。HTTPS URL が推奨されます。

```bash theme={null}
/plugin marketplace add https://github.example.com/platform/claude-plugins.git
```

マシンが既に GHES ホストを信頼している場合、SSH URL が機能します。

```bash theme={null}
/plugin marketplace add git@github.example.com:platform/claude-plugins.git
```

Claude Code は git を非対話的に実行し、マシンの `known_hosts` ファイルにないホストへの SSH 接続を拒否します。git 認証情報ヘルパーを備えた HTTPS URL は `known_hosts` 要件を回避します。

マーケットプレイスの構築の完全なガイドについては、[プラグインマーケットプレイスの作成と配布](https://code.claude.com/docs/ja/plugins/create-marketplace.md) を参照してください。

### 管理設定で GHES マーケットプレイスを事前登録

開発者が手動セットアップなしで GHES マーケットプレイスを利用できるようにするには、[管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) の [`extraKnownMarketplaces` 設定](https://code.claude.com/docs/ja/settings-reference#extraknownmarketplaces) に追加します。`owner/repo` ショートハンドは github.com に解決されるため、完全な git URL を使用してください。SSH クローンは GHES ホストキーを既に信頼していないマシンで失敗するため、HTTPS を優先してください。

この例では、`internal-tools` という名前のマーケットプレイスを登録します。

```json theme={null}
{
  "extraKnownMarketplaces": {
    "internal-tools": {
      "source": {
        "source": "git",
        "url": "https://github.example.com/platform/claude-plugins.git"
      }
    }
  }
}
```

Claude Code は各マシンの既存の git 認証情報を使用してリポジトリをクローンします。マシンに認証情報がない場合、クローンは認証情報を求めることなく失敗し、`/plugin` の **Errors** タブにその理由が表示されます。

### 管理設定で GHES マーケットプレイスをホワイトリストに登録

組織が [管理設定](https://code.claude.com/docs/ja/settings.md) を使用して開発者が追加できるマーケットプレイスを制限している場合は、`hostPattern` ソースタイプを使用して、各リポジトリを列挙することなく GHES インスタンスからすべてのマーケットプレイスを許可します。各プラットフォームのファイルの場所については、[配信メカニズム](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) を参照してください。JSON を `managed-settings.json` ファイルまたは同等の MDM ポリシーに追加します。

```json theme={null}
{
  "strictKnownMarketplaces": [
    {
      "source": "hostPattern",
      "hostPattern": "^github\\.example\\.com$"
    }
  ]
}
```

完全なスキーマについては、[strictKnownMarketplaces](https://code.claude.com/docs/ja/settings-reference.md#strictknownmarketplaces) および [extraKnownMarketplaces](https://code.claude.com/docs/ja/settings-reference.md#extraknownmarketplaces) 設定リファレンスを参照してください。

## 制限事項

いくつかの機能は GHES では github.com と異なる動作をします。[機能表](#what-works-with-github-enterprise-server) はサポートをまとめています。このセクションでは回避策について説明します。

* **`/install-github-app` コマンド**：claude.ai で [管理者セットアップ](#admin-setup) フローに従ってください。GHES で GitHub Actions ワークフローも必要な場合は、[サンプルワークフロー](https://github.com/anthropics/claude-code-action/blob/main/examples/claude.yml) を手動で適応させてください。
* **GitHub MCP サーバー**：自分のマシン上のセッションでは、代わりに GHES ホスト用に設定された `gh` CLI を使用してください。`gh auth login --hostname github.example.com` を実行して認証すると、Claude はそこで `gh` コマンドを使用できます。

## トラブルシューティング

ここでは、GHES でのクローン、マーケットプレイスの追加、接続、セッション開始の失敗に対する対処法を説明します。

### クラウドセッションでリポジトリのクローンに失敗する

クラウドセッションが「Authentication failed while accessing the repository」で停止する場合は、自分の GitHub Enterprise アカウントを接続していない可能性があります。[claude.ai/code](https://claude.ai/code) のリポジトリピッカーから接続し、新しいセッションを開始してください。

`claude --cloud` がクローンエラーで失敗する場合は、Claude 組織の Owner に次の点を確認するよう依頼してください。

* [管理者セットアップ](#admin-setup)が完了しており、その GitHub App が作業中のリポジトリにインストールされていること
* [**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control#github-enterprise) のホスト名が Git リモートのホスト名と一致していること

### マーケットプレイスの追加がポリシーエラーで失敗する

GHES の URL に対して `/plugin marketplace add` がブロックされる場合、組織がマーケットプレイスのソースを制限しています。管理者に依頼して、[管理設定](#allowlist-ghes-marketplaces-in-managed-settings)に GHES ホスト名の `hostPattern` エントリを追加してもらってください。

### claude.ai でのマーケットプレイスの追加が GitHub アクセスエラーで失敗する

ユーザー設定から GHES マーケットプレイスを追加しようとして「Marketplace couldn't be added」のような一般的なエラーで失敗する場合は、まず GitHub Enterprise の接続を確認してください。このエラーは、組織の GHES インスタンスが設定済みで他のユーザーが接続していても、自分の GitHub Enterprise アカウントが Claude に接続されていない場合に表示されます。このダイアログは GitHub Enterprise の接続フローを案内せず、また Browse タブの「Connect to GitHub」オプションは github.com にサインインするものであり、GHES リポジトリへのアクセスは付与されません。

次のいずれかの場所で GitHub Enterprise アカウントを接続してから、マーケットプレイスを再度追加してください。

* **リポジトリピッカー**：[claude.ai/code](https://claude.ai/code) でリポジトリピッカーを開き、GHES インスタンスの接続オプションを選択します。
* **Git providers ページ**：Owner の場合は、[**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control) の GitHub セクションに移動し、**Connect** または **Add organization** ボタンをクリックします。**GitHub instance** ドロップダウンで GHES ホスト名を選択し、**Connect** ボタンをクリックします。

自分のアカウントを接続せずにマーケットプレイスを使用するには、Owner に依頼して[組織のプラグイン設定](#plugin-marketplaces-on-ghes)でマーケットプレイスを追加してもらってください。

claude.ai の他のサーフェスで、GHES マーケットプレイスに対して「Repository not found. If it's private, GitHub access is required」エラーが表示される場合も、通常は同じく接続が不足していることを示しています。上記のいずれかの方法で GitHub Enterprise アカウントを接続してから、再度お試しください。

### GHES インスタンスに到達できない

レビューや Anthropic がホストするクラウドセッションがタイムアウトする場合は、ファイアウォールが Anthropic の[送信元 IP アドレス](https://platform.claude.com/docs/en/api/ip-addresses#outbound-ip-addresses)からの GHES インスタンスへのインバウンド接続を許可していることを確認してください。

[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)のセッションでクローンできない場合は、そのランナーが GHES インスタンスに到達できることを確認してください。リポジトリピッカーやその他のホスト型のセッション開始前フローについては、[ネットワーク要件](#network-requirements)を参照してください。

### 接続テストは成功するが 2 回目のテストが失敗する

GHES 接続をテストすると、2 回目のテストに関する次のいずれかのメッセージが表示されることがあります。2 回目のテストは、Anthropic がホストするクラウドセッションと同じ方法で接続します。

* **`Connection test passed, but a second test failed.`**：インスタンスがファイアウォールの内側にある場合は、Anthropic のすべての[送信元 IP アドレス](https://platform.claude.com/docs/en/api/ip-addresses#outbound-ip-addresses)を許可してください。2 回目のテストは 1 回目とは異なるアドレスを使用することがあるためです。
* **`Connection test passed, but a second test could not run.`**：数分後にもう一度お試しください

再度テストするには、[**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control#github-enterprise) で接続の **More options** メニューを開き、**Test connection** を選択します。

### セッションの開始が `Unable to get organization UUID` で失敗する

Claude Code が認証情報から claude.ai の組織を読み取れませんでした。GitHub Enterprise Server のサポートは Team プランと Enterprise プランに限定されているため、Team または Enterprise 組織のアカウントを使用して `/login` でサインインしてください。原因およびこの状態で表示されるその他のメッセージについては、[Unable to get organization UUID](https://code.claude.com/docs/ja/claude-code-on-the-web.md#unable-to-get-organization-uuid) を参照してください。

## 関連リソース

これらのページは、このガイド全体で参照されている機能をより詳しく説明しています。

* [クラウドで Claude Code を使用](https://code.claude.com/docs/ja/claude-code-on-the-web.md)：クラウドインフラストラクチャで Claude Code セッションを実行
* [Code Review](https://code.claude.com/docs/ja/code-review.md)：自動 PR レビュー
* [プラグインマーケットプレイス](https://code.claude.com/docs/ja/plugins/host-marketplace.md)：プラグインカタログの構築と配布
* [分析](https://code.claude.com/docs/ja/analytics.md)：組織全体での Claude Code の使用状況の追跡
* [管理設定](https://code.claude.com/docs/ja/managed-settings.md)：組織全体のポリシー設定
* [ネットワーク設定](https://code.claude.com/docs/ja/network-config.md)：ファイアウォールと IP ホワイトリストの要件
