# AWS SOA-C03 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全65問（採点50問＋非採点15問） |
| 試験時間 | 130分 |
| 合格ライン | 720 / 1,000点（100〜1,000点スケール） |
| 安全ボーダー | 840点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝720点＋120点＝840点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 約20.0点/問（1,000点満点÷採点50問。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間3年。有効期間内に最新版のAWS Certified CloudOps Engineer - Associate、またはAWS Certified DevOps Engineer - Professionalに合格すると3年更新。また、有効期限90日前以内でAWS Skill Builder有料サブスクリプション加入中なら、Skill Builderのメンテナンス活動完了で1年延長できる |
| リテイクポリシー | 不合格後は14暦日の待機期間が必要。受験回数に上限はないが、毎回全額の受験料が必要。合格後は同一試験を2年間再受験できない（新しい試験ガイド・シリーズコードの新版は受験可） |

出典：https://aws.amazon.com/certification/certified-cloudops-engineer-associate/、https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html、https://aws.amazon.com/certification/recertification/、https://aws.amazon.com/certification/faqs（確認日：2026-12-29）

このスタディガイドは、**AWS Certified CloudOps Engineer - Associate (SOA-C03)** 試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式試験ガイド**: https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html
- **準拠版**: SOA-C03（2025年9月30日開始）。旧版SOA-C02（2025年9月29日まで）とは配分が異なり、旧「コストとパフォーマンスの最適化」分野は分野1に統合されたため、旧教材の配分は使わないこと
- **確認日**: 2026年12月29日
- **試験形式**: 採点対象50問＋採点対象外15問。択一選択問題と複数選択問題。合格スコアは720／1,000（100〜1,000の換算スコア）
- **対象者**: CloudOpsエンジニア向け。AWSにおけるデプロイ・管理・トラブルシューティング・ネットワーク・セキュリティの経験1年と、システム管理者等の関連運用ロール経験1年以上が目安。AWS上のワークロードのデプロイ・管理・運用能力を問う。分散アーキテクチャ設計、CI/CDパイプライン設計、ハイブリッド／マルチVPCネットワーク設計、ソフトウェア開発、セキュリティ・コンプライアンス・ガバナンス要件の定義、ランサムウェア防御戦略の策定、リソース容量の評価・計画、コスト／TCO分析、請求・請求書管理は対象外

## 目次
1. 分野 1: Monitoring, Logging, Analysis, Remediation, and Performance Optimization（監視、ロギング、分析、修復、パフォーマンス最適化） (22%（3タスク）)
2. 分野 2: Reliability and Business Continuity（信頼性と事業継続性） (22%（3タスク）)
3. 分野 3: Deployment, Provisioning, and Automation（デプロイ、プロビジョニング、自動化） (22%（3タスク）)
4. 分野 4: Security and Compliance（セキュリティとコンプライアンス） (16%（2タスク）)
5. 分野 5: Networking and Content Delivery（ネットワークとコンテンツ配信） (18%（3タスク）)

## 分野 1: Monitoring, Logging, Analysis, Remediation, and Performance Optimization（監視、ロギング、分析、修復、パフォーマンス最適化） (22%（3タスク）)
- AWSの監視・ロギングサービスによるメトリクス、アラーム、フィルターの実装：CloudWatch、CloudTrail、Managed Service for Prometheus等によるワークロード（サーバーレス、コンピューティング、AI）の監視・ロギング構成、CloudWatchエージェントによるEC2／ECS／EKSからのメトリクス・ログ収集、AWSサービスを直接またはEventBridge経由で呼び出すCloudWatchアラーム（複合アラーム含む）の構成・特定・トラブルシューティング、複数アカウント・リージョンにまたがるカスタマイズ可能で共有可能なCloudWatchダッシュボード、SNSへの通知設定
- 監視・可用性メトリクスによる問題の特定と修復：パフォーマンスメトリクスの分析と修復戦略の自動化（CloudWatch、Lambda、Systems Manager、CloudTrail、Kiro、DevOps Agent）、EventBridgeによるイベントのルーティング・拡充・配信とイベントバスルールのトラブルシューティング、Systems Manager Automationランブック（カスタム／定義済み）の作成と実行
- コンピューティング、ストレージ、データベースリソースのパフォーマンス最適化戦略の実装：パフォーマンスメトリクス・リソースタグ・AWSツールによるコンピューティングリソースの最適化と問題修復、EBSパフォーマンスメトリクスの分析・トラブルシューティング・ボリュームタイプ最適化、S3パフォーマンス戦略（DataSync、Transfer Acceleration、マルチパートアップロード、ライフサイクルポリシー）、共有ストレージ（EFS、FSx、S3 Files）の評価・選定・最適化、RDSメトリクスの監視（Performance Insights、CloudWatchアラーム）と構成変更（RDS Proxy等）、EC2インスタンスと関連ストレージ・ネットワークの実装・監視・最適化（プレイスメントグループ等）

