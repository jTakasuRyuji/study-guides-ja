# AWS SAP-C03 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全75問（採点65問＋非採点10問） |
| 試験時間 | 180分 |
| 合格ライン | 750 / 1,000点（100〜1,000点スケール） |
| 安全ボーダー | 870点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝750点＋120点＝870点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 約15.4点/問（1,000点満点÷採点65問。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間3年。有効期間内に最新版の本試験に合格すると完了日から3年更新 |
| リテイクポリシー | 不合格後は14暦日の待機期間が必要。受験回数に上限はないが、毎回全額の受験料が必要。合格後は同一試験を2年間再受験できない（新しい試験ガイド・シリーズコードの新版は受験可） |

出典：https://aws.amazon.com/certification/certified-solutions-architect-professional/、https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html、https://aws.amazon.com/certification/recertification/、https://aws.amazon.com/certification/faqs（確認日：2026-12-29）

このスタディガイドは、**AWS Certified Solutions Architect - Professional (SAP-C03)** 試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式試験ガイド**: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html
- **準拠版**: SAP-C03（2026年11月17日開始の新版。旧SAP-C02は2026年11月16日まで）。旧版とは分野構成・配分が異なるため、SAP-C02教材の配分は使わないこと（公式比較ページ https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html ）
- **確認日**: 2026年12月29日
- **試験形式**: 採点対象65問＋採点対象外10問。択一選択・複数選択。合格スコアは750（100〜1,000の換算スコア）。試験時間・受験料は公式認定ページで確認すること
- **対象者**: AWSサービスを用いたクラウドソリューションの設計・実装経験2年以上のソリューションアーキテクト。複雑な組織で複数アプリケーション／プロジェクトにまたがる設計助言、クラウド向け・サーバーレス・AI統合アーキテクチャ（マルチアカウント環境含む）が想定される。OSの深い知識、AI/MLモデルの学習・ファインチューニングとデータサイエンス、セキュリティインシデントのフォレンジック、アプリケーションコード開発・デバッグは範囲外

## 目次
1. 分野 1: クラウド向けアーキテクチャの設計と実装 (Architecture Design and Implementation Built for the Cloud) (25%（5タスク）)
2. 分野 2: セキュリティ、コンプライアンス、ガバナンス (Security, Compliance, and Governance) (25%（5タスク）)
3. 分野 3: コスト最適化アーキテクチャ設計 (Cost-Optimized Architecture Design) (15%（4タスク）)
4. 分野 4: レジリエンス、移行、事業継続 (Resilience, Migration, and Business Continuity) (15%（3タスク）)
5. 分野 5: 運用の優秀性と自動化 (Operational Excellence and Automation) (20%（4タスク）)

## 分野 1: クラウド向けアーキテクチャの設計と実装 (25%（5タスク）)
- タスク 1.1 クラウド向けアーキテクチャを設計する：イベント駆動（冪等性、順序、配信保証。Amazon EventBridge、Amazon SQS FIFO／標準、Amazon SNS、パーティションキー付きAmazon Kinesis）、ステートレス化と状態の外部化（Amazon DynamoDB、Amazon S3、Amazon ElastiCache）、サーバーレスデータ処理（Kinesis Data Streams、AWS Glue、Amazon Athena、AWS Lambda）、耐久性のある多段ワークフロー（AWS Step Functions）、クロスアカウント／クロスリージョンのイベントルーティング、コンテナオーケストレーション（Amazon EKS、Amazon ECS、AWS Fargate）とサービスメッシュ（Amazon VPC Lattice、ECS Service Connect）、ECRのスキャンとライフサイクル、サーバーレス／コンテナの自動スケーリング、入口設計（ALB／NLB、API Gateway）、エッジ（CloudFront Functions、Lambda@Edge）、WebSocket／pub-subによるリアルタイム処理、マルチテナント分離（サイロ／プール、Cognito、行レベルセキュリティ、テナント別暗号化）
- タスク 1.2 AI／MLサービスをアーキテクチャに統合する：生成AI統合とマルチアカウント展開（Amazon Bedrock）、ツール連携するAIエージェント（Bedrock AgentCore、Bedrock Knowledge Bases）、ML推論（SageMaker AIエンドポイント）、RAG（取り込み・検索戦略、ベクトルストア付きKnowledge Bases）
- タスク 1.3 ハイブリッドクラウド統合パターンを設計する：冗長化・フェイルオーバー付き接続（AWS Direct Connect、AWS VPN、AWS Transit Gateway）、データ同期（AWS DataSync、AWS Storage Gateway、AWS Transfer Family）、レガシー近代化（API Gateway、Lambda、Amazon MQ）、ハイブリッドDNS（Route 53 Resolver、プライベートホストゾーン、スプリットホライズン、条件付きフォワーディング）、ハイブリッドコンピューティング（EKS Anywhere、ECS Anywhere、AWS Outposts、AWS Local Zones）
- タスク 1.4 ネットワークアーキテクチャを設計する：マルチVPCとハイブリッド／マルチアカウント接続（VPCピアリング、AWS PrivateLink）、サブネット戦略・IPアドレス管理・セグメンテーション（Amazon VPC IPAM）、ネットワークセキュリティ（AWS Network Firewall、AWS WAF、Gateway Load Balancer、セキュリティグループ、ネットワークACL、VPC Flow Logs）、IPv6／デュアルスタック移行、グローバルトラフィックルーティング（Route 53ルーティングポリシー、AWS Global Accelerator）
- タスク 1.5 データ、ストレージ、データベースアーキテクチャを設計する：データレイク／レイクハウス（S3、AWS Lake Formation、Redshift Spectrum、Apache Iceberg）、リアルタイム／バッチ分析（Amazon EMR、Amazon Redshift、Amazon MSK、Amazon AppFlow）、アクセスパターン・整合性・スケーラビリティに基づくDB選定（Amazon RDS、Amazon Aurora、DynamoDB、Redshift）、DBスケーリングと高可用性（リードレプリカ、Aurora Global Database、DynamoDBグローバルテーブル、RDS Multi-AZ）、ストレージ選定（S3、Amazon EBS、Amazon EFS、Amazon FSx）、キャッシュ（ElastiCache、DAX）、データカタログとクロスアカウント共有（Glue Data Catalog、Lake Formation、AWS Clean Rooms）

