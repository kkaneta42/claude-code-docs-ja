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

シミュレータペインはシミュレータを直接操作するため、[コンピュータの使用](https://code.claude.com/docs/ja/desktop.md#let-claude-use-your-computer)を必要とせず、画面を乗っ取ったり他のウィンドウを隠したりすることはありません。CLI からは、Claude は [コンピュータの使用](https://code.claude.com/docs/ja/computer-use.md#test-a-simulator-flow)を通じて iOS シミュレータに到達し、マウスで操作するのと同じ方法で画面上のシミュレータを制御します。

## 要件

シミュレータペインは Apple のシミュレータツールを使用しており、デスクトップアプリには含まれていません。セッションを開始する前に、以下を確認してください。

* Claude Desktop v1.24012.0 以降
* Mac（Apple の iOS シミュレータは macOS でのみ実行されるため）
* [Xcode](https://developer.apple.com/xcode/)（iOS プラットフォームがインストールされている状態）。これはシミュレータデバイスを提供します。Xcode にまだシミュレータが表示されていない場合は、[シミュレータペインにシミュレータが見つからないと表示される](#the-simulator-pane-says-no-simulators-were-found)を参照してください。
  * Xcode 26.x または Xcode 27 が推奨されており、ペインはどちらでも動作します。複数の Xcode がインストールされている場合は、[シミュレータペインが使用する Xcode を選択する](#choose-which-xcode-the-simulator-pane-uses)を参照してください。
  * iPhone Duo でテストするには、Xcode 27.1 以降が必要です。その他に必要なものについては、[iPhone Duo でアプリをテストする](#test-your-app-on-an-iphone-duo)を参照してください。

> [!NOTE]
>
> このページでは、「デバイス」はシミュレートされた iPhone または iPad を指し、物理ハードウェアではありません。これらのシミュレータデバイスは、Xcode 27 では Device Hub で、Xcode 26 以前では **Window > Devices and Simulators** で管理します。

シミュレータペインはローカルセッションでのみ利用可能です。[クラウド](https://code.claude.com/docs/ja/desktop.md#run-long-running-tasks-in-the-cloud)および [SSH](https://code.claude.com/docs/ja/desktop.md#ssh-sessions) セッションでは、Claude は Mac 上のシミュレータに到達できないマシン上で実行されます。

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

* デバイス画面をクリックしてドラッグすることでタップとスワイプを実行する
* Apple の Simulator アプリと同じショートカットでハードウェアボタンを押す。**Cmd+Shift+H** でホーム、**Cmd+L** でロック、**Cmd+Up Arrow** と **Cmd+Down Arrow** でボリューム
* 回転ボタンまたは **Cmd+Right Arrow** でデバイスを時計回りに 4 分の 1 回転させる
* ペイン上部のデバイス名をクリックして別のデバイスを選択し、ペインが表示するデバイスを切り替える。一覧には各シミュレータの OS バージョンと起動状態が表示されます
* **Cmd+S** でスクリーンショットを保存するか、**Cmd+R** でスクリーン録画を保存します。ペインのキャプチャボタンまたはショートカットを使用します。ファイルはデスクトップに保存されます
* ペイン上部のデバイス名をクリックして **Detach simulator** を選択し、デバイスをシャットダウンせずにストリーミングを停止します。ペインは **Attach simulator** 状態に戻ります

ペインの **View** メニューに **Frame rate** と **Resolution** が表示されている場合は、それらを使用してシミュレータからのビデオストリームを調整できます。ペインによって Mac に負荷がかかっている場合は、いずれかの設定を下げます。どちらの設定も、ペインがデバイスを表示する方法を変更し、アプリの実行方法は変更しません。

あなたと Claude は同じデバイスを操作するため、あなたのタップは Claude が見るアプリの状態を変更します。Claude に特定の画面をチェックさせるには、タップして移動してから依頼します。Claude がデバイスを操作している間、ペインは画面の上に **Claude is using this device** バッジを表示します。バッジが消えるまでタップを控えて、結果があなたの入力ではなくアプリを反映するようにします。

### シミュレータペインを最小化または閉じる

シミュレータペインは最小化することも閉じることもでき、どちらの場合も Claude は引き続きデバイスを使用できます。

* ペインを最小化すると、デバイスは小さいサイズで表示されたままになります。ペインを最小化する方法や再度展開する方法については、[ペインを最小化する](https://code.claude.com/docs/ja/desktop.md#minimize-a-pane)を参照してください。
* フルサイズまたは最小化されたペインを閉じても、デバイスはアタッチされたまま実行され続けます。デバイスを再度表示するには、[ペインを再度開きます](#open-the-simulator-pane-yourself)。

## セッションがデバイスを管理する方法

プロンプトでシミュレータを指定しない場合、Claude はすでに実行中のシミュレータを使用します。これは、別の[並列セッション](https://code.claude.com/docs/ja/desktop.md#work-in-parallel-with-sessions)がそのシミュレータを開いた場合でも同様です。各セッションに専用のシミュレータを割り当てるには、セッションごとのプロンプトで異なるシミュレータを指定してください。

Claude Code Desktop は、起動したシミュレータが使用されなくなると、それらをシャットダウンします。

* アプリを終了するとき
* セッションをアーカイブするとき
* ペインからデバイスをデタッチしてから 10 分後

これらのいずれかの時点で Device Hub または Apple の Simulator アプリが実行中の場合、Claude Code Desktop は起動したデバイスを実行したままにします。実行中だったのが Device Hub のみで、Claude Code Desktop がまだ開いている場合は、Device Hub が終了した後にデバイスがシャットダウンされます。Apple の Simulator アプリが実行中だった場合、または Device Hub が終了する前に Claude Code Desktop を終了した場合、Claude Code Desktop はそれらのデバイスをシャットダウンしません。

Claude Code Desktop の外で起動したデバイス（Apple の Simulator アプリや Device Hub など）は、自動的にシャットダウンされることはありません。接続されたデバイスをすぐにシャットダウンするには、ペイン上部のデバイス名をクリックし、**Shut down** 項目（例: **Shut down iPhone 17**）を選択します。

## Claude にデバイスへのアクセスを許可する

Claude はデバイスを制御する前に同意を求めますが、アプリのビルドや起動、またはデバイス上で URL を開くことはセッションの権限モードに従います。Claude のアクセスを完全に取り除くには、[シミュレータアクセスをオフにします](#turn-off-simulator-access)。

### デバイスを初めて許可する

Claude がシミュレータを初めて使用するときは、デスクトップアプリがそれを許可するよう求めます。同意はそのデバイスの制御とスクリーンショットの撮影をカバーします。Claude のデバイスのスクリーンショットは Anthropic に送信され、通常の会話保持設定の下で保持されるため、Claude が使用するデバイスで実際のアカウントにサインインしないでください。

デバイスを許可した後、タップ、入力、スクリーンショットの撮影など、Claude のそのデバイス上のアクションはプロンプトなしに実行されますが、アプリの起動は[権限モード](#actions-that-follow-your-permission-mode)の要求に応じて承認します。

### Claude にアクセスを与えずにデバイスを使用する

Claude にアクセスを与えずにデバイスを自分で使用するには、シミュレータペインで **Attach simulator** をクリックします。開いた権限画面での次の手順は、表示されるボタンによって異なります。

* **Always allow** ボタンが表示される場合は、その横にある **Cancel** をクリックします。
* **Continue** ボタンが表示される場合は、それをクリックし、続いて表示されるダイアログで **Cancel** をクリックします。

デバイスが接続されてユーザー自身のタップで動作し、Claude のアクセスはオフのままです。その後、Claude にアクセスを与えるには、ペインの **Let Claude use it** をクリックします。

### 権限モードに従うアクション

次の 3 つのアクションは、デバイスを許可した後でも、セッションの [権限モード](https://code.claude.com/docs/ja/permissions.md#permission-modes)に従います。

* デバイス上で URL を開く。例えば、ディープリンクをテストするか、デバイスの Safari でページを読み込むため。URL はデータをデバイスから持ち出す可能性があります。
* アプリをビルドする。`xcodebuild` は Mac 上でプロジェクトのビルドスクリプトを実行するため。既に進行中のビルドをチェックしてもプロンプトは表示されません。
* アプリをインストールして起動する。Claude はユーザーがビルド中のアプリだけでなく、Claude 自身が指定した任意のアプリを実行できるため。

### シミュレータアクセスをオフにする

デスクトップアプリの設定でシミュレータアクセスをオフにできます。組織がすべてのユーザーに対してオフにする方法は 2 つあります。

* `disableMobileSimulatorTools` [管理設定](https://code.claude.com/docs/ja/desktop.md#managed-settings)は Claude のシミュレータツールをブロックします。シミュレータペインは独自のタップで使用可能なままで、設定はアプリ内からオーバーライドできません。
* `requireCoworkFullVmSandbox` ポリシーキー。これは Claude のツールを Mac 上ではなく分離された仮想マシン内で実行し、シミュレータペインと Claude のシミュレータツールを完全に無効にするため、設定されている間はペインがデバイスを接続できません。

Claude はどちらが適用されるかを通知します。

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
