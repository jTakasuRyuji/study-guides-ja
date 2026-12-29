# Azure AZ-802 学習ガイド


## 試験メトリクス

| 項目 | 内容 |
|---|---|
| 出題数 | 全40〜60問程度（採点問題＋非採点問題。内訳・非採点問題数は公式未公表。Microsoft公式は「ほとんどの認定試験は通常40〜60問で、試験により変動する」とし、「一部の問題はスコアに含まれない場合がある」とするが、その数は示していない） |
| 試験時間 | 120分（着席時間140分）※Microsoft公式共通表の「ラボを含む可能性があるAssociate／Expert試験」の区分（120分／着席140分）に相当する |
| 合格ライン | 700 / 1,000点（1〜1,000のスケールドスコアで700以上が合格。70%正解と同義ではない） |
| 安全ボーダー | 820点以上（推定。算出式：安全ボーダー＝合格ライン＋120点＝700点＋120点＝820点／1,000点満点。『テストファースト学習法』の理論による目安で、公式基準ではなく、スケールドスコアのため正答率への単純換算はできない） |
| 1問の重み | 算出不可（採点問題数が公式未公表のため。平準換算（満点÷採点問題数）による目安で、実際の配点は非公開・問題ごとに異なる場合がある） |
| 資格更新条件 | 有効期間1年（Associate／Expert／Specialty認定は年次失効）。失効前6か月の更新可能期間にMicrosoft Learnの無料オンライン更新アセスメントに合格すると、失効日から1年延長される。更新アセスメントは短時間・非監督・オープンブックで、失効前まで複数回受験できる |
| リテイクポリシー | 初回不合格後は24時間待機。以降の再受験は各回14日待機。同一試験は初回受験日から12か月以内に最大5回まで（5回不合格の場合は初回受験日から12か月後に再受験可）。合格済み試験は認定が失効するまで再受験不可。再受験料は都度支払い（該当する場合） |

出典：https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-802、https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience、https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports、https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification、https://learn.microsoft.com/en-us/credentials/support/retake-policy（確認日：2026-12-29）

このスタディガイドは、**Microsoft Certified: Windows Server Administrator Associate**（Administering Windows Server）試験に向けた日本語シラバスまとめ＆学習ガイドです。
模擬問題は演習ハブ『きっぷうりば』に一本化する運用のため、このガイドには問題・模擬試験を含みません。
👉 **[演習ハブ『きっぷうりば』](https://jtakasuryuji.github.io/test-first-study-hub/)**（対応ページが無い資格はハブトップからどうぞ）

## はじめに (Introduction)
- **公式シラバス／試験ガイド**: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-802
- **準拠版**: 公式スタディガイド掲載のSkills measured（2026年12月29日確認）
- **確認日**: 2026年12月29日
- **合格スコア**: 700 / 1,000（Microsoft認定試験）
- **対象者**: オンプレミス／クラウド／ハイブリッド環境でWindows Serverを展開・実装・管理・トラブルシューティングする管理者向け。Windows Admin Center、Hyper-V、PowerShell、Azure Arc、Azure Monitor、Azure Update Manager、Defender for Cloudの経験とAD DSの知識が前提。旧AZ-800／AZ-801（2026年9月30日廃止）の後継で1試験化された。

## 目次
1. 分野 1: AD DSの展開と管理 (20–25%)
2. 分野 2: ハイブリッド環境でのWindows Serverインスタンスとワークロードの管理 (10–15%)
3. 分野 3: 仮想マシンの管理 (10–15%)
4. 分野 4: オンプレミスとハイブリッドのネットワークインフラストラクチャの実装と管理 (10–15%)
5. 分野 5: ストレージとファイルサービスの管理 (15–20%)
6. 分野 6: Windows Serverインフラストラクチャのセキュリティ保護 (10–15%)
7. 分野 7: Windows Server環境の監視とトラブルシューティング (15–20%)

## 分野 1: AD DSの展開と管理 (20–25%)
- ドメインコントローラー：ローカル／Azure展開、RODCとアカウントセキュリティ、FSMO役割の管理とトラブルシューティング
- マルチサイト・マルチドメイン・マルチフォレスト：信頼関係、サイト、レプリケーション
- セキュリティプリンシパル：ユーザーとグループ、サービスアカウント選定と管理
- ドメインベースのグループポリシー：実装と基本設定

## 分野 2: ハイブリッド環境でのWindows Serverインスタンスとワークロードの管理 (10–15%)
- リモート管理：Windows Admin Center（オンプレミス／Azureポータル）、PowerShell（ダブルホップ／JEA）、SSH、リモートデスクトップ
- Azureサービスによる管理：Azure Arc対応サーバー、Arcによるデバイス構成、VM拡張機能、Azure Update Manager、Azure Automation Runbook

## 分野 3: 仮想マシンの管理 (10–15%)
- Hyper-VとゲストVM：拡張セッションモード、PowerShell Direct／SSH Direct、入れ子仮想化、メモリ、統合サービス、デバイス割り当て、GPUパーティショニング、チェックポイント、高可用性、仮想ハードディスク、仮想スイッチ、NICチーミング、Hyper-V Replica
- Azure上のWindows Server VM：ストレージ、容量（リサイズ／スケールセット）、可用性セット／ゾーン、JITアクセスとBastion、ネットワーク構成

## 分野 4: オンプレミスとハイブリッドのネットワークインフラストラクチャの実装と管理 (10–15%)
- 名前解決：DNSとAD DSの統合、ゾーンとレコード、フォワーディング／条件付きフォワーディング、ハイブリッド名前解決、DNSポリシー、DNSSEC
- IPアドレッシング：DHCPサーバー役割、スコープ、予約、高可用性、ハイブリッド環境のトラブルシューティング

## 分野 5: ストレージとファイルサービスの管理 (15–20%)
- Azure Files：ファイル共有、アクセス許可、Azure File Syncと監視、DFSからの移行
- Windows Serverファイル共有：アクセス構成、FSRM、DFS、SMB over QUIC、SMB設定
- Windows Serverストレージ：ディスクとボリューム、Storage Spaces／Storage Spaces Direct、Storage Replica、データ重複除去、SMB Direct（RDMA）、Storage QoS、NTFS／ReFS、iSCSI、BitLocker

## 分野 6: Windows Serverインフラストラクチャのセキュリティ保護 (10–15%)
- OSセキュリティ：Exploit Protection、Application Control、Credential Guard、Defender SmartScreen、グループポリシー、OSConfigによるセキュリティベースライン、Windows LAPS、Defender for Servers、Windows Firewall、パスワードポリシー、Entra Password Protection、Protected Users、ドメインコントローラーの強化、委任、認証プロトコル

## 分野 7: Windows Server環境の監視とトラブルシューティング (15–20%)
- 監視：Performance Monitor、データコレクターセット、Windows Admin Center、System Insights、イベントログ、Azure Monitorデータ収集ルールとアラート、VM Insights
- トラブルシューティング：接続、名前解決、Windows Update、時刻サービス、パフォーマンス、VM／Azure Arc拡張機能、ディスク暗号化、ストレージ
- Active Directory：AD Recycle Bin、DSRMによるDB復旧、SYSVOL復旧、レプリケーション、Kerberosと認証、セキュアチャネルとコンピューターアカウントの信頼

## 免責

本ガイドは公式シラバス／試験ガイドに基づく独自のまとめであり、公式情報ではありません。
試験範囲・出題形式・サービス仕様は変更されることがあります。受験の際は必ず公式情報を確認してください。
内容の正確性について保証するものではなく、本資料の利用により生じた損害について責任を負いません。

出典: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-802（2026年12月29日確認）
