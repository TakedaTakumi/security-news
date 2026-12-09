---
layout: post
title: "今日のホットニュース（2026年12月9日）"
date: 2026-12-09 09:00:00 +0900
---

- Microsoft の12月の月例更新が公開されました。報道によって数え方は違いますが、1,300件を超える過去最大規模の修正です。悪用が確認されている Exchange Server のゼロデイ（CVE-2026-145693）は、今回も恒久的な修正が出ていません。緩和策を維持してください。
- HashiCorp が CI システムへの不正アクセスについて、公式のセキュリティ情報を出しました。今のところ、公開済みリリースの改ざんは確認されていません。自動アップグレードを控えるよう呼びかけています。
- オーストラリアでは、Australia Post が顧客約500万人分の情報流出を公表しました。スーパー大手の Woolworths は、2件目の攻撃を受けてネット通販を停止しています。ほかに、Munich Re、Nestlé、AGCO、南アフリカの港湾運営会社でも被害が相次いでいます。

---

## 1. Microsoft 2026年12月の月例更新、1,300件超を修正

**何が起きたか**
Microsoft は12月8日（米国時間）に、毎月恒例のセキュリティ更新（Patch Tuesday）を公開しました。報道によれば、件数は過去最多の規模です。

**影響範囲**
- 件数は、報道によって異なります。
  - BleepingComputer は1,541件としています（Critical は105件）。
  - SecurityWeek は、Microsoft 自社製品の CVE を1,329件と数えています（Windows 811件、Office 220件など）。
  - 集計の範囲が違う可能性がありますが、未確認です。
- 「公開済み」とされた脆弱性が2件あります。
  - Windows ナレーターの権限昇格（CVE-2026-135312）：物理的に触れられる端末で、ロック画面を回避されうるものです。
  - Entra Connect の権限昇格（CVE-2026-20961）
  - Microsoft は、どちらも「悪用される可能性は低い」と評価しています（SecurityWeek）。
- BleepingComputer は、ゼロデイを「4件」と数えています。これには、悪用が確認された2件が含まれます。
  - 11月中旬に修正済みの Azure API Management（CVE-2026-139934）
  - 恒久修正が未提供の Exchange（CVE-2026-145693）
  - SecurityWeek は、「今回新たに修正されたものに、悪用の確認はない」としています。
- 注目点として、ASP.NET を有効にした IIS が対象の .NET Framework のリモートコード実行（CVE-2026-142748、Critical、通称「NemesIIS」）が挙がっています。Exchange チームも、全 Exchange サーバーへの .NET 更新の適用を勧めています。

**現状と対応**
- Windows Update などで、更新を適用してください。Windows 10 の拡張サポート（ESU）向けは KB5134642 と報じられています。ただし、Microsoft の公式ページは未確認です。
- Windows 11 23H2 はサポート終了のため、更新は提供されません。
- 公開済みの2件と NemesIIS を、優先して適用してください。

**やさしい解説**
パソコンの OS や Office の「穴」をまとめてふさぐ、月に1度の定期修理です。今月は、修理の数が非常に多い回です。個人の利用者は、Windows Update を実行し、再起動まで済ませてください。会社のパソコンは、IT担当者の案内に従ってください。

**ソース**
- [BleepingComputer](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/)
- [SecurityWeek](https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/)
- 未確認：MSRC の更新ガイドは、ページの仕組み上、本文を取得できませんでした。件数とゼロデイの数は、Microsoft の一次情報で照合できていません。

## 2. 【続報】Exchange Server のゼロデイ（CVE-2026-145693）、12月の更新でも恒久修正なし

**何が起きたか**
前回（12月8日掲載）以降の新しい事実です。Microsoft Exchange チームは12月8日に、Exchange Server SE 向けの12月のセキュリティ更新を公開しました。ただし、悪用されている OWA のゼロデイ（CVE-2026-145693）の恒久修正は、まだ提供されていないと明記しています。修正が出るまで、緩和策が必須だとしています。

**影響範囲**
- 12月の更新の対象は、Exchange Server SE です。
- Exchange 2016 / 2019 は、延長セキュリティ更新（ESU）も終了しています。更新は提供されず、恒久的に脆弱なものとして扱うよう案内されています。
- CISA は、米連邦機関に対し、12月10日（木）までに緩和策を適用するよう指示しました（BleepingComputer）。

