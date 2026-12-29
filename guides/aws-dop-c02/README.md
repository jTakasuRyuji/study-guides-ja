# AWS DOP-C02 学習ガイド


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

出典：https://aws.amazon.com/certification/certified-devops-engineer-professional/、https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02.html、https://aws.amazon.com/certification/recertification/、https://aws.amazon.com/certification/faqs（確認日：2026-12-29）

このスタディガイドは、**AWS Certified DevOps Engineer - Professional (DOP-C02)** 試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式試験ガイド**: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02.html
- **確認日**: 2026年12月29日
- **試験形式**: 採点対象65問＋採点対象外10問。択一選択・複数選択。合格スコアは750（100〜1,000の換算スコア）。試験時間・受験料は公式認定ページで確認すること
- **対象者**: AWS環境のプロビジョニング・運用・管理経験2年以上のDevOpsエンジニア。SDLCとプログラミング／スクリプティングの経験、高自動化インフラ構築、OS管理、現代的な開発・運用プロセス、AWSインフラのセキュリティ確保が想定される。高度なネットワーク知識、開発者への深いセキュリティ助言、データベース設計・クエリ・性能最適化、フルスタックアプリケーションコード開発は範囲外

## 目次
1. 分野 1: SDLCの自動化 (SDLC Automation) (22%（4タスク）)
2. 分野 2: 構成管理とIaC (Configuration Management and IaC) (17%（3タスク）)
3. 分野 3: レジリエントなクラウドソリューション (Resilient Cloud Solutions) (15%（3タスク）)
4. 分野 4: モニタリングとロギング (Monitoring and Logging) (15%（3タスク）)
5. 分野 5: インシデントとイベントへの対応 (Incident and Event Response) (14%（3タスク）)
6. 分野 6: セキュリティとコンプライアンス (Security and Compliance) (17%（3タスク）)

## 分野 1: SDLCの自動化 (22%（4タスク）)
- タスク 1.1 CI/CDパイプラインを実装する：SDLCの概念・フェーズ・モデル、単一／マルチアカウントのパイプライン展開パターン、コード・イメージ・成果物リポジトリの設定、バージョン管理とアプリケーション環境の連携、ビルドプロセス（AWS CodeBuild）、ビルド・デプロイ用シークレット管理（AWS Secrets Manager、Systems Manager Parameter Store）、デプロイ戦略の決定（AWS CodeDeploy）
- タスク 1.2 自動テストをCI/CDパイプラインに統合する：テスト種別（単体、統合、受け入れ、UI、セキュリティスキャン）と各ステージでの使い分け、プルリクエスト／マージ時のビルド・テスト実行、負荷／ストレステストと性能ベンチマーク、終了コードによるアプリケーション健全性測定、単体テストとコードカバレッジの自動化、テスト用AWSサービス呼び出し
- タスク 1.3 成果物をビルドし管理する：成果物のユースケースと安全な管理、作成・生成方法、ライフサイクル、成果物リポジトリ（AWS CodeArtifact、Amazon S3、Amazon ECR）、ビルドツール（CodeBuild、AWS Lambda）、EC2インスタンス／コンテナイメージの自動ビルド（EC2 Image Builder）
- タスク 1.4 インスタンス、コンテナ、サーバーレス環境のデプロイ戦略を実装する：プラットフォーム別デプロイ手法（Amazon EC2、Amazon ECS、Amazon EKS、Lambda）、アプリケーションストレージ（Amazon EFS、S3、Amazon EBS）、可変／不変デプロイパターン、コード配布ツール（CodeDeploy、Image Builder）、成果物リポジトリへのアクセス権限（IAM、CodeArtifact）、デプロイエージェント設定、デプロイ問題のトラブルシューティング、ブルー／グリーン・カナリア等のデプロイ方式

