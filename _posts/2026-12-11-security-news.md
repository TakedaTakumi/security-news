---
layout: post
title: "今日のホットニュース（2026年12月11日）"
date: 2026-12-11 09:00:00 +0900
---

- Fortinet の FortiManager / FortiAnalyzer に、認証なしでコードを実行されるおそれのある脆弱性（CVE-2026-147577、CVSS 9.6）が見つかり、Fortinet 自身が FortiManager での悪用を確認しています。CISA も悪用リスト（KEV）に追加しました。対象の管理者は、修正版への更新と管理画面の公開制限を最優先で進めてください。
- アウトドア用品のモンベルで、のべ約439万件の顧客情報が取得されました。NHN テコラスの管理サーバーへの不正アクセスでは、Cygames の5タイトルで利用データの漏えいが確認されています。
- Palo Alto の PAN-OS（SAML 認証）と JetBrains TeamCity も、CISA の KEV に追加されました。Cisco Secure Email Gateway と F5 BIG-IP は、前日の KEV 追加を受けて詳細が判明しています。

---

## 1. Fortinet FortiManager / FortiAnalyzer の認証回避（CVE-2026-147577）、悪用を確認・CISA KEV に追加

**何が起きたか**
Fortinet は12月9日、アドバイザリ FG-IR-26-290 を公開しました。FortiManager と FortiAnalyzer（それぞれのクラウド版を含む）の管理画面（HTTP/HTTPS）に認証回避の欠陥（CVE-2026-147577、CVSS 9.6）があり、細工したリクエストで、認証なしにコードやコマンドを実行されるおそれがあります。Fortinet は FortiManager での悪用を確認したと記載しています。CISA は12月10日に KEV へ追加しました。

**影響範囲**
- 対象は 8.0.1〜8.0.2（8.0.3 以降で修正）と 7.6.8（7.6.9 以降で修正）です。7.4 と 7.2 は対象外とされています。
- 同日の Fortinet の更新（17件）には、ほかにも深刻な脆弱性が含まれます。これらに悪用の記載はありません。
  - CVE-2026-149137（CVSS 9.8）：FortiManager / FortiAnalyzer のパストラバーサル。対象バージョンは報道間で記載に差があるため、アドバイザリで確認してください。
  - CVE-2026-142383（CVSS 9.8）：FortiWeb の管理画面（GUI）の認証回避。8.0.6 / 7.6.10 / 7.4.14 / 7.2.13 で修正。
  - CVE-2026-149138（CVSS 9.1）：FortiAuthenticator。8.0.5 / 6.6.12 で修正。
- 発見者、攻撃者、被害の規模は公表されていません。

**現状と対応**
- 修正版へ更新してください。すぐに更新できない場合の回避策として、local-in ポリシーで管理者の IP アドレスだけを許可する、全管理者に trusted host を設定する、HTTP/HTTPS の管理インターフェースを無効にする、が示されています。
- 侵害の痕跡（攻撃元の IP アドレスやファイル）は Fortinet のアドバイザリに掲載されています。該当がないか確認してください。
- SecurityWeek は、一部の修正が11月30日から提供されていたと書いていますが、他では確認できていません（未確認）。
- 連邦機関の対応期限は12月13日と The Hacker News が伝えていますが、CISA のページでは確認できていません。

**やさしい解説**
FortiManager は、会社の多数のネットワーク機器をまとめて管理する「管理室」のようなソフトです。その管理室の入口の鍵が、細工した合図だけで開いてしまう状態でした。しかも実際に開けられた例があります。一般の利用者がすることは特にありません。管理者は、管理画面をインターネットに出さず、修正版へ早く更新してください。

