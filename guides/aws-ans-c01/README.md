# AWS ANS-C01 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全65問（採点50問＋非採点15問） |
| 試験時間 | 170分 |
| 合格ライン | 750 / 1,000点（100〜1,000点スケール） |
| 安全ボーダー | 870点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝750点＋120点＝870点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 約20.0点/問（1,000点満点÷採点50問。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間3年。有効期間内に最新版の本試験に合格すると3年更新。ただし本試験は2026-12-31が最終受験日で廃止予定、廃止前に取得した資格は通常の3年間有効で、新規発行は廃止後行われない |
| リテイクポリシー | 不合格後は14暦日の待機期間が必要。受験回数に上限はないが、毎回全額の受験料が必要。合格後は同一試験を2年間再受験できない（新しい試験ガイド・シリーズコードの新版は受験可） |

出典：https://aws.amazon.com/certification/certified-advanced-networking-specialty、https://docs.aws.amazon.com/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01.html、https://aws.amazon.com/certification/recertification/、https://aws.amazon.com/certification/faqs（確認日：2026-12-29）

> **⚠️ 廃止予定（重要）**: 本試験 **AWS Certified Advanced Networking - Specialty（ANS-C01）は2026年12月31日が受験最終日**で、廃止予定です。廃止前に取得した認定は通常どおり3年間有効ですが、廃止後は新規認定は発行されません。受験を検討する場合は、まずAWS公式認定ページで最新の扱いを確認してください。
> 公式認定ページ: https://aws.amazon.com/certification/certified-advanced-networking-specialty/

このスタディガイドは、**AWS Certified Advanced Networking - Specialty（ANS-C01）**試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式試験ガイド**: https://docs.aws.amazon.com/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01.html
- **確認日**: 2026年12月29日
- **試験形式**: 採点対象50問＋採点対象外15問。択一選択・複数選択形式。100〜1,000の換算スコアで合格は750。補償型（ドメインごとの合格基準はなく、全体で判定）。試験時間等の最新情報はAWS公式認定ページで確認すること
- **対象者**: AWSネットワーキングスペシャリストの役割を担う人向け。公式ガイドの想定は、ネットワーキング経験5年以上、うちクラウド／ハイブリッドネットワーキング経験2年以上。大規模なAWS／ハイブリッドネットワークアーキテクチャの設計・実装・管理・セキュア化が問われる。

## 目次
1. 分野 1: Network Design（ネットワーク設計） (30%（6タスク）)
2. 分野 2: Network Implementation（ネットワーク実装） (26%（4タスク）)
3. 分野 3: Network Management and Operation（ネットワーク管理と運用） (20%（3タスク）)
4. 分野 4: Network Security, Compliance, and Governance（ネットワークセキュリティ・コンプライアンス・ガバナンス） (24%（3タスク）)

## 分野 1: Network Design（ネットワーク設計） (30%（6タスク）)
- グローバルアーキテクチャ向けエッジネットワークサービス設計：CDN設計パターン（Amazon CloudFront）、グローバルトラフィック管理（AWS Global Accelerator）、ELB／Amazon API Gateway等との統合、インターネットとの入出力トラフィック要件評価
- パブリック／プライベート／ハイブリッド要件を満たすDNS設計：DNSプロトコル（レコード、TTL、DNSSEC、委任、ゾーン）、DNSログ・監視、Amazon Route 53機能（エイリアスレコード、トラフィックポリシー、リゾルバー、ヘルスチェック）、VPCやハイブリッド／マルチアカウント／マルチリージョンとの統合、ドメイン登録、パブリック／プライベートホストゾーン、Route 53 Resolverエンドポイント、グローバルトラフィック管理
- 高可用性・スケーラビリティ・セキュリティ要件を満たすロードバランシング統合設計：OSIレイヤー3／4／7の負荷分散、ロードバランサーの種類選定、内部／外部の接続パターン、スケーリング要因、Global Accelerator／CloudFront／AWS WAF／Route 53／Amazon EKS／AWS Certificate Managerとの統合、設定オプション（Proxy Protocol、クロスゾーン負荷分散、スティッキーセッション、ルーティングアルゴリズム）、ターゲットグループ設定（TCP、GENEVE、IP／インスタンス）、AWS Load Balancer Controller、TLS終端／パススルー等の暗号化・認証、Auto Scalingとの統合
- AWS／ハイブリッドネットワーク全体のログ・監視要件定義：Amazon CloudWatch（メトリクス、エージェント、ログ、アラーム、ダッシュボード、インサイト）、AWS Transit Gateway Network Manager、VPC Reachability Analyzer、フローログ／トラフィックミラーリング、アクセスログ（ロードバランサー、CloudFront）、ネットワーク状態の可視化メトリクス、ベースライン性能の取得
- オンプレミスとAWS間のルーティング戦略・接続アーキテクチャ設計：ルーティング基礎（動的／静的、BGP）、物理相互接続のレイヤー1／2（VLAN、LAG、光学系、ジャンボフレーム）、カプセル化・暗号化（GRE、IPsec）、アカウント間のリソース共有、オーバーレイネットワーク、ハイブリッド接続要件の特定、冗長構成（AWS Direct Connect、AWS Site-to-Site VPN）、BGP属性によるトラフィック制御（負荷分散、アクティブ／パッシブ）、SD-WAN統合（Transit Gateway Connect）
- 複数アカウント／リージョン／VPCにわたるルーティング戦略・接続アーキテクチャ設計：接続パターン（VPCピアリング、Transit Gateway、AWS PrivateLink）、VPC共有の利点、IPサブネットとアドレス重複対策（NAT、PrivateLink、Transit Gatewayルーティング）、要件に応じたVPC接続サービスの選定

