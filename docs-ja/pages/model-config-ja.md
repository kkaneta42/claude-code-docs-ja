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

# モデル設定

> Claude Code が使用するモデル、effort レベル、拡張コンテキスト、自動圧縮ウィンドウを設定します

Claude Code は、[設定したモデル](#setting-your-model)でセッションを実行します。モデルを設定していない場合は、[アカウントのデフォルト](#default-model-setting)で実行します。たとえば次のような場合には、セッションが別のモデルで実行されることもあります。

* **モデルを管理する組織に所属している場合**: 管理者は[モデルをブロック](#restrict-model-selection)したり、[保存済みのモデルを上書きするデフォルトを設定](#organization-default-model)したりできます
* **モデルが利用できない場合、または安全性分類器がリクエストを警告した場合**: Claude Code は[フォールバックモデル](#fallback-models)に切り替えることがあります

セッション内で `/status` を実行すると使用中のモデルを確認でき、`/model` を実行するとモデルを変更できます。

## 利用可能なモデル

Claude Code の `model` 設定には、次のいずれかを設定できます。

* **モデルエイリアス**
* **モデル名**
  * Anthropic API: 完全な **[モデル名](https://platform.claude.com/docs/en/about-claude/models/overview)**
  * Amazon Bedrock: 推論プロファイル ID または ARN
  * Microsoft Foundry: デプロイ名
  * Google Cloud's Agent Platform: バージョン名

さまざまな種類の作業にどのモデルと effort レベルが適しているかについては、ブログの [Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) を参照してください。

> [!NOTE]
>
> `ANTHROPIC_BASE_URL` 変数はリクエストの送信先を変更します。LLM ゲートウェイ経由で Claude にルーティングするには、[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を参照してください。

### モデルエイリアス

モデルエイリアスを使用すると、正確なバージョン番号を覚えなくてもモデル設定を選択できます。

| モデルエイリアス | 動作 |
| - | - |
| **`default`** | `--model` フラグまたは `/model` コマンドで使用すると、[アカウントのランタイムデフォルト](#default-model-setting)に戻ります |
| **`best`** | `opus` と同じモデルを使用します |
| **`fable`** | 最も難しく長時間実行されるタスク向けに、[プロバイダーの Fable モデル](#fable-alias-resolution)を使用します |
| **`sonnet`** | 軽量で範囲が明確なタスクに適した Sonnet を使用します |
| **`opus`** | ほとんどのコーディングやその他の複雑なマルチステップの作業において推奨される出発点である Opus を使用します |
| **`haiku`** | シンプルなタスク向けに高速で効率的な Haiku モデルを使用します |
| **`sonnet[1m]`** | `sonnet` が Sonnet 4.6 に解決される場合、[100 万トークンのコンテキストウィンドウ](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)を備えた Sonnet を使用します。`sonnet` がネイティブで 1M ウィンドウを持つ Sonnet 5 以降にすでに解決される場合は効果がありません |
| **`opus[1m]`** | 長いセッション向けに [100 万トークンのコンテキストウィンドウ](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)を備えた Opus を使用します。`opus` がネイティブで 1M ウィンドウを持つ Opus 4.7 以降にすでに解決される場合は効果がありません |
| **`opusplan`** | plan モードでは `opus` を使用し、実行時には `sonnet` に切り替える特別なモード |

次の表は、各プロバイダーで各エイリアスがどのモデルバージョンになるかを示しています。

| プロバイダー | `opus` | `sonnet` | `haiku` |
| :- | :- | :- | :- |
| Anthropic API | Opus 5.6 | Sonnet 5.6 | Haiku 5.5 |
| [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md) | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| Amazon Bedrock（[Mantle](https://code.claude.com/docs/ja/amazon-bedrock.md#use-the-mantle-endpoint) を含む） | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| Google Cloud's Agent Platform、Microsoft Foundry | Opus 5.6 | Sonnet 5.6 | Haiku 4.5 |
| [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) | [ゲートウェイによって設定](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#which-opus-and-sonnet-versions-developers-get) | [ゲートウェイによって設定](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#which-opus-and-sonnet-versions-developers-get) | ゲートウェイが提供している場合は Haiku 4.5。それ以外の場合、v2.1.354 以降ではゲートウェイが提供している最新の Haiku |

次の場合、エイリアスがそれより前のモデルバージョンになることがあります。

* **Amazon Bedrock**: Mantle を使用している場合、または[リージョンで古いバージョンが維持されている](https://code.claude.com/docs/ja/amazon-bedrock.md#when-a-default-model-would-run-outside-your-region)場合
* **組織の制限**: 組織が[記載されているバージョンを許可していない](#organization-model-restrictions)場合
* **fast mode**: `opus` エイリアスを保存しており、[fast mode](https://code.claude.com/docs/ja/fast-mode.md#opus-5-6-and-fast-mode) がオンになっている場合

`fable` エイリアスは Fable 5.2 になり、[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) のセッションでは Fable 5 になります。

エイリアスは[時間の経過とともに更新されます](#version-history)。モデルバージョンを固定するには、完全な名前（例: `claude-opus-5-5`）を使用するか、エイリアスの環境変数（例: `ANTHROPIC_DEFAULT_OPUS_MODEL`）を設定してください。

> [!NOTE]
>
> Opus 5.6 と Sonnet 5.6 では Claude Code v2.1.354 以降を使用してください。アップグレードするには `claude update` を実行します。ゼロデータ保持での利用可否については、[ZDR でのモデルの利用可否](https://code.claude.com/docs/ja/zero-data-retention.md#model-availability-under-zdr)を参照してください。

#### Pro、Max、Ultra プランでの Sonnet 4.6

Pro、Max、または Ultra プランで `/model` から Sonnet 4.6 を選択できない場合に引き続き使用するには、`claude --model claude-sonnet-4-6` でセッションを開始します。Anthropic は 2026 年 12 月 17 日に、これらのプランの[モデルリストから Sonnet 4.6 を削除しました](https://support.claude.com/en/articles/18537562)。

[ユーザー設定](https://code.claude.com/docs/ja/settings.md#where-settings-live)に Sonnet 4.6 をモデルとして保存していた場合、Claude Code はその設定を `sonnet` エイリアスに変更することがあります。

その変更後、次にターミナルで Claude Code を起動すると、次のような通知が表示されます。

```text theme={null}
Your default is now Sonnet 5.6, as 4.6 left the model list
```

### Fable を使用する

[Claude Fable モデル](https://platform.claude.com/docs/en/about-claude/models/overview)は Claude Code で最も高性能なモデルであり、1 回の作業時間に収まらない規模のタスクに適しています。Fable が結果に向けて作業を続けるようにするには、[ゴールを設定](https://code.claude.com/docs/ja/goal.md)します。プロンプトの手法については、[Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2) を参照してください。

いずれの Fable モデルも、どのプランやプロバイダーにおいてもアカウント種別のデフォルトではありません。明示的に選択してください。

* **Fable 5.2**: `/model fable` を実行するか、`claude --model fable` で起動します。[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) のセッションでは、代わりに `/model claude-fable-5-2` を実行します。
* **Fable 5.1 または Fable 5**: モデル ID で選択します。Anthropic API では、`/model claude-fable-5-1` または `/model claude-fable-5` を実行するか、`claude --model claude-fable-5-1` で起動します。その他のプロバイダーでは、プロバイダーのモデル ID を使用するか、`ANTHROPIC_DEFAULT_FABLE_MODEL` で[固定](#pin-models-for-third-party-deployments)します。

Pro、Max、Ultra、Team、Enterprise プランでは、ユーザー設定に保存された `claude-fable-5-1` モデルは `fable` エイリアスに移行します。

* **Pro、Max、または Ultra プラン**: 移行は v2.1.321 以降を初めて実行したときに行われます。ターミナルでは、起動時のモデル行に `(auto-updated)` が一度表示されることがあります。
* **Team または Enterprise プラン**: 移行は組織の設定を待って行われるため、後の起動時に行われる場合もあれば、まったく行われない場合もあります。移行は次のセッションから適用され、`(auto-updated)` 行は表示されません。モデルを確認するには、`/model` を実行します。

移行後、Fable 5.2 に対して[レベルを設定](#adjust-effort-level)していない限り、セッションは Fable 5.2 のデフォルトの effort で開始されます。Console アカウント、サードパーティプロバイダー、およびプロジェクト設定、ローカル設定、管理設定では `claude-fable-5-1` が維持されます。

Fable モデルの安全性分類器によって警告されたリクエスト（主にサイバーセキュリティや生物学の分野）は、[自動モデルフォールバック](#automatic-model-fallback)をトリガーします。

> [!NOTE]
>
> Fable 5.2 には Claude Code v2.1.321 以降、Fable 5.1 には v2.1.257 以降が必要です。古いバージョンからこれらのモデルへのリクエストが失敗する場合は、[Claude Code does not support this model](https://code.claude.com/docs/ja/errors.md#claude-code-does-not-support-this-model) を参照してください。アップグレードするには `claude update` を実行します。ゼロデータ保持での利用可否については、[ZDR でのモデルの利用可否](https://code.claude.com/docs/ja/zero-data-retention.md#model-availability-under-zdr)を参照してください。

Anthropic API では、[`availableModels`](#restrict-model-selection) または[組織のモデル制限](#organization-model-restrictions)によって除外されない限り、Fable モデルは `/model` ピッカーに表示されます。組織が Fable をまったく使用できない場合（たとえば[ゼロデータ保持](https://code.claude.com/docs/ja/zero-data-retention.md#model-availability-under-zdr)の下にある場合）、その行はグレーアウトされた状態でピッカーに残り、理由が注記されます。

#### Fable と使用クレジット

プランやシート階層によっては、Fable の使用量がプランに含まれる上限から差し引かれるのではなく、[使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)に課金される場合があります。その場合、`/model` ピッカーの Fable の行に「Requires usage credits」と表示されます。使用クレジットを管理するには、[サブスクリプションに使用クレジットを追加する](https://code.claude.com/docs/ja/costs.md#add-usage-credits-to-your-subscription)を参照してください。

対話セッションでは、Claude Code が Fable の使用クレジットに関する同意プロンプトを表示することがあります。使用クレジットを使って Fable で続行するか、デフォルトモデルに切り替えることができます。プロンプトを閉じることもできます。

* `/model` で Fable モデルを選択した場合は、現在のモデルが維持されます。
* セッションの途中では、Claude Code は[ターンを終了する](https://code.claude.com/docs/ja/errors.md#the-prompt-to-confirm-went-unanswered)か、デフォルトモデルでそのターンを続行します。

`/login` でサインインしており、ターミナルまたは VS Code で Fable での続行を選択した場合、Claude Code はその選択を以降のセッションのために保存します。ターミナルの対話セッションで [Remote Control](https://code.claude.com/docs/ja/remote-control.md) が接続されている場合は、セッション途中のプロンプトにデバイスで応答することもでき、その応答はそのセッションの間有効です。デバイスでの応答には Claude Code v2.1.323 以降が必要です。

セッション途中のプロンプトは、応答があるまで待機します。ただし、次のセッションでは、代わりに [`dialogExpiry`](https://code.claude.com/docs/ja/settings-reference#dialogexpiry) の期限（デフォルトは 5 分）でプロンプトが閉じることがあります。

* Remote Control が接続されているセッション
* [分割ペインのチームメイト](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)のセッション
* [バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)
* VS Code などの [Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) アプリケーション内のセッション

期限が過ぎると、Claude Code はリクエストを送信せずにターンを終了し、モデルは変更されません。Fable での次のメッセージでプロンプトが再び表示されます。プロンプトが開いている間にメッセージを送信した場合も、同様にターンが終了することがあります。

`-p` フラグを使用した[非対話モード](https://code.claude.com/docs/ja/headless.md)や、プロンプトを表示しない Agent SDK アプリケーションでは、Claude Code は同意を求めません。そこで Fable のリクエストが使用クレジットに課金される場合、Claude Code は確認なしで課金します。

### モデルの設定

モデルはいくつかの方法で設定できます。以下は優先順位の高い順です。

1. **セッション中**: `/model <alias|name>` を使用してすぐに切り替えるか、引数なしで `/model` を実行してピッカーを開きます。[Claude Code が切り替えの確認を求める場合](https://code.claude.com/docs/ja/prompt-caching.md#switching-models)を参照してください
2. **起動時**: `claude --model <alias|name>` で起動します
3. **環境変数**: `ANTHROPIC_MODEL=<alias|name>` を設定します
4. **設定**: 設定ファイルの `model` フィールドで永続的に設定します
5. **[新しいセッションのデフォルト](#set-a-default-model-for-new-sessions)**: `ANTHROPIC_DEFAULT_MODEL=<alias|name>` を設定します

`/model` は、ユーザー設定の `model` フィールドに書き込むことで、選択内容を新しいセッションのデフォルトとして保存します。ピッカーでは次のキーを使用します。

* `Enter`: モデルを切り替え、デフォルトとして保存します
* `s`: このセッションのみモデルを切り替え、デフォルトは変更しません。別のキーを使用するには、[`modelPicker:thisSessionOnly`](https://code.claude.com/docs/ja/keybindings#model-picker-actions) を再割り当てします

`/model <name>` を直接入力した場合は、`Enter` と同じ動作になります。このセッションのみ切り替えるには、`/model` でピッカーを開き、そのモデルの行で `s` を押します。

Enterprise プランで claude.ai アカウントでログインしており、`/model` でデフォルトを保存した場合、Claude Code はその選択をアカウントにも記録します。これには Claude Code v2.1.280 以降が必要です。

* 管理者が[組織のデフォルトモデル](#organization-default-model)を設定していない場合、[Default オプション](#default-model-setting)は記録されたモデルに解決されることがあり、その場合はピッカーの Default 行にそのモデル名が表示されます。
* [モデル制限](#restrict-model-selection)によって記録されたモデルが除外されている場合、またはそのモデルがアカウントで利用できない場合で、かつ管理者が組織のデフォルトモデルを設定していない場合、Default オプションは何も記録されていないかのように解決されます。
* `/model` で Default または `opusplan` を選択した場合、記録された選択は変更されません。

`/model` でモデルを切り替えると、その切り替えは[メインの会話のモデルを継承するサブエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-a-model)にも反映されます。Claude がサブエージェントを起動する際、Claude Code はセッションで使用しているモデルからそのモデルを解決するためです。Claude が調査やテスト実行をサブエージェントに委任する前に Opus に切り替えると、その作業も Opus で実行されます。カスタムサブエージェントを小さなモデルのままにするには、その定義で `model` を設定してください。

`-p` フラグを使用した[非対話モード](https://code.claude.com/docs/ja/headless.md)で `/model` によってモデルを設定した場合、選択は現在のセッションにのみ適用されます。このモードでの `/model` には Claude Code v2.1.205 以降が必要です。

v2.1.144 から v2.1.152 では、`/model` は現在のセッションにのみ適用され、ピッカーで `d` を押すとデフォルトが保存されていました。

`--model` フラグと `ANTHROPIC_MODEL` 環境変数は、それらを指定して起動したセッションにのみ適用されます。異なるターミナルで異なるモデルを同時に実行するには、`/model` で切り替えるのではなく、それぞれ独自の `--model` フラグを指定して起動してください。

`/model` ピッカーの価格は、Claude Code が Anthropic API と直接、またはそれをプロキシする [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)経由で通信している場合に表示され、各行の価格はその行が選択するモデルの価格です。Amazon Bedrock などの[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)や [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) では、支払う金額はプロバイダーまたはゲートウェイによって決まるため、ピッカーの行には価格が表示されません。価格は表示用のラベルにすぎず、行が選択するモデルやプロバイダーの請求額には影響しません。v2.1.206 より前は、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) とゲートウェイのセッションで Anthropic の定価が表示され、行が選択するモデルとは異なるモデルの価格が表示されることがありました。

ユーザーまたは組織が [PreModelSwitch フック](https://code.claude.com/docs/ja/hooks.md#premodelswitch)を設定している場合、それらは要求された切り替えが適用される前に実行され、切り替えをブロックしたり確認を求めたりできます。フックが切り替えをブロックした理由と対処方法については、[Model switch was blocked by a PreModelSwitch hook](https://code.claude.com/docs/ja/errors.md#model-switch-was-blocked-by-a-premodelswitch-hook) を参照してください。

[管理プラグイン](https://code.claude.com/docs/ja/settings-reference.md#enabledplugins)またはそのフックの読み込みに失敗した場合でも、モデルを切り替えることはできます。そのプラグインの PreModelSwitch フックは実行されないため、それらのフックがブロックしていたはずの切り替えも実行される可能性があります。読み込まれたその他の PreModelSwitch フックは引き続き実行され、切り替えをブロックできます。v2.1.323 より前の Claude Code が `so organization-managed PreModelSwitch hooks could not be checked` というメッセージで切り替えを拒否する場合は、Claude Code を更新してください。

何が失敗したかを確認するには、セッションで `/plugin` を実行し、[**Errors** タブ](https://code.claude.com/docs/ja/plugins/troubleshooting.md#failed-to-load-hooks-from-and-hooks-that-dont-fire)を開きます。そこに何も表示されない場合は、シェルから `claude --debug` で新しいセッションを開始し、別のモデルに切り替えてから、[デバッグログ](https://code.claude.com/docs/ja/hooks.md#debug-hooks)を確認してください。プラグインを修正した後、または[プラグインの更新](https://code.claude.com/docs/ja/plugins/install.md#keep-plugins-updated)によって管理者の修正がマシンに反映された後は、セッションで `/reload-plugins` を実行してそのフックを実行できるようにします。

[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md) の `setModel()` メソッド、[デスクトップアプリ](https://code.claude.com/docs/ja/desktop.md)などのアプリ、または [Remote Control](https://code.claude.com/docs/ja/remote-control.md) 経由で接続されたデバイスからモデルを切り替える場合、Claude Code は切り替え時に値を確認します。

* **Agent SDK またはアプリ**: Claude Code v2.1.268 以降では、[カスタムモデルオプション](#add-a-custom-model-option)の場合のように Claude Code がモデル ID をローカルで受け入れる場合を除き、セッションがそのモデルに初めて切り替わるときにプロバイダーに ID を確認します。この確認はすべてのプロバイダーで実行され、プロバイダーが提供していない ID は、次のリクエストで失敗するのではなく切り替え時に拒否されます。
* **Remote Control**: Anthropic API では、Claude Code は値をローカルで確認し、リクエストは送信しません。

メッセージについては、[Model is not a recognized model id](https://code.claude.com/docs/ja/errors.md#model-is-not-a-recognized-model-id) および [Model not found](https://code.claude.com/docs/ja/errors.md#model-not-found) を参照してください。

`--model` フラグ、`ANTHROPIC_MODEL` 環境変数、または `model` 設定でモデルを設定した場合、Claude Code は誤入力された値を事前に拒否しません。セッションは開始され、最初のリクエストで [There's an issue with the selected model](https://code.claude.com/docs/ja/errors.md#theres-an-issue-with-the-selected-model) が発生します。Anthropic API では、`claude-` で始まらず、モデル名またはエイリアスに近いつづりの値の場合、[最も近い名前を提案する警告](#fix-a-mistyped-model-name)が表示されることがあります。

たとえば、Opus でセッションを開始します。

```bash theme={null}
claude --model opus
```

次に、セッション内からモデルを切り替えます。

```text theme={null}
/model sonnet
```

> [!NOTE]
>
> デフォルトでは、`claude-opus-4-1` などの Claude Opus 4 または Opus 4.1 の ID を使用して Anthropic API で開始したセッションは、`opus` が解決されるモデルで実行されます。

設定ファイルの例:

```json theme={null}
{
    "permissions": {
        "allow": ["Bash(npm run lint)"]
    },
    "model": "opus"
}
```

プロジェクト設定または管理設定で設定されたモデルを上書きするには、`/model` を実行します。プロジェクト設定または管理設定は新しいセッションで再適用されます。

Claude Code を組み込み、[`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/ja/env-vars) を設定しているプラットフォームでは、ホストのモデル設定が管理設定のモデル設定より優先されます。管理設定の `availableModels` 許可リストは、ホストが独自のものを提供しない限り有効なままです。ホストがどのキーと変数を上書きするかについては、[管理設定の優先順位の例外](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を参照してください。

#### 廃止予定のモデルに関する警告

使用している Claude Code のバージョンに、プロバイダー上の要求されたモデル ID の廃止予定日が記載されている場合、またはそのモデルが新しいモデルに再マッピングされる場合は、警告が表示されます。

* 対話セッションでは、起動時の通知として表示されます。
* v2.1.182 以降、[非対話モード](https://code.claude.com/docs/ja/headless.md)では、デフォルトのテキスト出力形式の場合に stderr に書き込まれます。`--output-format json` または `stream-json` では、代わりに[結果メッセージ](https://code.claude.com/docs/ja/headless.md#get-structured-output)の `modelUsage` フィールドから実際のモデルを読み取ってください。

現在のスケジュールについては、[廃止予定日](https://platform.claude.com/docs/en/about-claude/model-deprecations)を確認してください。

#### 再開したセッションで使用されるモデル

`claude --resume` または `--continue` で再開したセッションは、保存されたときのモデルを維持します。ただし、次のような場合は代わりに[優先順位](#setting-your-model)に従います。

* [`ANTHROPIC_DEFAULT_OPUS_MODEL`](#environment-variables) などのエイリアス変数を設定している、またはそのセクションに記載されている条件の下で [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions) を設定している
* 保存されたモデルが廃止されている、または [`availableModels`](#restrict-model-selection) によって除外されている
* Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry のように、プロバイダーが Anthropic のモデル ID ではなくプロバイダー固有のデプロイ ID を使用している
* `model` 設定が `haiku` で、セッションが Haiku または Sonnet モデルで保存されている。たとえば、`haiku` が Haiku 5.5 に解決されるようになると、Haiku 4.5 で保存されたセッションは Haiku 5.5 で再開されます。
* `model` 設定が `opusplan` で、セッションが Opus または Sonnet モデルで保存されている

選択したモデルで再開するには、`--model` を渡すか、`ANTHROPIC_MODEL` を設定してください。

#### 誤入力されたモデル名を修正する

次のいずれかの警告は、設定したモデル ID を Claude Code が認識しておらず、その ID が Claude Code が認識するモデル名またはエイリアスに近いつづりであることを意味します。

```text theme={null}
⚠ Model "<model>" isn't recognized · did you mean "<suggestion>"?
Claude Code doesn't recognize the model "<model>". Did you mean "<suggestion>"?
```

* **ID を誤入力した場合**: [モデルを設定した場所](#setting-your-model)で、提案された値に変更します
* **ID が意図的なものである場合**: そのままにしておきます。セッションは記述したとおりにその ID を送信します。Claude Code がその ID に対して想定するコンテキストウィンドウが誤っている場合は、[ウィンドウを修正](#correct-the-window-for-a-gateway-or-custom-model-id)します

#### 新しいセッションのデフォルトモデルを設定する

セッションがデフォルトで開始するモデルを選択するには、`ANTHROPIC_DEFAULT_MODEL=<alias|name>` を設定します。Claude Code v2.1.236 以降が必要です。

Claude Code が新しいセッションをこの変数のモデルで開始するのは、次のいずれもモデルを選択していない場合のみです。

* `--model` フラグ
* `ANTHROPIC_MODEL`
* いずれかの設定ファイルにある `model` の値（`/model` で保存した選択を含む）
* [組織のデフォルトモデル](#organization-default-model)

`/model` で保存した選択は、以降の起動でもこの変数より優先されます。代わりに `ANTHROPIC_MODEL` を設定している場合、`/model` で何を保存したかにかかわらず、Claude Code は次回の起動時にその変数のモデルに戻ります。

組織のデフォルトモデルが適用されない限り、Claude Code は Default オプションもこの変数のモデルに解決します。Default オプションがこの変数のモデルに解決される場合、`/model` ピッカーの Default 行には Set by ANTHROPIC\_DEFAULT\_MODEL というラベルが表示されます。

次の場合、Claude Code はこの変数を無視し、Default オプションは変数を設定していないかのように解決されます。

* `default`、`inherit`、`opusplan`、または `haiku` に設定している
* [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) がオンになっている
* 組織の[モデル制限](#restrict-model-selection)によってそのモデルが除外されている
* そのモデルがアカウントで利用できない

> [!NOTE]
>
> `ANTHROPIC_DEFAULT_MODEL` を `opus` または `sonnet` に設定していて、組織がそのモデルのバージョン 5.6 を除外している場合、Claude Code は代わりに許可されている最新のバージョンを使用することがあります。

`ANTHROPIC_DEFAULT_MODEL` によって開始時のモデルが設定される場合、[再開したセッション](#which-model-a-resumed-session-uses)もそのモデルで開始されます。

#### 新しいセッションが選択したものとは異なるモデルで開始される

`/model` で選択したモデルで新しいセッションが開始されない場合は、次の原因を確認してください。

* **1 つのセッションのみを対象に選択した**: ピッカーで `s` を押す、または `--model` で起動した場合、その選択は 1 つのセッションの間だけ有効です。デフォルトを保存するには、ピッカーで `Enter` を押します。
* **別の設定が優先されている**: プロジェクト設定と管理設定、シェルの `ANTHROPIC_MODEL`、および[組織のデフォルト](#organization-default-model)を確認してください。
* **選択が保存されなかった**: [Claude Code で行った変更が新しいセッションで失われる](https://code.claude.com/docs/ja/settings.md#a-change-you-made-in-claude-code-is-lost-in-new-sessions)を参照してください。
* **セッションを再開した**: [再開したセッションで使用されるモデル](#which-model-a-resumed-session-uses)を参照してください。
* **選択したモデルが新しいモデルに置き換わった**: ターミナルで 1 つのバージョンを使い続けるには、`/model claude-opus-5-5` などのコマンドでその完全な ID を保存してください。

#### モデルを選択した後に Claude Code が元のモデルに戻る

次のような `Switched back to` メッセージが表示される場合、クラウドプロバイダーまたは [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)が、選択したモデルに対する Claude Code のテストリクエストを拒否しています。

```text theme={null}
Switched back to Opus 4.8 because Opus 5.5 is not available to you on Amazon Bedrock
API error: 403 ...
```

選択したモデルを使用するには、メッセージ末尾のエラーを解決してから、そのモデルを再度選択するか、プロバイダーでのそのモデルの ID を指定して `/model` を実行します。アクセスと権限については、[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud's Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、または [Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) のセットアップガイドを参照してください。

## モデル選択を制限する

管理者は、[管理設定またはポリシー設定](https://code.claude.com/docs/ja/managed-settings.md)の `availableModels` を使用して、ユーザーが選択できるモデルを制限できます。各エントリは次のいずれかに一致します。

* `sonnet` のようなモデルファミリー
* `claude-sonnet-4-5` のようなバージョンプレフィックス。これは、さらにセグメントを付け加えた後続のモデル ID にも一致します。たとえば、`claude-fable-5` は Fable 5、Fable 5.1、Fable 5.2 を許可し、`claude-fable-5-1` は Fable 5.1 のみを許可します
* `claude-sonnet-4-5-20250929` のような完全なモデル ID

リストが許可するモデルをブロックする方法や、各モデル ID エントリがその ID で指定されたバージョンのみを許可するようにする方法については、[特定のモデルやバージョンをブロックする](#block-specific-models-or-versions)を参照してください。

Claude Code を組み込み、[`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/ja/env-vars) を設定しているプラットフォームでは、ホストのモデル設定が管理モデル設定よりも優先されます。ただし、管理設定の `availableModels` 許可リストは、ホストが独自の許可リストを提供しない限り引き続き有効です。ホストがどのキーと変数を上書きするかについては、[管理設定の優先順位の例外](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を参照してください。

`availableModels` が設定されている場合、許可リストは次のモデル選択に適用されます。

* **メインセッションのモデル**: `/model`、`--model` フラグ、`ANTHROPIC_MODEL` 環境変数、`model` 設定、[`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions)、および[セッションの再開](#setting-your-model)時に復元されるモデル
* **エイリアスの解決**: `ANTHROPIC_DEFAULT_OPUS_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL`、`ANTHROPIC_DEFAULT_HAIKU_MODEL`、`ANTHROPIC_DEFAULT_FABLE_MODEL` 環境変数を使って、許可されたエイリアスをリスト外のモデルにリダイレクトすることはできません
* **fast mode**: リスト外のモデルに切り替わることになる場合、`/fast` は "is not in your organization's allowed models" というメッセージを表示して fast mode をオンにすることを拒否します
* **サブエージェントとチームメイトのモデル**: [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-a-model)のフロントマターの `model` フィールド、Agent ツールの `model` パラメータ、[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md#specify-teammates-and-models)のチームメイトのモデル、`CLAUDE_CODE_SUBAGENT_MODEL`、および v2.1.197 以前では `/agents` ウィザードのモデルピッカー&#x20;
* **スキルとコマンドのモデル**: [スキルとコマンド](https://code.claude.com/docs/ja/skills.md)の `model` フロントマター。リストが除外する [Default モデル](#default-model-behavior)でスキルやコマンドが実行されないようにするには、[`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) も設定してください
* **アドバイザーモデル**: 設定された [`advisorModel`](https://code.claude.com/docs/ja/advisor) 設定と `--advisor` フラグ
* **バックグラウンドエージェントのモデル**: [Dispatch ピッカー](https://code.claude.com/docs/ja/agent-view.md#set-the-model-effort-and-fast-mode)で選択されたモデル

Anthropic API と [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) では、モデルファミリーのエイリアス（`opus`、`sonnet`、`haiku`、`fable`）は、許可リストがそのモデルを許可している場合、通常のモデルに解決されます。許可リストがそのモデルをブロックしている場合、Claude Code は許可リストが許可するそのファミリーの最新バージョンに置き換え、要求されたモデルと置き換え後のモデルの両方を示す通知を表示します。たとえば `["sonnet", "claude-opus-4-6"]` の場合、`/model opus` と `--model opus` はどちらも、許可されている最新の Opus である Claude Opus 4.6 を選択します。v2.1.205 より前は、最新のリリースバージョンがリスト外にあるエイリアスは、リストが古いバージョンを許可していても、他のブロックされた選択と同様に拒否または置き換えられていました。

この置き換えには、置き換え先となる許可されたバージョンが必要です。許可リストがエイリアスのファミリーのどのバージョンも許可していない場合、そのエイリアスは他のブロックされた値と同様に、以下の拒否および置き換えの動作に従います。

選択がブロックされたままの場合、Claude Code はモデルが設定された場所に応じて次のように処理します。

* **`/model`**: Claude Code はエラーを表示して切り替えを拒否します
* **`--model` フラグ、`ANTHROPIC_MODEL`、または `model` 設定**: Claude Code は起動時に値を置き換え、要求されたモデルと置き換え後のモデルの両方を示す警告を表示します。セッションはデフォルトモデルで開始されます
* **[`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions)**: Claude Code はこの変数を無視します
* **サブエージェントまたはチームメイトの上書き**: Claude Code はリクエストを失敗させるのではなく、フォールバックモデルでサブエージェントまたはチームメイトを実行します。サブエージェントのフォールバックについては[許可リストがサブエージェントのモデルをブロックした場合](https://code.claude.com/docs/ja/sub-agents.md#when-an-allowlist-blocks-a-subagent-model)を、チームメイトのフォールバックについては[チームメイトとモデルを指定する](https://code.claude.com/docs/ja/agent-teams.md#specify-teammates-and-models)を参照してください。

  インタラクティブセッションでは、トップレベルのサブエージェントのモデルを置き換えた場合、Claude Code は警告を表示します。チームメイトのフォールバックについては報告しません。

  上記の許可された最新バージョンへの置き換えが機能する環境では、ブロックされたファミリーエイリアスはそちらに従います。v2.1.222 より前は、すべてのプロバイダーで、エイリアスは他のブロックされた値と同様にフォールバックしていました
* **スキルまたはコマンドの上書き**: Claude Code はブロックされたままの上書きを無視し、スキルまたはコマンドはセッションのモデルで実行されます。[サブエージェントで実行される](https://code.claude.com/docs/ja/skills.md#run-skills-in-a-subagent)スキルまたはコマンドは、代わりに上記のサブエージェントの動作に従います
* **`advisorModel` 設定**: そのセッションではアドバイザーが無効になります
* **`--advisor` フラグ**: Claude Code は起動時にエラーで終了します。[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)では、終了する代わりにアドバイザーなしでセッションを開始します
* **`CLAUDE_CODE_AUTO_MODE_MODEL`**: Claude Code はこの変数を無視し、[auto モードの分類器リクエスト](https://code.claude.com/docs/ja/permission-modes.md#default-classifier-model)に使用するモデルを、この変数を設定していない場合と同様に選択します

Claude Code は、除外されたモデルを `/model` ピッカーから非表示にします。リストに含めたモデル ID が独自の行も持つかどうかは、プロバイダーによって異なります。

* **Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway)、または `ANTHROPIC_BASE_URL` で設定した [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)**: リストに含めた Anthropic のモデル ID のうち、組み込みのピッカー行がないものは、独自のラベル付き行として表示されます。Claude Code は、リストで固定された古いバージョンなど、Opus、Sonnet、Haiku のバージョンに対してこのような行を追加します。[`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker) のラインナップで `replaceBuiltInOptions` を設定している場合、その行は表示されません。v2.1.199 より前は、そのような ID は `/model <id>` と入力することでのみ選択できました。
* **Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry**: リストに含めたモデル ID が `anthropic.` で始まらない限り、Claude Code はその ID の行を追加しません。[Mantle のモデル ID](#mantle-model-ids) にはこのプレフィックスが付いています。組み込みの行がないリスト内のバージョンを表示するには、[`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker) のラインナップにも追加してください。ラインナップはプロバイダーの形式の ID を受け付けます。

Claude Code がユーザーに代わってモデルを変更する場合、次のケースのほとんどで除外されたモデルを回避します。

* **[フォールバックモデルチェーン](#fallback-model-chains)**: 許可リスト外のエントリは除外されます
* **plan モードのアップグレード**: 除外されたモデルへのアップグレードは、[許可されたバージョンを使用するか、セッションのモデルのままになります](#opusplan-model-setting)
* **[自動モデルフォールバック](#automatic-model-fallback)**: セッションは、許可されたモデルまたは [Default モデル](#default-model-behavior)にのみ切り替わります
* **[auto モードの分類器](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)**: 許可リストが[デフォルトの分類器モデル](https://code.claude.com/docs/ja/permission-modes.md#default-classifier-model)を除外している場合、そのモデルを使用するはずだった分類器リクエストは、セッションのモデルで実行されるか、[Fable](#work-with-fable) セッションでは Opus モデルで実行されます。Anthropic API 以外のプロバイダーでは、その Opus フォールバックは許可リストを参照せずに、`ANTHROPIC_DEFAULT_OPUS_MODEL` で設定したモデル、または設定していない場合は Opus 5 で実行されます。Claude Code v2.1.210 以降が必要です
* **[fast mode](https://code.claude.com/docs/ja/fast-mode.md)**: 有効化後にセッションが実行されるモデルが許可リスト外である場合、fast mode の有効化は拒否されます
* **[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md#when-your-organization-enforces-a-model-allowlist)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md#when-your-organization-enforces-a-model-allowlist)、Microsoft Foundry での可用性フォールバック**: Claude Code は、[プレフィックス一致](https://code.claude.com/docs/ja/settings-reference.md#availablemodelsmatch)の許可リスト外にある代替モデルを選択することがあります。代替モデルを許可リスト内に保つには、管理設定で [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) も設定してください。

この例では、Sonnet と Haiku のファミリーを許可リストに追加します。

```json theme={null}
{
  "availableModels": ["sonnet", "haiku"]
}
```

### サーフェスごとの適用範囲

すべてのサーフェスは、受け取った許可リストを適用します。各サーフェスに届く配信メカニズムは次のように異なります。

| 配信メカニズム | CLI と IDE | Desktop のローカルセッション | Web、モバイル、クラウドセッション | Agent SDK と非インタラクティブ | Cowork |
| :- | :- | :- | :- | :- | :- |
| 管理コンソールからの[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) | 適用される | 適用される | 適用される。ただし、[Claude Tag](https://claude.com/docs/claude-tag/overview) セッション、および [Amazon Bedrock または Google Cloud の Agent Platform を使用する](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#what-differs-from-sessions-on-the-anthropic-api)セルフホストランナー上のセッションには配信されません | 適用される | 配信されません。[許可リストが Cowork を制限する場合](#when-the-allowlist-limits-cowork)を参照してください。 |
| [MDM または管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) | 適用される | 適用される | Anthropic がホストする環境には配信されません。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)では、[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)に従ってランナーイメージから適用されます | 適用される | デプロイされている場所で適用される |

* Desktop アプリから開始したものを含む[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)は、デフォルトで Anthropic が管理する VM 上で実行されます。デバイスにデプロイされた設定はこれらに届かないため、許可リストはサーバー管理設定を通じて配信してください。組織が[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)にルーティングするセッションは独自のコンピューティング上で実行され、ランナーイメージ内の管理設定ファイルも読み取ります。そのファイルがいつ適用されるかについては、[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)を参照してください。クラウドセッションでのセッション途中のモデル切り替えは、要求されたモデルが許可リストによって除外されている場合は拒否されます。サーバー管理設定の `availableModels` リストが空でない場合、サーバーは、リストが除外するモデルで claude.ai/code または Desktop アプリからクラウドセッションを開始するリクエストを拒否します。
* [Claude Tag](https://claude.com/docs/claude-tag/overview) セッションはクラウド環境で実行されますが、サーバー管理設定を受け取りません。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)では、引き続きランナーイメージ内の管理設定ファイルを読み取ります。これらのセッションのモデルを設定するには、Claude Tag 管理者ガイドの[スコープのモデルを選択する](https://claude.com/docs/claude-tag/admins/customize#choose-the-model-for-a-scope)を参照してください。
* Claude Desktop アプリのエージェント型作業タブである Cowork は、セッションを Claude Code 上で実行しますが、設計上、claude.ai 管理コンソールからサーバー管理設定を受け取りません。claude.ai は、[これらの設定の `availableModels` リストを Cowork に適用](#when-the-allowlist-limits-cowork)できます。
* 管理設定ファイルは、セッションが実行される場所に存在する場合に Cowork セッションに適用されます。リモート Cowork セッションは Anthropic が管理する VM 上で実行され、そこにはデバイスにデプロイされたファイルは存在しません。
* Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) などの[サードパーティプロバイダー](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)上のセッションでは、MDM または管理設定ファイルを通じて許可リストを配信してください。
* 管理コンソールからの配信では、セッションが組織への[対象となるログイン](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)、または組織向けに発行された OAuth トークンを使用して取得を行う必要があります。API キーで認証するフリートでは、キーが直接設定されたものか [`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) スクリプトによって生成されたものかにかかわらず、MDM または管理設定ファイルを通じて許可リストを配信してください。
* Desktop の Code タブは [SSH セッション](https://code.claude.com/docs/ja/desktop-ssh.md)もホストしており、これらはリモートホスト上で実行されます。サーバー管理設定などの[より上位のソース](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)が優先されない限り、これらはそのホストの管理設定ファイルを読み取ります。[Desktop の管理設定](https://code.claude.com/docs/ja/desktop.md#managed-settings)を参照してください。
* claude.ai および Desktop アプリにある Claude Code のモデルピッカーは、組織の許可リストによって除外されたモデルを非表示にするかグレーアウトします。ピッカーの状態はユーザーの利便性のためのものであり、許可リストを適用するものではありません。

#### 許可リストが Cowork を制限する場合

[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)の `availableModels` リストが Cowork を制限するかどうかは、プランによって決まります。

* **Team プラン**: claude.ai は空でないリストを Cowork に適用します。
* **Enterprise プラン**: claude.ai は 2026 年 11 月 30 日に、Cowork セッションおよび[新しい統合 Claude エクスペリエンス](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization)での会話へのリストの適用を停止しました。Cowork 以外の Claude Code は引き続きリストに従います。

Enterprise プランで Cowork や統合された会話からモデルを締め出すには、そのモデルを [**Organization settings > Models**](https://claude.ai/admin-settings/models) で無効にしてください。これにより[組織のモデル制限](#organization-model-restrictions)が設定されます。

Models ページには次の制限があります。

* Haiku モデルや一般提供されていないモデルのスイッチはありません。
* そこでは 1 つの製品だけを対象にモデルを無効にすることはできません。
* [**Auto** オプション](https://support.claude.com/en/articles/18415222)の設定が表示されていてそれをオンにすると、Auto を利用できるメンバーは、無効にしたモデルのうち Auto の対象となるモデルを Chat と Cowork で引き続き使用できます。

Team プランでは、メンバーは Cowork のピッカーとリモートで実行されるセッションで `availableModels` リストの制限を受けます。

* **モデルピッカー**: Cowork のピッカーは通常、セッションがどこで実行されるかにかかわらず、リスト外のモデルを非表示にするかグレーアウトします
* **リモート Cowork セッション**: サーバーはユーザーが選択したモデルもチェックし、リスト外のモデルを拒否します
* **統合された会話**: 新しい統合 Claude エクスペリエンスの会話は、コードの実行やファイルの操作などのためにリモート Cowork セッションで実行されるまでチェックされません。リスト外のモデルでそこに移行した会話は、通常、通知なしにリスト内のモデルに切り替わります。そこでリスト外のモデルを選択すると失敗し、通常は `Your organization's settings don't allow this model here` で始まるメッセージが表示されます。
* **ユーザーのマシン上のセッション**: リストはピッカー以外では適用されません。どのデバイスポリシーがこれらのセッションに届くかについては、[ポリシーが適用される場所とタイミング](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies)を参照してください。

### デフォルトモデルの動作

デフォルトのプレフィックス一致では、`availableModels` を単独で設定しただけだと、[`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) もあわせて設定するまでは、Default オプションがアカウントに対するシステムの[ランタイムデフォルト](#default-model-setting)のままになる場合があります。そのデフォルトが制限したいモデルである場合は、`enforceAvailableModels` もあわせて設定するか、[そのモデルをブロック](#block-specific-models-or-versions)してください。

`availableModels: []` の場合、名前を指定したモデル選択はブロックされ、`enforceAvailableModels` は効果を持ちません。

### Default モデルに許可リストを適用する

許可リストを [Default オプション](#default-model-setting)にも適用するには、管理設定で、空でない `availableModels` リストとともに `enforceAvailableModels: true` を設定します。[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッションの場合は、代わりに[ポリシーが許可するモデルでセッションを開始する](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#start-sessions-on-a-model-the-policy-allows)に従ってください。

この例では、Sonnet と Haiku のモデルのリストを適用します。

```json theme={null}
{
  "availableModels": ["sonnet", "haiku"],
  "enforceAvailableModels": true
}
```

`availableModels` がメンバーのアカウントタイプの[デフォルトモデル](#default-model-setting)を除外している場合、Default は、そのメンバーが使用できる最初のリスト内のモデルに切り替わります。除外された Opus または Sonnet 5.6 のデフォルトは、リストが許可している場合、代わりにバージョン 5.5 に切り替わります。

> [!WARNING]
>
> すべてのメンバーが使用できるモデルを `availableModels` に少なくとも 1 つ含めてください。そうしないと、デフォルトの[プレフィックス一致](https://code.claude.com/docs/ja/settings-reference.md#availablemodelsmatch)では、Default を使用するメンバーがリスト外のモデルを実行できてしまいます。

`availableModels` と `enforceAvailableModels` は、配信する管理ソースのうち最も順位の高いものに一緒にデプロイしてください。デフォルトでは Claude Code はそのソースのみを読み取るため、管理コンソールが何らかの設定を配信している場合、管理設定ファイルに配置したペアは無視されます。[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)のオプトインのマージを使用する場合でも、Claude Code は `availableModels` を設定するソースより下位のソースからの `modelOverrides` マップを無視します。

### ユーザーが実行するモデルを制御する

`model` 設定は初期選択であり、適用ではありません。これはセッション開始時にどのモデルがアクティブになるかを設定しますが、ユーザーは引き続き `/model` を開いて Default を選択できます。Default は、[`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) または[特定のバージョンをブロックするキー](#block-specific-models-or-versions)が適用されない限り、`model` の設定値に関係なくシステムの[ランタイムデフォルト](#default-model-setting)に解決されます。

モデルの動作を完全に制御するには、次の設定を組み合わせます。

* **`availableModels`**: ユーザーが切り替えられる名前付きモデルを制限します
* **`enforceAvailableModels`**: `availableModels` 許可リストを Default オプションに拡張します
* **`deniedModels`** と **`availableModelsMatch`**: `availableModels` エントリで本来なら許可される[特定のバージョンをブロック](#block-specific-models-or-versions)します
* **`model`**: セッション開始時の初期モデル選択を設定します
* **`ANTHROPIC_DEFAULT_SONNET_MODEL`** / **`ANTHROPIC_DEFAULT_OPUS_MODEL`** / **`ANTHROPIC_DEFAULT_HAIKU_MODEL`** / **`ANTHROPIC_DEFAULT_FABLE_MODEL`**: `sonnet`、`opus`、`haiku`、`fable` エイリアスが何に解決されるか、および[アカウントタイプのデフォルト](#default-model-setting)がどのバージョンを使用するかを制御します

この例では、ユーザーを Sonnet 5 で開始させ、ピッカーを Sonnet 5.x と Haiku に制限し、Default が許可リスト上のモデルに解決されるようにします。

```json theme={null}
{
  "model": "claude-sonnet-5",
  "availableModels": ["claude-sonnet-5", "haiku"],
  "enforceAvailableModels": true,
  "env": {
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5"
  }
}
```

`enforceAvailableModels` や `env` ブロックがない場合、ピッカーで Default を選択したユーザーには、`model` で固定されたバージョンではなく[ランタイムデフォルト](#default-model-setting)が適用されます。モデルファミリーを制限するだけで十分な場合は `enforceAvailableModels` のみを使用し、`sonnet` などの許可されたエイリアスがどのバージョンに解決されるかも固定する必要がある場合は `env` ブロックを追加してください。

### マージの動作

Claude Code が適用する管理設定で `availableModels` が定義されている場合、[独自のものを提供するホストプラットフォーム](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を除き、そのリストのみが適用されます。ユーザー設定、プロジェクト設定、ローカル設定のエントリでそれを拡張することはできず、Claude Code は管理ソース間で `availableModels` をマージすることもありません。どのソースのリストが適用されるかについては、[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)を参照してください。それ以外の場合、ユーザー設定、プロジェクト設定、ローカル設定のリストは、他の配列設定と同様に[連結され、重複が除去されます](https://code.claude.com/docs/ja/settings.md#settings-precedence)。Claude Code v2.1.175 より前は、優先順位の低いスコープのエントリは、管理リストに置き換えられるのではなく、管理リストにマージされていました。

有効なリスト内で、ファミリー内の特定のモデルを指定するエントリ（バージョンプレフィックスまたは完全なモデル ID）は、そのファミリーのワイルドカードエントリを無効にします。たとえば `["sonnet", "claude-sonnet-4-5"]` の場合、ユーザーが選択できるのは、すべての Sonnet モデルではなく、`claude-sonnet-4-5` が[一致する](#restrict-model-selection)モデル ID のみです。

### Mantle のモデル ID

`availableModels` 内の `anthropic.` で始まるエントリは、カスタムオプションとして `/model` ピッカーに追加されます。これは、[サードパーティのデプロイ向けにモデルを固定する](#pin-models-for-third-party-deployments)で説明されているエイリアス一致の例外です。[Amazon Bedrock Mantle エンドポイント](https://code.claude.com/docs/ja/amazon-bedrock.md#use-the-mantle-endpoint)が有効な場合、Claude Code は Mantle 形式に一致するエントリをそのエンドポイントにルーティングします。この設定は引き続きピッカーをリストされたエントリに制限し、Mantle ID にはファミリー名が含まれているため、特定のエントリとしてカウントされ、そのファミリーのワイルドカードを無効にします。Mantle ID と併せて、選択可能なままにしたいバージョンプレフィックスまたは完全な ID をリストしてください。[マージの動作](#merge-behavior)を参照してください。

### 特定のモデルやバージョンをブロックする

`claude-opus-5` のような `availableModels` エントリは、Opus 5.5 など、それを拡張する後続のリリースも、Claude Code がサポートした時点で許可します。リリースを保留するための管理設定が 2 つあり、どちらも Claude Code v2.1.283 以降が必要です。

* [`deniedModels`](https://code.claude.com/docs/ja/settings-reference#deniedmodels): ブロックするモデルをリストします。リストされたモデルは、`availableModels` が許可している場合でもブロックされ、このキーは許可リストがまったくない場合でも機能します。どのエントリにもブロックされないリリースは許可されたままです
* [`availableModelsMatch`](https://code.claude.com/docs/ja/settings-reference#availablemodelsmatch): これを `"exact"` に設定すると、`availableModels` 内の各モデル ID は、その ID で指定されたバージョンのみを許可します。リストされたモデル ID の新しいバージョンは、リストに追加するまでブロックされたままになります

以前のバージョンはどちらのキーも無視するため、それらのバージョンが起動しないように [`requiredMinimumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredminimumversion) も設定してください。

この例では、Opus と Sonnet のモデルを許可し、日付付きの ID やプロバイダー固有の ID を含むあらゆる表記の Opus 5.5 をブロックします。

```json theme={null}
{
  "availableModels": ["opus", "sonnet"],
  "deniedModels": ["claude-opus-5-5"]
}
```

ブロックされたモデル（`deniedModels` で指定されたもの、または `"exact"` リストで省略されたもの）は、[許可リストが適用される](#restrict-model-selection)すべての場所で、ブロックされた選択として扱われます。`/model` ピッカーから非表示になり、`/model <name>` はそれを拒否します。`--model`、`ANTHROPIC_MODEL`、または `model` 設定でブロックされたモデル ID を指定すると、Claude Code は起動時にそれを除外し、代わりに Default オプションを解決します。[フック](https://code.claude.com/docs/ja/hooks.md)やバックグラウンドのリクエストが `deniedModels` によってブロックされたモデルを指定した場合（エージェントフックの `model` フィールドなど）、そのリクエストは代わりにセッションのモデルで実行されます。

`deniedModels` と `availableModelsMatch` の設定は、Default オプションにも適用されます。いずれかがデフォルトモデルをブロックしていて、[許可リストを適用](#enforce-the-allowlist-for-the-default-model)していない場合、Claude Code は次の順序で段階的に切り替えます。

1. 同じモデルファミリーのブロックされていないバージョン
2. より低コストのファミリーの許可されたモデル（順に Sonnet、次に Haiku）
3. 許可されたモデルを指定する最初の `availableModels` エントリ

どの段階でもモデルが見つからない場合、Default オプションで開始するセッションは、修正すべきキーを示すエラーとともに[起動を拒否します](https://code.claude.com/docs/ja/errors.md#managed-settings-block-the-default-model)。`"exact"` リストが Default オプションに影響するのは、管理設定の `availableModels` リストが少なくとも 1 つのモデルまたはファミリーを指定している場合のみです。

`deniedModels` と `availableModelsMatch` は管理設定で設定してください。それ以外の場所で設定した場合、Claude Code は警告を表示してそれらを無視します。

### 組織のモデル制限

Claude Enterprise プランの組織管理者は、claude.ai 管理コンソールで個々のモデルを無効にすることで、メンバーが実行できるモデルを制限します。この制限は、Claude Code の認証時にアカウントのエンタイトルメントとともに配信され、設定内の `availableModels` リストとは別のものです。また、サーバーはセッション作成時に同じ制限を独立して適用します。Claude Code v2.1.187 以降が必要です。

この制限は、メンバーがサインインした場合、または自身の API キーを使用した場合に適用されます。組織サービスキーなどの組織スコープの認証情報はユーザーに紐付いていないため、制限は適用されません。

Claude Console にはモデル制限の制御機能はありません。Anthropic API を通じてメンバーが認証する組織を含め、Claude Enterprise プランを持たない組織は、代わりに[管理設定](https://code.claude.com/docs/ja/managed-settings.md)の [`availableModels`](#restrict-model-selection) でモデルを制限し、Default オプションをカバーするために [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) を追加します。各サーフェスがこれらの設定をどのように受け取り適用するかについては、[サーフェスごとの適用範囲](#surface-coverage)を参照してください。

制限されたモデルは `/model` ピッカーから非表示になります。`--model`、`ANTHROPIC_MODEL` 環境変数、または `model` 設定で名前を指定してそれを選択すると、`Model "<name>" is restricted by your organization's settings. Using <model> instead.` という通知が表示され、セッションは許可されたモデルで開始されます。制限されたモデルに対して `/model <name>` と入力すると、`Model '<name>' is restricted by your organization's settings. Run /model to choose a different model.` と表示されて拒否され、セッションは現在のモデルを維持します。

`opus` などの[モデルファミリーのエイリアス](#restrict-model-selection)は、組織がそのモデルを許可している場合、通常のモデルに解決されます。組織がそのモデルを制限している場合、Claude Code は組織が許可するそのファミリーの最新バージョンに置き換え、同じ置き換え通知を表示します。`/model <alias>` が拒否されるのは、そのファミリーのすべてのバージョンが制限されている場合のみです。その場合でも、`--model`、`ANTHROPIC_MODEL`、または `model` 設定で設定されたエイリアスは、起動時に置き換えられます。v2.1.205 より前は、古いバージョンが許可されていても、ファミリーエイリアスは最新のリリースバージョンのみに基づいて置き換えまたは拒否されていました。

制限は組織全体またはロールごとに適用されます。

* 組織レベルでモデルを無効にすると、メンバーはそのモデルにアクセスできなくなります。Chat と Cowork では、[**Auto** の設定](#when-the-allowlist-limits-cowork)によってこれが上書きされる場合があります。
* ロールレベルのアクセスでは、カスタムロールごとに異なるモデルを付与でき、複数のロールを持つメンバーは、いずれかのロールが付与するモデルを使用できます。
* Haiku モデルは常に利用可能で無効にできないため、すべてのメンバーは少なくとも 1 つの使用可能なモデルを保持します。
* アクセスの変更は、約 1 分以内に新しいリクエストに反映されます。`/model` ピッカーには、次回のセッション開始時に反映されます。

両方の制限は同時に適用されます。モデルが選択可能になるのは、`availableModels` で許可されていて、かつ組織によって制限されていない場合のみです。組織の制限が適用されるのは、Anthropic API および [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)のデプロイ上のセッションのみです。[ゲートウェイの認証情報](https://code.claude.com/docs/ja/llm-gateway#subscriptions-and-gateways)を使用する場合、[会社アカウントでのサインイン](https://code.claude.com/docs/ja/llm-gateway-rollout.md#set-up-sign-in-with-company-accounts)を使用する場合、またはその他のプロバイダーでは、代わりに `availableModels` を使用してください。

## 組織のデフォルトモデル

Claude Enterprise プランの組織管理者は、claude.ai の管理コンソールから、組織全体またはカスタムロールごとに Claude Code メンバー向けのデフォルトモデルを設定できます。設定されている場合、Default オプションはそのモデルに解決されます。Claude Code v2.1.196 以降が必要です。

`/model` ピッカーの Default 行には、組織のデフォルトモデルの名前が Org default というラベル付きで表示されます。管理者が組織全体に対してデフォルトを設定した場合でも、ユーザーのロールに対して設定した場合でも、ラベルは Org default と表示されます。ロールのデフォルトはそのカスタムロールのメンバーに適用され、組織全体のデフォルトよりも優先されます。ユーザーの複数のロールで異なるデフォルトが設定されている場合は、最も高性能なモデルが適用されます。

組織のデフォルトは出発点であり、制限ではありません。次の選択は組織のデフォルトよりも優先されます。

* `--model` フラグおよび `ANTHROPIC_MODEL` 環境変数
* [管理設定](https://code.claude.com/docs/ja/managed-settings.md)内の `model` の値、または `--settings` で指定された `model` の値
* ユーザー、プロジェクト、またはローカル設定内の `model` の値（`/model` で保存したモデルを含む）

管理者は、組織のデフォルトがユーザーの選択を上書きするように設定することもできます。上書きが有効な場合、組織のデフォルトはユーザー、プロジェクト、ローカル設定内の `model` の値よりも優先されます。その場合、`/model` で保存したモデルは現在のセッションに適用され、新しいセッションでは組織のデフォルトに戻ります。ユーザーの選択が異なる場合、`/model` には `Your organization's default (<model>) applies on restart` と表示されます。

ターミナルでは、上書きが有効な場合でも、新しいセッションは `--model` フラグ、`ANTHROPIC_MODEL`、管理設定、または `--settings` で設定されたモデルで開始されます。メンバーが選択できるモデルを制限するには、[組織のモデル制限](#organization-model-restrictions)または [`availableModels`](#restrict-model-selection) を使用してください。

Claude Code は、管理者による組織のデフォルトの変更を起動時に取り込みます。

* **セッションを開いている場合**: Claude Code は起動時に一度だけ組織のデフォルトを読み込むため、セッション中に管理者が変更したデフォルトは次回の起動時に反映されます。
* **モデルを保存している場合**: 組織のデフォルトがユーザーの選択を上書きしない場合、そのデフォルトが変更された後の最初の対話型起動時に、ユーザー設定から `model` キーが一度だけ削除されることがあり、それにより新しいデフォルトが適用されます。

組織のデフォルトは、採用される前に次の制限チェックを通過します。

* デフォルトのプレフィックスマッチングで [`enforceAvailableModels`](#enforce-the-allowlist-for-the-default-model) が設定されている場合、[`availableModels`](#restrict-model-selection) の許可リストに含まれない組織のデフォルトは、そのリスト上のモデルに再マッピングされます
* [組織のモデル制限](#organization-model-restrictions)によってユーザーのアカウントで拒否されている組織のデフォルトは、同じファミリー内で許可されている最新のモデルに置き換えられます。そのファミリーのすべてのバージョンが制限されている場合は、より低コストのファミリーに置き換えられます
* `deniedModels` または `"exact"` リストによってブロックされる組織のデフォルトについては、[特定のモデルまたはバージョンをブロックする](#block-specific-models-or-versions)を参照してください
* ユーザーのアカウントでまったく利用できない組織のデフォルトはスキップされ、Default オプションは[組織のデフォルトがない場合](#default-model-setting)と同様に解決されます

v2.1.199 以降では、組織のデフォルトがユーザーのアカウントタイプの通常のデフォルトとは異なるモデルファミリーである場合、`/model` ピッカーにはその通常のファミリー用の行が別途残るため、セッション中にそのファミリーへ切り替えることもできます。v2.1.196 から v2.1.198 では、この行はピッカーに表示されません。

組織のデフォルトは、Anthropic API で認証されたセッションにのみ適用されます。[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)のデプロイを含むその他の環境でデフォルトを設定するには、代わりに[管理設定](https://code.claude.com/docs/ja/managed-settings.md)の `model` キーを使用してください。

## 組織の effort 上限

組織は、[effort レベル](#adjust-effort-level)に 2 つの方法で上限を設定できます。Claude Enterprise プランでは、組織の管理者が以下で説明するロールごとの effort 上限を設定します。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry を含むすべてのプランとプロバイダーでは、代わりに [`maxEffortLevel`](https://code.claude.com/docs/ja/settings-reference#maxeffortlevel) 管理設定によってクライアント側で effort に上限が設定されます。1 つのモデルに両方が適用される場合は、低いほうの上限が適用されます。

Claude Enterprise プランの組織管理者は、ロールレベルの[組織のモデル制限](#organization-model-restrictions)とあわせて、カスタムロールごとにモデル単位で [effort レベル](#adjust-effort-level)の最大値を設定できます。Claude Code v2.1.195 以降が必要です。

* 上限を超えるレベルは `/effort` ピッカーに表示されず、`--effort` または `/effort` でより高いレベルを指定した場合は、代わりに上限のレベルで実行されます。上限を超える `--effort` を指定してプレーンテキストの `--print` 実行を開始すると、要求されたレベルと適用されたレベルを示す警告が stderr に出力されます。対話型セッション、`json` または `stream-json` 出力の場合、およびバックグラウンドエージェントでは、この警告は代わりに[デバッグログ](https://code.claude.com/docs/ja/errors.md#configuration-warnings)に記録されます。
* 上限はモデルごとに設定されるため、モデルを切り替えると利用可能なレベルが変わることがあります。
* ユーザーの複数のロールが同じモデルを許可している場合は、最も制限の緩い上限が適用されます。
* `Your organization limits effort for <model>` と表示され、より高いレベルが必要な場合は、組織の管理者に上限の引き上げを依頼してから、Claude Code を再起動してください。
* リクエストが `API Error: 400 Invalid effort level` で失敗する場合は、v2.1.314 以降に更新して再起動してください。それでも失敗する場合は、[`CLAUDE_CODE_EXTRA_BODY`](https://code.claude.com/docs/ja/env-vars#variables) から `output_config.effort` キーを削除してください。

effort 上限は[組織のモデル制限](#organization-model-restrictions)と一緒に配信され、同じセッションに適用されます。

## Claude Code が `default` と `opusplan` でモデルを選択する仕組み

`default` エイリアスでは、Claude Code がアカウントとプロバイダーに応じてモデルを選択します。`opusplan` エイリアスでは、[plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)に入ったとき、または終了したときにモデルを切り替えることができます。

### `default` モデル設定

次の表は、アカウントの種類ごとのデフォルトモデルを示しています。

| アカウントの種類 | デフォルトモデル |
| :- | :- |
| Pro、Max、Ultra、Team、Anthropic API | Opus 5.6 |
| Enterprise | Opus 5.5。Opus 5.6 を選択するには、[組織が許可している必要があります](#organization-model-restrictions) |
| Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed）、Google Cloud's Agent Platform | Opus 5.6 |
| Amazon Bedrock | Opus 5.6。ただし、Mantle 上の場合や、[リージョンで古いバージョンが維持されている](https://code.claude.com/docs/ja/amazon-bedrock.md#when-a-default-model-would-run-outside-your-region)場合は以前の Opus |
| [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway) | [ゲートウェイが設定する Opus または Sonnet のバージョン](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#which-opus-and-sonnet-versions-developers-get) |
| Microsoft Foundry | Sonnet 5.6 |
| CI ランナーなど、保存済みのログインがないマシン上の [`claude setup-token`](https://code.claude.com/docs/ja/authentication#generate-a-long-lived-token) によるトークン | Sonnet 5.6 |

サブスクリプションプランを含む Anthropic API では、[fast mode](https://code.claude.com/docs/ja/fast-mode.md#opus-5-6-and-fast-mode) をオンにしている場合、デフォルトが Opus 5.6 の新しいセッションが Opus 5.5 で開始されることがあります。

管理者が[組織のデフォルトモデル](#organization-default-model)を設定している場合、`default` は上記のアカウント種類ごとのデフォルトではなく、そのモデルに解決されます。Claude Code v2.1.196 以降が必要です。また、`default` は、該当セクションに記載された条件のもとで [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions) で設定したモデルに解決されることや、[アカウントに記録されている](#setting-your-model)モデルに解決されることもあります。

管理設定で[許可リストが強制](#enforce-the-allowlist-for-the-default-model)されている場合、`default` は `availableModels` 内の別のモデルに解決されることがあります。組織のデフォルトも[制限のチェック](#organization-default-model)の対象になります。

### `opusplan` モデル設定

`opusplan` モデルエイリアスは、自動化されたハイブリッドアプローチを提供します。

* **plan モードの場合**：複雑な推論やアーキテクチャ上の判断に `opus` を使用します
* **実行モードの場合**：コード生成と実装のために自動的に `sonnet` に切り替えます

`opus` と `sonnet` がデフォルトで [1M コンテキストウィンドウ](#extended-context)を持たない場合にそれを要求するには、たとえば `/model opusplan[1m]` のように、[モデルを](#setting-your-model) `opusplan[1m]` に設定します。

Anthropic API と [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) では、[`availableModels` 設定](#restrict-model-selection)によって計画に使用するはずのバージョンが除外されている場合、plan モードは別のモデルを使用します。

* **`opusplan`**：許可されている最新の Opus バージョン（たとえば `["sonnet", "claude-opus-4-6"]` の場合は Opus 4.6）。ただし、リストでデフォルトの Sonnet バージョンも許可されている場合に限ります。該当するバージョンがない場合、plan モードは Sonnet を使用します。
* **plan モードで Sonnet を使用する `haiku`**：許可されている最新の Sonnet バージョン。ただし、`haiku` エイリアス自体が許可されている場合に限ります。該当するバージョンがない場合、plan モードは Haiku を使用します。

Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry、Mantle では、除外されているバージョンを[固定](#pin-models-for-third-party-deployments)している場合、plan モードはセッションのモデルのままになります。

## フォールバックモデル

Claude Code は、[モデルが利用できない場合](#fallback-model-chains)や、[安全性分類器がリクエストを警告した場合](#automatic-model-fallback)に、リクエストを別のモデルに移すことができます。

### フォールバックモデルチェーン

プライマリモデルが過負荷状態、利用不可、またはその他の再試行不可能なサーバーエラーを返した場合、Claude Code はリクエストを失敗させる代わりにフォールバックモデルに切り替えることができます。[モデルがアカウントで利用できない](#when-a-model-is-not-available-to-your-account)場合にも、Claude Code は切り替えることができます。

[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)が独自の 400、401、402、または 403 エラーでリクエストを拒否した場合も、Claude Code はフォールバックモデルに移ることができます。次のエラーの場合は、現在のモデルのままになります。

* レート制限エラーとトランスポートエラー
* Anthropic API からの認証エラーとリクエストサイズエラー
* [組織のポリシーチェックによる拒否](https://code.claude.com/docs/ja/errors.md#automatic-retries)

1 つ以上のフォールバックモデルを設定すると、Claude Code はそれらを順番に試します。対話セッションでは、Claude Code がモデルを切り替えたときに通知が表示されます。Claude Code はフォールバックモデルを現在のターンにのみ使用するため、次のメッセージでは再びプライマリモデルが最初に試されます。Claude Code は重複を除いた後のチェーンを 3 モデルまでに制限し、それを超えるエントリは無視します。

1 つのセッションにチェーンを設定するには、カンマ区切りのリストを受け付ける `--fallback-model` フラグを使用します。

```bash theme={null}
claude --fallback-model sonnet,haiku
```

セッションをまたいでチェーンを保持するには、[設定](https://code.claude.com/docs/ja/settings.md)で `fallbackModel` を配列として設定します。

```json theme={null}
{
  "fallbackModel": ["claude-sonnet-5", "claude-haiku-5-5"]
}
```

`--fallback-model` フラグは `fallbackModel` 設定より優先されます。各エントリにはモデル名またはエイリアスを指定でき、`"default"` はデフォルトモデルに展開されます。

Claude Code は起動時にチェーンを確認せず、`/status` にも表示されません。切り替えが発生したときに表示される通知が、フォールバックが設定されていることを示す最初の目に見えるサインです。

#### Claude Code が試すエントリ

リクエストがフェイルオーバーすると、Claude Code はいずれかのエントリがリクエストを受け付けるまで、各エントリを順に試します。設定に固定された廃止済みモデルなど、到達できないエントリも同様に次のエントリへフェイルオーバーします。Claude Code は次の場合にエントリを除外します。

* **許可リスト外**：Claude Code はチェーンを読み込む際に、[`availableModels`](#restrict-model-selection) で許可されていないエントリを除外します。
* **コンテキスト圧縮中のより小さいコンテキストウィンドウ**：チェーンは[コンテキスト圧縮](https://code.claude.com/docs/ja/context-window.md#what-survives-compaction)にも適用されますが、Claude Code はプライマリモデルより小さいコンテキストウィンドウを持つモデルにはフォールバックしません。そこで要約すると、会話の一部が先に切り捨てられてしまうためです。すべてのフォールバックがより小さい場合、圧縮は元のエラーを表示し、再試行できます。
* **auto モードでサポートされていない**：[auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)、および分類器がコマンドを審査している間の plan モードでは、Claude Code は auto モードがサポートしていないモデルをスキップします。いずれかのモードを使用する場合は、サポートされているモデルを含めてください。

Claude Code はチェーンを[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)にも適用します。サブエージェントのリクエストがフェイルオーバーすると、Claude Code は設定されたフォールバックモデルを順に試し、サブエージェントはリクエストを受け付けたモデルで処理を続行します。セッションのモデルは変わりません。

#### モデルがアカウントで利用できない場合

`Switched to <fallback> because <model> is not available` と表示された場合、Claude Code は別のモデルでリクエストを再試行しています。Anthropic API、[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md#when-a-model-is-disabled-mid-session)、[Google Cloud's Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md#when-a-model-is-disabled-mid-session)、または Microsoft Foundry がモデルを拒否した場合、Claude Code は[フォールバックモデルチェーン](#fallback-model-chains)がなくても切り替えることができます。アカウントで使用できるモデルを選ぶには、[`/model`](#setting-your-model) を実行します。

v2.1.354 以降では、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) または [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md) がモデルを拒否した場合にも、Claude Code は切り替えることができます。

代わりにリクエストを失敗させるには、[`CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1`](https://code.claude.com/docs/ja/env-vars) を設定し、設定したチェーンをすべて削除します。

### 自動モデルフォールバック

モデルの[安全性分類器](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#feature-availability)がリクエストを警告した場合（最も多いのはサイバーセキュリティや生物学に関するコンテンツです）、Claude Code はフォールバックモデルでリクエストを再実行できます。モデルが過負荷状態または利用不可の場合については、[フォールバックモデルチェーン](#fallback-model-chains)を参照してください。

次の表は、Anthropic API における各[拒否カテゴリ](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories)のフォールバックモデルを示しています。

| 使用中のモデル | サイバーセキュリティ | 生物学 | [暗号解読](#fallback-for-cryptanalysis-flags) | LLM 研究（`frontier_llm`） |
| :- | :- | :- | :- | :- |
| Fable 5.2 | Opus 4.8 | Opus 5 | Fable 5.1 | Opus 5 |
| Fable 5.1 または Fable 5 | Opus 4.8 | Opus 5 | 警告されない | Opus 5 |
| Opus 5.6 | Opus 4.8 | Opus 5 | Opus 5.5 | Opus 5.5 |
| Opus 5.5 | Opus 4.8 | Opus 5 | Opus 5 | Opus 5 |
| Opus 5 | Opus 4.8 | フォールバックなし | 警告されない | フォールバックなし |
| Sonnet 5.6 | Sonnet 5 | Sonnet 5.5 | Sonnet 5.5 | Sonnet 5 |
| Sonnet 5.5 | Sonnet 5 | フォールバックなし | 警告されない | Sonnet 5 |

**フォールバックなし**は、リクエストが拒否で終了することを意味します。表に記載されたモデルをアカウントで使用できない場合、リクエストは別のモデルで再実行されるか、拒否で終了します。暗号解読のフォールバックには Claude Code v2.1.345 以降が必要です。

Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry では、Claude Code はこれらのターゲットを代わりにデプロイのモデル ID を通じて解決します。[Bedrock、Agent Platform、Foundry でフォールバックを有効にする](#enable-fallback-on-bedrock-agent-platform-and-foundry)を参照してください。

Claude Code は、警告されたリクエストをそのカテゴリのフォールバックモデルに切り替えると、そのモデルでリクエストを再実行します。メインの会話では、トランスクリプトに通知を表示します。事前に確認を求めるようにするには、[切り替える前に確認する](#ask-before-switching)を参照してください。許可リストでモデルが制限されている場合、セッションがどのモデルに切り替えられるかについては、[モデル選択を制限する](#restrict-model-selection)を参照してください。

フォールバック後、セッションはフォールバックモデルで続行されます。元のモデルに戻るには、[`/model`](#setting-your-model) を実行します。

#### フォールバック後の effort レベル

Claude Code がセッションをフォールバックモデルに切り替える際は、警告されたリクエストが実行されていた effort レベルを維持します。たとえば、デフォルトの `medium` で動作している Opus 5.5 のセッションが Opus 4.8 にフォールバックした場合、Opus 4.8 のデフォルトは `high` ですが、`medium` のままになります。

次のような場合は、別のレベルが適用されます。

* **ユーザー自身による変更**：effort レベルを選択したり、`/model` でモデルを選んだり、後でセッションを再開したりすると、警告されたリクエストのレベルは引き継がれなくなります。
* **1 ターンだけに設定された effort**：警告されたターンを `ultrathink` で引き上げた場合や、スキルの `effort` フロントマターがそのレベルを設定した場合、そのレベルはそのターンに適用されます。以降のターンは、[effort の解決順序](#adjust-effort-level)がフォールバックモデルに与えるレベルで実行されます。

フォールバック後にセッションに設定されているレベルを確認するには、`/effort status` を実行します。変更するには、`/effort` を実行します。

#### 暗号解読の警告に対するフォールバック

拒否メッセージに `` Details: `[cryptanalysis]` `` という行が表示された場合、セーフガードがリクエストを [`cryptanalysis` 拒否カテゴリ](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories#cryptography-research)で警告しています。このカテゴリは、広く使用されている暗号の解読を目的とした研究を対象としています。[Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude) は、この研究に対する警告を解除しません。

リクエストが再実行されるモデルについては、[自動モデルフォールバック](#automatic-model-fallback)の表を参照してください。

#### フォールバックのきっかけを確認する

フォールバックは、特殊な内容を何も送信する前に、セッションの最初のリクエストで発生することがあります。最初のリクエストには、CLAUDE.md の内容や git status などのワークスペースのコンテキストが含まれるためです。セキュリティや生物学に関する資料を含むリポジトリでは、そのコンテキストだけで分類器が反応することがあります。

カスタマイズがきっかけかどうかを確認するには、`claude --safe-mode` でセッションを開始します。これにより、CLAUDE.md、スキル、MCP サーバー、フックなどの[カスタマイズが無効になります](https://code.claude.com/docs/ja/debug-your-config.md#test-against-a-clean-configuration)。git status とディレクトリ名は引き続き含まれます。

#### 切り替える前に確認する

リクエストが警告されるたびにどうするかを判断したい場合は、`/config` を実行して **Switch models when a message is flagged** を選択し、**Ask each time** を選びます。設定ファイルで [`switchModelsOnFlag`](https://code.claude.com/docs/ja/settings-reference#switchmodelsonflag) を `false` に設定することもできます。すると、Claude Code はモデルを切り替えることになる警告されたリクエストで一時停止し、フォールバックモデルに切り替えるか、プロンプトを編集して再試行するかの 2 つの選択肢を表示します。

対話セッションで警告されたリクエストが初めてモデルを切り替えようとするとき、Claude Code は以降自動的に切り替えるかどうかを尋ねることがあります。これは `switchModelsOnFlag` を設定していない場合にのみ尋ねられ、選択内容はユーザー設定にそのキーとして保存されます。

代わりに現在のモデルに留まることを選んだ場合、保存される値は **Ask each time** と同じ `false` です。質問を閉じた場合、Claude Code は何も保存せず、次に警告されたリクエストがモデルを切り替えようとするときに再び尋ねます。

**Ask each time** を選んでいる場合、次のケースでは動作が異なります。

* Opus 5 や Sonnet 5.5 での生物学の警告のように、警告されたカテゴリにフォールバックモデルがない場合、Claude Code は確認を表示せず、リクエストは拒否で終了します。
* モバイルアプリ上の[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)では、編集して再試行することはできません。モデルを切り替えるか、デスクトップのブラウザまたはデスクトップアプリからセッションを続行してください。
* 確認を表示できない[非対話モード](https://code.claude.com/docs/ja/cli-reference.md#cli-flags)や SDK 統合では、警告されたリクエストは代わりに拒否でターンを終了します。
* Claude が [Agent ツール](https://code.claude.com/docs/ja/tools-reference.md#agent-tool-behavior)で開始するサブエージェントでは、Claude Code は確認のために一時停止せず、サブエージェントはモデルを切り替える代わりに失敗します。[サブエージェントは確認せずに切り替えるか失敗する](#subagents-switch-or-fail-without-asking)を参照してください。

#### サブエージェントは確認せずに切り替えるか失敗する

Claude が [Agent ツール](https://code.claude.com/docs/ja/tools-reference.md#agent-tool-behavior)で開始する組み込みまたはカスタムの[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)では、Claude Code は警告されたリクエストで[一時停止して確認](#ask-before-switching)しません。フォールバックモデルが利用可能な場合、`/config` での **Switch models when a message is flagged** の選択に応じて、リクエストがそのモデルで再実行されるか、サブエージェントが失敗します。

* **Switch automatically**、またはまだ選択していない場合：リクエストはフォールバックモデルで再実行され、セッションのモデルは変わりません
* **Ask each time**：サブエージェントは [`Agent terminated early due to an API error`](https://code.claude.com/docs/ja/errors#agent-terminated-early-due-to-an-api-error) と拒否メッセージで失敗します。Claude はそのエラーを受け取り、未完了のタスクをどうするかを判断します。サブエージェントがモデルを切り替えられるようにするには、**Switch automatically** を選びます。その場合、メインの会話も確認なしで切り替わるようになります。

フォールバックモデルが利用できない場合は、どちらを選んでいてもサブエージェントは同じように失敗します。

#### Bedrock、Agent Platform、Foundry でフォールバックを有効にする

[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud's Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、または [Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md) で[自動フォールバック](#automatic-model-fallback)を設定するには、`ANTHROPIC_DEFAULT_OPUS_MODEL` 環境変数に [Opus のモデル ID](#pin-models-for-third-party-deployments) を設定します。Fable と Sonnet のセッションでも設定してください。Opus にフォールバックする警告されたリクエストは、設定したバージョンで再実行されます。

次に、セッションで実行しているモデルに応じてセットアップを完了します。

* **Fable モデル**：`ANTHROPIC_DEFAULT_FABLE_MODEL` に Fable のモデル ID を設定します
* **Opus 5 以降**：完全なモデル ID で[セッションを開始](#setting-your-model)し、`ANTHROPIC_DEFAULT_OPUS_MODEL` には別の Opus モデルの ID を使用します
* **Sonnet 5.5 以降**：完全なモデル ID でセッションを開始し、警告されたリクエストを再実行させる別の Sonnet モデルの ID を `ANTHROPIC_DEFAULT_SONNET_MODEL` に設定します
* **`team-prod` など Claude Code が認識しないデプロイ名**：このリストにある Opus または Sonnet のバージョンを実行している場合は、[`modelOverrides`](#override-model-ids-per-version) でそのバージョンの ID をその名前にマッピングし、そのバージョンの手順に従います。マッピングがない場合、Claude Code v2.1.312 以降は Fable モデルと同じフォールバックモデルを使用します。

フォールバックモデルのコンテキストウィンドウは、セッションのコンテキストウィンドウ以上である必要があります。これらのプロバイダーでは、Fable モデル、Opus 5 以降、Sonnet 5.5 以降はデフォルトで [1M コンテキストウィンドウ](#extended-context)を使用します。`ANTHROPIC_DEFAULT_OPUS_MODEL` の Opus 4.8 や `ANTHROPIC_DEFAULT_SONNET_MODEL` の Sonnet 5 など、同じくデフォルトで 1M を使用するフォールバックモデルを固定してください。Claude Code が[そのモデルと照合できる](#pin-models-for-third-party-deployments) ID を使用してください。

警告されたリクエストが拒否で終了した場合は、[`/model`](#setting-your-model) でモデルを切り替えて再試行してください。

#### セキュリティ研究と生物学のワークロード

ペネトレーションテスト、Capture the Flag（CTF）演習、生物学関連のコードベースなど、攻撃的セキュリティや生物学のワークロードでは、フォールバックが頻繁に、多くの場合最初のリクエストでトリガーされます。警告されたリクエストが正当な作業を妨げる場合は、[Cyber Verification Program](https://support.claude.com/en/articles/14604842-cyber-verification-program) と [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program) を参照するか、Anthropic のアカウントチームにお問い合わせください。

## Effort と思考

Claude が応答する前にどれだけ推論するかを制御するには、[effort レベルを調整する](#adjust-effort-level)か、[拡張思考](#extended-thinking)の設定を変更します。

### effort レベルを調整する

[effort レベル](https://platform.claude.com/docs/en/build-with-claude/effort)は適応的推論を制御します。適応的推論により、モデルはタスクの複雑さに基づいて、各ステップで思考するかどうか、またどの程度思考するかを判断します。

利用可能な effort レベルはモデルによって異なります。ここに記載されていないモデルは effort をサポートしていません。

| モデル | レベル |
| :- | :- |
| Fable モデル | `low`、`medium`、`high`、`xhigh`、`max` |
| Opus 4.7 以降、Sonnet 5 以降、Haiku 5.5 | `low`、`medium`、`high`、`xhigh`、`max` |
| Opus 4.6 と Sonnet 4.6 | `low`、`medium`、`high`、`max` |

アクティブなモデルがサポートしていないレベルを設定した場合、Claude Code は設定したレベル以下でサポートされている最も高いレベルにフォールバックします。たとえば、Opus 4.6 では `xhigh` は `high` として動作します。組織またはユーザー自身の設定によって、モデルが提供するレベルに上限を設けることもできます。[組織の effort 制限](#organization-effort-limits)を参照してください。

Claude Code は、次の順序でセッションの effort レベルを解決し、最初に該当したものを採用します。

1. [`CLAUDE_CODE_EFFORT_LEVEL`](https://code.claude.com/docs/ja/env-vars#variables) 環境変数

2. `/effort`、`/model` ピッカー、[`applyFlagSettings()`](https://code.claude.com/docs/ja/agent-sdk/typescript#applyflagsettings) などでセッション内で選んだレベル

3. `--effort` を付けた起動

4. 設定：モデルに対して保存したレベルまたは [`effortLevel`](https://code.claude.com/docs/ja/settings-reference#effortlevel) キー。これらの間および設定ファイル間の優先順位は [`modelSettings`](https://code.claude.com/docs/ja/settings-reference#modelsettings) に記載されています

   [Owner](https://code.claude.com/docs/ja/server-managed-settings.md#access-control) が [**Always start with the default model and effort level**](https://claude.ai/admin-settings/models) 設定をオンにしている場合、Owner が設定したデフォルトのレベルは、ユーザー設定、プロジェクト設定、ローカル設定のレベルを上書きします。このレベルは[組織のデフォルトモデル](#organization-default-model)にのみ適用されます。

5. モデルのデフォルトの effort：

   * `medium`：Fable 5.2、Opus 5.5 以降、Sonnet 5.5 以降、Haiku 5.5
   * `xhigh`：Opus 4.7
   * `high`：[effort レベルの表](#adjust-effort-level)にあるその他のモデル

   組織が[組織のデフォルトモデル](#organization-default-model)にデフォルトの effort レベルを設定している場合、そのモデルを実行するときはそのレベルがデフォルトになります。

自動モデルフォールバックの後に適用されるレベルについては、[フォールバック後の effort レベル](#effort-level-after-a-fallback)を参照してください。サブエージェントとチームメイトについては、[サブエージェントとチームメイトの effort レベル](#effort-level-of-subagents-and-teammates)を参照してください。

すべてのモデルにデフォルトの effort レベルを設定するには、プロジェクト設定、ローカル設定、管理設定、または `--settings` フラグで渡す設定に、トップレベルの `effortLevel` キーを追加します。ユーザー設定ファイルでは、Claude Code は Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2、およびそれ以降のモデルに対してトップレベルの `effortLevel` キーを無視します。

マシン上の対話型セッションで `/effort` または `/model` を使用して low、medium、high、または xhigh を設定する場合、その設定がどのくらい持続するかは、確定の方法によって選択します：

* `/effort` スライダーまたは `/model` ピッカーでの `Enter`、または `/effort` の後にレベルを入力：レベルをデフォルトとして保存します
* `/effort` スライダーまたは `/model` ピッカーでの `s`：このセッションにのみレベルを適用します。Claude Code v2.1.257 以降が必要です

Claude Code はユーザー設定の [`modelSettings`](https://code.claude.com/docs/ja/settings-reference#modelsettings) キーの下にモデルごとのレベルを保存するため、各モデルはそれぞれ独自の保存済みレベルを保持します。

`max` は最も深い推論レベルです。`CLAUDE_CODE_EFFORT_LEVEL` 環境変数で設定しない限り、Claude Code は `max` を現在のセッションにのみ適用します。

> [!NOTE]
>
> [Remote Control](https://code.claude.com/docs/ja/remote-control.md#what-connected-devices-see) で接続したスマートフォンやブラウザの effort コントロールから選んだレベルは、そのセッションにのみ適用されます。

[`-p` 実行](https://code.claude.com/docs/ja/headless)で `/effort` を使ってレベルを設定した場合、Claude Code はそのセッションにのみ適用します。

`/effort` スライダーには **Ultracode** トグルもあります。Ultracode はモデルの effort レベルではなく Claude Code の設定です。オンにすると、Claude はセッションの effort レベルにかかわらず、本格的なタスクに対して[動的ワークフロー](https://code.claude.com/docs/ja/workflows.md)をオーケストレーションします。永続的に設定できる場所については、[`ultracode`](https://code.claude.com/docs/ja/settings-reference#ultracode) 設定を参照してください。

`/effort` または `ultracode` 設定で ultracode をオンまたはオフにしても、effort レベルは変わりません。`--effort ultracode` フラグと Agent SDK の `effortLevel: "ultracode"` 値は、ultracode をオンにすると同時にレベルを `xhigh` に設定します。`/effort` スライダーや `/model` ピッカーでレベルを選んでも、ultracode はそのままです。

ultracode は次のいずれかの方法でオンにできます。

* **`/effort`**：`/effort ultracode` を実行すると現在のセッションでオンになり、`/effort ultracode off` を実行するとオフになります。`/effort` スライダーでは、`Tab` を押して **Ultracode** トグルを切り替え、`Enter` で適用します
* **`--effort` フラグ**：`claude --effort ultracode` で起動すると、`xhigh` の effort で ultracode をオンにした状態でセッションが開始されます
* **`ultracode` 設定**：設定ファイル、`--settings`、または Agent SDK のコントロールリクエストで [`"ultracode": true`](https://code.claude.com/docs/ja/settings-reference#ultracode) を設定します。[`applyFlagSettings()`](https://code.claude.com/docs/ja/agent-sdk/typescript#applyflagsettings) リクエストは `effortLevel: "ultracode"` も受け付け、ultracode をオンにして effort レベルを `xhigh` に設定します

`/effort ultracode off` 形式、スライダーのトグル、`xhigh` 以外の effort レベルで ultracode をオンのまま維持することには、Claude Code v2.1.284 以降が必要です。v2.1.284 より前は、ultracode をオンにするとセッションが `xhigh` の effort に設定され、別のレベルを選ぶとオフになり、`xhigh` 未満の effort 上限があると利用できませんでした。

`--effort` フラグまたは Agent SDK の `effortLevel` 値に `ultracode` を渡すには、Claude Code v2.1.203 以降が必要です。v2.1.203 より前は、`--effort ultracode` は `Unknown --effort value 'ultracode'` を出力し、セッションはデフォルトの effort で開始されていました。

永続化される `effortLevel` 設定と `CLAUDE_CODE_EFFORT_LEVEL` 環境変数は `ultracode` を受け付けません。`CLAUDE_CODE_EFFORT_LEVEL` または [effort 上限](#organization-effort-limits)によってセッションのレベルが設定されている場合、ultracode はそのレベルでオンのままになります。

次の場合、Ultracode は利用できません。

* [ワークフローがオフになっている](https://code.claude.com/docs/ja/workflows.md#turn-workflows-off)
* モデルが `xhigh` の effort をサポートしていない

これらの場合、`--effort ultracode` は ultracode をオフにした状態で、モデルと上限が許容する最も高い effort レベル（最大 `xhigh`）でセッションを開始します。

#### effort レベルを選ぶ

各レベルは、トークン消費と能力のトレードオフです。デフォルトはほとんどのコーディングタスクに適しています。異なるバランスが必要な場合に調整してください。

| レベル | 使用する場面 |
| :- | :- |
| `low` | ブレインストーミング、最初の下書き、名前の変更のような小さな変更など、結果を 1 つずつ確認する素早いやり取り |
| `medium` | このレベルがデフォルトの Opus と Sonnet のモデルでは、新機能の実装など、範囲が明確な日常的なエンジニアリング作業。デフォルトがより高いモデルでは、ある程度の知能と引き換えにできるコスト重視の作業 |
| `high` | 既存のコードベースのバグ修正など、検証が重要な作業やエッジケースが発生しやすい作業 |
| `xhigh` | より多くのトークン消費でより深い推論 |
| `max` | セキュリティ脆弱性の発見など、ユーザーの関与なしに Claude に取り組ませたい難しい問題。`max` は収穫逓減を示すことがあり、考えすぎる傾向があるため、広く採用する前にテストしてください |

同じタスクを各レベルで実行した結果を見るには、ブログの [Using Claude Code: Spending your effort](https://claude.dev/blog/spending-your-effort/) をお読みください。

effort のスケールはモデルごとに調整されているため、同じレベル名でもモデル間で同じ基礎値を表すわけではありません。

#### 一度限りの深い推論に ultrathink を使う

プロンプトのどこかに `ultrathink` を含めると、セッションの effort 設定を変更せずに、そのターンでより深い推論を要求できます。Claude Code はこのキーワードを認識し、コンテキスト内に指示を追加します。「think」、「think hard」、「think more」などのその他の表現は、Claude Code が通常のプロンプトテキストとしてそのまま渡し、キーワードとしては認識しません。

そのターンを `xhigh` の effort にも引き上げるには、次のいずれかの場所にこの単語を入力します。

* ターミナルのプロンプト。ターンを引き上げられる場合、この単語は虹色で表示されます。Claude Code v2.1.311 以降が必要です。
* VS Code のチャットボックス。ここでもこの単語は虹色で表示されます。Claude Code v2.1.316 以降が必要です。
* デスクトップアプリの Code タブのローカルセッション。Claude Code v2.1.316 以降が必要です。

新しいターンを開始するときに単語が虹色にならない場合は、次のいずれかを試してください。

* 引用符、括弧、パス、コマンドなどの外側に、`/` で始まらないプロンプト内で入力し直す
* `CLAUDE_CODE_EFFORT_LEVEL` が `xhigh` 未満に設定されている場合は設定を解除する。または、自分の [`maxEffortLevel`](https://code.claude.com/docs/ja/settings-reference#maxeffortlevel) を `xhigh` 以上に引き上げる。[effort 制限](#organization-effort-limits)がある組織に所属している場合は、組織の管理者に引き上げを依頼する
* セッション内で `/model` を実行し、Opus 5.5 以降、Sonnet 5.5 以降、Haiku 5.5、Fable 5.1 以降のいずれかに切り替える
* Claude Code v2.1.347 より前の Amazon Bedrock、Agent Platform、[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) 上など、`ultrathink` でターンを引き上げられない場合は、[effort レベルを](#set-the-effort-level) `xhigh` に設定する

コンテキスト内の指示も含めてこのキーワードをオフにするには、シェルまたは[設定ファイル](https://code.claude.com/docs/ja/env-vars.md#in-settings-files)で `CLAUDE_CODE_DISABLE_ULTRATHINK` を `1` に設定します。Claude Code v2.1.316 以降が必要です。

#### effort レベルを設定する

effort は次のいずれかの方法で変更できます。

* **`/effort`**：引数なしで `/effort` を実行するとインタラクティブなスライダーが開き、`/effort` の後にレベル名を続けると直接設定でき、`/effort auto` を実行するとアクティブなモデルの保存済みレベルがクリアされます
* **`/model` 内**：モデルを選択する際に、左右の矢印キーで effort スライダーを調整します。新しいレベルは、遅くとも次のメッセージから適用されます。それまでは、新しいモデルであっても Claude が以前のレベルで作業を続けることがあります。`CLAUDE_CODE_EFFORT_LEVEL` など、[選択したレベルより優先されるソース](#adjust-effort-level)が適用されている間は、Claude は代わりにそのソースのレベルで作業します。
* **`Shift+Up` と `Shift+Down`**：プロンプト入力で[次に高いまたは低いレベルに移動します](#change-the-effort-level-with-keyboard-shortcuts)。現在のセッションにのみ適用されます
* **`--effort` フラグ**：Claude Code の起動時にレベル名を渡して、1 つのセッションに設定します
* **環境変数**：`CLAUDE_CODE_EFFORT_LEVEL` にレベル名を設定します。Claude Code が [effort レベルを送信しない](#send-no-effort-level)ようにするには、代わりに `auto` または `unset` を設定します
* **設定**：[`modelSettings`](https://code.claude.com/docs/ja/settings-reference#modelsettings) でモデルごとのレベルを設定するか、レベルが設定されていないモデルのデフォルトとして [`effortLevel`](https://code.claude.com/docs/ja/settings-reference#effortlevel) に `low`、`medium`、`high`、`xhigh` のいずれかを設定します。どちらのキーでも `max` はレベルとして受け付けられず、`ultracode` には専用の [`ultracode`](https://code.claude.com/docs/ja/settings-reference#ultracode) キーがあります
* **接続されたデバイスから**：[Remote Control](https://code.claude.com/docs/ja/remote-control.md#what-connected-devices-see) セッションで、スマートフォンまたはブラウザの effort コントロールからレベルを選びます。レベルは現在のセッションにのみ適用されます。Claude Code v2.1.234 以降が必要です
* **スキルとサブエージェントのフロントマター**：[スキル](https://code.claude.com/docs/ja/skills.md#frontmatter-reference)または[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#supported-frontmatter-fields)の markdown ファイルで `effort` を設定すると、そのスキルまたはサブエージェントの実行時に effort レベルを上書きします

スキルの `effort` は、そのスキルが実行されたターンの終了まで適用されます。`context: fork` の場合は、フォークされたサブエージェントの実行中に適用されます。サブエージェントの `effort` は、[呼び出し時に上書きされない](https://code.claude.com/docs/ja/sub-agents.md#choose-an-effort-level)限り、サブエージェントの実行中に適用されます。いずれかが適用されている間、スキルまたはサブエージェントは、起動時に指定したレベル、保存したレベル、選択したレベルにかかわらず、そのレベルで実行されます。`CLAUDE_CODE_EFFORT_LEVEL` が設定されている場合は、代わりにそのレベルが適用されます。

[`maxEffortLevel`](https://code.claude.com/docs/ja/settings-reference#maxeffortlevel) または[組織の effort 上限](#organization-effort-limits)は、スキルやサブエージェントが実行されるレベルを引き続き制限します。[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `effortLevel` を設定した場合、Claude Code は[effort の解決順序](#adjust-effort-level)の設定のステップでそれを適用し、ユーザーは引き続き `/effort` や `--effort` でレベルを変更できます。ユーザーを特定のレベル以下に制限するには、[`maxEffortLevel`](https://code.claude.com/docs/ja/settings-reference#maxeffortlevel) を設定します。

#### キーボードショートカットで effort レベルを変更する

medium から high へのように、次に高いまたは低い [effort レベル](#choose-an-effort-level)に移動するには、プロンプト入力で次のいずれかのショートカットを押します。変更は現在のセッションにのみ適用されます。

* **レベルを上げる**：`Shift+Up` または `Ctrl+X =`
* **レベルを下げる**：`Shift+Down` または `Ctrl+X -`

`Ctrl+X` の後は、2 つ目のキーを押す前に Ctrl を離してください。Apple Terminal などのターミナルは `Ctrl+=` を送信しないためです。

ショートカットを押した後に Claude Code が **Change effort level?** と確認し、それを確定した場合、[プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md)のミスにより、Claude の次の応答が遅くなり、コストが高くなることがあります。

> [!NOTE]
>
> ショートカットを使用するには、Claude への接続方法ごとに次の要件があります。
>
> * **Claude サブスクリプションまたは Anthropic API キー**：[機能フラグを取得する](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)セッションで Claude Code v2.1.311 以降。`Ctrl+X` ショートカットには v2.1.323 以降が必要です
> * **[クラウドプロバイダー](https://code.claude.com/docs/ja/feature-availability.md#availability-by-model-provider)**：v2.1.354 以降で、Fable 5.1 以降、または Opus、Sonnet、Haiku のバージョン 5.5 以降。[`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/ja/env-vars#variables) を設定している場合は利用できません
> * **[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway)**：利用できません

effort ショートカットをオフにするには、[`chat:increaseEffort` と `chat:decreaseEffort`](https://code.claude.com/docs/ja/keybindings#chat-actions) キーボードショートカットアクションに割り当てられたすべてのキーの[割り当てを解除](https://code.claude.com/docs/ja/keybindings.md#unbind-default-shortcuts)します。

#### ショートカットで effort レベルが変わらない場合

Apple Terminal、Git Bash、Konsole などの一部のターミナルは、`Shift+Up` と `Shift+Down` を Claude Code に常に渡すとは限りません。これらのキーを押しても何も起こらない場合やウィンドウがスクロールする場合は、代わりに [Ctrl+X ショートカット](#change-the-effort-level-with-keyboard-shortcuts)を使用してください。それでもレベルが変わらない場合は、[要件](#change-the-effort-level-with-keyboard-shortcuts)を確認するか、[`/effort` でレベルを選んで](#adjust-effort-level)ください。

#### サブエージェントとチームメイトの effort レベル

メインの会話と同じモデルでは、[ほかにレベルが設定されていない](https://code.claude.com/docs/ja/sub-agents.md#when-a-subagent-has-no-effort-field-or-parameter)[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-an-effort-level)または[チームメイト](https://code.claude.com/docs/ja/agent-teams.md#specify-teammates-and-models)は、セッション内で選んだレベル、または `--effort` で設定したレベルで実行されます。別のモデルでは、そのレベルは適用されません。サブエージェントのレベルを選ぶには、その定義で `effort` を設定します。

#### 設定した effort レベルを確認する

セッションヘッダーに表示されるレベル（たとえば「with low effort」）は、effort 設定またはモデルのデフォルトに由来します。レベルを変更すると、フッターにも一時的にレベルが表示されますが、Claude は[まだ古いレベルで作業している](#when-a-new-effort-level-starts)可能性があります。

#### 新しい effort レベルが適用されるタイミング

ターミナルセッションでは、`/effort` が新しいレベルを確定すると、次に送信するメッセージはそのレベルで実行されます。このメッセージは、進行中のターンが終了した後、または[Claude がまだ作業している間](https://code.claude.com/docs/ja/interactive-mode.md#queue-messages-while-claude-works)に送信できます。

* **ターンの終了後**：それまで何もする必要はなく、ターンが以前のレベルのまま終了するのは想定どおりです
* **Claude がまだ作業している間**：`keep going` などのメッセージを入力して `Enter` を押すと、ターンを中断せずにキューに追加できます。Claude は現在のツール呼び出しが完了したとき、遅くともターンの終了時にそのメッセージを受け取り、それ以降は新しいレベルで作業します。

#### effort レベルを送信しない

Claude Code が[サポートされているモデル](#adjust-effort-level)に effort レベルを送信しない場合、Claude Code のデフォルトではなく [API のデフォルト](https://platform.claude.com/docs/en/build-with-claude/effort)が適用されます。Claude Code が何も送信しないようにするには、`CLAUDE_CODE_EFFORT_LEVEL` を値 `auto` または値 `unset` で export しているシェルから `claude` を起動します。どちらの値も同じ動作になります。

```bash theme={null}
export CLAUDE_CODE_EFFORT_LEVEL=auto
```

effort レベルが送信されていない間、セッションヘッダーとフッターには effort レベルが表示されません。送信されていないことを確認するには、Claude Code のプロンプトで `/effort status` を実行します。

* **`Effort level: auto`**：effort レベルは送信されていません。
* **`Effort level: auto (currently <level>)`**：レベルがまだ送信されています。何も送信しないようにするには、effort レベルの上限をすべて解除します。
  * **[`maxEffortLevel`](https://code.claude.com/docs/ja/settings-reference#maxeffortlevel) 設定**：削除するか、`max` に設定します
  * **[ロールごとの制限](#organization-effort-limits)**：組織の管理者に `high` 以上への引き上げを依頼し、その後 Claude Code を再起動します

> [!NOTE]
>
> v2.1.304 より前は、レベルが送信されていない場合でも、`/effort status` は `Effort level: auto (currently high)` を出力していました。

#### アダプティブ推論と固定の思考予算

適応的推論では各ステップでの思考が任意になるため、Claude は日常的なプロンプトにはより速く応答し、深い思考はそれが役立つステップのために取っておくことができます。プロンプトや `CLAUDE.md` ファイルで思考を増やしたり減らしたりするよう求める方法については、[Steering how often Claude thinks](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost#tuning-thinking-behavior) を参照してください。

Fable モデル、Sonnet 5 以降、Haiku 5.5、Opus 4.7 以降は常にアダプティブ推論を使用します。固定の思考予算モードと `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` はこれらのモデルには適用されません。

Opus 4.6 と Sonnet 4.6 では、`CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1` を設定すると、`MAX_THINKING_TOKENS` で制御される以前の固定の思考予算に戻せます。[環境変数](https://code.claude.com/docs/ja/env-vars.md)を参照してください。

### 拡張思考

拡張思考は、Claude が応答する前に出力する推論です。[アダプティブ推論](#adjust-effort-level)をサポートするモデルでは、effort レベルが思考量の主な制御手段です。以下の設定は、思考のオン/オフと表示方法を制御します。Anthropic API で思考をオフにしている場合、Opus 5 など[その組み合わせを受け付けない](https://code.claude.com/docs/ja/errors.md#effort-isnt-available-with-thinking-turned-off)ことを Claude Code が把握しているモデルには、より高いレベルではなく effort `high` を送信します。

| 制御 | 設定方法 |
| :- | :- |
| 現在のセッションで切り替える | macOS では `Option+T`、Windows と Linux では `Alt+T` を押します |
| グローバルのデフォルトを設定する | `/config` を実行して思考モードを切り替えます。`~/.claude/settings.json` に `alwaysThinkingEnabled` として保存されます |
| 環境変数で無効にする | [`MAX_THINKING_TOKENS=0`](https://code.claude.com/docs/ja/env-vars) を設定します |

Claude Code はデフォルトで思考の出力を折りたたみます。`Ctrl+O` を押して詳細モードを切り替えると、推論がグレーの斜体テキストで表示されます。Anthropic API 上の対話セッションはデフォルトで秘匿化された思考ブロックを受け取るため、展開時に完全な要約を表示したい場合は、設定で [`showThinkingSummaries: true`](https://code.claude.com/docs/ja/settings-reference#showthinkingsummaries) を設定してください。折りたたまれていても秘匿化されていても、生成されたすべての思考トークンに対して課金されます。

#### 思考をオフにできない場合

Opus 5.5 以降、Sonnet 5.5 以降、Haiku 5.5、Fable モデルでは思考をオフにできません。これらのモデルでは、セッションのトグルと `/config` の行に `Thinking can't be turned off` が表示されます。これらのモデルの思考量を変更するには、[effort レベルを設定](#set-the-effort-level)してください。

思考を停止または削減するには、プロバイダーに応じた手順を使用します。

* **Anthropic API**：`claude-opus-5`、`claude-sonnet-5`、`claude-haiku-4-5` などのモデルでは思考をオフにできます。`sonnet` などの[エイリアス](#model-aliases)は思考をオフにできないモデルを選択するため、ID で[モデルを設定](#setting-your-model)してください。
* **[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)**：Amazon Bedrock や Microsoft Foundry などのプロバイダーでは、[アダプティブ推論](#adaptive-reasoning-and-fixed-thinking-budgets)を備えたモデルは思考をオフにしていても思考する場合があります。思考を減らすには、[effort レベルを下げて](#set-the-effort-level)ください。

## 拡張コンテキスト

大規模なコードベースでの長いセッションでは、[対応するモデル](https://platform.claude.com/docs/en/models/overview#all-models)で 100 万トークンのコンテキストウィンドウを使用できます。

Fable モデル、Sonnet 5 以降、Haiku 5.5、Opus 4.7 以降は、デフォルトで 1M ウィンドウで動作し、`[1m]` サフィックスは不要です。これには、Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 上のセッションや、[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) のセッションも含まれます。代わりに 200K ウィンドウで実行するには、[1M コンテキストをオフにする](#turn-off-1m-context)を参照してください。

Opus 4.6 と Sonnet 4.6 が 1M に到達するのは `[1m]` バリアントを通じてのみで、そのバリアントへのアクセスはプランによって異なります。Team Standard と Team Premium の両方のシートを含む Max、Ultra、Team、Enterprise プランでは、1M コンテキストの Opus 4.6 はサブスクリプションに含まれています。1M コンテキストの Sonnet 4.6 は、Max と Ultra を含むすべてのサブスクリプションプランで[使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)が必要です。

| プラン | 1M コンテキストの Opus 4.6 | 1M コンテキストの Sonnet 4.6 |
| - | - | - |
| Max、Ultra、Team、Enterprise | サブスクリプションに含まれる | [使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)が必要 |
| Pro | [使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)が必要 | [使用クレジット](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)が必要 |
| API と従量課金 | フルアクセス | フルアクセス |

Claude Code がこれらのプラン要件を確認するのは、Anthropic API に直接接続する場合のみです。`ANTHROPIC_BASE_URL` を [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway#subscriptions-and-gateways)に向け、保存済みの claude.ai ログインがアクティブな認証情報のままである場合、Claude Code はプランの使用クレジットを確認しません。`[1m]` オプションは `/model` で引き続き利用でき、リクエストが成功するかどうかはゲートウェイが判断します。v2.1.229 より前は、この構成でアカウントの使用クレジットを確認できない場合、Claude Code は `/model sonnet[1m]` を拒否していました。

拡張コンテキストがサブスクリプションに含まれるプランでは、使用量は引き続きサブスクリプションでカバーされます。使用クレジットを通じて拡張コンテキストにアクセスするプランでは、トークンは使用クレジットに課金されます。Anthropic API での長いプロンプトの料金については、[長いコンテキストの料金](https://platform.claude.com/docs/en/about-claude/pricing#long-context-pricing)を参照してください。

### Opus 4.6 または Sonnet 4.6 で 1M コンテキストを選択する

[Pro、Max、Ultra プラン](#sonnet-4-6-model-list)の Sonnet 4.6 では、`claude --model 'claude-sonnet-4-6[1m]'` でセッションを開始します。

1M バリアントを名前で選択するには、モデルエイリアスまたは完全なモデル名に `[1m]` サフィックスを付けます。

```text theme={null}
# Append [1m] to a full model name
/model claude-opus-4-6[1m]
/model claude-sonnet-4-6[1m]

# Or to an alias: the suffix applies to the model the alias resolves to
/model opus[1m]
```

### LLM ゲートウェイ経由でのコンテキストウィンドウ

`ANTHROPIC_BASE_URL` を [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)やその他のプロキシに設定した場合、Claude Code は認識した各モデルに、Anthropic API 上でそのモデルが持つのと同じコンテキストウィンドウを与えます。[デフォルトで 1M ウィンドウで動作するモデル](#extended-context)は、`[1m]` バリアントなしでそれを得ます。Opus 4.6 のように `[1m]` バリアントを通じてのみ 1M に達するモデルは、それがない場合は 200K で動作します。

Claude Code は、ゲートウェイやその背後のサーバーが強制するより低い制限を検出できません。ゲートウェイが 200K トークンを超えるリクエストを拒否する場合は、Claude Code を起動する環境で [`CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`](https://code.claude.com/docs/ja/env-vars) を設定して、すべてのモデルのセッションが[その境界で圧縮される](#set-the-auto-compact-window)ようにしてください。

### 1M コンテキストをオフにする

セッションを 200K ウィンドウに保つには、シェルまたは[設定ファイル](https://code.claude.com/docs/ja/env-vars.md#set-environment-variables)で `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` を設定します。Claude Code はモデルピッカーから `[1m]` モデルバリアントを削除します。また、[デフォルトで 1M ウィンドウで動作するモデル](#extended-context)を、200K のコンテキストウィンドウを持つものとして扱います。

* 自動圧縮がオンの場合、セッションは[自動圧縮](#set-the-auto-compact-window)によって 200K の境界で圧縮されます。Claude Code は自動圧縮のウィンドウをモデルのコンテキストウィンドウに制限するため、自動圧縮のウィンドウを 200K より大きく設定しても制限は解除されません。
* 自動圧縮がオフの場合、セッションは圧縮されず、200K の境界で[コンテキスト制限エラー](https://code.claude.com/docs/ja/errors.md#prompt-is-too-long)により停止します。

### Haiku 5.5 のコンテキストウィンドウと料金

Anthropic API では、Haiku 5.5 はすべてのプランで 1M コンテキストウィンドウで動作します。

Haiku 5.5 のリクエストは、プロンプトが 100K トークンを超えるとトークンあたりのコストが高くなります。両方の料金については、[Anthropic の料金](https://platform.claude.com/docs/en/about-claude/pricing)を参照してください。デフォルトでは、Haiku 5.5 のセッションは[約 400K トークン](#compaction-near-400k-on-a-1m-model)で圧縮されますが、[場合によってはそれより後](#sessions-that-run-past-400k-on-auto)になることもあります。より早く圧縮するには、モデルに[より小さい自動圧縮ウィンドウを設定](#set-the-auto-compact-window)してください。

## コンテキストウィンドウと自動圧縮

自動圧縮ウィンドウとは、Claude Code が会話を圧縮する前にコンテキストウィンドウがどこまで埋まってよいかを示すものです。各メカニズムでコンテキスト圧縮が何を保持し何を破棄するかについては、[コンテキスト圧縮後に残るもの](https://code.claude.com/docs/ja/context-window.md#what-survives-compaction)を参照してください。

### 自動圧縮ウィンドウを設定する

> [!NOTE]
>
> Claude Code が `CLAUDE_CODE_AUTO_COMPACT_WINDOW` の値について警告した場合は、[この変数の値と警告](#claude_code_auto_compact_window-values)を参照してください。

自動圧縮ウィンドウは次の場所で設定できます。

* **現在のモデルについて、現在のセッションとそれ以降のセッション**：`/autocompact 500k` のように、値を指定して `/autocompact` を実行します。Claude Code はこの値をユーザー設定の [`modelSettings`](https://code.claude.com/docs/ja/settings-reference#modelsettings) に現在のモデル用として保存し、現在のセッションに適用します。管理設定など、より優先順位の高い[設定スコープ](https://code.claude.com/docs/ja/settings.md#settings-precedence)がそのモデルまたはすべてのモデルに対して独自のウィンドウを設定している場合、コマンドは値を保存しますが、セッションではそのスコープのウィンドウが維持され、コマンドはその旨を表示します。使用中のモデル向けに調整されたウィンドウに戻すには、`/autocompact auto` を実行します。v2.1.288 より前は、このコマンドはすべてのモデルに共通の 1 つのウィンドウを、トップレベルの `autoCompactWindow` として保存していました。
* **すべてのモデル**：設定ファイルで [`autoCompactWindow`](https://code.claude.com/docs/ja/settings-reference#autocompactwindow) を設定します（例：`~/.claude/settings.json` に `"autoCompactWindow": 200000` を記述）。`/autocompact` でモデルごとに保存したウィンドウは、そのモデルについては同じファイル内のこのキーよりも優先されます。
* **1 回の起動のみ**：[`--autocompact`](https://code.claude.com/docs/ja/cli-reference#cli-flags) フラグを付けて Claude Code を起動します（例：`claude --autocompact 500k`）。このフラグで指定したサイズは、保存済みの設定を変更することなく、管理設定を含むあらゆる設定スコープで設定されたウィンドウを上書きします。
* **スクリプトおよびクラウド環境**：[`CLAUDE_CODE_AUTO_COMPACT_WINDOW`](https://code.claude.com/docs/ja/env-vars) に `200000` などのトークン数を設定します。Claude Code が[値を無視する](#claude_code_auto_compact_window-values)場合を除き、この変数はコマンド、フラグ、`autoCompactWindow` 設定よりも優先されます。その場合、`/autocompact` は値を保存せずに上書きされていることを報告します。
* **1 つのサブエージェントのみ**：[1 つのサブエージェントの自動圧縮ウィンドウを設定する](https://code.claude.com/docs/ja/sub-agents.md#subagent-auto-compact-window)を参照してください。

コマンドとフラグには、100K トークン以上のウィンドウサイズを次のいずれかの形式で指定できます。

* `200000` のような単純なトークン数
* `500k` や `1M` のような `k` または `M` の接尾辞付きの値
* 100 から 1000 までの数値のみ（千単位を意味し、`200` は 200,000 に設定されます）

どの方法でウィンドウを設定しても、Claude Code はウィンドウの上限をモデルのコンテキストウィンドウに制限します。

#### クラウドセッション用の自動圧縮ウィンドウを保存する

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)の自動圧縮ウィンドウを設定するには、ターミナル、VS Code、[Desktop アプリ](https://code.claude.com/docs/ja/desktop.md)、または claude.ai/code のセッション中に、サイズを指定して [`/autocompact`](#set-the-auto-compact-window) を実行します。claude.ai サブスクリプションでサインインしている場合、Claude Code はそのサイズを現在のモデル用としてアカウントに保存します。

このコマンドは、[プロジェクトスレッド](https://code.claude.com/docs/ja/claude-projects.md)の外で、`CLAUDE_CODE_AUTO_COMPACT_WINDOW` 環境変数が設定されていないセッションで実行してください。ターミナルまたは VS Code では、[機能フラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)を有効にした状態で Claude Code v2.1.340 以降を使用してください。現在のモデルの保存済みサイズをクリアするには、`/autocompact auto` を実行します。

クラウドセッションがアカウントに保存されたサイズを使用するかどうかは、セッションの種類によって異なります。

* **claude.ai/code から開始するセッションなど、自分で開始するほとんどのクラウドセッション**：これらのセッションは、上書きされていない限り、アカウントに保存されたサイズを使用します。上書きの例としては、リポジトリの `.claude/settings.json` や、[クラウド環境の](https://code.claude.com/docs/ja/cloud-environments.md#set-environment-variables) `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 変数があります
* **[プロジェクトスレッド](https://code.claude.com/docs/ja/claude-projects.md)、[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)、[セルフホストセッション](https://code.claude.com/docs/ja/self-hosted-environments)**：これらのセッションはアカウントに保存されたサイズを使用しません

#### `CLAUDE_CODE_AUTO_COMPACT_WINDOW` の値と警告

`CLAUDE_CODE_AUTO_COMPACT_WINDOW` の値を引用した警告は、セッションがその値を設定したとおりには使用していないことを意味します。警告を止めるには、`CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` のような数値を設定してください。Claude Code v2.1.304 以降では、`200k` や `1M` のように、千を表す `k` または百万を表す `M` を付けて数値を記述することもできます。

表示された警告の文言を最初の列で探し、同じ行でセッションが使用するウィンドウと変更すべき内容を確認してください。

| 警告に含まれる文言 | セッションが使用するウィンドウ | 変更する内容 |
| :- | :- | :- |
| `reads as <N> tokens, so Claude Code treats it as the 100k minimum` | 100,000 トークンとモデルのコンテキストウィンドウのうち小さい方 | `200000` など `100000` 以上の値を設定します。`200` を千単位のつもりで指定した場合は `200k` を設定します |
| `isn't a usable size, so Claude Code ignores it` | `--autocompact`、`/autocompact`、`autoCompactWindow` で指定したウィンドウ。いずれも設定されていない場合は[デフォルト](#default-auto-compact-thresholds) | `200000` などの数値を設定するか、変数の設定を解除します |

接尾辞のない数値はそのままのトークン数として読み取られるため、`/autocompact 200` は 200,000 を意味するのに対し、`CLAUDE_CODE_AUTO_COMPACT_WINDOW=200` は 200 トークンを意味します。

### デフォルトの自動圧縮のしきい値

自動圧縮ウィンドウを設定していない場合、Claude Code は会話がモデルのコンテキスト上限に達した時点で圧縮します。ただし、次のセッションは例外です。

* [拡張コンテキスト](#extended-context)を使用しない Sonnet 4.6 と Opus 4.6 は 200K の境界で圧縮します
* [`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/ja/env-vars) を設定すると、Sonnet 5 や Fable モデルなど、ネイティブで 1M のウィンドウを持つモデルは 200K の境界で圧縮します
* ネイティブで 1M のウィンドウを持つ現行モデルは、デフォルトで[約 400K トークン付近](#compaction-near-400k-on-a-1m-model)で圧縮するか、[場合によってはそれより後](#sessions-that-run-past-400k-on-auto)に圧縮します。これらのモデルには、Fable モデル、Sonnet 5 以降、Haiku 5.5、Opus 4.7 以降が含まれます。カスタムの `ANTHROPIC_BASE_URL` を使用している場合は、[ゲートウェイ経由のコンテキストウィンドウ](#context-window-behind-a-gateway)を参照してください
* [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)のエイリアスなど、Claude Code が認識できないモデル ID を使用するセッションは、Claude Code がその ID に対して想定するコンテキストウィンドウで圧縮します。[ゲートウェイまたはカスタムモデル ID のウィンドウを修正する](#correct-the-window-for-a-gateway-or-custom-model-id)を参照してください
* [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md#manage-context)は、これらのしきい値よりも前に圧縮することがあります

会話をアイドル状態のまま放置した場合にも Claude Code が圧縮するタイミングについては、[`idleCompaction`](https://code.claude.com/docs/ja/settings-reference#idlecompaction) 設定を参照してください。

#### 1M モデルで 400K 付近で行われるコンテキスト圧縮

デフォルトでは、セッションは `auto` を使用します。これは、Anthropic がコストとパフォーマンスが最適になるようにモデルごとに調整した自動圧縮ウィンドウです。[ネイティブで 1M のコンテキストウィンドウを持つ現行モデル](#default-auto-compact-thresholds)では `auto` は 400K であるため、セッションは約 400K トークン付近、または[場合によってはそれより後](#sessions-that-run-past-400k-on-auto)に圧縮します。コンテキスト圧縮が早く実行されるほど以降のリクエストが小さくなるため、長いセッションで使用するトークンが少なくなります。

次のような通知は、セッションが 400K の `auto` で実行されていることを意味します。

```text theme={null}
This session is on auto, which now autocompacts near 400k tokens instead of 1m to lower the cost of long sessions. To opt out, run /autocompact 1m.
```

400K の `auto` では、コンテキスト圧縮は約 367K トークンで実行されます。

`auto` は推奨設定であるため、そのまま作業を続けることができます。1M 全体を使用するには、ウィンドウを自分で設定してください。

* **現在のモデルで 1M 全体を使用する**：セッションで `/autocompact 1M` を実行します。自分のマシンでは、このサイズはそのモデルバージョンの以降のセッション用に保存され、コンテキスト圧縮は約 967K トークンで実行されます。

* **組織で 1M を維持する**：[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で、1M の各モデルバージョンに対して [`modelSettings`](https://code.claude.com/docs/ja/settings-reference#modelsettings) エントリを追加します（例：`"claude-opus-5-5": { "autoCompactWindow": 1000000 }`）。管理設定のエントリは、開発者がそのモデル用に保存したサイズを置き換えます。開発者は引き続き `--autocompact` または `CLAUDE_CODE_AUTO_COMPACT_WINDOW` でこれを上書きできます。

  Desktop アプリを実行するコンピューターにまだ管理設定がない場合は、[Desktop 独自のポリシー](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)が引き続き適用されるように、[`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior) も `"merge"` に設定してください。Windows の Desktop ユーザーが WSL で作業している場合は、[WSL セッションも許可](https://code.claude.com/docs/ja/admin-setup.md#wsl-sessions-in-claude-code-desktop)してください。Desktop は管理対象デバイスで WSL セッションをオフにします。

* **クラウドセッションで 1M 全体を使用する**：[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md#manage-context)で `/autocompact 1M` を実行します。[このコマンドが以降のクラウドセッション用にもサイズを保存する場合](#save-a-window-for-cloud-sessions)を参照してください。1 つのリポジトリでの以降のセッションについては、同じ `modelSettings` エントリをそのリポジトリの `.claude/settings.json` にコミットします。または、クラウド環境の[変数](https://code.claude.com/docs/ja/cloud-environments.md#set-environment-variables)に `CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000` を追加します。これはすべてのモデルに適用されます。[プロジェクトのスレッド](https://code.claude.com/docs/ja/claude-projects.md#choose-models-and-let-claude-manage-context)は独自のウィンドウを維持します。

* **すべてのモデルまたはスクリプトでサイズを設定する**：[自動圧縮ウィンドウを設定する](#set-the-auto-compact-window)を参照してください。

アイドル状態のまま放置した会話は、設定したサイズを下回っていても圧縮されることがあります。これを防ぐには、[アイドル時のコンテキスト圧縮](https://code.claude.com/docs/ja/settings-reference.md#idlecompaction)をオフにしてください。

セッションの自動圧縮ウィンドウを確認するには、値を指定せずに `/autocompact` を実行します。再開した会話では、まず Claude からの返信を待ってください。Anthropic は今後のモデルについても `auto` の評価を続けており、異なるウィンドウを設定する可能性があるため、新しいモデルに切り替えた後は再度確認してください。

#### 1 回限りの 400K プロンプトに回答する

**Autocompact now defaults to 400k tokens** というタイトルのプロンプトが表示された場合は、ネイティブ 1M モデルのうちどれで [400K の `auto`](#compaction-near-400k-on-a-1m-model) を使用するかを選択します。

| 選択した項目 | 対象モデルへの影響 |
| :- | :- |
| **Apply (all models)** | `auto` に移行し、それらのモデル用に保存したサイズは失われます |
| 現在のモデルのみ **Apply** | そのモデルは `auto` に移行します。その他のモデルは保存済みのサイズを維持するか、`auto` だった場合は 1M が保存されます。 |
| **Keep** | 保存済みのサイズは維持され、`/model` ピッカー内で `auto` だったモデルには 1M が保存されます。後からリリースされたモデルバージョンに切り替えた場合、そのモデルには保存済みのサイズがありません。 |

プロンプトを閉じた場合は設定が変更されないため、`auto` のモデルは 400K 付近で圧縮します。後で回答を変更するには、使用中のモデルで `/autocompact 1M` または `/autocompact auto` を実行します。

claude.ai サブスクリプションでサインインしている場合、**Apply** または **Keep** の回答はクラウドセッションにも引き継がれることがあります。新しいクラウドセッションが回答に従わない場合は、[クラウドセッション用の自動圧縮ウィンドウを保存またはクリア](#save-a-window-for-cloud-sessions)してください。

#### デフォルトで 400K を超えて実行されるセッション

次のようなケースでは、ネイティブ 1M の現行モデルにおけるセッションの自動圧縮ウィンドウが 400K より大きくなるため、セッションは圧縮される前に 400K トークンを超えて実行されることがあります。

| ケース | セッションが使用する自動圧縮ウィンドウ |
| :- | :- |
| 各リクエストで、システムプロンプト、ツール、指示ファイルを合わせて約 180K トークンを超えて送信している | その会話に対して引き上げられます |
| `claude --resume` などで、すでに 400K トークンを超えている会話を再開してセッションを開始した | 会話が圧縮されるまで 1M |
| [Desktop のスケジュールタスク](https://code.claude.com/docs/ja/desktop-scheduled-tasks.md)、[クラウドのスケジュールタスク](https://code.claude.com/docs/ja/routines.md)、または[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)のセッションを実行している | 1M |
| v2.1.334 より前の Claude Code バージョンを実行している。ローカルの Desktop セッションの場合は、[Code タブの Claude Code バージョン](https://code.claude.com/docs/ja/desktop.md#claude-code-version-in-the-code-tab)を確認してください。これはターミナルのバージョンと異なる場合があります。 | 1M |

より早く圧縮するには、[より小さいウィンドウを設定](#set-the-auto-compact-window)するか、古いバージョンを実行している場合は Claude Code を更新してください。

`Raised this conversation's auto-compact window` という通知が表示された場合は、代わりにツールを減らすか、指示ファイルを短くしてください。ウィンドウを小さくすると、コンテキスト圧縮のたびにすぐにまた埋まってしまう可能性があるためです。ターミナルセッションでは、`/autocompact` を実行すると引き上げられたサイズを確認できます。

### ゲートウェイまたはカスタムモデル ID のウィンドウを修正する

次の警告のいずれかが表示された場合、Claude Code はセッションのモデル ID を認識しておらず、警告に示されたコンテキストウィンドウを想定しています。

```text theme={null}
⚠ Model "my-gateway-opus" isn't recognized · context assumed to be 1m tokens · ...
Claude Code doesn't recognize the model "my-gateway-opus", so it assumes a context window of 1m tokens. Update Claude Code, or see https://code.claude.com/docs/en/model-config#correct-the-window-for-a-gateway-or-custom-model-id to set the window.
```

Claude Code は想定したウィンドウに収まるように会話を[自動圧縮](#default-auto-compact-thresholds)するため、警告に示されたウィンドウがモデルの実際のコンテキストウィンドウであれば、修正の必要はありません。そうでない場合は、次のいずれかの方法で実際のウィンドウを Claude Code に指定してください。

* **Claude Code のバージョンより新しいモデル**：シェルで `claude update` を実行します。更新後に Claude Code がその ID を認識すれば、他に設定する必要はありません。
* **Claude Code が認識しているモデルに対する、ゲートウェイまたはプロバイダー側の名前**：Anthropic のモデル ID を自分の ID に対応付ける [`modelOverrides`](#override-model-ids-per-version) エントリを追加します（例：`"claude-opus-4-8": "my-gateway-opus"`）。代わりに、[`modelPicker`](https://code.claude.com/docs/ja/settings-reference#fields-for-modelpicker) の行に自分の ID を記載し、`behavesAs` にそのモデルを設定することもできます。いずれの場合も、Claude Code はその ID をそのモデルとして扱います。
* **1M のウィンドウを持つモデル**：モデルを設定する箇所で、ID の末尾に `[1m]` を付けます（例：シェルで `claude --model 'my-gateway-opus[1m]'`）。[1M コンテキストをオフにした](#turn-off-1m-context)場合は、接尾辞の有無にかかわらず同じウィンドウになります。
* **その他のウィンドウ**：Claude Code を起動する環境で、[`CLAUDE_CODE_MAX_CONTEXT_TOKENS`](https://code.claude.com/docs/ja/env-vars) にウィンドウサイズをトークン数で設定します（例：`CLAUDE_CODE_MAX_CONTEXT_TOKENS=400000`）。`claude-` で始まらず `[1m]` 接尾辞もない認識できない ID の場合、この変数は単独で有効になります。それ以外の ID の場合は、まず[この変数がどの ID に適用されるか](#which-ids-claude_code_max_context_tokens-applies-to)を確認してください。

Claude Code が ID を認識するか、指定したウィンドウを使用するようになると、その ID でセッションを開始しても警告は表示されなくなります。

#### `CLAUDE_CODE_MAX_CONTEXT_TOKENS` が適用される ID

[LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)やその他のカスタムデプロイでは、Claude Code がその ID を Claude モデルに解決するかどうかにかかわらず、モデル ID に対してモデルの実際のウィンドウとは異なるコンテキストウィンドウを想定することがあります。Claude Code が代わりに想定すべきウィンドウを [`CLAUDE_CODE_MAX_CONTEXT_TOKENS`](https://code.claude.com/docs/ja/env-vars) に設定してください。

この変数の動作は、認識できない ID、`[1m]` が付いた認識できない ID、Claude Code が認識する ID によって異なります。

* Claude Code が ID を認識できず、ID に `[1m]` が含まれていない場合、この変数は単独で適用され、宣言されたウィンドウでプロアクティブなコンテキスト圧縮が継続されます。`claude-sonnet-latest` のような ID の場合、これには Claude Code v2.1.324 以降が必要です。
* Claude Code が ID を認識できず、ID に（大文字小文字を問わず）`[1m]` が含まれている場合、Claude Code はその ID に 1M のウィンドウを想定します。この変数に 1M 未満の値を設定しても、単独では適用されません。プロアクティブなコンテキスト圧縮を維持しながらウィンドウを修正するには、[`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/ja/env-vars) も設定してください。この変数を設定すると、Claude Code はその ID を `[1m]` のない同じ ID と同様にサイズ設定するため、`CLAUDE_CODE_MAX_CONTEXT_TOKENS` が適用されます。

  宣言されたウィンドウが 200K を超える場合、この構成では [200K の上限が適用されない](https://code.claude.com/docs/ja/errors.md#the-200k-limit-isnt-enforced)という警告が表示されるのは想定どおりの動作です。
* ID が Claude Code の認識するモデルに解決される場合、この変数は [`DISABLE_COMPACT`](https://code.claude.com/docs/ja/env-vars) も設定したときにのみ有効になります。`DISABLE_COMPACT` はすべてのコンテキスト圧縮を無効にします。

  たとえば、`anthropic/claude-opus-4-8`、`us.anthropic.claude-…-v1:0`、日付付きの `claude-sonnet-4-5@20250929` など、Claude Code が認識している Claude モデル名を含む ID は、そのモデルに解決されます。これには `[1m]` も含む ID も含まれます。`CLAUDE_CODE_DISABLE_1M_CONTEXT` が設定されている場合でも、Claude Code は `claude-opus-4-8[1m]` を Opus 4.8 に解決します。

Claude Code が認識できないモデル ID の場合、[`CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1`](https://code.claude.com/docs/ja/env-vars) を設定すると、API が [Claude Code の認識する長すぎるエラー](https://code.claude.com/docs/ja/errors.md#prompt-is-too-long)で会話を拒否した後にのみ、Claude Code が圧縮するようになります。ゲートウェイがエラーを Claude Code の認識できない文言に[書き換える](https://code.claude.com/docs/ja/llm-gateway-connect.md#troubleshoot-gateway-errors)場合、Claude Code はこの復旧処理を実行しません。

## 現在のモデルの確認

現在使用しているモデルは、2 つの場所で確認できます。

* [ステータスライン](https://code.claude.com/docs/ja/statusline.md)内（設定されている場合）
* `/status` 内。アカウント情報も表示されます。

## カスタムモデルオプションを追加する

`ANTHROPIC_CUSTOM_MODEL_OPTION` を使用すると、組み込みのエイリアスを置き換えることなく、`/model` ピッカーにカスタムエントリを 1 つ追加できます。これは、Claude Code がデフォルトで一覧表示しないモデル ID をテストする場合に便利です。LLM ゲートウェイのデプロイでは、`CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` が設定されていると、Claude Code はゲートウェイの `/v1/models` エンドポイントからピッカーに項目を取り込めます。そのため、この環境変数が必要になるのは、検出が無効になっている場合、または検出で目的のモデルが返されない場合のみです。[ゲートウェイのモデル検出](https://code.claude.com/docs/ja/llm-gateway-protocol.md#model-discovery)を参照してください。

代わりに複数のモデルを、独自の順序で、選択したラベルを付けて一覧表示するには、[`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker) を設定します。その項目では、このラインナップが組み込みのラインナップを置き換える際に、ピッカーがどの行を保持するかを説明しています。

この例では、3 つの環境変数すべてを設定して、ゲートウェイ経由でルーティングされる Opus のデプロイを選択可能にします。Claude Code は起動時に環境変数を読み込むため、`claude` を起動する前に export を実行するか、既存のセッションを再起動して変数を反映させてください。

```bash theme={null}
export ANTHROPIC_CUSTOM_MODEL_OPTION="my-gateway/claude-opus-5-5"
export ANTHROPIC_CUSTOM_MODEL_OPTION_NAME="Opus via Gateway"
export ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION="Custom deployment routed through the internal LLM gateway"
```

`ANTHROPIC_CUSTOM_MODEL_OPTION_NAME` と `ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION` は省略可能です。

* 名前を省略した場合、Claude Code が [ID を認識する](#customize-pinned-model-display-and-capabilities)ときはエントリにモデルの名前が表示され、それ以外の場合はモデル ID が表示されます。
* 説明を省略した場合、Claude Code は `Custom model (<model-id>)` を使用します。

Claude Code はカスタムエントリを組み込みエントリの後に表示し、追加した [`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker) の行はその後に表示されます。

[`availableModels`](#restrict-model-selection) が設定されている場合は、カスタムモデル ID も許可リストに含めてください。含めない場合、Claude Code はカスタムエントリをピッカーから除外し、`--model` でそれを選択しても、除外された他のモデルと同様に拒否します。

`my-gateway/claude-opus-5-5` のようにファミリー名を含むカスタム ID は、そのファミリーの特定のエントリとして扱われ、そのファミリーのワイルドカードが無効になります。そのため、選択可能なままにしたいバージョンも併せて一覧に含めてください。[マージの動作](#merge-behavior)を参照してください。

## 環境変数

エイリアスがマッピングされるモデル名を制御するには、次の環境変数を使用します。各値は完全なモデル名、または API プロバイダーにおける同等の識別子である必要があります。セッション開始時のモデルを選択するには、この表には記載されていない [`ANTHROPIC_DEFAULT_MODEL`](#set-a-default-model-for-new-sessions) を設定します。

| 環境変数 | 説明 |
| - | - |
| `ANTHROPIC_DEFAULT_FABLE_MODEL` | `fable` に使用するモデル。また、サードパーティプロバイダーでの[自動モデルフォールバック](#automatic-model-fallback)において Claude Code が Fable モデルとして認識するモデル ID |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | `opus` に使用するモデル、または Plan Mode がアクティブな場合の `opusplan` に使用するモデル。 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | `sonnet` に使用するモデル、または Plan Mode がアクティブでない場合の `opusplan` に使用するモデル。 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `haiku` またはバックグラウンド機能に使用するモデル |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 他の方法でモデルが割り当てられていない[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-a-model)、[エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md#specify-teammates-and-models)のチームメイト、[ワークフロー](https://code.claude.com/docs/ja/workflows.md)エージェントのデフォルトモデル。`haiku` などのエイリアスまたは完全なモデル名を指定できます。呼び出しごとのモデル指定や、定義の `model` フィールド（`inherit` を含む）が優先されます。これを変更するには、[`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`](https://code.claude.com/docs/ja/sub-agents#run-every-subagent-on-one-model) を設定します |

サードパーティプロバイダーにおいて、固定したモデルの行が `/model` ピッカーにどのように表示されるかについては、[固定モデルの表示と機能のカスタマイズ](#customize-pinned-model-display-and-capabilities)を参照してください。

注: `ANTHROPIC_SMALL_FAST_MODEL` は非推奨となり、
`ANTHROPIC_DEFAULT_HAIKU_MODEL` に置き換えられました。

## サードパーティデプロイ向けにモデルを固定する

[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md)、[Google Cloud の Agent Platform](https://code.claude.com/docs/ja/google-vertex-ai.md)、[Microsoft Foundry](https://code.claude.com/docs/ja/microsoft-foundry.md)、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、または [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md) で Claude Code を導入する前に、モデルのバージョンを固定してください。固定すると、ユーザーが新しいモデルに移行するタイミングを制御できます。

固定しない場合、Claude Code は `fable`、`opus`、`sonnet`、`haiku` などのモデルエイリアスを使用し、これらは各プロバイダーの組み込みのデフォルトモデル ID に解決されます。このデフォルトは最新の Anthropic リリースより遅れている場合があり、参照先のモデルがユーザーのアカウントでまだ有効になっていないこともあります。デフォルトが利用できない場合:

* **Amazon Bedrock と Google Cloud's Agent Platform**: [起動時チェック](https://code.claude.com/docs/ja/amazon-bedrock.md#startup-model-checks)の後、ユーザーには通知が表示され、セッションはデフォルトモデルの以前のバージョンにフォールバックします。デフォルトが Opus モデルで利用可能な Opus バージョンがない場合、セッションはデフォルトの Sonnet モデルにフォールバックします。
* **Microsoft Foundry**: Claude Code が古いモデルに切り替えるか、リクエストが失敗します。

Amazon Bedrock と Google Cloud's Agent Platform では、ユーザーが `--model`、`ANTHROPIC_MODEL`、または `model` 設定などで特定の Sonnet または Opus バージョンでセッションを開始すると、そのバージョンが対応するエイリアスのセッションのデフォルトとして固定されます。起動時チェックは置き換えられた組み込みのデフォルトをスキップし、フォールバック通知は表示されません。v2.1.211 より前は、セッションモデルが明示的に設定されていてもチェックが実行され、通知が表示されることがありました。

> [!WARNING]
>
> [Google Cloud の Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/sonnet-4-5)、[Microsoft Foundry、Claude Platform on AWS、または Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/en/about-claude/model-deprecations) を使用している場合は、Sonnet 4.5 から移行してください。これらのプラットフォームではこのモデルは提供終了となっているため、設定を更新してください。
>
> * **すべての Claude Code バージョン**: `ANTHROPIC_DEFAULT_SONNET_MODEL` や `ANTHROPIC_MODEL` 環境変数、`--model` フラグ、`availableModels` 許可リストなど、設定で Sonnet 4.5 を指定している箇所をすべて置き換えてください。
> * **Claude Code v2.1.332 より前の Agent Platform または Microsoft Foundry**：`sonnet` エイリアスは Sonnet 4.5 に解決され、Microsoft Foundry のデフォルトモデルも同様です。`ANTHROPIC_DEFAULT_SONNET_MODEL` 環境変数を `claude-sonnet-5` などの新しいモデルに設定するか、Microsoft Foundry では新しいモデルのデプロイ名に設定してください。`ANTHROPIC_DEFAULT_OPUS_MODEL` 環境変数も設定してください。設定しないと、Agent Platform のデフォルトモデルが設定した Sonnet モデルになる場合があります。
>   * 強制される `availableModels` リストに Opus が含まれておらず、`sonnet` が含まれている場合は、そのエイリアスの代わりに新しいモデルの ID を記載してください。
>
> これらのプラットフォームでは、バックグラウンドタスクを含め、Sonnet 4.5 へのリクエストは失敗します。

プロバイダーに応じたバージョン固有のモデル ID を指定して、次の環境変数を使用します。

| プロバイダー | 例 |
| :- | :- |
| Amazon Bedrock | `export ANTHROPIC_DEFAULT_OPUS_MODEL='us.anthropic.claude-opus-4-8'` |
| Google Cloud's Agent Platform | `export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-8'` |
| Microsoft Foundry | `export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-8'` |

`ANTHROPIC_DEFAULT_FABLE_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL`、`ANTHROPIC_DEFAULT_HAIKU_MODEL` にも同じパターンを適用します。すべてのプロバイダーにおける現行およびレガシーのモデル ID については、[モデルの概要](https://platform.claude.com/docs/en/about-claude/models/overview)を参照してください。ユーザーを新しいモデルバージョンにアップグレードするには、これらの環境変数を更新して再デプロイします。

### 固定したモデル ID のコンテキストウィンドウ

固定したモデル ID の[コンテキストウィンドウ](#extended-context)は、Claude Code がその ID をどのモデルに照合するかによって決まります。たとえば、`us.anthropic.claude-opus-4-8` のように ID にモデルの Anthropic API ID が含まれている場合や、[`modelOverrides`](#override-model-ids-per-version) のエントリがモデルをその ID にマッピングしている場合に、ID が照合されます。

ID の種類ごとのデフォルトのウィンドウは次のとおりです。

* **Opus 4.8 や Sonnet 5 など、ネイティブで 1M のウィンドウを持つモデルに照合された ID**：1M
* **その他のモデルに照合された ID**：200K。Opus 4.6 または Sonnet 4.6 の場合は、ID に `[1m]` を付加すると 1M になります。
* **Claude Code がモデルに照合できない ID**：1M。ID の背後にあるモデルが受け付けるウィンドウがこれより小さい場合は、[実際のウィンドウを設定](#correct-the-window-for-a-gateway-or-custom-model-id)してください。v2.1.323 より前の Claude Code はデフォルトで 200K と想定していたため、これらのバージョンでは、モデルが 1M を受け付ける場合は ID に `[1m]` を付加してください。

次の例では、Opus 4.6 を 1M のコンテキストウィンドウで固定します。

```bash theme={null}
export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-6[1m]'
```

`[1m]` サフィックスには次のルールが適用されます。

* Claude Code はモデル ID をプロバイダーに送信する前にサフィックスを取り除きます。
* `[1m]` は、基盤となるモデルが [1M コンテキストをサポートしている](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model)場合にのみ付加してください。
* Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry で 1M のウィンドウを使用するには、Opus 4.6 または Sonnet 4.6 を指定する各変数にサフィックスを追加してください。

`ANTHROPIC_DEFAULT_OPUS_MODEL` にサフィックスを追加せずに 1M のウィンドウを使用するには、ユーザーが `/model opus[1m]` を実行します。これにより、Claude Code はこの変数で指定されたモデルにサフィックスを適用します。`/model sonnet[1m]` も同じように動作します。

### プロバイダーのモデル ID を `availableModels` 許可リストに追加する

[`availableModels`](#restrict-model-selection) のフィルタリングは、`opus` などのモデルエイリアス、`claude-opus-4-8` などのバージョンプレフィックス、またはプロバイダー形式の完全なモデル ID で照合します。`us.anthropic.` などのプロバイダー固有のプレフィックスは取り除かれないため、特定のモデルを許可するには、[`modelOverrides`](#override-model-ids-per-version) でマッピングするか、プロバイダー形式の完全な ID を記載してください。

* **Google Cloud's Agent Platform**: Claude Code が要求する ID に `claude-sonnet-4-5@20250929` のような `@` 付きの日付が含まれる場合は、許可リストのエントリにその日付を含めてください。`claude-sonnet-4-5` だけでは、[`availableModelsMatch`](https://code.claude.com/docs/ja/settings-reference#availablemodelsmatch) がどちらの設定であってもその ID に一致しません。
* **固定したモデル**: そのモデルの `ANTHROPIC_DEFAULT_*_MODEL` 変数に設定した値を記載します

照合の前に、許可リストのエントリとリクエストされたモデルの両方から `[1m]` サフィックスが取り除かれます。

#### 固定したモデルの古いバージョンを非表示にする

Amazon Bedrock と Google Cloud の Agent Platform では、`/model` ピッカーに、`ANTHROPIC_DEFAULT_*_MODEL` 変数で固定したバージョンより古いバージョンが表示されることがあります。たとえば、Amazon Bedrock で `us.anthropic.claude-opus-4-8` を固定した場合、Claude Code v2.1.345 以降のユーザーは **Opus 4.7** や **Opus 4.6 (1M context)** も選択できます。これらの古いバージョンには、プロバイダーで有効にしていないものが含まれる場合があります。

デフォルトでは、セッションがそのバージョンを使用している場合またはそのバージョンで開始された場合を除き、ピッカーは固定したモデルの新しい各バージョンの行を非表示にします。古いバージョンも非表示にするには、[`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker) キーを[管理設定](https://code.claude.com/docs/ja/managed-settings.md)に追加し、その `replaceBuiltInOptions` フィールドを `true` に設定します。そのうえで、表示する行を `options` フィールドに記載します。

* **固定したモデル**：`opus` などの[エイリアス](#model-aliases)を使用します
* **その他のモデル**：プロバイダーのモデル ID を使用します
* **フォールバック**：[自動モデルフォールバック](#automatic-model-fallback)を引き続き動作させるには、フォールバック先のバージョンのプロバイダー ID を追加します。たとえば、Opus を固定していない場合はバージョン 4.8、5、5.5 を、Sonnet を固定していない場合はバージョン 5 と 5.5 を追加します。

次の例では、Fable、Opus、Sonnet、Haiku を固定しているデプロイで古いバージョンを非表示にします。

```json theme={null}
{
  "modelPicker": {
    "replaceBuiltInOptions": true,
    "options": [
      { "model": "fable" },
      { "model": "opus" },
      { "model": "sonnet" },
      { "model": "haiku" }
    ]
  }
}
```

変更を確認するには、新しいセッションで `/model` を実行します。ピッカーには、**Default** 行、**opus** などリストに記載した行、およびセッションが使用しているその他のモデルが表示されます。

ユーザーは、`--model` フラグなどを使って、非表示のモデルを ID で引き続き選択できます。ブロックするには、[モデル選択を制限する](#restrict-model-selection)を参照してください。

### 固定モデルの表示と機能のカスタマイズ

サードパーティプロバイダーでモデルを固定すると、`/model` ピッカーのその行には、Claude Code が固定した ID を認識する場合はデフォルトでモデル名が表示され、認識しない場合は生の ID が表示されます。

* **認識される場合**: Claude Code が把握しているモデルの正確な ID。Anthropic API の ID や、プロバイダーまたはゲートウェイでのその形式などで、`[1m]` サフィックスの有無は問いません。`us.anthropic.claude-sonnet-4-5-20250929-v1:0` を固定すると、行には `Sonnet 4.5` と表示されます。
* **認識されない場合**: アプリケーション推論プロファイル ARN や Claude Code が把握していないモデルバージョンなど、その他の ID。ただし、[`modelOverrides`](#override-model-ids-per-version) のエントリがモデルをその ID にマッピングしている場合を除きます。Microsoft Foundry ではデプロイ名がユーザー定義であるため、マッピングの有無にかかわらず Claude Code は固定した ID を認識せず、行にはデフォルトでデプロイ名が表示されます。

行にモデル名が表示される場合、そのデフォルトの説明には固定した ID が含まれます。

固定した各モデルについて、表示名と説明を自分で設定し、付随する環境変数で機能を宣言できます。これらの変数は、Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry などのサードパーティプロバイダーで有効になります。`_NAME` と `_DESCRIPTION` 変数は、`ANTHROPIC_BASE_URL` が [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を指している場合にも有効になります。

| 環境変数 | 説明 |
| - | - |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_NAME` | `/model` ピッカーにおける固定した Opus モデルの表示名。設定されていない場合、Claude Code が固定した ID を認識すればモデル名が、認識しなければ固定した ID が行に表示されます |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_DESCRIPTION` | `/model` ピッカーにおける固定した Opus モデルの表示説明。設定されていない場合、`Custom Opus model` で始まるデフォルトの説明が行に表示されます |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES` | 固定した Opus モデルがサポートする機能のカンマ区切りリスト |

同じ `_NAME`、`_DESCRIPTION`、`_SUPPORTED_CAPABILITIES` サフィックスは、`ANTHROPIC_DEFAULT_SONNET_MODEL`、`ANTHROPIC_DEFAULT_HAIKU_MODEL`、`ANTHROPIC_DEFAULT_FABLE_MODEL`、`ANTHROPIC_CUSTOM_MODEL_OPTION` でも使用できます。

Claude Code は、モデル ID を既知のパターンと照合することで、[effort レベル](#adjust-effort-level)や[拡張思考](#extended-thinking)などの機能を有効にします。Amazon Bedrock の ARN やカスタムデプロイ名などのプロバイダー固有の ID はこれらのパターンに一致しないことが多く、サポートされている機能が無効のままになります。`_SUPPORTED_CAPABILITIES` を設定して、モデルが実際にサポートしている機能を Claude Code に伝えてください。

| 機能の値 | 有効になるもの |
| - | - |
| `effort` | [effort レベル](#adjust-effort-level)と `/effort` コマンド |
| `xhigh_effort` | `xhigh` effort レベル |
| `max_effort` | `max` effort レベル |
| `thinking` | [拡張思考](#extended-thinking) |
| `adaptive_thinking` | タスクの複雑さに応じて思考を動的に割り当てる適応型推論 |
| `interleaved_thinking` | ツール呼び出し間の思考 |

`_SUPPORTED_CAPABILITIES` が設定されている場合、Claude Code は対応する固定モデルについて、記載された機能を有効にし、記載されていない機能を無効にします。変数が設定されていない場合、Claude Code はモデル ID に基づく組み込みの検出にフォールバックします。

次の例では、Opus を Amazon Bedrock のカスタムモデル ARN に固定し、わかりやすい名前を設定して、その機能を宣言しています。

```bash theme={null}
export ANTHROPIC_DEFAULT_OPUS_MODEL='arn:aws:bedrock:us-east-1:123456789012:custom-model/abc'
export ANTHROPIC_DEFAULT_OPUS_MODEL_NAME='Opus via Bedrock'
export ANTHROPIC_DEFAULT_OPUS_MODEL_DESCRIPTION='Opus 4.7 routed through a Bedrock custom endpoint'
export ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES='effort,xhigh_effort,max_effort,thinking,adaptive_thinking,interleaved_thinking'
```

### バージョンごとのモデル ID の上書き

Claude Code を組み込み、[`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](https://code.claude.com/docs/ja/env-vars) を設定しているプラットフォームでは、ホストのモデル設定が管理設定のモデル設定より優先されます。一方、管理設定の `availableModels` 許可リストは、ホストが独自のものを提供しない限り引き続き有効です。ホストがどのキーと変数を上書きするかについては、[管理設定の優先順位の例外](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を参照してください。

上記のファミリーレベルの環境変数は、ファミリーエイリアスごとに 1 つのモデル ID を設定します。同じファミリー内の複数のバージョンをそれぞれ異なるプロバイダー ID にマッピングする必要がある場合は、代わりに `modelOverrides` 設定を使用します。

`modelOverrides` は、個々の Anthropic モデル ID を、Claude Code がプロバイダーの API に送信するプロバイダー固有の文字列にマッピングします。ユーザーが `/model` ピッカーでマッピングされたモデルを選択すると、Claude Code は組み込みのデフォルトの代わりに、設定された値を使用します。

これにより、エンタープライズの管理者は、ガバナンス、コスト配分、またはリージョンルーティングのために、各モデルバージョンを特定の Amazon Bedrock 推論プロファイル ARN、Google Cloud's Agent Platform のバージョン名、または Microsoft Foundry のデプロイ名にルーティングできます。

[設定ファイル](https://code.claude.com/docs/ja/settings.md#where-settings-live)で `modelOverrides` を設定します。

```json theme={null}
{
  "modelOverrides": {
    "claude-opus-4-7": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-prod",
    "claude-opus-4-6": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/opus-46-prod",
    "claude-sonnet-4-6": "arn:aws:bedrock:us-east-2:123456789012:application-inference-profile/sonnet-prod"
  }
}
```

キーは、[モデルの概要](https://platform.claude.com/docs/en/about-claude/models/overview)に記載されている Anthropic モデル ID である必要があります。日付付きのモデル ID の場合は、そこに記載されているとおりに日付サフィックスを含めてください。不明なキーは無視されます。

ゲートウェイエイリアスなどの ID に対する `[claude-code:unrecognized_model]` [診断行](https://code.claude.com/docs/ja/errors.md#unrecognized-model-id-on-a-request)を止めるには、その ID を値とするエントリを追加します。

上書きは、`/model` ピッカーの各エントリの背後にある組み込みのモデル ID を置き換えます。Amazon Bedrock では、`modelOverrides` のエントリは、Claude Code が起動時に自動的に検出する推論プロファイルよりも優先されます。Amazon Bedrock の推論プロファイル ARN や Microsoft Foundry のデプロイ名など、すでにプロバイダーネイティブな値は、Claude Code がそのままプロバイダーに渡します。

#### `modelOverrides` を `--model` および `availableModels` と併用する

上書きは、`--model`、`ANTHROPIC_MODEL` 環境変数、または `ANTHROPIC_DEFAULT_*_MODEL` 環境変数で Anthropic モデル ID を直接渡した場合にも適用されます。v2.1.200 より前では、`--model` と環境変数の値は上書きマップを経由せず、そのままプロバイダーに送られていました。

Amazon Bedrock、Google Cloud の Agent Platform、[Mantle](https://code.claude.com/docs/ja/amazon-bedrock.md#use-the-mantle-endpoint) では、`modelOverrides` のエントリがない Anthropic モデル ID は、プロバイダーがそのモデルバージョンをサポートしている場合、プロバイダー固有の ID に解決されます。Mantle がサポートするのは一部のバージョンのみです。その範囲外の Anthropic モデル ID については、`modelOverrides` のエントリが対象としている場合を除き、Claude Code はマッピングせずに生の ID を Mantle に送信します。

`modelOverrides` は `availableModels` と連携して動作します。許可リストは上書き値ではなく Anthropic モデル ID に対して評価されるため、Opus バージョンが ARN にマッピングされている場合でも、`availableModels` の `"opus"` のようなエントリは引き続き一致します。管理設定で `enforceAvailableModels` が設定されている場合、強制される Default は[管理設定](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)の `modelOverrides` のみを通じて解決されます。推論プロファイル ARN に固定したバージョンなど、管理者のマッピングは強制される Default に反映されます。ユーザー設定やプロジェクト設定の上書きはこれに影響しません。

[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `availableModels` が設定されている場合、`--model` または上記の環境変数を通じて直接渡された Anthropic モデル ID には、管理設定の `modelOverrides` のみが適用されます。Claude Code はそれらの ID に対するユーザー設定やプロジェクト設定の上書きを無視し、管理リストで除外された ID は、どの設定ソースの `modelOverrides` を通じても解決しません。この管理ソースの制限には Claude Code v2.1.200 以降が必要です。ブロックされた ID の扱いについては、[モデル選択の制限](#restrict-model-selection)を参照してください。

## バージョン履歴

この表は、各モデルエイリアスの解決先モデルが変更された Claude Code のバージョンを、新しい順に示しています。

| バージョン | 変更内容 |
| :- | :- |
| v2.1.354 | `opus` が Opus 5.6 に、`sonnet` が Sonnet 5.6 に解決されるようになりました。Claude apps ゲートウェイセッションでは、ゲートウェイがこれらのモデルを[提供する](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#offer-a-later-opus-or-sonnet)まで、エイリアスはこれらのモデルに解決されません。それ以前のバージョンでは、Amazon Bedrock Invoke API では Sonnet 4.5、Claude Platform on AWS では 4.6、Claude Models on Google Cloud（Anthropic managed）では 5.5 が使用されます |
| v2.1.354 | Amazon Bedrock Invoke API では、[EU およびアジア太平洋リージョン](https://code.claude.com/docs/ja/amazon-bedrock.md#when-a-default-model-would-run-outside-your-region)で Opus 5.5 と Sonnet 4.5 を引き続き使用できます |
| v2.1.354 | Microsoft Foundry など、`default` が Sonnet 5.5 に解決されていた環境では、Sonnet 5.6 に解決されるようになりました。Enterprise プラン以外では、`opus` が Opus 5.6 に解決されるプロバイダーにおいて、Opus のデフォルトが Opus 5.6 に解決されます |
| v2.1.352 | Claude apps ゲートウェイセッションでは、`opus` と `sonnet` は[ゲートウェイが設定する](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#which-opus-and-sonnet-versions-developers-get)バージョンに解決されます |
| v2.1.332 | `sonnet` が Google Cloud の Agent Platform と Microsoft Foundry では Sonnet 5.5 に、Mantle 単体では Sonnet 5 に解決されるようになりました。Foundry では `opus` と `default` がそれぞれ Opus 5.5 と Sonnet 5.5 に解決されます |
| v2.1.321 | Claude apps ゲートウェイのセッションを除き、`fable` が Fable 5.2 に解決されるようになりました |
| v2.1.321 | `best` が `opus` と同じモデルに解決されるようになりました。それ以前のバージョンでは、Fable が利用可能な環境で `fable` の解決先モデルが使用されます |
| v2.1.293 | Anthropic API で `haiku` が Haiku 5.5 に解決されるようになりました |
| v2.1.284 | Anthropic API で `sonnet` が Sonnet 5.5 に解決されるようになりました |
| v2.1.280 | Anthropic API、Claude Platform on AWS、Amazon Bedrock、Google Cloud の Agent Platform で `opus` が Opus 5.5 に解決されるようになりました |
| v2.1.280 | サブスクリプションプランと Anthropic API で `default` が Opus 5.5 に解決されるようになりました。それ以前のバージョンでは、Pro と Team Standard で Sonnet が使用されます |
| v2.1.257 | Claude apps ゲートウェイのセッションを除き、`fable` が Fable 5.1 に解決されるようになりました |
| v2.1.219 | Anthropic API、Claude Platform on AWS、Amazon Bedrock、Agent Platform で `opus` が Opus 5 に解決されるようになりました |
| v2.1.207 | Claude Platform on AWS、Amazon Bedrock、Agent Platform で `opus` が Opus 4.8 に解決されるようになりました |
| v2.1.197 | Anthropic API で `sonnet` が Sonnet 5 に解決されるようになりました |
| v2.1.154 | Anthropic API で `opus` が Opus 4.8 に解決されるようになりました |
| それ以前 | `opus` は Claude Platform on AWS では Opus 4.7 に、Amazon Bedrock と Agent Platform では Opus 4.6 に解決されます。`fable` はすべてのプロバイダーで Fable 5 に、`haiku` はすべてのプロバイダーで Haiku 4.5 に解決されます |
