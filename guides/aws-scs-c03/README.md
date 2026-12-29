# AWS SCS-C03 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全65問（採点50問＋非採点15問） |
| 試験時間 | 170分 |
| 合格ライン | 750 / 1,000点（100〜1,000点スケール） |
| 安全ボーダー | 870点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝750点＋120点＝870点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 約20.0点/問（1,000点満点÷採点50問。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間3年。有効期間内に最新版の本試験に合格すると完了日から3年更新 |
| リテイクポリシー | 不合格後は14暦日の待機期間が必要。受験回数に上限はないが、毎回全額の受験料が必要。合格後は同一試験を2年間再受験できない（新しい試験ガイド・シリーズコードの新版は受験可） |

出典：https://aws.amazon.com/certification/certified-security-specialty、https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03.html、https://aws.amazon.com/certification/recertification/、https://aws.amazon.com/certification/faqs（確認日：2026-12-29）

このスタディガイドは、**AWS Certified Security - Specialty（SCS-C03）**試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式試験ガイド**: https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03.html
- **確認日**: 2026年12月29日
- **試験形式**: 採点対象50問＋採点対象外15問。択一選択・複数選択・順序付け（Ordering）・組み合わせ（Matching）形式を含む。100〜1,000の換算スコアで合格は750。補償型（ドメインごとの合格基準はなく、全体で判定）。試験時間等の最新情報はAWS公式認定ページで確認すること
- **対象者**: クラウドソリューションのセキュリティに責任を持つ人向け。公式ガイドの想定は、クラウドソリューションのセキュア化経験3〜5年相当。AWS責任共有モデル、IDの大規模管理、マルチアカウントガバナンス、ソフトウェアサプライチェーンリスク、インシデント予防・対応、脆弱性管理、レイヤー3〜7のファイアウォールルール、根本原因分析、監査対応、ログ・監視、保存時／転送時の暗号化、バックアップを含むDRコントロール等の知識が推奨される。暗号アルゴリズムの設計、パケットレベルのトラフィック解析、クラウドデプロイ全体のアーキテクチャ設計、エンドユーザーコンピュート管理、MLモデルのトレーニングは範囲外とされる。

## 目次
1. 分野 1: Detection（検知） (16%（3タスク）)
2. 分野 2: Incident Response（インシデント対応） (14%（2タスク）)
3. 分野 3: Infrastructure Security（インフラストラクチャセキュリティ） (18%（3タスク）)
4. 分野 4: Identity and Access Management（IDとアクセス管理） (20%（2タスク）)
5. 分野 5: Data Protection（データ保護） (18%（3タスク）)
6. 分野 6: Security Foundations and Governance（セキュリティ基盤とガバナンス） (14%（3タスク）)

## 分野 1: Detection（検知） (16%（3タスク）)
- アカウント／組織の監視・アラート設計と実装：ワークロード分析による監視要件の特定、リソースヘルスチェック等の監視戦略、セキュリティ／監視イベントの集約、異常検知のためのメトリクス・アラート・ダッシュボード（Amazon GuardDuty、Amazon Security Lake、AWS Security Hub、Amazon Macie）、定期評価・調査の自動化（AWS Config適合パック、Security Hub、AWS Systems Manager State Manager）
- ログソリューションの設計と実装：要件に基づくログ取り込み・保存先の特定、AWSサービス／アプリケーションのログ設定（組織向けAWS CloudTrail証跡、専用Amazon CloudWatchログアカウント、CloudWatch Logsエージェント）、ログストレージ／データレイク（Security Lake）とサードパーティセキュリティツール連携、ログ分析（CloudWatch Logs Insights、Amazon Athena、Security Hubの検出結果）、ログの正規化・解析・相関（Amazon OpenSearch Service、AWS Lambda、Amazon Managed Grafana）、ネットワーク設計・脅威に応じたログソース選定（VPC Flow Logs、Transit Gatewayフローログ、Amazon Route 53 Resolverログ）
- セキュリティ監視・ログ・アラートのトラブルシューティング：リソースの機能・権限・設定の分析（Lambda／Amazon API Gateway／Amazon CloudFrontのログ、ヘルスチェック）、設定ミスの是正（CloudWatch Agent設定、欠落ログの調査）

## 分野 2: Incident Response（インシデント対応） (14%（2タスク）)
- インシデント対応計画の設計とテスト：対応計画・ランブック（Systems Manager OpsCenter、Amazon SageMaker AIノートブック）、インシデントに備えたサービス設定（アクセスの事前プロビジョニング、セキュリティツール展開、影響範囲の最小化、AWS Shield Advanced）、計画の有効性検証（AWS Fault Injection Service、AWS Resilience Hub）、自動修復（Systems Manager、Automated Forensics Orchestrator for Amazon EC2、AWS Step Functions、Amazon Application Recovery Controller、Lambda）
- セキュリティイベントへの対応：フォレンジック成果物としてのシステム／アプリケーションログの取得・保存、ログの検索・相関、検出結果の検証による範囲・影響の評価、脅威の封じ込め・根絶とリソース復旧（ネットワーク封じ込めコントロール、バックアップ復元）、根本原因分析（Amazon Detective）