## 分野 2: セキュリティ、コンプライアンス、ガバナンス (25%（5タスク）)
- タスク 2.1 IDセキュリティアーキテクチャを設計する：IDフェデレーション（AWS IAM Identity Center、SAML 2.0、OpenID Connect、SCIM）、アプリケーション認証・認可（Amazon Cognito、OAuth 2.0、EKS Pod Identity）、最小権限（IAMロール／ポリシー、アクセス許可の境界、外部ID、セッションポリシー、ABAC）、データ境界と外部アクセス検証（IAM Access Analyzer、VPCエンドポイントポリシー、AWS Verified Access）、ハイブリッド／マルチクラウドのワークロードID（IAM Roles Anywhere）
- タスク 2.2 暗号化と鍵管理戦略を設計する：保存時暗号化とカスタマーマネージドキー・自動ローテーション（AWS KMS）、転送時暗号化と証明書管理（TLS 1.3、AWS Certificate Manager、AWS Private CA）、専用HSM（AWS CloudHSM）、耐量子暗号戦略（KMSのML-DSA／ML-KEM）
- タスク 2.3 マルチアカウントガバナンスとコンプライアンスを設計する：組織構造・ガードレール・ランディングゾーン・自動アカウントプロビジョニング（AWS Organizations、OU、AWS Control Tower）、集中ログ・構成管理（CloudTrail組織証跡、AWS Config集約、Amazon GuardDuty、Amazon Security Lake、AWS Security Hub、CloudWatch Logs。AIモデル呼び出し含む）、クロスアカウント共有（AWS RAM、Transit Gateway）、SCP／RCPによるポリシー適用、自動コンプライアンス監視（Configルール、Security Hub CSPM）、脆弱性スキャンとパッチ管理（Amazon Inspector、Systems Manager Patch Manager）
- タスク 2.4 コンプライアンス要件を満たすアーキテクチャを設計する：データ保護（暗号化、アクセス制御、監査ログ）、データ主権等の規制要件、規制ワークロードの監査証跡（AIサービス含む）、データレジデンシー制御（リージョン限定展開、転送制限）、証拠収集・報告（AWS Artifact）、リスク評価（脅威モデリングと緩和）
- タスク 2.5 セキュリティと責任あるAIの統制を設計する：生成AIのコンテンツフィルタリングとコンプライアンス（Amazon Bedrock Guardrails）、生成／エージェンティックAIのアクセス制御（Bedrock AgentCore Identity）、人による監督と承認ワークフロー（Step Functions）

## 分野 3: コスト最適化アーキテクチャ設計 (15%（4タスク）)
- タスク 3.1 AWS料金モデルに基づくアーキテクチャを設計する：利用パターンに基づく購入オプション（プロビジョンドキャパシティ、リザーブドインスタンス、Savings Plans、スポット、オンデマンド）、コスト最適化設計（Graviton、Step Functions Standard／Express、Lambda）、適正化とスケーリング（AWS Compute Optimizer、スケジュール／ターゲット追跡、Fargate Spot）、AI/MLワークロードのコスト最適化（サービステア選定、バッチ化、キャッシュ。Bedrock、SageMaker AI）
- タスク 3.2 データ転送とネットワークのコストを最適化する：コンテンツ配信・オリジン選定・キャッシュ・フェイルオーバー（Amazon CloudFront、Origin Shield）、プライベート接続とリージョン内／AZ間・リージョン間トラフィック（VPCエンドポイント、NATゲートウェイ、AZを意識した設計）、コストを意識したマルチリージョン複製（S3クロスリージョンレプリケーション、DynamoDBグローバルテーブル）、Transit Gateway／PrivateLinkの料金モデル、AI/MLのクロスリージョン推論ルーティング
- タスク 3.3 コスト配分と可視化を設計する：タグ付け戦略（事業部門、プロジェクト、環境）、詳細請求データによる報告・分析（AWS Cost Explorer、Cost and Usage Reports）、ポリシーによるタグ強制（SCP、Configルール、タグポリシー）、チャージバック／ショーバック（コストカテゴリ、分割配分、Bedrockトークン使用量監視）、予算閾値と異常検知（AWS Budgets、AWS Cost Anomaly Detection）
- タスク 3.4 ストレージとデータベースのコストを最適化する：インテリジェントな階層化とライフサイクル（S3 Intelligent-Tiering、S3 Lifecycle、S3 Glacier、EFSライフサイクル）、ブロックストレージ（EBS gp3／gp2、プロビジョンドIOPS）、DB容量モードと予約（DynamoDB容量モード、RDSリザーブド、Aurora Serverless、Aurora I/O-Optimized、Database Savings Plans）、保持ポリシーを最適化したバックアップ／DR（AWS Backup、Amazon Data Lifecycle Manager）、コスト効率のよいオブザーバビリティ（ログフィルタ、メトリクス集約、保持最適化）

