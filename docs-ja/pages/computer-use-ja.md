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

# Claude に CLI からコンピュータを使用させる

> Claude Code CLI でコンピュータ使用を有効にして、Claude がアプリを開いたり、クリックしたり、入力したり、macOS でスクリーンを表示したりできるようにします。ネイティブアプリをテストし、ビジュアルの問題をデバッグし、ターミナルを離れることなく GUI のみのツールを自動化します。

> [!NOTE]
>
> CLI でコンピュータ使用を利用するには、macOS 14 以降と対話セッションが必要です。コンピュータ使用は Pro、Max、Ultra プランで利用でき、Team および Enterprise プランではパブリックベータとして利用できます。Team および Enterprise では、Claude Code v2.1.336 以降が必要であり、Owner が組織のコンピュータ使用をオンにする必要があります。

コンピュータ使用により、Claude はアプリを開き、スクリーンを制御し、あなたが行うのと同じ方法でマシンで作業できます。CLI から、Claude は Swift アプリをコンパイルし、起動し、すべてのボタンをクリックして、結果をスクリーンショットできます。これらはすべて、コードを書いた同じ会話内で行われます。

このページでは、CLI でコンピュータ使用がどのように機能するかについて説明します。macOS または Windows の Desktop アプリについては、[Desktop でのコンピュータ使用](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer)を参照してください。

## コンピュータ使用でできること

コンピュータ使用は GUI が必要なタスクを処理します。通常、ターミナルを離れて手動で行う必要があるすべてのことです。

* **ネイティブアプリの構築と検証**: Claude に macOS メニューバーアプリを構築するよう依頼します。Claude は Swift を書き、コンパイルし、起動し、すべてのコントロールをクリックして、開く前に動作することを確認します。
* **エンドツーエンド UI テスト**: Claude をローカル Electron アプリに指し、「オンボーディングフローをテストして」と言います。Claude はアプリを開き、サインアップをクリックして、各ステップをスクリーンショットします。Playwright 設定なし、テストハーネスなし。
* **ビジュアルとレイアウトの問題をデバッグ**: Claude に「モーダルが小さいウィンドウでクリップしている」と伝えます。Claude はウィンドウをリサイズし、バグを再現し、スクリーンショットを撮り、CSS にパッチを当て、修正を検証します。Claude はあなたが見るものを見ます。
* **GUI のみのツールを駆動**: デザインツール、ハードウェアコントロールパネル、iOS Simulator、または CLI や API がない独自のアプリと対話します。

## コンピュータ使用が適用される場合

Claude はアプリやサービスと対話するいくつかの方法があります。コンピュータ使用は最も広く、最も遅いため、Claude は最初に最も正確なツールを試します。

