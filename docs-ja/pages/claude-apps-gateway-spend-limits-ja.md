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

# Claude apps gateway の支出上限

> Claude apps gateway を通じた各開発者の支出を日、週、または月単位で制限します。上限は Admin API で設定し、ゲートウェイがリアルタイムで適用します。

支出制限は、各開発者が指定された日、週、または月の間に [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) を通じて支出できる金額の上限を設定します。開発者が上限を超えると、ゲートウェイはその開発者の以降のリクエストに対して `429` を返します。これは管理者が上限を引き上げるまで、または上限が \$0 より大きい場合は上限がリセットされるまで続きます。支出制限を使用して、各開発者、グループ、または組織全体に対して、全員が共有する認証情報の上限を設定できます。

デフォルトでは、Claude apps gateway はすべての推論を 1 つの共有アップストリーム認証情報を通じて転送するため、プロバイダーの請求ではすべてが個々の開発者ではなくその認証情報に帰属します。Amazon Bedrock では、[開発者ごとの AWS コスト帰属](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#per-developer-aws-cost-attribution)によってこれが変わります。

## 上限を設定する

支出に上限を設けるには、`gateway.yaml` に [`admin:`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) ブロックを追加し、ゲートウェイを再起動します。これにより、ゲートウェイは `/v1/organizations/spend_limits` で管理 API を提供し、推論リクエストに対して上限をリアルタイムで適用します。上限を作成または更新するには、そのエンドポイントに `{scope, amount, period}` を含む `POST` リクエストを送信します。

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

リクエストボディには次のフィールドを指定します。

| フィールド | 値 | 説明 |
| - | - | - |
| `scope.type` | `user`、`rbac_group`、`organization` | `user` は OpenID Connect（OIDC）`sub` で 1 人の開発者をターゲットにします。これは ID プロバイダーが割り当てる安定したユーザー ID です。`scope.user_id` として渡します。`rbac_group` は [IdP グループ](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#managed) を名前でターゲットにします。`scope.rbac_group_id` として渡します。`organization` は組織全体のデフォルトです。gateway は 3 つすべてを受け入れます。Anthropic の公開 `POST` は現在ユーザーのみです。 |
| `amount` | USD セントの整数文字列、または `null` | `null` は無制限です。`"0"` はゼロ上限で、すべてのリクエストをブロックします。 |
| `period` | `daily`、`weekly`、`monthly` | スコープは期間ごとに 1 つの上限を保持でき、各々は独立して適用されます。開発者は、いずれかの上限を超えている場合、ブロックされます。 |

グループまたは組織の上限は、各メンバーが継承するシートごとのデフォルトです。グループ全体に 1 つの月間予算を与えるには、[共有予算を設定](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#pooled-budget-order)します。共有予算を利用するには、各ゲートウェイレプリカで v2.1.316 以降が必要です。

各期間について、開発者に実際に適用される上限は次の順序で決まります。

1. ユーザーごとの上書き
2. 所属グループの上限のうち最も厳しいもの（[`admin.group_limit_mode: max`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) を設定した場合は最も緩いもの）
3. 組織のデフォルト
4. 無制限

### 管理 API に認証する

次のいずれかを送信します。

* [`admin.write_keys`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) のキーと一致する `x-api-key` ヘッダー（フルアクセス）、または `admin.read_keys`（`GET` のみアクセス）。各キーは監査ログに `admin-key:<id>` として表示される `id` を持つため、Terraform、CI、および各自動化に独自のキーを付与します。
* `groups` クレームが [`admin.admin_groups`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) のいずれかを含む gateway ベアラートークン。これはフルアクセスで、`oidc:<sub>` として監査されるため、人間の管理者には推奨されます。

## 適用方法

開発者がいずれかの上限を超えると、その開発者の `/v1/messages` リクエストは `429`、`error.type: billing_error`、およびヘッダー `x-should-retry: false` で失敗します。

`"0"` を超える上限の場合、メッセージにはその上限がリセットされる UTC の日付が示されます。[`admin.blocked_message`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) を設定している場合、ゲートウェイは次の例のようにそれをメッセージの末尾に追加します。

```text theme={null}
spend limit reached · resets Dec 1 · request an increase at https://go.example.com/claude-limits
```

`"0"` の上限はリセットされても解除されないため、メッセージに日付は含まれません。開発者が複数の上限を同時に超えた場合、メッセージは最後にリセットされる上限を示します。レスポンスには `retry-after` ヘッダーも含まれ、その上限の期間が終了するまでの秒数が示されます。

ゲートウェイサーバーの v2.1.319 より前では、メッセージは `spend limit reached (daily; resets 2026-08-08 00:00 UTC)` のように期間とリセット時刻を示していました。v2.1.225 より前では、メッセージは `spend limit reached` で、期間、リセット時刻、`retry-after` ヘッダーはありませんでした。

上限は UTC カレンダー境界でリセットされます。毎日 00:00 UTC、毎週月曜日、毎月 1 日です。gateway は `/v1/messages/count_tokens` をブロックしません。トークンカウントは無料だからです。

### リクエストの価格設定方法

各レスポンスの後、使用量メーターがトークン数を読み取り、そのコストを日次、週次、月次のカウンターに加算します。金額は USD の推定値です。請求については、プロバイダーの使用量レポートと照合してください。

メーターは各リクエストの料金を以下の順序で選択します。

1. リクエストを処理したアップストリームに対する一致する [`pricing.overrides`](https://code.claude.com/docs/ja/claude-apps-gateway-config#pricing) 行。v2.1.227 以降が必要です。
2. アップストリームモデル ID のリスト価格。gateway がプロバイダーに送信する文字列で、Claude Code コスト表が認識する場合です。表は Anthropic、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry ID フォームを受け入れます。
3. そのアップストリーム ID にマップした [`models[].id`](https://code.claude.com/docs/ja/claude-apps-gateway-config#models) のリスト価格。Amazon Bedrock アプリケーション推論プロファイル ARN や Microsoft Foundry デプロイメント名など、モデル名を含まないアップストリーム文字列の場合です。v2.1.218 以降が必要です。
4. 不明なモデルティアの 100 万入力/出力トークンあたり \$5/\$25。メーターが特定できない ID は決して無料ではありません。gateway はブート時と実行時に ID ごとに 1 回、このティアを使用する場合に警告します。

どの料金が適用されても、メーターは金額に [`pricing.multiplier`](https://code.claude.com/docs/ja/claude-apps-gateway-config#pricing) を乗算します。デフォルトは `1` です。Claude Code v2.1.227 以降を実行しているゲートウェイサーバーが必要です。

アップストリームの最終使用量フレームなしでストリームが終了した場合、メーターはクライアントに既に送信されたテキストについて、出力トークンあたり約 4 文字のフロア推定値を課金します。

#### 長いプロンプトの料金

[Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview) のリスト価格には、[トークンしきい値を超えるプロンプトに対するより高い料金](https://code.claude.com/docs/ja/model-config.md#haiku-5-5-context-window-and-pricing)があります。プロンプトがしきい値を超えるリクエストを Haiku 5.5 が処理した場合、Claude Code v2.1.293 以降を実行しているゲートウェイサーバーは、リクエスト全体をその料金で価格設定します。メーターは、入力トークン、キャッシュ読み取り、キャッシュ書き込みをそのしきい値に算入します。

`pricing.overrides` の行のいずれかがリクエストに一致する場合、その行が [`long_prompt`](https://code.claude.com/docs/ja/claude-apps-gateway-config#pricing) を設定していない限り、プロンプトの長さにかかわらずその行の料金が適用されます。

### Postgres の可用性

ゲートウェイの支出チェックは、2 秒のタイムアウトで Postgres にクエリを実行します。ストアに到達できない場合やタイムアウトした場合にリクエストをどう扱うかを選択できます。

* **フェイルオープン（デフォルト）**: リクエストは続行され、ゲートウェイは警告をログに記録し、レスポンスには `anthropic-ratelimit-unified-*` ヘッダーが含まれません
* **フェイルクローズ**: [`enforcement.fail_closed_on_error: true`](https://code.claude.com/docs/ja/claude-apps-gateway-config#enforcement) を設定すると、メッセージ `spend limit unavailable` を含み、期間、リセット時刻、`retry-after` ヘッダーのない `429 billing_error` を返します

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

警告と使用率は `anthropic-ratelimit-unified-*` ヘッダーから取得されます。ゲートウェイは、上限が設定されている開発者に対する成功した各 `/v1/messages` レスポンスにこのヘッダーを追加します。開発者に表示される支出額はゲートウェイ独自の[推定値](#how-requests-are-priced)であり、ゲートウェイが上限の適用に使用する数値と同じです。

Claude Code は、ゲートウェイへの別のリクエストで金額を読み取ります。このリクエストは、開発者のマシンで `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` を設定していても送信されます。v2.1.295 より前では、この変数が設定されていると Claude Code はそのリクエストをスキップし、`/usage` とステータスラインには金額なしで使用率とリセット日のみが表示されていました。

## 管理 API リファレンス

以下の表は、Claude apps ゲートウェイが提供する管理エンドポイントを示しています。

| メソッドとパス | 説明 |
| - | - |
| `GET /v1/organizations/spend_limits` | 設定された上限をリストします。オプションで `organization`、`rbac_group`、または `user` の `scope_type` にフィルターできます。クエリ：`?limit=&after_id=&before_id=&scope_type=`。 |
| `POST /v1/organizations/spend_limits` | `{scope, period}` の上限を作成または更新します。 |
| `GET /v1/organizations/spend_limits/{id}` | `spl_` プレフィックス付き ID で 1 つの上限を取得します。 |
| `DELETE /v1/organizations/spend_limits/{id}` | 1 つの上限を削除します。`{type: "spend_limit_deleted", id}` を返します。 |
| `GET /v1/organizations/spend_limits/effective` | プリンシパルごと、期間ごとの解決された上限と期間から現在までの支出。 |
| `GET /v1/organizations/spend_limits/audit` | 管理者の変更トレイル、最新順。クエリ：`?limit=&after_id=`。 |
| `GET /v1/organizations/analytics/cost` | コストレポート：必須の `starting_at` タイムスタンプから最大 31 日間の範囲の支出を USD セントで返します。開発者ごとまたはグループごとの行を得るには、`group_by[]` を `actor` または `rbac_group_id` に設定します。複数のグループに属する開発者は、各グループの行でカウントされます。クエリ：`?starting_at=&ending_at=&time_bucket_width=&group_by[]=&actor_ids[]=&rbac_group_ids[]=&order_by=&order=&limit=&page=`。ゲートウェイ v2.1.317 以降が必要です。 |

規約は Anthropic の [Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api) に準拠しています。

* USD セントの整数文字列としての上限額。`POST` は他の `currency` を `400` で拒否します
* `{type: "error", error: {type, message}, request_id}` エラーエンベロープ
* 管理レスポンスの `request-id` レスポンスヘッダー（成功・エラーを問わず）。エラー本文にも `request_id` として含まれます

すべての変更は同じトランザクション内で `admin_audit` に前後の行を書き込み、`admin-key:<id>` または `oidc:<sub>` に帰属します。

ゲートウェイは Anthropic の `spend_limit_increase_requests` エンドポイントを提供しません。

### `/effective`

`GET /v1/organizations/spend_limits/effective` は Anthropic の `SpendSummary` スキーマを返します。各行はプリンシパルの期間で、解決された上限、期間から現在までの支出、および `actor` オブジェクトを持ちます。ゲートウェイ固有の違い：

* `user_id` は OIDC `sub` です。
* `actor.name` と `actor.email_address` は、プリンシパルの最初の推論リクエストがゲートウェイを通じて実行されるまで `null` です。ゲートウェイにはユーザーディレクトリがなく、各ユーザー独自のセッション JWT から最後に確認された値を記録します。
* 各行には `groups` 配列も含まれます。これはプリンシパルの最後に確認された IdP グループです。
* `user_ids[]` フィルターがない場合、記録された支出を持つプリンシパルをリストします。ゲートウェイはすべての組織メンバーを列挙できないためです。

`/effective` エンドポイントは次のクエリパラメータを受け付けます。

| クエリパラメーター | 説明 |
| - | - |
| `user_ids[]` | 繰り返し可能。OIDC `sub` で特定のプリンシパルにフィルターします。 |
| `period[]` | 繰り返し可能。`daily`、`weekly`、または `monthly` 行にフィルターします。 |
| `sort` | `spend_desc` は最大支出者を最初にリストします。正確に 1 つの `period[]` が必要です。 |
| `q` | OIDC `sub`、最後に確認されたメール、および最後に確認された表示名に対する大文字と小文字を区別しない部分文字列フィルター。 |
| `limit` / `page` | ページサイズ（1～1000、デフォルト 20）および前のレスポンスの `next_page` からの不透明なカーソル。 |

> [!WARNING]
>
> `q=`、`user_ids[]=`、`page=`、およびコストレポートの `actor_ids[]=` は GET クエリ文字列に乗るため、任意のフロントプロキシまたはロードバランサーはそれらをアクセスログでキャプチャします。PII ログポリシーが厳しい場合は、そこでこれらのパラメーターをスクラブしてください。`page=` トークンには、最後の行の識別値が base64url として含まれます。

### `/audit`

`/audit` エンドポイントは、支出上限の変更履歴を返します。誰がどの上限を変更したかを、変更前後のスナップショットとともに新しい順に返します。

### ページネーション

これらのエンドポイントから次のページを取得するには、各エンドポイントが受け付けるカーソルを渡します。

* **`/spend_limits`**：`spl_…` ID を `after_id` または `before_id` パラメータとして渡します。結果は作成順に並びます。
* **`/effective`**：前のレスポンスの `next_page` トークンを `page` パラメータとして渡します
* **`/audit`**：前のページの最後のイベントの数値 `id` を `after_id` パラメータとして渡します

`limit` パラメータでページサイズを 1～1000 の範囲で設定します。デフォルトは `/audit` では 100、他の 2 つでは 20 です。

## グループごとの支出をログに記録する

各チームやプロジェクトの支出を確認するには、IdP がメンバーに対して送信するグループを 1 つ選び、そのグループをメンバーの Claude Code の設定で指定します。すると、ゲートウェイはリクエストのトークン数とコストとともにそのグループをログに記録します。上限、共有予算、ルーティングはそのまま変わりません。

始める前に、各ゲートウェイレプリカを Claude Code v2.1.327 以降にアップグレードしてください。開発者のマシンも v2.1.327 以降が必要です。

**1. ゲートウェイで billing\_group\_tag を設定する**

`gateway.yaml` の [`admin:`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) ブロックで、`billing_group_tag` キーを `team` などの短いラベルに設定し、再デプロイします。このラベルは Claude Code とゲートウェイの間でのみ使用されます。

```yaml gateway.yaml theme={null}
admin:
  billing_group_tag: team
```

これが `gateway.yaml` で最初の `admin:` ブロックである場合、再デプロイ時に[支出の追跡](#how-enforcement-works)もオンになり、開発者は [`/usage`](#usage-warnings-in-claude-code) で自分の支出を確認できるようになります。

**2. 開発者に再度サインインしてもらう**

変更を反映するために開発者に `/login` を実行してもらうか、サインインが更新されるまで最大 [`session.ttl_hours`](https://code.claude.com/docs/ja/claude-apps-gateway-config#session) 待ちます。

**3. Claude Code でグループを設定する**

任意の[設定レベル](https://code.claude.com/docs/ja/settings.md#settings-precedence)で、[`attributionProject`](https://code.claude.com/docs/ja/settings-reference#usage-through-a-claude-apps-gateway) キーをそのグループに設定します。大文字と小文字の区別も含め、IdP が送信するとおりに記述してください。Microsoft Entra ID がグループの[オブジェクト ID](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#configure-microsoft-entra-id) を送信する場合は、グループのオブジェクト ID を設定します。

次のリポジトリ設定ファイルは `payments` グループを指定しており、開発者が[フォルダーを信頼](https://code.claude.com/docs/ja/permissions.md#project-allow-rules-and-workspace-trust)すると適用されます。

```json .claude/settings.json theme={null}
{
  "attributionProject": "payments"
}
```

**4. グループごとのコストを合計する**

ゲートウェイの[監査ログ](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#logs)で、支出に計上される各リクエストの `spend.metered` イベントを見つけます。

```json theme={null}
{"ts":"2026-11-12T12:42:56.799Z","evt":"spend.metered","request_id":"d4be8cb3-143f-430c-9898-bbe6c7129127","sub":"robin-0001","billing_group":"payments","model":"claude-opus-4-7","input_tokens":100000,"output_tokens":20000,"cache_read_input_tokens":0,"cache_creation_input_tokens":0,"cents":100}
```

`billing_group` の値ごとに、`cents` フィールド（ゲートウェイによるコストの[見積もり](#how-requests-are-priced)で、単位は米ドルのセント）を合計します。ゲートウェイはイベントを保存しないため、イベントはログパイプラインで保持してください。

ゲートウェイからグループを設定するには、ゲートウェイの[ポリシー](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#managed)で `attributionProject` キーを配信します。このためにポリシーを作成すると、そのポリシーが開発者の[現在のポリシー](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#apply-every-matching-policy)や[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)を置き換える可能性があります。

Claude Desktop の Code タブをグループの合計に含めるには、まず [Code タブで `code` 設定を適用する](https://code.claude.com/docs/ja/claude-apps-gateway-config#apply-code-settings-in-the-code-tab)の条件を満たします。次に、`attributionProject` などの設定をゲートウェイポリシーの `code` キーの下に記述します。同じ編集の中で、ゲートウェイが起動できるように[すべての `cli` ブロックの名前を `code` に変更](https://code.claude.com/docs/ja/claude-apps-gateway-config#choose-cli-or-code)してください。Cowork、Chat、およびその他の Code タブのセッションからの支出は、合計に含まれない場合があります。

### グループの合計に含まれない支出を修正する

開発者の支出がグループの合計に含まれていない場合は、その開発者の `spend.metered` イベントのうち `billing_group` フィールドがないものを見つけ、それらに `billing_group_ignored` フィールドがあるかを確認します。

* **`billing_group_ignored: true`**: リクエストが指定したグループを IdP が送信しませんでした。開発者の `attributionProject` の値と、[管理 API](#authenticate-to-the-admin-api) の [`/effective`](#%2Feffective) エンドポイントがその開発者について返す `groups` 配列を比較してください。

  Microsoft Entra ID は、200 を超えるグループに所属する開発者についてはグループを省略します。Entra で[送信するグループを減らし](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles#group-overages)、[設定で指定しているグループは残す](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#request-headers-too-large-after-sign-in)ようにしてください。
* **`billing_group_ignored` フィールドがない**: 開発者が `attributionProject` を設定していること、v2.1.327 以降を実行していること、リポジトリのフォルダーを信頼していることを確認してください。`billing_group_tag` を設定する前にサインインしていた場合は、`/login` を実行してもらいます。開発者が Claude Desktop の Code タブを使用している場合は、[Code タブで `code` 設定を適用する](https://code.claude.com/docs/ja/claude-apps-gateway-config#apply-code-settings-in-the-code-tab)の条件を確認してください。

起動時などに Claude Code の使用制限チェックから発生するイベントは無視してください。このイベントにはグループがなく、出力トークンは最大でも 1 です。

## データライフサイクル

Claude apps ゲートウェイは以下の支出関連テーブルを保持しており、1 時間ごとのスイープによって保持期間が適用されます。

| テーブル | 内容 | 保持期間 |
| - | - | - |
| `spend` | プリンシパルごとの期間から現在までのカウンター（セント） | [`admin.spend_retention_months`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)、デフォルト 13 |
| `spend_limits` | 設定された上限とプール予算 | API で削除されるまで |
| `admin_audit` | 変更トレイル | [`admin.audit_retention_days`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)、デフォルト 365 |
| `principal_emails` | 各プリンシパルの最後に確認されたメール、表示名、および IdP グループ。PII を含みます。 | [`admin.identity_retention_days`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin) 最後のアクティビティ以降、デフォルト 90 |
| `principal_groups` | ゲートウェイ v2.1.317 以降、各プリンシパルのトークンに含まれる IdP グループ（UTC の日単位）。PII を含みます。 | 行の日付から [`admin.identity_retention_days`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)、デフォルトは 90 |
| `pooled_spend` | ゲートウェイ v2.1.316 以降、各グループのプール予算に対する月間支出（セント単位）。 | [`admin.spend_retention_months`](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)、デフォルトは 13 |

開発者が離職した場合は、`DELETE /v1/organizations/spend_limits/{id}` でユーザーごとの上限を削除してください。その開発者の支出行と ID 行は、このセクションに記載されている保持期間に従って期限切れとなり削除されます。

## 関連

* [`admin` と `enforcement` 設定](https://code.claude.com/docs/ja/claude-apps-gateway-config#admin)：管理 API の有効化と保持のチューニング
* [デプロイメントガイド](https://code.claude.com/docs/ja/claude-apps-gateway-deploy.md#postgres)：Postgres スキーマとバックアップガイダンス