## 分野 2: Network Implementation（ネットワーク実装） (26%（4タスク）)
- オンプレミスとAWS間のルーティング・接続の実装：ルーティングプロトコル（静的／動的）、VPN（セキュリティ、高速化VPN）、物理層・ハードウェア（LOA文書、コロケーション施設、Direct Connect）、レイヤー2／3（VLAN、IPアドレス、ゲートウェイ、ルーティング、スイッチング）、SD-WAN（Transit Gateway Connect）、DNS（条件付き転送、ホストゾーン、リゾルバー）、セキュリティアプライアンス、ロードバランシング、インフラ自動化、AWS Organizations／AWS Resource Access Manager（マルチアカウントTransit Gateway、Direct Connect、VPC、Route 53）、接続テスト（Route Analyzer、Reachability Analyzer）、ハイブリッド接続の物理要件・ルーティング・名前解決の設定、監視・ログ設定、接続のテストと検証
- 複数アカウント／リージョン／VPCにわたるルーティング・接続の実装：VPC間／マルチアカウント接続（VPCピアリング、Transit Gateway、VPN、サードパーティ、SD-WAN、MPLS）、プライベートアプリケーション接続（PrivateLink）、Organizations／AWS RAMによる接続拡張、DNSによる名前解決、インフラ自動化、認証・認可（SAML、Active Directory）、セキュリティ（セキュリティグループ、ネットワークACL、AWS Network Firewall）、接続テスト、単一／複数VPC設計での接続設定（DHCP、ルーティング、セキュリティグループ）、サードパーティソリューションとのハイブリッド接続、ハブアンドスポーク構成（Transit Gateway、トランジットVPC）、ネットワーク境界間のセキュリティ、監視・ログ設定
- 複雑なハイブリッド／マルチアカウントDNSアーキテクチャの実装：プライベート／パブリックホストゾーンの使い分け、トラフィック管理（レイテンシー、地理、重み付け）、DNS委任・転送（条件付き転送）、レコードタイプ（A、AAAA、TXT、PTR、エイリアス）、DNSSEC、アカウント間のDNSサービス共有（AWS RAM）、インバウンド／アウトバウンドエンドポイント、ゾーン・条件付き転送・レコードの設定、ハイブリッド向けDNS、中央集約／分散アーキテクチャでのDNS、Route 53の監視・ログ
- ネットワークインフラの自動化・設定：IaC（AWS CDK、AWS CloudFormation、AWS CLI、AWS SDK、API）、イベント駆動型ネットワーク自動化、IaCテンプレートへのハードコードの問題、再現可能なネットワーク設定の作成・管理、イベント駆動型ネットワーキング機能の統合、ハイブリッド自動化とAWSネイティブIaCの統合、コストを抑えたリスク排除・効率化、IaCによるネットワークリソース最適化の自動化