## 分野 2: 構成管理とIaC (17%（3タスク）)
- タスク 2.1 ライフサイクルを通じてシステムをプロビジョニング・管理するクラウドインフラと再利用可能コンポーネントを定義する：IaCの選択肢とツール、IaC基盤の変更管理、構成管理サービスと戦略、IaCテンプレートの作成・デプロイ（AWS SAM、AWS CloudFormation、AWS CDK）、マルチアカウント／マルチリージョンへのCloudFormation StackSets適用、構成管理サービスの選定（AWS OpsWorks、AWS Systems Manager、AWS Config、AWS AppConfig）、再利用可能テンプレートへのインフラパターン・ガバナンス・セキュリティ標準の組み込み（AWS Service Catalog、CloudFormationモジュール、CDK）
- タスク 2.2 マルチアカウント／マルチリージョン環境でAWSアカウントを作成・オンボーディング・保護する自動化を展開する：アカウント構造とベストプラクティス、アカウントプロビジョニング・構成の標準化と自動化、アカウントの作成・統合・集中管理（AWS Organizations、AWS Control Tower）、マルチアカウントIAM（SCP、ロール引き受け）、大規模ガバナンス・セキュリティ統制（Config、Control Tower、AWS Security Hub、Amazon Detective、Amazon GuardDuty、Service Catalog、SCP）
- タスク 2.3 複雑なタスクと大規模環境向けの自動化ソリューションを設計・構築する：タスク・プロセス自動化サービス、AWSのソフトウェア定義インフラとの対話方法、システムインベントリ・構成・パッチ管理の自動化（Systems Manager、Config）、複雑シナリオ向けLambda自動化（AWS SDK、Lambda、AWS Step Functions）、望ましい状態への構成自動化（OpsWorks、Systems Manager State Manager）、ソフトウェアコンプライアンス維持

## 分野 3: レジリエントなクラウドソリューション (15%（3タスク）)
- タスク 3.1 レジリエンスとビジネス要件を満たす高可用性ソリューションを実装する：マルチAZ／マルチリージョン展開（コンピューティング層、データ層）、SLA、ステートフルサービスの複製とフェイルオーバー、高可用性手法、ビジネス要件の技術的レジリエンス要件への変換、単一障害点の特定と是正、クロスリージョンソリューション（Amazon DynamoDB、Amazon RDS、Amazon Route 53、S3、Amazon CloudFront）、クロスAZ負荷分散、ダウンタイム最小化
- タスク 3.2 ビジネス要件に合わせてスケーラブルなソリューションを実装する：スケーリング用メトリクス、疎結合・分散アーキテクチャ、サーバーレスアーキテクチャ、コンテナプラットフォーム、スケーリング問題の特定と是正、自動スケーリング・負荷分散・キャッシュの選定、コンテナアプリケーション展開（ECS、EKS）、グローバルスケーラビリティのためのマルチリージョン展開、サーバーレス構成（Amazon API Gateway、Lambda、AWS Fargate）
- タスク 3.3 RTO／RPO要件を満たす自動復旧プロセスを実装する：災害復旧概念（RTO、RPO）、AWS Backupと復旧戦略（パイロットライト、ウォームスタンバイ）、復旧手順、マルチAZ／マルチリージョンのフェイルオーバーテスト（RDS、Amazon Aurora、Route 53、CloudFront）、クロスリージョンバックアップ・復旧戦略（AWS Backup、S3、Systems Manager）、バックエンド障害からのロードバランサー復旧

## 分野 4: モニタリングとロギング (15%（3タスク）)
- タスク 4.1 ログとメトリクスの収集、集約、保存を設定する：アプリケーション／インフラ監視、Amazon CloudWatchメトリクス（名前空間、メトリクス、ディメンション、解像度）、リアルタイムログ取り込み、保存時／転送時の暗号化（AWS KMS）、ログ収集用IAM、ログの安全な保存・管理、メトリクスフィルタによるメトリクス生成、メトリクスストリーム（S3、Amazon Kinesis Data Firehose）、カスタムメトリクス（CloudWatchエージェント）、ログ保存ライフサイクル（S3ライフサイクル、ロググループ保持期間）、ログサブスクリプションによる処理（Amazon Kinesis、Lambda、Amazon OpenSearch Service）、フィルタ／パターン構文とCloudWatch Logs Insightsによる検索
- タスク 4.2 ログとメトリクスを監査、監視、分析して問題を検出する：異常検知アラーム（CloudWatch異常検知）、代表的メトリクス・ログ（EC2 CPU使用率、RDSキュー長、ALB 5xxエラー等）、Amazon Inspectorと評価テンプレート、AWS Configルール、AWS CloudTrailログイベント、CloudWatchダッシュボードとAmazon QuickSight可視化、アラームとメトリクスの関連付け、AWS X-Ray設定（コンテナ、API Gateway、Lambda）、リアルタイムログストリーム分析（Kinesis Data Streams）、ログ分析（Amazon Athena、Logs Insights）
- タスク 4.3 複雑な環境のモニタリングとイベント管理を自動化する：イベント駆動・非同期設計（S3イベント通知、Amazon EventBridgeからAmazon SNS／Lambda）、各種サービスの自動スケーリング能力（EC2 Auto Scaling、RDSストレージ自動スケーリング、DynamoDB、ECSキャパシティプロバイダー、EKSオートスケーラー）、アラート通知・アクション（CloudWatchアラームからSNS、Lambda、EC2自動復旧）、ヘルスチェック（ALBターゲットグループ、Route 53）、S3イベントによるログ処理・配送、カスタムメトリクス／フィルタ／アラーム／通知、EventBridge通知、EC2エージェント（SSM Agent、CloudWatchエージェント）、Configルールによる是正

