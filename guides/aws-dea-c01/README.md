# AWS DEA-C01 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全65問（採点50問＋非採点15問） |
| 試験時間 | 130分 |
| 合格ライン | 720 / 1,000点（100〜1,000点スケール） |
| 安全ボーダー | 840点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝720点＋120点＝840点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 約20.0点/問（1,000点満点÷採点50問。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間3年。有効期間内に最新版の本試験、またはAWS Certified Generative AI Developer - Professionalに合格すると3年更新。また、有効期限90日前以内でAWS Skill Builder有料サブスクリプション加入中なら、Skill Builderのメンテナンス活動完了で1年延長できる |
| リテイクポリシー | 不合格後は14暦日の待機期間が必要。受験回数に上限はないが、毎回全額の受験料が必要。合格後は同一試験を2年間再受験できない（新しい試験ガイド・シリーズコードの新版は受験可） |

出典：https://aws.amazon.com/certification/certified-data-engineer-associate/、https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.html、https://aws.amazon.com/certification/recertification/、https://aws.amazon.com/certification/faqs（確認日：2026-12-29）

このスタディガイドは、**AWS Certified Data Engineer - Associate (DEA-C01)** 試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式試験ガイド**: https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.html
- **準拠版**: DEA-C01（試験ガイドは定期的に改訂されるため、受験前に公式ガイドの改訂履歴を確認すること）
- **確認日**: 2026年12月29日
- **試験形式**: 採点対象50問＋採点対象外15問。択一選択問題と複数選択問題。合格スコアは720／1,000（100〜1,000の換算スコア）
- **対象者**: データエンジニアリング経験2〜3年相当、うちAWSサービスの実務経験1〜2年以上が目安。データパイプラインの実装と、ベストプラクティスに沿ったコスト・パフォーマンス課題の監視・トラブルシューティング・最適化の能力を問う。MLの学習と推論、プログラミング言語固有の構文知識、データに基づくビジネスの結論導出は対象外

## 目次
1. 分野 1: Data Ingestion and Transformation（データの取り込みと変換） (34%（4タスク）)
2. 分野 2: Data Store Management（データストアの管理） (26%（4タスク）)
3. 分野 3: Data Operations and Support（データ運用とサポート） (22%（4タスク）)
4. 分野 4: Data Security and Governance（データセキュリティとガバナンス） (18%（5タスク）)

## 分野 1: Data Ingestion and Transformation（データの取り込みと変換） (34%（4タスク）)
- データ取り込みの実行：ストリーミングソースからの読み取り（Kinesis、MSK、DynamoDB Streams、DMS、Glue、Redshift）、バッチソースからの読み取り（S3、Glue、EMR、DMS、Redshift、Lambda、AppFlow）、バッチ取り込みの構成オプション、データAPIの利用、スケジューラーの設定（EventBridge、Apache Airflow、時間ベースのスケジュール）、イベントトリガーの設定（S3イベント通知、EventBridge）、KinesisからのLambda呼び出し、データソース接続用IP許可リスト、スロットリングとレート制限への対処、ストリーミングデータ配信のファンイン／ファンアウト管理、取り込みパイプラインの再生可能性、ステートフル／ステートレスなデータトランザクション
- データの変換と処理：パフォーマンス要件に応じたコンテナ利用の最適化（EKS、ECS）、各種データソースへの接続（JDBC、ODBC）、複数ソースからのデータ統合、処理コストの最適化、要件に応じた変換サービスの実装（EMR、Glue、Lambda、Redshift）、フォーマット間の変換（.csvからApache Parquet等）、一般的な変換失敗とパフォーマンス問題のトラブルシューティングとデバッグ、他システム向けデータAPIの作成、データの量・速度・多様性（構造化／非構造化等）、データ処理へのLLM統合
- データパイプラインのオーケストレーション：オーケストレーションサービスによるETLワークフローの構築（Lambda、EventBridge、MWAA、Step Functions、Glueワークフロー）、パフォーマンス・可用性・スケーラビリティ・回復力・耐障害性を備えたパイプライン構築、サーバーレスワークフローの実装と保守、通知サービスによるアラート送信（SNS、SQS）
- プログラミング概念の適用：取り込み・変換の実行時間を短縮するコード最適化、同時実行とパフォーマンス要件を満たすLambda構成、データエンジニアリング向け言語とフレームワーク（Python、SQL、Scala、R、Java、Bash、PowerShell）、ソフトウェアエンジニアリングのベストプラクティス（バージョン管理、テスト、ロギング、監視）、IaCによるデータエンジニアリングソリューションのデプロイ、SAMによるサーバーレスパイプラインのパッケージングとデプロイ、Lambda関数内からのストレージボリュームの利用とマウント、繰り返し可能なリソースデプロイのためのIaC（CloudFormation、CDK）、CI/CD（パイプラインの実装・テスト・デプロイ）、分散コンピューティング、データ構造とアルゴリズム（グラフ、ツリー等）

