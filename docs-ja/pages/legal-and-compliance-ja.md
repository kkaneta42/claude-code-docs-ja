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

# 法的および規制対応

> Claude Code の法的契約、規制認証、およびセキュリティ情報。

## 法的契約

### ライセンス

Claude Code の使用は、以下の対象となります。

* [商用条件](https://www.anthropic.com/legal/commercial-terms) - Team、Enterprise、および Claude API ユーザー向け
* [コンシューマー利用規約](https://www.anthropic.com/legal/consumer-terms) - Free、Pro、Max、および Ultra ユーザー向け

### 商用契約

Claude API を直接（1P）使用している場合でも、Amazon Bedrock または Google Cloud の Agent Platform を通じてアクセスしている場合（3P）でも、既存の商用契約が Claude Code の使用に適用されます。ただし、相互に別途合意した場合を除きます。

### カスタマーは自社製品で Claude Code を提供できますか？

相互に別途合意した場合を除き、自社製品またはサービス（ホストされたサンドボックスやその他のエージェントインフラストラクチャなど）に Claude Code をプリインストールまたは実行することには、当社の [商用条件](https://www.anthropic.com/legal/commercial-terms) に同意し、以下の条件に準拠する必要があります。

* **Claude Code バイナリは変更してはいけません。** Claude Code は Anthropic によって公開されたとおりにインストールおよび実行する必要があり、カスタマーは、Claude アカウントでのサインインまたはユーザー自身の API キーを許可するメソッドを含む、組み込まれた認証メソッドを削除、無効化、または制限することはできません。
* **カスタマーは、エンドユーザーに代わって Claude の使用に対して支払い、再販売、または仲介することはできません。** 各エンドユーザーは、自身の Anthropic API キー、Claude サブスクリプションプランの認証情報、または 3P 推論プロバイダーの認証情報（Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry）で認証する必要があります。その使用は、Anthropic との自身の契約、または第三者推論プロバイダーの場合は該当するプロバイダーとの契約に基づいて、エンドユーザーに直接請求されます。

**Claude Code の名前とロゴの使用。** 自社製品に Claude Code がプリインストールされている、または Claude Code を実行していることを、プレーンテキストで正確に述べることができます。ただし、Claude Code または Anthropic の名前またはロゴを、自社製品、機能、または会社名の一部として、自社ロゴで、または Anthropic が自社製品を構築、推奨、またはパートナーシップしていることを示唆する方法で使用することはできません。Anthropic の名前またはロゴのその他の使用は、当社の [商標ガイドライン](https://www.anthropic.com/legal/trademark-guidelines) に準拠し、当社の書面による許可が必要です。

Claude Code は、アクセスするプラットフォームに関係なく、Anthropic の標準条件（上記のライセンスおよび商用契約セクションを参照）に準拠し続けます。

## 規制対応

### ヘルスケア規制対応（BAA）

顧客が Anthropic と業務提携契約（BAA）を締結している場合、組織で利用可能なものに応じて、その BAA は次の 2 つの設定で Claude Code に適用されます。

* **HIPAA 設定**：Claude for Enterprise アカウントで使用する、Claude Code CLI または Claude Desktop の Code タブでのローカルセッション。組織で HIPAA が有効化され、統合 HIPAA 設定、または以前の Claude Code（ローカルモード）と Cowork（ローカルモード）向けの設定が適用されている必要があります。[HIPAA 対応組織向けに Claude Code をセットアップする](https://code.claude.com/docs/ja/hipaa-setup.md)を参照してください。
* **ゼロデータ保持**：該当する組織で [ゼロデータ保持（ZDR）](https://code.claude.com/docs/ja/zero-data-retention.md) が有効化された Claude Code。ZDR はすべての組織で利用できるわけではありません。

BAA がクラウドセッションと Remote Control に適用されるのは、統合 HIPAA 設定が適用され、かつ Owner がその機能を有効にした後に限られます。HIPAA 設定では、Claude モバイルアプリ内の Claude Code、およびサードパーティのクラウドプロバイダーまたはゲートウェイを経由する Claude Code は対象外です。対象サービス（Eligible Services）の完全なリストについては、[実装ガイド](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6\&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide)を確認してください。

## 使用ポリシー

### 許可される使用

Claude Code の使用は、[Anthropic 使用ポリシー](https://www.anthropic.com/legal/aup)の対象となります。Pro、Max、および Ultra プランの広告表示される使用制限は、Claude Code および Agent SDK の通常の個人使用を想定しています。

### 認証と認証情報の使用

Claude Code は、OAuth トークンまたは API キーを使用して Anthropic のサーバーで認証します。これらの認証方法は異なる目的に対応しています。

* **OAuth 認証**は、Claude Free、Pro、Max、Ultra、Team、および Enterprise サブスクリプションプランの購入者専用に設計されており、Claude Code および他のネイティブ Anthropic アプリケーションの通常の使用をサポートするために設計されています。ログインの手順については、[Claude アカウントへのログイン](https://support.claude.com/en/articles/13189465-logging-in-to-your-claude-account)を参照してください。Claude Code が OAuth 認証を実行する方法については、[認証](https://code.claude.com/docs/ja/authentication.md)を参照してください。
* **開発者**が Claude の機能と相互作用する製品またはサービスを構築している場合（[Agent SDK](https://code.claude.com/docs/ja/agent-sdk/overview.md)を使用している場合を含む）、[Claude Console](https://platform.claude.com/)またはサポートされているクラウドプロバイダーを通じて API キー認証を使用する必要があります。Anthropic は、サードパーティの開発者が Claude.ai ログインを自社アプリケーションに提供したり、ユーザーに代わって Free、Pro、Max、または Ultra プランの認証情報を通じてリクエストをルーティングしたりすることを許可していません。さらに、開発者は Claude.ai の認証情報またはセッショントークンを収集、保存、または仲介することはできません。Claude アカウントへのサインインは、Anthropic 独自のフローを通じて完了する必要があります。

これは、顧客が自身の API キーまたはサードパーティ推論プロバイダーの認証情報をどのように提供および管理するかを制限するものではありません。たとえば、開発環境、シークレットマネージャー、または機械イメージで API キーを設定して、顧客の認可されたユーザーが使用できるようにすることは許可されています。ただし、その結果の使用が、Anthropic（または該当するプロバイダー）との契約に基づいてキー所有者に請求され、上記で説明されているように再販売または仲介されていない場合に限ります。また、プラットフォームが上記の「顧客は自社製品で Claude Code を提供できますか？」で説明されているように Claude Code をホストしている場合を含め、エンドユーザーが自身の Claude サブスクリプションで未修正の Claude Code バイナリにサインインすることも妨げません。

Anthropic は、これらの制限を実施するための措置を講じる権利を留保し、事前通知なしにそうする場合があります。

ユースケースに対して許可される認証方法に関する質問については、[営業に連絡してください](https://www.anthropic.com/contact-sales?utm_source=claude_code\&utm_medium=docs\&utm_content=legal_compliance_contact_sales)。

## セキュリティと信頼

### 信頼とセーフティ

詳細については、[Anthropic Trust Center](https://trust.anthropic.com)および [Transparency Hub](https://www.anthropic.com/transparency)を参照してください。

### セキュリティ脆弱性報告

Anthropic は HackerOne を通じてセキュリティプログラムを管理しています。[このフォームを使用して脆弱性を報告してください](https://hackerone.com/4f1f16ba-10d3-4d09-9ecc-c721aad90f24/embedded_submissions/new)。

***

© Anthropic PBC. All rights reserved. ご利用には、該当する Anthropic 利用規約が適用されます。