## 分野 5: インシデントとイベントへの対応 (14%（3タスク）)
- タスク 5.1 イベントソースを管理し、イベントを処理・通知・対応する：イベントを生成・捕捉・処理するサービス（AWS Health、EventBridge、CloudTrail）、イベント駆動アーキテクチャ（ファンアウト、イベントストリーミング、キューイング）、イベントソース統合、イベント処理ワークフロー（Amazon SQS、Kinesis、SNS、Lambda、Step Functions）
- タスク 5.2 イベントに応じた構成変更を実装する：フリート管理サービス（Systems Manager、AWS Auto Scaling）、構成管理サービス（AWS Config）、システムへの構成変更適用、インフラ構成の変更、望ましくない状態の是正
- タスク 5.3 システムとアプリケーションの障害をトラブルシューティングする：メトリクス・ロギングサービス（CloudWatch、X-Ray）、サービスヘルス（AWS Health、CloudWatch、Systems Manager OpsCenter）、根本原因分析、失敗したデプロイの分析（AWS CodePipeline、CodeBuild、CodeDeploy、CloudFormation、CloudWatch合成監視）、失敗プロセスのインシデント分析（自動スケーリング、ECS、EKS）

## 分野 6: セキュリティとコンプライアンス (17%（3タスク）)
- タスク 6.1 大規模なIDとアクセス管理の手法を実装する：人間／マシンアクセス向けIAMエンティティの使い分け（ユーザー、グループ、ロール、IDプロバイダー、IDベース／リソースベース／セッションポリシー）、IDフェデレーション（IAM IDプロバイダー、AWS IAM Identity Center）、アクセス許可の境界による権限管理委任、組織SCP、最小権限ポリシー設計、ロールベース／属性ベースアクセス制御、マシンIDの認証情報ローテーション自動化（Secrets Manager）、MFA・AWS STS・IAMプロファイルによる権限管理
- タスク 6.2 セキュリティ統制とデータ保護の自動化を適用する：ネットワークセキュリティ（セキュリティグループ、ネットワークACL、ルーティング、AWS Network Firewall、AWS WAF、AWS Shield）、証明書とPKI、データ管理（分類、暗号化、鍵管理、アクセス制御）、マルチアカウント／マルチリージョンでの統制自動化（Security Hub、Organizations、Control Tower、Systems Manager）、多層防御（AWS Certificate Manager、WAF、Config、Security Hub、GuardDuty、Detective、Network Firewall等）、機密データ発見の自動化（Amazon Macie）、転送時／保存時暗号化（KMS、AWS CloudHSM、ACM）
- タスク 6.3 セキュリティ監視と監査ソリューションを実装する：監査サービス・機能（CloudTrail、Config、VPC Flow Logs、CloudFormationドリフト検出）、脆弱性・イベント特定（GuardDuty、Inspector、IAM Access Analyzer、Config）、一般的な脅威（安全でないWebトラフィック、露出したアクセスキー、公開アクセスや暗号化無効のS3バケット等）、堅牢なセキュリティ監査、異常なセキュリティイベントへのアラート、サービス／アプリケーションロギング（CloudTrail、CloudWatch Logs）、ログ・メトリクス・検出結果の分析

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://docs.aws.amazon.com/aws-certification/latest/devops-engineer-professional-02/devops-engineer-professional-02.html（2026年12月29日確認）
