> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# モバイルの Claude Code

> Claude アプリ for iOS と Android を使用して、携帯電話から Claude Code タスクを開始、監視、操作します。

Claude アプリ for [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) と [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude) は、コードが実行される場所ではなく、Claude Code セッションのクライアントです。携帯電話からクラウド上の [クラウドセッション](#start-and-monitor-cloud-sessions) と [プロジェクト](https://code.claude.com/docs/ja/claude-projects.md)、[Remote Control](#continue-a-local-session-with-remote-control) を通じて自分のマシンで実行されているセッション、または [Dispatch](https://code.claude.com/docs/ja/desktop.md#sessions-from-dispatch) を通じて Desktop アプリにアクセスできます。

> [!NOTE]
>
> Claude Code には別のモバイルアプリはありません。クラウドセッションと Remote Control は両方とも Claude アプリの **Code** タブに存在し、Dispatch はアプリでメッセージを送って依頼するタスクです。

## アプリを入手する

**1. Claude アプリをダウンロードする**

[iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684) または [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude) 向けの Claude アプリをインストールします。iPad では、同じ iOS アプリをインストールします。

> [!TIP]
>
> Claude Code のセッションで `/mobile` を実行すると、[claude.ai/mobile](https://claude.ai/mobile) の QR コードが表示されます。この QR コードを読み取ると、スマートフォンに対応したアプリストアが開きます。`/ios` と `/android` も同じ動作をします。

**2. サインイン**

Claude Code に使用するのと同じ claude.ai アカウントでサインインします。組織に所属している場合は、同じ組織でサインインします。クラウドセッションと Remote Control には claude.ai アカウントが必要なため、Anthropic Console API キーや Amazon Bedrock などのサードパーティプロバイダーからはアクセスできません。

**3. Code タブを開く**

アプリのナビゲーションで **Code** をタップするとセッションにアクセスできます。また、スマートフォンで [claude.ai/code/new](https://claude.ai/code/new) を開くと、アプリで新しい Code セッションを開始できます。Code タブが表示されない場合は、ご利用のプランまたは組織にこれらの機能が含まれていない可能性があります。[サブスクリプションプラン別の利用可否](https://code.claude.com/docs/ja/feature-availability.md#availability-by-subscription-plan)を参照してください。

## スマートフォンから作業する

アプリからクラウドセッションを開始したり、プロジェクトを開いたり、コンピューターで実行されている Claude Code セッションを操作したり、Dispatch にタスクをメッセージで送ったりできます。アプリはすべてで同じですが、作業が行われる場所が異なります。

| 機能 | 接続先 | 使用するタイミング |
| :- | :- | :- |
| [クラウドセッション](https://code.claude.com/docs/ja/claude-code-on-the-web.md) | クラウドインフラストラクチャ（デフォルトでは Anthropic が管理）上のセッション | リポジトリが GitHub 上にあり、スマートフォンを置いた後もタスクが実行され続ける必要がある場合。セットアップについては [クラウドクイックスタート](https://code.claude.com/docs/ja/web-quickstart.md)を参照してください。 |
| [プロジェクト](https://code.claude.com/docs/ja/claude-projects.md) | Claude が並行する作業スレッドを調整し、結果を報告する会話 | 1 つのタスクではなく関連する一連の作業があり、どのスレッドが完了したか、またはユーザーの対応が必要かを確認したい場合。 |
| [Remote Control](https://code.claude.com/docs/ja/remote-control.md) | コンピューター上で実行されている Claude Code セッション | 作業にローカルのファイルシステム、ツール、または MCP サーバーが必要な場合。 |
| [Dispatch](https://code.claude.com/docs/ja/desktop.md#sessions-from-dispatch) | コンピューターの Desktop アプリ | タスクをメッセージで送信し、Dispatch に実行方法を決定させたい場合。廃止予定であり、新規ユーザーは利用できません。 |

コンピューターの電源がオフになる場合は、クラウドセッションまたはプロジェクトを使用してください。これらはクラウドで実行され、ラップトップを閉じても処理が続きます。Remote Control と Dispatch は自分のマシンを操作するため、マシンの電源を入れたままにし、Claude Code または Desktop アプリを実行しておく必要があります。Remote Control セッション中にマシンがスリープした場合、マシンがオンラインに復帰すると Claude Code が再接続します。

その他のオプションについては、[ターミナルから離れているときに作業する](https://code.claude.com/docs/ja/platforms.md#work-when-you-are-away-from-your-terminal)を参照してください。

クラウドセッションと Remote Control は **Code** タブから実行します。アプリ内でタスクとしてメッセージを送る先の Dispatch については、[Dispatch からのセッション](https://code.claude.com/docs/ja/desktop.md#sessions-from-dispatch)を参照してください。

### クラウドセッションを開始および監視する

クラウドセッションはクラウドインフラストラクチャ（デフォルトでは Anthropic が管理）でタスクを実行するため、スマートフォンを置いた後もセッションが続行されます。[GitHub を接続](https://code.claude.com/docs/ja/web-quickstart.md#connect-github)した状態で、Code タブからリポジトリとブランチを選択し、タスクを説明して送信します。ラップトップで開始したクラウドセッションはスマートフォンから確認できる状態になり、スマートフォンから開始したクラウドセッションはデスクに戻ったときに待機しています。

アプリでセッションを開くと、進行状況の確認、Claude の質問への回答、新しい方向への誘導ができます。また、Claude に[プルリクエストを監視](https://code.claude.com/docs/ja/claude-code-on-the-web.md#auto-fix-pull-requests)させ、CI の失敗やレビューコメントが届いた時点で修正させることもできます。GitHub を接続して環境をセットアップするには[クラウドクイックスタート](https://code.claude.com/docs/ja/web-quickstart.md)に従ってください。クラウドセッションでできることの全体については、[クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md)を参照してください。

### Remote Control でローカルセッションを続行する

Remote Control は、Claude アプリをマシン上で実行されている Claude Code セッションに接続します。これにより、コードの実行とファイルシステムへのアクセスはローカルに保たれたまま、スマートフォンからセッションを操作できます。コンピューターで `claude remote-control` を使用してセッションを開始するか、すでに開いているセッションで `/remote-control` を実行します。その後、ターミナルに表示できる QR コードをスキャンするか、Claude アプリを開いて **Code** をタップし、一覧からセッションを選択します。各オプションについては、[別のデバイスから接続する](https://code.claude.com/docs/ja/remote-control.md#connect-from-another-device)を参照してください。

Claude アプリで添付ファイルを追加すると、それはローカルセッションにも届きます。

* **写真**：添付された写真は、メッセージの一部として Claude が直接認識します。Claude Code は各写真を `~/.claude/uploads/` 配下にも保存し、保存したファイルパスを Claude に伝えるため、Claude は作成するファイルに画像をコピーできます。
* **その他のファイル**：Claude Code はそれらをマシンにダウンロードし、`@` ファイル参照として Claude に渡します。

要件、起動モード、トラブルシューティングについては、[Remote Control の概要](https://code.claude.com/docs/ja/remote-control.md)を参照してください。

### プッシュ通知を取得する

Remote Control がアクティブな場合、長時間実行されるタスクが完了したときや決定が必要なときに、Claude はスマートフォンにプッシュ通知を送信できます。`notify me when the tests finish` のように、プロンプトで通知を求めることもできます。2 つの `/config` トグルと配信トラブルシューティングについては、[モバイルプッシュ通知](https://code.claude.com/docs/ja/remote-control.md#mobile-push-notifications)を参照してください。

Dispatch は、自身が起動した Code セッションが完了したとき、または承認が必要になったときに独自の通知を送信します。詳細は [Dispatch からのセッション](https://code.claude.com/docs/ja/desktop.md#sessions-from-dispatch)で説明しています。

### リンクからセッションを開始する

プロンプト、リポジトリ、ブランチ、権限モード、またはモデルが入力された状態で Claude モバイルアプリの新規セッションページに誰かを誘導するには、`https://claude.ai/code/new` にパラメーターを追加します。

次のリンクは、`acme/web-gateway` が選択され、plan モードがオンになり、ボックスにプロンプトが入力された状態でページを開きます。そのまま確認して送信できます。

```text theme={null}
https://claude.ai/code/new?repo=acme/web-gateway&mode=plan&q=Find%20why%20the%20deploy%20failed
```

各値は URL エンコードし、スペースは `+` ではなく `%20` として記述します。

| パラメーター | 値 |
| :- | :- |
| `q` | プロンプトボックスに入れるテキスト。エイリアス `prompt` も使用できます |
| `repo` | 選択する GitHub リポジトリ。`owner/name` の形式で記述します |
| `branch` | 選択する、そのリポジトリのブランチ。`repo` が必要です |
| `mode` | `plan` で [plan モード](https://code.claude.com/docs/ja/permission-modes.md#analyze-before-you-edit-with-plan-mode)を選択します。`code` では、クラウドセッションの場合は Accept edits モード、[Remote Control](#continue-a-local-session-with-remote-control) セッションの場合は Manual モードを選択します |
| `model` | `claude-sonnet-5-5` などのモデル ID。セッションはそのモデルで実行され、リンクを開いたユーザーのデフォルトモデルは変更されません。iOS 版 Claude アプリのバージョン 1.261109 以降、または Android 版のバージョン 1.261118 以降が必要です |

次のいずれかに該当する場合、アプリは `model` を無視し、その人のデフォルトモデルを維持します。

* その人がモデルピッカーでリンク先のモデルを選択できない
* その人の組織がモデルを設定している
* リンク先のモデルが [auto モード](https://code.claude.com/docs/ja/permission-modes.md#eliminate-prompts-with-auto-mode)をサポートしているが、その人のデフォルトモデルはサポートしていない。アプリはリンクによって誰かに auto モードへのアクセスを与えることを許可しないためです

一部の Android アカウントでは、アプリは `mode=code` と、auto モードをサポートしていないリンク先のモデルも無視します。

アプリがインストールされていない場合、リンクは代わりにブラウザで開きます。ブラウザは [claude.ai/code のプレフィルパラメーター](https://code.claude.com/docs/ja/web-quickstart.md#pre-fill-sessions)を読み取り、`branch`、`mode`、`model` を無視します。

## 制限事項

モバイルクライアントはセッションに必要な機能のほとんどをカバーしていますが、いくつかの制限があります。

* **ローカル専用コマンド**: `/plugin` や `/resume` など、ターミナルインターフェースでのみ実行されるコマンドはアプリからは動作しません。モバイルから動作するコマンドとその動作の違いについては、[Remote Control の制限事項](https://code.claude.com/docs/ja/remote-control.md#limitations)に一覧があります。
* **権限モード**: クラウドセッションでは Accept edits、Plan、Auto を、Remote Control セッションでは Manual、Accept edits、Plan、Auto を選択できます。どちらの場合でも、アプリから Bypass permissions を選択することはできません。Auto が利用可能な条件については、[権限モードを切り替える](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)を参照してください。

## 関連リソース

* [プラットフォームと統合](https://code.claude.com/docs/ja/platforms.md): Claude Code が動作するすべてのサーフェスを比較する
* [クラウドで Claude Code を使用する](https://code.claude.com/docs/ja/claude-code-on-the-web.md): クラウドセッションの実行方法と、ターミナルとの間で作業を移動する方法
* [クラウド環境を設定する](https://code.claude.com/docs/ja/cloud-environments.md): クラウドセッションのネットワークアクセスレベル、環境変数、セットアップスクリプト
* [Remote Control](https://code.claude.com/docs/ja/remote-control.md): 任意のデバイスからローカルセッションを続行する
* [Dispatch からのセッション](https://code.claude.com/docs/ja/desktop.md#sessions-from-dispatch): Dispatch のタスクが Desktop アプリで Code セッションになる仕組み
* [チャネル](https://code.claude.com/docs/ja/channels.md): 作業を自分のマシンで実行したまま、Telegram、Discord、または iMessage を介してスマートフォンから Claude に質問する
