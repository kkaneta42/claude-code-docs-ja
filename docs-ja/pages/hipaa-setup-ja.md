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

# HIPAA 対応組織向けに Claude Code をセットアップする

> クラウドセッション、スケジュールタスク、Remote Control を含む統合 HIPAA 設定のもとで Claude Code を実行できるよう、コンピューターと組織の設定を準備します。

統合 HIPAA 設定は、Claude Enterprise プランの組織設定です。保護対象保健情報（PHI）を扱い、Anthropic と事業提携契約（BAA）を締結している組織を対象としています。この設定には、チャット、Claude Code（ローカルモード）、Cowork（ローカルモード）、統合 Claude、Claude Code のクラウドセッション、クラウドで実行されるスケジュールタスク、Remote Control が含まれます。また、これらの製品の機能を制限します。

統合 HIPAA 設定を適用しても、クラウドセッション、クラウドのスケジュールタスク、Remote Control はオンになりません。BAA がクラウドセッション、クラウドのスケジュールタスク、Remote Control を対象とするのは、統合 HIPAA 設定が適用され、かつ Owner がその機能をオンにした後に限られます。

組織によっては、統合設定の代わりに次のいずれかが適用されている場合があります。

* **[以前の HIPAA 設定](https://support.claude.com/en/articles/17318731#h_0661d987dc)**（Claude Code（ローカルモード）と Cowork（ローカルモード）向け）：この設定では、クラウドセッション、クラウドのスケジュールタスク、Remote Control は利用できません
* **[チャットのみで HIPAA が有効](https://support.claude.com/en/articles/17318731#h_8fa7e371d8)**：Claude Code と Cowork には HIPAA 設定が適用されていません。BAA が Claude Code に適用される条件については、[医療コンプライアンス（BAA）](https://code.claude.com/docs/ja/legal-and-compliance.md#healthcare-compliance-baa)を参照してください。

統合設定が適用されているかどうかを確認するには、[適用されている設定を確認する](#check-which-configuration-is-applied)を参照してください。このページでは、「HIPAA 設定」は統合設定または以前の設定を指します。

> [!NOTE]
>
> 「（ローカルモード）」とは、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)ではなくローカルセッションを意味します。ローカルセッションは次のいずれかで実行されます。
>
> * ターミナルの Claude Code
> * Claude Desktop の Code タブの Claude Code
> * Claude Desktop の Cowork
>
> VS Code および JetBrains 向けの Claude Code 拡張機能は（ローカルモード）には含まれません。HIPAA 設定が適用された後も引き続き動作しますが、BAA の対象外です。対象サービス（Eligible Services）の完全な一覧については、[実装ガイド](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6\&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide)を参照してください。

このページは、開発者のコンピューターを準備する IT 管理者またはセキュリティ管理者と、クラウド機能をオンにする Owner を対象としています。設定自体は、Claude 組織の Primary Owner が適用します。[Unified Claude Coverage for HIPAA customers](https://support.claude.com/en/articles/17318731) では、BAA に含まれる内容、オフになる設定、設定の適用方法を説明しています。

組織のメンバーが Cowork も使用している場合は、[HIPAA 対応組織向けに Cowork（ローカルモード）をセットアップする](https://claude.com/docs/cowork/hipaa-setup)の手順にも従ってください。

次の表は、セットアップの各作業をいつ行うかを示しています。

| 時期 | 行うこと |
| :- | :- |
| 設定が適用される前 | [コンピューターを準備します](#prepare-computers-before-the-hipaa-configuration-is-applied)。まず[ローカルの作業をバックアップ](#back-up-local-work)します。[統合設定の適用によって変わること](#what-applying-the-unified-configuration-changes)を読んでください |
| 適用後 | [コンピューターで設定を確認し](#confirm-the-configuration-on-a-computer)、その後[どのクラウド機能がオンのままかを確認します](#what-applying-the-unified-configuration-changes) |
| 適用から 1 時間以上経過後 | 組織で使用する予定がある場合は、[クラウドセッションと Remote Control をオンにします](#turn-on-cloud-sessions-and-remote-control) |
| 継続的に | [ローカルセッションデータを管理します](#manage-local-session-data)。メンバーに Claude Code へのアクセス権を付与する前に、[ローカルの作業をバックアップしてもらいます](#back-up-local-work) |

## HIPAA 設定が適用される前にコンピューターを準備する

このセクションの作業から始め、設定が適用される前に完了しておくことをお勧めします。

### ローカルの作業をバックアップする

[管理設定をデプロイする](#deploy-managed-settings)前に、開発者に[ローカルの作業](#manage-local-session-data)をバックアップするよう依頼してください。設定が適用されると、開発者のコンピューターでは、30 日間、または管理者や開発者が設定したクリーンアップ期間にわたって使われていない作業が完全に削除される場合があります。対象には、Code タブのセッション、Cowork（ローカルモード）のタスク、Claude Code のトランスクリプトとプロンプト履歴が含まれます。この削除は、次にアプリを開いてから数分以内に始まることがあります。

組織ですでに以前の（ローカルモードの）設定を使用している場合、統合された設定に移行してもローカルの作業は削除されません。開発者のコンピューターですでに実行されているクリーンアップはそのまま継続されます。

> [!WARNING]
>
> HIPAA 設定が適用されている場合は、メンバーに Claude Code へのアクセス権を付与する前に、ローカルの作業をバックアップするよう依頼してください。これには、メンバーを **Chat** シートから **Chat + Claude Code** シートに移行する場合も含まれます。その後、メンバーのコンピューターでは、30 日間、または設定されたクリーンアップ期間にわたって使われていない作業が完全に削除される場合があります。

### 開発者のサインイン方法と接続方法を確認する

HIPAA 設定が有効になるのは、開発者が Claude Enterprise アカウントでサインインし、Claude Code が Claude API に直接接続しているセッションのみです。それ以外の接続でも開発者は Claude Code を引き続き使用できますが、[HIPAA 設定](#what-developers-see-in-claude-code)は適用されません。

次の表は、どの接続が対象となるかを示しています。「いいえ」の行のセッションが BAA の対象となるかどうかについては、[Unified Claude Coverage for HIPAA customers](https://support.claude.com/en/articles/17318731) を参照してください。

| Claude Code の接続方法 | HIPAA 設定の対象 |
| :- | :- |
| Claude Enterprise アカウントで Claude API に直接接続 | はい |
| Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、Claude Platform on AWS、または [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway) | いいえ |
| [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)またはその他のカスタム `ANTHROPIC_BASE_URL` | いいえ |
| Claude Enterprise のサインインがないコンピューター上での `ANTHROPIC_AUTH_TOKEN` または `apiKeyHelper` | いいえ |
| Claude Console の API キーまたは[フェデレーション認証情報](https://code.claude.com/docs/ja/authentication.md#anthropic-profiles-and-federation-credentials) | いいえ。これらのセッションは Claude Console 組織に属し、独自の契約と設定を持ちます |

#### コンピューターの接続方法を確認する

コンピューターでターミナルを開き、`claude` を実行して、プロンプトで `/status` と入力します。**Status** タブには次の行が表示されます。

| 行 | 表示される条件 |
| :- | :- |
| `Login method` と `Organization` | セッションが claude.ai アカウントでサインインしている場合。Claude Enterprise アカウントの場合、`Login method` は `Claude Enterprise account` となり、`Organization` には組織が表示されます |
| `API provider` | セッションがクラウドプロバイダーまたは Claude apps ゲートウェイを使用している場合のみ |
| `Anthropic base URL` | `ANTHROPIC_BASE_URL` が設定されている場合のみ |

コンピューターが HIPAA 設定の対象外の接続を使用している場合は、[管理設定](#deploy-managed-settings)を使用して、クラウドプロバイダー、ゲートウェイ、および `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、`apiKeyHelper` で設定された認証情報をブロックできます。

### Claude Code と Claude Desktop を更新する

HIPAA 設定には、Claude Code v2.1.285 以降と Claude Desktop v2.19675.0 以降が必要です。組織でターミナルと [Claude Desktop アプリ](https://code.claude.com/docs/ja/desktop.md)の両方を使用している場合は、両方を更新してください。

インストールされている Claude Code のバージョンを確認するには、ターミナルで次のコマンドを実行します。Bash、Zsh、PowerShell で共通です。

```bash theme={null}
claude --version
```

サポートされているインストールでは、`2.1.285 (Claude Code)` またはそれ以上の番号が出力されます。

インストールされている Claude Desktop のバージョンを確認するには、[バージョンを確認する](https://code.claude.com/docs/ja/desktop.md#check-your-version)を参照してください。

#### 古いバージョンで開発者に表示される内容

HIPAA 設定が適用された組織では、Anthropic のサーバーは最小バージョンより古いバージョンからのリクエストを拒否します。Anthropic は最小バージョンを随時引き上げます。

| アプリ | 古いバージョンで開発者に表示される内容 |
| :- | :- |
| Claude Code | 各リクエストが [`API Error`](https://code.claude.com/docs/ja/errors#claude-code-does-not-support-this-model) で失敗し、最小バージョンと開発者が使用しているバージョンが示されます |
| Claude Desktop | **Update required** ダイアログが表示され、**Code** タブを引き続き使用するには Claude Desktop を更新するよう開発者に求めます |

開発者がサポートされているバージョンを使い続けるようにするには、[Claude Code を最新の状態に保ちます](https://code.claude.com/docs/ja/setup.md#update-claude-code)。Claude Desktop については、[Claude Desktop を更新する](https://claude.com/docs/cowork/hipaa-setup#update-claude-desktop)を参照してください。

### ネットワークアクセスを許可する

この表のホストを、プロキシとファイアウォールでポート 443 の HTTPS 経由で許可してください。個別のパスではなく、ホスト全体を許可します。

| ホスト | 用途 |
| :- | :- |
| `api.anthropic.com` | Claude API リクエスト、テレメトリ、および HIPAA 設定がオンであることを Claude Code に伝える組織ポリシー |
| `claude.ai`、`claude.com`、`platform.claude.com` | サインインとトークンの更新 |
| `sso.claude.com` | 組織でシングルサインオンを使用している場合のサインイン |
| `downloads.claude.ai` | ネイティブインストーラーとその更新 |
| `mcp-proxy.anthropic.com` | [claude.ai のコネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai) |

この表は、ターミナルで Claude Code のネイティブインストールがサインイン、実行、更新に必要とするホストを示しています。その他のホストは次のページに記載されています。

* **その他のインストール方法とオプション機能**：[ネットワークアクセス要件](https://code.claude.com/docs/ja/network-config.md#network-access-requirements)には、npm と Homebrew のインストールが更新を確認するホストや、プラグインのインストールなどの機能で使用されるホストが記載されています
* **Code タブと Cowork**：[Desktop のネットワークアクセス要件](https://code.claude.com/docs/ja/desktop.md#network-access-requirements)には、Claude Desktop が追加で必要とするホストが記載されています
* **TLS を検査するプロキシ**：[カスタム CA 証明書](https://code.claude.com/docs/ja/network-config.md#custom-ca-certificates)では、プロキシの証明書を信頼する方法を説明しています

企業の HTTPS プロキシを経由するセッションも、プロキシが表のホストに到達できる限り、HIPAA 設定の対象となります。

Claude Code は、起動時と、セッションが使用されている間は約 1 時間ごとに `api.anthropic.com` から組織のポリシーを取得することで、組織に HIPAA 設定が適用されていることを認識します。ポリシーは、組織の HIPAA ステータスと、それに伴う機能制限の記録です。

特定のコンピューターがポリシーを取得したかどうかを確認するには、[コンピューター上で設定を確認する](#confirm-the-configuration-on-a-computer)を参照してください。

### 管理設定をデプロイする

[管理設定](https://code.claude.com/docs/ja/managed-settings.md)を使用すると、開発者を Claude Enterprise アカウントでのサインインに誘導し、クラウドプロバイダーとゲートウェイをブロックし、すべてのコンピューターがローカルセッションデータを保持する日数を設定できます。これらの設定は、HIPAA 設定が有効かどうかにかかわらず適用されます。

このセクションの設定は、出発点としてお勧めするサンプルです。自組織の環境に何が必要かを判断し、その設定がそれらの要件を満たしていることを確認する責任は組織にあります。

次のサンプルでは、組織がデプロイする[管理設定](https://code.claude.com/docs/ja/managed-settings.md#choose-a-delivery-mechanism)に追加できる 4 つのキーを設定しています。

```json theme={null}
{
  "forceLoginMethod": "claudeai",
  "forceLoginOrgUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "allowedProviders": ["anthropic"],
  "cleanupPeriodDays": 30
}
```

サンドボックス化、ネットワーク許可リスト、認証情報の保護、ローカルデータの保持を含むより完全な `managed-settings.json` については、[設定例リポジトリ](https://github.com/anthropics/claude-code/tree/main/examples/settings)の `settings-hipaa.json` と `README-hipaa.md` を参照してください。

開発者がクラウドセッションを実行する場合は、Owner に[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)でポリシーを設定してもらってください。コンピューターにデプロイした管理設定はクラウドセッションには適用されないためです。管理設定ファイルのキーを含めてください。

#### 各キーの役割

次の表は、各キーに設定する値と、それに対して Claude Code が適用する内容を示しています。

| キー | 設定値 | Claude Code が適用する内容 |
| :- | :- | :- |
| [`forceLoginMethod`](https://code.claude.com/docs/ja/settings-reference#forceloginmethod) | `"claudeai"` | Claude Code は開発者を Claude Console ではなく claude.ai のサインインに誘導します |
| [`forceLoginOrgUUID`](https://code.claude.com/docs/ja/settings-reference#forceloginorguuid) | 組織 ID。[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が [claude.ai の管理設定](https://claude.ai/admin-settings/organization)からコピーできます | claude.ai のサインインが別の組織に属している場合、Claude Code は起動時に終了します |
| [`allowedProviders`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) | `["anthropic"]` | Claude Code はクラウドプロバイダーまたはゲートウェイ上での起動を拒否します |
| [`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) | 記録管理ポリシーでコンピューターがセッションデータを保持できる日数 | すべてのコンピューターが同じ日数の経過後に古いセッションデータを削除します |

> [!WARNING]
>
> デプロイする前に `forceLoginOrgUUID` の値を確認してください。組織 ID と一致しない場合、claude.ai アカウントでサインインするすべての開発者に対して Claude Code が起動時に終了します。

HIPAA 設定は `cleanupPeriodDays` を制限しないため、開発者は自分の設定でこの値を引き上げることができます。管理設定でこれを設定すると、Claude Code は開発者の値を無視します。

`forceLoginMethod` または `forceLoginOrgUUID` が設定されている場合、Claude Code は `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、`apiKeyHelper` で認証するセッションも拒否します。

#### 設定が読み込まれたことを確認する

設定が適用されたコンピューターで `claude` を実行し、Claude Enterprise アカウントでサインインして、`/status` と入力します。`Setting sources` 行には `Enterprise managed settings` と、その後に `(file)` などの括弧付きのソースが表示され、`Allowed providers` 行には `Anthropic API (managed allowedProviders)` と表示されます。`Setting sources` に表示されない場合や、`Allowed providers` 行がない場合は、[ポリシーが適用されていることを確認する](https://code.claude.com/docs/ja/managed-settings.md#check-that-a-policy-is-in-force)を参照してください。

#### 管理設定のキーでブロックされないセッション

これらのキーをデプロイしても、一部のセッションは HIPAA 設定なしで実行される可能性があります。

* **Claude Console のサインインとフェデレーション認証情報**：`forceLoginOrgUUID` は claude.ai のサインインのみを確認します。[ログインを組織に制限する](https://code.claude.com/docs/ja/authentication.md#restrict-login-to-your-organization)には、サインイン方法と認証情報ごとに Claude Code が確認する内容が記載されています。
* **サーバー管理設定**：組織で[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)も使用している場合は、Owner に同じキーをそこにも追加してもらってください。どのソースが適用されるかについては、[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)で説明しています。
* **v2.1.285 より古いバージョン**：これらのバージョンは `allowedProviders` を無視するため、クラウドプロバイダーやゲートウェイ上で起動できてしまいます。v2.1.163 から v2.1.284 までのバージョンで起動を拒否させるには、[サンプルのキー](#deploy-managed-settings)と同じ管理設定に、`"2.1.285"` を設定した [`requiredMinimumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredminimumversion) を追加できます。v2.1.163 より前のバージョンは `allowedProviders` だけでなく `requiredMinimumVersion` も無視するため、[それらのコンピューターを更新してください](#update-claude-code-and-claude-desktop)。

HIPAA 設定なしで実行されるセッションが BAA の対象となるかどうかについては、[Unified Claude Coverage for HIPAA customers](https://support.claude.com/en/articles/17318731) を参照してください。

### Claude Desktop のサインインを制限する

開発者が Claude Desktop の Code タブを使用する場合は、[サインインを組織に制限する](https://code.claude.com/docs/ja/desktop.md#restrict-sign-in-to-your-organization)の説明に従って、Claude Desktop のポリシーにも `forceLoginOrgUUID` を設定してください。Claude Code の管理設定でのみ設定した場合、Claude Desktop ですでに Claude API キーまたは Claude Console アカウントを使用している開発者は、それを使って Code タブのセッションを引き続き実行できます。

## コンピューター上で設定を確認する

組織に設定が適用された後、管理対象のコンピューター 1 台でこの確認を行ってください。

この確認はローカルセッションのみを対象とし、以前の（ローカルモードの）設定でも統合された設定でも同じ結果が表示されます。統合された設定が適用されているかどうかを確認するには、[適用されている設定を確認する](#check-which-configuration-is-applied)を参照してください。

**1. Claude Code を再起動する**

実行中のセッションを終了し、ターミナルを開いて `claude` を実行します。使用中の実行中セッションは、再起動しなくても約 1 時間以内に設定を取得します。再起動すると、Claude Code はすぐに設定を取得します。

**2. 起動時の通知を確認する**

Claude Code の起動時に `Per your organization's policy, some features are limited · /status for details` と表示されることを確認します。

**3. フッターを確認する**

プロンプトの下にあるフッターの右側に `HIPAA configured` タグが表示されることを確認します。v2.1.286 より前は、タグは `HIPAA` と表示されていました。

**4. /status を実行する**

プロンプトで `/status` と入力します。**Status** タブの `Organization configuration` 行に `HIPAA` が表示されていることを確認します。

**5. Claude Desktop を確認する**

HIPAA 設定を適用すると、組織で Code タブがオフになる場合があります。開発者が Code タブを使用している場合は、Owner に依頼して [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code) の **Desktop** トグルがオンになっていることを確認してもらってください。Cowork については、[Claude Desktop で HIPAA 設定を確認する](https://claude.com/docs/cowork/hipaa-setup#confirm-the-hipaa-configuration-in-claude-desktop)を参照してください。

Claude Desktop を再読み込みするか、再度サインインします。タイトルバーに **HIPAA configured** ラベルが表示されることを確認します。Mac では、サイドバーを開くと表示されます。

`/status` に `HIPAA` が表示されない場合は、次の原因を順に確認してください。

1. **アカウントまたは接続が誤っている**：`/status` の `Organization` 行に組織が表示され、`API provider` 行や `Anthropic base URL` 行が表示されていないことを確認します。設定の対象外となるサインイン方法と接続方法は、[開発者のサインイン方法と接続方法を確認する](#check-how-developers-sign-in-and-connect)に記載されています。
2. **ポリシーの取得がブロックされている**：`/status` で `Organization policy` 行を探します。この行に原因が示されます。セッション外では `claude doctor` を実行して同じ行を確認します。この行には、Claude Code がポリシーをどこから読み込んだか、またはポリシーが読み込まれなかった理由が示されます。プロキシで `api.anthropic.com` を許可してから、Claude Code を再起動してください。
3. **設定がまだ適用されていない**：Primary Owner に設定を適用したかどうかを確認してください。

## HIPAA 設定下でのクラウドセッションと Remote Control

統合 HIPAA 設定が組織に適用された後、Owner はクラウドセッション、クラウドのスケジュールタスク、Remote Control をオンにできます。

### 適用されている設定を確認する

統合設定が適用されているかどうかを確認するには、[Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) に [**Organization settings > Data and privacy**](https://claude.ai/admin-settings/data-privacy-controls) を開いてもらい、**HIPAA configuration** 行の下を確認します。

* **チェックマークがあり、ボタンのない Unified HIPAA configuration 行**：適用済みです。
* **タイトルが HIPAA configuration で終わり、Apply ボタンのある行**：まだ適用されていません。適用できるのは Primary Owner のみで、元に戻すことはできません。Primary Owner に対してボタンがグレー表示になっている場合は、ボタンにカーソルを合わせて理由を確認してもらってください。
* **Apply HIPAA configuration とだけ表示されたボタン**：統合設定は適用されておらず、ボタンをクリックしても統合設定は適用されません。Anthropic のアカウントチームに連絡してください。アカウントチームがない場合は [Anthropic Support](https://support.claude.com) に連絡してください。
* **上記のいずれでもない場合**：適用されているかどうかをアカウントチームまたは Anthropic Support に問い合わせてください。

### 統合設定の適用によって変わること

設定を適用すると、クラウドセッション、クラウドのスケジュールタスク、Remote Control がオフになることがあります。すでにオンでメンバーが利用可能だったものはオンのままになる場合があります。適用後に 3 つのトグルすべてを確認し、ポリシーで許可されていないものはオフにしてください。

* **Cloud sessions** と **Remote Control**：[**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code)
* **Scheduled tasks**：[**Organization settings > Capabilities > Automation**](https://claude.ai/admin-settings/capabilities)

設定を適用すると、GitHub とネットワークアクセスも変わります。

* **GitHub**：[**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) で組み込みの GitHub 連携がオフになるため、開発者は github.com アカウントを接続できなくなります。クラウドセッションとクラウドのスケジュールタスクは、設定の適用前に開発者が接続したアカウントを使用して、引き続きクローンとフェッチを行えます。また、[Claude GitHub App](https://github.com/apps/claude) がアクセス権を持っている場合は、組織の[リンクされた GitHub アカウント](https://code.claude.com/docs/ja/admin-setup.md#connected-github-accounts)内の非公開リポジトリにプッシュすることもできます。
* **ネットワークエグレス**：ネットワークエグレスは、Owner がその規約に同意し、その同意が記録されている場合を除き、オフになります。オンのままの場合は、個人環境のセッションがそれらを使用するため、[**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities) の **Allow network egress** の下にある行を確認してください。

設定の適用前、または適用直後に開始されたセッションとスケジュール実行は停止されません。これらは以前のネットワークアクセスを維持できます。

> [!WARNING]
>
> 組織で Claude Code の [Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md) を利用している場合、統合 HIPAA 設定を適用するとそれも終了し、元に戻すことはできません。

### クラウドセッションと Remote Control をオンにする

このセクションの手順を Owner と一緒に順番に進めてください。ポリシーで許可されているものだけをオンにしてください。設定の適用後、少なくとも 1 時間待ちます。その 1 時間の間、**Data and privacy** ページの **Unified HIPAA configuration** 行に終了時刻が表示されます。

組織で Claude Code の Zero Data Retention を利用している場合、Anthropic が自動的にそれをオフにします。通常は適用から約 1 時間後です。それまでは、クラウドセッション、クラウドのスケジュールタスク、Remote Control は利用できないままで、行には終了時刻の代わりに **Cloud features aren't available yet** と表示されます。このメッセージが消えたら手順を開始してください。適用から 1 日経ってもメッセージが表示されたままの場合は、Anthropic のアカウントチームに連絡してください。

#### 機能のトグルをオンにする

[待機後](#turn-on-cloud-sessions-and-remote-control)、Owner に [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code) に移動してもらい、**Cloud sessions** をオンにします。次に、必要であれば **Remote Control** をオンにします。Remote Control にはクラウドセッションがオンになっている必要があります。

#### GitHub とネットワークアクセスについて決める

GitHub とネットワークアクセスについて決める前に、自組織のネットワークポリシーを確認してください。どちらもクラウドセッションからの送信経路を開く可能性があり、それらを通じて外部に出るデータは BAA の対象外です。GitHub をオフのままにしても、セッションは[設定の適用前に開発者が接続した GitHub アカウントを引き続き使用できます](#what-applying-the-unified-configuration-changes)。次の 4 つの手順のうち、不要なものはスキップしてください。

**1. オンのままになったネットワークエグレスを確認する**

[**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities) で **Allow network egress** がオンのままになっている場合は、オフにするか、不要になった行を変更してください。個人環境のセッション、およびチャットと Cowork でのコード実行がそれらを使用します。

**2. GitHub が必要な場合はオンに戻す**

開発者が github.com アカウントを接続する必要がある場合は、[**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors) で GitHub をオンに戻し、通知に同意します。

**3. セッションからプッシュする場合は GitHub 組織をリンクする**

まだリンクされていない GitHub 組織にセッションからプッシュできるようにするには、**Connectors** で GitHub がオンになっている間に、[**Organization settings > Git providers**](https://claude.ai/admin-settings/source-control) でその組織をリンクします。リンクを行う人は、その GitHub 組織のオーナーである必要があります。GitHub 組織には Claude GitHub App がインストールされ、セッションがプッシュする各リポジトリへのアクセス権がその App に付与されている必要があります。

**4. セッションで追加のドメインが必要な場合は許可する**

パッケージレジストリなど、クラウドセッションでドメインが必要な場合は、Owner に[統合 HIPAA 設定でのネットワークアクセス](https://code.claude.com/docs/ja/cloud-environments.md#network-access-with-the-unified-hipaa-configuration)の手順に従ってもらいます。

#### カスタムロールに権限を追加する

組織で[カスタムロール](https://support.claude.com/en/articles/13930452)を使用している場合は、そのロールを持つメンバーが機能を使用できるように、[**Organization settings > Roles**](https://claude.ai/admin-settings/roles) で権限を追加します。Remote Control には、クラウドセッションの権限と **Claude Code remote control** 権限の両方が必要です。スケジュールタスクには独自の権限があります。

#### スケジュールタスクについて決める

**Scheduled tasks** トグルがオンの間は、**Cloud sessions** がオフであっても、開発者のクラウドスケジュールタスクが実行されます。トグルがオフの間に実行予定時刻を迎えたタスクは、トグルをオンにしてから数秒後から約 1 時間後までの間に 1 回実行されます。

[**Organization settings > Capabilities > Automation**](https://claude.ai/admin-settings/capabilities) で **Scheduled tasks** トグルを設定します。

* **[クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md)が必要な場合**：オンにします
* **それ以外の場合**：オフになっていることを確認してください

**Scheduled tasks** トグルがオンの場合は、すぐに開発者に[クラウドスケジュールタスクを確認](https://code.claude.com/docs/ja/routines.md#edit-and-control-scheduled-tasks)し、不要になったものを一時停止または削除するよう依頼してください。各開発者は自分のタスクしか表示できず、しかもトグルがオンの間しか表示できません。Web では、タスク一覧の表示にも **Cloud sessions** がオンになっている必要があります。

#### 管理設定を更新して Claude Code を再起動する

Remote Control を許可するには、[`settings-hipaa.json` の例](https://github.com/anthropics/claude-code/tree/main/examples/settings)のように管理設定で [`disableRemoteControl`](https://code.claude.com/docs/ja/settings-reference#disableremotecontrol) が `true` に設定されている場合、それを削除します。このキーをサーバー管理設定にコピーしている場合は、そちらからも削除してください。

完了したら、変更を反映させるため、開発者に Claude Code を再起動するよう依頼します。

### クラウドセッションで開発者に見えること

Owner がクラウドセッションをオンにした後も、次の制限が適用されます。

| 開発者が気づくこと | 理由 |
| :- | :- |
| github.com リポジトリへのプッシュが拒否される | リポジトリが公開されているか、組織が **Git providers** でリンクした Claude GitHub App のインストールがそのリポジトリを対象としていません |
| クラウドセッションがドメインにアクセスできない | クラウドセッションがアクセスできるドメインは Owner が設定します。正確な名前で [Owner にドメインの許可を依頼](https://code.claude.com/docs/ja/cloud-environments.md#network-access-with-the-unified-hipaa-configuration)してください。クラウドセッションは、ワイルドカードのエントリや、`.internal` や `.local` で終わる名前などの内部名をスキップします |
| `claude --cloud` がローカルリポジトリのアップロードを拒否する | ローカルリポジトリのアップロードはオフになっています。GitHub からセッションを開始するには、開発者がまだ接続していなければ [GitHub を接続](https://code.claude.com/docs/ja/web-quickstart.md#connect-github)します。これには Owner が [GitHub をオンにする](#decide-on-github-and-network-access)必要があります。その後、リポジトリに Claude GitHub App をインストールしてもらい、ブランチをプッシュします |
| `/web-setup` が利用できない | クイックセットアップはオフになっています。開発者は代わりにブラウザで GitHub を接続します |
| WebFetch ツールが利用できない | クラウドセッションでも WebFetch はオフになっています |
| [Code Review](https://code.claude.com/docs/ja/code-review.md)、[ultrareview](https://code.claude.com/docs/ja/ultrareview.md)、[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)が利用できない | これらをオンにする設定はありません |
| クラウドセッションを共有できない | Owner が [**Organization settings > Data and privacy**](https://claude.ai/admin-settings/data-privacy-controls) で **Share cloud sessions** をオンにするまで、セッションの共有はオフになっています |

## Claude Code で開発者に表示される内容

HIPAA 設定が適用されると、ターミナルで一部の Claude Code 機能がオフになるか、動作が変わります。次の表は、開発者から問い合わせを受ける可能性が高い変更点をまとめたものです。以前の設定については、[HIPAA 機能の利用可否の表](https://support.claude.com/en/articles/8114513-business-associate-agreements-baa-for-commercial-customers)に、Owner が再びオンにできる機能も含めて Claude Code と Cowork の機能が記載されています。統合された設定については、[Unified Claude Coverage for HIPAA customers](https://support.claude.com/en/articles/17318731) を参照してください。

| 開発者が気付くこと | 理由 |
| :- | :- |
| WebFetch ツールが使用できない | WebFetch はオフです。Web 検索は引き続き機能します |
| `--cloud`、`/teleport`、[Remote Control](https://code.claude.com/docs/ja/remote-control.md) が拒否される | [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)と Remote Control はオフです。[統合 HIPAA 設定](#cloud-sessions-and-remote-control-under-the-hipaa-configuration)が適用されると、Owner はこれらをオンにできます |
| `/feedback` と `/bug` が使用できない | フィードバックの送信はオフです |
| Claude が[アーティファクト](https://code.claude.com/docs/ja/artifacts.md)を公開できない | アーティファクトの公開はオフです |
| MCP ツールが最初からコンテキストに読み込まれる | [MCP ツール検索](https://code.claude.com/docs/ja/mcp.md#configure-tool-search)はオフです。`ENABLE_TOOL_SEARCH` でも管理設定でも再びオンにすることはできません |
| `ANTHROPIC_API_KEY` を読み取る MCP サーバーやフックが認証できなくなる | Claude Code は、自身が起動するプロセスから [Anthropic の認証情報を削除します](#anthropic-credentials-in-commands-hooks-and-mcp-servers) |
| 別の組織に `/login` した後も制限が残る | HIPAA ステータスは Claude Code が再起動するまで維持されます |

### コマンド、フック、MCP サーバーにおける Anthropic の認証情報

HIPAA 設定が適用されると、Claude Code は、自身が起動するシェルコマンド、フック、MCP サーバーの環境から、`ANTHROPIC_API_KEY` や `ANTHROPIC_AUTH_TOKEN` など、Anthropic への接続に使用する認証情報を削除します。

HIPAA 設定はクラウドプロバイダーや GitHub の認証情報は削除しないため、GitHub にプッシュしたり他のサービスを呼び出したりするコマンドは、その開発者のアクセス権で引き続き機能します。そこに送信されるデータは、Anthropic との BAA の対象外です。対象サービスの完全な一覧については、[実装ガイド](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6\&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide)を参照してください。

## 開発者のコンピューターから Claude Code がアクセスできる範囲を制限する

デフォルトでは、開発者のコンピューター上で Claude Code が起動するプログラムは、開発者と同じファイルやサービスにアクセスできます。

これらのプログラムには次のものが含まれます。

* Claude が実行するシェルコマンド
* フックとローカル MCP サーバー（プラグインに由来するものを含む）
* [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) が起動するプログラム

[コネクタをブロック](https://code.claude.com/docs/ja/mcp.md#organization-controls-on-connector-tools)した場合や、[WebFetch がオフ](https://code.claude.com/docs/ja/tools-reference.md#webfetch-availability)になっている間も、これらのプログラムは開発者のアクセス権を保持します。たとえば、Slack コネクタをブロックした後、Claude はそのコネクタを使用できなくなりますが、シェルコマンドやフックは引き続き Slack に接続できます。

実行されるものや、シェルコマンドが接続できるホストを制限するには、[管理設定](#deploy-managed-settings)で次の制限を設定します。

| 制限する対象 | 設定 |
| :- | :- |
| Claude が実行するコマンド | [権限ルール](https://code.claude.com/docs/ja/permissions.md#managed-settings) |
| サンドボックス化されたシェルコマンドが接続するホスト | [必須の Bash サンドボックス化](https://code.claude.com/docs/ja/sandbox-admin-config.md#enforce-sandboxing-with-managed-settings)と、[ロックされた許可ホストのリスト](https://code.claude.com/docs/ja/sandbox-admin-config.md#keep-developers-from-widening-the-policy) |
| 開発者とそのプラグインが追加するフックと mod | [`allowManagedHooksOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedhooksonly) キー。設定時に[引き続き実行されるもの](https://code.claude.com/docs/ja/settings-reference.md#what-runs-under-allowmanagedhooksonly)を確認してください |
| 読み込まれる MCP サーバー | サーバーの許可リストなどの[管理 MCP 設定](https://code.claude.com/docs/ja/managed-mcp.md) |
| 開発者がプラグインをインストールする場所 | [マーケットプレイスの許可リストまたは拒否リスト](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install) |

コネクタのブロックやサンドボックスの必須化には、次のような抜け穴が残ります。

* **独自の MCP サーバーを持つプラグイン**: コネクタをブロックしても、同じサービス用の独自のサーバーを含むプラグインはブロックされません。これらをブロックするには、各コンピューターにインストールする管理設定で [MCP サーバーを制限](https://code.claude.com/docs/ja/managed-mcp.md#policy-based-control-with-allowlists-and-denylists)してください。
* **サンドボックス外のプログラム**: フック、ローカル MCP サーバー、mod は[サンドボックスの外で実行](https://code.claude.com/docs/ja/sandbox-reference.md#what-runs-outside-the-sandbox)され、デフォルトでは開発者がコマンドをサンドボックスから除外できます。Bash のサンドボックス化は[セキュリティ境界ではありません](https://code.claude.com/docs/ja/sandboxing.md)。

開発者のコンピューター上で実行されるその他のものを制限するには、デバイス管理ツールやファイアウォールツールを使用してください。

## ローカルセッションデータを管理する

Claude Code（ローカルモード）と Cowork（ローカルモード）は、各開発者のコンピューターにセッションデータを保存します。そのデータの保護と削除は組織の責任です。

このセクションでは、コンピューター上のデータのみを扱います。クラウドセッションは Anthropic のサーバーに保存されます。[Remote Control のトランスクリプト](https://code.claude.com/docs/ja/remote-control.md)は、コンピューター上に加えて Anthropic のサーバーにも保存されます。[データの使用](https://code.claude.com/docs/ja/data-usage.md)を参照してください。

### Claude Code のデータ

[アプリケーションデータ](https://code.claude.com/docs/ja/claude-directory.md#application-data)には、Claude Code（ローカルモード）がコンピューターに保存する内容、保持期間のスイープが `cleanupPeriodDays` の経過後に削除する内容、および誰かが削除するまで残る内容が記載されています。同じページには、HIPAA 設定が適用された組織で何が異なるかも記載されています。

保持期間のスイープは誰かが Claude Code を起動したときにのみ実行されるため、誰も起動しないコンピューターではデータが保持されたままになります。

### Code タブのデータ

Code タブは次の場所にデータを保存します。

* **トランスクリプト**：ターミナルのトランスクリプトと同じく `~/.claude/projects/` に保存されます。保持期間のスイープがそれらを削除するタイミングは、[自動的にクリーンアップされるもの](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)に記載されています。
* **Claude Desktop のデータフォルダ**：macOS では `~/Library/Application Support/Claude` です。Windows では `%APPDATA%\Claude`、または Anthropic からダウンロードしたインストーラーの場合は `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude` であるため、両方を確認してください。HIPAA 設定が適用されると、Claude Desktop は、スター付きのものも含め、`cleanupPeriodDays` より長く非アクティブなローカルの Code タブセッションを削除します。削除は Claude Desktop の実行中にのみ行われます。Claude Desktop は、削除されたセッションの worktree を次のいずれかの方法で処理します。
  * **コミットされていない変更がなく、セッションにスターやピン留めがなく、他のセッションがその worktree を使用していない場合**：Claude Desktop は worktree を削除します
  * **それ以外の場合**：worktree はコンピューターに残ります

Windows では、`~` は `%USERPROFILE%` を意味します。

### Cowork のデータ

[各コンピューターの Cowork データを管理する](https://claude.com/docs/cowork/hipaa-setup#manage-cowork-data-on-each-computer)には、Cowork（ローカルモード）がデータを保存する場所と、Claude Desktop が削除する内容が記載されています。

### セッションデータをすぐに削除する

[保持期間に基づくクリーンアップ](#claude-code-data)で削除される前に開発者のセッションデータを削除する必要がある場合は、[`claude purge`](https://code.claude.com/docs/ja/claude-directory#clear-local-data) コマンドでその大部分を削除できます。

パージでは次のデータが削除されます。

* `~/.claude/projects/` 内のトランスクリプトと自動メモリ
* `~/.claude/` 内の `tasks/`、`debug/`、`file-history/` フォルダのエントリ
* `~/.claude/history.jsonl` 内のプロンプト履歴
* `~/.claude.json` 内のプロジェクトエントリ

パージする前に、その開発者としてコンピューターにサインインし、Claude Desktop を完全に終了して、ターミナルまたはエディターで実行中のすべての Claude Code セッションを終了してください。ターミナルで開いたままのセッションに入力された新しいプロンプトは、パージ後に保存されます。

開発者が Claude Code を使用している各環境（Windows や WSL など）で、次のコマンドを実行して[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md#manage-sessions-from-the-shell)を停止し、データをパージします。

```bash theme={null}
claude daemon stop --any
claude purge --all --yes
```

先に削除計画を確認して承認するには、`--yes` フラグを省略してください。

> [!NOTE]
>
> `claude purge` コマンドには Claude Code v2.1.288 以降が必要です。v2.1.126 から v2.1.287 では、2 つ目のコマンドとして `claude project purge --all --yes` を実行してください。

パージではセッションの内容を含む可能性のある他のデータが残るため、次の場所も確認してください。

* **`~/.claude/jobs/` 内のバックグラウンドセッションのフォルダ**: 各セッションに対して [`claude rm <id>`](https://code.claude.com/docs/ja/agent-view#manage-sessions-from-the-shell) を実行します。`<id>` はフォルダの名前です。Claude Code が[セッションの削除を拒否した](https://code.claude.com/docs/ja/agent-view.md#delete-a-session-after-claude-code-refuses)場合、そのフォルダは残ります。
* **Claude Desktop のデータフォルダと Cowork のデータ**: 場所については [Code タブのデータ](#code-tab-data)と [Cowork のデータ](#cowork-data)を参照してください。
* **`~/.claude/paste-cache/` 内の貼り付けられたテキストなど、その他のパス**: 自分で削除できるパスは[ローカルデータを消去する](https://code.claude.com/docs/ja/claude-directory.md#clear-local-data)に記載されています。

コンピューターを完全に消去するには（たとえば再割り当ての前など）、[コンピューターをワイプ](#offboard-a-developer)してください。

### 開発者をオフボーディングする

開発者のシートやアカウントを削除しても、そのコンピューター上のものは何も削除されず、`/logout` でもセッションデータは削除されません。すべてを削除するには、デバイス管理ツールでコンピューターをワイプできます。

## 関連リソース

* [HIPAA 対応組織向けに Cowork（ローカルモード）をセットアップする](https://claude.com/docs/cowork/hipaa-setup)
* [管理設定をデプロイする](https://code.claude.com/docs/ja/managed-settings.md)
* [HIPAA 設定の例](https://github.com/anthropics/claude-code/tree/main/examples/settings)
* [エンタープライズネットワーク設定](https://code.claude.com/docs/ja/network-config.md)
* [ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md)
* [法務とコンプライアンス](https://code.claude.com/docs/ja/legal-and-compliance.md)
* [データの使用](https://code.claude.com/docs/ja/data-usage.md)
