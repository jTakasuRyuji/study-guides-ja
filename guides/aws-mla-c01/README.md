# AWS MLA-C01 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全65問（採点50問＋非採点15問） |
| 試験時間 | 130分 |
| 合格ライン | 720 / 1,000点（100〜1,000点スケール） |
| 安全ボーダー | 840点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝720点＋120点＝840点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 約20.0点/問（1,000点満点÷採点50問。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間3年。有効期間内に最新版の本試験、またはAWS Certified Generative AI Developer - Professionalに合格すると3年更新。また、有効期限90日前以内でAWS Skill Builder有料サブスクリプション加入中なら、Skill Builderのメンテナンス活動完了で1年延長できる。なおMLA-C01は英語版が2026-09-28で終了し、日本語・韓国語・簡体字中国語版は2027-01-13まで（MLA-C02ベータ実施中） |
| リテイクポリシー | 不合格後は14暦日の待機期間が必要。受験回数に上限はないが、毎回全額の受験料が必要。合格後は同一試験を2年間再受験できない（新しい試験ガイド・シリーズコードの新版は受験可） |

出典：https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/、https://d1.awsstatic.com/training-and-certification/docs-machine-learning-engineer-associate/AWS-Certified-Machine-Learning-Engineer-Associate_Exam-Guide.pdf、https://aws.amazon.com/certification/recertification/、https://aws.amazon.com/certification/faqs（確認日：2026-12-29）

このスタディガイドは、**AWS Certified Machine Learning Engineer - Associate (MLA-C01)** 試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式試験ガイド**: https://docs.aws.amazon.com/ja_jp/aws-certification/latest/machine-learning-engineer-associate-01/machine-learning-engineer-associate-01.html
- **確認日**: 2026年12月29日
- **移行情報（重要）**: 英語版MLA-C01は2026年9月28日が最終日で、後継のMLA-C02が始まっている。ただし日本語・韓国語・簡体字中国語のMLA-C01は、MLA-C02の一般提供開始日である**2027年1月14日まで**引き続き受験でき、同日にMLA-C01は全言語で廃止される（AWS公式ブログ「AWS 認定資格 (MLA、SAP、DVA) に関するアップデート: 2026 年 9 月」 https://aws.amazon.com/jp/blogs/news/september-2026-new-offerings/ ）。予約可能な最終日は申込画面で確認すること
- **後継MLA-C02との違い**: 公式比較ページ（https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/mla-02-comparison.html ）によると、4分野構成は維持されるが、分野名にAI／基盤モデル（FM）が加わり、配分は分野1 28%（同率）／分野2 26%→24%／分野3 22%→24%／分野4 24%（同率）に変わる。ベクトルデータベース、埋め込み、RAG向け文書準備、Amazon BedrockのFM選択・ファインチューニング、エージェントのデプロイ・監視、Bedrock Guardrails等が追加される一方、SageMaker Neoによるエッジ最適化、SageMakerでの独自コンテナ（BYOC）、モデルサイズ縮小などは削除される。2027年1月14日以降に受験する場合はMLA-C02の公式試験ガイドで学ぶこと
- **試験形式**: 採点対象50問＋採点対象外15問。択一選択・複数選択に加え、並べ替え（3〜5件）と内容一致（3〜7件）を含む。合格スコアは720（100〜1,000の換算スコア）。試験時間・受験料は公式認定ページで確認すること
- **対象者**: Amazon SageMakerをはじめとするAWSサービスを利用したMLエンジニアリング経験1年以上で、バックエンドソフトウェアデベロッパー、DevOpsデベロッパー、データエンジニア、データサイエンティスト等の関連職務経験も1年以上ある方。完全なエンドツーエンドMLソリューションの設計、ML戦略の主導、モデルの量子化分析などは範囲外

