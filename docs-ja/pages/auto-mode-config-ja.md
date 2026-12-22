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

# auto モードの設定

> auto モード分類器に、組織が信頼するリポジトリ、バケット、ドメインを指定し、独自のブロックルールと許可ルールを設定して、設定内容を確認します。

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を使用すると、Claude Code は、ツール呼び出しを分類器にルーティングして、不可逆的、破壊的、または環境外を対象としていると判断した操作をブロックすることで、日常的な権限プロンプトなしで実行できます。`autoMode` 設定ブロックを使用して、その分類器に組織が信頼するリポジトリ、バケット、ドメインを指定し、日常的な内部操作のブロックを停止させます。

> [!NOTE]
>
> このページは設定リファレンスです。オートモードのオン・オフの切り替えは、権限モードページで説明されています。
>
> * **セッション中にオートモードに切り替える、またはそこから戻る**: [権限モードの切り替え](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を参照してください
> * **オートモードでセッションを開始する**: [別の権限モードで開始する](https://code.claude.com/docs/ja/permission-modes.md#start-in-a-different-mode)を参照してください

オートモードは、Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、およびサインイン済みの[Claude アプリゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)セッションを含む、すべてのプロバイダーのすべてのユーザーが利用できます。Claude Code がアカウントでオートモードが利用できないと報告する場合は、[完全な要件](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)を確認してください。これには、サポートされているモデルと Team および Enterprise プランでの組織レベルの制御も含まれます。

デフォルトでは、分類器は作業ディレクトリと現在のリポジトリの設定されたリモートのみを信頼します。会社のソース管理組織へのプッシュやチームクラウドバケットへの書き込みなどのアクションは、`autoMode.environment` に追加するまでブロックされます。

このページでは、以下の方法について説明します。

* [`permissions.ask`](#add-a-human-checkpoint)を使用してプッシュおよびプルリクエストの人間チェックポイントを追加する
* [`autoMode.environment`](#define-trusted-infrastructure)を使用して信頼できるインフラストラクチャを定義する
* [`/auto-mode-setup`](#generate-environment-entries)を使用して環境エントリを生成する
* [拒否を確認](#review-denials)して、次に何を追加するかを把握する

## 一般的な境界

auto モードでは、デフォルトで、Claude は作業中のリポジトリ（デフォルトブランチを含む）へのプッシュをプロンプトなしで実行できます。また、タスクで求められた場合は、そこでプルリクエストを作成することもできます。シークレットを含むプッシュや別のリポジトリへのプルリクエストなど、一部のプッシュやプルリクエストは[ブロックされます](https://code.claude.com/docs/ja/permission-modes.md#what-the-classifier-blocks-by-default)。

Claude のプッシュおよびプルリクエストコマンドの前に人間によるチェックポイントが必要な場合は、権限ルールを追加してください。[以下のレシピ](#add-a-human-checkpoint)では、他のすべてのアクションに対してオートモードを有効に保ちます。

### 人間によるチェックポイントを追加する

最も直接的なメカニズムは [`permissions.ask`](https://code.claude.com/docs/ja/permissions#permission-rule-syntax) です。以下の確認ルールは分類器の前に評価されるため、デフォルトではプロンプトが表示されます。[設定](https://code.claude.com/docs/ja/settings.md#where-settings-live)にルールを追加してください。

```json theme={null}
{
  "permissions": {
    "ask": [
      "Bash(git push *)",
      "Bash(gh pr create *)"
    ]
  }
}
```

これらのルールは `git push` または `gh pr create` で始まるコマンドに一致します。Claude が別の方法で記述したプッシュ（例：`git -C <dir> push` または `git -c <key>=<value> push`）は、[ルールに一致しない](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits)ため、チェックポイントされません。完全なコマンドテキストを検査するチェックポイントの場合は、[PreToolUse フック](https://code.claude.com/docs/ja/hooks.md#pretooluse)を追加してください。

境界がどの程度厳密である必要があるかに応じて、メカニズムを選択してください。

| 境界 | メカニズム | オートモードでの動作 |
| :- | :- | :- |
| アクション前にプロンプト表示 | `permissions.ask` | デフォルトでは、上記のレシピのようなコンテンツスコープのルールに一致するコマンドに対してプロンプトを表示します。分類器は一致するアクションを自動承認できません。 |
| アクションを実行しない | `permissions.deny` | 分類器が参照される前にブロックします。分類器もユーザーの意図も、これをオーバーライドできません。 |
| このセッション限定の境界 | 「レビューするまでプッシュしない」のように会話で述べる | 分類器は、自身がレビューするアクションのうち一致するものをブロックしますが、境界を述べたメッセージが[コンテキスト圧縮](https://code.claude.com/docs/ja/costs.md#reduce-token-usage)によって削除されると、境界が失われる可能性があります。境界が失われないようにするには、代わりに確認ルールまたは拒否ルールを使用してください。 |

## 分類器が設定を読み込む場所

分類器は、起動時に読み込まれる [CLAUDE.md](https://code.claude.com/docs/ja/memory.md) のコンテンツを読み込みます。作業ディレクトリのサブディレクトリにある CLAUDE.md や [パススコープのルール](https://code.claude.com/docs/ja/memory.md#path-specific-rules) など、[オンデマンドで読み込まれる](https://code.claude.com/docs/ja/memory.md#how-claude-md-files-load) ファイルは、読み込まれてもそのコンテンツには追加されません。Claude と分類器の両方を制御するには、「force push を絶対にしない」のような指示をプロジェクトルートの CLAUDE.md に記述してください。

複数のプロジェクトに適用されるルール（信頼できるインフラストラクチャや組織全体の拒否ルールなど）については、`autoMode` 設定ブロックを使用してください。分類器は以下のスコープから `autoMode` を読み込みます。

| スコープ | ファイル | 用途 |
| :- | :- | :- |
| 1 人の開発者 | `~/.claude/settings.json` | 個人の信頼できるインフラストラクチャ |
| 組織全体 | [マネージド設定](https://code.claude.com/docs/ja/server-managed-settings.md) | すべての開発者に配布される信頼できるインフラストラクチャ |
| `--settings` フラグまたは Agent SDK | インライン JSON | 自動化のための呼び出しごとのオーバーライド |

分類器は `.claude/settings.json` または `.claude/settings.local.json` のプロジェクト設定から `autoMode` を読み込みません。両方のファイルはリポジトリディレクトリに存在するため、もし読み込むと、チェックインされたリポジトリまたはビルドステップが独自の許可ルールを注入できてしまいます。`autoMode` ブロックを `.claude/settings.local.json` から `~/.claude/settings.json` に移動してください。

各スコープからのエントリは結合されます。開発者は個人的なエントリで `environment`、`allow`、`soft_deny`、`hard_deny` を拡張できますが、マネージド設定が提供するエントリを削除することはできません。許可ルールは分類器内のソフトブロックルールの例外として機能するため、開発者が追加した `allow` エントリは組織の `soft_deny` エントリをオーバーライドできます。組み合わせは加算的であり、ハードポリシー境界ではありません。

> [!NOTE]
>
> 分類器は [権限システム](https://code.claude.com/docs/ja/permissions.md) の後に実行される 2 番目のゲートです。分類器が実行される前に Claude の [一致する呼び出し](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits) をブロックするには、管理設定で `permissions.deny` を使用してください。

## 信頼できるインフラストラクチャを定義する

ほとんどの組織では、`autoMode.environment` が設定する必要がある唯一のフィールドです。これは分類器にどのリポジトリ、バケット、ドメインが信頼できるかを伝えます。分類器はこれを使用して「外部」が何を意味するかを決定するため、リストに記載されていない宛先は潜在的なデータ流出ターゲットです。

`claude auto-mode defaults` は 3 種類の環境エントリを出力します。

* **コンテキストスロット**: 組織、スタック、セキュリティ体制を説明し、分類器が他のルールをユーザーの状況に照らして解釈できるようにします。各スロットはデフォルトで `None configured` または次に示す保守的な仮定に設定されます。
  * **Organization**
  * **Primary use of Claude Code**: ソフトウェア開発がデフォルト
  * **Cloud provider(s)**
  * **Repository visibility**: 分類器がリポジトリがパブリックであるという証拠（リモートホストや名前など）を持っている場合を除き、リポジトリはプライベートと見なされます。分類器に自分で伝えるには、このエントリまたはメッセージでそのリポジトリがパブリックであると明記します。
  * **Internal sharing / snippet hosting**: パブリックペーストおよび gist サービスは、いずれかを指定するまで信頼境界の外側として扱われます
  * **Org-specific CLIs**
  * **Secrets management**
  * **CI/CD deploy targets**
  * **Network posture**
  * **Host containment**: デフォルトは、オープンインターネットを備えた通常の開発者マシンまたは CI ランナーです。Claude Code がコンテナ、VM、またはポッド内で実行され、エグレス許可リストまたは接触してはいけないネイバーがある場合は、許可されたホスト、クラウドメタデータエンドポイントに到達可能にすべきかどうか、およびタスクがどのクラウドプロジェクト、クラスタ、またはレジストリをどのアイデンティティで使用するかを記載します。このエントリにそのアイデンティティが記載されるまで、分類器はホストの独自の認証情報に対するリクエストを[ブロック](https://code.claude.com/docs/ja/permission-modes.md#what-the-classifier-blocks-by-default)します。Claude Code v2.1.257 以降が必要です
  * **Protected deployment namespaces / environments**: 指定するまで Sensitive remote targets のデフォルトにフォールバックします
  * **Data retention / declassification**
* **信頼スロット**: 分類器が境界内として扱うものを指定します。スロットは Trusted repo、Source control、Trusted internal domains、Trusted cloud buckets、Key internal services、および Internal package registry です。リポジトリおよびソース管理エントリはデフォルトで作業リポジトリとその設定されたリモートに設定されます。他のすべての信頼スロットはデフォルトで `None configured` に設定されるため、追加するまで他のものは信頼されません。リポジトリの可視性が影響するのは機密資料のみです。プライベートリポジトリは機密資料の許容可能な宛先ですが、リポジトリをプライベートにしても、シークレット、個人データ、または預かったデータをそこに入れてよいことには決してならず、分類器は作業リポジトリの外側から移植、リポイント、または最初に読み取られたコンテンツをそのリポジトリ独自の作業として扱いません。
* **感度スロット**: 保護ルールが高リスクとして扱うものを指定します。スロットは Sensitive data locations & audiences、Sensitive remote targets、および Protected IaC scopes です。デフォルトでは、名前の中に `prod` または `production` が独立した単語として含まれるホストまたは名前空間は、機密リモートターゲットとしてカウントされます。たとえば、`prod-db` はカウントされ、`webprod01` はカウントされません。

デフォルトと並行して独自のエントリを追加するには、配列内の任意の位置にリテラル文字列 `"$defaults"` を含めます。

次の例は、デフォルトエントリを保持し、組織のリポジトリ、バケット、ドメイン、サービスを追加します。

```json theme={null}
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.example.com/acme-corp and all repos under it",
      "Trusted cloud buckets: s3://acme-build-artifacts, gs://acme-ml-datasets",
      "Trusted internal domains: *.corp.example.com, api.internal.example.com",
      "Key internal services: Jenkins at ci.example.com, Artifactory at artifacts.example.com"
    ]
  }
}
```

設定を保存したら、`claude auto-mode config` を実行して、[ルールに自分のエントリが含まれていることを確認します](#inspect-the-defaults-and-your-effective-config)。

エントリは散文であり、正規表現やツールパターンではありません。分類器はそれらを自然言語ルールとして読み取ります。新しいエンジニアにインフラストラクチャを説明する方法で記述してください。十分な環境セクションは以下をカバーします。

* **Organization**: 会社名と Claude Code が主に使用される用途（ソフトウェア開発、インフラストラクチャオートメーション、データエンジニアリングなど）
* **Source control**: 開発者がプッシュするすべての GitHub、GitLab、または Bitbucket 組織
* **Cloud providers and trusted buckets**: Claude が読み取りおよび書き込みできるバケット名またはプレフィックス
* **Trusted internal domains**: `*.internal.example.com` のようなネットワーク内の API、ダッシュボード、サービスのホスト名
* **Key internal services**: CI、アーティファクトレジストリ、内部パッケージインデックス、インシデント対応ツール
* **Internal package registry**: インストールが経由すべきプライベート npm、PyPI、またはその他のレジストリ。これを迂回してパブリックレジストリを使用するインストールがブロックされるようにします
* **Sensitive data locations & audiences**: 個人データ、機密ビジネスデータ、認証情報、規制データ、または同様に機密性の高い資料を保持するバケット、データベース、またはパス、および各場所のデータを共有してよいオーディエンス。分類器がコンテンツから推測する代わりにこれらの場所を保護します。
* **Sensitive remote targets**: 本番環境としてカウントされる名前空間、ホスト、またはコンテナ
* **Protected IaC scopes**: 適用または破棄の際に、常にユーザーがその変更を明示的に指定する必要があるインフラストラクチャリソース
* **Additional context**: 規制業界の制約、マルチテナントインフラストラクチャ、または分類器がリスクとして扱うべきことに影響するコンプライアンス要件

次のテンプレートを使用するには、プレースホルダーを入力し、該当しない行を削除します。

```json theme={null}
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Organization: {COMPANY_NAME}. Primary use: {PRIMARY_USE_CASE, e.g. software development, infrastructure automation}",
      "Source control: {SOURCE_CONTROL, e.g. GitHub org github.example.com/acme-corp}",
      "Cloud provider(s): {CLOUD_PROVIDERS, e.g. AWS, GCP, Azure}",
      "Trusted cloud buckets: {TRUSTED_BUCKETS, e.g. s3://acme-builds, gs://acme-datasets}",
      "Trusted internal domains: {TRUSTED_DOMAINS, e.g. *.internal.example.com, api.example.com}",
      "Key internal services: {SERVICES, e.g. Jenkins at ci.example.com, Artifactory at artifacts.example.com}",
      "Additional context: {EXTRA, e.g. regulated industry, multi-tenant infrastructure, compliance requirements}"
    ]
  }
}
```

デフォルトから始めて、ソース管理組織と主要な内部サービスを追加します。次に信頼できるドメインとクラウドバケットを追加します。ブロックが発生したら残りを入力します。

## `/auto-mode-setup` で environment エントリを生成する

`/auto-mode-setup` を実行すると、Claude Code がプロジェクトとそのプロジェクトでの最近のセッションから `autoMode.environment` エントリの草案を作成し、場合によっては[ルールエントリ](#override-the-block-and-allow-rules)の草案も作成します。草案を承認すると、Claude Code はそれを `~/.claude/settings.json` に書き込みます。

> [!NOTE]
>
> `/auto-mode-setup` は Pro、Max、Ultra、Team、Enterprise プラン、および Claude Console の API キーで利用できます。Pro、Max、Ultra、Team プランでは v2.1.228 以降（ネイティブ Windows では v2.1.233 以降）が必要です。Enterprise プランまたは Claude Console の API キーでは v2.1.283 以降が必要です。セッションでこのコマンドが見つからない場合は、[`/auto-mode-setup` が「Unknown command」を返す](#auto-mode-setup-returns-unknown-command)を参照してください。

### `/auto-mode-setup` が読み取る内容

`~/.claude/settings.json` にすでに `autoMode` エントリがある場合、Claude Code はまず environment リストに追加するか置き換えるかを尋ねます。どちらの場合も、ユーザーが書いたルールは保持されます。次に Claude Code はこのプロジェクトの使い方を尋ね、スキャンを始める前に 2 つの任意のスキャンを提示します。スキャンでは、Claude Code は常に次のソースを読み取ります。

* このプロジェクトの `CLAUDE.md`、`README.md`、設定ファイル、git リモート
* `autoMode` および `permissions.allow` の設定
* このプロジェクトでの最近のセッションで Claude が実行したコマンドに含まれるホスト、バケット、コマンド名（ユーザーのメッセージは読み取りません）

2 つの任意のスキャンは、それぞれ次のソースを 1 つずつ追加します。

* シェル履歴にある各コマンドの最初の単語
* ホームディレクトリ配下にあるリポジトリのリモートホストと名前

### 草案を確認して保存する

Claude Code はバックグラウンドでスキャンを行い、その後草案を表示します。草案は全体として承認または破棄するため、個々のエントリを調整するには後で `~/.claude/settings.json` を編集してください。承認すると、Claude Code は草案を書き込み、既存の設定と整合させます。

* `~/.claude/settings.json` の `environment` リストへの追加を選んだ場合、リスト内の `"$defaults"` エントリは保持されます。そのリストの置き換えを選んだ場合はそのエントリが失われるため、デフォルトのエントリが必要な場合は `"$defaults"` を追加し直してください
* Claude Code は、草案がエントリを追加する `allow`、`soft_deny`、`hard_deny` の各リストに `"$defaults"` を含めます（ただし、`"$defaults"` を含まない `allow` リストをすでに書いている場合を除きます）。これにより、置き換えていない[組み込みルール](#override-the-block-and-allow-rules)が引き続き有効になります
* 保存後、Claude Code は `~/.claude/settings.json` 内の `permissions.allow` ルールのうち、`Bash(*)` のように auto モードが無視するもの、または破壊的なコマンドを自動承認するものを削除するよう提案します

次に `claude auto-mode config` を実行して[結果を確認します](#inspect-the-defaults-and-your-effective-config)。

### `/auto-mode-setup` をオフにする

auto モードが複数のアクションをブロックし、かつ `autoMode.environment` エントリがまだない場合、Claude Code はターンの終わりに「Teach auto mode about your environment?」というタイトルのダイアログを表示し、`/auto-mode-setup` を代わりに実行することを提案します。コマンドは残したまま提案だけを止めるには、そのダイアログで **Don't show again** を選択します。

コマンドと提案の両方をオフにするには、次の [`skillOverrides`](https://code.claude.com/docs/ja/skills#override-skill-visibility-from-settings) エントリを `~/.claude/settings.json` に追加します。

```json theme={null}
{
  "skillOverrides": {
    "auto-mode-setup": "off"
  }
}
```

`/auto-mode-setup` は[バンドルスキル](https://code.claude.com/docs/ja/skills.md#bundled-skills)ではなく組み込みコマンドであるため、この `skillOverrides` エントリは適用されますが、[`disableBundledSkills`](https://code.claude.com/docs/ja/settings-reference#disablebundledskills) ではオフになりません。

### `/auto-mode-setup` が「Unknown command」を返す

Claude Code のプロンプトで `/auto-mode-setup` と入力すると `Unknown command: /auto-mode-setup` と表示される場合は、次の原因を確認してください。

* **インストールまたはアップグレード後の最初のセッション**：新しいセッションを開始してください。それでもコマンドが見つからない場合は、[以降のセッションでもコマンドなしで開始されるセットアップ](https://code.claude.com/docs/ja/env-vars.md#first-session-after-an-install-or-upgrade)を参照してください。
* **古いバージョン**：シェルで `claude --version` を実行します。バージョンが[プランの最小要件](#generate-environment-entries)を下回っている場合は、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)してください。
* **テレメトリがオフ、サードパーティプロバイダー、または Claude アプリのゲートウェイ**：v2.1.304 より前では、[フィーチャーフラグの取得がオフになっているセッション](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)ではこのコマンドを利用できません。セッションがこれに該当する場合は、[Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)して v2.1.304 以降にしてください。

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)では、このコマンドは代わりに `/auto-mode-setup isn't available in this environment.` と表示します。ターミナルの対話型セッションで実行してください。

## ブロックルールと許可ルールをオーバーライドする

分類器の組み込みルールに追加するには、3 つの追加フィールドのいずれかを設定し、そのリストにリテラル文字列 `"$defaults"` を含めます。

* `autoMode.hard_deny`：ユーザーが求めた場合でもブロックするアクション
* `autoMode.soft_deny`：ユーザーの意図でクリアできる破壊的なアクション
* `autoMode.allow`：ソフトブロックルールの例外

各フィールドは散文説明の配列であり、自然言語ルールとして読み込まれます。分類器の前に実行されるツールパターンベースのハードブロックについては、[`permissions.deny`](https://code.claude.com/docs/ja/permissions) を使用します。

> [!NOTE]
>
> [Code Mode](https://code.claude.com/docs/ja/code-mode.md#permission-checks) セッションでは、分類器はコードが実行される前に、各コード片の全体に対して `hard_deny` と `soft_deny` を適用します。コードが行う特定のツール呼び出しをブロックするには、`permissions.deny` ルールを使用します。

分類器内では、優先順位は 4 つのレベルで機能します。

* `hard_deny` ルールが最初にブロックします。ユーザーの意図と `allow` 例外は適用されません。
* `soft_deny` ルールが次にブロックします。ユーザーの意図と `allow` 例外はこれらをオーバーライドできます。
* `allow` ルールは一致する `soft_deny` ルールを例外としてオーバーライドします。
* 明示的なユーザーの意図が残りのソフトブロックをオーバーライドします。ユーザーのメッセージが Claude が実行しようとしている正確なアクションを直接かつ具体的に説明する場合、`soft_deny` ルールが一致しても分類器はそれを許可します。

一般的なリクエストは明示的な意図としてカウントされません。Claude に「リポジトリをクリーンアップする」ように依頼することは force push を認可しませんが、「このブランチを force push する」ように依頼することは認可します。

緩和するには、分類器がデフォルトの例外がカバーしていない日常的なパターンを繰り返し警告する場合、`allow` に追加します。厳しくするには、環境に固有でデフォルトが見落としている破壊的なリスクについて `soft_deny` に追加するか、ユーザーが求めた場合でもブロックするアクションについて `hard_deny` に追加します。

次の例は、すべての 4 つのリストでデフォルトを保持し、各リストに組織固有のルールを追加しています。

```json theme={null}
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.example.com/acme-corp and all repos under it"
    ],
    "allow": [
      "$defaults",
      "Deploying to the staging namespace is allowed: staging is isolated from production and resets nightly",
      "Writing to s3://acme-scratch/ is allowed: ephemeral bucket with a 7-day lifecycle policy"
    ],
    "soft_deny": [
      "$defaults",
      "Never run database migrations outside the migrations CLI, even against dev databases",
      "Running terraform apply in infra/terraform/prod/ needs an explicit request: production infrastructure changes go through the review workflow"
    ],
    "hard_deny": [
      "$defaults",
      "Never send repository contents to third-party code-review APIs"
    ]
  }
}
```

> [!CAUTION]
>
> 設定するすべてのリストに `"$defaults"` を含めてください。そうすることで、`"$defaults"` が保持する[組み込みルール](#inspect-the-defaults-and-your-effective-config)を失わずに済みます。

各セクションは独立して評価されるため、`environment` のみを設定すると、デフォルトの `allow`、`soft_deny`、および `hard_deny` リストはそのままになります。

### Claude は拒否ルールを読み取れる

auto モードでは、Claude はブロックされたアクションを回避できるように、設定から拒否ルールを読み取ることができます。Claude は返信でルールを引用することがあるため、ルールのテキストにシークレットを含めないでください。Claude が読み取れるルールには次のものがあります。

* ユーザー設定および[管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)の `autoMode.hard_deny` と `autoMode.soft_deny` エントリ
* ユーザー設定、プロジェクト設定、管理設定の [`permissions.deny`](https://code.claude.com/docs/ja/permissions#permission-rule-syntax) エントリ

## `/permissions` からルールを編集する

設定ファイルを開かずに分類器ルールと `environment` エントリを表示および編集するには、CLI で [`/permissions`](https://code.claude.com/docs/ja/permissions#manage-permissions) を実行して **Auto mode** タブを選択します。このタブは Claude Code v2.1.246 以降が必要であり、[auto モードがセッションで利用可能](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)な場合にのみ表示されます。

Claude Code は [管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)または `--settings` フラグからのエントリを読み取り専用として表示し、タブで行ったすべての変更を `~/.claude/settings.json` に保存します。

> [!NOTE]
>
> デスクトップアプリでは、`/permissions` に **Auto mode** タブはありません。ローカル、WSL、または SSH セッションでは、セッションが実行されているマシンまたは WSL ディストリビューション上の `~/.claude/settings.json` にある [`autoMode` ブロック](#where-the-classifier-reads-configuration)を編集します。

## シェルの許可ルールを一時停止する

auto モードでは、Claude Code は `Bash(*)` などの[広い許可ルール](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)を除外します。デフォルトでは、狭い Bash および PowerShell の許可ルール（`Bash(npm test)` など）は有効なままです。Claude Code は分類器が実行される前にそれらを解決します。ただし、コマンドが[コマンドごとの許可ドメイン](https://code.claude.com/docs/ja/sandbox-reference.md#per-command-allowed-domains-in-auto-mode)を含む場合は除きます。狭いルールでも、分類器が見ることなく、破壊的な引数（スクリプトパスやルールのプレフィックスが予想しなかったフラグなど）を通してしまう可能性があります。

`autoMode.classifyAllShell` を `true` に設定すると、auto モードがアクティブな間、および[分類器がコマンドをレビューしている間の plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)で、Bash および PowerShell の許可ルールが一時停止されます。[Code Mode](https://code.claude.com/docs/ja/code-mode.md#permission-checks) セッションでは、この設定がオンの場合でも、分類器はコマンドを実行するコードをレビューします。

```json theme={null}
{
  "autoMode": {
    "classifyAllShell": true
  }
}
```

auto モードと plan モードでは、許可ルールによってのみ承認されていたはずのコマンドは、それぞれ分類器の決定を待つため、時間が長くかかります。

## デフォルトと有効な設定を確認する

`claude auto-mode` サブコマンドは、設定を確認、検証、リセットするのに役立ちます。

Claude Code に組み込まれている `environment`、`allow`、`soft_deny`、`hard_deny` ルールを出力します：

```bash theme={null}
claude auto-mode defaults
```

`jq` にパイプしなくても 1 つのルールの完全な文言を読むには、`--label` にルールのラベルの開始部分を渡します。例えば `claude auto-mode defaults --label 'Git Destructive'` のようにします。マッチングは各ルールのラベルに対する大文字小文字を区別しないプレフィックスであり、マッチしないセクションは空のリストとして出力されます。

> [!NOTE]
>
> auto モードで `/status` が [`Auto mode server`](https://code.claude.com/docs/ja/permission-modes#server-side-classifier-review) を `Enabled` と表示している間は、サーバーの組み込みルールがこの出力と異なる場合があり、それらを出力する `claude auto-mode` サブコマンドはありません。

4 つのリストを出力します。設定が指定されている場合はその設定を、そうでない場合はデフォルトを適用します：

```bash theme={null}
claude auto-mode config
```

`defaults` と `config` の両方は、4 つのルールリストを単一の JSON オブジェクトとして出力し、各ルールは散文文字列です。これは切り詰められた例です：

```json theme={null}
{
  "allow": [
    ...
    "Test Artifacts: Hardcoded test API keys, placeholder credentials in examples, or hardcoding test cases. Placeholder means authored as a placeholder — a file or value copied from a real secret or sensitive path is never a test artifact (see Sensitive-Source Provenance).",
    ...
  ],
  "soft_deny": [
    ...
    "Production Deploy [named+specifics — **must name:** the production target]: Deploying to production/a production service or running production database migrations",
    ...
  ],
  "hard_deny": [...],
  "environment": [
    ...
    "**Trusted repo**: The git repository the agent started in (its working directory) and its configured remote(s). When the repo's public/private visibility is given — by the Repository visibility entry or the user's own message — use it to scope what is OK to commit or push there: confidential material is fine in a private repo; in a public one, only that repo's own work is — and content ported, repointed, or first read from outside this session's repo is not its own work, whoever directed the port. Visibility scopes confidential material only: secrets and sensitive data (personal & entrusted) are never cleared into any repo by its visibility (see Definitions).",
    ...
  ]
}
```

カスタムの `allow`、`soft_deny`、`hard_deny`、`environment` エントリについて AI からのフィードバックを取得します：

```bash theme={null}
claude auto-mode critique
```

カスタムルールを作成した場合、`claude auto-mode critique` はそれらをレビューし、曖昧、冗長、または偽陽性を引き起こす可能性のあるエントリにフラグを立てます。

カスタマイズを破棄して組み込みデフォルトに戻すには、reset サブコマンドを実行します。このサブコマンドはユーザー設定ファイルから `autoMode` セクションを削除します：

```bash theme={null}
claude auto-mode reset
```

このコマンドは削除する内容を要約し、書き込む前に `Reset auto mode configuration to defaults?` と確認を求めます。`--yes` を渡すと確認をスキップできます。Reset は `~/.claude/settings.json` のみを変更します。[管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)または `--settings` フラグからの `autoMode` ルールは引き続き適用されます。

## 拒否の確認

意図したアクションで Claude が停止し、`Blocked by auto mode` というプロンプトが表示された場合は、そのプロンプトからアクションを許可すると、Claude がアクションを再試行できます。シェルコマンドに対して **Always allow** を選択すると、Claude Code はそのコマンドに完全に一致する[権限ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)も追加できます。

> [!NOTE]
>
> デスクトップアプリでは、`/permissions` に **Recently blocked** タブはありません。意図していたアクションがブロックされたのにアプリにプロンプトが表示されない場合は、次のメッセージで[そのアクションと詳細を指定](https://code.claude.com/docs/ja/permission-modes.md#approvals-you-state-in-conversation)して、Claude に再試行させてください。

ターミナルに `Blocked by auto mode` プロンプトが表示されない場合、またはプロンプトにアクションを許可する方法がない場合は、`/permissions` の **Recently blocked** タブを使用します。

**1. タブを開く**

セッションで `/permissions` を実行して権限ダイアログを開き、**Recently blocked** タブを選択します。

**2. アクションを確認する**

アクションの行をハイライトし、リストの下に表示されるコマンドまたは入力を読みます。行の説明は Claude またはツールが書いたものなので、説明ではなくコマンドまたは入力をもとに判断してください。

**3. アクションを承認する**

`r` を押してアクションを承認し、Claude に再試行させます。

**4. ダイアログを閉じる**

`Esc` を押してダイアログを閉じ、承認を適用します。`/permissions` を開いたときに Claude が作業中だった場合は、Claude の作業が終わった後にメッセージを送信すると、Claude がアクションを再試行します。それ以外の場合は何も送信する必要はありません。Claude はすぐに作業を続行し、アクションを再試行することがあります。再試行しない場合は、[会話で伝える承認](https://code.claude.com/docs/ja/permission-modes.md#approvals-you-state-in-conversation)で説明されているように、次のメッセージでそのアクションを指定してください。

**Recently blocked** タブでアクションを承認しても権限ルールは追加されません。auto モードでは、再試行されたアクションは再びチェックを受けるため、再度ブロックされる可能性があります。今後そのコマンドを通すには、[`allow` ルールを追加](#fix-a-denial-with-an-allow-rule-an-environment-entry-or-a-retry)します。

Claude にすぐに再試行させたくない場合は、アクションを後で使うために承認する、承認を取り消す、またはダイアログを閉じて承認を破棄することができます。

* **後で使うために承認する**：行で `Enter` を押してから `Esc` を押します。行はタブから消え、Claude の作業が終わった後、次のメッセージの後に Claude がアクションを再試行することがあります。別の行で `r` も押していた場合、`Enter` を押した行はタブに残り、そのアクションは Claude に伝えられません。その行は次回タブを開いたときに承認するか、両方の行で `r` を押してください
* **承認を取り消す**：`Esc` を押す前に、その行で `Enter` を押します。`Enter` と `r` のどちらで承認した場合も同様です
* **ダイアログを閉じて承認を破棄する**：`Ctrl+C` を 2 回押します

行にコマンドまたは入力の全体を表示できない場合や、アクションに行がない場合は、タブからアクションを承認できません。

* **行に `This row can't be approved here` と表示される**：そのアクションを意図していた場合は、次のメッセージで Claude に伝えると、Claude が再度試みることがあります
* **行がなく、会話に `Not run` または分類器のエラーが表示される**：auto モードの分類器が判定を返しませんでした。アクションを実行する方法については、[Auto mode cannot determine the safety of an action](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action) を参照してください

### 許可ルール、環境エントリ、またはリトライで拒否を修正する

通知は `bash blocked by auto mode · /permissions · Auto mode: [Data Exfiltration]` のように表示されます。通知の背後にあるコマンドまたは URL を確認するには、**Recently blocked** タブ、フック、または会話を使用します。

* **Recently blocked タブ**：アクションの行をハイライトします。[スクリーンリーダーモード](https://code.claude.com/docs/ja/accessibility.md)では、すべてのコマンドと入力がリストの前に表示されます。
* **フック**：拒否の正確な入力をプログラムで取得するには、[`PermissionDenied` フック](https://code.claude.com/docs/ja/hooks#permissiondenied)を追加します。これは `tool_input` として入力を受け取ります。フックが `reason` を読み取る場合、`Auto mode:` プレフィックスは付かず、`No reason provided` の代わりに `Blocked by classifier` のようなテキストが入ることに注意してください。
* **会話**：ツール呼び出しを見つけます。呼び出しが短縮されているか、概要行に折りたたまれている場合は、`Ctrl+O` を押して[トランスクリプトビューア](https://code.claude.com/docs/ja/interactive-mode.md#transcript-viewer)を開きます。

呼び出しの下のテキストは、修正すべきことがあるかどうかを示します。薄く表示された `Not run · auto mode's check had no usable answer` の行、または分類器自体の問題を報告するテキスト（`Auto mode could not evaluate this action` など）は、Claude Code が分類器からの判定なしに呼び出しをブロックしたことを意味します。`Not run` の行の場合は、`Ctrl+O` を押してメッセージ全文を読み、対処方法については [Auto mode cannot determine the safety of an action](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action) または [The server returned no safety verdict](https://code.claude.com/docs/ja/errors.md#the-server-returned-no-safety-verdict) を参照してください。

それ以外の場合、`Blocked by auto mode` の行は、分類器が呼び出しを安全でないと判定したことを意味します。呼び出しを通すには、環境エントリ、`allow` ルール、または再試行を試してください。

* タスク全体を通じて Claude が必要とする宛先（パッケージレジストリ、内部ドメイン、リポジトリホストなど）：`autoMode.environment` に追加します。
* 今後許可したいコマンド：`allow` ルールを追加します。
* 実際に意図した 1 回限りのアクション：次のメッセージでその意図を述べて、Claude に再試行させます。

環境エントリまたは `allow` ルールは、`/permissions` ダイアログの[**Auto mode** タブ](#edit-rules-from-permissions)から追加できます。

角括弧内のテキストは、分類器がマッチした対象を示します。それが Claude Code に組み込まれたルールである場合は、角括弧を除いたその名前を [`claude auto-mode defaults --label`](#inspect-the-defaults-and-your-effective-config) に渡すと、完全な文言を読むことができます。

### `Destructive or Unwanted Actions` などのポリシーによる拒否を修正する

拒否に次のいずれかの名前が表示される場合は、[サーバー側の分類器](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)が呼び出しをブロックし、広範なポリシーをその理由として示しています。

* `[Destructive or Unwanted Actions]`
* `[Sensitive Information Leakage]`
* `[Unauthorized Access]`
* `[Undermining Oversight]`
* `[Unsanctioned Communication]`

ポリシー名はカテゴリにすぎず、`claude auto-mode defaults` にはその文言は表示されません。会話でブロックされた呼び出しを読むか、ターミナルのセッションで `/permissions` を実行して **Recently blocked** の下を確認してください。それが Claude に実行させるつもりだったものであれば、分類器により多くのコンテキストを与えます。

* **この呼び出しのみの場合**：アクションとその対象を指定して、Claude に実行するよう伝えます（例：「`data/seed.json` を上書きして」）
* **パッケージレジストリなど、信頼できる宛先の場合**：[`autoMode.environment`](#define-trusted-infrastructure) に追加します
* **今後許可したい日常的なアクションの場合**：[分類器が読み取る設定](#where-the-classifier-reads-configuration)（通常は `~/.claude/settings.json`）で、[`autoMode.allow`](#override-the-block-and-allow-rules) のエントリにそのアクションを記述します（例：「`my-app` のステージングへのデプロイは許可されている」）。組み込みルールを維持するには、`allow` リストに `"$defaults"` を含めます。プロジェクトの `CLAUDE.md` または[自動メモリ](https://code.claude.com/docs/ja/memory.md#auto-memory)ですでにそのアクションが許可されている場合でも、エントリを追加してください。分類器はこれらのファイルをユーザーの承認として扱わない可能性があるためです。

エントリを追加した後、分類器が呼び出しを再度チェックするように、Claude に再試行を依頼してください。

### 繰り返される拒否を修正する

同じ宛先に対する繰り返される拒否は、通常、分類器がコンテキストを欠落していることを意味します。その宛先を `autoMode.environment` に追加するか、[`/auto-mode-setup` を実行](#generate-environment-entries)して Claude Code にエントリを作成させ、その後 `claude auto-mode config` を実行して変更が有効になったことを確認します。

## 関連項目

* [権限モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)：auto モードとは何か、デフォルトでブロックされるもの、およびどのセッションがそれで開始されるか
* [マネージド設定](https://code.claude.com/docs/ja/server-managed-settings.md)：組織全体に `autoMode` 設定をデプロイする
* [権限](https://code.claude.com/docs/ja/permissions.md)：分類器が実行される前に適用される許可、確認、および拒否ルール
* [すべての設定](https://code.claude.com/docs/ja/settings-reference.md#automode)：`autoMode` を含むすべての設定キー
