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

# iOS シミュレータでアプリをテストする

> Claude Code Desktop は、Claude がアプリをビルド、実行、またはチェックするときに、iOS シミュレータペインでアプリを開きます。

> [!NOTE]
>
> iOS シミュレータペインは、macOS 上の Claude Code Desktop でパブリックベータ版です。Pro、Max、Ultra、Team、Enterprise プランで利用可能です。ただし、HIPAA 設定が有効になっている Enterprise 組織では利用できません。[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用している場合は利用できません。

iOS シミュレータペインは、Claude Code Desktop の会話の横に Apple の iOS シミュレータで実行されているアプリを表示します。Claude がシミュレータでアプリをビルド、インストール、起動、またはチェックするときに、ペインが自動的に開き、デバイス画面がライブでストリーミングされます。Claude がアプリを実行してテストするのを見守ったり、Claude が作業を続けている間に自分でアプリをタップして操作したりできます。

デスクトップアプリでは Claude がシミュレータを直接操作するため、[コンピュータの使用](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer)は不要で、画面を引き続き使用できます。CLI からは、Claude は代わりに[コンピュータの使用](https://code.claude.com/docs/ja/computer-use.md#test-a-simulator-flow)を通じて iOS シミュレータにアクセスします。

## 要件

シミュレータペインは Apple のシミュレータツールを使用しており、デスクトップアプリには含まれていません。セッションを開始する前に、以下を確認してください。

* Claude Desktop v1.24012.0 以降
* macOS 15 以降を搭載した Mac
* [Xcode](https://developer.apple.com/xcode/)（iOS プラットフォームがインストールされている状態）。これはシミュレータデバイスを提供します。Xcode にまだシミュレータが表示されていない場合は、[シミュレータペインにシミュレータが見つからないと表示される](#the-simulator-pane-says-no-simulators-were-found)を参照してください。
  * Xcode 26.x または Xcode 27 が推奨されており、ペインはどちらでも動作します。複数の Xcode がインストールされている場合は、[シミュレータペインが使用する Xcode を選択する](#choose-which-xcode-the-simulator-pane-uses)を参照してください。
  * iPhone Duo でテストするには、Xcode 27.1 以降が必要です。その他に必要なものについては、[iPhone Duo でアプリをテストする](#test-your-app-on-an-iphone-duo)を参照してください。
  * Apple TV または Apple Vision Pro のシミュレータでテストする場合、その他に必要なものについては、[tvOS または visionOS アプリをテストする](#test-a-tvos-or-visionos-app)を参照してください。

> [!NOTE]
>
> このページでは、「デバイス」はシミュレートされた iPhone または iPad を指し、物理ハードウェアではありません。これらのシミュレータデバイスは、Xcode 27 では Device Hub で、Xcode 26 以前では **Window > Devices and Simulators** で管理します。

Claude がシミュレータペインを使用するには、[ローカルセッション](https://code.claude.com/docs/ja/desktop.md#environment-configuration)が必要です。

### シミュレータペインが使用する Xcode を選択する

複数の Xcode がインストールされている場合（例えば Xcode 26.x と Xcode 27 が並行している場合）、ペインは `xcode-select` が指しているものを使用します。別のインストールを使用するには、そのパスで選択します。

例えば、使用したい Xcode が `/Applications/Xcode-26.4.app` にインストールされている場合は、ターミナルで以下を実行します。

```bash theme={null}
sudo xcode-select -s /Applications/Xcode-26.4.app
```

その後、Claude Desktop を終了して再度開き、ペインが新しく選択された Xcode を使用するようにします。

どのインストールが選択されているかを確認するには、`xcode-select -p` を実行します。これは選択されたインストールの Developer フォルダを出力します。例えば `/Applications/Xcode-26.4.app/Contents/Developer` のようになります。

## シミュレータでアプリを実行する

シミュレータペインを開くためにコマンドや設定は必要ありません。Claude がシミュレータでアプリを実行するときに、ペインが開きます。

**1. iOS プロジェクトを開く**

Claude Code Desktop で **Code** タブを開き、アプリのプロジェクトを [プロジェクトフォルダ](https://code.claude.com/docs/ja/desktop.md#start-a-session)としてセッションを開始します。iOS シミュレータ用にアプリをビルドするプロジェクトであれば、どのプロジェクトでも動作します。

**2. Claude にアプリを実行またはテストするよう依頼する**

タスクをアプリの実行または検証の周辺で表現します。例えば：

```text theme={null}
Build the app and run it in the simulator to check the onboarding flow.
```

**3. シミュレータペインでアプリを見る**

アプリがシミュレータで起動すると、iOS シミュレータペインが会話の横に開きます。Claude がデバイスを初めて使用するときは、デスクトップアプリがアクセスを許可するよう求めます。[Claude にデバイスへのアクセスを許可する](#grant-claude-access-to-a-device)を参照してください。Claude はアプリをインストールし、タップして操作し、画面を読み取って独自の変更を検証しながら、あなたが見守ります。

リクエストがアプリを見ることについてである場合、例えば「新しい画面は正しく見えますか？」という場合、Claude は作業を開始する前にシミュレータを起動します。Claude がバグを修正または画面を変更した後、変更を検証するよう依頼してください。

シミュレータペインは、アプリが実際に起動したデバイスを表示します。特定のデバイスでテストするには、リクエストでそれを指定します。例えば「iPhone SE シミュレータで実行してください」と言えば、Claude はビルドと起動時にそのデバイスをターゲットにします。

Claude が起動したデバイスは Apple の Simulator アプリにも表示され、Xcode 27 の Device Hub にも表示されます。Claude は既に起動しているデバイスにアプリをインストールできます。

### シミュレータペインを自分で開く

セッションにシミュレータが接続されるか、Claude Code が iOS アプリの作業を検出したら、セッションのタイトルバーまたは[サイドパネル](https://code.claude.com/docs/ja/desktop.md#arrange-your-workspace)で **iOS Simulator** を選択します。

ペインがまだデバイスを表示していない場合は、**Attach simulator** をクリックするか、その横の矢印をクリックして特定のデバイスを選択します。シャットダウンしたデバイスを選択すると、それが起動します。Xcode またはそのシミュレータが見つからない場合、ペインは代わりにセットアップステップを表示し、完了するたびにそれらをチェックします。

## シミュレータを自分で制御する

シミュレータペインはビューアだけではなく、インタラクティブです。Claude が作業している間、またはタスク間に、以下を実行できます。

* デバイス画面をクリックしてドラッグすることで、iPhone または iPad でタップとスワイプを実行する
* Apple の Simulator アプリと同じショートカットで iPhone または iPad のハードウェアボタンを押す。**Cmd+Shift+H** でホーム、**Cmd+L** でロック、**Cmd+Up Arrow** と **Cmd+Down Arrow** でボリューム
* ペインの回転ボタンまたは **Cmd+Right Arrow** で iPhone または iPad を時計回りに 4 分の 1 回転させる
* ペイン上部のデバイス名をクリックして別のデバイスを選択し、ペインが表示するデバイスを切り替える。一覧には各シミュレータの OS バージョンと起動状態が表示されます
* **Cmd+S** でスクリーンショットを保存するか、**Cmd+R** でスクリーン録画を保存します。ペインのキャプチャボタンまたはショートカットを使用します。ファイルはデスクトップに保存されます
* ペイン上部のデバイス名をクリックして **Detach simulator** を選択し、デバイスをシャットダウンせずにストリーミングを停止します。ペインは **Attach simulator** 状態に戻ります

ペインの **View** メニューに **Frame rate** と **Resolution** が表示されている場合は、それらを使用してシミュレータからのビデオストリームを調整できます。ペインによって Mac に負荷がかかっている場合は、いずれかの設定を下げます。どちらの設定も、ペインがデバイスを表示する方法を変更し、アプリの実行方法は変更しません。

アプリの画面のどの要素（ボタンやラベルなど）を指しているかを Claude に示すには、その要素をメッセージに追加します。これらの手順には Claude Desktop v18.58791.0 以降が必要です。

1. デバイスの下にあるコントロールで、**Select element** ボタンをクリックします。ペインの幅が狭くてボタンが表示されない場合は、デバイスの下にある **More actions** メニューを開き、**Select element** オプションをクリックします。
2. デバイス画面上の要素をクリックし、開いたカードの **Add to chat** ボタンをクリックします。
3. アプリで再びタップやスワイプを行うには、**Select element** ボタンまたはメニューオプションをもう一度クリックします。

メッセージを送信すると、Claude は追加した各要素の詳細（要素の画像、アクセシビリティラベルと値など）を受け取ります。

あなたと Claude は同じデバイスを操作するため、あなたのタップは Claude が見るアプリの状態を変更します。Claude に特定の画面をチェックさせるには、タップして移動してから依頼します。Claude がデバイスを操作している間、ペインは画面の上に **Claude is using this device** バッジを表示します。バッジが消えるまでタップを控えて、結果があなたの入力ではなくアプリを反映するようにします。

### シミュレータペインを最小化または閉じる

シミュレータペインは最小化することも閉じることもでき、どちらの場合も Claude は引き続きデバイスを使用できます。

* ペインを最小化すると、デバイスは小さいサイズで表示されたままになります。ペインを最小化する方法や再度展開する方法については、[ペインを最小化する](https://code.claude.com/docs/ja/desktop.md#minimize-a-pane)を参照してください。
* フルサイズまたは最小化されたペインを閉じても、[シャットダウンされるほど長く使用されない](#when-simulators-shut-down)場合を除き、デバイスはアタッチされたまま実行され続けます。デバイスを再度表示するには、[ペインを再度開きます](#open-the-simulator-pane-yourself)。

## セッションがデバイスを管理する方法

[並列セッション](https://code.claude.com/docs/ja/desktop.md#work-in-parallel-with-sessions)を実行する場合、各セッションで Claude が使用するシミュレータは、プロンプトでシミュレータを指定しているかどうかによって異なります。

* **プロンプトで指定していない場合**: Claude は、他のセッションが使用していない実行中のシミュレータを選択します。あるセッションで Claude が応答を終えると、別のセッションが同じシミュレータに自身のビルドをインストールできます。別のセッションが使用中のシミュレータをスキップするには、Claude Desktop v18.35363.0 以降が必要です。
* **プロンプトで指定している場合**: そのシミュレータを別のセッションが使用中でも、Claude はそれを使用します。各セッションに専用のシミュレータを割り当てるには、セッションごとのプロンプトで異なるシミュレータ（iPhone 17 と iPhone 17 Pro など）を指定してください。

### 実行中のすべてのシミュレータが使用中の場合

実行中のすべてのシミュレータを他のセッションが使用している場合、次の動作は、Mac のメモリ 8 GB あたり約 1 台の実行中シミュレータという上限によって決まります。

* **上限未満の場合**: Claude は別のシミュレータを起動します
* **上限に達している場合**: Claude は、ユーザーが指定したシャットダウン済みのシミュレータ、またはタスクに必要なデバイスモデルや iOS バージョンのシミュレータを起動します。それ以外の場合、Claude が他の作業を行っている間に空くシミュレータがなければ、別のシミュレータを起動する前にユーザーに確認します。

上限に達したときに確認を行うには、Claude Desktop v18.35363.0 以降が必要です。

### シミュレータがシャットダウンされるタイミング

Claude Code Desktop は、起動したシミュレータが使用されなくなると、それらをシャットダウンします。

* アプリを終了するとき
* シミュレータをアタッチしたすべてのセッションをアーカイブするとき
* ペインからデバイスをデタッチしてから 10 分後
* すべてのローカルセッションで Claude がアイドル状態になった後、約 60 分間使用されなかったとき。使用には、デバイスを表示しているペインが画面上にあることも含まれます。アタッチされたデバイスが Mac のメモリ 8 GB あたり 1 台に達した場合、最も最近使用された 1 台以外は、約 10 分間使用されないとシャットダウンされることがあります。Claude Desktop v19.9903.0 以降が必要です。

これらのいずれかの時点で Device Hub または Apple の Simulator アプリが実行中の場合、Claude Code Desktop は起動したデバイスを実行したままにします。実行中だったのが Device Hub のみで、Claude Code Desktop がまだ開いている場合は、Device Hub が終了した後にデバイスがシャットダウンされます。Apple の Simulator アプリが実行中だった場合、または Device Hub が終了する前に Claude Code Desktop を終了した場合、Claude Code Desktop はそれらのデバイスをシャットダウンしません。

Claude Code Desktop の外で起動したデバイス（Apple の Simulator アプリや Device Hub など）は、自動的にシャットダウンされることはありません。接続されたデバイスをすぐにシャットダウンするには、ペイン上部のデバイス名をクリックし、**Shut down** 項目（例: **Shut down iPhone 17**）を選択します。

## Claude にデバイスへのアクセスを許可する

Claude はデバイスを制御する前に同意を求めますが、アプリのビルドや起動、またはデバイス上で URL を開くことはセッションの権限モードに従います。Claude のアクセスを完全に取り除くには、[シミュレータアクセスをオフにします](#turn-off-simulator-access)。

Claude にデバイスへのアクセスを許可すると、Claude はそのデバイスのスクリーンショットや、画面上の要素のテキストなどのアプリのデバッグデータを受け取ることができます。

### デバイスを初めて許可する

Claude がシミュレータを初めて使用するときは、デスクトップアプリがそれを許可するよう求めます。同意はそのデバイスの制御とスクリーンショットの撮影をカバーします。Claude のデバイスのスクリーンショットは Anthropic に送信され、通常の会話保持設定の下で保持されるため、Claude が使用するデバイスで実際のアカウントにサインインしないでください。

デバイスを許可した後、タップ、入力、スクリーンショットの撮影など、Claude のそのデバイス上のアクションはプロンプトなしに実行されますが、アプリの起動は[権限モード](#actions-that-follow-your-permission-mode)の要求に応じて承認します。

### Claude にアクセスを与えずにデバイスを使用する

Claude にアクセスを与えずにデバイスを自分で使用するには、シミュレータペインで **Attach simulator** をクリックします。開いた権限画面での次の手順は、表示されるボタンによって異なります。

* **Always allow** ボタンが表示される場合は、その横にある **Cancel** をクリックします。
* **Continue** ボタンが表示される場合は、それをクリックし、続いて表示されるダイアログで **Cancel** をクリックします。

デバイスが接続されてユーザー自身のタップで動作し、Claude のアクセスはオフのままです。その後、Claude にアクセスを与えるには、ペインの **Let Claude use it** をクリックします。

### 権限モードに従うアクション

[厳格なサンドボックスモードによってブロックされる](#test-your-app-with-strict-sandbox-mode-on)場合を除き、次の 3 つのアクションは、デバイスを許可した後でも、セッションの [権限モード](https://code.claude.com/docs/ja/permissions.md#permission-modes)に従います。

* デバイス上で URL を開く。例えば、ディープリンクをテストするか、デバイスの Safari でページを読み込むため。URL はデータをデバイスから持ち出す可能性があります。
* アプリをビルドする。`xcodebuild` は Mac 上でプロジェクトのビルドスクリプトを実行するため。既に進行中のビルドをチェックしてもプロンプトは表示されません。
* アプリをインストールして起動する。Claude はユーザーがビルド中のアプリだけでなく、Claude 自身が指定した任意のアプリを実行できるため。

### 厳格なサンドボックスモードをオンにしたままアプリをテストする

[ユーザー、プロジェクト、またはローカル設定](https://code.claude.com/docs/ja/settings.md#find-or-create-your-settings-files)で [Bash サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)と[厳格なサンドボックスモード](https://code.claude.com/docs/ja/sandbox-setup.md#turn-off-the-retry-with-strict-sandbox-mode)がオンになっている場合、Claude のシミュレータツールは[ビルド、実行、URL を開くアクション](#actions-that-follow-your-permission-mode)を拒否します。これらのアクションはサンドボックスの外の Mac 上で実行されることになるため、ブロックされます。

厳格なサンドボックスモードをオンにしたままテストを続けるには、Xcode からシミュレータでアプリを実行し、そのシミュレータでのタップ、入力、スクリーンショットの撮影を Claude に依頼します。

Claude にアプリのビルドと実行を任せるには、厳格なサンドボックスモードをオフにします。これにより、Claude は[シェルコマンドをサンドボックスの外で再試行する](https://code.claude.com/docs/ja/sandbox-setup.md#the-unsandboxed-retry-escape-hatch)こともできるようになります。

1. デスクトップアプリで **Settings > Code** または **Settings > Claude Code**（表示されているほう）を開き、**Strict sandbox mode** トグルをオフにします。オフにすると、ユーザー設定が変更され、すべてのプロジェクトに適用されます。
2. `sandbox` オブジェクトで `"allowUnsandboxedCommands": false` をまだ設定しているユーザー、プロジェクト、またはローカルの設定ファイルがあれば、そこから削除します。その編集を `.claude/settings.json` にコミットすると、チームメイトにも適用されます。

### シミュレータアクセスをオフにする

Claude のシミュレータツールを取り除くには、デスクトップアプリの設定でシミュレータアクセスをオフにします。

シミュレータペインに「Claude's iOS Simulator tools are turned off by your organization.」と表示される場合、組織は次のいずれかの設定を行っています。

* 組織が[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)を必須にしている場合、Claude Desktop v5.1231.0 以降では Claude のシミュレータツールはオフになります。管理者が[管理設定](https://code.claude.com/docs/ja/managed-settings.md)で `sandbox.enabled` を `true` に、`sandbox.allowUnsandboxedCommands` を `false` に設定すると、サンドボックスが必須になります。シミュレータペインで自分でタップすることは引き続きできます。
* 組織が Mac で Claude Desktop の [`allowedWorkspaceFolders`](https://claude.com/docs/third-party/claude-desktop/configuration#allowedworkspacefolders) ポリシーを設定している場合、Claude Desktop v5.1231.0 以降では Claude のシミュレータツールはオフになります。
* `disableMobileSimulatorTools` [管理設定](https://code.claude.com/docs/ja/desktop.md#managed-settings)は Claude のシミュレータツールをブロックします。シミュレータペインは独自のタップで使用可能なままで、設定はアプリ内からオーバーライドできません。

ツールを再びオンにするには、組織が設定したもの（サンドボックスの必須化、`allowedWorkspaceFolders`、`disableMobileSimulatorTools` のいずれか）を削除するよう管理者に依頼してください。ユーザー自身が管理者でサンドボックスを必須にしている場合は、代わりに[サンドボックスを必須にしたままシミュレータツールをオンに保つ](#keep-simulator-tools-on-with-a-required-sandbox)こともできます。

ペインに「The simulator isn't available while the full VM sandbox is required.」と表示される場合、組織は `requireCoworkFullVmSandbox` ポリシーキーを設定しています。このキーは、管理者がキーを削除するまで、シミュレータペインと Claude のシミュレータツールを無効にします。

### サンドボックスを必須にしたままシミュレータツールをオンに保つ

管理設定でサンドボックスを必須にすると、Claude Desktop v5.1231.0 以降では Claude の iOS Simulator ツールはオフになります。サンドボックスを必須にしたままツールを再びオンにするには、管理設定で [`allowMobileSimulatorToolsOutsideSandbox`](https://code.claude.com/docs/ja/settings-reference#allowmobilesimulatortoolsoutsidesandbox) を `true` に設定します。

> [!WARNING]
>
> `allowMobileSimulatorToolsOutsideSandbox` を `true` に設定すると、Claude がシミュレータツールで実行するビルドスクリプトとアプリは、サンドボックスの外の Mac 上で実行されます。

サンドボックスを必須にしているすべての場所にキーを追加します。これはサーバー管理設定、Mac、またはその両方です。

* **[サーバー管理設定](https://code.claude.com/docs/ja/server-managed-settings.md)**: そこで `sandbox.enabled` を `true` に、`sandbox.allowUnsandboxedCommands` を `false` に設定している場合は、キーを追加します。
* **Mac**: Mac の [MDM プロファイルまたは管理設定ファイル](https://code.claude.com/docs/ja/managed-settings.md#where-each-mechanism-stores-the-policy)で `sandbox.enabled` を `true` に、`sandbox.allowUnsandboxedCommands` を `false` に設定している場合は、キーを追加します。`com.anthropic.claudecode` MDM プロファイルが[いずれかのポリシーキーを設定している](https://code.claude.com/docs/ja/managed-settings.md#how-claude-code-combines-managed-sources)場合は、そのプロファイルに追加します。それ以外の場合は、管理設定ファイルに追加します。

`disableMobileSimulatorTools` を `true` に設定している場合、または Mac で `allowedWorkspaceFolders` を設定している場合は、設定したほうを削除してください。どちらかが設定されている間は、`allowMobileSimulatorToolsOutsideSandbox` があってもツールはオフのままです。

次の `managed-settings.json` は、サンドボックスの必須化を維持したまま Claude のシミュレータツールを再びオンにします。

```json managed-settings.json theme={null}
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false
  },
  "allowMobileSimulatorToolsOutsideSandbox": true
}
```

各 Mac で、ユーザーに Claude Desktop を終了して再度開いてもらい、管理設定を再読み込みさせます。

変更を確認するには、開発者にシミュレータペインを開いてもらい、Claude にアプリのビルドと実行を依頼してもらいます。

再起動後もペインに「Claude's iOS Simulator tools are turned off by your organization.」と表示される場合は、次のような設定ミスがないか確認してください。

* サーバー管理設定と Mac の両方でサンドボックスを必須にしているのに、キーを一方にしか設定していない。両方に追加してください。
* MDM プロファイルがポリシーキーを設定している Mac で、管理設定ファイルにキーを設定している。キーをプロファイルに移動してください。
* キーを文字列 `"true"` に設定している。Boolean の `true` を使用してください。

## iPhone Duo でアプリをテストする

シミュレーターペインの iPhone Duo シミュレーターでアプリをテストし、デバイスを閉じた状態、半開きの状態、開いた状態の各ポーズに折りたたむことができます。テストには次のものが必要です。

* Claude Desktop v4.29.0 以降。これはシミュレーターペイン自体に必要な v1.24012.0 よりも新しいバージョンです。アップデートするには、**Claude > Check for Updates…** を開き、アプリを再起動します。
* Xcode 27.1 以降と、iPhone Duo シミュレーターを含むその iOS シミュレーターランタイム。Xcode 27.1 の場合、そのランタイムは iOS 27.1 です。ランタイムがない場合は、[Xcode の Components 設定からダウンロードしてください](https://developer.apple.com/documentation/xcode/downloading-and-installing-additional-xcode-components)。複数の Xcode をインストールしている場合は、[Xcode 27.1 以降を選択してください](#choose-which-xcode-the-simulator-pane-uses)。

ペインで iPhone Duo を開くには、リクエストの中でデバイス名を指定するか、[ペインを自分で切り替えます](#control-the-simulator-yourself)。デバイス一覧にまだ iPhone Duo が含まれていない場合は、その一覧の最後にある **Add simulator…** を選択し、iPhone Duo のデバイスタイプを選びます。

たとえば、アプリの 1 つの画面を各ポーズで Claude に確認させるには、次のようにします。

```text theme={null}
Run the app on the iPhone Duo simulator and check the settings screen closed, half open, and open.
```

### iPhone Duo を折りたたむ

* **自分で折りたたむ**：回転ボタンの隣にある 3 つのポーズボタンのいずれかをクリックします。ボタンの上にポインターを置くと、その名前（**Closed**、**Half open**、**Open**）が表示されます。これらのポーズの中間の角度にするには、ポーズボタンの上にポインターを移動し、その上に表示されるスライダーをドラッグします。
* **Claude に折りたたんでもらう**：3 つのポーズのいずれか、または 1～179 度の半開きのヒンジ角度を指定して依頼します。

### Claude が Xcode のエージェントスキルのエクスポートを求めてきた場合

iPhone Duo でレイアウトを確認する前に、Claude が Xcode のエージェントスキルを[個人用スキルフォルダー](https://code.claude.com/docs/ja/skills.md#where-skills-live)にエクスポートするかどうかを尋ねることがあります。これらのスキルはコーディングエージェントをガイドするために Xcode に付属しているもので、そのフォルダーに置かれると、Claude Code は他のプロジェクトでもそれらを読み込みます。これには、アプリのレイアウトを iPhone Duo に対応させるためのスキルが含まれています。

## tvOS または visionOS アプリをテストする

シミュレーターペインでは、tvOS アプリを Apple TV シミュレーターで、または visionOS アプリを Apple Vision Pro シミュレーターでテストできます。ペインの[要件](#requirements)に加えて、次のものが必要です。

* Claude Desktop v18.35363.0 以降。末尾が `isn’t supported. Use an iPhone or iPad simulator instead.` のエラーが表示された場合は、**Claude > Check for Updates…** を開いてアップデートし、Claude Desktop を再起動してください。
* Apple TV 用の tvOS シミュレーターランタイム、または Apple Vision Pro 用の visionOS シミュレーターランタイム。見つからない場合は、[Xcode の Components 設定からダウンロードしてください](https://developer.apple.com/documentation/xcode/downloading-and-installing-additional-xcode-components)。
* Apple TV または Apple Vision Pro のシミュレーター。まだない場合は、Xcode 27 では [Device Hub で作成し](https://developer.apple.com/documentation/xcode/managing-your-simulated-and-physical-devices-in-device-hub)、Xcode 26 以前では **Window > Devices and Simulators** で作成してください。ペインのデバイスリストにある **Add simulator…** 項目から作成できるのは iOS シミュレーターのみです。

Apple TV または Apple Vision Pro のシミュレーターをペインで開くには、アプリの実行を Claude に依頼する際に、使用するシミュレーターを伝えます。

たとえば、次のプロンプトは tvOS アプリをビルドして Apple TV シミュレーターで確認するよう Claude に依頼します。

```text theme={null}
アプリをビルドして Apple TV シミュレーターで実行し、設定画面を確認してください。
```

また、[ペインのコントロールを使用して](#control-the-simulator-yourself)、Apple TV または Apple Vision Pro のシミュレーターに切り替えたり、スクリーンショットや録画を保存したり、シミュレーターを切り離したりすることもできます。

### Apple TV を操作する

Apple TV シミュレーター上の tvOS アプリを操作するには、シミュレーターペインで TV 画面の横にあるリモコンのボタンをクリックします。キーボードを使用するには、まず TV 画面をクリックします。矢印キーで移動し、**Return** で選択、**Esc** で戻ります。テキストフィールドを選択して入力すると、テキストを入力できます。

スワイプや長押しのジェスチャーをテストするには、実機の Apple TV を使用してください。

### Apple Vision Pro を操作する

Apple Vision Pro シミュレーター上で visionOS アプリを使用するには、シミュレーターペインでシミュレーターの画面をクリックしてタップし、キー入力でテキストを入力します。クリックしたまま押し続けるとピンチしたままの状態になり、ドラッグするとピンチしてドラッグできます。ホームビューを開くには、画面の下にある **Home** をクリックします。両手でのズームをテストするには、Claude にズームするよう依頼してください。

シミュレートされた部屋の中を見回したり移動したりするには、シミュレーター画面の横にある **Look** パッドまたは **Move** パッドの矢印をクリックするか、マウスまたはキーボードを使用します。

| 操作 | マウス | キーボード（画面をクリックした後） |
| :- | :- | :- |
| 見回す | 画面上で右ドラッグまたは **Control** を押しながらドラッグ | **Option** と矢印キー |
| 前後または横に移動する | 画面上でスクロール | **Option+Shift** と矢印キー |

開始時のビューに戻るには、**Look** パッドと **Move** パッドの間にある **Reset view** 矢印をクリックします。

Claude はアプリ内でタップや入力を行えますが、部屋の中を見回したり移動したりすることはできません。アプリのウィンドウが視界の外にある場合は、見えるところまで見回すか移動してから、アプリの確認を Claude に依頼してください。

## 制限事項

Claude はシミュレートされたデバイスのみを操作でき、物理的な iPhone または iPad を制御できません。物理デバイスでテストするには、Xcode から自分でアプリを実行し、表示内容を説明するか、スクリーンショットを会話に添付して Claude が作業できるようにします。

## トラブルシューティング

### Claude がアプリを実行するときにシミュレータペインが開かない

Claude がアプリを実行またはテストしたいことを認識していないか、シミュレータツールが見つからない可能性があります。以下を確認してください。

* 目標を明確に述べます。例えば「iOS シミュレータでアプリを実行し、サインアップフローをタップして操作してください」。
* Xcode と iOS シミュレータがインストールされており、Xcode バージョンが [要件](#requirements)を満たしていることを確認します。
* 組織が Claude Code を管理している場合、[シミュレータツールはポリシーによって無効にされている可能性があります](#turn-off-simulator-access)。
* Enterprise 組織で HIPAA 設定が有効になっている場合、または[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)を使用している場合、シミュレータペインは利用できません。
* シミュレータペインには Claude Desktop v1.24012.0 以降が必要です。**Claude > Check for Updates…** を開き、アプリを再起動します。

### シミュレータペインにシミュレータが見つからないと表示される

Xcode がインストールされていますが、iOS シミュレータがリストされていません。シミュレータペインはセットアップステップを表示し、各ステップが完了するたびにそれらをチェックします。見つからないピースを手動でインストールするには、Xcode の設定から iOS シミュレータランタイムをダウンロードするか、`xcodebuild -downloadPlatform iOS` を実行します。

## 関連項目

* [Desktop でのコンピュータの使用](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer)：専用ペインのないアプリの画面制御
* [CLI からのコンピュータの使用](https://code.claude.com/docs/ja/computer-use.md)：CLI が iOS シミュレータに到達する方法
* [独自の worktree でセッションを実行する](https://code.claude.com/docs/ja/desktop.md#run-a-session-in-its-own-worktree)：セッションが変更を分離する方法
* [Claude Code Desktop を始める](https://code.claude.com/docs/ja/desktop-quickstart.md)