## 分野 3: Infrastructure Security（インフラストラクチャセキュリティ） (18%（3タスク）)
- ネットワークエッジサービスのコントロール設計・実装・トラブルシューティング：想定脅威に基づくエッジセキュリティ戦略、エッジ保護（CloudFrontヘッダー、AWS WAF、AWS IoTポリシー、OWASP Top 10対策、Amazon S3 CORS、Shield Advanced）、要件に基づくルール（地理・ジオロケーション、レート制限、クライアントフィンガープリント）、サードパーティ連携（OCSF形式の取り込み、サードパーティWAFルール）
- コンピュートワークロードのコントロール設計・実装・トラブルシューティング：ハードニング済みEC2 AMI／コンテナイメージ（Systems Manager、EC2 Image Builder）、インスタンスプロファイル／サービスロール／実行ロールの適切な適用、脆弱性スキャン（Amazon Inspectorによるコンテナイメージ／Lambdaスキャン、GuardDutyによるランタイム監視）、パッチ展開の自動化と継続的検証（Systems Manager Patch Manager、Inspector）、セキュアな管理アクセス（Systems Manager Session Manager、EC2 Instance Connect）、パイプライン内の脆弱性検出・修復（Amazon Q Developer、Amazon CodeGuru Security）、生成AIアプリケーションの保護・ガードレール（GenAI OWASP Top 10 for LLM Applications）
- ネットワークセキュリティコントロールの設計とトラブルシューティング：トラフィック許可／拒否のコントロール（セキュリティグループ、ネットワークACL、AWS Network Firewall）、ハイブリッド／マルチクラウド間のセキュア接続（AWS Site-to-Site VPN、AWS Direct Connect、MACsec）、ハイブリッド環境とAWS間の通信要件（AWS Verified Access）、ネットワークセグメンテーション（north/south・east/west保護、分離サブネット）、不要なネットワークアクセスの特定（Verified Access、Network Access Analyzer、Inspectorのネットワーク到達可能性の検出結果）

## 分野 4: Identity and Access Management（IDとアクセス管理） (20%（2タスク）)
- 認証戦略の設計・実装・トラブルシューティング：人間／アプリケーション／システム向けIDソリューション（AWS IAM Identity Center、Amazon Cognito、MFA、IdP連携）、一時認証情報の発行（AWS STS、Amazon S3署名付きURL）、認証問題の調査（CloudTrail、Cognito、IAM Identity Center許可セット、AWS Directory Service）
- 認可戦略の設計・実装・トラブルシューティング：人間／アプリケーション／システムアクセスの認可コントロール（Amazon Verified Permissions、IAMパス、IAM Roles Anywhere、クロスアカウント用リソースポリシー、IAMロール信頼ポリシー）、ABAC／RBAC戦略（タグ・属性ベース）、最小権限に基づくIAMポリシー（権限境界、セッションポリシー）、認可失敗の分析（IAM Policy Simulator、IAM Access Analyzer）、意図しない権限の調査・是正（IAM Access Analyzer）

## 分野 5: Data Protection（データ保護） (18%（3タスク）)
- 転送中データのコントロール設計と実装：接続時の暗号化必須化（Elastic Load Balancingセキュリティポリシー、TLS設定の強制）、セキュアでプライベートなアクセス（AWS PrivateLink、VPCエンドポイント、AWS Client VPN、AWS Verified Access）、リソース間暗号化（Amazon EMR／Amazon EKS／SageMaker AIのノード間暗号化、Nitro暗号化）
- 保存データのコントロール設計と実装：要件に応じた暗号化（AWS CloudHSM／AWS KMS等の鍵サービス選定、クライアントサイド／サーバーサイド暗号化）、データ整合性保護（S3 Object Lock、S3 Glacier Vault Lock、バージョニング、コード署名、ファイル検証）、ライフサイクル管理・保持（S3ライフサイクルポリシー、S3 Object Lock、Amazon EFSライフサイクルポリシー、Amazon FSx for Lustreバックアップポリシー）、セキュアなレプリケーション・バックアップ（Amazon Data Lifecycle Manager、AWS Backup、ランサムウェア保護、AWS DataSync）
- 機密データ・認証情報・シークレット・暗号鍵素材の保護：認証情報／シークレットの管理・ローテーション（AWS Secrets Manager）、インポート鍵素材の管理（ローテーション、外部キーストア）、インポート鍵素材とAWS生成鍵素材の違い、機密データのマスキング（CloudWatch Logsデータ保護ポリシー、Amazon SNSメッセージデータ保護）、単一／複数リージョンでの暗号鍵・証明書管理（AWS KMSカスタマーマネージドキー、AWS Private Certificate Authority）

## 分野 6: Security Foundations and Governance（セキュリティ基盤とガバナンス） (14%（3タスク）)
- AWSアカウントの一元展開・管理戦略：AWS Organizationsの展開・設定、新規／既存環境へのAWS Control Tower実装とオプション／カスタムコントロール、組織ポリシー（SCP、RCP、AIサービスオプトアウトポリシー、宣言型ポリシー）、セキュリティサービスの一元管理（委任管理者アカウント）、ルートユーザー認証情報の管理（メンバーアカウントのルートアクセス一元化、MFA、ブレークグラス手順）
- クラウドリソースのセキュアで一貫した展開戦略：IaCによる一貫した展開（CloudFormation StackSets、サードパーティIaC、CloudFormation Guard、cfn-lint）、タグによるリソース整理（部門、コストセンター、環境）、中央からのポリシー・設定の展開と強制（AWS Firewall Manager）、アカウント間でのセキュアなリソース共有（AWS Service Catalog、AWS Resource Access Manager）
- AWSリソースのコンプライアンス評価：非準拠リソースの検出・修復・通知ルール（AWS Configによるアラート集約・修復、Security Hub）、監査証拠の収集・整理（AWS Audit Manager、AWS Artifact）、セキュリティベストプラクティスへの準拠評価（AWS Well-Architected Frameworkツール）

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03.html（2026年12月29日確認）