**現状と対応**
- 12月の更新は、管理専用のマシンを含む全 Exchange サーバーに適用してください。そのうえで、緩和策（EEMS による自動適用、または EOMT による手動適用）が有効なままかを確認してください。
- 注意：BleepingComputer の月例更新の記事には、恒久修正が出たとも読める記述があります。しかし、Exchange チームのブログと SecurityWeek は「未修正」としています。本記事は一次ソースに従っています。

**やさしい解説**
前回お伝えした「メールを Web で読む仕組みの穴」は、今月の定期修理でもまだ直っていません。当面は、応急処置を続ける必要があります。オンプレミスの Exchange がある会社のIT担当者は、「定期修理を入れたから安心」と思わず、応急処置が効いているかを確かめてください。

**ソース**
- [Microsoft Exchange Team Blog：Released: December 2026 Exchange Server Security Updates（一次）](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442)
- [SecurityWeek](https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/)
- [BleepingComputer（CISA の指示）](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/)

## 3. 【続報】HashiCorp が CI 侵害で公式発表、自動アップグレードの一時停止を呼びかけ

**何が起きたか**
前回（12月8日掲載）は、セキュリティ企業 Aikido の単独報告でした。その後、HashiCorp が公式のセキュリティ情報 HCSEC-2026-64 を出しました（12月7日公開、12月8日更新）。12月5日に CI システム（ソフトを自動でビルドする仕組み）で不審な活動を検知して封じ込め、ビルド・署名・配布に使う認証情報への不正アクセスの有無を調べているとしています。

**影響範囲**
- 12月8日の更新時点で、次の点が確認されていないとしています。
  - リリース署名鍵が侵害・持ち出された証拠
  - 12月4〜8日の不正なリリース署名
  - 調べた範囲での、公開済みリリースの改ざん
- Vault のバイナリには、整合性の問題がないとしています。
- Terraform のプロバイダなどは、調査が続いています。全体の調査は終わっていません。

**現状と対応**
- HashiCorp は、利用者に次のことを案内しています。
  - 12月7日付で示した IoC（攻撃に使われた IP アドレス・ドメイン）で、ログを確認する。
  - Terraform の依存関係を、lock ファイルで固定する。
  - プロバイダは、Terraform Registry などの公式経路からのみ取得する。
  - Terraform やプロバイダなどの自動アップグレードを、一時的に避ける。
- 未確認：認証情報の入れ替え（ローテーション）が完了したかは、明記されていません。

**やさしい解説**
ソフトを作る工場に不審者が入った件で、メーカー自身が「今のところ、出荷済みの製品がすり替えられた形跡はない」と説明した、という続報です。ただ、調査はまだ途中です。Terraform などを使う開発者は、勝手に新しい版へ更新されない設定にして、メーカーの「調査完了」の知らせを待つのが安全です。

**ソース**
- [HashiCorp HCSEC-2026-64（一次）](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)
- [The Hacker News](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/)

## 4. Australia Post、顧客約500万人・従業員約33.5万人の情報流出を公表

**何が起きたか**
オーストラリアの郵便事業者 Australia Post は12月8日に、サイバー攻撃で顧客と従業員の個人情報が盗まれたと公表しました。豪情報コミッショナー庁（OAIC）に通知済みです。

**影響範囲**
- 顧客は約500万人です。流出したのは、氏名・住所・メールアドレスとしています。
- 現従業員・元従業員は約33.5万人です。流出したのは、氏名・メール・電話番号・住所・生年月日で、一部は給与や退職年金基金名などの雇用情報を含みます。
- 銀行・カード情報、納税者番号、パスポート、運転免許証などは含まれないとしています。

**現状と対応**
- 同社は、封じ込め済みで、サービスへの影響はないとしています（BleepingComputer）。
- 対象者には個別に連絡するとしています。銀行情報を求める連絡は、不審なものとして扱うよう呼びかけています。
- 未確認：侵入経路、攻撃者、データが売買・公開されたかは、分かっていません。

**やさしい解説**
郵便局の「お客さま名簿」が盗まれた、という話です。住所とメールアドレスが分かると、本物らしい「荷物のお知らせ」の偽メールが作りやすくなります。日本の利用者に直接の影響は小さいですが、宅配業者を名乗る SMS やメールのリンクは開かず、公式アプリやサイトで確かめる習慣をつけてください。

