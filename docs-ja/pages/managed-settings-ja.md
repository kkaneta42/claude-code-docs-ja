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

# 管理設定をデプロイする

> すべての開発者のマシンにマネージド設定をデプロイします。OS ごとの配信メカニズム、Claude Code がマネージドソースを組み合わせる方法、および強制の検証方法について説明します。

マネージド設定は、組織がすべての開発者のマシンにデプロイする設定です。Claude Code はこれらを他のすべてのレベルの上に適用するため、ユーザー、プロジェクト、ローカル、または `--settings` の値は、いくつかの [セキュリティに関連する例外](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence) を除いて、これらをオーバーライドできません。これらの例外では、下位レベルからのより厳密な値がカウントされます。

このページは、マネージド設定をデプロイするか、設定が適用されない理由をデバッグする管理者向けです。強制する内容を決定するには、[強制する内容を決定する](https://code.claude.com/docs/ja/admin-setup.md#decide-what-to-enforce) テーブルから始めてください。claude.ai コンソールパスについては、[サーバーマネージド設定](https://code.claude.com/docs/ja/server-managed-settings.md) を参照してください。開発者自身の値がどのファイルに入るかについては、[設定](https://code.claude.com/docs/ja/settings.md) を参照してください。

## マネージド設定ファイルをデプロイする

これは各マシンにポリシーを配置する最速の方法です。`managed-settings.json` ファイルです。マネージド設定の配信方法をまだ選択していない場合、またはデバイスが MDM 下にあるか開発者がクラウドセッションを実行している場合は、最初に [配信メカニズムを選択する](#choose-a-delivery-mechanism) を読んでください。

**1. managed-settings.json を作成する**

強制することを決定したキーを含む `managed-settings.json` ファイルを作成します。これは `settings.json` と同じ JSON 形式です。[強制する内容を決定する](https://code.claude.com/docs/ja/admin-setup.md#decide-what-to-enforce) テーブルは各コントロールの背後にあるキーをリストしており、[設定リファレンス](https://code.claude.com/docs/ja/settings-reference.md) の各エントリは、管理ソースがそれを設定できるかどうかを示しています。

このファイルは 2 つの [`Read` 拒否ルール](https://code.claude.com/docs/ja/permissions#read-and-edit) を追加し、`bypassPermissions` モードをオフにします。また、ユーザー、プロジェクト、ローカルの各ファイルおよび `--allowedTools` からの [権限ルール](https://code.claude.com/docs/ja/settings-reference.md#allowmanagedpermissionrulesonly) のうち、どれが適用されるかを制限します。

```json managed-settings.json theme={null}
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./secrets/**)"
    ],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true
}
```

`Read` ルールだけでは、[スクリプト](https://code.claude.com/docs/ja/permissions.md#what-read-and-edit-rules-cover) や [MCP サーバー](https://code.claude.com/docs/ja/permissions.md#limit-file-access-through-mcp-servers) などのプログラムは、拒否されたファイルを引き続き開くことができます。開発者が実行できる MCP サーバーを制限するには、[マネージド MCP 許可リストを設定します](https://code.claude.com/docs/ja/managed-mcp.md#restrict-the-allowlist-to-managed-settings-only)。

ログイン方法、モデル、MCP サーバー、マーケットプレイスを含むより多くのマネージドキーの形状を示すより完全な例については、[組織のマネージド設定](https://code.claude.com/docs/ja/settings-example.md#an-organizations-managed-settings) を参照してください。

**2. ファイルを各マシンに配置する**

ファイルを `managed-settings.json` として、オペレーティングシステムのシステムディレクトリに保存します。フリート上のファイルを配置するために既に使用しているツールを使用します。

* **macOS**: `/Library/Application Support/ClaudeCode/managed-settings.json`
* **Linux と WSL**: `/etc/claude-code/managed-settings.json`
* **Windows**: `C:\Program Files\ClaudeCode\managed-settings.json`

**3. ポリシーが適用されたことを確認する**

1 つのマシンで、ターミナルの Claude Code 内で `/status` を実行します。

ファイルが適用されている場合、出力にはそのファイルが設定ソースとして表示されます。

```text theme={null}
Setting sources: Enterprise managed settings (file)
```

ファイルが表示されていれば、フリートの残りにロールアウトします。表示されていない場合は、[ポリシーが有効であることを確認する](#check-that-a-policy-is-in-force) を参照してください。

## 配信メカニズムを選択する

上記の手順で作成したファイルは、管理設定をマシンに配置する 4 つの方法のうちの 1 つです。どのメカニズムも `settings.json` ファイルと同じポリシーキーを扱うため、[設定リファレンス](https://code.claude.com/docs/ja/settings-reference.md)はそのすべてに当てはまります。一部のキーは特定のソースに結び付いており、各エントリの「スコープ」行にそれが記載されています:

* **配信制御**: [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper)、[`wslInheritsWindowsSettings`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings)、[`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior)
* **ゲートウェイログインキー**: [`forceLoginGatewayUrl`](https://code.claude.com/docs/ja/settings-reference#forcelogingatewayurl)、[`gatewayInternalNetworks`](https://code.claude.com/docs/ja/settings-reference#gatewayinternalnetworks)、[`inferenceIdpOidc`](https://code.claude.com/docs/ja/settings-reference#inferenceidpoidc)、[`forceLoginMethod`](https://code.claude.com/docs/ja/settings-reference#forceloginmethod) の `"gateway"` 値
* **サインインキー**: [`enforceAnthropicSignIn`](https://code.claude.com/docs/ja/settings-reference#enforceanthropicsignin) と [`allowedAdminConsoleOrgUUIDs`](https://code.claude.com/docs/ja/settings-reference#allowedadminconsoleorguuids)

管理設定ファイルや MDM プロファイルでは、それが届くすべてのユーザーに 1 つのポリシーが適用されます。特定の開発者グループに異なるポリシーを適用するには、そのグループに別のファイルまたはプロファイルをデプロイします。Enterprise プランでは、サーバー管理設定で[グループごとに独自の設定を指定する](https://code.claude.com/docs/ja/server-managed-settings.md#give-groups-different-settings)こともできます。セルフホストの [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) は IdP グループごとに管理設定を配信します。

複数のメカニズムが同じマシンにポリシーを配信する場合、Claude Code はデフォルトで 1 つを使用し、他は無視します。[Claude Code が管理ソースを組み合わせる方法](#how-claude-code-combines-managed-sources)では、その順序と、すべてのソースを適用するオプトインについて説明しています。

MDM とファイルの行は、まとめてエンドポイント管理設定と呼ばれます。これは、Claude Code がポリシーを取得するサーバー管理の行とは異なり、ポリシーが開発者のデバイスに保存されるためです。

以下の表では、配信方法、Claude Code が読み取るタイミング、各メカニズムが適する場面の観点から、メカニズムを比較しています:

| メカニズム | 配信方法 | Claude Code が読み取るタイミング | 使用する場面 |
| :- | :- | :- | :- |
| [サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md) | claude.ai 管理コンソール、またはセルフホストの [Claude apps gateway](https://code.claude.com/docs/ja/claude-apps-gateway) 上で | 起動時に取得され、1 時間ごとにポーリングされます。[承認が必要な変更](#where-and-when-a-policy-applies)を参照してください | 各マシンに触れることなく、claude.ai 組織のポリシーを 1 か所で変更したい場合 |
| MDM または OS レベルのポリシー | Jamf、Intune、グループポリシー、または同様のツールを通じて、macOS 構成プロファイルまたは Windows `HKLM` レジストリ値として。[各メカニズムがポリシーを保存する場所](#where-each-mechanism-stores-the-policy)を参照してください | 起動時に読み取られ、30 分ごとに変更がチェックされます | すでに MDM またはグループポリシーでデバイスを管理している場合 |
| ファイルベース | 各マシンのシステムディレクトリ内の `managed-settings.json` として。[各メカニズムがポリシーを保存する場所](#where-each-mechanism-stores-the-policy)を参照してください | 起動時に読み取られ、ファイルが変更されると再読み込みされます | MDM のないマシン、Linux ホスト、または自分でビルドするイメージ |
| HKCU レジストリ | Windows `HKCU` レジストリ値として。[各メカニズムがポリシーを保存する場所](#where-each-mechanism-stores-the-policy)を参照してください | 起動時に読み取られ、30 分ごとに変更がチェックされます。[Claude Code がこれを選択する場合](#how-claude-code-combines-managed-sources)を参照してください | マシンレベルの `HKLM` キーに書き込めない場合 |

Jamf、Iru、Intune、グループポリシー用のスターターテンプレートは、[MDM サンプルリポジトリ](https://github.com/anthropics/claude-code/tree/main/examples/mdm)にあります。

組織に [HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md#deploy-managed-settings)が適用されている場合は、サンドボックス化、ネットワーク許可リスト、認証情報の保護、ローカルデータ保持を含むより充実した `managed-settings.json` について、[設定サンプルリポジトリ](https://github.com/anthropics/claude-code/tree/main/examples/settings)の `settings-hipaa.json` と `README-hipaa.md` を参照してください。

これらのいずれかと併せて `managed-mcp.json` を通じてデプロイする、または [`managedMcpServers`](https://code.claude.com/docs/ja/settings-reference#managedmcpservers) キーを通じて提供する管理 MCP サーバーについては、[管理 MCP 設定](https://code.claude.com/docs/ja/managed-mcp.md)を参照してください。

### ポリシーが適用される場所とタイミング

デプロイされたポリシーは、次のように開発者のセッションに反映されます:

* **サーフェス**: 開発者のマシン上では、ターミナル、VS Code および JetBrains 拡張機能、デスクトップアプリの Code タブ、[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/typescript.md) のセッションが、これらすべてのソースを読み取ります。Agent SDK のセッションは、`settingSources` がユーザー、プロジェクト、ローカルのファイルを除外している場合でも管理設定を読み込みます。
* **クラウドセッション**: Anthropic がホストする環境のセッションはデバイスの MDM プロファイルやファイルを読み取らないため、そのポリシーはサーバー管理設定から提供する必要があります。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)のセッションは、ランナーイメージ内の管理設定ファイルも読み取りますが、デフォルトでは、[Claude Code がすべての管理ソースから読み取るキー](#keys-read-from-every-admin-source)を除き、サーバー管理設定がポリシーキーを 1 つも配信しない場合に限られます。両方を適用するオプトインについては、[Claude Code が管理ソースを組み合わせる方法](#how-claude-code-combines-managed-sources)で説明しています。
* **Claude Tag セッション**: [Claude Tag](https://claude.com/docs/claude-tag/overview) のセッションはクラウド環境で実行されますが、サーバー管理設定は受け取りません。[セルフホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)では、ランナーイメージ内の管理設定ファイルは引き続き読み取ります。Claude Tag 自体は [Claude Tag 管理者設定](https://claude.com/docs/claude-tag/admins/customize)で設定します。
* **Cowork セッション**: Claude Desktop アプリの [Cowork](https://claude.com/docs/cowork/overview) は、そのセッションを Claude Code 上で実行します。Cowork セッションでは、ユーザーが Team または Enterprise アカウントでサインインしている場合でも、Claude Code が claude.ai 管理コンソールからサーバー管理設定を取得することはありません。そのため、どのポリシーが適用されるかはセッションの実行場所によって異なります:

  * **ユーザーのマシン上**: デフォルトでは、Cowork セッション内の Claude Code はそのデバイス上の MDM または OS レベルのポリシーと管理設定ファイルを読み取るため、ポリシーはそこにデプロイします。
  * **フル VM サンドボックス内**: Claude Desktop の管理設定で [`requireCoworkFullVmSandbox`](https://claude.com/docs/third-party/claude-desktop/configuration#requirecoworkfullvmsandbox) が設定されている場合、Claude Code は仮想マシン内で実行され、そこにはデバイスの MDM ポリシーや管理設定ファイルが存在しません。
  * **リモート Cowork セッション**: これらは Anthropic が管理する VM 上で実行され、Claude Code が読み取るデバイスポリシーはありません。

  いずれの場合も、claude.ai 上の git リポジトリから、または Cowork の **Customize** ページや **Plugins** ページから誰かがマーケットプレイスを追加すると、claude.ai は管理コンソールの [`strictKnownMarketplaces`](https://code.claude.com/docs/ja/settings-reference#strictknownmarketplaces) と [`blockedMarketplaces`](https://code.claude.com/docs/ja/settings-reference#blockedmarketplaces) のリストを適用します。そのチェックについては[制限の仕組み](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install)で説明しています。[サーフェスの対応範囲](https://code.claude.com/docs/ja/model-config.md#surface-coverage)の表では、Cowork と他のサーフェスを比較しています。

  [`browserExternalPageTools`](https://code.claude.com/docs/ja/settings-reference#browserexternalpagetools) または [`disableBrowserExternalNavigation`](https://code.claude.com/docs/ja/settings-reference#disablebrowserexternalnavigation) を設定すると、チャット、およびローカル、フル VM サンドボックス、リモートの各 Cowork セッションで、[デスクトップアプリの組み込みブラウザも制限されます](https://code.claude.com/docs/ja/desktop.md#external-browsing-settings-also-apply-to-cowork-and-chat)。デスクトップアプリは、これら 2 つのキーを Claude Code とは別に、管理コンソール、またはデバイスの MDM ポリシーや管理設定ファイルから自ら読み取ります。
* **実行中のセッション**: ほとんどの変更は、[配信メカニズムの表](#choose-a-delivery-mechanism)のスケジュールに従い、再起動なしで実行中のセッションに反映されます。
  * [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/ja/settings-reference#forceremotesettingsrefresh)、[`requiredMinimumVersion`](https://code.claude.com/docs/ja/settings-reference#requiredminimumversion)、[一部のサーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md#fetch-and-caching-behavior)、および[一部のユーザーが編集可能なキー](https://code.claude.com/docs/ja/settings.md#when-edits-take-effect)への変更は、次回のセッション開始時に有効になります。
  * 新規または変更された [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper) エントリは、次回の起動時に有効になります。その起動時にサーバー管理設定がヘルパーを覆い隠している場合、取得によってそれらの設定の削除が報告されるとすぐにヘルパーが実行されます。
* **承認が必要な変更**: フックや `env` 変数など、[承認が必要な](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)サーバー管理の変更は、Claude Code が承認を求める場合、開発者の承認を待ちます。確認なしで変更を適用するセッションについては、[セキュリティ承認ダイアログ](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)に記載されています。

### 各メカニズムがポリシーを保存する場所

キーはどこでも同じですが、各メカニズムはそれらを異なる場所と形式で保存します:

* **サーバー管理**: Anthropic のサーバー、またはユーザーのゲートウェイがポリシーを保持します。Claude Code はローカルキャッシュを保持し、そのキャッシュを[起動時に適用できます](https://code.claude.com/docs/ja/server-managed-settings.md#fetch-and-caching-behavior)。
* **macOS 構成プロファイル**: `com.anthropic.claudecode` 管理環境設定ドメイン。`managed-settings.json` と同じトップレベルキーを使用し、ネストされた設定は辞書として、リストは plist 配列として記述します。
* **Windows HKLM レジストリ**: `HKLM\SOFTWARE\Policies\ClaudeCode` の下にある `Settings` という名前の `REG_SZ` または `REG_EXPAND_SZ` 値としての JSON。
* **ファイルベース**: システムディレクトリ内の `managed-settings.json`、オプションの `managed-settings.d/` ディレクトリ、および `managed-mcp.json`。システムディレクトリは、macOS では `/Library/Application Support/ClaudeCode/`、Linux と WSL では `/etc/claude-code/`、Windows では `C:\Program Files\ClaudeCode\` です。Claude Code は、従来の Windows パス `C:\ProgramData\ClaudeCode\managed-settings.json` を読み取りません。

  これらのファイルはいずれもシンボリックリンクとしてデプロイでき、Claude Code はリンク先のファイルを読み取ります。リンク先がシステムディレクトリの外にある場合や、リンク先がシステムディレクトリ内にとどまっていることを Claude Code が確認できない場合でも、ポリシーは引き続き適用されます。その場合は、そのファイル名を示す警告が `/status` と `claude doctor` に表示されます。警告を解消するには、リンクがシステムディレクトリ内のターゲットを指すようにしてください。
* **Windows HKCU レジストリ**: `HKCU\SOFTWARE\Policies\ClaudeCode` の下にある同じ `Settings` 値。

### ファイルベースのポリシーをチーム間で分割する

複数のチームが 1 つのポリシーの一部をそれぞれ所有している場合は、1 つの共有ファイルを編集する代わりに、各部分を同じシステムディレクトリ内の `managed-settings.json` の隣にある `managed-settings.d/` 内の個別のファイルに配置します。

Claude Code は最初に `managed-settings.json` をマージし、次にディレクトリ内のすべての `*.json` ファイルをアルファベット順にマージします。順序を制御するには、`10-telemetry.json` や `20-security.json` のように、ファイル名に数字のプレフィックスを付けます。Claude Code は、隠しファイルと `.json` で終わらないファイルを無視します。

2 つのファイルが同じキーを設定している場合、Claude Code は次のルールに従ってそれらを組み合わせます:

* **単一の値**（`"model": "opus"` や `"cleanupPeriodDays": 7` など）: 後のファイルの値が前の値を置き換えます
* **リスト**（`permissions.deny` や `sandbox.network.allowedDomains` など）: 2 つのリストが結合され、重複は削除されます
* **ネストされたブロック**（`env` や `sandbox` など）: 2 つのブロックはキーごとにマージされ、内部の各キーも同じルールに従います
* **`fallbackModel`**: 後のチェーンが前のチェーン全体を置き換えます
* **[`extraKnownMarketplaces`](https://code.claude.com/docs/ja/settings-reference#extraknownmarketplaces) と [`managedMcpServers`](https://code.claude.com/docs/ja/settings-reference#managedmcpservers)**: 同じ名前を持つ後のエントリが前のエントリ全体を置き換えます
* **[`modelPicker`](https://code.claude.com/docs/ja/settings-reference#modelpicker)**: 後のラインナップが前のラインナップ全体を置き換えます

## Claude Code が管理ソースを組み合わせる方法

claude.ai の [**Organization settings > Desktop 3P**](https://claude.ai/admin-settings/desktop-deployment) でプロバイダーまたはゲートウェイを設定する場合は、まず Enterprise Admin Console ガイドの[どの設定が優先されるか](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#which-settings-take-priority)をお読みください。

組織が同じマシンに複数の管理ソースを配信する場合、[`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior) キーによって、Claude Code がそれ以外のソースをどう扱うかが決まります。

* **`"first-wins"`（デフォルト）**：Claude Code は、少なくとも 1 つのポリシーキーを配信する最上位のソースを使用し、残りのソースはマージせずに無視します。ただし、[すべての管理ソースから読み取られるキー](#keys-read-from-every-admin-source)に挙げたキーは例外です。Claude Code はスキップしたソースについて警告を表示しません。`/status` は[使用したソースとスキップしたソースを示します](#read-the-source-in-/status)。
* **`"merge"`**：Claude Code はポリシーキーを配信するすべての管理ソースを適用し、キーの種類ごとに組み合わせます。ほとんどのキーでは上位のソースの値が適用され、リストは和集合になり、ロックは最も厳しい値を取ります。このキーを設定する場所と、各種類のキーの組み合わせ方については、[すべての管理ソースを組み合わせる](#compose-every-managed-source)を参照してください。Claude Code v2.1.242 以降が必要です。

どちらの設定でも、ソースの順位付けは同じです。このセクションでは次の用語が繰り返し登場します。

* **ポリシーキー**：2 つの制御キー、[`wslInheritsWindowsSettings`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings) と [`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior) 以外のすべての設定キーです。これらのキーしか含まない管理設定ファイルや MDM ポリシーはカウントされず、Claude Code は次のソースに進みます。
* **管理ソース**：以下の最初の 3 つのソースのいずれかです。HKCU レジストリはユーザーが書き込み可能であり、管理ソースには含まれません。

Claude Code は、優先度の高い順に次の順序でソースを確認します。

1. リモート設定。claude.ai から[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)として、または [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)によって配信されます。セッションが次のいずれかの条件を満たす場合、Claude Code はこのソースを取得できます。

   * [対象となる認証情報](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability)を持っている
   * `/login` で Claude apps ゲートウェイにサインインする
   * [そのセッションに設定を提供する](https://code.claude.com/docs/ja/claude-apps-gateway-config.md#apply-code-settings-in-the-code-tab)ゲートウェイの背後で Claude Desktop の Code タブで実行される

   プロバイダーまたは `ANTHROPIC_BASE_URL` を設定している場合は、[マシン上で取得結果を確認](https://code.claude.com/docs/ja/server-managed-settings.md#verify-settings-delivery)して、Claude Code がこのソースをスキップするかどうかを確かめてください
2. MDM または OS レベルのポリシー：macOS の plist または HKLM レジストリキー
3. 管理設定ファイル。`managed-settings.d/*.json` と `managed-settings.json` がマージされたもの
4. HKCU レジストリ。Windows の場合、および WSL では HKLM レジストリまたは Windows の管理設定ファイルが [`wslInheritsWindowsSettings`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings) をオンにし、かつ HKCU の値でもそれが設定されている場合です。Claude Code がこれを選択するのは、[それより上位に管理ドキュメントが存在せず](#present-admin-documents)、かつ[ホストが提供する親設定](#let-an-embedding-host-add-policy)が制限的なキーを提供していない場合のみです

次の図は、この順位付けと、どちらの設定でも Claude Code が最初の 3 つのソースから読み取るソース横断キーの例を示しています。

![4 つの管理設定ソースを、最上位のリモート設定から MDM、管理設定ファイルを経て最下位の HKCU レジストリまで順位付けして示した図。デフォルトでは、ポリシーキーを持つ最初のソースがポリシーを提供し、残りはスキップされます。managedSourcesBehavior を merge に設定すると、ポリシーキーを持つすべての管理ソースがキーの種類ごとに組み合わされて反映され、HKCU レジストリは対象外のままです。サイドパネルには、サンドボックスのロック、forceRemoteSettingsRefresh、変数ごとの env マージなどのソース横断キーが、HKCU レジストリを除くすべての管理ソースから読み取られることが示されています。](https://mintcdn.com/claude-code/gL7ZNMqlDOLl_1GR/images/managed-source-precedence.svg?fit=max\&auto=format\&n=gL7ZNMqlDOLl_1GR\&q=85\&s=e5f64cac69f2fbe65599ae3572133e40)

### 管理ドキュメントが存在するとみなされる場合

[管理ソースの順位付け](#how-claude-code-combines-managed-sources)において、Claude Code は、上位に管理ドキュメントが存在する間は、ユーザー書き込み可能な HKCU レジストリを選択しません。ドキュメントは次の場合に存在するとみなされます。

* いずれかのポリシーキーを `null` 以外の値に設定している場合。Claude Code が読み取れない値であっても該当します
* 存在するものの読み取れない管理設定ファイルまたは `managed-settings.d` ディレクトリである場合
* 大きすぎて読み取れない HKLM の値である場合
* WSL 以外の環境で、Windows がアクセスを拒否する HKLM の値である場合

WSL では `/etc/claude-code` もユーザーが書き込み可能です。Windows のドキュメントがそれより上位になる条件については、[`wslInheritsWindowsSettings`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings) の項目を参照してください。

### すべての管理ソースから読み取られるキー

デフォルトの `"first-wins"` 設定では、Claude Code はほとんどのキーを[選択したソース](#how-claude-code-combines-managed-sources)からのみ読み取り、選択したソースでそのキーが未設定であっても、下位のソースにある値は無視します。

いくつかのキーは異なる動作をします。Claude Code はこれらのキーをすべての管理ソースから読み取るため、選択したソースが設定していない場合でも、下位の MDM ポリシーや管理設定ファイルで設定できます。Claude Code はユーザー書き込み可能な HKCU レジストリをこの走査の対象外とします。HKCU が唯一のソースであり、ホストが親設定を提供していない場合は、HKCU は選択された他のソースと同様に適用されます。

ソース横断キーには次のものがあります。

* `sandbox.network.allowManagedDomainsOnly` と `sandbox.filesystem.allowManagedReadPathsOnly`：いずれかの管理ソースで `true` が設定されていると、ロックがオンになります。ロックがオンの間、Claude Code はロック対象の許可リスト、つまり `sandbox.network.allowedDomains` と `WebFetch(domain:...)` 許可ルールの組み合わせ、または `sandbox.filesystem.allowRead` を、すべての管理ソースにわたって和集合にします。ロックがない場合、Claude Code は許可リストを他のキーと同様に扱うため、`"first-wins"` では選択されなかった管理ソースの許可リストは無視されます
* `allowAllClaudeAiMcps`
* `allowManagedMcpServersOnly`：いずれかの管理ソースで `true` が設定されていると、MCP 許可リストのロックがオンになります。ロックがオンの間、管理された `allowedMcpServers` リストは、それを設定している最上位の管理ソースから取得されます。サーバー管理のリストは、下位のソースのリストと組み合わされるのではなく、それを置き換えます。

  このロックがサーバーをブロックするのは、管理ソースまたは[親設定](#let-an-embedding-host-add-policy)が `allowedMcpServers` リストを提供する場合のみです。

  ロックがない場合、Claude Code は適用する管理ソースから `allowedMcpServers` を読み取るため、`"first-wins"` では選択されなかった管理ソースのリストは無視されます。Claude Code v2.1.273 以降が必要です
* `deniedMcpServers` と [`disableClaudeAiConnectors`](https://code.claude.com/docs/ja/settings-reference#disableclaudeaiconnectors)：いずれかの管理ソースにあるエントリまたは `true` が適用されます。Claude Code v2.1.273 以降が必要です
* [`disableDirectMcpSkills`](https://code.claude.com/docs/ja/settings-reference#disabledirectmcpskills)：いずれかの管理ソースで `true` が設定されていると、claude.ai コネクタ以外の MCP サーバーからのスキルがオフになります。これらをオンにするには、使用している最上位の管理ソースで `false` を設定します。Claude Code は HKCU レジストリにある `false` を無視します。MCP サーバーからのスキルには Claude Code v2.1.331 以降が必要です
* サンドボックスのバイナリパス `sandbox.bwrapPath` と `sandbox.socatPath`
* サンドボックスの `ripgrep` バイナリ、[`sandbox.ripgrep`](https://code.claude.com/docs/ja/settings-reference#sandbox-ripgrep)
* `sandbox.filesystem.disabled` と `sandbox.network.strictAllowlist`
* [`useAutoModeDuringPlan`](https://code.claude.com/docs/ja/settings-reference#useautomodeduringplan)、[`syncClaudeAiSkills`](https://code.claude.com/docs/ja/settings-reference#syncclaudeaiskills)、[`syncClaudeAiPlugins`](https://code.claude.com/docs/ja/settings-reference#syncclaudeaiplugins)。いずれかの管理ソースからの `false` でその動作がオフになります。各キーは拒否することしかできません。
  * 開発者の[ユーザー設定またはローカル設定](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)にある `false` でも、その開発者自身のマシン上でその動作をオフにできます
  * `useAutoModeDuringPlan` については、開発者が [`--setting-sources`](https://code.claude.com/docs/ja/cli-reference#cli-flags) などのオプションで除外したユーザーファイルまたはローカルファイルの `false` はカウントされません。除外されたファイルを無視するには Claude Code v2.1.314 以降が必要です
* [`enableArtifact`](https://code.claude.com/docs/ja/settings-reference#enableartifact)。いずれかの管理ソースからの `false` で [Artifact ツール](https://code.claude.com/docs/ja/artifacts.md)がオフになります。開発者のユーザー設定、プロジェクト設定、またはローカル設定の `false` でもオフになり、どのソースからも再びオンにすることはできません。[下位レベルのどの値が引き続き有効か](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を参照してください。Claude Code v2.1.242 以降が必要です
* [`maxEffortLevel`](https://code.claude.com/docs/ja/settings-reference#maxeffortlevel)。いずれかの管理ソースにある最も低い上限が適用されます。開発者が自身の設定または `--settings` でより低い上限を設定した場合は、Claude Code はそちらを適用します。どのソースも上限を引き上げることはできません。Claude Code v2.1.267 以降が必要です
* 任意の階層からの、`attribution` または非推奨の `includeCoAuthoredBy` におけるコミットトレーラーのオプトアウト
* [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/ja/server-managed-settings)
* `env`。管理ソース全体で変数ごとにマージされます。各変数はそれを定義している最も優先度の高いソースから取得されるため、上位のソースが未設定のままにした変数を下位のソースが補います。いくつかの変数は独自のルールに従います。[管理ソース間でのキーごとの例外](https://code.claude.com/docs/ja/server-managed-settings.md#per-key-exceptions-across-managed-sources)でそれぞれを挙げています。Claude Code v2.1.223 以降が必要です。v2.1.223 より前は、Claude Code は選択したソースの `env` ブロック全体のみを適用していました

[`allowedProviders`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) には独自のルールがあります。その項目のスコープに関する注記で、マシンで設定されたリストがサーバー管理のリストとどのように組み合わされるかを説明しています。Claude Code v2.1.285 以降が必要です。

マシンの管理設定にある `customHeadersHelper` コマンドがサーバー管理設定より優先される場合については、[設定リファレンスにあるそのキーのスコープに関する注記](https://code.claude.com/docs/ja/settings-reference.md#customheadershelper)を参照してください。

管理ソースが `allowManagedMcpServersOnly` または `allowedMcpServers` リストを設定しているものの、その値が有効になっていない場合、`/status` と `claude doctor` はそのソースとキーを表示します。

#### どの管理ソースがログインキーを提供するか

MDM ポリシーまたは管理設定ファイルがあるマシンでは、[リモート設定](#how-claude-code-combines-managed-sources)でも設定されているキーであっても、Claude Code はログインキーをそのポリシーまたはファイルから取得します。claude.ai の管理コンソールからの設定はリモート設定であるため、[`forceLoginOrgUUID`](https://code.claude.com/docs/ja/settings-reference#forceloginorguuid) などのログインキーは MDM ポリシーまたはファイルで設定してください。

マシンに MDM ポリシーと管理設定ファイルの両方がある場合は、MDM ポリシーを使用してください。そのポリシーがいずれかの[ポリシーキー](#how-claude-code-combines-managed-sources)を設定している場合、Claude Code は、[`managedSourcesBehavior: "merge"` の下でも](#compose-every-managed-source)、ファイル内のログインキーを無視します。

ログインキーは次のとおりです。

* `forceLoginOrgUUID`、および `"claudeai"` または `"console"` に設定された `forceLoginMethod`：ポリシーまたはファイルでいずれかのキーが省略されている場合は、リモート設定の値が適用されます。すべてのクライアントが v2.1.299 以降を実行するまでは、claude.ai の[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)でもこれらのキーを設定してください
* [ゲートウェイのログインキー](#choose-a-delivery-mechanism)：Claude Code は、ゲートウェイへのサインインにリモート設定の値を使用しません
* [`allowedAdminConsoleOrgUUIDs`](https://code.claude.com/docs/ja/settings-reference#allowedadminconsoleorguuids)：Claude Code はリモート設定の値を無視します

### すべての管理ソースを組み合わせる

組織が配信するすべての[管理ソース](#how-claude-code-combines-managed-sources)を Claude Code に適用させるには、デプロイする最上位のソースで [`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior) を `"merge"` に設定します。Claude Code はこのキーを、このキーまたは[ポリシーキー](#how-claude-code-combines-managed-sources)のいずれかを含む最上位のソースからのみ読み取ります。サーバー管理設定を受け取らないマシンでは、その MDM プロファイルにもこのキーを設定してください。Claude Code v2.1.242 以降が必要です。

`"merge"` では、Claude Code は `permissions.allow` ルールやフックなど、下位のソースのリストエントリをポリシーに追加します。最上位のソースより下位にあるすべてのソースが管理者の管理下にある場合にのみ、これをオンにしてください。ユーザー書き込み可能な HKCU レジストリはマージに参加しません。

次の表は、`"merge"` で Claude Code が各種類のキーをどのように組み合わせるかを示しています。

| キーの種類 | Claude Code での組み合わせ方 | 例 |
| :- | :- | :- |
| リスト | すべてのソースのエントリを組み合わせます | `permissions.allow`、`hooks`、`sandbox.network.allowedDomains`、`deniedMcpServers`、`deniedModels` |
| ロック | いずれかのソースが設定する最も厳しい値を適用します。より緩い値は最上位のソースからの場合のみ適用されます | `allowManagedHooksOnly`、`permissions.disableBypassPermissionsMode`、`crossSessionInbound`、`availableModelsMatch` |
| 制限用の許可リスト | それを設定している最上位のソースからリスト全体を取得し、下位のソースのエントリは追加しません | `availableModels`、`allowedMcpServers`、`strictKnownMarketplaces`、`allowedChannelPlugins`、および `fallbackModel` チェーン |
| 値全体を取得するもの | それを設定している最上位のソースから値全体を取得し、下位のソースのエントリやフィールドは組み合わせません | `sandbox.credentials.awsPairs`、`sandbox.ripgrep` |
| 提供される MCP サーバー | すべてのソースのサーバー名を組み合わせます。2 つのソースが同じ名前を設定している場合は、上位のソースのエントリ全体を適用します | `managedMcpServers` |
| 最上位のソースからのみ読み取られるキー | 最上位のソースでそのキーが未設定であっても、下位のすべてのソースにあるそのキーを無視します | `modelPicker`、`permissions.defaultMode`、および `apiKeyHelper` などの認証情報ヘルパー。`customHeadersHelper` に適用される例外については、[そのスコープに関する注記](https://code.claude.com/docs/ja/settings-reference.md#customheadershelper)を参照してください。 |
| `env` | どちらの設定でも、[すべての管理ソースから読み取られるキー](#keys-read-from-every-admin-source)で説明しているとおり、管理ソース全体で変数ごとにマージします | |
| ログインキー | どちらの設定でも、MDM ポリシーまたは管理設定ファイルのうち、[ポリシーキー](#how-claude-code-combines-managed-sources)を含む上位の方から、[リモート設定より優先して](#which-managed-source-supplies-login-keys)取得します | `forceLoginOrgUUID`、`forceLoginMethod`、および[ゲートウェイのログインキー](#choose-a-delivery-mechanism) |
| その他の文字列、数値、ブール値 | それを設定している最上位のソースから値を取得します | `model`、`cleanupPeriodDays` |

[`managedSourcesBehavior` の項目](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior)では、制限用の許可リストのキーをすべて挙げています。

マシンでどのソースが組み合わされたかを確認するには、[`/status` の `Setting sources` 行を読みます](#read-the-source-in-/status)。

### ヘルパープログラムでポリシーを算出する

[`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper) は、MDM ポリシーまたは管理設定ファイルで指定する実行ファイルで、Claude Code は起動時にこれを実行して管理設定を算出します。選択したソースがヘルパーを構成しており、そのヘルパーが `managedSettings` オブジェクトを出力すると、その出力によって Claude Code が読み取る内容が変わります。

* **出力された `managedSettings` オブジェクトが、そのセッションの唯一の管理設定になります**。これは、[通常はすべての管理ソースから読み取るキー](#keys-read-from-every-admin-source)にも当てはまります。ただし、[いくつかのキー](https://code.claude.com/docs/ja/settings-reference.md#write-the-helper-output)は除きます

どのようなヘルパーの実行が失敗とみなされるか、また失敗した場合に Claude Code がどうするかについては、[ヘルパーの失敗](https://code.claude.com/docs/ja/settings-reference.md#helper-failures)を参照してください。

### 埋め込みホストにポリシーを追加させる

Claude Desktop、IDE 拡張機能、Agent SDK アプリなど、別のアプリケーションが Claude Code を起動する場合、そのホストは SDK の `managedSettings` オプションを通じて独自の管理設定を渡すことができます。Claude Code ではこれを親設定と呼びます。

デフォルトでは、Claude Code は、サーバー管理設定、MDM または OS レベルのポリシー、管理設定ファイルのいずれかの管理ソースが存在する場合は常に親設定を無視します。

Claude Code に管理ソースと併せて親設定をマージさせるには、最も優先度の高い管理ソースで [`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior) を `"merge"` に設定します。Claude Code はこのキーをそのソースからのみ読み取ります。

その場合、Claude Code はホストの値のうち、Claude ができることを制限する値のみを保持しますが、知っておくべき抜け穴が 1 つあります。`allowManaged*Only` ロックも設定しない限り、ホストの権限の許可ルールとサンドボックスの許可リストは引き続き適用されます。ロックについては[親設定を制限する](https://code.claude.com/docs/ja/claude-apps-gateway#restrict-parent-settings)を参照してください。

[`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper) は、このキーに関係なく親設定のマージをオフにすることができます。その条件については該当する項目を参照してください。

Claude Code は、親が提供する値に対して、これとは別に次のチェックも適用します。

* いずれかの管理ソースが `allowManagedPermissionRulesOnly` を設定している場合、より優先度の高いソースでそのキーが未設定であっても、Claude Code は[親が提供する](https://code.claude.com/docs/ja/claude-apps-gateway#restrict-parent-settings)権限の許可ルールと `additionalDirectories` を読み取る時点で破棄します。このキーが自分自身の権限ルールに与える影響は、Claude Code が適用する管理設定、またはマージすることを選択した親設定によって決まります
* Claude Code は、適用する管理設定にある `forceLoginOrgUUID` または `allowedMcpServers` の値を強制し、親が提供する値をブロックします。複数の管理ソースを配信する場合は、[どのソースが `forceLoginOrgUUID` を提供するか](#which-managed-source-supplies-login-keys)を参照してください。

  Claude Code v2.1.273 以降では、`allowManagedMcpServersOnly` がオンの間、[ソース横断キー](#keys-read-from-every-admin-source)として、それを設定している最上位の管理ソースの `allowedMcpServers` リストが適用され、親のリストはブロックされます。親のリストが適用されるのは、どの管理ソースもリストを設定していない場合のみです。`"merge"` でどのソースが各キーを提供するかについては、[`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior) の項目を参照してください。v2.1.223 より前は、いずれかの管理ソースにある値が親の値をブロックしていました
* `availableModels` については、Claude Code は適用する管理設定にある値を強制し、親が提供するリストをブロックします
* `strictKnownMarketplaces` についても同様に、Claude Code は適用する管理設定にあるリストを強制し、親が提供するリストをブロックします。親のリストが適用されるのは、適用されるどの管理ソースもリストを設定していない場合のみです。Claude Code v2.1.282 以降が必要です
* `allowedProviders` については、[選択された管理ソース](#which-managed-source-claude-code-uses)にあるリストが親の提供するリストをブロックし、[`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior) の `"merge"` オプトインでは、いずれかの管理ソースにあるリストがブロックします。Claude Code v2.1.285 以降が必要です
* 親が提供する `blockedMarketplaces` は、管理ソースが設定するブロックリストに加えて適用されます。Claude Code v2.1.282 以降が必要です

#### 管理ルールのみが適用される場合に Cowork のフォルダアクセスを維持する

Claude Desktop アプリの [Cowork](https://claude.com/docs/cowork/overview) セッションは Claude Code 上で実行され、ユーザーが接続したフォルダなどの作業フォルダに対して Cowork が提供する許可ルールが適用されます。

[`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedpermissionrulesonly) を設定すると、それらのフォルダでのファイル編集は事前承認を失います。編集前に確認する Cowork セッションでは、Cowork は権限プロンプトを表示できません。その結果、Claude は各書き込みをブロックされたものとして報告し、その理由として保護された場所、または接続されたフォルダの外にあるパスを挙げます。

書き込みを復元するには、それらのマシンで Claude Code が[選択する](#precedence-within-the-managed-tier)管理ソースに、それらのフォルダの許可ルールを追加します。MDM で管理されたフリートでは、別の管理設定ファイルではなく MDM ポリシーがそれに該当します。この例ではファイル形式を使用していますが、MDM ポリシーでも同じキーを使用できます。この例では `allowManagedPermissionRulesOnly` を設定したまま、各ユーザーのホームディレクトリにある `CoworkProjects` フォルダ配下の編集を許可しています。パスは、ユーザーが接続するフォルダに置き換えてください。

```json managed-settings.json theme={null}
{
  "allowManagedPermissionRulesOnly": true,
  "permissions": {
    "allow": [
      "Edit(~/CoworkProjects/**)"
    ]
  }
}
```

ポリシーをデプロイすると、新しい Cowork セッションで Claude はそのフォルダ配下にファイルを保存できるようになります。絶対パス用の `//` 形式を含むパス構文については、[Read および Edit ルール](https://code.claude.com/docs/ja/permissions.md#read-and-edit)を参照してください。

### 開発者が変更できること

一部の管理キーは、開発者がフラグ、コマンド、または環境変数で変更できるデフォルトを設定します。

次の表は、そうしたキーのうち 5 つについて、開発者がそれぞれを変更する方法と、選択肢を制限するためにデプロイするキーを示しています。

| 管理キー | 開発者が変更する方法 | 選択肢を制限するキー |
| :- | :- | :- |
| [`model`](https://code.claude.com/docs/ja/settings-reference#model) | `--model`、`ANTHROPIC_MODEL`、`/model` | [`deniedModels`](https://code.claude.com/docs/ja/settings-reference#deniedmodels)、またはモデルピッカーの Default オプションも対象にするには [`availableModels`](https://code.claude.com/docs/ja/settings-reference#availablemodels) と [`enforceAvailableModels`](https://code.claude.com/docs/ja/settings-reference#enforceavailablemodels) |
| [`fallbackModel`](https://code.claude.com/docs/ja/settings-reference#fallbackmodel) | `--fallback-model` | `deniedModels` または `availableModels` |
| [`permissions.defaultMode`](https://code.claude.com/docs/ja/settings-reference#permissions-defaultmode) | `--permission-mode`、`--dangerously-skip-permissions`、セッション中の `Shift+Tab` | [`permissions.disableBypassPermissionsMode`](https://code.claude.com/docs/ja/settings-reference#permissions-disablebypasspermissionsmode) など、[1 つのモードをブロックするキー](https://code.claude.com/docs/ja/permissions.md#permission-modes) |
| [`effortLevel`](https://code.claude.com/docs/ja/settings-reference#effortlevel) | `--effort`、`/effort`、`CLAUDE_CODE_EFFORT_LEVEL` | レベルに上限を設ける [`maxEffortLevel`](https://code.claude.com/docs/ja/settings-reference#maxeffortlevel) |
| [`autoCompactWindow`](https://code.claude.com/docs/ja/settings-reference#autocompactwindow) | [`--autocompact`](https://code.claude.com/docs/ja/model-config#set-the-auto-compact-window)、`CLAUDE_CODE_AUTO_COMPACT_WINDOW` | その変数に対する管理された [`env`](https://code.claude.com/docs/ja/settings-reference#env) の値。これはフラグも上書きします。ただし、[Desktop またはセルフホストランナーの起動環境](https://code.claude.com/docs/ja/settings-reference.md#how-env-values-interact-with-your-shell)がすでにその変数を設定している場合を除きます |

その他のキーについては、[設定リファレンス](https://code.claude.com/docs/ja/settings-reference.md#all-settings)の **セッションごとの上書き** の行を参照してください。

管理設定には次の制限もあります。

* **ローカルの管理者権限**：マシンの管理者である開発者は管理ソース自体を編集できます。MDM ツールがプロファイルやファイルを定期的に再デプロイできるのも、HKLM レジストリや macOS の管理対象設定ドメインが存在するのもこのためです。
* **サーバー管理設定のキャッシュ**：開発者がローカルキャッシュを編集すると、その編集は[起動時に適用される場合があります](https://code.claude.com/docs/ja/server-managed-settings.md#security-considerations)。
* **リポジトリの API キー**：リポジトリの設定にある Console 組織の API キーを使って Claude Code を実行する開発者は、[サーバー管理設定を失う可能性があります](https://code.claude.com/docs/ja/server-managed-settings.md#security-considerations)。
* **その他のツール**：管理設定が適用されるのは Claude Code のみです。別のツールから API を呼び出す開発者は管理設定の対象外です。
* **許可ルールと許可リスト**：開発者は `permissions.allow` や `allowedMcpServers` などのリストに[エントリを追加](https://code.claude.com/docs/ja/settings.md#lists-merge-instead-of-overriding)できるため、リストに [`allowManaged*Only` キー](#managed-only-settings)がある場合はそれをデプロイしてください。[`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedpermissionrulesonly) を使用する場合は、依存している拒否ルールと確認ルールも管理設定に移動してください。
* **サンドボックスを広げる許可ルール**：`allowManagedPermissionRulesOnly` を設定しても、開発者は引き続き次の許可ルールを追加できます。
  * **`WebFetch(domain:...)` ルール**：これらを止めるには、[`allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) を `true` に設定します
  * **`Edit` ルール**：開発者のユーザー設定または `--settings` ファイルにあるものは締め出すことができません

## ポリシーが有効であることを確認する

開発者がポリシーが適用されていないと報告している場合、またはロールアウトがフリートへのプッシュ前に完了したことを確認したい場合があります。そのマシン上の 2 つのコマンドがこれに答えます。`/status` は Claude Code が選択した管理対象ソースを表示し、`claude doctor` はドロップしたものをリストします。

### /status でソースを読む

Claude Code が選択した管理対象ソースを確認するには、開発者のマシンのターミナルで [Claude Code CLI](https://code.claude.com/docs/ja/quickstart.md) 内から `/status` を実行し、`Setting sources` 行を読みます。[Claude Desktop](https://code.claude.com/docs/ja/desktop.md) の Code タブでは、このコマンドはこの行を表示しないカードを開きます。

管理対象ソースが有効な場合、その行は `Enterprise managed settings` をリストし、括弧内に Claude Code が選択したソースを表示します。

* `(remote)`：claude.ai またはゲートウェイからのサーバー管理設定
* `(plist)` または `(HKLM)`：MDM または OS ポリシー
* `(file)`、`(drop-ins)`、または `(file + drop-ins)`：`managed-settings.json`、ドロップイン ディレクトリ、またはその両方
* `(remote + file, merged)` または別のリスト（`, merged` で終わる）：組織が[すべての管理対象ソースを構成](#compose-every-managed-source)し、Claude Code がリストされたソースをポリシーにマージしました。下位のソースは、リストに表示されなくても `env` 変数を提供できます。Claude Code v2.1.242 以降が必要です
* `(HKCU)`：ユーザー書き込み可能なレジストリ フォールバック
* `(parent process)`：[埋め込みホスト](#let-an-embedding-host-add-policy)が設定を提供しました
* `(helper)`：選択した MDM またはファイル ソースによって構成された [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper)

次の `/status` 行は、マシンに到達したものの Claude Code が選択しなかった管理対象ソースを名前で示します。

* `Skipped sources`：Claude Code が別のソースを選択しました。順序については [Claude Code が管理対象ソースを組み合わせる方法](#how-claude-code-combines-managed-sources)を参照してください。Claude Code v2.1.242 以降が必要です。
* `Partly applied sources`：開発者が Enterprise Admin Console の組織にサインインしており、そのソースの設定の一部が[組織の設定と併せて適用されます](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#which-settings-take-priority)。Claude Code v2.1.336 以降が必要です

v2.1.242 以降で、デプロイしたソースを名前で示す `/status` 行がない場合は、そのソースを確認してください。

* **管理対象設定ファイルまたは MDM ポリシー**：[OS に対応する場所](#where-each-mechanism-stores-the-policy)に配置されていること、および[ポリシー キー](#how-claude-code-combines-managed-sources)が含まれていることを確認します
* **サーバー管理設定**：v2.1.248 以降では、開発者のマシンのシェルで `claude doctor` を実行して[フェッチ結果](https://code.claude.com/docs/ja/server-managed-settings.md#verify-settings-delivery)を確認します

### Claude Code がドロップしたエントリを見つける

管理対象設定ファイル、MDM プロファイル、レジストリ値、またはサーバー管理ペイロードがスキーマ検証に失敗した場合、Claude Code は最初に修復できる個別エントリ（無効なパーミッション ルールなど）をスキップし、各エントリに対して警告を表示します。Claude Code はその後、値がまだ失敗するものをドロップします。ただし、値が[閉じた状態で失敗するキー](#keys-that-fail-closed)のいずれかに属する場合は除きます。

Claude Code は [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper) が出力する `managedSettings` に対してより厳密です。同じエントリ修復を行いますが、生き残るスキーマ違反は全体のヘルパー実行を失敗させ、起動時に Claude Code は起動を拒否します。これは非ゼロで終了するヘルパーと同じです。

管理対象設定ファイル、ドロップイン ファイル、MDM plist、または HKLM レジストリ値が存在するが JSON オブジェクトとして解析できない場合、Claude Code は起動を拒否し、別の管理者ソースが有効なポリシーを配信する場合でも[ソースを名前で示すエラー](https://code.claude.com/docs/ja/errors.md#managed-settings-document-could-not-be-parsed)を出力します。各ソースは次の場合にこのように失敗します。

* **管理対象設定ファイルまたはドロップイン ファイル**：ファイルが有効な JSON ではない、またはその最上位がオブジェクトではない
* **MDM plist**：macOS の `plutil` が plist が不正形式であると報告する、またはその変換されたコンテンツが JSON オブジェクトではない
* **HKLM レジストリ値**：`Settings` 値が文字列ではない、空である、または JSON オブジェクトを保持していない

3 つのソース状態はこの拒否を引き起こしません。

* 不在のファイル、プロファイル、またはレジストリ値は失敗ではありません。Claude Code はそのソースなしで実行されます。
* 空の管理対象設定ファイルは `{}` としてカウントされます。
* ユーザー書き込み可能な HKCU レジストリ キーの不正形式の値は起動をブロックしません。Claude Code は代わりに `/status` と `claude doctor` で通知として報告します。

管理対象設定ファイル、ドロップイン ファイル、`managed-settings.d/` ディレクトリ、または MDM プロファイルが存在するが読み取ることができず、管理者ソースがポリシーを提供しない場合、アクセスが拒否された場合を除き、セッションは終了します。

* オペレーティング システムが読み取りを拒否した場合（root のみが読み取れるファイルなど）、すべてのセッションはそのソースのポリシーなしで起動します。`/status` と `claude doctor` は失敗を記録し、`-p` を使用した実行では stderr にも出力されます。
* I/O エラーなど、その他の読み取り失敗の場合、すべてのセッションは起動時に[管理者に連絡するよう求めるメッセージ](https://code.claude.com/docs/ja/errors.md#unable-to-read-managed-policy-settings)を表示して終了します。

ドロップされたエントリを見つけるには、3 つの場所のいずれかを確認します。

* インタラクティブ セッションは起動時に無効なエントリをリストするダイアログを表示します。
* `-p` を使用した非インタラクティブ実行は stderr に概要を出力します。
* [`claude doctor`](https://code.claude.com/docs/ja/debug-your-config) は各無効なエントリをそのソースとフィールドでリストします。

#### 閉じた状態で失敗するキー

管理対象ソースが `allowManagedPermissionRulesOnly`、`disableAutoMode`、または `skipDangerousModePermissionPrompt` などの単一の制限的な値を持つトップレベル キーを Claude Code が読み取ることができない値に設定した場合、キーはあなたがそれを修正するまでその制限的な値として読み取られます。レポートはキーが `was present but invalid` であったと言い、Claude Code がそのキーをどの値として扱うかを示します。`sandbox` 内のキーについては、[`sandbox` 内の無効な値](#invalid-values-inside-sandbox)を参照してください。

これらのケースは閉じた状態で失敗しません。

* `null` はキーを削除します。
* デプロイする設定では、無効な `disableAllHooks` は、引用符で囲まれたブール値であっても警告とともにドロップされます。`true` を適用すると、管理対象のフックもアンロードされてしまうためです。[埋め込みホスト](#let-an-embedding-host-add-policy)からの無効な値は、引き続きユーザー、プロジェクト、およびローカルのフックをオフにできます。
* このルールが対象とするその他のすべてのブール キーについては、文字列 `"true"` または `"false"` はそのブール値として読み取られ、`/status` に引用符を削除するよう求める通知が表示されます。

Claude Code は `permissions`、`autoMode`、`worktree`、および `attribution` ブロックをフィールドごとに修復します。全体をドロップするのではなく。

* `permissions.disableBypassPermissionsMode` などのブロック内のロックはその制限的な値として読み取られます。
* 無効な `permissions.defaultMode` は `default` として読み取られます。
* `permissions` 内の `deny` または `ask` リストをまったく読み取れない間は、Claude Code は `allow` と `additionalDirectories` を保留します。これにより、許可が、その横に記述された制限を伴わずに適用されることはありません。レポートには、保留された各許可と、読み取れなかったリストが示されます。
* `autoMode` では、読み取ることができない `soft_deny` または `hard_deny` リスト、または無効なエントリを失った場合、`allow` と `environment` を同じ方法で保留します。

単一の制限的な値を持つキーの閉じた状態で失敗するルールとフィールドごとの修復には Claude Code v2.1.282 以降が必要です。

これらのキーは独自のフォールバックを持ちます。

| フィールド | 存在するが無効な場合の動作 |
| :- | :- |
| `allowedMcpServers` | ユーザーが追加する MCP サーバーが許可されないように、値が修正されるまで空の許可リストとして適用されます。組織が [`managedMcpServers`](https://code.claude.com/docs/ja/settings-reference#managedmcpservers) を通じて配信するサーバーは引き続きロードされ、`managed-mcp.json` サーバーは[許可リストのチェックをスキップするサーバー](https://code.claude.com/docs/ja/managed-mcp.md#servers-that-skip-the-allowlist-check)に従ってロードされます。個別の無効なエントリは削除され、有効なサブセットが適用されます。 |
| [`allowedProviders`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) | 値が修正されるまで空の許可リストとして適用されるため、すべての API プロバイダーが拒否され、そのマシンで Claude Code は起動しません。個別のエントリが既知のプロバイダー名ではないだけの場合、Claude Code はそのエントリをドロップして報告し、残りを適用します。 |
| `allowedHttpHookUrls` | Claude Code は値を修正するまで空の管理[アローリスト](https://code.claude.com/docs/ja/settings-reference.md#allowedhttphookurls)を適用するため、HTTP フックは別の設定ファイルがその URL をリストしている場合にのみ実行されます。個別のエントリが無効なだけの場合、Claude Code はそのエントリを削除し、残りを適用します。 |
| `httpHookAllowedEnvVars` | Claude Code は値を修正するまで空の管理[アローリスト](https://code.claude.com/docs/ja/settings-reference.md#httphookallowedenvvars)を適用するため、ヘッダー変数は別の設定ファイルがそれを名前で示している場合にのみ補間されます。個別のエントリが無効なだけの場合、Claude Code はそのエントリを削除し、残りを適用します。 |
| `allowedChannelPlugins` | 値を修正するまで空のアローリストとして適用されるため、`--channels` に渡されるチャネル プラグインは許可されません。個別のエントリが無効なだけの場合、それを削除し、残りを適用します。 |
| `strictKnownMarketplaces` | 値が修正されるまで空のアローリストとして適用されるため、[マーケットプレイス ソース](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install)は許可されません。無効なエントリ、または `hostPattern` 正規表現がコンパイルされないなど適用できないエントリは削除され、有効なサブセットが適用されます。 |
| `availableModels` | 修正されるまで空のアローリストとして適用されるため、Default モデルのみが利用可能です。文字列以外のエントリは削除され、有効なサブセットが適用されます。 |
| [`availableModelsMatch`](https://code.claude.com/docs/ja/settings-reference#availablemodelsmatch) | 値が修正されるまで `exact` として扱われます。 |
| [`allowedAdminConsoleOrgUUIDs`](https://code.claude.com/docs/ja/settings-reference#allowedadminconsoleorguuids) | 値が修正されるまで空のリストとして扱われます。 |
| `forceLoginOrgUUID` | 値が修正されるまで、組織がログインすることは許可されません。 |
| `gatewayInternalNetworks` | 無効な値がそのマシン上で最も優先度の高いマネージドソースに由来する場合、値が修正されるまで、`/login` はそのマシンでの[クラウドゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway#allow-a-gateway-on-public-address-space-you-own)への新規サインインを拒否します。 |
| `crossSessionInbound` | 最も制限的な値である `refuse` として扱われるため、値が修正されるまで[クロスセッション メッセージ](https://code.claude.com/docs/ja/cross-session-messaging.md#control-inbound-messages)のインバウンドは拒否されます。開発者は[警告](https://code.claude.com/docs/ja/errors.md#crosssessioninbound-must-be-one-of-accept-hold-refuse)を見ます。 |
| `deniedMcpServers` | 個別の無効なエントリは削除され、有効なサブセットが適用されます。完全に無効な値は警告とともにドロップされます。すべてのサーバーを拒否するとポリシーが名前を付けなかったサーバーがブロックされるためです。 |
| [`deniedModels`](https://code.claude.com/docs/ja/settings-reference#deniedmodels) | 文字列以外のエントリは削除され、リストの残りが適用されます。完全に無効な値は警告とともにドロップされ、修正されるまでモデルはブロックされません。 |
| `blockedMarketplaces` | 個別の無効なエントリは削除され、有効なサブセットが適用されます。`hostPattern` 正規表現がコンパイルされないなど、解析されるが決してマッチしないエントリは警告とともに保持されます。修正されるまでは何もブロックしませんが、[マーケットプレイス制限](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install)は有効なままです。完全に無効な値は警告とともにドロップされます。すべてのマーケットプレイスをブロックするとポリシーが名前を付けなかったソースがブロックされるためです。 |
| `sandbox` | ブロック内の 1 つの値が無効な場合、Claude Code はブロック全体をドロップしません。各種類の無効なフィールドに何が起こるかについては、[`sandbox` 内の無効な値](#invalid-values-inside-sandbox)を参照してください。 |
| `sandbox.credentials` | 回復可能な無効なエントリは `mode: "deny"` に低下し、警告が表示されます。回復不可能なエントリは削除されます。有効なエントリは適用されたままです。[管理対象設定の無効な認証情報エントリ](https://code.claude.com/docs/ja/settings-reference.md#invalid-credential-entries-in-managed-settings)を参照してください。 |
| `strictPluginOnlyCustomization` | 値がブール値でも配列でもない場合、`true` として扱われ、4 つのサーフェスすべてをロックします。このバージョンがサーフェスとして認識しない配列エントリは何もロックしません。ステータス ノートはそのようなエントリをカウントするため、タイプミスをチェックできます。 |
| `enabledPlugins` | 無効なエントリは警告とともにドロップされ、他のエントリは適用されたままです。プラグイン ID のマップではない値、またはすべてのエントリが無効な値は、警告とともに全体としてドロップされます。 |

`allowedHttpHookUrls` と `httpHookAllowedEnvVars` は設定ファイル全体でマージされるため、管理対象リストが空の間、ユーザー、プロジェクト、またはローカル設定のエントリは引き続き適用されます。

これら 2 つのキーと `allowedChannelPlugins` のフォールバックには Claude Code v2.1.267 以降が必要です。以前のバージョンは、値またはエントリが無効な場合、キー全体をドロップします。`strictKnownMarketplaces` と `blockedMarketplaces` のフォールバックには Claude Code v2.1.277 以降が必要です。以前のバージョンは、値またはエントリが無効な場合、キー全体をドロップします。`strictPluginOnlyCustomization` と `enabledPlugins` のフォールバックには Claude Code v2.1.282 以降が必要です。

`requiredMinimumVersion` と `requiredMaximumVersion` は設計上オープンに失敗します。無効な値は適用されるのではなくドロップされます。

#### `sandbox` 内の無効な値

管理対象 `sandbox` ブロック内の 1 つの値が無効な場合、Claude Code はブロック全体をドロップしません。各フィールドを独立して検証するためです。このフィールドごとの処理には Claude Code v2.1.283 以降が必要です。v2.1.283 より前のバージョンでは、`credentials` 以外の値が無効な場合、Claude Code は [`credentials`](https://code.claude.com/docs/ja/settings-reference#invalid-credential-entries-in-managed-settings) を除くすべての `sandbox` フィールドをドロップします。

無効なフィールドに対して取得する警告は、フィールドを名前で示し、それに何が起こるかを示します。何が起こるかは、フィールドが何を制御するかによって異なります。

* Boolean キーを引用符で囲まれた `"true"` または `"false"` に設定した場合、値はその Boolean としてカウントされます。警告の代わりに、`/status` は引用符を削除するよう求める通知を表示します。
* `failIfUnavailable` が無効な場合、Claude Code は値を `true` として扱うのではなくドロップするため、読み取り不可能な値によってフリート全体でセッションの開始が妨げられることはありません。
* Claude Code は他のすべての無効な Boolean を、値が修正されるまでサンドボックスを最も厳密に保つ値として扱います。`enabled` や `network.allowManagedDomainsOnly` など、サンドボックスまたはその制限の 1 つをオンにするキーは `true` としてカウントされます。`allowUnsandboxedCommands` など、それを緩和するキーは `false` としてカウントされます。
* `credentials` 外のリスト（`excludedCommands` や `network.allowedDomains` など）では、Claude Code は無効なエントリをドロップし、リストの残りを保持します。配列ではないリスト、または有効なエントリがないリストは、まったく適用されません。
* `network.deniedDomains` またはそのいずれかのエントリが無効な間、Claude Code は `network.allowedDomains` も保留するため、管理対象アローリストは拒否リストを修正するまで何も許可しません。
* `filesystem.denyRead`、`filesystem.denyWrite`、またはそのいずれかのエントリが無効な間は、拒否リストを修正するまで、Claude Code は `filesystem.allowRead` と `filesystem.allowWrite` の両方も保留します。

## マネージドソースのみが設定できるキー

Claude Code は以下のキーをマネージドソースからのみ読み込みます。ユーザーまたはプロジェクト設定ファイルに配置しても効果がありません。

マネージドのみのキーの中には、別のキーをロックするものがあります。たとえば、`sandbox.network.allowedDomains` は任意のレベルで設定できますが、`sandbox.network.allowManagedDomainsOnly` を設定するとサンドボックスはマネージド値のみを尊重します。

このテーブルは権限、プラグイン、配信制御をカバーしています。ここに記載されていないキーについては、[設定リファレンス](https://code.claude.com/docs/ja/settings-reference.md#all-settings)インデックスの Scope 列に、それがマネージドのみかどうかが記載されています。

| 設定 | 説明 |
| :- | :- |
| [`allowAllClaudeAiMcps`](https://code.claude.com/docs/ja/settings-reference#allowallclaudeaimcps) | デプロイされた `managed-mcp.json` と一緒に Claude Code が自身で取得する claude.ai コネクタを読み込みます。それ以外の場合は抑制されます |
| [`allowedChannelPlugins`](https://code.claude.com/docs/ja/settings-reference#allowedchannelplugins) | メッセージをプッシュできるチャネルプラグインの許可リスト。設定時にデフォルトの Anthropic 許可リストを置き換えます。`channelsEnabled: true` が必要です。[チャネルプラグインの実行を制限する](https://code.claude.com/docs/ja/channels.md#restrict-which-channel-plugins-can-run)を参照してください |
| [`allowManagedHooksOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedhooksonly) | `true` の場合、どのフックが実行されるかを制限します。完全な効果リストについては[`allowManagedHooksOnly` の下で実行されるもの](https://code.claude.com/docs/ja/settings-reference#what-runs-under-allowmanagedhooksonly)を参照してください |
| [`allowManagedMcpServersOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedmcpserversonly) | `true` の場合、管理設定からの `allowedMcpServers` のみが尊重されます。どのマネージドソースがこれを設定できるかについては[すべての管理者ソースから読み込まれるキー](#keys-read-from-every-admin-source)を参照し、[マネージド MCP 設定](https://code.claude.com/docs/ja/managed-mcp.md)を参照してください |
| [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/ja/settings-reference#allowmanagedpermissionrulesonly) | 開発者の設定からの権限ルールのうち、どれが適用されるかを制限します |
| [`blockedMarketplaces`](https://code.claude.com/docs/ja/settings-reference#blockedmarketplaces) | マーケットプレイスソースのブロックリスト。ブロックされたソースはダウンロード前にチェックされるため、ファイルシステムに触れることはありません。[マネージドマーケットプレイス制限](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install)を参照してください |
| [`channelsEnabled`](https://code.claude.com/docs/ja/settings-reference#channelsenabled) | 組織の[チャネル](https://code.claude.com/docs/ja/channels.md)を許可します。各プランのデフォルトについては[エンタープライズ制御](https://code.claude.com/docs/ja/channels.md#enterprise-controls)を参照してください |
| [`disableCommandPluginSources`](https://code.claude.com/docs/ja/settings-reference#disablecommandpluginsources) | `true` の場合、[`command` プラグインソース](https://code.claude.com/docs/ja/plugins/marketplace-reference#command-plugin-source)を完全にブロックするため、マーケットプレイスで宣言されたコマンドは実行されません。また、マーケットプレイスの[`headersHelper` コマンド](https://code.claude.com/docs/ja/plugins/host-marketplace#authenticate-archive-downloads)もブロックします。ただし、管理設定自体が宣言するマーケットプレイスは除きます。設定されていない場合は、`allowManagedHooksOnly` に従います。Claude Code v2.1.229 以降が必要であり、`headersHelper` ブロックには v2.1.238 以降が必要です |
| [`disableDirectMcpSkills`](https://code.claude.com/docs/ja/settings-reference#disabledirectmcpskills) | [claude.ai コネクタ以外の MCP サーバーからのスキル](https://code.claude.com/docs/ja/mcp.md#turn-on-skills-for-an-organization)を制御します。`false` に設定すると Team および Enterprise プランまたは[クラウドプロバイダー](https://code.claude.com/docs/ja/mcp.md#mcp-skills-on-cloud-providers)でこれらがオンになります。`true` に設定するとオフになります。MCP サーバーからのスキルには Claude Code v2.1.331 以降が必要です。クラウドプロバイダーでは v2.1.347 以降が必要です |
| [`disableSideloadFlags`](https://code.claude.com/docs/ja/settings-reference#disablesideloadflags) | 起動時に `--plugin-dir`、`--plugin-url`、`--agents`、`--mcp-config` フラグを拒否します。クラウドセッションでは、Claude Code は代わりにセッションを開始し、サーバー配信の `--mcp-config` サーバーを無視します。ただし、[`disableSideloadFlags` のエントリ](https://code.claude.com/docs/ja/settings-reference#disablesideloadflags)に記載されているものなどの例外があります。Claude Code v2.1.193 以降が必要です |
| [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/ja/settings-reference#forceremotesettingsrefresh) | `true` の場合、サーバー管理設定を取得するセッションは起動時に新たな取得を待機し、取得に失敗した場合は終了します。[フェイルクローズ実装](https://code.claude.com/docs/ja/server-managed-settings.md#enforce-fail-closed-startup)を参照してください |
| [`managedMcpServers`](https://code.claude.com/docs/ja/settings-reference#managedmcpservers) | すべてのユーザーに自身のサーバーと一緒に提供されるリモート MCP サーバー。何かをロックダウンするのではなく、サーバーを提供します。[管理設定を通じてサーバーを提供する](https://code.claude.com/docs/ja/managed-mcp.md#provide-servers-through-managed-settings)を参照してください。Claude Code v2.1.259 以降が必要です |
| [`managedSourcesBehavior`](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior) | Claude Code が最優先のマネージドソースのみを適用するか、[すべてのマネージドソースを構成する](#compose-every-managed-source)かどうか |
| [`parentSettingsBehavior`](https://code.claude.com/docs/ja/settings-reference#parentsettingsbehavior) | ホスト提供の親設定がマネージドポリシーの下でマージされるかどうか |
| [`pluginSuggestionMarketplaces`](https://code.claude.com/docs/ja/settings-reference#pluginsuggestionmarketplaces) | Claude Code がターミナルでユーザーに提案できるプラグインのマーケットプレイス |
| [`pluginTrustMessage`](https://code.claude.com/docs/ja/settings-reference#plugintrustmessage) | プラグイン信頼警告に追加されるカスタムメッセージ |
| [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper) | 起動時に管理設定を計算する実行可能ファイル。[ポリシーヘルパーで管理設定を計算する](https://code.claude.com/docs/ja/settings-reference.md#policyhelper)を参照してください |
| [`sandbox.filesystem.allowManagedReadPathsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-filesystem-allowmanagedreadpathsonly) | `true` の場合、管理設定からの `filesystem.allowRead` パスのみが尊重されます。`denyRead` はすべてのソースからマージされます |
| [`sandbox.network.allowManagedDomainsOnly`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-allowmanageddomainsonly) | サンドボックスのネットワーク許可リストで、`allowedDomains` や `WebFetch(domain:...)` 許可ルールなどのマネージドの許可エントリのみを尊重します。サンドボックス化されたコマンドに対しては、その他のドメインを自動的にブロックします |
| [`strictKnownMarketplaces`](https://code.claude.com/docs/ja/settings-reference#strictknownmarketplaces) | ユーザーが追加してプラグインのインストール元にできるプラグインマーケットプレイスソースを制御します。[マネージドマーケットプレイス制限](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install)を参照してください |
| [`strictPluginOnlyCustomization`](https://code.claude.com/docs/ja/settings-reference#strictpluginonlycustomization) | ユーザーおよびプロジェクトソースからのスキル、エージェント、フック、MCP サーバーをブロックします。`true` はすべて 4 つをロックし、配列はどれをロックするかを指定します |
| [`wslInheritsWindowsSettings`](https://code.claude.com/docs/ja/settings-reference#wslinheritswindowssettings) | HKLM レジストリまたは `C:\Program Files\ClaudeCode` の下のファイルに設定されている場合、WSL に Windows ポリシーチェーンを読み込ませ、[Windows 管理ドキュメントが存在しない](#present-admin-documents)場合にのみ `/etc/claude-code` を読み込みます。エントリは順序を指定します |

> [!NOTE]
>
> Team および Enterprise プランでは、Owner が [Claude Code 管理者設定](https://claude.ai/admin-settings/claude-code)で組織全体の [Remote Control](https://code.claude.com/docs/ja/remote-control.md) と[クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を有効または無効にします。Owner が Remote Control をオフにすると、Claude Code v2.1.286 以降を実行している接続済みのセッションも切断されます。各セッションは、次に組織のポリシーを更新したとき（約 1 時間に 1 回）に切断されます。それらのセッションで何が起こるかについては、[`Remote Control was turned off by your organization's policy`](https://code.claude.com/docs/ja/remote-control#remote-control-was-turned-off-by-your-organizations-policy) を参照してください。
>
> Remote Control は [`disableRemoteControl`](https://code.claude.com/docs/ja/settings-reference#disableremotecontrol) 設定でデバイスごとに無効にすることもできます。クラウドセッションにはデバイスごとの管理設定キーはありません。
>
> これらの組織設定が特定のマシンに到達したかどうかを確認するには、そこで `claude doctor` を実行し、`Organization policy` 行を読みます。この行は Claude Code がポリシーをどこから読み込んだか、または読み込まなかった理由を示します。Claude Code v2.1.261 以降が必要です。実行中のセッションでは、ポリシーが読み込まれなかった場合、`/status` は同じ行を表示します。

## 組織のテレメトリをオフにする

Claude Code は、Anthropic API を直接、LLM ゲートウェイを通じて、またはカスタム `ANTHROPIC_BASE_URL` を通じて使用するセッションで、デフォルトで Anthropic に運用 [テレメトリ](https://code.claude.com/docs/ja/data-usage.md#telemetry-services) を送信します。[API プロバイダーごとのデフォルト動作](https://code.claude.com/docs/ja/data-usage.md#default-behaviors-by-api-provider) はどのプロバイダーがそれを送信するかを示しています。各人のシェルに依存することなくすべての開発者に対してオフにするには、マネージド設定の `env` ブロックを通じて `DISABLE_TELEMETRY` を配信します。この例は、ポリシーが到達するすべてのユーザーに対して `DISABLE_TELEMETRY` を設定します。

```json theme={null}
{
  "env": {
    "DISABLE_TELEMETRY": "1"
  }
}
```

Claude Code は `1` の値を [承認ダイアログ](https://code.claude.com/docs/ja/server-managed-settings.md#environment-variables-and-the-approval-dialog) を表示せずに適用します。

テレメトリをオフにする場合、Claude Code はポリシーが適用される開発者について、組織の [分析ダッシュボード](https://code.claude.com/docs/ja/analytics.md) に反映される使用データの送信を停止します。この変数は、それらの開発者の [フィーチャーフラグの取得](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching) もオフにします。Remote Control については、[Remote Control 要件](https://code.claude.com/docs/ja/remote-control.md#requirements) を参照してください。

[ポリシーが適用される場所と時期](#where-and-when-a-policy-applies) は各サーフェスに到達する配信メカニズムを示し、[プラットフォーム可用性](https://code.claude.com/docs/ja/server-managed-settings.md#platform-availability) はどのセッションがサーバーマネージド設定フェッチをスキップするかを示しています。

組織がカスタマー管理暗号化キーを使用し、Claude Code をゲートウェイを通じてルーティングする場合、[プロキシとゲートウェイを構成する](https://code.claude.com/docs/ja/third-party-integrations.md#configure-proxies-and-gateways) はこれらのセッションがこの変数を必要とする理由を示しています。

## 関連項目

* [組織向けに Claude Code をセットアップする](https://code.claude.com/docs/ja/admin-setup.md): 強制する内容と方法を決定します
* [サーバーマネージド設定](https://code.claude.com/docs/ja/server-managed-settings.md): claude.ai コンソールまたはゲートウェイからポリシーを配信します
* [マネージド MCP 構成](https://code.claude.com/docs/ja/managed-mcp.md): 開発者が使用できる MCP サーバーを制御します
* [すべての設定](https://code.claude.com/docs/ja/settings-reference.md): すべてのキー。マネージドソースがそれを設定できるかどうか
* [設定ファイルの例](https://code.claude.com/docs/ja/settings-example.md#an-organizations-managed-settings): マネージドキーの形状を示す完全な `managed-settings.json`