## 分野 3: Network Management and Operation（ネットワーク管理と運用） (20%（3タスク）)
- AWS／ハイブリッドネットワークのルーティング・接続の維持：ハイブリッドネットワークの標準ルーティングプロトコル（Direct Connect上のBGP）、接続方式（Direct Connect Gateway、Transit Gateway、VIF）、制限・クォータの影響（帯域幅、ルート数）、カスタムサービスへのプライベート／パブリックアクセス（PrivateLink、VPCピアリング）、リージョン間／内通信パターン、ルーティングプロトコルの管理、ルートテーブルによるトラフィック制御（自動伝播、BGP）、AWSサービスへのプライベート／パブリックアクセス設定、動的／静的ルーティングの最適化（ルート集約、CIDR重複）
- ネットワークトラフィックの監視・分析による接続パターンのトラブルシューティングと最適化：性能メトリクスと到達可能性の制約（ルーティング、パケットサイズ）、性能・到達可能性評価用のログ／メトリクス（パケットロス）、収集・分析ツール（CloudWatch、VPC Flow Logs、VPC Traffic Mirroring）、ルーティング分析ツール（Reachability Analyzer、Transit Gateway Network Manager）、ツール出力の分析、ネットワークトポロジーの把握、パケットシェーピング問題の分析、設定ミス起因の接続問題の切り分け、設計要件への適合検証、接続意図検証の自動化、パケットサイズ不一致のトラブルシューティング
- 性能・信頼性・コスト効率のためのAWSネットワーク最適化：VPCピアリング／Transit Gatewayの使い分け、帯域幅削減（ユニキャスト／マルチキャスト、CloudFront）、VPC〜オンプレミス間のコスト効率の良い接続、ネットワークインターフェイスの種類、Route 53の高可用性（ヘルスチェックとレイテンシー／加重レコードによるDNS負荷分散）、負荷分散・トラフィック分散パターン、VPCサブネット最適化、接続タイプごとのフレームサイズ最適化、スループット最適化、性能に応じたインターフェイス選定（ENI、Elastic Network Adapter、Elastic Fabric Adapter）、VPC内のマルチキャスト、可用性最適化のためのホストゾーン・レコード作成（プライベートゾーンDNS）、Auto Scaling向けサブネット更新、IPアドレス枯渇対策（セカンダリCIDR）、ジャンボフレーム設定、Global Acceleratorによる性能・可用性の最適化

## 分野 4: Network Security, Compliance, and Governance（ネットワークセキュリティ・コンプライアンス・ガバナンス） (24%（3タスク）)
- セキュリティ／コンプライアンス要件を満たすネットワーク機能の実装・維持：アプリケーションアーキテクチャ別の脅威モデル、一般的なセキュリティ脅威、アプリケーションフローのセキュア化手法、要件を満たすネットワークアーキテクチャ、インバウンドトラフィックの保護（AWS WAF、AWS Shield、Network Firewall）、アウトバウンドトラフィックの保護（Network Firewall、プロキシ、Gateway Load Balancer）、VPC間トラフィックの保護（セキュリティグループ、ネットワークACL、VPCエンドポイントポリシー）、アーキテクチャ実装（信頼できないネットワーク、境界VPC、三層アーキテクチャ）、脅威モデリングと緩和策、要件への適合テスト（フェイルオーバーテスト、レジリエンス）、セキュリティインシデント報告・アラートの自動化
- ネットワーク監視・ログサービスによるセキュリティの検証・監査：監視・ログサービス（CloudWatch、AWS CloudTrail、VPC Traffic Mirroring、VPC Flow Logs、Transit Gateway Network Manager）、アラート機構（CloudWatchアラーム）、各サービスのログ生成（VPCフローログ、ロードバランサーアクセスログ、CloudFrontアクセスログ）、ログ配信機構（Amazon Kinesis、Route 53、CloudWatch）、セキュリティ設定の監査機構（セキュリティグループ、AWS Firewall Manager、AWS Trusted Advisor）、VPCフローログの作成・分析（基本／拡張フィールド）、トラフィックミラーリングの作成・分析、自動アラーム・カスタムメトリクス、単一／複数ログソースの相関・分析、ログ配信ソリューション、単一／複数アカウントにわたるネットワーク監査戦略
- ネットワークのデータ・通信の機密性の実装・維持：AWSのネットワーク暗号化オプション、Direct Connect上のVPN、転送中データの暗号化（IPsec）、責任共有モデルにおけるネットワーク暗号化、DNS通信のセキュリティ（DNSSEC）、コンプライアンス要件に応じた暗号化手法（IPsec、TLS）、転送中データ保護ソリューション（CloudFront、Application Load Balancer／Network Load Balancer、Direct Connect上のVPN、AWSマネージドデータベース、Amazon S3、EC2上のカスタムソリューション、Transit Gateway）、認証局による証明書管理（ACM、AWS Private Certificate Authority）、セキュアなDNS通信の実装

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://docs.aws.amazon.com/aws-certification/latest/advanced-networking-specialty-01/advanced-networking-specialty-01.html（2026年12月29日確認）
廃止予定の出典: https://aws.amazon.com/certification/certified-advanced-networking-specialty/（2026年12月29日確認）
