> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 監視

> Claude Code の OpenTelemetry を有効にして設定する方法を学びます。

OpenTelemetry (OTel) を通じてテレメトリデータをエクスポートすることで、組織全体で Claude Code の使用状況、コスト、ツールアクティビティを追跡します。Claude Code はメトリクスを標準メトリクスプロトコル経由で時系列データとしてエクスポートし、イベントをログ/イベントプロトコル経由でエクスポートし、オプションで [OpenTelemetry 経由の分散トレース](#traces-beta)をエクスポートします。

> [!NOTE]
>
> Claude API または Managed Agents については、[Claude API 向けの OpenTelemetry](https://platform.claude.com/docs/en/manage-claude/opentelemetry) を参照してください。

## クイックスタート

環境変数を使用して OpenTelemetry を設定します:

```bash theme={null}
# 1. テレメトリを有効にする
export CLAUDE_CODE_ENABLE_TELEMETRY=1

# 2. エクスポーターを選択する (両方はオプション - 必要なものだけを設定してください)
export OTEL_METRICS_EXPORTER=otlp       # オプション: otlp、prometheus、console、none
export OTEL_LOGS_EXPORTER=otlp          # オプション: otlp、console、none

# 3. OTLP エンドポイントを設定する (OTLP エクスポーター用)
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317

# 4. 認証を設定する (必要な場合)
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer your-token"

# 5. デバッグ用: エクスポート間隔を短縮し、本番環境での使用に向けてリセットしてください
export OTEL_METRIC_EXPORT_INTERVAL=10000  # 10 秒 (デフォルト: 60000ms)
export OTEL_LOGS_EXPORT_INTERVAL=5000     # 5 秒 (デフォルト: 5000ms)

# 6. Claude Code を実行する
claude
```

メトリクスをエクスポートするセットアップを検証するには、バックエンドで `claude_code.session.count` メトリクスを確認してください。Claude Code はセッション開始時にこのメトリクスを出力します。ログのみのセットアップを検証するには、プロンプトを送信して `claude_code.user_prompt` イベントを確認してください。

何も到着しない場合は、`claude --debug-file <path>` を使用して Claude Code を起動し、そのパスに書き込まれるログを確認してください。Claude Code は、設定したエクスポーターからの失敗を `[3P telemetry]` エラーとして報告します。ここで 3P はサードパーティを意味します。`[Anthropic telemetry]` で始まる行は、[Anthropic の個別の運用テレメトリ](https://code.claude.com/docs/ja/data-usage.md#telemetry-services)について説明しており、セットアップの問題を示していません。

完全な設定オプションについては、[OpenTelemetry 仕様](https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/protocol/exporter.md#configuration-options)を参照してください。

## 管理者設定

> [!NOTE]
>
> [Enterprise Admin Console](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code) の **Telemetry & updates** で **OTLP endpoint** を設定した場合、そこにエクスポートするターミナルセッションは、エンドポイント、プロトコル、gRPC 証明書の変数に従いません。データを別の場所に送信するには、コンソールでそのフィールドを変更してください。`OTEL_EXPORTER_OTLP_ENDPOINT` を設定しても、たとえ管理設定で設定した場合でも、それらのセッションは引き続きコンソールのコレクターにエクスポートします。
>
> Claude Code v2.1.331 以降のセッションを確認するには、`/status` を実行します。コンソールからコレクターを取得するターミナルセッションのみが **Telemetry** 行を表示し、その行にはそのコレクターのホストが表示されます。行が `not sent to` で始まる場合、そのセッションはエクスポートしていません。[どのコンピューターがコンソールに従うか](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#which-settings-take-priority)、[ほかに何を置き換えるか](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code-reference#managed-settings-beside-the-console)、[どの証明書変数を設定するか](#mtls-authentication)を参照してください。

管理者は、[管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)を通じてすべてのユーザーの OpenTelemetry 設定を設定できます。設定がどのように適用されるかについては、[設定の優先順位](https://code.claude.com/docs/ja/settings.md#settings-precedence)を参照してください。

管理設定の設定例：

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "https://collector.example.com:4317",
    "OTEL_EXPORTER_OTLP_HEADERS": "Authorization=Bearer example-token"
  }
}
```

Claude Desktop アプリでは、Code タブセッションは[各種 Desktop セッションに到達する](https://code.claude.com/docs/ja/desktop.md#managed-settings)ソースからこれらの管理設定を読み込みます。管理コンソールの[データとプライバシー設定](https://claude.ai/admin-settings/data-privacy-controls)の**監視**下にある Cowork の OpenTelemetry フォームは Cowork セッションのみに適用されるため、ターミナル CLI も Code タブも、そこで設定したコレクターにはエクスポートしません。

Claude Code は、リポジトリの `.claude/settings.json` と `.claude/settings.local.json` の [OpenTelemetry エクスポーター変数](https://code.claude.com/docs/ja/settings-reference.md#variables-claude-code-ignores-in-env)を無視するため、リポジトリはそれらを使用してテレメトリをオンにしたり、送信先を選択したり、コンテンツをキャプチャしたりすることはできません。管理設定で設定するか、各開発者がシェルまたは `~/.claude/settings.json` で設定してください。リポジトリは、`OTEL_LOGS_EXPORTER` などのエクスポーターセレクターを `none` に設定することでシグナルをオフにすることはできますが、管理設定、`--settings` ファイル、または Claude Code を起動する環境がその変数を設定している場合を除きます。

Claude Code は、Bash ツール、フック、MCP サーバー、言語サーバーを含む、生成するサブプロセスに `OTEL_*` 環境変数を渡しません。OpenTelemetry でインストルメント化されたアプリケーションを Bash ツール経由で実行する場合、Claude Code のエクスポーターエンドポイントまたはヘッダーを継承しないため、そのアプリケーションが独自のテレメトリをエクスポートする必要がある場合は、コマンド内でこれらの変数を直接設定してください。

### 管理設定が OTLP 宛先をロックする方法

[Enterprise Admin Console のコレクター](#administrator-configuration)にエクスポートするセッションについては、このセクションをスキップしてください。

管理設定で `OTEL_EXPORTER_OTLP_*` 変数を設定すると、Claude Code は起動時に競合する開発者設定の変数を削除し、デバッグログに警告をログに記録します。削除される内容は、設定する変数によって異なります：

* **エンドポイント**：`OTEL_EXPORTER_OTLP_ENDPOINT` を設定すると、Claude Code はすべての開発者設定のシグナル別エンドポイントを削除します。開発者は 1 つのシグナルを別のコレクターにポイントできないため、管理設定でシグナル別エンドポイント変数も設定する必要はありません。
* **プロトコル**：`OTEL_EXPORTER_OTLP_PROTOCOL` を設定すると、Claude Code はすべての開発者設定のシグナル別プロトコルを削除します。
* **認証情報**：`OTEL_EXPORTER_OTLP_HEADERS`、`OTEL_EXPORTER_OTLP_CLIENT_KEY`、または `OTEL_EXPORTER_OTLP_CLIENT_CERTIFICATE` を設定すると、Claude Code はその変数の開発者設定のシグナル別バージョンと、すべての開発者設定のエンドポイント変数（汎用またはシグナル別）を削除します。これらの認証情報が管理設定で選択されていないコレクターに到達するのを防ぐためです。
* **エクスポーターセレクター**：`OTEL_METRICS_EXPORTER`、`OTEL_LOGS_EXPORTER`、およびベータ版の `OTEL_TRACES_EXPORTER` は通常のキーごとの優先順位に従います。開発者の設定はシグナルを無効にするか、コンソールエクスポーターに切り替えることができるため、ロックが必要な場合は管理設定でセレクターも設定してください。[管理ソース](https://code.claude.com/docs/ja/managed-settings.md#precedence-within-the-managed-tier)全体で、`OTEL_LOGS_EXPORTER` は[テレメトリユニット](https://code.claude.com/docs/ja/server-managed-settings.md#per-key-exceptions-across-managed-sources)に従い、他の 2 つのセレクターはキーごとにマージされます。Claude Code v2.1.223 以降が必要です。
* **ベータ版トレーシングエンドポイント**：[詳細ベータ版トレーシング](#traces-beta)がアクティブな場合、Claude Code はログとトレースをログおよびトレースエクスポーターを通じてではなく `BETA_TRACING_ENDPOINT` にエクスポートします。したがって、Claude Code は以下の管理設定のいずれかがシグナルの宛先を決定するたびに、開発者設定の `BETA_TRACING_ENDPOINT` を削除します：

  * 汎用またはログ/トレースエンドポイントまたは認証情報
  * [`otelHeadersHelper`](https://code.claude.com/docs/ja/settings-reference#otelheadershelper)
  * `none`、`console`、または空に設定されたログまたはトレースエクスポーターセレクター。これらの値はシグナルをコレクターから外します
  * `CLAUDE_CODE_ENABLE_TELEMETRY` がオフ

  メトリクスのみのエンドポイントまたは認証情報を設定しても、この変数は削除されません。v2.1.251 より前では、開発者設定の `BETA_TRACING_ENDPOINT` は、管理設定がコレクターをピン留めしている場合でも、詳細ベータ版トレーシングがエクスポートするログとトレースをリダイレクトしていました。

Claude Code は管理設定自体で設定したシグナル別変数を削除しないため、その変数をそこに設定することで 1 つのシグナルを別のコレクターにルーティングできます。[SIEM の例](#send-events-to-a-siem)がこれを行っています。そこでシグナル別認証情報を設定する場合、Claude Code はそのシグナルの開発者設定エンドポイントを削除します。

この削除動作は、テレメトリが配信される場所を変更するもので、Claude Code が収集する内容ではありません。

v2.1.217 より前では、すべての変数は独立してキーごとの設定優先順位に従っていたため、ユーザー設定またはシェルで設定されたシグナル固有のエンドポイントがそのシグナルを管理コレクターから離れた場所にリダイレクトしていました。

デスクトップアプリまたは[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)ランナーが Claude Code を起動し、提供する環境で OTLP エンドポイントを指定する場合、Claude Code は同じ方法で宛先をピン留めします。起動元のテレメトリ変数は、管理設定と同じように開発者設定の変数を削除します。Claude Code は起動元自体が設定した変数を削除しません。Claude Code v2.1.251 以降が必要です。

## 設定の詳細

### 共通の設定変数

これらの変数は、すべてのデプロイに共通するエクスポーター、エンドポイント、エクスポート動作を設定します。

`OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` のようなシグナルごとのエンドポイント変数またはプロトコル変数を設定すると、Claude Code はそのシグナルについて汎用の変数の代わりにそれを使用します。`OTEL_EXPORTER_OTLP_METRICS_HEADERS` のようなシグナルごとのヘッダー変数を設定すると、Claude Code はそのシグナルについて汎用の `OTEL_EXPORTER_OTLP_HEADERS` とマージします。

管理設定があるマシンで Claude Code が何を削除するかについては、[管理設定が OTLP の送信先をロックする仕組み](#how-managed-settings-lock-the-otlp-destination)を参照してください。

| 環境変数 | 説明 | 値の例 |
| - | - | - |
| `CLAUDE_CODE_ENABLE_TELEMETRY` | テレメトリ収集を有効にします（必須） | `1` |
| `OTEL_METRICS_EXPORTER` | メトリクスエクスポーターの種類（カンマ区切り）。無効にするには `none` を使用します | `console`, `otlp`, `prometheus`, `none` |
| `OTEL_LOGS_EXPORTER` | ログ/イベントエクスポーターの種類（カンマ区切り）。無効にするには `none` を使用します | `console`, `otlp`, `none` |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | OTLP エクスポーターのプロトコル。すべてのシグナルに適用されます。有効な `http://` または `https://` エンドポイントの場合、デフォルトは `http/protobuf` です。`http://localhost:4317` のような gRPC エンドポイントの場合は、これを `grpc` に設定してください。このデフォルトには Claude Code v2.1.323 以降が必要です | `grpc`, `http/json`, `http/protobuf` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | すべてのシグナル向けの OTLP コレクターエンドポイント | `http://localhost:4317` |
| `OTEL_EXPORTER_OTLP_METRICS_PROTOCOL` | メトリクスのプロトコル。全般設定を上書きします | `grpc`, `http/json`, `http/protobuf` |
| `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` | OTLP メトリクスエンドポイント。全般設定を上書きします | `http://localhost:4318/v1/metrics` |
| `OTEL_EXPORTER_OTLP_LOGS_PROTOCOL` | ログのプロトコル。全般設定を上書きします | `grpc`, `http/json`, `http/protobuf` |
| `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` | OTLP ログエンドポイント。全般設定を上書きします | `http://localhost:4318/v1/logs` |
| `OTEL_EXPORTER_OTLP_HEADERS` | OTLP の認証ヘッダー | `Authorization=Bearer token` |
| `OTEL_EXPORTER_OTLP_METRICS_HEADERS` | メトリクスの認証ヘッダー。全般のヘッダーとマージされます | `Authorization=Bearer token` |
| `OTEL_EXPORTER_OTLP_LOGS_HEADERS` | ログの認証ヘッダー。全般のヘッダーとマージされます | `Authorization=Bearer token` |
| `OTEL_METRIC_EXPORT_INTERVAL` | エクスポート間隔（ミリ秒、デフォルト: 60000） | `5000`, `60000` |
| `OTEL_LOGS_EXPORT_INTERVAL` | ログのエクスポート間隔（ミリ秒、デフォルト: 5000） | `1000`, `10000` |
| `OTEL_LOG_USER_PROMPTS` | ユーザープロンプトの内容のログ記録を有効にします（デフォルト: 無効） | 有効にするには `1` |
| `OTEL_LOG_ASSISTANT_RESPONSES` | `assistant_response` イベントでのアシスタント応答テキストのログ記録を有効にします（デフォルト: 無効）。未設定の場合は `OTEL_LOG_USER_PROMPTS` の値にフォールバックします | 有効にするには `1`、秘匿化したままにするには `0` |
| `OTEL_LOG_TOOL_DETAILS` | ツールイベントとトレーススパン属性におけるツールパラメーターと入力引数のログ記録を有効にします。対象は Bash コマンド、MCP サーバー名とツール名、スキル名、ユーザーが作成したワークフロー名、ツール入力です。また、`user_prompt` イベントでのカスタムコマンド、プラグインコマンド、MCP コマンドの名前と、[コストおよびトークンのカウンター](#cost-counter)での実際のエージェント名、スキル名、プラグイン名、MCP サーバー名とツール名も有効にします（デフォルト: 無効）。Claude Desktop の組み込みサーバーについては、Claude Desktop が所有するセッションでは、このフラグがオフでも `tool_decision`/`tool_result` で `mcp_server_name`/`mcp_tool_name` が出力されます。この例外には Claude Code v2.1.214 以降が必要です | 有効にするには `1` |
| `OTEL_LOG_TOOL_CONTENT` | [`tool.output` スパンイベント](#tool-output-span-event)でのツールコンテンツのログ記録を有効にします（デフォルト: 無効）。スパン属性は[独自のゲート](#new-context-gates)のもとでツールコンテンツを保持します。[トレース](#traces-beta)が必要です。コンテンツはコンテンツ上限（デフォルトで 60 KB）で切り詰められます | 有効にするには `1` |
| `OTEL_LOG_MANAGED_SETTINGS` | 秘匿化された管理設定と、秘匿化前の設定の SHA-256 ダイジェストを[管理設定の解決](#managed-settings-resolved-event)イベントに追加します（デフォルト: 無効）。プロジェクト設定またはローカル設定の値ではオンになりません。Claude Code v2.1.274 以降が必要です | 有効にするには `1` |
| `OTEL_LOG_RAW_API_BODIES` | Anthropic Messages API のリクエストとレスポンスの完全な JSON を `api_request_body` / `api_response_body` ログイベントとして出力します（デフォルト: 無効）。ボディには会話履歴全体が含まれる場合があります。これを有効にすることは、`OTEL_LOG_USER_PROMPTS`、`OTEL_LOG_TOOL_DETAILS`、`OTEL_LOG_TOOL_CONTENT` によって公開されるすべての内容への同意を意味します。[Code Mode](https://code.claude.com/docs/ja/code-mode.md#trace-calls-from-code) では、ボディには含まれない出力を、後者 2 つの変数を通じてバックエンドが受け取ることがあります | コンテンツ上限（デフォルトで 60 KB）で切り詰められたインラインのボディには `1`、切り詰められていないボディをディスクに保存し、イベントに `body_ref` ポインターを含めるには `file:<dir>` |
| `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` | コンテンツ上限: モデルの応答、ツールコンテンツ、システムプロンプト、生の API ボディなど、コンテンツを保持する属性の最大長（切り詰めマーカーを含む、UTF-16 コード単位、デフォルト: 61440、つまり 60 KB）。デフォルト値は属性値を 64 KB に制限するバックエンドに合わせたサイズです。バックエンドがより大きな値を受け付ける場合にのみ引き上げるか、テレメトリ量を削減するために引き下げてください。OpenTelemetry SDK の属性上限である `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` またはその logrecord 版や span 版のいずれかがより小さく設定されている場合、Claude Code はその小さい値で切り詰め、`[TRUNCATED ...]` マーカーが SDK の上限内に収まるようにします | `262144` |
| `OTEL_RESOURCE_INCLUDE_HOST` | メトリクス、イベント、トレースのリソース属性にマシンの名前と ID を追加します（デフォルト: 無効）。[セッションが実行されたマシンを特定する](#identify-the-machine-a-session-ran-on)を参照してください。Claude Code v2.1.326 以降が必要です | 有効にするには `1` |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE` | メトリクスのテンポラリティ設定（デフォルト: `delta`）。バックエンドが累積テンポラリティを想定している場合は `cumulative` に設定します | `delta`, `cumulative` |
| `CLAUDE_CODE_OTEL_HEADERS_HELPER_DEBOUNCE_MS` | 動的ヘッダーの更新間隔（デフォルト: 1740000ms / 29 分） | `900000` |

`http/protobuf` および `http/json` プロトコルでは、Claude Code は各エクスポートリクエストを `Content-Length` ヘッダー付きで送信します。

### mTLS 認証

OTLP エクスポーターのクライアント証明書の設定方法は、そのシグナルで使用される OTLP プロトコル（`OTEL_EXPORTER_OTLP_PROTOCOL` またはシグナルごとの上書きで設定）によって異なります。同じ設定がメトリクス、ログ、トレースに適用されます。

| プロトコル | クライアント証明書の変数 | コレクターの CA を信頼する方法 |
| :- | :- | :- |
| `http/protobuf`, `http/json` | `CLAUDE_CODE_CLIENT_CERT`、`CLAUDE_CODE_CLIENT_KEY`、および必要に応じて `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE`。[ネットワーク設定](https://code.claude.com/docs/ja/network-config.md#mtls-authentication)を参照してください | `NODE_EXTRA_CA_CERTS` |
| `grpc` | `OTEL_EXPORTER_OTLP_CLIENT_KEY` と `OTEL_EXPORTER_OTLP_CLIENT_CERTIFICATE`、またはシグナルごとに異なる証明書を使用する場合は `OTEL_EXPORTER_OTLP_METRICS_CLIENT_KEY` などのシグナルごとのバリアント | `OTEL_EXPORTER_OTLP_CERTIFICATE` |

`grpc` の場合、OpenTelemetry SDK が標準の OTLP 変数を直接読み取るため、シグナルごとのメトリクス変数を設定している既存の設定はそのまま動作します。管理設定があるマシンでは、Claude Code は起動時に[開発者が設定したシグナルごとの認証情報とエンドポイントを削除する場合があります](#how-managed-settings-lock-the-otlp-destination)。

[Enterprise 管理コンソールのコレクター](#administrator-configuration)にエクスポートするセッションでは、コンソールでどちらのプロトコルを選択したかにかかわらず、`http/protobuf`, `http/json` の行の変数を使用してください。Claude Code は、そのコレクターについては `OTEL_EXPORTER_OTLP_CERTIFICATE` を含め、`grpc` の行の変数を無視します。コレクターがプライベート CA を使用している場合は、その CA を信頼するように [`NODE_EXTRA_CA_CERTS` を設定してください](https://code.claude.com/docs/ja/network-config#custom-ca-certificates)。

### メトリクスのカーディナリティ制御

以下の環境変数は、カーディナリティを管理するためにメトリクスとイベントに含める属性を制御します。

| 環境変数 | 説明 | デフォルト値 | 無効にする例 |
| - | - | - | - |
| `OTEL_METRICS_INCLUDE_SESSION_ID` | メトリクスとイベントに session.id 属性と、クラウドセッションでは ccr.session.id 属性を含めます | `true` | `false` |
| `OTEL_METRICS_INCLUDE_VERSION` | メトリクスとイベントに app.version 属性を含めます | `false` | `true` |
| `OTEL_METRICS_INCLUDE_ACCOUNT_UUID` | メトリクスとイベントに user.account\_uuid 属性と user.account\_id 属性を含めます | `true` | `false` |
| `OTEL_METRICS_INCLUDE_ENTRYPOINT` | メトリクスとイベントに app.entrypoint 属性を含めます | `false` | `true` |
| `OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES` | `OTEL_RESOURCE_ATTRIBUTES` のキーをメトリクスのデータポイントとイベントの属性として含めます | `true` | `false` |
| `OTEL_METRICS_INCLUDE_REPOSITORY` | メトリクスとイベントに `vcs.*` [リポジトリ識別属性](#repository-attributes)を含めます。Claude Code v2.1.269 以降が必要です | `false` | `true` |

一般に、カーディナリティが低いほどパフォーマンスが向上しストレージコストが下がりますが、分析用のデータの粒度は粗くなります。

### セッションが実行されたマシンを特定する

各セッションがどのマシンで実行されたかを確認するには、Claude Code v2.1.326 以降で `OTEL_RESOURCE_INCLUDE_HOST=1` を設定します。[管理設定](https://code.claude.com/docs/ja/managed-settings.md)またはユーザー設定の `env`、あるいは `claude` を起動するシェルで設定してください。[プロジェクト設定やローカル設定](https://code.claude.com/docs/ja/settings-reference.md#variables-claude-code-ignores-in-env)では設定しないでください。

次の例では、設定ファイルでこれを設定しています。

```json theme={null}
{
  "env": {
    "OTEL_RESOURCE_INCLUDE_HOST": "1"
  }
}
```

これにより、`host.name` 属性と `host.id` 属性が、メトリクスのデータポイントではなく、メトリクス、イベント、トレースのリソースブロックに表示されます。

* `host.name`: マシンのホスト名
* `host.id`: オペレーティングシステムのマシン ID（ハッシュ化されません）。Linux では `/etc/machine-id` の内容、macOS では `IOPlatformUUID`、Windows では `MachineGuid` レジストリ値です。Claude Code がこれを読み取れない場合（イメージにマシン ID がないコンテナなど）は省略されます。

どちらの属性も、Claude Code が実行されるマシンを示します。Desktop SSH セッションではリモートマシンがそれにあたるため、変数はリモートマシンで設定してください。[Desktop SSH セッションにテレメトリを関連付ける](#attribute-telemetry-to-desktop-ssh-sessions)を参照してください。コンテナでは、`host.name` はコンテナ自身のホスト名になるため、コンテナを実行するマシンの名前を示すには、[`OTEL_RESOURCE_ATTRIBUTES`](#multi-team-organization-support) で名前を自分で宣言してください。

#### ホスト属性が見つからない場合のトラブルシューティング

`host.name` と `host.id` が見つからない場合は、`OTEL_RESOURCE_INCLUDE_HOST` をどこでいつ設定したか、および何がセッションを開始したかを確認してください。次に、エクスポーター変数とエンドポイント変数、およびバックエンドがリソース属性をどのように表示するかを確認してください。

* **セッションの Claude Code が v2.1.326 より古い**: 更新してください
* **変数をプロジェクト設定またはローカル設定でのみ設定した**: 管理設定、ユーザー設定、またはシェルで設定してください。Claude Code が無視した変数を確認するには `/status` を実行します。
* **管理設定ファイルまたはユーザー設定ファイルで変数が `0` になっている**: [シェルまたは優先順位の低いファイルで](https://code.claude.com/docs/ja/settings-reference.md#how-env-values-interact-with-your-shell) `1` を設定しても、`0` が適用されます。`0` を変更するか、管理設定にある場合は管理者に問い合わせてください。
* **セッションの開始後に変数を設定した**: Claude Code は起動時に一度だけ変数を読み取るため、新しいセッションを開始してください
* **デスクトップアプリがセッションを開始した**: ローカルセッションはシェルプロファイルから一部の変数を取得しますが、この変数は取得しないため、管理設定またはユーザー設定で設定してください。Desktop SSH セッションの場合は、リモートマシンで設定してください。[Desktop SSH セッションにテレメトリを関連付ける](#attribute-telemetry-to-desktop-ssh-sessions)を参照してください。
* **セッションが Anthropic がホストする環境のクラウドセッションである**: そこでは属性は追加されません。クラウドセッションを区別するには、[クラウドセッションにテレメトリを関連付ける](#attribute-telemetry-to-cloud-sessions)を参照してください。
* **いずれかのエクスポーター変数に `console` が含まれている**: `OTEL_METRICS_EXPORTER`、`OTEL_LOGS_EXPORTER`、`OTEL_TRACES_EXPORTER` から `console` を削除すると、他のエクスポーターに属性が届きます
* **`OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` などのシグナルごとのエンドポイント変数が URL になっていない**: `10.0.0.1:4317` のような値は、`http://10.0.0.1:4317` のように URL として記述してください
* **メトリクスバックエンドがリソース属性を表示しない**: `prometheus` エクスポーターでは、`target_info` メトリクスの `host_name` ラベルと `host_id` ラベルを探してください。それ以外の場合は、イベントとトレースのリソースブロックを確認するか、[`OTEL_RESOURCE_ATTRIBUTES`](#multi-team-organization-support) で名前を自分で宣言してください。こちらはデフォルトでメトリクスのデータポイントにも届きます。

### トレース（ベータ）

分散トレースは、各ユーザープロンプトと、それによってトリガーされる API リクエストおよびツール実行を結び付けるスパンをエクスポートするため、トレースバックエンドで 1 つのリクエスト全体を単一のトレースとして確認できます。

トレースはデフォルトでオフです。有効にするには、`CLAUDE_CODE_ENABLE_TELEMETRY=1` と `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` の両方を設定し、`OTEL_TRACES_EXPORTER` を設定してスパンの送信先を選択します。トレースは、エンドポイント、プロトコル、ヘッダー、[mTLS](#mtls-authentication) について[共通の OTLP 設定](#common-configuration-variables)を再利用します。管理設定があるマシンでは、Claude Code は起動時に[開発者が設定したシグナルごとの認証情報とエンドポイントを削除する場合があります](#how-managed-settings-lock-the-otlp-destination)。

| 環境変数 | 説明 | 値の例 |
| - | - | - |
| `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA` | スパントレースを有効にします（必須）。`ENABLE_ENHANCED_TELEMETRY_BETA` も受け付けられます | `1` |
| `OTEL_TRACES_EXPORTER` | トレースエクスポーターの種類（カンマ区切り）。無効にするには `none` を使用します | `console`, `otlp`, `none` |
| `OTEL_EXPORTER_OTLP_TRACES_PROTOCOL` | トレースのプロトコル。`OTEL_EXPORTER_OTLP_PROTOCOL` を上書きします | `grpc`, `http/json`, `http/protobuf` |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | OTLP トレースエンドポイント。`OTEL_EXPORTER_OTLP_ENDPOINT` を上書きします | `http://localhost:4318/v1/traces` |
| `OTEL_EXPORTER_OTLP_TRACES_HEADERS` | トレースの認証ヘッダー。`OTEL_EXPORTER_OTLP_HEADERS` とマージされます | `Authorization=Bearer token` |
| `OTEL_TRACES_EXPORT_INTERVAL` | スパンのバッチエクスポート間隔（ミリ秒、デフォルト: 5000） | `1000`, `10000` |

スパンでは、ユーザープロンプトのテキスト、ツール入力の詳細、ツールコンテンツがデフォルトで秘匿化されます。これらを含めるには、`OTEL_LOG_USER_PROMPTS=1`、`OTEL_LOG_TOOL_DETAILS=1`、`OTEL_LOG_TOOL_CONTENT=1` を設定します。

トレースが有効な場合、Bash と PowerShell のサブプロセスは、アクティブなツール実行スパンの W3C トレースコンテキストを含む `TRACEPARENT` 環境変数を自動的に継承します。これにより、`TRACEPARENT` を読み取るサブプロセスは自身のスパンを同じトレースの下に親付けでき、Claude が実行するスクリプトやコマンドを通じたエンドツーエンドの分散トレースが可能になります。

トレースが有効で、Claude Code が Anthropic API に直接接続されている場合、各モデルリクエストには `claude_code.llm_request` スパンのコンテキストに設定された W3C `traceparent` ヘッダーが付与され、API の `traceresponse` ヘッダーはスパンリンクとして記録されます。これらを組み合わせることで、準拠した中継サーバーを経由しても、Claude Code のクライアント側スパンがサーバー側のトレースに接続されます。送信される HTTP MCP リクエストにも同様に `traceparent` が付与されます。このヘッダーはサードパーティのプロバイダーには送信されません。

一部のプロキシは認識できないヘッダーを拒否するため、デフォルトでは、モデルリクエストと HTTP MCP リクエストの `traceparent` ヘッダーは、`ANTHROPIC_BASE_URL` が未設定であるか Anthropic API を指している場合にのみ送信されます。一貫性のため、サブプロセスの `TRACEPARENT` 変数も同じスイッチで制御されます。カスタムの `ANTHROPIC_BASE_URL` プロキシを介して Claude Code を実行していて、トレースコンテキストを伝播させたい場合は、`CLAUDE_CODE_PROPAGATE_TRACEPARENT=1` を設定してください。

Agent SDK および `-p` で開始した非対話型セッションでは、Claude Code は各インタラクションスパンの開始時に、自身の環境から `TRACEPARENT` と `TRACESTATE` も読み取ります。これにより、埋め込み側のプロセスがアクティブな W3C トレースコンテキストをサブプロセスに渡し、Claude Code のスパンを呼び出し元の分散トレースの子として表示させることができます。対話型セッションでは、CI やコンテナ環境の周囲の値を誤って継承しないよう、受信した `TRACEPARENT` は無視されます。

受信したトレースコンテキストは[イベント](#events)にも適用されます。`TRACEPARENT` が設定された Agent SDK および `-p` セッションでは、トレースエクスポーターが設定されていない場合でも、各 OTLP イベントログレコードにアプリケーションのトレースと結び付ける `trace_id` と `span_id` の値が付与されるため、ログバックエンドでイベントをトレースの他の部分と関連付けることができます。

インタラクションがアクティブな間に出力されたレコードには、Claude Code がスパンの非同期コンテキストの外で出力した場合（権限プロンプトのコールバック内や、起動中にバッファリングされて後でエクスポートされたレコードなど）でも、インタラクションスパンの ID が付与されます。アクティブなインタラクションスパンがない状態で出力されたレコードには、受信した `TRACEPARENT` の ID が直接付与されます。

#### スパンの階層

各ユーザープロンプトは `claude_code.interaction` ルートスパンを開始します。API 呼び出し、ツール呼び出し、フックの実行は、その子として記録されます。ツールスパンには独自の子スパンが 2 つあります。1 つは権限の決定を待つ時間、もう 1 つは実行自体の時間です。Agent ツールまたはレガシーの Task ツールがサブエージェントを起動すると、サブエージェントの API スパンとツールスパンは親の `claude_code.tool` スパンの下にネストされます。

Code Mode では、[コードからの呼び出し](https://code.claude.com/docs/ja/code-mode.md#trace-calls-from-code)は `REPL` ツールの `claude_code.tool.execution` スパンの下にネストされます。

```text theme={null}
claude_code.interaction
├── claude_code.llm_request
├── claude_code.hook                    (requires detailed beta tracing)
└── claude_code.tool
    ├── claude_code.tool.blocked_on_user
    ├── claude_code.tool.execution
    └── (Agent tool) subagent claude_code.llm_request / claude_code.tool spans
```

Agent SDK および `claude -p` セッションでは、環境に `TRACEPARENT` が設定されている場合、`claude_code.interaction` 自体が呼び出し元のスパンの子になります。

`PreToolUse` フックが[ツール呼び出しを延期](https://code.claude.com/docs/ja/hooks.md#defer-a-tool-call-for-later)すると、Claude Code は延期したターンのトレースコンテキストを保存します。セッションを再開してツールが再実行されると、そのツールのスパンは以前のターンのトレースに、そのターンの `claude_code.interaction` スパンの子として加わります。

#### スパン属性

すべてのスパンには、[標準属性](#standard-attributes)に加えて、スパン名と一致する `span.type` 属性が付与されます。以下の表は、各スパンに設定される追加の属性を示しています。`llm_request`、`tool.execution`、`hook` スパンは、失敗を記録した場合に OpenTelemetry のステータス `ERROR` を設定します。その他のスパンは常にステータス `UNSET` で終了します。

**`claude_code.interaction`**

| 属性 | 説明 | ゲート |
| - | - | - |
| `user_prompt` | プロンプトのテキスト。ゲートが設定されていない限り、値は `<REDACTED>` です | `OTEL_LOG_USER_PROMPTS` |
| `user_prompt_length` | プロンプトの長さ（文字数） | |
| `interaction.sequence` | インタラクションの 1 から始まるカウンター。[`event.sequence`](#event-correlation-attributes) の説明のとおり、セッションごとではなく Claude Code プロセスごとにカウントされます | |
| `parent.source` | スパンがトレースの親をどのように取得したか。受信した `TRACEPARENT` の下に親付けされた場合は `env`、独自のトレースを開始した場合は `none` です。Claude Code v2.1.268 以降が必要です | |
| `interaction.duration_ms` | ターンの実時間 | |

**`claude_code.llm_request`**

| 属性 | 説明 | ゲート |
| - | - | - |
| `model` | モデル識別子 | |
| `gen_ai.system` | 常に `anthropic`。OpenTelemetry GenAI セマンティック規約 | |
| `gen_ai.request.model` | `model` と同じ値。OpenTelemetry GenAI セマンティック規約 | |
| `query_source` | リクエストを発行したサブシステム（`repl_main_thread` やサブエージェント名など） | `ENABLE_BETA_TRACING_DETAILED` |
| `query_source_safe` | `query_source` の値域を限定した形式。詳細ベータトレースが有効かどうかにかかわらず出力され、`repl_main_thread` や `agent.builtin.general-purpose` などの値を取ります。`:` は `.` になり、ユーザーが名前を付けたエージェントは `agent.custom` として表示されます。Claude Code v2.1.268 以降が必要です | |
| `agent_id` | リクエストを発行したサブエージェントまたはチームメイトの識別子。メインセッションでは付与されません | |
| `parent_agent_id` | このエージェントを起動したエージェントの識別子。メインセッションと、メインセッションから直接起動されたエージェントでは付与されません | |
| `workflow.run_id` | このエージェントを起動した [Workflow](https://code.claude.com/docs/ja/workflows.md) ツール実行の実行識別子（接頭辞 `wf_`）。ワークフローによって起動されていないエージェントでは付与されません | |
| `workflow.name` | このエージェントを起動したワークフローの名前。ゲートが設定されていない限り、ユーザーが作成した名前は `custom` に置き換えられます | `OTEL_LOG_TOOL_DETAILS` |
| `speed` | `fast` または `normal` | |
| `effort` | リクエストに適用された [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level): `low`、`medium`、`high`、`xhigh`、または `max`。Claude Code が effort レベルを送信しない場合（effort をサポートしていないモデルの場合など）は付与されません。Claude Code v2.1.274 以降が必要です | |
| `llm_request.context` | 親スパンに応じて `interaction`、`tool`、または `standalone` | |
| `duration_ms` | 再試行を含む実時間 | |
| `ttft_ms` | 最初のトークンまでの時間（ミリ秒） | |
| `first_content_ms` | リクエスト開始から、成功した試行の最初のコンテンツブロックまでの時間（ミリ秒）。非ストリーミングパスにフォールバックしたリクエストでは付与されません。Claude Code v2.1.268 以降が必要です | |
| `input_tokens` | API の使用量ブロックから取得した入力トークン数。プロンプトキャッシュから読み取られたトークンや書き込まれたトークンは含まれず、それらは `cache_read_tokens` と `cache_creation_tokens` で報告されます | |
| `output_tokens` | 出力トークン数 | |
| `cache_read_tokens` | プロンプトキャッシュから読み取られたトークン | |
| `cache_creation_tokens` | プロンプトキャッシュに書き込まれたトークン | |
| `request_id` | API リクエスト ID。`request_id` [イベント相関属性](#event-correlation-attributes)と同じ値です | |
| `gen_ai.response.id` | `request_id` と同じ値。OpenTelemetry GenAI セマンティック規約 | |
| `client_request_id` | 最終試行のクライアント生成 `x-client-request-id` | |
| `attempt` | このリクエストで行われた試行の合計回数 | |
| `success` | `true` または `false` | |
| `status_code` | リクエストが失敗した場合の HTTP ステータスコード | |
| `error` | リクエストが失敗した場合のエラーメッセージ | |
| `error_class` | リクエストが失敗した場合の短いエラークラストークン（`api_timeout` や `server_overload` など）。Claude Code v2.1.268 以降が必要です | |
| `response.has_tool_call` | レスポンスにツール使用ブロックが含まれていた場合は `true` | |
| `stop_reason` | API レスポンスの `stop_reason`（`end_turn`、`tool_use`、`max_tokens`、`stop_sequence`、`pause_turn`、`refusal` など） | |
| `gen_ai.response.finish_reasons` | `stop_reason` と同じ値を文字列配列でラップしたもの。OpenTelemetry GenAI セマンティック規約 | |

各再試行は、`attempt` 属性と `client_request_id` 属性を持つ `gen_ai.request.attempt` スパンイベントとしても記録されます。

**`claude_code.tool`**

| 属性 | 説明 | ゲート |
| - | - | - |
| `tool_name` | ツール名 | |
| `tool_name_safe` | ユーザーが選んだ名前を含まない形式の `tool_name`。組み込みツール名はそのまま渡されます。MCP ツール名は `mcp_other` として表示されますが、`browser_*` という名前の `playwright` ツールなど、いくつかの固定された形式に一致するツール名はそのまま渡されます。Claude Code v2.1.268 以降が必要です | |
| `bash_command_class` | Bash ツールの場合: 固定リストに基づくコマンドの最初のプログラムのカテゴリ（`vcs` や `package_manager` など）。リスト外のプログラムの場合は `other`、行を解析できない場合は `unparsed` です。Claude Code v2.1.268 以降が必要です | |
| `bash_argv0` | Bash ツールの場合: コマンドの最初のプログラムが同じ固定リストに含まれている場合はそのプログラム（`git` や `npm` など）。リスト外のプログラムの場合は `other` です。Claude Code v2.1.268 以降が必要です | |
| `duration_ms` | 権限の待機と実行を含む実時間 | |
| `result_tokens` | ツール結果のおおよそのトークンサイズ | |
| `agent_id` | ツールを実行したサブエージェントまたはチームメイトの識別子。メインセッションでは付与されません | |
| `parent_agent_id` | このエージェントを起動したエージェントの識別子。メインセッションと、メインセッションから直接起動されたエージェントでは付与されません | |
| `workflow.run_id` | このエージェントを起動した Workflow ツール実行の実行識別子（接頭辞 `wf_`）。ワークフローによって起動されていないエージェントでは付与されません | |
| `workflow.name` | このエージェントを起動したワークフローの名前。ゲートが設定されていない限り、ユーザーが作成した名前は `custom` に置き換えられます | `OTEL_LOG_TOOL_DETAILS` |
| `tool_use_id` | この呼び出しに対するモデルの `tool_use` ブロック ID、または Code Mode での[コードからの呼び出し](https://code.claude.com/docs/ja/code-mode.md#monitor-code-mode-with-opentelemetry)に対して Claude Code が生成する ID。[tool\_result](#tool-result-event) イベントと [tool\_decision](#tool-decision-event) イベント、およびフックのペイロードにある `tool_use_id` と一致するため、スパンをそれらのレコードと結合できます | |
| `gen_ai.tool.call.id` | `tool_use_id` と同じ値。OpenTelemetry GenAI セマンティック規約 | |
| `file_path` | Read、Edit、Write ツールの対象ファイルパス | `OTEL_LOG_TOOL_DETAILS` |
| `full_command` | Bash ツールのコマンド文字列 | `OTEL_LOG_TOOL_DETAILS` |
| `skill_name` | Skill ツールのスキル名 | `OTEL_LOG_TOOL_DETAILS` |
| `subagent_type` | Agent ツールまたはレガシーの Task ツールのサブエージェントタイプ | `OTEL_LOG_TOOL_DETAILS` |

**`claude_code.tool` の `tool.output` スパンイベント**

`OTEL_LOG_TOOL_CONTENT=1` を設定すると、Read と Bash の呼び出しで `claude_code.tool` スパンに `tool.output` スパンイベントを記録できます。Edit と Write の呼び出しでは、`OTEL_LOG_TOOL_DETAILS=1` も設定した場合にのみ記録されます。この変数はこれら 2 つのツールに限定されないため、他の箇所で追加される引数については[設定テーブルの該当行](#common-configuration-variables)を確認してください。

MCP ツール、WebFetch、WebSearch も、Claude Code v2.1.283 以降ではこのイベントを記録します。

Claude Code はツール呼び出しが正常に戻ったときにこのイベントを書き込むため、エラーを発生させた呼び出しは、ツールにかかわらず何も記録しません。正常に戻った呼び出しのうち、次の場合は `tool.output` イベントを記録しません。

* Read、Edit、Write、Bash、WebFetch、WebSearch、MCP ツール以外のツールの呼び出し
* ファイルのテキスト以外を返す Read（画像や PDF など）
* `OTEL_LOG_TOOL_DETAILS=1` も設定していない場合の Edit または Write の呼び出し
* 待機中のメッセージが Claude に届くよう、実行中に Claude Code がバックグラウンドに移した WebFetch または WebSearch の呼び出し。後から届く結果も記録されません。Claude Code が呼び出しを移すタイミングについては、ターミナルの場合は[キューに入れた内容を Claude Code が送信するタイミング](https://code.claude.com/docs/ja/interactive-mode.md#when-claude-code-sends-what-you-queued)を、Agent SDK セッションの場合は [`priority` フィールド](https://code.claude.com/docs/ja/agent-sdk/typescript#sdkusermessage)を参照してください

このイベントには以下の属性が付与され、それぞれコンテンツ上限（デフォルトで 60 KB）で切り詰められます。`ゲート`は `OTEL_LOG_TOOL_CONTENT=1` に加えて属性に必要な変数を示します。Edit と Write については、その変数は属性ではなくイベント自体のゲートとなります。

| 属性 | 説明 | ゲート |
| - | - | - |
| `content` | Read ツールが返したテキスト、または Write の呼び出しで書き込みを指示されたテキスト | Write ツールの場合は `OTEL_LOG_TOOL_DETAILS` |
| `output` | Bash ツールの場合は、stderr が stdout に混在したコマンドの結合出力。MCP ツール、WebFetch、WebSearch の場合は、ツールが返した結果（テキストブロックを改行で連結し、画像やドキュメントは `[image]` などのプレースホルダーに置き換えたもの） | |
| `diff` | Edit ツールが適用した構造化パッチ | `OTEL_LOG_TOOL_DETAILS` |
| `file_path` | Read、Edit、Write ツールの対象ファイルパス。同名のスパン属性を繰り返したもの | `OTEL_LOG_TOOL_DETAILS` |
| `bash_command` | Bash ツールのコマンド文字列 | `OTEL_LOG_TOOL_DETAILS` |

親スパンの `tool_name` 属性で、イベントがどのツールから来たかがわかります。コンテンツ上限で切り詰められた属性には、`<attribute>_truncated` と `<attribute>_original_length` が付随します。

**`claude_code.tool.blocked_on_user`**

| 属性 | 説明 | ゲート |
| - | - | - |
| `duration_ms` | 権限の決定を待っていた時間 | |
| `decision` | `accept`、`reject`、または `cancelled`。`cancelled` は、Claude Code がツール呼び出しに対する権限の決定を待つのをやめ、そのツールを実行しなかったことを意味します | |
| `source` | `accept` または `reject` の場合は、決定のソース（`config`、`hook`、`user_temporary` など）。各値の意味は[ツール決定イベント](#tool-decision-event)で説明しているとおりです。`cancelled` の場合は、決定が行われる前に待機を終了させた要因（`user_abort` など） | |

`source` が `user_abort` である `cancelled` の決定は、権限プロンプトまたは [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)のチェックが保留中の間に、即時配信が必要なメッセージがターンを中断したことを意味します。たとえば、auto モードのチェック中に、ユーザーがキューに入れていたメッセージを[すぐに送信した](https://code.claude.com/docs/ja/interactive-mode.md#when-claude-code-sends-what-you-queued)場合です。

**`claude_code.tool.execution`**

| 属性 | 説明 | ゲート |
| - | - | - |
| `duration_ms` | ツール本体の実行に費やした時間 | |
| `tool_use_id` | 親の `claude_code.tool` スパンと同じ値 | |
| `gen_ai.tool.call.id` | `tool_use_id` と同じ値。OpenTelemetry GenAI セマンティック規約 | |
| `success` | `true` または `false` | |
| `error` | 実行が失敗した場合のエラーカテゴリ文字列（`Error:ENOENT` や `ShellError` など）。ゲートが設定されている場合は、代わりに完全なエラーメッセージが含まれます | `OTEL_LOG_TOOL_DETAILS` |
| `error_class` | 識別子形式のエラーカテゴリ。英字、数字、アンダースコア以外の文字は `_` に置き換えられます（`Error_ENOENT` や `ShellError` など）。`error` に完全なメッセージが含まれる場合でもカテゴリを保持します。Claude Code v2.1.268 以降が必要です | |

**`claude_code.hook`**

このスパンは詳細ベータトレースが有効な場合にのみ表示されます。詳細ベータトレースには `ENABLE_BETA_TRACING_DETAILED=1` と `BETA_TRACING_ENDPOINT` が必要で、この組み合わせは[ログとトレースの送信先も変更します](https://code.claude.com/docs/ja/env-vars.md#variables)。この組み合わせは、シェル、ユーザー設定、または管理設定で設定してください。どちらの変数も[プロジェクト設定とローカル設定](https://code.claude.com/docs/ja/settings-reference.md#variables-claude-code-ignores-in-env)では無視されます。`CLAUDE_CODE_ENHANCED_TELEMETRY_BETA` だけではこのスパンは生成されません。

対話型 CLI セッションでは、詳細ベータトレースには、組織がこの機能の許可リストに登録されていることも必要です。Agent SDK および非対話型の `-p` セッションでは、許可リストへの登録は不要です。

> [!WARNING]
>
> `ENABLE_BETA_TRACING_DETAILED` はデバッグ目的でのみ設定し、本番環境では設定しないでください。詳細ベータトレースはエクスポート量が多く、その[コンテンツ属性](#new-context-gates)は安定したスパンスキーマには含まれません。

| 属性 | 説明 | ゲート |
| - | - | - |
| `hook_event` | フックイベントの種類（`PreToolUse` など） | |
| `hook_name` | 完全なフック名（`PreToolUse:Write` など） | |
| `num_hooks` | 実行された一致するフックコマンドの数 | |
| `hook_definitions` | JSON シリアライズされたフック設定 | `OTEL_LOG_TOOL_DETAILS` |
| `duration_ms` | 一致するすべてのフックの実時間 | |
| `num_success` | 正常に完了したフックの数 | |
| `num_blocking` | ブロックの決定を返したフックの数 | |
| `num_non_blocking_error` | ブロックせずに失敗したフックの数 | |
| `num_cancelled` | 完了前にキャンセルされたフックの数 | |

**詳細ベータトレースでのコンテンツ属性**

> [!NOTE]
>
> `new_context`、`system_reminders`、`system_prompt_preview`、`user_system_prompt`、`tool_input`、`response.model_output` など、コンテンツを保持する追加の属性は、詳細ベータトレースが有効な場合にのみ出力されます。これらは安定したスパンスキーマには含まれません。

これらの属性は以下のスパンに付与され、`ゲート`は詳細ベータトレースに加えて属性に必要な変数を示します。コンテンツ上限（デフォルトで 60 KB）を超える値は切り詰められます。

| 属性 | スパン | 説明 | ゲート |
| - | - | - | - |
| `new_context` | `claude_code.interaction` | ユーザープロンプト | `OTEL_LOG_USER_PROMPTS` |
| `new_context` | `claude_code.llm_request` | リクエストとともに送信された新しいユーザーメッセージとツール結果 | `OTEL_LOG_USER_PROMPTS` |
| `system_reminders` | `claude_code.llm_request` | リクエストの新しいメッセージに含まれる[システムリマインダー](https://code.claude.com/docs/ja/glossary.md#system-reminder)のテキスト | `OTEL_LOG_USER_PROMPTS` |
| `system_prompt_preview` | `claude_code.llm_request` | リクエストとともに送信された完全なシステムプロンプトの最初の 500 文字 | `OTEL_LOG_USER_PROMPTS` |
| `user_system_prompt` | `claude_code.llm_request` | `systemPrompt` SDK オプションまたは `--system-prompt` フラグと `--append-system-prompt` フラグで指定したシステムプロンプトのテキストのみ。リクエストごとではなくセッションごとに 1 回出力されます | `OTEL_LOG_USER_PROMPTS` |
| `response.model_output` | `claude_code.llm_request` | リクエストに対するモデルの応答のテキスト | `OTEL_LOG_USER_PROMPTS` |
| `new_context` | `claude_code.tool` | ツール呼び出しの結果。[Code Mode](https://code.claude.com/docs/ja/code-mode.md#trace-calls-from-code) のコードを実行してその出力を返すツールである `REPL` と `Poll` では付与されません | `OTEL_LOG_TOOL_CONTENT` |
| `tool_input` | `claude_code.tool` | ツール呼び出しのシリアライズされた入力 | `OTEL_LOG_TOOL_DETAILS` |

詳細ベータトレースで `OTEL_LOG_USER_PROMPTS=1` を設定している場合、Claude Code は完全なシステムプロンプトを保持する `claude_code.system_prompt` イベントも出力します。このシステムプロンプトはコンテンツ上限で切り詰められます。このイベントは、セッションが個々の異なるシステムプロンプトを初めて送信したときに届き、コンテキスト圧縮の後にも再度届きます。

### 動的ヘッダー

動的な認証を必要とするエンタープライズ環境では、ヘッダーを動的に生成するスクリプトを設定できます。動的ヘッダーは `http/protobuf` および `http/json` プロトコルにのみ適用されます。`grpc` プロトコルでは、Claude Code は静的なヘッダー変数である `OTEL_EXPORTER_OTLP_HEADERS` とそのシグナルごとのバリアントのみを使用します。

#### 設定

`.claude/settings.json` に以下を追加し、パスを独自のスクリプトに置き換えます。

```json theme={null}
{
  "otelHeadersHelper": "/path/to/generate-otel-headers.sh"
}
```

`otelHeadersHelper` キーには、実行可能ファイルの絶対パス、または引数付きのシェルコマンドラインを設定します。Windows では、スペースを含むパスは JSON 値内で引用符で囲んでください。

#### スクリプトの要件

スクリプトは、HTTP ヘッダーを表す文字列のキーと値のペアを含む有効な JSON を出力する必要があります。

```bash theme={null}
#!/bin/bash
# Example: Multiple headers
echo "{\"Authorization\": \"Bearer $(get-token.sh)\", \"X-API-Key\": \"$(get-api-key.sh)\"}"
```

ヘルパーが失敗するか、これらの要件を満たさない出力を表示した場合、エクスポートは失敗し、ヘルパーが再び動作するまでテレメトリバックエンドはそのセッションから何も受信しません。Claude Code は次の場所で失敗を報告します。

* 対話型セッションでの警告通知 [`otelHeadersHelper failed; telemetry is not being exported`](https://code.claude.com/docs/ja/errors#otelheadershelper-failed)。ヘルパーが最初に失敗したときに、セッションごとに 1 回表示されます
* `/status` の出力
* [`--debug`](https://code.claude.com/docs/ja/cli-reference#cli-flags) 付きで実行した場合、またはセッション内で `/debug` を実行した後のデバッグログ
* `-p` で開始した非対話型セッションでの stderr

#### 更新の動作

ヘッダーヘルパースクリプトは、トークンの更新をサポートするために、起動時とその後定期的に実行されます。デフォルトでは、スクリプトは 29 分ごとに実行されます。間隔は `CLAUDE_CODE_OTEL_HEADERS_HELPER_DEBOUNCE_MS` 環境変数でカスタマイズできます。

### 複数チームの組織のサポート

複数のチームや部門を持つ組織は、`OTEL_RESOURCE_ATTRIBUTES` 環境変数を使用してカスタム属性を追加し、異なるグループを区別できます。

```bash theme={null}
# Add custom attributes for team identification
export OTEL_RESOURCE_ATTRIBUTES="department=engineering,team.id=platform,cost_center=eng-123"
```

これらのカスタム属性はすべてのメトリクスとイベントに含まれるため、次のことが可能になります。

* チームまたは部門でメトリクスをフィルタリングする
* コストセンターごとにコストを追跡する
* チーム固有のダッシュボードを作成する
* 特定のチーム向けのアラートを設定する

Claude Code は、これらの値を OTLP リソースブロックで送信するだけでなく、すべてのメトリクスのデータポイントとイベントレコードに属性として付与します。ほとんどのメトリクスバックエンドはデータポイントの属性をクエリ可能なラベルとして公開するため、カスタムキーでメトリクスを直接グループ化およびフィルタリングできます。`vcs.*` [リポジトリ属性](#repository-attributes)を除き、カスタムキーが `user.id` や `session.id` などの[標準属性](#standard-attributes)を上書きすることはありません。キーが衝突した場合、Claude Code は組み込みの値を保持します。

各カスタムキーはすべてのメトリクス系列のラベルになるため、カーディナリティの高い値はメトリクスバックエンドのストレージコストを増加させます。カスタム属性をリソースブロックでのみ送信し、データポイントのラベルから除外するには、`OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES=false` を設定します。[メトリクスのカーディナリティ制御](#metrics-cardinality-control)を参照してください。

> [!WARNING]
>
> `OTEL_RESOURCE_ATTRIBUTES` 環境変数は、厳密なフォーマット要件を持つカンマ区切りの key=value ペアを使用します。
>
> * **スペース不可**: 値にスペースを含めることはできません。たとえば、`user.organizationName=My Company` は無効です
> * **フォーマット**: カンマ区切りの key=value ペアである必要があります: `key1=value1,key2=value2`
> * **使用可能な文字**: 制御文字、空白、二重引用符、カンマ、セミコロン、バックスラッシュを除く US-ASCII 文字のみ
> * **特殊文字**: 使用可能な範囲外の文字はパーセントエンコードする必要があり、値の中の `=` は `%3D` と記述する必要があります
>
> スペースが必要な値には、代わりにアンダースコアまたはキャメルケースを使用してください。以下の例では、それぞれの形式で `org.name` を設定しています。
>
> ```bash theme={null}
> export OTEL_RESOURCE_ATTRIBUTES="org.name=Johns_Organization"
> export OTEL_RESOURCE_ATTRIBUTES="org.name=JohnsOrganization"
> ```
>
> 除外された文字に限らず、任意の文字をパーセントエンコードできます。この例では、スペースとアポストロフィの両方をエンコードしています。
>
> ```bash theme={null}
> export OTEL_RESOURCE_ATTRIBUTES="org.name=John%27s%20Organization"
> ```
>
> 値を引用符で囲んでもスペースはエスケープされません。

### Desktop SSH セッションにテレメトリを関連付ける

[Desktop SSH セッション](https://code.claude.com/docs/ja/desktop.md#ssh-sessions)がどのリモートマシンで実行されたかを確認するには、[`OTEL_RESOURCE_INCLUDE_HOST=1`](#identify-the-machine-a-session-ran-on) を設定するか、[カスタム属性で各マシンに名前を付けます](#name-each-remote-machine-in-a-custom-attribute)。メトリクスのデータポイントに名前が必要な場合は、カスタム属性を選択してください。`OTEL_RESOURCE_INCLUDE_HOST=1` では、`host.name` はリソースブロックにのみ表示されます。

`OTEL_RESOURCE_INCLUDE_HOST` は、リモートマシン上の、[セッションが読み取る管理設定ファイル](https://code.claude.com/docs/ja/desktop.md#managed-settings)内でテレメトリをオンにする `env` ブロックで設定します。[セッションが実行する Claude Code のコピー](https://code.claude.com/docs/ja/desktop.md#files-and-processes-on-the-remote-machine)は v2.1.326 以降である必要があります。`host.name` と `host.id` が届かない場合は、[ホスト属性が見つからない場合のトラブルシューティング](#troubleshoot-missing-host-attributes)を参照してください。

#### カスタム属性で各リモートマシンに名前を付ける

各リモートマシンで、[セッションが読み取る管理設定ファイル](https://code.claude.com/docs/ja/desktop.md#managed-settings)内の、テレメトリをオンにする `env` ブロックに [`OTEL_RESOURCE_ATTRIBUTES`](#multi-team-organization-support) を追加します。名前は各マシンのファイルに直接書き込んでください。Claude Code は値を展開しないため、`host.name=$(hostname)` はその文字列のまま届きます。

次の例では、マシンに `build-7` という名前を付けています。

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://collector.example.com:4317",
    "OTEL_RESOURCE_ATTRIBUTES": "host.name=build-7"
  }
}
```

`host.name` はリソースブロックに含まれて届き、デフォルトではメトリクスのデータポイントとイベントにも含まれます。Desktop SSH セッションとそのマシン上の CLI の両方がこれを送信します。データポイントに含めないようにするには、[複数チームの組織のサポート](#multi-team-organization-support)を参照してください。

`OTEL_RESOURCE_ATTRIBUTES` で設定した名前が届かない場合は、次のいずれかの原因を確認してください。

* **Desktop を実行しているコンピューターで設定した**: Desktop は、そこで設定した値を SSH セッションに渡しません
* **`/etc/profile` など、ログインシェルのみが読み取るファイルでエクスポートした**: ログインシェルから `claude` を実行した場合は名前が届きますが、Desktop SSH セッションでは届きません。Desktop はログインシェル経由で Claude Code を起動しません。代わりに、リモートマシン上の[管理設定ファイル](https://code.claude.com/docs/ja/desktop.md#managed-settings)の `env` で変数を設定してください。
* **値の中にスペースが含まれている**: この場合、Claude Code は `host.name` をイベントやデータポイントに含めないことがあります。どの値にスペースが含まれているかを確認するには、リモートマシン上のセッションで `/status` を実行してください。[値からスペースを取り除いてください](#multi-team-organization-support)。
* **他の何かがすでにこの変数を設定している**: デスクトップアプリが開始するセッションでは、起動環境ですでに設定されている変数が[設定ファイルより優先されます](https://code.claude.com/docs/ja/settings-reference.md#how-env-values-interact-with-your-shell)。[デバッグログ](https://code.claude.com/docs/ja/debug-your-config.md)で、無視された変数の名前を確認できる場合があります。サードパーティの Desktop デプロイが、提供する環境で [OTLP エンドポイントを指定している](#how-managed-settings-lock-the-otlp-destination)場合、その環境には Desktop 独自の `OTEL_RESOURCE_ATTRIBUTES` が含まれます。

### 設定例

`claude` を実行する前に、これらの環境変数を設定してください。以下の各シナリオは完全な設定を示しており、各変数は[共通の設定変数](#common-configuration-variables)で説明しています。設定が反映されたことを確認するには、セッションを開始した後にバックエンドで `claude_code.session.count` メトリクスを確認してください。ログのみの検証方法と、何も届かない場合の確認事項については[クイックスタート](#quick-start)で説明しています。

エクスポート間隔 1 秒でのコンソールデバッグの場合:

```bash theme={null}
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=console
export OTEL_METRIC_EXPORT_INTERVAL=1000
```

gRPC 経由の OTLP の場合:

```bash theme={null}
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
```

`http://localhost:9464/metrics` からスクレイプする Prometheus の場合:

```bash theme={null}
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=prometheus
```

[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#pass-through-session-child-metrics)では、セッションがポート 9464 をバインドするのは、ランナーのキャパシティがデフォルトの 1 の場合のみです。キャパシティがそれより大きい場合、ランナーは代わりにセッションのカウンターとゲージを自身の `/metrics` エンドポイントで再公開します。

メトリクスを複数のエクスポーターに送信するには:

```bash theme={null}
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=console,otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=http/json
```

メトリクスとログを異なるエンドポイントまたはバックエンドに送信するには:

```bash theme={null}
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_METRICS_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://metrics.example.com:4318/v1/metrics
export OTEL_EXPORTER_OTLP_LOGS_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://logs.example.com:4317
```

イベントやログなしでメトリクスのみをエクスポートするには:

```bash theme={null}
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
```

メトリクスなしでイベントとログのみをエクスポートするには:

```bash theme={null}
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_LOGS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
```

## クラウドセッションと Claude Tag からのテレメトリ

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)（[Claude Tag](https://claude.com/docs/claude-tag/overview) チャネルセッションを含む）は、ユーザーのデバイス上ではなく [クラウド環境](https://code.claude.com/docs/ja/cloud-environments.md) で実行されるため、これらのデバイス上の管理設定ファイルまたはシェルプロファイルではテレメトリを設定できません。Anthropic ホスト環境のセッションの場合、このセクションではテレメトリ変数を設定する場所、コレクターを環境から到達可能にする方法、およびエクスポートされたデータでクラウドセッションと Claude Tag セッションを区別する方法について説明します。

これらのセッションからテレメトリをエクスポートするには、[管理者設定](#administrator-configuration) の例と同じキーを使用して、`CLAUDE_CODE_ENABLE_TELEMETRY` と `OTEL_*` 変数を次の 2 つの場所のいずれかに設定します。

* **サーバー管理設定**: 組織の [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) の `env` ブロックに追加します。Claude Code は [サーバー管理設定が適用される](https://code.claude.com/docs/ja/model-config.md#surface-coverage) 場所（ユーザーのマシンと Claude Tag チャネルセッション以外のクラウドセッションを含む）で起動時にこれらの設定を取得します。Claude Tag セッションはサーバー管理設定を受け取らないため、このルートではそれらを設定できません。
* **環境の変数**: クラウド環境の [環境変数](https://code.claude.com/docs/ja/cloud-environments.md#set-environment-variables) に追加して、その環境で実行されるセッションのみを設定します。これは Claude Tag セッションに到達するルートです。

環境を使用する誰もがその変数を読み取ることができるため、`OTEL_EXPORTER_OTLP_HEADERS` のコレクタートークンなどの認証情報をそこに配置しないでください。環境の [ネットワークシークレット](https://code.claude.com/docs/ja/cloud-environments.md#add-network-secrets) も役に立ちません。Claude Code 独自のテレメトリエクスポートは、[シークレットを取得しないリクエスト](https://code.claude.com/docs/ja/cloud-environments.md#requests-that-never-get-the-credential) の 1 つだからです。コレクターが認証情報を必要とする場合は、代わりにサーバー管理設定を通じてエクスポート全体を設定してください。認証情報をそこに設定すると、[Claude Code は管理設定外で設定されたエンドポイント変数を削除します](#how-managed-settings-lock-the-otlp-destination)。

クラウドセッションのテレメトリを設定する際は、これらの制約を念頭に置いてください。

* **セッションがコレクターに到達できるようにする**: Claude Code はセッションのネットワークを通じてエクスポートを送信するため、`OTEL_EXPORTER_OTLP_ENDPOINT` のホストに到達できるかどうかは、環境の [ネットワークアクセスレベル](https://code.claude.com/docs/ja/cloud-environments.md#access-levels) によって異なります。セッションが選択したレベルでコレクターのドメインに到達できない場合は、[ドメインを環境のアローリストに追加してください](https://code.claude.com/docs/ja/cloud-environments.md#allow-specific-domains)。サーバー管理設定はドメインを環境のネットワークアローリストに追加しないためです。
* **Claude Tag チャネル**: 組織のデフォルトとして設定されている、またはチャネルにピン留めされている [共有環境](https://code.claude.com/docs/ja/cloud-environments.md#organization-shared-environments) で、許可リストと環境変数の変更を行ってください。
* **許可リストを変更した後は新しいセッションを開始する**: テレメトリエクスポートは、すでに実行中のセッションでは [許可リストの変更](https://code.claude.com/docs/ja/cloud-environments.md#network-access) を反映しません。Claude Tag チャネルでは、[`@Claude !restart`](https://claude.com/docs/claude-tag/users/commands#restart-a-stuck-or-wrong-context-session) を送信してください。
* **Cowork は個別に設定されます**: [サーフェスカバレッジテーブル](https://code.claude.com/docs/ja/model-config.md#surface-coverage) に示されているように、Cowork セッションはサーバー管理設定を受け取らないため、サーバー管理 `env` ブロックはそれらのテレメトリを設定しません。

### クラウドセッションにテレメトリを属性付けする

デフォルトでは、クラウドセッションからのメトリクスとイベントは、`session.id`、`ccr.session.id`、`organization.id` を含む [標準属性](#standard-attributes) を含むため、追加の設定なしでセッションまたは組織でフィルタリングできます。`ccr.session.id` の値はセッションの `CLAUDE_CODE_REMOTE_SESSION_ID` です。これをセッションのトランスクリプト URL に変換するには、[出力をセッションにリンク戻す](https://code.claude.com/docs/ja/cloud-environments.md#link-output-back-to-the-session) を参照してください。

クラウドセッションを区別するには、`session.id` ではなく `ccr.session.id` でグループ化またはフィルタリングしてください。

テレメトリをより詳細に属性付けするには、これらのオプションを使用します。

* **Claude Tag セッションを識別する**: [メトリクスカーディナリティ制御](#metrics-cardinality-control) で説明されているように、`OTEL_METRICS_INCLUDE_ENTRYPOINT=true` を設定します。メトリクスとイベントは `app.entrypoint` を含むようになり、Claude Tag セッションの値は `claude-in-slack` です。
* **カスタム属性を追加する**: これらのセッションの他の `OTEL_*` 変数を設定する場所と同じ場所に [`OTEL_RESOURCE_ATTRIBUTES`](#multi-team-organization-support) を設定します。代わりに環境の [セットアップスクリプト](https://code.claude.com/docs/ja/cloud-environments.md#setup-scripts) でそれを `export` する場合、値は Claude Code に到達しません。セットアップスクリプトは Claude Code が起動する前に実行される別の Bash スクリプトであり、それがエクスポートする変数はそれで終わります。

Claude Tag チャネルセッションでは、Claude はメンバーではなく組織の [共有 ID](https://code.claude.com/docs/ja/cloud-environments.md#set-the-environment-a-claude-tag-channel-uses) として機能するため、`user.*` 属性に依存して Claude にタグを付けたユーザーを識別しないでください。

## 利用可能なメトリクスとイベント

### 標準属性

すべてのメトリクスとイベントは、次の標準属性を共有します。

| 属性 | 説明 | 制御方法 |
| - | - | - |
| `session.id` | Claude Code 自身のセッション ID。`/clear` で置き換えられます | `OTEL_METRICS_INCLUDE_SESSION_ID`（デフォルト: true） |
| `ccr.session.id` | [クラウド環境](https://code.claude.com/docs/ja/cloud-environments.md)で実行されるセッションにおけるクラウドセッション識別子で、`CLAUDE_CODE_REMOTE_SESSION_ID` の値 | `OTEL_METRICS_INCLUDE_SESSION_ID`（デフォルト: true） |
| `app.version` | 現在の Claude Code バージョン | `OTEL_METRICS_INCLUDE_VERSION`（デフォルト: false） |
| `app.entrypoint` | セッションの起動方法。`cli`、`sdk-cli`、`sdk-ts`、`sdk-py`、`claude-vscode`、クラウド外の Claude Desktop の Code タブセッションの場合は `claude-desktop`、[サードパーティデプロイ](https://claude.com/docs/third-party/claude-desktop/overview)上の同じセッションの場合は `claude-desktop-3p`、Claude Tag セッションの場合は `claude-in-slack` などがあります。クラウドセッションの値には `remote` のほか、Claude Desktop またはモバイルアプリから開始したセッションの場合の `remote_desktop` と `remote_mobile` があります | `OTEL_METRICS_INCLUDE_ENTRYPOINT`（デフォルト: false） |
| `organization.id` | 組織の UUID（認証済みの場合） | 利用可能な場合は常に含まれます |
| `user.account_uuid` | アカウントの UUID（認証済みの場合） | `OTEL_METRICS_INCLUDE_ACCOUNT_UUID`（デフォルト: true） |
| `user.account_id` | Anthropic の管理 API と一致するタグ付き形式のアカウント ID（認証済みの場合）。例: `user_01BWBeN28...` | `OTEL_METRICS_INCLUDE_ACCOUNT_UUID`（デフォルト: true） |
| `user.id` | 初回実行時に生成され、`~/.claude.json` に保存されるランダムな匿名識別子。個人情報は含まれず、Claude アカウントから派生したものでもありません。このファイルを削除すると、次回実行時に無関係な新しい値が生成されます。 | 常に含まれます |
| `user.email` | ユーザーのメールアドレス。サインイン情報から、または[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)ではセッション自体の認証情報から取得されます | 利用可能な場合は常に含まれます |
| `terminal.type` | ターミナルの種類。例: `iTerm.app`、`vscode`、`cursor`、`tmux` | 検出された場合は常に含まれます |
| `OTEL_RESOURCE_ATTRIBUTES` のキー | ユーザーが設定したカスタム属性。例: `department` や `team.id`。[複数チームの組織のサポート](#multi-team-organization-support)を参照してください | `OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES`（デフォルト: true） |
| `vcs.repository.url.full`、`vcs.owner.name`、`vcs.repository.name`、`vcs.provider.name` | セッションのリポジトリの識別情報。`origin` リモートから導出されます。[リポジトリ属性](#repository-attributes)を参照してください | `OTEL_METRICS_INCLUDE_REPOSITORY`（デフォルト: false）。Claude Code v2.1.269 以降が必要です |

`/login` を通じて [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) にサインインしたセッションでは、CLI はエクスポートに認証済みの識別情報を付与します。`user.id` は IdP のサブジェクト、`user.email` はサインインしたメールアドレス、`user.groups` はカンマ区切りの文字列で IdP のグループメンバーシップを保持します。各エクスポートには `identity.source: gateway-oidc` も含まれます。ゲートウェイの識別情報は最後に適用されるため、これらのセッションでは `OTEL_RESOURCE_ATTRIBUTES` で設定された `user.*` および `identity.*` キーは無視されます。

> [!NOTE]
>
> 開発者がサインインする前に Claude Code が記録したイベントには、ゲートウェイの識別情報は含まれません。Claude Code がゲートウェイからサインアウトした状態でセッションを開いた場合（たとえば[ゲートウェイがサインインを終了](https://code.claude.com/docs/ja/errors.md#cloud-gateway-session-expired)した後など）、サインイン前に記録された起動イベントには匿名の `user.id` が含まれ、`identity.source` は含まれません。これには [`managed_settings_resolved`](#managed-settings-resolved-event)、[`plugin_loaded`](#plugin-loaded-event)、[`mcp_server_connection`](#mcp-server-connection-event) が含まれます。

ゲートウェイを介して接続する Claude Desktop および Cowork セッションの識別属性については、[ゲートウェイの `telemetry` リファレンス](https://code.claude.com/docs/ja/claude-apps-gateway-config#telemetry)を参照してください。

イベントには、さらに次の属性が含まれます。これらはカーディナリティが無制限になるため、メトリクスには付与されません。

* `prompt.id`: ユーザープロンプトと、次のプロンプトまでに続くすべてのイベントを関連付ける UUID。[イベント相関属性](#event-correlation-attributes)を参照してください。
* `workspace.host_paths`: デスクトップアプリで選択されたホストのワークスペースディレクトリ（文字列配列）
* `workflow.run_id`: [Workflow](https://code.claude.com/docs/ja/workflows.md) ツールの実行に属するエージェントが発行する API イベントおよびツールイベントに付与される、`wf_` プレフィックス付きの実行識別子。1 つの `workflow.run_id` でイベントをフィルタリングすると、その実行の API リクエストとツール結果を再構築できます。この識別子は、ワークフロースクリプトが生成するエージェントと、それらがさらに生成するエージェント（スキルの呼び出しなど）を対象とします。Workflow ツールの結果で報告される実行識別子と一致します。
* `workflow.name`: ワークフローの名前（スクリプトの `meta.name`）。`workflow.run_id` とともに発行されます。変更されていない組み込みスクリプトを実行した場合、組み込みワークフロー名はそのまま表示されます。ユーザーが作成した名前（組み込みスクリプトを編集したコピーを含む）は、`OTEL_LOG_TOOL_DETAILS=1` が設定されていない限り `custom` に置き換えられます。
* `agent_id`: イベントを発生させた[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)の識別子。例: `a3f2c1b4d5e6f7a80`。これを含むイベントには、サブエージェントの API イベントとツールイベント、その [`assistant_response`](#assistant-response-event) イベント、および完了したサブエージェントの [`subagent_completed`](#subagent-completed-event) があります。メインセッションおよび[インプロセスのチームメイト](https://code.claude.com/docs/ja/agent-teams.md#choose-a-display-mode)のイベントには含まれません。サブエージェントの[スパンの `agent_id`](#span-attributes) は同じ値か、`acompact-3f2c1b4d5e6f7a80` のように先頭の `a` の後にラベルを追加した値です。Claude Code v2.1.310 以降が必要です
* `parent_agent_id`: イベントを発生させたサブエージェントを生成した、または最後に再開したエージェントの `agent_id`。そのエージェントがメインセッションである場合は含まれません。Claude Code v2.1.310 以降が必要です

#### リポジトリ属性

`OTEL_METRICS_INCLUDE_REPOSITORY=true` を設定すると、メトリクスとイベントにセッションのリポジトリの識別情報がタグ付けされ、共有コレクターでリポジトリごとに使用量を集計できるようになります。Claude Code v2.1.269 以降が必要です。

Claude Code は、セッションごとに 1 回、リポジトリの `origin` リモートからこれらの属性を導出します。GitHub、GitLab、Bitbucket Cloud のように、リポジトリの HTTPS リモートと SSH リモートが同じホストと同じパスを示す場合、どちらからも同一の値が得られます。

| 属性 | 値 |
| - | - |
| `vcs.repository.url.full` | `.git` を除いたリポジトリのブラウザ URL。例: `https://github.com/example-org/example-repo` |
| `vcs.owner.name` | オーナーまたはグループのパス。例: `example-org`。リモートパスのセグメントが 1 つの場合は省略されます |
| `vcs.repository.name` | リポジトリ名のみ。例: `example-repo` |
| `vcs.provider.name` | Claude Code がリモートのホストまたは URL の形式を `github`、`gitlab`、`bitbucket`、`gitea` のいずれかのプロバイダーとして認識した場合はその値。それ以外の場合は省略されます |

値は小文字に変換され、リモート URL に含まれる認証情報、クエリ文字列、フラグメントが値に含まれることはありません。セッションに `origin` リモートがない場合、リモートが URL 形式でない場合、またはセッションを囲む唯一のリポジトリがホームディレクトリである場合、これらの属性は省略されます。

[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)でこれらの属性を取得するには、その[クラウド環境](https://code.claude.com/docs/ja/cloud-environments.md#set-environment-variables)で `OTEL_METRICS_INCLUDE_REPOSITORY` を含むテレメトリ変数を設定してください。また、環境の[ネットワークアクセス](https://code.claude.com/docs/ja/cloud-environments.md#network-access)でコレクターのドメインを許可してください。

[`OTEL_RESOURCE_ATTRIBUTES`](#multi-team-organization-support) で宣言した `vcs.*` キーは、そのキーの導出値を置き換えます。`vcs.repository.url.full` を宣言した場合、Claude Code はリモートを読み取らず、宣言したキーのみを報告します。

1 つのリポジトリの HTTPS クローンと SSH クローンで異なる値が報告される場合（たとえば、HTTPS クローン URL に SSH URL にはないパスプレフィックスが含まれるセルフホスト環境など）は、報告したい他のすべての `vcs.*` キーとともに `vcs.repository.url.full` を `OTEL_RESOURCE_ATTRIBUTES` で宣言してください。これにより、すべてのクローンが宣言した識別情報を報告します。

これらの属性は自身のエクスポーターにのみ送信されます。Anthropic のテレメトリはすべての `vcs.*` キーを破棄します。

### メトリクス

Claude Code は次のメトリクスをエクスポートします。単位の列は、各メトリクスに付与される OpenTelemetry の単位文字列を示します。カウントメトリクスには単位はありません。

| メトリクス名 | 説明 | 単位 |
| - | - | - |
| `claude_code.session.count` | 開始されたセッションの数 | なし |
| `claude_code.lines_of_code.count` | 変更されたコードの行数 | なし |
| `claude_code.pull_request.count` | 作成されたプルリクエストの数 | なし |
| `claude_code.commit.count` | 作成された git コミットの数 | なし |
| `claude_code.cost.usage` | Claude Code セッションのコスト | USD |
| `claude_code.token.usage` | 使用されたトークン数 | tokens |
| `claude_code.code_edit_tool.decision` | コード編集ツールの権限の決定の数 | なし |
| `claude_code.active_time.total` | 合計アクティブ時間 | s |

`OTEL_METRICS_EXPORTER` に指定されたエクスポーターが `prometheus` のみの場合、スクレイプが有効な Prometheus テキスト形式を保てるよう、Claude Code はエクスポートされるメトリクスから `USD`、`tokens`、`s` の単位を省略します。メトリクス名は変わらず、`otlp,prometheus` のようにエクスポーターを組み合わせた設定では単位が維持されます。

### メトリクスの詳細

各メトリクスには、上記の標準属性が含まれます。コンテキスト固有の追加属性を持つメトリクスについては、以下に記載します。

#### セッションカウンター

各セッションの開始時にインクリメントされます。人数を数える場合は、[使用状況の監視](#usage-monitoring)を参照してください。

**属性**:

* すべての[標準属性](#standard-attributes)
* `start_type`: セッションの開始方法。`"fresh"`、`"resume"`、`"continue"`、`"agents_view"` のいずれかです。`"agents_view"` の値は `claude agents` ダッシュボードプロセスを示します。これは会話セッションではなく、ユーザーが起動するローカル UI です。ダッシュボードで UI プロセスの起動と会話セッションを区別するには、この値でフィルタリングしてください。

#### コード行数カウンター

コードが追加または削除されたときにインクリメントされます。

**属性**:

* すべての[標準属性](#standard-attributes)
* `type`: （`"added"`、`"removed"`）
* `model`: 変更を行ったモデルのモデル識別子（例: "claude-sonnet-5"）

#### プルリクエストカウンター

Claude Code がシェルコマンドまたは MCP ツールを通じてプルリクエストまたはマージリクエストを作成したときにインクリメントされます。

**属性**:

* すべての[標準属性](#standard-attributes)

#### コミットカウンター

Claude Code を介して git コミットを作成したときにインクリメントされます。

**属性**:

* すべての[標準属性](#standard-attributes)

#### コストカウンター

各 API リクエストの後にインクリメントされます。

`agent.name`、`skill.name`、`plugin.name`、`mcp_server.name`、`mcp_tool.name` の各属性は、デフォルトで一部の名前を `"custom"` または `"third-party"` のプレースホルダーに置き換えます。`OTEL_LOG_TOOL_DETAILS=1` を設定すると、代わりに実際の名前が含まれます。v2.1.273 より前は、`OTEL_LOG_TOOL_DETAILS=1` が設定されていても、コストカウンターとトークンカウンター、および `api_request`、`api_error`、`api_refusal` イベントには置き換え後の値が含まれていました。

**属性**:

* すべての[標準属性](#standard-attributes)
* `model`: モデル識別子（例: "claude-sonnet-5"）
* `query_source`: リクエストを発行したサブシステムのカテゴリ。`"main"`、`"subagent"`、`"auxiliary"`、`"plugin_model_complete"`、`"plugin_model_classify"` のいずれかです。最後の 2 つは、[mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) が `$.model.complete` または `$.model.classify` で行うリクエストを示します。Claude Code は v2.1.324 からこれらのリクエストをカウントするため、アップグレード後に合計値が段階的に増加する場合があります。
* `speed`: リクエストで fast mode が使用された場合は `"fast"`。それ以外の場合は含まれません
* `effort`: リクエストに適用された [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level): `"low"`、`"medium"`、`"high"`、`"xhigh"`、`"max"`。Claude Code が effort レベルを送信しない場合（たとえば effort をサポートしていないモデルの場合）は含まれません。
* `agent.name`: リクエストを発行したサブエージェントの種類。組み込みエージェント名と公式マーケットプレイスのプラグインのエージェントはそのまま表示されます。その他のユーザー定義のエージェント名は `"custom"` に置き換えられます。名前付きのサブエージェントの種類によって発行されたリクエストでない場合は含まれません。
* `skill.name`: リクエストでアクティブなスキル。Skill ツールまたは `/` コマンドによって設定されるか、生成されたサブエージェントによって継承されます。組み込み、バンドル、ユーザー定義、および公式マーケットプレイスのプラグインのスキル名はそのまま表示されます。サードパーティのプラグインのスキル名は `"third-party"` に置き換えられます。アクティブなスキルがない場合は含まれません。
* `plugin.name`: アクティブなスキルまたはサブエージェントがプラグインによって提供されている場合はそのプラグイン、または `$.model` 呼び出しでリクエストを行ったプラグイン。公式マーケットプレイスのプラグイン名はそのまま表示されます。サードパーティのプラグイン名は `"third-party"` に置き換えられます。その他のリクエストでは含まれません。
* `marketplace.name`: 所有するプラグインのインストール元のマーケットプレイス。`OTEL_LOG_TOOL_DETAILS=1` が設定されている場合でも、公式マーケットプレイスのプラグインの場合にのみ発行されます。それ以外の場合は含まれません。
* `mcp_server.name`: このリクエストが消費したツール結果の MCP サーバー。組み込み、claude.ai プロキシ経由、および公式レジストリのサーバー名はそのまま表示されます。ユーザーが設定したサーバー名は `"custom"` に置き換えられます。リクエストが MCP ツールの結果を消費しなかった場合は含まれません。v2.1.222 より前は、Claude Code はツール結果を消費したリクエストだけでなく、MCP ツール呼び出し後のすべてのリクエストにこの属性を設定していたため、これを集計するダッシュボードではアップグレード後に値が段階的に減少します。
  * v2.1.312 以降、Anthropic の公式マーケットプレイスのプラグインが宣言する固定 URL のリモートサーバーの名前も、`plugin_<plugin>_<server>` としてそのまま表示されます。プラグインのマーケットプレイスのコピーが Anthropic の登録済みソースから取得されたものでない場合（クラウドセッションでシードディレクトリからマウントされたものなど）、その名前は `"custom"` に置き換えられます。
* `mcp_tool.name`: このリクエストが結果を消費した MCP ツール。置き換えとバージョンの動作は `mcp_server.name` と同じですが、`mcp_server.name` が `plugin_<plugin>_<server>` の名前を示す場合に `"custom"` となることがある点が異なります。リクエストが MCP ツールの結果を消費しなかった場合は含まれません。

#### トークンカウンター

各 API リクエストの後にインクリメントされます。

**属性**:

* すべての[標準属性](#standard-attributes)
* `type`: （`"input"`、`"output"`、`"cacheRead"`、`"cacheCreation"`）。`"input"` タイプには、プロンプトキャッシュから読み取られたトークンやプロンプトキャッシュに書き込まれたトークンは含まれず、それらは `"cacheRead"` と `"cacheCreation"` でカウントされます。`"cacheCreation"` タイプは、5 分と 1 時間の[キャッシュ有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)のキャッシュ書き込みを合算してカウントします。
* `model`: モデル識別子（例: "claude-sonnet-5"）
* `query_source`: リクエストを発行したサブシステムのカテゴリ。値については[コストカウンター](#cost-counter)を参照してください。
* `speed`: リクエストで fast mode が使用された場合は `"fast"`。それ以外の場合は含まれません
* `effort`: リクエストに適用された [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)。詳細は[コストカウンター](#cost-counter)を参照してください。
* `agent.name`、`skill.name`、`plugin.name`、`marketplace.name`、`mcp_server.name`、`mcp_tool.name`: リクエストのスキル、プラグイン、エージェント、MCP の帰属情報。定義と置き換えの動作については[コストカウンター](#cost-counter)を参照してください。

#### コード編集ツールの決定カウンター

ユーザーが Edit、Write、または NotebookEdit ツールの使用を承認または拒否したときにインクリメントされます。

**属性**:

* すべての[標準属性](#standard-attributes)
* `tool_name`: ツール名（`"Edit"`、`"Write"`、`"NotebookEdit"`）
* `decision`: ユーザーの決定（`"accept"`、`"reject"`）
* `source`: 決定の発生元。`"config"`、`"hook"`、`"user_permanent"`、`"user_temporary"`、`"user_abort"`、`"user_reject"` のいずれかです。各値の意味については[ツール決定イベント](#tool-decision-event)を参照してください。
* `language`: 編集されたファイルのプログラミング言語。例: `"TypeScript"`、`"Python"`、`"JavaScript"`、`"Markdown"`。認識されないファイル拡張子の場合は `"unknown"` を返します。

#### アクティブ時間カウンター

アイドル時間を除き、Claude Code を実際にアクティブに使用した時間を追跡します。このメトリクスは、入力や応答の閲覧などのユーザー操作中、およびツールの実行や AI の応答生成などの CLI 処理中にインクリメントされます。

**属性**:

* すべての[標準属性](#standard-attributes)
* `type`: キーボード操作の場合は `"user"`、ツールの実行と AI の応答の場合は `"cli"`

### イベント

Claude Code は、OpenTelemetry のログ/イベントを介して次のイベントをエクスポートします（`OTEL_LOGS_EXPORTER` が設定されている場合）。

#### イベント相関属性

ユーザーがプロンプトを送信すると、Claude Code は複数の API 呼び出しを行い、複数のツールを実行することがあります。`prompt.id` 属性を使用すると、それらのすべてのイベントを、それらをトリガーした単一のプロンプトに関連付けることができます。

| 属性 | 説明 |
| - | - |
| `prompt.id` | 単一のユーザープロンプトの処理中に生成されたすべてのイベントを関連付ける UUID v4 識別子 |
| `event.sequence` | イベントを順序付けるための 0 から始まるカウンター。セッションごとではなく Claude Code プロセスごとにカウントされます |
| `message.uuid` | セッションのトランスクリプト（`~/.claude/projects/*/*.jsonl` ファイル）に保存されたメッセージの UUID。`assistant_response`、`api_response_body`、および `user_prompt` に含まれます。ただし、0 個または複数のメッセージを生成しうるコマンドのディスパッチでは含まれません。`api_response_body` と、[`tool_use_id` のない](#assistant-response-event) `assistant_response` イベントでは、これは応答の最後のトランスクリプトエントリであり、次のターンの `parentUuid` はここから連鎖します。`api_response_body` では Claude Code v2.1.274 以降が必要です |
| `request_id` | サーバーが割り当てた API リクエストの ID。`request-id` レスポンスヘッダーから読み取られます。例: `req_011...`。[Amazon Bedrock](https://code.claude.com/docs/ja/amazon-bedrock.md) のように `request-id` ヘッダーのないレスポンスでは、代わりに `x-amzn-requestid` ヘッダーから値を取得します。レスポンスにいずれかのヘッダーが含まれる場合、`api_request`、`api_error`、`api_refusal`、`assistant_response`、`api_response_body`、[`tool_result`](#tool-result-event)、[`tool_decision`](#tool-decision-event) に含まれます。`llm_request` トレーススパンの同じ属性と一致します。`x-amzn-requestid` からの取得には Claude Code v2.1.282 以降が必要です |
| `client_request_id` | `x-client-request-id` リクエストヘッダーとして送信される、クライアントが生成した UUID。ファーストパーティの API 接続では `api_request` と `api_error` に含まれます。サードパーティのプロバイダーバックエンドの場合、およびリクエストが非ストリーミングのフォールバックで再試行された場合は含まれません。リクエストとそのレスポンスを対応付け、サーバーの `request_id` が生成されなかったタイムアウトなどの失敗時にも利用できます。`llm_request` トレーススパンの同じ属性と一致します |

単一のプロンプトによってトリガーされたすべてのアクティビティをトレースするには、特定の `prompt.id` の値でイベントをフィルタリングします。これにより、そのプロンプトの処理中に発生した user\_prompt イベント、すべての api\_request イベント、およびすべての tool\_result イベントが返されます。

`event.sequence` は、Claude Code プロセスが起動するたびに 0 から始まり、そのプロセスが存続する間カウントアップします。新しい `session.id` を割り当てる `/clear` をまたいでもカウントが継続します。[フォークせずにセッションを再開](https://code.claude.com/docs/ja/how-claude-code-works.md#resume-or-fork-sessions)した場合、セッションは `session.id` を維持しますが、`event.sequence` の値は再開したプロセスから取得されます。そのため、1 つのセッション内で、後のイベントが前のイベントより小さい値を持ったり、同じ値が繰り返されたりすることがあります。セッションのイベントを順序付けるには、`event.timestamp` で並べ替え、タイムスタンプが同じイベントの順序付けに `event.sequence` を使用してください。

メッセージレベルで再構築するために、各イベントクラスには、セッションのトランスクリプトのフィールドと一致するキーが含まれます。トランスクリプトのエントリ形式は [Claude Code の内部仕様](https://code.claude.com/docs/ja/sessions.md#where-transcripts-are-stored)であり、バージョン間で変更されるため、これらのフィールドで結合するパイプラインはどのリリースでも動作しなくなる可能性があります。これらの結合は安定した契約ではなく、バージョン固有のものとして扱ってください。

* `user_prompt`、`assistant_response`、`api_response_body` の `message.uuid`
* API イベントの `request_id`。トランスクリプトのアシスタントエントリには `requestId` として保存されます
* `tool_result` と `tool_decision` イベント、ツールで送信されたメッセージの [`assistant_response`](#assistant-response-event) イベント、および[ターン終了](#safety-event)に関するものを除く `safety_event` イベントの `tool_use_id`

#### ユーザープロンプトイベント

プロンプトが送信されたときに記録されます。Claude Code が自動的に開始するターンも含まれます。

**イベント名**: `claude_code.user_prompt`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"user_prompt"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `prompt_length`: プロンプトの長さ
* `prompt`: プロンプトの内容。デフォルトでは秘匿化されます。含めるには `OTEL_LOG_USER_PROMPTS=1` を設定してください
* `prompt_text`: `prompt` と同じ値で、同じ条件で秘匿化されます。ドット付きの属性名をネストされたオブジェクトとして保存するバックエンドでは、`prompt.id` が `prompt` という名前のオブジェクト内の `id` として読み取られ、プロンプト文字列が失われる可能性があります。その場合は代わりに `prompt_text` を読み取ってください。Claude Code v2.1.287 以降が必要です
* `message.uuid`: 結果として生成されたユーザーメッセージの UUID で、保存されたトランスクリプトのエントリと一致します。0 個または複数のメッセージを生成する可能性があるコマンドのディスパッチには含まれません。
* `command_name`: プロンプトがコマンドを呼び出す場合のコマンド名。`compact` や `debug` などの組み込みおよびバンドルのコマンド名はそのまま発行されます。`reset` などのエイリアスは、正規の名前ではなく入力されたとおりに発行されます。カスタム、プラグイン、および MCP のコマンド名は、`OTEL_LOG_TOOL_DETAILS=1` が設定されていない限り `custom` または `mcp` にまとめられます
* `command_source`: コマンドが存在する場合のコマンドの発生元: `builtin`、`custom`、または `mcp`。プラグインが提供するコマンドは `custom` として報告されます

#### アシスタント応答イベント

`assistant_response` イベントには、API 応答のテキスト、または Claude がツールを呼び出してユーザーに書いたメッセージのいずれかが含まれます。どちらであるかは `tool_use_id` 属性で判別できます。

* **テキストの返信（`tool_use_id` なし）**: モデルからテキストコンテンツを返す各 API リクエストの後にログに記録されます。応答のテキストブロックのみが含まれ、思考ブロックとツール使用ブロックは除外されます。
* **ツールで送信されたメッセージ（`tool_use_id` あり）**: `response` には、`SendUserMessage` または Cowork の `mcp__cowork__send_user_message` の呼び出しが成功した場合のメッセージテキストが含まれます。Claude Code は、[`PostToolUse`](https://code.claude.com/docs/ja/hooks#posttooluse) フックが実行される前にこのイベントをログに記録します。Claude Code v2.1.332 以降が必要です。

`tool_use_id` 付きの `assistant_response` イベントは、`response` で説明しているように応答テキストを含めている場合にのみ受信されます。

**イベント名**: `claude_code.assistant_response`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"assistant_response"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `response_length`: 応答テキストの長さ（文字数）
* `response`: 応答テキスト。コンテンツの上限（デフォルトでは 60 KB）で切り詰められます。デフォルトでは `<REDACTED>` に秘匿化されます。含めるには `OTEL_LOG_ASSISTANT_RESPONSES=1` を設定してください。`OTEL_LOG_ASSISTANT_RESPONSES` が設定されていない場合は、代わりに `OTEL_LOG_USER_PROMPTS` によって制御されるため、プロンプトのログ記録をオンにしたまま応答を秘匿化しておくには `OTEL_LOG_ASSISTANT_RESPONSES=0` を設定してください
* `model`: モデル識別子（例: "claude-sonnet-5"）
* `request_id`: API リクエスト ID。[イベント相関属性](#event-correlation-attributes)で説明しています。`tool_use_id` のあるイベントでは、呼び出しを含んでいた API レスポンスの ID です。そのレスポンスにテキストも含まれる場合、両方の種類のイベントが同じ `request_id` を共有します
* `tool_use_id`: ツールで送信されたメッセージのイベントにのみ含まれます。呼び出しの[ツール結果イベント](#tool-result-event)と同じ値です
* `message.uuid`: トランスクリプトエントリの UUID。API 応答は、コンテンツブロックごとに 1 つのトランスクリプトエントリとして保存されます。テキストの返信の場合、これは最後のエントリであり、次のターンの `parentUuid` はここから連鎖します。`tool_use_id` のあるイベントの場合、これはツール呼び出しを保持するエントリです。
* `query_source`: リクエストを発行したサブシステム。例: `"repl_main_thread"`、`"compact"`、またはサブエージェント名

#### ツール結果イベント

ツールの実行が完了したときに記録されます。ツール呼び出しが拒否された場合は発行されません。拒否については[ツール決定イベント](#tool-decision-event)を参照してください。

**イベント名**: `claude_code.tool_result`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"tool_result"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `tool_name`: ツールの名前
* `tool_use_id`: このツール呼び出しの一意の識別子。フックに渡される `tool_use_id` と一致するため、OTel イベントとフックがキャプチャしたデータを関連付けることができます。
* `request_id`: このツール呼び出しを含んでいた API レスポンス、またはこの呼び出しを行った [Code Mode](https://code.claude.com/docs/ja/code-mode.md#monitor-code-mode-with-opentelemetry) のコードを含んでいた API レスポンスの [`request_id`](#event-correlation-attributes)。これを使用して、呼び出しをそのレスポンスの API イベントと結合します。そのレスポンスにリクエスト ID がなかった場合、または呼び出しやそのコードを含む API レスポンスがなかった場合は含まれません。Claude Code v2.1.310 以降が必要です
* `success`: `"true"` または `"false"`
* `duration_ms`: 実行時間（ミリ秒）
* `error_type`: ツールが失敗した場合のエラーカテゴリ文字列。例: `"Error:ENOENT"` や `"ShellError"`
* `error`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: ツールが失敗した場合の完全なエラーメッセージ
* `decision_type`: このイベントはツールの実行後にのみ発行されるため、常に `"accept"` です。拒否された呼び出しはツール結果を生成しません
* `decision_source`: 権限の決定の発生元。`"config"`、`"hook"`、`"user_permanent"`、`"user_temporary"` のいずれかです。各値の意味については[ツール決定イベント](#tool-decision-event)を参照してください。拒否専用のソースである `"user_abort"` と `"user_reject"` がこのイベントに表示されることはありません。
* `tool_input_size_bytes`: JSON シリアル化されたツール入力のサイズ（バイト）
* `tool_result_size_bytes`: ツール結果のサイズ（バイト）
* `mcp_server_scope`: MCP サーバーのスコープ識別子（MCP ツールの場合）
* `vcs.ref.head.revision`、`vcs.ref.head.name`、`vcs.ref.head.type`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: Bash または PowerShell ツールによって実行され成功した `git commit` のコミットの識別情報。`vcs.ref.head.revision` はコミット SHA、`vcs.ref.head.name` はコミットされたブランチ、`vcs.ref.head.type` は `branch` です。デタッチされた HEAD でコミットされた場合、名前と種類は省略されます。Claude Code v2.1.269 以降が必要です
* `tool_parameters`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: ツール固有のパラメーターを含む JSON 文字列。Claude Desktop の組み込みサーバーについては、Claude Desktop が所有するセッションでは、フラグがオフでも `mcp_server_name`/`mcp_tool_name` のペアが含まれます。これは[ツール決定イベント](#tool-decision-event)と同じ、ホストが定義する名前に対する例外です。パラメーターはツールによって異なります。
  * Bash ツールの場合: `bash_command`、`full_command`、`timeout`、`description`、`dangerouslyDisableSandbox` が含まれ、`git commit` コマンドが成功した場合は `git_commit_id` と `git_branch` も含まれます。`git_commit_id` は、コミットがセッションの作業ディレクトリの HEAD である場合は完全なコミット SHA、それ以外の場合は git の短縮 SHA です。`git_branch` はコミットされたブランチで、デタッチされた HEAD の場合は省略されます
  * `tool_name` を `Bash` として報告するデスクトップアプリのワークスペース Bash ツールの場合: `bash_command`、`full_command`、`timeout` のみが含まれます
  * MCP ツールの場合: `mcp_server_name`、`mcp_tool_name` が含まれます
  * Skill ツールの場合: `skill_name` が含まれます
  * Agent ツールまたはレガシーの Task ツールの場合: `subagent_type` が含まれます
* `tool_input`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: JSON シリアル化されたツールの引数。512 文字を超える個々の値は切り詰められ、ペイロード全体は約 4 K 文字に制限されます。MCP ツールを含むすべてのツールに適用されます。

#### API リクエストイベント

Claude への各 API リクエストについて記録されます。

**イベント名**: `claude_code.api_request`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"api_request"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `model`: 使用されたモデル（例: "claude-sonnet-5"）
* `cost_usd`: 推定コスト（USD）
* `cost_usd_micros`: 100 万分の 1 米ドル単位の推定コスト。整数として発行されます
* `duration_ms`: リクエストの所要時間（ミリ秒）
* `input_tokens`: 入力トークン数。プロンプトキャッシュから読み取られたトークンやプロンプトキャッシュに書き込まれたトークンは除きます
* `output_tokens`: 出力トークン数
* `cache_read_tokens`: キャッシュから読み取られたトークン数
* `cache_creation_tokens`: キャッシュの作成に使用されたトークン数
* `cache_creation_5m_tokens`、`cache_creation_1h_tokens`: API レスポンスが 5 分の[キャッシュ有効期間](https://code.claude.com/docs/ja/prompt-caching.md#cache-lifetime)でキャッシュに書き込んだと報告するトークン数と、1 時間の有効期間で書き込んだと報告するトークン数。API レスポンスがこれらを報告しない場合は、`cache_creation_tokens` が 0 より大きい場合でも、どちらも `0` になります。Claude Code v2.1.300 以降が必要です
* `request_id`: API リクエスト ID。例: `"req_011..."`。[イベント相関属性](#event-correlation-attributes)で説明しています。
* `client_request_id`: `x-client-request-id` リクエストヘッダーとして送信される、クライアントが生成した UUID。含まれる条件については[イベント相関属性](#event-correlation-attributes)の表を参照してください
* `speed`: `"fast"` または `"normal"`。fast mode がアクティブだったかどうかを示します
* `query_source`: リクエストを発行したサブシステム。例: `"repl_main_thread"`、`"compact"`、またはサブエージェント名
* `effort`: リクエストに適用された [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level): `"low"`、`"medium"`、`"high"`、`"xhigh"`、`"max"`。Claude Code が effort レベルを送信しない場合（たとえば effort をサポートしていないモデルの場合）は含まれません。
* `agent.name`、`skill.name`、`plugin.name`、`marketplace.name`、`mcp_server.name`、`mcp_tool.name`: リクエストのスキル、プラグイン、エージェント、MCP の帰属情報。定義と置き換えの動作については[コストカウンター](#cost-counter)を参照してください。公式マーケットプレイスおよび組み込みバンドル以外の [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md) が [`$.model`](https://code.claude.com/docs/ja/plugins/mods/api#call-a-model) を呼び出す場合は `marketplace.name` も含まれ、`OTEL_LOG_TOOL_DETAILS=1` を設定していない限り `"third-party"` に置き換えられます。

#### API エラーイベント

Claude への API リクエストが失敗したときに記録されます。

**イベント名**: `claude_code.api_error`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"api_error"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `model`: 使用されたモデル（例: "claude-sonnet-5"）
* `error`: エラーメッセージ
* `status_code`: 数値としての HTTP ステータスコード。接続の失敗など、HTTP 以外のエラーの場合は含まれません。
* `duration_ms`: リクエストの所要時間（ミリ秒）
* `attempt`: 最初のリクエストを含む試行回数。カウントが再び始まるタイミングについては[再試行の使い果たしの検出](#detect-retry-exhaustion)を参照してください
* `request_id`: API リクエスト ID。例: `"req_011..."`。[イベント相関属性](#event-correlation-attributes)で説明しています。
* `client_request_id`: `x-client-request-id` リクエストヘッダーとして送信される、クライアントが生成した UUID。タイムアウトや接続エラーなどの失敗でサーバーの `request_id` が生成されなかった場合でも利用できます。含まれる条件については[イベント相関属性](#event-correlation-attributes)の表を参照してください。
* `speed`: `"fast"` または `"normal"`。fast mode がアクティブだったかどうかを示します
* `query_source`: リクエストを発行したサブシステム。例: `"repl_main_thread"`、`"compact"`、またはサブエージェント名
* `effort`: リクエストに適用された [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)。Claude Code が effort レベルを送信しない場合（たとえば effort をサポートしていないモデルの場合）は含まれません。
* `agent.name`、`skill.name`、`plugin.name`、`marketplace.name`、`mcp_server.name`、`mcp_tool.name`: リクエストのスキル、プラグイン、エージェント、MCP の帰属情報。定義と置き換えの動作については[コストカウンター](#cost-counter)を参照してください。mod の `$.model` 呼び出しにおける `marketplace.name` については、[`api_request`](#api-request-event) を参照してください。

#### API 拒否イベント

API リクエストが `stop_reason: "refusal"` を返したときに記録されます。拒否は HTTP エラーとしてではなく成功したレスポンスストリームで届くため、`api_error` イベントは発生しません。このイベントを使用すると、拒否の頻度を追跡し、`api_request` および `api_error` と同じ属性で拒否をグループ化できます。

**イベント名**: `claude_code.api_refusal`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"api_refusal"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `model`: リクエストのモデル識別子
* `request_id`: API リクエスト ID。例: `"req_011..."`。[イベント相関属性](#event-correlation-attributes)で説明しています。
* `query_source`: リクエストを発行したサブシステム。例: `"repl_main_thread"`、`"compact"`、またはサブエージェント名。定義については [`api_request`](#api-request-event) を参照してください。
* `speed`: [fast mode](https://code.claude.com/docs/ja/fast-mode.md) がアクティブな場合は `"fast"`、それ以外は `"normal"`
* `attempt`: 再試行の試行番号。最初の試行は `1` です。
* `effort`: リクエストに適用された [effort レベル](https://code.claude.com/docs/ja/model-config.md#adjust-effort-level)。Claude Code が effort レベルを送信しない場合（たとえば effort をサポートしていないモデルの場合）は含まれません。
* `server_fallback_hop`: API のサーバー側のモデルフォールバックがこの拒否をすでに別のモデルで再試行したため、ユーザーにはこの拒否が表示されなかった場合は `true`。リクエストが拒否で終了した場合は `false`。フォールバックモデルも拒否した場合、1 つのターンで `true` のホップイベントと、その後の `false` の最終イベントの両方が発行されることがあります。
* `has_category`: API レスポンスに `"cyber"`、`"bio"`、`"frontier_llm"`、`"reasoning_extraction"` のいずれかの `stop_details.category` が含まれていた場合は `true`。レスポンスにカテゴリが含まれていなかった場合、またはその集合以外の値が含まれていた場合は `false`。ホップのブロックには `stop_details` が含まれないため、`server_fallback_hop` が `true` の場合は含まれません。
* `has_explanation`: API レスポンスに `stop_details.explanation` が含まれていた場合は `true`、それ以外は `false`。`server_fallback_hop` が `true` の場合は含まれません。
* `category`: API レスポンスの `stop_details.category` の値。`"cyber"`、`"bio"`、`"frontier_llm"`、`"reasoning_extraction"` のいずれかです。`OTEL_LOG_TOOL_DETAILS=1` が設定されていて、かつ `has_category` が `true` の場合にのみ含まれます。
* `agent.name`、`skill.name`、`plugin.name`、`marketplace.name`、`mcp_server.name`、`mcp_tool.name`: リクエストのスキル、プラグイン、エージェント、MCP の帰属情報。定義と置き換えの動作については[コストカウンター](#cost-counter)を参照してください。

#### API リクエストボディイベント

`OTEL_LOG_RAW_API_BODIES` が設定されている場合に、各 API リクエストの試行について記録されます。試行ごとに 1 つのイベントが発行されるため、パラメーターを調整した再試行はそれぞれ独自のイベントを生成します。

**イベント名**: `claude_code.api_request_body`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"api_request_body"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `body`: システムプロンプト、メッセージ、ツールなど、JSON シリアル化された Messages API のリクエストパラメーター。コンテンツの上限（デフォルトでは 60 KB）で切り詰められます。以前のアシスタントターンの拡張思考の内容は秘匿化されます。インラインモード（`OTEL_LOG_RAW_API_BODIES=1`）でのみ発行されます。
* `body_ref`: 切り詰められていないボディを含む `<dir>/<uuid>.request.json` ファイルへの絶対パス。ファイルモード（`OTEL_LOG_RAW_API_BODIES=file:<dir>`）でのみ発行されます。
* `body_length`: 切り詰められていないボディの長さ。`OTEL_LOG_RAW_API_BODIES=file:<dir>` の場合は UTF-8 のバイト数、`=1` の場合は UTF-16 のコード単位数です
* `body_truncated`: インラインでの切り詰めが発生した場合は `"true"`。ファイルモードの場合、および切り詰めが発生しなかった場合は含まれません。
* `model`: リクエストパラメーターのモデル識別子
* `query_source`: リクエストを発行したサブシステム（例: `"compact"`）
* `request_body_id`: この試行のリクエストボディを識別する UUID。成功した試行の [`api_response_body` イベント](#api-response-body-event)にも同じ値が含まれるため、レスポンスを、それを生成した正確なリクエストと対応付けることができます。Claude Code v2.1.274 以降が必要です

#### API レスポンスボディイベント

`OTEL_LOG_RAW_API_BODIES` が設定されている場合に、成功した各 API レスポンスについて記録されます。

ファイルモード（`OTEL_LOG_RAW_API_BODIES=file:<dir>`）では、Claude Code は成功したレスポンスごとに `<dir>/index.jsonl` に 1 行の JSON も追記します。この行には `timestamp`、`session_id`、`query_source`、`model`、`request_id`、`message_id`、`message_uuid`、`request_file`、`response_file` のフィールドが含まれます。これを読み取ると、テレメトリバックエンドにクエリを実行することなく、特定のトランスクリプトメッセージの背後にあるリクエストファイルとレスポンスファイルを見つけることができます。インデックスファイルには Claude Code v2.1.274 以降が必要です。

**イベント名**: `claude_code.api_response_body`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"api_response_body"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `body`: ID、コンテンツブロック、使用量、停止理由を含む、JSON シリアル化された Messages API のレスポンス。コンテンツの上限（デフォルトでは 60 KB）で切り詰められます。拡張思考の内容は秘匿化されます。インラインモード（`OTEL_LOG_RAW_API_BODIES=1`）でのみ発行されます。
* `body_ref`: 切り詰められていないボディを含む `<dir>/<request_id>.response.json` ファイルへの絶対パス。ファイルモード（`OTEL_LOG_RAW_API_BODIES=file:<dir>`）でのみ発行されます。
* `body_length`: 切り詰められていないボディの長さ。`OTEL_LOG_RAW_API_BODIES=file:<dir>` の場合は UTF-8 のバイト数、`=1` の場合は UTF-16 のコード単位数です
* `body_truncated`: インラインでの切り詰めが発生した場合は `"true"`。ファイルモードの場合、および切り詰めが発生しなかった場合は含まれません。
* `model`: モデル識別子
* `query_source`: リクエストを発行したサブシステム
* `request_id`: API リクエスト ID。例: `"req_011..."`。[イベント相関属性](#event-correlation-attributes)で説明しています。
* `request_body_id`: このレスポンスが応答する [`api_request_body` イベント](#api-request-body-event)の `request_body_id`。Claude Code v2.1.274 以降が必要です
* `message.id`: API がレスポンスに割り当てたメッセージ ID で、レスポンスボディの `id` フィールドです。Claude Code v2.1.274 以降が必要です
* `message.uuid`: 応答の最後のトランスクリプトエントリの UUID。`request_body_id` と組み合わせることで、トランスクリプトのメッセージをその背後にあるリクエストボディとレスポンスボディに関連付けます。Claude Code v2.1.274 以降が必要です

#### ツール決定イベント

ツールの権限の決定（承認/拒否）が行われたときに記録されます。

**イベント名**: `claude_code.tool_decision`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"tool_decision"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `tool_name`: ツールの名前（例: "Read"、"Edit"、"Write"、"NotebookEdit"）
* `tool_use_id`: このツール呼び出しの一意の識別子。フックに渡される `tool_use_id` と一致するため、OTel イベントとフックがキャプチャしたデータを関連付けることができます。
* `request_id`: このツール呼び出しを含んでいた API レスポンス、またはこの呼び出しを行った [Code Mode](https://code.claude.com/docs/ja/code-mode.md#monitor-code-mode-with-opentelemetry) のコードを含んでいた API レスポンスの [`request_id`](#event-correlation-attributes)。これを使用して、呼び出しをそのレスポンスの API イベントと結合します。そのレスポンスにリクエスト ID がなかった場合、または呼び出しやそのコードを含む API レスポンスがなかった場合は含まれません。Claude Code v2.1.310 以降が必要です
* `decision`: `"accept"` または `"reject"`
* `tool_source`: 常に含まれます。ツールの出所で、CLI が定義する値の閉じた集合です。
  * `"builtin"`: CLI 自身のツール
  * `"mcp"`: MCP サーバー全般
  * `"sdk_host_builtin_mcp"`: Claude Desktop が所有するセッションにおける、Claude Desktop 自体に組み込まれたインプロセスサーバー。Claude Desktop は、自身のエントリポイント（`claude-desktop`、`claude-desktop-3p`、または `local-agent`）のいずれかから開始したセッションが、ネストされた子セッションでない場合にそのセッションを所有します。Claude Code 自体が生成するセッションを含むネストされたセッションでは、これらのサーバーは `"mcp"` として報告されます
* `source`: 決定の発生元:
  * `"config"`: プロンプトを表示せずに、次のいずれかのソースによって自動的に決定されました。

    * プロジェクト設定
    * ユーザーの個人設定の許可ルールまたは拒否ルール
    * エンタープライズの管理ポリシー
    * `--allowedTools` または `--disallowedTools` フラグ
    * アクティブな権限モード
    * auto モードの分類器。その判定は同じイベントの `classifier_verdict` に記録されます
    * 同じ対話型 CLI セッション内の以前の権限プロンプトで付与された、セッションの残り期間に対する許可
    * ツール自体が本質的に安全であること

    `source` の値は、これらのソースのどれに一致したかを示しません。`classifier_verdict` が含まれる場合は、呼び出しを決定した分類器の結果を示します。呼び出しを拒否した権限ルールや設定の名前を示す `tool_decision` 属性はありません。

    Claude Code は、権限プロンプトのリクエスト自体が失敗した場合にも `"config"` を報告します。たとえば、Agent SDK の [`canUseTool`](https://code.claude.com/docs/ja/agent-sdk/typescript#canusetool) コールバックまたは [`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags) ツールが無効な結果を返した場合や、リクエストが保留中に入力ストリームが閉じられた場合に、そのリクエストは失敗します。
  * `"hook"`: `PreToolUse` または `PermissionRequest` フックが決定を返しました。
  * `"user_permanent"`: ユーザーが権限プロンプトで「Yes, and don't ask again for ...」を選択した場合に発行されます。これにより、許可ルールが個人設定に保存されます。対話型 CLI では、その選択自体に対してのみ発行され、保存されたルールに一致する以降の呼び出しでは代わりに `"config"` が発行されます。Agent SDK または非対話型の `-p` セッションでは、最初の選択と以降のルールへの一致の両方で `"user_permanent"` が発行されます。承認として扱われます。
  * `"user_temporary"`: ユーザーが権限プロンプトで 1 回限りの承認として「Yes」を選択した場合、またはファイルの編集や読み取りのプロンプトでセッションの残り期間のアクセスを付与するオプションを選択した場合に発行されます。対話型 CLI では、その選択自体に対してのみ発行され、そのセッションスコープの許可によって許可された以降の呼び出しでは代わりに `"config"` が発行されます。Agent SDK または非対話型の `-p` セッションでは、選択と以降の一致の両方で `"user_temporary"` が発行されます。承認として扱われます。
  * `"user_abort"`: ユーザーが回答せずに権限プロンプトを閉じた場合に発行されます。Agent SDK および非対話型の `-p` セッションでは、`canUseTool` または `--permission-prompt-tool` の権限リクエストが保留中にターンを中断した場合も含まれます。拒否として扱われます。
  * `"user_reject"`: ユーザーがプロンプトで「No」を選択した場合に発行されます。対話型 CLI では、その選択自体に対してのみ発行され、ユーザーの個人設定の拒否ルールに一致する呼び出しでは代わりに `"config"` が発行されます。Agent SDK または非対話型の `-p` セッションでは、個人設定の拒否ルールに一致する呼び出しで `"user_reject"` が発行されます。拒否として扱われます。
* `classifier_verdict`: 呼び出しに対する auto モードの[分類器](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)の判定、または判定が得られなかった場合に Claude Code が呼び出しを拒否した理由。Claude Code v2.1.301 以降が必要です

  * `"allow"`: 分類器が呼び出しを承認しました
  * `"block"`: 分類器が呼び出しをブロックしました。途中で失敗した分類器のチェックも `"block"` で終わることがあるため、分類器の部分的な障害は `"unavailable"` ではなくブロックの増加として表れる場合があります
  * `"no_verdict"`: チェックは実行されましたが[使用可能な判定](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)が得られなかったため、Claude Code が呼び出しを拒否しました。この拒否は、分類器が呼び出しを安全でないと判断したことを意味するものではありません
  * `"unavailable"`: レート制限、タイムアウト、接続エラーなどにより分類器へのリクエストが失敗したため、Claude Code が呼び出しを拒否しました。[サーバー側の分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)では、[サーバーが安全性の判定を返さなかった](https://code.claude.com/docs/ja/errors.md#the-server-returned-no-safety-verdict)ために拒否された呼び出しも示します

  この属性は、[分類器が plan モードでコマンドをレビューする](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)場合の plan モードの呼び出しにも含まれます。以下の場合、この属性は含まれません。

  * 許可または拒否の[権限ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)が呼び出しを決定した場合
  * auto モードで Claude Code が分類器に問い合わせずに呼び出しを承認した場合
  * [Code Mode](https://code.claude.com/docs/ja/code-mode.md#monitor-code-mode-with-opentelemetry) で、コードに対する分類器のレビューが呼び出しを対象としていた場合
  * [ブロックが繰り返された](https://code.claude.com/docs/ja/permission-modes.md#repeated-block-thresholds)後に Claude Code が表示したプロンプトにユーザーが応答した場合
  * `--permission-prompt-tool` なしの `-p` 実行で、プロンプトに応答する人がいないため、ブロックが繰り返された後に Claude Code が呼び出しを拒否した場合。そのイベントは `decision` を `"reject"`、`source` を `"config"` として報告します
* `classifier_category`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: 分類器が呼び出しをブロックしたときに示した[ポリシー](https://code.claude.com/docs/ja/auto-mode-config.md#fix-a-policy-denial)または[組み込みルール](https://code.claude.com/docs/ja/auto-mode-config.md#inspect-the-defaults-and-your-effective-config)の名前。アンダースコア付きの小文字で表され、たとえば Data Exfiltration ルールの場合は `"data_exfiltration"` です。Claude Code v2.1.301 以降が必要です。この属性は、次の両方が成り立つ場合に含まれます。

  * `classifier_verdict` が `"block"` である
  * 分類器がちょうど 1 つの名前を示し、Claude Code がそれをポリシーまたは組み込みルールとして認識している

  v2.1.302 より前は、[サーバー側の分類器レビュー](https://code.claude.com/docs/ja/permission-modes.md#server-side-classifier-review)が決定したブロックでもこの属性は含まれませんでした。v2.1.323 より前は、ポリシーを示したブロックには含まれませんでした。
* `permission_mode`: この呼び出しの権限チェックが開始されたときにアクティブだった[権限モード](https://code.claude.com/docs/ja/permission-modes.md): `"default"`、`"plan"`、`"acceptEdits"`、`"bypassPermissions"`、`"dontAsk"`、`"auto"`。手動モードは `"default"` として表示されます。[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md#permission-modes)の呼び出しでは、セッションの権限モードではなくサブエージェントの権限モードが報告されます。Claude Code v2.1.301 以降が必要です
* `tool_parameters`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: ツール固有のパラメーターを含む JSON 文字列。[ツール結果イベント](#tool-result-event)と同じ形式ですが、`git_commit_id` などの実行後のフィールドは含まれません。権限の決定が `updatedInput` を介してツール入力を書き換える場合、承認された呼び出しでは値が `tool_result` と異なることがあります。`decision` が `"reject"` の場合にどのコマンドが拒否されたかを確認するには、この属性を使用してください。
  * `"sdk_host_builtin_mcp"` ツールの場合: これらの名前はホストアプリケーションが定義するため、`OTEL_LOG_TOOL_DETAILS` がオフの場合でも `mcp_server_name` と `mcp_tool_name` が含まれます。これらがないと、デフォルトのストリームではこれらの組み込みサーバーへの拒否された呼び出しの帰属を特定できません。ユーザーが設定した MCP サーバーの場合、イベントの `tool_name` は常にリテラルの `"mcp_tool"` であり、サーバー名とツール名はフラグがオンの場合にのみ `tool_parameters` に表示されます。引数の内容は、どの場合もフラグが必要です。
  * Bash ツールの場合: `bash_command`、`full_command`、`timeout`、`description`、`dangerouslyDisableSandbox` が含まれます。デスクトップアプリのワークスペース bash ツールも `tool_name` を `Bash` として報告しますが、`bash_command`、`full_command`、`timeout` のみが含まれます
  * MCP ツールの場合: `mcp_server_name`、`mcp_tool_name` が含まれます
  * Skill ツールの場合: `skill_name` が含まれます
  * Agent ツールまたはレガシーの Task ツールの場合: `subagent_type` が含まれます

OpenTelemetry SDK の `OTEL_LOGRECORD_ATTRIBUTE_COUNT_LIMIT` を `tool_decision` イベントの属性数より低く設定すると、SDK は Claude Code が最後に設定した属性を破棄します。SDK は他のどの属性よりも先に、イベントに含まれないものをスキップしながら、次の順序でこれらを破棄します。

1. `parent_agent_id`
2. `agent_id`
3. `request_id`
4. `permission_mode`
5. `classifier_category`
6. `classifier_verdict`

`permission_mode`、`classifier_category`、`classifier_verdict` は、Claude Code v2.1.302 以降でこの順序で破棄されます。`parent_agent_id`、`agent_id`、`request_id` には v2.1.310 以降が必要です。

#### 安全イベント

Claude Code は `claude_code.safety_event` の送信を停止しました。

* **v2.1.312 以降**: これらのバージョンはこのイベントを送信せず、オンにする設定もありません
* **v2.1.307 から v2.1.311**: セッションは次回の機能フラグの更新時にこのイベントの送信を停止します。Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry など、[機能フラグを取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)しないセッションでは、送信が続く場合があります。

拒否されたツール呼び出しを確認するには、[`tool_decision`](#tool-decision-event) イベントをクエリしてください。このイベントは呼び出しが拒否されたことを示しますが、どのチェックが拒否したかは常に示すわけではありません。

ここでのイベントの詳細は v2.1.307 から v2.1.311 のイベントについて説明しています。これらのバージョンでは、安全イベントは次のような[ケース](#safety-event-categories)を記録します。

* チェックがツール呼び出しを拒否する、または権限プロンプトを必要とする場合（[安全イベントのない呼び出し](#calls-without-a-safety-event)を除く）
* [サンドボックスのネットワークプロキシ](https://code.claude.com/docs/ja/sandboxing.md#network-isolation)が接続またはリクエストを拒否する場合
* フックが結果またはターンの終了をブロックする場合

このイベントは他のイベントとともにエクスポートされ、個別の設定はありません。イベント自体の属性には、コマンドテキスト、ファイルパス、ホスト名、MCP サーバー名とツール名は含まれません。レコードには、すべてのイベントが持つ[標準属性](#standard-attributes)も含まれ、これには `workspace.host_paths` や[リポジトリ属性](#repository-attributes)が含まれる場合があります。イベントの背後にあるコマンドや MCP ツールを確認するには、`OTEL_LOG_TOOL_DETAILS=1` を設定し、対応する `tool_decision` イベントの `tool_parameters` を読み取ってください。

**イベント名**: `claude_code.safety_event`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"safety_event"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `category`: チェックまたは結果。[カテゴリの値](#safety-event-categories)のいずれか
* `decision`: `"accept"`、`"reject"`、またはフックが結果やターンの終了をブロックした場合は `"sent_back"`
* `decision_source`: 決定した主体。[`tool_decision`](#tool-decision-event) の `source` の値または `"other"`
* `reason_code`: チェックの理由。例: `"rule:policySettings"`、`"mode:dontAsk"`、`"hook:PreToolUse"`、`"classifier:auto-mode"`、`"bashMiss:too-complex"`、`"unknown"`
* `reason_type`: チェックの理由の種類。例: `"rule"`、`"subcommandResults"`、`"mode"`、`"hook"`、`"classifier"`、`"asyncAgent"`
* `rule_source`: 関係するルールの設定ソース。例: `"policySettings"`、`"userSettings"`、`"projectSettings"`、`"localSettings"`、`"flagSettings"`、`"cliArg"`、`"session"`
* `grant_scope`: 設定ファイルにルールを保存せずに承認されたプロンプトの場合は `"once"` または `"session"`
* `circuit_breaker`: 組み込みの安全チェック。例: `"dangerousRemoval"`、`"outsideReadsBlocked"`、`"claudeSettingsFile"`
* `classifier_category`: `OTEL_LOG_TOOL_DETAILS=1` の場合、auto モードのブロックの背後にある[組み込みルール](https://code.claude.com/docs/ja/auto-mode-config.md#inspect-the-defaults-and-your-effective-config)。例: `"data_exfiltration"`。[`tool_decision`](#tool-decision-event) と同じ条件で含まれます
* `hook_event`: `PreToolUse` フックの場合は `"pre_tool_use"`、`"hook_review"` イベントの場合は `"post_tool_use"`、`"post_tool_use_failure"`、`"stop"`、または `"subagent_stop"`
* `tool_class`: Bash と [Monitor](https://code.claude.com/docs/ja/tools-reference.md#monitor-tool) の場合は `"bash"`、`"powershell"`、Read、Edit、Write、NotebookEdit、Glob、Grep の場合は `"file"`、WebFetch と WebSearch の場合は `"web"`、`"mcp"`、または `"other"`
* `tool_name`: ツールの名前。組み込みツールの場合は `"Bash"` など、または `"mcp_tool"`、`"skill_tool"`、`"dynamic_tool"`、`"other_tool"`
* `tool_source`: [`tool_decision`](#tool-decision-event) と同様に、`"builtin"`、`"mcp"`、または `"sdk_host_builtin_mcp"`
* `permission_mode`: チェック時の呼び出しの[権限モード](https://code.claude.com/docs/ja/permission-modes.md): `"default"`、`"plan"`、`"acceptEdits"`、`"bypassPermissions"`、`"dontAsk"`、`"auto"`
* `tool_use_id`: 呼び出しの ID。`tool_decision` および `tool_result` と同様です
* `sandbox_violation_count`: 呼び出しのコマンドからの個別の接続またはリクエストのうち、サンドボックスのネットワークプロキシが拒否した数。`"0"` から `"20"` の文字列です。拒否は、フォアグラウンドで終了したサンドボックス化されたコマンドについてカウントされます
* `sandbox_enabled`: セッションで[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)がオンの場合は `"true"`、それ以外は `"false"`

管理設定の拒否ルールが Bash コマンドを拒否した場合の、イベント自体の属性は次のとおりです。

```json theme={null}
{
  "event.name": "safety_event",
  "category": "managed_policy",
  "decision": "reject",
  "decision_source": "config",
  "reason_code": "rule:policySettings",
  "rule_source": "policySettings",
  "tool_class": "bash",
  "tool_name": "Bash",
  "tool_source": "builtin",
  "permission_mode": "default",
  "tool_use_id": "toolu_01ABC123...",
  "sandbox_violation_count": "0",
  "sandbox_enabled": "false"
}
```

##### 安全イベントのカテゴリ

| 値 | チェックまたは結果 | 詳細属性 |
| - | - | - |
| `"permission_rule"` | 管理設定以外の拒否または確認の[権限ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions) | `rule_source` |
| `"managed_policy"` | [管理設定](https://code.claude.com/docs/ja/permissions.md#managed-settings)の拒否ルールまたは確認ルール | `rule_source` |
| `"permission_mode"` | [`dontAsk`](https://code.claude.com/docs/ja/permission-modes#allow-only-pre-approved-tools-with-dontask-mode) または [plan](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode) モード、または [`--permission-prompts none`](https://code.claude.com/docs/ja/headless#turn-off-permission-prompts-in-unattended-runs) を指定した場合のように、プロンプトを表示できないセッションでの[カテゴリのない](#prompts-with-no-category)プロンプト | `reason_code`、`reason_type` |
| `"hook"` | [`PreToolUse`](https://code.claude.com/docs/ja/hooks#pretooluse) や [`PermissionRequest`](https://code.claude.com/docs/ja/hooks#permissionrequest) などのフック | `hook_event`、`reason_code` |
| `"auto_mode_block"` | auto モードの[分類器](https://code.claude.com/docs/ja/permission-modes.md#how-the-classifier-evaluates-actions)が呼び出しをブロックした | `classifier_category` |
| `"auto_mode_no_verdict"` | リクエストの失敗後など、使用可能な[分類器の判定](https://code.claude.com/docs/ja/errors.md#auto-mode-cannot-determine-the-safety-of-an-action)がない | `reason_code` |
| `"safety_check"` | [作業ディレクトリ](https://code.claude.com/docs/ja/permissions.md#working-directories)外での Read、Edit、Write などに対する組み込みの安全チェック | `circuit_breaker` |
| `"static_analysis"` | 分析するには複雑すぎるものなど、Bash または Monitor コマンドの書き方 | `reason_code` |
| `"sandbox_override"` | [サンドボックス外でコマンドを実行する](https://code.claude.com/docs/ja/sandboxing.md#the-unsandboxed-retry-escape-hatch)ためのプロンプト | `reason_code` |
| `"user_rejected"` | [カテゴリのない](#prompts-with-no-category)プロンプトまたはフックのみが要求したプロンプトを誰かが拒否したか閉じた、または `canUseTool` コールバックや `--permission-prompt-tool` ツールがそれを拒否した | `decision_source` |
| `"sandbox_network"` | 呼び出しが実行され、[サンドボックスのネットワークプロキシ](https://code.claude.com/docs/ja/sandboxing.md#network-isolation)が接続またはリクエストを拒否した | `sandbox_violation_count` |
| `"sandbox_other"` | `"sandbox_network"` と同様だが、拒否された対象がホスト名や IP アドレスとして読み取れない | `sandbox_violation_count` |
| `"hook_review"` | フックが[呼び出しの結果](https://code.claude.com/docs/ja/hooks.md#posttooluse-decision-control)または[ターンの終了](https://code.claude.com/docs/ja/hooks.md#stop-decision-control)をブロックした | `hook_event` |
| `"other"` | 他のどの値にも当てはまらない拒否 | `reason_code` |

任意の `category` でプロキシによる拒否を見つけるには、`sandbox_violation_count` が存在し、かつ `"0"` ではないものでフィルタリングしてください。

##### 安全イベントのない呼び出し

[カテゴリのないプロンプト](#prompts-with-no-category)に誰も回答できなかったために拒否された呼び出しを見つけるには、`source` が `"config"` で `"reject"` を報告し、かつ同じ `tool_use_id` を持つ安全イベントがない [`tool_decision`](#tool-decision-event) イベントを探してください。このような拒否は、[`--permission-prompt-tool`](https://code.claude.com/docs/ja/cli-reference#cli-flags) も `--permission-prompts none` も指定されていない `-p` 実行で発生します。

次のような呼び出しについては、`tool_decision` イベントを確認してください。これらの呼び出しには、実行後に送信される [`"sandbox_network"`、`"sandbox_other"`、`"hook_review"` イベント](#safety-event-categories)を除き、安全イベントがありません。

* カテゴリのないプロンプトで承認された呼び出し
* `PreToolUse` フックのみが要求したプロンプトで、`canUseTool` コールバックまたは `--permission-prompt-tool` ツールが承認した呼び出し
* 拒否されたかどうかにかかわらず、[`AskUserQuestion`](https://code.claude.com/docs/ja/tools-reference#askuserquestion-tool-behavior) または `ExitPlanMode` の呼び出し

##### カテゴリのないプロンプト

作業ディレクトリ内での編集に対する `default` モードのプロンプトのように、どの [`category` の値](#safety-event-categories)もそのチェックを示さない場合、そのプロンプトにはカテゴリがありません。

#### 権限モード変更イベント

`Shift+Tab` による切り替え、plan モードの終了、auto モードのゲートチェックなどによって権限モードが変更されたときに記録されます。

各ツール呼び出しがチェックされた権限モードでツール呼び出しをグループ化するには、[ツール決定イベント](#tool-decision-event)の `permission_mode` を使用してください。

**イベント名**: `claude_code.permission_mode_changed`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"permission_mode_changed"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `from_mode`: 以前の権限モード。例: `"default"`、`"plan"`、`"acceptEdits"`、`"auto"`、`"bypassPermissions"`
* `to_mode`: 新しい権限モード
* `trigger`: 変更の原因。例: `"shift_tab"`、`"exit_plan_mode"`、`"auto_gate_denied"`。SDK が [`setPermissionMode()`](https://code.claude.com/docs/ja/agent-sdk/typescript#query-object) を通じて権限モードを設定した場合など、一部の変更では含まれません

#### 認証イベント

`/login` または `/logout` が完了したときに記録されます。

**イベント名**: `claude_code.auth`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"auth"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `action`: `"login"` または `"logout"`
* `success`: `"true"` または `"false"`
* `auth_method`: 認証方法。例: `"oauth"`
* `error_category`: アクションが失敗した場合のエラーの種類のカテゴリ。生のエラーメッセージが含まれることはありません
* `status_code`: アクションが HTTP エラーで失敗した場合の、文字列としての HTTP ステータスコード

#### MCP サーバー接続イベント

MCP サーバーが接続したとき、切断したとき、または接続に失敗したときにログに記録されます。

**イベント名**: `claude_code.mcp_server_connection`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"mcp_server_connection"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `status`: `"connected"`、`"failed"`、または `"disconnected"`
* `transport_type`: サーバーのトランスポート。`"stdio"`、`"sse"`、`"http"` など
* `server_scope`: サーバーが設定されているスコープ。`"user"`、`"project"`、`"local"` など
* `duration_ms`: 接続試行の所要時間（ミリ秒）
* `error_code`: 接続に失敗した場合のエラーコード
* `is_plugin`: サーバーがプラグインによって提供されている場合は `true`、それ以外の場合は `false`
* `plugin_id_hash`（`is_plugin` が `true` の場合）: プラグイン名とマーケットプレイスの安定したハッシュ。名前を公開せずにプラグインごとにイベントをグループ化するために使用します。Claude Code は[プラグイン読み込みイベント](#plugin-loaded-event)で説明されている方法で計算します
* `plugin.name`（`is_plugin` が `true` の場合）: サーバーを提供するプラグインの名前。サードパーティプラグインの場合、`OTEL_LOG_TOOL_DETAILS=1` の場合を除き、この値はリテラル文字列 `"third-party"` になります。これにより、デフォルトではサードパーティプラグインの名前がログに表示されないよう保護されます。Anthropic の公式ソースからのプラグインは常に名前で識別されます。`plugin_id_hash` および `plugin.name` 属性はユーザー自身の監視バックエンドに送られ、Anthropic には送信されません
* `server_name`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: 設定されたサーバー名
* `error`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: 接続に失敗した場合の完全なエラーメッセージ

#### 内部エラーイベント

Claude Code が予期しない内部エラーを捕捉したときにログに記録されます。記録されるのはエラークラス名と errno 形式のコードのみです。エラーメッセージとスタックトレースが含まれることはありません。このイベントは、Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry に対して実行している場合、あるいは `DISABLE_ERROR_REPORTING` が設定されている場合には出力されません。

**イベント名**: `claude_code.internal_error`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"internal_error"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `error_name`: エラークラス名。`"TypeError"` や `"SyntaxError"` など
* `error_code`: エラーに存在する場合の Node.js errno コード。`"ENOENT"` など

#### プラグインインストールイベント

プラグインのインストールが完了したときにログに記録されます。`claude plugin install` CLI コマンドと対話型の `/plugin` UI の両方が対象です。

**イベント名**: `claude_code.plugin_installed`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"plugin_installed"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `marketplace.is_official`: マーケットプレイスが Anthropic の公式マーケットプレイスである場合は `"true"`、それ以外の場合は `"false"`
* `install.trigger`: `"cli"` または `"ui"`
* `plugin.name`: インストールされたプラグインの名前。サードパーティのマーケットプレイスの場合、`OTEL_LOG_TOOL_DETAILS=1` の場合にのみ含まれます
* `plugin.version`: マーケットプレイスのエントリで宣言されている場合のプラグインのバージョン。サードパーティのマーケットプレイスの場合、`OTEL_LOG_TOOL_DETAILS=1` の場合にのみ含まれます
* `marketplace.name`: プラグインのインストール元のマーケットプレイス。サードパーティのマーケットプレイスの場合、`OTEL_LOG_TOOL_DETAILS=1` の場合にのみ含まれます

#### プラグイン読み込みイベント

セッション開始時に、有効なプラグインごとに 1 回ログに記録されます。インストール操作そのものを記録する `plugin_installed` を補完するものとして、このイベントを使用してフリート全体でどのプラグインがアクティブかを把握できます。

**イベント名**: `claude_code.plugin_loaded`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"plugin_loaded"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `plugin.name`: プラグインの名前。公式マーケットプレイスおよび組み込みバンドル以外のプラグインの場合、`OTEL_LOG_TOOL_DETAILS=1` の場合を除き、値は `"third-party"` になります
* `marketplace.name`: 判明している場合、プラグインのインストール元のマーケットプレイス。`plugin.name` と同じ条件で `"third-party"` に秘匿化されます
* `plugin.version`: プラグインマニフェストのバージョン。名前が秘匿化されておらず、かつマニフェストでバージョンが宣言されている場合にのみ含まれます
* `plugin.scope`: プラグインの出所カテゴリ: `"official"`、`"community"`、`"org"`、`"user-local"`、または `"default-bundle"`
* `enabled_via`: プラグインが有効化された方法: `"default-enable"`、`"org-policy"`、`"admin-install"`、`"seed-mount"`、または `"user-install"`。`"admin-install"` の値は、プラグインが [**Organization settings > Plugins & skills**](https://claude.ai/admin-settings/skills?tab=inventory)、または新しいレイアウトでは **Plugins** ページか **Marketplaces** ページで、必須または自動インストールに設定されていることを意味します。v2.1.246 より前では、Claude Code はこれらのプラグインを `"user-install"` または `"seed-mount"` として報告していました
* `plugin_id_hash`: プラグイン名とマーケットプレイスの決定論的ハッシュ。設定したエクスポーターにのみ送信されます。名前を記録せずに、フリート全体で読み込まれた個別のサードパーティプラグインの数を数えることができます。[claude.ai から同期されたプラグイン](https://code.claude.com/docs/ja/plugins/loading.md#synced-plugins)の場合、Claude Code はプラグイン名を、claude.ai がそのプラグインについて報告するマーケットプレイス名と組み合わせてハッシュ化します。報告されない場合は `synced` と組み合わせます。v2.1.246 より前では、Claude Code はハッシュに claude.ai が報告するマーケットプレイス名を使用していませんでした
* `has_hooks`: プラグインが[フック設定](https://code.claude.com/docs/ja/plugins/components.md#hooks)を通じて、または [mod](https://code.claude.com/docs/ja/plugins/mods/overview.md#how-a-mod-works) としてフックを提供するかどうか
* `has_mcp`: プラグインが MCP サーバーを提供するかどうか
* `host_owned_mcp`: SDK ホストがこのプラグインの MCP 接続を管理し、Claude Code がプラグインの MCP サーバー設定の読み取りをスキップした場合は `true`、それ以外の場合は `false`
* `skill_path_count`: プラグインが宣言するスキルディレクトリの数
* `command_path_count`: プラグインが宣言するコマンドディレクトリの数
* `agent_path_count`: プラグインが宣言するエージェントディレクトリの数
* `safe_mode`: セッションが [`--safe-mode`](https://code.claude.com/docs/ja/cli-reference) で開始された場合は `"true"`、それ以外の場合は `"false"`。セーフモードでは、読み込まれないプラグインに対してもこのイベントが発生します。Claude Code v2.1.169 以降が必要です

#### スキル起動イベント

スキルが呼び出されたときにログに記録されます。Claude が Skill ツールを通じて呼び出した場合も、ユーザーが `/` コマンドとして実行した場合も対象です。

**イベント名**: `claude_code.skill_activated`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"skill_activated"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `skill.name`: スキルの名前。ユーザー定義のスキルおよびサードパーティプラグインのスキルの場合、`OTEL_LOG_TOOL_DETAILS=1` の場合を除き、値はプレースホルダー `"custom_skill"` になります
* `invocation_trigger`: スキルがトリガーされた方法（`"user-slash"`、`"claude-proactive"`、または `"nested-skill"`）
* `skill.source`: スキルの読み込み元（例: `"bundled"`、`"userSettings"`、`"projectSettings"`、`"plugin"`）
* `skill.kind`: スキルがワークフロースキルである場合は `"workflow"`。それ以外の場合は存在しません
* `plugin.name`（`OTEL_LOG_TOOL_DETAILS=1` の場合、またはプラグインが公式マーケットプレイスのものである場合）: スキルがプラグインによって提供されている場合、所有するプラグインの名前
* `marketplace.name`（`OTEL_LOG_TOOL_DETAILS=1` の場合、またはプラグインが公式マーケットプレイスのものである場合）: スキルがプラグインによって提供されている場合、所有するプラグインのインストール元のマーケットプレイス

#### @ メンションイベント

Claude Code がプロンプト内の `@` メンションを解決したときにログに記録されます。すべてのメンションがイベントを出力するわけではありません。権限の拒否、サイズが大きすぎるファイル、PDF 参照の添付、ディレクトリ一覧の取得失敗などの早期終了パスでは、ログを記録せずに戻ります。

Claude Code がプロンプトを読み取るたびに、`mention_type` が `"agent"` のイベントと `"mcp_resource"` のイベントをそれぞれ最大 100 件までログに記録します。いずれかの上限を超えたメンションも解決はされますが、イベントは出力されません。

**イベント名**: `claude_code.at_mention`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"at_mention"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `mention_type`: メンションの種類（`"file"`、`"directory"`、`"agent"`、`"mcp_resource"`、`"peer"`）。`"peer"` の値は、[ユーザーの他の Claude Code セッションのいずれか](https://code.claude.com/docs/ja/cross-session-messaging.md)をメンションしたことを意味します。Claude Code v2.1.232 以降が必要です
* `success`: メンションが正常に解決されたかどうか（`"true"` または `"false"`）

#### API 再試行上限到達イベント

API リクエストが複数回の試行の後に失敗したときに 1 回ログに記録されます。最後の `api_error` イベントとともに出力されます。

**イベント名**: `claude_code.api_retries_exhausted`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"api_retries_exhausted"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `model`: 使用されたモデル
* `error`: 最終的なエラーメッセージ
* `status_code`: 数値としての HTTP ステータスコード。HTTP 以外のエラーの場合は存在しません。
* `total_attempts`: 行われた試行の総数
* `total_retry_duration_ms`: すべての試行にわたる合計の実経過時間
* `speed`: `"fast"` または `"normal"`

#### フック登録イベント

セッション開始時に、設定されたフックごとに 1 回ログに記録されます。実行ごとの `hook_execution_start` および `hook_execution_complete` イベントを補完するものとして、このイベントを使用してフリート全体でどのフックがアクティブかを把握できます。

**イベント名**: `claude_code.hook_registered`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"hook_registered"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `hook_event`: フックイベントの種類。`"PreToolUse"` や `"PostToolUse"` など
* `hook_type`: フックの実装の種類: `"command"`、`"prompt"`、`"mcp_tool"`、`"http"`、または `"agent"`
* `hook_source`: フックが定義されている場所: `"userSettings"`、`"projectSettings"`、`"localSettings"`、`"flagSettings"`、`"policySettings"`、または `"pluginHook"`
* `safe_mode`: セッションが [`--safe-mode`](https://code.claude.com/docs/ja/cli-reference) で開始された場合は `"true"`、それ以外の場合は `"false"`。Claude Code v2.1.169 以降が必要です
* `hook_matcher`（`OTEL_LOG_TOOL_DETAILS=1` の場合）: フック設定で matcher が設定されている場合、その matcher 文字列
* `plugin.name`（`hook_source` が `"pluginHook"` の場合）: フックを提供するプラグインの名前。公式マーケットプレイスおよび組み込みバンドル以外のプラグインの場合、`OTEL_LOG_TOOL_DETAILS=1` の場合を除き、値は `"third-party"` になります
* `plugin_id_hash`（`hook_source` が `"pluginHook"` の場合）: プラグイン名とマーケットプレイスの決定論的ハッシュ。設定したエクスポーターにのみ送信されます。名前を記録せずに、フックを提供する個別のプラグインの数を数えることができます。Claude Code は[プラグイン読み込みイベント](#plugin-loaded-event)で説明されている方法で計算します

#### フック実行開始イベント

あるフックイベントに対して 1 つ以上のフックの実行が開始されたときにログに記録されます。

**イベント名**: `claude_code.hook_execution_start`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"hook_execution_start"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `hook_event`: フックイベントの種類。`"PreToolUse"` や `"PostToolUse"` など
* `hook_name`: matcher を含む完全なフック名。`"PreToolUse:Write"` など
* `num_hooks`: 一致したフックコマンドの数
* `managed_only`: 管理ポリシーのフックのみが許可されている場合は `"true"`
* `hook_source`: `"policySettings"` または `"merged"`
* `safe_mode`: セッションが [`--safe-mode`](https://code.claude.com/docs/ja/cli-reference) で開始された場合は `"true"`、それ以外の場合は `"false"`。Claude Code v2.1.169 以降が必要です
* `hook_definitions`: JSON シリアライズされたフック設定。詳細なベータトレースと `OTEL_LOG_TOOL_DETAILS=1` の両方が有効な場合にのみ含まれます

#### フック実行完了イベント

あるフックイベントに対するすべてのフックが終了したときにログに記録されます。

**イベント名**: `claude_code.hook_execution_complete`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"hook_execution_complete"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `hook_event`: フックイベントの種類
* `hook_name`: matcher を含む完全なフック名
* `num_hooks`: 一致したフックコマンドの数
* `num_success`: 正常に完了した数
* `num_blocking`: ブロッキングの判定を返した数
* `num_non_blocking_error`: ブロックせずに失敗した数
* `num_cancelled`: 完了前にキャンセルされた数
* `total_duration_ms`: 一致したすべてのフックの実経過時間
* `stdout_chars`: 成功した一致フックにわたる stdout の合計文字数。Claude Code v2.1.280 以降が必要です
* `additional_context_chars`: 一致したフックが返した `additionalContext` の合計文字数。Claude Code v2.1.280 以降が必要です
* `system_message_chars`: 一致したフックが返した `systemMessage` の合計文字数。Claude Code v2.1.280 以降が必要です
* `initial_user_message_chars`: 一致したフックが返した `initialUserMessage` の合計文字数。Claude Code v2.1.280 以降が必要です
* `num_outputs_persisted`: [10,000 文字の上限](https://code.claude.com/docs/ja/hooks.md#json-output)を超え、Claude Code がファイルに保存したフック出力の数。Claude Code v2.1.280 以降が必要です
* `managed_only`: 管理ポリシーのフックのみが許可されている場合は `"true"`
* `hook_source`: `"policySettings"` または `"merged"`
* `safe_mode`: セッションが [`--safe-mode`](https://code.claude.com/docs/ja/cli-reference) で開始された場合は `"true"`、それ以外の場合は `"false"`。Claude Code v2.1.169 以降が必要です
* `hook_definitions`: JSON シリアライズされたフック設定。詳細なベータトレースと `OTEL_LOG_TOOL_DETAILS=1` の両方が有効な場合にのみ含まれます

#### フックプラグインメトリクスイベント

公式マーケットプレイスのプラグインのフックが呼び出しごとのメトリクスを出力したときにログに記録されます。これを出力できるのは、Anthropic の公式マーケットプレイスからインストールされたプラグインのみです。このイベントを使用して、検出率、コスト、所要時間などのプラグインの動作を独自のオブザーバビリティスタックから監視できます。

**イベント名**: `claude_code.hook_plugin_metrics`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"hook_plugin_metrics"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `plugin_id`: `<name>@<marketplace>` 形式のプラグイン識別子
* `hook_event`: メトリクスを出力したフックイベントの種類
* プラグインが出力する最大 20 個のメトリクスキー。名前は `^[a-z][a-z0-9_]{0,39}$` に一致します。値はブール値または数値です。

#### コンテキスト圧縮イベント

会話のコンテキスト圧縮が完了したときにログに記録されます。

**イベント名**: `claude_code.compaction`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"compaction"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `trigger`: `"auto"` または `"manual"`
* `success`: `"true"` または `"false"`
* `duration_ms`: 圧縮の所要時間
* `pre_tokens`: 圧縮前のおおよそのトークン数
* `post_tokens`: 圧縮後のおおよそのトークン数
* `error`: 圧縮に失敗した場合のエラーメッセージ
* `precompute_reuse`: `trigger` が `"manual"` の場合、または対話型ターミナルセッションでの[アイドル時の圧縮](https://code.claude.com/docs/ja/settings-reference.md#idlecompaction)で `trigger` が `"auto"` の場合にのみ設定されます。自動圧縮では、コンテキストウィンドウがいっぱいになる前にバックグラウンドで要約を準備しておくことができ、この属性は圧縮がその準備済みの要約を再利用したかどうかを記録します。`"hit"` は再利用されたことを意味します。`"miss_custom_instructions"`、`"miss_hook"`、`"miss_not_ready"` は、代わりに新しい要約が計算された理由を示します

#### サブエージェント完了イベント

[サブエージェント](https://code.claude.com/docs/ja/sub-agents.md)が終了し、それを開始した会話に結果を返したときにログに記録されます。サブエージェントの種類ごとにツールの使用状況や実行時間を集計するために使用します。トークンやコストの集計には、`query_source` `"subagent"` でフィルタリングした[トークンカウンター](#token-counter)と[コストカウンター](#cost-counter)を使用してください。このイベントの `total_tokens` は最後のリクエストのみを対象としているためです。`"subagent"` カテゴリには、サブエージェントイベントを出力しないエージェントベースのフックからのリクエストも含まれます。

**イベント名**: `claude_code.subagent_completed`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"subagent_completed"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `agent_type`: サブエージェントの種類。組み込みエージェントの名前と公式マーケットプレイスのプラグインからのエージェントはそのまま表示されます。その他のエージェント名は、`OTEL_LOG_TOOL_DETAILS=1` が設定されている場合を除き、`"custom"` に置き換えられます
* `agent.source`: エージェント定義の出所: `built-in`、`plugin`、またはカスタムエージェントを定義した設定ソース（`userSettings` や `projectSettings` など）
* `is_built_in`: サブエージェントが組み込みのエージェントタイプであるかどうか
* `is_async`: サブエージェントが[バックグラウンド](https://code.claude.com/docs/ja/sub-agents.md#run-subagents-in-foreground-or-background)で実行されたかどうか
* `total_tokens`: サブエージェントの最後の API リクエストのトークン量。その 1 回のリクエストの入力、キャッシュ作成、キャッシュ読み取り、出力トークンで、完了時点のサブエージェントのコンテキストサイズにおおよそ相当します。実行全体の合計ではありません
* `total_tool_uses`: [`SubagentHandback`](https://code.claude.com/docs/ja/tools-reference) を除く、実行全体でサブエージェントが行ったツール呼び出しの数
* `duration_ms`: 実行時間（ミリ秒）
* `model`: サブエージェントの実行用に解決されたモデル
* `final_model`: サブエージェントの最終応答を生成したモデル。フォールバックなど実行途中での切り替えがあった場合、`model` とは異なります
* `model_swapped`: サブエージェントのリクエストを複数のモデルが処理したかどうか
* `plugin_id_hash`、`plugin.name`: プラグインが提供するエージェントの場合に存在します。公式マーケットプレイスのプラグイン名はそのまま表示されます。その他のプラグイン名は、`OTEL_LOG_TOOL_DETAILS=1` が設定されている場合を除き、`"third-party"` に置き換えられます

#### フィードバックアンケートイベント

セッション品質アンケートが表示されたとき、または回答されたときにログに記録されます。アンケートで収集される内容と制御方法については、[セッション品質アンケート](https://code.claude.com/docs/ja/data-usage.md#session-quality-surveys)を参照してください。

**イベント名**: `claude_code.feedback_survey`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"feedback_survey"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `event_type`: アンケートのライフサイクルイベント。例: `"appeared"`、`"responded"`、`"transcript_prompt_appeared"`
* `appearance_id`: 1 つのアンケートインスタンスに対して出力されたイベントを結び付ける一意の ID
* `survey_type`: イベントを生成したアンケート。`"session"` は「How is Claude doing?」評価プロンプトです
* `response`: `responded` イベントでのユーザーの選択
* `enabled_via_override`: [`CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL`](https://code.claude.com/docs/ja/env-vars) が設定されている場合は `true`。文字列ではなくブール値として出力されます。`session` アンケートイベントに存在します。この属性でフィルタリングして、上書きがフリート全体に適用されていることを確認できます

#### 保持期間スイープイベント

保持期間のクリーンアップスイープが実行されるたびに 1 回ログに記録されます。このスイープは、[`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) 設定より古い[セッショントランスクリプトやその他のアプリケーションデータ](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)を削除します。Claude Code はスイープをセッションごとに最大 1 回バックグラウンドで実行し、何も削除しなかった実行でもイベントは出力されます。同じマシン上のいずれかのセッションで過去 24 時間以内に Claude Code がスイープを実行していた場合、このセッションのスイープは少なくとも 10 分遅延されるため、それより早く終了するセッションは何も出力しません。`claude -p` を `--bare` 付きで実行した場合、Claude Code はスイープを実行せず、何も出力しません。

このページの他のすべての OTel イベントと同様に、このイベントはユーザーが設定したテレメトリバックエンドにのみ送信されます。Claude Code v2.1.227 以降が必要です。

`result` を読み取って、スイープが実行されたかどうかを確認します:

* `"complete"`: スイープが実行され、イベントにはその件数が含まれます
* `"skipped"`: Claude Code が保持期間を安全に判断できなかったため、スイープを一時停止しました。イベントには件数が含まれません。`skip_reason` が `"settings_unknowable"` または `"settings_invalid_key_set"` の場合は、後のセッションでスイープを実行できるように、そのマシンで `/status` が報告する設定エラーを修正してください

[管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)で `cleanupPeriodDays` が設定されている場合、管理設定の値によって保持期間が固定され、優先度の低いスコープの設定ファイルが壊れていたり無効であったりしてもスイープは実行されます。

**イベント名**: `claude_code.retention_sweep`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"retention_sweep"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `result`: スイープが実行された場合は `"complete"`、Claude Code がスイープを一時停止した場合は `"skipped"`
* `period_days`: スイープ開始時の保持期間（日数）: マージされた設定の `cleanupPeriodDays` に、[`settings.read` フック](https://code.claude.com/docs/ja/plugins/mods/events#settings-read-hook)による変更を適用したもの。その結果キーが未設定の場合は `30`。スキップされたイベントでは、Claude Code が読み取れた設定ソースから計算された、スイープが使用するはずだった値
* `used_default`: `period_days` が `30` にフォールバックした場合は `"true"`、それ以外の場合は `"false"`。完了イベントでは、`"true"` は 30 日のデフォルトが適用されたことを意味します
* `skip_reason`: Claude Code がスイープを一時停止した理由。`result` が `"skipped"` の場合にのみ存在します:
  * `"user_source_disabled"`: ユーザー設定が除外されており（例: [`--setting-sources`](https://code.claude.com/docs/ja/cli-reference#cli-flags) フラグや SDK の [`settingSources`](https://code.claude.com/docs/ja/agent-sdk/typescript#options) オプションによって）、有効なソースのいずれも `cleanupPeriodDays` を提供していない
  * `"settings_unknowable"`: 設定ソースを読み取りまたは解析できなかったため、`cleanupPeriodDays` または `desktopSessionCleanupPeriodDays` が Claude Code から見えない値に設定されている可能性がある
  * `"settings_invalid_key_set"`: 設定に検証エラーがあり、かつ `cleanupPeriodDays` または `desktopSessionCleanupPeriodDays` が明示的に設定されているため、デフォルトにフォールバックするとその設定に反してファイルを削除または保持する可能性がある
  * `"remote_settings_unknowable"`: サードパーティデプロイ上の Claude Desktop の Code タブのセッションが[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)を要求しました。使用可能なレスポンスを受信しなかったため、`cleanupPeriodDays` が Claude Code から見えない値に設定されている可能性がある
* `transcripts_deleted`: スイープが削除したセッショントランスクリプト（トップレベルの `~/.claude/projects/*/*.jsonl` ファイル）の数
* `transcripts_exempted_desktop`: 保持期間を過ぎているものの、[Claude Desktop と Cowork のルール](https://code.claude.com/docs/ja/claude-directory.md#cleaned-up-automatically)に基づいてスイープが保持したトランスクリプトの数。これらは `files_past_cutoff` にはカウントされません。Claude Code v2.1.248 以降が必要です
* `session_files_deleted`: セッションファイルのスイープが削除したアーティファクトの数: トランスクリプトに加え、サイドカー、録画、ツール結果などのセッションごとの付随ファイル
* `artifacts_deleted`: スイープが対象とするデータディレクトリ全体で削除した項目の合計（セッションファイルを含む）。一部のスイープは削除したディレクトリツリー全体を 1 項目としてカウントし、いくつかのクリーンアップ処理はカウンターに加算されないため、この値は正確なファイル数ではなく下限として扱ってください
* `files_retained_fresh`: 検査されたものの、まだ保持期間内であるためそのまま残されたファイル。ファイル単位のスイープのみがこれをカウントするため、この値は下限です。0 以外の値が通常の定常状態です
* `files_past_cutoff`: 保持期間より古いにもかかわらず、権限エラーやファイルが開かれたままであるなどの理由でスイープが削除に失敗したファイル。このカウントには、スイープが `skills/synced/` または `plugins/synced/` の下で見つけた古いフォルダも、ゴミ箱に移動したかどうかにかかわらず 1 つずつ含まれます。それらのフォルダを除けば、0 より大きい値は、設定された保持期間を過ぎても残っているファイルがあることを意味します。ただし、0 であってもそのようなファイルがないという証明にはなりません。ディレクトリ全体の削除に失敗した場合は、代わりに `error_count` にカウントされるためです
* `error_count`: ファイルの一覧取得または削除中にスイープが遭遇したエラーの数

#### 管理設定解決イベント

セッションが解決した[管理設定](https://code.claude.com/docs/ja/managed-settings.md)とともにログに記録されます。記録されるのは、セッション開始時に 1 回、セッション中に管理設定または[ポリシーヘルパー](https://code.claude.com/docs/ja/managed-settings.md#compute-the-policy-with-a-helper-program)の状態が変化したとき、そして `error.type` 属性に列挙されている理由のいずれかにより Claude Code が起動を拒否したりセッションを終了したりしたときです。
このイベントを使用して、予期しない管理ソースで実行されているマシン、ポリシーヘルパーが失敗しているマシン、およびマシンが起動を拒否した理由を見つけることができます。
Claude Code v2.1.274 以降が必要です。

デフォルトでは、このイベントには管理ソースとポリシーヘルパーの状態が含まれますが、設定そのものは含まれません。秘匿化された `managed_settings.settings` 属性と `managed_settings.resolved_sha256` ダイジェストを追加するには、`OTEL_LOG_MANAGED_SETTINGS=1` を設定します:

* 管理設定、ユーザー設定、または `--settings` の `env` ブロック、あるいは Claude Code を起動する環境で設定してください。プロジェクト設定やローカル設定の値では有効になりません。クローンしたリポジトリがそれらを書き込める可能性があるためです。
* サーバー管理設定では、[セキュリティ承認ダイアログ](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)を表示せずに設定できます。この変数は、組織がすでに受信しているイベントに組織自身の秘匿化されたポリシーを追加するだけだからです。

[信頼](https://code.claude.com/docs/ja/permissions.md#what-runs-before-you-trust-a-folder)していないフォルダでの対話型セッションでは、Claude Code は拒否イベントをエクスポートしません。

**イベント名**: `claude_code.managed_settings_resolved`

**属性**:

* すべての[標準属性](#standard-attributes)
* `event.name`: `"managed_settings_resolved"`
* `event.timestamp`: ISO 8601 タイムスタンプ
* `event.sequence`: イベントを順序付けるためのプロセスごとのカウンター。[イベント相関属性](#event-correlation-attributes)で説明しています
* `managed_settings.trigger`: セッション開始時のイベントの場合は `"startup"`、セッションの後半で管理設定またはポリシーヘルパーの状態が変化した場合は `"change"`、管理設定のポリシーがセッションを停止した場合は `"refused"`。Claude Code は、最後に送信したイベントと属性が異なる場合にのみ `change` イベントを送信します。設定値の変更は、`OTEL_LOG_MANAGED_SETTINGS` がオフの場合でもカウントされます
* `error.type`: Claude Code がセッションを停止した理由。`refused` イベントにのみ存在します:
  * `"helper_failed"`: [ポリシーヘルパーの実行が失敗した](https://code.claude.com/docs/ja/settings-reference.md#helper-failures)
  * `"policy_invalid"`: 管理設定に Claude Code の起動を妨げるエラーが含まれている、または読み取りの拒否以外の理由で管理ソースの読み込みに失敗したため、Claude Code が組織ログインやプロバイダーの強制を確認できない
  * `"provider_not_allowed"`: セッションが、管理された [`allowedProviders`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) リストで許可されていない API プロバイダーを使用しようとした、またはプロバイダーのトラフィックを許可されていないホストに送信しようとした。Claude Code v2.1.285 以降が必要です
  * `"consent_rejected"`: ユーザーがサーバー管理設定の[セキュリティ承認ダイアログ](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)を拒否した
  * `"force_refresh_failed"`: [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/ja/settings-reference#forceremotesettingsrefresh) が必要とする設定の取得に失敗した
  * `"gateway_rejected"`: [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)が管理設定の読み込みに HTTP 403 で応答した
  * `"version_below_minimum"`: この Claude Code のバージョンが [`requiredMinimumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredminimumversion) より低い、または [`requiredMaximumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredmaximumversion) より高い
  * `"_OTHER"`: 専用の値がない原因。たとえば、別の理由で失敗したゲートウェイ設定の読み込みなど
* `managed_settings.sources`: 少なくとも 1 つの[ポリシーキー](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)を提供するすべての管理ソース。優先度の高い順に並び、`first-wins` のもとでキーが有効にならないソースも含まれます。値は、`"remote"` のほか、MDM または OS レベルのポリシーの場合は `"plist"` または `"hklm"`、管理設定ファイルとドロップインの場合は `"file"`、[埋め込みホスト](https://code.claude.com/docs/ja/managed-settings.md#let-an-embedding-host-add-policy)が設定を提供する場合は `"parent"`、Claude Code が [Windows HKCU レジストリ値](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)を[読み取る](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)場合は `"hkcu"` です。制御キーのみを含むソースや、Claude Code が読み取れなかったソースは一覧に含まれません。文字列の配列として出力され、ポリシーキーを提供する管理ソースがない場合は空になります
* `managed_settings.source_behavior`: Claude Code が読み取った [`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior) の値。`"first-wins"` または `"merge"`。どのソースもこのキーを設定していない場合は `"first-wins"`
* `managed_settings.helper.state`: 選択された MDM またはファイルソースが設定するポリシーヘルパーの状態:
  * `"ok"`: ヘルパーの出力が管理設定として使用されている
  * `"bad_path"`、`"not_a_file"`、`"exit_nonzero"`、`"timed_out"`、`"oversize"`、`"parse_failed"`、`"envelope_invalid"`、または `"schema_rejected"`: ヘルパーの最後の実行が失敗した。各ケースについては[ヘルパーの失敗](https://code.claude.com/docs/ja/settings-reference.md#helper-failures)で説明しています
  * `"none"`: ヘルパーが設定されていないか、ヘルパーを設定しているソースが MDM ポリシーまたは管理設定ファイルではない
* `managed_settings.helper.applied`: ヘルパー自身の出力が管理設定として使用されている間は `"output"`、使用されていない場合は `"none"`
* `managed_settings.helper.entry`: Claude Code が [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper) を選択した場合は `"policyHelper"`。ヘルパーを選択しなかった場合は存在しません
* `managed_settings.helper.path`: ヘルパーに設定された [`path`](https://code.claude.com/docs/ja/settings-reference#policyhelper-path)。Claude Code がヘルパーを選択した場合は、`OTEL_LOG_MANAGED_SETTINGS` が設定されているかどうかにかかわらず常に存在します
* `managed_settings.resolved_sha256`（`OTEL_LOG_MANAGED_SETTINGS=1` の場合）: 秘匿化前の解決済み管理設定の SHA-256。キーを再帰的にソートし、空白を含まない JSON としてシリアライズしたものが対象です。同じダイジェストを持つマシンは、同じ管理設定を解決しています。短いポリシーは推測値をハッシュ化することで復元できるため、イベントにダイジェストが含まれるのはオプトインした場合のみです。解決された管理設定がない場合、および `refused` イベントでは存在しません
* `managed_settings.settings`（`OTEL_LOG_MANAGED_SETTINGS=1` の場合）: 解決済み管理設定の名前と構造を、値を秘匿化した JSON 文字列として表したもの。`refused` イベントでは存在しません。Claude Code は設定スキーマに基づいてこれを構築します:

  * スキーマが宣言している設定名はエクスポートされ、宣言していないキーは除外されます
  * ブール値、数値、およびスキーマが固定の選択肢に制限している文字列値（`permissions.defaultMode` など）はそのままエクスポートされます。`sandbox.network.httpProxyPort` と `sandbox.network.socksProxyPort` は `"[REDACTED]"` としてエクスポートされます
  * その他のすべての文字列（`model`、`apiKeyHelper`、すべての `env` 値、すべての URL、すべてのコマンドなど）は `"[REDACTED]"` としてエクスポートされます
  * マップのエントリ名（`env` 変数名やプラグイン ID など）はそのままエクスポートされます。スキーマがエントリの型を定義していない設定（`vimInsertModeRemaps` など）は単一の `"[REDACTED]"` としてエクスポートされ、`sandbox.ignoreViolations` はコマンドパターンを除いたパスリストのリストとしてエクスポートされます
  * リストは長さを保持し、各エントリは同じルールで秘匿化されます
  * `permissions.allow`、`permissions.deny`、または `permissions.ask` のルールは、ツールがこのバージョンの Claude Code に組み込まれている場合、または `mcp__jira__create_issue` のような `mcp__` 参照である場合、内容を秘匿化したツール名（`Read([REDACTED])` など）としてエクスポートされます。それ以外のルールは `"[REDACTED]"` としてエクスポートされます
  * フックも同じルールに従うため、`type` や `timeout` のような固定選択肢のフィールドや数値フィールドは表示され、各コマンド、URL、`matcher`、`if` 条件は `"[REDACTED]"` としてエクスポートされます

  たとえば、`apiKeyHelper`、2 つの `env` 変数、および拒否ルールを含む管理設定は、`{"apiKeyHelper":"[REDACTED]","env":{"HTTPS_PROXY":"[REDACTED]","CLAUDE_CODE_ENABLE_TELEMETRY":"[REDACTED]"},"permissions":{"deny":["Read([REDACTED])"]}}` としてエクスポートされます。

  Claude Code は値を UTF-8 で 8 KB の位置で切り詰め、切り詰められた値は有効な JSON ではありません
* `managed_settings.settings_truncated`（`managed_settings.settings` が存在する場合）: Claude Code が `managed_settings.settings` を 8 KB で切り詰めた場合は `true`、それ以外の場合は `false`。文字列ではなくブール値として出力されます

## メトリクスとイベントデータの解釈

エクスポートされたメトリクスとイベントは、さまざまな分析をサポートします:

### 使用状況監視

| メトリクス | 分析の機会 |
| - | - |
| `claude_code.token.usage` | トークンの [`type`](#token-counter)、ユーザー、チーム、モデル、`skill.name`、`plugin.name`、または `agent.name` 別に分類 |
| `claude_code.lines_of_code.count` | コード追加と削除を追跡して生産性を測定し、モデル別に分類 |
| `claude_code.commit.count` & `claude_code.pull_request.count` | 開発ワークフローへの影響を理解 |

サーフェス間でアクティブユーザーを比較するには、`OTEL_METRICS_INCLUDE_ENTRYPOINT=true` を設定して、メトリクスとイベントに [`app.entrypoint`](#standard-attributes) を追加します。次に、[`claude_code.user_prompt`](#user-prompt-event) イベント、またはメトリクスのみをエクスポートしている場合は `claude_code.token.usage` で、エントリポイントごとに一意の `user.account_uuid` 値の数をカウントします。たとえば、対話型 CLI セッションには `cli` を使用し、Claude Desktop の Code タブについては `claude-desktop`、`claude-desktop-3p`、`remote_desktop` をまとめてグループ化します。

`user.account_uuid` は Claude Tag チャネルセッションでは個人を識別せず、Claude アカウントのないセッションには含まれません。[アクションをユーザーに帰属させる](#attribute-actions-to-users) を参照してください。1 人が多数のセッションを開始した場合や、セッションがプロンプトを受け取らなかった場合、[`claude_code.session.count`](#session-counter) は増加しますが、アクティブユーザーは増えません。

### コスト監視

`claude_code.cost.usage` メトリクスは以下に役立ちます:

* チームまたは個人全体の使用トレンドを追跡する
* 最適化のための高使用セッションを特定する
* `skill.name`、`plugin.name`、および `agent.name` 属性を介して、特定のスキル、プラグイン、またはサブエージェントタイプへの支出を属性付けする

> [!NOTE]
>
> コストメトリクスは概算です。公式な請求データについては、[組織のコストを管理する](https://code.claude.com/docs/ja/costs.md#manage-costs-for-your-organization) を参照してください。

Claude Code は、`ANTHROPIC_BASE_URL` の背後にあるゲートウェイまたはプロキシが複数のフレーム全体で使用状況をプログレッシブにストリーミングする場合を含め、各ストリーミングレスポンスをコストおよびトークンメトリクスに対して正確に 1 回カウントします。

### アラートとセグメンテーション

検討すべき一般的なアラート:

* コストスパイク
* 異常なトークン消費
* 特定のユーザーからの高いセッションボリューム

すべてのメトリクスは、[標準属性](#standard-attributes) でセグメント化できます。`model` 属性は `claude_code.token.usage`、`claude_code.cost.usage`、および `claude_code.lines_of_code.count` で利用可能です。

コミットのモデル別の内訳は、1 つのセッションが複数のモデルにまたがる可能性があるため、`session.id` でトークンまたはコストメトリクスに対して結合することによってのみ概算できます。トークンまたはコスト側をフィルタリングして、`query_source` が `"main"` である行のみにしてください。これにより、補助的なリクエストとサブエージェントリクエストが、セッションのコミットをそれらを作成しなかったモデルに属性付けしません。

### 再試行枯渇の検出

Claude Code は失敗した API リクエストを内部的に再試行し、あきらめた後にのみ単一の `claude_code.api_error` イベントを出力するため、イベント自体がそのリクエストの終端信号です。中間再試行試行は個別のイベントとしてログされません。

イベントの `attempt` 属性は、試行回数を記録します。`CLAUDE_CODE_MAX_RETRIES` はデフォルトで 10 で、15 で上限です。[`CLAUDE_CODE_RETRY_WATCHDOG`](https://code.claude.com/docs/ja/env-vars) を設定すると、デフォルトはより高くなり、上限はなくなります。

リクエストが一時的なエラーのすべての再試行を枯渇させた場合、`attempt` は最大でもその有効な制限より 1 つ多い値になります: デフォルトでは 11 です。

より低い値でも再試行が尽きたことを意味する場合があります: Claude Code がストリーミングの失敗後にリクエストを再発行するたびに、`attempt` は `1` から再び開始されるためです。

セッションが回復したものと停止したものを区別するには、イベントを `session.id` でグループ化し、エラーの後に後続の `api_request` イベントが存在するかどうかを確認します。

### イベント分析

イベントデータは Claude Code インタラクションに関する詳細な洞察を提供します:

**ツール使用パターン**: ツール結果イベントを分析して以下を特定します:

* 最も頻繁に使用されるツール
* ツール成功率
* 平均ツール実行時間
* ツールタイプ別のエラーパターン

**パフォーマンス監視**: API リクエスト期間とツール実行時間を追跡して、パフォーマンスボトルネックを特定します。

### 入力トークンを OpenTelemetry GenAI セマンティック規約にマッピングする

Claude Code は、入力トークン数を API レスポンスの usage ブロックに表示されるとおりにエクスポートするため、これらの値には [プロンプトキャッシュ](https://code.claude.com/docs/ja/prompt-caching.md) から読み取られたトークンやキャッシュに書き込まれたトークンは含まれません:

* [`claude_code.llm_request`](#span-attributes) スパンと [`api_request`](#api-request-event) イベントの `input_tokens`
* [`claude_code.token.usage`](#token-counter) メトリクスの `"input"` タイプ

Claude Code は `gen_ai.usage.*` 属性を設定しません。[OpenTelemetry GenAI セマンティック規約](https://github.com/open-telemetry/semantic-conventions-genai) では、`gen_ai.usage.input_tokens` にはキャッシュから読み取られたトークンとキャッシュに書き込まれたトークンを含めるべきとされています。その合計を計算するには:

* スパンまたはイベントから: `input_tokens`、`cache_read_tokens`、`cache_creation_tokens` を合計します
* `claude_code.token.usage` メトリクスから: その `"input"`、`"cacheRead"`、`"cacheCreation"` タイプを合計します

規約では、キャッシュ読み取りとキャッシュ書き込みに対して個別の属性も定義されています:

* `cache_read_tokens` は `gen_ai.usage.cache_read.input_tokens` に対応します
* `cache_creation_tokens` は `gen_ai.usage.cache_write.input_tokens` に対応します。古いバージョンの規約ではキャッシュ書き込み属性の名前が `gen_ai.usage.cache_creation.input_tokens` となっているため、バックエンドが想定する名前を使用してください。

## 監査セキュリティイベント

OpenTelemetry イベントは Claude Code アクティビティの監査データソースです。すべてのイベントは、ツール呼び出し、MCP アクティビティ、権限決定をそれらをトリガーしたユーザーに結び付ける ID 属性を持ち、OTLP ログエクスポーターは、これらのイベントを OTLP レシーバーを持つセキュリティ情報およびイベント管理（SIEM）プラットフォーム、または SIEM にフォワードする OpenTelemetry Collector に配信できます。

### 属性アクションをユーザーに関連付ける

各イベントの [標準属性](#standard-attributes) には、認証されたユーザーの ID が含まれます：Claude アカウントでサインインしている場合は `user.email`、`user.account_uuid`、`user.account_id`、および `organization.id`、さらに [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) では、セッション自体の認証情報がそれらを持つ場合、`user.id` とセッションごとの `session.id`。`user.id` はインストールスコープの識別子です。ただし、[Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッションでは `/login` を通じてサインインしている場合、ゲートウェイが発行したトークンからの IdP サブジェクトです。

開発者が開始したセッションでは、MCP ツール呼び出し、Bash コマンド、ファイル編集はその開発者に属性付けられます。Claude Code は個別のサービスアカウントの下では機能しません。各イベントに記録される ID は、開発者自身の Claude アカウント、または [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) セッションでの開発者の IdP ID です。Claude Tag チャネルセッションでは、Claude はあなたの組織の [共有 ID](https://code.claude.com/docs/ja/cloud-environments.md#set-the-environment-a-claude-tag-channel-uses) として機能します。

Claude Code が直接 API キーで認証する場合、または Amazon Bedrock、Google Cloud の Agent Platform、または Microsoft Foundry に対して認証する場合、セッションに Claude アカウントはなく、`user.id` と `session.id` のみが入力されます。これらのデプロイメントでは、`OTEL_RESOURCE_ATTRIBUTES` を使用してユーザー ID を自分で添付し、[管理設定](#administrator-configuration) ファイルまたはローンチラッパーを通じてユーザーごとに設定します。Claude apps gateway セッションはこれを必要としません：[標準属性](#standard-attributes) を参照して、それらのエクスポートが持つ ID を確認してください。

```bash theme={null}
export OTEL_RESOURCE_ATTRIBUTES="enduser.id=jdoe@example.com,enduser.directory_id=S-1-5-21-..."
```

### MCP アクティビティを監査する

完全なコール詳細で MCP サーバーアクティビティをキャプチャするには、ログエクスポーターを有効にし、`OTEL_LOG_TOOL_DETAILS=1` を設定します。その後、各 MCP 操作は、標準 ID 属性と共にサーバー名、ツール名、呼び出し引数を含む構造化イベントを生成します：

| イベント | MCP に対して記録するもの |
| - | - |
| `mcp_server_connection` | `server_name`、`transport_type`、`server_scope`、およびエラー詳細を含むサーバー接続、切断、接続失敗 |
| `tool_result` | `tool_name` および `mcp_server_scope` を含む各 MCP ツール呼び出し、`mcp_server_name` および `mcp_tool_name` を含む `tool_parameters` ペイロード、および呼び出し引数を含む `tool_input` ペイロード |
| `tool_decision` | 呼び出しが許可されたか拒否されたか、および決定が設定、フック、またはユーザーから来たかどうか、および `mcp_server_name` と `mcp_tool_name` を含む `tool_parameters` ペイロード |

`OTEL_LOG_TOOL_DETAILS` がない場合、これらのイベントは識別詳細を削除します：

* `tool_result`：`mcp_server_scope` と、ユーザー設定サーバーの場合はリテラル `"mcp_tool"` に秘匿化された `tool_name` を保持し、引数コンテンツを省略します。Claude Desktop の組み込みサーバーの場合、Claude Desktop が所有するセッションでは、`tool_parameters` 内の `mcp_server_name`/`mcp_tool_name` ペアも保持します。これは `tool_decision` と同じホスト作成例外です
* `tool_decision`：`tool_source` と、ユーザー設定サーバーの場合はリテラル `"mcp_tool"` に秘匿化された `tool_name` を保持し、引数コンテンツを省略します。Claude Desktop の組み込みサーバーの場合、Claude Desktop が所有するセッションでは、`tool_parameters` 内の `mcp_server_name`/`mcp_tool_name` ペアも保持します
* `mcp_server_connection`：`server_name` とエラーメッセージを省略しますが、`is_plugin`、`plugin_id_hash`、および `plugin.name` を保持し、Anthropic 以外のプラグイン名はリテラル `"third-party"` に秘匿化されるため、プラグイン提供サーバーは詳細ログなしで区別可能なままです

### セキュリティの質問をイベントにマップする

`safety_event` の行は、v2.1.307 から v2.1.311 までのバージョンで、[このイベントをまだ送信する](#safety-event) セッションにのみ適用されます。

検出ルール向けに、次の表にシグナルと、クエリ対象のイベントおよび属性を示します：

| シグナル | イベント | キー属性 |
| - | - | - |
| ツール呼び出しが許可または拒否されたこと、および設定、フック、ユーザーなど、その決定の出所 | [`tool_decision`](#tool-decision-event) | `decision`、`source`、`classifier_verdict`、`permission_mode`、`tool_name`；`OTEL_LOG_TOOL_DETAILS=1` を設定した場合は `tool_parameters` |
| どのチェックがツール呼び出しを拒否したか、またはその呼び出しに権限プロンプトを必要としたか | `category` がチェック名（`"managed_policy"`、`"permission_rule"`、`"hook"`、`"auto_mode_block"` など）を示す [`safety_event`](#safety-event)。実行されなかった呼び出しでは `decision` は `"reject"` です。一部の呼び出しには [safety event がありません](#calls-without-a-safety-event) | `category`、`decision`、`reason_code`、`rule_source`、`tool_name`、`tool_use_id` |
| auto モードの分類器がツール呼び出しを許可またはブロックした、または Claude Code が分類器の判定なしに呼び出しを拒否した | `classifier_verdict` が存在する [`tool_decision`](#tool-decision-event)。判定なしの拒否の場合、`classifier_verdict` は `"no_verdict"` または `"unavailable"` です | `classifier_verdict`、`permission_mode`、`tool_name`；`OTEL_LOG_TOOL_DETAILS=1` を設定した場合は `classifier_category` |
| 権限モードのエスカレーション | `permission_mode_changed` | `from_mode`、`to_mode`、`trigger` |
| サブエージェントによる呼び出しを含め、各ツール呼び出しがどの権限モードでチェックされたか | [`tool_decision`](#tool-decision-event) | `permission_mode`、`session.id` |
| ポリシーフックがアクションをブロック | `hook_execution_complete`（呼び出しや `tool_use_id` には紐付けられません） | `hook_event`、`num_blocking` |
| フックが拒否したツール呼び出し | `decision` が `"reject"` かつ `source` が `"hook"` である [`tool_decision`](#tool-decision-event) | `decision`、`source`、`tool_use_id` |
| フックがどの結果またはターン終了をブロックしたか | `category` が `"hook_review"` である [`safety_event`](#safety-event) | `category`、`hook_event`；ツール呼び出しの場合は `tool_use_id` |
| サンドボックスのネットワークプロキシが Bash または PowerShell コマンドからの接続またはリクエストを拒否した | `sandbox_violation_count` が存在し、`"0"` ではない [`safety_event`](#safety-event) | `sandbox_violation_count`、`category`、`sandbox_enabled`、`tool_use_id` |
| ログイン、ログアウト、認証失敗 | `auth` | `action`、`success`、`error_category` |
| MCP サーバー接続または失敗 | `mcp_server_connection` | `status`、`server_name`、`is_plugin`、`error_code` |
| プラグインがインストールされ、そのソース | `plugin_installed` | `plugin.name`、`marketplace.name`、`marketplace.is_official` |
| 実行されたコマンドとタッチされたファイル | `tool_result`（実行）または `tool_decision`（拒否）（`OTEL_LOG_TOOL_DETAILS=1` の場合） | `tool_parameters`；`tool_input`（`tool_result` のみ） |
| マシンが実行する管理設定ソース、そのポリシーヘルパーが正常かどうか、およびマシンが起動を拒否した理由 | `managed_settings_resolved` | `managed_settings.trigger`、`managed_settings.sources`、`managed_settings.source_behavior`、`managed_settings.helper.state`、`error.type`；`managed_settings.settings` および `managed_settings.resolved_sha256`（`OTEL_LOG_MANAGED_SETTINGS=1` の場合） |

Claude Code は生のイベントストリームのみを出力します。異常検出、ベースライン化、セッション間の相関、アラートは SIEM または可観測性バックエンドの責任です。

### 送信経路を管理コントロールとイベントにマップする

次の表は、セッションの内容をマシン外に持ち出す可能性のある経路とローカル保持を、それらを制限する [管理設定](https://code.claude.com/docs/ja/managed-settings.md) のキー、およびそれらを記録するイベントと対応付けたものです。`/feedback` レポートなど、Claude Code 自体が Anthropic に送信するものについては、[データの使用](https://code.claude.com/docs/ja/data-usage.md) を参照してください。各名前はそれぞれのリファレンス項目にリンクしており、そこに値とデフォルトが記載されています。

| 経路 | 管理コントロール | イベント |
| - | - | - |
| Bash および PowerShell のコマンド | [`sandbox.enabled`](https://code.claude.com/docs/ja/settings-reference#sandbox-enabled)、[`sandbox.failIfUnavailable`](https://code.claude.com/docs/ja/settings-reference#sandbox-failifunavailable)、[`sandbox.allowUnsandboxedCommands`](https://code.claude.com/docs/ja/settings-reference#sandbox-allowunsandboxedcommands)、[`sandbox.network.allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly)、[`sandbox.network.allowedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains) | [`tool_decision`](#tool-decision-event)、[`tool_result`](#tool-result-event) |
| MCP サーバー | [`allowedMcpServers`](https://code.claude.com/docs/ja/settings-reference#allowedmcpservers)、[`allowManagedMcpServersOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedmcpserversonly)、[`deniedMcpServers`](https://code.claude.com/docs/ja/settings-reference#deniedmcpservers)、[`managed-mcp.json`](https://code.claude.com/docs/ja/managed-mcp) | [`mcp_server_connection`](#mcp-server-connection-event)、`tool_decision`、`tool_result` |
| フック | [`allowManagedHooksOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedhooksonly)、[`allowedHttpHookUrls`](https://code.claude.com/docs/ja/settings-reference#allowedhttphookurls) | [`hook_registered`](#hook-registered-event)、[`hook_execution_start`](#hook-execution-start-event)、[`hook_execution_complete`](#hook-execution-complete-event) |
| プラグイン | [`strictKnownMarketplaces`](https://code.claude.com/docs/ja/settings-reference#strictknownmarketplaces)、[`disableSideloadFlags`](https://code.claude.com/docs/ja/settings-reference#disablesideloadflags)、[`syncClaudeAiPlugins`](https://code.claude.com/docs/ja/settings-reference#syncclaudeaiplugins)、[`syncClaudeAiSkills`](https://code.claude.com/docs/ja/settings-reference#syncclaudeaiskills) | [`plugin_installed`](#plugin-installed-event)、[`plugin_loaded`](#plugin-loaded-event) |
| [WebFetch](https://code.claude.com/docs/ja/permissions.md#webfetch) | [`permissions.deny`](https://code.claude.com/docs/ja/settings-reference#permissions-deny)、[`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedpermissionrulesonly) | `tool_decision`、`tool_result` |
| Artifact など、claude.ai にアップロードするツール | `permissions.deny`、[`enableArtifact`](https://code.claude.com/docs/ja/settings-reference#enableartifact) | `tool_decision`、`tool_result` |
| Remote Control | [`disableRemoteControl`](https://code.claude.com/docs/ja/settings-reference#disableremotecontrol) | 専用のイベントなし |
| ローカルのトランスクリプト保持 | [`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) | [`retention_sweep`](#retention-sweep-event) |

`allowedHttpHookUrls`、`managed-mcp.json`、およびフックイベントの各項目には、表に示した以上の補足があります：

* **`allowedHttpHookUrls`**：エントリは設定ファイル間でマージされるため、開発者は空の管理リストに追加できます。どのフックを実行するかは `allowManagedHooksOnly` が決定します
* **`managed-mcp.json`**：MCP をオフにするには、[MCP を完全に無効にする](https://code.claude.com/docs/ja/managed-mcp.md#disable-mcp-entirely) を参照してください。Claude Code がこのファイルを読み込んでいることを確認するには、[設定を検証する](https://code.claude.com/docs/ja/managed-mcp.md#validate-the-configuration) を参照してください
* **フックイベント**：Claude Code は `hook_execution_start` と `hook_execution_complete` をフックイベントごとに 1 回ログに記録し、一致するすべてのフックを対象とします。`OTEL_LOG_TOOL_DETAILS=1` だけでは HTTP フックの URL は記録されません。フックの設定は `hook_definitions` にのみ表示され、これには詳細なベータトレースも必要です

`OTEL_LOG_TOOL_DETAILS=1` は、これらのイベントにコマンド文字列、サーバー名とツール名、およびツール入力を追加します。この詳細にはセッション自体と同じ機密コンテンツが含まれる可能性があるため、コレクターがそのコンテンツを保持することが承認されている場合にのみ有効にしてください。

### 保持スイープを確認する

すべてのマシンに同じ保持期間を適用するには、[管理設定](https://code.claude.com/docs/ja/managed-settings.md) で [`cleanupPeriodDays`](https://code.claude.com/docs/ja/settings-reference#cleanupperioddays) を設定します。マシンがその値でスイープを実行していることを確認するには、[`retention_sweep`](#retention-sweep-event) イベントを収集します。`period_days` とカウンターは文字列であるため、比較する前に数値にキャストしてください。

| マシンが報告する内容 | 意味 |
| - | - |
| `result` が `"skipped"` | Claude Code がスイープを一時停止しました。原因は `skip_reason` に示されます |
| `used_default` が `"true"`、または `period_days` が管理値と異なる | マシンが管理設定の `cleanupPeriodDays` を適用していません |
| `error_count` が 0 より大きい | スイープがファイルの一覧表示または削除中にエラーに遭遇したため、保持期間を過ぎたデータが残っている可能性があります |
| `files_past_cutoff` が 0 より大きい | スイープが保持期間を過ぎたファイルの削除に失敗したか、古い同期済みのスキルおよびプラグインのフォルダーを検出しました。`error_count` と合わせて確認してください |
| イベントなし | それ自体は失敗ではありません |

意図どおりに動作しているマシンでも、次のような理由でイベントが発生しないことがあります：

* **誰も Claude Code を起動しない**：スイープは実行されず、マシンは次回の起動までデータを保持します
* **セッションが開いたままになっている**：Claude Code はセッションごとに最大 1 回しかスイープを実行しません
* **セッションが早期に終了する**：セッション終了時に完了していないスイープは何も出力せず、予期しないエラーで停止したスイープも同様です

スイープはすべてのパスを対象とするわけではありません。残るものは [削除するまで保持されるもの](https://code.claude.com/docs/ja/claude-directory.md#kept-until-you-delete-them) に一覧があり、その削除方法は [ローカルデータを消去する](https://code.claude.com/docs/ja/claude-directory.md#clear-local-data) で説明しています。

### SIEM にイベントを送信する

[Enterprise Admin Console のコレクター](#administrator-configuration) にエクスポートするセッションでは、これらの手順をスキップし、そのコレクターから SIEM にイベントをフォワードしてください。

`OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` を SIEM の OTLP レシーバーに、または SIEM のネイティブ取り込み API にフォワードする OpenTelemetry Collector に指定します。以下の管理設定の例は、MCP および Bash 監査のための完全なツール詳細を有効にして、イベントのみをエクスポートします：

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_EXPORTER_OTLP_LOGS_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_LOGS_ENDPOINT": "https://siem.example.com:4318/v1/logs",
    "OTEL_EXPORTER_OTLP_HEADERS": "Authorization=Bearer your-siem-token"
  }
}
```

イベントが到着したことを確認するには、この設定で実行されているセッションでプロンプトを送信し、SIEM で `claude_code.user_prompt` イベントを確認します。何も到着しない場合は、`claude --debug-file <path>` で Claude Code を起動し、そのログで `[3P telemetry]` エクスポートエラーを確認します。

## バックエンドに関する考慮事項

メトリクス、ログ、トレースバックエンドの選択により、実行できる分析のタイプが決まります:

### メトリクス用のバックエンド

* **時系列データベース**: レート計算、集約メトリクス
* **カラムナーストア**: 複雑なクエリ、一意のユーザー分析
* **フル機能の可観測性プラットフォーム**: 高度なクエリ、可視化、アラート

### イベントとログ用のバックエンド

* **ログ集約システム**: 全文検索、ログ分析
* **カラムナーストア**: 構造化イベント分析
* **フル機能の可観測性プラットフォーム**: メトリクスとイベント間の相関

### トレース用のバックエンド

分散トレースストレージとスパン相関をサポートするバックエンドを選択します:

* **分散トレースシステム**: スパン可視化、リクエストウォーターフォール、レイテンシー分析
* **フル機能の可観測性プラットフォーム**: トレース検索とメトリクスおよびログとの相関

日次/週次/月次アクティブユーザー (DAU/WAU/MAU) メトリクスが必要な組織の場合は、効率的な一意値クエリをサポートするバックエンドを検討してください。

## サービス情報

すべてのメトリクスとイベントは、以下のリソース属性でエクスポートされます:

* `service.name`: ターミナルセッションの場合は `claude-code`、[Claude Desktop アプリ](https://code.claude.com/docs/ja/desktop.md)のコードタブから開始されたローカルセッションの場合は `claude-code-desktop`
* `service.version`: 現在の Claude Code バージョン、またはローカルのコードタブセッションの場合は Desktop アプリバージョン
* `os.type`: オペレーティングシステムタイプ (例: `linux`、`darwin`、`windows`)
* `os.version`: オペレーティングシステムバージョン文字列
* `host.arch`: ホストアーキテクチャ (例: `amd64`、`arm64`)
* `host.name`、`host.id`: マシンの名前と ID。デフォルトではオフです。[セッションが実行されたマシンを特定する](#identify-the-machine-a-session-ran-on)を参照してください。
* `wsl.version`: WSL バージョン番号 (Windows Subsystem for Linux で実行している場合のみ存在)
* メーター名: `com.anthropic.claude_code`

`service.name = claude-code` でフィルタリングするコレクターパイプラインまたはダッシュボードがある場合は、ローカルのコードタブセッションからのテレメトリもキャプチャするために、フィルターに `claude-code-desktop` を追加してください。

## ROI 測定リソース

テレメトリセットアップ、コスト分析、生産性メトリクス、自動レポート生成を含む Claude Code の投資収益率（ROI）測定に関する包括的なガイドについては、[Claude Code ROI 測定ガイド](https://github.com/anthropics/claude-code-monitoring-guide)を参照してください。このリポジトリは、すぐに使用できる Docker Compose 設定、Prometheus と OpenTelemetry セットアップ、Linear などのツールと統合された生産性レポート生成テンプレートを提供します。

## セキュリティとプライバシー

* バックエンドへの OpenTelemetry エクスポートはオプトイン方式で、明示的な設定が必要です。Anthropic が別途収集する運用テレメトリとその無効化方法については、[データの使用](https://code.claude.com/docs/ja/data-usage.md#telemetry-services)を参照してください
* デフォルトでは、生のファイル内容やコードスニペットはメトリクスやイベントに含まれません。`OTEL_LOG_TOOL_DETAILS` や `OTEL_LOG_RAW_API_BODIES` などの変数を設定すると、イベントにそれらが含まれる場合があります。トレーススパンは別のデータ経路です。後述の `OTEL_LOG_TOOL_CONTENT` の項目を参照してください
* OAuth で認証している場合、`user.email` がテレメトリ属性に含まれます。これは設定した OTel エンドポイントにのみ送信され、Anthropic に送信されることはありません。組織にとってこれが懸念事項となる場合は、テレメトリバックエンドと連携してこのフィールドをフィルタリングまたは秘匿化してください
* ユーザーのプロンプト内容はデフォルトでは収集されません。記録されるのはプロンプトの長さのみです。プロンプト内容を含めるには、`OTEL_LOG_USER_PROMPTS=1` を設定します。有効にすると、次のようになります。
  * `user_prompt` イベントは、プロンプトテキストを `prompt` と [`prompt_text`](#user-prompt-event) の 2 つの属性で保持します。コレクターで属性名によってイベントのプロンプトテキストを削除またはマスクする場合は、ルールで両方の属性を指定してください

    次の OpenTelemetry Collector の `attributes` プロセッサーは、これを指定したパイプラインで両方の属性を削除します。

    ```yaml theme={null}
    processors:
      attributes/drop-prompt-text:
        actions:
          - key: prompt
            action: delete
          - key: prompt_text
            action: delete
    ```

  * [トレース](#traces-beta)がオンの場合、`claude_code.interaction` スパンはその `user_prompt` 属性でプロンプトテキストを保持します

  * 詳細なベータトレースでは、スパンは各リクエストとともに送信される新しいユーザーメッセージ、ツール結果、システムリマインダー、システムプロンプトのテキスト、およびモデルの出力も保持します。各属性の一覧は[詳細なベータトレースにおけるコンテンツ属性](#new-context-gates)を参照してください。`claude_code.system_prompt` イベントは完全なシステムプロンプトを保持します
* アシスタントの応答テキストはデフォルトでは収集されません。記録されるのは応答の長さのみです。応答テキストを含めるには、`OTEL_LOG_ASSISTANT_RESPONSES=1` を設定します。Claude Code からのすべての OpenTelemetry データと同様に、応答テキストは設定した OTel エンドポイントにのみ送信され、Anthropic に送信されることはありません。この変数が未設定の場合は `OTEL_LOG_USER_PROMPTS` がフォールバックとして使用されるため、イベントにプロンプト内容を含め、応答内容を含めたくない場合は `OTEL_LOG_ASSISTANT_RESPONSES=0` を設定してください。詳細なベータトレースでは、`claude_code.llm_request` スパンは引き続き [`response.model_output`](#new-context-gates) でモデルの出力を保持し、これはこの変数ではなく `OTEL_LOG_USER_PROMPTS` に従います
* ツールの入力引数とパラメーターはデフォルトではログに記録されません。これらを含めるには、`OTEL_LOG_TOOL_DETAILS=1` を設定します。Claude Desktop の組み込みサーバーについては、Claude Desktop が所有するセッションにおいて、このフラグがオフの場合でも、`tool_decision` と `tool_result` は `mcp_server_name`/`mcp_tool_name` のペアを保持します。これらは引数の内容ではなく、ホストが定めた名前です。このデータは設定した OTEL エンドポイントにのみ送信され、Anthropic に送信されることはありません。引数には機密性の高い値が含まれる可能性があるため、必要に応じてテレメトリバックエンドでこれらの属性をフィルタリングまたは秘匿化するよう設定してください。有効にすると、次のようになります。
  * `tool_result` および `tool_decision` イベントには、Bash コマンド、MCP サーバー名とツール名、スキル名を含む `tool_parameters` 属性が含まれます。`full_command` などのフィールドは切り詰められずに出力されます
  * `tool_result` イベントには、さらにファイルパス、URL、検索パターン、その他の引数を含む `tool_input` 属性が含まれます。512 文字を超える個々の値は切り詰められ、合計は約 4 K 文字に制限されます
  * `user_prompt` イベントには、カスタムコマンド、プラグインコマンド、MCP コマンドの `command_name` がそのまま含まれます
  * [コストとトークンのカウンター](#cost-counter)、および `api_request`、`api_error`、`api_refusal` イベントは、その帰属属性に実際のエージェント名、スキル名、プラグイン名、MCP サーバー名とツール名を保持します
  * `claude_code.tool` スパンは、`file_path` などの入力から派生した属性を保持します。詳細なベータトレースでは、[`tool_input`](#new-context-gates) 属性も保持します
* ツールのコンテンツは、デフォルトではトレーススパンに記録されません。これを含めるには、`OTEL_LOG_TOOL_CONTENT=1` を設定します。すると、`claude_code.tool` スパンは、生のファイル内容、Bash コマンドの出力、および MCP ツール、WebFetch、WebSearch が返す内容を含む [`tool.output` スパンイベント](#tool-output-span-event)を保持します。これらは属性ごとにコンテンツ制限（デフォルトは 60 KB）で切り詰められます。MCP ツール、WebFetch、WebSearch の結果には Claude Code v2.1.283 以降が必要です。ツールのコンテンツは、[スパンごとにゲートが異なる `new_context`](#new-context-gates) を通じてもスパンに含まれます。必要に応じてテレメトリバックエンドでこれらの属性をフィルタリングまたは秘匿化するよう設定してください
* 生の Anthropic Messages API のリクエストボディとレスポンスボディは、デフォルトではログに記録されません。これらを含めるには、シェル、ユーザー設定、または管理設定で `OTEL_LOG_RAW_API_BODIES` を設定します。[プロジェクト設定とローカル設定](https://code.claude.com/docs/ja/settings-reference.md#variables-claude-code-ignores-in-env)では無視されます。

  ボディには、システムプロンプト、これまでのすべてのユーザーとアシスタントのターン、ツール結果を含む会話履歴全体が含まれる可能性があります。これを有効にすることは、他の `OTEL_LOG_*` コンテンツフラグで明らかになるすべての内容に同意することを意味します。Claude Code は、他の設定にかかわらず、これらのボディから Claude の拡張思考の内容を常に秘匿化します。設定する値によって、Claude Code がボディを配信する方法が決まります。

  * `=1` の場合、Claude Code は API 呼び出しごとに `api_request_body` および `api_response_body` ログイベントを出力します。イベントの `body` 属性は JSON シリアライズされたペイロードを保持し、コンテンツ制限（デフォルトは 60 KB）で切り詰められます
  * `=file:<dir>` の場合、Claude Code は切り詰められていないボディをそのディレクトリ配下の `.request.json` ファイルと `.response.json` ファイルに書き込み、イベントはインラインのボディの代わりに `body_ref` パスを保持します。このディレクトリは、テレメトリストリーム経由ではなく、ログコレクターまたはサイドカーで送信してください。

    成功したレスポンスごとに、Claude Code はそのディレクトリ内の `index.jsonl` にも 1 行を追記し、レスポンスファイルを、それを生成したリクエストファイルおよびそれが変換されたトランスクリプトのメッセージと関連付けます。各行にメッセージの内容は含まれず、そのフィールドは [API レスポンスボディイベント](#api-response-body-event)のセクションに記載されています。インデックスファイルには Claude Code v2.1.274 以降が必要です
* [Code Mode](https://code.claude.com/docs/ja/code-mode.md#trace-calls-from-code) では、`OTEL_LOG_TOOL_CONTENT` と `OTEL_LOG_TOOL_DETAILS` を生のボディとは別に確認してください。いずれかを設定すると、コードが読み取ったものの Claude に返さなかった出力をバックエンドが受信する可能性があり、そうした出力はボディに含まれない場合があります
* マシンの名前と ID はデフォルトでは含まれません。これらを `host.name` および `host.id` として含めるには、[`OTEL_RESOURCE_INCLUDE_HOST=1`](#identify-the-machine-a-session-ran-on) を設定します。ホスト名には個人の名前が含まれることが多く、`host.id` はマシンの永続的な識別子です。この変数を管理設定で設定する場合は、Claude Code が通知を表示しないため、それらのマシンを使用する人にその旨を伝えてください。

## Amazon Bedrock での Claude Code の監視

Amazon Bedrock での Claude Code 使用状況監視ガイダンスの詳細については、[Claude Code 監視実装（Amazon Bedrock）](https://github.com/aws-solutions-library-samples/guidance-for-claude-code-with-amazon-bedrock/blob/main/assets/docs/MONITORING.md)を参照してください。