## 分野 2: Reliability and Business Continuity（信頼性と事業継続性） (22%（3タスク）)
- スケーラビリティと弾力性の実装：コンピューティング環境のスケーリング機構の構成と管理、キャッシュによる動的スケーラビリティの強化（CloudFront、ElastiCache）、マネージドデータベース（RDS、DynamoDB）のスケーリング構成と管理
- 高可用性で回復力のある環境の実装：Elastic Load Balancing（ELB）とRoute 53ヘルスチェックの構成とトラブルシューティング、耐障害性システムの構成（マルチAZデプロイ等）
- バックアップと復元戦略の実装：AWSリソース（EC2、RDS、EBS、S3、DynamoDB等）のスナップショットとバックアップの自動化（AWS Backup等）、RTO／RPO／コスト要件を満たすデータベース復元方式（ポイントインタイムリカバリ等）、ストレージサービスのバージョニング（S3、FSx）、災害復旧手順とベストプラクティス（バックアップと復元、パイロットライト、ウォームスタンバイ、アクティブ／アクティブ）

## 分野 3: Deployment, Provisioning, and Automation（デプロイ、プロビジョニング、自動化） (22%（3タスク）)
- クラウドリソースのプロビジョニングと保守：AMIとコンテナイメージの作成と管理（EC2 Image Builder）、CloudFormationとCDKによるリソースの作成と管理、デプロイ問題の特定と修復（サブネットサイジング、CloudFormationエラー、権限等）、複数リージョン・アカウントにまたがるリソースのプロビジョニングと共有（Resource Access Manager、CloudFormation StackSets）、デプロイ戦略とサービスの実装、サードパーティツールによるデプロイ自動化（Terraform、Git）
- 既存リソース管理の自動化：AWSサービスによる運用プロセスの自動化（Systems Manager）、イベント駆動自動化の実装（Lambda、S3イベント通知、EventBridge、DevOps Agent）

## 分野 4: Security and Compliance（セキュリティとコンプライアンス） (16%（2タスク）)
- セキュリティとコンプライアンスのツール・ポリシーの実装と管理：IAM機能の実装（パスワードポリシー、MFA、ロール、フェデレーションID、リソースポリシー、ポリシー条件）、AWSツールによるアクセス問題のトラブルシューティングと監査（CloudTrail、IAM Access Analyzer、IAMポリシーシミュレーター）、セキュアなマルチアカウント戦略（Organizations、サービスコントロールポリシー、IAM Identity Center）、Trusted Advisorセキュリティチェック結果に基づく修復、コンプライアンス要件の強制と継続的監視（リージョン・サービス選定、AWS Config適合パック）
- データとインフラストラクチャを保護する戦略の実装：データ分類スキームの実装と強制、保存時暗号化の実装・構成・トラブルシューティング（KMS）、転送時暗号化の実装・構成・トラブルシューティング（Certificate Manager）、シークレットの安全な保管、AWSサービスからのレポート構成と検出結果の修復（Security Hub、GuardDuty、AWS Config、Inspector、Security Agent）

## 分野 5: Networking and Content Delivery（ネットワークとコンテンツ配信） (18%（3タスク）)
- ネットワーク機能と接続の実装と最適化：VPCの構成（サブネット、ルートテーブル、ネットワークACL、セキュリティグループ、NATゲートウェイ、インターネットゲートウェイ、Egress-Onlyインターネットゲートウェイ）、プライベートネットワーク接続の構成（VPCエンドポイント、PrivateLink、VPCピアリング）、単一アカウントにおけるネットワーク保護サービスの監査（Route 53 Resolver DNS Firewall、WAF、Shield、Network Firewall）、ネットワークアーキテクチャのコスト最適化
- ドメイン、DNSサービス、コンテンツ配信の構成：DNSの構成（Route 53 Resolver）、Route 53ルーティングポリシー・構成・クエリロギングの実装、コンテンツとサービスの配信構成（CloudFront、Global Accelerator）
- ネットワーク接続問題のトラブルシューティング：VPC構成のトラブルシューティング（サブネット、ルートテーブル、ネットワークACL、セキュリティグループ、Transit Gateway、NATゲートウェイ）、ネットワークログの収集と解釈（VPCフローログ、ELBアクセスログ、WAF Web ACLログ、CloudFrontログ、コンテナログ）、CloudFrontキャッシュ問題の特定と修復、ハイブリッド接続・プライベート接続問題の特定とトラブルシューティング、CloudWatchネットワーク監視サービスの構成と分析

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03.html（2026年12月29日確認）
新旧比較: https://docs.aws.amazon.com/aws-certification/latest/sysops-administrator-associate-03/sysops-administrator-associate-03-comparison.html（2026年12月29日確認）
