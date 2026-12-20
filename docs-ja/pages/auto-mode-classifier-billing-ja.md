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

# auto モード分類器リクエスト料金

> Claude Code の auto モードで表示される、このセッションは対象外であるという通知を解決します：その意味、表示される理由、対処方法。

[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)では、シェルコマンドやネットワークリクエストなどのアクションが実行される前に、分類器がそれらをチェックします。[サーバー側のチェックが有効](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)な環境では、サーバーがセッション自体のモデルリクエストの一部としてこれらのチェックの大部分を実行します。

この通知は、サーバーのチェックがセッションに届いていないため、Claude Code が代わりに独自の分類器リクエストを行っていることを意味します：

```text theme={null}
We're changing auto mode to no longer charge for classifier requests in Claude Code. However, this session isn't eligible.
```

auto モードは引き続き動作し、[API がこれらのリクエストの受け付けを停止している](#stop-approval-prompts-behind-a-gateway)場合を除き、これらのリクエストは以前と同様にアカウントのトークン使用量にカウントされます。

最も一般的な原因は Claude Code と API の間にある LLM ゲートウェイまたはプロキシであり、Claude Code がそれを特定できる場合は、通知にその名前が表示されます。続行するには **Enter** を押します。ゲートウェイが原因である場合に、新しいセッションでこの通知が表示されないようにするには、[セッションを対象にする](#make-the-session-eligible)を参照してください。

## ダイアログに応答する

Claude Code のプロンプトで通知が表示されると、Claude Code は応答があるまで、チェックしようとしていたアクションを保留します：

* **Enter を押して続行**：保留中のアクションとセッションの残りの部分では Claude Code 独自の分類器リクエストが使用され、これまでどおりトークン使用量として課金されます。ただし、[API がそれらの受け付けを停止している](#stop-approval-prompts-behind-a-gateway)場合を除きます。そのセッションでは通知は再び表示されません。通知にゲートウェイが示されていた場合、確認するとこのマシンでは 24 時間その通知が再表示されなくなります。
* **Esc または Ctrl+C を押してキャンセル**：保留中のアクションは実行されず、現在のターンが停止します。セッションは auto モードのままです。次にチェックされるアクションの前に、通知が再び表示されます。
* **auto モードの使用を停止**：応答した後に `Shift+Tab` で権限モードを切り替えてください。

[非対話モード](https://code.claude.com/docs/ja/headless.md)のように通知が応答を待てない場合、セッションは auto モードで続行されます。v2.1.337 以降では、[API が Claude Code 独自の分類器リクエストの受け付けを停止している](#stop-approval-prompts-behind-a-gateway)場合、Claude Code は auto モードがチェックするアクションを拒否することがあります。

`-p` を使用する場合は、stderr で通知のテキストを確認してください。`stream-json` 出力では、通知は `system` 警告メッセージであり、Agent SDK アプリケーションはメッセージストリームからこれを読み取ることができます。ゲートウェイを示す通知を確認した後は、Claude Code はこのマシンで 24 時間、通知のテキストを省略することがあります。

## ゲートウェイ経由での承認プロンプトを止める

サーバー側チェックがセッションに届いておらず、かつ API が Claude Code のフォールバック分類器リクエストを受け付けなくなっている場合、auto モードがチェックするはずのほとんどのアクションをユーザーが承認することになり、承認しない場合は拒否されます。ターミナルでは `Auto mode can't check actions in this session, so this one needs your approval` と表示されます。v2.1.337 以降では、VS Code パネルと Desktop の Code タブでも承認が求められます。

v2.1.337 以降では、`-p` での実行、バックグラウンドセッション、[エージェントチームのチームメイトの分割ペイン](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)、Desktop のルーティン、およびデフォルトでは Agent SDK において、Claude Code は承認を求める代わりにアクションを拒否します。また、`autoMode.soft_deny` または `autoMode.hard_deny` のルールが管理設定または `--settings` フラグから指定されている場合も、承認を求める代わりに拒否します。

v2.1.337 以降では、次の手順でプロンプトや拒否を止めます。

1. [セッションを対象にする](#make-the-session-eligible)で説明しているとおりに、ゲートウェイがサーバーのチェックをそのまま転送するよう設定します。
2. `CLAUDE_CODE_AUTO_MODE_SERVER=0` を設定している場合は削除し、ゲートウェイで必要でなければ `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` も削除します。どちらの変数もサーバーのチェックをオフにする可能性があり、`0` を設定してもプロンプトや拒否は止まりません。
3. Claude Code を再起動します。`/clear` だけでは不十分です。

分類器の課金に関する通知で **Enter** を押しても、これらのプロンプトは止まりません。Claude Code が accept edits モードへの切り替えを提案した場合、そのモードには安全チェックがないことに注意してください。

## セッションを対応可能にする

ゲートウェイが原因で auto モードのサーバー側チェックがセッションに届かず、そのゲートウェイを自分で運用していない場合は、以下の要件を会社の管理者またはゲートウェイプロバイダーに伝えてください。[ゲートウェイが受け取る形式をアップストリームが受け付ける](https://code.claude.com/docs/ja/llm-gateway-protocol.md#format-mismatch-with-the-upstream)場合、Claude Code は、[ゲートウェイ互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md#feature-pass-through)で説明されているとおり、ゲートウェイがリクエストとレスポンスを変更せずに通すことを想定しています。

* **リクエスト**: チェックを通すために、ゲートウェイは `anthropic-beta` ヘッダーと `safeguards` ボディフィールドの両方を変更せずに転送します。[この 2 つはペアで送られる](https://code.claude.com/docs/ja/llm-gateway-protocol.md#beta-header-and-body-field-pairs)ためです。[Amazon Bedrock InvokeModel 形式](https://code.claude.com/docs/ja/llm-gateway-protocol.md#api-formats)では、ヘッダーの代わりに `anthropic_beta` ボディフィールドを転送します。
* **レスポンス**: ゲートウェイは、フィールドをドロップしたり tool-use ID を書き換えたりせずに、レスポンスとストリーミングイベントを返します。チェックの結果を通すために、`safeguard_results` フィールドを保持します。

ゲートウェイがこれに対応したら、[`CLAUDE_CODE_AUTO_MODE_SERVER=0`](https://code.claude.com/docs/ja/env-vars) を設定している場合は削除してください。その後、新しいセッションでは再びサーバーのチェックが使用されます。`CLAUDE_CODE_AUTO_MODE_SERVER` は一時的な設定であり、今後のリリースで削除される可能性があります。

[2027 年 2 月 16 日](#when-the-fallback-ends)より前は、`CLAUDE_CODE_AUTO_MODE_SERVER` が未設定の状態で `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定すると、[プレリリース機能を無効にする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#disable-pre-release-capabilities)で説明されている場合を除き、サーバーのチェックはオフになります。

### Claude Code 独自の分類器リクエストが終了する時期

2027年2月16日 18:00 UTC 以降、`CLAUDE_CODE_AUTO_MODE_SERVER=0` を設定している場合、Claude Code v2.1.345 以降は、どのプロバイダーでも独自の分類器リクエストを送信しなくなります。また、同日以降、[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)以外では、Claude Code はこの `0` を無視し、チェックが必要な各アクションのチェックをサーバーに依頼します。ほとんどのアクションでこれらのチェックを回避するには、[Manual モードまたは Accept edits モード](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を使用してください。

Anthropic API を直接または `ANTHROPIC_BASE_URL` 経由で使用している場合も、2027 年 2 月 16 日以降は `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定していてもサーバーのチェックはオンのままになります。ゲートウェイの背後では、`CLAUDE_CODE_AUTO_MODE_SERVER` の設定値にかかわらず、すでに[承認プロンプト](#stop-approval-prompts-behind-a-gateway)または拒否が Claude Code 独自の分類器リクエストに代わる場合があります。

#### auto モードのチェックを維持する

auto モードのチェックを維持するには、2027 年 2 月 16 日より前に次の手順を実行してください。

1. 実行しているすべての Claude Code を、[各インストール方法の手順](https://code.claude.com/docs/ja/errors.md#claude-code-does-not-support-this-model)に従って v2.1.345 以降に更新します。同日以降、それより前のバージョンでは、権限プロンプト、拒否、または[リクエストエラー](https://code.claude.com/docs/ja/errors.md#auto-mode-needs-a-newer-version-of-claude-code)が表示される場合があります。
2. [承認プロンプトや拒否を止める手順](#stop-approval-prompts-behind-a-gateway)に従います。
3. 構成でサーバーのチェックが行われるかどうかを確認するには、[auto モードのチェックをデバッグする](https://code.claude.com/docs/ja/llm-gateway-protocol.md#debug-auto-mode-checks)の説明に従って v2.1.345 以降でテストします。このセクションでは、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を必要とするゲートウェイについても説明しています。

#### サーバーのチェックがないセッション

2027 年 2 月 16 日以降、次のようなセッションでは、auto モードがチェックするはずのアクションをユーザーが承認するか、[Claude Code がそれらを拒否します](#stop-approval-prompts-behind-a-gateway)。

* Anthropic が[サポートしていない](https://code.claude.com/docs/ja/llm-gateway) Claude 以外のモデルを使用するセッション
* [チェックに必要なもの](#make-the-session-eligible)を転送しないゲートウェイの背後にあるセッション
* [チェックがまだ提供されていないリージョン](#why-the-notice-appears)のセッション

auto モードがチェックするアクションには、何かを変更するシェルコマンドが含まれます。読み取り専用のアクションと作業ディレクトリ内のほとんどのファイル編集は、[保護されたパス](https://code.claude.com/docs/ja/permission-modes.md#protected-paths)を除き、引き続き確認なしで実行されます。

サーバーのチェックがないセッションでは、[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)が auto モードのチェックを使用する場合にも、同じ承認プロンプトまたは拒否が表示されます。これらを避けるには、[権限モードを切り替える](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)ことができます。`-p` および Agent SDK の実行では、許可ルールとともに [`dontAsk` モード](https://code.claude.com/docs/ja/permission-modes#allow-only-pre-approved-tools-with-dontask-mode)を使用できます。

## ダイアログが表示される理由

Pro、Max、Ultra、Team プランではダイアログが表示されることはありません。どのセッションがサーバーに分類器チェックをリクエストするかについては、[サーバー側分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)を参照してください。ダイアログが表示される場合は、以下の通常の原因を確認してください：

* **LLM ゲートウェイまたはプロキシがパスに存在する**：リクエストヘッダーを削除または書き換える、認識しないリクエストフィールドを削除する、またはレスポンスを編集するもの。その場合、サーバーはチェックのリクエストを受け取らないか、Claude Code はレスポンスを受け取りません。設定またはレスポンスがゲートウェイを特定する場合、ダイアログはそれに名前を付けます。
* **サーバー側チェックがまだプラットフォーム、リージョン、または認証情報に到達していない**：プラットフォームまたはリージョンがチェックを実行するかどうかは、そのプラットフォームのロールアウトに依存します。ダイアログが表示され、パスにゲートウェイまたはプロキシがなく、ダイアログが表示され続ける場合、これが原因である可能性が高いです。確認するには、サポートまたは会社の管理者に連絡するか、`/feedback` で報告してください。

auto mode のセッションをチェックするには、Claude Code プロンプトで `/status` を実行します。その **Auto mode server** 行は、サーバーのチェックがセッションのアクションを決定している間は `Enabled` と表示され、セッションがフォールバックした後は `Disabled` と表示されます。

ゲートウェイがレスポンスを短縮したり、Claude Code が読み取れない形式にレスポンスを書き換えたりする場合、このダイアログの代わりに判定がない拒否が表示されます。[サーバー側分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)を参照してください。

## 使用状況データで分類器のリクエストを見つける

API キー、[クラウドアカウント](https://code.claude.com/docs/ja/third-party-integrations.md)、Enterprise の `/login` サインインなどの認証情報を使用している場合、v2.1.326 以降では `/usage` と OpenTelemetry の合計に Claude Code 自身の分類器のリクエストが含まれます。

* **ターミナルの [`/usage`](https://code.claude.com/docs/ja/costs#track-your-costs) ダイアログ**: `Usage by model` ラベルの下で[分類器のモデル](https://code.claude.com/docs/ja/permission-modes.md#default-classifier-model)（デフォルトでは Claude Sonnet 5）を探します。この行には、そのモデルのその他の使用量も含まれます。
* **[コスト](https://code.claude.com/docs/ja/monitoring-usage.md#cost-counter)メトリクスと[トークン](https://code.claude.com/docs/ja/monitoring-usage.md#token-counter)メトリクス**: `query_source` 属性で `"auxiliary"` をフィルタリングし、`model` 属性でグループ化します。結果には、分類器のモデルによるその他の `"auxiliary"` の使用量も含まれます。
* **[`api_request` イベント](https://code.claude.com/docs/ja/monitoring-usage#api-request-event)**: 個々のリクエストを確認するには、`query_source` 属性で `"auto_mode"` をフィルタリングします。結果には、その他の auto モードのチェックが含まれる場合があります。Claude Code v2.1.349 以降が必要です。

個々のリクエストは[セッショントランスクリプト](https://code.claude.com/docs/ja/sessions.md#where-transcripts-are-stored)には記録されません。

## 関連リソース

* [Auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)：Auto モードとは何か、およびデフォルトでブロックされるもの
* [サーバー側分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)：どのセッションがサーバーにアクションをチェックするよう要求するか、および各セッションに必要な Claude Code バージョン
* [ゲートウェイ互換性ガイド](https://code.claude.com/docs/ja/llm-gateway-protocol.md#feature-pass-through)：ゲートウェイがヘッダーまたはボディフィールドを削除した場合に何が破損するか
* [The server returned no safety verdict](https://code.claude.com/docs/ja/errors.md#the-server-returned-no-safety-verdict)：サーバーがアクションに対して判定を与えない場合に表示される拒否
* [コストを効果的に管理する](https://code.claude.com/docs/ja/costs.md)：トークン使用量を追跡し、Claude Code コストを削減する
