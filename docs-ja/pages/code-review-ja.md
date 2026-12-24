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

# Code Review

> Code Review で GitHub のプルリクエストのバグを検出します。Claude が各変更をレビューし、結果を検証して、インラインでコメントします。Team および Enterprise プラン向けです

[Code Review](https://claude.com/product/code-review) を使用すると、Claude が GitHub リポジトリのプルリクエストをレビューします。複数のエージェントが各変更を周囲のコードとあわせて読み込み、ロジックエラー、セキュリティ脆弱性、壊れたエッジケースなどの問題を探します。検証ステップでは、結果を報告する前にコードと照らし合わせて確認します。

結果は該当する行へのインラインコメントとして届き、[重大度](https://code.claude.com/docs/ja/code-review-pull-requests.md#severity-levels)でランク付けされ、プルリクエストにはチェック実行が追加されます。レビュー自体がプルリクエストを承認またはブロックすることはありません。レビュー結果に基づいて誰が承認する必要があるかを設定するには、[Claude Approvals](https://code.claude.com/docs/ja/approvals.md) のポリシーファイルを使用します。

![4 段階のレビューの図。GitHub 上のプルリクエストが、Anthropic インフラストラクチャ上で並行して探索する複数のエージェントに渡されます。検証ステップで偽陽性が除外され、残った結果は重複排除されて重大度でランク付けされ、レビューはインラインコメント、概要、チェック実行を GitHub に投稿します。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/code-review-pipeline.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=536ed72154271e9f16d87ecc91d7d854)

> [!NOTE]
>
> Code Review は AI を使用してコードをレビューするため、バグ、セキュリティ脆弱性、その他の問題を見逃す可能性があります。結果のないレビューは、コードにエラーがないことや安全であることを意味するものではありません。

Code Review をオンにするには、Claude 組織の Owner または [Claude Ship 管理者](https://code.claude.com/docs/ja/claude-ship.md#delegate-claude-ship-administration)が [Code Review のセットアップ](https://code.claude.com/docs/ja/code-review-setup.md)の手順に従います。別の方法でレビューを受けるには、任意のプランで Claude Code セッションから [`/code-review`](https://code.claude.com/docs/ja/code-review-local) を実行するか、[すべてのオプションを比較](#compare-ways-to-get-a-review)してください。

## 利用可能性

Code Review をセットアップする前に、以下の要件を確認してください：

* **プラン**：[Team および Enterprise](https://code.claude.com/docs/ja/feature-availability.md)
* **コードホスト**：GitHub でホストされているリポジトリ。[GitHub Enterprise Server](https://code.claude.com/docs/ja/github-enterprise-server.md) およびデータレジデンシー付きの GitHub Enterprise Cloud を含みます。データレジデンシーの場合は、Owner が [GitHub Enterprise Server の管理者セットアップ](https://code.claude.com/docs/ja/github-enterprise-server.md#admin-setup)の手順に従い、エンタープライズの `ghe.com` ホスト名を入力します。
* **データ保持**：Code Review は、[Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md) が有効になっている組織や [HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md)が適用されている組織では利用できず、Anthropic の Business Associate Agreement（BAA）の対象外です。
* **暗号化キー**：Code Review は、顧客管理の暗号化キー（CMEK）を使用する組織ではまだ利用できません。
* **クラウドプロバイダー**：開発者が Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry を通じて Claude Code を使用している場合でも、これらのいずれかのプランの Claude 組織が必要です

## Code Review のセットアップと使用

目的に応じたページを選んでください：

> [card] [Code Review をセットアップする](https://code.claude.com/docs/ja/code-review-setup.md)
>
> 要件を確認し、Claude GitHub App をインストールして、リポジトリ、レビューレベル、レビューを実行するタイミングを選択します

> [card] [Code Review をカスタマイズする](https://code.claude.com/docs/ja/code-review-customize.md)
>
> リポジトリ内の `REVIEW.md` と `CLAUDE.md` ファイルで、指摘される内容を調整します

> [card] [プルリクエストでレビューを読み、リクエストする](https://code.claude.com/docs/ja/code-review-pull-requests.md)
>
> 結果とその重大度を読み、コメントで再度レビューをリクエストします

> [card] [Code Review のトラブルシューティング](https://code.claude.com/docs/ja/code-review-troubleshooting.md)
>
> 開始されなかったレビュー、失敗したレビュー、予算のためにスキップされたレビューを修正します

> [card] [Code Review のコストと使用状況](https://code.claude.com/docs/ja/code-review-costs.md)
>
> レビューの課金方法の確認、支出の見積もり、月間支出上限の設定、レビューアクティビティの追跡を行います

## レビューの仕組み

デフォルトでは、Code Review は正確性、つまり本番環境を壊すようなバグに焦点を当てています。指摘する内容を変更するには、リポジトリに[ガイダンスファイルを追加](https://code.claude.com/docs/ja/code-review-customize.md)します。

レビューは Anthropic インフラストラクチャ上で 4 つの段階で実行されます：

1. **検出**：複数のエージェントが差分と周囲のコードを並行して検査します。
2. **検証**：検証ステップが候補となる結果をコードと照らし合わせて確認し、偽陽性を除外します。
3. **ランク付け**：残った結果は重複排除され、重大度でランク付けされます。
4. **投稿**：レビューがプルリクエストに結果を投稿します。

各レビューはプルリクエストに以下を残します：

* **検出結果**: 該当する行へのインラインコメントと、レビュー本文内のサマリー
* **チェック実行**：**Claude Code Review** という名前で、結果はその[詳細](https://code.claude.com/docs/ja/code-review-pull-requests.md#check-run-output)に一覧表示されます
* **結果の代わりのメモ**：チェック実行のタイトルが **Code review found no issues** となる場合に投稿されます

Code Review はレビューを実行する Claude モデルを選択し、その管理者設定にモデルの選択肢はありません。レビューの徹底度を上げたり下げたりするには、[レビューレベル](#review-levels)を変更します。

Code Review をオンにした後、Owner は各リポジトリの[レビューを実行するタイミング](https://code.claude.com/docs/ja/code-review-setup.md#set-when-reviews-run)の設定を変更できます。どのオプションが設定されていても、リポジトリへの書き込みアクセス権を持つユーザーは、プルリクエストに `@claude review` とコメントして[レビューを開始](https://code.claude.com/docs/ja/code-review-pull-requests.md#comment-commands)できます。

### レビューレベル

レビューレベルは各レビューの徹底度を設定し、徹底したレビューほどコストが高くなります：

* **Quick**：軽めのチェックです。最も速く、コストも最も低いレベルです。
* **Standard**：深さ、速度、コストのバランスが取れています。デフォルトのレベルです。
* **Deep**：最も徹底したチェックです。最も時間がかかり、コストも最も高くなります。

Owner または Claude Ship 管理者は[組織に対して 1 つのレベルを選択](https://code.claude.com/docs/ja/code-review-setup.md#set-the-default-review-level)します。個々のリポジトリについてはそれを上書きできます。たとえば、日常的なコードベースには Quick、重要なコードベースには Deep を設定できます。各レビューのコストを左右するその他の要因については、[Code Review のコストと使用量](https://code.claude.com/docs/ja/code-review-costs.md)を参照してください。

### レビューがアクセスできるもの

レビューは、Owner または Claude Ship 管理者が[セットアップ中にインストール](https://code.claude.com/docs/ja/code-review-setup.md#turn-on-code-review)した Claude GitHub App を通じてリポジトリにアクセスします：

* **実行場所**：Anthropic インフラストラクチャ上のマネージド環境です。レビューは[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)では実行されません。
* **読み書きするもの**：レビュー内ではリポジトリへのアクセスは読み取り専用で、レビューがコミットをプッシュすることはありません。プルリクエスト上では、コメントと[チェック実行](https://code.claude.com/docs/ja/code-review-pull-requests.md#check-run-output)を投稿し、自身の以前のコメントスレッドを解決し、コメントコマンドに 👀 でリアクションできます。アプリ自体は、他の Claude 機能と共有する[より広い権限セット](https://code.claude.com/docs/ja/github-actions.md#github-app-permissions)を持っています。
* **コードの検査方法**：レビューは差分と周囲のコードを読むことで行われ、コードをビルドしたり実行したりはしません。

### レビューを制御する人

* **開始できる人**：レビューが自動で実行される設定では、プルリクエストを開くかプッシュするとレビューが開始されます。[ただしドラフトとフォークは除きます](https://code.claude.com/docs/ja/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks)。一部のプッシュの後は、Code Review は代わりに[以前の結果を保持](https://code.claude.com/docs/ja/code-review-pull-requests.md#when-a-push-keeps-the-earlier-result)します。[コメントコマンド](https://code.claude.com/docs/ja/code-review-pull-requests.md#comment-commands)でレビューを開始できるのは、リポジトリへの書き込みアクセス権を持つユーザーのみです。
* **従う指示**：ベースブランチまたはデフォルトブランチの `REVIEW.md` で、[プルリクエスト自体の変更からは決して読み取りません](https://code.claude.com/docs/ja/code-review-customize.md#which-branch-review-md-is-read-from)。

## レビューを受ける方法の比較

次の表は、レビューを受ける方法を、レビューを開始するもの、実行場所、利用できるユーザーの観点で比較したものです：

| オプション | レビューを開始するもの | 実行場所 | 利用できるユーザー |
| :- | :- | :- | :- |
| [Code Review](#how-reviews-work) | リポジトリの設定に応じたプルリクエストのアクティビティ、または `@claude review` コメント | Anthropic インフラストラクチャ | GitHub リポジトリを持つ Team または Enterprise プランの組織（Owner または Claude Ship 管理者がオンにした後） |
| [`/code-review`](https://code.claude.com/docs/ja/code-review-local) | ユーザーがブランチでコマンドを実行 | ユーザーの Claude Code セッション | すべてのプランの誰でも |
| [Ultrareview](https://code.claude.com/docs/ja/ultrareview.md) | ユーザーが Claude Code から開始 | クラウドサンドボックス | claude.ai アカウントでのサインインが必要です。利用可能な範囲については [Ultrareview](https://code.claude.com/docs/ja/ultrareview.md) を参照してください |
| [GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) または [GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md) を使用した独自の CI での Claude | すべてのプルリクエストやマージリクエストなど、パイプラインのイベント | 独自の CI ランナー | GitHub または GitLab 上で、Claude API キーまたはクラウドプロバイダーの認証情報を持つ誰でも |
| [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)または[スキル](https://code.claude.com/docs/ja/skills.md)としての独自のレビュアー | セッション中にユーザーまたは Claude が呼び出す | Claude Code を実行する場所 | それを作成した誰でも |

## 関連リソース

* [GitHub Enterprise Server](https://code.claude.com/docs/ja/github-enterprise-server.md)：セルフホストの GitHub インスタンスで Code Review を使用する
* [GitHub App 権限](https://code.claude.com/docs/ja/github-actions.md#github-app-permissions)：Claude GitHub App が要求する権限の完全なセット
* [How Anthropic secures its AI-native software development lifecycle](https://claude.com/blog/how-anthropic-secures-its-ai-native-software-development-lifecycle)：自動レビューが Anthropic のセキュアな開発プロセスの 1 つのレイヤーとしてどのように適合するか
