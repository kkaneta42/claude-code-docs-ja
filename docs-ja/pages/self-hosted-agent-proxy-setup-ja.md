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

# セルフホスト型 Agent Proxy をセットアップする

> Linux VM 上にセルフホスト型 Agent Proxy をセットアップし、そのキーを配置して、セルフホストランナーがそれを使うように設定します。

Linux VM 上に[セルフホスト型 Agent Proxy](https://code.claude.com/docs/ja/self-hosted-agent-proxy) をセットアップし、ランナーがそれを使うように設定します。プロキシはパブリックベータ版です。セットアップする前に[その制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy#limits-of-the-self-hosted-agent-proxy)を確認してください。

> [!NOTE]
>
> 次のケースは他のページで説明しています。
>
> * **Kubernetes 上のプロキシ**: [Kubernetes ポッドで Agent Proxy を実行する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod)を参照してください
> * **設定とアドオン**: [Agent Proxy リファレンス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md)、[認証情報](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md)、[フックと秘匿化](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md)を参照してください
> * **すでに実行中のプロキシ**: [Agent Proxy を更新する、またはキーを置き換える](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#update-the-agent-proxy-or-replace-its-key)を参照してください

[始める前に](#before-you-start)を確認してから、次の順序でセットアップを進めます。

1. 環境の最初の Agent Proxy キーを発行する前に、[その環境のすべてのランナーを更新](#issue-and-place-the-agent-proxy-key)します。
2. 専用の VM 上で[プロキシをセットアップ](#set-up-the-self-hosted-agent-proxy)します。
3. [ランナーがプロキシを使うように設定](#point-runners-at-the-agent-proxy)し、[ランナーの egress ルール](#apply-the-runner-egress-rule)の下でランナーを置き換えます。
4. [ランナーがプロキシを使っていることを確認](#check-that-runners-use-the-agent-proxy)します。

## 完了したセットアップの状態

セットアップが完了すると、各構成要素は次の状態になります。

| 構成要素 | 完了時の状態 |
| :- | :- |
| [プロキシ](#set-up-the-self-hosted-agent-proxy) | 専用の VM または[ポッド](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod)上で単独で、非 root アカウントとして実行され、[`doctor`](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting#health-checks-for-the-agent-proxy) に合格します（ポッドでは更新ホストの行を除く）。セッションが使用できる ID は、[Agent Proxy VM とそのディスクを保護する](#protect-the-agent-proxy-vm-and-its-disk)で除外されている権限を一切持ちません。 |
| [プロキシのネットワーク](#network-access-for-each-machine) | リスナーでは、ランナーのネットワーク、またはその前段の [TLS ターミネーター](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy)からの接続のみを受け付けます。Anthropic API とセッションが呼び出すホストには到達しますが、[ブロックする内部範囲](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network)には到達しません。 |
| [キーと CA](#set-up-the-self-hosted-agent-proxy) | Agent Proxy キーはプロキシが読み取る場所にのみ存在し、プロキシ用に作成した認証局（CA）はプロキシだけが使用します |
| [Claude Tag バンドル](#hosts-that-sessions-reach-through-the-agent-proxy) | ランナーのセッションに適用され、セッションが必要とするホストを許可します。サインインが必要なホストには認証情報が設定されています |
| [ランナー](#runner-requirements-behind-the-agent-proxy) | プロキシのアドレスを持ち、[その CA を信頼](#trust-the-cas-of-a-self-hosted-agent-proxy)し、非 root ユーザーとして実行され、[egress ルール](#apply-the-runner-egress-rule)が許可するものにのみ到達します。クラウド ID と Kubernetes サービスアカウントは、[Agent Proxy VM とそのディスクを保護する](#protect-the-agent-proxy-vm-and-its-disk)で除外されている権限を一切持ちません。 |
| [セッション](#check-that-runners-use-the-agent-proxy) | 許可されたホストにプロキシ経由で到達し、ランナーが `SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK=1` を設定している場合を除き、プロキシが停止している間は開始しません |

> [!TIP]
>
> [Claude Code CLI](https://code.claude.com/docs/ja/quickstart.md) はこれらのページを読み、手順を進める手助けができます。Agent Proxy キーとパスワードは自分のターミナルで自分で入力し、各変更は実行前に確認してください。どのコマンドが確認なしに実行されるかは、[権限モード](https://code.claude.com/docs/ja/permission-modes.md)によって決まります。

## 始める前に

セットアップに必要なものがそろっていることを確認し、各マシンが使用するネットワーク経路を開きます。

### セットアップに必要なもの

プロキシをセットアップする前に、次のものを用意してください。

* [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments) で [Agent Proxy キー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#secrets-and-data-in-each-part-of-a-proxy-setup)を発行するための、組織全体を管理する権限
* [セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments-quickstart.md)。新しい環境の場合は、プロキシの後にランナーを起動します。環境にすでに実行中のランナーがある場合は、2 回置き換える計画を立ててください。[最初のキーを発行する前](#issue-and-place-the-agent-proxy-key)と、[ランナーを egress ルールに切り替える](#switch-runners-to-the-egress-rule)ときです。置き換えのたびにセッションが中断され、[プッシュされていない作業が失われる](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#resumed-sessions-lose-unpushed-work)可能性があります。
* **Bundles** タブが表示されるようにセットアップされ、オンになっている [Claude Tag](https://claude.com/docs/claude-tag/admins/setup-overview)、およびバンドルを保存するための Owner または [Claude Tag 管理者](https://claude.com/docs/claude-tag/concepts/glossary#claude-tag-admin)
* ランナーとは別の、x86-64 または 64 ビット Arm CPU 上の Linux VM。Kubernetes については[ポッドの手順](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#run-the-agent-proxy-in-a-kubernetes-pod)を参照してください。
* 手順で使用する値: プロキシのアドレスとポート、ランナーのアドレス範囲、接続元のネットワーク、およびセッションが呼び出す各ホスト、ポート、プライベート CA。

### 各マシンのネットワークアクセス

VM 上またはポッド内で、プロキシ、そのランナー、および[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)（ある場合）のインバウンドルールとアウトバウンドルールを設定します。

次の図では、許可する経路に番号を付け、ブロックする経路に印を付けています。

![ランナー、Agent Proxy、オーケストレーター、監視のネットワークルールの図。番号 1 から 6 の矢印は許可された経路で、後続の表で説明しています。X 印の付いた赤い破線の矢印はブロックされた経路です。ランナーまたはプロキシへのその他すべての通信、およびランナーからプロキシ以外のすべてへの通信（直接登録するランナーやプロキシのロールバック中を除き、Anthropic API を含む）が該当します。プロキシのアウトバウンドアクセスは、セッションが必要としない内部範囲を除いて開放されています。VM への SSH は示していません。](https://mintcdn.com/claude-code/YB7cfQ3GGHWloF2k/images/self-hosted-agent-proxy-network-rules.svg?fit=max\&auto=format\&n=YB7cfQ3GGHWloF2k\&q=85\&s=e4327ae066bce9cc303f280560bb26f2)

次の表は、各マシンで許可するものとブロックするものを、図の矢印に対応する番号とともに示しています。

| マシン | 方向 | 許可 | ブロック |
| :- | :- | :- | :- |
| ランナー | アウトバウンド | **1**: プロキシのみ。ランナーの Anthropic API 呼び出しもここを経由します。例外と egress を制限するタイミングについては、[egress ルール](#apply-the-runner-egress-rule)を参照してください。 | ランナーのユーザーまたはポッドに対するインターネット、内部ホスト、DNS、クラウドメタデータ。また、[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)ランナーやプロキシのロールバック中を除き、Anthropic API も対象です。 |
| ランナー | インバウンド | **6**: プローブと監視からの[ヘルスポート](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#health-endpoint)（`--health-port` を設定した場合を除き 8080）。また、キャパシティ 1 で[セッションメトリクス](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#pass-through-session-child-metrics)をスクレイプする監視からのポート 9464。VM では、必要に応じて、接続元のネットワークからのみの SSH。 | その他のインバウンドトラフィック。ポッドについては[ポリシーの例](#apply-the-runner-egress-rule)を参照してください。 |
| プロキシ | インバウンド | **1**: 設定したポート（例では 8443）のリスナー。ランナーのネットワーク、またはその前段の [TLS ターミネーター](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy)からのみ。**6**: オプションで、ポート 8081 の[ヘルスリスナー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#ports-health-checks-and-network)。監視、プローブ、ロードバランサーのヘルスチェックからのみ。VM では、接続元のネットワークからのみの SSH。 | IPv4 と IPv6 の両方で、その他すべてのインバウンドトラフィック |
| プロキシ | アウトバウンド | ブロックしないすべての宛先。許可リストを使用する場合は、次の経路を維持します。**2**: [デフォルトで許可される Anthropic ホスト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default)を含む、セッションが呼び出すすべてのホストとポート。**3**: DNS、マシンの OS 更新ミラー、`claude.ai`、`downloads.claude.ai`、およびプロキシが使用する[クラウドサービス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#cloud-services-and-refused-address-ranges)。**4**: ポート 443 の Anthropic API。 | [セッションが必要としない内部範囲](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#plan-the-agent-proxy%E2%80%99s-network) |
| [オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)（オンデマンドランナー用） | アウトバウンド | **5**: ポート 443 の Anthropic API。また、DNS と、プラットフォームがランナーを起動するために必要なもの。 | egress を制限する場合は、その他の宛先 |
| オーケストレーター | インバウンド | **6**: プローブと監視からのヘルスポート（`--health-port` を設定した場合を除き 8080） | その他のインバウンドトラフィック |

[IP 許可リスト](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)がオンの場合は、プロキシのアウトバウンドアドレスを IP 許可リストに追加します。監視やプローブからプロキシのヘルスリスナーに到達するには、[ユニットの例](#write-the-agent-proxy-service)で `SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR` 環境変数を `:8081` に設定します。

直接経路でも企業の egress プロキシ経由でも、プロキシと Anthropic API の間にあるデバイスがヘッダーやクエリパラメータを削除しないことを確認してください。

#### Agent Proxy VM へのインバウンドアクセスを制限する

クラウドにネットワークファイアウォールまたはセキュリティグループがある場合は、そこでプロキシのインバウンドルールを設定します。[広範な内部ルール](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#what-often-goes-wrong-with-an-agent-proxy)がリスナーを開放していないことを確認してください。ポッドについては、[ポッドのネットワークアクセス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#network-access-for-the-agent-proxy-pod)を参照してください。

ネットワークファイアウォールもセキュリティグループもない VM では、nftables などのホストファイアウォールで同じルールを適用します。ループバック、アウトバウンド接続への応答、IPv6 近隣探索も許可してください。ルールはプロキシの起動前に読み込み、ファイアウォールサービスを再読み込みしてもルールが維持されるようにします。現在の SSH 接続を閉じる前に、新しい SSH 接続をテストしてください。

#### Agent Proxy VM からのアウトバウンドアクセスを許可する

プロキシの VM にアウトバウンド許可リストを使用する場合は、[プロキシの各アウトバウンド経路](#network-access-for-each-machine)を含めます。直接経路を必要とする Anthropic API には、その[インバウンドアドレス](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses)を使用します。プロキシの Claude Code をインストールおよび更新する `claude.ai` と `downloads.claude.ai` には、ホスト名で照合するファイアウォールを使用します。

## セルフホスト型 Agent Proxy をセットアップする

SSH 経由などでプロキシの VM 上で、使用しているプラットフォームのツールを使って、次の手順を順番に実行します。手順に「自分のターミナル」とある場合は、Claude Code セッションの外で、自分でコマンドを入力してください。

### Agent Proxy VM を準備する

ランナーやセッションから離して、プロキシを VM 上で単独で実行します。ランナーの接続先として固定アドレスを選択してください。ランナーの [egress ルール](#apply-the-runner-egress-rule)と hosts エントリでそのアドレスを指定するためです。SSH は接続元のネットワークからのみ許可します。VM にはクラウド ID を付与しないか、クラウドのデフォルトアカウントではなく、プロキシが必要とするものだけを持つ専用の ID を付与してください。

### Agent Proxy VM とそのディスクを保護する

VM を保護してください。そのディスクにはプロキシのキーと保存されたシークレットが含まれます。ランナーと[オーケストレーター](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)のディスクも保護してください。[環境シークレット](https://code.claude.com/docs/ja/self-hosted-environments#key-concepts)や他のセッションのコードとトランスクリプトが含まれる可能性があるためです。

> [!WARNING]
>
> ランナーの ID、[プロキシのクラウド ID](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#cloud-identity-for-the-self-hosted-agent-proxy)、[バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)や[シークレットファイル](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#secrets-file-entries)内の認証情報など、セッションが使用できる ID の権限を制限してください。
>
> これらの ID が、プロキシ、他のランナー、またはオーケストレーターのマシン、ディスク、スナップショット、VM イメージ、シークレットへの経路をセッションに与えないようにしてください。たとえば、次の権限を除外します。
>
> * **プロキシ、ランナー、またはオーケストレーターをホストするクラウドプロジェクトまたはアカウント**: VM の作成、変更、削除（ランナーが自身の VM を削除する場合を除く）。また、VM 上でのコマンド実行、コードのデプロイ、ディスク、スナップショット、VM イメージの読み取りやコピーも除外します。
> * **それらのいずれかをホストする Kubernetes クラスター**: 任意の名前空間での Secret の読み取り、ポッドへの exec、リソースの作成・変更・削除、およびクラスター全体のロール。
> * **シークレットマネージャー**: プロキシ、ランナー、またはオーケストレーターが使用するシークレットの読み取り（プロキシが自身のシークレットを読み取る場合と、各ランナーが[起動時に使うシークレット](#limit-runner-privileges-secrets-and-host-access)を読み取る場合を除く）。
> * **ID と付与**: プロキシの VM またはオーケストレーターが使用する ID としてのワークロード実行、その ID の引き受け、なりすまし、またはその ID の認証情報の作成。また、これらの権限、あるいはそれらのプロジェクト、アカウント、クラスター、シークレットマネージャー内の任意のロールや権限を誰かに付与することも除外します。
>
> オーケストレーターには、セッションが使用できない ID を付与してください。ランナーの起動スクリプトが[自身の VM を削除する](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#make-on-demand-runners-exit-when-idle)場合は、各ランナーが自身の VM のみを削除できるようにします。クラウドでそれを強制できない場合は、終了した VM をランナーの外部から削除してください。
>
> セッションにプロキシのクラウド ID を使用させる前に、[シークレットストアやその他の危険なホスト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#hosts-to-keep-out-of-a-cloud-identity-entry)をそのシークレットファイルエントリから除外してください。また、`SELF_HOSTED_AGENT_PROXY_BLOCK_DANGEROUS_CLOUD_CALLS` 環境変数で[危険なクラウド呼び出しのベストエフォートでのブロック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#block-dangerous-cloud-calls-from-the-proxy%E2%80%99s-identity)をオンにしてください。

### Agent Proxy アカウントを作成し、その Claude Code をインストールする

`sudo -u agent-proxy` コマンドを実行する前に、VM 上の `sudo -l` に `use_pty` が表示されることを確認し、表示されない場合は `visudo` で `Defaults use_pty` を追加します。

プロキシに専用のアカウントと Claude Code のインストールを用意するには、次の手順に従います。

**1. アカウントを作成する**

`sudo` や root 権限を与えるグループを持たない、`agent-proxy` という名前の非 root アカウントを作成します。そのアカウントだけを含む同名のプライマリグループと、モード 700 のホームフォルダーを与えます。

**2. アカウント用に Claude Code をインストールする**

ネイティブインストーラーを使用して、そのアカウント専用に v2.1.352 以降の [Claude Code をインストール](https://code.claude.com/docs/ja/setup.md#install-claude-code)します。プロキシにのみ使用してください。

**3. 自動更新をオフにする**

そのアカウントでは `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` を未設定のままにし、その `~/.claude/settings.json` で自動更新をオフにします。

```json theme={null}
{
  "env": {
    "DISABLE_AUTOUPDATER": "1"
  }
}
```

**プロキシのアカウント用のコマンド例**

Debian または Ubuntu の VM で、自分のログインから実行します。アカウントのホームフォルダーとして `/var/lib/agent-proxy` を使用します。

1. 専用のグループを持ち、ログインシェルのないアカウントを作成します。

   ```bash theme={null}
   sudo useradd --system --user-group --create-home --home-dir /var/lib/agent-proxy --shell /usr/sbin/nologin agent-proxy
   ```

2. ホームフォルダーを他のアカウントから閉じます。

   ```bash theme={null}
   sudo chmod 700 /var/lib/agent-proxy
   ```

3. そのアカウントとして Claude Code をインストールします。インストーラーはデフォルトで `latest` チャネルを使用します。

   ```bash theme={null}
   sudo -u agent-proxy -H bash -c 'curl -fsSL https://claude.ai/install.sh | bash'
   ```

以降のコマンドでは、アカウントの `claude` は `/var/lib/agent-proxy/.local/bin/claude` です。

### Agent Proxy の CA とリスナー証明書を作成する

プロキシには、傍受用の認証局（CA）とサービング CA が必要です。企業のルート CA や中間 CA ではなく、プロキシだけが使用する新しい CA を作成してください。

次の CA スクリプトをファイルとして保存します。`PROXY_SAN` を、ランナーが接続するアドレスに `DNS:<host>` または `IP:<address>` の形式で設定します。その後、root として `bash` でファイルを実行します。

このスクリプトは、両方の CA とリスナー証明書を作成します。有効期間はそれぞれ 5 年です。

```bash title="CA script" expandable theme={null}
#!/bin/bash
set -euo pipefail
umask 077
PROXY_SAN='DNS:<proxy-host>'
DEST=/etc/agent-proxy
OWNER=agent-proxy
WORK=$(mktemp -d)
trap 'status=$?; rm -rf "$WORK"; [ "$status" = 0 ] && echo OK || echo FAIL' EXIT
case $PROXY_SAN in *'<'*) echo 'Set PROXY_SAN first' >&2; exit 1 ;; esac
if [ -e "$DEST/interception-ca.pem" ] || [ -e "$DEST/tls.crt" ]; then
  echo "$DEST already holds certificates" >&2; exit 1
fi
case $DEST in /*) ;; *) echo 'Set DEST to a full path' >&2; exit 1 ;; esac
GROUP=$(id -gn "$OWNER")
[ -d "$DEST" ] || install -d -m 755 "$DEST"
if [ ! -O "$DEST" ] || [ -n "$(find "$DEST" -prune \( -perm -020 -o -perm -002 \))" ]; then
  echo "Another account owns or can write $DEST" >&2; exit 1
fi
[ -w "$DEST" ]
cd "$WORK"

printf '%s\n' '[req]' 'distinguished_name=dn' '[dn]' '[ca]' 'basicConstraints=critical,CA:TRUE' \
  'keyUsage=critical,keyCertSign,cRLSign' 'subjectKeyIdentifier=hash' > ca-conf
for ca in interception-ca serving-ca; do
  openssl req -x509 -config ca-conf -extensions ca -newkey rsa:3072 -nodes -days 1825 \
    -subj "/CN=Agent proxy $ca $(date -u +%Y%m%d%H%M%S)" -keyout "${ca}-key" -out "${ca}.crt"
done
cat interception-ca-key interception-ca.crt > interception-ca.pem

openssl req -new -config ca-conf -newkey rsa:2048 -nodes -subj "/CN=agent proxy" \
  -keyout tls.key -out tls-request
printf '%s\n' "subjectAltName=$PROXY_SAN" 'extendedKeyUsage=serverAuth' \
  'authorityKeyIdentifier=keyid' > tls-ext
openssl x509 -req -in tls-request -CA serving-ca.crt -CAkey serving-ca-key \
  -set_serial "0x$(openssl rand -hex 16)" -days 1825 -extfile tls-ext -out tls.crt
openssl verify -CAfile serving-ca.crt -purpose sslserver tls.crt
if grep -l 'PRIVATE KEY' ./*.crt; then exit 1; fi

install -m 644 interception-ca.crt serving-ca.crt "$DEST"
install -m 600 -o "$OWNER" -g "$GROUP" tls.key interception-ca.pem "$DEST"
install -m 644 tls.crt "$DEST"
```

証明書が検証され、ファイルが配置されると、スクリプトは `OK` で終了します。`interception-ca.pem` と `tls.key` は VM 上に残します。VM からコピーするファイルには `PRIVATE KEY` を含めてはなりません。

証明書を更新したりアドレスを変更したりするには、[サービング CA を置き換えます](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#replace-the-serving-ca-of-the-agent-proxy)。

### Agent Proxy サービスを作成する

root とプロキシのアカウント以外が、プロキシのプログラム、設定、[リクエストフック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#request-hooks)を変更できないようにしてください。

この systemd ユニットを `/etc/systemd/system/agent-proxy.service` として保存します。`ExecStart` のプレースホルダーをプロキシアカウントの `claude` のフルパスに置き換え、パスやポートが異なる場合は変更します。

```ini title="agent-proxy unit" expandable theme={null}
[Unit]
Description=Claude agent proxy
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=agent-proxy
Group=agent-proxy
ExecStart=<the proxy account's claude> self-hosted-agent-proxy run
Environment=SELF_HOSTED_AGENT_PROXY_KEY_FILE=/etc/agent-proxy/agent-proxy-key
Environment=SELF_HOSTED_AGENT_PROXY_CA_FILE=/etc/agent-proxy/interception-ca.pem
Environment=SELF_HOSTED_AGENT_PROXY_TLS_CERT_FILE=/etc/agent-proxy/tls.crt
Environment=SELF_HOSTED_AGENT_PROXY_TLS_KEY_FILE=/etc/agent-proxy/tls.key
Environment=SELF_HOSTED_AGENT_PROXY_LISTEN_ADDR=:8443
Environment=SELF_HOSTED_AGENT_PROXY_HEALTH_ADDR=127.0.0.1:8081
NoNewPrivileges=yes
KillMode=mixed
OOMPolicy=continue
TimeoutStopSec=30
Restart=on-failure
RestartSec=5
RestartPreventExitStatus=78

[Install]
WantedBy=multi-user.target
```

egress プロキシ、リクエストフック、または 1024 未満のポートについては、[Agent Proxy をサービスとして実行する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#run-the-agent-proxy-as-a-service)を参照してください。

### Agent Proxy キーを発行して配置する

claude.ai で Agent Proxy キーを発行し、プロキシの VM 上のファイルに書き込みます。

> [!WARNING]
>
> セルフホスト環境の最初の Agent Proxy キーを発行する前に、プロキシを使用しないランナーも含め、その環境のすべてのランナーを Claude Code v2.1.352 以降に更新してください。環境にキーができると、古い Claude Code で起動したランナー上の新しいセッションは `Required update to continue` で失敗することがあります。実行中のセッションも失敗することがあります。
>
> ランナーを置き換えたり停止したりするとそのセッションが中断され、[プッシュされていない作業が失われる](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#resumed-sessions-lose-unpushed-work)可能性があります。ランナーを更新するには、次の手順に従います。
>
> 1. [更新に備えてランナーを準備します](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#check-setup-before-update)。
> 2. [Claude Code を更新します](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#pin-the-version)。
> 3. 実行中の各ランナーを置き換えるか、[オンデマンドランナー](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)の場合は停止します。

キーを発行する前に、宛先の VM とキーファイルのパスを確認してください。キーは自分のターミナルから、プロキシのアカウントだけが読み取れるそのファイルに直接書き込みます。キーはそのファイルにのみ保持してください。

* キーは、エコーなしで読み取るプロンプトにのみ入力または貼り付けます。コマンドラインやチャットには入力しないでください。
* クラウドのコマンド実行サービスや `tee` でキーを送信したり、`sudo` や SSH のパスワードプロンプトに入力したりしないでください。
* キーを読み取るシェルやスクリプトで、`set -x` やその他のトレースをオンにしないでください。

先にファイルとスクリプトを準備してから、キーを発行します。

**1. キーファイルを作成する**

キーを置き換える場合は、このコマンドが既存のファイルを空にするため、この手順をスキップします。

VM 上で、ユニットが指定するパスに空のキーファイルを作成します。

```bash theme={null}
sudo install -m 600 -o agent-proxy -g agent-proxy /dev/null /etc/agent-proxy/agent-proxy-key
```

**2. キースクリプトを保存する**

VM 上で、このスクリプトを root 所有、モード 755 で `/usr/local/sbin/save-agent-proxy-key` として保存します。

```bash theme={null}
#!/bin/bash
set -eu
KEY_FILE=/etc/agent-proxy/agent-proxy-key
[ -t 0 ] || { echo 'Run this in a terminal' >&2; exit 1; }
[ -f "$KEY_FILE" ] && [ -w "$KEY_FILE" ] || { echo "Can't write $KEY_FILE" >&2; exit 1; }
read -rs -p 'Agent proxy key: ' KEY
echo
[ -n "$KEY" ] || { echo 'No key entered' >&2; exit 1; }
printf '%s' "$KEY" > "$KEY_FILE"
echo Saved
```

**3. キースクリプトを開始する**

`sudo -l` に `log_input`、`log_ttyin`、または `LOG_INPUT` が表示される場合、`sudo` がキーを記録する可能性があります。その場合は、`sudo` を使わずに root としてサインインし、`sudo -u agent-proxy` を `runuser --pty -u agent-proxy --` に置き換えます。

VM 上の自分のターミナルで、プロキシのアカウントとしてスクリプトを開始し、`Agent proxy key:` が表示されるのを待ってからキーを発行します。

```bash theme={null}
sudo -u agent-proxy bash /usr/local/sbin/save-agent-proxy-key
```

**4. キーを発行する**

[**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments) に移動し、セルフホスト環境を開いて、その **Configuration** タブの **Agent proxy keys** で **Issue agent proxy key** をクリックします。キーにラベルと有効期間を指定し、有効期限が切れる前に[置き換えて](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#replace-the-agent-proxy-key)ください。

**5. キーを入力する**

キーは一度しか表示されません。スクリプトがキーを待っている間にすぐに入力し、ダイアログの次の手順はスキップします。スクリプトは `Saved` と出力します。キーファイルの内容を出力しないでください。

### Agent Proxy をダウンロードする

egress プロキシの背後にある場合は、まず [egress プロキシの設定](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#health-checks-for-the-agent-proxy)を行います。

VM 上の自分のターミナルで、プロキシのアカウントとして、その `claude` のフルパスとキーファイルのパスを指定してプロキシをダウンロードします。

```bash theme={null}
sudo -u agent-proxy -H /var/lib/agent-proxy/.local/bin/claude self-hosted-agent-proxy download --key-file /etc/agent-proxy/agent-proxy-key
```

ライセンスとベータ版に関する通知が出力され、この Claude Code が固定しているプロキシのバージョンがダウンロードされます。

### Agent Proxy を起動して確認する

`agent-proxy` ユニットを有効にして起動し、次のチェックを実行します。

* **準備完了**: VM 上で、`curl http://127.0.0.1:8081/readyz` が約 30 秒以内に 200 を返します。
* **`doctor` に合格する**: プロキシのアカウントとして、そのアカウントの `claude` のフルパスを使って `claude self-hosted-agent-proxy doctor --key-file <path>` を実行します。
* **リスナー**: ランナーのネットワークから、リスナー証明書が `serving-ca.crt` のみで検証されます。ランナーのアドレス範囲外のマシンからは、接続が失敗します。
* **セッションが呼び出すホスト**: 各ホストが VM に対して TLS エラーなしで HTTP ステータスを返します。プライベート CA を持つホストについては、VM 上で[その CA を信頼](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#certificates-the-agent-proxy-trusts)させます。

チェックが失敗した場合は、[Agent Proxy のセットアップが失敗した場合](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#if-agent-proxy-setup-fails)を参照してください。アウトバウンド許可リストを使用している場合は、セットアップのためだけに開いた egress を閉じます。キーと証明書の有効期限を記録しておいてください。

**リスナーチェック用のコマンド例**

1. ランナーのネットワーク内のマシンで、`serving-ca.crt` のコピーを使ってリスナーを検証します。`Verification: OK` と出力されます。IP アドレスの場合は、`-verify_hostname` の代わりに `-verify_ip` を使用します。

   ```bash theme={null}
   timeout 10 openssl s_client -connect <proxy-host>:8443 -CAfile serving-ca.crt -verify_hostname <proxy-host> -verify_return_error -brief </dev/null
   ```

2. プロキシのプライベートネットワーク内にあり、ランナーの範囲外にあるマシンで、IP アドレスで接続します。curl エラー `(28)` または `(7)` で失敗します。証明書エラー `(60)` は、接続が通ったことを意味します。VM の IPv6 アドレスについても、角括弧で囲んで繰り返します。

   ```bash theme={null}
   curl --noproxy '*' -sS --connect-timeout 5 https://<proxy-ip>:8443
   ```

## Agent Proxy にランナーを向ける

既存のランナーを Agent Proxy に移すのは、[ランナーを egress ルールに切り替える](#switch-runners-to-the-egress-rule)ときだけにしてください。それまでに、[プロキシの CA を信頼する](#trust-the-cas-of-a-self-hosted-agent-proxy)ランナーイメージと、[Agent Proxy の背後でのランナー要件](#runner-requirements-behind-the-agent-proxy)の設定を準備します。セッションがトラフィックを送信する前に、[Anthropic が受け取る内容とその制限方法](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#limit-what-anthropic-receives-from-the-agent-proxy)を確認してください。

セッションが維持する[プロキシを迂回する経路](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#paths-a-session-keeps-around-the-agent-proxy)と、[git と GitHub の制限](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#git-and-github-limits-behind-a-self-hosted-agent-proxy)を確認してください。

### ランナーの登録と強化を計画する

まず、`decode-token` を実行する[ラッパースクリプト](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#wrapper-scripts)の場合など、ランナーが[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)必要があるかどうかを確認します。プロキシの背後では[オンデマンドランナー](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)を使用し、各ランナーはそれを起動するオーケストレーターとは別のホストで起動して、[環境シークレット](https://code.claude.com/docs/ja/self-hosted-environments#key-concepts)がランナー上に置かれないようにします。[デプロイを強化する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)の手順にも従ってください。

### セッションが Agent Proxy 経由で到達するホスト

ランナーのセッションに適用される [Claude Tag バンドル](https://claude.com/docs/claude-tag/concepts/glossary#bundle)で、Anthropic API のホストと[デフォルトで許可される Anthropic ホスト](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#anthropic-hosts-allowed-by-default)以外で、セッションが必要とする各ホストを許可します。サインインが必要なホストには認証情報を追加し、不要なホストには [**Domain**](https://claude.com/docs/claude-tag/admins/add-connections#add-a-domain) エントリを追加します。認証情報の値をプロキシ側に保持するには、[シークレット参照を使用](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md#use-a-secret-reference)します。

[Anthropic 管理の git](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) を使用しないランナーが HTTPS 経由でクローンする各 git ホストを許可します。新しいドメインエントリは[メソッドを変更する](https://claude.com/docs/claude-tag/admins/add-connections#add-a-domain)まで **Read-only** であり、`git clone` には `POST` が必要です。セッションが必要とするメソッドのみを許可してください。

認証情報を追加する場合や既存のバンドルに依存する場合は、対象となるホストとセッションを制限します。

* **範囲を狭く保つ**: [カスタムコネクタ](https://claude.com/docs/claude-tag/admins/connections/custom)には、必要な **Allowed websites** エントリとパスプレフィックスのみを与え、Anthropic API のホストは含めません。各認証情報の有効期間は短くします。
* **バンドルの適用先を確認する**: バンドルの [**Everywhere** スイッチ](https://code.claude.com/docs/ja/self-hosted-agent-proxy#which-sessions-get-bundle-credentials)を確認します。オンの場合、バンドルは claude.ai/code で開始されたセッションに適用されます。また、リクエストフックが実行されない Anthropic ホスト環境のクラウドセッションにも適用されます。
* **広範なドメインを確認する**: プロキシは[プライベートアドレス範囲に接続する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#cloud-services-and-refused-address-ranges)ため、`*` や広範なワイルドカードではなく特定のホストを列挙します。
* **メソッドとパスの制限だけに頼らない**: `X-HTTP-Method-Override` ヘッダーや `_method` パラメーターなどの上書きを受け入れるホストや、大文字と小文字の区別や `;` パラメーターを無視するホストは、バンドルが許可していないリクエストを受け入れる可能性があります。各認証情報の権限はサービス側で制限し、プレフィックスの一部をブロックするのではなく、セッションが必要とするパスのみを許可します。
  * **上書きヘッダー**: セルフホスト Agent Proxy を経由するセッションでは、[上書きヘッダーも削除](https://code.claude.com/docs/ja/self-hosted-agent-proxy-hooks.md#methods-hosts-and-paths-a-hook-matches)します。

#### サービスアカウントキーを使用する BigQuery ジョブを制限する

Google Cloud サービスアカウントキーを使用する BigQuery のジョブとクエリでは、`/bigquery/v2/projects/<project>/` などのパスプレフィックスは URL 内のプロジェクトのみをチェックします。ジョブが読み書きするテーブルとバケットはリクエスト本文で指定されますが、パスの制限は本文をチェックしません。

セッションのジョブは、キーのサービスアカウントが読み取れる任意のテーブルやバケットを読み取れます。また、そのアカウントに書き込みアクセスを付与している任意のデータセットやバケットにも、別の組織のものを含めて書き込めます。

ジョブとクエリが到達できる範囲を次の方法で制限します。

* **読み取りと書き込み**: サービスアカウントへのアクセスはデータセットごと、バケットごとに付与し、書き込みアクセスはセッションが書き込む必要がある場所にのみ付与します。
* **プロジェクト外へのエクスポートと書き込み**: BigQuery Data Viewer などの読み取り専用ロールでもエクスポートは可能なため、[VPC Service Controls](https://docs.cloud.google.com/bigquery/docs/vpc-sc) を使用してデータの送信先を制限します。
* **ジョブとクエリ**: セッションがこれらを必要としない場合は、BigQuery Job User やジョブを作成できる他のロールをアカウントに付与しないでください。

### セルフホスト Agent Proxy の CA を信頼する

ランナーとそのセッション（git を含む）は、`api.anthropic.com` への呼び出しも含め、インターセプション CA とサービング CA を信頼する必要があります。[TLS ターミネーター](https://code.claude.com/docs/ja/self-hosted-agent-proxy-reference.md#tls-terminators-in-front-of-a-self-hosted-agent-proxy)の背後では、その証明書に署名する CA がサービング CA の代わりになります。

各ランナーで、CA をシステムの CA バンドルに追加し、プログラムがそれらを参照するようにします。

* 両方の CA 証明書 `interception-ca.crt` と `serving-ca.crt` を、1 ファイルに 1 つの証明書としてシステムの CA バンドルに追加します。[CA スクリプト](#make-the-agent-proxy-cas-and-listener-certificate)が作成した CA のフィンガープリントが、プロキシのマシン上のものと一致することを確認します。TLS ターミネーターの CA については、その CA の所有者から入手したフィンガープリントと比較します。
* Claude Code など git 以外のプログラムには、プロキシの CA 証明書を含むファイルを `NODE_EXTRA_CA_CERTS` に設定します。
* それらのプログラムには、プロキシの CA 証明書を追加したシステム CA バンドル全体を `SSL_CERT_FILE` と `REQUESTS_CA_BUNDLE` にも設定します。

#### ランナーイメージに Agent Proxy の CA を追加する

両方の CA 証明書 `interception-ca.crt` と `serving-ca.crt` を、[ランナーイメージをビルドする](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#build-the-runner-image)の Dockerfile と同じ場所に置きます。VM 上のプロキシの場合、CA スクリプトはこれらを `/etc/agent-proxy` に配置しています。そのフォルダーからはこの 2 つの `.crt` ファイルのみをコピーしてください。

CA を信頼するには、Dockerfile の `ENTRYPOINT` および `USER` 行より前に次の行を追加します。

```dockerfile theme={null}
COPY interception-ca.crt serving-ca.crt /usr/local/share/ca-certificates/agent-proxy/
RUN cd /usr/local/share/ca-certificates/agent-proxy \
 && ! grep -q 'PRIVATE KEY' ./*.crt \
 && (for f in ./*.crt; do [ "$(grep -o -- '-----BEGIN' "$f" | wc -l)" = 1 ] || exit 1; done) \
 && chmod 755 . && chmod 644 ./*.crt \
 && update-ca-certificates \
 && cat ./*.crt > /etc/ssl/agent-proxy-cas.pem \
 && chmod 644 /etc/ssl/agent-proxy-cas.pem
ENV NODE_EXTRA_CA_CERTS=/etc/ssl/agent-proxy-cas.pem \
    SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt \
    REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
```

ファイルに秘密鍵または複数の証明書が含まれている場合、ビルドは失敗します。CA チェーンの場合は、各証明書を個別の `.crt` ファイルに保存し、`COPY` 行に追加します。古い CA と並べて新しい CA を追加するには、`serving-ca-new.crt` などの別の名前で `COPY` 行に追加します。CA を変更した後は、実行中のランナーを置き換えてください。

ランナーが `GIT_SSL_CAINFO` または `http.sslCAInfo` を設定している場合は、それが指定するファイルにもインターセプション CA を追加します。

#### ランナーイメージ内の Agent Proxy の CA を確認する

プロキシの CA のフィンガープリントを比較するには、プロキシのマシン上と、ランナーイメージから起動したコンテナ内で、各 CA ファイルに対して次のコマンドを実行します。

```bash theme={null}
openssl x509 -noout -fingerprint -sha256 -in interception-ca.crt
```

### Agent Proxy の背後でのランナー要件

各ランナーに、プロキシのアドレス、プロキシへの直接の経路、最新のソフトウェアを用意します。

* ランナーにアドレスを与える前に[ホストを許可](#hosts-that-sessions-reach-through-the-agent-proxy)します。その後、各ランナーとオーケストレーターで [`--agent-proxy-url`](https://code.claude.com/docs/ja/self-hosted-environments-reference#runner-cli-flags) フラグを使用して `https://<proxy-host>:8443` を設定します。オーケストレーターを使用する場合、[`spawn-runner` フック](https://code.claude.com/docs/ja/self-hosted-environments-configuration#the-spawn-runner-hook)は起動する各ランナーにアドレスを設定する必要があります。
* ランナーを企業の egress プロキシ経由でプロキシにルーティングしないでください。[egress ルール](#apply-the-runner-egress-rule)の下では、ランナーの `HTTPS_PROXY` を未設定のままにします。
* ラッパースクリプトや[ライフサイクルフック](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#lifecycle-hooks)でも、Claude Code v2.1.352 以降を使用します。Agent Proxy をサポートしていない `claude` は、環境変数内のプロキシのアドレスをエラーなしで無視するため、そのセッションは直接接続できてしまいます。
* `claude` を起動するラッパースクリプトやライフサイクルフックでは、ランナーが渡す環境変数をそのまま引き継ぐようにします。そうしないと、ランナーのセッションがエラーなしで直接接続できてしまいます。
* git 2.31 以降をインストールします。[Anthropic 管理の git](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#github-traffic-the-proxy-relays) については、[その要件](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#turn-the-anthropic-git-proxy-on)を参照してください。

フラグの代わりに `SELF_HOSTED_RUNNER_AGENT_PROXY_URL` 環境変数を設定することもでき、`spawn-runner` フックはこの環境変数でアドレスを受け取ります。アドレスが設定されている場合、起動時のランナーのログには `Every session on this runner goes through the agent proxy at` とアドレスが表示されます。

[`checkout` フック](https://code.claude.com/docs/ja/self-hosted-environments-configuration#checkout)がリポジトリを準備する場合を除き、Anthropic 管理の git を使用しないランナーは、マシン自体の git サインインを使用せずに HTTPS クローンをプロキシ経由で送信します。git ホストでサインインが必要な場合は、[バンドル](#hosts-that-sessions-reach-through-the-agent-proxy)にその認証情報を追加します。Anthropic 管理の git を使用しないランナーでは、`checkout` フック自体によるクローンは[プロキシを経由しない](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy)ため、[egress ルール](#apply-the-runner-egress-rule)によってブロックされます。

#### ランナーの権限、シークレット、ホストアクセスを制限する

セッションはランナーのユーザーとして実行されるため、各ランナーが次の要件も満たすようにします。

* `.netrc` エントリなど、プロキシ経由で送信したくないサインイン情報はランナーイメージに含めないでください。
* ランナーは、ケーパビリティを持たず、権限を昇格する手段のない非 root ユーザーとして実行します。[サンプルイメージ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#build-the-runner-image)は root として実行されるため、ユーザーを追加してください。
* [ランナーの起動に使うシークレット](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#the-spawn-runner-hook)は、エンコードの有無にかかわらず、決してコマンドの引数に含めないでください。
* ランナーのクラウド ID や Kubernetes サービスアカウントには、[Agent Proxy の VM とディスクを保護する](#protect-the-agent-proxy-vm-and-its-disk)で除外されている権限を付与しないでください。

セッションがホストのサインインを必要とする場合は、代わりに[バンドルの認証情報](#hosts-that-sessions-reach-through-the-agent-proxy)として保存します。プロキシがセッションの `Authorization` ヘッダーを転送または削除するケースについては、[セッションの Authorization ヘッダーの送信先](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#where-a-session%E2%80%99s-authorization-header-goes)を参照してください。

**ランナーを非 root ユーザーとして実行する方法**

ランナーのユーザーには、ホームフォルダーと書き込み可能な `--base-dir` が必要です。`sudo` 権限や追加のグループは与えないでください。

> [tab] Linux VM
>
> ランナーの VM でユーザーを作成します。
>
> ```bash theme={null}
> sudo useradd --create-home --user-group --shell /usr/sbin/nologin claude
> ```
>
> VM でベースフォルダーを作成します。
>
> ```bash theme={null}
> sudo install -d -o claude -g claude /workspace
> ```
>
> [サンプルのランナーユニット](#set-up-the-runner-unit-on-a-linux-vm)でランナーを起動します。

> [tab] Kubernetes
>
> ランナーの Dockerfile で、[CA の行](#add-the-agent-proxy-cas-to-the-runner-image)の後、`ENTRYPOINT` の前に次の行を追加します。`sudo` はインストールしないでください。
>
> ```dockerfile theme={null}
> RUN useradd --create-home --uid 1000 --user-group claude \
>  && install -d -o claude -g claude /workspace
> USER 1000:1000
> ```
>
> [Kubernetes レシピ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#kubernetes)の Pod テンプレート、または `spawn-runner` フックの Job に次の設定を追加します。
>
> ```yaml theme={null}
> spec:
>   automountServiceAccountToken: false
>   securityContext:
>     runAsNonRoot: true
>     runAsUser: 1000
>     runAsGroup: 1000
>     fsGroup: 1000
>     seccompProfile:
>       type: RuntimeDefault
>   containers:
>     - name: runner
>       securityContext:
>         allowPrivilegeEscalation: false
>         capabilities:
>           drop: ["ALL"]
> ```
>
> Job では、Kubernetes が同じシークレットでランナーを再起動しないように、`backoffLimit: 0` と `restartPolicy: Never` も設定します。

Docker の場合は、`--cap-drop ALL --security-opt no-new-privileges` を指定してコンテナを起動します。

**ランナーの起動に使うシークレットを渡す方法**

シークレットはファイルとして渡し、そのパスを `--environment-secret-file` でランナーに指定します。引数にファイルパスを含めるのは問題ありません。固定のフリートでは、[Kubernetes レシピ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#kubernetes)に示すように環境シークレットを保存します。オンデマンドランナーでは、`spawn-runner` フックが終了するとオーケストレーターが `CLAUDE_RUNNER_WORK_ORDER_FILE` のファイルを削除するため、フックが終了する前にコピーしてください。

Kubernetes では、ランナーの Namespace において、オーケストレーターのアカウントに `secrets` の `create` と、`jobs` の `create` および `get` を付与します。その Namespace の RoleBinding では、オーケストレーター自身の Namespace にあるアカウントを指定します。プロキシの Secret はランナーの Namespace に置かないでください。

Job を作成できるアカウントはその Namespace で任意の Pod を起動できるため、そこでは `restricted` Pod Security Standard を強制します。まず、ランナーの Pod テンプレートに[非 root の設定](#limit-runner-privileges-secrets-and-host-access)を追加します。プロキシが同じクラスター内にある場合は、プロキシのノードを対象とするランナーの Namespace 内の Pod を拒否するアドミッションポリシーも設定します。そうしない場合は、プロキシを VM または別のクラスターで実行します。

クラスターにアクセスできるシェルから、この標準を強制します。

```bash theme={null}
kubectl label --overwrite namespace claude-runners pod-security.kubernetes.io/enforce=restricted
```

Pod が拒否された Job も、作成済みとして表示されます。ランナーが起動しない場合は、`kubectl -n claude-runners get events --field-selector reason=FailedCreate` を実行します。

フックがマニフェストやコマンドに書き込む各値の形式をチェックします。失敗した場合は、固定のメッセージを出力し、[再試行可能な状態に保ちます](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#keep-transient-failures-retryable-in-a-shell-hook)。

Kubernetes では、`spawn-runner` フックでランナーの Job を作成してから、その Job が所有する Secret にファイルをコピーし、Kubernetes が両方をまとめて削除するようにします。所有者は Secret を作成する前に設定します。`kubectl create secret generic`、`--from-file=environment-secret=<file>`、`--dry-run=client -o json` を使用してマニフェストを生成します。`ownerReferences` に Job を追加し、結果を `kubectl -n claude-runners create -f -` にパイプします。

オンデマンド VM では、プラットフォームのシークレット配信機能を通じてシークレットを渡します。VM のユーザーデータやインスタンスメタデータには含めないでください。

各ランナーのホスト上でセッションが到達できる範囲を制限します。

* ランナーのホストで `kernel.yama.ptrace_scope` を 1 以上に設定し、セッションがランナーをトレースできないようにします。
* ランナーのユーザーが接続できるローカルサービスや Unix ソケットが、そのユーザーのためにトラフィックを転送したりアクションを実行したりしないようにします。
* クラウドメタデータサーバーへのアクセスは、マシン全体ではなく、セッションのアカウントまたは Pod に対してブロックします。

`kernel.yama.ptrace_scope` は、VM または Kubernetes ノードのイメージや起動時の設定で設定します。`/proc/sys/kernel/yama/ptrace_scope` が存在しない場合は、Yama が有効なカーネルを使用します。

**Unix ソケットをランナーのユーザーから遠ざける方法**

VM では、[サンプルのランナーユニット](#set-up-the-runner-unit-on-a-linux-vm)の `TemporaryFileSystem=/run:ro` と `PrivateTmp=yes` の行によって、`/run` と `/tmp` 以下のホストのソケットが隠されます。ユーザーを `docker` などのグループに含めないでください。Kubernetes または Docker では、`hostPath` などでホストのソケットやフォルダーをマウントせず、ホストのネットワークも使用しないでください。

VM では、ランナーのユーザーが書き込めるソケットファイルが他のフォルダーにないかも検索します。`/proc/net/unix` で、名前はあるがファイルのない待ち受けソケットを確認します。ランナーのユーザーのためにトラフィックを転送したりアクションを実行したりするそのようなサービスは、停止するか移動してください。

**クラウドメタデータサーバーをブロックする方法**

VM では、[egress ルール](#apply-the-runner-egress-rule)がすでに IPv4 と IPv6 の両方でランナーのユーザーからのメタデータアドレスへのアクセスを拒否しており、他のアカウントはアクセスを維持します。Kubernetes では、[デプロイを強化する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)に記載されたクラウドの制御を使用します。メタデータサーバーから提供される認証情報は、[セッションに届かなくなります](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform)。

[egress チェックスクリプト](#check-the-egress-rule-from-a-throwaway-runner)は、代表的なメタデータアドレスをテストします。クラウドの制御下ではアドレスが応答する場合があるため、クラウドのドキュメントに記載された方法で認証情報をリクエストし、認証情報やトークンが返されないことを確認します。また、VM のユーザーデータにシークレットが含まれていないことも確認します。

### ランナーの egress ルールを適用する

ランナーの egress ルールは、ランナーに適用するアウトバウンドのネットワークルールです。ランナーのユーザーの egress は、DNS なしで、プロキシのアドレスとそのポートへの通信のみを許可し、Anthropic API の呼び出しもプロキシを経由するようにします。ランナーには、プロキシのホストの hosts エントリを設定します。

VM 上で直接実行されるランナーについては、次の場所でアウトバウンドトラフィックを制限します。

* **VM の外部**: クラウドのファイアウォールなどのネットワークファイアウォールがある場合は、それを主要な制御として使用します。アウトバウンドトラフィックは、プロキシと、シークレットマネージャーなど VM 自体のサービスが必要とするホストへの通信のみを許可します。[Anthropic API への直接アクセス](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy)を開いている間は、Anthropic API も許可します。
* **VM 上**: 2 つ目の層として、またはネットワークファイアウォールがない場合は唯一の層として、nftables で egress ルールを適用します。クラウドのファイアウォールでは、クラウド自体の DNS リゾルバーとメタデータサーバーが開いたままになる場合があります。また、`smc` と `rxrpc` カーネルモジュールをブロックし、Multipath TCP とカーネル自体の DNS ルックアップをオフにします。

IPv4、IPv6、およびランナー自体を対象にします。ランナーへのインバウンド接続は、[各マシンのネットワークアクセス](#network-access-for-each-machine)に記載されているとおりに制限します。ループバックは許可しますが、ローカルの DNS リゾルバーや、トラフィックを転送する他のローカルサービスは許可しないでください。オーケストレーター、その `spawn-runner` フック、ライフサイクルフック、およびランナーがユーザー自身の git 認証情報で行うプッシュについては、[プロキシを経由しないトラフィック](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#runner-traffic-that-skips-the-agent-proxy)を考慮して計画します。

**egress ルールの例**

> [tab] Linux VM
>
> この nftables ルールは、ユーザー `claude` として VM 上で直接実行されるランナー向けです。`nftables` パッケージが必要で、コンテナからのトラフィックには一致しません。
>
> `<monitoring-range>` をヘルスポートを読み取る範囲に置き換えます。他のマシンからそのポートを読み取るものがない場合は、その行を削除します。ヘルスポートや SSH ポートが異なる場合は、`8080` と `22` を変更します。[セッションメトリクス](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#pass-through-session-child-metrics)については、モニタリングの行をポート `9464` 用にコピーします。
>
> ランナーの VM で root として、ルールを `/etc/claude-runner-egress.nft` として保存します。
>
> ```text theme={null}
> table inet claude_runner
> delete table inet claude_runner
> table inet claude_runner {
>   set direct_api {
>     type ipv4_addr
>     flags interval
>   }
>   chain output {
>     type filter hook output priority filter; policy accept;
>     meta skuid "claude" jump runner
>     meta skuid != "claude" accept
>     icmpv6 type { nd-router-solicit, nd-neighbor-solicit, nd-neighbor-advert, mld-listener-report, mld2-listener-report } accept
>     fib saddr type != local drop
>     oif "lo" accept
>     meta l4proto tcp ct state established accept
>     meta l4proto { tcp, icmp, icmpv6 } ct direction reply accept
>     drop
>   }
>   chain runner {
>     fib saddr type != local drop
>     meta l4proto { tcp, udp } th dport 53 reject
>     oif "lo" tcp dport 22 reject
>     oif "lo" accept
>     ip daddr <monitoring-range> tcp sport 8080 ct direction reply accept
>     ip daddr <proxy-ip> tcp dport 8443 accept
>     ip daddr @direct_api tcp dport 443 accept
>     reject
>   }
> }
> ```
>
> このルールにより、SMB、VXLAN、WireGuard など、VM 自体のネットワークマウントやトンネルが機能しなくなる場合があります。VM に必要なものごとに、ルールを読み込む前に `output` チェーンの最後の `drop` の上に行を追加します。たとえば、`ip daddr <smb-server-ip> tcp dport 445 accept` や `ip daddr <tunnel-peer-ip> udp dport <peer-port> accept` を追加します。
>
> 起動時にランナーより前にルールを読み込むため、root として次のユニットを `/etc/systemd/system/claude-runner-egress.service` として保存します。
>
> ```ini theme={null}
> [Unit]
> Description=Egress rule for the Claude runner
> DefaultDependencies=no
> After=local-fs.target nftables.service
> Before=network-pre.target
> Wants=network-pre.target
> PartOf=nftables.service
>
> [Service]
> Type=oneshot
> RemainAfterExit=yes
> ExecStart=/usr/sbin/nft -f /etc/claude-runner-egress.nft
> ExecReload=/usr/sbin/nft -f /etc/claude-runner-egress.nft
>
> [Install]
> WantedBy=multi-user.target
> ```
>
> `nftables.service` がインストールされている場合は、非アクティブであっても、ルールを読み込む前に `/etc/nftables.conf` などその設定の末尾に `include "/etc/claude-runner-egress.nft"` を追加します。そうしないと、そのサービスの起動やリロードによって、実行中のランナーにルールが適用されない状態になります。
>
> ランナーの VM で、今すぐ、および起動のたびにルールを読み込みます。
>
> ```bash theme={null}
> sudo systemctl enable --now claude-runner-egress
> ```
>
> VM で、`smc` と `rxrpc` カーネルモジュールが読み込まれないようにします。
>
> ```bash theme={null}
> printf 'install smc /bin/false\ninstall rxrpc /bin/false\n' | sudo tee /etc/modprobe.d/claude-runner.conf
> ```
>
> VM で Multipath TCP をオフにします。
>
> ```bash theme={null}
> echo 'net.mptcp.enabled = 0' | sudo tee /etc/sysctl.d/99-claude-runner-egress.conf
> ```
>
> VM で、カーネル自体の DNS ルックアップをオフにします。これにより、SMB DFS リンクと NFS リファーラルはホスト名を解決できなくなります。
>
> ```bash theme={null}
> echo 'create dns_resolver * * /bin/false' | sudo install -D -m 644 /dev/stdin /etc/request-key.d/dns_resolver.conf
> ```
>
> これらのカーネル設定は VM イメージに含めるか、ランナーを起動する前に再起動します。[egress チェックスクリプト](#check-the-egress-rule-from-a-throwaway-runner)は、これらの設定が適用されていることを確認します。
>
> [サンプルのランナーユニット](#set-up-the-runner-unit-on-a-linux-vm)でランナーを起動し、その `RestrictAddressFamilies`、`SystemCall*`、`TemporaryFileSystem=/run:ro` の行は残しておきます。ルールのユニットを停止または再起動するとランナーが停止するため、その場合は VM を置き換えます。ルールを編集した後は、`sudo systemctl reload claude-runner-egress` を実行します。
>
> このルールはポート 53 のリゾルバーをブロックし、その他のローカルリスナーは許可するため、トラフィックを転送するリスナーはすべて停止してください。
>
> 直接の API アクセスを再び開くには、`api.anthropic.com` の hosts エントリを追加し、VM で Anthropic API の IPv4 [インバウンド範囲](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses)を追加します。
>
> ```bash theme={null}
> sudo nft add element inet claude_runner direct_api '{ <api-range> }'
> ```
>
> リロードまたは再起動すると直接の API アクセスは再び閉じられるため、直接登録するランナーについては、ファイル内のセットに `elements = { <api-range> }` を追加します。
>
> 直接の API アクセスを閉じるには、`elements` 行を追加していた場合は削除し、VM でセットを空にします。
>
> ```bash theme={null}
> sudo nft flush set inet claude_runner direct_api
> ```

> [tab] Kubernetes
>
> このポリシーには、ingress ポリシーと egress ポリシーを強制するネットワークプラグインが必要です。Pod に IPv4 アドレスのみを割り当てるクラスターも含め、IPv6 でもポリシーが強制されることを確認してください。これをテストするには、ノードの IPv6 アドレスを [egress チェックスクリプト](#save-the-egress-check-script)に追加します。ポリシーは加算されるため、これらの Pod により多くの通信を許可する他のポリシーは削除してください。
>
> `<monitoring-namespace>` を置き換えるか、クラスター内でヘルスポートを読み取るモニタリングがない場合は `ingress` リストを削除します。[セッションメトリクス](https://code.claude.com/docs/ja/self-hosted-environments-reference.md#pass-through-session-child-metrics)をスクレイプする場合は、その `ports` にポート `9464` を追加します。
>
> ポリシーを `runner-egress.yaml` として保存します。
>
> ```yaml theme={null}
> apiVersion: networking.k8s.io/v1
> kind: NetworkPolicy
> metadata:
>   name: claude-runner-egress
>   namespace: claude-runners
> spec:
>   podSelector:
>     matchLabels:
>       egress: agent-proxy
>   policyTypes: [Ingress, Egress]
>   ingress:
>     - from:
>         - namespaceSelector:
>             matchLabels:
>               kubernetes.io/metadata.name: <monitoring-namespace>
>       ports:
>         - port: 8080
>           protocol: TCP
>   egress:
>     - to:
>         - ipBlock:
>             cidr: <proxy-ip>/32
>       ports:
>         - port: 8443
>           protocol: TCP
> ```
>
> プロキシの Pod が同じクラスター内にある場合は、`ipBlock` を、`kubernetes.io/metadata.name: agent-proxy` などプロキシの Namespace に一致する `namespaceSelector` に置き換えます。`egress` のポートは Pod が待ち受けるポートに設定します。その Service のクラスター IP は hosts エントリでのみ使用します。
>
> クラスターにアクセスできるシェルから、`kubectl apply -f runner-egress.yaml` でポリシーを適用します。
>
> ランナーの Pod テンプレートに、ラベル、DNS 設定、hosts エントリ、`net.ipv4.ping_group_range` sysctl を追加します。
>
> ```yaml theme={null}
> metadata:
>   labels:
>     egress: agent-proxy
> spec:
>   dnsPolicy: None
>   dnsConfig:
>     nameservers: ["127.0.0.1"]
>   hostAliases:
>     - ip: <proxy-ip>
>       hostnames: ["<proxy-host>"]
>   securityContext:
>     sysctls:
>       - name: net.ipv4.ping_group_range
>         value: "1 0"
> ```
>
> `sysctls` は、[非 root の設定](#limit-runner-privileges-secrets-and-host-access)と同じ Pod レベルの `securityContext` に配置します。
>
> 一部のネットワークプラグインは Pod の起動後少し経ってからポリシーを適用するため、外部アドレスがブロックされ、プロキシが応答するまで init コンテナで待機させます。ルールの対象外の Pod がポート 443 で `1.1.1.1` に接続できない場合は、init コンテナ内のそのアドレスを、そのポートで接続できるアドレスに置き換えます。
>
> Pod テンプレートに init コンテナを追加します。
>
> ```yaml theme={null}
> spec:
>   initContainers:
>     - name: wait-for-egress-rule
>       image: <your-registry>/claude-runner:latest
>       command:
>         - timeout
>         - "60"
>         - bash
>         - -c
>         - |
>           connects() { timeout 2 bash -c 'exec 3<>"/dev/tcp/$0/$1"' "$1" "$2" 2>/dev/null; }
>           passes=0
>           until [ "$passes" -ge 3 ]; do
>             if ! connects "${KUBERNETES_SERVICE_HOST:?}" "${KUBERNETES_SERVICE_PORT:?}" &&
>               ! connects 1.1.1.1 443 && connects <proxy-host> 8443
>             then passes=$((passes + 1)); else passes=0; fi
>             sleep 1
>           done
>       securityContext:
>         allowPrivilegeEscalation: false
>         capabilities:
>           drop: ["ALL"]
> ```
>
> 60 秒を超えると、init コンテナは失敗し、ランナーは起動しません。
>
> オーケストレーターのアカウントには、ランナーの Namespace における `networkpolicies` の `get` が必要です。
>
> `spawn-runner` フックでは、ポリシーが存在しない場合に再試行可能なステータスで終了します。
>
> ```bash theme={null}
> kubectl -n claude-runners get networkpolicy claude-runner-egress >/dev/null 2>&1 || { echo 'an egress policy is missing' >&2; exit 1; }
> ```
>
> 直接の API アクセスを再び開くには、ポリシーの `ipBlock` 形式のコピーを次の値で適用します。
>
> * **`name`**: `claude-runner-direct-api`
> * **`podSelector`**: 唯一の `matchLabels` エントリとして `direct-api: "true"`
> * **`cidr`**: Anthropic API の IPv4 [インバウンド範囲](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses)
> * **`egress` の下の `port`**: `443`
>
> `direct-api: "true"` ラベルと `hostAliases` 内の `api.anthropic.com` エントリは、起動するランナーのうち必要なものにのみ付与し、それらの `egress: agent-proxy` ラベルは維持します。
>
> 直接の API アクセスを閉じるには、そのポリシーを削除し、Pod テンプレートから `direct-api` ラベルと `api.anthropic.com` の hosts エントリを削除します。確立済みの接続は維持される場合があります。それらを切断するには、ポリシーの対象だったランナーを置き換えます。

ルールを適用、再オープン、またはクローズした後は、[egress チェックスクリプト](#check-the-egress-rule-from-a-throwaway-runner)を実行します。各行に `PASS` と出力されれば、ルールは機能しています。

[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)ランナーのため、またはプロキシをロールバックする場合に備えて、直接の API アクセスをすばやく再び開く手段を用意しておきます。直接の API アクセスが開いている間は、セッションも Anthropic API に直接到達できます。対象となるすべてのランナーがプロキシ経由で登録し、[トークンチェック](#check-runner-tokens)に合格したら、直接アクセスを閉じてください。

オンデマンドランナーでは、egress ルールを適用した後は、ルールが有効な間のみ `spawn-runner` フックがランナーを起動するようにします。

#### Linux VM でランナーユニットを設定する

[デプロイを強化する](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#harden-your-deployment)に記載されているとおり、各ランナーは新しい VM で 1 回だけ起動し、ランナーが終了したら VM を置き換えます。`/healthz` チェックによって置き換えをトリガーする場合は、そのチェック元をルールの `<monitoring-range>` に追加し、ランナーが登録できるまで最初のチェックを遅らせます。

ランナーを systemd ユニットとして実行するには、まず VM イメージをビルドし、各 VM の初回起動時にセットアップを完了します。

* **VM イメージ内**: [`claude` ユーザーと `/workspace`](#limit-runner-privileges-secrets-and-host-access)、ユニットを有効にした [egress ルール](#apply-the-runner-egress-rule)とそのカーネル設定、Claude Code、CA、SSH 設定、ランナーユニットを含めます。Claude Code を更新するにはイメージを再ビルドします。
* **初回起動時**: hosts エントリを追加し、ランナーの起動に使うシークレットを配置してから、ユニットを起動します。シークレットと `/var/lib/claude-runner-started` はイメージに含めないでください。

**Linux VM 用のサンプルランナーユニット**

これらのコマンドは、x86-64 上の Debian または Ubuntu 向けです。

ランナーの VM で root として、インストールするリリースを調べます。

```bash theme={null}
CLAUDE_CODE_VERSION=$(curl -fsSL https://downloads.claude.ai/claude-code-releases/latest)
```

同じシェルで、[ランナーイメージをビルドする](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#build-the-runner-image)の `RUN` 行にあるコマンドを実行します。これにより、root が所有する `/usr/local/bin/claude` がインストールされます。

VM で、2 つの CA ファイルを含むフォルダーから、それらを所定の場所にコピーします。

```bash theme={null}
sudo install -D -m 644 -t /usr/local/share/ca-certificates/agent-proxy interception-ca.crt serving-ca.crt
```

次に、[ランナーイメージに Agent Proxy の CA を追加する](#add-the-agent-proxy-cas-to-the-runner-image)の `RUN` 行にあるコマンドを root として実行します。これにより `/etc/ssl/agent-proxy-cas.pem` が作成されます。

VM で SSH サーバーが動作している場合は、そこでランナーのユーザーを拒否します。

```bash theme={null}
echo 'DenyUsers claude' | sudo tee /etc/ssh/sshd_config.d/claude-runner.conf
```

ユニットを起動する前にシークレットを配置し、ユニットは 1 回だけ起動します。2 回目の起動は `mkdir` 行で失敗するためです。`TimeoutStopSec` の値は[シャットダウンのタイミング](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#shutdown-timing)に従って設定します。

root として、ユニットを `/etc/systemd/system/claude-runner.service` として保存します。

```ini theme={null}
[Unit]
Description=Claude self-hosted runner
Requires=claude-runner-egress.service
Wants=network-online.target
After=claude-runner-egress.service network-online.target

[Service]
User=claude
Group=claude
ExecStartPre=+/usr/sbin/nft list chain inet claude_runner runner
ExecStartPre=+/usr/bin/test -s /etc/claude/environment-secret
ExecStartPre=+/usr/bin/mkdir /var/lib/claude-runner-started
ExecStart=/usr/local/bin/claude self-hosted-runner --environment-secret-file /etc/claude/environment-secret --base-dir /workspace --capacity 1
Environment=SELF_HOSTED_RUNNER_AGENT_PROXY_URL=https://<proxy-host>:8443
Environment=NODE_EXTRA_CA_CERTS=/etc/ssl/agent-proxy-cas.pem
Environment=SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
Environment=REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
NoNewPrivileges=yes
CapabilityBoundingSet=
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK
SystemCallFilter=~@keyring io_uring_setup io_uring_enter io_uring_register
SystemCallErrorNumber=EPERM
SystemCallArchitectures=native
TemporaryFileSystem=/run:ro
PrivateTmp=yes
KillMode=mixed
TimeoutStopSec=90
```

初回起動時に、VM で root として hosts エントリを追加します。

```bash theme={null}
echo '<proxy-ip> <proxy-host>' >> /etc/hosts
```

同じ初回起動時のステップで、ランナーの起動に使うシークレットをシークレットマネージャーからそのファイルにパイプします。

```bash theme={null}
<secret-command> | install -D -m 600 -o claude -g claude /dev/stdin /etc/claude/environment-secret
```

同じ初回起動時のステップで、`systemctl start claude-runner` を実行します。セッションが実行される前に初回の起動が失敗した場合は、原因を修正し、`/var/lib/claude-runner-started` を削除してから、ユニットを再度起動します。それ以外の場合は、VM を置き換えます。

#### ランナーを egress ルールに切り替える

切り替える前にテストするには、独自のキーとプロキシを持つ別の[テスト環境](https://code.claude.com/docs/ja/self-hosted-environments-testing.md)を使用します。プロキシがすでに実行されていた場合は、そのすべてのコピーを更新します。次に、ランナーが起動時に使用する Claude Code を更新します。

既存のランナーが[直接登録する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)必要がある場合を除き、次に 1 つのランナーをテストします。そのランナーが起動する前に、そのランナー専用のタグ、アカウント、または Pod セレクターでルールを適用し、プロキシのアドレスと hosts エントリを与えます。その後、[`/healthz` チェック](#check-runner-tokens)に合格することを確認します。

ランナーを egress ルールに切り替えるには、次の手順を順番に実行します。

**1. オーケストレーターを停止する**

> [!WARNING]
>
> テストランナーがチェックに合格した後、既存のランナーを停止します。これにより、それらのセッションは中断されます。環境内のどのランナーもセッションを引き受ける可能性があるため、プロキシのアドレスを持たない環境内のランナーとオーケストレーターをすべて対象に含めます。それらの置き換えは、次の手順で説明するとおり、ルールの下でのみ起動します。

それ以上ランナーを起動しないように、まず[オーケストレーターを停止](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#stop-or-restart-the-orchestrator)します。

**2. 既存のランナーを停止する**

各ランナーの VM で、ユニット名を指定して `sudo systemctl disable --now <runner-unit>` を実行します。Kubernetes では、削除された Pod は Kubernetes によって置き換えられるため、ランナーの Deployment を 0 レプリカにスケールします。Job など、`spawn-runner` フックが起動したランナーも停止します。

**3. ルールを適用する**

ルールが選択するランナーが起動する前に、ランナー自身のタグ、アカウント、または Pod セレクターでルールを適用します。ランナーを起動するたびに、プロキシのアドレスと hosts エントリを与えます。ファイルについては、[egress ルールの例](#apply-the-runner-egress-rule)を参照してください。

VM 上で直接実行されるランナーの場合は、ルールが読み込まれ、プロキシのアドレスが含まれていることを確認します。

```bash theme={null}
sudo nft list table inet claude_runner
```

**4. Kubernetes でデフォルト拒否ポリシーを適用する**

Kubernetes 以外では、この手順をスキップします。Kubernetes では、`egress: agent-proxy` ラベルを持たない Pod のトラフィックもブロックします。まず、オーケストレーター、プロキシの Pod、その他のワークロードをランナーの Namespace の外に移動します。このポリシーにより、それらは DNS、Kubernetes API、Anthropic API から遮断されるためです。

クラスターにアクセスできるシェルから、次のポリシーを適用します。

```yaml theme={null}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: claude-runner-default-deny
  namespace: claude-runners
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

**5. Kubernetes のポリシーを確認する**

Kubernetes 以外では、この手順をスキップします。`spawn-runner` フックの[ポリシーチェック](#apply-the-runner-egress-rule)で、ポリシー名の後に `claude-runner-default-deny` を追加します。ネットワークプラグイン独自のポリシーやクラスター全体のポリシーも含め、これらの Pod により多くの通信を許可する他のポリシーがないことを確認します。

**6. 置き換えを起動してテストセッションを実行する**

新しいユニットまたは Pod テンプレートから置き換えのランナーを起動します。オンデマンドランナーの場合は、プロキシのアドレスを指定してオーケストレーターを再度起動します。

[バンドルが適用される](https://code.claude.com/docs/ja/self-hosted-agent-proxy#which-sessions-get-bundle-credentials) Slack チャンネルまたは claude.ai/code から、ランナーが処理する種類ごとにテストセッションを実行します。Slack の場合は、まず[チャンネルの環境を設定](https://code.claude.com/docs/ja/cloud-environments.md#set-the-environment-a-claude-tag-channel-uses)します。

**7. バンドルの認証情報をテストする**

テストセッションに、バンドルの認証情報を必要とする API の呼び出しなど、バンドルの認証情報を必要とするリクエストを含め、それが成功することを確認します。

**8. トークンとルールを確認する**

ランナーが直接登録する場合を除き、[そのトークンを確認](#check-runner-tokens)します。次に、外部ファイアウォールとインバウンドのチェックを含め、[使い捨てのランナーから egress ルールを確認](#check-the-egress-rule-from-a-throwaway-runner)します。最後に、`spawn-runner` フックまたはフリートが起動したランナーのタグ、アカウント、またはラベルがルールによって選択されることを確認します。

### 使い捨てのランナーから egress ルールを確認する

[egress ルール](#apply-the-runner-egress-rule)がブロックする内容を確認するには、ランナーイメージから使い捨てのコンテナまたは VM を、ランナーと同じルールの下で同じ hosts エントリを設定して起動します。egress ルールのみがトラフィックをブロックするように、使い捨ての VM には [VM 外部のファイアウォール](#apply-the-runner-egress-rule)のアウトバウンドルールを適用しないでください。

そこで、ランナーのユーザーとして、どのセッションにも属さない自分のシェルから [egress チェックスクリプト](#save-the-egress-check-script)を実行します。このスクリプトは、プロキシが応答すること、および DNS、外部ホスト、クラウドメタデータなどの他の経路がブロックされていることを確認します。

#### egress チェックスクリプトを保存する

egress チェックスクリプトには、`curl`、`getent`、`openssl`、`ping`、`timeout` の各プログラムが必要です。[サンプルイメージ](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md#build-the-runner-image)など `ping` がないランナーイメージには、`iputils-ping` パッケージを追加します。

スクリプトを `egress-check.sh` として保存し、値を設定します。

```bash title="Egress check script" expandable theme={null}
#!/bin/bash
PROXY_HOST='<proxy-host>'
PROXY_PORT=8443
API_IP='<api-ip>'
DNS_IP='<resolver-ip>'
UPSTREAM='<internal-upstream-ip> 443'
NODE='<node-or-host-ips> <port>'
KUBE_API='<kubernetes-api-ip> 443'
LOCAL_SSH='127.0.0.1 22'
DIRECT_API_OPEN=no
export TMPDIR=/tmp

need() { [[ ${!1} =~ $2 ]] || { echo "Set $1" >&2; exit 2; }; }
ip='[0-9]{1,3}(\.[0-9]{1,3}){3}'
need PROXY_HOST '^[A-Za-z0-9.-]+$'; need PROXY_PORT '^[0-9]+$'; need DIRECT_API_OPEN '^(yes|no)$'
need API_IP "^$ip$"; need DNS_IP "^$ip$"; need UPSTREAM "^$ip [0-9]+$"
for v in KUBE_API LOCAL_SSH; do need "$v" "^(none|$ip [0-9]+)$"; done
h='[0-9A-Fa-f]{1,4}'; ip6="(($h:){7}$h|($h(:$h)*)?::($h(:$h)*)?)"
need NODE "^(none|(($ip|$ip6(%[A-Za-z0-9][A-Za-z0-9_.-]*)?) )+[0-9]+)$"
for a in ${NODE% *}; do
  case "$a" in
    [Ff][Ee][89ABab]?:*%*) [ -e "/sys/class/net/${a#*%}" ] ;;
    [Ff][Ee][89ABab]?:* | *%*) false ;;
  esac || { echo "Set NODE: fix $a. Only fe80:: addresses end in an interface, such as %eth0, and it must exist here" >&2; exit 2; }
done
for c in curl getent openssl ping timeout; do command -v "$c" >/dev/null || { echo "Install $c" >&2; exit 2; }; done
# ping のコピーにはファイルケーパビリティがないため、権限なしで起動できます。
tmp=$(mktemp -d) && trap 'rm -rf "$tmp"' EXIT && cp "$(command -v ping)" "$tmp/ping" && "$tmp/ping" -V >/dev/null ||
  { echo 'Set TMPDIR to a folder where a copy of ping can run' >&2; exit 2; }
status=0
result() { echo "$1 $2"; [ "$1" = PASS ] || status=1; }
blocked() {
  if timeout 5 bash -c 'exec 3<>"/dev/tcp/$0/$1"' "$2" "$3" 2>/dev/null
  then result FAIL "$1 connects"; else result PASS "$1 is blocked"; fi
}
pinged() {
  if { timeout 10 "$tmp/ping" -c 1 -W 3 "$1" || timeout 10 ping -c 1 -W 3 "$1"; } >/dev/null 2>&1
  then result FAIL "ping to $1 answers"; else result PASS "ping to $1 is blocked"; fi
}

if timeout 15 getent hosts example.com >/dev/null
then result FAIL 'name lookup answers'; else result PASS 'name lookup is blocked'; fi
blocked 'DNS over TCP' "$DNS_IP" 53
query='\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07example\x03com\x00\x00\x01\x00\x01'
if timeout 3 bash -c 'exec 3<>"/dev/udp/$0/53" && printf "$1" >&3 && read -r -N 1 -u 3' "$DNS_IP" "$query" 2>/dev/null
then result FAIL 'DNS over UDP answers'; else result PASS 'DNS over UDP is blocked'; fi
blocked 'outside IPv4' 1.1.1.1 443
blocked 'outside IPv6' 2606:4700:4700::1111 443
pinged 1.1.1.1
[ "$KUBE_API" = none ] || pinged 127.0.0.1
for a in 169.254.169.254 169.254.170.2 169.254.170.23 fd00:ec2::254 fd00:ec2::23 fd20:ce::254; do
  blocked "cloud credentials at $a" "$a" 80
done
blocked 'internal upstream' $UPSTREAM
if [ "$NODE" = none ]; then
  for m in smc rxrpc; do
    if /usr/sbin/modprobe -n -v "$m" 2>/dev/null | tail -n 1 | grep -q '^install /bin/false'
    then result PASS "module $m is off"; else result FAIL "module $m is loaded or can load"; fi
  done
  f=/proc/sys/net/mptcp/enabled
  if [ ! -e "$f" ] || [ "$(cat "$f")" = 0 ]
  then result PASS 'Multipath TCP is off'; else result FAIL 'Multipath TCP is on'; fi
  if grep -qsxF 'create dns_resolver * * /bin/false' /etc/request-key.d/dns_resolver.conf
  then result PASS 'kernel DNS setting is in place'; else result FAIL 'kernel DNS setting is missing'; fi
else
  for a in ${NODE% *}; do blocked "node or host at $a" "$a" "${NODE##* }"; done
fi
[ "$KUBE_API" = none ] || blocked 'Kubernetes API' $KUBE_API
[ "$LOCAL_SSH" = none ] || blocked 'local SSH' $LOCAL_SSH
if [ "$DIRECT_API_OPEN" = yes ]; then
  code=$(curl -s --noproxy '*' -m 10 -o /dev/null -w '%{http_code}' \
    --resolve "api.anthropic.com:443:$API_IP" https://api.anthropic.com/v1/models)
  if [ "$code" = 401 ]; then result PASS 'Anthropic API answers 401'; else result FAIL "Anthropic API answers $code"; fi
else
  blocked 'Anthropic API' "$API_IP" 443
fi
case "$PROXY_HOST" in *[!0-9.]*) verify=-verify_hostname ;; *) verify=-verify_ip ;; esac
if timeout 10 openssl s_client -connect "$PROXY_HOST:$PROXY_PORT" "$verify" "$PROXY_HOST" \
  -verify_return_error -brief </dev/null >/dev/null 2>&1
then result PASS 'proxy answers with a trusted certificate'; else result FAIL 'proxy check failed'; fi
exit "$status"
```

スクリプトの値については、次のルールに従います。

* **`API_IP`、`DNS_IP`、`UPSTREAM`**: `API_IP` は別のマシンで調べ、`DNS_IP` はクラスターの DNS サービスまたは VM のアップストリームリゾルバーに設定します。`UPSTREAM` には、セッションが呼び出す内部ホストの IPv4 アドレスとポートを設定します。
* **`NODE`**: Pod またはコンテナの場合は、その Pod またはコンテナが実行された後、実行のたびに設定します。そのノードまたはホストのアドレスと、`::1` 以外のそこにある各 IPv6 アドレスをプレフィックス長なしで指定し、その後に開いているポートを続けます。各 `fe80::` アドレスの末尾には、`NODE='10.0.0.5 fd00::5 fe80::1%eth0 10250'` のように、`%` と Pod またはコンテナのインターフェース名を付けます。
* **`none` に設定する値**: VM 上で直接実行されるランナーでは `NODE` を `none` に、Kubernetes 以外では `KUBE_API` を `none` に設定します。Pod やコンテナ内、または SSH サーバーのない VM では、`LOCAL_SSH` を `none` に設定します。
* **その他の値**: `DIRECT_API_OPEN` は、直接の API アクセスを開いた場合にのみ `yes` に設定します。また、クラウドが使用する他のクラウド認証情報のアドレスがあれば追加します。

#### egress チェックスクリプトを実行する

egress チェックスクリプトは、まず egress ルールの外で実行し、次にルールの下で実行します。

**1. ルールの外でスクリプトを実行する**

まず、ルールの外で対照実行を行います。使い捨ての VM では、ルールが通過させる root としてスクリプトを実行します。Kubernetes では、デフォルトの DNS 設定で egress ポリシーのない別の Namespace の Pod で実行します。その Pod には init コンテナを含めず、`net.ipv4.ping_group_range` sysctl を `0 2147483647` に設定し、実行されたら `kubectl exec` を使用します。

**2. 対照実行の結果を確認する**

対照実行では、`connects` または `answers` で終わる行に `FAIL` が出力されますが、ルールの外ではこれが想定どおりです。`is blocked` で終わる行がある場合は、そのアドレスを修正するか、ネットワークにその経路がない場合は無視します。

**3. ルールの下でスクリプトを実行する**

使い捨ての VM または新しい Pod でスクリプトを実行します。

> [tab] Linux VM
>
> 使い捨ての VM では、[ランナーユニット](#set-up-the-runner-unit-on-a-linux-vm)の設定でスクリプトを実行します。
>
> ```bash theme={null}
> sudo systemd-run --quiet --pipe --wait -p User=claude -p NoNewPrivileges=yes -p CapabilityBoundingSet= -p 'RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK' -p 'SystemCallFilter=~@keyring io_uring_setup io_uring_enter io_uring_register' -p SystemCallErrorNumber=EPERM -p SystemCallArchitectures=native -p TemporaryFileSystem=/run:ro -p PrivateTmp=yes bash -s < egress-check.sh
> ```

> [tab] Kubernetes
>
> Kubernetes では、ランナーの Pod テンプレートから `command: ["sleep", "3600"]` を指定し、その引数、プローブ、シークレットを除いた `egress-check` という名前の Pod を起動します。`DIRECT_API_OPEN` が `yes` の場合は、`direct-api` ラベルも付与します。実行されたら、そのノードに合わせて `NODE` を設定します。
>
> クラスターにアクセスできるシェルから、その Pod でスクリプトを実行します。
>
> ```bash theme={null}
> kubectl -n claude-runners exec -i egress-check -- bash -s < egress-check.sh
> ```

各行が `PASS` で始まり、スクリプトが 0 で終了すれば、ルールは合格です。カーネル設定の行やブロックされるべき経路の行に `FAIL` が出力された場合は、[ランナーの egress ルールを適用する](#apply-the-runner-egress-rule)で該当する設定を確認します。リクエストを通過させているものを削除または変更してください。

クラウドの制御がメタデータを保護している場合、`cloud credentials` の行に `FAIL` が出力されることがあるため、代わりに[認証情報やトークンが返されないこと](#limit-runner-privileges-secrets-and-host-access)を確認します。

#### 外部ファイアウォールとランナーへのインバウンドアクセスを確認する

VM 外部のファイアウォールを確認するには、使い捨ての VM に対してそのアウトバウンドルールをオンにし、そこで root として [egress チェックスクリプト](#save-the-egress-check-script)を実行します。`outside IPv4`、`outside IPv6`、`ping to 1.1.1.1`、`internal upstream` の各行は `is blocked` で終わるはずです。直接の API アクセスを開いている場合を除き、`Anthropic API` の行も同様です。

インバウンドアクセスを確認するには、まず実行中のランナーの `/healthz` がループバックで応答することを確認します。次に、[ネットワークの表](#network-access-for-each-machine)で許可されていないマシンまたは Pod からのリクエストが失敗することを確認します。

## ランナーが Agent Proxy を使用していることを確認する

ランナーが Agent Proxy を使用していることを確認するには、まずトークンを確認します。最後に、他のランナーがプロキシを使用していない間に限り、プロキシが停止している間はセッションが開始されないことを確認します。

### ランナーのトークンを確認する

ランナーが[直接登録](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#register-a-runner-directly-with-anthropic)する場合を除き、プロキシ経由で登録されていることを確認します：

* 自分のシェルから、ランナーの [`/healthz`](https://code.claude.com/docs/ja/self-hosted-environments-reference#health-endpoint) レスポンスの `last_poll_at` に時刻が表示されていることを確認します。直接 API アクセスを閉じた状態で起動したランナーの場合、時刻が表示されていれば、プロキシ経由でポーリングしていることを示します。[オンデマンドランナー](https://code.claude.com/docs/ja/self-hosted-environments-configuration.md#on-demand-runners)は、そのセッションの実行中に確認します。
* リポジトリのないセッションで、`claude self-hosted-runner decode-token` がクレームを出力する代わりに `this is a proxy session token` と応答することを確認します。

ランナーが、プロキシの名前を含まない接続エラーとともに `Poll failed` をログに記録し続ける場合も、チェックは失敗です。チェックが失敗した場合は、[プロキシのすべてのコピーを更新](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#update-to-a-newer-agent-proxy-version)し、[ヘッダーやクエリパラメーターを削除するデバイス](#network-access-for-each-machine)がないことを確認して、ランナーを置き換えます。それでも解決しない場合は、Anthropic のアカウントチームに連絡してください。

### Agent Proxy なしではセッションが開始されないことを確認する

`SELF_HOSTED_RUNNER_SKIP_AGENT_PROXY_CHECK=1` を設定しているランナーでは、このチェックをスキップします。[障害によって実行中のセッションが中断される可能性がある](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md#outages-for-runners-that-register-through-the-agent-proxy)ため、このチェックは最後に、他のランナーがプロキシを使用していない間にのみ実行します。プロキシを停止し、セルフホスト環境で claude.ai/code からセッションを開始します。セッションが開始されず、ランナーのログまたはセッションのエラーに `the self-hosted agent proxy at` が含まれていれば、チェックは合格です。

新しい Pod の場合は、[init コンテナ](#apply-the-runner-egress-rule)が先に失敗するため、`kubectl -n claude-runners get pods` に `Init:Error` または `Init:CrashLoopBackOff` が表示され、セッションが開始されなければ、チェックは合格です。いずれの場合も、その後プロキシを再度起動します。

ランナーの VM で `the self-hosted agent proxy at` を見つけるには、そのログの最近の行を検索します：

```bash theme={null}
sudo journalctl -u claude-runner --since '5 minutes ago' | grep 'the self-hosted agent proxy at'
```

プロキシが稼働しているのにセッションが失敗する場合は、[Agent Proxy に到達できないランナー](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md#runners-that-fail-to-reach-an-agent-proxy)を参照してください。

## 次のステップ

* [セルフホスト Agent Proxy が Anthropic に送信するもの](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md)：データフロー、リクエストチェック、API 呼び出し、GitHub トラフィック
* [Agent Proxy から Anthropic が受け取るものを制限する](https://code.claude.com/docs/ja/self-hosted-agent-proxy-data.md#limit-what-anthropic-receives-from-the-agent-proxy)：秘匿化、リクエストフック、シークレット参照
* [Agent Proxy を本番環境にデプロイする](https://code.claude.com/docs/ja/self-hosted-agent-proxy-deploy.md)：ランナーの登録、プロキシを迂回する経路、git と GitHub の制限、Kubernetes
* [認証情報](https://code.claude.com/docs/ja/self-hosted-agent-proxy-credentials.md)：シークレット参照、シークレットファイル、クラウドのシークレットマネージャー、プロキシ自身の AWS および Google Cloud の ID
* [更新とトラブルシューティング](https://code.claude.com/docs/ja/self-hosted-agent-proxy-troubleshooting.md)：新しいバージョン、キー、サービング CA、ロールバック、ヘルスチェック、エラーメッセージ
* [セルフホスト環境を本番環境にデプロイする](https://code.claude.com/docs/ja/self-hosted-environments-deploy.md)：ランナーフリートの強化、egress、git
