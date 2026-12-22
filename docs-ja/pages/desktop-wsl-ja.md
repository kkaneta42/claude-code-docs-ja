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

# WSL での Claude Code Desktop

> WSL 2 ディストリビューション内で Code セッションを実行する

Windows では、Code タブは Windows 自体ではなく WSL 2 ディストリビューション内でセッションを実行できます。セッションの Claude Code プロセス、そのツール、および git はすべてディストリビューション内で実行され、その Linux ツールチェーンとネイティブ Linux パスを使用します。これはプロジェクトが対象とする環境と同じです。

リポジトリがディストリビューションのファイルシステム内に存在する場合は、WSL セッションを使用してください。Windows からこれらのファイルで作業すると、ネットワークファイルシステムを経由するため遅く、ファイル監視が機能しません。セッションをディストリビューション内で実行すると、両方の問題を回避できます。

## 要件

* [WSL 2](https://learn.microsoft.com/windows/wsl/install) がインストールされた Windows 10 または 11。WSL 1 はサポートされていません。
* インストール済みのディストリビューション（例：Ubuntu）が少なくとも 1 つ。
* ディストリビューション内にインストールされた `git`。

## WSL セッションを開始する

**1. ディストリビューションを選択する**

Code タブで新しいセッションを開始し、インストール済みの WSL 2 ディストリビューションを 1 つ選択します。

* **プロンプトボックスがウィンドウの中央にある場合**：ボックスの下にある 2 番目のコントロールである **Runs on** メニューを開き、**Other machines** サブメニューを開きます。**Runs on** メニューが表示されていない場合は、最初のコントロールであるフォルダメニューを開き、**Environments > Other machines** の下を確認します。
* **プロンプトボックスがそれ以外の場所にある場合**：ボックスの下（[以前のレイアウト](https://code.claude.com/docs/ja/desktop.md#check-which-layout-you-have)ではその上）にある[環境セレクター](https://code.claude.com/docs/ja/desktop.md#start-a-session)を開き、**WSL** の下を確認します

**2. フォルダを選択する**

セッションはディストリビューションのホームディレクトリで開始します。フォルダピッカーを使用してプロジェクトフォルダを選択してください。ブラウジングはディストリビューション内で行われ、`/home/you/project` のような Linux パスが使用されます。

**3. フォルダを信頼する**

フォルダ内の最初のセッションはワークスペース信頼ダイアログを表示します。信頼はディストリビューションとフォルダごとに付与されます。1 つのディストリビューション内のフォルダを信頼しても、別のディストリビューションまたは Windows 上の同じパスには適用されません。

ディストリビューション内の最初のセッションは、Claude がその内部をセットアップする間、少し時間がかかります。通常のフォルダピッカーから `\\wsl.localhost\...` フォルダを開くこともでき、そのディストリビューション内で再度開きます。

## WSL セッションで機能するもの

並列セッション、サイドチャット、ビジュアル diff レビュー、ブランチとプルリクエストのステータス、および worktrees はすべて機能し、ディストリビューション内の git とツールチェーンによってサポートされます。「エディタで開く」は [Remote - WSL](https://code.visualstudio.com/docs/remote/wsl) を通じてディストリビューションに接続された VS Code を開きます。

Desktop の機能が WSL セッションで利用できない、または制限されている場合は、次のいずれかに該当するかを確認してください。

* **ターミナルとコネクタ**: セッションで[統合ターミナル](https://code.claude.com/docs/ja/desktop.md#run-commands-in-the-terminal)、[コネクタ](https://code.claude.com/docs/ja/desktop.md#connect-external-tools)、またはその両方が利用できない場合があります。[ターミナルまたはコネクタが利用できない場合](#check-for-the-terminal-and-connectors)を参照してください。
* **[プラグイン](https://code.claude.com/docs/ja/desktop.md#install-plugins)**: WSL セッションでは利用できません
* **ファイル編集**: [ファイルペイン](https://code.claude.com/docs/ja/desktop.md#open-and-edit-files)が表示専用の場合は、Claude にファイルの編集を依頼してください
* **添付ファイル**: **+** メニューに **Add files or photos** の代わりに **Add image** が表示される場合、添付できるのは画像のみです。[プロンプトにファイルとコンテキストを追加する](https://code.claude.com/docs/ja/desktop.md#add-files-and-context-to-prompts)を参照してください。

### ターミナルまたはコネクタが利用できない場合

WSL セッションの統合ターミナルやコネクタを設定でオンにすることはできません。

* **Claude アカウント**: [Desktop を更新](https://code.claude.com/docs/ja/desktop.md#check-your-version)してください
* **[サードパーティプロバイダー](https://code.claude.com/docs/ja/third-party-integrations.md)**: Claude Desktop v7.37095.0 より前では、WSL セッションの **+** メニューにある **Connectors** 項目はグレーアウトされており、このバージョン以降では使用できます。[使用しているバージョン](https://code.claude.com/docs/ja/desktop.md#check-your-version)がそれより前の場合は、**Help > Check for Updates…** を選択してください。その項目が表示されない場合は、管理者に Desktop の更新を依頼してください。Microsoft Store からインストールした場合は、Store で更新してください。

## 管理対象デバイス

組織によって管理されているデバイスでは、WSL セッションが利用できない場合があります。セッション開始がデバイスが管理されているというメッセージで失敗する場合、それは管理者によって制御されます。管理者の方は、デプロイメントガイドの [設定がデバイスに到達する方法を決定する](https://code.claude.com/docs/ja/admin-setup.md#decide-how-settings-reach-devices) を参照してください。
