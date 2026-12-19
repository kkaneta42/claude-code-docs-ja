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

# セルフホスト型 Agent Proxy のリクエストフックと秘匿化

> セルフホスト型 Agent Proxy 用のリクエストフックを作成する、プロキシのチェックでヘッダーとクエリの値を秘匿化する、またはリクエストからヘッダーを削除します。

[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を通過するリクエストをブロックまたは応答するリクエストフックを作成、テスト、インストールします。また、プロキシが Anthropic に送信するチェックで[ヘッダーとクエリの値を秘匿化](#redact-or-strip-header-and-query-values)したり、リクエストからヘッダーを削除したりすることもできます。

## リクエストフック

リクエストフックは、`SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` 環境変数が指定するフォルダー内にある、`request` という名前の 1 つのオプションの実行可能ファイルです。これはプログラム、またはインタープリターがプロキシのマシン上にあるスクリプトです。フックは Anthropic がリクエストをチェックする前に実行され、リクエストをブロックしたり、リクエストに応答したりできます。すべてのルールを 1 つのフックにまとめ、リクエストのホストによってルールを選択します。

プロキシは、`api.anthropic.com` 以外のホストへのリクエストに対して、任意のポートで、IPv4 アドレスも含め、プレーン HTTP リクエストに対してもフックを実行します。フックの対象となるすべての接続を復号します。443 以外のポートでは、クライアントが TLS ハンドシェイクでトンネルを開始する場合を除き、トンネルはプレーン HTTP として扱われます。

## リクエストフックの配置場所

Agent Proxy は起動時に一度だけリクエストフックを探し、`SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` 環境変数がその場所を示している場合にのみフックを実行します。

VM または Kubernetes で、この変数を設定してフックをインストールします。

* **VM の場合**: [Agent Proxy をサービスとして実行する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service)の説明に従い、プロキシのユニット（systemd サービスファイル）に変数を追加します。フックを 755 `root:root` で、`/etc/agent-proxy/hooks` などのモード 755 `root:root` のフォルダーにインストールし、プロキシのアカウントが実行はできても変更はできないようにします。
* **Kubernetes の場合**: Pod spec の `env` に変数を追加します。イメージ内にフォルダーを作成し、`immutable: true` が指定された ConfigMap から、`subPath: request` と `defaultMode: 0755` を使用して、単一のファイル `request` としてフックをそのフォルダーにマウントします。

`request` が実行ビットを持つ通常ファイルでない場合、プロキシは起動を拒否します。また、フォルダー、`request`、またはそれらの上位にあるいずれかのディレクトリがグループまたは全員から書き込み可能な場合、あるいは root とプロキシのアカウント以外が所有している場合にも起動を拒否します。フォルダーまたは `request` が存在しない場合、プロキシはフックなしで起動し、`agent_proxy_hook_missing` をログに記録します。

## リクエストフックが読み取る内容

Agent Proxy は、プロキシのアカウントとして、引数なし、シェルなし、作業ディレクトリを `/` としてリクエストフックを実行します。フックは標準入力から HTTP/1.1 形式でリクエストを読み取ります。

* **リクエスト行**: スキーム、ホスト、ポートを含む絶対形式のターゲットです。例: `GET https://git.example.com:443/org/repo/info/refs?service=git-upload-pack HTTP/1.1`。ホストは小文字で、末尾のドットはなく、国際化ドメイン名は punycode（`xn--`）で表されます。クエリには、秘匿化されたパラメーターも含め、実際の値が入ります。
* **ヘッダー**: `Host` に続いて、セッションが送信したヘッダーが入ります。ただし `Proxy-Authorization` と `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` に含まれるヘッダーは除きます。セッションの `Authorization` と秘匿化されたヘッダーは実際の値で渡されます。繰り返されたヘッダーは、プロキシが転送する値を持つ 1 行として渡されます。
* **ボディ**: 空行の後に、[`SELF_HOSTED_AGENT_PROXY_HOOK_MAX_BODY_BYTES`](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference#proxy-settings) の上限まで渡されます。チャンク形式のボディは 1 つのチャンクとして渡されます。上限を超えるボディはフックに対してのみ切り詰められ、プロキシはボディ全体を転送します。ボディの到着が遅すぎる場合、プロキシはフックを実行せずに 503 を返します。

フックの環境には 3 つの変数があります: `PATH=/usr/local/bin:/usr/bin:/bin`、`CLAUDE_AGENT_PROXY_REQUEST_ID`、そして `1` または `0` に設定された `CLAUDE_AGENT_PROXY_BODY_TRUNCATED` です。フックは[セッションの認証情報](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#request-details-in-each-check)を受け取りません。

## リクエストフックの応答方法

リクエストフックは終了コードで応答します。

* **0 は通過**: フックがない場合と同様に、Anthropic がリクエストをチェックします。フックは標準入力を最後まで読み取る必要はありません。
* **2 はブロック**: セッションは 403 を受け取り、フックが標準エラーに書き込んだ内容がボディになります。フックがそこに何も書き込まなかった場合、ボディは空になります。終了コード 0 または 2 の場合、プロキシは標準出力を無視します。
* **3 は応答**: プロキシは、フックが標準出力に書き込んだ内容をバイト単位でそのまま、レスポンス全体としてセッションに送信し、その後接続を閉じます。プロキシは何も追加せず、出力が空でないことだけをチェックするため、完全な HTTP/1.1 レスポンスを書き込んでください。
* **それ以外はすべて 503 を返す**: 他の終了コード、シグナル、出力のない終了コード 3、または[タイムアウト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#proxy-settings)内に終了しない場合です。タイムアウト時、プロキシはフックのプロセスグループを強制終了します。リクエストが Anthropic のチェックにフォールバックすることはありません。

フックの応答によって、リクエストに認証情報を追加したり、ヘッダーを変更したり、プロキシの送信先を変更したりすることはできません。

## リクエストフックのルール

リクエストフックを作成する際は、次のルールに従ってください。

* **信頼できるフックのみをインストールする**: フックは各セッションの `Authorization` とボディを参照でき、鍵を含むプロキシ自身のファイルを読み取ることもできます。それらをログに記録したり保存したりさせないでください。
* **フェイルクローズにする**: フックが起動したプログラムが強制終了された場合でも、終了コード 0 はリクエストを通過させます。すべての読み取りとコマンドに `|| exit 1` を付け、パイプラインは避けてください。`sh` ではパイプラインのステータスは最後のコマンドのステータスのみだからです。`grep` では、終了コード 1 のみを不一致として扱ってください。
* **プロキシが転送するとおりに解析する**: 入力をバイトとして読み取り、行の分割は CRLF のみで行い、リクエスト行の分割は ASCII スペースのみで行います。Go では `url.ParseQuery` でクエリを解析し、エラーが返された場合はリクエストをブロックします。ルールがボディをチェックする場合は、`Content-Length` ヘッダーがなくてもボディを読み取ってください。チャンク形式のボディにはこのヘッダーがないためです。
  * **1 回で読み取る**: リクエスト行の後、チェックするヘッダーとボディを 1 つのコマンドで読み取ってください。標準入力を後から読み取ると、それらを読み逃す可能性があるためです。
* **サーバーによって解釈が異なるクエリ**: ルールがクエリをチェックする場合は、解析する前に、生の `#` または `;`、`0x7F` を超えるバイト、または不正なパーセントエスケープを含むクエリをブロックしてください。ルールがパラメーターをチェックする場合は、そのパラメーターが繰り返されているクエリもブロックしてください。

### フックが照合するメソッド、ホスト、パス

リクエストフックのルールは、サーバーがルーティングに使用するものに合わせて照合します。

* **メソッドとパスの上書き**: サーバーは、`X-HTTP-Method-Override` や `X-Original-URL` などのヘッダーで指定されたメソッドやパスを使用することがあります。フックのルールがメソッドやパスで照合する場合、または [Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)にメソッドやパスの制限がある場合は、サーバーが受け付ける上書きヘッダーを[削除](#redact-or-strip-header-and-query-values)してください。たとえば、`X-HTTP-Method*`、`X-Method-Override`、`X-Original-*`、`X-Rewrite-URL` を `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` に列挙します。
* **`_method` パラメーター**: `_method` パラメーターを受け付けるホストについては、そのサーバーがパラメーターを解釈する方法に合わせてルールを照合してください。
* **送信されたとおりのホスト名**: フックはクライアントが送信したホスト名または IPv4 アドレスを受け取るため、あるホスト名に対するルールはその名前のみを対象とします。ブロックがサーバー全体を対象とする必要がある場合は、列挙したホストのみを通過させ、それ以外をブロックしてください。
* **パーセントエンコードされたままのパスとクエリ**: サーバーは、リクエストをルーティングする前に、ターゲットをデコードしたり、ドットセグメント、繰り返されたスラッシュ、`;` パラメーターを削除したり、大文字と小文字を区別しなかったりすることがあります。サーバーがルーティングに使用する形式で照合し、1 回デコードした後もエンコードされたままのパスをブロックするか、列挙したターゲットのみを通過させてそれ以外をブロックしてください。

### フックにおける切り詰められたボディ、応答、速度

リクエストフックを作成する際は、切り詰められたボディ、応答、負荷について計画してください。

* **切り詰められたボディ**: `CLAUDE_AGENT_PROXY_BODY_TRUNCATED` が `1` の場合でも、プロキシはボディ全体を転送します。ルールがボディを読み取る場合は、そのようなリクエストをブロックしてください。
* **どのクライアントに見られてもよい内容のみで応答する**: ブロックや応答はどのセッションのチェックよりも前に行われるため、プロキシに到達できるどのクライアントにも渡してよい内容のみを含めてください。レスポンスに含めるリクエストのテキストはすべてエスケープしてください。
* **高速に保つ**: 同時実行数が `SELF_HOSTED_AGENT_PROXY_HOOK_MAX_PROCESSES` を超えるとリクエストは待機し、[タイムアウト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#proxy-settings)内にどの実行も終了しない場合、プロキシは 503 を返します。

## リクエストフックの例

この例のフックは、`git.example.com` または任意の IPv4 アドレスへの `DELETE` メソッドのリクエストをブロックし、それ以外はすべて通過させます。`SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` 環境変数が[上書きヘッダー](#methods-hosts-and-paths-a-hook-matches) `X-HTTP-Method*`、`X-Method-Override`、`X-Original-*`、`X-Rewrite-URL` を指定していることを前提としています。

```sh theme={null}
#!/bin/sh
read -r method target _ || exit 1
host=${target#*://}
host=${host%%[:/]*}
case "$host" in
git.example.com) ;;
*[!0-9.]*) exit 0 ;;
esac
if [ "$method" = DELETE ]; then
  echo "deletes are blocked by our proxy rules" >&2
  exit 2
fi
exit 0
```

### リクエストフックをテストする

[インストールして内容を確認](#install-a-request-hook)したら、Agent Proxy がそのフックで起動する前にリクエストフックをテストします。コマンド内の `<hooks folder>` は、フックをインストールしたフォルダーのパスに置き換えてください。

プロキシのアカウントとして、2 つの `CLAUDE_AGENT_PROXY_*` 環境変数を設定し、サンプルリクエストをフックにパイプで渡します。

```sh theme={null}
printf '%s\r\n' 'GET https://git.example.com:443/ HTTP/1.1' 'Host: git.example.com' '' | env -i PATH=/usr/local/bin:/usr/bin:/bin CLAUDE_AGENT_PROXY_REQUEST_ID=0 CLAUDE_AGENT_PROXY_BODY_TRUNCATED=0 <hooks folder>/request
```

コマンドの直後に `echo $?` を実行して終了コードを確認します。フックが[タイムアウト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#proxy-settings)より十分短い時間内に 0、2、または 3 で終了すれば、テストは成功です。終了コード 3 の場合は、完全な HTTP レスポンスを書き込んでいる必要があります。

## リクエストフックをインストールする

プロキシは各リクエストで `request` を実行するため、新しいリクエストフックや変更したリクエストフックは、実行中のプロキシがまだ使用していない場所にインストールしてください。

フックをインストールするには、次の手順に従います。

**1. 新しいフォルダーまたは ConfigMap にフックをインストールする**

[リクエストフックの配置場所](#where-a-request-hook-lives)の説明に従い、root が所有する新しいフックフォルダー、または新しい ConfigMap に `request` をインストールします。

**2. フックの内容を確認してテストする**

テスト実行も含め、最初の実行前にフックの内容を確認します。対象は、インストールされた `request` ファイル全体、または ConfigMap の `request` データと、それが実行するすべてのファイルです。[リクエストフックのルール](#rules-for-a-request-hook)に照らして確認した後、[テストします](#test-a-request-hook)。

**3. プロキシがフックを参照するようにする**

`SELF_HOSTED_AGENT_PROXY_HOOKS_DIR` [環境変数](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service)を新しいフォルダーに向けるか、Pod のマウントを新しい ConfigMap に向けて、プロキシを再起動します。プロキシが[ランナーのリース期間より長く](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)停止したままになると、ランナーが終了してセッションが中断される可能性があります。Kubernetes で再起動するには、変更した Pod spec をロールアウトし、[ロールアウトの完了を待ちます](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)。

**4. プロキシのログを確認する**

その起動から `agent_proxy_listening` 行までのプロキシのログに、`agent_proxy_hook_missing` 行がないことを確認します。

**5. テストリクエストを送信する**

セッションから、存在しないパスまたは別の安全なターゲットに対して、フックがブロックまたは応答するリクエストを 1 つ送信します。その `agent_proxy_hook_answered` ログ行の `reason` が `block` または `respond` であることを確認します。403 だけでは、Anthropic のチェックによるものである可能性もあります。

リクエストフックを使用すると、リクエストボディとフックの出力は、プロキシの一時フォルダー `TMPDIR`（デフォルトは `/tmp`）内のファイルを経由します。このフォルダーは信頼できるディスク上に配置し、フックのボディ上限サイズのボディ `SELF_HOSTED_AGENT_PROXY_HOOK_MAX_PROCESSES` 個分と、その出力を格納できる容量を確保してください。

## ヘッダーとクエリの値を秘匿化または削除する

ヘッダーの値を [Anthropic のチェック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#request-details-in-each-check)に含めないようにするには、秘匿化または削除します。クエリの値も、[ベストエフォート](#limits-of-query-redaction)で秘匿化できます。

秘匿化または削除の各設定は環境変数です。値を秘匿化する前に、[バンドルルールへの影響](#effect-of-redaction-on-bundle-rules)を確認してください。その後、プロキシの [systemd サービスファイルまたは Pod spec](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service) で変数を設定し、プロキシを再起動します。

次の表は、各設定でチェック、ホスト、および[リクエストフック](#request-hooks)がそれぞれ受け取る内容を示しています。

| 設定 | Anthropic のチェックが受け取る内容 | ホストとリクエストフックが受け取る内容 |
| :- | :- | :- |
| `SELF_HOSTED_AGENT_PROXY_REDACT_HEADERS` | 列挙された各ヘッダー（値は `redacted-by-agent-proxy`） | 実際の値 |
| `SELF_HOSTED_AGENT_PROXY_REDACT_QUERY_KEYS` | 列挙された各クエリパラメーター（値は `redacted-by-agent-proxy`）。[ベストエフォート](#limits-of-query-redaction)で適用 | 実際の値 |
| `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` | ヘッダーの名前のみ | プロキシが復号するすべてのリクエストから、セッションのヘッダーが削除されます。保存された認証情報が設定するヘッダーは、引き続きホストに渡されます。 |

2 つの秘匿化設定は、リクエストパスや、[プロキシが中継する GitHub トラフィック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays)には適用されません。GitHub トラフィックは値を含んだまま Anthropic に送られます。秘匿化によって、プロキシが転送するリクエスト内の値が変わることはありません。Anthropic 自身のホストへのリクエストでは、秘匿化した内容の実際の値が引き続き Anthropic または[サイトを提供するプロバイダー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#request-details-in-each-check)に届きます。

### クエリの秘匿化の制限

クエリの値の秘匿化はベストエフォートです。たとえば、秘匿化は列挙したパラメーター名に適用されるため、URL の他の場所にあるシークレットは Anthropic のチェックに届きます。そのようなシークレットは、パス内、別のパラメーターの値の中、または[異なる綴りの名前](#names-to-check-before-you-redact-or-strip-a-value)の下にある可能性があります。可能な限り、シークレットを URL に含めないようにしてください。

### 値を秘匿化または削除する前に確認すべき名前

秘匿化または削除の各設定は、`Cookie,X-Api-Key` や `api_key` のようなカンマ区切りの名前のリストを受け取ります。`*` で終わるプレフィックスを受け付けるのは削除設定のみなので、秘匿化設定では各名前を完全な形で列挙してください。ヘッダー名とクエリパラメーター名は、大文字と小文字を区別せずに照合されます。クエリパラメーターについては、`api_key` と `api-key` のように、ツールが送信する綴りをそれぞれ列挙してください。

名前によってはプロキシが起動しなくなったり、ツールが動作しなくなったりするため、列挙する前に各名前を確認してください。

* **秘匿化設定が拒否する名前**: 秘匿化設定に次のいずれかの名前が列挙されている場合、プロキシは起動を拒否します。
  * **ヘッダー**: Anthropic のチェックが読み取るヘッダー、またはリクエストのフレーミングを行うヘッダーです。たとえば `Content-Type`、`Content-Length`、`User-Agent`、`Origin`、またはメソッドやパスの上書きヘッダーです。プロキシは、`*` を含む名前と、すべてのチェックから値を削除する `Authorization` も拒否します。
  * **クエリパラメーター**: `x-id`、`uploadType`、`alt`、`predefinedAcl`（大文字と小文字は問いません）。
* **エンコードされていないクエリ**: クエリの秘匿化が有効な場合、列挙されたパラメーターの隣に生の `;` または `#` を含むクエリに対して、プロキシは 400 を返します。ツールがこれらを `%3B` と `%23` として送信するようにしてください。また、いずれかのパラメーター名、または列挙されたパラメーターの値に不正なパーセントエスケープがある場合も、プロキシは 400 を返します。
* **ツールが必要とするヘッダー**: `SELF_HOSTED_AGENT_PROXY_STRIP_HEADERS` には、セッション内のどのツールも必要としないヘッダーのみを列挙してください。削除は Anthropic API への呼び出しにも適用されるため、`Authorization` を列挙する場合は、[ランナーを直接登録](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)してください。

### 秘匿化がバンドルルールに与える影響

値を秘匿化する前に、[Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)のルールを確認し、ルールが比較する値は秘匿化しないでください。Anthropic のチェックでは、秘匿化された各値の代わりに `redacted-by-agent-proxy` が表示されるため、ルールの動作が変わります。

* **値を比較するルール**: 秘匿化された値を比較してリクエストをブロックするルールは一致しなくなるため、それらのリクエストをブロックしなくなります。
* **否定の比較**: `!=` やその他の否定のテストで記述されたルールは、秘匿化されたヘッダーまたはパラメーターを持つすべてのリクエストに一致します。
* **存在チェック**: ヘッダーまたはパラメーターが存在するかどうかのみをテストするルールは、これまでと同様に動作します。

## 次のステップ

* [セルフホスト型 Agent Proxy が Anthropic に送信する内容](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md): データフロー、リクエストのチェック、API 呼び出し、GitHub トラフィック
* [Agent Proxy リファレンス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md): 設定、終了ステータス、ファイル、ポート、拒否されるアドレス範囲
* [アップデートとトラブルシューティング](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md): 新しいバージョン、鍵、サービング CA、ロールバック、ヘルスチェック、エラーメッセージ
