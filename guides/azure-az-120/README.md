# Azure AZ-120 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全40〜60問程度（採点問題＋非採点問題。内訳・非採点問題数は公式未公表。Microsoft公式は「ほとんどの認定試験は通常40〜60問で、試験により変動する」とし、「一部の問題はスコアに含まれない場合がある」とするが、その数は示していない） |
| 試験時間 | 100分（着席時間120分）※Microsoft公式共通表では、ラボを含む可能性があるAssociate／Expert試験は120分（着席140分）とされ、ラボ有無の試験一覧は非公表で試験時間は申込時に表示されるため、申込時の表示を確認すること |
| 合格ライン | 700 / 1,000点（1〜1,000のスケールドスコアで700以上が合格。70%正解と同義ではない） |
| 安全ボーダー | 820点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝700点＋120点＝820点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 算出不可（採点問題数が公式未公表のため。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間1年（Associate／Expert／Specialty認定は年次失効）。失効前6か月の更新可能期間にMicrosoft Learnの無料オンライン更新アセスメントに合格すると、失効日から1年延長される。更新アセスメントは短時間・非監督・オープンブックで、失効前まで複数回受験できる |
| リテイクポリシー | 初回不合格後は24時間待機。以降の再受験は各回14日待機。同一試験は初回受験日から12か月以内に最大5回まで（5回不合格の場合は初回受験日から12か月後に再受験可）。合格済み試験は認定が失効するまで再受験不可。再受験料は都度支払い（該当する場合） |

出典：https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-120、https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience、https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports、https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification、https://learn.microsoft.com/en-us/credentials/support/retake-policy（確認日：2026-12-29）

このスタディガイドは、**Microsoft Certified: Azure for SAP Workloads Specialty**（Planning and Administering Azure for SAP Workloads）試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式シラバス／試験ガイド**: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-120
- **準拠版**: Skills measured as of January 12, 2027（2026年12月29日確認時点で公式ガイドに掲載の次期版）
- **確認日**: 2026年12月29日
- **合格スコア**: 700 / 1,000（Microsoft認定試験）
- **対象者**: Azure上のSAPランドスケープを設計・管理するアーキテクト／エンジニア向け。SAP HANA、SAP Business Suite、NetWeaverの知識と、仮想化・クラウドインフラ・HA・バックアップ・DR・ネットワークの経験が前提。Azure Administrator Associate取得が強く推奨。

## 目次
1. 分野 1: SAPワークロードのAzureへの移行 (25–30%)
2. 分野 2: SAPワークロードをサポートするインフラストラクチャの設計と実装 (25–30%)
3. 分野 3: 高可用性と災害復旧（HADR）の設計と実装 (20–25%)
4. 分野 4: Azure上のSAPワークロードの保守 (20–25%)

## 分野 1: SAPワークロードのAzureへの移行 (25–30%)
- ターゲットインフラ要件：サイジング見積もり、サポート対象シナリオ、コンピューティング／ストレージ／ネットワーク要件、サブスクリプションとクォータ制約、ライセンス、コスト、サポートプラン、移行方式（lift and shift等）とツール選定
- SAP用Azure環境の設計と実装：認可とアクセス制御、Azure Policyによるガバナンスとコンプライアンス、認証（SAP SaaS含む）、管理階層、SAP用ランディングゾーン
- RISE with SAPとの統合：ネットワーク設計・実装、コンピューティング／ネットワーク／ストレージサービス、データ管理（アーカイブ等）、ID・セキュリティサービス

## 分野 2: SAPワークロードをサポートするインフラストラクチャの設計と実装 (25–30%)
- コンピューティング：SAP認定VM選定、SAP用VM拡張機能、Marketplaceイメージ、カスタムイメージ、IaC（Bicep／ARM）、SAP Deployment Automation Framework、Azure Center for SAP solutions
- ネットワーク：VNet／サブネット、高速ネットワーク、近接配置グループ、レイテンシ要件、フロー制御、セキュリティ、サービス／プライベートエンドポイント、Azure DNS、ExpressRoute
- ストレージ：種類選定、ディスクストライピング、セキュリティ、データ保護、キャッシュ、Write Accelerator、暗号化、Azure NetApp Files／Azure Files

## 分野 3: 高可用性と災害復旧（HADR）の設計と実装 (20–25%)
- 高可用性：SLA考慮、可用性セット／ゾーン、負荷分散、HANA／SCSクラスタリング、SQLクラスタリング、PacemakerとSTONITH、Azureフェンスエージェント／SBD、ストレージレベルレプリケーション、再起動構成
- 災害復旧：Azure Site Recovery戦略、リージョン考慮、ネットワーク構成、SLAを満たすバックアップ戦略、スナップショット／バックアップのポリシーと検証、復元、DRテスト

## 分野 4: Azure上のSAPワークロードの保守 (20–25%)
- パフォーマンスとコストの最適化：Azure Advisor、ネットワーク性能分析、Savings Plans／Reserved Instances、VMリサイズ、ストレージコスト、データアーカイブ、アプリサーバー／DB最適化
- 監視と保守：Azure Monitor（VM／HA／ストレージ／ネットワーク）、Network Watcher、Azure Monitor for SAP solutions、Azure Backup、Azure Center for SAP solutionsによる起動・停止と仮想インスタンス管理、SAP LaMaコネクタ

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-120（2026年12月29日確認）
