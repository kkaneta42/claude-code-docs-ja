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

# Claude apps gateway の支出制限

> Claude apps gateway を通じて各開発者の支出を日単位、週単位、または月単位で制限します。Admin API で制限を設定すると、gateway はすべてのリクエストでそれらを実行します。

支出制限は、各開発者が指定された日、週、または月の間に [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) を通じて支出できる金額の上限を設定します。開発者が上限を超えると、ゲートウェイはその開発者の以降のリクエストに対して `429` を返します。これは管理者が上限を引き上げるまで、または上限が \$0 より大きい場合は上限がリセットされるまで続きます。支出制限を使用して、各開発者、グループ、または組織全体に対して、全員が共有する認証情報の上限を設定できます。

デフォルトでは、Claude apps gateway はすべての推論を 1 つの共有アップストリーム認証情報を通じて転送するため、プロバイダーの請求書はすべてをその認証情報に属するものとして記録し、個々の開発者には記録しません。Amazon Bedrock では、[開発者ごとの AWS コスト属性](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#per-developer-aws-cost-attribution) がこれを変更します。開発者ごとの制限がない場合、1 つの暴走したエージェント フリートが組織全体のコミットメントを使い果たす可能性があります。支出制限は、その共有請求書の上に gateway の開発者ごとのビューとサーキット ブレーカーです。

## 上限を設定する

`gateway.yaml` で [`admin:`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) ブロックが設定されている場合、gateway は `/v1/organizations/spend_limits` で管理 API を提供し、すべての推論リクエストで上限をリアルタイムに適用します。上限自体は `gateway.yaml` ではなく、その API を通じて設定されます。各 `POST /v1/organizations/spend_limits` リクエストは `{scope, amount, period}` から 1 つの上限を作成または置き換えます。API は Anthropic の公開 [Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api) 支出制限エンドポイントのワイヤー形状をミラーリングするため、そのコントラクトに対して記述された HTTP クライアントは、ベース URL を変更することで gateway をターゲットにできます。

このリクエストは、すべての開発者に対して月額 500 ドルの組織全体のデフォルトを設定します。

```bash theme={null}
curl -sS https://claude-gateway.internal.example.com/v1/organizations/spend_limits \
  -H "x-api-key: $GATEWAY_ADMIN_WRITE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scope": {"type": "organization"}, "amount": "50000", "period": "monthly"}'
```

このリクエストは、`contractors` グループの各メンバーに対して、より厳しい 1 日あたり 100 ドルの上限を追加します。

```bash theme={null}
curl -sS https://claude-gateway.internal.example.com/v1/organizations/spend_limits \
  -H "x-api-key: $GATEWAY_ADMIN_WRITE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scope": {"type": "rbac_group", "rbac_group_id": "contractors"}, "amount": "10000", "period": "daily"}'
```

| フィールド | 値 | 説明 |
| - | - | - |
| `scope.type` | `user`、`rbac_group`、`organization` | `user` は OpenID Connect（OIDC）`sub` で 1 人の開発者をターゲットにします。これは ID プロバイダーが割り当てる安定したユーザー ID です。`scope.user_id` として渡します。`rbac_group` は [IdP グループ](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#managed) を名前でターゲットにします。`scope.rbac_group_id` として渡します。`organization` は組織全体のデフォルトです。gateway は 3 つすべてを受け入れます。Anthropic の公開 `POST` は現在ユーザーのみです。 |
| `amount` | USD セントの整数文字列、または `null` | `null` は無制限です。`"0"` はゼロ上限で、すべてのリクエストをブロックします。 |
| `period` | `daily`、`weekly`、`monthly` | スコープは期間ごとに 1 つの上限を保持でき、各々は独立して適用されます。開発者は、いずれかの上限を超えている場合、ブロックされます。 |

グループまたは組織の上限は、各メンバーが継承する座席ごとのデフォルトであり、共有プールではありません。期間ごとに、開発者の有効な上限は次の順序で解決されます。ユーザーごとのオーバーライド、次に最も制限的なグループ上限、次に組織のデフォルト、次に無制限。[`admin.group_limit_mode: max`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) は、複数グループのタイブレークを最も制限的ではないものに反転させます。

### 管理 API に認証する

次のいずれかを送信します。

* [`admin.write_keys`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) のキーと一致する `x-api-key` ヘッダー（フルアクセス）、または `admin.read_keys`（`GET` のみアクセス）。各キーは監査ログに `admin-key:<id>` として表示される `id` を持つため、Terraform、CI、および各自動化に独自のキーを付与します。
* `groups` クレームが [`admin.admin_groups`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) のいずれかを含む gateway ベアラートークン。これはフルアクセスで、`oidc:<sub>` として監査されるため、人間の管理者には推奨されます。

## 適用方法

各 `/v1/messages` リクエストで、gateway は開発者の上限と期間から現在までの支出を 1 つの Postgres クエリで解決します。いずれかの上限を超えている開発者は `429` を返し、`error.type: billing_error` と `x-should-retry: false` ヘッダーが付きます。

`"0"` を超える上限の場合、メッセージにはその上限がリセットされる UTC の日付が示されます。[`admin.blocked_message`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) を設定している場合、ゲートウェイは次の例のようにそれをメッセージの末尾に追加します。

```text theme={null}
spend limit reached · resets Dec 1 · request an increase at https://go.example.com/claude-limits
```

`"0"` の上限はリセットされても解除されないため、メッセージに日付は含まれません。開発者が複数の上限を同時に超えた場合、メッセージは最後にリセットされる上限を示します。レスポンスには `retry-after` ヘッダーも含まれ、その上限の期間が終了するまでの秒数が示されます。

ゲートウェイサーバーの v2.1.319 より前では、メッセージは `spend limit reached (daily; resets 2026-08-08 00:00 UTC)` のように期間とリセット時刻を示していました。v2.1.225 より前では、メッセージは `spend limit reached` で、期間、リセット時刻、`retry-after` ヘッダーはありませんでした。

v2.1.227 以降では、`<public_url>/protocol` のプロトコルリファレンスに、正確な使用制限レスポンスヘッダーと `429` ボディが記載されています。

上限は UTC カレンダー境界でリセットされます。毎日 00:00 UTC、毎週月曜日、毎月 1 日です。gateway は `/v1/messages/count_tokens` をブロックしません。トークンカウントは無料だからです。

### リクエストの価格設定方法

各レスポンスの後、使用量メーターはトークンカウントを読み取り、日次、週次、月次のカウンターにコストを追加します。クライアントに送信されたバイトには触れないため、メーリング障害はレスポンスを破壊できません。金額は USD の推定値で、請求書ではなくサーキットブレーカーです。請求については、プロバイダーの使用状況レポートに対して調整してください。

メーターは各リクエストの料金を以下の順序で選択します。

1. リクエストを処理したアップストリームに対する一致する [`pricing.overrides`](https://code.claude.com/docs/ja/claude-apps-gateway-config#pricing) 行。v2.1.227 以降が必要です。
2. アップストリームモデル ID のリスト価格。gateway がプロバイダーに送信する文字列で、Claude Code コスト表が認識する場合です。表は Anthropic、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry ID フォームを受け入れます。
3. そのアップストリーム ID にマップした [`models[].id`](https://code.claude.com/docs/ja/claude-apps-gateway-config#models) のリスト価格。Amazon Bedrock アプリケーション推論プロファイル ARN や Microsoft Foundry デプロイメント名など、モデル名を含まないアップストリーム文字列の場合です。v2.1.218 以降が必要です。
4. 不明なモデルティアの 100 万入力/出力トークンあたり \$5/\$25。メーターが特定できない ID は決して無料ではありません。gateway はブート時と実行時に ID ごとに 1 回、このティアを使用する場合に警告します。

どの料金が適用されても、メーターは金額に [`pricing.multiplier`](https://code.claude.com/docs/ja/claude-apps-gateway-config#pricing) を乗算します。デフォルトは `1` です。Claude Code v2.1.227 以降を実行しているゲートウェイサーバーが必要です。

アップストリームの最終使用量フレームなしでストリームが終了した場合、メーターはクライアントに既に送信されたテキストについて、出力トークンあたり約 4 文字のフロア推定値を課金します。

#### 長いプロンプトの料金

[Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview) のリスト価格には、[トークンしきい値を超えるプロンプトに対するより高い料金](https://code.claude.com/docs/ja/model-config.md#haiku-5-5-context-window-and-pricing)があります。プロンプトがしきい値を超えるリクエストを Haiku 5.5 が処理した場合、Claude Code v2.1.293 以降を実行しているゲートウェイサーバーは、リクエスト全体をその料金で価格設定します。メーターは、入力トークン、キャッシュ読み取り、キャッシュ書き込みをそのしきい値に算入します。

`pricing.overrides` の行のいずれかがリクエストに一致する場合、プロンプトの長さにかかわらず、その行の料金が適用されます。

### Postgres の可用性

事前チェッククエリは 2 秒のタイムアウトで Postgres にクエリします。ストアに到達できない場合またはタイムアウトする場合、デフォルトでは適用は開いた状態で失敗します。リクエストは進行し、gateway は警告をログに記録し、レスポンスは `anthropic-ratelimit-unified-*` ヘッダーを含みません。[`enforcement.fail_closed_on_error: true`](https://code.claude.com/docs/ja/claude-apps-gateway-config#enforcement) を設定して、代わりに閉じた状態で失敗させます。これは同じ `429 billing_error` を返しますが、メッセージは `spend limit unavailable` で、期間、リセット時刻、`retry-after` ヘッダーはありません。フェイルオープンはストア停止が推論停止になるのを防ぎます。フェイルクローズは計測されていない支出がないことを保証します。

フェイルオープンは、ロードバランサーまたはオーケストレーターが引き続き gateway にトラフィックをルーティングしている間のみ役立ちます。[停止動作](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#outage-behavior) で `store.readiness_grace_seconds` を参照してください。これにより、レプリカは短い停止を通じてレディネスチェックに合格し続けます。

### Claude Code での使用警告

Claude Code は開発者が上限に近づくと警告します。最も消費されている上限の使用率が 75% を超えた時点で 1 回、95% を超えた時点で再度警告します。ゲートウェイがリクエストをブロックすると、Claude Code はゲートウェイの `429` メッセージを `admin.blocked_message` を含めてそのまま表示します。また、上限を `/usage` に表示し、開発者の [ステータスライン](https://code.claude.com/docs/ja/statusline.md#spend-limit-fields) スクリプトにも渡します。

それぞれの表示には、開発者のマシンとゲートウェイサーバーの両方で最低限の Claude Code バージョンが必要です。

| 開発者に表示される内容 | 開発者のマシン | ゲートウェイサーバー |
| :- | :- | :- |
| 75% と 95% での使用量の警告 | v2.1.225 以降 | v2.1.225 以降 |
| `/usage` 内の **Spend limit** バー（上限の使用率とリセット時刻を表示）、およびステータスライン入力の `rate_limits.spend_limit` オブジェクト | v2.1.251 以降 | v2.1.225 以降 |
| **Spend limit** バー内の推定支出額と上限の米ドル表示（例: 「\$271.40 / \$500.00 spent this month」）、およびステータスライン入力の同じ金額と上限の期間 | v2.1.284 以降 | v2.1.284 以降 |
| [`admin:`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) ブロックがあるゲートウェイで、開発者に上限が適用されていない場合に `/usage` の **Spend (UTC)** の下に表示される推定支出額（例: 「\$13.06 today · \$80.76 this week · \$272.06 this month」） | v2.1.319 以降 | v2.1.319 以降 |

警告と使用率は `anthropic-ratelimit-unified-*` ヘッダーから取得されます。ゲートウェイは、上限が設定されている開発者に対する成功した各 `/v1/messages` レスポンスにこれらのヘッダーを追加します。ヘッダーは常に開発者自身の上限を表します。ゲートウェイは、共有クォータを表すアップストリームプロバイダーのレート制限ヘッダーを削除し、決して転送しません。

開発者に表示される支出額はゲートウェイ独自の [推定値](#how-requests-are-priced) であり、上限の適用に使われるのと同じ数値です。プロバイダーの請求書の金額ではありません。Claude Code はゲートウェイへの別のリクエストでドル金額を取得します。このリクエストは、開発者のマシンで `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` を設定している場合でも送信されます。v2.1.295 より前は、この変数が設定されていると Claude Code はそのリクエストを行わず、`/usage` とステータスラインには使用率とリセット日のみが表示され、ドル金額は表示されませんでした。

## 管理 API リファレンス

以下のエンドポイントは `/v1/organizations/spend_limits` の下で提供されます。

| メソッドとパス | 説明 |
| - | - |
| `GET /v1/organizations/spend_limits` | 設定された上限をリストします。オプションで `organization`、`rbac_group`、または `user` の `scope_type` にフィルターできます。クエリ：`?limit=&after_id=&before_id=&scope_type=`。 |
| `POST /v1/organizations/spend_limits` | `{scope, period}` の上限を作成または置き換えます。 |
| `GET /v1/organizations/spend_limits/{id}` | `spl_` プレフィックス付き ID で 1 つの上限を取得します。 |
| `DELETE /v1/organizations/spend_limits/{id}` | 1 つの上限を削除します。`{type: "spend_limit_deleted", id}` を返します。 |
| `GET /v1/organizations/spend_limits/effective` | プリンシパルごと、期間ごとの解決された上限と期間から現在までの支出。 |
| `GET /v1/organizations/spend_limits/audit` | 管理者の変更トレイル、最新順。クエリ：`?limit=&after_id=`。 |

規約は Anthropic の Admin API をミラーリングします。

* すべてのオブジェクトの `type`
* `spl_` プレフィックス付き ID
* USD セントの整数文字列としての金額。`POST` は他の `currency` を `400` で拒否します
* `{type: "error", error: {type, message}, request_id}` エラーエンベロープ
* すべての管理レスポンス（成功またはエラー）の `request-id` レスポンスヘッダー、エラー本文の `request_id` と一致

すべての変更は同じトランザクション内で `admin_audit` に前後の行を書き込み、`admin-key:<id>` または `oidc:<sub>` に属性付けされます。

ゲートウェイは支出制限エンドポイントのみを提供します。`spend_limit_increase_requests` キューなどの他の Admin API サーフェスは、ゲートウェイの管理 API の一部ではありません。

### `/effective`

`GET /v1/organizations/spend_limits/effective` は Anthropic の `SpendSummary` スキーマを返します。各行はプリンシパルの期間で、解決された上限、期間から現在までの支出、および `actor` オブジェクトを持ちます。ゲートウェイ固有の違い：

* `user_id` は OIDC `sub` です。
* `actor.name` と `actor.email_address` は、プリンシパルの最初の推論リクエストがゲートウェイを通じて実行されるまで `null` です。ゲートウェイにはユーザーディレクトリがなく、各ユーザー独自のセッション JWT から最後に見られた値を記録します。
* 各行は `groups` 配列も持ち、プリンシパルの最後に見られた IdP グループです。これはゲートウェイ拡張なので、管理者 UI は適用されるすべての上限ティアを表示できます。Anthropic 形状のクライアントはそれを無視します。
* `user_ids[]` フィルターがない場合、記録された支出を持つプリンシパルをリストします。ゲートウェイはすべての組織メンバーを列挙できないためです。

グループソースの上限は、適用が使用するのと同じ `group_limit_mode` タイブレークでそれらの最後に見られたグループに対して解決されるため、ビューアーは実際に適用される上限を表示します。

| クエリパラメーター | 説明 |
| - | - |
| `user_ids[]` | 繰り返し可能。OIDC `sub` で特定のプリンシパルにフィルターします。 |
| `period[]` | 繰り返し可能。`daily`、`weekly`、または `monthly` 行にフィルターします。 |
| `sort` | `spend_desc` は最大支出者を最初にリストします。正確に 1 つの `period[]` が必要です。 |
| `q` | OIDC `sub`、最後に見られたメール、および最後に見られた表示名に対する大文字と小文字を区別しない部分文字列フィルター。 |
| `limit` / `page` | ページサイズ（1～1000、デフォルト 20）および前のレスポンスの `next_page` からの不透明なカーソル。 |

> [!WARNING]
>
> `q=` と `user_ids[]=` は GET クエリ文字列に乗るため、任意のフロントプロキシまたはロードバランサーはそれらをアクセスログでキャプチャします。PII ログポリシーが厳しい場合は、そこでこれらのパラメーターをスクラブしてください。

### `/audit`

支出制限の変更トレイルを返します。誰がどの上限を変更したか、前後のスナップショット、最新順。`has_more` は正確です。このエンドポイントは最初のパーティワイヤー形状ではなく、ローカル Admin API 規約に従います。

### ページネーション

生のリストは `after_id` と `before_id` でページングされます。これらは相互に排他的な `spl_…` ID です。結果は作成順に並べられ、`has_more` はトラバーサル方向を反映します。`/effective` は、前のレスポンスの `next_page` トークンとして渡される不透明な `?page=` でページングされ、プリンシパルは昇順に並べられるため、支出が記録されている間もページは安定したままです。`limit` は両方で 1～1000、デフォルト 20 です。`/audit` は `after_id`（前のページの最後のイベントの数値 `id`）でページングされ、その `limit` はデフォルト 100 です。

## データライフサイクル

gateway は 4 つの支出関連テーブルを保持します。時間ごとのスイープが保持期間を適用します。

| テーブル | 内容 | 保持期間 |
| - | - | - |
| `spend` | プリンシパルごとの期間から現在までのカウンター（セント） | [`admin.spend_retention_months`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)、デフォルト 13 |
| `spend_limits` | 設定された上限 | API 経由で削除されるまで |
| `admin_audit` | 変更トレイル | [`admin.audit_retention_days`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)、デフォルト 365 |
| `principal_emails` | 各プリンシパルの最後に見られたメール、表示名、および IdP グループ。PII を含みます。 | [`admin.identity_retention_days`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) 最後のアクティビティ以降、デフォルト 90 |

開発者が去る場合、`DELETE /v1/organizations/spend_limits/{id}` 経由でユーザーごとの上限を削除します。その支出とアイデンティティ行は上記の保持期間で期限切れになります。1 人を即座に削除するには、オフボーディングまたはデータサブジェクトアクセスリクエスト（DSAR）の場合、gateway データベースに対して直接 `DELETE FROM principal_emails WHERE principal = '<sub>'` を実行します。これにより、メール、名前、およびグループを保持する唯一のテーブルが削除されます。`spend` と `admin_audit` 行は疑似匿名 OIDC `sub` のみを参照し、独自のウィンドウで期限切れになります。

## 関連

* [`admin` と `enforcement` 設定](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)：管理 API の有効化と保持のチューニング
* [デプロイメントガイド](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#postgres)：Postgres スキーマとバックアップガイダンス
