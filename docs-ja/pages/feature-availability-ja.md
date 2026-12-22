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

# 機能の利用可能性

> Anthropic の各サブスクリプションプラン、Anthropic Console、および Amazon Bedrock や Google Cloud などのクラウドプロバイダーで利用可能な Claude Code 機能を比較します。

Claude Code CLI はすべてのプロバイダーで動作します。プロバイダーごとのセットアップ手順については、[エンタープライズデプロイ概要](https://code.claude.com/docs/ja/third-party-integrations.md)を参照してください。プロバイダーで不足している機能に直接進みたい場合は、[プロバイダー別サマリー](#summary-by-provider)タブを参照してください。

以下の表では、✓ は利用可能、✗ は利用不可、「注を参照」は部分的なサポートについての脚注にリンクしています。✓ の後の修飾子は、その部分集合への利用可能性を絞り込み、「管理者が有効化」は、組織管理者がそれをオンにするまで機能がオフであることを意味します。

## モデルプロバイダー別の利用可能性

認証方法によって、Claude Code が利用できる機能が決まります。利用中のプロバイダーで使えない機能の一覧は、[プロバイダー別の概要](#summary-by-provider)のタブを参照してください。表の中で該当する列を見つけるには、次を参考にしてください。

* **Claude サブスクリプション**：Pro、Max、Ultra、Team、または Enterprise プランの claude.ai アカウントでサインインしている場合
* **Anthropic Console**：Anthropic API キーで認証しているか、[API キーなしで Console アカウントにサインイン](https://code.claude.com/docs/ja/authentication.md#sign-in-without-an-api-key)している場合
* **Amazon Bedrock**：Amazon Bedrock のモデルカタログから Claude モデルを使用し、`CLAUDE_CODE_USE_BEDROCK` を設定している場合。[Mantle エンドポイント](https://code.claude.com/docs/ja/amazon-bedrock.md#use-the-mantle-endpoint)（`CLAUDE_CODE_USE_MANTLE`）もこの列に含まれます
* **Claude Platform on AWS**：AWS Marketplace を通じて Claude を購入しているものの Anthropic API を呼び出しており、`CLAUDE_CODE_USE_ANTHROPIC_AWS` を設定している場合
* **Google Cloud（Anthropic 管理）**：[Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md) を使用し、`CLAUDE_CODE_USE_ANTHROPIC_GOOGLE_CLOUD` を設定している場合。Google Cloud プロジェクトを通じて、Anthropic が運営する Claude API にアクセスします。2 つの Google Cloud のサービスを見分けるには、[どちらのサービスを使用していますか？](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview#which-offering-are-you-using)を参照してください
* **Google Cloud（Google 管理）**：Google Cloud の Agent Platform（旧 Vertex AI）の一部として Google が運営。`CLAUDE_CODE_USE_VERTEX` を設定し、Claude Models on Google Cloud (Google managed) を使用します
* **Microsoft Foundry**：Anthropic が運営。`CLAUDE_CODE_USE_FOUNDRY` を設定します

### すべてのプロバイダーで利用できる機能

次の機能はすべてのプロバイダーで動作します。

* [CLI](https://code.claude.com/docs/ja/quickstart.md) と [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md)
* [VS Code](https://code.claude.com/docs/ja/vs-code.md) および [JetBrains](https://code.claude.com/docs/ja/jetbrains.md) 拡張機能
* [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)、[フック](https://code.claude.com/docs/ja/hooks-guide.md)、[コマンド](https://code.claude.com/docs/ja/commands.md)、[スキル](https://code.claude.com/docs/ja/skills.md)
* [CLAUDE.md メモリ](https://code.claude.com/docs/ja/memory.md)、[プラグイン](https://code.claude.com/docs/ja/plugins/overview.md)、[MCP サーバー](https://code.claude.com/docs/ja/mcp.md)
* [チェックポイント](https://code.claude.com/docs/ja/checkpointing.md)、[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)、[ワークフロー](https://code.claude.com/docs/ja/workflows.md)
* [OpenTelemetry メトリクス](https://code.claude.com/docs/ja/monitoring-usage.md)と[管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)

次の機能にはプロバイダー固有の違いがあります。

* **MCP サーバー**：[claude.ai のコネクタ](https://code.claude.com/docs/ja/mcp.md#use-mcp-servers-from-claude-ai)は、claude.ai サブスクリプションが有効な認証方法である場合にのみ読み込まれます。[ツール検索](https://code.claude.com/docs/ja/mcp.md#configure-tool-search)は、Microsoft Foundry の [Azure でホストされるデプロイ](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)ではサポートされていません。Google Cloud（Google 管理）では、Claude Opus 4.5、Claude Sonnet 4.5、Claude Haiku 4.5 より前のモデルではツール検索がサポートされていません
* **サブエージェント**：親の会話で Fable を実行している場合、組み込みの [Explore サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#built-in-subagents)は、Claude サブスクリプション、Anthropic Console アカウント、または `ANTHROPIC_BASE_URL` 経由で接続する [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を使用している場合は Opus で実行されます。Claude Platform on AWS を含むその他のプロバイダーでは、Fable で実行されます
* **[コマンド](https://code.claude.com/docs/ja/commands.md#all-commands)**：
  * `/design-sync` と、`claude import` サブコマンド形式を持つ `/import` は、クラウドプロバイダー上および [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway#availability-and-limitations)経由では利用できません
  * `/voice` には claude.ai アカウントが必要です
  * `/list-agents` とそのエイリアス `/peers` は、[セッション間メッセージングが有効になっている](https://code.claude.com/docs/ja/cross-session-messaging.md#availability)セッションでのみ利用できます

### Claude サブスクリプションが必要な機能

次の機能には claude.ai アカウントでのサインインが必要で、Anthropic Console の API キーやサードパーティプロバイダーからは利用できません。

* [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)とモバイル版 Claude Code
* [Claude Code Desktop](https://code.claude.com/docs/ja/desktop.md)
* [クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)（`/schedule`）
* [Ultrareview](https://code.claude.com/docs/ja/ultrareview.md)
* [Code Review](https://code.claude.com/docs/ja/code-review.md)：Team および Enterprise プラン
* [PR Steward](https://code.claude.com/docs/ja/pr-steward.md)：Team および Enterprise プラン
* [Claude Approvals](https://code.claude.com/docs/ja/approvals.md)：Team および Enterprise プラン
* [Remote Control](https://code.claude.com/docs/ja/remote-control.md)
* [MCP イベント](https://code.claude.com/docs/ja/mcp.md#mcp-events)
* [Chrome 拡張機能](https://code.claude.com/docs/ja/chrome.md)
* [コンピューター操作](https://code.claude.com/docs/ja/computer-use.md)
* [アーティファクト](https://code.claude.com/docs/ja/artifacts.md)：Pro、Max、Ultra、Team、Enterprise プラン
* [音声入力](https://code.claude.com/docs/ja/voice-dictation.md)
* [`/access` コマンド](https://code.claude.com/docs/ja/commands#all-commands)
* [`/eval-builder` コマンド](https://code.claude.com/docs/ja/eval-builder)

Desktop は部分的な例外です。[ゲートウェイのルーティングはアプリ内で、または管理者が設定できます](https://code.claude.com/docs/ja/llm-gateway-connect.md#desktop-app)。[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview) でも、[サポートされているクラウドプロバイダー](https://claude.com/docs/third-party/claude-desktop/configuration#inferenceprovider)またはセルフホストの LLM ゲートウェイ上で Code タブを実行できます。また、Anthropic Console の API キーを使用して [Claude API](https://claude.com/docs/third-party/claude-desktop/claude-api) 上で Code タブを実行することもできます。これらの機能のプラン別の利用可能性については、[サブスクリプションプラン別の利用可能性](#availability-by-subscription-plan)を参照してください。

### プロバイダーによって異なる CLI の機能

次の機能はローカルの CLI で動作しますが、すべてのプロバイダーが提供しているわけではないサーバー側の機能に依存しています。

<table>
  <thead>
    <tr>
      <th>機能</th>
      <th>Claude サブスクリプション</th>
      <th>Anthropic Console</th>
      <th>Amazon Bedrock</th>
      <th>Claude Platform on AWS</th>
      <th>Google Cloud（Anthropic 管理）</th>
      <th>Google Cloud（Google 管理）</th>
      <th>Microsoft Foundry</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>[Web 検索](https://code.claude.com/docs/ja/tools-reference.md#websearch-tool-behavior)</td>
      <td>✓</td>
      <td>✓</td>
      <td>✗</td>
      <td>✓</td>
      <td>✓</td>
      <td>注を参照 <sup>[1](#fn1)</sup></td>
      <td>✓</td>
    </tr>

    <tr>
      <td>[fast mode](https://code.claude.com/docs/ja/fast-mode.md)</td>
      <td>✓（Team および Enterprise では [Owner による有効化](https://code.claude.com/docs/ja/fast-mode.md#enable-fast-mode-for-your-organization)が必要）</td>
      <td>✓（Opus 5 ではプロビジョニングが必要）</td>
      <td>✗</td>
      <td>✗</td>
      <td>✓（[条件付き](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed)）</td>
      <td>✓（[条件付き](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-on-agent-platform)）</td>
      <td>✗</td>
    </tr>

    <tr>
      <td>[auto モード](https://code.claude.com/docs/ja/auto-mode-config.md)</td>
      <td>✓</td>
      <td>✓</td>
      <td>✓ <sup>[2](#fn2)</sup></td>
      <td>✓</td>
      <td>✓</td>
      <td>✓ <sup>[2](#fn2)</sup></td>
      <td>✓ <sup>[2](#fn2)</sup></td>
    </tr>

    <tr>
      <td>[Advisor](https://code.claude.com/docs/ja/advisor.md)（非推奨）：2027 年 1 月以降オフになります</td>
      <td>✓</td>
      <td>✓</td>
      <td>✗</td>
      <td>✓（Claude Code v2.1.300 以降）</td>
      <td>✓（Claude Code v2.1.300 以降）</td>
      <td>✗</td>
      <td>✗</td>
    </tr>

    <tr>
      <td>[Code Mode](https://code.claude.com/docs/ja/code-mode.md)</td>
      <td>✓（実験的、[要件あり](https://code.claude.com/docs/ja/code-mode.md#requirements)）</td>
      <td>✓（実験的、[要件あり](https://code.claude.com/docs/ja/code-mode.md#requirements)）</td>
      <td>✓（実験的、[要件あり](https://code.claude.com/docs/ja/code-mode.md#requirements)）</td>
      <td>✓（実験的、[要件あり](https://code.claude.com/docs/ja/code-mode.md#requirements)）</td>
      <td>✓（実験的、[要件あり](https://code.claude.com/docs/ja/code-mode.md#requirements)）</td>
      <td>✓（実験的、[要件あり](https://code.claude.com/docs/ja/code-mode.md#requirements)）</td>
      <td>✓（実験的、[要件あり](https://code.claude.com/docs/ja/code-mode.md#requirements)）</td>
    </tr>

    <tr>
      <td>[セッション間メッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)</td>
      <td>✓ <sup>[5](#fn5)</sup></td>
      <td>✓（同一マシン） <sup>[5](#fn5)</sup></td>
      <td>✓（同一マシン） <sup>[5](#fn5)</sup></td>
      <td>✓（同一マシン） <sup>[5](#fn5)</sup></td>
      <td>✓（同一マシン） <sup>[5](#fn5)</sup></td>
      <td>✓（同一マシン） <sup>[5](#fn5)</sup></td>
      <td>✓（同一マシン） <sup>[5](#fn5)</sup></td>
    </tr>

    <tr>
      <td>[チャネル](https://code.claude.com/docs/ja/channels.md)</td>
      <td>✓</td>
      <td>✓</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
    </tr>

    <tr>
      <td>[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md)</td>
      <td>✓</td>
      <td>✓</td>
      <td>✓</td>
      <td>✗</td>
      <td>✗</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>[GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md)</td>
      <td>✓</td>
      <td>✓</td>
      <td>✓</td>
      <td>✓</td>
      <td>✓</td>
      <td>✓</td>
      <td>✓</td>
    </tr>
  </tbody>
</table>

### 管理と分析

組織レベルの制御と使用状況の可視化です。

<table>
  <thead>
    <tr>
      <th>機能</th>
      <th>Claude サブスクリプション</th>
      <th>Anthropic Console</th>
      <th>Amazon Bedrock</th>
      <th>Claude Platform on AWS</th>
      <th>Google Cloud（Anthropic 管理）</th>
      <th>Google Cloud（Google 管理）</th>
      <th>Microsoft Foundry</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>[分析ダッシュボードと API](https://code.claude.com/docs/ja/analytics.md)</td>
      <td>✓（ダッシュボード：Team および Enterprise、API：Enterprise）</td>
      <td>✓ <sup>[4](#fn4)</sup></td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
    </tr>

    <tr>
      <td>[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)</td>
      <td>✓（Team および Enterprise）</td>
      <td>[プラットフォームの利用可能性](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)を参照</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
    </tr>

    <tr>
      <td>[Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md)</td>
      <td>✓（条件を満たす Enterprise アカウント）</td>
      <td>✓（条件を満たすアカウント）</td>
      <td>注を参照 <sup>[3](#fn3)</sup></td>
      <td>✓（条件を満たすアカウント）</td>
      <td>✓（リクエストに応じて）</td>
      <td>注を参照 <sup>[3](#fn3)</sup></td>
      <td>注を参照 <sup>[3](#fn3)</sup></td>
    </tr>
  </tbody>
</table>

<sup>1</sup> Google Cloud（Google 管理）では、Web 検索は Opus 4、Sonnet 4、Haiku 4.5 以降のモデルで利用できます。\

<sup>2</sup> Amazon Bedrock、Google Cloud（Google 管理）、Microsoft Foundry で Opus 4.6 または Sonnet 4.6 を使用して auto モードを利用するには、Claude Code v2.1.328 以降が必要です。Haiku 5.5 の場合は v2.1.293 以降が必要です。サポートされているモデルについては、[Bedrock、Agent Platform、Foundry での auto モード](https://code.claude.com/docs/ja/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry)を参照してください。\

<sup>3</sup> クラウドプロバイダーとの契約に従います。\

<sup>4</sup> ダッシュボードと API のみです。[コントリビューションメトリクス](https://code.claude.com/docs/ja/analytics.md#enable-contribution-metrics)には claude.ai の Team または Enterprise 組織が必要です。\

<sup>5</sup> macOS および Linux（WSL 2 内の Linux を含む）では Claude Code v2.1.224 以降が必要です。ネイティブの Windows では Claude Code v2.1.234 以降が必要です。API キー認証の場合、メッセージングは同一マシン内に限られます。Amazon Bedrock、Claude Platform on AWS、Google Cloud（Anthropic 管理）、Google Cloud（Google 管理）、Microsoft Foundry では、メッセージングは同一マシン内に限られ、Claude Code v2.1.248 以降が必要です。Claude が[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)や他のマシン上のセッションを見つけられるのは、[Remote Control](https://code.claude.com/docs/ja/remote-control.md) に接続されたセッションからのみです。接続するには、claude.ai でのサインインと、その他の [Remote Control の要件](https://code.claude.com/docs/ja/remote-control.md#requirements)を満たす必要があります。[他のマシン上のセッションにメッセージを送る](https://code.claude.com/docs/ja/cross-session-messaging.md#message-sessions-on-other-machines)を参照してください。

> [!NOTE]
>
> [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)経由で認証する場合、機能の利用可能性はゲートウェイの転送先である基盤プロバイダーと同じになります。ただし、Claude Code 自体がオフにする機能は除きます。`ANTHROPIC_BASE_URL` が `api.anthropic.com` 以外のホストを指している場合、ゲートウェイが何を転送するかにかかわらず、Claude Code は [Remote Control](https://code.claude.com/docs/ja/remote-control.md#requirements) などの機能をオフにします。[Advisor](https://code.claude.com/docs/ja/advisor.md#requirements) などの一部の機能は、ゲートウェイがリクエストをそのままの形で転送する場合にのみ動作します。
>
> Amazon Bedrock 形式または Agent Platform 形式のゲートウェイ、`ANTHROPIC_BASE_URL` ゲートウェイ、Claude apps ゲートウェイでのサインインの間で、Claude Code が送信するリクエストがどのように異なるかについては、[接続方法別のクライアントの動作](https://code.claude.com/docs/ja/llm-gateway-protocol.md#how-the-connection-method-changes-client-behavior)を参照してください。

### プロバイダー別の概要

各タブには、そのプロバイダーで利用できない機能や部分的にサポートされている機能と、代替手段がある場合はその代替手段を記載しています。[プロバイダー固有の違い](#features-available-on-every-provider)も参照してください。Amazon Bedrock、Google Cloud（Google 管理）、Microsoft Foundry、Claude Platform on AWS では、Anthropic へのエラーレポートとテレメトリはデフォルトでオフになっています。それでも Anthropic に送信される通信と、オプトアウトの方法については、[API プロバイダー別のデフォルトの動作](https://code.claude.com/docs/ja/data-usage.md#default-behaviors-by-api-provider)を参照してください。

> [tab] Amazon Bedrock
>
> \*\*利用不可：\*\*すべての [Claude サブスクリプションが必要な機能](#features-that-require-a-claude-subscription)に加え、[Web 検索](https://code.claude.com/docs/ja/tools-reference.md#websearch-tool-behavior)、[fast mode](https://code.claude.com/docs/ja/fast-mode.md)、[Advisor](https://code.claude.com/docs/ja/advisor.md)、[チャネル](https://code.claude.com/docs/ja/channels.md)、[分析ダッシュボード](https://code.claude.com/docs/ja/analytics.md)、[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、[`/design-sync` および `/import` コマンド](https://code.claude.com/docs/ja/commands#all-commands)。
>
> **部分的なサポート：**
>
> * [Desktop](https://code.claude.com/docs/ja/desktop.md)：[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview) 経由のみ
> * [auto モード](https://code.claude.com/docs/ja/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry)：Opus 4.6 と Sonnet 4.6 には Claude Code v2.1.328 以降、Haiku 5.5 には v2.1.293 以降が必要
> * [セッション間メッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)：このマシン上の自分のセッション間のみ <sup>[5](#fn5)</sup>
> * [Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md)：AWS との契約に従います
>
> \*\*代替手段：\*\*スケジュール設定には、`/schedule` の代わりに [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks) を使用します。クラウドセッションの代わりには、[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) または [GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md) を使用します。Web 上の情報を調べるには、特定の URL を指定して [WebFetch ツール](https://code.claude.com/docs/ja/tools-reference.md#webfetch-tool-behavior)を使用します。

> [tab] Claude Platform on AWS
>
> \*\*利用不可：\*\*すべての [Claude サブスクリプションが必要な機能](#features-that-require-a-claude-subscription)に加え、[fast mode](https://code.claude.com/docs/ja/fast-mode.md)、[チャネル](https://code.claude.com/docs/ja/channels.md)、[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md)、[分析ダッシュボード](https://code.claude.com/docs/ja/analytics.md)、[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、[`/design-sync` および `/import` コマンド](https://code.claude.com/docs/ja/commands#all-commands)。
>
> **Amazon Bedrock では利用できないが、こちらでは利用可能：**[Web 検索](https://code.claude.com/docs/ja/tools-reference.md#websearch-tool-behavior)、および Claude Code v2.1.300 以降での [Advisor](https://code.claude.com/docs/ja/advisor.md)。
>
> **部分的なサポート：**
>
> * [Desktop](https://code.claude.com/docs/ja/desktop.md)：[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/configuration#inferenceprovider) 経由。Claude Desktop v19.9903.0 以降が必要
> * [セッション間メッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)：このマシン上の自分のセッション間のみ <sup>[5](#fn5)</sup>
>
> \*\*代替手段：\*\*スケジュール設定には、`/schedule` の代わりに [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks) を使用します。クラウドセッションの代わりには、[GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md) を使用します。

> [tab] Google Cloud（Anthropic 管理）
>
> \*\*利用不可：\*\*すべての [Claude サブスクリプションが必要な機能](#features-that-require-a-claude-subscription)に加え、[チャネル](https://code.claude.com/docs/ja/channels.md)、[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md)、[分析ダッシュボード](https://code.claude.com/docs/ja/analytics.md)、[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、[`/design-sync` および `/import` コマンド](https://code.claude.com/docs/ja/commands#all-commands)。
>
> \*\*Google Cloud（Google 管理）では利用できないが、こちらでは利用可能：\*\*Claude Code v2.1.300 以降での [Advisor](https://code.claude.com/docs/ja/advisor.md)。
>
> **部分的なサポート：**
>
> * [Desktop](https://code.claude.com/docs/ja/desktop.md)：[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/configuration#inferenceprovider) 経由。Claude Desktop v19.9903.0 以降が必要
> * [fast mode](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed)：Opus 5.5 以降と Fable 5.2
> * [セッション間メッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)：このマシン上の自分のセッション間のみ <sup>[5](#fn5)</sup>
> * [Zero Data Retention](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed#data-retention)：リクエストに応じて利用可能です。Anthropic のアカウント担当者にお問い合わせください
>
> \*\*代替手段：\*\*スケジュール設定には、`/schedule` の代わりに [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks) を使用します。

> [tab] Google Cloud（Google 管理）
>
> Google Cloud の Agent Platform で Claude Code を使用するために `CLAUDE_CODE_USE_VERTEX` を設定している場合は、このプロバイダーを使用しています。
>
> \*\*利用不可：\*\*すべての [Claude サブスクリプションが必要な機能](#features-that-require-a-claude-subscription)に加え、[Advisor](https://code.claude.com/docs/ja/advisor.md)、[チャネル](https://code.claude.com/docs/ja/channels.md)、[分析ダッシュボード](https://code.claude.com/docs/ja/analytics.md)、[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、[`/design-sync` および `/import` コマンド](https://code.claude.com/docs/ja/commands#all-commands)。
>
> **部分的なサポート：**
>
> * [Desktop](https://code.claude.com/docs/ja/desktop.md)：[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview) 経由
> * [Web 検索](https://code.claude.com/docs/ja/tools-reference.md#websearch-tool-behavior)：Opus 4、Sonnet 4、Haiku 4.5 以降のモデル
> * [fast mode](https://code.claude.com/docs/ja/fast-mode.md#use-fast-mode-on-agent-platform)：グローバルリージョン、および US と EU のマルチリージョンでの Opus 5.6 と Fable 5.2。Agent Platform が fast mode を拒否した場合は標準速度
> * [auto モード](https://code.claude.com/docs/ja/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry)：Opus 4.6 と Sonnet 4.6 には Claude Code v2.1.328 以降、Haiku 5.5 には v2.1.293 以降が必要
> * [セッション間メッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)：このマシン上の自分のセッション間のみ <sup>[5](#fn5)</sup>
> * [Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md)：Google Cloud との契約に従います
>
> \*\*代替手段：\*\*スケジュール設定には、`/schedule` の代わりに [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks) を使用します。クラウドセッションの代わりには、[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) または [GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md) を使用します。

> [tab] Microsoft Foundry
>
> \*\*利用不可：\*\*すべての [Claude サブスクリプションが必要な機能](#features-that-require-a-claude-subscription)に加え、[fast mode](https://code.claude.com/docs/ja/fast-mode.md)、[Advisor](https://code.claude.com/docs/ja/advisor.md)、[チャネル](https://code.claude.com/docs/ja/channels.md)、[分析ダッシュボード](https://code.claude.com/docs/ja/analytics.md)、[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)、[`/design-sync` および `/import` コマンド](https://code.claude.com/docs/ja/commands#all-commands)。
>
> **部分的なサポート：**
>
> * [Desktop](https://code.claude.com/docs/ja/desktop.md)：[Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview) 経由のみ
> * [auto モード](https://code.claude.com/docs/ja/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry)：Opus 4.6 と Sonnet 4.6 には Claude Code v2.1.328 以降、Haiku 5.5 には v2.1.293 以降が必要
> * [セッション間メッセージング](https://code.claude.com/docs/ja/cross-session-messaging.md)：このマシン上の自分のセッション間のみ <sup>[5](#fn5)</sup>
> * [Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md)：Azure との契約に従います
>
> \*\*代替手段：\*\*スケジュール設定には、`/schedule` の代わりに [`/loop`](https://code.claude.com/docs/ja/scheduled-tasks) を使用します。クラウドセッションの代わりには、[GitHub Actions](https://code.claude.com/docs/ja/github-actions.md) または [GitLab CI/CD](https://code.claude.com/docs/ja/gitlab-ci-cd.md) を使用します。

> [tab] Anthropic Console
>
> \*\*利用不可：\*\*すべての [Claude サブスクリプションが必要な機能](#features-that-require-a-claude-subscription)。
>
> [プロバイダーによって異なる CLI の機能](#cli-capabilities-that-vary-by-provider)はすべて利用できますが、Claude Opus 5 で [fast mode](https://code.claude.com/docs/ja/fast-mode.md) を使用するには[プロビジョニングされたアクセス](https://code.claude.com/docs/ja/fast-mode.md#enable-fast-mode-for-your-organization)が必要です。claude.ai の Team または Enterprise 組織で構成した[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)は、Console の API キーで認証するセッションには適用されません。それらのセッションにも適用する方法については、[プラットフォームの利用可能性](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)を参照してください。
>
> **部分的なサポート：**
>
> * [Desktop](https://code.claude.com/docs/ja/desktop.md)：[Claude API を使用した Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/claude-api) 経由

## サブスクリプションプラン別の利用可能性

クラウドプロバイダーまたは Anthropic Console API キーを通じて認証する場合、このセクションは適用されません。claude.ai アカウントでサインインすると、プランによって以下の機能の利用可能性が決まります。

[HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md)が適用されている Enterprise 組織では、この表の一部の機能が無効になります。

| 機能 | Pro | Max | Ultra | Team | Enterprise |
| :- | :- | :- | :- | :- | :- |
| [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) | ✓ | ✓ | ✓ | ✓ | ✓ <sup>[6](#fn6)</sup> |
| [クラウドスケジュールタスク](https://code.claude.com/docs/ja/routines.md) | ✓ | ✓ | ✓ | ✓ | ✓ |
| [`/big-bets`](https://code.claude.com/docs/ja/claude-code-on-the-web#big-bets) | ✗ | ✓ | ✓ | [Premium シート](https://support.claude.com/en/articles/9266767-what-is-the-team-plan) | Owner が有効化 <sup>[6](#fn6)</sup> |
| [Remote Control](https://code.claude.com/docs/ja/remote-control.md) | ✓ | ✓ | ✓ | Owner が有効化 | Owner が有効化 |
| 音声通話（[Desktop、claude.ai/code](https://code.claude.com/docs/ja/desktop.md#talk-to-claude-in-a-voice-call)、および[モバイルのクラウドセッション](https://code.claude.com/docs/ja/mobile.md#start-and-monitor-cloud-sessions)） | ✓ | ✓ | ✓ | ✓ | ✗ |
| [チャネル](https://code.claude.com/docs/ja/channels.md) | ✓ | ✓ | ✓ | 管理者が有効化 | 管理者が有効化 |
| [MCP サーバーからのスキル](https://code.claude.com/docs/ja/mcp.md#requirements-for-skills-from-mcp-servers) | ✓ | ✓ | ✓ | 管理者が有効化 | 管理者が有効化 |
| [MCP イベント](https://code.claude.com/docs/ja/mcp.md#mcp-events) | ✓ | ✓ | ✓ | ✗ | ✗ |
| Computer use（[CLI](https://code.claude.com/docs/ja/computer-use.md)） | ✓ | ✓ | ✓ | Owner が有効化 | Owner が有効化 |
| [Code Review](https://code.claude.com/docs/ja/code-review.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [PR Steward](https://code.claude.com/docs/ja/pr-steward.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [Claude Approvals](https://code.claude.com/docs/ja/approvals.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [アーティファクト](https://code.claude.com/docs/ja/artifacts.md) | ✓ | ✓ | ✓ | ✓ | ✓ |
| [アナリティクスダッシュボードと貢献メトリクス](https://code.claude.com/docs/ja/analytics.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [Enterprise Analytics API](https://code.claude.com/docs/ja/analytics.md#access-data-programmatically) | ✗ | ✗ | ✗ | ✗ | ✓ |
| [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [SSO](https://support.claude.com/en/articles/9266767-what-is-the-team-plan) | ✗ | ✗ | ✗ | ✓ | ✓ |
| SCIM | ✗ | ✗ | ✗ | ✗ | ✓ |
| [Compliance API](https://platform.claude.com/docs/en/api/compliance) | ✗ | ✗ | ✗ | ✗ | ✓ |
| [Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md) | ✗ | ✗ | ✗ | ✗ | ✓ <sup>[7](#fn7)</sup> |

<sup>6</sup> Enterprise では、[Claude Code を含むシート](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan)が必要です。[クラウド上で Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を参照してください。\

<sup>7</sup> 標準 Enterprise プランに含まれていません。適格なアカウントについては Anthropic による個別の有効化が必要です。[Zero Data Retention](https://code.claude.com/docs/ja/zero-data-retention.md)を参照してください。

価格設定と完全なプラン比較については、[Team プラン](https://support.claude.com/en/articles/9266767-what-is-the-team-plan)と [Enterprise プラン](https://support.claude.com/en/articles/9797531-what-is-the-enterprise-plan)を参照してください。

### Ultra プラン

Ultra は Max 20x プランの新しい名称であり、Max は Max 5x の新しい名称です。現在のプランを確認するには、claude.ai でサブスクリプションを確認してください。

Claude Code では、Max と Ultra の機能は同じであり、[利用可能性の表](#availability-by-subscription-plan)の Max 列と Ultra 列に記載されています。使用制限と価格については、[Claude の価格ページ](https://claude.com/pricing)を参照してください。

## モデルの利用可能性

プロバイダーとリージョンごとに利用可能な Claude モデルとコンテキストウィンドウサイズについては、[モデル設定](https://code.claude.com/docs/ja/model-config.md)と [モデル概要](https://platform.claude.com/docs/en/about-claude/models/overview)を参照してください。Vision、PDF 入力、および拡張思考はモデル機能であり Claude Code 機能ではなく、モデルを提供するすべてのプロバイダーで動作します。[プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md)はほとんどのプロバイダーで同じように動作します。Amazon Bedrock では、サポートはモデルによって異なります。

## 関連リソース

* [エンタープライズデプロイメント概要](https://code.claude.com/docs/ja/third-party-integrations.md)：プロバイダー全体で認証、請求、およびリージョンを比較
* プロバイダーセットアップガイド：[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、[Claude Models on Google Cloud（Anthropic managed）](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md)
* [プラットフォームと統合](https://code.claude.com/docs/ja/platforms.md)：CLI、Desktop、IDE 拡張機能、Web、モバイル、CI/CD を含む Claude Code が実行される場所
