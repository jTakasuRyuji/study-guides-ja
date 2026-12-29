# Azure AZ-305 学習ガイド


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

出典：https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305、https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience、https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports、https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification、https://learn.microsoft.com/en-us/credentials/support/retake-policy（確認日：2026-12-29）

> [!TIP]
> **CBT 模擬試験シミュレーター（GitHub Pages）**: ブラウザからそのまま本試験モード・タイムアタックモード（5分/10分/15分）・学習モードを体験できます。  
> 👉 **[Azure AZ-305 模擬試験 (CBT) を今すぐ受験する](https://jtakasuryuji.github.io/study-guides-ja/guides/azure-az-305/)**

このスタディガイドは、**Microsoft Certified: Azure Solutions Architect Expert（AZ-305）** 試験に合格するための日本語学習ガイドです。最新の公式試験ガイド（2026年4月17日改訂準拠）に沿って、エンタープライズ規模の設計判断（ID・ガバナンス・データ・BC/DR・インフラ）を整理しています。同リポジトリ内の [practice-exam.html](practice-exam.html) で実試験 CBT 風の想定模擬試験を受験できます。

## 目次
1. <a href="#introduction">はじめに (Introduction)</a>
2. <a href="#domain-1-design-identity-governance-and-monitoring-solutions">分野 1: ID・ガバナンス・監視の設計 (25–30%)</a>
3. <a href="#domain-2-design-data-storage-solutions">分野 2: データストレージソリューションの設計 (20–25%)</a>
4. <a href="#domain-3-design-business-continuity-solutions">分野 3: ビジネス継続性ソリューションの設計 (15–20%)</a>
5. <a href="#domain-4-design-infrastructure-solutions">分野 4: インフラストラクチャソリューションの設計 (30–35%)</a>
6. <a href="#service-name-changes-tracking">サービス名称変更トラッキング</a>

## Introduction
- **公式試験ガイド**: <a href="https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/az-305">Study guide for Exam AZ-305 (Microsoft Learn)</a>
- **試験形式**: 100 分 / 40〜60 問（ケーススタディ含む）/ 合格スコア **700 / 1,000** / 認定取得には **AZ-104** の保有が必要

## Domain 1: Design Identity, Governance, and Monitoring Solutions
- **ガバナンス設計**: **Azure Landing Zones**、管理グループ階層、Azure Policy イニシアチブ、サブスクリプション分離（本番/開発/プラットフォーム）。
- **ID・認可設計**: **Microsoft Entra ID**、**Privileged Identity Management (PIM)**（JIT 特権アクセス・承認ワークフロー）、**マネージド ID（Managed Identities）**（シークレットレス認証）、**Microsoft Entra External ID**（B2B / B2C）、条件付きアクセス。
- **監視設計**: **Azure Monitor**、**Log Analytics**、**Application Insights**（分散トレーシング）、**Microsoft Sentinel**（SIEM/SOAR）。

## Domain 2: Design Data Storage Solutions
- **リレーショナル DB の選定**:
  - **Azure SQL Database**: フルマネージド PaaS（シングル DB / エラスティックプール / サーバーレス / Hyperscale 最大 100TB）。
  - **Azure SQL Managed Instance**: オンプレミス SQL Server とほぼ 100% 互換（クロス DB クエリ・SQL Server エージェント対応、リフト＆シフト向け）。
  - **SQL Server on Azure VMs**: OS・DB バージョンを完全制御する必要がある場合。
- **非リレーショナル＆分析**:
  - **Azure Cosmos DB**: グローバル分散・マルチリージョン書き込み・一桁ミリ秒レイテンシー・5 段階の整合性レベル（Strong / Bounded Staleness / Session / Consistent Prefix / Eventual）。
  - **Azure Data Lake Storage Gen2 (ADLS Gen2)**: 階層型名前空間（POSIX ACL 対応）を備えたビッグデータ分析向けストレージ。
  - **Azure Data Factory**（ETL/データ統合）、**Azure Synapse Analytics / Microsoft Fabric**（統合データ分析・DWH）、**Azure Databricks**。

## Domain 3: Design Business Continuity Solutions
- **高可用性（HA）とディザスタリカバリ（DR）**:
  - SLA の合成計算（直列接続は積、並列冗長化で向上）。
  - **Azure SQL**: 自動フェイルオーバーグループ（複数 DB のリージョン間自動フェイルオーバー＋読み取り/書き込みリスナー）、アクティブ geo レプリケーション。
  - **Azure Backup**（イミュータブルボールト、クロスリージョン復元）と **Azure Site Recovery (ASR)**。
  - RPO（目標復旧時点）と RTO（目標復旧時間）に基づく適切な冗長性（ZRS / GRS / RA-GZRS）とアーキテクチャ選択。

## Domain 4: Design Infrastructure Solutions
- **コンピューティング選定**: VM / VMSS（IaaS）、App Service（Web PaaS）、Azure Functions（イベント駆動サーバーレス）、**Azure Container Apps**（マイクロサービス/KEDA ベース自動スケール）、**AKS**（高度な Kubernetes 制御）、Azure Batch。
- **ネットワーク＆グローバルルーティング設計**:
  - **ハブ＆スポークトポロジ** / **Azure Virtual WAN**（大規模グローバル拠点接続）。
  - **Azure Front Door**（グローバル L7 CDN＋WAF＋高速フェイルオーバー）vs **Azure Traffic Manager**（グローバル DNS ベースルーティング）vs **Application Gateway**（リージョナル L7）vs **Azure Load Balancer**（リージョナル L4）。
  - **Azure Private Link / Private Endpoint**（PaaS へのプライベート IP 接続）、**Azure Firewall**。
- **メッセージングとイベント駆動**: **Azure Service Bus**（エンタープライズ FIFO・トランザクション・トピック）、**Azure Event Grid**（イベントルーティング）、**Azure Event Hubs**（大規模テレメトリストリーミング）、**Azure API Management**。

## Service Name Changes Tracking
| 旧名称 | 現名称（AZ-305 準拠） | 備考 |
| --- | --- | --- |
| Azure Active Directory | **Microsoft Entra ID** | PIM・条件付きアクセス・External ID |
| Azure AD B2C / External Identities | **Microsoft Entra External ID** | 顧客・パートナー向け外部 ID |
| Azure Security Center | **Microsoft Defender for Cloud** | CSPM・ワークロード保護 |
| Azure Sentinel | **Microsoft Sentinel** | SIEM / SOAR |
