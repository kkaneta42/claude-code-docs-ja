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

# Claude がコードを書く際のセキュリティ問題をキャッチする

> security-guidance プラグインをインストールして、Claude が自身のコード変更の脆弱性をレビューし、同じセッション内で修正するようにします。

security guidance プラグインは、Claude が作業中に自身のコード変更を一般的な脆弱性についてレビューし、同じセッション内で見つかった問題を修正します。このプラグインは、インジェクション、安全でないデシリアライゼーション、安全でない DOM API などの問題をコードがプルリクエストに到達する前にキャッチし、下流の人間レビュアーが行うセキュリティレビューの量を削減します。

インストール後、プラグインは自動的に実行されます。

このプラグインは、プルリクエストで実行される [Code Review](https://code.claude.com/docs/ja/code-review.md) のセッション内コンパニオンです。このプラグインは PR に到達するものを削減します。Code Review は到達したものをキャッチします。プラグインがオンデマンドレビューと CI スキャンとどのように層状になるかについて、または Claude が書いている変更ではなく既存のコードをスキャンする方法については、[これが他のセキュリティツールとどのように適合するか](#how-this-fits-with-other-security-tools) を参照してください。

## 前提条件

* `PATH` 上の Python 3.7 以降。agentic コミットレビューには Python 3.10 以降が必要です。また、Claude Code が Amazon Bedrock や Google Cloud の Agent Platform などのサードパーティプロバイダーを使用する場合、モデルによるすべてのレビューにも Python 3.10 以降が必要です。プラグインは `python3.13` から `python3.10` のバージョン指定インタープリターを優先し、その後 `python3`、`python`、`py -3` にフォールバックします
* 作業するディレクトリ用の git リポジトリ。ターン終了とコミットレビューは git 状態に対して diff を行い、リポジトリ外では無音でスキップします。編集ごとのパターンチェックはどこでも機能します

初回実行時、プラグインは `~/.claude/security/` の下に仮想環境を作成し、Claude Agent SDK をインストールします。これには `pip` とネットワークアクセスが必要です。そのインストールが失敗した場合、または利用可能な Python が 3.10 より古い場合、ファーストパーティ認証でのコミットレビューは agentic なものではなく、単一ショットレビューにフォールバックします。Amazon Bedrock や Google Cloud の Agent Platform などのサードパーティプロバイダーでは、モデルによるレビューは SDK 自体を必要とするため、スキップされます。プラグインは、古い Python が原因である場合、1 回限りの通知を表示します。

## プラグインをインストールする

ターミナル Claude Code セッションで、[公式 Anthropic マーケットプレイス](https://code.claude.com/docs/ja/plugins/anthropic-marketplaces.md)からインストールします：

```text theme={null}
/plugin install security-guidance@claude-plugins-official
```

`/plugin` はターミナル CLI でインタラクティブパネルを開きます。ターミナル以外では、別の方法でインストールしてください：

* **Claude デスクトップアプリ、ローカルセッション**：[プラグインをインストールする](https://code.claude.com/docs/ja/plugins/install.md#install-a-plugin)の **デスクトップアプリ** タブを使用します
* **Claude デスクトップアプリ、SSH セッション**：[リモートマシンにプラグインをインストールします](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#install-a-plugin-on-the-remote-machine)。リモートマシン側で[前提条件](#prerequisites)が適用されます。コンピューター上のコピーだけでは十分でない場合があります：プラグインのレビューはフックであり、Desktop は[プラグインのフックを常にリモートマシンに送信するとは限りません](https://code.claude.com/docs/ja/desktop-ssh-troubleshooting.md#plugin-hooks-that-dont-run-in-an-ssh-session)。インストール後、新しいセッションを開始します。プラグインのレビューがそこで実行されることを確認するには、[トラブルシューティング](#troubleshooting)を参照してください：そこで示されているログはリモートマシン上にあります。
* **VS Code 拡張機能**：[**Manage plugins** ダイアログ](https://code.claude.com/docs/ja/vs-code-guide.md#manage-plugins)からインストールします
* **クラウドセッション**：[セットアップから引き継がれるもの](https://code.claude.com/docs/ja/cloud-environments.md#what-carries-over-from-your-setup)で説明されているとおり、クラウドセッションはユーザー設定からプラグインを読み込みません。組織が管理設定を通じて配布するプラグインについては、[組織のプラグインを管理](https://code.claude.com/docs/ja/plugins/org.md)を参照してください

[スコープ](https://code.claude.com/docs/ja/plugins/install.md#choose-an-install-scope)を尋ねられた場合は、ユーザースコープを選択して、このマシンで開始するすべての新しいローカルセッションでプラグインが読み込まれるようにします。

インストールが失敗した場合、Claude Code が報告するメッセージに該当する項目を確認してください：

* `Marketplace "claude-plugins-official" not found`：`/plugin marketplace add anthropics/claude-plugins-official` でマーケットプレイスを追加してから、インストールを再試行してください。
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`：ローカルにあるマーケットプレイスカタログのコピーが古くなっている可能性があります。`/plugin marketplace update claude-plugins-official` で更新してから、インストールを再試行してください。再試行しても同じメッセージが表示される場合は、[マーケットプレイスでプラグインが見つからない](https://code.claude.com/docs/ja/plugins/troubleshooting.md#plugin-not-found-in-marketplace)を参照してください。

インストール概要を確認してください。`Run /reload-plugins to apply.` と報告された場合、[プラグイン変更を再起動なしで適用](https://code.claude.com/docs/ja/plugins/cli-reference.md#reload-plugins)を参照して、現在のセッションでプラグインを有効化してください。

### ローカルセッションでチームに対して有効化する

チームメイトがリポジトリで開始するローカルセッションでプラグインをオンにするには、プロジェクトのチェックイン設定で宣言します：

```json .claude/settings.json theme={null}
{
  "enabledPlugins": {
    "security-guidance@claude-plugins-official": true
  }
}
```

各チームメイトも、クローンごとに 1 回 [`claude plugin install security-guidance@claude-plugins-official --scope project` を実行](https://code.claude.com/docs/ja/plugins/loading#enabled-in-project-settings-but-not-installed)します。

管理者は、[管理設定](https://code.claude.com/docs/ja/admin-setup.md) で [`enabledPlugins`](https://code.claude.com/docs/ja/settings-reference#enabledplugins) を設定することで、組織全体でプラグインを有効化できます。

## プラグインがチェックする内容

プラグインは 3 つのポイントで Claude の作業をレビューし、それぞれ異なる深さです：

* [各ファイル編集時](#on-each-file-edit)：リスキーな呼び出しの高速パターンマッチ、モデル呼び出しなし
* [各ターンの終了時](#at-the-end-of-each-turn)：そのターンが変更したすべての内容に対する、バックグラウンドでのモデルレビュー
* [Claude が行う各コミットまたはプッシュ時](#on-each-commit-or-push-claude-makes)：周囲のコードを読む深い agentic レビュー

各レイヤーは [独自のルールを追加](#add-your-own-rules) することで拡張できます。組み込みチェックは個別に削除することはできませんが、各レイヤーは [独立して無効化](#disable-or-uninstall) できます。

### 各ファイル編集時のチェック

Claude がファイルに書き込むと、プラグインは新しいコンテンツをスキャンして既知のリスキーなパターンを探します。これはモデル呼び出しのないパターンマッチなので、使用コストは追加されません。

パターンカテゴリの例：

* 動的コード実行：`eval(`、`new Function`、`os.system`、`child_process.exec`
* 安全でないデシリアライゼーション：`pickle`
* DOM インジェクション：`dangerouslySetInnerHTML`、`.innerHTML =`、`document.write`
* ワークフローファイル：`.github/workflows/` 下の編集。リポジトリレベルの権限を付与できます

チェックは編集が完了した後に実行され、警告を Claude の次のステップのコンテキストに追加します。各警告はセッションごとにパターンごとにファイルごとに 1 回発火するため、同じファイル内の繰り返しマッチは会話をあふれさせません。

`security-patterns.yaml` ファイルを使用して、このレイヤーに [独自のパターンを追加](#add-custom-per-edit-patterns) できます。

### 各ターンの終了時のチェック

ターンは Claude が応答する 1 ラウンドです：メッセージを送信し、Claude が作業して返信し、ターンが終了します。各ターンの後、プラグインはターン中に作業ツリーで変更されたすべてのもの（Claude の編集ツール、Bash コマンド、サブエージェントからの変更を含む）の git diff を計算し、セキュリティに焦点を当てた別の Claude レビューに送信します。レビューはバックグラウンドで実行されるため、Claude の返信は遅延しません。レビューが問題を見つけた場合、Claude は結果を使用して再度プロンプトされ、フォローアップとして対処します。

これは文字列マッチでは捕捉できない問題をキャッチします。例えば：

* 認可バイパス
* 安全でない直接オブジェクト参照
* インジェクション
* サーバー側リクエストフォージェリ
* 弱い暗号化

セッションで直接、結果と Claude の解決策の両方が表示されます。レビューはターンごとに最大 30 個の変更されたファイルをカバーし、最大 3 回連続で発火してからあなたに戻ります。

### Claude が行う各コミットまたはプッシュ時のチェック

Claude が Bash ツールを通じて `git commit` または `git push` を実行すると、プラグインはバックグラウンドで変更の深い agentic レビューを実行します。このレビューは、呼び出し元、サニタイザー、関連ファイルを含む周囲のコードを読んで、結果が実際のものであるかどうかを判断してから報告します。追加のコンテキストは、分離されたときは危険に見えるが、コードベースでは安全なパターンの偽陽性を低く保ちます。

このレイヤーは、Claude が Bash ツールを通じて行うコミットとプッシュでのみ発火します。独自のシェルから実行するコミット（セッション内の `!` シェルエスケープを含む）はレビューされません。コミットとプッシュレビューはローリング 1 時間あたり 20 に制限されています。コミットレビューの結果がターン終了レビューが既に報告したものと重複する場合、Claude は再度プロンプトされないため、クリーンなコミットはこのレイヤーから目に見える出力を生成しません。

### レビューの独立性と制限

プラグインは、コードを書いた同じ Claude インスタンスに自分自身を採点するよう求めません。編集ごとのチェックは、モデルが関与しない決定論的な文字列マッチです。ターン終了とコミットレビューは、新しいコンテキストとセキュリティに焦点を当てたプロンプトを持つ別の Claude 呼び出しとして実行されます：レビュアーは diff から開始し、元のアプローチに投資がなく、問題を見つけるだけの指示を受けます。

どのレイヤーも書き込みやコミットをブロックしません。結果は書き込み Claude に指示として到達し、Claude は会話で対処し、レビューモデルは問題を見落とす可能性があります。プラグインを完全なセキュリティソリューションではなく、多層防御の 1 つのレイヤーとして扱ってください。[これが他のセキュリティツールとどのように適合するか](#how-this-fits-with-other-security-tools) を参照してください。

## 独自のルールを追加する

プラグインには 2 つの拡張ポイントがあります：モデルによるレビュー用の Markdown ガイダンスファイルと、編集ごとの文字列マッチ用の YAML または JSON パターンファイルです。どちらも加算的です。チェックを追加できますが、これらのファイルから組み込みのものを無効化することはできません。

### モデルによるレビュー用のガイダンスを追加する

プロジェクトに `.claude/claude-security-guidance.md` を作成し、脅威モデルとレビューチェックリストを平易な言葉で説明します。モデルによるレビューは、組み込みの脆弱性チェックリストと一緒に追加のコンテキストとして読み込みます。

以下の例は、ロールゲートされた管理ルートとカスタマーデータロギングポリシーを持つウェブサービス用です：

```markdown .claude/claude-security-guidance.md theme={null}
# このリポジトリのセキュリティガイダンス

- INFO レベル以上で `customer_id` または `account_number` をログに記録しないでください。
- `/admin` 下のすべてのルートは、データベース読み取り前に `require_role("admin")` を呼び出す必要があります。
- `===` の代わりに `crypto.timingSafeEqual` をトークン比較に使用してください。
```

これらのルールはレビュアーのガイダンスであり、決定論的なガードレールではありません。プラグインは違反を Claude が修正するための結果として表示しますが、書き込みをブロックしたり、すべての違反がキャッチされることを保証しません。ガイダンスは加算的のみです：脆弱性クラスを無視するように言うルールはそれらの結果を抑制しません。ハード実装の場合、プラグインを [編集をブロックするフック](https://code.claude.com/docs/ja/hooks-guide.md#block-edits-to-protected-files) または CI チェックと組み合わせてください。

### カスタム編集ごとのパターンを追加する

`.claude/security-patterns.yaml` を作成して、[編集ごとのパターンチェック](#on-each-file-edit) に正規表現またはサブストリングルールを追加します。これらは組み込みパターンと一緒に決定論的な文字列マッチとして実行されます：

```yaml .claude/security-patterns.yaml theme={null}
patterns:
  - rule_name: internal_api_key
    substrings: ["sk_live_", "AKIA"]
    reminder: "Hardcoded API key prefix. Load credentials from the secret manager."
  - rule_name: tenant_unfiltered_query
    regex: "\\.objects\\.all\\(\\)"
    paths: ["**/src/tenants/**"]
    reminder: "Multi-tenant code must filter by org_id."
```

| フィールド | タイプ | 説明 |
| :- | :- | :- |
| `rule_name` | string | 警告に表示される識別子 |
| `reminder` | string | Claude のコンテキストに追加される警告テキスト、1 KB でキャップ |
| `regex` | string | 編集されたコンテンツに対してマッチされる Python 正規表現 |
| `substrings` | list | リテラルサブストリング；これまたは `regex` を提供してください |
| `paths` | list | オプションのグロブパターン；ルールはマッチするファイルにのみ適用されます。グロブはフルファイルパスに対してマッチするため、プロジェクト相対パターンの前に `**/` を付けてください |
| `exclude_paths` | list | スキップするオプションのグロブパターン；`paths` と同じマッチング |

プラグインは、同じスキーマで `.claude/security-patterns.yml` と `.claude/security-patterns.json` も読み込みます。JSON はすべての Python インストールで機能します。YAML フォームは PyYAML をインポート可能にする必要があり、プラグインはそれをインストールしません。プラグインは最大 50 個のカスタムルールを読み込み、壊滅的なバックトラッキングの傾向がある正規表現をスキップします。

### ルールファイルの検索場所

プラグインは、プラグインがどのように有効化されたかに関係なく、同じ場所で `claude-security-guidance.md` と `security-patterns.yaml` を探します：

| スコープ | パス | 注記 |
| :- | :- | :- |
| ユーザー | `~/.claude/claude-security-guidance.md` | マシン上のすべてのプロジェクトに適用されます |
| プロジェクト | `.claude/claude-security-guidance.md` | リポジトリでチェックインされます |
| プロジェクトローカル | `.claude/claude-security-guidance.local.md` | 個人的なオーバーライド用；`.gitignore` に追加してください |

プラグインは存在するすべての場所を読み込み、ガイダンスファイルの合計キャップ 8 KB で連結します。管理者は、デバイス管理を通じて `~/.claude/` にユーザースコープファイルをプッシュすることで、組織全体のルールを配布できます。同じパスが `security-patterns.yaml` に適用されます。

## 使用コスト

[編集ごとのパターンチェック](#on-each-file-edit) はモデル呼び出しを行わず、コストを追加しません。[ターン終了](#at-the-end-of-each-turn) と [コミット](#on-each-commit-or-push-claude-makes) レビューはそれぞれ、他の Claude リクエストと同様に [使用](https://code.claude.com/docs/ja/costs.md) にカウントされる追加のモデル使用を費やします。コミットレビューは agentic であり、コミットごとに複数のモデルターンを取る可能性があります。ファイルを変更するターンごとにおよそ 1 つのレビュー呼び出しと、コミットごとに 1 つのより深いレビューを期待してください。どちらも上記のキャップの対象です。

デフォルトでは、両方のレビューは Claude Opus モデルで実行されます。`SECURITY_REVIEW_MODEL` を設定して、ターン終了レビュー用に別のモデルを選択し、`SG_AGENTIC_MODEL` をコミットレビュー用に設定します。

プラグインはすべてのプランで利用可能です。

## 無効化またはアンインストール

残りを保持しながら個別のレイヤーをオフにするには、マッチング環境変数を設定します：

| 変数 | 効果 |
| :- | :- |
| `ENABLE_PATTERN_RULES=0` | [編集ごとのパターンチェック](#on-each-file-edit) を無効化 |
| `ENABLE_STOP_REVIEW=0` | [ターン終了 diff レビュー](#at-the-end-of-each-turn) を無効化 |
| `ENABLE_COMMIT_REVIEW=0` | [コミットとプッシュレビュー](#on-each-commit-or-push-claude-makes) を無効化 |
| `ENABLE_CODE_SECURITY_REVIEW=0` | モデルによるすべてのレビューを一度に無効化 |
| `SECURITY_GUIDANCE_DISABLE=1` | アンインストールせずにプラグイン全体を無効化 |

ユーザースコープでプラグインを一時停止するには：

```text theme={null}
/plugin disable security-guidance@claude-plugins-official
```

ユーザースコープから削除するには：

```text theme={null}
/plugin uninstall security-guidance@claude-plugins-official
```

プラグインがプロジェクトの `.claude/settings.json` を通じて有効化された場合、`/plugin` からアンインストールすると、チェックインされたファイルを編集するのではなく、`.claude/settings.local.json` に上書き設定が書き込まれます。プラグインは自分の環境でのみオフのままとなり、チームメイトは影響を受けません。同じダイアログでは、共有の `.claude/settings.json` から削除することで、すべてのユーザーに対してプラグインをアンインストールするオプションも提供されます。[管理設定](https://code.claude.com/docs/ja/admin-setup.md) を通じて有効化された場合、`/plugin` は **Disable plugin** と **Uninstall** を拒否します。

## プラグインが Claude Code とどのように統合されるか

プラグインは完全に[フック](https://code.claude.com/docs/ja/hooks.md)上に構築されています。これは Claude のループの特定のポイントで独自のコードを実行するメカニズムです。登録されます：

| フックイベント | 目的 |
| :- | :- |
| `SessionStart` | プラグインの Python 環境をブートストラップ |
| `UserPromptSubmit` | ターン終了レビューが diff を行う作業ツリーベースラインをキャプチャ |
| `Edit`、`Write`、`NotebookEdit` に対する `PostToolUse` | 編集ごとのパターンマッチ |
| `Stop` | ターン終了 diff レビュー、バックグラウンドで実行 |
| `Bash` に対する `PostToolUse`（`git commit` と `git push` に絞り込み） | コミットとプッシュレビュー、バックグラウンドで実行 |

独自のフックを構築する場合、[プラグインのソース](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/security-guidance) はフックから別のモデル呼び出しを実行し、結果をセッションにフィードバックする実装例です。

## これが他のセキュリティツールとどのように適合するか

プラグインは多層防御アプローチの 1 つのレイヤーです。コードがまだエディタにある間に最も早く問題をキャッチしますが、保証ではなく、後の確認を置き換えません。典型的なスタック：

| ステージ | ツール | カバーするもの |
| :- | :- | :- |
| セッション内 | Security guidance プラグイン | Claude が書くコードの一般的な脆弱性。同じセッション内で修正 |
| オンデマンド、単一パス | [`/security-review`](https://code.claude.com/docs/ja/commands#all-commands) | 現在のブランチでの 1 回限りのセキュリティパス。要求時に実行 |
| オンデマンド、深いスキャン | [Claude Security プラグイン](https://code.claude.com/docs/ja/claude-security.md) | リポジトリまたは diff のマルチエージェント脆弱性スキャン。独立して確認された検出結果とパッチ付き |
| プルリクエスト | [Code Review](https://code.claude.com/docs/ja/code-review.md)、Team および Enterprise プラン | 完全なコードベースコンテキストを持つマルチエージェント正確性とセキュリティレビュー |
| CI | 既存の静的分析と依存関係スキャナー | 言語固有のルール、サプライチェーンチェック、プラグインが試みないポリシー実装 |

Claude が書いている変更ではなく、既に持っているコード内のセキュリティ問題を見つけるには、セッション内で Claude に特定のファイルまたはディレクトリの脆弱性をレビューするよう依頼するか、リポジトリ全体のより深いマルチエージェントスキャンのために [Claude Security プラグイン](https://code.claude.com/docs/ja/claude-security.md) を使用してください。[`/security-review`](https://code.claude.com/docs/ja/commands#all-commands) は現在のブランチの変更のみをカバーします。どちらの場合でも、レビューは実行中のサイトまたはデプロイされたサービスではなく、チェックアウト内のソースコードを読みます。

## トラブルシューティング

プラグインはランタイム診断を `~/.claude/security/log.txt` に書き込みます。レビューが表示されない場合は、まずそこを確認してください。

レビューレイヤーがスキップする一般的な理由：

* ディレクトリが git リポジトリではない：ターン終了とコミットレビューは git 状態を必要とし、リポジトリ外ではスキップします
* セッションに Anthropic の認証がなく、サードパーティプロバイダーも設定されていない：モデルを使用するレビューはスキップされ、編集ごとのパターンチェックのみが実行されます
* `security-patterns.yaml` ファイルが存在するが PyYAML がインポート可能ではない：ファイルは無視されます。代わりに `security-patterns.json` を使用してください

## 関連リソース

このページが触れるピースについてさらに深く掘り下げるには：

* [Code Review](https://code.claude.com/docs/ja/code-review.md)：PR 時のマルチエージェントレビューをセットアップ
* [フックでアクションを自動化する](https://code.claude.com/docs/ja/hooks-guide.md)：同じライフサイクルポイントで独自のチェックを構築
* [公式マーケットプレイスでプラグインを検索](https://code.claude.com/docs/ja/plugins/anthropic-marketplaces.md#find-plugins-in-the-official-marketplace)：他の公式プラグインを参照する場所
