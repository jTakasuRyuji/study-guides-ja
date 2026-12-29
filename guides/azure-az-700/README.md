# Azure AZ-700 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全40〜60問程度（採点問題＋非採点問題。内訳・非採点問題数は公式未公表。Microsoft公式は「ほとんどの認定試験は通常40〜60問で、試験により変動する」とし、「一部の問題はスコアに含まれない場合がある」とするが、その数は示していない） |
| 試験時間 | 100分（着席時間120分）※Microsoft公式共通表では、ラボを含む可能性があるAssociate／Expert試験は120分（着席140分）。ラボ有無の試験一覧は非公表で、試験時間は申込時に表示される |
| 合格ライン | 700 / 1,000点（1〜1,000のスケールドスコアで700以上が合格。70%正解と同義ではない） |
| 安全ボーダー | 820点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝700点＋120点＝820点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 算出不可（採点問題数が公式未公表のため。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間1年（Associate／Expert／Specialty認定は年次失効）。失効前6か月の更新可能期間にMicrosoft Learnの無料オンライン更新アセスメントに合格すると、失効日から1年延長される。更新アセスメントは短時間・非監督・オープンブックで、失効前まで複数回受験できる |
| リテイクポリシー | 初回不合格後は24時間待機。以降の再受験は各回14日待機。同一試験は初回受験日から12か月以内に最大5回まで（5回不合格の場合は初回受験日から12か月後に再受験可）。合格済み試験は認定が失効するまで再受験不可。再受験料は都度支払い（該当する場合） |

出典：https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-700、https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience、https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports、https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification、https://learn.microsoft.com/en-us/credentials/support/retake-policy（確認日：2026-12-29）

このスタディガイドは、**Microsoft Certified: Azure Network Engineer Associate**（Designing and Implementing Microsoft Azure Networking Solutions）試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式シラバス／試験ガイド**: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-700
- **準拠版**: Skills measured as of July 27, 2026
- **確認日**: 2026年12月29日
- **合格スコア**: 700 / 1,000（Microsoft認定試験）
- **対象者**: Azureネットワークの計画・実装・管理の専門知識を持つネットワークエンジニア向け。コンピューティング／ストレージ／ネットワークリソースの作成・管理経験と、名前解決・ネットワークプロトコル・アドレス管理の基礎が前提。

## 目次
1. 分野 1: コアネットワークインフラストラクチャの設計と実装 (25–30%)
2. 分野 2: 接続サービスの設計・実装・管理 (20–25%)
3. 分野 3: アプリケーションデリバリーサービスの設計と実装 (15–20%)
4. 分野 4: Azureサービスへのプライベートアクセスの設計と実装 (10–15%)
5. 分野 5: Azureネットワークセキュリティサービスの設計と実装 (15–20%)

## 分野 1: コアネットワークインフラストラクチャの設計と実装 (25–30%)
- IPアドレッシング：ネットワークセグメンテーション、VNet、サービス別サブネット（ゲートウェイ／Private Endpoint／Firewall／Application Gateway／Bastion等）、サブネット委任、Public IP Prefix、カスタムIPプレフィックス（BYOIP）
- 名前解決：VNet内DNS、パブリック／プライベートDNSゾーン、Private DNSゾーンのVNetリンク、Azure DNS Private Resolver
- VNet接続とルーティング：サービスチェイニングとゲートウェイトランジット、VNetピアリング、Virtual Network Manager、UDR、強制トンネリング、Route Server、NAT Gateway
- ネットワーク監視：Network Watcher、Azure Monitor for Networks、DDoS Protection、Defender for Cloudの推奨事項評価

## 分野 2: 接続サービスの設計・実装・管理 (20–25%)
- Site-to-Site VPN：高可用性設計、ゲートウェイSKU選定、ポリシーベース／ルートベース、ローカルネットワークゲートウェイ、IPsec/IKEポリシー、Azure Extended Network
- Point-to-Site VPN：トンネル種別、認証方式（RADIUS／Microsoft Entra ID）、VPNクライアント構成、Always On VPN／Azure Network Adapterの要件
- ExpressRoute：接続モデル、SKU／Tier、Global Reach・FastPath・ExpressRoute Direct、プライベート／Microsoftピアリング、暗号化、BFD
- Virtual WAN：SKU選定、仮想ハブ、ゲートウェイのスケールユニット、ハブルーティング、サードパーティNVA統合

## 分野 3: アプリケーションデリバリーサービスの設計と実装 (15–20%)
- Azure Load Balancer／Traffic Manager：SKU・Tier、パブリック／内部、リージョン／クロスリージョン、Gateway Load Balancer、負荷分散規則、インバウンドNAT、SNAT
- Application Gateway：手動／オートスケール、バックエンドプール、正常性プローブ、リスナー、ルーティング規則、TLS、書き換えルールセット
- Azure Front Door：Tier選定、ルーティング／オリジン／エンドポイント、TLS終端とエンドツーエンド暗号化、キャッシュ、ルール・URL書き換え／リダイレクト、Private Linkによるオリジン保護

## 分野 4: Azureサービスへのプライベートアクセスの設計と実装 (10–15%)
- Private Link／Private Endpoint：計画・作成・アクセス構成、Private Linkサービスの作成、DNS統合、オンプレミスクライアントとの統合
- サービスエンドポイント：使い分け、作成、ポリシー、アクセス構成

## 分野 5: Azureネットワークセキュリティサービスの設計と実装 (15–20%)
- NSG／ASG：作成と関連付け、送受信セキュリティ規則、VNetフローログ、Bastionを含むリモート管理構成、Virtual Network Managerによるセキュリティ管理
- Azure Firewall／Firewall Manager：SKU選定、デプロイ設計、規則、ポリシー、Virtual WANセキュアハブ
- WAF：デプロイ設計、検出／防止モード、Front Door／Application Gatewayのルールセット、WAFポリシー

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-700（2026年12月29日確認）
