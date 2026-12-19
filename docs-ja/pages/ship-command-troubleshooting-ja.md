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

# /ship と /steward のトラブルシューティング

> `/ship` や `/steward` のメッセージや症状を調べます。コマンドが見つからない、何もコミットやプッシュされない、ウォッチが開始しない、ウォッチが停止した、といったケースを扱います。

[`/ship`](https://code.claude.com/docs/ja/ship-command) は、GitHub、GitLab、Bitbucket、または Azure DevOps でプルリクエストまたはマージリクエストを作成する Claude Code のコマンドです。Claude は変更をレビューし、その後もセッションからプルリクエストに対する作業を続けます。この継続的な作業をウォッチと呼びます。`/steward` は、すでに作成済みのプルリクエストに対してウォッチを開始します。

Claude Code が表示したメッセージを探すには、このページでその語句を検索してください。

次の表は、`/ship` と `/steward` で起こる問題と、それぞれを扱うセクションの一覧です。

| 起きたこと | 参照先 |
| :- | :- |
| `/ship` が `/` メニューにない、または Claude Code が認識しない | [セッションで /ship を使用できない](#%2Fship-isn’t-available-in-your-session) |
| コマンドを入力したところ、メッセージが表示されて開始しなかった | [/ship または /steward がメッセージを表示して開始しなかった](#%2Fship-or-%2Fsteward-printed-a-message-and-didn’t-start) |
| 実行されたが、何もコミットやプッシュされなかった | [/ship が何もコミットまたはプッシュしなかった](#%2Fship-committed-or-pushed-nothing) |
| 自社の GitLab または Bitbucket サーバーで、`/ship` が何も作成しなかった、または Claude がチェックやコメントを確認できない | [Claude Code がセルフホストサーバーの Web API を使用できない](#claude-code-can’t-use-a-self-hosted-server’s-web-api) |
| リポジトリが GitLab、Bitbucket、または Azure DevOps 上にある | [GitLab、Bitbucket、Azure DevOps での /ship](#%2Fship-on-gitlab-bitbucket-or-azure-devops) |
| プルリクエストは作成されたが、Claude がフォローアップしていない | [ウォッチが開始しなかった](#no-watch-started) |
| Claude がフォローアップしていたが、停止した | [ウォッチが停止した](#a-watch-stopped) |
| Claude のフォローアップ中にメッセージが表示された | [ウォッチ中のメッセージ](#messages-during-a-watch) |
| プルリクエストが期待どおりではない | [予期しないプルリクエストの結果](#pull-request-results-that-you-didn’t-expect) |
| カスタムの `/ship` または `/steward` コマンドが動作しなくなった | [カスタムの /ship または /steward コマンドが読み込まれなくなった](#a-custom-%2Fship-or-%2Fsteward-command-stopped-loading) |

## /ship または /steward が見つからない、または開始しない

コマンドが見つからない場合や、コマンドがメッセージを表示する場合は、ここから始めてください。

### セッションで /ship を使用できない

`/ship` が `/` メニューにない、入力すると `/code-review` が開始される、または `Unknown command: /ship` と表示される場合です。クラウドセッションを使用している場合は、代わりにローカルクローンで Claude Code CLI から `/ship` を実行してください。

自分のマシンでは、次の手順を実行してください。

1. シェルで `claude update` を実行してから、`claude` を終了して再度起動します。VS Code または Desktop アプリでは、代わりに拡張機能または[アプリ](https://code.claude.com/docs/ja/desktop.md#claude-code-version-in-the-code-tab)を更新してから、新しいセッションを開始します。
2. それでも `/ship` が表示されない場合は、もう一度終了して `claude` を起動します。新機能は[表示されるまでに 2 回目の起動が必要な場合がある](https://code.claude.com/docs/ja/env-vars.md#first-session-after-an-install-or-upgrade)ためです。
3. Desktop アプリ以外では、Claude Code のプロンプトで `/status` を実行します。その `Setting sources` 行に、読み込まれた設定が一覧表示されます。自分の各[設定ファイル](https://code.claude.com/docs/ja/settings.md#find-or-create-your-settings-files)から、[`disableBundledSkills`](https://code.claude.com/docs/ja/settings-reference#disablebundledskills) と、[`skillOverrides`](https://code.claude.com/docs/ja/skills#override-skill-visibility-from-settings) の下にある `ship-local` エントリをすべて削除します。管理設定を変更するには、管理者に依頼してください。
4. セッションが[フィーチャーフラグの取得をスキップしている](https://code.claude.com/docs/ja/env-vars.md#features-that-need-feature-flag-fetching)かどうかを確認します。サードパーティプロバイダーまたは Claude apps ゲートウェイのセッションでは、`/ship` には Claude Code v2.1.331 以降が必要です。その他のセッションでは、`DISABLE_TELEMETRY` など、取得をオフにする変数をすべて未設定にします。サードパーティプロバイダーを使用する Desktop アプリでは `/ship` と `/steward` がオフになっている場合があるため、CLI から実行してください。
5. シェル内、または設定ファイルの `env` の下で [`CLAUDE_CODE_DISABLE_SHIP`](https://code.claude.com/docs/ja/env-vars#variables) が設定されているかどうかを確認します。設定を解除してから、終了して `claude` を再度起動します。この変数には Claude Code v2.1.331 以降が必要です。

### skillOverrides エントリが /ship または /steward をオフにしている

`Skill "ship-local" is disabled via skillOverrides`、または `steward` について同じメッセージが表示される場合は、設定からそのコマンドの [`skillOverrides`](https://code.claude.com/docs/ja/skills#override-skill-visibility-from-settings) エントリを削除してください。管理設定内のエントリを変更するには、管理者に依頼してください。

### /ship または /steward がメッセージを表示して開始しなかった

次の表は、`/ship` または `/steward` が開始せずに表示するメッセージを冒頭の語句ごとに示し、その対処方法をまとめたものです。

| メッセージ | 対処方法 |
| :- | :- |
| `This session was started by another session` | 自分で開始したセッションで実行します |
| `Usage: /ship` または `Usage: /steward` | 入力した内容を[引数](https://code.claude.com/docs/ja/ship-command.md#arguments-for-%2Fship-and-%2Fsteward)と照らし合わせて確認します |
| `Nothing started. /ship starts only from a line that you type`、または `/steward` について同じメッセージ | Claude Code のプロンプトでコマンドを自分で入力します。`claude -p` やプログラムからは開始されません |
| `Nothing started. This line` | Claude Code のプロンプトでコマンドを自分で入力します |
| `Nothing started. Claude Code's built-in /ship is turned off while`、または `/steward` について同じメッセージ | `CLAUDE_CODE_DISABLE_SHIP` など、メッセージに示されている変数の設定を解除してから、Claude Code を再度起動します |
| `Nothing started. Claude Code's built-in /ship doesn't start in this kind of session`、または `/steward` について同じメッセージ | `claude -p` などの場所で入力しています。ターミナルで `claude` を実行し、そこでコマンドを入力します |
| `Nothing started. /ship is a command built into Claude Code`、または `/steward` について同じメッセージ | プラグインのコマンドなど、別のコマンドが同じ名前を持っています。組み込みコマンドを実行するには、同じ行をもう一度入力します。もう一方を実行するには、メッセージに従ってください。メッセージにはその名前、または見つける場所が示されています |
| `Bundled skills are disabled by your organization's policy` | Owner に [**Plugins and skills**](https://claude.ai/admin-settings/skills?tab=policy) をオンにするよう依頼します |
| `/ship didn't start:` または `/steward didn't start:` | メッセージの残りの部分に確認すべき内容が示されています。たとえば plan モードの場合は、[plan モードを終了](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)してから、コマンドを再度実行します |
| `/ship is turned off right now`、または `/steward` について同じメッセージ | メッセージに `/login` を実行するよう示されている場合は、Claude Code のプロンプトでそれを実行してから、コマンドを再度実行します。それ以外の場合、原因の 1 つとして、セッションの開始後に `CLAUDE_CODE_DISABLE_SHIP` が設定されたこと（たとえば設定ファイルの `env` の下で）が挙げられます。設定を解除し、終了して `claude` を再度起動してから、コマンドを実行します |
| `/ship can't start from a queued message` または `/steward can't start from a queued message` | Claude の処理が終わるまで待ってから、再度実行します |

### GitHub CLI の準備ができていない

`/ship` と `/steward` は、GitHub CLI である `gh` を通じて GitHub にアクセスします。

| メッセージ | 対処方法 |
| :- | :- |
| `GitHub CLI (gh) isn't installed` または `GitHub CLI (gh) isn't signed in` | インストールし、シェルで `gh auth login` を実行してから、コマンドを再度実行します |
| `Claude Code can't find GitHub CLI (gh)`（[ネイティブ Windows](https://code.claude.com/docs/ja/setup.md#install-on-native-windows) の場合） | まだインストールしていない場合は、GitHub CLI をインストールします。Claude Code と、それを実行しているターミナル、エディター、またはアプリを終了します。新しいターミナルで `gh auth login` を実行してから、Claude Code を起動してコマンドを再度実行します |
| `gh couldn't tell me about a pull request here` | 括弧内の語句が失敗した内容を示しています。`gh` 自体のエラーを確認するには、シェルで `gh pr view` を実行します。原因の 1 つとして、チェックアウトのリモートがいずれも、`gh` がサインインしている GitHub ホスト上にないことが挙げられます。GitHub Enterprise の場合は、シェルで `gh auth login --hostname HOST` を実行します |
| `I can't watch the branch with git alone` または `I can't watch this branch:` | チェックアウトのリモートのいずれも、`gh` がサインインしている GitHub ホスト上にありません。GitHub Enterprise の場合は、シェルで `gh auth login --hostname HOST` を実行してから、コマンドを再度実行します。その他のホストでは、メッセージまたはその上の行に、先にブランチをプッシュするなど、修正すべき内容が示されています。[プルリクエストを自分で開く](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)または[セルフホストサーバーの Web API](#claude-code-can’t-use-a-self-hosted-server’s-web-api) を参照してください |

## /ship が何もコミットまたはプッシュしなかった

場合によっては、`/ship` はコミットやプッシュをユーザーに任せ、その理由を示します。そのメッセージは `Nothing committed or pushed`、`Nothing pushed`、`I didn't push anything`、`There is no pull request to watch`、または `This branch has no open pull request` で始まることがあります。[GitLab、Bitbucket、Azure DevOps での /ship](#%2Fship-on-gitlab-bitbucket-or-azure-devops) も参照してください。

VS Code と Desktop アプリでは、メッセージに `didn't commit or push anything` と表示されることがあります。これらの環境での原因には、[サンドボックス化](https://code.claude.com/docs/ja/sandboxing.md)が有効になっていることや、[一部のフック](https://code.claude.com/docs/ja/ship-command.md#permission-rules-and-hooks-that-apply-to-%2Fship-and-%2Fsteward)も含まれます。これらの場合は、デフォルトブランチ以外のブランチでコミットし、プルリクエストを自分で開いてください。それ以外の場合は、該当するケースを見つけて、その行の手順を実行してください。いずれの場合も、同じ引数で `/ship` を再度実行してください。

### パブリックリポジトリと /ship がコミットしないファイル

`/ship` はコミットする前に、リポジトリと、変更された各ファイルの名前を確認します。

| ケース | 対処方法 |
| :- | :- |
| `For a public repository /ship doesn't commit anything for you` または `from this window /ship doesn't push to a public one` | デフォルトブランチ以外のブランチで、作業を自分でコミットしてください。VS Code または Desktop アプリを使用している場合は、ターミナルセッションに切り替えてください |
| `.env` や `password.txt` などの変更されたファイルについて、`By its name, this file may hold secrets` または `By their names, these files may hold secrets` | シークレットが含まれていない場合は、デフォルトブランチ以外のブランチで、自分で作業をコミットします。含まれている場合は、たとえばシェルで `git stash push -u -- <file>` を実行して退避させます |
| `.bashrc` や `.gitconfig` など、自分で作成していない空のファイルがメッセージに示されている | Linux と WSL2 では、サンドボックス化されたコマンドの実行中、[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)がチェックアウト内に空のファイルを保持します。サンドボックスはコマンドが終了するまでそれらを必要とするため、それまではスタッシュ、コミット、削除をしないでください。たとえば [`/tasks`](https://code.claude.com/docs/ja/commands#all-commands) からコマンドを停止するか、終了するまで待つと、サンドボックスがそれらを削除します。サンドボックス化されたすべてのコマンドが終了した後もファイルが残っている場合は、[残ったファイルを削除します](https://code.claude.com/docs/ja/errors.md#stale-sandbox-mask-files-left-by-a-killed-session) |
| `.gitignore` など、git、CI、またはコーディングエージェントを設定するファイルについて、`Your work changes files that can run code or set rules elsewhere` | デフォルトブランチ以外のブランチで、自分で作業をコミットします |

### /ship がコミットまたはプッシュできないブランチ

`/ship` には、コミットとプッシュが可能なブランチが必要です。

| ケース | 対処方法 |
| :- | :- |
| `there is nothing here to open one for`: コミットされていない変更がなく、ブランチ上のすべてのコミットがすでにデフォルトブランチにあるか、それらをマージしてもデフォルトブランチに何も変化が生じない | 変更を加えるか、作業が含まれるブランチをチェックアウトします |
| `you're on the default branch, which /ship never pushes` | たとえばシェルで `git switch -c <branch>` を実行して、コミットを新しいブランチに移動します |
| detached HEAD 状態にある、またはリベースの途中である | ブランチをチェックアウトするか、リベースを完了します |

### コミットまたはプッシュを禁止する拒否ルール

`Bash(git push *)` などの[拒否ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)により、コミット、プッシュ、またはプルリクエストの作成が禁止されることがあります。ルールを設定した人が同意する場合は、それらの手順を自分で実行してください。

ウォッチにも `git commit` と `git push` が必要です。ルールがそのいずれかを禁止している場合は、`/ship` を再度実行する前に[ルールを削除してもらってください](#a-tool-rule-or-hook-blocks-a-watch)。

### プルリクエストがすでに作成されている

次のようなメッセージは、`/ship` が新しい作業を作成済みのプルリクエストに含めなかったことを意味します。

| メッセージ | 意味 | 対処方法 |
| :- | :- | :- |
| `/ship didn't commit your uncommitted work` | 原因には、パブリックリポジトリ、自動マージが有効になっていること、マージまたはチェリーピックの途中であることなどがあります。[ウォッチを開始できない](#no-watch-started)場合、レビューはコミットされていない作業を対象にします。それ以外の場合、レビューはその作業を対象にせず、プッシュされていないコミットは [Claude の次回のプッシュで一緒にプッシュされることがあります](https://code.claude.com/docs/ja/ship-command.md#keep-working-while-a-watch-runs) | メッセージに `git push` の行が示されている場合は、自分で作業をコミットしてから、その行を実行します。示されていない場合は、メッセージで指示されたときに `/ship` を再度実行します |
| ターミナルで、プッシュされていないコミットに関する文とともに表示される `Nothing pushed` または `Nothing committed or pushed` | `/ship` はそれらのコミットをプッシュしませんでした。たとえば、その中のファイルに `password.txt` のような名前が付いている場合です。ウォッチは開始されず、このセッションでそのプルリクエストに対して実行中のウォッチは終了します | コミットをアップロードすべき場合は、メッセージ内の `git push` の行を実行してください。そうでない場合は、プッシュされていないすべてのコミットからそのファイルを取り除いてください。その後、`/ship` を再度実行してください |

### GitHub Enterprise とフォーク

次の表は、`/ship` がプルリクエストを開かない場合の対処方法を示しています:

| メッセージ | 対処方法 |
| :- | :- |
| `doesn't show a sign-in there` | GitHub Enterprise の場合は、シェルで `gh auth login --hostname HOST` を実行してください |
| `can't tell that the remote` | ブランチをプッシュし、プルリクエストを自分で開いてください |

フォークからの場合は、ブランチをプッシュしてプルリクエストを自分で開いてから、`/ship` を実行してください。ウォッチを開始するには、チェックアウトに、プルリクエストの送信先リポジトリのリモートも設定されていることを確認してください。

## GitLab、Bitbucket、Azure DevOps での /ship

[GitLab、Bitbucket、Azure DevOps](https://code.claude.com/docs/ja/ship-command.md#set-up-%2Fship-and-%2Fsteward) で、サインインに関するメッセージが表示された場合は、そこに記載されている手順に従ってください。メッセージは `Sign in to GitLab so` または `git gave Claude Code no sign-in for` で始まる場合があります。

メッセージに `gh` または GitHub が含まれている場合は、シェルで `git remote -v` を実行します。出力に github.com 上のリモートが含まれている場合、`/ship` と `/steward` はそのチェックアウトを GitHub のものとして扱います。そのリモートが不要であれば、`git remote remove upstream` のように削除してください。

### Claude Code がセルフホストサーバーの Web API を使用できない

次のような兆候は、Claude Code が GitLab または Bitbucket サーバーの Web API をまだ使用できないことを示している可能性があります。

| メッセージ | 対処方法 |
| :- | :- |
| `gh can't read a pull request from this checkout` または `Claude can't see checks or comments on` | ターミナルから[サーバーを設定](https://code.claude.com/docs/ja/ship-command.md#connect-a-self-hosted-server)します |
| `because it doesn't trust the server's certificate` | たとえば、社内独自の認証局（CA）がサーバーの証明書に署名している場合です。[`NODE_EXTRA_CA_CERTS`](https://code.claude.com/docs/ja/network-config#custom-ca-certificates) にその CA ファイルを設定してから、Claude Code を再起動します |

### /ship didn't commit or push by itself

メッセージが `/ship didn't commit or push by itself` または `Nothing pushed:` で始まる場合、その後に続く文言が原因を示しています。VS Code とデスクトップアプリでは、メッセージは `/ship didn't commit or push anything` で始まります。次に `/ship` または `/steward` を入力する際は、`/ship origin/develop` のように、指定したベースブランチがあればそれも含めてください。

| メッセージ | 意味 | 対処方法 |
| :- | :- | :- |
| `A permission rule or a hook in this session applies` | [権限ルール](https://code.claude.com/docs/ja/permissions.md#manage-permissions)が `git push` などのコマンドについて確認を求めるか、シェルコマンドに対する[フック](https://code.claude.com/docs/ja/hooks.md)が管理設定、エージェント、スキルなどのソースから来ています | レビュー後に Claude がプッシュを提案した場合は、承諾してマージリクエストまたはプルリクエストを開き、`/steward` と入力します。それ以外の場合は、[ブランチを自分でプッシュ](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)します。一部のフックは[ウォッチもブロック](#a-tool-rule-or-hook-blocks-a-watch)します |
| `Claude Code's network settings, your organization's policy` | 設定またはポリシーが Web API の呼び出しを止めています。たとえば、[`sandbox.network.deniedDomains` に含まれるホスト](https://code.claude.com/docs/ja/ship-command#where-your-gitlab-bitbucket-or-azure-devops-token-goes)や、`api.bitbucket.org` を含まない[管理ドメイン許可リスト](https://code.claude.com/docs/ja/settings-reference.md#sandbox-network-allowmanageddomainsonly)です | ネットワーク設定の場合は、それを設定した人が同意すれば変更します。それ以外の場合は、[ブランチを自分でプッシュ](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)します |
| `Nothing pushed: the sandbox is on` または `Claude Code's sandbox is on, and` | [サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)がコードホストまたはウォッチをブロックしています | メッセージに示された手順を実行するか、[ブランチを自分でプッシュ](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)します |
| `Claude Code's sandbox would stop the watch`（v2.1.352 より前） | たとえば、[サンドボックス](https://code.claude.com/docs/ja/sandboxing.md)がオンで、セッションが auto モードではない場合です | auto モードでない場合は、[auto モードに切り替えて](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)から、もう一度 `/ship` を実行します。それ以外の場合は、[ブランチを自分でプッシュ](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)し、ホスト上でそのチェックとコメントを追跡します |
| `may land merge request` または `may land pull request` | マージリクエストまたはプルリクエストがすでに開かれており、自動マージがオンになっている場合などに、ホストがそれを自動的にマージする可能性があります | 新しい作業が含まれないままマージされるのを防ぐには、GitLab では自動マージをオフにし、Azure DevOps では自動完了をキャンセルします。bitbucket.org では、プルリクエストをマージキューから削除します。その後、その作業をコミットし、シェルで `git push <remote> <branch>` を実行します |
| `Couldn't reach`、または `didn't answer, or it has no branches yet` | たとえば、ホストがリモートのアドレスをリダイレクトしている場合です | シェルで `git ls-remote <remote>` を実行します。`warning: redirecting to` とアドレスが出力された場合は、そのアドレスを指定して `git remote set-url <remote>` を実行し、もう一度 `/ship` を実行します。それ以外の場合は、メッセージに記載されている手順に従うか、[ブランチを自分でプッシュ](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)します |

`/ship` が `/ship didn't commit or push` メッセージを表示せずにレビューに進み、何もコミットしなかった場合は、[ブランチをプッシュ](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)してください。原因には次のものがあります。

* v2.1.348 より前の Claude Code バージョン
* [Claude Code が Web API を使用できない](#claude-code-can’t-use-a-self-hosted-server’s-web-api)セルフホストサーバー、または[サーバーに関する質問](https://code.claude.com/docs/ja/ship-command.md#connect-a-self-hosted-server)に **No** または **Not now** と回答したセルフホストサーバー
* アドレスに SSH ホストエイリアスを使用している gitlab.com、bitbucket.org、または Azure DevOps のリモート。まず、リモートをその `https` アドレスに切り替えてください。GitLab では末尾を `.git` にします。
* クローンに複数のリモートがある場合、または[ネットワーク設定](https://code.claude.com/docs/ja/ship-command.md#where-your-gitlab-bitbucket-or-azure-devops-token-goes)がホストをブロックしている場合の新しいブランチ
* VS Code またはデスクトップアプリで、ブランチがすでにリモートにある場合の、プロジェクトの[シェルコマンドに対するフック](#a-tool-rule-or-hook-blocks-a-watch)。このフックは、変更するまで `/steward` もブロックします。
* Claude API キーや Amazon Bedrock を使用するセッションなど、[ウォッチが制限された](#your-session-has-a-limited-watch)セッション

### ウォッチがチェックやコメントを見逃す

次のメッセージは、`/ship` の開始時または[ウォッチ](https://code.claude.com/docs/ja/ship-command.md#what-claude-does-during-a-watch)中に、Claude がチェックやコメントを確認できないことを意味します。もう一度 `/steward` を入力する際は、使用した[引数](https://code.claude.com/docs/ja/ship-command.md#arguments-for-%2Fship-and-%2Fsteward)も含めてください。

| メッセージ | 対処方法 |
| :- | :- |
| `rejected your token`、`rejected your sign-in`、`refused access to this repository`、`refused git's saved`、または `refused your saved sign-in` | そのメッセージの下に表示される手順に従って[保存済みトークン](https://code.claude.com/docs/ja/ship-command.md#sign-in-to-your-code-host)を置き換えるか、`/steward` と入力して手順を表示します。その後、最初にそのメッセージを表示した `/ship` または `/steward` コマンドをもう一度入力します |
| `Watch its comments yourself` | ターミナルでもう一度 `/steward` と入力します。bitbucket.org では、トークンにスコープが不足していることが原因の 1 つであるため、トークンを求められた場合は[新しいトークンを貼り付けて](https://code.claude.com/docs/ja/ship-command.md#sign-in-to-your-code-host)ください |
| `Claude can't see checks or comments on` | ウォッチの開始時に、Claude Code がホストの Web API を使用できませんでした。`/ship terms` と入力します。原因が示された場合はそれを修正してから、もう一度 `/steward` と入力します。セルフホストサーバーについては、[Claude Code がセルフホストサーバーの Web API を使用できない](#claude-code-can’t-use-a-self-hosted-server’s-web-api)を参照してください。Gitea などの[別の種類のホスト](https://code.claude.com/docs/ja/ship-command.md#connect-a-self-hosted-server)では、チェックとコメントを自分で追跡してください |
| `Claude Code found no open` | ブランチには、[保存済みトークン](https://code.claude.com/docs/ja/ship-command.md#sign-in-to-your-code-host)のアカウントによって開かれ、フォークからのものではない、オープンなマージリクエストまたはプルリクエストがちょうど 1 つ必要です。それが別のブランチに向けられている場合は、`/ship stop` と入力してから `/steward origin/<branch>` と入力します。それ以外の場合は、メッセージで示されたブランチに向けて 1 つ開くか、余分なものを閉じてください |

bitbucket.org または Azure DevOps のプライベートリポジトリで Claude がレビュアーのコメントをスキップする場合は、[そのレビュアーを許可](https://code.claude.com/docs/ja/ship-command.md#add-a-reviewer-or-a-review-bot)してください。

### Claude がレビューボットのコメントをスキップする

ボットを追加するには、`/steward +` とその名前を入力します。名前はホストによって異なります。

* **GitHub**: `[bot]` を除いたユーザー名
* **GitLab**: プロジェクトメンバーまたは GitLab Duo のユーザー名
* **bitbucket.org**: スペースと句読点を除いた表示名。パブリックリポジトリでは、ボットがデフォルトのレビュアーである必要があります
* **Bitbucket Data Center**: プロフィールの Web アドレスの末尾にある名前
* **Azure DevOps**: サインイン用のメールアドレスまたはアカウント ID

### セッションのウォッチが制限されている

セッションで [`/ship` によるコミットとプッシュが行われない](https://code.claude.com/docs/ja/ship-command#what-differs-by-code-host)場合は、[プルリクエストを自分で開いて](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)から `/ship` と入力してください。その後のウォッチは、コンフリクトを解決し、修正をプッシュします。返信、スレッドの解決、再実行、CI ログ、Azure DevOps の任意のチェック、レビュアーやボットの追加には対応していません。

gitlab.com、bitbucket.org、dev.azure.com では、[HIPAA 設定](https://code.claude.com/docs/ja/hipaa-setup.md)が適用されている場合や `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` が設定されている場合を除き、制限されたウォッチでもチェックと新しいコメントを読み取ることができます。そのためには、ホストでトークンを作成し、git に保存してください。また、ウォッチには、ターミナルセッション、HTTPS リモート、およびウォッチ開始時にオープンなプルリクエストも必要です。

## ウォッチが開始しなかった

ウォッチとは、プルリクエストに対する Claude の継続的な作業のことで、`/ship` のレビュー後、または `/steward` を入力したときに開始します。場合によってはウォッチが開始せず、Claude がその理由を示します。メッセージには `/steward didn't start.`、`I can't watch`、`is running on pull request` のいずれかが含まれることがあります。

原因を解消してから、次のいずれかのコマンドを入力します。ベースブランチを指定していた場合は、それも追加してください。

* **`/ship`**: メッセージで `/ship` を再度実行するよう示された場合、または GitHub 上のブランチにプルリクエストがない場合
* **`/steward`**: それ以外の場合に、2 回目のレビューなしでウォッチを開始します。ブランチにプルリクエストがない場合は、先に[プルリクエストを作成](https://code.claude.com/docs/ja/ship-command.md#open-a-pull-request-yourself)してください

### プルリクエストまたはブランチがウォッチの準備ができていない

まず、プルリクエストとチェックアウトを確認してください。

| 原因 | 対処方法 |
| :- | :- |
| GitHub 上で、ブランチにプルリクエストがなく、`/steward` はプルリクエストを作成しない | [/ship が何もコミットまたはプッシュしなかった](#%2Fship-committed-or-pushed-nothing)を参照してください |
| プルリクエストのブランチがこのセッションでチェックアウトされていない | チェックアウトします |
| プルリクエストに `claude-pr-steward-watching` など、[PR Steward](https://code.claude.com/docs/ja/pr-steward.md) のラベルが付いている | プルリクエストを引き継ぐには、[PR Steward を停止](https://code.claude.com/docs/ja/pr-steward-pull-requests.md#start-or-stop-pr-steward-on-one-pull-request)してブランチをプルします |

### セッションの設定がウォッチをブロックしている

セッションの一部の設定により、ウォッチが開始しないことがあります。

| 原因 | 対処方法 |
| :- | :- |
| セッションが `bypassPermissions` モードになっている | plan モード以外の[権限モードに切り替えて](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)ください |
| `this session runs in the background` | ブランチを含むチェックアウトで新しいターミナルを開き、`claude` を実行して、そこで `/steward` を入力します |
| `entry 2 of 9 on your PATH is empty (a stray colon)` など、`on your PATH` のエントリに関するメッセージ | そのエントリを `PATH` から取り除くか、フルパスで記述します。シェルのプロファイルまたは Windows の環境変数と、`PATH` を設定している Claude Code の設定の `env` ブロックで `PATH` を編集します。ネイティブ Windows では、[フック](https://code.claude.com/docs/ja/hooks.md#persist-environment-variables)、`~/.bashrc`、`~/.bash_profile` から、`./node_modules/.bin` などそのエントリを追加している行も削除します。Claude Code を終了し、新しいターミナルから再度起動してから、`/steward` を入力します |
| `PATH` にチェックアウト内のフォルダが含まれている。これは、たとえばチェックアウト内にある Python 仮想環境を有効化した場合や、`npx` やパッケージスクリプト経由で `claude` を起動した場合に発生します | そのフォルダなしでセッションを開始するには、仮想環境を使用している場合はシェルで `deactivate` を実行し、その後 `claude` を直接起動します |

### ツール、ルール、またはフックがウォッチをブロックしている

GitHub のプルリクエストに対するウォッチには `gh`、`git commit`、`git push` が必要です。また、プロジェクトのフックがコマンドを承認できる環境では開始しません。

| 原因 | 対処方法 |
| :- | :- |
| `gh` がインストールされていない、またはサインインしていない | [GitHub CLI の準備ができていない](#the-github-cli-isn’t-ready)を参照してください |
| `this gh is too old for a watch` | GitHub CLI を 2.63 以降に更新してから、`/steward` を入力します |
| 拒否ルールが、`git push` などウォッチに必要なコマンドを禁止している | Claude のメッセージに、そのコマンドとルールを含む設定が示されます。ルールを設定した人が同意する場合は、そこからルールを削除します。管理設定内のルールを変更するには、管理者に依頼してください |
| プロジェクトが、コマンドを承認できるフックを設定している。たとえば、チェックアウトの `.claude/settings.json` にあるシェルコマンドに対する `PreToolUse` または `PermissionRequest` [フック](https://code.claude.com/docs/ja/hooks.md)です | ファイル名と変更すべき内容が示されるメッセージに従います |

### ウォッチを開始できないケース

次のケースでも、`/ship` は変更をレビューできます。

* ネイティブ Windows で、[Git for Windows](https://code.claude.com/docs/ja/setup.md#install-on-native-windows) がインストールされていない、または Claude Code が [v2.1.339 より古い](https://code.claude.com/docs/ja/setup.md#update-claude-code)
* GitHub 上で、他の人がプルリクエストを作成した
* GitHub 上で、プルリクエストの送り先となるリポジトリにプッシュできず、かつ他の人がコメントまたはレビューをした。ウォッチの実行中にこれが発生した場合、ウォッチは終了します

## ウォッチが停止した

ウォッチとは、プルリクエストに対する Claude の継続的な作業のことで、`/ship` のレビュー後、または `/steward` を入力したときに開始します。ウォッチが終了したら、`Stopped watching` で始まる行を探してください。そこに理由が示されています。

watch を再開するには、その行にコマンドが示されている場合はそのコマンドを入力します。watch がまだ実行中かどうかを確認するには、Claude がアイドル状態のときにターミナルセッションで [`/tasks`](https://code.claude.com/docs/ja/ship-command#check-whether-a-watch-is-running) と入力します。

この表の各理由は、`Stopped watching` の行で「because」の後に続くことがあります。

| 理由 | 起きたこと |
| :- | :- |
| `the watch was cancelled`、または `its check-in was cancelled` | プロンプトで、または Claude の作業中に `Esc` または `Ctrl+C` を押したか、`/tasks` でタスクを停止しました。Claude のメッセージでは、プルリクエストに対する Claude の作業をチェックインと呼びます。`/tasks` の一覧を閉じるための `Esc` では、ウォッチは実行されたままです |
| `the watch couldn't go on` | その行に示されたコマンドを入力します。ウォッチが開始しない場合は、Claude がその理由を示します |
| `a watch doesn't carry over when a session is resumed` | ウォッチを実行していたプロセスが終了しました。たとえば、ターミナルを閉じた場合です。シェルで `claude --continue` を実行すると、会話は戻りますがウォッチは戻りません |
| `you moved to another session` | `/clear`、`/resume`、`/branch` によってこうなることがあります |
| `another loop took its place`、または `its check-ins were replaced` | `/loop` を開始しました |
| `your new command took over this session` | `/ship` または `/steward` を再度実行しました |
| `a deny rule now blocks a command that the watch runs` または `a deny rule now forbids a command that the watch runs` | ルールを確認するには、ターミナルセッションで `/permissions` と入力するか、[設定ファイル](https://code.claude.com/docs/ja/settings.md#settings-files-and-who-they-affect)を確認してください。[ツール、ルール、またはフックが watch をブロックする](#a-tool-rule-or-hook-blocks-a-watch)を参照してください |
| `the watch reached its time limit` | 約 7 日が経過しました |
| `Claude's last turn`、または `the watch had no next check-in set` | Claude が最後のターンで次のチェックインを設定しませんでした。たとえば、ターンがエラーで終了した場合や、権限プロンプトを拒否した場合です。その行に `Fix that first` とある場合は、その上に示されたエラーを修正します。ウォッチを再度開始するには、その行に示されたコマンドを入力します。v2.1.339 より前では、その行には `the watch stalled` と表示され、v2.1.331 より前では `no next check-in was set` と表示されます |
| `this session is in plan mode` | [plan モードを終了](https://code.claude.com/docs/ja/permission-modes.md#switch-permission-modes)してから、その行に示されているコマンドを入力してください |
| `this session runs in the background` | ブランチを含むチェックアウトで新しいターミナルを開き、`claude` を実行して、その行に示されたコマンドを入力します |
| `you asked` | `/ship stop` または `/steward stop` を入力しました |
| `a file that gh, git, or /steward relies on changed` | [ウォッチが依存するファイルが変更された](#a-file-that-the-watch-relies-on-changed)を参照してください |
| `a file that git or /steward relies on changed` | [watch が依存するファイルが変更された](#a-file-that-the-watch-relies-on-changed)を参照してください |

2 つの文言が示されている行では、その行で別のバージョンが示されている場合を除き、2 つ目が v2.1.331 より前の文言です。

`Nothing to stop. This session isn't watching a pull request`、または `No pull request is being watched in this session` は、`/ship stop` または `/steward stop` を入力したものの、実行中のウォッチがなかったことを意味します。上にスクロールして `Stopped watching` の行を探してください。

### ウォッチが依存するファイルが変更された

`gh`、`git`、または `/steward` が依存するファイルが何らかの理由で変更されると、ウォッチは終了します。次のようなファイルに変更がないか確認してください。

* **Git の設定**: `git push -u`、`git branch -u`、`git remote add` によって変更されます。VS Code などのエディタも、リポジトリを開いたときやリポジトリに切り替えたときに、`.git/config` に設定を追加することがあります
* **`.claude/settings.local.json`**: 権限プロンプトに "Yes, and don't ask again" で回答すると、Claude Code がこのファイルに書き込みます

変更を確認してから、`Stopped watching` の行に示されたコマンドを入力してウォッチを再度開始してください。

## ウォッチ中のメッセージ

ウォッチ中、セッションには次のメッセージが表示されます。

| メッセージ、または表示される内容 | 対処方法 |
| :- | :- |
| `Claude Code did not run this`、または `Not run · permission denied` | Claude がある手順を試みましたが、[ウォッチの制限](https://code.claude.com/docs/ja/ship-command.md#what-claude-code-blocks-during-a-watch)、または自分のルールやフックのいずれかがそれを拒否しました。このメッセージは、ウォッチがすでに終了していた場合にも表示されます。Claude のメッセージでは、これらの制限を「the fence」と呼びます |
| `In this session there's a way around` の後に `the watch's limits`、`these limits`、または `my limits` が続くもの | ルール、フック、プラグイン、サンドボックスなど、セッション内の設定によって、一部のコマンドが[ウォッチの制限](https://code.claude.com/docs/ja/ship-command.md#what-claude-code-blocks-during-a-watch)を通過できるようになっています。メッセージの後に続くテキストでその設定が示されます。ルールを確認するには、ターミナルセッションで `/permissions` と入力するか、[設定ファイル](https://code.claude.com/docs/ja/settings.md#settings-files-and-who-they-affect)を確認してください。対応を決めるまでウォッチを終了しておくには、`/steward stop` と入力してください |
| `1 comment not read (no write access, or a bot that you haven't named)` のような行 | Claude が[コメントをスキップしました](https://code.claude.com/docs/ja/ship-command.md#add-a-reviewer-or-a-review-bot)。内容を読むには、メッセージ内のリンクを開いてください。Claude に読ませたいボットの場合は、`/steward +` と[その名前](#claude-skips-a-review-bot’s-comments)を入力します。同意できる人のコメントの場合は、何を変更するかを Claude に伝えるか、bitbucket.org または Azure DevOps のプライベートリポジトリであれば[そのレビュアーを許可](https://code.claude.com/docs/ja/ship-command.md#add-a-reviewer-or-a-review-bot)してください |
| `gh couldn't say where the pull request's head and base stand` | Claude Code が Claude のプッシュの 1 つを拒否しました。`gh` 自体のエラーを確認するには、シェルで `gh pr view` を実行します。v2.1.331 より前では、原因の 1 つとして、GitHub CLI のバージョンが 2.63 より古いことが挙げられます。シェルで `gh --version` を実行して確認してください。更新してから、`/steward` を入力してウォッチを再度開始します |
| `←` を押すか `/background` と入力した後に表示される `A watch is on`、`The watch's limits still hold`、または `/ship is still starting`（`/steward` の場合も同様） | ウォッチ中、Claude Code はセッションをバックグラウンドに移動しません。移動するには、まずメッセージに示された手順を実行してください。たとえば `/steward stop` と入力すると、ウォッチが終了します |
| セッション内の `Claude resuming /loop wakeup` または `/steward --tend` | ウォッチ中に Claude がプルリクエストを確認するときに、Claude Code がこれらを入力します。そのまま作業を続けて問題ありません |
| `has stalled` | Claude が確認を停止しました。セッションがアイドル状態のままの場合、ウォッチは 1 時間以内に終了します。メッセージに `Fix that first` が含まれている場合は、その上に表示されているエラーを修正してください。ウォッチを再開するには、`/steward 41` など、メッセージ内のコマンドを入力します |
| `is waiting. Claude's last turn` または `is still waiting on an error` | サインインまたはアクセスに失敗したとメッセージに示されている場合は、[その上に表示されているエラーを調べ](https://code.claude.com/docs/ja/errors.md)、まずそれを修正してください。今すぐ再試行するには、Claude にメッセージを送信します。これにより、[そのターンではウォッチの制限が解除される場合があります](https://code.claude.com/docs/ja/ship-command.md#when-a-watch-can-lead-to-a-merge)。`/steward` を入力して[ウォッチを再開する](https://code.claude.com/docs/ja/ship-command.md#stop-or-restart-a-watch)こともできます。エラーが修正される前に `/steward` を入力すると、`has stalled` メッセージが表示されることがあります |
| `terminal prompts disabled` または `Cannot prompt because user interactivity has been disabled` | Git がリモートへのサインインを必要としましたが、サインインを求めることができませんでした。修正するには、[ウォッチ用に git のサインインを保存します](#save-a-git-sign-in-for-a-watch) |

### ウォッチ用に git のサインインを保存する

ウォッチ中に git がサインインを求めることができない場合は、git が確認なしで使用できるサインインを保存します。チェックアウト内で 2 つ目のターミナルを開き、表示されたメッセージとホストに応じたシェルコマンドを実行します。

* **GitHub での `terminal prompts disabled`**：`gh auth setup-git` を実行します。これにより、GitHub 上のすべてのリポジトリで `gh` のサインインを使用するように git が設定されます
* **その他のホストでの `terminal prompts disabled`**：`git config credential.helper` を実行して、認証情報ヘルパーがあるかを確認します。何も出力されないか `cache` が出力された場合は、`git help credentials` を実行してサインインを保持するヘルパーを選び、`git config --global credential.helper <helper>` を実行します。Git の `store` ヘルパーは、サインインを暗号化せずにディスクに保存します。その後、ヘルパーがすでに設定されていた場合でも、`git push --dry-run --no-verify origin HEAD` を実行し、git に求められたらサインインします
* **`Cannot prompt because user interactivity has been disabled`**：git にはすでに認証情報ヘルパーがあるため、`git push --dry-run --no-verify origin HEAD` を実行し、git に求められたらサインインします

ヘルパーを設定すると、[ウォッチは終了します](#a-file-that-the-watch-relies-on-changed)。`gh auth setup-git` を実行した場合、ヘルパーを設定した場合、またはウォッチがすでに停止している場合は、Claude Code のプロンプトで `/steward` と入力してウォッチを再開してください。指定していた `+botname` やベースブランチがあれば、もう一度指定してください。

## 予期しないプルリクエストの結果

`/ship` の実行後、コードホストやリポジトリで予想外のことが起きた場合は、ここから確認してください。

| 表示される内容 | 理由と対処方法 |
| :- | :- |
| プルリクエストのタイトルまたはコミットメッセージが、`Update greet.py and 1 more` のような行になっている | Claude がセッションの会話からタイトルやメッセージを作成できない場合（変更について話し合っていないセッションなど）、`/ship` はその行で代用します。コードホスト上でタイトルと説明を編集してください。次回からは、変更を行ったセッションで `/ship` を実行するか、先に自分で作業をデフォルトブランチ以外のブランチにコミットしてください |
| 確認する前に、Claude がコミットをプッシュしたり、レビュアーに返信したりした | auto モードの場合や、ルールまたはサンドボックスがコマンドを許可している場合、ウォッチはそのように動作します。[先に Claude に確認させる](https://code.claude.com/docs/ja/ship-command.md#ask-claude-to-check-with-you-first)を参照してください |
| 新しいコミットされていない変更が、作成済みのプルリクエストに反映されなかった | [プルリクエストがすでに作成されている場合](#your-pull-request-is-already-open)を参照してください |
| `Not in the commit:` の後に `CLAUDE.md` や GitHub Actions のワークフローなどのファイルが表示される | このファイルをプルリクエストに追加するには、プルリクエストが作成された後に、プルリクエストのブランチでファイルをコミットしてください。その後、シェルで [`git push origin <branch>` を実行します](https://code.claude.com/docs/ja/ship-command#keep-working-while-a-watch-runs) |
| `git pull` または `git push` がアップストリームブランチを求める | `/ship` はアップストリームを設定しません。`git push origin <branch>` のように、リモートとブランチを指定してください。アップストリームを設定すると git の設定が変更され、[実行中のウォッチが終了します](https://code.claude.com/docs/ja/ship-command.md#keep-working-while-a-watch-runs) |

## カスタムの /ship または /steward コマンドが読み込まれなくなった

これらのメッセージは、カスタムスキルまたはカスタムコマンドに関するものです。その名前は、`ship`、`ship-local`、`steward` など、組み込みコマンドが予約している名前です。

| メッセージ | 対処方法 |
| :- | :- |
| `Not loaded: your /ship`、`Not loaded: a custom /ship`、または `Not loaded: custom /ship, /steward` | カスタムスキルまたはカスタムコマンドの名前を変更してから、Claude Code を再起動してください |
| `Nothing started. A custom /ship isn't loaded`、または `/steward` についての同じメッセージ | 組み込みコマンドを実行するには、同じ行をもう一度入力してください。カスタムのものを実行するには、名前を変更してから、Claude Code を再起動してください |

リポジトリの `.claude/skills/steward/SKILL.md` はそのままにしておいてください。PR Steward とウォッチは、これを指示として読み込むためです。どちらのメッセージもこのファイルを対象としないため、`/steward` を示すメッセージは別のスキルまたはコマンドに関するものです。

### 名前を変更せずにカスタムの /ship または /steward を維持する

`/ship` または `/steward` という名前の独自のスキルまたはコマンドをすでに作成しており、組み込みバージョンでそれを上書きしたくない場合は、組み込みバージョンをオフにできます。そのためには、`CLAUDE_CODE_DISABLE_SHIP` 環境変数を使用します。この環境変数は両方をまとめてオフにし、Claude Code v2.1.331 以降が必要です。設定する前に、`skillOverrides` 内にあるそのコマンドの [`"off"` エントリをすべて削除](#a-skilloverrides-entry-turns-off-%2Fship-or-%2Fsteward)してください。

この [`env`](https://code.claude.com/docs/ja/settings-reference#env) エントリを[ユーザー設定ファイル](https://code.claude.com/docs/ja/settings.md#settings-files-and-who-they-affect)に追加するか、プロジェクトの最上位フォルダでセッションを開始するすべてのユーザーを対象にする場合はそのプロジェクトの `.claude/settings.json` に追加してから、Claude Code を再起動してください。

```json theme={null}
{
  "env": {
    "CLAUDE_CODE_DISABLE_SHIP": "1"
  }
}
```

組み込みの `/ship` だけをオフにして `/steward` を維持するには、代わりに設定ファイルの `skillOverrides` に `"ship-local": "off"` を設定してから、Claude Code を再起動します。Claude Code v2.1.333 以降が必要です。

コマンドが読み込まれたことを確認するには、Claude Code のプロンプトで `/` を入力し、その説明または最初の行を探してください。

コマンドの名前が `steward` で、リポジトリに `.claude/skills/steward/SKILL.md` ファイルがある場合は、[どちらが実行されるか](https://code.claude.com/docs/ja/skills.md#resolve-skills-that-share-a-name)を確認してください。

## 関連リソース

* [`/ship` と `/steward`](https://code.claude.com/docs/ja/ship-command): コマンドの機能、実行方法、ウォッチ中に Claude を制限する内容
* [権限モード](https://code.claude.com/docs/ja/permission-modes.md): auto モードとその他の権限モード
* [フック](https://code.claude.com/docs/ja/hooks.md): `PreToolUse` フックと `PermissionRequest` フック