## 分野 4: レジリエンス、移行、事業継続 (15%（3タスク）)
- タスク 4.1 AWSフレームワークを用いた移行戦略を設計する：ディスカバリとポートフォリオ評価（依存関係、移行ウェーブ）、リホスト（AWS Transform MGN、AWS Transform）、データベース／データ移行（AWS DMS、DataSync）、マネージドサービスへのリプラットフォーム（RDS、Aurora、ECS、Lambda）、リファクタ（マイクロサービス分解、サーバーレス化、ストラングラーフィグ）、レガシー（メインフレーム、アプリケーション、データベース）の近代化
- タスク 4.2 災害復旧アーキテクチャを設計する：RTO／RPO／コストに基づくDR、継続的複製（AWS Elastic Disaster Recovery）、DR評価と復旧手順（AWS Resilience Hub、Systems Managerランブック）、マルチリージョンDR（データ複製、フェイルオーバー。Route 53ヘルスチェック、Global Accelerator、Amazon Application Recovery Controller）、DRテスト・検証、マルチクラスタコンテナ（EKS、ECS）
- タスク 4.3 事業継続とレジリエンス要件を満たすソリューションを設計する：集中バックアップガバナンスとクロスアカウントポリシー（AWS Backup）、フェイルオーバーテストと復旧時間測定（AWS Fault Injection Service、Route 53ヘルスチェック）、冗長化・耐障害性・自己回復、ランサムウェア／誤削除対策（S3 Object Lock、EBSスナップショットロック、AWS Backup Vault Lock）、カオスエンジニアリング（定常状態仮説、実験テンプレート）

## 分野 5: 運用の優秀性と自動化 (20%（4タスク）)
- タスク 5.1 Infrastructure as Codeを設計する：宣言的／命令的IaC（AWS CloudFormation、AWS CDK）、ポリシーアズコード（CloudFormation Hooks、CDK Aspects、Configルール、SCP）による事前検証・強制・ドリフト修復、シークレット管理（AWS Secrets Manager、Systems Manager Parameter Store）、マルチアカウント／マルチリージョン展開（CloudFormation StackSets）
- タスク 5.2 CI/CDとDevSecOpsパイプラインを設計する：自動ビルド・デプロイパイプライン（AWS CodePipeline、CodeBuild、CodeDeploy、CodeCommit）、セキュリティスキャンと成果物署名（Inspector、ECRイメージスキャン）、マルチアカウント／マルチリージョンパイプライン（ロール委任、成果物プロモーション）、AI/MLアプリケーション評価と出力検証（Bedrock Evaluations）、ロールバック可能なデプロイ戦略（ブルー／グリーン、カナリア、ローリング）
- タスク 5.3 オブザーバビリティとモニタリングを設計する：メトリクス・ログ・分散トレーシング（Amazon CloudWatch、AWS X-Ray、AWS Distro for OpenTelemetry）、コンテナ監視（ECS／EKS Container Insights）、マルチアカウントのログ集約（CloudWatch Logsサブスクリプション、S3アーカイブ）、アラート（CloudWatchアラーム、Amazon SNS、Systems Manager）、AI/MLメトリクス（モデル性能、エージェント性能、推論レイテンシー、ドリフト）、ユーザー体験監視（CloudWatch Synthetics、CloudWatch RUM）、SLO（CloudWatch Application Signals）
- タスク 5.4 運用自動化とレジリエントなシステムを設計する：ヘルス監視・キャパシティ計画・運用対応（CloudWatchアラーム、EventBridge、Systems Manager、Service Quotas）、安全制約付き自動修復（サーキットブレーカー、レート制限、バルクヘッド、指数バックオフ付きリトライ）、自動スケーリング（ターゲット追跡、予測スケーリング）、自動障害復旧（Auto Scalingヘルスチェック、ECSタスク置換、Lambdaリトライポリシー）、自動ランブックとインシデント対応（パッチ、修復、スケーリング）

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html（2026年12月29日確認）
新旧比較出典: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html（2026年12月29日確認）
