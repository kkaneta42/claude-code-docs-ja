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

# advisor ツールで難しい判断をエスカレートする

> メインモデルをより強力な advisor モデルと組み合わせて、タスク中の重要な瞬間に Claude が相談できるようにします。

> [!NOTE]
>
> advisor ツールは非推奨であり、Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、または [Claude Models on Google Cloud (Anthropic managed)](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md) が必要です。Claude Platform on AWS または Claude Models on Google Cloud (Anthropic managed) では、Claude Code v2.1.300 以降が必要です。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry では利用できません。動作、価格設定、および利用可能性は変更される可能性があります。

advisor ツールを使用すると、Claude はタスク中の重要な瞬間（アプローチを決定する前、繰り返し発生するエラーで行き詰まった場合、またはタスク完了を宣言する前など）に、通常はより強力な 2 番目のモデルに相談できます。advisor は、すべてのツール呼び出しと結果を含む完全な会話を受け取り、Claude が続行する前に適用するガイダンスを返します。

> [!WARNING]
>
> Claude Code の advisor は非推奨であり、以下の日付でオフになります。
>
> * **Claude サブスクリプションおよび Anthropic Console アカウント**: 2027 年 1 月 5 日 UTC。AWS Marketplace 経由で請求される Enterprise 組織の場合は 2027 年 1 月 20 日 UTC
> * **Claude Platform on AWS および Claude Models on Google Cloud (Anthropic managed)**: Claude Code v2.1.353 以降では 2027 年 1 月 20 日 UTC。それより前のバージョンで advisor の使用を停止するには、[自分でオフにしてください](#turn-the-advisor-off)。
>
> Claude Code は advisor なしで動作するように最適化されているため、代わりに [`/model`](https://code.claude.com/docs/ja/model-config#setting-your-model) で単一の強力なモデルを選択することをお勧めします。オフになった後も advisor を使い続けるには、[`CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR`](https://code.claude.com/docs/ja/env-vars#variables) 環境変数を `1` に設定してから、Claude Code を再起動してください。この変数には Claude Code v2.1.353 以降が必要です。

advisor は Anthropic インフラストラクチャ上でサーバー側で実行され、[サーバーツール](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)として、サブスクリプションと API 課金の両方のアカウントで利用できます。どのモデルが advisor として機能するかを選択し、Claude がそれをいつ呼び出すかを決定します。

このページでは、advisor を有効にする方法、受け入れられるモデルペアリング、相談中に Claude が表示する内容、および advisor 使用量がどのように課金されるかについて説明します。

## advisor を使用する場合

advisor は、ほとんどのターンが定型的であるが、プラン品質が結果を決定する長い複数ステップのタスクに適しています。例としては、大規模なリファクタリング、エラーが繰り返し発生するデバッグセッション、および Claude が完了を宣言する前に独立して確認したいタスクが挙げられます。

計画する必要がほとんどない短いタスク、またはすべてのターンで最強のモデルが必要な作業では、価値が低くなります。その場合は、[メインモデルを切り替える](https://code.claude.com/docs/ja/model-config.md#setting-your-model)か、[advisor が opusplan およびサブエージェントとどのように比較されるか](#compare-with-related-features)を参照して、2 番目の意見を得る他の方法を確認してください。

## advisor を有効にする

advisor モデルは 3 つの方法で設定できます。

* **`/advisor` コマンド**：セッション中に advisor を設定または変更し、デフォルトとして保存します
* **`advisorModel` 設定**：[設定ファイル](https://code.claude.com/docs/ja/settings.md)で永続的なデフォルトを構成します
* **`--advisor` フラグ**：起動時に単一セッションの advisor を設定します

advisor を使用するには、[それをサポートしている](#choose-an-advisor-model)メインモデルが必要です。advisor の使用を停止するには、[advisor をオフにする](#turn-the-advisor-off)を参照してください。

一部のプランでは、Fable を advisor として使用する場合、[Fable の使用を使用クレジットに請求することへの同意](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits)も必要です。その同意を与える前に何が起こるかについては、[Fable advisor と使用クレジット](#fable-advisor-and-usage-credits)を参照してください。

### `/advisor` コマンドを使用する

引数なしで `/advisor` を実行して、利用可能な advisor モデルをリストするピッカーを開くか、モデルを直接渡します。

```
/advisor opus
```

コマンドは `Advisor set to` で確認し、その後に advisor モデル名が続きます。選択はユーザー設定の `advisorModel` に保存され、セッション全体で保持されます。ただし、[`advisorModel` エントリ](https://code.claude.com/docs/ja/settings-reference#advisormodel)が現在のセッションにのみ適用されるとリストしている場合は除きます。

このコマンドは、ターミナルピッカーがない場所でも機能します。[非対話モード](https://code.claude.com/docs/ja/headless.md)で `-p` を使用する場合、Agent SDK 内、デスクトップアプリ内、および [Remote Control](https://code.claude.com/docs/ja/remote-control.md) 経由です。これには Claude Code v2.1.260 以降が必要です。これらのサーフェスでは、

* 引数なしで `/advisor` を実行して、現在の advisor モデルとそれが受け入れるエイリアスを出力します。
* `/advisor opus` などのモデルを使用して `/advisor` を実行して、それを設定します。
* `/advisor off` を実行してそれをオフにします。

Claude Code は、設定内の [`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) 許可リストが除外した保存済み advisor を呼び出しません。advisor を使用するには、`/advisor` で許可されたモデルを選択してください。

Claude Code は、現在のメインモデルがサポートしていない advisor を引き続き保存します。その advisor は、[`/model`](https://code.claude.com/docs/ja/model-config#setting-your-model) で[互換性のあるメインモデル](#choose-an-advisor-model)に切り替えた後にアクティブになります。API がすでに現在の会話で保存済み advisor を拒否した場合、モデルを切り替えた後でも、`/clear` または `/compact` まで、それはオフのままです。

### 設定で `advisorModel` を設定する

セッションを開かずにデフォルトとして advisor を構成するには、設定ファイルで設定します。

```json theme={null}
{
  "advisorModel": "opus"
}
```

### `--advisor` フラグを使用する

保存された設定を変更せずに単一セッションの advisor を設定するには、フラグを使用して起動します。

```bash theme={null}
claude --advisor opus
```

Claude Code はそのセッションの `advisorModel` 設定の代わりにフラグを使用します。`claude --help` に `--advisor` をリストしません。Claude Code は以下の場合、起動時にエラーで終了します。

* セッションのメインモデルが advisor をサポートしていない
* Haiku 4.5 などのリクエストされたモデルが advisor として機能できない
* [`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) 許可リストがリクエストされたモデルを除外している
* Fable をリクエストし、アカウントがまだ[使用クレジット同意](#fable-advisor-and-usage-credits)を必要としている

`--advisor` で[バックグラウンドセッション](https://code.claude.com/docs/ja/agent-view.md)を開始し、これらのいずれかが当てはまる場合、Claude Code は終了する代わりに advisor なしでセッションを開始します。

渡したモデルが advisor として機能できるものの、メインモデルより[下位にランク付けされている](#choose-an-advisor-model)場合、バックグラウンドセッションかどうかにかかわらずセッションは開始されます。その場合、メインモデルは advisor なしで実行されます。

## アドバイザーモデルを選択する

Claude Code はアドバイザーの役割における能力に基づいてモデルをランク付けしており、アドバイザーはセッションのメインモデルと同等以上のランクである必要があります。行は最も低いランクのメインモデルから最も高いランクのメインモデルの順に並んでいます。

| メインモデル | 受け入れられるアドバイザー |
| - | - |
| Haiku 4.5 | Fable、Opus、Sonnet、Haiku 5.5 |
| Sonnet 4.6 | Fable、Opus、Sonnet、Haiku 5.5 |
| Opus 4.6 | Fable、Opus、Sonnet 5 以降、Haiku 5.5 |
| Sonnet 5 または Haiku 5.5 | Fable、Opus 4.7 以降、Sonnet 5 以降、Haiku 5.5 |
| Opus 4.7 または Opus 4.8 | Fable、Opus 4.7 以降、Sonnet 5.5 以降 |
| Sonnet 5.5 | Fable、Opus 5 以降、Sonnet 5.5 以降 |
| Sonnet 5.6 | Fable、Opus 5 以降、Sonnet 5.6 |
| Opus 5 以降 | Fable、Opus 5 以降 |
| Fable 5 | Fable 5.2、Fable 5.1、または Fable 5 |
| Fable 5.1 | Fable 5.2 または Fable 5.1 |
| Fable 5.2 | Fable 5.2 |

Fable 5.2 には Claude Code v2.1.321 以降が必要で、Fable 5.1 には v2.1.257 以降が必要です。Fable モデルには [Fable アクセス](https://code.claude.com/docs/ja/model-config.md#work-with-fable) が必要です。Opus 4.7 または Opus 4.8 のメインモデルに対して Sonnet 5.5 をアドバイザーとして使用するには、Claude Code v2.1.287 以降が必要です。Haiku 5.5 をメインモデルまたはアドバイザーとして使用するには、Claude Code v2.1.293 以降が必要です。

アドバイザーを `fable`、`opus`、または `sonnet` として設定します。これらのエイリアスは、各モデルファミリーにおける Claude Code の[デフォルトバージョン](https://code.claude.com/docs/ja/model-config.md#model-aliases)に解決されます。`claude-opus-5-5` や `claude-haiku-5-5` などの完全なモデル ID を渡すこともできます。Haiku 4.5 はアドバイザーを呼び出すことはできますが、アドバイザーとして機能することはできません。

サブエージェントは設定されたアドバイザーを継承し、独自のモデルに対して同じペアリングチェックを適用します。

Claude Code はリクエストを送信する前にペアリングを検証し、API も再度検証します。

* メインモデルよりランクが低いアドバイザーの場合、Claude Code はそれをメインモデルのリクエストに添付しません。`/advisor` コマンドの出力と通知がこれを表示します。詳しくは [Advisor is less capable than the current main model](https://code.claude.com/docs/ja/errors.md#advisor-is-less-capable-than-the-current-main-model) を参照してください。独自のモデルがペアリングを満たすサブエージェントは、引き続きアドバイザーを使用できます。
* Claude Code が添付したアドバイザーのペアリングを API が拒否した場合、Claude Code はアドバイザーなしでそのリクエストを再送信します。会話はアドバイザーなしで続行されるため、エラーは表示されず、アドバイザー呼び出しも行われません。その後 `/advisor` で別のアドバイザーを選択した場合、変更は `/clear` または `/compact` の後と新しいセッションで有効になります。
* メインモデルまたはアドバイザーが Claude Code が認識しないモデルの場合、アドバイザーは添付されません。

### Fable アドバイザーと使用クレジット

一部のプランでは、Fable の使用は使用クレジットに請求され、アドバイザーとしての Fable も同じ方法で請求されます。アカウントで [Fable の使用を使用クレジットに請求するための同意](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits) が必要な場合は、Fable をアドバイザーとして使用する前にその同意を受け入れてください。

同意を受け入れる前は、`/advisor fable` を入力するか `/advisor` ピッカーで Fable を選択しても、Claude Code は Fable をアドバイザーとして保存しません。ピッカーは代わりに `/model fable` を案内します。Fable が既に `advisorModel` として保存されている場合、Claude Code はアドバイザーなしでリクエストを送信します。

同意を受け入れるには、`/model fable` を実行し、Fable で続行することを選択します。Claude Code は同意を記録し、[Fable を選択したモデルとして保存します](https://code.claude.com/docs/ja/model-config.md#default-model-setting)。その後、Fable をアドバイザーとして選択します。

### 一般的なモデルペアリング

受け入れられたペアリングはすべて機能します。これらの組み合わせは、異なる方法でコストと能力のバランスを取ります。

| ペアリング | 使用する場合 |
| - | - |
| Sonnet メイン + Opus アドバイザー | Sonnet は日常的な作業を処理し、計画、曖昧な失敗、完了チェックを Opus にエスカレートします |
| Sonnet メイン + Fable アドバイザー | 全体を通じて Fable を実行することなく、決定ポイントで Fable のガイダンスを取得します。Fable アクセスが必要です |
| Haiku メイン + Opus アドバイザー | 最も低コストのメインモデルと強力な計画。Haiku のみより高いコストが予想されますが、メインモデルを Sonnet または Opus に切り替えるより低くなります |
| Opus メイン + Opus アドバイザー | 2 番目の Opus が最初の Opus をレビューします。コストより独立したチェックが重要な高リスクタスクに役立ちます |
| Fable メイン + Fable アドバイザー | Fable が利用可能な場合の最高能力ペアリング。Claude Code は Opus または Sonnet アドバイザーを Fable メインモデルに適用しません |
| Sonnet メイン + Sonnet アドバイザー | 日常的な見落としをキャッチするための低コストの 2 番目の意見 |

## Claude が advisor に相談する場合

Claude は advisor をいつ呼び出すかを決定します。アプローチを決定する前、エラーが繰り返し発生する場合、およびタスク完了を宣言する前に相談する傾向がありますが、タイミングはルールベースではなくモデル駆動です。

任意のツールをリクエストするのと同じ方法で、プロンプトで相談をリクエストできます。例えば、`consult the advisor before you continue` のように依頼します。advisor 呼び出しをキャップまたは強制する設定はありません。タスク中に Claude が advisor に相談する頻度を増減したい場合は、指示で言及してください。

## セッション中に表示される内容

Claude が advisor を呼び出すと、トランスクリプトに呼び出しが進行中の advisor モデル名を含む `Advising` 行が表示されます。結果が返されると、行は advisor がガイダンスを提供したかどうかを報告します。

* **Reviewed**: この行は advisor が会話をレビューしたことを確認します。advisor が読み取り可能なガイダンスを返した場合、`Ctrl+O` を押して読むことができます。
* **Declined**: この行は `Advisor declined to advise on this request` と表示されます。advisor が理由を提供した場合、`Ctrl+O` を押して読むことができます。
* **Unavailable**: advisor の呼び出しが失敗し、この行は `Advisor unavailable (<error_code>)` と表示されます。ここで `<error_code>` は呼び出しが返したコードです。

Claude は一般的に advisor のガイダンスに従いますが、独自の証拠が特定の主張と矛盾する場合は適応します。推奨されたステップが試行時に失敗した場合、またはファイルの内容がアドバイスと矛盾する場合、Claude はガイダンスに無条件に従うのではなく、矛盾を表示します。

advisor は常に完全な会話を受け取り、Claude がタイミングを制御します。より多くの制御または異なる構成については、[advisor がサブエージェントおよび opusplan とどのように比較されるか](#compare-with-related-features)を参照してください。

## コスト

Claude が advisor を呼び出すと、advisor モデルが会話を読むため、各呼び出しはメインモデルの使用に加えて advisor モデルのレートでトークンを消費します。これらの advisor トークンがどのように課金されるかは、アカウントの種類によって異なります。

* **API の課金**: advisor トークンは advisor モデルの入力および出力の料金で課金されます
* **サブスクリプションプラン**: advisor 使用量はプランの使用制限にカウントされます。ただし、Fable advisor は Fable 使用量が使用クレジットに課金されるプランでは[使用クレジット](https://code.claude.com/docs/ja/model-config.md#fable-and-usage-credits)に課金されます

Fable advisor と使用クレジットの連携については、[Fable advisor と使用クレジット](#fable-advisor-and-usage-credits)を参照してください。

Claude は各ターンではなく決定ポイントで advisor を呼び出すため、より高速なメインモデルをより強力な advisor と組み合わせることは、通常、より強力なモデルを全体で実行するよりもコストが低くなります。advisor 使用量は [`/usage`](https://code.claude.com/docs/ja/costs#track-your-costs)で表示されるセッション合計にカウントされます。

advisor トークンが API レスポンスでどのように報告されるかについては、Claude API ドキュメントの[使用量と課金](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#usage-and-billing)を参照してください。

## プロンプトキャッシュへの影響

セッション中に advisor を有効または無効にしても、メインモデルの[プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md)は無効になりません。[モデルを切り替える](https://code.claude.com/docs/ja/prompt-caching.md#switching-models)とは異なり、`/advisor` を切り替えるとキャッシュされたプレフィックスはそのまま保持され、advisor が返したガイダンスは後のターンでトランスクリプトの一部としてキャッシュされます。

advisor モデル自体の会話の読み取りはキャッシュされません。各 advisor 呼び出しは完全なトランスクリプトを新たに処理し、呼び出し間での再利用はありません。

## 要件

* **プロバイダー**：Anthropic API、[Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md)、または [Claude Models on Google Cloud（Anthropic managed）](https://code.claude.com/docs/ja/claude-models-on-google-cloud-anthropic-managed.md)。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry では利用できません。Claude Platform on AWS または Claude Models on Google Cloud（Anthropic managed）では、advisor を使用するには Claude Code v2.1.300 以降が必要です。
* **LLM ゲートウェイ**：`ANTHROPIC_BASE_URL` で構成された [LLM ゲートウェイ](https://code.claude.com/docs/ja/llm-gateway)を経由する場合、利用可能性はゲートウェイがリクエストを Anthropic API にそのまま転送するかどうかに依存します。ゲートウェイまたはそのアップストリームが advisor ツールを認識しない場合に Claude Code がどのように応答するかについては、[自動再試行とエラー転送](https://code.claude.com/docs/ja/llm-gateway-protocol.md#automatic-retry-and-error-forwarding)を参照してください。
* **サポートされているメインモデル**：Fable、Opus 4.6 以降、Sonnet 4.6 以降、Haiku 4.5、または Haiku 5.5。各メインモデルがどの advisor を受け入れるかについては、[advisor モデルを選択する](#choose-an-advisor-model)を参照してください。
* **フィーチャーフラグ取得**：Claude Platform on AWS または Claude Models on Google Cloud（Anthropic managed）を使用している場合を除き、advisor には Anthropic から取得するフィーチャーフラグが必要です。`DISABLE_TELEMETRY` など、取得をオフにする変数が設定されているセッションには、そのフラグがありません。セッションを確認するには、[取得をスキップするセッション、またはフラグなしで開始するセッション](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)を参照してください。フラグなしで Anthropic API 上の advisor を使用するには、[`CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1`](https://code.claude.com/docs/ja/env-vars#variables) を設定してください。

## advisor をオフにする

advisor の使用を停止するには、`/advisor off` を実行するか、`/advisor` ピッカーで **No advisor** を選択します。

```
/advisor off
```

advisor ツール全体を無効にするには、`CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1` を設定します。`/advisor` コマンドは利用できなくなり、設定された `advisorModel` は無視されます。`--advisor` フラグは受け入れられますが、効果はありません。[環境変数](https://code.claude.com/docs/ja/env-vars.md)を参照してください。

## 関連機能との比較

advisor は、モデルの強みを組み合わせるいくつかの方法の 1 つです。2 番目のモデルをいつ関与させるかに基づいて選択します。

| アプローチ | より強力なモデルが実行される場合 | 開始方法 |
| - | - | - |
| Advisor ツール | タスク中の決定ポイント | Claude がガイダンスが必要な場合に呼び出します |
| [`opusplan`](https://code.claude.com/docs/ja/model-config#opusplan-model-setting) | プランモード中（[`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection)で許可されている場合）、その後実行用に Sonnet に切り替わります | プランモードに入ります |
| [サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#choose-a-model)（`model` 設定） | 委任されたサブタスク全体 | Claude が委任するか、ユーザーがサブエージェントを呼び出します |
| [`/model`](https://code.claude.com/docs/ja/model-config#setting-your-model) | 後続のすべてのリクエストから | モデルを切り替えます |

## 関連項目

* [モデル構成](https://code.claude.com/docs/ja/model-config.md)：モデルを切り替え、努力レベルを設定し、`opusplan` を使用します
* [コストを効果的に管理する](https://code.claude.com/docs/ja/costs.md)：モデル全体のトークン使用量を追跡します
* [Claude API の Advisor ツール](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)：基盤となるサーバーツールを理解するか、Messages API から直接使用します
* [advisor 戦略](https://claude.com/blog/the-advisor-strategy)：高速メインモデルをより強力な advisor と組み合わせる理由