**ソース**
- [Australia Post 声明（一次）](https://newsroom.auspost.com.au/australia-post-statement-regarding-cyber-security-incident)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/australia-post-discloses-data-breach-affecting-5-million-customers/)
- [The Record](https://therecord.media/australia-post-hacked-employee-customer-data-breached)

## 5. 豪 Woolworths、2件目の攻撃でネット通販を停止

**何が起きたか**
オーストラリアのスーパー最大手 Woolworths は、12月4日（金）に最初のサイバー事案を開示しました。その後、追加の攻撃を受けたとして、Web サイト、オンライン注文、ポイントサービス Everyday Rewards を予防的に停止しました。BleepingComputer は12月8日に報じています。

**影響範囲**
- 最初の事案では、顧客データベースへの不正アクセスがありました。同社によると、このデータベースには、約1,400万件の豪州の会員・顧客の記録があります。これはデータベースの規模で、実際の被害者数は評価中です。
- 2件目の攻撃で、オンライン注文が停止しました。対象は、スーパー（豪州・ニュージーランド）、BIG W、Milkrun です。注文は返金されるとしています。実店舗は営業しています。
- 金融情報と認証情報は、影響を受けていないとしています（報道）。

**現状と対応**
- 豪信号局（ASD）などと対応しています。
- 未確認：
  - 「KrimCo」と名乗る者が、1,000万人超のデータを売ると掲示板で主張していますが、検証されていません。
  - 2件目の公表日は、公式ページに明記がありません。
- 同じ12月4日に、酒類チェーンの Dan Murphy's も、別の会員情報の流出を開示したと報じられています。Woolworths の件とは別件です。

**やさしい解説**
一度泥棒に入られたお店が、「別の扉からも入られそうだ」と気づいて、ネットの売り場をいったん閉めた、という状況です。日本の利用者への直接の影響は小さいとみられます。会員の方は、店名をかたるメールや SMS に注意してください。

**ソース**
- [Woolworths Group 公式発表（一次）](https://woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/woolworths-group-cyber-incident.html)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/woolworths-shuts-down-website-online-shopping-after-new-breach/)

## 6. Apereo CAS の脆弱性を AI 支援の攻撃者が悪用、MFA の秘密情報約9,000件を窃取

**何が起きたか**
BleepingComputer（12月8日）によると、セキュリティ企業 CrowdStrike の調査で、オープンソースのシングルサインオン基盤 Apereo CAS の脆弱性が、2026年10月に悪用されていたことが分かりました。攻撃者は、生成 AI を使う攻撃の仕組みを利用したとされます。認証なしでリモートからコードを実行できる欠陥で、CVE は割り当てられていません。

**影響範囲**
- 米国の物流企業1社と保険会社2社の、計3組織が侵害されました。
- ある保険会社からは、次のような情報が持ち出されたとされます。
  - 約9,000件の TOTP シード（ワンタイムパスワードの元になる秘密の値）
  - Kerberos の鍵ファイル
  - SAML や OAuth/JWT の署名用の素材
- これらで、ログインの偽造や多要素認証（MFA）の回避ができるおそれがあります。ただし、実際に悪用されたかは分かっていません。

**現状と対応**
- 修正版の CAS 7.3.8.3 は、2026年9月8日に公開済みです。7.3.8.3 以降へ更新してください。
- あわせて、CAS サーバーから外部への通信を制限し、Java のプロセスが不審なプログラムを起動していないかを監視してください。
- 侵害が疑われる場合は、TOTP シードや署名鍵の入れ替えも検討してください。
- 未確認：影響を受けるバージョンの範囲は、報道に記載がありません。CrowdStrike の一次資料は確認できていません。

**やさしい解説**
会社や大学で「1回のログインで色々なサービスに入れる」仕組みの、玄関の鍵の欠陥が悪用された、という話です。盗まれたのは、ワンタイムパスワードを作る「元の値」で、合鍵の型を取られたようなものです。修正版は9月に出ているので、管理者は更新済みかを確認してください。

**ソース**
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/)
- 未確認：CrowdStrike の一次資料は確認できていません。

## 7. WordPress の ExtendThemes 製プラグインでサプライチェーン攻撃、不正な管理者を作成

**何が起きたか**
BleepingComputer（12月8日）によると、テーマ・プラグイン開発元 ExtendThemes の「お知らせ配信」が改ざんされました。WordPress の管理画面に、不正な JavaScript が差し込まれたとされます。管理者がそのページを開くと、不正な管理者アカウントが作られたり、「WP Object Cache Extension」を装う不正なプラグインが入れられたりするおそれがあります。セキュリティ企業 Wordfence が12月6日に把握し、WordPress.org は同日、8つのプラグインの配布を停止しました。

**影響範囲**
- 対象の8プラグインは、合計約22.5万件のサイトで使われています。
  - Kubio AI Page Builder（2.9.5 以下）
  - Colibri Page Builder（1.0.392 以下）
  - Mesmerize Companion（1.6.179 以下）
  - One Page Express Companion（1.6.55 以下）
  - Materialis Companion（1.3.61 以下）
  - SiteLeads（1.3.0 以下）
  - iConvert Email Marketer（1.2.1 以下）
  - iConvert Promoter（1.3.0 以下）
- 実際の悪用が確認されたのは、Kubio を使うサイトのみとされています。

**現状と対応**
- Kubio は、2.9.5.1 でお知らせ機能を修正しました。
- 開発元は、まだ声明を出していません。不正なお知らせが配信元から取り除かれたかも、確認されていません。
- サイト管理者は、身に覚えのない管理者アカウントや、「WP Object Cache Extension」などの見慣れないプラグインがないかを点検してください。

**やさしい解説**
お店の部品メーカーから届く「お知らせの紙」に、細工がされていた、という話です。店長（サイト管理者）が管理画面を開くだけで、勝手に合鍵が作られるおそれがありました。上記のプラグインを使う WordPress サイトの管理者は、ユーザー一覧とプラグイン一覧を確認してください。

**ソース**
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/)
- 未確認：Wordfence の一次記事は確認できていません。

## 8. SAP 12月のセキュリティ更新、CVSS 10.0 を2件含む重大な脆弱性8件

**何が起きたか**
SAP は12月8日に、月例のセキュリティ更新（Security Patch Day）を公開しました。SecurityWeek によると、新規・更新あわせて38のセキュリティノートで、61件の脆弱性を修正しています。SAP は悪用を報告していません。

**影響範囲**
- 最も深刻な（Critical）ものは8件です。主なものは次のとおりです。
  - CVE-2026-120171（CVSS 10.0）：SAP Commerce Cloud の yForms の認可チェック不備です。条件がそろうと、認証なしで悪用できます。
  - CVE-2026-120164（10.0）：SAP BTP Kyma Runtime の API Gateway で、認可を回避できます。
  - CVE-2026-109795（9.9）：S4CRM の認可チェック不備です。
  - CVE-2026-40477（9.8）：SEEBURGER Business Integration Suite（SAP GTS 連携）で、認証なしでリモートからコードを実行できます。
  - ほかに、SAP Cloud SDK for JavaScript、SAP HANA、SAP Commerce Cloud、SAP Web Dispatcher の脆弱性が含まれます。

**現状と対応**
- SAP を運用する企業は、各セキュリティノートを確認し、適用してください。外部に公開している Commerce Cloud と BTP を優先してください。

**やさしい解説**
企業の基幹システムによく使われる SAP の、月に1度の定期修理です。一般の利用者がすることはありません。社内で SAP を使っている場合は、担当部署が対応しているかを確認してください。

**ソース**
- [SecurityWeek](https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/)
- 未確認：SAP の一次ページ（要ログイン）は確認できていません。

## 9. Fortra、サイバー攻撃を受けて Cobalt Strike の全ライセンスキーを失効

**何が起きたか**
セキュリティ企業 Fortra は、「AI 駆動」とするサイバーセキュリティ事案を受けて、侵入テスト用ツール Cobalt Strike の現行ライセンスキーをすべて失効させました（BleepingComputer、The Hacker News、12月8日）。ダウンロードサーバーは11月30日に停止しています。同社のメール保護サービスなど、外部公開サービスの一部も止めました。

**影響範囲**
- 同社は、ダウンロード用のパッケージと顧客データに影響はなく、顧客情報が侵害された証拠もないとしています。調査は続いています。
- 影響を受けるのは、Cobalt Strike を使うレッドチームや侵入テスト事業者です。

**現状と対応**
- 4.13 のライセンスを受け付けない 4.13.1 を公開し、今週末までに全顧客へ新しいライセンスを発行するとしています。既存の 4.13 は、ライセンスが切れるまで動作します。
- 利用者は、4.13.1 へ早めに移行してください。
- 未確認：検知の時期、侵入経路、「AI 駆動」の具体的な意味は、分かっていません。

**やさしい解説**
Cobalt Strike は、防御を試すための「訓練用の攻撃ツール」です。悪用されると本物の攻撃にも使われるため、メーカーが念のため「すべての合鍵を作り直す」措置をとった、という話です。一般の利用者がすることはありません。

**ソース**
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack/)
- [The Hacker News](https://thehackernews.com/2026/12/fortra-revokes-all-current-cobalt.html)
- 未確認：Fortra の一次声明は確認できていません。

## 10. 世界の企業でサイバー攻撃による停止が相次ぐ（Munich Re・Nestlé・AGCO・Transnet・NYCERS）

**何が起きたか**
12月7〜8日に、海外の大企業や公的機関でのサイバー攻撃の公表・報道が相次ぎました。

- **Munich Re（ドイツの再保険大手）**：複数のグループ会社が攻撃を受けました。予防的に、世界でインターネット接続系のシステムを止めました。前週に検知して封じ込めたとし、12月7日から重要度順に再開しています。完全復旧には相当な時間がかかる可能性があるとしています（The Record）。ランサムウェアかどうか、データが盗まれたかは不明です。
- **Nestlé（スイスの食品大手）**：恐喝グループ「Emperador」と「The Cabal」が、データを盗んだと主張しています。Nestlé は、外部の専門家と影響範囲を調べており、業務への影響は確認されていないとしています。BleepingComputer は、両グループのサンプルに同じ社内ディレクトリ（氏名・メール・職種など）の記録が含まれることを確認しました。顧客の個人情報やカード情報は、確認されていません。**窃取の主張は未確認です。**
- **AGCO（米国の農機大手）**：精密農業部門 PTx の業務・製造システムへの不正アクセスを、11月15日に検知しました。SEC への 8-K 報告（報告日12月6日、署名12月7日）で、一部施設の一時停止と受注対応の遅れを開示し、第4四半期の業績に重大な影響が出る可能性があるとしました。個人データの被害は、特定されていません。
- **Transnet Port Terminals（南アフリカの港湾運営）**：マルウェアを見つけ、ターミナル運用システムを止めました。不可抗力（フォースマジュール）を宣言し、5つのターミナルが影響を受けています。現時点では、データは盗まれていないとみています（The Record）。
- **NYCERS（ニューヨーク市職員退職年金）**：名前を公表していない委託先がランサムウェアの被害を受け、NYCERS のデータが盗まれました。グループ「INC」がリークサイトに掲載し、社会保障番号などを含むと主張しています（**主張は未確認**）。影響人数は公表されていません。NYCERS は、パスワードやワンタイムコードを聞く連絡に答えないよう、会員に呼びかけています。

**影響範囲**
- いずれも、日本の一般利用者への直接の影響は、現時点で確認されていません。
- 取引先や、港湾・物流に関わる企業では、遅れが出る可能性があります。

**現状と対応**
- 各社の正式な発表を待つ段階です。取引のある企業は、各社からの連絡を確認し、各社を名乗る不審な請求や振込先変更の連絡に注意してください。

**やさしい解説**
保険、食品、農機、港、年金と、業種を問わず被害が出ています。「念のため止める」判断をした会社も多く、被害の全容はまだ分かっていません。こうした事件の直後は、社名をかたった詐欺メールが増えやすいので、心当たりのない連絡は公式窓口で確かめてください。

**ソース**
- [The Record（Munich Re）](https://therecord.media/munich-re-cyber-insurance-offline)
- [BleepingComputer（Nestlé）](https://www.bleepingcomputer.com/news/security/nestl-investigates-cyberattack-claimed-by-two-hacking-groups/)
- [AGCO 8-K（一次）](https://www.sec.gov/Archives/edgar/data/0000880266/000110465926135257/agco-20261206x8k.htm)
- [BleepingComputer（AGCO）](https://www.bleepingcomputer.com/news/security/agco-cyberattack-disrupts-manufacturing-delays-customer-orders/)
- [The Record（Transnet）](https://therecord.media/south-africa-port-operator-declares-force-majeure-cyberattack)
- [The Record（NYCERS）](https://therecord.media/nyc-pension-fund-says-vendor-incident-exposed-data)

## 11. 厚生労働省の臨床研究審査委員会のシステムが侵害、ファイル約5,700件が流出のおそれ

**何が起きたか**
Security NEXT（12月8日）によると、厚生労働省の「認定臨床研究審査委員会申請・情報公開システム」が侵害されました。特定の IP アドレスから多数のアクセスがあり、申請時に提出されたファイルが流出した可能性があります。12月4日に保守業者から報告を受け、同日、運用を停止しました。前日に掲載した「共育（トモイク）プロジェクト」とは別の案件です。

**影響範囲**
- 流出した可能性があるのは、約5,700件のファイルです。
- このうち約2,500件は非公開のファイルです。委員の経歴・資格情報や、設置法人の登記事項証明書などの個人情報を含みます。

**現状と対応**
- システムは停止中です。
- 未確認：厚生労働省の公式発表の URL、攻撃の手法、悪用の有無は確認できていません。

**やさしい解説**
臨床研究の審査に関わる書類を受け付けるシステムから、書類が持ち出されたおそれがある、という話です。一般の方への直接の影響は小さいとみられます。審査委員会の関係者は、厚生労働省からの連絡を確認し、関係者を装う不審な連絡に注意してください。

**ソース**
- [Security NEXT](https://www.security-next.com/193894)
- 未確認：一次ソース（厚生労働省の発表）は確認できていません。

## 12. 滋賀県甲賀市の音声放送システムにランサムウェア、設置者情報流出のおそれ

**何が起きたか**
Security NEXT（12月7日）によると、甲賀市の音声放送システムのサーバーがランサムウェアの攻撃を受けました。11月12日から、各家庭などの音声放送端末と屋外の拡声器が使えなくなりました。11月26日朝から仮復旧し、放送を再開しています。

**影響範囲**
- 端末の設置者の氏名・事業所名などが、流出した可能性があります（件数は記載なし）。

**現状と対応**
- 原因と攻撃経路は調査中です。システムは作り直す方針で、本格的な復旧の時期は未定です。
- 未確認：市の公式発表の公表日と URL は確認できていません。

**やさしい解説**
市からのお知らせを各家庭に流す「防災無線のような仕組み」が、身代金目的のウイルスに止められた、という話です。災害時の連絡手段が止まる影響もあります。甲賀市の方は、市のサイトやメール配信など、ほかの手段でも情報を受け取れるようにしておくと安心です。

**ソース**
- [Security NEXT](https://www.security-next.com/193816)
- 未確認：一次ソース（甲賀市の発表）は確認できていません。

## その他の国内報道（短信）

- **東京都水道局**：廃止された工業用水道事業の利用者情報を保存した HDD 1台が、所在不明になっています。個人情報は871件で、うち51件は口座情報を含みます。10月の HDD 紛失を受けた点検で判明しました（[Security NEXT](https://www.security-next.com/193899)、12月8日報道。都の公表日は未確認）。
- **栃木県のサイクリング情報サイト「ぐるとち」**：不正アクセスで改ざんされ、偽サイトへ誘導される状態でした。県は11月11日に公開を停止しています（[Security NEXT](https://www.security-next.com/193770)、12月8日報道。県の公表は期間外）。

## その他の海外・脆弱性（短信）

- **米テキサス州の失業給付ポータル（TWC）**：数日間停止し、利用者からアカウント乗っ取りの報告が出ています。当局は「緊急メンテナンス」としか説明しておらず、因果関係は未確認です（[BleepingComputer](https://www.bleepingcomputer.com/news/security/texas-workforce-commission-down-for-days-amid-account-hijack-reports/)）。
- **AARP（米国の高齢者団体）**：予防措置として、会員ログインなどのシステムを停止しました。攻撃かどうか、データが盗まれたかは公表されていません（[BleepingComputer](https://www.bleepingcomputer.com/news/security/aarp-takes-systems-offline-over-ai-related-security-concerns/)）。
- **米国務省**：大使館の職員給与システム（SHIFTS）へのサイバー攻撃を認めました。脆弱性は修正済みとしています（[The Record](https://therecord.media/state-department-confirms-cyberattack-on-diplomat-payment-system)）。
- **パリの私立クリニック**：ランサムウェアとみられる攻撃で、約150件の手術が中止されたと報じられています（[The Record](https://therecord.media/cyberattack-forces-paris-clinic-cancel-operations)）。
- **Linux カーネル（CVE-2026-143532）**：ローカルの一般ユーザーが、他のユーザーの待ち受け TCP ポートを乗っ取れる欠陥です。2017年の 4.11 から存在し、6.1.194 / 6.6.164 / 6.12.121 / 6.18.67 / 7.3.8 で修正されました。悪用の報告はありません（[The Hacker News](https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html)）。
- **JVN**：Tera Term の複数の脆弱性（JVN#95360045）、WebORCA オンプレ版（JVN#41107759）、orjson のヒープバッファオーバーフロー（JVNVU#94173034）などが公表されました。詳細は [JVN](https://jvn.jp/) を確認してください。

## 今日やること

**一般利用者向け**
- Windows Update を実行し、再起動まで済ませる。
- 宅配業者・スーパー・年金機関などをかたるメールや SMS のリンクは開かず、公式アプリやサイトで確かめる。
- 甲賀市の方は、市のサイトなど、放送以外の情報の受け取り方も確保しておく。

**IT担当者向け**
- Microsoft の12月の更新を適用する。公開済みの2件（ナレーター、Entra Connect）と、.NET Framework（CVE-2026-142748）を優先する。
- オンプレミスの Exchange は、12月の更新を適用したうえで、緩和策が有効なままかを確認する。2016 / 2019 は SE への移行を進める。
- Terraform などの HashiCorp 製品は、バージョンを固定し、自動アップグレードを控え、IoC でログを確認する。
- Apereo CAS は 7.3.8.3 以降に更新し、外部への通信を制限する。
- ExtendThemes 製の WordPress プラグインを使っている場合は、不明な管理者アカウントや不正なプラグインがないかを点検する。
- SAP の12月のセキュリティノートを適用する。Cobalt Strike の利用者は 4.13.1 へ移行する。

## 留意点

- 一次ソースを直接確認できたもの：Exchange Team Blog、HashiCorp HCSEC-2026-64、Australia Post、Woolworths、AGCO の 8-K。
- 報道のみで確認したもの：Microsoft の月例更新の件数とゼロデイの数、SAP、Apereo CAS、ExtendThemes、Fortra、Munich Re、Nestlé、Transnet、NYCERS、厚生労働省、甲賀市、東京都水道局、ぐるとち、短信の各項目。
- 相反する情報：
  - Microsoft の月例更新の件数（1,541件と1,329件）とゼロデイの数は、報道で異なります。
  - Exchange の恒久修正の有無は、BleepingComputer の記述が一次ソースと食い違います。本記事は、Exchange チームのブログに従い「未修正」としています。
- 主張のみで未確認のもの：Nestlé のデータ窃取、Woolworths のデータ売却、NYCERS のデータに社会保障番号が含まれること。
- 公表日・報道日の扱い：
  - AGCO の 8-K は、報告日が12月6日、署名が12月7日です。報道は12月8日です。
  - Woolworths の最初の開示（12月4日）は期間外ですが、2件目の攻撃の報道（12月8日）が期間内のため、まとめて掲載しました。
  - ぐるとちは、県の公表は期間外で、報道が期間内です。
- 期間外として見送ったもの：米国法曹協会のサイト停止（12月4日）、厚生労働省の行政文書ファイルの所在不明（12月1日）、共立美容外科（12月4日）、福井県の就職支援サイト（12月3日）、佐久総合病院の HDD 紛失（12月1日）。
- 既掲載で、新しい事実が確認できなかったもの：LG エナジーソリューション、ギリシャ税務ポータル、NHN Cloud、Principal、フコク生命、ロリポップ！、IIJ、オートバックス、厚生労働省トモイク、ZOZO、NTTデータ、109シネマズ。TeamViewer は、watchTowr が再現に成功したとの報道がありましたが、利用者の対応に変わりはないため、続報としては扱いませんでした。
- 検証の限界：
  - Adobe のセキュリティページは403で取得できませんでした。
  - MSRC の更新ガイドは、ページの仕組み上、本文を取得できませんでした。
  - SecurityWeek のデータ侵害カテゴリは403で取得できませんでした。
  - Adobe・Fortinet・Ivanti・Siemens・Schneider の12月の更新と、Chrome・Firefox・Apple・Android の緊急更新は、期間内のものを確認できませんでした。取りこぼしの可能性があります。