**ソース**
- [Fortinet PSIRT FG-IR-26-290（一次）](https://fortiguard.fortinet.com/psirt/FG-IR-26-290)
- [CISA：KEV に4件追加（一次）](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)
- [The Hacker News](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html)
- [SecurityWeek](https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/)

## 2. モンベル、ウェブサイトへの不正アクセスでのべ約439万件の顧客情報を取得される

**何が起きたか**
モンベルは、ウェブサイトへの不正アクセスで顧客の個人情報が第三者に取得されたと、12月8日に公表しました。報道（Security NEXT）によると、情報の取得は12月3日、判明は12月7日です。

**影響範囲**
- のべ約439万件です（重複を含み、実人数は調査中）。
- 対象は、2015年10月1日から2026年12月2日までにモンベルクラブの会員だった人と、同社サイトで申し込みや手続きをした人です。二次情報では、ふるさと納税の利用者も含まれるとされています。
- 項目は、氏名、住所、電話番号、生年月日、性別、メールアドレス、顧客番号、ログイン ID、ハッシュ化したパスワードです。決済画面でカードを登録した人は、カード番号の一部と有効期限も含まれます。
- 原因と侵入経路は、報道の範囲では明らかになっていません（未確認）。9月の「モンベル・グローバルサイト」の件とは別の事案です。

**現状と対応**
- 公式発表は、今回アクセスできなかったため直接確認できていません。詳細は同社の告知を確認してください。
- 一般的な注意として、次の対応が考えられます。モンベルのパスワードを変更する。同じパスワードを使っている他のサービスも変更する。なりすましのメールや SMS に注意する。カードの利用明細を確認する。

**やさしい解説**
名前・住所・生年月日がそろった情報は、本物らしい偽メールや偽の請求に使われやすくなります。パスワードは読めない形（ハッシュ化）で保存されていましたが、簡単なものは割り出されることがあります。「モンベルから」と名乗る連絡のリンクは開かず、公式アプリやサイトから確かめてください。

**ソース**
- [Security NEXT](https://www.security-next.com/194002)
- [NHK](https://news.web.nhk/newsweb/na/nd-20261208de88677)
- 公式発表は未取得です（montbell.jp が503で取得できませんでした）。

## 3. NHN テコラスの管理サーバーへの不正アクセス、Cygames の5タイトルで利用データの漏えいを確認

**何が起きたか**
NHN テコラスは、データセンター内の管理サーバーに12月6日18:05に不正アクセスがあったと公表しました。12月7日に第1報、12月8日に第2報を出し、当初とは別の経路での不正アクセスも確認したとしています。Cygames は12月10日、一部タイトルで、ゲームの利用データの漏えいを確認したと続報を出しました。個人情報への影響はないとし、5タイトルの本番環境を AWS に移して復旧を急ぐとしています。

**影響範囲**
- Cygames の5タイトル：ウマ娘 プリティーダービー、グランブルーファンタジー、プリンセスコネクト! Re:Dive、神撃のバハムート、アイドルマスター シンデレラガールズ スターライトステージ。「Shadowverse: Worlds Beyond」は影響なしと報じられています（二次情報、未確認）。
- NHN テコラスの他の顧客：一部のフルマネージドホスティングの監視と、メール配信サービス「MMDS」が停止中で、復旧の時期は未定です。AWS・Google Cloud のリセール（再販）は対象外です。
- 漏えいの件数、項目、手口、再開日は公表されていません。台帳にある NHN Cloud（韓国）の件とは別の事案とみられます。

**現状と対応**
- 対象のサービスの利用者は、各社の告知を確認してください。Cygames は個人情報の漏えいはないとしていますが、今後の続報に注意が必要です。
- MMDS を使っている事業者は、代替の配信手段を検討してください。

**やさしい解説**
ゲーム会社が、自社のサーバーを預けていたデータセンター事業者の「管理室」から侵入された形です。自分の家の鍵は無事でも、預け先の管理人室に入られた状況に近く、取引先の守りの弱さが影響する例です。今のところ個人情報は無事とされていますが、続報が出るまでは、ゲームを装った不審なメールに気を付けてください。

**ソース**
- [NHN テコラス お知らせ（一次）](https://nhn-techorus.com/support/detail/QsLiJWT9)
- [Cygames お知らせ（一次）](https://www.cygames.co.jp/news/id-25214/)（403で取得できず、内容は INTERNET Watch 経由）
- [INTERNET Watch](https://internet.watch.impress.co.jp/docs/news/2163761.html)

## 4. Palo Alto PAN-OS の SAML 署名検証の不備（CVE-2026-0342）、悪用の試みを把握・CISA KEV に追加

**何が起きたか**
Palo Alto Networks は12月9日にアドバイザリを公開し、12月10日に更新しました。PAN-OS の SAML 応答の署名検証に不備があり（CVSS 4.0 で 8.3）、認証なしの攻撃者が細工した SAML 応答を送ると、サービス拒否や、ファイアウォールから内部サービスへの不正なリクエストが可能です。繰り返すと、機器が再起動してメンテナンスモードに入ります。同社は、パッチ未適用で緩和策のない機器への悪用の試みを把握したとしています。CISA は12月10日に KEV へ追加しました。成功例は報じられていません。

**影響範囲**
- 有効な SAML 認証プロファイルを持つ PA-Series、VM-Series、Panorama が対象です（GlobalProtect、管理画面の認証、Captive Portal、認証ポリシーで使う場合）。Cloud NGFW は対象外で、Prisma Access は一部が対象です。
- 発見者に OpenAI などが含まれると、The Hacker News が伝えています。

**現状と対応**
- 各ブランチに hotfix が出ています（例：12.2.4-h5、11.2.16-h4、11.1.16-h8、10.2.18-h16）。一部は12月16日の提供予定です。
- 緩和策は、SAML 以外の認証方式への切り替え、管理画面などを信頼できる IP に限定、Threat Prevention の Threat ID 510056 / 510059 / 510060 の適用です。Captive Portal は、この保護の対象外です。
- 連邦機関の期限は12月24日と The Hacker News が伝えています（CISA のページでは未確認）。

**やさしい解説**
SAML は、「この人は本人です」という証明書をやり取りして、ログインを任せる仕組みです。その証明書の署名の確かめ方が甘く、偽の証明書でも通ってしまうことがありました。社内の VPN の入口にあたる機器なので、使っている組織は早めに修正版へ更新してください。

**ソース**
- [Palo Alto Networks CVE-2026-0342（一次）](https://security.paloaltonetworks.com/CVE-2026-0342)
- [CISA：KEV に4件追加（一次）](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)
- [The Hacker News](https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html)

## 5. JetBrains TeamCity On-Premises の認証回避（CVE-2026-136858）、CISA KEV に追加

**何が起きたか**
JetBrains は12月2日（The Hacker News は3日と記載しており、日付が食い違っています）に、TeamCity の脆弱性 CVE-2026-136858（CVSS 9.1）を公表しました。認証なしでビルドエージェントになりすませ、ビルドの横取り、秘密情報の取得、成果物の改ざんが可能です。watchTowr は12月3日に、おとり（ハニーポット）で攻撃の試みを観測しました。今回の新しい事実は、CISA が12月10日に KEV へ追加したことです。

**影響範囲**
- On-Premises の全バージョンが対象です。Cloud は修正済みです。
- 報道（SecurityWeek）によれば、watchTowr は、過去の PHP2Shell の悪用と同じ攻撃者が関連していると話しています（未確認）。
- 連邦機関の期限は12月13日と The Hacker News が伝えています（CISA のページでは未確認）。

**現状と対応**
- 2026.1.7 / 2026.2.3 / 2026.3 に更新してください。すぐに再起動できない場合は、セキュリティパッチのプラグインがあります。
- 暫定策として、リバースプロキシで /app/agents 以下をビルドエージェントの IP に限定する方法があります。
- 影響が疑われる場合は、CI の秘密情報の入れ替えと、成果物の確認を検討してください。

**やさしい解説**
ビルドは、ソフトを組み立てる「工場」の作業です。その作業員のふりをして工場に入り込め、部品のすり替えや金庫の中身の持ち出しができる状態でした。作ったソフトに不正なものが混ざると、利用者にまで被害が及ぶため、更新は早めに行ってください。

**ソース**
- [JetBrains ブログ（一次）](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/)（403で取得できませんでした）
- [watchTowr](https://watchtowr.com/intelligence/jetbrains-teamcity-authentication-bypass-cve-2026-136858/)
- [CISA：KEV に4件追加（一次）](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)
- [The Hacker News](https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html)
- [SecurityWeek](https://www.securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure/)

## 6. 【続報】Cisco Secure Email Gateway と F5 BIG-IP の詳細が判明（12月10日掲載の KEV 追加分）

**何が起きたか**
前回（12月10日掲載）は、CISA の KEV への追加のみを紹介し、詳細は裏付けできていませんでした。その後、Cisco と F5 のアドバイザリや報道で内容が分かりました。

**Cisco Secure Email Gateway（CVE-2026-131530）**
- 12月9日に公開されたアドバイザリです。Anti-Spam エンジンがメールのヘッダを解析する際の不備で、コードを注入されます。認証なしで、細工したメールにより root 権限でコマンドを実行できます。
- CVSS は 6.5 ですが、弱点の連鎖で root に至るため、Cisco は Critical と評価しています。Cisco は12月に悪用を把握しています。SecurityWeek によると、この製品の悪用は9月・10月に続いて3件目です。
- 対象は、物理・仮想の SEG で、Anti-Spam エンジンが 3.13.3-118 より前のものです（設定は問いません）。Secure Email and Web Manager と Secure Web Appliance は対象外で、Cloud Gateway は Cisco が対応済みです。
- 修正は、Anti-Spam エンジン 3.13.3-118 以降への更新です（再起動不要）。回避策はありません。
- 侵害の確認方法がアドバイザリに記載されています。兆候があれば Cisco TAC に連絡してください。root を奪われると、ログの削除や SSH 秘密鍵の漏えいのおそれがあるため、外部保存のログの確認、疑わしい仮想アプライアンスの再構築、認証情報と鍵の入れ替えが勧められています（SecurityWeek）。

**F5（いずれも F5 は悪用を把握）**
- CVE-2026-145717（BIG-IP APM、CVSS v3 9.8）：認証なしで TMM に任意のコードを実行できます。APM をプロビジョニングし、VDI プロファイルを設定している場合が条件です。対象は 21.1.0、17.5.0〜17.5.1、17.1.0〜17.1.3 で、各 Hotfix があります（K000163963）。
- CVE-2026-144435（AI Guardrails / AI Red Team の Web UI、v3 6.5 / v4 8.5）：高い権限の管理者が内部サービスへリクエストできます。既定が False の設定を True にしている場合のみ該当し、対象は 10.102.0〜10.160.5、修正は 10.160.5.1 です（K000163962）。
- F5 の一次ページは取得できず、The Hacker News 経由の確認です。

**やさしい解説**
迷惑メール対策の機器が、危険なメールを「中身を調べる」ために読むことで、逆に乗っ取られる状態でした。受信箱の門番が、届いた手紙に仕込まれた罠で倒されるようなものです。該当の製品を使う IT 担当者は、更新と、侵害の痕跡の確認を行ってください。

**ソース**
- [Cisco セキュリティアドバイザリ（一次）](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW)
- [F5 K000163963（一次）](https://my.f5.com/manage/s/article/K000163963)（内容を取得できませんでした）
- [The Hacker News（Cisco）](https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html)
- [SecurityWeek（Cisco）](https://www.securityweek.com/cisco-warns-of-another-exploited-secure-email-gateway-vulnerability/)
- [The Hacker News（F5）](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html)

## 7. GMO グローバルサインHD「WADAX あんしんWPサーバー」に不正アクセス、契約712件（裏付けは1ソースのみ）

**何が起きたか**
GMO グローバルサインHD が、WordPress 向けのレンタルサーバー「WADAX あんしんWPサーバー」への不正アクセスを公表したと、INTERNET Watch が伝えています（12月10日の発表、記事は12月11日付）。報道の経過は次のとおりです。
- 12月3日：サーバー wps104 に不正アクセス
- 12月4日：管理者権限を不正に取得される
- 12月7日：緊急メンテナンス中に把握し、サーバーを停止して経路を遮断
- 12月8〜9日：wps102 / 103 / 105 でも同様の事象

**影響範囲**
- 4台のサーバー、契約712件です。
- wps104 では、収容しているコンテンツ、メールのコンテンツとメールアドレス、データベース、WordPress の設定ファイル（DB の接続情報を含む）、およびそれらを含むバックアップの漏えいが確認されています。他の3台は調査中です。
- メールや FTP などのパスワードが漏えいした可能性も調査中です。利用者の登録情報の漏えいは、確認されていません。

**現状と対応**
- 対象者には個別に連絡するとしています。クレジットカード会社をかたる不審なメールに注意するよう案内しています。
- 一般的な推奨として、契約者は、WordPress の管理者・データベース・メール・FTP のパスワードを変更し、DB の接続情報を入れ替えてください。

**やさしい解説**
サーバーを借りて Web サイトを運営している人にとっては、「店の金庫の中身と、金庫の鍵のメモまで持ち出されたかもしれない」状況です。鍵のメモ（設定ファイルの接続情報）が漏れた場合は、鍵そのものを交換するのが安全です。

**ソース**
- [INTERNET Watch](https://internet.watch.impress.co.jp/docs/news/2163869.html)
- 一次ソースは未取得で、裏付けはこの1ソースのみです。

## 8. 【続報】Movable Type の脆弱性、PowerCMS も影響を受ける（CVE-2026-125615）

**何が起きたか**
12月2日掲載の Movable Type のインストールウィザードの脆弱性について、続報です。JPCERT/CC の注意喚起（12月1日公開）が12月10日に更新され、PowerCMS の記載が追加されました。JVN も12月9日に、PowerCMS の脆弱性（JVN#47533099）を公表しました。同じ CVE-2026-125615（CVSS v3.0 9.8）です。

**影響範囲**
- PowerCMS 7.2 以前、6.84 以前、5.44 以前、クラウド版、サポートが終了した4系以前が対象です。
- JPCERT/CC のページには、Six Apart が悪用攻撃を観測したとの記載があります（追加された時期は未確認）。

**現状と対応**
- 回避策は mt-wizard.cgi の削除です。PowerCMS クラウドは、12月4日までにこのファイルを無効化済みです。
- Movable Type の修正版は 9.3.2 / 9.0.12 / 8.8.8（Premium は 9.3.2 / 9.0.12 / 2.20）です。PowerCMS の修正版の番号は確認できていません（未確認）。ベンダーの告知を確認してください。

**やさしい解説**
インストール用の「工事用の通用口」が、完成後も開いたままになっているようなものです。使わない設定用のファイルは、残さず削除するのが基本です。

**ソース**
- [JPCERT/CC 注意喚起（一次）](https://www.jpcert.or.jp/at/2026/at260036.html)
- [JVN#47533099（一次）](https://jvn.jp/jp/JVN47533099/)

## 9. 【続報】Nestlé が不正アクセスを認める

**何が起きたか**
12月9日掲載の件の続報です。Nestlé は12月10日、ハッカーが従業員・消費者・取引先に関するデータへ不正にアクセスしたことを認めた、と The Record が伝えています。

**影響範囲と現状**
- 封じ込めを行い、外部の専門家を起用し、当局と影響を受けた個人に通知したとしています。業務への影響はないとしています。
- 件数、侵入の経路、攻撃者は公表されていません。
- 犯行を主張しているのは、Emperador（51GB、8,000万ドルを要求したとされる）と The Cabal（Entra ID のディレクトリ約98.7万件）ですが、いずれも未検証です。両者の関係は不明です。
- Nestlé の一次の声明の URL は、特定できていません。

**やさしい解説**
会社が「入られた」ことを認めた段階です。主張されている件数や要求額は、まだ裏付けがありません。Nestlé から通知を受けた方は、同社を名乗る不審な連絡と区別するため、通知の内容を公式のサイトで確かめてください。

**ソース**
- [The Record](https://therecord.media/nestle-data-breach-two-groups-claim-hack)

## 10. 【続報】Woolworths のネット通販停止が長期化

**何が起きたか**
12月9日掲載の件の続報です。12月4日に最初の事案を公表した後、追加のシステムで不正な活動の可能性が分かり、予防として隔離しました。12月10日の時点でもサイトは復旧しておらず、CEO は復旧の見通しを示せないと述べています。

**影響範囲**
- 実店舗は通常営業です。停止しているのは、オーストラリアとニュージーランドの Woolworths、BIG W、Milkrun のオンライン注文です。
- Everyday Rewards は、店頭のスキャンでポイントは付きますが、割引や残高の閲覧はできません。
- Woolworths・BIG W・Dan Murphy's・BWS などのギフトカードは、利用も購入もできません。返金は大半が処理済みです。
- 公式のページは、顧客データの漏えいを確認していないとしています。一方、The Record は、最初の事案のデータが闇サイトで売られていると報じています（未検証）。
- 豪政府が小売業者に、AI を使った攻撃キャンペーンの一環と警告したとの報道もあります（伝聞）。

**現状と対応**
Woolworths は、パスワードや銀行情報を尋ねることはないと明記しています。同社を名乗る、それらを求める連絡は偽物です。

**やさしい解説**
大手スーパーのネット通販が止まり、実店舗だけで営業している状態です。復旧の見通しが立たないのは、被害の範囲を調べ直しているためとみられます。「復旧のお知らせ」を装った偽メールに注意してください。

**ソース**
- [Woolworths Group 発表（一次）](https://woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/woolworths-group-cyber-incident.html)
- [The Record](https://therecord.media/major-australian-grocery-chain-takes-down-online-platforms)

## 11. 英国労働党がサイバーインシデントを調査、デジタルツールを停止

**何が起きたか**
英国労働党は12月9日、広報担当者がサイバーインシデントを調査中で、封じ込めの措置を取っていると説明し、党員向けにデジタルツールを一時的にオフラインにすると知らせました。12月10日には、党員・支持者の個人情報が影響を受けたかを調査中で、影響を受けた人には直接連絡するとしています。

**影響範囲**
- 止まっているツールは、Labour One、Contact Creator、Labour Hub、Doorstep、Organise、Insight、Polling Day Dash、Scan と報じられています。選挙運動と組織活動用です。Contact Creator は、党員・支持者の連絡先を保持していると報じられています。
- 国家サイバーセキュリティセンター（NCSC）に報告して支援を受けており、情報コミッショナー事務局（ICO）にも通知中です。犯行声明は出ていません。
- 党の公式声明は取得できていません（The Record は BBC と Sky News を引用）。

**やさしい解説**
政党の選挙運動の道具がまとめて止まった形です。個人情報が漏れたかは、まだ分かっていません。党から連絡が来るまでは、党を名乗る不審なメールのリンクは開かないようにしてください。

**ソース**
- [The Record](https://therecord.media/uk-labour-party-cyberattack)

## 12. 【続報】FBI の採用ポータル（10万人）と NCIC をめぐる議員の指摘

**何が起きたか**
11月24日掲載の FBI の NCIC の件の続報です。下院司法委員会の民主党筆頭議員 Jamie Raskin 氏が、12月9日付の書簡を FBI 長官に送ったと、The Record と TechCrunch（いずれも12月10日）が伝えています。書簡の主な主張は次のとおりです。
- 9月の FBI 採用ポータルへの攻撃で、少なくとも10万人の個人情報が流出した（FBI が議会に伝えた最小の数字とされる）。
- 11月の NCIC の侵害は、正式に開示されていない。
- 長官が、調査を文書に残さないよう指示したとの情報がある。

**影響範囲と現状**
- 採用ポータルについて、攻撃者は ShinyHunters とされ、数TBの窃取を主張しています。項目は氏名、住所、職名、社会保障番号などで（TechCrunch）、侵入の経路は未修正の脆弱性とされています。
- NCIC は、NYT の報道を引用し、中国の国家支援のハッカーによるものとされています（二次情報）。
- FBI は、議会への通知は法定の期限より前に行ったと反論しています。書簡の原文は取得できていません。

**やさしい解説**
これは、議員の主張と FBI の反論が食い違っている段階です。事実関係は、今後の調査と公表を待つ必要があります。採用に応募した経験のある方は、FBI を名乗る連絡に注意してください。

**ソース**
- [The Record](https://therecord.media/raskin-demands-answers-from-fbi-patel-over-data-breaches)
- [TechCrunch](https://techcrunch.com/2026/12/10/fbi-data-breach-exposed-personal-information-of-100000-people-lawmaker-says/)

## 13. ドイツ当局がランサムウェア Chaos のオンライン基盤を解体

**何が起きたか**
ドイツのニーダーザクセン州の警察と検察が、ランサムウェア「Chaos」のオンライン基盤を解体したと、共同声明で明らかにしました（The Record、12月10日）。声明の日は「火曜」とされ、12月8日とみられますが、確認できていません。

**影響範囲と現状**
- ウクライナのサイバー警察が11月に、容疑者4人（24〜34歳）を逮捕し、70か所を捜索しました。ただし、4人が Chaos のメンバーと当局が確定したかは、確認できていません。少なくとも3人は逃走中です。
- 4月に脅迫サイトの一部を押収し、11月にデータ公開サイトを閉鎖しました。
- 当局は、Chaos を BlackSuit・Royal の改名後の後継とみています。被害者は世界で670件を超え（ドイツは40件）、要求の総額は5億ドルを超えます。BlackSuit・Royal は、日本の KADOKAWA などへの攻撃と関連付けられています。
- 一次の声明は、取得できていません。

**やさしい解説**
ランサムウェアの犯罪グループが使う「連絡所」や「掲示板」を、警察が取り押さえた形です。ただ、メンバーの一部は逃走中で、名前を変えて活動を続けた過去もあります。対策の基本（バックアップ、更新、多要素認証）は、変わらず重要です。

**ソース**
- [The Record](https://therecord.media/germany-ransomware-blacksuit-chaos)

## その他の国内報道（短信）

- **Tera Term**：JVN#95360045（JVN の公表は12月8日、報道は12月11日）。CVE-2026-137692〜137699 の8件で、整数のアンダーフローや境界外書き込みなどにより、プロセスの停止、環境によっては任意のコードの実行や情報漏えいにつながります。修正版は 5.7.2 です。CVSS は未確認です（[JVN](https://jvn.jp/jp/JVN95360045/)、[ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/12/11/57017.html)）。
- **WebORCA オンプレミス版**：JVN#41107759（JVN の公表は12月8日、報道は12月11日）。CVE-2026-137167 / 140859 / 141676 で、認証済みのユーザーによるコマンドの実行やファイルの書き込み、管理者相当の権限の取得につながります。11月25日版より前が対象で、最新版への更新が必要です（[JVN](https://jvn.jp/jp/JVN41107759/)、[ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/12/11/57016.html)）。
- **総務省提供の会計帳簿・収支報告書等作成ソフト**：JVN#63837644（JVN の公表は12月7日、報道は12月9日）。クロスサイトスクリプティング（CVE-2026-131907）で、1.0.2 以前（Windows / macOS）が対象、1.0.3 で修正されました（[JVN](https://jvn.jp/jp/JVN63837644/index.html)、[ScanNetSecurity](https://scan.netsecurity.ne.jp/article/2026/12/09/57001.html)）。
- **JPCERT/CC のブログ（12月10日）**：攻撃者が AI のリソースを悪用する手口の解説です。漏えいしたクラウドの認証情報による LLM の大量利用と高額請求、Bedrock の不正利用、AI 関連サーバーの探索、LLM 中継サービスの乗っ取りなどを挙げています。対策は、AI サーバーの非公開化と認証、長期キーの削減、費用の上限設定と異常の監視です（[JPCERT/CC Eyes](https://blogs.jpcert.or.jp/ja/2026/12/ai_resource_hijacking.html)）。

## その他の海外・脆弱性（短信）

- **orjson（Python の JSON ライブラリ）**：Trail of Bits が12月10日、未修正の重大な脆弱性を公表しました。修正版はなく、旧バージョンへのダウングレードも解決になりません。月間のダウンロードは約2.38億回です。CVE-2026-111182 ほか（CVE の割り当ては情報源で一部食い違い）で、悪用の報告はありません。回避策は、標準の json か pydantic_core への移行、または Trail of Bits の暫定フォーク meteorjson（2027年5月31日まで保守）の利用です（[Trail of Bits（一次）](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)、[The Hacker News](https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html)）。
- **Apache HTTP Server 2.4.72（12月9日）**：CVE-2026-137827 は mod_http2 の競合状態によるヒープ破壊で、Apache は Critical と評価し、コード実行の可能性があります。HTTP/2 が有効で、クライアントの逆引き DNS を行う構成の 2.4.17〜2.4.71 が条件です。CVE-2026-130807 は mod_ssl の use-after-free（Important）です。悪用の報告はありません。11月に掲載した mod_http2 の件とは別の CVE です（[Apache（一次）](https://httpd.apache.org/security/vulnerabilities_24.html)、[The Hacker News](https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html)）。
- **Linux カーネルの TCP/IP の use-after-free 2件**：CVE-2026-143204 / 143466（各 CVSS 7.8、予備評価）で、ローカルでの権限昇格につながるとされます。Ubuntu 26.04 向けの公開エクスプロイトがあると報じられています（未検証）。Debian は 6.1.194-1 / 6.12.121-1 で修正済みで、Ubuntu は未確認です。Red Hat は Moderate・サービス拒否と評価しています。悪用の報告はありません（[The Hacker News](https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html)）。
- **【続報】Linux BPF（CVE-2026-52910）の LLM 支援攻撃**：12月10日に KEV 追加として掲載済みの件です。CrowdStrike の報告（12月7日付）によると、12月9日掲載の Apereo CAS への LLM 支援攻撃と同じキャンペーンで、10月4日に、コンテナからホストへの脱出を狙った悪用の試行が3回ありました（公開 PoC を改変）。CrowdStrike は「おそらく失敗」と評価しています。対策は、カーネルの更新と再起動で、特に外部に公開するコンテナのホストが重要です（[CrowdStrike（一次）](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)、[SecurityWeek](https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/)）。
- **【続報】NemesIIS（CVE-2026-142748）で CISA が緊急アラート**：CISA は12月10日に、単独の緊急アラートを出しました。.NET Framework の更新と再起動の後に、ASP.NET の machineKey を入れ替えることと、暫定の対策として WAF のルールと IIS・HTTPERR ログの確認が推奨されています。影響は .NET Framework 3.5〜4.8.1 の各版です。JPCERT/CC も12月10日に注意喚起を出しています（本文は未取得）（[CISA（一次）](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching)、[JPCERT/CC](https://www.jpcert.or.jp/at/2026/at260039.html)）。
- **6か国の入国管理システムの露出**：研究者の Eaton Zveare 氏が Black Hat Europe 2026 で、ナイジェリア、エチオピア、フィジー、ガーナ、スリランカ、ザンビアの入国管理・ビザ関連のシステムにある欠陥（ログイン不要で悪用できる）を発表しました。ビザの審査システム、ウォッチリスト、パスポートの詳細などにアクセスでき、数百万人規模とされます。1つのシステムでは、すでに侵入者による改ざんがありました。報告済みの欠陥は、すべて修正済みです。各国政府の声明はありません（[TechCrunch](https://techcrunch.com/2026/12/10/government-immigration-systems-around-the-world-exposed-millions-of-peoples-passports-and-travel-data/)）。
- **NVIDIA CUDA-Quantum「QuantumRift」（CVE-2026-24224、CVSS 9.8）**：ゼロクリックの OS コマンドインジェクションで、NVIDIA はパッチ済みです。NVIDIA の一次情報は未確認です（[The Hacker News](https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html)）。
- **CISA KEV の Windows CVE-2026-105519（詳細未確認）**：12月10日の追加4件のうちの1件で、「Improper Resolution of Path Equivalence」と記載されています。製品の詳細、CVSS、悪用の状況は、CISA のページでは確認できていません。Security NEXT は、IIS の特定の認証方式・アクセス制限を使う場合のリモートコード実行で、定例外の公開と報じています（[CISA（一次）](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)、[Security NEXT](https://www.security-next.com/194038)）。

## 今日やること

**一般利用者向け**
- モンベルのサイトを利用したことがある方は、パスワードを変更し、同じパスワードを使い回している他のサービスも変更する。カードの利用明細を確認し、モンベルを名乗る不審なメール・SMS のリンクは開かない。
- Cygames の対象5タイトルを遊んでいる方は、今後の公式のお知らせを確認する。
- 英国労働党、FBI、Nestlé、Woolworths を名乗る連絡で、パスワードや金融情報を求められても応じない。

**IT担当者向け**
- FortiManager / FortiAnalyzer を 8.0.3 / 7.6.9 以降へ更新し、管理画面を信頼できる IP に限定する。PSIRT に掲載された侵害の痕跡を確認する。FortiWeb、FortiAuthenticator の更新も確認する。
- PAN-OS で SAML 認証を使っている場合は、hotfix の適用と緩和策を確認する。
- JetBrains TeamCity On-Premises を修正版に更新し、必要なら CI の秘密情報の入れ替えと成果物の確認を行う。
- Cisco Secure Email Gateway は Anti-Spam エンジン 3.13.3-118 以降に更新し、アドバイザリの方法で侵害を確認する。F5 BIG-IP APM は Hotfix を適用する。
- IIS / ASP.NET は、.NET Framework の更新と再起動の後に、machineKey を入れ替える。
- Movable Type / PowerCMS で mt-wizard.cgi を削除し、修正版を確認する。
- WADAX あんしんWPサーバー、NHN テコラスの MMDS の利用者は、各社の告知を確認する。WordPress などの認証情報を入れ替える。
- orjson を使う Python プロジェクトは、代替ライブラリへの移行を検討する。Apache httpd 2.4.72、Tera Term 5.7.2、WebORCA の最新版へ更新する。Linux はカーネルを更新して再起動する。
- 公開しているクラウドの AI リソースがないか点検し、認証と費用の上限を設定する。

## 留意点

- 一次ソースを直接確認できたもの：Fortinet、CISA の KEV 追加と NemesIIS のアラート、Palo Alto Networks、Cisco、JPCERT/CC・JVN、NHN テコラス、Woolworths、Trail of Bits、Apache、CrowdStrike。
- 一次ソースにアクセスできなかったもの：bleepingcomputer.com（403）、securityweek.com のカテゴリページ（403）、blog.jetbrains.com（403）、cygames.co.jp（403）、montbell.jp（503）、my.f5.com（内容を取得できず）。モンベル、Cygames、TeamCity の JetBrains のブログ、F5 は、報道・二次情報での確認です。
- 裏付けが1ソースのみのもの：GMO グローバルサインHD の WADAX の件（INTERNET Watch のみ）。
- 未確認の点：
  - Fortinet の一部の修正が11月30日から提供されていたとの記載、FortiManager の CVE-2026-149137 の対象バージョン。
  - 連邦機関の対応期限（Fortinet・TeamCity は12月13日、PAN-OS は12月24日）は、The Hacker News のみの記載。
  - モンベルの原因・侵入経路、ふるさと納税が対象に含まれるとの報道。
  - Cygames の「Shadowverse: Worlds Beyond は影響なし」との報道。
  - TeamCity と PHP2Shell の関連（watchTowr の話として報じられたもの）。
  - Nestlé への犯行主張（Emperador、The Cabal）、Woolworths のデータ販売の報道と豪政府の警告の報道。
  - FBI の書簡の原文、NCIC が中国の国家支援とされる点。
  - Chaos の声明日（12月8日とみられる）と、逮捕された4人がメンバーかどうか。
  - Windows CVE-2026-105519 の詳細、PowerCMS の修正版番号、NVIDIA の一次情報。
- 相反する情報：JetBrains の公表日（12月2日／The Hacker News は12月3日）、orjson の CVE の割り当て（情報源で一部食い違い）、FortiManager のパストラバーサルの対象バージョン。
- 公表日・報道日の扱い：総務省の会計ソフト（JVN の公表は12月7日）は、報道が12月9日のため、短信に掲載しました。
- 期間外として見送ったもの：
  - 大塚商会「アルファメール2」の件は、公表が12月7日で期間外です。ただし、管理者パスワードの強制変更の期限が12月14日のため、該当する管理者は、同社の案内を確認してください。
  - アイ・エス・ビーの FiT SDM は、公表が11月で期間外です。
  - 広南病院は公表日が分からず、見送りました。
- 109シネマズは、ScanNetSecurity の報道で、12月11日から全19劇場で上映を再開し、オンライン販売は未定とされています。一次の情報は取得できていないため、参考情報にとどめます。
- 検証の限界：上記のアクセス失敗のため、一部は二次情報を基にしています。台帳にある NHN Cloud（韓国）の件と NHN テコラスの件は別事案とみていますが、確認は取れていません。
