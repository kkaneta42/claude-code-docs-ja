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

# 企業ランチャーの背後で Claude Code を実行する

> CLAUDE_CODE_PROCESS_WRAPPER または processWrapper 設定を使用して、Claude Code がそのバイナリから起動するプロセス（バックグラウンドサービスとすべてのエージェントビューセッションを含む）を必須ランチャーを通じてルーティングします。

一部の組織では、ワークステーション上のすべてのプロセスが必須ランチャーを通じて起動することを要求しています。ランチャーは、企業のセキュリティ体制が依存するサンドボックス、ネットワーク制御、または認証情報の注入を適用し、それなしで起動するバイナリはポリシー違反です。

`CLAUDE_CODE_PROCESS_WRAPPER` は、Claude Code がそのバイナリから起動するすべてのプロセスをランチャーを通じて起動します。[バックグラウンドサービス](https://code.claude.com/docs/ja/agent-view.md#the-supervisor-process)、[エージェントビュー](https://code.claude.com/docs/ja/agent-view.md)でそれがホストするすべてのセッション、および更新後の Claude Code の再起動が含まれます。ランチャーの絶対パスに設定すると、Claude Code はランチャーを実行し、Claude Code コマンドをその引数として渡します。

`PATH` 上の `claude` コマンドをラップするランチャーは、バックグラウンドサービスやそれがホストするセッションに到達できません。これらのプロセスは `claude` を検索せずにバイナリの直接パスから起動するためです。

> [!NOTE]
>
> `CLAUDE_CODE_PROCESS_WRAPPER` には Claude Code v2.1.208 以降が必要です。以前のバージョンは変数を無視し、すべてのプロセスをラップなしで起動します。同等の [`processWrapper` 設定](https://code.claude.com/docs/ja/settings-reference#processwrapper)には v2.1.210 以降が必要です。以前のバージョンはそれを未知のキーとして無視し、ランチャーを適用せず、エラーを報告しません。
>
> どちらの形式を展開した後でも、[検証ステップ](#set-up-the-launcher)を使用して、実行中のバージョンがそれを適用していることを確認してください。

## ランチャーがカバーするもの

`CLAUDE_CODE_PROCESS_WRAPPER` が設定されている場合、Claude Code は以下の各プロセスをランチャーを通じて起動します。

* `claude agents` とバックグラウンドセッションがオンデマンドで起動するバックグラウンドサービス。
* すべてのエージェントビュー行内の Claude Code セッションとターミナルホスト（サービスが準備しておく温かいスタンバイセッションを含む）。
* 更新またはクラッシュ後にサービスが再生成するセッション。
* 更新のインストールを完了するために Claude Code が自身を再起動するプロセス（エージェントビューの更新用再起動アクションを含む）。
* [Remote Control](https://code.claude.com/docs/ja/remote-control.md) が起動するセッションプロセス。Claude Code v2.1.210 以降が必要です。
* [エージェントチーム](https://code.claude.com/docs/ja/agent-teams.md)が tmux または iTerm2 で起動するスプリットペインのチームメイトセッション。チームメイトペインはバックグラウンドプロセスではなくインタラクティブですが、Claude Code が独自のバイナリから起動するため、ランチャーがカバーします。Claude Code v2.1.210 以降が必要です。

Windows では、変数は無視されます。ランチャーコントラクトは `exec` に依存しており、Windows はこれをサポートしていません。変数が設定されている Windows マシンはすべてのプロセスをラップなしで実行し、正常に動作します。唯一の信号は[デバッグログ](https://code.claude.com/docs/ja/troubleshooting.md)の警告です。ランチャーポリシーが Windows をカバーしている場合、変数はそこでそれを満たしません。ロールアウトを計画する際に Windows マシンをラップなしとしてカウントしてください。

### ランチャーの外で起動するプロセス

以下のプロセスはランチャーを通じて起動しません。

* ターミナルで自分で起動するセッション。これは呼び出したとおりの方法で実行されます。これらのセッションをカバーするには、`PATH` 上で先に現れるディレクトリに、実際のバイナリを指定してランチャーを実行する `claude` という名前のスクリプトを配置します。管理されたシンボリックリンクを置き換えないでください。バックグラウンドサービスとそのセッションは `PATH` ルックアップなしで起動するため、そこでは 2 つのランチャーはスタックしません。
* `claude-cli://` ディープリンクから開かれたセッション。これはランチャーなしで新しいターミナルで起動します。新しいユーザーに対してディープリンクがセッションを開かないようにするには、そのユーザーが初めて Claude Code を実行する前に [`disableDeepLinkRegistration`](https://code.claude.com/docs/ja/settings-reference#disabledeeplinkregistration) を `"disable"` に設定してください。すでに[登録済みのハンドラー](https://code.claude.com/docs/ja/deep-links.md#registration-and-supported-platforms)があるユーザーの場合、この設定はハンドラーを削除しないため、ディープリンクは引き続きセッションを開きます。
* `--worktree` と `--tmux` を組み合わせた再起動：ターミナルマルチプレクサーがそのペインを起動し、Claude Code のバイナリではありません。
* [Claude in Chrome](https://code.claude.com/docs/ja/chrome.md) が登録するネイティブメッセージングホスト：ブラウザーが起動し、Claude Code のバイナリではありません。

VS Code 拡張機能のチャットパネルもランチャーの外で起動します。これを含めるには、VS Code のユーザー設定またはリモート設定で [`claudeProcessWrapper`](https://code.claude.com/docs/ja/vs-code-settings#startup-settings) をランチャーのパス、またはランチャーの引数を追加するスクリプトに設定します。この設定は、開始時の権限モードなど、[その他の動作も変更します](https://code.claude.com/docs/ja/vs-code-settings.md#run-your-own-claude-code-binary)。

### プロセスモニターのヘルパープロセス名

ランチャーが設定されている場合、`ps` と Activity Monitor は Claude Code の `claude bg-pty-host` と `claude bg-spare` ラベルをバックグラウンドヘルパープロセスに対して表示しなくなります。これはランチャーの `exec` が引数リストを再構築するためです。ラベルを失うことは隠蔽ではなく副作用です。プロセスはそれ以外は変更されず、Claude Code は表示名ではなくバイナリパスで独自のプロセスを識別します。

## ランチャーをセットアップする

**1. ランチャースクリプトを作成する**

`/opt/corp/launcher` などの絶対パスに実行可能スクリプトを作成します。Claude Code はそれを完全な Claude Code コマンドをその引数として実行し、スクリプトは `exec "$@"` を呼び出して終了し、自身を Claude Code に置き換える必要があります。

```bash theme={null}
#!/bin/sh
# Your organization's setup: enter the sandbox, apply
# network controls, or inject credentials.
exec "$@"
```

`chmod +x` で実行可能にします。セットアップ部分は、Claude Code を実行する前にランチャーが実行する必要があることです。[下記のランチャーコントラクト](#the-launcher-contract)はスクリプトが従う必要があるルールをリストしています。

> [!NOTE]
>
> 以前に `~/.local/bin/claude` シンボリックリンクをランチャーで置き換えた場合は、同じ変更で元のシンボリックリンクを復元してください。置き換えられたシンボリックリンクにより、最初のラップされたセッションがバックグラウンドサービスを両方のランチャーを通じて同時に起動し、インストールを外部管理状態に置きます。`/doctor` がそれを報告し、自動更新はファイルをそのままにし、古いバージョンのクリーンアップはインストーラーが再びそのパスを管理するまで無効のままです。

**2. 設定で CLAUDE\_CODE\_PROCESS\_WRAPPER を設定する**

デタッチされたバックグラウンドサービスがそれを継承するように、設定ファイルの `env` ブロックで変数を設定します。シェル `export` では不十分です。バックグラウンドサービスはオンデマンドで起動し、シェルより長く存続し、シェルプロファイルを再読み込みしません。

1 台のマシンの場合は、`~/.claude/settings.json` に追加します。組織内のすべてのマシンにデプロイするには、同じブロックを[管理設定](https://code.claude.com/docs/ja/managed-settings.md)に配置します。

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_PROCESS_WRAPPER": "/opt/corp/launcher"
  }
}
```

複数のソースが変数を設定する場合、管理設定値は `~/.claude/settings.json` とシェルでエクスポートされた値の両方をオーバーライドするため、ユーザーは自己生成を別のランチャーにポイントできません。

[`processWrapper` 設定](https://code.claude.com/docs/ja/settings-reference#processwrapper)は、同じ値を名前付きのトップレベル設定キーとして保持します。組織が設定を `env` ブロックではなく個別のキーとしてプッシュする場合に設定します。`processWrapper` 設定には Claude Code v2.1.210 以降が必要です。次の設定ファイルはキーを通じて同じランチャーを設定します。

```json theme={null}
{
  "processWrapper": "/opt/corp/launcher"
}
```

両方が設定されている場合、`CLAUDE_CODE_PROCESS_WRAPPER` が優先されます。

`processWrapper` は名前付き設定であるため、[リモート管理設定](https://code.claude.com/docs/ja/managed-settings.md#delivery-mechanisms)を通じてそれを配信する組織は、[セキュリティ承認ダイアログ](https://code.claude.com/docs/ja/server-managed-settings.md#security-approval-dialogs)に管理者が提供した実行可能ファイルを実行する他の設定と一緒にリストされているのを見ます。

プロジェクトおよびローカル設定はランチャーを設定できません。リポジトリにコミットされたファイルが、マシン上のすべての Claude Code プロセスの前にバイナリを配置できてはならないため、Claude Code は `.claude/settings.json` または `.claude/settings.local.json` の `CLAUDE_CODE_PROCESS_WRAPPER` を無視して[デバッグログ](https://code.claude.com/docs/ja/troubleshooting.md)に警告を記録し、これらのファイルから `processWrapper` キーを読み込むことはありません。

**3. バックグラウンドサービスとセッションを再起動する**

実行中のバックグラウンドサービスと開いている `claude` セッションは起動時に変数を 1 回読み込むため、再起動されるまでラップなしでプロセスを起動し続けます。`claude daemon stop --any` を実行してオンデマンドサービスを停止します。`claude agents` などそれを必要とする次のコマンドがラップされたものを起動します。その後、開いている `claude` セッションを再起動します。

手動で再起動できないマシンでは、設定プッシュ後に起動された最初のセッションが残されたラップなしのオンデマンドサービスを自動的に廃止します。新しいセッションが起動しないマシンは、セッションが起動するまでラップなしのバックグラウンドサービスを保持します。

**4. 検証する**

セッションで `/status` を実行します。Self-exec エントリは解決された起動コマンドを表示し、実行中のバックグラウンドサービスがそれと一致しない場合に警告します。`claude daemon status` は同じ情報をシェルから出力します。変数を設定解除して `/status` にエントリが表示されなくなった後でも出力されます。

## ランチャーコントラクト

ランチャーが実行できない場合、Claude Code はプロセスをラップなしで起動する代わりに起動を拒否します。Windows では、[変数は無視され](#what-the-launcher-covers)、プロセスはラップなしで起動します。Claude Code はスクリプトに次のルールへの準拠を求めます。

* **`exec "$@"` で終了する。** フォークして終了するランチャーは、バックグラウンドサービスが追跡できない孤立した Claude Code プロセスをバックグラウンドに残します。エージェントビューはそのようなセッションを失敗とマークし、ランチャーを名前で示すメッセージを表示し、サービスはランチャーが残したものを回収します。
* **Claude Code の引数を並べ替え、吸収、または追加しない。** 先頭に来るランチャーの[独自の引数](#pass-arguments-to-the-launcher)を取り除き、残りは受け取ったとおりに `exec` に渡します。
* **継承されたすべての環境変数を `exec` に渡す。** 注入された認証情報などの変数を追加することは問題ありませんが、継承されたものをドロップすることはできません。
  * セッションごとの認証トークン、モデルとプロバイダーの選択、および `CLAUDE_CODE_PROCESS_WRAPPER` 自体はすべて継承された環境で移動するため、許可リストから再構築するランチャーは起動するセッションを破壊し、`/status` はランチャーの不一致を報告します。
  * ランチャーが環境をリセットするネームスペースまたはサンドボックスに入る必要がある場合は、その内部で継承された環境を逐語的に再エクスポートします。
* **ランチャーが実行されるたびに約 3 秒以内に `exec` に到達する。** バックグラウンドセッションは、最初の出力の前にランチャーを 3 回連続で実行することがあります。シングルサインオン交換などの遅い作業は遅延実行するかキャッシュから実行し、ネットワークを待機するステップにはそれぞれ個別のタイムアウトを設定します。
* **自身の内部から呼び出されることに耐える。** Claude Code はすべてのネストされた自己生成にランチャーを適用するため、排他的リソースを取得するランチャーはそれが既に保持していることを検出する必要があります。
* **Claude Code が起動する前にターミナルや標準出力に書き込まない。** `exec` の前に出力されたものはすべて、セッションが初期化前に終了した場合のクラッシュ原因として報告されます。また、標準出力へのテキストは、`claude -p` の結果を解析するスクリプトなど、Claude Code の出力を読み取るプログラムにも届いてしまいます。
* **引数の表記方法に依存しない。** フラグの値は、独立した引数（`--flag value`）として渡される場合もあれば、フラグに結合された形（`--flag=value`）で渡される場合もあります。フラグがどちらの形式を使用するかは、バージョン間で変わる可能性があります。
* **ランチャーが起動したディレクトリから `exec` を実行する。** Claude Code は起動したディレクトリで作業するため、ディレクトリを変更するランチャーは誤ったプロジェクトでセッションを開始する可能性があります。ランチャーが作業ディレクトリをリセットするネームスペースまたはサンドボックスに入る必要がある場合は、`exec` の前に、その内部で起動時のディレクトリに戻ります。
* **標準入力を読み取らない。** パスワードを尋ねるコマンドなど、`exec` の前に標準入力を読み取るコマンドは、来ない入力を待ち続けてセッションを停止させる可能性があります。また、Claude Code 向けの入力を奪ってしまい、セッションがその入力なしで実行され、エラーが報告されないこともあります。そのようなコマンドの入力は `/dev/null` からリダイレクトしてください。
* **他のプログラムは絶対パスで呼び出す。** ランチャーは、シェルプロファイルが追加するディレクトリを含まない `PATH` で起動する場合があります。

### ランチャー値の形式

`CLAUDE_CODE_PROCESS_WRAPPER` と `processWrapper` 設定は同じ形式を使用します。ほとんどのランチャーでは、値はスクリプトの絶対パスです（`/opt/corp/launcher` など）。

ランチャーに独自の引数を渡すには、パスの後に記述します。Claude Code は値をシェルコマンドではなく引数リストとして解析します。

* 空白はトークンを区切り、二重引用符はスペースを含むトークンをグループ化します。一重引用符は通常の文字として扱われるため、`'a b'` は 2 つのトークンになります。
* `[` で始まる値は JSON 文字列配列として読み込まれます（`["/opt/corp/launcher", "--profile", "cc"]` など）。
* シェル構文は機能しません。変数展開またはグロビングはなく、`;`、`|`、`&`、`$(` などの引用符なしの演算子は再解釈ではなく設定エラーとして拒否されます。

値を使用できない場合、Claude Code は影響を受けるプロセスの起動を拒否し、[理由を報告](https://code.claude.com/docs/ja/errors.md#claude_code_process_wrapper-launcher-errors)します。

設定ファイルでは、配列形式を JSON 文字列の中に記述し、引用符をエスケープします: `"[\"/opt/corp/launcher\", \"--profile\", \"cc\"]"`。

### ランチャーに引数を渡す

ランチャー独自の引数は[値](#format-of-the-launcher-value)のパスの後に記述し、スクリプト内で `exec` の呼び出し前に取り除きます。これらの引数は、Claude Code のコマンドより前に、最初にスクリプトに渡されます。次のスクリプトは値 `/opt/corp/launcher --profile cc` 用に書かれたもので、プロファイル名を保存してから、`shift` で両方の引数を取り除きます。

```bash theme={null}
#!/bin/sh
if [ "$1" = "--profile" ]; then
  profile="$2"
  shift 2
fi
# Your organization's setup for "$profile".
exec "$@"
```

Claude Code が値から解決した起動コマンドを確認するには、[検証ステップ](#set-up-the-launcher)を使用します。

## `CLAUDE_CODE_SHELL_PREFIX` との関係

`CLAUDE_CODE_PROCESS_WRAPPER` は Claude Code 独自のプロセスをラップし、コマンドを分離された argv トークンとしてランチャーに渡し、ランチャーがそれを `exec` します。[`CLAUDE_CODE_SHELL_PREFIX`](https://code.claude.com/docs/ja/env-vars) は Claude があなたに代わって実行するシェルコマンド（Bash ツール呼び出し、hooks、stdio MCP サーバーを起動するコマンドなど）をラップし、各コマンドを `$1` の単一のシェル引用文字列として渡して、ラッパーが再評価します。一方用に書かれたランチャーはもう一方として機能しません。

## 関連リソース

* [エージェントビュー](https://code.claude.com/docs/ja/agent-view.md)：ランチャーがカバーするバックグラウンドセッションとスーパーバイザープロセス
* [環境変数](https://code.claude.com/docs/ja/env-vars.md)：`CLAUDE_CODE_PROCESS_WRAPPER` リファレンスエントリ
* [管理設定](https://code.claude.com/docs/ja/permissions.md#managed-settings)：`env` ブロックをフリート全体に配信
* [ランチャーエラーリファレンス](https://code.claude.com/docs/ja/errors.md#claude_code_process_wrapper-launcher-errors)：拒否メッセージと復旧方法