## 目次
1. 分野 1: 機械学習 (ML) のためのデータ準備 (28%（3タスク）)
2. 分野 2: ML モデルの開発 (26%（3タスク）)
3. 分野 3: ML ワークフローのデプロイとオーケストレーション (22%（3タスク）)
4. 分野 4: ML ソリューションのモニタリング、保守、セキュリティ (24%（3タスク）)

## 分野 1: 機械学習 (ML) のためのデータ準備 (28%（3タスク）)
- タスク 1.1 データを取り込んで保存する：データフォーマット（Parquet／JSON／CSV／ORC／Avro／RecordIO等）と取り込み方式、Amazon S3・Amazon EFS・Amazon FSx for NetApp ONTAP等のデータソース、Amazon Kinesis・Apache Flink・Apache Kafka等のストリーミング、ストレージのユースケースとトレードオフ、SageMaker Data Wrangler／Feature Storeへの取り込み、複数ソースのマージ（AWS Glue、Apache Spark等）、容量・スケーラビリティのトラブルシューティング、コスト・パフォーマンス・データ構造に基づくストレージ選定
- タスク 1.2 データを変換し、特徴量エンジニアリングを実行する：クリーニング（外れ値処理、欠損補完、結合、重複排除）、スケーリング・標準化・ビニング・ログ変換・正規化、エンコーディング（ワンホット／バイナリ／ラベル／トークン化）、Data Wrangler・AWS Glue・Glue DataBrew、ストリーミング変換（AWS Lambda、Spark）、SageMaker Feature Storeでの特徴量管理、SageMaker Ground Truth・Amazon Mechanical Turkによる検証とラベリング
- タスク 1.3 データの完全性を確保し、モデリングに向けてデータを準備する：学習前バイアスメトリクス（クラス不均衡CI、ラベル比率の差DPL等）と対処（合成データ、リサンプリング）、暗号化、分類・匿名化・マスキング、コンプライアンス（PII／PHI／データレジデンシー）、データ品質検証（DataBrew、Glue Data Quality）、SageMaker Clarifyによるバイアス特定と対策、分割・シャッフル・拡張、学習リソース（EFS、FSx等）へのロード設定

## 分野 2: ML モデルの開発 (26%（3タスク）)
- タスク 2.1 モデリングアプローチを選択する：MLアルゴリズムの機能と適用、AWS AIサービス（Amazon Translate／Transcribe／Rekognition／Bedrock等）の使い分け、解釈可能性、Amazon SageMaker AI組み込みアルゴリズム、データと問題の複雑さからの実現可能性判断、組み込みアルゴリズム・基盤モデル・テンプレート（SageMaker JumpStart、Bedrock）の選択、コストに基づく選定
- タスク 2.2 モデルをトレーニングおよび改良する：エポック・ステップ・バッチサイズ、学習時間短縮（早期停止、分散トレーニング）、モデルサイズ要因、正則化（ドロップアウト、重み減衰、L1/L2）、ハイパーパラメータチューニング（ランダム検索、ベイズ最適化、SageMaker AI自動モデルチューニング）、スクリプトモード（TensorFlow、PyTorch等）、事前学習モデルのファインチューニング、過学習・学習不足・壊滅的忘却の防止、アンサンブル／スタッキング／ブースティング、モデルサイズ縮小、SageMaker Model Registryによるバージョン管理
- タスク 2.3 モデルのパフォーマンスを分析する：評価手法とメトリクス（混同行列、F1、正解率、適合率、再現率、RMSE、ROC、AUC等）、パフォーマンスベースライン、過学習・学習不足の特定、SageMaker Clarifyのメトリクスと出力解釈、収束問題とSageMakerモデルデバッガー、バイアス検出、性能・学習時間・コストのトレードオフ、再現可能な実験、シャドウバリアントとの比較