## 分野 2: Data Store Management（データストアの管理） (26%（4タスク）)
- データストアの選択：コスト・パフォーマンス要件に応じたストレージサービスの実装（Redshift、EMR、Lake Formation、RDS、DynamoDB、Kinesis Data Streams、MSK）、アクセスパターンに応じた構成、ユースケースへの適用（Aurora PostgreSQLでのHNSWインデックス、MemoryDBによる高速キー／バリューアクセス等）、移行ツールの統合（Transfer Family）、データ移行・リモートアクセス方式（Redshiftフェデレーテッドクエリ、マテリアライズドビュー、Redshift Spectrum）、データアクセスを防ぐロック管理、オープンテーブル形式の管理（Apache Iceberg等）、ベクトルインデックスの種類（HNSW、IVF）
- データカタログシステムの理解：データカタログによるソースデータの利用、技術データカタログの構築と参照（Glue Data Catalog、Apache Hiveメタストア）、スキーマの検出とGlueクローラーによるカタログ投入、パーティションとデータカタログの同期、カタログ用のソース／ターゲット接続の作成、ビジネスデータカタログの作成と管理（SageMaker Catalog）
- データライフサイクルの管理：S3とRedshift間のロード／アンロード、S3ライフサイクルポリシーによるストレージ階層の変更と期限切れデータの削除、S3バージョニングとDynamoDB TTLの管理、ビジネス・法令要件を満たすデータ削除、回復力と可用性によるデータ保護
- データモデルとスキーマ進化の設計：Redshift、DynamoDB、Lake Formation向けスキーマ設計、データ特性の変化への対応、スキーマ変換（AWS SCT、DMS Schema Conversion）、AWSツールによるデータリネージの確立（SageMaker ML Lineage Tracking、SageMaker Catalog）、インデックス・パーティショニング・圧縮等の最適化手法、ベクトル化の概念（Bedrockナレッジベース等）

## 分野 3: Data Operations and Support（データ運用とサポート） (22%（4タスク）)
- AWSサービスによるデータ処理の自動化：データパイプラインのオーケストレーション（MWAA、Step Functions）、マネージドワークフローのトラブルシューティング、コードからのSDK呼び出し、データ処理のためのサービス機能の利用（EMR、Redshift、Glue）、データAPIの利用と保守、変換用データの準備（Glue DataBrew、SageMaker Unified Studio）、データのクエリ（Athena）、Lambdaによるデータ処理の自動化、イベントとスケジューラーの管理（EventBridge）
- AWSサービスによるデータ分析：データの可視化（DataBrew、QuickSight）、データの検証とクレンジング（Lambda、Athena、QuickSight、Jupyter Notebook、SageMaker Data Wrangler）、RedshiftとAthenaでのSQLによるクエリとビュー作成、Apache Sparkを使うAthenaノートブックでのデータ探索、プロビジョンド型とサーバーレス型のトレードオフ、集計・移動平均・グループ化・ピボット
- データパイプラインの保守と監視：監査用ログの抽出、監査とトレーサビリティのためのロギング・監視ソリューションのデプロイ、監視中の通知によるアラート送信、パフォーマンス問題のトラブルシューティング、CloudTrailによるAPI呼び出しの追跡、パイプラインのトラブルシューティングと保守（Glue、EMR）、CloudWatch Logsによるアプリケーションログ、AWSサービスによるログ分析（Athena、EMR、OpenSearch Service、CloudWatch Logs Insights）
- データ品質の確保：処理中のデータ品質チェック（空フィールドの確認等）、データ品質ルールの定義（DataBrew）、データ整合性の調査（DataBrew）、データサンプリング手法、データスキュー対策の実装

## 分野 4: Data Security and Governance（データセキュリティとガバナンス） (18%（5タスク）)
- 認証メカニズムの適用：VPCセキュリティグループの更新、IAMグループ・ロール・エンドポイント・サービスの作成と更新、認証情報の作成とローテーション（Secrets Manager）、アクセス用IAMロールの設定（Lambda、API Gateway、AWS CLI、CloudFormation）、ロール・エンドポイント・サービスへのIAMポリシー適用（S3 Access Points、PrivateLink）、マネージドサービスとアンマネージドサービスの違い、SageMaker Unified Studioのドメイン・ドメインユニット・プロジェクトの利用
- 認可メカニズムの適用：マネージドポリシーで不足する場合のカスタムIAMポリシー作成、アプリケーション・データベース認証情報の保管（Secrets Manager、Systems Manager Parameter Store）、データベース内のユーザー・グループ・ロールへのアクセスと権限付与（Redshift等）、Lake Formationによる権限管理（Redshift、EMR、Athena、S3）、ビジネスニーズに応じた認可方式（ロールベース、タグベース、属性ベース）、最小権限の原則を満たすカスタムポリシーの構築
- データの暗号化とマスキングの確保：コンプライアンス法令や社内ポリシーに応じたマスキングと匿名化、暗号化キーによる暗号化・復号（KMS）、AWSアカウント境界をまたぐ暗号化の構成、転送時または転送前の暗号化の有効化
- 監査用ログの準備：CloudTrailによるAPI呼び出しの追跡、CloudWatch Logsによるアプリケーションログの保管、CloudTrail Lakeによる集中ログクエリ、AWSサービスによるログ分析（Athena、CloudWatch Logs Insights、OpenSearch Service）、ロギングのための各種サービス統合（大量ログ時のEMR等）
- データプライバシーとガバナンスの理解：データ共有の権限付与（Redshiftのデータ共有等）、PIIの特定（MacieとLake Formation）、許可されていないリージョンへのバックアップ・複製を防ぐプライバシー戦略、アカウント内の構成変更の確認（AWS Config）、データ主権の維持、SageMaker Catalogプロジェクトによるデータアクセス管理、ガバナンスデータフレームワークとデータ共有パターン

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.html（2026年12月29日確認）