* サービスの [MCP サーバー](https://code.claude.com/docs/ja/mcp.md)がある場合、Claude はそれを使用します。
* タスクがシェルコマンドの場合、Claude は Bash を使用します。
* タスクがブラウザ作業で、[Chrome の Claude](https://code.claude.com/docs/ja/chrome.md)がセットアップされている場合、Claude はそれを使用します。
* これらのいずれも適用されない場合、Claude はコンピュータ使用を使用します。

スクリーン制御は、他に何も到達できないもの（ネイティブアプリ、シミュレータ、API のないツール）のために予約されています。

## コンピュータ使用を有効にする

コンピュータ使用は `computer-use` という組み込み MCP サーバーとして利用可能です。有効にするまでデフォルトではオフです。

タスク中に Claude Code が **Turn on computer use?** と尋ねた場合は、**Turn on** を選択すると、`/mcp` で無効にしたプロジェクトを除くすべてのプロジェクトで許可されます。その後、以下の最後のステップで macOS の権限を付与します。他のいずれかの回答を選択した場合、コンピュータ使用はオフのままです。

* **Not now**: Claude Code は後で再度尋ねることがあります
* **Turn off**: `/mcp` でコンピュータ使用を有効にするまで、Claude Code はどのプロジェクトでも再度尋ねません

自分でオンにするには、`/mcp` で `computer-use` が無効と表示されているプロジェクトで次の手順に従います。

**1. MCP メニューを開く**

インタラクティブな Claude Code セッションで、以下を実行します。

```text theme={null}
/mcp
```

サーバーリストで `computer-use` を見つけます。無効として表示されます。

**2. サーバーを有効にする**

`computer-use` を選択し、**Enable** を選択します。Claude Code が **Turn on computer use?** と尋ねた場合は、**Turn on** を選択します。

**3. macOS の権限を付与する**

Claude がコンピューターを使用しようとする最初の時点で、2 つの macOS 権限を付与するプロンプトが表示されます。

* **Accessibility**: Claude がクリック、入力、スクロールできるようにします。macOS 27.0 から 27.2 では、代わりにシステム設定で **Device Control and Data Access** を探してください
* **Screen Recording**: Claude がスクリーンに表示されているものを見ることができるようにします

macOS 27.3 以降で Accessibility を付与するには、**System Settings > Privacy & Security > System & App Protection Override** を開き、**+** をクリックしてターミナルアプリを追加します。次に **Override System Protections** をクリックします。これにより、ターミナルアプリが Mac 全体を制御できるようになります。

**Choose Apps** をクリックすると、Claude は確実にクリックや入力を行えません。すでに **Choose Apps** をクリックした場合は、**System & App Protection Override** からターミナルアプリを削除し、**+** で再度追加してください。

プロンプトには、関連するシステム設定ペインを開くためのリンクが含まれています。両方の権限を付与し、プロンプトで **Try again** を選択します。macOS は Screen Recording を付与した後、Claude Code を再起動する必要がある場合があります。

セットアップ後、Claude に GUI が必要なことを実行するよう依頼します。

```text theme={null}
Build the app target, launch it, and click through each tab to make
sure nothing crashes. Screenshot any error states you find.
```

## セッションごとにアプリを承認する

`computer-use` サーバーを有効にしても、Claude にマシン上のすべてのアプリへのアクセスが許可されるわけではありません。Claude がセッション内で特定のアプリを初めて必要とする場合、ターミナルにプロンプトが表示され、以下が示されます。

* Claude が制御したいアプリ
* クリップボードアクセスなどのリクエストされた追加のアクセス許可
* Claude が作業している間に非表示になる他のアプリの数

**Allow for this session** または **Deny** を選択します。

広い範囲を持つアプリは、承認すると何が許可されるかがわかるように、プロンプトに追加の警告を表示します。

| 警告 | 適用対象 |
| :- | :- |
| コンピューター上でコマンドを実行できます | Terminal、iTerm、VS Code、Warp、およびその他のターミナルと IDE |
| 任意のファイルを開く、変更する、または削除することができ、アプリやスクリプトを実行できます | Finder |
| システム設定を変更できます | System Settings |

Finder を承認すると、Claude がデスクトップ、Dock、または Finder ウィンドウをクリックできるようになります。

Claude の制御レベルはアプリカテゴリによっても異なります。ブラウザと取引プラットフォームはビューのみ、ターミナルと IDE はクリックのみ、その他のほとんどのアプリはフルアクセスです。各レベルで Claude が何を行えるかについては、[Desktop でのアプリの権限](https://code.claude.com/docs/ja/desktop.md#app-permissions)を参照してください。

## Claude がスクリーンでどのように機能するか

フローを理解することで、Claude が何をするかを予測し、どのように介入するかを理解するのに役立ちます。

### 一度に 1 つのセッション

一度に 1 つのセッションだけがコンピュータを使用できます。セッションは最初のコンピュータ使用アクションでロックを取得し、タスクが完了したときではなく、セッションが終了したときにそれを解放します。2 番目のセッションのコンピュータ使用は、ロックを保持しているセッションを示すエラーで失敗します。最初にそのセッションを終了してください。

### Claude が作業している間、アプリは非表示になります

Claude がスクリーンの制御を開始すると、他の表示されているアプリは非表示になり、Claude は承認されたアプリのみと対話します。ターミナルウィンドウは表示されたままで、スクリーンショットから除外されるため、セッションを監視でき、Claude は独自の出力を見ることはありません。

Claude がターンを終了すると、非表示のアプリは自動的に復元されます。

### スクリーンショットは自動的にダウンスケールされます

Claude Code はモデルに送信する前に、すべてのスクリーンショットをダウンスケールします。Retina またはその他の高解像度ディスプレイでディスプレイ解像度を下げたり、ウィンドウをリサイズしたりする必要はありません。16 インチ MacBook Pro をネイティブ Retina 解像度でキャプチャすると 3456×2234 でキャプチャされ、約 1372×887 にダウンスケールされ、アスペクト比が保持されます。

ターゲットサイズを変更する設定はありません。ダウンスケール後、オンスクリーンテキストまたはコントロールが Claude が読むには小さすぎる場合は、ディスプレイ解像度を変更するのではなく、アプリでそれらのサイズを増やします。

### いつでも停止

ターンを停止して非表示のアプリを復元するには、`Esc` を押します。Claude が作業を続ける場合は、ターミナルで `Ctrl+C` を押します。セッションは終了するまで [コンピュータ使用ロック](#one-session-at-a-time)を保持します。

## セーフティと信頼の境界

> [!WARNING]
>
> [サンドボックス化された Bash ツール](https://code.claude.com/docs/ja/sandboxing.md)とは異なり、コンピュータ使用は実際のデスクトップで実行され、承認したアプリへのアクセスがあります。Claude は各アクションをチェックし、オンスクリーンコンテンツからの潜在的なプロンプトインジェクションにフラグを立てますが、信頼の境界は異なります。ベストプラクティスについては、[コンピュータ使用セーフティガイド](https://support.claude.com/en/articles/14128542)を参照してください。

組み込みのガードレールは、設定を必要とせずにリスクを軽減します。

* **アプリごとの承認**: Claude は現在のセッションで承認したアプリのみを制御できます。
* **センチネル警告**: シェル、ファイルシステム、またはシステム設定アクセスを許可するアプリは、承認する前にフラグが立てられます。
* **スクリーンショットから除外されたターミナル**: Claude はターミナルウィンドウを見ることはないため、セッション内のオンスクリーンプロンプトはモデルにフィードバックできません。
* **グローバルエスケープ**: どこからでも `Esc` を押して[実行中のアクションを停止](#stop-at-any-time)できます。
* **ロックファイル**: 一度に 1 つのセッションのみがマシンを制御できます。

## ワークフロー例

これらの例は、コンピュータ使用とコーディングタスクを組み合わせる一般的な方法を示しています。

### ネイティブビルドを検証する

macOS または iOS アプリに変更を加えた後、Claude にコンパイルして 1 回のパスで検証させます。

```text theme={null}
Build the MenuBarStats target, launch it, open the preferences window,
and verify the interval slider updates the label. Screenshot the
preferences window when you're done.
```

Claude は `xcodebuild` を実行し、アプリを起動し、UI と対話し、見つけたものを報告します。

### レイアウトバグを再現する

ビジュアルバグが特定のウィンドウサイズでのみ表示される場合、Claude に見つけさせます。

```text theme={null}
The settings modal clips its footer on narrow windows. Resize the app
window down until you can reproduce it, screenshot the clipped state,
then check the CSS for the modal container.
```

Claude はウィンドウをリサイズし、壊れた状態をキャプチャし、関連するスタイルシートを読みます。

### シミュレータフローをテストする

XCTest を書かずに iOS Simulator を駆動します。

```text theme={null}
Open the iOS Simulator, launch the app, tap through the onboarding
screens, and tell me if any screen takes more than a second to load.
```

Claude はマウスを使用するのと同じ方法でシミュレータを制御します。このフローは CLI に適用されます。Desktop アプリでは、同じリクエストが代わりに [iOS Simulator ペイン](https://code.claude.com/docs/ja/desktop-ios-simulator.md) を開きます。

## Desktop アプリとの違い

CLI と Desktop の各サーフェスは同じコンピューター操作エンジンを共有していますが、いくつかの違いがあります。

| 機能 | Desktop | CLI |
| :- | :- | :- |
| プラットフォーム | macOS および Windows | macOS のみ |
| 有効化 | [設定](https://code.claude.com/docs/ja/desktop.md#enable-computer-use)で切り替え | `/mcp` で `computer-use` を有効化 |
| 拒否したアプリ | [設定](https://code.claude.com/docs/ja/desktop.md#app-permissions)の **Denied apps** で設定 | Desktop アプリのリストを使用します。Claude Code v2.1.339 以降が必要です。 |
| 非表示アプリの自動再表示の切り替え | 任意 | 常にオン |

## トラブルシューティング

### 「Computer use is in use by another Claude session」

別の Claude Code セッションがロックを保持しており、そのセッションが終了するまでロックを保持し続けます。そのセッションを終了してください。他のセッションがクラッシュした場合、Claude がプロセスがもう実行されていないことを検出すると、ロックは自動的に解放されます。

### macOS のアクセス許可プロンプトが繰り返し表示される

macOS は、Screen Recording を付与した後、リクエストプロセスの再起動が必要な場合があります。Claude Code を完全に終了し、新しいセッションを開始します。プロンプトが続く場合は、**System Settings > Privacy & Security > Screen Recording** を開き、ターミナルアプリがリストされ、有効になっていることを確認します。

### `computer-use` が `/mcp` に表示されない

サーバーは適格なセットアップにのみ表示されます。以下を確認してください。

* macOS 14 以降を使用しています。Windows では、代わりに [Desktop でのコンピュータ使用](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer)を使用してください。
* ご利用のプランに[コンピュータ使用が含まれています](https://code.claude.com/docs/ja/feature-availability.md#availability-by-subscription-plan)。`/status` を実行してサブスクリプションを確認します。
* claude.ai を通じて認証されています。コンピュータ使用は Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry などのサードパーティプロバイダーでは利用できません。サードパーティプロバイダーのみを通じて Claude にアクセスする場合、この機能を使用するには別の claude.ai アカウントが必要です。
* インタラクティブセッションを使用しています。コンピュータ使用は `-p` フラグを使用した非インタラクティブモードでは利用できません。
* Team または Enterprise の場合、Claude Code v2.1.336 以降に更新済みです。`claude --version` を実行して確認し、それより古い場合は [Claude Code を更新](https://code.claude.com/docs/ja/setup.md#update-claude-code)してください。
* Team または Enterprise の場合、Owner が組織でコンピュータ使用を有効にしています。アクセス権があることを Owner に確認してもらい、新しいセッションを開始してください。それでも `computer-use` が表示されない場合は、もう一度別のセッションを開始してください。

## 関連項目

* [Desktop でのコンピュータ使用](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer): グラフィカル設定ページを備えた同じ機能
* [Chrome の Claude](https://code.claude.com/docs/ja/chrome.md): Web ベースのタスク用のブラウザ自動化
* [MCP](https://code.claude.com/docs/ja/mcp.md): Claude を構造化ツールと API に接続する
* [サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md): Claude の Bash ツールがファイルシステムとネットワークアクセスを分離する方法
* [コンピュータ使用セーフティガイド](https://support.claude.com/en/articles/14128542): 安全なコンピュータ使用のためのベストプラクティス
