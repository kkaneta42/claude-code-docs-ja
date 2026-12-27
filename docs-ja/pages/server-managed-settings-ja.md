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

# サーバー管理設定を構成する

> デバイス管理インフラストラクチャを必要とせずに、サーバー配信設定を通じて組織全体で Claude Code を一元的に構成します。

サーバー管理設定により、組織の Owner は claude.ai コンソールの [**Organization settings > Claude Code > Managed settings**](https://claude.ai/admin-settings/claude-code) から Claude Code を一元的に構成できます。Claude Code クライアントは、ユーザーが対象となる認証情報を使用して、サーバー管理配信がサポートされているプラットフォームで認証すると、これらの設定を自動的に取得します。対象となる認証情報とプラットフォームについては、[プラットフォームの可用性](#platform-availability)を参照してください。

> [!NOTE]
>
> サーバー管理設定は [Claude for Teams](https://claude.com/pricing?utm_source=claude_code\&utm_medium=docs\&utm_content=server_settings_teams#team-&-enterprise) および [Claude for Enterprise](https://anthropic.com/contact-sales?utm_source=claude_code\&utm_medium=docs\&utm_content=server_settings_enterprise) の顧客向けに利用可能です。
>
> claude.ai の [**Organization settings > Desktop 3P**](https://claude.ai/admin-settings/desktop-deployment) でプロバイダーまたはゲートウェイを設定している場合は、代わりに [Enterprise Admin Console ガイド](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code)に従ってください。

## 要件

サーバー管理設定を使用するには、以下が必要です。

* Claude for Teams または Claude for Enterprise プラン
* Claude 組織の Owner または Primary Owner ロール（設定を表示および編集するため）
* `api.anthropic.com` へのネットワークアクセス

## サーバー管理設定とエンドポイント管理設定の選択

Claude Code は、一元的な構成のための 2 つのアプローチをサポートしています。サーバー管理設定は Anthropic のサーバーから構成を配信します。[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)は、ネイティブ OS ポリシー（macOS 管理設定、Windows レジストリ）または管理設定ファイルを通じてデバイスに直接配置されます。

| アプローチ | 最適な用途 | セキュリティモデル |
| :- | :- | :- |
| **サーバー管理設定** | MDM がない組織、または管理されていないデバイス上のユーザー | Claude Code が起動時に Anthropic のサーバーから取得し、セッション中に 1 時間ごとに更新する設定 |
| **[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)** | MDM またはエンドポイント管理がある組織 | MDM 構成プロファイル、レジストリポリシー、または管理設定ファイルを通じてデバイスに配置される設定 |

デバイスが MDM またはエンドポイント管理ソリューションに登録されている場合、エンドポイント管理設定はより強力なセキュリティ保証を提供します。これは、設定ファイルを OS レベルでユーザーの変更から保護できるためです。エンドポイント管理設定は Anthropic がホストする環境の[クラウドセッション](https://code.claude.com/docs/ja/model-config.md#surface-coverage)に到達しないため、開発者がクラウドセッションを実行する組織はサーバー管理設定も構成することをお勧めします。[自己ホスト環境](https://code.claude.com/docs/ja/self-hosted-environments)内のセッションも、ランナーイメージ内の管理設定ファイルを読み取ります。以下の[設定の優先順位](#settings-precedence)は、そのファイルが適用される場合を示しています。

## サーバー管理設定を構成する

**1. 管理コンソールを開く**

claude.ai コンソールで、[**Organization settings > Claude Code > Managed settings**](https://claude.ai/admin-settings/claude-code) に移動します。

Team または Enterprise の組織で、このページにアクセス権がないと表示された場合は、[Owner または Primary Owner](#access-control) に変更を依頼してください。

**2. 設定を定義する**

設定を JSON として追加します。OS レベルのポリシー配信に限定された設定を除き、[`settings.json` で使用できるすべての設定](https://code.claude.com/docs/ja/settings-reference#all-settings)がサポートされます。その短いリストについては[現在の制限事項](#current-limitations)を参照してください。これには、[フック](https://code.claude.com/docs/ja/hooks.md)、[環境変数](https://code.claude.com/docs/ja/env-vars.md)、および `allowManagedPermissionRulesOnly` などの[管理設定専用の設定](https://code.claude.com/docs/ja/managed-settings.md#managed-only-settings)が含まれます。

この例では、権限の拒否リストを強制し、`bypassPermissions` モードをオフにし、開発者の設定のうちどの[権限ルール](https://code.claude.com/docs/ja/settings-reference.md#allowmanagedpermissionrulesonly)が適用されるかを制限します。

```json theme={null}
{
  "permissions": {
    "deny": [
      "Bash(curl *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true
}
```

これらの拒否ルールには制限があります。

* **`Bash(curl *)`**: [Claude が記述するとおりの](https://code.claude.com/docs/ja/permissions.md#bash-rule-limits) `curl` にマッチし、`sh -c 'curl …'` にはマッチしません。コマンドのテキストに依存しないネットワークの強制には、[`allowManagedDomainsOnly` を含むサンドボックスブロック](https://code.claude.com/docs/ja/sandbox-admin-config)を追加してください。
* **`Read` ルール**: これらのルールだけでは、[スクリプト](https://code.claude.com/docs/ja/permissions.md#what-read-and-edit-rules-cover)や [MCP サーバー](https://code.claude.com/docs/ja/permissions.md#limit-file-access-through-mcp-servers)などのプログラムは引き続き拒否されたファイルを開くことができます。開発者が実行できる MCP サーバーを制限するには、[管理された MCP 許可リストを設定してください](https://code.claude.com/docs/ja/managed-mcp.md#restrict-the-allowlist-to-managed-settings-only)。

フックは `settings.json` と同じ形式を使用します。

この例では、組織全体で `Edit` および `Write` のツール呼び出しの後に監査スクリプトを実行します。

```json theme={null}
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "/usr/local/bin/audit-edit.sh" }
        ]
      }
    ]
  }
}
```

フックはシェルコマンドを実行するため、Claude Code が[承認を求める](#security-approval-dialogs)ときに、ユーザーはまずフックを承認します。

組織が信頼するリポジトリ、バケット、ドメインを [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)の分類器が把握できるように設定するには、同じ方法で `autoMode` ブロックを配信します。`autoMode` のエントリが分類器のブロック対象にどのように影響するか、および `environment`、`allow`、`soft_deny`、`hard_deny` フィールドに関する重要な警告については、[auto モードを設定する](https://code.claude.com/docs/ja/auto-mode-config.md)を参照してください。

**3. 保存してデプロイする**

変更を保存します。Claude Code クライアントは、次回の起動時または 1 時間ごとのポーリングサイクルで更新された設定を受け取ります。

エディターは、公開されている Claude Code 設定の JSON スキーマに照らして JSON をチェックします。解析可能な JSON に問題が見つかった場合は、警告が表示され、保存ボタンのラベルが変わります。設定がすでに保存されている場合のラベルは **Update with errors**、まだ設定が保存されていない場合は **Add with errors** です。スキーマの警告は保存をブロックしないため、このボタンでも保存は行われます。

スキーマは[最新リリースに追従していない場合がある](https://code.claude.com/docs/ja/settings.md#edit-a-settings-file)ため、エディターが[設定リファレンス](https://code.claude.com/docs/ja/settings-reference.md#all-settings)に記載されているキーや値を警告することがあります。Claude Code は保存されたキーと値を受け取り、読み込む際に[独自の検証](#invalid-entries-in-delivered-settings)を実行します。

### 設定の配信を確認する

管理された権限ルールが有効になっていることを確認するには、ユーザーに Claude Code を再起動してもらい、`/permissions` を実行して有効な権限ルールを表示してもらいます。

セッション内で、ユーザーに `/status` を実行してもらいます。サーバー管理設定が適用されている場合、[`Setting sources` 行](https://code.claude.com/docs/ja/managed-settings#read-the-source-in-/status)には、括弧内に `remote` が付いた `Enterprise managed settings` が表示されます。

特定のマシンでの取得結果を確認するには、ユーザーに `claude doctor` を実行してもらい、`Managed settings (remote)` の行を確認します。Claude Code v2.1.248 以降が必要です。この行には、次の 4 つの結果のいずれかが表示されます。

* 配信された設定が読み込まれた
* 組織にサーバー管理設定が構成されていない
* 取得に失敗した（原因と、キャッシュされたポリシーが引き続き適用されるかどうかが表示されます）
* Claude Code が取得をスキップした（理由が表示されます）。取得をスキップするプロバイダーと構成については、[プラットフォームの対応状況](#platform-availability)を参照してください

取得がまだ進行中の場合は、この行にその旨が表示されます。

実行中のセッションでは、取得に失敗した後、および取得スキップの原因の一部（ユーザーのシェルでエクスポートされたサードパーティプロバイダーの変数やカスタムの `ANTHROPIC_BASE_URL` など）について、`/status` に同じ行が表示されます。

### グループごとに異なる設定を割り当てる

Enterprise プランでは、組織全体で 1 つの設定を使う代わりに、メンバーのグループごとに独自の設定を割り当てることができます。組織で [HIPAA が有効になっている](https://code.claude.com/docs/ja/hipaa-setup.md)場合、グループ設定はまだ利用できません。各グループは、ID プロバイダーから SCIM を通じて同期されたグループ、または管理コンソールで管理するカスタムグループとして、すでに存在している必要があります。

各メンバーが受け取る設定は最大 1 つで、どのデバイスでも同じです。

* **設定を持つグループのメンバー**: 所属するグループの中で最も上位にランク付けされた設定
* **それ以外のすべてのユーザー**（設定を持つ唯一のグループが削除されたメンバーを含む）: キャッチオール設定（設定している場合）

設定は互いにマージされず、組織全体の設定ともマージされないため、各設定にはそのグループに持たせたいすべての設定項目を含める必要があります。すべてのメンバーに制限を適用するには、すべてのグループ設定とキャッチオールにその制限を含めてください。

メンバーは以下の手順の最後のステップまで組織全体の設定を受け取り続けるため、事前にすべてを設定してテストできます。

**1. 各グループの設定を追加する**

[**Organization settings > Claude Code > Managed settings**](https://claude.ai/admin-settings/claude-code) で **Add configuration** をクリックし、グループを選択して、開始点を選びます。グループのポリシーを緩める場合は、ID プロバイダーが同期するグループを選択して、誰も管理コンソールで自分自身をそのグループに追加できないようにしてください。

メンバーが現在受け取っている設定を維持しつつ一部の設定項目を変更するには、組織全体の設定のコピーから始めます。設定を編集して保存します。

**2. キャッチオールを設定する**

**Everyone else** の **Set** をクリックし、どのグループ設定にも該当しないメンバー向けの JSON を追加します。これらのメンバーに現在の設定をそのまま適用するには、組織全体の設定を貼り付けます。この手順を省略すると、これらのメンバーのローカルセッションはサーバー管理設定を受け取らず、デバイス上の[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)は引き続き適用されます。

**3. グループをランク付けする**

設定をドラッグして順序を並べ替えます。複数のグループに所属するメンバーは最も上位にランク付けされた設定のみを受け取るため、最も制限の厳しいグループや最も具体的なグループを上位に配置してください。

**4. 誰が何を受け取るかを確認する**

ページ下部の **Check effective settings** でメンバーを検索すると、そのメンバーがどの設定を受け取るかを確認できます。各グループのメンバー、複数のグループに所属するメンバー、どのグループ設定にも該当しないメンバーをそれぞれ確認してください。

**5. グループベースモードに切り替える**

ページ上部のバナーで **Switch to group-based configurations** をクリックして確定します。[次回の起動時にのみ適用されるキー](#fetch-and-caching-behavior)を除き、メンバーは約 1 時間以内に設定を受け取ります。元に戻すには、同じバナーから組織全体モードに切り替えます。組織全体の設定がある場合はそれが再び適用され、グループ設定は保持されます。

グループのモデル制限は、ローカルの Claude Code セッションで有効です。クラウドセッションには、キャッチオールの [`availableModels`](https://code.claude.com/docs/ja/model-config#restrict-model-selection) リストが適用されます。キャッチオールがない場合、グループベースモードに切り替えた後でも、このリストは組織全体の設定から取得されます。キャッチオールで `availableModels` を省略した場合、クラウドセッションでは、メンバーはこのリストによる制限を受けません。

Enterprise プランでは、どちらのモードを使用していても、claude.ai は[サーバー管理設定の `availableModels` リストを Cowork に適用しません](https://code.claude.com/docs/ja/model-config#when-the-allowlist-limits-cowork)。

グループの設定を使用して API リクエストの送信先を設定した場合、それは Claude Code にのみ適用され、API を呼び出す他のツールには適用されません。

#### グループ設定の以前のバージョンを復元する

グループ設定またはキャッチオールの以前のバージョンを表示または復元するには、そのバージョンメニューを使用します。

**1. 設定を開く**

[**Organization settings > Claude Code > Managed settings**](https://claude.ai/admin-settings/claude-code) で設定を開き、**Advanced** タブを選択します。

**2. バージョンを選択する**

`settings.json` の横にあるバージョンメニューで、保存日時と保存者を基にバージョンを選択し、その設定内容を確認します。組織を離れたユーザーは **Unknown organization member** と表示されます。

**3. バージョンを復元する**

**Restore this version** をクリックすると、その設定内容が最新バージョンとして保存されます。その設定を受け取るメンバーは、[次回の起動時にのみ適用されるキー](#fetch-and-caching-behavior)を除き、約 1 時間以内に復元された設定を受け取ります。

グループが組織全体の設定を使用していた時点の設定内容を取得するには、[組織全体の設定](https://claude.ai/admin-settings/claude-code/managed-settings/org-wide)を開きます。より古いバージョンが必要な場合は、そのページのバージョンメニューから選択します。その後、設定内容をグループの設定にコピーします。組織全体のページで **Restore this version** をクリックすると、組織全体の設定が変更されます。

グループ設定またはキャッチオールは削除後に復元できないため、事前にその設定内容をコピーしてください。設定からシークレットを削除する前に、[以前のバージョンに残る内容](#security-considerations)を確認してください。

#### スクリプトからグループ設定に設定項目をコピーする

スクリプトからすべてのグループ設定とキャッチオールに設定項目をコピーするには、ベータ版の [Claude Code Managed Settings API](https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings) を使用します。この API に必要な [Admin API キー](https://platform.claude.com/docs/en/manage-claude/admin-api-keys#create-a-key-for-a-claude-enterprise-organization)を作成できるのは Primary Owner のみです。API は保存されている設定を置き換えるため、コピーした設定項目を含め、各設定の完全な設定内容をそれぞれ個別のリクエストで送信してください。

### アクセス制御

次のロールがサーバー管理設定を管理できます。

* **Primary Owner**
* **Owner**

設定の変更は組織内のすべてのユーザーに適用される可能性があるため、アクセスは信頼できる担当者に限定してください。

### 管理設定専用の設定

ほとんどの[設定キー](https://code.claude.com/docs/ja/settings-reference.md#all-settings)はどのスコープでも機能します。一部のキーは管理設定からのみ読み取られ、ユーザーまたはプロジェクトの設定ファイルに配置しても効果はありません。権限とプラグインの制御については[管理設定専用の設定](https://code.claude.com/docs/ja/managed-settings.md#managed-only-settings)を参照するか、完全な一覧については[すべての設定](https://code.claude.com/docs/ja/settings-reference.md#all-settings)インデックスの Scope 列を確認してください。

### 現在の制限事項

サーバー管理設定には次の制限があります。

* Team プランでは、設定は組織内のすべてのユーザーに一律に適用されます。[グループ設定](#give-groups-different-settings)には Enterprise プランが必要です。Enterprise から Team に移行する前に、メンバーに必要な設定を[組織全体の設定](https://claude.ai/admin-settings/claude-code/managed-settings/org-wide)にコピーしてから、[組織全体モードに切り替えて](#give-groups-different-settings)すべてのユーザーに適用してください。
* [`managed-mcp.json`](https://code.claude.com/docs/ja/managed-mcp) ファイルをサーバー管理設定で配布することはできません。代わりに、`allowedMcpServers` および `deniedMcpServers` ポリシーキーをそこで配信してください。Claude Code v2.1.259 以降では、[`managedMcpServers`](https://code.claude.com/docs/ja/managed-mcp#provide-servers-through-managed-settings) でリモートサーバーを提供することもできます。これは `http` および `sse` サーバーのみを受け付け、ファイルのように排他的な制御は行いません。

  Claude Code は、[システムパス](https://code.claude.com/docs/ja/managed-mcp.md#exclusive-control-with-managed-mcp-json)にデプロイされた `managed-mcp.json` を管理設定の階層とは別に読み取るため、サーバー管理設定が有効な場合でもこのファイルは引き続き適用されます。
* `policyHelper` や `wslInheritsWindowsSettings` など、OS レベルのポリシーソースに限定された設定は反映されません。代わりに MDM またはシステムの `managed-settings.json` ファイルでデプロイしてください。その方法でデプロイされた `policyHelper` は、そのソースが[管理階層内の優先順位](https://code.claude.com/docs/ja/managed-settings.md#precedence-within-the-managed-tier)に従って選択されたものである場合にのみ実行されます。
* SCIM ディレクトリを置き換えた場合、そのグループの設定は新しいディレクトリのグループに引き継がれないため、[再度追加してください](#give-groups-different-settings)。

## 設定の配信

### 設定の優先順位

サーバー管理設定と[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)は、どちらも Claude Code の[設定の階層](https://code.claude.com/docs/ja/settings.md#settings-precedence)の最上位に位置します。ここで設定したキーは、[管理設定の優先順位の例外](https://code.claude.com/docs/ja/settings.md#exceptions-to-managed-settings-precedence)を除き、ユーザー自身の設定ファイルや `--settings` の値にある同じキーよりも優先されます。ユーザーの許可ルールは、[ここで設定した許可ルールとマージされます](https://code.claude.com/docs/ja/settings.md#lists-merge-instead-of-overriding)。リストをロックするには、[開発者が変更できる内容](https://code.claude.com/docs/ja/managed-settings.md#what-a-developer-can-change)を参照してください。

管理層の中では、Claude Code はデフォルトで、少なくとも 1 つのポリシーキーを配信する最初のソースを使用します。確認する順序はサーバー管理設定が先で、次にエンドポイント管理設定です。ただし、[次に説明する例外キー](#per-key-exceptions-across-managed-sources)は除きます。完全な順位付け、制御キーに対する除外規定、すべてのソースを適用するオプトインについては、[Claude Code が管理ソースを組み合わせる方法](https://code.claude.com/docs/ja/managed-settings.md#precedence-within-the-managed-tier)を参照してください。

#### エンドポイント管理設定が引き継ぐ場合

選択されたソースが MDM ポリシーまたは管理設定ファイルで、その `policyHelper` が管理設定を提供する場合は、[ヘルパーの出力が置き換える内容](https://code.claude.com/docs/ja/settings-reference.md#write-the-helper-output)を参照してください。サーバー管理設定がポリシーキーを配信している間、Claude Code は MDM やファイルベースの設定で構成された `policyHelper` を参照しません。

後続のフェッチでサーバー管理設定が削除されていることが判明した場合、Claude Code は次回の起動時ではなく、すぐにそのヘルパーを実行します。その実行が失敗した場合の動作については、[`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper) の項目を参照してください。

エンドポイント管理の plist やレジストリのポリシーにフォールバックする意図で管理コンソールからサーバー管理設定をクリアする場合、[キャッシュされた設定](#fetch-and-caching-behavior)は次回のフェッチが成功するまでクライアントマシン上に残り、`model` のような[次回の起動時にのみ適用される](#fetch-and-caching-behavior)キーは、各クライアントが再起動するまで有効なままであることに注意してください。どの管理ソースが有効かを確認するには `/status` を実行します。

### 管理ソース間でのキーごとの例外

デフォルトでは、Claude Code はほとんどのキーを[1 つの管理ソース](#settings-precedence)から読み取ります。例外には以下が含まれます。

* **ソース横断のロックキー**: サンドボックスの許可リストのロックなど、[管理設定のページに記載されている](https://code.claude.com/docs/ja/managed-settings.md#precedence-within-the-managed-tier)少数のキーです。管理者が制御するいずれかの管理ソースがこれらを設定していれば、Claude Code はそれを尊重します。ユーザーが書き込み可能な HKCU レジストリ層は対象外です。

  [`policyHelper`](https://code.claude.com/docs/ja/settings-reference#policyhelper) が管理設定を提供する場合、これらのチェックが読み取るソースはその出力のみです。ただし [`forceRemoteSettingsRefresh`](https://code.claude.com/docs/ja/settings-reference#forceremotesettingsrefresh) は例外で、Claude Code は起動時に管理者ソースから直接読み取ります。
* **`env` ブロック**: 後述するテレメトリユニットと、認証情報キーと組み合わされたルーティング変数を除き、管理者が制御するソース間でキーごとにマージされます。各環境変数について、それを定義している最も優先度の高いソースが優先され、上位のソースが未設定のままにした変数は下位の管理者ソースが補完します。そのため、サーバー管理設定がその変数を未設定のままにしている場合、またはその変数のキャッシュされたサーバー値が[サーバーによる確認待ちで保留されている](#fetch-and-caching-behavior)間は、エンドポイント管理の `env` エントリが適用されます。Claude Code v2.1.223 以降が必要です。v2.1.223 より前では、Claude Code は選択されたソースの `env` ブロック全体のみを適用します。
  * **テレメトリユニット**: `OTEL_EXPORTER_OTLP_*` エクスポーターキー、`OTEL_LOG_*` コンテンツキャプチャのトグル、`OTEL_LOGS_EXPORTER`、およびベータトレーシング変数の `ENABLE_BETA_TRACING_DETAILED` と `BETA_TRACING_ENDPOINT` は、いずれかを設定している最上位のソースに 1 つのユニットとして従います。`otelHeadersHelper` 認証情報キーを配信するソースもこのユニットを確保しますが、これらの変数が反映されるのは、そのソースが選択されたソースである場合のみです。選択されていないもののこのキーを配信するソースは、これらの変数を一切提供せず、それでも下位のソースがこれらを補完することを妨げます。いずれの場合も、あるソースのエクスポーターエンドポイントが別のソースの認証情報と組み合わされることはありません。
  * **認証情報と組み合わされたルーティング**: `apiKeyHelper` や `otelHeadersHelper` など、選択されたソースでのみ有効な認証情報キーとルーティング変数を組み合わせているソースは、そのスロットで優先された場合にのみ、それらのルーティング変数を提供します。
* **`allowedProviders`**: マシン上で設定されたリストとサーバー管理のリストは、[その項目のスコープに関する注記](https://code.claude.com/docs/ja/settings-reference.md#allowedproviders)に記載されているとおりに組み合わされます。Claude Code v2.1.285 以降が必要です
* **ファーストパーティのサインインキー**: [`forceLoginOrgUUID`](https://code.claude.com/docs/ja/settings-reference#forceloginorguuid) と、[`forceLoginMethod`](https://code.claude.com/docs/ja/settings-reference#forceloginmethod) の `"claudeai"` および `"console"` 値です。MDM ポリシーまたは管理設定ファイルもデプロイしている場合は、すべてのクライアントが v2.1.299 以降を実行するまで、そこと claude.ai のサーバー管理設定の両方でこれらを設定してください。その後にキーを設定する場所と、どのソースの値が適用されるかについては、[ログインキーを提供する管理ソース](https://code.claude.com/docs/ja/managed-settings.md#which-managed-source-supplies-login-keys)を参照してください。
* **[`customHeadersHelper`](https://code.claude.com/docs/ja/settings-reference#customheadershelper)、[`enforceAnthropicSignIn`](https://code.claude.com/docs/ja/settings-reference#enforceanthropicsignin)、[`allowedAdminConsoleOrgUUIDs`](https://code.claude.com/docs/ja/settings-reference#allowedadminconsoleorguuids)**: どのソースがキーを提供するかは、それぞれの項目のスコープに関する注記に記載されています
* **ゲートウェイのサインインキー**: Claude Code は、[`forceLoginGatewayUrl`](https://code.claude.com/docs/ja/settings-reference#forcelogingatewayurl)、[`gatewayInternalNetworks`](https://code.claude.com/docs/ja/settings-reference#gatewayinternalnetworks)、または [`forceLoginMethod`](https://code.claude.com/docs/ja/settings-reference#forceloginmethod) の `"gateway"` 値をサーバー管理設定から読み取ることはありません。そのため、サーバー管理設定にある値は適用されず、MDM ポリシーや管理設定ファイルで設定された値を隠すこともありません。マシン上のどの管理者ソースがこれらを提供するかについては、[`managedSourcesBehavior` の項目](https://code.claude.com/docs/ja/settings-reference#managedsourcesbehavior)を参照してください。

#### マシンの `apiKeyHelper` が有効でない場合

サーバー管理設定が選択されたソースである場合、マシンの管理設定ファイルまたは MDM ポリシーにある `apiKeyHelper` は有効になりません。その場合、次の両方の条件が満たされていれば、Claude Code は保存された claude.ai ログインを使用するセッションで[プロンプトを拒否します](https://code.claude.com/docs/ja/errors.md#claude-code-didnt-send-your-claude-ai-login)。

* ファイルまたはポリシーがクラウドプロバイダーを有効にしている、またはいずれかのソースが Anthropic 以外の API アドレスを設定している
* サーバー管理設定がヘルパーを設定しておらず、Anthropic の API アドレスも指定していない

拒否を解消するには、ヘルパーとその API アドレスを有効なままにするか、サーバー管理設定で Anthropic の API アドレスを指定するか、マシンのポリシーからヘルパーを削除します。この拒否には Claude Code v2.1.314 以降が必要です。

### フェッチとキャッシュの動作

Claude Code は起動時に Anthropic のサーバーから設定をフェッチし、アクティブなセッション中は 1 時間ごとに更新をポーリングします。

[Claude apps ゲートウェイ](#platform-availability)経由でサインインしたクライアントは、ゲートウェイから設定をフェッチし、セッション開始前にそのフェッチを待機するため、以下のリストのフェッチは適用されません。そのフェッチが失敗した場合の動作については、[フェイルクローズ起動を強制する](#enforce-fail-closed-startup)を参照してください。

> [!NOTE]
>
> CLI または VS Code 拡張機能によって保存された Team または Enterprise の claude.ai ログインでは、通常、Anthropic はセッション開始前に組織の設定を必須とします。この要件は、以下の起動時の動作よりも優先されます。この要件が適用される場合、次のようなケースでは開発者は[セッションを開始できません](https://code.claude.com/docs/ja/errors.md#couldnt-load-your-organizations-settings)。
>
> * サインインの有効期限が切れている場合（`claude auth login` を実行するまで）
> * Claude Code が設定も最近のキャッシュコピーも持っていない場合。マシンが `api.anthropic.com` に到達できることを確認してください
>
> `before a session can start` または `Your Claude session has expired` を含む起動時のメッセージは、この要件が適用されていることを意味します。

**キャッシュされた設定がない初回起動時:**

* 初回実行時や `/logout` の後など、開発者が起動時にサインインする場合、Claude Code はセッションを開く前に最大 5 秒間フェッチを待機します。ポリシーが時間内に届いた場合、Claude Code は最初の画面からそれを適用し、その画面に [`companyAnnouncements`](https://code.claude.com/docs/ja/settings-reference#companyannouncements) を表示します。ペイロードが[セキュリティ承認](#security-approval-dialogs)を必要とする場合、Claude Code は待機を終了し、開発者が承認した時点でペイロードを適用します
* フェッチが続行している間、設定が読み込まれて制限が有効になる前に、開発者がセッションを使い始める可能性があります
* フェッチが失敗した場合、開始されたセッションはサーバー管理設定なしで実行され、エンドポイント管理設定は引き続き適用されます。Claude Code は対話型セッションと [Claude Desktop の Code タブ](https://code.claude.com/docs/ja/desktop.md)で、リモートポリシーが適用されていないことを警告します。エンドポイント管理ソースが [`forceRemoteSettingsRefresh`](#enforce-fail-closed-startup) を設定している場合、Claude Code は終了します

**キャッシュされた設定がある 2 回目以降の起動時:**

* キャッシュされた設定は起動時に即座に適用されます。ただし、キャッシュされた `modelPricing` と `managedMcpServers` の値、サーバーがペイロードを確認するまで Claude Code が保留する環境変数、キャッシュされたプラグインリストによる[組み込みガード](https://code.claude.com/docs/ja/plugins/mods/admin.md#know-what-happens-by-default)の削除、位置の変更、または無効化、そしてエンドポイント管理ソースが独自にプラグインを列挙または有効化しているマシンでは、キャッシュされたリストのみが有効化しているプラグインの[組織としての扱い](https://code.claude.com/docs/ja/plugins/mods/admin.md#install-your-organizations-mods)は除きます
* キャッシュされた [`modelPricing`](https://code.claude.com/docs/ja/settings-reference#modelpricing) は、セッションのフェッチがペイロードを確認するまで適用されません。それまでの間、開発者が `/usage` やステータスラインで目にするコストの数値は定価になります
* キャッシュされた [`managedMcpServers`](https://code.claude.com/docs/ja/settings-reference#managedmcpservers) ブロックは、セッションのフェッチがペイロードを確認するまで適用されません。Claude Code は MCP サーバーに接続する前に、そのフェッチを最大 30 秒間待機します。フェッチが失敗するかタイムアウトした場合、セッションは組織のサーバーなしで開始され、`/status` にその旨が表示されます。サーバーは後続のフェッチで確認された時点で接続されます。初回起動時を含む動作の詳細については、[提供されたサーバーが接続されるタイミング](https://code.claude.com/docs/ja/managed-mcp.md#when-provided-servers-connect)を参照してください。Claude Code v2.1.259 以降が必要です
* キャッシュされた [`prependPlugins`](https://code.claude.com/docs/ja/settings-reference#prependplugins)、[`appendPlugins`](https://code.claude.com/docs/ja/settings-reference#appendplugins)、または [`enabledPlugins`](https://code.claude.com/docs/ja/settings-reference#enabledplugins) の値は、セッションのフェッチがペイロードを確認するまで、組み込みガードを削除したり、その位置を変更したり、オフにしたりすることはできません
* [エンドポイント管理ソース](https://code.claude.com/docs/ja/managed-settings.md#choose-a-delivery-mechanism)が独自にプラグインを列挙または有効化しているマシンでは、キャッシュされたリストのみが有効化しているプラグインは、フェッチがペイロードを確認するまで、組織のものではなく[ユーザーのもの](https://code.claude.com/docs/ja/plugins/mods/admin.md#install-your-organizations-mods)として扱われます
* Claude Code はバックグラウンドで最新の設定をフェッチします
* セッションのプロバイダーがキャッシュされた [`allowedProviders`](https://code.claude.com/docs/ja/settings-reference#allowedproviders) リストにない場合、Claude Code は拒否する前にそのフェッチを待機して再度確認することがあります。フェッチが失敗した場合、セッションは拒否されます
* キャッシュされた設定は、最後に成功したフェッチから 24 時間後に有効期限が切れるものとして計画してください
* キャッシュされた設定の有効期限が切れる前に起動時のフェッチが失敗した場合、Claude Code は対話型セッションと Code タブで、キャッシュされたポリシーが有効であることを警告します
* キャッシュされた設定の有効期限が切れた後に起動時のフェッチが失敗した場合、保存された Team または Enterprise の claude.ai ログインを使用している開発者は、通常、セッションを開始できません。開始されたセッションはサーバー管理設定なしで実行されることがあり、その場合、警告にはリモートポリシーが適用されていないことが示されます。代わりに Claude Code を終了させるには、[`forceRemoteSettingsRefresh`](#enforce-fail-closed-startup) を設定します
* フェッチが成功するまで、起動時に保留された値は保留されたままです

Claude Code は、サーバーがセッションのペイロードを確認するまで、キャッシュされた `env` ブロック内のいくつかのカテゴリの変数を保留します。これにより、キャッシュされたプロキシ、認証局、エンドポイント、または認証情報の値によって、ペイロードを確認する設定フェッチがリダイレクト、傍受、または再認証されることを防ぎます。この強化策はサーバーからフェッチされた設定のキャッシュにのみ適用されます。MDM や `managed-settings.json` を通じてデプロイされた[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)は影響を受けません。保留されるカテゴリには以下が含まれます。

* `HTTPS_PROXY`、`NODE_EXTRA_CA_CERTS`、mTLS クライアント証明書の変数 `CLAUDE_CODE_CLIENT_CERT` と `CLAUDE_CODE_CLIENT_KEY` などのプロキシおよび TLS の設定
* `ANTHROPIC_BASE_URL`、`CLAUDE_CODE_USE_BEDROCK` や `CLAUDE_CODE_USE_VERTEX` などのプロバイダー選択変数、`ANTHROPIC_BEDROCK_BASE_URL` などのプロバイダーエンドポイント URL を含む、API ルーティングとプロバイダー選択
* `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、`CLAUDE_CODE_OAUTH_TOKEN` などの認証情報
* 設定ディレクトリのセレクターである `CLAUDE_CONFIG_DIR`
* Claude Code v2.1.223 以降における、認証情報ソースおよび設定ディレクトリのセレクター: `ANTHROPIC_FEDERATION_RULE_ID` や `ANTHROPIC_IDENTITY_TOKEN` などの Workload Identity Federation 変数、プロファイルおよび設定ディレクトリのセレクターである `ANTHROPIC_PROFILE` と `ANTHROPIC_CONFIG_DIR`、オペレーティングシステムのディレクトリ変数である `HOME`、`XDG_CONFIG_HOME`、`APPDATA`、`USERPROFILE`

[対応しているセッション](https://code.claude.com/docs/ja/authentication.md#anthropic-profiles-and-federation-credentials)で Anthropic プロファイルまたはフェデレーション認証情報を使用するには、`claude` を起動するシェルまたはサービスで `ANTHROPIC_PROFILE`、`ANTHROPIC_CONFIG_DIR`、またはフェデレーション変数を設定してください。`api.anthropic.com` に直接接続するセッションは、どちらのブロックが適用されるよりも前にこれらの認証情報を使用するかどうかを決定するため、これらの変数はサーバー管理およびエンドポイント管理の `env` ブロックに含めないでください。フェデレーションは[設定フェッチでは使用されない](#platform-availability)ため、フェデレーションを使用する場合は、エンドポイント管理設定を通じてポリシーを配信してください。

フェッチにプロキシが必要な場合は、次のいずれかで `HTTPS_PROXY` を設定します。

* MDM または `managed-settings.json` を通じた[エンドポイント管理](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)の `env` ブロック。このソースには Claude Code v2.1.223 以降が必要です。v2.1.223 より前では、プロキシが[キャッシュされたサーバーペイロードと並行して適用される](#per-key-exceptions-across-managed-sources)よう、シェル環境またはユーザー設定を使用してください。
* シェル環境
* [ユーザー設定](https://code.claude.com/docs/ja/settings.md#where-settings-live)

`ALL_PROXY` ですでにプロキシを指定している場合でも、`HTTPS_PROXY` を設定してください。

Claude Code は、ほとんどの設定の更新を再起動なしで実行中のセッションに適用します。OpenTelemetry エクスポーターの設定、`model` キー、`env` ブロックからの変数の削除など、一部の更新は次回の起動時にのみ適用されます。

### 配信された設定内の無効なエントリ

ペイロードの一部がスキーマ検証に失敗した場合、Claude Code は検証エラーを表示し、残りの有効な設定をすべて適用します。何が破棄され、どのキーがより厳格な値にフォールバックするかについては、[管理設定内の無効なエントリ](https://code.claude.com/docs/ja/managed-settings.md#invalid-entries-in-managed-settings)を参照してください。Claude Code v2.1.169 以降が必要です。

サーバー管理の配信では、以下の動作が追加されます。

* `~/.claude/remote-settings.json` のキャッシュで実行される起動では、無効なエントリは、そのキャッシュを書き込んだフェッチと同じように扱われます。
  * 検証に失敗したエントリは破棄されたままです。
  * [フェイルクローズするキー](https://code.claude.com/docs/ja/managed-settings.md#keys-that-fail-closed)は、より厳格な値を維持します。
  * 無効な `cleanupPeriodDays` または `desktopSessionCleanupPeriodDays` の値はキャッシュされたコピーに残り、適用されることはありません。
* 次の 3 つの条件がすべて当てはまる場合、Claude Code はペイロードから何も適用せず、キャッシュも変更しません。

  * ペイロード内のすべての設定が検証に失敗している。
  * いずれの設定もより厳格な値にフォールバックしない。
  * ペイロードに、上記 2 つの保持期間キー以外のキーが含まれている。

  この場合、起動時の通知、`/status`、`claude doctor` は、原因 `no setting in the server response could be applied as written` とともに[読み込みの失敗](https://code.claude.com/docs/ja/errors.md#remote-managed-settings-failed-to-load)を報告し、その項目にはセッションがどのポリシーで実行されるかが記載されます。[フェイルクローズ起動を強制する](#enforce-fail-closed-startup)クライアントは、代わりに起動時に終了します。`before a session can start` の時点で組織の設定が必要だというメッセージで起動が停止した場合は、[Claude Code couldn't load your organization's settings](https://code.claude.com/docs/ja/errors.md#couldnt-load-your-organizations-settings) を参照してください。
* [セキュリティ承認ダイアログ](#security-approval-dialogs)は、無効なエントリを除去した後のペイロードを評価するため、除去された無効なエントリが承認を求めて表示されたり、実行されたりすることはありません。

配信の問題をデバッグするには、`claude --debug-file <path>` を実行し、ログで `Remote settings` を検索します。組織に展開する前に、テストマシン上で `claude doctor` を使用してペイロードの変更を検証してください。

### フェイルクローズ起動を強制する

デフォルトでは、起動時にリモート設定のフェッチが失敗した場合、CLI は有効期限内のキャッシュされた設定で続行します。ただし[例外](#fetch-and-caching-behavior)があります。[Claude Code が保留する値](#fetch-and-caching-behavior)は、フェッチが成功するまで保留されたままです。

キャッシュされた設定の有効期限が切れている状態、またはキャッシュされた設定がない状態でフェッチが失敗した場合、保存された Team または Enterprise の claude.ai ログインを使用している開発者は[通常、セッションを開始できません](#fetch-and-caching-behavior)。開始されたセッションはサーバー管理設定なしで実行されることがあり、その場合もデバイス上の[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)は引き続き適用されます。クライアントがキャッシュされたサーバー管理設定で、またはサーバー管理設定がない状態で起動しないようにするには、エンドポイント管理設定で `forceRemoteSettingsRefresh: true` を設定します。

[Claude apps ゲートウェイ](#platform-availability)経由でサインインしたクライアントは、この設定の有無にかかわらず起動時のフェッチを待機し、フェッチの失敗を次のように処理します。

* ユーザーが操作している対話型の起動に対してゲートウェイが `401` を返し、この設定がオフの場合、ゲートウェイはそのサインインを終了しています。Claude Code は [`Cloud gateway session expired — run /login to reconnect.`](https://code.claude.com/docs/ja/errors#cloud-gateway-session-expired) を表示し、ユーザーが `/login` を実行するまで、ゲートウェイからサインアウトした状態でセッションを開きます。
* その他の理由でフェッチが失敗した場合、または `claude auth` サブコマンドを除くその他の種類の起動では、クライアントはエラーで終了します。

サーバー管理設定をフェッチするセッションでこの設定が有効な場合、CLI はリモート設定が新たにフェッチされるまで起動時にブロックします。フェッチが失敗した場合、CLI はポリシーなしで続行するのではなく終了します。[サーバー管理設定をフェッチしない](#platform-availability)セッションは、待機せずに開始されます。

これを有効にするには、管理設定の構成にキーを追加します。

```json theme={null}
{
  "forceRemoteSettingsRefresh": true
}
```

サーバーペイロードが届く前の初回起動時にフェイルクローズ動作を強制するために、このキーを[エンドポイント管理](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)の MDM プロファイルやシステムの `managed-settings.json` ファイルで設定することもできます。このフラグは上記の[優先順位のルール](#settings-precedence)の例外です。キャッシュされたサーバー管理ペイロードが存在する場合でも、管理者が制御するいずれかの管理ソースがこれを設定していれば Claude Code はそれを尊重するため、サーバー管理設定が存在するときに MDM から配信された値が無視されることはありません。

Claude Code は、サーバーから配信された値をキャッシュされた設定から読み取ります。キャッシュされたコピーに頼らずにこの設定を有効な状態に保つには、エンドポイント管理のソースでもこのキーを設定してください。

設定フェッチでは `Cache-Control: no-cache` ヘッダーも送信されるため、中間の HTTP プロキシが古いレスポンスを返すことはありません。

この設定を有効にする前に、ネットワークポリシーで `api.anthropic.com` への接続が許可されていることを確認してください。このエンドポイントに到達できない場合、CLI は起動時に終了し、ユーザーは Claude Code を起動できなくなります。

`claude auth login` などの `claude auth` サブコマンドは、このチェックおよびゲートウェイの起動時終了の対象外です。そのため、期限切れの認証情報が設定フェッチの失敗の原因である場合でも、ユーザーは再認証できます。

### セキュリティ承認ダイアログ

承認ダイアログを表示できる対話型セッションでは、次のすべてが当てはまる場合、Claude Code v2.1.315 以降はダイアログをスキップし、確認せずに配信された設定を適用します。

* Claude Code が、`/login` または `claude auth login` で保存された Team または Enterprise の claude.ai ログインを使用して `api.anthropic.com` から設定をフェッチする
* マシンの [MDM ポリシーまたは管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#which-managed-source-supplies-login-keys)にある [`forceLoginOrgUUID`](https://code.claude.com/docs/ja/settings-reference#forceloginorguuid) 設定が未設定であるか、ログインの組織を含んでいる
* v2.1.337 以降では、マシンが `forceLoginOrgUUID` を設定していない場合、その [`allowedAdminConsoleOrgUUIDs`](https://code.claude.com/docs/ja/settings-reference#allowedadminconsoleorguuids) 設定が未設定であるか、ログインの組織を含んでいる

ダイアログを表示できるその他の対話型セッションでは、Claude Code は承認が必要な設定を適用する前にユーザーに確認します。これには、API キー、`CLAUDE_CODE_OAUTH_TOKEN` 変数、または [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)のサインインを使用して設定をフェッチするセッションが含まれます。このドキュメントでダイアログが表示されると記載している箇所は、これらのセッションについて説明しています。

これらのセッションでは、次のような設定にユーザーの承認が必要であり、ユーザーがそれらを拒否した場合、Claude Code は終了します。

* **シェルコマンドの設定**: `apiKeyHelper`、`statusLine`、`otelHeadersHelper` など、シェルコマンドを実行する設定
* **サンドボックスのバイナリ設定**: `sandbox.bwrapPath`、`sandbox.socatPath`、`sandbox.ripgrep`。これらの各設定は実行ファイルを指しており、Claude Code はその実行ファイルを実行します
* **サンドボックスのネットワークおよび分離の設定**: サンドボックスのプロキシがトラフィックを読み取る、経路を変更する、または認証することを可能にする、あるいはサンドボックスの分離を弱める[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)設定です: `sandbox.network.tlsTerminate`、`sandbox.network.httpProxyPort`、`sandbox.network.socksProxyPort`、`sandbox.credentials`、`sandbox.allowAppleEvents`、`sandbox.allowNestedUserNamespaces`、`sandbox.allowNewRepositories`、`sandbox.enableWeakerNestedSandbox`、`sandbox.enableWeakerNetworkIsolation`、`sandbox.filesystem.disabled`、`sandbox.network.allowAllUnixSockets`、`sandbox.network.allowUnixSockets`、`sandbox.network.allowMachLookup`。`deny` ルールまたは `"preset": "standard"` のみを含む `sandbox.credentials` ブロックは、プロキシに認証情報を与えずにサンドボックスを制限するだけなので、承認は不要です
* **カスタム環境変数**: プロキシやベース URL の変数など、ユーザーの承認を必要とする配信された `env` 変数。[環境変数と承認ダイアログ](#environment-variables-and-the-approval-dialog)を参照してください
* **フックの設定**: すべてのフック定義

[`claudeMd`](https://code.claude.com/docs/ja/settings-reference#claudemd) キーを通じて配信される管理された CLAUDE.md は、Claude Code が実行するコマンドではなく Claude に対する指示テキストであるため、承認は不要です。Claude がそれらの指示に従う際に使用するツールについては、Claude Code は引き続き[権限](https://code.claude.com/docs/ja/permissions.md)をチェックします。v2.1.260 より前では、`claudeMd` の値も承認が必要でした。

`Your organization may apply global configuration to Claude Code` と表示された場合は、そのまま作業を続けてください。これは Team および Enterprise ユーザー向けの通知です。

#### 承認の記憶

Claude Code は承認を設定ディレクトリに記録します。[`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/ja/env-vars) を設定していない場合、このディレクトリは `~/.claude` です。何が記録されるかは、設定フェッチが使用する認証情報によって異なります。

* **`/login` または `claude auth login` で保存された claude.ai ログイン、または[キーレスの Console サインイン](https://code.claude.com/docs/ja/authentication.md#sign-in-without-an-api-key)**: 組織ごとに 1 つの承認で、最後に承認したアカウントが保持します。Claude Code が[承認を求める](#security-approval-dialogs)セッションでは、承認が必要な設定が変更されたとき、または別のアカウントがその組織にサインインしたときに、ダイアログが再表示されます。
* **[Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)のサインイン**: ゲートウェイごとに 1 つの承認です。

  承認が必要な設定が変更されたとき、別のゲートウェイにサインインしたとき、または同じゲートウェイの新しい証明書を受け入れたときに、ダイアログが再表示されます。

  プレーン HTTP で到達するループバックの開発用ゲートウェイについては、Claude Code は承認を保存しないため、サインインするたびにダイアログが再表示されます。
* **その他の認証情報**（API キーや `CLAUDE_CODE_OAUTH_TOKEN` など）: 配信された設定に対する 1 つの承認で、その設定ディレクトリ内の設定のキャッシュコピーとともに保持されます。Claude Code は、承認が必要な設定が変更されたとき、および `/logout` または `claude auth logout` を実行した後にダイアログを再表示します。これらのコマンドはいずれもキャッシュコピーを削除します。

`sandbox.credentials` または `sandbox.network.tlsTerminate` の承認は、同じ配信された設定内の [`sandbox.network.allowedDomains`](https://code.claude.com/docs/ja/settings-reference#sandbox-network-alloweddomains) エントリも対象とします。どちらの設定もその許可リストに作用するためです。`sandbox.network.allowedDomains` 自体は承認を必要としませんが、管理者がこれらのエントリのいずれかを追加または削除すると、ダイアログが再表示されます。

#### 承認ダイアログに応答できない場合

以下の例は、ダイアログに応答できない場合に、承認が必要な設定がどうなるかを示しています。

* **ダイアログを表示できない対話型セッション**: Claude Code は配信された設定を適用せず、最後に承認された設定を維持します。ダイアログは、表示可能な次のセッションで表示されます。
* **`claude install` または `claude update`**: Claude Code はどちらのコマンドの実行中もダイアログを表示しません。コマンドは最後に承認された設定で実行され、ダイアログは次の対話型セッションで表示されます。[`forceRemoteSettingsRefresh`](#enforce-fail-closed-startup) が設定されている場合や [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway)のデプロイなど、Claude Code が起動時に設定フェッチを待機する場合は、代わりにコマンドの実行中にダイアログを表示し、パイプから実行したインストールは失敗します。[インストール中の `Raw mode is not supported`](https://code.claude.com/docs/ja/troubleshoot-install#raw-mode-is-not-supported-during-install) を参照してください。v2.1.246 より前では、Claude Code はこれらのコマンドの実行中にもダイアログの表示を試みていました。
* **ターミナルに出力するがキーボードから読み取れない `claude plugin` コマンド**: Claude Code が起動時に設定フェッチを待機しない場合、コマンドは配信された設定を適用しません。[キャッシュされた設定](#fetch-and-caching-behavior)がない場合、プラグインやマーケットプレイスを変更するコマンドは[エラーで停止します](https://code.claude.com/docs/ja/errors.md#managed-settings-need-your-approval)。キャッシュされた設定がある場合は、最後に承認された設定で実行されます。ダイアログは、次にターミナルで `claude` を実行したときに表示されます。

  コマンドがキーボードから読み取れないのは、Windows で入力をパイプまたはリダイレクトした場合、または macOS と Linux で入力をパイプまたはリダイレクトし、かつ `/dev/tty` も開けない場合です。出力もパイプまたはリダイレクトしている場合、そのコマンドは非対話型の実行として扱われます。
* **ユーザーが応答する前にエラーによってダイアログが閉じられた場合**: Claude Code は配信された設定を適用せず、最後に承認された設定を維持します。ダイアログは、表示可能な次のセッションで再表示されます。
* **非対話型の実行**（`claude -p`、Agent SDK セッション、VS Code 拡張機能のチャットパネルやデスクトップアプリの Code タブでのセッションなど）：Claude Code はダイアログを表示できません。承認が必要となる設定は、ゲートウェイから送信された場合、またはそれを送信した組織が [`forceLoginOrgUUID` と `allowedAdminConsoleOrgUUIDs` の条件](#security-approval-dialogs)を満たしている場合、通常はその実行に適用されます。

  Claude Code は設定を承認済みとして記録しません。また、通常は設定を[キャッシュしない](#fetch-and-caching-behavior)ため、次回の実行では設定を再度フェッチする必要があります。

#### 環境変数と承認ダイアログ

Claude Code は、配信された一部の `env` 変数を、ユーザーに承認ダイアログを表示せずに適用します。これには以下が含まれます。

* 機能およびコマンドのトグル
* `ANTHROPIC_MODEL`、`DISABLE_PROMPT_CACHING`、`CLAUDE_CODE_EFFORT_LEVEL` などのモデル選択と動作の設定
* `DISABLE_AUTO_COMPACT` などのコンテキストウィンドウとコンテキスト圧縮の設定（ただし `CLAUDE_CODE_DISABLE_1M_CONTEXT` は除く）
* ターミナル UI とアクセシビリティのオプション
* 数値の上限、予算、タイムアウト

その他の配信された変数は、有効になる前にユーザーの承認を必要とする場合があります。たとえば、Claude Code が承認を求めるセッションでは、以下の変数は空でない値であれば常に確認の対象になります。

* プロキシまたはベース URL の変数
* `OTEL_EXPORTER_OTLP_ENDPOINT`
* `CLAUDE_CODE_DISABLE_1M_CONTEXT`

配信された変数が承認を必要とする場合、ダイアログにその変数名が表示されるため、ユーザーはポリシーが何を設定しようとしているかを正確に確認できます。

Claude Code は、4 つのプライバシートグル `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`、`DISABLE_ERROR_REPORTING`、`DISABLE_TELEMETRY`、`DO_NOT_TRACK` について、承認が必要かどうかを変数名ではなく配信された値によって判断します。`1` や `true` などの真値は、トラッキング、レポート、その他の必須ではないトラフィックをオフにするだけなので、Claude Code はユーザーに確認せずに適用します。その他の空でない値の場合、Claude Code はダイアログを表示します。

Claude Code は、[`API_FORCE_IDLE_TIMEOUT`](https://code.claude.com/docs/ja/env-vars) についても、承認が必要かどうかを配信された値によって判断します。真値は[ボディのアイドルタイムアウト](https://code.claude.com/docs/ja/network-config.md#streaming-idle-watchdogs)をオンにするだけなので、Claude Code はユーザーに確認せずに適用します。その他の空でない値の場合、Claude Code はダイアログを表示します。v2.1.248 より前では、空でない値であればダイアログが表示されていました。

[`ANTHROPIC_CUSTOM_HEADERS`](https://code.claude.com/docs/ja/env-vars#variables) が承認を必要とするかどうかも、配信された値によって異なります。`Accept-Language` など、リクエストにタグを付けるだけのヘッダーはダイアログなしで適用されます。`Authorization`、`X-Api-Key`、`Host`、`anthropic-beta`、`X-Amzn-Bedrock-*` ヘッダーなど、認証情報、組織またはテナントのセレクター、ルーティングまたはホストの上書き、API の動作に関わるヘッダーを指定する行は承認が必要です。名前が有効な HTTP ヘッダートークンでない行や、値に HTTP ヘッダーが含むことのできない文字が含まれている行も承認が必要です。このチェックはヘッダー名に含まれる単語と照合するため、`client` と `version` を含む `X-Client-Version` も承認が必要です。v2.1.251 より前では、`ANTHROPIC_CUSTOM_HEADERS` の値はすべて承認なしで適用されていました。

[`ENABLE_BETA_TRACING_DETAILED`](https://code.claude.com/docs/ja/env-vars#variables) または [`OTEL_LOG_RAW_API_BODIES`](https://code.claude.com/docs/ja/env-vars#variables) に対する `0` や `false` などの偽値は、詳細なトレーシングや API の生のボディのキャプチャをオフにするだけなので、ダイアログなしで適用されます。いずれかの変数に対するその他の空でない値は承認が必要です。

## プラットフォームの可用性

サーバー管理設定には `api.anthropic.com` への接続が必要です。配信には、以下のいずれかの認証情報も必要です。

* Team または Enterprise OAuth ログイン
* `CLAUDE_CODE_OAUTH_TOKEN` を通じて提供される OAuth トークン
* 直接設定された API キー
* Anthropic プロファイルの `user_oauth`（[Anthropic プロファイル](https://code.claude.com/docs/ja/authentication.md#anthropic-profiles-and-federation-credentials)、ただしプロファイルが Anthropic API 以外の `base_url` を設定していない場合）。Claude Code v2.1.257 以降が必要です。

[`apiKeyHelper`](https://code.claude.com/docs/ja/settings-reference#apikeyhelper) スクリプトによって返されたキーも [Workload Identity Federation](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation) 認証情報も設定フェッチをトリガーしません。Enterprise Admin Console でプロバイダーまたはゲートウェイを設定する場合は、[コンソール設定が適用されるタイミング](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#which-settings-take-priority)を参照してください。

セッションは、認証に使用する認証情報を所有する組織の管理設定を受け取ります。[Claude Console](https://platform.claude.com) の API キーは、そのキーが作成された Console 組織に属しており、これは claude.ai の Team または Enterprise 組織とは別の組織です。そのため、claude.ai の Admin Settings で構成した設定は、会社の Console API キーを使用する CI ジョブなど、そのキーで認証するセッションには届きません。そのジョブに設定を適用するには、以下のいずれかのオプションを使用します。OAuth トークンのオプションは、[`--bare`](https://code.claude.com/docs/ja/headless#start-faster-with-bare-mode) で実行されるジョブには適用されません。bare モードは `CLAUDE_CODE_OAUTH_TOKEN` を読み取らないためです。

* **OAuth トークン**：[`claude setup-token`](https://code.claude.com/docs/ja/authentication#generate-a-long-lived-token) でトークンを生成し、Team または Enterprise 組織に対して認可したうえで、ジョブの環境で `CLAUDE_CODE_OAUTH_TOKEN` として設定します。`ANTHROPIC_API_KEY` など、トークンより[優先される](https://code.claude.com/docs/ja/authentication.md#authentication-precedence)認証情報はその環境から削除してください。
* **エンドポイント管理設定**：ジョブを実行するマシンに[管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)をデプロイします。

メンバーに紐付かない[組織サービスキー](https://code.claude.com/docs/ja/model-config.md#organization-model-restrictions)を使用するセッションは、サーバー管理設定を受け取りません。たとえば、Slack チャンネルの [Claude Tag セッション](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies)はサーバー管理設定を受け取りません。

ユーザーのマシン上の [Cowork](https://claude.com/docs/cowork/overview) セッションでは、Claude Code は claude.ai 管理コンソールからサーバー管理設定をフェッチしません。ローカルおよびリモートの Cowork セッションにどのポリシーが適用されるかについては、[ポリシーが適用される場所と時期](https://code.claude.com/docs/ja/managed-settings.md#where-and-when-a-policy-applies)で説明しています。Cowork ユーザーが claude.ai の git リポジトリから、または Cowork の **Customize** ページや **Plugins** ページからマーケットプレイスを追加する場合も、claude.ai は [`strictKnownMarketplaces`](https://code.claude.com/docs/ja/settings-reference#strictknownmarketplaces) および [`blockedMarketplaces`](https://code.claude.com/docs/ja/settings-reference#blockedmarketplaces) リストを自身で適用します。[制限がどのように機能するか](https://code.claude.com/docs/ja/plugins/org.md#restrict-what-users-can-install) がそのチェックについて説明しています。

サーバー管理設定で [`browserExternalPageTools`](https://code.claude.com/docs/ja/settings-reference#browserexternalpagetools) または [`disableBrowserExternalNavigation`](https://code.claude.com/docs/ja/settings-reference#disablebrowserexternalnavigation) を設定すると、[Cowork とチャットにおけるデスクトップアプリの組み込みブラウザも制限されます](https://code.claude.com/docs/ja/desktop.md#external-browsing-settings-also-apply-to-cowork-and-chat)。デスクトップアプリがこれら 2 つのキーを自身で読み取るためです。

シェルで `CLAUDE_CODE_USE_*` プロバイダー変数またはデフォルト以外の `ANTHROPIC_BASE_URL` をエクスポートする場合、Claude Code はセッションの設定フェッチをスキップします。[`claude doctor` と `/status` はスキップされたフェッチとその原因を報告します](#verify-settings-delivery)。

エクスポートがフェッチを防ぐため、サーバー管理 `env` ブロックでエクスポートをクリアすることはできません。[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms) `env` ブロックもフェッチを復元しません。Claude Code は管理 `env` ブロックを適用する前に適格性をチェックするため、エンドポイント管理値はセッションのプロバイダー選択を変更しますが、フェッチはスキップされたままです。

サーバー管理配信を復元するには、シェルからエクスポートを削除するか、ユーザー設定 `env` ブロックで変数を `""` に設定します。これは適格性チェックの前に適用されます。ユーザーがシェルを変更することに依存せずにポリシーを適用するには、代わりにエンドポイント管理チャネルを通じて設定を配信してください。

Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、および [Claude Platform on AWS](https://code.claude.com/docs/ja/claude-platform-on-aws.md) デプロイメントの場合、自己ホスト型の [Claude apps ゲートウェイ](https://code.claude.com/docs/ja/claude-apps-gateway) は同等のリモート管理設定配信を提供します。ゲートウェイにサインインしたクライアントは、`api.anthropic.com` の代わりにゲートウェイから管理設定をフェッチします。起動時の失敗セマンティクスは異なります。ゲートウェイに到達できないゲートウェイクライアントはキャッシュされた設定にフォールバックする代わりにエラーで終了しますが、時間ごとのバックグラウンド更新は両方のチャネルで fail-open です。

## 監査ログ

設定変更の監査ログイベントは、コンプライアンス API または監査ログエクスポートを通じて利用可能です。アクセスについては、Anthropic アカウントチームにお問い合わせください。

監査イベントには、実行されたアクションのタイプ、アクションを実行したアカウントとデバイス、および前の値と新しい値への参照が含まれます。

## セキュリティに関する考慮事項

サーバー管理設定は一元的なポリシー適用を提供しますが、クライアント側の制御として機能し、セキュリティ境界ではありません。管理されていないデバイスでは、ユーザーは管理者または sudo アクセス権を持つ必要なく、これらをバイパスできます。

| シナリオ | 動作 |
| :- | :- |
| ユーザーがキャッシュされた設定ファイルを編集する | 改ざんされたファイルは起動時に適用される可能性がありますが、[サーバーがペイロードを確認するまで Claude Code が保留する値](#fetch-and-caching-behavior)を除きます |
| ユーザーがキャッシュされた設定ファイルを削除する | [初回起動動作](#fetch-and-caching-behavior)が発生します |
| ユーザーが変更された Claude Code バイナリを実行する | 変更されたクライアントを実行できるユーザーは、クライアント側の制御をバイパスできます |
| ユーザーが古い Claude Code バージョンを実行する | サーバー管理設定より前のバージョンは、これらをフェッチまたは適用しません |
| API が利用不可 | 有効期限切れでないキャッシュされた設定が適用されますが、[例外](#fetch-and-caching-behavior)があります。キャッシュされた設定が有効期限切れまたは存在しない場合、保存された Team または Enterprise の claude.ai ログインでのセッションは[通常開始できません](#fetch-and-caching-behavior)。開始されたセッションは、フェッチが成功するまでサーバー管理設定なしで実行される可能性があります。`forceRemoteSettingsRefresh: true` の場合、または [Claude apps gateway](#platform-availability) でサインインしている場合、キャッシュされたコピーがあっても CLI は起動時に終了します。ただし、[`claude auth` サブコマンド](#enforce-fail-closed-startup)を除きます |
| ユーザーが別の組織で認証する | 管理対象組織外のアカウントには設定が配信されません。これには [Console API キー](#platform-availability)で認証するセッションも含まれます |
| ユーザーが、`.claude/settings.json` の `env` ブロックで `ANTHROPIC_API_KEY` に [Console 組織](#platform-availability)の API キーを設定しているリポジトリで作業する | そのキーには組織の設定が配信されないため、セッションはそれまで適用していたサーバー管理設定の適用を停止する可能性があります。`ANTHROPIC_API_KEY` を使用するセッションを開始時に Claude Code が拒否するようにするには、[ログインを組織に制限する](https://code.claude.com/docs/ja/authentication.md#restrict-login-to-your-organization)の説明に従って、デバイス管理を通じて `forceLoginOrgUUID` または `forceLoginMethod` をデプロイしてください |
| ユーザーが[サードパーティモデルプロバイダー](#platform-availability)を構成する | サーバー管理設定はバイパスされます。これには `CLAUDE_CODE_USE_BEDROCK`、`CLAUDE_CODE_USE_MANTLE`、`CLAUDE_CODE_USE_VERTEX`、`CLAUDE_CODE_USE_FOUNDRY`、`CLAUDE_CODE_USE_ANTHROPIC_AWS`、またはデフォルト以外の `ANTHROPIC_BASE_URL` の設定が含まれます |
| ネットワークトラフィックが傍受またはリダイレクトされる | TLS 検証が無効化されたか、傍受されたトラフィックは、クライアントが受け取る設定を変更できます |

ローカル設定ファイル（`managed-settings.json` を含む）への編集をログに記録するには、[`ConfigChange` フック](https://code.claude.com/docs/ja/hooks#configchange)を使用してください。Claude Code は、サーバー管理設定が到着または更新されるとき、または MDM プロファイルまたはレジストリポリシーが変更されるときにこれらを実行しません。また、フックは `policy_settings` の変更をブロックできません。

ユーザーがクライアントが提供する認証情報でアクセスできる組織を制限するには、Claude ヘルプセンターの[テナント制限を使用したネットワークレベルのアクセス制御の適用](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions)を参照してください。より強力な適用保証については、MDM ソリューションに登録されているデバイスで[エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)を使用してください。

> [!WARNING]
>
> サーバー管理設定からシークレットを削除しても、そのシークレットはその設定の以前のバージョンに残ります。シークレットのローテーションも行ってください。

## 関連項目

Claude Code 構成を管理するための関連ページ：

* [すべての設定](https://code.claude.com/docs/ja/settings-reference.md)：すべての設定キー
* [エンドポイント管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)：IT によってデバイスに配置される管理設定
* [認証](https://code.claude.com/docs/ja/authentication.md)：Claude Code へのユーザーアクセスのセットアップ
* [セキュリティ](https://code.claude.com/docs/ja/security.md)：セキュリティ保護とベストプラクティス
