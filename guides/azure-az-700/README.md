# Azure AZ-700 学習ガイド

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
