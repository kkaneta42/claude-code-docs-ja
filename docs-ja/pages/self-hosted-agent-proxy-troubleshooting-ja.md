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

# セルフホスト型 Agent Proxy の更新とトラブルシューティング

> セルフホスト型 Agent Proxy を更新またはロールバックし、キーの漏えいやマシンの侵害に対応し、プロキシが表示するエラーを調べます。

稼働中の[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) を更新する、その Agent Proxy キーやサービング認証局（CA）を置き換える、または更新をロールバックする方法を説明します。インシデントに対処するには、[漏えいした Agent Proxy キーへの対応](#respond-to-a-leaked-agent-proxy-key)または[侵害された Agent Proxy マシンへの対応](#respond-to-an-exposed-agent-proxy-machine)を参照してください。プロキシ、ランナー、またはセッションが失敗する場合は、[セルフホスト型 Agent Proxy のトラブルシューティング](#troubleshoot-the-self-hosted-agent-proxy)を参照してください。

## Agent Proxy の更新またはキーの置き換え

Agent Proxy を更新するには、その Claude Code を更新します。各 Claude Code バージョンは 1 つのプロキシバージョンとその SHA-256 を固定しており、そのバージョンがなければダウンロードし、ハッシュが異なるものは拒否します。プロキシのバージョンが変わるのは、プロキシが再起動したときだけです。

まず、[プロキシをその場で更新するかどうかを確認](#check-whether-to-update-the-agent-proxy-in-place)します。次に、[新しいバージョンに更新](#update-to-a-newer-agent-proxy-version)するか、[Agent Proxy キーを置き換え](#replace-the-agent-proxy-key)ます。[ロールバック](#roll-back-an-agent-proxy-update)する場合を除き、プロキシを古い Claude Code に移さないでください。

> [!WARNING]
>
> [シークレットファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secrets-file-entries)に `identity:` エントリがある場合、新しいプロキシは、現在のプロキシが拒否するクラウド呼び出し（AWS の書き込みやシークレットの読み取りを含む）を許可することがあります。その場で更新する前、または新しいプロキシをセットアップする前に、エントリのホストとプロキシのクラウド ID の付与権限を、プロキシとセッションが必要とするものに限定してください。また、[危険なクラウド呼び出しをブロックする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity)変数も設定してください。

## Agent Proxy をその場で更新するかどうかの確認

アカウント、キーのパス、設定、CA を維持したまま Agent Proxy をその場で更新するのは、次の条件を満たす場合だけにしてください。

* root とプロキシのアカウント以外に、プロキシのプログラム、設定、[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)を変更できるものがないこと。root 以外の別のアカウントがプロキシを制御している場合は、プロキシに新しい Agent Proxy キーを渡すこともしないでください。
* そのアカウントが、プロキシ専用の root 以外のアカウントであり、`sudo` も、root 権限を与えるグループ（ユニットの `Group=` や `SupplementaryGroups=` を通じたものを含む）も持たないこと。[ユニット](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#write-the-agent-proxy-service)とは、プロキシの systemd サービスファイルです。
* そのユニットとドロップインが、何も root として実行しないこと。`PermissionsStartOnly` と、`+` または `!` を含む `Exec` プレフィックスを探してください。

そうでない場合は、専用のマシンに[新しいプロキシをセットアップ](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#set-up-the-self-hosted-agent-proxy)してください。旧プロキシが[侵害されている可能性がある](#respond-to-an-exposed-agent-proxy-machine)場合を除き、ランナーのセッションが新しいプロキシを通じて動作するまで、旧プロキシをそのアカウント、ファイル、キーとともに稼働させたままにしてください。

## 新しい Agent Proxy バージョンへの更新

まずプロキシのすべてのコピーを更新し、その後にランナーを更新します。シークレットファイルに `identity:` エントリがある場合は、[先にそのクラウドアクセスを限定](#update-the-agent-proxy-or-replace-its-key)してください。Kubernetes では、新しい Claude Code を含む新しいプロキシイメージをロールアウトし、[ロールアウトを待ちます](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)。ランナーを更新するには、新しい Claude Code を持つランナーに置き換えてから、[ランナーがプロキシを使用していることを確認](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#check-that-runners-use-the-agent-proxy)します。稼働中のランナーを置き換えると、そのセッションは中断されます。

プロキシの VM で、自分のログインから自分のターミナルで次のコマンドを実行します。これらのコマンドは、ユニットの `ExecStart` にある `claude` をプロキシのアカウントとして実行するため、自分のユニットのアカウントとパスを使用してください。

**1. 現在のバージョンを記録する**

バージョンを出力し、ユニット、設定、リクエストフック、ファイルの所有者とモードとともに、ロールバック用に記録します。

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude --version
```

root として、ユニット、そのドロップイン、およびユニットが指定するフックフォルダーや `EnvironmentFile=` ファイルのコピーを、root だけが読み書きできるフォルダーに保管します。キーファイルと CA ファイルは除外してください。

**2. Claude Code を更新する**

プロキシのアカウントの Claude Code を更新します。

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude update
```

旧バージョンと新バージョンとともに `Successfully updated from` が出力されます。

**3. 新しいプロキシバージョンをダウンロードする**

[`doctor`](#health-checks-for-the-agent-proxy) と同じキーファイルと企業の送信プロキシ設定を使用します。ユニットが `XDG_DATA_HOME` 環境変数を設定している場合は、ここと `doctor` の両方で、`-H` の後に `env XDG_DATA_HOME=<path>` を追加してください。

新しい Claude Code が固定しているプロキシバージョンをダウンロードします。

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude self-hosted-agent-proxy download --key-file /etc/agent-proxy/agent-proxy-key
```

`downloaded` または `already cached:` が出力されます。稼働中のプロキシは、再起動するまでそのバージョンを維持します。

**4. プロキシを再起動して確認する**

再起動中に起動したランナーは、登録に失敗して終了することがあります。プロキシが[ランナーのリース期間より長く](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)停止したままになると、ランナーが終了し、そのセッションが中断されることがあります。

プロキシの VM で、プロキシを再起動します。

```bash theme={null}
sudo systemctl restart agent-proxy
```

次の `/readyz` リクエストが約 30 秒以内に `200` を出力することを確認します。

```bash theme={null}
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/readyz
```

`doctor` を実行し、その `pinned version:`、`API:`、`proxy on this machine` の行にチェックマークが表示されることを確認します。

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude self-hosted-agent-proxy doctor --key-file /etc/agent-proxy/agent-proxy-key
```

確認が失敗した場合は、[Agent Proxy からのエラー](#errors-from-the-agent-proxy)を参照してください。ランナーのセッションが更新後のプロキシを通じて動作するまで、旧 Claude Code と旧プロキシバージョンをディスク上に残しておいてください。

次の機能を使用している場合は、更新後にそれらも確認してください。

* **リクエストフック**: [リクエストフックのインストール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#install-a-request-hook)の手順 4 と 5 を繰り返します。
* **[Anthropic 管理の git](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy)**: セッションから使い捨てのブランチにプッシュします。
* **危険なクラウド呼び出しのブロック**: 再起動後のプロキシのログに [`agent_proxy_dangerous_cloud_calls_blocked` 行](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity)があるか確認します。

リクエストが TLS エラー、502、または 403 で失敗するようになった場合は、[新規または更新後の Agent Proxy での TLS の失敗](#tls-failures-with-a-new-or-updated-agent-proxy)を参照してください。

## Agent Proxy キーの置き換え

Agent Proxy キーが漏えいした可能性がある場合は、[漏えいした Agent Proxy キーへの対応](#respond-to-a-leaked-agent-proxy-key)に従ってください。計画的な置き換えでは、新しいキーが配置され、[`doctor`](#health-checks-for-the-agent-proxy) の `API:` 行が合格した後にのみ、旧キーを失効させてください。新しいキーを発行する前に、キーを書き込むコマンドまたはスクリプトを準備し、キーの書き込み先を確認してください。

**1. 新しいキーを配置する**

自分のプラットフォームのキーのルールに従います。

> [tab] Linux VM
>
> [Agent Proxy キーの発行と配置](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key)のルールとキースクリプトを使用し、既存のファイルに書き込みます。
>
> 自分のターミナルでスクリプトを起動し、スクリプトが求めたときにキーを発行して貼り付けます。
>
> ```bash theme={null}
> sudo -u agent-proxy bash /usr/local/sbin/save-agent-proxy-key
> ```
>
> スクリプトは `Saved` を出力します。旧キーがすでに誤っていた、期限切れだった、または失効していた場合は、次に[プロキシを再起動](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)してください。

> [tab] Kubernetes
>
> クラスターが引き続き[プロキシ Pod の両方の条件](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod)を満たしていることを確認します。キーを[新しい Secret](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#place-an-agent-proxy-key-in-a-pod) に格納し、Pod がそれを参照するようにして、変更した Pod 仕様をロールアウトします。プロキシが[ランナーのリース期間より長く](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)停止したままになると、ランナーが終了し、そのセッションが中断されることがあります。キーを確認する前に、[ロールアウトを待ってください](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)。

**2. 新しいキーを確認する**

[Agent Proxy のヘルスチェック](#health-checks-for-the-agent-proxy)の説明に従って `doctor` を実行します。たとえば、プロキシの VM で次のコマンドを実行します。

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude self-hosted-agent-proxy doctor --key-file /etc/agent-proxy/agent-proxy-key
```

その `API:` 行が `answered and took the agent proxy key` で終わることを確認します。そうでない場合は、[Agent Proxy からのエラー](#errors-from-the-agent-proxy)を参照してください。

**3. 旧キーを失効させる**

[**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments) で旧キーを失効させます。VM では、通常、プロキシは再起動なしで新しいキーに切り替わります。切り替え中、`/readyz` が一時的に 503 を返すことがあります。

**4. プロキシの準備ができていることを確認する**

プロキシのマシンで、`/readyz` が `200` に落ち着くことを確認します。

```bash theme={null}
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/readyz
```

`/readyz` を readiness プローブとする Pod の場合は、代わりに [Pod を一覧表示](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)することもできます。旧キーを失効させてから 2 分後に、各 Pod が ready であることを確認してください。

## Agent Proxy のサービング CA の置き換え

リスナー証明書を更新するには、サービング CA も置き換えてください。[CA スクリプト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#make-the-agent-proxy-cas-and-listener-certificate)はその CA のキーを削除するためです。`DEST` を新しいフォルダーに設定してスクリプトを実行し、完了したらそのフォルダーを削除します。新しい `serving-ca.crt`、`tls.crt`、`tls.key` だけを使用してください。傍受用 CA を置き換えるには、新しい `interception-ca.pem` と `interception-ca.crt` だけを使用してください。

いずれの CA の置き換えも、次の条件を満たす必要があります。

* **信頼を先に設定する**: [すべてのランナーで新しい CA を旧 CA と並べて追加し、そのフィンガープリントを確認します](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy)。新しいファイルでプロキシを再起動する前に、稼働中のランナーを置き換えて（これによりそのセッションは中断されます）、各ランナーが両方の CA を持った状態で起動するようにします。
* **戻す手段を残す**: セッションがプロキシを通じて動作するまで、旧ファイルを保持します。その後、旧ファイルを削除し、ランナーから旧 CA を削除します。
* **Pod の場合**: [Pod の `DEST` と `OWNER` の値](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy#requirements-for-the-agent-proxy-pod)を使用し、新しいファイルを[新しい Secret](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#place-an-agent-proxy-key-in-a-pod) に格納して、Pod がそれを参照するようにし、[ロールアウトを待ちます](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)。

VM では、スクリプトの `PROXY_SAN` をランナーの接続先アドレスに設定します。すべてのランナーが新しい CA を信頼したら、次の手順に従います。

**1. 新しいファイルをコピーする**

root として、`cp -a --backup=simple --suffix=-old` を使用して、その CA の新しいファイルを `/etc/agent-proxy` にコピーします。これにより、各旧ファイルは名前に `-old` を付けて保持されます。2 回目の実行ではそれらのファイルが上書きされるため、コピーは 1 回だけ実行してください。

**2. プロキシを再起動して確認する**

[プロキシを再起動](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)し、[Agent Proxy の起動と確認](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#start-and-check-the-agent-proxy)の確認を繰り返します。元に戻すには、各 `-old` ファイルの名前を変更して新しいファイルを上書きし、プロキシを再度再起動します。

その後、秘密鍵がまだ含まれている新しいフォルダーを削除します。

プロキシのアドレスが変わる場合は、新しいアドレスを記載した証明書を使って[ランナーの接続先を Agent Proxy に設定する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#point-runners-at-the-agent-proxy)手順を繰り返します。

## 漏えいした Agent Proxy キーへの対応

Agent Proxy キーが漏えいした可能性がある場合は、まずそれを失効させます。次に、そのキーと、その環境のセッションに適用される保存済みの認証情報を置き換えます。これには、[Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)内のものと、バンドルなしで追加されたものの両方が含まれます。プロキシの他のファイル、Kubernetes Secret、クラウド ID など、キー以外のものも漏えいしている可能性がある場合は、代わりに[侵害された Agent Proxy マシンへの対応](#respond-to-an-exposed-agent-proxy-machine)に従ってください。

**1. 漏えいしたキーを失効させる**

[**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments) でキーを失効させます。新しいキーが配置されるまで、プロキシを通じたリクエストが失敗し、[ランナーが終了する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)ことがあります。

**2. 新しいキーを配置する**

[Agent Proxy キーの置き換え](#replace-the-agent-proxy-key)の手順 1 と 2 に従い、そのセクションの手順 4 にある `/readyz` の確認を実行します。

**3. 保存済みの認証情報をローテーションする**

[キーの環境のセッションに適用される各バンドル](https://code.claude.com/docs/ja/self-hosted-agent-proxy#which-sessions-get-bundle-credentials)と、それらのセッションに届く[バンドルなしで追加された各コネクタ](https://claude.com/docs/claude-tag/admins/attach-to-scope#add-a-single-connector-repository-plugin-or-skill)を探します。そこに保存されている各シークレットと OAuth サインインについて、発行元のサービスでローテーションします。その後、新しい値を保存するか、再度サインインします。

### 侵害された Agent Proxy マシンへの対応

プロキシの他のファイル、Kubernetes Secret、クラウド ID など、Agent Proxy キー以外のものも漏えいしている可能性がある場合は、プロキシが保持していたもの、または見たものすべてを漏えいしたものとして扱ってください。プロキシを置き換えるには、次の手順に従います。

**1. 旧プロキシを遮断する**

各[環境シークレット](https://code.claude.com/docs/ja/self-hosted-environments#key-concepts)について、[侵害が疑われる場合の手順](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#after-a-suspected-compromise)に従います。ただし、新しいランナーの起動は待ってください。

その後、Agent Proxy キーを失効させます。次に、旧プロキシをシャットダウンし、そのクラウド ID のアクセスを削除します。

**2. 認証情報をローテーションする**

旧プロキシが読み取ることのできた認証情報をローテーションします。バンドルの認証情報、[バンドルなしで追加された各コネクタ](https://claude.com/docs/claude-tag/admins/attach-to-scope#add-a-single-connector-repository-plugin-or-skill)の認証情報、および[セッションが旧プロキシを通じて送信した](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#where-a-session%E2%80%99s-authorization-header-goes)サインインを含めてください。

**3. 新しいプロキシをセットアップする**

新しい [VM](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#set-up-the-self-hosted-agent-proxy) または [Pod](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod) に、新しいキー、新しい CA、および必要であれば新しいクラウド ID を使って新しいプロキシをセットアップします。旧プロキシのファイルやバックアップは再利用しないでください。設定と[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)は、旧マシンの外に保管したコピーから再度適用します。新しいランナーは最後に、旧 CA を削除した状態で起動します。

## Agent Proxy の更新のロールバック

ロールバックする前に、ランナーの [Anthropic API への直接アクセス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy)を再び開放します。開放している間は、セッションも Anthropic API に直接到達できます。[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)ランナーでは、セッションは引き続きプロキシを経由しますが、プロキシなしでも機能するトークンを使用します。直接 API アクセスを再び閉じるタイミングについては、[ランナーの送信ルールの適用](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)を参照してください。

更新前に作成した記録を、現在のプロキシのマシンの状態と照合します。その後、記録したバージョン、ユニット、設定、リクエストフック、ファイルの所有者とモードをまとめて復元します。

ロールバックには次の制限があります。

* **バージョン**: Anthropic がまだダウンロード提供しているバージョンである必要があります。VM では、プロキシを停止する前にダウンロードするか、VM 上にまだ残っているものを使用します。Pod は起動時にプロキシをダウンロードします。
* **キーファイル**: VM では、キー、`interception-ca.pem`、`tls.key` をプロキシのアカウントの所有、モード 600 のまま維持します。
* **秘匿化設定**: [秘匿化設定](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#redact-or-strip-header-and-query-values)を有効にしている場合は、それを設定する前のバージョンにロールバックしないでください。古いプロキシはその設定を無視し、実際の値を送信することがあるためです。
* **危険なクラウド呼び出しのブロック**: 復元によって[これらのブロックの変数](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity)が削除または変更される場合は、再起動前に再度設定してください。古いプロキシはその変数を無視することがあるため、プロキシのクラウド ID と[保存済みのクラウド認証情報](https://code.claude.com/docs/ja/self-hosted-agent-proxy#where-the-agent-proxy-gets-credentials)の権限を制限として頼りにしてください。再起動したプロキシのログに新しい `agent_proxy_dangerous_cloud_calls_blocked` 行があるか確認します。その行がなければ、これらのブロックは無効です。

VM または Kubernetes で、記録したバージョンを復元します。

* **VM の場合**: 保存したファイルをコピーして戻し、記録後に追加されたドロップインを削除して、`sudo systemctl daemon-reload` を実行します。プロキシのアカウントとして、記録したバージョンで `claude install <version>` を実行し、[更新](#update-to-a-newer-agent-proxy-version)の手順 3 と 4 を繰り返します。
* **Kubernetes の場合**: [以前のイメージダイジェスト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#replicas-and-secrets-for-the-agent-proxy-pod)を Deployment に戻し、変更した Pod 仕様をロールアウトして、[ロールアウトを待ちます](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#wait-for-an-agent-proxy-rollout-to-finish)。

## セルフホスト型 Agent Proxy のトラブルシューティング

[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy)、ランナー、またはセッションが失敗した場合は、まず[ヘルスチェック](#health-checks-for-the-agent-proxy)を行い、次に表示されたエラーのテキストでこのページを検索してください。プロキシを通じて登録するランナーでのエラーについては、[Agent Proxy を通じて登録するランナーでのエラー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#errors-on-runners-that-register-through-the-agent-proxy)を参照してください。

## Agent Proxy のヘルスチェック

Agent Proxy が機能しているかを確認するには、プロキシのマシンでプロキシのアカウントとして次のチェックを実行します。

* **Readiness**: Anthropic がプロキシからの[ハートビート](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#calls-the-agent-proxy-makes-for-itself)を受け入れると、`curl http://127.0.0.1:8081/readyz` は 200 を返します。ハートビートが失敗し始めてから最大 90 秒間は、200 を返し続けることがあります。503 が続く場合は、[Agent Proxy からのエラー](#errors-from-the-agent-proxy)を参照してください。
* **`doctor`**: プロキシのアカウントとして、その `claude` のフルパスで `claude self-hosted-agent-proxy doctor` を実行します。自分のログインから実行すると、その環境では想定どおりの失敗が報告されます。プロキシの実行場所に合わせて `doctor` を設定してください。
  * **VM の場合**: ユニットが `SELF_HOSTED_AGENT_PROXY_KEY_FILE` を設定している場合は、同じパスを `--key-file <path>` で渡します。
  * **企業の送信プロキシの背後にある VM の場合**: ユニットが `HTTPS_PROXY` または `NO_PROXY` を設定している場合は、`doctor` が読み取るプロキシのアカウントの `~/.claude/settings.json` の `env` にも同じ値を設定します。そのファイルは、プロキシのアカウントだけが読み取れるようにしてください。送信プロキシの URL にはパスワードが含まれることがあるため、値は自分のターミナルで書き込み、コマンドラインに含めないでください。
  * **Kubernetes の場合**: プロキシのコンテナー内で `doctor` を実行します。Pod が `downloads.claude.ai` に到達できない場合、更新ホストの行は失敗しますが、これは想定どおりです。
* **トラフィック**: プロキシのログは、標準エラー出力、または `SELF_HOSTED_AGENT_PROXY_LOG_FILE` が指定するファイルに出力される JSON Lines です。プロキシが読み取って転送を完了した各リクエストについて、`agent_proxy_forward_complete` 行を探してください。例外は、[プロキシが中継する GitHub トラフィック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays)と、Anthropic API への WebSocket 接続です。

### Agent Proxy でよくある問題

Agent Proxy のセットアップで、次の各問題がないか確認してください。

* **誤ったマシンからのチェック**: Anthropic API と Agent Proxy キーのチェックは、自分のコンピューターではなく、プロキシのマシンから行ってください。環境の `allowed_source_cidrs` アドレスリストは、環境をそこに記載された送信元アドレス（プロキシやオーケストレーターのアドレスなど）に限定できます。アドレスを追加するには、リストを設定した組織の管理者に依頼するか、Anthropic のアカウントチームにお問い合わせください。
* **範囲の広い内部ルール**: 内部トラフィックを許可するルールによって、リスナーがネットワーク全体に開放されることがあります。ルールをランナーの実際の送信元範囲に限定してください。

## Agent Proxy に到達できないランナー

プロキシのアドレスを持つランナーは、各セッションの前に 5 秒間プロキシへの接続と TLS ハンドシェイクの完了を試み、できなければセッションを失敗させます。メッセージには、`reach the self-hosted agent proxy at`、プロキシのホストとポート、および理由が含まれます。

失敗を修正するには、メッセージの理由に応じたチェックを実行します。

* **接続の失敗**: プロキシが稼働していること、およびこのランナーがそのホスト名を解決してポートに到達できることを確認します。DNS がない場合は、[ランナーを送信ルールに切り替える](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#switch-runners-to-the-egress-rule)を参照してください。
* **証明書または TLS ハンドシェイクの失敗**: ポートがプロキシの TLS ポートであることを確認します。リスナー証明書 `tls.crt`、または [TLS ターミネーター](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy)の証明書が、プロキシのアドレスにあるホストを記載しており、期限切れでないことを確認します。また、ランナーが[両方の CA を信頼している](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy)ことも確認します。
* **このランナーが CA またはクライアント証明書のファイルを使用できなかった**: 各ファイルが有効な PEM であること、およびクライアントキーがクライアント証明書と一致することを確認します。

プロキシを通じて登録またはポーリングするランナーは、`on the way through the self-hosted agent proxy at` または `refused the connection (no readable reply)` をログに記録することがあります。その場合は、同じチェックを実行してください。

### Agent Proxy の停止後にキューに留まるセッション

小規模な[固定フリート](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#scale-the-fleet)では、すべてのランナーがセッションを失敗させると、セッションがキューに留まることがあります。まずプロキシを復旧させるか証明書を修正してから、ランナーを置き換えてください。

## Agent Proxy からのエラー

セットアップ中のエラーについては、まず [Agent Proxy のセットアップが失敗した場合](#if-agent-proxy-setup-fails)を参照してください。Agent Proxy またはその背後のセッションは、次のエラーで失敗することがあります。

* **誤っている、期限切れ、または失効した Agent Proxy キー**: Anthropic がキーを拒否し、`/readyz` は 503 を返します。キーが漏えいした可能性がある場合は、[漏えいした Agent Proxy キーへの対応](#respond-to-a-leaked-agent-proxy-key)に従ってください。そうでない場合は、[Agent Proxy キーの置き換え](#replace-the-agent-proxy-key)に従い、その後プロキシを再起動します。
* **`is not available for organizations with restricted compliance settings`**: 組織のコンプライアンス設定がプロキシを許可していません。たとえば、組織で [HIPAA が有効](https://code.claude.com/docs/ja/legal-and-compliance.md#healthcare-compliance-baa)になっている、[顧客管理の暗号化キー](https://platform.claude.com/docs/en/manage-claude/cmek)（CMEK）を使用している、または [FERPA 設定](https://code.claude.com/docs/ja/self-hosted-agent-proxy#bundle-and-compliance-limits-of-the-agent-proxy)がある場合です。Anthropic のアカウントチームにお問い合わせください。
* **プロキシのバージョンが `is no longer supported` であるというエラー**: Anthropic はそのバージョンのプロキシをサポートしなくなっています。[Agent Proxy の更新またはキーの置き換え](#update-the-agent-proxy-or-replace-its-key)の説明に従ってプロキシを更新してください。

### ステータス 401 または 403 で拒否される Agent Proxy のハートビート

`/readyz` が 503 を返し、プロキシのログにステータス 401 または 403 で拒否されたハートビートが表示される場合は、`doctor` で原因を特定します。[Agent Proxy のヘルスチェック](#health-checks-for-the-agent-proxy)の説明に従って `claude self-hosted-agent-proxy doctor` を実行し、その `API:` 行を読みます。その行が合格している場合は、Anthropic のアカウントチームにお問い合わせください。

その行が失敗している場合は、メッセージに応じた修正を適用します。`refused to trade the agent proxy key` の場合は、その前のテキストには複数の原因が列挙されているため、`deleted or different environment:` の後にある理由で判断してください。

* **キーが誤っている、期限切れ、失効済み、または認識されない**: 行には `refused the agent proxy key` または `this key doesn't match our records` と表示されます。また、失効したキーやトークン、または認識されないキーを理由として `refused to trade the agent proxy key` と表示されることもあります。[Agent Proxy キーの置き換え](#replace-the-agent-proxy-key)に従い、その後プロキシを再起動します。
* **環境が許可していないアドレス**: 環境の[アドレスリスト](#what-often-goes-wrong-with-an-agent-proxy)を設定した組織の管理者に、プロキシの送信元アドレスを追加するよう依頼します。
* **組織の `allowed range` の外にある IP アドレス**: プロキシの送信元アドレスを組織の [IP 許可リスト](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)に追加します。
* **その他**: プロキシのマシンが Anthropic API に到達できることを確認し、しばらく待ってから `doctor` を再度実行します。それでも失敗する場合は、Anthropic のアカウントチームにお問い合わせください。

### Agent Proxy を通じたリクエストのエラー

セッションのリクエストが失敗する、または Agent Proxy に到達しない場合は、次の症状がないか確認してください。

* **`proxy unavailable: the Anthropic API could not be reached`**: プロキシのマシンが Anthropic API に到達できること、および[ヘッダーやクエリパラメーターを削除するデバイス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#network-access-for-each-machine)がないことを確認します。その後、[ステータス 401 または 403 で拒否される Agent Proxy のハートビート](#agent-proxy-heartbeats-refused-with-status-401-or-403)の説明に従って `doctor` の `API:` 行を読みます。
  * **負荷**: ループに陥ったセッションなど、プロキシの背後のセッションが異常に多数のリクエストを送信すると、Anthropic がプロキシの呼び出しを拒否することがあります。そのセッションを停止してください。
* **テストセッションについてプロキシのログに何も表示されない**: ランナーの Claude Code のバージョンと、ラッパースクリプトや[ライフサイクルフック](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#lifecycle-hooks)が起動する `claude` を確認します。Agent Proxy をサポートしない `claude` や、ランナーの環境を引き継がないラッパーがあると、セッションが直接接続することがあります。各 `claude` を更新し、各ラッパーがランナーの環境を引き継ぐようにして、[ランナーの送信ルールを適用](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#apply-the-runner-egress-rule)してください。

#### セッション内のプログラムの Claude API エラー

セッション内のプログラムからの Claude API 呼び出しは、次のエラーで失敗することがあります。

* **`Access restricted by network policy. Contact IT Administrator.` という 403**: 原因の 1 つは、セッション内のプログラムが別の組織のキーで Claude API を呼び出していることです。[Agent Proxy を通じて他の組織の API キーを許可する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#allow-api-keys-from-other-organizations-through-the-agent-proxy)を参照してください。
* **メッセージが `Requests sent from a sandbox with restricted network access` で始まる 400**: 原因の 1 つは、セッション内のプログラムが独自の API キーで Claude API を呼び出し、web fetch、URL ソース、または MCP サーバーを使用していることです。[キーの組織を許可](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#allow-api-keys-from-other-organizations-through-the-agent-proxy)しても、これらの機能は許可されないため、プログラムはセッションの外で実行してください。

#### Agent Proxy の背後での OAuth とクラウド呼び出しのエラー

OAuth 2.0 の認証情報を使用する、またはクラウド API を呼び出すセッションのリクエストは、次のエラーで失敗することがあります。

* **認証情報が OAuth 2.0 クライアント認証情報を使用するホストからの 401 の繰り返し**: プロキシのマシンがトークン URL に直接到達できること、およびクライアントシークレットが最新であることを確認します。
* **本文が `request refused by the agent proxy, not by Google:` で始まる 403**: 原因の 1 つは、Google Cloud サービスアカウントキーを使用した呼び出しです。プロキシは、キーのアクセストークンを一部の Cloud Storage JSON API と BigQuery の呼び出しでのみ送信します。本文の残りで理由と対処方法を確認してください。再開可能なアップロードは拒否されるため、クライアントは 1 回のリクエストでアップロードするように設定します。
  * **パスプレフィックス**: キーのパスプレフィックスは、`/storage/v1/b/<bucket>/` のように、バケットまたはプロジェクトを指定し、`/` で終わる必要があります。アップロードには、`/upload/storage/v1/b/<bucket>/` のような専用のプレフィックスが必要です。プレフィックスは [BigQuery ジョブがアクセスするデータを制限しません](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#limit-bigquery-jobs-that-use-a-service-account-key)。
* **本文に `a call that its operator blocks` または `operator blocks S3 and Cloud Storage copies` を含む 403**: プロキシの `SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` 設定でその呼び出しをブロックしています。本文に記載された代替手段を使用するか、[ブロックしている種類](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#types-of-cloud-call-the-agent-proxy-can-block)を見直してください。

### Agent Proxy の背後で拒否される組み込みセッションツールの呼び出し

`nothing was done` と `behind your organization's agent proxy` の両方を含むエラーは、Anthropic が Claude による[組み込みセッションツール](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#turn-off-built-in-session-tools)の呼び出しを拒否したことを意味します。たとえば、Claude が Anthropic ホストの環境でセッションを開始しようとした場合です。別の環境でセッションを開始するには、claude.ai/code で自分で開始してください。

### 新規または更新後の Agent Proxy での TLS の失敗

新規または更新後のプロキシを通じたリクエストが失敗する場合、原因の 1 つはプロキシの TLS 鍵交換です。セッション内のプログラム、サーバー、ファイアウォール、または TLS を検査するデバイスがそれを拒否することがあります。

拒否された鍵交換は、次のような形で現れることがあります。

* **`target TLS handshake failed` を伴う 502**: まず、[プロキシが信頼する証明書](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#certificates-the-agent-proxy-trusts)が原因でないことを確認します。
* **ホストからの 403**: 原因の 1 つは、ホストの前にあるファイアウォールです。まず、リクエストの認証情報を確認します。
* **`agent_proxy_mitm_handshake_failed` ログ行**: まず、プログラムが[傍受用 CA を信頼している](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#trust-the-cas-of-a-self-hosted-agent-proxy)ことを確認します。

プロキシ全体を以前のリリースの鍵交換に切り替えるには、プロキシの各コピーで [`SELF_HOSTED_AGENT_PROXY_DISABLE_STRONG_TLS`](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference#proxy-settings) 環境変数を `true` に設定し、再起動します。その後、失敗したリクエストを再度実行します。それでもリクエストが失敗する場合、またはプログラム、サーバー、デバイスがデフォルトの鍵交換を受け入れるようになったら、変数を削除してプロキシを再度再起動してください。

## Agent Proxy のセットアップが失敗した場合

エラーを修正する間は、プロキシとそのルールをそのまま維持し、これらのページに記載されたネットワーク経路だけを開放してください。この表にないエラーについては、[Agent Proxy からのエラー](#errors-from-the-agent-proxy)を確認してください。

次の表は、セットアップ中のエラーへの対処方法を示しています。

| 表示される内容 | 対処方法 |
| :- | :- |
| 何かが「not enabled for this organization」であるという 403 | キーの組織について、Anthropic のアカウントチームにお問い合わせください。 |
| セッションでの `Proxy refused to open a tunnel: 403` | 原因の 1 つは、Anthropic が組織に対してプロキシを拒否していることです。`doctor` を実行し、[ステータス 401 または 403 で拒否される Agent Proxy のハートビート](#agent-proxy-heartbeats-refused-with-status-401-or-403)の説明に従ってその `API:` 行を読みます。 |
| `source IP is not in this environment's allowed_source_cidrs allowlist` | 環境の[アドレスリスト](#what-often-goes-wrong-with-an-agent-proxy)を設定した組織の管理者が、拒否されたマシンの送信元アドレスをリストに追加できます。そのマシンは、プロキシ、オーケストレーター、または直接登録するランナーの場合があります。追加について Anthropic のアカウントチームに問い合わせることもできます。 |
| ランナーのネットワークからの証明書エラーまたはタイムアウト、あるいは `reach the self-hosted agent proxy at` | [Agent Proxy に到達できないランナー](#runners-that-fail-to-reach-an-agent-proxy)を参照してください。 |
| ステータス 400 で拒否されたハートビート | [Agent Proxy の更新またはキーの置き換え](#update-the-agent-proxy-or-replace-its-key)の説明に従ってプロキシを更新します。 |
| 本文が `request blocked: no rule allows host` で始まる 403 | 原因の 1 つは、このセッションに適用されるどのバンドルでもそのホストが許可されていないことです。セッションがそのホストに到達する必要がある場合は、[バンドルでホストを許可し、バンドルの適用範囲を確認します](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#hosts-that-sessions-reach-through-the-agent-proxy)。 |
| `this host is served by a built-in integration` | このセッションでは、プロキシはそのホストを拒否し、バンドルを変更してもそれは変わりません。`github.com` の場合は、[Anthropic 管理の git の要件](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#turn-the-anthropic-git-proxy-on)を確認します。それでもセッションがそのホストを必要とする場合は、Anthropic のアカウントチームにお問い合わせください。 |
| `http_status` が 401 の `agent_proxy_forward_complete` 行の繰り返し | 原因の 1 つは、`api.anthropic.com` のバンドル認証情報、またはランナーが[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)場合にバンドルの許可ドメインにそのホストがあることです。バンドルの認証情報と許可ドメインからそのホストを削除してください。 |
| シークレット参照を使用するリクエストが拒否される | 次の順に確認します。`SELF_HOSTED_AGENT_PROXY_SECRETS_FILE` が設定されていること、その id が[シークレットファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secrets-file-entries)にあること、その値が存在し空でないこと、ホストがその `allowed_hosts` に含まれていること。シークレットファイルまたは設定を変更した後は、プロキシを再起動します。新しい `file:` の値は再起動なしで反映されます。 |
| セッションが呼び出すホストが `secret:<id>` を受け取る | **Use secret references from your self-hosted agent proxy** チェックボックスを選択した状態で、認証情報を再入力します。 |
| `agent_proxy_hook_failed` 行と、503 が返されるリクエスト | リクエストフックが失敗しており、行の `reason` フィールドが失敗の種類を示します: `start`、`exit`、`response`、`timeout`、`busy`、`body`、`body_timeout`、`files`、または `canceled`。[リクエストフックのテスト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#test-a-request-hook)の説明に従って、サンプルリクエストでフックを実行します。 |
| 起動時の `agent_proxy_hook_missing` | プロキシがフックフォルダーに `request` ファイルを見つけられなかったか、フォルダーを見つけられなかったため、リクエストフックなしで動作しています。[リクエストフックのインストール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#install-a-request-hook)の説明に従ってフックをインストールし、内容を確認します。その後、プロキシを再起動します。 |
| 起動時の `secret config: entry <n> of <m> (ids sorted)` | id 順でエントリを数えて、シークレットファイルのそのエントリを修正し、プロキシを再起動します。 |
| `not a CA`、`lacks a subject key identifier`、`omits CertSign`、`the CA's key must be RSA`、`combined CA PEM` などの CA エラー | [Agent Proxy のサービング CA の置き換え](#replace-the-serving-ca-of-the-agent-proxy)に従います。ただし、新しい 2 つの `interception-ca` ファイルだけを使用してください。 |
| ランナーが起動時に Agent Proxy URL に関するエラーで終了する | `spawn-runner` フックまたはランナーのイメージが渡す URL を修正します。URL は `https://` で始まり、ユーザー名やパスワードを含まない必要があります。また、Agent Proxy URL と組み合わせられない `--proxy-authorization-command` と `--proxy-authorization-file` を削除し、[ランナーの要件](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#runner-requirements-behind-the-agent-proxy)を満たしてください。 |
| Agent Proxy に言及するメッセージ内の `Required update to continue:` | 稼働中のプロキシの背後にあるランナーの場合は、[プロキシを更新してから、ランナーを更新します](#update-the-agent-proxy-or-replace-its-key)。その他のランナーの場合は、[更新手順に従います](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md#issue-and-place-the-agent-proxy-key)。 |
| セッションがキューに留まり、ランナーのログに `--agent-proxy-url` を削除するよう指示する `[runner:error]` 行がある | Anthropic のアカウントチームにお問い合わせください。 |

## 次のステップ

* [Agent Proxy を本番環境にデプロイする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md): ランナーの登録、プロキシを迂回する経路、git と GitHub の制限、Kubernetes
* [セルフホスト型 Agent Proxy をセットアップする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-setup.md): 前提条件、セットアップ手順、ランナーの接続先をプロキシに設定する方法
* [Agent Proxy リファレンス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md): 設定、終了ステータス、ファイル、ポート、拒否されるアドレス範囲