## 分野 3: ML ワークフローのデプロイとオーケストレーション (22%（3タスク）)
- タスク 3.1 既存のアーキテクチャと要件に基づいてデプロイインフラストラクチャを選択する：バージョニングとロールバック、リアルタイム／バッチ推論、CPU・GPU等のコンピューティングプロビジョニング、エンドポイント種別（サーバーレス／リアルタイム／非同期／バッチ）、コンテナ選択、SageMaker Neoによるエッジ最適化、性能・コスト・レイテンシーのトレードオフ、オーケストレーター（Apache Airflow、SageMaker Pipelines）、マルチモデル／マルチコンテナ、デプロイターゲット（SageMaker AIエンドポイント、Kubernetes、Amazon ECS、Amazon EKS、Lambda）
- タスク 3.2 既存のアーキテクチャと要件に基づいてインフラストラクチャを作成し、スクリプト化する：オンデマンドとプロビジョンドの違い、スケーリングポリシー比較、IaC（AWS CloudFormation、AWS CDK）のトレードオフ、コンテナ化とAWSコンテナサービス、エンドポイント自動スケーリング、スポットインスタンス活用、スタック間通信を含むプロビジョニング自動化、コンテナ構築・保守（Amazon ECR、EKS、ECS、BYOC）、VPC内エンドポイント、SageMaker AI SDK、自動スケーリング用メトリクス（レイテンシー、CPU使用率、インスタンスあたり呼び出し数等）
- タスク 3.3 自動オーケストレーションツールを使用してCI/CDパイプラインを設定する：AWS CodePipeline／CodeBuild／CodeDeployの機能とクォータ、データ取り込み自動化とオーケストレーション統合、Git等のバージョン管理、CI/CD原則のMLワークフローへの適用、デプロイ戦略（ブルー／グリーン、カナリア、線形）とロールバック、Gitflow／GitHub Flow、EventBridgeルール・SageMaker Pipelinesによるジョブ設定、自動テスト（統合／単体／エンドツーエンド）、再トレーニングの仕組み

## 分野 4: ML ソリューションのモニタリング、保守、セキュリティ (24%（3タスク）)
- タスク 4.1 モデル推論をモニタリングする：MLモデルのドリフト、データ品質とモデル性能のモニタリング手法、MLレンズの設計原則、SageMaker Model Monitorによる本番監視、ワークフロー異常・エラーの検出、SageMaker Clarifyによるデータ分布変化の検出、A/Bテスト
- タスク 4.2 インフラストラクチャとコストをモニタリングおよび最適化する：主要メトリクス（使用率、スループット、可用性、スケーラビリティ、耐障害性）、オブザーバビリティ（AWS X-Ray、CloudWatch Lambda Insights／Logs Insights）、CloudTrailによる再トレーニング活動の記録、インスタンスタイプの違い、コスト分析ツール（AWS Cost Explorer、Billing and Cost Management、AWS Trusted Advisor、AWS Budgets）、タグ付けによるコスト配分、ダッシュボード、EventBridgeイベント、適正化（SageMaker AI Inference Recommender、AWS Compute Optimizer）、容量の懸念（プロビジョニング済み同時実行、サービスクォータ、自動スケーリング）、購入オプション（スポット／オンデマンド／リザーブド／SageMaker AI Savings Plans）
- タスク 4.3 AWS リソースのセキュリティを確保する：IAMロール・ポリシー・グループとバケットポリシー、SageMaker Role Manager、SageMaker AIのセキュリティ・コンプライアンス機能、ネットワークアクセス制御、CI/CDパイプラインのセキュリティ、最小権限アクセス、継続的な監視・監査・ログ記録、VPC・サブネット・セキュリティグループによる分離

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://docs.aws.amazon.com/ja_jp/aws-certification/latest/machine-learning-engineer-associate-01/machine-learning-engineer-associate-01.html（2026年12月29日確認）
移行情報出典: https://aws.amazon.com/jp/blogs/news/september-2026-new-offerings/ 、 https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/mla-02-comparison.html（2026年12月29日確認）
